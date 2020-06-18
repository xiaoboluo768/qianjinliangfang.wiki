### 29.3　诊断分析
```
[root@localhost~]# ipvsadm -l --timeout
Timeout (tcp tcpfin udp): 900 120 300

[root@localhost~]# $netstat -nalpo |grep mysql
tcp        0      0 10.10.90.221:33763          10.10.90.220:3306           ESTABLISHED 6449/mysqld         keepalive (88.11/0/0)
```

------

上一篇：[]() | 下一篇：[]()