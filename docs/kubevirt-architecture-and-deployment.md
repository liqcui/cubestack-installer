# KubeVirt 架构、原理与部署指南（含实测环境分析）

> **文档状态**：技术分析文档，基于一套正在运行的 KubeVirt 集群做**只读**分析，并结合上游 KubeVirt 机制整理；分析过程未修改集群。
>
> **脱敏声明**：本文不记录任何节点 IP、登录用户名、密码、口令哈希或可反推访问凭据的信息；节点统一用“节点 A/B/C/D”或角色描述，示例中的地址一律使用占位符。
>
> **适用范围**：在 Kubernetes 集群中部署 KubeVirt、创建和管理虚拟机；覆盖操作系统前置、Kubernetes Operator 前置、网络/存储/GPU/SR-IOV 路径，以及实测环境的组件与版本。

---

## 0. 结论摘要

1. **KubeVirt 不需要在 K8s 节点上安装 libvirt/qemu 包。** 每台 VM 对应一个 `virt-launcher` Pod，`libvirtd`/`virtqemud` 和 `qemu-kvm` 都运行在这个 Pod 的容器镜像里；宿主机只需要 KVM 内核能力(`/dev/kvm`、`kvm_intel`/`kvm_amd`)和 KubeVirt 的设备插件。
2. **宿主机真正需要的是**：CPU 虚拟化扩展、KVM 模块、`/dev/kvm`、`linux-modules-extra`(缺模块时)、NetworkManager(如果使用 nmstate 配置 underlay 网桥)、以及 KubeVirt 设备插件暴露的 `devices.kubevirt.io/kvm|tun|vhost-net`。
3. **Kubernetes 侧组件分四组**：
   - 核心：KubeVirt(virt-operator/virt-api/virt-controller/virt-handler/virt-launcher)；
   - 存储：CDI + CSI(本环境为 Rook Ceph RBD)；
   - 网络：Multus + CNAO(linuxBridge/bridge-marker/kubemacpool) + nmstate(NNCP)；
   - 加速：SR-IOV Operator(IB/RoCE VF)、GPU Operator(本环境为 MetaX VFIO GPU)。
4. **VM 网络不一定要走 Pod overlay。** 本环境用 Multus + `cnv-bridge` NAD 把 VM 接到宿主机 `br0`，由 nmstate NNCP 创建 `br0`；VM 的 IP 由平台 IPAM 控制器分配并写入 NAD。
5. **实测环境**：4 个 control-plane+worker 合一节点，Ubuntu 22.04.5/kernel 5.15，K8s v1.35.4；KubeVirt v1.9.1、CDI v1.65.0、CNAO v0.103.0、nmstate v0.87.0、SR-IOV Operator v1.6.0、MetaX GPU Operator 0.15.3；约 32 台 VM、25 台运行中的 VMI、2 个 VMPool。
6. **实测节点上没有 libvirt/qemu**：`dpkg` 无 `libvirt*`/`qemu*`，`virsh`/`virt-install`/`qemu-kvm` 均不存在，`libvirtd` 未运行；而 `virt-launcher` Pod 内可以看到 `virtqemud` 和 `qemu-kvm` 进程，`/dev/kvm` 在 Pod 内为 `qemu:qemu`。这直接验证了第 1 条结论。

---

## 1. 术语与对象模型

| 术语 | 含义 |
|---|---|
| VM(`VirtualMachine`) | 声明式虚拟机定义：模板、磁盘、网络、运行策略；类似 Deployment 的“期望状态” |
| VMI(`VirtualMachineInstance`) | 一次 VM 运行实例；类似 Pod，VM 启动后由控制器创建 |
| virt-launcher | 每个 VMI 对应一个 Pod，真正运行 libvirt/qemu 和 VM 进程 |
| VMPool(`VirtualMachinePool`) | VM 池，按副本数批量创建/回收 VM，类似 ReplicaSet |
| DataVolume(DV) | CDI 的磁盘导入/克隆/上传对象，最终落成 PVC |
| PVC/PV | Kubernetes 持久卷；VM 磁盘通常以块设备形式挂进 virt-launcher |
| NAD(`NetworkAttachmentDefinition`) | Multus 的附加网络定义；VM 通过它接入 bridge/SR-IOV 等网络 |
| NNCP(`NodeNetworkConfigurationPolicy`) | nmstate 的节点网络策略；用于创建 `br0`、VLAN、bond 等 |
| NNS(`NodeNetworkState`) | nmstate 上报的节点当前网络状态 |
| CDI | Containerized Data Importer：把镜像/ISO 导入 PVC，支持 clone/upload |
| CNAO | Cluster Network Addons Operator：部署 Multus、linuxBridge、kubemacpool 等 |
| SR-IOV Operator | 管理 SR-IOV VF、device plugin 和 NAD 资源 |
| KubeVirt device plugin | 由 KubeVirt 节点侧组件提供 `devices.kubevirt.io/kvm|tun|vhost-net` 等资源 |

核心 CRD 关系：

```text
VirtualMachine (VM)
  └─ VirtualMachineInstance (VMI)        # VM 运行时实例
       └─ virt-launcher Pod              # 真正跑 libvirt/qemu 的 Pod
            ├─ PVC/DataVolume            # 磁盘
            ├─ Multus NAD                # 网络
            └─ hostDevices / SR-IOV VF   # GPU / RDMA 直通

VirtualMachinePool (VMPool)
  └─ 批量创建 VirtualMachine
       └─ 每个 VM 再创建 VMI / virt-launcher Pod
```

---

## 2. 总体架构

### 2.1 分层视图

