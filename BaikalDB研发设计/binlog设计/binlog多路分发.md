# binlog多路分发

### 一、需求

1. 单binlog多partition情况下，一个事务包含多个userid，分发到binlog的多个partition

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/binlog%E8%AE%BE%E8%AE%A1/resources/binlog%E5%A4%9A%E8%B7%AF%E5%88%86%E5%8F%91_image_001.png)

表t1的binlog根据userid进行分区，u1，u3属于分区P0，u2，u4属于分区P1，commit时：

- (u1,v1),(u3,v3)发往P0

- (u2,v2),(u4,v4)发往P1

2. 单table可以link多个binlog，每个binlog可以有自己的parition公式，这种表需要复制给多个binlog

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/binlog%E8%AE%BE%E8%AE%A1/resources/binlog%E5%A4%9A%E8%B7%AF%E5%88%86%E5%8F%91_image_002.png)

表t1分表link了分区binlog1，普通binlog2，u1，u3属于分区P0，u2，u4属于分区P1，commit时：

- (u1,v1),(u3,v3)发往binlog1的P0

- (u2,v2),(u4,v4)发往binlog1的P1

- (u1,v1),(u2,v2),(u3,v3),(u4,v4)发往binlog2

3. repl表特殊处理，凡是分发和复制的场景，第一条是repl表的，都需要复制到不同的binlog或者不同的partition

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/binlog%E8%AE%BE%E8%AE%A1/resources/binlog%E5%A4%9A%E8%B7%AF%E5%88%86%E5%8F%91_image_003.png)

4. 同一个事务拆分到不同binlog的prewrite tso不一样，binlog-cf fifo全局按照tso有序

5. where (userid,planid,unitid,ideaid) in ((xx,xx,xx,xx),(yy,yy,yy,yy),...) 按userid的partition拆分减少冗余的filter

### 二、实现

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/binlog%E8%AE%BE%E8%AE%A1/resources/binlog%E5%A4%9A%E8%B7%AF%E5%88%86%E5%8F%91_image_004.png)

get_tso：count为partationlog个数

```cpp
// pb
message BinlogInfo {
    repeated int64 target_table_ids = 1;
    optional int64 binlog_table_id = 2; // binlog表自己不设置
    repeated FieldInfo link_field  = 3;
    optional bool partition_is_same_hit = 4; // 普通表和binlog表分区方式不一样的hit
};
/*
    普通表    binlog表
    不分区     不分区    binlog分发无需处理分区
    分区       不分区    binlog分发无需处理分区
    不分区      分区     binlog分发必须处理分区
    分区        分区     binlog分发在分区方式一样时可以简化处理，默认分区认为一样，通过partition_is_same_hit显示指定 
*/
message SchemaInfo {
    optional int64 table_id                 = 1;
    ......
    optional bool partition_is_same_hit     = 48;
    repeated BinlogInfo    binlog_infos     = 49;
};

struct PartationBinlog {
    SmartTable        table_info = nullptr;
    int64_t           start_ts = -1;
    int64_t           commit_ts = -1;
    pb::RegionInfo        binlog_region;
    pb::PrewriteValue     binlog_value;
    std::set<std::string> db_tables;
    TimeCost              binlog_prewrite_time;
    uint64_t              partition_key;
    int64_t               binlog_row_cnt = 0;
    std::set<uint64_t>    signs;
 };

typedef std::shared_ptr<PartationBinlog> SmartPartationBinlog;

struct BinlogInfo {
    SmartTable       binlog_table_info = nullptr;
    std::map<int64_t, SmartPartationBinlog> binlog_by_partarion;
};
class BinlogContext {
      ......
SmartRecord           _repl_mark_record;
int                   _tso_count = 0;
    // binlog_table_id-->Binlog
std::map<int64_t,BinlogInfo> _table_binlogs;
};

message TableMutation {
    optional int64 table_id        = 1;
    ....
    optional bool is_repl_mark     = 8; // 双向同步数据标记，用于capturer过滤
}
```

repl_mark表以GFLAGS_twoway_repl_mark_prefix作为前缀判断，同时binlog.proto增加is_repl_mark标记用于baikaldb的capturer过滤双向同步binlog

watt订阅单个binlog_table，当watt订阅的多个表同时link了多个binlog_table，watt需要决定是订阅哪一个binlog_table，决定方式是watt订阅的所有表的公共binlog_table

