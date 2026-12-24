---
title: "存储"
description: "管理员通过左侧 存储 菜单管理持久性卷（PV）、持久性卷声明（PVC）、存储类（StorageClass）、卷快照、卷快照类和卷快照内容，负责存储后端配置、容量规划和数据保护。"
sidebar_position: 6
doc_type: explanation
audience: [admin]
owner: docs-admin
last_reviewed: 2026-12-22
status: stable
---

## 介绍

管理员控制台的 **存储** 菜单提供持久化存储资源的全生命周期管理，包括持久性卷（PV）、持久性卷声明（PVC）、存储类（StorageClass）、卷快照（VolumeSnapshot）、卷快照类（VolumeSnapshotClass）和卷快照内容（VolumeSnapshotContent）。管理员负责底层存储后端的配置、维护和容量规划，为开发者提供稳定高效的存储服务。

### 核心职责

- ✅ **StorageClass 管理**：定义不同性能、成本的存储类型
- ✅ **PV 供应与回收**：静态分配或动态供应，回收策略控制
- ✅ **容量监控**：跟踪存储使用率，及时扩容
- ✅ **快照与备份**：配置卷快照类，管理快照生命周期
- ✅ **存储后端集成**：对接 NFS、Ceph、云存储等 CSI 驱动

---

## 快速导航

### 常用任务

