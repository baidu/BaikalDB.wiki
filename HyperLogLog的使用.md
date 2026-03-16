
# HyperLogLog是什么
HyperLogLog是一种基数统计方法，简单来说就是利用少量内存，可以估算统计出大量（2^64）不重复是基数元素个数。HyperLogLog是估计基数的算法，所以会有一定误差。

* 误差说明：基数估计的结果是一个带有 0.81% 标准错误（standard error）的近似值

## HyperLoglog与bitmaps
同样是用于计算，HyperLoglog 在适用场景方面与 Bitmaps 方面有什么不同呢，Bitmaps 更适合用于验证的大数据，比如签到，记录某用户是不是当天进行了签到，签到了多少天的时候。也就是说，你不光需要记录数据，还需要对数据进行验证的时候使用 Bitmaps。

HyperLoglog 则用于只记录的时候，比如访问的 uv 统计。

# HyperLogLog在baikaldb中如何使用
1. 引入了HLL类型（把HLL类型当做一个容器使用），用户可以直接存储不同粒度的HLL，可以用来聚合出不同维度的HLL。
2. 支持hll_add，hll_merge，hll_estimate函数。
3. 支持hll_add_agg，hll_merge_agg聚合函数。

|函数|返回类型|描述|
|-|-|-|
|hll_add|HLL|hll_add(hll, item1,item2...)，给原HLL加n个元素，返回新的HLL。hll为NULL时会初始化一个hll并加入n个item|
|hll_estimate|INT64|hll_estimate(hll),对hll求估算值。~~特殊的，select 返回一个HLL类型没有意义，因此会自动进行一次hll_estimate来返回估算值~~。hll为NULL时返回0。|
|hll_merge|HLL|hll_merge(hll1，hll2，hll3...)，n个hll合并成一个hll，返回合并后的HLL。hll均为NULL时会初始化一个hll|
|hll_init|HLL|hll_init(item1,item2,...)，返回一个包括item1，item2，...的hll，hll_add(null, 12345,12346...)的简化形式|

|hll_add_agg|HLL|对普通元素进行HLL估算，可以视为低消耗版本的count distinct|
|-|-|-|
|hll_merge_agg|HLL|对表格中存储的HLL类型进行聚合，比如存储着小时级的HLL，可以聚合出天级别的HLL|


举例：

```sql
CREATE TABLE `t1` (
  `id` int(10) NOT NULL ,
  `date` DATE NOT NULL ,
   `hour` int(10) NOT NULL,
    `uv1` HLL,
    `uv2` HLL,
   PRIMARY KEY (`id`)
) ENGINE=Rocksdb DEFAULT CHARSET=utf8 AVG_ROW_LENGTH=20 COMMENT='{"resource_tag":"e0", "replica_num":3, "namespace":"FENGCHAO"}'
```

表T1中字段有：date DATE，hour HOUR，uv HLL

初始化一行：insert into  t (id,date, hour) values (1,'2018-06-10', 0);

更新数据：update t set uv=hll_add(uv, 12345,12346...) where date='2018-06-10' and hour=0;

上面两个sql可以结合成一个，方便一些但是性能会变差：

insert into  t1 (id, date, hour,uv) values (1, '2018-06-10', 0, hll_add(null, 12345,12346...) ) on duplicate key update uv=hll_add(uv, 12345,12346...);

or

insert into  t1 (id, date, hour,uv) values (1, '2018-06-10', 0, hll_init(12345,12346...) ) on duplicate key update uv=hll_add(uv, 12345,12346...);

or

insert into  t1 (id, date, hour,uv1,uv2) values (1, '2018-06-10', 0, hll_init(12345,12346...), hll_init(123,456) ) on duplicate key update uv1=hll_merge(uv1, values(uv1)) , uv2=hll_merge(uv2, values(uv2)) ;


查询每小时的uv值：select hll_estimate(uv) from t where date='2018-06-10';

查询一整天的uv值：select hll_estimate(hll_merge_agg(uv)) from t where date='2018-06-10';




hll_add_agg可以用来代替count distinct做估算，使用更少内存，也有更好的性能，例如：select count(distinct userid) from xxx; => select hll_estimate(hll_add_agg(userid))  from xxx;


