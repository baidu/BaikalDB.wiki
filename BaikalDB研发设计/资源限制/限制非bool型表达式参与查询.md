# 限制非bool型表达式参与查询

# 整体情况概览:

and和or可能的参与情形1.条件过滤中仅仅只含有and2.条件过滤中只含有or3.条件过滤中既含有and又含有or

# 非bool型表达式

eg1: select * from tbl where a>10 and 1该语句为非bool型

eg2: select * from tbl where a>10 and 2=1该语句为bool型

# 思路整理:

不论是and还是or类型的function，我们只需要

①and类型function只需要判断and的返回类型col_type即可确定是否为bool型

②and和or混合情况:只需要判断其孩子节点的返回类型是否为col_type即可

# 源码解析:

## 表达式节点基类和其继承类之间的关系

baikaldb的各类表达式相关节点抽象对应的基类为:class ExprNode，位于include/expr/expr_node.h中，随后:

①SlotRef(select c, d from where a>1 and b>1，表示返回的数据，字段c就是一个slot)

②ScalarFnCall(标量函数 > < >= <= + - *这些操作符都是)

③RowExpr(行表达式类型(a, b) > (10, 9))

④ Literal  (a > 1，1这种就是INT类型的Literal)

⑤AggFnCall (max, min, sum, count这些函数)

⑥AndPredicate OrPredicate NotPredicate IsNullPredicate IsTruePredicate等谓词相关节点继承自ScalarFnCall

上述前六种节点，都是表达式节点的属性特化，都继承自ExprNode。

## 表达式节点的类型相关

在sql正式在store执行时，我们需要类型推导和表达式预计算和类型推导，对应函数为const_pre_calc()和type_inferer()，在include/expr/expr_node.h的int expr_optimize()中调用。实现为于src/expr/expr_node.cpp文件。

### ScalarFnCall::type_inferer()实现

#### 需要推导的类型

```cpp
message ExprNode {
    required ExprNodeType node_type = 1;
    required PrimitiveType col_type = 2;
    required int32 num_children = 3;
    optional Function fn = 4;
    optional DeriveExprNode derive_node = 5;
    optional uint32 col_flag = 6;
};
message Function {
    //name='le_int_int' fn_op=(sql parser op type)
    required string name = 1;
    required int32  fn_op = 2;
    repeated PrimitiveType arg_types = 3;
    optional PrimitiveType return_type = 4;
    optional bool has_var_args = 5;
};
```

#### 节点的前序遍历调用过程

ExprNode表达式节点的组成为图中pb结构所示，类型推导主要是解决ExprNodeType、PrimitiveType、Function中的arg_type函数的入参类型和return_type返回类型。其核心实现过程，即遍历方式为前序遍历，自下而上推导回溯:

```cpp
//这个是常见的树的递归的遍历方法，前序遍历，类型推导是基于这种思想实现的
void preorder_travel(ExprNode* expr) {
	if (expr->_children.size() == 0) {
		return;
	}
	for (size_t i = 0; i < expr->_children.size(); i++) {
		preorder_travel(expr->_children[i]);
	}	
}
```

因此在ScalarFnCall::type_inferer()实现过程中，子类ScalarFnCall::type_infer()重写基类type_inferer()，基类ExprNode::type_inferer()扮演前序遍历的角色，完成整棵子树的前序遍历。由于include/expr.expr_node.h中定义了_children成员，保存了当前expr_node节点的所有children，故其实现过程体现为如下:

```cpp
int ScalarFnCall::type_inferer() {
	/*省略部分代码*/
	int ret = 0;
	ret = ExprNode::type_inferer();
    /*省略部分代码*/
}

int ExprNode::type_inferer() {
	for (auto c : _children) {
      	int ret = 0;
        ret = c->type_inferer();
        if (ret < 0) {
                return ret;
        }
    }
    return 0;
}
```

#### 推导实现逻辑分块说明

##### 推导exr_node的列类型(col_type)

```cpp
int ScalarFnCall::type_inferer() {
    /*
		前序遍历代码，此处省略
	*/
    // 兼容mysql， predicate 处理成列的类型
    switch (_fn.fn_op()) { 
	//eg: select * from table1 where a>1 => (>就是当前的ScalarFnCall，孩子为_children[0]和_children[1]，对应slot_ref:a和INT_LITERAL:1)
        case parser::FT_EQ:
        case parser::FT_IN:
        case parser::FT_NE:
        case parser::FT_GE:
        case parser::FT_GT:
        case parser::FT_LE:
        case parser::FT_LT: {
            if (_children[0]->is_slot_ref() && _children[1]->is_constant()) {
                for (size_t i = 1; i < children_size(); i++) {
                    _children[i]->set_col_type(_children[0]->col_type());
                }
            } else if (_children[0]->is_row_expr() && !_children[0]->is_constant() && _children[1]->is_constant()) {
                std::map<size_t, SlotRef*> slots;
                static_cast<RowExpr*>(_children[0])->get_all_slot_ref(&slots);
                for (uint32_t i = 1; i < children_size(); i++) {
                    for (auto& pair : slots) {
                        size_t idx = pair.first;
                        pb::PrimitiveType tp = pair.second->col_type();
                        _children[i]->children(idx)->set_col_type(tp);
                    }
                }
            }
            break;
        } 
        default:
            break;
    }
  	/*省略和讲解无关的代码*/
}
```

