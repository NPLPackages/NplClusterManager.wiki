```
# ubuntu-nplruntime by 2017-03-30
FROM ubuntu:latest
MAINTAINER xuntian "li.zq@foxmail.com"

# 1
RUN apt-get -y update && apt-get -y install git wget 

# 2 
RUN cd /opt && git clone https://github.com/Xuntian/NPLRuntime.git && \
	cd /opt/NPLRuntime && git submodule init && git submodule update

# 3
RUN cd /opt/NPLRuntime && chmod +x npl_install.sh; sync; ./npl_install.sh

# 4
RUN cd /opt/NPLRuntime && chmod +x build_linux.sh; sync; ./build_linux.sh

```