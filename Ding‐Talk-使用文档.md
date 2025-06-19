## 步骤

### 步骤一：创建钉钉应用

进入：[https://open-dev.dingtalk.com/fe/app](https://open-dev.dingtalk.com/fe/app)

![image](https://github.com/user-attachments/assets/07615d63-7fd8-471f-a733-081ecdb4ca25)

### 步骤二：进入应用，去钉钉应用获取「凭证与基础信息」

设置应用信息配置后，点击测试连接进行验证

![image](https://github.com/user-attachments/assets/4d171501-168e-4810-95dc-51f8456113d2)

### 步骤三：复制回调域名，去钉钉应用「安全设置」进行设置
![image](https://github.com/user-attachments/assets/84d865b9-7aac-471a-811e-672ed84eae68)

### 步骤四：「权限管理」进行权限申请

依次搜索以下所需要的权限进行申请

*   qyapi\_get\_member

*   qyapi\_get\_department\_list

*   qyapi\_get\_department\_member

*   Contact.User.Read

![image](https://github.com/user-attachments/assets/ac285972-560b-433a-a673-03067ad59d42)

### 步骤五：启用钉钉登录
![image](https://github.com/user-attachments/assets/866a83f7-98aa-4622-ade3-32fe9f9b48ae)

### 步骤六：回到系统主页进行登录

![image](https://github.com/user-attachments/assets/86552003-4097-43d2-947d-411f90620046)

## 备注：如果是docker部署，还需要修改web这两个参数
```
CONSOLE_API_URL: ${CONSOLE_API_URL:-http://127.0.0.1}
APP_API_URL: ${APP_API_URL:-http://127.0.0.1}
```
改成你自己的域名