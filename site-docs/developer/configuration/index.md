---
title: "配置"
description: "在 KDO 控制台中使用配置映射（ConfigMap）和保密字典（Secret）管理工作负载的非敏感与敏感配置。"
sidebar_position: 5
doc_type: explanation
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 介绍

KDO 开发者视角的 **配置** 菜单包含两类资源：**配置映射（ConfigMap）** 和 **保密字典（Secret）**。它们都可以作为环境变量、命令行参数或存储卷文件注入工作负载，从而把配置与容器镜像分离。

| 资源 | 控制台菜单 | 存储内容 | 典型用途 |
|---|---|---|---|
| 配置映射（ConfigMap） | 配置 → 配置映射 | 非敏感明文配置 | 应用配置、配置文件、启动参数 |
| 保密字典（Secret） | 配置 → 保密字典 | 敏感配置（Base64 编码存储） | 密码、令牌、证书、镜像拉取凭据 |

:::warning[安全提示]
Secret 的数据只做 Base64 编码，不是加密。请结合集群的 Secret 静态加密和 RBAC 权限使用，不要把 Secret 明文写入 Git 仓库、镜像或公共日志。
:::

## 两种资源的关系

```mermaid
flowchart LR
    C[配置映射 ConfigMap] --> W[工作负载 Deployment / StatefulSet / Pod]
    S[保密字典 Secret] --> W
    S --> I[镜像拉取 Secret]
    S --> T[路由 TLS 证书]
    W --> P[容器组 Pod]
```

- 配置映射和保密字典都受命名空间隔离，只能在所属命名空间内被工作负载引用。
- Secret 还可以作为镜像拉取凭据或路由 TLS 证书的来源；TLS 证书 Secret 通常在从 YAML 创建页中定义 `type: kubernetes.io/tls` 和 `tls.crt`/`tls.key`，或在源 Secret/键值表单中提供对应数据。
- 配置修改后，挂载为卷的文件通常会自动更新；以环境变量注入的配置需要重新创建容器组才会生效。

## 快速开始

### 创建配置映射

1. 进入目标项目和环境对应的命名空间。
2. 打开左侧 **配置 → 配置映射**，点击 **创建 配置映射**。
3. 在创建配置映射页面填写名称、键/值（Data）和可选的 **不可变（Immutable）**、**二进制数据（Binary Data）**；也可以在表单顶部切换到 YAML 视图编辑。
4. 保存后即可在工作负载中引用。

### 创建保密字典

1. 打开左侧 **配置 → 保密字典**，点击 **创建** 下拉按钮。
2. 按用途选择创建方式：**键/值 secret**、**镜像 pull secret**、**源 Secret**、**Webhook secret** 或 **从 YAML**。
3. 表单方式没有统一的“类型”下拉，类型由所选创建方式和数据键推导决定（例如镜像 pull secret、源 Secret、Webhook secret 各自使用专用表单）；**从 YAML** 会打开标题为 **创建保密字典** 的 YAML 创建页，可自行指定 `type` 与 `data`/`stringData`。TLS 类型没有专用表单项，可通过从 YAML 创建，或在键/值中使用 `tls.crt` 与 `tls.key` 等特定键。
4. 保存后可在工作负载的环境变量、存储卷或镜像拉取设置中使用。

详细入口、字段和类型判定规则见[保密字典](/docs/developer/configuration/secrets/)。

### 在工作负载中使用

- **环境变量**：编辑无状态、有状态、作业或定时任务的容器配置，在环境变量中选择来自 ConfigMap 或 Secret 的键。
- **配置文件**：在存储卷中把 ConfigMap 或 Secret 挂载为文件，指定挂载路径。
- **镜像拉取**：在容器组或工作负载的镜像设置中选择已有的镜像拉取 Secret。

## 常见操作

| 操作 | 入口 | 说明 |
|---|---|---|
| 查看键值 | 配置 → 配置映射 / 保密字典 → 名称 | Secret 在控制台默认按需显示解码后的值 |
| 编辑 | 详情页 → 编辑 | 修改后按注入方式生效 |
| 删除 | 列表操作菜单或详情页 → 删除 | 删除前先确认没有工作负载引用 |
| 更新镜像拉取凭据 | 配置 → 保密字典 → 编辑 | 适用于仓库密码或令牌轮换 |

## 最佳实践

- 把非敏感配置放入 ConfigMap，把密码、令牌、证书放入 Secret。
- 按环境拆分配置映射和保密字典，不要把一个环境的值直接复用到生产环境。
- 修改配置后滚动重启工作负载，确保所有副本使用新的环境变量。
- 在 Git 中只保存部署清单的引用关系，不提交 Secret 的明文数据。

## 常见问题

### Q: 修改 ConfigMap 后应用没有变化？

以环境变量方式注入的配置在容器启动时确定，需要滚动重启工作负载；以存储卷方式挂载的文件会在一段时间后由 kubelet 同步更新。

### Q: ConfigMap 能跨命名空间使用吗？

不能。工作负载只能引用同一命名空间内的 ConfigMap 或 Secret。

### Q: Secret 是加密的吗？

Secret 默认只做 Base64 编码，是否加密取决于集群的静态加密配置；请通过 RBAC 控制访问权限。

## 相关文档

- [配置映射](/docs/developer/configuration/configmaps/)
- [保密字典](/docs/developer/configuration/secrets/)
- [无状态应用](/docs/developer/workloads/deployments/)
- [服务](/docs/developer/network-storage/service/)
