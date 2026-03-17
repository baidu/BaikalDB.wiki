# 限制单store上region并发数

# 

# 一.背景

目前，baikaldb和baikalStore的交互通过_fetcher_store来实现，当sql涉及到多个region和多个store实例时，单机store上region之间的请求并发进行，并发度为20，不同store实例之间的请求串行进行。

针对，单机store上并发度为20的情景下，业务大sql涉及region数量较多时，可能会造成store打满的情况。**需要针对业务没有出现过的sql进行并发限制，手工sql可能造成影响面过大，避免store再次打满。**

# 二.分析和应用

## sql统计信息相关的数据结构(位于SchemaFactory中)

_double_buffer_big_sql**_double_buffer_sql_stat**大sql集合sql相关的stat统计

_double_buffer_sql_stat 对应std::unordered_map<uint64_t, std::shared_ptr<SqlStatistics>>，SqlStatistics主要作用为:统计业务sql的出现情况和扫描信息等，简要说明如下:

SqlStatistics统计信息int64_t counter出现次数int64_t latency_us_9999int64_t latency_usint64_t scan_rows_9999各种分位值扫描量等信息统计，分位值信息主要用堆维护，堆的维护过程实现过程参考文档 (动态超时机制)const int64_t SQL_COUNTS_RANGE一个阈值，主要是为了大于该阈值的认为该sql为非手工sql

- sql统计信息相关的聚合函数:

baikaldb中收集聚合相关的函数实现主要在prrint_agg_sql(   )当中，定时线程收集，整段逻辑主要做了以下几件事情:

create_sql_stat( )新建sql对应的统计信息结构SqlStatistics，完成该签名的sql信息收集insert_agg_sql( )填充表格baikaldb_trace_infoinsert_agg_sql_by_sign( )填充表格sign_family_table_sign

> baikaldb_trace_info主要是收集当天所有签名对应的sql的统计信息(扫描量和过滤值 时延等)    sign_family_table_sign主要是为了收集每种签名对应的操作信息(增删查改 表名)

## BvarMap信息统计(每条sql对应的所有索引的扫描信息)

①BvarMap主要是为了辅助计数统计结构bvar::Adder<BvarMap> _sql_agg_cost，完成每条sql，对应的index索引的扫描量、数量、过滤量、region数量等信息累加。

②BvarMap中的internal_map:  sample_sql => (index_id => SumCount)，统计每条sql不同索引的信息

## 相关开关变量的使用

开关FLAGS_open_single_store_concurrency_limitbaikaldb_start_timebaikaldb的启动时间并发限制限定为1观测时间长度(baikaldb启动到可以限制并发的时间长度)FLAGS_baikaldb_observation_time_length

## 限制逻辑

打开统计开关

限制单个store的并发数为个位数baikaldb启动时间超过观测时长sql为手工sql(SqlStatistics中的counter数量超过3)其他情况单个store的并发数仍然为20

## 时长统计

(1).新增_baikaldb_start_time置于SchemaFactory中，统计baikaldb的起始时间，用于运行时长获取

(2).分析运行时长，得到butil::get_timeofday_us()减去_baikaldb_start_time进行分析。

# 三、简要测试:

- pvback登录e0，选择大表wordinfo_for_yms_test和userinfo20

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E8%B5%84%E6%BA%90%E9%99%90%E5%88%B6/resources/%E9%99%90%E5%88%B6%E5%8D%95store%E4%B8%8Aregion%E5%B9%B6%E5%8F%91%E6%95%B0_image_001.png)

- 

region数量是502个满足多store多region的情况。

完成全表扫描，select * from wordinfo_for_yms_test 观测e0集群下baikalStore的情况。

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E8%B5%84%E6%BA%90%E9%99%90%E5%88%B6/resources/%E9%99%90%E5%88%B6%E5%8D%95store%E4%B8%8Aregion%E5%B9%B6%E5%8F%91%E6%95%B0_image_002.png)

测试监控的结果为(集群:opera-e0-baikalStore-000-bj.FENGCHAO.dbl)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E8%B5%84%E6%BA%90%E9%99%90%E5%88%B6/resources/%E9%99%90%E5%88%B6%E5%8D%95store%E4%B8%8Aregion%E5%B9%B6%E5%8F%91%E6%95%B0_image_003.png)

