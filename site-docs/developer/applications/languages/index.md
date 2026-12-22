---
title: "语言与开发模板"
description: "KDO 创建 Git 应用时可选择的开发语言、版本和模板矩阵，以及各语言说明入口。"
sidebar_position: 2
doc_type: explanation
audience: [developer]
owner: docs-ops
last_reviewed: 2026-12-22
status: stable
---

## 开发模板如何工作

在 **应用管理 → Git应用 → 添加Git应用** 中，表单会依次提供 **开发语言**、**开发版本** 和 **开发模板** 三个级联字段。所选模板决定初始化时为仓库生成的示例代码、Dockerfile、部署清单和流水线配置。

- 创建应用时默认选择：`Java` / `8` / `spring-boot`；
- 可选语言、版本和模板由平台管理员配置，不同集群或升级后可能变化，**请以控制台实际下拉选项为准**；
- 修改语言、版本或模板后，保存并重新初始化会重新生成相关模板文件，已有自定义内容需要先备份或迁移。

通用创建步骤见 [创建并运行语言应用](/docs/developer/applications/languages/create-application/)。

![添加Git应用表单中的语言与模板选择](imgs/create-git-template.webp)

*图：在添加 Git 应用时选择开发语言、开发版本和开发模板。*

## 当前模板矩阵

以下为当前线上控制台可选的模板组合：

| 开发语言 | 可选版本 | 开发模板 | 说明 | 文档 |
|---|---|---|---|---|
| **Java** | 8、11、17、21 | `spring-boot` | Maven 构建 Spring Boot 应用，表单默认 8 | [Java 项目部署](/docs/developer/applications/languages/java/) |
| **Node.js** | 22 | `express`、`nextjs`、`vue` | 仅版本 22；按框架选择模板 | [Node.js 项目部署](/docs/developer/applications/languages/nodejs/) |
| **Python** | 3.9、3.11、3.12、3.13 | `django`、`fastapi`、`flask` | 模板名称为框架名，不再带 `python-` 前缀 | [Python 项目部署](/docs/developer/applications/languages/python/) |
| **PHP** | 7.4、8.1、8.2、8.3、8.4、8.5 | `laravel` | 当前仅提供 Laravel 模板 | [PHP 项目部署](/docs/developer/applications/languages/php/) |
| **Golang** | 以控制台当前显示为准（当前标签为 `9`） | `gin` | 模板 `gin`；版本标签 `9` 属于当前模板配置异常，不是常规 Go 版本号 | [Golang 项目部署](/docs/developer/applications/languages/golang/) |
| **Nginx** | 1.27 | `html` | 静态 HTML 站点，使用 Nginx 运行 | [静态 HTML](/docs/developer/applications/languages/static-html/) |
| **Rust** | 1.80 | `actix` | Rust Web 服务模板 | [Rust 项目部署](/docs/developer/applications/languages/rust/) |

## 历史模板说明

早期版本还提供过 **.NET** 和 **Dockerfile** 语言模板。当前线上模板矩阵中没有发现这两类可选模板，因此创建应用时不能直接选择 `.NET` 或 `Dockerfile` 作为开发语言/模板。

- 如果仓库是 .NET 项目，且所在集群确实没有 .NET 模板：可使用 [构建](/docs/developer/applications/image-builds/) 选择支持相应构建方式的构建策略生成镜像，再通过 [部署镜像](/docs/developer/applications/manual-image/) 运行；也可以联系平台管理员确认是否已配置 .NET 模板。
- 对于以 Dockerfile 为核心的仓库，同样优先通过 **构建** 使用 Dockerfile/构建策略生成镜像，而不是在新表单中寻找 Dockerfile 开发模板。
- 旧集群若仍保留对应模板，相关页面仅作为历史说明保留：[.NET 历史说明](/docs/developer/applications/languages/dotnet/)、[Dockerfile 历史说明](/docs/developer/applications/languages/dockerfile/)。

## 通用创建流程

无论选择哪种语言，创建 Git 应用的主流程一致：

1. 进入 **应用管理 → Git应用**，点击 **添加Git应用**；
2. 填写 Git Repo URL、名称、保密字典以及 Git 访问令牌/Secret；
3. 按上表选择开发语言、开发版本和开发模板；
4. 在 **更多应用信息** 中填写应用端口（可稍后修改）；
5. 按需展开 **Webhook 配置**，选择 **流水线来源**；
6. 创建应用并等待初始化完成；
7. 进入仓库详情的 **分支环境**，运行流水线并查看 **发布历史** 与工作负载；
8. 如需外部访问，再到 **网络存储 → 路由** 配置域名访问。

详细说明见 [创建并运行语言应用](/docs/developer/applications/languages/create-application/)。

## 常用文档

- [Git 应用](/docs/developer/applications/git/)：创建表单字段、分支环境和发布历史。
- [构建](/docs/developer/applications/image-builds/)：不经过语言模板、直接生成镜像。
- [部署镜像](/docs/developer/applications/manual-image/)：使用已有镜像部署。
- [流水线](/docs/developer/delivery/pipelines/)：流水线、运行记录和审批列表。
