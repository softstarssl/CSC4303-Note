# Assignment 6 - Collective Communication 代码教学

## 前置知识

### 通信模型 (Comm API)

所有算法都基于点对点通信，API 只有几个：

```python
comm.rank()              # 当前进程编号 (0 ~ N-1)
comm.size()              # 总进程数 N
comm.send(dest, data)    # 发送 bytes 给 rank=dest 的进程
comm.recv(source)        # 从 rank=source 接收 bytes
comm.sendrecv(dest, data, source)  # 同时发送给 dest 并从 source 接收（防死锁）
```

### 关键概念：相对索引 (Relative Indexing)

当 root 不是 0 时，我们用相对索引让算法通用：
```python
rel = (rank - root) % size      # rank 相对于 root 的"逻辑位置"
abs_rank = (rel + root) % size   # 从逻辑位置转回真实 rank
```

这样无论 root 是谁，rank=root 的 rel 始终是 0，算法逻辑不变。

---

## 1. Scatter（最简单，热身）

**目标**：root 把数据切成 N 份，第 i 份发给 rank i。

**思路**：root 直接循环发送，非 root 接收。

```python
def scatter(comm, data, root=0):
    rank = comm.rank()
    size = comm.size()

    if rank == root:
        chunk_size = len(data) // size
        for i in range(size):
            if i != root:
                comm.send(i, data[i * chunk_size : (i + 1) * chunk_size])
        # root 自己保留自己的那份
        return data[root * chunk_size : (root + 1) * chunk_size]
    else:
        return comm.recv(root)
```

**要点**：
- `data` 只在 root 上有值，其他进程是 `None`
- 切片用 `i * chunk_size : (i + 1) * chunk_size`
- root 不需要给自己发，直接切出来返回

---

## 2. Gather（Scatter 的反向）

**目标**：所有进程把数据发给 root，root 按 rank 顺序拼接。

```python
def gather(comm, data, root=0):
    rank = comm.rank()
    size = comm.size()

    if rank == root:
        chunks = [None] * size
        chunks[root] = data        # 自己的数据直接放
        for i in range(size):
            if i != root:
                chunks[i] = comm.recv(i)  # 按 rank 顺序接收
        return b"".join(chunks)
    else:
        comm.send(root, data)
        return None                 # 非 root 返回 None
```

**要点**：
- root 按 `rank 0, 1, 2, ...` 的顺序接收，保证拼接顺序正确
- 非 root 返回 `None`（不是空 bytes）

---

## 3. Tree Broadcast（核心算法之一）

**目标**：root 的数据通过二叉树结构传给所有进程。

### 算法图解（N=8, root=0）

```
Level 4:  rank0 ──────────────────> rank4
Level 2:  rank0 ────────> rank2     rank4 ────────> rank6
Level 1:  rank0 ──> rank1  rank2 ──> rank3  rank4 ──> rank5  rank6 ──> rank7
```

每一层，已有数据的进程将数据发给 "距离=level" 的进程。从最大的 level 开始逐步缩小。

### 代码解析

```python
def tree_broadcast(comm, data, root=0):
    rank = comm.rank()
    size = comm.size()
    rel = (rank - root) % size  # 相对索引

    # 找最大的 2^k < size
    level = 1
    while level * 2 < size:
        level *= 2
    # 例如 size=8 → level=4, size=5 → level=4

    # 从最大 level 到 1，逐层下发
    while level >= 1:
        if rel % (2 * level) == 0 and rel + level < size:
            # 我有数据，且我的孩子存在 → 发送
            child_rel = rel + level
            child_abs = (child_rel + root) % size
            comm.send(child_abs, data)
        elif rel % (2 * level) == level:
            # 我是这一层的接收者 → 接收
            parent_rel = rel - level
            parent_abs = (parent_rel + root) % size
            data = comm.recv(parent_abs)
        level //= 2

    return data
```

**理解关键**：
- `rel % (2 * level) == 0`：我的相对位置是 2*level 的倍数 → 我是这一层的"父节点"
- `rel % (2 * level) == level`：我的相对位置在 level 偏移处 → 我是这一层的"子节点"
- `rel + level < size`：确保子节点存在（不越界）
- 遍历顺序是从大到小（top-down），因为上层先传，下层才有数据可传

