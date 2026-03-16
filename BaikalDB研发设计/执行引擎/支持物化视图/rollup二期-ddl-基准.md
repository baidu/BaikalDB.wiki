# rollup二期-ddl-基准

# 一、要点

1. 状态流转

2. 缓存

3. 幂等

4. 冷数据

# 二、详细设计

## 2.1 流程图

## 2.2 状态流转 && 延迟处理

rollup的状态流转和其他索引的状态流转不同，由于rollup的merge自身并不保证幂等，需要认为控制rollup数据不重复。在新增索引方面，如果按照原来流程先增量后基准，会导致做基准的时候将merge重复的增量数据。因此对于rollup索引，**一种方案是先基准后增量**，这种方案的缺点是会卡住watt。在这个region对所有的基准数据添加完rollup索引之前，watt会卡在新增的那一条数据。为了避免卡住watt，**第二种是我们同样采取增量和基准一起做的方案**，但是对于增量不直接on_apply，而是缓存在raft log中，直到基准数据全部做完后，对缓存的数据重新on_apply。

#### 2.2.1 状态流转

1. **IS_DELETE_ONLY**: 和原流程一致，状态流转至IS_WRITE_ONLY

2. **IS_WRITE_ONLY:  **跳过该状态，因为这是一个全局状态，如果不跳过会出现以下问题。 // 需要清理

   1. 如果直接写入rocksdb，会导致rollup也同时写入，那么再做基准的时候就会重复

   2. 如果缓存raft_log元信息，就需要将所有的region都禁止snapshot, 且数据可能会缓存两天（例如今天的任务，两天以后再做，这样增量就会两天不能读）

3. **IS_WRITE_LOCAL: **

   1. **执行任务条件：**如果是rollup索引，需要对符合条件的 region_work 执行execute_task

      1. region对应的date < now - 2 day 

      2. region对应的date > now

   2. **执行任务顺序：**执行任务按region_id从大到小顺序做任务 (region_id 越大，说明创建的时间越晚)

   3. **单任务执行流程：**

      1. **下发****OP_ROLLUP_REGION_INIT****：** 任务开始执行，db给store第一条下发OP_ROLLUP_REGION_INIT，此时store在增量的业务数据写入时要开始记录缓存在raft log中的位置。（这里和普通索引不同的是，只有缓存开始的时候，增量才可以写入rollup，否则只能写入自身数据。）

      2. **开始做基准：**为了提高ddl速度，可以适当增加每个批次处理的条数，如一批10000条，可能会卡状态机1秒。

         1. 对基准数据直接on_apply，和原来的操作类似

         2. 对增量数据只保存raft_log的位置，等基准做完以后再on_apply

         3. 为了在raft中区分增量和基准的不同，当增量写入时使用OP_KV_BATCH_CACHED //加字段 || kv 分离

      3. **基准完成后：**db下发一个命令OP_ROLLUP_REGION_FINISH，将缓存在raft log中的数据on_apply，同时清理meta_cf中的信息。（2.3介绍）

   4. **查询生效：**当 date > now的region做完以后，设置publish_time为当前时间，查询时对rollup索引即使是IS_WRITE_LOCAL状态的rollup索引，只要时间是大于publish_time，也可以用到rollup索引

4. **IS_PUBLIC: **当所有的任务都完成后，publish_time变更为0，对全表的rollup生效，索引状态变成变更为IS_PUBLIC

注：

1. **缓存时对update, insert, replace直接失败:** IS_WRITE_LOCAL 状态下只能接收 insert merge into，其他修改数据的sql直接执行失败。因为写raftlog需要在状态机里面执行，像insert之类的目前是在状态机外面直接写入rocksdb，最后只是在状态机里面commit。 // 报警

## 2.3 缓存

如2.2 所述，我们需要将raft_log 中未apply的元信息给记录下来，当基准做结束以后回放所有未提交的raft log

#### **2.3.1 缓存数据元信息**

unapply_begin_index: 第一条未apply的index

**key:** META_IDENTIFY + region_id + UNAPPLY_BEGIN_IDENTIFY

**value: ** unapply_begin_index

#### **2.3.2 on_apply元信息**

prepare_cache_apply_index: 开始on_apply之前需要记录一下日志的当前位置

**key:** META_IDENTIFY + region_id + PREPARE_CACHE_APPLY_IDENTIFY

**value: ** unapply_begin_index

#### **2.3.2 on_apply完成元信息**

cache_apply_after_index: 开始on_apply之前需要记录一下日志的当前位置

**key:** META_IDENTIFY + region_id + CACHE_APPLY_AFTER_IDENTIFY

**value: ** cache_apply_after_index

#### 2.3.3 元信息处理

我们对元信息的处理步骤如下：

1. db 下发给store OP_ROLLUP_REGION_INIT时，store开始记录raft_log的初始位置到meta_cf中 //多次看第一条

2. db 下发给store OP_ROLLUP_REGION_FINISH时

   1. store在开始之前记录prepare_cache_apply_index的位置

   2. 从meta_cf中获取unapply_begin_index，对增量数据OP_KV_BATCH_CACHED进行apply

3. 结束后删除unapply_begin_index和prepare_cache_apply_index， 设置cache_apply_after_index

4. cache_apply_after_index之后的增量可以直接写入

5. publish以后需要把标记清理掉

6.  // add_peer 

## 2.4 幂等 && 失败处理

#### 2.4.1 幂等

在处理基准的时候，需要对所做region中的数据保证幂等，分别为batch幂等(10000 条数据) 和 整个region_work的幂等

**batch内保证幂等：** 一个batch内的数据给予一个版本号，batch内的第一条数据版本号为1， batch内的第二条数据版本号为2，以此类推。当merge时如果版本号相同说明这条数据已经被merge过，直接丢掉并返回成功。

**ddl_work保证幂等： **如果一个batch的任务失败，整个region_work需要重做，因此需要对该region中的rollup索引都delete掉（delete_range）

// 下一次batch开始需要清理幂等信息

## 2.5 冷数据处理

1. 当做基准时遇到的是冷数据处理和热数据不相同，遇到冷数据认为不会再有增量写入，因此不用缓存raft log，直接将索引写入热数据rocksdb

2. 走原来相同的逻辑（通过raft 同步给peer)

3. 做完基准以后将索引的sst刷回afs，状态置为OLAP_FLUSHED ingest **rollup的索引**，不再对基准重新ingest // 看一下并发

## 2.6 事务处理

做基准同原流程，目前会走事务exec_in_txn_query // 非kv分离

目前做基准用的select_for_update会事务处理， insert如果遇到IS_WRITE_ONLY, IS_WRITE_LOCAL 也会事务处理

如果遇到rollup这两种情况都不走事务

## 2.7 不处理

限制只有天级别可建立rollup

# 四、参考

