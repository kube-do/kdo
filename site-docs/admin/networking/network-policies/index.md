---
title: "网络策略"
description: "NetworkPolicy 定义 Pod 之间以及 Pod 与外部网络之间的访问控制规则。它采用基于标签的 selector 模型，允许管理员实施零信任网络架构，限制不必要的横向移动。"
sidebar_position: 1
doc_type: explanation
audience: [admin]
owner: docs-admin
last_reviewed: 2026-12-22
status: stable
---

## 介绍

**NetworkPolicy** 定义 Pod 之间以及 Pod 与外部网络之间的访问控制规则。它采用基于标签的 selector 模型，允许管理员实施零信任网络架构，限制不必要的横向移动。

![网络策略列表](imgs/network-policies.webp)

*图：网络 → 网络策略 页面与“创建 网络策略”入口；示例环境当前命名空间暂无网络策略。*

### 为什么需要网络策略？

- ✅ **安全隔离**：默认拒绝所有，仅允许必要的通信
- ✅ **合规要求**：满足安全审计和行业规范（如 PCI-DSS）
- ✅ **微服务安全**：防止被攻陷的 Pod 横向扫描其他服务
- ✅ **环境隔离**：开发、测试、生产环境网络边界

## 策略匹配流程

```mermaid
flowchart TD
    A[创建 NetworkPolicy] --> B[选择命名空间与 podSelector]
    B --> C[设置 policyTypes]
    C --> D{入站还是出站}
    D -->|Ingress| E[匹配 from 来源]
    D -->|Egress| F[匹配 to 目标]
    E --> G[按 Pod 标签匹配]
    E --> H[按命名空间标签匹配]
    F --> I[按 ipBlock 匹配 CIDR]
    G --> J[按协议与端口匹配]
    H --> J
    I --> J
    J --> K[CNI 将规则下发到数据平面]
    K --> L{流量是否命中允许规则}
    L -->|是| M[放行流量]
    L -->|否| N[拒绝流量]
```

NetworkPolicy 是白名单机制：只有被策略选中且命中允许规则的流量才会放行，未被任何策略选中的 Pod 仍保持默认允许。

---

## 快速开始

### 前提条件

NetworkPolicy 需要 CNI 插件支持。NetworkPolicy 是否生效取决于集群使用的 CNI 插件；例如 Calico 支持 NetworkPolicy。

验证 CNI 和策略对象：
```bash
kubectl get pods -A | grep -i calico
kubectl get networkpolicy -n <namespace>
```

### 创建 NetworkPolicy

1. 进入 **网络 → 网络策略**
2. 点击 **创建 网络策略 ▼**
3. 填写表单（或编辑 YAML）：

| 字段 | 说明 | 示例 |
|------|------|------|
| **名称** | 策略标识 | `allow-frontend-to-backend` |
| **命名空间** | 策略作用的命名空间（默认当前） | `default` |
| **策略类型** | Ingress / Egress / Both | `Ingress`（控制入站）|
| **Pod 选择器** | 策略应用于哪些 Pod | `app=backend`（选择所有 backend 标签的 Pod）|
| **入口规则** | 允许哪些来源访问这些 Pod | 见下方 |
| **出口规则** | 允许这些 Pod 访问哪些目标 | 可选 |

4. 保存后确认策略已出现在列表；如果列表显示“暂无网络策略”，表示当前命名空间还没有策略对象

### 规则配置示例

#### 示例 1：允许特定命名空间访问

**场景**：`backend` Pod 只允许 `frontend` 命名空间访问

- **Pod 选择器**：`app=backend`
- **入口规则**：
  - 来自：`namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: frontend}}`

#### 示例 2：允许特定 Pod 访问特定端口

**场景**：`backend` Pod 允许 `frontend` Pod 访问 8080 端口

- **Pod 选择器**：`app=backend`
- **入口规则**：
  - 来源：`podSelector: {matchLabels: {app: frontend}}`
  - 端口：`8080/TCP`

#### 示例 3：禁止所有出口（锁定）

**场景**：某些敏感 Pod 不允许访问外部网络

- **策略类型**：Egress
- **出口规则**：空（没有规则即拒绝所有）
- 或显式允许仅访问特定 IP：
  - `to: [{ipBlock: {cidr: 10.0.0.0/24}}]`

---

## 详细说明

### NetworkPolicy 结构

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-api
  namespace: default
