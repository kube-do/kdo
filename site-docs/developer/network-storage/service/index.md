---
title: "服务(Service)"
description: "在 KDO 控制台通过“创建”下拉的表单或从 YAML 创建和管理 Service，为工作负载提供稳定的集群内访问入口。"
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

*图：网络存储 → 服务 列表、服务类型列和右上角“创建”下拉入口。*

## 服务类型

| 类型 | 说明 |
|---|---|
| ClusterIP | 默认类型，仅在集群内可访问；可额外勾选 **Headless service** 使 `clusterIP` 为 `None` |
| NodePort | 在每个节点开放固定端口，可视集群网络配置访问；可选择外部流量策略 |
| LoadBalancer | 使用云或集群的负载均衡器提供外部入口；可选择外部流量策略 |
| ExternalName | 通过 DNS 别名指向外部域名，需要填写 External name |

运行在项目环境中的普通应用通常优先使用 ClusterIP，再由路由将服务暴露到外部。

## 创建 Service（表单或 YAML）

1. 进入目标项目和环境对应的命名空间。
2. 打开 **网络存储 → 服务**，点击列表右上角的 **创建** 下拉按钮，选择 **表单**（或选择 **从 YAML** 进入 YAML 编辑器）。
3. 在表单中选择可选的工作负载以自动填充名称、Pod 选择器和端口，或手动填写 **名称**、**服务类型**（`ClusterIP`、`NodePort`、`LoadBalancer`、`ExternalName`）。
4. 按类型配置附加项：
   - 类型为 `ClusterIP` 时可勾选 **Headless service**；
   - 类型为 `NodePort` 或 `LoadBalancer` 时，在 **Select traffic policy** 中选择流量策略 `Cluster` 或 `Local`（对应 `externalTrafficPolicy`）；
   - 类型为 `ExternalName` 时填写 **External name**。
5. 配置 **Pod selector** 标签和 **Ports** 端口表。表格列依次为 **Name（名称）**、**Service port（服务端口）**、**Container port（容器端口）**、**Protocol（协议）**；界面字段名为“容器端口”，对应 YAML 中的 `targetPort`（也称目标端口），而不是 `port`。多个端口时请为每个端口填写唯一名称。
6. 按需配置 **Labels**；如需维护 **Annotations**，请切换到 YAML 视图或创建后编辑 YAML，保存后查看服务详情中的集群内地址。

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

在上面的 YAML 中，`port` 是服务端口，`targetPort` 是容器端口（目标端口）。从 YAML 创建时可以直接添加 Headless（`clusterIP: None`）或 `externalTrafficPolicy: Cluster|Local` 等字段。

## 访问与编辑

- 同一命名空间内可通过 `http://<service-name>:<port>` 访问。
- 服务在列表中点击名称进入详情，可查看端口和选择器。
- 编辑服务时，端口修改后需要确认工作负载实际监听的端口和路由引用是否同步。

## 常见问题

### Q: 服务没有后端？

检查选择器标签是否与容器组标签匹配，以及容器组是否处于运行状态。

### Q: 修改端口后不生效？

确认服务端口（`port`）、容器端口（UI 中的“容器端口”，YAML 中的 `targetPort`）、容器组实际监听端口和路由后端端口一致。

### Q: 可以在集群外直接访问吗？

普通服务默认是 ClusterIP；需要外部访问时通过路由对外暴露，或按集群条件配置 NodePort/LoadBalancer。

## 相关文档

- [网络存储](/docs/developer/network-storage/)
- [路由](/docs/developer/network-storage/ingress/)
- [无状态应用](/docs/developer/workloads/deployments/)
