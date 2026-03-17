# BaikalDB支持需要train的faiss向量类型

## faiss向量索引分类：IVF/PQ/FS

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%90%91%E9%87%8F%E7%B4%A2%E5%BC%95/resources/BaikalDB%E6%94%AF%E6%8C%81%E9%9C%80%E8%A6%81train%E7%9A%84faiss%E5%90%91%E9%87%8F%E7%B1%BB%E5%9E%8B_image_001.png)


faiss索引类型：

| 索引类型 | 描述 | faiss索引类型参数说明 | 说明 |
|---|---|---|---|
| PQ **PQ** **M** **x** **nbits** | PQ16, PQ16x12 | faiss: IndexPQ。M: PQ输入向量被分割成的子空间（或子向量）的数量；nbits: PQ每个子向量索引的比特数，默认8 | 基准需要训练，增量到一定数量需要重新训练 |
| **IVF** **K** **, ** **PQ** **M** **x** **nbits** | | faiss: IndexIVFPQ。K: IVF质心数量 | 基准需要训练，增量到一定数量需要重新训练 |
| ScaNN **PQ** **M** **x4fs** | | faiss: IndexPQFastScan，只支持4bit | 基准需要训练，增量到一定数量需要重新训练 |
| **IVF** **K** **, ** **PQ** **M** **x4fs(r)** | | faiss: IndeXIVFPQFastScan，只支持4bit。The suffix fsr (only for IVF) indicates that the vectors should be encoded by residual (slower, more accurate) 残差编码 | 基准需要训练，增量到一定数量需要重新训练 |

