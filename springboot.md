## 一、如何创建springboot项目
```
创建spring initializr  ---- 选择service Url为https://start.spring.io   ----选择web

```

## 二、编写controller及访问方式

```
springBoot 启动方式

1、Application类  main方法
2、cmd  进入项目的目录下mvn spring-boot:run
3、cmd  进入到target目录使用java -jar 文件名 运行程序       ---可以指定走哪个配置文件spring.profiles.active:dev


```

## 三、spring属性文件的配置

```

尽量使用.yml文件的配置

经典配置、这么配置区分测试环境与生产环境
spring:
  profiles:
    active: dev
-----------------------------------

server:
  port: 8080
  cuPsize: B
  girl:
    age: 11
    name: 姓名

如下


yml文件可以注入变量、
@Value("${age}")
private Integer age;



注对象

@Commpent  //必须 否则不能使用@Autwire使用对象
@ConfigurationProperties(prefix="girl") //必须
public class GirlPropertes {


  private String name;

  private Integer age;

  get set 方法

}
```

## 四、controller的使用
```
@Controller与@RestController的区别

@Controller必须配合模板来使用、xml文件中需要加入spring  thymeleaf模板依赖   不推荐使用

@RestController 注解等同于@Controller 与@ResponseBody一起使用




@RequestMapping(value = "/hello", method = RequestMethod.GET)
@RequestMapping(value = {"/hello","/hiels"} method = RequestMethod.GET) 访问哪个都可以

试一试postman  测试一下post请求

如何传参数

```


## 五、数据操作spring-data-jpa       mysql 可以理解是对hibernate的一个整合
```

pom.xml添加jpa与mysql依赖
spring:
  jpa:
   hibernate:
     ddl-auto: create --运行时会自动创建表
   show-sql: true --控制台可以看到sql语句


事务管理：
例子：
同时插入两条数据、要么全插入、要么全部插入

在service层处理
@Transational
```
