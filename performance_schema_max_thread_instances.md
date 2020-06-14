* 控制在监控thread对象时，创建的thread instruments instance的数量，即代表performance_schema能够监控的thread对象数量，同时控制着threads表中的数据行数
  * 全局变量，只读变量，整型值
    * 5.6.x版本中，5.6.5及其之前的版本默认为1000，5.6.6及其之后的版本默认值为-1，自动计算值会覆盖默认值-1
    * 5.7.x版本中，默认值为-1
  * 该变量自动计算是根据系统变量max_connections来计算的
  * 如果在监控thread对象时，发现因为该变量的限制无法创建thread instruments instance时，则performance_schema会增加状态变量Performance_schema_thread_instances_lost的值
  * variables_by_thread表和status_by_thread表中包含的系统变量和状态变量仅仅只是关于前台线程的，这两个表是5.7.x版本中新增的

------

上一篇：[performance_schema_max_table_instances](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_max_table_instances) | 

下一篇：[performance_schema_session_connect_attrs_size](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_session_connect_attrs_size)