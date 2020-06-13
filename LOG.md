* 第九段信息
  * 这部分显示了关于innodb事务日志（重做日志）子系统的统计信息。内容包括当前日志序列号(LSN)、日志刷新到磁盘的位置(LSN)以及InnoDB上次检查点的位置(LSN)。此外还包括被挂起的写操作统计信息和写性能统计信息，如下：
```
---
LOG
---
# 这行显示了当前最新数据产生的日志序列号
Log sequence number 1351392990515  
# 这行显示了日志已经刷新到哪个位置了（已经落盘到事务日志中的日志序列号）
Log flushed up to   1351392989504 

# 这行显示了上一次检查点的位置（一个检查点表示一个数据和日志文件都处于一致状态的时刻，并且能用于恢复数据），\
如果上一次检查点落后与上一行太多，并且差异接近于事务日志文件的大小，Innodb会触发“疯狂刷”，这对性能而言非常糟糕。
0 pending log writes, 0 pending chkp writes  #这行显示了当前挂起的日志读写操作，可以将这行的值与第7部分FILE I/O对应的值做比较，\
以了解你的I/O有多少是由于日志系统引起的。

Last checkpoint at  1351373900020 
# 这行显示了日志操作的统计和每秒日志I/O数，可以将这行的值与第7部分FILE I/O对应的值做比较，以了解你的I/O有多少是由于日志系统引起的。
286879989 log i/o's done, 15.92 log i/o's/second 
```

------

上一篇：[INSERT BUFFER AND ADAPTIVE HASH INDEX](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/INSERT-BUFFER-AND-ADAPTIVE-HASH-INDEX) | 下一篇：[BUFFER POOL AND MEMORY](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/BUFFER-POOL-AND-MEMORY)