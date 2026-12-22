---
title: "Dockerfile 历史模板说明"
description: "说明 KDO 当前模板矩阵已不包含 Dockerfile 开发模板，以及使用 Dockerfile 构建镜像的替代路径。"
sidebar_position: 10
doc_type: explanation
audience: [developer]
owner: docs-ops
last_reviewed: 2026-12-22
status: stable
---

## 当前状态

当前线上 KDO 开发模板矩阵中**不包含 Dockerfile 开发语言/模板**。在 **应用管理 → Git应用 → 添加Git应用** 中，不能选择 `Dockerfile` 作为开发语言，也不存在旧文档中“代码根目录有 Dockerfile 即自动识别为 Dockerfile 类型”的创建流程。

旧文档中关于 Dockerfile 模板的“编译原理”、部署示例和私有仓库配置说明属于历史模板行为，不再适用于当前新建界面。

## 推荐做法

### 使用构建功能生成镜像

需要根据仓库 Dockerfile 构建镜像时：

1. 确认集群已安装支持 Dockerfile 的构建策略，并确认当前成员有目标命名空间的构建权限；
2. 进入 **应用管理 → 构建**，点击 **创建 构建**；
3. 填写 Git Repo URL、名称、选择构建策略、输出镜像和推送 Secret；
4. 按需填写环境变量和高级 Git 选项（分支、提交等）；
5. 创建后触发构建，在构建运行中查看 Dockerfile 每一步日志；
6. 构建成功后，用 [部署镜像](/docs/developer/applications/manual-image/) 部署输出镜像，或在已有工作负载中更新镜像版本。

该流程只生成镜像，不会自动创建 Deployment 或 Service。如果需要自动写回清单并部署到环境，需要在 Git 应用中结合自定义流水线，或使用 [流水线](/docs/developer/delivery/pipelines/) 自行编排。

### 联系平台管理员

如果团队希望恢复 Dockerfile 语言模板，或需要特定构建策略支持，请联系平台管理员确认当前集群模板与构建策略配置。控制台显示的可选模板以平台实际配置为准。

## Dockerfile 编写要点

- 使用多阶段构建，将编译环境与运行时镜像分离；
- 基础镜像使用明确版本标签，并保证集群/构建节点可拉取；
- 不要把密码、Token、私有凭证写入 Dockerfile 或 `ARG` 默认值；使用 Secret 挂载或构建参数时注意避免泄露到日志；
- 明确 `EXPOSE` 端口并确保应用监听 `0.0.0.0`；
- 为容器配置合理的启动命令、健康检查和非 root 用户；
- 如果依赖私有镜像仓库，提前准备好推送 Secret 和拉取凭据。

## 常见问题

### 为什么添加 Git 应用时没有 Dockerfile 选项？

当前模板列表已不包含 Dockerfile。请使用 **应用管理 → 构建** 选择支持 Dockerfile 的构建策略生成镜像。

### 可以用 Git 应用部署 Dockerfile 项目吗？

如果项目包含其他受支持语言，可以选择对应语言模板生成流水线；如果项目使用多阶段 Dockerfile 且不依赖语言模板，优先采用构建 + 部署镜像，或由团队自定义流水线。

### 旧版本文档中的“自动识别 Dockerfile”是否仍有效？

不再适用于当前新建流程。当前 Git 应用模板需要显式选择开发语言、版本和模板，控制台不提供 Dockerfile 语言。旧集群如仍显示该模板，以控制台实际选项为准。

## 相关文档

- [应用管理概览](/docs/developer/applications/)
- [构建](/docs/developer/applications/image-builds/)
- [部署镜像](/docs/developer/applications/manual-image/)
- [流水线](/docs/developer/delivery/pipelines/)
- [语言与开发模板](/docs/developer/applications/languages/)
- [保密字典](/docs/developer/configuration/secrets/)
