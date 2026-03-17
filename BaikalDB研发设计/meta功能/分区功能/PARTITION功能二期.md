# PARTITION功能二期

# 一、简介

分区即对表数据进行物理拆分，有水平分区和垂直分区两种

- 水平分区：数据按行根据分区规则拆分

- 垂直分区：数据按列根据分区规则拆分

我们只考虑水平分区

## **1.1 分区类型**

分区类型包括 Range 分区、List 分区、List COLUMNS 分区和 Hash 分区。Range 分区，List 分区和 List COLUMNS 分区可以用于解决业务中大量删除带来的性能问题，支持快速删除分区。Hash 分区则可以用于大量写入场景下的数据打散。

**Range 分区**一个表按 Range 分区是指，对于表的每个分区中包含的所有行，按分区表达式计算的值都落在给定的范围内。Range 必须是连续的，并且不能有重叠，通过使用 VALUES LESS THAN 进行定义.如果没有VALUES LESS THAN* **MAXVALUE，*写入超过最大范围的值会报错，但是可能用insert ignore进行忽略CREATE   TABLE employees (    id INT  NOT  NULL,    fname VARCHAR(30),    lname VARCHAR(30),    hired DATE  NOT  NULL   DEFAULT'1970-01-01',    separated DATE  DEFAULT  '9999-12-31',    job_code INT,    store_id INT  NOT  NULL)PARTITION BY  RANGE (job_code) (    PARTITION p0 VALUES LESS THAN (100),    PARTITION p1 VALUES LESS THAN (1000),    PARTITION p2 VALUES LESS THAN (10000),*    *PARTITION p3 VALUES LESS THAN* **MAXVALUE*);**List 分区**List 分区和 Range 分区有很多相似的地方。不同之处主要在于 List 分区中，对于表的每个分区中包含的所有行，按分区表达式计算的值属于给定的数据集合。每个分区定义的数据集合有任意个值，但不能有重复的值，可通过 PARTITION ... VALUES IN (...) 子句对值进行定义。CREATE TABLE employees (    id INT NOT NULL,    hired DATE NOT NULL DEFAULT'1970-01-01',    store_id INT)PARTITION BY LIST (store_id) (    PARTITION pNorth VALUES IN (1, 2, 3, 4, 5),    PARTITION pEast VALUES IN (6, 7, 8, 9, 10),    PARTITION pWest VALUES IN (11, 12, 13, 14, 15),    PARTITION pCentral VALUES IN (16, 17, 18, 19, 20));**List COLUMNS 分区**List COLUMNS 分区是 List 分区的一种变体，可以将多个列用作分区键，并且可以将整数类型以外的数据类型的列用作分区列。你还可以使用字符串类型、DATE 和 DATETIME 类型的列。CREATE TABLE employees_1 (    id INT NOT NULL,    fname VARCHAR(30),    lname VARCHAR(30),    hired DATE NOT NULL DEFAULT'1970-01-01',    separated DATE DEFAULT'9999-12-31',    job_code INT,    store_id INT,    city VARCHAR(15))PARTITION BY LIST COLUMNS(city) (    PARTITION pRegion_1 VALUES IN('LosAngeles', 'Seattle', 'Houston'),    PARTITION pRegion_2 VALUES IN('Chicago', 'Columbus', 'Boston'),    PARTITION pRegion_3 VALUES IN('NewYork', 'LongIsland', 'Baltimore'),    PARTITION pRegion_4 VALUES IN('Atlanta', 'Raleigh', 'Cincinnati'));**Hash 分区**Hash 分区主要用于保证数据均匀地分散到一定数量的分区里面。在 Range 分区中你必须为每个分区指定值的范围；在 Hash 分区中，你只需要指定分区的数量。使用 Hash 分区时，需要在 CREATE TABLE 后面添加 PARTITION BY HASH (expr)，其中 expr 是一个返回整数的表达式。当这一列的类型是整数类型时，它可以是一个列名。此外，你很可能还需要加上 PARTITIONS num，其中 num 是一个正整数，表示将表划分多少分区。分区表达式是 expr，分区数是 num，则由 MOD(expr, num) 决定存储的分区。CREATE TABLE employees (    id INT NOT NULL,    fname VARCHAR(30),    lname VARCHAR(30),    hired DATE NOT NULL DEFAULT'1970-01-01',    separated DATE DEFAULT'9999-12-31',    job_code INT,    store_id INT)PARTITION BY HASH(store_id)PARTITIONS 4;**KEY分区**KEY分区其实跟HASH分区差不多，KEY分区允许多列，KEY分区和HASH分区的算法不一样，PARTITION BY HASH (expr)，MOD取值的对象是expr返回的值，而PARTITION BY KEY (column_list)，基于的是列的MD5值。CREATETABLE tm1 (    s1 CHAR(32))PARTITIONBYKEY(s1)PARTITIONS 10;