举例：

1. t1,t2,t3表link到binlog_1，t2,t3,tt4表link到binlog_2，t2,t3表同时link到两个binlog

2. 那么watt订阅t1,t2,t3表时选取binlog_1，订阅t2,t3,t4时选取binlog_2

3. watt订阅t2,t3表时会从binlog_1/binlog_2中选一个partition_num最小的，如果多个最小的选第一个(binlogid小的)

### 三、测试

1. 覆盖所有DML语句，insert，insert on duplicate update、replace、delete、update

2. 覆盖表包含局部索引和全局索引

3. 覆盖单语句事务和多语句事务

4. 覆盖普通表和binlog表不同分区场景

5. 兼容老逻辑

普通表binlog表分区是否一样不分区不分区-不分区分区-分区不分区-分区分区分区方式一样分区分区分区方式不一样

**link操作**：

```cpp
handle link_binlog DBName  TableName  binlogDBName  binlogTableName [link_field_name partition_is_same_hint] 
handle unlink_binlog DBName TableName  binlogDBName  binlogTableName  
```

- DBName: 普通表库名

- TableName：普通表表名

- binlogDBName：binlog表库名

- binlogTableName：binlog表名

- link_field_name：binlog表分区使用的普通表字段名，binlog分区必须

- partition_is_same_hint：binlog表和普通表都是分区表时，该字段标示分区方式是否一样

