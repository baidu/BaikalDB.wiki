# BaikalDB支持多Meta

# 背景

- Watt场景希望通过一个Baikaldb bns，读写不同Meta/不同Namespace下数据。预期效果:

   - 一个Baikaldb bns可与多个BaikalMeta进行心跳交互，可处理多个BaikalMeta维护的库表数据；

   - 一个User可以处理多个BaikalMeta/多个Namespace的库表数据；

# 现状

- 一个Baikaldb bns只与一个BaikalMeta进行心跳交互，只能处理一个BaikalMeta所维护的库表数据；

- 一个User属于一个BaikalMeta，一个User只能处理这个BaikalMeta下与该User相同Namespace的库表数据；

# 解决方案

- BaikalDB支持DBLink功能，通过建立外部映射表，支持跨BaikalMeta访问数据。

## DBLink建表

```cpp
enum Engine {
    ROCKSDB = 1;
    REDIS = 2;
    ROCKSDB_CSTORE = 3;
    BINLOG = 4;
    INFORMATION_SCHEMA = 5;
    DBLINK = 6; // 新增
};

// 建表方式
use db1;
CREATE TABLE tbl1 (
) ENGINE=DBLink COMMENT='{"dblink_info": {"type":"LT_BAIKALDB","meta_name":"group.opera-e0-baikalMeta-000-yz.FENGCHAO.all","namespace_name":"FENGCHAO","database_name":"db1","table_name":"tbl1"}}';
```

- ENGINE: 设置为DBLink，表示该表为外部映射表，关联其余BaikalMeta的某张表；

- COMMENT: 建表配置；

   - meta_name: 映射表对应的BaikalMeta BNS / ip；

   - namespace_name: 映射表对应的namespace；

   - database_name: 映射表对应的库名；

   - table_name: 映射表名；

- SELECT * FROM db1.tbl1 t1 JOIN db2.tbl2 t2 ON t1.id = t2.id; 

   - 主Meta下的db1.tbl1映射到了e0 FENGCHAO下db1.tbl1，具有读权限；

   - 该SQL可以将e0 FENGCHAO下的db1.tbl1与主Meta下的db2.tbl2进行join操作；

## BaikalMeta心跳交互

- Baikaldb会与多个BaikalMeta进行心跳交互获取库、表、Region等元信息，其中包含一个主BaikalMeta，其余BaikalMeta1~BaikalMetaN为主BaikalMeta下DBLink表所对应的映射表所在的BaikalMeta；

   - 主BaikalMeta: 会获取全部的权限信息、实例信息、Namespace信息、库信息、表信息、Region信息、Online DDL任务；

   - 非主BaikalMeta: 按需获取映射表的实例信息、库信息、表信息、Region信息（包含主表、全局索引表、binlog表）；

- Baikaldb串行与每个BaikalMeta进行心跳交互，所有BaikalMeta数据都在同一个SchemaFactory中进行维护；

### 元信息维护

- 所有BaikalMeta的元信息都在同一个SchemaFactory维护，由于不同BaikalMeta的元信息（如db_id、table_id、index_id、binlog_id、namespace_name、database_name、table_name等）非唯一，因此需要对不同BaikalMeta的元信息进行区分；

- id类型

   - SchemaFactory主要通过db_id、table_id、index_id等映射到元信息，这些id都是int64_t类型；

   - Baikaldb中大量使用SchemaFactory::get_instance()->get_xx_info_ptr(xx_id)获取元信息，**为避免代码改动大引进更多风险**，采用将meta_id嵌入db_id、table_id、index_id等的方式，复用原有代码结构，减少改动量。

      - 高位2个Byte中的后15bit用于存储meta_id（可以存储2^15个id，没有越界风险，TODO - 首bit设置为0？），低位6个Byte用于存储原来的xx_id（可以存储2^48个id，没有越界风险）；这样设计的原因是: 当前Baikaldb针对不同表的table_id进行了特殊处理，需要将加了meta_id后的id与以下这些特殊table_id区分开；

         - 正常表: 从0开始，往大增加；0, 1, 2, ...

         - 派生表（子查询）: 从-1开始，往小减少；-1, -2, -3, ...

         - 内存表（information_schema）: 从INT32_MAX开始，往小减少；INT32_MAX, INT32_MAX-1, INT32_MAX-2, ...

   - 主meta_id为0；

- name类型

   - Baikaldb中使用SchemaFactory::get_instance()->get_table_info_ptr(table_name)获取元信息，其中table_name为namespace_name + "." + database_name + "." + table_name；为复用原有代码结构，采用将meta_name嵌入到namespace_name（meta_name + ":" + namespace_name作为新的namespace_name）方案；

   - 主meta下的namespace_name不变更；

- 心跳交互处理

   - 发送心跳前，遍历request结构体，将database_id、table_id、index_id、binlog_id的meta_id位置零，将namespace_name的meta_name信息去掉；

   - 接收心跳后，遍历response结构体，将database_id、table_id、index_id、binlog_id的meta_id位置上对应值，namespace_name的meta_name信息加上；

