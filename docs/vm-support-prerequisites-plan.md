# VM 支持前置能力实施方案（讨论稿）

> **状态**：讨论稿，未实施；用于评审，不含代码改动。2026-12-17 根据一套运行中 KubeVirt 集群的只读分析重构。
>
> **脱敏**：本文不记录真实节点 IP、登录用户名、密码或口令哈希；示例使用 `<placeholder>` 或 RFC 5737 文档地址。
>
> **配套文档**：KubeVirt 架构、原理、组件和实测细节见 `docs/kubevirt-architecture-and-deployment.md`。本文只回答“谁负责做什么、做到什么程度”。

---

## 0. 一页结论

| 层 | 谁负责 | 需要做什么 | 不需要做什么 |
|---|---|---|---|
| **操作系统** | OS/基础设施团队 | KVM 内核能力、`/dev/kvm`、`linux-modules-extra`(按需)、NetworkManager(nmstate 场景)、netplan renderer；不装 libvirt/qemu | 不装 libvirt/qemu/virtinst；不跑宿主 libvirtd |
| **Kubernetes** | installer/K8s 平台团队 | `VM_SUPPORT_ENABLED` 开关、选节点/label、CNAO、kubernetes-nmstate、NNCP、共享 NAD、verify、离线 pin | 不装 KubeVirt/CDI；不创建 per-VM NAD/IPAM(平台控制器负责) |
| **cubestack-operator** | operator/平台团队 | 启用 KubeVirt/CDI 组件、feature gates、VMEnvironment、VM/DataVolume/VMPool/Snapshot、label 调度契约 | 不装 NetworkManager、不装 CNAO/nmstate、不 `modprobe`、不改 netplan |

**关键结论**：

1. **K8s 节点不需要 libvirt/qemu 包**。`virt-launcher` Pod 内自带 `virtqemud`/`qemu-kvm`；宿主机只提供 KVM 内核能力和设备节点。
2. **只装 NetworkManager 不够**：Ubuntu 默认 netplan renderer 是 systemd-networkd，必须切到 NetworkManager，NNCP 才能生效。
3. **CNAO 与 Multus 只能有一个 owner**：模型 B(复用 installer Multus)或模型 A(CNAO 托管 Multus)，二选一。
4. **per-VM NAD/IPAM 归平台控制器**（实测为 `cubestack-ipam`）；installer 只创建/校验共享 NAD。
5. **实测已验证组合**：Ubuntu 22.04/5.15、KubeVirt v1.9.1、CDI v1.65.0、CNAO v0.103.0、nmstate v0.87.0；升级到 v1.10/v1.67/v0.104/v0.87.3 需单独验证。

---

## 1. 目标、范围与验收

### 1.1 需求

来自 `suanova/cubestack#235` 和用户补充：

1. 增加一个默认关闭的“支持虚拟机”开关。
2. 打开后安装 CNAO(linuxBridge)和 kubernetes-nmstate。
3. 用户选择哪些节点跑虚拟机。
4. 给选中节点打 label、安装 NetworkManager，然后为每台节点创建 NNCP，使 underlay VM 能通过 `cnv-bridge` NAD 接入宿主机网桥。
5. 默认安装不包含 CNAO/nmstate/NetworkManager/label/NNCP。
6. 离线安装只使用发布树/mirror catalog 中已发布的镜像名。

### 1.2 范围

**本 Story 负责**：

- installer 的 VM 支持开关、节点选择、节点 label。
- OS 预检：KVM/嵌套/NM/网卡拓扑。
- NetworkManager 安装、unmanaged 配置、netplan renderer 切换。
- CNAO(linuxBridge；可选 CNAO 托管 Multus)。
- kubernetes-nmstate + NNCP。
- 共享 `cnv-bridge` NAD / 平台 per-VM NAD 校验。
- verify 模块、离线镜像 pin、文档。

**本 Story 不负责**：

- KubeVirt/CDI/VMEnvironment 的实现和 VM 生命周期(operator 团队)。
- per-VM IPAM/NAD 的分配(平台 IPAM 控制器)。
- GPU/SR-IOV Operator 的安装和 VM 直通配置(对应 Operator/平台团队)。
- 具体业务 underlay 的 IP/网关规划(环境提供方)。

### 1.3 验收矩阵

