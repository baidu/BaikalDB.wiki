# MPP总体架构详设

前置分享：

update：一期就直接支持多表join，子查询，复杂SQL

# 一、整体DAG fragment概览

参考Tidb property和插入Exchange逻辑

## 1、两表join

### 1.1 no index join

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/resources/MPP%E6%80%BB%E4%BD%93%E6%9E%B6%E6%9E%84%E8%AF%A6%E8%AE%BE_image_001.png)

- 只有主db上执行的fragment的ER有SelectManagerNode

- 主db执行fragment时，会通过ER里的SelectManagerNode将下游store fragment启动

### 1.2 index join

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/resources/MPP%E6%80%BB%E4%BD%93%E6%9E%B6%E6%9E%84%E8%AF%A6%E8%AE%BE_image_002.png)

## 2、多表join DAG fragments

select * from a

join b on a.ak = b.bk

join c on a.ak = c.ck;

no index join

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/resources/MPP%E6%80%BB%E4%BD%93%E6%9E%B6%E6%9E%84%E8%AF%A6%E8%AE%BE_image_003.png)

select * from a

join b on a.ak = b.bk

join c on a.ak = c.ck;

index join

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/resources/MPP%E6%80%BB%E4%BD%93%E6%9E%B6%E6%9E%84%E8%AF%A6%E8%AE%BE_image_004.png)

select * from a

join b on a.ak = b.bk

join c on a.ak2 = c.ck;

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/resources/MPP%E6%80%BB%E4%BD%93%E6%9E%B6%E6%9E%84%E8%AF%A6%E8%AE%BE_image_005.png)

## 3、子查询DAG

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/resources/MPP%E6%80%BB%E4%BD%93%E6%9E%B6%E6%9E%84%E8%AF%A6%E8%AE%BE_image_006.png)

调整：

因为向量化执行里dual scan node只是做了一次projection schema映射

将Exchange放在dualScanNode下层，同时对shuffle列做列映射（外层shuffle列 -> 内层子查询shuffle列）

## 4、复杂SQL fragment示例

select test3_shard8.k3,count(*)

from test2_shard4

join test3_shard8 on test2_shard4.k1 = test3_shard8.k1

join test_shard4 on test_shard4.k1 = test3_shard8.k2

group by test3_shard8.k3

order by test3_shard8.k3

limit 10;

对于LimitNode，SortNode，AggNode下推到下游fragment

本fragment生成对应的MergeSortNode，MergeAggNode。

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/resources/MPP%E6%80%BB%E4%BD%93%E6%9E%B6%E6%9E%84%E8%AF%A6%E8%AE%BE_image_007.png)