- 测试结论描述:

线下e0的store集群，执行扫描全表的操作以后，观察bthread CPU等指标，未发现显著的异常，限定并发后store不会出现打满的情况。

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E8%B5%84%E6%BA%90%E9%99%90%E5%88%B6/resources/%E9%99%90%E5%88%B6%E5%8D%95store%E4%B8%8Aregion%E5%B9%B6%E5%8F%91%E6%95%B0_image_004.png)

其中，签名"17527277232940891418"对应了扫描全表wordinfo_for_yms_test的sql，并发数被限制。其余的签名对应的sql当第一次发送时，涉及多store多region情况时，并发数被限制，符合我们设计的时候的预期，设计预期是避免业务有时误发系统未知的大sql时，限制并发量避免打满。

## 子查询bugfix后测试情况:

先前子查询生成时，没有形成签名sign，导致限制并发的功能并没有生效。补充签名后，测试如下:

测试sql如下：select rstat from (select * from userinfo where userid>=100009)as t1;  选择表为userinfo表，扫描全表后的执行结果为如下，单store受到并发限制:

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E8%B5%84%E6%BA%90%E9%99%90%E5%88%B6/resources/%E9%99%90%E5%88%B6%E5%8D%95store%E4%B8%8Aregion%E5%B9%B6%E5%8F%91%E6%95%B0_image_005.png)

store集群的整体情况如下:

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E8%B5%84%E6%BA%90%E9%99%90%E5%88%B6/resources/%E9%99%90%E5%88%B6%E5%8D%95store%E4%B8%8Aregion%E5%B9%B6%E5%8F%91%E6%95%B0_image_006.png)

# 
四:子查询分段统计代码调整

- 非相关子查询信息统计:

先前的设计中，我们在state_machine.cpp模块中，整条sql执行完成以后，对整条sql的扫描行数和total_time总执行时长进行统计，用做分析。现在，子查询sql的执行可以理解为嵌套进行，如:

select id from a where id in(select id from b where id in(select id from c where ...))执行，抽象为三个sql嵌套执行，从里到外。所以我们需要统计最内层'select id from c where ... '，中间层select id from b where id in (...)，最外层select id from a where id in (...)三部分的执行情况。

- 调整思路:

1.将先前_print_query_time模块中，sql执行整体时间统计，拆分到每段子查询计划执行的过程中完成，可以联想，既然之前的总时间可以统计，那么先前的实现逻辑肯定是存在累加求和每次执行结果的过程。所以，我们每次迭代累加的结果在执行完成后立刻保存，而不是最后执行完成保存。

原因:复用的思想:

①先前update_ctx_stat_info:入参RuntimeState表示上次执行的状态，我们取出上次执行状态中的扫描行数、region数等，state_info是整条sql执行的中间状态，我们需求就是**保存这个中间态以及这个中间态对应的签名。修改后的逻辑见第二张代码块。**

```cpp
void QueryContext::update_ctx_stat_info(RuntimeState* state) {
    stat_info.num_returned_rows += state->num_returned_rows();
    stat_info.num_affected_rows += state->num_affected_rows();
    stat_info.num_scan_rows += state->num_scan_rows();
    stat_info.num_filter_rows += state->num_filter_rows();
    stat_info.region_count += state->region_count;
}
```

```cpp
void QueryContext::update_ctx_stat_info(RuntimeState* state, int64_t query_total_time) {
    stat_info.num_returned_rows += state->num_returned_rows();
    stat_info.num_affected_rows += state->num_affected_rows();
    stat_info.num_scan_rows += state->num_scan_rows();
    stat_info.num_filter_rows += state->num_filter_rows();
    stat_info.region_count += state->region_count;
    if ((stmt_type == parser::NT_SELECT || stmt_type == parser::NT_SELECT_FEILD) && stat_info.error_code == 1000) {
        auto sql_info = SchemaFactory::get_instance()->get_sql_stat(state->sign);
        if (sql_info == nullptr) {
            sql_info = SchemaFactory::get_instance()->create_sql_stat(state->sign);
        }
        sql_info->update(query_total_time, stat_info.num_scan_rows);
        DB_NOTICE("update sql sign is [%lu], num_scan_rows is [%ld], total_time is [%ld]", 
            state->sign, stat_info.num_scan_rows, query_total_time);
    }
}
```

