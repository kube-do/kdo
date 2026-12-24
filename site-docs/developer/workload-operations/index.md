---
title: "工作负载操作"
description: "在 KDO 控制台的工作负载详情或操作菜单中，为工作负载配置 Pod 数、更新策略、健康检查、存储、资源限制、HPA 和 PDB。"
sidebar_position: 7
doc_type: explanation
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 介绍

工作负载操作入口位于 **工作负载 → 无状态 / 有状态** 等列表的操作菜单和详情页操作菜单中。常用操作会直接打开表单、弹窗或 YAML 编辑器，修改后保存即可生效。不同工作负载类型支持的操作不同，以页面实际菜单项为准。

## 支持的操作

| 操作 | 作用 | 适用对象 | 文档 |
|---|---|---|---|
| 编辑 Pod 数 / 编辑容器组数量 | 调整期望副本数量（部分页面/语言包显示为“编辑 Pod 数”，部分显示为“编辑容器组数量”） | 无状态、有状态、Kruise 等工作负载；存在 HPA 管理副本时无状态应用会隐藏该手动入口 | [设置副本数](/docs/developer/workload-operations/scale/) |
| 编辑更新策略 | 配置滚动更新或重建策略 | 无状态应用等 | [编辑更新策略](/docs/developer/workload-operations/update-strategy/) |
| 设置/编辑健康检查 | 配置存活、就绪和启动探针 | 容器组模板 | [设置健康检查](/docs/developer/workload-operations/health-checks/) |
| 编辑资源限制 | 弹窗只有 CPU/内存 **limits** 输入，保存时自动推导 requests（约 CPU/8、内存/4），仅作用于第一个容器；精细配置请编辑 YAML | 支持该操作的工作负载 | [编辑资源限制](/docs/developer/workload-operations/resource-limits/) |
| 添加存储 | 挂载已有 PVC 或新建 PVC | Deployment、DeploymentConfig、ReplicaSet、ReplicationController、StatefulSet、DaemonSet | [添加存储](/docs/developer/workload-operations/add-storage/) |
| 添加/编辑水平容器组自动缩放器 | 配置 HPA 副本范围和指标 | **仅 Deployment、DeploymentConfig**（不支持 StatefulSet） | [HPA](/docs/developer/workload-operations/hpa/) |
| 添加/编辑容器组中断预算 | 限制自愿中断期间不可用的副本数 | 无状态、有状态等工作负载 | [PDB](/docs/developer/workload-operations/pdb/) |

## 操作流程

```mermaid
flowchart LR
    A[进入工作负载列表或详情] --> B[选择目标工作负载]
    B --> C[打开操作菜单或详情页操作]
    C --> D[修改表单、弹窗或 YAML]
    D --> E[保存并观察副本状态]
```

## 常用操作说明

### 设置副本数

在无状态应用、有状态应用或 Kruise 工作负载的操作菜单中选择 **编辑 Pod 数** / **编辑容器组数量**，输入目标 Pod 数并保存。存在 HPA 管理的 Deployment 会隐藏手动编辑入口，此时应编辑 HPA 或删除 HPA。

### 配置更新策略

无状态应用通常使用 RollingUpdate，通过 maxUnavailable 和 maxSurge 控制更新期间可用副本和额外副本数量；部分场景可使用 Recreate 策略。

### 设置健康检查

- **Liveness Probe**：检测容器是否存活，失败会重启容器。
- **Readiness Probe**：检测容器是否可接收流量，失败会从服务端点移除。
- **Startup Probe**：为慢启动应用提供启动检测，成功前不执行其他探针。

### 编辑资源限制

“编辑资源限制”弹窗只提供当前第一个容器的 CPU/内存 **limits** 输入，保存时按 limits 自动推导 requests（CPU 约 /8，内存约 /4），不会修改其他容器。需要分别设置 requests/limits、调整多容器或精确配置时，请改在工作负载 YAML 中编辑容器 `resources` 字段。

### 添加存储

为支持该操作的工作负载挂载已有持久性卷声明，或按表单创建新的持久性卷声明。Job 和 CronJob 不支持控制台“添加存储”，需要在 YAML 中挂载卷。

### 配置 HPA 和 PDB

- HPA 按指标自动调整副本数，但当前表单仅支持 **Deployment** 和 **DeploymentConfig**；从目标 Deployment 的操作菜单 **添加水平容器组自动缩放器** 进入表单，需要设置最小副本数、最大副本数和目标指标。HorizontalPodAutoscaler 独立列表的“创建”打开 YAML 编辑器。
- PDB 限制节点排空等自愿中断期间同时不可用的副本数。

## 最佳实践

- 对关键应用设置健康检查、合理的资源 requests/limits 和 PDB。
- 灰度或滚动更新前确认最大不可用副本数不会导致容量不足。
- 存储挂载前确认 PVC 已绑定，避免新容器组长时间 Pending。
- 修改后观察工作负载副本状态和事件，必要时再调整参数。

## 命令行验证

```bash
kubectl get deployment,statefulset -n <namespace>
kubectl describe deployment <name> -n <namespace>
kubectl get hpa,pdb -n <namespace>
```

## 相关文档

- [工作负载](/docs/developer/workloads/)
- [网络存储](/docs/developer/network-storage/)
- [配置](/docs/developer/configuration/)
