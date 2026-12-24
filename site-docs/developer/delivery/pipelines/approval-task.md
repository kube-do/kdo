---
title: "审批任务 (ApprovalTask)"
description: "在流水线中增加人工审批任务，并通过应用管理 → 流水线 → 审批列表批准、拒绝或处理超时。"
sidebar_position: 4
doc_type: reference
audience: [developer, admin]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 工作原理

ApprovalTask 是 Manual Approval Gate 提供的 Custom Task。PipelineRun 执行到审批节点时会创建 ApprovalTask 并阻塞，直到审批人批准、拒绝或超时。

```mermaid
flowchart LR
    A[PipelineRun 执行到审批节点] --> B[ApprovalTask 处于 Pending]
    B --> C[审批人在审批列表处理]
    C -->|达到所需批准数| D[继续执行后续任务]
    C -->|任一审批人拒绝| E[流水线终止]
    C -->|超过 timeout| F[审批任务失败，流水线终止]
```

## 在 Pipeline 中使用

在 Pipeline 的 `tasks` 中通过 `taskRef` 引用 `ApprovalTask`（`apiVersion: openshift-pipelines.org/v1alpha1`，`kind: ApprovalTask`），并让后续任务通过 `runAfter` 依赖该审批节点。审批人通过 `approvers` 参数配置用户或组（组使用 `group:<组名>`），`numberOfApprovalsRequired` 指定所需批准数；等待上限使用 Tekton PipelineTask 的 `timeout` 字段设置，超时后审批任务失败、流水线不会继续。

```yaml
apiVersion: tekton.dev/v1
kind: Pipeline
metadata:
  name: deploy-with-approval
spec:
  tasks:
    - name: approval-task
      timeout: "1h"
      taskRef:
        apiVersion: openshift-pipelines.org/v1alpha1
        kind: ApprovalTask
      params:
        - name: approvers
          value:
            - admin
            - group:dev
        - name: numberOfApprovalsRequired
          value: "1"
    - name: deploy
      runAfter:
        - approval-task
      taskSpec:
        steps:
          - name: apply
            image: registry.example.com/kubectl:latest
            script: |
              #!/usr/bin/env sh
              set -eu
              kubectl apply -f kubernetes/deploy.yaml
```

> 审批节点运行期间，审批人可以在控制台的审批列表中批准或拒绝；拒绝时必须填写原因。达到所需批准数后，`runAfter` 的后续任务才会执行。

## 控制台操作

控制台入口是 **应用管理 → 流水线 → 审批列表**。

| 功能 | 说明 |
|---|---|
| **审批列表** | 按状态筛选待处理、已批准、已拒绝或已超时的审批任务 |
| **批准/拒绝** | 在待处理审批的操作菜单中选择批准或拒绝；拒绝时必须填写原因（批准时可选填） |
| **查看上下文** | 进入关联 PipelineRun 查看流水线执行状态、日志和审批节点 |
| **通知提醒** | 有待处理审批时，控制台按页面提示显示通知 |

## 查看审批任务（CLI）

```bash
# 列出所有审批任务
kubectl get approvaltasks -A

# 查看特定命名空间的审批任务
kubectl get approvaltasks -n <namespace>

# 查看审批详情
kubectl get approvaltask <name> -n <namespace> -o yaml
```

## 相关文档

- [流水线](/docs/developer/delivery/pipelines/)
- [标准流水线](/docs/developer/delivery/pipelines/standard-pipeline/)
- [Pipelines as Code](/docs/developer/delivery/pac/)
