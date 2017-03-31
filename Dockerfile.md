```
# ubuntu-nplruntime by 2017-03-30
FROM ubuntu:latest
MAINTAINER xuntian "li.zq@foxmail.com"

# 1
RUN apt-get -y update && apt-get -y install git build-essential cmake g++-4.9 wget \
	libssl-dev libssh2-1-dev freeglut3 freeglut3-dev libglew1.5 libglew1.5-dev \
	libglu1-mesa libglu1-mesa-dev libgl1-mesa-glx libgl1-mesa-dev

# 2 
RUN cd /opt && git clone https://github.com/LiXizhi/NPLRuntime.git && \
	cd /opt/NPLRuntime && git submodule init && git submodule update

# 3
RUN cd /opt/NPLRuntime && mkdir ./bin && cd ./bin && \
	wget http://sourceforge.net/projects/boost/files/boost/1.61.0/boost_1_61_0.tar.bz2 --no-check-certificate && \
	tar --bzip2 -xf boost_1_61_0.tar.bz2 && \
	cd boost_1_61_0 && \
	./bootstrap.sh --with-libraries="thread,date_time,filesystem,system,chrono,signals,serialization,iostreams,regex" && \
	./b2 link=static threading=multi variant=release && \
	./b2 install && \

```