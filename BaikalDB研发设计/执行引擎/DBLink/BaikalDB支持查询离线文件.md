# BaikalDB支持查询离线文件

# 背景

- 某些业务数据以AFS离线文件形式存储，存在场景需要将BaikalDB中的业务数据和这些离线数据进行联合查询，为避免数据迁移消耗的资源和人力，BaikalDB需要支持访问AFS离线文件。

# 整体架构

```sql
SELECT tbl_baikaldb.col1, tbl_file.col2
FROM tbl_baikaldb
JOIN tbl_file
ON tbl_baikaldb.id = tbl_file.id
WHERE tbl_baikaldb.col3 > 0 AND tbl_file.col4 > 0 AND tbl_baikaldb.col3 + tbl_file.col4 > 10;
```

## 执行计划

## 执行查询

- Step1: Client发送读请求到Baikaldb；

- Step2: Baikaldb访问BaikalStore获取数据；

- Step3: Baikaldb访问Afs获取数据；

- Step4: Baikaldb处理BaikalStore和Afs的数据后，返回Client；

# 升级点

- 建表

- 查询

   - 元信息获取与缓存

   - AFS Block粒度并行处理

   - 请求构造与返回数据处理

   - Arrow列式执行及MPP加速查询

# 具体实现

## 建表

```cpp
CREATE TABLE `tbl_dblink_file` (
  `event_day` varchar(1024) NOT NULL, /* 分区键 */
  `hour` varchar(1024) NOT NULL,  /* 分区键 */
  `id` bigint(21) NOT NULL ,
  `col1` bigint(21) NOT NULL DEFAULT '0',
  `col2` double NOT NULL ,
  `col3` varchar(1024) NULL 
) ENGINE=Dblink COMMENT='{
    "dblink_info" : {
        "type":"LT_FILE",
        "file_info": {
            "cluster":"afs://your-afs-cluster",
            "path":"/user/cpd_jx/xuliangkun/for_test/federal/tbl_federal_csv",
            "username":"cpd_jx",
            "password":"",
            "partition_fields":["event_day","hour"],
            "format":"CSV",
            "delimiter":"\\t"
        }    
    }
}'
```

- 字段含义:

   - cluster: AFS集群；

   - path: AFS路径，可以是目录，也可以是具体文件；

   - username: AFS账号；

   - password: AFS密码；

   - partition_fields: 分区字段，可为空或包含多个字段，分区字段可以被查询；

      - afs://your-afs-cluster/user/cpd_jx/xx/for_test/tbl_dblink_file/**event_day=20250414**/**hour=11**/subdir/part-0.parquet

      - afs://your-afs-cluster/user/cpd_jx/xx/for_test/tbl_dblink_file/**event_day=20250414**/**hour=11**/part-0.parquet

      - *TODO - 如何判断分区数据是否完整，是否通过__SUCCESS文件判断？*

   - format: 文件格式，支持PARQUET、CSV格式；

   - delimiter: 用于CSV文件，表示每行的字段分隔字符，默认为\t；

