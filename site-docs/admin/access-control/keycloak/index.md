---
title: "Keycloak 用户管理（可选）"
description: "Keycloak 是 KDO 支持的可选 OIDC 身份提供商之一。当前平台默认推荐 Casdoor；已有 Keycloak 环境可继续使用 Keycloak，通过 OIDC 为控制台提供登录和用户、组信息。"
sidebar_position: 3
doc_type: explanation
audience: [admin]
owner: docs-admin
last_reviewed: 2026-12-22
status: stable
---

## 介绍

KDO 使用 OpenID Connect（OIDC）完成控制台登录和用户/组同步。平台当前默认的 SSO 方案是 **Casdoor**；**Keycloak** 作为兼容的身份提供商继续受支持，适用于已有 Keycloak 或需要沿用 Keycloak Realm 的部署。

Keycloak 负责管理用户、组和登录认证，Kubernetes 和 KDO 控制台负责 RBAC 授权。Keycloak 中的用户和组通过 OIDC 提供给 Console 和 KDC 使用，最终能操作哪些资源由 Kubernetes 的 Role/RoleBinding 或 ClusterRole/ClusterRoleBinding 决定。

```mermaid
flowchart LR
    U[用户浏览器] --> C[KDO 控制台]
    C --> K[Keycloak OIDC Provider]
    C --> API[Kubernetes API Server]
    K -->|OIDC Token / User 与 Groups| C
    C -->|携带身份访问| API
    KDC[KDC] -->|读取 Realm / 同步用户与组| K
```

## 何时选择 Keycloak

| 场景 | 建议 |
|---|---|
| 新部署、没有既有身份系统 | 使用默认的 Casdoor，配置更简单 |
| 已有 Keycloak，且用户、组和客户端已维护在其中 | 使用 Keycloak，将 OIDC Issuer 指向现有 Realm |
| 需要兼容旧版 KDO 配置 | 继续使用 Keycloak，并核对平台配置中的 OIDC 参数 |
| 使用其他兼容 OIDC 的 IdP | 在平台配置中选择 OIDC，并填写外部 IdP 的 Issuer、Client ID 和 Secret |

> 不要同时把 Console 和 KDC 指向不同的用户/组来源，否则登录身份与 KDC 同步结果不一致，会出现用户能登录但看不到组或权限异常的问题。

## 配置入口

在管理员控制台进入 **管理 → 平台配置**，打开 **身份认证** 标签页。关键字段包括：

| 字段 | 说明 |
|---|---|
| Console 登录方式 | 选择使用默认（OpenShift OAuth）、`openshift`、`oidc` 或 `disabled`。使用 Keycloak 时通常设置为 `oidc`。 |
| OIDC Issuer URL | Keycloak Realm 的 URL，格式为 `https://<keycloak-host>/realms/<realm>`。控制台会将其作为 OIDC Issuer，KDC 会解析 Realm 名称用于用户和组同步。 |
| OIDC Client ID | 在 Keycloak 中创建的 OIDC 客户端 ID。 |
| OIDC Client Secret | 客户端密钥；填写后由平台保存，界面不会回显明文。留空表示保留已保存的值。 |
| OIDC/Casdoor CA 文件 | 如果 Keycloak 使用自签名或私有 CA 证书，可填写 Console 和 KDC Pod 内均可访问的 CA 文件路径；留空时 KDC 连接 Keycloak 会跳过 TLS 校验。 |
| 登出后跳转地址 | 用户退出登录后跳转的 Console 地址。 |

修改 OIDC Issuer、Client ID/Secret 或 CA 等身份认证配置后，通常需要**重启 Console 和 KDC** 才能让登录和同步完全生效。可在 **平台配置** 页面使用“应用并重启 Console”和“重启 KDC”，并查看配置状态是否已同步。

## Keycloak 侧准备

1. 在 Keycloak 中创建或使用现有 Realm，例如 `kubedo`。
2. 创建 OIDC Client：
   - Client authentication 开启（机密客户端）；
   - Valid redirect URIs 包含 Console 的访问地址和回调地址，例如 `https://console.example.com/*`；
   - Web origins 按控制台域名配置；
   - 记录 Client ID 和 Client Secret。
3. 确认用户和组已创建，并为需要登录控制台的用户设置密码或接入企业身份源。
4. 如果使用自签名证书，将 CA 证书挂载到 Console 和 KDC Pod 都可读取的路径，并在平台配置中填写该路径。
5. 确认 Keycloak 的 `groups` claim 能被 Console/KDC 读取；用户所属的组会作为 Kubernetes 身份中的 Groups 参与 RBAC 判断。

## 用户和组在控制台中的展示

在管理员控制台进入 **用户管理**：

- **用户**：查看 Keycloak 用户登录后同步到平台的身份记录，包括名称、全名、用户名和电子邮件。
- **组**：查看从身份提供商同步或平台记录的组及成员。
- **服务帐户**：管理命名空间内工作负载使用的 Kubernetes ServiceAccount，不属于 Keycloak 用户。
- **角色 / 角色绑定**：配置 Kubernetes RBAC；Keycloak 中的组可以绑定到 RoleBinding 的 Subject。

如果用户能通过 Keycloak 登录，但在控制台用户列表或组中看不到预期结果，先确认登录后 KDC 是否已完成同步，再检查 OIDC Issuer、Client 凭据和 KDC 日志。

## 通知与个人偏好

个人通知偏好不在 Keycloak 中配置，也不在旧版“通知设置”菜单中。当前控制台入口为：右上角用户菜单 → **用户首选项** → **通知**。全局通知渠道和通知服务配置由管理员在 **管理 → 通知** 中管理。

## 验证与排障

1. 打开 Console 登录页，确认会跳转到 Keycloak 登录页面。
2. 使用测试用户登录，确认登录后右上角显示正确用户名。
3. 进入 **用户管理 → 用户 / 组** 检查同步结果。
4. 在普通用户账号下确认其只拥有所属项目或命名空间的权限，避免误授予 `cluster-admin`。
5. 若登录报错 `issuer` 不匹配或回调失败，核对 Console 访问地址、Keycloak Client 的 Valid redirect URIs，以及 OIDC Issuer URL 是否完全一致（包括协议、端口、路径和结尾斜杠）。
6. 若 KDC 无法同步，检查 CA 文件路径、Client Secret 和网络连通性；必要时临时查看 KDC 日志定位。

## 从 Keycloak 迁移到 Casdoor

如果计划从 Keycloak 切换到默认 Casdoor：

1. 在 Casdoor 中创建应用并配置 OIDC 回调地址；
2. 在 **平台配置 → 身份认证** 中把 OIDC Issuer URL、Client ID、Client Secret 和 CA 文件更新为 Casdoor 配置；
3. 确认用户和组已在 Casdoor 中准备或同步；
4. 重启 Console 和 KDC，并使用测试账号验证登录、组映射和 RBAC；
5. 验证通过前保留原 Keycloak 配置记录，便于回退。

## 相关页面

- [用户管理](/docs/admin/access-control/)
- [RBAC 权限模型](/docs/admin/access-control/rbac/)
- [平台配置](/docs/admin/platform-config/)
- [通知中心](/docs/admin/notifications/)
