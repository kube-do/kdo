---
title: "持久性卷声明(PVC)"
description: "在 KDO 控制台创建和挂载持久性卷声明（PersistentVolumeClaim），为工作负载申请持久化存储。"
sidebar_position: 4
doc_type: how-to
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 介绍

**持久性卷声明（PersistentVolumeClaim，PVC）** 是工作负载申请持久化存储的方式。开发者只需声明容量、访问模式和存储类，集群会匹配已有持久化卷或动态创建存储。

KDO 控制台入口是 **网络存储 → 持久性卷声明**。

![持久性卷声明列表](imgs/pvc.webp)

*图：网络存储 → 持久性卷声明 列表，可查看容量、状态、存储类和绑定卷。*

## 创建持久性卷声明

1. 进入目标项目和环境对应的命名空间。
2. 打开 **网络存储 → 持久性卷声明**。
3. 点击创建，选择存储类、访问模式和容量。
4. 填写名称并保存。
5. 等待状态变为 Bound（已绑定）后，在工作负载中挂载。

| 字段 | 说明 |
|---|---|
| 存储类 | 决定底层存储类型和动态供给能力 |
| 容量 | 申请的存储大小 |
| 访问模式 | 常见为 ReadWriteOnce，多节点共享需存储支持 ReadWriteMany |
| 名称 | 同命名空间内唯一，工作负载通过名称引用 |

## 挂载到工作负载

当前控制台 **添加存储** 操作仅支持以下工作负载类型：

- **Deployment**（无状态）
- **DeploymentConfig**（如集群启用）
- **ReplicaSet**
- **ReplicationController**
- **StatefulSet**（有状态）
- **DaemonSet**

操作步骤：

1. 进入目标工作负载（例如 **工作负载 → 无状态** 或 **有状态**），在操作菜单中选择 **添加存储**（或进入详情页操作菜单）。
2. 选择已有 PVC 或新建 PVC，填写挂载路径、子路径、只读等选项，并选择要挂载的容器。
3. 保存并等待容器组重新创建。
4. 进入容器终端或通过应用接口确认挂载目录可读写。

:::note

**Job** 和 **CronJob** 不在控制台“添加存储”支持列表中，无法通过表单挂载已有 PVC；请在 YAML 中直接编辑 `spec.template.spec.volumes`（Job）或 `spec.jobTemplate.spec.template.spec.volumes`（CronJob）并添加 `persistentVolumeClaim.claimName` 与容器 `volumeMounts`。

:::

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: demo-data
  namespace: kdo-dev
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
```

## 常见操作

- **查看状态**：列表和详情中查看绑定状态、容量、访问模式和存储类。
- **扩容**：在底层 StorageClass 允许扩容时，编辑申请容量；文件系统扩容可能需要重启容器组或调整分区。
- **删除**：删除 PVC 可能导致数据永久丢失；先用临时容器组或备份任务备份数据。

## 常见问题

### Q: PVC 一直处于 Pending？

检查存储类是否存在、容量是否满足、访问模式是否受支持，以及集群存储供给是否正常。

### Q: 无法挂载到 Pod？

确认工作负载类型在“添加存储”支持范围内（Deployment/DeploymentConfig/ReplicaSet/ReplicationController/StatefulSet/DaemonSet），PVC 与工作负载在同一命名空间且已 Bound，并检查挂载路径和权限。Job/CronJob 请通过 YAML 挂载。

### Q: 如何查看 PVC 使用了哪块存储？

在持久性卷声明详情中查看绑定的持久化卷和存储类；必要时由管理员核对底层存储。

## 相关文档

- [网络存储](/docs/developer/network-storage/)
- [无状态应用](/docs/developer/workloads/deployments/)
- [有状态应用](/docs/developer/workloads/statefulsets/)
