# field TTL

### 一期：

限制：

1. 不支持给存在**不包含ttl列的全局索引**的表添加**指定列的ttl**

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/online_ddl%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3/resources/field_TTL_image_001.png)

2. ttl列必须not null

3. 仅支持在以下类型上配置ttl DATE，DATETIME，TIMESTAMP，不允许变更类型

4. 不支持分区表

## 目标

1. 支持指定列的ttl

2. 支持全局索引，存量全局索引限制必须有ttl列，新增全局索引无限制

3. ttl保证dml的正确性，不保证select的，select可能返回过期但还未被清除的数据，需要过滤掉这数据用户应该自己加条件

### 难点

全局索引和主表不在相同机器上，删除数据需要保持一致性

## 功能

### 建表

```sql
CREATE TABLE `t1` (
  `id` int(10) NOT NULL ,
  `update_time` DATETIME NOT NULL ,
   PRIMARY KEY (`id`)
) ENGINE=Rocksdb DEFAULT CHARSET=utf8 AVG_ROW_LENGTH=20 COMMENT='{"resource_tag":"e0", "replica_num":3, "ttl":{"field": "update_time", "duration": 86400}, "namespace":"TEST"}'
```

旧版本兼容：不要写ttl.field字段，或者ttl.field为空串 "ttl": {"duration": 86400 } （旧版本为 "ttl_duration": 86400, 直接写旧版本也行）

### 存量表增加ttl

```sql
handle ttl_duration TableName ttl_duration_s [on ttlField]
```

新旧版本ttl禁止相互转换

只支持修改时间

## 实现

**红色部分为逻辑变更**

### 建表 done

1. 表要满足：只有普通索引和全局索引，没有倒排、向量、rollup等索引，不是分区表

2. 列要满足：类型为timestamp\date\datetime之一

### 非ttl表变更为ttl表 done

1. 判断ttl字段是否为DATE，DATETIME，TIMESTAMP类型之一

2. 判断表是否存在全局索引不包含ttl字段

   1. true  变更失败

   2. false  执行变更逻辑，修改tableinfo数据 同步meta

3. 更新心跳

### 新建全局索引 done

旧逻辑：

```mermaid
flowchart LR
DdlManagerNode --> ScanNode--> 主表获取数据 --> isTTL{是否为TTL表}--yes-->获取ttl返回vector --> LockSecondaryNode --> SendRequestLight --> rpc::Region::open
isTTL --no--> LockSecondaryNode 
```

新逻辑：

```mermaid
flowchart LR
    DdlManagerNode 
        --> ScanNode[ScanNode<br>若ttl字段不在索引内则加入扫描字段]
        --> 主表获取数据 
        --> isTTL{是否为TTL表}
        --yes-->获取ttl返回vector 
        --> LockSecondaryNode 
        --> SendRequestLight 
    isTTL --no--> LockSecondaryNode 
    SendRequestLight 
        --> set_ttl_map_if_need[set_ttl_map_if_need<br>全局索引不存在ttl field则编码ttl到_record_ttl_map]
        --> rpc::Region::open
    
    style ScanNode color:#ff0000
    style set_ttl_map_if_need color:#ff0000
```

### remove expired done

旧逻辑

```mermaid
flowchart LR
ClearLoop[Region定时清理线程] -->  IndexLoop[循环处理所有index]
RemainIndex{还有未处理的index}

SingleRecord[获取单条记录] --> GetTS[获取value内ts] --> IsExpired{记录是否过期} --> |是| ClearRecord[rocksdb清理过期数据]
IsExpired --> |否| IterNext[迭代器下移]
ClearRecord --> IterNext
IterNext --> IterReachEnd{迭代器到end}
IterReachEnd -- 否 --> SingleRecord
IterReachEnd -- 否 --> RemainIndex
IndexLoop-->SingleRecord
RemainIndex -- 是 --> IndexLoop
RemainIndex -- 否 --> END
```

新逻辑：

```mermaid
flowchart LR
ClearLoop[Region定时清理线程] -->
IsFieldTTL{是否为field_ttl且为主表} --yes--> updateIndexList[需要更新的索引只保留主键索引]-->  IndexLoop[循环处理所有index]

RemainIndex{还有未处理的index}

SingleRecord[获取单条记录] --> GetTS[获取ts可能需要解码数据] --> IsExpired{记录是否过期} --> |Yes| IsTTLField{是否为主表且为field ttl}
--> |No| ClearRecord[rocksdb清理过期数据]
IsTTLField -- Yes --> ClearLocalSecond[清理普通二级索引记录] --> ClearRecord
IsExpired --> |否| IterNext[迭代器下移]
ClearRecord --> IterNext
IterNext --> IterReachEnd{迭代器到end}
IterReachEnd -- 否 --> SingleRecord
IterReachEnd -- 否 --> RemainIndex
IndexLoop-->SingleRecord
RemainIndex -- 是 --> IndexLoop
RemainIndex -- 否 --> END

style IsFieldTTL color:#ff0000
style updateIndexList color:#ff0000
style IsTTLField color:#ff0000
style ClearLocalSecond color:#ff0000
```

