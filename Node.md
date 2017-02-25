NodeClient作为节点控制器对集群中的每台计算机进行调度，因此需要了解每台计算机资源占用情况。因此它将向集群中每台计算机发出获取资源详情的请求，得到的响应是每台计算机资源占用情况。之后根据每台计算机的资源占用情况确定最佳的计算节点，并把计算任务分配给该计算节点。

* bootstraper
```
local function activate()
    NPL.activate("NodeClient.lua", {type="res"});
end
NPL.this(activate)
```

NodeServer有两个作用，一是对于user的请求做出回应，而是对于NodeClient的请求做出回应，