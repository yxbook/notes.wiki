## Kafka安装配置启动

安装

```
http://kafka.apache.org/downloads

```

配置
```
 vim zookeeper.properties 配置zookeeper路径
 vim server.properties  配置kafka数据路径

```
启动
```
启动zookeeper

./zookeeper-server-start.sh -daemon /home/sddt/kafka/kafka_2.11-2.3.0/config/zookeeper.properties

启动kafka
./kafka-server-start.sh /home/sddt/kafka/kafka_2.11-2.3.0/config/server.properties

```

集成springboot，参看notes项目
