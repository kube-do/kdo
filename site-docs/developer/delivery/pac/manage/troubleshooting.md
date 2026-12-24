---
title: "Pipelines as Code 常见问题排查"
description: "排查 PipelineRun 未触发、控制器日志、事件注解和 GitHub Token 作用域问题；查看控制器日志与 Secret 需要管理员权限。"
sidebar_position: 43
doc_type: reference
audience: [admin, developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## PipelineRun 未触发

如果 Pipelines as Code 未触发 PipelineRun，请检查以下内容：

1. ✅ Webhook 是否正确配置到 Git 仓库
2. ✅ Secret 是否正确创建在集群中
3. ✅ Repository CR 是否存在且配置正确
4. ✅ PipelineRun 定义文件是否在 `.tekton` 目录中
5. ✅ 文件扩展名是否为 `.yaml` 或 `.yml`
6. ✅ 事件注解是否匹配 Git 事件类型：`on-event`（`pull_request` / `push`）、`on-comment`（评论正则）、`on-cel-expression`（CEL 表达式）
7. ✅ 目标分支注解 `on-target-branch` 是否与实际目标分支匹配，路径过滤注解 `on-path-change` / `on-path-change-ignore` 是否允许本次变更文件
8. ✅ 对应的 Repository CR 是否位于目标 PipelineRun 命名空间，且不是误建在控制器命名空间 `pipelines-as-code`

## 查看 Pipelines as Code 控制器日志

查看 `pipelines-as-code` 命名空间的 Pod、日志和 Secret 需要集群管理员或具备对应命名空间只读权限的用户；普通开发者请把检查结果转交管理员，或在控制台查看 Repository/流水线运行状态。

```bash
# 查找控制器 pod
kubectl get pods -n pipelines-as-code

# 查看日志（将 <pod-id> 替换为实际 Pod 名称）
kubectl logs -n pipelines-as-code pipelines-as-code-controller-<pod-id>
```

## GitHub Token 作用域故障

如果 GitHub token 无法访问额外仓库，请由管理员检查：
- `pipelines-as-code` ConfigMap 中的 `secret-github-app-token-scoped` 是否已设为 `false`；或 `secret-github-app-scope-extra-repos` 是否包含目标仓库
- 额外仓库名称格式是否正确（`owner/repo`）
- 使用 Repository CR 的全局/额外仓库配置时，Repository CR 与凭证所在命名空间是否符合继承规则（`git_provider.secret` 只能引用 Repository CR 同命名空间中的 Secret）

错误示例：
```
failed to scope GitHub token as repo owner1/project1 does not exist in namespace test-repo
```
