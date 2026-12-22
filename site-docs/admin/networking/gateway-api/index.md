---
title: "Gateway API 网关与路由"
description: "在 KDO 控制台中创建和管理 GatewayClass、Gateway、HTTPRoute 等 Gateway API 资源，包括 TLS、跨命名空间引用和后端 TLS 策略。"
sidebar_position: 2
doc_type: explanation
audience: [admin]
owner: docs-admin
last_reviewed: 2026-12-22
status: stable
---

Gateway API 是 Kubernetes 中用于描述集群入口流量的新一代资源模型。与 Ingress 相比，它把“由哪个控制器实现”“监听哪些端口和协议”“流量如何匹配和转发”拆分成不同资源，更适合多团队、多协议和跨命名空间场景。

KDO 控制台为 Gateway API 提供图形化创建、编辑和状态查看能力，同时保留 YAML 模式用于配置高级字段。

## 适用场景

- 需要把集群内的 HTTP、HTTPS、gRPC、TLS、TCP 或 UDP 服务暴露给集群外。
- 希望由平台团队统一维护 Gateway，业务团队只维护自己的路由。
- 需要按命名空间授权跨命名空间访问后端或证书。
- 需要灰度发布、请求头改写、重定向、镜像流量等进阶路由能力。

## 前置条件

使用前请确认集群已经具备以下条件：

1. 已安装 Gateway API CRD，并且版本包含 `v1`：

   ```bash
   kubectl get crd gateways.gateway.networking.k8s.io
   kubectl api-resources | grep gateway.networking.k8s.io
   ```

2. 已安装 Gateway API 控制器（例如 Envoy Gateway、Higress、Istio 等），并且控制器已经创建了可用的 GatewayClass：

   ```bash
   kubectl get gatewayclass
   ```

3. 至少有一个 GatewayClass 处于 `Accepted=True`。如果列表为空，需要先按所选控制器的安装文档创建 GatewayClass，不要凭空填写控制器名称。

> 控制台中的 **Gateway API** 菜单由 `GATEWAY_API` 功能开关控制。该开关基于 `gateway.networking.k8s.io/v1 GatewayClass` 自动启用；如果 CRD 未安装，菜单不会显示。

本文以 Gateway API `v1` 资源和 KDO 控制台当前实现为基础。不同控制器版本、不同 Gateway API 版本对协议、过滤器和状态条件的支持可能不同，请同时参考所使用控制器的文档。

## 和 Ingress 的关系

| 对比项 | Ingress | Gateway API |
|---|---|---|
| 资源粒度 | 入口规则通常集中在一个资源中 | GatewayClass、Gateway、Route 分层管理 |
| 协议支持 | 以 HTTP/HTTPS 为主 | HTTP、HTTPS、gRPC、TLS、TCP、UDP |
| 多团队协作 | 依赖注解和实现约定 | 通过 Gateway 与 Route 分离、ReferenceGrant 授权 |
| 扩展能力 | 主要依赖控制器注解 | 标准过滤器与控制器自定义策略 |
| 迁移 | 现有 Ingress 可继续使用 | 需要按业务逐步创建对应 Gateway 和 Route |

控制台当前不提供 Ingress 一键迁移向导。已有 Ingress 建议保留运行，按域名和路径逐步迁移到 Gateway API，验证通过后再切换 DNS。

## 资源模型

```mermaid
flowchart LR
    GC[GatewayClass 网关类] --> G[Gateway 网关]
    G --> L[监听器 Listener]
    L --> H[HTTPRoute]
    L --> GR[GRPCRoute]
    L --> T[TLSRoute]
    L --> TCP[TCPRoute]
    L --> UDP[UDPRoute]
    H --> S[Service]
    GR --> S
    T --> S
    TCP --> S
    UDP --> S
    RG[ReferenceGrant 引用授权] -. 跨命名空间授权 .-> G
    RG -.-> H
    RG -.-> S
    BTP[BackendTLSPolicy 后端 TLS 策略] -. 网关到后端 TLS .-> S
```

- **GatewayClass** 声明由哪个控制器实现网关能力，通常是集群级、由平台团队维护。
- **Gateway** 声明实际监听的地址、端口、协议和 TLS 证书。
- **Route** 声明主机名、匹配规则和后端 Service；不同 Route 对应不同协议。
- **ReferenceGrant** 放在目标命名空间中，用于允许其他命名空间的资源引用本命名空间的 Gateway、Service 或 Secret。
- **BackendTLSPolicy** 声明网关访问后端 Service 时如何校验 TLS。

## 核心概念详解

### 角色分工

Gateway API 把入口流量拆成四层职责：

| 角色 | 负责资源 | 典型维护者 |
|---|---|---|
| 基础设施 | GatewayClass | 平台团队 / 集群管理员 |
| 入口网关 | Gateway、监听器、TLS 证书 | 平台团队 / 网络团队 |
| 业务路由 | HTTPRoute、GRPCRoute、TLSRoute、TCPRoute、UDPRoute | 应用团队 |
| 跨命名空间授权 | ReferenceGrant | 目标命名空间所有者 / 安全团队 |

这种拆分的好处是：业务团队可以在自己的命名空间创建 Route，而不需要修改平台团队维护的 Gateway；平台团队则可以通过监听器和 `allowedRoutes` 控制哪些命名空间、哪些类型的 Route 可以挂载。

### GatewayClass

GatewayClass 是集群级资源，用来声明“由哪个控制器实现 Gateway”。它本身不产生监听端口，也不分配地址。

关键字段：

- `spec.controllerName`：控制器标识，必须与集群中安装的控制器一致。
- `spec.parametersRef`：可选，引用控制器自定义参数。
- `spec.description`：可选描述。
- `status.conditions`：最常见的是 `Accepted`。

一个集群可以有多个 GatewayClass，例如同时存在 Envoy Gateway、Istio、Higress 的实现。创建 Gateway 时必须选择一个 GatewayClass，之后不能直接修改 Gateway 的 `gatewayClassName`（需要重建 Gateway）。

### Gateway 与监听器

Gateway 是命名空间级资源，负责声明“从哪里、用什么协议接收流量”。

一个 Gateway 可以包含多个监听器。监听器之间通过 `name` 区分，Route 通过 `parentRefs[].sectionName` 选择具体监听器。

监听器的关键约束：

- `name` 在同一 Gateway 内必须唯一，建议使用 `http`、`https`、`grpc`、`tls` 这类稳定名称。
- `port` 与 `protocol` 组合必须被控制器支持。
- `hostname` 可选；为空表示匹配该监听器上的所有主机名。
- `HTTPS`/`TLS` 监听器需要 `tls` 配置。
- `allowedRoutes` 决定哪些命名空间、哪些类型的 Route 可以挂载。

同一个 Gateway 可以同时提供 HTTP 和 HTTPS：

```yaml
listeners:
  - name: http
    protocol: HTTP
    port: 80
  - name: https
    protocol: HTTPS
    port: 443
    hostname: demo.example.com
    tls:
      mode: Terminate
      certificateRefs:
        - kind: Secret
          name: demo-tls
```

### Route 如何挂载到 Gateway

Route 通过 `parentRefs` 声明父网关。一个 Route 可以挂载到多个 Gateway，也可以只挂载到某个监听器：

```yaml
parentRefs:
  - name: shared-gateway
    namespace: gateway-ns
    sectionName: https
    port: 443
```

挂载成功需要同时满足：

1. Route 所在命名空间被 Gateway 监听器的 `allowedRoutes.namespaces` 允许。
2. Route 类型被 `allowedRoutes.kinds` 允许（如果配置了）。
3. Route 的 `parentRefs` 名称、命名空间、监听器、端口与 Gateway 匹配。
4. 跨命名空间时，Gateway 所在命名空间存在正确的 ReferenceGrant。
5. Route 的协议与监听器协议兼容，例如 HTTPRoute 挂到 HTTP/HTTPS 监听器，TCPRoute 挂到 TCP 监听器。

挂载结果会写入 `status.parents[]`。每个父引用都有独立的条件，因此一个 Route 可能对某个 Gateway 是 `Accepted=True`，对另一个 Gateway 是 `Accepted=False`。

