# 优化or逻辑不使用索引

## 1. 背景

or逻辑不能不使用索引

## 2. 设计目标

将or逻辑用in逻辑替换，优化sql执行效率

## 3. 整体设计

### 3.1 现状

```cpp
例子1: select id from student where (name1 = '1' and age1=1 ) or (name1='2' and age1=2) or (name1='3' and age1 =3);
```

1. 上述where表达式会转化成形如图 3-1的一棵树，类型为parser::ExprNode

图 3-1

2. 在flatten_filter中解析这颗树，生成vector<pb:Expr>。最终在逻辑计划中构造出pb::FilterNode。

3. FilterNode 在物理计划中做一些表达式优化

### 3.2 升级点

#### 3.2.1 LogicalPlanner

##### 3.2.1.1 or、and节点由二叉树转为多叉树

首先将把or节点和and节点都转化成多叉树，便于后续对比儿子是否一致，伪码如下。图3-1转化成如图3-2所示。

1. 把root下面所有的儿子入栈

2. 依次取栈顶节点，判断是不是or/and节点，如果是把他的儿子都取出来放入栈，如果不是把他放入list中

3. 最终list中的节点就是or/and的儿子节点

同时orPredicate/andPredicate中get_value也修改为多叉树计算方式

```cpp
create_or_n_ary_predicate(parser::ExprNode* item) {
    std::vector<parser::Node*> or_node_list;
    std::stack<parser::Node*> or_node_stack;
    for (int32_t idx = 0; idx < func_item->children.size(); ++idx) {
        or_node_stack.push(func_item->children[idx]);
    }

    while(!or_node_stack.empty()) {
        parser::Node* item = or_node_stack.top();
        or_node_stack.pop();
        const parser::ExprNode* expr_item = (const parser::ExprNode*)item;
        if (expr_item->expr_type == parser::ET_FUNC) {
            parser::FuncExpr* func_item = (parser::FuncExpr*)expr_item;
            if (func_item->func_type == parser::FT_LOGIC_OR) {
                for (int32_t idx = 0; idx < func_item->children.size(); ++idx) {
                    or_node_stack.push(func_item->children[idx]);
                }
            } else {
                or_node_list.push_back(item);
            }
        }
    }
    
    // 因为入栈会把顺序倒转，为了顺序一致，需要从后遍历
    for (int i = or_node_list.size() - 1; i >= 0; i--) {
        if (0 != create_expr_tree(or_node_list[i], expr, options)) {
            DB_WARNING("create ornode child expr failed");
            return -1;
        }
    }
}
```

图 3-1

#### 3.2.2 PhysicalPlanner

在物理计划处理的原因：

1. parser::ExprNode 有内存优化，不易更改

2. pb::Expr 不易对比儿子是否相同，需要等FilterNode构建完后，再做对比

3. ExprNode中有优化，如children_swap会把右边的slot_ref节点换到左边，做到格式统一

##### 3.2.2.1 判断儿子是否一致

判断or节点下的儿子是否一致，需要注意的点：

1. (a = 1 and b =1) or (b = 2 and a = 2) 需要先转换成 (a = 1 and b =1) or (a = 2 and b = 2) // 对这种情况可以通过下面的slot_ref排序，来避免

2. 限制：

   1. 限制树的高度不超过4层;  

   2. 树中只能出现 and, or, function_call, slot_ref, literal // 对于in节点以后有需要可以添加

   3. and节点下面最多63个儿子（序列化使用uint64）; 

   4. funtion_call节点只能是eq，且他的左儿子一定是slot_ref，右儿子一定是literal且为const

   5. 只处理单表，如果是多表，slot_id在不同的表之间会一样导致序列化不能判断儿子是否相同

   6. 综上，会被优化的树有

      1. a  = 1 or a = 2 or a = 3

      2. (a = 1 and b = 2 and c = 3) or (a = 4 and b = 5 and c = 6)

3. 判断流程：

   1. 判断是否root节点为OR_PREDICATE

   2. 判断是否儿子都是 and 或者 都是eq

   3. 对一棵树进行slot_ref序列化为一个uint64，来两两比较树是否相同，序列化也针对node_type是eq还是and进行序列化

```cpp
int ExprNode::serialize_tree(uint64_t& serialize_slot_id) {
    if (node_type() == pb::AND_PREDICATE) {
        for (auto& child: _children) {
            if (child == nullptr) {
                DB_FATAL("child is nullptr"); 
                return -1;
            }
            int32_t slot_id = static_cast<SlotRef*>(child->children(0))->slot_id();
            if (slot_id > 63) {
                return -1;
            }
            serialize_slot_id |= 1 << slot_id;
        }
    } else if (is_function_eq()) {
        if (_children[0] == nullptr) {
            DB_FATAL("child 0 is nullptr");
            return -1;
        }
        int32_t slot_id = static_cast<SlotRef*>(_children[0])->slot_id();
        if (slot_id > 63) {
            return -1;
        }
        serialize_slot_id |= 1 << slot_id;
    }
    return 0;
}
```

##### 3.2.2.2 改写符合条件的or节点为in

如果or节点下的**儿子都是相同**的，且**儿子是LOGIC_AND/ LOGIC_OR组成**的，那么将其改写为FT_IN，将图3-2修改为形如图3-3

收集儿子节点到left_list和right_list中， left_list可以理解为slot_ref_list， right_list可以理解为literal_list：

1. 对于FUNCTION_CALL，则将第一个slot_ref 放入left_list， 将literal 放入right_list 

