* 这些线程状态发生在从库上，但是是与连接主库的连接线程相关联，而不是与I / O或SQL线程相关联
  * Changing master：线程正在处理CHANGE MASTER TO语句
  * Killing slave：线程正在处理STOP SLAVE语句
  * Opening master dump table：此状态发生在打开主库dump表之后
  * Reading master dump table data："Opening master dump table"状态之后出现的状态，表示正在从主库dump表读取数据
  * Rebuilding the index on master dump table：“Reading master dump table data”状态之后出现的状态，表示正在重建主库dump表索引

------

上一篇：[Replication Slave SQL Thread States](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/Replication-Slave-SQL-Thread-States) | 下一篇：[Event Scheduler Thread States](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/Event-Scheduler-Thread-States)