### 主机名与匹配优先级

HTTPRoute 的匹配优先级通常遵循：

1. 主机名精确匹配优先于通配符匹配，通配符优先于未指定主机名。
2. 路径 `Exact` 优先于 `PathPrefix`；同为前缀时，更长的前缀优先。
3. 方法、请求头数量、查询参数数量依次用于进一步区分。
4. 跨多个 Route 仍然并列时，规范按 Route 创建时间（更早优先）和 `{namespace}/{name}` 字母序决定，具体以控制器实现为准。

不同控制器在正则路径、请求头大小写、查询参数编码等细节上可能存在差异。跨控制器迁移时，建议用真实请求验证，而不要只依赖规范推断。

### TLS 终止与透传

| 模式 | 行为 | 证书位置 | 典型场景 |
|---|---|---|---|
| `Terminate` | 网关终止 TLS，解密后转发给后端 | Gateway 监听器的 `certificateRefs` | 常规 HTTPS 网站 |
| `Passthrough` | 网关按 SNI 转发加密流量，不解密 | 后端服务自行持有证书 | 需要端到端加密的 TLS 服务 |

`Terminate` 模式下，证书 Secret 必须是 `kubernetes.io/tls` 类型，并且包含 `tls.crt` 和 `tls.key`。证书的 SAN 必须覆盖监听器主机名，否则客户端会校验失败。

### 跨命名空间引用

Gateway API 默认不允许跨命名空间引用。需要跨命名空间时，在 **被引用资源所在命名空间** 创建 ReferenceGrant。

常见方向：

| 发起方 | 目标 | ReferenceGrant 所在命名空间 |
|---|---|---|
| HTTPRoute | Gateway | Gateway 所在命名空间 |
| HTTPRoute | Service | Service 所在命名空间 |
| Gateway | Secret | Secret 所在命名空间 |
| GRPCRoute / TLSRoute / TCPRoute / UDPRoute | Service | Service 所在命名空间 |

ReferenceGrant 的 `from` 描述发起方，`to` 描述目标。`from.namespace` 必须精确匹配 Route 或 Gateway 所在命名空间。

### 策略附件

BackendTLSPolicy 以及各控制器自定义策略通过 `targetRefs` 附加到目标资源。策略是否生效要看目标资源的 `status` 或策略自身的 `status.ancestors`。

策略通常遵循“同一目标、同一策略类型只有一条生效”的规则，但不同控制器的合并和冲突处理可能不同。生产环境变更前应确认控制器文档。

## 资源速查

| 资源 | 作用域 | 作用 | 控制台入口 |
|---|---|---|---|
| GatewayClass | 集群级 | 指定实现 Gateway API 的控制器 | Gateway API → 网关类 |
| Gateway | 命名空间级 | 定义监听器、端口、协议和 TLS | Gateway API → 网关 |
| HTTPRoute | 命名空间级 | HTTP/HTTPS 主机名、路径、过滤器和后端 | Gateway API → HTTP 路由 |
| GRPCRoute | 命名空间级 | gRPC 服务和方法级路由 | Gateway API → gRPC 路由 |
| TLSRoute | 命名空间级 | 基于 SNI 的 TLS 透传路由 | Gateway API → TLS 路由 |
| TCPRoute | 命名空间级 | TCP 四层转发 | Gateway API → TCP 路由 |
| UDPRoute | 命名空间级 | UDP 四层转发 | Gateway API → UDP 路由 |
| ReferenceGrant | 命名空间级 | 授权跨命名空间引用 | Gateway API → 引用授权 |
| BackendTLSPolicy | 命名空间级 | 配置网关到后端的 TLS 校验 | Gateway API → 后端 TLS 策略 |

## 进入 Gateway API 菜单

1. 确认当前为 **管理员视角**（在左上角视角选择中切换到“管理员”）。
2. 在左侧导航中找到 **Gateway API** 分组。该分组位于 **网络** 之后。
3. 根据要管理的资源选择 **网关**、**HTTP 路由**、**网关类** 等入口。
4. 使用页面顶部的命名空间选择器切换命名空间；GatewayClass 是集群级资源，不受命名空间限制。

如果看不到该分组，请先检查 Gateway API CRD 是否安装、`GATEWAY_API` 功能开关是否启用，以及当前账号是否具备对应资源的查看权限。

![Gateway 列表](imgs/gateways.webp)

*图：Gateway API → 网关 列表与“创建 网关”入口；示例环境当前命名空间暂无网关资源。*

## 图形化表单的通用操作

### 创建资源

1. 进入对应资源列表，点击 **创建**。
2. 在表单中填写必填字段（带 `*` 标记）。
3. 点击 **创建**。创建成功后会跳转到资源详情页。

表单会自动带入当前命名空间；名称在创建后不可修改。命名空间字段在创建时由入口决定，编辑时不可更改。

### 表单与 YAML 切换

- 页面顶部可以在 **表单** 和 **YAML** 之间切换。
- YAML 模式可以直接创建或修改资源，不必先改动表单。
- 在表单中修改后切换到 YAML，会生成对应的资源预览。
- 通过表单保存时，未在表单中建模的字段会尽量保留；高级字段建议在 YAML 模式中维护。

### 自动补全与快捷填充

控制台会尽量复用集群中已有的资源，减少手工输入：

- **命名空间**：输入时提示集群中的命名空间。
- **Gateway / Service / Secret / ConfigMap**：输入时提示当前命名空间中的资源名称，也允许直接输入自由文本。
- **GatewayClass**：创建 Gateway 时，如果集群只有一个 GatewayClass，会自动选中。
- **监听器与端口**：选择一个只有一个监听器的 Gateway 时，会自动填入监听器名称和端口；选择一个只有一个端口的 Service 时，会自动填入端口。
- **跨命名空间引用**：先填写目标命名空间，Gateway 或 Service 的候选列表会自动切换到该命名空间。

### 编辑与删除

- 在列表行尾的更多操作菜单中选择 **编辑**，会进入图形化表单；如需直接编辑 YAML，可在详情页切换到 YAML 页签。
- 删除同样在更多操作菜单中执行。删除 Gateway 前请确认没有 Route 仍引用它。

## 控制台操作详解

### 列表页

每个资源都有独立列表页，通常包含：

- 名称、命名空间、状态、创建时间等列。
- 名称搜索与列排序。
- 命名空间选择器；GatewayClass 为集群级资源，没有命名空间列。
- 行尾更多操作菜单：编辑、修改标签/注解、删除；YAML 可在详情页的 YAML 页签中编辑。
- 创建按钮；创建入口会带入当前命名空间。

列表中的状态来自资源 `status.conditions` 的聚合结果。聚合逻辑只用于快速筛选，具体原因仍需进入详情页或执行 `kubectl describe` 查看。

### 创建流程

1. 进入目标资源列表，点击 **创建**。
2. 表单按“基本信息 → 监听器/匹配/后端”的顺序组织。
3. 必填字段带 `*`；校验错误会在字段失焦或提交时显示。
4. 表单未通过校验时，提交按钮保持禁用。
5. 创建成功后跳转到详情页；失败时页面显示错误信息。

不同资源的校验规则：

| 资源 | 主要校验 |
|---|---|
| GatewayClass | 名称必填；集群内唯一 |
| Gateway | 名称、命名空间、GatewayClass 必填；至少一个监听器；监听器名称唯一；端口 1–65535；HTTPS/TLS 必须选择 TLS 模式；Terminate 至少一个证书 Secret；地址值必填 |
| HTTPRoute | 名称必填；至少一条规则；路径必须以 `/` 开头；后端名称和端口必填；权重 1–1000000；过滤器必填字段完整 |
| GRPCRoute | 名称必填；至少一条规则；每个 gRPC 匹配至少填写服务名或方法名；后端名称和端口必填 |
| TLSRoute | 名称、主机名必填；至少一条规则；后端名称和端口必填 |
| TCPRoute / UDPRoute | 名称必填；至少一条规则；后端名称和端口必填 |
| ReferenceGrant | 名称必填；至少一个 `from` 且组、类型、命名空间完整；至少一个 `to` 且类型必填 |
| BackendTLSPolicy | 名称、主机名必填；至少一个目标引用；自定义 CA 时至少一个 ConfigMap |

