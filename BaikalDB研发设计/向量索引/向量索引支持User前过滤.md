# 向量索引支持User前过滤

# 背景

- 电商、托管等业务方需要每个User单独存储向量，提升召回率。

- 数据量统计

   - 电商: 1w个Userid，平均每个Userid有1000个向量，总共1000w个向量；

   - 托管: 6w个Userid，平均每个Userid有50个向量，总共300w个向量；

   - 轻舸: 30w个Userid；

# 现状

- 类VectorIndex维护两个faiss::Index

   - faiss FLAT: 缓存层，不生成faiss文件；每个插入先更新缓存层，缓存数量超过1000时，批量添加到faiss index；搜索方式：暴搜；

   - faiss index: 索引层，生成faiss文件；搜索方式：可指定，默认为HNSW16；

   - 插入:

      - step1: 插入rocksdb，key => value: 

         - region_id,index_id,0,faiss_idx => flag, pk *// flag: 新增或删除*

         - region_id,index_id,1,pk => faiss_idx

      - step2: 插入faiss: embedding, faiss_idx

      - step3: 插入rocksdb，key => value:

         - region_id,index_id,pk => record

   - 检索:

      - step1: 从faiss FLAT和faiss index中各获取TopK的faiss idx，再进一步比较处理获得最终的TopK idx；

      - step2: 通过TopK idx在rocksdb中获取pk和行数据；

- 当前架构问题

   - 整表的所有向量都存储在上述两个faiss::Index中；对于多User场景，如果未进行前过滤，可能召回的TopK都不是所需的User的数据；

# 升级点

- 向量按User单独存储，实现User前过滤功能；

# 实现

## 语法

```sql
// 创建
CREATE TABLE `t_vec` (
  `userid` int(10) unsigned NOT NULL ,
  `id` int(10) NOT NULL ,
  `vec` varchar(1024) NOT NULL , // 向量，使用逗号分割字符串表示，0.16,0.32,0.002。。。
  `__weight` float NULL , // 每次请求返回距离
 PRIMARY KEY (`userid`,`id`) COMMENT '{"index_state":"IS_PUBLIC", "hint_status":"IHS_NORMAL"}',
 VECTOR KEY `idx_vec` (`vec`) COMMENT '{"vector_description":"HNSW16", "dimension":16, "nprobe":5, "metric_type":"METRIC_L2"}',
 VECTOR KEY `idx_userid_vec` (`userid`,`vec`) COMMENT '{"vector_description":"HNSW16", "dimension":16, "nprobe":5, "metric_type":"METRIC_L2"}'
) ENGINE=Rocksdb DEFAULT CHARSET=gbk AVG_ROW_LENGTH=200 COMMENT='{"resource_tag":"", "replica_num":3, "region_split_lines":524288, "namespace":"TEST"}';
```

- userid字段和vec字段共同构成向量索引，实现Userid前过滤功能；

   - 限制第一个字段类型为uint32（限制整型）

   - 需要与主键同前缀，降低每个Region向量索引个数，提升性能；（限制，保证第一个字段相同）

   - 向量索引最多只能有2个字段

## 向量索引

- Baikaldb内部实现时，每个userid维护各自的faiss::Index；

```cpp
class VectorIndex {
private:
    struct FaissIndex {
        bthread::Mutex faiss_mutex;
        faiss::Index* faiss_index = nullptr;
        faiss::Index* faiss_flat_index = nullptr;
        std::vector<int64_t> cache_idxs;
        std::vector<int64_t> cache_vectors;
        std::atomic<int64_t> faiss_cache_idx{0};   // cache到了哪个idx(不包含)
        int64_t faiss_idx = 0;                     // faiss_index里保存到哪个idx(不包含)
        int64_t faiss_dump_idx_faiss_dump_idx = 0; // faiss_index dump到哪个idx(不包含)
        int64_t train_idx = 0;                     // ivf索引需要重新train
        std::atomic<int64_t> del_count{0};         // 已删除向量数，>30%则开始做compaction
    };
    bool _is_user_separate = false;
    FaissIndex* _faiss_index = nullptr; // 正常向量索引使用
    bthread::Mutex _map_mutex;
    std::map<uint32_t, FaissIndex*>* _userid_faiss_index_map = nullptr; // User隔离向量索引使用
};
```

