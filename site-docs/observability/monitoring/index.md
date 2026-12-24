---
title: "监控(Monitoring)"
description: "了解 KDO 观察菜单中的指标、目标、告警规则、告警状态和 Grafana 登录方式，以及 Prometheus、Alertmanager 与 Grafana 告警的边界。"
sidebar_position: 1
doc_type: explanation
audience: [admin, developer]
owner: docs-ops
last_reviewed: 2026-12-22
status: stable
---

## 介绍

KDO 的监控与告警基于 Prometheus、Grafana 和 Alertmanager，并通过 KDO Console 的 **观察** 菜单统一呈现。开发者可以在当前项目环境中查看指标、仪表板、监控告警、PrometheusRule 规则和事件；管理员还可以管理监控目标、告警配置（Alertmanager）和平台级监控设置。

不同视角、权限和集群启用的组件会影响 **观察** 菜单中实际显示的入口。常见入口包括：

| 入口 | 作用 |
|---|---|
| **观察 → 警报 / 监控告警** | 查看告警规则状态、Firing 告警和静默 |
| **观察 → 指标** | 使用 PromQL 查询指标 |
| **观察 → 仪表板 / 仪表板（Perses）** | 查看 Grafana 仪表板或启用的 Perses v2 仪表板 |
| **观察 → 目标** | 查看 Prometheus 抓取目标及抓取状态 |
| **观察 → 告警配置** | 管理 Alertmanager 路由、接收器、抑制规则和全局参数 |
| **观察 → PrometheusRule 规则** | 管理 PrometheusRule 告警/记录规则 CRD |
| **观察 → 聚合日志** | 启用日志组件后检索聚合日志 |
| **观察 → 事件** | 查看 Kubernetes 事件 |

## 监控告警架构

<video class="doc-video" controls muted loop autoplay playsinline preload="metadata" aria-label="Prometheus 告警架构" poster="/media/docs/observability/monitoring/imgs/prometheus-architecture-poster.webp"><source src="/media/docs/observability/monitoring/imgs/prometheus-architecture.mp4" type="video/mp4" /></video>

从上图可以看到，整个监控告警模块可以分为四大部分：

1. **Prometheus 服务器**：抓取监控指标，写入时序数据库，执行查询和告警规则评估。
2. **Exporter / 指标端点**：业务服务、节点和中间件通过指标端点暴露数据，由 Prometheus 周期抓取。
3. **Alertmanager 告警管理器**：接收 Prometheus 产生的告警，完成分组、静默、抑制和路由，发送到配置的接收器。
4. **可视化监控界面**：Grafana 提供仪表板和查询界面；Console 的 **观察** 页面集成指标、仪表板、目标、告警和事件入口。

## 告警工作流程

```mermaid
flowchart TD
    A[业务服务 / 节点 / 中间件] --> B[Exporter 或指标端点]
    B --> C[Prometheus 周期抓取]
    C --> D[TSDB 存储时序数据]
    D --> E[PrometheusRule 规则周期评估]
    E -->|满足规则条件| F[Alertmanager]
    F --> G[分组 / 静默 / 抑制 / 路由]
    G --> H[接收器：邮件 / Webhook / Slack / 企业微信 / 钉钉 / PagerDuty]
    D --> I[Grafana 查询与仪表板]
    I --> J[Grafana 面板告警规则]
    J --> K[Grafana 联络点与通知策略]
    K --> L[Grafana 通知目标]
    H --> M[平台通知中心：通知渠道与投递记录]
```

- **Prometheus/Alertmanager 链路**：Prometheus 评估 `PrometheusRule` 后把告警发送到 Alertmanager，由 Alertmanager 按接收器路由；平台通知中心可以按规则记录并发送相关告警通知。
- **Grafana 告警链路**：Grafana 中的面板/数据源告警由 Grafana 自行评估，并使用 Grafana 的 Contact points 和 Notification policies 发送；它不读取 **观察 → 告警配置** 中的 Alertmanager 路由。
- **日志告警**：Loki Ruler 或 Grafana 可以基于 LogQL/日志查询产生告警，日志链路见 [日志](/docs/observability/logging/)。

## Grafana 登录

