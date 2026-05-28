# 资源问题排查指南

适用于：文件描述符泄漏、句柄泄漏、堆栈溢出、内存耗尽 (OOM)、ulimit 限制

---

## 1. 文件描述符泄漏

### 症状
- "Too many open files" 错误
- `socket()` / `accept()` / `open()` 返回 -1, errno = EMFILE
- 程序运行一段时间后变慢或崩溃

### 排查命令

```bash
# 查看当前 fd 使用量
ls /proc/$PID/fd/ | wc -l

# 查看具体打开了哪些 fd
ls -la /proc/$PID/fd/

# 查看打开的文件类型分布
ls -la /proc/$PID/fd/ | awk '{print $NF}' | sed 's/\[.*\]//' | sort | uniq -c

# 查看进程限制
cat /proc/$PID/limits | grep "open files"

# 系统级限制
ulimit -n
```

### 代码审查重点

- [ ] `open() / socket() / accept()` 有对应的 `close()` 吗？
- [ ] 异常路径 / goto 中是否遗漏了 close？
- [ ] 封装 RAII 类了吗？（例如 `unique_ptr` with custom deleter for fd）
- [ ] `dup()`/`dup2()` 后旧的 fd 是否关闭？
- [ ] 子进程继承的 fd 是否在 exec 时设置了 FD_CLOEXEC？

### 工具监控

```bash
# 实时监控 fd 数量
watch -n 1 'ls /proc/$PID/fd/ | wc -l'

# strace 跟踪 open/close
strace -p $PID -e trace=open,openat,close -o fd.log
```

---

## 2. 堆栈溢出 (Stack Overflow)

### 症状
- SIGSEGV 或 SIGABRT
- GDB backtrace 中有重复的帧（无限递归）
- RIP 指向栈地址（接近 RSP）

### 排查

```bash
# 查看当前栈大小
cat /proc/$PID/status | grep -i stack

# 查看栈限制
ulimit -s    # 单位 KB，通常 8192

# 设置栈大小
ulimit -s 16384  # 增大到 16MB
```

### 编译时检测

```bash
# GCC 报告每个函数的栈使用
-Wstack-usage=1024          # 警告栈使用超过 1KB 的函数
-fstack-usage               # 生成 .su 文件记录栈使用

# 栈保护
-fstack-protector-strong    # 检测栈溢出（插入 canary）
```

### 常见原因

1. **无限递归** — 递归缺少终止条件
2. **大局部变量** — 在栈上分配大数组 `char buf[65536]` → 改为 heap `vector<char>`
3. **深度递归** — 树遍历、JSON 解析递归过深 → 改迭代或增大栈大小
4. **中断/信号处理中栈拥挤** — 信号处理栈特别小（SIGSTKSZ, 通常 8KB）

---

## 3. 内存耗尽 (OOM)

### 症状
- 进程被 kernel OOM killer 杀死（dmesg 中有 oom_killer）
- malloc/mmap 返回 NULL
- std::bad_alloc 异常

### 排查

```bash
# 进程内存使用
cat /proc/$PID/status | grep -E "VmRSS|VmSize|VmPeak|VmSwap"

# 系统内存概览
free -m
cat /proc/meminfo

# 虚拟内存映射
cat /proc/$PID/maps

# 每个线程的栈内存
ls /proc/$PID/task/
cat /proc/$PID/task/*/status | grep -E "Name|VmStk"
```

### 内存泄漏 vs 内存碎片
- **泄漏** — VmRSS 持续增长，永不下降 → 用 `references/memory.md` 排查
- **碎片** — 总内存充足但大块分配失败 → 检查长时间运行的频繁 malloc/free 模式
- **VMA 过多** — `/proc/$PID/maps` 行数过多（>65535）→ mmap/munmap 频繁

---

## 4. 句柄泄漏（其他资源）

| 资源类型 | 检查方法 | 阈值 |
|---|---|---|
| 定时器 | `/proc/$PID/timers` | 持续增长 |
| 信号量 | `/proc/$PID/fd` 中 `anon_inode:[eventfd]` | 持续增长 |
| epoll fd | `/proc/$PID/fd` 检查 | 持续增长 |
| 线程 | 查看 `/proc/$PID/task/` 数量 | 持续增长 |
| 内存映射 | `/proc/$PID/maps` 行数 | >65535 |

---

## 5. 排查流程

1. **识别资源瓶颈**：确定问题是 fd、栈、还是内存
2. **量化当前状态**：
   - fd: `ls /proc/$PID/fd/ | wc -l`
   - 栈: `cat /proc/$PID/status | grep VmStk`
   - 内存: `cat /proc/$PID/status | grep VmRSS`
3. **持续监控**：观察资源使用是否随时间增长
4. **strace 定位**：跟踪资源的获取和释放操作
5. **代码审查**：检查对应资源的获取/释放路径，特别注意异常分支
6. **建议修复**：优先使用 RAII 封装所有资源
