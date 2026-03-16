# MPP测试remind不断补充

测试内容：

- 非mpp

   - indexcollector（是否一定要开pipeline并发）

   - limit （有序的limit依然保持有序）

- mpp

   - sql注释/指定sign支持sql走mpp

      - /*{"exec":"row"}*/ 指定sql走单机行存执行

      - /*{"exec":"vec"}*/ 指定sql走单机向量化执行

      - /*{"exec":"vec", "exec":"no_index_join"}*/ 指定sql走单机向量化执行, 且join都走no index join

      - /*{"mpp":true}*/  指定sql走mpp

      - /*{"mpp":true, "exec":"no_index_join"}*/  指定sql走mpp, 且join都走no index join

   - 索引测试（副db能正常运行）

      - 主键

      - local索引

      - 全文索引

      - global索引

   - 各算子测试，各种sql测试

      - join、agg、filter、sort、limit、union（sql没agg/join不走mpp）

         - agg by expr（如 group by a+b, a+1）

      - index join 和 no index join

      - 需要注意多机sort/limit

      - multi count distinct场景

         - /*{"mpp":true}*/select count(distinct id),count(distinct test_varchar),count(distinct test_datetime) from test_all_type where id>0 group by test_date,1;

   - 分裂合并测试

      - handle split_region table_id region_id; 指定region分裂

   - 超时、失败场景快速fail

      - sql失败会快速失败，不会出现mysql命令行卡住情况

   - 业务复杂sql

      - 子查询，union，agg，join各种嵌套

   - 压测

      - 资源清理内存泄漏，executor卡住

         - 有yace工具，能并发压测sql，noah监控观察

   - 性能对比测试（行存，单机向量化，多机mpp）

```cpp

/*{"mpp":true}*/ select * from (select max(id),userid from t1 group by userid) a;

/*{"mpp":true}*/ select * from (select id,userid from t1 group by userid) a;

/*{"mpp":true}*/ select * from (select id,userid from t1 where Type>=0) a join (select id,userid from t1 where QueryId >= 0) b on a.id=b.id limit 10;

/*{"mpp":true}*/ select * from (select id,userid from t1 where Type>=0) a join (select id,userid from t1 where QueryId >= 0) b on a.id=b.id where a.id>990000 and b.id>990000 limit 10;

/*{"mpp":true}*/ select * from (select id,userid from t1 where Type>=0 group by id) a join (select id,userid from t1 where QueryId >= 0 group by id) b on a.id=b.id where a.id>990000 and b.id>990000 limit 10;

/*{"mpp":true}*/ select * from (select  id,userid from t1 where id>10 order by id) a join (select  id,userid from t1 where id>10 order by id limit 10) b on a.id=b.id;

/*{"mpp":true}*/  select count(1) from (select id,userid from t1 where Type>=0) a join (select id,userid from t1 where QueryId >= 0) b on a.id=b.id ;

/*{"mpp":true}*/  select a.id from (select id,userid from t1 where Type>=0) a join (select id,userid from t1 where QueryId >= 0) b on a.id=b.id order by a.id desc limit 10;
/*{"mpp":true}*/ select * from (select id,userid from t1 where Type>=0) a join (select id,userid from t1 where QueryId >= 0) b on a.id=b.id where a.id>990000 and b.id>990000 order by a.id limit 10;

 /*{"mpp":true}*/ select * from (select max(id) as id,userid from t1 where Type>=0 group by userid) a join (select max(id) as id,userid from t1 where QueryId >= 0 group by userid) b on a.userid=b.userid and a.id=b.id; 
  /*{"mpp":true}*/ select * from (select max(id) as id,userid from t1 where Type>=0 group by userid) a join (select max(id) as id,userid from t1 where QueryId >= 0 group by userid) b on a.userid=b.userid ; 
  
  /*{"mpp":true,"exec":"no_index_join"}*/ select * from (select id,userid from t1 where Type>=0 group by id) a join (select id,userid from t1 where QueryId >= 0 group by id) b on a.id=b.id where a.id>990000 and b.id>990000 limit 10;
/*{"mpp":true,"exec":"no_index_join"}*/ select * from (select id,userid from t1 where QueryId >= 0 group by id) a join  (select id,userid from t1 where Type>=0 group by id) b on a.id=b.id where a.id>990000 and b.id>990000 limit 10;
/*{"mpp":true,"exec":"no_index_join"}*/ select * from (select id,userid from t1 where QueryId >= 0 group by id) a join  (select id,userid from t1 where QueryId >= 0 group by id) b on a.id=b.id where a.id>990000 and b.id>990000 limit 10;
全局索引

/*{"mpp":true,"exec":"no_index_join"}*/ select * from (select id,userid from t1 where QueryId >= 0 group by id) a join  (select id,userid from t1 where userid=100 group by id) b on a.id=b.id  limit 10;

 /*{"mpp":true}*/ select * from (select max(id+9) as id,userid from t1 group by userid) a group by id+1;
 
 /*{"mpp":true}*/ select * from (select id+9 as id,userid from t1 where userid>0) a group by userid;
 
  /*{"mpp":true}*/ select id,userid from (select id+9 as id,userid from t1 where userid>0) a group by userid,id limit 10;
  
  /*{"mpp":true}*/ select * from (select id,userid from (select id+9 as id,userid from t1 where userid>0) a group by userid,id) c join (select id,userid from (select id+9 as id,userid from t1 where userid>0) a group by userid,id) d on c.id=d.id order by c.id limit 10;
  
  /*{"mpp":true}*/select id,sum(pay) as pv from t1 where date>20220323 and mtag>=0 and type>=0 group by planid order by pv desc limit 10;
  
  /*{"mpp":true}*/select test1.id,test1.userid from test1 join (select id,userid from test1 where id>990000 union select id,userid from test1 where id>990000) b on test1.id=b.id;
  
/*{"mpp":true}*/ select count(1) from test1 group by userid;
/*{"mpp":true}*/ select userid,count(id) from test1 group by userid;
/*{"mpp":true}*/ select distinct userid from test1;
/*{"mpp":true}*/ select count(distinct userid) from test1;
/*{"mpp":true}*/ select count(distinct userid) from test1 group by id;

/*{"mpp":true}*/ select * from ( select count(distinct userid) as a, max(planid) as b, min(hour) as c from (select max(userid) as userid, max(PlanId) as planid, hour from test1 where IdeaId>40385015227 group by hour) a union select userid, planid, hour from test1 where Pay>100)m order by m.a,m.b,m.c;
```

