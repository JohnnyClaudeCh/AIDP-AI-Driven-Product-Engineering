# AIDP Framework

[![English](https://img.shields.io/badge/🌐_English-0077B5?style=for-the-badge&logo=github)](README.md) [![中文](https://img.shields.io/badge/🌐_中文-FF6F00?style=for-the-badge&logo=github)](README.zh-CN.md)

> **AI-Driven Product Engineering** — A complete engineering methodology for Vibe Coding.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**AIDP** is a structured 5-phase framework that turns AI coding tools (Cursor, Claude Code, etc.) from "wild code generators" into disciplined product engineers. It covers the full pipeline from idea to deployment, with clear gates, TDD discipline, and persistent memory.

```
Requirements → Design → Incremental Delivery → Verification → Deployment
```

---

## ✨ Key Features

- **🏗️ 5-Phase Phase Gate** — Requirements → Design → Delivery → Verification → Deploy. Never skip, never drift.
- **📋 Spec-Driven** — Every feature starts with a PRD and architecture doc before a single line of code.
- **🧪 TDD by Default** — Tests before implementation. One step at a time. Each step verifiable.
- **💾 Memory Bank** — AI maintains persistent project knowledge across sessions via `memory-bank/`.
- **🤖 Multi-Agent Ready** — Built-in support for single AI (serial) and multi-Agent (parallel) orchestration.
- **🔧 Tool Agnostic** — Works with Cursor (`.cursorrules`), Claude Code (`CLAUDE.md`), Hermes Agent, and more.

---

## 🚀 Quick Start

### 1. Copy the framework into your project

```bash
# For Cursor
cp framework/.cursorrules /path/to/your/project/

# For Claude Code
cp framework/CLAUDE.md /path/to/your/project/
```

### 2. Start working with your AI

Open your project in Cursor or run `claude` in the terminal. The AI will automatically load the AIDP rules.

### 3. Tell the AI your idea

The AI will guide you through Phase 0 (Requirements) and won't write a single line of code until you've approved the PRD and architecture.

**That's it.** The framework handles the rest.

---

## 📂 Project Structure

```
project-root/
├── .cursorrules or CLAUDE.md     ← AIDP framework rules
├── docs/
│   ├── 01-PRD.md                 ← Product Requirements Document
│   ├── 02-ARCH.md                ← Architecture Design
│   ├── 03-implementation-plan.md ← Step-by-step plan (with verification)
│   └── 04-verification.md        ← Verification Report
├── memory-bank/
│   ├── progress.md               ← Step tracking (auto-maintained)
│   └── architecture.md           ← Architecture knowledge (auto-maintained)
├── tests/
├── src/
└── scripts/
```

---

## 🧠 How It Works

### The 5 Phases

| Phase | What Happens | Deliverable | Gate |
|-------|-------------|-------------|------|
| **0: Requirements** | AI asks questions, clarifies scope | `01-PRD.md` | User approval |
| **1: Design** | Architecture, data model, API contracts | `02-ARCH.md` + Implementation Plan | User approval |
| **2: Delivery** | One Step at a time: TDD → Implement → Verify | Working code + Tests | Each Step verified |
| **3: Verification** | Full test suite, security, edge cases | `04-verification.md` | User approval |
| **4: Deploy** | Scripts, guide, go-live | Deployed product | — |

### Memory Bank

The `memory-bank/` directory is the AI's long-term memory. Every session starts by reading it, and every completed step updates it. This enables cross-session continuity — the AI never forgets where it left off.

### Multi-Agent Mode

Set `AIDP_MODE = multi` at the top of the rules file when using OpenClaw or similar orchestration:

```
Orchestrator Agent → Phase 0 + 1 + 3 + 4 (one)
  Worker Agents   → Phase 2 Steps in parallel (many)
  Reviewer Agent  → Code review (optional)
```

---

## 📖 Documentation

| File | Language | Audience |
|------|----------|----------|
| [`framework/.cursorrules`](framework/.cursorrules) | English | Cursor AI |
| [`framework/CLAUDE.md`](framework/CLAUDE.md) | English | Claude Code AI |
| [`framework/AIDP-产品开发指令（模板）.md`](framework/AIDP-产品开发指令（模板）.md) | 中文 | AI tools (Chinese) |
| [`docs/CONFIG_GUIDE.md`](docs/CONFIG_GUIDE.md) | English | Human readers |
| [`docs/AIDP框架配置说明.md`](docs/AIDP框架配置说明.md) | 中文 | 人类读者 |

---

## 🗺️ Roadmap

- [ ] Example projects (Todo app, REST API, Blog)
- [ ] CI/CD workflow templates
- [ ] OpenClaw skill package
- [ ] VS Code extension for Memory Bank visualization

---

## 🤝 Contributing

PRs welcome! Ideas, improvements, and bug reports — open an issue or submit a pull request.

---

## 📄 License

MIT
