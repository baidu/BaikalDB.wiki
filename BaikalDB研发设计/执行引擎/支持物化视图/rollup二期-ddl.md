# rollup二期-ddl

# 设计要点

1. 新增索引: 只做增量，不做基准，设置标记来记录哪些分区有rollup，dml根据rollup索引是否生效的来做增删改查

2. 删除索引: 通过标记找到需要删除的分区，删除sst

3. 新增唯一列/指标列

4. 删除唯一列/指标列

5. 生效/屏蔽索引复用原逻辑

# 新增索引

**增量生效：**

1. 新增索引发布时间publish_timestamp，当索引状态为IS_PUBLIC后，设置该时间

   1. rollup索引状态变更(IS_NONE->IS_PUBLIC) // 可以走原逻辑，只跳过IS_WRITE_LOCAL。哪个开发简单走哪个

2. partition的左边界大于publish_timestamp的分区，视为**rollup索引在该分区生效 (**where 条件 event_day**)**

   1. 建表就设置的rollup索引，设置publish_timestamp为0，视为全部分区生效

3. dml 查：过滤查询query分区中不生效的rollup索引

4. dml 增删改：check rollup索引在增删改的分区的右边界是否大于等于publish_timestamp，如果小于publish_timestamp，对该rollup索引跳过操作

```protobuf
message IndexInfo {
    optional int64 publish_timestamp = 18;       // 索引发布的时间
}
```

**基准不生效：**

如果新增rollup索引对基准生效，需要rocksdb的merge支持事务，且OLAP表一般只读2周内的数据，目前暂不支持

# 删除索引

将索引置为disable，延迟删除，索引状态变更复用当前(IS_PUBLIC->IS_WRITE_LOCAL->IS_WRITE_ONLY->IS_DELETE_ONLY→IS_DELETE_LOCAL→IS_NONE)

找到大于该rollup索引publish_timestamp的分区

1. 分区是热数据

   1. 直接调用delete_local_rocksdb_for_ddl对索引删除

2. 分区是冷数据

   1. flush_hot_to_cold的时候，当前一个region_id刷一个sst，超过1000w行刷下一个。逻辑修改为region_id + index_id 刷一个sst，当index_id改变时开始刷下一个sst

   2. 删除rollup索引，直接调用delete_files_in_range，afs上的原始数据不删除

# 新增唯一列/指标列

新增唯一列对存量的rollup索引不产生影响

新增指标列，默认值为0，当前value是pb格式，可以兼容

- 如果有rollup索引，新加指标列应为not null，default 0

- 如果在merge的时候，当旧值没有新增的指标列时，旧值需要对新增的指标列 set_int64(field, 0), 否则add的时候会被过滤

- 加列限制

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E6%89%A7%E8%A1%8C%E5%BC%95%E6%93%8E/%E6%94%AF%E6%8C%81%E7%89%A9%E5%8C%96%E8%A7%86%E5%9B%BE/resources/rollup%E4%BA%8C%E6%9C%9F-ddl_image_001.png)

# 删除唯一列/指标列

删除唯一列，如果改唯一列在rollup索引中，不允许删除，需要把对应的rollup索引删除后，再删除该唯一列

删除指标列，取出value后会被fields_need_sum过滤，和现在兼容

# 参考

