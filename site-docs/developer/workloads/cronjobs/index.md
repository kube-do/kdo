---
title: "定时任务(CronJob)"
description: "在 KDO 控制台中创建和管理定时任务（CronJob），按 Cron 表达式周期性创建作业。"
sidebar_position: 6
doc_type: how-to
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 介绍

**定时任务（CronJob）** 按照 Cron 表达式周期性创建作业（Job）。适用于定时备份、数据同步、周期性清理和定时报告等场景。控制台入口是 **工作负载 → 定时任务**。

![定时任务页面](imgs/cronjobs.webp)

*图：工作负载 → 定时任务 页面与“创建 定时任务”入口（示例环境暂未创建定时任务）。*

## 创建定时任务

1. 进入目标项目和环境。
2. 打开左侧 **工作负载 → 定时任务**。
3. 点击 **创建 定时任务**，表单默认处于表单视图，也可切换到 YAML 视图。
4. 填写名称、**调度表达式（Schedule，标准五段 Cron）**、是否挂起（Suspend）、并发策略、启动截止时间、成功/失败历史保留数量以及 Job 模板参数（完成数、并行数、`backoffLimit`、`activeDeadlineSeconds`、`ttlSecondsAfterFinished`、重启策略）和容器配置（容器名称、镜像、命令、参数）、标签和注解。
5. 保存后查看调度状态和最近创建的作业。

:::note 时区

当前定时任务表单**没有时区输入项**。如需指定时区，请在保存后的定时任务 YAML 中设置 `spec.timeZone`（如 `Asia/Shanghai` 或 `UTC`）；未设置时按集群控制器的默认时区解释 Cron 表达式。

:::

| 表单字段 | 对应 YAML / 说明 |
|---|---|
| 名称 | `metadata.name` |
| Schedule（调度表达式） | `spec.schedule`，标准五段 Cron 表达式 |
| Suspend | `spec.suspend`，勾选后暂停调度 |
| 并发策略 | `spec.concurrencyPolicy`：`Allow`、`Forbid` 或 `Replace` |
| Starting deadline seconds | `spec.startingDeadlineSeconds` |
| Successful / Failed jobs history limit | `spec.successfulJobsHistoryLimit` / `spec.failedJobsHistoryLimit` |
| Completions / Parallelism / Backoff limit | `spec.jobTemplate.spec.completions` / `parallelism` / `backoffLimit` |
| Active deadline seconds / TTL seconds after finished | `spec.jobTemplate.spec.activeDeadlineSeconds` / `ttlSecondsAfterFinished` |
| Restart policy | `spec.jobTemplate.spec.template.spec.restartPolicy` |
| 容器名称 / 镜像 / Command / Args | `spec.jobTemplate.spec.template.spec.containers` 中的容器配置 |
| 时区（无表单字段） | 需在 YAML 设置 `spec.timeZone` |

## 常用操作

- 在列表查看下次调度时间和最近运行状态。
- 在详情页查看关联的作业及日志。
- 需要立即执行时，在定时任务操作菜单中选择 **启动作业**，控制台会立即创建一个附属 Job 并跳转到该 Job 详情；也可将 `suspend` 设为 true 暂停调度。
- 不再需要定时调度时可删除定时任务。

## 最佳实践

- 任务脚本应尽量幂等，能够容忍失败重试。
- 设置超时时间和合理的重试策略，避免任务长期运行。
- 并发执行可能冲突时使用 `Forbid` 策略或错开调度时间。
- 敏感凭据使用 Secret 注入，不要写入任务命令或镜像。

## 常见问题

### Q: 定时任务没有按时执行？

检查 Cron 表达式、YAML 中的 `spec.timeZone`、暂停（suspend）状态和集群调度时间。

### Q: 任务执行时间超过调度周期？

调整调度间隔、设置并发策略，或拆分任务和设置超时。

### Q: 如何查看历史作业？

打开定时任务详情，查看其创建的作业和容器组日志。

## 相关文档

- [作业](/docs/developer/workloads/jobs/)
- [容器组](/docs/developer/workloads/pods/)
- [配置](/docs/developer/configuration/)
