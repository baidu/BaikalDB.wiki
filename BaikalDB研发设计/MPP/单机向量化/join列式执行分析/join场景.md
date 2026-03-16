# join场景

# 文鸾

## 1、业绩明细

```cpp
SELECT
  adm_acct_agent_csm_day_di.data_flag as dataflag,
  tb_acs_post_cust_rel.contract_no as contractno,
  bdm_prod_contline_op_rel_da.frame_policy_no as framepolicyno,
  bdm_prod_contline_op_rel_da.cust_name as custname,
  bdm_prod_acct_contline_op_rel_da.customer_crm_name as customercrmname,
  adm_acct_agent_csm_day_di.agent_name as agentname,
  adm_acct_agent_csm_day_di.agent_group_name as agentgroupname,
  adm_acct_agent_csm_day_di.agent_alb_code as agentalbcode,
  bdm_prod_contline_op_rel_da.prodline_name as prodlinename,
  adm_acct_agent_csm_day_di.monitor_product_name as monitorproductname,
  adm_acct_agent_csm_day_di.prod_line_name_3 as prodlinename3,
  cast(sum(cash) / 1000 as decimal(20, 2)) as performance,
  adm_acct_agent_csm_day_di.performance_type as performancetype,
  bdm_prod_contline_op_rel_da.sale_policy_name as salepolicyname,
  bdm_prod_contline_op_rel_da.no_stand_resources as nostandresources,
  bdm_prod_contline_op_rel_da.invest_project as investproject,
  bdm_prod_contline_op_rel_da.no_stand_channel as nostandchannel,
  bdm_prod_contline_op_rel_da.sales_groups_name as salesgroupsname,
  bdm_prod_acct_contline_op_rel_da.sales_mgr_name as salesmgrname,
  bdm_prod_acct_contline_op_rel_da.sales_mgr_group_name as salesgroupname,
  bdm_prod_acct_contline_op_rel_da.channel_mgr_name as channlename,
  bdm_prod_acct_contline_op_rel_da.channel_group_name as channlegroup,
  bdm_prod_acct_contline_op_rel_da.whole_case_ims_mgr_name as wholecaseimsmgrname,
  bdm_prod_acct_contline_op_rel_da.whole_case_ims_group_name as wholecaseimsgroupname,
  bdm_prod_acct_contline_op_rel_da.meg_trade_name_1 as megtradename1,
  bdm_prod_acct_contline_op_rel_da.meg_trade_name_2 as megtradename2,
  bdm_prod_acct_contline_op_rel_da.customer_crm_alb_code as customercrmalbcode
FROM
  (
    SELECT
      post_key,
      post_key_2,
      data_flag,
      agent_name,
      agent_group_name,
      agent_alb_code,
      CASE
        when prod_line_id_3 in (
          302002,
          306008,
          307001,
          301001,
          302001,
          303001,
          303002,
          303003,
          304001,
          305001,
          306001,
          308001,
          309001,
          311001,
          312001,
          306004,
          306005,
          306006,
          306007,
          302003,
          304002,
          314001,
          303004,
          306002,
          306003,
          411001
        ) then '品牌'
        when prod_line_id_3 in (101005, 201008) then '闭环电商'
        when prod_line_id_3 in (
          413006,
          413009,
          101004,
          101001,
          101002,
          403001,
          413001,
          413002,
          407001,
          413005
        ) then '凤巢'
        when prod_line_id_3 in (701001) then 'ADX'
        when prod_line_id_3 in (
          413007,
          413008,
          901001,
          310001,
          401001,
          402001,
          404001,
          405001,
          406001,
          412001,
          318001,
          413003,
          318002,
          414001,
          318003,
          415001,
          409001,
          801001,
          416001,
          417004,
          413011,
          413010
        ) then '其他'
        when prod_line_id_3 in (
          201004,
          201005,
          201006,
          408001,
          201001,
          201002,
          201003,
          315001,
          315002,
          315003,
          316001
        ) then '原生'
      end as monitor_product_name,
      CASE
        when prod_line_id_3 = '901001' then '汽车垂类-有驾'
        when prod_line_id_3 = '304001' then '品牌华表'
        when prod_line_id_3 = '304002' then '品牌华表-SME'
        when prod_line_id_3 = '416001' then '爱番番'
        when prod_line_id_3 = '101001' then '搜索点击'
        when prod_line_id_3 = '101002' then '凤巢阿拉丁'
        when prod_line_id_3 = '101005' then '闭环电商-凤巢'
        when prod_line_id_3 = '101004' then '阿拉丁CPT'
        when prod_line_id_3 = '309001' then '开屏CPM'
        when prod_line_id_3 = '405001' then '联盟广告'
        when prod_line_id_3 = '314001' then '度名片'
        when prod_line_id_3 = '303004' then '聚屏推广-合约'
        when prod_line_id_3 = '303001' then '凤巢聚屏'
        when prod_line_id_3 = '303002' then '聚屏平台合约'
        when prod_line_id_3 = '303003' then '聚屏平台竞价'
        when prod_line_id_3 = '415001' then '加盟星'
        when prod_line_id_3 = '308001' then '知识营销'
        when prod_line_id_3 = '404001' then '百意'
        when prod_line_id_3 = '201003' then '原生CPM'
        when prod_line_id_3 = '201002' then '原生CPC'
        when prod_line_id_3 = '201001' then '原生阿拉丁'
        when prod_line_id_3 = '201006' then '百意Feed GD'
        when prod_line_id_3 = '201005' then '百意Feed'
        when prod_line_id_3 = '201004' then '百意无线开屏CPC'
        when prod_line_id_3 = '409001' then '财务额外计收'
        when prod_line_id_3 = '201008' then '闭环电商-原生'
        when prod_line_id_3 = '302001' then '原生GD'
        when prod_line_id_3 = '318001' then '度星选-软植互选'
        when prod_line_id_3 = '302002' then '软植互选'
        when prod_line_id_3 = '318002' then '度星选-软植互选-CPT'
        when prod_line_id_3 = '302003' then '原生商业推广-合约'
        when prod_line_id_3 = '414001' then '爱采购会员产品'
        when prod_line_id_3 = '318003' then '度星选-软植互选-打包'
        when prod_line_id_3 = '307001' then '丝路'
        when prod_line_id_3 = '403001' then 'hao123'
        when prod_line_id_3 = '701001' then 'ADX运营监控'
        when prod_line_id_3 = '312001' then '品牌序章'
        when prod_line_id_3 = '408001' then '慧合CPT'
        when prod_line_id_3 = '413006' then '阿拉丁推广-CPC'
        when prod_line_id_3 = '413007' then '百通（PSP）'
        when prod_line_id_3 = '413005' then '无线阿拉丁推广-CPC'
        when prod_line_id_3 = '413002' then '无线阿拉丁推广'
        when prod_line_id_3 = '301001' then '品牌起跑线'
        when prod_line_id_3 = '413003' then '竞价排名收入'
        when prod_line_id_3 = '413001' then '阿拉丁推广'
        when prod_line_id_3 = '306004' then '通用词时效品专'
        when prod_line_id_3 = '306005' then '无线品牌专区-图片'
        when prod_line_id_3 = '306006' then '无线品牌专区-视频'
        when prod_line_id_3 = '306007' then '无线品牌专区-百科'
        when prod_line_id_3 = '413010' then '补量合同'
        when prod_line_id_3 = '306001' then '品牌专区'
        when prod_line_id_3 = '413011' then '财务ocpc返款'
        when prod_line_id_3 = '306002' then '品牌专区-网页-SME'
        when prod_line_id_3 = '413008' then '无线移动推广'
        when prod_line_id_3 = '402001' then '离线宝'
        when prod_line_id_3 = '306003' then '无线品牌-网页-SME'
        when prod_line_id_3 = '413009' then '搜索排名（PSP）'
        when prod_line_id_3 = '306008' then '品牌名片'
        when prod_line_id_3 = '311001' then '品牌全景'
        when prod_line_id_3 = '407001' then '超投已还款'
        when prod_line_id_3 = '801001' then '赔付'
        when prod_line_id_3 = '316001' then '爱奇艺管家'
        when prod_line_id_3 = '412001' then 'CORE-非推广-其他'
        when prod_line_id_3 = '417004' then '百度信誉'
        when prod_line_id_3 = '305001' then '图片推广'
        when prod_line_id_3 = '401001' then '百通'
        when prod_line_id_3 = '310001' then '非标'
        when prod_line_id_3 = '406001' then '无线收入'
        when prod_line_id_3 = '315001' then 'BES(后付费)'
        when prod_line_id_3 = '315002' then 'BES(预付费)'
        when prod_line_id_3 = '315003' then 'BES(PSP)'
        when prod_line_id_3 = '411001' then '品牌集合'
      end as prod_line_name_3,
      cash,
      CASE
        when performance_type is null
        or performance_type = '1' then '现金'
        when performance_type = '2' then '补优惠'
        when performance_type = '3' then '品牌展示类补优惠追溯'
        when performance_type = '4' then '品牌展示类折扣调整'
        when performance_type = '5' then '品专折扣调整'
        when performance_type = '6' then '补优惠追溯'
        when performance_type = '24' then '展示类65折补收入'
        when performance_type = '25' then '春节68折补收入'
        when performance_type = '27' then '展示类68折补收入'
        when performance_type = '28' then '展示类前返政策补收入'
        when performance_type = '30' then '知了好学6折补收入'
        when performance_type = '33' then '展示类68折(框架扣罚减免)'
        when performance_type = '34' then '文库7折补收入'
        when performance_type = '7' then '框架下订单补优惠'
        when performance_type = '31' then '知了好学65折补收入'
        when performance_type = '35' then '装馨家5折补收入'
        when performance_type = '36' then '赔付补优惠'
        when performance_type = '37' then '赔付补优惠追溯'
        when performance_type = '38' then '框架下订单补优惠追溯'
        when performance_type = '39' then '展示类8折补收入'
        when performance_type = '40' then '展示类8折补收入（框架扣罚减免）'
        when performance_type = '41' then 'ADX补优惠'
        when performance_type = '46' then '行发补优惠'
        when performance_type = '42' then '展示类85折补收入'
        when performance_type = '43' then '展示类85折补收入（框架扣罚减免）'
      end as performance_type
    FROM
      adm_acct_agent_csm_day_di
    WHERE
      (
        data_date_start >= '2022-08-15'
        and data_date_start <= '2022-11-14'
      )
      and prod_line_id_3 in (
        201004,
        201005,
        201006,
        307001,
        101001,
        101002,
        201001,
        201002,
        201003,
        318003,
        301001,
        302001,
        303001,
        303002,
        303003,
        304001,
        305001,
        306001,
        308001,
        310001,
        311001,
        312001,
        302002,
        401001,
        306008,
        402001,
        403001,
        404001,
        405001,
        406001,
        408001,
        101004,
        901001,
        701001,
        306004,
        413011,
        315001,
        315002,
        101005,
        413001,
        413002,
        412001,
        413003,
        306005,
        201008,
        306006,
        306007,
        302003,
        304002,
        414001,
        415001,
        409001,
        309001,
        801001,
        315003,
        416001,
        316001,
        417004,
        318001,
        407001,
        314001,
        413010,
        411001,
        318002,
        303004,
        413005,
        306002,
        413006,
        306003,
        413007,
        413008,
        413009
      )
  ) adm_acct_agent_csm_day_di
  JOIN (
    SELECT
      post_key,
      contract_no
    FROM
      tb_acs_post_cust_rel_imanager_a
    WHERE
      dim_node_id in (6028836)
    GROUP BY
      post_key,
      contract_no
  ) tb_acs_post_cust_rel ON adm_acct_agent_csm_day_di.post_key = tb_acs_post_cust_rel.post_key
  LEFT JOIN (
    SELECT
      post_key,
      frame_policy_no,
      cust_name,
      prodline_name,
      sale_policy_name,
      no_stand_resources,
      invest_project,
      no_stand_channel,
      sales_groups_name
    FROM
      bdm_prod_contline_op_rel_da
    GROUP BY
      post_key,
      frame_policy_no,
      cust_name,
      prodline_name,
      sale_policy_name,
      no_stand_resources,
      invest_project,
      no_stand_channel,
      sales_groups_name
  ) bdm_prod_contline_op_rel_da ON adm_acct_agent_csm_day_di.post_key = bdm_prod_contline_op_rel_da.post_key
  LEFT JOIN (
    SELECT
      post_key,
      post_key_2,
      customer_crm_name,
      sales_mgr_name,
      sales_mgr_group_name,
      channel_mgr_name,
      channel_group_name,
      whole_case_ims_mgr_name,
      whole_case_ims_group_name,
      meg_trade_name_1,
      meg_trade_name_2,
      customer_crm_alb_code
    FROM
      bdm_prod_acct_contline_op_rel_da
    GROUP BY
      post_key,
      post_key_2,
      customer_crm_name,
      sales_mgr_name,
      sales_mgr_group_name,
      channel_mgr_name,
      channel_group_name,
      whole_case_ims_mgr_name,
      whole_case_ims_group_name,
      meg_trade_name_1,
      meg_trade_name_2,
      customer_crm_alb_code
  ) bdm_prod_acct_contline_op_rel_da ON adm_acct_agent_csm_day_di.post_key_2 = bdm_prod_acct_contline_op_rel_da.post_key_2
GROUP BY
  adm_acct_agent_csm_day_di.data_flag,
  tb_acs_post_cust_rel.contract_no,
  bdm_prod_contline_op_rel_da.frame_policy_no,
  bdm_prod_contline_op_rel_da.cust_name,
  bdm_prod_acct_contline_op_rel_da.customer_crm_name,
  adm_acct_agent_csm_day_di.agent_name,
  adm_acct_agent_csm_day_di.agent_group_name,
  adm_acct_agent_csm_day_di.agent_alb_code,
  bdm_prod_contline_op_rel_da.prodline_name,
  adm_acct_agent_csm_day_di.monitor_product_name,
  adm_acct_agent_csm_day_di.prod_line_name_3,
  adm_acct_agent_csm_day_di.performance_type,
  bdm_prod_contline_op_rel_da.sale_policy_name,
  bdm_prod_contline_op_rel_da.no_stand_resources,
  bdm_prod_contline_op_rel_da.invest_project,
  bdm_prod_contline_op_rel_da.no_stand_channel,
  bdm_prod_contline_op_rel_da.sales_groups_name,
  bdm_prod_acct_contline_op_rel_da.sales_mgr_name,
  bdm_prod_acct_contline_op_rel_da.sales_mgr_group_name,
  bdm_prod_acct_contline_op_rel_da.channel_mgr_name,
  bdm_prod_acct_contline_op_rel_da.channel_group_name,
  bdm_prod_acct_contline_op_rel_da.whole_case_ims_mgr_name,
  bdm_prod_acct_contline_op_rel_da.whole_case_ims_group_name,
  bdm_prod_acct_contline_op_rel_da.meg_trade_name_1,
  bdm_prod_acct_contline_op_rel_da.meg_trade_name_2,
  bdm_prod_acct_contline_op_rel_da.customer_crm_alb_code
ORDER BY
  adm_acct_agent_csm_day_di.data_flag DESC,
  tb_acs_post_cust_rel.contract_no DESC
limit
  10 offset 0

```

