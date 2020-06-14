* 此变量控制在MySQL启动或重新启动时，在搜索二进制日志中的GTID期间如何迭代扫描二进制日志文件
  * 在MySQL 5.7.5版本中，该变量为simplified_binlog_gtid_recovery，在MySQL版本5.7.6中，被重命名为binlog_gtid_simple_recovery
  * 当binlog_gtid_simple_recovery = FALSE时，迭代扫描二进制日志文件的方法是：
    * 初始化gtid_executed系统变量：从最新的二进制文件倒推迭代扫描，直到匹配到二进制日志中第一个具有Previous_gtids_log_event事件且该事件中包含非空的GTID集合时停止迭代扫描。然后使用来自该二进制日志文件中的所有的Previous_gtids_log_event和Gtid_log_events事件中的GTID生成一个GTID集合(这个GTID集合同时保存在内部变量gtids_in_binlog中)，该集合被用于设置 gtid_executed系统变量的值以及更新mysql.gtid_executed表中的GTID结合。如果倒推迭代扫描的路径上的二进制日志中有大量不具备GTID的事务（匿名事务），那么这个迭代过程可能需要很长时间，例如在GTID复制转换到传统复制模式之后。注意：如果所有的binlog中都没有找到具有GTID的事务的事件，则该变量被设置为空串
    * 初始化gtid_purged系统变量：从最旧的二进制日志到最新的二进制日志顺序迭代扫描，直到匹配到二进制日志中第一个具有Previous_gtids_log_event事件且该事件中包含非空的GTID集合时或者至少有一个Gtid_log_event事件时停止迭代扫描。然后从这个二进制日志读取Previous_gtids_log_event生成GTID集合。再使用内部变量gtids_in_binlog中保存的GTID集合减去该GTID集合，把计算结果存储在内部变量gtids_in_binlog_not_purged中。 gtid_purged的值被初始化为gtid_executed的值减去gtids_in_binlog_not_purged。注意：如果所有的binlog中都没有找到具有GTID的事务的事件，则该变量被设置为空串
  * 当binlog_gtid_simple_recovery = TRUE时(这是MySQL 5.7.7及更高版本中的默认值)，mysql server仅迭代扫描最旧的和最新的二进制日志文件，而gtid_purged和gtid_executed的值仅基于这些文件中的Previous_gtids_log_event或Gtid_log_event计算。这使得在mysqld重新启动期间或清除二进制日志时，只会迭代扫描两个二进制日志文件。加快了扫描速度
  * 注意：如果启用此选项，gtid_executed和gtid_purged可能在以下情况下计算值不正确：
    * 最新的二进制日志是由MySQL 5.7.5或更早版本生成的。对于某些二进制日志开启了GTID，但最新的二进制日志又关闭了GTID
    * 在5.7.7之前的MySQL版本上使用SET GTID_PURGED语句且在执行SET GTID_PURGED时指定的需要清理的二进制日志并没有完全清除成功
    * 如果在任一情况下导致计算出不正确的GTID集合，即使后续重新启动服务器，也会保持不正确，无论该系统参数设置为何值，需要先手工清理那些可能导致计算不正确值的binlog或者更新数据库版本到5.7.7及其之后的版本
  * 全局变量，只读变量，布尔型，5.7.7之后默认值为ON

------

上一篇：[gtid_purged](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/gtid_purged) | 下一篇：[gtid_executed](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/gtid_executed)