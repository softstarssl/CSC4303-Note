# 计算机网络概论 (Network Overview) - 傻瓜复习版

## 1. 网络是咋连起来的？(Basic Building Blocks)

想象你要给隔壁宿舍传纸条，这就是最基础的网络。

### 核心概念
*   **Links (链路)**: 就是网线、光纤或者无线电波，相当于**马路**。
*   **Nodes (节点)**: 电脑、路由器、交换机，相当于**路口的检查站**或者**目的地**。
*   **Scalability (可扩展性)**: 如果每个人之间都拉一根线，人多了线就乱成一锅粥了（Full Mesh）。所以我们需要**Switch (交换机)** 来帮忙转发，不能两两直连。

### 怎么共享马路？(Multiplexing)
大家都想上网，网线只有一根，怎么办？
*   **Multiplexing (多路复用)**: 意思是大家**共享**资源。
*   **Statistical Multiplexing (统计多路复用)**: 这是**Packet Switching**的核心。谁有数据谁就发，没数据的就闭嘴，利用率最高。

---

## 2. 两种核心的数据传输方式 (重点！)

考试必考对比！想象你在打电话 vs 你在寄快递。

### A. 电路交换 (Circuit Switching) - "老古董"
*   **原理**: 打电话模式。在你通话期间，这条线**独占**给你，别人不能用。
*   **优点**: 稳定，没人跟你抢网速。
*   **缺点**: 浪费！你如果不说话，线路也占着，别人急死也用不了。
*   **关键词**: `Reserved Resources` (预留资源), `Not scalable` (难扩展).

### B. 分组交换 (Packet Switching) - "现在的互联网"

*   **原理**: 寄快递模式。把你的大文件切成一个个小包 (**Packets**)，每个包自己找路去终点。
*   **Store and Forward (存储转发)**: 路由器收到一个包，先存下来，看清楚地址，再发给下一个。
*   **优点**: **Efficiency (效率高)**！大家混着用，谁也不闲着。
*   **缺点**: 可能会堵车 (**Congestion**)。
    *   **Buffering (缓冲)**: 堵车了先在路由器排队。
    *   **Drop (丢包)**: 队伍排满了，新来的包直接扔掉。

---

## 3. 网络的四大指标 (Performance Metrics)

这是用来衡量网络“好不好”的尺子。

1.  **Latency / Delay (延迟)**: 数据从起点**第一个bit**发出，到终点**第一个bit**收到，花了多久？（反应快不快）
2.  **Capacity / Bandwidth (带宽)**: 一秒钟能塞多少数据过去？（水管粗不粗）
3.  **Jitter (抖动)**: 延迟忽大忽小，一会快一会慢。（玩游戏最怕这个）
4.  **Loss / Reliability (丢包率)**: 数据会不会半路丢了？

---

## 4. 延迟的数学计算 (考试重灾区！！)

这个公式必须背下来，而且要理解每一项是谁决定的。

### 总延迟公式
$$ Total\ Delay = T_{prop} + T_{trans} + T_{proc} + T_{queue} $$

#### 详细拆解：
1.  **传播延迟 (Propagation Delay, $T_{prop}$)**
    *   **定义**: 信号在物理线路上跑的时间。
    *   **公式**: $$ T_{prop} = \frac{Distance (距离)}{Speed\ of\ Light (光速)} $$
    *   **谁决定的**: 链路长度。哪怕你网速无限快，从中国到美国也要跑光缆的时间。
    *   *注*: 光速通常取 $2 \times 10^8 m/s$ 或 $3 \times 10^8 m/s$。

2.  **传输延迟 (Transmission Delay, $T_{trans}$)**
    *   **定义**: 把数据推到链路上的时间。
    *   **公式**: $$ T_{trans} = \frac{Packet\ Size (包大小)}{Bandwidth (链路带宽)} $$
    *   **谁决定的**: 网速（带宽）和文件大小。这是你可以花钱升级宽带解决的。

3.  **处理延迟 (Processing Delay, $T_{proc}$)**
    *   **定义**: 路由器收到包，拆开看一眼去哪，这个思考的时间。
    *   **谁决定的**: 路由器的CPU速度。

4.  **排队延迟 (Queuing Delay, $T_{queue}$)**
    *   **定义**: 路由器太忙了，包在缓冲区排队的时间。
    *   **谁决定的**: 网络拥堵程度（Traffic Load）。

### 两种转发模式的计算差异 (Store & Forward vs Cut-through)

假设有 $N$ 个路由器（也就是 $N+1$ 条链路），包大小 $L$，带宽 $R$，传播延迟 $P$。

*   **Store & Forward (存储转发 - 默认模式)**:
    *   必须等整个包收完了，才能发给下一站。
    *   **公式**: $$ Delay = (N+1) \times (T_{trans} + T_{prop}) $$
    *   *解释*: 每一段都要重新推一次包。

*   **Cut-through (直通转发)**:
    *   只要看到包头地址，马上就开始往下一站发，不等包收完。
    *   **公式**: $$ Delay = T_{prop\_total} + T_{trans} $$
    *   *解释*: 只有第一站需要完整的推包时间，后面就像流水线一样。

