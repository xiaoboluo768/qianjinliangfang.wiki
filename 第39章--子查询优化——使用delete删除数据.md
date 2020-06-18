### 39.2　优化方案
```
delete a from e_cons_snap a,c_cons b
where b.status_code='9' and b.mr_sect_no = '1'
and a.cons_id=b.cons_id
```


------

上一篇：[第38章 子查询优化——子查询转换为连接](https://github.com/xiaoboluo768/qianjinliangfang/wiki/%E7%AC%AC38%E7%AB%A0--%E5%AD%90%E6%9F%A5%E8%AF%A2%E4%BC%98%E5%8C%96%E2%80%94%E2%80%94%E5%AD%90%E6%9F%A5%E8%AF%A2%E8%BD%AC%E6%8D%A2%E4%B8%BA%E8%BF%9E%E6%8E%A5) | 下一篇：[第40章　硬件规格常用查看命令详解](https://github.com/xiaoboluo768/qianjinliangfang/wiki/%E7%AC%AC40%E7%AB%A0%E3%80%80%E7%A1%AC%E4%BB%B6%E8%A7%84%E6%A0%BC%E5%B8%B8%E7%94%A8%E6%9F%A5%E7%9C%8B%E5%91%BD%E4%BB%A4%E8%AF%A6%E8%A7%A3)








