# CRM&文鸾线下性能测试

# acero单测性能：

⬆️ 左右两表都是两列int64，后续发现如果是多列，且有largebinary，性能会差很多，原因：

- 有largebinary，不走swissjoin，走basehashjoin（hash表用的std::unorderedmultimap，且会编码右表所有列。。。）

# acero对比velox：

pvback

# CRM:

```sql
SELECT  DISTINCT tb_cust_info.add_time AS cust_add_time , tb_cust_info.audit_status_enum AS audit_status_enum , tb_cust_info.city_id AS cust_city_id , tb_cust_info.country_id AS country_id , tb_cust_info.cust_belong_company AS cust_belong_company , tb_cust_info.cust_short_name AS cust_short_name , tb_cust_info.dev_status AS dev_status , tb_cust_info.expire_time AS expire_time , tb_cust_info.hint_source_1 AS hint_source_1 , tb_cust_info.hint_source_2 AS hint_source_2 , tb_cust_info.id_cust AS id_cust , tb_cust_info.identity_cust_code AS identity_cust_code , tb_cust_info.is_exist_opp AS is_exist_opp , tb_cust_info.last_connected_upd_time AS last_connected_upd_time , tb_cust_info.last_not_connected_upd_time AS last_not_connected_upd_time , tb_cust_info.name AS name , tb_cust_info.op_type AS op_type , tb_cust_info.protect_id AS protect_id , tb_cust_info.protect_pos_ids AS protect_pos_ids , tb_cust_info.protect_time AS protect_time , tb_cust_info.protect_type AS protect_type , tb_cust_info.protect_ucids AS protect_ucids , tb_cust_info.province_id AS cust_province_id , tb_cust_info.sign_type AS sign_type , tb_cust_info.storage_type AS storage_type , tb_cust_info.system_id AS system_id , tb_cust_info.trade1_52_id AS trade1_52_id , tb_cust_info.trade2_52_id AS trade2_52_id , tb_cust_info.type_enum AS type_enum , tb_cust_info.unit_id AS unit_id , tb_cust_info.upd_time AS cust_upd_time , tb_cust_info.valid_status AS valid_status , tb_cust_info.verify_status AS cust_verify_status , tb_cust_info.zipcode AS zipcode
FROM tb_cust_info
LEFT JOIN tb_cust_loss_dependences_history
ON tb_cust_info.id_cust = tb_cust_loss_dependences_history.id_cust
WHERE 1 = 1  AND tb_cust_info.system_id = 1
AND tb_cust_loss_dependences_history.depen_his_protect_status in (6,7)
ORDER BY tb_cust_info.protect_time DESC LIMIT 0 , 20
```

```sql
SELECT DISTINCT tb_cust_info.id_cust
FROM tb_cust_info
LEFT JOIN tb_cust_loss_dependences_history
ON tb_cust_info.id_cust = tb_cust_loss_dependences_history.id_cust
WHERE 1 = 1  AND tb_cust_info.system_id = 1
AND tb_cust_loss_dependences_history.depen_his_protect_status in (6,7)
ORDER BY tb_cust_info.protect_time DESC 
LIMIT 0 , 20
```

# 文鸾

doris性能参考：

## case1: count(*)

