---
title: "安装 Keycloak（可选）"
description: "Keycloak 是 KDO 支持的可选 OIDC 身份提供商。KDO 默认使用 Casdoor 与 PostgreSQL；仅在需要沿用 Keycloak Realm 或明确选择 Keycloak 时按本文配置。"
sidebar_position: 4
doc_type: explanation
audience: [admin]
owner: docs-admin
last_reviewed: 2026-12-22
status: stable
---


KDO 的用户认证依赖 OIDC。当前 KDO 默认使用 **Casdoor + PostgreSQL** 作为身份认证和数据方案；已有 Keycloak Realm、需要复用既有 Keycloak 用户体系或明确选择 Keycloak 时，可以使用 Keycloak 作为可选身份提供商。

当选择内置 Keycloak 方案时，`kdo-install` 可以自动部署 Keycloak、配置 OIDC 并同步凭据，不需要手工执行 Helm、签发证书或使用 `kcadm` 创建 Realm。不要再把 Keycloak 当作所有新安装的默认身份提供商。

## Keycloak 的作用

- 提供 KDO Console 和 Kubernetes 使用的 OIDC Issuer。
- 提供用户登录和用户组声明（`groups`）。
- 保存或同步用户账号；具体演示用户是否创建取决于安装配置和版本，用户名/密码以 `access-info` 输出为准，不再固定为文中示例账号。

## 工作流程

```mermaid
flowchart LR
    A[准备 kdo-install.yaml<br/>选择 Keycloak 身份方案] --> B[配置 OIDC 参数并检查]
    B --> C[kdo-install install]
    C --> D[部署 NFS 与 Keycloak]
    D --> E[签发或配置 TLS 证书]
    E --> F[初始化 Realm/Client]
    F --> G[写入动态凭据与访问信息]
    G --> H[验证 OIDC 与登录]
```

## 1. 前置条件

- Kubernetes 控制面可用，执行安装的节点可执行 `kubectl`，并以 root 运行安装器。
- 明确选择 Keycloak 作为身份认证方案；如果使用已有集群的外部 OIDC，请不要部署内置 Keycloak。
- kube-apiserver 的 OIDC 参数与 Keycloak 配置一致，或已准备好外部 OIDC。

检查 OIDC 参数：

```bash
kdo-install apiserver-check -config kdo-install.yaml
```

需要与 Keycloak 保持一致的参数名称包括：

```text
--oidc-issuer-url=<KEYCLOAK_ISSUER_URL>
--oidc-client-id=<OIDC_CLIENT_ID>
--oidc-username-claim=preferred_username
--oidc-username-prefix=-
--oidc-groups-claim=groups
--oidc-groups-prefix=kdo:
```

`--oidc-ca-file` 不是强制项：未配置时使用系统根证书验证 TLS。Keycloak 使用集群私有 CA 或自签名证书时，应将 CA 文件分发到所有 Master 节点可读路径并配置 `--oidc-ca-file`；不要通过关闭 TLS 校验绕过证书问题。检查器只校验参数存在且一致，不检查 Keycloak 是否已经可连接；安装阶段 Keycloak 可能尚未部署。

## 2. 使用内置 Keycloak（可选方案）

在 `config init` 生成的安装配置中选择 Keycloak 身份方案，并将 OIDC 字段设置为实际 Keycloak 地址。字段名称和默认值以当前版本 `config init` 生成文件的注释为准，概念示例如下：

```yaml
spec:
  cluster:
    nodeIP: "10.255.1.31"
    domain: "kube-do.dev"
  oidc:
    # 使用实际 Keycloak 的 Issuer；Keycloak 通常包含 /realms/<realm>
    issuerURL: "https://<KEYCLOAK_HOST>/realms/kdo"
    clientID: "kdo"
    clientSecret: ""
  credentials:
    secretName: "kdo-credentials"
    bootstrap:
      # 初始管理员/演示用户密码留空时由安装器生成
      oidcClientSecret: ""
```

密码和 secret 留空时，安装器会自动生成并保存到：

```text
kubedo-system/kdo-credentials
```

已有 Secret 时通常复用原值，是否覆盖以安装器版本输出为准。所有实际地址、账号和密码请通过安装完成后的 `access-info` 查看，不要使用文档中的示例 NodePort 或固定管理员密码。

执行安装：

```bash
kdo-install install -config kdo-install.yaml -yes
```

选择并部署内置 Keycloak 时，安装器会自动完成：

1. 安装 NFS Provisioner 等存储依赖。
2. 部署 Keycloak（包括数据库等依赖）。
3. 配置或签发 Keycloak 访问证书。
4. 等待 Keycloak Admin API 就绪。
5. 等待目标 Realm 和 OIDC Client 初始化完成。
6. 同步 OIDC Client Secret 与 `kdo-credentials` 中的值。
7. 按配置创建或更新演示用户及动态密码（如启用）。
8. 将管理员密码、演示用户密码和访问地址写入 `/root/kdo-access-info.txt`。

Keycloak 首次启动需要初始化数据库和导入 Realm，镜像拉取慢时可能超过 5 分钟。默认等待时间以安装配置和输出为准，可通过配置或命令行调整：

```bash
kdo-install install -config kdo-install.yaml -timeout 30m -yes
```

## 3. 使用外部 OIDC 或已有 Keycloak

如果集群已经接入外部 SSO（例如已有的 Keycloak、Casdoor 或其他兼容 OIDC 的 Provider），可以跳过内置 Keycloak 部署。在安装配置中将 OIDC 指向外部身份提供商，并确保 kube-apiserver 使用同一套参数：

```yaml
spec:
  oidc:
    issuerURL: "https://sso.example.com/realms/kdo"
    clientID: "kdo"
    clientSecret: "由外部 OIDC 平台提供"
```

