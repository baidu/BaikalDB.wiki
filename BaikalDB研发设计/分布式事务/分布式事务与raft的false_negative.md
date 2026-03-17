# 分布式事务与raft的false negative

## 

## 0x01 raft的false positive和false negative

The protocol will never give a false positive, claiming that a command has been committed when it in fact has not but the protocol may give false negatives, claiming that a command has not been committed when in fact it has. To address this, the client semantics specify that each client must retry a command until it has been successfully committed. Each client may have at most one command outstanding at a time and commands must be dispatched in serial number order.

这里提到false negative通过无限重试解决，在分布式事务模型优化中希望通过采用类似Percolator的方式进行处理，多个region希望commit/rollback最多只对primary region进行无限重试确保成功，secondary regions跳过无限重试，失败了通过反查primary region获取事务状态。

## 0x02 false negative问题

我们的分布式事务实现利用了rocksdb的事务，dml语句首先会在raft leader上执行，成功之后再提交raft log，先在raft外执行保证不会因为等锁卡住raft。在dml语句执行并apply给raft时，如果刚好发生leader切换，leader的Closure::Run()会报告当前已经不是leader的错误，这时候这条dml语句的raft log可能复制给follower也可能没有复制，这就是false negative。那么false negative会带来什么问题？

首先，遇到切主不管是primary region还是secondary regions如果当前DML日志没有复制给follower，那么继续重试没有任何问题，但是切主后由于新leader的raft log还没有完全apply，新leader需要等到所有的raft log都执行完才能提供访问，导致baikaldb重试时间很长，这也是希望减少无限重试的region的原因，目前对primary region还是无限重试确保commit/rollback成功，所以只需要考虑如何处理secondary regions的情况。

但是，还有一个问题需要注意，请求进来后第一件事情就是判断当前节点是不是leader，所以处理rollback的时机只有两个地方，一个是在leader提交raft的Closure::Run()中rollback，一个是新的leader提供服务前在新的leader执行rollback。

case 1:

没有复制给follower时，当前这条DML语句已经执行，占着锁，必须rollback，但此时不走raft也没问题，因为follower没有这条dml日志，本地rollback即可；

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%86%E5%B8%83%E5%BC%8F%E4%BA%8B%E5%8A%A1/resources/%E5%88%86%E5%B8%83%E5%BC%8F%E4%BA%8B%E5%8A%A1%E4%B8%8Eraft%E7%9A%84false_negative_image_001.png)

case 2:

成功复制给follower时，这时候rollback必须通过新leader提交raft执行。

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%86%E5%B8%83%E5%BC%8F%E4%BA%8B%E5%8A%A1/resources/%E5%88%86%E5%B8%83%E5%BC%8F%E4%BA%8B%E5%8A%A1%E4%B8%8Eraft%E7%9A%84false_negative_image_002.png)

之前的处理方式是在Closure::Run()回滚当前DNL语句+baikaldb无限重试确保rollback成功(baikaldb挂掉怎么办)，这样就涵盖了case1和case2。

如果不等secondary regions确保rollback，只在Closure::Run()回滚当前DML语句（第一条DML要保留BEGIN，确保事务存在，即使baikaldb挂掉也能保证之后primary region 能走clear流程），那么会遇到两种情况:

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%86%E5%B8%83%E5%BC%8F%E4%BA%8B%E5%8A%A1/resources/%E5%88%86%E5%B8%83%E5%BC%8F%E4%BA%8B%E5%8A%A1%E4%B8%8Eraft%E7%9A%84false_negative_image_003.png)

①：发生leader切换，然后该node又重新被选为leader，这时候事务t2开始执行，D2和D1涉及相同的key，因为D1已经在Closure::Run()回滚，所以D2执行成功，提交raft log，在follower上，由于D1还在，导致D2加锁失败，最终执行失败导致leader与follower不一致，t1通过反查primary region发现事务已回滚然后执行R1这样无法避免数据不一致。这里也说明t1执行Closure::Run()回滚后不能直接重试，不然可能其他事务先执行。

②：新的node被选为leader，由于D1存在，新事务t2执行会加不上锁，导致t2失败，直到t1通过反查primary region发现事务已回滚然后执行R1。

注：无限重试如果baikaldb挂掉怎么办？

老版本无限重试有问题：

version旧，回滚事务，baikaldb重试

WARNING: 12-12 19:35:32:546: baikalStore * 31163 [region.cpp:320][validate_version][270582976252]new region 105547, 105551

WARNING: 12-12 19:35:32:546: baikalStore * 31163 [transaction_pool.cpp:136][on_leader_stop_rollback][270582976252]TransactionNote: txn 105547_168225279059767 is rollback due to leader stop

WARNING: 12-12 19:35:32:546: baikalStore * 31163 [region.cpp:333][validate_version][270582976252]when prepare, old version, txn rollback. region_id: 105547, txn_id: 168225279059767

WARNING: 12-12 19:35:32:546: baikalStore * 31163 [region.cpp:596][exec_in_txn_query][270582976252]region version too old, region_id: 105547, log_id:11400387402060652135, request_version:1, region_version:2

重试发现leader切换，这里没有回滚，残留事务

