# MPP性能测试

测试环境：qa

hash_partition_num: 5

# 一、Exchange Shuffle耗时：

- RecordBatch序列化时，只支持ZSTD、LZ4FRAME压缩；

   - ZSTD压缩比高，压缩慢，网络不好且CPU资源够可考虑该方案；

   - LZ4FRAME压缩比相较ZSTD低，压缩快，适合需要快速处理数据场景；

   - 简单测试: 

      - 环境: sz同地域的两个实例，8逻辑核；

   - 目前默认LZ4压缩

   - exchange rpc使用压缩/解压必须关并发，否则会额外占用executor，出现同请求，计算和exchange相互占用部分executor并等待可用executor而相互卡死的情况。

# 二、SQL耗时对比

## case 1: 1000万行18列agg到1124行19列

select *, count(1) from test4 where id>0 group by planid;

耗时主要在store 扫描和store侧的agg，db侧二阶段agg处理不到5K行数据，5个db和1个db区别不大

## case 2: 1000万行18列agg到1000万行19列

select *, count(1) as a from test4 where id>0 group by id order by a limit 10;

## case3:  100万行(18列) join 100万行(18列)   ->  100万行36列

select * from test1 join test2 on test1.userid=test2.userid and test1.id=test2.id order by test1.id limit 10;

## case4:  500万行(18列) join 500万行(1列)   ->  500万行19列

select a.*,b.id from test3 a join test3 b on a.id=b.id where a.id<5000000 order by a.id limit 10;

## case5 复杂sql：

```cpp
  SELECT
  STR_TO_DATE(`SQLV_1013E46DIO5I3ZNRLV89`.`date`, '%Y%m%d') AS FLV9R0IFY1JUCP,
  SUM(`SQLV_1013E46DIO5I3ZNRLV89`.`c1`) + SUM(DISTINCT(`SQLV_1013E46DIO5I3ZNRLV89`.`c2`)) AS FLV9R0KL1WJYZ,
  sum(c3) + sum(c4 + c5 + c6) AS FLV9R0MEDBC3P
FROM
  (select
   	b.date as date,
    a.userid, c1,c2,c3,c4,c5,c6,d1
    from (
        SELECT
            userid,
            planid,
            date,
            queryid,
            sum(if(WMatchId = 63, Pay, 0)) * 100 as c1,
            sum(if(hour IN ('9', '10') and Type = 1, Pay, 0))  * 100 as c2,
            sum(case when WMatchId = 63 then PageViews 
                    when MTag in ('1', '2') and PTag = 0 then Pay 
                    else 0 end)  * 100 as c3,
            count(distinct case when MTag = '0' then PClicks else null end) as c4,
            count(distinct case when MTag = '1' and Hour > 10 then QueryId else null end) as c5,
            count(distinct case when WMatchId = '31' and PlanId > 920714 then QueryId else null end) as c6
        from test4
        where (Date = 20230911) or (Date between 20220211 and 20240501)
        group by date, userid, planid,queryid
    ) a
    join (
        select 
            userid,
            planid,
            date,
            queryid,
            (PageViews + PClicks + Pay)  * 100 as d1
            from test4
            where (Date = 20230911) or (Date between 20220211 and 20240501)
            group by date, userid, planid,queryid
    ) b on a.Date = b.Date and a.userid = b.userid and a.planid = b.planid and a.queryid = b.queryid
 ) AS SQLV_1013E46DIO5I3ZNRLV89
WHERE
  (`SQLV_1013E46DIO5I3ZNRLV89`.`date` >= '20230419' AND `SQLV_1013E46DIO5I3ZNRLV89`.`date` <= '20240425')
GROUP BY
  STR_TO_DATE(`SQLV_1013E46DIO5I3ZNRLV89`.`date`, '%Y%m%d')
ORDER BY
  STR_TO_DATE(`SQLV_1013E46DIO5I3ZNRLV89`.`date`, '%Y%m%d') asc
LIMIT 0, 10000;
```

