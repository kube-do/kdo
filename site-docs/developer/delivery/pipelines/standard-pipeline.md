---
title: "标准流水线"
description: "标准流水线是 Kubernetes Pipeline 对象，适合在流水线页面直接维护 Task 与 PipelineRun 模板。"
sidebar_position: 2
doc_type: how-to
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

上级：[流水线](/docs/developer/delivery/pipelines/)

## 完整示例

:::note

标准流水线就是一个 Kubernetes 的 [Pipeline 对象](../#pipeline)。KDO 平台预置的构建 Task（如 `git-clone`、`maven`、`buildah`、`kubernetes-actions`、`gitops-writeback`）位于 `kubedo` 命名空间，不是 `ClusterTask`，也不在业务命名空间中。因此下面的 Pipeline 通过 Tekton cluster resolver（`resolver: cluster`，`namespace: kubedo`）引用这些 Task；如果你在自己的命名空间创建 Task，也可以直接使用 `taskRef.name` 引用本地 Task。下面是一个包含拉取代码、Maven 构建、镜像构建和部署的完整示例：

:::

```yaml
apiVersion: tekton.dev/v1
kind: Pipeline
metadata:
  name: pipeline-git-clone-build-push-deploy
  namespace: project-dev
spec:
  description: |
    该流水线提供了典型的 CI/CD 流程，流程包括：
      - 获取 git 存储库作为源
      - 使用 buildah 通过 Dockerfile 构建 Docker 镜像
      - 将构建的 Docker 镜像推送到所需的存储库
      - 将其部署到 Kubernetes 集群
  params:
    - description: 要从中克隆的 git 存储库 URL
      name: repo-url
      type: string
    - description: 要克隆的 git 标签或分支
      name: tag-name
      type: string
    - description: '镜像完整地址及版本标签，例如 registry.example.com/kubedo/spring-boot-docker:v1.0.0。'
      name: image-full-path-with-tag
      type: string
    - description: 用于部署的清单文件相对于工作区根目录的路径
      name: deployment-manifest
      type: string
  tasks:
    - name: fetch-repository
      params:
        - name: url
          value: $(params.repo-url)
        - name: revision
          value: $(params.tag-name)
        - name: deleteExisting
          value: 'true'
      taskRef:
        resolver: cluster
        params:
          - name: kind
            value: task
          - name: namespace
            value: kubedo
          - name: name
            value: git-clone
      workspaces:
        - name: output
          workspace: workspace
    - name: maven
      params:
        - name: GOALS
          value:
            - '-B'
            - '-DskipTests'
            - clean
            - package
      runAfter:
        - fetch-repository
      taskRef:
        resolver: cluster
        params:
          - name: kind
            value: task
          - name: namespace
            value: kubedo
          - name: name
            value: maven
      workspaces:
        - name: maven-settings
          workspace: maven-settings
        - name: maven-local-repo
          workspace: maven-repo
        - name: source
          workspace: workspace
    - name: buildah
      params:
        - name: IMAGE
          value: $(params.image-full-path-with-tag)
        - name: DOCKERFILE
          value: Dockerfile
      runAfter:
        - maven
      taskRef:
        resolver: cluster
        params:
          - name: kind
            value: task
          - name: namespace
            value: kubedo
          - name: name
            value: buildah
      workspaces:
        - name: source
          workspace: workspace
    - name: deploy
      params:
        - name: script
          value: |
            kubectl apply -f "$(params.deployment-manifest)"
            echo "----------"
            kubectl get deployment
      runAfter:
        - buildah
      taskRef:
        resolver: cluster
        params:
          - name: kind
            value: task
          - name: namespace
            value: kubedo
          - name: name
            value: kubernetes-actions
      workspaces:
        - name: manifest-dir
          workspace: workspace
        - name: kubeconfig-dir
          workspace: empty-dir
  workspaces:
    - name: workspace
    - name: maven-repo
    - name: maven-settings
    - name: empty-dir
```

## PipelineRun 工作区与清单绑定示例

`kubernetes-actions` 的 `manifest-dir` 工作区会作为部署任务的当前目录。下面的 PipelineRun 把 `manifest-dir` 绑定到包含仓库源码的 `workspace`，因此 `deployment-manifest` 可以填写仓库内相对路径（例如 `kubernetes/deploy-dev.yaml`）；`maven-repo` 用于缓存 Maven 本地仓库（可改为 PVC 复用缓存），`maven-settings` 可以绑定 ConfigMap 或 PVC，`empty-dir` 使用 `emptyDir` 保存 kubeconfig 等临时文件。

```yaml
apiVersion: tekton.dev/v1
kind: PipelineRun
metadata:
  generateName: pipeline-git-clone-build-push-deploy-
  namespace: project-dev
spec:
  pipelineRef:
    name: pipeline-git-clone-build-push-deploy
  params:
    - name: repo-url
      value: https://git.example.com/team/app.git
    - name: tag-name
      value: main
    - name: image-full-path-with-tag
      value: registry.example.com/team/app:1.0.0
    - name: deployment-manifest
      value: kubernetes/deploy-dev.yaml
  workspaces:
    - name: workspace
      volumeClaimTemplate:
        spec:
          accessModes:
            - ReadWriteOnce
          resources:
            requests:
              storage: 1Gi
    - name: maven-repo
      emptyDir: {}
    - name: maven-settings
      emptyDir: {}
    - name: empty-dir
      emptyDir: {}
```

如果使用 GitOps 写回部署，可把 `deploy` 任务替换为 `gitops-writeback`，由平台在写回提交后创建部署运行；`kubedo` 中的预置 Task 随平台安装和升级流程维护，不要在业务仓库中复制或改名。

## 使用说明

- `namespace` 要替换为实际运行流水线的项目环境命名空间，通常为 `{project}-{env}`（例如 `project-dev`）；示例中的 `project-dev` 只是占位。
- `tasks` 按顺序执行：`git-clone` 拉取代码，`maven` 构建，`buildah` 构建并推送镜像，`kubernetes-actions` 应用部署清单。
- `workspaces` 需要在 PipelineRun 中绑定到实际 PVC、ConfigMap 或 `emptyDir`；`maven-repo` 用于本地仓库缓存，`maven-settings` 可用于注入私服配置，部署任务的 `manifest-dir` 要与包含部署清单的 workspace 绑定。
- 需要修改构建命令或部署方式时，复制此 Pipeline 后调整对应 Task，不要直接修改平台预置 Task。
