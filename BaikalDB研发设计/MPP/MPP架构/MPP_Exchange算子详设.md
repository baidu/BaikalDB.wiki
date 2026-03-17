# MPP Exchange算子详设

# 背景

- BaikalDB当前主要面向OLTP场景，随着轻舸、文鸾、CRM、RE等场景接入，对OLAP场景高效支持的需求越来越强烈；

- MPP架构是当前解决大数据JOIN、聚合的常用且有效的方式，因此决定支持MPP；

- MPP依赖Exchange算子，Exchange算子使用不同策略来进行节点之间的数据交互；

# BaikalDB MPP计划

## MPP计划树

```bash
SELECT t1.*, t2.*
FROM t1
INNER JOIN t2
ON t1.col1 = t2.col2 AND t1.col2 = t2.col2; 
```

- ER: ExchangeReceiverNode / ES: ExchangeSenderNode

- ES需要以下信息唯一确认发送的ER

   - ER所在实例的ip:port（用于确定上游实例）

   - ER所在查询的log_id（用于确定哪个查询）

   - ER所在的fragment_instance_id（用于确定Fragment下的哪个执行实例）

   - ER的节点id（用于确定Fragment Instance下的哪个ER节点）

## MPP计划执行

- SQL处理步骤

   - Step1: LogicalPlanner中，对SQL进行分析，生成逻辑计划；

   - Step2: PhysicalPlanner中，对逻辑计划进行分析，生成物理计划；

      - Step2.1: 逻辑计划根据各个节点的property，划分成多个fragment，不同的fragment通过网络进行数据交互；

      - Step2.2: 每个fragment根据数据是否需要分桶处理，生成一个或多个fragment instance进行数据处理，不同的fragment instance之间处理的数据正交；

      - Step2.3: 上下游fragment的fragment instance之间，增加ES/ER算子进行数据交互；

   - Step3: PhysicalPlanner中，执行物理计划；

      - Step3.1: 主db启动其他db fragment；

      - Step3.2: 主db从上到下启动自身db fragment；

      - Step3.3: 主db通过SelectManagerNode::open()启动所有store fragment；

      - **Step3.4: ES/ER算子启动后，下游fragment instance通过ES向上游的fragment instance的ER不断发送数据，直到数据处理完成或遇到错误；（Exchange算子实现关注）**

   - Step4: 主db汇总各个fragment处理结果，返回客户端；

- 需要考虑如何在启动store acero前，启动db acero（物理计划启动关注）

# Exchange算子实现

## 功能点

- ES/ER交互接口

- ES/ER连接管理

- ES/ER数据传输

   - 传输类型: 

      - BroadcastType

      - HashPartitionType

      - SinglePartitionType

   - 传输方式:

      - push模式，ES主动发送ER

   - rpc方式:

      - brpc attachment（能否零拷贝解析，iobuf，和arrow适配）

   - 数据结构:

      - 接收数据缓存结构

   - 异常处理

      - region分裂合并场景

      - 缓存超限场景

      - 失败处理场景

      - 超时处理场景

   - MergeSort / 保序

## ES/ER交互接口