---

## 5. 停止等待协议的效率计算 (Stop & Wait Example)

**场景**: 发一个包，等一个ACK（确认收到），再发下一个。
**Slide 17 的经典计算题**:

*   **已知**:
    *   距离: $5 \times 10^6 m$
    *   光速: $2 \times 10^8 m/s$
    *   带宽: $100 Mbps$
    *   包大小: $10 kbits$ ($1250 bytes$)
    *   ACK大小: 忽略不计 ($0$)

*   **步骤 1: 算单向传播时间 ($T_{prop}$)**
    $$ T_{prop} = \frac{5 \times 10^6}{2 \times 10^8} = 0.025s = 25ms $$

*   **步骤 2: 算推包时间 ($T_{trans}$)**
    $$ T_{trans} = \frac{10 \times 10^3}{100 \times 10^6} = 0.0001s = 0.1ms $$

*   **步骤 3: 算一个来回的总时间 (RTT + Trans)**
    *   发过去要 $25ms + 0.1ms$。
    *   ACK 回来要 $25ms$ (ACK很小，忽略传输时间)。
    *   总时间 = $25 + 0.1 + 25 = 50.1 ms$。

*   **步骤 4: 算有效带宽 (Effective Bandwidth)**
    *   在这 $50.1ms$ 里，你只发了 $10 kbits$ 的数据。
    *   $$ Effective\ BW = \frac{Data}{Total\ Time} = \frac{10 kbits}{50.1 ms} \approx 200 kbps $$
    *   **结论**: 虽然你有 $100Mbps$ 的带宽，但因为协议太傻（停下来等），实际只有 $200kbps$。**解决办法是 Pipeline (流水线发送)**。

---

## 6. 如何保证可靠性？(Reliability)

网络是不可靠的，我们需要机制来补救。

| 问题 (Problem)            | 解决方案 (Solution) | 英文术语                      |
| :---------------------- | :-------------- | :------------------------ |
| **数据丢了** (Lost Data)    | 超时重传            | **Timeout & Retransmit**  |
| **数据坏了** (Corrupted)    | 加个校验和，算不对就扔     | **Checksum**              |
| **顺序乱了** (Out of Order) | 给每个包编个号，按序号排队   | **Sequence Numbers**      |
| **对方收到了吗？**             | 对方回一个“收到”       | **ACK (Acknowledgement)** |

---

## 7. 分层模型 (Layering) - 必考概念

把网络功能像**千层饼**一样叠起来，每一层只管自己的事。

### 为什么要分层？(Modular Approach)
*   **Black Box (黑盒)**: 不需要知道下层怎么实现的，只要能用就行。
*   **Interoperability (互操作性)**: 换了Wifi不用重写浏览器，因为下层变了不影响上层。

### 5层参考模型 (Reference Model)
*(口诀: Please Do Not Throw Sausage Pizza Away - 物理, 链路, 网络, 传输, 会话, 表示, 应用。但课件里简化成了5层)*

1.  **Application (应用层)**: HTTP, DNS。程序直接打交道的地方。
2.  **Transport (传输层)**: TCP, UDP。负责端到端 (**End-to-End**) 的数据传输。
3.  **Network (网络层)**: IP。负责路由 (**Routing**)，把包从源头送到目的地。
4.  **Link (链路层)**: Ethernet, Wifi。负责相邻两个节点之间的数据帧传送。
5.  **Physical (物理层)**: 光纤, 电缆。负责发 0 和 1 的电信号。

### 封装 (Encapsulation)
*   数据每下一层，就会被套上一个**Header (信封)**。
*   应用层数据 -> 加TCP头 -> 加IP头 -> 加链路头。
*   **Demultiplexing (解复用)**: 收到包时，通过 Header 里的字段（如端口号、协议号）知道该交给上一层的哪个协议处理。

### 沙漏模型 (The Hourglass Model)
*   **IP (Internet Protocol)** 在最中间，最细。
*   **含义**: 下面可以接各种物理设备（光纤、无线），上面可以接各种应用（Web、Email），中间必须都走 **IP** 协议。IP 是互联网通用的“普通话”。

---

## 8. 互联网核心组件 (Internet Components)

*   **DNS (Domain Name System)**: 互联网的通讯录。
    *   作用: 把人能看懂的 `www.google.com` 翻译成机器能看懂的 IP 地址 `142.256.46.238`。
*   **Router (路由器)**: 也就是 Layer 3 设备。
    *   作用: 查地图，转发包。

---

## 考试默写小抄 (Cheat Sheet)

1.  **Delay 公式**: $Prop + Trans + Queue + Proc$
2.  **Prop 公式**: $Distance / Speed$
3.  **Trans 公式**: $Size / Bandwidth$
4.  **Packet Switching 优点**: Statistical Multiplexing (Efficiency).
5.  **Packet Switching 缺点**: Congestion (Loss, Delay).
6.  **Reliability 机制**: Sequence Numbers, Checksum, ACK, Timeout.
7.  **5层模型**: App -> Transport -> Network -> Link -> Physical.
8.  **IP Waist**: IP 协议是连接底层硬件和上层应用的唯一桥梁。