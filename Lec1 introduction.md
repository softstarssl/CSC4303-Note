# 计算机网络基础 (Network Overview) - 傻瓜复习版

**课程:** Network Programming | **讲师:** Minchen Yu | **学期:** Spring 2026

---

## 1. 网络是怎么连接的？(Basic Building Blocks)

想象一下，如果有两台电脑（**Nodes**）要说话，最简单的办法是拉一根线（**Link**）。
但如果全世界几十亿台电脑都要互联，每两台之间都拉一根线，地球就被线缠绕爆炸了。这叫**不可扩展 (Not Scalable)**。

### 解决方法：多路复用 (Multiplexing)
既然不能每人拉一根专线，那就大家**共享**资源。这就需要中间有个东西来指挥交通，这个东西叫**交换机 (Switch)**。

这里有两种共享资源的老派 vs 新派做法（**考试常考对比**）：

#### A. 电路交换 (Circuit Switching) - 老派
*   **例子**：以前的老式电话。
*   **原理**：打电话前，先占住一条线。只要我不挂电话，这条线就是我的，我不说话线也闲着，别人不能用。
*   **缺点**：浪费资源，效率低。

#### B. 分组交换 (Packet Switching) - 新派（现在的互联网）
*   **例子**：寄信，或者发微信。
*   **原理**：把你要发的大坨数据，切成一小块一小块的，每一块叫一个**包 (Packet)**。
*   **统计多路复用 (Statistical Multiplexing)**：谁有数据谁就发，大家排队用线路。
*   **存储转发 (Store and forward)**：路由器收到一个包，先存下来，看清楚地址，再发给下一个。
*   **优点**：效率高，大家挤一挤，线路利用率高。
*   **缺点**：人多了会堵车（拥塞）。

---

## 2. 网络性能指标 (Performance Metrics) - **⚠️ 必考公式区**

考试如果问你“网络好不好”，通常看这四个指标：

1.  **延迟 (Latency / Delay)**：数据从这边发出来，到那边收到，用了多久？
2.  **容量/带宽 (Capacity / Bandwidth)**：单位时间能通过多少数据？（水管有多粗）。
3.  **抖动 (Jitter)**：延迟忽大忽小，不稳定的程度。
4.  **丢包/可靠性 (Loss / Reliability)**：会不会半路把东西弄丢了？

### 核心知识点：延迟的四个组成部分 (Packet Delay)
这是**计算题**的重灾区！一个包在路上的总时间 = 4个时间之和。

$$ \text{Total Delay} = d_{\text{prop}} + d_{\text{trans}} + d_{\text{proc}} + d_{\text{queue}} $$

1.  **传播延迟 (Propagation Delay, $d_{\text{prop}}$)**
    *   **含义**：信号在物理线路上传输的时间（光跑过这段路要多久）。
    *   **公式**：
        $$ d_{\text{prop}} = \frac{\text{Distance (距离)}}{\text{Speed of Light (光速)}} $$
    *   **特点**：只跟**路程长短**有关，跟包的大小无关。

2.  **传输延迟 (Transmission Delay, $d_{\text{trans}}$)**
    *   **含义**：把数据包推到线路上去需要的时间（你的网卡吐出数据要多久）。
    *   **公式**：
        $$ d_{\text{trans}} = \frac{\text{Packet Size (包大小)}}{\text{Link Bandwidth (链路带宽)}} $$
    *   **特点**：跟**包的大小**和**网速**有关。

3.  **处理延迟 (Processing Delay, $d_{\text{proc}}$)**
    *   **含义**：路由器收到包，拆开看一眼“要去哪”，这需要动脑子的时间。
    *   **特点**：通常很短，取决于路由器快不快。

4.  **排队延迟 (Queuing Delay, $d_{\text{queue}}$)**
    *   **含义**：前面堵车了，包在缓冲区里排队等待的时间。
    *   **特点**：最不可控，取决于当时网络堵不堵。

---

### 传输模式：Store & Forward vs Cut-through
*   **Store & Forward (存储转发)**: 路由器必须把整个包收齐了（收完屁股），才开始往下一站发。
    *   **延迟计算**: 每一跳都要完整的 $d_{\text{trans}}$。
*   **Cut-through (直通)**: 路由器看到包头（知道去哪了），还没收完包屁股，就开始往下一站发。
    *   **延迟计算**: 会比上面那个快。

---

## 3. 带宽计算实战 (Bandwidth Calculation) - **⚠️ 经典计算题**

**场景 (Slide 17)**：
*   距离：$5 \times 10^6$ 米
*   光速：$2 \times 10^8$ 米/秒
*   链路带宽：100 Mbps ($100 \times 10^6$ bits/sec)
*   包大小：1250 bytes = 10,000 bits ($10 \text{ kbits}$)
*   协议：发一个包，等对方回一个ACK（确认收到），再发下一个。ACK很小，忽略发送时间。

**推导过程**：

1.  **算传播延迟 ($d_{\text{prop}}$)**:
    $$ \frac{5 \times 10^6 \text{ m}}{2 \times 10^8 \text{ m/s}} = 0.025 \text{ s} = 25 \text{ ms} $$
    *注意：这是一趟的时间。往返（RTT）就是 $25 \times 2 = 50 \text{ ms}$。*

