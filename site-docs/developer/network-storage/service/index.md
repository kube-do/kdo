---
title: "服务(Service)"
description: "在 KDO 控制台创建和管理 Service，为工作负载提供稳定的集群内访问入口。"
sidebar_position: 1
doc_type: how-to
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 介绍

Kubernetes Service 把一组容器组暴露为稳定的网络入口，屏蔽容器组重建带来的地址变化。KDO 控制台的入口是 **网络存储 → 服务**。

![服务列表](imgs/services.webp)

*图：网络存储 → 服务 列表、服务类型和创建入口。*

## 服务类型

| 类型 | 说明 |
|---|---|
| ClusterIP | 默认类型，仅在集群内可访问 |
| NodePort | 在每个节点开放固定端口，可视集群网络配置访问 |
| LoadBalancer | 使用云或集群的负载均衡器提供外部入口 |
| ExternalName | 通过 DNS 别名指向外部域名 |

运行在项目环境中的普通应用通常优先使用 ClusterIP，再由路由将服务暴露到外部。

## 创建服务

1. 进入目标项目和环境对应的命名空间。
2. 打开 **网络存储 → 服务**，点击 **创建服务**。
3. 填写服务名称，选择选择器或目标工作负载。
4. 填写端口名称、服务端口和目标端口。
5. 保存后查看服务详情中的集群内地址。

```yaml
apiVersion: v1
kind: Service
metadata:
  name: demo-service
  namespace: kdo-dev
spec:
  selector:
    app: demo
  ports:
    - name: http
      port: 80
      targetPort: 8080
```

## 访问与编辑

- 同一命名空间内可通过 `http://<service-name>:<port>` 访问。
- 服务在列表中点击名称进入详情，可查看端口和选择器。
- 编辑服务时，端口修改后需要确认工作负载实际监听的端口和路由引用是否同步。

## 常见问题

### Q: 服务没有后端？

检查选择器标签是否与容器组标签匹配，以及容器组是否处于运行状态。

### Q: 修改端口后不生效？

确认服务端口、目标端口、容器组监听端口和路由后端端口一致。

### Q: 可以在集群外直接访问吗？

普通服务默认是 ClusterIP；需要外部访问时通过路由对外暴露，或按集群条件配置 NodePort/LoadBalancer。

## 相关文档

- [网络存储](/docs/developer/network-storage/)
- [路由](/docs/developer/network-storage/ingress/)
- [无状态应用](/docs/developer/workloads/deployments/)
