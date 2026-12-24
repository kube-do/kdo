---
title: "嵌入流水线"
description: "嵌入流水线使用 PipelineRun 模板，创建 Git 应用时自动生成，适合按应用维护构建与部署流程。"
sidebar_position: 3
doc_type: how-to
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

上级：[流水线](/docs/developer/delivery/pipelines/)

:::note

**嵌入流水线**和标准流水线不一样，它不是 [Pipeline](../#pipeline) 资源对象，而是一个 [PipelineRun](../#pipelinerun) 资源对象，通过模板把这个 PipelineRun 对象实例化，就可以实现流水线的运行。
主要用于 KDO 平台的[应用](/docs/developer/applications/git/)，创建应用时它会根据模板自动生成。

:::

```yaml
apiVersion: tekton.dev/v1
kind: PipelineRun
metadata:
  name: "{{repo_name}}-{{app_env}}-{{branch}}"
  namespace: "{{app_project}}-{{app_env}}"
  annotations:
    pipelinesascode.tekton.dev/on-event: "[push]"
    pipelinesascode.tekton.dev/on-target-branch: "[{{branch_name}}]"
    pipelinesascode.tekton.dev/max-keep-runs: '3'
spec:
  params:
    - name: repo_url
      value: "{{ repo_url }}"
    - name: revision
      value: "{{ revision }}"
    - name: repo_name
      value: "{{ repo_name }}"
    - name: namespace
      value: "{{ target_namespace }}"
    - name: image_tag
      value: "{{ image_tag }}"
  pipelineSpec:
    params:
      - name: repo_url
      - name: revision
      - name: repo_name
      - name: namespace
      - name: image_tag
    workspaces:
      - name: workspace
      - name: basic-auth
      - name: maven-repo
      - name: dockerconfig-ws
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
            value: $(params.repo_url)
          - name: revision
            value: $(params.revision)
        workspaces:
          - name: output
            workspace: workspace
          - name: basic-auth
            workspace: basic-auth
      - name: maven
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
        params:
          - name: MAVEN_IMAGE
            value: registry.cn-shenzhen.aliyuncs.com/kubedo/maven:3-openjdk-17
          - name: GOALS
            value:
              - dependency:go-offline
              - -DskipTests
              - clean
              - package
        workspaces:
          - name: source
            workspace: workspace
          - name: maven-settings
            workspace: maven-repo
          - name: maven-local-repo
            workspace: maven-repo
      - name: buildah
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
        params:
          - name: IMAGE
            value: registry.example.com/$(params.repo_name):$(params.image_tag)
          - name: DOCKERFILE
            value: docker/Dockerfile
        workspaces:
          - name: source
            workspace: workspace
          - name: dockerconfig
            workspace: dockerconfig-ws
      - name: deploy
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
        params:
          - name: script
            value: |
              kubectl set image deployment/$(params.repo_name) \
                $(params.repo_name)=registry.example.com/$(params.repo_name):$(params.image_tag) \
                -n $(params.namespace)
        workspaces:
          - name: manifest-dir
            workspace: workspace
          - name: kubeconfig-dir
            workspace: workspace
  workspaces:
    - name: workspace
      volumeClaimTemplate:
        spec:
          accessModes:
            - ReadWriteOnce
          resources:
            requests:
              storage: 1Gi
    - name: basic-auth
      secret:
        secretName: "{{ git_auth_secret }}"
    - name: maven-repo
      persistentVolumeClaim:
        claimName: repo-cache
    - name: dockerconfig-ws
      secret:
        secretName: registry
```

> 上面的 `namespace` 使用 `{project}-{env}` 形式的项目环境命名空间（示例为 `{{app_project}}-{{app_env}}`），实际运行时由平台按应用所属项目和目标环境填充。仓库内模板里的其他 `{{...}}` 占位符也由平台在初始化或保存时替换。

## 和标准流水线的区别

`嵌入流水线`和`标准流水线`的主要区别：标准流水线的 `参数(Params)` 和 `工作区(Workspaces)` 默认需要手动输入；嵌入流水线由平台根据应用信息自动生成参数、工作区和 `.tekton/` 中的 PipelineRun 模板，实现按应用的自动化交付。

## 编辑嵌入流水线

在应用详情的 **分支环境** 中选择对应分支和环境，展开该行后即可编辑嵌入流水线。

编辑页面提供 **表单视图** 和 **YAML 视图** 两种方式，可在两者之间切换。表单视图用于维护名称、任务、参数和工作区绑定，并在保存时校验；YAML 视图可直接编辑 PipelineRun 定义。保存后会更新仓库中对应的 `.tekton/` 流水线文件。

---
