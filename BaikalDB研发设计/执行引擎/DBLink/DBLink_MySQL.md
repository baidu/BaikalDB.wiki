# DBLink MySQL

# 背景

- 某些业务数据分布在BaikalDB和Mysql中，需要进行BaikalDB数据和Mysql数据的混合查询；为避免数据迁移或导出消耗的资源和人力，BaikalDB需要支持访问Mysql数据功能（*DBLink*）。

# 架构

```sql
SELECT baikaldb_tbl.col1, mysql_tbl.col2
FROM baikaldb_tbl
JOIN mysql_tbl
ON baikaldb_tbl.id = mysql_tbl.id
WHERE baikaldb_tbl.col3 > 0 and mysql_tbl.col4 > 0;
```

## DDL

- Client在BaikalDB建立Mysql DBLink表

   - Step1: Client发送DDL请求到Baikaldb；

      - **不支持schema变更**

   - Step2: Baikaldb发送请求到BaikalMeta；

      - Step2.1: BaikalMeta访问Mysql获取Schema信息；

         - 只需要获取列信息，不需要索引等其他信息；

      - Step2.2: BaikalMeta存储Schema信息；

   - Step3: BaikalMeta（*Leader*）定期访问Mysql更新内存中的Schema；

## DML

- Client在BaikalDB查询Mysql DBlink表

   - Step1: Client发送DML请求到Baikaldb；

      - **只支持读请求，SELECT/UNION/PREPARE**

   - Step2: Baikaldb访问BaikalStore获取DML请求中存储在BaikalStore中的数据；

   - Step3: Baikaldb访问Mysql获取DML请求中存储在Mysql中的数据；

   - Step4: Baikaldb处理BaikalStore和Mysql的数据后，返回Client；

# 升级点

- Mysql DBLink表结构

- BaikalMeta定时更新Mysql表Schema

- Baikaldb查询Mysql

   - 短连接

   - 查询优化

      - 谓词下推

      - Limit下推

   - 请求构造与返回数据处理

# 具体方案

## Mysql DBLink表结构

```sql
CREATE TABLE `tbl_dblink_mysql` () 
ENGINE=Dblink 
COMMENT='{
    "dblink_info": {
        "type":"LT_MYSQL",
        "addr":"bns or ip_port",
        "username":"xx",
        "password":"xx",
        "database_name":"testDB",
        "table_name":"tbl_dblink_mysql"
        "charset": "GBK"
    }
}';
```

- Mysql表的table_id直接使用Mysql DBLink表的table_id，共用一个TableInfo；

- Mysql DBLink表不支持包含字段

   - 原因: Mysql表的字段会填充到Mysql DBLink表的TableInfo中，避免引起歧义；

## BaikalMeta定时更新Mysql表元信息

- Leader间隔FLAGS_baikal_heartbeat_interval_us访问Mysql更新表元信息；

   - DESC db.tbl;

## Baikaldb查询Mysql

## 短连接

```cpp
// message MysqlInfo {
//    optional bytes addr = 1;
//    optional bytes username = 2;
//    optional bytes password = 3;
//    optional bytes database_name = 4;
//    optional bytes table_name = 5;
//    optional Charset charset = 6; // 连接字符集
// };

class MysqlInteract {
public:
    MysqlInteract();
    virtual ~MysqlInteract();
    
    int open(const pb::MysqlInfo& mysql_info);
    int query(const std::string& query, baikal::client::ResultSet* result);
    
private:
    std::unique_ptr<baikal::client::MysqlShortConnection> _mysql_conn;
};
```

