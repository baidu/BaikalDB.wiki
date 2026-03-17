# FLOAT_VECTOR类型

## 一、BaikalDB FLOAT_VECTOR列

### 1、背景

当前baikaldb使用字符串存储原始向量列，比如：

```
-0.0197725538164,-0.105323433876,-0.00353408092633,0.0260413195938,...,0.0
```

线下测试 256纬向量平均占用 5268 bytes，1000w行 -> **52.68GB**

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%90%91%E9%87%8F%E7%B4%A2%E5%BC%95/resources/FLOAT_VECTOR%E7%B1%BB%E5%9E%8B_image_001.png)


现在向量数据库一般使用vector类型存储原始向量列，比如：Milvus、火山引擎viking db、baidu vec db等。

BaikalDB也可以优化成用FLOAT_VECTOR类型存储，一个float 4个字节，256纬度 = 4 * 256 = 1024字节，1000w行 -> **9.77 GB**（节省 **81%** 的空间，不考虑压缩率）

### 2、实现方案

是否需要直接实现通用的array类型？

目前向量数据库普遍支持通用array类型，如milvus：
- [https://milvus.io/docs/zh/array_data_type.md](https://milvus.io/docs/zh/array_data_type.md)
- [https://milvus.io/docs/zh/array-operators.md](https://milvus.io/docs/zh/array-operators.md)

部分mysql协议数据库也支持，如doris：https://doris.apache.org/zh-CN/docs/dev/sql-manual/basic-element/sql-data-types/semi-structured/ARRAY

阿里云analyticDB：[https://help.aliyun.com/zh/analyticdb/analyticdb-for-mysql/developer-reference/array](https://help.aliyun.com/zh/analyticdb/analyticdb-for-mysql/developer-reference/array)

#### 2.1 通用array类型

**使用**

```sql
CREATE TABLE `test_f2` (
  `id` int(11) NOT NULL AUTO_INCREMENT ,
  `item_list` array<varchar> NOT NULL,     // 普通array列
  `vec` array<float> NOT NULL ,            // 向量array列
  `__weight` float NULL ,
  PRIMARY KEY (`id`) COMMENT '{"index_state":"IS_PUBLIC", "hint_status":"IHS_NORMAL"}',
  VECTOR KEY `idx`(`vec`) COMMENT '{"index_state":"IS_PUBLIC", "vector_description":"HNSW32", "dimension":128, "nprobe":100, "metric_type":"METRIC_L2", "efsearch":16, "efconstruction":40}'
)
```

**限制：**

- 不支持array嵌套array
- agg, join key不支持array，不支持聚合函数等
- 加索引：只允许在float_array/double_array上加向量索引，其他不支持
- array长度不超过max_capacity, gflag：4096（like milvus）-- 不需要

**类型支持：**

- ARRAY\<T\> 表示由T类型组成的数组，T支持的类型有：BOOLEAN, BIGINT, UNSIGNED BIGINT, FLOAT, DOUBLE, VARCHAR（参考doris、analyticDB）

**写入：**

- 同时兼容现在向量写入没有[]的
- `INSERT INTO test_f2 VALUES (1, '[1,2,3]', '[-0.0197725538164,-0.105323433876,-0.00353408092633,0.0260413195938,...,0.0]');`

**查询：**

函数支持：参考milvus，analyticDB，可以先简单的：

```sql
-- 取值
element_at(array, pos)   -- 下标从1开始
-- 长度
length(array)
-- 包含
contain(array, value)
contain_any(array, [value list])
contain_all(array, [value list])
```

查询举例：

```sql
select id, length(item_list), element_at(item_list, 1)
    from test_flat
    where match(vec) against ('16.000000,52.000000,xxx,5.000000,8.000000' in vector mode)
        and contain_all(item_list, ["aaa", "bbb"])
    order by __weight asc
    limit 10;
```

**实现（改造点）：**

**sql parser**

**计算：** memrow、fieldinfo等结构，需要兼容array类型。

```cpp
struct ExprValue {
    pb::PrimitiveType type;        // add pb::Array各种类型
    union {
        bool bool_val;
        int8_t int8_val;
        ...
        uint64_t uint64_val;
        float float_val;
        double double_val;
        Roaring* bitmap;
        ArrayDataBase* array_ptr; // 指向各种类型的array值
    } _u;
    std::string str_val;
}
```

**向量化执行：** 使用arrow::list类型，函数只支持：list_value_length，其他的需要自己实现。

**传输和存储：** 编码成string，和tableKey一样的编码：

```
[length int32][value][...][value]
```

repeated？是否更好？

## Array类型实现

**类型：** 支持 BOOLEAN, BIGINT, FLOAT, DOUBLE, VARCHAR。支持unsigned，浮点数暂不支持设置精度。

**格式兼容：** 支持标准 `[1, 2, 3]`，兼容 `"1,2, 3"`

**存储编码：**

数值型：packed repeated pb：

```
[type][length][value1]...[valueN]
```

string: repeated pb（string不支持packed）：

```
[type][length][string1]  [type][length][string2]  ...
```

**NULL和default value：**

- array列表里有NULL：sql语法报错，即使用 `[1, null, 2]` 会报错。`"1, null, 2"` 会解析成`[1, 0, 2]`不报错。因为底层repeated没法区分单值null。
- 建表会对array列强制not null default '[]'，因为底层repeated没值，不能区分是 null or set = [] or 需要使用default value。

**计算执行：** 支持sort by array，group by array，join on array等，本质都cast_to_string进行编码key。

**索引：** 只有向量索引支持使用array，其他主键/局部/全局/全文/rollup索引等都不支持出现array列。

**表有array列，暂不支持向量化，后续有需要再实现。**

## 具体使用和部分测试SQL示例

### 1、建表

```sql
CREATE TABLE `t_array_type_default_test` (
  `id` int(11) NULL ,
  `arr_bigint` ARRAY<BIGINT> NOT NULL DEFAULT '[]' ,
  `arr_bigint_unsigned` ARRAY<BIGINT UNSIGNED> NOT NULL DEFAULT '[]' ,
  `arr_float` ARRAY<FLOAT> NOT NULL DEFAULT '[]' ,
  `arr_double` ARRAY<DOUBLE> NOT NULL DEFAULT '[]' ,
  `arr_varchar` ARRAY<VARCHAR(1024)> NOT NULL DEFAULT '[]' ,
  `arr_boolean` ARRAY<BOOLEAN> NOT NULL DEFAULT '[]' ,
  PRIMARY KEY (`id`) COMMENT '{"index_state":"IS_PUBLIC", "hint_status":"IHS_NORMAL"}'
);

CREATE TABLE `test_fa` (
  `id` int(11) NOT NULL AUTO_INCREMENT ,
  `vec` ARRAY<FLOAT> NOT NULL ,
  `__weight` float NULL ,
  `id2` int(11) NOT NULL ,
  PRIMARY KEY (`id`) COMMENT '{"index_state":"IS_PUBLIC", "hint_status":"IHS_NORMAL"}',
  VECTOR KEY `idx`(`vec`) COMMENT '{"index_state":"IS_PUBLIC", "vector_description":"HNSW32", "dimension":128, "nprobe":100, "metric_type":"METRIC_L2", "efsearch":16, "efconstruction":40, "hint_status":"IHS_NORMAL"}'
);
```

### 2、dml

```sql
INSERT INTO t_array_all_types VALUES (
  0,
  [TRUE, FALSE, true, false, 0, 1, 2],
  [1, 2, -128, 127],
  [100, 200, -32768, 32767],
  [1000, 2000, -2147483648, 2147483647],
  [10000000000, -9223372036854775808, 9223372036854775807],
  [1.5, -2.5, 3.14],
  [1.123456789, -2.987654321, 3.141592653589793],
  ['hello', 'world', '你好', '[', '\[', '\\[', ']', '\]', '\\]', "]", "\\]", "[", "\\["]
);

UPDATE t_array_all_types SET arr_varchar = ['found'] WHERE contain(arr_int, 1000);

DELETE FROM t_array_all_types WHERE contain_all(arr_varchar, ['batch1']);
```

### 3、select

```sql
-- filter：
SELECT * FROM t_array_all_types WHERE contain(arr_bigint, 10000000000);
SELECT id, element_at(arr_smallint, 1) FROM t_array_all_types WHERE contain_any(arr_smallint, [100, 999]);
SELECT id, length(arr_float) FROM t_array_all_types WHERE contain_all(arr_varchar, ['hello', 'world']);
select * from t_array_agg_test where arr_int in ([10, 11, 12],[7, 8, 9]);
select * from t_array_agg_test where (id,arr_int) in ((5,[10, 11, 12]),(3,[7, 8, 9]));

-- agg:
SELECT COUNT(DISTINCT arr_int) FROM t_array_agg_test;
select count(1), avg(length(arr_int)), arr_varchar from t_array_agg_test group by arr_varchar;

-- sort:
SELECT * FROM t_array_order_test ORDER BY arr_varchar;

-- join:
SELECT * FROM t_array_join_test1 t1 INNER JOIN t_array_join_test2 t2 ON t1.arr_int = t2.arr_int;

-- union:
SELECT arr_int FROM t_array_subquery_test WHERE id = 1
UNION
SELECT arr_int FROM t_array_subquery_test WHERE id = 2;

SELECT arr_int FROM t_array_subquery_test WHERE id = 1
UNION
SELECT [1.1, 2.2, 3.3];
```

### 4、子查询

```sql
-- in 子查询
SELECT * FROM t_array_subquery_test WHERE arr_int IN (SELECT arr_int FROM t_array_subquery_test WHERE value > 150);
```

### 5、向量插入

无论vec列是array还是varchar，都支持：

```sql
Replace into test_vec_str values(99995555,
  '16.88888,52.000000,32.000000,13.000000,2.000000,6.000000,34.000000,49.000000,45.000000,83.000000,6.000000,2.000000,26.000000,57.000000,14.000000,46.000000,19.000000,9.000000,4.000000,13.000000,53.000000,104.000000,33.000000,11.000000,25.000000,19.000000,30.000000,10.000000,7.000000,2.000000,8.000000,7.000000,25.000000,1.000000,2.000000,25.000000,24.000000,28.000000,61.000000,83.000000,41.000000,9.000000,14.000000,3.000000,7.000000,114.000000,114.000000,114.000000,114.000000,5.000000,5.000000,1.000000,5.000000,114.000000,73.000000,75.000000,106.000000,3.000000,5.000000,6.000000,6.000000,8.000000,15.000000,45.000000,2.000000,15.000000,7.000000,114.000000,103.000000,6.000000,5.000000,4.000000,9.000000,67.000000,47.000000,22.000000,32.000000,27.000000,41.000000,10.000000,114.000000,36.000000,43.000000,42.000000,23.000000,9.000000,7.000000,30.000000,114.000000,19.000000,7.000000,5.000000,6.000000,6.000000,21.000000,48.000000,2.000000,1.000000,0.000000,8.000000,114.000000,13.000000,0.000000,1.000000,53.000000,83.000000,14.000000,8.000000,16.000000,12.000000,16.000000,20.000000,27.000000,87.000000,45.000000,50.000000,15.000000,5.000000,5.000000,6.000000,32.000000,49.000000,21.000000,7.000000,5.000000,0.000000,5.000000,8.000000',
  0, 99995555
);

Replace into test_vec_str values(99995556,
  [16.7777,52.000000,32.000000,13.000000,2.000000,6.000000,34.000000,49.000000,45.000000,83.000000,6.000000,2.000000,26.000000,57.000000,14.000000,46.000000,19.000000,9.000000,4.000000,13.000000,53.000000,104.000000,33.000000,11.000000,25.000000,19.000000,30.000000,10.000000,7.000000,2.000000,8.000000,7.000000,25.000000,1.000000,2.000000,25.000000,24.000000,28.000000,61.000000,83.000000,41.000000,9.000000,14.000000,3.000000,7.000000,114.000000,114.000000,114.000000,114.000000,5.000000,5.000000,1.000000,5.000000,114.000000,73.000000,75.000000,106.000000,3.000000,5.000000,6.000000,6.000000,8.000000,15.000000,45.000000,2.000000,15.000000,7.000000,114.000000,103.000000,6.000000,5.000000,4.000000,9.000000,67.000000,47.000000,22.000000,32.000000,27.000000,41.000000,10.000000,114.000000,36.000000,43.000000,42.000000,23.000000,9.000000,7.000000,30.000000,114.000000,19.000000,7.000000,5.000000,6.000000,6.000000,21.000000,48.000000,2.000000,1.000000,0.000000,8.000000,114.000000,13.000000,0.000000,1.000000,53.000000,83.000000,14.000000,8.000000,16.000000,12.000000,16.000000,20.000000,27.000000,87.000000,45.000000,50.000000,15.000000,5.000000,5.000000,6.000000,32.000000,49.000000,21.000000,7.000000,5.000000,0.000000,5.000000,8.000000],
  0, 99995555
);
```

查询：无论vec列是array还是varchar，都支持：

```sql
select id from test_vec_str
where match(vec) against (
  '16.000000,52.000000,32.000000,13.000000,2.000000,6.000000,34.000000,49.000000,45.000000,83.000000,6.000000,2.000000,26.000000,57.000000,14.000000,46.000000,19.000000,9.000000,4.000000,13.000000,53.000000,104.000000,33.000000,11.000000,25.000000,19.000000,30.000000,10.000000,7.000000,2.000000,8.000000,7.000000,25.000000,1.000000,2.000000,25.000000,24.000000,28.000000,61.000000,83.000000,41.000000,9.000000,14.000000,3.000000,7.000000,114.000000,114.000000,114.000000,114.000000,5.000000,5.000000,1.000000,5.000000,114.000000,73.000000,75.000000,106.000000,3.000000,5.000000,6.000000,6.000000,8.000000,15.000000,45.000000,2.000000,15.000000,7.000000,114.000000,103.000000,6.000000,5.000000,4.000000,9.000000,67.000000,47.000000,22.000000,32.000000,27.000000,41.000000,10.000000,114.000000,36.000000,43.000000,42.000000,23.000000,9.000000,7.000000,30.000000,114.000000,19.000000,7.000000,5.000000,6.000000,6.000000,21.000000,48.000000,2.000000,1.000000,0.000000,8.000000,114.000000,13.000000,0.000000,1.000000,53.000000,83.000000,14.000000,8.000000,16.000000,12.000000,16.000000,20.000000,27.000000,87.000000,45.000000,50.000000,15.000000,5.000000,5.000000,6.000000,32.000000,49.000000,21.000000,7.000000,5.000000,0.000000,5.000000,8.000000'
  in vector mode
)
and id %2 = 0
order by __weight asc
limit 10;

select id from test_vec_str
where match(vec) against (
  [16.000000,52.000000,32.000000,13.000000,2.000000,6.000000,34.000000,49.000000,45.000000,83.000000,6.000000,2.000000,26.000000,57.000000,14.000000,46.000000,19.000000,9.000000,4.000000,13.000000,53.000000,104.000000,33.000000,11.000000,25.000000,19.000000,30.000000,10.000000,7.000000,2.000000,8.000000,7.000000,25.000000,1.000000,2.000000,25.000000,24.000000,28.000000,61.000000,83.000000,41.000000,9.000000,14.000000,3.000000,7.000000,114.000000,114.000000,114.000000,114.000000,5.000000,5.000000,1.000000,5.000000,114.000000,73.000000,75.000000,106.000000,3.000000,5.000000,6.000000,6.000000,8.000000,15.000000,45.000000,2.000000,15.000000,7.000000,114.000000,103.000000,6.000000,5.000000,4.000000,9.000000,67.000000,47.000000,22.000000,32.000000,27.000000,41.000000,10.000000,114.000000,36.000000,43.000000,42.000000,23.000000,9.000000,7.000000,30.000000,114.000000,19.000000,7.000000,5.000000,6.000000,6.000000,21.000000,48.000000,2.000000,1.000000,0.000000,8.000000,114.000000,13.000000,0.000000,1.000000,53.000000,83.000000,14.000000,8.000000,16.000000,12.000000,16.000000,20.000000,27.000000,87.000000,45.000000,50.000000,15.000000,5.000000,5.000000,6.000000,32.000000,49.000000,21.000000,7.000000,5.000000,0.000000,5.000000,8.000000]
  in vector mode
)
and id %2 = 0
order by __weight asc
limit 10;
```

## 二、新增向量距离函数

baikaldb 向量索引的weight：

| 距离类型 | METRIC_L2 | **L2norm** METRIC_L2（基本上不用） | METRIC_INNER_PRODUCT | **L2norm** METRIC_INNER_PRODUCT |
|---|---|---|---|---|
| 含义 | 平方欧几里得（L2）距离 | 归一化的L2距离 | 内积 x · y = Σ(x_i × y_i) = x₁y₁ + x₂y₂ + ... + xₐyₐ | 余弦相似度 归一化的内积(x·y)/(|x||y|) |
| 范围 | [0, +∞) | [0, 4] ? | (-∞, +∞) | [-1, 1] |
| 相似度判断 | 越小越相似 | 越小越相似 | 越大越相似 | 越大越相似 |

| 使用向量索引 | ![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%90%91%E9%87%8F%E7%B4%A2%E5%BC%95/resources/FLOAT_VECTOR%E7%B1%BB%E5%9E%8B_image_002.png) | ![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%90%91%E9%87%8F%E7%B4%A2%E5%BC%95/resources/FLOAT_VECTOR%E7%B1%BB%E5%9E%8B_image_003.png) | ![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%90%91%E9%87%8F%E7%B4%A2%E5%BC%95/resources/FLOAT_VECTOR%E7%B1%BB%E5%9E%8B_image_004.png) | ![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%90%91%E9%87%8F%E7%B4%A2%E5%BC%95/resources/FLOAT_VECTOR%E7%B1%BB%E5%9E%8B_image_005.png) |


其他数据库的向量距离函数：

- tidb：vec_cosine_distance = 1 - cosine_similarity，所以tidb的order by distance都是asc，即越小越相似。

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%90%91%E9%87%8F%E7%B4%A2%E5%BC%95/resources/FLOAT_VECTOR%E7%B1%BB%E5%9E%8B_image_006.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%90%91%E9%87%8F%E7%B4%A2%E5%BC%95/resources/FLOAT_VECTOR%E7%B1%BB%E5%9E%8B_image_007.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%90%91%E9%87%8F%E7%B4%A2%E5%BC%95/resources/FLOAT_VECTOR%E7%B1%BB%E5%9E%8B_image_008.png)

- AnalyticDB for MySQL

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%90%91%E9%87%8F%E7%B4%A2%E5%BC%95/resources/FLOAT_VECTOR%E7%B1%BB%E5%9E%8B_image_009.png)


**需要注意：使用向量距离函数order by distance desc/asc必须写对**

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%90%91%E9%87%8F%E7%B4%A2%E5%BC%95/resources/FLOAT_VECTOR%E7%B1%BB%E5%9E%8B_image_010.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%90%91%E9%87%8F%E7%B4%A2%E5%BC%95/resources/FLOAT_VECTOR%E7%B1%BB%E5%9E%8B_image_011.png)


