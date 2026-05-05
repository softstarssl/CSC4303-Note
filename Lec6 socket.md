# 网络编程：Socket编程 傻瓜式详解

## 1. 传输层回顾 (Transport Layer Review)

网络编程在**传输层**干活，主要用两个协议：

- **UDP (User Datagram Protocol)**: 像**寄明信片**
    - **无连接 (Connectionless)**: 不用先打招呼。
    - **数据报 (Datagrams)**: 一次寄一张，可能丢，可能不按顺序到。
- **TCP (Transmission Control Protocol)**: 像**打电话**
    - **面向连接 (Connection-oriented)**: 要先拨号接通。
    - **字节流 (Bytestreams)**: 接通后说的话是连续不断的流。
    - 有**滑动窗口/流量控制 (Sliding window/Flow control)** 和**拥塞控制 (Congestion control)**，保证可靠。

## 2. 什么是Socket
- **英文**: Socket
- **是什么**: 一个用来使用网络的**超级简单的抽象**。
- **怎么理解**: 你可以把Socket想象成你家墙上的**网络插座**。
    - 你想上网（用网络）？把电脑（你的程序）插到插座（Socket）上就行了。
    - 插座背后复杂的电线（网络协议）你都不用管。
- **在系统里**: 它是一组**系统级函数**，配合Unix的输入/输出（I/O）来构建网络程序。

## 3. 怎么用Socket？(三步走)
就像用文件一样简单！
1. **设置Socket (Setup Socket)**
    - 创建一个Socket（就像买个新插座）。
    - 告诉它：你要联系谁（**IP地址**或**主机名**）？找谁的什么服务（**端口号**）？
2. **发送和接收 (Send and Receive)*
    - **发送 (`send` / `write`)**：就像往文件里写东西。
    - **接收 (`recv` / `read`)**：就像从文件里读东西。
3. **关闭Socket (Close the Socket)**
    - 用完了就关掉，像关文件一样。`close(插座描述符)`
**核心思想**：对程序来说，一个Socket就是一个**文件描述符 (File Descriptor)**，你可以像操作普通文件一样读它、写它。

## 4. Unix文件描述符 (File Descriptor)
- **是什么**：一个整数，代表你打开的一个东西（文件、设备、网络连接等）。操作系统给你这个号，你凭号办事。
- **怎么理解**：就像去游泳池，前台给你一个**手牌号码（文件描述符）**。你用这个号码去开柜子、进泳池。每个客人的手牌都只在自己手里有用（进程独有）。
## 5. 客户端/服务器模型 (Client/Server Model)
- **请求/响应模式 (Request/Response Paradigm)**：
    - **客户端 (Client)**：像**顾客**。发起请求：“给我来一份蛋炒饭！”
    - **服务器 (Server)**：像**饭店**。等待请求，收到后处理并响应：“您的蛋炒饭好了！”

## 6. 设置Socket的详细步骤 (核心！考试必背！
### 6.1 创建Socket - `socket()`
**谁都需要的第一个函数**
~~~c
int socket(int domain, int type, int protocol);
~~~
- **参数**：
    - `domain` (域)：用哪个“地址家族”？
        - `AF_INET` → IPv4地址 (最常用)
        - `AF_INET6` → IPv6地址
    - `type` (类型)：用什么“交流方式”？
        - `SOCK_STREAM` → **流**，对应 **TCP** (像打电话)
        - `SOCK_DGRAM` → **数据报**，对应 **UDP** (像寄明信片)
    - `protocol` (协议)：通常填 `0`，让系统根据前两个参数自动选。
- **返回值**：成功返回一个**Socket文件描述符**（一个整数），失败返回-1。
**例子**：`int sockfd = socket(AF_INET, SOCK_STREAM, 0);` 这就要了一个TCP插座。
### 6.2 绑定地址 - `bind()` (主要是服务器用)
服务器告诉系统：“我这个插座，就固定装在我家的这个门牌号（IP+端口）上了！”
~~~c
int bind(int sockfd, struct sockaddr *addr, socklen_t addrlen);
~~~
- `sockfd`: `socket()` 返回的那个描述符。
- `addr`: 一个指向**套接字地址结构**的指针，里面放了你要绑定的IP和端口。
- `addrlen`: 上面那个结构的大小。
### 6.3 监听连接 - `listen()` (服务器用)
服务器把插座调成“等待来电”模式。
~~~c
int listen(int sockfd, int backlog);
~~~
- `sockfd`: 绑定了地址的那个Socket描述符。
- `backlog`: **排队长度**。比如理发店有3个等待位(`backlog=3`)，第4个人来了就得走开。通常设为5~10，或直接用系统默认值。