```text
┌─────────────────────────────────────────────────────────────────────┐
│ 用户 / 平台 API                                                      │
│   kubectl / cubestack / kubevirt-manager(可选)                       │
└───────────────────────────────┬─────────────────────────────────────┘
                                │ CRD: VM / VMI / VMPool / DV / NAD / NNCP
┌───────────────────────────────▼─────────────────────────────────────┐
│ Kubernetes 控制面                                                     │
│  kubevirt ns:                                                        │
│    virt-operator      → 调谐 KubeVirt CR，创建/升级 operands          │
│    virt-api           → APIService、admission、console/VNC 子资源     │
│    virt-controller    → VM→VMI、VMI→virt-launcher、迁移/池控制器       │
│  cdi ns:                                                             │
│    cdi-operator/apiserver/controller/uploadproxy → DataVolume 生命周期│
│  cluster-network-addons ns: CNAO → Multus/linuxBridge/bridge-marker   │
│  nmstate ns: nmstate-operator/handler/webhook → NNCP/NNS              │
│  sriov-network-operator ns: SR-IOV operator/config-daemon/device-plugin│
│  metax-operator ns: GPU driver/device plugin(本环境)                 │
│  cubestack-system ns: cubestack-ipam(本环境平台组件，可选)            │
└───────────────────────────────┬─────────────────────────────────────┘
                                │ Pod / DaemonSet / APIService
┌───────────────────────────────▼─────────────────────────────────────┐
│ 每个 K8s 节点                                                         │
│  kubelet / containerd                                                 │
│  virt-handler (DaemonSet, privileged, hostPID)                        │
│    ├─ 节点 labeller: CPU model/feature、machine-type、schedulable     │
│    ├─ KubeVirt device plugin: devices.kubevirt.io/kvm|tun|vhost-net   │
│    └─ 与 virt-launcher 通过 unix socket 同步 VMI 状态                 │
│  virt-launcher Pod (per VMI)                                          │
│    ├─ virtqemud/libvirtd  (容器内)                                    │
│    ├─ qemu-kvm            (容器内)                                    │
│    ├─ /dev/kvm            (Pod 内 qemu:qemu)                          │
│    ├─ rootdisk            (Ceph RBD block device)                     │
│    └─ underlay / SR-IOV   (Multus + NAD)                              │
└─────────────────────────────────────────────────────────────────────┘
```

### 2.2 控制面组件

| 组件 | 形态 | 作用 | 实测副本 |
|---|---|---|---|
| `virt-operator` | Deployment | 监听 `KubeVirt` CR；部署/升级 virt-api、virt-controller、virt-handler、virt-exportproxy | 2 |
| `virt-api` | Deployment + APIService | 提供 `subresources.kubevirt.io`、admission webhook、console/VNC/迁移等子资源 | 2 |
| `virt-controller` | Deployment | 监听 VM/VMI/VMPool/Migration；创建 VMI 和 virt-launcher Pod；处理迁移、池副本 | 2 |
| `virt-handler` | DaemonSet | 节点代理：节点 labeller、设备插件、VMI 状态同步、VM 生命周期 | 每节点 1 |
| `virt-launcher` | 每 VMI 一个 Pod | 运行 libvirt/qemu，挂载磁盘/网络/设备 | 每运行中 VM 1 |
| `virt-exportproxy` | Deployment | VM 导出 API（`export.kubevirt.io`） | 2 |

### 2.3 数据面组件

| 组件 | 作用 |
|---|---|
| `virt-launcher` 容器 | 内含 `virt-launcher`、`virtqemud`/`libvirtd`、`qemu-kvm`、OVMF 固件等 |
| QEMU | 以 `-accel kvm -cpu host,migratable=on` 运行；使用 `/dev/kvm` |
| Ceph RBD CSI | 把 RBD 镜像映射成块设备，挂进 `virt-launcher` 的 `/dev/rootdisk` |
| Multus + NAD | 给 `virt-launcher` Pod 附加 underlay/SR-IOV 接口 |
| CNAO `cnv-bridge`/`bridge-marker` | 提供 `cnv-bridge` CNI 插件，广告节点上的 `br0` 资源 |
| nmstate handler | 在节点上执行 NNCP，创建 `br0` 并迁移 underlay IP/MAC/路由 |
| SR-IOV device plugin | 广告 `mellanox.com/roce_vf`、`mellanox.com/mlx5_ib_vf` 等 VF 资源 |
| GPU device plugin | 本环境广告 `metax-tech.com/vfio-gpu`，供 `hostDevices` 使用 |

### 2.4 实测环境的命名空间布局

```text
kubevirt                 KubeVirt 控制面
cdi                      CDI 控制面
cluster-network-addons   CNAO / Multus / linuxBridge / bridge-marker / kubemacpool
nmstate                  nmstate operator/handler/webhook/metrics
sriov-network-operator   SR-IOV operator/config-daemon/device-plugin
metax-operator           MetaX GPU driver/device plugin
cubestack-system         cubestack-ipam(平台 IPAM 控制器，可选)
kubevirt-manager         KubeVirt Web UI(可选)
rook-ceph                Ceph/Rook/Ceph CSI
kube-system              Calico/kube-proxy/CoreDNS 等基座
```

---

## 3. 工作原理

### 3.1 从 VM CR 到 qemu 进程

```text
① kubectl apply -f vm.yaml
        │
        ▼
② virt-api admission webhook
   - 校验/变更 VM(默认值、MAC、网络等)
        │
        ▼
③ VirtualMachine CR 写入 etcd
        │
        ▼
④ virt-controller 监听 VM
   - 根据 runStrategy/template 创建 VirtualMachineInstance (VMI)
        │
        ▼
⑤ virt-controller 为 VMI 创建 virt-launcher Pod
   - 选择节点：kubevirt.io/schedulable=true + 资源/设备/节点选择器
        │
        ▼
⑥ 节点上的 virt-handler 监听 VMI 与本节点 Pod
   - 通过 unix socket 通知 virt-launcher 启动
        │
        ▼
⑦ virt-launcher 容器内：
   - 启动 virtqemud/libvirtd
   - 生成 libvirt domain XML
   - 启动 qemu-kvm，打开 /dev/kvm
        │
        ▼
⑧ VMI status 更新为 Running；VM Ready
```

关键点：

- **VM 是模板，VMI 是实例**；VM 停止/启动会创建/销毁 VMI 和 virt-launcher Pod。
- `virt-controller` 不直接管理 qemu；它只创建 VMI/Pod，真正节点侧动作由 `virt-handler` + `virt-launcher` 完成。
- `virt-api` 负责 API 聚合和 admission；没有它，`kubectl get vmi` 的 subresources 和 console/VNC 不可用。

### 3.2 为什么宿主机不需要 libvirt/qemu

实测 virt-launcher Pod 内进程：