```sql
+----------------------------------------------------------------------------+
| Explain String(Old Planner)                                                |
+----------------------------------------------------------------------------+
| PLAN FRAGMENT 0                                                            |
|   OUTPUT EXPRS:                                                            |
|     <slot 7> <slot 5> `test3_shard8`.`k3`                                  |
|     <slot 8> <slot 6> count(*)                                             |
|   PARTITION: UNPARTITIONED                                                 |
|                                                                            |
|   HAS_COLO_PLAN_NODE: false                                                |
|                                                                            |
|   VRESULT SINK                                                             |
|                                                                            |
|   11:VMERGING-EXCHANGE                                                     |
|      offset: 0                                                             |
|      limit: 10                                                             |
|                                                                            |
| PLAN FRAGMENT 1                                                            |
|                                                                            |
|   PARTITION: HASH_PARTITIONED: <slot 5> `test3_shard8`.`k3`                |
|                                                                            |
|   HAS_COLO_PLAN_NODE: false                                                |
|                                                                            |
|   STREAM DATA SINK                                                         |
|     EXCHANGE ID: 11                                                        |
|     UNPARTITIONED                                                          |
|                                                                            |
|   6:VTOP-N                                                                 |
|   |  order by: <slot 7> <slot 5> `test3_shard8`.`k3` ASC                   |
|   |  offset: 0                                                             |
|   |  limit: 10                                                             |
|   |                                                                        |
|   10:VAGGREGATE (merge finalize)                                           |
|   |  output: count(<slot 6> count(*))                                      |
|   |  group by: <slot 5> `test3_shard8`.`k3`                                |
|   |  cardinality=-1                                                        |
|   |                                                                        |
|   9:VEXCHANGE                                                              |
|      offset: 0                                                             |
|                                                                            |
| PLAN FRAGMENT 2                                                            |
|                                                                            |
|   PARTITION: RANDOM                                                        |
|                                                                            |
|   HAS_COLO_PLAN_NODE: false                                                |
|                                                                            |
|   STREAM DATA SINK                                                         |
|     EXCHANGE ID: 09                                                        |
|     HASH_PARTITIONED: <slot 5> `test3_shard8`.`k3`                         |
|                                                                            |
|   5:VAGGREGATE (update serialize)                                          |
|   |  STREAMING                                                             |
|   |  output: count(*)                                                      |
|   |  group by: <slot 16> <slot 12> <slot 4>                                |
|   |  cardinality=-1                                                        |
|   |                                                                        |
|   4:VHASH JOIN                                                             |
|   |  join op: INNER JOIN(BROADCAST)[The src data has been redistributed]   |
|   |  equal join conjunct: <slot 11> <slot 3> = `test_shard4`.`k1`          |
|   |  cardinality=-1                                                        |
|   |  vec output tuple id: 6                                                |
|   |  vIntermediate tuple ids: 9 10                                         |
|   |  output slot ids: 16                                                   |
|   |  hash output slot ids: 12                                              |
|   |                                                                        |
|   |----8:VEXCHANGE                                                         |
|   |       offset: 0                                                        |
|   |                                                                        |
|   2:VHASH JOIN                                                             |
|   |  join op: INNER JOIN(BROADCAST)[Only olap table support colocate plan] |
|   |  equal join conjunct: `test2_shard4`.`k1` = `test3_shard8`.`k1`        |
|   |  cardinality=-1                                                        |
|   |  vec output tuple id: 5                                                |
|   |  vIntermediate tuple ids: 7 8                                          |
|   |  output slot ids: 11 12                                                |
|   |  hash output slot ids: 3 4                                             |
|   |                                                                        |
|   |----7:VEXCHANGE                                                         |
|   |       offset: 0                                                        |
|   |                                                                        |
|   0:VEsScanNode                                                            |
|      TABLE: test2_shard4                                                   |
|      REMOTE_PREDICATES: {"match_all":{}}                                   |
|      ES index/type: test2_shard4/_doc                                      |
|                                                                            |
| PLAN FRAGMENT 3                                                            |
|                                                                            |
|   PARTITION: RANDOM                                                        |
|                                                                            |
|   HAS_COLO_PLAN_NODE: false                                                |
|                                                                            |
|   STREAM DATA SINK                                                         |
|     EXCHANGE ID: 08                                                        |
|     UNPARTITIONED                                                          |
|                                                                            |
|   3:VEsScanNode                                                            |
|      TABLE: test_shard4                                                    |
|      REMOTE_PREDICATES: {"match_all":{}}                                   |
|      ES index/type: test_shard4/_doc                                       |
|                                                                            |
| PLAN FRAGMENT 4                                                            |
|                                                                            |
|   PARTITION: RANDOM                                                        |
|                                                                            |
|   HAS_COLO_PLAN_NODE: false                                                |
|                                                                            |
|   STREAM DATA SINK                                                         |
|     EXCHANGE ID: 07                                                        |
|     UNPARTITIONED                                                          |
|                                                                            |
|   1:VEsScanNode                                                            |
|      TABLE: test3_shard8                                                   |
|      REMOTE_PREDICATES: {"match_all":{}}                                   |
|      ES index/type: test3_shard8/_doc                                      |
+----------------------------------------------------------------------------+
111 rows in set (0.05 sec)
```

## 5、业务SQL DAG fragment示例

### 3.1 CRM

