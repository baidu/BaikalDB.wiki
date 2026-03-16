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

![图片](resources/insert_into_xxx_select_xxx语句_image_001.png)