- 向量id到主键的映射: region_id,index_id,0,userid,faiss_idx => flag,pk

- 主键到向量id的映射: region_id,index_id,1,pk => userid,faiss_idx

- FaissIndex的创建与删除

   - 插入向量（VectorIndex::insert_vector()）时，如果发现userid没有对应的FaissIndex，则创建；

   - 周期轮询_userid_faiss_index_map，如果FaissIndex没有数据，则删除；（*注意并发场景如何正确删除*）

- 读写_userid_faiss_index_map时，需要并发保护，可能有性能问题；

## 查询

- SELECT * FROM t_vec WHERE userid = 630152 AND MATCH (vec) AGAINST ('0.1, 0.2, ...' IN VECTOR MODE) AND xx ORDER BY _weight LIMIT 10;

### 索引选择

```cpp
PRIMARY KEY (`userid`,`id`) COMMENT '{"index_state":"IS_PUBLIC", "hint_status":"IHS_NORMAL"}'
VECTOR KEY `idx_vec` (vec`) COMMENT '{"vector_description":"HNSW16", "dimension":16, "nprobe":5, "metric_type":"METRIC_L2"}'
VECTOR KEY `idx_userid_vec` (`userid`,`vec`) COMMENT '{"vector_description":"HNSW16", "dimension":16, "nprobe":5, "metric_type":"METRIC_L2"}'
```

- WHERE userid = 10 AND MATCH(vec) AGAINST ('0, 0.1, ...' IN VECTOR MODE) ORDER BY __weight LIMIT 10;

   - 选idx_userid_vec

- WHERE MATCH(vec) AGAINST ('0, 0.1, ...' IN VECTOR MODE) ORDER BY __weight LIMIT 10;

   - 选idx_vec

- WHERE userid = 10 LIMIT 10

   - 选主键

- 代码升级:

   - AccessPath::calc_fulltext(): 

      - step1: 向量索引判断字段数量是否为2，如果为2，走step2；

      - step2: 判断第一个字段是否为整型等值判断，如果是，走step3；

         - step2.1: PossibleIndex::Range增加**optional uint64  separate_value**，记录下第一个字段的值；

      - step3: 判断第二个字段是否为向量字段，如果是，获取向量字段值；

   - AccessPathMgr::select_index_common():

      - 命中多个向量索引时，选择评分最高的向量索引，命中两个字段向量索引比命中一个字段的向量索引评分高；

## 插入/删除/更新

- 与当前保持一致

## 分裂/合并

- 与当前保持一致

## 快照

- 写

   - Userid隔离向量索引，每个Userid对应的faiss index生成一个文件；文件名:

      - faissindex_(index_id)_(user_id)_(faiss_dump_idx)_(del_count)

      - 优化点: 只有faiss FLAT（faiss index没有数据）的userid，不生成文件；

         - 单独生成一个快照文件（faissindex_indexid_cacheinfo），这个快照存储每个userid\tfaiss_dump_idx\tdel_count

- 读

   - 每个userid都有各自的faiss 文件，都会执行下面两个步骤:

      - step1: read_from_file()

      - step2: restore_index()

## Compaction

- compact时，轮询_userid_faiss_index_map

   - 删除没有向量数据的userid对应的faiss index；

   - compact删除数量量大于30%的userid对应的faiss index；

# 问题与风险

- 单个region包含可能包含大量faiss::Index，极端情况可能包含30w+个，内存和查询性能可能有问题；

- 读写_userid_faiss_index_map时，需要并发保护，可能有性能问题；

# 参考文档

- 

- 

# CR参考

## VectorIndex

- 内存结构

   - _is_separate: 用于判断该向量索引是正常向量索引（一字段），还是向量隔离索引（二字段）

   - 新增FaissIndex结构体，存储faiss向量索引相关信息；

   - 隔离向量索引使用ThreadSafeMap结构存储，该结构会被并发访问；

```sql
class VectorIndex {
private：
    bool _is_separate = false; // 向量索引是否进行隔离
    SmartFaissIndex _faiss_index = nullptr; // 正常向量索引
    std::shared_ptr<ThreadSafeMap<uint64_t, SmartFaissIndex>> _separate_faiss_index_map; // 向量隔离索引
};