gp 6s+， 4个join后总总行数38236

join执行：

列式执行:

e0-nj

select int64 from table; 返回700w行，总耗时4.3s，访问store花了3.1s       (行式执行14s,12.8s)

select int64,int64 from table; 返回700w行，总耗时6.2s，访问store花了5s

select int64,varchar from table; 返回700w行，总耗时12s，访问store花了10s

## 2、业绩总览

```cpp
 select  dim_node_name,
         dim_node_id,sum(currentcash) as currentcash,
         sum(lastcash) as lastcash,
         sum(userdefinecash) as userdefinecash,
         sum(samecash) as samecash 
from ( 
        select  post_key,
                sum (case when data_date_start >= '2022-10-01' and data_date_start <= '2022-12-28' then cash else 0 end) as currentcash,
                sum(case when data_date_start >= '2022-08-10' and data_date_start <= '2022-09-30' then cash else 0 end) as lastcash, 
                cast(0 as bigint) as userdefinecash , 
                cast(0 as bigint) as samecash  
        from adm_acct_csm_day_di 
        where ( ((data_date_start >= '2022-10-01' and data_date_start <= '2022-11-21') or (data_date_start >= '2022-08-10' and data_date_start <= '2022-09-30')) 
                and  (performance_type not in ( 6,37,38 ) or (performance_type in ( 6,37,38 ) 
                and data_date_start >= '2022-10-01'))  ) 
                and prod_line_id_3 IN ('201004','201005','201006','307001','101001','101002','201001','201002','201003','318003','301001','302001','303001','303002','303003','304001','305001','306001','308001','310001','311001','312001','302002','401001','306008','402001','403001','404001','405001','406001','408001','101004','901001','701001','306004','315001','315002','101005','413001','413002','412001','413003','306005','201008','306006','306007','302003','304002','414001','415001','409001','309001','801001','315003','416001','316001','417004','318001','407001','314001','413010','411001','318002','303004','413005','306002','413006','306003','413007','413008','413009') 
         group by post_key) fact 
 join ( select   post_key,
                 dim_node_id,
                 dim_node_name 
        from tb_acs_post_cust_rel_tmp 
        where dim_node_id in (6028842,6119486,6028846,6028845,6119489,6119488,6130672,6028836,6119490) 
        group by post_key,dim_node_id,dim_node_name) dim 
on  fact.post_key = dim.post_key 
group by dim_node_name,dim_node_id;
```