2.修改并发限制方式，先前将并发限制逻辑耦合在fetcher_store的run执行模块，考虑到fetcher_store内的代码和逻辑冗余量大，将并发限制放在执行计划执行前处理，函数封装在RuntimeState模块中。

原因:RuntimeState在整个sql执行过程中贯穿始终，表示一种状态，并发限制状态放在state中，可以被fetcher_store使用，后续如果有新的并发限制逻辑，也方便在RuntimeState内部做分析，随时修改随时被使用。

```cpp
int LogicalPlanner::exec_subquery_expr(QueryContext* sub_ctx) {//子查询执行前，在逻辑计划中完成是否需要限制并发的逻辑判断
    int ret = PhysicalPlanner::analyze(sub_ctx);
    if (ret < 0) {
        DB_WARNING("exec PhysicalPlanner failed");
        return -1;
    }
    RuntimeState& state = *sub_ctx->get_runtime_state();
    ret = state.init(sub_ctx, nullptr);
    if (ret < 0) {
        DB_WARNING("init RuntimeState failed www");
        return -1;
    }
    state.set_is_expr_subquery(true);
    if (sub_ctx->stmt_type == parser::NT_SELECT || sub_ctx->stmt_type == parser::NT_SELECT_FEILD) {
        state.set_single_store_concurrency();//并发限制
    }
    /*
        执行
    */ 
}
//并发限制逻辑
void RuntimeState::set_single_store_concurrency() {
    _single_store_concurrency = FLAGS_single_store_concurrency;//默认并发度为20
    int64_t baikaldb_alive_time_us = SchemaFactory::get_instance()->get_baikaldb_alive_time_us();
    if (baikaldb_alive_time_us < FLAGS_baikaldb_alive_time_s * 1000 * 1000LL) {//baikaldb重启运行时长满足FLAGS_baikaldb_alive_time_s时，才走后续限制并发逻辑
        return;
    }
    if (sign == 0) {
        return;
    }
    auto schema_factory = SchemaFactory::get_instance();
    auto sql_stat_ptr = schema_factory->get_sql_stat(sign);
    if (sql_stat_ptr == nullptr || sql_stat_ptr->counter < SqlStatistics::SQL_COUNTS_RANGE) {//sql没出现过 或者 发的次数太少， 我们做并发限制
        _single_store_concurrency = 1;
        DB_WARNING("select sql is unappropriate sql, need to limit concurrency as one, sql sign is [%lu]", sign);
    }
}
```

3.先前双buffer:DoubleBufferedSql _double_buffer_sql_stat先前是单线程访问，修改后的可能会出现并发访问:

```cpp
std::shared_ptr<SqlStatistics> SchemaFactory::create_sql_stat(int64_t sign) {
    std::shared_ptr<SqlStatistics> info(new (std::nothrow)SqlStatistics);
    auto call_func = [sign](SqlStatMap& mapping, 
            const std::shared_ptr<SqlStatistics>& info) {
        mapping[sign] = info;
        return 1;
    };
    _double_buffer_sql_stat.Modify(call_func, info);
    return info;
}
```

出现并发访问时，保证第一个抢占_modify_mutex的线程，率先向mapping写入sign对应的新info，其余bthreads等待。写入结束后解锁，此时其余bthreads依次取到_modify_mutex，将自身新生成的new info写入mapping，此时mapping的key(sign)对应的value被后到来的new info覆盖，并且将覆盖后的新info返回，我们返回的应该是sign第一次写入的info，这不符合预期。

我们的预期是:第一次抢占到的_modify_mutex的线程正常写入new info，后续其余线程查验如果mapping中存在这个sign，不应该覆盖；同时，结尾应该直接返回第一次抢占_modify_mutex的线程，对应生成的new_info。

修改后逻辑为:

