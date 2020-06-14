* 设置自增的步长值，常常与auto_increment_offset变量一起用于在主主复制环境中避开双写时的主键冲突。
  * 全局，会话，动态变量，整型值，取值范围1~65535，如果设置该变量值为小于等于0时，默认使用1代替，如果设置为大于65535的值时，使用65535代替
  * 示例：如果auto_increment_increment步长设置为2，auto_increment_offset设置为1，那么自增插入值会自动以1，3，5，7，9这样递增，以此类推，如果auto_increment_increment步长设置为2，auto_increment_offset设置为2，那么自增插入值会自动以2，4，6，8这样递增。
  * 自增值的算法是：auto_increment_offset + N × auto_increment_increment，N为1，2，3...这样递增的数值，当你修改这两个变量中的任意一个值之后，再次插入新数据时你会发现这个自增变得非常诡异。其实在修改这两个变量之后，再次插入第一条数据的时候，该条数据的自增值还会按照如下两个规则进行重新计算：
    * 计算出的值会与表中最大的自增做比较，如果比表中最大的值小，则把N+1继续计算下一个值
    * 如果计算出来的值比表中最大的值大，则比较计算出来的自增值是否是auto_increment_offset的倍数，如果不是，则把N+1继续计算下一个值。直到计算出的自增值符合这两个条件时，才把这个自增值插入表中。这么做的原因是重新计算出来的值必须要错开双主复制中其他的主写入的id，尽量避免双主复制中双写时可能的id冲突。

------

上一篇：[sql_safe_updates](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/sql_safe_updates) | 下一篇：[sql_mode](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/sql_mode)