本文档以 Casdoor 为例，说明如何在 Dify Plus 中配置 OAuth2 单点登录。

## 参考文档

- [Casdoor 公共 API 文档](https://casdoor.org/zh/docs/basic/public-api/)

## 配置步骤
<img width="1256" alt="image" src="https://github.com/user-attachments/assets/4620a4f2-16f8-4f06-a377-199adc4fe76b" />

### 1. OAuth2 服务器地址配置

首先配置 OAuth2 服务器的基础地址：

```
http://127.0.0.1:8000
```

> 💡 **提示**：将此地址替换为您实际的 Casdoor 服务器地址。

### 2. 授权页面地址配置

配置授权码授予的 URL 路径：

```
/login/oauth/authorize?state=STATE&silentSignin=1
```

**完整授权 URL 示例**：
```
http://127.0.0.1:8000/login/oauth/authorize?application={应用名}&organization={组织名}&state=STATE&silentSignin=1
```
> 💡 **提示**：应用名 和 组织名 仅Casdoor可用，提取相关的应用名或组织名可以在
http://127.0.0.1:8000/applications
下点击具体的应用

> * 例如http://127.0.0.1:8000/applications/built-in/app-built-in那么, 应用名为: app-built-in, 组织名为: built-in

### 3. Scope 配置

配置访问权限范围（Scope）：

```
openid profile email
```

#### 可用的 Scope 说明

| Scope 名称 | 描述 | 返回信息 |
|-----------|------|---------|
| `openid` | 基础必选项 | `sub` (用户ID), `iss` (发行人), `aud` (受众) |
| `profile` | 用户资料 | 用户名称、显示名称、头像等 |
| `email` | 电子邮件 | 用户的电子邮件地址 |
| `address` | 地址信息 | 用户的地址信息 |
| `phone` | 电话号码 | 用户的电话号码 |

> ⚠️ **重要**：必须正确配置 Scope，否则获取的用户信息将不完整。

### 4. 令牌端点配置

#### 令牌端点认证方式

选择：`client_secret_post`

**说明**：`client_secret_post` 方式会将 `clientId` 和 `clientSecret` 放到请求体（表单）中发送请求。

#### 获取访问令牌 URL

配置使用客户端凭据获取访问令牌的地址：

```
/api/login/oauth/access_token
```

**完整令牌 URL 示例**：
```
http://127.0.0.1:8000/api/login/oauth/access_token
```

### 5. 获取用户信息 URL

配置获取用户信息的接口地址：

```
/api/userinfo
```

**完整用户信息 URL 示例**：
```
http://127.0.0.1:8000/api/userinfo
```

#### 用户信息返回示例

**未正确配置 Scope 时**（仅返回基础信息）：
```json
{
  "sub": "12ddcfd3-121b-4341-88f4-e790626d1bf1",
  "iss": "http://127.0.0.1:8000",
  "aud": ""
}
```

**正确配置 Scope 后**（返回完整用户信息）：
```json
{
  "sub": "7a6b4a8a-b731-48da-bc44-36ae27338817",
  "iss": "http://localhost:8000",
  "aud": "c58c...",
  "email": "admin@xxx.com",
  "name": "admin",
  "phone": "13800138000"
}
```

### 6. 用户信息映射配置

配置用户信息字段映射关系：

| 配置项 | 字段名 | 说明 |
|-------|--------|------|
| **用户名字段** | `name` | 用户的登录名或显示名称 |
| **邮箱字段** | `email` | 用户的电子邮件地址 |
| **用户唯一标识字段** | `phone` | 用户的手机号码（也可使用 `sub`） |

> 💡 **提示**：用户唯一标识字段也可以使用 `sub`（用户ID），根据实际需求选择。

### 7. 客户端凭据配置

在 Casdoor 中创建应用后，您将获得：

- **Client ID**：客户端应用的唯一标识符
- **Client Secret**：客户端应用的密钥（请妥善保管）

将这些凭据填写到 Dify Plus 的 OAuth2 配置页面中。

## 完整配置示例

以下是一个完整的配置示例总览：

```yaml
OAuth2 服务器地址: http://127.0.0.1:8000

授权页面地址: /login/oauth/authorize?state=STATE&silentSignin=1&application=application_1znt2f&organization=organization_hmujgm

获取 Token URL: /api/login/oauth/access_token

Scope: openid profile email

令牌端点认证方式: client_secret_post

获取用户信息 URL: /api/userinfo

OIDC 发现配置 URL (.well-known): 未配置

退出登录回调 URL: /api/logout

用户信息映射:

  用户名字段: name

  邮箱字段: email

  用户唯一标识字段: phone

客户端凭据:

  Client ID: <您的 Client ID>

  Client Secret: <您的 Client Secret>
```

## 常见问题

### Q1: 为什么获取到的用户信息不完整？

**A**: 请检查 Scope 配置是否正确。必须包含 `openid profile email` 才能获取完整的用户信息。

### Q2: 认证失败怎么办？

**A**: 请检查以下几点：
1. OAuth2 服务器地址是否正确
2. Client ID 和 Client Secret 是否正确
3. 令牌端点认证方式是否选择为 `client_secret_post`
4. Casdoor 应用配置中的回调地址是否正确

### Q3: 可以使用其他 OAuth2 服务提供商吗？

**A**: 可以。本文档以 Casdoor 为例，但配置方法适用于所有标准的 OAuth2 服务提供商。只需根据具体提供商的文档调整相应的 URL 和字段映射即可。

### Q4: OIDC 发现配置 URL 是什么？

**A**: OIDC（OpenID Connect）发现配置 URL（通常是 `/.well-known/openid-configuration`）可以自动获取 OAuth2 服务的配置信息。如果您的服务提供商支持，配置此项可以简化设置过程。对于 Casdoor，此项可选。

## 安全建议

1. **使用 HTTPS**：在生产环境中，务必使用 HTTPS 协议来保护数据传输安全
2. **保护 Client Secret**：不要将 Client Secret 提交到版本控制系统或公开位置
3. **定期更新凭据**：定期更换 Client Secret 以提高安全性
4. **最小权限原则**：只申请必要的 Scope 权限

## 参考资源

- [OAuth 2.0 官方文档](https://oauth.net/2/)
- [OpenID Connect 规范](https://openid.net/connect/)
- [Casdoor 文档](https://casdoor.org/zh/docs/)

---

如有问题或需要帮助，请参考 [Dify Plus 文档](README.md) 或提交 Issue。

