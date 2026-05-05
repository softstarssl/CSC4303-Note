# CSC4303 Assignment 5 完成教程

本文档详细讲解这份 JSON RPC 作业的整体思路和每一处代码补全的逻辑。

---

## 0. 先搞懂整体架构

在写任何代码之前，你需要理解这个系统的完整数据流。RPC（远程过程调用）的本质是：**让客户端像调用本地函数一样调用远程服务器上的函数**。

```
Python 客户端应用 (client_app/main.py)
    │  调用 client.call("add", 10, 5)
    ▼
Python 客户端存根 (rpc_client_stub.py)
    │  把函数名和参数打包成 JSON，加上 4 字节长度前缀，通过 TCP 发出去
    ▼
  ═══ TCP/IP 网络 ═══
    │
    ▼
C 服务器存根 (rpc_server_stub.c)
    │  收到 TCP 数据，解析 JSON，在注册表中查找函数名，调用对应的 handler
    ▼
C 服务器应用 (server_app/main.c)
    │  handler 把 cJSON 参数转成 C 原生类型，调用真正的实现函数，再把结果包回 cJSON
    ▼
C 函数实现 (server_app/functions.c)
    │  执行 add_impl(10, 5) = 15
    ▼
  ═══ 原路返回 ═══
    │
    ▼
Python 客户端收到 JSON 响应，解析出 result = 15，返回给用户
```

### 协议格式

每条消息（请求或响应）在 TCP 上的格式是：

```
[4 字节长度前缀, 大端序] [JSON 字符串, 以 \0 结尾]
```

- **为什么需要长度前缀？** TCP 是流式协议，没有消息边界。接收方不知道一条消息有多长。4 字节的长度前缀告诉接收方："接下来要读多少字节才是一条完整消息"。
- **为什么用大端序（网络字节序）？** 不同机器的 CPU 可能用大端或小端来存储整数。网络字节序是统一的大端约定，用 `htonl()`/`ntohl()` 转换。

请求 JSON：`{"function": "add", "args": [10, 5]}`
成功响应：`{"status": "success", "result": 15}`
失败响应：`{"status": "error", "message": "Division by zero"}`

---

## Part 1: C 连接层 (rpc_connection.c) — 2 分

这一层封装了底层 socket 的读写操作。你需要理解一个核心问题：**TCP 的 `recv()` 和 `send()` 不保证一次调用就能收发全部数据**。

比如你要收 1000 字节，`recv()` 可能第一次只返回 500 字节，你得再调一次收剩下的。这就是为什么每个函数都需要一个循环。

### TODO 1: `connection_receive_data()` — 精确收取指定字节数

**思路：** 分配一个 buffer，循环调用 `recv()`，每次把新数据追加到 buffer 中已收到的数据之后，直到收满为止。

```c
uint8_t *connection_receive_data(connection_t *connection, size_t num_bytes) {
    // 第一步：检查连接是否打开
    if (!connection->open) {
        return NULL;
    }

    // 第二步：分配 buffer
    uint8_t *buffer = malloc(num_bytes);
    if (!buffer) {
        return NULL;
    }

    // 第三步：循环接收，直到收满 num_bytes
    size_t total_received = 0;
    while (total_received < num_bytes) {
        // recv() 的参数：socket fd, 写入位置, 还需要收多少, flags
        // buffer + total_received = 从 buffer 中已收到数据的末尾开始写
        // num_bytes - total_received = 还差多少字节
        ssize_t bytes = recv(connection->fd, buffer + total_received,
                             num_bytes - total_received, 0);

        if (bytes < 0) {
            // recv 返回负数表示出错
            if (errno == EINTR) {
                continue;  // EINTR 表示被信号中断，不是真的错误，重试即可
            }
            // 真正的错误：释放 buffer，关闭连接
            fprintf(stderr, "recv() error: %s\n", strerror(errno));
            free(buffer);
            connection_close(connection);
            return NULL;
        }
        if (bytes == 0) {
            // recv 返回 0 表示对方关闭了连接
            free(buffer);
            connection_close(connection);
            return NULL;
        }

        total_received += bytes;  // 累加已收到的字节数
    }

    return buffer;  // 调用者负责 free
}
```

