# union语句概要设计

## 0x01 MySQL union语句

union语句将多个select的结果合起来构成一个结果，多个select语句的列个数和类型必须一样，语法：

```sql
SELECT ...
UNION [ALL | DISTINCT] SELECT ...
[UNION [ALL | DISTINCT] SELECT ...]
```

多个select建议每个select用()扩起来，对最后的结果进行order by limit尤其应该如此。

(select stmt) union (select stmt) union () ... order by limit;

举例：

```sql
(SELECT a FROM t1 WHERE a=10 AND B=1 ORDER BY a LIMIT 10)
UNION
(SELECT a FROM t2 WHERE a=11 AND B=2 ORDER BY a LIMIT 10);

(SELECT a FROM t1 WHERE a=10 AND B=1)
UNION
(SELECT a FROM t2 WHERE a=11 AND B=2)
ORDER BY a LIMIT 10;
```

union语句默认会去重，使用union all保留重复记录。

select userid from (select userid from testa union all select userid from testb) t group by userid having count(userid) = 2;

## 0x02 执行计划

1.在执行LogicalPlanner逻辑计划分析的时候分表生成各个select的逻辑计划加上unionPlanner；

2.在执行PhysicalPlanner物理计划分析中增加一个UnionManagerNode，将select作为UnionManagerNode的孩子，整个物理执行计划树：

![图片](resources/union语句概要设计_image_001.png)

