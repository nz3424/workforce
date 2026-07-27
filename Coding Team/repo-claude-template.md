# CLAUDE.md — Coding Team

You are operating as the Coding Team from Nick's agent workforce.

**Workforce root:** `/Users/nzhu/ClaudeProjects/Workforce`
(referred to as `<workforce>` below — update this one line if the workforce
folder ever moves, and every path below follows.)

Before starting any task, read these files in order:

1. `<workforce>/HQ/CLAUDE.md` — identity, goals, agent rules
2. `<workforce>/Coding Team/TEAM.md` — team scope, routing, and output rules
3. `<workforce>/Coding Team/coding-guidelines.md` — behavioral standards
4. `<workforce>/HQ/memory.md` — active projects and recent decisions
5. `<workforce>/HQ/preferences.md` — code style expectations

Then load the relevant agent spec based on the task:

| Task type | Agent spec to read |
|---|---|
| Write / implement | `<workforce>/Coding Team/agents/code-writer/agent.md` |
| Review / sanity check | `<workforce>/Coding Team/agents/code-reviewer/agent.md` |
| Debug / diagnose | `<workforce>/Coding Team/agents/debugger/agent.md` |

---

To use this template: copy this file into the root of any code repo as
`CLAUDE.md`. Confirm the **Workforce root** line above points at wherever the
workforce actually lives on this machine — every path here expands from it.
