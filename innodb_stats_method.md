* 在收集有关InnoDB表索引值分布的统计信息时，服务器如何处理NULL值
  * 允许的值为nulls_equal，nulls_unequal和nulls_ignored
    * 对于nulls_equal，所有NULL索引值被认为是相等的，所有的null值只当作一个
    * 对于nulls_unequal，NULL值被认为是不等的，并且每个NULL都会被计算一次
    * 对于nulls_ignored，将忽略NULL值
  * 用于生成表统计、索引统计信息的方法会影响优化器行为，如何为查询执行选择索引
  * 全局变量，动态变量，枚举类型，默认值为nulls_equal，有效值为：   nulls_equal、nulls_unequal、nulls_ignored

------

上一篇：[innodb_undo_tablespaces](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_undo_tablespaces) | 下一篇：[innodb_stats_include_delete_marked](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_stats_include_delete_marked)