2. 对于AND_PREDICATE，需要先对将节点**根据slot_id进行排序**，将第一个and下面的slot_ref用row_expr包住放入left_list, 将literal也用row_expr用放入right_list。

3. 防止内存泄露，需要将function_call和他的孩子断开连接，即**clear_children**

4. merge: 将left_list 放入in的左节点，right_list 作为孩子依次加入in_predicate

图3-3

#### 3.2.3 表达式优化

表达式优化如【(a=0 and b = 0) or (a=1 and b = 1) or c =1】等case，等积累一下样例后期再做一次评审

##### 3.2.3.1 本次优化不支持的表达式

```cpp
表达式1: (a = 1 and b = 1 and (c = 1 or d = 1)) or  (a = 1 and b = 1 and (c = 1 or d = 1)) 因为or节点的孩子不相同
表达式2: (a=0 and b = 0) or (a=1 and b = 1) or c =1 or节点的孩子不相同
```

## 4.自测

自测case

```cpp
例子1
select * from student where age1 = 1 or age1 = 2 or age1 = 3;
select * from student where age1 in (1,2,3);
print_expr_info 符合预期
node_type: SLOT_REF tuple_id:0 slot_id:4
node_type: INT_LITERAL tuple_id:-1 slot_id:-1
node_type: INT_LITERAL tuple_id:-1 slot_id:-1
node_type: INT_LITERAL tuple_id:-1 slot_id:-1

例子2
select * from student where (age1 = 1 and age2 = 1) or (age1 = 2 and age2 = 2) or (age1 = 3 and age2 = 3);
select * from student where (age1,age2) in ((1,1),(2,2),(3,3));
print_expr_info 符合预期
node_type: IN_PREDICATE tuple_id:-1 slot_id:-1
node_type: ROW_EXPR tuple_id:-1 slot_id:-1
node_type: SLOT_REF tuple_id:0 slot_id:4
node_type: SLOT_REF tuple_id:0 slot_id:5
node_type: ROW_EXPR tuple_id:-1 slot_id:-1
node_type: INT_LITERAL tuple_id:-1 slot_id:-1
node_type: INT_LITERAL tuple_id:-1 slot_id:-1
node_type: ROW_EXPR tuple_id:-1 slot_id:-1
node_type: INT_LITERAL tuple_id:-1 slot_id:-1
node_type: INT_LITERAL tuple_id:-1 slot_id:-1
node_type: ROW_EXPR tuple_id:-1 slot_id:-1
node_type: INT_LITERAL tuple_id:-1 slot_id:-1
node_type: INT_LITERAL tuple_id:-1 slot_id:-1

例子3
select * from student where (age1 = 1 and age2 = 1 and name1 = "1") or (age1 = 2 and age2 = 2  and name1 = "2") or (age1 = 3 and age2 = 3 and name1 = "3");
select * from student where (age1, age2, name1) in ((1,1,"1"),(2,2,"2"),(3,3,"3"))
print_expr_info 符合预期 // 这里会按照slot_id 排序， 所以slot_id:2会被放到最前面
node_type: IN_PREDICATE tuple_id:-1 slot_id:-1
node_type: ROW_EXPR tuple_id:-1 slot_id:-1
node_type: SLOT_REF tuple_id:0 slot_id:2
node_type: SLOT_REF tuple_id:0 slot_id:4
node_type: SLOT_REF tuple_id:0 slot_id:5
node_type: ROW_EXPR tuple_id:-1 slot_id:-1
node_type: STRING_LITERAL tuple_id:-1 slot_id:-1
node_type: INT_LITERAL tuple_id:-1 slot_id:-1
node_type: INT_LITERAL tuple_id:-1 slot_id:-1
node_type: ROW_EXPR tuple_id:-1 slot_id:-1
node_type: STRING_LITERAL tuple_id:-1 slot_id:-1
node_type: INT_LITERAL tuple_id:-1 slot_id:-1
node_type: INT_LITERAL tuple_id:-1 slot_id:-1
node_type: ROW_EXPR tuple_id:-1 slot_id:-1
node_type: STRING_LITERAL tuple_id:-1 slot_id:-1
node_type: INT_LITERAL tuple_id:-1 slot_id:-1
node_type: INT_LITERAL tuple_id:-1 slot_id:-1

例子6
select * from student where (age1 = 1 and age2 = 1 and name1 = "1") or (age1 = 2 and age2 = 2  and name1 = "2") or name1 = "1"
has_same_child 为false，不优化

例子7
select * from student where (age1 = 1 and (age2 = 1 and name1 = "1")) or (age1 = 2 and (age2 = 2  or name1 = "2")) ;
超过4层，is_vaild_or_optimize_tree为false，不优化

例子8
select * from student where age1 in (1,2, (age2=0 or age2=1)) or age1 in (4,5, (age2=2 or age2=3));
超过4层，不优化

例子8
select * from student where name1 like "11" or name1 like "22";
like predicate, is_vaild_or_optimize_tree为false, 不优化

例子9
select * from in_student where (age1 =1 and age2 = 1 and (name1 = '1' or name1 ='2' or name1 ='3')) or (age1 =2 and age2 = 2 and (name1 = '2' or name1 ='3' or name1 ='4')) or (age1 =3 and age2 = 3 and (name1 = '3' or name1 ='4' or name1 ='5'));
不优化，高度超过四层，走原来的逻辑。验证or打平后和原来一致
```

## 5.风险点

需要check是否有内存泄露
