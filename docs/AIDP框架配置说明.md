# AIDP 框架配置说明

> **AIDP = AI-Driven Product Engineering（人工智能驱动产品工程）**
> 本框架定义了一套面向 Vibe Coding 场景的完整工程方法论，覆盖从需求构思 → 方案设计 → 分步实施 → 验证测试 → 部署交付的全流程。
> 核心思想：用流程约束 AI，让 AI 像资深工程师一样按部就班、不跑偏地交付产品。

本文档解释 AIDP 框架的设计理念、各配置文件的用途、以及在不同 AI 工具（Vibe Coding / OpenClaw / Hermes Agent）下的配置方式。

---

## 一、为什么叫 CLAUDE.md？（背景知识，非本框架文件名）

> ⚠️ 以下内容仅为**背景知识科普**。本框架内不叫 `CLAUDE.md`，实际文件是 **`AIDP-产品开发指令（模板）.md`**，使用时按工具重命名。

**CLAUDE.md** 是 Anthropic 公司（Claude 大模型的开发商）为 Claude Code 工具设计的命名约定。

**命名由来**：
- `CLAUDE` = Claude（Anthropic 的大语言模型名称）的全大写形式
- 全大写是沿用 `README.md`、`LICENSE.md`、`CONTRIBUTING.md` 等**标准根目录配置文件**的命名传统（表示这是一个"顶级重要"的文件）
- `.md` = Markdown 格式

**工作方式**（举例说明）：
当你在终端中运行 `claude`（Claude Code CLI），然后 `cd` 进入项目目录时，Claude Code 会自动扫描根目录下的 `CLAUDE.md` 文件，将其内容注入到系统提示词（System Prompt）中。这样 AI 在每次会话开始时就自动知道：

> 「这个项目的规则是什么？我应该怎么工作？」

**各种工具的等效配置文件（举例说明）**：

| AI 工具（举例） | 对应配置文件（举例） | 说明 |
|----------------|---------------------|------|
| Claude Code | `CLAUDE.md` | Anthropic 官方 CLI，启动时自动读取 |
| Cursor | `.cursorrules` | Cursor IDE 的 AI 行为规则文件 |
| GitHub Copilot | `.github/copilot-instructions.md` | Copilot 的指令文件 |
| Windsurf | `.windsurfrules` | Windsurf IDE 的规则文件 |

> **本框架提供两个文件**：`.cursorrules`（可直接用于 Cursor）和 `AIDP-产品开发指令（模板）.md`。模板文件放入项目根目录后，按你的 AI 工具重命名：
> - 用 **Claude Code** → 改名 `CLAUDE.md`（自动读取）
> - 用 **Cursor** → 直接合并到 `.cursorrules`
> - 用 **其他工具** → 参照上表改名

---

## 二、Vibe Coding vs Claw(OpenClaw) vs Hermes Agent 的区别

这三个属于**不同层面的概念**，配置方式完全不同。

### 2.1 Vibe Coding（氛围编程）

| 属性 | 说明 |
|------|------|
| **本质** | 一种编程方法论（Methodology），不是产品 |
| **提出者** | Andrej Karpathy（前 OpenAI / Tesla AI 负责人）于 2025 年 2 月 |
| **核心思想** | 用自然语言描述意图，AI 自主生成代码，人类负责验收和纠偏 |
| **工具** | Cursor IDE、Claude Code、Bolt.new、Lovable.dev 等 |
| **配置方式** | `CLAUDE.md`（Claude Code）或 `.cursorrules`（Cursor）|
| **适用场景** | 快速开发、原型验证、全栈应用 |

**对你来说**：Vibe Coding 就是你现在要做的——用 AI 写产品。AIDP 框架就是给你做 Vibe Coding 时用的「工程规范」。

### 2.2 Claw（OpenClaw / QClaw）

