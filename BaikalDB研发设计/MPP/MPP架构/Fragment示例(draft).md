# Fragment示例(draft)

# 一、子查询

简单示例：

/*{"mpp":true}*/explain format='plan' select * from (select id, max(id) as m from test_all_type where id>0 group by test_date order by test_date) a where a.m > 10;

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/resources/Fragment%E7%A4%BA%E4%BE%8B(draft)_image_001.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/resources/Fragment%E7%A4%BA%E4%BE%8B(draft)_image_002.png)

复杂示例：

/*{"mpp":true}*/EXPLAIN format='plan' select * from (select id,test_time,test_date,k1,sum(k1) from (select id,test_date,test_time, count(1) as k1 from test_all_type where id>0 group by test_time) a group by id,test_time) c order by test_time limit 1\G

/*{"mpp":true}*/EXPLAIN format='plan' select * from (select id,test_time,test_date,k1,sum(k1) from (select id,test_date,test_time, count(1) as k1 from test_all_type where id>0 group by test_date) a group by id,test_time) c order by test_time limit 1\G

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/resources/Fragment%E7%A4%BA%E4%BE%8B(draft)_image_003.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/resources/Fragment%E7%A4%BA%E4%BE%8B(draft)_image_004.png)

# 二、Join

/*{"mpp":true}*/explain format='plan' select a.id, a.test_time, b.id,b.test_date,count(1)  from test_all_type a  join (select id,test_date from test_all_type where id>0 group by test_date) b on a.id=b.id group by a.id\G

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/resources/Fragment%E7%A4%BA%E4%BE%8B(draft)_image_005.png)

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/MPP/MPP%E6%9E%B6%E6%9E%84/resources/Fragment%E7%A4%BA%E4%BE%8B(draft)_image_006.png)

如果最上层agg和join属性不匹配，会生成对应的merge_agg

PacketNode -> ER

ES -> MergeAgg -> ER

ES -> Agg -> Join -> xxx

# 三、Limit

中间查询出现的limit和sort，都强制SinglePartitionType保证语义，会单点进行limit、sort

TODO: 优化

# 四、pb元信息示例

