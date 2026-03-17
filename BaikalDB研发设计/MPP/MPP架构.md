# Tidb/StarRocks MPP架构

前置调研：

- 

- 

- 

# 一、Tidb mpp exchange

在 TiFlash 5.0 中，正式引入了 MPP 的计算架构：

- 理想情况下，位于TiDB节点的root executor 直接退化为一个收集结果的 TableReader，剩下部分（join，agg等）都会下推给 TiFlash，从而从根本上解决了 TiDB 中计算能力无法横向扩展的问题。

- 即Tidb的mpp exchange都作用在Tiflash，TiFlash之间相互数据交互进行shuffle。

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_001.png)

相关的两个控制flag：

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_002.png)

## 1.1 相关逻辑

**MPP触发的位置：**

以下四个逻辑计划->物理计划节点：可以触发 MPP 计划的生成，分别对应于** ****join、agg**、window function、projection 四个算子：

1. func (p *LogicalJoin) tryToGetMppHashJoin

2. func (la *LogicalAggregation) tryToGetMppHashAggs

3. func (lw *LogicalWindow) tryToGetMppWindows

4. func (p *LogicalProjection) exhaustPhysicalPlans

**ExchangeSender类型：**

1. HashPartition，将数据按 Hash 值进行分区之后分发到上游节点。

2. Broadcast，将自身数据拷贝若干份，广播到所有上游所有节点中。

3. PassThrough，将自己的数据全部传给一个指定节点

   1. 接收方可以是 TiFlash 节点（ExchangeReceiver）

   2. 接收方也可以是 TiDB-server 节点（TableReader），代表 MPP 运算完毕，向 TiDB-server 返回数据。

**选择HashPartition还是Broadcast逻辑(3个****全局/会话变量****)：**

