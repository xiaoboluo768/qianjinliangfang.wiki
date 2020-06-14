* 定义从历史列表中一次批量清除的undo log日志页数
  * 在多线程清理配置中，协调器清除线程将innodb_purge_batch_size的值除以innodb_purge_threads定义的线程数，并将innodb_purge_batch_size系统参数配置数量的页面分配给每个清除线程。innodb_purge_batch_size系统参数还适用于对自动回收undo log表空间时的undo log页面清理阶段
  * innodb_purge_batch_size系统参数用于与innodb_purge_threads系统参数相结合以进行高级性能调优。对于大多数MySQL用户不需要更改innodb_purge_batch_size的默认值
  * 全局变量，动态变量，整型值，取值范围1~5000，默认值为5.6.2及其之前的5.6.x版本中为20，在5.6.3及其之后的版本中默认值为300

------

上一篇：[innodb_change_buffering](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_change_buffering) | 下一篇：[innodb_max_purge_lag](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_max_purge_lag)