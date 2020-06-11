* 以下列出在主节点Binlog dump线程的State列中可能会出现的最常见的状态。如果在主库上没有看到Binlog Dump线程，这意味着可能没有运行复制或者说当前没有从库连接着主库
  * Finished reading one binlog; switching to next binlog：线程已经完成读取binlog文件，并切换到下一个binlog文件
  * Master has sent all binlog to slave; waiting for more updates：线程已经从二进制日志中读取了所有剩余的更新日志，并将它们发送到从库。线程当前处于空闲状态，正在等待新的更新数据的事件写入二进制日志中
  * Sending binlog event to slave：线程已经从二进制日志中读取了一个事件，现在将其发送到从库（二进制日志由事件组成，一个事件通常是由发生更新的数据和一些其他信息组成）
  * Waiting to finalize termination：线程停止时发生的非常短暂的状态，线程正在执行停止线程相关的动作

------

上一篇：[Query Cache Thread States](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/Query-Cache-Thread-States) | 下一篇：[Replication Slave I O Thread States](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/Replication-Slave-I-O-Thread-States)