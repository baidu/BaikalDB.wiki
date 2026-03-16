# KV模式

一、问题简述

目前baikaldb按照DML语句复制raft log，update语句存在如下问题：

三个事务并发：
事务1 ，update test_api set open_api = '/test/openapi', update_time = '2021-08-16 18:48:01' where ucid = 1 and app_id in ( 5 ) and open_api = '' 并且commit
事务2，并发update test_api set open_api = '', update_time = '2021-08-16 18:48:17' where ucid = 1 and app_id in ( 5 ) and open_api != '' 并且在事务1commit后执行了这个，能执行成功
事务3，并发update test_api set open_api = '', update_time = '2021-08-16 18:48:17' where ucid = 1 and app_id in ( 5 ) and open_api != ''，在事务1commit前执行，没有影响任何行，因此不加锁，可以提交状态机

并发可能导致这时候状态机里顺序是事务3，事务2；follower执行事务3再事务2等锁导致状态机卡住。

## 二、事务执行流程

### dml模式

![图片](resources/KV模式_image_001.png)

### kv模式

![图片](resources/KV模式_image_002.png)

BaikalDB计算存储分离设计

## 三、实现

非事务：leader状态机外，执行并复制出kv数据，状态机内commit；follower直接kv写入

事务：leader状态机外，执行并复制出kv数据，状态机内noop，follower直接kv写入

要点：

1. begin处理

2. 多语句save_point机制

