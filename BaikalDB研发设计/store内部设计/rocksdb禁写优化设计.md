# rocksdb禁写优化设计

# 禁写原因分析

1. rocksdb禁写stall/stop几个原因：L0 sst数量超过10/40；预估compation数据量超过64/256G; memtable数量超过6，来不及flush

2. 最主要原因是compation压力大，短期内大量写入或者ingest，包括加索引，实例迁移，故障恢复大量add peer，集群数据量很大时，再次大量写入新表分裂后导致的addpeer

3. 某个实例stop后，会导致raft追不了日志，恢复后继续install snapshot，导致再次禁写

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/store%E5%86%85%E9%83%A8%E8%AE%BE%E8%AE%A1/resources/rocksdb%E7%A6%81%E5%86%99%E4%BC%98%E5%8C%96%E8%AE%BE%E8%AE%A1_image_001.png)

# 主要解决方案

1. 根据rocksdb状态限速，包括addpeer，加索引

2. 增加data_index，保存数据的版本，禁写恢复后无更新数据的install snapshot可以不用add peer

3. 适当隔离，思考是否能够通过增加cf来隔离大表

# 具体方法

## disk配置

stop：256G，L0 sst:80 ；倍数 5

## 限速方法

1. 通过EventListener，获取rocksdb状态

2. rocksdb达到stall状态时，对add peer前的init region操作进行拒绝

3. rocksdb达到stall状态时，对on_snapshot_load中尚未ingest的进行等待处理

4. rocksdb_file_system_adaptor中，对于大region，进行拆分写sst操作，做到每个sst大约是128M

5. add index时候，每put 10000条，判断rocksdb状态，stall则等待

6. split时候生成sst，进行ingest，减少L0文件数量，暂时不限制分裂

7. migrate时候，meta那边每次操作一个同一个，不换顺序

8. addpeer时候从init_region到on_snapshot_load整条链路限速，之前单独限速，限不住raft内部发送snapshot操作。

9. compaction消耗cpu过多，尝试降低max_background_compactions，max_subcompactions。

10. 增加compaction_readahead_size，降低sata盘随机io消耗

11. 更严格限制，增加限速级别调整，addpeer_rate_limit_level：0:no limit, 1:limit when stalling, 2:limit when compaction pending.

```cpp
uint64_t value = 0;
        if (FLAGS_addpeer_rate_limit_level >= 2) {
            _txn_db->GetAggregatedIntProperty("rocksdb.compaction-pending", &value);
            if (value > 0) {
                return true;
            }
            _txn_db->GetIntProperty(get_data_handle(), "rocksdb.num-running-compactions", &value);
            if (value >= FLAGS_rocks_max_background_compactions) {
                return true;
            }
            _txn_db->GetAggregatedIntProperty("rocksdb.estimate-pending-compaction-bytes", &value);
            if (value > _data_cf_option.soft_pending_compaction_bytes_limit / 2) {
                return true;
            }
        }
        if (FLAGS_addpeer_rate_limit_level >= 1) {
            _txn_db->GetAggregatedIntProperty("rocksdb.actual-delayed-write-rate", &value);
            if (value > 0) {
                return true;
            }
            _txn_db->GetAggregatedIntProperty("rocksdb.is-write-stopped", &value);
            if (value > 0) {
                return true;
            }
        }
        return false;
```

## data_index方案

1. 在applied_index后面多保存一个data_index，只有遇到数据更新的时候才更新data_index

2. rocksdb_file_system_adaptor在install snapshot时候，判断是落后还是addpeer

3. 拿到落后的index情况，data_index小于index则可以不生成data_sst

## 基于容量的分裂判断

1. 修复GetApproximateSizes容量不准的bug

2. GetApproximateSizes在addpeer，分裂后会有一段时间不准

3. 稳定后，如果region大小大于阈值则继续分裂

