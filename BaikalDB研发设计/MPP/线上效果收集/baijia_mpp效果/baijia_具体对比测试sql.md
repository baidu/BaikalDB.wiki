# baijia 具体对比测试sql

# bj

### sign:4924690892087514712

```sql
SELECT i.nid AS nid
FROM baijia.planinfo p
	JOIN baijia.ideainfo i
	ON p.plan_id = i.plan_id
		AND i.audit_status IN (0)
		AND i.is_del = 0
WHERE start_time >= '2024-11-05 14:59:02.109490'
	AND p.business_flag = 1
    

```

# nj

### sign:15575569436558795647

```sql
SELECT `baijia_olap`.`HourlyBaijiaOrderStats`.`Date` AS FLJ15THWK2V0XI, `baijia`.`userinfo`.`business_flag` AS FLVYQD5OE4O2OV
	, SUM(`baijia_olap`.`HourlyBaijiaOrderStats`.`CpmPay` / 1000 / 100) AS FLMH8DYGJUNZP
FROM `baijia_olap`.`HourlyBaijiaOrderStats`
	INNER JOIN `baijia`.`planinfo`
	ON `baijia_olap`.`HourlyBaijiaOrderStats`.`OrderId` = `baijia`.`planinfo`.`plan_id`
		AND `baijia_olap`.`HourlyBaijiaOrderStats`.`UserId` = `baijia`.`planinfo`.`uc_id`
	INNER JOIN `baijia`.`userinfo` ON `baijia`.`planinfo`.`uc_id` = `baijia`.`userinfo`.`uc_id`
WHERE `baijia_olap`.`HourlyBaijiaOrderStats`.`Date` BETWEEN '2024-11-17' AND '2024-11-25'
	AND CASE 
		WHEN `baijia`.`planinfo`.`target_type` = 1
		AND `baijia`.`planinfo`.`src` = 3 THEN '保量'
		WHEN `baijia`.`planinfo`.`target_type` = 2 THEN '助推'
		WHEN `baijia`.`planinfo`.`target_type` = 3 THEN '短剧'
		WHEN `baijia`.`planinfo`.`target_type` = 1
		AND `baijia`.`planinfo`.`src` != 3
		AND `baijia`.`userinfo`.`user_type` = 2 THEN '售卖商销'
		ELSE '售卖个人'
	END IN ('售卖商销')
	AND (`baijia`.`planinfo`.`src` >= 0
		AND `baijia`.`userinfo`.`business_flag` NOT IN (4))
GROUP BY `baijia_olap`.`HourlyBaijiaOrderStats`.`Date`, `baijia`.`userinfo`.`business_flag`
ORDER BY `baijia_olap`.`HourlyBaijiaOrderStats`.`Date` ASC
LIMIT 0, 10000
```

### sign:14851907506095979184

```sql
SELECT `baijia`.`userinfo`.`business_flag` AS FLVUKBK625J21F, `baijia_olap`.`HourlyBaijiaOrderStats`.`Date` AS FLJGLPUJI2CTHS, SUM(`baijia_olap`.`HourlyBaijiaOrderStats`.`PageViews`) AS FLJGLQ1RT2LQ4K
FROM `baijia_olap`.`HourlyBaijiaOrderStats`
	INNER JOIN `baijia`.`planinfo`
	ON `baijia_olap`.`HourlyBaijiaOrderStats`.`OrderId` = `baijia`.`planinfo`.`plan_id`
		AND `baijia_olap`.`HourlyBaijiaOrderStats`.`UserId` = `baijia`.`planinfo`.`uc_id`
	INNER JOIN `baijia`.`userinfo` ON `baijia`.`planinfo`.`uc_id` = `baijia`.`userinfo`.`uc_id`
WHERE `baijia_olap`.`HourlyBaijiaOrderStats`.`Date` BETWEEN '2024-11-24' AND '2024-11-26'
	AND `baijia_olap`.`HourlyBaijiaOrderStats`.`Hour` < 21
	AND (`baijia`.`userinfo`.`business_flag` = 1
		AND `baijia_olap`.`HourlyBaijiaOrderStats`.`CMatchId` = 1939
		AND `baijia`.`userinfo`.`user_type` = 2)
	AND (`baijia`.`planinfo`.`src` >= 0
		AND `baijia`.`userinfo`.`business_flag` NOT IN (4))
GROUP BY `baijia`.`userinfo`.`business_flag`, `baijia_olap`.`HourlyBaijiaOrderStats`.`Date`
ORDER BY `baijia_olap`.`HourlyBaijiaOrderStats`.`Date` ASC
LIMIT 0, 1000
```

### sign:5557872449818425002

```sql
SELECT `baijia_olap`.`HourlyBaijiaOrderStats`.`Date` AS FLJ15THWK2V0XI, SUM(`baijia_olap`.`HourlyBaijiaOrderStats`.`CpmPay` / 1000 / 100) AS FLJ16D0KS1MHBP
FROM `baijia_olap`.`HourlyBaijiaOrderStats`
	INNER JOIN `baijia`.`planinfo`
	ON `baijia_olap`.`HourlyBaijiaOrderStats`.`OrderId` = `baijia`.`planinfo`.`plan_id`
		AND `baijia_olap`.`HourlyBaijiaOrderStats`.`UserId` = `baijia`.`planinfo`.`uc_id`
	INNER JOIN `baijia`.`userinfo` ON `baijia`.`planinfo`.`uc_id` = `baijia`.`userinfo`.`uc_id`
WHERE `baijia_olap`.`HourlyBaijiaOrderStats`.`Date` BETWEEN '2024-11-19' AND '2024-11-26'
	AND CASE 
		WHEN `baijia`.`planinfo`.`target_type` = 1
		AND `baijia`.`planinfo`.`src` = 3 THEN '保量'
		WHEN `baijia`.`planinfo`.`target_type` = 2 THEN '助推'
		WHEN `baijia`.`planinfo`.`target_type` = 3 THEN '短剧'
		WHEN `baijia`.`planinfo`.`target_type` = 1
		AND `baijia`.`planinfo`.`src` != 3
		AND `baijia`.`userinfo`.`user_type` = 2 THEN '售卖商销'
		ELSE '售卖个人'
	END IN ('售卖商销')
	AND `baijia`.`userinfo`.`business_flag` IN (1)
	AND (`baijia`.`planinfo`.`src` >= 0
		AND `baijia`.`userinfo`.`business_flag` NOT IN (4))
GROUP BY `baijia_olap`.`HourlyBaijiaOrderStats`.`Date`
ORDER BY `baijia_olap`.`HourlyBaijiaOrderStats`.`Date` ASC
LIMIT 0, 10000
```

### sign:6333798742036432503

```sql
SELECT `baijia`.`userinfo`.`business_flag` AS FM0AGBR583593W, `baijia_olap`.`HourlyBaijiaOrderStats`.`Date` AS FLJGLPUJI2CTHS, SUM(`baijia_olap`.`HourlyBaijiaOrderStats`.`PageViews`) AS FLJGLQ1RT2LQ4K
FROM `baijia_olap`.`HourlyBaijiaOrderStats`
	INNER JOIN `baijia`.`planinfo`
	ON `baijia_olap`.`HourlyBaijiaOrderStats`.`OrderId` = `baijia`.`planinfo`.`plan_id`
		AND `baijia_olap`.`HourlyBaijiaOrderStats`.`UserId` = `baijia`.`planinfo`.`uc_id`
	INNER JOIN `baijia`.`userinfo` ON `baijia`.`planinfo`.`uc_id` = `baijia`.`userinfo`.`uc_id`
WHERE `baijia_olap`.`HourlyBaijiaOrderStats`.`Date` BETWEEN '2024-11-24' AND '2024-11-26'
	AND (`baijia`.`userinfo`.`business_flag` = 1
		AND `baijia_olap`.`HourlyBaijiaOrderStats`.`CMatchId` = 2130
		AND `baijia`.`userinfo`.`user_type` = 2
		AND `baijia_olap`.`HourlyBaijiaOrderStats`.`Hour` <= 18)
	AND (`baijia`.`planinfo`.`src` >= 0
		AND `baijia`.`userinfo`.`business_flag` NOT IN (4))
GROUP BY `baijia`.`userinfo`.`business_flag`, `baijia_olap`.`HourlyBaijiaOrderStats`.`Date`
ORDER BY `baijia_olap`.`HourlyBaijiaOrderStats`.`Date` ASC
LIMIT 0, 1000
```

### sign:2888314681822425121

```sql
SELECT `baijia_olap`.`HourlyBaijiaOrderStats`.`Date` AS FLJ15THWK2V0XI, `baijia_olap`.`HourlyBaijiaOrderStats`.`CMatchId` AS FLX4C2OCG1VEL8
	, SUM(`baijia_olap`.`HourlyBaijiaOrderStats`.`CpmPay` / 1000 / 100) AS FLJ16D0KS1MHBP
FROM `baijia_olap`.`HourlyBaijiaOrderStats`
	INNER JOIN `baijia`.`planinfo`
	ON `baijia_olap`.`HourlyBaijiaOrderStats`.`OrderId` = `baijia`.`planinfo`.`plan_id`
		AND `baijia_olap`.`HourlyBaijiaOrderStats`.`UserId` = `baijia`.`planinfo`.`uc_id`
	INNER JOIN `baijia`.`userinfo` ON `baijia`.`planinfo`.`uc_id` = `baijia`.`userinfo`.`uc_id`
WHERE `baijia_olap`.`HourlyBaijiaOrderStats`.`Date` BETWEEN '2024-11-17' AND '2024-11-25'
	AND CASE 
		WHEN `baijia`.`planinfo`.`target_type` = 1
		AND `baijia`.`planinfo`.`src` = 3 THEN '保量'
		WHEN `baijia`.`planinfo`.`target_type` = 2 THEN '助推'
		WHEN `baijia`.`planinfo`.`target_type` = 3 THEN '短剧'
		WHEN `baijia`.`planinfo`.`target_type` = 1
		AND `baijia`.`planinfo`.`src` != 3
		AND `baijia`.`userinfo`.`user_type` = 2 THEN '售卖商销'
		ELSE '售卖个人'
	END IN ('售卖商销')
	AND (`baijia`.`planinfo`.`src` >= 0
		AND `baijia`.`userinfo`.`business_flag` NOT IN (4))
GROUP BY `baijia_olap`.`HourlyBaijiaOrderStats`.`Date`, `baijia_olap`.`HourlyBaijiaOrderStats`.`CMatchId`
ORDER BY `baijia_olap`.`HourlyBaijiaOrderStats`.`Date` ASC
LIMIT 0, 10000
```

### sign:17320028651565259646

```sql
SELECT
  case when `SQLV_1013E725IVRCNP99WPZX`.`nid_type` = 0 then 'TUWEN'
  when `SQLV_1013E725IVRCNP99WPZX`.`nid_type` = 1 then 'SHIPIN'
  when `SQLV_1013E725IVRCNP99WPZX`.`nid_type` = 2 then 'XIAOSHIPIN'
  when `SQLV_1013E725IVRCNP99WPZX`.`nid_type` = 3 then 'ZHIBO'
  when `SQLV_1013E725IVRCNP99WPZX`.`nid_type` = 4 THEN 'DONGTAI'
  else 'UNKNOWN' end AS FLONPESAM3Z5QG,
  `baijia_olap`.`HourlyBaijiaOrderStats`.`Date` AS FLONPF06A3HW5B,
  SUM(`baijia_olap`.`HourlyBaijiaOrderStats`.`PageViews`) AS FLONPG6XC1LK4D,
  SUM(`baijia_olap`.`HourlyBaijiaOrderStats`.`PClicks`) AS FLONPG873157U9,
  SUM(`baijia_olap`.`HourlyBaijiaOrderStats`.`CpmPay`/1000/100) AS FLONPGDDV3ZI8B,
  SUM(if(`baijia_olap`.`HourlyBaijiaOrderStats`.`CMatchId`!=1938, `baijia_olap`.`HourlyBaijiaOrderStats`.`PClicks`, 0)) / SUM(if(`baijia_olap`.`HourlyBaijiaOrderStats`.`CMatchId`!=1938, `baijia_olap`.`HourlyBaijiaOrderStats`.`PageViews`, 0)) AS FLONPGJHM1O3UN,
  SUM(`baijia_olap`.`HourlyBaijiaOrderStats`.`CpmPay`)/SUM(`baijia_olap`.`HourlyBaijiaOrderStats`.`PageViews`)/100 AS FLPGF6K7F49Y2S,
  SUM(`baijia_olap`.`HourlyBaijiaOrderStats`.`CpmPay`)/SUM(`baijia_olap`.`HourlyBaijiaOrderStats`.`PClicks`)/100/1000 AS FLQQGXN4B59XSM
FROM
  `baijia_olap`.`HourlyBaijiaOrderStats`
  INNER JOIN `baijia`.`planinfo` ON `baijia_olap`.`HourlyBaijiaOrderStats`.`OrderId` = `baijia`.`planinfo`.`plan_id` AND `baijia_olap`.`HourlyBaijiaOrderStats`.`UserId` = `baijia`.`planinfo`.`uc_id`
  LEFT JOIN (SELECT uc_id, plan_id, max(idea_id) idea_id, MAX(nid) nid, max(nid_type) nid_type
FROM baijia.ideainfo
WHERE
  1=1
GROUP BY uc_id, plan_id) AS SQLV_1013E725IVRCNP99WPZX ON `baijia`.`planinfo`.`plan_id` = `SQLV_1013E725IVRCNP99WPZX`.`plan_id` AND `baijia`.`planinfo`.`uc_id` = `SQLV_1013E725IVRCNP99WPZX`.`uc_id`
  INNER JOIN `baijia`.`userinfo` ON `baijia`.`planinfo`.`uc_id` = `baijia`.`userinfo`.`uc_id`
WHERE
  `baijia_olap`.`HourlyBaijiaOrderStats`.`Date` BETWEEN '2024-11-19' AND '2024-11-27'
  AND case when `baijia`.`planinfo`.`target_type` = 1 AND `baijia`.`planinfo`.`src` = 3 then '保量'
when `baijia`.`planinfo`.`target_type` = 2 then '助推'
when `baijia`.`planinfo`.`target_type` = 3 then '短剧'
when `baijia`.`planinfo`.`target_type` = 1 and `baijia`.`planinfo`.`src` != 3 and `baijia`.`userinfo`.`user_type` = 2 THEN '售卖商销'
ELSE '售卖个人' end IN ('售卖商销')
  AND (`baijia`.`planinfo`.`src` >= 0 AND `baijia`.`userinfo`.`business_flag` NOT IN (4))
GROUP BY
  case when `SQLV_1013E725IVRCNP99WPZX`.`nid_type` = 0 then 'TUWEN'
  when `SQLV_1013E725IVRCNP99WPZX`.`nid_type` = 1 then 'SHIPIN'
  when `SQLV_1013E725IVRCNP99WPZX`.`nid_type` = 2 then 'XIAOSHIPIN'
  when `SQLV_1013E725IVRCNP99WPZX`.`nid_type` = 3 then 'ZHIBO'
  when `SQLV_1013E725IVRCNP99WPZX`.`nid_type` = 4 THEN 'DONGTAI'
  else 'UNKNOWN' end,
  `baijia_olap`.`HourlyBaijiaOrderStats`.`Date`
ORDER BY
  `baijia_olap`.`HourlyBaijiaOrderStats`.`Date` asc
LIMIT 0, 10000
```

