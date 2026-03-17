# binlog存储设计

## binlog整体架构

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/binlog%E8%AE%BE%E8%AE%A1/resources/binlog%E5%AD%98%E5%82%A8%E8%AE%BE%E8%AE%A1_image_001.png)

## BaikalBinlog模块简介

BaikalBinlog模块类似简化版的BaikalStore，具有一下功能：

- 存储有序的binlog数据

- 复用BaikalStore Region管理

- 由Raft保证冗余

- Region由BaikalMeta统一调度

- Region不分裂不merge

- 写入层BaikalDB通过轮询等策略保证写入时的负载均衡

- Region个数少，数据量大，应减少迁移

## binlog数据特点

- 全局时间戳TSO保证有序

- 数据结构简单，无执行计划等复杂计算操作，可理解为简单的KV

- 只保存某个时间区间的数据

## 存储方案

BaikalDB事务采样2pc算法，一个成功的事务会写两条binlog，一条Prewrite binlog和一条Commit binlog；如果事务失败，会发一条Rollback binlog。

### RAFT LOG存储

TiDB和TafDB将binlog aappend写入本地文件，然后将元数据记录到leveldb或rocksdb。BaikalBinlog的region通过Raft复制，我们将Raft log直接作为binlog存储，在Rocksdb中新开一个binlog column family，ts为key，raft log(即binlog)为value，因为ts单调递增，适合FIFO COMPACTION，虽然value比较大，但是FIFO COMPACTION将所有sst都放在L0，写放大为1（WAL）。Raft log存储示意图如下：

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/binlog%E8%AE%BE%E8%AE%A1/resources/binlog%E5%AD%98%E5%82%A8%E8%AE%BE%E8%AE%A1_image_002.png)

Raft在on_snapshot_save之后会调用truncate_prefix将snapshot之前的log删除，此处只删除raft log cf中的数据，保留binlog cf中的数据，后续通过FIFO compaction回收。

### DATA 存储

binlog已经存在binlog cf中，on_apply时不必再次存储，data cf中以start/commit ts为key，binlog type为value，用于区分binlog类型，可以按ts 顺序遍历binlog。commit_ts为key时，start_ts为value，可以直接在binlog cf中索引到prewrite binlog。

当 Capturer 向 baikalbinlog 请求获取指定 ts 之后的 binlog 时，BaikalBinlog 则查询 data cf 中大于该 ts 的 binlog 的元数据，如果当前数据为 Prewrite binlog，则必须找到对应的 Commit binlog；如果为 Commit binlog 则继续向前推进。

在无异常的情况下，在ts之前的prewrite中数据应该被commit或rollback，如果找到commit或rollback，则在ts之前的数据都确定有序，此时持久化ts,代表我们已经同步到ts时间戳，当Capturer请求ts1(ts1 < ts)时间戳以后的数据，我们遍历data cf，取出ts1 - ts之间的commit数据信息即可。

这里有个问题，如果 BaikalStore 成功写入了数据，并且 BaikalBinlog 成功接收到了 Prewrite binlog，则该事务就提交成功了，那么如果在 baikaldb 发送 Commit binlog 到 BaikalBinlog 前发生了一些异常，导致 没有接收到 Commit binlog，那么 就会一直找不到某些 Prewrite binlog 对应的 Commit binlog。这里需要特殊处理，如果某个 Prewrite binlog 超过了十分钟都没有找到对应的 Commit binlog，则通过 binlog 数据中的 prewrite_key 去查询 BaikalStore 该事务是否提交，如果已经提交成功，则 返回该事务的 commit_ts；否则就丢弃该条 Prewrite binlog。

start_ts插入时比遍历点小：遍历点适当延后，需要预留一定的时间窗口，降低此类情况发生的概率。如果发生需特殊处理，极端情况可能导致不一致

### 数据收集

参考tafdb方案：

假设目前BaikalBinlog1中存储binlog为{1,5,8},BaikalBinlog2中存储binlog为{2,4,12},BaikalBinlog3中存储binlog为{3,6,9}。此时我们获取ts 0以后的数据，如果我们直接收集并归并排序，则我们得到的数据集将是{1,2,3,4,5,6,8,9,12}在接收并持久化数据点12后，如果BaikalBinlog1再次接受到10这个ts的数据，而我们Capturer此时持久化的ts点为12，只会向其他Capturer要求获取12以后的数据，则会出现丢失数据的情况。

算法设计:
这里我们设计了去最后点的算法进行确保数据不丢，具体做法为假设现在收集上来的数据为BaikalBinlog1{1,5,8,10},BaikalBinlog2{2,4,12,13},BaikalBinlog3{3,6,9,18},此时我们取所有BaikalBinlog中最大的数集合的最小值既{10,13,18}中最小值10，我们此次只归并所有数据后，获取0-10之间的所有数据，既待持久化的数据点为10，数据集为{1,2,3,4,5,6,8,9,10}，下次在去BaikalBinlog集群中获取ts 10以后的数据，这样就能保证数据不丢失。

证明:

参考文档

### 数据冗余

通过Raft保证数据的冗余，Raft会定时对数据做snapsot，add_peer时会从Leader拉取snapshot。BaikalStore Region的snapshot信息包含两个文件，region_data_snapshot.sst 和 region_meta_snapshot.sst。BaikalBinlog Region的数据主要在Raft log中，所以除了这两个sst文件还需要保存binlog为region_binlog_snapshot.sst文件，在on_snapshot_load时将三个sst文件ingest进RocksDB。

风险：

- BaikalBinlog Region数据量较大，add peer性能需要关注

- FIFO COMPACTION 所有的sst全部在L0，当key重叠比较多时，读性能回下降，add peer时势必会打乱binlog cf key的递增特性，可能会导致读性能不可预期

### fake机制

BaikalBinlog会通过心跳获取集群的ts，每隔一个心跳间隔，BaikalBinlog都会向自身提交一个内容为空的binlog，以此保证时间戳的前进

## Binlog client

Binlog client封装baikaldb与baikalbinlog的rpc以及region路由功能，兼容baikaldb schema和心跳：

- 轮询方式将binlog发送的baikalbinlog模块，保证数据均衡

- commit binlog和prewrite binlog在同一region

风险：

事务prepare时，prewrite binlog同时发往baikalbinlog模块，为保持两阶段提交的特性，必须保证prepare和prewrite binlog都完成才能进行第二阶段，但是prewrite binlog数据量较大，耗时可能大于prepare，拉低整个事务性能

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/binlog%E8%AE%BE%E8%AE%A1/resources/binlog%E5%AD%98%E5%82%A8%E8%AE%BE%E8%AE%A1_image_003.png)

## BaikalMeta

兼容现有region调度：

baikalstore region有区间的概念，binlog region无区间概念，为兼容心跳，分裂，merge等机制，binlog table建表工具需要为binlog region分配区间。

分裂和merge是个繁琐的流程，避免调度的复杂性，binglog table应避免分裂和megre，如果出现binglog table region少，成为集群瓶颈时，可增加binlog table，只要保证相同业务的不同binlog table被同一Captcure收集即可

binlog table、Capture对应关系：

多对一，一个binlog table只能被一个Capture收集，一个Capture可以收集多个binlog table

Capture单点：

Capture单点输出给watt对于58库这种大库是不现实的，可以按userid分片，写入不同的binlog table，被多个Capture 收集，避免单点

