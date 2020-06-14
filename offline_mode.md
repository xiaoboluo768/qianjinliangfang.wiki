* 控制是否设置服务器为“离线模式”
  * 离线模式具有以下特点：
    * 没有SUPER权限的已连接的客户端用户，如果连接不断开，则不影响，如果连接断开则将在下次请求连接时直接断开连接请求，并给出适当的错误返回信息
    * 具有SUPER权限的的用户没有任何影响
    * 允许复制从线程继续复制数据，即对内部复制线程没有任何影响
  * 只有具有SUPER权限的用户才能修改此变量，在离线模式下，拒绝访问的客户端将收到ER_SERVER_OFFLINE_MODE错误(ERROR 3032 (HY000): The server is currently in offline mode)
  * 全局变量，动态变量，布尔型，默认值为OFF，5.7.5版本引入

------

上一篇：[slave_exec_mode](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/slave_exec_mode) | 下一篇：[show_compatibility_56](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/show_compatibility_56)