## 1.2 限制

MySQL分区中如果存在主键或唯一键，则分区列必须包含在其中。（如果分区键field1是主键或者唯一键的字段，所以主键或唯一键都的包含这个字段）分区键 ∩ 主键 ∩ 唯一索引 = 分区键

- MySQL 分区表关于“分区键必须是唯一键（主键和唯一索引）的一部分”的限制，本质上是索引组织表的限制。

- MySQL 分区表只实现了本地分区索引，没有实现全局索引，所以无法保证非分区列的全局唯一。

1. 对于原生的RANGE分区，LIST分区，HASH分区，分区expr返回的只能是整数值。

2. COLUMNS Partition允许的类型：所有整数类型，DATA、DATETIME、CHAR、VARCHAR、BINARY

3. 分区字段不能为NULL，要不然怎么确定分区范围呢，所以尽量NOT NULL

   - 插入一行到 Range 分区表，它的分区列的计算结果是 NULL，那么这一行会被插入到最小的那个分区

   - 在 Hash 分区中如果分区表达式的计算结果为 NULL，它会被当作 0 值处理

   - LIST分区可以指定NULL在某个分区

4. 只有以下函数可以用于分区表达式:  ABS()CEILING()DATEDIFF()DAY()DAYOFMONTH()DAYOFWEEK()DAYOFYEAR()EXTRACT()FLOOR()HOUR()MICROSECOND()MINUTE()MOD()MONTH()QUARTER()SECOND()TIME_TO_SEC()TO_DAYS()TO_SECONDS()UNIX_TIMESTAMP() (with TIMESTAMP columns)WEEKDAY()YEAR()YEARWEEK()

5. partition name没有明确指定默认会p0, p1, p2,...

## 1.3 SUBPARTITION

```sql
CREATE TABLE ts (id INT, purchased DATE)
    PARTITION BY RANGE( YEAR(purchased) )
    SUBPARTITION BY HASH( TO_DAYS(purchased) ) (
        PARTITION p0 VALUES LESS THAN (1990) (
            SUBPARTITION s0,
            SUBPARTITION s1
        ),
        PARTITION p1 VALUES LESS THAN (2000) (
            SUBPARTITION s2,
            SUBPARTITION s3
        ),
        PARTITION p2 VALUES LESS THAN MAXVALUE (
            SUBPARTITION s4,
            SUBPARTITION s5
        )
    );
```

表ts先按purchased的年份range分区，每个range内再按照purchased的日期进行hash分区，每个range分两个hash，整个表2*3=6个分区

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/meta%E5%8A%9F%E8%83%BD/%E5%88%86%E5%8C%BA%E5%8A%9F%E8%83%BD/resources/PARTITION%E5%8A%9F%E8%83%BD%E4%BA%8C%E6%9C%9F_image_001.png)

# 二、分区管理

分区操作包括add, drop, redefine, merge, split，remove partitoning

## 2.1 Range 分区管理

创建分区表：