1. [tidb_broadcast_join_threshold_size](https://docs.pingcap.com/zh/tidb/stable/system-variables#tidb_broadcast_join_threshold_size-%E4%BB%8E-v50-%E7%89%88%E6%9C%AC%E5%BC%80%E5%A7%8B%E5%BC%95%E5%85%A5)，单位为 bytes。如果表大小（字节数）小于该值，则选择 Broadcast Hash Join 算法。否则选择 Shuffled Hash Join 算法。

2. [tidb_broadcast_join_threshold_count](https://docs.pingcap.com/zh/tidb/stable/system-variables#tidb_broadcast_join_threshold_count-%E4%BB%8E-v50-%E7%89%88%E6%9C%AC%E5%BC%80%E5%A7%8B%E5%BC%95%E5%85%A5)，单位为行数。如果 join 的对象为子查询，优化器无法估计子查询结果集大小，在这种情况下通过结果集行数判断。如果子查询的行数估计值小于该变量，则选择 Broadcast Hash Join 算法。否则选择 Shuffled Hash Join 算法。

3. [tidb_prefer_broadcast_join_by_exchange_data_size](https://docs.pingcap.com/zh/tidb/stable/system-variables#tidb_prefer_broadcast_join_by_exchange_data_size-%E4%BB%8E-v710-%E7%89%88%E6%9C%AC%E5%BC%80%E5%A7%8B%E5%BC%95%E5%85%A5)，控制是否使用最小网络数据交换策略。使用该策略时，TiDB 会估算 Broadcast Hash Join 和 Shuffled Hash Join 两种算法所需进行网络交换的数据量，并选择网络交换数据量较小的算法。该功能开启后，[tidb_broadcast_join_threshold_size](https://docs.pingcap.com/zh/tidb/stable/system-variables#tidb_broadcast_join_threshold_size-%E4%BB%8E-v50-%E7%89%88%E6%9C%AC%E5%BC%80%E5%A7%8B%E5%BC%95%E5%85%A5) 和 [tidb_broadcast_join_threshold_count](https://docs.pingcap.com/zh/tidb/stable/system-variables#tidb_broadcast_join_threshold_count-%E4%BB%8E-v50-%E7%89%88%E6%9C%AC%E5%BC%80%E5%A7%8B%E5%BC%95%E5%85%A5) 将不再生效。

**添加exchange逻辑/位置**：[https://tidb.net/book/tidb-monthly/2022/2022-09/feature-indepth/tiflash-design-implementation-of-operator](https://tidb.net/book/tidb-monthly/2022/2022-09/feature-indepth/tiflash-design-implementation-of-operator)

1. 一个是 MPP 计划在探索完毕后，接入 TiDB 的 tableReader 时。类型为 passThrough type. 源码在函数 func (t *mppTask) convertToRootTaskImpl 中

2. 一个是 MPP 计划在探索过程中，发现当前算子的 property（这里主要指分区属性）不满足上层要求时。例如上层要求需要按 a 列的 hash 值分区，但是下层算子不能满足这个要求，就会插入一组 Exchange.

**Property：**对于分区属性的要求（MPPPartitionTp）：

1. AnyType，对下层算子没有要求，所以并不需要添加 exchange；

2. BroadcastType，用于 broadcast join，要求下层节点复制数据并广播到所有节点中，此时一定需要添加一个 broadcast exchange；

3. SinglePartitionType，要求下层节点将数据汇总到同一台节点中，此时如果已经在同一台节点上，则不用再进行 exchange。

4. HashType，要求下层节点按特定列的哈希值进行分区，如果已经按要求分好区了，则不用再进行 exchange.

在优化器的生成查询计划的探索中，每个算子都会对下层有 property 要求，同时也需要满足上层传下来的 property；当上下两层的 property 无法匹配时，就插入一个 exchange 算子交换数据。依靠这些 property，可以不重不漏的插入 exchange 算子。

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_003.png)

example：join算子

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_004.png)

## 1.2 exchange具体实现

生成具体物理计划入口：func GenerateRootMPPTasks

- 从第一个ExchangeSender开始，拆分fragment  { ES - XXX - TableScan/ER }

- 对每个fragment构建MPPTasks（即每个fragment需要分发到哪些机器运行）    func (e *mppTaskGenerator) generateMPPTasksForFragment

   - fragment有TableScan，则fragment的MppTasks = {对应TableScan涉及所有TiFlash实例集合}

   - ER的MppTasks = {下游DAG fragment的ES MppTasks} （ER启动时就会主动向MppTask的TiFlash address发起链接）

   - fragment没有TableScan，则fragment的MppTasks = {fragment的所有ER的MppTasks}

   - ES的Target MppTasks = {上游DAG fragment的MppTasks} （ES按照partition分发好数据，发送对应Target MppTask address）

- 简单来说：

   - fragment有TableScan，这个fragment会发送到TableScan所涉及的所有TiFlash节点

   - fragment没有TableScan，这个fragment会发送到下游fragment所涉及的所有TiFlash节点

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_005.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_006.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_007.png)

**ExchangeSender和ExchangeReceiver交互**

使用BatchCoprocessor：

1. CopTask是region粒度：一个CopTask对应一个region（当前BaikalDB交互模式）

2. BatchCoprocessor（目的：减少mpp rpc数）：

   1. TiDB + TiFlash 特有的 RPC

   2. 就是对同一个 TiFlash 节点，只发送一个 request，这个 request 里面包含了所有需要读取的 region 信息。显然这个模式不但能减少 RPC数量，而且存储层能一次性的看到所有需要扫描的数据，也让存储层有了更大的优化空间。

   3. TiFlash引入Remote reader：即如果 TiFlash 遇到了 region error，那么如果是 BatchCoprocessor + MPP request，那 TiFlash 会主动向其他 TiFlash 节点发 Coprocessor request 来拿到该 region 的数据。

**ExchangeReceiver：**

- 启动时，主动向所有下游ExchangeSender建立链接，接收ES发来的数据并放在 result queue，等待收到下游所有ExchangeSender发送EOF。

**ExchangeSender：**

- ES如何进行数据shuffle，三种shuffle：

   - ExchangeWriter：

      - FineGrainedShuffleWriter： bucket_num = partition_num * fine_grained_shuffle_stream_count （细粒度shuffle stream count，算子粒度并发）

         - 为了上游DAG fragment能进行单机算子内执行并发

         - TiFlashFineGrainedShuffleStreamCount **uint64    ****// **SESSION | GLOBAL | tiflash_fine_grained_shuffle_stream_count | [-1, 1024]   

         - func handleFineGrainedShuffle(ctx context.Context, sctx PlanContext, plan PhysicalPlan) 

         - * // Only for MPP. If TiFlashFineGrainedShuffleStreamCount > 0*

         -  *// 1. For ExchangeSender, means its output will be partitioned by hash key.*

         -  *// 2. For ExchangeReceiver/Window/Sort, means its input is already partitioned.*

         - * // < 0: fine grained shuffle is disabled.*

         - * // > 0: use TiFlashFineGrainedShuffleStreamCount as stream count.*

         - * // == 0: use TiFlashMaxThreads as stream count when it's greater than 0. Otherwise 根据tiflash集群server数+core数+exchangeColCount计算一个hash值*

      - HashPartitionWriter：  bucket_num = partition_num;  （fine_grained_shuffle_stream_count = 0）

      - BroadcastOrPassThroughWriter：无需scatter

   - scatter逻辑：

      - PaddedPODArray<UInt32> hash; 

         - 存储block里每行对应的hash值

         - 对block里的所有partitionCols，hash列 = HashCRC32(c1) ^ HashCRC32(c2) ^ HashCRC32(c..) 

         - 轻量级CRC32，支持SIMD

      - PaddedPODArray<UInt64> selector; 

         - 对block里每一行，计算将hash值映射到 bucketid [*0, bucket_num*]

      - std::vector<std::vector<MutablePtr>> scattered;

         - 按照bucket分发每一列的数据（数据拷贝）

   - MPPTunnel：持有 grpc streaming writer（参考意义不大），用于将计算结果发送给其他 task，目前有三种模式：

      - Sync Tunnel：用 sync grpc 实现的 tunnel；

      - Async Tunnel：用 async grpc 实现的 tunnel；（通过[CompletionQueue](https://grpc.io/grpc/cpp/classgrpc_1_1_completion_queue.html) API synchronous gRPC）

      - Local Tunnel：对于处于同一个节点的不同 task，他们之间的 Tunnel 不走 RPC，在内存里传输数据即可。

- 当writer当前hold的blocks 总行数>8 * 1024 * partition_num或者内存占用>64MB，就开始对hold的所有block进行hash->select->scatter并拆分发送到上游ER。

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_008.png)

## 1.3 线程模型

```sql
SELECT t1.a,sum(t2.c) 
FROM t1,t2
WHERE t1.a=t2.b AND t1.a<10
GROUP BY t1.a 
HAVING sum(t2.c)>1000
```

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_009.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_010.png)

