---
title: "容器组（Pod）"
description: "在 KDO 控制台工作负载 → 容器组中查看容器组状态，查看日志、进入终端、上传下载文件和调试容器组。"
sidebar_position: 2
doc_type: how-to
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 介绍

容器组（Pod）是 Kubernetes 中最小的部署单元，包含一个或多个共享网络和存储的容器。控制台入口是 **工作负载 → 容器组**。

![容器组列表](imgs/pods.webp)

*图：工作负载 → 容器组 列表，可查看状态、就绪数量和操作菜单。*

## 查看容器组

1. 进入目标项目和环境。
2. 打开左侧 **工作负载 → 容器组**。
3. 在列表查看容器组名称、状态、重启次数和所在节点。
4. 点击名称进入详情页，查看容器、事件、日志和 YAML。

### 创建容器组

容器组列表右上角提供 **创建 Pod** 按钮，点击后进入 YAML 编辑器（当前没有容器组表单页面），保存后直接创建 Pod 资源。

:::warning

直接创建的 Pod 是“裸 Pod”，不受 Deployment/StatefulSet 等控制器管理：Pod 退出、被驱逐或节点故障后不会自动重建；也不会自动带有 Service 需要的选择器标签，通常只能用于临时验证。长期运行的服务请使用 **工作负载 → 无状态** 或 **有状态** 创建。创建前还需确认命名空间配额、安全策略和标签符合要求。

:::

## 对象关系

```mermaid
flowchart LR
    D[Deployment / StatefulSet / Job] --> P[容器组 Pod]
    C[ConfigMap] --> P
    S[Secret] --> P
    V[PVC] --> P
    SV[Service] --> P
```

## 常用操作

### 查看日志

在容器组详情中选择容器查看实时或历史日志；日志可用于排查启动失败、健康检查异常和业务错误。

### 进入终端

在容器组操作中打开终端（exec 到原容器），选择容器后执行命令。终端依赖容器内已有 shell，生产环境操作需谨慎。如果原容器缺少 shell 或无法启动，可使用下方的“调试容器组”。

### 上传和下载文件

在容器组详情或终端操作中使用上传、下载文件能力，传输配置文件或排查产物。

### 调试容器组

点击容器组/容器的 **调试** 会进入调试终端页面，控制台会**克隆目标 Pod 规格**创建一个独立的临时 Pod，名称为 `<pod 名称>-debug`：

- 临时 Pod 复制原 Pod 的容器镜像、资源配置、卷、安全上下文和 ServiceAccount 等，但把容器入口命令改为 shell（Linux 通常为 `/bin/sh`、Windows 为 `cmd`），移除就绪探针（readinessProbe）和存活探针（livenessProbe）并开启交互式终端（startupProbe 不会被移除）；
- 临时 Pod 是**独立的 Pod**，与原 Pod **不共享网络命名空间、进程命名空间或文件系统**；它不会附加到原 Pod 中，也不会自动继承原 Pod 的临时状态；
- 原 Pod 的 `labels`、`ownerReferences`、`host`、`nodeName` 会被清理，并添加 `debug.kubernetes.io/source-container` 和 `debug.kubernetes.io/source-resource` 注解以便追踪来源；
- 关闭终端窗口或页面时会自动删除该临时 Pod（如果保留了独立终端会话，请确认其清理状态）。

:::warning

调试临时 Pod 使用原容器的镜像、资源请求/限制、卷和安全上下文，可能占用额外配额、被调度到不同节点，也可能写入共享的持久化卷或影响共享配置；删除前请确认没有需要保留的调试内容，不要在生产环境随意调试或留下临时 Pod。

:::

## 常见故障状态 {#故障排查}

### 一直 Pending

检查集群可调度资源、节点污点、亲和性、PVC 绑定和资源请求。

### ImagePullBackOff / ErrImagePull

检查镜像地址、标签、私有仓库镜像拉取 Secret 和网络连通性。

### CrashLoopBackOff

查看容器日志和事件，确认启动命令、配置、依赖服务和健康检查配置。

### OOMKilled

容器内存超过 limits 会被终止，检查内存限制和泄漏问题。

### Evicted

节点资源压力或临时存储不足可能驱逐容器组，检查节点状态和资源请求。

## 最佳实践

- 长期服务优先使用无状态应用或有状态应用管理，不要直接创建裸容器组。
- 配置合理的资源 requests/limits 和健康检查。
- 排查完成后及时删除临时调试 Pod（`<pod>-debug`）和一次性容器组，避免占用资源或挂载残留。

## 相关文档

- [无状态应用](/docs/developer/workloads/deployments/)
- [有状态应用](/docs/developer/workloads/statefulsets/)
- [作业](/docs/developer/workloads/jobs/)
