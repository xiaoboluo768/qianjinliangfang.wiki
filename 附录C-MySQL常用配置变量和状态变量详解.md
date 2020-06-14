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

##### [1.1.25. sql_mode=''](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/sql_mode)
##### [1.1.26. read_only=OFF](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/read_only)
##### 1.1.27. pid_file=/data/mysql/data/localhost.localdomain.pid
* 指定mysql 进程id存放文件的路径和名称，默认情况下不指定时在datadir下生成一个hostname.pid
  * 全局变量，只读变量，file name类型

##### 1.1.28. port=3306
* 用于指定TCP/IP连接监听的端口号，在unix或类unix系统中，非root用户启动mysqld时只能指定大于1024的端口号（但可以使用0值），使用root用户启动mysqld才能使用1024以下的端口号
  * 全局变量，只读变量，整型值，默认值为3306，取值范围：0~65535
  * 注意：设置为0时，mysqld是直接使用默认的3306端口代替，另外，对于mysql客户端使用-P参数时，如果是走的socket连接（不加-h参数时默认使用socket方式），则mysql客户端会直接忽略-P参数，因为端口是用于TCP/IP方式连接时使用

##### [1.1.29. max_user_connections=0](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/max_user_connections)
##### 1.1.30. max_sort_length=1024
* 在进行排序操作时，GROUP BY, ORDER BY, 和 DISTINCT操作都仅仅使用字符串 max_sort_length这个字节长度的前缀 进行比较，而忽略剩下的字节长度部分，当增加这个值时，还需要相应的增加sort_buffer_size参数
  * 全局，会话，动态参数 ，整型值，取值范围4~8388608字节（8M），默认为1024字节

##### [1.1.31. lower_case_table_names=ON](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/lower_case_table_names)
##### [1.1.32. foreign_key_checks=ON](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/foreign_key_checks)
##### 1.1.33. local_infile=ON
* 设置是否允许使用LOAD DATA INFILE语句的LOCAL方式（即LOAD DATA LOCAL INFILE）。 如果该变量被禁用，客户端不能在LOAD DATA语句中使用LOCAL。 虽然此变量的默认值为true，但是LOAD DATA INFILE LOCAL是否实际允许取决于MySQL的编译方式（编译时是否编译支持了local_infile），以及客户端上连接时是否使用了--local-infile选项
  * 全局变量，动态变量，布尔型，默认值为true

##### [1.1.34. disabled_storage_engines=''](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/disabled_storage_engines)

##### 1.1.35. skip_show_database=OFF
* 如果没有SHOW DATABASES权限，则可以防止用户使用SHOW DATABASES语句。 如果您担心用户能够看到不属于用户自己的数据库，那么这个选项默认值可以提高安全性。 如果变量值为ON，SHOW DATABASES语句仅允许具有SHOW DATABASES权限的用户，但该语句会显示所有数据库名称（包括不具有访问权限的数据库名称）。 如果值为OFF，则允许所有用户使用SHOW DATABASES，且仅显示用户具有SHOW DATABASES及其具有访问权限的数据库的名称。 
  * 全局变量，只读变量，布尔型，默认值为OFF

##### 1.1.36. skip_grant_tables
* mysqld启动选项，非system variables，在mysqld启动时跳过加载系统字典库（包括mysql库中的权限字典表、禁止加载用户自定义函数、scheduled events，以及禁止使用install plugin语句安装插件），使用该选项启动mysqld后，任何人都可以免密码登录数据库。要在不重启mysqld的情况下重新加载系统字典库，可以使用如下方法：
  * shell命令行使用 mysqladmin reload 或 mysqladmin flush-privileges
  * 连接到mysql server中执行sql：FLUSH PRIVILEGES;
  * 注意：使用mysql_upgrade命令在更新完成之后会直接刷新系统字典库

##### 1.1.37. system_time_zone=CST
* 设置mysql server的时区。当服务器启动时，从操作系统继承时区。也可以使用mysqld_safe脚本的--timezone启动选项指定。注意：system_time_zone变量与time_zone变量不同。 虽然它们可能具有相同的值，但是后者用于初始化每个客户端连接的时区。
  * 全局变量，只读变量，string类型，默认值为从操作系统中继承（操作系统的时区可以使用date命令查看）

##### [1.1.38. secure_file_priv=null](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/secure_file_priv)

##### 1.1.39. log_timestamps=SYSTEM
* 此变量控制错误日志信息的时间戳与时区，以及查询日志和慢查询日志写入文件时的时间戳与时区，但不会影响查询日志和慢查询日志写入表中时的时间戳与时区（mysql.general_log，mysql.slow_log）。 从这些表中检索的行中的时间信息可以通过CONVERT_TZ（）函数或通过设置会话time_zone系统变量来转换为本地系统时间戳与时区，允许设置的值有UTC（默认值）和SYSTEM（本地系统时区），时间戳是使用ISO 8601 / RFC 3339格式编写的：YYYY-MM-DDThh：mm：ss.uuuuuuu zone
  * 全局变量，动态变量，枚举类型，有效值为UTC、SYSTEM，默认值为UTC，5.7.2版本引入，在5.7.2之前时间戳使用的是本地系统时间，而不是UTC

##### 1.1.40. max_execution_time=0
* 控制SELECT语句的执行超时（单位为毫秒）。 如果值为0，则表示不启用超时
  * max_execution_time适用如下： 用于控制会话中执行的SELECT语句的执行超时时间，但不包括MAX_EXECUTION_TIME（N）优化器提示语句，或者当该系统参数设置为0时，该参数失效，表示不控制SELECT超时
  * max_execution_time适用于只读SELECT语句。存储过程或函数中的SELECT语句会忽略max_execution_time系统参数的值，即存储过程或函数中的SELECT不受该参数的影响
  * 全局，会话，动态变量，整型值，默认值为0，5.7.8版本引入

##### [1.1.41. slave_exec_mode=STRICT](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/slave_exec_mode)

##### 1.1.42. offline_mode=OFF
* 控制是否设置服务器为“离线模式”
  * 离线模式具有以下特点：
    * 没有SUPER权限的已连接的客户端用户，如果连接不断开，则不影响，如果连接断开则将在下次请求连接时直接断开连接请求，并给出适当的错误返回信息
    * 具有SUPER权限的的用户没有任何影响
    * 允许复制从线程继续复制数据，即对内部复制线程没有任何影响
  * 只有具有SUPER权限的用户才能修改此变量，在离线模式下，拒绝访问的客户端将收到ER_SERVER_OFFLINE_MODE错误(ERROR 3032 (HY000): The server is currently in offline mode)
  * 全局变量，动态变量，布尔型，默认值为OFF，5.7.5版本引入

##### [1.1.43. show_compatibility_56=OFF](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/show_compatibility_56)
##### 1.1.44. tx_read_only=OFF
* 设置默认事务访问模式
  * 该变量可以直接在会话中设置，也可以使用SET TRANSACTION语句简介设置（如：set [session|global] transaction isolation level xxx [read write|read only];该语句如果不指定事务访问模式，默认为读写模式，另外,在5.6.35及5.7.17版本中实测，read_only选项设置为ON时，无法控制如临时表的创建和对临时表的DDL、DML等，设置tx_read_only=ON只读事务可以禁止对临时表的DDL操作，但仍然无法针对temporary table禁止DML，另外，tx_read_only设置为ON时，任何存储引擎都无法执行DDL）
  * 要在启动时设置默认事务访问模式，请使用--transaction-read-only启动选项指定(如：--transaction-read-only=[OFF|ON])
  * 全局，会话，动态变量，布尔型，5.6.5版本引入，默认值是OFF（代表事务可读/写，默认），设置为ON时代表事务只读，如果事务中有可能导致数据发生变更的语句，则会返回报错信息

##### 1.1.45. sql_slave_skip_counter=0
* 在从库上用于跳过来自主库的events，该参数设置的值代表跳过events的个数
  * 全局变量，动态变量，整型值，虽然该选项可以动态修改，但是修改之后不会立即生效，需要stop slave;start slave;才会生效，每跳过一个events该变量的值就会减一，当跳过指定events个数之后该值将减少为0
  * 在多源复制拓扑中的slave上使用该变量进行跳过events时，必须指定一个通道号，因为该变量只能用于跳过一个主库的events，不能用于同时跳过多个主库的events，可以在使用set global sql_slave_skip_counter=N语句设置好需要跳过的events数量之后，使用start slave for channel 'channel_name';指定channel号启动，以表示是需要跳过该channel的主库events
  * 在MySQL 5.7.11版本之前，此选项与基于GTID的复制模式不兼容，并且--gtid-mode = ON时不能将其设置为非零值。但可以使用设置空事务的方式跳过一个事务，在MySQL 5.7.11和更高版本中可以使用该参数来跳过events，对于DDL语句，设置为1即可跳过，但是对于DML语句的事务，可能需要设置为2才能跳过事务。

##### 1.1.46. old_alter_table=0
* 控制是否使用旧的方式执行DDL语句
  * 设置为1时：表示启用此变量，server处理ALTER TABLE操作时不使用优化（online ddl），server使用老的方式：先创建一个临时表，逐行copy数据到临时表，然后将临时表重命名为原始表，然后再删除旧表。在MySQL 5.0及更早版本中使用（注：5.1的innodb插件和5.5中除了创建和删除索引可以使用Fast Index Creation特性之外，其他类型的DDL操作都需要使用copy方式，5.6及其后续的版本中也有少数DDL操作需要使用copy方式）
  * 全局，会话，动态变量，布尔型，，默认值为OFF

##### 1.1.47. max_prepared_stmt_count=16382
* 此变量限制服务器中prepared语句的总数，可用于预防潜在的大量prepared 语句消耗大量内存导致mysqld OOM的DDOS攻击， 如果该值设置为低于当前server中的prepared语句数量，则现有语句执行不受影响，但在当前prepared语句数量大于了该参数的限制值，则就不能再执行prepare语句，直到当前的prepare语句降低到该变量值之下才可以继续执行prepare语句
  * 全局变量，动态变量，整型值，默认值为16,382，取值范围为0~1048576，将值设置为0时将禁用prepare语句
  * PS：这里说的prepare语句不是两阶段提交中的prepare，这里说的prepare语句实际上就是一个预编译语句，先把SQL语句进行编译，且可以设定参数占位符（例如：?符号），然后调用时通过用户变量传入具体的参数值，如果一个语句需要多次执行而仅仅只是where条件不同，那么使用prepare语句可以大大减少硬解析的开销，prepare语句有三个步骤，预编译prepare语句，执行prepare语句，释放销毁prepare语句，prepare语句。详见链接：https://dev.mysql.com/doc/refman/5.7/en/sql-syntax-prepared-statements.html