```text
qemu  1  /usr/bin/virt-launcher-monitor ...
qemu 61  /usr/bin/virt-launcher ...
qemu 117 /usr/sbin/virtqemud -f /var/run/libvirt/virtqemud.conf
qemu 118 /usr/sbin/virtlogd -f /etc/libvirt/virtlogd.conf
qemu 171 /usr/libexec/qemu-kvm -name guest=... -accel kvm -cpu host,migratable=on ...
```

Pod 内 `/dev/kvm`：

```text
crw-rw---- 1 qemu qemu 10, 232 ... /dev/kvm
```

宿主机侧：

```text
dpkg -l | grep -E '^(libvirt|qemu|virtinst)'  → 无
virsh / virt-install / qemu-kvm / qemu-img     → 不存在
systemctl is-active libvirtd                   → inactive
```

结论：

- **libvirt/qemu 是 virt-launcher 镜像的一部分**，版本与 KubeVirt 版本绑定；
- 宿主机只提供 **KVM 内核能力** 和 **设备节点**；
- KubeVirt device plugin 把 `/dev/kvm`、`/dev/net/tun`、`/dev/vhost-net` 作为 `devices.kubevirt.io/*` 资源分配给 virt-launcher；
- 在 Pod 内以非 root 用户 `qemu` 运行，降低宿主安全风险；
- 在宿主机再装 libvirt/qemu 不会参与 KubeVirt 运行，反而可能启动 `libvirtd`、创建 `virbr0`、与 CNI/网桥配置冲突。

### 3.3 virt-handler 的节点准备

`virt-handler` 是 DaemonSet，特权 + `hostPID`，主要做：

1. **节点 labeller**：通过 init container `node-labeller.sh` 读取 CPU model/features，给节点打：
   - `cpu-model.node.kubevirt.io/*`
   - `cpu-feature.node.kubevirt.io/*`
   - `machine-type.node.kubevirt.io/q35=true`
   - `kubevirt.io/schedulable=true`(KVM 可用时)
   - `kubevirt.io/cpumanager=true`(启用 CPU manager 时)
2. **设备插件**：广告 `devices.kubevirt.io/kvm`、`devices.kubevirt.io/tun`、`devices.kubevirt.io/vhost-net`；
3. **VMI 状态同步**：通过 `/var/run/kubevirt` 与 virt-launcher 通信；
4. **迁移/热插拔/console 等节点侧动作**。

实测节点 allocatable 关键资源：

```text
devices.kubevirt.io/kvm:       1k
devices.kubevirt.io/tun:       1k
devices.kubevirt.io/vhost-net: 1k
bridge.network.kubevirt.io/br0: 1k
```

`bridge.network.kubevirt.io/br0` 由 CNAO 的 `bridge-marker` 广告，不是 KubeVirt 核心组件。

### 3.4 网络原理

#### 3.4.1 两种常见模型

| 模型 | Multus owner | CNAO CR | 适用 |
|---|---|---|---|
| A. CNAO 托管 Multus | CNAO | `multus: {}`, `linuxBridge: {}` | 一键安装、CNAO 统一升级；实测环境采用此模型 |
| B. 外部 Multus + CNAO 只装 linuxBridge | installer/独立 Multus | 只写 `linuxBridge: {}` | 已有 Multus、希望独立管理；本仓库 installer 计划采用此模型 |

**两种模型不能同时启用**：如果 CNAO 已经管理 `kube-multus-ds`，再装一个独立 Multus 会出现同名 DaemonSet/owner 冲突。

#### 3.4.2 underlay bridge 路径

```text
VM 内 virtio-net
   │
   ▼
virt-launcher Pod netns
   │  tap + vhost-net
   ▼
Multus 调用 NAD 中的 CNI 插件
   │  type=cnv-bridge，bridge=br0
   ▼
宿主机 br0（Linux bridge）
   │  copy-mac-from / IP / 默认路由
   ▼
物理 uplink
```

关键组件：

- **Multus**：提供 NAD CRD 和 Pod 附加接口机制；
- **CNAO linuxBridge**：安装 `cnv-bridge` CNI 插件（`/opt/cni/bin/cnv-bridge`）和 `bridge-marker`；
- **nmstate + NetworkManager**：通过 NNCP 在宿主机创建 `br0`，把 uplink 的 IP/MAC/默认路由迁到 `br0`；
- **IPAM 控制器(可选)**：本环境 `cubestack-ipam` 根据 VM 的 `ipam.cubestack.io/pool` 注解分配 IP/MAC，创建 `IPRequest` 和 per-VM NAD。

实测 per-VM NAD 结构（已脱敏）：

```json
{
  "name": "<vm>-static",
  "type": "cnv-bridge",
  "bridge": "br0",
  "ipam": {
    "type": "static",
    "addresses": [{"address": "<vm-ip>/<prefix>", "gateway": "<gateway>"}],
    "routes": [{"dst": "0.0.0.0/0"}]
  },
  "dns": {"nameservers": ["<dns>"]}
}
```

VM 侧：

```yaml
domain:
  devices:
    autoattachPodInterface: false
    interfaces:
    - name: underlay
      bridge: {}
networks:
- name: underlay
  multus:
    networkName: default/<vm>-static
```

#### 3.4.3 SR-IOV 路径

```text
VM 内 mlx5_core / virtio
   │
   ▼
virt-launcher Pod
   │  sriov: {} + resource limit
   ▼
SR-IOV VF (vfio-pci 或 netdevice)
   │
   ▼
物理 PF / IB / RoCE fabric
```

- SR-IOV Operator 创建 VF，device plugin 广告资源；
- NAD 用 `type: sriov` / `ib-sriov`，注解 `k8s.v1.cni.cncf.io/resourceName` 指向 VF 资源；
- VM 的 interface 写 `sriov: {}`，resources 里请求 `mellanox.com/roce_vf` 等；
- SR-IOV VM 通常**不可热迁移**（设备直通）。

### 3.5 存储原理

```text
CDI DataVolume
  ├─ source: PVC / http / upload / blank / registry
  ├─ importer/cloner/upload Pod
  ▼
PVC (Ceph RBD, Block)
  ▼
virt-launcher volumeDevice → /dev/rootdisk
  ▼
qemu virtio-blk → VM 内 /dev/vda
```

实测环境：

