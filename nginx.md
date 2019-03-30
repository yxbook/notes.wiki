#  Nginx

http://nginx.org


## 一、安装Nginx
```

1、首先由于nginx的一些模块依赖一些lib库，所以在安装nginx之前，必须先安装这些lib库，这些依赖库主要有g++、gcc、openssl-devel、pcre-devel和zlib-devel 所以执行如下命令安装


   yum install gcc-c++
   yum install pcre pcre-devel  
   yum install zlib zlib-devel  
   yum install openssl openssl--devel

2、安装之前，最好检查一下是否已经安装有nginx

      find -name nginx  

如果系统已经安装了nginx，那么就先卸载

      yum remove nginx  

首先进入/usr/local目录

      cd /usr/local  



其实在 nginx-1.12.0 版本中你就不需要去配置相关东西，默认就可以了。当然，如果你要自己配置目录也是可以的。
      1.使用默认配置

      ./configure
      2.自定义配置（不推荐）

      ./configure \
      --prefix=/usr/local/nginx \
      --conf-path=/usr/local/nginx/conf/nginx.conf \
      --pid-path=/usr/local/nginx/conf/nginx.pid \
      --lock-path=/var/lock/nginx.lock \
      --error-log-path=/var/log/nginx/error.log \
      --http-log-path=/var/log/nginx/access.log \
      --with-http_gzip_static_module \
      --http-client-body-temp-path=/var/temp/nginx/client \
      --http-proxy-temp-path=/var/temp/nginx/proxy \
      --http-fastcgi-temp-path=/var/temp/nginx/fastcgi \
      --http-uwsgi-temp-path=/var/temp/nginx/uwsgi \
      --http-scgi-temp-path=/var/temp/nginx/scgi
      注：将临时文件目录指定为/var/temp/nginx，需要在/var下创建temp及nginx目录

````

##  二、编译安装
```
make
make install
查找安装路径：

whereis nginx

```

##  三、启动、停止nginx

```
cd /usr/local/nginx/sbin/
./nginx
./nginx -s stop  
./nginx -s quit
./nginx -s reload


查询nginx进程：

ps aux|grep nginx
重启 nginx
1.先停止再启动（推荐）：
对 nginx 进行重启相当于先停止再启动，即先执行停止命令再执行启动命令。如下：

./nginx -s quit
./nginx
2.重新加载配置文件：
当 ngin x的配置文件 nginx.conf 修改后，要想让配置生效需要重启 nginx，使用-s reload不用先停止 ngin x再启动 nginx 即可将配置信息在 nginx 中生效，如下：
./nginx -s reload


```

##  四、负载均衡策略


###  upstream状态值说明

```

upstream还可以为每个设备设置状态值，这些状态值的含义分别如下：

down 表示单前的server暂时不参与负载.

weight 默认为1.weight越大，负载的权重就越大。

max_fails ：允许请求失败的次数默认为1.当超过最大次数时，返回proxy_next_upstream 模块定义的错误.

fail_timeout : max_fails次失败后，暂停的时间。

backup： 其它所有的非backup机器down或者忙的时候，请求backup机器。所以这台机器压力会最轻。


upstream bakend{ #定义负载均衡设备的Ip及设备状态
      ip_hash;
      server 10.0.0.11:9090 down;
      server 10.0.0.11:8080 weight=2;
      server 10.0.0.11:6060;
      server 10.0.0.11:7070 backup;
}


```


- 负载均衡配置

```

1. 在http节点下，添加upstream节点。

upstream tomcatserver {
      server 10.0.6.108:7080;
      server 10.0.0.85:8980;
}

2.  将server节点下的location节点中的proxy_pass配置为：http:// + upstream名称，即“
http://tomcatserver”.


location / {
            root  html;
            index  index.html index.htm;
            proxy_pass http://tomcatserver;
}


```

- 负载均衡策略-轮询

```
upstream按照轮询（默认）方式进行负载，每个请求按时间顺序逐一分配到不同的后端服务器，如果后端服务器down掉，能自动剔除。虽然这种方式简便、成本低廉。但缺点是：可靠性低和负载分配不均衡。适用于图片服务器集群和纯静态页面服务器集群。

可以指定权重参数weight指定命中率，max_fails = 2 连续失败2次后不再连接，fail_timeout=30s指连接超时30s

upstream tomcatserver {
      server 10.0.6.108:7080 weight = 2 max_fails = 2 fail_timeout=30s;
      server 10.0.0.851:8980 weight = 1 max_fails = 2 fail_timeout=30s;
}

```

- 负载均衡策略-ip_hash（访问ip）

```

每个请求按访问ip的hash结果分配，这样每个访客固定访问一个后端服务器，可以解决session的问题。

upstream favresin{
      ip_hash;
      server 10.0.0.10:8080;
      server 10.0.0.11:8080;
}


```

- 负载均衡策略-url-hash

```

按访问url的hash结果来分配请求，使每个url定向到同一个后端服务器，后端服务器为缓存时比较有效。

注意：在upstream中加入hash语句，server语句中不能写入weight等其他的参数，hash_method是使用的hash算法。

 upstream resinserver{
      server 10.0.0.10:7777;
      server 10.0.0.11:8888;
      hash $request_uri;
      hash_method crc32;
}



```

- 负载均衡策略-fair

```

按后端服务器的响应时间来分配请求，响应时间短的优先分配。与weight分配策略类似。

 upstream favresin{      
      server 10.0.0.10:8080;
      server 10.0.0.11:8080;
      fair;
}


```
