---
title: "安装与配置"
description: "介绍 KDO 中 Pipelines as Code 的安装形态、命名空间、控制器配置和命令行工具；本页面向集群管理员。"
sidebar_position: 1
doc_type: how-to
audience: [admin]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

本页介绍 KDO 中 Pipelines as Code 的安装形态、命名空间、控制器配置和命令行工具。本页面向集群管理员，普通开发者只需要在 KDO 控制台创建 Git 应用或运行流水线。

## 在 KDO 上安装 Pipelines as Code

KDO 安装器（`kdo-install`）按 `install/values/pipelines-as-code-release.yaml` 将 Pipelines as Code 控制器、watcher 和 webhook 直接安装到 `pipelines-as-code` 命名空间，随后应用 `install/manifests/tekton/pipelines-as-code/crb.yaml` 与 `kubedo-cm.yaml`。因此 KDO 环境中的 Pipelines as Code 配置由 `pipelines-as-code` ConfigMap 管理，而不是依赖 Tekton Operator 的 `TektonConfig` 来安装控制器。

- 查看安装状态：

  ```bash
  kubectl get pods -n pipelines-as-code
  ```

- 查看或修改控制器设置：

  ```bash
  kubectl -n pipelines-as-code get configmap pipelines-as-code -o yaml
  kubectl -n pipelines-as-code edit configmap pipelines-as-code
  ```

- 安装和升级应通过 `kdo-install install` / `kdo-install upgrade` 执行，不要单独删除 `pipelines-as-code` 命名空间或手工替换控制器 Deployment。

:::note

如果使用 OpenShift Pipelines Operator 管理 Tekton 组件，`TektonConfig` 的 API 版本为 `operator.tekton.dev/v1alpha1`，配置路径为 `spec.platforms.openshift.pipelinesAsCode`。这与 KDO 安装器直接部署 `pipelines-as-code` 清单是两种不同形态，请按当前集群实际安装方式选择，不要混用两套配置。

:::

## 安装 CLI（tkn pac）

`tkn pac` 是 Tekton CLI（`tkn`）的 Pipelines as Code 插件，也可以通过独立二进制使用。

- 二进制：从 Pipelines as Code releases 页面下载对应平台的 `tkn-pac`（支持 Linux x86_64/arm64、macOS x86_64/arm64、Windows x86_64/arm64）。
- Homebrew：`brew install --cask openshift-pipelines/pipelines-as-code/tektoncd-pac`。
- 容器：`podman run -e KUBECONFIG=/tmp/kube/config -v ${HOME}/.kube:/tmp/kube -it ghcr.io/tektoncd/pipelines-as-code/tkn-pac:stable tkn-pac help`。
- 也可通过 `go install github.com/tektoncd/pipelines-as-code/cmd/tkn-pac` 安装。

确认插件已安装：

```bash
tkn pac version
```

## 自定义 Pipelines as Code 配置

集群管理员通过 `pipelines-as-code` 命名空间中的 **`pipelines-as-code` ConfigMap** 配置控制器参数，常用字段如下：

