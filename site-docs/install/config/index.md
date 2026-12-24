---
title: "平台配置"
description: "KDO Console 与 KDC 共享平台配置的配置项、保存、校验、应用和重启生效方式。"
sidebar_position: 3
doc_type: explanation
audience: [admin]
owner: docs-admin
last_reviewed: 2026-12-22
status: stable
---


## 概述

KDO 不再使用旧版的 `bridge` 配置注入方式。Console 与 KDC 使用同一份**平台配置**，管理员可以在控制台 **管理 → 平台配置**（`/platform-config`）中查看和维护。平台配置保存到集群中的配置对象，覆盖身份认证、镜像仓库、监控与证书、界面定制、扩展与代理以及高级 YAML 等内容。

平台配置由 Console 和 KDC 共同读取，因此保存配置不等于所有组件立即使用新值：有的修改需要重启 Console，有的需要同时重启 KDC，具体取决于所改字段。

## 配置入口

1. 使用管理员账号登录 KDO 控制台。
2. 打开左侧 **管理 → 平台配置**。
3. 在顶部状态卡片查看当前配置是否已同步、已应用版本、Console 就绪状态和最近应用时间。
4. 在 **基本设置、身份认证、镜像仓库、监控与证书、界面定制、扩展与代理、高级 YAML** 页签中修改配置。
5. 点击 **校验** 查看错误、警告和提示，必要时点击 **查看差异** 确认变更内容。
6. 点击 **仅保存** 暂存配置，或点击 **应用并重启 Console** 使配置生效；修改了身份认证、镜像仓库等 KDC 缓存字段时，按页面提示点击 **重启 KDC**。

## 配置页签与主要字段

| 页签 | 主要内容 | 生效说明 |
|---|---|---|
| 基本设置 | Console 对外访问地址、额外 Console 访问地址、Console 子路径、集群信息、Serving 相关参数 | 修改对外访问地址等字段后通常需要重启 Console |
| 身份认证 | Console 登录方式、OIDC Issuer URL、Client ID、Client Secret、CA 文件、登出跳转地址等 | Console 与 KDC 共享身份配置；修改后通常需要重启 Console，身份 Provider 相关配置需要重启 KDC |
| 镜像仓库 | Harbor 地址、管理员账号密码、旧镜像清理策略、清理周期和触发频率等 | KDC 读取 Harbor 客户端配置，修改连接或凭据后需重启 KDC |
| 监控与证书 | Grafana/Prometheus 公共地址、主集群默认 Thanos/Alertmanager 地址、证书指标采集配置等 | 影响 Console 入口或 KDC 指标采集，按字段提示应用或重启 |
| 界面定制 | 品牌、文档地址、产品名、自定义 Logo、QuickStart 或 Add 页面隐藏项、项目访问可选 ClusterRole 等 | 主要影响 Console 界面和项目访问配置 |
| 扩展与代理 | Console 插件、插件顺序、i18n namespace、CSP、遥测、Statuspage、Helm Chart 仓库和 CA 等 | 通过控制台扩展点生效；启用或修改 CSP 等高风险配置后需重启 Console |
| 高级 YAML | 直接编辑完整平台配置；代理和 CSP 等复杂字段可在高级 YAML 中维护 | 保存前执行校验，应用前查看差异和生效范围 |

## 凭据与安全

- 平台配置中涉及 OIDC Client Secret、Harbor 管理员密码等敏感字段，优先使用已挂载到 Pod 的 Secret 文件或支持文件引用的字段（如 `clientSecretFile`），避免在表单或 YAML 中直接保存明文。
- 如果确实需要在配置对象中保存敏感值，应限制该配置对象的读取权限，纳入集群备份和变更审计，不要复制到 Git、工单或聊天记录。
- OIDC/Casdoor CA 文件需要是 Console 和 KDC Pod 内都可读取的路径；不配置 CA 文件时使用系统根证书验证 TLS，不能依赖跳过证书校验解决连接问题。
- 修改配置前保存当前版本或记录差异；修改身份认证配置后确认管理员仍能通过正确账号登录，避免将所有身份源同时改错导致无法登录。

## 应用、重启与状态

平台配置页面的操作和状态语义如下：

| 操作或状态 | 说明 |
|---|---|
| **校验** | 检查必填字段、格式、引用路径和安全风险；结果显示错误、警告和提示数量，可展开逐项查看 |
| **查看差异** | 对比当前编辑内容与已应用配置，避免误改 |
| **仅保存** | 保存配置但不立即触发 Console/KDC 重启，可在确认后另行应用 |
| **应用并重启 Console** | 保存并应用配置，重启 Console 工作负载使其加载新配置 |
| **重启 Console / 重启 KDC** | 单独滚动重启对应组件，用于应用已保存但未生效的配置 |
| **平台状态** | 显示配置是否同步、期望与已应用版本摘要、Console 就绪副本和最近应用时间；状态“已同步”不等于不存在需要关注的校验问题，仍应检查校验结果 |

> 如果页面显示配置已同步，但仍存在错误或警告，请先查看问题详情并确认影响范围。常见问题包括共享 Secret 未配置、CA 文件未配置以及镜像保留策略未显式设置等。

## 命令行检查与诊断

安装器提供了与平台配置、组件健康相关的常用命令：

```bash
kdo-install status -config kdo-install.yaml
kdo-install doctor -config kdo-install.yaml
```

如果检测到组件或配置异常，可先执行 `kdo-install doctor` 获取诊断建议，再按建议修复或使用 `kdo-install repair`。在控制台页面修改配置后，应通过 `kubectl get pod -A` 和 `kdo-install status` 确认 Console 与 KDC 已就绪，并在需要时查看对应组件日志。

## 旧版配置方式说明

旧文档中的 `config.yaml`、`bridge` 组件、`9000` 监听端口、固定 `NodePort 30080` 和 `BRIDGE_` 环境变量属于早期架构，不适用于当前 KDO 平台。当前请以控制台 **管理 → 平台配置**、平台共享配置对象和安装器输出的实际访问信息为准。

## 相关文档

- [安装 KDO 平台](/docs/install/kdo/)
- [安装 Keycloak（可选）](/docs/install/keycloak/)
- [架构概述](/docs/architecture/)
- [平台配置（管理员指南）](/docs/admin/platform-config/)
- [兼容性与版本要求](/docs/reference/compatibility/)