- 默认 StorageClass：`ceph-rbd-kubevirt`(Rook RBD CSI，WaitForFirstConsumer)；
- 还有 `ceph-rbd-kubevirt-immediate`、`cephfs-ephemeral`、`cephfs-models`；
- VM 根盘多为 `ReadWriteMany` + `volumeMode: Block`，用于支持 live migration；
- 黄金镜像以 PVC 形式保存，CDI 通过 `source.pvc` 克隆给每台 VM；
- Snapshot 通过 `VolumeSnapshotClass` + `VirtualMachineSnapshot` 实现。

### 3.6 迁移原理与限制

- 普通 VM(无 hostDevices、无 SR-IOV、RWX 存储)可 live migrate；实测这类 VMI 的 `LiveMigratable=True`；
- 使用 `hostDevices`(GPU 直通)或 SR-IOV VF 的 VM 通常 `LiveMigratable=False`；
- 使用 RWO 块存储的 VM 无法安全迁移；需要 RWX 或迁移感知存储；
- 迁移由 `virt-controller` 创建 `VirtualMachineInstanceMigration`，目标节点 `virt-handler` 拉起新的 virt-launcher，源端做内存/磁盘状态迁移。

### 3.7 Feature Gates

实测 `KubeVirt` CR：

```yaml
spec:
  configuration:
    developerConfiguration:
      disabledFeatureGates:
      - Template
      featureGates:
      - HostDevices
      - Snapshot
      - VMPool
      - GPU
      - CPUManager
      - EnableVirtioFsStorageVolumes
```

| Gate | 作用 | 实测用途 |
|---|---|---|
| `HostDevices` | 允许 PCI 设备直通 | MetaX GPU `hostDevices` |
| `Snapshot` | VM 快照/恢复 | 已创建多个 `VirtualMachineSnapshot` |
| `VMPool` | `VirtualMachinePool` | 实测 2 个 VMPool |
| `GPU` | GPU 相关能力(历史 gate) | 与 HostDevices 配合 |
| `CPUManager` | 静态 CPU manager | GPU 节点 `kubevirt.io/cpumanager=true` |
| `EnableVirtioFsStorageVolumes` | virtiofs 共享卷 | 可选 |
| `Template`(disabled) | VM 模板 | 本环境关闭 |

> LiveMigration 在较新 KubeVirt 已 GA，不需要显式 gate；实测 VM 的 `LiveMigratable` 状态正常。

---

## 4. 部署前准备

### 4.1 操作系统需要安装哪些包

> 结论：**K8s 节点不需要 libvirt/qemu 包**。只需要 KVM 内核能力、NetworkManager(nmstate 场景)，以及少量基础包。

#### 4.1.1 必需/按需安装

| 包 | 何时需要 | 用途 |
|---|---|---|
| `linux-modules-extra-$(uname -r)` | `modprobe kvm_intel`/`kvm_amd` 失败时 | 提供 `kvm_intel`/`kvm_amd`、`vfio_pci`、`vhost_net` 等模块 |
| `network-manager` | 使用 nmstate/NNCP 创建 `br0` 时 | NetworkManager 服务 + `nmcli`；nmstate 的执行后端 |
| `conntrack` | K8s 基座 | kube-proxy/kubeadm 依赖 |
| `socat` | K8s 基座 | kubeadm/端口转发 |
| `ebtables`/`ipset`/`iptables`/`nftables` | K8s 基座 | CNI/kube-proxy |
| `iproute2`/`kmod`/`ethtool` | K8s 基座 | 网络/模块/诊断 |
| `curl`/`ca-certificates`/`openssl` | 基座 | 证书/下载/探测 |

#### 4.1.2 可选，不是 KubeVirt 必需

| 包 | 说明 |
|---|---|
| `bridge-utils` | `brctl` 查看网桥；`ip link` 可替代，CNAO 不依赖 |
| `dnsmasq-base` | NM 共享连接/DHCP；静态 underlay 不需要 |
| `nmstate` CLI | **Ubuntu 24.04 官方仓库没有该二进制包**；备份/回滚用 `ip`/`nmcli` 即可 |
| `ethtool` | 诊断网卡；多数镜像已有 |

#### 4.1.3 明确不要在 K8s 节点安装

```text
libvirt-daemon-system
libvirt-clients
virtinst
qemu-kvm
qemu-utils
libguestfs-tools
cloud-init(仅节点不需要；VM 内由镜像/cloud-init 提供)
```

这些只在“用 libvirt 创建测试集群节点的物理宿主机”上需要，与 KubeVirt 运行无关。

#### 4.1.4 实测节点包证据

实测节点(脱敏)：

```text
Ubuntu 22.04.5 LTS / kernel 5.15.0-119-generic
network-manager 1.36.6  (active)
linux-modules-extra-5.15.0-119-generic (installed)
conntrack / ethtool / iproute2 / iptables / kmod / nftables / socat (installed)
libvirt* / qemu* / virtinst* (none)
virsh / virt-install / qemu-kvm / qemu-img (absent)
libvirtd (inactive), systemd-networkd (inactive)
/dev/kvm (root:kvm 660)
kvm_intel / vhost_net / tap (loaded)
vfio_pci / vfio_iommu_type1 / bridge / br_netfilter / tun (available)
kernel cmdline: intel_iommu=on iommu=pt
CNI bins: bridge / cnv-bridge / macvlan / multus-shim
```

### 4.2 内核/BIOS/设备准备

| 项 | 要求 |
|---|---|
| CPU 虚拟化 | BIOS 开启 VT-x/AMD-V；`/proc/cpuinfo` 有 `vmx`/`svm` |
| KVM 模块 | `kvm` + `kvm_intel`/`kvm_amd` 可加载；`/dev/kvm` 存在 |
| 嵌套虚拟化 | 如果 K8s 节点本身是 VM，**外层物理宿主机**必须开启 nested KVM，且 guest CPU 用 `host-passthrough` |
| IOMMU/VFIO | GPU 直通时需要 `intel_iommu=on iommu=pt`(AMD 对应 `amd_iommu=on`)，并加载 `vfio_pci`/`vfio_iommu_type1` |
| hugepages | 性能可选；GPU VM 可能预留 1Gi hugepages(实测 GPU 节点有 72Gi 1Gi hugepage) |
| cgroup | 建议 cgroup v2；Ubuntu 24.04 + kubespray 默认 |
| 设备权限 | `/dev/kvm` 由 KubeVirt device plugin 分配给 virt-launcher；Pod 内以 `qemu` 用户访问 |

