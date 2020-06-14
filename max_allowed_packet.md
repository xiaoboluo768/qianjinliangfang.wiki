* 控制一个数据包或由mysql_stmt_send_long_data（）C API函数发送的任何参数的最大大小。 默认值为4MB，要注意，客户端和服务端都要同时设置为一样大的值，比如在mysqldump备份的时候，生成整表单条insert语句的时候，太小的值可能导致备份失败。一般建议设置为32M或64M
  * 包消息缓冲区初始化为net_buffer_length定义值大小，但在需要时可以增长到max_allowed_packet定义值大小
  * 如果使用大BLOB列或长字符串，则必须增加此值。设置为你想要使用的最大BLOB一样大， max_allowed_packet的协议限制为1GB。该值应为1024的倍数;否则四舍五入取最接近的倍数。
  * 当您通过更改max_allowed_packet变量的值来更改消息缓冲区大小时，如果客户端程序允许修改，还应该同时更改客户端的缓冲区大小。内置到客户端库中的默认max_allowed_packet值为1GB，但各个客户端程序可能会使用此参数定义另外一个值来，该值将覆盖客户端库中的默认值。例如，mysql和mysqldump分别定义一个默认值16MB和24MB。它们还允许您通过在命令行或选项文件中设置max_allowed_packet来更改客户端值。
  * 全局变量，会话变量，动态变量（注意，仅仅只是全局动态，会话是只读的，so，这个变量特殊的地方是会话变量是只读，所以对于服务端来讲，动态修改全局值会立即影响当前会话发送的包大小，此时会忽略会话值的大小，而客户端接收的大小仍然是以会话值为准的。因此建议在动态修改这个值之后，断开连接重连，避免让你认为发生了灵异事件），单位为字节。5.6.5及其之前版本默认值为1M，5.6.6开始默认为4M，最小值为1K，最大值为1G，整型值。

------

上一篇：[transaction_isolation](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/transaction_isolation) | 下一篇：[max_length_for_sort_data](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/max_length_for_sort_data)