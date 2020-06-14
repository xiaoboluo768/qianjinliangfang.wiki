* 控制usres表中的最大行数，如果该变量设置为0，则performance_schema不统计在users表中的连接统计信息以及status_by_user表中的状态变量信息
  * 全局变量，只读变量，整型值
    * 5.6.x版本中，5.6.5及其之前的版本默认值为10，取值范围为0\~1048576，5.6.6及其之后的版本默认值为-1，取值范围为-1\~1048576，5.6.3版本引入
    * 5.7.x版本中，5.7.5及其之前的版本默认值为100，5.7.6及其之后的版本默认值为-1

------

上一篇：[performance_schema_setup_objects_size](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_setup_objects_size) | 

下一篇：[performance_schema_consumer_global_instrumentation](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_consumer_global_instrumentation)