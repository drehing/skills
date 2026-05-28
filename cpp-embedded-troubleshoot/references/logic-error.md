# 逻辑错误排查指南

适用于：功能行为不符合预期、输出结果错误、没有崩溃但逻辑不对、状态机异常

---

## 1. 确认问题

先缩小范围。问自己（和用户）：

- **什么应该发生？** — 预期行为是什么
- **实际发生了什么？** — 差异在哪里
- **这是回归吗？** — 以前正常吗？最后一次正常是什么时候？
- **可复现吗？** — 每次都有还是偶发？触发条件是什么？

---

## 2. 代码审查策略

### 2.1 从症状追溯

不要从头读代码，而是从**症状点向上追溯**：

```
症状（错误的输出/行为）
  └─ 这个值从哪里来？
        ├─ 来自函数返回值？→ 去看那个函数的逻辑
        ├─ 来自全局/静态变量？→ 谁修改了它？
        ├─ 来自硬件寄存器？→ 读取是否正确？
        └─ 来自消息/事件？→ 发送方和接收方逻辑一致吗？
```

### 2.2 边界条件检查

大部分逻辑错误发生在边界：

- [ ] 数组索引是否可能越界（特别是 -1 / size）
- [ ] 循环条件是否多一次/少一次（off-by-one）
- [ ] 整数溢出/下溢（unsigned wraparound）
- [ ] 除零（特别当分母来自外部输入）
- [ ] 字符串处理中的 null 终止符
- [ ] 枚举值未覆盖所有 case（switch 缺少 default）
- [ ] 类型转换导致精度丢失（int→float, 64→32bit）
- [ ] 位操作掩码是否正确

### 2.3 状态机检查

如果涉及状态机：

- [ ] 所有状态都有对应的处理吗？
- [ ] 非法状态转换有防护吗？
- [ ] 超时/错误是否正确重置状态？
- [ ] 并发状态下状态是否受保护？

---

## 3. 加入日志

### 3.1 战略打点

不是所有地方都加日志，而是**在决策点加**：

```cpp
// 在关键判断处打印输入和输出
LOG_DEBUG("check_access: user=%s, perm=%d => %s",
          user.c_str(), perm, allowed ? "ALLOW" : "DENY");
```

### 3.2 关键数据变化时

```cpp
// 全局/关键变量变化时
LOG_INFO("state transition: %s -> %s (reason: %s)",
         state_name(old_state), state_name(new_state), reason);
```

### 3.3 异常路径

```cpp
if (unlikely_error) {
    LOG_ERROR("unexpected condition: fd=%d, errno=%d", fd, errno);
}
```

---

## 4. Git Bisect — 定位引入点

当问题是**回归**（以前正常，现在不正常）时：

```bash
# 自动二分查找（已知好和坏的 commit）
git bisect start
git bisect bad HEAD
git bisect good <last-known-good-commit>

# 在 bisect 过程中编译并测试
# 如果测试通过: git bisect good
# 如果测试失败: git bisect bad
# git 会自动切到下一个待验证的 commit

# 结束后
git bisect reset
```

### 手动加速
如果编译慢，可以用 `git log --oneline -50` 列出最近提交，人工判断可能相关的变更，优先审查。

---

## 5. 常见逻辑错误模式

### 5.1 Off-by-One
```cpp
// 错误
for (int i = 0; i <= count; i++) arr[i] = ... // 多一次

// 正确
for (int i = 0; i < count; i++) arr[i] = ...
```

### 5.2 短路求值误用
```cpp
// 错误：用了 || 但应该是 &&
if (ptr == nullptr || ptr->value == expected)  // ptr 为 null 时不会执行后面

// 正确
if (ptr != nullptr && ptr->value == expected)
```

### 5.3 赋值 vs 比较
```cpp
// 错误
if (x = 5) ...  // 赋值而非比较

// 正确（或在编译器中用 -Wparentheses 检测）
if (x == 5) ...
```

### 5.4 符号错误（数学/逻辑）
```cpp
// 检查方向是否正确
if (distance > threshold)  // > 还是 <？ >= 还是 <=？
```

### 5.5 位运算优先级
```cpp
// 错误
if (flags & MASK == 0)    // == 优先级高于 &

// 正确
if ((flags & MASK) == 0)
```

### 5.6 短整型溢出
```cpp
uint16_t x = 65535;
x += 1;  // 变成 0，不会报错
// 对于嵌入式，小整数类型溢出非常常见
```

---

## 6. 断言与防御性编程

### 添加断言暴露问题

```cpp
#include <cassert>

void process(struct data* d) {
    assert(d != nullptr);
    assert(d->size > 0 && d->size < MAX_SIZE);
    // ... 业务逻辑
}
```

### 编译时检查

```cpp
static_assert(sizeof(PacketHeader) == 64, "Header size mismatch");
static_assert(MAX_CONNECTIONS <= FD_LIMIT, "Connection limit exceeds fd limit");
```

---

## 7. 排查流程

1. **明确预期 vs 实际** — 差异就是突破口
2. **追溯数据流** — 错误的值/状态从哪里来
3. **检查边界** — off-by-one, 溢出, 类型转换
4. **如果是回归** → `git bisect` 定位引入 commit
5. **加入战略日志** — 在决策点打印输入/输出
6. **写最小复现** — 一个简单的测试函数验证假设
7. **修复并添加回归测试**
