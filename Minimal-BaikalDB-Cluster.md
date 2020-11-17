## 启动
```
cd insider-preview
docker-compose up
```
## 体验使用
``` 
#登录
brew install mysql@5.6 //mysqlclient版本小于8，如果有可以不用装
mysql -h127.0.0.1 -P28282 -uroot -proot
>use TestDB；
>create/select/insert ..
```