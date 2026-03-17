# join列式执行分析

qa测试SQL：

baikaldb join & arrow acero join

acero join类型满足baikaldb目前的需求。

# 一、index join（目前baikaldb join方式）

### 1、两表join：

现有join逻辑翻译成acero join，需要兼容arrow格式数据。

- join node open就拿到了左右表查询结果，先查左表，拼等值条件，再查右表

- outter(左表)读上来可能是pb(<1024行)， 可能是arrow格式，拿左表返回值构建row expr in条件，兼容arrow格式*（同global索引，global索引查询返回值构建主表条件，兼容arrow格式）*

   - 1、arrow -> pb -> store

   - 2、arrow -> store

      - 直接将左表arrow列值，放到右表storeReq构建acero filter复用（无需解析）

   - in row expr filter（arrow is_in只支持单列）

      - 硬翻的性能 ( fieldA = A and fieldB = B) or ( fieldA = C and fieldB = D ) ... 感觉很费 TODO ? 需要测试

- 若join sql设置列式执行，左右表可能的返回数据类型情况：

开发机简单性能测试：当前框架支持join（io、cpu没有并行）

select * from offline_binlog_backup_test_daily a inner join offline_binlog_backup_test_daily2 b on a.wordid=b.wordid where a.wordid<1000000 and b.wordid<1000000;

db cpu/io executor并发(*arrow::internal::GetCpuThreadPool()*) + db arrow sourcenode每1w行切分吐一个recordbatch

## 2、多表join：

主要问题：中间join结果如何拿到，拼等值条件？

方案1：baikaldb侧拆join分开执行，有几个join就执行触发执行几次acero

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/%E5%8D%95%E6%9C%BA%E5%90%91%E9%87%8F%E5%8C%96/resources/join%E5%88%97%E5%BC%8F%E6%89%A7%E8%A1%8C%E5%88%86%E6%9E%90_image_001.png)

方案2：自定义arrow acero node，想办法获取中间结果（可行性？)

- 希望减少框架上的开销

# 二、非index join

index join和非index join的选择逻辑：

将右表选择索引逻辑提前到查左表数据之前，join on字段，推到右表后是否能命中索引

   - 是的话，走index join，否则走非index join（无需像index join，查左表再拼右表in 条件，同时on字段左表结果不推到右表filter）

### 1、两表join

和index join的区别：

- plan open的时候不查左右表数据，也不用拼中间等值in条件

- Acero执行中，自行驱动SourceNode里的selectManagerNode查store获取左右表数据（左右表并行查询），分别向上吐recordbatch进行join。

   - 1、所有region数据返回后，开始吐recordbatch （当前模式）

   - 2、一个region数据返回后，吐该region对应的recordBatch（需要注意处理region split/merge）

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/%E5%8D%95%E6%9C%BA%E5%90%91%E9%87%8F%E5%8C%96/resources/join%E5%88%97%E5%BC%8F%E6%89%A7%E8%A1%8C%E5%88%86%E6%9E%90_image_002.png)

select a.key,b.key from a left outer join b on a.key = b.key

### 2、多表join

由于不需要获取中间join结果，直接整体一套acero执行即可。所有selectManagerNode可以并行查表数据。

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/%E5%8D%95%E6%9C%BA%E5%90%91%E9%87%8F%E5%8C%96/resources/join%E5%88%97%E5%BC%8F%E6%89%A7%E8%A1%8C%E5%88%86%E6%9E%90_image_003.png)

# 三、index join和非index join混合

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/%E5%8D%95%E6%9C%BA%E5%90%91%E9%87%8F%E5%8C%96/resources/join%E5%88%97%E5%BC%8F%E6%89%A7%E8%A1%8C%E5%88%86%E6%9E%90_image_004.png)

业务场景：

开发工作：

1、支持非index join列式执行方式

2、index join支持列式执行

3、join右表索引选择，提到最开始索引选择截断做，而不是join node open的时候（行列一致）

4、文鸾场景复杂SQL支持列式执行（如支持case when等）

5、支持子查询

6、列式执行支持rocksdb index seek

7、join reorder

