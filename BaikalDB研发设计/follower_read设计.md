# follower read设计

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/resources/follower_read%E8%AE%BE%E8%AE%A1_image_001.png)

# DB:

db用gflag开启follower read，watt专用入口：

```cpp
-open_follower_read=true
—use_read_index=true
```

- 选择规则：

   - watt集群有learner，选watt集群的learner  （learner延迟是否满足要在测试的时候进行评估，性能不足已下掉learner）

   - watt集群没learner，有follower，选watt集群的follower

   - watt集群没follower，随机优先选同逻辑机房的follower。

# STORE:

Braft 启动raft node的时候启动lease （baikalStore/conf/gflags.conf）

```cpp
-raft_enable_leader_lease=true
```

- 需要关注兼容性

   - init region, 1个peer，拿到自己选票之后，也要等一个election timeout之后才能成为leader。导致init region会超时，先不开启raft_enable_leader_lease

## 1、leader: 

follower从leader拿readindex，leader当前的data idx作为read idx返回给follower

```cpp
message GetReadIndex {
    required int64 region_id    = 1;
};

rpc get_read_index(GetReadIndex) returns (StoreRes);

leader: 
int get_read_index(int64_t& read_idx) const {
    raft::LeaderLeaseStatus lease_status;
    _node->get_leader_lease_status(&lease_status);
    if (lease_status.state == raft::LEASE_VALID) {  // 验证leader在lease里，即leader是leader
        read_idx = _applied_index;
        return 0;
    }
    return -1;
}
```

## 2、follower：

1、如何高效的拿rdx （batch）

2、如何高效的等到apply_idx >= rdx

最简单：

- 每个读请求都向leader发一次rpc拿read index，如果当前follower apply_index < read_index，循环bthread_usleep直到apply_index >= read_index，读返回。

- rpc * 2

- bthread usleep多少ms？

优化：

- follower read读请求到 region 时，先加到一个队列里 request_wait_rdx_queue

- 监听队列，如果有请求，swap(request_wait_rdx_queue， tmp_req_list)， 发rpc 向leader拿rdx作为tmp_req_list 里所有读请求的rdx  （batch拿rdx）

- 拿到rdx后

   - 如果当前apply idx >  tmp_req_list rdx，立即读返回，否则：

   - 将 [ rdx, tmp_req_list ] 加到map里，region on_apply的时候唤醒所有 rdx <= apply_index的读请求，读返回

## 3、最大一个心跳问题

零星写时，follower read等apply index推进的延迟问题（最大一个心跳问题）：零星写的时候，发一条NO OP

- timer，on_apply的时候reset timer，超时100ms发一条no_op 

- timer，有写入的时候每100ms发一个no op，停写后5min close timer，再来写入时，start timer

# 测试：

写qps高，零星写，两张场景下的：

- learner同步延迟 、peer主从延迟： 已加监控

   - 目前每分钟，会监控每个peer（leader，follower，learner）的延迟情况： dml_latency * (commit_idx - apply_idx)。

- 拿rdx + 等apply_idx > rdx的延迟：待加监控

- timer reset 性能：

   - 单线程reset，共200+w次reset / s

   - 5线程reset，共800+w次reset / s

- 单region读性能测试（主机群和learner是一个集群）：

   - 无写入

      - 读leader：avg cost 2.119ms

      - 读learner：avg cost 3.029ms  （拿read_index的开销）

   - 每s一次写入

      - 读leader：avg cost 2.113ms

      - 读learner：avg cost 5.206ms（拿read_index + 等learner同步日志开销）

参考：

