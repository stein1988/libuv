# Libuv Code Wiki

## 项目概述

Libuv 是一个跨平台支持库，专注于异步 I/O。它最初为 Node.js 开发，现已被 Luvit、Julia、uvloop 等多个项目采用。

**核心特性：**
- 基于 epoll、kqueue、IOCP、event ports 的全功能事件循环
- 异步 TCP/UDP 套接字
- 异步 DNS 解析
- 异步文件和文件系统操作
- 文件系统事件监控
- ANSI escape code 控制的 TTY
- IPC（Unix 域套接字或 Windows 命名管道）
- 子进程管理
- 线程池
- 信号处理
- 高精度时钟
- 线程和同步原语

---

## 整体架构

```
┌─────────────────────────────────────────────────────────────┐
│                         应用层                                │
│                  (用户代码 / Node.js / Luvit)                │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    公共 API (uv.h)                           │
│         Handle/Request 抽象层 + 回调接口定义                   │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│              平台无关核心实现 (src/)                           │
│    Loop │ Timer │ Threadpool │ Async │ Queue │ FS Poll       │
└─────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┴───────────────┐
              ▼                               ▼
┌─────────────────────────┐       ┌─────────────────────────┐
│   Unix 后端 (src/unix/) │       │   Windows 后端 (src/win/) │
│   epoll / kqueue        │       │   IOCP / Overlapped I/O  │
│   / solaris event ports│       │                         │
└─────────────────────────┘       └─────────────────────────┘
```

---

## 目录结构

```
/workspace/
├── include/
│   └── uv.h                    # 主头文件，公共 API 声明
├── src/
│   ├── uv-common.h             # 公共工具宏和内部函数声明
│   ├── uv-common.c             # 公共实现
│   ├── loop-watcher.c           # Loop watcher 实现
│   ├── timer.c                 # 定时器实现
│   ├── threadpool.c            # 线程池实现
│   ├── queue.h                 # 队列数据结构
│   ├── unix/                   # Unix/Linux 后端
│   │   ├── core.c              # 核心事件循环
│   │   ├── internal.h          # Unix 内部头文件
│   │   ├── epoll.c             # Linux epoll 实现
│   │   ├── kqueue.c            # BSD kqueue 实现
│   │   ├── stream.c            # 流处理
│   │   ├── tcp.c               # TCP 实现
│   │   ├── udp.c               # UDP 实现
│   │   ├── pipe.c              # 管道实现
│   │   ├── process.c           # 进程管理
│   │   ├── signal.c            # 信号处理
│   │   ├── tty.c               # TTY 实现
│   │   ├── fs.c                # 文件系统操作
│   │   ├── thread.c            # 线程实现
│   │   └── async.c             # 异步通知
│   └── win/                    # Windows 后端
│       ├── core.c              # 核心事件循环
│       ├── internal.h          # Windows 内部头文件
│       ├── iocp.c              # IOCP 实现
│       ├── stream.c            # 流处理
│       ├── tcp.c               # TCP 实现
│       └── ...
├── test/                       # 测试套件
├── docs/                       # 文档 (Sphinx)
└── CMakeLists.txt              # CMake 构建配置
```

---

## 核心数据结构

### Handle 类型层次

```
uv_handle_t (基类)
├── uv_stream_t (流基类)
│   ├── uv_tcp_t
│   ├── uv_pipe_t
│   └── uv_tty_t
├── uv_udp_t
├── uv_timer_t
├── uv_async_t
├── uv_prepare_t
├── uv_check_t
├── uv_idle_t
├── uv_poll_t
├── uv_process_t
├── uv_fs_event_t
├── uv_fs_poll_t
└── uv_signal_t
```

### Request 类型层次

```
uv_req_t (基类)
├── uv_write_t
├── uv_connect_t
├── uv_shutdown_t
├── uv_udp_send_t
├── uv_fs_t
├── uv_work_t
├── uv_getaddrinfo_t
├── uv_getnameinfo_t
└── uv_random_t
```