**关键点：**
- `recv()` 返回值有三种情况：`> 0` 成功收到若干字节，`== 0` 对方关闭连接，`< 0` 出错
- `EINTR` 是 Unix 信号机制导致的中断，不是真正的错误，重试就行
- `buffer + total_received` 这个指针算术确保新数据写到已有数据的后面

### TODO 2: `connection_receive_length_prefix()` — 收取 4 字节长度前缀

**思路：** 复用 `connection_receive_data()` 收 4 字节，然后把网络字节序转成主机字节序。

```c
uint32_t *connection_receive_length_prefix(connection_t *connection) {
    // 复用 receive_data 收取 4 字节
    uint8_t *raw = connection_receive_data(connection, 4);
    if (!raw) {
        return NULL;
    }

    // 把 4 个字节拷贝到一个 uint32_t 中
    uint32_t net_value;
    memcpy(&net_value, raw, 4);
    free(raw);

    // ntohl = Network TO Host Long, 把大端序转成本机字节序
    uint32_t *result = malloc(sizeof(uint32_t));
    if (!result) {
        return NULL;
    }
    *result = ntohl(net_value);
    return result;
}
```

**为什么用 `memcpy` 而不是直接强制转换 `*(uint32_t *)raw`？** 因为 `raw` 可能没有按 4 字节对齐，直接强转在某些 CPU 上会崩溃（未对齐访问）。`memcpy` 是安全的做法。

### TODO 3: `connection_send_data()` — 可靠发送数据

**思路：** 和 `receive_data` 对称，循环调用 `send()` 直到全部发完。

```c
bool connection_send_data(connection_t *connection, uint8_t *data, size_t num_bytes) {
    if (!connection->open) {
        return false;
    }

    size_t total_sent = 0;
    while (total_sent < num_bytes) {
        ssize_t bytes = send(connection->fd, data + total_sent,
                             num_bytes - total_sent, 0);
        if (bytes < 0) {
            if (errno == EINTR) {
                continue;  // 信号中断，重试
            }
            fprintf(stderr, "send() error: %s\n", strerror(errno));
            connection_close(connection);
            return false;
        }
        total_sent += bytes;
    }

    return true;
}
```

**注意 `send()` 和 `recv()` 的区别：** `send()` 不会返回 0（除非你要求发 0 字节），所以不需要检查 `bytes == 0` 的情况。

---

## Part 2: C 服务器存根 (rpc_server_stub.c) — 3 分

这一层负责：监听连接、读取请求 JSON、在注册表中查找函数、调用 handler、返回响应 JSON。

### TODO 4: `process_json_request()` — 解析请求、调用函数、构建响应

这是最复杂的函数。它的输入是一个 JSON 字符串，输出是一个带长度前缀的响应 buffer。

**思路分步：**

