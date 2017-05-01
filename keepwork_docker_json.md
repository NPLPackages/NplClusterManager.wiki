```
{
  "id": "keepwork",
  "cmd": "/opt/wikicraft/start.sh",
  "cpus": 1,
  "mem": 128.0,
  "instances": 1,
  "container": {
    "type": "DOCKER",
    "docker": {
      "image": "xuntian/keepwork",
      "network": "BRIDGE",
      "portMappings": [
        { "containerPort": 8099, "hostPort": 0, "servicePort": 9000, "protocol": "tcp" }
      ]
    }
  }
  
}
```