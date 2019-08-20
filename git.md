#git回退版本
```
git log 
git reset --hard b7477f5e7be019b8dd4e224487b9baad4774ad8a
q
```

# git基本操作命令
```
 1、cd  进入工作空间目录
 2、git clone 下载代码
 3、git add    commit之前需要先add一下文件
 4、git commit -m "初始化提交"    提交操作
 5、git pull    拉取代码
 6、git push   提交代码到远程服务仓库
 7、git log   查看提交记录
```

# Git上传代码步骤

```
 预先在git上面创建好项目，然后进入需要上传代码目录
 git init
 git add .
 git commit -m "提交注释"
 git remote add origin https://awsomerepo.yunzexiao.com/youxun/online-eval-config.git
 git push -u origin master

```

# Git global setup 全局设置
```
git config --global user.name "youxun"
git config --global user.email "632017924@qq.com"

```
