
使用向量表，不要使用事务！全局索引！binlog！

# 功能介绍
```sql
// 场景:
// 假设在vec字段上建立向量索引，可以使用下面的SQL语句获取Userid=630152下，和向量'a b c'最匹配的10条记录
SELECT userid, vec, __weight
FROM tbl
WHERE MATCH (vec) AGAINST ('a b c' in vector mode) AND Userid = 630152
ORDER BY __weight desc
LIMIT 10; 
```
* 对于上述场景
    * 如果在vec字段上建立普通向量索引，则会先召回与向量'a b c'最匹配的10个向量（*非扩召回场景*），再从10个向量中过滤出Userid=630152的记录，最终返回结果可能小于10条记录，会出现漏召回的问题；（*先匹配最近邻向量，后过滤Userid*）
    * 如果在vec字段上建立Userid前缀过滤索引，则在Baikaldb内部会直接从Userid=630152的记录中选出与向量'a b c'最匹配的10个向量，并将这10个向量返回，解决了普通向量索引的漏召回问题；（*先过滤Userid，后匹配最近邻向量*）

* Userid前缀过滤向量索引，是Baikaldb独有的能力，具有如下优点:
    * 单Userid下向量数据的准确召回，特别是小户（*每个账户下数据量较小的场景*）下，Baikaldb也能够准确且高效地召回；
    * 每个Userid维护单独的一个向量索引，单个向量索引维护数据更少，匹配准确度可能更高；

* Userid前缀过滤向量索引，常见使用场景:
    * 广告投放场景：每个账户维护独自的物料向量数据；
    * 电商商家智能问答场景：每个商家维护独自的问答向量数据；


# 建表
```sql
// UserId前过滤
CREATE TABLE `t_vec` (
  `userid` int(11) unsigned NOT NULL ,
  `id` int(10) NOT NULL ,
  `vec` varchar(1024) NOT NULL , //向量，使用逗号分割字符串表示，0.16,0.32,0.002。。。
  `__weight` float NULL , // 每次请求返回距离
  `id2` int(10) NOT NULL ,
 PRIMARY KEY (`userid`, `id`, `id2`) COMMENT '{"index_state":"IS_PUBLIC", "hint_status":"IHS_NORMAL"}',
 VECTOR KEY `idx_userid_vec`(`userid`,`vec`)  COMMENT '{"vector_description":"HNSW32", "dimension":16, "nprobe":5, "metric_type":"METRIC_L2"}'
) 
PARTITION BY RANGE(id2)   // 目前partition字段必须包含在主键里
(
    PARTITION p1 VALUES [1, 2),
    PARTITION p2 VALUES [2, 3),
    PARTITION p3 VALUES [3, 4)
);
```
* Userid前缀向量索引只能是**两个字段，第一个字段和主键的第一个字段需要一致，且为整型**；（*第一个字段名可任意命名，不限定于userid*）
    * 可以参考上述建表语句中的「VECTOR KEY `idx_userid_vec`(`userid`,`vec`) 」

* COMMENT中的向量参数配置同普通索引，可参考: [向量索引使用（向量数据库）](https://ku.baidu-int.com/knowledge/HFVrC7hq1Q/gv0WKdV3ZF/60incnF1Zd/KWQZKz2yTY4BsO?t=mention&mt=doc&dt=doc)

# 查询
* select * from table partition(p0) where **Userid = 10 **and match(vector_field) against ('0.1,0.2,0.3...' in vector mode) order by __weight desc limit 10;
    * Userid只能采用等值过滤，不支持in、<、>、>=、<=等过滤条件；


# 插入
与普通向量索引一致，向量使用逗号分割字符串表示，分割出的数量必须与dimension相等

* insert into table (id, name, vec) values (1, 'abc', '0.163,0.182,...');
    * Flat：不需要train，直接按行插入
    * IVFxPQy（任意IVF+其他）：引入Flat层，1000行批量插入，新增超过20000（阈值），则train+add index
    * HNSWx：支持批量add，引入Flat层，1000行批量插入


# 删除
与普通向量索引一致

* delete from table where id=3;

# 更新
与普通向量索引一致

* update table set name='xxx' where id=3; 更新非向量字段，不改变向量索引
* update table set vector_field='0.3,0.4,...' where id=3; 更新向量字段，会转化未删除索引/插入索引两个步骤