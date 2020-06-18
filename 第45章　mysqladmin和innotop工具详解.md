#### 45.1.2　实战演示
* 1．以每秒的时间间隔打印状态变量信息
```
[root@localhost ~]# mysqladmin -uroot -ppassword ext -r -i 1 -c 2 |grep -iE 'connected|\ running|bytes_rece|bytes_sent'
......
```

* 2．查看系统配置参数
```
[root@localhost ~]# mysqladmin -uroot -ppassword varia |grep -iE 'max_connection|\　innodb_io|buffer_pool_size|log_file_size'
......
```

* 3．查看线程和锁信息
```
# 执行debug命令
[root@localhost ~]# mysqladmin -uroot -ppassword debug

......
```

* 4．关闭数据库
```
[root@localhost views]# mysqladmin -uroot -ppassword shutdown
[root@localhost views]# pgrep mysqld
[root@localhost views]# 
```

* 5．检查实例是否存活
```
# 当数据库实例不可访问时，将报出无法连接的错误
[root@localhost views]# mysqladmin -uroot -ppassword ping
......

[root@localhost views]# service mysqld start
Starting MySQL............. SUCCESS! 

# 当数据库实例可以访问时，将返回"mysqld is alive"字符串
[root@localhost views]# mysqladmin -uroot -ppassword ping
mysqld is alive
```

#### 45.2.1　安装innotop
```
[root@localhost ~]# wget https://codeload.github.com/innotop/innotop/zip/ master
......

[root@localhost ~]# ll master.2 
-rw-r--r-- 1 root root 191371 Sep 17 20:16 master.2
[root@localhost ~]# unzip master.2
......
[root@localhost ~]# cd innotop-master/
[root@localhost innotop-master]# ll
......

# 安装依赖包
[root@localhost innotop-master]# yum install perl-DBI perl-DBD-MySQL perl-TermReadKey\ perl-Time-HiRes -y
......

# 编译
[root@localhost innotop-master]# perl Makefile.PL
......
[root@localhost innotop-master]# echo $?
0
[root@localhost innotop-master]# make install
......
[root@localhost innotop-master]# echo $?
0

[root@localhost innotop-master]# innotop --version
innotop Ver 1.11.4
```

#### 45.2.2　命令行选项
```
[root@localhost innotop-master]# innotop --help
......
```

#### 45.2.3　交互式选项
```
[root@localhost innotop-master]# innotop -uroot -ppassword
......
```

#### 45.2.4
* 图 45-9
![图 45-9](https://github.com/xiaoboluo768/qianjinliangfang/blob/master/image/%E5%9B%BE%2045-9.png)
* 图 45-11
![图 45-11](https://github.com/xiaoboluo768/qianjinliangfang/blob/master/image/%E5%9B%BE%2045-11.png)
* 图 45-12
![图 45-12](https://github.com/xiaoboluo768/qianjinliangfang/blob/master/image/%E5%9B%BE%2045-12.png)

------

上一篇：[]() | 下一篇：[]()