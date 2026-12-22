---
title: "Python 项目部署"
description: "在 KDO 中通过 Python 3.9/3.11/3.12/3.13 开发模板（django、fastapi、flask）创建和部署 Python 应用。"
sidebar_position: 3
doc_type: explanation
audience: [developer]
owner: docs-ops
last_reviewed: 2026-12-22
status: stable
---

## 概述

KDO 当前为 Python 提供 **3.9、3.11、3.12、3.13** 四个版本，以及 **`django`、`fastapi`、`flask`** 三个开发模板。模板名就是框架名，不再使用旧文档中的 `python-django` 等带语言前缀的写法。

选择模板后，平台会生成对应的示例项目、Dockerfile、部署清单和流水线，使用 Python 依赖安装和 Web 服务启动方式。

## 可选版本与模板

| 开发语言 | 可选版本 | 开发模板 | 说明 |
|---|---|---|---|
| Python | 3.9、3.11、3.12、3.13 | `django` | Django 项目 |
| Python | 3.9、3.11、3.12、3.13 | `fastapi` | FastAPI ASGI 服务 |
| Python | 3.9、3.11、3.12、3.13 | `flask` | Flask WSGI 服务 |

版本应按项目依赖兼容性选择。新建项目建议使用较新版本；已有项目如果依赖仅支持特定版本，请选择匹配版本。

## 创建与配置

1. 按 [创建并运行语言应用](/docs/developer/applications/languages/create-application/) 进入 **添加Git应用**。
2. 开发语言选择 **Python**，开发版本选择所需版本，开发模板选择 `django`、`fastapi` 或 `flask`。
3. 在 **更多应用信息 → 应用端口** 中填写监听端口，常见的开发/运行端口如下：
   - Flask 模板常见 `5000` 或 `8000`；
   - FastAPI 常见 `8000`；
   - Django 常见 `8000`。
   具体以应用实际启动命令和 `Dockerfile` 为准。
4. 创建应用并初始化后，在 **分支环境** 运行流水线，查看构建和部署是否成功。

仓库中应包含 `requirements.txt`（或项目实际使用的依赖声明文件）以及正确的启动入口。平台模板生成启动命令后，如果实际模块路径不同（例如 Django 的 `project.wsgi:application`、FastAPI 的 `main:app`），请在仓库的 Dockerfile 或流水线中修改。

## 语言特定配置

- **依赖安装**：确保依赖文件已提交到仓库；使用私有 PyPI 镜像时，通过构建环境配置镜像地址和凭据，不要把 Token 写入源码；
- **WSGI/ASGI 服务**：Flask 和 Django 可使用 Gunicorn/Uvicorn 等生产服务器启动；FastAPI 建议使用 Uvicorn worker，并监听 `0.0.0.0`；
- **Django 配置**：生产环境应关闭调试模式，配置 `ALLOWED_HOSTS`，数据库迁移按部署流程执行，密码和密钥通过 Secret 注入；
- **静态文件**：Django 静态资源需按模板在构建阶段收集，并由 Nginx 或静态服务器提供；
- **健康检查**：提供轻量健康检查端点，避免探针请求触发数据库重查询；
- **资源限制**：Python 服务内存占用受 worker 数量影响，调整 worker 时同步检查容器内存 limits。

## 常见问题

### 为什么模板名称不再带 `python-` 前缀？

当前控制台直接显示框架名：`django`、`fastapi`、`flask`。旧文档中的 `python-django` 等名称已不适用于当前表单。

### 启动后报端口或依赖错误？

查看 Pod 日志确认 worker/启动命令和依赖是否安装成功。检查 `requirements.txt` 是否在构建时被复制和安装，以及启动模块路径是否与实际项目一致。

### 如何修改 Python 版本？

编辑 Git 应用，重新选择 Python 版本并保存，然后重新初始化，平台会更新模板和构建环境。升级版本前应在测试仓库验证所有依赖兼容性。

### 可以使用 pip 私有源吗？

可以。将私有源地址和凭据配置在构建环境或流水线 Secret 中，避免提交到仓库；如果模板没有内置配置入口，可自定义 Dockerfile 或流水线。

## 相关文档

- [语言与开发模板](/docs/developer/applications/languages/)
- [创建并运行语言应用](/docs/developer/applications/languages/create-application/)
- [Git 应用](/docs/developer/applications/git/)
- [配置映射](/docs/developer/configuration/configmaps/)
- [保密字典](/docs/developer/configuration/secrets/)
- [流水线](/docs/developer/delivery/pipelines/)
