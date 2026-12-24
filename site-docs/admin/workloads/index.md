---
title: "工作负载"
description: "管理员控制台的工作负载菜单包含组件拓扑、容器组、无状态、有状态、Kruise 无状态、Kruise 有状态、守护进程集、副本集、定时任务、作业、保密字典、配置映射、水平容器组自动缩放器和容器组中断预算。"
sidebar_position: 4
doc_type: explanation
audience: [admin]
owner: docs-admin
last_reviewed: 2026-12-22
status: stable
---

## 管理员工作负载菜单

管理员控制台的 **工作负载** 菜单覆盖开发者视角的工作负载和配置资源，提供更多底层对象和集群运维所需的资源入口：

| 菜单 | 资源 / 说明 | 文档 |
|---|---|---|
| 组件拓扑 | 可视化查看当前环境中工作负载、服务、路由等资源关系 | [组件拓扑](/docs/developer/workloads/topology/) |
| 容器组 | Pod | [容器组](/docs/developer/workloads/pods/) |
| 无状态 | Deployment | [无状态应用](/docs/developer/workloads/deployments/) |
| 有状态 | StatefulSet | [有状态应用](/docs/developer/workloads/statefulsets/) |
| Kruise 无状态 | OpenKruise CloneSet | [Kruise 无状态](/docs/developer/workloads/kruise/) |
| Kruise 有状态 | OpenKruise StatefulSet | [Kruise 有状态](/docs/developer/workloads/kruise/) |
| 守护进程集 | DaemonSet | [守护进程集](/docs/admin/workloads/daemonsets/) |
| 副本集 | ReplicaSet | [副本集](/docs/admin/workloads/replicaset/) |
| 定时任务 | CronJob | [定时任务](/docs/developer/workloads/cronjobs/) |
| 作业 | Job | [作业](/docs/developer/workloads/jobs/) |
| 保密字典 | Secret | [保密字典](/docs/developer/configuration/secrets/) |
| 配置映射 | ConfigMap | [配置映射](/docs/developer/configuration/configmaps/) |
| 水平容器组自动缩放器 | HPA | [水平自动缩放](/docs/developer/workload-operations/hpa/) |
| 容器组中断预算 | PodDisruptionBudget | 通过工作负载菜单或 YAML 管理 |

管理员视角可以看到集群中所有命名空间的工作负载；访问受 RBAC 控制。开发者视角中的项目环境工作负载会按项目角色和环境权限进一步限制操作范围。

## 功能地图

```mermaid
flowchart TD
    A[管理员工作负载] --> B[组件拓扑]
    A --> C[容器组 Pod]
    A --> D[无状态 Deployment]
    A --> E[有状态 StatefulSet]
    A --> F[Kruise 无状态/有状态]
    A --> G[守护进程集 DaemonSet]
    A --> H[副本集 ReplicaSet]
    A --> I[定时任务 CronJob]
    A --> J[作业 Job]
    A --> K[保密字典 Secret]
    A --> L[配置映射 ConfigMap]
    A --> M[水平容器组自动缩放器 HPA]
    A --> N[容器组中断预算 PDB]
    M --> D
    M --> E
```

## 使用提示

- 管理员视角的列表选择器可在任意命名空间中查看资源，也可以使用顶部搜索定位资源。
- 工作负载的创建、编辑和删除受 Kubernetes RBAC 控制；集群管理员权限不代表可以绕过项目环境中的业务约束，变更生产工作负载前应确认影响范围。
- 删除工作负载前确认 PVC、Service、Ingress 和证书等关联资源，以及这些资源是否仍被其他应用使用。
- 需要限制命名空间资源总量时，结合 [资源配额](/docs/admin/namespaces/resource-quotas/) 和 [限制范围](/docs/admin/namespaces/limit-ranges/) 使用。
- 对 Web 工作负载，网络访问控制见 [网络策略](/docs/admin/networking/network-policies/)；入口和路由见 [网络](/docs/admin/networking/)。
- 示例环境中的守护进程集、副本集等页面可能没有资源，此时列表会显示空态，这不是错误。

## 相关页面

- [开发者视角的工作负载](/docs/developer/workloads/)
- [网络存储](/docs/admin/networking/)
- [存储](/docs/admin/storage/)
- [可观测性](/docs/observability/)
