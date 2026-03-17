# rollup一期-dml

# 设计要点

支持olap的rollup，只实现sum功能

dml:

1. **查：**选择最佳索引

2. **增：**对所有的rollup索引新增数据 merge +value（全成功或者全失败）

   1. merge into && insert into：DMLNode::insert_row的二级索引中新增_is_merge逻辑

3. **删：**对所有的rollup索引删除数据 merge -value  （全成功或者全失败）

   1. 对应DMLNode::delete_row

4. **改：**对所有的rollup索引删除 + 新增数据(【merge -valueA】+【merge +valueB】) （全成功或者全失败）

   1. replace 对应DMLNode::insert_row中_is_replace

   2. update对应DMLNode::update_row

5. **建表时构建rollup索引**

以下面的sql为例，建表时指定rollup，根据某列是否在主键和唯一列中判断该列为是否为维度列，非维度列则为聚合列， 用sum聚合

```sql
CREATE TABLE `test` (
    `a` bigint(20) unsigned NOT NULL,
    `b` bigint(20) unsigned NOT NULL,
    `c` bigint(20) unsigned NOT NULL,
    `d` bigint(20) unsigned NOT NULL,
    `x` bigint(20) unsigned NOT NULL,
    `y` bigint(20) unsigned NOT NULL,
    `z` bigint(20) unsigned NOT NULL,
    `__sign__` bigint(20) unsigned NOT NULL DEFAULT '0' ,
    `__version__` bigint(20) unsigned NOT NULL DEFAULT '0' ,
     PRIMARY KEY (`a`,`b`,`c`,`d`, `__sign__`) COMMENT '{"index_state":"IS_PUBLIC", "hint_status":"IHS_NORMAL"}',
     ROLLUP KEY `rollup_index` (`a`, `b`, `c`) COMMENT '{"index_state":"IS_PUBLIC", "hint_status":"IHS_NORMAL", "rollup_type": "SUM"}'
)
```

doris中展示rollup的例子: 这个先不做，本期实现show create table

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E6%89%A7%E8%A1%8C%E5%BC%95%E6%93%8E/%E6%94%AF%E6%8C%81%E7%89%A9%E5%8C%96%E8%A7%86%E5%9B%BE/resources/rollup%E4%B8%80%E6%9C%9F-dml_image_001.png)

# 详细设计

## ROLLUP索引的存储格式

key = region + index_id + ROLLUP索引值

value = 聚合列的pb

**与局部二级索引的区别：**ROLLUP索引的key不含主键 // 4月2号修改，和二级索引的key完全一致5月10号修改，和二级索引的key不一致，rollup没有携带主键信息。

## 新增

**当前二级索引新增流程：**

step1: 根据indexinfo编码生成二级索引的key

step2: 如果是唯一索引调用get_update_secondary加锁

step3: 调用put_secondary写入索引

**ROLLUP索引新增流程：**

step1: 根据rollup索引的indexinfo中的维度列编码生成key，聚合列编码生成value。格式与2.1中的rollup索引存储格式相同。

step2: 对得到的key和value调用put_secondary

step3: 调用_txn->Merge(_data_cf, key.data(), value) 对聚合列进行Merge(聚合列可以从tbl_info.fields_need_sum中取) // 是否越界？

## 删除

**当前删除流程：**

step1: scan_node找到对应的key(选出一个最好的索引开始找)

step2: where_node过滤出需要删除的batch

step3: 遍历batch, 对每一行进行如下操作：

- 拿到该行的主键，通过get_lock_row拿到该行所有的数据，并对主键加锁。

- 遍历所有的索引，对该行数据和索引编码得到索引的key，并将该key delete掉。(对唯一索引需要先加锁再delete)

**新增ROLLUP索引删除流程：**

step1: scan_node找到对应的key，因为ROLLUP索引不带主键信息，删除的scan_node不能选到ROLLUP索引

step2: 同原流程

step3: 遍历所有的索引，遇到ROLLUP索引，不对 key delete，做如下操作：

- 根据2.1对ROLLUP索引格式编码生成key

- 对record中聚合列的值变更为负值( -value),  转pb生成value

- 对key，value进行merge

注：不需要关心where条件中是否有包含全部维度列:

      1. 例子1: 维度列(a,b,c), delete from test where b = 1; delete实际上是会找到b = 1的所有主键和整行数据，此时只需要对数据按维度列编码，就可以找对应的rollup索引

      2. 例子2: 维度列(a,b,c), delete from test where d = 1; 虽然d不在维度列中，同样会找d = 1的整行数据

## 改

**replace:**

当前流程与2.2相同新增流程大致相同，多了在put_secondary之前会先调用delete_row。delete_row与2.3删除逻辑相同，ROLLUP索引需要对聚合列变更为负值后进行merge。

**update：**

**当前索引更新流程：**

step1: 获取行锁: 根据主键获取行锁

step2: 删除旧记录：删除相关的二级索引

step3: 更新表达式：计算更新表达式，设置到记录对应的字段

step4: 插入新记录：将更新后的记录重新插入二级索引

**新增ROLLUP索引更新流程：**

step1: 原流程相同

step2: 同2.3的删除相同（-原值）

step3: 如果遇到ROLLUP索引，将需要更新的列变更为【新值】

- 举个例子：现在库中有一行: (a,b,c,d,x,y,z) values (1,2,2,2,3,4,5); update x = 4 from test where a = 1; 原值 x = 3, 新值x = 4,  此时插入行变更为 (1,2,2,2,4,4,5)

step4: 插入新记录和2.2的新增相同

## 查询

**索引选择**

1. 如果PACKET_NODE 中不是SELECT，不对ROLLUP索引进行选择

2. 在AccessPathMgr::calc_normal 中，满足下面条件的rollup索引设置为possible

   1. 查询的**输出列和where中，group by中的列**在rollup维度列的子集

   2. 查询的**聚合列，select，having，order by**在rollup聚合列的子集( sum(xx)，xx一定是聚合列) (聚合在fields_need_sum中)

   3. 暂时只支持sum

2. 复用AccessPathMgr::pre_process_select_index，增加ROLLUP索引比较，简单先干掉前缀匹配少的索引

3. 在AccessPathMgr::select_index_common中，如果主键和ROLLUP都有，ROLLUP的优先级需要比主键高?

   1. 索引覆盖率计算复用现有逻辑

# **对rollup的限制**

1. 维度列一定在主键和唯一列

2. 维度列不能被修改

3. 维度列不能为NULL

4. 对非维度列都视为聚合列，本期先实现只要聚合列直接进行sum

5. ....开发时继续补充

**暂时不支持**

1. 聚合列的复杂表达式：sum(a+b)

# 参考