### 4.3 Kubernetes 侧需要哪些 Operator/组件

| 组件 | 是否必需 | 作用 | 实测版本 |
|---|---|---|---|
| KubeVirt | 必需 | VM/VMI 控制面 + 节点代理 | v1.9.1 |
| CDI | 必需(用 DataVolume/镜像导入) | 镜像导入/克隆/上传、DataVolume | v1.65.0 |
| Multus | underlay/多网卡场景必需 | NAD CRD + 附加接口 | 由 CNAO 管理 |
| CNAO | underlay bridge 场景必需 | linuxBridge(`cnv-bridge`)、bridge-marker、kubemacpool | v0.103.0 |
| nmstate | underlay bridge 场景必需 | NNCP/NNS，创建 `br0` | v0.87.0 |
| SR-IOV Operator | RDMA/SR-IOV 场景 | VF、device plugin、NAD 资源 | operator v1.6.0 / device plugin v3.10.0 |
| GPU Operator | GPU 直通场景 | 驱动、device plugin、`vfio-gpu` 资源 | MetaX 0.15.3 |
| Ceph/Rook CSI | VM 磁盘/快照 | RBD 块存储、VolumeSnapshot | Rook/Ceph(随环境) |
| IPAM 控制器 | 可选(本环境使用) | 分配 VM IP/MAC、创建 NAD/IPRequest | `cubestack-ipam` v0.5.0 |
| kubevirt-manager | 可选 | Web UI | nightly(建议生产固定版本) |
| Calico/kube-proxy/CoreDNS | K8s 基座 | Pod 网络/服务 | 随 K8s |

### 4.4 推荐安装顺序

```text
1. OS 基线
   - 内核/KVM 模块、/dev/kvm、IOMMU(如需要)、hugepages(如需要)
   - NetworkManager(如使用 nmstate) + kubespray 同款 unmanaged 配置
   - 不安装 libvirt/qemu
2. K8s 基座
   - containerd、Calico、kube-proxy、CoreDNS、CSI(Ceph RBD)
3. Multus
   - 决定模型 A(CNAO 托管)或模型 B(外部 Multus)
4. CNAO
   - 模型 A: multus + linuxBridge + kubeMacPool
   - 模型 B: 仅 linuxBridge(复用外部 Multus)
5. nmstate
   - NMState CR + 每节点 NNCP 创建 br0
6. KubeVirt
   - virt-operator + KubeVirt CR(feature gates)
7. CDI
   - cdi-operator + CDI CR；导入黄金镜像
8. 加速/直通
   - SR-IOV Operator + policies + NAD
   - GPU Operator + device plugin
9. 平台增强(可选)
   - IPAM/NAD 注入控制器、kubevirt-manager
10. VM/VMPool
   - 先创建 golden image PVC/DataVolume，再创建 VM/VMPool
```

> 顺序原则：**网络/存储/设备先就绪，再创建 VM**；否则 VMI 会 Pending 或 virt-launcher 起不来。

---

## 5. 部署示例（脱敏）

> 以下 YAML 只展示结构，地址/节点名/资源名均为占位符，不代表任何真实环境。

### 5.1 KubeVirt CR

```yaml
apiVersion: kubevirt.io/v1
kind: KubeVirt
metadata:
  name: kubevirt
  namespace: kubevirt
spec:
  imagePullPolicy: IfNotPresent
  configuration:
    developerConfiguration:
      featureGates:
      - HostDevices
      - Snapshot
      - VMPool
      - CPUManager
      - EnableVirtioFsStorageVolumes
    permittedHostDevices:
      pciHostDevices:
      - resourceName: <gpu-resource-name>
        pciVendorSelector: <vendor:device>
        externalResourceProvider: true
```

### 5.2 CDI CR

```yaml
apiVersion: cdi.kubevirt.io/v1beta1
kind: CDI
metadata:
  name: cdi
spec:
  config:
    featureGates:
    - HonorWaitForFirstConsumer
    - WebhookPvcRendering
  imagePullPolicy: IfNotPresent
  infra:
    nodeSelector:
      kubernetes.io/os: linux
  workload:
    nodeSelector:
      kubernetes.io/os: linux
```

### 5.3 CNAO CR

模型 A(CNAO 托管 Multus)：

```yaml
apiVersion: networkaddonsoperator.network.kubevirt.io/v1
kind: NetworkAddonsConfig
metadata:
  name: cluster
spec:
  multus: {}
  linuxBridge: {}
  kubeMacPool: {}
```

模型 B(外部 Multus，只开 linuxBridge)：

```yaml
apiVersion: networkaddonsoperator.network.kubevirt.io/v1
kind: NetworkAddonsConfig
metadata:
  name: cluster
spec:
  linuxBridge: {}
```

### 5.4 nmstate CR + NNCP

```yaml
apiVersion: nmstate.io/v1
kind: NMState
metadata:
  name: nmstate
spec:
  nodeSelector:
    <vm-host-label>: "true"
```

NNCP 模板(每节点一份，`<node>`/`<uplink>`/`<bridge>` 等为占位符)：

```yaml
apiVersion: nmstate.io/v1
kind: NodeNetworkConfigurationPolicy
metadata:
  name: <bridge>-<node>
spec:
  maxUnavailable: 1
  nodeSelector:
    kubernetes.io/hostname: <node>
  desiredState:
    dns-resolver:
      config:
        search: []
        server: [<dns-servers>]          # 不需要改 DNS 时整段省略
    interfaces:
    - name: <bridge>
      type: linux-bridge
      state: up
      copy-mac-from: <uplink>
      ipv4:
        enabled: true
        dhcp: false
        auto-dns: false
        address:
        - ip: <node-ip>
          prefix-length: <prefix>
      ipv6:
        enabled: false
      bridge:
        options:
          stp:
            enabled: false
        port:
        - name: <uplink>
    - name: <uplink>
      type: ethernet
      state: up
      ipv4:
        enabled: false
        auto-dns: false
      ipv6:
        enabled: false
    routes:
      config:
      - destination: 0.0.0.0/0
        next-hop-address: <gateway>
        next-hop-interface: <bridge>
```

> 这是节点主网络迁移操作：应用前必须备份 netplan/NetworkManager 状态，并准备节点侧回滚看门狗；一次只改一台节点。

