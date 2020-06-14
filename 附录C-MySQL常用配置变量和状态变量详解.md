## 附录C MySQL常用配置变量和状态变量详解
* 本文档主要基于mysql 5.6.35和5.7.17版本编写，但在编写后期也加入了一些新版本特性相关的额参数：例如，MySQL 5.7.22以及8.0.x版本中的并行复制优化参数
* 以下配置参数在整理的过程中，融合了5.6.35版本和5.7.17版本（即，同一个参数，多个版本之间如果有差异的，则整合到了一起）

### 1、MySQL关键配置参数
#### 1.1. 基本设置
##### [1.1.1. transaction_isolation](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/transaction_isolation)
##### [1.1.2. max_allowed_packet](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/max_allowed_packet)
##### [1.1.3. max_length_for_sort_data](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/max_length_for_sort_data)
##### [1.1.4. optimizer_switch](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/optimizer_switch)
##### [1.1.5. memlock](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/memlock)
##### [1.1.6. default_password_lifetime=0](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/default_password_lifetime)
##### [1.1.7. old_passwords=0](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/old_passwords)
##### 1.1.8. group_concat_max_len=1024
* 用于控制group_concat()函数能够连接的最大结果集字节长度
  * 全局，会话，动态变量，整型值，默认值为1024字节，64位平台取值范围为：4~18446744073709551615字节

##### 1.1.9. default_storage_engine=innodb
* 设置默认存储引擎。 此变量仅为永久表（base table）设置存储引擎。 要设置临时表的存储引擎，请设置default_tmp_storage_engine系统变量。
  * 要查看哪些存储引擎可用，请使用SHOW ENGINES语句或查询INFORMATION_SCHEMA ENGINES表
  * default_storage_engine配置参数优先于storage_engine使用，storage_engine配置参数已被弃用，并在MySQL 5.7.5中被删除
  * 全局，会话，动态变量，枚举类型，默认值为innodb，有效值：使用 SHOW ENGINES语句或查询INFORMATION_SCHEMA ENGINES表的结果集

##### 1.1.10. default_tmp_storage_engine=innodb
* 设置使用create temporary语句显式创建的临时表设置默认存储引擎。
  * 全局，会话，动态变量，枚举类型，默认值为innodb，有效值：使用 SHOW ENGINES语句或查询INFORMATION_SCHEMA ENGINES表的结果集，该变量在5.6.3版本中引入

##### 1.1.11. internal_tmp_disk_storage_engine=innodb
* 设置内部临时表使用的默认存储引擎，如：Using filesort，Using temporary等需要使用到磁盘临时表的场景时，内部创建的内部临时表的默认存储引擎。
  * 全局变量，会话变量，枚举类型，有效值为MYISAM和INNODB，5.7.5引入，默认值在5.7.5中为myisam，在5.7.6及其之后的版本中为innodb。
  * 注意：在internal_tmp_disk_storage_engine = INNODB下，如果内部临时表生成超过InnoDB行或列限制的查询结果集将返回Row size too large 或 Too many columns errors。 此时解决方法是将internal_tmp_disk_storage_engine设置为MYISAM。

##### [1.1.12. explicit_defaults_for_timestamp=ON](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/explicit_defaults_for_timestamp)
##### 1.1.13. unique_checks=ON
* 控制是否检查唯一约束的开关
  * 全局，会话，动态变量，布尔型，默认值为1。如果设置为1，则存储引擎会对辅助索引执行唯一约束检查，发现重复值会报错拒绝插入，但是，如果设置为0，则存储引擎不会对辅助索引执行唯一约束检查，但仍然会在存储引擎层检查，如果发现重复值，仍然会报错拒绝插入，但设置为0时可能对大表插入有加速作用

##### 1.1.14. time_zone=SYSTEM
* 用于指定客户端当前时区，在客户端连接初始化时，对客户端使用这个变量设置的时区，默认值为SYSTEM，代表使用system_time_zone系统变量设置的时区值。也可以使用--default-time-zone启动选项在服务器启动时显式指定该值。
  * 全局，会话，动态变量，string类型，默认值为SYSTEM，代表使用system_time_zone系统变量设置的时区值。

##### 1.1.15. sync_frm=ON
* 控制是否在创建非临时表时，同时把.frm文件落盘，这可能比较慢，但是在意外崩溃时更安全
  * 全局变量，动态变量，布尔值，默认值为true。
  * 该变量从5.7.6开始不建议使用，在8.0版本中已经废弃，默认内部开启，因为关闭这个参数被认为不安全

##### 1.1.16. super_read_only=OFF
* 控制是否开启super权限帐号只读。如果启用了read_only系统变量，则服务器仅允许具有SUPER权限的用户进行更新。 如果还同时启用了super_read_only系统变量，则服务器同时禁止具有SUPER的用户更新。在主库上对super_read_only的更改不会复制到从库上。主备各自设置该变量不会相互影响。
  * 全局变量，动态变量，布尔型，默认值为OFF，5.7.8版本引入，要注意：该变量设置为ON时，会同时强制把read_only变量也设置为ON，当read_only变量设置为OFF时，也会同时强制把该变量设置为OFF

##### [1.1.17. sql_safe_updates=OFF](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/sql_safe_updates)
##### 1.1.18. datadir=/data/mysql/data/
* 设置数据文件存放路径。如果log_bin、relay_log、error_log、general_log、slow_query_log、innodb_log_group_home_dir、innodb_data_home_dir等路径参数没有设置路径值时，默认会把这些参数对应的磁盘文件存放在datadir目录下
  * 全局变量，只读变量，directory name类型，无默认值，但如果是二进制包安装，在mysql.server文件中的默认datadir=/usr/local/mysql/data，如果是编译安装或者rpm包安装，在mysql.server文件中的默认datadir=/var/lib/mysql。且rpm包的mysql.server中在启动时还会判断datadir是否存在，如果不存在还会创建一个datadir并进行mysqld的初始化操作，所以你会发现rpm包安装的mysql只需要rpm安装一下，然后直接service mysqld start就可以使用了。

