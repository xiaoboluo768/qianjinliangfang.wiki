* 此变量定义全局密码自动到期策略。它适用于使用MySQL内置身份验证方法（使用mysql_native_password，mysql_old_password或sha256_password的身份验证插件的帐户）的帐户
  * 全局变量，动态变量，整型值，5.7.4版本引入，5.7.11版本之前默认值为360（代表密码360天之后过期），5.7.11及其之后的版本默认值为0（代表禁用密码过期策略，密码永不过期）。如果default_password_lifetime的值为正整数N，则表示密码每N天必须要更改一次，否则不允许登录并提示密码已经过期。可以根据需要使用ALTER USER语句单独指定单个帐户的密码过期策略。
  * 注意：
    * 从MySQL 5.7.4到5.7.10，默认的default_password_lifetime值为360（密码必须每年更改大约一次）。如果你的mysql版本包含在这个范围内，请留意，如果不对default_password_lifetime变量或单个用户帐户进行另行更改，则所有用户密码将在360天后过期，并且所有用户帐户将在受限模式下开始运行。连接到服务器的客户端（有效用户）将收到一条错误，指示密码必须更改："ERROR 1820（HY000）：You must reset your password using ALTER USER statement before executing this statement"，但是，对于自动连接到服务器的客户端（例如，由脚本创建的连接），密码到期之后这些工具使用的帐号报错信息很容易被疏忽掉。为避免由于密码过期而使此类客户端突然停止工作，请务必更改这些客户端的密码到期设置，如下所示：ALTER USER 'script'@'localhost' PASSWORD EXPIRE NEVER，或者，将default_password_lifetime变量设置为0，从而禁用所有用户的密码过期策略

------

上一篇：[memlock](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/memlock) | 下一篇：[old_passwords](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/old_passwords)