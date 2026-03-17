# MergeSort & SortMergeJoin

# 一、MergeSort

开源提供了行执行的MergeSort

16版本acero有sortmerge，但目前只支持按照一个key 升序merge sort（可以参考实现一个通用的MergeSort）

- arrow/cpp/src/acero/sorted_merge_node.cc 

- 

向量化、MPP 适合 MergeSort场景：

- fetcher store，region按照key有序（索引序 or 执行sort），db侧sort可以直接MergeSort

- MPP sort目前是singlepartition，下推sort节点到下游fragment，single partition sort fragment可以直接MergeSort

# 二、SortMergeJoin

当前baikaldb向量化执行和MPP执行，都是hashjoin（swissjoin），对内存的要求高，join数据必须内存可以容纳。

spark的SMJ：shuffle->（sort）->join （可能spilling到磁盘，对内存的要求大幅度降低）[https://zhuanlan.zhihu.com/p/243286961](https://zhuanlan.zhihu.com/p/243286961)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/resources/MergeSort_SortMergeJoin_image_001.png)

适合SMJ场景

- join驱动表/被驱动表，已经按照join key有序