---

## 主要模块职责

### 1. 事件循环 (Event Loop)

**核心文件：** `src/unix/core.c`, `src/win/core.c`

**关键结构体：**

```c
struct uv_loop_s {
    void* data;                          // 用户数据
    unsigned int active_handles;          // 活跃 handle 计数
    void* handle_queue[2];                // handle 双向链表
    union { void* unused; unsigned int count; } active_reqs;
    void* internal_fields;                // 内部扩展字段
    unsigned int stop_flag;               // 停止标志
    UV_LOOP_PRIVATE_FIELDS                // 平台特定字段
};
```

**关键函数：**

| 函数 | 说明 |
|------|------|
| `uv_loop_init()` | 初始化事件循环 |
| `uv_loop_close()` | 关闭并清理事件循环 |
| `uv_run()` | 运行事件循环，处理 I/O 和定时器 |
| `uv_stop()` | 停止事件循环 |
| `uv_default_loop()` | 获取默认事件循环 |

**运行模式：**

```c
typedef enum {
    UV_RUN_DEFAULT = 0,    // 运行直到没有活跃 handle/reques
    UV_RUN_ONCE,           // 阻塞等待一个事件后返回
    UV_RUN_NOWAIT          // 轮询一次，不阻塞
} uv_run_mode;
```

### 2. Handle 管理

**核心概念：** Handle 表示可观察的 I/O 资源

**公共 Handle 字段宏：**

```c
#define UV_HANDLE_FIELDS                                                      \
    void* data;                    /* 用户数据 */                            \
    uv_loop_t* loop;               /* 所属事件循环 */                        \
    uv_handle_type type;            /* handle 类型 */                         \
    uv_close_cb close_cb;           /* 关闭回调 */                            \
    void* handle_queue[2];          /* 链表指针 */                            \
    UV_HANDLE_PRIVATE_FIELDS        /* 私有字段 */
```

**关键函数：**

| 函数 | 说明 |
|------|------|
| `uv_close()` | 异步关闭 handle |
| `uv_ref()` | 增加 handle 引用计数 |
| `uv_unref()` | 减少 handle 引用计数 |
| `uv_is_active()` | 检查 handle 是否活跃 |
| `uv_walk()` | 遍历所有 handle |

### 3. Request 管理

**Request** 代表一次性操作，如写数据、连接等

**公共 Request 字段宏：**

```c
#define UV_REQ_FIELDS                                                         \
    void* data;                    /* 用户数据 */                            \
    uv_loop_t* loop;               /* 所属事件循环 */                        \
    uv_req_type type;              /* 请求类型 */                            \
    void* reserved[6];              /* 保留字段 */                            \
    UV_REQ_PRIVATE_FIELDS          /* 私有字段 */
```

**关键函数：**

| 函数 | 说明 |
|------|------|
| `uv_cancel()` | 取消 pending 的 request |

### 4. Stream (流)

**继承关系：** `uv_stream_t` 继承自 `uv_handle_t`

```c
struct uv_stream_s {
    UV_HANDLE_FIELDS
    size_t write_queue_size;        // 写队列大小
    uv_alloc_cb alloc_cb;           // 内存分配回调
    uv_read_cb read_cb;             // 读回调
    UV_STREAM_PRIVATE_FIELDS
};
```

**关键函数：**

| 函数 | 说明 |
|------|------|
| `uv_listen()` | 监听连接 |
| `uv_accept()` | 接受连接 |
| `uv_read_start()` | 开始读取 |
| `uv_read_stop()` | 停止读取 |
| `uv_write()` | 写入数据 |
| `uv_write2()` | 写入数据（带句柄传递）|
| `uv_shutdown()` | 关闭写入端 |

### 5. TCP

**结构体：**