select tb_account_indicator.fc_day_avg_click_pay AS fc_day_avg_click_pay,

tb_account_indicator.last_renew_date      AS last_renew_date,

tb_account_indicator.sf_sec_name          AS sf_sec_name,

tb_account_indicator_hour.credit_level    AS credit_level,

tb_account_indicator_hour.is_true_name    AS is_true,

tb_account_indicator_hour.total_balance   AS total_balance,

tb_account_info.account_id                AS account_id,

tb_account_info.account_name              AS acct_name,

tb_account_info.company_name              AS company_name,

tb_account_info.ustatid                   AS acct_status,

tb_account_info.website                   AS website_url

FROM tb_account_info

JOIN tb_account_indicator ON tb_account_info.account_id = tb_account_indicator.account_id

LEFT JOIN tb_account_indicator_hour ON tb_account_info.account_id = tb_account_indicator_hour.account_id

WHERE 1 = 1

AND match(tb_account_info.position_id) against('6019107' in boolean mode)

ORDER BY tb_account_indicator.fc_day_avg_click_pay DESC

LIMIT 0 , 100;

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/resources/MPP%E6%80%BB%E4%BD%93%E6%9E%B6%E6%9E%84%E8%AF%A6%E8%AE%BE_image_008.png)

db oom风险，超时查不出来，封禁SQL

SELECT count(DISTINCT one_customer_data_bk.tb_cust_info.id_cust) as count

FROM one_customer_data_bk.tb_cust_info

LEFT JOIN one_customer_data_bk.tb_cust_loss_dependences_history

ON one_customer_data_bk.tb_cust_info.id_cust = one_customer_data_bk.tb_cust_loss_dependences_history.id_cust

WHERE 1 = 1  AND one_customer_data_bk.tb_cust_info.system_id = '1' AND one_customer_data_bk.tb_cust_loss_dependences_history.depen_his_protect_status in ('6','7')

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/resources/MPP%E6%80%BB%E4%BD%93%E6%9E%B6%E6%9E%84%E8%AF%A6%E8%AE%BE_image_009.png)

### 3.2 Fengjing

db oom报警，sql耗时>200s

SELECT e.app_id AS appId, (murmur_hash(e.method)) AS methodHashId, (murmur_hash(e.method)) AS methodHashIdStr, e.method AS methodName, e.log_id AS logId, e.trace_id AS traceId, e.start AS startDate, e.end AS endDate, e.status AS status, (SUM(e.cost)) AS cost, ? AS src_table, ? AS isDepend, ? AS methodType, e.parentid AS parentId

FROM log_http_request AS e

WHERE (((app_id IN (?)) && (log_date >= ?)) && (log_date < ?))

GROUP BY e.app_id ASC, e.method ASC, e.log_id ASC, e.trace_id ASC, e.start ASC, e.end ASC, e.status ASC, e.parentid ASC

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/resources/MPP%E6%80%BB%E4%BD%93%E6%9E%B6%E6%9E%84%E8%AF%A6%E8%AE%BE_image_010.png)

### 3.3 RE

类似，多表join，查询计划和上面类似

- no index join：对比场景

- index join：查第一个表数据，根据第一个表返回的数据并发查剩下其他表数据

   - a join b join c join d on a.id=b.id, a.id=c.id, a.id=d.id，没办法并行查b,c,d表

最后将数据汇总到一个baikaldb，该单点baikaldb可能需要传输大量数据到RE，网络耗时，packet耗时，需要关注/优化

# 二、主要内容

一期策略相关配置：

- mpp_partition_num = 4; // mpp shuflle partition数

# 三、物理计划生成

## stage1：主db收到SQL，Parser，生成逻辑DAG

## stage2：主db从上到下判断property，按需添加ES/ER算子

