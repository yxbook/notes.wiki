#  Hellow  MarkDown

# h1一级标题
## h2二级标题
### h3三级标题
#### h4四级标题

---
## 三个以上的短线 可以设置分割线
---
## 如何插入一张图片
```
  使用Atom-setting-install先安装markdown-image插件
  截图后ctrl+v
```
![i am image](.png)

## 超链接

[我是超链接](https://www.google.com "我是google")
![GitHub Mark](http://github.global.ssl.fastly.net/images/modules/logos_page/GitHub-Mark.png "GitHub Mark")


## 表格


| column1       | column2| column3  | column4 |
| ------------- |:--------:|:--------:|--------:|
| col 3 is      | right-aligned | $1600 |  
| col 2 is      | centered      | $12 |
| zebra stripes | are neat      | $1 | [Goole](www.google.com)


# 强调语句
```
星号与下划线都可以，单是斜体，双是粗体，符号可跨行，符号可加空格

**这是一个强调语句**

*这是一个带斜体的强调语句*

__我也是一个强调__

_我也是斜体的一个强调，哈哈_

```
**这是一个强调语句**

*这是一个带斜体的强调语句*

__我也是一个强调__

_我也是斜体的一个强调，哈哈_


---
***
___

## 引用

```
>我是一个应用
>>我是一个二级引用
>>> 我是一个多级引用
```
>我是一个应用
>>我是一个二级引用
>>> 我是一个多级引用

# 无需列表
```
- 我是使用-，我是无序的
* 我使用*，我也是无序的
+ 我使用+，我还是无序的 哈哈哈！！！

```
- 我是使用-，我是无序的
* 我使用*，我也是无序的
+ 我使用+，我还是无序的 哈哈哈！！！


# 有序列表
```
1. 我写数字就是有序的啦啦 哈哈
4. 写的4、但为什么排在第二额
2. 这个顺序好像与写几没啥关系

```
1. 我写数字就是有序的啦啦 哈哈
4. 写的4、但为什么排在第二额
2. 这个顺序好像与写几没啥关系


#嵌套列表

- 我是第一层
  - 我是第二
    - 我是第三
      - 我是第四


# Code view

``` java
/**
 我是一段java代码
**/
public class UserInfo(){

private String name;

private String phone;

}

```

``` json
{
  "userInfo":[
    {
     "name": "youxun",
     "phone": "13261656101"
    },
    {
     "name": "youxun",
     "phone": "13261656101"
    }
  ]
}
```

``` xml
<?xml version="1.0" encoding="utf-8"?>
<userInfo>
  <name>youxun</name>
  <phone>1327277282</phone>
</userInfo>
```

## 字体设置方式
<font color=#0099ff size=12 face="黑体">黑体</font>  
<font color=red size=5>gray</font>



## TODO LIST

- [ ] not finished
- [x] is finished
 - [ ] Java语言
 - [ ] C++
 - [x] i am wondo to do this !
