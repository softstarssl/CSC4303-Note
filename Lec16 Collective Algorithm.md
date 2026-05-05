# Collective Communication Algorithm 集体通信算法 笔记

> Network Programming · Minchen Yu · CUHK-SZ · Spring 2026

---

## 一、通信模型（Communication Model）

### 1.1 基本假设

- 每个节点可以**直接发送**消息给任意其他节点（理想情况，现实中不一定成立）
- 每个节点可以**同时收发**消息（全双工 Full-duplex）

### 1.2 通信开销公式 ⭐

发送一条长度为 $n$ 的消息，开销为：

$$\alpha + n\beta$$

- **$\alpha$**（alpha）：**延迟/启动开销（Latency）**，跟消息大小无关，每次通信都要付出的固定代价（就像你寄快递，不管寄多少东西，都要花时间去快递站）
- **$\beta$**（beta）：**传输开销（Bandwidth cost）**，每传1个单位数据花的时间，$\beta = \frac{1}{B}$，$B$是带宽
- **$n$**：消息长度

如果一条链路**同时传 $M$ 条消息**，那么开销变成：

$$\alpha + Mn\beta$$

（因为带宽被瓜分了，相当于排队等）

### 1.3 额外参数

- **$\gamma$**（gamma）：**计算开销（Compute overhead）**，对 $n$ 个元素做一次归约操作（如求和）的代价是 $n\gamma$
- **$p$**：节点/进程的总数

---

## 二、两大主流算法家族 ⭐⭐⭐

| 算法    | MST 算法（Minimum Spanning Tree） | Ring 算法                       |
| ----- | ----------------------------- | ----------------------------- |
| 适用场景  | **小消息（Small message）**        | **大消息（Large message）**        |
| 优化目标  | **低延迟（Latency-optimal）**      | **高带宽利用率（Bandwidth-optimal）** |
| 步数    | $\lceil \log(p) \rceil$ 步     | $(p-1)$ 步                     |
| 限制    | 部分链路空闲，带宽利用不充分                | 延迟较高（步数多）                     |
| 节点数要求 | 最优分析需 $p$ 是2的幂                | 任意数量节点都行                      |
uana
---

## 三、七种集体通信原语（Collective Communication Primitives）

| 原语                  | 中文   | 一句话描述                                |
| ------------------- | ---- | ------------------------------------ |
| **Broadcast**       | 广播   | 一个节点的数据 → 所有节点都得到完整副本                |
| **Reduce(-to-one)** | 归约   | 所有节点的数据做运算（如求和）→ 结果汇总到一个节点           |
| **Scatter**         | 分散   | 一个节点的数据**切成p份** → 每个节点得到自己那一份        |
| **Gather**          | 聚集   | Scatter的反操作，每个节点各有一份 → 全部收集到一个节点     |
| **Allgather**       | 全聚集  | Gather后再Broadcast，每个节点最终拥有所有人的数据     |
| **Reduce-scatter**  | 归约分散 | Reduce后再Scatter，每个节点得到归约结果的一部分       |
| **Allreduce**       | 全归约  | Reduce后再Broadcast，**所有节点都得到完整的归约结果** |

---

## 四、MST 算法详解

### 4.1 核心思想

**递归二分法**：把节点阵列分成两半，根节点把消息发给另一半的某个节点，然后两半各自递归处理。

- 总共需要 $\lceil \log_2(p) \rceil$ 步（因为每次减半）

### 4.2 各原语的MST开销公式 ⭐⭐⭐

> **以下假设 $p$ 是2的幂**

#### Broadcast（广播）

$$T_{broadcast} = \lceil \log(p) \rceil \cdot (\alpha + n\beta)$$

**推导**：

- 共 $\log(p)$ 步
- 每步发送完整消息（长度$n$），代价 $\alpha + n\beta$
- 所以总代价 = 步数 × 每步代价

#### Reduce（归约）

$$T_{reduce} = \lceil \log(p) \rceil \cdot (\alpha + n\beta + n\gamma)$$

**推导**：

- 跟Broadcast一样是 $\log(p)$ 步（反向操作）
- 但每步**除了通信**还要**做计算**（比如把收到的数据和自己的数据求和）
- 所以每步多了 $n\gamma$ 的计算开销

#### Scatter（分散）

$$T_{scatter} = \sum_{k=1}^{\log(p)} \left(\alpha + \frac{n}{2^k}\beta\right) = \log(p) \cdot \alpha + \frac{p-1}{p} \cdot n\beta$$

**推导**：

- 第1步：把 $n$ 的一半（$\frac{n}{2}$）发给另一半 → 代价 $\alpha + \frac{n}{2}\beta$
- 第2步：把剩余的再分一半（$\frac{n}{4}$）发出去 → 代价 $\alpha + \frac{n}{4}\beta$
- 第$k$步：发送 $\frac{n}{2^k}$ → 代价 $\alpha + \frac{n}{2^k}\beta$
- $\alpha$ 项：$\log(p)$ 个 $\alpha$ 加起来 = $\log(p) \cdot \alpha$
- $\beta$ 项：$\frac{n}{2} + \frac{n}{4} + \cdots + \frac{n}{p} = n \cdot \frac{p-1}{p}$（等比数列求和）

