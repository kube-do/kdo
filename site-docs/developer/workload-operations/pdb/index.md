---
title: "容器组中断预算（PDB）"
description: "在 KDO 控制台为工作负载配置 PodDisruptionBudget，限制节点排空等自愿中断期间同时不可用的容器组数量。"
sidebar_position: 1
doc_type: how-to
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 介绍

容器组中断预算（PodDisruptionBudget，PDB）限制节点排空、集群升级等**自愿中断**期间同时停止的容器组数量，用于保持关键应用的可用性。

## 配置方式

在工作负载操作菜单或对应管理入口中添加/编辑容器组中断预算，设置以下之一：

- **minAvailable（最小可用）**：至少保留可用的容器组数量或百分比。
- **maxUnavailable（最大不可用）**：最多允许不可用的容器组数量或百分比。

通常只设置其中一个字段，不要同时设置。

## 配置示例

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: demo-pdb
  namespace: kdo-dev
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: demo
```

`minAvailable: 80%` 可以写成百分比；`maxUnavailable` 同理。PDB 只影响自愿中断，不会阻止节点宕机等非自愿中断。

## 注意事项

- 工作负载副本数应大于最小可用数量，否则节点排空可能一直受阻。
- 单副本应用设置 minAvailable 为 1 会阻止自愿驱逐，需谨慎使用。
- PDB 的选择器必须匹配目标工作负载的容器组标签。
- 与滚动更新不同，PDB 不能替代更新策略中的 maxUnavailable/maxSurge。

## 常见问题

### 节点排空提示违反 PDB

检查当前可用副本是否低于 minAvailable，或参考 PDB 状态确认允许的中断数量。

### 配置 PDB 后没有生效

确认选择器与目标容器组标签匹配，并检查状态中的当前健康数量和允许中断数量。

### 可以同时设置 minAvailable 和 maxUnavailable 吗？

不建议同时设置；只使用其中一个更清晰。

## 相关文档

- [工作负载操作](/docs/developer/workload-operations/)
- [编辑更新策略](/docs/developer/workload-operations/update-strategy/)
- [无状态应用](/docs/developer/workloads/deployments/)