- TiFlash 使用了类似于 volcano 的 pull 模型，执行流是由一个个 IBlockInputStream（简称 InputStream）组成的，可以认为它们就是 TiFlash 的算子。每个 InputStream，支持以下基本接口：

   - readPrefix：类似于 open。

   - read：类似于 next。

   - readSuffix：类似于 close。

- 大多数 InputStream 都只能被一个线程访问。为了能利用上多核，我们需要在执行流中显式插入几种特定的 InputStream 以实现算子内部并发：

   - UnionBlockInputStream：实现 1:N 的并发，将 N 个 InputStream 的输出合并为一个流。

   - SharedQueryBlockInputStream：实现 N:1 的并发，将 1 个 InputStream 的输出分为 N 个流使用。

   - ParallelAggregatingBlockInputStream：两阶段聚合，partial 阶段分别在 N 个线程构建 HashTable，merge 阶段则单线程或并发将 N 个 HashTable 合并起来，对外输出一个流。

   - CreatingSetsBlockInputStream：接受一个数据 InputStream 和代表 JoinBuild 的若干个 Subquery，并发启动这些 Subquery，并等待它们执行结束之后再开始启动数据 InputStream。

- 右图：

   - 每个小长方形代表一个 InputStream。

   - 每个虚线框代表一个线程。

   - 实线代表数据流向。

   - 虚线代表控制流。