# nj02

### sign:18310079157906708476

```sql
SELECT
  t1.audit_reason,
  t1.display_reason,
  -- 区间预算 : sum(创意预算 * (订单在区间内时长/订单总时长))
  SUM(IF(t.audit_reason=t1.audit_reason and t.display_reason=t1.display_reason, t.idea_budget * (plan_range_duration/plan_duration), 0))/100 range_budget,
  SUM(IF(t.audit_reason=t1.audit_reason and t.display_reason=t1.display_reason, t.idea_budget * (plan_range_duration/plan_duration), 0))
    / SUM(t.idea_budget * (plan_range_duration/plan_duration)) * 100 range_budget_ratio,
  -- 区间消耗 : sum(创意区间消耗)
  SUM(IF(t.audit_reason=t1.audit_reason and t.display_reason=t1.display_reason, t.idea_range_paysum, 0))/100 range_paysum,
  SUM(IF(t.audit_reason=t1.audit_reason and t.display_reason=t1.display_reason, t.idea_range_paysum, 0))
    / SUM(t.idea_range_paysum) * 100 range_paysum_ratio,
  -- 订单量
  COUNT(DISTINCT(IF(t.audit_reason=t1.audit_reason and t.display_reason=t1.display_reason, t.plan_id, NULL))) plan_count,
  COUNT(DISTINCT(IF(t.audit_reason=t1.audit_reason and t.display_reason=t1.display_reason, t.plan_id, NULL)))
    / COUNT(DISTINCT(t.plan_id)) * 100 plan_count_ratio,
  -- 内容量
  COUNT(DISTINCT(IF(t.audit_reason=t1.audit_reason and t.display_reason=t1.display_reason, t.nid, NULL))) nid_count,
  COUNT(DISTINCT(IF(t.audit_reason=t1.audit_reason and t.display_reason=t1.display_reason, t.nid, NULL)))
    / COUNT(DISTINCT(t.nid)) * 100 nid_count_ratio
FROM
(
  -- 这个大SQL查出所有分创意数据，看板内所有SQL复用这个基础查询，外层SELECT进一步统计出各图表所需数据
  SELECT
    -- 基本信息
    i.idea_id,
    u.uc_id,
    u.user_id,
    u.user_name,
    u.company,
    n.uc_origin_name,
    IF(r.rate is not null, r.rate, 1) rate,
    p.plan_id,
    p.bid_type,
    p.bid,
    i.nid,
    i.nid_type,
    m.app_id,
    m.author,
    m.landing_url,
    m.title,
    -- 定向
    p.target_crowd_ids,
    -- 订单状态
    p.stop_type,
    CASE
      WHEN p.stop_type = 0 THEN '投放中'
      WHEN p.stop_type = 1 THEN '预算撞线停止'
      WHEN p.stop_type = 2 THEN '到达结束时间停止'
      WHEN p.stop_type = 3 THEN '手动操作停止'
      WHEN p.stop_type = 5 THEN '异常中止'
      ELSE '其他'
    END plan_status,
    -- 异常原因
    if(i.audit_status=2, i.audit_reason, -1) audit_reason,
    if(i.audit_status=2, i.display_reason, '') display_reason,
    -- 创意预算
    p.idea_budget,
    -- 订单总时长（秒）
    UNIX_TIMESTAMP(p.end_time) - UNIX_TIMESTAMP(p.start_time) plan_duration,
    -- 订单在区间内时长（秒）
    CASE
      WHEN UNIX_TIMESTAMP(p.end_time) < UNIX_TIMESTAMP(TIMESTAMP('2024-11-25', '00:00:00')) THEN 0
      WHEN UNIX_TIMESTAMP(p.start_time) > UNIX_TIMESTAMP(TIMESTAMP('2024-11-25', '23:59:59')) THEN 0
      ELSE LEAST(UNIX_TIMESTAMP(p.end_time), UNIX_TIMESTAMP(TIMESTAMP('2024-11-25', '23:59:59')))
        - GREATEST(UNIX_TIMESTAMP(p.start_time), UNIX_TIMESTAMP(TIMESTAMP('2024-11-25', '00:00:00'))) + 1
    END plan_range_duration,
    -- 订单在区间内截止到当前的时长，用于计算时序消耗率
    CASE
      WHEN UNIX_TIMESTAMP(NOW()) < UNIX_TIMESTAMP(TIMESTAMP('2024-11-25', '00:00:00')) THEN 0
      WHEN UNIX_TIMESTAMP(NOW()) < UNIX_TIMESTAMP(p.start_time) THEN 0
      WHEN UNIX_TIMESTAMP(p.end_time) < UNIX_TIMESTAMP(TIMESTAMP('2024-11-25', '00:00:00'))
        OR UNIX_TIMESTAMP(TIMESTAMP('2024-11-25', '23:59:59')) < UNIX_TIMESTAMP(p.start_time) THEN 0
      ELSE LEAST(UNIX_TIMESTAMP(p.end_time), UNIX_TIMESTAMP(TIMESTAMP('2024-11-25', '23:59:59')), UNIX_TIMESTAMP(NOW()))
        - GREATEST(UNIX_TIMESTAMP(p.start_time), UNIX_TIMESTAMP(TIMESTAMP('2024-11-25', '00:00:00'))) + 1
    END plan_range_current_duration,
    -- 创意在区间内展点消
    IF(scp.showsum is not null, scp.showsum, 0) idea_range_showsum,
    IF(scp.clicksum is not null, scp.clicksum, 0) idea_range_clicksum,
    IF(scp.paysum is not null, scp.paysum, 0) idea_range_paysum,
    IF(scp.showsum_noclick is not null, scp.showsum_noclick, 0) idea_range_showsum_noclick,
    IF(scp.paysum_noclick is not null, scp.paysum_noclick, 0) idea_range_paysum_noclick,
    -- 二跳展现，用于排除掉之后算ctr、acp
    IF(scp.showsum_noclick is not null, scp.showsum_noclick, 0) idea_range_showsum_noclick,
    -- 视频有效播放
    IF(nr.video_effect_play is not null, nr.video_effect_play, 0) video_effect_play,
    -- 内容发布时间
    m.public_time,
    -- 订单时间
    p.start_time,
    p.end_time,
    -- 下单时内容已发布时长（秒）
    UNIX_TIMESTAMP(p.start_time)-m.public_time publish_seconds,
    -- 下单时是否是发布7天以内
    IF(UNIX_TIMESTAMP(p.start_time)-m.public_time < 86400*7, 1, 0) publish_in7days,
    -- 固定值虚拟字段，用于和其他数据进行笛卡尔积join。baikaldb join不支持不写on，只能写一个假的on。
    1 v
  FROM
  (
    -- 订单粒度，预算区间内订单，join ideainfo是用于计算分订单素材数、创意预算（订单内多素材平均预算）
    SELECT
      p0.plan_id,
      p0.uc_id,
      p0.start_time,
      p0.end_time,
      p0.budget plan_budget,
      p0.budget/p0.sub_idea idea_budget,
      p0.sub_idea nid_count,
      p0.stop_type,
      p0.target_crowd_ids,
      p0.bid_type,
      p0.bid
    FROM
    (
      SELECT
        plan_id, uc_id, start_time, end_time, budget, stop_type, target_crowd_ids, bid_type, bid, sub_idea
      FROM baijia.planinfo
      WHERE uc_id in(SELECT uc_id FROM userinfo WHERE 1=1 AND pay_src=2 AND 1=1 AND 1=1)
      -- 业务类型
      AND business_flag IN (1)
      -- 预算区间
      and end_time>=TIMESTAMP('2024-11-25', '00:00:00')
      and start_time<=TIMESTAMP('2024-11-25', '23:59:59')
      -- 是否排除异常终止订单
      and stop_type in ('0','1','2','3','5')
      -- 订单ID过滤条件
      and 1=1
      -- 订单ID联动查询
      and 1=1
      -- 自动下单
      and 1=1
    ) p0
  ) p
  inner join
  (
    -- idea粒度
    SELECT
      idea_id, plan_id, nid, audit_status, audit_reason, display_reason, nid_type
    FROM baijia.ideainfo
    WHERE uc_id IN(
      SELECT DISTINCT uc_id
      FROM baijia.planinfo
      WHERE uc_id IN(SELECT uc_id FROM userinfo WHERE 1=1 AND pay_src=2 AND 1=1 AND 1=1)
      AND business_flag IN (1)
      AND end_time>=TIMESTAMP('2024-11-25', '00:00:00')
      AND start_time<=TIMESTAMP('2024-11-25', '23:59:59')
      -- 订单ID过滤条件
      and 1=1
    )
    AND create_time>=TIMESTAMP('2024-11-05', '00:00:00')
    AND create_time<=TIMESTAMP('2024-11-25', '23:59:59')
    -- 订单ID过滤条件
    and 1=1
    -- 素材类型
    AND nid_type IN (0,1,2,3,4)
    -- 异常原因联动查询
    and 1=1
    -- 异常明细原因联动查询
    and 1=1
  ) i on p.plan_id=i.plan_id
  inner join
  (
    -- material，素材信息
    SELECT
      nid, public_time, landing_url, title, app_id, author
    FROM baijia.material
    WHERE nid in(
      SELECT DISTINCT nid
      FROM baijia.ideainfo
      WHERE uc_id IN(
        SELECT DISTINCT uc_id
        FROM baijia.planinfo
        WHERE uc_id IN(SELECT uc_id FROM userinfo WHERE 1=1 AND pay_src=2 AND 1=1 AND 1=1)
        AND business_flag IN (1)
        AND end_time>=TIMESTAMP('2024-11-25', '00:00:00')
        AND start_time<=TIMESTAMP('2024-11-25', '23:59:59')
        -- 订单ID过滤条件
        and 1=1
      )
      AND create_time>=TIMESTAMP('2024-11-05', '00:00:00')
      AND create_time<=TIMESTAMP('2024-11-25', '23:59:59')
    )
  ) m on i.nid=m.nid
  inner join
  (
    -- userinfo，账号信息
    SELECT
      uc_id, company, user_id, user_name
    FROM baijia.userinfo
    WHERE pay_src=2
    -- uc_id条件查询
    AND 1=1
    -- 公司名称条件查询
    and 1=1
    -- 公司名称联动查询
    and 1=1
  ) u on p.uc_id=u.uc_id
  left outer join
  (
    -- NMN账号信息
    SELECT
      distinct uc_company_name, uc_origin_name
    FROM baijia.nmn_spu_info
  ) n on u.company=n.uc_company_name
  left outer join
  (
    -- 现金比例，从settle_report找每个账号最后一个订单的计收比例
    WITH max_planids AS(
      SELECT uc_id, max(plan_id) plan_id
      FROM settle_report
      WHERE uc_id IN(
        SELECT DISTINCT uc_id
        FROM baijia.planinfo
        WHERE uc_id IN(SELECT uc_id FROM userinfo WHERE 1=1 AND pay_src=2 AND 1=1 AND 1=1)
        AND end_time>=TIMESTAMP('2024-11-25', '00:00:00')
        AND start_time<=TIMESTAMP('2024-11-25', '23:59:59')
        -- 订单ID过滤条件
        and 1=1
      )
      GROUP BY uc_id
    )
    SELECT uc_id, plan_id, rate
    FROM baijia.settle_report
    WHERE plan_id in(select plan_id from max_planids)
    GROUP BY uc_id, plan_id
  ) r on p.uc_id=r.uc_id
  left outer join
  (
    -- olap，预算区间内展点消数据
    WITH scp_p AS(
      SELECT uc_id, plan_id
      FROM baijia.planinfo
      WHERE uc_id IN(SELECT uc_id FROM userinfo WHERE 1=1 AND pay_src=2 AND 1=1 AND 1=1)
      AND business_flag IN (1)
      AND end_time>=TIMESTAMP('2024-11-25', '00:00:00')
      AND start_time<=TIMESTAMP('2024-11-25', '23:59:59')
      -- 订单ID过滤条件
      and 1=1
    )
    SELECT
      OrderId, IdeaId,
      sum(CpmPay)/1000 paysum, sum(PageViews) showsum, sum(PClicks) clicksum,
      sum(if(CMatchId=1938, CpmPay, 0))/1000 paysum_noclick,
      sum(if(CMatchId=1938, PageViews, 0)) showsum_noclick
    FROM baijia_olap.HourlyBaijiaOrderStats
    WHERE UserId IN(select distinct uc_id from scp_p)
    AND OrderId IN(select plan_id from scp_p)
    and `Date` between '2024-11-25' and '2024-11-25'
    group by OrderId, IdeaId
  ) scp on p.plan_id=scp.OrderId and i.idea_id=scp.IdeaId
  left outer join
  (
    -- 视频有效播放
    SELECT
      plan_id, nid,
      sum(video_effect_play) video_effect_play
    FROM baijia.plan_nid_report_V2
    WHERE `date` between '2024-11-25' and '2024-11-25'
    AND dsp_id=5000
    GROUP BY plan_id, nid
  ) nr on p.plan_id=nr.plan_id and i.nid=nr.nid
) t
inner join
-- 和所有audit_reason和display_reason做笛卡尔积join，然后group by两个reason，这样每个group内都包含所有创意的数据，最上面select条件里按需统计
(
  SELECT
    distinct i1.audit_reason, i1.display_reason, 1 v
  FROM
  (
    SELECT
      plan_id, uc_id, start_time, end_time, budget, stop_type
    from baijia.planinfo
    WHERE uc_id in(SELECT uc_id FROM userinfo WHERE pay_src=2 AND 1=1 AND 1=1)
    -- 业务类型
    AND business_flag IN (1)
    -- 预算区间
    and end_time>=TIMESTAMP('2024-11-25', '00:00:00')
    and start_time<=TIMESTAMP('2024-11-25', '23:59:59')
    -- 是否排除异常终止订单
    and stop_type in ('0','1','2','3','5')
    -- 订单ID联动查询
    and 1=1
  ) p1
  inner join
  (
    SELECT
      plan_id, audit_reason, display_reason
    FROM baijia.ideainfo
    WHERE uc_id IN(
      SELECT DISTINCT uc_id
      FROM baijia.planinfo
      WHERE uc_id IN(SELECT uc_id FROM userinfo WHERE pay_src=2 AND 1=1 AND 1=1)
      AND business_flag IN (1)
      AND end_time>=TIMESTAMP('2024-11-25', '00:00:00')
      AND start_time<=TIMESTAMP('2024-11-25', '23:59:59')
    )
    AND create_time>=TIMESTAMP('2024-11-05', '00:00:00')
    AND create_time<=TIMESTAMP('2024-11-25', '23:59:59')
    -- 素材类型
    AND nid_type IN (0,1,2,3,4)
    and audit_reason is not null
    group by plan_id
  ) i1 on p1.plan_id=i1.plan_id
  inner join
  (
    SELECT
      uc_id, company
    FROM baijia.userinfo
    WHERE pay_src=2
    -- 公司名称条件查询
    and 1=1
    -- 公司名称联动查询
    and 1=1
  ) u1 on p1.uc_id=u1.uc_id
) t1 on t.v=t1.v
group by t1.audit_reason, t1.display_reason
```