##### 1.1.19. collation_server=utf8_bin
* 设置server的默认校对规则（排序规则），该变量的值会被collation_database参数继承。如果创建表时没有单独设置校对规则，那么表也会继承，如果定义字段时没有单独指定校对规则，则字段也会继承。
  * 全局，会话，动态变量，string类型，默认值为latin1_swedish_ci，有效值：通过select * from information_schema.collations;语句查询的结果集的COLLATION_NAME字段，其中IS_DEFAULT字段标识了是否是对应的CHARACTER_SET_NAME列列出的字符集的默认校对规则。
  * 注意：5.7.x的版本不再支持collation启动选项，使用collation_server在配置文件中代替该启动选项。另外，如果character_set_server使用了非默认的字符集，则不指定校对规则时，会使用对应字符集的默认校对规则。

##### 1.1.20. character_set_server=utf8
* 设置server的默认字符集，该变量的值会被character_set_client、character_set_connection、character_set_database、character_set_results、character_set_system参数继承。如果创建表时没有单独设置字符集，那么表也会继承，如果定义字段时没有单独指定字符集，则字段也会继承
  * 全局，会话，动态变量，string类型，默认值为latin1，有效值：通过select * from information_schema.collations;语句查询结果集的CHARACTER_SET_NAME字段

##### 1.1.21. basedir=/usr/local/mysql
* 指定mysql的程序安装路径，其中mysql相关的所有脚本中调用mysql的程序都默认使用该路径。
  * 全局变量，只读变量，directory name类型，默认值通常为：/usr/local/mysql

##### 1.1.22. autocommit=1
* 控制是否开启自动提交模式。 如果设置为1，对表的所有更改将立即提交。 如果设置为0，则必须显式使用COMMIT提交事务或ROLLBACK回滚事务。 如果autocommit在session级别从0更改为1时（无论是在事务内还是在事务外，只要该值从0变为1，就会隐式提交当前会话中的所有事务），MySQL将对会话级别活跃的事务隐式执行COMMIT操作，默认情况下，客户端连接server是自动提交的。要使客户端以默认值0开始，请使用--autocommit = 0选项启动server来禁止全局自动提交值。 或者在启动server前在my.cnf中的[mysqld]标签下添加autocommit=0配置参数。
  * 全局，会话，动态参数，布尔型，默认值为ON

##### [1.1.23. auto_increment_increment=2](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/auto_increment_increment)

##### 1.1.24. auto_increment_offset=2
* 设置自增的偏移量（起始值），常常与auto_increment_increment变量一起用于在主主复制环境中避开双写时的主键冲突。
  * 全局，会话，动态变量，整型值，取值范围1~65535，如果设置该变量值为小于等于0时，默认使用1代替，如果设置为大于65535的值时，使用65535代替
  * 注意：auto_increment_offset的值不能大于步长auto_increment_increment的值，如果设置大于auto_increment_increment的值，则在实际影响自增插入值时会被自动忽略auto_increment_offset的设置，而使用默认值1

##### 1.1.25. sql_mode=''
##### 1.1.26. read_only=OFF
##### 1.1.27. pid_file=/data/mysql/data/localhost.localdomain.pid
##### 1.1.28. port=3306
##### 1.1.29. max_user_connections=0
##### 1.1.30. max_sort_length=1024
##### 1.1.31. lower_case_table_names=ON
##### 1.1.32. foreign_key_checks=ON
##### 1.1.33. local_infile=ON
##### 1.1.34. disabled_storage_engines=''
##### 1.1.35. skip_show_database=OFF
##### 1.1.36. skip_grant_tables
##### 1.1.37. system_time_zone=CST
##### 1.1.38. secure_file_priv=null
##### 1.1.39. log_timestamps=SYSTEM
##### 1.1.40. max_execution_time=0
##### 1.1.41. slave_exec_mode=STRICT
##### 1.1.42. offline_mode=OFF
##### 1.1.43. show_compatibility_56=OFF
##### 1.1.44. tx_read_only=OFF
##### 1.1.45. sql_slave_skip_counter=0
##### 1.1.46. old_alter_table=0
##### 1.1.47. max_prepared_stmt_count=16382
##### 1.1.48. key_buffer_size=8M
##### 1.1.49. plugin-load='xx.so'
##### 1.1.50. metadata_locks_hash_instances=64
##### 1.1.51. slave_max_allowed_packet=1G
##### 1.1.52. default_authentication_plugin=mysql_native_password
##### 1.1.53. tmpdir=/home/mysql/data/mysqldata1/tmpdir
##### 1.1.54. max_allowed_packet=1G

#### 1.2. 连接设置
##### 1.2.1. interactive_timeout = 1800
##### 1.2.2. wait_timeout = 1800
##### 1.2.3. lock_wait_timeout = 1800
##### 1.2.4. skip_name_resolve = 1
##### 1.2.5. max_connections = 512
##### 1.2.6. max_connect_errors = 1000000
##### 1.2.7. net_write_timeout=60
##### 1.2.8. net_retry_count=10
##### 1.2.9. net_read_timeout=30
##### 1.2.10. net_buffer_length=65535
##### 1.2.11. skip_networking=OFF

#### 1.3. 表缓存性能设置
##### 1.3.1. table_open_cache = 4096
##### 1.3.2. table_definition_cache = 4096
##### 1.3.3. table_open_cache_instances = 32

