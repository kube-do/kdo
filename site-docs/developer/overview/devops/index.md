---
title: "KDO DevOps介绍"
description: "了解 KDO 以应用项目、环境和应用为核心的 DevOps 模型，以及 Git 应用、Helm、构建、流水线、容器镜像和云开发环境等能力。"
sidebar_position: 1
doc_type: explanation
audience: [developer]
owner: docs-ops
last_reviewed: 2026-12-22
status: stable
---

## KDO DevOps 概述

DevOps 通过文化、实践和工具把软件开发与运行维护连接起来，目标是提高软件交付的质量和速度。

KDO 以 **应用项目、应用环境、应用** 三层模型组织资源，把代码仓库、持续集成、镜像构建、环境部署和运行观测放在同一个控制台内：

- **应用项目**汇聚应用、环境、成员和权限策略；
- **应用环境**映射到 Kubernetes 命名空间，通常名为 `<项目>-<环境>`；
- **应用**以 Git 仓库为核心，通过流水线构建镜像并部署到指定环境。

![KDO 项目概览](imgs/project-overview.webp)

*图：项目概览中的项目状态、环境与应用数量、应用健康与最近构建信息。*

## 当前平台能力

| 能力 | 说明 | 入口 |
|------|------|------|
| Git 应用 | 对接 Git 仓库，使用语言模板和 Pipelines as Code 生成分支环境、构建与部署链路 | 应用管理 → Git应用 / 项目页“创建应用” |
| 语言模板 | Java、Node.js、Python、PHP、Golang、Rust、Nginx 等模板，提供默认版本、构建任务和运行镜像 | 添加 Git 应用时选择语言、版本和模板 |
| 流水线 | 基于 Tekton 的流水线、流水线运行和审批列表；支持标准流水线与嵌入流水线 | 应用管理 → 流水线 |
| 构建 | 创建 Shipwright `Build`，从 Git 仓库按构建策略输出镜像；构建本身不自动创建 Deployment | 应用管理 → 构建 |
| Helm 应用 | 从 Helm Chart 目录浏览、安装和管理 Helm 发布 | 应用管理 → Helm应用 |
| 容器镜像 | 使用已有镜像部署工作负载，适合快速测试或运行现成服务 | 快速创建 → 容器镜像 / +添加 → 容器镜像 |
| YAML 导入 | 导入已有 Kubernetes/OpenKruise YAML 清单 | 快速创建 → 导入 YAML |
| 云开发环境 | 集成 Eclipse Che，在浏览器内使用完整 IDE 和持久化工作区 | 顶栏“访问云开发环境” |
| 命令行工具 | 命令行终端、本地终端，支持浏览器内命令执行 | 顶栏“命令行工具” |
| 云原生AI助手 | 页面右下角悬浮按钮，支持结合集群上下文的智能问答 | 右下角悬浮按钮 |

## 能力地图

```mermaid
flowchart TD
    K[KDO 开发者控制台] --> P[应用项目]
    P --> E[应用环境]
    P --> A[应用]
    P --> R[成员与角色权限]
    A --> G[Git应用]
    A --> H[Helm应用]
    A --> CI[流水线与聚合构建]
    G --> T[语言模板]
    G --> PAC[Pipelines as Code 与分支环境]
    CI --> I[容器镜像]
    I --> W[工作负载与服务]
    H --> W
    W --> O[配置映射、保密字典、网络存储]
    W --> V[观察：仪表板、事件、监控告警、日志]
    K --> D[开发工具：顶栏命令行与 Che、右下角悬浮 AI 助手]
```

## 应用项目与应用环境

### 应用项目

应用项目是一组应用、环境和成员的集合，通常对应一个业务线或产品。项目页聚合应用、环境、资源、网络、权限、监控、活动、通知和设置等标签页。

### 应用环境

应用环境对应 Kubernetes 命名空间，命名规则通常为 `<项目名>-<环境名>`。例如项目 `abc` 的开发环境 `dev` 对应命名空间 `abc-dev`。

环境决定应用部署和运行的位置，也决定监控、日志、事件、资源配额和可操作权限的范围。项目角色对不同环境具有不同的操作范围，详见[项目管理](/docs/developer/projects/#角色与环境权限)。

## 应用构建与部署方式

| 方式 | 适用场景 | 说明 |
|------|----------|------|
| Git 应用 | 需要持续构建、部署和交付的代码项目 | 推荐方式；选择语言模板后由流水线完成构建、镜像推送和部署 |
| Helm 应用 | 部署社区 Chart、中间件或复杂应用栈 | 通过 Helm 发布管理版本、参数和升级回滚 |
| 构建（Shipwright Build） | 直接定义一个 Git 源到输出镜像的构建 | 在“应用管理 → 构建”中创建和管理构建资源 |
| 流水线 | 自定义 CI/CD 步骤或复用标准流水线 | 在“应用管理 → 流水线”中运行并查看记录 |
| 容器镜像 | 使用已有镜像快速启动工作负载 | 不经过源码构建，也不产生 Git 应用仓库对象 |
| YAML 导入 | 已有 Kubernetes 或 OpenKruise 清单 | 从“快速创建”导入并按环境部署 |

## 推荐阅读路径

1. 了解主页与顶栏入口：[开发者主页](/docs/developer/overview/)
2. 理解项目、环境和角色权限：[项目管理](/docs/developer/projects/)
3. 选择应用创建方式：[应用管理](/docs/developer/applications/)
4. 从源码创建第一个应用：[Git 应用](/docs/developer/applications/git/)
5. 选择语言模板和版本：[语言与构建模板](/docs/developer/applications/languages/)
6. 配置流水线与持续交付：[流水线](/docs/developer/delivery/pipelines/)、[持续交付](/docs/developer/best-practices/continuous-delivery/)
7. 管理运行资源：[工作负载](/docs/developer/workloads/)、[配置](/docs/developer/configuration/)、[网络存储](/docs/developer/network-storage/)

## 相关文档

- [开发者主页](/docs/developer/overview/)
- [应用管理](/docs/developer/applications/)
- [项目管理](/docs/developer/projects/)
- [工作负载](/docs/developer/workloads/)
- [Pipelines as Code](/docs/developer/delivery/pac/)
