# databoot集群效果

# AIX查数

case1:

```cpp
SELECT
  STR_TO_DATE(`SQLV_1013E46DIO5I3ZNRLV89`.`event_day`, '%Y%m%d') AS FLV9R0IFY1JUCP,
  SUM(`SQLV_1013E46DIO5I3ZNRLV89`.`fc_and_qg_pay`) / SUM(DISTINCT(`SQLV_1013E46DIO5I3ZNRLV89`.`has_aix_pay_cust_total_pay`)) AS FLV9R0KL1WJYZ,
  sum(qg_pay) / sum(qg_pay + fc_ocpc_wise_pay + fc_cpc_wise_pay) AS FLV9R0MEDBC3P
FROM
  (select
    a.event_day as event_day,
    is_only_aix,
    is_move,
    is_duiqi,
    qg_pay,
    qg_wise_pay,
    qg_pc_pay,
    fc_gs_pay,
    (fc_and_qg_pay - qg_pay - fc_gs_pay) as fc_nogs_pay,
    fc_ocpc_pay,
    fc_ocpc_wise_pay,
    fc_ocpc_pc_pay,
    fc_ocpc_gs_pay,
    fc_ocpc_nogs_pay,
    fc_cpc_pay,
    fc_cpc_wise_pay,
    fc_cpc_pc_pay,
    fc_cpc_gs_pay,
    fc_cpc_nogs_pay,
    fc_and_qg_pay,
    has_aix_pay_cust_total_pay,
    aix_plan_num,
    fc_ocpc_plan_num,
    fc_cpc_plan_num
from (
    SELECT
        event_day,
        is_only_aix,
        is_move,
        is_duiqi,
        -- sum(if(channel = 'aix_fc' and is_duiqi = 1, pay_amount_1d, 0)) / 100000 as qg_duiqi_pay,
        sum(if(channel = 'aix_fc', pay_amount_1d, 0)) / 100000 as qg_pay,
        sum(if(channel = 'aix_fc', wise_pay_amount_1d, 0)) / 100000 as qg_wise_pay,
        sum(if(channel = 'aix_fc', pc_pay_amount_1d, 0)) / 100000 as qg_pc_pay,
        sum(if(channel = 'aix_fc', gs_pay_amount_1d, 0)) / 100000 as qg_gs_pay,
        sum(if(channel IN ('fc_ocpc', 'fc_cpc') and is_uc_has_aix_pay = 1, gs_pay_amount_1d, 0)) / 100000 as fc_gs_pay,
        sum(if(channel = 'fc_ocpc' and is_uc_has_aix_pay = 1, pay_amount_1d, 0)) / 100000 as fc_ocpc_pay,
        sum(if(channel = 'fc_ocpc' and is_uc_has_aix_pay = 1, wise_pay_amount_1d, 0)) / 100000 as fc_ocpc_wise_pay,
        sum(if(channel = 'fc_ocpc' and is_uc_has_aix_pay = 1, pc_pay_amount_1d, 0)) / 100000 as fc_ocpc_pc_pay,
        sum(if(channel = 'fc_ocpc' and is_uc_has_aix_pay = 1, gs_pay_amount_1d, 0)) / 100000 as fc_ocpc_gs_pay,
        sum(if(channel = 'fc_ocpc' and is_uc_has_aix_pay = 1, nogs_pay_amount_1d, 0)) / 100000 as fc_ocpc_nogs_pay,
        sum(if(channel = 'fc_cpc' and is_uc_has_aix_pay = 1, pay_amount_1d, 0)) / 100000 as fc_cpc_pay,
        sum(if(channel = 'fc_cpc' and is_uc_has_aix_pay = 1, wise_pay_amount_1d, 0)) / 100000 as fc_cpc_wise_pay,
        sum(if(channel = 'fc_cpc' and is_uc_has_aix_pay = 1, pc_pay_amount_1d, 0)) / 100000 as fc_cpc_pc_pay,
        sum(if(channel = 'fc_cpc' and is_uc_has_aix_pay = 1, gs_pay_amount_1d, 0)) / 100000 as fc_cpc_gs_pay,
        sum(if(channel = 'fc_cpc' and is_uc_has_aix_pay = 1, nogs_pay_amount_1d, 0)) / 100000 as fc_cpc_nogs_pay,
        sum(case when channel = 'aix_fc' then pay_amount_1d 
        when channel in ('fc_ocpc', 'fc_cpc') and is_uc_has_aix_pay = 1 then wise_pay_amount_1d 
        else 0 end) / 100000 as fc_and_qg_pay,
        count(distinct case when channel = 'aix_fc' then plan_id else null end) as aix_plan_num,
        count(distinct case when channel = 'fc_ocpc' and is_uc_has_aix_pay = 1 then plan_id else null end) as fc_ocpc_plan_num,
        count(distinct case when channel = 'fc_cpc' and is_uc_has_aix_pay = 1 then plan_id else null end) as fc_cpc_plan_num
        -- 56060000 as total_cust_pay
    from dws_material_aix_channel_plan_1d
    where (event_day = 20240419)
    or (event_day between 20240419 and 20240425)
    group by 
        event_day,
        is_only_aix,
        is_move,
        is_duiqi
) a
join (
    select 
        event_day,
        (aix_pay_amount_1d + has_aixpay_cust_fc_cpcplan_pay_amount_1d + has_aixpay_cust_fc_strategy_pay_amount_1d) / 100000 as has_aix_pay_cust_total_pay
    from dws_material_aix_summary_index_1d
    where (event_day = 20240419)
    or (event_day between 20240419 and 20240425)
) b on a.event_day = b.event_day) AS SQLV_1013E46DIO5I3ZNRLV89
WHERE
  (`SQLV_1013E46DIO5I3ZNRLV89`.`event_day` >= '20240419' AND `SQLV_1013E46DIO5I3ZNRLV89`.`event_day` <= '20240425')
GROUP BY
  STR_TO_DATE(`SQLV_1013E46DIO5I3ZNRLV89`.`event_day`, '%Y%m%d')
ORDER BY
  STR_TO_DATE(`SQLV_1013E46DIO5I3ZNRLV89`.`event_day`, '%Y%m%d') asc
LIMIT 0, 10000
```