```cpp
std::shared_ptr<SqlStatistics> SchemaFactory::create_sql_stat(int64_t sign) {
    std::shared_ptr<SqlStatistics> info(new (std::nothrow)SqlStatistics);
    auto call_func = [sign](SqlStatMap& mapping, 
            const std::shared_ptr<SqlStatistics>& info) {
        if (mapping.count(sign) == 0) {
            mapping[sign] = info;
        }
        return 1;
    };
    _double_buffer_sql_stat.Modify(call_func, info);
    auto sql_info_update = get_sql_stat(sign);
    return sql_info_update;
}
```

解决问题:

①call_func逻辑，需要判断当前修改的sign是否存在，避免覆盖已经存在的sign对应的info

②修改逻辑结束后，调用一次get_sql_stat，获取到mapping中sign的sql_info，直接return info有问题，因为线程并不知道自己的info是否是第一个写入的，可能是、也可能不是。所以get_sql_stat直接能拿到第一次写入的info。

### 线上小问题的一次分析:

- 多次发送的sql依然受到并发限制，不符合预期。

**原因:**线上对于sql的限制逻辑是:当该sql发送次数少于三次时，我们限制其单store并发数为1；线上一些sql发送次数超过三次后，仍然被限制，**后来排查结果是受到need_statistics标志位影响。**need_statistics为false导致无法被统计(如下所示)。

```cpp
void QueryContext::update_ctx_stat_info(RuntimeState* state, int64_t query_total_time) {
 /**/
    if (stmt_type == parser::NT_SELECT && stat_info.error_code == 1000 && state->need_statistics) {
        auto sql_info = SchemaFactory::get_instance()->get_sql_stat(state->sign);
        if (sql_info == nullptr) {
            sql_info = SchemaFactory::get_instance()->create_sql_stat(state->sign);
        }
        sql_info->update(query_total_time, stat_info.num_scan_rows);
    }
}
```

排查过程中，对多线程原子性操作的理解更深入了一些，记录如下:

- 本例当中的非原子操作:

```cpp
void update(int64_t cost, int64_t scan_rows) {
        std::unique_lock<std::mutex> lock(mutex);
        if (++counter > TOTAL_COUNT) {
        /*
            
        */
        }
 }
```

++counter为非原子操作，等效为如下几个原子步骤:

①load eax, counter ②add eax, 1③store counter, eax

因此，std::unique_lock<std::mutex>lock(...)为了保证多个线程任务(各自进行①②③操作时)保持同步，所谓同步，即能够按照:线程1(①②③)、线程2(①②③)...的顺序一个接一个完成counter++操作，避免多个线程的原子指令顺序不确定导致寄存器中的++操作被相互覆盖，最后结果不符合预期。

- 本例中原子操作:

```cpp
void RuntimeState::set_single_store_concurrency() {
    if (/**/ || sql_stat_ptr->counter/**/) {
        
    }
}
```

代码块中，对counter的读操作是原子的，等效为一个步骤:①load eax, counter。在本例中，counter会被多线程修改也会被多线程读，**多线程的读操作**sql_stat_ptr->counter，不需要加锁，因为如下:

**before:counter在此处读到**

①load eax, counter

②add eax, 1

③store counter, eax

**later:counter在此处读到**

即sql_stat_ptr->counter只会在①②③执行前读取到counter的状态，或者是三个步骤执行完成后读取到counter的状态。**而不会读到①②③三个操作的中间态。这也是我们说的多线程读操作是原子的原因，我们只会读到counter的状态，而不会读到counter被++后的值，在寄存器中的中间态。**

- **结论**

**因此counter统计始终为0，并不是因为读操作没加锁导致，读操作是原子操作，需要从别的角度考虑问题。而访问counter时加锁，能够确保获得counter到下次更新counter这个过程中，counter不被修改。**

- 引申

当业务的sql并发量较高时，多个bthread任务涌入set_single_store_concurrency()逻辑块，多个bthread任务，每个任务都会完成三个步骤:①获取counter②设定当前任务的并发度③更新counter。但是不同任务之间的三个操作之间，并不是相互同步的。可能是:

①6个bthread同时获取counter，发现为0

②6个bthread的并发度都被设定为1

③counter++，同步更新至6

这导致最初的6个任务应该三个受到限制，但是并发度过高，6个全部被限制。