### 5.5 underlay NAD

```yaml
apiVersion: k8s.cni.cncf.io/v1
kind: NetworkAttachmentDefinition
metadata:
  name: vm-underlay
  namespace: default
spec:
  config: |
    {
      "cniVersion": "0.3.1",
      "name": "vm-underlay",
      "type": "cnv-bridge",
      "bridge": "<bridge>",
      "macspoofchk": true,
      "vlan": 0,
      "ipam": {
        "type": "static",
        "addresses": [{"address": "<vm-ip>/<prefix>", "gateway": "<gateway>"}],
        "routes": [{"dst": "0.0.0.0/0"}]
      }
    }
```

### 5.6 VM 示例

```yaml
apiVersion: kubevirt.io/v1
kind: VirtualMachine
metadata:
  name: vm-app-1
  namespace: default
spec:
  runStrategy: Always
  template:
    metadata:
      labels:
        kubevirt.io/domain: vm-app-1
    spec:
      architecture: amd64
      domain:
        cpu:
          cores: 4
          model: host-passthrough
        machine:
          type: q35
        firmware:
          bootloader:
            efi:
              secureBoot: false
        devices:
          autoattachPodInterface: false
          disks:
          - name: rootdisk
            disk:
              bus: virtio
            bootOrder: 1
          interfaces:
          - name: underlay
            bridge: {}
        resources:
          requests:
            memory: 8Gi
      networks:
      - name: underlay
        multus:
          networkName: default/vm-underlay
      volumes:
      - name: rootdisk
        persistentVolumeClaim:
          claimName: vm-app-1-rootdisk
```

### 5.7 VMPool 示例

```yaml
apiVersion: pool.kubevirt.io/v1beta1
kind: VirtualMachinePool
metadata:
  name: vm-pool
spec:
  replicas: 3
  selector:
    matchLabels:
      app: vm-pool
  virtualMachineTemplate:
    metadata:
      labels:
        app: vm-pool
    spec:
      dataVolumeTemplates:
      - metadata:
          name: rootdisk
        spec:
          source:
            pvc:
              name: <golden-image-pvc>
              namespace: default
          storage:
            accessModes: [ReadWriteMany]
            volumeMode: Block
            storageClassName: <storage-class>
            resources:
              requests:
                storage: 80Gi
      runStrategy: Always
      template:
        spec:
          domain:
            cpu:
              cores: 8
            devices:
              disks:
              - name: rootdisk
                disk:
                  bus: virtio
            resources:
              requests:
                memory: 24Gi
          nodeSelector:
            <vm-host-label>: "true"
          volumes:
          - name: rootdisk
            dataVolume:
              name: rootdisk
```

### 5.8 GPU 直通 VM 片段

```yaml
domain:
  devices:
    hostDevices:
    - name: gpu1
      deviceName: <gpu-resource-name>
```

要求：

- KubeVirt CR 开启 `HostDevices`；
- `permittedHostDevices` 配置了对应 PCI 设备；
- GPU Operator/device plugin 已广告 `metax-tech.com/vfio-gpu`(本环境)；
- 宿主机开启 IOMMU，设备由 vfio-pci 接管；
- 该 VM 通常不可 live migrate。

### 5.9 SR-IOV VM 片段

```yaml
domain:
  devices:
    interfaces:
    - name: underlay
      bridge: {}
    - name: roce
      sriov: {}
  resources:
    limits:
      <sriov-resource>: "1"
networks:
- name: underlay
  multus:
    networkName: default/<underlay-nad>
- name: roce
  multus:
    networkName: default/<sriov-nad>
```

要求：

- SR-IOV Operator 已创建 VF；
- NAD 的 `resourceName` 注解指向对应 VF 资源；
- 宿主机 IOMMU/VFIO 配置正确(vfio-pci 模式)；
- guest 内需要 `rdma-core`/`ibverbs-utils`/`perftest`(镜像内安装，不是宿主机)。

### 5.10 DataVolume/黄金镜像

```yaml
apiVersion: cdi.kubevirt.io/v1beta1
kind: DataVolume
metadata:
  name: vm-app-1-rootdisk
spec:
  source:
    pvc:
      name: <golden-image-pvc>
      namespace: default
  storage:
    storageClassName: <storage-class>
    accessModes: [ReadWriteMany]
    volumeMode: Block
    resources:
      requests:
        storage: 80Gi
```

CDI 支持的 source：`pvc`、`http`、`upload`、`blank`、`registry`。实测环境四种都用到了。

### 5.11 验证命令

```bash
# KubeVirt 控制面
kubectl get kubevirt -A
kubectl -n kubevirt get pods -o wide
kubectl -n kubevirt get deploy

# 节点能力
kubectl get nodes -l kubevirt.io/schedulable=true
kubectl get nodes -o custom-columns=NAME:.metadata.name,KVM:.status.allocatable.devices\.kubevirt\.io/kvm,BRIDGE:.status.allocatable.bridge\.network\.kubevirt\.io/br0

# VM/VMI/VMPool
kubectl get vm -A
kubectl get vmi -A
kubectl get vmpool -A

# 存储
kubectl get dv -A
kubectl get pvc -A
kubectl get sc
kubectl get volumesnapshotclass

# 网络
kubectl get nncp
kubectl get nns
kubectl get network-attachment-definitions -A

# 证明 libvirt/qemu 在 Pod 内（把 <ns>/<pod> 换成实际 virt-launcher Pod）
kubectl -n <ns> exec <virt-launcher-pod> -- ps -ef | grep -E 'virtqemud|qemu-kvm'
kubectl -n <ns> exec <virt-launcher-pod> -- ls -l /dev/kvm
```

---

## 6. 实测环境分析（已脱敏）

### 6.1 节点与基座

| 项 | 实测 |
|---|---|
| 节点数/角色 | 4 个节点，均为 control-plane+worker 合一 |
| OS | Ubuntu 22.04.5 LTS |
| 内核 | 5.15.0-119-generic |
| Kubernetes | v1.35.4 |
| 容器运行时 | containerd 2.3.5 |
| CNI | Calico(IPIP CrossSubnet) |
| 存储 | Rook Ceph RBD CSI |

