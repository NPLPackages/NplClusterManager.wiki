---
title: 2017-1-11 NplClusterManager
tags: design requirements
grammar_cjkRuby: true
---
## Network Topology
An NPL cluster has one or more servers for communication in the cluster, and some computing nodes for computing. Every node can communicate with the current server, while they can not communicate with each other. Every node has a servers list which indicates the IP address of the current server and some spare servers. What is more, the servers list is same on differnent ndoes, and it is modified. It will try to communicate with a spare server when a node failed to communicate with current server. in the mean while, nodes will modify the servers list. 
![Networks](./images/Networks.png)

## Cluster Setup 
Every node and server in the cluster will install NPLRuntime at first.
```
git clone https://github.com/LiXizhi/NPLRuntime.git
git submodule init
git submodule update
./build_linux.sh
```

Here we defined Node class, its member variables and its methods are given by
```
Node = {
    HostName = "node1",
    IP = " ",
    ServerList = {},
    CPU = 0,
    Memory = 0,
    Disk = 0,
    Network = 0,
    ProcessList = {},
}
function Node.modifyServerList (newServerList)
    Node.ServerList = newServerList;
end
function Node.sendLoadInfo ()
    send(ServerIP, CPU, Memory, Disk, Network);
end
function Node.sendLog ()
    send(ServerIP, Log);
end
function Node.sendCurrentProcess ()
    send(ServerIP, Node.ProcessList);
end
function Node.startProcess (script)
    start(script);
end 
function Node.endProcess (processName)
    end(processName);
end
```

If a node acts as a server, it is defined as Server class, which extends Node class.
```
Server = Node:extend(
    function getClusterLoadInfo ()
    end
    function getClusterLog ()
    end
    function getClusterProcess ()
    end
    function getOptimalNode ()
    end 
    function sendCommand (currentNode, script, callback)
    
    end 
);
```

A node or server will instant a object of Node class or Server class to start an NPL cluster service.


## WorkFlow
### 1. Instant a Server class to start an NPL cluster service.
```
-- on server 
NplClusterServer = Server:new();

-- on node
NplClusterNode = Node:new();
```

### 2.Computing  
(1) Start a process
```
-- on server
os.GetUrl("http://localhost:8099/api/newProcess?script='xxxxx'", function(script, callback){
    CurrentNode = NplClusterServer.getOptimalNode;
    NplClusterServer.sendCommand(CurrentNode, script, callback);
});

-- on node
NplClusterNode.start(script);
```

(2) End a process
```
-- on server
os.GetUrl("http://localhost:8099/api/endProcess?processName='xxxxx'", function(processName, callback){
    CurrentClusterProcess = NplClusterServer.getClusterProcess;
    ProcessNode = CurrentClusterProcess[processName];
    script = "end processName";
    NplClusterServer.sendCommand(ProcessNode, script, callback);
});

-- on node
NplClusterNode.end(processName);
```

### 3.Monitoring
(1) Get cluster process list
```
-- on server
os.GetUrl("http://localhost:8099/api/getProcessList", function(callback){
    NplClusterServer.getClusterProcess();
});

-- on node
NplClusterNode.sendCurrentProcess ();
```

(2)Get cluster log
```
-- on server
os.GetUrl("http://localhost:8099/api/getLog", function(callback){
    NplClusterServer.getClusterLog();
});

-- on node
NplClusterNode.sendLog ();
```

(3)Get cluster load information 
```
-- on server
os.GetUrl("http://localhost:8099/api/getLoadInfo", function(callback){
    NplClusterServer.getClusterLoadInfo();
});

-- on node
NplClusterNode.sendLoadInfo ();
```
