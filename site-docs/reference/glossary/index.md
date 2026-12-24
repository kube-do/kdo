---
title: "术语表"
description: "汇总 KDO 平台、应用交付、运行时、网络存储、访问控制与可观测性中的常用术语和参考链接。"
sidebar_position: 2
doc_type: reference
audience: [developer, admin]
owner: docs-team
last_reviewed: 2026-12-22
status: stable
---

本页汇总 KDO 文档中反复出现的术语。第一次阅读某个页面时，可以先在这里确认对象之间的关系。

## 平台模型

| 术语 | 说明 | 参考 |
|---|---|---|
| **KDO** | 面向 Kubernetes 的智能云原生平台，提供项目管理、应用交付、可观测性和多集群管理能力；默认使用 Casdoor + PostgreSQL。 | [架构概览](/docs/architecture/) |
| **AppProject** | KDO 的项目模型，通常对应一个业务线或一组应用，并映射到一个或多个命名空间。 | [项目](/docs/developer/projects/) |
| **环境（AppEnv）** | 项目内的运行环境，例如 `dev`、`test`、`prod`，每个环境通常对应一个命名空间。 | [项目](/docs/developer/projects/) |
| **应用（Application）** | 项目环境中的部署单元，包含镜像、工作负载、服务、路由等资源。 | [创建 Git 应用](/docs/developer/applications/git/) |
| **命名空间（Namespace）** | Kubernetes 的资源隔离边界，KDO 用项目和环境组织命名空间。 | [命名空间](/docs/admin/namespaces/) |
| **平台配置** | Console、PAC、KDC 共用的平台级配置，主要存放在 `kubedo-system/console` ConfigMap。 | [平台配置](/docs/admin/platform-config/) |

## 应用交付

