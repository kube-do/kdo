---
title: "工作负载"
description: "在 KDO 控制台的工作负载菜单中管理拓扑、容器组、无状态应用、有状态应用、Kruise 工作负载、定时任务、作业和水平容器组自动缩放器。"
sidebar_position: 4
doc_type: explanation
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 介绍

KDO 控制台左侧 **工作负载** 菜单用于查看和操作当前项目环境中的 Kubernetes 工作负载。菜单项与对应资源如下：

![工作负载概览](imgs/workloads-overview.webp)

*图：工作负载中的无状态应用列表与创建按钮。*

| 左侧菜单 | 页面内容 | 文档 |
|---|---|---|
| 拓扑 | 当前环境资源的可视化依赖关系 | [拓扑](/docs/developer/workloads/topology/) |
| 容器组 | Pod 列表与容器组操作 | [容器组](/docs/developer/workloads/pods/) |
| 无状态 | 无状态应用（Deployment） | [无状态应用](/docs/developer/workloads/deployments/) |
| 有状态 | 有状态应用（StatefulSet） | [有状态应用](/docs/developer/workloads/statefulsets/) |
| Kruise无状态 | OpenKruise CloneSet（集群支持时显示） | [OpenKruise 工作负载](/docs/developer/workloads/kruise/) |
| Kruise有状态 | OpenKruise StatefulSet（集群支持时显示） | [OpenKruise 工作负载](/docs/developer/workloads/kruise/) |
| 定时任务 | CronJob | [定时任务](/docs/developer/workloads/cronjobs/) |
| 作业 | Job | [作业](/docs/developer/workloads/jobs/) |
| 水平容器组自动缩放器 | HPA（仅支持 Deployment、DeploymentConfig） | [自动扩缩](/docs/developer/workload-operations/hpa/) |

## 工作负载关系

```mermaid
flowchart TD
    A[工作负载] --> B[拓扑 Topology]
    A --> C[容器组 Pod]
    A --> D[无状态应用 Deployment]
    A --> DC[DeploymentConfig（如集群启用）]
    A --> E[有状态应用 StatefulSet]
    A --> F[作业 Job]
    A --> G[定时任务 CronJob]
    A --> H[Kruise 无状态 CloneSet]
    A --> I[Kruise 有状态 StatefulSet]
    A --> J[水平容器组自动缩放器 HPA]
    D --> C
    DC --> C
    E --> C
    F --> C
    G --> F
    H --> C
    I --> C
    J -->|仅支持| D
    J -->|仅支持| DC
```

## 创建与查看

### 创建无状态应用

1. 进入目标项目，并选择要操作的环境。
2. 打开左侧 **工作负载 → 无状态**。
3. 点击 **创建 无状态应用**，填写名称、副本数、容器镜像和端口等配置。
4. 保存后等待容器组就绪，再通过服务或路由访问应用。

### 查看其他工作负载

- 打开 **工作负载 → 容器组** 查看当前命名空间的所有容器组。
- 打开 **工作负载 → 有状态** 查看和管理 StatefulSet。
- 打开 **工作负载 → 定时任务** 或 **工作负载 → 作业** 查看批处理工作负载。
- 打开 **工作负载 → 水平容器组自动缩放器** 查看和管理 HPA；HPA 表单仅可从 Deployment/DeploymentConfig 操作菜单进入（独立列表的“创建”为 YAML）。
- 打开 **工作负载 → 拓扑** 查看资源之间的依赖关系。

## 常见问题

### Q: 什么时候使用无状态应用而不是容器组？

容器组适合临时调试或一次性执行；需要自愈、滚动更新和副本管理的长期服务应使用无状态应用或有状态应用。

### Q: StatefulSet 和 Deployment 如何选择？

需要稳定网络标识、有序启动或每个副本独立存储时使用 StatefulSet；无状态副本使用 Deployment。

### Q: 为什么看不到 Kruise 菜单？

OpenKruise 工作负载依赖集群已安装对应的 CRD，未安装时菜单不会显示。

### Q: 如何查看容器组日志？

打开 **工作负载 → 容器组**，在容器组详情或操作菜单中查看日志和进入终端。

## 相关文档

- [工作负载操作](/docs/developer/workload-operations/)
- [配置](/docs/developer/configuration/)
- [网络存储](/docs/developer/network-storage/)