> 生产建议把 VM 宿主与 K8s 控制面解耦，使用专用 worker/VM 宿主；实测环境为合一节点，便于小规模验证，但不适合作为大规模生产拓扑模板。

### 6.2 KubeVirt 相关组件与版本

| 组件 | 实测版本/形态 |
|---|---|
| KubeVirt | v1.9.1；virt-operator/virt-api/virt-controller/virt-exportproxy 各 2 副本 |
| CDI | v1.65.0；cdi-operator/apiserver/controller/uploadproxy 各 1 副本 |
| CNAO | v0.103.0；Multus + linuxBridge + kubeMacPool |
| nmstate | v0.87.0；operator/handler/webhook/metrics/cert-manager |
| SR-IOV Operator | v1.6.0；device plugin v3.10.0 |
| MetaX GPU Operator | 0.15.3；driver/maca/gpu-device/label |
| kubevirt-manager | nightly(可选 UI) |
| IPAM | `cubestack-ipam` v0.5.0(平台组件，可选) |
| KubeVirt 设备插件 | `devices.kubevirt.io/kvm|tun|vhost-net`，每节点 1k |
| bridge-marker | 广告 `bridge.network.kubevirt.io/br0` 等 |

### 6.3 VM/存储/网络/加速现状

| 项 | 实测 |
|---|---|
| VM | 约 32 台(含运行/停止) |
| 运行中 VMI | 约 25 台 |
| VMPool | 2 个 |
| Snapshot | 4 个成功快照；VolumeSnapshotClass 为 RBD CSI |
| VM 根盘 | 多为 Ceph RBD `ReadWriteMany` + Block，支持迁移 |
| 黄金镜像 | PVC 形式保存(Ubuntu 22.04/24.04/26.04、Windows、fnos 等) |
| underlay | 每节点 `br0`；NNCP 状态 `Available/SuccessfullyConfigured` |
| per-VM NAD | `type=cnv-bridge`，`bridge=br0`，静态 IPAM |
| IPAM | `cubestack-ipam` 创建 `IPRequest`/NAD，VM 通过 `ipam.cubestack.io/pool` 注解申请 |
| GPU 直通 | MetaX `metax-tech.com/vfio-gpu`，GPU 节点 8 个资源；KubeVirt CR `permittedHostDevices` 配置了 MetaX PCI ID |
| SR-IOV | Mellanox `mellanox.com/roce_vf`/`mlx5_ib_vf`；IB/RoCE VF policy |
| 迁移 | 普通 VM `LiveMigratable=True`；GPU/SR-IOV VM 为 `False` |
| 节点标签 | `kubevirt.io/schedulable=true`、`kubevirt.io/cpumanager`、`kubevirt.io/subnet`、CPU model/feature 标签 |

### 6.4 节点 OS 包/模块证据

```text
network-manager 1.36.6 (active)
linux-modules-extra-5.15.0-119-generic (installed)
kvm_intel / vhost_net / tap (loaded)
vfio_pci / vfio_iommu_type1 / bridge / br_netfilter / tun (available)
/dev/kvm (root:kvm 660; Pod 内 qemu:qemu)
kernel cmdline: intel_iommu=on iommu=pt
CNI bins: bridge / cnv-bridge / macvlan / multus-shim
libvirt* / qemu* / virtinst*: none
virsh / virt-install / qemu-kvm / qemu-img: absent
libvirtd: inactive
```

### 6.5 发现的问题/技术债

| # | 观察 | 建议 |
|---|---|---|
| 1 | KubeVirt v1.9.1、CDI v1.65.0、CNAO v0.103.0、nmstate v0.87.0，低于当前仓库计划的 v1.10.0/v1.67.0/v0.104.0/v0.87.3 | 升级前先做兼容性验证；按 KubeVirt/CDI/CNAO/nmstate 的顺序滚动升级 |
| 2 | CNAO 托管 Multus(模型 A) | 不要同时再装独立 Multus；若切换到模型 B，必须先转移 owner 并清理 |
| 3 | 存在 `Ignored/NoMatchingNode` 的 NNCP | 清理失效策略，避免误判网络状态 |
| 4 | 部分节点存在 `virbr0`，bridge-marker 也会广告 | 若业务不使用，清理 `virbr0`，避免 VM 误连到非 underlay 网桥 |
| 5 | `kubevirt-manager` 使用 nightly | 生产改为固定版本/镜像 digest，避免 UI 漂移 |
| 6 | 宿主机无 `virtctl` | 在运维机安装 `virtctl` 或统一用 `kubectl` 子资源 |
| 7 | GPU/SR-IOV VM 不可迁移 | 维护窗口按不可迁移 VM 处理；普通 VM 可迁移 |
| 8 | VM 根盘混用 RWX/RWO | 需要迁移的 VM 统一用 RWX/迁移感知存储；黄金镜像可用 RWO immediate |
| 9 | Snapshot 依赖 VolumeSnapshotClass | 升级/迁移存储时确认快照类仍可用 |
| 10 | virt-handler 特权 + hostPID | 限制节点访问，审计 RBAC；不要把不可信工作负载放到 VM 宿主 |

---

## 7. 风险与最佳实践

### 7.1 宿主机

1. **不要在 K8s 节点安装 libvirt/qemu**；只装 KVM 模块和 NetworkManager(nmstate 场景)。
2. **VM 节点如果是 VM**：外层宿主机必须开启 nested KVM，guest CPU 用 `host-passthrough`；否则 `/dev/kvm` 不存在。
3. **IOMMU/VFIO**：GPU 直通前确认 `intel_iommu=on iommu=pt`、`vfio_pci`/`vfio_iommu_type1` 可用，设备已绑定 vfio-pci。
4. **hugepages**：需要性能优化时预留 1Gi/2Mi hugepages，并让 VM 的 resources 请求对应 hugepages。
5. **NetworkManager**：只装包不够；Ubuntu 默认 netplan renderer 是 systemd-networkd，需要切换到 NetworkManager，并写 kubespray 同款 `unmanaged-devices` 配置。
6. **NNCP 是主网络迁移**：备份 netplan/NM 状态、节点侧看门狗、一次一台、SSH/Node/API 三重检查；删除 NNCP 不会自动回滚。

### 7.2 Kubernetes/Operator

