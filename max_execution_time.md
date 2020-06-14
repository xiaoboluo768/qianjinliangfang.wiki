* 控制SELECT语句的执行超时（单位为毫秒）。 如果值为0，则表示不启用超时
  * max_execution_time适用如下： 用于控制会话中执行的SELECT语句的执行超时时间，但不包括MAX_EXECUTION_TIME（N）优化器提示语句，或者当该系统参数设置为0时，该参数失效，表示不控制SELECT超时
  * max_execution_time适用于只读SELECT语句。存储过程或函数中的SELECT语句会忽略max_execution_time系统参数的值，即存储过程或函数中的SELECT不受该参数的影响
  * 全局，会话，动态变量，整型值，默认值为0，5.7.8版本引入

------

上一篇：[secure_file_priv](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/secure_file_priv) | 下一篇：[slave_exec_mode](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/slave_exec_mode)