```sql
// 普通表不分区
CREATE TABLE `t1` (
  `userid` bigint(20) NOT NULL ,
  `age` bigint(20) NOT NULL DEFAULT '0' ,
  `name` varchar(20) NOT NULL DEFAULT '0' ,
 PRIMARY KEY (`userid`)
) ENGINE=Rocksdb DEFAULT CHARSET=utf8 AVG_ROW_LENGTH=50 COMMENT='{"resource_tag":"TT", "replica_num":3, "region_split_lines":2097152, "region_num":3, "namespace":"FENGCHAO"}';

// 普遍分区32分片
CREATE TABLE `t2` (
  `userid` bigint(20) NOT NULL ,
  `age` bigint(20) NOT NULL DEFAULT '0' ,
  `name` varchar(20) NOT NULL DEFAULT '0' ,
 PRIMARY KEY (`userid`)
) ENGINE=Rocksdb DEFAULT CHARSET=utf8 AVG_ROW_LENGTH=50 COMMENT='{"resource_tag":"TT", "replica_num":3, "region_split_lines":2097152, "region_num":3, "namespace":"FENGCHAO"}'
PARTITION BY HASH ((((userid & 0x700) >> 6) + (userid & 3))) 
PARTITIONS 32;

// 普通表不分区有全局索引
CREATE TABLE `t3` (
  `userid` bigint(20) NOT NULL ,
  `age` bigint(20) NOT NULL DEFAULT '0' ,
  `name` varchar(20) NOT NULL DEFAULT '0' ,
  `class` bigint(20) NOT NULL DEFAULT '0' ,
 PRIMARY KEY (`userid`),
 KEY GLOBAL `idx_class` (`userid`, `class`)
) ENGINE=Rocksdb DEFAULT CHARSET=utf8 AVG_ROW_LENGTH=50 COMMENT='{"resource_tag":"TT", "replica_num":3, "region_split_lines":2097152, "region_num":3, "namespace":"FENGCHAO"}';
 
 // 普通表有分区有全局索引
 CREATE TABLE `t4` (
  `userid` bigint(20) NOT NULL ,
  `age` bigint(20) NOT NULL DEFAULT '0' ,
  `name` varchar(20) NOT NULL DEFAULT '0' ,
  `class` bigint(20) NOT NULL DEFAULT '0' ,
 PRIMARY KEY (`userid`),
 KEY GLOBAL `idx_class` (`userid`, `class`)
) ENGINE=Rocksdb DEFAULT CHARSET=utf8 AVG_ROW_LENGTH=50 COMMENT='{"resource_tag":"TT", "replica_num":3, "region_split_lines":2097152, "region_num":3, "namespace":"FENGCHAO"}'
PARTITION BY HASH ((((userid & 0x700) >> 6) + (userid & 3))) 
PARTITIONS 32;
 
 // // binlog表不分区
 CREATE TABLE `t_binlog` (
  `ts` bigint(20) NOT NULL ,
  `txn_id` bigint(20) NOT NULL DEFAULT '0' ,
  `binlog_type` bigint(20) NOT NULL DEFAULT '0' ,
  `partition_key` bigint(20) NOT NULL DEFAULT '0' ,
  `start_ts` bigint(20) NOT NULL DEFAULT '0' ,
  `primary_region_id` bigint(20) NOT NULL DEFAULT '0' ,
  `binlog_region_id` bigint(20) NOT NULL DEFAULT '0' ,
  `binlog_row_cnt` bigint(20) NOT NULL DEFAULT '1' ,
  `user_name` varchar(1024) NULL ,
  `user_ip` varchar(1024) NULL ,
  `db_tables` varchar(1024) NULL ,
  `signs` varchar(1024) NULL ,
 PRIMARY KEY (`ts`)
) ENGINE=Binlog DEFAULT CHARSET=utf8 AVG_ROW_LENGTH=50 COMMENT='{"resource_tag":"TT", "replica_num":3, "region_split_lines":2097152, "region_num":3, "namespace":"FENGCHAO"}';

// binlog表分区32分片
CREATE TABLE `p1_binlog` (
  `ts` bigint(20) NOT NULL ,
  `txn_id` bigint(20) NOT NULL DEFAULT '0' ,
  `binlog_type` bigint(20) NOT NULL DEFAULT '0' ,
  `partition_key` bigint(20) NOT NULL DEFAULT '0' ,
  `start_ts` bigint(20) NOT NULL DEFAULT '0' ,
  `primary_region_id` bigint(20) NOT NULL DEFAULT '0' ,
  `binlog_region_id` bigint(20) NOT NULL DEFAULT '0' ,
  `binlog_row_cnt` bigint(20) NOT NULL DEFAULT '1' ,
  `user_name` varchar(1024) NULL ,
  `user_ip` varchar(1024) NULL ,
  `db_tables` varchar(1024) NULL ,
  `signs` varchar(1024) NULL ,
 PRIMARY KEY (`ts`)
) ENGINE=Binlog DEFAULT CHARSET=utf8 AVG_ROW_LENGTH=50 COMMENT='{"resource_tag":"TT", "replica_num":3, "region_split_lines":2097152, "region_num":3, "namespace":"FENGCHAO"}'
PARTITION BY HASH ((((partition_key & 0x700) >> 6) + (partition_key & 3))) 
PARTITIONS 32;

// binlog表分区16分片
CREATE TABLE `p2_binlog` (
  `ts` bigint(20) NOT NULL ,
  `txn_id` bigint(20) NOT NULL DEFAULT '0' ,
  `binlog_type` bigint(20) NOT NULL DEFAULT '0' ,
  `partition_key` bigint(20) NOT NULL DEFAULT '0' ,
  `start_ts` bigint(20) NOT NULL DEFAULT '0' ,
  `primary_region_id` bigint(20) NOT NULL DEFAULT '0' ,
  `binlog_region_id` bigint(20) NOT NULL DEFAULT '0' ,
  `binlog_row_cnt` bigint(20) NOT NULL DEFAULT '1' ,
  `user_name` varchar(1024) NULL ,
  `user_ip` varchar(1024) NULL ,
  `db_tables` varchar(1024) NULL ,
  `signs` varchar(1024) NULL ,
 PRIMARY KEY (`ts`) COMMENT '{"index_state":"IS_PUBLIC", "hint_status":"IHS_NORMAL"}'
) ENGINE=Binlog DEFAULT CHARSET=utf8 AVG_ROW_LENGTH=50 COMMENT='{"resource_tag":"TT", "replica_num":3, "region_split_lines":2097152, "region_num":3, "namespace":"FENGCHAO"}'
PARTITION BY HASH ((((partition_key & 0x700) >> 6) + (partition_key & 3))) 
PARTITIONS 16;

CREATE TABLE `t_binlog_only` (
  `userid` bigint(20) NOT NULL ,
  `age` bigint(20) NOT NULL DEFAULT '0' ,
  `name` varchar(20) NOT NULL DEFAULT '0' ,
 PRIMARY KEY (`userid`)
) ENGINE=Rocksdb DEFAULT CHARSET=utf8 AVG_ROW_LENGTH=50 COMMENT='{"resource_tag":"TT", "replica_num":3, "region_split_lines":2097152, "region_num":3, "namespace":"FENGCHAO"}';
handle link_binlog txn_test t_binlog_only txn_test t_binlog;

CREATE TABLE `p1_binlog_only` (
  `userid` bigint(20) NOT NULL ,
  `age` bigint(20) NOT NULL DEFAULT '0' ,
  `name` varchar(20) NOT NULL DEFAULT '0' ,
 PRIMARY KEY (`userid`)
) ENGINE=Rocksdb DEFAULT CHARSET=utf8 AVG_ROW_LENGTH=50 COMMENT='{"resource_tag":"TT", "replica_num":3, "region_split_lines":2097152, "region_num":3, "namespace":"FENGCHAO"}';
handle link_binlog txn_test p1_binlog_only txn_test p1_binlog userid true;

CREATE TABLE `p2_binlog_only` (
  `userid` bigint(20) NOT NULL ,
  `age` bigint(20) NOT NULL DEFAULT '0' ,
  `name` varchar(20) NOT NULL DEFAULT '0' ,
 PRIMARY KEY (`userid`)
) ENGINE=Rocksdb DEFAULT CHARSET=utf8 AVG_ROW_LENGTH=50 COMMENT='{"resource_tag":"TT", "replica_num":3, "region_split_lines":2097152, "region_num":3, "namespace":"FENGCHAO"}';
handle link_binlog txn_test p2_binlog_only txn_test p2_binlog userid false;
```

