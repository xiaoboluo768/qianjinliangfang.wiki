* 第二段信息部分，显示主线程已经完成的工作统计信息
```
-----------------
BACKGROUND THREAD
-----------------
#这行显示主循环进行了30977173 1_second次，每秒挂起的操作进行了30975685 sleeps次（说明负载不是很大），\
10秒一次的活动进行了3090359 10_second次，1秒循环和10秒循环比值符合1：10，backgroup loop进行了166112 background次，\
flush loop进行了165988 flush次，如果在一台很大压力的mysql上，可能看到每秒运行次数和挂起次数比例小于1很多，\
这是因为innodb对内部进行了一些优化，当压力大时间隔时间并不总是等待1秒，因此，不能认为每秒循环和挂起的值总是相等，\
在某些情况下，可以通过两者之间的差值来比较反映当前数据库的负载压力。
srv_master_thread loops: 30977173 1_second, 30975685 sleeps, 3090359 10_second, 166112 background, 165988 flush 

srv_master_thread log flush and writes: 31160103
```

------

上一篇：[status头部](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/status%E5%A4%B4%E9%83%A8) | 下一篇：[SEMAPHORES](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/SEMAPHORES)