## Introdution
* [BaikalDB 介绍](https://github.com/baidu/BaikalDB/wiki/Home-CN)
* [BaikalDB Introduction](https://github.com/baidu/BaikalDB/wiki/Home)

## Getting Started
* [Compile](https://github.com/baidu/BaikalDB/wiki/Compile-EN)
* [Installation](https://github.com/baidu/BaikalDB/wiki/Installation-EN)
* [Create Table Desc](https://github.com/baidu/BaikalDB/wiki/Create-Table)
* [User Guide](https://github.com/baidu/BaikalDB/wiki/User-Guide)
* [sql运维手册](https://github.com/baidu/BaikalDB/wiki/sql%E8%BF%90%E7%BB%B4%E6%89%8B%E5%86%8C)
* [使用Docker Compose快速体验](https://github.com/baidu/BaikalDB/wiki/Minimal-BaikalDB-Cluster) 
* [使用Ansible部署BaikalDB集群](https://github.com/baidu/BaikalDB/wiki/Ansible-for-BaikalDB) 
* [使用Prometheus监控BaikalDB指标](https://github.com/baidu/BaikalDB/wiki/Prometheus-for-BaikalDB) 
* [索引选择规则](https://github.com/baidu/BaikalDB/wiki/Index-Selection)
* [函数汇总](https://github.com/baidu/BaikalDB/wiki/%E5%87%BD%E6%95%B0%E6%B1%87%E6%80%BB)
* [向量索引使用](https://github.com/baidu/BaikalDB/wiki/%E5%90%91%E9%87%8F%E7%B4%A2%E5%BC%95%E4%BD%BF%E7%94%A8)
   - [float array向量列和向量函数](https://github.com/baidu/BaikalDB/wiki/float-array%E5%90%91%E9%87%8F%E5%88%97%E5%92%8C%E5%90%91%E9%87%8F%E5%87%BD%E6%95%B0)
   - [更丰富的向量类型](https://github.com/baidu/BaikalDB/wiki/%E6%9B%B4%E4%B8%B0%E5%AF%8C%E7%9A%84%E5%90%91%E9%87%8F%E7%B1%BB%E5%9E%8B)
   - [Userid前缀过滤向量索引
](https://github.com/baidu/BaikalDB/wiki/Userid%E5%89%8D%E7%BC%80%E8%BF%87%E6%BB%A4%E5%90%91%E9%87%8F%E7%B4%A2%E5%BC%95)
* [TTL使用](https://github.com/baidu/BaikalDB/wiki/TTL-Usage)
* 复杂类型
   - [HyperLogLog的使用](https://github.com/baidu/BaikalDB/wiki/HyperLogLog%E7%9A%84%E4%BD%BF%E7%94%A8)
   - [Bitmap的使用](https://github.com/baidu/BaikalDB/wiki/Bitmap%E7%9A%84%E4%BD%BF%E7%94%A8)
   - [TDigest近似百分位函数](https://github.com/baidu/BaikalDB/wiki/TDigest%E8%BF%91%E4%BC%BC%E7%99%BE%E5%88%86%E4%BD%8D%E5%87%BD%E6%95%B0)
* [分区使用](https://github.com/baidu/BaikalDB/wiki/%E5%88%86%E5%8C%BA%E4%BD%BF%E7%94%A8)
* [窗口函数](https://github.com/baidu/BaikalDB/wiki/%E7%AA%97%E5%8F%A3%E5%87%BD%E6%95%B0)
* [全文索引](https://github.com/baidu/BaikalDB/wiki/%E5%85%A8%E6%96%87%E6%A3%80%E7%B4%A2%E4%BD%BF%E7%94%A8)
* [基于SST的备份恢复](https://github.com/baidu/BaikalDB/wiki/SST-Based-Backup-And-Restore)
* [数据表的延迟删除与恢复](https://github.com/baidu/BaikalDB/wiki/Delayed-Delete)
* [Region元信息管理](https://github.com/baidu/BaikalDB/wiki/Region-Metadata-Management)

## Baikal-Client
* [使用说明](https://github.com/baidu/BaikalDB/wiki/baikal-cleint-usage)

## Design Documment
* [分布式事务实现](https://github.com/baidu/BaikalDB/wiki/Transaction)
* [列式存储引擎](https://github.com/baidu/BaikalDB/wiki/Column-Store)
* [sql闪回](https://github.com/baidu/BaikalDB/wiki/sql%E9%97%AA%E5%9B%9E)
* 研发设计
  * [batch_rpc访问store](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/batch_rpc%E8%AE%BF%E9%97%AEstore)
  * [快速建表](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%BF%AB%E9%80%9F%E5%BB%BA%E8%A1%A8)
  * [优化or逻辑不使用索引](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E4%BC%98%E5%8C%96or%E9%80%BB%E8%BE%91%E4%B8%8D%E4%BD%BF%E7%94%A8%E7%B4%A2%E5%BC%95)
  * [NewRaftLogStorage](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/NewRaftLogStorage)
  * [Remote Compaction详设](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/Remote_Compactin%E8%AF%A6%E8%AE%BE)
    * [RateLimiter](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/Remote_Compactin%E8%AF%A6%E8%AE%BE/RateLimiter)
  * [binlog设计](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/binlog%E8%AE%BE%E8%AE%A1)
    * [binlog存储设计](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/binlog%E8%AE%BE%E8%AE%A1/binlog%E5%AD%98%E5%82%A8%E8%AE%BE%E8%AE%A1)
    * [binlog多路分发](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/binlog%E8%AE%BE%E8%AE%A1/binlog%E5%A4%9A%E8%B7%AF%E5%88%86%E5%8F%91)
    * [binlog数据交互设计和优化](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/binlog%E8%AE%BE%E8%AE%A1/binlog%E6%95%B0%E6%8D%AE%E4%BA%A4%E4%BA%92%E8%AE%BE%E8%AE%A1%E5%92%8C%E4%BC%98%E5%8C%96)
    * [TSO实现](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/binlog%E8%AE%BE%E8%AE%A1/TSO%E5%AE%9E%E7%8E%B0)
    * [TSO请求攒包优化](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/binlog%E8%AE%BE%E8%AE%A1/TSO_%E8%AF%B7%E6%B1%82%E6%94%92%E5%8C%85%E4%BC%98%E5%8C%96)
  * [follower_read设计](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/follower_read%E8%AE%BE%E8%AE%A1)
    * [主从延迟报警优化](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/follower_read%E8%AE%BE%E8%AE%A1/%E4%B8%BB%E4%BB%8E%E5%BB%B6%E8%BF%9F%E6%8A%A5%E8%AD%A6%E4%BC%98%E5%8C%96)
  * meta功能
    * [meta心跳优化](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/meta%E5%8A%9F%E8%83%BD/meta%E5%BF%83%E8%B7%B3%E4%BC%98%E5%8C%96)
    * [表主机房功能](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/meta%E5%8A%9F%E8%83%BD/%E8%A1%A8%E4%B8%BB%E6%9C%BA%E6%88%BF%E5%8A%9F%E8%83%BD)
    * [多机房部署_peer_balance](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/meta%E5%8A%9F%E8%83%BD/%E5%A4%9A%E6%9C%BA%E6%88%BF%E9%83%A8%E7%BD%B2_peer_balance)
    * [pk_prefix_load_balance](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/meta%E5%8A%9F%E8%83%BD/region%E8%B0%83%E5%BA%A6%E7%9B%B8%E5%85%B3/pk_prefix_load_balance)
    * [按照网段load_balance](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/meta%E5%8A%9F%E8%83%BD/region%E8%B0%83%E5%BA%A6%E7%9B%B8%E5%85%B3/%E6%8C%89%E7%85%A7%E7%BD%91%E6%AE%B5load_balance)
    * [PARTITION功能二期](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/meta%E5%8A%9F%E8%83%BD/%E5%88%86%E5%8C%BA%E5%8A%9F%E8%83%BD/PARTITION%E5%8A%9F%E8%83%BD%E4%BA%8C%E6%9C%9F)
  * [online_ddl设计文档](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/online_ddl%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3)
    * [column_DDL设计](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/online_ddl%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3/column_DDL%E8%AE%BE%E8%AE%A1)
    * [field_TTL](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/online_ddl%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3/field_TTL)
    * [局部索引online_ddl升级](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/online_ddl%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3/%E5%B1%80%E9%83%A8%E7%B4%A2%E5%BC%95online_ddl%E5%8D%87%E7%BA%A7)
    * [全局二级索引_online_ddl](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/online_ddl%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3/%E5%85%A8%E5%B1%80%E4%BA%8C%E7%BA%A7%E7%B4%A2%E5%BC%95_online_ddl)
    * [主键DDL_online_TTL设计](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/online_ddl%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3/%E4%B8%BB%E9%94%AEDDL_online_TTL%E8%AE%BE%E8%AE%A1)
  * split_merge
    * [分裂流程说明](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/split_merge/%E5%88%86%E8%A3%82%E6%B5%81%E7%A8%8B%E8%AF%B4%E6%98%8E)
    * [region_merge_split场景分析](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/split_merge/region_merge_split_%E5%9C%BA%E6%99%AF%E5%88%86%E6%9E%90)
    * [无数据region_merge设计文档](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/split_merge/%E6%97%A0%E6%95%B0%E6%8D%AEregion_merge_%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3)
    * [支持高并发split](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/split_merge/%E6%94%AF%E6%8C%81%E9%AB%98%E5%B9%B6%E5%8F%91split)
  * store内部设计
    * [BaikalDB在rocksdb存数据编码](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/store%E5%86%85%E9%83%A8%E8%AE%BE%E8%AE%A1/BaikalDB%E5%9C%A8rocksdb%E5%AD%98%E6%95%B0%E6%8D%AE%E7%BC%96%E7%A0%81)
    * [rocksdb禁写优化设计](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/store%E5%86%85%E9%83%A8%E8%AE%BE%E8%AE%A1/rocksdb%E7%A6%81%E5%86%99%E4%BC%98%E5%8C%96%E8%AE%BE%E8%AE%A1)
    * [脑裂问题分析解决](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/store%E5%86%85%E9%83%A8%E8%AE%BE%E8%AE%A1/%E8%84%91%E8%A3%82%E9%97%AE%E9%A2%98%E5%88%86%E6%9E%90%E8%A7%A3%E5%86%B3)
    * [BaikalDB计算存储分离设计](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/store%E5%86%85%E9%83%A8%E8%AE%BE%E8%AE%A1/BaikalDB%E8%AE%A1%E7%AE%97%E5%AD%98%E5%82%A8%E5%88%86%E7%A6%BB%E8%AE%BE%E8%AE%A1)
  * 存算分离
    * [存算分离设计](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%AD%98%E7%AE%97%E5%88%86%E7%A6%BB/%E5%AD%98%E7%AE%97%E5%88%86%E7%A6%BB%E8%AE%BE%E8%AE%A1)
  * 分布式事务（详设）
    * [分布式事务实现新版](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%86%E5%B8%83%E5%BC%8F%E4%BA%8B%E5%8A%A1/%E5%88%86%E5%B8%83%E5%BC%8F%E4%BA%8B%E5%8A%A1%E5%AE%9E%E7%8E%B0%E6%96%B0%E7%89%88)
    * [分布式事务实现初版](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%86%E5%B8%83%E5%BC%8F%E4%BA%8B%E5%8A%A1/%E5%88%86%E5%B8%83%E5%BC%8F%E4%BA%8B%E5%8A%A1%E5%AE%9E%E7%8E%B0%E5%88%9D%E7%89%88)
    * [分布式事务模型优化](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%86%E5%B8%83%E5%BC%8F%E4%BA%8B%E5%8A%A1/%E5%88%86%E5%B8%83%E5%BC%8F%E4%BA%8B%E5%8A%A1%E6%A8%A1%E5%9E%8B%E4%BC%98%E5%8C%96)
    * [分布式事务问题总结](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%86%E5%B8%83%E5%BC%8F%E4%BA%8B%E5%8A%A1/%E5%88%86%E5%B8%83%E5%BC%8F%E4%BA%8B%E5%8A%A1%E9%97%AE%E9%A2%98%E6%80%BB%E7%BB%93)
    * [分布式事务问题处理](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%86%E5%B8%83%E5%BC%8F%E4%BA%8B%E5%8A%A1/%E5%88%86%E5%B8%83%E5%BC%8F%E4%BA%8B%E5%8A%A1%E9%97%AE%E9%A2%98%E5%A4%84%E7%90%86)
    * [分布式事务多语句局部回滚](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%86%E5%B8%83%E5%BC%8F%E4%BA%8B%E5%8A%A1/%E5%88%86%E5%B8%83%E5%BC%8F%E4%BA%8B%E5%8A%A1%E5%A4%9A%E8%AF%AD%E5%8F%A5%E5%B1%80%E9%83%A8%E5%9B%9E%E6%BB%9A%E5%AE%9E%E7%8E%B0)
    * [分布式事务与raft的false_negative](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%86%E5%B8%83%E5%BC%8F%E4%BA%8B%E5%8A%A1/%E5%88%86%E5%B8%83%E5%BC%8F%E4%BA%8B%E5%8A%A1%E4%B8%8Eraft%E7%9A%84false_negative)
    * [KV模式](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%86%E5%B8%83%E5%BC%8F%E4%BA%8B%E5%8A%A1/KV%E6%A8%A1%E5%BC%8F)
    * [状态机并行apply](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%86%E5%B8%83%E5%BC%8F%E4%BA%8B%E5%8A%A1/%E7%8A%B6%E6%80%81%E6%9C%BA%E5%B9%B6%E8%A1%8Capply)
    * [事务单dml复制给follower执行](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%86%E5%B8%83%E5%BC%8F%E4%BA%8B%E5%8A%A1/%E4%BA%8B%E5%8A%A1%E5%8D%95dml%E5%B0%B1%E5%A4%8D%E5%88%B6%E7%BB%99follower%E6%89%A7%E8%A1%8C)
    * [事务非事务混用问题](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%86%E5%B8%83%E5%BC%8F%E4%BA%8B%E5%8A%A1/%E4%BA%8B%E5%8A%A1%E9%9D%9E%E4%BA%8B%E5%8A%A1%E6%B7%B7%E7%94%A8%E9%97%AE%E9%A2%98)
  * 列存引擎
    * [BaikalDB列存引擎概要设计](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/BaikalDB%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E%E6%A6%82%E8%A6%81%E8%AE%BE%E8%AE%A1)
    * [BaikalDB列存引擎详细设计](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/BaikalDB%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E%E8%AF%A6%E7%BB%86%E8%AE%BE%E8%AE%A1)
    * [列存读流程详细设计](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/%E5%88%97%E5%AD%98%E8%AF%BB%E6%B5%81%E7%A8%8B%E8%AF%A6%E7%BB%86%E8%AE%BE%E8%AE%A1)
    * [列存写流程详设](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/%E5%88%97%E5%AD%98%E5%86%99%E6%B5%81%E7%A8%8B%E8%AF%A6%E8%AE%BE)
    * [arrow读取parquet实现page级过滤](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%88%97%E5%AD%98%E5%BC%95%E6%93%8E/arrow_%E8%AF%BB%E5%8F%96_parquet_%E5%AE%9E%E7%8E%B0page%E7%BA%A7%E8%BF%87%E6%BB%A4)
  * 索引设计
    * [全局二级索引设计文档](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E7%B4%A2%E5%BC%95%E8%AE%BE%E8%AE%A1/%E5%85%A8%E5%B1%80%E4%BA%8C%E7%BA%A7%E7%B4%A2%E5%BC%95%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3)
    * [代价优化一期设计](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E7%B4%A2%E5%BC%95%E8%AE%BE%E8%AE%A1/%E4%BB%A3%E4%BB%B7%E4%BC%98%E5%8C%96%E4%B8%80%E6%9C%9F%E8%AE%BE%E8%AE%A1)
    * [倒排索引](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E7%B4%A2%E5%BC%95%E8%AE%BE%E8%AE%A1/%E5%80%92%E6%8E%92%E7%B4%A2%E5%BC%95)
  * 向量索引（详设）
    * [向量索引设计](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%90%91%E9%87%8F%E7%B4%A2%E5%BC%95/%E5%90%91%E9%87%8F%E7%B4%A2%E5%BC%95%E8%AE%BE%E8%AE%A1)
    * [FLOAT_VECTOR类型](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%90%91%E9%87%8F%E7%B4%A2%E5%BC%95/FLOAT_VECTOR%E7%B1%BB%E5%9E%8B)
    * [向量索引支持前过滤](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%90%91%E9%87%8F%E7%B4%A2%E5%BC%95/%E5%90%91%E9%87%8F%E7%B4%A2%E5%BC%95%E6%94%AF%E6%8C%81%E5%89%8D%E8%BF%87%E6%BB%A4)
    * [向量索引支持User前过滤](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%90%91%E9%87%8F%E7%B4%A2%E5%BC%95/%E5%90%91%E9%87%8F%E7%B4%A2%E5%BC%95%E6%94%AF%E6%8C%81User%E5%89%8D%E8%BF%87%E6%BB%A4)
    * [支持需要train的faiss向量类型](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%90%91%E9%87%8F%E7%B4%A2%E5%BC%95/BaikalDB%E6%94%AF%E6%8C%81%E9%9C%80%E8%A6%81train%E7%9A%84faiss%E5%90%91%E9%87%8F%E7%B1%BB%E5%9E%8B)
  * 执行引擎
    * [执行计划缓存](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E6%89%A7%E8%A1%8C%E5%BC%95%E6%93%8E/%E6%89%A7%E8%A1%8C%E8%AE%A1%E5%88%92%E7%BC%93%E5%AD%98)
    * [窗口函数](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E6%89%A7%E8%A1%8C%E5%BC%95%E6%93%8E/%E7%AA%97%E5%8F%A3%E5%87%BD%E6%95%B0)
    * [支持视图](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E6%89%A7%E8%A1%8C%E5%BC%95%E6%93%8E/%E6%94%AF%E6%8C%81%E8%A7%86%E5%9B%BE)
    * [支持物化视图](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E6%89%A7%E8%A1%8C%E5%BC%95%E6%93%8E/%E6%94%AF%E6%8C%81%E7%89%A9%E5%8C%96%E8%A7%86%E5%9B%BE)
    * [支持count_sum_distinct](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E6%89%A7%E8%A1%8C%E5%BC%95%E6%93%8E/%E6%94%AF%E6%8C%81count_sum_distinct)
    * [DBLink_MySQL](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E6%89%A7%E8%A1%8C%E5%BC%95%E6%93%8E/DBLink/DBLink_MySQL)
    * [BaikalDB支持多Meta](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E6%89%A7%E8%A1%8C%E5%BC%95%E6%93%8E/DBLink/BaikalDB%E6%94%AF%E6%8C%81%E5%A4%9AMeta)
    * [BaikalDB支持查询离线文件](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E6%89%A7%E8%A1%8C%E5%BC%95%E6%93%8E/DBLink/BaikalDB%E6%94%AF%E6%8C%81%E6%9F%A5%E8%AF%A2%E7%A6%BB%E7%BA%BF%E6%96%87%E4%BB%B6)
  * MPP
    * [MPP总体架构详设](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84/MPP%E6%80%BB%E4%BD%93%E6%9E%B6%E6%9E%84%E8%AF%A6%E8%AE%BE)
    * [MPP_Exchange算子详设](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/Tidb_StarRocks_MPP%E6%9E%B6%E6%9E%84/MPP_Exchange%E7%AE%97%E5%AD%90%E8%AF%A6%E8%AE%BE)
    * [MPP一期业务应用场景](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E4%B8%80%E6%9C%9F%E4%B8%9A%E5%8A%A1%E5%BA%94%E7%94%A8%E5%9C%BA%E6%99%AF)
    * [MergeSort_SortMergeJoin](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MergeSort_SortMergeJoin)
    * [单机向量化](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/%E5%8D%95%E6%9C%BA%E5%90%91%E9%87%8F%E5%8C%96)
    * [自适应MPP_and_batchrpc改造](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/%E8%87%AA%E9%80%82%E5%BA%94MPP_and_batchrpc%E6%94%B9%E9%80%A0)
    * [支持算子汇总](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/%E6%94%AF%E6%8C%81%E7%AE%97%E5%AD%90%E6%B1%87%E6%80%BB)
    * [向量化线上推广效果](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/%E5%90%91%E9%87%8F%E5%8C%96%E7%BA%BF%E4%B8%8A%E6%8E%A8%E5%B9%BF%E6%95%88%E6%9E%9C)
  * 资源限制
    * [BaikalStore流控设计qos](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E8%B5%84%E6%BA%90%E9%99%90%E5%88%B6/BaikalStore%E6%B5%81%E6%8E%A7%E8%AE%BE%E8%AE%A1qos)
    * [内存使用控制](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E8%B5%84%E6%BA%90%E9%99%90%E5%88%B6/%E5%86%85%E5%AD%98%E4%BD%BF%E7%94%A8%E6%8E%A7%E5%88%B6)
    * [store并发控制限流](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E8%B5%84%E6%BA%90%E9%99%90%E5%88%B6/store%E5%B9%B6%E5%8F%91%E6%8E%A7%E5%88%B6%E9%99%90%E6%B5%81)
    * [动态超时机制](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E8%B5%84%E6%BA%90%E9%99%90%E5%88%B6/%E5%8A%A8%E6%80%81%E8%B6%85%E6%97%B6%E6%9C%BA%E5%88%B6)
    * [leader调度与均衡方案](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E8%B5%84%E6%BA%90%E9%99%90%E5%88%B6/leader%E8%B0%83%E5%BA%A6%E4%B8%8E%E5%9D%87%E8%A1%A1%E6%96%B9%E6%A1%88)
    * [旁路探测设计](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E8%B5%84%E6%BA%90%E9%99%90%E5%88%B6/%E6%97%81%E8%B7%AF%E6%8E%A2%E6%B5%8B%E8%AE%BE%E8%AE%A1)
    * [RuntimeState性能优化](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E8%B5%84%E6%BA%90%E9%99%90%E5%88%B6/RuntimeState%E6%80%A7%E8%83%BD%E4%BC%98%E5%8C%96)
    * [限制单store上region并发数](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E8%B5%84%E6%BA%90%E9%99%90%E5%88%B6/%E9%99%90%E5%88%B6%E5%8D%95store%E4%B8%8Aregion%E5%B9%B6%E5%8F%91%E6%95%B0)
    * [限制非bool型表达式参与查询](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E8%B5%84%E6%BA%90%E9%99%90%E5%88%B6/%E9%99%90%E5%88%B6%E9%9D%9Ebool%E5%9E%8B%E8%A1%A8%E8%BE%BE%E5%BC%8F%E5%8F%82%E4%B8%8E%E6%9F%A5%E8%AF%A2)
  * [子查询设计文档](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%AD%90%E6%9F%A5%E8%AF%A2%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3)
    * [谓词下推及join_node实现](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%AD%90%E6%9F%A5%E8%AF%A2%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3/%E8%B0%93%E8%AF%8D%E4%B8%8B%E6%8E%A8%E5%8F%8Ajoin_node%E5%AE%9E%E7%8E%B0)
    * [条件下推子查询及子查询打平](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%AD%90%E6%9F%A5%E8%AF%A2%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3/%E6%9D%A1%E4%BB%B6%E4%B8%8B%E6%8E%A8%E5%AD%90%E6%9F%A5%E8%AF%A2%E5%8F%8A%E5%AD%90%E6%9F%A5%E8%AF%A2%E6%89%93%E5%B9%B3)
    * [聚合下推](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%AD%90%E6%9F%A5%E8%AF%A2%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3/%E8%81%9A%E5%90%88%E4%B8%8B%E6%8E%A8)
    * [无效列裁剪](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%AD%90%E6%9F%A5%E8%AF%A2%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3/%E6%97%A0%E6%95%88%E5%88%97%E8%A3%81%E5%89%AA)
    * [union语句概要设计](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%AD%90%E6%9F%A5%E8%AF%A2%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3/union%E8%AF%AD%E5%8F%A5%E6%A6%82%E8%A6%81%E8%AE%BE%E8%AE%A1)
    * [insert_into_select语句](https://github.com/baidu/BaikalDB/wiki/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%AD%90%E6%9F%A5%E8%AF%A2%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3/insert_into_xxx_select_xxx%E8%AF%AD%E5%8F%A5)

## Perfomance
* [性能测试](https://github.com/baidu/BaikalDB/wiki/Sysbench)

## User Case
* [同程艺龙](https://github.com/baidu/BaikalDB/wiki/ly.com-Practice-Based-on-BaikalDB)

## Communication
* [Submit an issue](https://github.com/baidu/BaikalDB/issues/new)
* [Open a pull request](https://github.com/baidu/BaikalDB/compare)

## Information
* [Change Log](https://github.com/baidu/BaikalDB/wiki/Change-Log)







