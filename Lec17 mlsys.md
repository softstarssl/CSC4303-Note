# Network Programming: Distributed ML and LLM Systems 复习笔记

> 一句话总结这一讲：模型越来越大 → 单卡装不下、训练太慢 → 用并行（数据并行/模型并行）+ 高效通信（AllReduce）来解决训练问题；推理阶段又有自己的痛点（LLM 自回归慢、prefill/decode 互相干扰），所以又有 continuous batching、P/D 分离、快速扩缩容这些技术。

---

## 0. 大背景（Background）

### 0.1 为什么需要 ML 系统（ML Systems）？

| 问题  | 没有 ML 系统 | 有 ML 系统（PyTorch / TensorFlow / JAX） |
| --- | -------- | ----------------------------------- |
| 代码量 | 44k 行代码  | ~100 行 Python                       |
| 时间  | 6 个月     | 几小时                                 |

**ML 系统 = 给研究员提供"系统抽象层"**，让他们专心做模型，不用自己造轮子。

### 0.2 模型越来越大（Scaling trend）

|模型|参数量|年份|
|---|---|---|
|Transformer|0.05B|2017|
|BERT|0.34B|2018|
|GPT-2|1.5B|2019|
|MegatronLM|8.3B|2020|
|GPT-3|175B|2021|
|MT-NLG|530B|2022|

**关键矛盾**：模型增长速度 >> GPU 显存增长速度

- GPT-3 175B × FP16 (16 bits = 2 bytes) = **350 GB**，A100 80GB 装不下
- GPT-3 训练在单张 A100 上需要 **3,100,000 GPU 小时 ≈ 330 年** ⚠️

→ 必须分布式训练（distributed training）

---

## 1. ML 训练基础（ML Training）

### 1.1 训练三阶段（必背！）

每次迭代（iteration）包含 3 步：

1. **前向传播（Forward propagation）**：输入一个 batch，经过各算子（operators）算出预测（prediction）
2. **反向传播（Backward propagation）**：从损失反向算出每个可训练参数的梯度（gradient） $\frac{\partial L(w)}{\partial w_i}$
3. **权重更新（Weight update）**：用梯度更新参数

### 1.2 梯度下降公式（必背！）

$$ \boxed{\theta^{(t)} = \theta^{(t-1)} + \varepsilon \cdot \nabla_{\mathcal{L}}(\theta^{(t-1)}, D^{(t)})} $$

- $\theta^{(t)}$：第 t 步的参数
- $\varepsilon$：学习率（learning rate）
- $\nabla_{\mathcal{L}}$：梯度 / 反向计算（gradient / backward computation）
- $D^{(t)}$：第 t 步的数据

> 注：PPT 上写的是 `+`，标准梯度下降是 `-`，这里 `+` 是因为定义了"负梯度方向"。考试别太纠结符号，写 `-` 是公认正确的。

### 1.3 深度神经网络（DNN）的本质

- **张量（Tensor）**：n 维数组，数据的载体
- **张量算子（Tensor algebra operator）**：例如卷积（convolution）、矩阵乘法（matmul）
- DNN = 一堆可训练的算子串起来解决复杂任务

---

## 2. 分布式训练之并行策略（Parallelism）

### 2.1 两大流派

- **数据并行（Data parallelism, DP）**：拆数据，每个 worker 持有完整模型副本
- **模型并行（Model parallelism, MP）**：拆模型，包括两种子类
    - 张量并行（Tensor parallelism, TP）
    - 流水线并行（Pipeline parallelism, PP）

### 2.2 数据并行（Data Parallelism）三步走

1. 把数据集分成多个 batch
2. 每个 GPU 拿一个 batch 做 forward / backward
3. 所有 GPU 的梯度做**聚合（aggregation）**

**关键问题**：怎么聚合梯度？→ 引出参数服务器 vs AllReduce

---

## 3. 梯度聚合方法（核心考点 ⭐）

### 3.1 Parameter Server（参数服务器）

- **两种角色**：
    - Parameter server：接收 workers 的梯度，做聚合，把新参数发回去
    - Workers：用自己那份数据算梯度，发给 PS
