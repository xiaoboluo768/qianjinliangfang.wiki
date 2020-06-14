* MySQL Server用于验证使用了SSL的连接的验证模式。 该值是一个位掩码; 在openssl/ssl.h头文件中定义，如下
```
#define SSL_VERIFY_NONE 0x00
#define SSL_VERIFY_PEER 0x01
#define SSL_VERIFY_FAIL_IF_NO_PEER_CERT 0x02
#define SSL_VERIFY_CLIENT_ONCE 0x04
```

------

上一篇：[]() | 下一篇：[]()