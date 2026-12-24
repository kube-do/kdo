---
title: "KDO 平台整体架构"
description: "KDO 由 Kubernetes 原生扩展、KDC 控制器、Console 双视角控制台、身份认证、流水线交付、存储网络、可观测性和通知服务组成，默认使用 Casdoor 与 PostgreSQL。"
sidebar_position: 13
doc_type: explanation
audience: [developer, admin]
owner: docs-team
last_reviewed: 2026-12-22
status: stable
---


## 概述

KDO（Kubernetes DevOps Platform）是运行在 Kubernetes 上的应用交付与运维平台。它通过 Kubernetes CRD 和控制器扩展集群能力，以 **应用项目、环境、应用** 为业务模型，把 Git 接入、流水线构建、GitOps 部署、工作负载、配置、网络存储、可观测性和通知串成完整的开发者/管理员工作流。

当前 KDO 的核心特点：

- 基于标准 Kubernetes API、RBAC 和 CRD 扩展，不要求 OpenShift 专有能力才能运行。
- 默认身份认证为 **Casdoor + PostgreSQL**；Keycloak 和已有外部 OIDC 作为可选方案保留。
- Console 同时提供管理员视角和开发者视角，两个视角共用同一套集群资源和平台配置。
- 源码构建与部署以 Tekton、Pipelines as Code（PAC）、Shipwright Build 和 GitOps 写回为主。
- 可观测性基于 Prometheus/Alertmanager/Grafana，并在启用时集成日志和告警通知服务。

## 总体架构

```mermaid
flowchart TB
    subgraph Browser["用户与外部系统"]
        U["管理员 / 开发者浏览器"]
        G["Git 仓库与 Webhook"]
        IDP["Casdoor（默认）<br/>Keycloak / 外部 OIDC（可选）"]
    end

    subgraph Entry["集群入口"]
        ING["Ingress / 入口网关（按安装配置启用）<br/>Console Service"]
    end

    subgraph Platform["KDO 控制面组件"]
        CONSOLE["Console<br/>管理员 / 开发者控制台"]
        KDC["KDC<br/>CRD、控制器与 Admission Webhook"]
        NOTIFY["通知服务 kdo-notifier<br/>渠道 / 规则 / 投递记录"]
        PIPE["Pipelines as Code + Tekton<br/>流水线、任务、审批"]
        BUILD["Shipwright Build<br/>镜像构建"]
        OBS["Prometheus / Alertmanager / Grafana<br/>指标、告警与仪表板"]
        LOG["日志采集与 LokiStack<br/>Vector / Loki（启用时）"]
    end

    subgraph Data["身份、数据与交付基础设施"]
        PG[("PostgreSQL<br/>平台/身份/配置数据")]
        REG[("Harbor 镜像仓库")]
        STORE[("存储<br/>NFS / CSI 存储类")]
        K8S[("Kubernetes 工作负载<br/>项目环境命名空间")]
    end

    U --> ING --> CONSOLE
    CONSOLE --> KDC
    CONSOLE --> IDP
    KDC --> IDP
    G --> PIPE
    PIPE --> BUILD --> REG
    PIPE --> K8S
    KDC --> K8S
    KDC --> PIPE
    KDC --> NOTIFY
    CONSOLE --> OBS
    OBS --> NOTIFY
    LOG --> OBS
    KDC --> PG
    IDP --> PG
    K8S --> STORE
    CONSOLE --> REG
```

图中网络入口、日志、Ingress 和监控采集可以根据安装配置启用或替换为已有集群能力；身份认证也允许选择已有的兼容 OIDC 提供商。

## 核心组件

