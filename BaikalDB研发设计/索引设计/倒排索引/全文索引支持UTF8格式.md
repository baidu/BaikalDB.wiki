# 全文索引支持UTF8格式

#### 背景

- 当前Baikal全文索引切词只支持GBK，各业务方需要切词支持UTF8。

#### 编码

###### Unicode

- Unicode将世界上所有的符号都纳入其中，每一个符号都给予一个特定的编码；但是它只规定了符号的二进制代码，没有规定这个二进制代码应该如何存储。UTF8是Unicode的一种实现方式，二者之间可以完美转换。

###### UTF8

- UTF8是一种针对Unicode的可变长度字元编码，它可以用一至六个字节对Unicode字符集中的所有有效编码点进行编码；

- UTF8编码方式:

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E7%B4%A2%E5%BC%95%E8%AE%BE%E8%AE%A1/%E5%80%92%E6%8E%92%E7%B4%A2%E5%BC%95/resources/%E5%85%A8%E6%96%87%E7%B4%A2%E5%BC%95%E6%94%AF%E6%8C%81UTF8%E6%A0%BC%E5%BC%8F_image_001.png)

   - 在ASCII码的范围，用一个Byte表示。

   - 大于ASCII码的，就会由上面的第一个Byte的前几位表示该unicode字元的长度，比如110xxxxx前三位的二进位表示告诉我们这是2Byte的UNICODE字元；1110xxxx是个3Byte的UNICODE字元，依此类推；xxx的位置由字符编码数的二进制表示的位填入。注意在多字节串中，第一个字节的开头"1"的数目就是整个串中字节的数目。

- UTF8需要注意:

   - Windows编辑数据可能携带BOM（Byte-Order Mark，字节序标记）；

   - 数据太长截断导致最后一个UTF8字符不完整；

   - UTF8 ∈ [0x0, 0x10FFFF]；

###### GBK

- GBK是中国发布的针对中文字符的编码方式，使用一至二个字节对字符进行描述；

   - 一字节: [0x00, 0x7F]与ASCII码对应；

   - 二字节: [0x8140, 0xFEFE], 分词时通过word[i] & 0x80来判断是一字节还是二字节；

   - 几种中文字符编码关系: GB2312 ⊆ GBK ⊆ GB18030；

#### 切词

###### 切词方式

- S_DEFAULT* // 同S_WORDRANK*

- S_NO_SEGMENT *// 不切词*

- S_UNIGRAMS* // 单字切词，**无全角转半角**，转小写，会忽略英文标点符号，举例：我在，这里abc=>我|在|这|里|a|b|c*

- S_BIGRAMS *// 双字切词，**无全角转半角**，转小写，会忽略英文标点符号，举例：我在，这里abc=>我在|在这|这里|里a|ab|bc*

- S_ES_STANDARD *// 模拟es标准切词，转小写，全角转半角，**会忽略标点符号**，中文单字切分/英文单词切分/数字切分，举例：我在,这里abc=>我|在|这|里|abc*

- S_WORDRANK *// wordrank切词：**

- S_WORDSEG_BASIC* // wordseg basic粒度：** basic粒度切词，忽略标点，**注意：wordseg切出256个term后会停止，大概是400个中文字后面的切不出来*

- S_WORDRANK_Q2B_ICASE *// 转小写，全角转半角后再进行wordrank切词，也就支持不区分大小写的检索，还有"全角１２３"可以被"123"检索出来*

- S_WORDWEIGHT* // wordweight切词： 不为1 的修饰词丢弃，并且去除空格。*

- S_WORDWEIGHT_NO_FILTER* // wordweight切词：** 不对level 为0的词过滤。*

- S_WORDRANK_Q2B_ICASE_UNLIMIT *// 转小写，全角转半角后wordrank切词，取消长度限制。*

- S_WORDWEIGHT_NO_FILTER_SAME_WEIGHT *// wordweight，不过滤，每个term weight相同*

###### GBK实现方式（当前方案）

- 对于S_UNIGRAMS / S_BIGRAMS / S_ES_STANDARD，Baikal内部实现GBK切词；

