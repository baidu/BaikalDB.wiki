# TSO实现

# 0x01 设计

TSO作为BaikalMeta的功能，提供全局时间戳服务，通过braft实现高可用。TSO使用混合逻辑时钟，用int64表示一个时间戳，时间戳分为物理时钟和逻辑时钟两部分，其中低18位代表逻辑时钟部分，剩余部分代表物理时钟部分。下面从同步，授予和重置三个部分介绍。

TSO服务对BaikalMeta的三副本实例的系统物理时间的要求是通过NTP服务保证误差精度在50ms以内。

### 同步

TSO的时钟以raft Leader的物理时间为准， 当新的Leader节点被选出时，需要进行时钟同步，保证三副本的时钟和Leader一致。

具体做法：新Leader在on_leader_start时获取当前的物理时间记为Tnow，与之前保存的物理时Tsave比较，如果Tnow - Tsave < 1ms，那么当前的物理时间 Tnext = Tsave + 1ms，Tsave=Tnow+3s，否则 Tnext= Tnow，Tsave不便，然后提交一条raft log将Tnext和Tsave同步给follower，至此完成时间同步。

之后Leader会启动一个定时器，每个50ms检查时间，保证时钟推进。

### 授予

客户端的请求通过raft状态机进行授予保证原子递增，如果有性能问题再进行优化。如果逻辑时钟部分超过了最大逻辑时钟的值（1 << 18），会返回RETRY_LATER错误码让客户端重试。

int64_t  timestamp =  (physical << 18 + logical);

### 查询和重置

提供查询整个TSO raft-group时钟的接口，同时提供重置接口，保证整个raft-group的时钟为三副本物理时钟最大的那个max(A,B,C)，确保时钟不回退。

查看：

./output/bin/tso_tool -meta_server_bns=10.143.17.41:8988,10.143.17.41:8981,10.143.17.41:8987

peer: 10.143.17.41:8988 save_physical:14656047759 current(14656045766, 0) system_time: 14656045828 leader: 10.143.17.41:8981

peer: 10.143.17.41:8981 save_physical:14656047759 current(14656045816, 0) system_time: 14656045847 leader: 10.143.17.41:8981

peer: 10.143.17.41:8987 save_physical:14656047759 current(14656045816, 0) system_time: 14656045871 leader: 10.143.17.41:8981

./output/bin/tso_tool -meta_server_bns=10.143.17.41:8988,10.143.17.41:8981,10.143.17.41:8987 -reset_tso=true

reset TSO to current(14657893100, 0) save_physical: 14657895950

# 0x02 实现

```cpp
namespace tso {
constexpr int64_t update_timestamp_interval_ms = 50LL; // 定期更新间隔50ms
constexpr int64_t update_timestamp_guard_ms = 1LL; // 1ms
constexpr int64_t save_interval_ms = 3000LL;  // 物理时间保存窗口3000ms
constexpr int64_t base_timestamp_ms = 1577808000000LL; // 2020-01-01 12:00:00
constexpr int64_t max_logical = 1 << 18;  // 最大逻辑时间

inline int64_t clock_realtime_ms() {
  struct timespec tp;
  ::clock_gettime(CLOCK_REALTIME, &tp);
  return tp.tv_sec * 1000ULL + tp.tv_nsec / 1000000ULL - base_timestamp_ms; // 截断系统时间从2020-01-01 12:00:00到现在的ms
}

message TsoTimestamp {
    optional int64    physical = 1;
    optional int64    logical  = 2;
}
message TsoRequest {
    required OpType        op_type           = 1;
    optional int64         count             = 2;  // 批量申请时间戳个数
    optional TsoTimestamp  current_timestamp = 3;  // 同步时当前的时间戳
    optional int64         save_physical     = 4;  // 同步时当前保存的物理时间
    optional bool          force             = 5;  // 强制更新
};

message TsoResponse {
    required OpType          op_type           = 1;
    optional ErrCode         errcode           = 2;
    optional TsoTimestamp    start_timestamp   = 3; // 申请的第一个时间戳
    optional int64           count             = 4; // 申请的个数    
    optional string          errmsg            = 5;
    optional int64           save_physical     = 6; // 保存的物理时间
    optional int64           system_time       = 7; // 当前的系统时间
    optional string          leader            = 8;
};

class TSOStateMachine : public baikaldb::CommonStateMachine {
public:
    TSOStateMachine(const braft::PeerId& peerId):
                CommonStateMachine(2, "tso_raft", "/tso", peerId) {}
    
    virtual ~TSOStateMachine() {}
    virtual int init(const std::vector<braft::PeerId>& peers);
    
    void gen_tso(const pb::TsoRequest& request, braft::Closure* done);  // 获取时间
    void reset_tso(const pb::TsoRequest& request, braft::Closure* done); // 重置时间
    void update_tso(const pb::TsoRequest& request, braft::Closure* done); // 更新时间

    int sync_timestamp(pb::TsoTimestamp& current_timestamp, int64_t save_physical); // 提交raft log同步时间
    void update_timestamp();  // 定期更新

private:
    TsoTimer  _tso_update_timer;  // 定时器，leader上执行，用于同步时间
    pb::TsoTimestamp _current_timestamp;  // 当前已分配的时间戳
    int64_t _last_save_physical;   // 保存的物理时间
    bool    _is_healty = true;
};
```