#### 表达式类型整理

expr类型推导方式ScalarFnCall函数：~ ! - + - * / % << >> & | ^ == != > >= < <= IN && || xor对于 a < 1这类其中操作数是列引用，另一个操作数的类型为引用的列的类型(a,b) > (11,22)这类由行表达式组成的，会根据所有列的类型进行类型提升得到最后的类型返回类型根据函数类型进行相应设置AggFnCallcount——int64avg——doublesum，max，min——和列类型一致hll——hll类型FuncExprstruct FuncExpr : public ExprNode {
    String fn_name;
    FuncType func_type = FT_COMMON;
    bool is_not = false;
    bool distinct = false;
    bool is_star = false;
    FuncExpr() {
        fn_name = nullptr;
        expr_type = ET_FUNC;
    }
    bool has_subquery() const;
    virtual void print() const override {
        std::cout << "func:" << func_type << " fn_name:" << fn_name << std::endl;
    }
    virtual void to_stream(std::ostream& os) const override;

    static FuncExpr* new_unary_op_node(FuncType t, Node* arg1, butil::Arena& arena);
    static FuncExpr* new_binary_op_node(FuncType t, Node* arg1, Node* arg2, butil::Arena& arena);
    static FuncExpr* new_ternary_op_node(FuncType t, Node* arg1, Node* arg2, Node* arg3, butil::Arena& arena);
};利用explain format=='plan'打印的执行计划中的信息可知，FuncExpr目的是抽象ScalarFnCalll类型算子中的一些属性描述，描述FnCall的算子类型和函数名fn_name，如常见的&&|| xor like between regexp等表达式算子

# 线上出现的非bool型sql:

①[select dict_node.node_id as dict_node_node_id, dict_node.dict_id as dict_node_dict_id, dict_node.value as dict_node_value, dict_node.parent_id as dict_node_parent_id, dict_node.list_num as dict_node_list_num, dict_node.field as dict_node_field, dict_node.deleted as dict_node_deleted, dict_node.updater as dict_node_updater, dict_node.update_time as dict_node_update_time from dict_node dict_node

left join dict_structure dict_structure on dict_node.dict_id = dict_structure.dict_id where match (dict_node.value) against ('°ٶÈ') and dict_structure.dict_name = 'app_name_package_name_sign' and dict_structure.defaulted = 1 and dict_structure.status in (1,2,4) and dict_node.deleted = 0 and dict_node.field in ('name','pacakage')]

> match_against函数先前类型推导不充分，导致结果为非bool型，现在已经修改好后上线。

②SELECT * FROM fcbiz_lemon.tb_ocpc_flow WHERE order_id=154402692009 AND send_status = 2 AND status =600 AND intercept_reason

> select语句中的where后的and条件中，不要出现and intercept_reason这种情况，intercept_reason会被推导为非bool型sql，后续会被禁止

③报警日志:

NOTICE: 02-15 11:45:49:537: baikaldb * 22496 [state_machine.cpp:439][_print_query_time][60503204322539]common_query: family=[fcbiz_lemon] table=[tb_product_category] op_type=[3] cmd=[0x3] plat=[test] ip=[10.24.2.53:34978] fd=[1505] cost=[6713] field_time=[58 632 6631 0 22 0 0 0 0] row=[22] scan_row=[23] bufsize=[11] key=[0] changeid=[0] logid=[5087143851450940605] traceid=[] family_ip=[] cache=[0] stmt_name=[] user=[e0_test_user] charset=[utf8] errno=[1000] txn=[0:0] 1pc=[0] sign=[13690627376954885124] region_count=[1] sqllen=[222] sql=[update tb_product_category set level = m_level and update_time = now() where id in (24660,24661,24662,24663,24664,24665,24666,24667,24668,24669,24670,24671,24672,24673,24674,24675,24676,24677,24678,24679,24680,24681,24682)] id=[0] bkup=[0]

> 错误说明:set操作用and连接，ann优先级较高，因此实际执行过程中, set level = ( m_level and update_time = now( ) )。set_level被置为括号内整体的结果，与实际直观的想法不一致。同时，m_level被推导为slot_ref非bool型，导致报警。

# 出现不含有where的类型:

WARNING: 02-09 17:05:49:580: baikaldb * 15922 [update_planner.cpp:193][parse_where][7387343774609]update sql [update app_push_url set change_type='1,2,3,4,5,6,7,8,9,10']

> update set语句中不含有where条件，这种sql写法可能会导致全表更新，尽量在update语句中带上过滤条件，避免误写sql导致全表更新，导致case产生

