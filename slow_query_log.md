* 打开、关闭慢查询日志功能
  * 参数slow_query_log_file可设置慢查询日志路径和文件名，如果不设置，则默认在datadir目录下命名为hostname-slow.log
  * 参数log_output控制慢查询日志的输出路径。默认为FILE，如果慢查询日志功能打开，则记录到文件，NONE值表示文件和表都不记录，TABLE表示记录到表（slow_log表），注意，log_output参数也同时控制普通查询日志的输出，关于查询日志的相关说明参考general_log参数
  * 全局变量，动态变量，默认为OFF，布尔型。不建议在生产环境打开，在排查问题时可以在session级别打开。

------

上一篇：[thread_cache_size](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/thread_cache_size) | 下一篇：[long_query_time](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/long_query_time)