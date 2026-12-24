---
title: "生态系统（Helm 与 Operators）"
description: "管理员通过左侧 生态系统 菜单管理 Helm 应用、软件目录（Operator/Helm Chart 等目录项）和安装的 Operators，用于部署中间件、扩展 Kubernetes API 和管理 Operator 生命周期。"
sidebar_position: 10
doc_type: explanation
audience: [admin]
owner: docs-admin
last_reviewed: 2026-12-22
status: stable
---

## 介绍

管理员控制台的 **生态系统** 菜单面向平台和集群管理员，负责管理可复用的应用组件和 Kubernetes 扩展。当前包含三个入口：

| 菜单 | 路径 | 用途 |
|---|---|---|
| **Helm应用** | 生态系统 → Helm应用（`/helm`） | 查看和创建 Helm 发布，部署中间件、第三方服务或平台组件 |
| **软件目录** | `生态系统 → 软件目录`（`/catalog/ns/:ns`） | 浏览平台提供的 Devfiles、Helm Chart、Operator、事件源和构建器镜像，安装 Operator 或创建应用 |
| **安装的 Operators** | `生态系统 → 安装的 Operators`（`/k8s/ns/:ns/operators.coreos.com~v1alpha1~ClusterServiceVersion`） | 查看当前命名空间中已安装的 Operator（CSV）及其状态 |

> Operators 统一通过 **生态系统 → 软件目录** 浏览和安装，并在 **生态系统 → 安装的 Operators** 中管理；Operator 由 OLM 安装并以 CSV（ClusterServiceVersion）形式展示。页面和文档统一使用 **软件目录** 与 **生态系统** 的命名。

![Helm 应用](imgs/helm-applications.webp)

*图：生态系统 → Helm 应用，示例环境暂未创建 Helm 发布，可点击“浏览目录”发现可用 Chart。*

## 交付方式对比

| 方式 | 管理对象 | 适用场景 | 管理入口 |
|---|---|---|---|
| **Helm 应用** | Helm Release / Chart | 安装 MySQL、Redis、Kafka 等中间件或第三方应用 | 生态系统 → Helm应用 |
| **软件目录** | CatalogSource 提供的目录项 | 浏览 Operator、Helm Chart、Devfile、事件源和构建器 | 生态系统 → 软件目录 |
| **安装的 Operators** | ClusterServiceVersion（CSV） | 查看 Operator 安装状态、批准升级和卸载 Operator | 生态系统 → 安装的 Operators |

## 应用交付流程

```mermaid
flowchart TD
    A[生态系统] --> B{选择交付方式}
    B --> C[Helm应用]
    B --> D[软件目录]
    D --> E[选择 Operator / Chart / Devfile]
    C --> F[选择 Chart、版本和 namespace]
    F --> G[填写 values 参数]
    G --> H[创建 Helm 发布]
    E --> I[选择安装命名空间和批准策略]
    I --> J[创建 Subscription]
    J --> K[OLM 部署 Operator 并生成 CSV]
    K --> L[安装 CRD]
    L --> M[创建自定义资源 CR]
    H --> N[应用运行与维护]
    M --> N
```

## Helm 应用

Helm 是 Kubernetes 的包管理器。KDO 控制台的 Helm 页面支持：

- 按命名空间查看 Helm 发布列表和状态；
- 浏览 Chart 目录，选择 Chart 版本；
- 通过表单或 YAML 编辑 `values.yaml`；
- 升级、回滚和查看发布历史。

典型流程：

1. 进入 **生态系统 → Helm应用**；
2. 点击 **创建**，选择命名空间、Helm 仓库和 Chart；
3. 填写版本和 values 参数；
4. 提交后平台创建 Helm 发布并部署工作负载；
5. 检查发布状态、Pod 和关联资源。

管理员应维护可信的 Helm 仓库，审查 Chart 中的镜像、RBAC、资源和持久化配置，并在生产环境使用固定版本。

## 软件目录

进入 **生态系统 → 软件目录** 后，默认打开当前命名空间的目录。页面**左侧边栏**上方按类别过滤，例如 AI/Machine Learning、Application Runtime、Big Data、Database、Developer Tools、Monitoring、Security、Storage 等；在未预选具体类型时，**左侧边栏下方**的 **类型** 栏列出各目录类型及数量，可在其中切换：

- **Devfiles**：开发者可直接使用的示例应用和项目环境定义；
- **Helm Chart**：可安装到当前命名空间的 Helm Chart；
- **Operator**：由认证或社区目录提供的 Operator；
- **事件源**：Knative Eventing 等场景使用的事件源；
- **构建器镜像**：source-to-image 构建器镜像。

![软件目录](imgs/catalog.webp)

*图：生态系统 → 软件目录，左侧边栏按类别过滤并在类型栏列出 Devfiles、Helm Chart、Operator、事件源和构建器镜像。*

点击目录项可查看说明、提供方、版本、安装或创建选项。安装 Operator 时需要选择安装命名空间和批准策略（自动或手动）。

## 安装的 Operators

在 **生态系统 → 安装的 Operators** 中查看此命名空间中由 CSV 表示的 Operators：

- 列表显示 Operator 名称、版本、状态、提供方和创建时间；
- 点击 Operator 可查看 CSV 详情、安装计划、CRD 和权限；
- 手动批准策略下，需要在 CSV 升级待批准时手动批准；
- 卸载 Operator 前，先确认其管理的自定义资源是否还需要保留。

如果页面显示“项目 admin-che 中没有安装 Operator”，表示当前命名空间尚未安装 Operator，或 Operator 安装在其它命名空间中。

## 权限与安全

| 操作 | 相关资源 | 所需权限 |
|---|---|---|
| 管理 Helm 发布 | HelmRelease、Secret、ConfigMap、工作负载等 | 对应命名空间的 create/update/delete/get/list |
| 浏览软件目录 | CatalogSource、PackageManifest、OperatorGroup 等 | get/list/watch |
| 安装 Operator | Subscription、OperatorGroup、CSV、CRD、RBAC 等 | 对应命名空间和集群范围的安装权限 |
| 管理 Operator 的 CR | Operator 提供的自定义资源 | 对应 CRD 的权限 |

安全建议：

- 仅使用可信 Helm 仓库和已审核的软件目录源；
- 安装 Operator 前审查其 ClusterRole、RBAC 和节点访问权限；
- 按团队或用途将 Operator 安装到独立命名空间；
- 使用 NetworkPolicy 限制 Operator 与外部服务通信；
- 对 Operator 管理的 CR 数据做好备份，并先测试再升级。

## 故障排查

| 现象 | 排查方向 |
|---|---|
| Helm 发布失败 | 检查 Chart 仓库是否可访问、values 是否合法、存储类和镜像拉取凭据是否存在 |
| 软件目录为空或加载失败 | 检查 CatalogSource、OLM 配置以及当前命名空间 |
| 安装 Operator 后无 CSV | 检查 Subscription/OperatorGroup 是否处于正常状态，查看 `olm` 命名空间日志 |
| Operator 无法管理 CR | 确认 CSV 状态为 `Succeeded`、CRD 已安装，且 CR 的 apiVersion/kind 正确 |
| Operator 升级后 CR 不兼容 | 查阅升级说明和 CRD schema 变更，在测试环境验证后再升级生产 |

## 相关页面

- [软件目录](/docs/admin/operators/operator-hub/)
- [安装的 Operators](/docs/admin/operators/installed/)
- [开发者视角的 Helm 应用](/docs/developer/applications/helm/)
- [命名空间](/docs/admin/namespaces/)
- [RBAC 权限模型](/docs/admin/access-control/rbac/)