#### 1.4. session相关的内存设置
##### 1.4.1. read_buffer_size = 16M
##### 1.4.2. read_rnd_buffer_size = 32M
##### 1.4.3. sort_buffer_size = 32M
##### 1.4.4. tmp_table_size = 64M
##### 1.4.5. max_heap_table_size=64M
##### 1.4.6. join_buffer_size = 32M
##### 1.4.7. thread_cache_size = 64

#### 1.5. 日志设置
##### 1.5.1. slow_query_log = 1
##### 1.5.2. log_queries_not_using_indexes = 1
##### 1.5.3. log_slow_admin_statements = 1
##### 1.5.4. log_slow_slave_statements = 1
##### 1.5.5. expire_logs_days = 90
##### 1.5.6. long_query_time = 2
##### 1.5.7. binlog_rows_query_log_events = 1
##### 1.5.8. log_slave_updates = 1
##### 1.5.9. general_log=0
##### 1.5.10. log_bin=mysql-bin
##### 1.5.11. sql_log_bin=ON
##### 1.5.12. log_bin_index=/data/mysql/data/mysql-bin.index
##### 1.5.13. log_syslog_tag=
##### 1.5.14. log_syslog=OFF
##### 1.5.15. log_syslog_include_pid=ON
##### 1.5.15. log_error=/data/mysql/data/error.log
##### 1.5.16. log_error_verbosity=3
##### 1.5.17. log_warnings=
##### 1.5.18. log_output=FILE
##### 1.5.19. min_examined_row_limit=0
##### 1.5.20. log_short_format=1
##### 1.5.21. log_throttle_queries_not_using_indexes=0
##### 1.5.22. transaction_write_set_extraction=XXHASH64
##### 1.5.23. binlog_transaction_dependency_tracking=COMMIT_ORDER
##### 1.5.24. binlog_transaction_dependency_history_size=25000

#### 1.6. innodb引擎设置
##### 1.6.1. innodb_buffer_pool_size = 160G
##### 1.6.2. innodb_buffer_pool_instances = 16
##### 1.6.3. innodb_buffer_pool_dump_at_shutdown = 1
##### 1.6.4. innodb_buffer_pool_load_at_startup = 1
##### 1.6.5. innodb_io_capacity = 10000
##### 1.6.6. innodb_flush_method = O_DIRECT
##### 1.6.7. innodb_file_format = Barracuda
##### 1.6.8. innodb_flush_neighbors = 0
##### 1.6.9. innodb_log_file_size = 17179869184
##### 1.6.10. innodb_log_files_in_group = 2
##### 1.6.11. innodb_purge_threads = 4
##### 1.6.12. innodb_thread_concurrency = 64
##### 1.6.13. innodb_write_io_threads = 16
##### 1.6.14. innodb_read_io_threads = 16
##### 1.6.15. innodb_file_per_table = 1
##### 1.6.16. innodb_autoinc_lock_mode = 2
##### 1.6.17. innodb_open_files=4096
##### 1.6.18. innodb_adaptive_hash_index=ON
##### 1.6.19. innodb_data_file_path=ibdata1:20M:autoextend
##### 1.6.20. innodb_log_group_home_dir=.
##### 1.6.21. innodb_doublewrite=ON
##### 1.6.22. innodb_fast_shutdown=1
##### 1.6.23. innodb_flush_log_at_trx_commit=1
##### 1.6.24. innodb_force_recovery=0
##### 1.6.25. innodb_lock_wait_timeout=50
##### 1.6.26. innodb_locks_unsafe_for_binlog=OFF
##### 1.6.27. innodb_max_dirty_pages_pct=50
##### 1.6.28. innodb_max_dirty_pages_pct_lwm=0
##### 1.6.29. innodb_rollback_on_timeout=ON
##### 1.6.30. innodb_sort_buffer_size=1048576
##### 1.6.31. innodb_support_xa=ON
##### 1.6.32. innodb_buffer_pool_dump_now=OFF
##### 1.6.33. innodb_buffer_pool_dump_pct=25
##### 1.6.34. innodb_buffer_pool_filename=ib_buffer_pool
##### 1.6.35. innodb_buffer_pool_load_at_startup=ON
##### 1.6.36. innodb_buffer_pool_load_now=OFF
##### 1.6.37. innodb_buffer_pool_load_abort=OFF
##### 1.6.38. innodb_print_all_deadlocks=OFF
##### 1.6.39. innodb_status_output=OFF
##### 1.6.40. innodb_status_output_locks=OFF
##### 1.6.41. innodb_table_locks=ON
##### 1.6.42. innodb_strict_mode=ON
##### 1.6.43. innodb_undo_log_truncate=OFF
##### 1.6.44. innodb_undo_directory=./
##### 1.6.45. innodb_undo_logs=128
##### 1.6.46. innodb_undo_tablespaces=0
##### 1.6.47. innodb_stats_method=nulls_equal
##### 1.6.48. innodb_stats_auto_recalc=ON
##### 1.6.49. innodb_stats_include_delete_marked=OFF
##### 1.6.50. innodb_stats_on_metadata=OFF
##### 1.6.51. innodb_stats_persistent=ON
##### 1.6.52. innodb_stats_persistent_sample_pages=20
##### 1.6.53. innodb_stats_transient_sample_pages=8
##### 1.6.54. innodb_page_size=16384
##### 1.6.55. innodb_page_cleaners=1
##### 1.6.56. innodb_deadlock_detect=ON
##### 1.6.57. innodb_change_buffering=all
##### 1.6.58. innodb_max_undo_log_size=1073741824
##### 1.6.59. innodb_purge_rseg_truncate_frequency=128
##### 1.6.60. innodb_purge_batch_size=300
##### 1.6.61. innodb_max_purge_lag=0
##### 1.6.62. innodb_max_purge_lag_delay=0
##### 1.6.63. innodb_default_row_format=dynamic
##### 1.6.64. innodb_flush_sync=ON
##### 1.6.65. innodb_numa_interleave=ON
##### 1.6.66. innodb_read_only=OFF
##### 1.6.67. innodb_online_alter_log_max_size=134217728
##### 1.6.68. innodb_tmpdir='/path/'
##### 1.6.69. innodb_change_buffer_max_size=25
##### 1.6.70. innodb_log_buffer_size=128M

