---
title: "在 Linux 平台安装"
description: "在无现有 Kubernetes 集群、已有 Kubernetes 集群或离线环境中安装 KDO 平台，默认使用 Casdoor 与 PostgreSQL，并支持存量环境接入和诊断修复。"
sidebar_position: 7
doc_type: explanation
audience: [admin]
owner: docs-admin
last_reviewed: 2026-12-22
status: stable
---


KDO 平台既支持在云端部署，也支持在本地虚拟机或物理服务器上部署。安装前先根据现状选择路径：

- **无现有 Kubernetes 集群**：先在 Linux 上准备 Kubernetes，再安装 KDO 平台。
- **已有 Kubernetes 集群**：确认集群版本满足要求，准备 OIDC 认证配置，再安装 KDO 平台。
- **已有 KDO 或需要接管存量资源**：先备份并使用 `kdo-install adopt` 按支持范围接管，勿直接重新执行覆盖式安装。
- **无法访问公网**：先准备离线镜像、Chart 和安装器，再按[离线安装](/docs/install/offline/)执行。

当前 KDO 安装器默认部署 **Casdoor** 作为 OIDC 身份提供商，配套 **PostgreSQL** 存储，并由安装器部署 KDC、Console、PAC、Tekton、Harbor、Prometheus、Grafana 等平台组件。Keycloak 仍作为可选身份提供商保留，适合已有 Keycloak 或需要沿用 Realm 的环境。

## 工作流程

```mermaid
flowchart TD
    A[开始安装 KDO 平台] --> B{是否已有可用的<br/>Kubernetes 集群}
    B -->|没有| C[准备 Linux 节点<br/>用 KubeKey 安装 Kubernetes]
    B -->|已有| D[确认集群版本与<br/>kube-apiserver OIDC 参数]
    C --> E{身份提供商选择}
    D --> E
    E -->|默认| F[kdo-install 部署 Casdoor + PostgreSQL<br/>及其他平台组件]
    E -->|已有兼容 OIDC| G[保留外部 OIDC 或<br/>可选部署 Keycloak]
    F --> H[config init / validate<br/>apiserver-check / preflight]
    G --> H
    H --> I[install 或对既有部署执行 adopt]
    I --> J[status / doctor / access-info]
    J --> K[按配置使用实际地址访问控制台]
```

## 在 Linux 上准备 Kubernetes 集群

推荐使用 RHEL 9（AlmaLinux 9/Rocky 9）或 Ubuntu 22.04 及以上版本。主要步骤：

1. [安装 Kubernetes 集群](/docs/install/kubernetes/)
2. 选择身份认证方式：默认由 KDO 安装器部署 Casdoor + PostgreSQL；如需沿用 Keycloak，阅读[安装 Keycloak（可选）](/docs/install/keycloak/)
3. [安装 KDO 平台](/docs/install/kdo/)

## 在现有 Kubernetes 集群上安装 KDO

如果已有受支持的 Kubernetes 集群，先确认集群满足版本和权限要求，并准备 OIDC 认证，然后执行 KDO 安装。

KDO 的用户登录依赖 OIDC。默认方案是内置 Casdoor；当集群已经接入受支持的外部 OIDC Provider，或明确选择 Keycloak 时，也可以使用对应方案。无论选择哪种身份提供商，都需要保证 kube-apiserver 与 KDO Console/KDC 使用的 Issuer、Client ID、用户名/组声明和 CA 配置一致。

### 配置 kube-apiserver OIDC 参数 {#configure-kubernetes-oidc}

:::note