**l2_distance(vec1,vec2) 计算 平方欧几里得L2距离**

```sql
CREATE TABLE `test_vec_arr` (
  `id` int(11) NOT NULL AUTO_INCREMENT ,
  `vec` ARRAY<FLOAT> NOT NULL DEFAULT '[]' ,
  `__weight` float NULL ,
  PRIMARY KEY (`id`) COMMENT '{"index_state":"IS_PUBLIC", "hint_status":"IHS_NORMAL"}',
  VECTOR KEY `idx`(`vec`) COMMENT '{"index_state":"IS_PUBLIC", "vector_description":"HNSW32", "dimension":128, "nprobe":100, "metric_type":"METRIC_L2", "efsearch":16, "efconstruction":40, "hint_status":"IHS_NORMAL"}'
);
```

**inner_product(vec1, vec2) 计算内积**

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%90%91%E9%87%8F%E7%B4%A2%E5%BC%95/resources/FLOAT_VECTOR%E7%B1%BB%E5%9E%8B_image_012.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%90%91%E9%87%8F%E7%B4%A2%E5%BC%95/resources/FLOAT_VECTOR%E7%B1%BB%E5%9E%8B_image_013.png)


```sql
CREATE TABLE `test_vec_arr3` (
  `id` int(11) NOT NULL AUTO_INCREMENT ,
  `vec` varchar(1024) NOT NULL ,
  `__weight` float NULL ,
  PRIMARY KEY (`id`) COMMENT '{"index_state":"IS_PUBLIC", "hint_status":"IHS_NORMAL"}',
  VECTOR KEY `idx`(`vec`) COMMENT '{"index_state":"IS_PUBLIC", "vector_description":"HNSW32", "dimension":128, "nprobe":100, "metric_type":"METRIC_INNER_PRODUCT", "efsearch":16, "efconstruction":40, "hint_status":"IHS_NORMAL"}'
)
```

**cosine_similarity(vec1, vec2) 计算余弦相似度**

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%90%91%E9%87%8F%E7%B4%A2%E5%BC%95/resources/FLOAT_VECTOR%E7%B1%BB%E5%9E%8B_image_014.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%90%91%E9%87%8F%E7%B4%A2%E5%BC%95/resources/FLOAT_VECTOR%E7%B1%BB%E5%9E%8B_image_015.png)


```sql
CREATE TABLE `test_vec_arr4` (
  `id` int(11) NOT NULL AUTO_INCREMENT ,
  `vec` varchar(1024) NOT NULL ,
  `__weight` float NULL ,
  PRIMARY KEY (`id`) COMMENT '{"index_state":"IS_PUBLIC", "hint_status":"IHS_NORMAL"}',
  VECTOR KEY `idx`(`vec`) COMMENT '{"index_state":"IS_PUBLIC", "vector_description":"L2norm,HNSW32", "dimension":128, "nprobe":100, "metric_type":"METRIC_INNER_PRODUCT", "efsearch":16, "efconstruction":40, "hint_status":"IHS_NORMAL"}'
);
```
