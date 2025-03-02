# 这里记录一些用户问得比较多的问题

## 关于提问前，建议阅读一下这篇文章
[提问的智慧](https://github.com/tvvocold/How-To-Ask-Questions-The-Smart-Way)

## 关于多租户（多工作空间）问题
这个需要dify授权才可以，所以**dify-plus没有开发多租户**的功能，如有需要，需要自行找dify官方授权哦～

## 关于管理中心的管理员从哪里来
dify用户表的第一个用户即是管理中心的管理员账号，在管理中心初始化时会写入配置

## 关于admin-server的配置问题

admin-server的pgsql不需要手动修改配置，而是在管理中心的初始化页面会让你填相关的数据库信息，会自动写入到配置里

## 管理中心，模型管理 -> 同步模型，提示“获取失败:请在配置里设置系统默认工作区ID`SUPER ADMIN TENANT ID`”
`SUPER ADMIN TENANT ID`这个配置在管理中心初始化数据的时候会写入到配置里，是管理员的工作空间ID