#### 3.1 普通表和binlog表都不分区

```sql
handle link_binlog txn_test t1 txn_test t_binlog;

// 单语句
insert into t1(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
replace into t1(userid,age,name) values(2,2,'lxb'),(630152,2,'test');
insert into t1(userid,age,name) values(2,2,'lxb'),(630152,2,'test') on duplicate key update age = age + 10;
update t1 set age=age+999 where userid in (1, 2, 630152);
delete from t1 where userid in (1, 2, 630152);

// 多语句
begin;
insert into t1(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
replace into t1(userid,age,name) values(2,2,'lxb'),(630152,2,'test');
insert into t1(userid,age,name) values(2,2,'lxb'),(630152,2,'test') on duplicate key update age = age + 10;
update t1 set age=age+999 where userid in (1, 2, 630152);
delete from t1 where userid in (1, 2, 630152);
commit;

// 普通表不分区有全局索引
handle link_binlog txn_test t3 txn_test t_binlog;
// 单语句
insert into t3(userid,age,name,class) values(1,1,'lxb', 1),(630152,2,'test',2);
insert into t_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
replace into t3(userid,age,name,class) values(2,2,'lxb',1),(630152,2,'test',2);
insert into t3(userid,age,name,class) values(2,2,'lxb',2),(630152,2,'test',2) on duplicate key update age = age + 10;
update t3 set age=age+999 where userid in (1, 2, 630152);
delete from t3 where userid in (1, 2, 630152);
delete from t_binlog_only where userid in (1, 2, 630152);

// 多语句
begin;
insert into t3(userid,age,name,class) values(1,1,'lxb',1),(630152,2,'test',1);
insert into t_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
replace into t3(userid,age,name,class) values(2,2,'lxb',1),(630152,2,'test',1);
insert into t3(userid,age,name) values(2,2,'lxb',2),(630152,2,'test',2) on duplicate key update age = age + 10;
update t3 set age=age+999 where userid in (1, 2, 630152);
delete from t3 where userid in (1, 2, 630152);
delete from t_binlog_only where userid in (1, 2, 630152);
commit;

// 多表多语句
begin;
insert into t1(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into t3(userid,age,name,class) values(1,1,'lxb',1),(630152,2,'test',1);
update t1 set age=age+999 where userid in (1, 2, 630152);
update t3 set age=age+999 where userid in (1, 2, 630152);
delete from t3 where userid in (1, 2, 630152);
delete from t1 where userid in (1, 2, 630152);
commit;

```

#### 3.2 普通表不分区binlog表分区

