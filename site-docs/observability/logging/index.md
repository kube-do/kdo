---
title: "日志(Logging)"
description: "应用日志可以让你了解应用内部的运行状况。日志对调试问题和监控集群活动非常有用。 大部分现代化应用都有某种日志记录机制。同样地，容器引擎也被设计成支持日志记录。 针对容器化应用，最简单且最广泛采用的日志记录方式就是写入标准输出和标准错误流。"
sidebar_position: 4
doc_type: explanation
audience: [admin, developer]
owner: docs-ops
last_reviewed: 2026-12-22
status: stable
---

## 介绍

:::note

应用日志可以让你了解应用内部的运行状况。日志对调试问题和监控集群活动非常有用。 
大部分现代化应用都有某种日志记录机制。同样地，容器引擎也被设计成支持日志记录。
针对容器化应用，最简单且最广泛采用的日志记录方式就是写入标准输出和标准错误流。

:::

## 概览
全局日志的主要用途是帮助开发人员和运维人员更好地理解和分析应用程序日志数据，以便更快地诊断和解决问题。

### 主要功能

全局日志主要用途包括监测应用、调试和故障排除、安全审计、优化应用程序性能等方面

1. **监测应用：** 通过展示应用程序日志，可以帮助开发人员监测应用程序的性能和行为，例如请求延迟、吞吐量、错误率等。这些指标可以帮助开发人员及时发现潜在的问题，并加以解决。

2. **调试和故障排除：** 全局日志可以帮助开发人员在应用程序中快速查找和定位错误和异常，以便更快地进行故障排除。例如，开发人员可以使用Grafana展示最近的错误日志，以便找出哪些组件或服务出现了问题。

3. **安全审计：** 全局日志可以帮助安全团队监测应用程序的安全性，例如检查是否有未经授权的访问尝试、异常请求等。通过展示应用程序日志，Grafana可以帮助安全团队更好地理解应用程序的行为，并检测潜在的安全问题。

4. **优化应用程序性能：** 通过展示应用程序日志，可以帮助开发人员识别应用程序中的性能瓶颈和瓶颈来源，以便优化应用程序的性能。

## kdo日志平台(Grafana Loki)

:::note

