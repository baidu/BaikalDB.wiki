# 谓词下推及join_node实现

一、谓词下推

谓词下推的设计主要参考的是这篇文章 [https://pingcap.com/blog-cn/tidb-source-code-reading-7/](https://pingcap.com/blog-cn/tidb-source-code-reading-7/)。

谓词下推分两步，第一步将左外连接和右外连接转化为内连接。

左向外连接的结果集包括左表的所有行，而不仅仅是连接列所匹配的行。如果左表的某行在右表中没有匹配的行，则在结果集右边补 NULL。做谓词下推时，如果我们知道接下来的的谓词条件一定会把包含 NULL 的行全部都过滤掉，那么做外连接就没意义了，可以直接改写成内连接。

什么情况会过滤掉 NULL 呢？比如，某个谓词的表达式用 NULL 计算后会得到 false；或者多个谓词用 AND 条件连接，其中一个会过滤 NULL；又或者用 OR 条件连接，其中每个都是过滤 NULL 的。

join_node内部在处理表达式是否会过滤掉null时做了简化。

如果表达式中只包含inner_join表中的列，则该表达式中只要不包含null谓词，则一定可以将外连接转为内连接。若 select * from a left join b on a.id = b.id where b.field_a > 10;

如果表达式中包含inner_join 和 outer_join的列，则该表达式中除了不能包含null谓词之外，也不能包含 or 谓词。

比如 select * from a left join b on a.id = b.id where b.field_a > 10 or a.field_a > 3; 这条sql是不能转成inner join的。

第二步是做谓词下推。谓词下推的接口是：int  JoinNode::predicate_pushdown(std::vector<ExprNode*>& input_exprs)；

predicate_pushdown 函数处理当前的查询计划 ，参数 input_exprs 表示要添加的过滤条件。input_exprs同时是一个输出参数，表示该结点无法下推的条件。

对于内连接，可以把左条件，和右条件，分别向左右子节点下推。等值条件和其它条件保留在当前的 Join 算子中。

对于 left/right join， where filter 和 join condition下推逻辑不同, 以left join为例。where filter  左表的条件可以下推到左表，右表不可以下推。

join condition 右表的条件下推到右表，左表不可以下推。

二、join_node 实现

目前baikaldb只实现了一种join方式，我们暂且称之为hash_join。对于inner_join而言， 左表为outer表，右表为inner表。对于类似 Left Outer Join 这种 Outer Join 来说，我们都只能使用 Right 表充当 Inner 表并在之上建哈希表，使用 Left 表来当 Outer 表，也就是我们的驱动表。right outer join 的outer 表和inner表与left outer join 相反。

join_node的执行分为以下几个步骤，前三步对于inner join 和 outer join是相同的。

1、读取outer表的所有数据

2、通过 Join Key 以及outer中的数据构造 Inner 表的条件。假如 join的条件是outer.id = inner.id, 从outer表里取出来的id值为1， 2， 3。则将inner表的filter条件构造为 inner.id in (1, 2, 3)

3、对inner 表重新做谓词下推 和 路由选择

对于inner join 接下来的操作是：

4、对于outer表构造hash表

5、对 inner表 中的每一行数据，与 hash 中的每一条数据执行 Join 操作并输出结果

对于outer join 接下来的操作是：

4、读取inner 表中的所有数据, 建立hash结构

5、对outer表中的每一行数据，与 hash 中的每一条数据执行 Join 操作并输出结果