| # | 验收项 | 判定方式 |
|---|---|---|
| A1 | 默认安装无 CNAO/nmstate/NM/label/NNCP | `VM_SUPPORT_ENABLED=false` 时模块不进入计划；集群无对应 namespace/label |
| A2 | opt-in 后 CNAO Ready | `NetworkAddonsConfig/cluster` Available=True；linuxBridge/bridge-marker Ready；节点有 `/opt/cni/bin/cnv-bridge` |
| A3 | opt-in 后 nmstate Ready | `NMState/nmstate` Ready；每台 VM 宿主有 handler Pod 和 `NodeNetworkState` |
| A4 | 选中节点 label 正确 | `kubectl get nodes -l <vm-host-label>=true` 与 `VM_HOSTS` 一致 |
| A5 | 选中节点 NetworkManager 正常 | `systemctl is-active NetworkManager`；目标 uplink 可见 |
| A6 | 每台 VM 宿主 NNCP Available | NNCP condition Available=True；enactment reason=SuccessfullyConfigured |
| A7 | 节点仍可用 | 原 IP SSH 可达、Node Ready、默认路由经 `br0`、API 可达 |
| A8 | 能创建 `cnv-bridge` NAD | verify apply NAD 成功并可读回 |
| A9 | 测试 NNCP 到 Available | `dummy + linux-bridge` 测试策略可用/可清理 |
| A10 | 离线只用已发布镜像 | 无 `ImagePullBackOff`；Pod 镜像前缀为 `REG_BASE`；无 `quay.io`/`ghcr.io` 直拉 |
| A11 | 不产生双 Multus owner | 模型 B：独立 Multus 存在且 CNAO 不建 multus；模型 A：只有 CNAO 管理的 multus |
| A12 | K8s 节点不装 libvirt/qemu | `dpkg -l` 无 libvirt/qemu/virtinst；`virsh`/`virt-install`/`qemu-kvm` 不存在；`libvirtd` inactive |
| A13 | KVM 设备资源可分配 | 每台 VM 宿主 `/dev/kvm` 存在；`devices.kubevirt.io/kvm|tun|vhost-net` 非零 |
| A14 | per-VM NAD/IPAM 边界 | 平台 IPAM 存在时，NAD 为 `cnv-bridge`+静态 IPAM，ownerReference 指向平台对象；installer 不覆盖 |
| A15 | 存储/快照口径 | StorageClass 支持所需 accessModes/volumeMode；启用 Snapshot 时 VolumeSnapshotClass 可用 |
| A16 | GPU/SR-IOV 可选口径 | 资源可分配、VM 可启动；GPU/SR-IOV VM 明确标记不可热迁移 |

---

## 2. 现状 vs 目标 vs Gap

| 能力 | 实测现状 | 目标 | Gap | 负责 |
|---|---|---|---|---|
| 节点 OS | Ubuntu 22.04.5/5.15；NM active；无 libvirt/qemu | 22.04/24.04 均可；installer 自动预检和准备 | 预检、NM 安装、renderer 切换、NNCP 自动化 | OS + installer |
| Multus | CNAO 托管(模型 A) | 默认模型 B(复用现有 Multus)，可选模型 A | 模式开关、owner 守卫、模型 A 镜像 pin | installer |
| CNAO | v0.103.0，模型 A | installer 模块默认模型 B | 模块、manifest、离线镜像、verify | installer |
| nmstate | v0.87.0，每节点 br0 NNCP | installer 模块 + NNCP 自动化 | 模块、manifest、NNCP 生成/回滚 | installer |
| KubeVirt/CDI | v1.9.1/v1.65.0 已在运行 | operator catalog 启用 + feature gates | installer 开关联动、gates、版本升级验证 | operator |
| per-VM NAD/IPAM | `cubestack-ipam` 创建 NAD/IPRequest | 平台控制器继续负责 | 明确边界、verify 校验、不重复管理 | 平台/operator |
| GPU/SR-IOV | MetaX GPU、RoCE/IB VF 在用 | 本 Story 只做 OS/资源预检和文档 | 验收口径、不可迁移说明 | operator/厂商 |
| 存储/快照 | RBD RWX Block + VolumeSnapshotClass | verify 检查 | accessModes/volumeMode/快照类检查 | installer/storage |
| 离线镜像 | 只有 KubeVirt/CDI 的 catalog | 增加 CNAO/nmstate pin | mirror/base/release 联动 | installer/release |
| 文档/测试 | 计划/分析文档已有 | 支持矩阵、运维手册、回归 | 测试补齐、文档同步 | installer |

---

## 3. 责任分工总表

### 3.1 RACI

| 工作项 | OS/基础设施 | installer/K8s | operator/平台 | 验收 |
|---|---|---|---|---|
| KVM/BIOS/nested | **R/A** | C | I | `/dev/kvm`、`vmx/svm`、nested |
| `linux-modules-extra` | **R/A** | C | I | `modprobe kvm_intel` 成功 |
| NetworkManager/netplan | **R/A** | C | I | NM active、renderer=NM、SSH 正常 |
| 节点选择/label | C | **R/A** | C | 标签与 VM_HOSTS 一致 |
| CNAO/Multus 模型 | I | **R/A** | C | CR Available、无双 owner |
| nmstate/NNCP | C | **R/A** | C | NNCP Available、节点可达 |
| per-VM NAD/IPAM | I | C | **R/A** | NAD ownerReference/静态 IPAM |
| KubeVirt/CDI/VMEnv | I | C | **R/A** | KubeVirt Available、VM 可启动 |
| GPU/SR-IOV | C | I | **R/A** | 资源可分配、VM 启动 |
| 存储/快照 | C | C | **R/A** | SC/快照类可用 |
| 离线发布 | I | **R/A** | C | 无上游直拉 |
| 安全/PSA/RBAC | C | C | **R/A** | VM namespace privileged、最小权限 |

> R=负责执行，A=最终负责，C=需要协作，I=知会。

### 3.2 推荐交付顺序

```text
OS 基线 → K8s 基座 → Multus/CNAO → nmstate/NNCP
       → KubeVirt/CDI → per-VM IPAM/NAD → GPU/SR-IOV(可选) → VM/VMPool
```

