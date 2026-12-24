---
title: "构建"
description: "在 KDO 的构建页面创建和管理 Shipwright Build，从 Git 源码构建容器镜像，并在构建运行中查看日志。"
sidebar_position: 3
doc_type: explanation
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 入口与页面说明

**构建** 页面的入口是 **应用管理 → 构建**，对应控制台中的 Shipwright `Build` 资源列表。页面标题为 **构建**；空态按钮为 **创建 构建**。如果收藏过早期版本的构建页面路径，控制台会跳转到当前构建列表。

这里的“构建”只负责**从源码生成并推送容器镜像**，不会自动创建 Deployment 或 Service。需要持续构建并发布到多个环境时，请使用 [Git 应用](/docs/developer/applications/git/)；已经构建好的镜像可以通过 [部署镜像](/docs/developer/applications/manual-image/) 运行。

![创建 Shipwright 构建](imgs/create-build.webp)

*图：创建 Shipwright 构建表单，可配置名称、Git 仓库、构建策略、参数、卷、输出镜像、推送 Secret 和环境变量。*

## 适用场景

- 代码仓库中已有 Dockerfile 或平台支持的构建策略，只需要产生镜像；
- 需要独立验证某个分支或提交能否成功构建；
- 已有自己的部署流程，只希望 KDO 负责构建和推送镜像；
- 希望把镜像推送到指定 Registry，再由其他系统或清单引用。

与 Git 应用的区别：

| 维度 | 构建（Shipwright Build） | Git 应用 |
|---|---|---|
| 主要目标 | 生成并推送镜像 | 构建、写回清单并部署到环境 |
| 是否管理分支环境 | 否 | 是 |
| 是否自动创建 Deployment | 否 | 通过部署流水线更新工作负载 |
| 是否出现在项目应用列表 | 否，作为构建资源独立展示 | 是 |
| 适合场景 | 单次或独立镜像构建 | 多分支、多环境持续交付 |

## 创建构建

### 前置条件

1. 对目标命名空间有创建和编辑构建资源的权限；
2. Git 仓库可被集群访问，并且已准备好读取仓库所需的凭据；
3. 仓库中存在 Dockerfile 或与所选构建策略匹配的源码结构；
4. 输出镜像所在的 Registry 可推送。若为私有仓库，需要提前创建包含登录凭据的 **推送 secret**；
5. 已确认目标命名空间中存在可用的构建策略。

### 操作步骤

1. 进入 **应用管理 → 构建**。
2. 点击 **创建 构建**。
3. 选择 **表单** 或 **YAML** 方式填写构建定义。表单主要字段如下：

| 字段 | 说明 |
|---|---|
| **名称** | 构建资源名称，在同一命名空间内唯一。 |
| **源 / Git Repo URL** | 源码仓库地址，例如 `https://github.com/example/app.git`；展开 **显示高级 Git 选项** 可按需指定分支、提交、Context dir、Git 凭据/源 Secret 等。 |
| **构建策略** | 选择集群中可用的 `BuildStrategy` 或 `ClusterBuildStrategy`，决定使用哪种方式执行构建。 |
| **参数** | 所选构建策略声明的参数（Parameters），分必填与可选参数；切换构建策略后参数列表会按策略定义刷新。 |
| **卷** | 所选构建策略声明为可覆盖（overridable）的卷；可为每个卷选择卷类型（EmptyDir、Config Map、Secret、PersistentVolumeClaim）及对应资源。 |
| **输出镜像** | 构建完成后推送的完整镜像地址和标签，例如 `registry.example.com/team/app:1.0.0`。 |
| **推送 secret** | 推送镜像到私有仓库时使用的 Secret，可下拉选择已有 Secret 或 **创建新 Secret**；公开仓库或已授权的集群环境可能不需要。 |
| **环境变量** | 构建过程需要的非敏感参数，例如 `JAVA_OPTS` 或构建参数。敏感信息应放入 Secret。 |

4. 点击底部 **创建** 保存。平台会创建 Shipwright `Build` 资源，之后可在构建详情点击 **开始构建** 启动构建并生成 `BuildRun`。
5. 在构建详情的 **构建运行** 页签查看运行列表；点击某次 BuildRun 进入其 **详情**，在 **日志（Logs）** 页签查看步骤日志。成功后在输出镜像地址对应的 Registry 中确认镜像已推送。

### 使用 YAML 创建