```json
CREATE TABLE members (
    id INT,
    fname VARCHAR(25),
    lname VARCHAR(25),
    dob DATE
)

PARTITION BY RANGE( YEAR(dob) ) (
    PARTITION p0 VALUES LESS THAN (1980),
    PARTITION p1 VALUES LESS THAN (1990),
    PARTITION p2 VALUES LESS THAN (2000)
);
```

Range 必须是连续的，并且不能有重叠

删除分区：

ALTER TABLE members DROP PARTITION p2;

清空分区：

ALTER TABLE members TRUNCATE PARTITION p1;

添加分区：

ALTER TABLE members ADD PARTITION (PARTITION p3 VALUES LESS THAN (2010));

Range 分区中，ADD PARTITION 只能在分区列表的最后面添加。

## 2.2 Hash 分区管理

```sql
CREATE TABLE employees (
    id INT NOT NULL,
    fname VARCHAR(30),
    lname VARCHAR(30),
    hired DATE NOT NULL DEFAULT '1970-01-01',
    separated DATE DEFAULT '9999-12-31',
    job_code INT,
    store_id INT
)

PARTITION BY HASH(store_id)
PARTITIONS 4;
```

Hash 分区不能够 DROP PARTITION，但是支持合并：COALESCE PARTITION

清空分区：TRUNCATE PARTITION

合并或者分离分区： *ALTER TABLE  tbl_name  REORGANIZE  PARTITION  partition_list  INTO  (partition_definitions);*

## 2.3 查看Partition信息

- SHOW CREATE TABLE ：通过建表语句查看

-  SHOW TABLE STATUS

- INFORMATION_SCHEMA.PARTITIONS

- tEXPLAIN SELECT：查看PARTITION选择

```plain
mysql> EXPLAIN SELECT * FROM trb1\G
*************************** 1. row ***************************
           id: 1
  select_type: SIMPLE
        table: trb1
   partitions: p0,p1,p2,p3
         type: ALL
possible_keys: NULL
          key: NULL
      key_len: NULL
          ref: NULL
         rows: 10
        Extra: Using filesort
```

# 三、分区选择

## 3.1 分区裁剪

根据查询条件，优化器可以根据规则裁剪分区，只选择条件满足的分区；

