---
title: "平台配置"
description: "管理员在 管理 → 平台配置 中通过表单或 YAML 维护 Console 与 KDC 共享的平台配置，包括 Console 访问地址、身份认证、镜像仓库、监控与证书、界面定制、扩展与代理，并查看校验结果和应用状态。"
sidebar_position: 9
doc_type: explanation
audience: [admin]
owner: docs-admin
last_reviewed: 2026-12-22
status: stable
---

## 介绍

:::note

**平台配置**用于在控制台中图形化维护 Console 与 KDC 共享的平台配置，避免直接编辑 ConfigMap 时的格式错误与字段遗漏。

:::

入口：**管理 → 平台配置**（`/platform-config`）。

页面同时支持两种模式：

- **表单模式**：按功能分区填写，字段带类型校验、风险提示和字段说明；
- **YAML 模式（高级 YAML）**：在“高级 YAML”标签页直接编辑完整配置，保留未知字段，适合代理、CSP 等复杂配置和高级场景。

两种模式可以随时切换；切换时会提示尚未保存的修改。

:::info

页面需要启用平台配置能力并具有平台配置读取权限。查看、校验和查看差异通常只需要只读权限；保存、应用重启和重启组件需要写入/管理权限。权限不足时页面会提示或只读显示。无权限时请联系集群管理员授予相应权限。

:::

## 配置生效流程

```mermaid
flowchart TD
    A[打开 管理 → 平台配置] --> B{选择编辑方式}
    B -->|表单| C[按标签页修改字段]
    B -->|高级 YAML| D[编辑完整 YAML<br/>保留未知字段]
    C --> E[校验：错误/警告/提示]
    D --> E
    E --> F[查看差异]
    F --> G{保存方式}
    G -->|仅保存| H[写入平台配置]
    G -->|应用并重启 Console| I[写入配置并重启 Console]
    H --> J[按需重启 Console / KDC]
    I --> K[查看配置状态与就绪副本]
    J --> K
```

注意：Console 与 KDC **共享平台配置**。保存后 Console 需要重启才会生效；KDC 会缓存身份 Provider 和 Harbor 客户端，修改认证或镜像仓库相关配置后需要重启 KDC，其他配置通常在下一次 reconcile 或清理周期读取。

## 页面操作

页面顶部工具栏提供：

| 操作 | 作用 |
|---|---|
| **校验** | 对当前配置执行格式与语义校验，并显示错误、警告和提示数量 |
| **查看差异** | 查看当前编辑内容与已应用配置之间的变更 |
| **仅保存** | 写入配置但不自动重启 Console |
| **应用并重启 Console** | 写入配置并触发 Console 滚动重启 |
| **开发参数** | 展开开发/调试相关参数（如可用） |
| **刷新** | 重新加载配置状态 |
| **重启 Console** | 单独重启 Console |
| **重启 KDC** | 单独重启 KDC，使身份 Provider、Harbor 客户端等缓存配置生效 |

配置状态卡片会显示：

- 配置状态（如“已同步”“等待重启”等）及说明；
- Console 就绪副本，例如 `Console：1/1 就绪`；
- 期望与已应用配置的 sha256；
- KDC 缓存说明；
- 最后应用的用户和时间。

![平台配置](imgs/platform-config.webp)

*图：管理 → 平台配置，上方显示配置状态和操作按钮，下方按标签页编辑平台配置。*

## 配置分区

当前页面标签页包括：**基本设置 / 身份认证 / 镜像仓库 / 监控与证书 / 界面定制 / 扩展与代理 / 高级 YAML**。

### 基本设置

| 配置项 | 说明 |
|---|---|
| Console 对外访问地址 | Console 的公共访问 URL，影响 KDC 写入的 `kdo-info` 等地址，修改后需重启 Console |
| 额外 Console 访问地址 | 多个访问域名或入口时配置 |
| Console 子路径 | Console 部署在子路径时填写，默认 `/` |
| Master 公共地址 | 主集群对外地址或相关集群信息 |
| 集群信息和 Serving | 集群名称、主集群地址、默认域名、监听和高级运行参数等 |

### 身份认证

Console 登录方式、OIDC 以及 KDC 用户/组同步均在此配置。主要字段：

