---
title: "Rust 项目部署"
description: "在 KDO 中通过 Rust 1.80 和 actix 开发模板创建、构建和部署 Rust Web 应用。"
sidebar_position: 8
doc_type: explanation
audience: [developer]
owner: docs-ops
last_reviewed: 2026-12-22
status: stable
---

## 概述

KDO 提供 Rust **1.80** 版本和 **`actix`** 开发模板，用于从 Git 仓库创建 Rust Web 应用。选择模板后，平台会初始化项目文件、Dockerfile、部署清单和分支环境流水线，使用 Cargo 构建并生成运行镜像。

## 可选版本与模板

| 开发语言 | 开发版本 | 开发模板 | 说明 |
|---|---|---|---|
| Rust | 1.80 | `actix` | 基于 Actix Web 的 Rust 服务模板 |

Rust 项目在模板矩阵中列为 **Rust**，属于当前新增但此前文档缺失的语言类型；旧文档中未收录 Rust 页面。

## 创建与配置

1. 按 [创建并运行语言应用](/docs/developer/applications/languages/create-application/) 进入 **添加Git应用**。
2. 在开发语言中选择 **Rust**，开发版本选择 **1.80**，开发模板选择 **`actix`**。
3. 在 **更多应用信息 → 应用端口** 中填写 Actix 服务实际监听端口，例如 `8080`；应与 `main.rs` 中绑定地址和端口保持一致。
4. 创建应用并初始化后，进入 **分支环境** 运行流水线，查看 Cargo 依赖下载、编译、镜像构建和部署日志。
5. 部署成功后，在 **工作负载 → 无状态** 中确认 Pod 就绪，并按需通过 **网络存储 → 路由** 暴露访问。

## 语言特定配置

- **Cargo 依赖**：仓库中应包含 `Cargo.toml` 和 `Cargo.lock`（推荐提交锁文件以固定依赖版本）；
- **私有 Crate**：使用企业私有 Cargo registry 或 Git 依赖时，在构建环境中配置凭据和 `cargo` 配置，不要把 Token 写入 `Cargo.toml`；
- **构建缓存与耗时**：首次编译需要下载和编译大量依赖，耗时可能较长；可在 Dockerfile 中利用 Cargo 分层缓存优化构建速度；
- **运行镜像**：优先使用多阶段构建，在构建镜像中编译，在精简运行时镜像中复制二进制和必要证书/动态库；
- **监听地址**：Actix 服务应监听 `0.0.0.0`，不要只监听 `127.0.0.1`，否则容器外无法访问；
- **日志与健康检查**：使用结构化日志输出到标准输出，并提供轻量健康检查端点供探针使用。

## 常见问题

### 为什么旧文档中没有 Rust？

Rust 模板是当前已上线但文档补充较晚的语言。现在可通过 **添加Git应用** 选择 Rust / 1.80 / actix，本页为对应说明。

### Cargo 构建失败或下载依赖超时？

检查集群到 crates.io 或企业镜像源的网络连通性，查看流水线日志中的失败依赖；私有依赖需要配置认证。可考虑在构建阶段设置镜像代理或 vendor 依赖。

### 编译时间很长怎么办？

Rust 项目尤其是 Actix 项目首次构建耗时较长。可以在 Dockerfile 中缓存依赖层，或适当增加构建资源限制/超时时间，并确认构建节点资源充足。

### 容器启动后无法访问？

确认 Actix 绑定地址为 `0.0.0.0`、应用端口与容器端口和 Service 目标端口一致，并检查运行镜像是否包含程序运行所需的动态库或 CA 证书。

## 相关文档

- [语言与开发模板](/docs/developer/applications/languages/)
- [创建并运行语言应用](/docs/developer/applications/languages/create-application/)
- [Git 应用](/docs/developer/applications/git/)
- [流水线](/docs/developer/delivery/pipelines/)
- [服务](/docs/developer/network-storage/service/)
- [路由](/docs/developer/network-storage/ingress/)
- [配置映射](/docs/developer/configuration/configmaps/)
- [保密字典](/docs/developer/configuration/secrets/)
