---
title: "告警配置（Alertmanager）"
description: "在 KDO 控制台的 观察 → 告警配置 中维护 Alertmanager 路由、接收器、抑制规则和全局参数，把 Prometheus 告警发送到邮件、Webhook、Slack、企业微信、钉钉或 PagerDuty。"
sidebar_position: 2
doc_type: how-to
audience: [admin]
owner: docs-ops
last_reviewed: 2026-12-22
status: stable
---

## 适用场景

当集群已经接入 Prometheus 告警规则，需要把告警按项目、环境或严重级别发送给不同团队时，使用本页配置 Alertmanager。

典型场景：

- 按 `namespace`、`severity`、`app` 等标签把告警路由到不同接收器。
- 配置邮件、Webhook、Slack、企业微信、钉钉或 PagerDuty 通知。
- 用抑制规则压掉由同一个根因引发的重复告警。
- 通过 YAML 编辑器维护模板、子路由等高级配置。

## 前置条件

- 已安装 KDO 可观测性组件，Prometheus 与 Alertmanager 正常运行。
- 具有集群管理员或可观测性管理权限。
- 已确认通知渠道的地址、账号或 Webhook/机器人凭据可用。
- 邮件通知需要可访问的 SMTP 服务并允许发件地址；企业微信需要企业 ID、应用 AgentId 与 API Secret；钉钉需要机器人 Access Token 或自定义 Webhook 地址；Slack 需要 Incoming Webhook 地址。

## 配置入口

在 KDO 控制台进入 **观察 → 告警配置**，打开 Alertmanager 配置页。页面提供两个标签页：

| 标签页 | 适用场景 |
|---|---|
| **详情（Details）** | 表单化查看和编辑告警路由、全局参数、模板列表、抑制规则和接收器，适合日常运维 |
| **YAML** | 直接编辑完整 `alertmanager.yaml`，适合子路由、模板和批量调整等高级场景 |

控制台默认读取 `monitoring` 命名空间中的 `alertmanager-main` Secret；如果实际部署使用其他命名空间或 Secret，请以集群部署配置为准。

配置最终写入该 Secret 的 `data.alertmanager.yaml`。表单保存时只修改发生变化的字段，避免覆盖手工维护的其他配置。

:::note

**观察 → 告警配置** 只管理 Alertmanager 接收器和路由。以下能力属于独立链路：

- **Prometheus 告警规则**：在 **观察 → PrometheusRule 规则** 和 **观察 → 警报 / 监控告警** 中维护与查看。
- **Grafana 告警**：在 Grafana 的 **Alerting** 中配置告警规则、Contact points 和 Notification policies，由 Grafana 自行评估和发送，不使用 Alertmanager 配置。
- **平台通知中心**：**管理 → 通知** 管理企业微信、钉钉、飞书、Webhook 等平台通知渠道和投递记录；Alertmanager 告警可通过通知服务进入平台通知，但其接收器字段与本页 Alertmanager 接收器不同。

:::

## 核心概念

```mermaid
flowchart LR
    A[PrometheusRule 规则] --> B[Prometheus 评估]
    B --> C[Alertmanager Route]
    C --> D{标签匹配}
    D -->|匹配子路由| E[子路由]
    D -->|无匹配| F[默认接收器]
    E --> G[Receiver 接收器]
    F --> G
    G --> H[邮件 / Webhook / Slack / 企业微信 / 钉钉 / PagerDuty]
    I[InhibitRule 抑制规则] --> G
    P[平台通知中心] --> Q[通知渠道与投递记录]
```

| 对象 | 作用 |
|---|---|
| **Route** | 根据标签把告警分配到接收器，并控制分组和发送节奏 |
| **Receiver** | 告警的发送目的地，一个接收器可以包含一种或多种通知方式 |
| **InhibitRule** | 当某类告警已经触发时，抑制另一类相关告警 |
| **Global** | SMTP、Slack、PagerDuty URL 等跨接收器共享的默认参数 |
| **Template** | 自定义通知标题和正文的模板文件；详情页展示已有模板，复杂模板在 YAML 中维护 |

## 配置告警路由 {#routing}

路由决定“哪条告警发给谁”。在 **详情 → Alertmanager 全局 / 告警路由** 区域点击 **编辑**，弹窗提供以下字段：

