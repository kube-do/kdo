---
title: "版本兼容性"
description: "说明 KDO 平台与 Kubernetes、Casdoor/PostgreSQL（默认）、Keycloak（可选）、Tekton、Harbor 等组件的兼容性判断方法、版本矩阵来源及升级检查流程。"
sidebar_position: 3
doc_type: reference
audience: [developer, admin]
owner: docs-team
last_reviewed: 2026-12-22
status: stable
---

本页说明如何判断 KDO 文档、平台版本和依赖组件是否兼容。具体支持版本矩阵不在本页硬编码，应以目标版本的发布说明、部署资源仓库中的 `release.yaml` / `versions.env`、安装器内置版本清单以及 `kdo-install` 的校验结果为准。

## 版本矩阵与确认来源

| 来源 | 内容 | 用途 |
|---|---|---|
| 发布说明 | 平台版本变更、弃用项、已知问题和升级注意事项 | 判断目标版本行为差异和升级要求 |
| `release.yaml` / `versions.env` | KDO 组件版本、第三方组件与可选组件的冻结基线 | 确认当前发布版本实际包含的组件版本 |
| `kdo-install version` | 安装器自身版本 | 确认安装器与目标平台版本匹配 |
| `kdo-install apiserver-check` | OIDC 参数一致性检查 | 确认身份认证配置兼容 |
| `kdo-install status` / `doctor` | 安装状态与健康诊断 | 升级前后确认环境与组件是否满足要求 |

不要在文档中硬编码猜测 Kubernetes、Casdoor、PostgreSQL、Keycloak、Tekton 或 Harbor 的具体版本号；需要版本范围时，查看对应发布版本的发布说明、`release.yaml` 和安装器校验输出。

## 版本维度

| 维度 | 说明 | 确认方式 |
| --- | --- | --- |
| KDO 平台 | Console、KDC、PAC、安装器 | 发布说明、`kdo-install version`、`release.yaml` |
| Kubernetes | API 版本、kubelet、etcd、CNI、CSI | `kubectl version`、`kubectl get node`、安装器预检 |
| 身份认证（默认） | Casdoor + PostgreSQL、OIDC Issuer/Client、用户与组同步 | `kdo-install apiserver-check`、`kdo-install status`、`kdo-install doctor`、平台配置 |
| 身份认证（可选） | Keycloak Realm/Client 或外部 OIDC Provider | 对应 Provider 配置、`kdo-install apiserver-check` |
| 流水线 | Tekton、Pipelines as Code、Shipwright | `kubectl get pod -n tekton-pipelines`、发布说明 |
| 镜像仓库 | Harbor、项目、机器人账号 | Harbor 版本页和登录测试 |
| 可观测性 | Prometheus、Grafana、LokiStack/Loki | Pod 镜像 tag、Grafana 关于页、平台配置 |
| 存储 | StorageClass、CSI、NFS | `kubectl get storageclass`、PVC 绑定 |

## 文档适用版本

当前文档站不使用逐页 `applies_to` frontmatter 字段标注版本；页面默认描述当前发布版本的行为。

- 指南类页面以当前发布版本为准，组件差异会在正文中说明。
- 参考手册和发布说明会随版本更新；如果页面描述与当前发布版本不一致，以对应版本的发布说明、部署资源中的 `release.yaml` 和实际组件版本为准。
- 升级后如果页面描述与界面不一致，请先查看发布说明并按实际环境核对，再提交文档修正。

## Kubernetes 兼容性

- 控制面与 kubelet 的版本偏差遵循 Kubernetes 官方支持的 skew 策略。
- 升级 Kubernetes 前先确认 CSI、CNI、Ingress Controller 和 KDO 组件支持目标版本，可参考目标发布版本的 `release.yaml` 和 Kubekey 安装说明。
- 不要跨多个次版本直接升级；按 Kubernetes 官方升级路径逐级升级。
- 升级后检查 CRD、准入 Webhook、Aggregated APIServer 和存储插件。

## 身份认证兼容性

KDO 当前默认使用 **Casdoor + PostgreSQL** 作为身份与数据方案；Keycloak 和已有外部 OIDC 作为可选方案保留。

- 无论使用哪种方案，`kube-apiserver` 的 `--oidc-issuer-url`、`--oidc-client-id`、`--oidc-username-claim=preferred_username`、`--oidc-username-prefix=-`、`--oidc-groups-claim=groups`、`--oidc-groups-prefix=kdo:` 必须与 Console、KDC 和身份提供商配置一致。
- 使用 **Casdoor（默认）**：确认 Console/KDC 平台配置中的 OIDC Issuer、Client ID、Client Secret、CA 文件与 Casdoor 应用配置一致；Casdoor 与 PostgreSQL 数据属于关键状态，升级和迁移前应备份。
- 使用 **Keycloak（可选）**：Keycloak 的 Issuer 通常包含 `/realms/<realm>`，必须与 `--oidc-issuer-url` 完全一致；确认 Realm、Client、用户组声明和用户同步 Provider。
- 使用 **外部 OIDC**：确认外部 Provider 的 Issuer、回调地址、Client、CA、`preferred_username`/`groups` 声明及组前缀符合 KDO 要求，并在 **管理 → 平台配置 → 身份认证** 中选择对应的用户同步 Provider。
- 更换身份提供商域名或证书后，需要同步更新 kube-apiserver、Console 和 KDC 配置并重启相关组件。
- OIDC 对系统时间敏感，节点时间偏差会导致登录失败。
- 私有 CA 必须通过 `--oidc-ca-file` 和 Console/KDC 可读的 CA 文件显式配置，不能通过关闭 TLS 校验绕过。