```protobuf
enum PlanNodeType {
    ExchangeSenderNode = 40;
    ExchangeReceiverNode = 41;
};

enum ExchangePropertyType {
   AnyType = 1;
   BroadcastType = 2;
   HashPartitionType = 3;
   SinglePartitionType = 4;
//   RANDOM = 5;
};

message ExchangeProperty {
    required ExchangePropertyType type = 1;
    repeated string hash_col_exprs = 2;
};

message NetworkAddress {
    required string hostname = 1;
    required int32 port = 2;
};

message ExchangeDestination {
    required int64 fragment_instance_id = 1;
    required int64 node_id = 2;
    optional NetworkAddress address = 3; 
};

message ExchangeSenderNode {
    required int64 log_id                              = 1; // 本次查询对应的log_id
    required int64 fragment_instance_id                = 2; // 该节点所在fragment instance
    required int64 node_id                             = 3; // 该节点的id
    repeated ExchangeDestination receiver_destinations = 4; // 接收该节点信息
    optional ExchangeProperty exchange_property        = 5; // exchange属性
};

message ExchangeReceiverNode {
    required int64 log_id               = 1; // 本次查询对应的log_id
    required int64 fragment_instance_id = 2; // 该节点所在fragment instance
    required int64 node_id              = 3; // 该节点的id
    repeated bytes addresses            = 4; // 下游ES db实例地址, 需要等到所有db实例都发送EOF才能停止Receive
    repeated RegionInfo regions         = 5; // 下游ES store region信息，需要等到所有region都发送EOF才能停止Receive
};

enum ExchangeState {
    DOING     = 1;
    EOF       = 2;
    EXEC_FAIL = 3;
};

message TransmitDataParam {
   required ExchangeState exchange_state        = 1; // 当前任务执行状态
   required int64 log_id                        = 2; // 本次查询对应的log_id
   required int64 sender_fragment_instance_id   = 3; // 发送端的fragment_instance_id
   required int64 receiver_fragment_instance_id = 4; // 接收端的fragment_instance_id
   required int64 receiver_node_id              = 5; // 接收端的节点id
   required int64 region_id                     = 6; // 当前region id
   required int64 region_version                = 7; // 当前region version
   repeated RegionInfo regions                  = 8; // 分裂更新两个region
//   optional bool is_merge                       = 9; // 是否包含被合并region的信息
};

message DBResponse {
    required ErrCode errcode = 1;
    optional string errmsg   = 2;
};

service DBService {
    rpc trasmit_data(TransmitDataParam) returns (DBResponse);
};
```

```cpp
class ExchangeSenderNode : public ExecNode {
public:
    virtual int init(const pb::PlanNode& node);
    virtual int open(RuntimeState* state);
    virtual int get_next(RuntimeState* state, RowBatch* batch, bool* eos);
    virtual void close(RuntimeState* state);
    virtual int build_arrow_declaration(RuntimeState* state);
};

class ExchangeReceiverNode : public ExecNode {
public:
    virtual int init(const pb::PlanNode& node);
    virtual int open(RuntimeState* state);
    virtual int get_next(RuntimeState* state, RowBatch* batch, bool* eos);
    virtual void close(RuntimeState* state);
    virtual int build_arrow_declaration(RuntimeState* state);
    
private:
    // db_address
    std::unordered_set<std::string> _db_eof_set;
    // region_id
    std::unordered_set<int64_t> _region_eof_set;
};

class AceroExchangeSenderNode : public AceroBaseNode {
public:
    static arrow::Result<arrow::acero::ExecNode*> Make(arrow::acero::ExecPlan* plan, 
                                                       std::vector<arrow::acero::ExecNode*> inputs, 
                                                       const arrow::acero::ExecNodeOptions& options);
    arrow::Result<arrow::compute::ExecBatch> ProcessBatch(arrow::compute::ExecBatch batch) override;               
    int Finish() override;
    const char* kind_name() const override { 
        return "AceroExchangeSenderNode"; 
    }
private:
    ExchangeSenderNode* _sender_node;
};

class ExchangeReceiverVectorizedReader : public arrow::RecordBatchReader {
public:
    std::shared_ptr<arrow::Schema> schema() const override { 
        return _schema;
    }
    int init(SelectManagerNode* select_node, RuntimeState* state);
    arrow::Status ReadNext(std::shared_ptr<arrow::RecordBatch>* out) override;
    
private:
    ExchangeReceiverNode* _receiver_node;
    std::shared_ptr<arrow::Schema> _schema;
};
```

- ExchangeSenderNode

   - baikaldb算子，MPP计划树中发送节点；

- ExchangeReceiverNode

   - baikaldb算子，MPP计划树中接收节点；

- AceroExchangeSenderNode

   - acero算子，ProcessBatch()时，接收下游算子吐上来的数据进行hash分桶，并发送到对应的上层ER；

   - 需要适配只有一个Batch时，该batch为行数据的场景

- ExchangeReceiverVectorizedReader: 

   - acero算子，作为SourceNode，ReadNext()时，将ES发送到ER的数据输入acero；

## ES/ER连接管理