| 字段 | 说明 |
|---|---|
| **Default receiver（默认接收器）** | 没有子路由匹配时使用的接收器 |
| **Group by** | 分组标签，逗号分隔，例如 `namespace, alertname, severity` |
| **Group wait** | 新告警组首次发送前的等待时间，用于合并同一批告警，例如 `30s` |
| **Group interval** | 同一分组内新告警再次发送的间隔，例如 `5m` |
| **Repeat interval** | 同一告警持续触发时的重复通知间隔，例如 `3h` |
| **Matchers** | 顶层路由匹配条件，每行一个表达式，例如 `severity = critical` |

建议：

- 至少按 `namespace` 分组，避免不同项目的告警互相淹没。
- 严重级别高的告警使用更短的 `group_wait` 和 `repeat_interval`。
- 子路由条件从具体到宽泛，最后保留默认接收器兜底。
- 修改路由后先触发一条测试告警验证，再逐步扩大匹配范围。

## 配置接收器 {#receivers}

在 **详情 → Receivers** 中创建或编辑接收器。接收器名称需要唯一，并至少配置一种通知方式。详情页表单适合单集成类型的简单接收器；包含多个集成类型或子路由的接收器需要通过 **YAML** 编辑或跳转到 YAML 页面。

### 邮件（Email）

| 字段 | 必填 | 说明 |
|---|---|---|
| **To address（目标地址）** | 是 | 收件人地址，多个地址按页面/Alertmanager 支持的格式填写 |
| **From address（来源地址）** | 是 | 发件人地址 |
| **SMTP smarthost** | 是 | SMTP 地址和端口，例如 `smtp.example.com:587` |
| **SMTP hello（HELO）** | 是 | 向 SMTP 服务器标识的主机名，例如 `localhost` |
| **Auth username** | 否 | SMTP 认证用户名 |
| **Auth password (LOGIN/PLAIN)** | 否 | SMTP 认证密码 |
| **Auth identity (PLAIN)** | 否 | PLAIN 认证的 identity |
| **Auth secret** | 否 | CRAM-MD5 认证使用的密钥 |
| **Require TLS** | 否 | 是否要求使用 TLS |
| **Send resolved** | 否 | 告警恢复时是否发送通知 |
| **Body of email notifications (HTML)** | 否 | 高级配置中的 HTML 正文模板 |

邮件接收器支持 **Save as default SMTP configuration**：勾选后把 SMTP 配置写入全局 `global` 字段，供后续邮件接收器默认复用。

### Webhook

| 字段 | 必填 | 说明 |
|---|---|---|
| **URL** | 是 | 接收 HTTP POST 请求的端点 |
| **Send resolved** | 否 | 告警恢复时是否发送通知 |

Webhook 请求体为 Alertmanager 标准 JSON，适合接入自建接收网关、自动化平台或消息适配器。

### Slack

| 字段 | 必填 | 说明 |
|---|---|---|
| **Slack API URL** | 是 | Slack Incoming Webhook 地址；可勾选 **Save as default Slack API URL** 写入全局默认值 |
| **Channel** | 是 | 目标频道或用户，例如 `#alerts` |
| **Username** | 是 | 高级配置中的发送者显示名称 |
| **Icon** | 否 | 高级配置中的图标 URL 或 Emoji |
| **Send resolved** | 否 | 告警恢复时是否发送通知 |
| **Link names / Title / Text** | 否 | 高级配置中的消息格式选项 |

### 企业微信（WeChat Work）

| 字段 | 必填 | 说明 |
|---|---|---|
| **Corp ID（企业ID）** | 是 | 企业微信企业 ID |
| **Agent ID（应用 AgentId）** | 是 | 企业微信自建应用 Agent ID |
| **API Secret（API 密钥）** | 是 | 企业微信应用 API Secret |
| **To User** | 否 | 接收成员，默认 `@all` |
| **To Party** | 否 | 接收部门 ID |
| **To Tag** | 否 | 接收标签 ID |
| **Message template** | 否 | 消息模板，默认使用内置模板 |
| **API URL** | 否 | 企业微信 API 地址，默认 `https://qyapi.weixin.qq.com/cgi-bin/` |
| **Send resolved** | 否 | 告警恢复时是否发送通知 |

