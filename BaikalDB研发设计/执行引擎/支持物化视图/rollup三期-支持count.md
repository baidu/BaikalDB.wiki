# rollup三期-支持count

# 一、要点

1. 建表

2. rollup count方案选择

3. ddl基准方案

# 二、方案讨论

## 2.1. 建表

```cpp
CREATE TABLE `unitinfo` (
    `userid` bigint(20) unsigned NOT NULL,
    `planid` bigint(20) unsigned NOT NULL,
    `unitid` bigint(20) unsigned NOT NULL,
     PRIMARY KEY (`userid`,`unitid`) COMMENT '{"index_state":"IS_PUBLIC", "hint_status":"IHS_NORMAL"}',
     ROLLUP KEY `unitid_count` (`userid`,`isdel`, `planid`) COMMENT '{"index_state":"IS_PUBLIC", "hint_status":"IHS_NORMAL", "rollup_type": "COUNT", "need_rollup_count_field_names":"unitid"}'
)
```

- 如果指定了rollup count，自动新增索引名的列，默认值为1。

## 2.2. 查询

```cpp
SELECT userid, count(unitid) FROM unitinfo group by userid;
```

## 2.3. 加索引

```verilog
alter table unitinfo add rollup rollup_idx (`userid`,`planid`) COMMENT '{"rollup_type":"COUNT", "need_rollup_count_field_names":"unitid"}'
```

## 2.4. UPDATE

```verilog
对于含有isdel有两种情况
1. update XX set isdel = 1 where userid = 
    1.1 如果isdel = 1 => ("delete isdel = 1", "add isdel = 1") 0  0
    1.2 如果isdel = 0 => ("delete isdel = 0", "add isdel = 1") -1 0
2. update XX set isdel = 0 where userid = 
    2.1 如果isdel = 1 => ("delete isdel = 1", "add isdel = 0") 0  1
    2.2 如果isdel = 0 => ("delete isdel = 0", "add isdel = 0") -1 1  
```

## 2.5. 方案对比

### 2.5.1. 方案一

**不支持新增rollup count索引：**建表时，主表新增一列名为XX_count（默认值为1），相当于将count变成了特殊的sum。后续的ddl流程可以复用目前rollup的流程，只需稍微改动。

优点：开发简单，bigtree目前看来也不会新增的rollup count索引。

缺点：

1. 需要迁移bigtree的所有表，目前wordinfo一张表有900亿行。 

2. 后续无法继续新增的rollup count索引，因为需要先刷主表把索引列默认值填为1，之后再做ddl，流程繁琐。

3. 可能对一些需要后续新增count 索引的业务不太好支持。

### 2.5.2. 方案二

**支持新增rollup count索引：**不修改主表数据，对于count索引特殊处理。

增删改: 对于count索引，插入新数据都 +1，对删除某行数据都 -1， update对count索引的值不改变（因为加减相同）。

优点：

1. 不用迁移表，可以直接在原表上做ddl，验证数据没问题即可下线旧count表。

2. 存储大小和方案一相比相对少一点

缺点：

1. 开发复杂，insert, update, delete等要改为在leader中也走状态机

2. region写的比较分散，区分不了业务正在大量写哪个region。可能会出现比较多的业务sql写进来，但是这个region正在ddl导致卡比较久的情况。

## 2.6. 结论

只能在方案二上面做，怎么支持事务，怎么幂等，业务不能延迟(数据不能缓存)，

1. 带事务，实时读写

2. 基准方案更接近老ddl

3. 需要再1000亿老表上增加

4. 没有分离，isdel 0->1 需要改变；最终会有很多rollup索引=0，删掉这行rollup

5. 如何做基准

6. 一定要计算分离的表才能添加rollup count

# 三、大体实现

## 3.1. dml

用merge还是用get + put?

- 用merge，merge要支持事务，多语句事务等，这个待研究

- 用get + put 可以复用当前事务

事务怎么保证幂等？ // 用seq_id天然幂等