| 组件 | 职责 | 说明 |
|---|---|---|
| **KDC** | KDC 控制器与 API 扩展 | 负责监听 KDO CRD 和 Kubernetes 资源，完成项目环境、应用、仓库、证书、用户/组同步、资源清理等 reconcile；提供 Admission Webhook 做校验和默认值处理 |
| **Console** | 管理员和开发者 Web 控制台 | 提供两种视角的资源管理界面和 API 聚合；管理员管理集群、用户、平台配置等全局资源，开发者按项目和环境管理应用与工作负载 |
| **Casdoor + PostgreSQL** | 默认身份提供商与存储 | Casdoor 提供 OIDC 登录、用户和组；PostgreSQL 存储身份及平台相关数据。Kubernetes API Server 通过 OIDC 校验用户身份 |
| **Keycloak（可选）** | 可选身份提供商 | 适合已有 Keycloak Realm 或明确选择 Keycloak 的部署；通过平台配置指定用户同步 Provider，与 Casdoor 方案二选一或按组织规划迁移 |
| **Harbor** | 容器镜像仓库 | 保存构建产物和应用镜像，提供项目、机器人账号、保留策略和镜像清理等功能 |
| **Tekton + Pipelines as Code** | 流水线与 Git 事件接入 | Tekton 执行流水线和 Task；PAC 接收 Git 仓库事件并创建 PipelineRun，支持审批、重试和运行记录；流水线也可以在控制台中手动触发 |
| **Shipwright Build** | 独立的镜像构建能力 | 通过 Build/BuildRun 从 Git 源码构建镜像并推送到镜像仓库，不直接创建工作负载；适合只做构建或配合后续部署流程使用 |
| **Prometheus / Alertmanager / Grafana** | 指标、告警与可视化 | 采集集群、工作负载和平台指标，在控制台展示告警、指标、仪表板和监控目标；Alertmanager 路由通知到配置的接收器 |
| **日志组件** | 日志采集、存储与查询 | 启用日志能力时，由 Vector 等采集器收集容器和系统日志并写入 LokiStack，控制台提供聚合日志查询；未启用时日志入口不可用 |
| **通知服务（kdo-notifier）** | 平台与项目通知 | 管理通知渠道、事件类型、平台公告、通知记录和通知模板；支持企业微信、钉钉、飞书、Webhook 等渠道，凭据存放在 Secret 中 |
| **存储组件** | 应用与平台数据持久化 | 可由安装器部署 NFS Provisioner，也可以对接云盘、Ceph/Rook 等 CSI 存储。StorageClass 决定 PVC/PV 和快照的供应方式 |
| **Ingress NGINX / cert-manager** | 可选入口与证书 | 按安装配置创建 Ingress 和 TLS 证书；也可以使用集群已有入口控制器和证书体系 |
| **云原生 AI 助手（可选）** | 智能问答与集群上下文辅助 | 在控制台提供自然语言运维辅助，需要单独配置模型提供商、凭据和知识库/索引等服务；不配置时不影响核心功能 |
| **开发环境组件（可选）** | 云开发环境与终端 | 基于 DevWorkspace/Che 生态提供浏览器内开发工作区和命令行终端，按集群安装情况启用 |

> 不同版本可能增加或调整可选组件，部署前请查看对应版本的[安装说明](/docs/install/)和[兼容性说明](/docs/reference/compatibility/)。

## Console 架构

KDO Console 由前端 Web 应用和后端 API 聚合服务组成：

- 前端基于 React、TypeScript、PatternFly、Redux 等现代 Web 技术栈，并沿用 OpenShift Console 的可扩展插件架构思想；具体依赖版本和扩展点以仓库构建配置为准。
- Console 在界面上提供**管理员视角**和**开发者视角**：管理员面向集群和平台资源，开发者面向应用项目、环境、应用和工作负载。
- 后端连接 Kubernetes API、KDC 和平台组件 API，统一处理认证、权限和资源访问；所有操作最终受 Kubernetes RBAC 和 KDC Admission 控制约束。
- 前端和后端的认证方式由平台配置与身份提供商决定，不支持通过关闭认证来绕过生产权限；用于本地开发或测试的禁用认证模式不应在生产环境使用。

## KDC 与 CRD 模型

KDC 通过 Kubernetes CRD 将 KDO 的业务对象持久化为集群资源，并由控制器完成期望状态到实际资源的转换。常见对象类别包括：