```sql
select count(distinct concat(
    t3.date_flag ,
    tb_acs_post_cust_rel.contract_no ,
    tb_acs_post_cust_rel.cust_name ,
    t1.prodline_name ,
    t3.prodline_name_2nd ,
    t3.consumption_type ,
    t1.no_stand_resources ,
    t1.no_stand_channel ,
    t2.sales_manager_name ,
    t2.sales_manager_group_name ,
    t2.customer_crm_alb_code
))
FROM t3
JOIN t4 as tb_acs_post_cust_rel
     ON t3.post_key_1 = tb_acs_post_cust_rel.post_key_1
LEFT JOIN t1
     ON t3.post_key_1 = t1.post_key_1
LEFT JOIN t2
    ON t3.post_key_2 = t2.post_key_2
WHERE t3.start_date >= '2023-09-01' AND t3.start_date <= '2023-09-30'
      AND t3.prodline_name_2nd IN ('ald_pc_psp','fc','ald_wise_psp','fc_ald','fc_repay','hao123','ald_cpc_wise_psp','ald_cpc_pc_psp','fctz_psp','fc_ald_cpt','zdsp_feed_gd','third_dsp_t1','feed_ald','third_dsp_t2','aqy','feed_cpc','feed_cpm','huihe_cpt','zdsp_wxkp','zdsp_feed_fhy','third_dsp_psp','udp_cpt','ppqj','ppxz','ppmp','sl','bs','feed_gd','powerlink_pic_wise','grrz','fc_jp','powerlink_video_wise','psp_jp_hy','jp_hy','powerlink_baike_wise','jp_jj','feed_gd_psp','powerlink_web_pc','landmark','landmark_sme_psp','powerlink_web_wise','ystg_hy_rzhx','pic','feed_rzhx','powerlink','zsyx','bdkp','gw_powerlink','yqyx','aff','bdxy','blht','core_notuiguang_other','bt_sjzs','fc_psp','lxb','zdsp','dxx_rzhx','lm','dxx_rzhx_cpt','wx','dxx_rzhx_db','yj','acg','dxx_nrst_yxb','jmx','fin_extra','bt_psp','psp_yjpf','bt_wise_psp','core_other','aldtg_sme','zygh','fc_bhds','feed_bhds','adx_track')
      AND tb_acs_post_cust_rel.dim_node_id IN (6028836)
```

## case2: 业绩汇总值

--COALESCE(cast(sum(cash_amount_1d) / 100000 AS decimal(20,2)) ,0)

```sql
SELECT sum(cash_amount_1d) / 100000  AS performance
FROM
    (SELECT post_key_1 ,
         cash_amount_1d
    FROM t3
    WHERE start_date >= '2023-09-30'
            AND start_date <= '2023-09-30'
            AND prodline_name_2nd IN ( 'ald_pc_psp' , 'fc' , 'ald_wise_psp' , 'fc_ald' , 'fc_repay' , 'hao123' , 'ald_cpc_wise_psp' , 'ald_cpc_pc_psp' , 'fctz_psp' , 'fc_ald_cpt' , 'zdsp_feed_gd' , 'third_dsp_t1' , 'feed_ald' , 'third_dsp_t2' , 'aqy' , 'feed_cpc' , 'feed_cpm' , 'huihe_cpt' , 'zdsp_wxkp' , 'zdsp_feed_fhy' , 'third_dsp_psp' , 'udp_cpt' , 'ppqj' , 'ppxz' , 'ppmp' , 'sl' , 'bs' , 'feed_gd' , 'powerlink_pic_wise' , 'grrz' , 'fc_jp' , 'powerlink_video_wise' , 'psp_jp_hy' , 'jp_hy' , 'powerlink_baike_wise' , 'jp_jj' , 'feed_gd_psp' , 'powerlink_web_pc' , 'landmark' , 'landmark_sme_psp' , 'powerlink_web_wise' , 'ystg_hy_rzhx' , 'pic' , 'feed_rzhx' , 'powerlink' , 'zsyx' , 'bdkp' , 'gw_powerlink' , 'yqyx' , 'aff' , 'bdxy' , 'blht' , 'core_notuiguang_other' , 'bt_sjzs' , 'fc_psp' , 'lxb' , 'zdsp' , 'dxx_rzhx' , 'lm' , 'dxx_rzhx_cpt' , 'wx' , 'dxx_rzhx_db' , 'yj' , 'acg' , 'dxx_nrst_yxb' , 'jiamengxing' , 'fin_extra' , 'bt_psp' , 'psp_yjpf' , 'bt_wise_psp' , 'core_other' , 'aldtg_sme' , 'zygh' , 'fc_bhds' , 'feed_bhds' , 'adx_track' ) ) t5
JOIN
    (SELECT post_key_1
    FROM t4
    WHERE dim_node_id IN ( 6028836 )
    ) tb_acs_post_cust_rel
    ON t5.post_key_1 = tb_acs_post_cust_rel.post_key_1
```

## case3：

