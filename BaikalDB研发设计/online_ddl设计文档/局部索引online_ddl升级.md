# 局部索引online ddl升级

主要工作：

任务下发：选择与 region所在 store同机房 db。

事务相关

- 开启事务

   - 使用全局二级索引方案，在db等待所有 write_only 前所有事务结束。

   - db读取100条，然后写100条数据，给txn_id赋值，store直接走2pc写入这些数据

- 关闭事务

   - 写索引数据，db读取100条，然后写100条数据，store直接走1pc写入这些数据

执行计划升级

- 下发执行计划到主表，scan不加锁，lock-primary+put_secondary结合在一个plan一起下发

### 要点回顾：

## 1.谷歌 F1 Online DDL 

F1是Google自主研发的分布式数据库，采用计算与存储分离的架构，存储层采用Spanner作为分布式KV存储引擎。

### 能不能同步完成从 0 的 1切换？

- 孤儿索引:  

![图片](https//www.zhihu.com/equation_tex=IndexKV%28E%2Cx%29)

- 存在，对应的

![图片](https//www.zhihu.com/equation_tex=RowKV%28x%29)

- 却不存在，IndexKV成了垃圾数据；（新版本写入，旧版本删除）

- 索引不完整：

![图片](https//www.zhihu.com/equation_tex=RowKV%28x%29)

- 存在，但是没有对应的  

![图片](https//www.zhihu.com/equation_tex=IndexKV%28E%2Cx%29)

- 。导致用户查不到数据。（旧版本写入）

### 异步完成从 "0" 到 "1" 的切换！

1.absent->delete-only->write-only+Reorg->public

2.lease

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/online_ddl%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3/resources/%E5%B1%80%E9%83%A8%E7%B4%A2%E5%BC%95online_ddl%E5%8D%87%E7%BA%A7_image_001.jpg)

[https://zhuanlan.zhihu.com/p/120719499](https://zhuanlan.zhihu.com/p/120719499)

### baikaldbKV存储编码

类型keyvalue主键索引region_id+index_id(table_id)+主键字段除主键外所有字段唯一索引region_id+index_id+索引字段主键字段非唯一索引region_id+index_id+索引字段+主键字段空

### 论文映射到baikaldb的具体实现

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/online_ddl%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3/resources/%E5%B1%80%E9%83%A8%E7%B4%A2%E5%BC%95online_ddl%E5%8D%87%E7%BA%A7_image_002.png)

在F1论文中，DDL的执行者是F1 servers，所以在节点之间做状态协调时，协调的是F1这个分布式集群组。具体到本项目的实现，DDL的执行者是baikaldb模块，协调baikaldb模块中，这些机器间的索引状态是否满足论文当中提到的同步。

##### 索引添加执行流程

完整的索引添加流程，会经历①命令行执行索引添加->②生成ddl对应的逻辑计划->③meta交互，加索引的操作需要meta知晓->④meta走状态机初始化ddl任务->⑤控制状态扭转->⑥下发任务到baikaldb等流程

整体代码逻辑执行如下:

(1)LogicalPlanner::analyze():作为入口，构造DDLPlanner，planner.reset(new DDLPlanner(ctx))，planner->plan()执行plan()

(2)DDLPlanner::plan():plan完成和meta_server的交互，将加索引的命令传达至meta_server，meta_server调用接口meta_manager。

(3)MetaServer::meta_manager():该接口根据操作类型的不同做请求类型分发，OP_ADD_INDEX类型操作调用process_schema_info

(4)process_schema_info():该接口内部走状态机的process接口，_meta_state_machine->process()

(5)_meta_state_machine->process():process接口内部，将加索引任务抽象为raft任务，并提交任务_node.apply(task)

(6)meta模块状态机apply日志:MetaStateMachine::on_apply()，根据日志类型不同，加索引操作对应的接口为:TableManager::get_instance()->add_index(request, iter.index(), done);

(7)add_index():该接口内容比较多，为了讨论和主题相关的内容，我们只需要看内部do_add_index()接口，这个接口和我们的ddl任务处理逻辑有关联。

(8)init_index_ddlwork:add_index调用init_index_ddlwork，内部实现需要获取region信息，同时需要持久化至rocksdb

至此，索引添加的命令从发出到ddl任务初始化完成，大致就是上面的八个流程，而初始化好的任务的状态扭转和下发是meta模块的单独线程轮询处理。DDL任务处理的主线程的轮询入口为:int DDLManager::work()，work()调用add_index_ddlwork()流程，这个流程是需要用到F1论文提及到的状态跳转机制的，我们单独拆分一个模块讨论:

#### DDL任务状态控制实现:

在早先的一版DDL实现中，DDL任务的状态扭转(详见下面**状态说明**)是由meta和store之间的心跳进行同步的，即store模块和meta模块共同维护一份DDL任务的状态扭转。现在，经过改版以后，store不再单独维护DDL任务的状态跳转。

现在的设计中，DDL任务的状态跳转仅由meta控制，控制逻辑的具体实现详见模块:src/meta_server/ddl_manager.cpp::add_index_ddlwork(pb::DdlworkInfo& ddl_work)。控制的基本思想如下:

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/online_ddl%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3/resources/%E5%B1%80%E9%83%A8%E7%B4%A2%E5%BC%95online_ddl%E5%8D%87%E7%BA%A7_image_003.png)

##### 状态变更判定依据:

StatusChangePolicy::should_change()函数:以table_id为粒度，保存当前正在添加索引到达此状态的初始时刻。meta专门控制状态扭转的转线程会不断轮询，meta判断当前时刻，索引在state_a这个状态持续时长已经超过5 * FLAGS_ddl_status_update_interval_us(5倍的interval时间长度)，我们认为db和store已经**完成schema更新**了，直白点说认为db之间索引的状态更新了，db之间的索引状态同步上了。此时should_change返回true，认为任务状态可以跳转到下一步。

##### db和store依靠心跳上报同步schema:

紧跟上一点，所谓schema更新，目的是为了让db和store的索引状态更新。为了清晰说明是怎么做的，我们可以留意SchemFactory::update_table(const pb::SchemaInfo& table)函数。全文搜索这个函数，观察到其调用列表为:

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/online_ddl%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3/resources/%E5%B1%80%E9%83%A8%E7%B4%A2%E5%BC%95online_ddl%E5%8D%87%E7%BA%A7_image_004.png)

db和store模块完成索引schema信息的更新，本质都是通过db和store的心跳上报，上报完了以后，拿取心跳返回的response，处理response来更新schema信息。详细见:BaikalHeartBeat::process_heart_beat_response和Store::process_heart_beat_response。

##### 不同状态节点,meta要做什么:

DDL任务合计如下状态:(IS_NONE->IS_DELETE_ONLY->IS_WRITE_ONLY->IS_WRITE_LOCAL->IS_PUBLIC)。IS_NONE到IS_WRITE_ONLY之前meta没有什么特别的动作，状态停留时间长度满足要求就可以跳转。具体说明IS_WRITE_ONLY和IS_WRITE_LOCAL的动作:

######       IS_WRITE_ONLY

此状态下，meta要等待当前添加索引的表，其表上所有的事务做完，事务做完后，才可状态跳转至IS_WRITE_LOCAL

######      IS_WRITE_LOCAL

以region为粒度遍历ddl任务，选择合适的db(寻找合适的address)下发任务，保存在指定的map中，具体的DDL任务的执行流程由单独的baikaldb线程来执行，包括执行计划的产生和发送。meta这边控制DDL任务的状态扭转的流程，做到这儿就算差不多结束了。

#####  baikaldb执行DDL任务: 

###### ①baikaldb心跳取回具体的ddl任务信息:

BaikalHeartBeat::process_heart_beat_response流程，处理从meta获取的response，执行TaskFactory<TaskType>::process_heartbeat，得到具体任务，存入map。

###### ②DDL任务的执行线程:

在TaskManager抽象类中，fetch_thread是执行DDL任务的主线程，bthread并发线程组:_workers，按照不同region之间(pb::RegionDdlWork work)，并发完成一张表上不同region的ddl任务执行。各个bthread的任务函数为process_ddl_work，如下所示:

```cpp
void TaskManager::process_ddl_work(pb::RegionDdlWork work) {
    DB_NOTICE("begin ddl work task_%ld_%ld : %s", work.table_id(), work.region_id(), work.ShortDebugString().c_str());
    int ret = 0;
    SmartSocket client(new NetworkSocket);
    client->query_ctx->client_conn = client.get();
    client->is_index_ddl = true;
    client->server_instance_id = NetworkServer::get_instance()->get_instance_id();
    //ms
    client->txn_timeout = 40000;
    std::unique_ptr<DDLWorkPlanner> planner_ptr(new  DDLWorkPlanner(client->query_ctx.get()));
    ret = planner_ptr->set_ddlwork(work);

    ret = planner_ptr->plan();
    
    ret = planner_ptr->execute();
}
```

DDL任务类似于日常的sql查询语句的写入语句，需要生成具体的执行计划随后发送给存储模块store完成写入执行。因此，process_ddl_work主要做几件事:

①获取需要连接实例的instance_id

②构造并初始化一个DDL任务的执行计划

③最后，执行这个执行计划，execute后，索引的kv数据写入rocksdb底层存储，完成最终变更。

## 2.全局二级索引online DDL

**状态说明**：

- none：该索引对任何操作不可见。

- delete only：该索引只对delete操作可见，对insert、select等不可见。

- write only：该索引只对write操作（update、insert、delete）可见，不能读。

-  write local：数据重新组织过程，即插入新二级索引kv。

-  public：索引对任何操作可用。

增加流程：

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/online_ddl%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3/resources/%E5%B1%80%E9%83%A8%E7%B4%A2%E5%BC%95online_ddl%E5%8D%87%E7%BA%A7_image_005.png)

