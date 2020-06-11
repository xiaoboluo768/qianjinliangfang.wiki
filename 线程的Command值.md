* Binlog Dump：这是主库上的一个线程，用于将二进制日志内容发送到从库
* Change user：线程正在执行更改用户操作
* Close stmt：线程正在关闭一个预编译好的语句
* Connect：复制从库线程已经连接到主库的线程
* Connect Out：复制从库正在连接到主库的线程
* Create DB：线程正在执行一个建库操作
* Daemon：这个是server内部线程，不是客户端连接的线程
* Debug：线程正在生成调试信息
* Delayed insert：是一个延迟插入处理程序的线程
* Drop DB：线程正在执行drop database操作
* Error
* Execute：线程正在执行一个预编译好的语句
* Fetch：线程正在执行语句并从中获取结果集
* Field List：线程正在检索表列的信息
* Init DB：线程正在选择默认数据库
* Kill：线程正在杀死其他线程
* Long Data：线程在执行语句并从中检索并返回长字段类型的数据结果集
* Ping：线程正在处理服务器ping请求
* Prepare：线程正在执行预编译一个语句
* Processlist：线程正在生成有关server线程的信息
* Query：线程正在执行查询语句
* Quit：线程正在终止
* Refresh：线程正在刷新表，日志或高速缓存，或重置状态变量或复制server信息
* Register Slave：线程正在主库上注册从库
* Reset stmt：线程正在重置预编译语句
* Set option：线程正在设置或重置客户端语句执行选项
* Shutdown：线程正在执行关闭server
* Sleep：线程正在等待客户端向其发送一个新语句
* Statistics：线程正在生成server状态信息
* Table Dump：线程正在将表内容发送到从库
* Time：当前未使用

------

上一篇：[附录A 线程状态信息详解目录](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/%E9%99%84%E5%BD%95A-%E7%BA%BF%E7%A8%8B%E7%8A%B6%E6%80%81%E4%BF%A1%E6%81%AF%E8%AF%A6%E8%A7%A3) | 下一篇：[普通线程state状态](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/%E6%99%AE%E9%80%9A%E7%BA%BF%E7%A8%8Bstate%E7%8A%B6%E6%80%81)