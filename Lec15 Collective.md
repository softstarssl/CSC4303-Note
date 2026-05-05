# Lecture 15: 并行基础与集合通信 (Parallelism Basics and Collective Communication)

> Network Programming, Spring 2026, Minchen Yu @ SDS, CUHK-SZ

---

## 一、为什么需要并行？—— 数据爆炸

全球数据量从2010年的2 ZB暴涨到2025年预计的181 ZB。单台机器根本算不过来，所以我们需要**很多台机器一起干活**。

---

## 二、Scale-out（横向扩展）

**核心思想**：不买一台超级贵的大电脑，而是买一堆便宜的普通电脑（commodity PCs），每台都有自己的CPU和硬盘，然后让它们一起工作。

- 集群规模：几百到几千台机器
- 好处：总算力高、总I/O带宽高
- 关键手段：**并行化数据处理**（Parallelize data processing）

---

## 三、并行数据处理（Parallel Data Processing）

### 3.1 基本思路：分治法（Divide and Conquer）

把一大坨工作 **拆分（Partition）** 成小块 → 分给多个 worker 各自干 → 最后把结果 **合并（Combine）**。

就像考试改卷：一个老师改100份太慢，10个老师每人改10份，最后把分数汇总。

### 3.2 数据流图（Dataflow Graph）

**用来表示"怎么处理数据"的图形化方法。**

- 本质：一个**有向无环图 (DAG, Directed Acyclic Graph)**
- **顶点（Vertices）** = 计算操作（比如加法、矩阵乘法、ReLU）
- **边（Edges）** = 数据流动方向（也就是数据依赖关系）

两个典型例子：

|类型|例子|操作来源|
|---|---|---|
|关系型数据流（Relational Dataflow）|RDBMS, Pandas|关系代数（选择σ、投影π、并∪、连接⋈等）|
|张量数据流（Tensor Dataflow）|PyTorch, TensorFlow, NumPy|张量代数（MatMul, Add, ReLU等）|

**关系型数据流示例**：表达式 $\pi(\sigma(R) \cup S \bowtie T)$，画成一棵树，从输入表R/S/T开始，经过选择、连接、并集、投影操作。

**ML数据流示例**：$ReLU(WX + b)$，画出来就是 W和X先做MatMul，结果加上b（Add），最后过ReLU。

---

## 四、任务并行（Task Parallelism）

### 4.1 基本概念

把**不同的任务**分给不同的worker去做（注意：每个worker拿到的是**完整数据集**的副本）。

执行步骤（以DAG: T1→T4, T2→T5, T3, T4+T5→T6，3个worker为例）：

1. **S1**：把完整数据集复制到所有worker
2. **S2**：T1分给W1，T2分给W2，T3分给W3（三个任务并行执行）
3. **S3**：T1完了在W1上跑T4，T2完了在W2上跑T5；T3跑完后W3空闲了
4. **S4**：T4和T5都完了之后，在W1上跑T6；W2、W3都空闲

**注意**：不是所有worker都能一直忙，有些会空闲——这就是并行效率达不到理想值的原因之一。

### 4.2 数据并行（Data Parallelism）

和任务并行不同，数据并行是把**数据拆分**，每个worker拿一部分数据做**相同的任务**。向量加法就是典型例子。

---

## 五、加速比（Speedup）⭐ 考试重点

### 5.1 定义公式

$$\text{Speedup} = \frac{\text{1个worker的完成时间}}{\text{N个worker的完成时间}}$$

**理想情况**：N个worker → 加速比 = N（线性加速，Linear Speedup），但实际中几乎不可能达到。
当 worker 足够多的时候，并行的时间的瓶颈就是关键路径的长度，这个很重要！！！

### 5.2 两种Scaling

| 类型  | 英文             | 含义              | 理想加速比           |
| --- | -------------- | --------------- | --------------- |
| 强扩展 | Strong Scaling | 数据量固定，增加worker数 | 加速比 = N         |
| 弱扩展 | Weak Scaling   | 数据量和worker数等比增长 | 加速比保持 = 1（时间不变） |