顺序原则：**网络/存储/设备先就绪，再创建 VM**；否则 VMI Pending 或 virt-launcher 起不来。

### 3.3 需要评审确认的点

| # | 待确认 | 建议 |
|---|---|---|
| Q1 | Multus 归属 | 默认 B(复用现有 Multus)；可选 A(CNAO 托管) |
| Q2 | 版本 pin | 优先实测组合：CNAO v0.103.0/nmstate v0.87.0/KubeVirt v1.9.1/CDI v1.65.0 |
| Q3 | OS 支持范围 | Ubuntu 22.04 + 24.04；其它发行版单独验证 |
| Q4 | 是否允许选 control-plane | 默认拒绝；显式 `VM_HOST_ALLOW_CONTROL_PLANE=true` 才允许 |
| Q5 | 网桥/underlay 约束 | 统一 `br0`；单默认路由 + 普通以太网口 + 静态 IPv4 |
| Q6 | per-VM NAD/IPAM | 平台 IPAM 控制器负责；installer 只校验/共享 NAD |
| Q7 | GPU/SR-IOV 范围 | 本 Story 只做预检/验收口径，安装由对应 Operator 负责 |
| Q8 | 离线包 | `vm-support` 放 `base-runtime` 必选(镜像常备，默认不安装) |

---

## 4. 操作系统层（OS/基础设施团队）

### 4.1 结论

**K8s 节点不需要 libvirt/qemu 包。** 只需要 KVM 内核能力、NetworkManager(nmstate 场景)，以及少量基础包。`virt-launcher` Pod 自带 `virtqemud`/`qemu-kvm`，宿主机 libvirt/qemu 不参与 KubeVirt 运行。

### 4.2 操作系统需要安装哪些包（必需/按需）

| 包 | 何时需要 | 用途 |
|---|---|---|
| `linux-modules-extra-$(uname -r)` | `modprobe kvm_intel`/`kvm_amd` 失败时 | 提供 `kvm_intel`/`kvm_amd`、`vfio_pci`、`vhost_net` 等模块 |
| `network-manager` | 使用 nmstate/NNCP 创建 `br0` 时 | NetworkManager 服务 + `nmcli`；nmstate 执行后端 |
| `conntrack` | K8s 基座 | kube-proxy/kubeadm 依赖 |
| `socat` | K8s 基座 | kubeadm/端口转发 |
| `ebtables`/`ipset`/`iptables`/`nftables` | K8s 基座 | CNI/kube-proxy |
| `iproute2`/`kmod`/`ethtool` | K8s 基座 | 网络/模块/诊断 |
| `curl`/`ca-certificates`/`openssl` | 基座 | 证书/下载/探测 |

安装命令：

```bash
# 在线
sudo apt-get update
sudo apt-get install -y --no-install-recommends network-manager

# 仅当 modprobe 失败时
sudo apt-get install -y "linux-modules-extra-$(uname -r)"
```

### 4.3 可选，不是 KubeVirt 必需

| 包 | 说明 |
|---|---|
| `bridge-utils` | `brctl` 查看网桥；`ip link` 可替代，CNAO 不依赖 |
| `dnsmasq-base` | NM 共享连接/DHCP；静态 underlay 不需要 |
| `nmstate` CLI | Ubuntu 24.04 官方仓库没有该二进制包；备份/回滚用 `ip`/`nmcli` 即可 |
| `ethtool` | 诊断网卡；多数镜像已有 |

### 4.4 明确不要在 K8s 节点安装

```text
libvirt-daemon-system
libvirt-clients
virtinst
qemu-kvm
qemu-utils
libguestfs-tools
cloud-init(节点不需要；VM 内由镜像/cloud-init 提供)
```

这些只在“用 libvirt 创建测试集群节点的物理宿主机”上需要，与 KubeVirt 运行无关。装到 K8s 节点会启动 `libvirtd`、创建 `virbr0`，与 CNI/网桥配置冲突。

### 4.5 内核/BIOS/设备准备

| 项 | 要求 |
|---|---|
| CPU 虚拟化 | BIOS 开启 VT-x/AMD-V；`/proc/cpuinfo` 有 `vmx`/`svm` |
| KVM 模块 | `kvm` + `kvm_intel`/`kvm_amd` 可加载；`/dev/kvm` 存在 |
| 嵌套虚拟化 | 如果 K8s 节点本身是 VM，**外层物理宿主机**必须开启 nested KVM，guest CPU 用 `host-passthrough` |
| IOMMU/VFIO | GPU 直通时需要 `intel_iommu=on iommu=pt`(AMD `amd_iommu=on`)，并加载 `vfio_pci`/`vfio_iommu_type1` |
| hugepages | 性能可选；GPU VM 可能预留 1Gi hugepages |
| cgroup | 建议 cgroup v2；Ubuntu 24.04 + kubespray 默认 |
| 设备权限 | `/dev/kvm` 由 KubeVirt device plugin 分配给 virt-launcher；Pod 内以 `qemu` 用户访问 |

检查命令：

```bash
grep -m1 -oE 'vmx|svm' /proc/cpuinfo
ls -l /dev/kvm
modprobe kvm_intel || modprobe kvm_amd
cat /sys/module/kvm_intel/parameters/nested 2>/dev/null   # VM 节点要求 Y/1
modprobe vfio_pci vfio_iommu_type1 vhost_net
```

