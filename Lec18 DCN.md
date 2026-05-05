# Lecture 18: 数据中心网络 (Data Center Networking) 复习笔记

> 本讲核心：理解**数据中心 (Data Center, DC)** 是什么、为什么这样设计、网络拓扑长什么样、以及新兴的 GPU 集群有哪些特点。

---

## 一、数据中心总览 (Data Center Overview)

### 1.1 数据中心的规模

一个**云数据中心 (Cloud Datacenter)** 的基本数字：

- **服务器数量**：> 100,000 台 (10 万台以上)
- **造价**：单个数据中心成本可达数十亿美元 (billions of dollars)
- **地理分布**：全球分布 (Geographically distributed)，例如 AWS、Microsoft Azure、Google 在全球都有 region

> 大白话：一个数据中心就是一个超级大的机房，里面塞了几十万台电脑，造价比一座大楼还贵，而且全球各地都有。

### 1.2 数据中心成本构成 (Data Center Costs)

来自 Greenberg 等人 SIGCOMM CCR 2009 经典论文 _"The Cost of a Cloud"_：

|摊销成本占比 (Amortized Cost)|组件 (Component)|子组件 (Sub-Components)|
|---|---|---|
|**~45%**|服务器 (Servers)|CPU、内存 (memory)、磁盘 (disk)|
|**~25%**|电力基础设施 (Power infrastructure)|UPS、制冷 (cooling)、配电 (power distribution)|
|**~15%**|电力消耗 (Power draw)|电费 (electrical utility costs)|
|**~15%**|网络 (Network)|交换机 (switches)、链路 (links)、运营商带宽 (transit)|

**⭐ 考试重点**：

- **服务器成本占主导 (Server costs dominate)**
- **网络成本虽然只有 15%，但绝对值巨大，所以也很关键 (significant)**

### 1.3 服务器成本的痛点 (Why server costs are high)

1. **资源利用不均 (Uneven application fit)**
    
    - 每台服务器有 CPU、内存、磁盘三种资源
    - 大多数应用会**用爆其中一种资源**，剩下两种被浪费 (stranded)
    - 比如：你的程序内存吃满了，CPU 还闲得慌
2. **采购周期长 (Long provisioning timescales)**
    
    - 新服务器最快也是季度采购一次
    - 业务需求可能突然飙升 (spike)
    - 没有备用服务器 → 服务挂掉 (failure)
3. **状态和存储约束 (Session state and storage constraints)**
    
    - 如果世界上所有服务器都是无状态 (stateless) 的，那就好办了
    - 但实际上不是

> ⭐ **关键数字**：数据中心 30% 的利用率就被认为"挺好" (30% utilization considered "good")。也就是说大部分时间机器都在闲着！

### 1.4 敏捷性目标：Any Service, Any Server

**核心理念 (Agility)**：把所有服务器变成**一个巨大的可替换资源池 (single large fungible pool)**，按需动态扩缩容。

实现敏捷性需要三大能力：

|能力|说明|技术举例|
|---|---|---|
|**工作负载管理 (Workload management)**|快速在服务器上部署服务代码|虚拟机 (VMs)、容器 (Containers)|
|**存储管理 (Storage management)**|服务器能访问持久化数据|分布式文件系统，如 HDFS|
|**网络 (Network)**|与任意位置的其他服务器通信|数据中心网络拓扑|

---

## 二、服务器虚拟化演进 (Server Virtualization)

### 2.1 原始服务器 (Server originally)

```
┌─────────────────┐
│   App   App     │
│   Libs          │
│   OS            │
│   Hardware      │
└────────┬────────┘
         │ to network
```

一台机器一个 OS，跑几个应用，简单粗暴。

### 2.2 虚拟机 (Virtual Machines, VMs)

**为什么出现 VM**：硬件 (HW) 太强大了，单台机器跑一个 OS 浪费。

**关键概念**：

- **Hypervisor (虚拟机监视器/管理程序)**：虚拟化硬件，欺骗 (fool) 客户机 OS，让它以为独占机器
- **Isolation (隔离性)**：不同 VM 之间互不影响
- **网络视角**：网络看到的是多台主机；Hypervisor 充当 VM 间流量的 hub

### 2.3 云中的 VM (VMs in the cloud)

涉及两个网络层级：

