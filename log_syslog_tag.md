* 指定要添加到服务器标识符的标记，该标记用于将mysql的错误日志输出到系统日志中， 除非启用了log_syslog系统变量，否则指定此变量的值无效
  * 默认情况下，服务器标识符是没有标签的mysqld。 如果指定了tag_val值，则使用中杠连接字符将指定的值附加到服务器标识符mysqld上，从而产生一个新的标识符为mysqld-tag_val
  * 在Windows上，已经存在的标记不能使用，且必须使用具有管理员权限的帐户运行服务器，以便有权限允许把标签字符串创建到注册表项中。如果标签已经存在，则不需要提升权限来修改注册表
  * 全局变量，动态变量，string类型，默认值为空串，空串时当log_syslog系统变量设置为ON时，写入系统日志中的mysql标签就是mysqld，该变量在5.7.5版本引入

------

上一篇：[general_log](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/general_log) | 下一篇：[log_error](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/log_error)