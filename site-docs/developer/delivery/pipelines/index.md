---
title: "流水线"
description: "了解 KDO 控制台基于 Tekton 的流水线、流水线运行、审批列表，以及标准流水线和嵌入流水线的区别。"
sidebar_position: 1
doc_type: explanation
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 概述

KDO 平台的流水线基于 Tekton 实现。左侧入口是 **应用管理 → 流水线**，页面包含三个 Tab：

| Tab | 用途 |
|---|---|
| 流水线 | 管理流水线定义和配置 |
| 流水线运行 | 查看每次 PipelineRun 的状态、日志和事件 |
| 审批列表 | 处理需要人工审批的 PipelineRun |

流水线定义可以使用平台预置任务或自定义 Task，通过 Pipeline 组织构建、测试、镜像推送和部署步骤。

![流水线页面](imgs/pipelines.webp)

*图：应用管理 → 流水线 页面，包含流水线、流水线运行和审批列表三个 Tab。*

## 流水线执行流程

```mermaid
flowchart TD
    A[触发或手动运行流水线] --> B[创建 PipelineRun]
    B --> C[拉取代码仓库]
    C --> D[编译、测试或构建镜像]
    D --> E[推送镜像]
    E --> F{是否存在审批任务}
    F -->|是| G[在 审批列表 等待批准]
    F -->|否| H[部署或结束]
    G -->|批准| H
    G -->|拒绝或超时| I[终止运行]
```

## Tekton 的资源对象 {#tekton的资源对象}

<a id="task"></a><a id="pipeline"></a><a id="pipelinerun"></a><a id="params"></a><a id="workspaces"></a>

- **Task**：定义一组按顺序执行的步骤，每个步骤在容器中运行。
- **TaskRun**：Task 的一次具体执行实例。
- **Pipeline**：组织多个 Task 的执行顺序和依赖关系。
- **PipelineRun**：Pipeline 的一次具体执行实例，记录参数、工作区和运行状态。
- **Params / Workspaces**：分别向运行传递参数和共享存储。

## KDO 流水线

KDO 主要提供两种流水线使用方式：

- **标准流水线**：Kubernetes `Pipeline` 对象，适合直接在流水线页面维护 Task 和运行参数，详见 [标准流水线](/docs/developer/delivery/pipelines/standard-pipeline/)。
- **嵌入流水线**：PipelineRun 资源对象，通过模板实例化运行；创建 Git 应用时会自动生成，适合按应用维护构建流程，详见 [嵌入流水线](/docs/developer/delivery/pipelines/embedded-pipeline/)。

在应用详情中进入 **分支环境** 可以运行流水线、查看发布历史和访问工作负载；需要修改流水线配置时，按页面提供的图形化界面或 YAML 视图编辑。

## 权限说明

流水线权限跟随应用项目成员角色和环境类型，不需要单独配置 Tekton RBAC：

| 角色 | dev | test | stage | prod |
|---|---|---|---|---|
| 项目管理员 | 管理 | 管理 | 管理 | 管理 |
| 开发者 | 管理 | 只读 | 只读 | 只读 |
| 质量测试 | 只读 | 管理 | 只读 | 只读 |
| 运维 | 管理 | 管理 | 管理 | 管理 |
| 查看成员 | 只读 | 只读 | 只读 | 只读 |

“管理”包括编辑流水线、手动运行和回滚。只读成员仍可查看流水线定义、发布历史和工作负载入口。自定义环境默认可由项目管理员和运维角色操作；最终以控制台权限页和实际授权为准。

## 管理员指南

管理员负责 Tekton 基础设施、平台 Task、ServiceAccount、镜像密钥、权限和容量，并处理流水线运行或未触发等问题。

- [流水线管理员视角](/docs/developer/delivery/pipelines/admin/)
- [Pipelines as Code](/docs/developer/delivery/pac/)
- [审批任务](/docs/developer/delivery/pipelines/approval-task/)
- [项目成员与权限](/docs/admin/access-control/rbac/)

## 相关链接

- [Tekton Pipelines 官方文档](https://tekton.dev/docs/pipelines/)
- [源码持续交付](/docs/developer/best-practices/continuous-delivery/source-code/)
- [可观测性](/docs/observability/)
