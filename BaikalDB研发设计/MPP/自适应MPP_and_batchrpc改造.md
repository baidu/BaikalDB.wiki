# 自适应MPP and batchrpc改造

# 一、自适应走MPP

## 1 Tidb如何判定sql需要走MPP

1.1 一些控制手段

- 可以通过修改变量[tidb_allow_mpp](https://docs.pingcap.com/zh/tidb/v7.1/system-variables#tidb_allow_mpp-%E4%BB%8E-v50-%E7%89%88%E6%9C%AC%E5%BC%80%E5%A7%8B%E5%BC%95%E5%85%A5)和[tidb_enforce_mpp](https://docs.pingcap.com/zh/tidb/v7.1/system-variables#tidb_enforce_mpp-%E4%BB%8E-v51-%E7%89%88%E6%9C%AC%E5%BC%80%E5%A7%8B%E5%BC%95%E5%85%A5)（忽略代价估算选择 MPP 模式）的值来更改选择策略

- sql支持丰富的hint [https://docs.pingcap.com/zh/tidb/v7.1/optimizer-hints](https://docs.pingcap.com/zh/tidb/v7.1/optimizer-hints?_gl=1*xpynom*_gcl_au*NzUwMDIzOTY1LjE3MjI4NjIzMjQ.*_ga*Mzg0MDM5NDIyLjE2NzYzNTY0NDg.*_ga_3JVXJ41175*MTcyMzY5MzU0MC4yOC4xLjE3MjM2OTUzMTcuMzQuMC4xODc0MTY1NTg2#optimizer-hints)

   - SHUFFLE_JOIN(t1_name[, tl_name ...])、BROADCAST_JOIN(t1_name[, tl_name ...])

      - HASH_JOIN_BUILD(t1_name[, tl_name ...])    HASH_JOIN_PROBE(t1_name[, tl_name ...])

   - MPP_1PHASE_AGG()、MPP_2PHASE_AGG()

   - 可以针对某个语句块设置hint

   - 如果有满足hint的执行，则直接选中

1.2 TiDB 默认由**优化器**自动选择是否使用 MPP 模式

- 生成物理计划的时候，会同时生成MPP plan（需要满足1. allow mpp  2. SQL支持mpp  3. 有tiflash）和非MPP plan

- CBO  [https://cn.pingcap.com/blog/tidb-source-code-reading-8/#%E7%BB%9F%E8%AE%A1%E4%BF%A1%E6%81%AF](https://cn.pingcap.com/blog/tidb-source-code-reading-8/#%E7%BB%9F%E8%AE%A1%E4%BF%A1%E6%81%AF)

   - 统计信息：

      - 表的总行数，列的等深直方图，Count-Min Sketch，Null 值的个数，平均长度，不同值的数目(distinct value cnt)等等

      - 估计各个阶段的处理行数，根据预估行数再评估各阶段的cpu cost、net cost、mem cost等。选cost最小的作为bestPlan

         - [https://cn.pingcap.com/blog/tidb-source-code-reading-12/](https://cn.pingcap.com/blog/tidb-source-code-reading-12/)      

         - [https://cn.pingcap.com/blog/tidb-source-code-reading-14/](https://cn.pingcap.com/blog/tidb-source-code-reading-14/)

         - 如scan+filter 行数如何估计的？ 不同的where条件？  

            - 范围查询：参考列直方图

            - 等值查询：参考 Count-Min Sketch

            - 多列查询：将所有的查询条件分成尽量少的组，使得每一组中的条件都可以用某一列或者某一索引上的统计信息进行估计，做尽量少的独立性假设。

         - 如inner join：N(join(s,t))= N(s) * N(t) / (V(s.key) * V(t.key)) * Min(V(s.key), V(t.key))   ： 表 s 与表 t 中不重复值的平均行数的乘积乘上小表的不重复值行数。

   - 在单机复杂的CBO基础上，增加了Mpp类型

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/%E8%87%AA%E9%80%82%E5%BA%94MPP_and_batchrpc%E6%94%B9%E9%80%A0_image_001.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/%E8%87%AA%E9%80%82%E5%BA%94MPP_and_batchrpc%E6%94%B9%E9%80%A0_image_002.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/%E8%87%AA%E9%80%82%E5%BA%94MPP_and_batchrpc%E6%94%B9%E9%80%A0_image_003.png)

doris默认都走mpp

## 2 BaikalDB自适应走mpp

MPP合适的SQL特性：

-  db侧（二阶段Agg、Join）处理数据量大，至少数十万

- 最好有limit（能减少shuffle数据量，降低MPP额外开销）

MPP带来的额外开销

- 数据reparation（hash并分桶）开销

- 数据shuffle网络开销

针对上面两点，方案需要解决两点问题：

- 1、评估db侧处理的数据量，达到阈值才允许走MPP

- 2、评估MPP带来的额外开销

现在baikaldb有的统计信息包括：

-  基本信息：表行数，region数等

- 内存统计：sign -> scanrow，cost等。 （重启丢失）

- CBO （目前基本没用）

重新优化CBO成本太高，是否可以基于简单的RBO设计？

方案一、RBO

- 基于baikaldb执行的统计信息决策

   - 现在baikaldb每台内存都统计了每个sign的【qps，scanrow(50、9999分位)，平响(50、9999分位）】, 同时信息也存到了Baikaldb的baikaldb_trace_info表里

   - 如果sql exectype=ExecArrowAcero（即可以走向量化）还统计以下信息（和平响一样，heap小顶堆）

      - 1. db_handle_rows：统计db处理的行数（即SQL所有的SelectManagerNode返回行数总和）

      - 2. db_handle_bytes: 统计db处理的数据量大小（即SQL所有的SelectManagerNode返回数据量总和）

      - gflag： enable_decide_mpp_by_db_statistics、mpp_min_statistics_rows（e.g 50w）、mpp_min_statistics_bytes （e.g 16MB）

      - 如果99%请求的db_handle_rows\db_handle_bytes 都超过阈值的sign，db遇到这些sign则默认开启MPP，同时根据动态统计更新内存heap

   - 持久化（需要吗？

      - baikaldb_trace_info表新增列db_handle_rows，db_handle_bytes，db resource tag

      - db同时将db_handle_rows、db_handle_bytes随着**int** NetworkServer::insert_agg_sql(**const** std::string**&** values)写到db里

      - 复用每天例行的SqlAgg importer聚合计算每个集群sign的avg db_handle_rows\db_handle_bytes到baikaldb_trace_agg_by_day表里

      - db启动时，从baikaldb_trace_agg_by_day里拉取同集群 db_handle_rows\db_handle_bytes超过阈值的sign

- 优点：

   - 非常简单

- 缺点：

   - 针对db_handle_rows\db_handle_bytes差距非差大的sign，可能会误判

   - 对新sql没有用，第一次定走单机向量化

方案二、CBO

- 难点：根据不同的条件评估每个ExecNode的处理行数（额外开销是基于行数计算的 | 千奇百怪的where条件如何评估过滤行数？）

- 当前baikaldb CBO

   - 统计信息包括：列【null cnt，distinct cnt，直方图，*CMsketch*】

   - 问题：

      - 缺少索引上的统计信息，都是单列的，联合查询误差大

      - 不会动态更新，需要手动更新

      - 大表统计信息太大

可以先基于方案1做，2pd，后续按需是否需要CBO优化。

附：MPP开销对比测试

- Agg 测试： select count(1) as c, *  from TEST.test0 where id>0 and userid=1381619 group by id ;

   - group by字段越多越复杂、agg函数越多，mpp效果越好

- Join测试： select * from TEST.test0 a join TEST.test1 b on a.id=b.id where a.id>0

   - join on字段越多越复杂，mpp效果越好

   - index join

   - no index join

- 测试sql db侧计划比较简单（单个agg、单个join），越复杂的sql，mpp耗时优化越多。

# 二、MPP BatchRpc （pending）

现在MPP还是以region为粒度访问，Baikaldb支持BatchRpc后，同一台store上的多个region，公用同一个ExchangeSender向上游发送数据。

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/%E8%87%AA%E9%80%82%E5%BA%94MPP_and_batchrpc%E6%94%B9%E9%80%A0_image_004.png)

1、不涉及db fragment ES逻辑

2、两种粒度：

A、复用ES，多次acero执行

- 如果BatchRpc里所有的region复用一个ES发数据，仍然还是一个region处理完就【发送数据，发送EOF】，和非BatchRpc区别不大

- 好处是，一个region执行完就可以向上游fragment发送数据，db fragmnet开始处理

B、一次acero执行

- 好处：

   - acero框架开销、es发送数据rpc开销减少

- 缺点：

   - 1. 带agg / sort 所有region处理完后才能向db发送数据，db才能开始处理

   - 2. 所有region数据混在一起，如果中间一个region失败了，且有部分数据往上吐了，需要通过非batch方式重试所有的region

   - 3. 主键序问题：比如 xxx join (select * from xxx limit 10) 子查询需要按照主键序limit10，这种需要走非batch方式；即store fragment发送数据是hash partition才支持一次acero执行方式

   - 4. 多region数据量大，内存风险大

- 步骤：

   - 处理第一个region构建arrow acero计划并启动，源节点是自定义Acero BatchRegionScanNode，后续region直接BatchRegionScanNode::add_region()

   - 自定义BatchRegionScanNode

      - 支持多region并发，同时N个region扫描往上吐数据，一个并发处理一个region，单个region扫描逻辑直接复用arrow::Status RocksdbVectorizedReader::ReadNext(std::shared_ptr<arrow::RecordBatch>***** out) 当前逻辑

      - 所有region处理完后，通过BatchRegionScanNode::send_eof() 往上吐eof （多个region对应一个eof）

      - es收到eof后，往上游fragment发送数据

         - 多个region数据一次rpc发送可能会很大，容易触发overcrowded，按需可以分批发送，每批加上seqid保证不丢不重，ER收到部分数据先缓存，等所有的分批数据都收到后，再进行处理。

   - store需要开启pipeline并发

- Exchange改造点：

   - 分裂合并处理逻辑不变

   - ES发数据目前是以reigon为粒度的，需要支持多region

      - 

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/%E8%87%AA%E9%80%82%E5%BA%94MPP_and_batchrpc%E6%94%B9%E9%80%A0_image_005.png)

   - seqid分批发送

3、单机向量化

- 看mpp效果和batchrpc应用场景，再按需支持

