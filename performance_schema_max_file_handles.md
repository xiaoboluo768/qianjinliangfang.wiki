* 控制能够被instruments监控的最大file handles数量
  * 该变量的值允许大于系统变量open_files_limit的值，open_files_limit控制的是最大打开文件句柄数，而performance_schema_max_file_handles变量控制的是允许被监控的最大文件句柄数
  * 在监控file handles的时候，如果因为该变量的限制而无法创建file handles instruments instance，则performance_schema会增加状态变量Performance_schema_file_handles_lost的值
  * 全局变量，只读变量，整型值，默认值为32768

------

上一篇：[performance_schema_max_cond_instances](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_max_cond_instances) | 下一篇：[performance_schema_max_file_instances](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_max_file_instances)