```cpp
mysql> /*{"mpp":true}*/explain format='plan' select a.id, a.test_time, b.id,b.test_date,count(1)  from test_all_type a  join (select id,test_date from test_all_type where id>0 ) b on a.id=b.id group by a.id\G

Plan: fragment_id: 0
physical_plan:nodes {
  node_type: PACKET_NODE
  num_children: 1
  limit: -1
  derive_node {
    packet_node {
      op_type: OP_SELECT
      projections {
        nodes {
          node_type: SLOT_REF
          col_type: INT64
          num_children: 0
          derive_node {
            tuple_id: 0
            slot_id: 1
            field_id: 1
          }
          col_flag: 0
        }
        database: "d1"
        table: "test_all_type"
      }
      projections {
        nodes {
          node_type: SLOT_REF
          col_type: TIME
          num_children: 0
          derive_node {
            tuple_id: 0
            slot_id: 2
            field_id: 14
          }
          col_flag: 0
        }
        database: "d1"
        table: "test_all_type"
      }
      projections {
        nodes {
          node_type: SLOT_REF
          col_type: INVALID_TYPE
          num_children: 0
          derive_node {
            tuple_id: 2
            slot_id: 1
            field_id: 1
          }
          col_flag: 0
        }
      }
      projections {
        nodes {
          node_type: SLOT_REF
          col_type: INVALID_TYPE
          num_children: 0
          derive_node {
            tuple_id: 2
            slot_id: 2
            field_id: 2
          }
          col_flag: 0
        }
      }
      projections {
        nodes {
          node_type: AGG_EXPR
          col_type: INVALID_TYPE
          num_children: 1
          fn {
            name: "count"
            fn_op: 1
            has_var_args: false
          }
          derive_node {
            tuple_id: 3
            slot_id: 1
            intermediate_slot_id: 1
          }
        }
        nodes {
          node_type: INT_LITERAL
          col_type: INT64
          num_children: 0
          derive_node {
            int_val: 1
          }
        }
      }
      col_names: "id"
      col_names: "test_time"
      col_names: "id"
      col_names: "test_date"
      col_names: "count(1)"
    }
  }
  is_explain: true
}
nodes {
  node_type: EXCHANGE_RECEIVER_NODE
  num_children: 0
  limit: 0
  derive_node {
    exchange_receiver {
      log_id: 14121587621004104087
      fragment_id: 0
      sender_fragment_id: 1
      fragment_instance_id: 0
      node_id: 0
      sender_destinations {
        fragment_instance_id: 4294967296
        node_id: 0
        address: "10.138.58.4:0"
      }
      sender_destinations {
        fragment_instance_id: 4294967297
        node_id: 0
        address: "127.0.0.1:8991"
      }
      sender_destinations {
        fragment_instance_id: 4294967298
        node_id: 0
        address: "127.0.0.1:8992"
      }
      partition_property {
        type: SinglePartitionType
      }
      schema: "0_1: int64\n0_2: int32\n2_1: int64\n2_2: uint32\n3_1: int64"
    }
  }
}

*************************** 2. row ***************************
Plan: fragment_id: 1
physical_plan:nodes {
  node_type: EXCHANGE_SENDER_NODE
  num_children: 1
  limit: 0
  derive_node {
    exchange_sender {
      log_id: 14121587621004104087
      fragment_id: 1
      receiver_fragment_id: 0
      fragment_instance_id: 0
      node_id: 0
      receiver_destinations {
        fragment_instance_id: 0
        node_id: 0
        address: "10.138.58.4:0"
      }
      fragment_destinations {
        fragment_instance_id: 4294967296
        node_id: 0
        address: "10.138.58.4:0"
      }
      fragment_destinations {
        fragment_instance_id: 4294967297
        node_id: 0
        address: "127.0.0.1:8991"
      }
      fragment_destinations {
        fragment_instance_id: 4294967298
        node_id: 0
        address: "127.0.0.1:8992"
      }
      partition_property {
        type: SinglePartitionType
      }
    }
  }
}
nodes {
  node_type: AGG_NODE
  num_children: 1
  limit: -1
  derive_node {
    agg_node {
      group_exprs {
        nodes {
          node_type: SLOT_REF
          col_type: INT64
          num_children: 0
          derive_node {
            tuple_id: 0
            slot_id: 1
            field_id: 1
          }
          col_flag: 0
          charset: CS_UNKNOWN
        }
      }
      agg_funcs {
        nodes {
          node_type: AGG_EXPR
          col_type: INT64
          num_children: 1
          fn {
            name: "count"
            fn_op: 1
            has_var_args: false
          }
          derive_node {
            tuple_id: 3
            slot_id: 1
            intermediate_slot_id: 1
          }
          col_flag: 0
          charset: CS_UNKNOWN
        }
        nodes {
          node_type: INT_LITERAL
          col_type: INT64
          num_children: 0
          derive_node {
            int_val: 1
          }
          col_flag: 0
          charset: CS_UNKNOWN
        }
      }
      agg_tuple_id: 3
      arrow_ignore_tuple_id: -1
    }
  }
  is_explain: true
}
nodes {
  node_type: JOIN_NODE
  num_children: 2
  limit: -1
  derive_node {
    join_node {
      join_type: INNER_JOIN
      conditions {
        nodes {
          node_type: FUNCTION_CALL
          col_type: BOOL
          num_children: 2
          fn {
            name: "eq_int_int"
            fn_op: 15
            arg_types: INT64
            arg_types: INT64
            return_type: BOOL
          }
          col_flag: 0
          charset: CS_UNKNOWN
        }
        nodes {
          node_type: SLOT_REF
          col_type: INT64
          num_children: 0
          derive_node {
            tuple_id: 0
            slot_id: 1
            field_id: 1
          }
          col_flag: 0
          charset: CS_UNKNOWN
        }
        nodes {
          node_type: SLOT_REF
          col_type: INT64
          num_children: 0
          derive_node {
            tuple_id: 2
            slot_id: 1
            field_id: 1
          }
          col_flag: 0
          charset: CS_UNKNOWN
        }
      }
      left_tuple_ids: 0
      left_table_ids: 332
      right_tuple_ids: 2
      right_table_ids: -2
    }
  }
  is_explain: true
}
nodes {
  node_type: EXCHANGE_RECEIVER_NODE
  num_children: 0
  limit: 0
  derive_node {
    exchange_receiver {
      log_id: 14121587621004104087
      fragment_id: 1
      sender_fragment_id: 2
      fragment_instance_id: 0
      node_id: 1
      regions {
        region_id: 1069
        table_name: "test_all_type"
        table_id: 332
        partition_id: 0
        replica_num: 3
        version: 1
        conf_version: 19
        peers: "10.138.58.4:8411"
        peers: "10.138.58.4:8413"
        peers: "10.138.58.4:8414"
        leader: "10.138.58.4:8411"
        status: IDLE
        used_size: 201979
        log_index: 4587
        can_add_peer: true
        parent: 0
        timestamp: 1698996781
        num_table_lines: 4000
        main_table_id: 332
        is_binlog_region: false
      }
      partition_property {
        type: HashPartitionType
        hash_cols: "0_1"
      }
      schema: "0_1: int64\n0_2: int32"
    }
  }
}
nodes {
  node_type: SELECT_MANAGER_NODE
  num_children: 1
  limit: -1
}
nodes {
  node_type: DUAL_SCAN_NODE
  num_children: 0
  limit: -1
  derive_node {
    scan_node {
      tuple_id: 2
      table_id: -2
    }
  }
  is_explain: true
  is_get_keypoint: false
}

nodes {
  node_type: PACKET_NODE
  num_children: 1
  limit: -1
  derive_node {
    packet_node {
      op_type: OP_SELECT
      projections {
        nodes {
          node_type: SLOT_REF
          col_type: INT64
          num_children: 0
          derive_node {
            tuple_id: 1
            slot_id: 1
            field_id: 1
          }
          col_flag: 0
        }
        database: "d1"
        table: "test_all_type"
      }
      projections {
        nodes {
          node_type: SLOT_REF
          col_type: DATE
          num_children: 0
          derive_node {
            tuple_id: 1
            slot_id: 2
            field_id: 13
          }
          col_flag: 0
        }
        database: "d1"
        table: "test_all_type"
      }
      col_names: "id"
      col_names: "test_date"
    }
  }
  is_explain: true
}
nodes {
  node_type: EXCHANGE_RECEIVER_NODE
  num_children: 0
  limit: 0
  derive_node {
    exchange_receiver {
      log_id: 14121587621004104087
      fragment_id: 1
      sender_fragment_id: 3
      fragment_instance_id: 0
      node_id: 2
      regions {
        region_id: 1069
        table_name: "test_all_type"
        table_id: 332
        partition_id: 0
        replica_num: 3
        version: 1
        conf_version: 19
        peers: "10.138.58.4:8411"
        peers: "10.138.58.4:8413"
        peers: "10.138.58.4:8414"
        leader: "10.138.58.4:8411"
        status: IDLE
        used_size: 201979
        log_index: 4587
        can_add_peer: true
        parent: 0
        timestamp: 1698996781
        num_table_lines: 4000
        main_table_id: 332
        is_binlog_region: false
      }
      partition_property {
        type: HashPartitionType
        hash_cols: "1_1"
      }
      schema: "1_1: int64\n1_2: uint32"
    }
  }
}

*************************** 3. row ***************************
Plan: fragment_id: 2
physical_plan:nodes {
  node_type: EXCHANGE_SENDER_NODE
  num_children: 1
  limit: 0
  derive_node {
    exchange_sender {
      log_id: 14121587621004104087
      fragment_id: 2
      receiver_fragment_id: 1
      fragment_instance_id: 0
      node_id: 1
      receiver_destinations {
        fragment_instance_id: 4294967296
        node_id: 0
        address: "10.138.58.4:0"
      }
      receiver_destinations {
        fragment_instance_id: 4294967297
        node_id: 0
        address: "127.0.0.1:8991"
      }
      receiver_destinations {
        fragment_instance_id: 4294967298
        node_id: 0
        address: "127.0.0.1:8992"
      }
      partition_property {
        type: HashPartitionType
        hash_cols: "0_1"
      }
    }
  }
}
nodes {
  node_type: SCAN_NODE
  num_children: 0
  limit: -1
  derive_node {
    scan_node {
      tuple_id: 0
      table_id: 332
      indexes: "\010\314\002\022\0000\000"
      use_indexes: 332
      engine: ROCKSDB
    }
  }
  is_explain: true
  is_get_keypoint: false
}

*************************** 4. row ***************************
Plan: fragment_id: 3
physical_plan:nodes {
  node_type: EXCHANGE_SENDER_NODE
  num_children: 1
  limit: 0
  derive_node {
    exchange_sender {
      log_id: 14121587621004104087
      fragment_id: 3
      receiver_fragment_id: 1
      fragment_instance_id: 0
      node_id: 2
      receiver_destinations {
        fragment_instance_id: 4294967296
        node_id: 0
        address: "10.138.58.4:0"
      }
      receiver_destinations {
        fragment_instance_id: 4294967297
        node_id: 0
        address: "127.0.0.1:8991"
      }
      receiver_destinations {
        fragment_instance_id: 4294967298
        node_id: 0
        address: "127.0.0.1:8992"
      }
      partition_property {
        type: HashPartitionType
        hash_cols: "1_1"
      }
    }
  }
}
nodes {
  node_type: WHERE_FILTER_NODE
  num_children: 1
  limit: -1
  derive_node {
    raw_filter_node {
    }
  }
  is_explain: true
}
nodes {
  node_type: SCAN_NODE
  num_children: 0
  limit: -1
  derive_node {
    scan_node {
      tuple_id: 1
      table_id: 332
      indexes: "\010\314\002\022\032(\0010\0008\001@\000H\000Z\010\200\000\000\000\000\000\000\000b\000h\001p\0000\000H\000"
      use_indexes: 332
      engine: ROCKSDB
    }
  }
  is_explain: true
  is_get_keypoint: false
}

```

