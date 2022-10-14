```java

1、安装宝塔
yum install -y wget && wget -O install.sh http://download.bt.cn/install/install_6.0.sh && sh install.sh

2、bt default

2、通过宝塔安装mysql
3、通过宝塔安装nginx
4、通过宝塔安装redis
5、通过宝塔安装node


7、安装git
yum install git

8、安装jdk1.8

创建安装目录

mkdir /usr/local/java/

解压至安装目录

tar -zxvf jdk-8u221-linux-x64.tar.gz -C /usr/local/java/

设置环境变量

vim /etc/profile

在末尾添加

# Java11环境变量配置
export JAVA_HOME=/usr/local/java/jdk-11.0.16
export PATH=$PATH:$JAVA_HOME/bin
export CLASSPATH=$JAVA_HOME/lib
 
 
# Java8环境变量配置
export JAVA_HOME=/usr/local/java/jdk1.8.0_221
export JRE_HOME=${JAVA_HOME}/jre
export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib
export PATH=${JAVA_HOME}/bin:$PATH

source /etc/profile

添加软链接
ln -s /usr/local/java/jdk1.8.0_221/bin/java /usr/bin/java

java -version




9、安装maven


mkdir /usr/local/maven/

wget https://archive.apache.org/dist/maven/maven-3/3.6.3/binaries/apache-maven-3.6.3-bin.tar.gz
tar -zxvf apache-maven-3.6.3-bin.tar.gz -C /usr/local/maven/
export MAVEN_HOME=/usr/local/maven/apache-maven-3.6.3
export PATH=$MAVEN_HOME/bin:$PATH


```

Centos下git pull免密码操作
在终端输入以下指令：
git config --global credential.helper store

然后再次执行pull操作，还是会提示一次输入帐号与密码。
断开终端链接，重连，再次进行pull操作，直接就拉取代码了，不用再输入帐号密码了