##### [1.1.48. key_buffer_size=8M](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/key_buffer_size)
##### 1.1.49. plugin-load='xx.so'
* 用于在mysql server启动时加载插件库，该配置是mysql server的启动选项，并非system variabless
  * 该启动选项加载插件是一次性的，重启server之后，下次仍然还需要使用该启动选项才能重新加载插件，这与install plugin命令不同，install plugin命令执行时会在mysql.plugins表中添加一条对应加载库的记录，下次重启server时就直接从该表中读取安装好的库的记录来加载库文件，而无需重新执行install plugin命令
  * 要注意：如果使用了skip-grant-tables选项，则mysql server在启动时会忽略mysql.plugins表，也就是说此时不会加载库文件，但是，如果使用plugin-load启动选项指定要加载的库文件，即使同时使用了skip-grant-tables选项，也仍然可以加载plugin-load启动选项指定的库文件
  * 示例：plugin_load = "validate_password.so;rpl_semi_sync_master=semisync_master.so;rpl_semi_sync_slave=semisync_slave.so"

##### 1.1.50. metadata_locks_hash_instances=64
* 设置元数据锁集合分成多少个不同的散列表，以便允许高并发场景下不同连接访问不同对象的时使用不同的锁散列，以减少争用。
  * 在MySQL 5.7.4中，改变了元数据锁的实现机制，使得这个变量不再需要，该变量被弃用，在未来的MySQL版本中将被删除
  * 全局变量，只读变量，整型值，默认值为8，取值范围为：1~1024