```cpp
class ExchangeSenderNode : public ExecNode {
public:
    class Channel;
};

class ExchangeSenderNode::Channel {
public:
    // 初始化创建brpc Channel
    int init();
    // 发送数据
    int send();
    // 关闭处理
    int close();
private:
    int64_t _dst_fragment_instance_id = -1; // 接收方fragment_instance_id
    int64_t _dst_node_id = -1;              // 接收方节点id
};
```

- 实际发送数据时，由ES向ER发起连接请求；

- ES中定义Channel结构体，该结构体功能包括:

   - BRPC Channel创建；

   - 将ES下游节点数据hash分桶后，一次性发送给上层ER；

      - 分批发发送类似starrocks

## ES/ER数据传输

### 传输类型

#### BroadcastType

- ES向每个ER发送同一份数据；

#### HashPartitionType

- ES根据分区键（一个或多个），将数据分成多份，每一份发送到对应ER；

- 参考arrow compute算子进行hash计算和scatter

   - 参考Hashing32::HashBatch(): 获取一个arrow::ExecBatch中，某几列生成的hash值，每一行生成一个hash值；根据hash值获取属于同一个桶的行号；*// 该函数最近被调整为arrow内部使用，不当做第三方库使用: *[*https://github.com/apache/arrow/pull/40484*](https://github.com/apache/arrow/pull/40484)

   - arrow::compute::Take(): 从arrow::ExecBatch中，根据行号，获取每个桶的所有行数据生成新的arrow::ExecBatch；

#### SinglePartitionType

- HashPartitionType分区为1的退化形式

### 传输方式

- push模式，ES往ER推数据；

### rpc方式

- 采用brpc attachment方式，将数据直接填充到attachment；

### 数据结构

#### ER接收数据缓存结构

- ExchangeReceiverNode: Exchange算子接收节点，包含一个DataStreamReceiver；

- DataStreamReceiver: 接收下游fragment instance发送的数据，包含多个SenderQueue；

   - 如果包含merge sort，则将不同下游发送的数据放在不同的SenderQueue中；

   - 如果不包含merge sort，则将不同下游发送的数据放在同一个SenderQueue中；

- SenderQueue: 缓存下游fragment instance发送的数据；

- DataStreamManager: 全局唯一变量，管理所有的DataStreamReceiver；

   - ER init()时，建立DataStreamReceiver，并将DataStreamReceiver注册到DataStreamManager；

   - DataStreamReceiver::close()时，将DataStreamReceiver从DataStreamManager注销；

```cpp
class DataStreamManager {
private:
    // <hash(log_id, fragment_instance_id, node_id), DataStreamReceiver>
    std::unordered_map<int64_t, std::shared_ptr<DataStreamReceiver>> _receiver_map;
};

class DataStreamReceiver {
private:
    // <sender_fragment_instance_id, SenderQueue*>
    std::unordered_map<int64_t, SenderQueue*> _sender_queue_map;
};

class SenderQueue {
public:
    int get_batch(std::shared_ptr<arrow::RecordBatch>& batch);
    int add_batch(std::shared_ptr<arrow::RecordBatch> batch, ::google::protobuf::Closure* done);
    
private:
    bthread::Mutex mu;
    bthread::ConditionVariable cond;
    bool _is_cancelled = false;
    std::queue<std::shared_ptr<arrow::RecordBatch>> _data_queue;   // ES发送的数据队列
    std::queue<google::protobuf::Closure*> _penging_closure_queue; // 缓存数据超限时，延迟done->Run()
};
```

- 结构说明:

   - log_id: 本次查询的log id；

   - fragment_instance_id: ER所在的fragment instance的id；

   - node_id: ER节点id

   - sender_fragment_instance_id: 下游ES所在的fragment instance的id；

- 交互流程:

   - Step1: 下游ES调用db接口，将数据发送到db；

   - Step2:  db根据请求元信息（log_id + fragment_instance_id + node_id），定位到ER所对应的DataStreamReceiver；

      - 如果包含merge sort，则数据存入到DataStreamReceiver中不同下游sender_fragment_instance_id对应的queue中；

      - 如果不包含merge sort，则所有数据存入到DataStreamReceiver中sender_fragment_instance_id为0对应的queue中；

   - Step3: ER从对应的DataStreamReceiver的SenderQueue中，获取数据传给父节点；

