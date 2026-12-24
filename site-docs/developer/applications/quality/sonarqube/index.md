---
title: "SonarQube 静态扫描"
description: "在 KDO 流水线中通过 Tekton Task、YAML 和参数接入 SonarQube，对 Maven 项目执行代码扫描并设置质量门禁。"
sidebar_position: 1
doc_type: how-to
audience: [developer]
owner: docs-ops
last_reviewed: 2026-12-22
status: stable
---

SonarQube 用于检查代码缺陷、安全漏洞、重复代码和可维护性问题。本页介绍如何通过 Tekton `Task` 和流水线 YAML/参数把 SonarScanner 接入 KDO 构建流水线，对 Maven 项目执行扫描并设置质量门禁。

## 适用场景

- 已有可访问的 SonarQube 服务。
- 应用使用 Maven 构建，代码托管在 Git 仓库。
- 希望代码提交后自动扫描，并在质量门禁失败时阻止发布。

## 前置条件

| 条件 | 说明 |
|---|---|
| KDO 集群 | 已安装 Tekton 和 Pipelines as Code |
| SonarQube | 构建 Pod 可以访问 SonarQube 地址 |
| 项目 | 已在 SonarQube 中创建 project key |
| Token | 具有扫描权限的 SonarQube Token，并已保存为构建命名空间中的 Secret |
| 仓库 | 包含 `pom.xml`，可以执行 Maven 构建 |

## 扫描流程

```mermaid
flowchart TD
    A[提交代码] --> B[触发构建 PipelineRun]
    B --> C[拉取源码]
    C --> D[Maven 编译与单元测试]
    D --> E[执行 sonar-scan Task]
    E --> F[上传分析结果]
    F --> G[SonarQube 计算质量门禁]
    G -->|通过| H[构建镜像并部署]
    G -->|失败| I[PipelineRun 失败并输出报告链接]
    I --> J[开发修复后重新提交]
```

## 配置 Token

不要把 Token 写入 `pom.xml`、Task/Pipeline YAML 或 Git 仓库。推荐在构建命名空间创建 Secret（例如 `sonar-token`，键为 `token`）：

```bash
kubectl -n <build-namespace> create secret generic sonar-token \
  --from-literal=token='<sonar-token>'
```

在 Task 的 step 中通过 `secretKeyRef` 引用该 Secret，`params` 只传递主机地址、project key 等非敏感参数。Token 只授予扫描所需权限，不要使用管理员账号。

## 配置 Maven 扫描

在 `pom.xml` 中添加 Sonar Maven 插件：

```xml
<plugin>
  <groupId>org.sonarsource.scanner.maven</groupId>
  <artifactId>sonar-maven-plugin</artifactId>
  <version>3.11.0.3922</version>
</plugin>
```

扫描命令示例（参数通过 `params` 传入）：

```bash
mvn -B clean verify sonar:sonar \
  -Dsonar.host.url="${SONAR_HOST_URL}" \
  -Dsonar.token="${SONAR_TOKEN}" \
  -Dsonar.projectKey="${SONAR_PROJECT_KEY}" \
  -Dsonar.qualitygate.wait=true
```

`sonar.qualitygate.wait=true` 会让 Maven 等待质量门禁结果，门禁失败时构建失败。首次接入可以先关闭该参数，确认扫描成功后启用。

## 创建扫描 Task 并接入流水线

### 1. 定义 Tekton Task

在仓库中或集群中创建 Tekton `Task`（示例名 `sonar-scan`），声明参数、工作区和 step；参数需在 Task 的 `spec.params` 中声明后才能从流水线传入：

```yaml
apiVersion: tekton.dev/v1
kind: Task
metadata:
  name: sonar-scan
spec:
  params:
    - name: sonar-host-url
      type: string
    - name: sonar-project-key
      type: string
    - name: sonar-qualitygate-wait
      type: string
      default: "true"
  workspaces:
    - name: source
  steps:
    - name: sonar-scan
      image: maven:3.9-eclipse-temurin-17
      workingDir: $(workspaces.source.path)
      env:
        - name: SONAR_HOST_URL
          value: $(params.sonar-host-url)
        - name: SONAR_PROJECT_KEY
          value: $(params.sonar-project-key)
        - name: SONAR_TOKEN
          valueFrom:
            secretKeyRef:
              name: sonar-token
              key: token
      script: |
        mvn -B clean verify sonar:sonar \
          -Dsonar.host.url="${SONAR_HOST_URL}" \
          -Dsonar.token="${SONAR_TOKEN}" \
          -Dsonar.projectKey="${SONAR_PROJECT_KEY}" \
          -Dsonar.qualitygate.wait=$(params.sonar-qualitygate-wait)
```

