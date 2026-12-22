---
title: "Node.js 项目部署"
description: "在 KDO 中通过 Node.js 22 开发模板（express、nextjs、vue）创建和部署 Node.js 应用。"
sidebar_position: 5
doc_type: explanation
audience: [developer]
owner: docs-ops
last_reviewed: 2026-12-22
status: stable
---

## 概述

KDO 当前提供 Node.js 22 开发模板，覆盖 `express`、`nextjs` 和 `vue` 三类常用项目。创建 Git 应用时选择对应语言、版本和模板后，平台会生成适配该框架的示例代码、Dockerfile、部署清单和分支环境流水线。

旧版本文档中列出的 Node.js 12、14、16、18、20 已不在当前模板列表中；创建应用请以控制台的 Node.js 22 为准。

## 可选版本与模板

| 开发语言 | 开发版本 | 开发模板 | 典型场景 |
|---|---|---|---|
| Node.js | 22 | `express` | Node.js 后端 API 服务 |
| Node.js | 22 | `nextjs` | Next.js 全栈/SSR 应用 |
| Node.js | 22 | `vue` | Vue 前端静态站点 |

项目若依赖其他 Node.js 版本，需先与平台管理员确认模板配置；不要照旧文档在表单中填写不存在的版本。

## 创建与配置

1. 按 [创建并运行语言应用](/docs/developer/applications/languages/create-application/) 进入 **添加Git应用**。
2. 开发语言选择 **Node.js**，开发版本选择 **22**，开发模板按项目选择 `express`、`nextjs` 或 `vue`。
3. 填写 **应用端口**：
   - Express 应用通常为 `3000`，以 `app.listen` 或 `PORT` 环境变量实际值为准；
   - Next.js 应用通常为 `3000`，生产环境以 `next start` 或自定义启动命令为准；
   - Vue 模板通常生成静态构建产物，由 Nginx 或静态服务器监听端口提供服务，以模板生成的 Dockerfile 为准。
4. 创建应用并初始化后，在 **分支环境** 运行流水线，确认构建和部署阶段成功。

平台模板会生成默认构建和启动命令。项目实际使用的包管理器、`build` 脚本和启动命令如与模板不同，请在仓库的 `package.json`、Dockerfile 或 `.tekton` 流水线中调整，并在测试仓库验证后再用于主分支。

## 语言特定配置

- **依赖安装**：确保 `package.json` 和锁文件已提交。使用 `npm ci`、`npm install`、`yarn` 或 `pnpm` 时，应在构建配置中提供对应的锁文件与命令；
- **构建环境变量**：前端项目常需要 `NEXT_PUBLIC_*`、`VUE_APP_*` 等构建期变量，需在构建流水线中提供，而不是只在运行时注入；
- **运行时配置**：端口、API 地址、数据库连接等通过环境变量或 ConfigMap/Secret 注入；
- **生产启动**：Next.js 等 SSR 项目使用生产构建和启动命令，避免在生产环境使用开发服务器；
- **静态站点**：Vue 构建生成的静态文件由容器内 Web 服务器提供，配置 SPA history 路由回退到 `index.html`（如使用前端路由）；
- **健康检查**：确保就绪探针访问的路径不会要求登录或触发重计算。

## 常见问题

### 如何选择 Node.js 版本？

当前控制台只提供 Node.js 22。如果项目锁定旧版本，需要升级依赖和构建脚本，或联系平台管理员确认是否已提供其他模板。

### 依赖安装失败或构建很慢？

检查网络能否访问 npm registry、是否需要企业内部镜像源、锁文件是否与 `package.json` 一致，以及是否误将 `node_modules` 提交到仓库。使用私有 npm 包时，应在构建 Secret 中配置 Token。

### Next.js 或 Vue 部署后空白？

常见原因包括资源路径前缀错误、构建期 API 地址未注入、SPA 路由未配置回退，或静态文件服务目录与构建输出目录不一致。检查浏览器控制台、容器日志以及 Dockerfile 中的复制路径。

### 应用端口需要修改吗？

如果应用通过 `PORT` 环境变量监听端口，请确认部署清单已注入该变量，并保证应用端口、容器端口和 Service 目标端口一致。

## 相关文档

- [语言与开发模板](/docs/developer/applications/languages/)
- [创建并运行语言应用](/docs/developer/applications/languages/create-application/)
- [Git 应用](/docs/developer/applications/git/)
- [流水线](/docs/developer/delivery/pipelines/)
- [配置映射](/docs/developer/configuration/configmaps/)
- [保密字典](/docs/developer/configuration/secrets/)
