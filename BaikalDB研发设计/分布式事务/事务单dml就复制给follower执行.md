# 事务单dml就复制给follower执行

### 目的

当前代码事务主从复制流程为，先在leader执行，并将指令缓存在leadr，待prepare时打包通过raft主从复制。因为leader已经在raft外部执行完成，on_apply时leader不再执行，然而follower从begin到prepare所有指令全部在on_apply中执行，根据raft语义，on_apply为串行执行，所以导致follower执行缓慢效率低。

修改目的：leader执行一条指令后立即通过raft复制给follower，follower不再打包等待，提高并发度。

重启解决方案：baikalstore收到begin指令后记录raft index到rocksdb，如果发生重启则从该index回放全部raft log，事务自己过滤所需的log再次执行。

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%86%E5%B8%83%E5%BC%8F%E4%BA%8B%E5%8A%A1/resources/%E4%BA%8B%E5%8A%A1%E5%8D%95dml%E5%B0%B1%E5%A4%8D%E5%88%B6%E7%BB%99follower%E6%89%A7%E8%A1%8C_image_001.png)

### 指令简写

简写全称BbeginDdml指令PprepareRrollbackCcommit

### 异常case解决方案

<meta charset="UTF-8"><meta charset="UTF-8"><div class="mp-table-align"><div class="mp-table-wrapper"><div data-slate-node="element" style="padding-left:0px" class="mp-table-container">
方案编号 | 方案一 | 方案二
-- | -- | --
复制解决方案 | leader：加锁 → 执行 → raft复制 → on_apply(do nothing)follower: on_apply → 不加锁 → 执行 | leader：加锁 → 执行 → raft复制 → on_apply(do nothing)follower: on_apply → 加锁 → 执行
重启解决方案 | 重放raft log | rollback + follow_up(此种方式也需要重放日志，否则实现困难) | 重放raft log
case1leader重启 | leader重放raft log，不影响follower | baikaldb再次发送指令,返回follow_up,重发所有事务指令，follower再次收到begin将旧事务rollback | leader重放raft log加锁执行
case2follower重启 | follower重放raft log，不加锁执行 | 重放raft log(同左) or 从leader获取该事务所有指令(实现较困难) | follower重放raft log加锁执行
case3leader → follower | on_leader_stop中，事务先rollback，再重放raft log不加锁执行 | on_leader_stop中，事务先rollback，等待新leader follow_up重做事务。如果此时新leader已经执行完重做事务，该follower需要从leader获取事务指令（同case2） | leader和follower都会加锁，所以无须执行其他特殊操作
case4follower → leader(case3、4会同时发生) | on_leader_start中事务先rollback，再重放raft log加锁执行 | on_leader_start中事务先rollback，baikaldb再次访问，返回follow_up，等待所有指令重发 | leader和follower都会加锁，所以无须执行其他特殊操作
case5leader重启并且转为follower(case1 + case3) | 重放raft log不加锁执行 | 同case2 | follower重放raft log加锁执行
case6add peer | snapshaot_load + case2解决方案 | snapshaot_load + case2解决方案 | snapshaot_load + case2解决方案src/raft/rocksdb_file_system_adaptor.cpp会复制没commit的log到meta_cf里
case7幂等性 | 因为重启恢复会重放raft log，遇到相同seq_id直接跳过即可 | 遇到相同seq_id,rollback + follow_up重做事务 | 因为重启恢复会重放raft log，遇到相同seq_id直接跳过即可
case8region分裂 | 需要获取事务相关的所有raft log，发送到新region执行 |   | 需要获取事务相关的所有raft log，发送到新region执行
  |   |   |  

</div><div class="mp-table-serialize-flag"><br/></div></div></div><span data-morpho-doc-data='{"token":"eyJhbGciOiJkaXIiLCJlbmMiOiJBMjU2R0NNIiwiYXBwSWQiOjEsInVpZCI6IlMzamV3dmo3NEwiLCJkb2NJZCI6IndnbHVhZGRGQzZnRHlKIn0..eTMVsTm3B6S0bGMV.diZv2wyHOPikUSYelDe2KGxQbpJwnqMEa_AiaaOCpg_hMKu0Nrqp9r5lRx7Wy-F3Dxt09PRzZSiqtZlV4n21n1loVyV2eJvdjAYyIzKqnTKaDcKcrOYvgGRv1o6vb6QZMz5-MoCA3SLaiPurt3gmCYslC50QRigEXlLHBW9M9Sedp9xK-3218nhlC9WW5awvr2ZHlLS7g437ixvfvO-9DpXtiw.-XDKl8D74ArvEA_imEsvlA","appId":"1"}' class='mp-morpho-clipboard-doc-data' data-morpho-infoflow-supported-styles="true">﻿</span>

### 总结

目前倾向方案二 + 重放raft log方案，对当前流程改动小，实现较简单

