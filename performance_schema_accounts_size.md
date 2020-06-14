* 控制accounts表中数据行数，如果为0，则performance_schema不维护status_by_account、accounts表，即也就无法从这两张表中查询到统计信息
  * 全局变量，只读变量，整型值，单位为行，为-1时表示自动计算，5.6.3，5.7.3版本引入
    * 5.7.x版本中，默认值为-1，取值范围-1~1048576
    * 5.6.x及其之前的版本中，5.6.5及其之前，默认值为10，取值范围为0\~1048576。5.6.6及其之后，默认值为-1，取值范围-1\~1048576
  * status_by_account表是5.7中新增的，5.6及其之前的版本无此表

------

上一篇：[max_digest_length](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/max_digest_length) | 下一篇：[performance_schema_events_stages_history_long_size](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_events_stages_history_long_size)