- **集群与平台对象**：Cluster、User、Group、KdcCertificate、通知相关配置等。
- **项目与环境对象**：AppProject、AppEnv，以及项目成员/环境权限对应的 RBAC 配置。
- **应用与交付对象**：Git 应用 Repository、构建/发布相关记录，以及与 Tekton/PAC、GitOps 写回相关的资源。
- **资源交付**：KDC 根据项目和环境定义创建命名空间、配额、限制范围、网络策略、工作负载、服务和入口资源，并维护 finalizer 完成清理。

KDC 与 Console 共享平台配置，但各自承担不同职责：

- Console 负责界面展示、配置编辑、校验和平台交互 API。
- 平台配置保存后，Console 需要重启以加载新的运行配置；KDC 会缓存身份 Provider 和 Harbor 客户端，修改身份认证或镜像仓库连接后需要重启 KDC，其他配置通常在下一次 reconcile 或后台周期读取。
- CRD 字段、控制器行为和升级兼容性详见[CRD 参考](/docs/reference/crd/)和[平台配置](/docs/install/config/)。

## 身份认证与权限

### 默认认证链路

```mermaid
sequenceDiagram
    participant User as 用户浏览器
    participant Console as Console
    participant IdP as Casdoor（默认）/ Keycloak（可选）
    participant APIServer as kube-apiserver
    User->>Console: 访问控制台
    Console->>IdP: 跳转 OIDC 登录
    IdP-->>User: 输入账号并完成认证
    IdP-->>Console: 返回授权码 / Token
    Console->>APIServer: 使用 OIDC Token 访问资源
    APIServer->>IdP: 校验 Issuer 与签名
    APIServer-->>Console: 按 RBAC 返回允许的资源
```

- 默认使用 Casdoor + PostgreSQL：KDO 安装器创建或接入 Casdoor，并配置 OIDC Issuer、Client ID、Client Secret 和 CA。
- Keycloak 是可选兼容方案，Issuer 通常包含 `/realms/<realm>`；外部 OIDC 也可以按其实际 issuer 和声明接入。
- 用户名通常使用 `preferred_username`，用户组使用 `groups` 声明，并结合平台配置的前缀和 Provider 同步规则映射到 KDO 权限模型。
- Kubernetes 集群管理员、项目管理员、开发者、质量测试、运维和只读成员等权限由 RBAC、项目角色和环境角色共同决定。权限边界详见[管理员概览](/docs/admin/overview/)和[项目管理](/docs/developer/projects/)。

### 认证配置注意

- kube-apiserver、Console 和 KDC 的 Issuer、Client ID、Claim 和 CA 配置必须一致。
- 私有 CA 需要显式配置可读的 CA 文件；未配置 CA 时使用系统根证书验证 TLS，不应依赖跳过 TLS 校验。
- 身份提供商、PostgreSQL 和平台数据库属于关键状态数据，升级、迁移和恢复前必须备份。

## 持续交付流程

```mermaid
flowchart LR
    A[Git 仓库推送/合并] --> B[PAC 接收事件]
    B --> C[Tekton PipelineRun]
    C --> D[克隆源码与构建镜像]
    D --> E[推送镜像到 Harbor]
    E --> F[GitOps 写回部署清单]
    F --> G[部署 PipelineRun / 发布]
    G --> H[项目环境工作负载]
    H --> I[路由/服务访问]
```

- **Git 应用**：以 Repository 为中心管理 Git 仓库、访问凭据、开发模板、分支环境和发布历史。
- **流水线**：支持平台预置 Task 和自定义 Pipeline；Git 事件由 PAC 触发，默认从事件分支读取 `.tekton/` 逻辑，使用默认分支模式时才使用默认分支流水线定义。
- **构建**：Shipwright Build 负责“源码 → 镜像”，需要单独配置输出镜像、构建策略和仓库推送凭据。
- **部署与写回**：按分支环境将镜像版本写回部署清单并部署到对应环境；部署失败时可在详情页查看 PipelineRun/Task 日志。
- **审批**：可在流水线或审批任务中配置审批步骤；审批记录与运行记录保留在控制台，具体审批策略以管理员配置为准。

