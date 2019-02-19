## 部署方式	
### 前言	
* BaikalDB 有三个模块组成，分别为BaikalMeta, BaikalStore, BaikalDB	
* 每个模块的目录结构与通用的C++程序一致：	
  * Baikal**/bin  // ./bin目录下存放编译好的bin文件	
  * Baikal**/conf // conf目录下存放配置文件:gflags.conf	
* 必须先部署BaikalMeta模块，再部署BaikalStore, 最后部署BaikalDB	
* 只有部署了BaikalStore之后才能进行建表、灌数据等操作	
* 如果先启动三个副本的table，baikalStore模块至少部署三个以上	


 ### 部署BaikalMeta	
* 执行编译构建并拉取BaikalMeta可执行文件。	
* 添加配置文件（conf/gflags.conf）	
  * -meta_replica_number=1 //meta实例（副本）数量，线上推荐3，测试可用1	
  * -meta_port=8010	
  * -meta_server_bns=xx.xx.xx.xx:8010,xx.xx.xx.xx:8010,xx.xx.xx.xx:8010 //所有实例的IP+端口	
* 添加配置文件（conf/comlog.conf), 配置内容参考icode: fcdata-baikaldb/conf/comlog.conf	
* 启动实例 nohup bin/baikalMeta &	
* 找到leader地址，通过http://xx.xx.xx.xx:8010/raft_stat 查看当前leader是哪个实例；或者是第6步的脚本发送到任何一台机器，若该机器不是leader会返回leader地址	
* 执行初始化scripts（scripts目录为src/tools/script)，每个scipt的参数均为leader_ip:port	
  * sh init_meta_server.sh leader_ip:port	
  * sh create_namespace.sh leader_ip:port //创建namespace	
  * sh create_database.sh leader_ip:port //创建database	
  * sh create_user.sh leader_ip:port //创建用户	

 ### 部署BaikalStore	
* 执行编译构建并拉取BaikalStore可执行文件。	
* 添加配置文件(conf/gflags.conf):	
  * -db_path=./rocks_db	
  * -election_timeout_ms=10000	
  * -raft_max_election_delay_ms=5000	
  * -raft_election_heartbeat_factor=3	
  * -snapshot_uri=local://./raft_data/snapshot	
  * -meta_server_bns=xx.xx.xx.xx:8010,xx.xx.xx.xx:8010,xx.xx.xx.xx:8010	
  * -store_port=8110	
* 启动baikalStore: nohup bin/baikalStore &	

 ### 部署BaikalDB	
* 执行编译构建并拉取BaikalDB可执行文件。	
* 添加配置文件（conf/gflags.conf）	
  * -meta_server_bns=xx.xx.xx.xx:8010,xx.xx.xx.xx:8010,xx.xx.xx.xx:8010	
  * -baikal_port=28282	
  * -fetch_instance_id=true	
* 发送请求给BaikalMeta，创建BaikalDB实例表	
  sh create_internal_table.sh meta_leader_ip:port	
* 启动BaikalDB: nohup bin/baikaldb &