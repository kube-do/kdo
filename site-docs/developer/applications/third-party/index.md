---
title: "外部第三方服务接入"
description: "在 KDO 中接入运行于集群之外、不由 KDO 管理的外部服务，并通过配置、凭据和网络策略保持可维护的连接。"
sidebar_position: 7
doc_type: how-to
audience: [developer]
owner: docs-ops
last_reviewed: 2026-12-22
status: stable
---

## 适用范围

本页中的“第三方服务”指**运行在 KDO 集群之外、生命周期不受 KDO 管理，但需要与集群内应用通信的服务**。例如：

- 独立运行业务数据库或遗留系统；
- 托管在云上的 SaaS、API 或消息服务；
- 运行在 Windows 服务器或其他非 Kubernetes 环境中的 .NET 服务；
- 尚未迁移到 KDO 的企业内部系统。

:::note 当前接入方式

当前 KDO 开发者控制台不提供旧版开发视图中的“应用视图 → 添加组件 → 第三方组件”等入口；外部服务请按本页方式通过地址、凭据、网络和配置管理接入。

:::

## 当前推荐接入方式

外部服务不经过 Git 应用构建，也不作为项目中的 Git 应用展示。集群内应用通过以下方式访问它：

```mermaid
flowchart LR
    A[集群内应用 Pod] --> B[配置映射中的地址与参数]
    A --> C[保密字典中的账号与 Token]
    A --> D[网络通路到外部服务]
    D --> E[外部服务: Oracle / SaaS / 遗留系统 / Windows 服务]
```

1. **确认网络可达性**：外部服务地址能被集群节点和 Pod 解析并访问，例如通过专线、VPN、VPC 对等连接或白名单访问；
2. **集中管理连接信息**：把主机名、端口、库名、桶名等非敏感参数放入 [配置映射（ConfigMap）](/docs/developer/configuration/configmaps/)；把用户名、密码、Token、证书等放入 [保密字典（Secret）](/docs/developer/configuration/secrets/)；
3. **在应用中引用配置**：通过环境变量、配置文件挂载或应用支持的配置读取方式注入这些 ConfigMap 和 Secret；
4. **约束网络访问**：如需限制哪些工作负载可访问外部地址或端口，可结合 [网络策略](/docs/developer/network-storage/policy/) 配置出站规则；具体是否生效取决于集群网络插件的支持情况；
5. **配置域名与入口**：如果外部服务需要被集群内应用通过固定名称访问，可由平台管理员确认是否创建 `ExternalName` Service、统一代理或内部 DNS 记录；如果外部服务需要主动回调集群内应用，则通过 [路由（Ingress）](/docs/developer/network-storage/ingress/) 或服务暴露入口。

## 接入示例

### 外部数据库

外部 Oracle 或 MySQL 数据库不在集群内运行，但开发环境需要访问：

- 在配置映射中保存：
  - 数据库主机和端口；
  - 服务名或数据库名；
  - 连接超时、连接池等非敏感参数。
- 在保密字典中保存用户名和密码；
- 在 Deployment 的环境变量或配置文件中引用上述对象；
- 确保数据库防火墙允许集群出口地址访问，并验证网络连通性。

不要在应用镜像、源码仓库、流水线日志或截图中写入数据库密码。

### 外部 HTTP / SaaS 服务

对于外部 API：

- 将基础 URL 放入 ConfigMap；
- 将 API Key 或 OAuth Client Secret 放入 Secret；
- 为应用配置 DNS 解析和出站访问策略；
- 如需健康检查，确认集群能访问外部服务的探测端点。

### 遗留 Windows 服务

旧系统暂时保留在 Windows 服务器时：

- 确认集群到 Windows 服务端口的网络连通性；
- 使用 Secret 管理认证信息；
- 在 KDO 中逐步迁移调用方或服务本身，避免把外部服务地址硬编码到大量应用中；
- 如果以后要迁移为集群内工作负载，可保持配置项名称不变，只替换地址来源。

## 安全与网络注意事项

- **不要将外部服务直接暴露到公网**，除非确有必要并已配置认证、TLS 和白名单；
- 凭据应定期轮换，并使用最小权限账号；
- 对跨网络访问记录来源地址和访问日志；
- TLS 证书需要与外部服务域名匹配，必要时通过 Secret 挂载 CA 证书；
- 如果外部服务与集群处于不同网络，出现访问失败时先分别验证 DNS 解析、路由可达性和端口连通性。

## 常见问题

### Q: 集群内无法访问外部服务？

从目标命名空间的 Pod 中检查 DNS 解析和端口连通性，再确认：

1. 外部服务是否允许集群节点或 Pod 的出口 IP 访问；
2. 集群网络插件是否启用网络策略，是否阻止了出站流量；
3. 地址和端口是否正确，是否误用了集群内部 Service 名称；
4. 是否需要通过平台统一出口代理访问。

### Q: 外部服务回调失败怎么办？

确认外部服务访问的是集群入口域名而不是 Pod IP；路由（Ingress）主机名、TLS 证书、路径和认证配置都应正确。必要时联系管理员检查集群入口网关。

### Q: 修改配置后应用没有生效？

引用 ConfigMap 或 Secret 的 Pod 可能需要重启才会重新读取配置。检查 Deployment 是否触发滚动更新，以及应用是否在启动时缓存了旧配置。

## 相关文档

- [配置映射](/docs/developer/configuration/configmaps/)
- [保密字典](/docs/developer/configuration/secrets/)
- [服务](/docs/developer/network-storage/service/)
- [路由](/docs/developer/network-storage/ingress/)
- [网络策略](/docs/developer/network-storage/policy/)
- [应用管理概览](/docs/developer/applications/)
