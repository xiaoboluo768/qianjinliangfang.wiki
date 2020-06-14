* 在master控制半同步复制中的debug信息跟踪等级，要能使用该参数的功能，则需要主库安装并启用了半同步复制插件
  * 有如下4个等级
    * 1：general 等级，如：记录时间函数失效
    * 16：detail 等级，记录更加详细的信息
    * 32：net wait等级，记录包含有关网络等待的更多信息
    * 64：function等级，记录包含有关function进入和退出的更多信息
  * 全局变量，动态变量，默认值为32，整型值

------

上一篇：[binlog_order_commits](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/binlog_order_commits) | 下一篇：[rpl_semi_sync_master_wait_no_slave](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/rpl_semi_sync_master_wait_no_slave)