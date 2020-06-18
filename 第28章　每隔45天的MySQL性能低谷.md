### 28.2　每隔45天的性能抖动
```
[root@localhost~]# MegaCli -AdpEventLog -GetEvents -f /tmp/mega_events.log -aall
......
```

#### 28.3.1　电池充放电
```
[root@localhost~]# MegaCli -AdpBbuCmd -aAll

......

[root@localhost~]# MegaCli -AdpEventLog -GetEvents -f /tmp/RAID_EVENT.log -aAll
......
```

#### 28.3.2　巡读
```
[root@localhost~]# MegaCli -AdpPR -info -aALL

......

[root@localhost~]# MegaCli -AdpEventLog -GetEvents -f /tmp/RAID_EVENT.log -aAll

......
```

#### 28.3.3　一致性检查
```
[root@localhost~]# MegaCli -AdpCcSched -Info -aall

......

[root@localhost~]# MegaCli -AdpEventLog -GetEvents -f /tmp/RAID_EVENT.log -aAll
......

[root@localhost~]# cat /tmp/RAID_EVENT.log
......
```

------

上一篇：[第27章　如何避免三天两头换硬盘、内存、主板](https://github.com/xiaoboluo768/qianjinliangfang/wiki/%E7%AC%AC27%E7%AB%A0%E3%80%80%E5%A6%82%E4%BD%95%E9%81%BF%E5%85%8D%E4%B8%89%E5%A4%A9%E4%B8%A4%E5%A4%B4%E6%8D%A2%E7%A1%AC%E7%9B%98%E3%80%81%E5%86%85%E5%AD%98%E3%80%81%E4%B8%BB%E6%9D%BF) | 下一篇：[第29章　MySQL连接无法自动释放](https://github.com/xiaoboluo768/qianjinliangfang/wiki/%E7%AC%AC29%E7%AB%A0%E3%80%80MySQL%E8%BF%9E%E6%8E%A5%E6%97%A0%E6%B3%95%E8%87%AA%E5%8A%A8%E9%87%8A%E6%94%BE)