ScaNN: The [IndexPQFastScan](https://www.internalfb.com/intern/diffusion/FBS/browsefile/master/fbcode/faiss/IndexPQFastScan.h) and [IndexIVFPQFastScan](https://www.internalfb.com/intern/diffusion/FBS/browsefile/master/fbcode/faiss/IndexIVFPQFastScan.h) objects perform 4-bit PQ fast scan. The implementation is heavily inspired by Google's [SCANN](https://github.com/google-research/google-research/tree/master/scann).

参考：[https://github.com/facebookresearch/faiss/wiki/Fast-accumulation-of-PQ-and-AQ-codes-(FastScan)](https://github.com/facebookresearch/faiss/wiki/Fast-accumulation-of-PQ-and-AQ-codes-(FastScan))

## IVF / PQ / FS 参数说明

**IVF 向量数N 质心数nlist：**
建议取值范围为：[sqrt(N), sqrt(N)*16]

train：
- nlist > N: 不允许，失败
- faiss推荐，N至少 > 39 * nlist，如果小于会warning
- 查询的nprobe通常设置为nlist的1%到10%之间，越多召回率越高

**PQ：** 建议 D * 1/4 （96 for 384）

**FS：** 1M vec: We used the recommended settings from SCANN on all datasets: in Faiss terms it means a factory string of `IVF2000,PQ*dim/2*x4fs,RFlat`

FS经常和RFine搭配使用，上例：我们每个查询向量得到10个结果。当重新排序（RFlat）时，我们转而搜索100个向量，并使用精确的距离计算对其进行重新排序。factor=10可以调整。

fs和ScaNN测试对比：[https://github.com/facebookresearch/faiss/wiki/Indexing-1M-vectors](https://github.com/facebookresearch/faiss/wiki/Indexing-1M-vectors)

**RFlat：** k_factor_rf：初筛数据量倍数

## pvsback单测耗时测试

测试集：ANN_SIFT1M [http://corpus-texmex.irisa.fr/](http://corpus-texmex.irisa.fr/)

- base vec: 100w
- learn vec: 10w
- query_vec: 100/10000

| 类型 | train | add_to_faiss | write | search | recall@10 |
|---|---|---|---|---|---|
| **Flat** IDMap2,Flat | 0 | 531ms | 396ms (496M) | 71ms | 1 |
| **HNSW** efsearch=16 efConstruction=40 IDMap2,HNSW16 | 0 | 10.2s | 540ms (634M) | 2.3ms | 0.754 |
| IDMap2,HNSW32 | 0 | 19.2s | 654ms (756M) | 2.8ms | 0.887 |
| IDMap2,HNSW32 efsearch=64 | 0 | 19.5s | 670ms (756M) | 2.8ms | 0.985 |
| **HNSW+PQ** IDMap2,HNSW16,PQ64 | 51.6s | 18.7s | 192ms (207M) | 4.5ms | 0.705 |
| IDMap2,HNSW32,PQ64 | 50.9s | 38s | 305ms (329M) | 4.7ms | 0.814 |
| **PQ** IDMap2,PQ32 | 19.2s | 628ms | 32ms (39M) | 25ms | 0.716 |
| IDMap2,PQ64 | 39.1s | 718ms | 60ms (69M) | 51ms | 0.869 |
| IDMap2,PQ128 | 78.2s | 3.3s | 104ms (130M) | 111ms | 0.995 |
| IDMap2,PQ32,RFlat | 19.0s | 1.1s | 498ms (527M) | 28ms | 0.996 |
| **PQFS** IDMap2,PQ64x4fs | 13.1s | 469ms | 31ms (39M) | 8.1ms | 0.629 |
| IDMap2,PQ128x4fs | 27s | 809ms | 58ms (69M) | 13ms | 0.839 |
| IDMap2,PQ64x4fs,RFlat | 13.3s | 931ms (527M) | 500ms | 11.9ms | 0.955 |
| **IVF** nprobe=nlist\*0.1=100 IDMap2,IVF1000,Flat | 5.7s | 5.9s | 445ms (505M) | 10.1ms | 1 |
| **IVFPQ** IDMap2,IVF1000,PQ32 | 25.2s | 7.1s | 43ms (47M) | 6.8ms | 0.727 |
| IDMap2,IVF1000,PQ64 | 46s | 7s | 71ms (77M) | 9ms | 0.871 |
| IDMap2,IVF1000,PQ128 | 86s | 10s | 127ms (138M) | 17ms | 0.967 |
| IDMap2,IVF1000,PQ32,RFlat | 25.9s | 7.2s | 487ms (535M) | 10.8ms | 0.995 |
| **IVFPQFS** IDMap2,IVF1000,PQ64x4fs | 18.5s | 6.6s | 43ms (47M) | 2.4ms | 0.629 |
| IDMap2,IVF1000,PQ128x4fs | 32s | 7s | 72ms (78M) | 3.2ms | 0.839 |
| IDMap2,IVF1000,PQ64x4fs,RFlat | 19.3s | 7.0s | 436ms (536M) | 3.7ms | 0.956 |

说明：RFlat, Refine(Flat)：需要升级faiss才支持index.add_with_ids()

## 测试train数据量

| 类型 | 1k | 1w | 10w | 20w | 50w | 100w |
|---|---|---|---|---|---|---|
| IDMap2,PQ64 | WARNING clustering 1000 points to 256 centroids: please provide at least 9984 training points; train: 34.8s; add: 737ms; write: 58ms; search: 50ms; recall@10: 0.871 | train: 34.8s; add: 696ms; write: 59ms; search: 50ms; recall@10: 0.868 | train: 39.1s; add: 718ms; write: 60ms; search: 51ms; recall@10: 0.869 | train: 38s; add: 718ms; write: 57ms; search: 50ms; recall@10: 0.878 | train: 39.4s; add: 700ms; write: 56ms; search: 50ms; recall@10: 0.884 | train: 43s; add: 706ms; write: 61ms; search: 50ms; recall@10: 0.889 |
| IDMap2,IVF1000,Flat | WARNING clustering 1000 points to 1000 centroids: please provide at least 39000 training points; train: 1ms; add: 6.3s; write: 453ms; search: 11.6ms; recall@10: 1 | train: 676ms; add: 6.2s; write: 436ms; search: 11.3ms; recall@10: 1 | train: 5.7s; add: 5.9s; write: 445ms; search: 10.1ms; recall@10: 1 | train: 11.9s; add: 6.3s; write: 438ms; search: 9.5ms; recall@10: 1 | train: 15.7s; add: 5.9s; write: 441ms; search: 9.6ms; recall@10: 1 | train: 15.5s; add: 5.9s; write: 443ms; search: 10.2ms; recall@10: 1 |
| IDMap2,IVF1000,PQ64 | WARNING clustering 1000 points to 1000 centroids: please provide at least 39000 training points; WARNING clustering 1000 points to 256 centroids: please provide at least 9984 training points; train: 35.6s; add: 6.9s; write: 69ms; search: 11.1ms; recall@10: 0.069 | train: 35.2s; add: 7.2s; write: 75ms; search: 11ms; recall@10: 0.844 | train: 46s; add: 7s; write: 71ms; search: 9ms; recall@10: 0.871 | train: 51.1s; add: 7.1s; write: 71ms; search: 9.9ms; recall@10: 0.894 | train: 58.6s; add: 7.3s; write: 72ms; search: 11ms; recall@10: 0.877 | train: 56.5s; add: 6.9s; write: 73ms; search: 10.6ms; recall@10: 0.88 |

## 方案总结

IVF、PQ、PQFS、xxx(RFlat)，及其各种结合，对BaikalDB而言都一样需要 train -> add -> query，增量太多可能需要重新train。

## 集成需要train的faiss向量类型方案

**写流程：**

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%90%91%E9%87%8F%E7%B4%A2%E5%BC%95/resources/BaikalDB%E6%94%AF%E6%8C%81%E9%9C%80%E8%A6%81train%E7%9A%84faiss%E5%90%91%E9%87%8F%E7%B1%BB%E5%9E%8B_image_002.png)


为避免FirstTrain过程中攒太多的vector在Flat中，可以slowdown insert。（类似分裂）

**读流程：**

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%90%91%E9%87%8F%E7%B4%A2%E5%BC%95/resources/BaikalDB%E6%94%AF%E6%8C%81%E9%9C%80%E8%A6%81train%E7%9A%84faiss%E5%90%91%E9%87%8F%E7%B1%BB%E5%9E%8B_image_003.png)


和现有流程一致。

**定时Train：**

为了提升召回率，当增量超过阈值需要重新train。

复用 `void Store::vector_compact_thread()` 异步重建向量索引线程。

如果是需要train的向量索引：向量数 > 上次train向量数 * need_train_factor（比如10），触发重新train，用前百分之train_percent_factor进行train，再add_to_faiss，最后swap。

**split/on_snapshot_save/on_snapshot_load：**

和现有流程一致。

## 前置文档

## 后续

- 调研接入Puck/Tinker
- 支持表动态建向量索引
- 引入embeding RAG场景混合召回，向量索引+全局索引

## 前过滤测试

sift 100M向量，id前20w标志del bitmap，测试召回率和召回性能

| 类型 | 无前过滤 search | 无前过滤 recall@10 | 前过滤 search | 前过滤 recall@10 |
|---|---|---|---|---|
| **Flat** IDMap2,Flat | 71ms | 1 | 106ms | 1 |
| **HNSW** efsearch=16 efConstruction=40 IDMap2,HNSW16 | 14ms | 0.757 | 15ms | 0.702 |
| IDMap2,HNSW32 | 13ms | 0.887 | 15.5ms | 0.86 |
| **HNSW+PQ** IDMap2,HNSW16,PQ64 | 15ms | 0.708 | 16ms | 0.679 |
| IDMap2,HNSW32,PQ64 | 16ms | 0.814 | 17ms | 0.788 |
| **PQ** IDMap2,PQ32 | 25ms | 0.716 | 72ms | 0.701 |
| IDMap2,PQ64 | 52ms | 0.869 | 91ms | 0.866 |
| IDMap2,PQ128 | 111ms | 0.995 | 138ms | 0.993 |
| **PQFS** IDMap2,PQ64x4fs | 8.1ms | 0.629 | 20ms | 0.598 |
| IDMap2,PQ128x4fs | 13ms | 0.839 | 25ms | 0.841 |
| **IVF** nprobe=nlist\*0.1=100 IDMap2,IVF1000,Flat | 10.1ms | 1 | 13.6ms | 1 |
| **IVFPQ** IDMap2,IVF1000,PQ32 | 6.8ms | 0.727 | 12ms | 0.722 |
| IDMap2,IVF1000,PQ64 | 9ms | 0.871 | 14.7ms | 0.863 |
| IDMap2,IVF1000,PQ128 | 17ms | 0.967 | 21.7ms | 0.967 |
| **IVFPQFS** IDMap2,IVF1000,PQ64x4fs | 2.4ms | 0.629 | 3.5ms | 0.598 |
| IDMap2,IVF1000,PQ128x4fs | 3.2ms | 0.839 | 3.3ms | 0.842 |
