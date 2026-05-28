# 内存问题排查指南

适用于：内存泄漏、缓冲区溢出、use-after-free、double free、野指针、未初始化内存

---

## 1. AddressSanitizer (ASan) — 首选工具

### 编译选项

```bash
# GCC/Clang
-fsanitize=address -fno-omit-frame-pointer -g -O1

# 可选增强
-fsanitize-recover=address   # 遇到错误不退出继续检测
ASAN_OPTIONS=halt_on_error=0 # 运行时控制
```

### 解读 ASan 输出

ASan 报告结构：

```
==PID==ERROR: AddressSanitizer: <错误类型> on address <地址> at pc <指令> bp <基址>
  <操作类型> of size <字节数> at <地址>
  #0 <调用栈 0>
  #1 <调用栈 1>
  ...
  <内存分配/释放点>           ← 最关键！告诉你这块内存是谁分配的/谁释放的
  #0 <分配或释放的调用栈>
  #1 ...
```

### 常见 ASan 错误

| 错误类型 | 含义 | 常见原因 |
|---|---|---|
| `heap-buffer-overflow` | 堆缓冲区溢出 | 数组越界、string 操作越界 |
| `stack-buffer-overflow` | 栈缓冲区溢出 | 局部数组越界 |
| `global-buffer-overflow` | 全局变量越界 | 全局数组越界 |
| `use-after-free` | 释放后使用 | 悬空指针、生命周期问题 |
| `double-free` | 重复释放 | delete/free 多次 |
| `heap-use-after-free` | 堆释放后使用 | 最频发的 ASan 错误 |
| `memcpy-param-overlap` | 内存重叠 | memcpy 参数重叠 |

### ASan 使用建议
- 运行时可以设 `ASAN_OPTIONS=detect_leaks=1` 检测内存泄漏
- 如果程序很大，ASan 会使运行慢 2-3 倍，但定位精度极高
- 对于偶发问题，可以在 CI 中常开 ASan

---

## 2. Valgrind — 当 ASan 不可用时

嵌入式环境可能无法使用 ASan（编译器不支持），这时用 Valgrind：

```bash
valgrind --tool=memcheck --leak-check=full --show-leak-kinds=all ./your_program
```

### 关键选项

| 选项 | 用途 |
|---|---|
| `--leak-check=full` | 显示泄漏详情 |
| `--show-leak-kinds=all` | 显示所有泄漏类型 |
| `--track-origins=yes` | 追踪未初始化值的来源 |
| `--vgdb=yes` | 支持 GDB 附加调试 |
| `--num-callers=40` | 调用栈深度 |

### Valgrind 在嵌入式设备上的替代

如果目标设备跑不了 Valgrind：
1. 在交叉编译时用 ASan（如果工具链支持）
2. 在开发机上用相同架构的 QEMU 用户态模拟运行 Valgrind
3. 静态分析（cppcheck, clang-tidy）

---

## 3. 内存泄漏排查

### 无工具时的手动方法

```bash
# 观察内存增长
watch -n 1 'cat /proc/$PID/status | grep VmRSS'

# 查看进程 maps
cat /proc/$PID/maps
```

### 代码审查重点

- [ ] `new` 是否都有对应的 `delete`？
- [ ] `malloc`/`calloc` 是否都有对应的 `free`？
- [ ] `fopen`/`open` 是否都有对应的 `fclose`/`close`？
- [ ] 异常路径/错误处理中是否遗漏了资源释放？
- [ ] RAII 是否应用得当？unique_ptr / shared_ptr / vector 等是否应被使用而非裸指针？
- [ ] 容器中的指针在 clear 之前是否需要手动 delete？
- [ ] 循环中是否有持续分配但不释放？

### LeakSanitizer (LSan)

ASan 自带 LSan，退出时报告泄漏：

```bash
ASAN_OPTIONS=detect_leaks=1 ./your_program
```

---

## 4. 常见内存错误模式

### 4.1 缓冲区溢出（越界）
```cpp
// 典型错误
char buf[16];
sprintf(buf, "very long string that exceeds buffer"); // 越界

// 正确做法
char buf[16];
snprintf(buf, sizeof(buf), "very long string that exceeds buffer");
```

### 4.2 Use-After-Free
```cpp
// 典型错误
auto* p = new Object();
delete p;
p->doSomething();  // 使用已释放的内存

// 检查点：delete 后是否置 nullptr
```

### 4.3 返回局部变量引用
```cpp
// 典型错误
int& getValue() {
    int x = 42;
    return x;  // 返回栈变量引用
}
```

### 4.4 未初始化内存
```cpp
// 典型错误
struct Data { int x; int y; };
Data d;
printf("%d", d.x);  // 未初始化

// 检查点：所有成员是否在构造函数中初始化
```

---

## 5. 排查流程

当怀疑是内存问题时：

1. **确认工具链支持 ASan** → 开启编译重现
2. 如果 ASan 不可用 → 尝试 Valgrind（或目标上用 QEMU）
3. 如果都不能用 → 代码审查 + `/proc/$PID/status` 观察
4. 根据报告定位到具体代码行
5. 分析该内存操作的**生命周期**：谁分配？谁释放？哪里访问？
6. 用 `git blame` 排查最近修改
