---
title: "Helm 应用"
description: "在 KDO 的 Helm 发布页面浏览 Chart 目录，安装、升级、回滚和删除 Helm 发布。"
sidebar_position: 4
doc_type: explanation
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 入口与页面说明

Helm 应用位于 **应用管理 → Helm应用**，页面标题为 **Helm 发布**（路由 `/helm/ns/:ns`）。

如果当前命名空间还没有 Helm 发布，空态区域会显示链接 **浏览目录以发现可用的 Helm Chart**。可以：

- 在 **Helm 应用** 页面点击该链接浏览 Chart 目录；
- 或在左侧 **应用管理 → +添加** 中选择 **Helm Chart**；
- 选择 Chart 后，按向导填写版本、命名空间和 values，然后安装。

Helm 应用与 [Git 应用](/docs/developer/applications/git/) 不同：Git 应用以 Git 仓库和分支环境为单位管理构建与发布，Helm 应用以 Chart 和 Release 为单位管理一组 Kubernetes 资源。

![Helm 发布页面](imgs/helm-releases.webp)

*图：应用管理 → Helm应用 的 Helm 发布页面。*

## 为什么使用 Helm

Helm 是 Kubernetes 的包管理器。一个 Chart 可以把 Deployment、Service、ConfigMap、Secret、持久性卷声明等资源模板化，并通过 values 参数化配置。

- **模板化**：一次定义 Chart，可在多个环境重复安装；
- **版本管理**：Chart 版本和 Release 历史可追踪，支持升级与回滚；
- **依赖管理**：Chart 可声明并安装依赖 Chart；
- **参数化**：不同环境使用相同 Chart，只替换 values 中的镜像、副本、域名和资源配额；
- **生态成熟**：社区已有大量数据库、消息队列、监控和中间件 Chart。

## 核心概念

| 概念 | 说明 |
|---|---|
| **Chart** | 一组模板化的 Kubernetes 资源定义及其默认 values，是 Helm 的分发单元。 |
| **Repository** | 存放 Chart 的仓库。控制台的 Chart 目录来自平台已配置的仓库。 |
| **Release** | Chart 在某个命名空间中的一次安装实例，每个 Release 有独立名称和版本历史。 |
| **Values** | 覆盖 Chart 默认参数的配置，例如镜像地址、副本数、存储大小、账号 Secret 和资源限制。 |

## 安装流程

```mermaid
flowchart TD
    A[应用管理 → Helm应用] --> B{是否有可用 Chart}
    B -->|空态| C[浏览 Chart 目录]
    A --> D[+添加 → Helm Chart]
    C --> E[选择 Chart 与版本]
    D --> E
    E --> F[确认命名空间 / 环境]
    F --> G[填写 values 与参数]
    G --> H[安装并等待发布就绪]
    H --> I[查看 Release 详情与工作负载]
    I --> J[升级 / 回滚 / 删除 Helm 发布]
```

### 安装 Chart

1. 选择正确的项目、环境和集群（页面顶部的项目、环境上下文决定要部署到的命名空间）。
2. 进入 **应用管理 → Helm应用**，打开 Chart 目录；或使用 **+添加 → Helm Chart**。
3. 选择 Chart，并查看可用的 Chart 版本和说明。
4. 填写发布名称和必要的 values。至少检查以下参数：
   - 镜像仓库、镜像标签和拉取策略；
   - Service 类型、端口和路由/Ingress 主机名；
   - 持久化存储是否开启，StorageClass 和容量是否符合集群配置；
   - 账号密码、Token 等敏感参数是否通过已有 Secret 引用；
   - CPU、内存的 requests 和 limits 是否适合当前环境。
5. 确认安装并等待 Release 状态变为就绪。安装后可到对应命名空间的工作负载、服务、路由和配置页面检查生成的资源。

小规模测试环境可以先减少副本和资源配额；正式环境应至少配置合理的资源限制、健康检查和持久化存储。

### 管理 Helm 发布

在 **Helm 发布** 列表中点击一个 Release，可以查看其基本信息、Chart 版本、部署状态、资源清单和 values。常用操作包括：

- **升级**：选择新的 Chart 版本或修改 values 后升级 Release；
- **回滚**：在发布历史中选择之前的 Revision 回滚；
- **删除 Helm 发布**：删除该 Release 及其由 Helm 管理的工作负载和关联资源（操作菜单名称为 **删除 Helm 发布**）；
- **查看资源**：跳转到 Deployment、Pod、Service、Secret 等 Kubernetes 资源。

