---
title: "Che 工作区备份与恢复"
description: "云开发环境的备份由 DevWorkspace Operator 根据集群配置自动创建，工作区停止时生成备份镜像；支持在同一集群恢复和跨集群迁移。"
sidebar_position: 4
doc_type: explanation
audience: [developer]
owner: docs-dev
last_reviewed: 2026-12-22
status: stable
---

KDO 云开发环境（基于 Eclipse Che）的备份由 DevWorkspace Operator 根据集群配置自动创建，工作区停止时生成**备份镜像**。备份与恢复功能支持在同一集群恢复，也支持跨集群迁移。

## 备份机制

:::note

备份由 DevWorkspace Operator 根据集群配置自动创建，无需用户手工触发。工作区停止时自动生成备份镜像。

:::

### 查看备份

在工作区列表页切换到 **备份** 视图，可查看默认注册表中的全部备份：

| 列 | 说明 |
|------|------|
| **工作区名称** | 带「活跃」/「已删除」徽章（已删除工作区仅剩备份） |
| **备份时间** | 相对时间，悬浮显示完整日期 |
| **大小** | 以 B / KB / MB / GB 格式化显示 |
| **状态** | 成功 / 失败 / 进行中 / 从未 / 不可用 |
| **操作** | 「从备份创建」入口（无备份镜像时提示「暂无备份镜像」） |

工具栏提供搜索框与 **恢复** 按钮。无备份时显示空状态「默认注册表中没有备份」。

### 工作区备份信息

在 [工作区详情](/docs/developer/dev-environments/che/workspace-management/) 的 **备份** Tab 可查看单个工作区的备份状态、备份计划、上次备份时间与备份镜像地址。

## 备份与恢复流程

```mermaid
flowchart TD
    A[工作区运行并写入持久化数据] --> B[停止工作区]
    B --> C[DevWorkspace Operator 生成备份镜像]
    C --> D[推送镜像到默认注册表或外部注册表]
    D --> E[备份视图列出名称 / 时间 / 大小 / 状态]
    E --> F{选择恢复模式}
    F -->|默认注册表| G[下拉选择本集群备份]
    F -->|外部注册表| H[填写备份镜像 URL]
    G --> I[校验工作区名称与资源限制]
    H --> I
    I --> J[确认弹窗后创建 DevWorkspace<br/>初始为停止状态]
    J --> K[IDE 加载器启动新工作区]
    K --> L[新工作区关联备份并可继续开发]
```

备份是停止工作区时的副产物，恢复则是"用备份镜像新建一个工作区"而非原地还原；因此恢复时校验的是新工作区名称，跨集群迁移只需让目标集群能拉取同一个备份镜像。

## 从备份恢复

从备份恢复功能（路由 `/restore-from-backup`）可从备份镜像创建一个**全新的工作区**。

### 入口

- 工作区列表 → **备份** 视图 → 点击 **恢复**（或 **从备份恢复**）按钮
- 备份列表某行 → 点击 **从备份创建**

### 恢复模式

页面提供两种恢复模式（通过「恢复模式」手风琴切换）：

| 模式 | 说明 |
|------|------|
| **默认注册表** | 从当前集群默认注册表中的备份恢复工作区。仅当集群已配置备份 registry 时可用 |
| **外部注册表** | 从外部注册表的备份镜像恢复，支持跨集群迁移/恢复。镜像格式：`registry-host/namespace/workspace-name:tag` |

### 表单字段

| 字段 | 说明 |
|------|------|
| **选择备份** | 下拉选择要恢复的备份，显示工作区名称与 Active/Deleted 状态 |
| **备份镜像 URL** | 外部注册表模式下的备份镜像地址，自动校验格式（`registry-host/namespace/workspace-name:tag`） |
| **工作区名称** | 必填；恢复表单仅允许小写字母、数字和连字符（`-`），最长 63 字符且须以字母或数字开头和结尾；与现有工作区重名报错，与已有备份重名时显示黄色警告（新工作区将与该备份关联） |

### 附加选项

