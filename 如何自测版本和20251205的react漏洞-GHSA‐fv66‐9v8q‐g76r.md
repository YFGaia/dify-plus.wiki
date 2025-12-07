# 如何自测版本和漏洞：
```shell
git clone https://github.com/Malayke/Next.js-RSC-RCE-Scanner-CVE-2025-66478
cd Next.js-RSC-RCE-Scanner-CVE-2025-66478
go mod tidy
go build -o nextjs-scanner
cp urls.txt.example urls.txt # 手动更新文件里的url
./nextjs-scanner -file urls.txt # 输出版本检测报告
```

![1](https://github.com/user-attachments/assets/ba9962d0-3164-40ae-8843-01c9ffa118e7)

# 如果不想升级dify版本，可以这样在服务器上构建一个修复版的dify-web镜像重新启动docker

升级package.json 中nextjs依赖，各个版本的修复版本号是
- 16.0.x -> 16.0.7
- 15.0.x -> 15.0.5
- 15.1.x -> 15.1.9
- 15.2.x -> 15.2.6
- 15.3.x -> 15.3.6
- 15.4.x -> 15.4.8
- 15.5.x -> 15.5.7
- 14.y.x -> 没有安全版本

## 步骤
1. 编辑web/package.json更新nextjs依赖版本号
2. 在web路径更新pnpm-lock.yaml版本文件：pnpn install
3. 在web路径打包新的dify-web镜像：docker build -t dify-web-fix .
4. 在docker路径更新docker-compose文件，将web: 下面的配置 image: langgenius/dify-web-* 改为刚刚打包的镜像 image: dify-web-fix
5. docker compose 重启容器组即可完成容器
docker compose -p dify down
docker compose -p dify up -d