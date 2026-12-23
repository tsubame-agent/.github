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

## Roadmap

**Now — first loop running**
- Harness architecture: a main agent per conversation, isolated workers for heavy tasks, plugins for tools, rules, and triggers
- QQ official bot channel connected and tested live: private chat, commands, notices, files
- Identity, permissions, approvals, and audit stored in SQLite; group messages isolated by group
- Plugin model: core plugins pre-authorized, outer plugins enabled manually by an admin

**Next — three lines end to end**
- Notices: draft, preview, approve, send, receipts
- Follow-ups: task board plugin, scheduled wake-ups, reminders with confirmation
- Files: receive, read, check, and summarize spreadsheets and documents
- Role-based panel: maintainers see system state, not message bodies

**Later — open it up**
- Public release with license and installable package
- Community adapters for other chat platforms
- Plugin marketplace: prompts, skills, and MCP tools as installable packs

## Status

Building in the open, currently in private development. The core runs today;
the three lines above are being hardened against real group usage before
the first public release.
