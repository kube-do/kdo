---
title: "PHP 项目部署"
description: "在 KDO 中通过 PHP 7.4/8.1-8.5 和 Laravel 开发模板创建、构建和部署 PHP 应用。"
sidebar_position: 6
doc_type: explanation
audience: [developer]
owner: docs-ops
last_reviewed: 2026-12-22
status: stable
---

## 概述

KDO 当前提供 PHP **7.4、8.1、8.2、8.3、8.4、8.5** 版本，开发模板为 **`laravel`**。创建 Git 应用并选择 PHP 模板后，平台会生成适配 Laravel 的示例项目、Dockerfile、部署清单和分支环境流水线。

旧文档中关于 **PHP 5.6、7.0、7.1** 以及大段按版本手工安装扩展的说明已过时；这些版本和旧的扩展选择流程不在当前模板和控制台表单中。

## 可选版本与模板

| 开发语言 | 可选版本 | 开发模板 | 说明 |
|---|---|---|---|
| PHP | 7.4、8.1、8.2、8.3、8.4、8.5 | `laravel` | 当前仅提供 Laravel 开发模板 |

选择版本时应根据项目 `composer.json` 中的 `php` 约束和依赖包兼容性决定。Laravel 新版本通常需要较新的 PHP 版本，升级 PHP 时应同时检查扩展和依赖兼容性。

## 创建与配置

1. 按 [创建并运行语言应用](/docs/developer/applications/languages/create-application/) 进入 **添加Git应用**。
2. 开发语言选择 **PHP**，开发版本选择项目兼容的版本，开发模板选择 **`laravel`**。
3. 在 **更多应用信息 → 应用端口** 中填写容器实际监听端口。模板可能使用 Nginx/Apache 或 PHP 内置服务器监听不同端口，请以初始化生成的 Dockerfile 和配置为准。
4. 创建应用并初始化后，进入 **分支环境** 运行流水线，检查 Composer 安装、前端资源构建（如有）和镜像构建结果。

仓库应包含 `composer.json` 和 `composer.lock`。如果项目不是 Laravel，但可以适配模板的 PHP 运行环境，可以在初始化后替换为实际代码并修改 Dockerfile/启动命令；如果差异较大，建议使用 [构建](/docs/developer/applications/image-builds/) 配合自定义 Dockerfile 生成镜像，再通过 [部署镜像](/docs/developer/applications/manual-image/) 运行。

## 语言特定配置

- **Composer 依赖**：私有 Packagist/镜像源应在构建环境中配置凭据，不要把 Token 写入仓库；
- **PHP 扩展**：当前控制台没有旧版文档中的扩展多选界面。需要额外扩展时，在仓库 Dockerfile 中安装，或联系平台管理员提供相应模板；
- **环境配置**：`.env` 不要包含生产密钥并提交到仓库；使用 ConfigMap/Secret 注入 `APP_KEY`、数据库连接和其他敏感变量；
- **存储目录**：Laravel 的 `storage`、`bootstrap/cache` 等目录需要可写；生产环境建议挂载持久性卷或使用共享存储；
- **队列与定时任务**：如需队列 Worker 或定时任务，可在部署后单独创建工作负载或定时任务，并引用相同配置和 Secret；
- **健康检查**：确保探针访问路径返回正常状态，并避免触发重型初始化逻辑。

## 常见问题

### 还可以选择 PHP 5.6、7.0 或 7.1 吗？

不能。当前控制台可选版本为 7.4 及 8.1～8.5。如果项目仍依赖旧 PHP 版本，需要先升级代码和依赖，或联系平台管理员评估是否能提供兼容模板。

### 项目不是 Laravel 可以部署吗？

可以评估两种方式：

1. 使用 Laravel 模板初始化后替换源码并调整 Dockerfile；
2. 使用 **应用管理 → 构建** 配置适合项目 Dockerfile 的构建策略，构建镜像后用 **部署镜像** 运行。

### Composer 安装失败或内存不足？

检查网络是否能访问 Packagist/GitHub、是否需要私有镜像源配置，以及 Composer 内存限制。可查看流水线日志，必要时在构建命令中增加 `COMPOSER_MEMORY_LIMIT=-1` 或优化依赖。

### 修改 PHP 版本后需要注意什么？

保存并重新初始化会更新模板和构建镜像。升级前请检查 `composer.json` 中的 PHP 约束、Laravel 版本及扩展兼容性，并在测试环境验证后再发布到更高环境。

## 相关文档

- [语言与开发模板](/docs/developer/applications/languages/)
- [创建并运行语言应用](/docs/developer/applications/languages/create-application/)
- [Git 应用](/docs/developer/applications/git/)
- [构建](/docs/developer/applications/image-builds/)
- [部署镜像](/docs/developer/applications/manual-image/)
- [配置映射](/docs/developer/configuration/configmaps/)
- [保密字典](/docs/developer/configuration/secrets/)
