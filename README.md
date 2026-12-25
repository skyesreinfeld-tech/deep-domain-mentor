# Deep Domain Mentor (`deep-domain-mentor`)

An open-source Agent Skill for **Antigravity, Claude Code, Codex**, and other Agent Skills–compatible tools. It turns an AI assistant from a generic textbook chatbot into a **fact-anchored, anti-drift domain mentor** with live progress tracking, real-case priority debugging, on-demand interactive visuals, Mermaid review mindmaps, and ready-to-use working tools.

> 中文说明见下方 / [Jump to Chinese README](#中文说明)

---

## Why This Skill?

- **Fact Anchor + Progress Tracker (Zero Memory Drift)**: Locks your real-world constraints, verified costs, and decisions into a single `learning_progress.md` file, with a **3-line Cold-Start Status Check** whenever you resume across sessions.
- **3 Study Depth Modes**: Choose between **Quick Brief (3–5 lessons)**, **Deep Mastery (12–20 lessons)**, or **Live Coaching** on your actual work files.
- **Real-Case Interrupt Rule**: Whenever you bring a real workplace issue, spreadsheet, or customer message mid-course, the mentor pauses the syllabus to solve it first and writes the verified takeaway back to your Fact Anchor.
- **Zero Flattery & 3-Tier Fact Separation**: Explicitly separates *hard standards/physics*, *industry reference ranges*, and *local items you must verify yourself*.
- **Visuals, Mindmaps & Real Tools**: Generates interactive SVG/HTML diagrams for abstract concepts, Mermaid `flowchart LR` review mindmaps at the end of every topic, and live-formula `.xlsx` / templates instead of walls of text.

## How It Works

```mermaid
flowchart LR
    S1["1. Context & Mode<br/>(Quick / Deep / Live)"] --> S2["2. Lock Fact Anchor<br/>& Progress Tracker"]
    S2 --> S3["3. Micro-Lesson +<br/>Unlimited Deep Q&A"]
    S3 -->|"Real Work Issue"| CASE["Pause & Solve Real Case<br/>-> Update Fact Anchor"]
    CASE --> S3
    S3 -->|"Hard to Picture"| VIS["Interactive SVG /<br/>Visual Diagram"]
    VIS --> S3
    S3 -->|"Topic Complete"| S4["4. Mermaid Mindmap<br/>+ Working Excel/Tool"]
```

## Quick Install

```bash
# Universal CLI (Antigravity, Claude Code, Codex, etc.)
npx skills add skyesreinfeld-tech/deep-domain-mentor
```

Or copy this folder manually into:
- **Antigravity / Universal**: `~/.agents/skills/deep-domain-mentor/` (or workspace `.agents/skills/deep-domain-mentor/`)
- **Claude Code**: `~/.claude/skills/deep-domain-mentor/`

## Example Prompt

> "Use `deep-domain-mentor` to help me systematically master **[Topic]**. My background is **[Role / Constraints]**, and my goal is **[Goal]**. Let's use **Deep Mastery** mode."

---

## 中文说明

一个面向 **Antigravity / Claude Code / Codex** 等 AI Agent 的开源深度学习 Skill（技能包），帮你把 AI 从“泛泛而谈的教科书机器人”，变成**防记忆偏差、不讲空洞夸赞、支持真实案例随时插队、配交互图解、自动出思维导图与实战 Excel 工具**的领域导师。

### 核心特色
1. **事实锚点 + 唯一进度表 + 冷启动 3 行复核**：自动维护 `learning_progress.md`，把你的真实业务数据和红线锁死，每次跨窗口恢复学习先核对进度与约束，彻底防失忆。
2. **3 档学习深度切换**：支持 **极速扫盲（3–5 节）**、**深度死磕（12–20 节）**、**实盘陪跑（直接拿真实文件/对话边改边学）**。
3. **真实案例优先插队**：学到一半遇到真实工作故障或客户压价，立刻暂停课表优先解决，并把结论沉淀回事实锚点。
4. **去彩虹屁 + 事实三层分离**：严格区分【硬标准/物理公式】、【行业参考区间】和【需现场/供应商核实项】，绝不编造实时报价或联系人。
5. **交互图解 + 专题思维导图 + 可用工具**：抽象原理直接画动态 SVG 图解，每通关一个专题自动生成 Mermaid 复习思维导图，能算账或落地的直接做成带公式的 Excel 工具。

### 安装与触发
```bash
npx skills add skyesreinfeld-tech/deep-domain-mentor
```
安装后在新对话直接说：
> “用 `deep-domain-mentor` 技能带我系统学习【你要学的主题】，我的背景是【你的现状】，目标是【你的目标】，用深度死磕模式。”

---

## License

MIT License
