
本页面由刘涛于2022/03/17迁移自wiki BaikalDB空间

## 1.Bitmap是什么？
baikaldb引入[Roaring Bitmap](https://github.com/RoaringBitmap/CRoaring/)来实现Bitmap类型，与hll一样用于大数据量的数据操作，只是Bitmap类型是精准的数据结构，可以精确的进行去重和用户行为分析。

## 2.baikaldb支持的操作
[Roaring Bitmap](https://github.com/RoaringBitmap/CRoaring/)支持uint32，对于uint64可以增加一个segment_id切分，

CREATE TABLE `tt` (
`id` int(10) NOT NULL,
`segment_id` bigint NOT NULL,
`bt1` BITMAP,
`bt2` BITMAP,
PRIMARY KEY (`id`)
) ENGINE = Rocksdb CHARSET = utf8 AVG_ROW_LENGTH = 500 COMMENT '{"resource_tag":"TT", "replica_num":3, "region_split_lines":209715, "namespace":"FENGCHAO"}'

### 直接存取要求
1. 可以通过sql直接从baikaldb中读取bitmap，读取的二进制是符合格式规范的。
2. 可以通过sql直接将符合规范的的二进制结果存入到bitmap。

### 2.1 内置计算函数说明
操作都不会改变原bitmap

|函数Syntax|功能|返回值类型|SQL举例|
|-|-|-|-|
|rb_build(v1,v2,...)|多个值构建一个bitmap|bitmap|insert into tt(id,segment_id, bt1,bt2) values(1, 1, rb_build(1,2,3,4,5), rb_build(2,3,4,5,6));update tt set bt1=rb_build(11,12,13) where id = 1;|
|rb_cardinality(bitmap)|返回bitmap的基数|int64|select rb_cardinality(bt1) from tt group by segment_id;|
|rb_and(bitmap1, bitmap2, ...)|多个bitmap求交集|bitmap|select rb_cardinality(rb_and(bt1, bt2)) from tt group by segment_id;|
|rb_or(bitmap1, bitmap2, ...)|多个bitmap求并集|bitmap|select rb_cardinality(rb_or(bt1, bt2)) from tt group by segment_id;|
|rb_xor(bitmap1, bitmap2, ...)|多个bitmap求异或|bitmap|select rb_cardinality(rb_xor(bt1, bt2)) from tt group by segment_id;|
|rb_andnot(bitmap1, bitmap2, ...)|多个bitmap求差集|bitmap|select rb_cardinality(rb_andnot(bt1, bt2)) from tt group by segment_id;|
|rb_empty(bitmap)|判断bitmap是否为空|bool|select rb_empty(bt1) from tt ;|
|rb_equals(bitmap1, bitmap2)|判断两个bitmap是否相等|bool|select rb_equals(bt1, bt2) from tt;|
|rb_intersect(bitmap1, bitmap2)|判断两个bitmap是否相交|bool|select rb_intersect(bt1, bt2) from tt;|
|rb_contains(bitmap, v1, v2, ...)|判断v1,v2,...是否包含在bitmap|bool|select rb_contains(bt1, 1, 2, 3) from tt;|
|rb_contains_range(bitmap, start, end)|判断[start, end)是否包含在bitmap|bool|select rb_contains_range(bt1, 1, 4) from tt;|
|rb_add(bitmap, v1, v2, ...)|bitmap添加元素v1,v2,...|bitmap|select rb_add(bt1, 11, 12, 13) from tt;update tt set bt1=rb_add(bt1, 11,12,13) where id = 1;|
|rb_add_range(bitmap, start, end)|bitmap添加元素[start,end)|bitmap|select rb_add_range(bt1, 11, 14) from tt;update tt set bt1=rb_add_range(bt1, 11, 13) where id = 1;|
|rb_remove(bitmap, v1, v2, ...)|bitmap删除元素v1,v2,...|bitmap|select rb_remove(bt1, 11, 12, 13) from tt;|
|rb_remove_range(bitmap, start, end)|bitmap删除元素[start,end)|bitmap|select rb_remove_range(bt1, 11, 12, 14) from tt;|
|rb_flip(bitmap, idx1, idx2, ...)|反转bitmap的idx1, idx2, ...对应的位|bitmap|select rb_flip(bt1, 11, 12, 13) from tt;|
|rb_flip_range(bitmap, start, end)|反转bitmap的[start,end)位|bitmap|select rb_flip_range(bt1, 11, 14) from tt;|
|rb_minimum(bitmap)|bitmap最小值|int32|select rb_minimum(bt1) from tt;|
|rb_maximum(bitmap)|bitmap最大值|int32|select rb_maximum(bt1) from tt;|
|rb_rank(bitmap, v)|返回bitmap中小于等于v的元素个数|int32|select rb_rank(bt1, 10) from tt;|
|rb_jaccard_index(bitmap1, bitmap2)|返回两个bitmap的Jaccard距离|double|select rb_jaccard_index(bt1,bt2) from tt;|

### 2.2 内置聚合函数说明
|函数|功能|返回值|举例|
|-|-|-|-|
|rb_or_agg(col)|聚合bitmap col列的并集|bitmap|select segment_id,rb_or_agg(bt1) from tt group by segment_id;|
|rb_and_agg(col)|聚合bitmap col列的交集|bitmap|select segment_id,rb_and_agg(bt1) from tt group by segment_id;|
|rb_xor_agg(col)|聚合bitmap col列的异或|bitmap|select segment_id,rb_xor_agg(bt1) from tt group by segment_id;|
|rb_build_agg(col)|聚合普通col列为bitmap|bitmap|select segment_id,rb_build_agg(id) from tt group by segment_id;|

## 3.用户案例
[bitmap需求](https://wiki2ku.baidu-int.com/pubapi/urlmap?id=1270874204)