- **通信模式**：中心化（centralized communication）
- **致命缺点**：所有 worker 都跟 PS 通信 → **不能扩展到大量 workers**（带宽瓶颈在 PS）

### 3.2 AllReduce 操作

**AllReduce**：在多个设备上做 element-wise reduction（比如求和），所有设备最终都拿到完整结果。

```
rank 0: in0     rank 0: out
rank 1: in1  →  rank 1: out      其中 out[i] = sum(inX[i])
rank 2: in2     rank 2: out
rank 3: in3     rank 3: out
```

### 3.3 三种 AllReduce 实现 + 通信量对比（必背表格 ⭐⭐⭐）

设：N 个 workers，每个 worker 有 M 个参数

|方法|总通信量|描述|
|---|---|---|
|**Parameter Server**|$2 \times N \times M$|每个 worker 发 M 上去 + 收 M 回来|
|**Naïve AllReduce**|$N^2 \times M$|每个 worker 把 M 发给所有其他 N-1 个 worker|
|**Ring AllReduce**|$2 \times N \times M$|见下面推导|
|**Tree AllReduce**|$2 \times N \times M$|树形聚合 + 树形广播|

> **重点考点**：尽管 Ring 和 Tree 总通信量都是 $2NM$，但 **Ring AllReduce 比 Tree 和 PS 更高效、更可扩展**，原因见 §3.7。

### 3.4 Naïve AllReduce

- 每个 worker 把自己梯度发给其他所有 worker
- 通信量 = $N \times (N-1) \times M ≈ N^2 M$
- **问题**：跟 PS 一样，扩展性差（每个 worker 都要跟所有人通信）

### 3.5 Ring AllReduce（重点 ⭐⭐⭐）

把 N 个 worker 排成一个**环（ring）**，把 M 个参数切成 N 个 slice（每片 M/N）。

**Step 1 - Aggregation（聚合）**：

- 每个 worker 把一个 slice（M/N 参数）发给环上的下一个 worker
- 重复 N 次
- 结果：每个 worker 拥有**一个完整聚合后**的 slice（即 $r_i = a_i + b_i + c_i + d_i$）

**Step 2 - Broadcast（广播）**：

- 每个 worker 把自己手上聚合好的 slice 发给下一个
- 重复 N 次
- 结果：所有 worker 拥有完整的全部聚合结果

**通信量计算**： $$ \text{Total} = \underbrace{M \times N}_{\text{Aggregation}} + \underbrace{M \times N}_{\text{Broadcast}} = 2 \times M \times N $$

但更关键的是 **每个 worker 单独的通信量**：

- 每个 worker 每次发 M/N 个参数，共 2N 次
- **每个 worker 总共发 $2M$**（与 N 无关！⭐ 这才是 Ring 真正的优势）

### 3.6 Tree AllReduce

把 N 个 worker 排成一棵树。

- **Step 1 - Aggregation**：每个 worker 把 M 参数发给父节点，重复 $\log(N)$ 次
- **Step 2 - Broadcast**：每个 worker 把 M 参数发给子节点，重复 $\log(N)$ 次
- 总通信量：$2 \times N \times M$

### 3.7 Ring vs Tree vs PS 延迟对比（核心考点 ⭐⭐⭐）

延迟（Latency）= 单 worker 通信量 / 带宽

|方法|单 worker 通信量|延迟（Latency）|
|---|---|---|
|**Ring AllReduce**|$\frac{M}{N} \times 2N = 2M$|$\frac{2M}{\text{bandwidth}}$ ⭐ 与 N 无关|
|**Tree AllReduce**|$M \times 2\log(N)$|$\frac{2M\log(N)}{\text{bandwidth}}$|
|**Parameter Server**|$M \times N$（对 PS 来说）|$\frac{MN}{\text{bandwidth}}$|

**结论：Ring AllReduce 最强**，原因：

1. ✅ **延迟最优（best latency）**：每个 worker 只发 $2M$，与 worker 数无关
2. ✅ **负载均衡（balanced workload）**：每个 worker 发的量相同
3. ✅ **可扩展性强（scalable）**：N 增大时延迟不增长

---

## 4. 模型并行（Model Parallelism）

### 4.1 为什么要模型并行？