#### Gather（聚集）

$$T_{gather} = \log(p) \cdot \alpha + \frac{p-1}{p} \cdot n\beta$$

与 Scatter **完全相同**（反向操作，每步传的数据量一样）

#### Allgather = Gather + Broadcast

$$T_{allgather} = 2\log(p) \cdot \alpha + \left(\frac{p-1}{p} + \log(p)\right) \cdot n\beta$$

就是先 Gather 到一个节点，再 Broadcast 给所有人。

#### Reduce-scatter = Reduce + Scatter

$$T_{reduce\text{-}scatter} = 2\log(p) \cdot \alpha + \left(\frac{p-1}{p} + \log(p)\right) \cdot n\beta + \log(p) \cdot n\gamma$$

#### Allreduce = Reduce + Broadcast

$$T_{allreduce} = 2\log(p) \cdot \alpha + 2\log(p) \cdot n\beta + \log(p) \cdot n\gamma$$

### 4.3 MST总结表 ⭐⭐⭐（考试默写用）

|原语|MST 开销|
|---|---|
|Broadcast|$\log(p)(\alpha + n\beta)$|
|Reduce|$\log(p)(\alpha + n\beta + n\gamma)$|
|Scatter|$\log(p)\alpha + \frac{p-1}{p}n\beta$|
|Gather|$\log(p)\alpha + \frac{p-1}{p}n\beta$|
|Allgather|$2\log(p)\alpha + \left(\frac{p-1}{p} + \log(p)\right)n\beta$|
|Reduce-scatter|$2\log(p)\alpha + \left(\frac{p-1}{p} + \log(p)\right)n\beta + \log(p)n\gamma$|
|Allreduce|$2\log(p)\alpha + 2\log(p)n\beta + \log(p)n\gamma$|

### 4.4 MST的优缺点

- **优点**：延迟最优（$\log(p)$ 步，步数最少）
- **缺点**：带宽利用率差（很多链路空闲，没有充分利用网络带宽）

---

## 五、Ring 算法详解

### 5.1 核心思想

- 把所有节点排成一个**逻辑环（Ring）**
- 每一步，每个节点**同时向下一个邻居发一份数据**
- 所有链路都在同时工作 → **带宽充分利用**
- 物理上可能是线性阵列，但通过 worm-hole routing 实现环绕通信，不会冲突

### 5.2 Ring 算法的适用场景

大消息时，通信开销主要由 $n\beta$ 项主导（$\alpha$ 可以忽略），所以要**最小化带宽项**。

### 5.3 各原语的Ring开销公式 ⭐⭐⭐

#### Ring Allgather

$$T_{allgather} = (p-1) \cdot \left(\alpha + \frac{n}{p}\beta\right) = (p-1)\alpha + \frac{p-1}{p}n\beta$$

**推导**：

- 每个节点有 $\frac{n}{p}$ 的数据
- 共需 $(p-1)$ 步（转一圈，每步传给下一个人）
- 每步传输量 $\frac{n}{p}$，代价 $\alpha + \frac{n}{p}\beta$
- 总代价 = $(p-1) \times (\alpha + \frac{n}{p}\beta)$

#### Ring Reduce-scatter

$$T_{reduce\text{-}scatter} = (p-1) \cdot \left(\alpha + \frac{n}{p}\beta + \frac{n}{p}\gamma\right) = (p-1)\alpha + \frac{p-1}{p}n\beta + \frac{p-1}{p}n\gamma$$

**推导**：

- 跟Allgather类似，也是 $(p-1)$ 步
- 但每步还需要做**归约计算**（对 $\frac{n}{p}$ 个元素），所以多了 $\frac{n}{p}\gamma$
- 方向是**反向环**（Reversed ring）

#### 复合操作

Scatter 和 Gather 的 MST 已经是最优的（Ring 不会更好），因为它们天然就是一对多/多对一，没法让所有链路同时工作。

对于 **Broadcast（大消息）**：拆成 Scatter + Ring Allgather

$$T_{broadcast}^{ring} = \underbrace{\log(p)\alpha + \frac{p-1}{p}n\beta}_{Scatter(MST)} + \underbrace{(p-1)\alpha + \frac{p-1}{p}n\beta}_{Allgather(Ring)}$$

$$= (\log(p) + p - 1)\alpha + 2\frac{p-1}{p}n\beta$$

对于 **Reduce（大消息）**：拆成 Ring Reduce-scatter + Gather

$$T_{reduce}^{ring} = \underbrace{(p-1)\alpha + \frac{p-1}{p}n\beta + \frac{p-1}{p}n\gamma}_{Reduce\text{-}scatter(Ring)} + \underbrace{\log(p)\alpha + \frac{p-1}{p}n\beta}_{Gather(MST)}$$

$$= (\log(p) + p - 1)\alpha + 2\frac{p-1}{p}n\beta + \frac{p-1}{p}n\gamma$$

