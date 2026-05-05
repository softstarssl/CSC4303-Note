	# 分布式存储系统：GFS / HDFS 完整知识点总结

> 课程：Network Programming | 主讲：Minchen Yu | CUHK-SZ Spring 2026
> 
> 🎯 **考试重点已用 ⭐ 标注，背诵/默写重点用 🔴 标注**

---

## 一、为什么需要分布式存储？

### 1.1 存储系统的分层结构（Layered Storage System）

```
你 (用户)
  ↓ 数据
应用层 (Application)：MySQL、Excel 等
  ↓ 数据
文件系统层 (File System)
  ↓
硬盘 (Disk)
```

**问题引出**：当数据量超大，单台机器放不下怎么办？

### 1.2 数据规模有多大？

- Google (2008)：每天处理 **20 PB** 数据
- Google Bigtable (2014)：存储超过 **2 EB**，每秒 6 亿次查询
- Facebook Hive (2014)：**300 PB** 数据，每天新增 600 TB
- Amazon S3 (2013)：**2 万亿**个对象，每秒 110 万次请求

---

### 1.3 两种扩展思路

#### ⭐ Scale Up（纵向扩展）vs Scale Out（横向扩展）

| 方案                   | 含义             | 问题             |
| -------------------- | -------------- | -------------- |
| **Scale Up（买更好的机器）** | 换更大的硬盘、更强的 CPU | 贵！而且有上限        |
| **Scale Out（加更多机器）** | 用很多便宜的普通机器组成集群 | ✅ GFS/HDFS 的选择 |

---
### Scale Up（纵向扩展）
#### 1.4 ⭐ I/O 是瓶颈（I/O Bottleneck）

**关键计算例题（考试必考！）**

🔴 **单机情况：**

```
数据量 = 100 TB
单块 7200 rpm SATA 硬盘的 I/O 速度 = 3 Gbps

扫描时间 = 100 TB ÷ 3 Gbps = 100×10¹² × 8 bits ÷ (3×10⁹ bits/s)
        ≈ 266,667 秒 ≈ 9.3 小时  ← 太慢了！
```

🔴 **1000 节点集群：**

```
聚合 I/O 带宽 = 1000 × 3 Gbps = 3 Tbps（快 1000 倍）

扫描时间 = 100 TB ÷ 3 Tbps ≈ 33 秒  ← 可以接受！
```

**结论：Scale Out 的 I/O 带宽随机器数量线性增长。**
CPU 和硬件的差距过大， I/O 交互时间非常大

---

### 1.4 Scale Out 面临的问题：故障（Failures）

**真实数据中心第一年的故障记录：**

- 约 1000 次个别机器故障
- 数千次硬盘故障
- 约 20 次机架故障（每次 40~80 台机器瞬间掉线）
- 停电、网络重连、内存错误……
- 建造高端计算机的成本无敌的高

🔴 **核心推论：**

> 如果 1 台服务器能稳定运行 1000 天，那么 1 万台服务器**每天预计会坏 10 台**。 → **可靠性必须由软件来保证，而不是靠硬件！**

---

## 二、GFS：谷歌文件系统（Google File System）

### 2.1 GFS 是什么？

	- Google 于 **2003 年**发表论文
- 目标：在**不可靠**的普通硬件上构建**高可靠**的存储系统
- 开源实现：**HDFS（Hadoop Distributed File System）
- **可靠性必须来自软件 (software)**

---

## 三、GFS 的目标环境（Target Environment）

一个 **高度可靠的存储系统**，构建在 **高度不可靠的硬件**之上

### ⭐ 3.1 文件特征

| 特征                                 | 描述                                   |
| ---------------------------------- | ------------------------------------ |
| 文件大                                | 每个文件通常超过 100 MB，常见多 GB               |
| 文件数量不多                             | 大概几百万个文件                             |
| **写一次，读多次（Write-once, Read-many）** | 文件写入后基本只做追加，很少随机修改                   |
| 典型操作                               | 大块顺序读（Large streaming reads） + 小量随机读 |

### 3.2 性能偏好

- **I/O 带宽（Throughput）比延迟（Latency）更重要**
- 适合批处理（Batch processing）、日志分析（Log analytics）
- 需要支持并发追加写（Concurrent appends）

