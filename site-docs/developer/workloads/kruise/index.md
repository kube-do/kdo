---
title: "OpenKruise 工作负载"
description: "在 KDO 控制台中，集群安装 OpenKruise 后会显示 Kruise无状态 与 Kruise有状态 菜单，分别对应 CloneSet 与 Kruise StatefulSet。"
sidebar_position: 5
doc_type: explanation
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 介绍

OpenKruise 是面向 Kubernetes 的扩展工作负载组件。集群安装 OpenKruise CRD 后，KDO 工作负载菜单会显示 **Kruise无状态** 和 **Kruise有状态** 两个入口，分别对应 CloneSet 和 Kruise StatefulSet。

:::note
这两个菜单依赖集群中的 OpenKruise 组件；未安装时不会显示。原生 Kubernetes 场景使用 **无状态**（Deployment）和 **有状态**（StatefulSet）即可。
:::

## CloneSet（Kruise无状态）

CloneSet 是 OpenKruise 面向无状态应用的增强工作负载，支持原地升级、分批发布和精细化更新策略，常用于替代需要更高效发布的无状态应用。

1. 打开 **工作负载 → Kruise无状态**。
2. 点击创建入口，填写名称、Pod 数（副本数）、镜像和更新策略等配置。
3. 使用分批发布策略时，观察各批次副本状态。
4. 在详情页和操作菜单中可执行 **编辑 Pod 数**、**重启工作负载**、**删除** 等操作（还提供添加存储、健康检查、编辑资源限制和容器组中断预算等操作，以页面实际菜单为准）。

## Kruise StatefulSet（Kruise有状态）

Kruise StatefulSet 在原生 StatefulSet 的基础上支持原地升级和更丰富的发布控制。

1. 打开 **工作负载 → Kruise有状态**。
2. 创建时配置 Pod 数（副本数）、镜像、服务名称、存储和更新策略。
3. 通过详情页查看副本版本和升级进度。
4. 操作菜单同样使用 **编辑 Pod 数**、**重启工作负载**、**删除** 等操作名称；按业务需要选择原地升级或重建升级。

## 与原生工作负载对比

| 能力 | Deployment | StatefulSet | CloneSet | Kruise StatefulSet |
|---|---|---|---|---|
| 无状态副本管理 | 支持 | 不推荐 | 支持 | 不推荐 |
| 稳定身份与存储 | 不支持 | 支持 | 通常不需要 | 支持 |
| 原地升级 | 不支持 | 不支持 | 支持 | 支持 |
| 分批发布 | 通过滚动更新 | 通过滚动更新 | 支持更细粒度策略 | 支持更细粒度策略 |

## 常见问题

### Q: 为什么左侧没有 Kruise 菜单？

集群未安装对应 CRD 时菜单不显示，请联系平台管理员确认集群组件。

### Q: 从 Deployment 迁移到 CloneSet 需要注意什么？

确认发布策略、镜像更新方式和监控告警适配，先在测试环境验证。

## 相关文档

- [工作负载](/docs/developer/workloads/)
- [无状态应用](/docs/developer/workloads/deployments/)
- [有状态应用](/docs/developer/workloads/statefulsets/)
