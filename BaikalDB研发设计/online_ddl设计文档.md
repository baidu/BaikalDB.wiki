# online ddl设计文档

### 项目简介

### 实现的功能

Online ddl主要功能：增加、删除索引

索引：

增加索引：alter table table1 add [unique] index index1 (col1, col2);

删除索引：alter table table1 drop index index1;

### 项目收益

### 项目难点

### 算法思想

算法目标：schema变更的过程中，保证数据可用性、一致性。

待解决问题：schema变更不能瞬间完成。例如加索引ddl，需要补充已有数据的二级索引kv，这段时间，该索引是不应该被读取的。然而在插入新数据时，又需要写入新索引。

算法：将schema（column、index）加入中间状态的概念，这些状态会对不同的操作表现不同的行为。具体状态有none、delete only、write only、public四种。

none：该索引对任何操作不可见。

delete only：该索引只对delete操作可见，对insert、select等不可见。

write only：该索引只对write操作（update、insert、delete）可见，不能读。

reorg：数据重新组织过程，即插入新二级索引kv。

public：索引对任何操作可用。

加索引算法推演：

索引的状态变更为：none → delete only → write only → reorg → public   （f1加入delete only状态的原因为：f1 server操作同一个分布式kv，加入该状态，保证write only和none状态不会同时存在，保证数据可删除。baikaldb可以不需要该状态）

状态的变更时间为schema的租期，f1 server的schema同步在一个租期内完成，保证间隔状态不会同时出现。

状态流转：

write only：schema处于该状态时，对新数据的insert、delete、update（insert、delete）等操作，能保证更新二级索引。 该二级索引不能读， 所以可以保证数据一致性。

reorg：写旧数据二级索引。

public：reorg完成之后，新旧数据的二级索引都更新完成，二级索引可用。

删索引算法推演：

索引的状态变更为： public → write only→ delete only → reorg → none   （f1加入write only状态原因为：保证delete only状态和public状态不同时出现，如果同时出现，delete only节点插入数据，public 读会造成数据不一致。）

delete only：该索引schema只能删除，新插入数据没有改二级索引，保证新数据一致。

reorg：删除二级索引，保证旧数据一致。

none：索引失效

### 详细流程图

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/resources/online_ddl%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3_image_001.jpg)

**
**

### 增加索引

db：

ddl_planner： 构造meta请求。

meta：

1、meta接收到db ddl请求。

2、目前ddl相关的操作都在TableManager类完成相关操作，本次add/del index也在TableManager中实现。

3、meta接收MetaManagerRequest 请求，判断请求是否有效，如有效，生成DdlWorkInfo结构持久化。

4、meta心跳工作（leader）：//前面几个状态，可以之和region leader通信，最后一个状态，需要得到所有region（leader、follower）的确认消息。

meta心跳对每个add index ddl工作，走如下状态流转：（其他ddl，状态流程会不一样）

case:

DdlWorkInfo::job_stage == NONE && all RegionDdlInfo::workstage == DELETE_ONLY      => DdlWorkInfo::job_stage = DELETE_ONLY &&　设置schema为delete_only

DdlWorkInfo::job_stage == DELETE_ONLY && all RegionDdlInfo::workstage == WRITE_ONLY      => DdlWorkInfo::job_stage = WRITE_ONLY &&　设置schema为write_only

DdlWorkInfo::job_stage == WRITE_ONLY && all RegionDdlInfo::workstage == PUBLIC      => DdlWorkInfo::job_stage = PUBLIC &&　设置schema为public，删除该ddl work

其他 =>

if 超时 回滚；

else 传回当前的DdlWorkInfo::job_stage 状态。

store：

store心跳对每个add index ddl工作，走如下状态流转：（其他ddl，状态流程会不一样）

case:

DdlWorkInfo::job_stage == NONE => RegionDdlInfo::workstage = DELETE_ONLY &&　初始化region成员DdlWorkInfo。

DdlWorkInfo::job_stage == DELETE_ONLY => RegionDdlInfo::workstage = WRITE_ONLY

DdlWorkInfo::job_stage == WRITE_ONLY =>

if 是否已经开始加索引：

if 工作完成：

RegionDdlInfo::workstage = PUBLIC

else：

保持当前region状态为WRITE_ONLY，发送心跳

else：

if：负载够

开始进行加索引工作

else：

保持当前region状态为WRITE_ONLY，发送心跳

add index工作流程：

1、创建rocksdb snapshot。

2、遍历snapshot

if 主键不存在： //已被删除，不处理

continue

else：

获取最新字段，插入索引

