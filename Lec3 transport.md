# 传输层 (Transport Layer) - 傻瓜复习版

## 1. 它是干啥的？(Overview)

### 位置 (The Model)
在五层模型里，它排老四（倒数第二层），夹在**应用层**和**网络层**中间。
*   **Application (应用层)**: 老板 (HTTP, DNS)。
*   **Transport (传输层)**: **秘书/快递员 (TCP, UDP)** —— **本章主角**。
*   **Network (网络层)**: 司机 (IP)。

### 核心功能
*   **End-to-end delivery**: 端到端交付。不管中间经过多少路由器，它只在乎起点和终点。
*   **Mux/Demux (复用/解复用)**: 电脑上同时跑微信、浏览器、游戏，传输层负责把收到的数据包分发给正确的软件。

---

## 2. 两大主角：TCP vs UDP (死对头)

考试最喜欢问区别，背下这个表：

| 特性       | **TCP (Transmission Control Protocol)** | **UDP (User Datagram Protocol)** |
| :------- | :-------------------------------------- | :------------------------------- |
| **性格**   | **强迫症** (Reliable)                      | **摆烂王** (Unreliable)             |
| **连接**   | **面向连接** (Connection-oriented)          | **无连接** (Connectionless)         |
| **数据形式** | **流** (Streams) - 像水流一样连续               | **数据报** (Datagrams) - 像寄信一样一封封的  |
| **可靠性**  | **绝对可靠** (不丢包、不乱序、不重复)                  | **不可靠** (丢了不管，乱了不管)              |
| **速度**   | 慢 (事儿多，要握手，要确认)                         | 快 (直接发，不管你收没收到)                  |
| **用途**   | 网页(HTTP), 邮件(SMTP), 文件下载                | 视频直播, 语音通话, 游戏 (DNS)             |

---

## 3. 插座与端口 (Sockets & Ports)

### Socket (套接字)
*   就是**插座**。是应用层和传输层之间的一个**抽象接口**，应用程序想联网，必须插在这个插座上。它是 API。
* **比喻**：你拿起 808 室里的电话机，拨通了另一个地址的电话，**这通正在进行的通话过程**就是 Socket

### Port (端口号)
*   就是**房间号**。IP地址找到了这栋楼（电脑），端口号用来找具体的人（App）。
*   **格式**: 16位整数 ($0 \sim 65535$)。
*  服务器尝尝绑定到知名端口 (0-1024)，需要管理员权限
* 客户端一般分配到临时窗口，由操作系统指定

### 考试必背：著名端口号 (Well-known Ports)
*   **FTP**: 20, 21 (传文件的)
*   **SSH**: 22 (远程登录的)
*   **SMTP**: 25 (发邮件的)
*   **DNS**: 53 (查域名的，**注意它是UDP**)
*   **HTTP**: 80 (上网的)
*   **HTTPS**: 443 (加密上网的)

---

## 4. UDP 详解 (简单的那个)

*   **Header (头部)**: 特别短，只有 **8个字节**。
    *   Source Port (源端口)
    *   Dest Port (目的端口)
    *   Length (长度)
    *   Checksum (16位校验和 - 稍微检查一下有没有传错位)
*   **特点**: 
    *   **Connectionless**: 发数据前不需要打招呼。
    *   **Buffering**: 有个简单的队列，满了就丢包。

---

## 5. TCP 详解 (复杂的那个) - **考试重灾区**

TCP 就像打电话，分三步：**建立连接 -> 聊天 -> 挂断**。

### 第一阶段：建立连接 (Connection Establishment)
**核心考点：三次握手 (Three-Way Handshake)**
为了防止已失效的连接请求突然又传到了服务端，导致错误。

*   **场景**: Client (客户端) 想连 Server (服务端)。
*   **过程**:
    1.  **Client**: "你好，我想连你，我的暗号是 $x$。" -> 发送 **SYN**, $SEQ=x$。
    2.  **Server**: "收到了 $x$，好的，我的暗号是 $y$。" -> 发送 **SYN, ACK**, $SEQ=y, ACK=x+1$。
    3.  **Client**: "收到了 $y$，连接建立！" -> 发送 **ACK**, $SEQ=x+1, ACK=y+1$。

> **注意**: 
> *   $SYN$ 是同步标志。
> *   $ACK$ 是确认标志。
> *   确认号总是对方发来的序号 $+1$ (表示我期待你的下一个字节)。

### 第二阶段：状态机 (State Machine)
考试可能会让你画图或者填空状态。

*   **Client 状态变迁**: `CLOSED` -> `SYN_SENT` -> `ESTABLISHED`
*   **Server 状态变迁**: `CLOSED` -> `LISTEN` -> `SYN_RCVD` -> `ESTABLISHED`

### 第三阶段：释放连接 (Connection Release)
**核心考点：四次挥手 (Symmetric Close)**
因为 TCP 是全双工的（双向都能发数据），所以两边都要单独说“我没话说了”。
-
*   **场景**: Client 想挂电话，Server 可能还有话没说完。
*   **过程**:
    1.  **Client**: "我说完了，我要挂了。" -> 发送 **FIN** ($SEQ=x$)。
        *   Client 进入 `FIN_WAIT_1`。
    2.  **Server**: "知道了。" -> 发送 **ACK** ($ACK=x+1$)。
        *   Client 进入 `FIN_WAIT_2` (此时 Server 还能继续给 Client 发数据，Client 只能收不能发)。
        *   Server 进入 `CLOSE_WAIT`。
    3.  **Server**: "好了，我也说完了，挂吧。" -> 发送 **FIN** ($SEQ=y$)。
        *   Server 进入 `LAST_ACK`。
    4.  **Client**: "知道了，拜拜。" -> 发送 **ACK** ($ACK=y+1$)。
        *   Server 进入 `CLOSED`。
        *   **关键点**: Client 不会立马关闭，而是进入 **TIME_WAIT** 状态。

### 必考题：为什么要有 TIME_WAIT 状态？
*   **What**: Client 发完最后一个 ACK 后，要傻等 **2MSL** (2倍最大报文寿命，通常 60秒 x 2) 才能真正关闭。
*   **Why**: 
    1.  **怕最后一个 ACK 丢了**: 如果 Server 没收到最后的 ACK，会重发 FIN。如果 Client 早跑了，Server 就永远关不掉了。
    2.  **怕旧数据干扰**: 等足够长的时间，让网络里所有关于这个连接的旧数据包都死透，防止干扰下一个新的连接。

---

## 6. 考试默写小抄 (Cheat Sheet)

1.  **Socket**: IP address + Port number.
2.  **Three-Way Handshake**: 
    *   $SYN(x) \rightarrow$
    *   $\leftarrow SYN(y) + ACK(x+1)$
    *   $ACK(y+1) \rightarrow$
3.  **Four-Way Handshake (Teardown)**:
    *   $FIN \rightarrow$
    *   $\leftarrow ACK$
    *   $\leftarrow FIN$
    *   $ACK \rightarrow$
4.  **TIME_WAIT**: Waits for $2 \times MSL$. Reason: Reliability of last ACK & Clean up old packets.
5.  **UDP Header**: Source Port, Dest Port, Length, Checksum (32 bits / 4 bytes width in diagram, total 8 bytes).