* 设置是否把IO线程的对应的master status和master connection信息保存在master.info文件中，或者保存在mysql.slave_master_info表中(该表为innodb表，innodb表在mysql崩溃恢复的过程中可以尽量保证不丢失数据)，该参数有TABLE和FILE两个值，详细信息如下
  * FILE：把IO线程对应的master status（IO线程读取主库的binlog位置）和master connection（IO线程连接主库的帐号和密码，连接主库的超时时间，重试连接次数等）信息保存在master.info文件中
  * TABLE：把IO线程对应的master status（IO线程读取主库的binlog位置）和master connection（IO线程连接主库的帐号和密码）信息保存在mysql.slave_master_info表中
  * 全局变量，动态变量，默认值为FILE，string类型

------

上一篇：[innodb_tmpdir](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_tmpdir) | 下一篇：[sync_master_info](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/sync_master_info)