| 配置项 | 适用对象 | 说明 |
|---|---|---|
| Console 登录方式 | 控制台 | 使用默认（openshift）、`openshift`（OpenShift OAuth）、`oidc`（外部 OIDC）或 `disabled`（关闭登录，仅开发）；留空按 `openshift` 处理 |
| OIDC Issuer URL | 共享 | 身份提供商 Issuer。Console 用于登录；KDC 会解析 Keycloak Realm 或 Casdoor 配置并写入 `kdo-info`。Keycloak 的地址通常包含 `/realms/<realm>`。旧字段 `auth.oidcIssuer` 会自动迁移为 `issuerURL`。示例：`https://keycloak.example.com/realms/kubedo`。属于高风险管理字段；修改后需重启 KDC 和 Console |
| OIDC Client ID | 共享 | Console 登录客户端 ID；KDC 使用 Casdoor 时若未单独配置 clientID 会回退使用该值，示例 `console` |
| OIDC Client Secret | 共享 Secret | OIDC 客户端密钥，明文保存在配置中但界面不回显；留空表示保留已保存的值，也可改用 `clientSecretFile` |
| OIDC/Casdoor CA 文件 | 共享 | Console 和 KDC 都会读取的 CA 文件路径；留空时 KDC 连接 Casdoor/Keycloak 会跳过 TLS 校验。示例 `/etc/oidc/ca.crt`，该文件必须在两个 Pod 内都存在 |
| 登出后跳转地址 | 控制台 | 用户退出登录后的跳转 URL |

修改认证配置前，请确认身份提供商、Kubernetes API Server 和 Console 三方的 Issuer、Client ID、Client Secret 和回调地址一致，否则可能导致无法登录或 KDC 无法同步用户/组。修改后通过“应用并重启 Console”和“重启 KDC”使配置生效。

### 镜像仓库

Harbor 连接与 KDC 旧镜像清理策略：

| 配置项 | 适用对象 | 说明 |
|---|---|---|
| Harbor 地址 | 共享 | 内置或外部 Harbor 的访问地址；留空时 KDC 回退读取 `harbor/harbor-core` 的 `EXT_ENDPOINT`。示例 `https://harbor.example.com` |
| Harbor 管理员用户名 | KDC | 默认 `admin`；仅在同时设置地址和密码时生效；修改后需重启 KDC |
| Harbor 管理员密码 | KDC Secret | 留空时回退读取 `harbor-core` 的 `HARBOR_ADMIN_PASSWORD`；明文保存在配置中，界面不回显；修改后需重启 KDC |
| 启用旧镜像清理 | KDC | 默认关闭；启用后按标签保留策略和系统 GC 清理旧镜像 |
| 策略对齐周期 | KDC | Go duration，例如 `6h`；默认或非法值按 `6h` 处理 |
| 清理触发频率 | KDC | 默认（Daily）、Hourly、Daily、Weekly 或自定义 Cron 表达式 |

### 监控与证书

| 配置项 | 适用对象 | 说明 |
|---|---|---|
| Grafana 公共地址 | 控制台 | Grafana 外部访问地址 |
| Prometheus 公共地址 | 控制台 | Prometheus 外部访问地址 |
| 主集群默认 Thanos 地址 | KDC | 回退顺序：`Cluster.spec.clusterMeteringURL` → 主集群 `k8sModeOffClusterThanos` → Secret |
| 主集群默认 Alertmanager 地址 | KDC | 回退顺序：`Cluster.spec.clusterAlertManagerURL` → 主集群 `k8sModeOffClusterAlertmanager` 等 |
| 证书指标 Prometheus 地址 | KDC | 回退链：`Cluster.spec.clusterMeteringURL` → 主集群 `k8sModeOffClusterThanos` → Secret |
| 证书指标认证 Secret 命名空间 | KDC | 仅支持 `kubedo-system` |
| 证书指标认证 Secret 名称 | KDC | Secret 包含 `username`/`password` 键；地址为空时默认使用 `Cluster.spec.clusterMeteringAuth` |
| 证书指标名 | KDC | 默认 `x509_cert_not_after` |

集群内模式下，Console 的监控地址通常使用集群内 Service；具体值取决于集群的连接方式。

### 界面定制