`Grafana` 是开源监控和可视化工具，用于查询、可视化 Prometheus 指标和 Loki 日志等数据源。具体操作可参考 [Grafana 官方文档](https://grafana.com/docs/grafana/latest/)。

![Grafana 登录页面](imgs/login.webp)

Grafana 的访问地址取决于安装配置、是否启用 Ingress、DNS 和 TLS 配置，常见示例为 `https://grafana.<domain>`；不要假设固定使用 HTTP、固定端口或固定域名。请通过以下方式获取实际地址：

```bash
kdo-install access-info -config kdo-install.yaml
```

也可以查看 `/root/kdo-access-info.txt`（权限应为 `0600`）或 **管理 → 平台配置 → 监控与证书** 中的 Grafana 公共地址。

Grafana 管理员初始凭据由安装器动态生成并保存在 `kubedo-system/kdo-credentials` Secret 及访问信息文件中；不要假设管理员账号或密码固定。首次登录后请立即修改密码并按组织要求启用 MFA。普通用户通过平台 OIDC/SSO 登录，与 KDO Console 的登录方式一致（默认 Casdoor，可选 Keycloak 或外部 OIDC），默认拥有 **Viewer** 权限，管理员可以在 Grafana 中调整权限。

## 告警链路边界与配置

### Prometheus 规则与 Alertmanager

- **告警规则**：在 **观察 → PrometheusRule 规则** 中管理 `PrometheusRule` CRD，在 **观察 → 警报 / 监控告警** 中查看评估状态。Prometheus 负责规则评估。
- **告警路由与接收器**：在 **观察 → 告警配置** 中配置 Alertmanager 路由、接收器、抑制规则和全局参数；详细字段见 [告警配置](/docs/observability/alerting/)。
- **平台通知**：**管理 → 通知** 管理通知渠道、通知规则和投递记录；与 Alertmanager 接收器是两套独立配置，详细说明见 [通知中心](/docs/admin/notifications/)。

### Grafana 告警

Grafana 的告警功能在 Grafana UI 的 **Alerting** 中配置，适合基于 Grafana 面板或数据源规则的告警：

1. 告警规则由一个或多个查询和表达式组成，可设置评估周期、触发条件、无数据/错误处理、标签和通知策略。
2. 在 Grafana 中创建联络点（Contact points）和通知策略（Notification policies），定义告警发送到邮件、Webhook、钉钉、企业微信、Slack、PagerDuty 等目标。
3. 告警规则、联络点、通知策略和告警历史均在 Grafana 中查看和维护；修改 Grafana 告警不会自动同步到 Alertmanager。

相关官方文档：

- [Grafana 告警规则](https://grafana.com/docs/grafana/latest/alerting/alerting-rules/)
- [Grafana 通知模板](https://grafana.com/docs/grafana/latest/alerting/fundamentals/templates/)
- [Grafana 通知配置](https://grafana.com/docs/grafana/latest/alerting/configure-notifications/)
- [Grafana 告警状态与历史](https://grafana.com/docs/grafana/latest/alerting/monitor-status/)

![Grafana 告警通知流程](imgs/how-notification-templates-works.webp)

![通知路由配置](imgs/notification-routing.webp)

![告警历史页面](imgs/alert-history-page.webp)

## 常见问题

### 指标或目标缺失

检查目标端点是否正常、Prometheus 是否能访问目标、服务发现和抓取配置是否正确；在 **观察 → 目标** 查看抓取状态和错误信息。

### 告警触发但没有收到通知

先确认告警来自哪条链路：Prometheus/Alertmanager 告警检查 PrometheusRule、Alertmanager 路由与接收器；Grafana 告警检查 Grafana 告警规则、联络点和通知策略。平台通知记录可在 **管理 → 通知 → 通知记录** 中查看。

### Grafana 登录失败

确认访问的是当前安装实例的 Grafana 地址，使用安装器生成的凭据或平台 SSO 登录；普通用户需要通过 OIDC/SSO 登录（默认 Casdoor，可选 Keycloak 或外部 OIDC）。如果安装器生成的凭据不可用，请管理员检查 `kubedo-system/kdo-credentials` 和 Grafana 登录配置，不要使用共享管理员账号。

## 相关文档

- [可观测性概览](/docs/observability/)
- [告警配置](/docs/observability/alerting/)
- [仪表盘](/docs/observability/dashboards/)
- [日志](/docs/observability/logging/)
- [事件](/docs/observability/events/)
- [平台配置](/docs/admin/platform-config/)
- [通知中心](/docs/admin/notifications/)
