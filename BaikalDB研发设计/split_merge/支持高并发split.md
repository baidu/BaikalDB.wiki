# 支持高并发split

# 一、背景说明：

baikaldb的region分裂流程：

- 中间分裂（region A → 新region B）

   1. peer leader触发分裂，本地扫rocksdb获取split_key

   2. 向meta发送 pb::OP_SPLIT_REGION 请求，分配（replica - 1）个store，meta走一遍状态机，分配新的region_id（B），持久化 max_region_id

   3. init regionB第一个peer（region A leader所在的store上，即触发分裂的store）

   4. regionA状态机apply日志 pb::OP_START_SPLIT，apply之后， 记录split_start_index(apply_index+1)

   5. write_local_rocksdb_for_split，从split_key开始扫rocksdb一直到end_key，写sst，ingest_data_sst

      1. 主键/全局索引key：region_id.index_id.split_key → new_region_id.index_id.split_key 

      2. 其他key：region_id.index_id → 判断value是否在（split_key，end_key） → new_region_id.index_id

   6. 对prepared_txn，发送给regionB

   7. regionB做snapshot

   8. regionB补齐三副本

   9. send_log_entry_to_new_region_for_split，从split_start_index开始从rocksdb扫raft log，batch发送给regionB，直到达到禁写条件：

(_applied_index - 发送的最后一个log index) < write_count_max

   10. 开始禁写

   11. 把剩下的raft log发送给regionB

   12. 给regionB发送  pb::OP_ADD_VERSION_FOR_SPLIT_REGION，走一边状态机，transfer leader

   13. 给自己发送 pb::OP_VALIDATE_AND_ADD_VERSION，走一遍状态机，完成分裂，transfer leader

- 尾分裂（region A → 新region B）

   - 向meta发送 pb::OP_SPLIT_REGION 请求，分配（replica）个store，meta走一遍状态机，分配新的region_id（B），持久化 max_region_id

   - init regionB第一个peer，补齐三副本

   - 禁写，apply  pb::OP_START_SPLIT_FOR_TAIL，在on_apply的时候扫描最后一个key，生成split_key

   - 给regionB发送  pb::OP_ADD_VERSION_FOR_SPLIT_REGION，走一边状态机，transfer leader

   - 给自己发送 pb::OP_VALIDATE_AND_ADD_VERSION，走一遍状态机，完成分裂，transfer leader

baikaldb和region分裂和其他kv/db系统分裂最大的不同是：

- 数据key有regionID的前缀，导致分裂需要改写数据key

现在的问题：

- 问题一：分裂成功，但是分裂过程中/后导致了段时间的pvlost（本质还是写流量大+一些限制不够严格）：

   - 1、禁写期间，等锁超时

   - 2、分裂成功，新region transfer leader，新leader apply_index比较小，在追apply日志期间，短暂的Not leader。 （DMP）

- 问题二：高并发写的情况下，regionA一直在send log entry给regionB，导致一直达到不了禁写的条件，一直无法分裂，region越来越大。 （写流量过大，加全局索引）

- 问题三：业务大数据量导入场景，高并发写，容易出现无法分裂，出现热点region，导入数据耗时久。 （建表预分裂，已经支持了）

# 三、方案设计

## 1、禁写时写失败问题

### a）baikaldb加上重试

FetcherStore::send_request

db访问store，如果error code是：pb::DISABLE_WRITE_TIMEOUT，和NOT_LEADER一样进行重试，最多重试5次

### b）禁写参数

现在禁写的条件是：

当目前_apply_index - 已发送的log_entry_index < while_count_max

int64_t average_cost = _dml_time_cost.latency();
int write_count_max = 1000000 / average_cost / 2;

监控线上有6s+的禁写时间，需要调参，尽量让禁写时间短

## 2、分裂结束Not leader问题

### a）transfer leader参数

