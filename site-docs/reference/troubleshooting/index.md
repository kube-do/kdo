---
title: "排障索引"
description: "按现象快速定位安装、登录与 OIDC、构建、部署、访问、存储和可观测性问题，并汇总常用诊断命令。"
sidebar_position: 4
doc_type: reference
audience: [developer, admin]
owner: docs-team
last_reviewed: 2026-12-22
status: stable
---

本页按“看到的现象”组织排障入口。先确认影响范围，再收集事件、日志和配置，避免直接修改生产资源。

## 通用排查步骤

1. **确认范围**：单个应用、单个环境、单个命名空间，还是整个集群。
2. **确认时间点**：最近是否有发布、升级、配置变更、证书轮换或容量变化。
3. **看事件**：`kubectl get event -A --sort-by=.lastTimestamp`，或控制台 **观察 → 事件**（管理员也可在 **主页 → 事件** 查看）。
4. **看状态**：Pod、Deployment、PVC、Ingress、PipelineRun 的 conditions 和 events。
5. **看日志**：应用日志、控制器日志、Ingress Controller 日志、节点日志；聚合日志在 **观察 → 聚合日志**（需启用日志组件）。
6. **看诊断信息**：平台安装环境先运行 `kdo-install status` 和 `kdo-install doctor`，收集安装器输出的诊断建议。
7. **最小复现**：用测试应用或测试命名空间复现，避免影响生产。
8. **记录与回滚**：保留现场，必要时按备份回滚。

## 按现象查找

| 现象 | 优先检查 | 文档 |
| --- | --- | --- |
| 安装失败、镜像拉取失败 | 镜像仓库、网络、节点、存储；先查看安装器输出 | [离线安装](/docs/install/offline/)、[安装 KDO](/docs/install/kdo/) |
| 无法登录、OIDC 报错 | 身份方案（默认 Casdoor + PostgreSQL，可选 Keycloak 或外部 OIDC）、Issuer、Client ID/Secret、回调、CA、系统时间；见下方登录排查 | [安装 KDO](/docs/install/kdo/)、[平台配置](/docs/admin/platform-config/)、[安装 Keycloak（可选）](/docs/install/keycloak/) |
| 没有权限、看不到项目 | RBAC、项目成员、命名空间绑定 | [RBAC](/docs/admin/access-control/rbac/)、[用户管理](/docs/admin/access-control/) |
| 创建应用失败 | Git 仓库、令牌、分支、模板 | [创建 Git 应用](/docs/developer/applications/git/) |
| 流水线没有触发 | Webhook、Repository、PAC 控制器 | [PAC](/docs/developer/delivery/pac/)、[PAC 排障](/docs/developer/delivery/pac/manage/troubleshooting/) |
| 流水线一直 Running | Pod、Task、PVC、镜像拉取 | [流水线](/docs/developer/delivery/pipelines/)、[PipelineRun](/docs/developer/delivery/pac/repository-and-pipelinerun/pipelinerun/) |
| 构建成功但部署失败 | GitOps 写回、部署 PipelineRun、目标集群 | [持续交付](/docs/developer/best-practices/continuous-delivery/) |
| Pod Pending / CrashLoop / OOM | 调度、镜像、探针、资源限制 | [Pod](/docs/developer/workloads/pods/) |
| 服务访问 404/502/503 | Service、Endpoints、Ingress、证书 | [Service](/docs/developer/network-storage/service/)、[Ingress](/docs/developer/network-storage/ingress/) |
| PVC Pending、挂载失败 | StorageClass、CSI、容量、访问模式 | [PVC](/docs/developer/network-storage/pvc/)、[存储](/docs/admin/storage/) |
| 没有监控、日志或告警 | 采集组件、数据源、通知渠道、组件是否启用 | [监控](/docs/observability/monitoring/)、[日志](/docs/observability/logging/)、[告警](/docs/observability/alerting/) |
| 终端无法连接 | kubeconfig、代理、Pod 状态 | [终端](/docs/developer/dev-environments/terminal/) |
| 升级后异常 | 组件版本、配置、数据迁移 | [升级与回滚](/docs/admin/maintenance/upgrade/)、[版本兼容性](/docs/reference/compatibility/) |
| 安装器状态或健康异常 | 安装状态、主机环境、组件健康 | [安装 KDO](/docs/install/kdo/)、下方常用命令 |

## 登录与 OIDC 排查

KDO 当前默认使用 **Casdoor + PostgreSQL** 作为身份与数据方案；**Keycloak** 和已有外部 OIDC 是可选方案。先确认当前部署采用哪种方案，再按对应路径排查。

### 通用检查

1. 通过 `kdo-install access-info -config kdo-install.yaml` 或 `/root/kdo-access-info.txt` 获取当前实例的实际 Console 地址和身份提供商地址，不要使用固定端口或旧地址。
2. 确认访问的 Console 地址、浏览器时间与服务器时间正常；OIDC 对时间偏差敏感。
3. 核对 Console/KDC 平台配置与 kube-apiserver 的 OIDC 参数是否一致：

```bash
kdo-install apiserver-check -config kdo-install.yaml
```

需要一致的参数包括 Issuer URL、Client ID、Client Secret、`preferred_username` 用户名声明、`groups` 组声明和组前缀 `kdo:`；可选 `--oidc-ca-file` 必须指向 Console、KDC 和所有 Master 节点都可读的 CA 文件，未配置时使用系统根证书，不要通过关闭 TLS 校验绕过。