### 钉钉（DingTalk）

| 字段 | 必填 | 说明 |
|---|---|---|
| **Access Token** | 是 | 钉钉群机器人 Access Token；未填写 Custom Webhook URL 时用于生成机器人 Webhook 地址 |
| **Secret** | 否 | 钉钉机器人加签密钥（开启加签时填写） |
| **Custom Webhook URL** | 否 | 高级配置中的自定义 Webhook 地址，适合通过 `prometheus-webhook-dingtalk` 等适配器发送；填写后优先使用该地址 |
| **Send resolved** | 否 | 告警恢复时是否发送通知 |

Alertmanager 没有原生的钉钉接收器类型；控制台表单会把钉钉配置保存为 `webhook_configs` 接收器，直接向钉钉机器人地址或自定义 Webhook 地址发送请求。若需要适配钉钉消息格式，请将 Custom Webhook URL 指向可用的适配器服务。

### PagerDuty

| 字段 | 必填 | 说明 |
|---|---|---|
| **Integration type** | 是 | Events API v2 或 Prometheus |
| **Routing key** | 条件必填 | 选择 Events API v2 时使用 |
| **Service key** | 条件必填 | 选择 Prometheus 集成时使用 |
| **PagerDuty URL** | 是 | 默认 `https://events.pagerduty.com/v2/enqueue`，可勾选保存为全局默认值 |
| **Client / Client URL / Description / Severity** | 否 | 高级配置中的客户端和事件详情 |
| **Send resolved** | 否 | 告警恢复时是否发送通知 |

## 配置抑制规则 {#inhibit}

抑制规则用于“已经有更严重的告警时，不再发送次要告警”。例如节点下线时，抑制该节点上所有 Pod 的重复告警。

在 **详情 → 抑制规则** 中点击 **创建 Inhibit Rule**，表单字段包括：

| 字段 | 说明 |
|---|---|
| **Source match** | 触发抑制的源告警标签，每行一个 `key=value` |
| **Source match regex** | 触发抑制的源告警正则匹配，每行一个 `key=regex` |
| **Target match** | 被抑制的目标告警标签，每行一个 `key=value` |
| **Target match regex** | 被抑制的目标告警正则匹配，每行一个 `key=regex` |
| **Equal** | 源告警和目标告警必须相同的标签名，逗号分隔，例如 `namespace, alertname` |

配置时先确定根因告警，再选择受影响的告警范围。`Equal` 不要留空，否则可能抑制范围过大。

## 全局参数与模板

在 **详情 → Alertmanager 全局** 中点击 **编辑全局配置**，可以维护跨接收器共享的参数，例如：

- `resolve_timeout`
- 企业微信 `wechat_api_url`、`wechat_api_secret`、`wechat_api_corp_id`
- SMTP `smtp_smarthost`、`smtp_from`、`smtp_hello`、`smtp_auth_username`、`smtp_auth_password`、`smtp_auth_identity`、`smtp_auth_secret`、`smtp_require_tls`
- Slack `slack_api_url`
- PagerDuty `pagerduty_url` 以及 OpsGenie、VictorOps、Telegram、Webex 等全局地址

详情页的 **模板** 区域展示当前配置中的模板列表；复杂模板建议在 **YAML** 标签页维护。

## 使用 YAML 编辑器 {#yaml}

切换到 **YAML** 标签页可以直接编辑完整 `alertmanager.yaml`，适合以下场景：

- 配置多级子路由。
- 引用自定义通知模板。
- 批量调整接收器。
- 从现有 Alertmanager 迁移配置。

保存前确认：

1. YAML 缩进和字段名正确。
2. 接收器名称与路由引用一致。
3. Secret 中的配置没有被其他控制器覆盖。
4. 保存后 Alertmanager 能正常热加载，无配置错误日志。

:::warning

YAML 编辑器会写入完整配置。手工删除字段前先备份，避免覆盖平台自动维护的全局参数或接收器配置。

:::

## 配置如何生效

```mermaid
sequenceDiagram
    participant U as 管理员
    participant C as KDO Console
    participant S as Secret monitoring/alertmanager-main
    participant A as Alertmanager
    participant R as 通知渠道
    U->>C: 保存路由/接收器/抑制规则
    C->>S: 更新 data.alertmanager.yaml
    S-->>A: 配置变更
    A->>A: 热加载配置
    A->>R: 按路由发送告警
```

