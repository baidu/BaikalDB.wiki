# BaikalDB计算存储分离设计

### 目前架构

BaikalDB生成执行计划树，将一部分执行算子下推到BaikalStore执行，BaikalStore通过RAFT将执行计划从LEADER复制到FOLLOWER。从图中可以看出BaikalStore主从节点都执行了同样的计算量。

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/store%E5%86%85%E9%83%A8%E8%AE%BE%E8%AE%A1/resources/BaikalDB%E8%AE%A1%E7%AE%97%E5%AD%98%E5%82%A8%E5%88%86%E7%A6%BB%E8%AE%BE%E8%AE%A1_image_001.png)

### 计算存储分离架构

BaikalStore由LEADER进行切词、scan、key value序列化和反序列化等计算操作，将计算结果通过RAFT以KV形式复制到FOLLOWER。

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/store%E5%86%85%E9%83%A8%E8%AE%BE%E8%AE%A1/resources/BaikalDB%E8%AE%A1%E7%AE%97%E5%AD%98%E5%82%A8%E5%88%86%E7%A6%BB%E8%AE%BE%E8%AE%A1_image_002.png)

### 存储复制流程

Leader节点处理执行计划 => 对需要修改的行进行加锁get_lock_row => 将delete_row/insert_row/update_row修改请求打包成KV数据 => 通过Raft主从复制

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/store%E5%86%85%E9%83%A8%E8%AE%BE%E8%AE%A1/resources/BaikalDB%E8%AE%A1%E7%AE%97%E5%AD%98%E5%82%A8%E5%88%86%E7%A6%BB%E8%AE%BE%E8%AE%A1_image_003.png)

### 复制流程优化

对于update和delete操作，可能涉及到的行数比较多，如果直接扫描region，打包成kv请求，数据量较大，可能造成Raft Log数据量和内存暴涨。可以采用以下两种方案：

方案1： Leader进行计算加锁操作时统计num_affected_rows。如果num_affected_rows较小则可以直接进行KV复制；如果过大则对执行计划树进行复制，Follower节点执行计算存储。

方案2： 仿照现在的模式，拆分成多个batch，每个batch所修改的数据依然打包成kv进行复制。

目前采用方案2，保留方案1，打包kv时注意压缩数据，例如delete时只打包k就可以。非事务模式，采用batch流水线可能导致一条指令部分成功部分失败，此模式不保证全部成功。

### 多语句事务调整

之前事务流程中为了防止事务之间的死锁，多条语句会先在Leader上执行，然后将计划树存储起来，待prepare时，将begin...prepare打包成一条raft log复制到follower执行。

存储计算分离之后，raft只作为存储数据的复制，不涉及到计算，并且leader上处理加锁，可以将每条语句所修改的数据打包成一条raft log，并且不用先在leader上执行。

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/store%E5%86%85%E9%83%A8%E8%AE%BE%E8%AE%A1/resources/BaikalDB%E8%AE%A1%E7%AE%97%E5%AD%98%E5%82%A8%E5%88%86%E7%A6%BB%E8%AE%BE%E8%AE%A1_image_004.png)

实际执行时，Begin指令不必单独发送，和第一条DML指令一起打包处理即可。

### 全局二级索引调整

带全局二级索引的表，DML操作会涉及到主表和副表，需要保证事务，以上多语句事务调整中的改动不会影响到全局二级索引的逻辑，只需要将全局二级索引中读写操作改为kv即可。

### 倒排索引调整

之前架构导致倒排索引的切词处理会在主从副本上进行，浪费计算能力，分离之后切词等操作只在leader上执行，将计算结果打包成kv数据通过raft复制。

### RAFT切主

新流程中不再对Begin...Prepara指令打包应用Raft，执行过程中有可能发生Raft切主，为了应对这种场景，Follower同Leader一样都需要开事务，发生切主时回滚保证数据一致性。

当发生切主时，Old Leader节点在on_leader_stop时将未prepare的事务回滚，New Leader节点在on_leader_start时，将未prepare的事务回滚，并通过baikalDB的缓存重发事务，New Leader重建lock table，其他的Follower再次收到Begin指令时将本地事务回滚。

### Region分裂

计算存储分离不影响原有的逻辑

### RAFT存储复制需要支持的操作

功能描述put修改操作get没有通过raft读RocksDB的需求，Leader计算时可直接访问本地RocksDBdelete删除操作batch批量操作，同一key的多重操作或不同key的操作打包通过raft复制begin transaction开始事务，配合RocksDB TransactionDB机制commit提交rollback回滚

### 主要代码调整

- 简化1pc 2pc中对plan的操作，存储操作可合并

- on_apply直接对rocksdb进行读写等操作，实现读写和事务等接口，去掉对plan的执行

- scan_node扫描数据建立lock table 缓存batch_row，dml_node对batch_row打包进行raft复制

- follower事务处理

- 倒排索引，切词操作之后和insert流程中其他的kv一起打包

代码实现