2.  **算传输延迟 ($d_{\text{trans}}$)**:
    $$ \frac{10,000 \text{ bits}}{100 \times 10^6 \text{ bits/s}} = 0.0001 \text{ s} = 0.1 \text{ ms} $$

3.  **算总时间 (Total Time)**:
    发过去（传+跑） + 确认回来（跑）
    $$ \text{Total} = 0.1 \text{ ms (发)} + 25 \text{ ms (去)} + 25 \text{ ms (回)} = 50.1 \text{ ms} $$

4.  **算有效带宽 (Effective Bandwidth)**:
    你在 50.1 ms 里实际只传了 10 kbits 的数据。
    $$ \text{Effective BW} = \frac{\text{Data Size}}{\text{Total Time}} = \frac{10 \text{ kbits}}{50.1 \text{ ms}} \approx 200 \text{ kbits/sec} $$

**结论**：虽然网线是 100 Mbps 的，但因为你发一个等一个（Stop & Wait），实际速度只有 200 kbps。亏大了！
*解决方法：一次多发几个包（流水线），以后会学。*

---

## 4. 网络协议与可靠性 (Protocols & Reliability)

网络是不可靠的，所以我们需要**协议 (Protocol)** 来约定规矩。

### 常见问题与解决方案 (Problems & Solutions) - **⚠️ 填空/选择题考点**

| 问题 (Problem) | 现象 | **解决方案 (Solution)** |
| :--- | :--- | :--- |
| **丢包 (Lost Data)** | 发出去的东西石沉大海。 | **超时重传 (Timeout & Retransmit)**：设个闹钟，时间到了没收到回复(ACK)，就重发。 |
| **数据损坏 (Corruption)** | 收到的数据是乱码（0变1）。 | **校验和 (Checksum)**：发之前算个数学题附在后面，收到后重算一遍，对不上就是坏了。 |
| **乱序 (Out of Order)** | 先发的包后到，后发的先到。 | **序列号 (Sequence Numbers)**：给每个包编个号（1, 2, 3...），接收方按号拼装。 |
| **拥塞 (Congestion)** | 大家都发数据，路由器缓存爆了。 | **拥塞控制 (Congestion Control)**：发送方发现丢包了，就自觉减慢发送速度。 |

---

## 5. 互联网架构 (Internet Architecture)

*   **Internet**: 网络的网络 (Network of networks)。
*   **ISP**: 互联网服务提供商（比如电信、移动），它们互相连接。
*   **DNS (Domain Name System)**: 互联网的通讯录。
    *   作用：把人类能看懂的 `www.google.com` 翻译成机器能看懂的 IP 地址 `142.256.46.238`。
*   **Routing (路由)**: 互联网的导航。路由器负责指路，把包从源头一步步导向目的地。

---

## 6. 分层模型 (Layering) - **⚠️ 核心概念**

为了不让系统太复杂，网络设计采用了**分层 (Layering)** 的思想。每一层只管自己的事，把复杂的藏起来（Black box）。

### 5层参考模型 (Reference Model) - 从上到下

1.  **应用层 (Application Layer)**
    *   **干啥的**：给用户程序提供服务。
    *   **协议**：HTTP (网页), DNS (域名), SMTP (邮件)。
    *   **数据叫法**：Message。

2.  **传输层 (Transport Layer)**
    *   **干啥的**：负责端到端（End-to-End）的数据传输，管可靠性。
    *   **协议**：TCP (可靠), UDP (快但不可靠)。
    *   **数据叫法**：Segment / Datagram。

3.  **网络层 (Network Layer)**
    *   **干啥的**：负责寻址和路由（找路），把包跨网络送过去。
    *   **协议**：**IP** (核心), BGP。
    *   **数据叫法**：Packet。

4.  **链路层 (Link Layer)**
    *   **干啥的**：负责相邻两个节点之间（比如你的电脑到路由器）的传输。
    *   **协议**：Ethernet (以太网), 802.11 (Wi-Fi)。
    *   **数据叫法**：Frame。

5.  **物理层 (Physical Layer)**
    *   **干啥的**：发光、发波、发电流。
    *   **介质**：光纤、双绞线、无线电波。
    *   **数据叫法**：Bit。

### 核心概念：封装 (Encapsulation)
*   发数据时，就像俄罗斯套娃。应用层数据 -> 加个TCP头 -> 加个IP头 -> 加个链路头 -> 变成电信号发出去。
*   收数据时，一层层剥开。

### 核心概念：沙漏模型 (Hourglass Model)
*   **IP协议**在最中间（细腰）。
*   上面支持各种应用（Web, Email...）。
*   下面支持各种硬件（光纤, 铜线, 卫星...）。
*   **IP over anything, anything over IP**：IP 兼容性极强，是互联网的核心。

---

## ⚠️ 考试默写小抄 (Cheat Sheet)

1.  **Packet Switching vs Circuit Switching**: Packet 是统计复用，效率高但有拥塞；Circuit 是独占资源，浪费但稳定。
2.  **Delay 公式**: Total = Prop + Trans + Proc + Queue。
    *   Prop = 距离 / 光速
    *   Trans = 大小 / 带宽
3.  **可靠性机制**:
    *   丢包 -> Timeout
    *   坏包 -> Checksum
    *   乱序 -> Sequence Number
4.  **5层模型**: Application -> Transport -> Network -> Link -> Physical.
5.  **Bottleneck Link (瓶颈链路)**: 整个网络传输速度取决于**最慢**的那一段链路。