```c
struct uv_tcp_s {
    UV_HANDLE_FIELDS
    UV_STREAM_FIELDS
    UV_TCP_PRIVATE_FIELDS
};
```

**关键函数：**

| 函数 | 说明 |
|------|------|
| `uv_tcp_init()` | 初始化 TCP handle |
| `uv_tcp_bind()` | 绑定地址 |
| `uv_tcp_connect()` | 异步连接 |
| `uv_tcp_nodelay()` | 设置 Nagle 算法 |
| `uv_tcp_keepalive()` | 设置 keepalive |
| `uv_tcp_getsockname()` | 获取本地地址 |
| `uv_tcp_getpeername()` | 获取远程地址 |

### 6. UDP

**结构体：**

```c
struct uv_udp_s {
    UV_HANDLE_FIELDS
    size_t send_queue_size;         // 发送队列大小
    size_t send_queue_count;        // 发送请求计数
    UV_UDP_PRIVATE_FIELDS
};
```

**关键标志：**

```c
enum uv_udp_flags {
    UV_UDP_IPV6ONLY = 1,            // IPv6 only
    UV_UDP_PARTIAL = 2,             // 消息被截断
    UV_UDP_REUSEADDR = 4,           // 地址复用
    UV_UDP_RECVMMSG = 256           // 使用 recvmmsg
};
```

**关键函数：**

| 函数 | 说明 |
|------|------|
| `uv_udp_init()` | 初始化 UDP handle |
| `uv_udp_bind()` | 绑定地址 |
| `uv_udp_send()` | 发送数据 |
| `uv_udp_recv_start()` | 开始接收 |
| `uv_udp_recv_stop()` | 停止接收 |
| `uv_udp_set_membership()` | 设置多播组成员 |

### 7. 定时器 (Timer)

**结构体：**

```c
struct uv_timer_s {
    UV_HANDLE_FIELDS
    UV_TIMER_PRIVATE_FIELDS
};
```

**关键函数：**

| 函数 | 说明 |
|------|------|
| `uv_timer_init()` | 初始化定时器 |
| `uv_timer_start()` | 启动定时器 |
| `uv_timer_stop()` | 停止定时器 |
| `uv_timer_again()` | 重新启动重复定时器 |
| `uv_timer_set_repeat()` | 设置重复间隔 |
| `uv_timer_get_repeat()` | 获取重复间隔 |

### 8. 线程池

**文件：** `src/threadpool.c`

**工作类型：**

```c
enum uv__work_kind {
    UV__WORK_CPU,        // CPU 密集型任务
    UV__WORK_FAST_IO,    // 快速 I/O
    UV__WORK_SLOW_IO     // 慢速 I/O（文件操作）
};
```

**关键函数：**

| 函数 | 说明 |
|------|------|
| `uv_queue_work()` | 提交工作到线程池 |
| `uv_work_t` | 工作请求结构体 |

### 9. 异步通知 (Async)

**用途：** 从其他线程向事件循环发送通知

**关键函数：**

| 函数 | 说明 |
|------|------|
| `uv_async_init()` | 初始化异步 handle |
| `uv_async_send()` | 发送异步信号 |

### 10. 信号处理

**结构体：**

```c
struct uv_signal_s {
    UV_HANDLE_FIELDS
    uv_signal_cb signal_cb;          // 信号回调
    int signum;                     // 信号编号
    UV_SIGNAL_PRIVATE_FIELDS
};
```

**关键函数：**

| 函数 | 说明 |
|------|------|
| `uv_signal_init()` | 初始化信号 handle |
| `uv_signal_start()` | 开始监听信号 |
| `uv_signal_start_oneshot()` | 单次信号监听 |
| `uv_signal_stop()` | 停止监听 |

### 11. 进程管理

**结构体：**

```c
struct uv_process_s {
    UV_HANDLE_FIELDS
    uv_exit_cb exit_cb;              // 退出回调
    int pid;                        // 进程 ID
    UV_PROCESS_PRIVATE_FIELDS
};
```