复杂sql测试，参考：

复杂sql1：

```cpp
explain format='plan'
/*{"mpp":true}*/ 
/*{"mpp":true,"exec":"no_index_join"}*/
SELECT
  STR_TO_DATE(`SQLV_1013E46DIO5I3ZNRLV89`.`date`, '%Y%m%d') AS FLV9R0IFY1JUCP,
  SUM(`SQLV_1013E46DIO5I3ZNRLV89`.`c1`) + SUM(DISTINCT(`SQLV_1013E46DIO5I3ZNRLV89`.`c2`)) AS FLV9R0KL1WJYZ,
  sum(c3) + sum(c4 + c5 + c6) AS FLV9R0MEDBC3P
FROM
  (select
   	b.date as date,
    userid, c1,c2,c3,c4,c5,c6,d1
    from (
        SELECT
            userid,
            date,
            sum(if(WMatchId = 63, Pay, 0)) * 100 as c1,
            sum(if(hour IN ('9', '10') and Type = 1, Pay, 0))  * 100 as c2,
            sum(case when WMatchId = 63 then PageViews 
                    when MTag in ('1', '2') and PTag = 0 then Pay 
                    else 0 end)  * 100 as c3,
            count(distinct case when MTag = '0' then PClicks else null end) as c4,
            count(distinct case when MTag = '1' and Hour > 10 then QueryId else null end) as c5,
            count(distinct case when WMatchId = '31' and PlanId > 920714 then QueryId else null end) as c6
        from test1
        where (Date = 20230911) or (Date between 20220211 and 20240501)
        group by date, userid, planid
    ) a
    join (
        select 
            date,
            (PageViews + PClicks + Pay)  * 100 as d1
            from test1
            where (Date = 20230911) or (Date between 20220211 and 20240501)
    ) b on a.Date = b.Date
 ) AS SQLV_1013E46DIO5I3ZNRLV89
WHERE
  (`SQLV_1013E46DIO5I3ZNRLV89`.`date` >= '20230419' AND `SQLV_1013E46DIO5I3ZNRLV89`.`date` <= '20240425')
GROUP BY
  STR_TO_DATE(`SQLV_1013E46DIO5I3ZNRLV89`.`date`, '%Y%m%d')
ORDER BY
  STR_TO_DATE(`SQLV_1013E46DIO5I3ZNRLV89`.`date`, '%Y%m%d') asc
LIMIT 0, 10000
```