### 表单字段行为

- **名称与命名空间**：创建后不可修改。编辑时字段为只读，避免资源被意外重建。
- **下拉框**：只列出当前命名空间中的候选资源；如果原值不在列表中，会自动保留并显示原值。
- **自动补全**：输入框支持“选择候选”或“直接输入”，不会强制只能选已有资源。
- **跨命名空间**：先填写命名空间，候选项会自动切换；如果候选加载失败，会退化为手工输入。
- **自动填充**：只有一个 GatewayClass、一个监听器或一个 Service 端口时，表单会自动填入，减少重复操作。
- **高级字段**：表单只覆盖常用字段；未覆盖字段在 YAML 模式中保留和编辑。

### 表单与 YAML 的选择

| 场景 | 建议 |
|---|---|
| 常规 HTTP/HTTPS 发布 | 使用表单，字段含义清晰，校验完整 |
| 首次学习资源结构 | 使用表单创建，再切换到 YAML 查看生成结果 |
| 配置控制器自定义过滤器 | 使用 YAML |
| 批量复制或版本化管理 | 使用 YAML，并纳入 Git |
| 修改已有资源的高级字段 | 使用 YAML，避免表单保存时误改未建模字段 |

在表单和 YAML 之间切换时，控制台会尽量保留原始对象中的未知字段。但 YAML 中的语法错误会阻止切换或提交，需要先修正。

### 编辑与删除注意事项

- 编辑 Gateway 的监听器可能影响所有挂载到该监听器的 Route。建议先查看详情页的“关联的 HTTP 路由”。
- 删除 Gateway 不会自动删除 Route，但 Route 会失去父网关并变为未接受状态。
- 删除 Service 或 Secret 会导致相关 Route 的 `ResolvedRefs=False`。
- 删除 ReferenceGrant 会立即撤销跨命名空间访问。
- 删除操作不可撤销，生产环境建议先导出 YAML 备份。

### 权限要求

控制台操作最终仍然走 Kubernetes RBAC。常见权限：

| 操作 | 需要的资源权限 |
|---|---|
| 查看列表和详情 | `get`、`list`、`watch` |
| 创建 | `create` |
| 编辑 | `update`、`patch` |
| 删除 | `delete` |
| 查看跨命名空间引用 | 对目标命名空间的 ReferenceGrant、Service、Secret 具备读权限 |

如果只能看到部分命名空间，通常是账号的 RoleBinding 或项目权限范围受限，而不是控制台故障。

## 快速开始：发布第一个 HTTP 服务

下面以命名空间 `demo`、后端 Service `demo-service:80`、域名 `demo.example.com` 为例。

### 1. 确认 GatewayClass

```bash
kubectl get gatewayclass
```

如果已有 `Accepted=True` 的 GatewayClass，直接使用它的名称。下面假设名称为 `envoy-gateway`，实际请替换为集群中的名称。

### 2. 创建 Gateway

进入 **Gateway API → 网关**，点击 **创建**，填写：

| 字段 | 示例值 |
|---|---|
| 名称 | `shared-gateway` |
| 命名空间 | `demo` |
| 网关类 | `envoy-gateway` |
| 监听器名称 | `http` |
| 协议 | `HTTP` |
| 端口 | `80` |
| 允许的路由 | `同命名空间` |

点击 **创建**。对应的 YAML 如下：

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: shared-gateway
  namespace: demo
spec:
  gatewayClassName: envoy-gateway
  listeners:
    - name: http
      protocol: HTTP
      port: 80
      allowedRoutes:
        namespaces:
          from: Same
```

### 3. 创建 HTTPRoute

进入 **Gateway API → HTTP 路由**，点击 **创建**，填写：

| 字段 | 示例值 |
|---|---|
| 名称 | `demo-route` |
| 命名空间 | `demo` |
| 主机名 | `demo.example.com` |
| 父引用 → Gateway | `shared-gateway` |
| 父引用 → 监听器 | `http` |
| 路径类型 | `PathPrefix` |
| 路径 | `/` |
| 后端 Service | `demo-service` |
| 后端端口 | `80` |

点击 **创建**。对应的 YAML 如下：

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: demo-route
  namespace: demo
spec:
  parentRefs:
    - name: shared-gateway
      sectionName: http
  hostnames:
    - demo.example.com
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: demo-service
          port: 80
```

### 4. 验证

```bash
kubectl get gateway,httproute -n demo
kubectl describe gateway shared-gateway -n demo
kubectl describe httproute demo-route -n demo
```

查看 Gateway 分配到的地址：

```bash
kubectl get gateway shared-gateway -n demo \
  -o jsonpath='{.status.addresses[0].value}{"\n"}'
```

使用 Host 头访问：

```bash
curl -H 'Host: demo.example.com' http://<ADDRESS>/
```

如果使用 HTTPS：

```bash
curl -k --resolve demo.example.com:443:<ADDRESS> https://demo.example.com/
```

确认 DNS 已把 `demo.example.com` 指向 Gateway 地址后，就可以通过域名访问。

## 网关类 GatewayClass

网关类用于声明由哪个控制器实现 Gateway。通常由平台团队在安装控制器时创建，业务团队只负责选择。

| 字段 | 说明 |
|---|---|
| 名称 | 集群内唯一，创建后不可修改 |
| 控制器名称 | 控制器的标识，必须与已安装控制器一致 |
| 描述 | 可选，用于说明用途 |

控制台为常见控制器提供输入建议：

- `gateway.envoyproxy.io/gatewayclass-controller`（Envoy Gateway）
- `istio.io/gateway-controller`（Istio）
- `higress.io/gateway-controller`（Higress）

这些只是建议值，实际以控制器安装文档为准。创建后查看状态：

```bash
kubectl get gatewayclass <name> -o yaml
```

`status.conditions` 中 `Accepted=True` 表示控制器已接管该网关类。如果长期不是 `Accepted`，优先检查控制器是否运行、`controllerName` 是否拼写正确。

## 网关 Gateway

Gateway 定义实际监听的地址、端口、协议和 TLS。一个 Gateway 可以包含多个监听器，供不同 Route 使用。

| 字段 | 说明 |
|---|---|
| 名称 | 命名空间内唯一，创建后不可修改 |
| 命名空间 | Gateway 所在命名空间 |
| 网关类 | 选择一个已存在的 GatewayClass |
| 监听器 | 至少一个；定义端口、协议和 TLS |
| 地址 | 可选；向控制器请求特定 IP 或主机名 |

### 监听器

| 字段 | 说明 |
|---|---|
| 名称 | 同一 Gateway 内唯一；Route 通过 `sectionName` 引用 |
| 主机名 | 可选；例如 `www.example.com` 或 `*.example.com` |
| 端口 | 1–65535 |
| 协议 | `HTTP`、`HTTPS`、`TLS`、`TCP`、`UDP` |
| TLS 模式 | 仅 `HTTPS`/`TLS` 需要；`Terminate` 终止 TLS，`Passthrough` 透传 |
| 证书 Secret | `Terminate` 模式至少一个；必须是 `kubernetes.io/tls` 类型 |
| 允许的路由 | `同命名空间`、`所有命名空间` 或 `选定命名空间` |
| 命名空间选择器 | 选择“选定命名空间”时填写，格式为 `key=value`，多个用逗号分隔 |

TLS 注意事项：

- 证书 Secret 默认必须与 Gateway 在同一命名空间。
- 如果证书 Secret 在其他命名空间，需要在 Secret 所在命名空间创建 ReferenceGrant，授权 Gateway 引用 Secret。
- `Passthrough` 模式不需要证书，由后端自行完成 TLS。
- 使用 `HTTPS` 时，监听器主机名应与证书覆盖的域名匹配，否则客户端可能校验失败。

HTTPS 监听器示例：

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: shared-gateway
  namespace: demo