参考：[安装 KDO 平台](/docs/install/kdo/)、[安装 Keycloak（可选）](/docs/install/keycloak/)、[平台配置](/docs/admin/platform-config/)。

## 流水线与镜像仓库

- Tekton、PAC 和 KDO 组件版本需要一起升级；不要只升级其中一个组件。
- 升级 PAC 前确认 Repository CR、Webhook、Secret 和 PipelineRun 模板兼容。
- Harbor 升级前确认机器人账号、项目配额、扫描策略和镜像保留策略。
- 构建节点需要能访问 Git 仓库、Harbor 和依赖镜像源。

参考：[Pipelines as Code](/docs/developer/delivery/pac/)、[流水线](/docs/developer/delivery/pipelines/)、[镜像构建](/docs/developer/applications/image-builds/)。

## 升级路径

1. 阅读目标版本发布说明和本页，确认目标版本的支持矩阵与已知问题。
2. 检查当前状态并诊断：`kdo-install version`、`kdo-install status -config kdo-install.yaml`、`kdo-install doctor -config kdo-install.yaml`；如有修复需求，先按诊断结果评估并在备份后处理。
3. 完成[备份与恢复](/docs/admin/maintenance/backup-restore/)中的备份：etcd、CRD/RBAC、Console/KDC 平台配置与 Secret、Casdoor/Keycloak 身份数据、PostgreSQL、Harbor、Prometheus/Grafana、Loki 日志和持久性卷数据。
4. 执行 `kdo-install upgrade -config kdo-install.yaml --plan`，确认组件变更范围和第三方组件冻结策略。
5. 在维护窗口内执行升级，按[升级与回滚](/docs/admin/maintenance/upgrade/)验证。
6. 升级后再次执行 `kdo-install status`、`kdo-install doctor` 和必要的 `apiserver-check`，验证组件、登录和业务入口；异常时按备份回滚。
7. 如果跨多个版本，按发布说明要求逐版本升级，不直接跳到最新版本。

### 兼容性、检查与备份的关系

| 环节 | 作用 | 与升级的关系 |
|---|---|---|
| 版本兼容性判断（本页 + 发布说明 + `release.yaml`） | 确认目标版本与 Kubernetes、身份组件、流水线、Harbor 和存储是否匹配 | 升级前的前置判断 |
| `kdo-install status` | 查看安装状态、组件状态和当前版本 | 升级前记录基线，升级后确认收敛 |
| `kdo-install doctor` | 检查配置、主机环境、依赖和组件健康并给出诊断建议 | 升级前发现问题，升级后验证健康 |
| 备份与恢复 | 备份 etcd、CRD、Secret、数据库、身份数据和持久性卷数据 | 升级/修复前的回滚保障，不能省略 |
| `kdo-install repair` | 在确认诊断结果并备份后修复安装器管理的资源偏差 | 解决诊断发现的问题，避免带病升级 |

## 兼容性判断清单

- [ ] KDO 安装器版本与目标版本一致。
- [ ] 已确认目标版本 `release.yaml` 中的组件基线，未编造或假设具体版本号。
- [ ] Kubernetes 在支持范围内，且未跨多个次版本升级。
- [ ] 默认 Casdoor + PostgreSQL 或可选 Keycloak/外部 OIDC 的 Issuer、Client ID/Secret、回调、CA 和 claim 与 apiserver/Console/KDC 一致。
- [ ] Tekton、PAC、Shipwright、Harbor 版本与 KDO 版本匹配。
- [ ] StorageClass、CSI、Ingress Controller 支持目标 Kubernetes。
- [ ] 已执行 `kdo-install status` / `doctor` 并完成备份，已准备回滚方案。
- [ ] 发布说明中的已知问题已评估。

## 相关文档

- [发布说明](/docs/release-notes/)
- [安装 KDO 平台](/docs/install/kdo/)
- [安装 Keycloak（可选）](/docs/install/keycloak/)
- [升级与回滚](/docs/admin/maintenance/upgrade/)
- [备份与恢复](/docs/admin/maintenance/backup-restore/)
- [安全基线](/docs/admin/maintenance/security/)
- [排障索引](/docs/reference/troubleshooting/)
