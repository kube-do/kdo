---
title: "GitHub App 集成"
description: "集群管理员为 Pipelines as Code 配置 GitHub App，使用 CLI 或控制台创建 App 与 Secret。"
sidebar_position: 21
doc_type: how-to
audience: [admin]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 适用范围

本页面向 **集群管理员**。普通开发者只需要在 KDO 控制台创建 Git 应用或运行流水线，无需创建 GitHub App。安装 Pipelines as Code 后，集群管理员配置一个 GitHub App，供集群内仓库触发 PipelineRun。

## 使用命令行配置

先决条件：以集群管理员身份登录 KDO 集群，已安装 `tkn` CLI 和 `tkn pac` 插件，并且该命令运行环境有权访问 `pipelines-as-code` 命名空间。

```bash
tkn pac bootstrap github-app
```

GitHub Enterprise 可指定实例主机名（`--github-hostname`；旧参数 `--github-api-url` 已弃用）：

```bash
tkn pac bootstrap github-app --github-hostname ghe.example.com
```

创建完成后，请在 GitHub 的 GitHub Apps 设置中打开该 App，把 App **Install** 到需要触发流水线的仓库或组织，并核对 `pipelines-as-code` 命名空间中的 Secret。

## 在控制台配置

1. 使用具备集群管理员权限的账号登录 KDO 控制台，并切换到开发者视角；管理员视图本身不显示 Pipelines 菜单。
2. 进入 **应用管理 → 流水线**，点击页面右上角的 **设置 GitHub 应用程序**。
3. 按页面提示填写 App 名称并完成 GitHub 授权。
4. 完成后核对 `pipelines-as-code` 命名空间中的 GitHub App Secret，并在 GitHub 上安装该 App 到目标仓库。

## 手动创建 GitHub App

适用于需要自定义权限、或控制台未提供 App 创建入口的场景。

1. 确认已安装 Pipelines as Code，并获取控制器外部地址。

```bash
kubectl -n pipelines-as-code get ingress
```

如果集群使用其他入口类型，请从管理员控制台查看控制器地址；不要假设一定存在 OpenShift Route。

2. 在 GitHub 的 **Settings → Developer settings → GitHub Apps → New GitHub App** 创建 App：

| 字段 | 说明 |
|---|---|
| GitHub Application Name | 自定义名称，例如 `kdo-pipelines-ci` |
| Homepage URL | KDO 控制台地址 |
| Webhook URL | 控制器地址加 `/`，如 `https://<controller-host>/` |
| Webhook Secret | 用 `openssl rand -hex 20` 生成 |

3. Repository 权限至少包含：
   - Checks：Read & Write
   - Contents：Read & Write
   - Issues：Read & Write
   - Metadata：Read-only
   - Pull requests：Read & Write

   Organization 权限：Members：Read-only（使用组织仓库时）。

4. 订阅事件：Check run、Check suite、Commit comment、Issue comment、Pull request、Push。

5. 创建 App 后记录页面顶部的 **App ID**，在 **Private keys** 区域点击 **Generate Private key** 下载私钥文件。

6. 创建包含 App ID、私钥和 Webhook Secret 的 Secret（将示例值替换为实际内容）：

```bash
kubectl -n pipelines-as-code create secret generic pipelines-as-code-secret \
  --from-literal github-private-key="$(cat /path/to/private-key.pem)" \
  --from-literal github-application-id="<APP_ID>" \
  --from-literal webhook.secret="<WEBHOOK_SECRET>"
```

7. 在 GitHub 上点击 **Install App**，把该 GitHub App 安装到需要触发 PipelineRun 的仓库或组织；也可以随后使用 `tkn pac create repo` 创建仓库配置。

## 验证

```bash
kubectl get pods -n pipelines-as-code
kubectl get secret -n pipelines-as-code
```

向仓库推送提交或创建 Pull Request，确认 PipelineRun 被自动创建并回写状态。

## 安全建议

- GitHub App 私钥和 Webhook Secret 仅保存在集群 Secret 中，不要提交到仓库。
- 限制 Secret 的读取权限，并定期轮换 Webhook Secret 或私钥。
- 仅为需要的仓库授权，避免给 App 过宽的仓库范围。

## 相关文档

- [Git 仓库托管服务集成](/docs/developer/delivery/pac/git-integration/)
- [Pipelines as Code 安装与配置](/docs/developer/delivery/pac/install/)
- [常见问题排查](/docs/developer/delivery/pac/manage/troubleshooting/)
