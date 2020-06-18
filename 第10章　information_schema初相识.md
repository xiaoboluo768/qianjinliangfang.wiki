### 10.1　什么是information_schema
```
# 语法
Syntax:
SHOW [GLOBAL | SESSION] VARIABLES
    [LIKE 'pattern' | WHERE expr]

# 示例1
mysql> show variables like '%log_bin%';
......
6 rows in set (0.00 sec)

# 示例2
mysql> show variables where Variable_name like 'log_bin%' and Value='ON';
......
2 rows in set (0.00 sec)

# 注意，like与where子句可单独使用，但要同时使用时，like子句必须在where之后
```

------

上一篇：[第9章　sys系统库应用示例荟萃](https://github.com/xiaoboluo768/qianjinliangfang/wiki/%E7%AC%AC9%E7%AB%A0%E3%80%80sys%E7%B3%BB%E7%BB%9F%E5%BA%93%E5%BA%94%E7%94%A8%E7%A4%BA%E4%BE%8B%E8%8D%9F%E8%90%83) | 下一篇：[第11章　information_schema应用示例荟萃](https://github.com/xiaoboluo768/qianjinliangfang/wiki/%E7%AC%AC11%E7%AB%A0%E3%80%80information_schema%E5%BA%94%E7%94%A8%E7%A4%BA%E4%BE%8B%E8%8D%9F%E8%90%83)