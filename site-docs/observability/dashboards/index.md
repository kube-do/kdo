---
title: "仪表盘(Dashboard)"
description: "介绍 KDO 观察菜单中的 Grafana 仪表板与 Perses v2 仪表板入口、浏览筛选、时间范围、变量、分享、面板告警和权限。"
sidebar_position: 3
doc_type: explanation
audience: [admin, developer]
owner: docs-ops
last_reviewed: 2026-12-22
status: stable
---

## 介绍

KDO 控制台在 **观察** 中提供两类仪表板入口：

- **Grafana 仪表板**：通过 **观察 → 仪表板** 或直接访问 Grafana，查看预置和自定义的 Grafana 仪表板。
- **Perses v2 仪表板**：启用 Perses/Cluster Observability Operator 等相关能力后，通过 **观察 → 仪表板（Perses）** 创建和管理 Perses v2 仪表板。

本页主要介绍 Grafana 仪表板的浏览、筛选、查看、分享与权限；Perses v2 仪表板的入口和差异见下文说明。集群资源总览、健康巡检和指标口径请参阅 [监控概览](/docs/observability/monitoring/)；告警规则、接收器和路由请参阅 [告警配置](/docs/observability/alerting/)。

<video class="doc-video" controls muted loop autoplay playsinline preload="metadata" poster="/media/docs/observability/dashboards/imgs/dashboards-poster.webp" aria-label="dashboards.gif"><source src="/media/docs/observability/dashboards/imgs/dashboards.mp4" type="video/mp4" /></video>

*图：KDO 观察仪表盘入口与典型面板布局。*

## 入口与界面

| 仪表板类型 | 控制台入口 | 说明 |
|---|---|---|
| **Grafana 仪表板** | **观察 → 仪表板**（`/monitoring/dashboards`） | 展示 Grafana 提供的预置和自定义仪表板；也可直接访问 Grafana |
| **Perses v2 仪表板** | **观察 → 仪表板（Perses）**（`/monitoring/v2/dashboards`） | 需要集群启用 Perses/相关监控能力；支持 Perses 仪表板格式的创建、导入和管理，具体操作以当前集群页面为准 |

Grafana 的访问地址和协议以实际安装为准；常见示例为 `https://grafana.<domain>`，实际可能是 Ingress 域名、NodePort 或其他入口，请通过 `kdo-install access-info -config kdo-install.yaml`、`/root/kdo-access-info.txt` 或 **管理 → 平台配置 → 监控与证书** 获取，不要假设固定使用 HTTP 或固定端口。

Grafana 管理员初始凭据由安装器生成，保存在 `kubedo-system/kdo-credentials` Secret 和安装器的访问信息文件中；首次登录后请立即修改密码。普通用户通过平台 OIDC/SSO 登录（默认 Casdoor，可选 Keycloak 或外部 OIDC），默认具有 **Viewer** 权限；管理员可在 Grafana 中调整用户或团队权限。

Grafana 左侧导航通常包含 Dashboards、Browse、Alerting、Explore、数据源等，顶部工具栏包含仪表盘选择、时间范围、刷新间隔、模板变量和分享：

| 区域 | 内容 |
|---|---|
| 左侧导航 | Dashboards、Browse、Alerting、Explore、数据源等 |
| 顶部工具栏 | 仪表盘选择、时间范围、刷新间隔、模板变量、分享 |
| 面板区 | 图表、表格、状态卡片、图例与阈值 |
| 面板菜单 | View、Edit、Inspect、Data、Query、JSON、Share |

## 仪表盘数据流

```mermaid
flowchart TD
    A[Prometheus 指标] --> D[Grafana 数据源]
    B[Loki 日志] --> D
    C[Kubernetes 对象与事件] --> D
    D --> E[选择仪表盘]
    E --> F[设置时间范围]
    F --> G[选择模板变量]
    G --> H[面板查询与聚合]
    H --> I[图表与表格渲染]
    I --> J[分享 / 导出 / 大屏]
    I --> K[Grafana 面板告警规则]
    K --> L[Grafana 联络点与通知策略]
```

仪表盘只负责查询与呈现，不产生指标。Prometheus、Loki 和 Kubernetes 作为数据源，面板按时间范围与变量过滤后渲染；Grafana 面板上配置的告警规则进入 Grafana 自己的告警流程，与 **观察 → 告警配置** 中的 Alertmanager 路由相互独立。

## 浏览与选择仪表盘

1. 打开 **观察 → 仪表板**（或在 Grafana 中打开 **Dashboards → Browse**），可以按名称搜索，或按标签、文件夹筛选。
2. 仪表盘通常按主题放在不同文件夹中，例如集群与节点、应用与工作负载、网络、日志等。
3. 点击仪表盘名称进入；点击星标可以加入收藏，常用仪表盘会出现在最近访问列表中。
4. 仪表盘中的变量和当前时间范围会保留在 URL 中，复制链接即可复现同一视图。

## Perses v2 仪表板

