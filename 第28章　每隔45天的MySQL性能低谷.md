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

上一篇：[]() | 下一篇：[]()