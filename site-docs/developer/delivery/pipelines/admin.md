---
title: "流水线管理员视角"
description: "管理员需要维护 Tekton 基础设施、平台 Task、ServiceAccount、权限与容量，并处理流水线运行问题。"
sidebar_position: 5
doc_type: how-to
audience: [admin, developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

上级：[流水线](/docs/developer/delivery/pipelines/)

开发者关注“如何用流水线交付应用”，管理员还需要保证流水线基础设施可用、权限可控、容量充足。

## 管理员职责

| 层级 | 职责 |
|---|---|
| **基础设施** | 维护 Tekton Pipelines、Pipelines as Code、构建缓存和镜像仓库；规划升级、监控与备份 |
| **平台能力** | 提供预装 Task、ServiceAccount、共享工作区和常用流水线模板 |
| **权限管理** | 控制谁能创建 Pipeline、谁只能运行、谁能审批；限制跨命名空间访问 |
| **性能与容量** | 规划并发 PipelineRun、工作空间容量、构建节点资源和镜像拉取带宽 |

## 典型场景

### 应用流水线（Embedded）

流水线定义随应用仓库一起维护，管理员通常只需要保证：

- Tekton 与 Pipelines as Code 正常运行
- 仓库使用的 ServiceAccount 存在，并具备推送镜像的权限
- 镜像仓库 Secret 已正确挂载
- 构建所需的存储、CPU、内存没有超过命名空间配额

应用仓库中的 `.tekton/` 目录和 PipelineRun 由平台自动生成，管理员不需要逐条维护业务流水线。

### 集群维护流水线

管理员也可以为升级、巡检、批量运维编写独立流水线。例如批量给节点打标签：

```yaml
apiVersion: tekton.dev/v1
kind: Pipeline
metadata:
  name: label-nodes
spec:
  params:
    - name: node-selector
      type: string
  tasks:
    - name: label
      taskSpec:
        params:
          - name: selector
            type: string
        steps:
          - name: kubectl
            image: bitnami/kubectl:1.31
            script: |
              #!/usr/bin/env sh
              set -eu
              kubectl get nodes -l "$(params.selector)" -o name \
                | xargs -r kubectl label --overwrite node \
                    maintenance-window=planned
```

这类流水线应使用专用 ServiceAccount，并与业务流水线隔离。

## 最佳实践

### 安全

- 按最小权限为流水线绑定 ServiceAccount，避免默认使用 `cluster-admin`
- 只允许来自受信仓库的镜像和 Task；固定镜像 digest，避免 `latest`
- 为 Task 设置 CPU/内存 requests 和 limits，防止构建任务拖垮节点
- Secret 通过 Kubernetes Secret 挂载，不要写进 Pipeline YAML 或日志

### 性能

- 为命名空间设置并发 PipelineRun 上限，避免同时构建过多
- 复用构建缓存和 Go/Node 依赖缓存，减少重复下载
- 拆分超大 Task，避免单个 Pod 运行过久
- 使用轻量构建镜像，减少拉取时间

### 可观测性

- 保留 PipelineRun 日志和事件，失败时能追溯到具体 Task
- 为失败率、排队时长、执行时长建立指标和告警
- 对审批、权限变更和流水线定义变更保留审计记录，建议至少 90 天

## 环境权限与流水线安全

平台按**应用项目成员角色 + 环境类型**判定流水线权限，而不是要求用户直接拥有 Tekton 或 Repository 的 Kubernetes RBAC。这样开发者不需要理解底层 CRD 权限，也不会因为项目命名空间的普通 `edit` 权限而绕过生产环境限制。

### 权限矩阵

“管理”表示可以编辑流水线定义、手动运行和回滚；查看角色成员可以查看流水线、发布历史和工作负载入口，但不能修改或运行。

| 角色 | dev | test | stage | prod |
|---|---|---|---|---|
| 项目管理员 | 管理 | 管理 | 管理 | 管理 |
| 开发者 | 管理 | 只读 | 只读 | 只读 |
| 质量测试 | 只读 | 管理 | 只读 | 只读 |
| 运维 | 管理 | 管理 | 管理 | 管理 |
| 查看 | 只读 | 只读 | 只读 | 只读 |

权限由控制台后端统一计算并下发到界面：无权限的环境在分支环境表中为只读，运行、回滚和保存操作都会被后端再次拒绝。修改项目成员角色后，权限最多在一个缓存周期（约 15 秒）内生效。

### Git 读写与凭据

分支环境的流水线文件保存在 Git 仓库中。控制台不把仓库令牌下发到浏览器，而是由后端服务账号读取项目的 Git 凭据并代为读写：

- 读操作要求用户是项目成员（含查看角色成员）；
- 写操作要求用户对目标分支所属环境有“管理”权限；
- 后端会拒绝路径穿越、非流水线文件、在流水线中指定任意 ServiceAccount 或任意 Secret 引用（只允许 PAC 注入的 `git_auth_secret` / `pac-gitauth-*`）。

项目命名空间需要存在 `kdo-console-repository-reader`（读取 Repository）和 `kdo-project-secret-view`（读取 Git 凭据）两个只读绑定，均只授予控制台服务账号。升级后如果页面提示“后端服务账号无权读取”，先检查这两个绑定。

### ServiceAccount 隔离

部署流水线使用专用 `kdc-deployer` ServiceAccount，它只具备部署应用所需的最小权限（不能读写 RBAC，Secret 仅按需读取）。平台做了多层限制：

1. 只有部署模板使用 `kdc-deployer`，构建模板仍使用各自命名空间的默认 ServiceAccount；
2. PAC 创建用户 `.tekton` 流水线时会清空用户指定的 `serviceAccountName` 和 `kube-do.cn/gitops-*` 标记，用户文件无法让 PAC 代建高权限运行；
3. 工作负载准入 webhook 禁止用户直接创建使用 `kdc-deployer` 的 Pod、PipelineRun、Deployment、DeploymentConfig、Job 等资源，只允许平台控制器身份；PAC 代建的部署运行还必须带 `kube-do.cn/gitops-role=deploy` 标记；
4. 项目命名空间中，普通成员创建的 Deployment/Pod/Job/DeploymentConfig/ReplicationController 不能挂载任何 Secret，防止通过 Pod 卷绕过 RBAC 读取 `cluster-kubeconfigs`、部署令牌或仓库令牌；环境命名空间仍允许普通应用 Secret；
5. 用户 PipelineRun 只能引用 PAC 控制器注入、且与 `pipelinesascode.tekton.dev/git-auth-secret` annotation 完全一致的 git-auth Secret；不能挂载 `cluster-kubeconfigs`、仓库令牌或其他项目 Secret。PAC 在事件运行和 follow-up 运行中都会清空用户指定的 `taskRunTemplate`/`taskRunSpecs` ServiceAccount 与保留标记，部署运行也会清空 per-task ServiceAccount；
6. 所有 AppProject 命名空间内的非可信工作负载禁止 `privileged`、`hostPath`、`hostNetwork`/`hostPID`/`hostIPC`、`runAsUser=0`、`procMount=Unmasked`、`seccompProfile=Unconfined` 和危险 capability，避免从节点侧绕过命名空间隔离；
7. 修改 Repository 的 `settings` 或 `devInfo` 也会触发项目级和环境级授权；非控制台调用方不能用本地环境权限操作成员集群环境。

如果客户使用 Tekton Triggers 或自建控制器创建流水线，需要把对应服务账号加入 `PIPELINE_GUARD_ALLOWED_USERS`。灰度期间可以设置 `PIPELINE_GUARD_AUDIT_ONLY=true`，只记录不拒绝。

### 多集群行为

权限判定全部在主集群完成，控制台不访问成员集群：

- `AppProject`、`AppEnv`、`User`、`Group` 都从主集群读取；
- 部署流水线在主集群的项目命名空间创建，通过 `kdc-deployer` 和项目内的 `cluster-kubeconfigs` 连接成员集群；
- 成员集群只作为部署目标，不需要为控制台或普通成员授予额外权限；
- 成员集群暂时不可达不会影响权限查询和页面展示，只会让实际部署失败。

### 跨集群手动部署与回滚

跨集群部署时，控制台会先完成环境权限校验，再通过服务令牌把请求转给 Pipelines as Code。服务令牌放在 `pac-manual-token` Secret 中，同时注入控制台和 PAC 控制器。使用 `kdo-install` 安装或升级时，安装器会自动生成 token，并在 `kubedo-system` 与 `pipelines-as-code` 两个命名空间创建同值 Secret，同时重启已存在的 console/PAC Deployment；手工安装时使用以下命令：

```bash
TOKEN=$(openssl rand -hex 32)
for ns in kubedo-system pipelines-as-code; do
  kubectl -n "$ns" create secret generic pac-manual-token \
    --from-literal=token="$TOKEN"
done
kubectl -n kubedo-system rollout restart deploy/console
kubectl -n pipelines-as-code rollout restart deploy/pipelines-as-code-controller
```

控制台与 PAC 控制器分别在自己的命名空间读取 `pac-manual-token`，两个 Secret 的值必须完全一致；不要只创建其中一个。Secret 在 Pod 启动后新增时，必须重启对应 Deployment 才能生效。Secret 不存在时，单集群操作不受影响，但跨集群的生产环境手动部署和回滚会返回 403。

### 升级顺序

1. 应用新版 KDC 清单（RBAC、Repository 与工作负载 webhook，确认包含 `vworkloadsa` 且规则覆盖 `tasks`/`pipelines`）；
2. 升级 Pipelines as Code（部署 ServiceAccount、用户 SA/标记清理、init 环境授权、按环境初始化）；
3. 升级控制台；
4. 重新应用流水线模板（`kubedo-cm.yaml`），确认只有部署模板使用 `kdc-deployer`；
5. 先以 `REPOSITORY_GUARD_AUDIT_ONLY` 和 `PIPELINE_GUARD_AUDIT_ONLY` 观察准入日志，再切换为拒绝。

### 验证与排障

```bash
# 控制台服务账号能否读取项目资源
kubectl auth can-i get repositories.pipelinesascode.tekton.dev -n <project> \
  --as=system:serviceaccount:kubedo-system:console
kubectl auth can-i get secrets -n <project> \
  --as=system:serviceaccount:kubedo-system:console

# 普通成员不能直接使用部署身份
kubectl auth can-i create pods -n <project> \
  --as=<user>
```

常见提示：

- “没有权限修改该环境的流水线”：当前角色不允许管理该环境，联系项目管理员调整成员角色；
- “后端服务账号无权读取 Repository / Git 凭据”：检查上述两个项目级只读绑定；
- “流水线服务拒绝请求 (env_forbidden)”：控制台校验通过但 PAC 侧拒绝，检查服务令牌和 PAC 日志；
- 创建使用 `kdc-deployer` 的工作负载被拒绝：这是预期行为，请通过控制台运行流水线。

## 常见问题

### PipelineRun 一直处于 Running

1. 查看 `kubectl describe pipelinerun <name> -n <ns>` 的 Conditions
2. 检查 Task Pod 是否 Pending：资源不足、PVC 未绑定、镜像拉取失败都会导致阻塞
3. 检查 ServiceAccount 是否存在，镜像仓库 Secret 是否可读
4. 检查是否有 ApprovalTask 正在等待审批

### 如何限制用户只能运行特定流水线

平台按应用项目成员角色和环境类型统一判定流水线权限，不要通过直接授予 Tekton RBAC 绕过项目角色或环境护栏。若只想让成员查看流水线，请在项目中分配“查看”角色；若只允许特定人员手动运行或部署，由项目管理员调整其在项目中的角色，或在分支环境中关闭自动触发并确认目标环境权限。只有自动化控制器或专用 ServiceAccount 场景才使用最小化的 Tekton RBAC，并纳入环境准入审计。

### 如何检查 Tekton 组件是否正常

```bash
kubectl get pods -n tekton-pipelines
kubectl get pods -n pipelines-as-code
kubectl get pipelinerun -A
```

重点关注控制器、webhook、PAC controller 是否 Ready。

### 部署流水线放在哪里，升级后需要重新部署吗

平台预置的构建/部署模板 ConfigMap 位于 `kubedo` 命名空间，由安装器/升级流程维护；Pipelines as Code 控制器位于 `pipelines-as-code` 命名空间。自定义流水线应放在业务仓库或独立的 GitOps 仓库中；升级 Tekton 后不需要重新创建业务 PipelineRun，但需要确认 Task 的 `apiVersion` 和准入 webhook 兼容。
