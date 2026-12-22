---
title: "观察与可观测性"
description: "可观测性中心是 KDO 平台的核心组件之一，提供全面的监控、日志和事件管理能力，帮助您实时洞察应用和基础设施的运行状态。"
sidebar_position: 5
doc_type: explanation
audience: [admin, developer]
owner: docs-ops
last_reviewed: 2026-12-22
status: stable
---

可观测性中心是 KDO 平台的核心组件之一，提供全面的监控、日志和事件管理能力，帮助您实时洞察应用和基础设施的运行状态。

## 核心价值

- **主动发现**：实时监控指标，在问题影响用户前提前预警
- **快速定位**：集中日志检索，快速 pinpoint 故障根因
- **统一视图**：一个平台查看集群、应用、中间件状态
- **智能告警**：基于阈值和异常检测的灵活告警策略

## 主要功能

KDO 开发者控制台的 **观察** 入口主要提供事件、监控告警和日志三个查看方向：

### 📊 [监控 (Monitoring)](/docs/observability/monitoring/)

提供集群和应用的指标监控，包括资源利用率、应用性能指标（APM）、自定义仪表板等。集成 Prometheus + Grafana 技术栈，支持丰富的图表和告警规则。

> **典型场景**：CPU/内存水位监控、Pod 重启告警、请求延迟追踪

### 📝 [日志 (Logging)](/docs/observability/logging/)

统一收集应用和系统日志，支持全文检索、结构化查询、日志分段和导出。使用 Loki + Grafana 实现日志的高效存储和可视化。

> **典型场景**：应用错误日志排查、审计日志追踪、日志归档

### 🔔 [事件 (Event)](/docs/observability/events/)

管理集群事件、告警通知和事件历史。支持多种通知渠道（邮件、钉钉、企业微信），提供事件的订阅、聚合和静默机制。

> **典型场景**：节点故障通知、部署事件通知、告警收敛

## 能力地图

```mermaid
flowchart TD
    A[可观测性中心] --> B[监控 Monitoring]
    A --> C[日志 Logging]
    A --> D[事件 Event]
    A --> E[监控大屏]
    B --> F[Prometheus 指标采集与 TSDB 存储]
    B --> G[Grafana 仪表盘<br/>集群总览 / 集群详情]
    C --> H[Vector 采集与 Loki 日志存储]
    C --> I[全局日志检索<br/>命名空间 / 容器组 / 内容]
    D --> J[集群事件列表与资源事件标签]
    F --> K[Alertmanager 告警规则]
    H --> K
    K --> L[邮件 / 钉钉 / 企业微信 / Webhook]
    D --> L
    E --> M[资源监控 / 应用监控视图]
```

监控、日志与事件共用同一套采集与通知链路：指标和日志分别落入 Prometheus 与 Loki，由 Grafana 统一展示；事件来自 API Server，与告警一起进入通知渠道。

## 快速入门

### 1️⃣ 前置条件

- KDO 平台已成功部署（参考[安装指南](/docs/install/)）
- 您具有 `admin` 或 `devops` 角色权限（参考[RBAC 文档](/docs/admin/access-control/rbac/)）
- 集群节点已安装必要的监控代理（通常由平台自动部署）

### 2️⃣ 首次访问

1. 登录 KDO 开发者控制台并进入目标项目环境。
2. 在左侧导航栏打开 **观察**，进入当前环境的事件、监控告警和日志页面。
3. 需要 Grafana 仪表盘或集群级视图时，通过监控入口或联系管理员打开对应仪表盘。

### 3️⃣ 常用操作

- **查看环境状态**：在 **观察 → 事件 / 监控告警 / 日志** 中查看当前环境状态。
- **搜索日志**：在 **观察 → 日志** 中按命名空间、容器组、内容和容器过滤日志。
- **查看告警**：打开 **观察 → 监控告警** 查看当前环境的告警；告警规则和通知渠道由管理员维护。

## 组件与访问入口

