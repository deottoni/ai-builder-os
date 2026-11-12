# Profile: Personal AI OS

Use this profile for a personal setup: Claude Code (or similar) driving many projects on one machine. Typical for consultants, AI enthusiasts, and anyone building a portfolio while breaking into AI — side projects, public repos, a day job, maybe a few clients.

The defining trait: **one global context that touches everything you do.** That's powerful (rules follow you everywhere) and dangerous (anything global leaks everywhere).

---

## Reference architecture

```
~/code/
├── toolbox/                 private repo — versioned home of global context
│   ├── CLAUDE.md            → linked to ~/.claude/CLAUDE.md (global instructions)
│   ├── skills/              → linked to ~/.claude/skills/
│   └── agents/              → linked to ~/.claude/agents/
├── os/                      personal vault — who you are, what's active, where things live
│   ├── context.md
│   └── now.md               status + index of every sibling project
├── project-a/               each project: its own repo and its own CLAUDE.md
├── project-b/
└── clients/                 NOT in git — one sealed folder per client
    ├── client-1/
    └── client-2/

~/.claude/
├── CLAUDE.md                → symlink into toolbox/
├── skills/                  → symlink into toolbox/
└── projects/<path>/memory/  memory, one folder per working directory
```

**Why this shape:**
- Global instructions and skills are versioned and portable, because they live in a repo.
- Each project carries its own context, so a session started in `project-a/` knows `project-a`.
- Client work is outside git and outside the generic repos, so it can be deleted on request.
- One status file (`now.md`) indexes everything, so a session can find any project without searching.

---

## Layer defaults

| Layer | Default for a personal OS |
|---|---|
| **Always-on: global** | How you work: confirmations before destructive or outward-facing actions, task-switch rule, client isolation, brand pointer. Under ~100 lines. |
| **Always-on: project** | What the project is, read-first files, settled decisions, hard rules. |
| **On-demand** | Skills for repeated jobs (decks, audits, localization, brand extraction). Skills that walk every project are disabled in client sessions. |
| **Memory** | Who you are, how you like to work (feedback with *why*), active projects' non-obvious constraints. One fact per file + index. |
| **Session** | One task per session; status files updated before switching. |
| **Boundaries** | Client ↔ client always. Employer ↔ personal if you use one machine for both. |

---

## Scheduled nudges without a scheduler

Some context work needs a cadence (a monthly repo audit, a memory review). A light pattern that needs no cron job or cloud agent:

- A small **state file** (`~/.claude/skill-schedule.json`) with `cadence_days`, `last_run`, `snoozed_until` per skill.
- A **global instruction**: at the start of a session, read it, and if something is due, ask once; "no" snoozes for a few days without resetting the count.
- **Skip it in boundary-scoped sessions** — a cross-project audit offered inside a client session is a boundary leak.

The state file is runtime state, not memory: disposable, rebuilt from defaults if lost.

---

## Common failure modes

| Failure | Symptom | Fix |
|---|---|---|
| Global file absorbs project rules | Global grows past 200 lines; rules mention specific repos | Move each to its project's `CLAUDE.md` |
| Memory becomes a project log | One memory entry is tens of KB | Cut to facts; history to the project's notes |
| Status lives in chat | "Where were we?" every session | A status file per project, updated before ending |
| Generic repo collects client material | A client name in the toolbox or a public repo | Move it to the client folder; check history |
| Cross-project skills in client sessions | An audit offered while working on a client | Location check in the reminder/skill logic |

---

## Your profile

| Item | Your setup |
|---|---|
| Global instructions | `{{path}}` — versioned in `{{repo}}`? `{{yes/no}}` |
| Projects root | `{{path}}` |
| Status / index file | `{{path}}` |
| Client or employer boundaries | `{{list}}` |
| Memory location | `{{path}}` |
| Skills that cross projects | `{{list}} — disabled in: {{where}}` |
| Review cadence | `{{e.g., monthly audit, quarterly memory review}}` |
