* 是否启用强制GTID一致性
  * 设置为true时，服务器通过只执行可以以事务安全方式记录的那些语句来强制执行GTID一致性。在使用--gtid-mode=ON时，您需要把该参数一并设置为ON，以便测试系统是否已准备好使用GTID。
  * 由于只有当enforce_gtid_consistency为true时才会记录事务安全语句，因此，使用GTID复制时不支持以下操作：
    * 不支持CREATE TABLE ... SELECT语句
    * 不支持在事务内使用CREATE TEMPORARY TABLE语句(5.7开始支持临时表)
    * 不支持在一个事务或语句内同时更新事务表和非事务表的语句
  * 全局变量，只读变量，默认值为OFF，布尔型值（5.7.6版本开始可以动态修改）

------

上一篇：[gtid_mode](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/gtid_mode) | 下一篇：[binlog_format](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/binlog_format)