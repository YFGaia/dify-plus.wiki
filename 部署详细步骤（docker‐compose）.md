## Docker Compose
1. 克隆项目
```shell
git clone git@github.com:YFGaia/dify-plus.git
```
2. docker compose 启动
```shell
cd dify-plus/docker
docker-compose -f docker-compose.dify-plus.yaml up -d
```
备注：说明：该文件是从原dify项目精简而来，只保留了最小需要启动的服务，其他服务自行按需调整哦～

3. 检查是否启动正常
```
docker compose ps
```
4. 访问：http://127.0.0.1/install   初始化 dify 的管理员帐号（即第一个帐号）

![image](https://github.com/user-attachments/assets/b544b884-2d0e-4313-8650-e2e102c5a0a4)

5. 验证是否初始化帐号成功，登录试试看

![image](https://github.com/user-attachments/assets/8afb720a-4b7f-4aca-9d67-db4c98c04d8d)


7. 管理中心初始化：http://127.0.0.1:8081/#/init

![image](https://github.com/user-attachments/assets/07936dab-9dac-4055-bbf6-e58e90d562d6)

8. 使用刚才dify初始化帐号进行登录，帐号密码一样

![image](https://github.com/user-attachments/assets/92b82c1d-97cd-401f-ba5b-a3e91359409a)