### 4.6 NetworkManager 与 netplan renderer

Ubuntu 默认 netplan renderer 是 `systemd-networkd`；只装 NetworkManager 并启动，NM 不会接管网卡，NNCP 会失败。OS/installer 必须完成：

1. 安装 `network-manager`。
2. 写 kubespray 同款 unmanaged 配置：

```bash
install -d -m 0755 /etc/NetworkManager/conf.d
cat > /etc/NetworkManager/conf.d/calico.conf <<'EOF'
[keyfile]
unmanaged-devices+=interface-name:cali*;interface-name:tunl*;interface-name:vxlan.calico;interface-name:vxlan-v6.calico
EOF
cat > /etc/NetworkManager/conf.d/k8s.conf <<'EOF'
[keyfile]
unmanaged-devices+=interface-name:kube-ipvs0;interface-name:nodelocaldns
EOF
```

3. 启动 NM：`systemctl enable --now NetworkManager`。
4. 把目标接口的 netplan renderer 切到 `NetworkManager`，`netplan generate && netplan apply`。
5. 立即验证 SSH/默认路由；失败则恢复 netplan 备份。

> 这是“节点主网络迁移”的前置；建议和 NNCP 一起走维护窗口 + 节点侧回滚看门狗。

### 4.7 离线 deb

```text
offline-files/os/vm-host/ubuntu-22.04/*.deb
offline-files/os/vm-host/ubuntu-24.04/*.deb
versions/os/vm-host-ubuntu-22.04.lock
versions/os/vm-host-ubuntu-24.04.lock
```

只对选中的 VM 宿主安装，**不要并进全局 OS lock**；`network-manager` 的依赖闭包必须完整，缺包 fail-closed。

### 4.8 实测节点证据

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

### 4.9 OS 验收清单

- [ ] `/proc/cpuinfo` 有 `vmx`/`svm`。
- [ ] `/dev/kvm` 存在；`modprobe kvm_intel`/`kvm_amd` 成功。
- [ ] VM 节点 nested=Y/1；物理机不要求。
- [ ] `systemctl is-active NetworkManager` = active。
- [ ] `systemd-networkd` 不再管理目标 uplink；renderer=NetworkManager。
- [ ] 无 `libvirt*`/`qemu*`/`virtinst*`；`virsh`/`virt-install`/`qemu-kvm` 不存在；`libvirtd` inactive。
- [ ] IOMMU/VFIO(如 GPU 直通)已配置。
- [ ] 离线 deb 依赖闭包完整。

---

## 5. Kubernetes 层（installer/K8s 平台团队）

### 5.1 组件总表

| 组件 | 是否必需 | 作用 | 实测版本 | 归属 |
|---|---|---|---|---|
| KubeVirt | 必需 | VM/VMI 控制面 + 节点代理 | v1.9.1 | operator |
| CDI | 必需(DataVolume/镜像导入) | 导入/克隆/上传、DataVolume | v1.65.0 | operator |
| Multus | underlay/多网卡场景 | NAD CRD + 附加接口 | 由 CNAO 管理 | installer |
| CNAO | underlay bridge 场景 | linuxBridge(`cnv-bridge`)、bridge-marker、kubemacpool | v0.103.0 | installer |
| nmstate | underlay bridge 场景 | NNCP/NNS，创建 `br0` | v0.87.0 | installer |
| SR-IOV Operator | RDMA/SR-IOV 场景 | VF、device plugin、NAD 资源 | v1.6.0 / device plugin v3.10.0 | 厂商/平台 |
| GPU Operator | GPU 直通场景 | 驱动、device plugin、`vfio-gpu` 资源 | MetaX 0.15.3 | 厂商/平台 |
| Ceph/Rook CSI | VM 磁盘/快照 | RBD 块存储、VolumeSnapshot | 随环境 | 存储 |
| IPAM 控制器 | 可选(本环境使用) | 分配 VM IP/MAC、创建 NAD/IPRequest | `cubestack-ipam` v0.5.0 | 平台 |
| kubevirt-manager | 可选 | Web UI | nightly(建议固定版本) | 可选 |
| Calico/kube-proxy/CoreDNS | K8s 基座 | Pod 网络/服务 | 随 K8s | K8s 基座 |

### 5.2 Multus 模型 A/B（必须二选一）

| 模型 | Multus owner | CNAO CR | 何时用 |
|---|---|---|---|
| **B(默认)** | installer `09_multus.sh` | `linuxBridge: {}` | 已有独立 Multus，最少改动 |
| **A** | CNAO | `multus: {}`, `linuxBridge: {}`, `kubeMacPool: {}` | 新建环境或希望 CNAO 统一管理；实测环境采用 |

规则：

- 模型 B：CNAO 不能写 `multus`；apply 后确认 CNAO namespace 没有 multus DS。
- 模型 A：必须先关闭 `09_multus.sh`；CNAO namespace 恰好一个 multus DS。
- 两种模型不能同时存在两个 Multus owner。

### 5.3 CNAO

安装顺序：

1. `namespace.yaml`。
2. `network-addons-config.crd.yaml`；等 CRD Established。
3. `operator.yaml`；等 `cluster-network-addons-operator` Ready。
4. 按模型 apply `NetworkAddonsConfig/cluster`。
5. 等 Available=True；检查 `/opt/cni/bin/cnv-bridge` 和 bridge-marker。