---

## 四、⭐ GFS 核心设计决策（Design Decisions）

### 4.1 大 Chunk 大小（Large Chunk Size）

🔴 **Chunk 大小 = 64 MB**

**为什么要用大 Chunk？**

文件传输时间公式：

$$T_{\text{file transfer}} = T_{\text{disk seek}} + T_{\text{disk transfer}}$$

- Chunk 越大 → 单次寻道后传输的数据越多 → **寻道时间占比越低** → 有效传输率越接近硬盘极限速率
- Chunk 越大 → 元数据（metadata）条目越少 → **减轻 Master 的负担**
- 小文件不会占满整个 Chunk 的存储空间（按实际大小使用）

---

### 4.2 ⭐ 3 路复制（3-way Replication）

🔴 **每个 Chunk 默认复制到 3 个 Chunkserver：**

- 1 个副本放在**同一机架**
- 2 个以上副本放在**不同机架**

**好处：**

- 机架内有一个副本 → 本地读取速度快
- 跨机架复制 → 防止整个机架掉电导致数据丢失

---

### 4.3 单一 Master（Single Master）

- **只有一个 Master** 负责协调所有元数据
- Master 保存：文件名、权限、文件→Chunk 的映射、目录结构等
- 实际的**文件数据存在 Chunkserver 上**，不经过 Master

---

### 4.4 支持 Record Append（追加写操作）

- 支持多客户端并发追加
- GFS 保证每个 append 原子性地写入**至少一次**

---

## 五、⭐ GFS 总体架构（General Architecture）

### 5.1 三个组件

```
[应用 Application]
        ↓
[GFS 客户端 Client]  ←──控制消息──→  [GFS Master（单个）]
        ↓                                      ↓
   数据消息                          指令/状态 ↕
        ↓                                      ↓
[GFS Chunkserver 1]  [GFS Chunkserver 2]  ... [Chunkserver N]
   (Linux 文件系统)     (Linux 文件系统)
```

🔴 **组件通信方式：RPC（Remote Procedure Call，远程过程调用）**

---

### 5.2 ⭐ 各组件职责

#### GFS Master

**元数据（Metadata）类型（全部保存在内存中）：**

1. 文件和 Chunk 的命名空间（File and chunk namespaces）
2. 文件到 Chunk 的映射（File → Chunk mapping，每个 Chunk 有唯一 ID）
3. 每个 Chunk 副本的位置（Replica locations）

🔴 **前两类通过操作日志（Operation Log）持久化到磁盘** 🔴 **第三类（副本位置）通过启动时轮询 Chunkserver 获取，不持久化**

**Master 的其他职责：**

- Chunk 的创建、再复制、负载均衡
- 垃圾回收（Garbage Collection）：惰性删除，先改名为隐藏文件，再慢慢清理
- 检测过期副本（使用 Chunk 版本号）
- 定期与 Chunkserver 心跳通信（检测健康状态）

#### GFS Chunkserver

- 在本地磁盘存储 64 MB 的 Chunk 文件
- 每个 Chunk 附带**版本号（version number）**和**校验和（checksum）**
- 读写请求通过**Chunk Handle（ID）+ 字节范围（byte range）**定位
- **不缓存文件数据**（因为文件太大，缓存没意义）

#### GFS Client（客户端）

- 向 Master 发送控制请求（如 `ls`）
- 直接向 Chunkserver 发送数据请求（如 `cat`），**绕过 Master**
- **缓存元数据**，但不缓存文件数据

---

### 5.3 ⭐ Single Master 的问题与解决

🔴 **两大隐患：**

| 问题                                 | 描述               | 解决方案                              |
| ---------------------------------- | ---------------- | --------------------------------- |
| **单点故障（Single Point of Failure）**  | Master 挂了整个系统不可用 | 增加 **Shadow Master（影子主节点）**       |
| **可扩展性瓶颈（Scalability Bottleneck）** | Master 处理不过来     | 减少 Master 参与（大 Chunk、Chunk Lease） |

**Chunk Lease（Chunk 租约）：** Master 将数据修改的权限委托给 Primary Chunkserver，自己不需要介入每次写操作。

