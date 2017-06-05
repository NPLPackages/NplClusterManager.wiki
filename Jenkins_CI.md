# Jenkins持续集成

## Jenkins环境
* Jenkins直接安装在裸机上，因为docker in docker安装目前还有一些问题没有解决，访问url：47.90.1.144:8080, 用户名：keepwork, 密码：keepwork.
* 新建npl-runtime项目，git代码url为https://github.com/LiXizhi/NPLRuntime
* Dockerfile
```
FROM ubuntu:16.04
MAINTAINER xuntian "li.zq@foxmail.com"
RUN apt-get -y update && apt-get -y install git wget build-essential cmake libcurl4-openssl-dev \
        libssl-dev libssh2-1-dev libbz2-dev freeglut3 freeglut3-dev libglew1.5 libglew1.5-dev \
        libglu1-mesa libglu1-mesa-dev libgl1-mesa-glx libgl1-mesa-dev && apt-get clean && rm -rf /var/lib/apt/lists/*
ADD ./ /opt/NPLRuntime 
WORKDIR /opt/NPLRuntime
RUN git submodule init && git submodule update
RUN chmod +x npl_install.sh; sync; ./npl_install.sh && rm -rf /opt/NPLRuntime/bin && rm -rf /usr/local/include/boost
```
* 执行shell指令进行构建
```
docker build -t xuntian/npl-runtime ./
```
* 测试
```
docker run -dti -p 8099:8099 xuntian/npl-runtime
```
运行以上命令，如果能打开网页，则成功构建npl-runtime镜像
* 上传镜像至仓库
```
docker tag xuntian/npl-runtime 121.14.117.251:5000/npl-runtime 
docker push 121.14.117.251:5000/npl-runtime
```