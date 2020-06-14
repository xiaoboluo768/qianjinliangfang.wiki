## 附录B show engine innodb status详解
* innodb存储引擎在show engine innodb status（老版本对应的是show innodb status）输出中，其中包含了innodb引擎大量的内部状态信息，它输出就是一个单独的字符串，没有行和列，内容分为很多小段，每一段对应innodb存储引擎不同部分的信息，总体包含两种类型的InnoDB Monitor，如下
  * 标准的InnoDB Monitor状态，包含以下类型的信息：
    * 主线程在后台完成的工作状态信息
    * 信号量等待信息
    * 有关最新外键和死锁错误的数据信息
    * 事务的锁等待信息
    * 活跃事务持有的表锁、记录锁信息
    * 待处理(挂起)的I/O操作和相关统计信息
    * 插入缓冲区和自适应哈希索引统计信息
    * 重做日志信息
    * 缓冲池统计信息
    * 行操作统计信息
  * InnoDB锁状态，这些锁信息也会一并打印到标准InnoDB Monitor 状态输出中

* 注：
  * 输出内容中包含了一些平均值的统计信息，这些平均值是自上次输出结果生成以来的统计数，因此，如果你正在检查这些值，那就要确保已经等待了至少30s的时间，使两次采样之间的积累足够长的统计时间并多次采样，检查计数器变化从而弄清其行为，并不是所有的输出都会在一个时间点上生成，因而也不是所有的显示出来的平均值会在同一时间间隔里重新再计算。而且，innodb有一个内部复位间隔，而它是不可预知的，各个版本也不一样。
  * 这些输出信息足够提供给手工计算出大多数你想要的统计信息，有一款监控工具innotop可以帮你计算出增量差值和平均值。下面，在你的mysql命令行敲下show engine innodb status;看着输出跟着下面的步骤一步一步理解输出信息是什么含义
  * 以下内容基于mysql5.5.24版本做解读，在mysql5.6.x、5.7.x、MySQL 8.0.x版本中，其InnoDB引擎的综合状态输出信息有些地方有调整，如有新版本的阅读需求，请参考官方手册（关于InnoDB的引擎综合状态信息，在官方手册中较为分散，大约散布在如下几个页面中）
    * MySQL 8.0（这里仅列出8.0手册链接，如需要查看其他版本的手册，请将链接中的8.0修改为对应版本的数字编号，例如：5.6、5.7）：
      * https://dev.mysql.com/doc/refman/8.0/en/show-engine.html
      * 标准信息：https://dev.mysql.com/doc/refman/8.0/en/innodb-monitors.html 
      * 锁信息：https://dev.mysql.com/doc/refman/8.0/en/innodb-locking.html
      * change buffer：https://dev.mysql.com/doc/refman/8.0/en/innodb-change-buffer.html 
      * buffer pool：https://dev.mysql.com/doc/refman/8.0/en/innodb-buffer-pool.html#innodb-buffer-pool-monitoring

### [1、启用 InnoDB Monitor 定期输出](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/%E5%90%AF%E7%94%A8-InnoDB-Monitor-%E5%AE%9A%E6%9C%9F%E8%BE%93%E5%87%BA)
### 2、innodb status分段详解
#### [2.1. status头部](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/status%E5%A4%B4%E9%83%A8)
#### [2.2. BACKGROUND THREAD](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/BACKGROUND-THREAD)
#### [2.3. SEMAPHORES](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/SEMAPHORES)
#### [2.4. LATEST FOREIGN KEY ERROR](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/LATEST-FOREIGN-KEY-ERROR)
#### [2.5. LATEST DETECTED DEADLOCK](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/LATEST-DETECTED-DEADLOCK)
#### [2.6. TRANSACTIONS](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/TRANSACTIONS)
#### [2.7. FILE I/O](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/FILE-IO)
#### [2.8. INSERT BUFFER AND ADAPTIVE HASH INDEX](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/INSERT-BUFFER-AND-ADAPTIVE-HASH-INDEX)
#### [2.9. LOG](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/LOG)
#### [2.10. BUFFER POOL AND MEMORY](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/BUFFER-POOL-AND-MEMORY)
#### [2.11. ROW OPERATIONS](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/ROW-OPERATIONS)

------

上一篇：[Event Scheduler Thread States](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/Event-Scheduler-Thread-States) | 下一篇：[启用 InnoDB Monitor 定期输出](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/%E5%90%AF%E7%94%A8-InnoDB-Monitor-%E5%AE%9A%E6%9C%9F%E8%BE%93%E5%87%BA)