- 主要在PhysicalPlanner::analyze(QueryContext***** ctx)里，在PlanRouter().analyze(ctx); 后加一个stage

   - MppExchange().analyze(ctx) 

      - 从DAG root开始确定各个算子的ExchangePropertyType

         - 处理AggNode

            - 如果sql开启mpp且有group by xxx，则设置HashPartitionType，hashColIds=groupby col ids

         - 处理JoinNode

            - index join此时只会有build表的regioninfo，执行join时才会对prob表做planRoutor拿到region信息

            - no index join此时已经对build和prob两个表进行了planRouter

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

## stage3：将逻辑DAG切分成fragments，生成元信息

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

         - ES -> JoinNode ->ER   (SelectManagerNode)

         -                           ->ER   (SelectManagerNode)

         - 将SelectManagerNode封装到ER里，只有主db的ER里有SelectManagerNode。

         - 将SelectManagerNode RegionInfo copy（region_id, region_version）到ER pb里

      - fragment id:2

         - build side -> ES -> FilterNode ->  RocksdbScanNode

      - fragment id:3

         - prob side -> ES -> FilterNode ->  RocksdbScanNode 

   - 确定每个db fragment需要发送的实例

      - rolling选择partition num - 1个 db实例

      - 构建ER/ES相关实例信息

      - 构建 {db_address: fragment_id list} map

```cpp
select * from a join b on a.id = b.id; hash partition = 4

fragment 0 plan （un-partitioned, 只在主db执行）
PacketNode -> ER (元信息：下游ES db1, db2, db3, db4)

fragment 1 plan (hash partition = 4，分别在主db1、rolling选择的db2, db3, db4执行)
ES (上游ER: db1) -> JoinNode -> 左表ER (元信息：下游Region 1，2，3，4) -> (SelectManagerNode 只有主db有）
                            -> 右表ER (元信息：下游Region 5，6，7)    -> (SelectManagerNode 只有主db有）

fragment 2 plan
ES (上游ER: db1，db2，db3，db4）-> FilterNode -> RocksdbScanNode

fragment 3
ES (上游ER: db1，db2，db3，db4）-> FilterNode -> RocksdbScanNode
```

# 四、物理fragment启动

## stage4：启动db fragments

- 通过下述HandleMppDAGFragment接口，并发启动所有非主db fragment acero异步执行

- 主db从上到下启动自身所有db fragment  acero异步执行

### a. db HandleMppDAGFragment接口（启动/停止 db DAG fragment执行）

**在int** PhysicalPlanner::execute(QueryContext***** ctx, DataBuffer***** send_buf) 里

- 主db启动所有其他db的fragment acero异步执行

```cpp
db新接口，db发送多个DAG Fragment给其他db，启动acero
rpc HandleMppDAGFragment(DAGFragmentRequest) returns (DBRes)

enum FragmentOpType {
    OP_FRAGMENT_START             = 0; // 启动fragment
    OP_FRAGMENT_STOP              = 1; // 停止fragment执行（执行失败）
};

message DAGFragmentRequest {
   required FragmentOpType op = 1;
   required int64 log_id = 2;
   repeated int64 fragment_id = 3;
   repeated Plan plan = 4;
}
```

接口逻辑：

- 对每个{ fragment_id : plan }

   - ExecNode::create_tree(plan, &root);     // create exec_node tree

   - root->open(&state);                                // 初始化每个exec_node

   - root->build_arrow_declaration(&state);  // 构建向量化执行计划，生成每个ER对应的blockqueue（用一个cond进行同步）

   - arrow::acero::DeclarationToTableAsync(arrow::acero::Declaration::Sequence(std::move(state->acero_declarations)), exec_context); // 启动异步执行acero

   - 需要注意runtime_state等析构问题

- db维护全局的   { log_id :  下游sender_fragment_id  ->  blockqueue }

   - 当收到下游ES通过ExchangeReceiverBlock rpc接口发来的chunk/Error，添加到对应的blockqueue里，通过cond唤醒对应的ER从queue里pop chunk/error进行处理。