| 属性 | 说明 |
|------|------|
| **本质** | AI Agent 网关/管理平台（Agent Gateway Framework） |
| **开发者** | OpenClaw 开源社区（https://github.com/openclaw/openclaw） |
| **核心功能** | 管理多个 AI Agent、路由消息、编排任务、统一配置 |
| **配置文件** | `openclaw.json`（JSON 格式的网关配置） |
| **配置位置** | `~/.qclaw/openclaw.json` 或 `~/.openclaw/.openclaw/openclaw.json` |
| **适用场景** | 搭建 AI 中台、多 Agent 协作、消息路由、企业 AI 基础设施 |

**对你来说**：Claw 是你运行 AI Agent 的"底座"或"后台"。它不是用来写代码的 IDE，而是管理 Agent 的网关。AIDP 框架的这个配置说明文件，就是放在 Claw 环境中的 `docs/` 目录下供查阅的。

**和 Vibe Coding 的关系**：你可以在 Claw 上编排 Agent 来做 Vibe Coding。Claw 是基础设施层，AIDP 是流程规范层，两者不同层面、互补使用。

### 2.3 Hermes Agent

| 属性 | 说明 |
|------|------|
| **本质** | 开源 AI 编程 Agent 框架（Open-Source Coding Agent Framework） |
| **来源** | Hermes Agent 社区项目 |
| **核心功能** | 终端自主编程 Agent，类似开源的 Claude Code |
| **配置方式** | 通常通过 CLI 参数或 `hermes.config.json`（JSON 配置文件）|
| **适用场景** | 自主编程、CI/CD 集成、批量代码操作 |

**对你来说**：Hermes Agent 是 Vibe Coding 的一种"执行引擎"——它负责在终端里运行、读代码、改代码、跑测试。它和 Claude Code 是同类竞品。如果使用 Hermes Agent，你应该：
- 把 `AIDP-产品开发指令（模板）.md` 的内容放到 Hermes 兼容的项目指令中
- 有些 Hermes 版本不支持标准格式，需要把对应内容转为 `hermes.config.json` 配置

### 2.4 三者关系总结

```
┌─────────────────────────────────────────────────────┐
│              产品/需求层 (What)                       │
│              AIDP 框架 (本文件)                       │
│         [Vibe Coding 方法论的应用规范]                 │
├─────────────────────────────────────────────────────┤
│              执行层 (How)                            │
│  ┌──────────────┐  ┌────────────────┐               │
│  │  Cursor IDE  │  │  Claude Code   │               │
│  │  Claude Code │  │  Hermes Agent  │               │
│  │  Bolt.new 等 │  │  (终端 CLI)     │              │
│  └─────┬────────┘  └───────┬────────┘               │
│        │                    │                         │
│  ┌─────┴────────────────────┴────────┐                │
│  │     OpenClaw（可选底座）           │               │
│  │  编排 Agent、管理会话、路由消息    │               │
│  └──────────────────────────────────┘                │
├─────────────────────────────────────────────────────┤
│              模型层 (Model)                          │
│         Claude / GPT / DeepSeek 等 LLM               │
└─────────────────────────────────────────────────────┘
```

---

## 三、不同工具下的配置方式

### 3.1 使用 Cursor（推荐）

1. 把 `.cursorrules` 放到项目根目录（可直接用，无需改名）
2. Cursor 会自动读取，无需额外配置
3. 如果配合 Claude Code 使用，把 `AIDP-产品开发指令（模板）.md` 复制一份到项目根目录并改名为 `CLAUDE.md`

### 3.2 使用 Claude Code

1. 把 `AIDP-产品开发指令（模板）.md` 复制到项目根目录，改名为 `CLAUDE.md`
2. 在终端进入项目目录，运行 `claude`
3. Claude Code 启动时自动读取 `CLAUDE.md`（这就是为什么它必须叫这个名字）

### 3.3 使用 Hermes Agent

1. Hermes Agent 通常读取自定义配置文件
2. 参考对应 Hermes 版本的文档，将 `AIDP-产品开发指令（模板）.md` 的核心规则映射过去
3. 典型配置路径：`~/.config/hermes/hermes.config.json` 或项目根目录的 `hermes.md`

