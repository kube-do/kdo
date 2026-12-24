---
title: "无状态应用(Deployment)"
description: "在 KDO 控制台工作负载 → 无状态中创建和管理无状态应用（Deployment），配置副本、更新策略、资源和存储。"
sidebar_position: 3
doc_type: how-to
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 介绍

无状态应用（Deployment）用于管理无状态的副本容器组，提供滚动更新、自动恢复、扩缩容和版本回滚能力。控制台入口是 **工作负载 → 无状态**，页面标题为“无状态应用”。

![无状态应用列表](imgs/deployments.webp)

*图：工作负载 → 无状态 页面、“创建 无状态应用”按钮和工作负载操作。*

## 创建无状态应用

1. 进入目标项目和环境。
2. 打开左侧 **工作负载 → 无状态**。
3. 点击 **创建 无状态应用**。
4. 填写名称、副本数、容器镜像、端口和环境变量等配置。
5. 保存后等待应用就绪。
6. 如需外部访问，在 **网络存储 → 服务** 和 **路由** 中创建入口。

## 对象关系与发布流程

```mermaid
flowchart LR
    D[无状态应用 Deployment] --> RS[ReplicaSet]
    RS --> P[容器组 Pod]
    S[服务 Service] --> P
    I[路由 Ingress] --> S
    C[配置映射/保密字典] --> P
```

滚动更新时会创建新的 ReplicaSet，并按更新策略逐步替换旧的容器组。

## 查看与访问

- 在列表页查看副本状态、镜像和标签。
- 点击名称进入详情页查看容器组、事件、YAML 和关联资源。
- 同一环境内的服务可以通过选择器找到无状态应用的容器组；外部访问通过路由暴露。

## 常用操作

在无状态应用的 **操作** 菜单或详情页中，可以按页面实际选项执行：

| 操作 | 说明 | 文档 |
|---|---|---|
| **编辑 Pod 数 / 编辑容器组数量** | 调整期望 Pod 数（不同页面/语言包显示为“编辑 Pod 数”或“编辑容器组数量”）；存在 HPA 管理副本时会隐藏该入口 | [设置副本数](/docs/developer/workload-operations/scale/) / [HPA](/docs/developer/workload-operations/hpa/) |
| 编辑更新策略 | 调整 maxUnavailable、maxSurge 或重建策略 | [编辑更新策略](/docs/developer/workload-operations/update-strategy/) |
| 编辑资源限制 | 弹窗只有 CPU/内存 **limits** 输入，保存时自动推导 requests（CPU 约 /8、内存约 /4），且仅作用于第一个容器；精细配置请编辑 YAML | [编辑资源限制](/docs/developer/workload-operations/resource-limits/) |
| 设置/编辑健康检查 | 配置 Liveness、Readiness、Startup 探针 | [设置健康检查](/docs/developer/workload-operations/health-checks/) |
| 添加存储 | 挂载已有 PVC 或新建 PVC | [添加存储](/docs/developer/workload-operations/add-storage/) / [持久性卷声明](/docs/developer/network-storage/pvc/) |
| 添加/编辑水平容器组自动缩放器 | 按指标自动扩缩副本；仅 Deployment 和 DeploymentConfig 支持，不从有状态应用操作 | [HPA](/docs/developer/workload-operations/hpa/) |
| 添加/编辑中断预算 | 限制自愿中断期间不可用副本 | [PDB](/docs/developer/workload-operations/pdb/) |

## 发布与回滚

- 修改镜像或配置后，Deployment 按更新策略滚动替换容器组。
- 可以在详情页查看 ReplicaSet 版本，并在需要时回滚到之前的版本。
- 回滚前确认数据库迁移、配置映射和 Secret 与旧版本兼容。

## 常见问题

### 容器组一直 Pending

检查集群资源、节点污点、存储卷绑定和资源请求是否可满足。

### ImagePullBackOff

核对镜像地址、Tag 和镜像拉取 Secret，确认仓库凭据有效。

### CrashLoopBackOff

查看容器组日志和事件，检查启动命令、环境变量、配置文件及健康检查。

### 发布后没有流量

检查服务选择器是否匹配新容器组标签、端口名称是否一致，以及路由后端服务是否正确。

## 相关文档

- [工作负载](/docs/developer/workloads/)
- [容器组](/docs/developer/workloads/pods/)
- [有状态应用](/docs/developer/workloads/statefulsets/)
- [服务](/docs/developer/network-storage/service/)