- [管理存储类](#storage-class) - 创建、编辑 StorageClass
- [查看持久性卷](#存储概念) - 集群 PV 概览和状态
- [管理卷快照](#volume-snapshot) - 创建快照、恢复数据
- [PVC 扩容与容量管理](#volume-expansion) - 调整存储容量与使用趋势
- [CSI 驱动与存储类](#storage-class) - 安装、升级 CSI 插件

### 访问路径

管理员控制台左侧 **存储** 菜单包含：

| 菜单 | 作用域 | 路径 |
|---|---|---|
| 持久性卷 | 集群级 | `/k8s/cluster/core~v1~PersistentVolume` |
| 持久性卷声明 | 命名空间级 | `/k8s/ns/:ns/core~v1~PersistentVolumeClaim` |
| 存储类 | 集群级 | `/k8s/cluster/storage.k8s.io~v1~StorageClass` |
| 卷快照 | 命名空间级 | `/k8s/ns/:ns/snapshot.storage.k8s.io~v1~VolumeSnapshot` |
| 卷快照类 | 集群级 | `/k8s/cluster/snapshot.storage.k8s.io~v1~VolumeSnapshotClass` |
| 卷快照内容 | 集群级 | `/k8s/cluster/snapshot.storage.k8s.io~v1~VolumeSnapshotContent` |

管理员可以查看所有命名空间的持久性卷声明和卷快照，与其他命名空间级资源一样通过命名空间选择器切换。

---

<a id="存储概念"></a>

## 核心概念

![持久性卷列表](imgs/persistent-volumes.webp)

*图：存储 → 持久性卷 列表，可查看卷名称、状态、容量、声明和标签等。*

### 持久性卷 (PV) vs 持久性卷声明 (PVC)

Kubernetes 存储采用**两级模型**：

- **PV（PersistentVolume）**：集群层面的存储资源（如 NFS 目录、云硬盘）
- **PVC（PersistentVolumeClaim）**：命名空间层面对存储的**请求**

**供应模式：**

| 模式 | 流程 | 管理员职责 |
|------|------|-----------|
| **静态供应** | 管理员预先创建 PV，开发者创建 PVC 绑定 | 创建和管理 PV |
| **动态供应** | 开发者创建 PVC，自动触发 PV 创建（通过 StorageClass） | 配置和维护 StorageClass 及后端 |

**推荐：** 使用动态供应，简化开发者体验。

## 存储生命周期

```mermaid
flowchart TD
    A[管理员创建 StorageClass] --> B[用户创建 PVC<br/>声明容量与访问模式]
    B --> C{是否存在匹配的 PV}
    C -->|静态供应| D[绑定已有 PV]
    C -->|动态供应| E[Provisioner 创建 PV]
    D --> F[PVC 进入 Bound 状态]
    E --> F
    F --> G[Pod 通过 volumes 引用 PVC]
    G --> H[Kubelet 将卷挂载到容器路径]
    H --> I{Pod 是否被删除}
    I -->|否| H
    I -->|是| J[PVC 保留，数据不丢失]
    J --> K{是否删除 PVC}
    K -->|否| G
    K -->|是| L{PV 回收策略}
    L -->|Retain| M[PV 变为 Released<br/>由管理员手工处理]
    L -->|Delete| N[删除 PV 与后端存储资源]
```

静态供应需要管理员先创建 PV，动态供应则由 StorageClass 自动完成；两条路径最终都要经过 PV 与 PVC 绑定后才能被 Pod 挂载。删除 PVC 后，数据是否保留取决于 PV 的回收策略。

### 卷类型

| 类型 | 生命周期 | 典型场景 |
|---|---|---|
| `EmptyDir` | 与 Pod 相同，Pod 删除即丢失 | 临时缓存、同 Pod 内容器共享 |
| `HostPath` | 与节点绑定 | 开发调试、节点代理；生产慎用 |
| `PV/PVC` | 独立于 Pod | 数据库、业务持久化数据 |
| `ConfigMap` / `Secret` | 随对象存在 | 配置文件和敏感信息挂载 |
| 云盘（EBS/ESSD 等） | 由云厂商管理 | 生产块存储 |
| `CSI` | 由驱动管理 | 标准化接入第三方存储 |
| `Local` | 与节点绑定 | 高性能本地盘；需考虑调度和可用性 |
| `NFS` | 由 NFS 服务端管理 | KDO 默认存储，开发测试常用 |
| CephFS / RBD / iSCSI 等 | 由企业存储系统管理 | 企业级共享或块存储 |

### 访问模式

| 模式 | 含义 | 典型场景 |
|---|---|---|
| `ReadWriteOnce` (RWO) | 单个节点以读写方式挂载 | 大多数块存储、单副本应用 |
| `ReadOnlyMany` (ROX) | 多个节点以只读方式挂载 | 共享只读数据集、静态内容 |
| `ReadWriteMany` (RWX) | 多个节点同时读写 | NFS、CephFS、分布式文件系统 |

RWO 限制的是“挂载节点”，不是“Pod 数量”；同一节点上的多个 Pod 仍可能共享同一个 RWO 卷。需要多节点同时读写时必须使用支持 RWX 的后端。

### 回收策略

| 策略 | 删除 PVC 后的行为 | 适用场景 |
|---|---|---|
| `Retain` | PV 保留并变为 `Released`，需管理员手工清理或重新绑定 | 数据库等需要保留数据的场景 |
| `Delete` | 删除 PV 及后端存储资源 | 临时数据、可重建环境 |

动态供应的 PV 通常继承 StorageClass 的 `reclaimPolicy`；当前示例集群的 StorageClass 的回收策略均为 `Delete`。对重要数据应在 StorageClass 或 PV 上显式设置为 `Retain`。

### KDO 默认存储

KDO 示例环境提供 `nfs-client`、`rook-ceph-block`、`cephfs`、`local-volume` 等 StorageClass。NFS 适合开发测试和对性能、安全要求不高的场景；生产环境建议根据业务选择企业级 CSI 存储，并配置快照、备份和 `Retain` 策略。

---

## 功能概览

### 1. 持久性卷声明 (PVC)

![持久性卷声明列表](imgs/persistent-volume-claims.webp)

*图：存储 → 持久性卷声明 列表，可查看名称、状态、绑定的持久性卷、容量、使用量、存储类和操作。*

<a id="storage-class"></a>

### 2. 存储类 (StorageClass)

![存储类列表](imgs/storage-classes.webp)

*图：存储 → 存储类 列表，可查看名称、置备程序、重新声明策略和默认存储类标记。*

StorageClass 定义了存储的“种类”和供应参数：

| 参数 | 说明 | 示例 |
|------|------|------|
| `provisioner` | 负责创建 PV 的置备程序（CSI 驱动或静态卷的 `kubernetes.io/no-provisioner`） | `rook-ceph.cephfs.csi.ceph.com` |
| `parameters` | 驱动特定参数（如 NFS 服务器地址、Ceph 池） | `server: nfs.example.com` |
| `reclaimPolicy` | PV 回收策略（Delete/Retain） | `Delete`（删除 PVC 时自动删 PV） |
| `volumeBindingMode` | 绑定时机（`Immediate` / `WaitForFirstConsumer`） | `WaitForFirstConsumer` 延迟绑定 |
| `allowVolumeExpansion` | 是否支持扩容 | `true` |

当前示例集群中的 StorageClass（具体列表以实际集群为准）：

| StorageClass | 置备程序（provisioner） | 回收策略 | 绑定模式 | 扩容 | 说明 |
|---|---|---|---|---|---|
| `rook-ceph-block` | `rook-ceph.rbd.csi.ceph.com` | `Delete` | `Immediate` | 支持 | Ceph RBD 块存储，标记为默认 StorageClass |
| `cephfs` | `rook-ceph.cephfs.csi.ceph.com` | `Delete` | `Immediate` | 支持 | CephFS 共享文件存储（RWX） |
| `nfs-client` | `cluster.local/nfs-subdir-external-provisioner` | `Delete` | `Immediate` | 支持 | 内置 NFS 存储，适用于开发/测试 |
| `local-volume` | `kubernetes.io/no-provisioner` | `Delete` | `WaitForFirstConsumer` | 不支持 | 本地卷，绑定节点本地存储，需要预先创建静态 PV |

生产环境可根据集群存储后端安装其他 CSI 驱动（如云盘、企业存储 CSI）并创建对应 StorageClass。示例 StorageClass 的回收策略为 `Delete`，对需要保留数据的生产存储应改为 `Retain` 或通过应用层备份。

<a id="volume-snapshot"></a>

### 3. 卷快照 (VolumeSnapshot)

快照功能允许在不中断服务的情况下备份 PVC 数据：

**资源对象：**
- `VolumeSnapshot`：快照实例（用户创建），在 `spec.source.persistentVolumeClaimName` 指定源 PVC，并可在 `spec.volumeSnapshotClassName` 指定快照类
- `VolumeSnapshotClass`：快照类（定义 CSI 驱动、删除策略等）；集群级资源，默认类通过注解 `snapshot.storage.kubernetes.io/is-default-class: "true"` 标记
- `VolumeSnapshotContent`：快照的实际实现（系统创建），由 VolumeSnapshot 绑定并记录 `spec.volumeSnapshotClassName`

**StorageClass 与快照类：**
- StorageClass **没有** `snapshotClassName` 字段；快照类由 `VolumeSnapshot.spec.volumeSnapshotClassName` 选择。
- 如果 VolumeSnapshot 未指定 `volumeSnapshotClassName`，Kubernetes 会使用带 `snapshot.storage.kubernetes.io/is-default-class: "true"` 注解的默认 VolumeSnapshotClass；没有默认类时创建 VolumeSnapshot 会失败或 Pending。
- 当前示例集群提供 `csi-rbdplugin-snapclass`（驱动 `rook-ceph.rbd.csi.ceph.com`，`deletionPolicy: Delete`），未标记为默认类，因此创建 VolumeSnapshot 时应显式指定 `volumeSnapshotClassName: csi-rbdplugin-snapclass`。

**示例：**

```yaml
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: demo-data-snapshot
  namespace: demo-dev
spec:
  volumeSnapshotClassName: csi-rbdplugin-snapclass
  source:
    persistentVolumeClaimName: demo-data
```

**典型流程：**
1. 确认源 PVC 绑定的存储驱动支持快照，并存在可用的 VolumeSnapshotClass
2. 创建 VolumeSnapshot，指定源 PVC 和（必要时）VolumeSnapshotClassName
3. CSI 驱动备份数据到快照存储，生成 VolumeSnapshotContent
4. 从快照恢复：创建新 PVC，`dataSource` 指向该 VolumeSnapshot

**限制：**
- 需要 CSI 驱动支持快照功能
- 快照一致性：应用静定期间创建最佳
- 快照存储成本：考虑保留策略

<a id="volume-expansion"></a>

### 4. 卷扩容

如果 StorageClass 设置 `allowVolumeExpansion: true`，支持在线扩容：

1. 编辑 PVC，增加 `spec.resources.requests.storage`
2. Kubernetes 自动扩展底层存储
3. 在 Pod 内部执行文件系统扩容（如 `resize2fs`）

**注意：** 并非所有存储后端都支持扩容，需提前验证。

---

## 最佳实践

### 存储类设计

- 🎯 **多级存储**：提供 `fast-ssd`（高性能）、`medium-hdd`（性价比）、`slow-archive`（归档）多类
- 🎯 **环境隔离**：dev 用 NFS，prod 用云存储
- 🎯 **默认 StorageClass**：设置一个对应用户最常用的为 default，避免开发者忘记指定
- 🎯 **参数优化**：根据后端性能调整 `fsType`、`mountOptions` 等

### 容量管理

- 📊 **监控水位**：PV/PVC 使用率 >80% 时预警，>90% 时扩容
- 📊 **配额控制**：通过 ResourceQuota 限制每个命名空间的 PVC 总容量
- 📊 **增长预测**：基于历史数据预测未来 30-90 天的存储需求
- 📊 **清理策略**：定期删除不再使用的 PVC（可通过 TTL 控制器自动化）

### 数据保护

- 🔒 **快照策略**：关键数据设置定期快照（如每天），保留最近 30 天
- 🔒 **跨区域复制**：生产数据复制到异地/跨可用区
- 🔒 **加密传输**：使用 TLS 的 NFSv4.1 或 CSI 加密驱动
- 🔒 **访问控制**：通过 RBAC 限制 PVC/PV 操作权限

### 运维

- 🛠️ **CSI 驱动升级**：先在测试环境验证，分批升级生产集群
- 🛠️ **后端监控**：监控存储后端的 IOPS、吞吐量、延迟
- 🛠️ **故障演练**：定期模拟存储后端故障，验证恢复流程
- 🛠️ **文档化**：记录 StorageClass 参数含义、适用场景、联系人

---

## 常见问题

### Q: PVC 一直处于 Pending 状态？

- 没有可用 PV：动态供应器未安装或参数错误
- StorageClass 不存在：检查 `kubectl get storageclass`
- 配额不足：ResourceQuota 限制了 PVC 总量或数量
- 后端故障：NFS 服务器宕机、云存储 API 错误

查看事件：`kubectl describe pvc <name> -n <namespace>`

### Q: PV 和 PVC 绑定失败？

检查匹配条件：
- 存储类是否匹配
- 访问模式是否匹配（RWO、RWX、ROX）
- 大小：PV 容量 >= PVC 请求容量
- 标签选择器（如果用 `claimRef` 指定）

### Q: 如何升级 CSI 驱动？

1. 查看当前驱动版本：`kubectl get csidrivers`
2. 下载新版本 Helm Chart 或 YAML
3. 在测试环境验证
4. 生产环境升级：`helm upgrade <release> <new-chart>`
5. 验证：`kubectl get pods -n <csi-namespace>` 是否全部 Running

### Q: 快照失败？

- CSI 驱动不支持快照
- VolumeSnapshot 的 `spec.volumeSnapshotClassName` 未设置且集群没有标记默认的 VolumeSnapshotClass，或指定的快照类不存在/驱动不匹配（StorageClass 本身没有 `snapshotClassName` 字段）
- PVC 已挂载到运行中的 Pod（某些驱动不支持在线快照）
- 快照存储空间不足

查看事件：`kubectl get volumesnapshot <name> -o yaml` 的 `status` 字段。

### Q: 如何回收 PV？

根据 PV 的 `reclaimPolicy`：

- `Delete`：删除 PVC 后自动删除 PV 和底层存储
- `Retain`：PVC 删除后 PV 状态变为 `Released`，需要手动清理：
  ```bash
  kubectl patch pv <pv-name> -p '{"spec":{"persistentVolumeReclaimPolicy":"Delete"}}'
  kubectl delete pv <pv-name>
  ```

建议生产环境使用 `Retain` 策略，手动确认后再删除数据。

---

## 与开发者视角的区别

开发者控制台的 **网络存储 → 持久性卷声明** 允许开发者在项目环境对应的命名空间中创建和查看 PVC。管理员视角在 `存储` 菜单中提供更完整的管理能力，可以：

- 查看**所有命名空间**的 PVC 和 PV
- 创建和管理 StorageClass
- 查看和管理 VolumeSnapshot
- 配置 CSI 驱动参数
- 直接操作底层存储系统（如 NFS 服务器、云控制台）

---

## 相关链接

- [Kubernetes PV/PVC 官方文档](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Kubernetes StorageClass](https://kubernetes.io/docs/concepts/storage/storage-classes/)
- [Kubernetes VolumeSnapshot](https://kubernetes.io/docs/concepts/storage/volume-snapshots/)
- [CSI 规范](https://github.com/container-storage-interface/spec)
- [开发者持久性卷声明指南](/docs/developer/network-storage/pvc/)
