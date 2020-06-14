* 定义InnoDB表和用户显式创建的临时表的默认行格式。 默认设置为DYNAMIC。 其他有效值为：COMPACT和REDUNDANT。 默认行格式不支持不支持COMPRESSED，因为在系统表空间中不支持使用COMPRESSED行格式
  * 当建表时没有显式指定ROW_FORMAT选项或使用ROW_FORMAT = DEFAULT时，新创建的表使用innodb_default_row_format定义的行格式
  * 当已经存在的表中没有使用ROW_FORMAT选项或使用ROW_FORMAT = DEFAULT时，任何重建表的操作也会将表的行格式更改为innodb_default_row_format定义的格式
  * 服务器内部创建的用于处理查询的内部InnoDB临时表使用DYNAMIC行格式，忽略innodb_default_row_format配置参数设置的值
  * 全局变量，动态变量，枚举类型，默认值为DYNAMIC，有效值有：DYNAMIC、COMPACT和REDUNDANT。5.7.9版本引入。

------

上一篇：[innodb_max_purge_lag](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_max_purge_lag) | 下一篇：[innodb_read_only](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_read_only)