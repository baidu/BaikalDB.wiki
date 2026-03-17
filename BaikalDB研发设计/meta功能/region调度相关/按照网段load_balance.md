# 按照网段load balance

# 一、当前baikalMeta选取store instance的模式

当前baikalMeta选择store instance进行peer调度有以下两种方式：

select_instance_min

- 策略：

   - 拿到对应resource tag下面的所有store instance，遍历

      - 过滤指定logical_room之外的instance，磁盘使用量>80%的instance，非Normal状态的instance...

   - 如果传入的average count=0，则直接选择store instance里面，属于传入tableID的region数最小的instance（table维度的负载最低）

   - 如果传入的average count>0，则先过滤出store instance里面，属于传入tableID的region数 < average count的instance，random选择一个

      - average count = 表region数 * replica / resource tag下的instance数

   - 会完整遍历一次resource tag下所有的instance

- 场景：

   - store心跳上报，触发peer load balance

      - 设置了replica_dist，指定store所在的logical_room中，select_instance_min获取一个instance add_peer（也就是在本logical_room内的instance进行peer的负载均衡）

      - 没设置replica_dist，就是在整个resource tag下的instance， select_instance_min获取一个instance，进行peer的负载均衡

   - learner peer load balance

   - split的时候，baikalMeta leader能做决策（经过3个store心跳周期后才可以做决策）：

      - 尾分裂选择第一个peer store

      - 非尾分裂选择replica-1个需要add_peer的store

      - 如果设置了主机房，则指定从主机房中选store

select_instance_rolling

- 策略：

   - map< resource tag → _last_rolling_instance>

   - 从resource tag对应的_last_rolling_instance 为起点开始遍历resource tag下的store instance，轮询找到第一个合法的instance就返回

   - 判断instance是否合法

      - 过滤指定logical_room之外的instance，使用>80%的instance，非Normal状态的instance，不在传入的exclude_stores里......

- 场景：

   - 如果判定了一个instance为dead，则下store之前，需要补齐其上所有region的peer，rolling选择instance进行补peer的

      - 相同resource_tag，如果是replica_dist，则指定本logical_room的instance进行add peer

      - 如果上面有learner，则也是通过rolling选择instance进行补learner的peer

   - 如果一个instance状态为migrate，则通过rolling选择instance进行补副本

      - 相同resource_tag，如果是replica_dist，则指定本logical_room的instance进行add peer

      - 如果上面有learner，则也是通过rolling选择instance进行补learner的peer

   - 处理store心跳，发现region少副本

      - rolling选择一个instance进行补副本

      - 如果指定了副本分布，且发现了一个逻辑机房的peer数 < 指定数，指定该逻辑机房，rolling选择一个instance发送add_peer进行补副本

   - 创建表

      - rolling选择init_region的instance

   - split的时候，baikalMeta leader不能做决策（没经过3个store心跳周期）：

      - 尾分裂选择第一个peer store

      - 非尾分裂选择replica-1个需要add_peer的store

      - 主机房中选，如果设置了主机房

当前存在的问题：

- 选择store的时候，没有考虑网段的信息，会存在一个region 三个副本，两个甚至三个peer都在一个网段上，如果遇到该网段网络故障，这个region直接无法提供服务。

- 考虑在select_instance_min和select_instance_rolling两种选择策略里，加入网段维度的过滤条件。

- 根据机架感知负载均衡，考虑到按照机架位信息进行load balance可能信息不太准确，考虑还是通过ip来进行划分网段。

# 二、设计方案

**1、新增数据结构**

新增gflag：

peer_balance_by_network_segment  默认false

新增数据结构（粗略）：

```cpp
MetaStateMachine
// 开关：resource tag -> 是否开启网段load balance
std::map<std::string, bool> _resource_network_load_balance;
   
   
ClusterManager:
// resource_tag → 网段prefix，如"1.2.3"  →  {1.2.3.0:1111, 1.2.3.1:1111}
std::map<string, std::map<string, set<string> > >  _network_segment;   // 按照网段进行划分/索引instance
...
```

**2、网段划分**

在meta启动时：

on_snapshot_load，load_instance_snapshot：meta load snapshot，ingest sst，从rocksdb里面获取元信息pb，解析出所有的instance之后，对每个resource tag从_network_segment_prefix=16开始

- 按照ip前prefix位，划分网段，构建 _network_segment

- 如果上一步划分网段类型太少，比如线上cip ct机房所有instance ip都是10.77.x.x，只能划分出一个，则_network_segment_prefix += 2，重新进行划分

- 检测是否有一个网段instance数 / 总instance数 > 33%，说明网段下instance数量分布不均，则_network_segment_prefix += 2，重新划分

   - *希望网段划分之后，每个网段的instance数量尽可能均匀，以防止例如instance数量分别只有10，1，1的网络分布，容易造成store的负载不均*

- 直到网段个数 >= 10 (10这个数值可以在打点测试的时候看效果进行调整) 或者_network_segment_prefix == 32 ( 退化成按ip来选instance，即 peer_balance_by_ip，例如BZ-p2-nj机房只有6个store)，结束划分

- 之后_network_segment_prefix保持不变

每次进行instance变动时（add/drop instance），同样维护 _network_segment

考虑：

*按照prefix来进行划分，而不是1.2.3.4的前两位 or 前三位：线上很多机房，按照前两位来，划分的网段过于少(1-3个)，按照前三位来，划分的网段很碎，很多一个网段就一个store instance。*

*如cp nj：40个实例，按照前两位划分只有4个网段，前三位划分有30个网段*

*如cip ct：60个实例，按照前两位划分只有1个网段，前三位划分有24个网段*

