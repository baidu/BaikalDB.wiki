# 无数据region merge 设计文档

## 目的

对无数据region进行merge，删除空region

## 相关概念

名称英文意义源regionsrc region将要进行merge和删除的region，即空region目标regiondst regionmerge的目标region，为简化流程，统一采用往后merge的方式，即目标region为源region的后一个，首尾region不进行merge

## 详细流程

1. UML流程图

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/split_merge/resources/%E6%97%A0%E6%95%B0%E6%8D%AEregion_merge_%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3_image_001.png)

2. 流程释义

1.  bthread轮询，获取待删除src region
2. 根据src region end key 向meta请求获取dst region （src_end_key == dst_start_key）
3. 设置src region状态为doing，禁写，判断log_index没有发生变化，否则说明有有新的写入，不能进行merge操作
4. 请求dst region store2，设置dst region状态为doing， 通过RAFT修改dst region的区间为[begion A，end B)，version加1
5. 通过RAFT修改src region区间为[begin A，begin A)，即为空，version加1
6. 两个心跳周期之后，确保baikaldb获取最新的region信息，删除空region A

3. 无数据region状态变化

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/split_merge/resources/%E6%97%A0%E6%95%B0%E6%8D%AEregion_merge_%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3_image_002.png)