gp：4.61s，执行后返回8行

列式执行:

e0-nj

select sum(int64), int64 from table group by int64,int32,int64,int64;  返回5267,1933行，聚合后74万，总耗时4.8s，访问store花了4.6s       (行式执行13.7s,13.5s)

# CRM

```cpp
SELECT tb_account_info.position_id AS position_id_3, tb_account_optimist.cid AS opt_cid_3
FROM tb_account_optimist
         LEFT JOIN tb_account_info ON tb_account_optimist.account_id = tb_account_info.account_id
WHERE 1 = 1
  AND match(tb_account_info.position_id) against('6025306 6025305 6025304 6025310 6025309 6019165 6025308 6025291 6025290 6025288 6025294 6019150 6025293 6025292 6025283 6025287 6025286 6025285 6025284 6019179 6019178 6019177 6019181 6019180 6006810 6006809 6006808 6006814 6006813 6135829 6006803 6135828 6006802 6006801 6135825 6006806 6135827 6006805 6135826 6006804 6006795 6006792 6006798 6006796 6107137 6006791 6006790 6107138 6006788 6019133 6096949 6017227 6017229 6017228 6017219 6017276 6121717 6121716 6121718 6121713 6121715 6121714 6017249 6121702 6017160 6086790 6017210 6017215 6097243 6015347 6025577 6095133 6095132 6095135 6095134 6099217 6025482 6095159 6095155 6095149 6095148 6095150 6095145 6095144 6095147 6095146 6095140 6095143 6095142 6095136 6095139 6095138 6130141 6015450 6087128 6087129 6087130 6087124 6087126 6087127 6130128 6113744 6087122 6087123 6113741 6113743 6113737 6113736 6113739 6113738 6113733 6113732 6113735 6113734 6113728 6113730 6130172 6015482 6015480 6130169 6015487 6130171 6015485 6130170 6121973 6130165 6130164 6121972 6015474 6130167 6015473 6130166 6121969 6130161 6121968 6130160 6015478 6121971 6130163 6121970 6130162 6130157 6087148 6015467 6130156 6121967 6130159 6130158 6121966 6113693 6113692 6113695 6113694 6113689 6113691 6113690 6121882 6121875 6121869 6121865 6113724 6113727 6113726 6113720 6113723 6113716 6113719 6015415 6113713 6015414 6113708 6113711 6113707 6121895 6113699 6015579 6015578 6015576 6015582 6015581 6015571 6015570 6015569 6015568 6015575 6015574 6015573 6015572 6015562 6015561 6015560 6015567 6015566 6015565 6015564 6015555 6015554 6017602 6015553 6015559 6015558 6015556 6015611 6015609 6015608 6015614 6015603 6015602 6015601 6015600 6015607 6015606 6015604 6015595 6015592 6015599 6015598 6015597 6015596 6015586 6015585 6017563 6015512 6017564 6105620 6015505 6085136 6105617 6105616 6085137 6105619 6085132 6105613 6105612 6085133 6015498 6085134 6105615 6105614 6085135 6085128 6105609 6105608 6085129 6015502 6105611 6085130 6085131 6105610 6085124 6085125 6015490 6085126 6085127 6121984 6085122 6015493 6085123 6015492 6015551 6015539 6015537 6015542 6015540 6015531 6017583 6015534 6015533 6017571 6015520 6017575 6105634 6130397 6130396 6130399 6060767 6130398 6015704 6130393 6130395 6015709 6130394 6015699 6015698 6015697 6015696 6130385 6015703 6015702 6015700 6015688 6015694 6130378 6015681 6015686 6015685 6015684 6015739 6019834 6015738 6015737 6019836 6015729 6015734 6015723 6130409 6130408 6015726 6015725 6130410 6130405 6130404 6130407 6015713 6130406 6130401 6130400 6130403 6015717 6130402 6015643 6015642 6015641 6015647 6015646 6015644 6015634 6015633 6015632 6015639 6015638 6015637 6015618 6015622 6015621 6015620 6015675 6015672 6015677 6015666 6015665 6015664 6015671 6015670 6130355 6015668 6025899 6015658 6015657 6015656 6015660 6015651 6015650 6015649 6015648 6015655 6015654 6015652 6015833 6015839 6015836 6015830 6015829 6007626 6015817 6015823 6015822 6007629 6015821 6015820 6007628 6015811 6015810 6015809 6015808 6015815 6015812 6015857 6015861 6015860 6015851 6007657 6017896 6015848 6015852 6015843 6015842 6015841 6015845 6015844 6101789 6015769 6101790 6101785 6015775 6130456 6015773 6101786 6015761 6015760 6015765 6015755 6015753 6015759 6015745 6116103 6015807 6019902 6019901 6015805 6015793 6017840 6015797 6015784 6116137 6015791 6116136 6017838 6015790 6015778 6015776 6130465 6015782 6015781 6015780 6083572 6083573 6083574 6083575 6083569 6083570 6083571 6083472 6019978 6019980 6083461 6017983 6016091 6016090 6016089 6016088 6016095 6016094 6016093 6016092 6016083 6016082 6016081 6016080 6016087 6016085 6016074 6016073 6016079 6016078 6016077 6016076 6016067 6016066 6016065 6016071 6016070 6016069 6016068 6016123 6016120 6016127 6016126 6016125 6016124 6016115 6016114 6016113 6016112 6016119 6016117 6016107 6016104 6016111 6016110 6016109 6016108 6016098 6016096 6106141 6016031 6016057 6016056 6016061 6106166 6016055 6016043 6016042 6016041 6016040 6016044 6016035 6016034 6016033 6016032 6106145 6016039 6016038 6016037 6016036 6114525 6114524 6118605 6118604 6118606 6016206 6118600 6118602 6016195 6118597 6020290 6118596 6016193 6118599 6118598 6016199 6118595 6100223 6016255 6016243 6079732 6016242 6079733 6016241 6016240 6016245 6016244 6079731 6016234 6016233 6016239 6016231 6016228 6118559 6073488 6016140 6016130 6016129 6118584 6016347 6085981 6016346 6085982 6016345 6085983 6016351 6085977 6085978 6085979 6016337 6016336 6016343 6016342 6016341 6016340 6016331 6016330 6016329 6016328 6016335 6016333 6016332 6016323 6016322 6016321 6016327 6016326 6016325 6016379 6016377 6016376 6016383 6016382 6016381 6016380 6016370 6016374 6016372 6016360 6016367 6016365 6016364 6016355 6085984 6085985 6085986 6087952 6087948 6087949 6087950 6087951 6087945 6087947 6016314 6016313 6016312 6016319 6016318 6016316 6014263 6016310 6016309 6016308 6014248 6016303 6087976 6016302 6014253 6014244 6016475 6016474 6016473 6018521 6016472 6018520 6016479 6016467 6016466 6016464 6016471 6133200 6016470 6018517 6016459 6133197 6016458 6016457 6016456 6016463 6016462 6133195 6016461 6016460 6018508 6016450 6016449 6016448 6016455 6016454 6133184 6016453 6016452 6018555 6018554 6016505 6018553 6018557 6016498 6030837 6133239 6016496 6133238 6016500 6016491 6016490 6030829 6016488 6016495 6016494 6028781 6016492 6016482 6016481 6016480 6016487 6016484 6030819 6016411 6016410 6016409 6016415 6016414 6016413 6016412 6016400 6016407 6016406 6016394 6016392 6016399 6016398 6016397 6016396 6016386 6016384 6016391 6016390 6016389 6016388 6016443 6133181 6016442 6133180 6016441 6133183 6016440 6133182 6016447 6133177 6016446 6016445 6133179 6016444 6133178 6016435 6016434 6016432 6016439 6016438 6016437 6016436 6016424 6016431 6016419 6016418 6016417 6016416 6016423 6016422 6016603 6016607 6016605 6016604 6018635 6018637 6018636 6016635 6016632 6018687 6018686 6133368 6016638 6018685 6016637 6018684 6016636 6133364 6016626 6133367 6016625 6133366 6133361 6133360 6133363 6016629 6133362 6016619 6133359 6133358 6016623 6133261 6018563 6018562 6018561 6018565 6018564 6116925 6116924 6116926 6116921 6116920 6116923 6116922 6116917 6116916 6116919 6116918 6116913 6116912 6116915 6116914 6116909 6133295 6116911 6116910 6116905 6016730 6084312 6016733 6084315 6084308 6084309 6084310 6016721 6084311 6016725 6084307 6016715 6016714 6016713 6016718 6016717 6016711 6016709 6016708 6016763 6016761 6016666 6018713 6016665 6018699 6018698 6018697 6018691 6018689 6018695 6018694 6018693 6018692 6016698 6016697 6016703 6131545 6131544 6131541 6131540 6131543 6131542 6131537 6131536 6131539 6131538 6131533 6131535 6131534 6016835 6016833 6016838 6016836 6020984 6131577 6131576 6131579 6131578 6131573 6020979 6131572 6131575 6020977 6131574 6020976 6131571 6020974 6020973 6020961 6020966 6020965 6131485 6131487 6131486 6131481 6016799 6016787 6016789 6016827 6016825 6016824 6016829 6016816 6016821 6016811 6016810 6016808 6016801 6016807 6010843 6010847 6080471 6080464 6010838 6100946 6080463 6107133 6006779 6107135 6107128 6006782 6107130 6006770 6006775 6006774 6006773 6017006 6107036 6107033 6107034 6107029 6107031 6107030 6107025 6107027 6107022 6107016 6107015 6006718' in boolean mode)
  AND tb_account_optimist.cid > -1
GROUP BY tb_account_optimist.cid
LIMIT 19000 , 1000;
```