通过 `vim` 编辑 `/etc/kubernetes/manifests/kube-apiserver.yaml`，在 `spec.containers.command` 中添加 OIDC 参数。不同身份提供商的 Issuer URL、CA 和组声明可能不同，请以安装器配置和身份提供商文档为准。[Kubernetes 官方说明](https://kubernetes.io/zh-cn/docs/reference/access-authn-authz/authentication/)

:::

```shell
vim /etc/kubernetes/manifests/kube-apiserver.yaml
```

![更新 kube-apiserver OIDC 配置](imgs/update-apiserver.webp)

### 修改 API Server 参数

```yaml
spec:
  containers:
  - command:
    # 将占位符替换为实际身份提供商配置；下方参数名需与安装器配置匹配
    - --oidc-issuer-url=<OIDC_ISSUER_URL>
    - --oidc-client-id=<OIDC_CLIENT_ID>
    - --oidc-username-claim=preferred_username
    - --oidc-username-prefix=-
    - --oidc-groups-claim=groups
    - --oidc-groups-prefix=kdo:
    # 可选：Issuer 使用私有 CA 时，在所有 Master 节点准备可读的 CA 文件后配置
    - --oidc-ca-file=/etc/kubernetes/pki/oidc-ca.crt
```

:::warning

如果有多个 Master 节点，每个 Master 节点都需要修改，并保证参数完全一致。`<OIDC_ISSUER_URL>` 和 `<OIDC_CLIENT_ID>` 必须填写实际身份提供商的地址与客户端 ID；Keycloak 的 Issuer 通常包含 `/realms/<realm>`，Casdoor 的 Issuer 以其 OIDC 配置为准。

:::

安装器可通过 `kdo-install apiserver-check` 检查 API Server 的 OIDC 参数是否与安装配置一致。`--oidc-ca-file` 不是强制项：不配置时使用系统根证书校验 Issuer 的 TLS 证书；如果使用私有 CA 或内置组件的自签名证书，应将 CA 文件放到每个 Master 节点可读的路径，不能以关闭 TLS 校验代替配置 CA。

## 访问信息与凭据

安装完成后，安装器会把实际访问地址、组件状态和动态生成的凭据写入集群及各安装节点的访问信息中。可在集群控制节点执行：

```bash
kdo-install access-info -config kdo-install.yaml
kdo-install status -config kdo-install.yaml
```

安装器生成的初始凭据保存在 `kubedo-system` 命名空间的 `kdo-credentials` Secret 中；控制节点上的 `/root/kdo-access-info.txt` 也会记录实际访问信息（权限应为 `0600`）。不同安装参数和版本生成的账号名称、端口、域名和是否启用 Ingress 可能不同，请以 `access-info` 输出为准，不要使用固定端口、固定密码或未启用的域名。

### 默认项目与示例用户

安装器可以按配置初始化示例项目（如 `kdo`）及示例环境/演示用户；是否创建以及实际用户名、角色和动态密码均以 `access-info` 输出为准。初始用户密码由安装器动态生成，不再使用文中或模板中的固定默认密码。

生产环境建议首次登录后立即修改管理员密码、启用 MFA，并按组织要求停用或删除演示用户和示例项目。

### 平台组件访问

安装器默认部署的主要访问组件及获取方式如下：

| 组件 | 用途 | 访问地址与凭据 |
|---|---|---|
| KDO Console | 管理员与开发者控制台 | 由 `access-info` 输出；可能是 NodePort、Ingress 域名或配置的其他入口，管理员凭据见安装器输出或 `kubedo-system/kdo-credentials` Secret |
| Casdoor（默认） | OIDC 登录、用户与组管理 | 由安装配置和 `access-info` 输出；初始管理员凭据由安装器生成 |
| Keycloak（可选） | 可选的 OIDC 身份提供商 | 仅在启用 Keycloak 方案时由安装器部署，地址和凭据见 `access-info`；默认 Bootstrap 管理员用户名由安装配置决定 |
| Harbor | 镜像仓库管理 | 地址由安装配置决定；管理员密码由安装器生成并写入凭据 Secret |
| Grafana | 监控与仪表板 | 地址由安装配置决定；管理员密码由安装器生成并写入凭据 Secret |
| Pipelines as Code / PAC | Git 事件接入与流水线触发 | 地址由安装配置决定；通常通过 Ingress 或平台配置访问 |

:::note

`access-info` 和 `/root/kdo-access-info.txt` 包含明文密码或访问凭据，权限应为 `0600`。不要在文档、截图或工单中泄露。若启用 Ingress，使用前需要在 DNS 或客户端 hosts 中配置域名解析，并确认证书和网关入口可用。

:::

## 安装后的检查与修复

安装完成后建议至少执行以下检查：

```bash
kdo-install status -config kdo-install.yaml
kdo-install doctor -config kdo-install.yaml
```

- `status`：查看安装状态和各平台组件状态。
- `doctor`：检查安装环境、依赖、配置和组件健康，输出诊断建议。
- `repair`：在确认诊断结果和备份后修复安装器管理的配置或资源偏差。
- `access-info`：重新获取当前访问地址和动态凭据信息。

如果已经存在 KDO 组件但不在安装器管理范围内，请先阅读安装器帮助、备份现有配置和资源，并使用 `kdo-install adopt` 评估和接管；不要直接执行全新安装覆盖现有数据。

## 相关文档

- [安装 Kubernetes](/docs/install/kubernetes/)
- [安装 Keycloak（可选）](/docs/install/keycloak/)
- [安装 KDO 平台](/docs/install/kdo/)
- [平台配置](/docs/install/config/)
- [离线安装](/docs/install/offline/)
- [兼容性与版本要求](/docs/reference/compatibility/)
