---
title: "网络存储"
description: "在 KDO 控制台中管理服务（Service）、路由（Ingress）、网络策略（NetworkPolicy）和持久性卷声明（PVC）。"
sidebar_position: 6
doc_type: explanation
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 介绍

左侧 **网络存储** 菜单提供四类资源的可视化管理：**服务**、**路由**、**网络策略** 和 **持久性卷声明**。这些资源都归属于当前项目和环境对应的命名空间。

![网络存储概览](imgs/overview.webp)

*图：网络存储中的服务列表，左侧菜单包含服务、路由、网络策略和持久性卷声明。*

| 资源 | 作用 | 文档 |
|---|---|---|
| 服务（Service） | 为一组容器组提供稳定的集群内访问入口 | [服务](/docs/developer/network-storage/service/) |
| 路由（Ingress） | 通过域名和路径把服务暴露为 HTTP/HTTPS 访问入口 | [路由](/docs/developer/network-storage/ingress/) |
| 网络策略（NetworkPolicy） | 控制命名空间内外的流量访问规则 | [网络策略](/docs/developer/network-storage/policy/) |
| 持久性卷声明（PVC） | 为工作负载申请持久化存储 | [持久性卷声明](/docs/developer/network-storage/pvc/) |

## 对象关系

```mermaid
flowchart LR
    U[外部用户] --> I[路由 Ingress]
    I --> S[服务 Service]
    S --> P[容器组 Pod]
    NP[网络策略 NetworkPolicy] -.-> P
    PVC[持久性卷声明 PVC] --> PV[持久化卷 PV]
    P --> PVC
```

## 快速开始

### 暴露应用端口

1. 打开 **网络存储 → 服务**，点击列表右上角的 **创建** 下拉按钮，选择 **表单** 或 **从 YAML**。
2. 在表单中选择目标工作负载或手动填写 Pod 选择器，填写名称、服务类型、端口（服务端口和容器端口）等；ClusterIP 可勾选 **Headless service**，NodePort/LoadBalancer 可选择流量策略 **Cluster** 或 **Local**。
3. 保存后可在服务详情中使用集群内地址访问应用。

### 配置外部访问

1. 打开 **网络存储 → 路由**，点击 **创建路由**。
2. 选择已有服务、填写域名和路径，并按需配置 TLS。
3. 保存后通过路由详情中显示的访问地址验证。

### 申请持久化存储

1. 打开 **网络存储 → 持久性卷声明**，点击 **创建持久性卷声明**。
2. 选择存储类、访问模式和容量。
3. 创建后在支持添加存储的工作负载中通过 **添加存储** 挂载该声明，或在 YAML 中挂载。

### 限制网络访问

1. 打开 **网络存储 → 网络策略**，点击创建。
2. 指定受策略影响的容器组和允许或拒绝的流量规则。
3. 保存后逐步验证应用连通性，避免误阻断关键依赖。

## 常见问题

### Q: Service 无法访问 Pod？

检查 Service 的选择器标签是否与容器组标签一致，以及服务端口与容器端口（UI 中列为“容器端口”，YAML 字段为 `targetPort`，中文也称目标端口）是否匹配。

### Q: 路由创建后无法访问？

确认服务端口、路由域名、路径和 TLS 配置，并检查集群入口控制器状态。

### Q: PVC 一直处于 Pending？

查看存储类是否存在、容量是否满足、访问模式是否受底层存储支持。

### Q: 网络策略会立即阻断现有连接吗？

策略生效后可能影响新建连接和已有连接，建议先在测试环境验证规则。

## 相关文档

- [服务](/docs/developer/network-storage/service/)
- [路由](/docs/developer/network-storage/ingress/)
- [网络策略](/docs/developer/network-storage/policy/)
- [持久性卷声明](/docs/developer/network-storage/pvc/)