### 2. 在流水线 YAML 中引用 Task 并传参

在 Git 仓库的 `.tekton` 流水线 YAML（`Pipeline` 或 PipelineRun 内嵌的 `pipelineSpec`）中，在构建镜像任务之前加入对 `sonar-scan` 的引用，并按 Task 声明传入 `params` 与 `workspaces`。例如 Pipeline 的 tasks 片段：

```yaml
tasks:
  - name: sonar-scan
    taskRef:
      name: sonar-scan
      kind: Task
    params:
      - name: sonar-host-url
        value: https://sonarqube.example.com
      - name: sonar-project-key
        value: my-service
      - name: sonar-qualitygate-wait
        value: "true"
    workspaces:
      - name: source
        workspace: source
```

如果流水线使用 Pipeline 参数（例如 `$(params.sonar-host-url)`）或共享工作区，请在 `Pipeline` / `PipelineRun` 的 `params`、`workspaces` 中声明并传递对应值，确保 `taskRef` 指向的 Task 存在、参数名与 `spec.params` 一致。保存并提交 `.tekton` 流水线变更后，按分支环境的触发模式推送或手动运行流水线；回滚或修改流水线时也需同步更新提交到对应分支。

## 验证

1. 提交代码，等待 PipelineRun 完成；或在分支环境将触发模式切为手动后执行 **运行流水线**。
2. 在 **流水线运行** 详情中查看 `sonar-scan` 任务/步骤日志。
3. 日志应包含分析上传成功和 quality gate 结果。
4. 打开 SonarQube 项目页面，确认分支、版本和问题列表。
5. 故意引入一个明显问题，确认质量门禁失败时 PipelineRun 失败。

## 常见问题

### Q: 扫描报 401 Unauthorized

检查 Token 是否有效、是否属于当前 SonarQube 实例，以及 Secret 的 key 是否与 Task 中的 `secretKeyRef` 一致。Token 失效后需要重新生成并更新 Secret。

### Q: 构建 Pod 无法访问 SonarQube

在构建命名空间启动临时 Pod，使用 `curl` 或 `nc` 验证 DNS、网络策略和证书。自签名证书需要把 CA 挂载到构建镜像，或使用受信任证书。

### Q: 找不到 `sonar:sonar` 插件

确认 `pom.xml` 中已添加 `sonar-maven-plugin`，或改用完整的 Maven 坐标执行。多模块项目需要在根目录执行，或分别配置模块。

### Q: Task 报参数缺失或无法解析

检查流水线 YAML 中传入的 `params` 名称是否与 Task `spec.params` 的 `name` 完全一致，并确认 Pipeline/PipelineRun 已声明并传递上层参数；引用 Task 时 `taskRef.name` 和 `kind` 也要与实际 Task 匹配。

### Q: 质量门禁一直失败

打开 SonarQube 报告查看具体指标。常见原因是新增代码覆盖率不足、重复率过高或存在阻断级漏洞。先修复问题，再重新运行流水线。

### Q: 扫描很慢

缩小扫描范围、启用增量分析、缓存 Maven 依赖，并避免在每次构建中下载完整插件。大型项目可以拆分为多个 SonarQube 项目。

## 安全建议

- Token 只存放在 Kubernetes Secret 中，不写入日志。
- SonarQube 使用 HTTPS，构建 Pod 校验证书。
- 扫描账号只授予项目扫描权限，不给管理权限。
- 质量门禁失败时阻止镜像推送和生产部署。

## 相关文档

- [创建 Git 应用](/docs/developer/applications/git/)
- [流水线](/docs/developer/delivery/pipelines/)
- [Pipelines as Code](/docs/developer/delivery/pac/)
- [Java 应用](/docs/developer/applications/languages/java/)
- [代码质量入口](/docs/developer/applications/quality/)
