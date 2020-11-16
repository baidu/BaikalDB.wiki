# 使用docker-compose搭建集群
## 登录 docker.pkg.github.com
```
cat ~/TOKEN.txt | docker login https://docker.pkg.github.com -u USERNAME --password-stdin
```
其中 TOKEN.txt 内是个人用户的 PAT（personal access token），参考[创建PAT](https://docs.github.com/cn/free-pro-team@latest/github/authenticating-to-github/creating-a-personal-access-token)，只需要勾选read:packages 权限即可

USERNAME 是github 用户名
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