### 异常处理

#### Region分裂/合并

- 分裂场景:

   - store fragment ES第一次发送数据到上层每一个ER时，带上region_id/region_version/_new_region_infos；

   - 上层ER发现version old，则将新region info添加到元信息，保证新reigon发送了EOF之后才能停止receive；

- 合并场景:

   - region新增参数_be_merged_region_info: 用于记录合并了哪个region；

   - store fragment ES第一次发送数据到上层每一个ER时，带上region_id/region_version/_be_merged_region_info；

   - 上层ER发现version old时，更新元信息，将被合并region从元信息中删除，同时将合并后的region加入到元信息中；

#### 缓存数据超限处理（待定）

- 不立即返回done，将done放到_pending_closures中；

#### 失败处理

- ES/ER向上游节点返回失败

- ES执行到一半挂了

   - OnRPCDone::handle_response()中将fragment发到新的store上执行会如何？

      - ER节点记录每个ES fragment_instance_id对应的包序号（_packet_seq），对于重发场景，跳过已经处理的包数据；

- ER执行到一半挂了

   - 查询失败，如何通知所有的fragment？

#### 超时处理

- 发送端（ES)

   - rpc超时时间

- 接收端（ER）

   - 方式一: get_batch()获取不到数据超时

   - 方式二: 起一个bthread，检查所有fragment是否执行超时，并向这些超时的fragment中的各个节点发送终止命令；

### 保序（本期不做）

- 方式一: 上一个batch发送完才发送下一个batch；（doris）

- 方式二: batch之间可以并发发送，通过滑动窗口保序（starrocks）

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/resources/MPP_Exchange%E7%AE%97%E5%AD%90%E8%AF%A6%E8%AE%BE_image_001.png)

   - _max_continuous_acked_seqs[i]表示，第i-th 个 Fragment Instance 中，连续 ack 的最大seq_id

   - _request_seqs[i]表示，第i-th 个 Fragment Instance 中，已发送的 request 的最大seq_id

# 全局索引

全局索引场景，二级索引表不使用ES/ER节点，主表上使用ES/ER；

tidb支持sort merge join（[https://cn.pingcap.com/blog/tidb-source-code-reading-15/](https://cn.pingcap.com/blog/tidb-source-code-reading-15/)） / doris目前不支持（[https://github.com/apache/doris/issues/20126#event-11635933098](https://github.com/apache/doris/issues/20126#event-11635933098)）

# 排期

## ES如何唯一确认ER

- ER所在实例的ip:port（用于确定上游实例）

- ER所在查询的log_id（用于确定哪个查询）

- ER所在的fragment_instance_id（用于确定Fragment下的哪个执行实例）*// 一个Fragment可能生成多个Fragment Instance执行，每个Fragment Instance处理一个Hash桶数据*

- ER的节点id（用于确定Fragment Instance下的哪个ER节点）*// 一个Fragment Instance下如果存在join节点，join节点下会有两个ER，下游的ES需要确定是发给左ER还是右ER*

## 合并场景

- 当前baikaldb merge场景下，可能会重复请求相同的region_id；

   - MERGE前: region1、region2

   - MERGE后: region2（region2合并了region1）

      - 在心跳同步到db前，db访问了region1、region2，handle_version_old()处理region1时会去访问region2，handle_version_old()处理region2时会重新一次region2；

   - FetcherStore中对重复的region，只取最后返回的数据；

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/resources/MPP_Exchange%E7%AE%97%E5%AD%90%E8%AF%A6%E8%AE%BE_image_002.png)

- Exchange合并场景处理逻辑

   - 上面的场景中，无论访问merge前的region1还是region2，最后都会被重新路由到region2，因此可以在region2新增参数，将被合并的region1的信息返回到ER；

      - region新增参数_be_merged_region_info: 用于记录合并了哪个region；

      - store fragment ES第一次发送数据到上层每一个ER时，带上region_id/region_version/_be_merged_region_info；

      - ER发现version old时，更新元信息，将被合并region从元信息中删除，同时将合并后的region加入到元信息中；