版本 pin：

- CNAO `v0.103.0`(实测)。
- `cni-default-plugins v1.5.1`(提供 `cnv-bridge`)。
- `bridge-marker 0.13.0`。
- 模型 A 额外需要 `multus-cni v4.3.0-thick`、`kubemacpool`(从 CNAO manifest env 读取 digest)。

### 5.4 kubernetes-nmstate + NNCP

1. 安装 nmstate operator(CRD/namespace/RBAC/operator)。
2. 创建 `NMState/nmstate`，`spec.nodeSelector` 指向 VM 宿主标签，避免无 NM 节点 CrashLoop。
3. 等 operator Ready；等每台 VM 宿主 handler Running。
4. 每台 VM 宿主生成一份 NNCP：`br0`、`copy-mac-from <uplink>`、静态 IP/网关/路由、可选 DNS。
5. 串行 apply；等 NNCP Available + enactment SuccessfullyConfigured；SSH/Node/API 健康检查。
6. 成功后取消节点侧看门狗；失败立即回滚。

NNCP 核心字段：

```yaml
spec:
  maxUnavailable: 1
  nodeSelector:
    kubernetes.io/hostname: <node>
  desiredState:
    interfaces:
    - name: br0
      type: linux-bridge
      state: up
      copy-mac-from: <uplink>
      ipv4:
        enabled: true
        dhcp: false
        auto-dns: false
        address: [{ip: <node-ip>, prefix-length: <prefix>}]
      ipv6: {enabled: false}
      bridge:
        options: {stp: {enabled: false}}
        port: [{name: <uplink>}]
    - name: <uplink>
      type: ethernet
      state: up
      ipv4: {enabled: false, auto-dns: false}
      ipv6: {enabled: false}
    routes:
      config:
      - {destination: 0.0.0.0/0, next-hop-address: <gateway>, next-hop-interface: br0}
```

### 5.5 per-VM NAD/IPAM 边界

- **平台 IPAM 控制器**(实测 `cubestack-ipam`)根据 VM 注解分配 IP/MAC，创建 `IPRequest` 和 per-VM `cnv-bridge` NAD。
- installer **不创建、不覆盖** per-VM NAD；只创建/校验共享 `cnv-bridge` NAD。
- 没有 IPAM 控制器时，共享 NAD 可用于 verify/兜底；正式 VM 的静态 IP 仍需平台方案。

### 5.6 存储与快照

- VM 根盘使用 CSI StorageClass；迁移场景需要 RWX/迁移感知存储。
- CDI DataVolume 支持 `pvc`/`http`/`upload`/`blank`。
- 快照需要 `VolumeSnapshotClass` + KubeVirt `Snapshot` gate。
- installer verify 检查 accessModes/volumeMode/快照类；不满足时明确报错，不静默降级。

### 5.7 SR-IOV / GPU（可选）

- SR-IOV：VF、device plugin、NAD 资源名一致；VM interface `sriov: {}` + 资源 limit。
- GPU：IOMMU/VFIO、GPU Operator、KubeVirt `HostDevices` + `permittedHostDevices`；VM `hostDevices`。
- GPU/SR-IOV VM 一般**不可热迁移**，维护窗口按停机处理。

### 5.8 推荐安装顺序

```text
1. OS 基线（KVM/NM/IOMMU/hugepages；不装 libvirt/qemu）
2. K8s 基座（containerd/Calico/kube-proxy/CoreDNS/CSI）
3. Multus（模型 A/B 决定 owner）
4. CNAO（linuxBridge；模型 A 含 multus+kubeMacPool）
5. nmstate（NMState CR + 每节点 NNCP）
6. KubeVirt（operator + CR + feature gates）
7. CDI（operator + CR + 黄金镜像）
8. SR-IOV / GPU（可选）
9. IPAM/NAD 控制器（可选）
10. VM/VMPool
```

### 5.9 K8s 验收清单

- [ ] `VM_SUPPORT_ENABLED=false` 时无 CNAO/nmstate/label/NNCP。
- [ ] CNAO Available；`/opt/cni/bin/cnv-bridge` 存在。
- [ ] nmstate handler 只在 VM 宿主运行；NNCP Available。
- [ ] 节点标签与 `VM_HOSTS` 一致。
- [ ] 无双 Multus owner。
- [ ] 共享 NAD 可创建；平台 per-VM NAD 未被覆盖。
- [ ] 离线无 `quay.io`/`ghcr.io` 直拉。
- [ ] verify A1–A16 通过。

---

## 6. cubestack-operator 层（operator/平台团队）

### 6.1 组件与 CR

| 组件 | 作用 | 现状/目标 |
|---|---|---|
| KubeVirt | VM/VMI 控制面 | 实测 v1.9.1；catalog v1.10.0 |
| CDI | DataVolume/镜像 | 实测 v1.65.0；catalog v1.67.0 |
| VMEnvironment | 渲染 VM 环境 | 平台控制器，要求 KubeVirt/DataVolume 可用 |
| VM/DataVolume/VMPool/Snapshot | VM 生命周期 | operator/平台负责 |
| MetaX/SR-IOV | GPU/VF 资源 | vendor/平台 Operator |

