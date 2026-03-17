# binlog数据交互设计和优化

# 0x01 protobuf定义

```cpp
enum BinlogType {
    Prewrite = 0;
    Commit = 1;
    Rollback = 2;
    DDL = 3;
}
 
message Binlog {
    optional BinlogType type = 1;
    // start_ts is used in Prewrite, Commit and Rollback binlog Type.
    // It is used for pairing prewrite log to commit log or rollback log.
    optional int64 start_ts = 2;
    // commit_ts is used only in binlog type Commit.
    optional int64 commit_ts = 3;
    // prewrite key is used only in Prewrite binlog type. ---txn_id
    // It is the primary key of the transaction, is used to check that the transaction is
    // commited or not if it failed to pair to commit log or rollback log within a time window.
    optional bytes prewrite_key = 4;
    // prewrite_data is marshalled from PrewriteData type,
    // we do not need to unmarshal prewrite data before the binlog have been successfully paired.
    optional bytes prewrite_value = 5;
    // used in DDL
    optional bytes ddl_query = 6;
    // used in Prewrite DDL
    optional bytes stmts = 7;
}

message PrewriteValue {
    optional int64 schema_version = 1;
    repeated TableMutation mutations = 2;
}

enum MutationType {
    Insert = 0;
    Update = 1;
    Delete = 2;
}

message TableMutation {
    optional int64 table_id = 1;
    repeated bytes insert_rows = 2;
    repeated bytes update_rows = 3;
    repeated bytes deleted_rows = 4;
    repeated MutationType sequence = 5;
}
```

# 0x02 baikaldb处理

全局二级索引的执行流程会返回相关的record，开启binlog后统一走全局二级索引的流程，参考

baikaldb处理binlog在2PC时，会与binlog_region进行交互，写两条 binlog：

- Prewrite binlog：将DML涉及的数据打包发送给binlog_region

- Commit binlog/Rollback binlog：prepare成功发Commit binlog，失败发Rollback binlog。

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/binlog%E8%AE%BE%E8%AE%A1/resources/binlog%E6%95%B0%E6%8D%AE%E4%BA%A4%E4%BA%92%E8%AE%BE%E8%AE%A1%E5%92%8C%E4%BC%98%E5%8C%96_image_001.png)

## 0x03 延迟优化

#### 1.优化思路

之前开启binlog后流程复用全局二级索引流程，使没有全局索引的表binlog延迟加大，目前update的流程为：

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/binlog%E8%AE%BE%E8%AE%A1/resources/binlog%E6%95%B0%E6%8D%AE%E4%BA%A4%E4%BA%92%E8%AE%BE%E8%AE%A1%E5%92%8C%E4%BC%98%E5%8C%96_image_002.png)

整个流程会经过7次RTT：

- SELECT：从primary/second region获取需要需要update的record，1次RTT

- DELETE：先给primary发送DELETE请求，再给second发送DELETE请求，2次RTT

- INSERT：同时向primary/seccond发送INSERT请求，1次RTT

- PREPARE：同时向primary/seccond/binlog发送PREPARE请求，1次RTT

- COMMIT：先给primary发送COMMIT请求，在给second/binlog发送COMMIT，2次RTT

第一次DML和COMMIT时primary region需要单独请求，保证事务的状态维护。

**优化逻辑**——局部索引不走全局索引流程5次RTT：

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/binlog%E8%AE%BE%E8%AE%A1/resources/binlog%E6%95%B0%E6%8D%AE%E4%BA%A4%E4%BA%92%E8%AE%BE%E8%AE%A1%E5%92%8C%E4%BC%98%E5%8C%96_image_003.png)

- UPDATE：先给primary发送UPDATE请求并返回数据，再给second发送UPDATE请求并返回数据，2次RTT

- PREPARE：同时向primary/seccond/binlog发送PREPARE请求，1次RTT

- COMMIT：先给primary发送COMMIT请求，在给second/binlog发送COMMIT，2次RTT

如果第一条DML语句只有1个region时可以再省去1次RTT，pap单region的dml占比80%以上：

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/binlog%E8%AE%BE%E8%AE%A1/resources/binlog%E6%95%B0%E6%8D%AE%E4%BA%A4%E4%BA%92%E8%AE%BE%E8%AE%A1%E5%92%8C%E4%BC%98%E5%8C%96_image_004.png)

#### 2.预期效果

单DML sql场景将7次RTT减少到4～5次RTT，线上耗时150ms预计可以优化到100ms左右，提升30%。

双向同步场景会有很多多DML sql的场景，一个事务内有上百条DML，按100条update算：

- 优化前：RTT=100x(1SELECT+1DELETE+1INSERT) + 2primary+1prepare+1commit = 304次

- 优化后：RTT=100x(1UPDATE) + 2primary+1prepare+1commit = 104次

预计减少66%的网络开销。

可以进一步考虑优化点：

- COMMIT primary region后返回用户，其他region异步commit

- 修改第一次写primary region为写一个标记的轻量级操作

## 0x04 实现

可优化的场景：

1. 只有局部索引的表

2. 全局索引的表不涉及全局索引数据修改的DML

复用InsertNode/DeleteNode/UpdateNode流程老逻辑，PlanNode增加binlog标识，如果binlog标识为true，则返回操作的record。

#### 0x05 测试结果

操作优化前优化后效果basic insert2944.322945.47持平insert on duplicate key update 3753.563017.11提升20%replace3687.163002.15提升18%update 4017.192188.95提升45%delete3459.233177.76提升8%

要点：考虑没有真正数据DML的case
