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

先决条件：以集群管理员身份登录 KDO 集群，已安装 `tkn` CLI 和 `tkn pac` 插件。

```bash
tkn pac bootstrap github-app
```

GitHub Enterprise 可指定 API 地址：

```bash
tkn pac bootstrap github-app --github-api-url https://github.com/enterprises/example-enterprise
```

验证 GitHub 账号或组织的 GitHub Apps 设置中已出现新 App。

## 在管理员控制台配置

1. 使用具备集群管理员权限的账号进入管理员视图。
2. 在 Pipelines 相关页面点击 **设置 GitHub 应用程序**。
3. 按页面提示填写 App 名称并完成 GitHub 授权。
4. 完成后核对 `pipelines-as-code` 命名空间中的 GitHub App Secret。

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

4. 订阅事件：Check run、Check suite、Commit comment、Issue comment、Pull request。

5. 创建 App 后生成私钥，并创建 Secret 保存 App ID、私钥和 Webhook Secret；按 Pipelines as Code 的配置约定放到 `pipelines-as-code` 命名空间，或通过 `tkn pac create repo` 创建仓库配置。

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
