## Docker
1. 克隆项目
```shell
git clone git@github.com:YFGaia/dify-plus.git
```
2. docker compose 启动
```shell
cd dify-plus/docker
docker-compose -f docker-compose.dify-plus.yaml up -d

```
3. 检查是否启动正常
```
docker compose ps
```
4. 访问：http://127.0.0.1/install   初始化 dify 的管理员帐号（即第一个帐号）

![image](https://github.com/user-attachments/assets/935ca3e1-a9b8-4e86-b65a-e4ed350e2d6a)

5. 验证是否初始化帐号成功，登录试试看

![image](https://github.com/user-attachments/assets/2e7679d0-49e6-4ce1-bb14-64cd9107514f)

7. 管理中心初始化：http://127.0.0.1:8081/#/init

![image](https://github.com/user-attachments/assets/07936dab-9dac-4055-bbf6-e58e90d562d6)

8. 使用刚才dify初始化帐号进行登录，帐号密码一样

![image](https://github.com/user-attachments/assets/edc4ebf4-2e9b-4d81-9b3f-b45fa8cdbbe9)