该二级索引不能读（query、scan），二级索引可以被delete、update（delete+insert）、insert

全局索引加状态：

更改baikaldb中所有使用到index的地方，增加索引状态判断。

#### 取消增加索引

db：

ddl_planner：构造meta请求，带上ddl job_id。

meta、store：

方案一：直接生成一个del_index 任务，等待增加索引工作结束后进行。

方案二：增加索引过程中，定期判断该工作是否被取消，如果取消，暂停执行，直接启动del_index任务。

#### **删除索引**

db：

ddl_planner：构造meta请求。

meta、store：

meta同增加索引。状态变化为public->write_only->delete_only->absent

store：

同增加索引，增加二级索引->删除二级索引。

### 附录

数据结构db请求pb：

message MetaManagerRequest {
    required OpType              op_type                = 1; //一级操作符
    optional SchemaInfo          table_info             = 2; //建/删表
    optional NameSpaceInfo       namespace_info         = 3; //建/改/删 namepace, 对应操作OP_CREATE
    optional DataBaseInfo        database_info          = 4; //建/改/删 database, 对应操作OP_CREATE
    optional UserPrivilege       user_privilege         = 5; //创建用户, 权限增删
    optional AlterTableRequest   alter_table            = 6; // 加字段/索引 删字段/索引 改字段/索引名称 改类型
    optional LogicalRoom         logical_rooms          = 7; //新增/删除逻辑机房
    optional PhysicalRoom        physical_rooms         = 8; //新增/删除物理机房
    optional InstanceInfo        instance               = 9; //新增/删除实例
    optional MovePhysicalRequest move_physical_request  = 10; //逻辑将转移
    optional RegionInfo          region_info            = 11; //add and update
    repeated int64               drop_region_ids        = 12; //支持批量删除
    optional RegionSplitRequest  region_split           = 13; //region分裂请求
    optional AutoIncrementRequest auto_increment        = 14; //自增主键id生成和更新
    optional RestoreRegionRequest restore_region        = 15; //恢复误删的region
    repeated string               resource_tags          = 16; //针对resouce_tag做某些操作
};
 
 
message AlterTableRequest {
    required string table_name  = 1;
    required string namespace   = 2;
    required string database    = 3;
    optional int64 table_id     = 4;
    optional int64 namespace_id = 5;
    optional int64 database_id  = 6;
    repeated FieldInfo fields   = 7;
    repeated IndexInfo indexs   = 8;
};
//
//ddlwork抽象
//
 
 
enum IndexState {
    NONE,
    DELETE_ONLY,
    WRITE_ONLY,
    PUBLIC
}
message RegionDdlInfo {
    required string peer; //region peer地址
    required int32 region_id; //region id
    required IndexState workstage; //该region工作完成阶段
    required int32 work_ratio ; //work 完成情况
}
message DdlWorkInfo {
    required OpType             op_type;         //操作类型：add_index,del_index
    required int32              begin_timestamp; //开始时间
    required IndexState         job_stage;        //该ddl work的工作阶段,可以放到indexs中
    required SchemaInfo         schema_info;   //
    required bool               is_finish;
    repeated RegionDdlInfo;        // store主要更新这个结构体，来发送region的工作阶段及情况。
}
 
 
//一个ddlwork的抽象
//ddl操作过程中，原有的ddl过程不能操作（add column等），add_pear等操作也不能运行。使用_ddl_mutex进行同步。
 
 
struct DdlWorkMem {
    uint64_t table_id;
    bthread_mutex_t _ddl_mutex;
    pb::DdlWorkInfo work_info; //持久化、与store交互更新
}
//每个table只能有一个ddl
std::map<uint64_t, DdlWorkMem> _table_ddlinfo_map;

message IndexInfo {
    required string index_name      = 1;
    optional string new_index_name  = 2;
    optional IndexType index_type   = 3;
    repeated string field_names     = 4;
    repeated int32 field_ids        = 5;
    optional bool is_global         = 6;
    optional int64 index_id         = 7; //primary_key的主键id是table_id
    optional SegmentType segment_type = 8; //FULLTEXT use for segment
    required IndexState state       = 9; //新增index 状态
};

### 参考

tidb online ddl详细解释：[https://github.com/zimulala/builddatabase/blob/master/f1/schema-change.md](https://github.com/zimulala/builddatabase/blob/master/f1/schema-change.md)

spanner论文：[https://static.googleusercontent.com/media/research.google.com/zh-CN//pubs/archive/41376.pdf](https://static.googleusercontent.com/media/research.google.com/zh-CN//pubs/archive/41376.pdf)