```sql
with dws_cust_orderrow_uc_prodline_1d as ( 
    SELECT post_key_1, post_key_2, orderrow_id,date_flag,start_date,contract_no, agent_name, agent_group_name,agent_alb_code,prodline_name_2nd,
           cash_amount_1d,consumption_type
    FROM dws_cust_orderrow_uc_prodline_1d
    WHERE start_date >= '2023-09-01' AND start_date <= '2023-09-30'
    AND prodline_name_2nd IN ( 'ald_pc_psp', 'fc', 'ald_wise_psp','fc_ald','fc_repay','hao123', 'ald_cpc_wise_psp','ald_cpc_pc_psp','fctz_psp','fc_ald_cpt','zdsp_feed_gd','third_dsp_t1','feed_ald', 'third_dsp_t2','aqy','feed_cpc','feed_cpm','huihe_cpt','zdsp_wxkp','zdsp_feed_fhy','third_dsp_psp','udp_cpt','ppqj','ppxz','ppmp','sl','bs','feed_gd','powerlink_pic_wise','grrz','fc_jp','powerlink_video_wise','psp_jp_hy','jp_hy','powerlink_baike_wise','jp_jj','feed_gd_psp','powerlink_web_pc','landmark','landmark_sme_psp','powerlink_web_wise','ystg_hy_rzhx','pic','feed_rzhx','powerlink','zsyx','bdkp','gw_powerlink','yqyx', 'aff','bdxy','blht', 'core_notuiguang_other','bt_sjzs','fc_psp','lxb','zdsp','dxx_rzhx','lm','dxx_rzhx_cpt','wx','dxx_rzhx_db','yj','acg','dxx_nrst_yxb', 'jiamengxing','fin_extra','bt_psp','psp_yjpf','bt_wise_psp','core_other','aldtg_sme','zygh','fc_bhds','feed_bhds','adx_track' ) 
),rel as (
    select cust_id,cust_name,cust_trade_id_1st,cust_trade_name_1st,cust_trade_id_2nd,cust_trade_name_2nd
    from dws_cust_imanager_orderrow_uc_dimnode_1d
    group by cust_id,cust_name,cust_trade_id_1st,cust_trade_name_1st,cust_trade_id_2nd,cust_trade_name_2nd
),result as (
    select  a.start_date,a.date_flag, b.contract_no,null as frame_policy_no,null cust_name, null consume_advertiser_name, null cust_trade_name_1st,
            null cust_trade_name_2nd,null agent_name,null agent_group_name, null agent_alb_code,null prodline_name,
            coalesce(a.prodline_name_2nd,'') as prodline_name_2nd,
            null as consumption_type, null sale_policy_name,null no_stand_resources,null invest_project,null no_stand_channel,null sales_groups_name,
            null sales_manager_name,null sales_manager_group_name, null channel_manager_name,null channel_group_name,null whole_case_ims_manage_name,
            null whole_case_ims_group_name,null customer_crm_alb_code,b.cust_id,b.cust_trade_id_1st,b.cust_trade_id_2nd,
            SUM(cash_amount_1d) AS performance
    from dws_cust_orderrow_uc_prodline_1d a 
    inner join ( SELECT post_key_1,contract_no,cust_id,cust_trade_id_1st,cust_trade_id_2nd
                FROM dws_cust_imanager_orderrow_uc_dimnode_1d
                where dim_node_id = 6028836
                and orderrow_id = 0
                ) b 
    on a.post_key_1 = b.post_key_1
    where a.orderrow_id = 0
    group by 
        a.start_date,a.date_flag,b.contract_no,a.prodline_name_2nd,b.cust_id,b.cust_trade_id_1st,b.cust_trade_id_2nd
    union all 
    select 
        a.start_date,
        a.date_flag,
        coalesce(b.contract_no,'0'),
        coalesce(frame_policy_no,''),
        coalesce(b.cust_name,''),
        coalesce(consume_advertiser_name,''),
        coalesce(cust_trade_name_1st,''),
        coalesce(cust_trade_name_2nd,''),
        coalesce(a.agent_name,''),
        coalesce(a.agent_group_name,''),
        coalesce(a.agent_alb_code,''),
        coalesce(x.prodline_name,''),
        coalesce(a.prodline_name_2nd,''),
        a.consumption_type,
        coalesce(x.sale_policy_name,''),
        coalesce(x.no_stand_resources,''),
        coalesce(x.invest_project,''),
        coalesce(x.no_stand_channel,''),
        coalesce(x.sales_groups_name,''),
        coalesce(sales_manager_name,''),
        coalesce(sales_manager_group_name,''),
        coalesce(channel_manager_name,''),
        coalesce(channel_group_name,''),
        coalesce(whole_case_ims_manage_name,''),
        coalesce(whole_case_ims_group_name,''),
        coalesce(customer_crm_alb_code,''),
        -1 as cust_id,
        null as cust_trade_id_1st,
        null as cust_trade_id_2nd,
        SUM(cash_amount_1d) AS performance
    from dws_cust_orderrow_uc_prodline_1d a 
    INNER JOIN ( SELECT post_key_1,contract_no,cust_name,cust_trade_name_1st,cust_trade_name_2nd
                FROM dws_cust_imanager_orderrow_uc_dimnode_1d
                where dim_node_id = 6028836 
                and orderrow_id != 0
                ) b ON a.post_key_1 = b.post_key_1
    LEFT JOIN ( SELECT post_key_1,frame_policy_no,prodline_name,sale_policy_name,no_stand_resources,invest_project,no_stand_channel,sales_groups_name                                                
                    FROM dws_cust_ka_orderrow_sale_trait_1d
                    GROUP BY post_key_1,frame_policy_no,prodline_name,sale_policy_name,no_stand_resources,invest_project,no_stand_channel,sales_groups_name 
              ) x ON a.post_key_1 = x.post_key_1 
    left join dws_cust_ka_orderrow_uc_sale_trait_1d c 
                on a.post_key_2 = c.post_key_2 
    where a.orderrow_id != 0
    GROUP BY a.start_date,a.date_flag,b.contract_no,frame_policy_no,b.cust_name, consume_advertiser_name,a.agent_name,a.agent_group_name,a.agent_alb_code,
             x.prodline_name,a.prodline_name_2nd,a.consumption_type,x.sale_policy_name,x.no_stand_resources,x.invest_project,x.no_stand_channel,x.sales_groups_name,
             sales_manager_name,sales_manager_group_name,channel_manager_name,channel_group_name,whole_case_ims_manage_name,whole_case_ims_group_name,cust_trade_name_1st,
             cust_trade_name_2nd,customer_crm_alb_code
)
-- select count(*) from result
,result_data as (
    select  start_date,date_flag,contract_no,frame_policy_no,cust_name,consume_advertiser_name,cust_trade_name_1st,cust_trade_name_2nd,agent_name,agent_group_name,
            agent_alb_code,prodline_name,prodline_name_2nd,sale_policy_name,no_stand_resources,invest_project,no_stand_channel,sales_groups_name,sales_manager_name,
            sales_manager_group_name,channel_manager_name,channel_group_name,whole_case_ims_manage_name,whole_case_ims_group_name,customer_crm_alb_code,cust_id,
            cust_trade_id_1st,cust_trade_id_2nd,performance 
    from result
    ORDER BY date_flag DESC, contract_no DESC
    LIMIT 10 offset 8000000 -- 5404840
)

 
  
    
select 
start_date,date_flag,contract_no,frame_policy_no,b.cust_name,consume_advertiser_name,b.cust_trade_name_1st,b.cust_trade_name_2nd,agent_name,agent_group_name,agent_alb_code,prodline_name,prodline_name_2nd,sale_policy_name,no_stand_resources,invest_project,no_stand_channel,sales_groups_name,sales_manager_name,sales_manager_group_name,channel_manager_name,channel_group_name,whole_case_ims_manage_name,whole_case_ims_group_name,customer_crm_alb_code
from result_data a 
left join rel b 
on a.cust_id = b.cust_id and a.cust_trade_id_1st = b.cust_trade_id_1st and a.cust_trade_id_2nd = b.cust_trade_id_2nd
where a.cust_id != -1

union all 

select 
start_date,date_flag,contract_no,frame_policy_no,cust_name,consume_advertiser_name,cust_trade_name_1st,cust_trade_name_2nd,agent_name,agent_group_name,agent_alb_code,prodline_name,prodline_name_2nd,sale_policy_name,no_stand_resources,invest_project,no_stand_channel,sales_groups_name,sales_manager_name,sales_manager_group_name,channel_manager_name,channel_group_name,whole_case_ims_manage_name,whole_case_ims_group_name,customer_crm_alb_code
from result_data a
where a.cust_id = -1
```

改写baikaldb支持的sql，不支持coalesce(改成if(xxx is null, '', xxx))，with(改成子查询）

with子查询：

with子查询多次复用，直接翻译baikaldb性能太差。。。

![图片](resources/CRM_文鸾线下性能测试_image_001.png)

优化方向：

- 支持并行（预计只能优化部分场景）

- 支持hint，强制走no index join/index join

- 支持with，子查询复用？（一份数据构建多个sourceNode）