spec:
  gatewayClassName: envoy-gateway
  listeners:
    - name: https
      hostname: demo.example.com
      protocol: HTTPS
      port: 443
      tls:
        mode: Terminate
        certificateRefs:
          - kind: Secret
            name: demo-tls
      allowedRoutes:
        namespaces:
          from: Same
```

### 地址

地址字段用于向控制器请求特定地址：

- 类型 `IPAddress`：请求一个 IP。
- 类型 `Hostname`：请求一个主机名。

是否支持以及最终分配结果由控制器和底层负载均衡实现决定。创建后以 `status.addresses` 为准。

### 仅 YAML 可配置的高级字段

以下字段没有图形化输入，可在 YAML 模式中配置：

- `spec.infrastructure`：副本、调度、标签等基础设施设置。
- `spec.parametersRef`：控制器自定义参数。
- `tls.options`：实现相关的 TLS 选项。
- `allowedRoutes.kinds`：限制允许挂载的 Route 类型。

## HTTP 路由 HTTPRoute

HTTPRoute 把主机名、路径、请求头、查询参数等匹配条件关联到后端 Service。

| 字段 | 说明 |
|---|---|
| 名称 | 命名空间内唯一 |
| 命名空间 | Route 所在命名空间 |
| 主机名 | 可多个，逗号或换行分隔；留空表示匹配所有主机名 |
| 父引用 | 指定要挂载的 Gateway、命名空间和监听器 |
| 规则 | 匹配条件、过滤器、后端和时间设置 |

### 父引用

| 字段 | 说明 |
|---|---|
| Gateway | 目标网关名称；跨命名空间时先填写命名空间 |
| 命名空间 | 留空表示与 HTTPRoute 同命名空间 |
| 监听器 | 对应 Gateway 监听器的 `sectionName`；留空表示所有监听器 |
| 端口 | 可选；用于进一步限定监听器 |

跨命名空间挂载时，需要在 **Gateway 所在命名空间** 创建 ReferenceGrant，允许该 HTTPRoute 引用 Gateway。

父引用默认按 Gateway 处理。如果引用 Service 等其他类型（例如 Mesh 场景），表单会以手工输入方式保留原值；建议在 YAML 模式维护完整的 `group`/`kind`。

### 匹配规则

一条规则可以包含多个匹配条件；同一规则内的多个 match 之间是“或”的关系。

| 字段 | 说明 |
|---|---|
| 路径类型 | `PathPrefix`、`Exact`、`RegularExpression` |
| 路径 | 必须以 `/` 开头；留空表示匹配任意路径 |
| 方法 | 可选；GET、POST、PUT、DELETE、PATCH、HEAD、OPTIONS、CONNECT、TRACE |
| 请求头 | 名称、值、匹配类型（精确或正则） |
| 查询参数 | 名称、值、匹配类型（精确或正则） |

### 过滤器

| 过滤器 | 作用 |
|---|---|
| RequestHeaderModifier | 在转发到后端前设置、添加或删除请求头 |
| ResponseHeaderModifier | 在返回客户端前设置、添加或删除响应头 |
| RequestRedirect | 返回重定向；可改 scheme、hostname、port、状态码和路径 |
| URLRewrite | 改写转发给后端的 hostname 或路径 |
| RequestMirror | 把请求副本镜像到另一个后端 |
| ExtensionRef | 引用控制器提供的扩展过滤器 |

HTTP 到 HTTPS 重定向示例：

```yaml
rules:
  - matches:
      - path:
          type: PathPrefix
          value: /
    filters:
      - type: RequestRedirect
        requestRedirect:
          scheme: https
          statusCode: 301
```

### 后端与权重

| 字段 | 说明 |
|---|---|
| Service | 后端 Service 名称 |
| 端口 | Service 暴露的端口 |
| 权重 | 可选，默认 1；用于按比例分流 |
| 命名空间 | 留空表示与 HTTPRoute 同命名空间 |

多个后端按权重分流，权重总和通常按 100 计算：

```yaml
backendRefs:
  - name: demo-v1
    port: 80
    weight: 90
  - name: demo-v2
    port: 80
    weight: 10
```

跨命名空间引用 Service 时，需要在 **Service 所在命名空间** 创建 ReferenceGrant。

### 超时

| 字段 | 说明 |
|---|---|
| 请求超时 | 整个请求的超时时间，例如 `30s`、`1m` |
| 后端请求超时 | 网关等待后端响应的时间 |

留空表示使用控制器默认值。

### 仅 YAML 可配置的高级字段

- 控制器自定义过滤器。
- 未在表单中列出的扩展匹配字段。
- 部分实现相关的注解或策略。

## 其他路由类型

### gRPC 路由 GRPCRoute

用于 gRPC 流量，可按服务和方法匹配。

| 字段 | 说明 |
|---|---|
| 主机名 | 可选 |
| 父引用 | Gateway、命名空间、监听器 |
| 匹配 | 服务名、方法名，精确匹配 |
| 后端 | Service、端口、权重、命名空间 |

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GRPCRoute
metadata:
  name: greeter-route
  namespace: demo
spec:
  parentRefs:
    - name: shared-gateway
      sectionName: grpc
  rules:
    - matches:
        - method:
            type: Exact
            service: helloworld.Greeter
            method: SayHello
      backendRefs:
        - name: greeter-service
          port: 50051
```

表单不覆盖 gRPC 匹配的请求头等高级字段；这些字段在 YAML 模式中维护。

### TLS 路由 TLSRoute

用于基于 SNI 的 TLS 透传。

| 字段 | 说明 |
|---|---|
| 主机名 | 必填；用于 SNI 匹配 |
| 父引用 | 必须是支持 TLS 的监听器 |
| 后端 | Service、端口、权重、命名空间 |

TLSRoute 通常配合 Gateway 的 `TLS`/`Passthrough` 监听器使用，证书由后端服务自行处理。

### TCP / UDP 路由

| 资源 | 说明 |
|---|---|
| TCPRoute | 四层 TCP 转发；不配置主机名 |
| UDPRoute | 四层 UDP 转发；不配置主机名 |

两者都通过父引用选择支持 `TCP` 或 `UDP` 的监听器，并配置后端 Service。TCP/UDP 还支持“使用默认网关”选项，具体语义由控制器决定。

## 引用授权 ReferenceGrant

ReferenceGrant 用于允许一个命名空间中的资源引用另一个命名空间中的资源。它必须创建在 **被引用资源所在的命名空间**。

| 部分 | 说明 |
|---|---|
| `from` | 发起引用的资源：API 组、类型、命名空间 |
| `to` | 被引用的资源：API 组、类型、可选名称 |

### 允许跨命名空间访问 Service

在 `backend-ns` 中创建：

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: ReferenceGrant
metadata:
  name: allow-demo-backend
  namespace: backend-ns
spec:
  from:
    - group: gateway.networking.k8s.io
      kind: HTTPRoute
      namespace: demo
  to:
    - group: ""
      kind: Service
      name: demo-service
```

### 允许跨命名空间使用证书 Secret

在 Secret 所在命名空间创建：

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: ReferenceGrant
metadata:
  name: allow-demo-cert
  namespace: cert-ns
spec:
  from:
    - group: gateway.networking.k8s.io
      kind: Gateway
      namespace: demo
  to:
    - group: ""
      kind: Secret
      name: demo-tls
```

填写时注意：

- `from.group` 对 Gateway、HTTPRoute 等 Gateway API 资源通常是 `gateway.networking.k8s.io`。
- `to.group` 对 Service、Secret、ConfigMap 是核心组，填写为空字符串。
- `namespace` 必须精确匹配发起引用的命名空间。
- 建议尽量填写 `to.name`，只授权必要的资源，避免整个命名空间被引用。

## 后端 TLS 策略 BackendTLSPolicy

BackendTLSPolicy 用于配置 **网关到后端 Service** 的 TLS 校验；它不控制客户端到网关的 TLS。

| 字段 | 说明 |
|---|---|
| 目标引用 | 选择 Service 或 Gateway，并填写名称 |
| 主机名 | 必填；后端证书需要匹配的主机名 |
| CA 来源 | 系统信任的 CA，或自定义 ConfigMap |
| CA 证书 | 选择自定义 CA 时，填写包含 `ca.crt` 的 ConfigMap 名称 |

