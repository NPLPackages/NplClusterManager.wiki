```
docker run -d \
-p 2181:2182 \
-p 2888:2888 \
-p 3888:3888 \
garland/zookeeper



docker run --net="host" \
-p 5050:5050 \
-e "MESOS_HOSTNAME=${HOST_IP}" \
-e "MESOS_IP=${HOST_IP}" \
-e "MESOS_ZK=zk://${HOST_IP}:32821/mesos" \
-e "MESOS_PORT=5050" \
-e "MESOS_LOG_DIR=/var/log/mesos" \
-e "MESOS_QUORUM=1" \
-e "MESOS_REGISTRY=in_memory" \
-e "MESOS_WORK_DIR=/var/lib/mesos" \
-d \
garland/mesosphere-docker-mesos-master




docker run -d \
-p 8080:8080 \
garland/mesosphere-docker-marathon --master zk://${HOST_IP}:32821/mesos \
--zk zk://${HOST_IP}:32821/marathon




docker run -d \
--name mesos_slave_1 \
--entrypoint="mesos-slave" \
-p 31000 \
-e "MESOS_MASTER=zk://${HOST_IP}:32821/mesos" \
-e "MESOS_LOG_DIR=/var/log/mesos" \
-e "MESOS_LOGGING_LEVEL=INFO" \
garland/mesosphere-docker-mesos-master:latest

docker run -d \
-p 8080:8080 \
garland/mesosphere-docker-marathon --master zk://${HOST_IP}:32768/mesos \
--zk zk://${HOST_IP}:32768/marathon


docker run -d \
--name mesos_slave_1 \
--entrypoint="mesos-slave" \
-e "MESOS_MASTER=zk://${HOST_IP}:32821/mesos" \
-e "MESOS_LOG_DIR=/var/log/mesos" \
-e "MESOS_LOGGING_LEVEL=INFO" \
garland/mesosphere-docker-mesos-master:latest

docker run -d \
--name mesos_slave_2 \
--entrypoint="mesos-slave" \
--expose=31000-31050 \
-P \
-e "MESOS_MASTER=zk://${HOST_IP}:32821/mesos" \
-e "MESOS_LOG_DIR=/var/log/mesos" \
-e "MESOS_LOGGING_LEVEL=INFO" \
garland/mesosphere-docker-mesos-master \
--resources="ports(*):[31000-31050]"




docker run -d \
--net host \
-p 2181 \
-e MYID=1 \
-e SERVERS=${HOST_IP} \ 
--name=zookeeper \
mesoscloud/zookeeper:latest


docker run -d \
-e MYID=1 \
-p 2181:2181 \
-e SERVERS=0.0.0.0 \
--name=zookeeper_t \
--net=host \
--restart=always \
mesoscloud/zookeeper






docker run -d \
--net=host \
-e MESOS_HOSTNAME=${HOST_IP} \
-e MESOS_IP=${HOST_IP} \
-e MESOS_QUORUM=1 \
-e MESOS_ZK=zk://${HOST_IP}:2181/mesos \
--name mesos-master  \
--restart always \
mesoscloud/mesos-master


docker run -d \
--net host \
-e MARATHON_HOSTNAME=${HOST_IP} \
-e MARATHON_HTTPS_ADDRESS=${HOST_IP} \
-e MARATHON_HTTP_ADDRESS=${HOST_IP} \
-e MARATHON_MASTER=zk://${HOST_IP}:2181/mesos \
-e MARATHON_ZK=zk://${HOST_IP}:2181/marathon \
--name marathon \
--restart always \
mesoscloud/marathon


docker run -d \
--net host \
-e MESOS_HOSTNAME=${HOST_IP} \
-e MESOS_IP=${HOST_IP} \
-e MESOS_MASTER=zk://${HOST_IP}:2181/mesos \
-v /sys/fs/cgroup:/sys/fs/cgroup \
-v /var/run/docker.sock:/var/run/docker.sock \
--name mesos-slave \
--restart always \
--privileged \
mesoscloud/mesos-slave




docker run -d \
-e CHRONOS_HTTP_PORT=4400 \
-e CHRONOS_MASTER=zk://${HOST_IP}:2181/mesos \
-e CHRONOS_ZK_HOSTS=${HOST_IP}:2181 \
--name chronos --net host --restart always mesoscloud/chronos


```
