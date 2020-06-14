* 控制mysqld的关闭模式参数
  * 有0，1，2三个值
    * 0 表示慢速关闭，在mysql关闭数据库时，Innodb需要完成所有的full pruge和merge insert buffer，并且将所有的脏页刷新回磁盘，这需要一些时间，有时甚至需要几个小时来完成，如果在进行innodb升级或者降级，必须将这个参数设置为0，然后再关闭数据库，以便在升级过程更新文件格式时，所有数据文件中的数据都已完整。
    * 1 是默认的，表示不需要完成full purge和merge insert buffer操作（把这部分内容写进日志里），但是在缓冲池中的一些脏数据还是会刷新到磁盘。下次启动时再读取日志内容进行full purge和插入缓冲合并
    * 2 表示不完成full purge和merge insert buffer操作，也不将缓冲池中的数据脏页写回磁盘，而是将日志都写入日志文件，这样不会有任何的事务丢失，但是下次启动数据库时，会进行恢复操作。
  * 当正常关闭数据库时，下次的启动应该会非常“正常”，但是如果没有正常地关闭数据库，用kill关闭的，在mysql数据库运行中重启了服务器，或在关闭数据库时，将参数innodb_fast_shutdown设置为了2，或者说值为2时发生了crash，下次mysql启动时都会对innodb的表进行崩溃恢复操作。
  * 全局变量，动态变量，默认值为1，整型值
  * PS：当innodb_fast_shutdown设置为大于1时，在关闭MySQL会导致无法导出ib_buffer_pool文件，即使参数innodb_buffer_pool_dump_at_shutdown的默认值为ON也不行，这个时候要导出ib_buffer_pool文件，要么使用set global innodb_buffer_pool_dump_now=ON手动触发导出，要么set global innodb_fast_shutdown=1或者0，再关闭MySQL，否则无法自动导出ib_buffer_pool这个文件，在下次启动时会导致加载这个文件报错：[ERROR] InnoDB: Cannot open '/data/mysqldata3306241/innodb_ts/ib_buffer_pool' for reading: No such file or directory

------

上一篇：[innodb_data_file_path](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_data_file_path) | 下一篇：[innodb_flush_log_at_trx_commit](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_flush_log_at_trx_commit)