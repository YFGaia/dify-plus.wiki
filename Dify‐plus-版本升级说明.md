## ⚠️ 升级前请自行做好数据备份，避免升级出问题，导致数据丢失，本项目组不对数据丢失负责
⚠️ 升级前记得备份数据！

⚠️ 升级前记得备份数据！

⚠️ 升级前记得备份数据！

### dify-plus-1.2.0版本，对于二开新增的表迁移做了一些调整
- 之前版本：和dify官方的表放在同一个迁移历史
- 现在`dify-plus-1.2.0`：单独放到了 extend_db 文件里，独立管理

**❓ 为什么这样做**：这样不会每次跟dify的数据库升级迭代产生冲突

**😭 会导致什么**：dify-plus老版本升级数据库迁移时处于一个不存在的hash（因为原来的被我挪到extend_db去做单独管理了），导致执行 `flask db upgrade` 失败，升级数据库不成功，如下
```shell
-- api报错信息
2025-04-20 11:57:53 Preparing database migration...
2025-04-20 11:57:53 Starting database migration.
2025-04-20 11:57:53 INFO  [alembic.runtime.migration] Context impl PostgresqlImpl.
2025-04-20 11:57:53 INFO  [alembic.runtime.migration] Will assume transactional DDL.
2025-04-20 11:57:53 ERROR [flask_migrate] Error: Can't locate revision identified by '588f1696997b'
```

**🔧 怎么解决**：重置一下 `alembic_version` 的哈希，再进行升级即可


## 如何版本升级
### ⬆️ 非插件版本 👉 插件版本

详情官方文档：https://docs.dify.ai/zh-hans/development/migration/migrate-to-v1

### ⬆️ 0.0.7（基于dify 0.15.3版本） 👉 1.2.0（基于dify 1.2.0版本）
当你处于 dify-plus-0.0.7版本时，你当前数据库迁移版本：`588f1696997b`，需要手动更新一下正确的迁移版本

- 如何执行（本地搭建pgsql）
```sql
-- 查询当前数据库迁移版本
SELECT * FROM public.alembic_version;
-- 更新到正确的版本
UPDATE public.alembic_version SET version_num = 'a91b476a53de' WHERE version_num = '588f1696997b'；
```

- 如何执行（docker环境）
```shell
## 查询当前迁移版本
docker ps --filter "ancestor=postgres:15-alpine" --format "{{.ID}}" | xargs -I {} docker exec {} psql -U postgres -d dify -c "SELECT * FROM public.alembic_version;"

## 确认当前迁移版本等于`588f1696997b`，再执行更新
docker ps --filter "ancestor=postgres:15-alpine" --format "{{.ID}}" | xargs -I {} docker exec {} psql -U postgres -d dify -c "UPDATE public.alembic_version SET version_num = 'a91b476a53de' WHERE version_num = '588f1696997b'"
```

然后其他升级就按照[dify官方插件版本的升级步骤](https://docs.dify.ai/zh-hans/development/migration/migrate-to-v1)就可以了


### ⬆️ 1.0.0-beta（基于dify 1.1.3 版本） 👉 1.2.0（基于dify 1.2.0版本）
当你处于 dify-plus-1.0.0-beta版本时，你当前数据库迁移版本：`8105570f52ac `，需要手动更新一下正确的迁移版本

- 如何执行（本地搭建pgsql）
```sql
-- 查询当前数据库迁移版本
SELECT * FROM public.alembic_version;
-- 更新到正确的版本
UPDATE public.alembic_version SET version_num = 'd20049ed0af6' WHERE version_num = '8105570f52ac'；
```

- 如何执行（docker环境）
```shell
## 查询当前迁移版本
docker ps --filter "ancestor=postgres:15-alpine" --format "{{.ID}}" | xargs -I {} docker exec {} psql -U postgres -d dify -c "SELECT * FROM public.alembic_version;"

## 确认当前迁移版本等于`8105570f52ac`，再执行更新
docker ps --filter "ancestor=postgres:15-alpine" --format "{{.ID}}" | xargs -I {} docker exec {} psql -U postgres -d dify -c "UPDATE public.alembic_version SET version_num = 'd20049ed0af6' WHERE version_num = '8105570f52ac'"
```

## 正式环境升级建议
建议完全部署一个新环境，新数据库，走一遍流程，把每一个步骤写好，以免出问题，影响线上用户

## 附：我们公司内部升级踩的坑
1. 更新dify时，dify对数据量大的表(如 messages、workflow_node_executions)进行加了字段，如果表数据量太大，会导致 `flask db upgrade` 执行不动
2. 升级插件版本时，我们在非插件版本开发了几个内部的工具，编排了很多工作流，导致新插件版本需要对每个工作流都进行替换，替换和测试非常耗时
3. 之前有引用过非插件版本的自定义开发工具的历史记录，会显示不出来了，直接报500，因为工具名称对应不上新的插件版本了