数据并行的硬伤：**单 GPU 装不下模型**就没办法。

- 例子：GPT-3 350GB > A100 80GB → 必须**切分模型（partition the model）**

### 4.2 张量模型并行（Tensor Model Parallelism, TP）

**核心思想**：在**一个 layer 内部**切分参数 / 梯度。

考虑矩阵乘 $y = x \times W$（$y$ 是输出，$x$ 是输入，$W$ 是参数）：

**方式一：按列切 W（partition output）**

- GPU1: $y_1 = x \times W_1$
- GPU2: $y_2 = x \times W_2$
- 拼接：$y = [y_1, y_2]$

**方式二：按行切 W（reduce output）**

- GPU1: $y_1 = x_1 \times W_1$
- GPU2: $y_2 = x_2 \times W_2$
- 求和：$y = y_1 + y_2$

### 4.3 流水线模型并行（Pipeline Model Parallelism, PP）

**核心思想**：把模型按 layer 切成多个 stage，分布到不同 GPU 上，像流水线一样跑。

**朴素切分的问题（必考⭐）**：

- 同一时刻只有一个 GPU 在工作 → 大量 GPU 空闲（idle）
- → **资源利用率低（under-utilization）**、**吞吐量低（low throughput）**

**优化：micro-batch 流水线（GPipe 思想）**：

- **mini-batch**：每次迭代处理的样本总数
- **micro-batch**：把 mini-batch 再切成更小的批
- 把 micro-batch 一个接一个塞入流水线 → **重叠 forward 和 backward**

### 4.4 流水线效率公式：Bubble Fraction（必背 ⭐⭐⭐）

设：

- $m$：mini-batch 中 micro-batch 的数量
- $p$：流水线 stage 数（等于 GPU 数）
- $t_f$：每个 stage 处理一个 micro-batch 的 forward 时间
- $t_b$：每个 stage 处理一个 micro-batch 的 backward 时间

总时间分三段：

- 启动期（warm-up）：$m \times t_f$（其实是 pipeline 填满的时间）
- 流水线饱和：$(p-1)(t_f + t_b)$
- 结束期：$m \times t_b$

**Bubble Fraction（气泡比例，浪费的比例）**： $$ \boxed{\text{BubbleFraction} = \frac{(p-1) \times (t_f + t_b)}{m \times t_f + m \times t_b} = \frac{p-1}{m}} $$

**怎么减小 bubble**？

- 增大 $m$（增加 micro-batch 数）
    - 方法 A：增大 mini-batch → ⚠️ 可能损失精度（accuracy loss）
    - 方法 B：减小 micro-batch size → ⚠️ 减小 GPU 利用率
- 减小 $p$（减少 pipeline 深度）→ ⚠️ 但每个 stage 变大，可能装不下

### 4.5 Pipeline 的内存问题

**问题**：要保留**所有 micro-batch** 的中间激活（intermediate activations），等反向传播时用 → 内存爆炸

**解决方案**：限制"in-flight"（在飞行中的）micro-batch 数量

- 例如 **1F1B（One Forward One Backward）调度**：每个 stage 上 forward 一个就立刻做对应的 backward

---

## 5. 数据并行 + 模型并行 组合

### 5.1 CNN 的并行示例（经典讨论 ⭐）

|层类型|计算占比|参数占比|中间激活|适合的并行|
|---|---|---|---|---|
|卷积层（Convolutional）|90-95%|5%|很大|**数据并行**|
|全连接层（Fully-connected）|5-10%|95%|很小|**张量模型并行**|

**为什么这么分？**

- 卷积层：参数少（通信便宜），但计算重 → DP 让多个 GPU 分摊计算
- FC 层：参数多（通信贵），中间激活小 → TP 直接切参数，避免每次都同步大量梯度

### 5.2 Megatron-LM 的扩展性

- 单纯 model parallel：8 GPU 时 weak scaling 还有 77%
- **Model + Data Parallel**：扩到 512 GPU 还能保持 74%

### 5.3 三种并行的优缺点总结（必背表格 ⭐⭐）

