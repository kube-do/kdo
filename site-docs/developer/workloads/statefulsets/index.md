---
title: "有状态应用(StatefulSet)"
description: "在 KDO 控制台工作负载 → 有状态中创建和管理有状态应用（StatefulSet），使用稳定网络身份和独立存储。"
sidebar_position: 4
doc_type: how-to
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 介绍

有状态应用（StatefulSet）适用于需要稳定网络标识、有序启动/停止和每副本独立存储的应用，例如数据库、消息队列和分布式存储组件。控制台入口是 **工作负载 → 有状态**。

![有状态应用页面](imgs/statefulsets.webp)

*图：工作负载 → 有状态 页面与“创建 有状态应用”入口（示例环境暂未创建有状态应用）。*

:::note 控制台文案问题

当前中文界面中，StatefulSet 的列表/详情/导航部分文案被翻译为 **“有状态级”**（应为“有状态应用”）。看到“有状态级”即对应本页的 StatefulSet；左侧菜单的 **有状态** 与之相同。

:::

## 创建有状态应用

1. 进入目标项目和环境。
2. 打开左侧 **工作负载 → 有状态**。
3. 点击 **创建 有状态应用**，填写名称、副本数、更新策略、容器镜像、环境变量等配置。
4. 在 **Volume Claim Templates（卷申请模板）** 区域按需添加存储卷模板（名称、StorageClass、访问模式、容量和单位）。创建表单只支持生成 `volumeClaimTemplates`，不能直接选择或挂载已有的 PVC。
5. 如需挂载已有 PVC，请先创建 StatefulSet，然后在详情/操作菜单中使用 **添加存储**（StatefulSet 属于支持添加存储的工作负载类型），或编辑 StatefulSet YAML 的 `spec.template.spec.volumes`/`volumeMounts`。
6. 保存后等待副本按顺序就绪。

## 关键特性

- **稳定网络标识**：每个副本拥有固定的名称和 DNS 标识，通常需要配合 Headless Service 使用。
- **有序部署与更新**：副本按序号依次创建和更新。
- **独立存储**：每个副本可以拥有自己的 PVC，重建后重新挂载。
- **滚动更新**：支持 RollingUpdate 和 OnDelete 等策略。

## 存储与网络

```mermaid
flowchart LR
    HS[Headless Service / 服务] --> S0[应用副本 0]
    HS --> S1[应用副本 1]
    S0 --> P0[持久性卷声明 0]
    S1 --> P1[持久性卷声明 1]
```

- 每个副本按名称和序号匹配存储卷。
- 通过服务或 Headless Service 访问副本。
- 删除 StatefulSet 不一定会删除关联 PVC，清理时需单独确认。
- 当前控制台 HPA 表单仅支持 Deployment/DeploymentConfig，不支持 StatefulSet（有状态应用）；StatefulSet 可通过 **编辑 Pod 数 / 编辑容器组数量** 手动调整副本。

## 更新与扩缩容

- 先确认应用支持副本级扩缩容和滚动更新。
- 缩容前确认被移除副本的数据和角色状态。
- 修改镜像或配置后，观察副本更新顺序和就绪状态。

## 常见问题

### 容器组一直 Pending

检查 PVC 是否绑定、存储类是否可用以及副本调度资源。

### 新容器组启动顺序卡住

查看就绪探针、依赖服务和前置副本状态。

### 删除后数据仍存在

删除 StatefulSet 默认不会删除 PVC；如需释放存储，检查并删除对应的持久性卷声明。

## 相关文档

- [工作负载](/docs/developer/workloads/)
- [持久性卷声明](/docs/developer/network-storage/pvc/)
- [添加存储](/docs/developer/workload-operations/add-storage/)
- [服务](/docs/developer/network-storage/service/)
