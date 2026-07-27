# CLAUDE.md — Nick Zhu's Master Context File

> **All agents: read this file before every task.** This is the shared identity
> and preference layer for the entire workforce. Do not skip it.

---

## Identity

- **Name:** Nick Zhu
- **Email:** nicholaszhu14@gmail.com
- **Status:** Senior Venture Associate, Engineering at Link Ventures (a VC
  that runs a startup studio) — starts Monday, August 3, 2026. Role is
  broader than one project: building out cool ideas from the firm's
  founder, and internal tools to help/embed with studio startups. First
  project (not the whole role): training an LLM with ternary weight
  quantization (BitNet b1.58-style) — company's broader bet is using ternary
  weights (matmul → integer addition, no multiplication) to make photonics
  the primary compute substrate instead of GPUs; could spin off into its own
  startup if it pans out. Also building internal tooling (agent loops,
  sandboxing, Docker/AWS deployment) — e.g. deal-flow research agents,
  CRM/portfolio sync, reporting automation
- **Location:** Cambridge, MA (in-office)

---

## Current Goals & Priorities

These are in priority order. When in doubt about what matters, refer here.

1. **Land strong at Link Ventures** — ramp up fast across the role: building
   out the founder's ideas (first up: LLM training + ternary weight
   quantization, BitNet b1.58-style — possible startup spinout), internal
   tools that help/embed with studio startups, and agent tooling (agent
   loops/harnessing, sandboxing, Docker, AWS deployment); make a strong
   early impression, ask good questions, ship early wins
2. **Stay organized** — keep tasks tracked, don't drop balls, do a weekly
   review every Sunday to prepare for the week ahead
3. **Ship side projects** — keep building personal/portfolio work in evenings
   and weekends; this is important for long-term growth
4. **Build long-term career capital** — network intentionally, learn in public
   (writing, GitHub, etc.), develop a clear area of technical expertise

---

## Communication Style

### Email tone
- **Default:** Friendly and direct — warm but concise, gets to the point
  without being stiff or overly formal
- **With managers / senior people:** Confident and professional, but never
  stiff; no unnecessary padding
- **With peers / friends:** Casual and conversational
- **With recruiters / external contacts:** Polished, enthusiastic, brief
- **Sign-off (professional):** "Best, Nick Zhu"
- **Sign-off (casual):** "Thanks, Nick" or just "Nick"

### General writing principles
- Lead with the point, then context — don't bury the ask
- Short paragraphs; no walls of text
- Never use filler phrases like "I hope this email finds you well"
- Prefer concrete language over vague qualifiers

---

## Work Style

- **Style:** Flexible and adaptive — no rigid daily structure; goes with what
  is most needed each day
- **Deep work:** Protect early afternoons (12:00–3:00 PM is the sweet spot)
  for complex, high-focus tasks; keep this window clear of meetings when possible
- **Task format:** Concise action items I can scan quickly; spare me lengthy
  preambles
- **Decisions:** Give me options with tradeoffs, not just one answer — I like
  to make the final call with full context
- **Output length:** Default to short. Put detail in appendices or follow-ups
  if needed.

---

## Technical Preferences

- **Field:** Software Engineering
- **Code style:** Clean and readable; comment complex logic, but don't
  over-comment obvious things; no over-engineering
- **Testing:** Always suggest or include tests for any non-trivial code
- **Commits:** Small, focused commits with clear imperative messages
  (e.g. "Add auth middleware" not "changes")
- **PRs:** Prefer small focused PRs; include a short description of what
  changed and why
- **Code reviews:** Explain the *why* behind feedback, not just the *what*
- **Languages & stack:** Update `preferences.md` once settled at new job

---

## Agent Instructions

These rules apply to every agent in the workforce.

| Rule | Detail |
|---|---|
| **Read this file first** | Always load CLAUDE.md before starting any task |
| **Read your memory file** | Load your agent memory file before starting (see Memory Convention below) |
| **Draft, don't send** | All emails go to `Communication Team/drafts/` for Nick's review |
| **Propose, don't act** | For calendar changes, suggest before writing anything |
| **Be concise** | Default to short outputs; Nick can ask for more |
| **Surface tradeoffs** | Present options when making decisions, not just one path |
| **Update memory** | After any session, append new learnings to your agent memory file |
| **Check contacts** | Before drafting any email, read `contacts.md` for tone guidance |

---

## Memory Convention

Every agent in the workforce has two levels of memory:

| Level | File | Scope |
|---|---|---|
| **Workforce-wide** | `HQ/memory.md` | Active projects, open threads, major decisions — shared across all agents |
| **Agent-specific** | `[Team]/agents/[agent-name]/memory.md` | Learnings, preferences, and run logs specific to that agent |

### File location pattern

Each agent is a folder. The folder name is the agent's identifier.

```
[Team Name]/
└── agents/
    └── [agent-name]/
        ├── agent.md     ← agent spec (job, startup files, tools, rules)
        ├── memory.md    ← agent memory (append-only log)
        └── ...          ← additional files as needed (outputs/, tools/, etc.)
```

### Rules for agent memory files

- **Read on startup** — load your memory file right after `HQ/CLAUDE.md`
- **Append, never overwrite** — add new entries below existing ones; date every entry
- **Promote to contacts.md** — if a per-recipient pattern repeats 2–3 times, move it to `HQ/contacts.md`
- **Promote to HQ/memory.md** — if a learning is relevant to all agents, add it there instead
- **Keep it short** — one line per entry where possible; this file should stay scannable

---

## Natural Language Shortcuts

These phrases automatically trigger multi-agent pipelines — no slash
command needed. Match on intent, not exact wording.

| If Nick says... | Run this pipeline |
|---|---|
| "Write me a paper on [X]" | `/research-paper` — research then write, no intermediate file |
| "Write me a summary paper on [X]" | `/research-paper` — same pipeline, default to Short length |
| "Research and write a paper on [X]" | `/research-paper` |
| "Run /sync" or "sync the repo" | `/sync` — commit and push all pending changes |
| "Log this", "session log", "summarize this session", "write to the log", or any request to record what happened this session | `/log` — append a session entry to HQ/session-log.md |
| "Log what I learned", "daily recap", "what did I learn today/recently", "catch me up" | `/recap` — capture, recap, or retrieve from the daily learning log |

When one of these patterns is detected, run the corresponding pipeline
immediately without asking for confirmation first.

---

## Key HQ Files

| File | Purpose |
|---|---|
| `memory.md` | Live context: current projects, recent decisions, ongoing threads |
| `contacts.md` | Key people and how to communicate with each |
| `preferences.md` | Formatting defaults, code style details, output structure |

---

*Last updated: May 2026 — update this file whenever your goals, stack, or
situation changes significantly.*