||Data Parallelism|Tensor Model Parallelism|Pipeline Model Parallelism|
|---|---|---|---|
|**Pros**|① 可大规模并行<br>② forward/backward 时不需通信|① 支持训大模型<br>② 对参数多的模型高效|① 支持大 batch 训练<br>② 对深层模型高效|
|**Cons**|① 装不下大模型<br>② 参数多时不可扩|① 扩展性有限<br>② forward/backward 中要传中间结果|① 利用率受限：有 bubble|

---

## 6. ML 推理（ML Serving）

### 6.1 什么是 ML serving？

把训练好的模型部署成在线推理服务，处理海量请求。

- Facebook 每天数十万亿次请求
- AWS 上 inference 占 AI 成本的 90%
- 推理 = **只做 forward pass**（不需要反向）

### 6.2 推理的三大目标

1. **自动扩缩容（auto-scale）**：动态适应请求量
2. **性能 / SLO 感知（Performance/SLO-aware）**
    - 满足响应时间 SLO（Service-Level Objective），如：98% 请求 < 500ms
    - 高吞吐（throughput），常用 RPS（Requests Per Second）衡量
3. **成本有效（Cost-effective）**：提高资源利用率

### 6.3 批处理（Batching）的权衡

- ✅ 增大 batch size → 并行度高 → **吞吐量高**
- ❌ 增大 batch size → 每个请求要等 batch 凑齐 → **延迟变高**

→ **Throughput vs Latency trade-off**（吞吐 vs 延迟权衡）

---

## 7. LLM 推理（核心考点 ⭐⭐⭐）

### 7.1 自回归（Autoregressive）模式

LLM 一次只生成一个 token，每次都要把之前所有 token 喂进去。

**两个阶段**：

- **Prefill phase（预填充阶段，第 0 次迭代）**：一次性处理**所有输入 token**（input prompt）
- **Decoding phase（解码阶段，之后每次迭代）**：
    - 处理**前一次迭代生成的单个 token**
    - 利用之前所有 token 的 attention key & value

### 7.2 KV Cache（键值缓存）

- 把之前 token 的 attention keys 和 values 存下来 → 避免重新计算
- ⚠️ **代价：占大量 GPU 显存**
- 例：GPT-3 175B，每个请求的 KV cache 要 **3GB GPU 显存**
- → 同时只能处理少量请求

### 7.3 LLM 推理的现实挑战

- 跑 GPT-3 175B (FP16) **至少需要 10 张 A100-40GB**
- 生成 256 tokens 大约要 **~20 秒**

### 7.4 静态批处理的问题（Static Batching）

- 不同请求长度不同 → 有的早结束、有的晚结束
- ❌ **Idle GPU cycles**（GPU 空转）
- ❌ **新请求要等当前 batch 全完才能开始**

### 7.5 连续批处理（Continuous Batching, 必考 ⭐⭐⭐）

来源：**Orca: A Distributed Serving System for Transformer-Based Generative Models, OSDI'22**

**核心思想**：在**iteration 粒度**而非 batch 粒度调度

- 每完成一次迭代，就检查：
    - 哪些请求完成了？→ 立刻释放，腾出 slot
    - 有没有新请求？→ 立刻加进来

**优点**：

- ✅ 更高 GPU 利用率
- ✅ 新请求可以立刻加入

**例子流程**（PPT 上的图）：

- 初始：R1, R2 在跑
- 收 R3 → R3 加入
- R2 完成（输出 EOS）→ 释放 → R4 加入
- ...

**局限性**：**prefill 和 decoding 互相干扰（interference）**

---

## 8. SOTA LLM 系统（高级话题）

### 8.1 LLM 推理延迟指标（必背 ⭐⭐）