### 6.4 接受连接 - `accept()` (服务器用)
服务员在门口等待客户上门。
~~~c
int accept(int listenfd, struct sockaddr *addr, socklen_t *addrlen);
~~~
- `listenfd`: 正在监听的那个Socket描述符。
- `addr`: 用来存放**客户端地址**的结构。谁打来的电话？信息存这里。
- `addrlen`: 输入时是结构大小，输出时是实际存进去的地址长度。
- **返回值 (超级重要!)**: 返回一个**新的Socket描述符 (`connfd`)**，专门用来和这个刚连上的客户聊天。原来的`listenfd`继续等着接新电话。
### 6.5 发起连接 - `connect()` (客户端用)
客户拿起电话，拨打服务器的号码。
~~~c
int connect(int sockfd(clientfd), const struct sockaddr *addr, socklen_t addrlen);
~~~
- `sockfd`: 客户端自己用`socket()`创建的那个描述符。
- `addr`: 里面放着**服务器的地址**（IP和端口）。
- `addrlen`: 服务器地址结构的大小。
## 7. 套接字地址 (Socket Address)
操作系统需要知道地址，但地址格式有很多种（IPv4, IPv6...）。C语言用了一个“通用结构”来代表所有地址。
- **通用套接字地址结构 (Generic Socket Address)**:
    ~~~c
    struct sockaddr 
    {
        sa_family_t sa_family; // 地址家族，比如AF_INET
        char sa_data[14];      // 地址数据（不好用）
    };
    ~~~
    这是个“万能插座”，啥插头都能声称能插，但不好用。
- **IPv4专用地址结构 (IPv4 Specific)**:
    ~~~c
    struct sockaddr_in 
    { // 注意有个‘_in’
        sa_family_t sin_family; // 地址家族，必须填AF_INET
        in_port_t sin_port;     // 端口号（16位）
        struct in_addr sin_addr; // IP地址（32位）
        char sin_zero[8];       // 凑位数的，填0
    };
    ~~~
    这是最常用的“专用插头”。**用的时候，要强制转换成 `struct sockaddr*` 类型**传给函数。  
    **例子**：`(struct sockaddr *)&serv_addr`
## 8. 网络字节序 (Byte Ordering) (考试重点！)
**问题**：计算机存数字，有人习惯从左往右存（大端），有人从右往左存（小端）。网络传输必须统一格式！
- **网络字节序 (Network Byte Order)**: **大端 (Big-endian)**。网络上的标准顺序。
- **主机字节序 (Host Byte Order)**: 你自己电脑的顺序（x86电脑是小端）。
- **转换函数 (必须记住!)**
    - `htons()`: **H**ost **to** **N**etwork **S**hort. 把**短整型**(16位，如端口号)从主机序转网络序。
        - **公式/记忆**：`网络端口 = htons(你的端口);` 
    - `htonl()`: **H**ost **to** ** N**etwork **L**ong. 转**长整型**(32位，如IP地址)。
    - `ntohs()`, `ntohl()`: 反过来，网络序转回主机序

**设置地址的例子（服务器）**:
~~~c
struct sockaddr_in serv_addr;
memset(&serv_addr, 0, sizeof(serv_addr)); // 先全部清0
serv_addr.sin_family = AF_INET; // 用IPv4
serv_addr.sin_addr.s_addr = INADDR_ANY; // 绑定到本机所有IP
serv_addr.sin_port = htons(8080); // 绑定到8080端口！！！必须用htons转换！
~~~
## 9. 发送和接收数据 (Send and Receive Data)

连接建立后（有了 `connfd` 和 `clientfd`），就用普通的文件读写函数！

- **读数据 (接收)**:
    ~~~c
    ssize_t read(int fd, void *buf, size_t count);
    // 例子：bytes_read = read(connfd, buffer, 1024);
    ~~~
    - `fd`: 连接描述符 (`connfd` 或 `clientfd`)。
    - `buf`: 存数据的缓冲区。
    - `count`: 想读多少字节。
    - 返回实际读到的字节数，0表示对方关闭连接，-1表示出错。
- **写数据 (发送)**:
    ~~~c
    ssize_t write(int fd, const void *buf, size_t count);
    // 例子：write(connfd, "Hello", 5);
    ~~~
    - 参数同上，把`buf`里的`count`字节数据发出去。