实际中通常是**亚线性加速（Sublinear Speedup）**，加速比小于N。

### 5.3 计算加速比的例题 ⭐

给定Task DAG（每个任务旁边标了执行时间）：

- T1=10, T2=5, T3=15, T4=5, T5=20, T6=10

**Q1: 1个worker的完成时间？** 所有任务串行执行：$10 + 5 + 15 + 5 + 20 + 10 = 65$

**Q2: 3个worker的完成时间？** 按DAG调度（W1: T1→T4→T6, W2: T2→T5, W3: T3）：

- W1: 10+5 = 15，然后等T5完成才能跑T6
- W2: 5+20 = 25
- W3: 15
- T6必须等T4和T5都完成：max(15, 25) = 25，然后T6再跑10
- **总时间 = 25 + 10 = 35**

**Q3: 加速比 = 65/35 ≈ 1.86**（3个worker只加速了不到2倍）

### 5.4 影响加速比的因素

- 程序中**可并行化的比例**（不可并行的部分是瓶颈）
- **并行度**（有多少任务能同时跑）
- 各任务的**执行时间差异**（不均匀会导致有人空等）
- **同步和通信开销**（worker之间交换数据需要时间）

---

## 六、通信模式（Communication Patterns）

### 6.1 点对点通信（Point-to-Point Communication）

- 一个发送方，一个接收方
- 建立TCP连接 → Send/Recv数据
- 实现起来相对简单高效

### 6.2 集合通信（Collective Communication）

- **多个**发送方和/或接收方
- 复杂的通信模式（广播、散射、聚集……）
- 是本讲的核心内容

---

## 七、通信代价模型 ⭐ 考试重点公式

### 7.1 基本通信代价

两个节点之间发送一条长度为 $n$ 的消息：

$$\text{Cost} = \alpha + n\beta$$

其中：

- $\alpha$ = **延迟（Latency）**，启动一次通信的固定开销（建立连接等）
- $\beta$ = **每单位数据的传输代价**（跟带宽成反比）
- $n$ = 消息长度

> 类比：寄快递，$\alpha$ 是跑一趟快递站的时间，$n\beta$ 是包裹越重运费越贵。

### 7.2 链路拥堵时的代价

如果一条链路上同时有 $M$ 条消息在传，带宽被分摊：

$$\text{Cost} = \alpha + Mn\beta$$

### 7.3 模型假设

- 任意两个节点可以**直接通信**（简化假设，现实中不一定）
- 一个节点可以**同时收发**（全双工, Full Duplex）

---

## 八、七大集合通信原语（Collective Communication Primitives）⭐⭐ 核心考点

设有 $P$ 个worker，每个worker上有数据。每个worker的数据可以看成 $P$ 个chunk。

### 8.1 Broadcast（广播）

**一个节点的数据 → 复制到所有节点**

- Before：只有节点0有完整数据 \[A B C D E F G H I]
- After：所有节点都有完整数据 \[A B C D E F G H I]

用途：分发模型参数、分发配置信息

### 8.2 Reduce（归约/规约到一个节点）

**所有节点的数据 → 做某种运算（如求和）→ 结果只存在一个节点上**

- Before：每个节点都有自己的数据
- After：节点0上存着所有数据的**聚合结果**（如总和），其他节点啥也没有
- 运算可以是：求和(sum)、求最大(max)、求最小(min)等

**Broadcast 和 Reduce 是互逆操作。**

### 8.3 Scatter（散射）

**一个节点的数据被切成P块 → 每个节点分到一块**

- Before：节点0有完整数据 \[chunk0, chunk1, ..., chunkP-1]
- After：节点i只有 chunk_i

用途：分发子任务的输入数据

### 8.4 Gather（聚集）

**每个节点各有一块数据 → 全部收集到一个节点上拼起来**

- Before：节点i有 chunk_i
- After：节点0有完整数据 \[chunk0, chunk1, ..., chunkP-1]