### sign:296079598385263001

```sql
SELECT
 t.company,
 t.uc_origin_name,
 -- 区间预算 : sum(创意预算 * (订单在区间内时长/订单总时长))
 SUM(t.idea_budget * (plan_range_duration/plan_duration))/100 range_budget,
 -- 区间消耗 : sum(创意区间消耗)
 SUM(t.idea_range_paysum)/100 range_paysum,
 -- 区间消耗率：sum(创意区间消耗)/sum(区间预算)
 SUM(t.idea_range_paysum) / SUM(t.idea_budget * (plan_range_duration/plan_duration)) * 100 range_pay_progress,
 -- 区间时序消耗率：sum(创意区间消耗)/sum(创意预算*(订单在区间内当前时长/订单总时长))
 SUM(t.idea_range_paysum) / SUM(t.idea_budget * (plan_range_current_duration/plan_duration)) * 100 range_time_pay_progress,
 -- 7天内发布的内容量、占比、预算占比
 count(distinct IF(t.publish_in7days=1, nid, null)) publish_in7days_nid_count,
 count(distinct IF(t.publish_in7days=1, nid, null)) / count(distinct t.nid) * 100 publish_in7days_nid_ratio,
 SUM(IF(t.publish_in7days=1, t.idea_budget * (plan_range_duration/plan_duration), 0))
 / SUM(t.idea_budget * (plan_range_duration/plan_duration))
 * 100 publish_in7days_nid_budget_ratio,
 -- 平均区间订单预算：区间预算/订单量
 SUM(t.idea_budget * (plan_range_duration/plan_duration))/count(distinct t.plan_id)/100 avg_plan_budget,
 -- 平均区间内容预算：区间预算/内容量
 SUM(t.idea_budget * (plan_range_duration/plan_duration))/count(distinct t.nid)/100 avg_nid_budget,
 -- 平均订单时长（预算加权）:sum(订单时长*创意区间预算)/sum(创意区间预算)
 SUM(t.plan_duration * (t.idea_budget * (plan_range_duration/plan_duration))) / SUM(t.idea_budget * (plan_range_duration/plan_duration)) / 3600 avg_plan_duration_hour,
 -- 平均内容发布时长（预算加权）：sum(发布时长*创意区间预算)/sum(创意区间预算)
 SUM(t.publish_seconds * (t.idea_budget * (plan_range_duration/plan_duration))) / SUM(t.idea_budget * (plan_range_duration/plan_duration)) / 86400 avg_publish_days,
 -- 订单量
 count(distinct t.plan_id) plan_count,
 -- 内容量
 count(distinct t.nid) nid_count,
 -- 曝光、点击、ctr、acp、cpm
 SUM(t.idea_range_showsum) showsum,
 SUM(t.idea_range_clicksum) clicksum,
 SUM(t.idea_range_clicksum)/SUM(idea_range_showsum-idea_range_showsum_noclick) * 100 ctr,
 SUM(t.idea_range_paysum-idea_range_paysum_noclick)/100/SUM(idea_range_clicksum) acp,
 SUM(t.idea_range_paysum)/100/SUM(idea_range_showsum)*1000 cpm,
 ---- 图文
 -- 区间预算 : sum(创意预算 * (订单在区间内时长/订单总时长))
 SUM(IF(t.nid_type in(0), t.idea_budget * (plan_range_duration/plan_duration), 0))/100 range_budget_news,
 -- 区间消耗 : sum(创意区间消耗)
 SUM(IF(t.nid_type in(0), t.idea_range_paysum, 0))/100 range_paysum_news,
 -- 区间消耗率：sum(创意区间消耗)/sum(区间预算)
 SUM(IF(t.nid_type in(0), t.idea_range_paysum, 0)) / SUM(IF(t.nid_type in(0), t.idea_budget * (plan_range_duration/plan_duration), 0)) * 100 range_pay_progress_news,
 -- 区间时序消耗率：sum(创意区间消耗)/sum(创意预算*(订单在区间内当前时长/订单总时长))
 SUM(IF(t.nid_type in(0), t.idea_range_paysum, 0)) / SUM(IF(t.nid_type in(0), t.idea_budget * (plan_range_current_duration/plan_duration), 0)) * 100 range_time_pay_progress_news,
 -- 订单量
 count(distinct(IF(t.nid_type in(0), t.plan_id, null))) plan_count_news,
 -- 内容量
 count(distinct(IF(t.nid_type in(0), t.nid, null))) nid_count_news,
 -- 曝光、点击、ctr、acp、cpm
 SUM(IF(t.nid_type in(0), t.idea_range_showsum, 0)) showsum_news,
 SUM(IF(t.nid_type in(0), t.idea_range_clicksum, 0)) clicksum_news,
 SUM(IF(t.nid_type in(0), t.idea_range_clicksum, 0))/SUM(IF(t.nid_type in(0), idea_range_showsum-idea_range_showsum_noclick, 0)) * 100 ctr_news,
 SUM(IF(t.nid_type in(0), t.idea_range_paysum-idea_range_paysum_noclick, 0))/100/SUM(IF(t.nid_type in(0), idea_range_clicksum, 0)) acp_news,
 SUM(IF(t.nid_type in(0), t.idea_range_paysum, 0))/100/SUM(IF(t.nid_type in(0), idea_range_showsum, 0))*1000 cpm_news,
 ---- 视频
 -- 区间预算 : sum(创意预算 * (订单在区间内时长/订单总时长))
 SUM(IF(t.nid_type in(1,2), t.idea_budget * (plan_range_duration/plan_duration), 0))/100 range_budget_video,
 -- 区间消耗 : sum(创意区间消耗)
 SUM(IF(t.nid_type in(1,2), t.idea_range_paysum, 0))/100 range_paysum_video,
 -- 区间消耗率：sum(创意区间消耗)/sum(区间预算)
 SUM(IF(t.nid_type in(1,2), t.idea_range_paysum, 0)) / SUM(IF(t.nid_type in(1,2), t.idea_budget * (plan_range_duration/plan_duration), 0)) * 100 range_pay_progress_video,
 -- 区间时序消耗率：sum(创意区间消耗)/sum(创意预算*(订单在区间内当前时长/订单总时长))
 SUM(IF(t.nid_type in(1,2), t.idea_range_paysum, 0)) / SUM(IF(t.nid_type in(1,2), t.idea_budget * (plan_range_current_duration/plan_duration), 0)) * 100 range_time_pay_progress_video,
 -- 订单量
 count(distinct(IF(t.nid_type in(1,2), t.plan_id, null))) plan_count_video,
 -- 内容量
 count(distinct(IF(t.nid_type in(1,2), t.nid, null))) nid_count_video,
 -- 曝光、点击、ctr、acp、cpm
 -- SUM(IF(t.nid_type in(1,2), t.idea_range_showsum, 0)) showsum_video,
 -- SUM(IF(t.nid_type in(1,2), t.idea_range_clicksum, 0)) clicksum_video,
 SUM(IF(t.nid_type in(1,2), t.idea_range_clicksum+idea_range_showsum_noclick, 0)) playsum_video,
 SUM(IF(t.nid_type in(1,2), t.video_effect_play, 0)) effect_play_video,
 -- SUM(IF(t.nid_type in(1,2), t.idea_range_clicksum, 0))/SUM(IF(t.nid_type in(1,2), idea_range_showsum-idea_range_showsum_noclick, 0)) * 100 ctr_video,
 -- SUM(IF(t.nid_type in(1,2), t.idea_range_paysum-idea_range_paysum_noclick, 0))/100/SUM(IF(t.nid_type in(1,2), idea_range_clicksum, 0)) acp_video,
 SUM(IF(t.nid_type in(1,2), t.idea_range_paysum, 0))/100/SUM(IF(t.nid_type in(1,2), idea_range_showsum, 0))*1000 cpm_video,
 ---- 直播
 -- 区间预算 : sum(创意预算 * (订单在区间内时长/订单总时长))
 SUM(IF(t.nid_type in(3), t.idea_budget * (plan_range_duration/plan_duration), 0))/100 range_budget_live,
 -- 区间消耗 : sum(创意区间消耗)
 SUM(IF(t.nid_type in(3), t.idea_range_paysum, 0))/100 range_paysum_live,
 -- 区间消耗率：sum(创意区间消耗)/sum(区间预算)
 SUM(IF(t.nid_type in(3), t.idea_range_paysum, 0)) / SUM(IF(t.nid_type in(3), t.idea_budget * (plan_range_duration/plan_duration), 0)) * 100 range_pay_progress_live,
 -- 区间时序消耗率：sum(创意区间消耗)/sum(创意预算*(订单在区间内当前时长/订单总时长))
 SUM(IF(t.nid_type in(3), t.idea_range_paysum, 0)) / SUM(IF(t.nid_type in(3), t.idea_budget * (plan_range_current_duration/plan_duration), 0)) * 100 range_time_pay_progress_live,
 -- 订单量
 count(distinct(IF(t.nid_type in(3), t.plan_id, null))) plan_count_live,
 -- 内容量
 count(distinct(IF(t.nid_type in(3), t.nid, null))) nid_count_live,
 -- 曝光、点击、ctr、acp、cpm
 -- SUM(IF(t.nid_type in(3), t.idea_range_showsum, 0)) showsum_live,
 -- SUM(IF(t.nid_type in(3), t.idea_range_clicksum, 0)) clicksum_live,
 SUM(IF(t.nid_type in(3), t.idea_range_clicksum+idea_range_showsum_noclick, 0)) playsum_live,
 -- SUM(IF(t.nid_type in(3), t.idea_range_clicksum, 0))/SUM(IF(t.nid_type in(3), idea_range_showsum-idea_range_showsum_noclick, 0)) * 100 ctr_live,
 -- SUM(IF(t.nid_type in(3), t.idea_range_paysum-idea_range_paysum_noclick, 0))/100/SUM(IF(t.nid_type in(3), idea_range_clicksum, 0)) acp_live,
 SUM(IF(t.nid_type in(3), t.idea_range_paysum, 0))/100/SUM(IF(t.nid_type in(3), idea_range_showsum, 0))*1000 cpm_live,
 ---- 动态
 -- 区间预算 : sum(创意预算 * (订单在区间内时长/订单总时长))
 SUM(IF(t.nid_type in(4), t.idea_budget * (plan_range_duration/plan_duration), 0))/100 range_budget_dongtai,
 -- 区间消耗 : sum(创意区间消耗)
 SUM(IF(t.nid_type in(4), t.idea_range_paysum, 0))/100 range_paysum_dongtai,
 -- 区间消耗率：sum(创意区间消耗)/sum(区间预算)
 SUM(IF(t.nid_type in(4), t.idea_range_paysum, 0)) / SUM(IF(t.nid_type in(4), t.idea_budget * (plan_range_duration/plan_duration), 0)) * 100 range_pay_progress_dongtai,
 -- 区间时序消耗率：sum(创意区间消耗)/sum(创意预算*(订单在区间内当前时长/订单总时长))
 SUM(IF(t.nid_type in(4), t.idea_range_paysum, 0)) / SUM(IF(t.nid_type in(4), t.idea_budget * (plan_range_current_duration/plan_duration), 0)) * 100 range_time_pay_progress_dongtai,
 -- 订单量
 count(distinct(IF(t.nid_type in(4), t.plan_id, null))) plan_count_dongtai,
 -- 内容量
 count(distinct(IF(t.nid_type in(4), t.nid, null))) nid_count_dongtai,
 -- 曝光、点击、ctr、acp、cpm
 SUM(IF(t.nid_type in(4), t.idea_range_showsum, 0)) showsum_dongtai,
 SUM(IF(t.nid_type in(4), t.idea_range_clicksum, 0)) clicksum_dongtai,
 SUM(IF(t.nid_type in(4), t.idea_range_clicksum, 0))/SUM(IF(t.nid_type in(4), idea_range_showsum-idea_range_showsum_noclick, 0)) * 100 ctr_dongtai,
 SUM(IF(t.nid_type in(4), t.idea_range_paysum-idea_range_paysum_noclick, 0))/100/SUM(IF(t.nid_type in(4), idea_range_clicksum, 0)) acp_dongtai,
 SUM(IF(t.nid_type in(4), t.idea_range_paysum, 0))/100/SUM(IF(t.nid_type in(4), idea_range_showsum, 0))*1000 cpm_dongtai
 FROM
 (
 -- 这个大SQL查出所有分创意数据，看板内所有SQL复用这个基础查询，外层SELECT进一步统计出各图表所需数据
 SELECT
 -- 基本信息
 i.idea_id,
 u.uc_id,
 u.user_id,
 u.user_name,
 u.company,
 n.uc_origin_name,
 IF(r.rate is not null, r.rate, 1) rate,
 p.plan_id,
 p.bid_type,
 p.bid,
 i.nid,
 i.nid_type,
 m.app_id,
 m.author,
 m.landing_url,
 m.title,
 -- 定向
 p.target_crowd_ids,
 -- 订单状态
 p.stop_type,
 CASE
 WHEN p.stop_type = 0 THEN '投放中'
 WHEN p.stop_type = 1 THEN '预算撞线停止'
 WHEN p.stop_type = 2 THEN '到达结束时间停止'
 WHEN p.stop_type = 3 THEN '手动操作停止'
 WHEN p.stop_type = 5 THEN '异常中止'
 ELSE '其他'
 END plan_status,
 -- 异常原因
 if(i.audit_status=2, i.audit_reason, -1) audit_reason,
 if(i.audit_status=2, i.display_reason, '') display_reason,
 -- 创意预算
 p.idea_budget,
 -- 订单总时长（秒）
 UNIX_TIMESTAMP(p.end_time) - UNIX_TIMESTAMP(p.start_time) plan_duration,
 -- 订单在区间内时长（秒）
 CASE
 WHEN UNIX_TIMESTAMP(p.end_time) < UNIX_TIMESTAMP(TIMESTAMP('2024-11-05', '00:00:00')) THEN 0
 WHEN UNIX_TIMESTAMP(p.start_time) > UNIX_TIMESTAMP(TIMESTAMP('2024-11-05', '23:59:59')) THEN 0
 ELSE LEAST(UNIX_TIMESTAMP(p.end_time), UNIX_TIMESTAMP(TIMESTAMP('2024-11-05', '23:59:59')))
 - GREATEST(UNIX_TIMESTAMP(p.start_time), UNIX_TIMESTAMP(TIMESTAMP('2024-11-05', '00:00:00'))) + 1
 END plan_range_duration,
 -- 订单在区间内截止到当前的时长，用于计算时序消耗率
 CASE
 WHEN UNIX_TIMESTAMP(NOW()) < UNIX_TIMESTAMP(TIMESTAMP('2024-11-05', '00:00:00')) THEN 0
 WHEN UNIX_TIMESTAMP(NOW()) < UNIX_TIMESTAMP(p.start_time) THEN 0
 WHEN UNIX_TIMESTAMP(p.end_time) < UNIX_TIMESTAMP(TIMESTAMP('2024-11-05', '00:00:00'))
 OR UNIX_TIMESTAMP(TIMESTAMP('2024-11-05', '23:59:59')) < UNIX_TIMESTAMP(p.start_time) THEN 0
 ELSE LEAST(UNIX_TIMESTAMP(p.end_time), UNIX_TIMESTAMP(TIMESTAMP('2024-11-05', '23:59:59')), UNIX_TIMESTAMP(NOW()))
 - GREATEST(UNIX_TIMESTAMP(p.start_time), UNIX_TIMESTAMP(TIMESTAMP('2024-11-05', '00:00:00'))) + 1
 END plan_range_current_duration,
 -- 创意在区间内展点消
 IF(scp.showsum is not null, scp.showsum, 0) idea_range_showsum,
 IF(scp.clicksum is not null, scp.clicksum, 0) idea_range_clicksum,
 IF(scp.paysum is not null, scp.paysum, 0) idea_range_paysum,
 IF(scp.showsum_noclick is not null, scp.showsum_noclick, 0) idea_range_showsum_noclick,
 IF(scp.paysum_noclick is not null, scp.paysum_noclick, 0) idea_range_paysum_noclick,
 -- 二跳展现，用于排除掉之后算ctr、acp
 IF(scp.showsum_noclick is not null, scp.showsum_noclick, 0) idea_range_showsum_noclick,
 -- 视频有效播放
 IF(nr.video_effect_play is not null, nr.video_effect_play, 0) video_effect_play,
 -- 内容发布时间
 m.public_time,
 -- 订单时间
 p.start_time,
 p.end_time,
 -- 下单时内容已发布时长（秒）
 UNIX_TIMESTAMP(p.start_time)-m.public_time publish_seconds,
 -- 下单时是否是发布7天以内
 IF(UNIX_TIMESTAMP(p.start_time)-m.public_time < 86400*7, 1, 0) publish_in7days,
 -- 固定值虚拟字段，用于和其他数据进行笛卡尔积join。baikaldb join不支持不写on，只能写一个假的on。
 1 v
 FROM
 (
 -- 订单粒度，预算区间内订单，join ideainfo是用于计算分订单素材数、创意预算（订单内多素材平均预算）
 SELECT
 p0.plan_id,
 p0.uc_id,
 p0.start_time,
 p0.end_time,
 p0.budget plan_budget,
 p0.budget/p0.sub_idea idea_budget,
 p0.sub_idea nid_count,
 p0.stop_type,
 p0.target_crowd_ids,
 p0.bid_type,
 p0.bid
 FROM
 (
 SELECT
 plan_id, uc_id, start_time, end_time, budget, stop_type, target_crowd_ids, bid_type, bid, sub_idea
 FROM baijia.planinfo
 WHERE uc_id in(SELECT uc_id FROM userinfo WHERE 1=1 AND pay_src=2 AND 1=1 AND 1=1)  -- in子查询，1th
 -- 业务类型
 AND business_flag IN (1,0,2)
 -- 预算区间
 and end_time>=TIMESTAMP('2024-11-05', '00:00:00')
 and start_time<=TIMESTAMP('2024-11-05', '23:59:59')
 -- 是否排除异常终止订单
 and stop_type in ('0','1','2','3','5')
 -- 订单ID过滤条件
 and 1=1
 -- 订单ID联动查询
 and 1=1
 -- 自动下单
 and 1=1
 ) p0
 ) p
 inner join
 (
 -- idea粒度
 SELECT
 idea_id, plan_id, nid, audit_status, audit_reason, display_reason, nid_type
 FROM baijia.ideainfo
 WHERE uc_id IN(  -- in子查询，2th
 SELECT DISTINCT uc_id
 FROM baijia.planinfo
 WHERE uc_id IN(SELECT uc_id FROM userinfo WHERE 1=1 AND pay_src=2 AND 1=1 AND 1=1)  -- in子查询，3th
 AND business_flag IN (1,0,2)
 AND end_time>=TIMESTAMP('2024-11-05', '00:00:00')
 AND start_time<=TIMESTAMP('2024-11-05', '23:59:59')
 -- 订单ID过滤条件
 and 1=1
 )
 AND create_time>=TIMESTAMP('2024-10-16', '00:00:00')
 AND create_time<=TIMESTAMP('2024-11-05', '23:59:59')
 -- 订单ID过滤条件
 and 1=1
 -- 素材类型
 AND nid_type IN (0,1,2,3,4)
 -- 异常原因联动查询
 and 1=1
 -- 异常明细原因联动查询
 and 1=1
 ) i on p.plan_id=i.plan_id
 inner join
 (
 -- material，素材信息
 SELECT
 nid, public_time, landing_url, title, app_id, author
 FROM baijia.material
 WHERE nid in(  -- in子查询，4th
 SELECT DISTINCT nid
 FROM baijia.ideainfo
 WHERE uc_id IN(
 SELECT DISTINCT uc_id
 FROM baijia.planinfo
 WHERE uc_id IN(SELECT uc_id FROM userinfo WHERE 1=1 AND pay_src=2 AND 1=1 AND 1=1)  -- in子查询，5th
 AND business_flag IN (1,0,2)
 AND end_time>=TIMESTAMP('2024-11-05', '00:00:00')
 AND start_time<=TIMESTAMP('2024-11-05', '23:59:59')
 -- 订单ID过滤条件
 and 1=1
 )
 AND create_time>=TIMESTAMP('2024-10-16', '00:00:00')
 AND create_time<=TIMESTAMP('2024-11-05', '23:59:59')
 )
 ) m on i.nid=m.nid
 inner join
 (
 -- userinfo，账号信息
 SELECT
 uc_id, company, user_id, user_name
 FROM baijia.userinfo
 WHERE pay_src=2
 -- uc_id条件查询
 AND 1=1
 -- 公司名称条件查询
 and 1=1
 -- 公司名称联动查询
 and 1=1
 ) u on p.uc_id=u.uc_id
 left outer join
 (
 -- NMN账号信息
 SELECT
 distinct uc_company_name, uc_origin_name
 FROM baijia.nmn_spu_info
 ) n on u.company=n.uc_company_name
 left outer join
 (
 -- 现金比例，从settle_report找每个账号最后一个订单的计收比例
 WITH max_planids AS(
 SELECT uc_id, max(plan_id) plan_id
 FROM settle_report
 WHERE uc_id IN(   -- in子查询，6th
 SELECT DISTINCT uc_id
 FROM baijia.planinfo
 WHERE uc_id IN(SELECT uc_id FROM userinfo WHERE 1=1 AND pay_src=2 AND 1=1 AND 1=1)  -- in子查询，7th
 AND end_time>=TIMESTAMP('2024-11-05', '00:00:00')
 AND start_time<=TIMESTAMP('2024-11-05', '23:59:59')
 -- 订单ID过滤条件
 and 1=1
 )
 GROUP BY uc_id
 )
 SELECT uc_id, plan_id, rate
 FROM baijia.settle_report
 WHERE plan_id in(select plan_id from max_planids)  -- in子查询，8th
 GROUP BY uc_id, plan_id
 ) r on p.uc_id=r.uc_id
 left outer join
 (
 -- olap，预算区间内展点消数据
 WITH scp_p AS(
 SELECT uc_id, plan_id
 FROM baijia.planinfo
 WHERE uc_id IN(SELECT uc_id FROM userinfo WHERE 1=1 AND pay_src=2 AND 1=1 AND 1=1)  -- in子查询，9th
 AND business_flag IN (1,0,2)
 AND end_time>=TIMESTAMP('2024-11-05', '00:00:00')
 AND start_time<=TIMESTAMP('2024-11-05', '23:59:59')
 -- 订单ID过滤条件
 and 1=1
 )
 SELECT
 OrderId, IdeaId,
 sum(CpmPay)/1000 paysum, sum(PageViews) showsum, sum(PClicks) clicksum,
 sum(if(CMatchId=1938, CpmPay, 0))/1000 paysum_noclick,
 sum(if(CMatchId=1938, PageViews, 0)) showsum_noclick
 FROM baijia_olap.HourlyBaijiaOrderStats
 WHERE UserId IN(select distinct uc_id from scp_p)  -- in子查询，10th
 AND OrderId IN(select plan_id from scp_p)          -- in子查询，11th
 and `Date` between '2024-11-05' and '2024-11-05'
 group by OrderId, IdeaId
 ) scp on p.plan_id=scp.OrderId and i.idea_id=scp.IdeaId
 left outer join
 (
 -- 视频有效播放
 SELECT
 plan_id, nid,
 sum(video_effect_play) video_effect_play
 FROM baijia.plan_nid_report_V2
 WHERE `date` between '2024-11-05' and '2024-11-05'
 AND dsp_id=5000
 GROUP BY plan_id, nid
 ) nr on p.plan_id=nr.plan_id and i.nid=nr.nid
 ) t
 group by t.company limit 0, 5000
```

