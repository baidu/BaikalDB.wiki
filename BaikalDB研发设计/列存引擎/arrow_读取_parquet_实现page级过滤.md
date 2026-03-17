# arrow 读取  parquet 实现page级过滤

## Parquet数据存储简介

### 文件结构

文件 包括多个RowGroup(表的水平切分)

RowGroup 包括多个Column(竖直切分，也叫chunk)

Column 包括多个Page

```swift
message Document {
    required int64 DocId;
    optional group Links {
        repeated int64 Backward;
        repeated int64 Forward;
    }
    repeated group Name {
        repeated group Language {
            required string Code;
            optional string Country;
        }
    }
}
```

parquet 会为每一个叶结点单独进行列存，上述例子中，parquet将会存储

Document.DocId、Document.Links.Backward、Document.Links.Forward、Document.Name.Language.Code、Document.Name.Language.Country五列

### RepetionLevel

对于repeated的列，如何区分记录是那个list的？

记录该field的值是在哪一个深度上重复的。只有repeated类型的field需要Repetition Level。

Repetition Level ≠ max Repetition level表示开始一个新的 record。

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/resources/arrow_%E8%AF%BB%E5%8F%96_parquet_%E5%AE%9E%E7%8E%B0page%E7%BA%A7%E8%BF%87%E6%BB%A4_image_001.png)

最多两层，因此max_repetition_level = 2

data: [a, b, c, d, e, f, g, h, i, j]

a是因为新的nestedLists出现的，所以a的repetition_level是0

b、c和a是一组的，所以repeation_level是2

d是个新纪录，且因为新的level1出现，d的repetition_level为1

e、f、g和d一组，repetion_level为2

h为新纪录，在新的nestedLists内，故repetion_level为0

i的repetition_level为1，

j的repetition_level为2

### DefinitionLevel

在上述例子中还有个问题，假设上述例子中中的level2定义改为optional的，如果记录为

```swift
{
    level1: {
        // level2: null
    },
    level1: {
        level2: "a",
    }
}
```

怎么表示第一个level1内记录为空？

- 在data内插入一个null，并且repetition_level = 0

- data= {null, "a"}, repetition_level = {0, 0}

- 但是有歧义, 是level1内有个为null的level2 还是没有level2，只是为了作为分隔符？

引入definition_level: 用以表示该字段路径上有多少可选的字段实际进行了定义

这样在第一个null的definition_level为0，可以判断出为不存在而不是存在值为null

### PageIndex

parquet为了加快查找，在每个Column层面设计了ColumnIndex和OffsetIndex

ColumnIndex：从页面id到页面内记录的min/max值的映射

OffsetIndex：从页面id到page起始行id的映射以及页面的起始位置和长度

### baikal适配

baikal内存储的数据每列不支持嵌套，最大的重复度为nullable即对应parquet的optional，不存在repeated或structed列

repetition_level对我们没意义

definition_level 表示了optional数据是否为null

### arrow读取parquet

FileReaderImpl::GetRecordBatchReader GetFieldReaders获取各列的读取器

根据元信息统计所有页总record数目

每列并行（如果设置）读取指定batch_size大小的数据返回（std::min(properties().batch_size(), num_rows)），组成TableBatch返回

CloumnReader类图

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/resources/arrow_%E8%AF%BB%E5%8F%96_parquet_%E5%AE%9E%E7%8E%B0page%E7%BA%A7%E8%BF%87%E6%BB%A4_image_002.png)

LeafReader、ExtentionReader、ListReader、StructReader是ColumReader的实现类，内部包含了一个RecordReader

- LeafReader：即Baikal会用到的记录类型，所有字段无嵌套，重复度最大为Optional

- ExtentionReader：用户自定义类型的Reader

- ListReader：parquet内List类型或者说protobuf中repeat类型的列的Reader

- StructReader：parquet内结构化数据的Reader

所有类型的reader最终都是LeafReader，baikal没有list或者Struct类型的列，因此也只需要考虑leafReader

TypeRecordReader各种有类型数据的Reader抽象，根据数据是否被字段是否被字典压缩，又分为BinaryRecordReader和DictionaryRecordReader

FLBARecordReader负责读取定长数据，ByteArrayChunkedRecordReader和ByteArrayDictionaryRecordReader负责读取变长数据（字典压缩定长数据也会变成非定长）

现在的读取逻辑：

顺序读取Column的page，decode然后反序列化数据，读取到指定总行数的数据后结束

page过滤目标：

读取会额外传入std::vector<std::vector<std::pair<int64_t, int64_t>>> row_range

每列读取时，读取当前ColumnChunk的OffstIndex。根据row_range信息查找每个页面内包含的数据段

1. 使用传入的row_range初始化各层Reader

2. PageReader::NextPage时不再直接返回下一个page，而是根据row_range计算下一个需要读取内容的page；

   1. side effect: 根据page的行分布可能需要对row_range进行切割，并记录next_page中需要读取的current_page_to_read；

3. PageReader调用ReadRecordData 时解码整个page数据，但只读取current_page_to_read指定的行；

   1. 根据current_page_to_read和batch_size计算该页、该batch的读取计划。格式为SkipReadQueue，表示为了读取指定row_range接下来需要Skip、Read、Skip、Read ... 多少条数据

      1. int64_t BatchReadPlan(int64_t num_records, std::deque<int64_t>* skip_read_vec)

   2. 根据上一步返回的计划，按顺序执行Skip和Read

   3. 累计读取长度达到num_records返回，未达到则调到下一个需要读取的page，重复上述步骤

4. 需要RandomAccessPageReader，目前只有SerializedPageReader，流式读取文件，即使page被判断出不需要访问也需要stream_->Advance(size_t size)跳过；

   1. 似乎StreamReader也合适，读取指针只前进不需要回退（流式）

5. 此外OffsetIndex可能不存在，此种情况下，row range scan依然可用，只是需要顺序读取每个page的page header，利用PageHeader内的统计信息判断当前页面是否需要被完整读取

   1. 如果可以保证写parquet时一定提供OffsetIndex此部分可跳过

   2. gpt4说data_page_v2的pageheader有提供当前页最小行号，data_page_v1没有，但是在arrow的代码内DataPageHeaderV2内也没看到此字段；没这个字段的话，page filter就一定需要提供OffsetIndex

