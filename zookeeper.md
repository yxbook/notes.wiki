#  zookeeper实战  搭建分布式集群

```
zookeeper=文件系统+监听通知机制

```
./zkService.sh 启动服务端
./zkCli.sh 启动客户端

ls / 查看节点

创建节点
cretae ／zkpro youxun

删除节点
delete ／zkpro

修改节点
set／zkpro  test

查看节点
get /zkpro


```
youxun
cZxid = 0x2
ctime = Sat Apr 13 17:56:36 CST 2019
mZxid = 0x2
mtime = Sat Apr 13 17:56:36 CST 2019
pZxid = 0x2
cversion = 0
dataVersion = 0   //节点数据版本
aclVersion = 0
ephemeralOwner = 0x0
dataLength = 6
numChildren = 0

```


## zookeeper实现分布式配置中心