|层级|名称|地址类型|
|---|---|---|
|**Overlay (覆盖网络/虚拟)**|虚拟网络|虚拟 IP，如 `10.10.10.1`|
|**Underlay (底层网络/物理)**|物理网络|物理 IP，如 `192.1.1.1`|

**⭐ 核心机制**：

> VM 之间转发涉及一次**从 overlay 地址到 underlay 位置的查找** (Forwarding between VMs involves a lookup from overlay address to underlay location)

### 2.4 容器 (Containers)

**容器 = 比 VM 更轻量的虚拟化**

|对比项|VM|容器 (Container)|
|---|---|---|
|虚拟化层级|完整 OS (Guest OS)|仅应用 + 依赖库 (Libs)|
|共享|各自独立 OS|共享宿主机 OS (Host OS)|
|体积|重 (heavy)|轻 (lightweight)|
|启动|慢|快|
|隔离性|强|弱一些|
|典型代表|VMware、KVM|Docker|

**容器的优势**：

- **比 VM 轻**：只打包库，不打包整个 OS
- **比直接跑 App 隔离更好**：可以打包你需要的特定库版本 (bundle the library versions you need)
- **Copy-on-write**：相同 App 可以共享 bins/libs，修改时只保存 diff

### 2.5 容器网络的三种模式 ⭐ (考试重点)

#### (1) Host 模式

容器**共享宿主机的 IP 和网络栈**。

- ❌ **缺点**：无法处理端口冲突 (cannot handle port conflicts) — 两个容器都要用 80 端口就完蛋
- ✅ **优点**：开销极小 (minimal overhead)

#### (2) Bridge 模式 (网桥)

为同一宿主机上的容器创建一个**内部网络** (internal network)，使用 NAT 与外界通信。

- 每个容器有自己的 IP（如 `172.17.0.6/16`、`172.17.0.7/16`）
- 通过 `vethxxx` 虚拟以太网设备连接到 `docker0 bridge`
- 与外界通信走 `iptables` + NAT

#### (3) Overlay 模式 (覆盖网络)

跨越**不同宿主机**的容器之间建立私有网络。

- **VXLAN (Virtual Extensible LAN)** 是常见实现方式
- 例如：Docker Host 1 上的容器 `10.0.0.3` 和 Host 2 上的 `10.0.0.4` 通过 overlay `10.0.0.0/24` 通信
- 物理上两台 Host 的 IP 是 `172.31.1.5` 和 `192.168.1.25`

> 大白话：Host 模式 = 共用宿主机网络；Bridge = 同一台机器内部小网络；Overlay = 跨机器拉一根虚拟网线。

---

## 三、数据中心网络拓扑 (Data Center Network Topology)

### 3.1 机架 (Rack of servers)

- 一个**机架 (rack)** 装一堆**廉价服务器 (commodity servers)**
- 每个机架顶部有一个**架顶交换机 (Top-of-Rack switch, ToR)**
- 模块化设计：预配置好的机架，包含电源、网络、存储布线

### 3.2 经典 DC 网络拓扑 ⭐ (考试必考)

来自 Cisco 2004 _"Data Center: Load balancing Data Center Services"_：

```
                Internet
                  ↓
        ┌────CR────CR────┐         ← Core Router (核心路由器, L3)
        │    ╲ ╱  ╲ ╱     │
       AR    AR    AR    AR        ← Access Router (接入路由器, L3)
        │    │     │     │
        S────S              ...    ← Ethernet Switch (以太网交换机, L2)
       ╱│╲╱│╲
      S  S  S  S                   ← S (L2)
      │  │  │  │
     [A][A]...[A]                  ← Rack of app. servers (应用服务器机架)
     ~ 1,000 servers/pod == IP subnet
```

**关键术语**：

|缩写|全称|层级|功能|
|---|---|---|---|
|**CR**|Core Router|L3 (网络层)|核心路由器，连接外网|
|**AR**|Access Router|L3 (网络层)|接入路由器|
|**S**|Ethernet Switch|L2 (链路层)|以太网交换机|
|**A**|Rack of app. servers|-|应用服务器机架|
|**Pod**|-|-|一个 Pod ≈ 1000 台服务器 = 一个 IP 子网|

### 3.3 超额订阅 (Oversubscription) ⭐ 核心概念