```c
uint8_t *process_json_request(rpc_server_t *server, uint8_t *request_json_str) {
    cJSON *response = NULL;

    // ============ 第一步：解析 JSON ============
    cJSON *request = cJSON_Parse((char *)request_json_str);
    if (!request) {
        // JSON 格式有误，构建错误响应
        response = cJSON_CreateObject();
        cJSON_AddStringToObject(response, "status", "error");
        cJSON_AddStringToObject(response, "message", "Invalid JSON request");
        goto build_response;  // 跳到统一的序列化出口
    }

    // ============ 第二步：验证请求格式 ============
    // 请求必须有 "function"（字符串）和 "args"（数组）两个字段
    cJSON *func_item = cJSON_GetObjectItemCaseSensitive(request, "function");
    cJSON *args_item = cJSON_GetObjectItemCaseSensitive(request, "args");

    if (!cJSON_IsString(func_item) || !cJSON_IsArray(args_item)) {
        response = cJSON_CreateObject();
        cJSON_AddStringToObject(response, "status", "error");
        cJSON_AddStringToObject(response, "message",
                                "Invalid request format: missing 'function' or 'args'");
        goto build_response;
    }

    // ============ 第三步：在注册表中查找函数 ============
    const char *func_name = func_item->valuestring;
    cJSON* (*handler)(cJSON*) = NULL;  // 函数指针

    // 线性遍历注册表，找到名字匹配的 handler
    for (int i = 0; i < server->registry_size; i++) {
        if (strcmp(server->registry_name[i], func_name) == 0) {
            handler = server->registry_handler[i];
            break;
        }
    }

    if (!handler) {
        // 函数不存在
        response = cJSON_CreateObject();
        cJSON_AddStringToObject(response, "status", "error");
        char msg[256];
        snprintf(msg, sizeof(msg), "Function not found: %s", func_name);
        cJSON_AddStringToObject(response, "message", msg);
        goto build_response;
    }

    // ============ 第四步：调用函数 ============
    {
        cJSON *result = handler(args_item);  // 调用 handler，传入参数数组
        if (!result) {
            // handler 返回 NULL 表示执行出错（比如参数验证失败）
            response = cJSON_CreateObject();
            cJSON_AddStringToObject(response, "status", "error");
            char msg[256];
            snprintf(msg, sizeof(msg), "Execution error in function: %s", func_name);
            cJSON_AddStringToObject(response, "message", msg);
        } else {
            // 成功
            response = cJSON_CreateObject();
            cJSON_AddStringToObject(response, "status", "success");
            cJSON_AddItemToObject(response, "result", result);
            // 注意：result 的所有权转移给了 response，不需要单独 free
        }
    }

    // ============ 第五步：序列化响应 + 加长度前缀 ============
build_response:
    cJSON_Delete(request);  // 释放请求 JSON（如果 request 是 NULL，cJSON_Delete 不会崩溃）

    char *response_str = cJSON_PrintUnformatted(response);  // 序列化为紧凑 JSON 字符串
    cJSON_Delete(response);  // 释放响应 cJSON 对象
    if (!response_str) {
        return NULL;
    }

    // body_len 包含 null 终止符，因为 C 服务端约定发送的 JSON 以 \0 结尾
    uint32_t body_len = (uint32_t)strlen(response_str) + 1;
    uint32_t net_len = htonl(body_len);  // 转成网络字节序

    // 分配 [4 字节前缀] + [JSON body] 的 buffer
    uint8_t *output = malloc(4 + body_len);
    if (!output) {
        free(response_str);
        return NULL;
    }
    memcpy(output, &net_len, 4);            // 前 4 字节放长度
    memcpy(output + 4, response_str, body_len);  // 后面放 JSON
    free(response_str);

    return output;
}
```

**为什么用 `goto`？** 这里 `goto build_response` 是 C 语言中错误处理的常见模式。多个错误路径最终都需要做同样的清理和序列化操作，用 `goto` 比层层嵌套 `if-else` 更清晰。Linux 内核代码中大量使用这种模式。

### TODO 5: `handle_client()` — 处理一个客户端连接

**思路：** 创建 connection 对象，进入循环：读前缀 → 读请求 → 处理 → 发响应，直到客户端断开。

```c
bool handle_client(rpc_server_t *server, int fd) {
    connection_t *conn = connection_create(fd);
    if (!conn) return false;

    while (conn->open) {
        // 1. 读 4 字节长度前缀
        uint32_t *len_ptr = connection_receive_length_prefix(conn);
        if (!len_ptr) break;  // 客户端断开了
        uint32_t payload_len = *len_ptr;
        free(len_ptr);

        // 2. 根据长度前缀读取请求体
        uint8_t *request_data = connection_receive_data(conn, payload_len);
        if (!request_data) break;

        // 3. 处理请求（返回的是带长度前缀的完整响应 buffer）
        uint8_t *response = process_json_request(server, request_data);
        free(request_data);

        if (!response) {
            // 极端情况：处理函数返回 NULL，手动构建错误响应
            const char *err = "{\"status\":\"error\",\"message\":\"Internal server error\"}";
            uint32_t err_len = (uint32_t)strlen(err) + 1;
            uint32_t net_len = htonl(err_len);
            connection_send_data(conn, (uint8_t *)&net_len, 4);
            connection_send_data(conn, (uint8_t *)err, err_len);
            continue;
        }

        // 4. 从响应 buffer 的前 4 字节提取 body 长度，然后发送整个 buffer
        uint32_t resp_body_len;
        memcpy(&resp_body_len, response, 4);
        resp_body_len = ntohl(resp_body_len);
        bool sent = connection_send_data(conn, response, 4 + resp_body_len);
        free(response);

        if (!sent) break;  // 发送失败，退出循环
    }

    connection_destroy(conn);
    free(conn);
    return true;
}
```

