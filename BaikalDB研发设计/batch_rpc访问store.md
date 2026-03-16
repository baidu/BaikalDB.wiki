# batch rpc访问store

# 背景

一条sql可能会涉及1000个region, 但是可能只分布在50个store上面，无形中增加了很多rpc的成本。

本次升级对相同store的region进行请求和并，减少rpc开销

# 改动点

## 整体流程

1. db打包相同store的region，合并成一次rpc，发送请求

2. db收到返回后对错误region进行处理后，继续打包相同store的region再次发送

3. 循环这个过程直到成功或者超过retry次数限制

## batch pb

```sql
message BatchRegionQueryReq {
    required OpType             op_type             = 1;  //对表的操作类型, 一定是select
    repeated TupleDescriptor    tuples              = 2;  
    repeated int64              region_id           = 3;  // repeated
    repeated int64              region_version      = 4;  // repeated
    optional Plan               plan                = 5;   // TODO: primary in 的时候会不一样
    optional fixed64            log_id              = 6;
    repeated TransactionInfo    txn_infos           = 7;
    optional bool               select_without_leader = 8;  //为true则select不判断是否leader,增加读性能
    optional fixed64            db_conn_id          = 9;  //baikaldb connection id
    optional bool               is_trace            = 10;
    optional AnalyzeInfo        analyze_info        = 11;
    optional uint64             sql_sign            = 12; // sql 签名
    optional ExtraReq           extra_req           = 13; // 非关键路径上的额外信息可以放在这里，避免该message过度膨胀
    optional ExecuteType        execute_type        = 14;
};

message BatchRegionStoreRes {
    repeated StoreRes store_res = 1;  
}
// TODO: add_meta_info

rpc query_batch(BatchRegionQueryReq) returns (BatchRegionStoreRes);
```

## baikaldb

**新增****OnBatchRPCDone**

用OnBatchRPCDone来发送和处理batch请求

fill_request 将多个相同store的region合并成一个请求

handle_resposne处理BatchRegionStoreRes

```cpp
class OnBatchRPCDone: public google::protobuf::Closure {
    OnBatchRPCDone(FetcherStore* fetcher_store, 
                    RuntimeState* state, ExecNode* store_request, 
                    std::vector<pb::RegionInfo*> batch_info_ptr, 
                    std::vector<int64_t> old_region_ids, 
                    std::vector<int64_t> region_ids, 
                    int start_seq_id, 
                    int current_seq_id, 
                    pb::OpType op_type);
    Run();
    fill_request(); // 将相同leader的region打包成一个request
    handle_response();
}
```

**错误处理 // 重试用单次**

返回错误的region，沿用现有策略，将相同ip的region重新打包继续访问

1. 等待_retry_times * FLAGS_retry_interval_us后重试

   1. NOT_LEADER：更新leader后重试

   2. RETRY_LATER

   3. DISABLE_WRITE_TIMEOUT

   4. IN_PROCESS

2. VERSION_OLD

   1. handle_version_old 更新leader, 重新访问

3. TXN_IS_ROLLBACK

   1. 直接返回错误

4. REGION_NOT_EXIST

   1. 如果merge后region被删除，返回成功

   2. 如果没有删除，说明这个store有问题，other_normal_peer_to_leader，重新访问

**限制**

非leader读不开启

1. FLAGS_fetcher_learner_read

2. _state->need_learner_backup()

3. _fetcher_store->global_backup_type == GBT_LEARNER/*全局索引降级，强制访问learner*/)

4. FLAGS_fetcher_follower_read

// 禁用backup_request

**并发控制**

store上面一个sign的并发是8，暂时限制batch的大小最大为20，和single_store_concurrency相同

同时RPCCtrl里面如果发送一个batch大小为20的请求，需要对doing_cnt 也加20，限制发送速率

## baikalstore

1. 请求拆分成多个region

2. 每个region并发处理

3. 处理结束后得到StoreRes，合并成BatchRegionStoreRes返回结果 // TODO: over crowded

## 后续优化

#### store fetch store

如果发现region变化频繁（VERSION_OLD很频繁），可以考虑在store上集成fetcher_store，直接去另外一个store那数据

**step1: **判断region合法性，对不合法的region构造batch request到另外一个region拿数据。

**step2: **对合法region在本实例上运行

**step3: **合并response: 本地执行response + 远程拿到的response

优点：db拿分裂/merge/不存在的region数据需要等第一次fetcher_store返回后再拿，而store可以直接拿数据不用等

缺点：store不保存region信息，需要多一次和meta交互的rpc，修改fetcher_store适配，增加系统复杂度

#### region error

1. region不存在：向meta询问最新region在哪个store上面，拉取数据

2. region分裂：从new_region_infos中找到分裂的region在哪里，拉取数据

3. region merge: 

   1. 当前merge流程：region1 merge到region2

      1. 将region2调整 Key 范围并增加版本

      2. 将region1 end_key调整为start_key，增加版本

      3. 一段时候后空region被删

   2. 如果请求发送到region1, 发现start_key = end_key, 从_merge_region_info拿到region2信息, 去region2拉数据

   3. 如果请求发送到region2, 那么region2 有完整的数据直接读就行

4. 给db返回请求时同时携带region的变更信息

# 参考

tidb batch copr pr: [https://github.com/pingcap/tidb/issues/39361](https://github.com/pingcap/tidb/issues/39361)