表单保存时只更新发生变化的字段，避免覆盖手工维护的其他配置。保存成功后通常不需要重启 Alertmanager Pod；如果配置无效，Alertmanager 会保留上一份有效配置并在日志中报错。

## 与 Grafana 告警、通知中心的边界

```mermaid
flowchart TD
    A[Prometheus 告警规则<br/>PrometheusRule] --> B[Prometheus 评估]
    B --> C[Alertmanager：路由/分组/静默/抑制]
    C --> D[本页配置的接收器]
    C --> E[通知中心：平台通知渠道与投递记录]
    F[Grafana 仪表板/数据源] --> G[Grafana 告警规则评估]
    G --> H[Grafana Contact points / Notification policies]
    H --> I[Grafana 通知目标]
```

- **Alertmanager**：处理 Prometheus 规则产生的告警，负责分组、静默、抑制和路由；接收器配置在本页 **观察 → 告警配置**。
- **Grafana 告警**：在 Grafana 的 Alerting 中独立配置和评估，适合 Grafana 面板或数据源告警；它不读取本页的 Alertmanager 路由，也不会自动写入 Alertmanager 配置。
- **通知中心**：**管理 → 通知** 中配置企业微信、钉钉、飞书、Webhook 等平台通知渠道、通知规则和投递记录；与 Alertmanager 接收器是两套独立配置，告警事件可由通知服务记录并发送到平台渠道。

## 验证

1. 在 **观察 → 告警配置** 确认路由、接收器和抑制规则已保存。
2. 在 **观察 → PrometheusRule 规则** 准备并启用测试规则，或在 **观察 → 警报 / 监控告警** 触发一条测试告警。
3. 在 **观察 → 监控告警**（或 **观察 → 警报**）查看告警是否进入 Firing；必要时在 **观察 → 事件** 查看关联事件。
4. 检查接收器是否收到通知；邮件检查垃圾箱和 SMTP 日志，钉钉/企业微信检查机器人或应用权限。
5. 如果未收到，先确认告警标签是否匹配路由的 matchers，再检查接收器配置和 Alertmanager 日志。

## 常见问题

### 告警没有发送到任何接收器

- 检查告警标签是否匹配子路由的 matchers。
- 检查默认接收器是否存在。
- 检查接收器名称是否与路由引用的名称完全一致。
- 查看 Alertmanager 日志中是否有配置加载或通知发送错误。

### 通知重复或过多

- 增大 `group_interval` 或 `repeat_interval`。
- 调整 `group_by`，把同一类告警合并到一个分组。
- 为根因告警配置抑制规则，压掉衍生告警。

### 修改后没有生效

- 确认保存的是 Alertmanager 所在命名空间的 Secret（默认 `monitoring/alertmanager-main`）。
- 检查是否有其他控制器覆盖了 `alertmanager.yaml`。
- 查看 Alertmanager 日志中的配置热加载结果。
- 确认浏览器没有缓存旧页面。

### 邮件发送失败

- 确认 SMTP 地址、端口、用户名、密码、`SMTP hello`（HELO）和发件地址正确。
- 确认集群网络可以访问 SMTP 服务。
- 检查是否需要 TLS，以及发件人地址是否被 SMTP 服务允许。
- 查看 Alertmanager 日志中的 SMTP 错误。

### 钉钉或企业微信没有收到通知

- 钉钉：确认 Access Token、加签 Secret 或 Custom Webhook URL 可用，并确认是否需要通过适配器转换消息格式。
- 企业微信：确认 Corp ID、Agent ID、API Secret 与自建应用配置一致，且应用可见范围包含接收人或部门。
- 在 **管理 → 通知 → 通知记录** 中确认是否走的是平台通知中心链路；两条链路的配置和排障位置不同。

## 相关链接

- [监控与告警规则](/docs/observability/monitoring/)
- [仪表盘](/docs/observability/dashboards/)
- [事件与告警历史](/docs/observability/events/)
- [日志检索](/docs/observability/logging/)
- [通知中心](/docs/admin/notifications/)
- [平台配置](/docs/admin/platform-config/)
- [可观测性概览](/docs/observability/)
