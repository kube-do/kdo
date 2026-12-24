---
title: "开发者文档"
description: "面向应用开发者的 KDO 控制台指南：从应用项目、环境和 Git 应用入手，完成构建、部署、配置、观测和日常排障。"
sidebar_position: 0
doc_type: explanation
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 面向开发者的 KDO

KDO 为开发者和测试人员提供以应用为中心的开发视角。开发者无需熟悉底层 Kubernetes 资源即可完成代码构建、镜像发布和环境部署，同时仍可查看工作负载、配置、网络存储和观测数据。

开发者视角使用**应用项目、应用环境、应用**三层模型：

1. **应用项目**：一组相关应用、环境和成员的集合，通常对应一个业务线或产品。[更多信息](/docs/developer/projects/)
2. **应用环境**：项目在某个集群中的运行环境，通常命名为 `<项目>-<环境>`，对应一个 Kubernetes 命名空间。例如 `kdo-dev`。[环境概览](/docs/developer/overview/environments/)
3. **应用**：通过 Git 仓库接入并由流水线构建、部署的软件单元。[Git 应用](/docs/developer/applications/git/)

创建项目需要集群管理员权限；普通开发者通常由管理员添加到已有项目，再按项目角色在允许的环境中工作。

![KDO 开发者控制台项目概览](imgs/console-overview.webp)

*图：KDO 开发者控制台：左侧导航、项目概览与顶栏快捷入口，右下角为云原生AI助手悬浮按钮。*

## 当前控制台导航

| 分组 | 入口 | 主要用途 |
|------|------|----------|
| 主页 | 应用项目、环境概览、搜索、我的通知 | 进入项目、查看当前集群/命名空间概览、在当前集群和当前命名空间搜索资源、查看个人通知投递记录 |
| 应用管理 | 概述、Git应用、流水线、构建、Helm应用、+添加 | 创建和管理 Git 应用、流水线、构建、Helm 发布及其他资源 |
| 工作负载 | 拓扑、容器组、无状态、有状态、Kruise无状态、Kruise有状态、定时任务、作业、水平容器组自动缩放器 | 查看和操作运行中的应用实例 |
| 配置 | 保密字典、配置映射 | 管理 Secret 与 ConfigMap |
| 网络存储 | 服务、路由、网络策略、持久性卷声明 | 管理集群内访问、外部入口、网络策略和持久化存储 |
| 观察 | 仪表板、事件、监控告警（启用日志后还显示日志） | 查看当前命名空间的仪表板、事件、监控告警和日志 |

**观察** 页面以页签组织：**仪表板**、**事件**、**监控告警**；集群启用日志功能后还会显示 **日志** 页签。

## 页面关系与常用入口

```mermaid
flowchart TD
    A[开发者控制台] --> B[主页]
    A --> C[应用管理]
    A --> D[工作负载]
    A --> E[配置]
    A --> F[网络存储]
    A --> G[观察]
    A --> H[顶栏工具]
    A --> I[右下角悬浮按钮]
    B --> B1[应用项目]
    B --> B2[环境概览]
    B --> B3[搜索]
    B --> B4[我的通知]
    C --> C1[Git应用]
    C --> C2[流水线]
    C --> C3[构建]
    C --> C4[Helm应用]
    C --> C5[+添加]
    H --> H1[集群切换、搜索资源、通知抽屉、快速创建]
    H --> H2[访问云开发环境、命令行工具]
    H --> H3[帮助菜单、用户菜单]
    I --> I1[云原生AI助手]
```

项目页面 `/app-projects/<项目名>` 将项目相关信息聚合为以下标签页：

**概述 / 应用管理 / 环境 / 资源 / 网络 / 权限 / 监控 / 活动 / 通知 / 设置**

普通开发者可在不同项目中拥有不同角色。当前项目角色包括项目管理员、开发者、质量测试、运维和查看；各角色可操作的环境范围见[项目管理](/docs/developer/projects/#角色与环境权限)。

:::note

主页的 **搜索** 仅在当前集群、当前命名空间内搜索资源，不是全局搜索；跨集群、跨命名空间搜索请使用顶栏 **搜索资源**、`Ctrl/Cmd + K` 或 `/kdo-search`，详见[全局资源搜索](/docs/developer/overview/global-search/)。**云原生AI助手** 是页面右下角的悬浮按钮，不在顶栏工具栏中。

:::

## 推荐阅读路径

1. **了解概念与入口**：[开发者主页](/docs/developer/overview/) 和 [KDO DevOps 介绍](/docs/developer/overview/devops/)
2. **选择创建方式**：[应用管理](/docs/developer/applications/) 和 [Git 应用](/docs/developer/applications/git/)
3. **选择语言模板**：[语言与构建模板](/docs/developer/applications/languages/) 和 [创建并运行语言应用](/docs/developer/applications/languages/create-application/)
4. **配置持续交付**：[持续交付](/docs/developer/best-practices/continuous-delivery/) 和 [Pipelines as Code](/docs/developer/delivery/pac/)
5. **管理运行资源**：[工作负载](/docs/developer/workloads/)、[配置](/docs/developer/configuration/)、[网络存储](/docs/developer/network-storage/)
6. **使用开发工具**：[命令行与终端](/docs/developer/dev-environments/terminal/)、[云开发环境](/docs/developer/dev-environments/che/)、[云原生AI助手](/docs/developer/ai-assistant/)

## 常用入口

- [Git 应用](/docs/developer/applications/git/)
- [创建并运行语言应用](/docs/developer/applications/languages/create-application/)
- [流水线](/docs/developer/delivery/pipelines/)
- [工作负载](/docs/developer/workloads/)
- [工作负载操作](/docs/developer/workload-operations/)
- [配置](/docs/developer/configuration/)
- [网络存储](/docs/developer/network-storage/)
- [命令行模式](/docs/developer/dev-environments/terminal/)
- [云原生AI助手](/docs/developer/ai-assistant/)