| 术语 | 说明 | 参考 |
|---|---|---|
| **Repository** | PAC 监听 Git 仓库的配置对象，定义仓库地址、分支、事件和流水线来源。 | [Repository 配置](/docs/developer/delivery/pac/repository-and-pipelinerun/repository/) |
| **PAC（Pipelines as Code）** | 把 Git 事件转换为 Tekton PipelineRun 的控制器，负责 Webhook、事件匹配和状态回写。 | [PAC 概览](/docs/developer/delivery/pac/) |
| **Pipeline** | Tekton 的流水线定义，由多个 Task 组成。 | [标准流水线](/docs/developer/delivery/pipelines/standard-pipeline/) |
| **PipelineRun** | Pipeline 的一次执行实例，记录本次运行的参数、状态和结果。 | [PipelineRun 配置](/docs/developer/delivery/pac/repository-and-pipelinerun/pipelinerun/) |
| **Task** | Tekton 的最小执行单元，通常对应一个构建、测试或部署步骤。 | [Tekton 资源对象](/docs/developer/delivery/pipelines/#tekton的资源对象) |
| **ApprovalTask** | KDO 提供的人工审批节点，插入 PipelineRun 后阻塞执行，等待审批人批准或拒绝。 | [审批任务](/docs/developer/delivery/pipelines/approval-task/) |
| **GitOps 写回** | 构建完成后把新镜像或清单元数据写回 Git 仓库，再由 PAC 触发部署。 | [持续交付](/docs/developer/best-practices/continuous-delivery/) |
| **语言模板** | 创建 Git 应用时由用户在表单中显式选择的开发语言、版本和模板组合，用于生成示例代码、Dockerfile、部署清单和流水线配置；当前流程不会根据仓库构建文件自动识别语言。 | [语言应用](/docs/developer/applications/languages/) |

## 运行时与基础设施

| 术语 | 说明 | 参考 |
|---|---|---|
| **Pod（容器组）** | Kubernetes 的最小调度单元，一个 Pod 可包含一个或多个容器，共享网络和存储。 | [容器组](/docs/developer/workloads/pods/) |
| **Deployment** | 无状态应用的工作负载控制器，负责副本数、滚动更新和回滚。 | [无状态应用](/docs/developer/workloads/deployments/) |
| **StatefulSet** | 有状态应用的工作负载控制器，为每个副本保留稳定的网络标识和存储。 | [有状态应用](/docs/developer/workloads/statefulsets/) |
| **DaemonSet** | 在每个或指定节点上运行一个 Pod 的工作负载，常用于日志、监控和网络组件。 | [守护进程集](/docs/admin/workloads/daemonsets/) |
| **Job / CronJob** | 一次性任务和定时任务的工作负载。 | [任务](/docs/developer/workloads/jobs/) |
| **HPA** | Horizontal Pod Autoscaler，根据 CPU、内存或自定义指标调整副本数。 | [HPA](/docs/developer/workload-operations/hpa/) |
| **Service** | 为一组 Pod 提供稳定访问入口和负载均衡。 | [服务](/docs/developer/network-storage/service/) |
| **Ingress** | 把集群外部 HTTP/HTTPS 请求路由到 Service 的资源。 | [路由](/docs/developer/network-storage/ingress/) |
| **Gateway API** | Kubernetes 的网络扩展 API，通过 GatewayClass、Gateway、HTTPRoute 等资源管理网关和路由；KDO 在控制台提供 Gateway API 资源的创建与管理入口。 | [Gateway API 网关与路由](/docs/admin/networking/gateway-api/) |
| **PV** | PersistentVolume，持久性卷，集群中由管理员或存储系统提供的存储资源。 | [存储](/docs/admin/storage/) |
| **PVC** | PersistentVolumeClaim，持久性卷声明，应用对存储资源的申请，通过 StorageClass 动态或静态绑定持久性卷。 | [持久性卷声明](/docs/developer/network-storage/pvc/) |
| **StorageClass** | 定义存储供应方式和参数的模板，持久性卷声明（PVC）通过它动态申请持久性卷（PV）。 | [存储](/docs/admin/storage/) |

## 访问与控制

| 术语 | 说明 | 参考 |
|---|---|---|
| **KDC** | KDO 的平台控制面 Operator，负责把 AppProject/AppEnv 落成命名空间、RBAC、Harbor 项目和部署凭据。 | [Operator](/docs/admin/operators/) |
| **KdcCertificate** | 自动维护 Ingress TLS 证书的 CRD，可按集群和命名空间分发和替换证书。 | [证书管理](/docs/admin/maintenance/certificates/) |
| **RBAC** | 基于角色的访问控制，KDO 把平台角色映射到 Kubernetes RoleBinding/ClusterRoleBinding。 | [权限管理](/docs/admin/access-control/rbac/) |
| **Casdoor** | KDO 当前默认的 OIDC 身份提供商，与 PostgreSQL 配合提供登录、用户和组管理；安装器生成初始凭据并保存到凭据 Secret。 | [安装 KDO 平台](/docs/install/kdo/)、[快速入门](/docs/quick-start/) |
| **PostgreSQL** | KDO 当前默认的关系型数据组件，用于存储身份与平台相关数据；升级、迁移和恢复前应纳入备份范围。 | [安装 KDO 平台](/docs/install/kdo/)、[架构概览](/docs/architecture/) |
| **Keycloak（可选）** | KDO 支持的可选 OIDC 身份提供商，适合已有 Keycloak Realm 或明确选择 Keycloak 的部署；不再作为新安装的唯一默认方案。 | [安装 Keycloak（可选）](/docs/install/keycloak/) |
| **外部 OIDC** | 接入已有的兼容 OpenID Connect 身份提供商（如已有 Keycloak、Casdoor 或其他 OIDC Provider），需配置一致的 Issuer、Client ID/Secret、回调地址、CA 和用户同步 Provider。 | [安装 Keycloak（可选）](/docs/install/keycloak/)、[平台配置](/docs/admin/platform-config/) |
| **OIDC** | OpenID Connect，KDO 通过 OIDC 完成 Console 登录和 Kubernetes API 身份认证；默认由 Casdoor 提供，Keycloak 或外部 OIDC 可作为可选方案接入。 | [安装 KDO 平台](/docs/install/kdo/)、[安装 Keycloak（可选）](/docs/install/keycloak/) |
| **命令行终端** | 运行在集群内的浏览器终端，继承 KDO 账号权限，预装常用命令行工具。 | [命令行终端](/docs/developer/dev-environments/terminal/cloudshell/) |
| **本地终端** | 在本地机器使用 `oc` 登录集群的终端模式，凭据写入本地 kubeconfig。 | [本地终端](/docs/developer/dev-environments/terminal/localshell/) |
| **Harbor** | 平台使用的镜像仓库，KDC 会为项目创建 Harbor 项目和机器人账号。 | [应用镜像](/docs/developer/applications/) |

## 可观测性与智能运维

| 术语 | 说明 | 参考 |
|---|---|---|
| **观察** | KDO Console 左侧菜单，统一提供警报/监控告警、指标、仪表板、目标、告警配置、PrometheusRule 规则、聚合日志等入口；开发者还可在当前项目环境中查看事件。 | [可观测性概览](/docs/observability/) |
| **事件（Event）** | Kubernetes 记录资源状态变化的资源对象，Console 在 **观察 → 事件** 和资源详情页事件标签中展示；默认保留时间由 `event-ttl` 控制（当前默认 24 小时）。 | [事件](/docs/observability/events/) |
| **通知中心** | KDO 平台的通知管理能力，维护企业微信、钉钉、飞书、Webhook 等通知渠道、规则、平台公告和投递记录。 | [通知中心](/docs/admin/notifications/) |
| **云原生AI助手** | KDO Console 中结合对话、资源对象或告警上下文提供 Kubernetes 排障建议的 AI 助手；需要管理员配置模型提供商和凭据后使用。 | [云原生AI助手](/docs/developer/ai-assistant/)、[管理员配置](/docs/admin/ai-assistant/) |

## 安装与诊断工具

| 术语 | 说明 | 参考 |
|---|---|---|
| **Adopt（接管）** | `kdo-install adopt` 用于将已有 KDO 资源或存量部署纳入安装器管理；执行前应备份配置、CRD、Secret 和数据库，并通过评估/计划确认影响范围，避免用全新安装覆盖现有资源。 | [安装 KDO 平台](/docs/install/kdo/) |
| **Doctor（诊断）** | `kdo-install doctor` 检查安装配置、主机环境、依赖和组件健康状态并输出诊断建议，常用于安装后验证和故障排查。 | [安装 KDO 平台](/docs/install/kdo/)、[排障索引](/docs/reference/troubleshooting/) |
| **Repair（修复）** | `kdo-install repair` 在阅读诊断结果并完成备份后，修复安装器管理的配置或资源偏差；执行前应确认影响范围。 | [安装 KDO 平台](/docs/install/kdo/)、[排障索引](/docs/reference/troubleshooting/) |

## 相关文档

- [参考手册](/docs/reference/)
- [KDO 平台架构](/docs/architecture/)
- [版本兼容性](/docs/reference/compatibility/)
- [排障索引](/docs/reference/troubleshooting/)
- [贡献指南](/docs/contributing/)
