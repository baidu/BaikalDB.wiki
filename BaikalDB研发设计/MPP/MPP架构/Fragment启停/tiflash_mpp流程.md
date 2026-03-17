# tiflash mpp流程

# MPP分发与执行

1. DispatchMPPTask 分发mpptask到指定的实例

2. EstablishMPPConnection 建立mpptask之间的连接

   1. MPPTaskManager去动态线程池申请一个线程

   2. 对DagRequest进行编译，编译成BlockInputStream

   3. 向量化执行

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/Fragment%E5%90%AF%E5%81%9C/resources/tiflash_mpp%E6%B5%81%E7%A8%8B_image_001.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/Fragment%E5%90%AF%E5%81%9C/resources/tiflash_mpp%E6%B5%81%E7%A8%8B_image_002.png)

# 向量化执行

在把 DAGRequest 编译成 BlockInputStream 之后，就进入了向量化执行的阶段，在向量化执行的时候，有两个基本的概念：

- Block：是执行期的最小数据单元，它由一个 column 的数组组成；

- BlockInputStream：相当于执行框架，每个 BlockInputStream 都有一个或者多个 child，执行时采用了 pull 的模型。下面是执行时的伪代码

```protobuf
root_block_inputstream->readPrefix(); // open 
while(Block block = root_block_inputstream->read();) { // get_next
    ...
}
root_block_inputstream->readSuffix() //close
```

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/Fragment%E5%90%AF%E5%81%9C/resources/tiflash_mpp%E6%B5%81%E7%A8%8B_image_003.png)

- 用于做计算的，例如：

   - DMSegmentThreadInputStream：与存储交互的 InpuStream，可以简单理解为是 table scan；

   - ExchangeReceiverInputStream：从远端读数据的 InputStream；

   - ExpressionBlockInputStream：进行 expression 计算的 InputStream；

   - FilterBlockInputStream：对数据进行过滤的 InputStream；

   - ParallelAggregatingBlockInputStream：做数据进行聚合的 InputStream。

- 用于并发控制的，例如：

   - UnionBlockInputStream：把多个 InputStream 合成一个 InputStream；

   - ParallelAggregatingBlockInputStream：和 Union 类似，不过还会做一个额外的数据聚合；

   - SharedQueryBlockInputStream：把一个 InputStream 扩散成多个 InputStream。

# 代码细节

#### 如何拆分region?

tiflash在编译DAGrequest的时候，会根据region和segment range的交集划分成多个task。

StorageDeltaMergeHelpers.h: getQueryRanges:  根据region的range来切分

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/Fragment%E5%90%AF%E5%81%9C/resources/tiflash_mpp%E6%B5%81%E7%A8%8B_image_004.png)

tiflash-master/dbms/src/Storages/StorageDeltaMerge.cpp: 拿到range以后开始读

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/Fragment%E5%90%AF%E5%81%9C/resources/tiflash_mpp%E6%B5%81%E7%A8%8B_image_005.png)

tiflash-master/dbms/src/Storages/DeltaMerge/DeltaMergeStore.cpp:

- 根据range切分task，根据range和segment的交集进行切分

- 切完之后根据task构建一个read_task_pool

- 最后返回一个blockInputStream

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/Fragment%E5%90%AF%E5%81%9C/resources/tiflash_mpp%E6%B5%81%E7%A8%8B_image_006.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/Fragment%E5%90%AF%E5%81%9C/resources/tiflash_mpp%E6%B5%81%E7%A8%8B_image_007.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/Fragment%E5%90%AF%E5%81%9C/resources/tiflash_mpp%E6%B5%81%E7%A8%8B_image_008.png)

#### 如何并发？

以UnionBlockInputStream为例

tiflash-master/dbms/src/DataStreams/UnionBlockInputStream.h：

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/Fragment%E5%90%AF%E5%81%9C/resources/tiflash_mpp%E6%B5%81%E7%A8%8B_image_009.png)

去DynamicThreadManager申请一个线程执行

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/Fragment%E5%90%AF%E5%81%9C/resources/tiflash_mpp%E6%B5%81%E7%A8%8B_image_010.png)

# 参考

[https://cn.pingcap.com/blog/tiflash-source-code-reading-5/](https://cn.pingcap.com/blog/tiflash-source-code-reading-5/)

[https://tidb.net/book/book-rush/features/tiflash-code/tiflash-compute-overview](https://tidb.net/book/book-rush/features/tiflash-code/tiflash-compute-overview)