account_id推到右表tb_account_info，没用到该字段相关的索引，sql耗时7.06 sec

tb_account_optimist查出：114521  (0.75 sec)

tb_account_info查出：51085  (0.29 sec)

适合非index join，并发查左右表，去掉拼in的额外开销，去掉右表account_id in(xxx)的filter开销，列式执行，预计2-3s。

```cpp
 select tb_account_indicator.fc_day_avg_click_pay AS fc_day_avg_click_pay,
       tb_account_indicator.last_renew_date      AS last_renew_date,
       tb_account_indicator.sf_sec_name          AS sf_sec_name,
       tb_account_indicator_hour.credit_level    AS credit_level,
       tb_account_indicator_hour.is_true_name    AS is_true,
       tb_account_indicator_hour.total_balance   AS total_balance,
       tb_account_info.account_id                AS account_id,
       tb_account_info.account_name              AS acct_name,
       tb_account_info.company_name              AS company_name,
       tb_account_info.ustatid                   AS acct_status,
       tb_account_info.website                   AS website_url
FROM tb_account_info
         LEFT JOIN tb_account_indicator ON tb_account_info.account_id = tb_account_indicator.account_id
         LEFT JOIN tb_account_indicator_hour ON tb_account_info.account_id = tb_account_indicator_hour.account_id
WHERE 1 = 1
  AND match(tb_account_info.position_id) against('6019107' in boolean mode)
ORDER BY tb_account_indicator.fc_day_avg_click_pay DESC
LIMIT 0 , 100;
```