**Scatter 和 Gather 是互逆操作。**

### 8.5 Allgather（全聚集）

**每个节点各有一块数据 → 每个节点都拿到完整数据**

- Before：节点i只有 chunk_i
- After：**所有**节点都有 \[chunk0, chunk1, ..., chunkP-1]

相当于 Gather + Broadcast，但可以更高效地实现。

### 8.6 Reduce-Scatter（归约散射）

**所有节点的数据先做Reduce → 结果切块分散到各节点**

- Before：每个节点都有 P 个chunk
- After：节点i只有第i个chunk的**归约结果**

**Allgather 和 Reduce-Scatter 是互逆操作。**

### 8.7 Allreduce（全归约）⭐⭐⭐ 最重要

**所有节点的数据做Reduce → 结果存到所有节点上**

- Before：每个节点都有自己的数据
- After：**所有**节点都有相同的**归约结果**

可以分解为：Reduce-Scatter + Allgather（这是Ring-Allreduce的核心思想）

也可以分解为：Reduce + Broadcast（但效率较低）

---

## 九、互逆关系总结 ⭐ 必须记住

|正操作|逆操作|关系|
|---|---|---|
|Broadcast（一→全，复制）|Reduce（全→一，聚合）|互逆|
|Scatter（一→全，拆分）|Gather（全→一，拼接）|互逆|
|Allgather（各一块→全都有完整）|Reduce-Scatter（全都有→各一块聚合结果）|互逆|

**Allreduce = Reduce-Scatter + Allgather**

---

## 十、Case Study：向量加法的并行化

两个长度为 $n$ 的向量 $\mathbf{x}$ 和 $\mathbf{y}$ 求和 $\mathbf{z} = \mathbf{x} + \mathbf{y}$。

串行版本：一个for循环，`z[i] = x[i] + y[i]`，时间 $O(n)$。

并行版本（P个worker）：

1. **Scatter**：把 x 和 y 各切成 P 段，分发给 P 个 worker
2. **计算**：每个 worker 对自己那段做加法（并行）
3. **Gather**：把结果收集回来拼成完整的 z

---

## 十一、Case Study：分布式ML梯度更新 ⭐

梯度下降公式：

$$\theta^{(t+1)} = \theta^{(t)} + \varepsilon \sum_{p=1}^{P} \nabla_{\mathcal{L}}(\theta^{(t)}, D_p^{(t)})$$

- 每个worker p 用自己的数据 $D_p$ 算出本地梯度
- 需要把所有worker的梯度**加起来**
- 加完之后**每个worker都需要拿到总梯度**来更新参数

这恰好就是 **Allreduce** 操作！每个worker发送自己的梯度，Allreduce之后每个worker都得到梯度之和。

---

## 十二、为什么要用集合通信 ⭐

1. **编程方便**（Programming Convenience）：用一套定义好的原语表达复杂通信，不用自己写一堆Send/Recv
2. **性能好**（Performance）：结构化的模式可以被极致优化（比如Ring-Allreduce比朴素的全收全发快很多）
3. **应用广泛**：科学计算(HPC)、大数据处理、机器学习训练

---

## 十三、速查卡片

|原语|输入|输出|一句话描述|
|---|---|---|---|
|**Broadcast**|1个节点有完整数据|所有节点有完整数据|一人有，大家都有|
|**Reduce**|所有节点有数据|1个节点有聚合结果|大家交上来，汇总给一个人|
|**Scatter**|1个节点有完整数据|每个节点有一块|切蛋糕，一人一块|
|**Gather**|每个节点有一块|1个节点有完整数据|每人交一块，拼成整体|
|**Allgather**|每个节点有一块|所有节点有完整数据|每人一块，最后人人都有完整的|
|**Reduce-Scatter**|所有节点有数据|每个节点有一块聚合结果|先加起来再切块分掉|
|**Allreduce**|所有节点有数据|所有节点有聚合结果|全加起来，人人都有总和|