> catalog 侧的 VMEnvironment 控制器要求 KubeVirt >= v1.10.0；实测环境的平台控制器版本不同，接受 v1.9.1。升级/切换 operator 版本前，operator 团队需确认该下限。

### 6.2 KubeVirt feature gates

实测启用的 gate：

```text
HostDevices, Snapshot, VMPool, CPUManager, GPU, EnableVirtioFsStorageVolumes
Template 已禁用
```

operator 团队需要确认：

- 平台是否使用 **VMPool** → 开 `VMPool`。
- 平台是否使用 **Snapshot** → 开 `Snapshot` + VolumeSnapshotClass。
- 是否使用 **CPUManager/静态绑核** → 开 `CPUManager`。
- GPU 直通 → 开 `HostDevices` 并配 `permittedHostDevices`。

> catalog chart 默认只列 `HostDevices` + `EnableVirtioFsStorageVolumes`；如果平台需要 VMPool/Snapshot/CPUManager，必须通过 CR values 或 catalog 默认值补齐。

### 6.3 VMEnvironment 与 VM 生命周期

operator/平台团队负责：

1. 检测 KubeVirt/DataVolume 是否可用。
2. 创建 VM/VMI、DataVolume、VMPool、Snapshot。
3. 为 VM 选择节点：使用 installer 打的 `cubestack.io/vm-host=true` 或平台自己的 `kubevirt.io/subnet` 等标签。
4. 处理 VM 镜像/黄金镜像/克隆/快照。
5. 处理 VM 命名空间 PSA：virt-launcher 需要 privileged，命名空间不能是 restricted。

### 6.4 跨层契约

| 契约 | installer 提供 | operator 消费 |
|---|---|---|
| VM 宿主标签 | `cubestack.io/vm-host=true` | VM/VMPool nodeSelector |
| 网络 | `br0` + 共享/平台 NAD | VM interface `bridge`/`sriov` |
| 存储 | StorageClass/VolumeSnapshotClass | DataVolume/VM 磁盘/快照 |
| 设备 | KVM、GPU/VF 资源 | VM `hostDevices`/`sriov` |
| 版本 | CNAO/nmstate 已就绪 | KubeVirt/CDI 版本兼容 |

### 6.5 operator 不做什么

- 不装 NetworkManager、不装 deb、不 `modprobe`、不改 netplan。
- 不装 CNAO/nmstate；不创建 NNCP。
- 不覆盖平台 per-VM NAD/IPAM。
- 不把 KubeVirt 控制面绑死在 VM 宿主标签上(避免少节点集群卡住)。

### 6.6 operator 验收清单

- [ ] `VM_SUPPORT_ENABLED=true` 时 kubevirt/cdi 组件启用。
- [ ] 所需 feature gates 已配置。
- [ ] VM 能在带 `cubestack.io/vm-host=true` 的节点启动。
- [ ] VM 使用平台 NAD/StorageClass，VMI Running。
- [ ] GPU/SR-IOV VM 资源 limit 与 NAD 匹配。
- [ ] VM 命名空间 PSA 允许 virt-launcher。
- [ ] 快照/VMPool(如启用)可用。

### 6.7 跨仓交付物

| 仓库 | 文件 | 负责 | 内容 |
|---|---|---|---|
| cubestack-release | `modules/cubestack_operator.sh` | operator | `VM_SUPPORT_ENABLED=true` 时启用 kubevirt/cdi；补 feature gates(如需 VMPool/Snapshot/CPUManager) |
| cubestack-release | `config/groups.yaml`、`config/packages.yaml` | release | 增加 `vm-support` group；`base-runtime` 引入 |
| container-image-mirror | `images/virtualization.yaml`、`index.json` | installer/release | CNAO v0.103.0、cni-default-plugins v1.5.1、bridge-marker 0.13.0、nmstate v0.87.0 |
| cubestack-installer | `versions/base.yaml`、`versions/groups.yaml` | installer | 镜像 pin、`vm-support` group |
| cubestack-operator | `assets/components/25-kubevirt.yaml`、`26-cdi.yaml` | operator | 已有；按平台使用补 feature gates 默认值 |

---

## 7. 端到端流程

```text
OS 团队:
  KVM/BIOS/nested → /dev/kvm → NetworkManager/renderer
        │
        ▼
installer/K8s 团队:
  VM_SUPPORT_ENABLED → 选节点/label → CNAO/Multus
  → nmstate/NNCP → 共享 NAD → verify
        │
        ▼
operator/平台团队:
  KubeVirt/CDI → VMEnvironment → VM/VMPool → NAD/Storage/GPU/SR-IOV
        │
        ▼
VM Running
```

每一步的退出条件：

| 步骤 | 退出条件 |
|---|---|
| OS 准备 | `/dev/kvm`、KVM 模块、NM active、renderer=NM |
| CNAO | Available、`cnv-bridge` 存在、无双 owner |
| nmstate | handler Ready、NNCP Available、节点可达 |
| KubeVirt/CDI | Available、CRD/DataVolume 可用 |
| VM 创建 | VMI Running、磁盘/网络/设备正常 |

---

## 8. 实施任务清单

### 8.1 任务总表