| 配置项 | 说明 |
|---|---|
| 品牌 | 控制台品牌，可选 default/unset、okd、openshift、ocp、online、dedicated、azure、rosa 等，影响 Masthead、Logo、标题和文案 |
| 文档基础地址 | 帮助菜单使用的文档地址，必须以 `/` 结尾，例如 `https://docs.example.com/` |
| 自定义产品名 | 控制台显示的产品名称 |
| 自定义 Logo 文件 | Console Pod 内可访问的文件路径，文件必须存在 |
| 禁用的 QuickStart | 隐藏不需要的快速开始项 |
| Add 页禁用的 Action | 开发者视图 Add 页面隐藏的操作 ID |
| 项目访问可选 ClusterRole | 项目访问页面可分配的 ClusterRole 列表，例如 `view` |

复杂字段建议使用 **高级 YAML** 编辑。

### 扩展与代理

| 配置项 | 说明 |
|---|---|
| Console 插件 | 每行一个 `key=value`，例如 `my-plugin=/api/plugins/my-plugin/` |
| 插件顺序 | 控制动态插件加载顺序 |
| i18n Namespaces | 国际化命名空间，例如 `plugin__acm` |
| 启用 CSP | 默认关闭；高风险管理字段，配置错误可能阻止插件资源加载，修改后需要重启 Console |
| 遥测配置 | 每行一个 `key=value` 的遥测参数 |
| Statuspage ID | 状态页标识 |
| Helm Chart 仓库地址 | 覆盖或配置 Helm Chart 仓库地址 |
| Helm Chart 仓库 CA | Helm Chart 仓库自定义 CA 配置 |

复杂字段 `proxy.services`（包括 `endpoint`、`consoleAPIPath`、CA 和授权开关）以及 `contentSecurityPolicy`（`default-src`、`img-src`、`font-src`、`script-src`、`style-src`、`connect-src` 等 map）应使用 **高级 YAML** 配置。

### 高级 YAML

以 YAML 形式展示 Console 与 KDC 的完整配置：

- **保留未知字段**：页面不认识的字段不会被丢弃；
- **丢弃 YAML 修改**：放弃当前 YAML 编辑内容，恢复最近一次保存的配置；
- 保存前会展示校验结果；有错误时阻止应用，警告可确认后继续。

## 校验与变更预览

点击 **校验** 后，页面显示“N 个错误、M 个警告、K 个提示”，并可打开问题列表定位字段。常见错误包括：URL 格式错误、必填项为空、端口非法、OIDC 参数不完整、依赖字段冲突。

| 级别 | 含义 |
|---|---|
| 错误 | 阻止应用，必须修正 |
| 警告 | 可能影响运行，确认后允许继续 |
| 提示 | 说明性信息，不影响保存 |

点击 **查看差异** 可对比编辑内容与已应用配置；敏感字段（密码、Token）不会回显明文。

## 凭据与安全

平台配置中的 OIDC Client Secret、Harbor 管理员密码等敏感字段在页面中不回显明文，字段说明会标注存储方式、风险级别和影响组件。

- 不要把不在上述字段说明中的密钥直接写入普通配置或代码仓库；
- 修改身份认证和镜像仓库配置后，按提示重启 Console 与 KDC；
- 操作前记录当前配置或使用界面“查看差异”，避免误改；
- 建议在维护窗口执行“应用并重启 Console”，因为页面会短暂不可用。

## Console 配置字段参考

Console 的完整配置保存在 `kubedo-system` 命名空间的 ConfigMap `console` 中，键为 `config.yaml`。页面表单、预览和 YAML 模式最终都写入这份配置；平台配置页面也会展示 KDC 共享部分。

### 顶层结构

```yaml
apiVersion: console.kube-do.cn/v1
kind: ConsoleConfig
servingInfo: {}
clusterInfo: {}
auth: {}
monitoringInfo: {}
registry: {}
```

### servingInfo

| 字段 | 类型 | 说明 |
|---|---|---|
| `bindAddress` | string | HTTP/HTTPS 监听地址，如 `http://0.0.0.0:9000` |
| `certFile` | string | TLS 证书路径；使用 `https://` 时必填 |
| `keyFile` | string | TLS 私钥路径；使用 `https://` 时必填 |
| `redirectPort` | int | 主机名重定向监听端口 |

