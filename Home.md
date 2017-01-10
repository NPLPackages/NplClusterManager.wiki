# NPL Cluster Manager  
  
## 设计需求   
1. 登录认证     
2. 用户 普通用户获取用户信息；管理员获取管理员信息和普通用户列表，以及用普通用户进行新建、删除操作   
3. 实例   
   （1）实例列表 用户名，实例名，时间，命令，状态，资源占用情况,返回结果等   
   （2）实例操作 重启实例，关闭实例，新建实例（实例名，命令，控制条件，优先级），定时任务    
   （3）管理员控制台  
4. 操作日志 日志列表  
5. 集群 资源占用情况；调整资源配置  
  
![示意图](https://github.com/NPLPackages/NplClusterManager/blob/master/images/ClusterManager.png)


## 存在的疑问
1. 集群中的各台主机如何在NPL下实现互联    
2. 每一个实例就是一个进程，如果存在子进程的话该如何处理    
3. 进程操作是否考虑优先级
### Reference
- Ansible: for setting up new server node
