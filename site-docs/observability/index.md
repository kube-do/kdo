---
title: "观察与可观测性"
description: "KDO 控制台的观察入口提供事件、监控告警、警报、指标、仪表板、目标、告警配置、PrometheusRule 规则和聚合日志。"
sidebar_position: 5
doc_type: explanation
audience: [admin, developer]
owner: docs-ops
last_reviewed: 2026-12-22
status: stable
---

KDO 控制台通过左侧 **观察** 菜单提供监控、日志和事件等可观测性能力。管理员和开发者都可以在 **观察** 中查看当前集群或项目环境的状态，但可见范围由账号权限、项目成员关系和集群启用的组件决定。

## 核心价值

- **主动发现**：持续采集指标并评估告警规则，在问题影响用户前发出通知。
- **快速定位**：把事件、指标、日志和仪表板放到同一入口，便于按时间线排查。
- **统一视图**：通过 Grafana 仪表板和 Console 观察页面查看集群、项目与应用状态。
- **灵活通知**：支持 Prometheus/Alertmanager 接收器、Grafana 告警联络点，以及平台通知中心的渠道和投递记录。

## 观察入口

当前控制台 **观察** 菜单按权限和已启用组件提供以下入口：

| 入口 | 用途 | 参考 |
|---|---|---|
| **警报 / 监控告警** | 查看当前环境或集群的告警规则状态、Firing 告警和静默 | [监控与告警](/docs/observability/monitoring/) |
| **指标** | 使用 PromQL 查询和查看指标趋势 | [监控与告警](/docs/observability/monitoring/) |
| **仪表板 / 仪表板（Perses）** | 查看 Grafana 仪表板，或在启用 Perses 能力后使用 v2 仪表板 | [仪表板](/docs/observability/dashboards/) |
| **目标** | 查看 Prometheus 抓取目标及抓取状态 | [监控与告警](/docs/observability/monitoring/) |
| **告警配置** | 配置 Alertmanager 路由、接收器、全局参数和抑制规则 | [告警配置](/docs/observability/alerting/) |
| **PrometheusRule 规则** | 管理 Prometheus 告警规则和记录规则 CRD | [监控与告警](/docs/observability/monitoring/) |
| **聚合日志** | 按命名空间、容器组、内容和容器检索已采集的日志 | [日志](/docs/observability/logging/) |
| **事件** | 查看 Kubernetes 资源状态变化和 Warning 事件 | [事件](/docs/observability/events/) |

不同视角和不同集群启用的组件可能不同；例如未启用日志组件时不会出现聚合日志入口，未启用 Perses 能力时不会出现 Perses 仪表板入口。

## 能力地图

```mermaid
flowchart TD
    A[观察] --> B[警报 / 监控告警 / 指标 / 目标]
    A --> C[仪表板 / 仪表板（Perses）]
    A --> D[告警配置 / PrometheusRule 规则]
    A --> E[聚合日志]
    A --> F[事件]
    B --> G[Prometheus 采集与 TSDB 存储]
    B --> H[Grafana 查询与仪表板]
    C --> H
    D --> I[Alertmanager 路由、分组与抑制]
    G --> I
    I --> J[邮件 / Webhook / Slack / 企业微信 / 钉钉 / PagerDuty]
    E --> K[Vector 采集 → LokiStack / Loki 存储]
    K --> L[Grafana 或 Console 聚合日志检索]
    F --> M[API Server 事件]
    I --> N[通知中心：通知渠道与投递记录]
```

- **指标链路**：Prometheus 抓取指标并写入时序数据库，按 PrometheusRule 评估规则；满足条件时发送到 Alertmanager。Grafana 用于查询、可视化以及独立配置 Grafana 侧的面板告警。
- **日志链路**：当前 KDO 日志主线使用 Vector 采集容器和系统日志，转发到 LokiStack/Loki 存储，再通过 Grafana 或 Console **观察 → 聚合日志** 查询。
- **事件来源**：Kubernetes Event 由 API Server 记录，Console 在 **观察 → 事件** 或资源详情页事件标签中展示。
- **通知边界**：Alertmanager 负责 Prometheus 告警的路由和接收器；Grafana 告警使用 Grafana 自己的联络点和通知策略；管理 → 通知（通知中心）管理平台通知渠道、规则和投递记录，并记录符合规则的告警/事件通知。