### TODO 6: `rpc_server_start()` — 启动服务器主循环

**思路：** 调用辅助函数创建监听 socket，然后进入 `accept()` 循环，每接受一个客户端就调用 `handle_client()`。

```c
void rpc_server_start(rpc_server_t *server) {
    if (server->running) {
        fprintf(stderr, "Server is already running.\n");
        return;
    }

    // 创建监听 socket（bind + listen 都在这个辅助函数里完成了）
    int sockfd = setup_listening_socket(server->port);
    if (sockfd < 0) {
        fprintf(stderr, "Failed to set up listening socket.\n");
        return;
    }

    server->listen_fd = sockfd;
    server->running = true;
    printf("RPC Server listening on port %d...\n", server->port);

    // 主循环：等待并处理客户端连接
    while (server->running) {
        struct sockaddr_in client_addr;
        socklen_t addr_len = sizeof(client_addr);

        // accept() 阻塞等待新客户端连接
        int client_fd = accept(sockfd, (struct sockaddr *)&client_addr, &addr_len);
        if (client_fd < 0) {
            if (errno == EINTR) continue;  // 信号中断，重试
            fprintf(stderr, "accept() failed: %s\n", strerror(errno));
            break;
        }

        printf("Client connected from %s:%d\n",
               inet_ntoa(client_addr.sin_addr), ntohs(client_addr.sin_port));

        // 处理这个客户端（阻塞，直到客户端断开才返回）
        // 注意：这是单线程服务器，一次只能处理一个客户端
        handle_client(server, client_fd);

        printf("Client disconnected.\n");
    }

    // 清理
    close(sockfd);
    server->listen_fd = -1;
    server->running = false;
}
```

### TODO 7: `rpc_server_register_function()` — 注册函数到注册表

**思路：** 往数组里存一个 `(名字, 函数指针)` 对。检查重复和容量上限。

```c
bool rpc_server_register_function(rpc_server_t *server, char *name,
                                  cJSON* (*handler)(cJSON*)) {
    // 不允许在运行时注册
    if (server->running) {
        fprintf(stderr, "Cannot register functions while server is running.\n");
        return false;
    }

    // 检查容量
    if (server->registry_size >= MAX_REGISTRY_SIZE) {
        fprintf(stderr, "Function registry is full.\n");
        return false;
    }

    // 检查是否已存在同名函数
    for (int i = 0; i < server->registry_size; i++) {
        if (strcmp(server->registry_name[i], name) == 0) {
            fprintf(stderr, "Warning: function '%s' is already registered, overwriting.\n", name);
            server->registry_handler[i] = handler;
            return true;
        }
    }

    // 添加新条目
    server->registry_name[server->registry_size] = name;
    server->registry_handler[server->registry_size] = handler;
    server->registry_size++;
    printf("Registered function: %s\n", name);
    return true;
}
```

**注意：** `registry_name` 存的是指针，不是拷贝。因为 `main.c` 中传入的都是字符串字面量（如 `"add"`），它们的生命周期贯穿整个程序，所以这样做是安全的。

---

## Part 3: Python 客户端存根 (rpc_client_stub.py) — 3 分

这一层是 C 服务器存根的"镜像"——它把 Python 数据打包成 JSON 发给服务器，再解析收到的 JSON 响应。

### TODO 8: `connect()` — 建立 TCP 连接

```python
def connect(self):
    if self._is_connected:
        return  # 防止重复连接

    try:
        self.sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        self.sock.connect((self.host, self.port))
        self._is_connected = True
    except socket.error as e:
        self.sock = None
        self._is_connected = False
        raise ConnectionError(f"Failed to connect to {self.host}:{self.port}: {e}")
```

**`AF_INET`** = IPv4，**`SOCK_STREAM`** = TCP。失败时要把 `sock` 清理掉，防止留下半初始化的状态。

### TODO 9: `disconnect()` — 关闭连接