**关键函数：**

| 函数 | 说明 |
|------|------|
| `uv_spawn()` | 启动子进程 |
| `uv_process_kill()` | 发送信号给子进程 |
| `uv_kill()` | 通过 PID 发送信号 |
| `uv_process_get_pid()` | 获取进程 ID |

### 12. 文件系统事件

**结构体：**

```c
struct uv_fs_event_s {
    UV_HANDLE_FIELDS
    char* path;                     // 监控路径
    UV_FS_EVENT_PRIVATE_FIELDS
};
```

**事件类型：**

```c
enum uv_fs_event {
    UV_RENAME = 1,                   // 文件重命名
    UV_CHANGE = 2                    // 文件变更
};
```

**关键函数：**

| 函数 | 说明 |
|------|------|
| `uv_fs_event_init()` | 初始化 fs event handle |
| `uv_fs_event_start()` | 开始监控 |
| `uv_fs_event_stop()` | 停止监控 |

### 13. 文件系统轮询

**基于 stat() 的文件轮询：**

```c
struct uv_fs_poll_s {
    UV_HANDLE_FIELDS
    void* poll_ctx;                 // 轮询上下文
};
```

**关键函数：**

| 函数 | 说明 |
|------|------|
| `uv_fs_poll_init()` | 初始化轮询 handle |
| `uv_fs_poll_start()` | 开始轮询 |
| `uv_fs_poll_stop()` | 停止轮询 |

### 14. DNS 解析

**结构体：**

```c
struct uv_getaddrinfo_s {
    UV_REQ_FIELDS
    UV_GETADDRINFO_PRIVATE_FIELDS
};
```

**关键函数：**

| 函数 | 说明 |
|------|------|
| `uv_getaddrinfo()` | 异步 DNS 解析（主机名→IP）|
| `uv_getnameinfo()` | 异步 DNS 解析（IP→主机名）|
| `uv_freeaddrinfo()` | 释放 addrinfo 内存 |

### 15. 管道 (Pipe)

**结构体：**

```c
struct uv_pipe_s {
    UV_HANDLE_FIELDS
    UV_STREAM_FIELDS
    int ipc;                         // 是否用于 IPC
    UV_PIPE_PRIVATE_FIELDS
};
```

**关键函数：**

| 函数 | 说明 |
|------|------|
| `uv_pipe_init()` | 初始化管道 |
| `uv_pipe_bind()` | 绑定管道名称 |
| `uv_pipe_connect()` | 连接命名管道 |
| `uv_pipe_open()` | 打开现有文件描述符 |
| `uv_pipe_pending_count()` | 获取待处理句柄数 |

### 16. TTY

**结构体：**

```c
struct uv_tty_s {
    UV_HANDLE_FIELDS
    UV_STREAM_FIELDS
    UV_TTY_PRIVATE_FIELDS
};
```

**模式枚举：**

```c
typedef enum {
    UV_TTY_MODE_NORMAL,              // 正常模式
    UV_TTY_MODE_RAW,                 // 原始输入模式
    UV_TTY_MODE_IO                   // 二进制安全 I/O
} uv_tty_mode_t;
```

**关键函数：**

| 函数 | 说明 |
|------|------|
| `uv_tty_init()` | 初始化 TTY |
| `uv_tty_set_mode()` | 设置终端模式 |
| `uv_tty_reset_mode()` | 重置终端模式 |
| `uv_tty_get_winsize()` | 获取窗口大小 |

### 17. 线程原语

**互斥锁 (Mutex)：**

| 函数 | 说明 |
|------|------|
| `uv_mutex_init()` | 初始化互斥锁 |
| `uv_mutex_lock()` | 加锁 |
| `uv_mutex_unlock()` | 解锁 |
| `uv_mutex_trylock()` | 尝试加锁 |
| `uv_mutex_destroy()` | 销毁互斥锁 |

