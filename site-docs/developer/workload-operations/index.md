---
title: "工作负载操作"
description: "在 KDO 控制台的工作负载详情或操作菜单中，为无状态、有状态等工作负载配置扩缩容、更新策略、健康检查、存储、资源限制、HPA 和 PDB。"
sidebar_position: 7
doc_type: explanation
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 介绍

工作负载操作入口位于 **工作负载 → 无状态 / 有状态** 的列表操作菜单和详情页操作菜单中。常用操作会直接打开表单或 YAML 编辑抽屉，修改后保存即可生效。

## 支持的操作

| 操作 | 作用 | 适用对象 | 文档 |
|---|---|---|---|
| 设置副本数 | 调整期望副本数量 | 无状态应用、有状态应用 | [设置副本数](/docs/developer/workload-operations/scale/) |
| 编辑更新策略 | 配置滚动更新或重建策略 | 无状态应用等 | [编辑更新策略](/docs/developer/workload-operations/update-strategy/) |
| 设置健康检查 | 配置存活、就绪和启动探针 | 容器组模板 | [设置健康检查](/docs/developer/workload-operations/health-checks/) |
| 编辑资源限制 | 设置 CPU 和内存的 requests/limits | 容器 | [编辑资源限制](/docs/developer/workload-operations/resource-limits/) |
| 添加存储 | 挂载已有 PVC 或新建 PVC | 工作负载 | [添加存储](/docs/developer/workload-operations/add-storage/) |
| 编辑资源限制 | 配置 HPA 副本范围和指标 | 无状态、有状态 | [HPA](/docs/developer/workload-operations/hpa/) |
| 添加/编辑中断预算 | 限制自愿中断期间不可用的副本数 | 无状态、有状态 | [PDB](/docs/developer/workload-operations/pdb/) |

## 操作流程

```mermaid
flowchart LR
    A[进入工作负载 → 无状态/有状态] --> B[选择目标工作负载]
    B --> C[打开操作菜单或详情页操作]
    C --> D[修改表单或 YAML]
    D --> E[保存并观察副本状态]
```

## 常用操作说明

### 设置副本数

在无状态应用或有状态应用的操作菜单中选择副本数相关操作，输入目标副本数并保存。开启 HPA 后，期望副本数由 HPA 管理，手动扩缩入口会受限。

### 配置更新策略

无状态应用通常使用 RollingUpdate，通过 maxUnavailable 和 maxSurge 控制更新期间可用副本和额外副本数量；部分场景可使用 Recreate 策略。

### 设置健康检查

- **Liveness Probe**：检测容器是否存活，失败会重启容器。
- **Readiness Probe**：检测容器是否可接收流量，失败会从服务端点移除。
- **Startup Probe**：为慢启动应用提供启动检测，成功前不执行其他探针。

### 编辑资源限制

为容器设置 requests 和 limits，影响调度、服务质量和 HPA 利用率计算。

### 添加存储

为工作负载挂载已有持久性卷声明，或按表单创建新的持久性卷声明。

### 配置 HPA 和 PDB

- HPA 按指标自动调整副本数，需要设置最小副本数、最大副本数和目标指标。
- PDB 限制节点排空等自愿中断期间同时不可用的副本数。

## 最佳实践

- 对关键应用设置健康检查、资源限制和 PDB。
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
