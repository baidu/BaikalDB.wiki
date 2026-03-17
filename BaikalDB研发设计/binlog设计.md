# binlog设计

> 📎 附件: binlog设计V2.docx

## Tidb方案

[https://pingcap.com/blog-cn/tidb-ecosystem-tools-1/](https://pingcap.com/blog-cn/tidb-ecosystem-tools-1/)

[https://pingcap.com/blog-cn/tidb-source-code-reading-24/](https://pingcap.com/blog-cn/tidb-source-code-reading-24/)

tafdb模仿的tidb设计：



![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/resources/binlog%E8%AE%BE%E8%AE%A1_image_001.png)

包含 Pump 和 Drainer 两个组件，Pump用来存储是个集群，Drainer用来处理，是个单点。不同的Drainer实现不同的计算功能。

该版本的主要优点为：

1. 多个 Pump 形成一个集群，可以水平扩容，各个 Pump 可以均匀地承担业务的压力。

2. TiDB 通过内置的 Pump Client 将 binlog 分发到各个 Pump，即使有部分 Pump 出现故障也不影响 TiDB 的业务。

3. Pump 内部实现了简单的 kv 来存储 binlog，方便对 binlog 数据的管理。

4. 原来 Drainer 的 binlog 排序逻辑移到了 Pump 来做，而 Pump 是可扩展的，这样就能提高整体的同步性能。

5. Drainer 不再需要像原来一样读取一批 binlog 到内存里进行堆排序，只需要依次读取各个 Pump 的 binlog 进行归并排序，这样可以大大节省内存的使用，同时也更容易做内存控制。

BaikalDB无法直接复用该设计：

1. 我们有watt作为计算层，因此不需要存储计算分离

2. Drainer单点输出给watt对于58库这种大库是不现实的

设计思路：

1. 增加一个新模块baikalBinlog，可认为是简化版的store，复用现在的region，这样调度可以复用，复用store的service，增加binlog接口

2. Capturer需要做归并排序，需要识别新加入的baikalbinlog

3. 增加binlog的exec_node，存储增加新的cf，FIFO COMPACTION

4. baikalMeta内增加binlog结构，用于创建和调度binglog的region，region路由

5. SchemaInfo配置导出到哪个binlog的配置，不配则不导

6. baikalMeta增加全局时间戳TSO，用于binlog保序

7. baikalDB在事务prepare时把数据binlog数据发送给baikalBinlog模块，commit时再发commit指令。与普通数据存储构成两阶段提交。

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/resources/binlog%E8%AE%BE%E8%AE%A1_image_002.png)

**BaikalDB设计方案**

额外增加一个模块BaikalBinlog，用于存储排序binlog数据

1.存储层功能

l  存储采用rocksdb，FIFO COMPACTION 存文件？

l  采用raft保证冗余

l  增量格式存储采用TableRecord

l  复用SchemaFactory解析Schema信息

l  多个baikaldb提交会乱序，如何保序不漏发数据？

l  存储可认为是简化版的store

l  复用现在的region，这样维护可以复用

l  增加binlog的exec_node，存储增加新的cf，FIFO

**多个baikaldb提交会乱序，如何保序不漏发数据：**

Tidb方案：

Start_ts和commit_ts存储在一起

Pump 查询 leveldb 中大于该 ts 的 binlog 的元数据，如果当前数据为 Prewrite binlog，则必须找到对应的 Commit binlog；如果为 Commit binlog 则继续向前推进。

我的理解：

遇到没有commit的start_ts需要暂停。

实现时需要注意start_ts插入时可能比遍历的点小，需要特殊处理。（暂停等待commit）

```cpp
message Binlog {
	optional BinlogType type = 1;
	// used in Prewrite Commit Rollback
	optional int64 start_ts = 2;
	// used in Commit
	optional int64 commit_ts = 3;
	// used in Prewrite
	optional bytes prewrite_key = 4;
	// used in Prewrite
	optional bytes prewrite_value = 5;
	}
	
	enum BinlogType {
	Prewrite = 0;
	Commit = 1;
	Rollback = 2;
	}
	
	message PrewriteValue {
	optional int64 schema_version = 1;
	repeated TableMutation mutations = 2;
	}
	
	message TableMutation {
	optional int64 table_id = 1;
	repeated bytes insert_rows = 2;
	repeated bytes update_rows = 3;  //一次两条，一条old，一条new
	repeated bytes deleted_rows = 4;
	repeated MutationType sequence = 5;
	}
	
	enum MutationType {
	Insert = 0;
	Update = 1;
	Delete = 2;
	}
```

2.BaikalDB修改

l  每次写请求过来时，缓存成binlog数据，等prepare时把binlog数据发送给BaikalBinlog模块

l  全局索引后baikaldb会缓存操作的数据，可以用来构造binlog结构

l  路由：可以对某个key，例如58库的userd，配置路由公式，事务里第一条sql的userid计算出路由，后续sql都用这个路由

l  获取TSO的client，做成批量获取或缓存形式，比如每1ms（可配，不能太大）缓存1w个tso，请求过来直接缓存中取，这样不会造成网络延迟

3. BaikalMeta修改

全局时间戳TSO，uint64存储，精确到ms的时间戳（42bit）加上逻辑自增（22bit）。TIDB逻辑时间是18bit。可能是为了时间戳多坚持会。

Table增加导出binlog到哪个集群的配置，不配则不导

