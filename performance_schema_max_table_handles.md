* 控制能够被instruments监控的最大打开表handles数量，该参数同时控制表table_handles中的记录数，当打开表数量超过这个参数的值时，table instruments instance不能被创建，超出部分将不能够被监控，此时performance_schema会增加状态变量Performance_schema_table_handles_lost的值
  * 全局变量，只读变量，整型值
    * 5.6.x版本中，5.6.5及其之前的版本默认为100000，5.6.6及其之后的版本默认值为-1，自动计算值会覆盖默认值-1
    * 5.7.x版本中，默认值为-1

------

上一篇：[performance_schema_max_sql_text_length](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_max_sql_text_length) | 下一篇：[performance_schema_max_table_instances](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_max_table_instances)