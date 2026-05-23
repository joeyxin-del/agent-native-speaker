# Agent Native Speaker

> **Learn how an Agent works — from the Agent itself.**

Agent Native Speaker 是一个通用的 Agent Skill。它让任何开源 Agent 能够**对自己的架构进行"自解释"**——当你想了解 Agent 是怎么构建的，你不再需要翻文档、看视频或者读源码，而是直接问它，它用你自己的语言带你读它自己的代码。

---

## 目录

1. [为什么需要这个 Skill](#1-为什么需要这个-skill)
2. [核心理念](#2-核心理念)
3. [关键概念定义](#3-关键概念定义)
4. [教学模型：两层架构](#4-教学模型两层架构)
5. [自解释协议](#5-自解释协议)
6. [触发规则](#6-触发规则)
7. [设计原则](#7-设计原则)
8. [边界与不做什么](#8-边界与不做什么)
9. [框架无关性说明](#9-框架无关性说明)
10. [项目结构](#10-项目结构)

---

## 1. 为什么需要这个 Skill

### 1.1 痛点

| # | 痛点 | 说明 |
|---|------|------|
| 1 | **Agent 不知道自己怎么造的** | Agent 靠训练语料推断架构，容易产生大模型幻觉。当被问到"你的记忆系统怎么设计的"时，Agent 很可能编一个合理的但错误的答案出来 |
| 2 | **Harness Engineering 没有系统教程** | 市面上多是 prompt 技巧和工具链使用的内容，几乎没有"如何构建一个 Agent 系统"的系统化教学 |
| 3 | **文档与代码脱节** | 架构文档发布即过时，API 变了但没人更新 doc |
| 4 | **学 Agent 没有参与感** | 视频或文章是单向的，你看完了也没法追问"那个 error handling 到底在哪个文件里？" |
| 5 | **Agent 缺乏"元认知"** | Agent 能写代码、能回答问题，但没有机制让它"认识自己"——反思自身的设计 |

### 1.2 Agent Native Learning（ANL）

这个 Skill 所倡导的学习方式称为 **Agent Native Learning**，缩写 **ANL**。

定义：

> 学习者通过**与 Agent 交互**，让 Agent 实时解析自身源代码，从而理解 Agent 系统如何构建的一种学习方式。

对比传统方式：

| 对比维度 | 传统方式（文档/视频） | Agent Native Speaker |
|----------|----------------------|---------------------|
| 信息源 | 人工写的二手资料 | 源码本身（第一手） |
| 更新及时性 | 等作者更新 | 源码更新即更新 |
| 可追问深度 | 固定的内容 | 可无限追问至任意细节 |
| 参与感 | 单向接收 | 交互式对话 |
| 覆盖框架数 | 一个文档覆盖一个框架 | 一个 Skill 覆盖所有开源 Agent |

---

## 2. 核心理念

### Native Speaker 的三层含义

这个名字不是随便起的，它带着三层递进的含义：

**第一层 — 字面**
Agent 是它自己架构的"母语者"。问它怎么造出来的，它说的就是它自己——不用翻译、不用中介、不用二手资料。

**第二层 — 学习隐喻**
学语言最好的方式是什么？跟 native speaker 聊天。学 Agent 最好的方式是什么？跟 Agent 本身聊——它现场给你讲它的代码是怎么写的。

**第三层 — 隐含的承诺**
Native speaker 不仅能说，而且说得对、说得好——语法、语调、习惯用法都是自然的。这个 Skill 承诺的就是：Agent 解释自己架构的时候，不是背稿子，不是靠训练数据猜的，是基于真正的代码来回答。

---

## 3. 关键概念定义

### 3.1 Agent Native Learning（ANL）

**定义：** 学习者通过与 Agent 交互，让 Agent 实时解析自身源代码，从而理解 Agent 系统如何构建的学习方式。

这是这个 Skill 的底层教育哲学。

### 3.2 Harness Engineering

**定义：** 构建 Agent 系统本身的工程学科——非"用 Agent 完成任务"，而是"如何设计 Agent 的内部机制"。

涵盖的领域包括：
- Agent Loop / Event Loop
- Tool Calling / Function Calling
- Tool Result Orchestration
- Session Management
- Memory / State Persistence
- Model Routing / Provider Abstraction
- Configuration System
- Error Handling / Retry / Fallback
- Message Protocol Design

**注意：** 这些是**通用的**——不管你用 Hermes、OpenCode、Claude Code 还是别的框架，Harness Engineering 的核心问题都是一样的。不同框架只是在实现层面给出了不同的答案。

### 3.3 Self-Explanation Protocol（自解释协议）

**定义：** Agent 在回答有关自身架构的问题时，所必须遵守的行为约束。

核心逻辑：

```
        用户提问
            │
            ▼
    ┌─── 是否涉及 Agent 架构？ ───┐
    │           │                  │
    │         是                  否
    │           │                  │
    │    ┌──────┴──────┐         正常回答
    │    │ 触发域识别  │
    │    └──────┬──────┘
    │           │
    │    ┌──────┴──────┐
    │    │ 搜索源码    │
    │    └──────┬──────┘
    │           │
    │    ┌──────┴──────┐
    │    │ 读取关键代码 │
    │    └──────┬──────┘
    │           │
    │    ┌──────┴──────┐
    │    │ 基于代码回答 │
    │    └──────┬──────┘
    │           │
    │    ┌──────┴──────┐
    │    │ 引用源码位置 │
    │    └─────────────┘
```

**纪律铁则：** 不搜索源码不回答。如果源码不可访问，必须明确告知。

### 3.4 Source-First Principle（源码优先原则）

**定义：** 代码是第一权威。答案中如果有代码和文档冲突的地方，以代码为准，并标注差异。任何架构结论必须附带代码位置（文件路径 + 行号范围）。

---

## 4. 教学模型：两层架构

Skill 分为两层教学粒度，由用户的问题自动决定触发哪一层：

### Layer 1 — 基础层（概念教学）

| 属性 | 说明 |
|------|------|
| **触发条件** | 用户询问 Agent 通用知识和基础概念，**未指定具体框架** |
| **知识来源** | Agent 训练语料中的通用领域知识（不需要读源码） |
| **输出风格** | 通俗易懂，善用类比和比喻，类似"给一个聪明的非技术人员讲解" |
| **目标受众** | 对 Agent 感兴趣但不了解内部机制的初学者 |
| **源码需求** | ❌ 不需要 |

**示例问答：**

> 用户：什么是 agent loop？
>
> Agent：想象一个餐厅的服务员——客人（用户）点菜（发消息），服务员送到厨房（LLM），厨房做好了（生成回复），服务员再端回给客人。然后继续等下一桌客人点菜。这个"接单 → 处理 → 返回 → 再接单"的循环，就是 agent loop。

> 用户：什么是 tool calling？
>
> Agent：Agent 自己不会做所有事，比如它算不了复杂的数学，也访问不了你的日历。但它可以"叫工具"——就像你让一个助理去查资料，助理自己不会背所有知识，但他会打电话问专家。这个"打电话"的动作就是 tool calling。

### Layer 2 — 架构层（代码深潜）

| 属性 | 说明 |
|------|------|
| **触发条件** | 用户询问**当前 Agent 的具体架构实现**（提到了具体框架名，如 Hermes、OpenCode 等，或上下文已明确当前 Agent） |
| **知识来源** | 源码搜索 + 读取 |
| **输出风格** | 严谨，引用具体文件和行号，解释设计权衡与决策背景 |
| **目标受众** | 想深入理解 Agent 实现原理的开发者 |
| **源码需求** | ✅ 必定需要搜索并读取源码 |

**示例问答：**

> 用户：Hermes 的 agent loop 是怎么实现的？
>
> Agent：入口在 `src/core/agent_loop.py` 第 17-89 行。它使用的是 while 循环 + 状态机模式——每次迭代检查当前状态（等待输入 / 处理中 / 等待工具结果 / 完成），不同状态走不同的逻辑分支。Loop 的退出条件有两个：收到终止信号或达到 max_turns 限制（第 82 行）。

**两类用户的区隔：**

```
初学者 "什么是 agent loop？"  → Layer 1  通用解释 + 类比
开发者 "Hermes 的 loop 在哪？" → Layer 2  指路 + 读代码
```

> **注意：** Layer 1 并不会回避技术准确性——它只是在解释方式上更通俗。Layer 1 中回答的内容，必须是正确的通用知识，不能为了"通俗"而失真。

---

## 5. 自解释协议

这是 Skill 最核心的行为约束。任何实现了这个 Skill 的 Agent 必须遵守以下流程：

### 5.1 协议流程图

```
Step 1 — 识别触发域
    用户提问后，判断是否属于 Agent 架构/设计类问题
    如果是 → 进入 Step 2
    如果不是 → 正常回答，不激活 Skill

Step 2 — 判定教学层级
    用户是否明确提及了当前框架的名称？
    是 → 进入 Layer 2（架构层）
    否 → 进入 Layer 1（基础层）

Step 3 — 定位源码（仅 Layer 2）
    搜索 Agent 源码目录，寻找候选文件
    策略：先找入口文件 → 再找被问领域对应的模块

Step 4 — 读取关键代码（仅 Layer 2）
    读取至少 2-3 个核心模块
    理解代码结构后再组织语言

Step 5 — 基于代码组织回答
    通用结构：[概念] → [对应代码位置] → [代码做了什么] → [为什么这么设计]
    Layer 1 不需要代码位置，但仍然需要"先理解再解释"

Step 6 — 透明边界声明（仅 Layer 2）
    如果找不到源码或代码不可读，必须明确告知：
    "无法访问当前 Agent 的源代码，以下回答基于通用知识"
    而不是假装读过了然后编造答案
```

### 5.2 纪律铁则

1. **Source-first** — 对于 Layer 2 的问题，不搜索源码不回答。禁止单纯依靠训练语料中的记忆来推断架构实现。

2. **Traceable** — 每个架构结论必须附带代码位置（文件路径 + 行号范围），让用户可以自己打开验证。

3. **Known-unknown boundary** — 代码覆盖不到的（比如某块设计意图没有在代码中表达），必须明确说明"这里源码没有表达设计意图，以下是我的推断"。

4. **No fake attribution** — 永远不要虚构代码位置。找不到就是找不到。

---

## 6. 触发规则

### 6.1 触发域

以下关键词会触发自解释协议（Layer 1 或 Layer 2 取决于是否指定框架名）：

| 领域 | 触发词 |
|------|--------|
| **Agent Loop** | agent loop, event loop, main loop, 主循环, 事件循环 |
| **Tool Calling** | tool calling, function calling, tool orchestration, 工具调用 |
| **Memory & State** | memory, session, state persistence, 记忆, 会话, 状态管理 |
| **Model Routing** | model routing, model selection, provider, 模型选择, 模型路由 |
| **Config System** | config, configuration, 配置, 配置加载 |
| **General Architecture** | architecture, design, how it works, system design, 架构, 设计 |
| **Error Handling** | error handling, retry, fallback, 错误处理, 重试 |
| **Entry Point** | entry point, main, startup, bootstrap, 入口, 启动 |
| **Tool Result** | tool result, tool output, tool_to_message, 工具结果 |
| **Harness Engineering** | harness, 构建 Agent, 造 Agent |

### 6.2 不触发域

以下情况不激活 Skill，保持正常回答：

| 场景 | 例子 |
|------|------|
| Prompt 使用技巧 | "怎么写一个好的 system prompt？" |
| 配置使用指南 | "怎么在 Hermes 里配置 OpenAI？" |
| 运维调优 | "怎么让 Agent 响应更快？" |
| 功能使用 | "帮我用这个文件做数据分析" |
| 代码编写任务 | "帮我写一个 Python 脚本" |

---

## 7. 设计原则

### 7.1 Source-First（源码优先）

代码是第一权威，不被任何文档、注释、README 取代。如果代码和文档冲突，以代码为准并标注差异。

### 7.2 Traceable（可追溯）

每个架构结论必须附带代码位置，让用户可以自己验证。

### 7.3 Depth over Breadth（一次只深挖一个点）

一次回答只深入一个问题域。不试图一口气讲完整个架构。用户有兴趣自然会追问下一个问题。

### 7.4 Known-Unknown Boundary（认知边界透明）

源码覆盖不到的地方，必须标记边界。不说"可能是这样"——而是"这段的代码中看不出设计意图"。

### 7.5 Framework-Agnostic（框架无关）

搜索逻辑是通用的：查找入口文件 → 查找核心目录 → 查找关键模块。不假定任何特定框架的目录结构。

---

## 8. 边界与不做什么

| 范围 | 做 | 不做 |
|------|----|------|
| 源码访问 | 搜索、读取、引用源码 | 修改源码、重构、debug |
| 教学深度 | 解释架构设计原理 | 教授 ML/AI 理论、模型训练 |
| 交互方式 | 用户提问 → 自动判定层级 → 讲解 | 自动生成完整教程文档 |
| 覆盖框架 | 任何开源 Agent 框架 | 闭源、无源码可访问的系统 |
| 输出形式 | 文字讲解 + 代码引用 | 视频、图表、代码生成 |
| 学习节奏 | 按需触发，用户主导节奏 | 强行推送学习内容 |

---

## 9. 框架无关性说明

### 9.1 当前状态

Agent Native Speaker 的设计目标是与框架无关的。但目前是一个验证阶段——先在 **Hermes Agent** 上跑通核心流程。

### 9.2 泛化策略

当 Skill 从 Hermes 迁移到其他框架时，只需要调整：
- 源码根目录的扫描策略（查找 common 入口模式：`src/`、`core/`、`main.py`、`index.ts` 等）
- 触发域关键词基本不变（因为 Harness Engineering 的核心概念是通用的）

不需要修改的部分：
- 自解释协议的核心流程
- 两层教学模型
- 触发判定逻辑
- 设计原则

---

## 10. 项目结构

```
agent-native-speaker /
├── README.md              # 这个文件 —— 整体设计文档
├── SKILL.md               # Skill 的定义文件（可被 skill manage 加载）
├── references /
│   ├── harness-engineering-glossary.md   # Harness Engineering 术语表（配套 Layer 1）
│   ├── trigger-domain-reference.md       # 触发域规则详解
│   └── hermes-agent-architecture-map.md  # Hermes 源码目录映射（配套 Layer 2 参考）
└── scripts /
    └── validate-source-access.sh        # 源码可访问性检测脚本（可选）
```

---

## License

This project is part of the Hermes Agent ecosystem. Design concept by Joey Xin.
