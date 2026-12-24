---
title: "水平容器组自动扩缩（HPA）"
description: "在 KDO 控制台中通过 Deployment 操作菜单的表单或独立列表的 YAML 创建和管理水平容器组自动缩放器（Horizontal Pod Autoscaler）。"
sidebar_position: 8
doc_type: how-to
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 介绍

水平容器组自动缩放器（HPA）根据 CPU、内存或其他指标自动调整目标工作负载的副本数。当前 KDO 控制台的表单**仅支持 Deployment 和 DeploymentConfig 两种目标**，不支持 StatefulSet（有状态应用）或其他工作负载类型。

## 前提条件

- 目标工作负载已配置 CPU/内存 requests，或集群提供自定义指标。
- 集群已部署 metrics-server 或对应指标适配器。
- 设置合理的最小、最大副本数，避免扩缩容抖动。

## 创建 HPA

### 推荐：从目标 Deployment 操作菜单创建表单

1. 打开 **工作负载 → 无状态**，找到目标 Deployment。
2. 在目标 Deployment 的 **操作** 菜单中选择 **添加水平容器组自动缩放器**（若该 Deployment 已有 HPA，则菜单显示 **编辑水平容器组自动缩放器** / **删除水平容器组自动缩放器**）。
3. 在表单页面填写最小副本数、最大副本数和目标指标（如 CPU/内存利用率）；使用 CPU/内存利用率前需要为工作负载设置 requests，页面会在缺少 requests 时给出警告。
4. 保存后等待 HPA 读取指标并更新当前副本数。

对 DeploymentConfig 也同样通过其操作菜单进入该表单。

### 独立 HPA 列表的“创建”是 YAML

左侧 **工作负载 → 水平容器组自动缩放器** 列表用于查看和管理已有 HPA。点击该列表的 **创建** 会打开 YAML 编辑器（没有独立列表下的表单页面），适合需要自定义指标或非默认字段的场景；YAML 中仍应只将 `scaleTargetRef` 指向 Deployment 或 DeploymentConfig，以与当前控制台支持范围一致。

## 查看状态

在 HPA 列表中查看当前副本数、最小/最大副本数和目标利用率；在详情页查看事件和指标计算情况。副本数达到最小值或最大值时，HPA 不会继续调整。需要修改时回到目标 Deployment 的操作菜单编辑 HPA，或在 HPA 资源的 YAML 中调整。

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

HPA 接管 Deployment 副本数后，Deployment 的操作菜单会隐藏手动编辑 Pod 数入口；应在 HPA 中调整范围或指标；如需完全手动控制，可先删除 HPA 再调整工作负载副本数。

## 相关文档

- [工作负载操作](/docs/developer/workload-operations/)
- [设置副本数](/docs/developer/workload-operations/scale/)
- [编辑资源限制](/docs/developer/workload-operations/resource-limits/)