[SELECT](https://dev.mysql.com/doc/refman/8.0/en/select.html), [DELETE](https://dev.mysql.com/doc/refman/8.0/en/delete.html), and [UPDATE](https://dev.mysql.com/doc/refman/8.0/en/update.html)都支持分区裁剪

```plain
CREATE TABLE t2 (
    fname VARCHAR(50) NOT NULL,
    lname VARCHAR(50) NOT NULL,
    region_code TINYINT UNSIGNED NOT NULL,
    dob DATE NOT NULL
)
PARTITION BY RANGE( YEAR(dob) ) (
    PARTITION d0 VALUES LESS THAN (1970),
    PARTITION d1 VALUES LESS THAN (1975),
    PARTITION d2 VALUES LESS THAN (1980),
    PARTITION d3 VALUES LESS THAN (1985),
    PARTITION d4 VALUES LESS THAN (1990),
    PARTITION d5 VALUES LESS THAN (2000),
    PARTITION d6 VALUES LESS THAN (2005),
    PARTITION d7 VALUES LESS THAN MAXVALUE
);

SELECT * FROM t2 WHERE dob = '1982-06-23';

UPDATE t2 SET region_code = 8 WHERE dob BETWEEN '1991-02-15' AND '1997-04-25';

DELETE FROM t2 WHERE dob >= '1984-06-21' AND dob <= '1999-06-21'
```

## 3.2 分区选择

[SELECT](https://dev.mysql.com/doc/refman/8.0/en/select.html)、[DELETE](https://dev.mysql.com/doc/refman/8.0/en/delete.html)、[INSERT](https://dev.mysql.com/doc/refman/8.0/en/insert.html)、[REPLACE](https://dev.mysql.com/doc/refman/8.0/en/replace.html)、[UPDATE](https://dev.mysql.com/doc/refman/8.0/en/update.html)都支持分区选择功能，即直接指明操作的分区：

SELECT * FROM employees PARTITION (p1);

SELECT store_id,COUNT(department_id)AS c FROM employees PARTITION(p1,p2,p3)    ->GROUPBY store_id HAVING c >4;

UPDATE employees PARTITION(p2)  SET store_id =2WHERE fname ='Jill';

# 四、baikaldb当前实现

## 4.1 parition读写

```plain
CREATE TABLE `table` (
`ts` bigint(20) NOT NULL ,
`txn_id` bigint(20) NOT NULL DEFAULT '0',
`binlog_type` bigint(20) NOT NULL DEFAULT '0',
`partion_key` bigint(20) NOT NULL DEFAULT '0',
`start_ts` bigint(20) NOT NULL DEFAULT '0',
`primary_region_id` bigint(20) NOT NULL DEFAULT '0',
`binlog_region_id` bigint(20) NOT NULL DEFAULT '0',
  PRIMARY KEY (`ts`)
) ENGINE=Rocksdb DEFAULT CHARSET=utf8 AVG_ROW_LENGTH=50 COMMENT='{"resource_tag":"", "replica_num":3, "region_split_lines":2097152, "namespace":"FENGCHAO", "region_num" : 3}'
PARTITION BY RANGE(partion_key)
(
PARTITION p0 VALUES LESS THAN(100),
PARTITION p1 VALUES LESS THAN(10000)
);
```

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/meta%E5%8A%9F%E8%83%BD/%E5%88%86%E5%8C%BA%E5%8A%9F%E8%83%BD/resources/PARTITION%E5%8A%9F%E8%83%BD%E4%BA%8C%E6%9C%9F_image_002.png)

- 写入时根据写入的record通过hash/range表达式返回的partiton_id写入导对应partition

- 查询时如果条件有分区列或者明确指明partition_name，只获取对应partition_id的region，否则获取所有partition的region

## 4.2 快速导入

SchemaFactory::get_region_ids_by_key函数通过records计算partition_id获取对应的region，无需修改

## 4.3 binlog

- partition_key：分区键

- partition_record：计算分区用的record

- 一个db里的所有表对应的binlog都在一个binlog表中

**创建binlog表**

CREATE TABLE `xxxxx_table_name` (

`ts` bigint(20) NOT NULL ,
`txn_id` bigint(20) NOT NULL DEFAULT '0' ,
`binlog_type` bigint(20) NOT NULL DEFAULT '0' ,
`partition_key` bigint(20) NOT NULL DEFAULT '0' ,
`start_ts` bigint(20) NOT NULL DEFAULT '0' ,
`primary_region_id` bigint(20) NOT NULL DEFAULT '0' ,
`binlog_region_id` bigint(20) NOT NULL DEFAULT '0' ,

`binlog_row_cnt` bigint(20) NOT NULL DEFAULT '1' ,
PRIMARY KEY (`ts`)
) ENGINE=Binlog DEFAULT CHARSET=utf8 AVG_ROW_LENGTH=50 COMMENT='{"resource_tag":"binlog-adp-bj", "replica_num":3, "region_split_lines":2097152, "namespace":"FENGCHAO", "region_num" : 3}'

binlog表不分裂，region_num可配置固定数目

如果需要binlog表建分区，需要加

PARTITION BY HASH(partition_key)

PARTITIONS 5 ;

这里的partition_key默认为binlog_region的partition_id，将_partition_record通过calc_partition计算得出

对于分区 binlog 表，当设置 binlog 表的分区列为 $column1 时，填写该字段到 link_field 中，用了做 binlog分区。

写入时，根据partition_key选择分区后，在分区内部按照RANDOM方式选择region。

**分区表关联**

echo -e "\n"
curl -d '{
"op_type":"OP_LINK_BINLOG",
"table_info": {
              "table_name": "$",
              "database": "$",
              "namespace_name": "$",

"link_field" : {

"field_name" : "$"

}

},
"binlog_info": {
               "table_name": "$",
               "database": "$",
               "namespace_name": "$"
}
}' http://$1/MetaService/meta_manager
echo -e "\n"

