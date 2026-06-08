# Changelog

All notable changes to the **S.A.G.E. – Systematic Agentic Guidance Environment** framework will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### ✨ Added

- Added a secondary `.cursor/` directory for Cursor-first compatibility, including:
  - `.cursor/rules/` with S.A.G.E. skill-equivalent Cursor rules (`.mdc`)
  - `.cursor/commands/` mirroring the existing S.A.G.E. workflows
  - `.cursor/README.md` documenting the compatibility layer

### 📚 Changed

- Updated README workspace anatomy to include `.cursor/` as an official secondary directory.
- Updated `docs/Workspace_Guideline.md` to recommend copying `.cursor/` when working in Cursor.

---

## [v1.0.0] – 2026-03-28 — Initial Release 🎉

> **"A framework that turns chaotic AI coding agents into disciplined Lead Architects."**

### Overview

S.A.G.E. is an agentic-coding framework that forces AI assistants (e.g. GitHub Copilot, Cursor, Antigravity) to follow a military-grade development process — from the first idea to production-ready code. It addresses the three most common failure patterns when using AI coding agents in mid-to-large projects.

### 🚨 Problems Solved

| Problem | S.A.G.E. Solution |
| :--- | :--- |
| **Feature Creep** – Agents build complex systems without prior market validation | `/validate-idea` and `/define-mvp` workflows enforce a scoping phase *before* any architecture begins |
| **The Blind Architect** – Agents write 2,000 lines of spaghetti code without agreeing on a global architecture | `/define-techstack` and `/create-system` establish C4 Level 1–3 designs with mandatory User Approval Gates first |
| **Context Window Death** – Projects collapse when agents try to load 50 stale markdown files at once | `continuous_documentation` skill enforces `grep` search instead of full document loading, preventing token flooding |

---

### ✨ Added

#### 🧠 Skills (`.agents/skills/`)

Skills are the strict rulesets that agents must follow. They are loaded at the start of every task.

| Skill | Description |
| :--- | :--- |
| **`structured_problem_solving`** | Enforces a 4-phase workflow: Analysis → Conceptualization → User Review Gate → Implementation. Prevents premature coding. |
| **`continuous_documentation`** | Ensures documentation stays in sync with code at all times. Enforces `grep` search (instead of full document reads) and manages Orphan Prevention when systems are deleted. |
| **`system_design_standards`** | Defines the C4 Level 3 template for all system documents in `docs/systems/` (Component Overview, Mermaid diagram, Public Interfaces, Dependencies, Data Structures, Known Limitations, Testing). |
| **`architecture_decision_records`** | Enforces documentation of architectural decisions in MADR format (Markdown Architectural Decision Records). |

#### ⚡ Workflows (`.agents/workflows/`)

Workflows are slash-commands triggered by the user. They orchestrate the skills in a defined sequence.

| Workflow | Description |
| :--- | :--- |
| **`/setup-workspace`** | Scaffolds the initial `docs/` structure: `01_Concept.md`, `02_TechStack.md`, `docs/systems/`, `docs/decisions/` including the first ADR. |
| **`/validate-idea`** | Acts as a critical Product Manager. Validates a raw idea via web search, analyzes competitors, and defines the target audience and USP. Writes results into `docs/01_Concept.md`. |
| **`/define-mvp`** | Applies the MoSCoW method to define a strict Minimum Viable Product (MVP). Prevents feature creep through "ruthless cuts". Writes the MVP scope into `docs/01_Concept.md`. |
| **`/define-techstack`** | Defines the global architecture (C4 Level 1 & 2): Engine/Framework, language, state management, database. Populates `docs/02_TechStack.md`. |
| **`/init-codebase`** | Initializes the project scaffold via CLI tooling (e.g. `npx create-next-app`, `npm init`) based on the locked-in tech stack. |
| **`/create-system`** | Creates a new C4 Level 3 system document in `docs/systems/`. Stops after the design draft and requests User Approval — **writes no implementation code**. |
| **`/record-decision`** | Creates a new MADR document in `docs/decisions/` for a significant architectural decision (e.g. database choice, design pattern). |

#### 🗂️ Workspace Structure

```text
SAGE-Workspace/
├── .agents/                    # The S.A.G.E. Engine (do not delete!)
│   ├── skills/                 # Strict rulesets for the agent
│   │   ├── architecture_decision_records/
│   │   ├── continuous_documentation/
│   │   ├── structured_problem_solving/
│   │   └── system_design_standards/
│   └── workflows/              # Slash-commands triggered by the user
│       ├── setup-workspace.md
│       ├── validate-idea.md
│       ├── define-mvp.md
│       ├── define-techstack.md
│       ├── init-codebase.md
│       ├── create-system.md
│       └── record-decision.md
├── docs/                       # Generated by /setup-workspace
│   ├── 01_Concept.md
│   ├── 02_TechStack.md
│   ├── Workspace_Guideline.md
│   ├── decisions/              # MADR Architecture Decision Records
│   │   └── 0001-record-architecture-decisions.md
│   └── systems/                # C4 Level 3 system documentation
│       └── README.md
└── README.md
```

#### 🚀 The Zero-to-One Pipeline

S.A.G.E. defines a clear, sequential pipeline for new projects:

```
/setup-workspace
    → /validate-idea
    → /define-mvp
    → /define-techstack
    → /init-codebase
    → /create-system  (repeat for each system)
    → Implementation  (after User Approval of the C4 design)
    → /record-decision  (for significant architectural decisions)
```

---

### 📋 Notes

- This framework is **IDE-agnostic** and works with any agent-enabled editor (GitHub Copilot Workspace, Cursor, Antigravity, etc.).
- The `.agents/` directory can be copied into any existing or new project to apply the S.A.G.E. methodology there.
- The `docs/` structure is populated by the `/setup-workspace` workflow — the repository ships template files with empty placeholders.

---

### 📜 License

S.A.G.E. is released under the **MIT License**.  
Copyright (c) 2026 Benjamin Kiel

[v1.0.0]: https://github.com/BenniKiel/S.A.G.E.--Systematic-Agentic-Guidance-Environment-/releases/tag/v1.0.0