- Early Cancel（maybe）

   - ER收到任何ERROR，都往上传ERROR，直到root fragment收到ERROR执行失败。

   - 当root fragment执行失败后，也通过HandleMppDAGFragment接口，停止所有db fragment执行，避免fragment一直等待在ER接受数据无法结束执行。

      - db：找到对应blockqueue添加ERROR（cancel）信息，并唤醒对应的ER从queue里pop进行处理

      - store：ES发送数据到db会失败，此时停止执行并清理资源

## stage5：启动store fragment

- 只有主db fragment ER里会包含SelectManagerNode。

- 主db fragment的ER里，如果包含SelectManagerNode，则acero启动后，ER通过SelectManagerNode启动所有涉及的下游store fragment  acero异步执行（类似no index join，acero执行过程中通过fetcher store查询store）

- 保证store fragment在所有db fragment启动后再启动执行

### b. store启动mpp fragment接口

#### i) region粒度，一个rpc访问一个region（最简单的实现）

当前baikaldb粒度，复用fetcher_store，和rpc query(StoreReq) returns (StoreRes);

同步接口（db控制region执行并发），region同步执行acero，ER里主动启多个rpc传数据到上游db，全部数据发送完同步返回db，db处理下一个region

- 避免打挂store，在store进行并发控制，每台store控制每个SQL请求MppTask执行并发数

   - logid-> MppTaskList { MppTask(region_1 running) -> MppTask(region_2 pending) -> MppTask(region_3 pending) } ...

   - 每个logid有一个{ arrow::acero::Declaration::Sequence } 队列，管理running task数量

      - 当acero plan加到队列，如果running task小于并发数，启动acero执行；当并发已满，则直接加到队列里

      - 每个acero执行结束callback里，唤醒queue队列里的第一个acero plan启动执行。

   - 需要注意RocksdbScanNode，RuntimeState析构问题

- 异常处理

   - RegionNotExist/NotLeader  {TableScan -> xxx -> ES}

      - 现有db逻辑，主db将fragment发送给其他peer进行重试

   - Region split

      - 现有db逻辑，主db将fragment发送到新region

      - 问题：其他db fragment instance不感知分裂

         - store fragment ES第一次发送shuffle数据到上层每一个ER，都带上region version和region._new_region_infos; 

         - 上层ER发现version old，则将新region info添加到元信息，保证新reigon发送了EOF之后才能停止receive

   - Region merge

      - store主动发送Merged status到上游ER的所有实例

      - 上游ER收到merged状态，将region info从元数据清理

#### ii) store粒度batchRpc，一个rpc访问多个region，减少db到store rpc

db启动 store DAG fragment 请求，store实例粒度访问，非region粒度，类似StoreReq

```sql
message MultiRegionQueryReq {
    required OpType op_type         = 1;  //对表的操作类型, 一定是select
    repeated TupleDescriptor tuples = 2;  
    repeated int64 region_id        = 3;  // repeated
    repeated int64 region_version   = 4;  // repeated
    repeated Plan plan              = 5;  // repeated   （非RocksdbScanNode的plan pb都能复用）
    optional fixed64 log_id         = 7;  
    optional bool select_without_leader = 17;   //为true则select不判断是否leader,增加读性能
    optional fixed64 db_conn_id     = 18;       //baikaldb connection id
    optional bool  is_trace         = 22;
    optional AnalyzeInfo   analyze_info = 23;
    optional uint64      sql_sign       = 28; // sql 签名
    optional ExtraReq   extra_req       = 30; // 非关键路径上的额外信息可以放在这里，避免该message过度膨胀
    optional ExecuteType execute_type   = 31;
};

store新rpc
rpc batch_query(message MultiRegionQueryReq) return storeRes
```

- fetcher_store  类似**void** send_request(RuntimeState***** state, ExecNode***** store_request,  std::vector<pb::RegionInfo*> infos,  **int** start_seq_id, **int** current_seq_id, pb::OpType op_type)

   - 对每一个region info，构建对应plan，进行select_addr， 构建 {store instance -> {region infos}} map，构建每个store的StoreMppTaskReq

   - 以store实例粒度发送StoreMppTaskReq

