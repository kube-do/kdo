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

在容器组操作中打开终端，选择容器后执行命令。终端依赖容器内已有 shell，生产环境操作需谨慎。

### 上传和下载文件

在容器组详情或终端操作中使用上传、下载文件能力，传输配置文件或排查产物。

### 调试容器组

使用调试能力在目标容器组旁启动临时调试容器，共享网络或进程命名空间，用于排查缺少工具或无 shell 的容器镜像。调试完成后删除临时资源。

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
- 排查完成后及时删除临时调试容器和一次性容器组。

## 相关文档

- [无状态应用](/docs/developer/workloads/deployments/)
- [有状态应用](/docs/developer/workloads/statefulsets/)
- [作业](/docs/developer/workloads/jobs/)
