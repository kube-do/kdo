---
title: "网络策略(NetworkPolicy)"
description: "在 KDO 控制台中查看和创建网络策略，控制命名空间内工作负载的入站与出站流量。"
sidebar_position: 3
doc_type: how-to
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 介绍

网络策略（NetworkPolicy）用于限制命名空间内哪些容器组可以接收或发出流量。KDO 左侧 **网络存储 → 网络策略** 提供了当前项目环境命名空间的策略列表和创建入口。

:::note
网络策略是否生效取决于集群使用的网络插件；如果集群网络插件不支持 NetworkPolicy，策略对象可以保存但不会实际隔离流量。
:::

![网络策略页面](imgs/network-policy.webp)

*图：网络存储 → 网络策略 页面与创建入口。*

## 使用流程

1. 确认目标应用和依赖服务的端口、标签。
2. 打开 **网络存储 → 网络策略**，点击 **创建** 下拉按钮，选择 **表单** 或 **从 YAML**。
3. 在“Pod 选择器”中选择策略作用目标：
   - **此命名空间中的所有容器组**：使用空 Pod 选择器，策略会选中此命名空间内的所有 Pod。界面会提示“空选择器会选择此命名空间中的所有 Pod”，请谨慎使用；
   - **匹配标签选择器的容器组**：添加标签选择器精确匹配目标 Pod，避免误隔离其他工作负载。
4. 在 **策略方向** 中勾选 **Inbound（入站）** 和/或 **Egress（出站）**，并分别为入站规则（From）和出站规则（To）配置来源/目标与端口。仅配置一个方向时，另一个方向不会被该策略隔离。
5. 保存后在测试环境验证应用访问和依赖连通性，再按需应用到生产环境。

## 策略规则要点

| 字段 | 说明 |
|---|---|
| Pod 选择器 | 指定策略作用于哪些容器组；选择“此命名空间中的所有容器组”等价于空选择器，风险较高，建议改用“匹配标签选择器的容器组” |
| 策略方向 | Inbound（入站，`Ingress`）和/或 Egress（出站）；未勾选的方向不受该策略隔离 |
| 入站来源（From） | 允许哪些容器组、命名空间或 IP 段访问；条目内多个选择器为 AND，多个条目之间为 OR |
| 出站目标（To） | 允许容器组访问哪些容器组、命名空间或 IP 段 |
| 端口 | 允许的协议和端口；启用 Egress 时需显式允许集群 DNS（通常 UDP/TCP 53） |

:::warning 空 Pod 选择器与 Egress 风险

- 空 Pod 选择器会选中此命名空间中的所有 Pod；在共享命名空间中可能意外隔离其他工作负载，请优先使用匹配标签选择器。
- 一旦某方向的策略选中 Pod，该方向就变为默认拒绝，只允许列出的规则；启用 Egress 后如果未允许 DNS，会阻断域名解析。
- `namespaceSelector` 使用命名空间标签匹配；如需按命名空间名称匹配，请使用 Kubernetes 自动写入的 `kubernetes.io/metadata.name` 标签。

:::

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-web-from-ingress
  namespace: kdo-dev
spec:
  podSelector:
    matchLabels:
      app: demo
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: ingress-nginx
      ports:
        - protocol: TCP
          port: 8080
```

## 常见问题

### Q: 创建网络策略后应用访问不通？

检查规则是否同时限制了入站和出站、依赖服务的命名空间标签是否匹配、端口协议是否正确。

### Q: 需要允许 DNS 解析吗？

如果配置了 Egress 限制，通常需要允许访问集群 DNS 的 53 端口，否则域名解析会失败。

### Q: 如何排查策略是否生效？

先查看策略详情中的作用对象和允许规则，再在同命名空间临时创建测试容器组验证连通性；确认后删除测试资源。

## 相关文档

- [网络存储](/docs/developer/network-storage/)
- [服务](/docs/developer/network-storage/service/)
- [路由](/docs/developer/network-storage/ingress/)
