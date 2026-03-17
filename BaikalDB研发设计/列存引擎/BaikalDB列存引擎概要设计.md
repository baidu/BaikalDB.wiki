# BaikalDB列存引擎概要设计

# 1 背景

- 支持后续RE宽表场景；更好的发挥MPP优势；列存 + MPP完善的OLAP能力，解决分析型业务场景（compass、文鸾）

# 2 为什么不直接使用Doris、ClickHouse存储引擎？

- 存储引擎没有对外的抽象接口，耦合较大

- 几十上百万行代码的大项目，从中拆出存储引擎难度大、细节多、工作量大

- 适配BaikalDB架构需要改动，涉及代码细节多，人力有限无法保证进度及可靠性

# 3 我们怎么做

- 随着Apache Arrow/Acero/DataFusion/Velox/Parquet等开源执行框架和存储格式的不断成熟，实现一个存储引擎甚至数据库，不用再从零开始写代码。例如Iceberg、influxDB IOx存储引擎即是基于Arrow + Parquet实现的

- 基于Apache Arrow + Parquet基础组件屏蔽底层读写的细节，只需从顶层设计存储引擎的读写compaction以及schema等逻辑

# 4 整体架构

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/resources/BaikalDB%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E%E6%A6%82%E8%A6%81%E8%AE%BE%E8%AE%A1_image_001.png)

跳转参考Doris和OLAP

**概述：**

- 每个region独立管理LSMTree，文件结构管理简单，适应BaikalDB架构

- LSMTree同Doris、OLAP、TiFlash一样采用三层结构：Raft Log作为Delta层存储在RocksDB，Cumulative和Base层使用Parquet文件格式存储

- Raft Log（Delta层）累计一定时间Flush到Cumulatives层，称为minor compaction；Cumulatives层累计一定大小或时长则和Base层合并，称为major compaction

- compaction生成新parquet文件同时存储到AFS和本地SSD，设计之初即要考虑存算分离

- 只需要选择一个peer进行compaction（暂时由leader执行），peer迁移直接从afs拉取文件，增删peer不用copy大量数据

- parquet文件的读写使用Apache Arrow提供的读写类，可以屏蔽存储引擎的读写细节，而且Arrow内存格式与Acero适配

- 文件版本范围使用raft index

- 也没太大必要采用TiFlash架构，使用两个learner做列存。每个peer都可以行列共存

# 5 列存Schema设计

```plain
CREATE TABLE `DailyUserStats` (
  `UserId` int(10) unsigned NOT NULL DEFAULT '0' ,
  `Date` DATE NOT NULL DEFAULT '0' ,
  `Type` int(10) unsigned NOT NULL DEFAULT '0' ,
  `PageViews` bigint(20) NOT NULL DEFAULT '0' ,
  `Clicks` bigint(20) NOT NULL DEFAULT '0' ,
  `Pay` bigint(20) NOT NULL DEFAULT '0' ,
  `__sign__` bigint(20) unsigned NOT NULL DEFAULT '0' ,
  `__version__` bigint(20) unsigned NOT NULL DEFAULT '0' ,
 PRIMARY KEY (`UserId`,`Date`,`Type`,`__sign__`)
)
```

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/resources/BaikalDB%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E%E6%A6%82%E8%A6%81%E8%AE%BE%E8%AE%A1_image_002.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/resources/BaikalDB%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E%E6%A6%82%E8%A6%81%E8%AE%BE%E8%AE%A1_image_003.png)

**行式存储和列式存储Schema差异：**

- 行编码key中前缀需要存储regionid、tableid用于区分不同region不同索引的数据；列存中每个region以及索引都存储在单独的目录不需要存储regionid和tableid

- 行存Rocksdb支持Put、Delete、Merge、Removerange；列存parquet文件中增加__keytype__字段，enum类型用于标识该行写入类型（0：put；1：delete；2：merge）；

- Removerange一般删除一个region的数据，列存中每个region数据独立存储目录可直接删除

# 6 索引设计

## **6.1 Parquet文件格式回顾**

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/resources/BaikalDB%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E%E6%A6%82%E8%A6%81%E8%AE%BE%E8%AE%A1_image_004.png)

**Row Group**

- 数据集先进行水平切分，每个分片被称为**Row Group**。默认100w行

**Column Chunk**