$$ \boxed{\text{Latency} = \text{TTFT} + \text{TPOT} \times #\text{Token}} $$

- **TTFT (Time To First Token)**：首 token 时间 = prefill 阶段耗时
- **TPOT (Time Per Output Token)**：每个输出 token 的时间 = decoding 阶段单 token 耗时

**不同应用对 TTFT/TPOT 的要求**：

|应用|TTFT 要求|TPOT 要求|
|---|---|---|
|Chat|低（< 1s）|匹配阅读速度（~100ms）|
|Search|很低（~200ms）|匹配阅读速度（~100ms）|
|Program|很低（~200ms）|很低（~50ms）|

### 8.2 Prefill-Decoding 干扰（核心 ⭐⭐⭐）

|阶段|计算特性|
|---|---|
|**Prefill**|**Compute-bound（计算密集型）**：处理大量输入 token|
|**Decoding**|**Memory-bound（访存密集型）**：每次只算一个 token，频繁读 KV cache|

**问题**：把它们 batch 在一起 → 同时拖累 TTFT 和 TPOT

- decoding 请求要等长 prefill 跑完 → TPOT 升高
- prefill 请求被 decoding 抢占 → TTFT 升高

### 8.3 P/D 分离（Disaggregated Prefill and Decoding）⭐⭐

参考：**DistServe: Disaggregating Prefill and Decoding for Goodput-optimized Large Language Model Serving, OSDI'24**

**核心思路**：把 prefill 和 decoding 放到**不同的 GPU 实例**上

||Prefill Instance|Decoding Instance|
|---|---|---|
|优化目标|TTFT|TPOT|
|并行策略|各自独立选|各自独立选|
|资源分配|各自独立配|各自独立配|
|中间通信|KV Cache transfer ↓||

**优势**：

- ✅ 完全消除 prefill-decoding 干扰
- ✅ 把 SLO 满足问题拆成两个独立的优化问题

**例子（吞吐对比）**：

- Colocation：Max RPS = min(prefill, decode) = **1.6 rps/GPU**
- Disaggregation (2P1D)：Max RPS = min(5.6×2, 10) / 3 GPU = **3.3 rps/GPU**（翻倍）

**挑战**：

- KV-Cache 传输的通信开销
- 端到端性能优化难（受 workload pattern, SLO, 并行策略, 资源分配影响）

### 8.4 快速 LLM 扩缩容（Fast LLM Scaling）

**为什么难？**

- 资源占用大：模型几百 GB ~ 几 TB
- 模型多：HuggingFace 上 >2M 模型
- 请求模式动态、突发：几分钟内 demand 可能涨 10x

**已有方案的问题**：

|方案|问题|
|---|---|
|从远端（如 S3）加载|慢、并发拉模型时带宽抢占|
|过度配置 GPU|贵、空闲浪费|
|在 host memory / SSD 缓存|多数模型 keep-alive < 15 秒；高 miss 率回落到慢 SSD|

**FaaScale 关键洞察**：

1. 利用 GPU 集群高速互联（200-400 Gbps RDMA）→ **快速模型多播（fast model multicast）**
2. 在模型加载时就开始推理 → **Execute-while-load**（边加载边执行）

参考：**FaaScale: Unlocking Fast LLM Scaling for Serverless Inference, MLSys'26**

---

## 9. 速查总表（考前最后看一眼 ⚡）

### 9.1 通信量（N 个 workers，M 参数）

|方法|总通信|单 worker|延迟特点|
|---|---|---|---|
|Parameter Server|$2NM$|$M$（PS 端 NM）|中心化瓶颈|
|Naïve AllReduce|$N^2 M$|$(N-1)M$|不可扩|
|Ring AllReduce|$2NM$|$2M$|**与 N 无关，最优**|
|Tree AllReduce|$2NM$|$2M\log N$|对数级|

### 9.2 关键公式

- 梯度下降：$\theta^{(t)} = \theta^{(t-1)} \pm \varepsilon \nabla \mathcal{L}$
- Pipeline Bubble Fraction：$\frac{p-1}{m}$
- LLM Latency：$\text{TTFT} + \text{TPOT} \times #\text{Token}$

### 9.3 易错点

1. ⚠️ Ring AllReduce 总通信量也是 $2NM$，但**单 worker 通信量是 $2M$**，这才是它强的关键
2. ⚠️ Tensor parallelism 是切**层内**参数；Pipeline parallelism 是切**层间**
3. ⚠️ Prefill = compute-bound；Decoding = memory-bound（不要记反！）
4. ⚠️ KV cache 是为了**避免重计算**，存的是 attention 的 K 和 V
5. ⚠️ Continuous batching 是 **iteration 级**调度，不是 batch 级
6. ⚠️ Bubble Fraction 公式中 $p$ 是 stage 数，$m$ 是 micro-batch 数