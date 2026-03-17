# region merge/split 场景分析

### 说明：region split只会修改end key；空region 往后merge，只会修改目标region的start key

### split场景，可能涉及多次分裂，源region和分裂出的region全部心跳上报成功之后，一同修改区间

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/split_merge/resources/region_merge_split_%E5%9C%BA%E6%99%AF%E5%88%86%E6%9E%90_image_001.png)

1. merge场景，空region查找后一个region进行merge，可能涉及多个region发生merge，meta保证原子修改region区间

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/split_merge/resources/region_merge_split_%E5%9C%BA%E6%99%AF%E5%88%86%E6%9E%90_image_002.png)

2. merge场景，merge过程中源和目标region在修改区间时可能中途失败导致区间有重叠，再次merge时处理掉。
如下图，可能3区间完全覆盖2，将2置空即可；如果2再次发生merge，可能导致部分重叠

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/split_merge/resources/region_merge_split_%E5%9C%BA%E6%99%AF%E5%88%86%E6%9E%90_image_003.png)

3. split&merge场景，region即发生merge又发生split，原理同上，只要保证所涉及的所有region原子的修改区间，即可确保无空洞和重叠产生

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/split_merge/resources/region_merge_split_%E5%9C%BA%E6%99%AF%E5%88%86%E6%9E%90_image_004.png)