53s->6.7s

![图片](resources/databoot集群效果_image_001.png)

![图片](resources/databoot集群效果_image_002.png)

case2：

```cpp
SELECT
  '全部' AS FLVEXWVQF50F65,
  `SQLV_1013E46DIO5I3ZNRLV89`.`is_move` AS FLVDXL0SH5OLM6,
  SUM(`SQLV_1013E46DIO5I3ZNRLV89`.`qg_pay`) / (COUNT(DISTINCT(`SQLV_1013E46DIO5I3ZNRLV89`.`event_day`))) AS FLVF1T4PK4IWRZ,
  SUM(`SQLV_1013E46DIO5I3ZNRLV89`.`fc_gs_pay`) / (COUNT(DISTINCT(`SQLV_1013E46DIO5I3ZNRLV89`.`event_day`))) AS FLVF1TDOJ5NSDC,
  SUM(`SQLV_1013E46DIO5I3ZNRLV89`.`fc_nogs_pay`) / (COUNT(DISTINCT(`SQLV_1013E46DIO5I3ZNRLV89`.`event_day`))) AS FLVF1UTVF4SO98,
  sum(qg_pay) / sum(qg_pay + fc_ocpc_wise_pay + fc_cpc_wise_pay) AS FLVDV6KK94R5NX,
  sum(qg_pay) / sum(fc_and_qg_pay) AS FLVDV6OC75V3LQ,
  sum(fc_gs_pay) / sum(fc_and_qg_pay) AS FLVDV6QQB5QCQE,
  sum(qg_pay + fc_gs_pay) / sum(fc_and_qg_pay) AS FLVDZD9KR3ORIZ,
  sum(fc_nogs_pay) / sum(fc_and_qg_pay) AS FLVDV6RLH3U7P3,
  SUM(`SQLV_1013E46DIO5I3ZNRLV89`.`qg_pay`) / SUM(DISTINCT(`SQLV_1013E46DIO5I3ZNRLV89`.`has_aix_pay_cust_total_pay`)) AS FLVF6TLXJ2Z24C,
  SUM(`SQLV_1013E46DIO5I3ZNRLV89`.`fc_and_qg_pay`) / SUM(DISTINCT(`SQLV_1013E46DIO5I3ZNRLV89`.`has_aix_pay_cust_total_pay`)) AS FLVF6TJ3APBPY,
  (SUM(DISTINCT(`SQLV_1013E46DIO5I3ZNRLV89`.`has_aix_pay_cust_total_pay`))) / (COUNT(DISTINCT(`SQLV_1013E46DIO5I3ZNRLV89`.`event_day`))) AS FLVF0Z5JG1OKD3,
  SUM(`SQLV_1013E46DIO5I3ZNRLV89`.`fc_and_qg_pay`) / (COUNT(DISTINCT(`SQLV_1013E46DIO5I3ZNRLV89`.`event_day`))) AS FLVF16IPN2YIFK
FROM
  (select
    a.event_day as event_day,
    is_only_aix,
    is_move,
    is_duiqi,
    qg_pay,
    qg_wise_pay,
    qg_pc_pay,
    fc_gs_pay,
    (fc_and_qg_pay - qg_pay - fc_gs_pay) as fc_nogs_pay,
    fc_ocpc_pay,
    fc_ocpc_wise_pay,
    fc_ocpc_pc_pay,
    fc_ocpc_gs_pay,
    fc_ocpc_nogs_pay,
    fc_cpc_pay,
    fc_cpc_wise_pay,
    fc_cpc_pc_pay,
    fc_cpc_gs_pay,
    fc_cpc_nogs_pay,
    fc_and_qg_pay,
    has_aix_pay_cust_total_pay,
    aix_plan_num,
    fc_ocpc_plan_num,
    fc_cpc_plan_num
from (
    SELECT
        event_day,
        is_only_aix,
        is_move,
        is_duiqi,
        -- sum(if(channel = 'aix_fc' and is_duiqi = 1, pay_amount_1d, 0)) / 100000 as qg_duiqi_pay,
        sum(if(channel = 'aix_fc', pay_amount_1d, 0)) / 100000 as qg_pay,
        sum(if(channel = 'aix_fc', wise_pay_amount_1d, 0)) / 100000 as qg_wise_pay,
        sum(if(channel = 'aix_fc', pc_pay_amount_1d, 0)) / 100000 as qg_pc_pay,
        sum(if(channel = 'aix_fc', gs_pay_amount_1d, 0)) / 100000 as qg_gs_pay,
        sum(if(channel IN ('fc_ocpc', 'fc_cpc') and is_uc_has_aix_pay = 1, gs_pay_amount_1d, 0)) / 100000 as fc_gs_pay,
        sum(if(channel = 'fc_ocpc' and is_uc_has_aix_pay = 1, pay_amount_1d, 0)) / 100000 as fc_ocpc_pay,
        sum(if(channel = 'fc_ocpc' and is_uc_has_aix_pay = 1, wise_pay_amount_1d, 0)) / 100000 as fc_ocpc_wise_pay,
        sum(if(channel = 'fc_ocpc' and is_uc_has_aix_pay = 1, pc_pay_amount_1d, 0)) / 100000 as fc_ocpc_pc_pay,
        sum(if(channel = 'fc_ocpc' and is_uc_has_aix_pay = 1, gs_pay_amount_1d, 0)) / 100000 as fc_ocpc_gs_pay,
        sum(if(channel = 'fc_ocpc' and is_uc_has_aix_pay = 1, nogs_pay_amount_1d, 0)) / 100000 as fc_ocpc_nogs_pay,
        sum(if(channel = 'fc_cpc' and is_uc_has_aix_pay = 1, pay_amount_1d, 0)) / 100000 as fc_cpc_pay,
        sum(if(channel = 'fc_cpc' and is_uc_has_aix_pay = 1, wise_pay_amount_1d, 0)) / 100000 as fc_cpc_wise_pay,
        sum(if(channel = 'fc_cpc' and is_uc_has_aix_pay = 1, pc_pay_amount_1d, 0)) / 100000 as fc_cpc_pc_pay,
        sum(if(channel = 'fc_cpc' and is_uc_has_aix_pay = 1, gs_pay_amount_1d, 0)) / 100000 as fc_cpc_gs_pay,
        sum(if(channel = 'fc_cpc' and is_uc_has_aix_pay = 1, nogs_pay_amount_1d, 0)) / 100000 as fc_cpc_nogs_pay,
        sum(case when channel = 'aix_fc' then pay_amount_1d 
        when channel in ('fc_ocpc', 'fc_cpc') and is_uc_has_aix_pay = 1 then wise_pay_amount_1d 
        else 0 end) / 100000 as fc_and_qg_pay,
        count(distinct case when channel = 'aix_fc' then plan_id else null end) as aix_plan_num,
        count(distinct case when channel = 'fc_ocpc' and is_uc_has_aix_pay = 1 then plan_id else null end) as fc_ocpc_plan_num,
        count(distinct case when channel = 'fc_cpc' and is_uc_has_aix_pay = 1 then plan_id else null end) as fc_cpc_plan_num
        -- 56060000 as total_cust_pay
    from dws_material_aix_channel_plan_1d
    where (event_day between 20240418 and 20240424)
    or (event_day between 20240401 and 20240407)
    group by 
        event_day,
        is_only_aix,
        is_move,
        is_duiqi
) a
join (
    select 
        event_day,
        (aix_pay_amount_1d + has_aixpay_cust_fc_cpcplan_pay_amount_1d + has_aixpay_cust_fc_strategy_pay_amount_1d) / 100000 as has_aix_pay_cust_total_pay
    from dws_material_aix_summary_index_1d
    where (event_day between 20240418 and 20240424)
    or (event_day between 20240401 and 20240407)
) b on a.event_day = b.event_day) AS SQLV_1013E46DIO5I3ZNRLV89
WHERE
  (`SQLV_1013E46DIO5I3ZNRLV89`.`event_day` >= '20240418' AND `SQLV_1013E46DIO5I3ZNRLV89`.`event_day` <= '20240424')
GROUP BY
  '全部',
  `SQLV_1013E46DIO5I3ZNRLV89`.`is_move`
LIMIT 0, 10000
```

