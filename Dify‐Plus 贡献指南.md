## 项目介绍

在原有 Dify 的基础中，该项目做了一些二开以及新增了管理中心的功能，原先这些功能只是在我们企业内部使用，对外交流后发现很多伙伴也遇到我们相同一些痛点，故将我们的二开内容进行开源，欢迎大家一起交流。

简而言之：该项目基于 [gin-vue-admin](https://github.com/flipped-aurora/gin-vue-admin)做了 Dify 的管理中心，基于 [Dify](https://github.com/langgenius/dify)做了一些适合企业场景的二开功能。

即 _Dify-Plus_ = _管理中心_ + _Dify 二开_

欢迎社区伙伴来 dify-plus 贡献，本项目基于 dify 进行二开包括不限于以下

## 在开始之前

[查找](https://github.com/YFGaia/dify-plus/issues?q=is:issue+is:open)现有问题，或 [创建](https://github.com/YFGaia/dify-plus/issues/new/choose)一个新问题。我们将问题分为两类：

### 功能请求：

*   如果您要提出新的功能请求，请解释所提议的功能的目标，并尽可能提供详细的上下文。
    
*   如果您想从现有问题中选择一个，请在其下方留下评论表示您的意愿。
    

相关方向的团队成员将参与其中。如果一切顺利，他们将批准您开始编码。在此之前，请不要开始工作，以免我们提出更改导致您的工作付诸东流。

根据所提议的功能所属的领域不同，您可能需要与不同的团队成员交流。以下是我们团队成员目前正在从事的各个领域的概述：

|  团队成员  |  工作范围  |
| --- | --- |
|  [@famousmai](https://github.com/famousmai)  |  二开功能主要开发  |
|  [@barlowliu](https://github.com/barlowliu)  |  产品整体方向和架构  |

事项优先级：

|  功能类型  |  优先级  |
| --- | --- |
|  被团队成员标记为高优先级的功能  |  高优先级  |
|  在 [community feedback board](https://github.com/YFGaia/dify-plus/discussions/categories/feedbacks) 内反馈的常见功能请求  |  中等优先级  |
|  非核心功能和小幅改进  |  低优先级  |
|  有价值但不紧急  |  未来功能  |

### 其他任何事情（例如 bug 报告、性能优化、拼写错误更正）：

*   立即开始编码。
    

事项优先级：

|  Issue 类型  |  优先级  |
| --- | --- |
|  核心功能的 Bugs（例如无法登录、应用无法工作、安全漏洞）  |  紧急  |
|  非紧急 bugs, 性能提升  |  中等优先级  |
|  小幅修复(错别字, 能正常工作但存在误导的 UI)  |  低优先级  |

## 安装

以下是设置 Dify-Plus 进行开发的步骤：

### 1. Fork 该仓库

### 2. 克隆仓库

从终端克隆代码仓库：

```plaintext
git clone git@github.com:<github_username>/dify-plus.git
```

### 3. 验证依赖项

Dify-plus 依赖以下工具和库：

*   [Docker](https://www.docker.com/)
    
*   [Docker Compose](https://docs.docker.com/compose/install/)
    
*   [Node.js v18.x (LTS)](http://nodejs.org)
    
*   [pnpm](https://pnpm.io/)
    
*   [Python](https://www.python.org/)version 3.11.x or 3.12.x
    
*   [Golang](https://go.dev/)
    

### 4. 安装

Dify-Plus 由后端和前端和管理中心后端和管理中心前端组成。

[部署详细步骤（源码部署）](https://github.com/YFGaia/dify-plus/wiki/%E9%83%A8%E7%BD%B2%E8%AF%A6%E7%BB%86%E6%AD%A5%E9%AA%A4%EF%BC%88%E6%BA%90%E7%A0%81%E9%83%A8%E7%BD%B2%EF%BC%89)

[部署详细步骤（docker‐compose）](https://github.com/YFGaia/dify-plus/wiki/%E9%83%A8%E7%BD%B2%E8%AF%A6%E7%BB%86%E6%AD%A5%E9%AA%A4%EF%BC%88docker%E2%80%90compose%EF%BC%89)

    
如果遇到问题，可以查看我们的 [Q&A](https://github.com/YFGaia/dify-plus/wiki/Q&A)，或者查看dify官方的[本地部署常见问题](https://docs.dify.ai/zh-hans/learn-more/faq/install-faq)


### 5. 在浏览器中访问 Dify-Plus

为了验证您的设置

*   访问 dify： 打开浏览器并访问 [http://localhost:3000](http://localhost:3000)（默认或您自定义的 URL 和端口）。
    
*   访问管理中心：打开浏览器并访问 http://localhost:8081（默认或您自定义的 URL 和端口）。

现在您应该看到 Dify-Plus 正在运行。

## 开发

为了帮助您快速了解您的贡献在哪个部分，以下是 Dify-Plus 后端和前端和管理中心前后端后端的简要注释大纲：

### 后端

Dify-Plus 的后端使用 Python 编写，使用 [Flask](https://flask.palletsprojects.com/en/3.0.x/)框架。它使用 [SQLAlchemy](https://www.sqlalchemy.org/)作为 ORM，使用 [Celery](https://docs.celeryq.dev/en/stable/getting-started/introduction.html)作为任务队列。授权逻辑通过 Flask-login 进行处理。

```plaintext
[api/]
├── constants             // 用于整个代码库的常量设置。
├── controllers           // API 路由定义和请求处理逻辑。
├── core                  // 核心应用编排、模型集成和工具。
├── docker                // Docker 和容器化相关配置。
├── events                // 事件处理和处理。
├── extensions            // 与第三方框架/平台的扩展。
├── fields                // 用于序列化/封装的字段定义。
├── libs                  // 可重用的库和助手。
├── migrations            // 数据库迁移脚本。
├── models                // 数据库模型和架构定义。
├── services              // 指定业务逻辑。
├── storage               // 私钥存储。
├── tasks                 // 异步任务和后台作业的处理。
└── tests
```

### 前端

该网站使用基于 Typescript 的 [Next.js](https://nextjs.org/)模板进行引导，并使用 [Tailwind CSS](https://tailwindcss.com/)进行样式设计。[React-i18next](https://react.i18next.com/)用于国际化。

```plaintext
[web/]
├── app                   // 布局、页面和组件
│   ├── (commonLayout)    // 整个应用通用的布局
│   ├── (shareLayout)     // 在特定会话中共享的布局
│   ├── activate          // 激活页面
│   ├── components        // 页面和布局共享的组件
│   ├── install           // 安装页面
│   ├── signin            // 登录页面
│   └── styles            // 全局共享的样式
├── assets                // 静态资源
├── bin                   // 构建步骤运行的脚本
├── config                // 可调整的设置和选项
├── context               // 应用中不同部分使用的共享上下文
├── dictionaries          // 语言特定的翻译文件
├── docker                // 容器配置
├── hooks                 // 可重用的钩子
├── i18n                  // 国际化配置
├── models                // 描述数据模型和 API 响应的形状
├── public                // 如 favicon 等元资源
├── service               // 定义 API 操作的形状
├── test
├── types                 // 函数参数和返回值的描述
└── utils                 // 共享的实用函数
```

### 管理中心

是基于 [gin-vue-admin](https://gin-vue-admin.com/guide/introduce/project.html) 进行开发的

#### 后端

详见：[https://gin-vue-admin.com/guide/server/](https://gin-vue-admin.com/guide/server/)

#### 前端

详见：[https://gin-vue-admin.com/guide/web/](https://gin-vue-admin.com/guide/web/)

## 提交你的 PR

最后，是时候向我们的仓库提交一个拉取请求（PR）了。对于重要的功能，我们首先将它们合并到 `develop` 分支进行测试，然后再合并到 `main` 分支。如果你遇到合并冲突或者不知道如何提交拉取请求的问题，请查看 [GitHub 的拉取请求教程](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests)。

就是这样！一旦你的 PR 被合并，你将成为我们 README 中的贡献者。

## 获取帮助

如果你在贡献过程中遇到困难或者有任何问题，可以通过相关的 GitHub 问题提出你的疑问，或者加入我们的微信群进行快速交流。