对于58库的wordinfo这里field_name为userid

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/meta%E5%8A%9F%E8%83%BD/%E5%88%86%E5%8C%BA%E5%8A%9F%E8%83%BD/resources/PARTITION%E5%8A%9F%E8%83%BD%E4%BA%8C%E6%9C%9F_image_003.png)

注意点：

- 多语句事务，partition_record为最后一个DML的第一个record，这种场景_partition_key(userid)改变会如何，58库的多语句都是同一个userid

- 没有设置link_field的binlog会在P0内随机选择一个region，pap集群所有开binlog的表都设置link_field：userid

- capturer根据自己的db_shard只获取本partition的binlog region (SchemaFactory::get_binlog_regions(binlog_table_id,partition_id))

# 五、方案设计

## 5.1 设计目标

**功能****优先级**先支持HASH分区P0支持分区的select，以及DML语句，验证路由P0explain 分区P0支持分区选择剪裁P1支持 RANGE、LIST，KEY分区P1支持修改分区P2

## 5.2 PARTITION BY HASH

```sql
CREATE TABLE ... PARTITION BY HASH( expr) PARTITIONS num;
```

具体分区：

方案一：直接分成num个分区，按照MOD(expr, num)方式路由，这种方式后续修改分区个数会导致所有分片数据迁移

方案二：为了应对后续对PARTITION进行修改，比如32分区拆为64分区，尽量减少数据迁移，可以考虑使用一致性HASH算法实现分区

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/meta%E5%8A%9F%E8%83%BD/%E5%88%86%E5%8C%BA%E5%8A%9F%E8%83%BD/resources/PARTITION%E5%8A%9F%E8%83%BD%E4%BA%8C%E6%9C%9F_image_004.png)

默认分区数量最大值为1024/8192个，建表时一次性分配1024/8192个BUCKET，用户使用几个分区就激活几个分区。PARTITION BUCKET分配遵循均等分配原则，CREATE TABLE时创建的PARTITION被均等地分配到BUCKET环上，后续新加入的PARTITION被放置在空隙最大的BUCKET区间的中间位置。

数据在分区上的路由 candidatePartitionId = HASH(partition keys) % 1024，如果candidatePartitionId尚未激活，则循着hash环往后找，直到遇到已经激活的Partition。

## 5.2 PARTITION BY RANGE

```sql
CREATE TABLE ... PARTITION BY RANGE (expr)
(PARTITION partition_name VALUES LESS THAN (expr | value_list) | MAXVALUE);
```

## 5.3 分区选择路由

分区键 ∩ 主键 ∩ 唯一索引 = 分区键

先不考虑全局索引的情况

- insert：

   - 根据每行的分区键到对应的Partition分区获取region信息，这里说明一条insert的多行最好分区键一样，减少涉及的region数

- delete/update

   - 如果filter条件包含分区键，根据分区键做分区裁剪，在满足条件的Partition内根据主键条件获取region信息

   - 如果filter没有分区键，在所有Partition内根据主键条件获取region信息（每个Partition中的key范围是完整的-∞～+∞）

   - 如果filter没有分区键也没有主键，那么就广播

- select：

   - 如果filter条件包含分区键，根据分区键做分区裁剪，在满足条件的Partition内根据主键条件获取region信息

   - 如果没有filter或者filter不匹配分区键，在所有Partition内根据主键条件获取region信息（每个Partition中的key范围是完整的-∞～+∞）

   - 如果filter没有分区键也没有主键，那么就广播

- DDL 变更时，添加唯一索引也需要考虑分区键 ∩ 主键 ∩ 唯一索引 = 分区键 

