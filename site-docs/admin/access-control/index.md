---
title: "用户管理"
description: "管理员通过用户管理菜单查看用户、组、服务帐户、角色和角色绑定，管理身份展示和平台权限。平台默认支持 Casdoor/OIDC，Keycloak 和外部 OIDC 也可按平台配置接入。"
sidebar_position: 7
doc_type: explanation
audience: [admin]
owner: docs-admin
last_reviewed: 2026-12-22
status: stable
---

:::note

访问控制是集群安全的重要组成部分。管理员控制台的 **用户管理** 分组集中提供身份、用户组、服务帐户、角色、角色绑定，以及节点、命名空间、应用项目、资源配额、限制范围和自定义资源定义等资源入口。

:::

## 用户管理菜单

在管理员控制台左侧导航展开 **用户管理**，可看到以下资源类型：

| 菜单 | 资源 | 范围 | 典型用途 |
|---|---|---|---|
| 用户 | `User` | 集群级 | 查看已登录或被创建的平台用户 |
| 组 | `Group` | 集群级 | 查看平台用户组及成员 |
| 服务帐户 | `ServiceAccount` | 命名空间级 | 为工作负载和自动化任务提供集群内身份 |
| 角色 | `Role` | 命名空间级 | 定义命名空间内的资源操作权限 |
| 角色绑定 | `RoleBinding` | 命名空间级 | 将角色授予用户、组或服务帐户 |
| 节点 | `Node` | 集群级 | 查看节点状态、资源和终端 |
| 命名空间 | `Namespace` | 集群级 | 创建和维护工作负载隔离单元 |
| 应用项目 | `AppProject` | 集群级 | 以项目形式组织环境、应用和成员 |
| 资源配额 | `ResourceQuota` | 命名空间级 | 限制命名空间的资源总量 |
| 限制范围 | `LimitRange` | 命名空间级 | 限制和默认单个容器/容器组的资源 |
| 自定义资源定义 | `CustomResourceDefinition` | 集群级 | 管理集群扩展的 API 资源类型 |

> 提示：集群范围资源（如节点、命名空间、应用项目、自定义资源定义）需要相应集群级权限；命名空间范围的资源取决于当前选中的命名空间。

## 用户和组

在当前平台的用户列表中，管理员可以查看：

- **名称**：用户对象的名称，通常与登录身份对应；
- **全名**：显示名；
- **用户名**：登录系统使用的用户名；
- **电子邮件**：账号绑定的邮箱；
- **操作**：查看或编辑用户。

用户记录**并非只在首次登录时自动创建**：KDC 会约每 5 分钟从平台配置的身份提供商（Provider）同步一次用户和组，并写回 `User` / `Group` 资源；同步失败时会在下一周期重试。管理员也可以在控制台 **用户管理 → 用户** 点击创建用户，填写用户名、邮箱、全名、电话和初始密码；已有用户可以编辑邮箱、全名、电话、启用状态。本地创建的用户和组直接写入 `User` / `Group` 资源，无需等待提供商同步即可用于 RBAC 和项目成员配置。企业微信、钉钉、飞书 ID 等由身份提供商同步的字段在控制台只读，不能手工修改。

![用户列表](imgs/users.webp)

*图：用户管理 → 用户 列表，可查看用户名称、全名、用户名和电子邮件。*

**组** 用于对用户做批量授权。组列表展示组名称、包含的用户和创建时间；管理员可以在控制台创建本地组并添加/移除成员，也可以在组详情中编辑。由 OIDC 身份提供商同步的组会由 KDC 定期对齐成员关系；本地创建的用户和组不会在同步过程中被删除，可以与同步身份并存。

**服务帐户** 用于工作负载和自动化任务访问 Kubernetes API。服务帐户位于命名空间中，不依赖个人登录会话；在控制台中可查看服务帐户关联的保密字典和创建时间。

## 身份认证提供商

KDO 使用 OIDC 作为身份认证协议，控制台登录和用户/组同步由平台配置的 OIDC 提供商提供：