### sign:18133982392470882243

```sql
SELECT
 t.company,
 t.uc_origin_name,
 -- 区间预算 : sum(创意预算 * (订单在区间内时长/订单总时长))
 SUM(t.idea_budget * (plan_range_duration/plan_duration))/100 range_budget,
 -- 区间消耗 : sum(创意区间消耗)
 SUM(t.idea_range_paysum)/100 range_paysum,
 -- 区间消耗率：sum(创意区间消耗)/sum(区间预算)
 SUM(t.idea_range_paysum) / SUM(t.idea_budget * (plan_range_duration/plan_duration)) * 100 range_pay_progress,
 -- 区间时序消耗率：sum(创意区间消耗)/sum(创意预算*(订单在区间内当前时长/订单总时长))
 SUM(t.idea_range_paysum) / SUM(t.idea_budget * (plan_range_current_duration/plan_duration)) * 100 range_time_pay_progress,
 -- 7天内发布的内容量、占比、预算占比
 count(distinct IF(t.publish_in7days=1, nid, null)) publish_in7days_nid_count,
 count(distinct IF(t.publish_in7days=1, nid, null)) / count(distinct t.nid) * 100 publish_in7days_nid_ratio,
 SUM(IF(t.publish_in7days=1, t.idea_budget * (plan_range_duration/plan_duration), 0))
 / SUM(t.idea_budget * (plan_range_duration/plan_duration))
 * 100 publish_in7days_nid_budget_ratio,
 -- 平均区间订单预算：区间预算/订单量
 SUM(t.idea_budget * (plan_range_duration/plan_duration))/count(distinct t.plan_id)/100 avg_plan_budget,
 -- 平均区间内容预算：区间预算/内容量
 SUM(t.idea_budget * (plan_range_duration/plan_duration))/count(distinct t.nid)/100 avg_nid_budget,
 -- 平均订单时长（预算加权）:sum(订单时长*创意区间预算)/sum(创意区间预算)
 SUM(t.plan_duration * (t.idea_budget * (plan_range_duration/plan_duration))) / SUM(t.idea_budget * (plan_range_duration/plan_duration)) / 3600 avg_plan_duration_hour,
 -- 平均内容发布时长（预算加权）：sum(发布时长*创意区间预算)/sum(创意区间预算)
 SUM(t.publish_seconds * (t.idea_budget * (plan_range_duration/plan_duration))) / SUM(t.idea_budget * (plan_range_duration/plan_duration)) / 86400 avg_publish_days,
 -- 订单量
 count(distinct t.plan_id) plan_count,
 -- 内容量
 count(distinct t.nid) nid_count,
 -- 曝光、点击、ctr、acp、cpm
 SUM(t.idea_range_showsum) showsum,
 SUM(t.idea_range_clicksum) clicksum,
 SUM(t.idea_range_clicksum)/SUM(idea_range_showsum-idea_range_showsum_noclick) * 100 ctr,
 SUM(t.idea_range_paysum-idea_range_paysum_noclick)/100/SUM(idea_range_clicksum) acp,
 SUM(t.idea_range_paysum)/100/SUM(idea_range_showsum)*1000 cpm,
 ---- 图文
 -- 区间预算 : sum(创意预算 * (订单在区间内时长/订单总时长))
 SUM(IF(t.nid_type in(0), t.idea_budget * (plan_range_duration/plan_duration), 0))/100 range_budget_news,
 -- 区间消耗 : sum(创意区间消耗)
 SUM(IF(t.nid_type in(0), t.idea_range_paysum, 0))/100 range_paysum_news,
 -- 区间消耗率：sum(创意区间消耗)/sum(区间预算)
 SUM(IF(t.nid_type in(0), t.idea_range_paysum, 0)) / SUM(IF(t.nid_type in(0), t.idea_budget * (plan_range_duration/plan_duration), 0)) * 100 range_pay_progress_news,
 -- 区间时序消耗率：sum(创意区间消耗)/sum(创意预算*(订单在区间内当前时长/订单总时长))
 SUM(IF(t.nid_type in(0), t.idea_range_paysum, 0)) / SUM(IF(t.nid_type in(0), t.idea_budget * (plan_range_current_duration/plan_duration), 0)) * 100 range_time_pay_progress_news,
 -- 订单量
 count(distinct(IF(t.nid_type in(0), t.plan_id, null))) plan_count_news,
 -- 内容量
 count(distinct(IF(t.nid_type in(0), t.nid, null))) nid_count_news,
 -- 曝光、点击、ctr、acp、cpm
 SUM(IF(t.nid_type in(0), t.idea_range_showsum, 0)) showsum_news,
 SUM(IF(t.nid_type in(0), t.idea_range_clicksum, 0)) clicksum_news,
 SUM(IF(t.nid_type in(0), t.idea_range_clicksum, 0))/SUM(IF(t.nid_type in(0), idea_range_showsum-idea_range_showsum_noclick, 0)) * 100 ctr_news,
 SUM(IF(t.nid_type in(0), t.idea_range_paysum-idea_range_paysum_noclick, 0))/100/SUM(IF(t.nid_type in(0), idea_range_clicksum, 0)) acp_news,
 SUM(IF(t.nid_type in(0), t.idea_range_paysum, 0))/100/SUM(IF(t.nid_type in(0), idea_range_showsum, 0))*1000 cpm_news,
 ---- 视频
 -- 区间预算 : sum(创意预算 * (订单在区间内时长/订单总时长))
 SUM(IF(t.nid_type in(1,2), t.idea_budget * (plan_range_duration/plan_duration), 0))/100 range_budget_video,
 -- 区间消耗 : sum(创意区间消耗)
 SUM(IF(t.nid_type in(1,2), t.idea_range_paysum, 0))/100 range_paysum_video,
 -- 区间消耗率：sum(创意区间消耗)/sum(区间预算)
 SUM(IF(t.nid_type in(1,2), t.idea_range_paysum, 0)) / SUM(IF(t.nid_type in(1,2), t.idea_budget * (plan_range_duration/plan_duration), 0)) * 100 range_pay_progress_video,
 -- 区间时序消耗率：sum(创意区间消耗)/sum(创意预算*(订单在区间内当前时长/订单总时长))
 SUM(IF(t.nid_type in(1,2), t.idea_range_paysum, 0)) / SUM(IF(t.nid_type in(1,2), t.idea_budget * (plan_range_current_duration/plan_duration), 0)) * 100 range_time_pay_progress_video,
 -- 订单量
 count(distinct(IF(t.nid_type in(1,2), t.plan_id, null))) plan_count_video,
 -- 内容量
 count(distinct(IF(t.nid_type in(1,2), t.nid, null))) nid_count_video,
 -- 曝光、点击、ctr、acp、cpm
 -- SUM(IF(t.nid_type in(1,2), t.idea_range_showsum, 0)) showsum_video,
 -- SUM(IF(t.nid_type in(1,2), t.idea_range_clicksum, 0)) clicksum_video,
 SUM(IF(t.nid_type in(1,2), t.idea_range_clicksum+idea_range_showsum_noclick, 0)) playsum_video,
 SUM(IF(t.nid_type in(1,2), t.video_effect_play, 0)) effect_play_video,
 -- SUM(IF(t.nid_type in(1,2), t.idea_range_clicksum, 0))/SUM(IF(t.nid_type in(1,2), idea_range_showsum-idea_range_showsum_noclick, 0)) * 100 ctr_video,
 -- SUM(IF(t.nid_type in(1,2), t.idea_range_paysum-idea_range_paysum_noclick, 0))/100/SUM(IF(t.nid_type in(1,2), idea_range_clicksum, 0)) acp_video,
 SUM(IF(t.nid_type in(1,2), t.idea_range_paysum, 0))/100/SUM(IF(t.nid_type in(1,2), idea_range_showsum, 0))*1000 cpm_video,
 ---- 直播
 -- 区间预算 : sum(创意预算 * (订单在区间内时长/订单总时长))
 SUM(IF(t.nid_type in(3), t.idea_budget * (plan_range_duration/plan_duration), 0))/100 range_budget_live,
 -- 区间消耗 : sum(创意区间消耗)
 SUM(IF(t.nid_type in(3), t.idea_range_paysum, 0))/100 range_paysum_live,
 -- 区间消耗率：sum(创意区间消耗)/sum(区间预算)
 SUM(IF(t.nid_type in(3), t.idea_range_paysum, 0)) / SUM(IF(t.nid_type in(3), t.idea_budget * (plan_range_duration/plan_duration), 0)) * 100 range_pay_progress_live,
 -- 区间时序消耗率：sum(创意区间消耗)/sum(创意预算*(订单在区间内当前时长/订单总时长))
 SUM(IF(t.nid_type in(3), t.idea_range_paysum, 0)) / SUM(IF(t.nid_type in(3), t.idea_budget * (plan_range_current_duration/plan_duration), 0)) * 100 range_time_pay_progress_live,
 -- 订单量
 count(distinct(IF(t.nid_type in(3), t.plan_id, null))) plan_count_live,
 -- 内容量
 count(distinct(IF(t.nid_type in(3), t.nid, null))) nid_count_live,
 -- 曝光、点击、ctr、acp、cpm
 -- SUM(IF(t.nid_type in(3), t.idea_range_showsum, 0)) showsum_live,
 -- SUM(IF(t.nid_type in(3), t.idea_range_clicksum, 0)) clicksum_live,
 SUM(IF(t.nid_type in(3), t.idea_range_clicksum+idea_range_showsum_noclick, 0)) playsum_live,
 -- SUM(IF(t.nid_type in(3), t.idea_range_clicksum, 0))/SUM(IF(t.nid_type in(3), idea_range_showsum-idea_range_showsum_noclick, 0)) * 100 ctr_live,
 -- SUM(IF(t.nid_type in(3), t.idea_range_paysum-idea_range_paysum_noclick, 0))/100/SUM(IF(t.nid_type in(3), idea_range_clicksum, 0)) acp_live,
 SUM(IF(t.nid_type in(3), t.idea_range_paysum, 0))/100/SUM(IF(t.nid_type in(3), idea_range_showsum, 0))*1000 cpm_live,
 ---- 动态
 -- 区间预算 : sum(创意预算 * (订单在区间内时长/订单总时长))
 SUM(IF(t.nid_type in(4), t.idea_budget * (plan_range_duration/plan_duration), 0))/100 range_budget_dongtai,
 -- 区间消耗 : sum(创意区间消耗)
 SUM(IF(t.nid_type in(4), t.idea_range_paysum, 0))/100 range_paysum_dongtai,
 -- 区间消耗率：sum(创意区间消耗)/sum(区间预算)
 SUM(IF(t.nid_type in(4), t.idea_range_paysum, 0)) / SUM(IF(t.nid_type in(4), t.idea_budget * (plan_range_duration/plan_duration), 0)) * 100 range_pay_progress_dongtai,
 -- 区间时序消耗率：sum(创意区间消耗)/sum(创意预算*(订单在区间内当前时长/订单总时长))
 SUM(IF(t.nid_type in(4), t.idea_range_paysum, 0)) / SUM(IF(t.nid_type in(4), t.idea_budget * (plan_range_current_duration/plan_duration), 0)) * 100 range_time_pay_progress_dongtai,
 -- 订单量
 count(distinct(IF(t.nid_type in(4), t.plan_id, null))) plan_count_dongtai,
 -- 内容量
 count(distinct(IF(t.nid_type in(4), t.nid, null))) nid_count_dongtai,
 -- 曝光、点击、ctr、acp、cpm
 SUM(IF(t.nid_type in(4), t.idea_range_showsum, 0)) showsum_dongtai,
 SUM(IF(t.nid_type in(4), t.idea_range_clicksum, 0)) clicksum_dongtai,
 SUM(IF(t.nid_type in(4), t.idea_range_clicksum, 0))/SUM(IF(t.nid_type in(4), idea_range_showsum-idea_range_showsum_noclick, 0)) * 100 ctr_dongtai,
 SUM(IF(t.nid_type in(4), t.idea_range_paysum-idea_range_paysum_noclick, 0))/100/SUM(IF(t.nid_type in(4), idea_range_clicksum, 0)) acp_dongtai,
 SUM(IF(t.nid_type in(4), t.idea_range_paysum, 0))/100/SUM(IF(t.nid_type in(4), idea_range_showsum, 0))*1000 cpm_dongtai
 FROM
 (
 -- 这个大SQL查出所有分创意数据，看板内所有SQL复用这个基础查询，外层SELECT进一步统计出各图表所需数据
 SELECT
 -- 基本信息
 i.idea_id,
 u.uc_id,
 u.user_id,
 u.user_name,
 u.company,
 n.uc_origin_name,
 IF(r.rate is not null, r.rate, 1) rate,
 p.plan_id,
 p.bid_type,
 p.bid,
 i.nid,
 i.nid_type,
 m.app_id,
 m.author,
 m.landing_url,
 m.title,
 -- 定向
 p.target_crowd_ids,
 -- 订单状态
 p.stop_type,
 CASE
 WHEN p.stop_type = 0 THEN '投放中'
 WHEN p.stop_type = 1 THEN '预算撞线停止'
 WHEN p.stop_type = 2 THEN '到达结束时间停止'
 WHEN p.stop_type = 3 THEN '手动操作停止'
 WHEN p.stop_type = 5 THEN '异常中止'
 ELSE '其他'
 END plan_status,
 -- 异常原因
 if(i.audit_status=2, i.audit_reason, -1) audit_reason,
 if(i.audit_status=2, i.display_reason, '') display_reason,
 -- 创意预算
 p.idea_budget,
 -- 订单总时长（秒）
 UNIX_TIMESTAMP(p.end_time) - UNIX_TIMESTAMP(p.start_time) plan_duration,
 -- 订单在区间内时长（秒）
 CASE
 WHEN UNIX_TIMESTAMP(p.end_time) < UNIX_TIMESTAMP(TIMESTAMP('2024-09-06', '00:00:00')) THEN 0
 WHEN UNIX_TIMESTAMP(p.start_time) > UNIX_TIMESTAMP(TIMESTAMP('2024-09-06', '23:59:59')) THEN 0
 ELSE LEAST(UNIX_TIMESTAMP(p.end_time), UNIX_TIMESTAMP(TIMESTAMP('2024-09-06', '23:59:59')))
 - GREATEST(UNIX_TIMESTAMP(p.start_time), UNIX_TIMESTAMP(TIMESTAMP('2024-09-06', '00:00:00'))) + 1
 END plan_range_duration,
 -- 订单在区间内截止到当前的时长，用于计算时序消耗率
 CASE
 WHEN UNIX_TIMESTAMP(NOW()) < UNIX_TIMESTAMP(TIMESTAMP('2024-09-06', '00:00:00')) THEN 0
 WHEN UNIX_TIMESTAMP(NOW()) < UNIX_TIMESTAMP(p.start_time) THEN 0
 WHEN UNIX_TIMESTAMP(p.end_time) < UNIX_TIMESTAMP(TIMESTAMP('2024-09-06', '00:00:00'))
 OR UNIX_TIMESTAMP(TIMESTAMP('2024-09-06', '23:59:59')) < UNIX_TIMESTAMP(p.start_time) THEN 0
 ELSE LEAST(UNIX_TIMESTAMP(p.end_time), UNIX_TIMESTAMP(TIMESTAMP('2024-09-06', '23:59:59')), UNIX_TIMESTAMP(NOW()))
 - GREATEST(UNIX_TIMESTAMP(p.start_time), UNIX_TIMESTAMP(TIMESTAMP('2024-09-06', '00:00:00'))) + 1
 END plan_range_current_duration,
 -- 创意在区间内展点消
 IF(scp.showsum is not null, scp.showsum, 0) idea_range_showsum,
 IF(scp.clicksum is not null, scp.clicksum, 0) idea_range_clicksum,
 IF(scp.paysum is not null, scp.paysum, 0) idea_range_paysum,
 IF(scp.showsum_noclick is not null, scp.showsum_noclick, 0) idea_range_showsum_noclick,
 IF(scp.paysum_noclick is not null, scp.paysum_noclick, 0) idea_range_paysum_noclick,
 -- 二跳展现，用于排除掉之后算ctr、acp
 IF(scp.showsum_noclick is not null, scp.showsum_noclick, 0) idea_range_showsum_noclick,
 -- 视频有效播放
 IF(nr.video_effect_play is not null, nr.video_effect_play, 0) video_effect_play,
 -- 内容发布时间
 m.public_time,
 -- 订单时间
 p.start_time,
 p.end_time,
 -- 下单时内容已发布时长（秒）
 UNIX_TIMESTAMP(p.start_time)-m.public_time publish_seconds,
 -- 下单时是否是发布7天以内
 IF(UNIX_TIMESTAMP(p.start_time)-m.public_time < 86400*7, 1, 0) publish_in7days,
 -- 固定值虚拟字段，用于和其他数据进行笛卡尔积join。baikaldb join不支持不写on，只能写一个假的on。
 1 v
 FROM
 (
 -- 订单粒度，预算区间内订单，join ideainfo是用于计算分订单素材数、创意预算（订单内多素材平均预算）
 SELECT
 p0.plan_id,
 p0.uc_id,
 p0.start_time,
 p0.end_time,
 p0.budget plan_budget,
 p0.budget/p0.sub_idea idea_budget,
 p0.sub_idea nid_count,
 p0.stop_type,
 p0.target_crowd_ids,
 p0.bid_type,
 p0.bid
 FROM
 (
 SELECT
 plan_id, uc_id, start_time, end_time, budget, stop_type, target_crowd_ids, bid_type, bid, sub_idea
 FROM baijia.planinfo
 WHERE uc_id in(SELECT uc_id FROM userinfo WHERE 1=1 AND pay_src=2 AND 1=1 AND 1=1)
 -- 业务类型
 AND business_flag IN (1)
 -- 预算区间
 and end_time>=TIMESTAMP('2024-09-06', '00:00:00')
 and start_time<=TIMESTAMP('2024-09-06', '23:59:59')
 -- 是否排除异常终止订单
 and stop_type in ('0','1','2','3','5')
 -- 订单ID过滤条件
 and 1=1
 -- 订单ID联动查询
 and 1=1
 -- 自动下单
 and 1=1
 ) p0
 ) p
 inner join
 (
 -- idea粒度
 SELECT
 idea_id, plan_id, nid, audit_status, audit_reason, display_reason, nid_type
 FROM baijia.ideainfo
 WHERE uc_id IN(
 SELECT DISTINCT uc_id
 FROM baijia.planinfo
 WHERE uc_id IN(SELECT uc_id FROM userinfo WHERE 1=1 AND pay_src=2 AND 1=1 AND 1=1)
 AND business_flag IN (1)
 AND end_time>=TIMESTAMP('2024-09-06', '00:00:00')
 AND start_time<=TIMESTAMP('2024-09-06', '23:59:59')
 -- 订单ID过滤条件
 and 1=1
 )
 AND create_time>=TIMESTAMP('2024-08-17', '00:00:00')
 AND create_time<=TIMESTAMP('2024-09-06', '23:59:59')
 -- 订单ID过滤条件
 and 1=1
 -- 素材类型
 AND nid_type IN (0,1,2,3,4)
 -- 异常原因联动查询
 and 1=1
 -- 异常明细原因联动查询
 and 1=1
 ) i on p.plan_id=i.plan_id
 inner join
 (
 -- material，素材信息
 SELECT
 nid, public_time, landing_url, title, app_id, author
 FROM baijia.material
 WHERE nid in(
 SELECT DISTINCT nid
 FROM baijia.ideainfo
 WHERE uc_id IN(
 SELECT DISTINCT uc_id
 FROM baijia.planinfo
 WHERE uc_id IN(SELECT uc_id FROM userinfo WHERE 1=1 AND pay_src=2 AND 1=1 AND 1=1)
 AND business_flag IN (1)
 AND end_time>=TIMESTAMP('2024-09-06', '00:00:00')
 AND start_time<=TIMESTAMP('2024-09-06', '23:59:59')
 -- 订单ID过滤条件
 and 1=1
 )
 AND create_time>=TIMESTAMP('2024-08-17', '00:00:00')
 AND create_time<=TIMESTAMP('2024-09-06', '23:59:59')
 )
 ) m on i.nid=m.nid
 inner join
 (
 -- userinfo，账号信息
 SELECT
 uc_id, company, user_id, user_name
 FROM baijia.userinfo
 WHERE pay_src=2
 -- uc_id条件查询
 AND 1=1
 -- 公司名称条件查询
 and 1=1
 -- 公司名称联动查询
 and 1=1
 ) u on p.uc_id=u.uc_id
 left outer join
 (
 -- NMN账号信息
 SELECT
 distinct uc_company_name, uc_origin_name
 FROM baijia.nmn_spu_info
 ) n on u.company=n.uc_company_name
 left outer join
 (
 -- 现金比例，从settle_report找每个账号最后一个订单的计收比例
 WITH max_planids AS(
 SELECT uc_id, max(plan_id) plan_id
 FROM settle_report
 WHERE uc_id IN(
 SELECT DISTINCT uc_id
 FROM baijia.planinfo
 WHERE uc_id IN(SELECT uc_id FROM userinfo WHERE 1=1 AND pay_src=2 AND 1=1 AND 1=1)
 AND end_time>=TIMESTAMP('2024-09-06', '00:00:00')
 AND start_time<=TIMESTAMP('2024-09-06', '23:59:59')
 -- 订单ID过滤条件
 and 1=1
 )
 GROUP BY uc_id
 )
 SELECT uc_id, plan_id, rate
 FROM baijia.settle_report
 WHERE plan_id in(select plan_id from max_planids)
 GROUP BY uc_id, plan_id
 ) r on p.uc_id=r.uc_id
 left outer join
 (
 -- olap，预算区间内展点消数据
 WITH scp_p AS(
 SELECT uc_id, plan_id
 FROM baijia.planinfo
 WHERE uc_id IN(SELECT uc_id FROM userinfo WHERE 1=1 AND pay_src=2 AND 1=1 AND 1=1)
 AND business_flag IN (1)
 AND end_time>=TIMESTAMP('2024-09-06', '00:00:00')
 AND start_time<=TIMESTAMP('2024-09-06', '23:59:59')
 -- 订单ID过滤条件
 and 1=1
 )
 SELECT
 OrderId, IdeaId,
 sum(CpmPay)/1000 paysum, sum(PageViews) showsum, sum(PClicks) clicksum,
 sum(if(CMatchId=1938, CpmPay, 0))/1000 paysum_noclick,
 sum(if(CMatchId=1938, PageViews, 0)) showsum_noclick
 FROM baijia_olap.HourlyBaijiaOrderStats
 WHERE UserId IN(select distinct uc_id from scp_p)
 AND OrderId IN(select plan_id from scp_p)
 and `Date` between '2024-09-06' and '2024-09-06'
 group by OrderId, IdeaId
 ) scp on p.plan_id=scp.OrderId and i.idea_id=scp.IdeaId
 left outer join
 (
 -- 视频有效播放
 SELECT
 plan_id, nid,
 sum(video_effect_play) video_effect_play
 FROM baijia.plan_nid_report_V2
 WHERE `date` between '2024-09-06' and '2024-09-06'
 AND dsp_id=5000
 GROUP BY plan_id, nid
 ) nr on p.plan_id=nr.plan_id and i.nid=nr.nid
 ) t
 group by t.company limit 0, 5000
```