表单不能覆盖的字段可以切换到 YAML 视图编辑。YAML 中应至少确认：

- `spec.source` 中的 Git 仓库地址及凭据引用；
- `spec.strategy` 指向的构建策略存在；
- `spec.output.image` 指向正确的镜像仓库和标签；
- 私有仓库推送引用的 Secret 位于同一命名空间并包含正确的镜像仓库认证信息。

## 构建运行与排查

创建 `Build` 后，平台通过 `BuildRun` 执行实际构建。构建详情提供 **详情**、**YAML**、**构建运行**、**事件** 四个页签，**没有“日志”页签**：

- 在构建详情的 **构建运行** 页签查看每次构建运行的状态、开始时间、耗时和入口；
- 点击某次 BuildRun 进入构建运行详情，页签为 **详情**、**YAML**、**日志**、**事件**，其中 **日志** 显示构建步骤输出；也可从构建详情侧栏的构建运行条目点击 **查看日志**；
- 在构建运行详情或事件中查看镜像推送结果和失败原因。

常见失败原因：

| 现象 | 排查方向 |
|---|---|
| 拉取源码失败 | 检查 Git Repo URL、高级 Git 选项中的分支/Context dir、Git 凭据或源 Secret 是否存在及权限是否正确；仓库是否允许集群访问。 |
| Dockerfile 或策略执行失败 | 查看失败步骤日志，确认 Dockerfile 路径、基础镜像拉取、依赖下载和构建命令。 |
| 推送镜像 401/403 | 检查推送 Secret 的 Registry 地址和账号权限，Secret 是否在目标命名空间。 |
| 找不到构建策略 | 确认集群已安装所选 `BuildStrategy` / `ClusterBuildStrategy`，或选择其他可用策略；如策略需要参数，确认必填参数已填写。 |
| BuildRun 一直等待 | 检查命名空间配额、节点资源及执行构建的任务状态。 |

构建日志中可能包含敏感信息，分享日志或截图前应先脱敏。

## 使用构建产物部署

构建成功后，输出镜像可以直接用于部署：

1. 进入 **快速创建 → 容器镜像**，或 **应用管理 → +添加 → 容器镜像**，使用新镜像创建部署；
2. 在已有 Deployment 等无状态工作负载中更新容器镜像版本；
3. 把新镜像 tag 写入 Helm values 或 GitOps 部署清单，由对应发布流程更新环境。

如果需要每次推送代码后自动构建并更新环境部署清单，应使用 [Git 应用](/docs/developer/applications/git/)，而不是只用独立的 Build 资源。

## 最佳实践

- 每次构建使用明确的镜像 tag（例如提交 SHA 或版本号），避免覆盖 `latest`；
- 将 Git 凭据和 Registry 凭据分别放入 Secret，不要写进 Dockerfile 或构建环境变量明文；
- 在 CI 中优先执行质量检查，再执行镜像构建和部署；
- 对构建产物保留来源信息（仓库、分支、提交），便于回滚和审计；
- 定期清理不再使用的旧 BuildRun，避免占用集群存储和任务历史。

## 常见问题

### Q: 创建构建后会自动部署吗？

不会。**构建** 只生成并推送镜像，不会创建 Deployment 或 Service。要运行镜像，请使用 **部署镜像** 或在现有工作负载中更新镜像。

### Q: 构建和 Git 应用有什么区别？

Git 应用会创建项目应用记录、初始化开发模板、管理分支环境和部署清单，并在清单变化时部署；构建页面只维护 Shipwright `Build` 和 `BuildRun`。

### Q: 如何更新构建使用的 Dockerfile 或分支？

修改源码仓库中的 Dockerfile 后，在构建详情点击 **开始构建** 重新触发构建即可。如果使用高级 Git 选项指定了固定分支、提交或 Context dir，需要同步更新对应字段。

### Q: 构建产生的镜像存储在哪里？

镜像存储在“输出镜像”字段指定的容器镜像仓库中，例如 Harbor 或云厂商镜像仓库。KDO 负责把镜像推送过去，不会把镜像保存在集群本地。

## 相关文档

- [应用管理概览](/docs/developer/applications/)
- [Git 应用](/docs/developer/applications/git/)
- [部署镜像](/docs/developer/applications/manual-image/)
- [流水线](/docs/developer/delivery/pipelines/)
- [保密字典](/docs/developer/configuration/secrets/)
- [工作负载](/docs/developer/workloads/)