- TiFlash 的类 volcano 执行过程中会存在大量阻塞。于6.0引入多线程模型、基于 min tso 的 local task调度 

   - 为了能让 TiFlash 用上线程池，一种方案是将它的 pull 模型改为 push 模型。不再一启动就创建全部算子，而是将整个 task 划分为若干个 pipeline，每个 pipeline 只在有数据时触发 job 提交到线程池中。这样每个 job 都是纯计算的，不存在阻塞。这种方案我印象中是在 morsel driven 之后逐渐普及开的，目前最新的 ClickHouse、StarRocks、DuckDB 等系统也都使用了类似的方式。

# 二、StarRocks mpp exchange

## 2.1 MPP架构

MPP(多机并行) + pipeline执行引擎（单机并行）+ SIMD（指令级）

框架：

- FE（MPP scheduling）：

   - 将DAG拆分成fragments

   - 决定每个DAG fragment在哪个机器执行

   - 将DAG fragments分发到BE

- BE（Muticore scheduling）：

   - 执行fragment instance (fragment在instance上的一次执行）

   - 单机pipeline执行引擎

      - 类似Duckdb、presto，结合morsel论文，使用push模型

      - BE执行以pipeline为单位，每个pipeline能多核扩展（并发执行），每个pipeline有状态管理（Running、Ready、Blocked），以及队列调度（multi-level feedback queue、blocked driver queue等）

         - TableScan、ExchangeSinkOperator、ExchangeSourceOperator 使用cpu thread外的io task queue异步执行，不阻塞cpu thread

      - FE将DAG fragment instance任务投放到BE队列里等待cpu资源执行

   - parallel_exchange_instance_num

      - default -1：meaning the number of exchange nodes is equal to the number of execution instances of the lower-level node.

      - 大于0且小于下游实例数：the number of exchange nodes equals the set value.

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_011.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_012.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_013.png)

**join类型：**

- Colocate Join：左右两张表，天然地按照 Join 列（Colocate Key）存储，只需 Scan 就可以获取到相互正交的分区，无需其他额外操作

- Broadcast Join：右表较小，每个机器都将本机上右表的数据广播给其他节点，这样一来，每台机器都能够获取到右表的所有数据。于是按照左表的Bucket列进行分区就可以形成多个相互正交的分区

- Hash Shuffle Join：左右表都较大，两张表都需要按照相同的规则进行 Shuffle ，得到多个相互正交的分区

- Bucket Shuffle Hash Join：Join 列包含左右表的 Bucket 列，此时就无需对两个表进行 Shuffle 了，左表按照 Bucket 列进行分区，**右表同样按照 Bucket 列进行 Shuffle（需要使用与存储层相同的 Hash 算法）**，得到多个相互正交的分区。是 Colocation Join 的通用版本，Bucket Join 会更智能的自动判断 SQL 中的关联条件和数据分布之间的关系，将原本需要同时 Shuffle 的左右两张表的数据的操作，变成仅将右表数据 Shuffle 到左表所在的节点，从而减少 Shuffle 的数据量。

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_014.png)

**Exchange类型：**

- UNPARTITIONED：广播，将同一份数据，给每个目的端都发送一个相同的副本。

- RANDOM：对于每个数据包，ROLLING随机挑选一个目的端发送。

- HASH_PARTITIONED：

- BUCKET_SHFFULE_HASH_PARTITIONED： 

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_015.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_016.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_017.png)

## 2.2 ER/ES实现

### 2.2.1 exchange_sink_operator（ES)

#### 2.2.1.1 ES具体实现

消息的发送端，多个ExchangeSinkOperator共享一个SinkBuffer，其中SinkBuffer维护了一个队列以及管理 IO 任务。

- 为每个 Fragment Instance 维护一个 Queue。 只要是发往同一个 Fragment Instance 的消息，都会在同一个队列中进行排队

- config::pipeline_sink_brpc_dop;  每个pipeline sink并发进行brpc的并发度（避免flight_rpcs过多）

- chunk数据使用brpc attachment传输

- 每个brpc closure添加addFailedHandler和addSuccessHandler做一些处理逻辑

   - 如上一个包发送成功就继续发送下一个包

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_018.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_019.png)

前一个算子的block流到ES时处理逻辑：