**定义**：上层链路的需求 (demand) 远大于供给 (supply)。

**⭐ 典型超额订阅比值**：

- 机架内 (rack 内): **~5:1**
- Pod 内 (跨 ToR): **~40:1**
- 跨 Pod (经过核心): **~200:1**

> 大白话：越往上走，路越窄。机架里 5 个人挤一条路；跨机架 40 个人挤一条；跨 Pod 200 个人挤一条。所以**跨机架通信很慢**！

### 3.4 网络带宽度量 (Network Bandwidth Measurements) ⭐ 公式必背

#### 二分带宽 (Bisection Bandwidth)

**定义**：把网络节点分成两半，使两半之间的带宽**最小**，这个最小值就是 bisection bandwidth。

> 数学描述： $$\text{Bisection BW} = \min_{\text{partition into halves}} \sum_{\text{links between halves}} \text{capacity}$$

#### 全二分带宽 (Full Bisection Bandwidth)

**定义**：½ 的节点能同时与另一 ½ 节点通信而**不阻塞** (without blocking)。

> 含义：等价于"网络是 non-blocking 的"。

### 3.5 胖树 (Fat Trees) ⭐⭐ 必考公式

**胖树定义** (核心规则)：

> 对任意一个交换机，**向下连到子节点的链路数** 等于 **向上连到上层父节点的链路数**。 (For any switch, the number of links **going down** to its siblings is equal to the number of links **going up** to its parent in the upper level)

**关键定义公式**：