*如hm yq：100个实例，前两位划分有10个网段，前三位划分有65个网段*

**3、****select_instance_min策略：**

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/meta%E5%8A%9F%E8%83%BD/region%E8%B0%83%E5%BA%A6%E7%9B%B8%E5%85%B3/resources/%E6%8C%89%E7%85%A7%E7%BD%91%E6%AE%B5load_balance_image_001.png)

** **

> 📎 附件: 2

**
**

如果开启了peer_balance_by_network_segment。例如region三个peer分别在网段ABC，在A的peer负载高进行peer load balance选择一个store add_peer

- 轮询resource tag下的所有网段（ABCDEFGHI）

   - 检测和当前region所有peer是否有网段重叠，如果有（ABC），跳过本网段的所有store instance

   - 对于一个和当前region所有peer没有重叠的网段（DEFGHI），遍历其下的所有store instance

      - 检测normal状态，相同的physical room，存储不超过80%，region count < average num...

      - 满足条件的加入候选列表

- 如果非重叠网段（DEFGHI）没有候选者，则**fallback**从重叠网段（ABC）进行选择candidate_instance

- 返回最低负载的instance / 随机从候选列表中选择一个instance

- 分析

   - 按照网段拆成两个集合，网段重叠和网段不重叠

   - 复杂度和当前一样，最多遍历一遍resource tag下所有的instance

没开启peer_balance_by_network_segment，走之前的选择逻辑

**4、****select_instance_rolling策略**

如果开启了peer_balance_by_network_segment

- 从_resource_tag_rolling_network_segment获取本resource tag上次rolling pick instance的网段，从该网段的下一个网段为起点，开始遍历resource tag下面的网段，轮询方式如下图右所示：

   - 检测到当前预选instance是否和当前region peer有网段重叠，如果重叠则跳过

   - 检测到当前预选instance和region peer没有网段重叠，检测instance状态，如可选则返回改instance，否则继续查找下一个instance

- 返回满足条件的instance，同时更新上次当前pick『指针』，下次rolling从该指针位置开始轮询

- 分析

   - 复杂度和当前一样，遍历，不过过滤维度多了网段信息，从一维（resource tag → last rolling instance）→ 二维（resource tag → last rolling network segment →  last rolling instance）

   - 如果无可选instance，例如只有网段A,B,C,D,E。E只有一个instance，region5副本，现在4个peer，分别在ABCD网段，E网段唯一instance状态非normal 

      - **fallback**：从重叠网段ABCD选择一个instance，保证rolling一定可以选择出instance

没开启peer_balance_by_network_segment，走之前的选择逻辑，如下图左所示。

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/meta%E5%8A%9F%E8%83%BD/region%E8%B0%83%E5%BA%A6%E7%9B%B8%E5%85%B3/resources/%E6%8C%89%E7%85%A7%E7%BD%91%E6%AE%B5load_balance_image_002.png)

> 📎 附件: 1

假如上次rolling pick的instance是C1，

1、对region {A1, D2} 补第三个副本，则从网段D开始遍历，skip重叠网段D，遍历到网段E，pick E1 instance返回，更新last pick = {E, E1}

2、对region {A2, C2} 补第三个副本，则从网段A开始遍历，A网段重叠，skip A2，遍历到网段B，pick B2 instance返回，更新last pick = {B, B2}

3、对region {B2, C3} 补第三个副本，则从网段C开始遍历，BC网段重叠skip，遍历到网段D，发现D2现在处于migrate状态而skip，网段E的的所有instance（示例只有E1）在本轮rolling已经全部遍历过了，skip网段E，重新遍历到网段A，pick A3，更新last pick = {A, A3}

.....

最后遍历到D4，结束本轮rolling，重新从{A, A1}为起点开始新的一轮rolling

*考虑：*

*如果简单的按照：先rolling遍历网段，只要遍历到一个不重叠网段，就在该网段下的instance进行轮询，会导致如只有E1的网段E，只要遍历到网段E满足网段不重叠，则一定pickE1，E1被pick的概率比其他的instance高很多，可能会很快的到达高负载。*

*如果按照A1 A2 A3 B1 B2 C1 C2 C3 D1 D2 D3 D4 E1 A1的方式轮询，会导致一个表（如三个分区），建表时的三个region的第一个peer可能分别落到A1 A2 A3，都在网段A上。*

**5、辅助工具**

**→ SQL
**

1、query：获取一个resource tag下的网段分布。

- OP_QUERY_NETWORK_SEGMENT

- show network_segment ResourceTag

2、handle：开启\关闭一个resource  tag的peer_balance_by_network_segment

- OP_OPEN_NETWORK_SEGMENT_BALANCE、OP_CLOSE_NETWORK_SEGMENT_BALANCE 

- handle network_segment ResourceTag open/close

**6、其他**

测试：

- 关注不同网络分布case，如一个resource tag下只有5个store，如一个resource tag下的store都处于一个网段，如一个resource tag下的store都处于不同网段

- 关注网段instance数量分布不均的case，如网段ABCDE有5个store，网段F只有1个store

- 测试时打点(bvar)观察min和rolling选择instance时fallback的比例，以及每个instance被pick的概率。根据效果看是否要进行方案调整

上线说明：

- 默认peer_balance_by_network_segment为FALSE

- 通过handle network_segment ResourceTag open 开启一个resource tag下的网段load balance开关。

- 存量的region peer的分布不受网段load balance的影响（暂未实现，心跳上报发现一个region的多个peer分布到一个网段A，则在不同网段B add peer，网段A remove peer的逻辑，如果后续按照网段进行load balance稳定了，可以考虑加上）

- 只影响开启了网段load balance的resource tag下，新region的多个peer的分布。