| ID | 交付物 | 负责 | 依赖 | 验收 |
|---|---|---|---|---|
| T1 | 配置开关与调度 | installer | — | 默认关；`--enable vm_support` 进计划 |
| T2 | OS preflight | OS/installer | T1 | A12/A13；KVM/NM/拓扑检查 |
| T3 | NetworkManager/renderer | OS/installer | T2 | A5；NM active、SSH 正常 |
| T4 | NNCP 工具 | installer | T3 | A6/A7；NNCP Available、可回滚 |
| T5 | CNAO 模块 | installer | T1 | A2/A11；Available、无双 owner |
| T6 | nmstate 模块 | installer | T1 | A3；operator/handler Ready |
| T7 | vm_support 编排 | installer | T3/T4/T5/T6 | A4/A14；label+NM+NNCP |
| T8 | verify 模块 | installer | T7 | A1–A16 |
| T9 | operator CR 联动 | operator | T7 | kubevirt/cdi 启用、gates |
| T10 | 离线 pin/发布 | installer/release | T5/T6 | A10；无上游直拉 |
| T11 | 文档/支持矩阵 | installer | T1–T10 | 22.04/24.04、A/B、GPU/SR-IOV |
| T12 | E2E/回滚演练 | OS/installer | T1–T11 | 容器 a 全量验证 |

### 8.2 关键实现要点

**T1 配置开关**

- `VM_SUPPORT_ENABLED=false` 默认。
- `VM_SUPPORT_MULTUS_OWNER=installer|cnao`。
- `VM_HOSTS`、`VM_HOST_BRIDGE=br0`、`VM_HOST_DNS` 等。
- 空 `VM_HOSTS` 在开关打开时硬失败；默认拒绝 control-plane。

**T2 OS preflight**

- 检查 OS 22.04/24.04、CPU `vmx/svm`、`/dev/kvm`、nested(仅 VM 节点)、NM、默认路由网卡、静态 IPv4、cgroup。
- 检测 libvirt/qemu：存在则 warn；verify 阶段 fail。
- 输出机器可读 JSON 供 verify 复用。

**T3 NetworkManager**

- 安装 deb(离线从 `offline-files/os/vm-host/ubuntu-<ver>/`)。
- 写 kubespray unmanaged 配置。
- 切 netplan renderer；备份 + SSH 健康检查；失败恢复。

**T4 NNCP**

- 逐节点探测 `ip route`/`ip addr`；单默认路由 + 普通以太网口 + 静态 IPv4 才自动。
- `maxUnavailable: 1`，串行 apply。
- 节点侧备份 + systemd 看门狗；成功后取消，失败立即回滚。
- `--cleanup-stale` 清理 `NoMatchingNode` 的 installer NNCP。

**T5 CNAO**

- 模型 B：复用 Multus；CR 只写 `linuxBridge: {}`。
- 模型 A：CNAO 托管 `multus+linuxBridge+kubeMacPool`；关闭 `09_multus`。
- 镜像 pin：operator v0.103.0、cni-default-plugins v1.5.1、bridge-marker 0.13.0；模型 A 加 multus/kubemacpool。
- apply 后检查 `/opt/cni/bin/cnv-bridge` 和 DS owner。

**T6 nmstate**

- v0.87.0；CR `nodeSelector` 指向 VM 宿主标签。
- 不等待 handler；由 T7 在装 NM/打 label 后等待。

**T7 vm_support**

- 顺序：preflight → NM → label → 等 handler → NNCP。
- 不创建 per-VM NAD；检测到 `cubestack-ipam` 时提示平台接管。

**T8 verify**

- A1–A16；测试 NNCP 只用 dummy+linux-bridge，不碰真实网络。
- `trap cleanup EXIT` 清理测试对象。

**T9 operator CR**

- `VM_SUPPORT_ENABLED=true` → kubevirt/cdi enabled。
- 按平台需求补 `VMPool/Snapshot/CPUManager` gates。
- 用户 `CUBESTACK_OPERATOR_CR_VALUES_FILE` 仍可覆盖。

**T10 离线**

- mirror catalog + `versions/base.yaml` + release `base-runtime`。
- 测试断言无 `quay.io`/`ghcr.io` 直拉；缺 tar 硬失败。

**T11 文档**

- 支持矩阵：22.04/24.04、A/B、per-VM IPAM、GPU/SR-IOV、存储/快照。
- 运维手册：预检、安装、verify、回滚、失效 NNCP 清理。

**T12 E2E**

- 容器 a；模型 B 默认；模型 A 用 disposable 集群。
- 故障演练：错误 gateway 触发看门狗；22.04/24.04 各一次。
- 升级路径：v0.103.0→v0.104.0、v0.87.0→v0.87.3 单独验证。

---

## 9. 风险清单