52s -> 6.9s

![图片](resources/databoot集群效果_image_003.png)

![图片](resources/databoot集群效果_image_004.png)

case 3:

```cpp
SELECT
  STR_TO_DATE(`SQLV_1013E46DIO5I3ZNRLV89`.`event_day`, '%Y%m%d') AS FLVDSQTCP1UK54,
  `SQLV_1013E46DIO5I3ZNRLV89`.`is_move` AS FLVDXL0SH5OLM6,
  SUM(`SQLV_1013E46DIO5I3ZNRLV89`.`aix_plan_num`) AS FLVF6VDOM66JG,
  SUM(`SQLV_1013E46DIO5I3ZNRLV89`.`qg_pay`) AS FLVDSRAKD2GTUB,
  SUM(`SQLV_1013E46DIO5I3ZNRLV89`.`fc_gs_pay`) AS FLVDVT9AD3HS6W,
  SUM(`SQLV_1013E46DIO5I3ZNRLV89`.`fc_nogs_pay`) AS FLVDVTCA42AX4D,
  sum(qg_pay) / sum(qg_pay + fc_ocpc_wise_pay + fc_cpc_wise_pay) AS FLVDV6KK94R5NX,
  sum(fc_gs_pay) / sum(fc_and_qg_pay) AS FLVDV6QQB5QCQE,
  sum(qg_pay + fc_gs_pay) / sum(fc_and_qg_pay) AS FLVDZD9KR3ORIZ,
  sum(fc_nogs_pay) / sum(fc_and_qg_pay) AS FLVDV6RLH3U7P3,
  MAX(`SQLV_1013E46DIO5I3ZNRLV89`.`has_aix_pay_cust_total_pay`) AS FLVDSTFT745G08,
  SUM(`SQLV_1013E46DIO5I3ZNRLV89`.`fc_and_qg_pay`) AS FLVDSTEPQ22NO2,
  sum(qg_pay) / sum(fc_and_qg_pay) AS FLVDV6OC75V3LQ,
  SUM(`SQLV_1013E46DIO5I3ZNRLV89`.`fc_and_qg_pay`) / SUM(DISTINCT(`SQLV_1013E46DIO5I3ZNRLV89`.`has_aix_pay_cust_total_pay`)) AS FLVDV6JM48J36,
  SUM(`SQLV_1013E46DIO5I3ZNRLV89`.`qg_pay`) / SUM(DISTINCT(`SQLV_1013E46DIO5I3ZNRLV89`.`has_aix_pay_cust_total_pay`)) AS FLVDV6HUH1W2XB
FROM
  (select
    a.event_day as event_day,
    is_only_aix,
    is_move,
    is_duiqi,
    qg_pay,
    qg_wise_pay,
    qg_pc_pay,
    fc_gs_pay,
    (fc_and_qg_pay - qg_pay - fc_gs_pay) as fc_nogs_pay,
    fc_ocpc_pay,
    fc_ocpc_wise_pay,
    fc_ocpc_pc_pay,
    fc_ocpc_gs_pay,
    fc_ocpc_nogs_pay,
    fc_cpc_pay,
    fc_cpc_wise_pay,
    fc_cpc_pc_pay,
    fc_cpc_gs_pay,
    fc_cpc_nogs_pay,
    fc_and_qg_pay,
    has_aix_pay_cust_total_pay,
    aix_plan_num,
    fc_ocpc_plan_num,
    fc_cpc_plan_num
from (
    SELECT
        event_day,
        is_only_aix,
        is_move,
        is_duiqi,
        -- sum(if(channel = 'aix_fc' and is_duiqi = 1, pay_amount_1d, 0)) / 100000 as qg_duiqi_pay,
        sum(if(channel = 'aix_fc', pay_amount_1d, 0)) / 100000 as qg_pay,
        sum(if(channel = 'aix_fc', wise_pay_amount_1d, 0)) / 100000 as qg_wise_pay,
        sum(if(channel = 'aix_fc', pc_pay_amount_1d, 0)) / 100000 as qg_pc_pay,
        sum(if(channel = 'aix_fc', gs_pay_amount_1d, 0)) / 100000 as qg_gs_pay,
        sum(if(channel IN ('fc_ocpc', 'fc_cpc') and is_uc_has_aix_pay = 1, gs_pay_amount_1d, 0)) / 100000 as fc_gs_pay,
        sum(if(channel = 'fc_ocpc' and is_uc_has_aix_pay = 1, pay_amount_1d, 0)) / 100000 as fc_ocpc_pay,
        sum(if(channel = 'fc_ocpc' and is_uc_has_aix_pay = 1, wise_pay_amount_1d, 0)) / 100000 as fc_ocpc_wise_pay,
        sum(if(channel = 'fc_ocpc' and is_uc_has_aix_pay = 1, pc_pay_amount_1d, 0)) / 100000 as fc_ocpc_pc_pay,
        sum(if(channel = 'fc_ocpc' and is_uc_has_aix_pay = 1, gs_pay_amount_1d, 0)) / 100000 as fc_ocpc_gs_pay,
        sum(if(channel = 'fc_ocpc' and is_uc_has_aix_pay = 1, nogs_pay_amount_1d, 0)) / 100000 as fc_ocpc_nogs_pay,
        sum(if(channel = 'fc_cpc' and is_uc_has_aix_pay = 1, pay_amount_1d, 0)) / 100000 as fc_cpc_pay,
        sum(if(channel = 'fc_cpc' and is_uc_has_aix_pay = 1, wise_pay_amount_1d, 0)) / 100000 as fc_cpc_wise_pay,
        sum(if(channel = 'fc_cpc' and is_uc_has_aix_pay = 1, pc_pay_amount_1d, 0)) / 100000 as fc_cpc_pc_pay,
        sum(if(channel = 'fc_cpc' and is_uc_has_aix_pay = 1, gs_pay_amount_1d, 0)) / 100000 as fc_cpc_gs_pay,
        sum(if(channel = 'fc_cpc' and is_uc_has_aix_pay = 1, nogs_pay_amount_1d, 0)) / 100000 as fc_cpc_nogs_pay,
        sum(case when channel = 'aix_fc' then pay_amount_1d 
        when channel in ('fc_ocpc', 'fc_cpc') and is_uc_has_aix_pay = 1 then wise_pay_amount_1d 
        else 0 end) / 100000 as fc_and_qg_pay,
        count(distinct case when channel = 'aix_fc' then plan_id else null end) as aix_plan_num,
        count(distinct case when channel = 'fc_ocpc' and is_uc_has_aix_pay = 1 then plan_id else null end) as fc_ocpc_plan_num,
        count(distinct case when channel = 'fc_cpc' and is_uc_has_aix_pay = 1 then plan_id else null end) as fc_cpc_plan_num
        -- 56060000 as total_cust_pay
    from dws_material_aix_channel_plan_1d
    where (event_day between 20240418 and 20240424)
    or (event_day between 20240401 and 20240407)
    group by 
        event_day,
        is_only_aix,
        is_move,
        is_duiqi
) a
join (
    select 
        event_day,
        (aix_pay_amount_1d + has_aixpay_cust_fc_cpcplan_pay_amount_1d + has_aixpay_cust_fc_strategy_pay_amount_1d) / 100000 as has_aix_pay_cust_total_pay
    from dws_material_aix_summary_index_1d
    where (event_day between 20240418 and 20240424)
    or (event_day between 20240401 and 20240407)
) b on a.event_day = b.event_day) AS SQLV_1013E46DIO5I3ZNRLV89
WHERE
  (`SQLV_1013E46DIO5I3ZNRLV89`.`event_day` >= '20240418' AND `SQLV_1013E46DIO5I3ZNRLV89`.`event_day` <= '20240424')
GROUP BY
  STR_TO_DATE(`SQLV_1013E46DIO5I3ZNRLV89`.`event_day`, '%Y%m%d'),
  `SQLV_1013E46DIO5I3ZNRLV89`.`is_move`
ORDER BY
  STR_TO_DATE(`SQLV_1013E46DIO5I3ZNRLV89`.`event_day`, '%Y%m%d') asc
LIMIT 0, 10000
```