| 参数 | 描述 | 默认值 |
|---|---|---|
| `application-name` | 应用名称。例如在 GitHub Checks 标签中显示的名称。 | `"Pipelines as Code CI"` |
| `secret-auto-create` | 启用后，Pipelines as Code 自动创建用于私有仓库克隆的 `pac-gitauth-*` Secret。 | `"true"` |
| `remote-tasks` | 启用后，允许从 PipelineRun 注解引用远程任务。 | `"true"` |
| `hub-url` | [Artifact Hub](https://artifacthub.io) 的基础 URL。 | `https://artifacthub.io` |
| `hub-catalog-name` | Tekton Hub 目录名称。 | `tekton` |
| `tekton-dashboard-url` | Tekton Dashboard 的 URL，用于生成 PipelineRun 链接。 | 空 |
| `bitbucket-cloud-check-source-ip` | 启用后，通过查询公共 Bitbucket 的 IP 范围来保护服务请求。修改可能有安全风险。 | `"true"` |
| `bitbucket-cloud-additional-source-ip` | 额外的 IP 范围或网络，逗号分隔。 | 空 |
| `max-keep-run-upper-limit` | PipelineRun 的 `max-keep-run` 值上限。 | `"10"` |
| `default-max-keep-runs` | `max-keep-run` 的默认值。如果设置，将应用于所有未设置 `max-keep-run` 注解的 PipelineRun。 | `"3"` |
| `auto-configure-new-github-repo` | 自动配置新的 GitHub 仓库。Pipelines as Code 会设置命名空间并为仓库创建 CR。仅 GitHub App 支持。 | `"false"` |
| `auto-configure-repo-namespace-template` | 用于自动生成命名空间的模板（启用 `auto-configure-new-github-repo` 时）。 | 空 |
| `auto-configure-repo-repository-template` | 用于自动生成 Repository CR 名称的模板（启用 `auto-configure-new-github-repo` 时）。 | 空 |
| `error-log-snippet` | 启用/禁用流水线失败任务的日志片段。禁用可防止数据泄露。GitHub Check 限制约 65,000 字符。 | `"true"` |
| `error-log-snippet-number-of-lines` | 错误日志片段显示的行数。 | `"3"` |
| `error-detection-from-container-logs` | 启用/禁用检查容器日志中的错误消息并将其作为 PR 注解暴露。仅适用于 GitHub App。 | `"true"` |
| `error-detection-max-number-of-lines` | 检查容器日志以搜索错误消息的最大行数。设为 `-1` 可检查不限行数。 | `"50"` |
| `secret-github-app-token-scoped` | 为 `true` 时，GitHub token 仅限定到包含流水线定义的仓库。为 `false` 时，可通过全局和 Repository CR 设置扩展 token 范围到额外仓库。 | `"true"` |
| `secret-github-app-scope-extra-repos` | 扩展生成的 GitHub token 访问范围的额外仓库列表。 | 空 |
| `enable-cancel-in-progress-on-pull-requests` | 用户在 PR 上推送新提交时取消进行中的 PipelineRun。Pipelines as Code 在新运行启动后才取消旧运行。单个运行上的 `cancel-in-progress` 注解覆盖此设置。 | `"false"` |
| `enable-cancel-in-progress-on-push` | 用户推送新提交时取消进行中的 PipelineRun。 | `"false"` |

### 配置示例

```bash
kubectl -n pipelines-as-code patch configmap pipelines-as-code --type merge -p '{
  "data": {
    "application-name": "My CI System",
    "secret-auto-create": "true",
    "remote-tasks": "true",
    "max-keep-run-upper-limit": "50",
    "default-max-keep-runs": "10",
    "error-log-snippet-number-of-lines": "5",
    "enable-cancel-in-progress-on-pull-requests": "true",
    "enable-cancel-in-progress-on-push": "false"
  }
}'
```

修改后观察控制器日志确认配置已加载；必要时重启控制器：

```bash
kubectl -n pipelines-as-code rollout restart deploy/pipelines-as-code-controller
```

## 配置额外的 Pipelines as Code 控制器以支持多个 GitHub App

默认情况下，Pipelines as Code 只能与一个 GitHub App 交互。如果需要使用多个 GitHub App（例如不同的 GitHub 账号，或 GitHub Enterprise + GitHub SaaS），必须为每个额外的 GitHub App 配置额外的 Pipelines as Code 控制器。

### 配置方式

KDO 安装器使用的控制器清单以 Deployment、Service 和 `pipelines-as-code` ConfigMap 为基础。额外控制器需要按相同清单复制一份 Deployment/Service（使用不同的控制器名称和 Secret），并在 `pipelines-as-code` ConfigMap 上为额外控制器配置独立设置；如果使用 OpenShift Pipelines Operator，则可在 `TektonConfig`（`apiVersion: operator.tekton.dev/v1alpha1`）的 `spec.platforms.openshift.pipelinesAsCode.additionalPACControllers` 中添加：

```yaml
apiVersion: operator.tekton.dev/v1alpha1
kind: TektonConfig
metadata:
  name: config
spec:
  platforms:
    openshift:
      pipelinesAsCode:
        additionalPACControllers:
          pac_controller_2:
            enable: true
            secretName: pac_secret_2
            settings:
              application-name: "Pipelines as Code CI - Enterprise"
              # 可以为主控制器和额外控制器设置不同的配置
```

**参数说明**：

| 参数 | 描述 |
|---|---|
| `pac_controller_2` | 控制器名称。必须唯一且不超过 25 个字符。 |
| `enable` | 可选参数，设为 `true` 启用，`false` 禁用，默认 `true`。 |
| `secretName` | 必须为此 GitHub App 创建的 Secret 名称。 |
| `settings` | 可选，当设置与主控制器不同时在此配置。 |

**注意**：

- `tkn pac bootstrap github-app` 命令仅适用于主控制器。额外控制器的 GitHub App 必须使用手动方式创建。
- 要为额外控制器配置 GitHub App，在 GitHub 中创建 App 时，使用对应的控制器路由 URL（替换 `pipelines-as-code-controller` 为控制器名称）。
- KDO 直接安装形态下，额外控制器需要独立的 Deployment/Service 和设置 ConfigMap，并确保其 ServiceAccount 已加入流水线准入白名单。

## 其他资源

- [安装 Tekton Pipelines](https://tekton.dev/docs/installation/)
- [安装 tkn CLI](https://tekton.dev/docs/cli/)
- [Tekton Pipelines 发布说明](https://github.com/tektoncd/pipeline/releases)
