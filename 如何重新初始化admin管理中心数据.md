# ⚠️ 温馨提示：做任何删除数据操作时，最好都备份一下数据，以免丢失重要数据
## 1. 删除表数据
```sql
DROP TABLE IF EXISTS sys_user_global_codes, app_request_tests_extend, app_request_test_batches_extend, account_ding_talk_extend, exa_file_chunks, exa_customers, exa_files, sys_params, sys_export_template_join, sys_export_template_condition, sys_auto_code_packages, sys_authority_btns, sys_operation_records, sys_auto_code_histories, jwt_blacklists, exa_file_upload_and_downloads, sys_export_templates, sys_base_menu_btns, sys_base_menu_parameters, sys_dictionary_details, sys_dictionaries, sys_data_authority_id, sys_authority_menus, sys_base_menus, sys_user_authority, sys_authorities, sys_users, casbin_rule, sys_ignore_apis, sys_apis CASCADE;
```

## 2. 配置文件的pgsql配置重置为空
```yaml

pgsql:
    prefix: ""
    port: "5432"
    config: sslmode=disable TimeZone=Asia/Shanghai
    db-name:
    username:
    password:
    path:
    engine: ""
    log-mode: error
    max-idle-conns: 10
    max-open-conns: 100
    singular: false
    log-zap: false
```

## 3. 重启admin-server

## 4. 重新走一遍管理中心admin的初始化数据流程