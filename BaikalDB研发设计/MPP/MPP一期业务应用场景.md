# MPP一期业务应用场景

分析0801和0805两天全天SQL耗时（平响>2s），适合走MPP优化的SQL有以下：

（看一期MPP上线先指定这些SQL走MPP）

# 凤睛

[https://showx.baidu.com/group/watt/report/54637?conditions=%7B%22dateTimeRange%22%3A%222024-08-01%2000%3A00%3A00%2C2024-08-02%2000%3A00%3A00%22%2C%22db%22%3A%22fengjing%22%2C%22tbl%22%3A%22%22%2C%22type%22%3A%224%22%2C%22resource_tag%22%3A%22%22%2C%22sign2%22%3A%22%22%7D](https://showx.baidu.com/group/watt/report/54637?conditions=%7B%22dateTimeRange%22%3A%222024-08-01%2000%3A00%3A00%2C2024-08-02%2000%3A00%3A00%22%2C%22db%22%3A%22fengjing%22%2C%22tbl%22%3A%22%22%2C%22type%22%3A%224%22%2C%22resource_tag%22%3A%22%22%2C%22sign2%22%3A%22%22%7D)

[https://showx.baidu.com/group/watt/report/54637?conditions=%7B%22dateTimeRange%22%3A%222024-08-05%2000%3A00%3A00%2C2024-08-06%2000%3A00%3A00%22%2C%22db%22%3A%22fengjing%22%2C%22tbl%22%3A%22%22%2C%22type%22%3A%224%22%2C%22resource_tag%22%3A%22%22%2C%22sign2%22%3A%22%22%7D](https://showx.baidu.com/group/watt/report/54637?conditions=%7B%22dateTimeRange%22%3A%222024-08-05%2000%3A00%3A00%2C2024-08-06%2000%3A00%3A00%22%2C%22db%22%3A%22fengjing%22%2C%22tbl%22%3A%22%22%2C%22type%22%3A%224%22%2C%22resource_tag%22%3A%22%22%2C%22sign2%22%3A%22%22%7D)

# 凤阁

[https://showx.baidu.com/group/watt/report/54637?conditions=%7B%22dateTimeRange%22%3A%222024-08-01%2000%3A00%3A00%2C2024-08-02%2000%3A00%3A00%22%2C%22resource_tag%22%3A%22databoot%22%2C%22type%22%3A%224%22%7D](https://showx.baidu.com/group/watt/report/54637?conditions=%7B%22dateTimeRange%22%3A%222024-08-01%2000%3A00%3A00%2C2024-08-02%2000%3A00%3A00%22%2C%22resource_tag%22%3A%22databoot%22%2C%22type%22%3A%224%22%7D)

[https://showx.baidu.com/group/watt/report/54637?conditions=%7B%22dateTimeRange%22%3A%222024-08-05%2000%3A00%3A00%2C2024-08-06%2000%3A00%3A00%22%2C%22resource_tag%22%3A%22databoot%22%2C%22type%22%3A%224%22%7D](https://showx.baidu.com/group/watt/report/54637?conditions=%7B%22dateTimeRange%22%3A%222024-08-05%2000%3A00%3A00%2C2024-08-06%2000%3A00%3A00%22%2C%22resource_tag%22%3A%22databoot%22%2C%22type%22%3A%224%22%7D)

绝大部分耗时高sql是一个agg，groupby eventday，二阶段agg行数少，mpp效果不大

# CRM

[https://showx.baidu.com/group/watt/report/54637?conditions=%7B%22resource_tag%22%3A%22COPp2%2CCOPp1%2CCOPp3%22%2C%22dateTimeRange%22%3A%222024-08-01%2000%3A00%3A00%2C2024-08-02%2000%3A00%3A00%22%2C%22type%22%3A%224%22%7D](https://showx.baidu.com/group/watt/report/54637?conditions=%7B%22resource_tag%22%3A%22COPp2%2CCOPp1%2CCOPp3%22%2C%22dateTimeRange%22%3A%222024-08-01%2000%3A00%3A00%2C2024-08-02%2000%3A00%3A00%22%2C%22type%22%3A%224%22%7D)

[https://showx.baidu.com/group/watt/report/54637?conditions=%7B%22resource_tag%22%3A%22COPp2%2CCOPp1%2CCOPp3%22%2C%22dateTimeRange%22%3A%222024-08-05%2000%3A00%3A00%2C2024-08-06%2000%3A00%3A00%22%2C%22type%22%3A%224%22%7D](https://showx.baidu.com/group/watt/report/54637?conditions=%7B%22resource_tag%22%3A%22COPp2%2CCOPp1%2CCOPp3%22%2C%22dateTimeRange%22%3A%222024-08-05%2000%3A00%3A00%2C2024-08-06%2000%3A00%3A00%22%2C%22type%22%3A%224%22%7D)

# RE

online

offline

多账户场景？

- SELECT date,userid,planid,sum(pageviews),sum(pay),sum(pclicks) FROM baikal_olap_fengchao.HourlyFCDataBoardQueryIdStats  where date >= "2023-07-01" and date<= "2023-07-07" and type in (1,4,8) and userid in (1000userid) group by userid,planid,date;

- 如果一个账户平均10个计划，最终聚合后大概几万行；不同的sql差别可能很大，要是创意的可能就数十万，百万行了

- 单机向量化是否能满足条件？

- mpp是否有效果？本身就是两阶段agg，store一阶段agg，db二阶段agg； 二阶段聚合行数少的话db层进行MPP效果可能有限，数十万行估计MPP能有性能优化。
