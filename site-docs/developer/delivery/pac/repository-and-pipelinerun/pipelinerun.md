---
title: "PipelineRun 配置"
description: "创建和配置 PipelineRun：基本流程、完整示例、动态变量、解析器注解、事件匹配、事件过滤和自动取消。"
sidebar_position: 5
doc_type: reference
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

上级：[Repository 与 PipelineRun](/docs/developer/delivery/pac/repository-and-pipelinerun/)

## 创建 PipelineRun 的基本流程

1. 确保已配置 Pipelines as Code 与 Git 仓库提供商集成
2. 已创建 Repository CR 定义仓库连接
3. 在仓库根目录创建 `.tekton` 目录
4. 在 `.tekton` 目录中创建 `.yaml` 或 `.yml` 文件，包含 PipelineRun CR 定义
5. 添加事件匹配注解
6. 提交并推送代码
7. 触发匹配的事件（如创建 PR 或 push）

## 完整 PipelineRun 示例

```yaml
apiVersion: tekton.dev/v1
kind: PipelineRun
metadata:
  name: maven-build
  annotations:
    # 引用集群内预置的 git-clone Task
    pipelinesascode.tekton.dev/task: "[git-clone]"
    # 匹配 pull request 事件
    pipelinesascode.tekton.dev/on-event: "[pull_request]"
    # 目标分支为 main 或 release
    pipelinesascode.tekton.dev/on-target-branch: "[main, release]"
    # 仅当 src/** 路径有变更时触发
    pipelinesascode.tekton.dev/on-path-change: "[src/**]"
    # 自动取消进行中的相同 PR 的流水线
    pipelinesascode.tekton.dev/cancel-in-progress: "true"
spec:
  pipelineSpec:
    workspaces:
      - name: shared-workspace
    tasks:
      - name: fetch-repo
        taskRef:
          resolver: cluster
          params:
            - name: kind
              value: task
            - name: namespace
              value: kubedo
            - name: name
              value: git-clone
        params:
          - name: url
            value: "{{ repo_url }}"
          - name: revision
            value: "{{ revision }}"
        workspaces:
          - name: output
            workspace: shared-workspace
      - name: build-from-source
        taskRef:
          resolver: cluster
          params:
            - name: kind
              value: task
            - name: name
              value: maven
            - name: namespace
              value: kubedo
        workspaces:
          - name: source
            workspace: shared-workspace
```

**注解说明**：

| 注解 | 说明 |
|---|---|
| `pipelinesascode.tekton.dev/task` | 引用集群内预置的 `git-clone` Task |
| `pipelinesascode.tekton.dev/on-event` | 匹配 pull request（或 merge request）事件 |
| `pipelinesascode.tekton.dev/on-target-branch` | 指定 PR 目标为 `main` 或 `release` 分支时触发 |
| `pipelinesascode.tekton.dev/on-path-change` | 仅在 `src` 目录下的文件有变更时触发 |
| `pipelinesascode.tekton.dev/cancel-in-progress` | 同一 PR 重新触发时取消先前运行 |

## 动态变量

Pipelines as Code 提供了丰富的动态变量，可在 PipelineRun 定义中以 `{{ var }}` 格式使用。

### 提交和 URL 信息

| 变量 | 描述 |
|---|---|
| `{{ repo_owner }}` | 仓库所有者 |
| `{{ repo_name }}` | 仓库名称 |
| `{{ repo_url }}` | 仓库完整 URL |
| `{{ revision }}` | 提交的完整 SHA |
| `{{ sender }}` | 提交发送者的用户名或账号 ID |
| `{{ source_branch }}` | 事件来源的分支名称 |
| `{{ target_branch }}` | 事件目标分支名称。push 事件同 `source_branch` |
| `{{ pull_request_number }}` | PR 或 MR 的编号，仅适用于 `pull_request` 事件类型 |
| `{{ git_auth_secret }}` | Pipelines as Code 自动生成的 Secret 名称，用于检出私有仓库 |
| `{{ git_tag }}` | Git 标签名称 |

