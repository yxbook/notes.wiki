# JVM知识点

##  JVM相关
```

jps:与unix上的ps类似，用来显示本地的java进程，可以查看本地运行着几个java程序，并显示他们的进程号


jstat工具特别强大，有众多的可选项，详细查看堆内各个部分的使用量，以及加载类的数量。使用时，需加上查看进程的进程id，和所选参数。以下详细介绍各个参数的意义。

jstat -class pid:显示加载class的数量，及所占空间等信息。
jstat -compiler pid:显示VM实时编译的数量等信息。
jstat -gc pid:可以显示gc的信息，查看gc的次数，及时间。其中最后五项，分别是young gc的次数，young gc的时间，full gc的次数，full gc的时间，gc的总时间。
jstat -gccapacity:可以显示，VM内存中三代（young,old,perm）对象的使用和占用大小，如：PGCMN显示的是最小perm的内存使用量，PGCMX显示的是perm的内存最大使用量，PGC是当前新生成的perm内存占用量，PC是但前perm内存占用量。其他的可以根据这个类推， OC是old内纯的占用量。
jstat -gcnew pid:new对象的信息。
jstat -gcnewcapacity pid:new对象的信息及其占用量。
jstat -gcold pid:old对象的信息。
jstat -gcoldcapacity pid:old对象的信息及其占用量。
jstat -gcpermcapacity pid: perm对象的信息及其占用量。
jstat -util pid:统计gc信息统计。
jstat -printcompilation pid:当前VM执行的信息。
除了以上一个参数外，还可以同时加上 两个数字，如：jstat -printcompilation 3024 250 6是每250毫秒打印一次，一共打印6次，还可以加上-h3每三行显示一下标题。




jconsole是一个用java写的GUI程序，用来监控VM，并可监控远程的VM，非常易用，而且功能非常强。使用方法：命令行里打 jconsole，选则进程就可以了。
JConsole中关于内存分区的说明。

```


https://www.cnblogs.com/aspirant/p/7200523.html

数据结构在线演练
https://www.cs.usfca.edu/~galles/visualization/Algorithms.html

JVM指令
https://www.jianshu.com/p/bc91c6b46d7b

查看字节码工具
https://github.com/ingokegel/jclasslib/releases

## 什么是类加载器
http://www.importnew.com/25295.html

![classload](image/classload.png)

当一个类加载器收到类加载任务，会先交给其父类加载器去完成，因此最终加载任务都会传递到顶层的启动类加载器，只有当父类加载器无法完成加载任务时，才会尝试执行加载任务。

采用双亲委派的一个好处是比如加载位于rt.jar包中的类java.lang.Object，不管是哪个加载器加载这个类，最终都是委托给顶层的启动类加载器进行加载，这样就保证了使用不同的类加载器最终得到的都是同样一个Object对象。

在有些情境中可能会出现要我们自己来实现一个类加载器的需求，由于这里涉及的内容比较广泛，我想以后单独写一篇文章来讲述，不过这里我们还是稍微来看一下。我们直接看一下jdk中的ClassLoader的源码实现：

```java
protected synchronized Class<?> loadClass(String name, boolean resolve)
        throws ClassNotFoundException {
    // First, check if the class has already been loaded
    //判断一个类是否已经被加载过
    Class c = findLoadedClass(name);
    if (c == null) {
        try {
          //遵循双亲委派的模型，首先会通过递归从父加载器开始找，直到父类加载器是Bootstrap
          //ClassLoader为止
            if (parent != null) {
                c = parent.loadClass(name, false);
            } else {
                c = findBootstrapClass0(name);
            }
        } catch (ClassNotFoundException e) {
            // If still not found, then invoke findClass in order
            // to find the class.
            c = findClass(name);
        }
    }
    if (resolve) {
      //最后根据resolve的值，判断这个class是否需要解析
        resolveClass(c);
    }
    return c;
}

```


## JAVA虚拟机(类加载,运行时区域,执行引擎)

加载:
- 1、通过一个类的全限定名来获取定义此类的二进制字节流（并没有指明要从一个Class文件中获取，可以从其他渠道，譬如：网络、动态生成、数据库等）；
- 2、将这个字节流所代表的静态存储结构转化为方法区的运行时数据结构；
- 3、在内存中生成一个代表这个类的java.lang.Class对象，作为方法区这个类的各种数据的访问入口；

验证：
- 1、文件格式验证：验证字节流是否符合Class文件格式的规范
- 2、元数据验证
- 3、字节码验证
- 4、符号引用验证

准备:
```
正式为类变量分配内存并设置类变量初始值----初始化阶段value才会是123

public static int value=123

那变量value在准备阶段过后的初始值为0而不是123.因为这时候尚未开始执行任何java方法，而把value赋值为123的putstatic指令是程序被编译后，存放于类构造器()方法之中，所以把value赋值为123的动作将在初始化阶段才会执行。
至于“特殊情况”是指：public static final int value=123，即当类字段的字段属性是ConstantValue时，会在准备阶段初始化为指定的值，所以标注为final之后，value的值在准备阶段初始化为123而非0


```
解析：
```
解析阶段是虚拟机将常量池内的符号引用替换为直接引用的过程。解析动作主要针对类或接口、字段、类方法、接口方法、方法类型、方法句柄和调用点限定符7类符号引用进行

```
初始化：
```
到了初始化阶段，才真正开始执行类中定义的java程序代码，
初始化阶段是执行类构造器<clinit>()方法的过程.
<client>方法是由编译器自动收集类中的类变量的赋值操作和静态语句块中的语句合并而成的

```




![jvm](image/jvm.png)


使用jmap -heap pid可以看堆的使用状况信息
```
Heap Configuration:
   MinHeapFreeRatio         = 0
   MaxHeapFreeRatio         = 100
   MaxHeapSize              = 2113929216 (2016.0MB)
   NewSize                  = 44040192 (42.0MB)
   MaxNewSize               = 704643072 (672.0MB)
   OldSize                  = 88080384 (84.0MB)
   NewRatio                 = 2
   SurvivorRatio            = 8
   MetaspaceSize            = 21807104 (20.796875MB)
   CompressedClassSpaceSize = 1073741824 (1024.0MB)
   MaxMetaspaceSize         = 17592186044415 MB
   G1HeapRegionSize         = 0 (0.0MB)

Heap Usage:
PS Young Generation
Eden Space:
   capacity = 225968128 (215.5MB)
   used     = 204526168 (195.05135345458984MB)
   free     = 21441960 (20.448646545410156MB)
   90.51106888844076% used
From Space:
   capacity = 14155776 (13.5MB)
   used     = 14061096 (13.409706115722656MB)
   free     = 94680 (0.09029388427734375MB)
   99.33115641276042% used
To Space:
   capacity = 17301504 (16.5MB)
   used     = 0 (0.0MB)
   free     = 17301504 (16.5MB)
   0.0% used
PS Old Generation
   capacity = 91226112 (87.0MB)
   used     = 20890144 (19.922393798828125MB)
   free     = 70335968 (67.07760620117188MB)
   22.899303217043823% used

25145 interned Strings occupying 3002864 bytes.

```
