---
title: "编辑资源限制"
description: "在 KDO 控制台中为工作负载容器设置 CPU、内存的 requests 和 limits。"
sidebar_position: 4
doc_type: how-to
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 介绍

资源请求（requests）用于调度和容量预留，资源限制（limits）用于限制容器可使用的最大资源。KDO 控制台可在工作负载编辑中为容器配置 CPU 和内存的 requests/limits。

## 操作步骤

1. 进入 **工作负载 → 无状态** 或 **有状态**，找到目标工作负载。
2. 打开操作菜单中的资源限制配置，或编辑容器配置。
3. 为容器填写 CPU 和内存的 requests、limits。
4. 保存后观察工作负载滚动更新和容器组状态。

## Requests 和 Limits

- `requests` 会影响调度器把容器安排到有足够资源的节点。
- `limits` 是容器可使用的上限，CPU 超限会被限流，内存超限可能被终止（OOMKilled）。
- 不设置 requests/limits 时容器属于 BestEffort 服务质量等级；设置合理的 requests 和 limits 有助于稳定性和资源规划。

## QoS 等级

| QoS | 条件 |
|---|---|
| Guaranteed | 所有容器都设置 CPU 和内存 requests 且等于 limits |
| Burstable | 至少设置部分 requests/limits，但不满足 Guaranteed |
| BestEffort | 未设置 requests 和 limits |

## 最佳实践

- 根据应用监控数据设置 requests 和 limits，避免设置过大导致资源浪费或过小导致频繁 OOM。
- 内存 limits 应留出余量，同时关注应用实际峰值和非堆内存。
- CPU limits 过低可能导致限流和响应变慢，可结合业务延迟指标调整。
- 修改资源限制会触发容器组重建，生产环境应逐批更新。

## 常见问题

### 不设置资源限制会怎样？

容器调度不受 requests 引导，资源竞争时更容易受到影响；生产环境建议至少设置合理 requests 和 limits。

### 内存 OOMKilled？

容器内存超过 limits 被内核终止；查看监控和日志，调整 limits 或修复内存泄漏。

### Requests 设置过大会怎样？

调度器可能找不到满足条件的节点，容器组持续 Pending。

## 相关文档

- [工作负载操作](/docs/developer/workload-operations/)
- [HPA](/docs/developer/workload-operations/hpa/)
- [无状态应用](/docs/developer/workloads/deployments/)
