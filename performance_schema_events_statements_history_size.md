* 控制events_statements_history 表中单个线程（会话）的最大行数
  * 全局变量，只读变量，整型值，5.6.3版本引入
    * 5.6.x版本中，5.6.5及其之前的版本默认为10，5.6.6及其之后的版本默认值为-1，通常情况下，自动计算的值都是10
    * 5.7.x版本中，默认值为-1，通常情况下，自动计算的值都是10

------

上一篇：[performance_schema_events_statements_history_long_size](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_events_statements_history_long_size) | 

下一篇：[performance_schema_events_waits_history_long_size](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_events_waits_history_long_size)