复杂sql2：

```cpp
/*{"mpp":true}*/
SELECT
  '全部' AS FLVEXWVQF50F65,
  `SQLV_1013E46DIO5I3ZNRLV89`.`userid` AS FLVDXL0SH5OLM6,
  SUM(`SQLV_1013E46DIO5I3ZNRLV89`.`c1`) / (COUNT(DISTINCT(`SQLV_1013E46DIO5I3ZNRLV89`.`date`))) AS FLVF1T4PK4IWRZ,
  SUM(`SQLV_1013E46DIO5I3ZNRLV89`.`c2`) / (COUNT(DISTINCT(`SQLV_1013E46DIO5I3ZNRLV89`.`date`))) AS FLVF1TDOJ5NSDC,
  SUM(`SQLV_1013E46DIO5I3ZNRLV89`.`c3`) / (COUNT(DISTINCT(`SQLV_1013E46DIO5I3ZNRLV89`.`date`))) AS FLVF1UTVF4SO98,
  sum(m1) / sum(c1) AS FLVDV6KK94R5NX,
  sum(c1 + c2 + c3) / sum(d1) AS FLVDZD9KR3ORIZ,
  SUM(`SQLV_1013E46DIO5I3ZNRLV89`.`m1`) / SUM((`SQLV_1013E46DIO5I3ZNRLV89`.`c1`)) AS FLVF6TLXJ2Z24C,
  SUM(`SQLV_1013E46DIO5I3ZNRLV89`.`m1`) / SUM((`SQLV_1013E46DIO5I3ZNRLV89`.`c1`)) AS FLVF6TJ3APBPY,
  (SUM((`SQLV_1013E46DIO5I3ZNRLV89`.`c4`))) / (COUNT(DISTINCT(`SQLV_1013E46DIO5I3ZNRLV89`.`date`))) AS FLVF0Z5JG1OKD3,
  SUM(`SQLV_1013E46DIO5I3ZNRLV89`.`c5`) / (COUNT(DISTINCT(`SQLV_1013E46DIO5I3ZNRLV89`.`date`))) AS FLVF16IPN2YIFK
FROM
  (select
    a.date as date,
    userid,
    PlanId,
    UnitId,
    c1,
    c2,
    c3,
    c4,
    c5,
    c6 + c5 + c4 as m1,
  d1
from (
    SELECT
        date,
        UserId,
        PlanId,
        UnitId,
        sum(if(Hour = 10, PageViews, 0)) + 100000 as c1,
        sum(if(PTag IN ('0', '1') and Type >= 0, Pay, 0)) + 100000 as c2,
        sum(case when Hour = 11 then PageViews
             when Hour in (12, 13) and Type = 1 then PClicks
             else 0 end) + 100000 as c3,
        count(distinct case when MTag = 63 then Pay else null end) as c4,
        count(distinct case when MTag =31 and PageViews > 1 then PageViews else null end) as c5,
        count(distinct case when Pay >0 and MTag > 0 then PClicks else null end) as c6
    from test1
    where (date between 20230418 and 20230424) or (date between 20230601 and 20240407)
    group by  date, UserId
) a
join (
    select
        date,
        (MTag + Type + PageViews + PClicks + Pay) + 10000 as d1
    from test1
    where (date between 20230418 and 20230424) or (date between 20230601 and 20240407)
) b on a.date = b.date) AS SQLV_1013E46DIO5I3ZNRLV89
WHERE
  (`SQLV_1013E46DIO5I3ZNRLV89`.`date` >= '20230418' AND `SQLV_1013E46DIO5I3ZNRLV89`.`date` <= '20240424')
GROUP BY
  '全部',
  `SQLV_1013E46DIO5I3ZNRLV89`.`userid`
LIMIT 0, 10000;
```

复杂sql3：

