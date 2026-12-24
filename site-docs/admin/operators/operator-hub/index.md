---
title: "软件目录"
description: "管理员通过 生态系统 → 软件目录 浏览和安装平台提供的 Devfile、Helm Chart、Operator、事件源和构建器镜像；本页重点说明软件目录界面、类型栏位置以及 Operator 的安装与订阅流程。"
sidebar_position: 1
doc_type: explanation
audience: [admin]
owner: docs-admin
last_reviewed: 2026-12-22
status: stable
---

## 介绍

**软件目录**是管理员控制台 **生态系统** 中浏览和安装平台应用组件的入口，菜单位置为 **生态系统 → 软件目录**（`/catalog/ns/:ns`）。Operator 对应软件目录中的 **Operator** 类型；目录同时提供 Helm Chart、Devfile、事件源和构建器镜像。

:::note

Kubernetes Operator 通过 CRD 和控制器扩展 Kubernetes API，用于安装、配置、升级和修复复杂的有状态应用。KDO 通过 OLM（Operator Lifecycle Manager）管理 Operator 的订阅、版本和生命周期。

:::

![软件目录](imgs/catalog.webp)

*图：生态系统 → 软件目录，左侧边栏按类别过滤，类型栏列出 Devfile、Helm Chart、Operator、事件源和构建器镜像。*

## 软件目录界面

页面默认显示当前命名空间的目录项：

- **命名空间**：顶部下拉框显示当前命名空间（如 `admin-che`）；
- **类别过滤**：左侧边栏列出所有条目及类别，例如 AI/Machine Learning、Application Runtime、Big Data、Cloud Provider、Database、Developer Tools、Drivers and plugins、Integration & Delivery、Languages、Logging & Tracing、Modernization & Migration、Monitoring、Networking、Observability、OpenShift Optional、Security、Storage、Streaming & Messaging 和其他；
- **类型栏与数量**：在未通过 URL 预选具体类型时，**左侧边栏下方**的 **Type（类型）** 栏列出当前可用的 Devfiles、Helm Chart、Operator、事件源和构建器镜像及各自数量，点击即可切换类型；该类型栏不在页面顶部；
- **搜索与排序**：顶部工具栏支持按关键字搜索，并可切换排序方式（相关性、A-Z、Z-A）和分组；
- **目录卡片**：每个卡片显示名称、提供方和徽标（如社区 Operator、事件源），点击后可查看说明和安装选项。

目录项数量取决于集群配置的 CatalogSource，当前示例环境的统计仅用于展示界面，不代表所有环境固定值。

## Operator 的特点

1. **定制化**：每个 Operator 针对特定应用或相关服务设计。
2. **领域知识**：封装安装、配置、升级、备份和故障恢复等运维知识。
3. **自动化操作**：控制器持续监听资源变化并调和实际状态。
4. **声明式 API**：用户声明期望状态，Operator 负责实现。
5. **可观测性**：多数 Operator 集成 Prometheus 指标和日志。
6. **版本与升级**：通过频道和 CSV 管理版本升级与回滚。
7. **生态丰富**：软件目录提供认证和社区 Operator，也支持集群管理员添加自定义目录源。

## 安装流程

```mermaid
flowchart TD
    A[进入 生态系统 → 软件目录] --> B[选择命名空间]
    B --> C[按类别或类型筛选 Operator]
    C --> D[打开 Operator 详情，阅读说明和权限要求]
    D --> E[选择频道 Channel 和版本]
    E --> F[选择安装模式与批准策略]
    F --> G[创建 Subscription / OperatorGroup]
    G --> H[OLM 部署 Operator 并生成 CSV]
    H --> I[安装 Operator 提供的 CRD]
    I --> J[创建自定义资源 CR 并验证]
```

### 安装前确认

- Operator 的安装范围：All namespaces（集群级）或指定命名空间（单命名空间/多命名空间）；
- 批准策略：自动（Automatic）或手动（Manual）；
- Operator 需要的 RBAC 权限、节点访问和资源配置；
- 某些 Operator 需要固定安装到特定命名空间，具体以目录项说明为准。

### 安装后检查

1. 进入 **生态系统 → 安装的 Operators**；
2. 确认当前命名空间中的 CSV 状态为 `Succeeded`；
3. 检查 Operator 提供的 CRD 和自定义资源；
4. 按需创建 CR 实例，并验证工作负载和日志；
5. 手动批准策略下，升级前会生成待批准的 InstallPlan，需要管理员确认。

## 自定义目录源

集群管理员可以通过 CatalogSource 提供额外的 Operator 或 Helm Chart 目录源，并在软件目录中展示。建议：

- 仅添加可信来源，校验签名或镜像摘要；
- 在测试环境确认目录源可用后再用于生产；
- 为不同团队按需限制可安装的 Operator 类别；
- 定期更新目录源并清理不再使用的 Source。

## 常见问题

### Q: 软件目录加载失败或为空？

检查 CatalogSource、软件目录配置和 OLM 组件状态，确认集群可以访问目录镜像仓库，并检查当前命名空间。

### Q: 软件目录中找不到某 Operator？

确认目录源已包含该 Operator，检查集群是否可以拉取目录镜像，必要时添加自定义目录源。

### Q: 点击安装后没有生成 CSV？

检查 Subscription 和 OperatorGroup 事件，确认安装命名空间与安装模式匹配；查看 `olm` 命名空间 Operator 日志。

### Q: Operator 更新后 CR 不兼容？

先查看 CSV 升级说明和 CRD schema 变更，在测试环境验证后再升级生产环境。

## 相关页面

- [生态系统（Helm 与 Operators）](/docs/admin/operators/)
- [安装的 Operators](/docs/admin/operators/installed/)
- [命名空间](/docs/admin/namespaces/)
- [RBAC 权限模型](/docs/admin/access-control/rbac/)
