

# 1.支持函数
|函数|说明|
|-|-|
|tdigest_build(v1，v2,...)|将多个采样值构建为一个tdigest，e.g:insert into t1(sql_signature, cost_time, log_time) values('1606179191', '2020111907',tdigest_build(222,233,111));|
|tdigest_add(percentile_data, v1, v2, ...)|将多个采样值添加到一个tdigest，e.g:update t1 set percentile_data =tdigest_add(percentile_data, 292,227) where sql_signature='1606179191' and log_time ='2020111907';|
|tdigest_merge(percentile_data1, percentile_data2)|将多个tdigest合并到一个tdigest，percentile_add很多数据的时候可以使用这个代替，预计算减少传输数据量，e.g:update t1 set percentile_data =tdigest_merge(percentile_data,tdigest_build(222,233,111)) where sql_signature='1606179191' and log_time ='2020111907';|
|tdigest_total_sum(percentile_data)|返回tdigest存储全部数据的和select tdigest_total_sum(percentile_data) from t1;|
|tdigest_total_count(percentile_data)|返回tdigest存储全部数据的数量:select tdigest_total_count(percentile_data) from t1;返回平均值:select tdigest_total_sum(percentile_data)/tdigest_total_count(percentile_data) from t1;|
|tdigest_percentile(percentile_data, percentile)|指定特定百分位percentile返回结果，e.g:SELECT sql_signature,tdigest_percentile(percentile_data, 0.95) FROM t1 where log_time = '2020111907' GROUP BY sql_signature;|
|tdigest_location(percentile_data, v)|指定特定值v返回结果百分位，e.g:SELECT sql_signature,tdigest_location(percentile_data, 233) FROM t1 where log_time = '2020111907' GROUP BY sql_signature;|
|tdigest_build_agg(v)|将列v进行聚合构建为一个tdigest，e.g:SELECT sql_signature,tdigest_percentile (tdigest_build_agg(cost_time), 0.95) FROM t1 where log_time between '2020111907' and '2020111909' GROUP BY sql_signature;|
|tdigest_agg(percentile_data)|多个percentile_data聚合指定特定百分位percentile，e.g:SELECT sql_signature,tdigest_percentile(tdigest_agg(percentile_data), 0.95) FROM t1where log_time between '2020111907' and '2020111909' GROUP BY sql_signature;|

# 2.用法
以统计sql耗时百分位为例，支持两种方式：

1.第一种，直接将要评估的值写入，如表percentile_test1

```sql
CREATE TABLE `percentile_test1` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `sql_signature` varchar(1024) NOT NULL,
  `cost_time` bigint(20) NOT NULL,
  `api` varchar(1024) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=Rocksdb DEFAULT CHARSET=utf8 AVG_ROW_LENGTH=200 COMMENT='{"resource_tag":"e0", "replica_num":3,
"region_split_lines":524288, "namespace":"FENGCHAO"}';

#写入
insert into percentile_test1(sql_signature, cost_time, api) values('16061791916239009580', 222, 'put1');
insert into percentile_test1(sql_signature, cost_time, api) values('16061791916239009580', 232, 'put2');
insert into percentile_test1(sql_signature, cost_time, api) values('3347083287162214740', 324, 'put1');
insert into percentile_test1(sql_signature, cost_time, api) values('3347083287162214740', 324, 'put2');
...

#聚合查询95分位值
SELECT sql_signature, tdigest_percentile(tdigest_build_agg(cost_time), 0.95) FROM percentile_test1 where api='put2' GROUP BY sql_signature;
```
2.第二种，使用tdigest_build函数预处理多个数值，tdigest_add添加数值的方式写入baikaldb，查询时聚合该字段，如表percentile_test2，这种方式节省存储空间

```sql
CREATE TABLE `percentile_test2` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `sql_signature` varchar(1024) NOT NULL,
  `api` varchar(100) NOT NULL,
  `percentile_data` TDIGEST NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=Rocksdb DEFAULT CHARSET=utf8 AVG_ROW_LENGTH=200 COMMENT='{"resource_tag":"e0", "replica_num":3, 
"region_split_lines":524288, "namespace":"FENGCHAO"}';

#以2020-11-19早上7点的数据为例
#写入
insert into percentile_test2(sql_signature, api, percentile_data) values('16061791916239009580', 'put1', tdigest_build(222,333,233,111));
insert into percentile_test2(sql_signature, api, percentile_data) values('3347083287162214740', 'put2', tdigest_build(222,333,233,111));
...

#更新
update percentile_test2 set percentile_data = tdigest_add(percentile_data, 292,227) where sql_signature='16061791916239009580' and api ='put1';
update percentile_test2 set percentile_data = tdigest_add(percentile_data, 292,666) where sql_signature='3347083287162214740' and api ='put2';

#查询95分位值
SELECT sql_signature, tdigest_percentile(percentile_data, 0.95) FROM percentile_test2 where api = 'put1' GROUP BY sql_signature;

#多个区间agg
SELECT sql_signature, tdigest_percentile(tdigest_agg(percentile_data), 0.95) FROM percentile_test2 where api='put2' GROUP BY sql_signature;
```
参考资料：

[TDigest 算法原理](https://blog.bcmeng.com/post/tdigest.html)