#### 1.7. 复制设置
##### 1.7.1. master_info_repository = TABLE
##### 1.7.2. sync_master_info=10000
##### 1.7.3. sync_relay_log=10000
##### 1.7.4. relay_log_info_repository = TABLE
##### 1.7.5. sync_relay_log_info=10000
##### 1.7.6. relay_log_recovery = 1
##### 1.7.7. sync_binlog = 1
##### 1.7.8. gtid_mode = on
##### 1.7.9. enforce_gtid_consistency = 1
##### 1.7.10. binlog_format = ROW
##### 1.7.11. max_binlog_size=512M
##### 1.7.12. slave_parallel_workers=0
##### 1.7.13. binlog_row_image=minimal
##### 1.7.14. max_binlog_cache_size=4G
##### 1.7.15. binlog_cache_size=32K
##### 1.7.16. binlog_stmt_cache_size=32K
##### 1.7.17. max_binlog_stmt_cache_size=4G
##### 1.7.18. slave_parallel_type=LOGICAL_CLOCK
##### 1.7.19. slave_rows_search_algorithms='INDEX_SCAN,HASH_SCAN'
##### 1.7.20. binlog-row-event-max-size=N
##### 1.7.21. binlog_group_commit_sync_delay=0
##### 1.7.22. binlog_group_commit_sync_no_delay_count=0
##### 1.7.23. slave_preserve_commit_order=0
##### 1.7.24. log_bin_trust_function_creators=1
##### 1.7.25. log_bin_use_v1_row_events=0
##### 1.7.26. binlog_checksum=CRC32
##### 1.7.27. master_verify_checksum=OFF
##### 1.7.28. binlog_error_action=IGNORE_ERROR
##### 1.7.29. slave_net_timeout=60
##### 1.7.30. server_id=N
##### 1.7.31. relay_log_purge=ON
##### 1.7.32. relay_log_index=/data/mysql/data/localhost-relay-bin.index
##### 1.7.33. relay_log=relay_log
##### 1.7.34. relay_log_basename=/data/mysql/data/localhost-relay-bin
##### 1.7.35. gtid_next=AUTOMATIC
##### 1.7.36. slave_load_tmpdir=/home/mysql/data/mysqldata1/tmpdir
##### 1.7.37. gtid_purged='af9c79b8-fb3f-11e5-93df-000c295e08a0:1-11978'
##### 1.7.38. binlog_gtid_simple_recovery=ON
##### 1.7.39. gtid_executed='799ef59c-4126-11e7-83ce-00163e407cfb:1-122471'
##### 1.7.40. gtid_executed_compression_period=1000
##### 1.7.41. gtid_owned=''
##### 1.7.42. binlog_order_commits=ON

#### 1.8. 半同步复制设置
##### 1.8.1. rpl_semi_sync_master=semisync_master.so
##### 1.8.2. rpl_semi_sync_master_enabled = 1
##### 1.8.3. rpl_semi_sync_master_timeout = 3000
##### 1.8.4. rpl_semi_sync_master_trace_level=32
##### 1.8.5. rpl_semi_sync_master_wait_no_slave=ON
##### 1.8.6. rpl_semi_sync_slave=semisync_slave.so
##### 1.8.7. rpl_semi_sync_slave_enabled = 1
##### 1.8.8. rpl_semi_sync_slave_trace_level=32
##### 1.8.9. rpl_semi_sync_master_wait_for_slave_count=1
##### 1.8.10. rpl_semi_sync_master_wait_point=AFTER_SYNC

