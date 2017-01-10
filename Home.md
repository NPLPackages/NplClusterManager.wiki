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


### Bootstrapper Script

```yml
addon:
   hello_app v1.0 commit:
      - git clone http://... 
before_setup:
   - git clone http://...
script:
   - npl hello.lua
success:
   - send log.txt
failed:
```

## WorkFlow
Every node is a clide and server node
```
http://xxxx/console.page  to turn on/off server
```
and can be made into a server.

- find most suitable computer from clusters. (cpu, memory) --> candidates -->send request to 3 random candidate  --> pick one that meet requirement-->randomly pick one that returns yes
- prepare process environment
```
/opt/npl_local_node/p1/
/opt/npl_local_node/p2/
/opt/npl_local_node/p3/hello_app/ : creating symbolic links?
/opt/npl_local_node/p4/
/opt/npl_local_node/addon/hello_app/

```
- run script
```
/opt/npl_local_node/p3/run
```

### Monitoring: 
- process timeout, status of a user process.
- cpu, memory, disk, ...: via shell command or NPLRuntime
### Examples:
```lua
for i=1, 3 do
os.GetUrl("http://localhost:8099/api/new", {
   script = [[
memory:
  - 1024
cpu:
  - 50%
priority:
  - 10
max_timeout:
   - 2 hours
before_setup:
   - git clone http://...
script:
   - npl hello.lua
result:
   - log.txt
]];
}, function(err, data)
    -- callbacks
end)
end
```

### Reference
- Ansible: for setting up new server node (stage 2)