```sql
handle link_binlog txn_test t1 txn_test p1_binlog userid false;

// 单语句
insert into t1(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into t_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into p1_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
replace into t1(userid,age,name) values(2,2,'lxb'),(630152,2,'test');
insert into t1(userid,age,name) values(2,2,'lxb'),(630152,2,'test') on duplicate key update age = age + 10;
update t1 set age=age+999 where userid in (1, 2, 630152);
update t_binlog_only set age=age+999 where userid in (1, 2, 630152);
delete from t1 where userid in (1, 2, 630152);
delete from t_binlog_only where userid in (1, 2, 630152);
delete from p1_binlog_only where userid in (1, 2, 630152);

// 多语句
begin;
insert into t1(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into t_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into p1_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
replace into t1(userid,age,name) values(2,2,'lxb'),(630152,2,'test');
insert into t1(userid,age,name) values(2,2,'lxb'),(630152,2,'test') on duplicate key update age = age + 10;
update t1 set age=age+999 where userid in (1, 2, 630152);
delete from t1 where userid in (1, 2, 630152);
delete from t_binlog_only where userid in (1, 2, 630152);
delete from t_binlog_only where userid in (1, 2, 630152);
commit;

// 普通表不分区有全局索引
handle link_binlog txn_test t3 txn_test p1_binlog userid false;

// 单语句
insert into t3(userid,age,name,class) values(1,1,'lxb', 1),(630152,2,'test',2);
replace into t3(userid,age,name,class) values(2,2,'lxb',1),(630152,2,'test',2);
insert into t3(userid,age,name,class) values(2,2,'lxb',2),(630152,2,'test',2) on duplicate key update age = age + 10;
update t3 set age=age+999 where userid in (1, 2, 630152);
delete from t3 where userid in (1, 2, 630152);

// 多语句
begin;
insert into t3(userid,age,name,class) values(1,1,'lxb',1),(630152,2,'test',1);
replace into t3(userid,age,name,class) values(2,2,'lxb',1),(630152,2,'test',1);
insert into t_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into p1_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into t3(userid,age,name) values(2,2,'lxb',2),(630152,2,'test',2) on duplicate key update age = age + 10;
update t3 set age=age+999 where userid in (1, 2, 630152);
delete from t3 where userid in (1, 2, 630152);
delete from t_binlog_only where userid in (1, 2, 630152);
delete from p1_binlog_only where userid in (1, 2, 630152);
commit;

// 多表多语句
begin;
insert into t1(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into t_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into p1_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into t3(userid,age,name,class) values(1,1,'lxb',1),(630152,2,'test',1);
update t1 set age=age+999 where userid in (1, 2, 630152);
update t3 set age=age+999 where userid in (1, 2, 630152);
delete from t3 where userid in (1, 2, 630152);
delete from t1 where userid in (1, 2, 630152);
delete from t_binlog_only where userid in (1, 2, 630152);
delete from p1_binlog_only where userid in (1, 2, 630152);
commit;
```

#### 3.3 普通表分区binlog表不分区

```sql
handle link_binlog txn_test t2 txn_test t_binlog;

// 单语句
insert into t2(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into t_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into p1_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
replace into t2(userid,age,name) values(2,2,'lxb'),(630152,2,'test');
insert into t2(userid,age,name) values(2,2,'lxb'),(630152,2,'test') on duplicate key update age = age + 10;
update t2 set age=age+999 where userid in (1, 2, 630152);
delete from t2 where userid in (1, 2, 630152);
delete from t_binlog_only where userid in (1, 2, 630152);
delete from p1_binlog_only where userid in (1, 2, 630152);

// 多语句
begin;
insert into t2(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
replace into t2(userid,age,name) values(2,2,'lxb'),(630152,2,'test');
insert into t_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into p1_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into t2(userid,age,name) values(2,2,'lxb'),(630152,2,'test') on duplicate key update age = age + 10;
update t2 set age=age+999 where userid in (1, 2, 630152);
delete from t2 where userid in (1, 2, 630152);
delete from t_binlog_only where userid in (1, 2, 630152);
delete from p1_binlog_only where userid in (1, 2, 630152);
commit;

// 普通表分区有全局索引
handle link_binlog txn_test t4 txn_test t_binlog;

// 单语句
insert into t4(userid,age,name,class) values(1,1,'lxb', 1),(630152,2,'test',2);
replace into t4(userid,age,name,class) values(2,2,'lxb',1),(630152,2,'test',2);
insert into t4(userid,age,name,class) values(2,2,'lxb',2),(630152,2,'test',2) on duplicate key update age = age + 10;
update t4 set age=age+999 where userid in (1, 2, 630152);
delete from t4 where userid in (1, 2, 630152);

// 多语句
begin;
insert into t4(userid,age,name,class) values(1,1,'lxb',1),(630152,2,'test',1);
replace into t4(userid,age,name,class) values(2,2,'lxb',1),(630152,2,'test',1);
insert into t_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into p1_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into t4(userid,age,name) values(2,2,'lxb',2),(630152,2,'test',2) on duplicate key update age = age + 10;
update t4 set age=age+999 where userid in (1, 2, 630152);
delete from t4 where userid in (1, 2, 630152);
delete from t_binlog_only where userid in (1, 2, 630152);
delete from p1_binlog_only where userid in (1, 2, 630152);
commit;

// 多表多语句
begin;
insert into t2(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into t4(userid,age,name,class) values(1,1,'lxb',1),(630152,2,'test',1);
insert into t_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into p1_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
update t2 set age=age+999 where userid in (1, 2, 630152);
update t4 set age=age+999 where userid in (1, 2, 630152);
delete from t2 where userid in (1, 2, 630152);
delete from t4 where userid in (1, 2, 630152);
delete from t_binlog_only where userid in (1, 2, 630152);
delete from p1_binlog_only where userid in (1, 2, 630152);
commit;
```

