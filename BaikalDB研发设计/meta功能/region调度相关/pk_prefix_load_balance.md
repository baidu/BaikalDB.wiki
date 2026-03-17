# pk_prefix load balance

# 一、解决问题

re集群大户打散

相关卡片： 

典型案例：FC_ES.wordinfo，属于同一个userID的region分布不均衡，多个region leader落到同一个store上，影响查询性能。

**业务当前受影响程度：**

jingyi之前统计了每天2次pvlost，一次是unitinfo并发太高导致的，已经让业务限制并发；还有一次就是这个大户问题导致的

!图片

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/meta%E5%8A%9F%E8%83%BD/region%E8%B0%83%E5%BA%A6%E7%9B%B8%E5%85%B3/resources/pk_prefix_load_balance_image_001.png)

# 二、方案设计：

## **1、治理存量**

step 1、 增加表上的开关

- meta维护 tableID → pk_prefix_dimension

- pk_prefix_dimension：打散维度（如1，2...）

- example

   - 比如wordinfo，主键为[userid UINT32, winfoid UINT64]，设置pk_prefix_dimension=1，表示按照region StartKey中的前1个，也就是userid进行region&peer&leader的打散

   - 希望达成：不同region的startKey中的userid要是一样，则尽可能打散到不同的store上。

step 2、收集信息

- meta在收到store的心跳，拿到属于该表的region信息

   - meta目前已经维护了

      -  instance_address → tableID → vector<regionID>;  

      -  instance_address → tableID → leader_count

   - 开启了pk_prefix balance的表还需要维护： 

      -  instance_address → tableID_pk_prefix → vector<regionID>;  

      -  instance_address → tableID_pk_prefix → leader_count

   - 聚合startKey以pk_prefix开头region信息

- example

   - peer信息：

      - 10.77.32.153:8225 → 2600_31784516 →  {9545777};

      - 10:77:24:50:8225 → 2600_31784516 →  {9548183; 9295970.....20个regionID};      

   - leader count:

      - 10.77.32.153:8225  →  2600_31784516 →  1;

      - 10:77:24:50:8225   →  2600_31784516 →  21;

- 收集信息至少三个store心跳周期才能按照以上收集到的信息做调度决策

step 3、meta处理store的心跳

*兼容表的balance和pk_prefix的balance*

*pk_prefix balance优先级 > table peer load balance优先级*

1）peer load balance

当前逻辑：store上报的region按照表的维度进行聚合，计算每个表 average_peer_count = 总peer数 / store数 * 1.05，table_migrate_peer_count = store上该表peer数 - average_peer_count，调度走table_migrate_peer_count个region peer。

如果表开启了pk_prefix balance：

1、统计心跳上报的所有pk_prefix，维护table_pk_prefix → vector<regionID>,  table_pk_prefix → region_count

2、遍历上报的pk_prefix，计算平均值

average_peer_count = pk_prefix下总peer数 / store数 * 1.05，维护 tableID → pk_prefix → (peer_count - average_peer_count)，这个表在pk_prefix维度上需要迁移peer的总数 pk_prefix_migrate_peer_count

3、选择region peer进行迁移

table_migrate_peer_count >= pk_prefix_migrate_peer_count：

遍历 pk_prefix → migrate_count，随机从pk_prefix对应的region vector遍历，构建migrate_count个pb::AddPeer

再按照表级的peer load balance，构建剩下的（table_migrate_peer_count - pk_prefix_migrate_peer_count）个pb::AddPeer

table_migrate_peer_count < pk_prefix_migrate_peer_count：

遍历 pk_prefix → migrate_count，随机从pk_prefix对应的region vector遍历，构建migrate_count个pb::AddPeer，还是迁移走pk_prefix_migrate_peer_count个peer

选择add peer的store：min策略， 候选store上对应pk_prefix的region数需要 < average，再选择其中table维度的peer负载最小的store

直到构建了需要迁移peer个数的pb::AddPeer或者达到每个表的load balance阈值FLAGS_balance_add_peer_num = 10

4、下一次store心跳上报，发现peer count > replica

选择remove peer的store：候选peer上对应pk_prefix的region数需要 > average，选择其中table维度的peer负载最大的store

2）leader load balance