**读写锁 (RWLock)：**

| 函数 | 说明 |
|------|------|
| `uv_rwlock_init()` | 初始化读写锁 |
| `uv_rwlock_rdlock()` | 读锁 |
| `uv_rwlock_wrlock()` | 写锁 |
| `uv_rwlock_rdunlock()` | 释放读锁 |
| `uv_rwlock_wrunlock()` | 释放写锁 |

**信号量 (Semaphore)：**

| 函数 | 说明 |
|------|------|
| `uv_sem_init()` | 初始化信号量 |
| `uv_sem_wait()` | 等待 |
| `uv_sem_post()` | 发布 |
| `uv_sem_trywait()` | 尝试等待 |

**条件变量 (Condvar)：**

| 函数 | 说明 |
|------|------|
| `uv_cond_init()` | 初始化条件变量 |
| `uv_cond_signal()` | 发送信号 |
| `uv_cond_broadcast()` | 广播 |
| `uv_cond_wait()` | 等待 |

**屏障 (Barrier)：**

| 函数 | 说明 |
|------|------|
| `uv_barrier_init()` | 初始化屏障 |
| `uv_barrier_wait()` | 等待 |
| `uv_barrier_destroy()` | 销毁屏障 |

### 18. 线程管理

**关键函数：**

| 函数 | 说明 |
|------|------|
| `uv_thread_create()` | 创建线程 |
| `uv_thread_join()` | 等待线程结束 |
| `uv_thread_detach()` | 分离线程 |
| `uv_thread_self()` | 获取当前线程 ID |
| `uv_thread_equal()` | 比较线程 ID |

---

## Handle 标志位

```c
enum {
    // 所有 handle 共享
    UV_HANDLE_CLOSING        = 0x00000001,
    UV_HANDLE_CLOSED         = 0x00000002,
    UV_HANDLE_ACTIVE         = 0x00000004,
    UV_HANDLE_REF            = 0x00000008,
    UV_HANDLE_INTERNAL       = 0x00000010,
    
    // 流相关
    UV_HANDLE_LISTENING      = 0x00000040,
    UV_HANDLE_CONNECTION     = 0x00000080,
    UV_HANDLE_SHUTTING       = 0x00000100,
    UV_HANDLE_SHUT           = 0x00000200,
    UV_HANDLE_READABLE       = 0x00004000,
    UV_HANDLE_WRITABLE       = 0x00008000,
    
    // TCP 相关
    UV_HANDLE_IPV6           = 0x00400000,
    UV_HANDLE_TCP_NODELAY   = 0x01000000,
    UV_HANDLE_TCP_KEEPALIVE  = 0x02000000,
    
    // 进程相关
    UV_HANDLE_REAP           = 0x10000000
};
```

---

## 宏定义

### Handle 操作宏

```c
// 检查 handle 是否活跃
#define uv__is_active(h)          (((h)->flags & UV_HANDLE_ACTIVE) != 0)

// 检查 handle 是否正在关闭
#define uv__is_closing(h)        (((h)->flags & (UV_HANDLE_CLOSING | UV_HANDLE_CLOSED)) != 0)

// 启动 handle
#define uv__handle_start(h)      /* 设置 ACTIVE 标志，可能增加引用计数 */

// 停止 handle
#define uv__handle_stop(h)       /* 清除 ACTIVE 标志，可能减少引用计数 */

// 引用 handle
#define uv__handle_ref(h)       /* 增加引用计数 */

// 取消引用 handle
#define uv__handle_unref(h)     /* 减少引用计数 */

// 初始化 handle
#define uv__handle_init(loop_, h, type_) /* 设置 loop/type，添加到 handle_queue */
```

### Request 操作宏