4. 查看 Console、KDC、身份提供商 Pod 状态与日志；先运行 `kdo-install status`、`kdo-install doctor` 查看诊断结果。

### 默认 Casdoor + PostgreSQL

- 确认 Console 跳转的 Casdoor 地址与实际部署的 Casdoor 应用配置一致，Issuer、Client ID、Client Secret 和回调地址匹配。
- 确认 Casdoor 中用户、组织和应用配置正确，用户已被同步到 KDO；平台配置中的用户同步 Provider 指向 Casdoor。
- 管理员初始凭据由安装器生成并保存在 `kubedo-system/kdo-credentials` Secret 及访问信息文件中；如果凭据丢失，不要猜测固定密码，检查 Secret 或重新生成/重置前先备份。
- 如果 Casdoor 或 PostgreSQL 初始化慢，检查 Pod 状态和后端存储；可参阅[安装 KDO 平台](/docs/install/kdo/)中的 Casdoor/PostgreSQL 常见问题。

### 可选 Keycloak

- 仅在明确启用 Keycloak 方案的部署中排查；确认 Keycloak Realm、Client 和 Issuer 与配置一致，Issuer 通常包含 `/realms/<realm>`。
- 确认 kube-apiserver 的 `--oidc-issuer-url` 与 Keycloak Issuer 完全一致，`--oidc-client-id` 与 Keycloak Client ID 一致。
- 确认用户组声明为 `groups` 且组前缀符合 `kdo:` 约定；检查 Keycloak 用户、组和客户端作用域配置。
- Keycloak 管理控制台地址、管理员账号和密码以安装器输出的 `access-info` 或 `kdo-credentials` Secret 为准。

### 外部 OIDC

- 确认外部 OIDC Provider 的 Issuer、Client ID、Client Secret、回调地址和 CA 配置与 Console/KDC/kube-apiserver 一致。
- 确认 Token 包含 `preferred_username` 和 `groups` 声明，组名符合 KDO 组前缀映射约定。
- 在 **管理 → 平台配置 → 身份认证** 中确认 OIDC Issuer/Client/Secret/CA 及用户同步 Provider 是否正确；外部 OIDC 不会自动创建本地 Keycloak/Casdoor 用户。
- 修改身份配置后按页面提示重启 Console 和 KDC，并验证管理员仍能登录。

### 登录失败常用操作

```bash
# 查看安装与身份配置
kdo-install status -config kdo-install.yaml
kdo-install doctor -config kdo-install.yaml
kdo-install apiserver-check -config kdo-install.yaml

# 查看相关组件日志（命名空间以实际部署为准）
kubectl get pod -n kubedo-system
kubectl logs -n kubedo-system deploy/kdc-controller-manager
```

如无法登录但集群内仍有管理员权限，先检查平台配置和 OIDC 参数，避免直接删除身份数据；如需修复安装器管理资源，先备份配置、CRD、Secret 和数据库，再按诊断结果评估是否执行 `kdo-install repair`。

## 常用命令

```bash
# 安装器状态与诊断
kdo-install status -config kdo-install.yaml
kdo-install doctor -config kdo-install.yaml
kdo-install access-info -config kdo-install.yaml
kdo-install apiserver-check -config kdo-install.yaml

# 仅在备份并确认诊断结果后修复安装器管理的资源偏差
kdo-install repair -config kdo-install.yaml

# 节点和 Pod
kubectl get node
kubectl get pod -A -o wide
kubectl describe pod <pod> -n <namespace>
kubectl logs <pod> -n <namespace> --previous

# 事件
kubectl get event -A --sort-by=.lastTimestamp

# 工作负载与存储
kubectl get deploy,statefulset,pvc,ingress -n <namespace>
kubectl describe pvc <pvc> -n <namespace>

# KDO 组件
kubectl get pod -n kubedo-system
kubectl logs -n kubedo-system deploy/kdc-controller-manager
kubectl get repository,pipelinerun -A
```

:::warning

`kdo-install repair` 会修改安装器管理的配置或资源。执行前先阅读 `kdo-install doctor` 结果，备份配置、CRD、Secret、身份数据和数据库，并确认影响范围；生产环境建议在维护窗口执行。

:::

## 收集信息

提交问题或请求支持时，至少提供：

- 发生时间和时区。
- 影响范围：用户、项目、环境、应用或集群。
- 复现步骤和预期结果。
- 相关资源的 YAML（脱敏）。
- Pod 事件、容器日志和控制器日志。
- `kdo-install version`、`kdo-install status`、`kdo-install doctor` 输出（脱敏）。
- 最近变更：发布、升级、配置、证书、网络或配额。
- 已尝试的规避方式和结果。

不要在工单或聊天中粘贴明文密码、token、私钥和完整 Secret。

## 相关文档

- [事件](/docs/observability/events/)
- [日志](/docs/observability/logging/)
- [监控与告警](/docs/observability/monitoring/)
- [安装 KDO 平台](/docs/install/kdo/)
- [安装 Keycloak（可选）](/docs/install/keycloak/)
- [平台配置](/docs/admin/platform-config/)
- [版本兼容性](/docs/reference/compatibility/)
- [升级与回滚](/docs/admin/maintenance/upgrade/)
- [备份与恢复](/docs/admin/maintenance/backup-restore/)
