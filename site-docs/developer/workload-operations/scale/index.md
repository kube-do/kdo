---
title: "设置副本数"
description: "在 KDO 控制台中调整无状态应用、有状态应用的副本数，以及开启 HPA 后的扩缩容注意事项。"
sidebar_position: 7
doc_type: how-to
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 介绍

调整副本数（replicas）是应用扩容和缩容的直接方式。KDO 控制台在工作负载操作菜单或编辑配置中提供副本数调整。

## 操作步骤

1. 进入目标项目和环境。
2. 打开 **工作负载 → 无状态**、**有状态** 或 Kruise 工作负载列表。
3. 找到目标工作负载，在操作菜单中选择 **编辑 Pod 数** / **编辑容器组数量**（部分页面显示为“编辑 Pod 数”）。
4. 输入新的期望 Pod 数并保存。
5. 观察副本状态，确认所有新容器组就绪。

## 副本数与 HPA

- 启用 HPA 后，期望副本数由水平容器组自动缩放器根据指标调整；当前 HPA 表单仅支持 Deployment 和 DeploymentConfig。
- 需要改变自动扩缩范围时编辑 HPA 的 min/maxReplicas，而不是直接手动设置副本数；存在 HPA 时 Deployment 的操作菜单会隐藏“编辑 Pod 数”入口。
- 如需暂停自动扩缩，可删除 HPA 后再手动调整。

## 扩缩容注意事项

### 扩容

- 确认集群有足够 CPU、内存和存储资源。
- 有状态应用检查新副本是否能正常加入集群和匹配持久性卷声明。
- 扩容需要时间完成镜像拉取、启动和就绪检查，不要只看期望副本数。

### 缩容

- 缩容会终止部分容器组，确认没有正在处理中的长连接或任务。
- 有状态应用缩容前检查数据和副本角色，必要时先备份。
- 使用 PDB 或优雅终止时间减少中断影响。

## 常见问题

### 副本数修改后没反应？

查看工作负载事件和副本状态，确认集群资源、调度和配额允许创建新容器组。

### 扩缩容后容器组一直 Pending？

检查节点资源、污点、亲和性、PVC 和命名空间配额。

### HPA 开启后无法手动修改副本数？

HPA 接管了副本数，需要编辑 HPA 范围/指标或先删除 HPA。

### 缩容会删除 PVC 吗？

通常不会，PVC 是独立资源；删除工作负载前请单独确认存储数据是否需要保留。

## 相关文档

- [HPA](/docs/developer/workload-operations/hpa/)
- [工作负载操作](/docs/developer/workload-operations/)
- [有状态应用](/docs/developer/workloads/statefulsets/)
