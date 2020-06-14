* 该选项用于设置普通查询日志和慢查询日志输出的目的地。 选项值可以为TABLE，FILE或NONE中的一个或多个，多个值使用逗号分隔。
  * TABLE表示将日志记录到表中：mysql.general_log和mysql.slow_log表
  * FILE 表示将日志记录到磁盘文件中：--general_log和--slow_query_log选项指定的路径下的文件，如果不指定，则默认在datadir下，普通日志文件名为hostname.log，慢查询日志文件名为hostname-slow.log
  * NONE 表示禁用日志记录。 如果选项值中存在NONE，则NONE值优先于任何其他值生效。
  * 如果TABLE和FILE同时指定，则日记在表和磁盘文件中都记录
  * 全局变量，动态变量，集合类型，默认值为FILE，有效值为：FILE、TABLE、FILE,TABLE、NONE

------

上一篇：[log_warnings](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/log_warnings) | 下一篇：[binlog_transaction_dependency_tracking](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/binlog_transaction_dependency_tracking)