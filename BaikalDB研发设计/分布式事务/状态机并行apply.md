# 状态机并行apply

## 一、背景

baikaldb执行DML在leader上是先在状态机外并发执行，执行成功后提交raft log，follower上是单线程apply日志到状态机，导致follower成为瓶颈。

## 二、问题

- 高并发时raft log堆积导致内存消耗大

- transfer leader时新leader日志迟迟没有apply导致不能提供服务

- num_table_lines维护不准确

如果follower并行apply日志能够解决这些问题，目前baikaldb已经实现KV模式。

非事务模式:

- 每条DML都记录num_table_lines、applied_index、_data_index

事务模式：

- 第一条DML时记录<txn_id、applied_index>用于恢复时读取log的起点、_data_index

- write_pre_commit——COMMIT——write_meta_after_commit流程用于判断COMMIT是否执行完成，commit_meta_mutex保证在在COMMIT期间不做open_snapshot，因为我们自定义发送snapshot的数据包括rocksdb的最新数据+事务begin开始的raft log，如果已经执行COMMIT但是write_meta_after_commit还未执行，会导致事务重发，事务DML不幂等会导致数据不一致

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%86%E5%B8%83%E5%BC%8F%E4%BA%8B%E5%8A%A1/resources/%E7%8A%B6%E6%80%81%E6%9C%BA%E5%B9%B6%E8%A1%8Capply_image_001.png)

KV模式下操作raft log回放是幂等的，考虑只维护txn_id、applied_index、_data_index，不维护num_table_lines

## 三、实现方案

KV操作包括PUT、DELTE，重复写入rocksdb是幂等的，不同的key并行写入完全没关系，相同key需要考虑happens-before关系，并发写入可能出现老数据覆盖新数据。

TiDB/CockroachDB的encode_key=user_key+时间戳，相同的user_key自然有序，时间戳大的数据更新，encode_key可以看做是不同的key，并发写入rocskdb没关系，没有覆盖问题。

因此优化思路：异步并行apply——不同key完全并行apply，相同key串行apply，相同事务串行

其他要求：一条日志内的KV应该在同一个writebatch

具体实现：

1. 每个region使用多个执行队列ExecutionQueue并行apply raft log，将raft log转换为kv-pairs提交给执行队列记为一个task

2. 使用一个conflict_set保存正在并行apply的keys的sign，用于冲突判断，conflict_set中数据为<key_sign> 

3. on_apply中解析raft log的kv-pairs，判断key之前是否在conflict_set中

4. 如果不存在：
- 非事务：按照一定方式(rr，执行队列长度)分配一个队列去执行
- 事务：根据txn_id shard到一个执行队列(保证同一个txn_id的执行在一个队列里)执行

5. 如果存在，等待所有执行队列排空，即key冲突作为barrier，队列排空后，清理conflict_set，走步骤4

6. 队列中每个task的执行，如果是事务第一条，标记write_begin_index，记录该事务开始的txn_id、applied_index、_data_index

7. 定期记录applied_index、_data_index

# 四、细化

限制：

1、只支持开启了kv模式表

主要问题：

1. log间kv冲突如何检测

2. apply_idx的维护和持久化，crash之后回放日志/事务

核心：不同key完全并行apply，相同key串行apply，相同事务串行

### log间kv冲突如何检测

- conflict_map [ primary/uniq key,   cond ]，当前10个队列里异步执行log涉及的所有key，用来检测日志间冲突依赖

- 当一个log需要丢到一个异步队列执行

   - 1、遍历所有的kv，对每个primary/uniq key，检查conflict_map

      - 如果有冲突，等待在对应的cond，等待队列里冲突log执行完被唤醒

      - 如果没有冲突，insert conflict_map [ key, cond ] 

   - 2、选一个队里执行

      - 非事务：随机丢一个异步队列执行

      - 事务：按照事务id shard到一个队列执行

         - 如果是事务第一条，标记write_begin_index，记录该事务开始的txn_id、applied_index、data_index

   - 3、delete conflict_map [ key, cond ]，并唤醒等在cond的log

### apply_idx的维护和持久化

- 维护长度为100的atomic<bool>数组

- 每个log执行前，检测 logid % 100 的标记位

   - 如果是false，说明 logid - 100的日志被执行完，持久化 apply_idx = logid - 100

   - 如果是true，说明 logid - 100的日志还在执行，等待logid - 100的日志执行完。

- log开始执行的时候，先标记 logid % 100状态为 true，执行完，标记  logid % 100状态为 false

- crash之后，最多回放 atomic<bool>数组长度 的日志 + 未完成事务的回放。

### 模式切换时

- 当KV + 并行apply / 非KV 模式相互切换时，可能同时存在两种log（kv log和非kv log）

- 执行 kv log需要等所有的非kv log执行完

- 执行 非kv log需要等所有的 kv log执行完

## 五、参考

[MySQL 并行复制演进及 MySQL 8.0 中基于 WriteSet 的优化](https://zhuanlan.zhihu.com/p/37129637)

[sofa-jraft：A high-throughput parallelized state machine](https://github.com/sofastack/sofa-jraft/issues/614)

MySQL 8.0 中引入参数 binlog_transaction_depandency_tracking 用于控制如何决定事务的依赖关系。该值有三个选项：默认的 COMMIT_ORDERE 表示继续使用5.7中的基于组提交的方式决定事务的依赖关系；WRITESET 表示使用写集合来决定事务的依赖关系；还有一个选项 WRITESET_SESSION 表示使用 WriteSet 来决定事务的依赖关系，但是同一个Session内的事务不会有相同的 last_committed 值。

在代码实现上，MySQL采用一个 vector<uint64> 的变量存储已经提交的事务的HASH值，所有已经提交的事务的所修改的 主键和非空的 UniqueKey 的值经过HASH后与该vector中的值对比，以判断当前提交的事务是否与已经提交的事务更新了同一行，并以此确定依赖关系。该向量的大小由参数 binlog_transaction_dependency_history_size 控制，取值范围为 1-1000000 ，初始默认值为 25000。 同时有参数 transaction_write_set_extraction 控制检测事务依赖关系时采用的HASH算法，有三个取值 OFF| XXHASH64 | MURMUR32， 如果 binlog_transaction_depandency_tracking 取值为 WRITESET 或 WRITESET_SESSION, 那么该值取值不能为OFF，且不能变更。

状态机并发apply调研
