---
title: "添加存储"
description: "在 KDO 控制台中为无状态、有状态等工作负载挂载持久化存储，支持使用已有 PVC 或新建 PVC。"
sidebar_position: 3
doc_type: how-to
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 介绍

为工作负载添加持久化存储后，数据在容器组重建或迁移后仍可保留。KDO 支持从已有 **持久性卷声明（PVC）** 挂载，或在表单中创建新的 PVC。

## 操作流程

1. 进入目标项目和环境。
2. 打开 **工作负载 → 无状态**、**有状态** 或其他支持的工作负载列表。
3. 找到目标工作负载，在操作菜单中选择 **添加存储**。
4. 选择已有 PVC 或新建 PVC，填写挂载路径、子路径和读写配置，并选择要挂载的容器。
5. 保存后等待容器组更新并确认挂载成功。

:::note

当前控制台“添加存储”仅支持 Deployment、DeploymentConfig、ReplicaSet、ReplicationController、StatefulSet、DaemonSet。**Job 和 CronJob 请通过 YAML 挂载 `volumes`/`volumeMounts`。**

:::

## 使用已有 PVC

1. 先确认目标 PVC 与工作负载在同一命名空间且状态为已绑定。
2. 在存储卷设置中选择已有 PVC。
3. 填写容器内挂载路径，并确认是否只读。
4. 保存后进入容器验证目录内容和权限。

## 新建 PVC 并挂载

1. 在存储配置中选择创建新的持久性卷声明。
2. 选择存储类、访问模式和容量。
3. 设置容器内挂载路径。
4. 保存后同时创建工作负载存储配置和 PVC 对象。

## 注意事项

- 子路径挂载可以让多个容器共享同一个 PVC 的不同目录。
- 删除工作负载通常不会删除 PVC；删除前确认数据已备份。
- PVC 扩容需底层存储类支持，扩容后部分文件系统仍需调整。

## 常见问题

### Q: 添加存储后容器组无法启动？

检查 PVC 是否已绑定、存储类是否可用、挂载路径和访问模式是否匹配。

### Q: 如何扩容 PVC？

在 **网络存储 → 持久性卷声明** 中选择目标 PVC 编辑容量，等待存储后端完成扩容。

### Q: 删除工作负载会删除 PVC 吗？

通常不会。PVC 是独立资源，需要单独删除并确认数据不再需要。

## 相关文档

- [持久性卷声明](/docs/developer/network-storage/pvc/)
- [工作负载操作](/docs/developer/workload-operations/)
- [有状态应用](/docs/developer/workloads/statefulsets/)