- todo——>done

   - update修改分区键 P2

   - 全局索引场景 P1

- MySQL行为

   - insert/replace指定分区，写入数据不符合分区报错：ERROR 1729 (HY000): Found a row not matching the given partition set

   - delete/update指定分区，只修改指定分区内满足条件的rows

   - select指定分区，只查询指定分区内满足条件的rows

   - truncate指定分区，只truncate指定分区的rows

   - partition列不能修改名字(rename)，不能删除(drop column)

## 5.4 分区裁剪

分区裁剪主要体现在SELECT语句的过滤条件包含**全部**分区键的情况。例如：SELECT * FROM test WHERE updatetime > '2019-01-01'，*test*表分区键为*updatetime*，此时可根据分区键条件只选择满足条件的分区。不同的分区类型，支持的操作符如下：

- HASH分区：支持 =, !=

- RANGE`分区：支持=, > , <, >=, <=, !=

- LIST分区：支持=, !=

## 5.5 分区修改

TiDB实现：

对于 LIST 和 RANGE 分区表，暂不支持 REORGANIZE PARTITION 语句。

对于 HASH 分区表，暂不支持 COALESCE PARTITION 和 ADD PARTITION 语句。

### 5.5.1 range分区修改

```sql
CREATE TABLE members (
    id INT,
    fname VARCHAR(25),
    lname VARCHAR(25),
    dob DATE
)

PARTITION BY RANGE( YEAR(dob) ) (
    PARTITION p0 VALUES LESS THAN (1980),
    PARTITION p1 VALUES LESS THAN (1990),
    PARTITION p2 VALUES LESS THAN (2000)
);
```

#### **5.5.1.1 range分区添加**

```sql
// 添加分区：
ALTER TABLE members ADD PARTITION (PARTITION p3 VALUES LESS THAN (2010));
```

- 新添加的range分区键值必须大于现有分区最大的分区键值

- 如果已有range分区键值出现maxValue，则不能增加分区

- **实现思路**：新添加的range分区不会对已有分区表数据产生影响，只需要修改分区表的元数据，创建对应的region

#### 5.5.1.2 range分区删除

```sql
// 删除分区：
ALTER TABLE members DROP PARTITION p2;
```

**实现思路**：修改对应删除分区的元数据，将其置为delete状态，该分区的数据可以根据异步删除(删掉所有region)。

#### **5.5.1.3 range分区****truncate**

```sql
清空分区：
ALTER TABLE members TRUNCATE PARTITION p1;
```

**实现思路**：将该分区内的region数据truncate即可

#### **5.5.1.4 range分区拆分与合并**

```sql
// range分区拆分
ALTER TABLE members REORGANIZE PARTITION p0 INTO (
    PARTITION s0 VALUES LESS THAN (1960),
    PARTITION s1 VALUES LESS THAN (1990)
);
// range分区合并
ALTER TABLE members REORGANIZE PARTITION s0,s1 INTO (
    PARTITION p0 VALUES LESS THAN (1990)
);
```

- range分区只能合并连续的分区，且合并之后的范围必须与之前的进行合并的分区范围一致

- range分区拆分之后的新分区范围必须和之前要拆分的分区范围一致

**实现思路：**复用online ddl流程将数据写入新分区

- 考虑老分区数据处理

- 考虑ddl期间数据DML操作

### 5.5.2 hash分区修改

#### 5.5.2.1 hash分区增加

```sql
CREATE TABLE employees (
    id INT NOT NULL,
    fname VARCHAR(30),
    lname VARCHAR(30),
    hired DATE NOT NULL DEFAULT '1970-01-01',
    separated DATE DEFAULT '9999-12-31',
    job_code INT,
    store_id INT
)

PARTITION BY HASH(store_id)
PARTITIONS 4;