## 存储、网络与入口

- 应用环境通常对应 Kubernetes 命名空间；项目通过 AppEnv 将环境、命名空间、集群、配额、网络与成员权限关联起来。
- 持久化使用 PersistentVolume/PersistentVolumeClaim 和 StorageClass；安装器可提供 NFS 存储，也可使用已有 CSI 驱动。快照能力取决于集群是否安装 VolumeSnapshotClass/VolumeSnapshot CRD。
- 网络由 Service 暴露集群内部入口，Ingress/路由提供 HTTP/HTTPS 访问；网络策略使用 Kubernetes NetworkPolicy，具体隔离效果取决于 CNI 插件。
- Ingress 是对外访问的一种方式，但不是 Console 部署的唯一入口；安装配置也可以使用 NodePort、LoadBalancer 或集群已有网关。

## 可观测性与通知

- **观察**：管理员和开发者视角均可在左侧 **观察** 菜单查看警报、指标、仪表板、监控目标和聚合日志；开发者端还可查看环境和项目内的告警、事件和日志。
- **监控数据**：Prometheus 采集指标，Alertmanager 负责路由与分组，Grafana 提供仪表板；KDC 和通知服务根据配置读取监控/证书指标并生成通知。
- **通知**：kdo-notifier 保存渠道、事件类型、平台公告、通知记录和模板；通知规则可按项目、角色、环境、仓库和事件类型匹配收件人，凭据保存在 Secret 中。
- 具体入口和字段说明见[可观测性](/docs/observability/)、[通知管理](/docs/admin/notifications/)和[平台配置](/docs/admin/platform-config/)。

## 部署与运行要求

KDO 需要以下基础设施或集群能力：

- 可用的 Kubernetes 集群及满足要求的版本，具体见[兼容性说明](/docs/reference/compatibility/)。
- 可用的容器运行时、节点资源和集群网络插件；网络策略需要 CNI 支持。
- 持久化存储：至少为身份库、平台数据库、镜像仓库和监控/日志组件准备存储；生产环境建议使用高可靠 CSI 存储，而不是仅依赖单节点 NFS。
- 可被 Console、KDC 和 kube-apiserver 访问的身份提供商，以及必要的 DNS、证书和入口；可选择使用安装器部署 Ingress NGINX 或接入已有入口。
- 支持运行流水线和镜像构建的计算节点及镜像仓库；离线环境需要提前准备离线镜像和 Chart。

部署形态可以是单集群开发测试环境，也可以是多节点生产环境；各组件可以按实际资源和高可用要求规划副本与存储。KDO 不要求使用某个特定公有云，但“无外部依赖”并不是事实上的前提：身份、存储、镜像、入口和 DNS 都需要按环境准备。

## 安全与备份要点

- 初始密码由安装器动态生成，不要使用固定默认密码；管理员凭据保存在受控 Secret 和访问信息文件中。
- 启用 TLS、RBAC、最小权限和审计；私有 CA 通过 CA 文件验证，不使用 `-k` 或关闭 TLS 校验作为长期方案。
- 备份范围至少包括 Kubernetes CRD/RBAC、KDC 和 Console 配置、Casdoor/Keycloak、PostgreSQL、Harbor、Prometheus/Grafana、Loki/日志和持久性卷数据。
- 升级前备份并按[升级指南](/docs/admin/maintenance/upgrade/)查看升级计划；从 Keycloak 切换到 Casdoor 或反向迁移时需同步更新 OIDC 配置和用户/组数据。

## 相关文档

- [快速入门](/docs/quick-start/)
- [安装与升级](/docs/install/)
- [管理员概览](/docs/admin/overview/)
- [开发者概览](/docs/developer/overview/)
- [平台配置](/docs/install/config/)
- [兼容性与版本要求](/docs/reference/compatibility/)
