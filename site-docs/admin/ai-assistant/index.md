---
title: "AI 助手管理员配置"
description: "管理员配置云原生AI助手的 olsconfig、LLM 提供商、API Key Secret 与 MCP 服务器。"
sidebar_position: 5
doc_type: reference
audience: [admin]
owner: docs-ops
last_reviewed: 2026-12-22
status: stable
---

## 概述

本页面向集群管理员，说明 **云原生AI助手** 的配置位置和关键字段。开发者使用说明请参阅 [云原生AI助手](/docs/developer/ai-assistant/)。

AI 助手配置位于 `kubedo-system` 命名空间的 `olsconfig` ConfigMap，键为 `olsconfig.yaml`，挂载到 Lightspeed 服务容器的 `/app-root/config/olsconfig.yaml`。

模型 API Key 保存在 `kubedo-system` 命名空间的 **`openai`** Secret 中，键名为 **`openai_api_key.txt`**。该 Secret 以文件形式挂载到容器内的 `/app-root/config/openai` 目录，因此实际文件路径为 `/app-root/config/openai/openai_api_key.txt`；`llm_providers[].credentials_path` 使用相对于服务工作目录 `/app-root` 的路径 `config/openai/openai_api_key.txt`。更换模型或提供商时，可以更新 Secret 中的同名键或新建 Secret 并在 Deployment 中调整卷引用。

## 配置文件示例

```yaml
kind: ConfigMap
apiVersion: v1
metadata:
  name: olsconfig
  namespace: kubedo-system
data:
  olsconfig.yaml: |
    llm_providers:
      - name: openai
        url: "https://api.deepseek.com"
        credentials_path: config/openai/openai_api_key.txt
        models:
          - name: deepseek-v4-flash
    ols_config:
      max_workers: 1
      default_provider: openai
      default_model: deepseek-v4-flash
      reference_content:
        product_docs_index_path: "./vector_db/ocp_product_docs/4.19"
        product_docs_index_id: ocp-product-docs-4_19
        embeddings_model_path: "./embeddings_model"
        indexes:
          - product_docs_index_path: "./vector_db/ocp_product_docs/4.19"
            product_docs_index_id: ocp-product-docs-4_19
      conversation_cache:
        type: memory
        memory:
          max_entries: 1000
      logging_config:
        app_log_level: info
        lib_log_level: info
      tls_config:
        tls_certificate_path: /app-root/certs/tls.crt
        tls_key_path: /app-root/certs/tls.key
      user_data_collection:
        feedback_disabled: true
        transcripts_disabled: true
    dev_config:
      enable_dev_ui: false
      disable_auth: false
    mcp_servers:
      - name: openshift
        transport: stdio
        stdio:
          command: "python3.11"
          args:
            - ./mcp_local/openshift.py
```

## llm_providers 配置

| 字段 | 类型 | 说明 |
|---|---|---|
| `name` | string | 提供商名称标识，用于 `default_provider` 引用 |
| `url` | string | LLM 服务的 API 端点地址，支持远程 API 或集群内代理 |
| `credentials_path` | string | API Key 文件的路径，相对于服务工作目录 `/app-root` |
| `models` | list | 可用模型列表 |
| `models[].name` | string | 模型名称，用于 `default_model` 引用 |

`url` 支持两种接入方式：远程 API（如 `https://api.deepseek.com`）；集群内代理（如 `http://litellm.default.svc:4000`）。

## ols_config 配置

| 字段 | 说明 |
|---|---|
| `max_workers` | 最大并发工作线程数 |
| `default_provider` | 默认 LLM 提供商，需与 `llm_providers[].name` 对应 |
| `default_model` | 默认模型，需与 `llm_providers[].models[].name` 对应 |
| `reference_content` | RAG 文档索引配置，包括索引路径、索引 ID 和 embedding 模型路径 |
| `reference_content.product_docs_index_path` / `product_docs_index_id` | 兼容旧版的单索引路径与索引 ID；新配置建议使用 `indexes` 列表 |
| `reference_content.embeddings_model_path` | 本地 embedding 模型路径，用于将用户问题向量化 |
| `reference_content.indexes` | 文档索引列表，每项包含 `product_docs_index_path` 和 `product_docs_index_id`；可同时加载多个版本的文档索引（例如 4.19） |
| `conversation_cache.type` | 缓存类型：`memory` 或 `postgres`；生产环境建议使用 `postgres` 持久化对话历史 |
| `conversation_cache.memory.max_entries` | 内存缓存最大条目数 |
| `logging_config.app_log_level` | 应用日志级别：`debug`、`info`、`warn`、`error` |
| `logging_config.lib_log_level` | 依赖库日志级别 |
| `tls_config.tls_certificate_path` | TLS 证书文件路径 |
| `tls_config.tls_key_path` | TLS 私钥文件路径 |
| `user_data_collection.feedback_disabled` | 是否禁用用户反馈收集 |
| `user_data_collection.transcripts_disabled` | 是否禁用对话记录收集 |

## dev_config 配置

| 字段 | 类型 | 说明 |
|---|---|---|
| `enable_dev_ui` | bool | 是否启用开发调试 UI，默认 `false` |
| `disable_auth` | bool | 是否禁用身份认证，默认 `false`；生产环境请勿启用 |

## mcp_servers 配置

MCP（Model Context Protocol）服务器让 AI 查询集群实时资源状态。

| 字段 | 类型 | 说明 |
|---|---|---|
| `name` | string | MCP 服务器名称 |
| `transport` | string | 通信方式，如 `stdio` |
| `stdio.command` | string | 启动 MCP 服务器的命令 |
| `stdio.args` | list | 传递给命令的参数列表 |

## 安全建议

- 将模型 API Key 保存在 `kubedo-system/openai` Secret 的 `openai_api_key.txt` 键中，不要写入 `olsconfig` ConfigMap 或聊天内容。
- 生产环境保持 `disable_auth: false`，禁止关闭认证。
- 仅授权可信管理员修改 `olsconfig` ConfigMap、Lightspeed Deployment 的卷挂载和模型凭据 Secret。
- 对用户对话数据、日志和反馈收集开关按组织合规要求配置。
- 核对 RAG 文档索引路径（`product_docs_index_path`）和索引 ID（`product_docs_index_id`）在容器内确实存在；索引缺失时服务仍可启动，但会失去对应文档的 RAG 增强能力。

## 相关文档

- [AI 助手开发者使用指南](/docs/developer/ai-assistant/)
- [平台配置](/docs/admin/platform-config/)