| 组件 | 作用 | 默认访问地址 |
|---|---|---|
| **Prometheus** | 指标采集、存储与告警规则计算 | `http://prometheus.${DEFAULT_DOMAIN}` |
| **Grafana** | 仪表盘与日志/指标可视化 | `http://grafana.${DEFAULT_DOMAIN}` |
| **Loki** | 日志聚合与查询 | 通过 Grafana 访问 |
| **Alertmanager** | 告警路由、分组、静默与通知 | 与 Prometheus 集成 |

实际地址取决于安装时配置的默认域名。管理员账号的初始密码请参考部署配置，首次登录后应立即修改。

常用入口：

- [监控与告警](/docs/observability/monitoring/)
- [告警配置](/docs/observability/alerting/)
- [仪表盘](/docs/observability/dashboards/)
- [日志](/docs/observability/logging/)
- [事件](/docs/observability/events/)

## 开发者与管理员视角

| 维度 | 开发者视角 | 管理员视角 |
|---|---|---|
| **范围** | 当前项目/环境 | 整个集群 |
| **入口** | 左侧 **观察**（当前项目环境） | 管理员控制台的监控与可观测性入口 |
| **仪表盘** | 项目资源、应用拓扑、Pod 健康度 | 集群节点、所有命名空间、所有资源 |
| **告警** | 查看本项目告警，可创建静默 | 定义规则、管理通知渠道与路由 |
| **日志** | 项目内日志检索与实时追踪 | 审计日志、系统日志、跨项目日志 |
| **权限** | 仅本项目资源 | 集群级资源 |

开发者可在左侧 **观察** 中查看当前项目环境的事件、监控告警和日志；需要跨项目、集群级指标或 Grafana 仪表盘管理时，请联系管理员。

## 架构概览

```
[应用/基础设施] → 指标/日志采集 → 存储后端 → 可视化界面
      ↓
  告警引擎 → 多渠道通知
```

- **数据采集**：Prometheus Node Exporter、Loki Promtail、Kubernetes 事件监听器
- **存储**：Prometheus TSDB、Loki（对象存储后端可选）
- **可视化**：Grafana（预置仪表板）
- **告警**：Prometheus Alertmanager、自定义 Webhook

## 最佳实践

### 📌 监控

- **合理设置阈值**：避免误报，根据历史 95 分位数设置告警值
- **使用分层仪表板**：集群级、命名空间级、应用级视图分开
- **启用长时监控**：配置数据保留策略（建议 30 天以上）

### 📌 日志

- **结构化日志**：应用输出 JSON 格式，方便字段检索
- **标签规范**：为日志统一添加 `app`、`env`、`cluster` 等标签
- **日志分级**：区分 `info`、`warn`、`error` 级别，便于过滤

### 📌 告警

- **告警分级**：P0（立即处理）、P1（2h响应）、P2（24h响应）
- **收敛策略**：设置告警分组和静默期，避免告警风暴
- **轮值负责**：通过企业微信群机器人通知到对应值班群

## 常见问题 (FAQ)

<details>
<summary>Q: 监控指标显示不完整怎么办？</summary>

A: 检查目标节点的 `node-exporter` 是否正常运行，确认 Prometheus 成功抓取目标状态。可以在 Prometheus 的「Targets」页面查看 scrape 状态。
</details>

<details>
<summary>Q: 日志搜索慢如何处理？</summary>
A: 检查 Loki 存储后端是否健康，查询时间范围是否过大。建议缩小时间窗口或添加标签过滤。若长期存在性能问题，考虑增加 Loki 实例或扩展存储。
</details>

<details>
<summary>Q: 如何定制自己的仪表板？</summary>
A: 登录 Grafana，进入「Dashboards → Create」创建新仪表板，添加 Panel 并选择 Prometheus 数据源。完成后可导出 JSON 或保存为团队模板。
</details>

---

**相关链接**

- [监控详细指南](/docs/observability/monitoring/)
- [日志完整配置](/docs/observability/logging/)
- [事件与告警](/docs/observability/events/)
- [系统架构](/docs/architecture/)
- [联系运维团队](mailto:ops@kube-do.cn)
