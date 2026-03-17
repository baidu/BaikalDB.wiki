# BaikalDB列存引擎详细设计

# 1整体架构

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/resources/BaikalDB%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E%E8%AF%A6%E7%BB%86%E8%AE%BE%E8%AE%A1_image_001.png)

- 延续现在olap按日期分冷热的机制，热数据存储在SSD，冷数据使用存算分离存储在AFS不支持修改，后续可改造成原生存算分离的存储引擎

- 添加列存引擎的表，行列共存，为保障数据一致暂时不支持列存单独存在，后续列存引擎稳定后可升级支持列存单独存在

# 2表模型

Doris支持三种数据模型：聚合模型、UNIQUE模型、明细模型

BaikalDB目前有唯一键约束，所以不支持明细模型；聚合模型可以支持PUT、DELETE等操作；UNIQUE模型即为普通表

# 3compaction

**存算分离：**可实现一个peer进行compaction或remote compaction，增加peer或实例迁移不必拷贝大量数据；但是需要引入afs，写afs有一定压力

**非存算分离：**需要三个peer都进行compaction，增加peer或实例迁移需要拷贝大量数据

支持集群不依赖afs，所以两种方式都要支持，目前沿用olap集群采用按日期分冷热的方式，数据转冷之后采用存算分离

## 文件管理

- 每个region独立管理LSM文件

- 文件信息主要包括：文件名、大小、时间、版本区间、starkey endkey、相关统计信息等

- 仿照rocksdb VersionSet机制，compaction完成后生成一个新的VersionSet，旧文件不能立即删除

- 内存中管理文件计数，读取文件时持有计数，当计数为0时可以回收

```plain
message FileInfo {
    required string localfile_path   = 1;
    required string afsfile_path   = 2;
    required int64 file_size = 2;
    required int file_index = 3; // 文件在base层的序号
    required int64 start_version   = 3;
    required int64 end_version     = 4;
    required string start_key = 5;
    required string end_key = 6;
    // 以下为统计信息
    required int64 creation_time   = 7;
    optional int64 total_rows       = 8;
    optional int64 merge_rows       = 9;
    optional int64 put_rows       = 10;
    optional int64 delete_rows       = 11;
}
message FileSet {
    required int64 raft_index = 1;
    repeated FileInfo cumulatives = 2;
    repeated FileInfo base = 3;
}
message FileMessage {
    repeated FileSet file = 1;
}
```

## minor compaction

- 选取最新的cumulatives层文件和raft log进行合并

- 如果cumulatives层最新文件比较大，则只flush raft log

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/resources/BaikalDB%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E%E8%AF%A6%E7%BB%86%E8%AE%BE%E8%AE%A1_image_002.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/resources/BaikalDB%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E%E8%AF%A6%E7%BB%86%E8%AE%BE%E8%AE%A1_image_003.png)

- minor compaction需要将kv数据排序，全部在内存中完成

- 排序使用acero或map实现

- 使用raft log index的起始和结束值作为文件的版本区间

## major compaction

- 选取cumulatives层所有文件和与base层重合的文件进行合并

- cumulatives层文件内有序，base层全局有序，使用小顶堆实现sorted merge

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/resources/BaikalDB%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E%E8%AF%A6%E7%BB%86%E8%AE%BE%E8%AE%A1_image_004.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/resources/BaikalDB%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E%E8%AF%A6%E7%BB%86%E8%AE%BE%E8%AE%A1_image_005.png)

## 行转列

读取rocksdb行转储RecordBatch写成parquet，可以看成一个特殊的compaction流程

## 写parquet

rowgroup行数：20w ~ 50w

page大小：64k ~ 256k

稀疏索引编码：增加前缀用于识别索引kv

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/resources/BaikalDB%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E%E8%AF%A6%E7%BB%86%E8%AE%BE%E8%AE%A1_image_006.png)

# 4读

## 执行计划调整

### **filter node**

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/resources/BaikalDB%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E%E8%AF%A6%E7%BB%86%E8%AE%BE%E8%AE%A1_image_007.png)

- 将所有条件放到other_condition生成filter node，进行精准过滤

- 非主键前缀的简单条件，< > = in，使用min-max索引进行粗粒度过滤

- 主键前缀使用稀疏索引进行粗粒度过滤

### scan node

- 避免耦合RocksdbScanNode代码，实现新的ParquetScanNode

