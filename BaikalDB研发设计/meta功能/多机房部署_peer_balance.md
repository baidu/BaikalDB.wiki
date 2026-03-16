# 多机房部署 & peer balance

### 58库：

**目前：**

pap-bd 2副本，pap-bj 1副本，三副本部署 + watt learner，offline learner

问题：learner拉日志延迟高+性能不好

**预期：**

pap-bd 2副本，pap-bj 1副本，watt 1副本，offline 1副本，五副本部署。

支持物理机房balance，在pap-bd资源满足的情况下（目前pap-bd 100实例全部在一个机房），能保证2副本分别在不同的机房

### pb：

```cpp
message ReplicaDist {
    required string logical_room  = 1;
    required int64 count          = 2;
    optional string resource_tag  = 3;  // 新加
    optional string physical_room = 4;  // 新加
};

{
    "resource_tag":"pap",     // 主集群
    "main_logical_room":"bd", // 主逻辑机房：leader一定在主机群的主逻辑机房中
    "replica_num":5,          // 副本数
    "dists":[                 // 副本分布：集群->逻辑机房->物理机房->peer数量
        {
            "logical_room":"bd",
            "count":2,
            "resource_tag":"pap"   
        },
        {
            "logical_room":"bj",
            "count":1,
            "resource_tag":"pap"
        },
        {
            "logical_room":"bj",
            "count":1,
            "resource_tag":"watt"
        },
        {
            "logical_room":"bd",
            "count":1,
            "resource_tag":"offline"
        }
    ]
}
```

兼容其他表：

dists没指定resource_tag或为空，resource_tag=主集群。

dists没指定physical_room或为空，调度不考虑物理机房。

### 建表语句：

```cpp
CREATE TABLE `wordinfo` (
  `winfoid` bigint(20) unsigned NOT NULL ,
  ...
) ENGINE=Rocksdb DEFAULT CHARSET=gbk AVG_ROW_LENGTH=1150 COMMENT='{"resource_tag":"pap", "replica_num":3, "region_split_lines":2000000, "dists":[{"logical_room":"bd","count":2,"resource_tag":"pap"},{"logical_room":"bj","count":1,"resource_tag":"pap"},{"logical_room":"bj","count":1,"resource_tag":"watt"},{"logical_room":"bd","count":1,"resource_tag":"offline"}], "main_logical_room": "bd", "namespace":"FENGCHAO"}'
PARTITION BY HASH (((userid & 0x700) >> 6) + (userid & 3))
PARTITIONS 32
```

以及支持OP_UPDATE_DISTS动态修改

### 路由：

void OnRPCDone::select_addr()

类似-fetcher_learner_resource_tag，加一个 -insulate_fetcher_resource_tag，指定db读从的resource tag，选该resource_tag下normal的peer进行访问。

watt-baikaldb 配置 insulate_fetcher_resource_tag=watt，优先读watt的副本（read index保证强一致性）

offline-baikaldb配置 insulate_fetcher_resource_tag=offline，优先读offline的follower副本（不使用read index）

选择peer逻辑：

优先选insulate_fetcher_resource_tag下的peer，无可选则随机选一个peer（优先选同logical_room的peer)

pap db:

- 配置fetcher_resource_tag = pap

- 读优先 pap 的store

watt-bj db:

- 配置insulate_fetcher_resource_tag=watt

- watt store有可选实例，读watt-bj store

- watt store无可选实例，优先读pap-bj store

offline-bd db:

- 配置insulate_fetcher_resource_tag=offline

- offline store有可选实例，读offline store

- offline store无可选实例，优先读pap-bd store

###  重试逻辑：

ALL db:

网络相关错误码（ETIMEDOUT，ECONNREFUSED，EHOSTDOWN，ECANCELED，EHOSTUNREACH），会重试到其他peer

其他网络错误码，如ERPCTIMEDOUT（E1008）不会再重试

watt-bj & offline-bd db：

ECANCELED情况下，不重试

读从失败（返回NOT_LEADER），只有使用readindex强一致性时才重试，否则不重试

