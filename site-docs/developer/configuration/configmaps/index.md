---
title: "配置映射(ConfigMap)"
description: "在 KDO 控制台中创建、编辑和使用配置映射（ConfigMap），把非敏感配置注入工作负载。"
sidebar_position: 1
doc_type: how-to
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

## 介绍

**配置映射（ConfigMap）** 以键值对形式保存非敏感配置，可以作为环境变量、命令行参数或存储卷文件注入容器组。它让同一镜像可以复用不同环境的配置，而无需重新构建镜像。

![配置映射列表](imgs/configmaps.webp)

*图：配置 → 配置映射 列表与创建入口。*

## 使用流程

```mermaid
flowchart LR
    A[配置 → 配置映射] --> B[创建配置映射]
    B --> C[填写键值对或用 YAML 导入]
    C --> D[在工作负载中引用]
    D --> E[环境变量或存储卷挂载]
```

## 创建配置映射

### 通过控制台

1. 进入目标项目和环境对应的命名空间。
2. 打开左侧 **配置 → 配置映射**。
3. 点击 **创建配置映射**，填写名称。
4. 添加所需的键值对，或切换到 YAML 模式直接粘贴配置。
5. 点击创建保存。

### 通过 YAML

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: kdo-dev
data:
  LOG_LEVEL: info
  app.properties: |
    server.port=8080
    feature.enabled=true
```

## 查看与编辑

- 在 **配置 → 配置映射** 列表中点击名称进入详情页，可查看各个键的值。
- 编辑时可以修改已有键、增加新键或删除不再使用的键。
- 删除前先确认没有工作负载通过环境变量或存储卷引用该配置映射。

## 在工作负载中使用

### 注入环境变量

编辑工作负载的容器配置，在环境变量中增加来源为 ConfigMap 的条目，选择配置映射名称和具体键。

### 挂载为文件

在存储卷设置中选择 ConfigMap，指定挂载路径。容器内会在该路径看到以键名命名的文件。

```mermaid
flowchart LR
    CM[ConfigMap app-config] -->|LOG_LEVEL 键| ENV[环境变量 LOG_LEVEL]
    CM -->|app.properties 键| VOL[挂载文件 /config/app.properties]
```

## 更新与生效

| 注入方式 | 修改后的生效方式 |
|---|---|
| 环境变量 | 需要滚动重启工作负载，重新创建容器组 |
| 存储卷文件 | kubelet 定期同步更新，存在短暂延迟 |

## 常见问题

### Q: 修改 ConfigMap 后应用没有变化？

环境变量在容器启动时注入，修改后需要重启工作负载；卷挂载文件需要等待同步。

### Q: ConfigMap 可以存二进制文件吗？

`data` 用于 UTF-8 文本；如果必须保存二进制内容，可以使用 `binaryData` 字段。

### Q: ConfigMap 能跨命名空间使用吗？

不能，只能被同一命名空间的工作负载引用。

## 相关文档

- [配置](/docs/developer/configuration/)
- [保密字典](/docs/developer/configuration/secrets/)
- [无状态应用](/docs/developer/workloads/deployments/)
