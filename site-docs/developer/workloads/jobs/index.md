---
title: "作业(Job)"
description: "在 KDO 控制台中创建和管理作业（Job），运行一次性任务直到成功完成。"
sidebar_position: 7
doc_type: how-to
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 介绍

**作业（Job）** 用于执行一次性任务：它会创建一个或多个容器组，运行到任务成功完成。适用于数据迁移、批处理、初始化等场景。控制台入口是 **工作负载 → 作业**。

![作业页面](imgs/jobs.webp)

*图：工作负载 → 作业 页面与“创建 作业”入口（示例环境暂未创建作业）。*

## 创建作业（YAML）

1. 进入目标项目和环境。
2. 打开左侧 **工作负载 → 作业**。
3. 点击 **创建 作业**，会直接进入 YAML 编辑器（当前没有 `jobs/~new/form` 表单页面）。
4. 在 YAML 中填写 Job 资源并保存，等待作业运行完成。

创建作业时需要以 YAML 字段配置以下内容：

| YAML 字段 | 说明 |
|---|---|
| `metadata.name` | 作业名称 |
| `spec.parallelism` | 同时运行的容器组上限（并行数） |
| `spec.completions` | 需要成功完成的容器组数量（完成数） |
| `spec.backoffLimit` | 失败重试次数上限 |
| `spec.activeDeadlineSeconds` | 作业最长运行时间 |
| `spec.template.spec.restartPolicy` | 重启策略，常见为 `Never` 或 `OnFailure` |
| `spec.template.spec.containers` | 容器名称、镜像、`command`、`args`、环境变量和 `resources` 等容器配置 |

## 查看作业

- 在 **工作负载 → 作业** 列表查看状态（运行中、成功或失败）。
- 进入详情页查看关联容器组、事件和日志。
- 完成后容器组默认保留，便于查看日志；确认不再需要后可清理。

## 关键配置

- `backoffLimit`：失败重试次数上限，避免无限重试。
- `activeDeadlineSeconds`：作业最长运行时间，避免卡死。
- `restartPolicy`：常见为 `Never` 或 `OnFailure`。
- 并行作业可设置 `parallelism` 和 `completions`，需要自定义队列时可配合 `completionMode` 使用。

## 常见问题

### Q: 作业卡在运行状态？

查看容器组日志、事件和失败原因，必要时调大重试次数或超时时间。

### Q: 作业完成后容器组仍在？

这是正常行为，便于查看日志；可在确认结果后删除工作负载或配置历史保留数量。

### Q: 作业和定时任务有什么区别？

作业是一次性执行，定时任务按 Cron 表达式周期性创建作业。

## 相关文档

- [定时任务](/docs/developer/workloads/cronjobs/)
- [容器组](/docs/developer/workloads/pods/)
- [工作负载](/docs/developer/workloads/)