> **重要**：动态变量不能在 Pipeline 或 Task 参数的 `default:` 字段中使用，只能在 `value:` 字段中使用。

### 临时 GitHub App Token

Pipelines as Code 为 GitHub App 生成临时安装 token，用于访问 GitHub API。此 token 存储在 Secret 的 `git-provider-token` key 中。

**使用示例** - 在 PR 上添加评论：

```yaml
apiVersion: tekton.dev/v1
kind: PipelineRun
metadata:
  name: pipeline-with-comment
  annotations:
    pipelinesascode.tekton.dev/task: "github-add-comment"
spec:
  pipelineSpec:
    tasks:
      - name: add-sample-comment
        taskRef:
          name: github-add-comment
        params:
          - name: REQUEST_URL
            value: "{{ repo_url }}/pull/{{ pull_request_number }}"
          - name: COMMENT_OR_FILE
            value: "Pipelines as Code IS GREAT!"
          - name: GITHUB_TOKEN_SECRET_NAME
            value: "{{ git_auth_secret }}"
          - name: GITHUB_TOKEN_SECRET_KEY
            value: "git-provider-token"
```

> GitHub App 生成的安装 token 有效期通常为 1 小时，默认作用域限定为发起事件的仓库；排队等待较久时 Pipelines as Code 会在运行前检查并刷新即将过期的 token。

## 解析器注解

Pipelines as Code 解析器注解用于引用 `Task` 和 `Pipeline` CR 定义。解析器从注解中指定的位置获取定义，并自动将其包含到生成的 `PipelineRun` CR 中。

> **注意**：KDO 的构建 Task 由平台预置在 `kubedo` 命名空间（如 `git-clone`、`buildah`、`maven`、`gitops-writeback`），在 PipelineRun 中推荐用 `taskRef` 的 `resolver: cluster`（参数 `kind: task`、`namespace: kubedo`、`name: <Task 名>`）引用，不依赖公网 Tekton Hub / Artifact Hub。`pipelinesascode.tekton.dev/task` 注解也可用，但无版本/URL 的任务名会从 Hub 获取；引用平台预置 Task 时应给出完整集群内引用或使用 cluster resolver。

### 远程任务注解

**引用 Tekton Hub 中的单个任务**：

```yaml
pipelinesascode.tekton.dev/task: "git-clone"
```

**引用多个任务**（数组格式）：

```yaml
pipelinesascode.tekton.dev/task: "[git-clone, golang-test, tkn]"
```

**引用多个任务**（使用编号后缀）：

```yaml
pipelinesascode.tekton.dev/task: "git-clone"
pipelinesascode.tekton.dev/task-1: "golang-test"
pipelinesascode.tekton.dev/task-2: "tkn"
```

**指定任务版本**：

```yaml
pipelinesascode.tekton.dev/task: "[git-clone:0.1]"
```

**通过 URL 引用远程任务**：

```yaml
pipelinesascode.tekton.dev/task: "https://remote.url/task.yaml"
```

特殊行为说明：
- 如果使用 GitHub 且远程任务 URL 与 Repository CR 使用相同主机，Pipelines as Code 会使用 GitHub token 通过 GitHub API 获取 URL
- 例如仓库 URL 为 `https://github.com/<organization>/<repository>`，远程 HTTP URL 引用 GitHub blob，Pipelines as Code 会使用 GitHub App token 从该私有仓库获取任务定义文件
- 使用 GitHub Webhook 方式时，可以获取 token 允许的任何组织下的公开或私有仓库

**引用仓库内文件**：

```yaml
pipelinesascode.tekton.dev/task: "<share/tasks/git-clone.yaml>"
```

### 远程流水线注解

```yaml
pipelinesascode.tekton.dev/pipeline: "https://git.provider/raw/pipeline.yaml"
```

> 每个 PipelineRun 只能引用一个远程流水线。

**覆盖远程流水线中的任务**：

通过添加与远程流水线中任务同名的任务注解来覆盖：

