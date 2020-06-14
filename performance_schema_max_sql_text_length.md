* 控制存入events_statements_current，events_statements_history和events_statements_history_long语句事件表中的SQL_TEXT列的最大SQL长度字节数。 超出系统变量performance_schema_max_sql_text_length的部分将被丢弃，不会记录，一般情况下不需要调整该参数，除非被截断的部分与其他SQL比起来有很大差异
  * 全局变量，只读变量，整型值，默认值为1024字节，取值范围为0~1048576，5.7.6版本引入
  * 降低系统变量performance_schema_max_sql_text_length值可以减少内存使用，但如果汇总的SQL中，被截断部分有较大差异，会导致没有办法再对这些有较大差异的SQL进行区分。 增加该系统变量值会增加内存使用，但对于汇总SQL来讲可以更精准地区分不同的部分。

------

上一篇：[performance_schema_max_socket_instances](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_max_socket_instances) | 下一篇：[performance_schema_max_table_handles](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_max_table_handles)