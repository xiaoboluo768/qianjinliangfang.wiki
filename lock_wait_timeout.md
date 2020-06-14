* MDL元数据锁的超时时间
  * 注意，凡是需要获取MDL锁的操作都受到这个超时参数的影响，不单单是DDL语句，包含在表上的DML、DDL操作，以及视图、存储过程、存储函数、lock tables，flush table with read lock、handler语句等。但不适用于隐式访问系统表的语句（但适用于使用select、update显式访问系统表的语句），如：grant和revoke等
  * 该参数不适用于延迟插入的语句，因为发起延迟插入的会话并不会收到超时的通知。
  * 全局，会话变量，动态变量，默认值为31536000(一年)，整型值，取值范围1~31536000，单位秒

------

上一篇：[tmpdir](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/tmpdir) | 下一篇：[table_open_cache](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/table_open_cache)