要点：

- 状态同步保证，目前两个心跳时长之后，可以认为db、store的状态已经更新

- WRITE_ONLY之前开始的事务执行完成之后才能开始WRITE_LOCAL

- 错误处理

**执行计划**：

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/online_ddl%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3/resources/%E5%B1%80%E9%83%A8%E7%B4%A2%E5%BC%95online_ddl%E5%8D%87%E7%BA%A7_image_006.png)

create_txn_dml_node

删除全局二级索引：

1、延迟删除：设置disable，之后延迟删除（例如一天后删除）。

2、快速回滚：在真实删除之前，可以enable

IS_PUBLIC->IS_WRITE_LOCAL->IS_WRITE_ONLY->IS_DELETE_ONLY->IS_NONE->OP_REMOVE_GLOBAL_INDEX_DATA(删除二级索引region即可)

## 3.局部二级索引

添加流程：

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/online_ddl%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3/resources/%E5%B1%80%E9%83%A8%E7%B4%A2%E5%BC%95online_ddl%E5%8D%87%E7%BA%A7_image_007.png)

执行计划：

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/online_ddl%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3/resources/%E5%B1%80%E9%83%A8%E7%B4%A2%E5%BC%95online_ddl%E5%8D%87%E7%BA%A7_image_008.png)

- 100条一个batch，返回db最大的record用于路由和扫描

- 事务非事务混用问题，增加is_doing_ddl判断，在执行DDL过程中的写入都走事务逻辑

- 全文索引

删除局部二级索引：

保留功能：

1、延迟删除：设置disable，之后延迟删除（例如一天后删除）。

2、快速回滚：在真实删除之前，可以enable

删除实现：

1.索引增加IS_DELETE_DATA状态，IS_PUBLIC->IS_WRITE_LOCAL->IS_WRITE_ONLY->IS_DELETE_ONLY→IS_DELETE_LOCAL→IS_NONE

2.Store更新索引状态IS_DELETE_LOCAL时触发删除索引操作，使用remove_range删除数据