- 注意点:

   - 离线文件链接表支持动态增删字段；

   - BaikalDB中的表元信息和底层离线文件表元信息可能不一致:

      - CSV文件: 将每行数据分隔后的字段按顺序填充到BaikalDB的每一列；(*TODO - 比如文件第一行有CSV Schema*）

         - 如果文件中字段不足，补上默认值或NULL；

         - 如果文件中字段过多，忽略多余字段；

      - PARQUET文件:

         - 如果文件中字段不足，补上默认值或NULL；

         - 如果文件中字段过多，忽略多余字段；

   - 底层数据分区目录下如果包含子目录是否递归查询？(不做递归遍历）

      - Hive行为: Hive期望分区子目录下的文件都是数据文件，因此如果包含目录会报错；

## 查询

## 元信息获取与缓存（先不做）

- 底层数据

   - afs://your-afs-cluster/user/cpd_jx/xuliangkun/for_test/tbl_dblink_file/**event_day=20250414**/**hour=11**/part-0.parquet* // event_day=20250414/hour=11共同构成分区1*

   - afs://your-afs-cluster/user/cpd_jx/xuliangkun/for_test/tbl_dblink_file/**event_day=20250414**/**hour=11**/part-1.parquet 

   - afs://your-afs-cluster/user/cpd_jx/xuliangkun/for_test/tbl_dblink_file/**event_day=20250414**/**hour=12**/part-0.parquet *// event_day=20250414/hour=12共同构成分区2*

   - afs://your-afs-cluster/user/cpd_jx/xuliangkun/for_test/tbl_dblink_file/**event_day=20250415**/**hour=11**/part-0.parquet* // event_day=20250415/hour=11共同构成分区3*

- 元信息缓存结构

- AFS文件按照Block粒度（*默认大小为128MB或256MB*）切分，每个Block会被赋值到多个DataNode，分散存储在集群中。

```cpp
// 离线文件表对应的所有分区信息
Cache<FileTableKey, std::vector<PartitionKey>> partition_keys_cache;

// 具体分区信息（Block信息）
Cache<FilePartitionKey, FilePartition> partitions_cache;

struct FileTableKey {
    std::string ns;
    std::string db;
    std::string tbl;
};

struct PartitionKey {
    std::vector<ExprValue> partition_keys;
};

struct FilePartitionKey {
    FileTableKey table_key;
    std::vector<ExprValue> partition_keys; // event_day=20250424/hour=11构成一个分区
};

struct FilePartition {
    std::vector<File> files;
};

struct File {
    std::string relative_path;
    std::vector<Block> blocks;
};

struct Block {
    int64_t offset = -1;
    int64_t length = -1;
};
```

   - 问题:

      - Cache需要能够设置TTL、淘汰机制、并发保护；（*TODO*）

         - 方案一: 调研开源的Cache组件；[https://github.com/facebook/CacheLib](https://github.com/facebook/CacheLib)

         - 方案二: 实现支持TTL的LRU Cache；（✓）

            - 并发保护用DoublyBufferedData结构体还是bthread读写锁？

- 元信息获取

   - 流程: *// 每个Baikaldb都有一个Cache*

      - Step1: Client访问Baikaldb查询离线表；

      - Step2: Baikaldb查询Cache获取表分区信息（*partition_keys_cache*）；

         - Step2.1: 如果Cache不存在表分区信息，则查询AFS并填充Cache；

      - Step3: Baikaldb根据过滤表达式，过滤出满足条件的分区；

         - 对每个分区执行过滤表达式判断是否匹配，是否有性能问题？（*TODO*）

      - Step4: Baikaldb查询Cache获取满足条件的分区的具体信息（*partitions_cache*）；

         - Step4.1: 如果Cache不存在具体分区信息，则查询AFS并填充Cache；

      - Step5: Baikaldb按Block粒度并行访问AFS获取数据；

   - Afs接口（*baidu/inf/afs-api*）

      - 获取目录下的文件名: int Readdir(const char* path, std::vector<DirEntry>* dirents)

      - 获取文件对应的Block信息: int GetFilesBlockLocations(const char* path, std::vector<FileLocation>* locations)

- 元信息缓存手动更新（*TODO -  不需要*）

   - 用户底层文件变更（*例如某个分区增加了新文件*），需要快速感知，此时需要手动刷新缓存；

   - handle refresh_file_table **baikaldb_bns** table_name partitions;（*TODO - 该方式是否合理？*）

      - 由于Cache是缓存在db中，因此需要更新baikaldb_bns下的所有实例；

      - StarRocks手动更新方式: 先更新某个FE缓存，然后在该FE中请求其他FE进行更新；

## 按Block粒度并行查询

*// 未画出JOIN节点*

- BaikalDB按Block粒度读取Afs离线文件数据，提升并发度；

   - 假设一次查询涉及3个Block

      - 将3个Block分到2（*Gflag配置*）个Baikaldb实例执行；

      - 每个Baikaldb实例使用2（*Gflag配置*）个Bthread执行；

- 注意点

   - CSV文件

      - 按行粒度读取；

      - AFS按Block粒度切分文件，单行数据可能被分在两个Block中；

         - 参考Importer处理文件Block方式，上一个Block多读一行，下一个Block不读首行的方式处理单行分割问题；

   - PARQUET文件

      - 按RowGroup粒度读取；

      - 单个RowGroup可能被分在两个Block中；

         - RowGroup::file_offset()接口: 表示该RowGroup距离文件头的偏移量；

         - 如果RowGroup::file_offset()落在该Block中则读取，否则不读取；

## 请求构造与返回数据处理

### 请求构造

- Step1: 根据过滤表达式，获取匹配的分区，及分区包含的Block；

   - PlanRouter中增加file_scan_plan_router()函数，用于计算匹配的分区以及获取本次查询的所有Block信息；

- Step2: 选择多个Baikaldb实例并行访问Afs获取数据，并将Step1中的Block平均分配给这些实例执行；（*非mpp场景不需要，优化对于非join/agg也支持mpp*）

   - SelectManagerNode选择执行Baikaldb实例；（文件并发、block并发是否）

- Step3: SelectManagerNode将请求发送给各个Baikaldb实例执行，并等待返回；

```cpp
struct BlockInfo {
    std::string relative_path;
    int64_t offset = -1;
    int64_t length = -1;
};

class FileScanNode : public ScanNode {
private:
    std::shared_ptr<FileReader> _file_reader; // 访问AFS CSV/PARQUET文件
    std::vector<BlockInfo> _block_infos; // 需要读取Block的信息
    BlockingQueue _blocking_queue; // 用于存储并发获取的AFS数据
};
```

### 返回数据处理

- CSV文件: 将每行数据分隔后的字段按顺序对应到BaikalDB表的每一列；

   - 如果文件中字段不足，则用默认值或NULL替代；

   - 如果文件中字段过多，忽略多余字段；

- PARQUET文件:

   - 如果文件中字段不足，则用默认值或NULL替代；

   - 如果文件中字段过多，忽略多余字段；

- 将返回值依次填入对应的Tuple Slot；

## Arrow列式执行及MPP加速查询

- 涉及离线文件链接表的查询只走列式；

   - 如果需要支持行，需要实现Parquet列转行；

- 支持MPP查询

   - MppAnalyzer::seperate_store_fragment()中对于离线文件链接表场景，对ER节点添加sender_destionations，表示来源于db；

# 优化点

- min-max过滤（*后续可优化*）

# 参考文档

- [https://docs.starrocks.io/zh/docs/data_source/data_lakes/](https://docs.starrocks.io/zh/docs/data_source/data_lakes/)

- [https://www.haiboself.cn/2022/12/04/2.2.9%E7%89%88%E6%9C%ACHive%E5%A4%96%E8%A1%A8%E5%85%83%E6%95%B0%E6%8D%AE%E7%BC%93%E5%AD%98%E5%88%B7%E6%96%B0%E5%8E%9F%E7%90%86/index.html](https://www.haiboself.cn/2022/12/04/2.2.9%E7%89%88%E6%9C%ACHive%E5%A4%96%E8%A1%A8%E5%85%83%E6%95%B0%E6%8D%AE%E7%BC%93%E5%AD%98%E5%88%B7%E6%96%B0%E5%8E%9F%E7%90%86/index.html)

# CR参考

## 逻辑

建表

- 如果有分区列，分区列需要在表字段中；

改表

- 只支持加列、删列；

- 删列不能删分区字段；

查询

- 整体流程

   - Step1: 通过IndexSelector::select_partition_files()函数获取本次需要查询的文件集合；

      - Step1.1: 根据条件过滤需要查询的分区，比如event_day = '20250523' and event_hour = '10'，则只查询event_day=20250523/event_hour=10目录下的文件；

   - Step2：分配离线文件到指定db实例；

      - mpp场景：将文件分配到多个db实例执行离线文件查询，具体参考MppAnalyzer::build_scan_fragment()；

      - 非mpp场景：直接在本db执行离线文件查询；

   - Step3: SelectManagerNode::file_scan_run()函数调度db实例查询离线文件；

- FileScanNode

   - 支持CSV模式、Parquet模式，查询方式和Baikal Importer逻辑类似；

   - CSV模式

      - 按Block并发执行，按100MB切分文件生成Block；

   - Parquet模式

      - 按RowGroup并发执行；

   - 只支持列式；

   - 支持Limit功能；

   - 支持delay fetch功能；

## 性能

元信息获取：（*sz机器访问yinlong集群*）

- 1次文件系统连接时间：100ms ~ 300ms

- 1次元信息获取获取（*read_dir操作*）：60ms ~ 100ms

文件读取：（*sz机器访问wudang集群*）

- 一个block处理时间：（*Block大小100MB*）

   - 获取所有列：6s

- 一个rowgroup处理时间：（*RowGroup大小128MB*）

   - 获取所有列：100s

   - 获取1列：int类型：1s / varchar类型：24s

SQL mpp执行时间：（*sz机器访问wudang集群*）

- 3个实例，每个实例4并发，处理包含3个文件（每个文件760MB）的CSV表，1700w行

   - SELECT count(*) from tbl; 

      - 耗时20s

- 3个实例，每个实例4并发，处理包含3个文件（每个文件710MB）的Parquet表，2200w行

   - SELECT count(int32_col) from tbl; 

      - 耗时6s

   - SELECT count(varchar_col) from tbl；

      - 耗时47s

   - parquet随着处理列数增多时间会增加

## 后续优化点

- afs句柄缓存

- afs文件元信息缓存

- 离线文件缓存

- afs参数调整

# 测试

测试点

- DDL

   - 建表

   - 加列、删列

- DML

   - 列式查询

   - MPP查询

   - 复杂过滤表达式、复杂分区过滤表达式、复杂sql（多join、子查询、聚合、排序等）

   - 大数据量场景（100w+)

参考

```cpp
mysql -h10.24.3.98 -P9760 -uxlk -p -Dxlkdb -c

// DDL
CREATE TABLE `tbl_federal_csv` (
  `event_day` varchar(1024) NOT NULL,
  `hour` varchar(1024) NOT NULL,
  `col1` bigint(21) NOT NULL DEFAULT '0' ,
  `col2` bigint(21) NOT NULL DEFAULT '0' ,
  `col3` bigint(21) NULL
) ENGINE=Dblink COMMENT='{
    "dblink_info" : {
        "type":"LT_FILE",
        "file_info": {
            "cluster":"afs://your-afs-cluster",
            "path":"/user/cpd_jx/xuliangkun/for_test/federal/tbl_federal_csv",
            "username":"cpd_jx",
            "password":"",
            "partition_fields":["event_day","hour"],
            "format":"CSV",
            "delimiter":"\\t"
        }    
    }
}';

ALTER TABLE tbl_federal_csv ADD COLUMN `col4` bigint(21) NOT NULL DEFAULT '7';
ALTER TABLE tbl_federal_csv ADD COLUMN `col5` bigint(21) NOT NULL DEFAULT '8';
ALTER TABLE tbl_federal_csv ADD COLUMN `col6` bigint(21) NOT NULL DEFAULT '9';
ALTER TABLE tbl_federal_csv DROP COLUMN `col5`;
ALTER TABLE tbl_federal_csv DROP COLUMN `event_day`;

CREATE TABLE `tbl_federal_parquet` (
  `event_day` varchar(1024) NOT NULL,
  `hour` varchar(1024) NOT NULL,
  `col1` bigint(21) NOT NULL DEFAULT '0' ,
  `col2` bigint(21) NOT NULL DEFAULT '0' ,
  `col3` bigint(21) NOT NULL DEFAULT '0'
) ENGINE=Dblink COMMENT='{
    "dblink_info" : {
        "type":"LT_FILE",
        "file_info": {
            "cluster":"afs://your-afs-cluster",
            "path":"/user/cpd_jx/xuliangkun/for_test/federal/tbl_federal_parquet",
            "username":"cpd_jx",
            "password":"",
            "partition_fields":["event_day","hour"],
            "format":"PARQUET"
        }    
    }
}';

CREATE TABLE `tbl_federal_no_partition` (
  `col1` bigint(21) NOT NULL DEFAULT '0' ,
  `col2` bigint(21) NOT NULL DEFAULT '0' ,
  `col3` bigint(21) NOT NULL DEFAULT '0'
) ENGINE=Dblink COMMENT='{
    "dblink_info" : {
        "type":"LT_FILE",
        "file_info": {
            "cluster":"afs://your-afs-cluster",
            "path":"/user/cpd_jx/xuliangkun/for_test/federal/tbl_federal_no_partition",
            "username":"cpd_jx",
            "password":"",
            "partition_fields":[],
            "format":"PARQUET"
        }    
    }
}';

CREATE TABLE `tbl_federal_no_partition_field` (
  `col1` bigint(21) NOT NULL DEFAULT '0' ,
  `col2` bigint(21) NOT NULL DEFAULT '0' ,
  `col3` bigint(21) NOT NULL DEFAULT '0'
) ENGINE=Dblink COMMENT='{
    "dblink_info" : {
        "type":"LT_FILE",
        "file_info": {
            "cluster":"afs://your-afs-cluster",
            "path":"/user/cpd_jx/xuliangkun/for_test/federal/tbl_federal_no_partition_field",
            "username":"cpd_jx",
            "password":"",
            "partition_fields":["event_day"],
            "format":"CSV",
            "delimiter":"\\t"
        }    
    }
}';

// baikaldb
CREATE TABLE `tbl_baikaldb` (
  `id` int(11) NOT NULL AUTO_INCREMENT ,
  `event_day` varchar(1024) NOT NULL ,
  `col4` bigint(21) NOT NULL DEFAULT '0' ,
  `col5` bigint(21) NOT NULL DEFAULT '0' ,
  `col6` bigint(21) NOT NULL DEFAULT '0' ,
 PRIMARY KEY (`id`) COMMENT '{"index_state":"IS_PUBLIC", "hint_status":"IHS_NORMAL"}'
) ENGINE=Rocksdb DEFAULT CHARSET=gbk AVG_ROW_LENGTH=200 COMMENT='{"resource_tag":"e0", "replica_num":3, "region_split_lines":5242880, "namespace":"PVBACK_XLK"}';

insert into tbl_baikaldb (event_day, col4, col5, col6) values ('20250513', 3, 33, 333);
insert into tbl_baikaldb (event_day, col4, col5, col6) values ('20250513', 4, 44, 444);
insert into tbl_baikaldb (event_day, col4, col5, col6) values ('20250514', 5, 55, 555);
insert into tbl_baikaldb (event_day, col4, col5, col6) values ('20250515', 6, 66, 666);
insert into tbl_baikaldb (event_day, col4, col5, col6) values ('20250515', 7, 77, 777);

// dblink mysql
CREATE TABLE `tbl_mysql` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `event_day` varchar(1024) NOT NULL ,
  `col4` bigint(21) NOT NULL DEFAULT '0' ,
  `col5` bigint(21) NOT NULL DEFAULT '0' ,
  `col6` bigint(21) NOT NULL DEFAULT '0' ,
 PRIMARY KEY (`id`) COMMENT '{"index_state":"IS_PUBLIC", "hint_status":"IHS_NORMAL"}'
);
insert into tbl_mysql (event_day, col4, col5, col6) values ('20250513', 3, 33, 3333);
insert into tbl_mysql (event_day, col4, col5, col6) values ('20250513', 4, 44, 4444);
insert into tbl_mysql (event_day, col4, col5, col6) values ('20250514', 5, 55, 5555);
insert into tbl_mysql (event_day, col4, col5, col6) values ('20250515', 6, 66, 6666);
insert into tbl_mysql (event_day, col4, col5, col6) values ('20250515', 7, 77, 7777);

CREATE TABLE `tbl_mysql` (
) ENGINE=Dblink COMMENT='{
    "dblink_info": {
        "type":"LT_MYSQL", 
        "mysql_info": {
            "addr":"10.12.187.120:3306",
            "username":"xlk",
            "password":"",
            "database_name":"xlkdb",
            "table_name":"tbl_mysql",
            "charset":"UTF8"
        }
    }
}';

// DML
INSERT INTO tbl_federal_csv (event_day, hour, col1) values ('20250521', 10, 7);
DELETE FROM tbl_federal_csv WHERE event_day = '20250521';
UPDATE tbl_federal_csv SET col1 = 8 WHERE event_day = '20250521';

// SELECT
/*{"exec":"row"}*/SELECT * FROM tbl_federal_csv WHERE event_day = '20250521';

/*{"mpp":true}*/SELECT * FROM tbl_federal_csv WHERE event_day = '20250521';
/*{"mpp":true}*/SELECT event_day, hour, col2, col3 FROM tbl_federal_csv WHERE event_day = '20250521';
/*{"mpp":true}*/SELECT event_day, hour, col2, col3 FROM tbl_federal_csv WHERE event_day = '20250521' AND col2 = 33;
/*{"mpp":true}*/SELECT event_day, hour, col2, col3 FROM tbl_federal_csv WHERE event_day > '20250520' AND col2 >= 11 and col2 < 33;
/*{"mpp":true}*/select * from tbl_federal_csv where event_day in ('20250520', 20250519) AND hour = 10;
/*{"mpp":true}*/select * from tbl_federal_csv where event_day in ('20250520', 20250519) OR hour = 10;

// AGG
/*{"mpp":true}*/SELECT event_day, hour, COUNT(*), SUM(col2) as sum_col2, AVG(col3), MAX(col3) 
FROM tbl_federal_csv 
WHERE event_day IN ('20250519', 20250521) 
GROUP BY event_day, hour
ORDER BY sum_col2;

// JOIN
/*{"mpp":true}*/SELECT * FROM tbl_federal_csv t1
JOIN tbl_federal_csv t2
ON t1.event_day = t2.event_day and t1.hour = t2.hour
WHERE t1.event_day = '20250521';

/*{"mpp":true}*/SELECT * FROM tbl_federal_csv t1
JOIN tbl_baikaldb t2
ON t1.event_day = t2.event_day
WHERE t1.event_day = '20250521';

/*{"mpp":true}*/SELECT * FROM tbl_federal_csv t1
JOIN tbl_mysql t2
ON t1.event_day = t2.event_day
WHERE t1.event_day = '20250521';

/*{"mpp":true}*/SELECT * FROM tbl_federal_csv t1
JOIN tbl_mysql t2
ON t1.event_day = t2.event_day
JOIN tbl_baikaldb t3
ON t1.event_day = t3.event_day
WHERE t1.event_day = '20250521';

/*{"mpp":true}*/SELECT * FROM tbl_federal_csv t1
JOIN tbl_baikaldb t2
ON t1.event_day = t2.event_day
JOIN tbl_mysql t3
ON t1.event_day = t3.event_day
WHERE t1.event_day = '20250521';

/*{"mpp":true}*/SELECT * FROM tbl_baikaldb t1
JOIN tbl_federal_csv t2
ON t1.event_day = t2.event_day
JOIN tbl_mysql t3
ON t1.event_day = t3.event_day
WHERE t1.event_day = '20250521';

/*{"mpp":true}*/SELECT * FROM tbl_mysql t1
JOIN tbl_baikaldb t2
ON t1.event_day = t2.event_day
WHERE t1.event_day = '20250521';

/*{"mpp":true}*/SELECT * FROM tbl_mysql t1
JOIN tbl_baikaldb t2
ON t1.event_day = t2.event_day
JOIN tbl_federal_csv t3
ON t1.event_day = t3.event_day
WHERE t1.event_day = '20250521';

/*{"mpp":true}*/SELECT t1.* FROM tbl_mysql t1
JOIN (
    SELECT * FROM tbl_baikaldb t2
    JOIN tbl_federal_csv t3
    ON t2.event_day = t3.event_day
) ot2
ON t1.event_day = ot2.event_day
WHERE t1.event_day = '20250521';

/*{"mpp":true}*/SELECT * 
FROM (
    SELECT t1.* FROM tbl_federal_csv t1
    JOIN tbl_mysql t2
    ON t1.event_day = t2.event_day
) ot1
JOIN (
    SELECT t2.* FROM tbl_baikaldb t2
    JOIN tbl_federal_csv t3
    ON t2.event_day = t3.event_day
) ot2
ON ot1.event_day = ot2.event_day
WHERE ot1.event_day = '20250521';

/*{"mpp":true}*/SELECT * 
FROM (
    SELECT t1.* FROM tbl_federal_csv t1
    JOIN (
        SELECT t3.event_day FROM tbl_mysql t2
        JOIN tbl_federal_csv t3
        ON t2.event_day = t3.event_day) t4
    ON t1.event_day = t4.event_day
) ot1
JOIN (
    SELECT t2.* FROM tbl_baikaldb t2
    JOIN (
        SELECT t3.event_day FROM tbl_mysql t2
        JOIN tbl_federal_csv t3
        ON t2.event_day = t3.event_day) t5
    ON t2.event_day = t5.event_day
) ot2
ON ot1.event_day = ot2.event_day
WHERE ot1.event_day = '20250521';

/*{"mpp":true}*/SELECT * FROM tbl_federal_csv t1
JOIN tbl_baikaldb t2
ON t1.event_day = t2.event_day
JOIN  tbl_mysql t3
ON t1.event_day = t3.event_day;

// SUBQUERY
/*{"mpp":true}*/SELECT * FROM (SELECT event_day, hour, col2, col3 FROM tbl_federal_csv WHERE event_day = '20250521') t1 WHERE t1.hour IN ('10', '12');
/*{"mpp":true}*/SELECT event_day, col2, col3 FROM tbl_federal_csv WHERE event_day IN (SELECT event_day FROM tbl_federal_csv WHERE event_day IN ('20250521', '20250520'));
// 不支持列式的场景先报错
/*{"mpp":true}*/SELECT event_day, col2, col3 FROM tbl_federal_csv t1 WHERE '20250422' != (SELECT event_day FROM tbl_federal_csv t2 WHERE t1.event_day = t2.event_day LIMIT 1);

// UNION
/*{"mpp":true}*/SELECT * FROM tbl_federal_csv WHERE event_day = '20250521'
UNION
SELECT * FROM tbl_federal_csv WHERE event_day = '20250521';

/*{"mpp":true}*/SELECT * FROM tbl_federal_csv WHERE event_day = '20250521'
UNION ALL
SELECT * FROM tbl_federal_csv WHERE event_day = '20250520';
```

