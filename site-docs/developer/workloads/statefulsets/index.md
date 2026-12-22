---
title: "有状态应用(StatefulSet)"
description: "在 KDO 控制台工作负载 → 有状态中创建和管理有状态应用（StatefulSet），使用稳定网络身份和独立存储。"
sidebar_position: 4
doc_type: how-to
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 介绍

有状态应用（StatefulSet）适用于需要稳定网络标识、有序启动/停止和每副本独立存储的应用，例如数据库、消息队列和分布式存储组件。控制台入口是 **工作负载 → 有状态**。

![有状态应用页面](imgs/statefulsets.webp)

*图：工作负载 → 有状态 页面与“创建 有状态应用”入口（示例环境暂未创建有状态应用）。*

## 创建有状态应用

1. 进入目标项目和环境。
2. 打开左侧 **工作负载 → 有状态**。
3. 点击创建有状态应用入口，填写名称、副本数、服务名称、镜像和存储配置。
4. 按需配置存储卷模板或挂载已有持久性卷声明。
5. 保存后等待副本按顺序就绪。

## 关键特性

- **稳定网络标识**：每个副本拥有固定的名称和 DNS 标识，通常需要配合 Headless Service 使用。
- **有序部署与更新**：副本按序号依次创建和更新。
- **独立存储**：每个副本可以拥有自己的 PVC，重建后重新挂载。
- **滚动更新**：支持 RollingUpdate 和 OnDelete 等策略。

## 存储与网络

```mermaid
flowchart LR
    HS[Headless Service / 服务] --> S0[应用副本 0]
    HS --> S1[应用副本 1]
    S0 --> P0[持久性卷声明 0]
    S1 --> P1[持久性卷声明 1]
```

- 每个副本按名称和序号匹配存储卷。
- 通过服务或 Headless Service 访问副本。
- 删除 StatefulSet 不一定会删除关联 PVC，清理时需单独确认。

## 更新与扩缩容

- 先确认应用支持副本级扩缩容和滚动更新。
- 缩容前确认被移除副本的数据和角色状态。
- 修改镜像或配置后，观察副本更新顺序和就绪状态。

## 常见问题

### 容器组一直 Pending

检查 PVC 是否绑定、存储类是否可用以及副本调度资源。

### 新容器组启动顺序卡住

查看就绪探针、依赖服务和前置副本状态。

### 删除后数据仍存在

删除 StatefulSet 默认不会删除 PVC；如需释放存储，检查并删除对应的持久性卷声明。

## 相关文档

- [工作负载](/docs/developer/workloads/)
- [持久性卷声明](/docs/developer/network-storage/pvc/)
- [添加存储](/docs/developer/workload-operations/add-storage/)
- [服务](/docs/developer/network-storage/service/)