#### 1.9. performance_schema设置
##### 1.9.1. performance_schema=OFF
##### 1.9.2. max_digest_length=1024
##### 1.9.3. performance_schema_max_digest_length=1024
##### 1.9.4. performance_schema_accounts_size=-1
##### 1.9.5. performance_schema_digests_size=10000
##### 1.9.6. performance_schema_events_stages_history_long_size=10000
##### 1.9.7. performance_schema_events_stages_history_size=10
##### 1.9.8. performance_schema_events_statements_history_long_size=10000
##### 1.9.9. performance_schema_events_statements_history_size=10
##### 1.9.10. performance_schema_events_transactions_history_long_size=10000
##### 1.9.11. performance_schema_events_transactions_history_size=10
##### 1.9.12. performance_schema_events_waits_history_long_size=10000
##### 1.9.13. performance_schema_events_waits_history_size=10
##### 1.9.14. performance_schema_hosts_size=-1
##### 1.9.15. performance_schema_max_cond_classes=80
##### 1.9.16. performance_schema_max_cond_instances=-1
##### 1.9.17. performance_schema_max_file_classes=80
##### 1.9.18. performance_schema_max_file_handles=32768
##### 1.9.19. performance_schema_max_file_instances=-1
##### 1.9.20. performance_schema_max_index_stat=-1
##### 1.9.21. performance_schema_max_memory_classes=320
##### 1.9.22. performance_schema_max_metadata_locks=-1
##### 1.9.23. performance_schema_max_mutex_classes=210
##### 1.9.24. performance_schema_max_mutex_instances=-1
##### 1.9.25. performance_schema_max_prepared_statements_instances=-1
##### 1.9.26. performance_schema_max_program_instances=-1
##### 1.9.27. performance_schema_max_rwlock_classes=40
##### 1.9.28. performance_schema_max_rwlock_instances=-1
##### 1.9.29. performance_schema_max_socket_classes=10
##### 1.9.30. performance_schema_max_socket_instances=-1
##### 1.9.31. performance_schema_max_sql_text_length=1024
##### 1.9.32. performance_schema_max_stage_classes=150
##### 1.9.33. performance_schema_max_statement_classes=193
##### 1.9.34. performance_schema_max_statement_stack=10
##### 1.9.35. performance_schema_max_table_handles=-1
##### 1.9.36. performance_schema_max_table_instances=-1
##### 1.9.37. performance_schema_max_table_lock_stat=-1
##### 1.9.38. performance_schema_max_thread_classes=50
##### 1.9.39. performance_schema_max_thread_instances=-1
##### 1.9.40. performance_schema_session_connect_attrs_size=512
##### 1.9.41. performance_schema_setup_actors_size=-1
##### 1.9.42. performance_schema_setup_objects_size=-1
##### 1.9.43. performance_schema_users_size=-1
##### 1.9.44. performance_schema_consumer_events_stages_current=FALSE
##### 1.9.45. performance_schema_consumer_events_stages_history=FALSE
##### 1.9.46. performance_schema_consumer_events_stages_history_long=FALSE
##### 1.9.47. performance_schema_consumer_events_statements_current=TRUE
##### 1.9.48. performance_schema_consumer_events_statements_history=TRUE
##### 1.9.49. performance_schema_consumer_events_statements_history_long=FALSE
##### 1.9.50. performance_schema_consumer_events_transactions_current=FALSE
##### 1.9.51. performance_schema_consumer_events_transactions_history=FALSE
##### 1.9.52. performance_schema_consumer_events_transactions_history_long=FALSE
##### 1.9.53. performance_schema_consumer_events_waits_current=FALSE
##### 1.9.54. performance_schema_consumer_events_waits_history=FALSE
##### 1.9.55. performance_schema_consumer_events_waits_history_long=FALSE
##### 1.9.56. performance_schema_consumer_global_instrumentation=TRUE
##### 1.9.57. performance_schema_consumer_statements_digest=TRUE
##### 1.9.58. performance_schema_consumer_thread_instrumentation=TRUE
##### 1.9.59. performance_schema_instrument[=name]

#### 1.10 group_replication
##### 1.10.1. group_replication_allow_local_disjoint_gtids_join
##### 1.10.2. group_replication_allow_local_lower_version_join
##### 1.10.3. group_replication_auto_increment_increment
##### 1.10.4. group_replication_bootstrap_group
##### 1.10.5. group_replication_components_stop_timeout
##### 1.10.6. group_replication_compression_threshold
##### 1.10.7. group_replication_enforce_update_everywhere_checks
##### 1.10.8. group_replication_flow_control_applier_threshold
##### 1.10.9. group_replication_flow_control_certifier_threshold
##### 1.10.10. group_replication_flow_control_mode
##### 1.10.11. group_replication_force_members
##### 1.10.12. group_replication_group_name
##### 1.10.13. group_replication_group_seeds
##### 1.10.14. group_replication_gtid_assignment_block_size
##### 1.10.15. group_replication_ip_whitelist
##### 1.10.16. group_replication_local_address
##### 1.10.17. group_replication_member_weight
##### 1.10.18. group_replication_poll_spin_loops
##### 1.10.19. group_replication_recovery_complete_at
##### 1.10.20. group_replication_recovery_reconnect_interval
##### 1.10.21. group_replication_recovery_retry_count
##### 1.10.22. group_replication_recovery_ssl_ca
##### 1.10.23. group_replication_recovery_ssl_capath
##### 1.10.24. group_replication_recovery_ssl_cert
##### 1.10.25. group_replication_recovery_ssl_cipher
##### 1.10.26. group_replication_recovery_ssl_crl
##### 1.10.27. group_replication_recovery_ssl_crlpath
##### 1.10.28. group_replication_recovery_ssl_key
##### 1.10.29. group_replication_recovery_ssl_verify_server_cert
##### 1.10.30. group_replication_recovery_use_ssl
##### 1.10.31. group_replication_single_primary_mode
##### 1.10.32. group_replication_ssl_mode
##### 1.10.33. group_replication_start_on_boot
##### 1.10.34. group_replication_transaction_size_limit
##### 1.10.35. group_replication_unreachable_majority_timeout

### 2、MySQL关键状态变量
#### 2.1. temporary table，table cache
##### 2.1.1. Created_tmp_disk_tables
##### 2.1.2. Created_tmp_tables
##### 2.1.3. Table_open_cache_hits
##### 2.1.4. Table_open_cache_misses
##### 2.1.5. Table_open_cache_overflows
##### 2.1.6. Com_lock_tables
##### 2.1.7. Com_unlock_tables

#### 2.2. Handlers
##### 2.2.1. Handler_commit
##### 2.2.2. Handler_read_first
##### 2.2.3. Handler_read_key
##### 2.2.4. Handler_read_last
##### 2.2.5. Handler_read_next
##### 2.2.6. Handler_read_rnd
##### 2.2.7. Handler_read_rnd_next
##### 2.2.8. Handler_delete
##### 2.2.9. Handler_discover
##### 2.2.10. Handler_external_lock
##### 2.2.11. Handler_mrr_init
##### 2.2.12. Handler_prepare
##### 2.2.13. Handler_read_prev
##### 2.2.14. Handler_rollback
##### 2.2.15. Handler_savepoint
##### 2.2.16. Handler_savepoint_rollback
##### 2.2.17. Handler_update
##### 2.2.18. Handler_write