50s->7.48s

![图片](resources/databoot集群效果_image_005.png)

![图片](resources/databoot集群效果_image_006.png)

case 4: （需要支持CONVERT、union）

```cpp
SELECT
  STR_TO_DATE(`SQLV_1013E78S100FS3VBN4JX`.`event_day`, '%Y%m%d') AS FLVF0BCPX4JI3G,
  CONVERT(`SQLV_1013E78S100FS3VBN4JX`.`is_move`, CHAR) AS FLVF0BE5K51H3T,
  SUM(`SQLV_1013E78S100FS3VBN4JX`.`uc_cnt`) AS FLVF0NTY044IYH,
  SUM(`SQLV_1013E78S100FS3VBN4JX`.`cust_cnt`) AS FLVF0NSEZ3OW5J,
  SUM(`SQLV_1013E78S100FS3VBN4JX`.`uc_aix_pay`) AS FLVF0OM4KW8RL,
  SUM(`SQLV_1013E78S100FS3VBN4JX`.`uc_fc_pay`) AS FLVF0PMFS3FHEL,
  SUM(`SQLV_1013E78S100FS3VBN4JX`.`cust_aix_pay`) AS FLVF0PUGU1W9D7,
  SUM(`SQLV_1013E78S100FS3VBN4JX`.`cust_fc_pay`) AS FLVF0PWEKG8T,
  AVG(uc_aix_pay / uc_cnt) AS FLVF0QQ4D3AGF4,
  AVG(cust_aix_pay / cust_cnt) AS FLVF10SEG5AU1,
  AVG(uc_fc_pay / uc_cnt) AS FLVF0QRNM3Y8UU,
  AVG(cust_fc_pay / cust_cnt) AS FLVF10UNALJBE
FROM
  (select 
    cnt.event_day as event_day,
    cnt.is_move as is_move,
    cust_cnt,
    uc_cnt,
    cust_aix_pay,
    cust_fc_pay,
    uc_aix_pay,
    uc_fc_pay
from (
    select
        count_cust.event_day as event_day,
        count_cust.is_move as is_move,
        uc_cnt,
        cust_cnt
    from (
        SELECT
            event_day,
            '搬家' as is_move,
            count(distinct cust_uc_id) as cust_cnt

        from
            dws_material_aix_channel_plan_1d
        where
            event_day between 20240418 and 20240424
            and channel = 'aix_fc'
            and is_move = 1
        group by
            event_day
    ) count_cust
    join (

        SELECT
            event_day,
            '搬家' as is_move,
            count(distinct uc_id) as uc_cnt
        from
            dws_material_aix_channel_plan_1d
        where
            event_day between 20240418 and 20240424
            and channel = 'aix_fc'
            and is_move = 1
        group by
            event_day
    ) count_uc on count_cust.event_day = count_uc.event_day
        and count_cust.is_move = count_uc.is_move

    union all

    select
        count_cust1.event_day as event_day,
        count_cust1.is_move as is_move,
        uc_cnt,
        cust_cnt
    from (
        SELECT
            event_day,
            '全部' as is_move,
            count(distinct cust_uc_id) as cust_cnt

        from
            dws_material_aix_channel_plan_1d
        where
            event_day between 20240418 and 20240424
            and channel = 'aix_fc'
        group by
            event_day
    ) count_cust1
    join (
        SELECT
            event_day,
            '全部' as is_move,
            count(distinct uc_id) as uc_cnt
        from
            dws_material_aix_channel_plan_1d
        where
            event_day between 20240418 and 20240424
            and channel = 'aix_fc'
        group by
            event_day
    ) count_uc1 on count_cust1.event_day = count_uc1.event_day
        and count_cust1.is_move = count_uc1.is_move
) cnt
join (
    select 
        t1.event_day as event_day,
        is_move,
        sum(aix_pay) as uc_aix_pay,
        sum(fc_pay) as uc_fc_pay
    from (
        select distinct 
            event_day, 
            '全部' as is_move,
            uc_id
        from dws_material_aix_channel_plan_1d
        where event_day between 20240418 and 20240424
            and channel = 'aix_fc'
        
        union all
        
        select distinct 
            event_day, 
            '搬家' as is_move,
            uc_id
        from dws_material_aix_channel_plan_1d
        where event_day between 20240418 and 20240424
            and channel = 'aix_fc'
            and is_move = 1
    ) t1
    join (
        select 
            event_day, 
            uc_id,
            aix_fc_pay_amount_1d / 100000 as aix_pay,
            fc_wise_pay_amount_1d / 100000 as fc_pay
        from dws_material_aix_fc_uc_1d 
        where event_day between 20240418 and 20240424
            and is_uc_has_aix_pay = 1
    ) t2 on t1.event_day = t2.event_day
        and t1.uc_id = t2.uc_id
    group by
        event_day, 
        is_move
) uc_charge
on cnt.event_day = uc_charge.event_day
    and cnt.is_move = uc_charge.is_move
join (
    select 
        tt1.event_day as event_day,
        is_move,
        sum(aix_pay) as cust_aix_pay,
        sum(fc_pay) as cust_fc_pay
    from (
        select distinct 
            event_day, 
            '全部' as is_move,
            cust_uc_id
        from dws_material_aix_channel_plan_1d
        where event_day between 20240418 and 20240424
            and channel = 'aix_fc'
        
        union all
        
        select distinct 
            event_day, 
            '搬家' as is_move,
            cust_uc_id
        from dws_material_aix_channel_plan_1d
        where event_day between 20240418 and 20240424
            and channel = 'aix_fc'
            and is_move = 1
    ) tt1
    join (
        select 
            event_day, 
            cust_uc_id,
            aix_fc_pay_amount_1d / 100000 as aix_pay,
            fc_wise_pay_amount_1d / 100000 as fc_pay
        from dws_material_aix_fc_cust_1d 
        where event_day between 20240418 and 20240424
    ) tt2 on tt1.event_day = tt2.event_day
        and tt1.cust_uc_id = tt2.cust_uc_id
    group by
        event_day, 
        is_move
) cust_charge on cnt.event_day = cust_charge.event_day
    and cnt.is_move = cust_charge.is_move) AS SQLV_1013E78S100FS3VBN4JX
WHERE
  (`SQLV_1013E78S100FS3VBN4JX`.`event_day` >= '20240418' AND `SQLV_1013E78S100FS3VBN4JX`.`event_day` <= '20240424')
GROUP BY
  STR_TO_DATE(`SQLV_1013E78S100FS3VBN4JX`.`event_day`, '%Y%m%d'),
  CONVERT(`SQLV_1013E78S100FS3VBN4JX`.`is_move`, CHAR)
ORDER BY
  STR_TO_DATE(`SQLV_1013E78S100FS3VBN4JX`.`event_day`, '%Y%m%d') asc
LIMIT 0, 10000
```