## 10. 关闭Socket

一定记得关！
~~~c
int close(int sockfd);
// 例子：close(connfd); close(listenfd);
~~~
## 11. 并发问题 (Concurrency) (重要！)

**问题**：一个服务员(`accept`一次)只能服务一桌客人。新客人来了得等。饭店想赚钱，就得雇多个服务员（**并发**）。
**两种主要方法**：
1. **多线程/多进程 (Threading/Forking)**:
    - 来一个客户，就专门派一个服务员（新线程/新进程）去服务。
    - **优点**：容易理解。
    - **缺点**：客人太多（连接太多）时，服务员太多，店撑爆了。且共享资源容易出乱子（**竞态条件 Race Condition**）。
2. **I/O多路复用 (I/O Multiplexing) - `poll()`**:
    - 一个超级服务员，但耳朵特别灵，能同时监听很多桌的呼叫铃。
    - **优点**：一个进程搞定所有连接，省资源。没有多线程的共享问题。
    - **缺点**：程序逻辑复杂点。
## 12. 使用 `poll()` (I/O多路复用的代表)
`poll()` 就像一个**监控中心**，帮你盯着很多个Socket（文件描述符），哪个有动静（有数据可读、可写）就通知你。
**步骤**：
1. **准备监控列表**：定义一个 `struct pollfd` 数组，每个元素盯一个Socket。
~~~c
    struct pollfd
    {
        int fd;        // 要监控的文件描述符
        short events;  // 要监控的事件（比如POLLIN表示监控“是否有数据可读”）
        short revents; // 实际发生的事件（由poll()函数填充）
    };
~~~
1. **设置要监控的事件**：比如把服务器的监听Socket (`listenfd`) 和所有已连接的Socket (`connfd`) 都加入列表，并设置 `events = POLLIN`（监控读事件）。
2. **调用 `poll()` 等待**：
    ~~~c
    int poll(struct pollfd *fds, nfds_t nfds, int timeout);
    ~~~
    - `fds`: 你的监控列表数组。
    - `nfds`: 数组里有多少个元素。
    - `timeout`: 等多久（毫秒），-1表示死等。
    - **返回值**：有事件发生的描述符总数，0表示超时，-1出错。
3. **检查并处理事件**：函数返回后，遍历列表，看每个元素的 `revents` 字段。如果 `revents & POLLIN` 为真，说明这个描述符有数据可读了（对于`listenfd`就是有新连接，对于`connfd`就是客户发数据来了），然后你去处理

**关键技巧**：服务器启动后，把 `listenfd` 加入 `poll` 监控列表。当 `poll` 通知 `listenfd` 有 `POLLIN` 事件时，调用 `accept()` 接受新连接，并把新得到的 `connfd` 也加入到 `poll` 的监控列表中。这样，一个循环就能处理所有连接。
## 13. 终极总结：客户端 vs. 服务器步骤 (背下来！)

### 服务器 (Server) – **“等电话”模型**

~~~text

socket() -> bind() -> listen() -> accept() -> read()/write() -> close()
        (创建插座)  (装上门牌)  (调成响铃)  (接电话)      (聊天)      (挂电话)
~~~
- `accept()` 返回一个专用的 `connfd` 用来和这个客户聊天。
- 原来的 `listenfd` 继续等待新客户

### 客户端 (Client) – **“打电话”模型**
~~~text
socket() -> connect() -> read()/write() -> close()
        (创建插座)      (拨号)         (聊天)      (挂电话)
~~~
---

**流程图** (心里默画):

~~~text

服务器端：               客户端：
socket()                socket()
   |                       |
bind()                     |
   |                       |
listen()                   |
   |                       |
accept() <---等待连接--- connect()
   |                       |
(返回connfd)           (连接建立)
   |                       |
read()/write() <------> read()/write()
   |                       |
close(connfd)           close(clientfd)
close(listenfd)
~~~
**核心公式/转换（必考填空）**:

- 端口号转换：`serv_addr.sin_port = htons(你的端口号);`
- 地址结构强制转换：`(struct sockaddr *)&serv_addr`
- 
好了，这就是这一讲的全部内容。你不需要理解背后复杂的网络原理，就像你不需要知道电话交换机和卫星是怎么工作的一样。你只需要记住：“Socket就是网络插座，创建-连接/绑定-读写-关闭”，以及服务器和客户端的固定步骤。多写几遍代码，就记住了！祝你考试顺利！