```cpp
 /*{"mpp":true}*/
 /*{"mpp":true,"exec":"no_index_join"}*/
select 
        cnt.is_move,a2,a3,a4,
        cust_aix_pay,
        cust_fc_pay,
        uc_aix_pay
from (
    SELECT
        '全部' as is_move,
        count(distinct id) as a2,
        count(distinct userid) as a3,
        count(distinct date) as a4
    from test1
    where date >= '20220502' and date <= '20240508' and pay = 0 
 
    union all
 
    SELECT
        '搬家' as is_move,
        count(distinct PlanId) as a2,
        count(distinct UnitId) as a3,
        count(distinct QueryId) as a4
    from test1
    WHERE date >= '20220502' and date <= '20240508' and PTag=1
    
    union all
 
    SELECT
        '搬家对齐' as is_move,
        count(distinct IdeaId) as a2,
        count(distinct WordId) as a3,
        count(distinct WInfoId) as a4
    from test1
    WHERE date >= '20220502' and date <= '20240508' and queryid>0
) cnt
join (
    select
        uc_charge.is_move as is_move,
        cust_aix_pay,
        cust_fc_pay,
        uc_aix_pay, 
        uc_fc_pay 
    from (
        select
            is_move,
            date,
            sum(aix_pay) as uc_aix_pay,
            sum(fc_pay) as uc_fc_pay  
        from (
            select date, userid, planid, '搬家对齐' as is_move
            from test1
            where date >= '20220502' and date <= '20240508' and ptag = 1024 
            group by planid 
 
            union all
 
            select date, userid, planid, '搬家对齐1' as is_move
            from test1
            where date >= '20220502' and date <= '20240508' and ptag = 0 
            group by planid  -- 先圈轻舸用户
 
            union all
 
            select  date, userid, planid, '搬家对齐2' as is_move
            from test1
            where date >= '20220502' and date <= '20240508' and ptag = 512
 
 
        ) t1
        join (
            select
                userid,
                planid,
                sum(if(ptag = 0, pay, 0)) as aix_pay,
                sum(if(ptag != 0, PClicks, 0)) as fc_pay
            from test1
            where date >= '20220502' and date <= '20240508'
            group by userid,planid
        ) t2 on t1.userid = t2.userid and t1.planid=t2.planid
        group by
            is_move
    ) uc_charge
    join (
        select
            is_move,
            sum(aix_pay) as cust_aix_pay,
            sum(fc_pay) as cust_fc_pay 
        from (
            select  date, userid, planid,  '搬家对齐' as is_move
            from test1
            where date >= '20220502' and date <= '20240508' and WMatchId >= 0
            group by userid 
 
            union all
 
            select  date, userid, planid,  '搬家' as is_move
            from test1
            where date >= '20220502' and date <= '20240508' and PTag>0
            group by userid  
 
            union all
 
            select date, userid, planid,  '全部' as is_move
            from test1
            where date >= '20220502' and date <= '20240508'
            group by userid  
 
        ) tt1
        join (
            select
                date, userid, planid, 
                sum(if(Type = 0, Pay, 0)) as aix_pay,
                sum(if(PTag >=1024, PTag, 0)) as fc_pay
            from test1
            where date >= '20220502' and date <= '20240508'
            group by userid
        ) tt2 on tt1.userid = tt2.userid
        group by
            is_move
    ) cust_charge on uc_charge.is_move = cust_charge.is_move
) charge on  cnt.is_move = charge.is_move;
```

merge场景测试示例：

比如拿测试表test_split测试merge场景

![图片](resources/MPP测试remind不断补充_image_001.png)

1. 删除部分数据构建几个空region

![图片](resources/MPP测试remind不断补充_image_002.png)

delete where id>=start_key and id<=end_key;

![图片](resources/MPP测试remind不断补充_image_003.png)

2. 不断查询看sum值，对比sum值不变

/*{"mpp":true}*/ select sum(id) from TEST.test_split where id>0"

3. 打开表region merge开关

use TEST;

handle schema_conf test_split need_merge true;

![图片](resources/MPP测试remind不断补充_image_004.png)

4. 检查sum值是否不变（merge比较慢，可能等待久一点）

出现以下两个日志，说明查询命中了merge

cat baikaldb.log.wf | grep ES_VERSION_OLD

![图片](resources/MPP测试remind不断补充_image_005.png)

cat baikaldb.log.wf.2024070917 | grep "exchange_receiver_node.cpp:177"

![图片](resources/MPP测试remind不断补充_image_006.png)

