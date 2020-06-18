### 32.2　问题现象
```
[root@localhost~]# sysbench --db-driver=mysql --time=60000 --report-interval=1\
 --mysql-host=10.244.0.3 --mysql-port=3306 --mysql-user=sbtest --mysql-password=sbtest\
 --mysql-db=sbtest –tables =24 --table-size=500000 --db-ps-mode=disable oltp_insert run\
  --threads=256
```

------

上一篇：[第31章　MySQL最多只允许214个连接](https://github.com/xiaoboluo768/qianjinliangfang/wiki/%E7%AC%AC31%E7%AB%A0%E3%80%80MySQL%E6%9C%80%E5%A4%9A%E5%8F%AA%E5%85%81%E8%AE%B8214%E4%B8%AA%E8%BF%9E%E6%8E%A5) | 下一篇：[第33章　硬件和系统调优](https://github.com/xiaoboluo768/qianjinliangfang/wiki/%E7%AC%AC33%E7%AB%A0%E3%80%80%E7%A1%AC%E4%BB%B6%E5%92%8C%E7%B3%BB%E7%BB%9F%E8%B0%83%E4%BC%98)