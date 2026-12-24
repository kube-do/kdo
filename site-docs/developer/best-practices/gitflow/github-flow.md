---
title: "GitHub Flow"
description: "GitHub Flow 的轻量分支模型、Pull Request 流程与最佳实践。"
sidebar_position: 4
doc_type: explanation
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

上级：[分支策略与协作规范](/docs/developer/best-practices/gitflow/)

## GitHub Flow

GitHub Flow 是 GitHub 提出的轻量化分支模型，主要适用于需要持续集成和持续交付（CI/CD）的团队。它的主要原则是保持 `main` 分支（或 `master` 分支）始终可发布。

**GitHub Flow 的特点：**
- 只有一个长期分支，即 `main` 分支。
- 所有功能和修复都通过创建分支进行开发，并通过 `Pull Request` 进行代码审查和合并。
- 功能完成并通过测试后，直接合并回 `main` 分支并自动部署。
<div align=center>
<img src="imgs/github-flow.webp" alt="GitHub Flow 分支模型示意图" />
</div>

**示例代码：**

假设我们使用 GitHub Flow 开发一个新功能：

```shell
# 切换到 main 分支并确保最新
git checkout main
git pull origin main

# 创建一个新功能分支
git checkout -b feature/new-feature

# 开发新功能
# git add 和 git commit 提交代码

# 提交 Pull Request 进行代码审查

# 合并 Pull Request 后，删除本地分支
git checkout main
git pull origin main
git branch -d feature/new-feature
```

**优点：**
- 简单易用，适合小型团队和需要频繁发布的项目。
- 持续交付友好，每次合并都会触发自动部署。

**缺点：**
- 缺乏发布准备阶段，可能不适合复杂的项目。
- 适合 CI/CD 集成度高的项目，但对于大团队可能略显简单。

## GitHub Flow 的最佳实践

GitHub Flow 是一个轻量化的流程，适合频繁发布的小型团队。虽然流程简单，但也有一些关键的最佳实践可以帮助团队最大化利用这一策略。

### 1. 保持 `main` 分支的清洁
GitHub Flow 的核心是保持 `main` 分支始终可发布。因此，团队应确保 `main` 分支上的代码质量，并在每次合并前通过代码审查与自动化测试来确保稳定性。

```shell
# 在本地更新 main 分支
git checkout main
git pull origin main

# 确保代码可以发布
```

### 2. 小步快跑
GitHub Flow 倡导通过小步提交和频繁合并来保持项目的快速迭代。团队应避免大型功能一次性开发完成后再合并，而是应将功能拆分为多个小任务，分别开发并逐步合并。


```shell
# 开发小功能分支
git checkout -b feature/small-task

# 完成小功能并合并回 main
git checkout main
git merge feature/small-task
```

### 3. Pull Request 的高效使用
在 GitHub Flow 中，所有代码的变更都应通过 Pull Request 进行合并。Pull Request 不仅是代码审查的工具，也是团队沟通和协作的重要方式。


```shell
# 推送功能分支并创建 Pull Request 请求代码审查
git checkout -b feature/new-feature
git push origin feature/new-feature
# 在 GitHub 上提交 PR，等待审查和反馈
```

通过 Pull Request，团队可以保持代码库的高质量，同时确保每个成员都了解最新的代码变更。

### 4. 自动化部署
由于 GitHub Flow 通常用于持续集成和持续交付，自动化部署是一个关键环节。在 KDO 中，可以在仓库中放置 `.tekton/deploy-main.yaml`，使用 Pipelines as Code 注解在合并到 `main` 分支时自动运行部署流水线：

```yaml
# .tekton/deploy-main.yaml
apiVersion: tekton.dev/v1
kind: PipelineRun
metadata:
  name: deploy-main
  annotations:
    pipelinesascode.tekton.dev/on-event: "[push]"
    pipelinesascode.tekton.dev/on-target-branch: "[main]"
spec:
  workspaces:
    - name: source
      emptyDir: {}
  pipelineSpec:
    workspaces:
      - name: source
    tasks:
      - name: fetch-repository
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
          - name: deleteExisting
            value: "true"
        workspaces:
          - name: output
            workspace: source
      - name: deploy
        runAfter:
          - fetch-repository
        workspaces:
          - name: source
            workspace: source
        taskSpec:
          workspaces:
            - name: source
          steps:
            - name: deploy
              image: registry.example.com/team/kubectl:latest
              workingDir: $(workspaces.source.path)
              script: |
                #!/usr/bin/env sh
                set -eu
                kubectl apply -f kubernetes/deploy-prod.yaml
```

示例先通过 `git-clone` 拉取仓库，再在源码目录执行部署清单；`kubectl` 镜像需包含 `kubectl` 并具备目标集群的部署权限，实际使用时替换集群凭据或使用平台标准部署流水线。

合并到 `main` 时，Pipelines as Code 会读取 `.tekton/deploy-main.yaml` 并创建 PipelineRun，从而减少人工发布带来的风险。