## 快速入门

### 1. 前置条件

- KDO 平台已部署，管理员可通过 `kdo-install access-info -config kdo-install.yaml` 获取当前实例的 Console 地址与动态凭据；参考[安装指南](/docs/install/)。
- 您具有平台管理员、项目管理员或运维（Ops）等相应角色权限；普通开发者需要由管理员加入目标项目，权限说明见 [RBAC 文档](/docs/admin/access-control/rbac/)。
- 集群已部署对应的监控组件；日志、Perses 等可选能力是否可用以当前集群实际启用情况为准。

### 2. 首次访问

1. 登录 KDO Console，使用左上角视角菜单切换到管理员或开发者视角。
2. 在左侧打开 **观察**，进入事件、监控告警、指标、仪表板、目标、告警配置、PrometheusRule 规则或聚合日志页面。
3. 管理员可以在 **管理 → 平台配置 → 监控与证书** 中查看和配置 Grafana/Prometheus 公共地址及主集群监控地址；进入 Grafana 时使用安装器生成的凭据或平台 SSO。

### 3. 常用操作

- **查看环境状态**：在 **观察 → 事件 / 监控告警** 查看当前环境的事件和告警；开发者可从 **观察 → 事件** 开始排查。
- **搜索日志**：在 **观察 → 聚合日志** 中按命名空间、容器组、内容和容器过滤日志。
- **查看告警**：打开 **观察 → 监控告警 / 警报** 查看当前告警，在 **观察 → PrometheusRule 规则** 管理规则（需要相应权限）。
- **调整告警路由**：管理员在 **观察 → 告警配置** 中维护 Alertmanager 接收器和路由。

## 组件与访问入口

| 组件 | 作用 | 默认访问方式 |
|---|---|---|
| **Prometheus** | 指标采集、存储、查询与规则评估 | 示例：`https://prometheus.<domain>`；实际协议、域名或端口以 `kdo-install access-info`、Ingress 和平台配置为准 |
| **Grafana** | 仪表板与日志/指标可视化 | 示例：`https://grafana.<domain>`；实际地址取决于安装配置、Ingress 或 NodePort 入口 |
| **LokiStack / Loki** | 日志聚合与查询 | 不直接向用户暴露，通过 Grafana 或 **观察 → 聚合日志** 访问 |
| **Alertmanager** | 告警路由、分组、静默、抑制与通知 | 通过 **观察 → 告警配置** 管理，与 Prometheus 集成 |

:::note

实际访问地址和协议（HTTP/HTTPS）取决于安装参数、是否启用 Ingress、DNS 与证书配置。请以 `kdo-install access-info` 输出或管理员提供的地址为准，不要假设固定端口或固定使用 HTTP。

Grafana 等组件的管理员初始凭据由安装器生成，保存在 `kubedo-system/kdo-credentials` Secret 和 `/root/kdo-access-info.txt` 中；首次登录后应立即修改密码。普通用户通过平台 OIDC/SSO 登录（默认 Casdoor，可选 Keycloak 或外部 OIDC）。

:::

常用入口：

- [监控与告警](/docs/observability/monitoring/)
- [告警配置](/docs/observability/alerting/)
- [仪表盘](/docs/observability/dashboards/)
- [日志](/docs/observability/logging/)
- [事件](/docs/observability/events/)

## 开发者与管理员视角

