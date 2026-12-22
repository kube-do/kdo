---
title: "静态 HTML（Nginx）"
description: "在 KDO 中使用 Nginx 1.27 和 html 模板构建、部署静态 HTML 站点。"
sidebar_position: 9
doc_type: how-to
audience: [developer]
owner: docs-ops
last_reviewed: 2026-12-22
status: stable
---

## 概述

KDO 通过 **Nginx** 开发语言和 **`html`** 开发模板部署静态 HTML 站点。新建 Git 应用时，当前可选项为：

| 开发语言 | 开发版本 | 开发模板 | 说明 |
|---|---|---|---|
| Nginx | 1.27 | `html` | 使用 Nginx 1.27 提供静态页面访问 |

该模板适用于纯静态 HTML/CSS/JavaScript 站点，或构建产物已经是静态文件的简单前端项目。旧文档中的 `static-html`、`2048 Demo`、`web.conf` 等写法不代表当前模板名称和内容；页面路径 `/languages/static-html/` 仅为兼容旧链接保留。

## 创建与配置

1. 准备包含静态页面文件的 Git 仓库，例如根目录或模板约定的静态目录中存在 `index.html`；
2. 按 [创建并运行语言应用](/docs/developer/applications/languages/create-application/) 进入 **添加Git应用**；
3. 开发语言选择 **Nginx**，开发版本选择 **1.27**，开发模板选择 **`html`**；
4. 在 **更多应用信息 → 应用端口** 中填写站点监听端口。请以模板生成的 Nginx 配置和 Dockerfile 中实际监听端口为准；
5. 创建应用并初始化后，检查生成的 Nginx 配置文件和静态文件目录，确保站点根目录与 `index.html` 所在位置一致；
6. 在 **分支环境** 运行流水线并访问工作负载，确认页面可正常返回。

## 站点配置要点

- **站点根目录**：初始化后检查模板生成的 Dockerfile 复制的目录。如果实际静态文件在其他目录，请修改 Dockerfile 或把构建产物输出到模板期望的目录；
- **自定义 Nginx 配置**：需要路由回退、反向代理、压缩缓存或自定义响应头时，修改模板生成的 Nginx 配置文件，并确认配置语法正确；
- **单页应用（SPA）**：使用 React/Vue 等构建为静态文件时，如需前端 history 路由，配置回退到 `index.html`；
- **HTTPS 与域名**：在 **网络存储 → 路由** 创建 Ingress/路由，绑定 Service 与域名；HTTPS 需要配置匹配的 TLS Secret；
- **缓存更新**：资源文件名带哈希时可为静态资源配置长缓存，`index.html` 通常应避免长时间缓存，避免发布后仍访问旧入口。

## 发布与验证

1. 在分支环境运行流水线，确认构建镜像和部署阶段均成功；
2. 在 **工作负载 → 无状态** 中确认 Pod 就绪；
3. 打开 **网络存储 → 路由** 创建访问入口，或通过集群内 Service 验证；
4. 使用浏览器开发者工具查看返回状态码和静态资源加载情况；
5. 如返回 404，检查 Nginx `root` 路径和请求路径；如返回 403，检查文件权限和目录索引配置。

## 常见问题

### 为什么文档里写的是 Nginx 而不是 static-html？

控制台当前的语言选项为 **Nginx**，版本 **1.27**，模板 **`html`**。`static-html` 是旧模板名称，仅保留旧页面路径，不再作为当前创建表单的选项。

### 构建成功但页面显示 404？

确认静态文件被复制到 Nginx 配置的站点根目录，且存在 `index.html`。如果使用前端路由，需要配置回退规则或调整应用 base path。

### 可以用 Nginx 模板部署后端 API 吗？

Nginx 模板主要用于静态站点或反向代理配置。后端服务应选择对应语言模板，或使用 **构建** 生成镜像后部署。

### 如何修改 Nginx 配置？

在仓库中修改模板生成或新增的 Nginx 配置文件，提交后重新运行流水线构建新镜像。保存前建议在本地使用 `nginx -t` 检查语法。

## 相关文档

- [语言与开发模板](/docs/developer/applications/languages/)
- [创建并运行语言应用](/docs/developer/applications/languages/create-application/)
- [Git 应用](/docs/developer/applications/git/)
- [服务](/docs/developer/network-storage/service/)
- [路由](/docs/developer/network-storage/ingress/)
- [无状态应用](/docs/developer/workloads/deployments/)
