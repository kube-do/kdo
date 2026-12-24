---
title: "路由（Ingress）"
description: "在 KDO 控制台通过网络存储 → 路由，把集群内服务暴露为 HTTP/HTTPS 访问入口。"
sidebar_position: 2
doc_type: how-to
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 介绍

KDO 控制台中的 **路由** 对应 Kubernetes Ingress。它通过域名、路径和 TLS 配置，把集群内服务暴露为 HTTP/HTTPS 入口。入口位于左侧 **网络存储 → 路由**。

:::note
在 KDO 中，项目环境的网络入口统一从 **网络存储 → 路由** 管理；不需要进入其他命名空间或管理员页面。
:::

![路由页面](imgs/ingress.webp)

*图：网络存储 → 路由 页面与“创建 路由”入口。*

## 创建路由

1. 进入目标项目和环境对应的命名空间。
2. 确认已经为目标工作负载创建了 **服务**。
3. 打开 **网络存储 → 路由**，点击 **创建路由**（表单右上角可切换到 YAML 视图）。
4. 填写名称，并**选择 IngressClass**。表单会优先默认选中带默认标记或按名称排序的第一个 IngressClass；如果没有可用的 IngressClass，页面会提示“没有可用的 IngressClass”，需要先由集群管理员提供 IngressClass 后再创建。
5. 填写 **Hostname（主机名）**（留空时自动生成）和 **Path（路径，默认 `/`）**，选择后端 **Service** 及其 **Target port**。
6. 如需 HTTPS，展开/添加 **TLS** 条目：填写 **Hosts**（逗号分隔多个主机），并选择证书来源（**Existing Secret** 或 **KdcCertificate**）。
7. 保存后等待路由就绪，再通过详情页中的访问地址验证。

## 常用字段

| 字段 | 说明 |
|---|---|
| 名称 | 同一命名空间内的路由名称，需符合 DNS-1123 子域名规则 |
| IngressClass | 必填，来自集群的 IngressClass 列表；没有可用项时无法在表单中创建 |
| Hostname / 主机名 | 外部访问使用的主机名，支持 `*.example.com` 通配符；留空时控制台自动生成 |
| Path / 路径 | 默认为 `/`，必须以 `/` 开头 |
| 后端 Service | 选择同命名空间 Service |
| Target port / 目标端口 | 选择所选 Service 的端口（界面显示服务端口到目标端口的映射） |
| TLS / Hosts | 每个 TLS 条目包含 Hosts 与证书来源 |

## 配置 HTTPS 与证书来源

每个 TLS 条目可以选择两种 **证书来源（Certificate source）**：

| 证书来源 | 说明 |
|---|---|
| **Existing Secret（已有 Secret）** | 从当前命名空间选择已有的 `kubernetes.io/tls` Secret（可提前在 **配置 → 保密字典** 中通过从 YAML 创建）。Secret 需包含 `tls.crt` 和 `tls.key`。 |
| **KdcCertificate** | 从平台管理的 KdcCertificate 资源中选择适用于当前集群的证书（`clusterRefs` 为空或包含当前集群）。选择后会显示证书域名、有效期（NotAfter，过期或即将过期有提示）、来源 Secret、适用集群和自动替换策略。 |

选择 **KdcCertificate** 时，控制台会执行以下自动解析与校验：

- 若 Hosts 为空或仍为上次自动填充值，会根据证书域名自动填充 Hosts；手动修改后不再覆盖；
- 若 Hosts 不在证书域名覆盖范围内，会显示 **证书未覆盖所有主机** 的警告；
- 保存时会解析该证书在当前命名空间应使用的 TLS Secret 名称：已有由同一 KdcCertificate 托管且同名 Secret 时复用；无同名 Secret 时按证书 `secretName`（或证书名）命名；名称被无关 Secret 占用时使用 `ingress-` 前缀/哈希后缀生成新名称，且不会覆盖非本证书托管的 Secret；
- 如果能够读取证书的来源 Secret（位于管理集群），控制台会在当前集群创建/更新对应的 TLS Secret；无读取权限或来源 Secret 暂不可读时，由 kdc 控制器继续分发证书。

保存后通过 HTTPS 地址验证证书链和主机名。生产环境建议使用有效证书并定期轮换；测试环境可使用集群默认或自签证书。

## 验证访问

1. 在路由列表确认状态为就绪。
2. 点击详情中的访问地址，确认 DNS 已解析到集群入口。
3. 如果使用自定义路径，检查应用是否正确处理后缀路径。
4. 检查应用自身是否返回 404 或 5xx，以区分路由配置和应用错误。

## 编辑与删除

- 路由详情页可以编辑域名、路径、后端服务、TLS 等配置。
- 修改后端端口后，确认服务端口与容器组端口一致。
- 删除路由只移除外部入口，不会删除后端服务和工作负载。

## 常见问题

### Q: 访问返回 404？

检查路由路径是否与请求路径匹配，以及应用是否处理该路径。

### Q: 访问返回 502 或 503？

通常是后端服务没有可用端点，检查服务选择器和容器组状态。

### Q: HTTPS 证书错误？

确认证书 Secret 类型为 TLS、证书域名覆盖路由 Hosts、证书链正确，且路由引用的是目标命名空间的 Secret；使用 KdcCertificate 时同时确认证书适用于当前集群且未过期。

## 相关文档

- [网络存储](/docs/developer/network-storage/)
- [服务](/docs/developer/network-storage/service/)
- [保密字典](/docs/developer/configuration/secrets/)
