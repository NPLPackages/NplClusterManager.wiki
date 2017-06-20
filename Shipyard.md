```
a.下载镜像
docker pull rethinkdb
docker pull microbox/etcd
docker pull shipyard/docker-proxy
docker pull swarm
docker pull dockerclub/shipyard

b.修改安装脚本,修改为下载中文镜像
复制代码
1.修改为下载中文镜像
wget https://shipyard-project.com/deploy
grep -n shipyard:latest deploy
sed -i 's/shipyard\/shipyard:latest/dockerclub\/shipyard:latest/g' deploy

2.修改端口
#确保8080端口没有被使用,否则要修改脚本
yum install -y net-tools
netstat -tlnp | grep 8080
#修改脚本
grep -n 'PORT:-8080' deploy
SHIPYARD_PORT=${PORT:-8080}
修改为
SHIPYARD_PORT=${PORT:-指定端口}
#列
sed 's/PORT:-8080/PORT:-8090/g' deploy | grep "PORT:-8090"

c.安装与删除
#安装
sh deploy
#删除
cat deploy | ACTION=remove bash

d.访问shipyard
浏览器输入:http://主机IP:8080
账号:admin
密码:shipyard

e.安装过程中错误,常用的解决办法
复制代码
1.容器冲突
#出现错误一般都是提示容器冲突,如果刚搭建,可以直接把容器全部停止并删除
#停止所有服务
docker stop $(docker ps -a -q)
#删除所有服务
docker rm $(docker ps -a -q)

#也可以根据提示来找到容器的ID进行停止删除
docker ps -a
docker stop ID
docker rm ID

3.添加节点
#添加节点
curl https://shipyard-project.com/deploy | ACTION=node DISCOVERY=etcd://主服务器IP:4001 bash 
查看节点是否添加成功

访问 http://主机IP:8080 点击 节点管理  可以看到刚才添加的节点
```