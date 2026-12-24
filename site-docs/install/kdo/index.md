---
title: "安装 KDO 平台"
description: "使用 Go 安装器 kdo-install 部署和管理 KDO 平台，包括默认的 Casdoor、PostgreSQL、KDC、Console、PAC、Tekton 等组件，并支持检查、修复、接管和可选 Ingress。"
sidebar_position: 2
doc_type: explanation
audience: [admin]
owner: docs-admin
last_reviewed: 2026-12-22
status: stable
---


## 安装方式

KDO 平台使用 Go 安装器 `kdo-install`，不再使用旧的 bash 安装脚本。安装器负责：

- 部署 NFS、Ingress-Nginx、cert-manager、MinIO 及 Harbor 等基础组件
- 默认部署 Casdoor 和 PostgreSQL 作为身份认证与平台数据组件；Keycloak 作为可选身份提供商保留
- 部署 KDC、Console、Pipelines as Code、Tekton、Prometheus、Grafana、Logging 等 KDO 组件
- 生成动态密码并写入 `kubedo-system/kdo-credentials`
- 生成 `/root/kdo-access-info.txt`，其中记录实际访问地址和访问凭据
- 检查 kube-apiserver 的 OIDC 参数与安装配置是否一致
- 可选创建 Ingress 访问入口；不启用时可通过安装配置中的实际 NodePort 或已有入口访问
- 提供 `status`、`doctor`、`repair`、`adopt` 等诊断、修复和存量接管能力

安装必须在**控制面节点以 root 用户**执行，因为需要写 `/etc/exports`、`/data/nfs`、`/root` 以及操作主机 NFS。

## 工作流程

```mermaid
flowchart TD
    A[获取 kdo-install] --> B[config init 生成 kdo-install.yaml]
    B --> C[按需修改域名/OIDC/访问入口/凭据]
    C --> D[config validate]
    D --> E[apiserver-check]
    E --> F[preflight]
    F --> G[install 或 adopt]
    G --> H[status / doctor / access-info]
    H --> I[使用实际访问地址登录控制台]
```

## 获取 kdo-install

从发布页下载对应架构的二进制，并放到控制面节点的可执行路径：

```shell
wget https://gitee.com/kube-do/docs/releases/download/latest/kdo-install
chmod +x kdo-install
```

## 生成配置文件

```shell
kdo-install config init -output kdo-install.yaml \
  -node-ip 10.22.1.20 -domain kube-do.dev
```

生成的 `kdo-install.yaml` 包含集群、OIDC、Ingress、访问地址和凭据配置，并带有字段说明。可以按实际环境修改以下配置组：

- `spec.cluster`：控制面节点 IP、域名等集群基础信息。
- `spec.oidc`：OIDC Issuer URL、Client ID 以及与 kube-apiserver 一致的认证参数；默认 Casdoor 方案的地址以实际部署和字段注释为准，使用 Keycloak 或其他外部 OIDC 时改为对应地址。
- `spec.access`：控制台访问地址等；不启用 Ingress 时通常是站点实际可访问的 NodePort 或已有入口地址。
- `spec.ingress`：是否创建 Ingress 以及 `className`；Ingress 为可选入口，不改变默认安装是否可用的判断，具体以 `access-info` 为准。
- `spec.credentials`：凭据 Secret 名称以及可选的初始账号配置；密码和 OIDC secret 留空时由安装器动态生成并写入 `kubedo-system/kdo-credentials`。
- `spec.install`：安装超时等运行参数。

配置优先级为：默认值 < 配置文件 < 环境变量 < 命令行参数。

:::note

不同 `kdo-install` 版本生成的配置字段可能不同，请以 `config init` 生成的注释和 `config validate` 的结果为准。不要直接复制旧文档中内置 Keycloak、`https://<NodeIP>:30443/realms/kdo` 或固定 `http://<NodeIP>:30080` 的示例到当前配置文件。

:::

## 安装前检查

```shell
kdo-install config validate -config kdo-install.yaml
kdo-install apiserver-check -config kdo-install.yaml
kdo-install preflight -config kdo-install.yaml
```

`apiserver-check` 会逐节点检查以下 OIDC 参数与安装配置是否一致：

- `--oidc-issuer-url`
- `--oidc-client-id`
- `--oidc-username-claim=preferred_username`
- `--oidc-username-prefix=-`
- `--oidc-groups-claim=groups`
- `--oidc-groups-prefix=kdo:`

它主要检查参数是否存在且一致，不检查 Issuer 是否已经可连接，因此在身份提供商尚未启动时也可以执行。`--oidc-ca-file` 是可选参数：未配置时使用系统根证书验证 TLS；Issuer 使用私有 CA 时必须配置所有 Master 节点都存在的 CA 文件，不能以关闭 TLS 校验替代。

## 运行安装

```shell
kdo-install install -config kdo-install.yaml
```

确认信息后输入 `y`，或使用 `-yes` 跳过确认：

```shell
kdo-install install -config kdo-install.yaml -yes
```

镜像拉取较慢时可调大超时：

```shell
kdo-install install -config kdo-install.yaml -yes -timeout 30m
```

也可以只执行部分步骤便于排障；具体可用的 `-only` 目标以当前安装器帮助和组件名称为准，例如在启用 Casdoor 身份的安装中检查身份组件，或在可选 Keycloak 方案中检查 Keycloak。不要默认所有环境都有 Keycloak。