使用系统 CA：

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: BackendTLSPolicy
metadata:
  name: backend-tls
  namespace: demo
spec:
  targetRefs:
    - group: ""
      kind: Service
      name: demo-service
  validation:
    hostname: backend.internal
    wellKnownCACertificates: System
```

使用自定义 CA：

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: BackendTLSPolicy
metadata:
  name: backend-tls
  namespace: demo
spec:
  targetRefs:
    - group: ""
      kind: Service
      name: demo-service
  validation:
    hostname: backend.internal
    caCertificateRefs:
      - group: ""
        kind: ConfigMap
        name: backend-ca
```

自定义 CA ConfigMap 需要包含 `ca.crt` 键。`subjectAltNames`、`options` 等高级字段在 YAML 模式中维护。

## 典型场景实战

### 场景一：同一域名下配置多条路径

目标：`demo.example.com` 的 `/api` 转发到 `api-service:8080`，其他路径转发到 `web-service:80`。

1. 创建 Gateway，监听 HTTP 80。
2. 创建 HTTPRoute，主机名填写 `demo.example.com`。
3. 添加两条规则：
   - 路径类型 `PathPrefix`，路径 `/api`，后端 `api-service:8080`。
   - 路径类型 `PathPrefix`，路径 `/`，后端 `web-service:80`。
4. 保存后用 `curl -H 'Host: demo.example.com' http://<ADDRESS>/api` 验证。

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: demo-paths
  namespace: demo
spec:
  parentRefs:
    - name: shared-gateway
      sectionName: http
  hostnames:
    - demo.example.com
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /api
      backendRefs:
        - name: api-service
          port: 8080
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: web-service
          port: 80
```

注意：路径匹配优先级由具体程度决定，不依赖规则书写顺序；这里按业务可读性排列。

### 场景二：HTTPS 终止并强制跳转

目标：`https://demo.example.com` 使用网关证书，`http://demo.example.com` 自动跳转到 HTTPS。

1. 在 Gateway 中增加两个监听器：`http`（80）和 `https`（443，Terminate）。
2. 为 `https` 选择证书 Secret。
3. 创建业务 HTTPRoute，父引用选择 `https` 监听器。
4. 再创建一个重定向 HTTPRoute，父引用选择 `http` 监听器，添加 `RequestRedirect` 过滤器。

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: shared-gateway
  namespace: demo
spec:
  gatewayClassName: envoy-gateway
  listeners:
    - name: http
      protocol: HTTP
      port: 80
    - name: https
      protocol: HTTPS
      port: 443
      hostname: demo.example.com
      tls:
        mode: Terminate
        certificateRefs:
          - kind: Secret
            name: demo-tls
```

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: demo-redirect
  namespace: demo
spec:
  parentRefs:
    - name: shared-gateway
      sectionName: http
  hostnames:
    - demo.example.com
  rules:
    - filters:
        - type: RequestRedirect
          requestRedirect:
            scheme: https
            statusCode: 301
```

业务路由仍需单独创建，并挂载到 `https` 监听器。重定向路由只负责返回 301，不需要后端。

### 场景三：按请求头灰度

目标：带 `x-canary: true` 的请求进入新版本，其余流量按 90/10 分流。

```yaml
rules:
  - matches:
      - headers:
          - name: x-canary
            type: Exact
            value: "true"
    backendRefs:
      - name: demo-v2
        port: 80
  - backendRefs:
      - name: demo-v1
        port: 80
        weight: 90
      - name: demo-v2
        port: 80
        weight: 10
```

验证：

```bash
curl -H 'Host: demo.example.com' -H 'x-canary: true' http://<ADDRESS>/
curl -H 'Host: demo.example.com' http://<ADDRESS>/
```

如果控制器不支持请求头匹配，Route 可能显示 `Accepted=False`，需要查看控制器文档。

### 场景四：路径重写

目标：客户端访问 `/old/`，后端收到 `/new/`。

```yaml
rules:
  - matches:
      - path:
          type: PathPrefix
          value: /old
    filters:
      - type: URLRewrite
        urlRewrite:
          path:
            type: ReplacePrefixMatch
            replacePrefixMatch: /new
    backendRefs:
      - name: legacy-service
        port: 80
```

`ReplaceFullPath` 会替换整个路径，`ReplacePrefixMatch` 只替换匹配到的前缀。选择后路径值必填。

### 场景五：gRPC 服务

目标：把 `helloworld.Greeter/SayHello` 转发到 gRPC 后端。

1. Gateway 增加 gRPC 使用的监听器（HTTP 或 HTTPS，取决于控制器）。
2. 创建 GRPCRoute，父引用选择该监听器。
3. 添加方法匹配：服务 `helloworld.Greeter`，方法 `SayHello`。
4. 后端 Service 端口填写 gRPC 端口，例如 `50051`。

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GRPCRoute
metadata:
  name: greeter-route
  namespace: demo
spec:
  parentRefs:
    - name: shared-gateway
      sectionName: grpc
  rules:
    - matches:
        - method:
            type: Exact
            service: helloworld.Greeter
            method: SayHello
      backendRefs:
        - name: greeter-service
          port: 50051
```

控制器需要支持 gRPC（通常基于 HTTP/2）。如果使用 TLS，客户端需要使用对应证书和 SNI。

### 场景六：TLS 透传

目标：`tls.example.com` 的 TLS 流量不在网关解密，直接转发给后端。

1. Gateway 增加 `TLS` 监听器，端口 443，TLS 模式选择 `Passthrough`。
2. 创建 TLSRoute，主机名填写 `tls.example.com`。
3. 后端 Service 指向自行持有证书的服务。

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: tls-gateway
  namespace: demo
spec:
  gatewayClassName: envoy-gateway
  listeners:
    - name: tls
      protocol: TLS
      port: 443
      hostname: tls.example.com
      tls:
        mode: Passthrough
```

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: TLSRoute
metadata:
  name: tls-route
  namespace: demo
spec:
  parentRefs:
    - name: tls-gateway
      sectionName: tls
  hostnames:
    - tls.example.com
  rules:
    - backendRefs:
        - name: secure-service
          port: 443
```

TLSRoute 的主机名用于 SNI 匹配，必须与客户端请求的 SNI 一致。

### 场景七：TCP 与 UDP 转发

TCP 示例：

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: tcp-gateway
  namespace: demo
spec:
  gatewayClassName: envoy-gateway
  listeners:
    - name: tcp
      protocol: TCP
      port: 9000
---
apiVersion: gateway.networking.k8s.io/v1
kind: TCPRoute
metadata:
  name: tcp-route
  namespace: demo
spec:
  parentRefs:
    - name: tcp-gateway
      sectionName: tcp
  rules:
    - backendRefs:
        - name: tcp-service
          port: 9000
```

UDP 只需把监听器协议改为 `UDP`，并创建 `UDPRoute`。TCP/UDP 没有主机名和路径匹配，所有到达监听器的流量都会转发到后端。

### 场景八：跨命名空间访问后端

目标：`demo` 命名空间的 HTTPRoute 访问 `backend-ns` 命名空间的 `demo-service`。

1. 在 HTTPRoute 的后端引用中把命名空间填写为 `backend-ns`。
2. 在 `backend-ns` 创建 ReferenceGrant，允许 `demo` 的 HTTPRoute 引用该 Service。
3. 确认 HTTPRoute 的 `ResolvedRefs=True`。

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: ReferenceGrant
metadata:
  name: allow-demo-route
  namespace: backend-ns
spec:
  from:
    - group: gateway.networking.k8s.io
      kind: HTTPRoute
      namespace: demo
  to:
    - group: ""
      kind: Service
      name: demo-service
