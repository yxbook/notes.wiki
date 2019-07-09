# JAVA 高并发

##  实现同步的方式（加锁） synchronized、Lock、ReentrantLock; synchronized和ReentrantLock都是可重入锁



###  区别
```
1）synchronized获取锁的线程执行完了该代码块，然后线程释放对锁的占有，Lock需要手动释放
2）synchronized线程执行发生异常，此时JVM会让线程自动释放锁。
3）当一个线程处于等待某个锁的状态，synchronized是无法被中断的，只有一直等待下去，
  使用Lock可是实现响应中断操作

```

##  等待多线程完成的CountDownLatch

```
CountDownLatch允许一个或多个线程等待其他线程完成操作。
假如有这样一个需求：我们需要解析一个Excel里多个sheet的数据，此时可以考虑使用多线程，每个线程解析一个sheet里的数据，等到所有的sheet都解析完之后，程序需要提示解析完成（或者汇总结果）。在这个需求中，要实现主线程等待所有线程完成sheet的解析操作，最简单的做法是使用join()方法，如代码清单
```
``` java


package com.iamlook.concurrent;

import java.util.Random;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.atomic.AtomicInteger;

public class CountDownLatchTest {

    private static Random sr=new Random(47);

    private static AtomicInteger result=new AtomicInteger(0);

    private static int threadCount=10;//线程数量

    private static CountDownLatch countDown=new CountDownLatch(threadCount);//CountDownLatch


    private static class Parser implements Runnable{
        String name;
        public Parser(String name){
            this.name=name;
        }
        public void run() {
            int sum=0;
            int seed=Math.abs(sr.nextInt()) ;
            Random r=new Random(47);
            for(int i=0;i<100;i++){
                sum+=r.nextInt(seed);
            }
            result.addAndGet(sum);
            System.out.println(name+"线程的解析结果："+sum);
            try {
                Thread.sleep(10000);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
            countDown.countDown();//注意这里
        }
    }
    public static void main(String[] args) throws InterruptedException {
        Thread[] threads=new Thread[threadCount];
        for(int i=0;i<threadCount;i++){
            threads[i]=new Thread(new Parser("Parser-"+i));
        }
        for(int i=0;i<threadCount;i++){
            threads[i].start();
        }
		/*
		for(int i=0;i<threadCount;i++){
			threads[i].join();
		}*/
        System.out.println("我先打印。。。");
        countDown.await();//将join改为使用CountDownLatch
        System.out.println("所有线程解析结束！");
        System.out.println("所有线程的解析结果："+result);
    }
}




```

jmm(java memeroy module)java内存模型




一个问题引发的思考

多线程的作用：提搞效率，cpu利用率
多线程带来的问题：线程安全问题， 原子性问题，可见性问题，脏读-----多线程同时访问共享变量


保证可见性：

volatile可以解决可见性问题   

场景： 跳出while循环

lock指令：
1、当前处理器缓存行写入内存
2、使得其他cpu缓存数据地址无效，需要重新读取

hsdis汇编指令插件可以看到java汇编指令




如何保证原子性：
synchronized， lock， atomic

加锁带来性能问题，如何解决： 粒度（对象锁，类锁）， 锁本身的优化


对象和类的差别class  new object


![多线程](image/thead.png)
