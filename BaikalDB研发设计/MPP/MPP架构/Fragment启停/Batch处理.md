# Batch处理

# 背景

在mpp中如果以单个region粒度启动store，可能需要发送成千上万次rpc，如果按照batch发送，那一个store只需要发送一次rpc

# tidb实现

#### 并发处理

单个mpptask: tikv对于单个batch request以region粒度拆分后并发处理

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/Fragment%E5%90%AF%E5%81%9C/resources/Batch%E5%A4%84%E7%90%86_image_001.png)

tiflash:

mpptask由一个全局的动态线程池来处理。

- 最初tiflash使用临时线程池，但是发现有对于那种会创建很多mpptask的sql, 会出现频繁的线程池创建和销毁，从而导致cpu利用率不高，所以采用了一个全局的线程池

- 如果是用固定大小的线程池，会产生死锁：query1 占据了tiflash1 的所有线程，同时等待tiflash2的数据；query2占据了tiflash2 的所有线程，同时等待tiflash1的数据。因此使用了动态的线程池。

- 线程调度：tiflash对io线程采用grpc async server/grpc async client。对计算线程MinTSOScheduler，对最小的start_ts优先调度，避免死锁。

#### region error

如果是非batch的请求，region出现不存在/分裂/合并的场景，可以直接告诉tidb，然后tidb重新去请求region。如果是batch请求，一出现region error就返回给tidb，又因为可能一次请求有上千个region，这样会造成这个过程没完没了。所以tidb在batch request的时候出现region error会采用remote read的方式。

1. 如果把所有出现不存在，epoch不匹配的region放到一个list里面。

2. 询问pd这些region得知这个region现在的位置

3. 构造请求拿到所有错误region的数据，拿region的时候会把相同store的region打包在一个request里面去拿

4. 同时返回给tidb response的时候上报这些信息

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/Fragment%E5%90%AF%E5%81%9C/resources/Batch%E5%A4%84%E7%90%86_image_002.png)

# baikal实现

#### 实现store的batch_query

```cpp
message MultiRegionQueryReq {
    required OpType op_type             = 1;  //对表的操作类型, 一定是select
    repeated TupleDescriptor tuples     = 2;  
    repeated int64 region_id            = 3;  // repeated
    repeated int64 region_version       = 4;  // repeated
    optional Plan plan                  = 5;  
    optional fixed64 log_id             = 6;  
    optional bool select_without_leader = 7;   //为true则select不判断是否leader,增加读性能
    optional fixed64 db_conn_id         = 8;       //baikaldb connection id
    optional bool  is_trace             = 9;
    optional AnalyzeInfo   analyze_info = 10;
    optional uint64      sql_sign       = 11; // sql 签名
    optional ExtraReq   extra_req       = 12; // 非关键路径上的额外信息可以放在这里，避免该message过度膨胀
    optional ExecuteType execute_type   = 13;
};

rpc batch_query(message MultiRegionQueryReq) return storeRes
```

#### 实现peer store的数据读取

```cpp
message PeerRegionQueryReq {
    required OpType op_type         = 1;  //对表的操作类型, 一定是select
    repeated int64 region_id        = 3;  // repeated
    repeated int64 region_version   = 4;  // repeated
    optional Plan plan              = 5;  
    optional fixed64 log_id         = 7;  
};
rpc peer_query(message PeerRegionQueryReq) return storeRes
build_remote_request(regions, table_scan, filter); // 读取远端只传table_scan和filter
```

fetch_store 好不好集成

#### region error

1. region不存在：向meta询问最新region在哪个store上面，拉取数据

2. region分裂：从new_region_infos中找到分裂的region在哪里，拉取数据

3. region merge: 

   1. 当前merge流程：region1 merge到region2

      1. 将region2调整 Key 范围并增加版本

      2. 将region1 end_key调整为start_key，增加版本

      3. 一段时候后空region被删

   2. 如果请求发送到region1, 发现 region not found 或者 start_key = end_key, 去region2拉数据

   3. 如果请求发送到region2, 那么region2 有完整的数据直接读就行

4. 给db返回请求时同时携带region的变更信息

#### 并发控制

可以类似于tikv的方式，将下发给store的任务按region进行拆分，利用一个线程池控制并发。

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/Fragment%E5%90%AF%E5%81%9C/resources/Batch%E5%A4%84%E7%90%86_image_003.png)