```python
def disconnect(self):
    if not self._is_connected:
        return

    try:
        if self.sock:
            self.sock.shutdown(socket.SHUT_RDWR)  # 通知对方不再收发
    except socket.error:
        pass  # 连接可能已经断了，忽略错误
    finally:
        if self.sock:
            self.sock.close()  # 真正关闭 socket
        self.sock = None
        self._is_connected = False
```

**`shutdown()` vs `close()` 的区别：** `shutdown(SHUT_RDWR)` 是优雅地告诉对方"我不读也不写了"，对方的 `recv()` 会收到 0。`close()` 是释放 socket 资源。先 `shutdown` 再 `close` 是好习惯。

### TODO 10: `_send_all()` — 可靠发送

```python
def _send_all(self, data: bytes):
    if not self._is_connected:
        raise ConnectionError("Not connected to server")

    try:
        self.sock.sendall(data)  # Python 的 sendall 已经内置了循环重试
    except socket.error as e:
        self._handle_socket_error(e, "send")
```

Python 比 C 简单得多，因为 `socket.sendall()` 已经帮你处理了部分发送的问题。

### TODO 11: `_recv_all()` — 精确接收指定字节数

```python
def _recv_all(self, num_bytes: int) -> bytes:
    if not self._is_connected:
        raise ConnectionError("Not connected to server")

    data = b""
    while len(data) < num_bytes:
        try:
            chunk = self.sock.recv(num_bytes - len(data))
        except socket.error as e:
            self._handle_socket_error(e, "recv")

        if not chunk:
            # recv 返回空 bytes 表示对方关闭了连接
            self._handle_socket_error(
                Exception("Connection closed by server"), "recv"
            )

        data += chunk  # 把新收到的数据追加到已有数据后面

    return data
```

和 C 版本的逻辑完全一样，只是语法不同。

### TODO 12: `_handle_socket_error()` — 错误处理

```python
def _handle_socket_error(self, e: Exception, operation: str):
    self.disconnect()  # 出错了就断开连接
    raise ConnectionError(f"Socket error during {operation}: {e}")
```

统一的错误处理入口：断开连接 + 抛异常。

### TODO 13: `call()` — 核心 RPC 调用方法

这是客户端最核心的函数，完成了完整的 "打包请求 → 发送 → 接收 → 解析响应" 流程。

```python
def call(self, func_name: str, *args: RPCValue) -> RPCValue:
    if not self._is_connected:
        raise ConnectionError("Not connected to server")

    # ===== 1. 构建 JSON 请求 =====
    request = {"function": func_name, "args": list(args)}
    try:
        # 序列化为 JSON 字节串，加 \x00 null 终止符（和 C 服务端的约定一致）
        request_bytes = json.dumps(request).encode("utf-8") + b"\x00"
    except (TypeError, ValueError) as e:
        raise MarshalingError(f"Failed to encode request: {e}")

    # ===== 2. 发送：4 字节长度前缀 + 请求体 =====
    # struct.pack("!I", ...) 把整数打包成 4 字节大端序（! = 网络字节序，I = unsigned int）
    length_prefix = struct.pack("!I", len(request_bytes))
    self._send_all(length_prefix + request_bytes)

    # ===== 3. 接收：先读 4 字节长度前缀 =====
    resp_len_data = self._recv_all(4)
    resp_len = struct.unpack("!I", resp_len_data)[0]  # 解包得到响应体长度

    # ===== 4. 再读响应体 =====
    resp_data = self._recv_all(resp_len)

    # ===== 5. 解析 JSON 响应 =====
    try:
        resp_str = resp_data.rstrip(b"\x00").decode("utf-8")  # 去掉 null 终止符
        response = json.loads(resp_str)
    except (json.JSONDecodeError, UnicodeDecodeError) as e:
        raise MarshalingError(f"Failed to decode response: {e}")

    # ===== 6. 根据 status 字段处理结果 =====
    if "status" not in response:
        raise ProtocolError("Response missing 'status' field")

    if response["status"] == "error":
        msg = response.get("message", "Unknown error")
        # 根据错误消息内容选择合适的异常类型
        if "not found" in msg.lower():
            raise FunctionNotFoundError(msg)
        else:
            raise ExecutionError(msg)

    if response["status"] == "success":
        return response.get("result")

    raise ProtocolError(f"Unknown response status: {response['status']}")
```

