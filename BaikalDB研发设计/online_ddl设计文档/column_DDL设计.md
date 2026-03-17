# column DDL设计

## 一、需求

功能需求：实现表内列按照条件进行复制，e.g: alter table metawordindex modify column set metaword_release=metaword,metawordid_release=metawordid where metaword!=metaword_release;

性能需求：数据量470亿数据期望5小时处理完成。

其他需求：

   - 不影响正常读写

   - 不支持修改索引列

   - 支持多列复制

   - 支持查看最近一次操作执行结果

```sql
CREATE TABLE `metawordindex` (
  `wordid` bigint(20) unsigned NOT NULL,
  `metaword` char(40) CHARACTER SET gbk COLLATE gbk_bin  NULL COMMENT '关键词字面元数据',
  `metaword_exp` char(40) CHARACTER SET gbk COLLATE gbk_bin  NULL COMMENT '实验元数据',
  `metaword_release` char(40) CHARACTER SET gbk COLLATE gbk_bin  NULL COMMENT '稳定元数据',
  `metawordid` bigint(20) unsigned  NULL COMMENT '关键词字面元数据id_迭代版本',
  `metawordid_exp` bigint(20) unsigned  NULL COMMENT '关键词字面元数据id_实验版本',
  `metawordid_release` bigint(20) unsigned  NULL COMMENT '关键词字面元数据id_稳定版本',
  PRIMARY KEY (`wordid`)
)
```

## 二、方案设计

sql语法：

```sql
ALTER TABLE table_name MODIFY COLUMN
    SET assignment_list
    [WHERE where_condition_for_col_name1,where_condition_for_col_name2,...]
assignment:
    col_name = value

assignment_list:
    assignment [, assignment] ...
    
alter table t1 modify column set column2=column1,column4=column3 where column1!=column2,column4!=column3;
```

assignment_list分别按照where_condition_for_col_name的条件进行更新

复用索引ddl流程：

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/online_ddl%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3/resources/column_DDL%E8%AE%BE%E8%AE%A1_image_001.png)

步骤：

1. 发送copy字段的命令到meta，alter table t1 modify column set column2=column1,column4=column3 where column1!=column2;

2. meta生成column ddl任务，复用index ddl流程，状态从WRITE_LOCAL开始，meta选取db实例分发任务

3. db执行column ddl任务，逻辑与index ddl类似，100条一个batch，返回最大的record用于路由和扫描，直到整个region任务完成

gflags_single_table_ddl_max_concurrent控制ddl并发度，column ddl的并发度是index ddl的10倍

## 三、效果

show ddlwork table_name region; // 查看ddl region执行情况

show ddlwork table_name column; // 查询ddl整体进度

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/online_ddl%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3/resources/column_DDL%E8%AE%BE%E8%AE%A1_image_002.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/online_ddl%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3/resources/column_DDL%E8%AE%BE%E8%AE%A1_image_003.png)

