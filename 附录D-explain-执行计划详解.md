## 附录D explain 执行计划详解
### [1、explain 语法解析](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/explain-%E8%AF%AD%E6%B3%95%E8%A7%A3%E6%9E%90)
### 2、执行计划输出格式、结果详解
* 对于执行计划的查看，MySQL Server支持explain、desc、describe等几个关键字，以下我们统一使用explain关键字为例，演示如何查看执行计划信息

#### 2.1. 执行计划输出列信息
##### [2.1.1. 执行计划输出列含义简介](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/%E6%89%A7%E8%A1%8C%E8%AE%A1%E5%88%92%E8%BE%93%E5%87%BA%E5%88%97%E5%90%AB%E4%B9%89%E7%AE%80%E4%BB%8B)
##### [2.1.2. 执行计划输出列含义详解](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/%E6%89%A7%E8%A1%8C%E8%AE%A1%E5%88%92%E8%BE%93%E5%87%BA%E5%88%97%E5%90%AB%E4%B9%89%E8%AF%A6%E8%A7%A3)
##### [2.1.4. type列值详解](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/type%E5%88%97%E5%80%BC%E8%AF%A6%E8%A7%A3)
##### 2.1.5. Extra列值详解
##### 2.1.6. explain extended输出格式详解