**`struct.pack("!I", value)` 解释：**
- `!` = 网络字节序（大端）
- `I` = unsigned int（4 字节）
- 这和 C 端的 `htonl()` 做的是完全一样的事情

---

## Part 4: 服务器应用 handler (server_app/main.c) — 1 分

每个 handler 函数的职责是：**在 cJSON 世界和 C 原生类型世界之间做转换**。模式完全统一：

```
1. 验证参数个数
2. 验证参数类型，提取出 C 原生值
3. 调用 _impl 函数
4. 把 C 返回值包装回 cJSON
5. 如果任何一步失败，返回 NULL
```

### handler 模式示例：`handle_add`（已给出作参考）

```c
cJSON *handle_add(cJSON *args) {
    if (cJSON_GetArraySize(args) != 2) return NULL;  // 必须恰好 2 个参数

    int32_t a, b;
    if (!parse_int32(cJSON_GetArrayItem(args, 0), &a)) return NULL;  // 第一个参数是整数
    if (!parse_int32(cJSON_GetArrayItem(args, 1), &b)) return NULL;  // 第二个参数是整数

    return cJSON_CreateNumber(add_impl(a, b));  // 调用实现函数，包装结果
}
```

### `handle_greet` — 字符串参数，字符串返回值

```c
cJSON *handle_greet(cJSON *args) {
    if (cJSON_GetArraySize(args) != 1) return NULL;

    cJSON *name_item = cJSON_GetArrayItem(args, 0);
    if (!cJSON_IsString(name_item)) return NULL;  // 必须是字符串

    char *result = greet_impl(name_item->valuestring);  // greet_impl 返回 malloc 的字符串
    if (!result) return NULL;

    cJSON *ret = cJSON_CreateString(result);
    free(result);  // greet_impl 返回的字符串是 malloc 分配的，用完要 free
    return ret;
}
```

**关键：** `greet_impl()` 内部用 `malloc` 分配了返回的字符串，handler 用完后必须 `free(result)`。`cJSON_CreateString` 会自己拷贝一份字符串，所以 `free` 是安全的。

### `handle_echo` — 直接返回输入参数

```c
cJSON *handle_echo(cJSON *args) {
    if (cJSON_GetArraySize(args) != 1) return NULL;

    // cJSON_Duplicate 深拷贝一份 cJSON 节点
    // 第二个参数 cJSON_True 表示递归拷贝子节点
    return cJSON_Duplicate(cJSON_GetArrayItem(args, 0), cJSON_True);
}
```

**为什么要 Duplicate？** 因为 `args` 是 `request` JSON 的一部分，后面 `request` 会被 `cJSON_Delete` 释放。如果你直接返回 `cJSON_GetArrayItem(args, 0)` 的指针，它会变成悬空指针。

### `handle_no_return` — 无参数无返回值

```c
cJSON *handle_no_return(cJSON *args) {
    if (cJSON_GetArraySize(args) != 0) return NULL;  // 不接受任何参数

    no_return_impl();
    return cJSON_CreateNull();  // void 函数映射到 JSON null
}
```

### `handle_divide` — 需要处理错误（除以零）

```c
cJSON *handle_divide(cJSON *args) {
    if (cJSON_GetArraySize(args) != 2) return NULL;

    int32_t num, den;
    if (!parse_int32(cJSON_GetArrayItem(args, 0), &num)) return NULL;
    if (!parse_int32(cJSON_GetArrayItem(args, 1), &den)) return NULL;

    bool error = false;
    int32_t result = divide_impl(num, den, &error);  // error 是输出参数
    if (error) return NULL;  // 除以零，返回 NULL 触发 ExecutionError

    return cJSON_CreateNumber(result);
}
```

### `handle_sum_array` — 数组参数