- db侧很多地方强转RocksdbScanNode，db依然使用RocksdbScanNode，store侧open时使用ParquetScanNode

- ParquetScanNode只使用ranges和index_conjuncts

```plain
message PossibleIndex {
    message Range {
        optional bytes left_pb_record = 3; // 全文索引在用，后续优化删掉
        optional bytes right_pb_record = 4;
        optional int32 left_field_cnt = 5;
        optional int32 right_field_cnt = 6;
        optional bool left_open = 7;
        optional bool right_open = 8;
        optional bool like_prefix = 9;
        optional MatchMode match_mode = 10;
        optional bytes left_key = 11;
        optional bytes right_key = 12;
        optional bool  left_full = 13;
        optional bool  right_full = 14;
        optional int32 partition_id = 15;
        optional int32 topk         = 16;
    };

    message SortIndex {
        // sort是升序还是降序
        optional bool is_asc = 1;
        optional int64 sort_limit = 2;
    };

    required int64 index_id = 1;
    repeated Range ranges = 2;
    //索引相关的谓词下推
    repeated Expr index_conjuncts = 3;
    optional SortIndex sort_index = 4;
    optional bool bool_and = 5;
    optional bool is_covering_index = 6;
    optional bool use_for_learner = 7;
    optional bool range_key_sorted = 8;
    optional bool is_eq = 9;
};
```

## 读流程

- 使用PossibleIndex中的range初步筛选文件

- 使用稀疏索引筛选rowgroup和row范围

- 使用min-max索引再次缩小查询的row范围

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/resources/BaikalDB%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E%E8%AF%A6%E7%BB%86%E8%AE%BE%E8%AE%A1_image_008.png)

- 聚合模型查询时sql语句中都有group by，底层读取parquet时不需要merge

- UNIQUE模型需要用最新的PUT、DELETE覆盖之前的写入，需要merge on read，并且非主键列不能使用min-max索引

### 文件选择

startkey endkey在文件信息中有记录

### 索引选择

- 前缀索引管理std::map<std::string, std::pair<int, int>> key_rowgroup_rowindex_map

- parquet文件每一列 page间没有对应关系

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/resources/BaikalDB%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E%E8%AF%A6%E7%BB%86%E8%AE%BE%E8%AE%A1_image_009.png)

- min-max索引

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/resources/BaikalDB%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E%E8%AF%A6%E7%BB%86%E8%AE%BE%E8%AE%A1_image_010.png)

- 通过RowGroupPageIndexReader可以获得两类page索引ColumnIndex和OffsetIndex

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/resources/BaikalDB%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E%E8%AF%A6%E7%BB%86%E8%AE%BE%E8%AE%A1_image_011.png)

- ColumnIndex中可以获得每个page的min-max索引

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/resources/BaikalDB%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E%E8%AF%A6%E7%BB%86%E8%AE%BE%E8%AE%A1_image_012.png)

- OffsetIndex中有每个PageLocation信息，PageLocation包含page在文件中的偏移和和在rowgroup中的行偏移

### 读parquet文件

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/resources/BaikalDB%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E%E8%AF%A6%E7%BB%86%E8%AE%BE%E8%AE%A1_image_013.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/resources/BaikalDB%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E%E8%AF%A6%E7%BB%86%E8%AE%BE%E8%AE%A1_image_014.png)

补齐新加列

# 5主要内容

> 各模块数据交互格式统一使用arrow::RecordBatchparquet schema使用字段小写名字