- store收到StoreMppTaskReq请求，如 regionid: {1,2,3,4} 

   - ES复用？

   - 一次acero执行？多次acero执行？

   - 并发控制？

   - region迁移处理？

   - region split？

   - region merge？

- 当region不存在或者其他异常情况，该db需要访问其他store拿到region数据

- batch rpc可以结合行式执行场景 （）

- 可以单独作为一个topic

# 五、Exchange算子实现

## stage6：等待执行结束

- 从下到上，ER等待所有region都返回EOF，向上游算子发送EOF表示输入结束，直到最上层PacketNode收到EOF，输出SQL结果

### a. 接口设计

rpc交互参考startrocks实现，普通brpc + attchment，ES主动给ER发送数据。

- ER所在的db收到请求后，从全局   { log_id :  下游sender_fragment_id  ->  blockqueue } 里找到对应的queue

- 将chunk或者error添加到queue里，唤醒对应的ER进行处理

- 不需要保序，acero没有mergeSort

      - TODO优化：支持mergeSort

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
   required int64 sender_fragment_id = 3;
   required int64 target_fragment_id = 4;
   required int64 region_id          = 5;
   required int64 region_version     = 6; // 当前region version
   repeated RegionInfo regions       = 7; // 分裂更新两个region
}
```

### b. ES

- 注册ES算子到acero

- 接受下游吐上来的数据进行scatter

   - 计算每行hash值，将hash值映射到partition id，将每一行append到对应partition id的chunk里 （可以参考Tidb/starRocks）

   - 使用arrow compute算子进行hash计算和scatter

- 当数据超过发送阈值，调用db ExchangeReceiverBlock接口将chunk数据发送到对应partition id的db

- 当acero执行结束/失败，将EOF/ERROR通过db ExchangeReceiverBlock接口发送ERROR到对应的ER db

- store fragment ES第一次发送shuffle数据到上层每一个ER，都带上region version和region._new_region_infos;

- 支持limit，如果limit>0，ES往上传输limit 行即可

### c. ER

- 注册ER算在到acero

- ES启动后ReadNext接口

   - 从对应blockqueue里取出所有的chunk往上吐

   - 当queue为空，等待在对应queue的cond上

- db接口：rpc ExchangeReceiverBlock(ShuffleBlockData) returns (DBRes)  收到下游RS发来的数据，从全局   { log_id :  下游sender_fragment_id  ->  blockqueue } 里找到对应的queue，丢到queue里，并通过cond唤醒ER从queue里获取并处理

- ER发现version old，则将新region info添加到元信息，保证新reigon发送了EOF之后才能停止receive

- Early Finish

   - 针对类似 select * from a join b limit 10;  select * from a group by xx limit 10;

   - 和现在baikaldb每个算子能设置limit一样，ER能设置limit

   - 当ER收到下游fragment发来chunk累计行数超过limit ，ER标记EARLY_FINISHED，之后ER收到任何chunk数据直接丢弃，返回EARLY_FINISHED状态给下游ES，下游ES收到EARLY_FINISHED直接停止acero。

ES发送超limit的数据/ES收到EARLY_FINISHED如何停止Acero执行：

- ES通知SourceNode结束，SourceNode往上吐EOF结束执行

- 通过调用acero **void** ExecPlan::StopProducing() 停止执行（可能需要baikaldb启动acero执行方式）

- 看哪种简单

### d. Local Pass Through （优先级低）

当前后两个DAG fragment位于一个db时，下游ES发来chunk可以不走网络进行交互，直接从内存里获取chunk添加到上游fragment的ER里。

或者直接将chunk数据放到上游ER对应的queue里，唤醒上游ER进行处理

或者参考：starrocks

```cpp

```

# 六、db集群状态管理

db需要知道同集群db实例信息和状态，for rolling选择其他db实例执行fragment

- meta需要维护db集群信息： {db_cluster -> {instance_addr : status }} ，参考ClusterManager

- meta通过心跳定时同步 同集群db实例状态信息到所有db

- migrate/restart db设置为faulty状态，不会调度MppTask到faulty db上

