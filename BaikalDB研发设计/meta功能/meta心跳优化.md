# meta心跳优化

# store心跳优化

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/meta%E5%8A%9F%E8%83%BD/resources/meta%E5%BF%83%E8%B7%B3%E4%BC%98%E5%8C%96_image_001.png)

核心思想，减少上报量，正常region多周期后上报（load balance），只上报异常region和异常peers_status

1. 析构优化：region_info上报太多

   1. 正常region_info，字符串都去掉，减少析构开销

   2. on_conf_change后正常上报一次+更长周期定时上报

   3. 有learner的上报，learner没看到开销

   4. 需要load_balance的上报

   5. 前缀负载均衡需要上报

   6. merge空region永远上报

2. update_leader_status优化：peers_status上报太多

   1. 有异常status就上报

   2. 上一次peer信息缓存，一样就不上报

   3. meta发现没上报，直接更新timestamp

3. leader_heartbeat_for_region优化（配合析构优化）

# baikaldb心跳优化

- region的on_apply二次check，可以不放入region 增量心跳下发的里面，region不用更新内存和rocksdb

- db重启时需要全量下发可以做缓存

- 降低_table_info_map的锁粒度

   - 双buf获取table_info_map

   - IncrementalUpdate用双buf去除锁

   - region的临时map拆出去，逻辑比较复杂，继续加锁处理

   - 去掉level的表逻辑，没有使用

   - TableMem去掉index_id_map

   - TableMem去掉learner_resource_tag

   - db的心跳和watt的区分，ddl任务不下发到watt实例上，通过has_physical_room区分，因为老的fm实例binlog都设置了can_do_ddlwork

# console心跳优化

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/meta%E5%8A%9F%E8%83%BD/resources/meta%E5%BF%83%E8%B7%B3%E4%BC%98%E5%8C%96_image_002.png)

- 优化引用传递