- 入口为 **观察 → 仪表板（Perses）**；如果菜单中看不到该入口，通常说明当前集群未启用 Perses 相关能力或当前账号权限不足，请联系管理员确认启用的组件和权限。
- Perses 使用自身的仪表板格式；控制台检测到 Grafana 仪表板 JSON 时可尝试自动迁移为 Perses 格式，但并非所有 Grafana 功能都受支持，迁移结果可能不完整。
- 创建、导入、编辑、查询和权限管理等操作以当前版本页面实际提供的功能为准；需要 Grafana 兼容的复杂可视化时，优先使用 Grafana 仪表板。

## 调整时间范围与刷新

1. 右上角时间选择器支持相对时间（如最近 15 分钟、1 小时、24 小时）和绝对时间范围。
2. 刷新间隔可选关闭、5 秒、10 秒、30 秒、1 分钟等；排查实时问题时再开启较高频率，避免频繁查询。
3. 相对时间会随页面刷新滚动，绝对时间固定不变，适合复盘和截图。
4. 时间范围会影响所有面板的查询结果，也会影响面板告警的预览结果。

## 使用模板变量过滤

仪表盘顶部通常会提供 `cluster`、`namespace`、`pod`、`node` 等变量：

- 选择 **All** 查看全部范围，或选择单个集群、命名空间、Pod、节点。
- 支持多选的变量可以同时选择多个值。
- 变量之间可能存在联动，例如切换集群后，命名空间选项会随之更新。
- 变量值会写入 URL，便于在团队内分享同一筛选条件。

## 查看面板

1. 将鼠标悬停在图表上可以查看具体时间点的数值；点击图例中的 series 可以高亮或隐藏该序列。
2. 打开面板右上角菜单：
   - **View**：全屏查看该面板；
   - **Edit**：查看或修改查询与可视化配置（需要编辑权限）；
   - **Inspect → Data**：查看原始查询结果；
   - **Inspect → Query**：查看实际执行的查询语句；
   - **Inspect → JSON**：查看面板定义。
3. 表格面板支持按列排序；状态卡片和阈值颜色用于快速判断异常。
4. 面板标题旁的说明图标通常会给出指标含义、单位或统计口径。

## 分享与导出

- **Share → Link**：复制带时间范围和变量值的链接。
- **Share → Snapshot**：生成只读快照，适合发给没有集群权限的同事。
- **Share → Embed**：获取可嵌入其他页面的链接。
- **Export CSV**：导出表格面板数据；**Export JSON**：导出仪表盘定义，便于备份或导入其他环境。

## 面板告警

1. 在 Grafana 面板菜单中选择 **More → Alert rule**，可以基于该面板的查询创建 Grafana 告警规则。
2. Grafana 告警规则需要配置评估间隔、触发条件以及 Grafana 的联络点（Contact points）和通知策略（Notification policies）。
3. 面板告警由 Grafana 直接评估和发送，不经过 **观察 → 告警配置** 中的 Alertmanager；如果需要统一的 Prometheus/Alertmanager 告警路由，请在 **观察 → PrometheusRule 规则** 中维护 Prometheus 规则。
4. 只有具备编辑权限的用户才能创建或修改 Grafana 告警规则。

## 权限说明

- 通过 OIDC/SSO 登录的普通用户默认是 **Viewer**，可以查看仪表盘，不能保存修改。
- 管理员可以在 Grafana 中为用户或团队授予 Viewer、Editor、Admin 权限，也可以按文件夹设置权限。
- 看不到某个仪表盘时，先确认所属文件夹的权限，而不是仪表盘本身被删除。
- 生产环境建议限制 Editor 权限，避免误改共享仪表盘和告警规则。

## 常见问题

### 面板显示 No data

1. 检查时间范围是否覆盖了数据产生的时间。
2. 检查模板变量是否选择了不存在的集群、命名空间或 Pod。
3. 检查数据源是否正常，以及对应组件是否在采集数据。

### 仪表盘打开很慢

缩小时间范围、减少同时展示的 series，或降低自动刷新频率。查询范围过大时，Grafana 和 Prometheus 的响应都会变慢。

### 看不到某个仪表盘

通常是文件夹权限不足。联系管理员确认账号或团队是否拥有该文件夹的查看权限。

### 修改后刷新又恢复

Viewer 权限不能保存修改；即使是 Editor，也需要点击保存并确认覆盖，未保存的修改会在刷新后丢失。

### 告警没有发送

先确认是 **Grafana 告警** 还是 **Prometheus/Alertmanager 告警**：Grafana 告警检查告警规则、联络点和通知策略；Prometheus/Alertmanager 告警检查 **观察 → 告警配置** 中的路由和接收器，并可在 **管理 → 通知 → 通知记录** 中查看平台通知投递结果。

## 相关文档

- [监控概览](/docs/observability/monitoring/)
- [告警配置](/docs/observability/alerting/)
- [日志](/docs/observability/logging/)
- [事件中心](/docs/observability/events/)
