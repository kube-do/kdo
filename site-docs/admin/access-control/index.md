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

平台在用户第一次登录时会自动创建用户记录，因此新用户完成 OIDC 登录后通常会出现在 **用户管理 → 用户** 列表中。

![用户列表](imgs/users.webp)

*图：用户管理 → 用户 列表，可查看用户名称、全名、用户名和电子邮件。*

**组** 用于对用户做批量授权。组列表展示组名称、包含的用户和创建时间。对于由 OIDC 身份提供商同步的组，成员关系通常由上游身份提供商维护。

**服务帐户** 用于工作负载和自动化任务访问 Kubernetes API。服务帐户位于命名空间中，不依赖个人登录会话；在控制台中可查看服务帐户关联的保密字典和创建时间。

## 身份认证提供商

KDO 使用 OIDC 作为身份认证协议，控制台登录和用户/组同步由平台配置的 OIDC 提供商提供：

| 模式 | 说明 |
|---|---|
| Casdoor（默认推荐） | 当前平台的默认 SSO 方案，管理员通过 Casdoor 管理用户和组，OIDC Issuer 指向 Casdoor 的 OIDC 地址 |
| Keycloak（可选） | 兼容已有 Keycloak 环境或沿用 Keycloak 的部署；Keycloak 的 Realm 地址可作为 OIDC Issuer，KDC 会解析 Realm 并写入 `kdo-info` |
| 外部 OIDC | 配置符合 OIDC 规范的外部身份提供商 |

管理员可在 **管理 → 平台配置 → 身份认证** 中查看和调整 Console 登录方式、OIDC Issuer URL、Client ID、Client Secret、CA 文件和登出跳转地址。修改身份认证相关配置后，通常需要同时重启 Console 和 KDC 才能使登录和用户/组同步生效。

用户和组在 Kubernetes 中的权限由 RBAC 决定，认证提供商只负责“你是谁”和组关系；具体角色和绑定参见 [RBAC](/docs/admin/access-control/rbac/) 和 [Keycloak 用户管理](/docs/admin/access-control/keycloak/)。

## 角色与角色绑定

- **角色（Role）** 定义一组权限规则，作用域限定在命名空间内。
- **角色绑定（RoleBinding）** 将角色授予用户、组或服务帐户，使其在当前命名空间内获得权限。
- 集群级权限由 `ClusterRole` 和 `ClusterRoleBinding` 管理（如需要集群管理员权限，可由平台管理员通过命令行或平台能力配置）。
- 控制台中的角色和角色绑定列表支持按名称或类型过滤，并显示关联的角色引用、主题种类和主题名称。

## 通知偏好

个人通知偏好不再放在旧版用户菜单的“通知设置”中。当前控制台的入口为：

1. 点击右上角用户菜单；
2. 选择 **用户首选项**；
3. 打开 **通知** 标签页。

管理员如需配置全局通知渠道、事件类型、平台公告、通知记录和平台设置，请进入 **管理 → 通知**（`/notification-admin`）。顶栏铃铛打开的是告警**通知抽屉**，显示集群关键警报和其他警报，不等同于个人通知偏好设置。详见[通知中心](/docs/admin/notifications/)。

## 身份展示与排障

- 控制台会优先使用用户的全名或显示名，缺失时回退到用户名；当用户未填写全名时，列表中可能直接显示用户名或邮箱。
- 用户第一次登录后未出现在列表时，先检查 OIDC 登录是否成功，再检查 KDC 与身份提供商的连接配置和 KDC 日志。
- 组同步异常时，确认 OIDC Issuer URL、Client ID/Secret、CA 文件以及身份提供商中的 group claim 配置。
- 使用 Keycloak 的环境请同时参考 [Keycloak 用户管理](/docs/admin/access-control/keycloak/) 中的兼容性说明。

## 相关页面

- [RBAC 权限模型](/docs/admin/access-control/rbac/)
- [Keycloak 用户管理（可选模式）](/docs/admin/access-control/keycloak/)
- [平台配置](/docs/admin/platform-config/)
- [通知中心](/docs/admin/notifications/)
- [应用项目](/docs/admin/namespaces/appprojects/)
