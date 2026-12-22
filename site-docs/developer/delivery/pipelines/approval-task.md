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

ApprovalTask 在 PipelineRun 的执行流程中插入人工审批节点。流水线执行到审批节点时会阻塞，直到审批人批准、拒绝或超时。

```mermaid
flowchart LR
    A[PipelineRun 执行到审批节点] --> B[状态 pending]
    B --> C[审批人在审批列表处理]
    C -->|达到所需批准数| D[继续执行后续任务]
    C -->|任一审批人拒绝| E[流水线终止]
    C -->|超时| F[按配置终止或继续]
```

## 在流水线中使用

在流水线定义中加入审批任务，可配置审批人或审批组、所需批准数以及超时行为。审批任务一般位于需要人工确认的构建或部署步骤之前。

```yaml
apiVersion: openshift-pipelines.org/v1alpha1
kind: ApprovalTask
metadata:
  name: release-approval
spec:
  approvers:
    - name: release-owner
      type: User
      input: pending
  numberOfApprovalsRequired: 1
```

在流水线 YAML 中通过 `taskRef` 引用审批任务，并让后续任务通过 `runAfter` 依赖该审批节点。

## 控制台操作

控制台入口是 **应用管理 → 流水线 → 审批列表**。

| 功能 | 说明 |
|---|---|
| **审批列表** | 按状态筛选待处理、已批准、已拒绝或已超时的审批任务 |
| **批准/拒绝** | 在待处理审批的操作菜单中选择批准或拒绝，拒绝时可填写原因 |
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
- [流水线运行](/docs/developer/delivery/pipelines/standard-pipeline/)
- [Pipelines as Code](/docs/developer/delivery/pac/)
