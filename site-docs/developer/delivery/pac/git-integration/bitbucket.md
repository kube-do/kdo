---
title: "Bitbucket 集成"
description: "为 Pipelines as Code 配置 Bitbucket Cloud 或 Bitbucket Data Center。"
sidebar_position: 24
doc_type: how-to
audience: [admin]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## Bitbucket Cloud

**先决条件**：
- 集群上已安装 Pipelines as Code
- 已创建 Bitbucket Cloud API token（Bitbucket Cloud 已弃用 App Password；新接入请使用 scoped API token，并填写 Atlassian 账号邮箱）

  使用 scoped API token 时需要的 scopes：

  | scope | 说明 |
  |---|---|
  | `read:workspace:bitbucket` | 读取工作区信息 |
  | `read:pullrequest:bitbucket` | 读取拉取请求 |
  | `read:repository:bitbucket` | 读取仓库内容 |
  | `write:repository:bitbucket` | 回写状态和评论 |
  | `write:webhook:bitbucket` | 创建/管理 Webhook |

  也可以使用 Repository access token：授予 Repository Read/Write、Pull requests Read、Webhooks Write；但 Repository access token 无法列出工作区成员，需要把 PR 作者账号 ID 加入 `OWNERS` / `OWNERS_ALIASES`，或由有权限的成员评论 `/ok-to-test`。

### 自动配置（使用 CLI）

```bash
tkn pac create repo
```

**交互式输出示例**：

```
? Enter the Git repository url (default: https://bitbucket.org/workspace/repo):
? Please enter the namespace where the pipeline should run (default: repo-pipelines):
! Namespace repo-pipelines is not found
? Would you like me to create the namespace repo-pipelines? Yes
✓ Repository workspace-repo has been created in repo-pipelines namespace
✓ Setting up Bitbucket Webhook for Repository https://bitbucket.org/workspace/repo
? Please enter your Bitbucket Cloud Atlassian account email: <email@example.com>
ℹ ️You now need to create a Bitbucket Cloud API token, ...
? Please enter the Bitbucket Cloud API token: ************************************
👀 I have detected a controller url: https://pipelines-as-code-controller-pipelines-as-code.apps.example.com
? Do you want me to use it? Yes
✓ Webhook has been created on repository workspace/repo
🔑 Webhook Secret workspace-repo has been created in the repo-pipelines namespace.
🔑 Repository CR workspace-repo has been updated with webhook secret in the repo-pipelines namespace
ℹ Directory .tekton has been created.
✓ A basic template has been created in /home/Go/src/bitbucket/repo/.tekton/pipelinerun.yaml
```

### 手动配置

1. 获取控制器 URL：

```bash
echo https://$(kubectl get ingress -n pipelines-as-code pipelines-as-code-controller -o jsonpath='{.spec.host}')
```

2. 在 Bitbucket Cloud 仓库中配置 Webhook（**Repository settings → Webhooks → Add webhook**）：
   - **Title**：例如 `Pipelines as Code`
   - **URL**：Pipelines as Code 控制器公共 URL
   - **Secret**：如果禁用 IP 校验，填写与 Secret 中 `webhook.secret` 一致的值
   - **事件**：勾选 `Repository: Push`、`Repository: Updated`、`Repository: Commit comment created`、`Pull Request: Created`、`Pull Request: Updated`、`Pull Request: Merged`、`Pull Request: Declined`、`Pull Request: Comment created`、`Pull Request: Comment updated`
3. 创建 KDO Secret（同时保存访问令牌和可选的 Webhook 密钥）：

```bash
kubectl -n target-namespace create secret generic bitbucket-cloud-token \
  --from-literal provider.token="<BITBUCKET_API_TOKEN>" \
  --from-literal webhook.secret="<WEBHOOK_SECRET>"
```

4. 创建 Repository CR：

```yaml
apiVersion: "pipelinesascode.tekton.dev/v1alpha1"
kind: Repository
metadata:
  name: my-repo
  namespace: target-namespace
spec:
  url: "https://bitbucket.org/workspace/repo"
  git_provider:
    type: "bitbucket-cloud"
    user: "your_atlassian_account_email@example.com"
    secret:
      name: "bitbucket-cloud-token"
      key: "provider.token"
    webhook_secret:
      name: "bitbucket-cloud-token"
      key: "webhook.secret"
```

