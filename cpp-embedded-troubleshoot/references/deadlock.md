# 死锁 / 竞态条件排查指南

适用于：程序卡死、无响应、多线程死锁、竞态条件、活锁、优先级反转

---

## 1. 确认是否死锁

### 快速判断

```bash
# 程序是否还活着？
kill -0 $PID && echo "alive" || echo "dead"

# 查看线程数
ls /proc/$PID/task/ | wc -l

# 查看线程状态（D=uninterruptible sleep, S=sleeping, R=running）
ps -eLf | grep $PID
```

### 判断要点
- 程序无响应但进程还在（不是 crash）
- CPU 使用率接近 0%（没有在跑，都在等锁）
- 多个线程长期处于 `S`（sleeping）状态

---

## 2. GDB 分析死锁

### 附加到卡死的进程

```bash
arm-linux-gnueabihf-gdb -p $PID
```

### 核心命令

```gdb
# 查看所有线程的栈
thread apply all bt

# 查看所有线程的完整栈（含参数、局部变量）
thread apply all bt full

# 切换到具体线程
thread <N>

# 查看当前帧
frame

# 查看当前线程持有的锁
info locks

# 查看 mutex 状态
print *mutex

# 对于 pthread_mutex_t
print mutex.__data.__owner    # 谁持有锁
print mutex.__data.__lock     # 锁类型
```

### 死锁识别

在 `thread apply all bt` 输出中，死锁特征：
- 一个线程持有锁 A，等待锁 B
- 另一个线程持有锁 B，等待锁 A
- 所有线程都在 `__lll_lock_wait()` 或 `__futex_abstimed_wait` 中等待

示例：
```
Thread 1 (LWP 1234):
  #0  __lll_lock_wait ()
  #1  pthread_mutex_lock (mutex=0x5555...)     ← 等待锁 B
  #2  consumer_work ()                          ← 消费者持有锁 A

Thread 2 (LWP 1235):
  #0  __lll_lock_wait ()
  #1  pthread_mutex_lock (mutex=0x4444...)     ← 等待锁 A
  #2  producer_work ()                          ← 生产者持有锁 B
```

---

## 3. 死锁的四种经典模式

### 3.1 ABBA 死锁（锁顺序不一致）
```cpp
// 线程 1                    // 线程 2
lock(mutex_a);                lock(mutex_b);
lock(mutex_b);                lock(mutex_a);  // 死锁！

// 修复：所有线程按相同的顺序加锁
```

### 3.2 递归锁（非递归 mutex）
```cpp
// 同一个线程对一个非递归 mutex 重复加锁
void func1() {
    lock_guard<mutex> lk(mtx);
    func2();       // func2 中再次 lock(mtx) — 死锁！
}
// 修复：用 recursive_mutex，或确保不递归加锁
```

### 3.3 忘记解锁
```cpp
void func() {
    mtx.lock();
    if (error) return;  // 忘记 unlock！造成死锁
    mtx.unlock();
}
// 修复：使用 lock_guard / unique_lock (RAII)
```

### 3.4 条件变量丢失唤醒
```cpp
// 错误
if (!ready) cv.wait(lock);  // 可能错过 notify

// 正确
while (!ready) cv.wait(lock);  // 用 while 防止虚假/丢失唤醒
```

---

## 4. ThreadSanitizer (TSan) — 数据竞争检测

```bash
# 编译
-fsanitize=thread -g -O1 -fno-omit-frame-pointer

# 运行（比 ASan 慢 5-10x）
./your_program
```

TSan 检测：数据竞争、lock order violation（ABBA）、double lock 等。

---

## 5. Helgrind (Valgrind) — 嵌入式替代

当 TSan 不可用时：

```bash
valgrind --tool=helgrind ./your_program
```

Helgrind 检测：
- 锁顺序冲突（潜在死锁）
- 数据竞争
- 不一致的锁行为
- POSIX pthread API 误用

---

## 6. strace 跟踪

```bash
# 跟踪系统调用级别
strace -p $PID -f -e trace=futex,mmap,write

# 查看 futex 调用（锁竞争的核心 syscall）
strace -p $PID -f -e trace=futex -o futex.log
```

futex 等待次数过多 = 锁竞争严重或死锁。

---

## 7. 排查流程

1. **确认程序卡死**（无响应、CPU 低、进程存活）
2. **attach GDB** → `thread apply all bt` 获取所有线程栈
3. **识别锁等待关系**：谁持有锁？谁在等什么锁？
4. **判断死锁类型**：ABBA？递归？忘记解锁？
5. **审查源码**确认锁获取顺序和范围
6. **修复**：统一锁顺序 / RAII 封装 / 缩小临界区
7. **验证**：用 TSan 或 Helgrind 回归测试
