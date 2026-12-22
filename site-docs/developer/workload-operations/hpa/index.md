---
title: "水平容器组自动扩缩（HPA）"
description: "在 KDO 控制台创建和管理水平容器组自动缩放器（Horizontal Pod Autoscaler），按指标自动调整副本数。"
sidebar_position: 8
doc_type: how-to
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 介绍

水平容器组自动缩放器（HPA）根据 CPU、内存或其他指标自动调整无状态应用、有状态应用的副本数。独立入口是左侧 **工作负载 → 水平容器组自动缩放器**，也可以在目标工作负载的操作菜单中创建。

## 前提条件

- 目标工作负载已配置 CPU/内存 requests，或集群提供自定义指标。
- 集群已部署 metrics-server 或对应指标适配器。
- 设置合理的最小、最大副本数，避免扩缩容抖动。

## 创建 HPA

1. 打开 **工作负载 → 水平容器组自动缩放器**，点击 **创建 水平容器组自动缩放器**。
2. 选择目标工作负载。
3. 填写最小副本数、最大副本数和目标指标（如 CPU 利用率）。
4. 保存后等待 HPA 读取指标并更新当前副本数。

也可以从目标无状态/有状态工作负载的操作菜单中直接添加自动扩缩。

## 查看状态

在 HPA 列表中查看当前副本数、最小/最大副本数和目标利用率；在详情页查看事件和指标计算情况。副本数达到最小值或最大值时，HPA 不会继续调整。

## 最佳实践

- 目标利用率通常设置为 60%～80%，结合实际压测调整。
- 工作负载初始副本数应位于 minReplicas 和 maxReplicas 之间。
- 缩容速度和稳定窗口需要结合业务峰值与依赖处理能力设置。
- 使用多个指标时 HPA 分别计算所需副本数并取较大值。

## 常见问题

### HPA 不扩缩

检查指标是否可读取、requests 是否设置、当前副本数是否已到边界；查看 HPA 事件确认原因。

### 扩容后容器组 Pending

检查集群节点资源、调度限制和副本预算是否允许扩容。

### 开启 HPA 后无法手动修改副本数？

HPA 接管副本数后应在 HPA 中调整范围或指标；如需完全手动控制，可删除 HPA 后再调整工作负载副本数。

## 相关文档

- [工作负载操作](/docs/developer/workload-operations/)
- [设置副本数](/docs/developer/workload-operations/scale/)
- [编辑资源限制](/docs/developer/workload-operations/resource-limits/)
