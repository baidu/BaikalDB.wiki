# BaikalStore流控详细设计

## QPS统计

每个签名需要统计两种QPS：1、rocksdb get qps；2、sql qps。使用bvar::PerSecond可以获取某段时间内的qps，满足目前需求。

### bvar::PerSecond

获得之前一段时间内平均每秒的统计值。

```java
bvar::Adder<int> sum;
 
// sum_per_second.get_value()是sum在之前60秒内*平均每秒*的累加值，省略最后一个时间窗口的话默认为bvar_dump_interval。
bvar::PerSecond<bvar::Adder<int> > sum_per_second(&sum, 60);
```

## 令牌桶使用原理

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E8%B5%84%E6%BA%90%E9%99%90%E5%88%B6/BaikalStore%E6%B5%81%E6%8E%A7%E8%AE%BE%E8%AE%A1qos/resources/BaikalStore%E6%B5%81%E6%8E%A7%E8%AF%A6%E7%BB%86%E8%AE%BE%E8%AE%A1_image_001.png)

## 令牌桶实现

两个参数：产生令牌的速率(get_qps * 1000 / burst_window)；

并发窗口(burst_window)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E8%B5%84%E6%BA%90%E9%99%90%E5%88%B6/BaikalStore%E6%B5%81%E6%8E%A7%E8%AE%BE%E8%AE%A1qos/resources/BaikalStore%E6%B5%81%E6%8E%A7%E8%AF%A6%E7%BB%86%E8%AE%BE%E8%AE%A1_image_002.png)

下标为物理时间戳。假设限制qps为6w，并发窗口为100ms，则以每100ms6000个的速率产生令牌。

限制：只能从当前时间窗口内获取令牌；

当前窗口之前的令牌需要抛弃；

当前窗口内的令牌被获取完之后，请求需要被挂起，等待时间推移到下个窗口时再获取令牌执行

## 单速双令牌桶

单速双桶策略，可保证承诺速率，并允许一定超额突发尺寸

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E8%B5%84%E6%BA%90%E9%99%90%E5%88%B6/BaikalStore%E6%B5%81%E6%8E%A7%E8%AE%BE%E8%AE%A1qos/resources/BaikalStore%E6%B5%81%E6%8E%A7%E8%AF%A6%E7%BB%86%E8%AE%BE%E8%AE%A1_image_003.png)

CIR (Committed Information Rate)：承诺信息速率

CBS (Committed Burst Size)：承诺突发尺寸

EBS(Extended burst size)：超额突发尺寸，当流量超过CIR之后，允许超额尺寸

单速双桶令牌添加方式，先以CIR的速率往C桶中添加令牌，当C桶容 量到达 CBS 后（C桶满了），再以相同的速率往E 桶中添加令牌（E 桶的令牌用做 以后临时超过CIR的突发流量），当E桶容量到达 EBS 后（E 桶也满了），则新产 生的令牌将会被丢弃。

## 多令牌桶实现

多个令牌桶需要实现速率和并发窗口同步更改，定时线程周期性统计baikalStore实例上所有的SQL qps，统计计算，为sql分配速率。余量放在超额令牌桶。

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E8%B5%84%E6%BA%90%E9%99%90%E5%88%B6/BaikalStore%E6%B5%81%E6%8E%A7%E8%AE%BE%E8%AE%A1qos/resources/BaikalStore%E6%B5%81%E6%8E%A7%E8%AF%A6%E7%BB%86%E8%AE%BE%E8%AE%A1_image_004.png)

C桶速率：通过以往qps统计计算

E桶速率：min { C桶速率的N倍，全局E桶速率的M%，单sql的最大速率限制 }   - C桶速率

全局E桶速率：baikalStore最大速率 - 所有sql的C桶速率之和；全局E桶需要控制最小占比，为新增sql保留余量，如果小于该比例则等比例压缩C桶

> 单个SQL超额速率受自身E桶和全局E桶同时限制

## Thread Local

批量获取令牌，保存在bthread local随用随取，减少获取令牌时性能损耗。

每个时间窗口内获取的令牌需要再该时间窗口内用完，例如 在(t1-t2)窗口内获取的令牌需在t2时刻前使用，如果超过t2需要抛弃并重新获取，否则会影响下个窗口并发度。

获取多了容易造成浪费，获取少了竞争激烈，预估每次获取令牌数算法：

每次获取个数 = get qps / sql qps / 1000 * burst_window

## 排队

当无法获取令牌时，请求需要等待到下一个窗口期，如果请求过多发生堆积，则需要排队或调度策略。

方案一：直接通过BthreadCond挂起bthread，下一个窗口期唤醒

优点：实现简单

缺点：并发量大时，bthread唤醒有惊群效应，大部分请求无法获取令牌再次等待，空耗CPU；无法保证调度顺序，可能先到达的请求后处理

方案二：保证一定的并发度 + 队列；少部分请求竞争令牌，其他请求排队

优点：保证一定的并发度的情况下，不会引起惊群效应；能保证请求顺序调度

缺点：实现较复杂

利用BthreadCond实现队列调度，减少代码侵入。每个bthread持有一个BthreadCond，加队列时把BthreadCond入队，bthread进行wait，出队时通过BthreadCond唤醒对应bthread

# 参数

参数名默认值描述global_max_concurrency60,000最大并发控制，单个store rocksdb get 最大qpsbaikalstore_qos_openfalse流控总开关，为true时流控生效burst_window100ms并发窗口global_extended_burst_ratio40%全局超额令牌桶最小占比sql_max_rate10000单sql最大执行速率

## 动态调整参数

通过命令行动态调整参数，查看参数

参数以resource_tag为单位持久化存储在meta，baikalStore通过心跳获取

参数以json格式存储，方便扩展