tb_account_info用position_id索引得到513565条account_id，SQL总耗时16.93 sec  （tb_account_indicator 4kw，tb_account_indicator_hour 2kw）

只能走index join，需要把account_id推到tb_account_indicator_hour和tb_account_indicator

```cpp
SELECT SUM(tb_account_optimist.cash_quarter) AS opt_cash_quarter_3 , 
        tb_account_optimist.cid AS opt_cid_3 , 
        tb_account_optimist.cname AS opt_cname_3 , 
        tb_account_optimist.cust_cash_quarter_days AS opt_cash_quarter_days_3 , 
        tb_cust_label.level AS cust_level_3 , 
        tb_task_optimist.expire_time AS opt_expire_time_3 , 
        tb_task_optimist.task_id AS opt_task_id_3 , 
        tb_task_optimist.task_status AS opt_task_status_3 
FROM tb_task_optimist 
        LEFT JOIN tb_account_optimist ON tb_task_optimist.cid = tb_account_optimist.cid 
        LEFT JOIN tb_account_info ON tb_account_optimist.account_id = tb_account_info.account_id 
        LEFT JOIN tb_cust_label ON tb_task_optimist.cid = tb_cust_label.cid 
 WHERE 1 = 1 
         AND tb_task_optimist.assign_time >='2023-10-30 00:00:00' 
         AND tb_task_optimist.rule_classic_id in ('143','151','159') 
         AND tb_task_optimist.task_status in ('0','1') 
         AND match(tb_account_info.position_id) against ('6130387' in boolean mode) 
GROUP BY tb_account_optimist.cid 
LIMIT 0 , 20
```

SQL总耗时4.3s

tb_task_optimist (where条件：idx_rule_classic_id )

tb_account_optimist ( on条件，idx_cid， 表总行数114521）

tb_account_info （where条件：position_id）

tb_cust_label  ( on条件，primarykey，表总行数98826）