case 5:

```cpp
select 
        cnt.day_cnt as day_cnt,
        cnt.is_move as is_move,
        cust_cnt,
        uc_cnt,
        cust_aix_pay,
        cust_fc_pay,
        uc_aix_pay
from (
    SELECT
        '全部' as is_move,
        count(distinct cust_uc_id) as cust_cnt,
        count(distinct uc_id) as uc_cnt,
        count(distinct event_day) as day_cnt
    from
        dws_material_aix_channel_plan_1d
    where
        event_day >= '20240502' and event_day <= '20240508'
            and channel = 'aix_fc' 
            and is_only_aix = 0 
            and is_uc_has_aix_pay = 1
 
    union all
 
    SELECT
        '搬家' as is_move,
        count(distinct cust_uc_id) as cust_cnt,
        count(distinct uc_id) as uc_cnt,
        count(distinct event_day) as day_cnt
    from
        dws_material_aix_channel_plan_1d
    WHERE
        event_day >= '20240502' and event_day <= '20240508'
            and channel = 'aix_fc' 
            and is_move = 1
            and is_only_aix = 0 
            and is_uc_has_aix_pay = 1
    
    union all
 
    SELECT
        '搬家对齐' as is_move,
        count(distinct cust_uc_id) as cust_cnt,
        count(distinct uc_id) as uc_cnt,
        count(distinct event_day) as day_cnt
    from
        dws_material_aix_channel_plan_1d
    WHERE
        event_day >= '20240502' and event_day <= '20240508'
            and channel = 'aix_fc' 
            and is_move = 1
            and is_only_aix = 0 
            and is_uc_has_aix_pay = 1
            and is_duiqi = 1
) cnt
join (
    select
        uc_charge.is_move as is_move,
        cust_aix_pay,
        cust_fc_pay,
        uc_aix_pay, -- 轻舸账户的轻舸总消费
        uc_fc_pay -- 轻舰账户的凤巢总消费
    from (
        select
            is_move,
            sum(aix_pay) as uc_aix_pay,
            sum(fc_pay) as uc_fc_pay  -- 轻舸账户的凤巢总消费
        from (
            select  -- 搬家对齐
                uc_id,
                '搬家对齐' as is_move
            from dws_material_aix_channel_plan_1d
            where event_day >= '20240502' and event_day <= '20240508' and channel = 'aix_fc' and is_move = 1 and is_duiqi = 1
            group by uc_id -- 先圈轻舸用户
 
            union all
 
            select  -- 搬家全部
                uc_id,
                '搬家' as is_move
            from dws_material_aix_channel_plan_1d
            where event_day >= '20240502' and event_day <= '20240508' and channel = 'aix_fc' and is_move = 1
            group by uc_id  -- 先圈轻舸用户
 
            union all
 
            select  -- 全部
                uc_id,
                '全部' as is_move
            from dws_material_aix_channel_plan_1d
            where event_day >= '20240502' and event_day <= '20240508' and channel = 'aix_fc' 
            group by uc_id  -- 先圈轻舸用户
 
 
        ) t1
        join (
            select
                uc_id,
                sum(if(channel = 'aix_fc', olap_pay_amount_1d, 0)) as aix_pay,
                sum(if(channel != 'aix_fc', olap_pay_amount_1d, 0)) as fc_pay
            from dws_material_aix_channel_plan_1d
            where event_day >= '20240502' and event_day <= '20240508' 
            group by uc_id
        ) t2 on t1.uc_id = t2.uc_id
        group by
            is_move
    ) uc_charge
    join (
        select
            is_move,
            sum(aix_pay) as cust_aix_pay,
            sum(fc_pay) as cust_fc_pay  -- 轻舸账户的凤巢总消费
        from (
            select  -- 搬家对齐
                cust_uc_id,
                '搬家对齐' as is_move
            from dws_material_aix_channel_plan_1d
            where event_day >= '20240502' and event_day <= '20240508' and channel = 'aix_fc' and is_move = 1 and is_duiqi = 1
            group by cust_uc_id  -- 先圈轻舸用户
 
            union all
 
            select  -- 搬家全部
                cust_uc_id,
                '搬家' as is_move
            from dws_material_aix_channel_plan_1d
            where event_day >= '20240502' and event_day <= '20240508' and channel = 'aix_fc' and is_move = 1
            group by cust_uc_id  -- 先圈轻舸用户
 
            union all
 
            select  -- 全部
                cust_uc_id,
                '全部' as is_move
            from dws_material_aix_channel_plan_1d
            where event_day >= '20240502' and event_day <= '20240508' and channel = 'aix_fc' 
            group by cust_uc_id  -- 先圈轻舸用户
 
        ) tt1
        join (
            select
                cust_uc_id,
                sum(if(channel = 'aix_fc', olap_pay_amount_1d, 0)) as aix_pay,
                sum(if(channel != 'aix_fc', olap_pay_amount_1d, 0)) as fc_pay
            from dws_material_aix_channel_plan_1d
            where event_day >= '20240502' and event_day <= '20240508'
            group by cust_uc_id
        ) tt2 on tt1.cust_uc_id = tt2.cust_uc_id
        group by
            is_move
    ) cust_charge on uc_charge.is_move = cust_charge.is_move
) charge on  cnt.is_move = charge.is_move
```

