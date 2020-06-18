#### 26.3.1　采集应用服务器数据包
```
[root@localhost~]# tcpdump -s 0 -w /tmp/client_3306.pcap --host 10.10.30.161\ 
and port 3306

[root@localhost ~]# mysql -uqbench -pqbench -h10.10.30.161
……
mysql> show processlist;
......
1 row in set (0.01 sec)

mysql> quit
Bye
```

#### 26.3.2　采集数据库服务器数据包
```
[root@localhost ~]# tcpdump -s 0 -w /tmp/server_3306.pcap --host 10.10.30.165 \
and port 3306
```

#### 26.4.2　使用tcpdump解析数据包
* 1．采集MySQL数据包
```
[root@localhost ~]# tcpdump -s 65535 -xx -XX -nn -q -tttt host 10.10.30.165 and port\ 3306 >/tmp/server_3306.txt

[root@localhost ~]# cat /tmp/server_3306.txt
......
```

* 2．解析MySQL数据包
```
[root@localhost ~]# pt-query-digest --type tcpdump /tmp/server_3306.txt
......
```

------

上一篇：[第21章　SQL优化](https://github.com/xiaoboluo768/qianjinliangfang/wiki/%E7%AC%AC21%E7%AB%A0%E3%80%80SQL%E4%BC%98%E5%8C%96) | 下一篇：[第27章　如何避免三天两头换硬盘、内存、主板](https://github.com/xiaoboluo768/qianjinliangfang/wiki/%E7%AC%AC27%E7%AB%A0%E3%80%80%E5%A6%82%E4%BD%95%E9%81%BF%E5%85%8D%E4%B8%89%E5%A4%A9%E4%B8%A4%E5%A4%B4%E6%8D%A2%E7%A1%AC%E7%9B%98%E3%80%81%E5%86%85%E5%AD%98%E3%80%81%E4%B8%BB%E6%9D%BF)