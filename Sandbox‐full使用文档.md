### 需求背景
原版dify为了安全起见，对sandbox代码执行器做了一些限制，但也同时牺牲我们编排工作流的灵活性和便利性，故我们做了个开关，新增多了一个 sandbox-full，放开代码执行权限

### ⚠️ 安全警告
毕竟该功能放开了python代码执行的限制，有一定安全的风险，请谨慎使用

### 使用步骤

#### 1. 新启动服务 sandbox-full
仓库地址：https://github.com/YFGaia/dify-sandbox-full
#### 2. `api`服务配置修改
```
FULL_CODE_EXECUTION_ENDPOINT=你的地址
```
#### 3. 进入管理中心后台，用户列表
![image](https://github.com/user-attachments/assets/e7ab087a-dc8a-4b6c-8967-7b2085684ee2)

点击开启，开启会弹出以下安全提示，二次确认后，该用户在使用工作流中的**代码执行节点**，都会走到 `sandbox-full`的执行器中

![image](https://github.com/user-attachments/assets/d5e9f661-cf52-43de-9a03-a2073ff8f905)