按当前安装器支持的跳过/禁用选项跳过内置 Keycloak，例如：

```bash
kdo-install install -config kdo-install.yaml -skip keycloak -yes
```

如果当前版本没有 `-skip` 选项，请执行 `kdo-install install --help` 查看对应参数，或在配置中选择外部 OIDC/禁用内置 Keycloak。

外部 OIDC 需要满足：

- `issuerURL` 可被所有 kube-apiserver 和 KDC/Console Pod 正常访问，证书受系统根证书或配置的 CA 信任。
- client 已配置正确的回调地址和 Client Secret。
- token 中包含 `preferred_username` 和 `groups` 声明。
- 用户组前缀与 `--oidc-groups-prefix` 一致，默认 `kdo:`。
- 如果需要 KDC 同步用户和组，请在 **管理 → 平台配置 → 身份认证** 中将用户同步 Provider 设置为对应的 Keycloak/外部 OIDC Provider，并确认用户、组和 Realm/组织配置正确。

使用外部 OIDC 时，安装器不会创建本地 Keycloak 用户，也不会修改外部平台的密码。访问信息文件中可能不包含本地 Keycloak 凭据或演示用户。

## 4. 访问 Keycloak

访问地址以 `access-info` 输出和安装配置为准，可以使用配置的 NodePort、Ingress 域名或已有入口；启用 Ingress 时通常为 `https://keycloak.<domain>`（实际名称以 Ingress 对象为准）。使用前需要配置 DNS 解析或客户端 hosts。

```bash
kdo-install access-info -config kdo-install.yaml
cat /root/kdo-access-info.txt
```

访问信息文件和 Secret 包含明文密码，权限应为 `0600`。如果启用了 Ingress，浏览器需信任对应 TLS 证书；证书由私有 CA 签发时请安装集群 CA，不要长期忽略证书警告。

## 5. 验证安装

检查组件状态：

```bash
kdo-install status -config kdo-install.yaml
kdo-install doctor -config kdo-install.yaml
kubectl -n kubedo-system get pods
```

检查 Keycloak 服务与发现文档（将地址替换为实际访问地址和 CA）：

```bash
kubectl -n kubedo-system get svc | grep keycloak
curl --cacert <CA_FILE> https://<KEYCLOAK_HOST>/realms/kdo/.well-known/openid-configuration
```

检查 OIDC 登录：

1. 打开 `access-info` 输出的 Console 地址。
2. 使用 Keycloak 中的管理员或普通用户账号登录。
3. 确认可以进入 KDO 控制台并看到对应项目角色和资源。

## 6. Keycloak Web 页面设置

如需调整登录主题、用户属性或客户端配置，可以登录 Keycloak 管理控制台（地址以 `access-info` 为准，通常是 `<Keycloak URL>/admin`）。管理员账号和密码保存在 `kdo-credentials` Secret 或 `access-info` 输出中。

KDO 使用以下关键值：

- Realm：`kdo`（可按安装配置修改）
- Client ID：`kdo`（可按安装配置修改）
- 用户名字段：`preferred_username`
- 用户组字段：`groups`
- 用户组前缀：`kdo:`

修改这些值会同时影响 Kubernetes 身份和 Console 登录，必须与 kube-apiserver 参数及平台配置保持一致。

### 从 Casdoor 或 Keycloak 迁移身份配置

KDO 默认使用 Casdoor。如果当前部署使用 Keycloak，或者需要从 Casdoor 切换到 Keycloak：

1. 确认目标身份提供商中的用户、组、Realm/组织和 OIDC 客户端已准备完成。
2. 在 **管理 → 平台配置 → 身份认证** 中更新 OIDC Issuer、Client ID、Client Secret、CA 文件和用户同步 Provider。
3. 确认 kube-apiserver 的 OIDC 参数与新 Provider 一致。
4. 按平台配置页面提示重启 Console 和 KDC，并验证管理员仍可登录。
5. 旧 Provider 中的本地用户和密码不会自动迁移；需要在新 Provider 中重新创建或同步用户，并清理旧 Provider 中不再使用的客户端和凭据。

## 7. 常见问题

### Keycloak 一直等待初始化

首次安装需要拉取镜像并初始化数据库。先确认 Pod 状态和日志：

```bash
kubectl -n kubedo-system get pods | grep keycloak
kubectl -n kubedo-system logs <keycloak-pod-name>
kdo-install doctor -config kdo-install.yaml
```

如果确认只是镜像拉取较慢，可调大超时；如果 Pod 报数据库或初始化错误，应先根据 `doctor` 和日志修复，不要反复增加超时。

### 浏览器提示证书不受信任

内置 Keycloak 通常使用集群 CA 签发的证书。请将对应 CA 加入客户端信任，或替换为受信任证书；不要通过关闭浏览器 TLS 校验或配置 `curl -k` 长期绕过。

### 外部 OIDC 登录失败

确认：

- kube-apiserver 与 KDO 平台配置中的 Issuer、Client ID、Client Secret 完全一致。
- `--oidc-username-claim=preferred_username`。
- `--oidc-groups-prefix=kdo:` 与用户组声明一致。
- CA 文件在 Console、KDC 和 Master 节点均可读；留空时使用系统根证书。
- 外部平台返回的 groups 与 KDO 项目组命名一致。

## 继续安装 KDO 平台组件

Keycloak 就绪后，可以继续执行完整安装：

```bash
kdo-install install -config kdo-install.yaml -yes
```

重复执行同一命令通常可安全续跑，安装器会跳过已安装的 Helm Release，并继续安装 Harbor、Tekton、Prometheus、Logging、Console 等组件。生产环境升级前请先备份并查看升级计划。
