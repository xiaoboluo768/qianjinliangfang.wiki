* 设置relay log的路径和文件名
  * 全局变量，只读变量，file name类型，默认值为hostname-relay-bin，如果显式指定了值且不带路径，那么实际生效的是datadir+指定值，如果显式指定了值且带有路，那么实际生效的就是指定值
  * 注意：
    * relay_log参数与log_bin参数不同，log_bin参数是一个布尔型值，而relay_log本身就是一个file name类型，所以不会看到像log_bin参数那样诡异的结果（例如设置log_bin为/data/mysql/data/mysql-bin，但是show variables看到的log_bin却是 ON值，而relay_log设置指定是啥show variables查看的时候就是啥值，估计log_bin是历史遗留问题）
    * 另外，relay_log也有一个诡异的情况，即如果是单实例，那么就算你在配置文件中显式指定了relay_log变量的值，在show variables查看的时候也会看到relay_log和relay_log_index两个系统变量是空值

------

上一篇：[server_id](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/server_id) | 下一篇：[gtid_next](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/gtid_next)