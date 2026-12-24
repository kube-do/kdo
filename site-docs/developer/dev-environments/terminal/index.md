---
title: "命令行模式(AI Agent)"
description: "命令行终端 通过顶栏命令行工具打开 Kubernetes 命令行终端抽屉，本地终端 通过用户菜单复制登录命令在本地终端访问集群；两者均支持 AI Agent。"
sidebar_position: 1
doc_type: explanation
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

:::note

与其他容器云平台相比，KDO 平台在命令行功能上同时支持 `命令行终端`（集群内终端抽屉）和 `本地终端`（本地终端），为运维人员和开发人员提供浏览器内和本地两种操作方式。

:::

![Kubernetes 命令行终端抽屉](img/kubernetes-terminal.webp)

*图：顶栏“命令行工具”打开的 Kubernetes 命令行终端抽屉。*

## 两种终端的工作流程

```mermaid
flowchart TD
    A[顶栏 命令行工具] --> B[打开 Kubernetes 命令行终端抽屉]
    B --> C[在集群内创建终端工作负载<br/>kubernetes-terminal 或项目命名空间]
    C --> D[继承 KDO 账号 Token 与权限]
    D --> E[经集群内网络访问 API Server 与 Service]
    E --> F[浏览器内多标签终端<br/>上传下载与预装工具]
    C --> G[Hermes Agent 接入消息通道]
    A --> H[用户菜单 复制登录命令]
    H --> I[本地终端执行登录命令]
    I --> J[使用命令中的 Token 写入本地 kubeconfig]
    J --> K[经代理或直连 API Server]
    K --> L[本地 kubectl 或 IDE 访问集群]
```

KDO 顶栏 **命令行工具** 用于打开当前页面的 **Kubernetes 命令行终端** 抽屉；**本地终端** 则通过用户菜单 **复制登录命令** 在本地终端登录。两种模式的分界线在鉴权与网络位置：命令行终端 的终端工作负载运行在集群内，直接继承平台账号权限并从集群内部访问 API Server；本地终端 把登录凭据落到本地 kubeconfig，请求从开发者机器发往集群。

## 两种模式怎么选

| 维度 | 命令行终端 | 本地终端 |
|---|---|---|
| 运行位置 | 集群内终端工作负载 | 本地终端 |
| 是否需要安装工具 | 不需要，预装 kubectl、oc、helm、tkn 等 | 需要本地安装 `oc` 或下载 kubeconfig 后使用 `kubectl` |
| 鉴权方式 | 继承 KDO 账号 Token | 复制登录命令中的 Token 写入本地 kubeconfig |
| 适用场景 | 快速排障、集群内网络访问、临时操作 | 本地 IDE、长期运维、多集群管理 |
| 文件传输 | 浏览器上传/下载 | 使用本地文件系统 |

## 命令行终端模式

命令行终端 在集群内创建终端工作负载，直接继承平台账号权限，适合快速排障和临时操作。

- [进入 命令行终端 并了解预装工具、AI Agent、文件上传下载](/docs/developer/dev-environments/terminal/cloudshell/)

## 本地终端模式

本地终端 把登录凭据落到本地 kubeconfig，适合本地 IDE、多集群管理和长期运维。

- [配置 本地终端、下载 kubeconfig、设置代理与 IDE 集成](/docs/developer/dev-environments/terminal/localshell/)

## 常用操作示例

资源查看、资源管理、调试排查和 Helm 操作的常用命令已整理到 本地终端 页面。

- [查看常用操作示例](/docs/developer/dev-environments/terminal/localshell/#常用操作示例)

## FAQ / 故障排查

- [命令行终端 常见问题](/docs/developer/dev-environments/terminal/cloudshell/#faq)
- [本地终端 与网络常见问题](/docs/developer/dev-environments/terminal/localshell/#faq)