升级或删除 Helm 发布前应确认当前命名空间中的资源是否由该 Release 独占管理，避免影响其他应用或共享数据库。

## values 配置说明

### 常见参数

不同 Chart 的 values 字段不同，安装前应优先查看 Chart 自带的 `values.yaml` 说明。常见配置包括：

```yaml
image:
  repository: registry.example.com/team/app
  tag: "1.2.0"
  pullPolicy: IfNotPresent
replicaCount: 2
service:
  type: ClusterIP
  port: 8080
resources:
  requests:
    cpu: 100m
    memory: 256Mi
  limits:
    cpu: 500m
    memory: 512Mi
```

以上只是常见结构示例，实际字段名称以所选 Chart 为准。

### 敏感信息

- 密码、Token、私钥和 kubeconfig 不应直接写在 values 或 Git 仓库中；
- 优先在 **配置 → 保密字典** 中创建 Secret，再在 values 中引用 Secret 名称或已有 Secret；
- 如果 Chart 会自行创建 Secret，请确认 values 中的默认密码已被覆盖，并在安装后检查 Secret 的权限和内容。

## 多环境部署

Helm 应用按命名空间安装，因此可以在同一个项目的不同环境中分别安装同一个 Chart：

- 在 **开发环境（dev）** 使用较小的副本数、测试数据库和调试配置；
- 在 **测试环境（test）** 使用更接近生产的参数进行验证；
- 在 **生产环境（prod）** 使用正式域名、持久化存储、备份和高可用副本。

每个环境应使用不同的 Release 名称或不同的命名空间，values 文件分别维护，避免开发环境操作影响到生产环境。角色操作范围以[项目管理](/docs/developer/projects/#角色与环境权限)为唯一来源：开发者仅 `dev` 可写、质量测试仅 `test` 可写、运维可写所有环境（包括自定义环境）、查看角色只读。

## 最佳实践

- 先在小环境安装验证，再升级到重要环境；
- 锁定 Chart 版本和镜像 tag，不要在生产环境长期使用 `latest`；
- 对数据库、消息队列等有状态 Chart 明确配置持久化存储和备份策略；
- 修改 values 前先查看 Release 当前 values 和升级说明，确认变更范围；
- 安装后检查 Pod、Service、Ingress 和持久性卷声明是否正常；
- 执行 **删除 Helm 发布** 前确认不会误删共享资源或数据卷。

## 常见问题

### Q: 为什么没有看到可用的 Chart？

Chart 目录来自平台配置的 Helm 仓库。可能是仓库尚未配置、网络不可达或同步失败，请查看页面提示并联系平台管理员确认 Chart 仓库配置。

### Q: Helm 安装一直处于 pending 或失败怎么办？

检查 Release 事件和对应 Pod 状态，常见原因包括：

- 镜像地址错误或镜像仓库凭据缺失；
- StorageClass 不存在或容量不足，导致持久性卷声明一直 Pending；
- Service 端口或 Ingress 主机名冲突；
- values 中的字段与 Chart 版本不匹配；
- 当前命名空间资源配额或成员权限不足。

### Q: 如何升级 Helm 应用？

在 Release 详情中选择升级，修改 Chart 版本或 values 后提交。升级失败时可以查看失败事件，必要时回滚到上一个成功的 Revision。升级前建议先确认备份和回滚方案。

### Q: 升级失败如何回滚？

在 Release 的发布历史中选择之前成功的 Revision 执行回滚。回滚会恢复该 Release 之前的模板和 values，但不会自动恢复外部数据库中的数据；涉及数据迁移的升级需要提前备份。

### Q: Helm 应用和 Git 应用如何选择？

- 以自有代码仓库为主、需要自动构建和多环境交付：选择 **Git 应用**；
- 部署现成 Chart、中间件、监控套件或多个 Kubernetes 对象组合：选择 **Helm 应用**；
- 只有镜像、无需源码构建：选择 [部署镜像](/docs/developer/applications/manual-image/)。

## 相关文档

- [应用管理概览](/docs/developer/applications/)
- [Git 应用](/docs/developer/applications/git/)
- [部署镜像](/docs/developer/applications/manual-image/)
- [配置映射](/docs/developer/configuration/configmaps/)
- [保密字典](/docs/developer/configuration/secrets/)
- [持久性卷声明](/docs/developer/network-storage/pvc/)