#### 3.4 普通表分区binlog分区切分区方式一样

```sql
handle link_binlog txn_test t2 txn_test p1_binlog userid true;

// 单语句
insert into t2(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
replace into t2(userid,age,name) values(2,2,'lxb'),(630152,2,'test');
insert into t_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into p1_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into t2(userid,age,name) values(2,2,'lxb'),(630152,2,'test') on duplicate key update age = age + 10;
update t2 set age=age+999 where userid in (1, 2, 630152);
delete from t2 where userid in (1, 2, 630152);
delete from t_binlog_only where userid in (1, 2, 630152);
delete from p1_binlog_only where userid in (1, 2, 630152);

// 多语句
begin;
insert into t2(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
replace into t2(userid,age,name) values(2,2,'lxb'),(630152,2,'test');
insert into t_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into p1_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into t2(userid,age,name) values(2,2,'lxb'),(630152,2,'test') on duplicate key update age = age + 10;
update t2 set age=age+999 where userid in (1, 2, 630152);
delete from t2 where userid in (1, 2, 630152);
delete from t_binlog_only where userid in (1, 2, 630152);
delete from p1_binlog_only where userid in (1, 2, 630152);
commit;

// 普通表分区有全局索引
handle link_binlog txn_test t4 txn_test p1_binlog userid true;

// 单语句
insert into t4(userid,age,name,class) values(1,1,'lxb', 1),(630152,2,'test',2);
replace into t4(userid,age,name,class) values(2,2,'lxb',1),(630152,2,'test',2);
insert into t4(userid,age,name,class) values(2,2,'lxb',2),(630152,2,'test',2) on duplicate key update age = age + 10;
update t4 set age=age+999 where userid in (1, 2, 630152);
delete from t4 where userid in (1, 2, 630152);

// 多语句
begin;
insert into t4(userid,age,name,class) values(1,1,'lxb',1),(630152,2,'test',1);
replace into t4(userid,age,name,class) values(2,2,'lxb',1),(630152,2,'test',1);
insert into t_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into p1_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into t4(userid,age,name,class) values(2,2,'lxb',2),(630152,2,'test',2) on duplicate key update age = age + 10;
update t4 set age=age+999 where userid in (1, 2, 630152);
delete from t4 where userid in (1, 2, 630152);
delete from t_binlog_only where userid in (1, 2, 630152);
delete from p1_binlog_only where userid in (1, 2, 630152);
commit;

// 多表多语句
begin;
insert into t2(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into t4(userid,age,name,class) values(1,1,'lxb',1),(630152,2,'test',1);
insert into t_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into p1_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
update t2 set age=age+999 where userid in (1, 2, 630152);
update t4 set age=age+999 where userid in (1, 2, 630152);
delete from t2 where userid in (1, 2, 630152);
delete from t4 where userid in (1, 2, 630152);
delete from t_binlog_only where userid in (1, 2, 630152);
delete from p1_binlog_only where userid in (1, 2, 630152);
commit;
```

