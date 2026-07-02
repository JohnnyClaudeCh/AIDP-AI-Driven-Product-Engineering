# AIDP 框架

[![English](https://img.shields.io/badge/🌐_English-0077B5?style=for-the-badge&logo=github)](README.md) [![中文](https://img.shields.io/badge/🌐_中文-FF6F00?style=for-the-badge&logo=github)](README.zh-CN.md)

> **AI-Driven Product Engineering（人工智能驱动产品工程）** — 面向 Vibe Coding 的完整工程方法论。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**AIDP** 是一套结构化的 5 阶段框架，把 AI 编程工具（Cursor、Claude Code 等）从"野生代码生成器"变成训练有素的产品工程师。覆盖从想法到上线的全流程，有明确门禁、TDD 纪律、持久记忆。

```
需求工程 → 方案设计 → 分步实施 → 集成验证 → 部署交付
```

---

## ✨ 核心特性

- **🏗️ 5 阶段 Phase Gate** — 需求 → 设计 → 实施 → 验证 → 部署。不跳阶段，不走偏。
- **📋 规范驱动** — 写代码前先出 PRD 和架构文档。
- **🧪 TDD 默认** — 先写测试再实现。一次一步，每步可验证。
- **💾 Memory Bank（记忆库）** — AI 跨会话持久化项目知识。
- **🤖 多 Agent 支持** — 内置单 AI（串行）和多 Agent（并行）两种模式。
- **🔧 工具无关** — 支持 Cursor、Claude Code、Hermes Agent 等多种工具。

---

## 🚀 快速开始

### 1. 把框架文件复制到你的项目

```bash
# 用 Cursor 的话
cp framework/.cursorrules /path/to/your/project/

# 用 Claude Code 的话
cp framework/CLAUDE.md /path/to/your/project/
```

### 2. 开始和 AI 对话

在 Cursor 中打开项目，或在终端运行 `claude`。AI 会自动加载 AIDP 规则。

### 3. 告诉 AI 你的想法

AI 会引导你进入 Phase 0（需求工程），在你批准 PRD 和架构设计之前，**一行代码都不会写**。

**就这样。** 剩下的框架帮你搞定。

---

## 📂 项目结构

```
project-root/
├── .cursorrules 或 CLAUDE.md   ← AIDP 框架规则
├── docs/
│   ├── 01-PRD.md               ← 产品需求文档
│   ├── 02-ARCH.md              ← 架构设计
│   ├── 03-implementation-plan.md ← 分步实施计划（带验证方法）
│   └── 04-verification.md      ← 验证报告
├── memory-bank/
│   ├── progress.md             ← 进度跟踪（AI 自动维护）
│   └── architecture.md         ← 架构知识库（AI 自动维护）
├── tests/
├── src/
└── scripts/
```

---

## 🧠 工作原理

### 5 个阶段

| 阶段 | 做什么 | 交付物 | 门禁 |
|------|--------|--------|------|
| **0: 需求工程** | AI 提问，澄清范围 | `01-PRD.md` | 用户确认 |
| **1: 方案设计** | 架构、数据模型、API 契约 | `02-ARCH.md` + 实施计划 | 用户确认 |
| **2: 分步实施** | 一次一步：TDD → 实现 → 验证 | 可工作代码 + 测试 | 每步验证 |
| **3: 集成验证** | 全量测试、安全、边界检查 | `04-verification.md` | 用户确认 |
| **4: 部署交付** | 脚本、文档、上线 | 已部署的产品 | — |

### Memory Bank（记忆库）

`memory-bank/` 目录是 AI 的长期记忆。每次会话开始先读它，每完成一个 Step 就更新它。这实现了跨会话连续性——AI 永远不会忘记做到哪了。

### 多 Agent 模式

在 OpenClaw 等编排环境中，将规则文件顶部的 `AIDP_MODE` 改为 `multi`：

```
总控 Agent   → Phase 0 + 1 + 3 + 4（一个）
执行 Agent   → Phase 2 各 Step 并行（多个）
审查 Agent   → 代码审查（可选）
```

---

## 📖 文档一览

| 文件 | 语言 | 读者 |
|------|------|------|
| [`framework/.cursorrules`](framework/.cursorrules) | English | Cursor AI |
| [`framework/CLAUDE.md`](framework/CLAUDE.md) | English | Claude Code AI |
| [`framework/AIDP-产品开发指令（模板）.md`](framework/AIDP-产品开发指令（模板）.md) | 中文 | AI 工具 |
| [`docs/CONFIG_GUIDE.md`](docs/CONFIG_GUIDE.md) | English | 人类读者 |
| [`docs/AIDP框架配置说明.md`](docs/AIDP框架配置说明.md) | 中文 | 人类读者 |

---

## 🗺️ 规划

- [ ] 示例项目（Todo app、REST API、博客）
- [ ] CI/CD 工作流模板
- [ ] OpenClaw skill 包
- [ ] Memory Bank 可视化的 VS Code 扩展

---

## 🤝 贡献

欢迎 PR！想法、改进、Bug 报告——提 Issue 或提交 PR 即可。

---

## 📄 协议

MIT
