# 这里记录一些用户问得比较多的问题

## 关于提问前，建议阅读一下这篇文章
[提问的智慧](https://github.com/tvvocold/How-To-Ask-Questions-The-Smart-Way)

## 问题解答

### 1. 关于多租户（多工作空间）问题

**dify-plus不支持多空间多租户，这也是官方许可不允许的**

但dify开源默认的就是每个用户都有自己的空间，这部分dify-plus没有任何修改

如果需要多租户多空间，请联系dify官方购买授权，这不在我们支持的范围内

***

### 2. 关于管理中心的管理员从哪里来
dify用户表的第一个用户即是管理中心的管理员账号，在管理中心初始化时会写入配置

***

### 3. 关于admin-server的配置问题

admin-server的pgsql不需要手动修改配置，而是在管理中心的初始化页面会让你填相关的数据库信息，会自动写入到配置里

***

### 4. 管理中心，模型管理 -> 同步模型，提示“获取失败:请在配置里设置系统默认工作区ID`SUPER ADMIN TENANT ID`”
`SUPER ADMIN TENANT ID`这个配置在管理中心初始化数据的时候会写入到配置里，是管理员的工作空间ID

解决方式
1. 重新走一遍初始化数据
2. 查看dify数据库第一个用户的工作区id，自行写入配置，并重启admin-server

***

### 5. 当docker部署时，使用后台创建用户功能时报“注册失败”时，需要改动admin-server的配置，改成如下配置，并重启admin-server
```yaml
gaia:
    url: http://api:5001
```

### 6. 如何配置 https 参考
docker-compose 的Nginx部分，修改实际的证书名进去即可

<img width="858" alt="image" src="https://github.com/user-attachments/assets/37f909e7-373d-46da-ad02-853ac8c230b4" />

默认是禁用了https的，也需要改下变量

<img width="859" alt="image" src="https://github.com/user-attachments/assets/2f541a79-cf90-4e22-91de-a4d8dd70e354" />

![image](https://github.com/user-attachments/assets/5bc857b4-ebe7-4003-b250-abe55029406b)


使用 2048 位 密钥

建议不要使用自签名证书，很多云平台都有免费的https证书可以申请


