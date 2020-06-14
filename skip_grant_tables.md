* mysqld启动选项，非system variables，在mysqld启动时跳过加载系统字典库（包括mysql库中的权限字典表、禁止加载用户自定义函数、scheduled events，以及禁止使用install plugin语句安装插件），使用该选项启动mysqld后，任何人都可以免密码登录数据库。要在不重启mysqld的情况下重新加载系统字典库，可以使用如下方法：
  * shell命令行使用 mysqladmin reload 或 mysqladmin flush-privileges
  * 连接到mysql server中执行sql：FLUSH PRIVILEGES;
  * 注意：使用mysql_upgrade命令在更新完成之后会直接刷新系统字典库

------

上一篇：[disabled_storage_engines](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/disabled_storage_engines) | 下一篇：[secure_file_priv](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/secure_file_priv)