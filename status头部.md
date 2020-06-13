* 即第一段信息，是头部信息，它仅仅声明了输出的开始，其内容包括当前的日期和时间，以及自上次输出以来经过的时长
```
=====================================
160129 12:07:26 INNODB MONITOR OUTPUT  #第二行是当前日期和时间
=====================================
Per second averages calculated from the last 24 seconds #第四行显示的是计算出这一平均值的时间间隔，即自上次输出以来的时间，或者是距上次内部复位的时长
```

* PS：从innodb1.0.x开始，可以使用命令show engine innodb status;来查看master thread的状态信息

------

上一篇：[启用 InnoDB Monitor 定期输出](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/%E5%90%AF%E7%94%A8-InnoDB-Monitor-%E5%AE%9A%E6%9C%9F%E8%BE%93%E5%87%BA) | 下一篇：[BACKGROUND THREAD](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/BACKGROUND-THREAD)