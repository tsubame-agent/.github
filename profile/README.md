<div align="center">

<img src="https://raw.githubusercontent.com/tsubame-agent/.github/main/profile/banner.jpg" width="100%" alt="Tsubame — The team agent that comes home." />

<br />
<br />

A swallow returns to the same nest every year.<br />
Tsubame returns to your team — carrying notices, watching tasks,<br />
and keeping the shared memory where it belongs: with the team.

[![Status](https://img.shields.io/badge/status-building-0f2a43?style=for-the-badge)](https://github.com/tsubame-agent)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Node](https://img.shields.io/badge/Node-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![SQLite](https://img.shields.io/badge/SQLite-003b57?style=for-the-badge&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![Open Source](https://img.shields.io/badge/open-source-e8a33d?style=for-the-badge)](https://github.com/tsubame-agent)

</div>

---

<div align="center">

> Most agents belong to a person. **Tsubame belongs to a team.**

</div>

Every team runs on work nobody sees: notices that have to reach the right people,
tasks that need someone to follow up, files that need sorting before anyone can use them.
Tsubame carries that work — so the team can spend its attention on the decisions,
not the chores around them.

**Notice** — The right message, to the right people, with receipts.

**Follow-up** — Tasks tracked deterministically, reminders sent on time.

**Files** — Messy spreadsheets cleaned, checked, and summarized.

## Principles

- **Small core, everything else an extension.**
- **Deterministic where it matters** — identity, permissions, and state live in code, not in a prompt.
- **Lightweight by design** — never at the cost of capability.
- **Built in the open**, for the teams who will run it.

---

<div align="center">
<sub>燕子 · tsubame-agent</sub>
</div>

## Architecture

```mermaid
flowchart TB
    U[Team members] --> C[Chat channels]
    C --> A[Main agent<br/>one session per conversation]
    A --> W[Workers<br/>isolated context, smaller permissions]
    A --> P[Plugins<br/>tools, rules, triggers]
    P --> N[Notices]
    P --> F[Follow-ups]
    P --> D[Files]
    A --> S[(SQLite<br/>identity, approvals, audit, memory)]
    W --> S
    P --> S
```

## Roadmap

```mermaid
timeline
    title Tsubame roadmap
    Now : Core harness running
        : QQ channel live
        : Identity and approvals
    Next : Notices end to end
         : Follow-up task board
         : File handling
         : Role-based panel
    Later : Public release
          : Community adapters
          : Plugin marketplace
```

Building in the open, currently in private development.