### sign:7510559781812723185

```sql
SELECT
 t1.plan_status,
 -- 区间预算 : sum(创意预算 * (订单在区间内时长/订单总时长))
 SUM(IF(t.plan_status=t1.plan_status, t.idea_budget * (plan_range_duration/plan_duration) ,0))/100 range_budget,
 SUM(IF(t.plan_status=t1.plan_status, t.idea_budget * (plan_range_duration/plan_duration), 0))
 / SUM(t.idea_budget * (plan_range_duration/plan_duration)) * 100 range_budget_ratio,
 -- 区间消耗 : sum(创意区间消耗)
 SUM(IF(t.plan_status=t1.plan_status, t.idea_range_paysum, 0))/100 range_paysum,
 SUM(IF(t.plan_status=t1.plan_status, t.idea_range_paysum, 0))
 / SUM(t.idea_range_paysum) * 100 range_paysum_ratio,
 -- 订单量
 COUNT(DISTINCT(IF(t.plan_status=t1.plan_status, t.plan_id, NULL))) plan_count,
 COUNT(DISTINCT(IF(t.plan_status=t1.plan_status, t.plan_id, NULL)))
 / COUNT(DISTINCT(t.plan_id)) * 100 plan_count_ratio,
 -- 内容量
 COUNT(DISTINCT(IF(t.plan_status=t1.plan_status, t.nid, NULL))) nid_count,
 COUNT(DISTINCT(IF(t.plan_status=t1.plan_status, t.nid, NULL)))
 / COUNT(DISTINCT(t.nid)) * 100 nid_count_ratio
 FROM
 (
 -- 这个大SQL查出所有分创意数据，看板内所有SQL复用这个基础查询，外层SELECT进一步统计出各图表所需数据
 SELECT
 -- 基本信息
 i.idea_id,
 u.uc_id,
 u.user_id,
 u.user_name,
 u.company,
 n.uc_origin_name,
 IF(r.rate is not null, r.rate, 1) rate,
 p.plan_id,
 p.bid_type,
 p.bid,
 i.nid,
 i.nid_type,
 m.app_id,
 m.author,
 m.landing_url,
 m.title,
 -- 定向
 p.target_crowd_ids,
 -- 订单状态
 p.stop_type,
 CASE
 WHEN p.stop_type = 0 THEN '投放中'
 WHEN p.stop_type = 1 THEN '预算撞线停止'
 WHEN p.stop_type = 2 THEN '到达结束时间停止'
 WHEN p.stop_type = 3 THEN '手动操作停止'
 WHEN p.stop_type = 5 THEN '异常中止'
 ELSE '其他'
 END plan_status,
 -- 异常原因
 if(i.audit_status=2, i.audit_reason, -1) audit_reason,
 if(i.audit_status=2, i.display_reason, '') display_reason,
 -- 创意预算
 p.idea_budget,
 -- 订单总时长（秒）
 UNIX_TIMESTAMP(p.end_time) - UNIX_TIMESTAMP(p.start_time) plan_duration,
 -- 订单在区间内时长（秒）
 CASE
 WHEN UNIX_TIMESTAMP(p.end_time) < UNIX_TIMESTAMP(TIMESTAMP('2024-09-06', '00:00:00')) THEN 0
 WHEN UNIX_TIMESTAMP(p.start_time) > UNIX_TIMESTAMP(TIMESTAMP('2024-09-06', '23:59:59')) THEN 0
 ELSE LEAST(UNIX_TIMESTAMP(p.end_time), UNIX_TIMESTAMP(TIMESTAMP('2024-09-06', '23:59:59')))
 - GREATEST(UNIX_TIMESTAMP(p.start_time), UNIX_TIMESTAMP(TIMESTAMP('2024-09-06', '00:00:00'))) + 1
 END plan_range_duration,
 -- 订单在区间内截止到当前的时长，用于计算时序消耗率
 CASE
 WHEN UNIX_TIMESTAMP(NOW()) < UNIX_TIMESTAMP(TIMESTAMP('2024-09-06', '00:00:00')) THEN 0
 WHEN UNIX_TIMESTAMP(NOW()) < UNIX_TIMESTAMP(p.start_time) THEN 0
 WHEN UNIX_TIMESTAMP(p.end_time) < UNIX_TIMESTAMP(TIMESTAMP('2024-09-06', '00:00:00'))
 OR UNIX_TIMESTAMP(TIMESTAMP('2024-09-06', '23:59:59')) < UNIX_TIMESTAMP(p.start_time) THEN 0
 ELSE LEAST(UNIX_TIMESTAMP(p.end_time), UNIX_TIMESTAMP(TIMESTAMP('2024-09-06', '23:59:59')), UNIX_TIMESTAMP(NOW()))
 - GREATEST(UNIX_TIMESTAMP(p.start_time), UNIX_TIMESTAMP(TIMESTAMP('2024-09-06', '00:00:00'))) + 1
 END plan_range_current_duration,
 -- 创意在区间内展点消
 IF(scp.showsum is not null, scp.showsum, 0) idea_range_showsum,
 IF(scp.clicksum is not null, scp.clicksum, 0) idea_range_clicksum,
 IF(scp.paysum is not null, scp.paysum, 0) idea_range_paysum,
 IF(scp.showsum_noclick is not null, scp.showsum_noclick, 0) idea_range_showsum_noclick,
 IF(scp.paysum_noclick is not null, scp.paysum_noclick, 0) idea_range_paysum_noclick,
 -- 二跳展现，用于排除掉之后算ctr、acp
 IF(scp.showsum_noclick is not null, scp.showsum_noclick, 0) idea_range_showsum_noclick,
 -- 视频有效播放
 IF(nr.video_effect_play is not null, nr.video_effect_play, 0) video_effect_play,
 -- 内容发布时间
 m.public_time,
 -- 订单时间
 p.start_time,
 p.end_time,
 -- 下单时内容已发布时长（秒）
 UNIX_TIMESTAMP(p.start_time)-m.public_time publish_seconds,
 -- 下单时是否是发布7天以内
 IF(UNIX_TIMESTAMP(p.start_time)-m.public_time < 86400*7, 1, 0) publish_in7days,
 -- 固定值虚拟字段，用于和其他数据进行笛卡尔积join。baikaldb join不支持不写on，只能写一个假的on。
 1 v
 FROM
 (
 -- 订单粒度，预算区间内订单，join ideainfo是用于计算分订单素材数、创意预算（订单内多素材平均预算）
 SELECT
 p0.plan_id,
 p0.uc_id,
 p0.start_time,
 p0.end_time,
 p0.budget plan_budget,
 p0.budget/p0.sub_idea idea_budget,
 p0.sub_idea nid_count,
 p0.stop_type,
 p0.target_crowd_ids,
 p0.bid_type,
 p0.bid
 FROM
 (
 SELECT
 plan_id, uc_id, start_time, end_time, budget, stop_type, target_crowd_ids, bid_type, bid, sub_idea
 FROM baijia.planinfo
 WHERE uc_id in(SELECT uc_id FROM userinfo WHERE 1=1 AND pay_src=2 AND 1=1 AND 1=1)
 -- 业务类型
 AND business_flag IN (1)
 -- 预算区间
 and end_time>=TIMESTAMP('2024-09-06', '00:00:00')
 and start_time<=TIMESTAMP('2024-09-06', '23:59:59')
 -- 是否排除异常终止订单
 and stop_type in ('0','1','2','3','5')
 -- 订单ID过滤条件
 and 1=1
 -- 订单ID联动查询
 and 1=1
 -- 自动下单
 and 1=1
 ) p0
 ) p
 inner join
 (
 -- idea粒度
 SELECT
 idea_id, plan_id, nid, audit_status, audit_reason, display_reason, nid_type
 FROM baijia.ideainfo
 WHERE uc_id IN(
 SELECT DISTINCT uc_id
 FROM baijia.planinfo
 WHERE uc_id IN(SELECT uc_id FROM userinfo WHERE 1=1 AND pay_src=2 AND 1=1 AND 1=1)
 AND business_flag IN (1)
 AND end_time>=TIMESTAMP('2024-09-06', '00:00:00')
 AND start_time<=TIMESTAMP('2024-09-06', '23:59:59')
 -- 订单ID过滤条件
 and 1=1
 )
 AND create_time>=TIMESTAMP('2024-08-17', '00:00:00')
 AND create_time<=TIMESTAMP('2024-09-06', '23:59:59')
 -- 订单ID过滤条件
 and 1=1
 -- 素材类型
 AND nid_type IN (0,1,2,3,4)
 -- 异常原因联动查询
 and 1=1
 -- 异常明细原因联动查询
 and 1=1
 ) i on p.plan_id=i.plan_id
 inner join
 (
 -- material，素材信息
 SELECT
 nid, public_time, landing_url, title, app_id, author
 FROM baijia.material
 WHERE nid in(
 SELECT DISTINCT nid
 FROM baijia.ideainfo
 WHERE uc_id IN(
 SELECT DISTINCT uc_id
 FROM baijia.planinfo
 WHERE uc_id IN(SELECT uc_id FROM userinfo WHERE 1=1 AND pay_src=2 AND 1=1 AND 1=1)
 AND business_flag IN (1)
 AND end_time>=TIMESTAMP('2024-09-06', '00:00:00')
 AND start_time<=TIMESTAMP('2024-09-06', '23:59:59')
 -- 订单ID过滤条件
 and 1=1
 )
 AND create_time>=TIMESTAMP('2024-08-17', '00:00:00')
 AND create_time<=TIMESTAMP('2024-09-06', '23:59:59')
 )
 ) m on i.nid=m.nid
 inner join
 (
 -- userinfo，账号信息
 SELECT
 uc_id, company, user_id, user_name
 FROM baijia.userinfo
 WHERE pay_src=2
 -- uc_id条件查询
 AND 1=1
 -- 公司名称条件查询
 and 1=1
 -- 公司名称联动查询
 and 1=1
 ) u on p.uc_id=u.uc_id
 left outer join
 (
 -- NMN账号信息
 SELECT
 distinct uc_company_name, uc_origin_name
 FROM baijia.nmn_spu_info
 ) n on u.company=n.uc_company_name
 left outer join
 (
 -- 现金比例，从settle_report找每个账号最后一个订单的计收比例
 WITH max_planids AS(
 SELECT uc_id, max(plan_id) plan_id
 FROM settle_report
 WHERE uc_id IN(
 SELECT DISTINCT uc_id
 FROM baijia.planinfo
 WHERE uc_id IN(SELECT uc_id FROM userinfo WHERE 1=1 AND pay_src=2 AND 1=1 AND 1=1)
 AND end_time>=TIMESTAMP('2024-09-06', '00:00:00')
 AND start_time<=TIMESTAMP('2024-09-06', '23:59:59')
 -- 订单ID过滤条件
 and 1=1
 )
 GROUP BY uc_id
 )
 SELECT uc_id, plan_id, rate
 FROM baijia.settle_report
 WHERE plan_id in(select plan_id from max_planids)
 GROUP BY uc_id, plan_id
 ) r on p.uc_id=r.uc_id
 left outer join
 (
 -- olap，预算区间内展点消数据
 WITH scp_p AS(
 SELECT uc_id, plan_id
 FROM baijia.planinfo
 WHERE uc_id IN(SELECT uc_id FROM userinfo WHERE 1=1 AND pay_src=2 AND 1=1 AND 1=1)
 AND business_flag IN (1)
 AND end_time>=TIMESTAMP('2024-09-06', '00:00:00')
 AND start_time<=TIMESTAMP('2024-09-06', '23:59:59')
 -- 订单ID过滤条件
 and 1=1
 )
 SELECT
 OrderId, IdeaId,
 sum(CpmPay)/1000 paysum, sum(PageViews) showsum, sum(PClicks) clicksum,
 sum(if(CMatchId=1938, CpmPay, 0))/1000 paysum_noclick,
 sum(if(CMatchId=1938, PageViews, 0)) showsum_noclick
 FROM baijia_olap.HourlyBaijiaOrderStats
 WHERE UserId IN(select distinct uc_id from scp_p)
 AND OrderId IN(select plan_id from scp_p)
 and `Date` between '2024-09-06' and '2024-09-06'
 group by OrderId, IdeaId
 ) scp on p.plan_id=scp.OrderId and i.idea_id=scp.IdeaId
 left outer join
 (
 -- 视频有效播放
 SELECT
 plan_id, nid,
 sum(video_effect_play) video_effect_play
 FROM baijia.plan_nid_report_V2
 WHERE `date` between '2024-09-06' and '2024-09-06'
 AND dsp_id=5000
 GROUP BY plan_id, nid
 ) nr on p.plan_id=nr.plan_id and i.nid=nr.nid
 ) t
 inner join
 -- 和所有状态枚举做笛卡尔积join，然后group by状态，这样每个group内都包含所有创意的数据，最上面select条件里按需统计
 (
 SELECT '投放中' plan_status, 1 v
 UNION ALL
 SELECT '预算撞线停止' plan_status, 1 v
 UNION ALL
 SELECT '到达结束时间停止' plan_status, 1 v
 UNION ALL
 SELECT '手动操作停止' plan_status, 1 v
 UNION ALL
 SELECT '异常中止' plan_status, 1 v
 UNION ALL
 SELECT '其他' plan_status, 1 v
 ) t1 on t.v=t1.v
 group by t1.plan_status limit 0, 5000
```

