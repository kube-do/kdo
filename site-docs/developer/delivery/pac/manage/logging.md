---
title: "配置 Pipelines as Code 日志"
description: "通过 pipelines-as-code 命名空间中的 pac-config-logging ConfigMap 配置控制器、watcher 和 webhook 日志级别。"
sidebar_position: 42
doc_type: reference
audience: [admin]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 配置日志级别

Pipelines as Code 的日志配置保存在 `pipelines-as-code` 命名空间的 `pac-config-logging` ConfigMap 中。查看当前配置：

```bash
kubectl get configmap pac-config-logging -n pipelines-as-code -o yaml
```

`data` 中包含以下日志级别键：

| 字段 | 组件 |
|---|---|
| `loglevel.pipelinesascode` | `pipelines-as-code-controller` |
| `loglevel.pipelines-as-code-webhook` | `pipelines-as-code-webhook` |
| `loglevel.pac-watcher` | `pipelines-as-code-watcher` |

`zap-logger-config` 是默认日志配置，支持 `debug`、`info`、`warn`、`error` 等级别。未单独设置某组件的 `loglevel.*` 时，该组件回退使用 `zap-logger-config` 中的 `level`。

### 修改单个组件级别

例如将 watcher 日志级别调整为 `debug`：

```bash
kubectl patch configmap pac-config-logging -n pipelines-as-code --type json \
  -p '[{"op":"replace","path":"/data/loglevel.pac-watcher","value":"debug"}]'
```

例如开启 controller 的调试日志：

```bash
kubectl patch configmap pac-config-logging -n pipelines-as-code --type json \
  -p '[{"op":"replace","path":"/data/loglevel.pipelinesascode","value":"debug"}]'
```

watcher 会自动读取新的日志级别；如果修改的是 Deployment 启动时读取的环境或 ConfigMap 引用，则需要重启对应 Deployment。

### 统一所有组件级别

删除各组件单独的 `loglevel.*` 键，让所有组件回退到 `zap-logger-config` 的 `level`：

```bash
kubectl patch configmap pac-config-logging -n pipelines-as-code --type json \
  -p '[{"op":"remove","path":"/data/loglevel.pac-watcher"},{"op":"remove","path":"/data/loglevel.pipelines-as-code-webhook"},{"op":"remove","path":"/data/loglevel.pipelinesascode"}]'
```

## 调试 Git 提供商 API 调用

需要排查 Git 提供商 API 权限或限流问题时，将 controller 日志级别设为 `debug`。Pipelines as Code 会在调试日志中记录 API 调用的耗时、URL 和剩余配额，并在 GitHub API 配额不足时输出警告。

## 按命名空间过滤日志

Pipelines as Code 日志包含命名空间信息，可以用 `grep` 过滤特定命名空间的日志：

```bash
kubectl logs -n pipelines-as-code deployment/pipelines-as-code-controller | grep mynamespace
```

如果需要同时查看所有副本的日志，可使用：

```bash
kubectl logs -n pipelines-as-code -l app.kubernetes.io/name=pipelines-as-code --all-containers=true | grep mynamespace
```

---
