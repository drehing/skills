# Crash / Segfault 排查指南

适用于：SIGSEGV, SIGABRT, SIGBUS, core dump, 空指针解引用, 段错误, 非法内存访问

---

## 1. 收集崩溃信息

### 启用 Core Dump

```bash
ulimit -c unlimited                    # 设置 core 文件大小不限
echo "/tmp/core.%p.%e" > /proc/sys/kernel/core_pattern  # 设置 core 路径
```

### 查看崩溃现场

```bash
dmesg | tail -20                       # 内核日志，查看 segfault 地址和指令
cat /proc/sys/kernel/core_pattern      # 确认 core 文件位置
```

### 确认关键信息
- **信号** — SIGSEGV(11), SIGABRT(6), SIGBUS(7), SIGFPE(8)
- **崩溃地址** — dmesg 中的 `crash at IP` 或 `addr`
- **寄存器状态** — RIP (指令指针), RSP (栈指针)

---

## 2. GDB 分析 Core Dump

```bash
arm-linux-gnueabihf-gdb ./your_program /tmp/core.12345
```

### 必做检查

```gdb
bt                 # backtrace — 调用栈
bt full            # backtrace + 局部变量
frame <N>          # 切换到第 N 帧
info locals        # 当前帧的局部变量
info args          # 函数参数
list               # 查看崩溃点附近源码
```

### 崩溃时查看关键信息

```gdb
# 解引用可疑指针
print ptr
print *ptr

# 查看 this 指针
print this
print *this

# 查看函数参数
info args

# 查看线程
info threads
thread apply all bt
```

---

## 3. 常见 Crash 模式与检查要点

### 3.1 空指针解引用
- `bt` 中崩溃在 `mov [rax], rdx` 或类似指令
- 检查指针是否未初始化、被赋 nullptr
- 检查函数返回 nullptr 是否未被判断

### 3.2 野指针 / Use-After-Free
- 崩溃地址有规律（如 `0xdeadbeef`, `0xcdcdcdcd`）
- GDB 检查指针指向的对象是否已被释放
- 核心问题：对象生命周期管理
- 检查点：
  - `delete`/`free` 后指针是否被置 null？
  - 是否有共享所有权但一方提前释放？
  - 回调/信号中是否使用了已销毁对象的指针？

### 3.3 栈溢出
- `bt` 中看到重复的帧（递归）
- RIP 在栈上（地址接近 RSP）
- 检查：
  - 递归是否缺少终止条件
  - 大局部变量（数组、struct）是否分配在栈上 > 改为堆分配
  - `-fstack-usage` 编译选项可检测栈使用量

### 3.4 虚函数调用异常
- 崩溃在 `vtable` 相关地址
- 典型场景：
  - 构造函数/析构函数中调用虚函数
  - 对象已被销毁但 vtable 指针被覆盖
  - 从已释放的内存上调用虚函数
- GDB 检查 `print *this` 查看 vtable 指针是否有效

### 3.5 缓冲区溢出
- 崩溃在 `memcpy`/`memmove`/`sprintf`/`strcpy` 中
- 崩溃地址不规则，栈被破坏导致返回地址异常
- 检查：
  - 数组越界写
  - sprintf/snprintf 使用不当
  - 用户输入未做长度校验

---

## 4. 重现时启用 AddressSanitizer

如果崩溃难以复现或 core dump 信息不足，让用户重新编译加 ASan：

```bash
# GCC/Clang 编译选项
-fsanitize=address -fno-omit-frame-pointer -g -O1
```

ASan 会给出精确的：**非法操作类型、访问地址、分配/释放位置、线程上下文**。

---

## 5. 快速检查清单

当分析一个 crash 时，按顺序检查：

- [ ] 从 `bt` 获取完整调用栈
- [ ] 确认 crash 在哪个函数、哪一行
- [ ] 检查 `print ptr` / `print *ptr` — 指针是否有效
- [ ] 检查 `info locals` — 局部变量是否有异常值
- [ ] 检查 `print this` — this 指针是否有效
- [ ] 切换到上一层帧，查看调用者的状态
- [ ] 如果有多线程，`thread apply all bt` 看其他线程
- [ ] `git blame` 排查崩溃行最近变更
- [ ] 判断：空指针？野指针？栈溢出？vtable？越界？