当前逻辑：store上报的leader peer按照表的维度进行聚合，计算每个表 average_leader_count = 总leader数 / store数 * 1.05 ，table_transfer_leader_count = store上该表leader数 - average_leader_count，则transfer走table_transfer_leader_count个leader。

如果表开启了pk_prefix balance：

1、统计心跳上报的所有pk_prefix，维护 pk_prefix → leader_count

2、遍历上报的pk_prefix，计算平均值

average_leader_count =  floor ( pk_prefix对应的region_count / store_count )  ， 维护pk_prefix → transfer_count  (  leader_count - average_leader_count * 1.05 )  ，这个表在pk_prefix维度上需要transfer_leader的总数：pk_prefix_transfer_leader_count

3、选择region peer进行transfer leader

table_transfer_leader_count >= pk_prefix_transfer_leader_count:

遍历 pk_prefix → transfer_count，随机从pk_prefix对应的region vector遍历，构建transfer_count个pb::TransLeaderRequest

再按照表级的leader load balance，构建剩下的（table_transfer_leader_count - pk_prefix_transfer_leader_count）个pb::TransLeaderRequest

table_transfer_leader_count < pk_prefix_transfer_leader_count:

遍历 pk_prefix → transfer_count，随机从pk_prefix对应的region vector遍历，构建transfer_count个pb::TransLeaderRequest，还是迁移走pk_prefix_transfer_leader_count个leader

选择新leader peer的store：候选peer上对应pk_prefix的region数需要 < average，选择其中table维度的leader负载最小的store

## **2、预防出现**

**split**

region split的时候选store:

- 采用rolling选择策略选择store （done，已上线）

   - 尾分裂：需要选择1个新分裂region的peer store

   - 中间分裂：新分裂region的1个peer在触发分裂的store，还需要另外选择两个分裂过程中add peer补齐副本的store

- rolling选择store的时候**排除分裂region的三个peer所在的store**

- region中间分裂完成，**新region立即transfer leader**

## **3、使用**

支持动态添加、删除、更改pk_prefix load balance

复用pb::SchemaConf

message SchemaConf {
          optional bool need_merge = 1;
          optional bool storage_compute_separate = 2;
          optional bool select_index_by_cost = 3;
          optional int64 op_version = 4;
          optional string op_desc = 5;
          optional float filter_ratio = 6;
          optional BackupTable backup_table = 7;          optional int32 pk_prefix_balance = 8;
};

复用

*handle schema_conf **TableName **pk_prefix_balance** Value*

进行open/close pk_prefix balance

*show schema_conf **pk_prefix_balance**   *

查看开启了pk_prefix balance的表

## **4、可监测性**

如果设置了大户拆散，能简单的查看一个表的大户情况，以及打散效果

*show big_pk_prefix tableName; *

result = [ pk_prefix, 总region_count, 单个store上最多leader数 ]；

返回TOP 10最大的：（max_leader_one_store / region_count）

# 三、测试

已同步qa，qa会参与测试

附：部分调度 & 热点问题设计，暂时用不太上....

TIDB：

- [https://zhuanlan.zhihu.com/p/164847269](https://zhuanlan.zhihu.com/p/164847269)

TafDB：

- 常规leader/peer load balance

- 将流控、热点问题综合为一类问题，综合考虑，实现采集+上报+决策+调度的全路径

- be监控信息（qps，正在处理的请求数量，慢请求数，cpu_idel），be上报top 10热点store、replica给meta，meta进行决策，保证热点机器上面不会有太多leader。

- 处理热点replica

   - 先split再balance，balance选取cpu负载低&没有在top集合里面的。

   - tafdb的split：原tablet的三个replica原地分裂出新tablet的replica，组成新的tablet，轻量，不需要动用户数据（rocksdb）

- 不能解决单key热点

- TafDB 热点方案整体设计，[[design] 热点均衡策略方案]()

bytekv：

- region分裂，轻量，不动数据，分裂完成log和改region范围log batch apply到状态机，保证原子性

- region#1 三个peer在原store进行split，之后再进行peer调度，有吞吐的监控，只有当负载高了才会去调度打散peer

   - 盘（一个盘就是一个rocksdb实例）级别的read & write qps

- 分裂和调度解耦

