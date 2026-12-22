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
2. 打开 **网络存储 → 网络策略**，点击创建。
3. 选择策略作用的容器组（Pod 选择器），配置允许的入站和/或出站规则。
4. 保存后在测试环境验证应用访问和依赖连通性，再按需应用到生产环境。

## 策略规则要点

| 字段 | 说明 |
|---|---|
| Pod 选择器 | 指定策略作用于哪些容器组 |
| 策略类型 | Ingress（入站）和/或 Egress（出站） |
| 入站来源 | 允许哪些容器组、命名空间或 IP 段访问 |
| 出站目标 | 允许容器组访问哪些目标 |
| 端口 | 允许的协议和端口 |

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
        - namespaceSelector: {}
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