## BaikalStore数据交互

- Baikaldb会与多个BaikalMeta下的BaikalStore进行交互，获取指定数据；BaikalStore不感知Baikaldb侧的多meta信息，因此需要对发送、接收的信息进行处理；

- 数据交互处理

   - OnRPCDone::fill_request()，发送请求前，遍历request结构体，将table_id、index_id、binlog_id的meta_id位置零；

   - OnRPCDone::handle_response()，接收请求后，遍历response结构，将table_id、index_id、binlog_id的meta_id位置上对应值；

# 注意点

- DBLINK仅用于读写操作；

   - DDL操作不支持；

   - information_schema / show / handle只处理主BaikalMeta的数据，不处理外部映射表；

- 检查是否有namespace_id/database_id/table_id/index_id/binlog_id设置为int32/uint32/uint64；

# CR参考

## 心跳交互

- Step1: Baikaldb请求主Meta获取所有表信息；

   - Step1.1: 心跳信息处理后，存入内存结构SchemaFactory；*// 与当前保持一致*

   - Step1.2: 获取所有dblink表对应的外部映射表；

   - Step1.3: 获取没有dblink表对应的外部映射表，并删除；*// 对应dblink表删除场景，将外部映射表信息从SchemaFactory删除*

- Step2: 根据Step1.2获取的外部映射表，分别访问不同的非主Meta，按需获取表信息；

   - Step2.1: MetaServerInteract在发送心跳前，通过del_meta_info()接口，将request中的meta标识删除；

   - Step2.2: 请求指定Meta获取心跳信息，Meta处理时如果是新增表则获取基准，非新增表获取增量；

   - Step2.3: MetaServerInteract在接收心跳后，通过add_meta_info()接口，将response填上meta标识；

   - 注意点:

      - 按需获取表信息的结构体BaikalHeartBeatTable新增标识

         - is_new: 标识表是否第一次从Meta获取心跳，如果为true，表示第一次获取，则Meta返回该表基准信息，如果非第一次获取，则Meta返回该表增量信息；

         - table_id: 标识按需获取的表，用于表删除或表重命名时，将旧表信息同步回db的场景；

      - 非主Meta的response只处理: 表信息、region信息、idc信息、last_updated_index；

         - 更新idc信息时，每个meta只处理属于自己的store，同时将SchemaFactory中不属于所有meta的store删除；

## 数据交互

- Step1: Baikaldb向主Store请求获取数据，并等待数据返回；*// 与当前保持一致*

- Step2: Baikaldb向非主Store（外部映射表所在的store）请求获取数据；

   - Step2.1: OnRPCDone::fill_request()时，通过del_meta_info()接口，将request中的meta标识删除；

   - Step2.2: 向非主Store发送请求，并等待返回；

   - Step2.3: OnRPCDone::handle_response()时，通过add_meta_info()接口，将response填上meta标识；

- Step1和Step2并行处理；

## DBLINK建表

```cpp
CREATE TABLE `test_tbl_dblink` (
) ENGINE=Dblink COMMENT='{"dblink_info": {"type":"LT_BAIKALDB","meta_name":"10.143.17.41:8771,10.143.17.41:8772,10.143.17.41:8773","namespace_name":"PVBACK_XLK","database_name":"testDB","table_name":"test_tbl_env2_6"}}';

SHOW CREATE TABLE test_tbl_dblink;
SHOW ALL_TABLES dblink; // 查看主Meta下所有dblink表的具体信息
SHOW ALL_META; // 查询db侧meta_id和meta_name的映射关系
```

- DBLINK建表可以没有列和主键；

- DBLINK建表时会检查对应的外部映射表是否存在，对应check_dblink_table_valid()函数；

   - DBLINK表不支持link到外部的DBLINK表上；

## DBLINK表使用

- DBLINK在add_table()函数中将dblink表映射为外部表，外部表和dblink表权限相同；

- DBLINK不支持场景

   - 非INSERT/DELETE/UPDATE/SELECT类型SQL

   - 事务场景

      - txn_id不为0

      - client设置enable_2pc

      - 写操作涉及binlog；

      - 写操作涉及全局索引；

      - 写操作涉及索引变更；

   - 支持代价模型的表

   - backup表

## TODO

1. **如果心跳交互、数据交互的pb中新增字段，如何保证进行对该字段进行meta标识信息的增删？如何避免非主Meta的信息将主Meta信息覆盖？**

2. 如何支持事务？

## 测试点

- DBLINK建表

- DBLINK表访问

   - SELECT场景: 除支持代价外的所有类型的表的非事务读操作（所有SELECT类型SQL）；

   - INSERT/DELETE/UPDATE场景: 非代价表、非link binlog表、非全局索引表的写操作；（索引变更场景如何构造）

   - 其余SQL类型不支持

- 回归测试