70s（行）->4s

![图片](resources/databoot集群效果_image_007.png)

优化点：

1.  sql带上 /*{"no_index_join":true}*/ 强制走no index join，触发所有join左右两边并发查询/计算

2. agg没有group by的都加上group by 1，使sql走pipeline parallel（通过hash_one代替first算子)

===》所有的访问store都是并行执行

case 6

```cpp
/*{"exec":"no_index_join"}*/ select 
    date_range,  
    event_day,
    day_cnt,
    is_move,
    cust_cnt,
    uc_cnt,
    cust_aix_pay,
    cust_fc_pay,
    uc_aix_pay,
    uc_fc_pay
from (
    select /*{"no_index_join":true}*/
        '当天' as date_range,  -- 当天
        cnt.event_day as event_day,
        cnt.day_cnt as day_cnt,
        cnt.is_move as is_move,
        cust_cnt,
        uc_cnt,
        cust_aix_pay,
        cust_fc_pay,
        uc_aix_pay,
        uc_fc_pay
    from (
        SELECT
            '轻舸全部' as is_move,
            event_day,
            count(distinct cust_uc_id) as cust_cnt,
            count(distinct uc_id) as uc_cnt,
            count(distinct event_day) as day_cnt
        from
            dws_material_aix_channel_plan_1d
        where
            event_day = 20240522
                and channel = 'aix_fc' 
                and is_only_aix = 0 
                and is_uc_has_aix_pay = 1
        group by event_day
    ) cnt
    join (
        select 
            '轻舸全部' as is_move,
            event_day,
            sum(olap_aix_cust_fc_pay_amount_1d) / 100000 as cust_fc_pay,
            sum(olap_aix_uc_fc_pay_amount_1d) / 100000 as uc_fc_pay,
            sum(olap_aix_uc_aix_pay_amount_1d) / 100000 as uc_aix_pay,
            sum(olap_aix_cust_aix_pay_amount_1d) / 100000 as cust_aix_pay
        from 
            dws_material_aix_fc_observation_1d  -- 限制olap的指标都是 is_uc_has_aix_pay = 1
        where 
            event_day = 20240522
                and is_only_aix = -1 
                and is_move = -1 
                and is_duiqi = -1
        group by event_day
    ) charge on cnt.event_day = charge.event_day and cnt.is_move = charge.is_move
 
 
    union all
 
    select /*{"no_index_join":true}*/
        '过去一周' as date_range,  -- 过去一周
        cnt7.event_day as event_day,
        cnt7.day_cnt as day_cnt,
        cnt7.is_move as is_move,
        cust_cnt,
        uc_cnt,
        cust_aix_pay,
        cust_fc_pay,
        uc_aix_pay,
        uc_fc_pay
    from (
        SELECT
            '轻舸全部' as is_move,
            max(event_day) as event_day,
            count(distinct cust_uc_id) as cust_cnt,
            count(distinct uc_id) as uc_cnt,
            count(distinct event_day) as day_cnt
        from
            dws_material_aix_channel_plan_1d
        where
            event_day >= 20240516
            and event_day <= 20240522
                and channel = 'aix_fc' 
                and is_only_aix = 0 
                and is_uc_has_aix_pay = 1
        group by 1
    ) cnt7
    join (
        select 
            '轻舸全部' as is_move,
            max(event_day) as event_day,
            sum(olap_aix_cust_fc_pay_amount_1d) / 100000 as cust_fc_pay,
            sum(olap_aix_uc_fc_pay_amount_1d) / 100000 as uc_fc_pay,
            sum(olap_aix_uc_aix_pay_amount_1d) / 100000 as uc_aix_pay,
            sum(olap_aix_cust_aix_pay_amount_1d) / 100000 as cust_aix_pay
        from 
            dws_material_aix_fc_observation_1d  -- 限制olap的指标都是 is_uc_has_aix_pay = 1
        where 
            event_day >= 20240516
            and event_day <= 20240522
                and is_only_aix = -1 
                and is_move = -1 
                and is_duiqi = -1
        group by 1
    ) charge7 on cnt7.event_day = charge7.event_day and cnt7.is_move = charge7.is_move
 
    union all
 
    select /*{"no_index_join":true}*/
        '过去两周' as date_range,  -- 过去两周
        cnt14.event_day as event_day,
        cnt14.day_cnt as day_cnt,
        cnt14.is_move as is_move,
        cust_cnt,
        uc_cnt,
        cust_aix_pay,
        cust_fc_pay,
        uc_aix_pay,
        uc_fc_pay
    from (
        SELECT
            '轻舸全部' as is_move,
            max(event_day) as event_day,
            count(distinct cust_uc_id) as cust_cnt,
            count(distinct uc_id) as uc_cnt,
            count(distinct event_day) as day_cnt
        from
            dws_material_aix_channel_plan_1d
        where
            event_day >= 20240509
            and event_day <= 20240522
                and channel = 'aix_fc' 
                and is_only_aix = 0 
                and is_uc_has_aix_pay = 1
        group by 1
    ) cnt14
    join (
        select 
            '轻舸全部' as is_move,
            max(event_day) as event_day,
            sum(olap_aix_cust_fc_pay_amount_1d) / 100000 as cust_fc_pay,
            sum(olap_aix_uc_fc_pay_amount_1d) / 100000 as uc_fc_pay,
            sum(olap_aix_uc_aix_pay_amount_1d) / 100000 as uc_aix_pay,
            sum(olap_aix_cust_aix_pay_amount_1d) / 100000 as cust_aix_pay
        from 
            dws_material_aix_fc_observation_1d  -- 限制olap的指标都是 is_uc_has_aix_pay = 1
        where 
            event_day >= 20240509
            and event_day <= 20240522
                and is_only_aix = -1 
                and is_move = -1 
                and is_duiqi = -1
        group by 1
    ) charge14 on cnt14.event_day = charge14.event_day and cnt14.is_move = charge14.is_move
    
    union all
 
 
    select /*{"no_index_join":true}*/
        '过去30天' as date_range,  -- ---- 过去30天
        cnt30.event_day as event_day,
        cnt30.day_cnt as day_cnt,
        cnt30.is_move as is_move,
        cust_cnt,
        uc_cnt,
        cust_aix_pay,
        cust_fc_pay,
        uc_aix_pay,
        uc_fc_pay
    from (
        SELECT
            '轻舸全部' as is_move,
            max(event_day) as event_day,
            count(distinct cust_uc_id) as cust_cnt,
            count(distinct uc_id) as uc_cnt,
            count(distinct event_day) as day_cnt
        from
            dws_material_aix_channel_plan_1d
        where
            event_day >= 20240423
            and event_day <= 20240522
                and channel = 'aix_fc' 
                and is_only_aix = 0 
                and is_uc_has_aix_pay = 1
        group by 1
    ) cnt30
    join (
        select 
            '轻舸全部' as is_move,
            max(event_day) as event_day,
            sum(olap_aix_cust_fc_pay_amount_1d) / 100000 as cust_fc_pay,
            sum(olap_aix_uc_fc_pay_amount_1d) / 100000 as uc_fc_pay,
            sum(olap_aix_uc_aix_pay_amount_1d) / 100000 as uc_aix_pay,
            sum(olap_aix_cust_aix_pay_amount_1d) / 100000 as cust_aix_pay
        from 
            dws_material_aix_fc_observation_1d  -- 限制olap的指标都是 is_uc_has_aix_pay = 1
        where 
            event_day >= 20240423
            and event_day <= 20240522
                and is_only_aix = -1 
                and is_move = -1 
                and is_duiqi = -1
        group by 1
    ) charge30 on cnt30.event_day = charge30.event_day and cnt30.is_move = charge30.is_move
) arpu_union
```

![图片](resources/databoot集群效果_image_008.png)

![图片](resources/databoot集群效果_image_009.png)

33s（走行）-> 4.5s (向量化+noindexjoin）

# 观星盘

```cpp
SELECT `query` AS `query`, SUM(`pv`) AS `pv` FROM `taylor_master`.`dwd_user_entity_query_pv_1d` WHERE `event_day` IN ("20240323", "20240324", "20240325", "20240326", "20240327", "20240328", "20240329", "20240330", "20240331", "20240401", "20240402", "20240403", "20240404", "20240405", "20240406", "20240407", "20240408", "20240409", "20240410", "20240411", "20240412", "20240413", "20240414", "20240415", "20240416") AND `trade_name_1st` IN ("3c") AND `trade_name_2nd` IN ("phone") AND `entity_id` IN (100042660) AND `is_bought_word` IN (0) GROUP BY `query` order by pv desc limit 10
```

行8.6s，列3.63s