#### 2.3. locks
##### 2.3.1. Innodb_row_lock_current_waits
##### 2.3.2. Table_locks_immediate
##### 2.3.3. Table_locks_waited
##### 2.3.4. Innodb_row_lock_time
##### 2.3.5. Innodb_row_lock_time_avg
##### 2.3.6. Innodb_row_lock_time_max
##### 2.3.7. Innodb_row_lock_waits

#### 2.4. innodb buffer pool
##### 2.4.1. Innodb_buffer_pool_pages_dirty
##### 2.4.2. Innodb_buffer_pool_pages_free
##### 2.4.3. Innodb_buffer_pool_pages_data
##### 2.4.4. innodb_buffer_pool_reads
##### 2.4.5. innodb_buffer_pool_read_requests
##### 2.4.6. Innodb_buffer_pool_write_requests
##### 2.4.7. Innodb_buffer_pool_pages_flushed
##### 2.4.7. Innodb_buffer_pool_wait_free
##### 2.4.8. Innodb_buffer_pool_dump_status
##### 2.4.9. Innodb_buffer_pool_load_status
##### 2.4.10. Innodb_buffer_pool_resize_status
##### 2.4.11. Innodb_buffer_pool_bytes_data
##### 2.4.12. Innodb_buffer_pool_bytes_dirty
##### 2.4.13. Innodb_buffer_pool_pages_misc
##### 2.4.14. Innodb_buffer_pool_pages_total
##### 2.4.15. Innodb_buffer_pool_read_ahead_rnd
##### 2.4.16. Innodb_buffer_pool_read_ahead
##### 2.4.17. Innodb_buffer_pool_read_ahead_evicted
##### 2.4.18. Innodb_page_size
##### 2.4.19. Innodb_pages_created

#### 2.5. innodb data io
##### 2.5.1. innodb_data_read
##### 2.5.2. innodb_data_reads
##### 2.5.3. Innodb_data_writes
##### 2.5.4. Innodb_data_written
##### 2.5.5. Innodb_pages_written
##### 2.5.6. Innodb_pages_read
##### 2.5.7. Innodb_data_fsyncs
##### 2.5.8. Innodb_data_pending_fsyncs
##### 2.5.9. Innodb_data_pending_reads
##### 2.5.10. Innodb_data_pending_writes
##### 2.5.11. Innodb_dblwr_pages_written
##### 2.5.12. Innodb_dblwr_writes

#### 2.6. innodb rows
##### 2.6.1. innodb_rows_deleted
##### 2.6.2. innodb_rows_inserted
##### 2.6.3. innodb_rows_read
##### 2.6.4. innodb_rows_updated

#### 2.7. threads，client connection
##### 2.7.1. threads_running
##### 2.7.2. threads_connected
##### 2.7.3. Threads_created
##### 2.7.4. Connections
##### 2.7.5. Aborted_clients
##### 2.7.6. Aborted_connects
##### 2.7.8. Connection_errors_accept
##### 2.7.9. Connection_errors_internal
##### 2.7.10. Connection_errors_max_connections
##### 2.7.11. Connection_errors_peer_address
##### 2.7.12. Connection_errors_select
##### 2.7.13. Connection_errors_tcpwrap
##### 2.7.14. Slow_launch_threads
##### 2.7.15. Threads_cached

#### 2.8. innodb log io
##### 2.8.1. Innodb_log_writes
##### 2.8.2. Innodb_os_log_fsyncs
##### 2.8.3. Innodb_log_waits
##### 2.8.4. Innodb_os_log_written
##### 2.8.5. Innodb_log_write_requests
##### 2.8.6. Innodb_os_log_pending_fsyncs
##### 2.8.7. Innodb_os_log_pending_writes

#### 2.9. queries，response time
##### 2.9.1. Queries
##### 2.9.2. Questions
##### 2.9.2. Com_commit
##### 2.9.3. Com_rollback
##### 2.9.4. Slow_queries
##### 2.9.5. Com_delete
##### 2.9.5. Com_delete_multi
##### 2.9.5. Com_insert
##### 2.9.5. Com_insert_select
##### 2.9.5. Com_replace
##### 2.9.5. Com_replace_select
##### 2.9.5. Com_select
##### 2.9.5. Com_update
##### 2.9.5. Com_update_multi

#### 2.10. select
##### 2.10.1. Select_scan
##### 2.10.2. Select_range
##### 2.10.3. Select_full_join
##### 2.10.4. Select_range_check
##### 2.10.5. Select_full_range_join

#### 2.11. 排序
##### 2.11.1. Sort_rows
##### 2.11.2. Sort_scan
##### 2.11.3. Sort_range
##### 2.11.4. Sort_merge_passes

#### 2.12. 网络流量
##### 2.12.1. Bytes_sent
##### 2.12.2. Bytes_received

#### 2.13. binlog, binlog cache
##### 2.13.1. Binlog_cache_disk_use
##### 2.13.2. Binlog_cache_use
##### 2.13.3. Binlog_stmt_cache_disk_use
##### 2.13.4. Binlog_stmt_cache_use
##### 2.13.5. Com_binlog
##### 2.13.6. Com_show_binlog_events
##### 2.13.7. Com_show_binlogs

#### 2.14. replication , slave
##### 2.14.1. Slave_open_temp_tables
##### 2.14.2. Com_change_db
##### 2.14.3. Com_change_master
##### 2.14.4. Com_change_repl_filter
##### 2.14.5. Com_slave_start
##### 2.14.6. Com_slave_stop

