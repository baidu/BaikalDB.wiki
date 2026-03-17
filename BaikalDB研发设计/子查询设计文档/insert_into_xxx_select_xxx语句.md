# insert into xxx select xxx语句

# 0x01 语法

insert into t1 select c1,c2 from t2;

insert into t1(c1,c2） select c1,c2 from t2;

insert into t1(c1,c2) (select c1,c2 from t2 union select c1,c2 from t3);

insert ignore t1(c1,c2) (select c1,c2 from t2 union select c1,c2 from t3);

replace t1(c1,c2) (select c1,c2 from t2 union select c1,c2 from t3);

insert into t1(c1,c2) (select c1,c2 from t2 union select c1,c2 from t3)  on duplicate key update class1=class1+2;

支持select语句和union语句

# 0x01 执行计划

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/%E5%AD%90%E6%9F%A5%E8%AF%A2%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3/resources/insert_into_xxx_select_xxx%E8%AF%AD%E5%8F%A5_image_001.png)

