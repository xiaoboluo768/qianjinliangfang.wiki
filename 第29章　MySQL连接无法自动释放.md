### 29.3　诊断分析
```
[root@localhost~]# ipvsadm -l --timeout
Timeout (tcp tcpfin udp): 900 120 300

[root@localhost~]# $netstat -nalpo |grep mysql
tcp        0      0 10.10.90.221:33763          10.10.90.220:3306           ESTABLISHED 6449/mysqld         keepalive (88.11/0/0)
```

------

上一篇：[第28章　每隔45天的MySQL性能低谷](https://github.com/xiaoboluo768/qianjinliangfang/wiki/%E7%AC%AC28%E7%AB%A0%E3%80%80%E6%AF%8F%E9%9A%9445%E5%A4%A9%E7%9A%84MySQL%E6%80%A7%E8%83%BD%E4%BD%8E%E8%B0%B7) | 下一篇：[第31章　MySQL最多只允许214个连接](https://github.com/xiaoboluo768/qianjinliangfang/wiki/%E7%AC%AC31%E7%AB%A0%E3%80%80MySQL%E6%9C%80%E5%A4%9A%E5%8F%AA%E5%85%81%E8%AE%B8214%E4%B8%AA%E8%BF%9E%E6%8E%A5)