> `git_provider.user`：使用 API token 时填写 Atlassian 账号邮箱（用于 Basic Auth）；`OWNERS` 文件中只能通过 `ACCOUNT_ID` 引用用户。`git_provider.secret` 只能引用 Repository CR 同一命名空间中的 Secret。

### 安全说明

Bitbucket Cloud 默认通过 IP 校验（查询 <https://ip-ranges.atlassian.com/>）保护服务请求；启用 IP 校验时不会校验 Webhook 签名。也可以关闭 IP 校验并改用 Webhook Secret 的 HMAC 签名校验：

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: pipelines-as-code
  namespace: pipelines-as-code
data:
  bitbucket-cloud-check-source-ip: "false"
```

如需添加额外安全 IP 地址或网络：

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: pipelines-as-code
  namespace: pipelines-as-code
data:
  bitbucket-cloud-additional-source-ip: "192.168.1.0/24,10.0.0.0/16"
```

**验证**：

```bash
kubectl get repository -n <namespace>
```

输出示例：

```
NAME            URL                                              NAMESPACE    SUCCEEDED   REASON
workspace-repo  https://bitbucket.org/workspace/repo             repo-pipelines True      Succeeded
```

## Bitbucket Data Center

**先决条件**：
- 集群上已安装 Pipelines as Code
- 已生成 Bitbucket Data Center HTTP access token（个人、仓库或项目 HTTP access token），需具备 `PROJECT_ADMIN` **或** `REPOSITORY_ADMIN` 权限之一
- 如需要处理来自 fork 仓库的拉取请求，token 必须还能访问对应 fork 仓库
- 使用个人 HTTP token 时，关联用户必须是已授权（`LICENSED_USER`）的 Bitbucket 用户，否则无法解析组权限

**步骤**：

1. 获取控制器 URL：

```bash
echo https://$(kubectl get ingress -n pipelines-as-code pipelines-as-code-controller -o jsonpath='{.spec.host}')
```

2. 在 Bitbucket Data Center 仓库中配置 Webhook（**Repository settings → Webhooks → Add webhook**）：
   - **Title**：例如 `Pipelines as Code`
   - **URL**：Pipelines as Code 控制器公共 URL
   - **Secret**：运行 `openssl rand -hex 20` 生成
   - **事件**：勾选 `Repository: Push`、`Repository: Modified`、`Pull Request: Opened`、`Pull Request: Source branch updated`、`Pull Request: Comment added`

3. 创建 KDO Secret：

```bash
kubectl -n target-namespace create secret generic bitbucket-datacenter-webhook-config \
  --from-literal provider.token="<HTTP_ACCESS_TOKEN>" \
  --from-literal webhook.secret="<WEBHOOK_SECRET>"
```

4. 创建 Repository CR：

```yaml
apiVersion: "pipelinesascode.tekton.dev/v1alpha1"
kind: Repository
metadata:
  name: my-repo
  namespace: target-namespace
spec:
  url: "https://bitbucket.example.com/projects/PROJECT/repos/repo"
  git_provider:
    type: "bitbucket-datacenter"
    url: "https://bitbucket.example.com"
    user: "<BITBUCKET_USERNAME>"
    secret:
      name: "bitbucket-datacenter-webhook-config"
      key: "provider.token"
    webhook_secret:
      name: "bitbucket-datacenter-webhook-config"
      key: "webhook.secret"
```

> `git_provider.url`：填写 Bitbucket Data Center 实例的基础 URL（例如 `https://bitbucket.example.com`），不要包含 `/rest` 或 `/api/v1.0` 后缀。`git_provider.secret` 只能引用 Repository CR 同一命名空间中的 Secret。

> `tkn pac create repo` 和 `tkn pac bootstrap` 不支持 Bitbucket Data Center，请按上面的手动步骤配置。

**验证**：

```bash
kubectl get repository -n <namespace>
```

输出示例：

```
NAME     URL                                                   NAMESPACE          SUCCEEDED   REASON
my-repo  https://bitbucket.example.com/projects/PROJECT/repos/repo  target-namespace   True        Succeeded
```