**为什么比 naive 快？**
- Naive: root 串行发 N-1 次 → 代价 (N-1)(α+nβ)
- Tree: log₂N 层，每层并行 → 代价 log₂N(α+nβ)

---

## 4. Tree Reduce（Tree Broadcast 的反向）

**目标**：所有进程的数组按元素求和，结果汇总到 root。

### 算法图解（N=8, root=0）

```
Level 1:  rank1 ──> rank0   rank3 ──> rank2   rank5 ──> rank4   rank7 ──> rank6
Level 2:  rank2 ────────> rank0     rank6 ────────> rank4
Level 4:  rank4 ──────────────────> rank0
```

和 broadcast 反过来：从小 level 到大 level，子节点向父节点发送，父节点累加。

### 代码解析

```python
def tree_reduce(comm, arr, root=0):
    rank = comm.rank()
    size = comm.size()
    rel = (rank - root) % size
    buf = arr.copy()  # 用 buf 做累加器

    # 从 level=1 到最大 level（bottom-up）
    level = 1
    while level < size:
        if rel % (2 * level) == level:
            # 我是子节点 → 把 buf 发给父节点
            parent_rel = rel - level
            parent_abs = (parent_rel + root) % size
            comm.send(parent_abs, buf.tobytes())
        elif rel % (2 * level) == 0 and rel + level < size:
            # 我是父节点 → 接收并累加
            child_rel = rel + level
            child_abs = (child_rel + root) % size
            incoming = np.frombuffer(comm.recv(child_abs), dtype=np.float64)
            buf += incoming
        level *= 2

    if rank == root:
        return buf
    return None
```

**要点**：
- numpy 数组序列化：发送用 `arr.tobytes()`，接收用 `np.frombuffer(data, dtype=np.float64)`
- 父节点用 `+=` 累加（element-wise sum）
- 非 root 返回 `None`

---

## 5. Tree Allreduce（Reduce + Broadcast）

**目标**：所有进程都得到全局求和结果。

**思路**：先做 tree_reduce 汇总到 root，再做 tree_broadcast 分发结果。就是把上面两个算法拼起来。

```python
def tree_allreduce(comm, arr):
    rank = comm.rank()
    size = comm.size()
    root = 0
    rel = (rank - root) % size
    buf = arr.copy()

    # Phase 1: Tree reduce (bottom-up, level 从小到大)
    level = 1
    while level < size:
        if rel % (2 * level) == level:
            parent_abs = ((rel - level) + root) % size
            comm.send(parent_abs, buf.tobytes())
        elif rel % (2 * level) == 0 and rel + level < size:
            child_abs = ((rel + level) + root) % size
            incoming = np.frombuffer(comm.recv(child_abs), dtype=np.float64)
            buf += incoming
        level *= 2

    # Phase 2: Tree broadcast (top-down, level 从大到小)
    level = 1
    while level * 2 < size:
        level *= 2

    while level >= 1:
        if rel % (2 * level) == 0 and rel + level < size:
            child_abs = ((rel + level) + root) % size
            comm.send(child_abs, buf.tobytes())
        elif rel % (2 * level) == level:
            parent_abs = ((rel - level) + root) % size
            buf = np.frombuffer(comm.recv(parent_abs), dtype=np.float64).copy()
        level //= 2

    return buf
```

**注意**：接收后要 `.copy()`，因为 `np.frombuffer` 返回的是只读数组。

---

## 6. Ring Allreduce（最复杂，也最重要）

**目标**：同样是全局求和，但对大消息更高效。

### 为什么 Ring 比 Tree 好？

- Tree allreduce: 每步传整个数组 → 带宽项 2·log₂N·nβ
- Ring allreduce: 每步只传 1/N 的数组 → 带宽项 2·(N-1)/N·nβ ≈ 2nβ

当 n 很大时，Ring 的带宽利用率接近最优。

### 算法分两个阶段

**Phase 1: Reduce-Scatter (N-1 步)**

把数组分成 N 个 chunk。每一步，每个进程：
- 把一个 chunk 发给右邻居
- 从左邻居收一个 chunk，**累加**到本地

