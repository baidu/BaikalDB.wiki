# TSO 请求攒包优化

## TiDB TSO

申请 时间窗口，每个窗口内分配时间戳不需要和follower同步，本地增加物理时间和逻辑时间即可

有三个时间物理时间戳，

1. etcd记录的最大时间戳，切主时确保时间递增，

2. 本地Storage内记录的时间戳和etcd应当一致，

3. 内存中存储的当前时间时间戳，应当小于etcd和本地存储的值

updateTimestamp

1. 本地时间时间戳快接近存在etcd的时间窗口(需要更新etcd的窗口上限)

2. 逻辑时间戳已经分配出超过最大逻辑时间戳的一半（更新本地内存的物理时间即可）

更新频率：

由tso-update-physical-interval 控制，默认50ms，最小1ms，每个物理时间内最多分配262144个逻辑时间，需要更多则需要降低tso-update-physical-interval

## TSO分配逻辑

```go
type TsoRequest struct {
	Header     *RequestHeader `protobuf:"bytes,1,opt,name=header,proto3" json:"header,omitempty"`
	Count      uint32         `protobuf:"varint,2,opt,name=count,proto3" json:"count,omitempty"`
	DcLocation string         `protobuf:"bytes,3,opt,name=dc_location,json=dcLocation,proto3" json:"dc_location,omitempty"`
}
```

每次申请Count个tso

pd服务端接受到请求后调用TsoDispatcher.DispatchRequest

tso请求会被根据请求头携带的pd-forwarded-host 分到不同的请求队列

DispatchRequest将请求发送到对应请求队列，每个请求队列对应一个dispatch 线程

dispatch 循环从请求队列拉取不超过*maxMergeRequests* 个请求进行处理，处理超时时间为3s

请求队列处理逻辑：

累加所有请求的Count得到需要的总计的TSO数目count_sum，调用TSO相关接口获取到分配到的物理时间和最大逻辑时间，然后按顺序分配给各个请求

## client端 tikv

tso 批量请求逻辑在pd-client
tso::tsoDispatcher::handleDispatcher

所有tso请求都需要放到tsoRequestCh 内（调用tsoDispatcher::push 函数）

handleDispatcher 线程在循环内调用FetchPendingRequests 获取当前tsoRequestCh 内的tsoRequest请求，如果maxBatchWaitInterval 参数为0则直接返回，然后client发送请求并处理响应。如果maxBatchWaitInterval 不为0，则在获取tsoRequestCh 内全部请求后还会再等待并持续获取tsoRequestCh内新的请求，以达到攒包的效果

每个请求只请求一个tso，真正发送请求势会把这些请求累加，变成一个一次申请count个tso的请求。

## baikal TSO攒包优化

mate端不变，还是一次rpc请求获取count个tso

baikal端 改造TsoFetcher::get_tso(int64_t count) 接口 对外语义不变，修改内部实现

新增TSOProxy类

新增TsoRequestTask类，表示每个Tso请求，返回信息的位置以及唤醒的条件变量，定时线程会向队列队列写入timeout_flag为true的task表示攒包时间超过给定的时间应当发送tso请求

```cpp
struct TsoRequestTask {
	const pb::TsoRequest* request;
    pb::TsoResponse* response;
    BthreadCond* cond;
    bool timeout_flag = false;
    int64_t timer_id = 0;
};
```

新增TSOProxy类

```cpp
class TsoProxy {
public:
    /**
     * @brief 通过TsoProxy获取tso，对外接口为同步，内部实现为异步
     * @param request tso_request
     * @param response 返回的tso_response
     * @return 操作是否成功
     */
    int get_tso(const pb::TsoRequest& request, pb::TsoResponse& response);

    int init();

    static TsoProxy* get_instance() {
        static TsoProxy instance;
        return &instance;
    }

    void add_to_cached_tasks(const TsoRequestTask& task);

    /**
     * @brief 将多个请求拼成一个，只发送一次rpc
     * @param requests 批量发送的请求
     * @param response rpc响应
     * @return 操作是否成功
     */
    int send_requests(const std::vector<TsoRequestTask>& requests, pb::TsoResponse& response);

    /**
     * @brief 根据rpc的返回结果，按请求加入channel的顺序生成response返回，并 唤醒/decrease 条件变量
     * @param requests 批量发送的请求
     * @return 操作是否成功
     */
    static int process_response(const std::vector<TsoRequestTask>& requests, const pb::TsoResponse& response);

    void reset_timer();

    void add_timeout_flag();

private:
    TsoProxy() : _current_timer_id(0),
                 _tso_request_count_per_batch_avg("tso_request_count_per_batch_avg", &_tso_request_count_per_batch, 1),
                 _tso_count_per_batch_avg("tso_count_per_batch_avg", &_tso_count_per_batch, 1){};

private:
    BthreadTimer _timer;
    std::vector<TsoRequestTask> _cached_tasks;
    bthread_mutex_t _mutex;
    int64_t _current_timer_id;

    // bvar
    bvar::IntRecorder _tso_request_count_per_batch;
    bvar::Window<bvar::IntRecorder, bvar::SERIES_IN_SECOND> _tso_request_count_per_batch_avg;

    bvar::IntRecorder _tso_count_per_batch;
    bvar::Window<bvar::IntRecorder, bvar::SERIES_IN_SECOND> _tso_count_per_batch_avg;
};
}

```

TsoFetcher::get_tso(int64_t count) 内给request创建对应的response和条件变量cond

调用完 TSOProxy::get_tso后立刻在cond上wait

TSOProxy初始化时会设置一个定时器，FLAGS_batch_tso_interval_ms 时间后写入一个假任务触发真实tso请求

每次调用add_to_cached_tasks，如果cache_task没达到最大cache个数，则直接返回，如果达到了最大个数，触发tso请求发送，并重置计时器