- 对于S_WORDRANK / S_WORDSEG_BASIC / S_WORDSEG_BASIC / S_WORDRANK_Q2B_ICASE / S_WORDWEIGHT / S_WORDWEIGHT_NO_FILTER / S_WORDWEIGHT_NO_FILTER / S_WORDRANK_Q2B_ICASE_UNLIMIT / S_WORDWEIGHT_NO_FILTER_SAME_WEIGHT，Baikal内部实现GBK版本的半角全角/大小写转换逻辑，然后调用NLPC实现切词，当前NLPC C++接口的输入输出格式为GBK；

###### UTF8实现方式（升级方案）

- 对于S_UNIGRAMS / S_BIGRAMS / S_ES_STANDARD，Baikal内部实现UTF8切词；

- 对于S_WORDRANK / S_WORDSEG_BASIC / S_WORDSEG_BASIC / S_WORDRANK_Q2B_ICASE / S_WORDWEIGHT / S_WORDWEIGHT_NO_FILTER / S_WORDWEIGHT_NO_FILTER / S_WORDRANK_Q2B_ICASE_UNLIMIT / S_WORDWEIGHT_NO_FILTER_SAME_WEIGHT，**Baikal内部首先实现UTF8版本的半角全角/大小写转换逻辑，然后调用开源iconv库将UTF8转化为GBK，再调用NLPC实现切词，最后再将NLPC返回的GBK切词结果通过iconv转化成UTF8**；*// NLPC不支持UTF8*

#### **Charset获取方式**

- 方式一: 表编码: TableInfo::charset <= RocksdbScanNode::_table_info；

- 方式二: 连接编码: QueryContext::charset需要从BaikalDB下发到BaikalStore中；

#### 讨论点

- 当前Baikal中S_UNIGRAMS/S_BIGRAMS/S_ES_STANDARD切词以及半角全角转换处理时，未验证输入字符串是否是正确格式。

   - 如半角全角转换函数中，当某一个Byte符合二字节GBK编码时，直接将该Byte与后续的一个Byte组成一个GBK字符，未对后续的这个Byte是否符合二字节GBK格式进行验证。

   - UTF8处理时是否也可以这样，当某一个Byte符合N字节UTF8编码时，直接将该Byte与后续的N个Byte组成一个UTF8字符，不对格式进行验证？***// 保持与GBK版本一致***

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E7%B4%A2%E5%BC%95%E8%AE%BE%E8%AE%A1/%E5%80%92%E6%8E%92%E7%B4%A2%E5%BC%95/resources/%E5%85%A8%E6%96%87%E7%B4%A2%E5%BC%95%E6%94%AF%E6%8C%81UTF8%E6%A0%BC%E5%BC%8F_image_002.png)

- S_BIGRAMS双字切词时，不忽略标点符号，是否符合预期？如下函数，只对双字形成的标点符号进行过滤，对正常的单字ASCII码标点符号不会过滤。***// 保持与GBK版本一致***

   - 测试,使用 => 测试|试,|,使|使用

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E7%B4%A2%E5%BC%95%E8%AE%BE%E8%AE%A1/%E5%80%92%E6%8E%92%E7%B4%A2%E5%BC%95/resources/%E5%85%A8%E6%96%87%E7%B4%A2%E5%BC%95%E6%94%AF%E6%8C%81UTF8%E6%A0%BC%E5%BC%8F_image_003.png)

- iconv使用需要描述符，如果每个Thread自己拥有一个iconv描述符是否会有问题？

   - 多个线程使用同一个iconv描述符会data race

#### 参考文档

- Baikal全文索引介绍

- [Unicode编码](https://zh.wikipedia.org/wiki/Unicode) / [UTF8编码](https://zh.m.wikipedia.org/zh-hans/UTF-8) / [GBK编码](https://zh.m.wikipedia.org/zh/%E6%B1%89%E5%AD%97%E5%86%85%E7%A0%81%E6%89%A9%E5%B1%95%E8%A7%84%E8%8C%83)

- [字节序](https://www.ruanyifeng.com/blog/2016/11/byte-order.html) / [字节编码](https://www.ruanyifeng.com/blog/2007/10/ascii_unicode_and_utf-8.html)

- [iconv使用](https://blog.csdn.net/qq_41453285/article/details/106637833)

- NLPC使用