Status ExchangeSinkOperator::push_chunk(RuntimeState***** state, **const** ChunkPtr**&** chunk)

UNPARTITIONED 模式

- 步骤1：序列化 chunk，存储到 pchunk 中

- 步骤2：当 pchunk 中的字节数量达到阈值后，就将其封装成 PTransmitChunkParams 对象，并循环调用每个Channel的 send_chunk_request方法

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_020.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_021.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_022.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_023.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_024.png)

RANDOM 模式

- 从_channels中随机挑选一个 channel，并发送

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_025.png)

HASH_PARTITIONED && BUCKET_SHUFFLE_HASH_PARTITIONED模式

- 流程一样，只是hash算法不同

- 是否是两阶段hash：上游pipeline是否开启pipeline并发，即上游pipeline的dop>1

- num_shuffles  = 上游pipeline实例数 * 上游pipeline dop

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_026.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_027.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_028.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_029.png)

#### **2.2.1.2 brpc保序问题：**

brpc发送接受不保序，一些对接受顺序有要求的算子如MergeSortNode，要求发送端和接收端就需要共同维护发送顺序，借鉴了 tpc 的滑动窗口

SinkBuffer维护了

- phmap::flat_hash_map<int64_t, int64_t> _request_seqs; // 每个Fragment Instance，已经发送的请求最大seq_id

- phmap::flat_hash_map<int64_t, int64_t> _max_continuous_acked_seqs; //  每个 Fragment Instance 中，连续 ack 的最大seq_id

- phmap::flat_hash_map<int64_t, std::unordered_set<int64_t>> _discontinuous_acked_seqs; // 每个 Fragment Instance 中，收到不连续 ack 的seq_id

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_030.png)

### 2.2.2 exchange_source_operator（ER)

每个 Fragment Instance 对应一个DataStreamRecvr，然后多个ExchangeSource共享一个DataStreamRecvr实例。

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_031.png)

exchange_source_operator主要从Recvr里获取chunk

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_032.png)

DataStreamRecvr：

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_033.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_034.png)

按顺序处理

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_035.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_036.png)

### 2.2.3 local pass through 优化

上述所有的数据包都是通过网络来完成的。**但是如果发送端和接收端都对应着同一个进程，那么其实可以直接通过内存共享即可完成通信：**

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_037.png)

优化后，仍然会给本机的 Fragment Instance 的发送数据包，只不过这个数据包里面没有 Chunk，Chunk 是通过内存直接获取到的。此时这个消息就变成了一个事件，其目的是为了通知 Fragment Instance 1 从共享的内存数据结构中（队列）获取下一个 Chunk。

## 2.3、push模式缺陷

push模式天然对limit支持不好，如select * from T1 join T2 on T1.id=T2.id limit 10; 无法做到join向上输出10行就停止整个DAG，因为下层算子不感知上层算子状态，如下层tableScan不感知上层limit算子是否已经满足要求了。

一般early finish和pipeline executor实现有关，如starrocks、duckdb（单机）

StarRocks每个算子都有Status ExchangeSinkOperator::set_finishing(RuntimeState***** state) 接口标志不需要继续执行并清理资源

StatusOr<DriverState> PipelineDriver::process(RuntimeState***** runtime_state, **int** worker_id)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_038.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_039.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_040.png)

# 三、baikaldb mpp exchange

1. Mpp先只支持向量化执行模式，行式执行先不支持

2. 先只支持种Mpp：shuffle hash join（index join / no index join）、broadcast join、shuffle hash agg

3. 参考Tiflash property添加exchange逻辑，和DAG fragment拆分逻辑；

4. 不同的DAG fragment拆分到不同实例上执行，计算主要在db执行（避免影响store）

   1. 按照DAG exchange点进行拆分 [ES, XXX, TableScan] -> store

   2. 其他[ES, XXX, ER] -> db

   3. root DAG fragment [PacketNode, XXX, ER] -> sql请求db进行汇总输出（主db）

5. 先只支持简单SQL mpp shuffle

   1. select * from a join b on a.id=b.id;   两表简单join

   2. select count(1) from a group by id;  简单agg

   3. 不支持多表join、子查询等复杂SQL