```c
// 注册 request
#define uv__req_register(loop, req)      ((loop)->active_reqs.count++)

// 注销 request
#define uv__req_unregister(loop, req)    ((loop)->active_reqs.count--)

// 检查是否有活跃 request
#define uv__has_active_reqs(loop)        ((loop)->active_reqs.count > 0)
```

### 容器操作宏

```c
// 获取结构体指针（从成员到包含结构体）
#define container_of(ptr, type, member)  \
    ((type *) ((char *) (ptr) - offsetof(type, member)))
```

---

## 平台特定实现

### Unix 后端 (`src/unix/`)

| 文件 | 说明 |
|------|------|
| `core.c` | 事件循环核心 |
| `epoll.c` | Linux epoll 后端 |
| `kqueue.c` | BSD kqueue 后端 |
| `stream.c` | 流操作 |
| `tcp.c` | TCP 实现 |
| `udp.c` | UDP 实现 |
| `pipe.c` | Unix 管道/域套接字 |
| `process.c` | 进程管理 |
| `signal.c` | 信号处理 |
| `tty.c` | 终端处理 |
| `fs.c` | 文件系统操作 |
| `thread.c` | 线程实现 |
| `async.c` | 异步通知 |

### Windows 后端 (`src/win/`)

| 文件 | 说明 |
|------|------|
| `core.c` | 事件循环核心 |
| `iocp.c` | IOCP 实现 |
| `stream.c` | 流操作 |
| `tcp.c` | TCP 实现 |
| `udp.c` | UDP 实现 |
| `pipe.c` | 命名管道 |
| `process.c` | 进程管理 |
| `signal.c` | 信号处理 |
| `tty.c` | 终端处理 |
| `fs.c` | 文件系统操作 |

---

## 依赖关系

### 系统依赖

**Linux：**
- libc
- libpthread
- kernel headers (for syscalls)

**macOS：**
- CoreFoundation
- libpthread

**Windows：**
- kernel32.dll
- ws2_32.dll (Winsock)
- advapi32.dll

### 内部依赖

```
uv.h (API)
    │
    ▼
uv-common.h
    │
    ├── queue.h (队列实现)
    ├── tree.h (红黑树实现)
    └── strscpy.h (字符串工具)
    │
    ▼
src/unix/internal.h 或 src/win/internal.h
    │
    ▼
平台特定实现
    │
    ├── epoll.c / kqueue.c / iocp.c (I/O 多路复用)
    ├── stream.c (流处理)
    ├── timer.c (定时器)
    └── threadpool.c (线程池)
```

---

## 错误处理

### 错误码映射

Libuv 定义了完整的错误码集合，通过 `UV_ERRNO_MAP` 宏生成：

```c
typedef enum {
    UV_E2BIG           = UV__E2BIG,
    UV_EACCES          = UV__EACCES,
    UV_EADDRINUSE      = UV__EADDRINUSE,
    UV_EAGAIN          = UV__EAGAIN,
    // ... 更多错误码
} uv_errno_t;
```

### 错误处理函数

| 函数 | 说明 |
|------|------|
| `uv_strerror(int err)` | 获取错误描述字符串 |
| `uv_err_name(int err)` | 获取错误名称 |
| `uv_translate_sys_error(int sys_errno)` | 转换系统错误码 |

---

## 项目构建

### CMake 构建（推荐）

```bash
# 创建构建目录
mkdir -p build
cd build

# 生成项目（启用测试）
cmake .. -DBUILD_TESTING=ON

# 编译
cmake --build build -j <n>

# 运行测试
ctest -C Debug --output-on-failure

# 或手动运行测试
./uv_run_tests          # 共享库构建
./uv_run_tests_a        # 静态库构建
```

### Autotools 构建（Unix）

```bash
sh autogen.sh
./configure
make
make check
make install
```

### 运行单个测试

```bash
# 在子进程中运行
./uv_run_tests_a TEST_NAME

# 在同一进程中运行
./uv_run_tests_a TEST_NAME TEST_NAME
```

### 调试工具