| # | 风险 | 影响 | 负责 | 处置 |
|---|---|---|---|---|
| R1 | NNCP/NM 迁移导致节点失联 | 高 | OS/installer | 备份 + confirm + 看门狗 + 一次一台 + SSH/Node/API 检查 |
| R2 | 未开 nested KVM | 高 | OS | preflight fail；外层宿主机开启 nested；host-passthrough |
| R3 | Multus A/B 双 owner | 高 | installer | 模式开关 + DS 数量/namespace 守卫 |
| R4 | 版本不兼容 | 中 | operator/installer | 实测组合优先；升级单独验证 |
| R5 | 离线镜像缺失 | 高 | installer/release | manifest 盘点；无上游直拉；缺 tar fail |
| R6 | per-VM NAD/IPAM 被覆盖 | 中 | operator/平台 | 明确边界；verify ownerReference |
| R7 | GPU/SR-IOV VM 不可迁移 | 中 | operator | 文档标注；维护窗口停机 |
| R8 | RWO 根盘做迁移/无快照类 | 中 | storage/operator | verify accessModes/volumeMode/快照类 |
| R9 | 选到 control-plane | 高 | installer | 默认拒绝；显式 allow |
| R10 | bond/VLAN/DHCP/多默认路由 | 中 | OS/installer | auto 模式失败；显式覆盖 |
| R11 | 卸载不回滚 br0 | 高 | installer | 显式 rollback；删除 NNCP 不回滚 |
| R12 | PSA/RBAC/特权 | 中 | operator/安全 | VM namespace privileged；最小权限 |
| R13 | 22.04/24.04 NM/netplan 差异 | 中 | OS/installer | 两套 OS 都预检/验证 |
| R14 | 失效 NNCP / 多余 virbr0 | 中 | 运维 | `--cleanup-stale`；清理不用网桥 |
| R15 | kubevirt-manager nightly | 低 | operator | 固定版本；限制访问 |

---

## 10. 验证与回滚

### 10.1 验证命令

```bash
# 计划/开关
sudo ./deploy-cluster.sh --list-steps

# OS/KVM
grep -m1 -oE 'vmx|svm' /proc/cpuinfo
ls -l /dev/kvm
systemctl is-active NetworkManager
dpkg -l | grep -E '^(libvirt|qemu|virtinst)' || true

# CNAO/nmstate
kubectl get networkaddonsconfig cluster -o yaml
kubectl get nmstate nmstate -o yaml
kubectl get nncp
kubectl get nns

# KubeVirt/VM
kubectl get kubevirt -A
kubectl get vmi -A
kubectl get vm -A
kubectl get dv -A

# 资源
kubectl get nodes -o custom-columns=NAME:.metadata.name,KVM:.status.allocatable.devices\.kubevirt\.io/kvm,BRIDGE:.status.allocatable.bridge\.network\.kubevirt\.io/br0
```

### 10.2 回滚

- NNCP 删除不会自动恢复网络；使用 `vm-host-nncp.sh --rollback`，按节点备份恢复 netplan/NM。
- 默认卸载不自动回滚 br0；这是第二次断网操作，必须显式确认。
- CNAO/nmstate 卸载按 CR → operator → CRD 逆序；保留 NM 包。
- 先做单节点演练，再批量。

---

## 11. 版本与离线 pin

| 组件 | 实测/已验证 | 计划默认 | 升级候选 | 备注 |
|---|---|---|---|---|
| KubeVirt | v1.9.1 | catalog v1.10.0 | v1.10.0 | 需验证 VMEnvironment 下限 |
| CDI | v1.65.0 | catalog v1.67.0 | v1.67.0 | DataVolume/快照 |
| CNAO | v0.103.0 | v0.103.0 | v0.104.0 | 模型 B 默认；A 可选 |
| cni-default-plugins | v1.5.1 | v1.5.1 | — | `cnv-bridge` |
| bridge-marker | 0.13.0 | 0.13.0 | — | CNAO v0.103.0 |
| nmstate | v0.87.0 | v0.87.0 | v0.87.3 | NNCP/NNS |
| SR-IOV | v1.6.0 / dp v3.10.0 | 随环境 | — | 可选 |
| MetaX GPU | 0.15.3 | 随环境 | — | 可选 |
| NetworkManager | 1.36.6(22.04) | — | — | 24.04 为 1.46.x |
| Ubuntu | 22.04.5 / 24.04 | 22.04+24.04 | — | kernel 5.15/6.8 |

离线路径：

```text
offline-files/vm-support/*.tar
offline-files/os/vm-host/ubuntu-{22.04,24.04}/*.deb
versions/base.yaml / versions/groups.yaml
```

---

## 12. 附录

### 12.1 文件清单

```text
deployments/config/cluster.defaults.conf
deployments/config/cluster.conf.example
deployments/scripts/modules/03_addon/18_cnao.sh
deployments/scripts/modules/03_addon/19_nmstate.sh
deployments/scripts/modules/03_addon/20_vm_support.sh
deployments/scripts/modules/03_addon/31_verify_vm_support.sh
deployments/scripts/tools/node/vm-host-preflight.sh
deployments/scripts/tools/node/vm-host-networkmanager.sh
deployments/scripts/tools/k8s/vm-host-nncp.sh
deployments/scripts/tools/k8s/verify-vm-support.sh
deployments/cubestack-addon/cnao/
deployments/cubestack-addon/nmstate/
deployments/cubestack-addon/vm-support/
versions/base.yaml
versions/groups.yaml
docs/vm-support.md
docs/kubevirt-architecture-and-deployment.md
```

### 12.2 参考

- `suanova/cubestack#235`、`#580`、`#525`
- `docs/kubevirt-architecture-and-deployment.md`
- KubeVirt / CDI / CNAO / kubernetes-nmstate / SR-IOV Operator 官方文档