### 3.4 作为 OpenClaw Agent 的技能

如果你想在 OpenClaw 中把这个框架当作 Agent 技能使用：

1. 在 OpenClaw 的 `openclaw.json` 中将本项目目录添加到 Skills 加载路径
2. 在 Agent 配置中启用该 Skill
3. Agent 在执行任务时会自动读取 AIDP 框架规则

```json
// openclaw.json 示例片段
{
  "skills": {
    "load": {
      "extraDirs": [
        "D:\\Document\\AI执行总结文件\\AIDP-AI产品开发全流程工程框架"
      ]
    },
    "entries": {
      "aidp-framework": {
        "enabled": true
      }
    }
  }
}
```

---

## 四、如何自定义本框架

AIDP 框架是可定制的。以下是你可能想要调整的部分：

### 4.1 调整阶段流程

如果项目不需要部署（比如只是一个库），可以跳过 Phase 4。
如果项目非常小，可以把 Phase 0 + Phase 1 合并为一个阶段。

**修改方式**：在 `.cursorrules` 和 `AIDP-产品开发指令（模板）.md` 中注释掉或删除不需要的阶段规则。

### 4.2 调整技术栈

在 Phase 1（方案设计）中，`docs/02-ARCH.md` 里的"技术选型"部分按需修改即可。
框架本身不绑定任何技术栈。

### 4.3 调整 Memory Bank 文件格式

`memory-bank/` 里的文件格式可以根据项目需要扩展。例如：
- 大数据项目可以加 `memory-bank/data-dictionary.md`（数据字典）
- 前端项目可以加 `memory-bank/ui-components.md`（UI 组件清单）

### 4.4 团队协作扩展

如果多人团队使用本框架，建议：
- 把 `AIDP-产品开发指令（模板）.md`（实际项目里已重名为 `CLAUDE.md` 或 `.cursorrules`）纳入 Git 版本管理
- 每次修改框架规则需团队讨论确认
- 在 `docs/` 下加 `docs/team-conventions.md` 记录团队专属约定

---

## 五、术语对照表

### 核心方法论术语

| 术语 | 英文全称/来源 | 通俗解释 |
|------|--------------|---------|
| Vibe Coding | 氛围编程（Andrej Karpathy 提出） | 你口头描述需求，AI 写代码，你跑一下测试，不行再改，不要手动调细节 |
| SDD | Spec-Driven Development（规范驱动开发） | 先写规范文档，再让 AI 按规范写代码 |
| TDD | Test-Driven Development（测试驱动开发） | 先写测试，再写能让测试通过的代码 |
| Phase Gate | 阶段门禁 | 每个阶段有明确的检查点，不达标不准往下走 |
| Process over Prompt | 流程大于提示词（Superpowers 核心理念） | 好的流程比好的提示词更能保证结果质量 |
| Memory Bank | 记忆库 | AI 的"归档笔记本"，每次启动先读它 |

### 文件格式术语

| 术语 | 含义 | 说明 |
|------|------|------|
| PRD | Product Requirements Document | 产品需求文档，告诉 AI "做什么" |
| ARCH | Architecture Document | 架构设计文档，告诉 AI "怎么做" |
| API Contract | API 契约 | 前后端之间约定的接口协议 |
| User Story | 用户故事 | 从用户角度描述需求的格式："作为XX，我想要XX，以便XX" |
| MVP | Minimum Viable Product | 最小可行产品，第一个上线的版本 |

### AI 工具术语

