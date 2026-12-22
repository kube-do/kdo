---
title: "设置健康检查"
description: "在 KDO 控制台中为工作负载容器配置 Liveness、Readiness 和 Startup 探针。"
sidebar_position: 5
doc_type: how-to
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 介绍

健康检查由 kubelet 执行，用于判断容器是否存活、是否准备好接收流量以及启动是否完成。KDO 在无状态应用和有状态应用的操作或详情编辑中提供健康检查配置。

## 探针类型

| 探针 | 作用 | 失败后果 |
|---|---|---|
| Liveness Probe | 判断容器是否存活 | 重启容器 |
| Readiness Probe | 判断容器是否可接收流量 | 从服务端点移除 |
| Startup Probe | 判断应用是否启动完成 | 启动完成前其他探针不生效；失败超过阈值后重启容器 |

## 配置步骤

1. 进入 **工作负载 → 无状态** 或 **有状态**，找到目标工作负载。
2. 打开操作菜单中的健康检查配置，或编辑容器配置。
3. 为需要检查的容器添加探针。
4. 选择检查方式：HTTP GET、TCP Socket 或 Exec 命令，并填写端口、路径或命令。
5. 设置初始延迟、间隔、超时和失败阈值，保存后观察容器组状态。

## 配置建议

- HTTP/TCP 健康检查应检查应用真实可用性，不要只检查端口监听。
- Liveness 探针的失败阈值和超时不宜过小，避免应用繁忙时误重启。
- Readiness 探针在依赖不可用时可返回失败，使流量暂不进入该副本。
- 启动耗时较长的应用增加 Startup Probe，避免 Liveness 提前重启。
- Exec 探针命令应轻量、幂等且不依赖额外工具。

## 常见问题

### Q: 健康检查失败会导致容器重启吗？

Liveness 或 Startup 失败会触发容器重启；Readiness 失败只会将容器组标记为未就绪并从服务端点移除。

### Q: 端口或路径填写错误？

检查容器实际监听地址、端口、协议和应用路由路径，并确认容器组事件中的探针错误信息。

### Q: Readiness 一直失败？

查看探针命令或 HTTP 返回码，检查依赖服务、配置和启动时间。

## 相关文档

- [工作负载操作](/docs/developer/workload-operations/)
- [无状态应用](/docs/developer/workloads/deployments/)
- [容器组](/docs/developer/workloads/pods/)
