---
title: "应用项目(AppProject)"
description: "应用项目（AppProject）将项目成员、命名空间和环境组织在一起，本页介绍创建、成员权限、环境命名空间和常见问题。"
sidebar_position: 2
doc_type: explanation
audience: [admin]
owner: docs-admin
last_reviewed: 2026-12-22
status: stable
---

管理员入口：**用户管理 → 应用项目**（`/k8s/cluster/kube-do.cn~v1~AppProject`）。开发者可在 [应用项目](/docs/developer/projects/#项目管理) 页面管理自己有权访问的项目。

**AppProject** 是 KDO 的项目模型：创建项目时会生成同名命名空间，并按启用的环境创建对应的环境命名空间。项目成员、角色与资源配额都围绕这些命名空间生效。

![应用项目列表](imgs/appprojects.webp)

*图：用户管理 → 应用项目 列表，展示项目名称、别名、应用环境数量和仓库数量。*

## 组件关系

```mermaid
flowchart TD
    A[AppProject 应用项目] --> B[同名命名空间]
    A --> C[项目成员与角色]
    A --> D[AppEnv 环境]
    D --> E[dev 环境命名空间]
    D --> F[test 环境命名空间]
    D --> G[stage 环境命名空间]
    D --> H[prod 环境命名空间]
    A --> I[Repository 代码仓库]
    I --> J[应用与分支流水线]
    J --> E
    J --> F
    J --> G
    J --> H
    B --> K[ResourceQuota 与 LimitRange]
```

项目的管理员可管理成员与环境，普通成员只能操作被授权的环境；每个环境命名空间独立承载应用、构建与工作负载。

## 创建应用项目

1. 进入 **用户管理 → 应用项目** 页面，点击 **创建 应用项目**。
2. 填写项目名称。名称会作为命名空间前缀，创建后不建议修改。
3. 选择需要启用的环境。常用环境为 `dev`、`test`、`stage`、`prod`。
4. 按需设置项目成员和环境权限。
5. 提交后确认同名命名空间和环境命名空间已创建。

创建完成后，在开发者控制台进入该项目，即可创建 Git 应用、运行流水线并查看环境工作负载。列表展示名称、别名、应用环境和仓库等列。

## 成员与权限

| 角色 | 流水线与环境权限 |
|---|---|
| 项目管理员 | 管理项目成员、环境和项目级配置；可管理所有环境的流水线 |
| 开发人员 | 管理 dev 环境流水线；其他环境只读 |
| 测试人员 | 管理 test 环境流水线；其他环境只读 |
| 运维人员 | 管理 dev、test、stage、prod 全部环境 |
| 只读成员 | 查看流水线、发布历史和工作负载，不能修改或运行 |

“管理”包括编辑流水线定义、手动运行和回滚。权限由平台根据成员角色和 `AppEnv.spec.type` 计算，不依赖用户对 Tekton、Repository 或环境命名空间的直接 RBAC；这样即使用户拥有项目命名空间的普通编辑权限，也不能修改生产环境流水线。

项目成员只有在被授权的环境命名空间中才能操作资源。需要跨项目访问时，应通过管理员控制台在 **用户管理 → 角色绑定** 中配置 RBAC，而不是把用户加入所有项目。

流水线权限的详细规则、Git 凭据边界和多集群行为，参见[流水线管理员视角](/docs/developer/delivery/pipelines/admin/#环境权限与流水线安全)。

## 环境命名空间

应用项目的环境命名空间通常遵循：

```text
{project}-{env}
```

例如项目 `payment` 启用 `dev` 和 `prod` 后，会使用：

```text
payment-dev
payment-prod
```

ResourceQuota、LimitRange 和网络策略应按环境分别配置。生产环境通常需要更严格的配额、更高的副本数和独立的通知渠道。

## 常见问题

### 项目创建后没有环境命名空间

确认创建项目时已勾选对应环境，并检查 AppProject 与 AppEnv 资源是否处于正常状态。环境命名空间由控制面创建，创建失败时优先查看 AppProject 事件。

### 成员看不到项目

确认用户已加入项目成员，并且角色允许访问目标环境。只加入项目但未授予环境权限时，成员无法看到环境下的工作负载。

### 可以重命名项目吗

不建议。项目名称与命名空间、Repository、流水线和工作负载绑定，重命名会影响已有资源和外部链接。需要调整名称时应新建项目并迁移应用。

### 删除项目会删除什么

删除应用项目通常会清理项目下的环境命名空间及其工作负载。执行前应确认没有需要保留的镜像、PVC、备份或外部数据。

## 相关文档

- [项目管理](/docs/developer/projects/)
- [命名空间](/docs/admin/namespaces/)
- [资源配额](/docs/admin/namespaces/resource-quotas/)
- [限制范围](/docs/admin/namespaces/limit-ranges/)
- [RBAC 权限管理](/docs/admin/access-control/rbac/)
