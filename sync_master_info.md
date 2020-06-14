* 设置IO线程读取了主库的多少个binlog events之后把IO线程信息保存到磁盘中，该变量依赖于master_info_repository的设置，对应关系如下
  * 当master_info_repository=FILE时，如果sync_master_info大于0，则表示IO线程往relay log中写了多少个events之后，就把IO线程的信息刷新到磁盘文件master.info中，如果等于0，则交由操作系统控制何时刷新到磁盘文件master.info中
  * 当master_info_repository=TABLE时，如果sync_master_info大于0，则表示IO线程往relay log中写了多少个events之后，就把IO线程的信息刷新到slave_master_info表中，如果等于0，则表示永不刷新slave_master_info表。
  * 全局变量，动态变量，默认值为10000，整型值，如果relay_log_recovery参数没有开启的话，则建议设置为1来保证IO线程信息能实时存盘，以保证主从复制的正常运行。

------

上一篇：[master_info_repository](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/master_info_repository) | 下一篇：[relay_log_info_repository](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/relay_log_info_repository)