- 水平切分之后，就是列式存储标志性的垂直切分。其中每一列的数据所构成的分片就被称为**Column Chunk**。

**Page**

- 把数据拆解到Column Chunk级别之后。对Column Chunk，Parquet会进行最后一次水平切分，分解成为一个个的**Page**。每个Page的默认大小为1m。Page是Parquet文件最小的读取单位，同时也是压缩的单位。

**Index**

- 目前Parquet的索引有两种，一种是Max-Min统计信息，一种是BloomFilter。其中Max-Min索引是对每个Page都记录它所含数据的最大值和最小值，这样某个Page是否不满足查询条件就可以通过这个Page的max和min值来判断。BloomFilter索引则是对Max-Min索引的补充，针对value比较稀疏，max-min范围比较大的列

## 6.2 Doris前缀索引

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/resources/BaikalDB%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E%E6%A6%82%E8%A6%81%E8%AE%BE%E8%AE%A1_image_005.png)

- 前缀索引是一种稀疏索引。数据刷写过程中，每写入一定的数据行（默认为 1024 行）就会生成一条前缀索引项。

- 一个 Segment 文件中的前缀索引数据保存在一个独立的 Short Key Page 中，其中包含每一条前缀索引项的编码数据、每一条前缀索引项的 offset。

- Short Key Page 在 Segment 中的 offset 和大小会被保存在Segment文件的footer中。

## 6.3 BaikalDB稀疏索引设计

- Parquet支持在元数据区存储额外的kv数据，调用AddKeyValueMetadata接口

- baikaldb写parquet时每隔8192行，写入一条索引数据，将行主键编码成key，row_group_id和row_id编码整value

- 查询时打开parquet文件将KeyValueMetadata缓存到map，使用baikaldb索引选择结果中的IndexRange匹配map中的key，从而索引到具体的行组号和行号

- 其他非命中前缀匹配的条件可以使用min-max索引

# 7 写流程

无需改动，几点注意：

- 只允许KV模式的表，因为无法将执行计划在列存引擎上执行

- 记录被幂等干掉的raft index，minor compaction时跳过

- raft log在minor compaction前不能被回收，或者在做snapshot时如果有未compaction的raft log则执行一次minor compaction

# 8 Compaction流程

## 8.1 minor compaction

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/resources/BaikalDB%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E%E6%A6%82%E8%A6%81%E8%AE%BE%E8%AE%A1_image_006.png)

- Delta层累计一定时长（分钟级，和rollup产出间隔相当）和cumulatives层最新的小文件合并，如果没有合适的小文件或cumulatives层为空则flush成新的cumulatives文件

- Delta层kv batch完全无序，并且数据量较小，使用acero执行框架实现排序，然后实现类似Rocksdb FullMerge/PartialMerge功能进行聚合和覆盖删除等操作，最后写入parquet

```plain
select UserId,Date,Type,__sign__,__keytype__,PageViews,Clicks,Pay form xxxx order by UserId,Date,Type,__sign__,file_version,row_idx;
```

> file_version为文件版本号，用于不同文件直接相同key的排序，使用raft indexrow_idx为kv batch中的位置，避免同一个batch中有相同key发生乱序

- 纯聚合模型（__keytype__全部为2）的优化，使用acero同时实现排序和聚合

```plain
select UserId,Date,Type,__sign__,SUM(PageViews),SUM(Clicks),SUM(Pay) form xxxx order by UserId,Date,Type,__sign__;
```

## 8.2 major compaction

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/resources/BaikalDB%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E%E6%A6%82%E8%A6%81%E8%AE%BE%E8%AE%A1_image_007.png)

- cumulatives层累计一定大小（TiFlash阈值是Base层的10%）则和Base层有交集的文件进行合并

- major compaction涉及数据量大，直接使用acero进行排序聚合，占内存高，效率低；

- cumulatives和base层的文件都是排序好的比较适合sort merge

- acero有sorted merge node功能(600+行代码)将多个有序数据集合并，但是目前还不能满足major compaction场景需要改造，主要有以下两点

   - acero sorted merge node当前只支持单列有序数据集进行merge

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/resources/BaikalDB%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E%E6%A6%82%E8%A6%81%E8%AE%BE%E8%AE%A1_image_008.png)

   - 也没有类似FullMerge/PartialMerge的功能

## 8.3 基准行转列