| 模式 / KDC 用户同步 Provider | 说明 |
|---|---|
| Casdoor（`casdoor`，默认推荐） | 当前平台的默认 SSO 方案，管理员通过 Casdoor 管理用户和组，OIDC Issuer 指向 Casdoor 的 OIDC 地址；KDC 同步还需配置 Casdoor 服务地址和组织（`auth.casdoorEndpoint`、`auth.casdoorOrganization`） |
| Keycloak（`keycloak`，可选） | 兼容已有 Keycloak 环境或沿用 Keycloak 的部署；Keycloak 的 Realm 地址可作为 OIDC Issuer，KDC 会解析 Realm 并写入 `kdo-info`；同步还需配置 Keycloak Admin URL、管理员用户名和密码 |
| Dex（`dex`） | 消费 Dex 的 gRPC 密码用户列表；KDC 同步需配置 Dex gRPC 地址及可选的 CA、客户端证书和私钥。Dex 不提供原生组列表，因此不会同步组 |
| 外部 OIDC | 配置符合 OIDC 规范的外部身份提供商；KDC 用户同步仍需按其类型设置 `auth.oidcProvider`，否则不会同步用户/组 |

管理员可在 **管理 → 平台配置 → 身份认证** 中查看和调整 Console 登录方式、OIDC Issuer URL、Client ID、Client Secret 或 Secret 文件、CA 文件、登出跳转地址，以及 **KDC 用户同步 Provider**、Keycloak/Casdoor/Dex 的 Provider 参数和 `groupsPrefix`。`groupsPrefix` 必须与 kube-apiserver 的 `groups.prefix` 一致（KDO 安装默认通常为 `kdo:`），否则 RBAC 组授权会静默失效。敏感凭据优先使用挂载到 Pod 的 `clientSecretFile` 或外部 Secret（如 `kubedo-system/console-secrets`），不建议在平台配置中明文长期保存。修改身份认证相关配置后，通常需要同时重启 Console 和 KDC 才能使登录和用户/组同步生效。

用户和组在 Kubernetes 中的权限由 RBAC 决定，认证提供商只负责“你是谁”和组关系；具体角色和绑定参见 [RBAC](/docs/admin/access-control/rbac/) 和 [Keycloak 用户管理](/docs/admin/access-control/keycloak/)。

## 角色与角色绑定

- **角色（Role）** 定义一组权限规则，作用域限定在命名空间内。
- **角色绑定（RoleBinding）** 将角色授予用户、组或服务帐户，使其在当前命名空间内获得权限；命名空间详情页的 **项目访问** 页面也可用于分配和查看命名空间成员权限。
- 集群级权限由 `ClusterRole` 和 `ClusterRoleBinding` 管理。`cluster-admin` 是内置的 **ClusterRole**，不是默认组；需要集群管理员权限时，应由平台/集群管理员显式给用户、组或 ServiceAccount 绑定 `cluster-admin` ClusterRole，而不是依赖默认组。
- 控制台中的角色和角色绑定列表支持按名称或类型过滤，并显示关联的角色引用、主题种类和主题名称。

## 通知偏好

个人通知偏好不再放在旧版用户菜单的“通知设置”中。当前控制台的入口为：

1. 点击右上角用户菜单；
2. 选择 **用户首选项**；
3. 打开 **通知** 标签页。

管理员如需配置全局通知渠道、事件类型、平台公告、通知记录和平台设置，请进入 **管理 → 通知**（`/notification-admin`）。顶栏铃铛打开的是告警**通知抽屉**，显示集群关键警报和其他警报，不等同于个人通知偏好设置。详见[通知中心](/docs/admin/notifications/)。

## 身份展示与排障

- 控制台会优先使用用户的全名或显示名，缺失时回退到用户名；当用户未填写全名时，列表中可能直接显示用户名或邮箱。
- 同步的用户/组最长约 5 分钟后才出现在列表中；如已等待超过一个同步周期仍未出现，先检查 OIDC 登录和 `auth.oidcProvider` 配置，再检查 KDC 与身份提供商的连接配置和 KDC 日志。也可以在控制台创建本地用户或组进行验证。
- 组同步异常时，确认 OIDC Issuer URL、Client ID/Secret、CA 文件、KDC 用户同步 Provider、`groupsPrefix` 以及身份提供商中的 group claim 配置。
- 本地用户/组和身份提供商同步的用户/组可以同时存在；本地对象由 KDC 保留，不会因 Provider 列表中不存在而被删除。
- 使用 Keycloak 的环境请同时参考 [Keycloak 用户管理](/docs/admin/access-control/keycloak/) 中的兼容性说明。

## 相关页面

- [RBAC 权限模型](/docs/admin/access-control/rbac/)
- [Keycloak 用户管理（可选模式）](/docs/admin/access-control/keycloak/)
- [平台配置](/docs/admin/platform-config/)
- [通知中心](/docs/admin/notifications/)
- [应用项目](/docs/admin/namespaces/appprojects/)
