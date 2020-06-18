#### 15.2.1　slave_master_info
```
mysql> select * from slave_master_info\G
......
1 row in set (0.00 sec)
```

#### 15.2.2　slave_relay_log_info
```
mysql> select * from slave_relay_log_info\G
*************************** 1. row ***************************
......
1 row in set (0.00 sec)
```

#### 15.2.3　slave_worker_info
```
mysql> select * from slave_worker_info limit 1\G
......
1 row in set (0.00 sec)
```

#### 15.2.4　gtid_executed
```
# 假设表中有如下实时记录的GTID
mysql> SELECT * FROM mysql.gtid_executed;
......
 
mysql> SELECT * FROM performance_schema.threads WHERE NAME LIKE '%gtid%'\G
......
```

* 温馨提示：关于文中提到的参数的详细解释，可参考本书下载资源中的“附录C”，或详见开源文档：[附录C MySQL常用配置变量和状态变量详解](https://github.com/xiaoboluo768/qianjinliangfang/wiki/%E9%99%84%E5%BD%95C-MySQL%E5%B8%B8%E7%94%A8%E9%85%8D%E7%BD%AE%E5%8F%98%E9%87%8F%E5%92%8C%E7%8A%B6%E6%80%81%E5%8F%98%E9%87%8F%E8%AF%A6%E8%A7%A3)

------

上一篇：[]() | 下一篇：[]()