6. 为了避免大SQL打满db资源，mpp SQL先不开acero内部并发执行；同时不支持细粒度shuffle、两阶段hash

7. 由于db缺少一些统计信息，且不支持CBO，一些策略先简单粗暴

   1. 集群是否开启mpp、shuffle数先简单粗暴由gflag控制：

      1. Flag_enable_mpp; Flag_mpp_shuffle_partition_num = 4;

   2. 如Tidb是否开启mpp默认是由代价决定，baikaldb没代价？

      1. 先支持sql hint？ /*{"mpp":true}*/ select xxx 

      2. 同时支持根据sign设置SQL是否走mpp

         1. 现在支持sign执行方式有：row / vec/ force no index join，再加上mpp模式

   3. 走hash shuffle join还是broadcast join？db缺少表行数/大小信息？

      1. 先简单由表region数决定（Flags_mpp_broadcast_region_num_limit = 1），比如其中一个表查询region数 <= flag，就走broadcast join

## 3.1 DAG fragment

一个DAG fragment对应一次acero执行

注册两个算子到acero（push模型，有数据来时才占用cpu）：ER，ES

- ER类似SourceNode，remote数据源节点，使用IO executor，不会阻塞CPU executor

   - db维护一个全局ER   {log_id:fragment_id -> ER_impl }

   - 当db收到store ES发送来的数据，将数据添加到对应的ER_impl，由ReadNext接口吐给上游算子执行

   - 收到cancel请求，通知对应的ER_impl，通过ReadNext接口吐Error给上游算子，停止执行acero并清理资源

- ES类似SinkNode，会terminate acero执行

   - 数据shuffle：类似StarRocks分发逻辑即可

- ES和ER rpc交互

   - 使用普通brpc，非streaming，交互流程参考StarRocks brpc交互实现。

### 3.1.1 hash shuffle join （no index join）

select * from a join b on a.id=b.id

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_041.png)

no index join：并发查左右两表数据，build表和probe表同时进行hash partition shuffle到上层DB，进行join

### 3.1.2 hash shuffle join （index join）

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_042.png)

index join：需要先查build表数据，再根据build表查询出来的数据去查probe表，有数据依赖关系

mpp index join：

- 有数据依赖关系

- HashJoin下游只需要一个ER，ER接受build表的hash partition shuffle数据，当ER数据接受完毕后，和现有baikaldb index join逻辑一致，将build表数据构建filterExpr，进行planrouter，通知probe侧的RecordBatchSourceNode里的SelectManagerNode开始查询probe表数据

- 查询build表：ER/ES进行hash partition shuffle，ES主动推数据到ER

- 查询probe表：ER发rpc查询store数据（现有baikaldb 向量化执行查询store逻辑，多一个wait+notify通知机制）

### 3.1.3 broadcast join（先不支持）

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_043.png)

小表region数据发送到上游所有ER

大表region数据随机发送到上游一个ER（region_id % partition_num）

join在db执行，跟shuffle partition应该差不多。先不支持

### 3.1.4 hash shuffle agg

select id, max(id), count(id) from table group by id;

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84_image_044.png)

- 两阶段hash agg

## 3.2 执行流程

stage1：主db收到sql，parser，生成逻辑DAG

stage2：从上到下判断property，按需添加ES/ER算子