---

## 六、⭐ 文件读取流程（File Read）

🔴 **6 步骤（必须能默写！）**

```
Step 1: Application 发起读请求（文件名 + 字节范围）
           ↓
Step 2: GFS Client 将请求转换为（文件名 + Chunk 索引），发给 Master
           ↓
Step 3: Master 返回（Chunk Handle + 副本位置列表）
           ↓
Step 4: Client 选择"最近"的副本，发送请求（Chunk Handle + 字节范围）
           ↓
Step 5: Chunkserver 返回数据给 Client
           ↓
Step 6: Client 把数据转发给 Application
```

---

### 6.1 ⭐ 如何选择"最近"的副本（Closest Replica）

🔴 **用路径表示节点位置：`/数据中心/机架/节点`**

**节点距离计算公式（树形拓扑距离）：**

| 关系          | 距离 d  |
| ----------- | ----- |
| 同一节点（本地）    | **0** |
| 同一机架，不同节点   | **2** |
| 同一数据中心，不同机架 | **4** |
| 不同数据中心      | **6** |

🔴 **记忆规律：每多跨一层网络层级，距离 +2**

**示例：**

```
dist(/d1/r1/n1,  /d1/r1/n1) = 0   ← 同一节点
dist(/d1/r1/n1,  /d1/r1/n2) = 2   ← 同机架不同节点
dist(/d1/r1/n1,  /d1/r2/n3) = 4   ← 同数据中心不同机架
dist(/d1/r1/n1,  /d2/r3/n4) = 6   ← 不同数据中心
```

---

## 七、⭐ 文件写入流程（File Write）

🔴 **9 步骤（考试最爱考！）**

```
Step 1: Application 发起写请求（文件名 + 数据）
           ↓
Step 2: GFS Client 将请求转换，发给 Master
           ↓
Step 3: Master 返回（Chunk Handle + Primary & Secondary 副本位置）
           ↓
Step 4: Client 将数据推送到所有副本位置，数据先存在 Chunkserver 的内部缓冲区
        ⚠️ 数据传输可能形成流水线（Pipeline），即 Client→Secondary1→Secondary2
           ↓
Step 5: Client 向 Primary 发送写命令
           ↓
Step 6: Primary 对其缓冲区中的数据修改确定串行顺序，按此顺序写入 Chunk
           ↓
Step 7: Primary 将串行顺序发给所有 Secondary，命令它们按同样顺序写入
           ↓
Step 8: Secondary 完成后向 Primary 回复确认（ACK）
           ↓
Step 9: Primary 向 Client 回复写入结果（成功 or 失败）
```

### 7.1 副本放置策略（Block Placement in HDFS）

🔴 **HDFS 默认策略：**

- 第 1 个副本：放在**本地节点**
- 第 2、3 个副本：放在**同一个远程机架**的两个不同节点上
- 额外副本：随机放置

---

### 7.2 ⭐ Quiz 计算题（背！）

**Q1：客户端写入 4 MB 数据到 3 路复制的文件，HDFS 总共写多少数据到磁盘？**

```
答：4 MB × 3 副本 = 12 MB
```

**Q2：客户端从 4 路复制的文件读 2 MB，实际从磁盘读多少数据？**

```
答：2 MB × 1 = 2 MB（只从一个副本读，不需要读 4 份）
```

---

## 八、⭐ 容错机制（Fault Tolerance）

### 8.1 写失败怎么办？

- **重写（Rewrite）**：重新执行写操作
- **副本可能不完全一致**（not bitwise identical）
- 使用**校验和（Checksum）**跳过不一致的文件区域

### 8.2 Chunkserver 故障怎么办？

1. Master 检测到 Chunkserver 的**心跳（Heartbeat）**丢失
2. Master 将该 Chunkserver 上所有 Chunk 的副本计数减少
3. Master 找其他 Chunkserver **重新复制**这些 Chunk，恢复到目标副本数

### 8.3 ⭐ 容错总结

🔴 **高可用性（High Availability）：**

- Master 和 Chunkserver 可以在几秒内重启
- Chunk 默认 3 路复制
- Shadow Master 作为备份

🔴 **数据完整性（Data Integrity）：**