功能点负责人详细功能调用时机伪代码写parquet、稀疏索引生成徐振杰1、写parquet、生成稀疏索引，具体参数由option指定2、内部需要处理生成多个文件，以及文件统计信息3、null、日期类型如何处理，需要和读对齐4、主键编码生成稀疏索引major/minor compaction，基准行转列时写parquet调用方会保证有序struct FileInfo {    std::string file_path;    int64 file_size;    std::string start_key;    std::string end_key;    // 以下为统计信息    int64 creation_time;    int64 total_rows;    int64 merge_rows;    int64 put_rows;    int64 delete_rows;}class ParquetWriter {    int init(Options& option);    // 外部调用写parquet接口    int write_batch(arrow::RecordBatch);    // 外部获取parquet文件信息    std::vector<FileInfo> get_file_infos();}rocksdb行数据转成RecordBatch徐振杰1、rocksdb基准kv数据转成RecordBatch（rocksdb snapshot由调用方给出）2、raftlog kv数据转成RecordBatch（log index区间由调用方给出）读取raftlog处理幂等3、兼容新加列，null如何处理minor compaction，基准行转列时调用读取rocksdb数据class RecordBatchReader {    virtual int init(Options& option) = 0;    virtual int get_next(std::shared_ptr<arrow::RecordBatch>* out) = 0;}数据转冷写到afs徐振杰1、参考现在rocksdb转冷流程2、将afs路径信息同步到其他peer3、冷数据不会写入确保冷region只有base层文件4、调用文件管理接口将文件添加到文件管理器定时线程按日期转冷时触发，和当前转冷流程一样ParquetScanNode许良坤1、filter node调整2、判断是否可以走列存3、baikaldb schema / parquet schema转换4、调用文件管理接口获取文件信息（start/end key，稀疏索引），初步选择文件和rowgroup5、调用parquet min-max索引选择接口，获取rowgroup的first_row/last_row范围读流程参考RowVectorizedReaderclass RowVectorizedReader : public arrow::RecordBatchReader {    std::shared_ptr<arrow::Schema> schema() const override;    int init(RuntimeState* state, std::vector<MemRow*>* rows, const std::unordered_set<int32_t>& tuple_ids);        arrow::Status ReadNext(std::shared_ptr<arrow::RecordBatch>* out);};Parquet文件读取，结合稀疏索引使用许良坤1、兼容本地文件和afs文件2、null、日期时间需要和写对齐读流程scannode中调用；compaction流程中读parquet时调用  class PARQUET_EXPORT FileReader {    virtual ::arrow::Status GetRecordBatchReader(      const std::vector<int>& row_group_indices,       const std::vector<int>& column_indices,      std::unique_ptr<::arrow::RecordBatchReader>* out) = 0;  // 期望带有page过滤的接口    virtual ::arrow::Status GetRecordBatchReader(      const std::vector<int>& row_group_indices,       const std::vector<std::vector<std::pair<int, int>>>& row_ranges,      const std::vector<int>& column_indices,      std::unique_ptr<::arrow::RecordBatchReader>* out) = 0;  }    parquet读取实现需要继承RecordBatchReader增删peer拉取快照文件许良坤1、文件信息通过文件管理类中的方法获取2、braft::FileAdaptor系列接口实现snapshot拉取3、拉取snapshot完成调用文件管理类方法将文件add到文件管理器迁移增加peer流程min-max索引使用张晰1、使用parquet columnindex中的min-max信息和baikaldb条件计算出需要读取的rowranges2、parquet文件的columnindex信息使用arrow::FileReader中的GetPageIndexReader获取读流程scannode中调用实现接口std::vector<std::vector<std::pair<int,int>>> calc_min_max_index(    std::vector<int> row_group_indices,     std::vector<ExprNode*>& conjuncts);parquet page级过滤张晰1、实现parquet page级过滤实现接口virtual ::arrow::Status GetRecordBatchReader(      const std::vector<int>& row_group_indices,       const std::vector<std::vector<std::pair<int, int>>>& row_ranges,      const std::vector<int>& column_indices,      std::unique_ptr<::arrow::RecordBatchReader>* out) = 0;文件管理、稀疏索引缓存管理于正泉1、实现文件的管理2、稀疏索引缓存；min-max索引缓存？3、lru淘汰4、实现外部获取文件信息、索引信息的接口5、实现外部添加删除文件的接口6、文件版本管理以及文件层级管理class FileManager {    // 获取文件信息接口    // 获取索引信息接口    // 添加文件接口    // 删除文件接口    // 文件版本管理以及层级管理}compaction merge于正泉1、实现内存排序2、实现sorted merge排序3、处理put delete merge4、多种输入场景（有序无序/rocksdb kv/parquet）5、流式输出compaction线程调用调用raftlog kv reader输入/rocksdb kv输入/parquet输入class MergeExecutor {    int init(Options& option);    int get_next(std::shared_ptr<arrow::RecordBatch>* out);privite:    std::vector<RecordBatchReader> _input;}minor compaction于正泉1、定时线程2、选取文件、选取raftlog范围3、生成多种input RecordBatchReader4、将MergeExecutor get_next结果写入parquet writer5、文件命名，版本生成，添加删除文件管理器中文件定时线程调度major compaction于正泉同上rocksdb基准行转列合并到此流程定时线程调度二期支持UNIQUE表merge on read支持region分裂支持rollup支持存算分离原生存储引擎