WARNING: 12-12 19:35:32:556: baikalStore * 31173 [region.cpp:590][exec_in_txn_query][468151463600]not leader old version, leader:10.77.49.177:8296, region_id: 105547, log_id:11400387402060652135

baikaldb执行rollback，新leader发现没有txn直接返成功

WARNING: 12-12 19:35:34:190: baikalStore * 14704 [region.cpp:455][exec_in_txn_query][1799591334528]TransactionNote: no txn handler when commit/rollback, region_id: 105547, txn_id: 168225279059767, op_type: OP_ROLLBACK

新事务在新leader执行成功，在follower会加锁失败

## 0x03 解决方案

总结：

1. 没有提交raft之前出错需要回滚DML

2. 提交raft后，新leader服务后需要保证一致性

初步方案：on_leader_start时不管是①还是②都回放最新的一条log entry，保证raft-group状态一致。相当于当前语句是执行成功的，baikaldb重试如果执行成功(通过幂等性)，一切正常；baikaldb重试失败后会标记该语句为失败，后续的dml请求会带上need_rollback_seq，回滚这条语句。

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%86%E5%B8%83%E5%BC%8F%E4%BA%8B%E5%8A%A1/resources/%E5%88%86%E5%B8%83%E5%BC%8F%E4%BA%8B%E5%8A%A1%E4%B8%8Eraft%E7%9A%84false_negative_image_004.png)

### 新方案

1.在提交raft log时给事务打上applying标记，在on_apply时打上applied标记，follower的txn的状态都是applied的；

2.在Closure::Run中对于leader切换这种错误不直接回滚事务；

3.新leader起来后首先发送一条CLEAR_TXN，在这个指令中清理还是applying的事务，同时可以清理旧leader的只读事务。

发生false negative的日志肯定会执行on_apply从而是applied的，新leader的CLEAR_TXN肯定是最新的一条log，处理完这条log后保证事务状态一致。

## 0x04 case记录

1.primary region不光要保证commit/rollback必须成功，第一次写也要保证成功，不然可能出现无法反查primary region的情况

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%86%E5%B8%83%E5%BC%8F%E4%BA%8B%E5%8A%A1/resources/%E5%88%86%E5%B8%83%E5%BC%8F%E4%BA%8B%E5%8A%A1%E4%B8%8Eraft%E7%9A%84false_negative_image_005.png)

primary因为第一条就执行失败，store没有txn，之后发送rollback发现没有txn直接返成功了，目前先确保primary region第一条写入，在发送其他region，之后考虑都带上begin命令，没有txn也提交一条raft log。

2. 数据不一致问题跟踪

目前已排除insert/insert ignore/replace实现有问题，应该是分裂和切主有逻辑处理bug导致，还在跟踪。

a.尾分裂时回放事务时需要设置请求的start_key，不然会导致重复记录

b.分裂要保证cache_plans正确回放

3. COMMIT/ROLLBACK对primary region刚好分裂完成，在baikaldb处理VERSION_OLD会导致向新region发送两次COMMIT/ROLLBACK

第一次是单独向primary region发送COMMIT/ROLLBACK，遇到VERSION_OLD会把新region加入client_conn→region_infos，同时向新region发送COMMIT/ROLLBACK

第二次是处理client_conn→region_infos的其他region，这里只跳过了primary region，没有跳过新region

leader执行第一条DML失败，提交ROLLBACK命令Region::apply_txn_request时txn==nullptr

发生false negative的举例：

old leader：

WARNING: 12-24 15:09:43:655: baikalStore * 94484 [closure.cpp:46][Run][1347769327455267]leader changed region_id: 119395 log_id:1691612121425925564 txn_id: 194613559155261:7, op_type: OP_PREPARE

WARNING: 12-24 15:09:43:655: baikalStore * 94484 [closure.cpp:59][Run][1347769327455267]region_id: 119395  status:leader stepped down ,leader:0.0.0.0:0, log_id:1691612121425925564, remote_side: 10.40.134.25:47366

db:

WARNING: 12-24 15:09:43:656: baikaldb * 59102 [fetcher_store.cpp:351][send_request][336038241260558]NOT_LEADER, region_id: 119395, addr:10.37.120.161:8339 retry:0, new_leader:0.0.0.0:0, log_id:1691612121425925564

WARNING: 12-24 15:09:44:158: baikaldb * 59095 [fetcher_store.cpp:322][send_request][336038241260558]op_type:OP_PREPARE, lock:0, wait region_id: 119395 version:2 time:1233 rpc_time: 1188 log_id:1691612121425925564 txn_id: 194613559155261, ip:10.37.117.215:8339, addr:10.37.117.215:8339 backup:

new leader：

WARNING: 12-24 15:09:44:157: baikalStore * 727 [region.cpp:712][exec_in_txn_query][27255862488415]TransactionWarning: txn has exec before, remote_side:10.40.134.25:49960 region_id: 119395, txn_id: 194613559155261, op_type: OP_PREPARE, last_seq:8, seq_id:8 log_id:1691612121425925564

older leader由于transfer_leader认为OP_PREPARE失败返NOT_LEADER，重试给new leader发请求发现已经执行了。
