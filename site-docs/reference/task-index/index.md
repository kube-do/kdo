---
title: "任务索引"
description: "按开发者、管理员和常见问题三条路径，汇总 KDO 文档中的安装、应用交付、工作负载、运维诊断和排障入口。"
sidebar_position: 5
doc_type: reference
audience: [developer, admin]
owner: docs-team
last_reviewed: 2026-12-22
status: stable
---

本页按“我要做什么”组织文档入口。第一次使用建议从[快速开始](/docs/quick-start/)开始。

## 开发者

| 任务 | 入口 |
| --- | --- |
| 部署第一个应用 | [快速开始](/docs/quick-start/) |
| 创建 Git 应用 | [创建 Git 应用](/docs/developer/applications/git/) |
| 使用语言模板 | [语言模板](/docs/developer/applications/languages/) |
| 使用 Helm 或手动镜像 | [Helm 应用](/docs/developer/applications/helm/)、[手动镜像](/docs/developer/applications/manual-image/) |
| 配置流水线 | [流水线](/docs/developer/delivery/pipelines/)、[Pipelines as Code](/docs/developer/delivery/pac/) |
| 查看构建和发布历史 | [应用管理](/docs/developer/applications/) |
| 查看工作负载 | [工作负载](/docs/developer/workloads/) |
| 扩缩容、健康检查、资源限制 | [工作负载操作](/docs/developer/workload-operations/) |
| 创建服务和路由 | [Service](/docs/developer/network-storage/service/)、[Ingress](/docs/developer/network-storage/ingress/) |
| 挂载存储 | [PVC](/docs/developer/network-storage/pvc/) |
| 使用配置和 Secret | [配置管理](/docs/developer/configuration/) |
| 使用终端和云开发环境 | [终端](/docs/developer/dev-environments/terminal/)、[云开发环境](/docs/developer/dev-environments/che/) |
| 查看监控、日志和事件 | [观察（可观测性）](/docs/observability/) |
| 使用云原生 AI 助手排障 | [云原生AI助手](/docs/developer/ai-assistant/) |
| 排查应用问题 | [排障索引](/docs/reference/troubleshooting/) |

## 管理员

| 任务 | 入口 |
| --- | --- |
| 安装 Kubernetes 与 KDO（默认 Casdoor + PostgreSQL） | [安装与升级](/docs/install/)、[安装 KDO 平台](/docs/install/kdo/) |
| 可选安装 Keycloak 身份提供商 | [安装 Keycloak（可选）](/docs/install/keycloak/) |
| 离线安装 | [离线安装](/docs/install/offline/) |
| 配置平台参数与身份认证 | [平台配置](/docs/admin/platform-config/) |
| 管理集群和节点 | [集群](/docs/admin/clusters/) |
| 管理命名空间和配额 | [命名空间](/docs/admin/namespaces/) |
| 管理 Gateway API 网关和路由 | [Gateway API 网关与路由](/docs/admin/networking/gateway-api/) |
| 管理用户、组和权限 | [权限管理](/docs/admin/access-control/) |
| 管理存储 | [存储](/docs/admin/storage/) |
| 管理证书 | [证书管理](/docs/admin/maintenance/certificates/) |
| 配置通知渠道与规则 | [通知中心](/docs/admin/notifications/) |
| 配置监控和告警 | [监控](/docs/observability/monitoring/)、[告警配置](/docs/observability/alerting/)、[仪表盘](/docs/observability/dashboards/) |
| 检查安装状态与健康诊断 | [安装 KDO 平台](/docs/install/kdo/)、[排障索引](/docs/reference/troubleshooting/) |
| 修复安装器管理的资源偏差 | [安装 KDO 平台](/docs/install/kdo/)、[排障索引](/docs/reference/troubleshooting/) |
| 接管已有 KDO 部署 | [安装 KDO 平台](/docs/install/kdo/) |
| 升级平台 | [升级与回滚](/docs/admin/maintenance/upgrade/) |
| 备份和恢复 | [备份与恢复](/docs/admin/maintenance/backup-restore/) |
| 安全复核 | [安全基线](/docs/admin/maintenance/security/) |
| 判断版本兼容性 | [版本兼容性](/docs/reference/compatibility/) |

## 按问题查找

| 问题 | 入口 |
| --- | --- |
| 安装失败 | [安装 KDO](/docs/install/kdo/)、[离线安装](/docs/install/offline/)、[排障索引](/docs/reference/troubleshooting/) |
| 登录失败、OIDC 报错 | [快速入门](/docs/quick-start/)（默认 Casdoor + PostgreSQL）；[安装 KDO 平台](/docs/install/kdo/)、[平台配置](/docs/admin/platform-config/)；使用可选 Keycloak 时见[安装 Keycloak（可选）](/docs/install/keycloak/)；外部 OIDC 排查见[排障索引](/docs/reference/troubleshooting/) |
| 诊断状态或组件异常 | 执行 `kdo-install status`、`kdo-install doctor`；说明见[安装 KDO 平台](/docs/install/kdo/)、[排障索引](/docs/reference/troubleshooting/) |
| 修复安装偏差或配置漂移 | 备份并确认诊断结果后执行 `kdo-install repair`；说明见[安装 KDO 平台](/docs/install/kdo/) |
| 没有权限 | [RBAC](/docs/admin/access-control/rbac/) |
| 构建失败 | [流水线](/docs/developer/delivery/pipelines/)、[PAC 排障](/docs/developer/delivery/pac/manage/troubleshooting/) |
| Pod 异常 | [Pod](/docs/developer/workloads/pods/) |
| 访问异常 | [Service](/docs/developer/network-storage/service/)、[Ingress](/docs/developer/network-storage/ingress/) |
| Gateway API 访问异常 | [Gateway API 网关与路由](/docs/admin/networking/gateway-api/) |
| 存储异常 | [PVC](/docs/developer/network-storage/pvc/)、[存储](/docs/admin/storage/) |
| 告警没有发送 | [告警配置](/docs/observability/alerting/)、[通知中心](/docs/admin/notifications/) |
| 升级后异常 | [升级与回滚](/docs/admin/maintenance/upgrade/)、[版本兼容性](/docs/reference/compatibility/) |

## 相关文档

- [快速开始](/docs/quick-start/)
- [术语表](/docs/reference/glossary/)
- [参考手册](/docs/reference/)
- [排障索引](/docs/reference/troubleshooting/)
- [贡献指南](/docs/contributing/)