struct FaissIndex {
    bthread::Mutex mutex;
    faiss::Index* index = nullptr;        // 索引层
    faiss::Index* flat_index = nullptr;   // cache层
    std::vector<int64_t> cache_idxs;
    std::vector<float> cache_vectors;
    std::atomic<int64_t> cache_idx {0};   // cache到了哪个idx(不包含)
    int64_t idx {0};                      // faiss_index里保存到哪个idx(不包含)
    int64_t dump_idx {0};                 // faiss_index dump到哪个idx(不包含)
    int64_t train_idx {0};                // ivf索引需要重新train
    std::atomic<int64_t> del_count {0};   // 已删除向量数，>30%则开始做compaction
    uint64_t separate_value {0};
    BthreadCond disable_write_cond;
    TimeCost empty_time_cost;             // FaissIndex为空的时长
    std::atomic<int64_t> ref_cnt {0};     // 引用计数，用于删除空FaissIndex
 };
```

- 持久化存储

   - 正常向量索引:

      - 向量id到主键的映射: region_id,index_id,0,faiss_idx => flag,pk

      - 主键到向量id的映射: region_id,index_id,1,pk => faiss_idx

   - 向量隔离索引:

      - 向量id到主键的映射: region_id,index_id,0,separate_value,faiss_idx => flag,pk

      - 主键到向量id的映射: region_id,index_id,1,pk => separate_value,faiss_idx

- 快照

   - 正常向量索引

      - faissindex_(index_id)_(faiss_dump_idx)_(del_count)

   - 隔离向量索引

      - faissindex_(index_id)_(separate_value)

      - faissindex_(index_id)_cacheinfo

         - 将flat缓存信息单独存在一个文件中，避免使用文件名存储缓存信息，导致文件过多

         - flat缓存信息文件名: faissindex_indexid_cacheinfo, 文件内容: userid\tdump_idx\tdel_count

- 空FaissIndex删除

   - 如果FaissIndex对应的faiss向量索引超过1小时没有数据，则将这个空FaissIndex从_separate_faiss_index_map结构中删除；

   - 并发场景删除:

      - **使用ref_cnt记录FaissIndex当前被引用的数量，当ref_cnt为空时才能删除，避免数据丢失；**

## 索引选择

- 只有WHERE userid = xx and match (vec) against ('xx' in vector mode)，第一个字段为等值判断，第二个字段为向量匹配的场景才可以使用向量隔离索引；

- 命中多个向量索引时，选择评分最高的向量索引，命中两个字段向量索引比命中一个字段的向量索引评分高；

## 建表

- 向量索引只能是*1*个或*2*个字段；如果是*2*字段索引，第*1*个字段需要与主键第*1*个字段相同，且该字段只能是整型；

## 内存占用

- 1w个向量隔离索引，每个向量隔离索引有100个向量（384维）缓存，预估占用内存值:

   - map结构体占用: 10000 * 1.5 * (8+8) = 240k *// map内存膨胀比例: 1.5，key: 8bytes，values: 8bytes*

   - FaissIndex内存占用: 10000 * (200 + 100 * (64/8) + 100 * (384*4)) = 1.5g *// FaissIndex成员变量内存值: 200，cache_idxs内存值：100 * (64/8)，cache_vectors内存值: 100 * (384*4)，向量缓存数量: 100（glfags调节）*

      - 缓存10个向量，内存占用150m

# 测试点

```sql
CREATE TABLE `tvec` (
  `userid` int(10) unsigned NOT NULL ,
  `id` int(10) NOT NULL ,
  `vec` varchar(1024) NOT NULL ,
  `__weight` float NULL ,
 PRIMARY KEY (`userid`,`id`) COMMENT '{"index_state":"IS_PUBLIC", "hint_status":"IHS_NORMAL"}',
 VECTOR KEY `idx_vec` (`vec`) COMMENT '{"vector_description":"HNSW16", "dimension":16, "nprobe":5, "metric_type":"METRIC_L2"}',
 VECTOR KEY `idx_userid_vec` (`userid`,`vec`) COMMENT '{"vector_description":"HNSW16", "dimension":16, "nprobe":5, "metric_type":"METRIC_L2"}'
) ENGINE=Rocksdb DEFAULT CHARSET=gbk AVG_ROW_LENGTH=200 COMMENT='{"resource_tag":"e0", "replica_num":3, "region_split_lines":524288, "namespace":"FENGCHAO"}';

