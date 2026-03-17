# 全局二级索引 online ddl

加索引

名词解释：

名词解释ddl_work一个ddl任务， 可以对应一个或多个region的回写

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/online_ddl%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3/resources/%E5%85%A8%E5%B1%80%E4%BA%8C%E7%BA%A7%E7%B4%A2%E5%BC%95_online_ddl_image_001.jpg)

## 
初始化

baikaldb 接收用户全局二级索引 online ddl 命令，发送给 baikalmeta ，baikalmeta 执行如下操作:

- schema 变更：生成全局二级索引对应的 region 信息，生成 索引信息，并设置索引状态为 NONE。

- 生成回写任务：根据 region 的分片，生成对应的任务队列，并持久化。每个任务的状态（Idle、Doing、Done）通过raft进行同步。（为避免卡状态机，状态机内开线程异步设置Done状态）

- 任务表示

```java
enum DdlWorkStatus {
    DdlWorkIdle = 1;
    DdlWorkDoing = 2;
    DdlWorkDone = 3;
};

message RegionDdlWork {
    optional string start_key = 1;
    optional string end_key = 2;   
    optional DdlWorkStatus status = 3;
};

message GlobalDdlWork {
    optional int64 table_id = 1;
    optional int64 index_id = 2;
    repeated RegionDdlWork region_ddl_work = 4;
};

message GlobalDdlWorks {
    repeated GlobalDdlWork ddlworks = 1;
};
```

## 任务调度

具体工作

初始化：

- 新建全局二级索引 region 表

- 更新schema为NONE

- 获取主表所有region，并初始化ddl任务

任务下发触发：

- baikaldb 集群信息维护 类似 cluster_manager

- 何时可以下发回写任务a：状态收集

   - 方案一：状态从NONE，2个心跳时长、WRITE_ONLY、两个心跳时长之后，可以认为db、store的状态已经更新，可以下发回写任务给db。

   - 方案二：收集db状态，进行状态跳变。

- 何时可以下发回写任务a：事务处理

   - 方案一：收集db txn时间，当db事务txn最小时间戳大于schema变更为WRITE_ONLY时间戳，设置状态，meta收集状态。

   - 方案二：根据store事务计数。

任务运行：

   - 调度控制：将任务发送给 同机房 db 进行执行，并根据心跳获取任务状态。

      - 根据db cluster manager 判断是否和目标region在同一机房。

   - 并发控制：根据索引表region数目，动态调整可并发进行任务的个数。

      - 定时线程定期轮询，根据全局二级索引region个数判断是否触发新任务。

   - 暂停控制：任务进行过程中，如果发现对线上有影响，可发送暂停命令，暂停任务。

   - 重启控制：db 的任务在完成之前被迁移，重新触发任务。

#### 执行计划

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/online_ddl%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3/resources/%E5%85%A8%E5%B1%80%E4%BA%8C%E7%BA%A7%E7%B4%A2%E5%BC%95_online_ddl_image_002.png)

WriteBackManagerNode：baikaldb回写管理节点。

LockAndScanNode：ScanNode，加锁扫描。

LockSecondaryNode：回写全局索引。

伪代码

```java
tmp_start_key = start_key;
while tmp_start_key != end_key:
	execute(tmp_start_key, end_key, limit_num)      //执行计划树。获取数据，并写入全局二级索引。
	update tmp_start_key  //更新start_key
end
```

执行计划树（不包含单事务节点）

```java
nodes {
  node_type: SCAN_NODE
  num_children: 0
  limit: 10
  derive_node {
    scan_node {
      tuple_id: 0
      table_id: 8
      indexes {
        index_id: 8
        ranges {
          left_pb_record: "\010\002"
          right_pb_record: "\010\004"
          left_field_cnt: 1
          right_field_cnt: 1
          left_open: false
          right_open: true
          like_prefix: false
        }
        is_covering_index: false
      }
	  is_lock : true
      engine: ROCKSDB
    }
  }
  is_explain: false
}

nodes {
  node_type: LOCK_SECONDARY_NODE
  num_children: 0
  limit: -1
  derive_node {
    lock_secondary_node {
      table_id: 8
      global_index_id: 9
      lock_type: LOCK_DML
    }
  }
}
```

## 完成

定时线程检查是否已全部回写完成。

定时线程时间间隔根据表大小动态调整。（局部索引ddl同，加快小表的ddl变更速度）

# 删索引

相关功能：

1、延迟删除：设置disable，之后延迟删除（例如一天后删除）。

2、快速回滚：在真实删除之前，可以enable

1、lockscan 判断store schema是否更新。

2、db心跳监控，确定是否schema更新。

3、收集信息。baikaldb卡死，状态不更新，如何解决。

4、记录事务时间戳

5、任务状态更新拆开，不卡状态机。

6、prepare判断事务时间点在write_only之前，回写全局二级索引数据。

7、判断sql是否发全局二级索引数据。

8、schema 加版本，可根据版本号拿旧schema。

