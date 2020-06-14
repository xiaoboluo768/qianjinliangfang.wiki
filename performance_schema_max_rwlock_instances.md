* 控制在监控rwlock对象时，创建的rwlock instruments instance的数量，即代表performance_schema能够监控的rwlock对象数量
  * 全局变量，只读变量，整型值
    * 5.6.x版本中，5.6.5及其之前的版本默认为1000，5.6.6及其之后的版本默认值为-1，自动计算值会覆盖默认值-1
    * 5.7.x版本中，默认值为-1
  * 如果在监控rwlock对象时，发现因为该变量的限制无法创建rwlock instruments instance时，则performance_schema会增加状态变量Performance_schema_rwlock_instances_lost的值

------

上一篇：[performance_schema_max_rwlock_classes](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_max_rwlock_classes) | 下一篇：[performance_schema_max_socket_instances](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_max_socket_instances)