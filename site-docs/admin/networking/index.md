---
title: "网络"
description: "管理员网络视图在服务与路由之外提供 NetworkPolicy 与 Gateway API 管理，用于控制命名空间和 Pod 之间的流量，并发布多协议入口。"
sidebar_position: 5
doc_type: explanation
audience: [admin]
owner: docs-admin
last_reviewed: 2026-12-22
status: stable
---

## 管理员网络菜单

管理员控制台将基础网络资源和管理员网络策略放在 **网络** 分组下，并将 Gateway API 单独作为顶级菜单组：

**网络**：
1. [服务](/docs/developer/network-storage/service/)（Service）
2. [路由](/docs/developer/network-storage/ingress/)（Ingress）
3. [网络策略](/docs/admin/networking/network-policies/)（NetworkPolicy）

**Gateway API**：
1. 网关（Gateway）
2. HTTP 路由、gRPC 路由、TLS 路由、TCP 路由、UDP 路由
3. 网关类（GatewayClass）
4. 引用授权（ReferenceGrant）
5. 后端 TLS 策略（BackendTLSPolicy）

完整字段说明和示例见 [Gateway API 网关与路由](/docs/admin/networking/gateway-api/)。

## 功能地图

```mermaid
flowchart TD
    A[管理员控制台网络] --> B[服务 Service]
    A --> C[路由 Ingress]
    A --> D[网络策略 NetworkPolicy]
    A --> M[Gateway API]
    M --> N[GatewayClass 网关类]
    M --> O[Gateway 网关]
    O --> P[HTTPRoute / GRPCRoute / TLSRoute / TCP / UDPRoute]
    P --> B
    D --> E[Pod 选择器]
    D --> F[命名空间选择器]
    D --> G[IP 块选择器]
    B --> H[为 Pod 提供稳定访问入口]
    C --> I[对外暴露 HTTP 与 HTTPS]
    D --> J[控制 Pod 入站与出站]
    J --> K[由 Calico 等 CNI 执行]
    K --> L[实现零信任与多租户隔离]
```

服务与路由负责流量的接入和转发，网络策略负责决定哪些流量可以到达 Pod；两者配合构成完整的网络访问模型。Gateway API 在 Ingress 之外提供分层的网关、路由和跨命名空间授权模型，适合多协议与多团队场景。

## 常用任务

### 创建网络策略

进入 **网络 → 网络策略**，选择目标命名空间，配置：

- Pod 选择器：策略作用于哪些 Pod。
- 入站规则：允许哪些来源访问目标端口。
- 出站规则：允许目标 Pod 访问哪些外部地址。
- 策略类型：`Ingress`、`Egress` 或两者。

没有匹配任何策略的 Pod 默认允许全部流量；一旦有策略选中该 Pod，未明确允许的流量会被拒绝。

### 验证策略是否生效

```bash
kubectl get networkpolicy -n <namespace>
kubectl describe networkpolicy <name> -n <namespace>
kubectl get pods -n <namespace> --show-labels
```

从一个 Pod 测试到另一个 Pod 或 Service 的连通性，确认策略选择器和端口与实际负载一致。

### 排查 DNS 与出站流量

启用出站隔离后，必须显式允许 DNS：

```yaml
egress:
  - to:
      - namespaceSelector: {}
    ports:
      - protocol: UDP
        port: 53
      - protocol: TCP
        port: 53
```

否则 Pod 可能能解析已有连接，但新的 DNS 查询会超时。

### 发布 Gateway API 路由

1. 确认已有 `Accepted=True` 的 GatewayClass。
2. 进入 **Gateway API → 网关**，创建 Gateway 并配置监听器、端口和 TLS。
3. 进入 **Gateway API → HTTP 路由**，添加父引用、主机名、路径和后端 Service。
4. 使用 `kubectl describe gateway,httproute` 检查 `Accepted`、`Programmed` 和 `ResolvedRefs` 条件。

完整字段说明、TLS 与跨命名空间授权示例见 [Gateway API 网关与路由](/docs/admin/networking/gateway-api/)。

## 排查思路

| 现象 | 优先检查 |
|---|---|
| 策略创建后完全没效果 | CNI 是否支持 NetworkPolicy，策略是否选中目标 Pod |
| 服务访问偶发超时 | DNS、出站规则、端口协议是否正确 |
| 只允许部分 Pod 访问 | 检查 Pod 标签与 namespaceSelector |
| 生产环境误拦截 | 先观察策略命中，再逐步收紧规则 |
| 跨命名空间访问失败 | 同时检查来源和目标命名空间的策略 |
| Gateway API 访问异常 | 检查 Gateway/Route 的 Accepted、Programmed、ResolvedRefs 条件，以及 ReferenceGrant 和后端端口 |

## 最佳实践

- 先使用默认允许，确认业务流量后再逐步收紧。
- 为每个环境单独维护策略，不要直接复制生产策略到开发环境。
- 使用稳定的标签选择 Pod，避免依赖自动生成的名称。
- 明确允许 DNS、监控、日志和镜像仓库等基础出站流量。
- 变更前在测试环境验证，并保留回滚用的 YAML。

## 相关文档

- [网络策略](/docs/admin/networking/network-policies/)
- [Gateway API 网关与路由](/docs/admin/networking/gateway-api/)
- [服务](/docs/developer/network-storage/service/)
- [路由](/docs/developer/network-storage/ingress/)
- [命名空间](/docs/admin/namespaces/)
- [事件](/docs/observability/events/)
