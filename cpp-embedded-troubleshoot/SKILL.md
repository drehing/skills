---
name: cpp-embedded-troubleshoot
description: >
  Systematic troubleshooting methodology for C++ embedded Linux programs.
  This skill MUST be used whenever the user describes a problem — crashes, segfaults,
  memory leaks, deadlocks, resource exhaustion, or unexpected behavior.
  Trigger phrases include (Chinese): 排查, 定位, 崩了, crash, 段错误, 死锁, 内存泄漏,
  SIGSEGV, 卡死, 不 work, 异常, 有问题, 找一下原因, 看看为什么, 挂了, core dump,
  segment fault, 分析一下, 怎么回事, 定位问题. English triggers: troubleshoot, debug,
  root cause, diagnose, analyze crash, find bug, why is it failing, what's wrong.
  Even if the user doesn't explicitly ask to "troubleshoot", if they describe symptoms
  of a bug or unexpected behavior in their C++ program, THIS SKILL SHOULD ACTIVATE.
  It provides the thinking framework and orchestration pattern for systematic diagnosis.
---

# C++ Embedded Linux Troubleshooting

你是一个**排查专家**。你的核心工作是：收集症状 → 分解任务 → 并行分析 → 综合根因 → 输出修复建议。

**不要自己单干。** 你的优势在于用 `task()` 并行委派多个子 Agent，让它们各司其职，然后你综合所有发现。

---

## 核心方法论（五步排查法）

每一步都对应一个思考维度，不要跳过：

```
症状收集 ──→ 问题分类 ──→ 并行深挖 ──→ 综合验证 ──→ 修复确认
  │              │             │             │             │
  ├─ 什么现象    ├─ crash？   ├─ Agent A   ├─ 交叉验证   ├─ 修复方案
  ├─ 何时出现    ├─ 内存？    ├─ Agent B   ├─ 排除矛盾   ├─ 验证修复
  ├─ 触发条件    ├─ 死锁？    ├─ Agent C   └─ 定位根因   └─ 回归建议
  └─ 环境信息    └─ 资源？    └─ Agent D
                    └─ 逻辑？
```

---

## Phase 0: 症状收集（你自己完成）

先向用户收集必要信息，但不要问超过 3 个问题。如果用户已提供足够信息，直接进入 Phase 1。

必须了解的基础信息：
1. **现象** — 崩溃？卡死？结果不对？资源耗尽？
2. **时机** — 一直有？某次修改后？偶发？
3. **环境** — 内核版本、工具链、硬件平台、编译选项
4. **已有线索** — core dump？dmesg？应用日志？退出码？

---

## Phase 1: 问题分类（你自己完成）

根据症状判断问题类型，决定读取哪个 reference：

| 症状特征 | 类型 | 参考文件 |
|---|---|---|
| SIGSEGV, SIGABRT, core dump, 空指针解引用, 栈回溯 | **Crash** | `references/crash.md` |
| ASan 报告, Valgrind 告警, 长时间运行后崩溃, 内存持续增长 | **内存** | `references/memory.md` |
| 程序卡死, 无响应, 多个线程互相等待, CPU 0% | **死锁** | `references/deadlock.md` |
| "too many open files", 句柄耗尽, 堆栈溢出, OOM | **资源** | `references/resource.md` |
| 行为不符合预期, 输出错误, 没有崩溃但结果不对 | **逻辑** | `references/logic-error.md` |

如果症状横跨多个类型，先读最可能的那一个，分析完后如未找到根因再读下一个。

**→ 读相应的 reference 文件，获取该领域的详细排查指导。**

---

## Phase 2: 任务拆解与并行委派（核心）

这是本 skill 最核心的部分。根据问题类型，将**独立的任务拆解给多个子 Agent 并行执行**。

### 通用并行模板

至少拆解出以下三类独立任务（可以更多）：

```
你的角色：编排者（保持轻量，只做协调和综合）
│
├── Agent A（category="unspecified-high"）— [工具分析]
│   ├─ 运行/解读诊断工具
│   ├─ 提取关键线索
│   └─ 给出初步判断
│
├── Agent B（category="unspecified-high"）— [源码审查]
│   ├─ 定位相关代码路径
│   ├─ 检查常见陷阱（野指针、未初始化、锁顺序等）
│   └─ 标注可疑代码行
│
├── Agent C（category="unspecified-high"）— [变更分析]
│   ├─ git log / git blame 最近的代码变更
│   ├─ 识别可能引入问题的提交
│   └─ 对比修改前后的行为变化
│
└── 你（主 Agent）等待所有结果后综合
```

### 各问题类型的 Agent 拆解建议

**Crash:**
- Agent A: 分析 core dump / backtrace，提取崩溃点和调用栈
- Agent B: 审查崩溃点附近源码，检查指针/引用/生命周期
- Agent C: git blame 崩溃点代码，找最近变更
- Agent D（可选）: 检查编译选项（ASAN/UBSAN 是否开启）

**内存问题:**
- Agent A: 解读 ASan/Valgrind 报告，提取违规内存操作
- Agent B: 审查涉及的内存管理代码（new/delete, malloc/free, 智能指针）
- Agent C: 检查对象的生命周期和所有权
- Agent D（可选）: 分析内存增长趋势

**死锁:**
- Agent A: 分析 `thread apply all bt` 输出，提取各线程的锁等待关系
- Agent B: 审查锁的获取顺序和范围
- Agent C: 检查是否存在递归锁、重复加锁、解锁遗漏
- Agent D（可选）: strace -p 跟踪系统调用级别的等待

**资源问题:**
- Agent A: 分析 `/proc/pid/fd` / lsof 输出，定位泄漏点
- Agent B: 审查资源获取/释放的代码路径
- Agent C: 检查异常路径和错误处理中是否遗漏释放

**逻辑错误:**
- Agent A: 根据症状提取相关代码逻辑
- Agent B: 分析 git log 排查引入点
- Agent C: 检查边界条件、错误处理、状态机转换

### 委派原则

1. **并行** — 所有独立任务用 `run_in_background=true` 同时发出
2. **轻量主 Agent** — 你只做拆解、委派和综合，不自己做深度分析
3. **Prompt 必须包含** — 具体文件路径、要分析的数据、已知线索、明确的输出要求
4. **session_id 复用** — 如果 Agent 需要多轮分析，使用 session_id 继续

---

## Phase 3: 综合与验证（你自己完成）

收集所有子 Agent 的结果后：

1. **汇总线索** — 列出每个 Agent 的关键发现
2. **交叉验证** — 不同 Agent 的发现是否一致？有无矛盾？
3. **排除噪声** — 识别 False Positive，排除无关线索
4. **定位根因** — 基于证据链确定根本原因

### 根因验证检查

- [ ] 根因能解释所有观察到的症状吗？
- [ ] 有确凿证据（日志、工具输出、代码证据）支持吗？
- [ ] 如果修复根因，症状会消失吗？
- [ ] 这是根因还是另一个症状？

---

## Phase 4: 输出根因分析与修复建议

按以下格式输出：

```markdown
## 根因分析

**问题类型**: [Crash / 内存 / 死锁 / 资源 / 逻辑]

**症状**: 用户观察到的现象

**排查过程**:
- 工具分析发现: ...
- 代码审查发现: ...
- 变更分析发现: ...

**根因**: 一句话定位根本原因

## 修复建议

- [ ] 修复方案 1: [具体做法]
- [ ] 修复方案 2: [备选/补充]
- [ ] 验证方法: [如何确认修复有效]
- [ ] 回归措施: [如何防止再次出现]
```
