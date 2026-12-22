---
title: ".NET 历史模板说明"
description: "说明 KDO 当前模板矩阵已不包含 .NET 开发模板，以及 .NET 项目可采用的镜像构建与部署路径。"
sidebar_position: 7
doc_type: explanation
audience: [developer]
owner: docs-ops
last_reviewed: 2026-12-22
status: stable
---

## 当前状态

当前线上 KDO 开发模板矩阵中**不包含 .NET 开发语言/模板**。在 **应用管理 → Git应用 → 添加Git应用** 的开发语言下拉中，没有 `.NET` 选项，因此不能再按旧文档通过选择 .NET 模板直接创建应用。

旧版本文档中关于 `.NET` 自动识别 `*.csproj` / `*.sln`、选择 SDK 版本、还原 NuGet 包并生成镜像的流程，仅反映历史模板行为，不代表当前控制台可用功能。如果所在集群仍保留旧模板，必须以控制台实际下拉选项为准。

## 当前可选路径

### 使用构建 + 部署镜像

如果 .NET 项目只需要生成镜像并部署：

1. 在仓库中准备可用的 Dockerfile，明确使用所需的 .NET SDK 和运行时镜像版本；
2. 进入 **应用管理 → 构建**，点击 **创建 构建**；
3. 填写 Git Repo URL、选择支持 Dockerfile 的构建策略（需集群已安装）、填写输出镜像和推送 Secret；
4. 创建并触发构建，查看 BuildRun 日志确认 NuGet 还原、发布和镜像推送成功；
5. 使用生成的镜像通过 [部署镜像](/docs/developer/applications/manual-image/) 部署，或更新已有工作负载的镜像；
6. 如需环境配置，将连接字符串等放入 ConfigMap/Secret，并引用到工作负载中。

### 联系平台管理员确认模板

如果团队需要长期以 Git 应用方式持续交付 .NET 项目，请联系平台管理员确认是否已配置或计划提供 .NET 开发模板。管理员新增模板后，控制台表单会自动出现对应语言/版本/模板选项。

## Dockerfile 编写建议

- 使用多阶段构建，在 SDK 镜像中完成还原和发布，在运行时镜像中仅复制发布产物；
- 固定 SDK 和运行时版本标签，避免基础镜像漂移；
- 使用私有 NuGet 源时，在构建过程中通过 Secret 注入凭据，不要写入 Dockerfile 或 `NuGet.Config` 仓库文件；
- 明确暴露端口并让应用监听 `0.0.0.0`，避免仅限容器内回环地址；
- 配置健康检查端点和非 root 运行用户；
- 确保构建环境网络可访问 NuGet 源和容器镜像仓库。

## 常见问题

### 为什么找不到 .NET 开发语言？

当前模板矩阵未包含 .NET。请使用 **构建** 生成镜像，再通过 **部署镜像** 或已有工作负载部署。不要在旧表单中寻找不存在的字段。

### 旧集群还能看到 .NET 模板怎么办？

旧集群可能仍保留历史模板。此时可以继续使用旧模板，但建议验证构建运行和部署流程是否仍受支持；新功能和新文档以当前控制台实际模板为准。

### 可以用 Git 应用选择其他语言模板来运行 .NET 镜像吗？

不推荐这样做。语言模板会生成对应语言的构建文件和示例代码，与 .NET 项目不匹配。优先使用自定义 Dockerfile 配合构建功能。

## 相关文档

- [应用管理概览](/docs/developer/applications/)
- [构建](/docs/developer/applications/image-builds/)
- [部署镜像](/docs/developer/applications/manual-image/)
- [语言与开发模板](/docs/developer/applications/languages/)
- [保密字典](/docs/developer/configuration/secrets/)