- 开启流式读（[*https://dev.mysql.com/doc/c-api/8.4/en/mysql-use-result.html*](https://dev.mysql.com/doc/c-api/8.4/en/mysql-use-result.html)）

- MemTracker进行内存控制，避免OOM；

## 查询优化

- 谓词下推

- LIMIT下推

## 请求构造与返回数据处理

- 步骤

   - Step1: 构造请求SQL；

      - SELECT field1, field2 FROM tbl WHERE field3 > 0  AND field4  > 0 LIMIT 3;

   - Step2: 短连接访问Mysql；

   - Step3: 将Mysql返回结果填充到MemRow中；

```cpp
// message ScanNode {
//    optional MysqlInfo mysql_info = 18; // 记录Mysql连接信息
// };

class ExprNode {
public:
    // @brief 将ExprNode转化成sql
    // @param slotid_fieldname_map: slotid到fieldname映射，用于SlotRef生成字符串
    virtual std::string to_string(/*slotid_fieldname_map*/);
};

class MysqlScanNode : public ScanNode {
public:
    virtual int init(const pb::PlanNode& node) override;
    virtual int open(RuntimeState* state) override;
    virtual int build_arrow_declaration(RuntimeState* state);
    virtual int get_next(RuntimeState* state, RowBatch* batch, bool* eos) override;
    virtual void close(RuntimeState* state) override;
private:
    // @brief 构造传送到Mysql的查询语句
    int construct_sql(std::string& sql);
private:
    MysqlInteract _mysql_interact;
    baikal::client::ResultSet _mysql_result;
    // <outer_slot_id, inner_column_id>，构造sql时生成，MemRow赋值时进行内外层映射
    std::map<int32_t, int32_t> _slot_column_mapping;
};

int MysqlScanNode::construct_sql() {
    // Step1: 根据TupleDescriptor，获取SELECT Field
    // Step1.1: 生成SELECT Field
    std::vector<std::string> select_fields;
    // Step1.2: 生成select字段和tuple slot的映射关系
    std::map<int32_t, int32_t> slot_column_mapping;
 
    // Step2: 生成where过滤条件，如果父节点是WHERE_FILTER_NODE/TABLE_FILTER_NODE，则获取表达式并下推；
    std::vector<ExprNode*> filter_exprs;
    std::vector<std::string> filters;
    for (auto* expr : filter_exprs) {
        filters.emplace_back(expr->to_string(/*slotid_fieldname_map*/));
    }
    
    // Step3: 生成LIMIT
    int limit;
    
    // Step4: 构造sql
    std::string sql = "SELECT ";
    for (int i = 0; i < select_fields.size(); ++i) {
        sql += select_fields[i];
        if (i != select_fields.size() - 1) {
            sql += ",";
        }
    }
    sql += " FROM ";
    sql += tbl;
    sql += " WHERE ";
    for (int i = 0; i < filters.size(); ++i) {
        sql += filters[i];
        if (i != filters.size() - 1) {
            sql += " AND ";
        }
    }
    if (limit >= 0) {
        sql += " LIMIT ";
        sql += std::to_string(limit);
    }
    return sql;
}

int MysqlScanNode::get_next(RuntimeState* state, RowBatch* batch, bool* eos) {
    pb::TupleDescriptor* tuple_desc = state->get_tuple_desc(_tuple_id);
    MemRowDescriptor* mem_row_desc = state->mem_row_desc();
    while (_mysql_result.next()) {
        // Batch分批获取
        std::unique_ptr<MemRow> mem_row = mem_row_desc->fetch_mem_row();
        for (const auto& [outer_slot_id, inner_column_id] : _slot_column_mapping) {
            const char* mysql_field_val = _mysql_result.get_value(inter_column_id);
            if (mysql_field_val == nullptr) {
                return -1
            }
            const pb::SlotDescriptor& slot_desc = tuple_desc->slots(outer_slot_id - 1);
            ExprValue expr_value(slot_desc.slot_type(), *mysql_field_val);
            outer_row->set_value(slot_desc.tuple_id(), slot_desc.slot_id(), expr_value);
        }
        batch->move_row(std::move(mem_row));
    }
    *eos = true;
    return 0;
}
```

- get_next()逻辑类似DualScanNode::get_next()，将Mysql查询返回结果根据slot_column_mapping填充到MemRow中；

## 注意点

## 不支持

- MPP

- FULL_EXPORT

- 事务

## 不需要做

- 索引选择、路由选择

## 其他

- 代码中进行RocksdbScanNode类型转化的位置不变动，只在SelectManagerNode::open()中做MysqlScanNode特殊处理；

- 支持列式执行；

# 测试

## 测试点

- 行存

- 列存

- 日期字段类型sql/日期函数类型sql/cast函数表示sql

- 包含引号、斜杠等表达式的sql

- 复杂sql

## 参考

```cpp
/*建表*/
mysql -h10.12.187.120 -P3306 -Dxlkdb -uxlk -p
mysql -h10.24.3.98 -P9760 -Dxlkdb -uxlk -p 

CREATE TABLE `tbl_dblink_mysql` (
  `id` bigint(21) NOT NULL DEFAULT '0',
  `col1` bigint(21) NOT NULL DEFAULT '0',
  `col2` bigint(21) NOT NULL DEFAULT '0',
  `col3` bigint(21) NOT NULL DEFAULT '0',
  `col4` varchar(1024) NOT NULL DEFAULT 'test',
  PRIMARY KEY (`id`)
);

insert into tbl_dblink_mysql values (1,11,111,1111,'test1');
insert into tbl_dblink_mysql values (2,22,222,2222,'test2');
insert into tbl_dblink_mysql values (3,33,333,3333,'test3');
insert into tbl_dblink_mysql values (4,44,444,4444,'test4');
insert into tbl_dblink_mysql values (5,55,555,5555,'test5');
insert into tbl_dblink_mysql values (6,66,666,6666,'test6');
insert into tbl_dblink_mysql values (7,77,777,7777,'test7');
insert into tbl_dblink_mysql values (8,88,888,8888,'test8');
insert into tbl_dblink_mysql values (9,99,999,9999,'test9');
insert into tbl_dblink_mysql values (10,100,1000,10000,'test10');
insert into tbl_dblink_mysql values (11,100,1000,10000,'test10');
insert into tbl_dblink_mysql values (12,100,1000,10000,'test10');
insert into tbl_dblink_mysql values (13,100,1100,12000,'test13');
insert into tbl_dblink_mysql values (14,100,1200,11000,'test14');

CREATE TABLE `tbl_dblink_mysql_dname` (
  `id` bigint(21) NOT NULL DEFAULT '0',
  `col1` bigint(21) NOT NULL DEFAULT '0',
  `col2` bigint(21) NOT NULL DEFAULT '0',
  `col3` bigint(21) NOT NULL DEFAULT '0',
  `col4` varchar(1024) NOT NULL DEFAULT 'test',
  PRIMARY KEY (`id`)
);

insert into tbl_dblink_mysql_dname values (1,11,111,1111,'test1');
insert into tbl_dblink_mysql_dname values (2,22,222,2222,'test2');
insert into tbl_dblink_mysql_dname values (3,33,333,3333,'test3');

CREATE TABLE `tbl_dblink_mysql_new` (
    `id` bigint(21) NOT NULL AUTO_INCREMENT,
    `col1` boolean NOT NULL,
    `col2` tinyint NOT NULL,
    `col3` smallint NOT NULL,
    `col4` mediumint NOT NULL,
    `col5` int NOT NULL DEFAULT '0',
    `col6` bigint NULL,
    `col7` tinyint unsigned NOT NULL,
    `col8` smallint unsigned NOT NULL,
    `col9` int unsigned NOT NULL,
    `col10` mediumint unsigned NOT NULL,
    `col11` bigint unsigned NOT NULL,
    `col12` float NOT NULL,
    `col13` double NOT NULL,
    `col14` decimal(5,2) NOT NULL,
    `col15` decimal(5,2) unsigned NOT NULL,
    `col16` time NOT NULL,
    `col17` timestamp NOT NULL,
    `col18` date NOT NULL,
    `col19` datetime NULL,
    `col20` char(20) NOT NULL,
    `col21` varchar(1024) NOT NULL,
    `col22` text NOT NULL,
    `col23` tinytext NULL,
    `col24` mediumtext NOT NULL,
    `col25` longtext NULL,
    `col26` blob NOT NULL,
    `col27` tinyblob NULL,
    `col28` mediumblob NOT NULL,
    `col29` longblob NULL,
  PRIMARY KEY (`id`)
);

insert into tbl_dblink_mysql_new values (1,false,2,-3,4,5,6,7,8,9,10,11,12.7,13.7,-14.7,15.7,now(),now(),now(),now(),'char','varchar','text','tinytext','mediumtext','longtext','blob','tinyblob','mediumblob','longblob');
insert into tbl_dblink_mysql_new values (2,false,2,-3,4,5,6,7,8,9,10,11,12.7,13.7,-14.7,15.7,now(),now(),now(),now(),'char','varchar','text','tinytext','mediumtext','longtext','blob','tinyblob','mediumblob','longblob');
insert into tbl_dblink_mysql_new values (3,false,2,-3,4,5,6,7,8,9,10,11,12.7,13.7,-14.7,15.7,now(),now(),now(),now(),'char','varchar','text','tinytext','mediumtext','longtext','blob','tinyblob','mediumblob','longblob');
insert into tbl_dblink_mysql_new values (4,false,2,-3,4,5,NULL,7,8,9,10,11,12.7,13.7,-14.7,15.7,now(),now(),now(),now(),'char','varchar','text','tinytext','mediumtext','longtext','blob','tinyblob','mediumblob','longblob');
insert into tbl_dblink_mysql_new values (5,false,2,-3,4,5,6,7,8,9,10,11,12.7,13.7,-14.7,15.7,now(),now(),now(),now(),'char','varchar','text','tinytext','mediumtext','longtext','blob','tinyblob','mediumblob','longblob');

CREATE TABLE `tbl_dblink_mysql_invalid` (
    `id` bigint(21) NOT NULL AUTO_INCREMENT,
    `col1` boolean NOT NULL,
    `col2` tinyint NOT NULL,
    `col3` year NOT NULL,
    `col4` int NOT NULL,
    `col5` bit NOT NULL,
    `col6` int NOT NULL,
  PRIMARY KEY (`id`)
);

insert into tbl_dblink_mysql_invalid values (1,1,2,0,0,0,0);
insert into tbl_dblink_mysql_invalid values (2,1,2,0,0,0,0);
insert into tbl_dblink_mysql_invalid values (3,1,2,0,0,0,0);

CREATE TABLE `tbl_dblink_mysql_schema_change` (
    `id` bigint(21) NOT NULL AUTO_INCREMENT,
    `col1` boolean,
    `col2` tinyint NOT NULL,
  PRIMARY KEY (`id`)
);

insert into tbl_dblink_mysql_schema_change values (1,1,1);
insert into tbl_dblink_mysql_schema_change values (2,2,2);
insert into tbl_dblink_mysql_schema_change values (3,3,3);
insert into tbl_dblink_mysql_schema_change (id, col2) values (4, 4);

ALTER TABLE tbl_dblink_mysql_schema_change ADD COLUMN `col3` int NOT NULL DEFAULT '3';
ALTER TABLE tbl_dblink_mysql_schema_change ADD COLUMN `col4` int unsigned NOT NULL DEFAULT '4';
ALTER TABLE tbl_dblink_mysql_schema_change DROP COLUMN `col3`;
ALTER TABLE tbl_dblink_mysql_schema_change ADD COLUMN `col5` int NOT NULL DEFAULT '5';
ALTER TABLE tbl_dblink_mysql_schema_change ADD COLUMN `col3` int NOT NULL DEFAULT '6';
ALTER TABLE tbl_dblink_mysql_schema_change MODIFY COLUMN `col3` double NOT NULL DEFAULT '5';

ALTER TABLE tbl_dblink_mysql_schema_change ADD index idx_col2 (col2);
ALTER TABLE tbl_dblink_mysql_schema_change ADD index idx_col3 (col3);
ALTER TABLE tbl_dblink_mysql_schema_change DROP index idx_col2 ;

ALTER TABLE tbl_dblink_mysql_schema_change RENAME TO tbl_dblink_mysql_schema_change_rename;
ALTER TABLE tbl_dblink_mysql_schema_change_rename RENAME TO tbl_dblink_mysql_schema_change;

CREATE TABLE `tbl_dblink_mysql` (
) ENGINE=Dblink COMMENT='{
    "dblink_info": {
        "type":"LT_MYSQL", 
        "mysql_info": {
            "addr":"10.12.187.120:3306",
            "username":"xlk",
            "password":"",
            "database_name":"xlkdb",
            "table_name":"tbl_dblink_mysql",
            "charset":"GBK"}
        }
    }';

CREATE TABLE `tbl_dblink_mysql_ddname` (
) ENGINE=Dblink COMMENT='{
    "dblink_info": {
        "type":"LT_MYSQL", 
        "mysql_info": {
            "addr":"10.12.187.120:3306",
            "username":"xlk",
            "password":"",
            "database_name":"xlkdb",
            "table_name":"tbl_dblink_mysql_dname",
            "charset":"UTF8"}
        }
    }';

CREATE TABLE `tbl_dblink_mysql_new` (
) ENGINE=Dblink COMMENT='{
    "dblink_info": {
        "type":"LT_MYSQL", 
        "mysql_info": {
            "addr":"10.12.187.120:3306",
            "username":"xlk",
            "password":"",
            "database_name":"xlkdb",
            "table_name":"tbl_dblink_mysql_new",
            "charset":"GBK"}
        }
    }';

CREATE TABLE `tbl_dblink_mysql_invalid` (
) ENGINE=Dblink COMMENT='{
    "dblink_info": {
        "type":"LT_MYSQL", 
        "mysql_info": {
            "addr":"10.12.187.120:3306",
            "username":"xlk",
            "password":"",
            "database_name":"xlkdb",
            "table_name":"tbl_dblink_mysql_invalid",
            "charset":"GBK"}
        }
    }';
    
CREATE TABLE `tbl_dblink_mysql_schema_change` (
) ENGINE=Dblink COMMENT='{
    "dblink_info": {
        "type":"LT_MYSQL", 
        "mysql_info": {
            "addr":"10.12.187.120:3306",
            "username":"xlk",
            "password":"",
            "database_name":"xlkdb",
            "table_name":"tbl_dblink_mysql_schema_change",
            "charset":"GBK"}
        }
    }';
    
CREATE TABLE `tbl_baikaldb` (
  `id` bigint(21) NOT NULL DEFAULT '0' ,
  `col1` bigint(21) NOT NULL DEFAULT '0' ,
  `col2` bigint(21) NOT NULL DEFAULT '0' ,
  `col3` bigint(21)  NOT NULL DEFAULT '0' ,
  `col4` double NOT NULL DEFAULT '0' ,
 PRIMARY KEY (`id`) COMMENT '{"index_state":"IS_PUBLIC", "hint_status":"IHS_NORMAL"}',
 KEY GLOBAL `g_idx_col1`(`col1`) COMMENT '{"index_state":"IS_PUBLIC", "hint_status":"IHS_NORMAL"}',
  KEY LOCAL `idx_col2`(`col2`) COMMENT '{"index_state":"IS_PUBLIC", "hint_status":"IHS_NORMAL"}'
) ENGINE=Rocksdb DEFAULT CHARSET=utf8 AVG_ROW_LENGTH=1150 COMMENT='{"resource_tag":"e0", "replica_num":3, "region_split_lines":2000000, "namespace":"PVBACK_XLK"}';

insert into tbl_baikaldb values (1,11,111,1111,1.11);
insert into tbl_baikaldb values (2,22,222,2222,2.22);
insert into tbl_baikaldb values (3,33,333,3333,3.33);
insert into tbl_baikaldb values (4,44,444,4444,4.44);
insert into tbl_baikaldb values (5,55,555,5555,5.55);
insert into tbl_baikaldb values (6,66,666,6666,6.66);
insert into tbl_baikaldb values (7,77,777,7777,7.77);
insert into tbl_baikaldb values (8,88,888,8888,8.88);
insert into tbl_baikaldb values (9,99,999,9999,9.99);
insert into tbl_baikaldb values (10,100,1000,10000,10.01);
insert into tbl_baikaldb values (11,100,1000,10000,11.11);
insert into tbl_baikaldb values (12,100,1000,10000,12.12);
insert into tbl_baikaldb values (13,100,1100,12000,12.12);
insert into tbl_baikaldb values (14,100,1200,11000,12.12);

CREATE TABLE `tbl_mysql_new` (
  `id` bigint(21) NOT NULL DEFAULT '0' ,
  `col1` bigint(21) NOT NULL DEFAULT '0' ,
  `col2` bigint(21) NOT NULL DEFAULT '0' ,
  `col3` bigint(21)  NOT NULL DEFAULT '0' ,
  `col4` double NOT NULL DEFAULT '0' ,
 PRIMARY KEY (`id`) COMMENT '{"index_state":"IS_PUBLIC", "hint_status":"IHS_NORMAL"}'
);

insert into tbl_mysql_new values (5,55,555,5555,5.55);
insert into tbl_mysql_new values (6,66,666,6666,6.66);
insert into tbl_mysql_new values (7,77,777,7777,7.77);
insert into tbl_mysql_new values (8,88,888,8888,8.88);
insert into tbl_mysql_new values (9,99,999,9999,9.99);
insert into tbl_mysql_new values (10,100,1000,10000,10.01);
insert into tbl_mysql_new values (11,100,1000,10000,11.11);
insert into tbl_mysql_new values (12,100,1000,10000,12.12);
insert into tbl_mysql_new values (13,100,1100,12000,12.12);
insert into tbl_mysql_new values (14,100,1200,11000,12.12);

CREATE TABLE `tbl_mysql_new` (
) ENGINE=Dblink COMMENT='{
    "dblink_info": {
        "type":"LT_MYSQL", 
        "mysql_info": {
            "addr":"10.12.187.120:3306",
            "username":"xlk",
            "password":"",
            "database_name":"xlkdb",
            "table_name":"tbl_mysql_new",
            "charset":"GBK"}
        }
    }';

/*简单查询*/
/*{"exec":"row"}*/SELECT * FROM tbl_dblink_mysql;
/*{"exec":"row"}*/SELECT * FROM tbl_stream WHERE 1 = 1 and id > 10;
/*{"exec":"row"}*/SELECT * FROM tbl_dblink_mysql_schema_change WHERE col1 = NULL;
/*{"exec":"row"}*/SELECT * FROM tbl_dblink_mysql_schema_change WHERE col1 IS NULL;
/*{"exec":"row"}*/SELECT id, col3 FROM tbl_dblink_mysql;
/*{"exec":"row"}*/SELECT id, col3, id, col3, id, col3 FROM tbl_dblink_mysql;
/*{"exec":"row"}*/SELECT col3, col4 FROM tbl_dblink_mysql;
/*{"exec":"row"}*/SELECT col3 + col2 FROM tbl_dblink_mysql; 
/*{"exec":"row"}*/SELECT col3 + col4 FROM tbl_dblink_mysql; // arrow列式执行，字符串和整型相加会报错
/*{"exec":"row"}*/SELECT col3 + 1, col4 + 1 FROM tbl_dblink_mysql; // arrow列式执行，字符串和整型相加会报错
/*{"exec":"row"}*/SELECT col3 + 1, (col4) FROM tbl_dblink_mysql;
/*{"exec":"row"}*/SELECT col3, col2 FROM tbl_dblink_mysql WHERE col2 > 222 and col2 > 333;
/*{"exec":"row"}*/SELECT col3, col2 FROM tbl_dblink_mysql WHERE col2 > (col1 - 3); 
/*{"exec":"row"}*/SELECT col3, col2 FROM tbl_dblink_mysql WHERE col2 > (3 - col1); 
/*{"exec":"row"}*/SELECT col3, col2 FROM tbl_dblink_mysql WHERE col2 > (-3 - col1); 
/*{"exec":"row"}*/SELECT col3, col2 FROM tbl_dblink_mysql WHERE col2 > 3 - col1;
/*{"exec":"row"}*/SELECT col3, col2 FROM tbl_dblink_mysql WHERE col2 > -3 - col1; 
/*{"exec":"row"}*/SELECT col3, col2 FROM tbl_dblink_mysql WHERE col2 > -3 - 1;
/*{"exec":"row"}*/SELECT col3, col2 FROM tbl_dblink_mysql WHERE id > 1-(-3);
/*{"exec":"row"}*/SELECT col3, col2 FROM tbl_dblink_mysql WHERE id > 100-(-(-col1+(-col1)-(-(-col1))));
/*{"exec":"row"}*/SELECT col3, col2 FROM tbl_dblink_mysql WHERE id > 1--3;
/*{"exec":"row"}*/SELECT col3, col2 FROM tbl_dblink_mysql WHERE col2 > (((col1 + col1) + 333) - 3);
/*{"exec":"row"}*/SELECT col3, col2 FROM tbl_dblink_mysql WHERE col2 > (((col1 + col1) + 333) + (-3));
/*{"exec":"row"}*/SELECT col3, col2 FROM tbl_dblink_mysql WHERE col2 > (((col1 + col1) + 333) + (3)); 
/*{"exec":"row"}*/SELECT col3, col2 FROM tbl_dblink_mysql WHERE col2 > 222 and col2 > (((col1 + col1) + 333) + 3);
/*{"exec":"row"}*/SELECT col3, col2 FROM tbl_dblink_mysql WHERE col2 > 222 and col2 < 999 and col1 > 44 and col4 != 'test6';

/*聚合查询*/
/*{"exec":"row"}*/SELECT distinct col1 FROM tbl_dblink_mysql;
/*{"exec":"row"}*/SELECT distinct col1,col1 FROM tbl_dblink_mysql;
/*{"exec":"row"}*/SELECT distinct id,col1 FROM tbl_dblink_mysql;
/*{"exec":"row"}*/SELECT count(distinct col1) FROM tbl_dblink_mysql;
/*{"exec":"row"}*/SELECT count(distinct col1,col1) FROM tbl_dblink_mysql;
/*{"exec":"row"}*/SELECT count(distinct id,col1) FROM tbl_dblink_mysql;
/*{"exec":"row"}*/SELECT col1, count(id), avg(col2), avg(col3), sum(col3), max(col3), min(col3) FROM tbl_dblink_mysql;

/*{"exec":"row"}*/
SELECT col1, max(col2) as max_col2, sum(col3) as sum_col3, avg(col3) 
FROM tbl_dblink_mysql 
WHERE id > 5 and id < 14 
GROUP BY col1
HAVING max_col2 > 666
ORDER BY sum_col3;

/*{"exec":"row"}*/
SELECT col1, max(col2) as max_col2, sum(col3) as sum_col3, avg(col3) 
FROM tbl_dblink_mysql 
WHERE id > 5 and id < 14 
GROUP BY col1
ORDER BY sum_col3;

/*JOIN查询*/
/*{"exec":"row"}*/
SELECT t1.id, t1.col2, t2.col3, t2.col3
FROM tbl_dblink_mysql t1
JOIN tbl_baikaldb t2
ON t1.id = t2.id
WHERE t1.id > 3;

/*{"exec":"row"}*/
SELECT t1.id, t1.col2, t2.col3, t2.col3
FROM tbl_baikaldb t1
JOIN tbl_dblink_mysql t2
ON t1.id = t2.id
WHERE t1.id > 3; 

/*{"exec":"row"}*/
SELECT t1.id, t1.col2, t2.col3, t2.col3
FROM tbl_dblink_mysql t1
LEFT JOIN tbl_baikaldb t2
ON t1.id = t2.id
WHERE t1.id > 3;

/*{"exec":"row"}*/
SELECT t1.id, t1.col2, t2.col3, t2.col3
FROM tbl_baikaldb t1
LEFT JOIN tbl_dblink_mysql t2
ON t1.id = t2.id
WHERE t1.id > 3; 

/*UNION查询*/
/*{"exec":"row"}*/
SELECT id, col2
FROM tbl_dblink_mysql
WHERE col2 > 222
UNION
SELECT id, col3
FROM tbl_dblink_mysql
WHERE col3 > 2222
UNION
SELECT id, col2
FROM tbl_baikaldb
WHERE col2 > 444;

/*{"exec":"row"}*/
SELECT id, col2
FROM tbl_dblink_mysql
WHERE col2 > 222
UNION ALL
SELECT id, col3
FROM tbl_dblink_mysql
WHERE col3 > 2222
UNION ALL
SELECT id, col2
FROM tbl_baikaldb
WHERE col2 > 444;

// TODO - bug! 执行结果与mysql不一致
/*{"exec":"row"}*/
SELECT id, col2
FROM tbl_dblink_mysql
WHERE col2 > 222
UNION 
SELECT id, col3
FROM tbl_dblink_mysql
WHERE col3 > 2222
UNION ALL
SELECT id, col2
FROM tbl_baikaldb
WHERE col2 > 444;

/*{"exec":"row"}*/
SELECT id, col2
FROM tbl_dblink_mysql
WHERE col2 > 222
UNION ALL
SELECT id, col3
FROM tbl_dblink_mysql
WHERE col3 > 2222
UNION
SELECT id, col2
FROM tbl_baikaldb
WHERE col2 > 444;

/*{"exec":"row"}*/
SELECT id, col2
FROM tbl_dblink_mysql
WHERE col2 > 222
UNION
SELECT id, col3
FROM (
SELECT id, col3
FROM tbl_dblink_mysql
WHERE col3 > 2222
UNION ALL
SELECT id, col2
FROM tbl_baikaldb
WHERE col2 > 444
) t
ORDER BY id;

/*{"exec":"row"}*/
SELECT id, col2
FROM tbl_dblink_mysql
WHERE col2 > 222
UNION ALL
SELECT id, col3
FROM tbl_dblink_mysql
WHERE col3 > 2222
UNION
SELECT id, col2
FROM tbl_baikaldb
WHERE col2 > 444
ORDER BY id;

/*子查询*/
/*{"exec":"row"}*/SELECT id, col2 FROM (SELECT * FROM tbl_dblink_mysql WHERE id > 0) t WHERE col2 > 222;
/*{"exec":"row"}*/SELECT id, col2 FROM (SELECT * FROM tbl_dblink_mysql WHERE col3 > 0) t WHERE col2 > 222;
/*{"exec":"row"}*/SELECT id, col2 FROM (SELECT * FROM (SELECT * FROM tbl_dblink_mysql WHERE id > 0) t WHERE col3 > 0) tt WHERE col2 > 222;
/*{"exec":"row"}*/SELECT id, (SELECT col1 FROM tbl_dblink_mysql WHERE id > 0 limit 1) FROM (SELECT * FROM tbl_dblink_mysql WHERE id > 0) t WHERE col2 > 222;
/*{"exec":"row"}*/SELECT id, (SELECT col1 FROM tbl_dblink_mysql WHERE id > 0 limit 1) FROM (SELECT * FROM tbl_dblink_mysql WHERE id > 0) t WHERE col2 in (SELECT col2 FROM tbl_dblink_mysql WHERE id < t.col2);

/*复杂查询*/
/*{"exec":"row"}*/
SELECT t2.col1
FROM (
    SELECT col1, max(col2) as max_col2, sum(col3) as sum_col3
    FROM (
        SELECT * 
        FROM tbl_dblink_mysql 
        WHERE id > 5 and id < 14 
    ) t1
    GROUP BY col1
    ORDER BY sum_col3
) t2
JOIN (
    SELECT col1, max(col2) as max_col2, sum(col3) as sum_col3
    FROM (
        SELECT * 
        FROM tbl_baikaldb 
        WHERE id > 5 and id < 14 
    ) t1
    GROUP BY col1
    ORDER BY sum_col3
) t3
ON t2.col1 = t3.col1
WHERE t2.col1 > 0;

/*{"exec":"row"}*/
SELECT t1.id, SUM(t2.id), MAX(t1.col3), AVG(t2.col4)
FROM (
    SELECT id, col3, col4
    FROM tbl_dblink_mysql
    WHERE id < 10
    UNION
    SELECT id, col3, col4
    FROM tbl_mysql_new
    WHERE id > 12
) t1
JOIN (
    SELECT t21.id, t22.col3, t21.col4
    FROM tbl_baikaldb t21
    JOIN (
        SELECT * 
        FROM (
            SELECT * 
            FROM tbl_dblink_mysql 
            WHERE 1 = 1
        ) t221
    ) t22
    ON t21.id = t22.id
    WHERE t21.id > 7
) t2
ON t1.id = t2.id
GROUP BY t1.id
ORDER BY t1.id;

/*{"exec":"row"}*/select id from tbl_stream where id > 10 order by id desc;

/*限制*/
/*建表不支持带列*/
CREATE TABLE `tbl_dblink_mysql_NOT_SUPPORT` (
    `id` bigint(21) NOT NULL AUTO_INCREMENT,
    `col1` bigint(21) NOT NULL DEFAULT '0',
    PRIMARY KEY (`id`)
) ENGINE=Dblink COMMENT='{
    "dblink_info": {
        "type":"LT_MYSQL", 
        "mysql_info": {
            "addr":"10.12.187.120:3306",
            "username":"xlk",
            "password":"",
            "database_name":"xlkdb",
            "table_name":"tbl_dblink_mysql",
            "charset":"GBK"}
        }
    }';
```

```cpp
/*{"exec":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE ~col1 = 18446744073709551538;
/*{"exec":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE -col1 = -77;
/*{"exec":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE col1 + col2 = 854;
/*{"exec":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE col2 - col1 = 700;
/*{"exec":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE col1 * col2 = 59829;
/*{"exec":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE col2 / col1 = 11;
/*{"exec":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE col1 / 0 = 1;
/*{"exec":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE col1 % 77 = 0;
/*{"exec":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE mod(col1, 77) = 0;
/*{"exec":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE col1 << 1 = 154;
/*{"exec":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE (col1 << 1) = 154;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE (col1 >> 1) = 38;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE (col1 & 7) = 5;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE (col1 | 7) = 79;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE (col1 ^ 7) = 74;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE col1 = 77;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE col1 != 77;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE col1 > 77;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE col1 >= 77;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE col1 < 77;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE col1 <= 77;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE round(col1) = 77;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE round(77.7) = 78;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE floor(col1) = 77;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE floor(77.7) = 77;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE abs(col1) = 77;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE abs(-col1) = 77;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE sqrt(col1) - 8.77 > 0;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE rand() > 0;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE sign(col1) = 1;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE sign(-col1) = -1;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE sin(col1) > 0.99;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE asin(id) > 1.57;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE cos(col1) > -0.03;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE acos(id) = 0;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE tan(id) > 1.55;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE cot(id) > 0.64;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE atan(id) > 0.78;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE ln(col1) > 4;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE log(2,col1) > 6.2;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE pi() > 1;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE pow(2, id) >= 128;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE greatest(2,3,col1) >= 77;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE least(4,id,5) <= 3;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE ceil(col1) = 77;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE ceil(77.7) = 78;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE ceiling(col1) = 77;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE ceiling(77.7) = 78;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE length(col4) = 5;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE bit_length(col4) = 40;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE upper(col4) = 'TEST1';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE lower(col4) = 'test1';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE ucase(col4) = 'TEST1';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE lcase(col4) = 'test1';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE concat(col1, 'test1') = '77test1';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE concat(col4, 'test1') = '77test1';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE substr(col4, 2) = 'est1';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE substr(col4, 2, 2) = 'es';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE mid(col4, 2) = 'est1';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE mid(col4, 2, 2) = 'es';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE left(col4, 2) = 'te';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE right(col4, 2) = 't1';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE trim(col4) = 'test1';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE ltrim(col4) = 'test1';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE rtrim(col4) = 'test1';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE concat_ws(',','xx',col4) = 'xx,test1';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE ascii(col1) = 55;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE ascii(col1) = '55';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE strcmp(col4, 'test2') = -1;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE strcmp(col4, 'test2') = -0;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE strcmp(col4, 'test2') = 0;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE strcmp(col4, 'test2') = 1;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE insert(col4, 3, 2, 'ttt') = 'tettt7';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE replace(col4, 't', 'Tt') = 'TtesTt7';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE repeat(col4, 2) = 'test7test7';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE reverse(col4) = '7tset';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE locate('7', col4) = 5;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE locate('t', col4, 2) = 4;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE substring_index(col4, 's', 1) = 'te';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE lpad(col4, 10, 'xx') = 'xxxxxtest7';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE rpad(col4, 10, 'xx') = 'test7xxxxx';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE instr(col4, '7') = 5;
// SELECT id, col2 FROM tbl_dblink_mysql WHERE json_extract ; // TODO - MYSQL5.6没有？
// SELECT id, col2 FROM tbl_dblink_mysql WHERE regexp_replace(col4, 's', 'xx') = 'texxt7'; // TODO - MYSQL5.6没有？
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE export_set(5,col4,'N',',',4) = 'test7,N,test7,N';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE make_set(1 | 3, col4, 'b' ,'c') = 'test7,b';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE oct(id) = '14';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE hex(col1) = '4D';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE unhex(col1) = 'w';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE bin(col1) = '1001101';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE space(id) = '  '; 
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE char_length(space(id)) > 5; 
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE elt(2, 'Aa', col4, 'Cc', 'Dd') = 'test7';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE char_length(col4) = 5;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE format(id,3) = '7.000';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE field('test7', 'a',col4,'c','d') = 2;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE quote(col4) = "'test7'";
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE quote(col4) = '"test7"';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE char(col1,77.3,'77,3') = 'MMM';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE soundex(col4) = 'T230';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE unix_timestamp(col1) = 0;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE from_unixtime(id) = '1970-01-01 08:00:07';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE now() > 0;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE now() > '0';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE sysdate() > 0;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE utc_timestamp() > 20250307031929;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE utc_date() >= '20250305';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE utc_time() >= '08:28:47';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE date_format('2009-10-04 22:23:00', '%W %M %Y') = 'Sunday October 2009';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE period_diff(200802,id) = 97;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE period_add(200802,id) = 200803;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE minute(id) = 0;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE second(id) = 1;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE time(id) = '00:00:01';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE quarter(id) IS NULL; 
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE microsecond(id) = 0;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE timestampadd(MINUTE, id, '2003-01-02') = '2003-01-02 00:01:00';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE DATE_ADD(col4, INTERVAL 31 DAY) IS NULL;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE addtime(col4,31) = '00:00:31';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE subtime(col4,31) = '-00:00:31';
// SELECT id, col2 FROM tbl_dblink_mysql WHERE str_to_date; // TODO - mysql和baikaldb不一致？
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE time_format(col4, '%H %k %h %I %l') = '00 0 12 12 12';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE timediff('2000-01-01 00:00:00',col4) IS NULL;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE timestampdiff(MONTH,'2003-02-01',col4) IS NULL;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE convert_tz(col4,'GMT','MET') IS NULL;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE curdate() > 0;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE current_date() > 0;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE curtime() > 0;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE current_time() > 0;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE current_timestamp() > 0;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE timestamp(col1) IS NULL;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE date(col1) IS NULL;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE hour(col1) IS NULL;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE day(col1) IS NULL;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE dayname(col1) IS NULL;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE dayofweek(col1) IS NULL;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE dayofmonth(col1) IS NULL;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE dayofyear(col1) IS NULL;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE yearweek(col1) IS NULL;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE week(col1) IS NULL;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE weekofyear(col1) IS NULL;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE month(col1) IS NULL;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE monthname(col1) IS NULL;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE year(col1) IS NULL;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE time_to_sec(col1) IS NULL;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE sec_to_time(col1) = '00:01:17';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE weekday(col1) IS NULL;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE datediff('2007-12-31 23:59:59', col4) IS NULL;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE date_add(col4,INTERVAL 1 DAY) IS NULL;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE date_sub(col4,INTERVAL 1 DAY) IS NULL;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE adddate(col4, 31) IS NULL;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE subdate(col4, 31) IS NULL;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE extract(YEAR FROM col4) IS NULL;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE to_days(col4) IS NULL;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE to_seconds(col4) IS NULL;
/*{"exex":"row"}*/
SELECT id, col2 FROM tbl_dblink_mysql WHERE 
    case 
        when col1 = 11 then id in (1,2) 
        when col1 = 12 then id in (3,4) else id in (4,5)   
    end;
/*{"exex":"row"}*/
SELECT id, col2 FROM tbl_dblink_mysql WHERE 
    case col1
        when 11 then id in (1,2) 
        when 12 then id in (3,4) else id in (4,5)   
    end;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE if(id < 5, true, false);
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE ifnull(col1, 'test');
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE nullif(col1, 'test');
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE isnull(col1);
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE isnull(col1/0);
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE md5(col4);
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE sha(col4);
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE sha1(col4);
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE version() > 0;
// /*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE last_insert_id(); // TODO - 
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE find_in_set(id, 'a,7,b,c') = 2;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql_new WHERE match(col22) against ('text' in boolean mode);
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql_new WHERE match(col22) against ('text' in natural language mode);
// AND
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE id > 0 and id < 8 and col1 > 22 and col2 < 666;
// OR
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE id = 3 or col1 = 77 or col2 > 999;
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE (id = 3 or col1 = 77) and col2 > 555;
// XOR
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE id = 3 xor col1 = 77;
// IS NULL
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE id / 0 IS NULL;
// IS TRUE
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE id > 5 IS TRUE;
// IN
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE id in (2,3,4,5,6) AND col1 IN (33,55,77);
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE id in (2,3,4,5,6) AND col1 NOT IN (33,55,77);
// LIKE
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE col4 LIKE 'test7';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE col4 LIKE 'test%';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE col4 LIKE '%7';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE col4 LIKE '%test%';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE col4 NOT LIKE 'test7';
// REGEXP
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE col4 REGEXP '^test';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE col4 REGEXP '7$';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE col4 NOT REGEXP '7$';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE col4 REGEXP 'test';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE col4 REGEXP 'test[2-9]+';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE col4 REGEXP 'test7|test10|test9';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE col4 RLIKE '^test';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE col4 RLIKE '7$';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE col4 RLIKE 'test';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE col4 RLIKE 'test[0-9]+';
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE col4 RLIKE 'test7|test10';
// CAST
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE CAST(col4 AS DATE);
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE CAST(col4 AS TIME);
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE CAST(col4 AS DATETIME);
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE CAST(col4 AS BINARY);
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE CAST(col4 AS DECIMAL);
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE CAST(col4 AS UNSIGNED);
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE CAST(col4 AS SIGNED);
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE CAST(col4 AS BINARY(2));
// CONVERT
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE CONVERT(col4, DATE);
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE CONVERT(col4, TIME);
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE CONVERT(col4, DATETIME);
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE CONVERT(col4, BINARY);
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE CONVERT(col4, DECIMAL);
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE CONVERT(col4, UNSIGNED);
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE CONVERT(col4, SIGNED);
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE CONVERT(NULL, SIGNED);
// ROW EXPR
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE (col1, col2) = (77, 777);
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE (col1, col2) != (77, 777);
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE (col1, col2) = (77, 777) and (col2, col3) = (777, 7777);
/*{"exex":"row"}*/SELECT id, col2 FROM tbl_dblink_mysql WHERE (col1, col2) > (77, 777) and (col2, col3) < (999, 9999);
// MATCH AGAINST
/*{"exex":"row"}*/select * from tbl_dblink_mysql_new where match (col22) against ('text' in natural language mode);
// /*{"exex":"row"}*/select * from tbl_dblink_mysql_new where match (col20,col21) against ('char varchar' in natural language mode); // 暂不支持
// 引号
SELECT `xlkdb`.`tbl_dblink_mysql`.`id`,`xlkdb`.`tbl_dblink_mysql`.`col2`,`xlkdb`.`tbl_dblink_mysql`.`col4` FROM `xlkdb`.`tbl_dblink_mysql` WHERE (`xlkdb`.`tbl_dblink_mysql`.`col4` != "\"test7\"");
SELECT `xlkdb`.`tbl_dblink_mysql`.`id`,`xlkdb`.`tbl_dblink_mysql`.`col2`,`xlkdb`.`tbl_dblink_mysql`.`col4` FROM `xlkdb`.`tbl_dblink_mysql` WHERE (`xlkdb`.`tbl_dblink_mysql`.`col4` != '\"test7\"');
SELECT `xlkdb`.`tbl_dblink_mysql`.`id`,`xlkdb`.`tbl_dblink_mysql`.`col2`,`xlkdb`.`tbl_dblink_mysql`.`col4` FROM `xlkdb`.`tbl_dblink_mysql` WHERE (`xlkdb`.`tbl_dblink_mysql`.`col4` != '\\\"test7\"\'');
```
