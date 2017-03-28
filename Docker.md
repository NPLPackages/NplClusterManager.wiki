## Docker  

### Installer guide  
1. Linux environment: Ubuntu 16.04  

2. Install steps   
(1) simple method   
sudo apt-get update && sudo apt-get install docker.io  
In this way, the docker installed is not the lastest version, the version installed is 1.10.2. It is no problems for using, but has difficulties updating docker version.  
(2) another method   
* 切换到root权限或者用sudo   
* 升级source列表并保证https和ca证书成功安装   
* apt-get update
* apt-get install apt-transport-https ca-certificates
* 增加新的GPG 密钥
* sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 36A1D7869245C8950F966E92D8576A8BA88D21E9

* 新增或编辑source列表里的docker.list文件

* sudo sh -c "echo deb https://get.docker.io/ubuntu docker main\ > /etc/apt/sources.list.d/docker.list"

* 删除已有的entries

* 按照系统版本增加entry(Ubuntu Xenial 16.04 (LTS)）

* sudo sh -c "echo deb https://get.docker.io/ubuntu docker main\ > /etc/apt/sources.list.d/docker.list"

* 重新执行更新操作，并删除老的repo

* apt-get purge lxc-docker //没有安装的话，跳过

* 查看是否有正确的可用版本

* apt-cache policy docker-engine
```
docker-engine:
  已安装：(无)
  候选： 1.12.4-0~ubuntu-xenial
  版本列表：
    1.12.4-0~ubuntu-xenial 500
        500 https://apt.dockerproject.org/repo ubuntu-xenial/main amd64 Packages
    1.12.3-0~xenial 500
        500 https://apt.dockerproject.org/repo ubuntu-xenial/main amd64 Packages
    1.12.2-0~xenial 500
        500 https://apt.dockerproject.org/repo ubuntu-xenial/main amd64 Packages
    1.12.1-0~xenial 500
        500 https://apt.dockerproject.org/repo ubuntu-xenial/main amd64 Packages
    1.12.0-0~xenial 500
        500 https://apt.dockerproject.org/repo ubuntu-xenial/main amd64 Packages
    1.11.2-0~xenial 500
        500 https://apt.dockerproject.org/repo ubuntu-xenial/main amd64 Packages
    1.11.1-0~xenial 500
        500 https://apt.dockerproject.org/repo ubuntu-xenial/main amd64 Packages
    1.11.0-0~xenial 500
        500 https://apt.dockerproject.org/repo ubuntu-xenial/main amd64 Packages
```

* 从14.04版本以上开始docker推荐安装linux-image-extra

* apt-get install linux-image-extra-$(uname -r)

* 安装docker

* apt-get update

* apt-get install docker-engine

* service docker start