```yaml
apiVersion: tekton.dev/v1
kind: PipelineRun
metadata:
  annotations:
    pipelinesascode.tekton.dev/pipeline: "https://git.provider/raw/pipeline.yaml"
    pipelinesascode.tekton.dev/task: "./my-git-clone-task.yaml"
```

假设远程流水线包含一个名为 `git-clone` 的任务，而 `my-git-clone-task.yaml` 中定义的任务也名为 `git-clone`，则 PipelineRun 执行远程流水线，但将其中名为 `git-clone` 的任务替换为自定义定义。

## 事件匹配注解

Pipelines as Code 支持通过注解将不同的 Git 提供商事件匹配到每个 PipelineRun。如果多个 PipelineRun 匹配同一事件，Pipelines as Code 并行运行它们，并在每个 PipelineRun 完成后立即将结果发布到 Git 提供商。

### 匹配 Pull Request 事件

```yaml
apiVersion: tekton.dev/v1
kind: PipelineRun
metadata:
  name: pipeline-pr-main
  annotations:
    pipelinesascode.tekton.dev/on-target-branch: "[main]"
    pipelinesascode.tekton.dev/on-event: "[pull_request]"
```

**分支匹配规则**：

- 逗号分隔多个分支：`"[main, release-nightly]"`
- 完整引用：`"refs/heads/main"`
- 通配符匹配：`"refs/heads/*"`
- 标签匹配：`"refs/tags/1.*"`

### 匹配 Push 事件

```yaml
apiVersion: tekton.dev/v1
kind: PipelineRun
metadata:
  name: pipeline-push-on-main
  annotations:
    pipelinesascode.tekton.dev/on-target-branch: "[refs/heads/main]"
    pipelinesascode.tekton.dev/on-event: "[push]"
```

分支匹配规则同 Pull Request。

### 匹配评论事件（技术预览）

```yaml
apiVersion: tekton.dev/v1
kind: PipelineRun
metadata:
  name: pipeline-comment
  annotations:
    pipelinesascode.tekton.dev/on-comment: "^/merge-pr"
```

**评论作者要求**（必须满足以下之一）：
1. 仓库所有者或协作者
2. 组织公开或私有成员
3. 对仓库分支有 push 权限的用户
4. `OWNERS` 文件中 `approvers` 或 `reviewers` 部分列出的用户

**关于 OWNERS 文件**：
- Pipelines as Code 支持 Kubernetes 风格的 `OWNERS` 和 `OWNERS_ALIASES` 文件规范
- `OWNERS` 文件应放在仓库根目录
- 如果 `OWNERS` 文件包含 `filters` 部分，Pipelines as Code 仅匹配 `.*` filter 下的审批者和审查者

### CEL 高级事件匹配

Pipelines as Code 支持使用 Common Expression Language（CEL）进行高级事件匹配。如果 PipelineRun 中有 `pipelinesascode.tekton.dev/on-cel-expression` 注解，Pipelines as Code 使用 CEL 表达式并**忽略** `on-target-branch` 注解。

> 如果 `on-cel-expression` 与 `on-event`、`on-target-branch`、`on-label`、`on-path-change` 或 `on-path-change-ignore` 同时存在，`on-cel-expression` 优先，其余被忽略。

**示例 1：匹配 PR 事件，目标 main 分支，来源 wip 分支**：

```yaml
pipelinesascode.tekton.dev/on-cel-expression: |
  event == "pull_request" && target_branch == "main" && source_branch == "wip"
```

**示例 2：路径变化匹配**：

```yaml
pipelinesascode.tekton.dev/on-cel-expression: |
  event == "pull_request" && "docs/*.md".pathChanged()
```

**示例 3：匹配标题包含 [DOWNSTREAM] 的 PR**：

```yaml
pipelinesascode.tekton.dev/on-cel-expression: |
  event == "pull_request" && event_title.startsWith("[DOWNSTREAM]")
```

**示例 4：排除 experimental 分支**：

```yaml
pipelinesascode.tekton.dev/on-cel-expression: |
  event == "pull_request" && target_branch != "experimental"
```

