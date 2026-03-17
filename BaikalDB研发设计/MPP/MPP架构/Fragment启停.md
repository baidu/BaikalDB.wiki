# Fragment启停

# Fragment发送启停

#### 启动接口

需要的runtime_state参数：

```protobuf
service DBService {
    rpc handle_mpp_dag_fragment(DAGFragmentRequest) returns (DBRes);
}

enum FragmentOpType {
    OP_FRAGMENT_START             = 0; // 启动fragment
    OP_FRAGMENT_STOP              = 1; // 停止fragment执行（执行失败）
};

// message RuntimeState{
//    required int64             runtime_state_id = 1; // 通过runtime_state_id和sub_query_node关联, 每个子查询有自己的runtime_state
//   repeated TupleDescriptor   tuples           = 2;   
// }; 

message DualScanNode { // 需要实现dualScanNode的create_tree
    // required int64             runtime_state_id           = 1;
    optional Plan              sub_query_node             = 1;
    repeated Expr              derived_table_projections  = 2;
    repeated TupleDescriptor   tuples                     = 3;   
};
message DerivePlanNode {
    optional DualScanNode dual_scan_node = 21;
};
message DAGFragmentRequest {
   required FragmentOpType     op            = 1;
   required int64              log_id        = 2;
   repeated Plan               plans         = 3; // fragment_id在plan里面
   repeated TupleDescriptor    tuples        = 4;
   optional int32              fragment_id   = 5;
   optional uint64             sql_sign      = 6;
};
```

#### 启动流程

1. **异步启动副db:** 主db发送OP_FRAGMENT_START给副db, 副db收到请求：

   1. 对plan进行解析，找到对应的和当前实例对应的fragment_instance_id

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/resources/Fragment%E5%90%AF%E5%81%9C_image_001.png)

   2. init, create_tree, open, build, build_arrow_declaration，rpc执行到DeclarationToTableAsync时不再等待，直接返回。

   3. 该bthread直到cancel/执行结束后被销毁。

2. **启动主db: **主db从上到下开始open自身

3. **启动Store: **主db通过fetch_store启动store，同步等待直到数据传输结束

4. 一旦中间遇到任何错误

   1. step1: 主db断开与的store连接

   2. step2: 主db给副db发送OP_FRAGMENT_STOP指令给所有相关副db，副db通过DataStreamManager调用cancel(log_id)来和该log_id相关的fragment。 

   3. step3: 主db停止自身

#### 副db出错

1. fragment 计划本身问题：主db计划也有问题，可以在主db处理

2. fragment 计划没问题，执行过程中出现正常错误，通过es往上返错，主db接收错误调用cancel停止该log_id所有fragment

3. 非主db卡死：**开启一个定时器**检查DeclarationToTableAsync是否成功启动，如果超时，同样通过DataStreamManager告诉主db，主db再发送cancel停止该log_id所有的fragment

   1. 检查整个fragment

#### 列式Schema

方式1：主db直接计算确定好，发送rpc时同时携带schema

#### Store

region 粒度：复用fetcher_store，rpc query(StoreReq) returns (StoreRes)

Batch：

## 参考

问题：

1. 中间某个db重启怎么办，中间突然挂掉怎么办？

2. select_manager_node 的schema为什么是required，transfer_pb会导致schema没有set
