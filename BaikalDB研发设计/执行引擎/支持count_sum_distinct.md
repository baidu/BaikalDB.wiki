# 支持count/sum distinct

# 背景

baikal目前对多列count/sum distinct支持不够会得到错误结果

# doris实现

doris对count/sum distinct的实现分为两种:

1. 单列count/sum distinct

   1. 和baikal的实现相同，会将count/sum distinct中的列放入group by中

      1. select count(distinct a) where t1 => select count(distinct a) where t1 group by a

      2. select count(distinct a) where t1 group by c => select count(distinct a) where t1 group by c, a

      3. select count(distinct a, b) where t1 => select count(distinct a,b) where t1 group by a, b

2. 多列count/sum distinct

   1. 对 select count(distinct a, b)，count(distinct c) where t1 一条sql中有多个count/sum distinct，并且count/sum distinct中有多列的，直接报错拒绝

   2.  对 select count(distinct a)，count(distinct b) where t1 调用multi_(count/sum)_distinct，对每一列调用如下流程: 

      1. step1, update: 在单个be中将指定列聚合，放入一个set中,  对该set序列化

      2. step2, merge: 对多个be得到的结果反序列化，merge成一个set

      3. step3, finalize: 对count distinct调用set.size(), 对sum distinct调用sum(set)

# baikal升级

### baikal目前的问题

baikal目前实现方案和doris中单列count/sum distinct一致，即将所有的count/sum distinct算子中的列直接加入到group_expr中。在store中对取出该行中相应几列做去重, 在db中进行merge得到结果。这种方式对多个count/sum distinct会产生错误结果，如下所示：

### 具体升级 

1. 对单个count/sum distinct走原逻辑

2. 对多个count/sum distinct走新增逻辑，如果在多个count/sum distinct中任意一个count/sum distinct出现了多列，直接拒绝

   1. 新增multi_(count/sum)_distinct类型, 由于该类型需要存放中间结果，需要放入need_intermediate_slot_agg中，类型为string

      1. 生成逻辑计划时，MERGE_AGG_NODE /  AGG_NODE 都要写入_agg_funcs (原逻辑中对count_distinct，AGG_NODE是不添加agg_funcs的，是通过group_expr来去重)

      2. 对聚合列不再放入group_expr中

   2. update: 在store中将列插入到set中

   3. merge：在db中对得到的set进行merge

   4. finalize: 对sum distinct加和，对count distinct取出size

   5. 序列化/反序列化

```cpp
struct StringVal {
    StringValue() : ptr(NULL), len(0) {}
    StringValue(char* ptr, int len) : ptr(ptr), len(len) {}
    char* ptr;
    size_t len;
}
// 数字类型 bool, int8, int16, int32, int64, uint8, uint16, uint32, uint64, float, double, datetime, time, date, timestamp, 
StringVal serialize() {
    const size_t serialized_set_length = sizeof(uint8_t) + type_size * _set.size();
    StringVal result(ptr, serialized_set_length);
    uint8_t* type_writer = result.ptr;
    *type_writer = (uint8_t)_type; // 第一个8位代表类型
    type_writer++;

    for (auto& value : _set) {
        memcpy(type_writer, &value.val, type_size); // 聚合数据
        type_writer += type_size;
    }
    return result;
}

void unserialize(StringVal& src) {
    size_t type_size = sizeof(((T*)0)->val);
    const uint8_t* type_reader = src.ptr;
    const uint8_t* end = src.ptr + src.len;
    // type
    _type = (pb::PrimitiveType)* type_reader;
    type_reader++;
    // value
    while (type_reader < end) {
        T value;
        value.is_null = false;
        memcpy(&value.val, type_reader, type_size);
        _set.insert(value);
        type_reader += type_size;
    }
}

// 字符串 STRING, HEX, BITMAP, TDIGEST
StringVal serialize() {
    int total_serialized_set_length = 1;
    for (auto& value : _set) {    // 计算字符串长度加和
        total_serialized_set_length += STRING_LENGTH_RECORD_LENGTH + value.size(); 
    }
    StringVal result(ptr, serialized_set_length);
    uint8_t* type_writer = result.ptr;
    *type_writer = (uint8_t)_type; // 第一个8位代表类型
    type_writer++;

    for (auto& value : _set) {
        *(int*)writer = value.size(); // 字符串长度
        writer += STRING_LENGTH_RECORD_LENGTH; //占位符
        memcpy(writer, value.c_str(), value.size()); // 聚合数据
        writer += value.size();
    }
    return result;
}

void unserialize(StringVal& src) {
    uint8_t* reader = src.ptr;
    _type = (pb::PrimitiveType)*reader;
    DCHECK(_type == pb::STRING);
    reader++;
    const uint8_t* end = src.ptr + src.len;
    while (reader < end) {
        const int length = *(int*)reader;
        reader += STRING_LENGTH_RECORD_LENGTH;
        StringValue value((char*)reader, length);
        _set.insert(&value);
        reader += length;
    }
    DCHECK(reader == end);
}

```

# 参考