int64_t average_cost = _dml_time_cost.latency();
if ((_applied_index - max_applied_index(最大follower的apply_index)) * average_cost < FLAGS_election_timeout_ms(10000) * 1000LL) {

目前就遇到DMP，新region切leader 追apply log问题，参数化限制，支持动态可配。

if ((_applied_index - max_applied_index(最大follower的apply_index)) * average_cost < FLAGS_transfer_leader_limit) {

## 3、写入量过大导致无法分裂

### a）加速log entry的发送

目前log entry是单bthread向新region leader发送query RPC，新region on_apply了这条日志才在 DMLClosure::Run() 里面才返回response

**加速发送：**

- 并发发送：有指令乱序问题 X 

   - 比如 insert A， delete A，乱序发送成 delete A， insert A，数据会不一致。

- 串行batch发送：✓

   - 每次batch 20条日志发送给新region，减少网络开销

   - 新region收到请求，解析20条日志，一条条的replay

- 不等on_apply就返回 ✓

   - braft没有on_committed的回调，仅apply不保证log entry落盘&commit。

- 流程设计：

   - 发日志走batch发送logEntry+异步执行dml，如下图

   - 1小时还没达到禁写条件，强制禁写支持分裂完成

   -  

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/split_merge/resources/%E6%94%AF%E6%8C%81%E9%AB%98%E5%B9%B6%E5%8F%91split_image_001.png)

   - 思想：

      - 原本的逻辑是：新region处理分裂region发送过来的请求，和处理db发过来的请求一致。

      - improve：快速复制日志，新region每个peer（包括leader）类似于regionA的follower，不走query接口，统一事务/非事务，都在on_apply里面将日志丢到异步队列，异步做dml。

         - 新region的所有peer，在on_apply的时候不判断leader，按照follower的逻辑执行。

   - on_commit返回+异步执行：

      - 最后一步OP_ADD_VERSION_FOR_SPLIT_REGION，等队列排空在禁写里，需要测试禁写时间，尽可能让禁写时间短

   - 异常处理：

      - 切主

         - batch部分storeReq on_apply了结果切leader返回NOT_LEADER了，从断点开始继续发。

      - crash & recovery

         - 继续从apply_index继续执行

   - 只要发送的够快，就不会出现一直分裂不了的情况

   - 需要对比测试性能

TODO MARK:

baikalStore分裂发logEntry给新region，或者baikaldb给store发req，遇到NOT_LEADER会重试，但是存在false negtive问题，后续需要加幂等。

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/split_merge/resources/%E6%94%AF%E6%8C%81%E9%AB%98%E5%B9%B6%E5%8F%91split_image_002.png)

## 4、TTL表的split Key选择bug

TTL表的_num_table_lines不准，导致一直获取split key失败（hm集群大量case）

使用rocksdb的TablePropertiesCollection： 

store 分裂的bthread定期会检查region是否需要更新approx_size，当需要更新的时候，用TablePropertiesCollection同时更新region的_num_table_lines;

```java
rocksdb::TablePropertiesCollection props;
_rocksdb->get_db()->GetPropertiesOfTablesInRange(_data_cf, &ranges[0], ranges.size(), &props);
uint64_t sstable_count = 0;
for (const auto& item : props) {
    sstable_count += item.second->num_entries;
}
```

- rocksdb原生支持 num_entries的property，flush/compaction生成sst的时候，会把这些property持久化到sst的head。

- 每个sst头部都会持久化num_entries

- GetPropertiesOfTablesInRange 提供一个range，会找到所有key范围和range有重叠的sst的props返回

## 5、长期+收益评估 【TODO...】

a）对于没有局部索引的表，加新的cf，数据key去掉region_id的前缀，来防止分裂时的复制数据...

改动量大，要兼容之后再加局部索引，先MARK，持续观望。

b）选择split_key的时候，无需扫描rocksdb，通过 Table Properties Collector 对数据进行采样，每隔一定的数据条数或者大小记录一个采样点，那么分裂的时候只需要根据这些采样点来估算出一个分裂点即可。

[https://www.cnblogs.com/myd620/p/13061632.html](https://www.cnblogs.com/myd620/p/13061632.html)

使用rocksdb的 UserCollectedProperties。

使用test：

**     采样：**

rocksdb加入一个名为"key_samples" 的 UserCollectedProperties

每个sst对应一个 TableKeyCollector，主要维护：

std::set<std::string> _key_samples;

每 1024 * 64 个rocksdb::EntryType::kEntryPut，insert{ 当前的key };

**    获取split_key:**

获取rocksdb所有sst的key_samples UserCollectedProperties，将在region start_key, end_key) 范围内的key_samples加入到一个vector，sort取中值作为split_key。

注意：

- 自定义信息是写在sst header里，memtable中的数据无法采样

- flush/compaction生成sst的时候，调用回调生成用户自定义属性。

- 存量的sst，需要compaction之后才有采样数据 → 如果取不到采样key，或者采样key比较少，按之前扫rocksdb拿split_key（过渡期间）

- 可以对比下性能

# 附

问题一、问题二：

- 由于baikaldb分裂需要改数据的特性，绝大多数竞品都是不需要改数据的，region分裂比较轻量，暂无参考意义。

- 如taf、tikv等：

   - [Master 模块#split%E6%B5%81%E7%A8%8B

   - 线程模型优化-IO分离

问题三：

- Tidb

   - 支持 table partition 预分裂 Region 功能，该选项可以在建表时预先分配 table Region，避免建表后大量写入造成的写热点

   - [https://docs.pingcap.com/zh/tidb/stable/sql-statement-split-region#pre_split_regions](https://docs.pingcap.com/zh/tidb/stable/sql-statement-split-region#pre_split_regions)

   - create table t (a int, b int,index idx1(a)) shard_row_id_bits = 4 pre_split_regions=2; // 建表同时指定预分裂数

   - SPLIT TABLE t BETWEEN (-9223372036854775808) AND (9223372036854775807) REGIONS 16; // 均匀切分数据region

   - SPLIT TABLE t BY (10000), (90000); // 不均匀切分数据region

   - SPLIT TABLE t INDEX idx1 BETWEEN ("a") AND ("z") REGIONS 25; // 均匀切分索引region

   - SPLIT TABLE t1 INDEX idx4 BY ("a", "2000-01-01 00:00:01"), ("b", "2019-04-17 14:26:19"), ("c", ""); // 不均匀切分索引region

