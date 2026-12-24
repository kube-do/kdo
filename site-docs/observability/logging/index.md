---
title: "日志(Logging)"
description: "KDO 日志能力通过 Vector 采集容器与系统日志并转发到 LokiStack/Loki，可在 观察 → 聚合日志 或 Grafana 中检索和分析。"
sidebar_position: 4
doc_type: explanation
audience: [admin, developer]
owner: docs-ops
last_reviewed: 2026-12-22
status: stable
---

## 介绍

应用日志可以让你了解应用内部的运行状况，对调试问题、监控集群活动和故障排查非常有用。容器化应用最常见、最推荐的日志方式是写入标准输出（stdout）和标准错误（stderr），再由集群日志采集组件统一收集。

KDO 当前日志主线使用 **Vector** 采集日志并转发到 **LokiStack/Loki** 存储，最终通过 Grafana 或 Console 的 **观察 → 聚合日志** 查询。是否启用日志组件取决于安装配置和集群能力；未启用日志能力时，Console 不显示聚合日志入口。

## 概览

全局日志的主要用途是帮助开发人员和运维人员理解、分析和排查应用日志数据。

### 主要功能

1. **监测应用**：查看应用请求、错误和吞吐相关日志，辅助发现异常行为。
2. **调试和故障排除**：按命名空间、容器组、容器和关键字快速定位错误日志。
3. **安全审计**：结合日志检索检查异常访问和未授权尝试；长期审计应使用专门的审计日志存储方案。
4. **性能分析**：通过日志聚类或基于日志的指标观察错误率和响应延迟趋势。

## KDO 日志平台（Grafana Loki）

:::note

