# SpringCloud学习笔记

## 微服务项目架构图
![](image/7.png)


## 简单的微服务架构图
![](image/6.png)


## 单体架构图
![](image/8.png)

## 熔断器原理
![](image/9.png)


## 限流拦截器-令牌桶原理
![](image/10.png)


```
1、单体架构

业务写到一起没有依赖、所有业务部署在一个容器、共用一个DB

优点：容易测试、容易部署

缺点：开发效率低、代码维护困难、部署不够灵活（构建时间长、小修改就重新发布）、稳定性不高（牵一发而动全身）、扩展性太低

2、分布式架构特点
支持应用程序和服务的开发、利用物理架构由
A多个自治处理元素、B不共享主内存、C但通过网络发送消息合作

微服务架构的基础框架/组件

A服务注册发现--服务网关（service Gateway）
所有请求都经过网关、限流、容错、监控和日志、路由功能、用户认证、授权、安全性

B后端通用服务--注册服务到服务注册表

C前端服务--发现服务


3、SpringCloud特点
是一个组件集合、简化了分布式开发

Eureka 服务注册与发现

Eureka Service  注册中心：服务端注册服务、访问可以看到注册的服务信息

newProject---Cloud Discovery --Eureka Service

service端会不断监控client端的心跳

启动主类注解
@SpringBootApplication
@EnableEurekaServer

Eureka Client  服务注册

newProject---Cloud Discovery --Eureka Discovery
启动主类注解
@SpringBootApplication
@EnableDiscoveryClient


Eureka高可用方案、生产环境建议至少两台以上、注册中心可以互相注册

心跳检测、健康检测、负载均衡


服务端发现-Nginx Zookeeper
客户端发现-Eureka

微服务的特点： 异构   --不同语言  --不同类型数据库



------------------
负载均衡器Ribbon
http://www.rabbitmq.com/download.html
原理：客户端向服务器、比如向Eureka服务拉取已注册的可用服务信息、根据负载均衡策略直接命中哪台服务发送请求、整个过程都是在客户端完成、
    并不需要服务端参与、springcloud中客户端负载均衡就是Ribbon组件、他是基于NetfixRibbon实现、通过springcloud可以轻松的面向restFul模板请求、
  自动转化成客户端负载均衡服务调用、restTemplate、 Feigin、Zuul都使用到Ribbon、在结合使用Ribbon负载均衡实现中、封装了httpclient与OKhttp
两种请求端实现。采用轮询、随机等策略、默认轮询。

可以在yml配置文件中改变策略、可以去官网查询Ribbon配置
例子：
PRODUCT:
   RIBBON:
   NFLoadBalancerRuleClassName=com.bqjr.spring.cloud.zuul.ribbonextend.IpUserHashRule


Riboon实现软负载均衡核心有三点：
1、服务发现 ----依据服务的名字找到可用的服务实例
2、服务选择规则----依据规则策略从服务列表中找到一个有效的服务
3、服务监听-----检测失效的服务、做到高效剔除

流程---serviceList  ---ServiceListFilter---IRule



使用Feign实现应用通信
Feign是一个声明式REST客户端（伪RPC）、
采用接口加注解的方式、本质是http请求、内部使用Ribbon作负载均衡

1、第一步pom.xml加入maven依赖
  <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-openfeign</artifactId>
        </dependency>
2、第二步在启动的主类加入注解
@EenableFeignClients

3、第三步声明调用哪个服务的哪些方法、定义一个接口
@FeignClient(name="product")
public interface ProductClient(){

  @GetMapping("/msg")
   String productMsg();
}

然后使用：

@Autowire
private ProductClient client；

@GetMapping("/msg")
   String ProductMsg(){
      client.productMsg();
   }




----------

RibbonMQ的基本使用

pom.xml中引入依赖RibbonMq、可以按消息类型接收

消息的延时处理、消息的优先级处理


SpringCloud Stream 是一个微服务应用构建消息驱动能力的框架



网关服务要素：处理非业务

1、稳定性、高可用

2、性能、高并发

3、安全性

4、扩张性

常用网关方案：

Nginx + Lua

Kong

Tyk  ---Go语言开发

Zuul


zuul:
  routes:
  # /myProduct/product/list -> /product/product/list
    aaaaaa:
      path: /myProduct/**
      serviceId: product
      sensitiveHeaders:
  #简洁写法
#    product: /myProduct/**
  #排除某些路由
  ignored-patterns:
    - /**/product/listForOrder
management:
  security:
    enabled: false



动态路由的配置
@SpringBootApplication
@EnableZuulProxy
public class ApiGatewayApplication {

	public static void main(String[] args) {
		SpringApplication.run(ApiGatewayApplication.class, args);
	}


   @ConfigurationProperties("zuul")
    @RefreshScope
   public ZuulProperties zuulProperties() {
       return new ZuulProperties();
    }

}



#Redis使用

```java

<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>

      @Autowired
      private StringRedisTemplate stringRedisTemplate;

      stringRedisTemplate.opsForValue().set("Kdsdsad", "这是一个redis");

      String val = stringRedisTemplate.opsForValue().get("Kdsdsad");


````
