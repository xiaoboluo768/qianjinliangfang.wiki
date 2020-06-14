* 启用或禁用InnoDB Lock Monitor。 启用后，InnoDB Lock Monitor将在SHOW ENGINE INNODB STATUS输出中打印有关lock的其他信息，并将定期输出打印到MySQL错误日志中。 InnoDB Lock Monitor的定期输出将合并到标准InnoDB Monitor中输出作为其中的一部分打印出来。 因此，必须启用标准InnoDB Monitor才能使InnoDB Lock Monitor定期向MySQL错误日志打印数据
  * 该功能对应着创建innodb_lock_monitor表的功能，该功能已经不建议使用，在5.7.x版本中已废弃。
  * 全局，动态变量，布尔型，默认值为OFF，5.6.16版本引入
  * 注意：生产环境不建议一直打开，否则错误日志将变得越来越大。建议只在需要排查锁问题的时候动态打开，问题排查之后关闭。

------

上一篇：[innodb_status_output](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_status_output) | 下一篇：[innodb_table_locks](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_table_locks)