**GDB（跟踪子进程）：**
```bash
gdb --args ./uv_run_tests_a TEST_NAME
(gdb) set follow-fork-mode child
```

**Valgrind：**
```bash
valgrind --trace-children=yes -v --tool=memcheck \
    --leak-check=full --track-origins=yes \
    --show-reachable=yes --log-file=memcheck-%p.log \
    ./uv_run_tests_a TEST_NAME
```

---

## 回调类型定义

```c
// 内存分配回调
typedef void (*uv_alloc_cb)(uv_handle_t* handle, size_t suggested_size, uv_buf_t* buf);

// 读取回调
typedef void (*uv_read_cb)(uv_stream_t* stream, ssize_t nread, const uv_buf_t* buf);

// 写入回调
typedef void (*uv_write_cb)(uv_write_t* req, int status);

// 连接回调
typedef void (*uv_connect_cb)(uv_connect_t* req, int status);

// 关闭回调
typedef void (*uv_close_cb)(uv_handle_t* handle);

// 定时器回调
typedef void (*uv_timer_cb)(uv_timer_t* handle);

// 异步回调
typedef void (*uv_async_cb)(uv_async_t* handle);

// 信号回调
typedef void (*uv_signal_cb)(uv_signal_t* handle, int signum);

// 进程退出回调
typedef void (*uv_exit_cb)(uv_process_t*, int64_t exit_status, int term_signal);

// 工作回调
typedef void (*uv_work_cb)(uv_work_t* req);

// 文件系统事件回调
typedef void (*uv_fs_event_cb)(uv_fs_event_t* handle, const char* filename, int events, int status);

// DNS 回调
typedef void (*uv_getaddrinfo_cb)(uv_getaddrinfo_t* req, int status, struct addrinfo* res);

// 线程入口
typedef void (*uv_thread_cb)(void* arg);
```

---

## 常用示例模式

### TCP 服务器

```c
// 1. 初始化
uv_tcp_t server;
uv_tcp_init(loop, &server);

// 2. 绑定
struct sockaddr_in addr;
uv_ip4_addr("0.0.0.0", 8080, &addr);
uv_tcp_bind(&server, (const struct sockaddr*)&addr, 0);

// 3. 监听
uv_listen((uv_stream_t*)&server, 128, on_connect);

// 4. 接受连接
void on_connect(uv_stream_t* server, int status) {
    uv_tcp_t* client = malloc(sizeof(uv_tcp_t));
    uv_tcp_init(loop, client);
    uv_accept(server, (uv_stream_t*)client);
    uv_read_start((uv_stream_t*)client, alloc_cb, on_read);
}
```

### 定时器

```c
// 1. 初始化
uv_timer_t timer;
uv_timer_init(loop, &timer);

// 2. 启动（100ms 后触发，之后每 500ms 重复）
uv_timer_start(&timer, on_timeout, 100, 500);

// 3. 回调
void on_timeout(uv_timer_t* handle) {
    // 处理定时任务
}

// 4. 停止
uv_timer_stop(&timer);
```

### 线程池工作

```c
// 1. 提交工作
uv_work_t* req = malloc(sizeof(uv_work_t));
uv_queue_work(loop, req, do_work, after_work);

// 2. 工作函数（在线程池中执行）
void do_work(uv_work_t* req) {
    // CPU 密集型或阻塞操作
}

// 3. 完成回调（在事件循环线程中执行）
void after_work(uv_work_t* req, int status) {
    // 处理结果
    free(req);
}
```

---

## 版本信息

Libuv 遵循语义版本化（SemVer），从 1.0.0 版本开始。

查看版本：
```c
unsigned int version = uv_version();          // 返回 1.x.y 格式
const char* version_str = uv_version_string(); // 返回 "1.x.y" 字符串
```

---

## 许可证

Libuv 采用 MIT 许可证。API/ABI 在主版本之间保持稳定。