```

如果只填写了命名空间但没有 ReferenceGrant，Route 通常会显示 `ResolvedRefs=False`，访问返回 500/503。

### 场景九：跨命名空间使用证书

目标：`demo` 命名空间的 Gateway 使用 `cert-ns` 中的证书 Secret。

1. Gateway 监听器的证书 Secret 命名空间填写 `cert-ns`。
2. 在 `cert-ns` 创建 ReferenceGrant，允许 `demo` 的 Gateway 引用该 Secret。
3. 确认 Gateway 状态为 `Accepted=True` 且证书加载成功。

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: ReferenceGrant
metadata:
  name: allow-demo-gateway-cert
  namespace: cert-ns
spec:
  from:
    - group: gateway.networking.k8s.io
      kind: Gateway
      namespace: demo
  to:
    - group: ""
      kind: Secret
      name: demo-tls
```

### 场景十：网关到后端使用自定义 CA

目标：网关访问 `demo-service` 时校验后端证书，CA 来自 ConfigMap。

1. 在 `demo` 创建包含 `ca.crt` 的 ConfigMap。
2. 创建 BackendTLSPolicy，目标选择 `demo-service`。
3. CA 来源选择“自定义”，填写 ConfigMap 名称。
4. `hostname` 填写后端证书覆盖的域名。

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: backend-ca
  namespace: demo
data:
  ca.crt: |
    -----BEGIN CERTIFICATE-----
    ...
    -----END CERTIFICATE-----
---
apiVersion: gateway.networking.k8s.io/v1
kind: BackendTLSPolicy
metadata:
  name: backend-tls
  namespace: demo
spec:
  targetRefs:
    - group: ""
      kind: Service
      name: demo-service
  validation:
    hostname: backend.internal
    caCertificateRefs:
      - group: ""
        kind: ConfigMap
        name: backend-ca
```

如果后端证书的 SAN 不包含 `backend.internal`，TLS 校验会失败，访问返回 502/503。

## 字段与 YAML 对照

### GatewayClass

| 控制台字段 | YAML 路径 | 说明 |
|---|---|---|
| 名称 | `metadata.name` | 集群内唯一 |
| 控制器名称 | `spec.controllerName` | 必须与控制器一致 |
| 描述 | `spec.description` | 可选 |

### Gateway

| 控制台字段 | YAML 路径 | 说明 |
|---|---|---|
| 名称 | `metadata.name` | 命名空间内唯一 |
| 命名空间 | `metadata.namespace` | 创建后不可修改 |
| 网关类 | `spec.gatewayClassName` | 引用 GatewayClass |
| 监听器名称 | `spec.listeners[].name` | 同一 Gateway 内唯一 |
| 主机名 | `spec.listeners[].hostname` | 可选 |
| 端口 | `spec.listeners[].port` | 1–65535 |
| 协议 | `spec.listeners[].protocol` | HTTP/HTTPS/TLS/TCP/UDP |
| TLS 模式 | `spec.listeners[].tls.mode` | Terminate/Passthrough |
| 证书 Secret | `spec.listeners[].tls.certificateRefs[]` | 可多个 |
| 允许的路由 | `spec.listeners[].allowedRoutes.namespaces.from` | Same/All/Selector |
| 命名空间选择器 | `spec.listeners[].allowedRoutes.namespaces.selector.matchLabels` | 标签选择 |
| 地址类型 | `spec.addresses[].type` | IPAddress/Hostname |
| 地址值 | `spec.addresses[].value` | 请求的地址 |

### HTTPRoute

| 控制台字段 | YAML 路径 | 说明 |
|---|---|---|
| 名称 | `metadata.name` | 命名空间内唯一 |
| 主机名 | `spec.hostnames[]` | 可多个 |
| 父引用 Gateway | `spec.parentRefs[].name` | 目标网关 |
| 父引用命名空间 | `spec.parentRefs[].namespace` | 留空为同命名空间 |
| 父引用监听器 | `spec.parentRefs[].sectionName` | 对应监听器名称 |
| 父引用端口 | `spec.parentRefs[].port` | 可选 |
| 路径类型 | `spec.rules[].matches[].path.type` | Exact/PathPrefix/RegularExpression |
| 路径 | `spec.rules[].matches[].path.value` | 以 `/` 开头 |
| 方法 | `spec.rules[].matches[].method` | HTTP 方法 |
| 请求头 | `spec.rules[].matches[].headers[]` | name/type/value |
| 查询参数 | `spec.rules[].matches[].queryParams[]` | name/type/value |
| 过滤器 | `spec.rules[].filters[]` | 见过滤器表 |
| 后端名称 | `spec.rules[].backendRefs[].name` | Service 名称 |
| 后端端口 | `spec.rules[].backendRefs[].port` | Service 端口 |
| 后端权重 | `spec.rules[].backendRefs[].weight` | 默认 1 |
| 后端命名空间 | `spec.rules[].backendRefs[].namespace` | 留空为同命名空间 |
| 请求超时 | `spec.rules[].timeouts.request` | 例如 30s |
| 后端请求超时 | `spec.rules[].timeouts.backendRequest` | 例如 30s |

### 其他 Route

| 资源 | 主要字段 |
|---|---|
| GRPCRoute | `hostnames`、`parentRefs`、`rules[].matches[].method`、`rules[].backendRefs` |
| TLSRoute | `hostnames`（必填）、`parentRefs`、`rules[].backendRefs` |
| TCPRoute | `parentRefs`、`rules[].backendRefs`；部分版本/控制器支持 `useDefaultGateways` |
| UDPRoute | `parentRefs`、`rules[].backendRefs`；部分版本/控制器支持 `useDefaultGateways` |

### ReferenceGrant

| 控制台字段 | YAML 路径 | 说明 |
|---|---|---|
| 名称 | `metadata.name` | 命名空间内唯一 |
| 来源组 | `spec.from[].group` | 通常是 gateway.networking.k8s.io |
| 来源类型 | `spec.from[].kind` | Gateway/HTTPRoute 等 |
| 来源命名空间 | `spec.from[].namespace` | 发起方命名空间 |
| 目标组 | `spec.to[].group` | 核心资源为空字符串 |
| 目标类型 | `spec.to[].kind` | Service/Secret/ConfigMap |
| 目标名称 | `spec.to[].name` | 可选，建议填写 |

### BackendTLSPolicy

| 控制台字段 | YAML 路径 | 说明 |
|---|---|---|
| 目标类型 | `spec.targetRefs[].kind` | Service/Gateway |
| 目标名称 | `spec.targetRefs[].name` | 目标资源名称 |
| 目标组 | `spec.targetRefs[].group` | Service 为核心组 |
| 主机名 | `spec.validation.hostname` | 后端证书域名，必填 |
| CA 来源 | `spec.validation.wellKnownCACertificates` | System 或自定义 |
| CA ConfigMap | `spec.validation.caCertificateRefs[]` | 自定义 CA |

## 权限与多团队协作

### 推荐分工

| 团队 | 资源 | 权限建议 |
|---|---|---|
| 平台团队 | GatewayClass、Gateway | 集群级 GatewayClass 只读；命名空间内 Gateway 读写 |
| 网络/安全团队 | ReferenceGrant | 审批并创建跨命名空间授权 |
| 应用团队 | HTTPRoute、GRPCRoute 等 | 仅限本命名空间的 Route 读写 |
| 应用团队 | Service | 本命名空间读写 |

### 应用团队的最小 Role 示例

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: gateway-route-editor
  namespace: demo
rules:
  - apiGroups: ["gateway.networking.k8s.io"]
    resources: ["httproutes", "grpcroutes", "tlsroutes", "tcproutes", "udproutes"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
  - apiGroups: [""]
    resources: ["services"]
    verbs: ["get", "list", "watch"]
```

通过 RoleBinding 把该 Role 绑定到应用团队的用户或组。需要跨命名空间访问时，不要直接给应用团队开放目标命名空间写权限，而是由目标命名空间所有者创建精确的 ReferenceGrant。

### 通过 allowedRoutes 控制挂载范围

平台团队可以用监听器的 `allowedRoutes` 限制哪些命名空间可以挂载：

```yaml
allowedRoutes:
  namespaces:
    from: Selector
    selector:
      matchLabels:
        gateway-access: "true"
```

然后给允许的命名空间打标签：

```bash
kubectl label namespace demo gateway-access=true
```

这种方式比 `from: All` 更安全，适合多租户集群。

