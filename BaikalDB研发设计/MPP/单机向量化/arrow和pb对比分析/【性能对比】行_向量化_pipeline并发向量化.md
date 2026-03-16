# 【性能对比】行、向量化、pipeline并发向量化

# 一、大SQL场景

测试sql：

```sql
select * from test_daily_db.offline_binlog_backup_test_daily a join test_daily_db.offline_binlog_backup_test_daily b on a.wordid=b.wordid where a.wordid<9431753 and b.wordid<9431753 limit 10; 

select * from test_daily_db.offline_binlog_backup_test_daily a join test_daily_db.offline_binlog_backup_test_daily b on a.wordid=b.wordid where a.wordid<61469406 and b.wordid<61469406 limit 10; 
```

表有string，目前走basicjoin

### 1、单sql测试

### 2、多sql压测

# 二、小SQL场景

### 1、单sql测试

测试sql：

```sql
select * from test_daily_db.offline_binlog_backup_test_daily where wordid<26899 and metawordid=5172;

扫描1025行返回1行
```

### 2、多sql压测

