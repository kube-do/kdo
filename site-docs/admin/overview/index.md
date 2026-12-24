---
title: "管理员概览"
description: "管理员控制台以集群和命名空间资源为中心，提供集群接入、用户与 RBAC、命名空间、工作负载、网络、Gateway API、存储、可观测性、生态系统和平台配置等管理能力。"
sidebar_position: 1
doc_type: explanation
audience: [admin]
owner: docs-admin
last_reviewed: 2026-12-22
status: stable
---

## 介绍

**管理员控制台**提供集群级和命名空间级资源管理能力。与开发者视图通过“应用项目 → 应用环境 → 应用”开展研发协作不同，管理员视角直接面向 Kubernetes 资源，适合集群运维、平台配置和全局管控。

![管理员控制台概述](imgs/admin-dashboard.webp)

*图：管理员视角的控制台概述，展示集群状态、活动警报、利用率、库存和事件。*

## 功能模块

左侧导航按资源领域分组。下表列出当前管理员控制台的主要模块和入口：

| 分组 | 主要菜单 | 说明 |
|---|---|---|
| 主页 | 概述、搜索、API Explorer、事件 | 集群概览、跨资源搜索、API 浏览和事件查看 |
| 喜爱 | 收藏的常用资源 | 将常用资源固定到侧栏，快速进入 |
| 生态系统 | Helm 应用、软件目录、安装的 Operators | 管理 Helm 发布和 Operator 安装 |
| 工作负载 | 组件拓扑、容器组、无状态、有状态、Kruise 无状态、Kruise 有状态、守护进程集、副本集、定时任务、作业、保密字典、配置映射、水平容器组自动缩放器、容器组中断预算 | 管理工作负载及相关配置 |
| 流水线 | 概述、流水线、任务、触发器 | 管理 Tekton 流水线资源 |
| 无服务器 | 服务、事件、功能 | 查看无服务器工作负载 |
| 网络 | 服务、路由、网络策略 | 管理集群内服务发现、入口和网络隔离 |
| Gateway API | 网关、HTTP/gRPC/TLS/TCP/UDP 路由、网关类、引用授权、后端 TLS 策略 | 管理 Gateway API 资源 |
| 存储 | 持久性卷、持久性卷声明、存储类、卷快照、卷快照类、卷快照内容 | 管理持久化存储和快照 |
| 观察 | 警报、指标、仪表板、目标、告警配置、PrometheusRule 规则、聚合日志 | 查看监控数据并配置告警路由 |
| 用户管理 | 用户、组、服务帐户、角色、角色绑定、节点、命名空间、应用项目、资源配额、限制范围、自定义资源定义 | 管理身份、权限、资源范围和集群扩展 |
| 管理 | 集群、平台配置、通知、证书 | 管理集群接入、平台配置、通知和证书 |

## 管理对象

管理员控制台常见管理对象：

| 对象 | 作用 | 控制台入口 |
|---|---|---|
| 集群（Cluster） | 登记 KDO 管理的集群、角色和连接信息 | 管理 → 集群 |
| 节点（Node） | 查看节点状态、资源使用和终端 | 用户管理 → 节点 |
| 命名空间（Namespace） | 隔离工作负载、网络和存储资源 | 用户管理 → 命名空间 |
| 资源配额（ResourceQuota） | 限制命名空间的对象数量和计算资源总量 | 用户管理 → 资源配额 |
| 限制范围（LimitRange） | 为命名空间内的容器和容器组设置默认/最小/最大资源限制 | 用户管理 → 限制范围 |
| 应用项目（AppProject） | 以项目组织多个应用环境、应用和成员 | 用户管理 → 应用项目 |
| 自定义资源定义（CRD） | 扩展 Kubernetes API 和资源类型 | 用户管理 → 自定义资源定义 |
| 用户/组/角色绑定 | 控制认证身份和 RBAC 授权 | 用户管理 → 用户 / 组 / 角色 / 角色绑定 |
| 证书（KdcCertificate） | 管理需要自动签发和替换的 TLS 证书 | 管理 → 证书 |

### ResourceQuota 与 LimitRange

- **资源配额**用于限制整个命名空间的资源总量，例如 Pod 数量、CPU/内存 requests 和 limits，以及持久性卷声明数量。
- **限制范围**用于约束单个容器或容器组的资源范围，也可以为未指定 resources 的容器设置默认值。

示例：

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: demo-quota
  namespace: demo
spec:
  hard:
    pods: "20"
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.cpu: "8"
    limits.memory: 16Gi
    persistentvolumeclaims: "10"
```

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: demo-limits
  namespace: demo
spec:
  limits:
    - type: Container
      default:
        cpu: 500m
        memory: 512Mi
      defaultRequest:
        cpu: 100m
        memory: 128Mi
      max:
        cpu: "2"
        memory: 2Gi
```

## 权限说明

- 管理员操作仍受 Kubernetes RBAC 控制：`Role`/`RoleBinding` 作用于命名空间，`ClusterRole`/`ClusterRoleBinding` 作用于集群范围。
- 控制台登录身份来自平台配置的 OIDC 提供商（默认使用 Casdoor，也可选择 Keycloak 或其他兼容 OIDC 的提供商）。
- 用户和组列表用于展示身份信息，角色和角色绑定决定实际权限。详细说明见[用户管理](/docs/admin/access-control/)和[RBAC](/docs/admin/access-control/rbac/)。
- 应用项目内的成员角色和环境权限由项目模型管理，参见[应用项目](/docs/admin/namespaces/appprojects/)；需要跨项目或集群级权限时，由管理员配置 RBAC。

## 最佳实践

1. 使用命名空间隔离环境，按项目和环境规划命名空间。
2. 对命名空间同时配置资源配额和限制范围，避免单个工作负载占用过多资源。
3. 遵循最小权限原则，优先使用命名空间级的 Role/RoleBinding，谨慎授予集群管理员权限。
4. 通过软件目录安装 Operator 后，定期检查 CSV 状态和批准策略。
5. 为证书、持久化存储和关键工作负载设置监控和告警，并在通知渠道中验证消息可达性。

## 快速入口

- [用户管理](/docs/admin/access-control/)
- [集群管理](/docs/admin/clusters/)
- [命名空间](/docs/admin/namespaces/)
- [网络与 Gateway API](/docs/admin/networking/)
- [存储](/docs/admin/storage/)
- [工作负载](/docs/admin/workloads/)
- [生态系统](/docs/admin/operators/)
- [平台配置](/docs/admin/platform-config/)
- [通知中心](/docs/admin/notifications/)
- [备份与恢复](/docs/admin/maintenance/backup-restore/)