kdo的日志平台采用基于[Grafana Loki](https://grafana.com/docs/loki/latest/), 它是由 Grafana Labs 开发的一个开源的日志聚合系统，它被设计为易于操作且成本效益高。
通过标签(label)来索引日志流，而不是对日志内容本身进行索引，这使得它的索引非常小。日志数据本身则被压缩成大块(chunk)存储，从而降低了存储成本。

:::

###  Grafana Loki架构

![loki.webp](imgs/loki.webp)

1. 在 Grafana Loki 中，agent 负责从文件、容器、pod、应用程序和系统日志中收集日志。
2. Loki 使用日志收集代理（agent）来收集日志，如果您在 Kubernetes 中使用 Loki，代理将作为守护程序集(Daemonset)部署，因为我们需要来自集群每个可用节点的日志。
3. Promtail 是该架构中使用的代理（agent），Promtail 收集日志，然后过滤和压缩日志以节省存储空间。
4. 压缩日志后，它会为日志提供一个标签并将其发送给 Loki。
5. 从 Promtail 接收到日志之后，Loki 将每个日志存储为一个块，该块将日志消息收集在一个文件中，以节省存储空间和有效检索。
它还为块提供标签和时间戳。每当存储块时，它都会为每个块创建一个索引，其中包含块的时间戳、标签和位置。
6. Loki 使用 LogQL 查询语言查询日志，LogQL 允许我们根据我们选择的标签和值过滤、聚合和分析日志。
7. 通过将 Loki 添加到 Grafana，您可以可视化查询的日志或使用 LogCLI 从 CLI 查询日志。

### Grafana Loki 组件

:::note

Grafana Loki 包含很多组件，promtail、distributor、ingester、querier、ruler、query frontend、Grafana。

:::

1. **Promtail/Vector:** 
Promtail/Vector 是充当 Loki 的日志代理（agent）的重要组件。它的功能是从系统中收集每个日志，标记它，然后将其发送给 Loki。Loki 从本地日志文件和系统日志中收集日志。 
您必须在要收集日志的每个系统中安装 Promtail/Vector， KDO平台使用的是Vector，它与Promtail类似，但是它支持更多的日志格式，如JSON、XML、CSV等。

2. **Distributor:** 
Distributor 是一个无状态组件，负责处理和验证从日志代理（如 Promtail）接收的日志，并将日志分发到 ingester。
当 Distributor 收到日志时，它首先验证日志是否符合配置，例如有效标签、不是较旧的时间戳以及日志是否太长。
验证完成后，Distributor 会根据一致性哈希将日志分发到每个 ingester，以确保平均分配给每个可用的 ingester。

3. **Ingester:** 
Ingester 负责在其文件系统上存储和索引从 Distributor 收到的日志，并定期将日志传输到持久性存储（长期存储），如 S3。
Ingester 根据配置设置保留策略（自动日志删除时间）。
它使用时间序列数据库以一定的结构格式存储日志，这简化了高效查询和日志过期的过程。

4. **Ruler:** 
Ruler 是 Loki 的监控和告警组件，其作用是记录指标并根据收到的日志数据触发告警。它不是直接衡量指标，而是将日志数据转换为指标。
Ruler 监控日志并在检测到任何问题时发出通知，并通过电子邮件或 Slack 发送通知。

5. **Querier:** 
顾名思义，Querier 负责使用 LogQL 查询语言从存储和 ingester 中查询日志。它根据用户查询（如时间戳、标签等）过滤和聚合日志。
查询器缓存之前的查询，以防止一次又一次地查询相同的日志，它只查询一次具有相同时间戳、标签和日志消息的日志。

6. **Query Frontend:** 
Query Frontend 是一个与用户交互的无状态组件，它负责处理查询请求、执行查询以及通过 Grafana 仪表板可视化日志。
Query Frontend 将大型查询拆分为多个较小的查询，并同时运行所有查询，这可以防止大型查询在单个查询中导致内存问题，并有助于加快执行速度。

7. **Grafana:**
Grafana 是一个开源工具，可帮助查询、可视化和监控日志。我们可以将 Loki 与 Grafana 集成，并在仪表板、图表等方式可视化日志数据。
Grafana 使用查询语言 LogQL 与 Grafana 集成，我们也可以在 Grafana 中编写 LogQL 查询来过滤和查询日志。

8. **Log Storage**
Loki 存储日志数据，提高查询和接收日志的效率。它将日志数据压缩成块，根据时间进行组织，并为其提供标签和时间戳。然后，它以键值对格式为每个块创建一个索引，其中块时间戳和标签等。
例如，将块的索引视为一本书的索引。 `Chunks` 和 `Index` 可以存储在各种后端对象存储或文件系统中。 一旦存储了块，它就会为数据创建一个保留期，并根据保留期自动删除。
如果您使用文件系统作为存储，则块和索引的默认存储路径是 `/var/lib/loki/chunks` 和 `/var/lib/loki/index`。


###  Grafana Loki的特点包括
1. **低成本:** 通过避免全文索引和高效压缩，`Loki` 减少了所需的存储空间和计算资源。 
2. **简单性:** 架构相对简单，易于部署和维护。 
3. **与Prometheus类似:** 使用与 `Prometheus` 相同的标签概念，使得学习曲线平缓，并且可以很好地与 `Prometheus` 配合使用。 
4. **查询语言:** 提供了一个类似于 `PromQL` 的查询语言，用于查询和聚合日志数据。 
5. **集成:** 与 `Grafana` 深度集成，可以方便地在 `Grafana` 中可视化日志数据。

### Grafana Loki 和 EFK Stack 之间的区别


| Grafana Loki                    | EFK Stack                                                                 |
|:--------------------------------|:--------------------------------------------------------------------------|
| Loki 收集日志、存储日志，使用 Grafana 可视化日志 | EFK Stack 使用 Elasticsearch 来收集和存储日志，使用 Logstash 来解析和处理日志，使用 Kibana 来可视化日志 |
| Loki 压缩日志并将它们存储为块               | EFK Stack 将每个日志条目存储在 Elasticsearch 的 JSON 文件中                             |
| Loki 以其效率和可扩展性而闻名               | EFK 以其适应各种环境的能力而闻名                                                         |
| 水平缩放                            | 垂直缩放                                                                      |
| Loki 使用分布式架构                    | EFK Stack 使用客户端-服务器架构                                                     |
| 资源使用率低                          | 资源使用率高                                                                    |
| 使用 Grafana 可视化日志                | 使用 Kibana 可视化日志                                                           |



## 日志数据流

```mermaid
flowchart TD
    A[容器标准输出与标准错误] --> B[Vector 日志代理<br/>按节点以守护进程集运行]
    B --> C[添加标签并压缩日志块]
    C --> D[Distributor 校验并一致性哈希分发]
    D --> E[Ingester 写入日志块与索引]
    E --> F[对象存储或文件系统长期保存]
    F --> G[Querier 使用 LogQL 查询]
    E --> G
    G --> H[Query Frontend 拆分并缓存查询]
    H --> I[Grafana 仪表盘展示]
    I --> J[容器组日志页与聚合日志]
    E --> K[Ruler 将日志转为指标并告警]
    K --> L[邮件或 Slack 通知]
```

日志先经代理采集并打标签，再由 Distributor 分发、Ingester 落盘，Querier 按 LogQL 从内存与长期存储中汇总结果；Ruler 则基于同一份日志流生成告警。

## 日志访问

访问日志主要有两种方式: 

### 容器组页面访问

:::note

访问容器组菜单，有`日志`和`聚合日志`两个菜单，其中`日志`是当前容器组打印到标准输出(stdout)的日志，`聚合日志`是存储在[kdo日志平台](#kdo日志平台grafana-loki)的日志.

:::

<video class="doc-video" controls muted loop autoplay playsinline preload="metadata" aria-label="查看 Pod 日志" poster="/media/docs/observability/logging/imgs/pod-log-poster.webp"><source src="/media/docs/observability/logging/imgs/pod-log.mp4" type="video/mp4" /></video>


### 观察 → 日志访问

:::note

在 KDO 控制台左侧打开 **观察**，切换到 **日志** 页签，可以根据容器组（Pod）、命名空间（Namespace）、内容（Content）、容器（Container）查找日志。该入口适合容器组已经被销毁的应用，在容器组菜单无法查看日志时使用。

:::

<video class="doc-video" controls muted loop autoplay playsinline preload="metadata" aria-label="在观察 → 日志中查看命名空间日志" poster="/media/docs/observability/logging/imgs/namespace-log-poster.webp"><source src="/media/docs/observability/logging/imgs/namespace-log.mp4" type="video/mp4" /></video>

## 常用 LogQL 查询

Loki 使用 LogQL 查询日志。一个查询通常由**日志流选择器**和**过滤/聚合表达式**组成，例如 `{namespace="dev"} |= "error"`。

### 选择日志流

| 目标 | 示例 |
|---|---|
| 查看某个命名空间 | `{namespace="dev"}` |
| 查看某个 Pod | `{namespace="dev", pod="web-7d9f8c6b5-abcde"}` |
| 按 Pod 前缀匹配 | `{namespace="dev", pod=~"web-.*"}` |
| 按容器过滤 | `{namespace="dev", container="app"}` |

### 过滤日志内容

| 目标 | 示例 | 说明 |
|---|---|---|
| 包含关键字 | `{namespace="dev"} |= "error"` | 大小写敏感 |
| 排除关键字 | `{namespace="dev"} != "healthcheck"` | 过滤探针等噪声 |
| 正则匹配 | `{namespace="dev"} \|~ "(?i)timeout\|deadline exceeded"` | `(?i)` 表示忽略大小写 |
| JSON 字段过滤 | `{namespace="dev"} \| json \| level="error"` | 应用需输出 JSON 日志 |
| logfmt 字段过滤 | `{namespace="dev"} \| logfmt \| status >= 500` | 应用需输出 logfmt |
| 链路追踪 | `{namespace="dev"} \|= "trace-id"` | 结合应用日志中的 trace ID |

### 聚合与统计

```logql
# 每个 Pod 每秒错误日志速率
sum by (pod) (rate({namespace="dev"} |= "error" [5m]))

# 错误日志最多的前 10 个 Pod
topk(10, sum by (pod) (rate({namespace="dev"} |= "error" [5m])))

# 统计 5 分钟内日志总量
sum(count_over_time({namespace="dev"}[5m]))
```

:::tip
先用标签缩小命名空间和时间范围，再加关键字或 JSON 过滤。尽量避免大范围正则和超长时间窗口，否则查询会变慢甚至超时。
:::

## 日志排障

### 看不到日志

1. 确认 Pod 处于 `Running` 状态，容器没有反复重启。
2. 确认应用把日志写到标准输出或标准错误，而不是只写容器内文件。
3. 检查命名空间、Pod、容器和时间范围是否选对。
4. 在容器组详情页查看 `日志`，在观察 → 日志中查看 `聚合日志`；Pod 已销毁时优先使用观察 → 日志。
5. 如果所有应用都没有日志，检查 Vector/Promtail 采集组件和 Loki 是否正常。

### 日志延迟

- 日志从产生到可查询通常有秒级延迟；持续几分钟仍无日志时，检查采集组件和 Loki 写入链路。
- 节点时间不同步会导致时间范围查询异常，确认节点 NTP 正常。

### 日志被截断或多行日志被拆开

- 单条日志过长时可能被截断，建议拆分大对象或只输出关键字段。
- 多行堆栈建议输出为 JSON 字段，或使用支持的 multline 配置，避免每一行变成独立日志。

### 查询慢或超时

- 缩小时间范围，先按 `namespace`、`pod`、`container` 过滤。
- 避免 `.*error.*` 这类大范围正则，优先使用 `|=` 精确子串。
- 高频查询可以改为指标或告警规则，不要反复扫描大量原始日志。

### 权限不足

日志按命名空间隔离。只能查看有权限的项目和环境；需要跨命名空间排障时，联系管理员或使用管理员账号。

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
- [LocalShell](/docs/developer/dev-environments/terminal/localshell/)：使用 `kubectl logs` 在本地排查