1. **CNAO 与 Multus 只能有一个 owner**：模型 A 或 B，二选一。
2. **KubeVirt/CDI/CNAO/nmstate 版本要配套**：升级前查兼容矩阵；先升级控制面，再升级 VM 池/负载。
3. **VM 宿主标签**：用 `kubevirt.io/schedulable=true` 之外，建议再加平台自己的 `cubestack.io/vm-host=true` 之类的标签，供 VMPool/VM nodeSelector 使用。
4. **CDI 与存储**：DataVolume 的 `storageClassName`/`accessModes`/`volumeMode` 必须与 CSI 能力匹配；RWX block 才能支持迁移。
5. **Snapshot**：确认 VolumeSnapshotClass、CSI snapshotter、快照一致性；数据库类 VM 需要应用一致性快照。
6. **SR-IOV**：VF 数量、PF 名称、resourceName、NAD 注解必须一致；VF 被占用会导致 VM Pending。
7. **GPU**：`permittedHostDevices` 的 PCI ID 与 GPU Operator 的 resourceName 必须一致；GPU VM 不可迁移。
8. **IPAM**：静态 NAD 的 IP 不能冲突；IPAM 控制器与 VM 生命周期/回收要一致，避免 IP 泄漏。
9. **安全**：virt-handler 特权、CDI uploadproxy、kubevirt-manager UI 都要限制访问；镜像使用 digest 固定。

### 7.3 监控与运维

- 采集 KubeVirt metrics：`kubevirt-prometheus-metrics` Service、virt-handler/virt-api metrics；
- 监控 VMI phase、virt-launcher 重启、DataVolume 失败、NNCP Available、SR-IOV VF 使用率；
- 为 VM 宿主设置专用节点标签/污点，避免普通 Pod 抢占 CPU/内存；
- 对不可迁移 VM(GPU/SR-IOV)制定停机维护窗口；
- 定期清理失效 NNCP、孤立 NAD、未使用 DataVolume/PVC 和快照。

---

## 8. 运维命令速查

```bash
# 版本/状态
kubectl get kubevirt -A -o yaml
kubectl -n kubevirt get pods
kubectl get vmi -A -o wide
kubectl get vm -A
kubectl get vmpool -A

# 存储
kubectl get dv -A
kubectl get pvc -A
kubectl get volumesnapshotclass

# 网络
kubectl get nncp
kubectl get nns
kubectl get network-attachment-definitions -A
kubectl get sriovnetworknodepolicy -n sriov-network-operator
kubectl get sriovnetwork -n sriov-network-operator

# 节点能力
kubectl get nodes -l kubevirt.io/schedulable=true
kubectl get nodes -o custom-columns=NAME:.metadata.name,KVM:.status.allocatable.devices\.kubevirt\.io/kvm,VHOST:.status.allocatable.devices\.kubevirt\.io/vhost-net,GPU:.status.allocatable.metax-tech\.com/vfio-gpu,SRIOV:.status.allocatable.mellanox\.com/roce_vf

# virt-launcher 内部
kubectl -n <ns> get pods -l kubevirt.io=virt-launcher
kubectl -n <ns> exec <pod> -- ps -ef | grep -E 'virtqemud|qemu-kvm'
kubectl -n <ns> exec <pod> -- ls -l /dev/kvm
```

---

## 9. 参考

- KubeVirt 官方文档：`https://kubevirt.io/user-guide/`
- KubeVirt 架构：`https://github.com/kubevirt/kubevirt/blob/main/docs/architecture.md`
- CDI 文档：`https://github.com/kubevirt/containerized-data-importer`
- CNAO 文档：`https://github.com/kubevirt/cluster-network-addons-operator`
- kubernetes-nmstate：`https://github.com/nmstate/kubernetes-nmstate`
- SR-IOV Network Operator：`https://github.com/k8snetworkplumbingwg/sriov-network-operator`
- Multus CNI：`https://github.com/k8snetworkplumbingwg/multus-cni`

---

## 附录 A：OS 包清单（按角色）

### A.1 K8s VM 宿主节点

```text
必需/按需:
  linux-modules-extra-$(uname -r)   # 模块缺失时
  network-manager                   # nmstate 场景
  conntrack socat ebtables ipset iptables nftables iproute2 kmod ethtool
  curl ca-certificates openssl chrony

可选:
  bridge-utils                      # 非必需
  dnsmasq-base                      # NM 共享连接才需要

禁止:
  libvirt-daemon-system libvirt-clients virtinst qemu-kvm qemu-utils
  libguestfs-tools cloud-init(节点不需要)
```

### A.2 测试环境物理宿主机(用 libvirt 创建 K8s 节点 VM)

```text
qemu-kvm libvirt-daemon-system libvirt-clients virtinst qemu-utils
libguestfs-tools cloud-init dnsmasq(NAT 模式)
```

### A.3 GPU/SR-IOV 额外要求

```text
GPU:  IOMMU cmdline + vfio_pci/vfio_iommu_type1 + linux-modules-extra
SR-IOV: 支持 VF 的网卡/firmware + SR-IOV Operator(不要求宿主用户态包)
```

---

## 附录 B：组件速查表

| 层 | 组件 | 是否 KubeVirt 核心 | 作用 |
|---|---|---|---|
| 控制面 | virt-operator | 是 | 调谐 KubeVirt CR，部署 operands |
| 控制面 | virt-api | 是 | API/子资源/admission |
| 控制面 | virt-controller | 是 | VM/VMI/VMPool/迁移控制器 |
| 节点 | virt-handler | 是 | 节点代理/设备插件/labeller |
| 数据面 | virt-launcher | 是 | 每 VM 一个 Pod，内含 libvirt/qemu |
| 存储 | CDI | 常用 | DataVolume 导入/克隆/上传 |
| 网络 | Multus | underlay 常用 | NAD/多网卡 |
| 网络 | CNAO | underlay 常用 | linuxBridge/bridge-marker/kubemacpool |
| 网络 | nmstate | underlay 常用 | NNCP/NNS 创建 br0 |
| 网络 | SR-IOV Operator | 可选 | VF/device plugin |
| 加速 | GPU Operator | 可选 | GPU 驱动/device plugin |
| UI | kubevirt-manager | 可选 | Web 管理界面 |
| IPAM | cubestack-ipam | 可选(平台) | VM IP/MAC/NAD 自动化 |