## 控制器差异与策略

Gateway API 是标准 API，但不同控制器对协议、过滤器、状态条件和策略的支持不同。

| 控制器 | 典型 controllerName | 常见扩展 |
|---|---|---|
| Envoy Gateway | `gateway.envoyproxy.io/gatewayclass-controller` | ClientTrafficPolicy、BackendTrafficPolicy、SecurityPolicy、EnvoyProxy |
| Istio | `istio.io/gateway-controller` | Istio 授权、流量管理和安全策略 |
| Higress | `higress.io/gateway-controller` | Higress 插件与策略 |

使用前请确认：

1. 控制器版本支持的 Gateway API 版本。
2. 控制器是否支持所需的监听器协议（gRPC、TLS、TCP、UDP）。
3. 控制器是否支持所需的过滤器（重定向、重写、镜像、扩展）。
4. 控制器自定义策略应通过哪个 CRD 配置。

控制台目前为 Gateway API 标准资源提供表单；Envoy Gateway 等控制器专属策略仍通过通用 CRD 或 YAML 管理。

## 从 Ingress 迁移

### 字段映射

| Ingress | Gateway API | 说明 |
|---|---|---|
| `spec.ingressClassName` | Gateway 的 `gatewayClassName` | 需要先确认对应 GatewayClass |
| `spec.rules[].host` | HTTPRoute 的 `hostnames` | 一个主机名建议一个 HTTPRoute |
| `spec.rules[].http.paths[].path` | `matches[].path.value` | 路径语义可能不同 |
| `pathType: Exact` | `path.type: Exact` | 精确匹配 |
| `pathType: Prefix` | `path.type: PathPrefix` | 前缀匹配 |
| `pathType: ImplementationSpecific` | 控制器相关 | 可能需要正则或自定义策略 |
| `backend.service.name` | `backendRefs[].name` | 后端 Service |
| `backend.service.port` | `backendRefs[].port` | 数字端口 |
| `spec.tls[].secretName` | Gateway 监听器 `tls.certificateRefs` | 证书挂在 Gateway 上 |

### 常见注解的处理

| Ingress 注解 | 迁移建议 |
|---|---|
| `ssl-redirect` | 使用 HTTPRoute `RequestRedirect` 或控制器策略 |
| `rewrite-target` | 使用 HTTPRoute `URLRewrite` |
| `proxy-read-timeout` / `proxy-connect-timeout` | 使用 HTTPRoute `timeouts`，语义需验证 |
| `proxy-body-size` | 通常需要控制器策略，HTTPRoute 无对应字段 |
| `whitelist-source-range` | 使用控制器安全策略或授权策略 |
| `auth-url` / `auth-signin` | 使用控制器外部认证策略 |
| `backend-protocol: HTTPS` | 使用 BackendTLSPolicy |
| `ssl-passthrough` | 使用 TLSRoute 与 TLS Passthrough 监听器 |
| `affinity` / `session-cookie` | 使用控制器负载均衡策略 |
| `canary-*` | 使用 HTTPRoute 权重或请求头匹配 |

### 迁移步骤

1. **盘点**：导出所有 Ingress，记录域名、路径、后端、TLS Secret 和注解。
2. **确认能力**：确认目标 GatewayClass 支持所需协议、过滤器和注解对应策略。
3. **创建 Gateway**：按域名和 TLS 需求创建共享 Gateway；先不要切换 DNS。
4. **创建 Route**：按主机名创建 HTTPRoute，逐条复制路径和后端。
5. **并行验证**：通过 Host 头或临时 DNS 访问 Gateway 地址，对比 Ingress 行为。
6. **灰度切流**：先切少量域名或权重，观察错误率、延迟和后端日志。
7. **正式切换**：确认无误后修改 DNS 指向 Gateway 地址。
8. **保留回滚**：至少保留一个发布周期的 Ingress 和旧 DNS 记录。

### 迁移注意事项

- Ingress 的路径重写、正则、认证、限流等能力通常依赖控制器注解，不能保证 1:1 迁移。
- 多个 Ingress 共享同一证书时，迁移后可以复用同一个 Secret。
- 如果 Ingress 使用 `ssl-passthrough`，应评估 TLSRoute，而不是 HTTPS Terminate。
- 后端使用 HTTPS 时，迁移后需要 BackendTLSPolicy 或控制器对应配置。
- 不要直接删除 Ingress；先并行运行并验证，再按域名逐步下线。

## 状态与验证

### 关键状态条件

| 资源 | 条件 | 含义 |
|---|---|---|
| GatewayClass | `Accepted` | 控制器是否接受该网关类 |
| Gateway | `Accepted` | 配置是否被控制器接受 |
| Gateway | `Programmed` | 数据面是否已完成配置 |
| Route | `Accepted` | Route 是否被父网关接受 |
| Route | `ResolvedRefs` | 引用的 Service、Secret 等是否解析成功 |
| BackendTLSPolicy | `Accepted` | 策略是否被目标资源接受 |

### 常用命令

```bash
kubectl get gatewayclass
kubectl get gateway,httproute,grpcroute,tlsroute,tcproute,udproute -A
kubectl get referencegrant,backendtlspolicy -A
kubectl describe gateway <name> -n <namespace>
kubectl describe httproute <name> -n <namespace>
```

查看 Route 的父网关状态：

```bash
kubectl get httproute <name> -n <namespace> -o yaml
```

重点查看 `status.parents[].conditions` 中的 `Accepted` 和 `ResolvedRefs`。

### 访问验证

```bash
# 获取网关地址
kubectl get gateway <name> -n <namespace> \
  -o jsonpath='{.status.addresses[0].value}{"\n"}'

# HTTP
curl -H 'Host: demo.example.com' http://<ADDRESS>/

# HTTPS
curl -k --resolve demo.example.com:443:<ADDRESS> https://demo.example.com/
```

如果返回 404，优先检查主机名、路径和父引用；如果返回 503，优先检查后端 Service、端口、Endpoints 和 ReferenceGrant。

## 故障排查

| 现象 | 可能原因 | 检查命令 | 处理方式 |
|---|---|---|---|
| 左侧没有 Gateway API 菜单 | CRD 未安装、功能开关未启用或没有权限 | `kubectl get crd gateways.gateway.networking.k8s.io` | 安装 CRD/控制器，确认 `GATEWAY_API` 开关和 RBAC |
| 创建 Gateway 时网关类列表为空 | 没有 GatewayClass 或控制器未安装 | `kubectl get gatewayclass` | 安装控制器并确认 GatewayClass `Accepted=True` |
| GatewayClass 长期未 Accepted | 控制器未运行、`controllerName` 错误 | `kubectl describe gatewayclass <name>` | 检查控制器 Pod 日志和控制器名称 |
| Gateway 没有地址 | 负载均衡未就绪、控制器未完成数据面配置 | `kubectl get gateway <name> -n <ns> -o yaml` | 查看 Gateway 事件、控制器日志和云负载均衡状态 |
| Gateway 不是 Programmed | 监听器冲突、证书缺失、控制器异常 | `kubectl describe gateway <name> -n <ns>` | 修复监听器/证书问题，查看控制器日志 |
| 监听器端口冲突 | 同一 Gateway 内端口/协议组合重复或已被占用 | `kubectl get gateway <name> -n <ns> -o yaml` | 调整监听器名称、端口或协议 |
| HTTPRoute 不是 Accepted | 父引用名称、命名空间、监听器或端口不匹配 | `kubectl describe httproute <name> -n <ns>` | 对照 Gateway 监听器逐项检查 |
| HTTPRoute 的 ResolvedRefs 为 False | 后端 Service 不存在、端口错误或缺少 ReferenceGrant | `kubectl get svc -n <ns>`、`kubectl get referencegrant -A` | 修复 Service/端口或补 ReferenceGrant |
| 访问返回 404 | 主机名、路径或父引用不匹配 | `kubectl get httproute <name> -n <ns> -o yaml` | 检查 `hostnames`、`matches`、`sectionName` |
| 访问返回 503 | 后端无 Endpoints、端口错误或 TLS 校验失败 | `kubectl get endpoints -n <ns>` | 检查 Service、Endpoints、BackendTLSPolicy |
| 访问返回 502 | 后端协议不匹配、后端拒绝连接、证书错误 | `kubectl logs <controller-pod> -n <controller-ns>` | 检查后端监听端口、协议和证书 |
| HTTPS 证书错误 | Secret 类型错误、证书域名不匹配或 Secret 不存在 | `kubectl get secret <name> -n <ns> -o yaml` | 确认 `kubernetes.io/tls` 和证书 SAN |
| 跨命名空间引用被拒绝 | ReferenceGrant 缺失、方向错误或 group/kind 不匹配 | `kubectl get referencegrant -n <target-ns> -o yaml` | 在被引用资源所在命名空间创建正确的 ReferenceGrant |
| BackendTLSPolicy 未生效 | 目标引用、hostname 或 CA 配置错误 | `kubectl describe backendtlspolicy <name> -n <ns>` | 查看 `status.ancestors` 与目标 Service 状态 |
| gRPC 请求失败 | 监听器协议不支持、后端端口错误、HTTP/2 未启用 | `kubectl describe grpcroute <name> -n <ns>` | 检查控制器 gRPC 支持、监听器和后端端口 |
| TCP/UDP 无法访问 | 监听器协议不匹配、后端端口错误、负载均衡未开放 | `kubectl get gateway <name> -n <ns> -o yaml` | 检查监听器协议、端口和控制器数据面 |

