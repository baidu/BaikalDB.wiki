# leader调度与均衡方案

# 背景

目前baikaldb分为leader均衡与peer均衡。peer均衡需要迁移数据，操作比较重，leader均衡只transfer leader，操作比较轻。

除此之外，实例故障和迁移时，会做peer的迁移，顺便也会迁移leader。

leader这种调度方式，有以下几个问题：

1. 在cpu压力较大的时候，整个集群有少量机器，会写入变慢，导致整个业务写入变慢。目前遇到的情况是百度统计和观星盘uv写入，特点是写入压力比较大，dml_latency远高于其他实例，导致raft排队，raft_total_latency会达到几秒以上。

2. 做实例迁移的时候，是先add peer的方式，add peer是leader做的操作，这时候被迁移的实例上由于leader很多(1/3region)，所以读sst消耗很大，其他机器，则是(2/3region)/机器数，压力相对分散。

3. 集群中经常有实例cpu/io被打满，导致读写变慢，这个点与1类似，这个也会影响读。

基于这些问题，本次针对机器压力情况做leader的调度，解决单机问题导致的整集群写入延迟问题。

本次leader调度是为了解决长尾问题，并非要达到集群写入最优化。





# 方案

1. 目前instance只有quota，使用量。需要增加qps，读写平响，raft排队平响等信息

2. 制定一套leader调度机制，raft排队多的实例直接把leader切走，对于写来说，leader的raft_total_latency是业务能感知的时间

3. instance迁移时，先把leader平均打散，降低被迁移模块单机负载：迁移机器的region数/instance数

4. 通过migrate_concurrency参数设置不同集群的迁移并发度

```java
curl -d '{
    "op_type": "OP_UPDATE_INSTANCE_PARAM",
    "instance_params" : [{
    "resource_tag_or_address" : "hm",
    "params" : [
  
    {
        "key" : "migrate_concurrency",
        "is_meta_param":true,
        "value" : "1"
    }
    ]
    }]
}' http://10.61.70.16:8110/MetaService/meta_manager
```

本次只做统计的写入高负载识别迁移，因此本期不判断select_latency

instance增加信息：dml_latency，dml_qps，raft_total_latency，raft_total_qps

leader调度规则，raft_total_latency超过100倍的集群平均raft_total_latency，同时raft_total_latency/dml_latency超过10倍表示排队。符合要求的instance上所有leader全部迁移。

迁移回判断，dml_latency<集群平均dml_latency的2倍

最多同时5%的实例被判为SLOW

!图片

关注点：正常大请求导致raft_total_latency飙升