将Rocksdb region基准行存数据转成列存数据，发生在以下两个场景：

- 表新建列存

- 新分裂region

## 8.4 文件管理

每个region涉及的文件个数比较少，采用olap的方式，将文件信息使用pb序列化存储到meta cf

```plain
message FileVersionMessage {
    required uint32 num_segments   = 1;
    required int32 start_version   = 2;
    required int32 end_version     = 3;
    required int64 version_hash    = 4;
    required int64 max_timestamp   = 5;
    required int64 index_size      = 6;
    required int64 data_size       = 7;
    required int64 creation_time   = 8;
    repeated int32 selectivity     = 9;
    optional uint64 num_rows       = 10;
    optional uint32 start_partkey  = 11;
    optional uint32 end_partkey    = 12;
}
message OLAPHeaderMessage {
    required string signature                = 1;
    required string db_name                  = 2;
    required string table_name               = 3;
    optional string abbreviated_name         = 4;
    required string index_name               = 5;
    required uint32 num_rows_per_data_block  = 6;
    repeated FileVersionMessage file_version = 9;
    required int64 creation_time             = 16;
    repeated int32 selectivity               = 17;
    required uint64 num_rows                 = 18;
}
```

## 8.5 compaction策略

rocksdb、clickhouse等比较复杂的系统compaction都有比较复杂的打分机制，OLAP比较简单，采用单线程轮询，baikaldb列存第一版也采用简单的轮询策略，使用两个线程，一个负责minor compaction（数据量小，实时要求高），major compaction（数据量大）

# 9 读流程

## 9.1 索引过滤

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/resources/BaikalDB%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E%E6%A6%82%E8%A6%81%E8%AE%BE%E8%AE%A1_image_009.png)

- 使用baikaldb索引选择结果中的IndexRange匹配map中的key，从而索引到具体的行组号和行号

- 其他非命中前缀匹配的条件可以使用min-max索引，过滤掉不需要的rowgroup和page

- 稀疏索引和min-max均非精确过滤，执行计划中filter node需要保留sql中所有的where条件进行精确过滤

> apache arrow现在还不支持page粒度的过滤，这块实现可以抄Doris读取parquet的代码arrow中有试验类型的page过滤功能，没有对外抽象的接口，没有具体研究怎么用

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/resources/BaikalDB%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E%E6%A6%82%E8%A6%81%E8%AE%BE%E8%AE%A1_image_010.png)

## 9.2 UNIQUE模型

> kv全部为PUT或DELETE类型，读取需要merge on read

> 如对实时性要求不高，读取可以不考虑Delta层

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/resources/BaikalDB%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E%E6%A6%82%E8%A6%81%E8%AE%BE%E8%AE%A1_image_011.png)

- 使用前缀索引选出需要查询的文件

- 需要读取全部主键进行merge on read，无论sql是否查询了全部主键

```plain
k1 k2    v     __keytype__
1  1     100       0
2  1     200       0
1  1               1

select v from table where k2 = 1;
只通过k2列无法merge on read，无法判断哪一条被删了
```

## 9.3 聚合模型

> kv全部为MERGE类型，少量修数据场景下有PUT、DELETE

- 聚合模型业务查询都会sum，可以不用在存储引擎层进行merge on read

- 针对少量PUT、DELETE的修数据场景，可以加__**keytype__ not in (0,1)的条件过滤掉，等compaction完成后才可见，折中方案，合理的妥协**

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/resources/BaikalDB%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E%E6%A6%82%E8%A6%81%E8%AE%BE%E8%AE%A1_image_012.png)

# 10 其他流程

- UNIQUE模型、二级索引、分裂、rollup索引（一期暂不支持）

- 加列，读取时如果parquet文件中没有则补齐默认值，compaction时补齐

- cache

# 11 其他Idea

- 底层文件已是parquet，离线转储可以直接copy或者共享

- 

# 12 任务拆分

功能类型细分写compaction读

# 其他存储引擎架构

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/resources/BaikalDB%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E%E6%A6%82%E8%A6%81%E8%AE%BE%E8%AE%A1_image_013.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/resources/BaikalDB%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E%E6%A6%82%E8%A6%81%E8%AE%BE%E8%AE%A1_image_014.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/resources/BaikalDB%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E%E6%A6%82%E8%A6%81%E8%AE%BE%E8%AE%A1_image_015.png)