KDO 日志存储基于 [Grafana Loki](https://grafana.com/docs/loki/latest/)。Loki 通过标签（label）索引日志流，而不是对日志正文建立全文索引，因此索引较小；日志正文被压缩成块（chunk）保存，从而降低存储成本。

:::

### Grafana Loki 架构

![Loki 架构](imgs/loki.webp)

1. 日志代理从容器、Pod、文件或系统日志中采集日志。
2. 在 Kubernetes 中，采集代理通常以 DaemonSet 形式部署在每个节点上，以收集该节点所有容器的日志。
3. **KDO 当前主线使用 Vector 作为采集代理**：Vector 收集日志、添加标签并转发到 LokiStack/Loki。部分 Loki 部署或上游示例可能使用 Promtail，但不要将 Promtail 当作 KDO 当前默认采集组件。
4. Loki 接收日志后按日志流组织并存储为块，每个块带有标签和时间戳，同时维护索引以便按标签和时间检索。
5. 查询时使用 LogQL 按标签和内容过滤、聚合和分析日志。
6. 将 Loki 配置为 Grafana 数据源后，可以在 Grafana 中查询和可视化日志；Console 也提供 **观察 → 聚合日志** 页面。

### Grafana Loki 组件

:::note

Grafana Loki 常见组件包括采集代理（KDO 主线为 Vector）、distributor、ingester、querier、ruler、query frontend 和 Grafana。

:::

1. **Vector（采集代理）**：从节点和容器采集日志，添加标签后转发到 LokiStack/Loki。KDO 当前日志主线使用 Vector；具体采集配置以安装部署的日志组件为准。
2. **Distributor**：接收采集代理发送的日志，校验标签和时间戳等约束，并按一致性哈希分发到 ingester。
3. **Ingester**：在内存和本地存储中维护日志块，按配置写入长期存储并应用保留策略。
4. **Ruler**：基于 LogQL 将日志转换为指标或评估日志告警规则，并通过配置的通知渠道发送告警。
5. **Querier**：使用 LogQL 从 ingester 和长期存储中查询日志，并聚合查询结果。
6. **Query Frontend**：拆分大查询、缓存查询结果并协调 querier，降低大时间范围查询的资源压力。
7. **Grafana**：作为查询和可视化界面，通过 LogQL 查询 Loki 数据源并展示日志或日志统计。

### 日志存储

Loki 将日志数据压缩成块，并按时间、标签和索引组织。日志块和索引可以保存在配置的对象存储、持久性卷或文件系统中。**KDO 平台默认存储选择和路径以安装配置及 LokiStack/Loki 自定义资源为准**；`/var/lib/loki/chunks`、`/var/lib/loki/index` 仅是某些本地文件系统部署示例中的路径，不是 KDO 平台默认值。请根据实际部署规划存储容量、保留周期和备份策略。

### Grafana Loki 的特点

1. **低成本**：避免全文索引并高效压缩，减少存储空间和计算资源消耗。
2. **简单性**：架构相对简单，易于部署和维护。
3. **与 Prometheus 类似**：使用标签概念和类似 PromQL 的 LogQL，便于与 Prometheus 配合使用。
4. **查询语言**：使用 LogQL 过滤和聚合日志。
5. **与 Grafana 集成**：可在 Grafana 中查询和可视化日志数据。

### Grafana Loki 与 EFK Stack 的区别

| Grafana Loki | EFK Stack |
|---|---|
| Loki 存储日志，使用 Grafana 可视化日志 | EFK Stack 使用 Elasticsearch 存储日志、Logstash 处理日志、Kibana 可视化日志 |
| Loki 压缩日志并存储为块 | EFK Stack 将日志条目索引存储在 Elasticsearch 中 |
| 主要按标签索引，资源占用较低 | 功能丰富，资源占用通常较高 |
| 水平扩展 | 可按组件扩展，但运维复杂度较高 |
| 使用 Grafana 可视化日志 | 使用 Kibana 可视化日志 |

## 日志数据流

```mermaid
flowchart TD
    A[容器标准输出与标准错误] --> B[Vector 日志代理<br/>按节点以 DaemonSet 方式运行]
    B --> C[添加标签并转发到 LokiStack/Loki]
    C --> D[Distributor 校验并一致性哈希分发]
    D --> E[Ingester 写入日志块与索引]
    E --> F[对象存储或持久性存储长期保存]
    F --> G[Querier 使用 LogQL 查询]
    E --> G
    G --> H[Query Frontend 拆分并缓存查询]
    H --> I[Grafana 仪表板展示]
    H --> J[Console 观察 → 聚合日志]
    E --> K[Ruler 将日志转为指标并评估日志告警]
    K --> L[Alertmanager 或配置的通知渠道]
```

日志先经 Vector 采集并打标签，再由 LokiStack/Loki 分发、存储和查询；Console 聚合日志页和 Grafana 查询同一份日志数据。

## 日志访问

访问日志主要有两种方式：

### 容器组页面访问

:::note

在容器组详情页有 `日志` 和 `聚合日志` 两个标签页：`日志` 显示当前容器打印到标准输出（stdout）的日志；`聚合日志` 显示已采集并存储在 KDO 日志平台中的日志（需要启用日志组件）。

:::

<video class="doc-video" controls muted loop autoplay playsinline preload="metadata" aria-label="查看 Pod 日志" poster="/media/docs/observability/logging/imgs/pod-log-poster.webp"><source src="/media/docs/observability/logging/imgs/pod-log.mp4" type="video/mp4" /></video>

### 观察 → 聚合日志访问

:::note

在 KDO 控制台左侧打开 **观察**，进入 **聚合日志**，可以根据容器组（Pod）、命名空间（Namespace）、内容（Content）、容器（Container）查找日志。该入口适合容器组已经被销毁、无法从容器组详情页查看日志的场景。日志组件未启用时，该入口不可用。

:::

<video class="doc-video" controls muted loop autoplay playsinline preload="metadata" aria-label="在观察 → 聚合日志中查看命名空间日志" poster="/media/docs/observability/logging/imgs/namespace-log-poster.webp"><source src="/media/docs/observability/logging/imgs/namespace-log.mp4" type="video/mp4" /></video>

## 常用 LogQL 查询

Loki 使用 LogQL 查询日志。一个查询通常由**日志流选择器**和**过滤/聚合表达式**组成。以下示例中的 `<namespace>`、`<pod>`、`<container>` 是占位符，请替换为实际标签值，不要假设命名空间固定为某个名称。

### 选择日志流

| 目标 | 示例 |
|---|---|
| 查看某个命名空间 | `{namespace="<namespace>"}` |
| 查看某个 Pod | `{namespace="<namespace>", pod="<pod>"}` |
| 按 Pod 前缀匹配 | `{namespace="<namespace>", pod=~"<pod-prefix>-.*"}` |
| 按容器过滤 | `{namespace="<namespace>", container="<container>"}` |

### 过滤日志内容

| 目标 | 示例 | 说明 |
|---|---|---|
| 包含关键字 | `{namespace="<namespace>"} |= "error"` | 大小写敏感 |
| 排除关键字 | `{namespace="<namespace>"} != "healthcheck"` | 过滤探针等噪声 |
| 正则匹配 | `{namespace="<namespace>"} \|~ "(?i)timeout\|deadline exceeded"` | `(?i)` 表示忽略大小写 |
| JSON 字段过滤 | `{namespace="<namespace>"} \| json \| level="error"` | 应用需输出 JSON 日志 |
| logfmt 字段过滤 | `{namespace="<namespace>"} \| logfmt \| status >= 500` | 应用需输出 logfmt |
| 链路追踪 | `{namespace="<namespace>"} \|= "<trace-id>"` | 结合应用日志中的 trace ID |

### 聚合与统计

```logql
# 每个 Pod 每秒错误日志速率
sum by (pod) (rate({namespace="<namespace>"} |= "error" [5m]))

# 错误日志最多的前 10 个 Pod
topk(10, sum by (pod) (rate({namespace="<namespace>"} |= "error" [5m])))

# 统计 5 分钟内日志总量
sum(count_over_time({namespace="<namespace>"}[5m]))
```

:::tip

先用标签缩小命名空间和时间范围，再加关键字或 JSON 过滤。尽量避免大范围正则和超长时间窗口，否则查询会变慢甚至超时。

:::

## 日志排障

### 看不到日志

1. 确认 Pod 处于 `Running` 状态，容器没有反复重启。
2. 确认应用把日志写到标准输出或标准错误，而不是只写容器内文件。
3. 检查命名空间、Pod、容器和时间范围是否选对。
4. 在容器组详情页查看 `日志`，在 **观察 → 聚合日志** 查看已采集日志；Pod 已销毁时优先使用 **观察 → 聚合日志**。
5. 如果所有应用都没有日志，检查日志组件是否启用、Vector 采集组件和 LokiStack/Loki 是否正常。

### 日志延迟

- 日志从产生到可查询通常有秒级延迟；持续几分钟仍无日志时，检查 Vector 和 LokiStack/Loki 写入链路。
- 节点时间不同步会导致时间范围查询异常，确认节点 NTP 正常。

### 日志被截断或多行日志被拆开

- 单条日志过长时可能被截断，建议拆分大对象或只输出关键字段。
- 多行堆栈建议输出为 JSON 字段，或使用支持的多行（multiline）配置，避免每一行变成独立日志。

### 查询慢或超时

- 缩小时间范围，先按 `namespace`、`pod`、`container` 过滤。
- 避免 `.*error.*` 这类大范围正则，优先使用 `|=` 精确子串。
- 高频查询可以改为基于日志的指标或告警规则，不要反复扫描大量原始日志。

### 权限不足

日志按命名空间隔离。只能查看有权限的项目和环境；需要跨命名空间排障时，联系管理员为账号授予临时或相应的排障权限，不要共享管理员账号。

## 最佳实践

- **输出到标准输出/标准错误**：不要只写容器内文件，否则采集组件无法获取。
- **使用结构化日志**：优先 JSON，至少包含 `level`、`time`、`service`、`trace_id` 等字段。
- **统一级别**：使用 `debug`、`info`、`warn`、`error`，避免自定义级别导致过滤困难。
- **不要记录敏感信息**：密码、Token、身份证号、完整请求体等必须脱敏。
- **控制日志量**：高频健康检查、心跳等日志降级或采样，避免淹没错误日志。
- **保留 trace ID**：在网关、应用和下游服务之间传递同一个 ID，便于跨服务检索。
- **配置保留策略**：按合规和排障需求设置保留天数，定期评估存储成本。

## 相关文档

- [容器组（Pod）](/docs/developer/workloads/pods/)：查看单个 Pod 的日志、事件和终端
- [事件（Event）](/docs/observability/events/)：排查调度、镜像、挂载和驱逐问题
- [监控与告警](/docs/observability/monitoring/)：用指标和告警发现日志之外的异常
- [仪表盘](/docs/observability/dashboards/)：查看日志相关的统计面板
- [告警配置](/docs/observability/alerting/)：把错误日志转化为告警
- [本地终端](/docs/developer/dev-environments/terminal/localshell/)：使用 `kubectl logs` 在本地排查