// hash分区增加6个分区 
ALTER TABLE employees ADD PARTITION PARTITIONS 6;
```

#### 5.5.2.2 hash分区删除

```sql
// 删除指定个数分区表，如果分区数小于删除值，会报错 
ALTER TABLE employees COALESCE PARTITION 2;
```

# 六、已有数据迁移

## 表数据

重新导数据

## binlog数据

pap集群new_pap_binlog分区为userid%30

```plain
CREATE TABLE `new_pap_binlog` (
  `ts` bigint(20) NOT NULL ,
  `txn_id` bigint(20) NOT NULL DEFAULT '0' ,
  `binlog_type` bigint(20) NOT NULL DEFAULT '0' ,
  `partition_key` bigint(20) NOT NULL DEFAULT '0' ,
  `start_ts` bigint(20) NOT NULL DEFAULT '0' ,
  `primary_region_id` bigint(20) NOT NULL DEFAULT '0' ,
  `binlog_region_id` bigint(20) NOT NULL DEFAULT '0' ,
  `binlog_row_cnt` bigint(20) NOT NULL DEFAULT '1' ,
 PRIMARY KEY (`ts`) COMMENT '{"index_state":"IS_PUBLIC", "hint_status":"IHS_NORMAL"}'
) ENGINE=Binlog DEFAULT CHARSET=utf8 AVG_ROW_LENGTH=50 COMMENT='{"resource_tag":"binlog-pap-bj", "replica_num":3, "region_split_lines":2097152, "region_num":3, "namespace":"FENGCHAO"}'
PARTITION BY HASH (partition_key) 
PARTITIONS 30
```

pap集群strategy_binlog分区为userid%8

```plain
CREATE TABLE `strategy_binlog` (
  `ts` bigint(20) NOT NULL ,
  `txn_id` bigint(20) NOT NULL DEFAULT '0' ,
  `binlog_type` bigint(20) NOT NULL DEFAULT '0' ,
  `partition_key` bigint(20) NOT NULL DEFAULT '0' ,
  `start_ts` bigint(20) NOT NULL DEFAULT '0' ,
  `primary_region_id` bigint(20) NOT NULL DEFAULT '0' ,
  `binlog_region_id` bigint(20) NOT NULL DEFAULT '0' ,
  `binlog_row_cnt` bigint(20) NOT NULL DEFAULT '1' ,
 PRIMARY KEY (`ts`) COMMENT '{"index_state":"IS_PUBLIC", "hint_status":"IHS_NORMAL"}'
) ENGINE=Binlog DEFAULT CHARSET=utf8 AVG_ROW_LENGTH=50 COMMENT='{"resource_tag":"binlog-pap-bj", "replica_num":3, "region_split_lines":2097152, "region_num":3, "namespace":"FENGCHAO"}'
PARTITION BY HASH (partition_key) 
PARTITIONS 8
```

58库分区((userid&0x700)>>6) + (userid&3)，要和58库分区规则一样如何重新弄数据？

大概流程：

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/meta%E5%8A%9F%E8%83%BD/%E5%88%86%E5%8C%BA%E5%8A%9F%E8%83%BD/resources/PARTITION%E5%8A%9F%E8%83%BD%E4%BA%8C%E6%9C%9F_image_005.png)

# 七、参加资料

- 

- [TiDB Table Partition 的实现](https://zhuanlan.zhihu.com/p/47909702)

- [http://mysql.taobao.org/monthly/2017/11/09/](http://mysql.taobao.org/monthly/2017/11/09/)

- [https://dev.mysql.com/doc/refman/8.0/en/partitioning.html](https://dev.mysql.com/doc/refman/8.0/en/partitioning.html)

- [https://zhuanlan.zhihu.com/p/544366920](https://zhuanlan.zhihu.com/p/544366920)

- [https://zhuanlan.zhihu.com/p/424174858](https://zhuanlan.zhihu.com/p/424174858)

- [https://zhuanlan.zhihu.com/p/353697706](https://zhuanlan.zhihu.com/p/353697706)