排查时建议按以下顺序进行：

```mermaid
flowchart TD
    A[访问异常] --> B{GatewayClass Accepted?}
    B -- 否 --> C[检查控制器与 controllerName]
    B -- 是 --> D{Gateway Programmed?}
    D -- 否 --> E[检查监听器、证书、地址和控制器日志]
    D -- 是 --> F{Route Accepted?}
    F -- 否 --> G[检查 parentRefs、allowedRoutes、协议]
    F -- 是 --> H{ResolvedRefs True?}
    H -- 否 --> I[检查 Service、端口、ReferenceGrant]
    H -- 是 --> J{后端可访问?}
    J -- 否 --> K[检查 Endpoints、后端 TLS、网络策略]
    J -- 是 --> L[检查主机名、路径、请求头和 DNS]
```

## 最佳实践

- **共享 Gateway，分离 Route**：平台团队按命名空间或环境维护少量 Gateway，业务团队只维护自己的 Route，避免每个应用创建独立负载均衡。
- **监听器名称保持稳定**：Route 通过 `sectionName` 引用监听器，重命名监听器会影响现有路由。
- **一个域名一个 HTTPRoute**：同一域名的多条路径放在同一 HTTPRoute 的规则中，减少冲突。
- **TLS 在网关终止**：客户端到网关使用 HTTPS，网关到后端按需使用 BackendTLSPolicy。
- **最小权限授权**：ReferenceGrant 尽量指定 `to.name`，不要无条件开放整个命名空间。
- **灰度发布使用权重**：先给新版本较小权重，观察错误率和延迟后再逐步放量。
- **持续关注状态条件**：把 `Accepted`、`Programmed`、`ResolvedRefs` 纳入监控和告警。
- **高级配置走 YAML**：控制器自定义策略和未建模字段在 YAML 模式中维护，修改后仍可在表单中查看基础字段。
- **变更前导出 YAML**：Gateway 和 Route 的监听器、父引用变更影响面较大，建议先保存当前 YAML 以便回滚。
- **避免跨团队共享同一个 Route**：Route 的规则顺序和过滤器会相互影响，按业务或域名拆分更易维护。
- **为证书设置到期提醒**：证书 Secret 更新后，确认控制器已重新加载，避免到期当天才发现问题。
- **在测试环境验证控制器差异**：不同控制器对正则路径、过滤器、状态条件支持不同，生产切换前先用真实请求验证。

## 常见问题

### 为什么左侧看不到 Gateway API？

依次检查：

1. 集群是否安装 Gateway API CRD。
2. 控制器是否安装并创建了 GatewayClass。
3. `GATEWAY_API` 功能开关是否启用。
4. 当前账号是否有 `gateway.networking.k8s.io` 资源的查看权限。

### Gateway 的地址会变化吗？

由控制器和底层负载均衡实现决定。云负载均衡通常提供稳定地址；本地数据面可能使用 NodePort、LoadBalancer 或主机网络。以 `status.addresses` 为准，不要手工假设地址。

### 一个 Gateway 能挂多少 Route 和监听器？

规范要求实现至少支持 64 个监听器，实际可支持数量和 Route 数量由控制器与数据面决定。大规模场景建议按域名或团队拆分 Gateway。

### 同一个主机名可以有多个 HTTPRoute 吗？

技术上可以，但匹配结果依赖控制器实现，容易出现冲突。建议同一主机名只由一个 HTTPRoute 管理，多条路径放在同一 Route 的规则中。

### Route 显示 Accepted=True，但访问不到？

Accepted 只表示父网关接受了 Route，不代表数据面已经完成配置。继续检查：

- Gateway 是否 `Programmed=True`。
- 主机名和路径是否匹配。
- Service 是否有 Endpoints。
- 网络策略、防火墙和 DNS 是否正确。

### 证书如何更新？

更新证书 Secret 的 `tls.crt` 和 `tls.key` 后，控制器通常会自动重新加载。确认 Gateway 仍为 `Programmed=True`，并用 `openssl s_client` 或浏览器检查新证书是否生效。跨命名空间证书需要保持 ReferenceGrant 有效。

### 支持 WebSocket 吗？

HTTPRoute 基于 HTTP 语义，主流控制器通常支持 WebSocket 升级。需要在控制器侧确认超时和连接数配置；如果使用 Ingress 注解控制 WebSocket，迁移时需要改为控制器策略。

### 支持 HTTP/2 和 gRPC 吗？

取决于控制器和监听器协议。gRPC 使用 GRPCRoute，并要求数据面支持 HTTP/2。使用 TLS 时，确认 ALPN 协商包含 `h2`。

### 能直接使用 Ingress 注解吗？

不能。Gateway API 不使用 Ingress 注解，相关能力需要映射为 HTTPRoute 过滤器或控制器自定义策略。迁移前请逐项确认注解语义。

### 删除 Gateway 会删除 Route 吗？

不会。Route 会保留，但会失去父网关并变为未接受状态。建议先删除或迁移 Route，再删除 Gateway。

### 如何备份 Gateway API 资源？

```bash
kubectl get gatewayclass,gateway,httproute,grpcroute,tlsroute,tcproute,udproute,referencegrant,backendtlspolicy \
  -A -o yaml > gateway-api-backup.yaml
```

恢复前注意去除 `metadata.resourceVersion`、`uid`、`status` 等运行时字段，或使用 GitOps 管理声明式 YAML。

### 如何查看控制器日志？

先确认控制器所在命名空间和 Pod：

```bash
kubectl get pods -A | grep -E 'envoy-gateway|istio|higress'
kubectl logs <controller-pod> -n <controller-namespace> --tail=200
```

不同控制器日志格式不同，重点查找 `Gateway`、`HTTPRoute`、`ReferenceGrant` 相关错误。

## 当前控制台限制

- Envoy Gateway 的 ClientTrafficPolicy、BackendTrafficPolicy、SecurityPolicy、EnvoyProxy 等策略没有专用表单，仍通过通用 CRD 或 YAML 管理。
- Gateway 的 `infrastructure`、`parametersRef`、TLS `options`，以及部分 Route 过滤器、匹配字段仅在 YAML 模式中可编辑。
- 新增的 Gateway API 列表页暂不支持批量删除。
- 不提供 Ingress 到 Gateway API 的自动迁移向导。
- 不同控制器支持的协议、过滤器、状态条件和策略不同，请以实际控制器文档为准。

## 相关文档

- [网络](/docs/admin/networking/)
- [网络策略](/docs/admin/networking/network-policies/)
- [路由 Ingress](/docs/developer/network-storage/ingress/)
- [服务 Service](/docs/developer/network-storage/service/)
- [任务索引](/docs/reference/task-index/)
