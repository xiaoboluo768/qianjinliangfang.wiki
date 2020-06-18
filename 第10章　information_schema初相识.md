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

上一篇：[]() | 下一篇：[]()