---
title: "Java 项目部署"
description: "在 KDO 中通过 Java 开发模板（spring-boot）创建、构建和部署 Java 8/11/17/21 应用。"
sidebar_position: 2
doc_type: explanation
audience: [developer]
owner: docs-ops
last_reviewed: 2026-12-22
status: stable
---

## 概述

KDO 支持通过 `spring-boot` 开发模板从 Git 仓库构建和部署 Java 应用。常见仓库使用 Maven 构建，产物为可执行 Jar 或 War；平台会依据模板生成 Dockerfile、部署清单和分支环境流水线。

Java 应用通常在容器内监听 `8080` 端口，并使用环境变量或外部配置管理数据库连接、注册中心和 Profile。

## 可选版本与模板

| 开发语言 | 开发版本 | 开发模板 | 说明 |
|---|---|---|---|
| Java | 8、11、17、21 | `spring-boot` | 新建 Git 应用时默认选中 Java / 8 / spring-boot |

版本选择应与项目中的 `pom.xml`、编译插件和运行时要求匹配。已经使用 Java 17 或 21 的项目不要继续使用默认的 Java 8 选项。

## 识别与构建规则

- 常见 Maven 项目以仓库根目录的 `pom.xml` 为标志；
- 模板使用 Maven 构建并打包，随后构建运行镜像；
- 如果项目包含多个模块，请确认根 `pom.xml` 可以完成整体打包，或在流水线中指定正确的模块和 `-pl` 参数；
- 依赖下载需要访问 Maven 中央仓库或企业内部 Maven 仓库。使用私有仓库时，应将仓库地址和凭据配置在构建环境中，不要把账号密码提交到仓库；
- 构建使用的 JDK 版本由开发版本和模板决定，需要与 `pom.xml` 中的 `maven.compiler.release` 或 `source`/`target` 匹配。

## 创建与配置

1. 按 [创建并运行语言应用](/docs/developer/applications/languages/create-application/) 进入 **添加Git应用**。
2. 在开发语言中选择 **Java**，开发版本按项目要求选择 `8`、`11`、`17` 或 `21`，开发模板选择 `spring-boot`。
3. 在 **更多应用信息 → 应用端口** 中填写应用监听端口，默认常见值为 `8080`。如果项目在 `application.properties` 或 `application.yml` 中使用 `server.port` 修改过端口，请保持一致。
4. 按需在 **流水线来源** 中选择事件分支或默认分支，并确认私有 Maven 仓库相关配置已通过流水线或平台配置提供。
5. 创建应用并初始化后，进入 **分支环境** 运行流水线，再到 **发布历史** 或工作负载页面验证部署。

生成的 Dockerfile、部署清单和流水线文件位于仓库中。需要修改启动参数、JVM 参数或健康检查时，应在仓库的模板文件或流水线定义中修改，并同步到对应分支环境。

## 运行时配置

- **JVM 参数**：可通过环境变量（例如 `JAVA_OPTS`）或部署清单中的容器参数设置，注意不要超过容器内存限制；
- **Profile**：开发、测试、生产环境可使用不同的 Spring Profile，通过环境变量或 ConfigMap 注入；
- **数据库和密钥**：数据库地址等非敏感配置放入 ConfigMap，密码和 Token 放入 Secret，并引用到 Deployment 环境变量；
- **健康检查**：如果应用启用 Actuator，可将存活/就绪探针配置为 `/actuator/health` 等实际端点；未启用时使用 TCP 检查或关闭对应探针；
- **端口**：修改 `server.port` 时，同步更新应用端口、容器端口和 Service 目标端口。

## 常见问题

### 构建时依赖下载失败或很慢？

确认集群能访问 Maven 仓库，检查是否需要配置企业私服镜像、代理或认证。认证信息应保存在流水线 Secret 或构建配置中，不要直接写进 `pom.xml` 或 Dockerfile。

### 应用启动后内存不足或被 OOMKilled？

检查 Deployment 的内存 requests/limits 与 JVM 堆参数。容器内 Java 通常需要显式配置 `-Xmx` 或使用容器感知的 JVM 参数，避免 JVM 预留内存超过容器 limit。

### 应用端口如何修改？

同时修改 Spring Boot 配置中的 `server.port`（或通过环境变量覆盖）、Git 应用表单/分支环境中的应用端口以及 Service 目标端口，确保三者一致。

### Java 17 或 21 项目为什么编译失败？

请确认在创建或编辑 Git 应用时，**开发版本** 已选择对应版本，而不是保留默认的 Java 8。修改版本后需要保存并重新初始化，让流水线和构建镜像重新生成。

## 相关文档

- [语言与开发模板](/docs/developer/applications/languages/)
- [创建并运行语言应用](/docs/developer/applications/languages/create-application/)
- [Git 应用](/docs/developer/applications/git/)
- [配置映射](/docs/developer/configuration/configmaps/)
- [保密字典](/docs/developer/configuration/secrets/)
- [无状态应用](/docs/developer/workloads/deployments/)
