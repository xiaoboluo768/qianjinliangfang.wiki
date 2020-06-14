* 设置是否把SQL线程对应的master status以及从库relay log 位置保存在relay-log.info文件中，或者保存在mysql.slave_relay_log_info表中(该表为innodb表，innodb表在mysql崩溃恢复的过程中可以尽量保证不丢失数据)，该参数有TABLE和FILE两个值，详细信息如下
  * FILE：把SQL线程对应的master status（SQL当前重放的relay log对应主库binlog的位置）和从库relay log位置保存在relay-log.info文件中（relay-log.info文件名可由relay_log_info_file参数设置）
  * TABLE：把SQL线程对应的master status（SQL当前重放的relay log对应主库binlog的位置）和从库relay log位置保存在mysql.slave_relay_log_info表中
  * 全局变量，动态变量，默认值为FILE，string类型

------

上一篇：[sync_master_info](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/sync_master_info) | 下一篇：[sync_relay_log_info](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/sync_relay_log_info)