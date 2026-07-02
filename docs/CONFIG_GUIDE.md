# AIDP Framework — Configuration Guide

> **AIDP = AI-Driven Product Engineering**
> A complete engineering methodology for Vibe Coding, covering the full pipeline: Requirements → Design → Incremental Delivery → Verification → Deployment.
> Core idea: Use process to constrain AI, making it deliver products methodically like a senior engineer — no detours, no missed steps.

---

## 1. Why "CLAUDE.md"?

**CLAUDE.md** is the naming convention established by Anthropic for the Claude Code tool.

**Origin**:
- `CLAUDE` = SHOUTING CASE of Claude (Anthropic's LLM), following the tradition of `README.md`, `LICENSE.md`, `CONTRIBUTING.md`
- `.md` = Markdown format

**How it works**:
When you run `claude` (Claude Code CLI) in your terminal and `cd` into a project directory, Claude Code automatically scans for `CLAUDE.md` in the root and injects its content into the system prompt. This means the AI knows at session start:

> "What are this project's rules? How should I work?"

**Equivalent files across tools**:

| AI Tool | Config File | Notes |
|---------|------------|-------|
| Claude Code | `CLAUDE.md` | Auto-loaded on startup |
| Cursor | `.cursorrules` | AI behavior rules for Cursor IDE |
| GitHub Copilot | `.github/copilot-instructions.md` | Copilot instruction file |
| Windsurf | `.windsurfrules` | Windsurf IDE rules file |

> **This framework provides both `.cursorrules` and `CLAUDE.md`**. They share the same content. Use `.cursorrules` for Cursor and `CLAUDE.md` for Claude Code. For other tools, refer to the table above and rename accordingly.

---

## 2. Vibe Coding vs Claw(OpenClaw) vs Hermes Agent

These three concepts operate at **different layers**. Understanding the distinction helps you configure correctly.

### 2.1 Vibe Coding

| Attribute | Description |
|-----------|-------------|
| **Nature** | A programming methodology, not a product |
| **Origin** | Coined by Andrej Karpathy (ex-OpenAI / ex-Tesla AI) in Feb 2025 |
| **Core idea** | Describe intent in natural language, AI generates code, human validates and corrects |
| **Tools** | Cursor IDE, Claude Code, Bolt.new, Lovable.dev, etc. |
| **Config files** | `CLAUDE.md` (Claude Code) or `.cursorrules` (Cursor) |
| **Use case** | Rapid development, prototyping, full-stack apps |

**For you**: Vibe Coding is what you're doing — using AI to build products. AIDP is the engineering discipline you apply to make it work well.

### 2.2 Claw (OpenClaw / QClaw)

| Attribute | Description |
|-----------|-------------|
| **Nature** | AI Agent gateway / management platform |
| **Developer** | OpenClaw community (https://github.com/openclaw/openclaw) |
| **Core function** | Manage multiple AI agents, route messages, orchestrate tasks |
| **Config file** | `openclaw.json` (JSON format) |
| **Config location** | `~/.qclaw/openclaw.json` or similar |
| **Use case** | AI middle platform, multi-agent collaboration, enterprise AI infrastructure |

**Relationship with Vibe Coding**: You can orchestrate Agents on OpenClaw to perform Vibe Coding. Claw is the infrastructure layer; AIDP is the process layer. They complement each other.

### 2.3 Hermes Agent

| Attribute | Description |
|-----------|-------------|
| **Nature** | Open-source AI coding Agent framework |
| **Core function** | Terminal-based autonomous coding Agent, similar to Claude Code |
| **Config** | CLI parameters or `hermes.config.json` |
| **Use case** | Autonomous programming, CI/CD integration, batch code operations |

**If using Hermes Agent**:
- Map `CLAUDE.md` content to Hermes-compatible instruction format
- Some Hermes versions may require `hermes.config.json` instead

### 2.4 Layer Diagram

```
┌─────────────────────────────────────────────────────┐
│             Product / Requirements (What)            │
│                    AIDP Framework                    │
│           [Vibe Coding Methodology Applied]          │
├─────────────────────────────────────────────────────┤
│              Execution Layer (How)                   │
│  ┌──────────────┐  ┌────────────────┐               │
│  │  Cursor IDE  │  │  Claude Code   │               │
│  │  Claude Code │  │  Hermes Agent  │               │
│  │  Bolt.new    │  │  (CLI tools)   │               │
│  └──────┬───────┘  └───────┬────────┘               │
│         │                  │                          │
│  ┌──────┴──────────────────┴────────┐                │
│  │     OpenClaw (optional base)     │               │
│  │  Orchestrate Agents, route msgs  │               │
│  └───────────────────────────────────┘               │
├─────────────────────────────────────────────────────┤
│              Model Layer (LLM)                       │
│         Claude / GPT / DeepSeek etc.                 │
└─────────────────────────────────────────────────────┘
```

---

## 3. Configuration Per Tool

### 3.1 Using Cursor

1. Place `.cursorrules` in project root
2. Cursor auto-loads it — no extra steps
3. If also using Claude Code, copy `CLAUDE.md` alongside

### 3.2 Using Claude Code

1. Place `CLAUDE.md` in project root
2. In terminal, `cd` into project and run `claude`
3. Claude Code auto-loads `CLAUDE.md`

### 3.3 Using Hermes Agent

1. Map the core rules from `CLAUDE.md` into Hermes-compatible format
2. Typical paths: `~/.config/hermes/hermes.config.json` or `hermes.md`

### 3.4 As an OpenClaw Agent Skill

To use AIDP as a skill in OpenClaw:

1. Add the framework directory to `skills.load.extraDirs` in `openclaw.json`
2. Enable the skill in Agent config

```json
{
  "skills": {
    "load": {
      "extraDirs": ["path/to/AIDP-Framework"]
    },
    "entries": { "aidp-framework": { "enabled": true } }
  }
}
```

---

## 4. Customization Guide

### 4.1 Adjusting Phases

- **Simple CLI tool**: Phase 0 + 2 + 3 enough
- **Full-stack web app**: All 5 phases recommended
- **Adding features to existing project**: Start from Phase 1

**To customize**: Comment out or delete unwanted phase sections in `.cursorrules` / `CLAUDE.md`.

### 4.2 Adjusting Tech Stack

The framework is tech-stack agnostic. In Phase 1, define your stack in `docs/02-ARCH.md` freely.

### 4.3 Extending Memory Bank

Add project-specific files as needed:
- `memory-bank/data-dictionary.md` (data projects)
- `memory-bank/ui-components.md` (front-end projects)

### 4.4 Team Collaboration

- Version-control `CLAUDE.md` in Git
- Add `docs/team-conventions.md` for team-specific rules

---

## 5. Multi-Agent Mode

When running in OpenClaw or similar multi-agent environments, AIDP supports switching to multi-Agent mode for parallel work.

### 5.1 Auto-Detection Logic

The mode configuration is at the top of `.cursorrules` / `CLAUDE.md`:

```
AIDP_MODE = single   # Single Agent serial (default)
# AIDP_MODE = multi  # Multi-Agent parallel
```

- **Single**: One AI session (normal Cursor / Claude Code)
- **Multi**: OpenClaw orchestration with multiple Agents

### 5.2 Mode Comparison

| Dimension | Single Agent | Multi-Agent |
|-----------|-------------|-------------|
| AI count | 1 | 3+ (coordinator + executors + optional reviewer) |
| Execution | Serial, step-by-step | Phase 2 can parallelize multiple Steps |
| Roles | One AI does everything | Coordinator manages, executors code |
| Context | /clear between steps | Shared memory-bank, isolated per worker |
| Best for | Personal projects | Large projects, team, OpenClaw |

### 5.3 Roles

- **Orchestrator**: Phase 0 requirements + Phase 1 design + task splitting + Phase 3 verification + Phase 4 deploy
- **Worker**: Phase 2 individual Steps (tests → implement → verify), can run N in parallel
- **Reviewer** (optional): Code quality, test coverage, security review

---

## 6. FAQ

### Q: How is this different from just using Cursor?

Without AIDP, Cursor writes code when you ask it to. AIDP forces the AI to **do requirements analysis first, design first, write tests first** — fundamentally preventing the "it's done but wrong" problem.

### Q: Doesn't clearing context waste tokens?

Short-term yes, long-term it's the **cheapest** approach. Without clearing, AI accumulates junk in its context window, leading to hallucinations, drift, and repeated errors — that's the real token waste.

### Q: What team size is this for?

Best for solo developers. Teams of 2-3 can also use it (version-control `CLAUDE.md`). For 5+ person teams, consider heavier project management tools alongside.

### Q: Do I always need all 5 phases?

No. Adjust based on project complexity:
- **Simple CLI tool** → Phase 0 + 2 + 3 (skip 1 and 4)
- **Web app** → All 5 recommended
- **Existing project, adding feature** → Start from Phase 1

**The rule of thumb**: Always clarify before coding, always test before claiming done.

---

> Document version: v1.0