### clusterInfo

| 字段 | 类型 | 说明 |
|---|---|---|
| `consoleBaseAddress` | string | Console 对外访问地址，需与 Ingress 域名一致 |
| `consoleBasePath` | string | 基础路径，默认 `/`，必须以 `/` 开头和结尾 |
| `k8sMode` | string | `in-cluster` 或 `off-cluster` |
| `k8sModeOffClusterEndpoint` | string | 集群外模式下的 Kubernetes API Server 地址 |
| `publicDir` | string | 前端静态资源目录；生产环境通常为 `/opt/bridge/static` |

### auth

| 字段 | 类型 | 说明 |
|---|---|---|
| `userAuth` | string | 用户认证方式：`oidc`、`openshift` 或 `disabled`（仅开发） |
| `k8sAuth` | string | Kubernetes API 认证方式，当前使用 `oidc` |
| `clientID` | string | OIDC Client ID，需与身份提供商和 API Server 配置一致 |
| `clientSecret` / `clientSecretFile` | string | OIDC Client Secret 或其文件路径，二选一 |
| `issuerURL` | string | OIDC Issuer URL，需与身份提供商和 API Server 配置一致；旧字段 `oidcIssuer` 会迁移 |
| `oidcExtraScopes` | []string | 附加 Scope，默认包含 `openid,email,profile,groups` |
| `logoutRedirect` | string | 退出登录后的跳转地址 |
| `inactivityTimeoutSeconds` | int | 无操作登出时间；低于 300 秒会被忽略 |

### monitoringInfo

常用字段包括 `k8sModeOffClusterThanos`、`k8sModeOffClusterAlertmanager`、`alertmanagerPublicURL`、`grafanaPublicURL`、`prometheusPublicURL` 和 `thanosPublicURL`。集群内模式下，Thanos 和 Alertmanager 通常使用集群内 Service 地址。

### registry

| 字段 | 类型 | 说明 |
|---|---|---|
| `registryURL` | string | Harbor 地址；内置环境可从 `harbor` 命名空间的 `harbor-core` ConfigMap 读取 |
| `registryPassword` | string | Harbor 管理员密码；内置环境可从 `harbor-core` Secret 读取 |

### managedClusterConfigFile

`managedClusterConfigFile` 指向早期多集群配置文件，属于遗留配置，不建议通过界面频繁修改。当前推荐使用 `Cluster` CRD 在 **管理 → 集群** 页面动态纳管，详见[集群管理](/docs/admin/clusters/)。

:::note

页面表单只覆盖已知字段；未识别字段会保留在 YAML 中。字段含义以当前版本的校验结果为准，升级后如出现新字段，优先使用 YAML 模式查看。

:::

## 常见问题

### 保存后配置未生效

确认 Console/KDC 是否完成重启，并检查页面配置状态是否为已同步、Console 副本是否就绪。身份认证和镜像仓库相关 KDC 配置需要点击“重启 KDC”才会生效。

### 页面提示无权限

需要平台配置读取权限；保存和重启还需要相应的写入/管理权限。请联系集群管理员在 [权限管理](/docs/admin/access-control/rbac/) 中授权。

### YAML 中的字段在表单里看不到

页面只对已知字段提供表单；未知字段会保留在 YAML 中。若字段属于新版本能力，请升级 Console 或使用高级 YAML 模式维护。

### 修改认证配置后无法登录

检查 OIDC Issuer、Client ID/Secret、回调地址和 CA 文件是否与 Casdoor/Keycloak 配置一致；必要时通过“查看差异”核对修改，或通过集群命令行回滚 ConfigMap。修改后请确保 Console 与 KDC 均已重启。

### 镜像清理没有执行

确认“启用旧镜像清理”已开启，检查 Harbor 地址、管理员用户名和密码是否正确，并检查清理触发频率、策略对齐周期以及 Harbor 项目中的标签保留策略。

## 相关链接

- [用户管理](/docs/admin/access-control/)
- [Keycloak 用户管理（可选）](/docs/admin/access-control/keycloak/)
- [集群管理](/docs/admin/clusters/)
- [通知中心](/docs/admin/notifications/)
- [权限管理](/docs/admin/access-control/rbac/)
