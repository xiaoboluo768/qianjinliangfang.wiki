* MySQL Server用于验证使用了SSL的连接的验证模式。 该值是一个位掩码; 在openssl/ssl.h头文件中定义，如下
```
#define SSL_VERIFY_NONE 0x00
#define SSL_VERIFY_PEER 0x01
#define SSL_VERIFY_FAIL_IF_NO_PEER_CERT 0x02
#define SSL_VERIFY_CLIENT_ONCE 0x04
```

------

上一篇：[Locked_connects](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/Locked_connects) | 下一篇：[附录D explain 执行计划详解目录](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/%E9%99%84%E5%BD%95D-explain-%E6%89%A7%E8%A1%8C%E8%AE%A1%E5%88%92%E8%AF%A6%E8%A7%A3)