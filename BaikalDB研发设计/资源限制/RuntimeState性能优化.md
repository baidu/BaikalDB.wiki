# RuntimeState性能优化

相关卡片: 

# RuntimeState占用过多，查询的列数过多时导致

!图片

## 背景说明

### 资源消耗点

MemRowDescriptor::init()调用次数过多，每次在进行select查询时，需要重新BuildFile，查询语句涉及到的列数过多时，资源消耗过大

### 执行流程

baikaldb的client端，发送请求rpc调用，请求对应的region的query接口，内部select接口调用时，完成Message的初始化:

①内部完成RuntimeState初始化

②RuntimeState初始化内，完成MemRowDescriptor初始化

③MemRowDescriptor初始化时内部调用BuildFile

④最终，类FileDescriptor表示一个编译后的.proto 文件；类Descriptor对应该文件中的一个 Message；类FieldDescriptor描述一个 Message实例中的一个字段。

概括来讲，一次select查询，涉及到的多个Tuple形式为vector<pb::TupleDescriptor>，再经过动态编译转换std::map<int32_t, const google::protobuf::Message*> _id_tuple_mapping结构，映射关系为:tuple_id => Messgsage*

## 基本方向

[protobuf的编译到内存块的过程](https://blog.csdn.net/JMW1407/article/details/107223287#ProtoBuf__1)

需要缓存相同签名sql，其tuple元信息经过动态编译构后，建出的Message实例信息。

(1)以线程局部变量的形式做资源分割，每个线程拥有一份自己的缓存

(2)缓存的数据结构形式: std::unordered_map<int64_t, pair<TimeCost, MemRowDescriptor*>>  ，sign => (TimeCost, MemRowDescriptor*)

(3)构造前检查长期未使用的sql，释放其MemRowDesriptor*

## 实现技巧

本例优化实现过程中，thread_local缓存中的MemRowDescriptor*要留意不能析构，否则后续可能会出现core或者是select得到的每一行结果为NULL的情况

```cpp
int Region::select(const pb::StoreReq& request, 
        const pb::Plan& plan,
        const RepeatedPtrField<pb::TupleDescriptor>& tuples,
        pb::StoreRes& response) {
	SmartState state_ptr = std::make_shared<RuntimeState>();
    RuntimeState& state = *state_ptr;
    state.set_resource(get_resource());
    ret = state.init(request, plan, tuples, &_txn_pool, false, _is_binlog_region);
}

int RuntimeState::init(const pb::StoreReq& req,
        const pb::Plan& plan, 
        const RepeatedPtrField<pb::TupleDescriptor>& tuples,
        TransactionPool* pool,
        bool store_compute_separate, bool is_binlog_region) {
	/*
		
	*/
}
```

原先的实现过程中，RuntimeState的构造在Region::select模块中实现，由state_ptr管理，select执行结束state_ptr离开作用域引用计数归0而使得RuntimeState析构，RuntimeState析构带来的结果是内部:MemRowDescriptor _mem_row_desc随之析构。

_mem_row_desc之前动态编译了我们所需的message信息，我们缓存了该对象的指针，我们不能让它跟随RuntimeState析构。

## 解决思路

将对象_mem_row_desc更换为std::shared_ptr风格保管的指针，引用计数控制_mem_row_desc的个数

```cpp
_mem_row_desc = _sql_sign_to_mem_row_descriptor[this->sign].second;//shared_ptr拷贝，外部使用_mem_row_desc可完成后续操作
```



## 修复bug

将_mem_row_desc最初更替为raw指针过程中，调试出现连接数据库直接报core的问题，排查发现原先RuntimeState::init()过程中，_tuple_size==0的情况没有初始化_mem_row_desc，空指针访问报错。初始化现在考虑了size为0的情况。

