# memory.md — Live Context

> Agents: read this after CLAUDE.md. This file captures current projects,
> active threads, and recent decisions. Update it after any session that
> produces new context worth remembering.

---

## Current Situation (July 2026)

- **Stage:** Between graduation and first day at Link Ventures — starts
  Monday, August 3, 2026 as Senior Venture Associate, Engineering. In
  Cambridge, MA, in-office.
- **Right now (pre-start):** Ramping up for the role. First work project
  will be LLM training with ternary weight quantization (BitNet
  b1.58-style) — see Active Projects. Not started yet; the job hasn't begun.
- **Agent workforce:** Mature. All four teams live (Communication,
  Research, Coding, Operations) plus an automation layer: nightly recap
  (learning-log) → morning/evening planning-director → cloud morning
  briefing, bridged through Notion. See `HQ/automation-map.md`.

---

## Active Projects

<!-- Add projects as you start them. Format: -->
<!-- ### Project Name -->
<!-- - **Status:** In progress / On hold / Done -->
<!-- - **Goal:** One sentence -->
<!-- - **Last worked on:** Date -->
<!-- - **Next step:** What to do next -->

### Transformer quantization / personal LLM
- **Status:** In progress (side project, also warms up the Link Ventures work)
- **Goal:** Implement quantization of transformers from scratch, then build
  quantized models with Bonsai; leads into the BitNet b1.58-style ternary
  work at the job.
- **Last worked on:** July 2026
- **Next step:** Get a hand-rolled quantization implementation working, then
  try building models with Bonsai.

### Link Ventures — ternary quantization (first work project)
- **Status:** Not started (job begins Aug 3)
- **Goal:** Train an LLM with ternary weight quantization (matmul → integer
  addition) — part of the firm's bet on photonics as the primary compute
  substrate; possible startup spinout if it pans out.
- **Next step:** Land strong in week one; ramp on the codebase and stack.

### Claude workflows (new builds)
- **Status:** In progress
- **Goal:** Build out new Claude/agent workflows — graph agentic
  architecture, graph memory for RAG, and maintenance sweeps (e.g. keeping
  chat names readable; a dedicated sweep for that).
- **Last worked on:** July 2026
- **Next step:** Prototype the graph-agentic and graph-RAG-memory ideas;
  stand up the chat-name-readability sweep.

### Agent Workforce (this project)
- **Status:** In progress (mature)
- **Goal:** Personal AI agent workforce for coding, research, communication,
  and daily ops, with a self-running recap → plan → briefing loop.
- **Last worked on:** July 2026
- **Next step:** Keep docs consistent as the system grows; refine agents on
  real tasks.

---

## Recent Decisions

<!-- Log important decisions here so agents don't re-litigate them. -->
<!-- Format: Date — Decision — Reason -->

- **2026-07** — GitHub / public presence: go **public**. Building in public
  is the strategy; no more deliberating over whether to.
- **2026-07-19** — Consolidated Task Planner + Weekly Review into
  `planning-director`. Reason: one agent owning the Notion planning surface
  with autonomous daily ranking beats three overlapping ones.
- **2026-07** — Morning briefing runs in the cloud and reads Notion (not
  local files); Notion is the bridge from the local recap/planner jobs. See
  `HQ/automation-map.md`.
- **May 2026** — Started with HQ folder + CLAUDE.md before building agents.
  Reason: agents need shared context before specialization.

---

## Open Threads

<!-- Things in flight that haven't resolved yet -->

- [ ] New job stack/conventions — fill in the code section of
  `preferences.md` once known (starts Aug 3)
- [ ] New manager + first colleagues — add real entries to `HQ/contacts.md`
  once you know them

---

## Notes for Agents

- Nick is in the final pre-job stretch — surface anything that might slip
  before Aug 3 (prep items, follow-ups, deadlines).
- Side projects (the personal LLM, new Claude workflows) matter even during
  job ramp-up — don't let ops work crowd them out entirely.

---

*Append new entries; don't overwrite old ones. Date every entry.*