$$\boxed{\text{Blocking Factor} = \frac{#,\text{downlinks}}{#,\text{uplinks}}}$$

**三种情况**：

|情况|条件|含义|
|---|---|---|
|**Non-blocking (无阻塞)**|uplinks : downlinks = **1:1**|完美胖树，没有超额订阅|
|**Oversubscribed (超额订阅)**|uplinks **<** downlinks|上行带宽不够，blocking factor > 1|
|**(理论)**|uplinks > downlinks|不会发生|

> ⭐ **考试默写**：blocking factor = # downlink / # uplink；non-blocking 即比值为 1:1。

### 3.6 网络 Incast 现象 ⭐ 高频考点

#### 什么是 Incast

**定义**：由**同步并行请求 (synchronized parallel requests)** 引起的网络问题。

**典型场景**：

1. Web Server 同时向多个 Data Cache 节点发并行请求（如"Alice 的哪些好友在线？"）
2. 多个节点**几乎同时回复** (reply at same time)，造成**流量突发 (traffic burst)**
3. 回复总量超出交换机缓冲区 (switch's buffer)，导致**丢包 (drops)**

```
              Web Server
            ↙   ↓   ↓   ↘
       Cache  Cache  Cache  Cache
       ─────→ 同时回复 ─────→ 交换机 buffer 爆了！
```

#### Incast 的三种缓解方案 ⭐ 必背

1. **降低 TCP 最小重传超时 (Reduce TCP's min RTO)**
    
    - 默认 RTO 通常是 200ms，但**远大于** (>>) 数据中心 RTT
    - 数据中心 RTT 通常只有几十微秒到几毫秒
2. **增大缓冲区 (Increase buffer size)** — 让交换机能容纳更多突发流量
    
3. **添加随机延迟 (Add small randomized delay)** — 在节点回复前加一点随机延时，错开回复时间
    

> ⭐ **考试题干**："如何缓解数据中心 Incast?" 答这三条就行。

---

## 四、新兴 GPU 集群 (Emerging GPU Clusters)

### 4.1 GPU 基础

**GPU = Graphics Processing Unit (图形处理单元)**

- 本来是为光栅图形 (raster graphics) 设计的加速器，现在主要用于深度学习 (deep learning)
- 高度可编程 (highly programmable)
- 商品化硬件 (commodity hardware)
- **数百个 ALU**，**几万个并发线程** (100s of ALUs; 10s of 1000s of concurrent threads)

**NVIDIA 主要 GPU 型号代际**：

- Volta: **V100** (2017)
- Ampere: **A100** (2020)
- Hopper: **H100** (2022)

### 4.2 为什么要用 GPU

|维度|CPU|GPU|
|---|---|---|
|单次操作能耗|~2 nJ/op|~200 pJ/op|
|能效比较|基准|**10 倍更节能**|

GPU 用了**更大比例的硅片做计算** (larger fraction of silicon for computation)。

#### 性能对比（必背）

|芯片|吞吐量 (Throughput)|功耗 (Power)|能效 (Throughput/Power)|
|---|---|---|---|
|Intel Skylake|128 SP GFLOPS / 4 cores|100+ Watts|~1 GFLOPS/Watt|
|**NVIDIA V100**|**15 TFLOPS**|200+ Watts|**~75 GFLOPS/Watt**|

> **GPU 计算性能每年增长 1.5×**，CPU 单线程性能每年只增长 1.1×。预计 2025 年 GPU 比 CPU 强 1000×。

### 4.3 含 GPU 的系统架构 ⭐ 关键带宽数字

```
       CPU ──── QPI/UPI ──── (其他 CPU)
        │       12.8 GB/s (QPI), 20.8 GB/s (UPI)
        │
   Host Memory (DDR4 2666MHz, 128 GB/s, 100s GB)
        │
       PCIe ──── (Gen3: 16 GB/s, Gen4: 32 GB/s, 16-lane)
        │
     I/O Hub (IOH) ─── NVMe / Network Interface
        │
       GPU
        │
   GPU Memory:
   - GDDR5: 100s GB/s, 10s of GB
   - HBM2: ~1 TB/s, 10s of GB
```

**关键数字汇总**：

|互联|带宽|
|---|---|
|QPI|12.8 GB/s|
|UPI|20.8 GB/s|
|PCIe Gen3 ×16|16 GB/s|
|PCIe Gen4 ×16|32 GB/s|
|DDR4 2666 MHz|128 GB/s|
|GDDR5 (GPU mem)|100s GB/s|
|HBM2 (GPU mem)|~1 TB/s|

### 4.4 NVLink (GPU 间高速互联) ⭐

**NVLink**：**双向**的、**直接 GPU-to-GPU** 互联 (bidirectional, direct GPU-to-GPU interconnect)。

各代演进（必背总带宽）：

|年份|GPU|链接数|单链带宽|总带宽|
|---|---|---|---|---|
|2016|P100 (NVLink1)|4 NVLinks|40 GB/s each|**160 GB/s**|
|2017|V100 (NVLink2)|6 NVLinks|50 GB/s each|**300 GB/s**|
|2020|A100 (NVLink3)|12 NVLinks|50 GB/s each|**600 GB/s**|
|2022|H100 (NVLink4)|18 NVLinks|50 GB/s each|**900 GB/s**|

### 4.5 多 GPU 拓扑 (Multi-GPU Topology)

#### DGX-A100 之前

GPU 之间通过 NVLink 直连，但是**任意两个 GPU 之间未必有直接 NVLink**，可能要经过中间 GPU 中转。两个 PCIe Switch 各连接 4 个 GPU，CPU 间通过 QPI 通信。

#### NVSwitch (NVLink Switch)

**作用**：连接多个 NVLink，提供**所有 GPU 之间全 NVLink 速度的全连接 (all-to-all)** 通信。

> 大白话：之前 GPU 之间像点对点拉网线，要经过别人；有了 NVSwitch 就像装了一个交换机，谁都能直接全速跟谁通信。

### 4.6 GPU 集群拓扑

#### (1) Fat Trees (胖树) — 仍然广泛使用

GPU 集群也用胖树，链路用 **InfiniBand (IB)**：

```
                  IB 2 Set (200 switches, 6144 devices, 768 servers)
                       │  96 × 400 GBps per IB1 switch set, 80% util
        IB 1 Set (160 sw, 3072 dev, 384 servers)         IB 1 Set (160 sw)
              │  4 × 100 GBps per IB0 switch set, 80% util
   IB 0 (Rack, 32 dev, 4 servers)        IB 0 (Rack)
              │  100 GBps, 80% util
   ┌──────┬──────┬──────┐
   DGX  DGX  DGX  DGX  ...                   ← B: 12.5 GBps, 80% util
   A100 A100 A100 A100                      ← B: 300 GBps, 67%, 8 devices/node
```

#### (2) Rail-only (Meta 提出) ⭐

**核心思想**：在每个**高带宽域 (High Bandwidth Domain)** 里，只有**相同索引 (same index, same rail)** 的 GPU 之间才通过 rail 互联连接。

```
   Rail 1   Rail 2   Rail 3  ...  Rail K
     │        │        │            │     ← rail 互联
   ┌────────────────┐
   GPU1 GPU2 ... GPUK    ← Domain 1 (High Bandwidth Interconnect)
   ┌────────────────┐
   GPU1 GPU2 ... GPUK    ← Domain 2
   ...
```

> 含义：Domain 之间只通过 rail 跨节点连接同 index 的 GPU；同 Domain 内 GPU 通过高带宽互联连接。这样能省下大量交换机和带宽，针对 LLM/DL 训练通信模式优化。

### 4.7 Google TPU v4 机架 ⭐

**TPU = Tensor Processing Unit (张量处理单元)**，Google 自研深度学习加速器。

|项目|配置|
|---|---|
|**拓扑 (Topology)**|**3D torus (3D 环面)**|
|TPUs per Rack|**64 (4×4×4)**|
|机架内连接 (Intra-rack)|**Inter-Chip Interconnection (ICI) links, 50 GB/s**|
|机架间连接 (Inter-rack)|**OCS links** (Optical Circuit Switch, 光电路交换) 连接到表面节点 (surface nodes)|
|Total TPUs per Pod|**4096**|

> 注意：3D torus 拓扑和 fat tree 完全不同 — 把节点想象成立方体里的格子，每个节点连接到上下左右前后的邻居，并且边界绕回去成环。

---

## 五、本讲核心总结 (Summary)

### 5.1 数据中心 (Data Center)

- 服务器和网络成本巨大 (huge server and network costs)
- 目标：实现敏捷性和高资源利用率 (achieve agility and high resource utilization)

### 5.2 服务器与网络 (Server and Network)

- **虚拟化是关键 (Virtualization is a key)** — VM 和 Container
- 数据中心网络拓扑：分层 (CR/AR/S/A)，存在超额订阅，胖树是经典设计

### 5.3 新兴 GPU 集群

- 为深度学习 workload 设计**新的硬件和网络**
- NVLink、NVSwitch、InfiniBand fat tree、Rail-only、3D torus 等

---

## 六、考试速查表 (Cheat Sheet)

### 必背公式

1. **Blocking Factor 公式**： $$\text{Blocking Factor} = \frac{#,\text{downlinks}}{#,\text{uplinks}}$$
    
    - = 1 → non-blocking 胖树
    - > 1 → oversubscribed
        
2. **二分带宽**：把节点二分，两半间最小带宽
    
3. **典型超额订阅比**：rack 内 5:1，pod 内 40:1，跨 pod 200:1
    

### 必背概念配对

|中文|English|
|---|---|
|数据中心|Data Center (DC)|
|虚拟机监视器|Hypervisor|
|覆盖网络/底层网络|Overlay / Underlay|
|容器|Container|
|架顶交换机|Top-of-Rack switch (ToR)|
|核心路由器/接入路由器|Core Router (CR) / Access Router (AR)|
|超额订阅|Oversubscription|
|二分带宽|Bisection Bandwidth|
|胖树|Fat Tree|
|阻塞因子|Blocking Factor|
|网络合谋|Network Incast|
|重传超时|Retransmission Timeout (RTO)|
|张量处理单元|Tensor Processing Unit (TPU)|
|3D 环面|3D Torus|
|光电路交换|Optical Circuit Switch (OCS)|

### 必背 Incast 三个解决方案

1. 降低 TCP 最小 RTO（默认 200ms，DC RTT 远小于此）
2. 增大交换机缓冲区
3. 节点回复前加随机延迟

### 必背容器三种网络模式

1. **Host**：共享宿主机 IP/网络栈，端口冲突，开销小
2. **Bridge**：同主机容器内部网络 + NAT 出去
3. **Overlay**：跨主机容器虚拟网络，常用 VXLAN

### 必背 NVLink 演进总带宽

P100→160 GB/s → V100→300 GB/s → A100→600 GB/s → H100→900 GB/s

---

> 📌 **复习建议**：先把胖树公式 / Incast 三解 / 超额订阅比这三块默写下来，这些是出题概率最高的硬考点。其他概念混个眼熟，能英文中文对应、能讲清楚 VM vs Container 区别即可。