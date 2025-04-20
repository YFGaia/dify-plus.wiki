## ⚠️ 升级前请自行做好数据备份，避免升级出问题，导致数据丢失，本项目组不对数据丢失负责

### dify-plus-1.2.0版本，对于二开新增的表迁移做了一些调整
- 之前版本：和dify官方的表放在同一个迁移历史
- 现在`dify-plus-1.2.0`：单独放到了 extend_db 文件里，独立管理

**❓ 为什么这样做**：这样不会每次跟dify的数据库升级迭代产生冲突

**😭 会导致什么**：dify-plus老版本升级数据库迁移时处于一个不存在的hash（因为原来的被我挪到extend_db去做单独管理了），导致执行 `flask db upgrade` 失败，升级数据库不成功

**🔧 怎么解决**：重置一下 `alembic_version` 的哈希，再进行升级即可


## 如何版本升级
### 非插件版本 👉 插件版本

详情官方文档：https://docs.dify.ai/zh-hans/development/migration/migrate-to-v1

### 0.0.7（基于dify 0.15.3版本） 👉 1.2.0（基于dify 1.2.0版本）
当你处于 dify-plus-0.0.7版本时，你当前数据库迁移版本：`588f1696997b`
```sql
-- 查询确认一下
SELECT * FROM "public"."alembic_version" LIMIT 1

-- 确认没问题

```



### 1.0.0-beta（基于dify 1.1.3 版本） 👉 1.2.0（基于dify 1.2.0版本）
待补充

## 正式环境升级建议
待补充

## 附：我们公司内部升级踩的坑
待补充