| 选项 | 说明 |
|------|------|
| **资源限制** | 可设置内存限制（GiB）与 CPU 限制（核数），默认使用平台默认值 |
| **编辑器选择器** | 选择恢复后工作区使用的编辑器（使用默认 / 选择编辑器 / 使用编辑器定义） |

### 确认与恢复

点击 **恢复工作区** 后弹出 **「确认从备份恢复」** 弹窗，列出将创建的工作区名称、恢复模式与备份镜像，确认后：

1. 系统基于备份镜像构建恢复用的 devfile（标记 `RESTORE_WORKSPACE=true` 与 `RESTORE_SOURCE_IMAGE=<镜像URL>`）
2. 创建 DevWorkspace 资源（初始为停止状态）
3. 成功后在新标签页打开 IDE 加载器，开始启动恢复的工作区

:::warning

从备份恢复会**创建一个新的工作区**（不同于原地还原），恢复过程中请勿删除原始备份，以免恢复失败。

:::

## 跨集群迁移

跨集群迁移前需要满足以下前提：

- **源集群已启用备份**：集群管理员在 `DevWorkspaceOperatorConfig/devworkspace-operator-config`（通常在 `devworkspace-controller` 命名空间）中启用 `workspace.backupCronJob.enable`，并配置 `registry.path`、计划任务 `schedule` 和带 `controller.devfile.io/watch-secret=true` 标签的镜像仓库认证 Secret（`registry.authSecret`）。可用以下命令确认：

  ```bash
  kubectl -n devworkspace-controller get devworkspaceoperatorconfig devworkspace-operator-config -o yaml
  ```

- **已生成备份镜像**：工作区至少成功停止过一次，备份镜像位于 `{registry.path}/{namespace}/{workspace}:latest`（当前版本仅支持 `:latest` 标签）。可在源集群工作区详情的 **备份** Tab 查看并复制镜像地址。
- **目标集群可访问镜像**：目标集群已配置备份功能，并且能够拉取该备份镜像；如果目标集群不能访问源集群的注册表，需要先把镜像复制到目标集群可访问的共享注册表（例如使用 `skopeo`，执行前需在本机安装并登录源/目标仓库）：

  ```bash
  skopeo copy docker://registry-source.example.com/backups/user-che/my-workspace:latest \
    docker://registry-target.example.com/backups/user-che/my-workspace:latest
  ```

迁移步骤：

1. 在源集群停止需要迁移的工作区，等待备份状态变为成功，复制备份镜像 URL。
2. 如果目标集群无法直接拉取源注册表中的镜像，使用上面的 `skopeo copy` 命令将镜像复制到目标集群可访问的注册表。
3. 在目标集群的 **从备份恢复** 页面展开 **外部注册表** 模式，输入备份镜像 URL（格式 `registry-host/namespace/workspace-name:tag`）；页面会从镜像地址末尾自动检测工作区名称，也可以手动修改。
4. 按需设置资源限制和编辑器，点击 **恢复工作区** 并确认，即可在目标集群创建一个关联该备份的新工作区。

:::note

跨集群恢复要求目标集群已启用备份功能，且能访问备份镜像所在仓库；目标集群下载备份镜像需要具备对应仓库的拉取凭据。

:::


## FAQ

#### Q: 备份视图中没有看到任何备份？

**原因：** 备份由 DevWorkspace Operator 按集群配置自动创建，通常在工作区停止时生成。

**解决方法：** 确认平台已配置备份 registry；停止工作区后等待备份生成，再刷新备份视图。

#### Q: 恢复时提示「备份镜像 URL 无效」？

**原因：** 镜像 URL 格式不正确。

**解决方法：** 使用标准格式：`registry-host/namespace/workspace-name:tag`（如 `registry.example.com/namespace/workspace:latest`）。

#### Q: 恢复的工作区与原始工作区重名？

**说明：** 与现有工作区重名会报错；与已有备份重名时新工作区将与该备份关联（黄色警告但可继续）。

**解决方法：** 使用新的工作区名称，或先删除/重命名同名工作区。