spec:
  podSelector:  # 选择哪些 Pod 应用此策略
    matchLabels:
      app: api
  policyTypes:
  - Ingress  # 生效方向：入站、出站或两者
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 8080
```

### 选择器种类

| 选择器类型 | 字段 | 说明 |
|-----------|------|------|
| **Pod 选择器** | `podSelector` | 基于 Pod 标签匹配 |
| **命名空间选择器** | `namespaceSelector` | 基于命名空间标签匹配 |
| **IP 块选择器** | `ipBlock` | 基于 CIDR 匹配 IP（常用于外部网络）|

可以组合多个 `from` 规则，满足其一即可（OR 逻辑）。

### 默认行为

- **无 NetworkPolicy**：默认允许所有入站和出站（允许所有）
- **至少一个 Ingress 策略**：其他未被选中的 Pod 仍允许所有（选择性限制）
- **如果有任何 Ingress 策略**：未被任何 Ingress 策略覆盖的 Pod 实际上**仍然允许所有**，除非你创建一个空策略（`podSelector: {}` 且无 `from`）来拒绝所有。

**正确理解：** NetworkPolicy 是 **白名单** 机制。一个策略只对匹配的 Pod 生效。想要"拒绝所有"，需要确保该 Pod 被一个空策略覆盖。

---

## 典型场景

### 场景 1：三层架构隔离

```
前端 (frontend) → 后端 (backend) → 数据库 (db)
```

**策略：**
1. `backend` 允许 `frontend` 访问 `8080`
2. `db` 允许 `backend` 访问 `3306`
3. 各层之间禁止直接跨层访问

### 场景 2：多租户隔离

不同项目命名空间 `team-a`、`team-b` 默认不能互访：

```yaml
# 拒绝所有跨命名空间访问
podSelector: {}  # 选中所有 Pod
policyTypes:
- Ingress
ingress: []  # 没有规则 = 拒绝所有入站（包括同命名空间）
```

### 场景 3：出口限制

某些 Pod 只允许访问外部特定 API：

```yaml
podSelector:
  matchLabels:
    app: restricted
policyTypes:
- Egress
egress:
- to:
  - ipBlock:
      cidr: 203.0.113.0/24  # 仅允许访问此网段
```

同时可以允许访问集群 DNS：
```yaml
- to:
  - namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: kube-system}}
    podSelector: {matchLabels: {k8s-app: kube-dns}}
  ports:
  - protocol: UDP
    port: 53
```

---

## 最佳实践

### 策略设计

- 🛡️ **最小权限**：只开放必要的端口和协议
- 🛡️ **默认拒绝**：先创建空策略拒绝所有，再逐步添加允许规则
- 🛡️ **命名空间隔离**：不同业务/团队使用不同命名空间，通过 `namespaceSelector` 控制
- 🛡️ **记录日志**：NetworkPolicy 本身不记录流量日志，结合 Calico 的 Flow Logger 或 eBPF 工具

### 运维管理

- 📋 **版本控制**：NetworkPolicy YAML 纳入 Git
- 📋 **测试验证**：策略生效后，从不同来源测试连通性（`curl`、`nc`、`telnet`）
- 📋 **定期审计**：检查策略是否过时或过于宽松
- 📋 **命名规范**：`allow-<source>-to-<destination>-<port>` 格式

### 与 Service 交互

NetworkPolicy 作用于 **Pod IP**，而非 Service IP。Service 只是 Pod 的负载均衡器。因此：
- 规则中的 `podSelector` 指向的是 Service 后面的 Pod
- 规则中的 `ports` 是 Pod 容器端口（不是 Service 端口）

---

## 常见问题

### Q: NetworkPolicy 不生效？

- 确认 CNI 支持（Calico、Cilium 等）：`kubectl get pods -n kube-system`
- 确认策略应用到正确的命名空间和 Pod 标签
- 查看策略是否 `policyTypes` 包含 `Ingress` 或 `Egress`
- 检查是否有其他策略冲突（多个策略是叠加的，取更严格的）

### Q: 策略生效后服务无法访问？

- 检查 Pod 标签是否匹配策略的 `podSelector` 和 `from` 条件
- 检查端口号和协议（TCP/UDP）是否正确
- 检查来源 Pod 是否在同一个命名空间；注意策略选中目标 Pod 后，同命名空间访问也只有在规则明确放行时才允许
- 使用 `kubectl exec` 进入 Pod 内部测试连接性

### Q: 如何测试网络策略？

```bash
# 在源 Pod 测试访问目标 Pod
kubectl exec -it <source-pod> -- curl http://<target-pod-ip>:<port>

# 查看策略列表
kubectl get networkpolicy -n <namespace>

# 查看策略详情
kubectl describe networkpolicy <name> -n <namespace>
```

### Q: NetworkPolicy 会影响集群内部 DNS 吗？

会。未创建策略时 DNS 正常；一旦 Egress 策略选中了目标 Pod 且没有放行 DNS，来自其他命名空间的 CoreDNS 查询会被拒绝，必须显式允许到 `kube-system` 中 CoreDNS 的 TCP/UDP 53 流量：

```yaml
egress:
- to:
  - namespaceSelector:
      matchLabels:
        kubernetes.io/metadata.name: kube-system
    podSelector:
      matchLabels:
        k8s-app: kube-dns
  ports:
  - protocol: UDP
    port: 53
  - protocol: TCP
    port: 53
```

### Q: 可以设置默认拒绝所有吗？

是的，创建一个"catch-all"策略：

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all
  namespace: default
spec:
  podSelector: {}  # 选中所有 Pod
  policyTypes:
  - Ingress
  - Egress
  ingress: []  # 空列表 = 拒绝所有入站
  egress: []   # 空列表 = 拒绝所有出站
```

然后为需要通信的 Pod 创建额外的允许策略。

### Q: 性能影响？

NetworkPolicy 由 CNI 实现（如 Calico）在数据平面处理。简单的策略对性能影响极小（<5%）。过于复杂的策略（大量规则、大规模集群）可能增加 iptables/ipsets 大小，需监控节点性能。

---

## 相关链接

- [Kubernetes NetworkPolicy 官方文档](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [Calico 网络策略指南](https://docs.tigera.io/calico/latest/network-policy/)
- [Kubernetes 安全与零信任](https://kubernetes.io/docs/concepts/security/)
- [KDO 开发者网络存储](/docs/developer/network-storage/)