#### 2.15. ddl sql
##### 2.15.1. Com_alter_db
##### 2.15.2. Com_alter_db_upgrade
##### 2.15.3. Com_alter_event
##### 2.15.4. Com_alter_function
##### 2.15.5. Com_alter_instance
##### 2.15.6. Com_alter_procedure
##### 2.15.7. Com_alter_server
##### 2.15.8. Com_alter_table
##### 2.15.9. Com_alter_tablespace
##### 2.15.10. Com_alter_user
##### 2.15.11. Com_create_db
##### 2.15.12. Com_create_event
##### 2.15.13. Com_create_function
##### 2.15.14. Com_create_index
##### 2.15.15. Com_create_procedure
##### 2.15.16. Com_create_server
##### 2.15.17. Com_create_table
##### 2.15.18. Com_create_trigger
##### 2.15.19. Com_create_udf
##### 2.15.20. Com_create_user
##### 2.15.21. Com_create_view
##### 2.15.22. Com_drop_db
##### 2.15.23. Com_drop_event
##### 2.15.24. Com_drop_function
##### 2.15.25. Com_drop_index
##### 2.15.26. Com_drop_procedure
##### 2.15.27. Com_drop_server
##### 2.15.28 Com_drop_table
##### 2.15.29. Com_drop_trigger
##### 2.15.30. Com_drop_user
##### 2.15.31. Com_drop_view

#### 2.16. admin sql
##### 2.16.1. Com_analyze
##### 2.16.2. Com_check
##### 2.16.3. Com_install_plugin
##### 2.16.4. Com_kill
##### 2.16.5. Com_load
##### 2.16.6. Com_purge
##### 2.16.7. Com_purge_before_date
##### 2.16.8. Com_release_savepoint
##### 2.16.9. Com_rename_table
##### 2.16.10. Com_rename_user
##### 2.16.11. Com_repair
##### 2.16.12. Com_revoke
##### 2.16.13. Com_revoke_all
##### 2.16.14. Com_reset
##### 2.16.15. Com_resignal
##### 2.16.16. Com_flush
##### 2.16.17. Com_get_diagnostics
##### 2.16.18. Com_grant
##### 2.16.19. Com_optimize
##### 2.16.20. Com_shutdown
##### 2.16.21. Com_truncate
##### 2.16.22. Com_uninstall_plugin
##### 2.16.23. Com_set_option
##### 2.16.24. Com_signal
##### 2.16.25. Flush_commands
##### 2.16.26. Com_do
##### 2.16.27. Compression

#### 2.17. transaction
##### 2.17.1. Com_begin
##### 2.17.2. Com_rollback_to_savepoint
##### 2.17.3. Com_savepoint
##### 2.17.4. Com_stmt_execute
##### 2.17.5. Com_stmt_close
##### 2.17.6. Com_stmt_fetch
##### 2.17.7. Com_stmt_prepare
##### 2.17.8. Com_stmt_reprepare
##### 2.17.9. Com_xa_commit
##### 2.17.10. Com_xa_end
##### 2.17.11. Com_xa_prepare
##### 2.17.12. Com_xa_recover
##### 2.17.13. Com_xa_rollback
##### 2.17.14. Com_xa_start

#### 2.18. show sql
##### 2.18.1. Com_show_charsets
##### 2.18.2. Com_show_collations
##### 2.18.3. Com_show_create_db
##### 2.18.4. Com_show_create_event
##### 2.18.5. Com_show_create_func
##### 2.18.6. Com_show_create_proc
##### 2.18.7. Com_show_create_table
##### 2.18.8. Com_show_create_trigger
##### 2.18.9. Com_show_databases
##### 2.18.10. Com_show_engine_logs
##### 2.18.11. Com_show_engine_mutex
##### 2.18.12. Com_show_engine_status
##### 2.18.13. Com_show_events
##### 2.18.14. Com_show_errors
##### 2.18.15. Com_show_fields
##### 2.18.16. Com_show_function_code
##### 2.18.17. Com_show_function_status
##### 2.18.18. Com_show_grants
##### 2.18.19. Com_show_keys
##### 2.18.20. Com_show_master_status
##### 2.18.21. Com_show_open_tables
##### 2.18.22. Com_show_plugins
##### 2.18.23. Com_show_privileges
##### 2.18.24. Com_show_procedure_code
##### 2.18.25. Com_show_procedure_status
##### 2.18.26. Com_show_processlist
##### 2.18.27. Com_show_profile
##### 2.18.28. Com_show_profiles
##### 2.18.29. Com_show_relaylog_events
##### 2.18.30. Com_show_slave_hosts
##### 2.18.31. Com_show_slave_status
##### 2.18.32. Com_show_status
##### 2.18.33. Com_show_storage_engines
##### 2.18.34. Com_show_table_status
##### 2.18.35. Com_show_tables
##### 2.18.36. Com_show_triggers
##### 2.18.37. Com_show_variables
##### 2.18.38. Com_show_warnings
##### 2.18.39. Com_show_create_user

#### 2.19. performance_schema
##### 2.19.1. Performance_schema_accounts_lost
##### 2.19.2.Performance_schema_cond_classes_lost
##### 2.19.3.Performance_schema_cond_instances_lost
##### 2.19.4.Performance_schema_digest_lost
##### 2.19.5.Performance_schema_file_classes_lost
##### 2.19.6.Performance_schema_file_handles_lost
##### 2.19.7.Performance_schema_file_instances_lost
##### 2.19.8.Performance_schema_hosts_lost
##### 2.19.9.Performance_schema_index_stat_lost
##### 2.19.10.Performance_schema_memory_classes_lost
##### 2.19.11.Performance_schema_metadata_lock_lost
##### 2.19.12.Performance_schema_mutex_classes_lost
##### 2.19.13.Performance_schema_mutex_instances_lost
##### 2.19.14.Performance_schema_nested_statement_lost
##### 2.19.15.Performance_schema_prepared_statements_lost
##### 2.19.16.Performance_schema_program_lost
##### 2.19.17.Performance_schema_rwlock_classes_lost
##### 2.19.18.Performance_schema_rwlock_instances_lost
##### 2.19.19.Performance_schema_session_connect_attrs_lost
##### 2.19.20.Performance_schema_socket_classes_lost
##### 2.19.21.Performance_schema_socket_instances_lost
##### 2.19.22.Performance_schema_stage_classes_lost
##### 2.19.23.Performance_schema_statement_classes_lost
##### 2.19.24.Performance_schema_table_handles_lost
##### 2.19.25.Performance_schema_table_instances_lost
##### 2.19.26.Performance_schema_table_lock_stat_lost
##### 2.19.27.Performance_schema_thread_classes_lost
##### 2.19.28.Performance_schema_thread_instances_lost
##### 2.19.29.Performance_schema_users_lost