对insert

- get_value + 1, put 进去

对update，看是否有改is_del

- 改了

   - is_del 也需要放入索引key中

   - 0 -> 1:  is_del为0的key - 1，is_del为1的key + 1

   - 1 -> 0:  is_del为1的key - 1，is_del为0的key + 1

- 没改，对索引无变更

对delete

- get_value - 1，put进去，减到0删掉这个key，在ddl的时候减到负数也不能删key。

## 3.2. ddl

#### 增量怎么做？

- 和原逻辑一致

#### base怎么做？

- 走事务SELECT_FOR_UPDATE, lock_key,  merge 进去和sum的rollup一致。

#### 如何实时读写？（以下论述中增量和基准都是针对单条数据）

在is_write_local的阶段，业务增量写入比做基准早，那么再做基准会有**副作用**， 比如insert的数据，做基准的时候count索引会多+1；delete的数据，由于基准查不到，count索引会多-1。业务增量写入比做基准迟则无影响。

**方案一: 添加标记**

- 在 is_write_local的过程中，如果增量比基准早(dml_key > base_key)，在meta_cf中保存业务新写进来的数据来作为标记。在做基准的时候，先查要做的数据是否有这个标记。

   - 标记格式

      - key: META_IDENTIFY + region_id + index_id + 主键值

      - value: rollup索引值

   - 业务insert时，写入key，不写value，如果key存在，则不再写入

   - 业务delete时，写入key，同时写value，如果key存在，则不再写入

   - 业务update时，写入key，同时写旧值value，如果key存在，则不再写入

- 做基准时

   - 查到标记

      - 如果基准能查到标记，说明这个key是之前插入的，我们直接跳过该行就可以避免副作用(再做基准, 索引会多加1)

   - 没有查到标记

      - 直接可以做该条索引

   - 基准结束后对所有标记过的key，看是否有value，如果有说明是之前删除的，回放+1可以避免副作用(数据被删，基准做不到，多减了1)

   - 多个标记情况下，记最早的标记，后来的标记不写入

      - 例子1：insert + delete，因为第一条是insert，写入的标记只有key没有value，当前索引值count是0

      - 例子2：delete + insert，因为第一条是delete，写入的标记有key有value，当前索引值count是0，回放时发现key中有value，对索引值 + 1。第一条delete能成功是因为主表里面有值，符合预期

      - 例子3：insert(a) + update (a->b)，因为第一条是insert，写入的标记只有key没有value, a的count是0，b的count是1，因为update不会改主键，b发现有标记，也不会做索引，符合预期

      - 例子4：update(a->b) + update (b->a)，因为第一条是update, 写入的标记有key有value且value是旧值，a的count是0，b的count是0，回放发现key有a的值，a的count + 1得到1，符合预期。

**方案二: 不添加标记**

- 如果增量比基准早(dml_key > base_key)，不再写入标记，同时对增量不添加count索引，这样再做base的时候就不会产生副作用。

   - insert：不对索引+1，当基准做到这行数据的时候在添加，因此只添加了一次，没有副作用

   - delete:  不对索引-1，当做基准时也做不到这行数据，没有副作用

   - update: 只对新旧值都不做索引计算，做基准时对新值+1，没有副作用

注：当dml_key == base_key 时，说明此时基准已经做过了，增量需要都做索引，且没有副作用。 //有可能没做过？

**结论**

对比上述两个方案，本质上是一样的，都是为了在dml_key > base_key时避免副作用。**方案二更加简单，无需额外的存储，因此选择方案二**

注：dml_key 是当前增量写入的key， base_key 是当前正在做基准的key

#### batch幂等怎么做？

- 沿用rollup的版本号方案

- 事务冲突，lock fail，ddl_work_planner需要直接失败不能再重试，整个任务需要重新做，因为只在这个batch内重试无法保证幂等。

#### 做基准失败怎么办？

- 同时要清除业务的增量标记

