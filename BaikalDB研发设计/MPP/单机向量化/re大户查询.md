# re大户查询

# 一、请求分析和性能现状

re的请求都是类似：

SELECT UnitId, PlanId, UserId, IdeaId, Date, (SUM(Pay)), (SUM(PageViews)), (SUM(CpmPay)) FROM baikal_olap_feed.HourlyFeedsIdeaStats WHERE ((((UserId = ?) && (Date >= ?)) && (Date <= ?)) && (Type IN (?))) GROUP BY UnitId ASC, PlanId ASC, UserId ASC, IdeaId ASC, Date ASC

大户拆分:

1) 先查keypoint区间

explain format='keypoint' select PlanId,UnitId,WInfoId from baikal_olap_board.HourlyFCDataBoardQueryIdStats where UserId=1381619 and Date>='2023-05-18' and Date<='2023-06-18' and Type in (1,4,8,14) and MTag in (0,1) order by PlanId,UnitId,WInfoId;

2) 分区间并发查数据

select MTag, Date, WInfoId, UserId, PlanId, UnitId, SUM(PageViews), SUM(PClicks), SUM(Pay) from baikal_olap_board.HourlyFCDataBoardQueryIdStats where  (PlanId,UnitId,WInfoId)>= (213149684,7304528393,483585550514) and (PlanId,UnitId,WInfoId)< (213149684,7304528393, 516827149224) and UserId=1381619 and Date>='2023-05-18' and Date<='2023-06-18' and Type in (1,4,8,14) and MTag in (0,1) group by MTag,Date,WInfoId,UserId,PlanId, UnitId;

查询性能：

拿之前大户拆分性能测试的case举例（线上数据测试）：

# 二、大户拆分SQL耗时分析

## 1）keypoint区间查询

cost=[511740] field_time=[135 676 511584 0 32 0 0 0 0] row=[1] scan_row=[75963] bufsize=[4400] key=[0] changeid=[0] logid=[4125774418218228686] traceid=[] family_ip=[] cache=[0] stmt_name=[] user=[baikal_olap_r] charset=[utf8] errno=[1000] txn=[0:0] 1pc=[0] sign=[12909435630184914762] region_count=[32] sqllen=[246] sql=[explain format='keypoint' select PlanId,UnitId,WInfoId from baikal_olap_board.HourlyFCDataBoardQueryIdStats where UserId=1381619 and Date>='2023-05-18' and Date<='2023-06-18' and Type in (1,4,8,14) and MTag in (0,1) order by PlanId,UnitId,WInfoId]

![图片](resources/re大户查询_image_001.png)

查询有效keypoint就6288个，但是扫描了7W行，放大10倍。

#### store

[http://10.144.249.24:8303/hotspots/cpu?display_type=flame&view=./rpc_data/profiling/7c7a76528787e1f62df2dcbdabab321a/20230801.111604.cpu](http://10.144.249.24:8303/hotspots/cpu?display_type=flame&view=./rpc_data/profiling/7c7a76528787e1f62df2dcbdabab321a/20230801.111604.cpu)

![图片](resources/re大户查询_image_002.png)

![图片](resources/re大户查询_image_003.png)

优化点：

优化扫描量

## 2）分区间查询

构造类似SQL线下测试

```sql
./bin/yace --sql="select MTag, Date, WInfoId, UserId, PlanId, UnitId, SUM(PageViews), SUM(PClicks), SUM(Pay) from baikal_olap_board.HourlyFCDataBoardElementIdCMatchStats where UserId=47603805 and Date=\"2023-06-05\" and (PlanId,UnitId,WInfoId) > (306939651,8315786851,604579905985)  and (PlanId,UnitId,WInfoId)<(306939653,8315787137,604492003889) and Type in (1,4,8,14) and MTag in (0,1) group by MTag,Date,WInfoId,UserId,PlanId, UnitId;" --type="" --concurrency=10  &
```

cost=[4003857] field_time=[52 1024 4003086 0 717 0 0 0 0] row=[22280] scan_row=[1003288] bufsize=[1490398] key=[0] changeid=[0] logid=[9652618463688751663] traceid=[] family_ip=[] cache=[0] stmt_name=[] user=[e0_test_user] charset=[utf8] errno=[1000] txn=[0:0] 1pc=[0] sign=[8787928926254086305] region_count=[1] sqllen=[415] sql=[select MTag, Date, WInfoId, UserId, PlanId, UnitId, SUM(PageViews), SUM(PClicks), SUM(Pay) from baikal_olap_board.HourlyFCDataBoardElementIdCMatchStats where UserId=47603805 and Date="2023-06-05" and (PlanId,UnitId,WInfoId) > (306939651,8315786851,604579905985) and (PlanId,UnitId,WInfoId)<(306939653,8315787137,604492003889) and Type in (1,4,8,14) and MTag in (0,1) group by MTag,Date,WInfoId,UserId,PlanId, UnitId]

该类SQL：scan 100万，filter 100万，group by sum聚合后6.5万行数据，开发机测试耗时：

- rocksdb scan node：1.139s

- filter node：0.824s

- agg node：1.449s

- store+db序列化反序列化：0.175s + 0.1s = 0.275s

#### **store**

扫描100w行，返回2w行

[http://10.35.212.159:8303/hotspots/cpu?display_type=flame&view=./rpc_data/profiling/7c7a76528787e1f62df2dcbdabab321a/20230731.172747.cpu](http://10.35.212.159:8303/hotspots/cpu?display_type=flame&view=./rpc_data/profiling/7c7a76528787e1f62df2dcbdabab321a/20230731.172747.cpu)

![图片](resources/re大户查询_image_004.png)

![图片](resources/re大户查询_image_005.png)

#### db

[http://10.35.98.35:8402/hotspots/cpu?display_type=flame&view=./rpc_data/profiling/defd03440e08c80e58e55a3273508015/20230801.144218.cpu](http://10.35.98.35:8402/hotspots/cpu?display_type=flame&view=./rpc_data/profiling/defd03440e08c80e58e55a3273508015/20230801.144218.cpu)

![图片](resources/re大户查询_image_006.png)

![图片](resources/re大户查询_image_007.png)

![图片](resources/re大户查询_image_008.png)

优化点：

- 内存列式执行方案 

