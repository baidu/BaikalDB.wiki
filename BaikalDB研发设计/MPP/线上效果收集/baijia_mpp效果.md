# baijia mpp效果

1. baijia没有大表，大部分sql使用no index join的收益更高，不过会造成store scan量上涨，seek量下降，db mem上涨。 （单机向量化优化点：当join推到非驱动表in太多，直接转no index join）

2. mpp对index join的优化效果更好（比如42s到12s，平响降低了71%），mpp对no index join/agg的优化效果要求db处理数据量够大，如大百万行。

3. nj02，300+行的复杂sql，mpp效果一般，发掘优化点？

具体sql：