- 每个 Chunk 中每 **64 KB** 的 Block 都有校验和（Checksum）

---

## 九、性能测量（Measurements，2003 年数据）

### 9.1 读性能

- 集群读取效率约为网络上限的 **75~80%**（已经很好了）

### 9.2 写性能

- 集群写入效率约为网络上限的 **50%**（因为需要 3 路复制，代价更高）

### 9.3 恢复时间（Real Cluster Recovery）

|场景|数据量|恢复时间|
|---|---|---|
|干掉 1 个 Chunkserver|15,000 个 Chunk（600 GB）|**23.2 分钟**，复制速率 440 MB/s|
|干掉 2 个 Chunkserver|各 16,000 个 Chunk（660 GB）|单副本 Chunk 在 **2 分钟内**恢复到 2 副本|

---

## 十、GFS 的局限性（Limitations）

1. **假设写一次、读多次**：大 Chunk 对小文件不友好，如果很多客户端同时访问同一个小文件，会造成 Chunkserver 热点（Hot spot）
2. **假设文件数量不多**：不适合海量小文件的场景

---

## 十一、⭐ GFS vs Dynamo 对比（考试常考！）

🔴

|方面|GFS / HDFS|Dynamo|
|---|---|---|
|**接口**|文件系统（File system）|键值存储（Key-value store）|
|**假设**|大文件，写一次读多次，顺序访问|小对象，随机读写|
|**主要目标**|批处理，高吞吐，大规模容错|事务性负载，高可用，低延迟|
|**架构**|Master-Worker（主从架构）|点对点（Peer-to-peer）|
|**数据分布**|跨机架复制|一致性哈希（Consistent Hashing）|
|**一致性**|宽松一致性（Relaxed consistency）|最终一致性（Eventual consistency）|

---

## 十二、核心概念英中对照表

|英文|中文|
|---|---|
|Scale Up|纵向扩展（升级硬件）|
|Scale Out|横向扩展（加更多机器）|
|Chunk|数据块（GFS 中 64 MB）|
|Chunk Handle|Chunk 的唯一标识符|
|Chunkserver|存储数据块的服务器|
|GFS Master|管理元数据的单一主节点|
|Shadow Master|影子主节点（备份）|
|Metadata|元数据（文件名、权限、位置等）|
|Operation Log|操作日志（持久化元数据变更）|
|Replication|副本复制|
|Checksum|校验和（检测数据损坏）|
|Heartbeat|心跳（检测节点存活）|
|Chunk Lease|Chunk 租约（委托 Primary 管理写操作）|
|Primary / Secondary|主副本 / 次副本|
|Record Append|追加写操作|
|Fault Tolerance|容错|
|Single Point of Failure|单点故障|
|RPC|远程过程调用|
|I/O Bandwidth|I/O 带宽|
|Hot Spot|热点（某节点访问量过大）|
|Garbage Collection|垃圾回收|

---

## 十三、🔴 考试高频默写清单

1. **I/O 瓶颈计算**：100 TB ÷ 3 Gbps = 9.3 小时；集群 1000 节点 → 33 秒
2. **节点距离公式**：同节点=0，同机架=2，同DC不同机架=4，不同DC=6
3. **文件读取 6 步**：App发请求 → Client转发Master → Master返回位置 → Client选最近节点 → Chunkserver发数据 → Client转发App
4. **文件写入 9 步**：App → Client → Master → Client推数据到所有副本(可Pipeline) → Client发写命令给Primary → Primary定串行顺序 → Primary通知Secondary → Secondary回ACK → Primary回复Client
5. **Chunk 大小 = 64 MB**
6. **默认 3 路复制**：1 副本同机架，2+ 副本不同机架
7. **元数据 3 类**：命名空间、文件→Chunk映射（前两类持久化）、副本位置（重启时轮询）
8. **Master 单点问题**：单点故障 → Shadow Master；扩展性瓶颈 → 大Chunk + Chunk Lease
9. **Quiz**：写 4 MB × 3 副本 = 12 MB；读 2 MB × 1 = 2 MB
10. **GFS vs Dynamo**：文件系统 vs KV存储；Master-Worker vs P2P；批处理 vs 低延迟事务