# Mesos Introduction

## Key components  
* zookeeper 
* master  
* slave 
* framework including scheduler and executor。   

1. Mesos-master是整个系统的核心，负责管理接入mesos的各个framework（由frameworks_manager管理）和slave（由slaves_manager管理），并**将slave上的资源按照某种策略分配给framework**。   

2. **Mesos-slave负责接收并执行来自mesos-master的命令、管理节点上的mesos-task，并为各个task分配资源。mesos-slave将自己的资源量发送给mesos-master，由mesos-master中的Allocator模块决定将资源分配给哪个framework。master存在单点故障问题，为此，mesos采用了zookeeper解决该问题。**  

3. Framework是指外部的计算框架，如Hadoop，Mesos等，这些计算框架可通过注册的方式接入mesos，以便mesos进行统一管理和资源分配。**Mesos要求可接入的框架必须有一个调度器模块**，该调度器负责框架内部的任务调度。   

4. Executor主要用于启动框架内部的task。由于不同的框架，启动task的接口或者方式不同，**当一个新的框架要接入mesos时，需要编写一个executor，告诉mesos如何启动该框架中的task。**