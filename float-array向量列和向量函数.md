
# float array向量列
**好处：**

* 使用float array列类型存储向量，可以减少80%的存储开销



**使用：**

```sql
CREATE TABLE `test_vec_arr` (
  `id` int(11) NOT NULL AUTO_INCREMENT ,
  `vec` ARRAY<FLOAT> NOT NULL DEFAULT '[]' ,  // 向量列
  `word` VARCHAR(1024),
  `__weight` float NULL ,
 PRIMARY KEY (`id`) COMMENT '{"index_state":"IS_PUBLIC", "hint_status":"IHS_NORMAL"}',
 VECTOR KEY `idx`(`vec`) COMMENT '{"index_state":"IS_PUBLIC", "vector_description":"HNSW32", "dimension":128, "nprobe":100, "metric_type":"METRIC_L2", "efsearch":16, "efconstruction":40, "hint_status":"IHS_NORMAL"}'
); 

写入：
- 用法1（老用法）： 
    insert into test_vec_arr values(1,'16.88888,52.00, ... ,6.00', 'paper');
- 用法2（标准array列语法）： 
    insert into test_vec_arr values(1,[16.88888,52.00 ... 6.00], 'paper');

查询：
- 用法1（老用法）：
    select id from test_vec_str where match(vec) against ('16.000000, ... ,8.000000' in vector mode) order by __weight asc limit 10;
- 用法2（标准array列语法）：
    select id from test_vec_str where match(vec) against ([16.000000, ... ,8.000000] in vector mode) order by __weight asc limit 10;
```


# 向量函数
|函数名|使用示例|用法|范围|相似度判断|
|-|-|-|-|-|
|**l2_distance**|select l2_distance(vec1,vec2) as dis from table where xxxorder by dis **desc**;|计算 平方欧几里得（L2）距离|[0, +∞)|越小越相似|
|**inner_product**|select inner_product(vec1,vec2) as dis from table where xxxorder by dis **asc**;|计算 内积 x · y = Σ(x_i × y_i) = x₁y₁ + x₂y₂ + ... + xₐyₐ|(-∞, +∞)|越大越相似|
|**cosine_similarity**|select cosine_similarity(vec1,vec2) as dis from table where xxxorder by dis **asc**;|计算 余弦相似度即：归一化的内积(x·y)/(|x||y|)|[-1, 1]|越大越相似|



示例：

```sql
select id，cosine_similarity(vec, [1,2,3 ..., 284]) as distance, word 
from test_vec_str 
where userid=100 and type=200 
order by distance asc
```


需要注意：

- 不同的函数，order by asc/desc排序必须写对！

 

什么时候适合用向量函数？

- 表数据量大，标量过滤后数据量小，直接使用标量过滤后，再计算相似度排序返回，不使用向量索引。