对于 **Allreduce（大消息）**：拆成 Ring Reduce-scatter + Ring Allgather

$$T_{allreduce}^{ring} = \underbrace{(p-1)\alpha + \frac{p-1}{p}n\beta + \frac{p-1}{p}n\gamma}_{Reduce\text{-}scatter(Ring)} + \underbrace{(p-1)\alpha + \frac{p-1}{p}n\beta}_{Allgather(Ring)}$$

$$= 2(p-1)\alpha + 2\frac{p-1}{p}n\beta + \frac{p-1}{p}n\gamma$$

### 5.4 Ring 算法总结表 ⭐⭐⭐（考试默写用）

| 原语             | Ring/混合 开销                                                          |
| -------------- | ------------------------------------------------------------------- |
| Allgather      | $(p-1)\alpha + \frac{p-1}{p}n\beta$                                 |
| Reduce-scatter | $(p-1)\alpha + \frac{p-1}{p}n(\beta+\gamma)$                        |
| Scatter        | $\log(p)\alpha + \frac{p-1}{p}n\beta$（用MST）                         |
| Gather         | $\log(p)\alpha + \frac{p-1}{p}n\beta$（用MST）                         |
| Broadcast      | $(\log(p)+p-1)\alpha + 2\frac{p-1}{p}n\beta$                        |
| Reduce         | $(\log(p)+p-1)\alpha + 2\frac{p-1}{p}n\beta + \frac{p-1}{p}n\gamma$ |
| Allreduce      | $2(p-1)\alpha + 2\frac{p-1}{p}n\beta + \frac{p-1}{p}n\gamma$        |

---

## 六、MST vs Ring 对比 ⭐⭐

以 Broadcast 为例：

|算法|MST|Ring（Scatter+Allgather）|
|---|---|---|
|公式|$\log(p)(\alpha + n\beta)$|$(\log(p)+p-1)\alpha + 2\frac{p-1}{p}n\beta$|
|$\alpha$ 项|$\log(p)\alpha$（更小）✅|$(\log(p)+p-1)\alpha$|
|$n\beta$ 项|$\log(p) \cdot n\beta$|$2\frac{p-1}{p} \cdot n\beta$（更小）✅|

**结论**：

- 小消息（$n$ 小）→ $\alpha$ 项主导 → 用 **MST**
- 大消息（$n$ 大）→ $n\beta$ 项主导 → 用 **Ring**

以 Allreduce 为例：

||MST（Reduce+Broadcast）|Ring（Reduce-scatter+Allgather）|
|---|---|---|
|公式|$2\log(p)\alpha + 2\log(p)n\beta + \log(p)n\gamma$|$2(p-1)\alpha + 2\frac{p-1}{p}n\beta + \frac{p-1}{p}n\gamma$|

$n$很大时，$\frac{p-1}{p} \approx 1 \ll \log(p)$，所以 Ring 的 $n\beta$ 和 $n\gamma$ 系数都远小于 MST。

---

## 七、复合操作的构建方式 ⭐⭐

很多复杂操作可以拆成基础操作的组合：

|复合操作|拆解方式1|拆解方式2（大消息更优）|
|---|---|---|
|**Allgather**|Gather + Broadcast|Ring Allgather（直接）|
|**Reduce-scatter**|Reduce + Scatter|Ring Reduce-scatter（直接）|
|**Allreduce**|Reduce + Broadcast|Reduce-scatter + Allgather|
|**Broadcast**（大消息）|—|Scatter + Allgather|
|**Reduce**（大消息）|—|Reduce-scatter + Gather|

---

## 八、集体通信的优缺点

### 优点

- 一组结构清晰、定义明确的通信原语
- 经过极致优化（50多年发展，50+种算法）
- 性能易分析、易理解

### 缺点

- **缺乏容错**（Fault Tolerance）：Ring 中一个节点挂了，整个通信就断了
- **要求同质性**（Homogeneity）：如果某个节点算得慢/某条链路带宽低，所有人都要等它（木桶效应）

---

## 九、常用工具/库

|库|用途|
|---|---|
|**MPI**|HPC应用和科学计算|
|**NCCL**|GPU上的分布式深度学习|
|**UCX**|统一通信框架|

---

## 十、考试重点速查 ⭐⭐⭐

1. **通信模型公式**：$\alpha + n\beta$，各参数含义
2. **MST 所有7个原语的代价公式**（默写！特别是 Broadcast、Reduce、Scatter/Gather）
3. **Ring 算法的 Allgather 和 Reduce-scatter 代价公式**（默写！）
4. **复合操作的拆解**：Allreduce = Reduce-scatter + Allgather 等
5. **MST vs Ring 的适用场景**：小消息用MST（延迟优先），大消息用Ring（带宽优先）
6. **Scatter 的代价推导过程**（等比数列求和 $\frac{n}{2}+\frac{n}{4}+\cdots = \frac{p-1}{p}n$）
7. **集体通信的缺点**：不容错、要求同质