#### 3.5 普通表分区binlog表分区分区方式不一样

```sql
handle link_binlog txn_test t2 txn_test p2_binlog userid false;

// 单语句
insert into t2(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
replace into t2(userid,age,name) values(2,2,'lxb'),(630152,2,'test');
insert into t2_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into p2_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into t2(userid,age,name) values(2,2,'lxb'),(630152,2,'test') on duplicate key update age = age + 10;
update t2 set age=age+999 where userid in (1, 2, 630152);
delete from t2 where userid in (1, 2, 630152);
delete from t2_binlog_only where userid in (1, 2, 630152);
delete from p2_binlog_only where userid in (1, 2, 630152);

// 多语句
begin;
insert into t2(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
replace into t2(userid,age,name) values(2,2,'lxb'),(630152,2,'test');
insert into t2_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into p2_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into t2(userid,age,name) values(2,2,'lxb'),(630152,2,'test') on duplicate key update age = age + 10;
update t2 set age=age+999 where userid in (1, 2, 630152);
delete from t2 where userid in (1, 2, 630152);
delete from t2_binlog_only where userid in (1, 2, 630152);
delete from p2_binlog_only where userid in (1, 2, 630152);
commit;

// 普通表分区有全局索引
handle link_binlog txn_test t4 txn_test p2_binlog userid false;

// 单语句
insert into t4(userid,age,name,class) values(1,1,'lxb', 1),(630152,2,'test',2);
replace into t4(userid,age,name,class) values(2,2,'lxb',1),(630152,2,'test',2);
insert into t4(userid,age,name,class) values(2,2,'lxb',2),(630152,2,'test',2) on duplicate key update age = age + 10;
update t4 set age=age+999 where userid in (1, 2, 630152);
delete from t4 where userid in (1, 2, 630152);

// 多语句
begin;
insert into t4(userid,age,name,class) values(1,1,'lxb',1),(630152,2,'test',1);
replace into t4(userid,age,name,class) values(2,2,'lxb',1),(630152,2,'test',1);
insert into t4(userid,age,name) values(2,2,'lxb',2),(630152,2,'test',2) on duplicate key update age = age + 10;
update t4 set age=age+999 where userid in (1, 2, 630152);
delete from t4 where userid in (1, 2, 630152);
commit;

// 多表多语句
begin;
insert into t2(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into t4(userid,age,name,class) values(1,1,'lxb',1),(630152,2,'test',1);
insert into t_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into p1_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
update t2 set age=age+999 where userid in (1, 2, 630152);
update t4 set age=age+999 where userid in (1, 2, 630152);
delete from t2 where userid in (1, 2, 630152);
delete from t4 where userid in (1, 2, 630152);
delete from p1_binlog_only where userid in (1, 2, 630152);
delete from p2_binlog_only where userid in (1, 2, 630152);
commit;
```

#### 3.6 repl_mark表测试

```sql
begin;
insert into MysqlBaikalDBTrans.repl_mark(userid,stream_name,val) values(333, 'watt-stream-instance',1) on duplicate key update val = val+1;
insert into t1(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into t2(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into t3(userid,age,name,class) values(1,1,'lxb',1),(630152,2,'test',1);
insert into t4(userid,age,name,class) values(1,1,'lxb',1),(630152,2,'test',1);
insert into t_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into p1_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
insert into p2_binlog_only(userid,age,name) values(1,1,'lxb'),(630152,2,'test');
update t2 set age=age+999 where userid in (1, 2, 630152);
update t4 set age=age+999 where userid in (1, 2, 630152);
delete from t1 where userid in (1, 2, 630152);
delete from t2 where userid in (1, 2, 630152);
delete from t3 where userid in (1, 2, 630152);
delete from t4 where userid in (1, 2, 630152);
delete from t_binlog_only where userid in (1, 2, 630152);
delete from p1_binlog_only where userid in (1, 2, 630152);
delete from p2_binlog_only where userid in (1, 2, 630152);
commit;
```

#### 3.7 性能测试

FC_Word.wordinfo表9256714行数据

nohup ./bin/importer -done_file=./ems.done -file_concurrency=10 -concurrency=10 &

case耗时binlog不分区耗时binlog分区耗时多路binlog分发耗时分区4m 43s4m 22s4m 21s4m 22s不分区4m 33s4m 22s4m 18s

