* 启用或禁用标准InnoDB monitor的周期性输出。 与innodb_status_output_locks组合使用以启用或禁用InnoDB Lock Monitor的周期性输出。
  * 对应着创建innodb_monitor表的功能，该功能已经不建议使用，在5.7.x版本中已废弃。
  * 开启与关闭该参数需要有process权限。
  * 全局，动态变量，布尔型，默认值为OFF，5.6.16版本引入
  * 注意：生产环境不建议一直打开，否则错误日志将变得越来越大。建议只在需要排查相关问题的时候动态打开，问题排查之后关闭。

------

上一篇：[innodb_support_xa](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_support_xa) | 下一篇：[innodb_status_output_locks](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_status_output_locks)