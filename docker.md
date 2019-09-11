# Docker

## Docker架构原理
![](image/3.png)

## Docker网络映射
![](image/5.png)

## docker学习笔记
```

Docker安装

centos7安装
https://www.cnblogs.com/yufeng218/p/8370670.html
无法启动轻执行

=================================================================
查看文件系统 /etc/docker/daemon.json 删除里面内容用    空的花括号代替。  

{}   保存退出

输入  service docker restart

OK
==================================================================




安装http://www.runoob.com/docker/centos-docker-install.html
1、C:\Users\47928\.docker\machine\cache  目录拷入boot2docker.iso镜像文件
2、安装完之后使用docker version查看


Docker使用

docker images  查看所有docker镜像
docker pull hello-world 拉取镜像
docker run hello-world 运行hello-word

docker pull hub.c.163.com/library/nginx:latest 拉取网易镜像中心的镜像

docker ps 查看目前机器上运行的容器
docker run - d  hub.c.163.com/library/nginx:latest      - d代表后台运行


docker exec -it 6f44 bash  进入容器，-it保证输入有效而且分配一个Linxu伪终端

docker stop 6f44   停掉

witch nginx   查询容器的位置

ps -ef 查询当前的服务都有哪些进程

exit  退出容器


Docker网络
网络类型：  bridge   Host  None
端口映射：Host 模式与主机使用同一块网卡、容器看到的网络就是主机的网络
bridge 启动容器时与网桥相连再通过网桥与主机相连
docker run -d -p 8080:80 hub.c.163.com/library/nginx:latest    -p指定端口映射 -P随机端口映射

netstat -na|grep 8080    查看是否开放端口

 mv jpress-web-newest.war  jpress.war  修改文件的名字

----------------运行步骤说明----------------------
Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/engine/userguide/
-----------------------------------------------------------------------------------

制作镜像
1、vi Dockerfile
---------------------------------------
from  hub.c.163.com/library/tomcat:latest

MAINTAINER youxun 1241@163.com

COPY jpress.war /user/local/tomcat/webapps
-------------------------------------------------
2、docker build -t jpress:latest .      构建dockerfile的存放目录  .代表当前目录


-------------build日志
time="2018-07-19T11:25:41+08:00" level=info msg="Unable to use system certificate pool: crypto/x509: system root pool is not available on Windows"
Sending build context to Docker daemon  20.8 MB
Step 1/3 : from hub.c.163.com/library/tomcat
 ---> 72d2be374029
Step 2/3 : MAINTAINER youxun yxbook@163.com
 ---> Running in d16e0b072700
Removing intermediate container d16e0b072700
 ---> 220f4f7eab04
Step 3/3 : COPY jpress.war /usr/local/tomcat/webapps
 ---> 79e8c56e00ad
Successfully built 79e8c56e00ad
Successfully tagged jpress:latest
SECURITY WARNING: You are building a Docker image from Windows against a non-Windows Docker host. All files and directories added to build context will have '-rwxr-xr-x' permissions. It is recommended to double check and reset permissions for sensitive files and directories.

----------------
```

#Dockerfile

```

FROM usedtolove/jre8:latest

VOLUME /tmp

#copy executable jar
ADD target/*.jar app/app.jar

#copy all required dependencies
ARG DEPENDENCY=target/dependency
COPY ${DEPENDENCY}/BOOT-INF/lib /app/lib
COPY ${DEPENDENCY}/META-INF /app/META-INF
COPY ${DEPENDENCY}/BOOT-INF/classes /app

#entrypoint
ENTRYPOINT ["java", "-jar", "/app/app.jar"]

```


#Jekins 配置

![](image/jekins1.jpg)
![](image/jekins2.png)
![](image/jekins3.png)
![](image/jekins4.png)
![](image/jekins5.png)
```
1、General - GitLab Connection   iamlook
2、构建后操作


docker stop eureka-server

docker rm eureka-server

docker rmi registry.cn-hangzhou.aliyuncs.com/iothub-dev/eureka-server:latest

docker run -d -e "SPRING_PROFILES_ACTIVE=dev" --network=host --name eureka-server -t registry.cn-hangzhou.aliyuncs.com/iothub-dev/eureka-server:latest


```