**CEL 表达式中可用的字段**：

| 字段 | 类型 | 描述 |
|---|---|---|
| `event` | string | `push` 或 `pull_request` |
| `target_branch` | string | 目标分支 |
| `source_branch` | string | PR 的源分支。push 事件同 `target_branch` |
| `event_title` | string | 事件标题。push 事件为提交标题，pull_request 事件为 PR/MR 标题。仅 GitHub、GitLab、Bitbucket Cloud 支持 |
| `.pathChanged()` | suffix function | 路径变化后缀函数。字符串后加此函数，可检查指定 glob 路径是否有变更。仅 GitHub 和 GitLab 支持 |
| `headers` | map | HTTP 请求头。例如 `headers['x-github-event']` |
| `body` | map | Webhook 负载体。例如 `body.pull_request.state` |

**使用 body 和 header 的完整示例**：

```yaml
pipelinesascode.tekton.dev/on-cel-expression: |
  body.pull_request.base.ref == "main" &&
  body.pull_request.user.login == "superuser" &&
  body.action == "synchronize"
```

**重要说明**：
- 使用 `header` 或 `body` 字段进行事件匹配时，可能无法通过 GitOps 评论（如 `/retest`）重新触发 PipelineRun
- 如需重新触发，可以关闭并重新打开 PR/MR，或强制推送新 SHA 提交

## 事件过滤注解

在 PipelineRun 上添加过滤注解，确保仅在所有匹配条件满足时才启动。

### 按路径变化匹配

```yaml
apiVersion: tekton.dev/v1
kind: PipelineRun
metadata:
  name: pipeline-pkg-or-cli
  annotations:
    pipelinesascode.tekton.dev/on-path-change: "[pkg/*, cli/**]"
```

- `*` — 目录中任意文件
- `**` — 目录及任意子目录中任意文件

### 排除路径变化

仅当 PR 的变更**不限于**指定路径时才触发：

```yaml
apiVersion: tekton.dev/v1
kind: PipelineRun
metadata:
  name: pipeline-docs-not-generated
  annotations:
    pipelinesascode.tekton.dev/on-path-change: "[docs/**]"
    pipelinesascode.tekton.dev/on-path-change-ignore: "[docs/generated/**]"
```

结合分支和目标事件的排除示例：

```yaml
apiVersion: tekton.dev/v1
kind: PipelineRun
metadata:
  name: pipeline-main-not-docs
  annotations:
    pipelinesascode.tekton.dev/on-target-branch: "[main]"
    pipelinesascode.tekton.dev/on-event: "[pull_request]"
    pipelinesascode.tekton.dev/on-path-change-ignore: "[docs/**]"
```

### 按 PR 标签匹配（技术预览）

```yaml
apiVersion: tekton.dev/v1
kind: PipelineRun
metadata:
  name: pipeline-bug-or-defect
  annotations:
    pipelinesascode.tekton.dev/on-label: "[bug, defect]"
```

> 目前仅支持 GitHub、Gitea 和 GitLab。当 PR 添加某个标签或更新带有标签的 PR 的提交时触发。

## 自动取消进行中的 PipelineRun

通过 `cancel-in-progress` 注解，当同一 PR 或分支的流水线被重新触发时，自动取消先前正在运行的副本：

```yaml
apiVersion: tekton.dev/v1
kind: PipelineRun
metadata:
  name: sample-pipeline
  annotations:
    pipelinesascode.tekton.dev/cancel-in-progress: "true"
```

**取消时机**：
1. Pipelines as Code 成功启动了同一 PR 或源分支的同一 PipelineRun 的新副本
2. 触发 PipelineRun 的 PR 被合并或关闭

**重要说明**：
- Pipelines as Code 在成功启动新副本**之后**才取消旧副本，不保证任何时候只有一个副本在运行
- 可通过全局设置 `enable-cancel-in-progress-on-pull-requests` 和 `enable-cancel-in-progress-on-push` 为所有 PipelineRun 启用此功能
