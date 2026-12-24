---
title: "编辑资源限制"
description: "在 KDO 控制台中通过“编辑资源限制”弹窗为工作负载第一个容器设置 limits 并自动推导 requests，或在 YAML 中精细配置。"
sidebar_position: 4
doc_type: how-to
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 介绍

资源请求（requests）用于调度和容量预留，资源限制（limits）用于限制容器可使用的最大资源。

KDO 控制台操作菜单中的 **编辑资源限制** 弹窗只显示 limits 输入，不提供 requests 输入；保存时会自动按 limits 推导 requests，并且只修改工作负载的**第一个容器**（`spec.template.spec.containers[0].resources`）。

## 操作步骤（弹窗）

1. 进入 **工作负载 → 无状态**、**有状态** 或 Kruise 工作负载等列表，找到目标工作负载（操作菜单是否提供“编辑资源限制”以页面显示为准）。
2. 在操作菜单中点击 **编辑资源限制**，弹窗标题为“编辑资源限制”，当前容器名称固定为第一个容器。
3. 填写 CPU 的 **Limit**（单位可选 m 或核）和内存的 **Limit**（单位通常为 Mi 等）。
4. 点击 **保存**。控制台自动计算 requests：
   - CPU requests ≈ CPU limit / 8，并换算为 `m`（例如 limit `1` 核会推导约 `125m`，limit `500m` 会推导约 `62.5m`）；
   - 内存 requests ≈ 内存 limit / 4（使用 `Mi` 单位；非 Mi 单位会按 Mi 近似换算）。
5. 保存后观察工作负载滚动更新和容器组状态。

:::warning

- “编辑资源限制”弹窗**只有 limits 输入**，无法直接填写或保留独立配置的 requests；提交时会用上述规则重写第一个容器的 `requests` 与 `limits`。
- 该弹窗**仅影响第一个容器**，多容器工作负载的其他容器不会被修改。
- 需要精确控制 requests/limits、为每个容器分别配置、设置其他资源（如临时存储），或避免自动推导覆盖已有 requests 时，请编辑工作负载 YAML 的 `resources` 字段，或使用其他支持完整容器配置的入口。

:::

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
- 修改资源限制会触发容器组重建，生产环境应逐批更新；对多容器应用请优先用 YAML 精确配置并保留原有 requests。

## 常见问题

### 不设置资源限制会怎样？

容器调度不受 requests 引导，资源竞争时更容易受到影响；生产环境建议至少设置合理 requests 和 limits。由于弹窗会自动按 limit/8、limit/4 推导 requests，如需不同比例请直接编辑 YAML。

### 内存 OOMKilled？

容器内存超过 limits 被内核终止；查看监控和日志，调整 limits 或修复内存泄漏。

### Requests 设置过大会怎样？

调度器可能找不到满足条件的节点，容器组持续 Pending。

## 相关文档

- [工作负载操作](/docs/developer/workload-operations/)
- [HPA](/docs/developer/workload-operations/hpa/)
- [无状态应用](/docs/developer/workloads/deployments/)
