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

*图：创建保密字典页面，可编辑 YAML/JSON 定义并查看字段说明。*

## 创建保密字典

1. 进入目标项目和环境对应的命名空间。
2. 打开左侧 **配置 → 保密字典**。
3. 点击 **创建保密字典**，填写名称并选择类型。
4. 填写键值对；TLS 证书或镜像拉取凭据可按对应类型填写。
5. 保存后可被同命名空间的工作负载引用。

| 类型 | 用途 |
|---|---|
| Opaque | 通用键值对，如数据库密码、API 令牌 |
| TLS | 保存证书和私钥，供路由启用 HTTPS |
| Kubernetes 镜像拉取凭据 | 拉取私有镜像仓库中的镜像 |

## 使用 Secret

### 注入环境变量

在无状态、有状态、作业或定时任务的容器配置中，添加环境变量并选择来源为 Secret 的键。

### 挂载为文件

在存储卷设置中选择 Secret 并指定挂载路径。注意控制挂载文件的权限，避免敏感文件被无关进程读取。

### 镜像拉取凭据

在工作负载或容器组的镜像拉取设置中选择对应的 Secret，或将其关联到默认服务账号。

## 常见操作

- **查看**：进入 **配置 → 保密字典**，点击名称查看键名；需要时显示解码后的值。
- **编辑**：更新密码或令牌后，检查引用该 Secret 的工作负载是否需要重启。
- **删除**：先确认没有工作负载、路由或服务账号引用。

## 最佳实践

- 不要把 Secret 的 YAML 明文提交到 Git 仓库；部署清单只保留引用，密钥通过控制台或密钥管理系统下发。
- 按最小权限限制可以读取 Secret 的项目成员。
- 令牌和密码定期轮换，轮换后更新 Secret 并滚动重启相关工作负载。
- 为路由证书使用 TLS 类型 Secret，并记录证书到期时间。

## 常见问题

### Q: Secret 和 ConfigMap 如何选择？

敏感数据使用 Secret，普通配置使用 ConfigMap。

### Q: Secret 是加密的吗？

默认只做 Base64 编码，是否加密取决于集群的 Secret 静态加密配置；访问控制依赖 RBAC。

### Q: 更新 Secret 后 Pod 没反应？

以环境变量注入的值需要重启工作负载；挂载为文件的 Secret 会由 kubelet 延迟同步。

## 相关文档

- [配置](/docs/developer/configuration/)
- [配置映射](/docs/developer/configuration/configmaps/)
- [路由](/docs/developer/network-storage/ingress/)