```c
cJSON *handle_sum_array(cJSON *args) {
    // args 本身是 [arg1]，而 arg1 是一个整数数组
    if (cJSON_GetArraySize(args) != 1) return NULL;

    cJSON *arr = cJSON_GetArrayItem(args, 0);  // 取出内层数组
    if (!cJSON_IsArray(arr)) return NULL;

    // 把 cJSON 数组转成 C 的 int32_t 数组
    int size = cJSON_GetArraySize(arr);
    int32_t *numbers = malloc(size * sizeof(int32_t));
    if (!numbers) return NULL;

    for (int i = 0; i < size; i++) {
        if (!parse_int32(cJSON_GetArrayItem(arr, i), &numbers[i])) {
            free(numbers);  // 转换失败时记得释放
            return NULL;
        }
    }

    int32_t result = sum_array_impl(numbers, size);
    free(numbers);  // 用完释放
    return cJSON_CreateNumber(result);
}
```

**注意嵌套结构：** Python 端调用 `client.call("sum_array", [1,2,3])`，到服务端 `args` 是 `[[1,2,3]]`（外层是参数列表，内层才是真正的数组）。所以要先 `GetArrayItem(args, 0)` 取出内层数组。

### `handle_process_person` — 对象/字典参数

```c
cJSON *handle_process_person(cJSON *args) {
    if (cJSON_GetArraySize(args) != 1) return NULL;

    cJSON *obj = cJSON_GetArrayItem(args, 0);
    if (!cJSON_IsObject(obj)) return NULL;

    // 从 JSON 对象中提取各字段
    cJSON *name_item = cJSON_GetObjectItemCaseSensitive(obj, "name");
    cJSON *age_item = cJSON_GetObjectItemCaseSensitive(obj, "age");
    cJSON *student_item = cJSON_GetObjectItemCaseSensitive(obj, "is_student");

    // 验证每个字段的类型
    if (!cJSON_IsString(name_item) || !cJSON_IsNumber(age_item) || !cJSON_IsBool(student_item))
        return NULL;

    // 填充 C 结构体
    struct Person person;
    person.name = name_item->valuestring;  // 指向 cJSON 内部的字符串，不需要 free
    person.age = age_item->valueint;
    person.is_student = cJSON_IsTrue(student_item);

    char *result = process_person_impl(&person);
    if (!result) return NULL;

    cJSON *ret = cJSON_CreateString(result);
    free(result);
    return ret;
}
```

### `handle_get_greetings` — 字符串数组参数，字符串数组返回值

```c
cJSON *handle_get_greetings(cJSON *args) {
    if (cJSON_GetArraySize(args) != 1) return NULL;

    cJSON *arr = cJSON_GetArrayItem(args, 0);
    if (!cJSON_IsArray(arr)) return NULL;

    // 把 cJSON 字符串数组转成 C 的 char** 数组
    int count = cJSON_GetArraySize(arr);
    char **names = malloc(count * sizeof(char *));
    if (!names) return NULL;

    for (int i = 0; i < count; i++) {
        cJSON *item = cJSON_GetArrayItem(arr, i);
        if (!cJSON_IsString(item)) {
            free(names);  // names 数组本身要释放，但里面的指针指向 cJSON 内部，不需要释放
            return NULL;
        }
        names[i] = item->valuestring;
    }

    // 调用实现函数
    char **greetings = get_greetings_impl(names, count);
    free(names);  // names 用完了
    if (!greetings) return NULL;

    // 把 C 的 char** 转回 cJSON 数组
    cJSON *result = cJSON_CreateArray();
    for (int i = 0; i < count; i++) {
        cJSON_AddItemToArray(result, cJSON_CreateString(greetings[i]));
        free(greetings[i]);  // 每个 greeting 是 greet_impl 用 malloc 分配的
    }
    free(greetings);  // greetings 数组本身也要释放

    return result;
}
```

**内存管理是这个函数最容易出错的地方。** `get_greetings_impl` 返回一个 `malloc` 分配的 `char**` 数组，数组中每个元素又是 `malloc` 分配的字符串。你需要逐个释放字符串，再释放数组本身。

---

## Part 5: Report (report.md) — 3 分

报告需要覆盖两块内容：

1. **系统设计理解（2 分）：** 解释架构、协议格式、marshaling/unmarshaling、函数注册与分发、连接管理和错误处理
2. **Benchmark 结果（1 分）：** 运行 `benchmark.py`，贴上结果，做简要分析