insert into tvec (userid, id, vec) values (630154, 3, '0.151791,0.681063,0.200809,0.780672,0.240709,0.804806,0.497723,0.110526,0.294298,0.290899,0.398428,0.280232,0.361806,0.130081,0.167321,0.721227');
insert into tvec (userid, id, vec) values (630152, 1, '0.864052,0.500381,0.243727,0.234771,0.863268,0.174222,0.715769,0.564839,0.465474,0.411413,0.440502,0.907282,0.727127,0.88338,0.415227,0.458646');
insert into tvec (userid, id, vec) values (630153, 4, '0.151791,0.681063,0.200809,0.780672,0.240709,0.804806,0.497723,0.110526,0.294298,0.290899,0.398428,0.280232,0.361806,0.130081,0.167321,0.11111');
insert into tvec (userid, id, vec) values (630151, 2, '0.864052,0.500381,0.243727,0.234771,0.863268,0.174222,0.715769,0.564839,0.465474,0.411413,0.440502,0.907282,0.727127,0.88338,0.415227,0.22222');

delete from tvec where userid = 1;

update tvec set vec = '0.151791,0.681063,0.200809,0.780672,0.240709,0.804806,0.497723,0.110526,0.294298,0.290899,0.398428,0.280232,0.361806,0.130081,0.167321,0.721227' where userid = 2;

select * from tvec;
select * from tvec where userid = 630152;
select * from tvec where match (vec) against ('0.864052,0.500381,0.243727,0.234771,0.863268,0.174222,0.715769,0.564839,0.465474,0.411413,0.440502,0.907282,0.727127,0.88338,0.415227,0.458646' in vector mode) limit 10;
select * from tvec where userid = 630152 and match (vec) against ('0.864052,0.500381,0.243727,0.234771,0.863268,0.174222,0.715769,0.564839,0.465474,0.411413,0.440502,0.907282,0.727127,0.88338,0.415227,0.458646' in vector mode) limit 10;
```

- 向量类型

   - 1字段向量索引（如上述的idx_vec）

   - 2字段向量索引（如上述的idx_userid_vec）

- 测试（需要构造一个userid下的向量数量大于1000的场景，以及一个userid下的向量数量小于1000的场景）

   - 增删改查（需要测并发场景）

   - 重启场景测试：三个store实例依次重启，重启完成后，看增删高查是否正常；

   - 建表

   - 分裂合并

# 记录

- 实例启动train数据时，openmp多线程环境可能gomp_barrier_wait_end/gomp_team_barrier_wait_end大量消耗cpu

   - export OMP_NUM_THREADS=1，可以关闭openmp多线程处理；

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%90%91%E9%87%8F%E7%B4%A2%E5%BC%95/resources/%E5%90%91%E9%87%8F%E7%B4%A2%E5%BC%95%E6%94%AF%E6%8C%81User%E5%89%8D%E8%BF%87%E6%BB%A4_image_001.png)

   - [https://stackoverflow.com/questions/29268258/how-to-avoid-bad-performance-when-calling-a-library-that-uses-openmp](https://stackoverflow.com/questions/29268258/how-to-avoid-bad-performance-when-calling-a-library-that-uses-openmp)