```
N=4, 数组分为 chunk [A, B, C, D]

初始: rank0=[A0,B0,C0,D0]  rank1=[A1,B1,C1,D1]  rank2=[A2,B2,C2,D2]  rank3=[A3,B3,C3,D3]

Step 0: 每个 rank 发 send_idx=(rank-0)%4 的 chunk 给右邻
        rank0 发 chunk0(A0) → rank1
        rank1 发 chunk1(B1) → rank2
        rank2 发 chunk2(C2) → rank3
        rank3 发 chunk3(D3) → rank0
        接收后累加到 recv_idx=(rank-1)%4 的 chunk

Step 1: send_idx=(rank-1)%4 ...
Step 2: send_idx=(rank-2)%4 ...

结束后: rank0 持有 chunk1 的完整 reduce 结果
        rank1 持有 chunk2 的完整 reduce 结果
        ...
```

**Phase 2: Allgather (N-1 步)**

每个 rank 拥有一个 chunk 的完整结果，通过环形传递让所有 rank 得到所有 chunk。
- 接收的 chunk **替换**本地数据（不是累加）

### 代码解析

```python
def ring_allreduce(comm, arr):
    rank = comm.rank()
    size = comm.size()
    buf = arr.copy()

    chunk_size = len(arr) // size
    left = (rank - 1) % size     # 左邻居
    right = (rank + 1) % size    # 右邻居

    # Phase 1: Reduce-scatter
    for step in range(size - 1):
        send_idx = (rank - step) % size          # 我要发的 chunk 编号
        recv_idx = (rank - step - 1) % size      # 我要收的 chunk 编号

        send_data = buf[send_idx * chunk_size : (send_idx + 1) * chunk_size].tobytes()
        recv_data = comm.sendrecv(right, send_data, left)  # 同时收发，防死锁
        recv_arr = np.frombuffer(recv_data, dtype=np.float64)
        buf[recv_idx * chunk_size : (recv_idx + 1) * chunk_size] += recv_arr  # 累加！

    # Phase 2: Allgather
    send_idx = (rank + 1) % size  # 初始发送：我完整持有的那个 chunk
    for step in range(size - 1):
        recv_idx = (send_idx - 1) % size

        send_data = buf[send_idx * chunk_size : (send_idx + 1) * chunk_size].tobytes()
        recv_data = comm.sendrecv(right, send_data, left)
        buf[recv_idx * chunk_size : (recv_idx + 1) * chunk_size] = \
            np.frombuffer(recv_data, dtype=np.float64)  # 替换！不是累加
        send_idx = recv_idx  # 下一步发刚收到的 chunk

    return buf
```

**关键细节**：
1. **`sendrecv` 防死锁**：所有 rank 同时向右发、从左收。如果用单独的 send+recv 会死锁（所有人都在等接收）
2. **Phase 1 累加 `+=`，Phase 2 替换 `=`**：reduce-scatter 是在做归约，allgather 是在传播已完成的结果
3. **send_idx 的公式**：
   - Phase 1: `send_idx = (rank - step) % N`，第一步发"自己编号的 chunk"，之后逐步后移
   - Phase 2: 初始 `send_idx = (rank + 1) % N`（reduce-scatter 结束后，rank 持有的完整 chunk 编号是 `(rank+1)%N`），之后每步 `send_idx = recv_idx`（发刚收到的）

---

## 总结对比

| 算法 | 代价 | 适用场景 |
|------|------|----------|
| Naive broadcast | (N-1)(α+nβ) | 仅作对比 |
| Tree broadcast | log₂N·(α+nβ) | 延迟敏感的小消息 |
| Scatter/Gather | (N-1)(α+n/N·β) | 数据分发/收集 |
| Tree allreduce | 2log₂N·(α+nβ) | 小消息 allreduce |
| Ring allreduce | 2(N-1)α + 2(N-1)/N·nβ | 大消息 allreduce |

**Tree vs Ring 的交叉点**：
- 小消息 → α 主导 → Tree 更好（log₂N 步 vs 2(N-1) 步）
- 大消息 → β 主导 → Ring 更好（≈2nβ vs 2log₂N·nβ）

---

## 测试

```bash
python -m pytest tests/test_correctness.py -v
```

在 Windows 上可能因端口冲突导致偶发失败（参考实现 naive_broadcast 也会失败），在 Linux/EC2 上运行正常。