| 术语 | 含义 | 说明 |
|------|------|------|
| Agent（AI 智能体） | 能够自主决策和执行任务的 AI 程序 | 不是简单问答，而是主动做事 |
| MCP | Model Context Protocol | AI 模型与外部工具交互的标准协议 |
| System Prompt（系统提示词） | 预设在 AI 对话最上层的指令 | 决定 AI 的行为模式，CLAUDE.md 的内容会注入到这里 |
| Context Window（上下文窗口） | AI 一次能记住的信息量 | 超出后会遗忘前面的内容 |
| CI/CD | Continuous Integration / Continuous Deployment | 持续集成 / 持续部署，自动化的代码构建和发布流程 |
| LLM | Large Language Model（大语言模型） | 大规模训练的 AI 语言模型，如 Claude、GPT、DeepSeek |

---

## 六、多 Agent 模式

当运行在 OpenClaw 等多 Agent 编排环境中时，AIDP 框架支持切换到多 Agent 模式，实现 Orchestrator + Workers 并行分工。

### 6.1 自动判断逻辑

在 `.cursorrules` 和 `AIDP-产品开发指令（模板）.md` 顶部有工作模式配置：

```
AIDP_MODE = single   # 单 Agent 串行（默认）
# AIDP_MODE = multi  # 多 Agent 并行
```

- **自动判断**：如果运行环境只有一个 AI 会话（普通 Cursor / Claude Code），保持 `single`
- **手动切换**：在 OpenClaw 编排中启用多 Agent 时，改为 `multi`
- 两种模式使用同一套 `.cursorrules` / `CLAUDE.md`，只需修改顶部一行

### 6.2 两种模式的差异对比

| 维度 | 单 Agent 模式 | 多 Agent 模式 |
|------|-------------|-------------|
| AI 数量 | 1 个 | 3+ 个（总控 + 执行 + 可选审查）|
| 执行方式 | 串行，一步接一步 | Phase 2 可并行多个 Step |
| 分工 | 同一 AI 干所有事 | 总控管需求架构，执行只写代码 |
| 上下文 | 靠 /clear 保持上下文新鲜 | 共享 memory-bank，互不干扰 |
| 适用场景 | 个人项目、小产品 | 大项目、组队开发、OpenClaw 编排 |

### 6.3 角色说明

- **Orchestrator（总控 Agent）**：负责 Phase 0 需求工程 + Phase 1 方案设计 + 任务拆解 + Phase 3 集成验证 + Phase 4 部署
- **Worker（执行 Agent）**：负责 Phase 2 的单个 Step（写测试 → 实现 → 验证），可并行 N 个
- **Reviewer（审查 Agent，可选）**：审查代码质量、测试覆盖率、安全漏洞

> 📌 详细角色职责和执行流程见 `.cursorrules` / `AIDP-产品开发指令（模板）.md` 中的「多 Agent 模式」章节。

---

## 七、常见问题

### Q: 这个框架和直接用 Cursor 有什么区别？

直接用 Cursor 没有流程约束——你让它写登录，它直接就开始写了。AIDP 框架强制 AI **先做需求分析、先出方案、先写测试**，从根本上避免"写完了才发现方向错了"的问题。

### Q: 每步都清上下文不会很浪费 Token 吗？

短看是"浪费"，长看是**最省钱**的方式。不清上下文的话，AI 在会话后半段会因为 Context Window（上下文窗口）塞满垃圾信息而产生幻觉（Hallucination）、偏离方向、反复犯错，那才是真的浪费 Token（费用浪费）和时间。

### Q: 这个框架适用于多大团队？

单人独立开发效果最好。3 人以内的小团队也适用，只需把 AIDP 指令文件（部署到项目里时按工具命名，如 `CLAUDE.md` 或 `.cursorrules`）加入 Git 仓库即可。大团队（5 人+）建议使用更重的管理工具配合。

### Q: 必须严格遵循 5 个阶段吗？

这取决于项目复杂度：
- **一个简单的 CLI 工具** → Phase 0 + 2 + 3 就够了（不需要完整的架构设计和部署）
- **一个前后端 Web 应用** → 建议全部 5 个阶段
- **已有老项目加功能** → 直接从 Phase 1（方案设计）开始

**灵活变通是允许的，但底线是**：始终先问清楚再动手，始终先写测试。



---

> 文档版本：v1.0
