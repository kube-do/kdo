---
title: "保密字典(Secret)"
description: "在 KDO 控制台中创建和管理保密字典（Secret），用于保存密码、令牌、证书和镜像拉取凭据。"
sidebar_position: 2
doc_type: how-to
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 介绍

**保密字典（Secret）** 用于保存密码、API 令牌、TLS 证书和镜像拉取凭据等敏感信息。Secret 数据以 Base64 编码存储，编码不是加密，请配合 RBAC 和集群静态加密使用。

![创建保密字典](imgs/create-secret.webp)

*图：从“创建 → 从 YAML”进入的创建保密字典页面（标题为“创建保密字典”），可在 YAML 编辑器中定义 type、data/stringData，并在右侧查看字段说明。*

## 创建入口与创建方式

1. 进入目标项目和环境对应的命名空间。
2. 打开左侧 **配置 → 保密字典**。
3. 点击列表右上角的 **创建** 下拉按钮，当前下拉包含以下 5 个选项：

| 下拉选项 | 打开的页面 | 页面字段与行为 |
|---|---|---|
| **键/值 secret** | 标题为“创建键/值 secret”的表单 | 填写 **Secret name（Secret 名）** 以及一组或多组 **键（Key）/值（Value）**；值可拖放/上传文件。没有类型下拉，保存时按数据键推导 Secret 类型（通常为 Opaque）。 |
| **镜像 pull secret** | 标题为“创建镜像 pull secret”的表单 | 填写 Secret 名，并选择 **Authentication type（身份验证类型）**：**镜像 registry 凭证**（可添加多个 registry 地址、用户名、密码、邮箱）或 **上传配置文件**（上传 `.dockercfg` 或 `.docker/config.json`）。保存为镜像拉取凭据类型（`.dockerconfigjson` 或 `.dockercfg`）。 |
| **源 Secret** | 标题为“创建 source secret”的表单 | 填写 Secret 名，在 **Authentication type（身份验证类型）** 中选择 **基本身份验证（Basic authentication）**（用户名可选、密码或令牌必填）或 **SSH 密钥**（上传 SSH 私钥）；用于访问 Git 仓库。 |
| **Webhook secret** | 标题为“创建 webhook secret”的表单 | 填写 Secret 名和 **Webhook secret 键**，可手动输入或点击 **Generate** 生成；用于校验 Webhook 触发请求。 |
| **从 YAML** | 标题为 **创建保密字典** 的 YAML 编辑页 | 在编辑器中直接输入 `kind: Secret` 的 YAML/JSON（右侧显示字段说明），点击底部 **创建** 保存。YAML 方式可自行设置 `type`、`data`/`stringData`，是创建 TLS 等特定类型的通用入口；注意 `data` 值为 Base64 编码，`stringData` 可填写明文。 |

:::warning

保密字典表单没有统一的“Secret 类型”下拉，类型由所选创建方式或数据键决定；TLS 证书没有专用表单项，请通过 **从 YAML** 创建（`type: kubernetes.io/tls`，键为 `tls.crt`、`tls.key`），或在键/值 secret 中使用 `tls.crt` 与 `tls.key` 等特定键。

:::

## 类型与数据键判定

在表单中创建时，控制台会根据提交的字符串数据键推导类型；从 YAML 创建时以 YAML 中写入的 `type` 和数据键为准。

| Secret 类型 | 常见来源 / 数据键 |
|---|---|
| `Opaque` | 通用键值，如数据库密码、API 令牌；也是未匹配到以下规则时的默认类型（包括 Webhook secret 使用的按键） |
| `kubernetes.io/tls` | TLS 证书：数据键为 `tls.crt` 和 `tls.key`（通常通过 YAML 创建或键/值表单填写这两个键） |
| `kubernetes.io/dockerconfigjson` | 镜像拉取凭据：数据键为 `.dockerconfigjson`（镜像 pull secret 表单填写 registry 凭证时生成） |
| `kubernetes.io/dockercfg` | 旧格式镜像拉取凭据：数据键为 `.dockercfg` |
| `kubernetes.io/basic-auth` | 基本身份验证：包含 `password` 键（源 Secret 表单选择基本身份验证，或键/值表单使用该键） |
| `kubernetes.io/ssh-auth` | SSH 密钥：数据键仅包含 `ssh-privatekey`（源 Secret 表单选择 SSH 密钥） |
| `kubernetes.io/service-account-token` | 服务账户令牌：数据键为 `ca.crt`、`namespace`、`service-ca.crt`、`token`，需通过 YAML 或特定键组合提供 |

## 使用 Secret

### 注入环境变量

在无状态、有状态、作业或定时任务的容器配置中，添加环境变量并选择来源为 Secret 的键。

### 挂载为文件

在存储卷设置中选择 Secret 并指定挂载路径。注意控制挂载文件的权限，避免敏感文件被无关进程读取。

### 镜像拉取凭据

在工作负载或容器组的镜像拉取设置中选择对应的 Secret，或将其关联到默认服务账号。

## 常见操作

- **查看**：进入 **配置 → 保密字典**，点击名称进入详情；Secret 在控制台默认按需显示解码后的值。
- **编辑**：在详情页操作菜单或 YAML 页中更新密码、令牌或数据；更新后检查引用该 Secret 的工作负载是否需要重启。
- **删除**：先确认没有工作负载、路由或服务账号引用。

## 最佳实践

- 不要把 Secret 的 YAML 明文提交到 Git 仓库；部署清单只保留引用，密钥通过控制台或密钥管理系统下发。
- 按最小权限限制可以读取 Secret 的项目成员。
- 令牌和密码定期轮换，轮换后更新 Secret 并滚动重启相关工作负载。
- 为路由证书使用 `kubernetes.io/tls` 类型 Secret，并记录证书到期时间。

## 常见问题

### Q: Secret 和 ConfigMap 如何选择？

敏感数据使用 Secret，普通配置使用 ConfigMap。

### Q: Secret 是加密的吗？

默认只做 Base64 编码，是否加密取决于集群的 Secret 静态加密配置；访问控制依赖 RBAC。

### Q: 为什么创建页面没有 TLS 或 Opaque 类型下拉？

当前保密字典创建入口没有统一的类型下拉。如需 TLS 或指定类型，请在 **创建** 下拉中选择 **从 YAML**，在 YAML 中填写 `type` 和 `tls.crt`/`tls.key` 等数据键；普通键值请使用 **键/值 secret**。

### Q: 更新 Secret 后 Pod 没反应？

以环境变量注入的值需要重启工作负载；挂载为文件的 Secret 会由 kubelet 延迟同步。

## 相关文档

- [配置](/docs/developer/configuration/)
- [配置映射](/docs/developer/configuration/configmaps/)
- [路由](/docs/developer/network-storage/ingress/)
