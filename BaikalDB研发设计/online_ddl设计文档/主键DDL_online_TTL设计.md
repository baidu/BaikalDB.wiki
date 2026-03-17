# 主键DDL & online TTL设计

## 

## 背景

BaikalDB目前不支持修改主键，不支持非TTL表在线转TTL表

## 兼容全局二级索引DDL方案设计

修改主键和online TTL都需要读取历史数据重新编码写入新数据，此过程类似全局二级索引DDL流程，但是也有很多不相似的地方

### 与全局二级索引DDL不同之处

全局二级索引DDL主键DDL/online TTLschema和局部索引无差别需要独立的一套schema，两张独立的表数据一致性（写事务）已有完整的增删改查事务实现需要保证两个表写入一致，暂无可行性方案批量执行过程读写使用一套schemaschema独立，读取之后需要转换编码写入，store写入需要同时写主键和索引任务状态机IS_NODE.....→ ... IS_WRITE_LOCAL→ IS_PUBLIC索引状态流转不能使用索引状态流转，需要单独的一套状态控制流程

### 数据一致性方案

主键DDL涉及两套不同的schema，全局二级索引事务无法直接适用

简述缺点方案一修改现有事务逻辑兼容主键DDL增删改查都要改动，改动太大没必要方案二双写WRITE_LOCAL状态存量数据正在复制，数据不全，执行计划执行结果不一定对，数据不一致问题更难维护方案三采用binlog方式binlog需要全局归并排序，单db直接复制数据也会有数据不一致问题

### 总结

- 主键DDL和online TTL采样全局二级索引方式改动量较大

## online TTL修改底层编码方案

### TTL（Time To Live）KV编码

baikalDB底层数据最终会映射成KV，TTL Timestamp在value前，定期扫描数据获取Timestamp将过期数据删除

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/online_ddl%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3/resources/%E4%B8%BB%E9%94%AEDDL_online_TTL%E8%AE%BE%E8%AE%A1_image_001.png)

### 方案

1、通过meta下发当前Timestamp，存量数据回收时使用，不改变存量数据编码
2、增量数据写入时使用新的编码方式，前缀存入magic（0xABCD1234），回收时判断前缀解析出Timestamp

3、新增另一种ttl模式，该模式下读取value需要通过前缀几个字节来判断value的编码格式

4、等存量数据全部变成magic前缀时：a、可以保留该编码，维护两种ttl编码；b、通过扫描线程再刷回原来ttl编码；c、ttl表较少，可以刷成magic前缀格式，只保留一种ttl编码

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/online_ddl%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3/resources/%E4%B8%BB%E9%94%AEDDL_online_TTL%E8%AE%BE%E8%AE%A1_image_002.png)

### 优缺点

缺点：当前kv已经存在普通编码和TTL编码，需要增加另一种编码方式，或者多种编码相互转换

优点：不需要大量复制数据，online TTL可以秒加；不需要考虑上层增删改查逻辑，改动量小；不需要考虑数据一致性问题

### 风险

存量数据使用相同Timestamp可能会造成同一时间大量过期
过期时间打散：基准Timestamp + region_id % n * 86400(一天)

## online TTL测试

表类型case测试结果
普通表online TTL指令是否正确执行通过
存量和增量数据能否正确解码通过
增删改查正确性验证通过
非唯一索引region分裂通过
唯一索引region分裂通过
加非唯一索引通过
加唯一索引通过
row ttl通过
全局索引表增删改查正确性验证通过
全局二级索引分裂通过
全局唯一二级索引分裂通过
加全局二级索引TODO
加全局唯一二级索引TODO
row ttl通过