运行 benchmark 的方法：
```bash
cd server_app && make && ./server 9000 &
python3 client_app/benchmark.py localhost 9000
```

---

## Bonus: 性能优化 — 3 分

Bonus 要求在 `/bonus` 目录创建一份独立的优化版实现。以下是四项优化的思路：

### 优化 1: TCP_NODELAY

**问题：** TCP 默认启用 Nagle 算法——它会把小数据包攒起来合并发送以提高网络利用率。但对 RPC 来说，每个请求都需要立即发出去然后等响应，Nagle 引入的延迟是有害的。

**解决：** 在 socket 上设置 `TCP_NODELAY` 选项。

```c
// C 服务端，在 accept 到新连接后
int flag = 1;
setsockopt(fd, IPPROTO_TCP, TCP_NODELAY, &flag, sizeof(flag));
```

```python
# Python 客户端，在 connect 后
self.sock.setsockopt(socket.IPPROTO_TCP, socket.TCP_NODELAY, 1)
```

### 优化 2: Hash Table 函数分发

**问题：** 原版用线性数组遍历查找函数名，O(n)。

**解决：** 用哈希表，O(1) 平均查找。选用经典的 djb2 哈希函数，64 个桶，链表处理冲突。

```c
// 哈希函数
static uint32_t hash_name(const char *str) {
    uint32_t h = 5381;
    int c;
    while ((c = (unsigned char)*str++))
        h = ((h << 5) + h) + c;  // h * 33 + c
    return h & (HASH_TABLE_SIZE - 1);  // 取模，HASH_TABLE_SIZE 必须是 2 的幂
}
```

需要修改 `rpc_server_stub.h` 中的 `rpc_server_t` 结构体，把两个数组替换为哈希桶数组。

### 优化 3: writev() 合并发送

**问题：** 原版发送响应时先发 4 字节前缀，再发 JSON body——两次 `send()` 系统调用。

**解决：** 用 `writev()` 把两段数据合并为一次系统调用。

```c
#include <sys/uio.h>

bool connection_send_with_prefix(connection_t *conn, uint8_t *data, size_t num_bytes) {
    uint32_t net_len = htonl((uint32_t)num_bytes);

    struct iovec iov[2];
    iov[0].iov_base = &net_len;   // 第一段：4 字节长度前缀
    iov[0].iov_len = 4;
    iov[1].iov_base = data;       // 第二段：数据体
    iov[1].iov_len = num_bytes;

    // writev 把两段数据作为一个整体发送，只需一次系统调用
    writev(conn->fd, iov, 2);
    // （实际代码中还需要处理部分写入和 EINTR）
}
```

### 优化 4: 预分配接收缓冲区

**问题：** 原版每次 `connection_receive_data` 都 `malloc` 一个新 buffer，处理完再 `free`。高频 RPC 调用中，频繁 malloc/free 有开销。

**解决：** 在 `connection_t` 中预分配一个 64KB 缓冲区，小消息直接用它，大消息才 fallback 到 malloc。

```c
typedef struct {
    int fd;
    bool open;
    uint8_t *recv_buf;      // 预分配缓冲区
    size_t recv_buf_size;   // 缓冲区大小
} connection_t;
```

Python 端类似，用 `bytearray` + `memoryview` + `socket.recv_into()` 避免重复创建 bytes 对象。

---

## 总结：做这份作业的顺序建议

1. **先读懂协议和已有代码。** 理解 `connection_t` 结构体、`rpc_server_t` 结构体、cJSON API 的基本用法。
2. **从底层往上写。** 先完成 `rpc_connection.c`（最简单，纯 socket 操作），再写 `rpc_server_stub.c`（中等，需要用 cJSON），再写 `rpc_client_stub.py`（Python 比 C 简单），最后写 `server_app/main.c` 的 handler（模式统一，参考 `handle_add`）。
3. **每完成一层就测试。** 全部写完后 `make && ./server 9000`，然后 `python3 client_app/test.py localhost 9000`。
4. **写 report。** 运行 benchmark，把结果贴进去，分析一下延迟和吞吐量。
5. **做 bonus。** 把代码拷贝到 `bonus/` 目录，应用优化，跑 benchmark 对比。