- 主要在PhysicalPlanner::analyze(QueryContext***** ctx)里，在PlanRouter().analyze(ctx); 后加一个stage

   - MppExchange().analyze(ctx) 

      - 从DAG root开始确定各个算子的ExchangePropertyType

         - 处理AggNode

            - 如果sql开启mpp且有group by xxx，则设置HashPartitionType，hashColIds=groupby col ids

         - 处理JoinNode

            - index join此时只会有build表的regioninfo，执行join时才会对prob表做planRoutor拿到region信息

               - 如果build表region数 < flag，走broadcast join，否则走hash shuffle join

            - no index join此时已经对build和prob两个表进行了planRouter

               - 但凡有一个表region数 < flag，走broadcast join，否则走hash shuffle join

            - broadcast join：小表是BroadcastType属性，大表是AnyType属性

            - hash join：两个表都是HashPartitionType，hashColIds分别是对应的join keys

         - 处理PacketNode，属性要求是SinglePartitionType

      - 从DAG root从上到下分析DAG，下游算子不满足上游算子 property要求，就插入ES/ER

         - 同Tidb逻辑

         - 生成ExchangeSenderNode和ExchangeReceiverNode，构建对应的元信息pb和ExecNode（pb里的fragment id在separate阶段update）

            - 如 PacketNode -> ER -> ES -> JoinNode ->ER  ( build side）-> ES ->  FilterNode ->  RocksdbScanNode

            -                                                                    ->ER（prob side）-> ES  -> FilterNode ->  RocksdbScanNode 

```sql
enum ExchangePropertyType {
   AnyType = 1;
   BroadcastType = 2;
   HashPartitionType = 3;
   SinglePartitionType = 4;
}

// select相关的每个PlanNode需要加入ExchangeProperty属性, 默认都是AnyType
// LimitNode SortNode AggNode JoinNode ... ScanNode
message ExchangeProperty {
    required ExchangePropertyType type;
    repeated int hashColIds;    
}

message ExchangeSenderNode {
    required int fragment_id = 1;             [fragment id]
    required int receiver_fragment_id = 1;    [对应的receiver的fragment id]
    repeated bytes target_addresses = 3;      [上游ER db实例地址，0号是主db地址，hash partition_num = addresses_num] 
    required int64 log_id = 4;
}

message ExchangeReceiverNode { 
    required int fragment_id = 1;             [fragment id]
    required int sender_fragment_id = 2;      [对应的sender的fragment id]
    repeated bytes addresses = 3;             [下游ES db实例地址, 需要等到所有db实例都发送EOF才能停止Receive]
    repeated RegionInfo regions = 4;          [下游ES store region信息，需要等到所有region都发送EOF才能停止Receive]
    required int64 log_id = 5;
}
```

stage3：将逻辑DAG切分成fragments

- 在**int** Separate::separate_select(QueryContext***** ctx) 

   - 调整：生成SelectManagerNode在ER, ES之间 （本来在filternode前）

      - PacketNode -> ER -> ES -> JoinNode ->ER  ->SelectManagerNode（build side） ->  ES -> FilterNode ->  RocksdbScanNode

      -                                                               ->ER  ->SelectManagerNode（prob side） ->  ES -> FilterNode ->  RocksdbScanNode 

   - 最后加上一个seperate_exchange stage：对ER/ES进行seperate，拆成多个DAG fragment（plan，ExecNode都拆）

      - QueryContext需要维护 

         - std::map<int: fragment_id, pb::Plan> plan_fragments

         - std::map<int: fragment_id, ExecNode* > fragment_roots;

      - fragment id:0 

         - PacketNode -> ER

      - fragment id:1

         - ES -> JoinNode ->ER  ->  (SelectManagerNode)

         -                           ->ER  ->  (SelectManagerNode)

         - 将SelectManagerNode封装到ER里

         - 将SelectManagerNode RegionInfo copy到ER pb里

      - fragment id:2

         - build side -> ES -> FilterNode ->  RocksdbScanNode

      - fragment id:3

         - prob side -> ES -> FilterNode ->  RocksdbScanNode 

   - 确定每个db fragment需要发送的实例

      - rolling选择partition num - 1个 db实例（见3.3）

      - 构建ER/ES相关实例信息

stage4：主db从上到下启动db fragment，从fragment id 0开始，从上到下逐步启动

- 首先启动[ packet -> XXX -> ER ]，MppTask = {主db}，只在主db执行

- 对于[ ER -> XXX -> ES ]，MppTask = {主db + rolling选择的其他db address } = {下层ES的target address}

   - 主db将DAG fragment发送到其他db实例，启动acero异步执行 

   - 主db启动acero

- 对于[ ES -> XXX -> TableScan ]，MppTask = {TableScan涉及的Region} = {上层ER的regionInfo}

   - 主db的ER如果下游DAG fragment包含TableScan，则封装SelectManagerNode到ER里。

   - 主db acero启动ER时，通过SelectManagerNode发送下游DAG fragment到对应的Region执行。启动region acero异步执行（执行fragment并开始发送partition数据到上游ES）

   - 将下游所有store fragment启动

stage5：启动store fragment

- 异常处理

   - RegionNotExist/NotLeader  {TableScan -> xxx -> ES}

      - 现有db逻辑，将fragment发送给其他peer进行重试

   - Region split

      - 现有db逻辑，主db将fragment发送到新region

      - 问题：其他db fragment instance不感知分裂

         - region第一次发送shuffle数据到上层每一个ER，都带上region version和region._new_region_infos; 

         - 上层ER发现version old，则将新region info添加到元信息，保证新reigon发送了EOF之后才能停止receive

   - Region merge

      - region主动发送Merged status到上游ER的所有实例

      - 上次ER收到merged状态，将region info从元数据清理

   - 避免打挂store，在store进行并发控制，每台store控制每个SQL请求MppTask执行并发数

      - logid-> MppTaskList { MppTask(region_1 running) -> MppTask(region_2 pending) -> MppTask(region_3 pending) } ...

- 之后由store控制流程

```sql
db新接口，store主动发送shuffle数据给db，chunk信息使用attachment附加
rpc ExchangeReceiverBlock(ShuffleBlockData) returns (DBRes)

enum ShuffleState {
    DOING,
    EOF,
    ExecFail,
    Merged
}

message ShuffleBlockData {
   required ShuffleState = 1;
   required int64 log_id = 2;
   required int64 target_fragment_id = 3;
   required int64 region_version     = 4; // 当前region version
   repeated RegionInfo regions       = 5; // 分裂更新两个region
}

db新接口，db发送DAG Fragment给其他db，启动acero
rpc StartMppDAGFragment(DAGFragmentRequest) returns (DBRes)

message DAGFragmentRequest {
   required int64 log_id = 1;
   required int64 fragment_id = 2;
   required Plan plan = 3;
}
```

stage6：等待执行结束

- 从下到上，ER等待所有region都返回EOF，向上游算子发送EOF表示输入结束，直到最上层PacketNode收到EOF，输出SQL结果

- ER收到任何ExecError，整个SQL返回失败，early cancel清理资源

   - 当root fragment ES收到ExecError后，递归发cancel请求到下游所有 db MppTasks

      - db：找到对应logid:fragment_id的acero ER_impl，设置失败，通过ReadNext直接向上游算子返回Error停止acero执行并清理资源

      - store：ES发送数据到db会失败，此时停止执行并清理资源

## 3.3 db实例状态管理 

db需要知道同集群db实例信息和状态，for rolling选择其他db实例执行fragment

类似store状态信息，meta也需要维护集群粒度的db实例状态信息，通过心跳同步到所有db。

- 类似管理store实例状态信息的ClusterManager

- 识别db迁移/重启/faulty等，异常状态的db实例不允许分配fragment执行。

## 3.4 Baikaldb MPP后续

- 支持复杂SQL Mpp（多表join，子查询等）

- local pass through 优化

- 支持store粒度的rpc，减少shuffle rpc数量？？？

- 行模式是否需要支持mpp？？？

- CBO ？？？（优先级不高）

- 支持shuffle在store进行（利用本地数据进行shuffle减少网络传输）？？？

- runtime filter？？？

[https://www.cnblogs.com/zengkefu/p/6703894.html?utm_medium=referral&utm_source=itdadao](https://www.cnblogs.com/zengkefu/p/6703894.html?utm_medium=referral&utm_source=itdadao)

[https://www.percona.com/blog/parallelism-in-postgresql/](https://www.percona.com/blog/parallelism-in-postgresql/)

[https://github.com/citusdata/citus/tree/main/src](https://github.com/citusdata/citus/tree/main/src)

[https://developer.aliyun.com/article/684431](https://developer.aliyun.com/article/684431)

[https://doris.apache.org/learning/](https://doris.apache.org/learning/)

[https://tidb.net/book/tidb-monthly/2022/2022-09/feature-indepth/tiflash-design-implementation-of-operator](https://tidb.net/book/tidb-monthly/2022/2022-09/feature-indepth/tiflash-design-implementation-of-operator)

