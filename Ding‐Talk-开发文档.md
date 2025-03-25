#### 1. 更新代码

#### 2. 管理后台插入菜单和api权限

```sql
--  钉钉登录菜单数据，要手动插入
INSERT INTO "public"."sys_base_menus" ("id", "created_at", "updated_at", "deleted_at", "menu_level", "parent_id", "path", "name", "hidden", "component", "sort", "active_name", "keep_alive", "default_menu", "title", "icon", "close_tab") VALUES (40, '2025-03-19 11:04:42.182018+08', '2025-03-19 11:04:42.182018+08', NULL, 0, 39, 'IntegratedDingTalk', 'IntegratedDingTalk', 'f', 'view/systemIntegrated/dingTalk/index.vue', 1, '', 'f', 'f', '钉钉', 'turn-off', 'f');
INSERT INTO "public"."sys_base_menus" ("id", "created_at", "updated_at", "deleted_at", "menu_level", "parent_id", "path", "name", "hidden", "component", "sort", "active_name", "keep_alive", "default_menu", "title", "icon", "close_tab") VALUES (39, '2025-03-19 11:04:42.182018+08', '2025-03-19 11:04:42.182018+08', NULL, 0, 0, 'SystemIntegrated', 'SystemIntegrated', 'f', 'view/systemIntegrated/index.vue', 1, '', 'f', 'f', '系统集成', 'box', 'f');

INSERT INTO "public"."sys_apis" ("id", "created_at", "updated_at", "deleted_at", "path", "description", "api_group", "method") VALUES (138, '2025-03-19 11:04:42.052835+08', '2025-03-19 11:04:42.052835+08', NULL, '/gaia/system/dingtalk/link', '钉钉链接测试', '应用集成配置', 'POST');
INSERT INTO "public"."sys_apis" ("id", "created_at", "updated_at", "deleted_at", "path", "description", "api_group", "method") VALUES (137, '2025-03-19 11:04:42.052835+08', '2025-03-19 11:04:42.052835+08', NULL, '/gaia/system/dingtalk', '设置钉钉系统配置', '应用集成配置', 'POST');
INSERT INTO "public"."sys_apis" ("id", "created_at", "updated_at", "deleted_at", "path", "description", "api_group", "method") VALUES (136, '2025-03-19 11:04:42.052835+08', '2025-03-19 11:04:42.052835+08', NULL, '/gaia/system/dingtalk', '获取钉钉系统配置', '应用集成配置', 'GET');
```

#### 3. 分配权限

#### 4. [参考使用文档](https://github.com/YFGaia/dify-plus/wiki/Ding%E2%80%90Talk-%E4%BD%BF%E7%94%A8%E6%96%87%E6%A1%A3)进行配置