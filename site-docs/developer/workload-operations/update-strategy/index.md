---
title: "编辑更新策略"
description: "在 KDO 控制台中为无状态应用配置 RollingUpdate 或 Recreate 更新策略，控制更新期间可用和额外副本。"
sidebar_position: 6
doc_type: how-to
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 介绍

更新策略决定工作负载滚动更新时如何替换容器组。KDO 控制台在无状态应用的操作菜单或编辑配置中提供更新策略配置。

## 配置步骤

1. 打开 **工作负载 → 无状态**，选择目标应用。
2. 打开操作菜单中的更新策略配置，或编辑 YAML/表单。
3. 选择策略类型并填写参数。
4. 保存后观察滚动更新过程和副本状态。

## RollingUpdate 参数

- **最大不可用（maxUnavailable）**：更新期间最多可不可用的容器组数量或百分比。
- **最大激增（maxSurge）**：更新期间可超出的额外容器组数量或百分比。

例如期望副本数为 3，maxSurge=1、maxUnavailable=1，更新过程中会先创建新容器组并逐步终止旧容器组，直到完成替换。

### Recreate 策略

Recreate 会先停止所有旧容器组，再创建新容器组，更新期间可能造成服务中断，适用于不支持并行运行的场景。

## 策略选择

| 场景 | 建议 |
|---|---|
| 高可用在线服务 | RollingUpdate，控制 maxUnavailable 并保留足够副本 |
| 更新速度优先的测试环境 | 适当提高 maxSurge/maxUnavailable |
| 不能同时运行新旧版本的应用 | Recreate，并安排维护窗口 |

## 与 PDB 的关系

PDB 限制节点排空等自愿中断，更新策略控制 Deployment 自身的滚动替换；两者配合时需确认参数不会互相阻塞。

## 常见问题

### 更新策略修改后旧容器组不更新？

更新策略参数会应用到后续更新，确认工作负载确实触发了新的滚动更新。

### 更新速度太慢？

检查 maxSurge/maxUnavailable、镜像拉取时间和就绪探针时间；大幅提高不可用比例前先评估容量。

### Recreate 策略下服务中断多久？

取决于旧容器组终止和新容器组启动就绪时间；可结合启动探针、镜像预拉取和维护窗口控制。

## 相关文档

- [工作负载操作](/docs/developer/workload-operations/)
- [无状态应用](/docs/developer/workloads/deployments/)
- [PDB](/docs/developer/workload-operations/pdb/)