## 失败处理

- ES所在实例异常/执行超时/Backup机制等，SelectManagerNode可能会重新向region其余peer的store发送请求；因此，ER可能收到重复的数据，需要在ER接收数据时进行处理，保证数据不重复；

   - ER参考FetcherStore处理逻辑

      - std::map<int64_t, RegionReturnData>: 每个region的数据单独存储，重复接收的数据，只保存最后一次接收结果；

      - ES一次性将一个Region的数据返回到ER；

      - ER将全部数据接收完毕之后，才开始往上层节点送数据；

         - 优点: 

            1. region数据处理逻辑简单；

            2. 与FetcherStore逻辑保持一致，重复region接收的数据只处理最后接收到的；

            3. 可以复用SelectManagerNode中的FetcherStoreVectorizedReader::ReadNext()逻辑；

         - 缺点

            1. 性能可能受影响，需要等待全部数据接收完毕；

# CR参考

- ExchangeSenderNode

   - baikaldb Exchange算子中的发送侧，向上游所有ER发送数据；

   - 相关结构体:

      - Channel

         - 包含brpc::Channel，封装与上游ER交互接口；

         - 需要等上一个rpc结束后，才开启下一个rpc；

      - OnRPCDone

         - 异步接口的Closure；

      - AceroExchangeSenderNode

         - Acero算子，接收下层节点，并按hash分区发给上游；

         - Hash算法直接使用Acero的Hashing32::HashMultiColumn()；

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/resources/MPP_Exchange%E7%AE%97%E5%AD%90%E8%AF%A6%E8%AE%BE_image_003.png)

- ExchangeReceiverNode

   - baikaldb Exchange算子中的接收侧，接收下游ES数据；

   - 相关结构体:

      - ExchangeReceiverVectorizedReader

         - Acero算子，从DataStreamReceiver中获取下游ES的数据，输入到acero中，FLAGS_chunk_size为一批；

         - 当下游ES上传数据与上游ER数据不一致时，进行schema转换，将RecordBatch的列顺序和列类型转成与ER的schema相匹配；

- DataStreamReceiver

   - ExchangeReceiverNode和DataStreamReceiver一一对应，接收下游ES节点发送数据并缓存到SenderQueue中；

   - 管理本次需要接收的全部下游ES集合:

      - 下游ES表示:

         - Db ES: "db_" + std::to_string(sender_destination.fragment_instance_id())

         - Store ES: "store_" + std::to_string(region_id)

         - 用std::unordered_set<std::string> _should_do_set表示应该处理的全部下游ES，用std::unodered_set<std::string> _done_set表示已经处理的下游ES；

      - 下游ES数据处理:

         - 重复数据以第一次为准，如果新发送的数据对应的下游ES在_done_set中存在，则直接丢弃该数据；（*对应merge场景重复发送同一个region数据*）

         - 下游发送RecordBatch的需要连续，跳过已经处理的RecordBatch；

            - Db ES分批发送数据，每批数据为RecordBatch；（网络重试可能导致ER接受到两个相同的RecordBatch）

            - Store ES整个region数据一次性发送，对应一个RecordBatch；

         - 新发送的数据对应的下游ES没有出现在_should_do_set，返回错误；

   - Region版本管理:

      - Region::validate_version()发现db的version落后，则主动向上游所有ER发送版本更新请求；ER接受到该请求后，会做如下处理:

         - 删除掉被merge的region

         - 添加上split出来的region

         - 将已有region_info更新为version更高的region_info

   - 相关结构体: 

      - SenderQueue

         - 阻塞队列，缓存下游ES发送到ER的数据，存储数据结构为arrow::RecordBatch；

            - 队列为空，且非done/cancelled/failed状态则阻塞；

            - 队列不为空，非cancelled/failed状态状态，返回队首元素；

            - cancelled/failed状态状态，返回错误；

- DataStreamManager

   - 单例，管理进程中所有的DataStreamReceiver；
