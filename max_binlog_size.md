* 指定单个二进制日志文件的最大值，如果超过这个值则进行日志滚动，关闭当前正在使用的binlog文件并产生一个新的日志文件，在正在使用的binlog file后缀编号上加一命名新的二进制文件，并把新日志名记录到.index文件中
  * 事务产生的日志在一个块中写入二进制日志，就算事务产生的日志大小超过了配置的最大值，不会拆分为多个块来写入多个二进制日志文件。 因此，如果您有大事务，您可能会在查看文件系统时，看到二进制日志文件大于max_binlog_size。要避免这种情况，请拆分你的大事务为多个小事务。 
  * 如果max_relay_log_size为0，则max_binlog_size的值也适用于中继日志文件的大小控制
  * 全局变量，动态变量，默认值为1G，最小值为4K，最大值为1G，整型值

------

上一篇：[binlog_format](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/binlog_format) | 下一篇：[slave_parallel_workers](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/slave_parallel_workers)