全部都是本地操作不走raft

### select 

要求用户自己加time > xxx 保证正确性

原逻辑：按照_read_ttl_timestamp_us 对比过滤数据

新逻辑：field ttl不需要再过滤过期数据(老ttl保留过滤逻辑)，但是不包含ttl 列的索引，value头部还是会携带时间戳，依旧需要调用ttl_decode

```mermaid
flowchart LR
begin[transaction::begin<br>_read_ttl_timestamp_us=xxx<br><font color=red>_need_remove_ttl_prefix</font>] 
    --> get[各种get内判断过期]
    -- old --> a{_read_ttl_timestamp_us > 0} -- yes --> ttl_decode --> expire[过滤过期数据]
    
get -- new--> b{_need_remove_ttl_prefix} -- yes --> ttl_decode2[ttl_decode]
    --> c{_read_ttl_timestamp_us > 0} --> expire
    
   style b color:#ff0000
   style ttl_decode2 color:#ff0000
   style c color:#ff0000
   
```

**存在问题**

由于local index内没有携带ttl列，不返表无法判断记录是否过期，local index 索引判断出来的覆盖索引不正确

**解决方案**

baikaldb端评估索引效果时，局部索引需要把 ttl_col >= xxx field_range_map。之后store扫描时局部索引不再需要其他修改，和普通表的查询完全一致

全局索引/pk 索引评估时不需要特殊处理，store执行过滤时需要按照ttl字段或者value的ts进行过滤

不可行，ttl时间戳在Transaction::begin()内确定，index_selector时获取不到这个时间戳

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/online_ddl%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3/resources/field_TTL_image_002.png)

这个范围加一个ttl_col >= xxx

### update

更新时如果update内容带有ttl列，需要一起更新全局索引的value

### show create table done

show create table 内显示新版ttl信息"ttl":{"field": "update_time", "duration": 86400}

### insert done

以insert ignore为例（比较简单）

旧逻辑

```mermaid
flowchart TB
InsertNode--separate--> InsertManageNode
InsertManageNode[InsertManageNode: sons:<br>LockPrimaryNode:LOCK_GET, LockSecondaryNode:LOCK_GET,LockPrimaryNode:LOCK_NO,LockPrimaryNode:LOCK_NO]

InsertManageNode --> insert_ignore --> get_record_from_store:前两个LockPrimaryNode和LockSecondaryNode -- 过滤不需要的records --> send_request_concurrency:后两个node 
--> send_request_light
--> store上LockPrimary/SecondaryNode::open
```

新逻辑

```mermaid
flowchart TB
InsertNode--separate--> InsertManageNode
InsertManageNode[InsertManageNode: sons:<br>LockPrimaryNode:LOCK_GET, LockSecondaryNode:LOCK_GET,LockPrimaryNode:LOCK_NO,LockPrimaryNode:LOCK_NO]

InsertManageNode --> insert_ignore --> get_record_from_store:前两个LockPrimaryNode和LockSecondaryNode -- 过滤不需要的records --> send_request_concurrency:后两个node 
--> send_request_light
--> set_ttl_map_if_need[set_ttl_map_if_need:读取每条记录ttl字段写入到_record_ttl_map复用IndexDDLWithTTL部分代码<br>ttl内容是ttl列转变为datetime取uint64_t]
--> store上LockPrimary/SecondaryNode::open
--> 按照_record_ttl_map设置每行的ttl

style set_ttl_map_if_need color:#ff0000
```

# 测试

```bash
CREATE TABLE `ttl_test` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `local_int` int NOT NULL,
  `uniq_int` int NOT NULL,
  `t_datetime` datetime(6) NOT NULL,
  `t_timestamp` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `t_date` date NOT NULL,
 PRIMARY KEY (`id`) COMMENT '{"index_state":"IS_PUBLIC", "hint_status":"IHS_NORMAL"}',
 key idx_int (local_int),
 unique  key global guidx_uniq_int(uniq_int)
) ENGINE=Rocksdb DEFAULT CHARSET=utf8 AVG_ROW_LENGTH=50 COMMENT='{"resource_tag":"e0", "comment":"账户信息表", "replica_num":3, "region_split_lines":200000, "ttl":{"duration": 60}, "namespace":"FENGCHAO"}'
```

