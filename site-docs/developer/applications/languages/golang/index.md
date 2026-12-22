---
title: "Golang 项目部署"
description: "在 KDO 中通过 Golang 开发模板（gin）创建、构建和部署 Go Web 应用，并说明当前版本标签显示异常。"
sidebar_position: 4
doc_type: explanation
audience: [developer]
owner: docs-ops
last_reviewed: 2026-12-22
status: stable
---

## 概述

KDO 提供基于 **`gin`** 框架的 Golang 开发模板，用于从 Git 仓库初始化、构建和部署 Go Web 应用。模板会生成示例项目、Dockerfile、部署清单和分支环境流水线，构建过程支持从 `go.mod` 下载模块并编译二进制文件。

## 可选版本与模板

| 开发语言 | 当前控制台版本显示 | 开发模板 | 说明 |
|---|---|---|---|
| Golang | `9` | `gin` | 当前模板版本标签显示为 `9`，属于模板标签配置异常，不是常规 Go 版本号 |

:::note 关于版本标签 `9`

当前线上模板的 Golang 版本下拉显示为 `9`，这是模板元数据标签配置问题，并不存在“Go 9”这一版本。文档无法根据该标签准确说明实际 Go 工具链版本；请以平台管理员修正后的控制台显示或集群实际模板配置为准。创建应用时选择 **Golang / 当前显示版本 / `gin`** 即可使用 Gin 模板。

旧文档中出现的 Go 1.24、1.15～1.24 等版本范围已不代表当前控制台模板，不应继续照填。

:::

## 创建与配置

1. 按 [创建并运行语言应用](/docs/developer/applications/languages/create-application/) 进入 **添加Git应用**。
2. 开发语言选择 **Golang**，版本以下拉列表当前实际项为准，开发模板选择 **`gin`**。
3. 在 **更多应用信息 → 应用端口** 中填写应用实际监听端口。Gin 示例通常监听 `8080`，请与 `main.go` 或路由启动配置保持一致。
4. 创建应用并初始化后，在 **分支环境** 中运行流水线，确认 Go 模块下载、编译和镜像构建成功。

仓库根目录应包含 `go.mod`（以及 `go.sum`），并确保主包入口可以被构建命令正确找到。如果项目入口不在默认路径，请修改仓库中的 Dockerfile 或 `.tekton` 流水线构建命令。

## 语言特定配置

- **模块代理**：Go 模块默认从公共代理或 `GOPROXY` 指定的代理下载。使用企业私有 Go 代理时，在构建环境中设置 `GOPROXY` 和必要的凭据 Secret；
- **私有模块**：私有 Git 仓库模块需在构建环境配置对应凭据，避免在 `go.mod` 中嵌入 Token；
- **构建参数**：可使用 `CGO_ENABLED=0` 构建静态二进制，减少运行镜像的基础依赖；如项目需要 CGO，请确认运行镜像包含对应动态库；
- **启动命令**：模板会生成默认启动命令，确保二进制名称与实际编译产物一致；
- **健康检查**：为 Gin 应用提供轻量健康检查路由，并配置合理的就绪/存活探针；
- **资源限制**：根据并发和内存使用调整 requests/limits，Go 服务在容器中可能因 GOMEMLIMIT 或容器内存限制需要额外调优。

## 常见问题

### 为什么 Golang 版本显示为 `9`？

这是当前模板标签配置异常，不代表真实的 Go 版本。请保留该模板完成应用创建，或联系平台管理员确认/更新 Golang 模板标签。不要按照旧文档手动填写 Go 1.24 等版本号。

### 拉取依赖失败怎么办？

检查集群网络能否访问 Go 模块代理，是否需要配置 `GOPROXY`、`GOSUMDB` 或 `GOPRIVATE`；私有模块还需要正确的 Git 凭据。查看流水线构建步骤日志可以定位具体失败模块。

### 编译成功但容器无法启动？

确认 Dockerfile 中二进制复制路径、架构（amd64/arm64，与集群节点一致）和启动命令正确。尝试在本地使用构建出的镜像运行验证。

### 如何修改应用端口？

同步修改 Gin 监听地址（例如环境变量 `PORT` 或启动参数）、应用表单/分支环境中的应用端口、Deployment 容器端口和 Service 目标端口。

## 相关文档

- [语言与开发模板](/docs/developer/applications/languages/)
- [创建并运行语言应用](/docs/developer/applications/languages/create-application/)
- [Git 应用](/docs/developer/applications/git/)
- [流水线](/docs/developer/delivery/pipelines/)
- [配置映射](/docs/developer/configuration/configmaps/)
- [保密字典](/docs/developer/configuration/secrets/)
