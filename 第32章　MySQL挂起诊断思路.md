### 32.2　问题现象
```
[root@localhost~]# sysbench --db-driver=mysql --time=60000 --report-interval=1\
 --mysql-host=10.244.0.3 --mysql-port=3306 --mysql-user=sbtest --mysql-password=sbtest\
 --mysql-db=sbtest –tables =24 --table-size=500000 --db-ps-mode=disable oltp_insert run\
  --threads=256
```

------

上一篇：[]() | 下一篇：[]()