##### 1.1.51. slave_max_allowed_packet=1G
* 此变量设置从库SQL和I/O线程的最大数据包大小，以便在基于行的复制模式中减少因为较大的事务更新产生的数据包大小超过max_allowed_packet的大小而导致复制报错的问题。如果设置此变量，则会立即生效，包括正在运行的所有复制通道
  * 该全局变量必须是1024字节的正整数倍。 如果将其设置为某个不是1024正整数倍的值，则该值将向下舍入为大于你指定的非法值的下一个1024的倍数的值(例如：将slave_max_allowed_packet设置为0，则mysq会自动更正为1024字节，同时发出设置值被截断的警告信息）
  * slave_max_allowed_packet变量的值也可以在启动时使用--slave-max-allowed-packet选项来设置。
  * 全局变量，动态变量，整型值，默认值为1G，取值范围为：1024字节~1GB

##### [1.1.52. default_authentication_plugin=mysql_native_password](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/default_authentication_plugin)
##### 1.1.53. tmpdir=/home/mysql/data/mysqldata1/tmpdir
* 用于临时文件和临时表的目录。 此变量可以设置多个路径（每个路径可以是独立的磁盘，这样就可以在多个物理磁盘之间分配负载）以循环方式使用。多个路径在unix系统上使用冒号分割（:），在WIN上使用分号分割（;） 
  * 如果MySQL Server为从库，则不应将tmpdir参数执行一个基于内存文件系统的目录上，也不应该指向一个主机重启时会清除数据的目录上。 因为从库重新启动时，会从临时目录下读取一些临时文件用于恢复复制中断之前的一些未完成的操作（例如：未完成的LOAD DATA INFILE操作）。如果MySQL Server重新启动时，它所需要的临时文件在临时目录中丢失，则未完成的操作将恢复失败，报复制失败的错误。 这个时候，可以使用slave_load_tmpdir系统变量为复制单独设置一个在持久化设备上的临时目录。一旦设置该参数之后，将不再使用tmpdir参数指定的路径存放临时文件。
  * 全局变量，只读变量，值为字符串的路径值，可以设置多个路径，多个路径之间使用冒号分隔(win下使用分号分隔)

##### 1.1.54. max_allowed_packet=1G

#### 1.2. 连接设置
##### 1.2.1. interactive_timeout = 1800
* 指的是mysql在关闭一个交互的连接之前所要等待的秒数(交互连接如mysql gui tool中的连接)
  * 全局，会话变量，动态变量，默认值为28800（8个小时），整型值

##### 1.2.2. wait_timeout = 1800
* 指的是MySQL在关闭一个非交互的连接之前所要等待的秒数
  * 全局，会话变量，动态变量，默认值为28800（8个小时），整型值。

##### 1.2.3. lock_wait_timeout = 1800
* MDL元数据锁的超时时间
  * 注意，凡是需要获取MDL锁的操作都受到这个超时参数的影响，不单单是DDL语句，包含在表上的DML、DDL操作，以及视图、存储过程、存储函数、lock tables，flush table with read lock、handler语句等。但不适用于隐式访问系统表的语句（但适用于使用select、update显式访问系统表的语句），如：grant和revoke等
  * 该参数不适用于延迟插入的语句，因为发起延迟插入的会话并不会收到超时的通知。
  * 全局，会话变量，动态变量，默认值为31536000(一年)，整型值，取值范围1~31536000，单位秒

##### 1.2.4. skip_name_resolve = 1
* 设置是否跳过域名解析，只使用IP和localhost作为主机地址
  * 如果为OFF，则mysqld在检查客户端连接时会使用DNS解析主机名(会优先使用/etc/hosts中的记录进行解析，如果不存在对应的记录，就会走DNS查找，如果DNS查找失败)。 如果为ON，则mysqld只使用IP解析客户端。 在这种情况下，授权表中的所有主机列值必须为IP地址或localhost
  * 全局变量，只读变量，布尔型，默认值为OFF

##### 1.2.5. max_connections = 512
* 此参数控制允许连接到mysql的最大数量，默认是151，如果状态变量connect_errors_max_connections不为零，并且一直在增长，就说明不断有连接请求因为数据库连接达到最大 允许而连接失败，应该考虑增大max_connections参数的值，另外，由于每个session操作数据库表时都要占用文件描述符，数据库连接本身也要占用文件描述符，因此在调整这个参数时，也要对应调整操作系统的open-files-limit设置。建议设置为历史最高位的80%,太大了容易导致所有连接卡死。注意：这个参数完全控制不具有super权限的用户的并发连接数，另外mysql还为具有super权限的用户额外预留了一个连接。即mysql的最大连接数其实是：max_connections+1
  * 全局变量，动态变量，整型值，默认为151，取值范围为1~100000

##### 1.2.6. max_connect_errors = 1000000
* 如果一个主机连续登录mysql失败超过这个参数（如果在没有超过这个次数之后重试连接成功过一次，那么就会重置错误计数器），则server断拒绝这个主机继续尝试登录，可以用flush hosts命令刷新这个登录失败的主机记录，并调整这个参数的大小避免这种情况的发生
  * 全局变量，动态变量，整型值，默认值为100，64位平台取值范围为1~18446744073709551615

##### 1.2.7. net_write_timeout=60
* 客户端向server端请求数据后，server端返回client所需数据并在向client端发送数据时（server端向客户端写入数据时），如果一个数据包写入客户端之后，客户端没有响应，那么server端会等待该参数定义的时长，如果超过这个时长后客户端还没有给出响应，那么server端将断开client连接。这与net_read_timeout参数的作用类似
  * 全局，会话，动态变量，整型值，最小值为1，默认值为60

##### 1.2.8. net_retry_count=10
* 设置在通信端口上的读取或写入中断时，重试多次放弃之后仍然失败就放弃。由于FreeBSD系统内部中断信号会发送到所有线程，因此在FreeBSD操作系统上该变量的值应该设置一个较高的值
  * 全局，会话，动态变量，整型值，默认值为10，64位平台取值范围为：1~18446744073709551615

##### 1.2.9. net_read_timeout=30
* 设置client向server端写入数据时（server端向客户端读取数据），如果server端读取一个数据包client端超过net_read_timeout定义的时间没有响应，则断开client连接。这与net_write_timeout参数作用类似
  * 全局，会话，动态变量，整型值，最小值为1，默认值为30

##### 1.2.10. net_buffer_length=65535
* 设置每个客户端会话线程相关的连接缓冲区和结果集缓冲区初始大小， 两个缓冲区在连接创建开始就设置为net_buffer_length变量给出的大小，后续根据需要可动态放大到max_allowed_packet系统变量指定的字节大小， 每个SQL语句执行完成之后，结果集缓冲区自动缩小到net_buffer_length变量指定的大小
  * 该变量通常不应该更改，但是如果内存很少，则可以将其设置小一些
  * 全局变量，会话变量（会话级别为只读变量），动态变量，整型值，默认值为16K，取值范围为：1024\~1048576字节（1K\~1M）

##### 1.2.11. skip_networking=OFF
* 设置是否跳过TCP/IP连接方式，如果服务器仅允许本地（非TCP/IP）连接，则设置此选项为ON。 在Unix上，本地连接使用Unix套接字文件。 在Windows上，本地连接使用命名管道或共享内存。设置仅允许本地连接时，使用--skip-networking启动选项或者在配置文件中将此变量设置为ON
  * 全局变量，只读变量，布尔型，默认值为OFF

#### 1.3. 表缓存性能设置
##### [1.3.1. table_open_cache = 4096](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/table_open_cache)
##### [1.3.2. table_definition_cache = 4096](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/table_definition_cache)
##### 1.3.3. table_open_cache_instances = 32
* table_open_cache实例的数量，5.6.6版本新增，默认情况下，table_open_cache_instances 的值为1，表示只有一个table_open_cache实例，此时，DML、DDL语句访问表时，需要把整个table_open_cache实例锁住，可以通过table_open_cache_instances设置大于1的值来将table_open_cache划分为多个实例。这样DML访问就不需要把所有的table_open_cache实例锁住，在一些场景下可以提高性能。但DDL语句仍然会把所有的table_open_cache实例锁住。
  * 默认值为1（在MySQL 5.7.8及其之后的版本中默认值为16），整型值，全局变量，只读变量，取值范围为1~64

#### 1.4. session相关的内存设置
##### [1.4.1. read_buffer_size = 16M](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/read_buffer_size)
##### 1.4.2. read_rnd_buffer_size = 32M
* MyISAM表排序缓存的缓存大小（注意，是key-sorting索引排序），如果需要对Myisam表做排序，可以增大read_rnd_buffer_size改善性能，这个变量同样的每会话独占，也不能设置太大。
  * 该变量控制的buffer在从任何存储引擎读取数据的时候，都会用于缓存读取的数据，包括MRR优化特性也会使用
  * 全局，会话变量，动态变量，默认值为256K，最大值为2G，整型值。取值范围1~2147483647字节（2G）

##### [1.4.3. sort_buffer_size = 32M](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/sort_buffer_size)
##### [1.4.4. tmp_table_size = 64M](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/tmp_table_size)
##### 1.4.5. max_heap_table_size=64M
* 默认是16M，可以根据需要加大，在定义内存表时，可以使用max_rows子句指定表的最大行数来约定内存表的数据量。该参数是用于控制用户创建的内存表的数据大小。
  * 设置此变量不会影响任何现有的MEMORY表，除非使用如CREATE TABLE或使用ALTER TABLE或TRUNCATE TABLE语句重新创建表、修改表结构或清空表数据。 服务器重新启动也会将现有MEMORY表的数据最大大小限制设置为全局max_heap_table_size值。
  * 此变量也与tmp_table_size结合使用以限制内部内存表的大小。如果设置与tmp_table_size大小不一样，则控制内部内存临时表以较小的为准。
  * 全局变量，会话变量，动态变量，64位版本默认值为16M，整型值。取值范围为：16384~1844674407370954752字节

##### [1.4.6. join_buffer_size = 32M](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/join_buffer_size)
##### [1.4.7. thread_cache_size = 64](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/thread_cache_size)

#### 1.5. 日志设置
##### 1.5.1. slow_query_log = 1
* 打开、关闭慢查询日志功能
  * 参数slow_query_log_file可设置慢查询日志路径和文件名，如果不设置，则默认在datadir目录下命名为hostname-slow.log
  * 参数log_output控制慢查询日志的输出路径。默认为FILE，如果慢查询日志功能打开，则记录到文件，NONE值表示文件和表都不记录，TABLE表示记录到表（slow_log表），注意，log_output参数也同时控制普通查询日志的输出，关于查询日志的相关说明参考general_log参数
  * 全局变量，动态变量，默认为OFF，布尔型。不建议在生产环境打开，在排查问题时可以在session级别打开。

##### 1.5.2. log_queries_not_using_indexes = 1
* 控制没有使用索引的Query是否也计入慢查询日志。全局变量，动态变量，默认为OFF，布尔型值。测试环境可以开启，线上环境不建议开启，因为开启之后，像set,commit之类的没有用到索引的SQL都会进行记录

##### 1.5.3. log_slow_admin_statements = 1
* 控制是否把管理语句慢的也计入慢查询日志，这个参数打开可能导致一些没有意义的sql被记录到慢日志里。线上环境不建议开启，排查问题时可以临时打开。全局变量，动态变量，默认为OFF，布尔型值。

##### 1.5.4. log_slow_slave_statements = 1
* 控制是否把从库执行慢的语句也计入从库的慢查询日志中。全局变量，动态变量，默认为OFF，布尔型值。设置这个变量不会立即生效，需要重启当前的slave线程，或者对于5.7.x的版本对后续启动的复制通道生效。

##### 1.5.5. expire_logs_days = 90
* 设置二进制日志的过期天数，过了指定天数的日志将被自动删除，可动态修改
  * 如果设置了非0值，则在mysqld启动和日志刷新时，可能执行清理超过定义天数的binlog file
  * 全局变量，动态变量，默认值为0（代表不会自动清理binlog），整型值，取值范围为0~99

##### 1.5.6. long_query_time = 2
* 定义执行时间超过多少秒的查询会被记录到慢查询日志中，如果一个查询花费的时间超过这么多秒，服务器会增加Slow_queries状态变量。 如果启用了慢查询日志功能，则将该查询记录到慢查询日志文件。 此值是实时测量的，而不是CPU时间，long_query_time的最小值和默认值分别为0和10。 该值的精度可以到微秒。但 对于记录到文件的慢日志，写入内容包括微秒部分的时间。 对于记录到表的慢日志，只写入整数倍; 微秒部分被忽略(注意：经测试，从MySQL 5.7.x 版本开始计入慢查询日志表中的执行时间与计入到慢查询日志文件中的时间单位一样，包含了微妙部分，在MySQL 5.6.x及其之前的版本中计入慢查询日志表中的时间单位才是记录单位为秒的整型值。例如：5.6及其之前的版本中记录慢查询执行时间的格式为00:00:00，而在5.7及其之后的版本中记录的时间格式为00:00:00.000000)。
  * 全局，会话，动态变量，默认值10，最小值0，没有最大值限制，numeric类型。取值范围：0~无穷大

##### [1.5.7. binlog_rows_query_log_events = 1](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/binlog_rows_query_log_events)
##### 1.5.8. log_slave_updates = 1
* 将master传输过来的变更操作，再次记录成本地binlog，用于做二次复制，当做中继分发节点，但是要注意，从库中记录的这个binlog与主库中的binlog内容格式不一样，从库中的binlog包含了主库和从库的server-id，为了防止复制的循环重复执行。在GTID复制模式下，所有数据库都要开启log_slave_updates参数，是因为为了方便快速同步数据，如果涉及到切换，那么可以快速地把二进制日志进行同步（因为所有服务器都有记录完整的binlog）
  * 全局变量，只读变量，默认值为false，布尔型值
  * 注：该参数在5.7.x版本中如果关闭，备库在复制重放来自主库的事务时，每一个事务提交时都会实时更新mysql.gtid_executed表

##### [1.5.9. general_log=0](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/general_log)

##### 1.5.10. log_bin=mysql-bin
* 此变量控制是否开启对二进制日志的日志记录功能。 默认值为1（做日志记录）。 用于在会话级别临时开关binlog记录功能，如果要更改当前会话的日志记录，请更改此变量的会话值。 用户必须具有设置此变量的SUPER权限
  * 在MySQL 5.6及其之后的版本中，不可能在事务或子查询中设置@@ session.sql_log_bin。
  * 会话变量，动态变量，布尔型，默认值为ON，该变量要使得binlog记录功能生效，必须打开log_bin参数，否则就算sql_log_bin=ON也不会记录binlog。

##### 1.5.11. sql_log_bin=ON
* 此变量控制是否开启对二进制日志的日志记录功能。 默认值为1（做日志记录）。 用于在会话级别临时开关binlog记录功能，如果要更改当前会话的日志记录，请更改此变量的会话值。 用户必须具有设置此变量的SUPER权限
  * 在MySQL 5.6及其之后的版本中，不可能在事务或子查询中设置@@ session.sql_log_bin。
  * 会话变量，动态变量，布尔型，默认值为ON，该变量要使得binlog记录功能生效，必须打开log_bin参数，否则就算sql_log_bin=ON也不会记录binlog。

##### 1.5.12. log_bin_index=/data/mysql/data/mysql-bin.index
* binlog索引文件的路径+名称，索引文件中存放着binlog文件的路径和名称(log_bin如何定义路径，这个索引文件中就如何存放binlog路径，如：log_bin只定义了mysql-bin，则那么index文件中记录的就是./mysql-bin.000001这样的记录条目，如果log_bin定义的是/path/mysql-bin，则index文件中记录的就是/path/mysql-bin.000001这样的记录条目
  * 全局变量，只读变量，默认值为datadir + log_bin定义的前缀+index

##### [1.5.13. log_syslog_tag](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/log_syslog_tag)
##### 1.5.14. log_syslog=OFF
* 设置是否将错误日志输出写入syslog（在Unix和类Unix系统上）或事件日志（在Windows上）。
  * 全局变量，动态变量，布尔型值，在Unix和Unix系统上，该变量默认为OFF，在Windows上，事件日志输出默认启用，这与旧的MySQL版本一致

##### 1.5.15. log_syslog_include_pid=ON
* 在syslog中写入错误日志信息时，是否同时写入mysql server的进程ID，该变量需要在log_syslog=ON时才生效
  * 全局变量，动态变量，布尔值，默认值为ON

##### [1.5.15. log_error=/data/mysql/data/error.log](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/log_error)
##### 1.5.16. log_error_verbosity=3
* 此变量控制错误日志的详细等级，将error，warnings，note(info)消息写入错误日志中。
  * 有效值如下：
    * 1：仅记录error信息到错误日志中
    * 2：记录error和warning信息到错误日志中
    * 3：记录error、warning、note（info）信息到错误日志中
  * 全局变量，动态变量，整型值，默认值为3，5.7.2版本引入
  * PS：在5.7.2版本之前使用log_warnings系统变量

##### [1.5.17. log_warnings](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/log_warnings)
##### [1.5.18. log_output=FILE](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/log_output)
##### 1.5.19. min_examined_row_limit=0
* 当一个查询语句在存储引擎中检查的数据行数超过了这个变量设置的行数时，该语句就会被记录到慢查询中，默认情况下，该变量为0，表示不限制返回记录数量
  * 全局会话变量，动态变量，整型值，默认值为0，取值范围：32位平台为：0\~4294967295，64位平台为：0\~18446744073709551615

##### 1.5.20. log_short_format=1
* 用于控制慢查询的长度，这是mysqld的启动选项，不是系统参数，启用该参数之后，会使得慢查询日志记录更少的信息
  * mysqld启动选项，布尔型，默认值为FALSE

##### 1.5.21. log_throttle_queries_not_using_indexes=0
* 如果启用log_queries_not_using_indexes参数，则log_throttle_queries_not_using_indexes变量如果同时启用，则log_throttle_queries_not_using_indexes变量设置的值会限制每60秒内可写入慢查询日志的查询语句次数。默认值为0（默认值）表示“无限制”
  * 全局变量，动态变量，整型值，默认值为0，取值范围为int类型的有效值范围

##### 1.5.22. transaction_write_set_extraction=XXHASH64
* 定义用于生成与写入事务关联的哈希算法。 在组复制架构中，哈希值将用于分布式冲突检测和处理。所以64位系统上运行组复制架构，建议将其设置为XXHASH64，以避免不必要的哈希冲突导致用户事务认证失败回滚
  * 全局，会话变量，动态变量，枚举类型，默认值为OFF，MySQL 5.7.6版本引入，5.7.13版本之前有效值为OFF、MURMUR32，5.7.13及其之后的版本有效值为OFF、MURMUR32、XXHASH64
  * 注意：当binlog_transaction_dependency_tracking系统变量设置为WRITESET或WRITESET_SESSION值时，transaction_write_set_extraction不能修改，也不能设置为OFF，只能使用MURMUR32、XXHASH64值(MySQL 8.0.2及其以上版本默认值为XXHASH64)

##### [1.5.23. binlog_transaction_dependency_tracking=COMMIT_ORDER](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/binlog_transaction_dependency_tracking)
##### 1.5.24. binlog_transaction_dependency_history_size=25000
* 设置最近发生数据修改的事务在内存中保存的用于计算hash值的最大数据行数，达到上限之后，历史记录将被清除
  * 全局变量，动态变量，整型值，默认值为25000，取值范围为：1~1000000，MySQL 5.7.22版本引入
  * PS：请根据数据库配置高低设置 binlog_transaction_dependency_history_size，性能有富余的实例可以适当调大该参数，找到更小的 commit parent，提高备库回放并行度。内存和CPU紧张的实例最好避免在 WriteSet上消耗太多资源。binlog_transaction_dependency_history_size 过大，不光消耗内存，还会降低冲突查询的效率

#### 1.6. innodb引擎设置
##### [1.6.1. innodb_buffer_pool_size = 160G](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_buffer_pool_size)
##### [1.6.2. innodb_buffer_pool_instances = 16](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_buffer_pool_instances)
##### 1.6.3. innodb_buffer_pool_dump_at_shutdown = 1
* 如果开启该参数，停止MySQL服务时，InnoDB将InnoDB缓冲池中的热数据页列表保存到本地硬盘中，默认在共享表空间文件的路径下（innodb_data_home_dir参数定义的路径下）的ib_buffer_pool文件（innodb_buffer_pool_filename控制文件名称：默认datadir下的ib_buffer_pool，路径不可更改只可更改文件名。文件内容为文本格式，每个热数据页对应一行记录，格式为tablespace_id, page_id）
  * 全局变量，动态变量，布尔型值，在5.6.x版本中默认关闭，在5.7.6及其之前的5.7.x版本中默认关闭，在5.7.7及其之后的版本中，默认开启
  * PS：当innodb_fast_shutdown设置为大于1时，在关闭MySQL会导致无法导出ib_buffer_pool文件，即使参数innodb_buffer_pool_dump_at_shutdown的默认值为ON也不行，这个时候要导出ib_buffer_pool文件，要么使用set global innodb_buffer_pool_dump_now=ON手动触发导出，要么set global innodb_fast_shutdown=1或者0，再关闭MySQL，否则无法自动导出ib_buffer_pool这个文件，在下次启动时会导致加载这个文件报错：[ERROR] InnoDB: Cannot open '/data/mysqldata3306241/innodb_ts/ib_buffer_pool' for reading: No such file or directory

##### 1.6.4. innodb_buffer_pool_load_at_startup = 1
* 如果在my.cnf中设置为ON，则就会在mysqld启动之后，重新加载缓冲池热数据页列表ib_buffer_pool文件
  * 全局变量，只读变量，布尔型值，5.6.x、5.7.6及其之前的的版本默认为OFF，5.7.7及其之后的版本默认为ON

##### [1.6.5. innodb_io_capacity = 10000](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_io_capacity)
##### [1.6.6. innodb_flush_method = O_DIRECT](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_flush_method)
##### [1.6.7. innodb_file_format = Barracuda](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_file_format)
##### 1.6.8. innodb_flush_neighbors = 0
* 开启与关闭刷新邻接页功能（buffer pool中相对于磁盘上相同的区中的脏页），默认为1，可动态修改，枚举类型。对于传统机械磁盘建议设置为1即启用，对于SSD则建议设置为0即关闭。此外还有一个为2的值，该值也同样刷新邻接页，但不要求在同一个区中的脏页是连续的。而1是要求buffer pool中相对于磁盘上相同的区之外，还要求在同一个区中是连续的

##### [1.6.9. innodb_log_file_size = 17179869184](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_log_file_size)
##### 1.6.10. innodb_log_files_in_group = 2
* 设置redo log日志组中有多少个redo log文件，全局变量，只读变量，默认值且也是推荐值为2，最大值为100，最小值也为2，整型值。

##### 1.6.11. innodb_purge_threads = 4
* 控制purge线程是否独立出主线程，开启多少个独立的purge线程，如果CPU核心数比较多且磁盘性能比较高，可适当修改上面几个参数。
  * 全局变量，只读变量，5.6.4及其之前的版本默认值为0，5.6.5开始的版本默认值为1，最大值为32，整型值。
  * 设置多个独立purge线程时，有助于提高DML多表操作的效率。以及减少innodb内部的资源争用。

##### [1.6.12. innodb_thread_concurrency = 64](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_thread_concurrency)
##### 1.6.13. innodb_write_io_threads = 16
* 控制innodb内部写线程数量参数，全局变量，只读变量，默认值为4，最小值为1，最大值为64
  * 在一台机器上跑多实例的时候，要注意操作系统的aio-max-nr设置限制。如果被限制时，要么增大操作系统的这个值，要么减少my.cnf中的配置
  * 另外，binlog的刷新也是使用这个线程，特别是sync_binlog=1时也要把这个参数加一

##### 1.6.14. innodb_read_io_threads = 16
* 控制innodb内部读线程数量参数，全局变量，只读变量，默认值为4，最小值为1，最大值为64

##### 1.6.15. innodb_file_per_table = 1
* 设置innodb表是否使用独立表空间，如果设置为1，表示使用独立表空间，每个表的表数据、索引信息、插入缓冲bitmap在独立表空间里存放，但是表的元数据、undo log、插入缓冲等等还是保存在共享表空间里
  * 全局变量，动态变量（如果动态修改，立即对所有的连接生效，动态修改需要有super权限），5.6.5及其之前的版本默认为OFF，5.6.6及其之后的版本默认为ON，当为OFF时，所有的表的数据和索引都存放在共享表空间， 共享表空间增大之后无法收缩(5.7.x版本可以自动收缩)

##### [1.6.16. innodb_autoinc_lock_mode = 2](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_autoinc_lock_mode)
##### 1.6.17. innodb_open_files=4096
* innodb引擎限制一次打开表空间文件.ibd的文件描述符数量，只在使用独立表空间时才有用，范围10~4294967295
  * 全局变量，只读变量，5.6.6之后的版本默认为-1,表示根据实际打开数量自动设置（自动计算规则：如果innodb_file_per_table没有打开，则默认值为300，如果打开了，则以innodb_open_files与table_open_cache中的较大值为准）。5.6.5及其之前的版本默认为300。
  * 该值仅用于限制innodb表空间.ibd文件的描述符数量，不影响table cache的数量，增大这个变量需要注意同时修改server层的变量open_files_limit=num（只读变量），这个参数为系统级别的文件句柄限制参数，由于每个session操作数据库表时都要占用文件描述符，数据库连接本身也要占用文件描述符，因此如果手动指定innodb_open_files参数时，还需要注意并发连接数量open_files_limit的大小设置

##### 1.6.18. innodb_adaptive_hash_index=ON
* 控制innodb自适应哈希索引特性是否开启参数，全局变量，动态变量（修改需要有super权限），默认为ON，布尔型值。开启时，会在内存中把热点数据对应的B树索引在内存中映射到一个hash表中，这样可以加快热点数据的查询
  * 禁用自适应散列索引会立即清空hash散列表。当散列表被清空时，正常操作可以继续，但正在使用hash散列表的查询立即直接访问B树索引。当重新启用自适应hash散列索引时，又会在内存中把热点数据对应的B树索引在内存中重新映射到一个hash表中

##### [1.6.19. innodb_data_file_path=ibdata1:20M:autoextend](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_data_file_path)
##### 1.6.20. innodb_log_group_home_dir=.
* 设置日志组文件路径和文件名称，全局变量，只读变量，默认为datadir+ib_logfileN

##### 1.6.21. innodb_doublewrite=ON
* 控制Innodb双写缓冲的开关的变量，因为双写缓冲是对连续磁盘空间的顺序写，因此开启双写缓冲对性能的影响不太大（但刷数据的流量会增加一半），对于要求高性能，又能容忍极端情况下可以丢失少量数据的应用，可以在配置文件中增加innodb_doublewrite=0来关闭双写缓冲
 * 全局变量，只读变量，默认值为ON，布尔型值

##### [1.6.22. innodb_fast_shutdown=1](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_fast_shutdown)
##### [1.6.23. innodb_flush_log_at_trx_commit=1](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_flush_log_at_trx_commit)
##### [1.6.24. innodb_force_recovery=0](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_force_recovery)
##### 1.6.25. innodb_lock_wait_timeout=50
* innodb事务请求行锁的超时时间限制参数
  * 全局，会话，动态变量（修改需要super权限），默认值为50，代表50S，最小值为1，整型值。当发生锁等待超时时，mysql数据库会抛出一个1205的错误。
  * 超时回滚时，如果innodb_rollback_on_timeout参数设置为OFF，则被回滚的事务不会回滚数据（除非你断开连接或者手动执行rollback语句），如果innodb_rollback_on_timeout参数设置为ON，则会在超时回滚时把整个事务的数据一起回滚掉
  * innodb_lock_wait_timeout仅适用于InnoDB行锁。 MySQL表锁在InnoDB中不会发生，并且此超时不适用于等待表锁
  * 锁等待超时值不适用于死锁，因为InnoDB会立即检测到它们并回滚其中一个死锁事务


##### [1.6.26. innodb_locks_unsafe_for_binlog=OFF](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_locks_unsafe_for_binlog)
##### 1.6.27. innodb_max_dirty_pages_pct=50
* 设置buffer pool中的最大脏页比例，innodb会尝试刷新脏页，以使得buffer pool中的脏页比例不高于这个比例
  * innodb_max_dirty_pages_pct设置只是建立了刷新活动的目标。 但它不影响刷新的速率。 有关管理刷新速率的信息，请参见第14.6.3.5节“配置InnoDB缓冲池刷新”。
  * 全局变量，动态变量，默认值为75表示75%，最小值为0，最大值为99，numeric类型

##### [1.6.28. innodb_max_dirty_pages_pct_lwm=0](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_max_dirty_pages_pct_lwm)
##### 1.6.29. innodb_rollback_on_timeout=ON
* 用来设置是否在等待超时后对进行中的事务进行回滚操作（只读变量），默认是OFF，代表不回滚。
  * 全局变量，只读变量，布尔型，默认值为OFF
  * 注意：要牢记，在默认情况下,innodb不会回滚超时引发的错误异常，其实innodb存储引擎大部分情况下都不会对异常进行回滚。另外，即时该参数设置为ON，使用start transaction;和begin;语句显式开启的事务，也不会受该参数的影响，显式开启的事务必须使用commit和rollback语句显式地提交和回滚。

##### 1.6.30. innodb_sort_buffer_size=1048576
* 用于控制innodb表在创建索引索引期间对数据排序的排序缓冲区的大小（指定的大小定义了读入内存进行内部排序，然后写入磁盘的数据量，这个过程被称为“运行”。在合并阶段期间，读入并合并指定大小的缓冲数据大小。设置越大，运行和合并的操作就越少）
  * 此排序区域仅用于在创建索引期间进行合并排序，而不是在以后的索引维护操作期间使用。索引创建完成时释放缓冲区
  * 此选项的值还控制在online DDL操作期间，同时并发产生的DML操作记录日志的临时日志文件大小
  * 全局变量，只读变量，5.6.5版本默认值为1M，最大值为64M。5.6.4版本开始支持，在这个版本之前这个buffer的大小被硬编码为1M大小

##### [1.6.31. innodb_support_xa=ON](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_support_xa)
##### 1.6.32. innodb_buffer_pool_dump_now=OFF
* 立即记录缓存在InnoDB缓冲池中的页面到datadir下的ib_buffer_pool文件中。 通常与innodb_buffer_pool load_now结合使用
  * 全局变量，动态变量，布尔型值，默认值为OFF

##### 1.6.33. innodb_buffer_pool_dump_pct=25
* 指定要读取并转储的每个缓冲池最近使用的页面的百分比。例如，如果有4个缓冲池，每个缓冲池有100页，innodb_buffer_pool_dump_pct设置为25，则每个缓冲池中最近使用的25个页面将被转储。
  * 全局变量，动态变量，整型值，5.7.2版本引入，5.7.6及其之前的版本默认值为100，5.7.7及其之后的版本默认为25，取值范围为：1~100，单位是百分比

##### 1.6.34. innodb_buffer_pool_filename=ib_buffer_pool
* 保存由innodb_buffer_pool_dump_at_shutdown或innodb_buffer_pool_dump_now参数触发的导出buffer pool时生成的表空间ID和页面ID列表的文件的名称。 表空间ID和页面ID以格式"space，page_id"代表一个页为一行保存。 默认情况下，文件名为ib_buffer_pool，位于InnoDB数据目录中。 
  * 全局变量，动态变量，file name类型，默认值为ib_buffer_pool，可以使用SET语句在运行时指定文件名：SET GLOBAL innodb_buffer_pool_filename ='file_name'; 您还可以在启动时，指定启动选项或MySQL配置文件中指定文件名。 如果是在启动时使用启动选项指定文件名，则该文件必须事先存在，否则InnoDB将返回提示没有这样的文件或目录的启动错误。

##### 1.6.35. innodb_buffer_pool_load_at_startup=ON
* 在MySQL服务器启动时，InnoDB缓冲池通过加载之前停止mysql时保存的buffer pool中的热点数据页面列表文件ib_buffer_pool，以尽快恢复mysql的最佳查询性能，通常与innodb_buffer_pool_dump_at_shutdown组合使用（停止时需要先使用这个参数导出buffer pool中的页列表生成ib_buffer_pool文件）
  * 全局变量，只读变量，布尔型值，5.6.x、5.7.6及其之前的的版本默认为OFF，5.7.7及其之后的版本默认为ON

##### 1.6.36. innodb_buffer_pool_load_now=OFF
* 立即载入datadir下的ib_buffer_pool文件中的页面到缓冲池中，将热点数据页立即加载到buffer pool中，以迅速恢复数据库的最佳性能
  * 全局变量，动态变量，布尔型值，默认值为OFF

##### 1.6.37. innodb_buffer_pool_load_abort=OFF
* 中断由innodb_buffer_pool_load_at_startup或innodb_buffer_pool_load_now触发的加载InnoDB缓冲池内容（ib_buffer_pool文件）的恢复过程
  * 全局变量，动态变量，布尔型值，默认值为OFF

##### 1.6.38. innodb_print_all_deadlocks=OFF
* 设置是否将死锁信息记录到错误日志中。默认情况下，死锁信息只能通过show engine innodb status语句查看，且该语句中只记录了最后一次死锁信息，如果后续再发生死锁，前一次的死锁信息将被覆盖。
  * 全局，动态变量，布尔型，默认值为OFF，5.6.2中引入
  * 注意：生产环境不建议一直打开，否则错误日志将变得越来越大。建议只在需要排查死锁问题的时候动态打开，问题排查之后关闭。

##### 1.6.39. innodb_status_output=OFF
* 启用或禁用标准InnoDB monitor的周期性输出。 与innodb_status_output_locks组合使用以启用或禁用InnoDB Lock Monitor的周期性输出。
  * 对应着创建innodb_monitor表的功能，该功能已经不建议使用，在5.7.x版本中已废弃。
  * 开启与关闭该参数需要有process权限。
  * 全局，动态变量，布尔型，默认值为OFF，5.6.16版本引入
  * 注意：生产环境不建议一直打开，否则错误日志将变得越来越大。建议只在需要排查相关问题的时候动态打开，问题排查之后关闭。

##### 1.6.40. innodb_status_output_locks=OFF
* 启用或禁用InnoDB Lock Monitor。 启用后，InnoDB Lock Monitor将在SHOW ENGINE INNODB STATUS输出中打印有关lock的其他信息，并将定期输出打印到MySQL错误日志中。 InnoDB Lock Monitor的定期输出将合并到标准InnoDB Monitor中输出作为其中的一部分打印出来。 因此，必须启用标准InnoDB Monitor才能使InnoDB Lock Monitor定期向MySQL错误日志打印数据
  * 该功能对应着创建innodb_lock_monitor表的功能，该功能已经不建议使用，在5.7.x版本中已废弃。
  * 全局，动态变量，布尔型，默认值为OFF，5.6.16版本引入
  * 注意：生产环境不建议一直打开，否则错误日志将变得越来越大。建议只在需要排查锁问题的时候动态打开，问题排查之后关闭。

##### [1.6.41. innodb_table_locks=ON](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_table_locks)
##### [1.6.42. innodb_strict_mode=ON](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_strict_mode)
##### [1.6.43. innodb_undo_log_truncate=OFF](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_undo_log_truncate)
##### 1.6.44. innodb_undo_directory=./
* 设置独立与系统表空间的undo logs文件存放路径，如果设置为相对路径，通常用于将undo日志放在不同的存储设备上。 需要与innodb_undo_logs和innodb_undo_tablespaces一起使用才生效。
  * 全局变量，只读变量，directory name类型，5.6.3引入，5.6.x版本中默认值为 . 号，代表datadir目录，5.7.7及其之前的5.7.x版本也默认为 . 号，5.7.8及其之后的版本中没有默认值（它为NULL，但是show variables出来是一个./值）。 如果未指定路径，则在datadir定义的MySQL数据目录中创建undo表空间

##### [1.6.45. innodb_undo_logs=128](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_undo_logs)
##### [1.6.46. innodb_undo_tablespaces=0](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_undo_tablespaces)
##### [1.6.47. innodb_stats_method=nulls_equal](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_stats_method)
##### 1.6.48. innodb_stats_auto_recalc=ON
* innodb引擎表中的数据发生显着变化后会自动重新计算持久性统计信息。触发阈值是表中行数据的10％发生了变化。要使得自动更新持久化统计信息生效，必须启用innodb_stats_persistent系统参数，启用innodb_stats_persistent之后所有表的统计信息都会自动重新计算，当然在innodb_stats_persistent变量未启用时，可以显式通过在CREATE TABLE或ALTER TABLE语句中指定STATS_PERSISTENT = 1来指定表需要执行自动统计信息重新计算。采样生成统计信息的采样页数由innodb_stats_persistent_sample_pages系统参数控制
  * 全局变量，动态变量，布尔值，默认值为ON

##### [1.6.49. innodb_stats_include_delete_marked=OFF](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_stats_include_delete_marked)
##### [1.6.50. innodb_stats_on_metadata=OFF](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_stats_on_metadata)
##### [1.6.51. innodb_stats_persistent=ON](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_stats_persistent)
##### [1.6.52. innodb_stats_persistent_sample_pages=20](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_stats_persistent_sample_pages)
##### [1.6.53. innodb_stats_transient_sample_pages=8](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_stats_transient_sample_pages)
##### [1.6.54. innodb_page_size=16384](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_page_size)
##### [1.6.55. innodb_page_cleaners=1](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_page_cleaners)
##### 1.6.56. innodb_deadlock_detect=ON
* 此系统参数用于控释是否禁用死锁检测。
  * 在高并发系统上，当许多线程等待同一个锁时，死锁检测可能导致速度减慢。有时，禁用死锁检测可能会加快多线程并发访问速度，并且在发生死锁时依靠innodb_lock_wait_timeout系统参数设置进行事务回滚（事务获取锁超过这个时间时，发生的超时回滚，可能还需要打开参数innodb_rollback_on_timeout=ON）
  * 全局变量，动态变量，布尔型，默认值为ON

##### [1.6.57. innodb_change_buffering=all](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_change_buffering)
##### 1.6.58. innodb_max_undo_log_size=1073741824
* 定义undo log表空间触发自动收缩的触发阈值大小。如果undo表空间超过该阈值，则当启用innodb_undo_log_truncate启用时，超过该阀值大小的undo logs文件被标记为可以truncate
  * 全局变量，动态变量，整型值，默认值为1024 MiB（1073741824 bytes），最小值为10M，取值范围为：10485760~2**64-1字节，5.7.5版本引入

##### 1.6.59. innodb_purge_rseg_truncate_frequency=128
* 定义purge线程的清除系统释放回滚段的频率，undo log表空间在其对应的回滚段被释放之前是不能被回收的。默认情况下，清除系统会在回滚段被调用128次之后执行一次释放回滚段操作（回滚段默认为128个，用完了需要释放不需要的回滚段）， 减少innodb_purge_rseg_truncate_frequency值会增加清除线程释放回滚段的频率，innodb_purge_rseg_truncate_frequency在innodb_undo_log_truncate为ON时才生效，用于配合innodb_undo_log_truncate变量以怎样的频率来做undo log的自动回收。
  * 全局变量，动态变量，整型值，取值范围为：1~128，默认值为128，5.7.5版本引入


##### [1.6.60. innodb_purge_batch_size=300](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_purge_batch_size)
##### [1.6.61. innodb_max_purge_lag=0](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_max_purge_lag)
##### 1.6.62. innodb_max_purge_lag_delay=0
* 指定由innodb_max_purge_lag系统参数指定阀值触发的延迟执行后的最大延迟时间（以毫秒为单位）。 非零值表示延迟指定值大小的时间之后不再延迟DML操作，对比值是基于innodb_max_purge_lag的值的公式计算出的延迟周期的上限。 默认为零表示延迟时间间隔没有上限
  * 全局变量，动态变量，整型值，默认值为0，最小值为0，无最大上限

##### [1.6.63. innodb_default_row_format=dynamic](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_default_row_format)
##### 1.6.64. innodb_flush_sync=ON
* 开启该参数时，在做checkpoint时，发生IO突增时，回忽略innodb_io_capacity设置的值，即全速IO做checkpoint
  * 全局变量，动态变量，布尔型，默认值为ON，5.7.8版本引入

##### 1.6.65. innodb_numa_interleave=ON
* 控制是否启用NUMA交错内存策略来分配InnoDB缓冲池。当启用innodb_numa_interleave时，对于mysqld进程，NUMA内存策略设置为MPOL_INTERLEAVE，在分配InnoDB缓冲池之后，NUMA内存策略设置为MPOL_DEFAULT。 要使innodb_numa_interleave选项，默认情况下二进制包里边是没有编译进这个参数的。也就是说，要使用这个系统参数，MySQL必须在支持NUMA的Linux系统上指定NUMA选项进行编译，以支持该选项
  * 从MySQL 5.7.17开始，使用CMake编译时会基于当前平台是否支持NUMA来自动设置默认的WITH_NUMA值
  * 全局变量，只读变量，布尔型，默认值为OFF，5.6.27版本引入

##### [1.6.66. innodb_read_only=OFF](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_read_only)
##### 1.6.67. innodb_online_alter_log_max_size=134217728
* 指定在InnoDB表 online DDL操作期间用于保存并行DML操作数据的临时日志文件大小的上限
  * 每个表索引的创建和表的online DDL操作中都会各自产生一个单独的日志文件。 此日志文件保存在DDL操作期间对表的update，delete，insert操作的数据。临时日志文件在需要时可以通过配置参数innodb_sort_buffer_size的值进行扩展，直到innodb_online_alter_log_max_size指定的最大值。 如果临时日志文件超过innodb_online_alter_log_max_size参数指定的最大大小，则ALTER TABLE操作将返回失败，并且在ALTER TABLE操作期间所有未提交的并发DML操作的数据都将被回滚。因此，如果确定在DDL期间有比较大量的DML，可以对应调整该参数的值，但要注意，加到该参数的值也延长了DDL操作结束时应用这些DML的时间，在应用这些DML时表会被锁定
  * 全局变量，动态变量，默认值为134217728字节（128M），整型值，取值范围为：65536~2**64-1

##### [1.6.68. innodb_tmpdir='/path/'](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_tmpdir)
##### 1.6.69. innodb_change_buffer_max_size=25
* 控制在buffer pool size中用于change buffer的内存比例，如果你DML操作频繁而select少，那么你可能需要调整这个比例值以优化IO操作
  * 全局变量，动态变量，整型值，默认值为25，取值范围0~50

##### 1.6.70. innodb_log_buffer_size=128M
* InnoDB redo log日志文件的缓冲区大小（以字节为单位）。在引入32k和64k innodb_page_size值，默认值从8MB更改为16MB。 较大的日志缓冲区可以使大型事务运行时缓存更多的日志内容，而不是必须在事务提交之前将日志内容写入磁盘。 因此，如果您有更新，插入或删除操作多行的事务，使用较大的日志缓冲区可以节省更多的磁盘I/O
  * 全局变量，只读变量，整型值，取值范围：5.7.5之前版本为262144~4294967295字节，默认值为8388608（8M），5.7.6之后的版本为1048576~4294967295字节，默认为16777216（16M）

#### 1.7. 复制设置
##### [1.7.1. master_info_repository = TABLE](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/master_info_repository)
##### [1.7.2. sync_master_info=10000](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/sync_master_info)
##### 1.7.3. sync_relay_log=10000
* 控制IO线程读取主库binlog往relay log中写了多少个events的时候就调用fdatasync()把binlog数据同步到relay log磁盘文件中，如果设置为0，则表示等到操作系统刷新到磁盘。
  * 全局变量，动态变量，默认值为10000，整型值，如果relay_log_recovery参数没有开启的话，则建议设置为1来保证IO线程读取的主库binlog数据能实时存盘到relay log文件中，以保证主从复制的正常运行。

##### [1.7.4. relay_log_info_repository = TABLE](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/relay_log_info_repository)
##### [1.7.5. sync_relay_log_info=10000](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/sync_relay_log_info)
##### [1.7.6. relay_log_recovery = 1](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/relay_log_recovery)
##### [1.7.7. sync_binlog = 1](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/sync_binlog)
##### [1.7.8. gtid_mode = on](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/gtid_mode)
##### [1.7.9. enforce_gtid_consistency = 1](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/enforce_gtid_consistency)
##### [1.7.10. binlog_format = ROW](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/binlog_format)
##### [1.7.11. max_binlog_size=512M](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/max_binlog_size)
##### [1.7.12. slave_parallel_workers=0](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/slave_parallel_workers)
##### [1.7.13. binlog_row_image=minimal](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/binlog_row_image)
##### 1.7.14. max_binlog_cache_size=4G
* 设置事务语句的总的最大binlog缓存大小，最小值为4096.最大可能值为16EB（exabytes），默认值为最大值，全局变量，动态变量，整型值。 最大推荐值为4GB; 这是由于MySQL目前二进制日志的position不能大于4GB
  * 全局变量，动态变量，整型值，取值范围：4096~18446744073709551615（4K~16EB），默认值为最大值

#####[ 1.7.15. binlog_cache_size=32K](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/binlog_cache_size)
##### 1.7.16. binlog_stmt_cache_size=32K
* 设置非事务语句的binlog cache大小。 如果server支持事务性存储引擎，并且启用了二进制日志（--log-bin选项），则为每个客户端分配独立的事务和非事务语句binlog高速缓存（所有客户端的总的非事务语句binlog cache大小由变量max_binlog_stmt_cache_size控制，如果超过这个大小时会报错）。 如果在事务期间经常使用大的非事务性语句，则可以增加此高速缓存大小以获得更好的性能。 观察Binlog_stmt_cache_use和Binlog_stmt_cache_disk_use状态变量的大小，如果Binlog_stmt_cache_disk_use经常被使用到，则可以调整此变量的大小。 
  * 全局变量，动态变量，默认值为32K，整型值

##### 1.7.17. max_binlog_stmt_cache_size=4G
* 与max_binlog_cache_size作用类似，但是限制非事务语句总的binlog cache大小

##### [1.7.18. slave_parallel_type=LOGICAL_CLOCK](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/slave_parallel_type)
##### [1.7.19. slave_rows_search_algorithms='INDEX_SCAN,HASH_SCAN'](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/slave_rows_search_algorithms)
##### 1.7.20. binlog-row-event-max-size=N
* 控制row格式下，binlog event的最大大小，单位字节
  * 该选项为mysqld启动选项，并不是系统变量，整型类型，默认值为8192字节，最小值256字节，大于256的值需要是256字节的倍数。当行event的大小大于此值时会被分割为这个启动选项指定的大小

##### 1.7.21. binlog_group_commit_sync_delay=0
* 控制在将二进制日志文件同步到磁盘之前等待多少微秒以把事务合并到一个binlog group中一次性提交。 默认情况下，binlog-group-commit-sync-delay设置为0，表示没有延迟。 将binlog-group-commit-sync-delay设置为N时，可使更多的事务一次同步到磁盘，从而缩短了提交一组事务的总时间，因为较大的组提交能够减少磁盘IO，也能够减少提交事务消耗的总时间，适当调整该参数的值，可以提高从库并行复制性能，而不会影响主库的吞吐量和性能
  * 全局变量，动态变量，整型值，默认值为0，最大值为1000000，单位毫秒，表示1000S，5.7.5版本引入

##### 1.7.22. binlog_group_commit_sync_no_delay_count=0
* 在binlog-group-commit-sync-delay指定的延迟时间之内，一次组提交允许等待的最大事务数量，达到该参数指定的事务数量即进行组提交，不会再进行等待。 如果binlog-group-commit-sync-delay设置为0，则此选项不起作用
  * 全局变量，动态变量，整型值，默认值为0，最大值为1000000，表示最大只允许等待1000000个事务合并到一个提交组里。5.7.5版本引入

##### [1.7.23. slave_preserve_commit_order=0](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/slave_preserve_commit_order)
##### 1.7.24. log_bin_trust_function_creators=1
* 用于控制MySQL对存储函数和触发器创建的限制
  * 全局变量，动态变量，布尔型值，默认值为0，表示在开启了log_bin参数的主库上，对于可能会造成数据改变的存储过程、函数和触发器不允许创建，主库在创建可能会造成数据改变的存储过程、函数和触发器时可能会报错误（Error Code: 1418. This function has none of DETERMINISTIC, NO SQL, or READS SQL DATA in its declaration and binary logging is enabled (you *might* want to use the less safe log_bin_trust_function_creators variable），因为备库在重放时可能造成主备数据不一致，如果确定不会改变数据，那么可以在创建存储过程和触发器的时候使用READS SQL DATA FUNCTION关键字来明确的告知MySQL服务器这个存储过程、函数和函数不会修改数据，因此可以在开启了log-bin的服务器上安全的创建并被复制到开启了log-bin的slave上。但是，如果slave复制重放存储过程、函数和触发器时可能会因为没有权限而无法执行（binlog中可能记录如：DEFINER=`root`@`%` 、DEFINER=`sspdbexecuter`@`localhost`的格式，slave重放时可能因为没有这个用户而没有权限执行）。可以设置该参数为1来解决上述的两个报错问题。

##### 1.7.25. log_bin_use_v1_row_events=0
* MySQL 5.6.6之后的版本使用V2版本的binlog row events，MySQL 5.6.6之前的MySQL Server版本不能读取。 将此选项设置为1时mysqld使用V1版本的binlog row events来记录二进制日志，在mysql5.6.6之前V1是唯一的binlog row events版本，将-log-bin-use-v1-row-events设置为0（默认值）时mysqld使用V2的binlog row events记录二进制日志
  * 全局变量，只读变量，布尔型，默认值为OFF。

##### [1.7.26. binlog_checksum=CRC32](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/binlog_checksum)
##### 1.7.27. master_verify_checksum=OFF
* master_verify_checksum默认是禁用的; 如果启用，则主库使用二进制日志中的事件长度来验证事件，以便从库从二进制日志读取完整的事件（从库也需要同时使用参数slave_sql_verify_checksum=ON来打开校验checksum的功能），此时，如果读取到checksum不匹配的events时就会报错终止复制
  * 全局变量，动态变量，布尔型，默认值为OFF

##### 1.7.28. binlog_error_action=IGNORE_ERROR
* 控制当服务器无法写入二进制日志时如何处理，这可能会导致主库日志变得不一致，并且从库复制不同步。5.6.22以前的版本使用名为binlogging_impossible_mode的变量表示这个功能，5.6.22开始更名为binlog_error_action。
  * 在MySQL 5.6中，binlog_error_action的默认值为IGNORE_ERROR，这意味着服务器记录错误，暂停日志记录并继续执行更新; 这是为了提供与旧版本的MySQL服务器的向后兼容性。 将此变量设置为ABORT_SERVER会使服务器在无法写入二进制日志时停止日志记录并关闭服务器; 这是建议的设置，特别是在复杂的复杂环境中
  * 全局，会话，动态变量，枚举类型，默认值为IGNORE_ERROR（5.7.7开始默认值为ABORT_SERVER），可选值有：ABORT_SERVER，设置为IGNORE_ERROR时可能在server无法写入binlog主库继续更新导致主从数据不一致

##### 1.7.29. slave_net_timeout=60
* 备库等待主库发送数据的超时时间，如果超过这个时间主库还未发送任何消息，则从库人为主库的master/slave连接已经断开了，开始尝试重连操作，重连操作的间隔时间以及重试次数由change master的MASTER_CONNECT_RETRY和MASTER_RETRY_COUNT另个参数在做change master语句的时候指定的。该指定值同时会记录到mysql.slave_master_info表的Connect_retry和Retry_count字段中
  * 全局变量，动态变量，整型值，最小值为1，5.7.7之前的版本默认值为3600，5.7.7及其之后的版本默认值为60，单位为秒

##### [1.7.30. server_id=N](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/server_id)
##### 1.7.31. relay_log_purge=ON
* 设置是否在sql线程重放完relay log之后，把对应的重放完的relay log自动清理掉，因为对于从库来讲，重放完的relay log代表着对应的数据已经写到数据文件中。
  * 全局变量，动态变量，布尔型，默认值为true

##### 1.7.32. relay_log_index=/data/mysql/data/localhost-relay-bin.index
* 中继日志的索引文件名称和路径，与log_bin_index类似。在5.7.x及其之后的版本中，表示默认复制通道中的中继日志的索引文件名称和路径
  * 全局变量，只读变量，file name类型，默认值需要看relay_log系统变量如何设置，如果relay_log显式设置且是带路径的，那么relay_log_index默认值为relay_log指定值+.index，如果relay_log显式设置但是未带路径，那么relay_log_index默认值为datadir+relay_log指定值+.index，如果relay_log_index未指定，那么默认值为datadir+*host_name*-relay-bin.index，实际上从mysql5.6.2版本开始，mysql内部生成了一个变量relay_log_basename，从结果上看，如果使用了主备复制，那么relay_log_index值总是为relay_log_basename+.index

##### [1.7.33. relay_log=relay_log](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/relay_log)
##### 1.7.34. relay_log_basename=/data/mysql/data/localhost-relay-bin
* 保存中继日志文件的完整路径
  * 全局变量，只读变量，file name类型，默认值为datadir + '/' + hostname + '-relay-bin'，如果relay_log变量指定了值而没有指定路径，那么该变量的值自动变更为datadir+relay_log指定值，如果relay_log指定了值且带有路径，那么该变量的值自动变更为与relay_log值相同

##### [1.7.35. gtid_next=AUTOMATIC](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/gtid_next)
##### 1.7.36. slave_load_tmpdir=/home/mysql/data/mysqldata1/tmpdir
* 从库创建临时文件的目录的名称。当从库SQL线程复制LOAD DATA INFILE语句时，它会从中继日志加载的文件内容并提取出来存放到一个临时文件中，然后再将其加载到从库的数据表中。如果load data语句主库上提交一个很大的文件，则从库上生成的临时文件也会很大。因此，建议使用此选项指定这个临时文件的存放目录到一个拥有足够可用空间的文件系统中，在这种情况下，中继日志也会很大，所以您可能也需要使用--relay-log选项将中继日志放在与该临时相同的文件系统中
  * 全局变量，只读变量，directory name类型，默认值与tmpdir相同
  * PS：此选项指定的目录应该位于基于磁盘的文件系统（而不是基于内存的文件系统）中，因为用于复制LOAD DATA INFILE的临时文件必须能够在机库中持久化，一边从库重新启动之后能够继续运行以保证主备数据的一致性。该目录不能位于操作系统重启可能执行清理操作的路径下。

##### [1.7.37. gtid_purged='af9c79b8-fb3f-11e5-93df-000c295e08a0:1-11978'](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/gtid_purged)
##### [1.7.38. binlog_gtid_simple_recovery=ON](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/binlog_gtid_simple_recovery)
##### [1.7.39. gtid_executed='799ef59c-4126-11e7-83ce-00163e407cfb:1-122471'](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/gtid_executed)
##### [1.7.40. gtid_executed_compression_period=1000](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/gtid_executed_compression_period)
##### 1.7.41. gtid_owned=''
* 此变量保存的GTID集合值取决于其作用范围，当使用会话级别查看时，该变量显示包含该客户端的所有GTID集合; 当使用全局级别查看时，该变量显示server中所有的GTID集合
  * 通常情况下该变量的会话，全局级别都为空串
  * 全局，会话，只读变量，字符串类型

##### [1.7.42. binlog_order_commits=ON](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/binlog_order_commits)

#### 1.8. 半同步复制设置
##### 1.8.1. rpl_semi_sync_master=semisync_master.so
* 指定半同步复制在master上使用的库文件名称，不需要使用路径，该参数为mysqld启动参数，并非system variables，在my.cnf中不需要指定，只需要在安装插件库时使用INSTALL PLUGIN rpl_semi_sync_master SONAME 'semisync_master.so';语句安装过这个库即可。

##### 1.8.2. rpl_semi_sync_master_enabled = 1
* 是否在主库上启用半同步复制插件，如果开启，则需要主库上已经安装了semisync_master.so插件库
  * 全局变量，动态变量，默认值为OFF，布尔型值

##### 1.8.3. rpl_semi_sync_master_timeout = 3000
* 当参数rpl_semi_sync_master_enabled 开启时，该参数控制主库使用半同步复制机制把binlog发送到slave之后，等待从库ACK接收确认包的时间，如果在这个超时时间之内收到slave的接收确认包，则继续使用半同步复制机制同步下一个事务的binlog到从库，如果在这个超时时间之内未收到任何slave的接收确认包，则主库自动切换为异步复制。
  * 全局变量，动态变量，默认为10000，表示10S（10000毫秒），整型值。

##### [1.8.4. rpl_semi_sync_master_trace_level=32](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/rpl_semi_sync_master_trace_level)
##### [1.8.5. rpl_semi_sync_master_wait_no_slave=ON](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/rpl_semi_sync_master_wait_no_slave)
##### 1.8.6. rpl_semi_sync_slave=semisync_slave.so
* 指定半同步复制在slave上使用的库文件名称，不需要使用路径，该参数为mysqld启动参数，并非system variables，在my.cnf中不需要指定，只需要在安装插件库时使用INSTALL PLUGIN rpl_semi_sync_slave SONAME 'semisync_slave.so';语句安装过这个库即可。

##### 1.8.7. rpl_semi_sync_slave_enabled = 1
* 是否在从库上启用半同步复制插件，如果开启，则需要从库上已经安装了semisync_slave.so插件库
  * 全局变量，动态变量，默认值为OFF，布尔型值

##### 1.8.8. rpl_semi_sync_slave_trace_level=32
* 参考主库的rpl_semi_sync_master_trace_level参数解释部分

##### 1.8.9. rpl_semi_sync_master_wait_for_slave_count=1
* 主库需要接收到都少个从库的ACK确认之后，主库的事务才进行提交。即，主库在继续提交事务操作之前，每个事务必须接收到的从库ACK确认数量。 默认情况下，rpl_semi_sync_master_wait_for_slave_count为1，意味着在接收到单个从库ACK确认之后，半同步复制将继续进行。设置为最小值1时性能最好。  如果rpl_semi_sync_master_wait_for_slave_count为大于1，则大于1个从库必须在由rpl_semi_sync_master_timeout配置的超时期限之前确认事务的接收，以便可以持续保持半同步复制模式。 如果不满足这个参数定义的从库个数在超时期间内给主库ACK确认事务，则主库将降级为异步复制。 注意 此行为也取决于rpl_semi_sync_master_wait_no_slave 设置，详情参考rpl_semi_sync_master_wait_no_slave 
  * 全局变量，动态变量，整型值，最小值为1，最大值为65535，默认值为1。5.7.3版本引入

##### [1.8.10. rpl_semi_sync_master_wait_point=AFTER_SYNC](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/rpl_semi_sync_master_wait_point)

#### 1.9. performance_schema设置
##### [1.9.1. performance_schema=OFF](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema)
##### [1.9.2. max_digest_length=1024](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/max_digest_length)
##### 1.9.3. performance_schema_max_digest_length=1024
* 用于控制标准化形式的SQL语句文本在存入performance_schema时的限制长度，该变量与max_digest_length变量相关
  * 全局变量，只读变量，默认值1024字节，整型值，取值范围0~1048576，5.6.26和5.7.8版本中引入

##### [1.9.4. performance_schema_accounts_size=-1](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_accounts_size)
##### 1.9.5. performance_schema_digests_size=10000
* 控制events_statements_summary_by_digest表中的最大行数。如果产生的语句摘要信息超过此最大值，便无法继续存入该表，此时performance_schema会增加状态变量Performance_schema_digest_lost的值
  * 全局变量，只读变量，整型值，单位为行，取值范围-1~1048576，为-1时表示自动计算，但通常情况下，自动计算出的值都是10000，如果不够可自行调整，5.6.5版本引入

##### [1.9.6. performance_schema_events_stages_history_long_size=10000](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_events_stages_history_long_size)
##### [1.9.7. performance_schema_events_stages_history_size=10](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_events_stages_history_size)
##### [1.9.8. performance_schema_events_statements_history_long_size=10000](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_events_statements_history_long_size)
##### [1.9.9. performance_schema_events_statements_history_size=10](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_events_statements_history_size)
##### 1.9.10. performance_schema_events_transactions_history_long_size=10000
* 控制events_transactions_history_long 表中的最大行数
  * 全局变量，只读变量，整型值，5.7.3版本引入，默认值为-1，通常情况下，自动计算的值都是10000

##### 1.9.11. performance_schema_events_transactions_history_size=10
* 控制events_transactions_history 表中的每个线程的最大行数
  * 全局变量，只读变量，整型值，5.7.3版本引入，默认值为-1，通常情况下，自动计算的值都是10

##### [1.9.12. performance_schema_events_waits_history_long_size=10000](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_events_waits_history_long_size)
##### [1.9.13. performance_schema_events_waits_history_size=10](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_events_waits_history_size)
##### [1.9.14. performance_schema_hosts_size=-1](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_hosts_size)
##### 1.9.15. performance_schema_max_cond_classes=80
* 控制condition instruments的最大载入数量
  * 全局变量，只读变量，整型值，默认值为80
  * 如果某带有condition instruments的插件在载入时因为该变量的限制无法载入对应的instruments，则performance_schema会增加状态变量Performance_schema_cond_classes_lost的值

##### [1.9.16. performance_schema_max_cond_instances=-1](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_max_cond_instances)
##### 1.9.17. performance_schema_max_file_classes=80
* 控制file instruments载入最大数量
  * 全局变量，只读变量，整型值，默认值5.7.8及其之前的版本默认为50，5.7.9及其之后的版本默认为80
  * 如果某带有file instruments的插件在载入时因为该变量限制无法载入对应的instruments，则performance_schema会增加状态变量Performance_schema_file_classes_lost的值

##### [1.9.18. performance_schema_max_file_handles=32768](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_max_file_handles)
##### [1.9.19. performance_schema_max_file_instances=-1](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_max_file_instances)
##### 1.9.20. performance_schema_max_index_stat=-1
* 控制在performance_schema中维护索引统计信息的最大数量，如果超出这个参数定义的值，则会发生索引统计信息丢失，此时performance_schema会增加状态变量Performance_schema_index_stat_lost的值
  * 全局变量，只读变量，整型值，默认值为-1，自动计算时使用perform_schema_max_table_instances的值来自动调整，5.7.6版本引入

##### 1.9.21. performance_schema_max_memory_classes=320
* 控制最大memory instruments的载入数量
  * 如果带有memory instruments的插件在载入时因为该变量的限制无法载入对应的instruments，则performance_schema会增加状态变量Performance_schema_memory_classes_lost的值
  * 全局变量，只读变量，整型值，5.7.2版本引入，5.7.4及其之前的版本默认值为250，5.7.5及其之后的版本默认值为320

##### 1.9.22. performance_schema_max_metadata_locks=-1
* MDL锁instruments的最大数量，这个值控制metadata_locks表中的最大行数
  * 如果产生的MDL锁数量超过了该变量定义的值，则超出部分将不能被instrumetns监控，此时performance_schema会增加系统变量Performance_schema_metadata_lock_lost的值
  * 全局变量，只读变量，整型值，5.7.3版本引入，默认值为-1

##### 1.9.23. performance_schema_max_mutex_classes=210
* 控制mutex锁 instruments的最大载入数量
  * 全局变量，只读变量，整型值，默认值为200
  * 如果某带有mutex instruments的插件在载入时因为该变量的限制无法载入对应的instruments，则performance_schema会增加状态变量Performance_schema_mutex_classes_lost的值

##### [1.9.24. performance_schema_max_mutex_instances=-1](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_max_mutex_instances)
##### 1.9.25. performance_schema_max_prepared_statements_instances=-1
* 控制prepared_statements_instances表中的最大行数，如果这个行数被塞满，那么当后续再有prepared statemen信息的时候就不能够被instruments检测到，此时performance_schema会增加系统变量Performance_schema_prepared_statements_lost的值
  * 全局变量，只读变量，整型值，5.7.4版本引入，默认值为-1，自动计算基于系统变量max_prepared_stmt_count的值计算，max_prepared_stmt_count系统变量的默认值为16382

##### 1.9.26. performance_schema_max_program_instances=-1
* 控制performance_schema维护的最大存储程序数量的统计信息，如果存储程序超过该变量定义的值，则performance_schema会增加状态变量Performance_schema_program_lost的值
  * 全局变量，只读变量，整型值，5.7.2版本引入，5.7.5及其之前的版本默认值为5000，5.7.6及其之后的版本默认值为-1

##### [1.9.27. performance_schema_max_rwlock_classes=40](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_max_rwlock_classes)
##### [1.9.28. performance_schema_max_rwlock_instances=-1](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_max_rwlock_instances)
##### 1.9.29. performance_schema_max_socket_classes=10
* 控制socket instruments最大载入数量
  * 全局变量，只读变量，整型值，默认值为10，5.6.3版本引入
  * 如果某带有socket instruments的插件在载入时因为该变量的限制无法载入对应的instruments，则performance_schema会增加状态变量Performance_schema_socket_classes_lost的值

##### [1.9.30. performance_schema_max_socket_instances=-1](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_max_socket_instances)
##### 1.9.31. performance_schema_max_sql_text_length=1024
* 控制存入events_statements_current，events_statements_history和events_statements_history_long语句事件表中的SQL_TEXT列的最大SQL长度字节数。 超出系统变量performance_schema_max_sql_text_length的部分将被丢弃，不会记录，一般情况下不需要调整该参数，除非被截断的部分与其他SQL比起来有很大差异
  * 全局变量，只读变量，整型值，默认值为1024字节，取值范围为0~1048576，5.7.6版本引入
  * 降低系统变量performance_schema_max_sql_text_length值可以减少内存使用，但如果汇总的SQL中，被截断部分有较大差异，会导致没有办法再对这些有较大差异的SQL进行区分。 增加该系统变量值会增加内存使用，但对于汇总SQL来讲可以更精准地区分不同的部分。

##### 1.9.32. performance_schema_max_stage_classes=150
* 控制stage instruments最大载入数量
  * 全局变量，只读变量，整型值，默认值为150，5.6.3版本引入
  * 如果某带有stage instruments的插件在载入时因为该变量的限制无法载入对应的instruments，则performance_schema会增加状态变量Performance_schema_stage_classes_lost的值

##### 1.9.33. performance_schema_max_statement_classes=193
* 控制statement instruments的最大数量
  * 全局变量，只读变量，整型值，默认值为-1，默认值server在初始化时根据client/server协议中的命令数量和server中支持的SQL语句类型的数量自动计算的
  * 不建议修改该变量(设置为0除外，因为设置为0时禁用所有语句检测以及相关的内存分配），将变量设置为除默认值之外的其他非零值没有任何好处，因为大于默认值时需要分配更多的内存

##### 1.9.34. performance_schema_max_statement_stack=10
* 控制performance_schema中维护的存储程序统计信息的的最大调用嵌套深度，当调用嵌套层级超过了该变量定义的值时，performance_schema就会增加状态变量Performance_schema_nested_statement_lost的值，并且丢失超过层级的统计信息
  * 全局变量，只读变量，整型值，默认值为10，5.7.2版本引入

##### [1.9.35. performance_schema_max_table_handles=-1](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_max_table_handles)
##### [1.9.36. performance_schema_max_table_instances=-1](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_max_table_instances)
##### 1.9.37. performance_schema_max_table_lock_stat=-1
* 控制在performance_schema中维护的最大表锁统计信息数量，如果表锁数量超过这个参数定义的数量，超出部分将无法记录表锁统计信息，此时performance_schema将增加状态变量Performance_schema_table_lock_stat_lost的值
  * 全局变量，只读变量，整型值，默认值为-1，5.7.6版本引入

##### 1.9.38. performance_schema_max_thread_classes=50
* 控制thread instruments最大载入数量
  * 全局变量，只读变量，整型值，默认值为50
  * 如果某带有thread instruments的插件在载入时因为该变量的限制无法载入对应的instruments，则performance_schema会增加状态变量Performance_schema_thread_classes_lost的值

##### [1.9.39. performance_schema_max_thread_instances=-1](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_max_thread_instances)
##### [1.9.40. performance_schema_session_connect_attrs_size=512](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_session_connect_attrs_size)
##### 1.9.41. performance_schema_setup_actors_size=-1
* 控制setup_actors表中的最大行数
  * 全局变量，只读变量，整型值
    * 5.6.x版本中，默认值为100，5.6.1版本引入
    * 5.7.x版本中，5.7.5及其之前的版本默认值为100，5.7.6及其之后的版本默认值为-1

##### 1.9.42. performance_schema_setup_objects_size=-1
* 控制setup_objects表中的最大行数
  * 全局变量，只读变量，整型值
    * 5.6.x版本中，默认值为100，5.6.1版本引入
    * 5.7.x版本中，5.7.5及其之前的版本默认值为100，5.7.6及其之后的版本默认值为-1

##### [1.9.43. performance_schema_users_size=-1](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_users_size)
##### 1.9.44. performance_schema_consumer_events_stages_current=FALSE
* 在mysql server启动时是否就开启events_stages_current表的记录功能，启动之后也可以在setup_consumers表中使用UPDATE语句进行动态配置
  * 启动选项，不是system variables

##### 1.9.45. performance_schema_consumer_events_stages_history=FALSE
* 在mysql server启动时是否就开启events_stages_history表的记录功能，启动之后也可以在setup_consumers表中使用UPDATE语句进行动态配置
  * 启动选项，不是system variables

##### 1.9.46. performance_schema_consumer_events_stages_history_long=FALSE
* 在mysql server启动时是否就开启events_stages_history_long表的记录功能，启动之后也可以在setup_consumers表中使用UPDATE语句进行动态配置
  * 启动选项，不是system variables

##### 1.9.47. performance_schema_consumer_events_statements_current=TRUE
* 在mysql server启动时是否就开启events_statements_current表的记录功能，启动之后也可以在setup_consumers表中使用UPDATE语句进行动态配置
  * 启动选项，不是system variables

##### 1.9.48. performance_schema_consumer_events_statements_history=TRUE
* 在mysql server启动时是否就开启events_statements_history表的记录功能，启动之后也可以在setup_consumers表中使用UPDATE语句进行动态配置
  * 启动选项，不是system variables

##### 1.9.49. performance_schema_consumer_events_statements_history_long=FALSE
* 在mysql server启动时是否就开启events_statements_history_long表的记录功能，启动之后也可以在setup_consumers表中使用UPDATE语句进行动态配置
  * 启动选项，不是system variables

##### 1.9.50. performance_schema_consumer_events_transactions_current=FALSE
* 在mysql server启动时是否就开启events_transactions_current表的记录功能，启动之后也可以在setup_consumers表中使用UPDATE语句进行动态配置
  * 启动选项，不是system variables

##### 1.9.51. performance_schema_consumer_events_transactions_history=FALSE
* 在mysql server启动时是否就开启events_transactions_history表的记录功能，启动之后也可以在setup_consumers表中使用UPDATE语句进行动态配置
  * 启动选项，不是system variables

##### 1.9.52. performance_schema_consumer_events_transactions_history_long=FALSE
* 在mysql server启动时是否就开启events_transactions_history_long表的记录功能，启动之后也可以在setup_consumers表中使用UPDATE语句进行动态配置
  * 启动选项，不是system variables

##### 1.9.53. performance_schema_consumer_events_waits_current=FALSE
* 在mysql server启动时是否就开启events_waits_current表的记录功能，启动之后也可以在setup_consumers表中使用UPDATE语句进行动态配置
  * 启动选项，不是system variables

##### 1.9.54. performance_schema_consumer_events_waits_history=FALSE
* 在mysql server启动时是否就开启events_waits_history表的记录功能，启动之后也可以在setup_consumers表中使用UPDATE语句进行动态配置
  * 启动选项，不是system variables

##### 1.9.55. performance_schema_consumer_events_waits_history_long=FALSE
* 在mysql server启动时是否就开启events_waits_history_long表的记录功能，启动之后也可以在setup_consumers表中使用UPDATE语句进行动态配置
  * 启动选项，不是system variables

##### [1.9.56. performance_schema_consumer_global_instrumentation=TRUE](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/performance_schema_consumer_global_instrumentation)
##### 1.9.57. performance_schema_consumer_statements_digest=TRUE
* 在mysql server启动时是否就开启events_statements_summary_by_digest 表的记录功能，启动之后也可以在setup_consumers表中使用UPDATE语句进行动态配置
  * 启动选项，不是system variables

##### 1.9.58. performance_schema_consumer_thread_instrumentation=TRUE
* 在mysql server启动时是否就开启events_xxx_summary_by_yyy_by_event_name表的记录功能，启动之后也可以在setup_consumers表中使用UPDATE语句进行动态配置
  * 启动选项，不是system variables

##### 1.9.59. performance_schema_instrument[=name]
* 在mysql server启动时是否就开启相应的instruments，其中[=name]可以指定为具体的Instruments名称（但是这样如果有多个需要指定的时候，就需要使用该选项多次），也可以使用通配符，可以指定instruments相同的前缀+通配符，也可以使用%代表所有的instruments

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