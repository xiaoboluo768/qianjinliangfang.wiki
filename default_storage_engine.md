* 设置默认存储引擎。 此变量仅为永久表（base table）设置存储引擎。 要设置临时表的存储引擎，请设置default_tmp_storage_engine系统变量。
  * 要查看哪些存储引擎可用，请使用SHOW ENGINES语句或查询INFORMATION_SCHEMA ENGINES表
  * default_storage_engine配置参数优先于storage_engine使用，storage_engine配置参数已被弃用，并在MySQL 5.7.5中被删除
  * 全局，会话，动态变量，枚举类型，默认值为innodb，有效值：使用 SHOW ENGINES语句或查询INFORMATION_SCHEMA ENGINES表的结果集

------

上一篇：[old_passwords](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/old_passwords) | 下一篇：[explicit_defaults_for_timestamp](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/explicit_defaults_for_timestamp)