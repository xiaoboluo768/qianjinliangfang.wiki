* 打开、关闭普通查询日志功能，如果设置为1或者ON，则数据库所有的SQL都会被记录下来
 * 参数general_log_file可设置普通查询日志路径和文件名，如果不设置，则默认在datadir目录下命名为hostname.log
 * 参数log_output控制查询日志的输出路径。默认为FILE，如果查询日志功能打开，则记录到文件，NONE值表示文件和表都不记录，TABLE表示记录到表（general_log表），注意，log_output参数也同时控制慢查询日志的输出，关于慢查询日志的相关说明参考slow_query_log参数.
 * 普通查询日志可以使用sql_log_off系统变量关闭当前会话或者全局的普通查询日志记录功能，该变量默认值为0，表示启用记录功能（set global|session sql_log_off=0|1;）
 * 全局变量，动态变量，默认为OFF，布尔型。线上环境不建议打开，在排查问题时可以在session级别打开。

------

上一篇：[binlog_rows_query_log_events](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/binlog_rows_query_log_events) | 下一篇：[log_syslog_tag](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/log_syslog_tag)