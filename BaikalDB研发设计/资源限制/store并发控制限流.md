# store并发控制限流

针对2种场景：

- 新sql异常

- 已有sql异常

绿色 表示gflag可配

# 一、防止异常新sql打挂store

pr：[https://github.com/baidu/BaikalDB/pull/200/files](https://github.com/baidu/BaikalDB/pull/200/files)，将所有新sign sql在store上限制并发，基本上能解决新sql打挂store的问题。

具体实现：

- 新sql判断：

   - 当前时间 - sql第一次统计到的时间 < 1小时

   - store启动后2小时内不做new sql判断，防止误判

- 所有新sql，控制store执行总并发

# 二、已有sql异常影响其他sql

现在qos限流问题：select申请quota，是tableIterator移动的时候申请一个quota，申请quota是阻塞的，while true直到quota全部申请到，select执行结束。

从而会出现，当异常sql的大量大扫描请求到store时，每个请求都只申请到了部分的quota，select请求都没有结束，bthread在store堆积，导致rq is full。

两种方向：

### 2.1 继续优化qos

- 每个store保存 

   - sign -> 单个storeReq的multiget_row  999分位 

   - sign -> 单个storeReq的scan_row 999分位

- quota预估计算：

   - sign -> 单个storeReq的multiget_row  999分位  + (sign -> 单个storeReq的scan_row 999分位 / FLAGS_get_token_weight 5)

- 在select执行前，直接申请计算出的quota，申请到，select执行到结束。

- quota超发？大请求饿死？sql 扫描量突然飙升？

### 2.2 qos限制转并发限制 （pick）

- 支持动态开启/关闭store并发限制

- 二级并发控制策略

   - 第一级并发控制：每个sign配置相同的读执行并发，如 4/8 （不同集群根据其归一化核cpu，配置不同的并发）

      - 

      - 用bthread_cond即可

   - 第二级并发控制：全局并发控制，如24。 （主要是避免多个sign并发打满导致其他sql平响上涨过多）

   - storeReq到达store后，首先申请1个一级sign并发quota，申请到后

      - 如果等待sign并发quota耗时  < 10ms，则认为sign并发8并未打满，直接访问rocksdb返回；

      - 如果等待sign并发耗时 > 10ms，则认为任务sign并发8已经打满了，该storeReq需要再向全局并发申请一个并发quota了，申请到1个全局并发quota后（sign并发quota依然持有），再读取rocksdb返回数据。

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E8%B5%84%E6%BA%90%E9%99%90%E5%88%B6/resources/store%E5%B9%B6%E5%8F%91%E6%8E%A7%E5%88%B6%E9%99%90%E6%B5%81_image_001.png)

   - 多个sign并发打满测试

      - 只有一级并发：

         - 4个sign同时压测，在不限制并发情况下，store直接压挂，心跳直接卡住。开启单sign8并发限制，store心跳正常，普通测试sql平响上涨不到一倍。

      - 二级并发：

         - 10个sign同时压测，一级并发控制下，普通sql平响上涨5.2倍，在2级并发控制下（第二级配置24并发限制），平响上涨67%。

      - 

- 拒绝策略：

   - storeQos统计每个sign单个storeReq的执行时间999分位。

   - 新请求到来等并发配置超时时间，超时未获取，直接返回，db重试其他peer（支持读从情况下），db重试5次失败则请求直接失败。避免大量请求在等并发导致bthread堆积，rq full。

   - 超时时间可以是storeReq执行时间999分位的5倍。

   - 支持动态开启/关闭

- sign持续打满并发，检测和报警

   - 每分钟定时检测每个sign的并发情况，持续5分钟并发打满，报警