#### 2.20. other
##### 2.20.1. Com_dealloc_sql
##### 2.20.2. Com_execute_sql
##### 2.20.3. Com_explain_other
##### 2.20.4. Com_prepare_sql
##### 2.20.5 Com_help
##### 2.20.6. Com_preload_keys
##### 2.20.7. Com_checksum
##### 2.20.8. Com_call_procedure
##### 2.20.9. Created_tmp_files
##### 2.20.10. Delayed_errors
##### 2.20.11. Delayed_insert_threads
##### 2.20.12. Delayed_writes
##### 2.20.13. Innodb_num_open_files
##### 2.20.14. Innodb_truncated_status_writes
##### 2.20.15. Innodb_available_undo_logs
##### 2.20.16. Key_blocks_not_flushed
##### 2.20.17. Key_blocks_unused
##### 2.20.18. Key_blocks_used
##### 2.20.19. Key_read_requests
##### 2.20.20. Key_reads
##### 2.20.21. Key_write_requests
##### 2.20.22. Key_writes
##### 2.20.23. Last_query_cost
##### 2.20.24. Last_query_partial_plans
##### 2.20.25. Locked_connects
##### 2.20.26. Max_execution_time_exceeded
##### 2.20.27. Max_execution_time_set
##### 2.20.28. Max_execution_time_set_failed
##### 2.20.29. Max_used_connections
##### 2.20.30. Max_used_connections_time
##### 2.20.31. Not_flushed_delayed_rows
##### 2.20.32. Ongoing_anonymous_transaction_count
##### 2.20.33. Open_files
##### 2.20.34. Open_streams
##### 2.20.35. Open_table_definitions
##### 2.20.36. Open_tables
##### 2.20.37. Opened_files
##### 2.20.38. Opened_table_definitions
##### 2.20.39. Opened_tables
##### 2.20.40. Prepared_stmt_count
##### 2.20.41. Qcache_free_blocks
##### 2.20.42. Qcache_free_memory
##### 2.20.43. Qcache_hits
##### 2.20.44. Qcache_inserts
##### 2.20.45. Qcache_lowmem_prunes
##### 2.20.46. Qcache_not_cached
##### 2.20.47. Qcache_queries_in_cache
##### 2.20.48. Qcache_total_blocks
##### 2.20.49. Ssl_accept_renegotiates
##### 2.20.50. Ssl_accepts
##### 2.20.51. Ssl_callback_cache_hits
##### 2.20.52. Ssl_cipher
##### 2.20.53. Ssl_cipher_list
##### 2.20.54. Ssl_client_connects
##### 2.20.55. Ssl_connect_renegotiates
##### 2.20.56. Ssl_ctx_verify_depth
##### 2.20.57. Ssl_ctx_verify_mode
##### 2.20.58. Ssl_default_timeout
##### 2.20.59. Ssl_finished_accepts
##### 2.20.60. Ssl_finished_connects
##### 2.20.61. Ssl_server_not_after
##### 2.20.62. Ssl_server_not_before
##### 2.20.63. Ssl_session_cache_hits
##### 2.20.64. Ssl_session_cache_misses
##### 2.20.65. Ssl_session_cache_mode
##### 2.20.66. Ssl_session_cache_overflows
##### 2.20.67. Ssl_session_cache_size
##### 2.20.68. Ssl_session_cache_timeouts
##### 2.20.69. Ssl_sessions_reused
##### 2.20.70. Ssl_used_session_cache_entries
##### 2.20.71. Ssl_verify_depth
##### 2.20.72. Ssl_verify_mode
##### 2.20.73. Ssl_version
##### 2.20.74. Tc_log_max_pages_used
##### 2.20.75. Tc_log_page_size
##### 2.20.76. Tc_log_page_waits
##### 2.20.77. Uptime
##### 2.20.78. Uptime_since_flush_status

#### 2.21. group_replication
##### 2.21.1. Com_group_replication_start
##### 2.21.2. Com_group_replication_stop
##### 2.21.3. group_replication_primary_member

#### 2.22. semisynchronous replication
##### 2.22.1. Rpl_semi_sync_master_clients
##### 2.22.2. Rpl_semi_sync_master_net_avg_wait_time
##### 2.22.3. Rpl_semi_sync_master_net_wait_time
##### 2.22.4. Rpl_semi_sync_master_net_waits
##### 2.22.5. Rpl_semi_sync_master_no_times
##### 2.22.6. Rpl_semi_sync_master_no_tx
##### 2.22.7. Rpl_semi_sync_master_status
##### 2.22.7. Rpl_semi_sync_master_timefunc_failures
##### 2.22.8. Rpl_semi_sync_master_tx_avg_wait_time
##### 2.22.9. Rpl_semi_sync_master_tx_wait_time
##### 2.22.10. Rpl_semi_sync_master_tx_waits
##### 2.22.11. Rpl_semi_sync_master_wait_pos_backtraverse
##### 2.22.12. Rpl_semi_sync_master_wait_sessions
##### 2.22.13. Rpl_semi_sync_master_yes_tx
##### 2.22.14. Rpl_semi_sync_slave_status