| 维度 | 开发者视角 | 管理员视角 |
|---|---|---|
| **范围** | 当前项目/环境 | 整个集群与平台组件 |
| **入口** | 左侧 **观察**（当前项目环境） | 左侧 **观察**，以及 **管理 → 平台配置 / 通知** |
| **仪表盘** | 项目环境相关的 Grafana/Perses 仪表板 | 集群、节点、命名空间和平台组件仪表板 |
| **告警** | 查看本项目告警和事件 | 管理 PrometheusRule、Alertmanager 路由/接收器、通知渠道和规则 |
| **日志** | 项目内聚合日志检索 | 跨命名空间日志检索、日志组件维护 |
| **权限** | 受项目成员角色约束 | 受集群 RBAC 和平台权限约束 |

开发者可在左侧 **观察** 中查看当前项目环境的事件、监控告警和聚合日志；需要集群级指标、告警规则或 Grafana 仪表板管理时，请联系管理员或授予相应权限。

## 架构概览

- **数据采集**：Prometheus 抓取指标端点（如 Node Exporter、应用指标端点）；Vector 以 DaemonSet 等方式采集容器和系统日志并转发到 LokiStack/Loki；Kubernetes 事件由 API Server 产生。
- **存储**：Prometheus TSDB 存储指标；LokiStack/Loki 将日志块和索引保存在配置的对象存储或持久性卷中，具体后端以安装配置为准。
- **可视化**：Grafana 提供指标和日志仪表板，Console 通过 **观察** 页面集成指标、仪表板、日志和事件视图。
- **告警**：Prometheus 评估 PrometheusRule 后交由 Alertmanager 路由；Grafana 面板告警由 Grafana 独立评估；通知中心记录并发送平台通知。

## 最佳实践

### 监控

- **合理设置阈值**：结合历史分位数和业务峰值设置告警阈值，避免误报和漏报。
- **分层组织仪表板**：按集群、命名空间、应用分层，并区分 Grafana 仪表板与 Perses 仪表板。
- **配置保留策略**：按容量和排障周期规划 Prometheus 与 Loki 的保留时间。

### 日志

- **输出到标准输出/标准错误**：容器内文件不会自动出现在聚合日志中。
- **使用结构化日志**：优先 JSON，并保留 `level`、`time`、`service`、`trace_id` 等字段。
- **控制日志量与敏感信息**：对健康检查等高频日志采样或降级，避免记录密码、Token 等敏感数据。

### 告警

- **按严重级别路由**：区分 critical、warning 等级别，并设置不同的分组和重复发送间隔。
- **配置静默和抑制**：根因告警触发时抑制衍生告警，减少告警风暴。
- **验证通知链路**：配置接收器后先触发测试告警，确认 Alertmanager、Grafana 告警和通知中心各自的投递结果。

## 常见问题 (FAQ)

<details>
<summary>Q: 监控指标显示不完整怎么办？</summary>

A: 检查目标节点或应用的指标端点是否正常，在 **观察 → 目标** 中确认 Prometheus 抓取目标状态；必要时检查 Prometheus 与目标之间的网络、证书及采集配置。
</details>

<details>
<summary>Q: 日志搜索慢如何处理？</summary>

A: 缩小查询时间范围，优先按 `namespace`、`pod`、`container` 等标签过滤。若持续存在性能问题，检查 LokiStack/Loki 存储后端健康状态，并按需扩展 Loki 或对象存储。
</details>

<details>
<summary>Q: 如何定制自己的仪表板？</summary>

A: 登录 Grafana，进入 **Dashboards → Create** 创建仪表板并选择 Prometheus 或 Loki 数据源；也可以在启用 Perses 能力后从 **观察 → 仪表板（Perses）** 使用 Perses v2 仪表板。具体入口与可用功能以当前集群启用的组件为准。
</details>

---

**相关链接**

- [监控详细指南](/docs/observability/monitoring/)
- [告警配置](/docs/observability/alerting/)
- [仪表盘](/docs/observability/dashboards/)
- [日志完整配置](/docs/observability/logging/)
- [事件与告警](/docs/observability/events/)
- [系统架构](/docs/architecture/)
- [联系运维团队](mailto:ops@kube-do.cn)