### 接管已有资源

如果集群中已存在安装器管理的 KDO 资源或需要将存量部署纳入安装器管理，请先备份配置、CRD、Secret 和数据库，再执行 `kdo-install adopt` 进行评估和接管；不要直接执行全新 `install` 覆盖已有资源。具体参数以 `kdo-install adopt --help` 为准。

## 安装验证与诊断

```shell
kdo-install status -config kdo-install.yaml
kdo-install doctor -config kdo-install.yaml
kdo-install access-info -config kdo-install.yaml
```

查看访问信息：

```shell
cat /root/kdo-access-info.txt
```

该文件包含当前实际访问地址、管理员账号、动态密码和演示用户密码（如安装配置创建了演示用户）。凭据也保存在 `kubedo-system/kdo-credentials` 中；文件权限应为 `0600`，不要泄露到文档或截图。

也可以直接检查 Pod：

```shell
kubectl get pod -n kubedo-system
kubectl get pod -A | grep -E 'kubedo|kdc|console|casdoor|keycloak|postgres|harbor'
```

控制台地址以 `access-info` 输出为准。使用默认 Casdoor 身份方案时，首次登录会跳到当前安装的 Casdoor 登录地址；使用 Keycloak 或外部 OIDC 时，则跳转到对应身份提供商。不要假设 Console 固定使用 `30080` 端口或管理员账号一定叫 `admin`。

### 诊断与修复

```shell
kdo-install doctor -config kdo-install.yaml
kdo-install repair -config kdo-install.yaml
```

`doctor` 用于检查配置、主机环境、组件健康并给出诊断建议；`repair` 用于修复安装器管理的资源偏差。执行修复前应先阅读诊断结果、备份配置和数据库，生产环境确认影响范围后再继续。

## Ingress 访问（可选）

安装配置启用 Ingress 时，安装器会为 Console、Harbor、Grafana、Pipelines as Code 等组件创建对应访问入口；启用内置身份组件时也会为该身份组件创建入口。默认域名通常形如 `<component>.<domain>`，实际主机名、协议和 TLS 配置以 `access-info`、Ingress 对象和安装配置为准。

使用前需要配置 DNS，或在客户端 hosts 文件中添加解析，例如：

```text
10.22.1.20 console.kube-do.dev harbor.kube-do.dev grafana.kube-do.dev pac.kube-do.dev
```

TLS 证书默认可能由集群 CA 签发，浏览器需要信任对应 CA。Ingress 创建失败不应阻断已经可用的 NodePort 访问；可以稍后重试：

```shell
kdo-install ingress apply -config kdo-install.yaml
kdo-install ingress status -config kdo-install.yaml
```

## 升级与卸载

```shell
# 查看升级计划
kdo-install upgrade -config kdo-install.yaml --plan

# 执行升级（只升级 KDO 组件，第三方组件版本通常冻结）
kdo-install upgrade -config kdo-install.yaml --apply -yes

# 卸载（默认删除数据，需要确认）
kdo-install cleanup -config kdo-install.yaml --confirm-data-loss -yes

# 保留数据卸载
kdo-install cleanup -config kdo-install.yaml --keep-data -yes
```

升级前请先阅读[升级指南](/docs/admin/maintenance/upgrade/)，并按[备份与恢复](/docs/admin/maintenance/backup-restore/)备份配置、数据库和身份提供商数据。

## 常见问题

**Casdoor/PostgreSQL 或身份组件初始化较慢**

默认身份提供商 Casdoor 和 PostgreSQL 首次启动需要初始化数据库、创建组织和应用、创建用户等；镜像拉取也可能较慢。安装器会等待并重试，默认等待时间以配置和输出为准。可调大超时：

```shell
kdo-install install -config kdo-install.yaml -yes -timeout 30m
```

如果使用可选 Keycloak，首次启动同样需要创建 realm/client，等待时间可能较长；请使用 `kdo-install doctor` 查看真实原因，而不是盲目延长超时。

**无法确定控制台地址或登录账号**

执行 `kdo-install access-info -config kdo-install.yaml`，使用输出的 Console 地址、身份提供商地址和初始凭据。如果环境禁用 Ingress，请按实际的 NodePort 或已有入口访问，不要使用文档中的示例端口。

**Ingress 域名打不开但端口可以访问**

先确认 DNS 或 hosts 是否指向控制面节点/VIP，再检查 Ingress Controller 和 Ingress 状态：

```shell
kubectl get ingress -A
kubectl get pod -n ingress-nginx
```

**登录或 OIDC 参数检查失败**

运行 `kdo-install apiserver-check`，核对 Issuer URL、Client ID、用户名/组声明和 CA 文件是否与身份提供商一致。若使用私有 CA，必须在所有 Master 节点放置 CA 文件并配置 `--oidc-ca-file`；不要为了测试关闭 TLS 校验。

## 相关文档

- [在 Linux 平台安装](/docs/install/)
- [安装 Kubernetes](/docs/install/kubernetes/)
- [安装 Keycloak（可选）](/docs/install/keycloak/)
- [平台配置](/docs/install/config/)
- [离线安装](/docs/install/offline/)
- [升级](/docs/admin/maintenance/upgrade/)
- [故障排查](/docs/reference/troubleshooting/)
