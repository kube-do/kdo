---
title: "安装 Kubernetes"
description: "我们是通过KubeKey安装Kubernetes平台。 在安装过程中，首先需要配置环境变量 export KKZONE=cn ，以确保镜像从国内镜像仓库高效拉取，避免因默认从docker.io拉取而可能导致的镜像拉取失败及安装中断。 随后，只需执行命令 ./kk create cluster -f config.yam"
sidebar_position: 1
doc_type: explanation
audience: [admin]
owner: docs-admin
last_reviewed: 2026-12-22
status: stable
---

:::note

我们是通过[KubeKey](https://gitee.com/kube-do/docs/releases/download/latest/kubekey-v3.1.12-linux-amd64.tar.gz)安装Kubernetes平台。
在安装过程中，首先需要配置环境变量**export KKZONE=cn**，以确保镜像从国内镜像仓库高效拉取，避免因默认从docker.io拉取而可能导致的镜像拉取失败及安装中断。
随后，只需执行命令`./kk create cluster -f config.yaml`，即可根据预设的配置文件启动集群的创建。
如需了解更多详细信息，请访问[KubeKey官方文档](https://github.com/kubesphere/kubekey)获取全面指导。

:::

KDO 默认使用 **Casdoor + PostgreSQL** 作为身份提供商与数据组件；Keycloak 仅作为可选身份提供商。如果接入已有外部 OIDC，请将下文 apiserver OIDC 参数改为实际 Issuer 和 Client ID。

## 工作流程

```mermaid
flowchart TD
    A[下载 KubeKey v3.1.12] --> B{节点数量}
    B -->|单节点| C[编写单节点 config.yaml]
    B -->|多节点| D[编写多节点 config.yaml<br/>配置 haproxy 与 controlPlaneEndpoint]
    C --> E[设置 apiserverArgs 中的 OIDC 参数]
    D --> E
    E --> F[配置私有仓库与 registryMirrors]
    F --> G[准备 containerd 配置]
    G --> H[export KKZONE=cn]
    H --> I[执行 kk create cluster -f config.yaml]
    I --> J[确认节点全部 Ready]
    J --> K[继续安装 KDO 平台]
```

## 下载KubeKey

以确保您从正确的区域下载 KubeKey，运行以下命令来下载 KubeKey：
```shell
wget https://github.com/kubesphere/kubekey/releases/download/v3.1.12/kubekey-v3.1.12-linux-amd64.tar.gz
```
如果无法下载，可以通过这个地址下载：
```shell
wget https://gitee.com/kube-do/docs/releases/download/latest/kubekey-v3.1.12-linux-amd64.tar.gz
```



## Kubernetes单节点模式

如果只有一个节点，通过参照下面这个配置文件进行安装，比如这个节点IP是**10.255.1.32**，在APIServer参数和镜像仓库参数要结合实际情况进行配置。

```yaml
apiVersion: kubekey.kubesphere.io/v1alpha2
kind: Cluster
metadata:
  name: sample
spec:
  hosts:
    - {name: node32, address: 10.255.1.32, internalAddress: 10.255.1.32, port: 22, user: root, password: "password"}
  roleGroups:
    etcd:
    - node32
    control-plane:
    - node32
    worker:
    - node32
  controlPlaneEndpoint:
  kubernetes:
    version: v1.33.4
    clusterName: cluster.local
    autoRenewCerts: true
    containerManager: containerd
    apiserverArgs:
      # Kubernetes 通过 OIDC 认证用户。KDO 默认使用 Casdoor + PostgreSQL；
      # 如选择 Keycloak（可选）或接入已有外部 OIDC，请将 Issuer 改为实际地址。
      - oidc-client-id=kdo
      - oidc-groups-claim=groups
      - 'oidc-groups-prefix=kdo:'
      - oidc-issuer-url=<YOUR_OIDC_ISSUER_URL>
      - oidc-username-claim=preferred_username
      - oidc-username-prefix=-
      # 仅当 Issuer 使用私有 CA 时取消注释，并确保所有 Master 节点存在 CA 文件
      # - oidc-ca-file=/etc/kubernetes/pki/oidc-ca.crt
      # 事件保存24小时
      - event-ttl=24h0m0s
    kubeletConfiguration:
      # 支持并行拉取镜像
      serializeImagePulls: false      
  etcd:
    type: kubeadm
  network:
    plugin: calico
    kubePodsCIDR: 10.96.0.0/22
    kubeServiceCIDR: 10.128.0.0/22
  registry:
    privateRegistry: "registry.cn-shenzhen.aliyuncs.com"
    namespaceOverride: "kubedo"
    # docker.io仓库的镜像地址，这个地址经常需要更新
    registryMirrors: ["https://docker.1ms.run"]
    # 这里默认采用内置的镜像仓库，如果已经有认证的harbor镜像仓库，这里可以不需要配置
    insecureRegistries: ["10.255.1.32:30002"]
  addons: []
```

## Kubernetes多节点模式

如果有多个节点，通过参照下面这个配置文件进行安装。

```yaml
apiVersion: kubekey.kubesphere.io/v1alpha2
kind: Cluster
metadata:
  name: sample
spec:
  hosts:
    - {name: node31, address: 10.255.1.31, internalAddress: 10.255.1.31, port: 16202, user: root, password: "password"}
    - {name: node32, address: 10.255.1.32, internalAddress: 10.255.1.32, port: 16202, user: root, password: "password"}
    - {name: node33, address: 10.255.1.33, internalAddress: 10.255.1.33, port: 16202, user: root, password: "password"}
  roleGroups:
    etcd:
    - node31
    - node32
    - node33
    control-plane:
    - node31
    - node32
    - node33
    worker:
    - node31
    - node32
    - node33
  controlPlaneEndpoint:
    ## Internal loadbalancer for apiservers 
    internalLoadbalancer: haproxy
    domain: lb.kubesphere.local
    address: ""
    port: 6443
  kubernetes:
    version: v1.33.4
    clusterName: cluster.local
    autoRenewCerts: true
    containerManager: containerd
    # 节点子网大小
    nodeCidrMaskSize: 25
    apiserverArgs:
      # Kubernetes 通过 OIDC 认证用户。KDO 默认使用 Casdoor + PostgreSQL；
      # 如选择 Keycloak（可选）或接入已有外部 OIDC，请将 Issuer 改为实际地址。
      - oidc-client-id=kdo
      - oidc-groups-claim=groups
      - 'oidc-groups-prefix=kdo:'
      - oidc-issuer-url=<YOUR_OIDC_ISSUER_URL>
      - oidc-username-claim=preferred_username
      - oidc-username-prefix=-
      # 仅当 Issuer 使用私有 CA 时取消注释，并确保所有 Master 节点存在 CA 文件
      # - oidc-ca-file=/etc/kubernetes/pki/oidc-ca.crt
      # 事件保存24小时
      - event-ttl=24h0m0s
    kubeletConfiguration:
      # 支持并行拉取镜像，提高拉取速度
      serializeImagePulls: false
  etcd:
    type: kubeadm
  network:
    plugin: calico
    kubePodsCIDR: 10.96.0.0/22
    kubeServiceCIDR: 10.128.0.0/22
  registry:
    privateRegistry: "registry.cn-shenzhen.aliyuncs.com"
    namespaceOverride: "kubedo"
    # docker.io仓库的国内镜像地址，这个地址经常需要更新
    registryMirrors: ["https://docker.1ms.run"]
    # 这里默认采用内置的镜像仓库，如果已经有认证的harbor镜像仓库，这里可以不需要配置
    insecureRegistries: ["10.255.1.32:30002"]
  addons: []
```


## Containerd配置文件

containerd的配置文件默认是`/etc/containerd/config.toml`这个文件，如果节点已经配置了containerd，需要参考以下这个配置文件。

```yaml
version = 2
# 容器镜像存储的目录，可以根据节点情况修改
root = "/var/lib/containerd"
state = "/run/containerd"

[plugins]
  [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc]
    runtime_type = "io.containerd.runc.v2"
    [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
      SystemdCgroup = true
  [plugins."io.containerd.grpc.v1.cri"]
    # 镜像同时拉取通道数，默认是3，比较小
    max_concurrent_downloads = 200
    sandbox_image = "registry.cn-beijing.aliyuncs.com/kubesphereio/pause:3.10"
    [plugins."io.containerd.grpc.v1.cri".cni]
      bin_dir = "/opt/cni/bin"
      conf_dir = "/etc/cni/net.d"
      max_conf_num = 1
      conf_template = ""
    [plugins."io.containerd.grpc.v1.cri".registry]
      [plugins."io.containerd.grpc.v1.cri".registry.mirrors]
        # docker.io仓库的国内加速地址，和kubernetes安装配置文件一致。
        [plugins."io.containerd.grpc.v1.cri".registry.mirrors."docker.io"]
          endpoint = ["https://docker.1ms.run", "https://registry-1.docker.io"]
        # 自建镜像仓库，和kubernetes安装配置文件一致，如果已经有认证的harbor镜像仓库，这里可以不需要配置。
        [plugins."io.containerd.grpc.v1.cri".registry.mirrors."10.255.1.32:30002"]
          endpoint = ["http://10.255.1.32:30002"]
```

安装好Kubernetes后，就可以去[安装KDO平台](/docs/install/kdo/)了。

## OIDC 参数说明

- `oidc-username-claim` 必须是 `preferred_username`，KDO 使用该字段作为用户名。
- `oidc-groups-prefix` 必须是 `kdo:`，KDC 项目组权限依赖该前缀。
- `oidc-ca-file` 是可选参数：未配置时使用系统根证书；Issuer 使用集群私有 CA 或自签证书时必须显式配置，并确保该文件在每个 Master 节点均可读。
- Keycloak 的 Issuer 通常包含 `/realms/<realm>`；使用 Casdoor 或外部 OIDC 时，Issuer 以其实际 OIDC 配置为准。
- 多 Master 节点的 `--oidc-*` 参数必须完全一致，否则用户在不同 apiserver 上会得到不同的身份信息。
- 安装前可执行 `kdo-install apiserver-check -config kdo-install.yaml`，逐节点检查参数与一致性。