```sql
CREATE TABLE `ttl_test6` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `local_int` int NOT NULL,
  `uniq_int` int NOT NULL,
  `t_datetime` datetime(6) NOT NULL,
  `t_timestamp` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `t_date` date NOT NULL,
 PRIMARY KEY (`id`) COMMENT '{"index_state":"IS_PUBLIC", "hint_status":"IHS_NORMAL"}',
 key idx_int (local_int)
) ENGINE=Rocksdb DEFAULT CHARSET=utf8 AVG_ROW_LENGTH=50 COMMENT='{"resource_tag":"e0", "comment":"账户信息表", "replica_num":3, "region_split_lines":2097152, "ttl":{"field": "t_timestamp", "duration": 60}, "namespace":"FENGCHAO"}'
```

```sql
CREATE TABLE `ttl_test4` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `local_int` int NOT NULL,
  `uniq_int` int NOT NULL,
  `t_datetime` datetime(6) NOT NULL,
  `t_timestamp` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `t_date` date NOT NULL,
 PRIMARY KEY (`id`, `t_datetime`) COMMENT '{"index_state":"IS_PUBLIC", "hint_status":"IHS_NORMAL"}'
) ENGINE=Rocksdb DEFAULT CHARSET=utf8 AVG_ROW_LENGTH=50 COMMENT='{"resource_tag":"e0", "comment":"账户信息表", "replica_num":3, "region_split_lines":200000, "ttl":{"field": "t_timestamp", "duration": 60}, "namespace":"FENGCHAO"}'
```

```sql
CREATE TABLE `ttl_test5` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `local_int` int NOT NULL,
  `uniq_int` int NOT NULL,
  `t_datetime` datetime(6) NOT NULL,
  `t_timestamp` timestamp NOT NULL,
  `t_date` date NOT NULL ,
 PRIMARY KEY (`id`) COMMENT '{"index_state":"IS_PUBLIC", "hint_status":"IHS_NORMAL"}',
 key global g_idx_int_t_timestamp(local_int)
) ENGINE=Rocksdb DEFAULT CHARSET=utf8 AVG_ROW_LENGTH=50 COMMENT='{"resource_tag":"e0", "comment":"账户信息表", "replica_num":3, "region_split_lines":2097152, "namespace":"FENGCHAO", "ttl":{"duration": 60}}'
```

```sql
CREATE TABLE `hash_partition_tbl` (
  `col1` int(10) NOT NULL,
  `col2` double NOT NULL,
  `col3` varchar(1024) NOT NULL,
  `col4` DATETIME NOT NULL,
  PRIMARY KEY (`col1`,`col2`) COMMENT '{"index_state":"IS_PUBLIC", "hint_status":"IHS_NORMAL"}',
  KEY GLOBAL `idx_col1` (`col1`) COMMENT '{"index_state":"IS_PUBLIC", "hint_status":"IHS_NORMAL"}',
  KEY LOCAL `idx_col2` (`col2`) COMMENT '{"index_state":"IS_PUBLIC", "hint_status":"IHS_NORMAL"}',
  UNIQUE KEY LOCAL `idx_col3` (`col3`) COMMENT '{"index_state":"IS_PUBLIC", "hint_status":"IHS_NORMAL"}'
) ENGINE=Rocksdb DEFAULT CHARSET=gbk AVG_ROW_LENGTH=500 COMMENT='{"resource_tag":"e0-nj", "replica_num":3, "region_split_lines":209715, "ttl":{"field": "col4", "duration": 60}, "namespace":"FENGCHAO"}'
PARTITION BY HASH (((col1 & 0x700) >> 6) + (col1 & 3))
PARTITIONS 32
```

测试内容：

测试内容结果备注创建指定列的ttl表 包含全局索引pass创建指定列的ttl表 带有倒排pass创建指定列的ttl表 主键不包含ttl字段，全局索引不包含ttl字段pass创建失败创建指定列的ttl表 主键包含ttl字段，全局索引不包含ttl字段pass创建成功创建指定列的ttl表 字段类型不支持pass创建失败局部\全局索引覆盖查询pass返回正确结果在全局索引包含的字段上添加ttlpass在全局索引不包含的字段上添加ttlpass拒绝ttl主键包含ttl列，全局索引不包含，更新记录pass老格式ttl功能回归pass删除ttl列pass删除失败insert ttl field使用默认值pass分区表上创建field ttlpass创建失败有数据的表新建不包含ttl字段的全局索引 主键不包含ttl字段pass有数据的表新建不包含ttl字段的全局索引 主键不包含ttl字段pass创建失败
