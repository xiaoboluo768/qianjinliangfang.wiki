* 估算索引列的基数和其他统计信息时的采样索引页数，例如由ANALYZE TABLE触发的计算索引统计信息时的采样索引页数。增加该系统参数的值可以提高索引统计的准确性，这可以改善查询执行计划的精确性，但在对InnoDB表执行ANALYZE TABLE时会增加I / O消耗。
  * innodb_stats_persistent_sample_pages仅适用于为表启用innodb_stats_persistent时（持久化统计信息）; 当innodb_stats_persistent被禁用时，innodb_stats_transient_sample_pages代替（该系统参数为非持久化统计信息的采样页数）
  * 注意：innodb_stats_persistent_sample_pages设置较高的值可能会导致ANALYZE TABLE执行时间变长
  * 全局变量，动态变量，整型值，默认值为20

------

上一篇：[innodb_stats_persistent](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_stats_persistent) | 下一篇：[innodb_stats_transient_sample_pages](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/innodb_stats_transient_sample_pages)