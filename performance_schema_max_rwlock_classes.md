* 控制rwlock instruments最大载入数量
  * 全局变量，只读变量，整型值
    * 5.6.x版本中，5.6.0版本默认值为20，5.6.1~5.6.14版本默认值为30，5.6.15及其之后的版本默认值为40
    * 5.7.x版本中，5.7.2及其之前的版本默认为30，5.7.3及其之后的版本默认值为40
  * 如果某带有rwlock instruments的插件在载入时因为该变量的限制无法载入对应的instruments，则performance_schema会增加状态变量Performance_schema_rwlock_classes_lost的值

------

上一篇：[performance_schema_max_mutex_instances](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_max_mutex_instances) | 下一篇：[performance_schema_max_rwlock_instances](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_max_rwlock_instances)