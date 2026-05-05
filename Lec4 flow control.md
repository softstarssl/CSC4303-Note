# TCP 流量控制 (Flow Control) - 傻瓜复习版

## 1. 为什么要搞流量控制？(The Goal)
*   **核心目的**: 匹配发送速度和接收能力 (Match transmission speed to reception capacity)。
*   **后果**: 如果不控制，接收方处理不过来，数据就会丢失 (Loss)，然后就要重传，效率极低。

---

## 2. 进化史：从笨办法到聪明办法

### 阶段一：停等协议 (Stop-and-Wait)
*   **原理**: 发一个包，停下来等对方说“收到了(ACK)”，再发下一个。
*   **缺点**: 极其慢！就像送外卖，送一单必须回店里打卡才能送下一单。
*   **效率公式 (Efficiency)**:
    $$ \text{Efficiency} = \frac{\text{Transmission Time}}{\text{RTT} + \text{Transmission Time}} $$
    *   如果网络延迟 ($RTT$) 很大，带宽利用率可能只有 1% 甚至更低。

### 阶段二：滑动窗口 (Sliding Window)
*   **原理**: 允许同时有 $W$ 个包在路上跑，不用等确认。
*   **流水线 (Pipelining)**: 就像铺满了传送带。
*   **核心公式：带宽延迟积 (Bandwidth-Delay Product)**
    *   要把管道填满，你需要发多少数据？
    $$ \text{Capacity} = \text{Bandwidth} (B) \times \text{Round Trip Time} (2D) $$
    *   **考试题**: 如果带宽 $B=1Mbps$，单向延迟 $D=50ms$，包大小 $10kb$，窗口 $W$ 要设多大才能跑满网速？
        1.  $RTT = 2 \times 50ms = 100ms = 0.1s$
        2.  管道容量 $= 1,000,000 \text{ bps} \times 0.1s = 100,000 \text{ bits} = 100 \text{ kb}$
        3.  $W = 100 \text{ kb} / 10 \text{ kb} = 10 \text{ packets}$

---

## 3. 滑动窗口的两种流派 (GBN vs SR)

**考试必考区别！**

### A. 回退 N 步 (Go-Back-N, GBN)
*   **接收方**: 只收**按顺序**的包。如果收到了乱序的（比如收到了1，3，没收到2），**直接丢掉3**，也不发ACK。
*   **发送方**: 只要有一个包超时（比如2号包丢了），**从2号开始，后面所有发过的包（2, 3, 4...）全部重发**。
*   **特点**: 接收方简单（只需要存一个变量），发送方累死。

### B. 选择重传 (Selective Repeat, SR)
*   **接收方**: 收到乱序的包（比如1，3），先把3**缓存**起来，发个ACK告诉对方“3收到了，但我还在等2”。
*   **发送方**: 只有2号超时了？**只重发2号**。
*   **特点**: 效率高，但两边都要复杂的缓存。

### C. 序列号需要多少？(Sequence Numbers)
如果要避免混淆，序列号范围必须足够大：
*   **Go-Back-N**: 序列号空间 $\ge W + 1$
*   **Selective Repeat**: 序列号空间 $\ge 2W$ (**考试坑点**：SR需要两倍窗口大小的序号，不然新旧窗口会重叠)
![[Pasted image 20260505151707.png]]
---

## 4. TCP 的具体实现 (TCP Specifics)

### TCP 头部关键字段
*   **Sequence Number**: 字节流的序号（TCP是数**字节**的，不是数包的）。
*   **ACK Number**: 期望收到的下一个字节序号。
*   **Advertised Window (Win)**: **核心！** 接收方告诉发送方：“我的缓存还剩多少空位”。
* checksum ，和 UDP 的 checksum 差不多

### 流量控制机制 (Flow Control Mechanism)
1.  **接收方 (Receiver)**: 有个缓存池 (Buffer)。
    *   `LastByteRcvd` - `LastByteRead` = 已经收到但App还没拿走的数据。
    *   **AdvertisedWindow** = `MaxBuffer` - (已经收到但没拿走的数据)。
    *   接收方把这个 `AdvertisedWindow` 放在 TCP 头里发给发送方。
2.  **发送方 (Sender)**:
    *   必须保证：**已发送未确认的数据量 $\le$ 对方给的 Window 大小**。
    *   公式：
    $$ \text{LastByteSent} - \text{LastByteAcked} \le \text{AdvertisedWindow} $$
3.  **死锁问题**: 如果 Window=0 咋办？
    *   发送方会定期发“探测包” (Zero Window Probe)，问接收方“现在有空位了吗？”

### ACK Clocking (ACK 时钟)
*   **概念**: 不需要知道具体的带宽延迟，利用 ACK 的到达速度来控制发送速度。
*   **效果**: ACK 回来得慢，说明网络堵，我就发得慢；ACK 回来得快，我就发得快。这能让数据流变得**平滑 (Smooth)**，不拥堵。
![[Pasted image 20260114174954.png]]

---

## 5. 超时时间怎么算？(Adaptive Timeout) - **考试默写级重点**

网络延迟 (RTT) 忽快忽慢，定死一个超时时间肯定不行。TCP 使用**移动平均**算法来动态调整。

### 核心变量
*   $RTT$: 实际测量的一次往返时间。
*   $SRTT$: 平滑后的 RTT (Smoothed RTT)，估算的平均值。
*   $Svar$: RTT 的波动幅度 (Variance)，估算的偏差值。

### 必背公式 (Jacobson's Algorithm)

**1. 更新平均值 (SRTT):**
$$ SRTT_{N+1} = (1 - \alpha) \cdot SRTT_N + \alpha \cdot RTT_{N+1} $$
*   通常 $\alpha = 0.125$ ($1/8$)。
*   意思：旧的平均值占大头，新的测量值占小头。

**2. 更新波动值 (Svar):**
$$ Svar_{N+1} = (1 - \beta) \cdot Svar_N + \beta \cdot |RTT_{N+1} - SRTT_{N+1}| $$
*   通常 $\beta = 0.25$ ($1/4$)。
*   意思：计算这次测量值偏离了平均值多少。

**3. 计算最终超时时间 (Timeout):**
$$ \text{Timeout} = SRTT_{N} + 4 \cdot Svar_{N} $$
*   **为什么是 4 倍？** 为了保险。平均值加上 4 倍的波动范围，基本能覆盖 99% 的情况，防止误判超时。

---

## 6. 考试小抄 (Cheat Sheet)

1.  **Goal**: Flow control prevents sender from overflowing receiver's buffer.
2.  **Stop-and-Wait**: Efficiency is low if RTT is high.
3.  **Sliding Window Capacity**: Need $2 \times B \times D$ bits to fill the pipe.
4.  **Go-Back-N**: Discard out-of-order. Retransmit ALL from lost packet. Seq Num $\ge W+1$.
5.  **Selective Repeat**: Buffer out-of-order. Retransmit ONLY lost packet. Seq Num $\ge 2W$.
6.  **TCP Flow Control**: Uses **Advertised Window** field in header.
7.  **Timeout Calculation**:
    *   $SRTT = 0.875 \times Old + 0.125 \times New$
    *   $Svar = 0.75 \times Old + 0.25 \times |Diff|$
    *   $RTO = SRTT + 4 \times Svar$