### sign:3464252433999738042

```sql
SELECT
 t1.audit_reason,
 t1.display_reason,
 -- 区间预算 : sum(创意预算 * (订单在区间内时长/订单总时长))
 SUM(IF(t.audit_reason=t1.audit_reason and t.display_reason=t1.display_reason, t.idea_budget * (plan_range_duration/plan_duration), 0))/100 range_budget,
 SUM(IF(t.audit_reason=t1.audit_reason and t.display_reason=t1.display_reason, t.idea_budget * (plan_range_duration/plan_duration), 0))
 / SUM(t.idea_budget * (plan_range_duration/plan_duration)) * 100 range_budget_ratio,
 -- 区间消耗 : sum(创意区间消耗)
 SUM(IF(t.audit_reason=t1.audit_reason and t.display_reason=t1.display_reason, t.idea_range_paysum, 0))/100 range_paysum,
 SUM(IF(t.audit_reason=t1.audit_reason and t.display_reason=t1.display_reason, t.idea_range_paysum, 0))
 / SUM(t.idea_range_paysum) * 100 range_paysum_ratio,
 -- 订单量
 COUNT(DISTINCT(IF(t.audit_reason=t1.audit_reason and t.display_reason=t1.display_reason, t.plan_id, NULL))) plan_count,
 COUNT(DISTINCT(IF(t.audit_reason=t1.audit_reason and t.display_reason=t1.display_reason, t.plan_id, NULL)))
 / COUNT(DISTINCT(t.plan_id)) * 100 plan_count_ratio,
 -- 内容量
 COUNT(DISTINCT(IF(t.audit_reason=t1.audit_reason and t.display_reason=t1.display_reason, t.nid, NULL))) nid_count,
 COUNT(DISTINCT(IF(t.audit_reason=t1.audit_reason and t.display_reason=t1.display_reason, t.nid, NULL)))
 / COUNT(DISTINCT(t.nid)) * 100 nid_count_ratio
 FROM
 (
 -- 这个大SQL查出所有分创意数据，看板内所有SQL复用这个基础查询，外层SELECT进一步统计出各图表所需数据
 SELECT
 -- 基本信息
 i.idea_id,
 u.uc_id,
 u.user_id,
 u.user_name,
 u.company,
 n.uc_origin_name,
 IF(r.rate is not null, r.rate, 1) rate,
 p.plan_id,
 p.bid_type,
 p.bid,
 i.nid,
 i.nid_type,
 m.app_id,
 m.author,
 m.landing_url,
 m.title,
 -- 定向
 p.target_crowd_ids,
 -- 订单状态
 p.stop_type,
 CASE
 WHEN p.stop_type = 0 THEN '投放中'
 WHEN p.stop_type = 1 THEN '预算撞线停止'
 WHEN p.stop_type = 2 THEN '到达结束时间停止'
 WHEN p.stop_type = 3 THEN '手动操作停止'
 WHEN p.stop_type = 5 THEN '异常中止'
 ELSE '其他'
 END plan_status,
 -- 异常原因
 if(i.audit_status=2, i.audit_reason, -1) audit_reason,
 if(i.audit_status=2, i.display_reason, '') display_reason,
 -- 创意预算
 p.idea_budget,
 -- 订单总时长（秒）
 UNIX_TIMESTAMP(p.end_time) - UNIX_TIMESTAMP(p.start_time) plan_duration,
 -- 订单在区间内时长（秒）
 CASE
 WHEN UNIX_TIMESTAMP(p.end_time) < UNIX_TIMESTAMP(TIMESTAMP('2024-11-04', '00:00:00')) THEN 0
 WHEN UNIX_TIMESTAMP(p.start_time) > UNIX_TIMESTAMP(TIMESTAMP('2024-11-04', '23:59:59')) THEN 0
 ELSE LEAST(UNIX_TIMESTAMP(p.end_time), UNIX_TIMESTAMP(TIMESTAMP('2024-11-04', '23:59:59')))
 - GREATEST(UNIX_TIMESTAMP(p.start_time), UNIX_TIMESTAMP(TIMESTAMP('2024-11-04', '00:00:00'))) + 1
 END plan_range_duration,
 -- 订单在区间内截止到当前的时长，用于计算时序消耗率
 CASE
 WHEN UNIX_TIMESTAMP(NOW()) < UNIX_TIMESTAMP(TIMESTAMP('2024-11-04', '00:00:00')) THEN 0
 WHEN UNIX_TIMESTAMP(NOW()) < UNIX_TIMESTAMP(p.start_time) THEN 0
 WHEN UNIX_TIMESTAMP(p.end_time) < UNIX_TIMESTAMP(TIMESTAMP('2024-11-04', '00:00:00'))
 OR UNIX_TIMESTAMP(TIMESTAMP('2024-11-04', '23:59:59')) < UNIX_TIMESTAMP(p.start_time) THEN 0
 ELSE LEAST(UNIX_TIMESTAMP(p.end_time), UNIX_TIMESTAMP(TIMESTAMP('2024-11-04', '23:59:59')), UNIX_TIMESTAMP(NOW()))
 - GREATEST(UNIX_TIMESTAMP(p.start_time), UNIX_TIMESTAMP(TIMESTAMP('2024-11-04', '00:00:00'))) + 1
 END plan_range_current_duration,
 -- 创意在区间内展点消
 IF(scp.showsum is not null, scp.showsum, 0) idea_range_showsum,
 IF(scp.clicksum is not null, scp.clicksum, 0) idea_range_clicksum,
 IF(scp.paysum is not null, scp.paysum, 0) idea_range_paysum,
 IF(scp.showsum_noclick is not null, scp.showsum_noclick, 0) idea_range_showsum_noclick,
 IF(scp.paysum_noclick is not null, scp.paysum_noclick, 0) idea_range_paysum_noclick,
 -- 二跳展现，用于排除掉之后算ctr、acp
 IF(scp.showsum_noclick is not null, scp.showsum_noclick, 0) idea_range_showsum_noclick,
 -- 视频有效播放
 IF(nr.video_effect_play is not null, nr.video_effect_play, 0) video_effect_play,
 -- 内容发布时间
 m.public_time,
 -- 订单时间
 p.start_time,
 p.end_time,
 -- 下单时内容已发布时长（秒）
 UNIX_TIMESTAMP(p.start_time)-m.public_time publish_seconds,
 -- 下单时是否是发布7天以内
 IF(UNIX_TIMESTAMP(p.start_time)-m.public_time < 86400*7, 1, 0) publish_in7days,
 -- 固定值虚拟字段，用于和其他数据进行笛卡尔积join。baikaldb join不支持不写on，只能写一个假的on。
 1 v
 FROM
 (
 -- 订单粒度，预算区间内订单，join ideainfo是用于计算分订单素材数、创意预算（订单内多素材平均预算）
 SELECT
 p0.plan_id,
 p0.uc_id,
 p0.start_time,
 p0.end_time,
 p0.budget plan_budget,
 p0.budget/p0.sub_idea idea_budget,
 p0.sub_idea nid_count,
 p0.stop_type,
 p0.target_crowd_ids,
 p0.bid_type,
 p0.bid
 FROM
 (
 SELECT
 plan_id, uc_id, start_time, end_time, budget, stop_type, target_crowd_ids, bid_type, bid, sub_idea
 FROM baijia.planinfo
 WHERE uc_id in(SELECT uc_id FROM userinfo WHERE 1=1 AND pay_src=2 AND 1=1 AND 1=1)
 -- 业务类型
 AND business_flag IN (1)
 -- 预算区间
 and end_time>=TIMESTAMP('2024-11-04', '00:00:00')
 and start_time<=TIMESTAMP('2024-11-04', '23:59:59')
 -- 是否排除异常终止订单
 and stop_type in ('0','1','2','3','5')
 -- 订单ID过滤条件
 and 1=1
 -- 订单ID联动查询
 and 1=1
 -- 自动下单
 and 1=1
 ) p0
 ) p
 inner join
 (
 -- idea粒度
 SELECT
 idea_id, plan_id, nid, audit_status, audit_reason, display_reason, nid_type
 FROM baijia.ideainfo
 WHERE uc_id IN(
 SELECT DISTINCT uc_id
 FROM baijia.planinfo
 WHERE uc_id IN(SELECT uc_id FROM userinfo WHERE 1=1 AND pay_src=2 AND 1=1 AND 1=1)
 AND business_flag IN (1)
 AND end_time>=TIMESTAMP('2024-11-04', '00:00:00')
 AND start_time<=TIMESTAMP('2024-11-04', '23:59:59')
 -- 订单ID过滤条件
 and 1=1
 )
 AND create_time>=TIMESTAMP('2024-10-15', '00:00:00')
 AND create_time<=TIMESTAMP('2024-11-04', '23:59:59')
 -- 订单ID过滤条件
 and 1=1
 -- 素材类型
 AND nid_type IN (0,1,2,3,4)
 -- 异常原因联动查询
 and 1=1
 -- 异常明细原因联动查询
 and 1=1
 ) i on p.plan_id=i.plan_id
 inner join
 (
 -- material，素材信息
 SELECT
 nid, public_time, landing_url, title, app_id, author
 FROM baijia.material
 WHERE nid in(
 SELECT DISTINCT nid
 FROM baijia.ideainfo
 WHERE uc_id IN(
 SELECT DISTINCT uc_id
 FROM baijia.planinfo
 WHERE uc_id IN(SELECT uc_id FROM userinfo WHERE 1=1 AND pay_src=2 AND 1=1 AND 1=1)
 AND business_flag IN (1)
 AND end_time>=TIMESTAMP('2024-11-04', '00:00:00')
 AND start_time<=TIMESTAMP('2024-11-04', '23:59:59')
 -- 订单ID过滤条件
 and 1=1
 )
 AND create_time>=TIMESTAMP('2024-10-15', '00:00:00')
 AND create_time<=TIMESTAMP('2024-11-04', '23:59:59')
 )
 ) m on i.nid=m.nid
 inner join
 (
 -- userinfo，账号信息
 SELECT
 uc_id, company, user_id, user_name
 FROM baijia.userinfo
 WHERE pay_src=2
 -- uc_id条件查询
 AND 1=1
 -- 公司名称条件查询
 and 1=1
 -- 公司名称联动查询
 and 1=1
 ) u on p.uc_id=u.uc_id
 left outer join
 (
 -- NMN账号信息
 SELECT
 distinct uc_company_name, uc_origin_name
 FROM baijia.nmn_spu_info
 ) n on u.company=n.uc_company_name
 left outer join
 (
 -- 现金比例，从settle_report找每个账号最后一个订单的计收比例
 WITH max_planids AS(
 SELECT uc_id, max(plan_id) plan_id
 FROM settle_report
 WHERE uc_id IN(
 SELECT DISTINCT uc_id
 FROM baijia.planinfo
 WHERE uc_id IN(SELECT uc_id FROM userinfo WHERE 1=1 AND pay_src=2 AND 1=1 AND 1=1)
 AND end_time>=TIMESTAMP('2024-11-04', '00:00:00')
 AND start_time<=TIMESTAMP('2024-11-04', '23:59:59')
 -- 订单ID过滤条件
 and 1=1
 )
 GROUP BY uc_id
 )
 SELECT uc_id, plan_id, rate
 FROM baijia.settle_report
 WHERE plan_id in(select plan_id from max_planids)
 GROUP BY uc_id, plan_id
 ) r on p.uc_id=r.uc_id
 left outer join
 (
 -- olap，预算区间内展点消数据
 WITH scp_p AS(
 SELECT uc_id, plan_id
 FROM baijia.planinfo
 WHERE uc_id IN(SELECT uc_id FROM userinfo WHERE 1=1 AND pay_src=2 AND 1=1 AND 1=1)
 AND business_flag IN (1)
 AND end_time>=TIMESTAMP('2024-11-04', '00:00:00')
 AND start_time<=TIMESTAMP('2024-11-04', '23:59:59')
 -- 订单ID过滤条件
 and 1=1
 )
 SELECT
 OrderId, IdeaId,
 sum(CpmPay)/1000 paysum, sum(PageViews) showsum, sum(PClicks) clicksum,
 sum(if(CMatchId=1938, CpmPay, 0))/1000 paysum_noclick,
 sum(if(CMatchId=1938, PageViews, 0)) showsum_noclick
 FROM baijia_olap.HourlyBaijiaOrderStats
 WHERE UserId IN(select distinct uc_id from scp_p)
 AND OrderId IN(select plan_id from scp_p)
 and `Date` between '2024-11-04' and '2024-11-04'
 group by OrderId, IdeaId
 ) scp on p.plan_id=scp.OrderId and i.idea_id=scp.IdeaId
 left outer join
 (
 -- 视频有效播放
 SELECT
 plan_id, nid,
 sum(video_effect_play) video_effect_play
 FROM baijia.plan_nid_report_V2
 WHERE `date` between '2024-11-04' and '2024-11-04'
 AND dsp_id=5000
 GROUP BY plan_id, nid
 ) nr on p.plan_id=nr.plan_id and i.nid=nr.nid
 ) t
 inner join
 -- 和所有audit_reason和display_reason做笛卡尔积join，然后group by两个reason，这样每个group内都包含所有创意的数据，最上面select条件里按需统计
 (
 SELECT
 distinct i1.audit_reason, i1.display_reason, 1 v
 FROM
 (
 SELECT
 plan_id, uc_id, start_time, end_time, budget, stop_type
 from baijia.planinfo
 WHERE uc_id in(SELECT uc_id FROM userinfo WHERE pay_src=2 AND 1=1 AND 1=1)
 -- 业务类型
 AND business_flag IN (1)
 -- 预算区间
 and end_time>=TIMESTAMP('2024-11-04', '00:00:00')
 and start_time<=TIMESTAMP('2024-11-04', '23:59:59')
 -- 是否排除异常终止订单
 and stop_type in ('0','1','2','3','5')
 -- 订单ID联动查询
 and 1=1
 ) p1
 inner join
 (
 SELECT
 plan_id, audit_reason, display_reason
 FROM baijia.ideainfo
 WHERE uc_id IN(
 SELECT DISTINCT uc_id
 FROM baijia.planinfo
 WHERE uc_id IN(SELECT uc_id FROM userinfo WHERE pay_src=2 AND 1=1 AND 1=1)
 AND business_flag IN (1)
 AND end_time>=TIMESTAMP('2024-11-04', '00:00:00')
 AND start_time<=TIMESTAMP('2024-11-04', '23:59:59')
 )
 AND create_time>=TIMESTAMP('2024-10-15', '00:00:00')
 AND create_time<=TIMESTAMP('2024-11-04', '23:59:59')
 -- 素材类型
 AND nid_type IN (0,1,2,3,4)
 and audit_reason is not null
 group by plan_id
 ) i1 on p1.plan_id=i1.plan_id
 inner join
 (
 SELECT
 uc_id, company
 FROM baijia.userinfo
 WHERE pay_src=2
 -- 公司名称条件查询
 and 1=1
 -- 公司名称联动查询
 and 1=1
 ) u1 on p1.uc_id=u1.uc_id
 ) t1 on t.v=t1.v
 group by t1.audit_reason, t1.display_reason limit 0, 5000
```

### 

