# Context Inventory

Before you change any context, map it. Most context problems aren't "missing context" — they're context in the wrong layer: a rule needed once a month loaded every session, a settled decision living only in last week's chat, a client file sitting in a folder every session can read.

The inventory is a snapshot of what your AI sees, where it comes from, and who keeps it true.

---

## The five layers

| Layer | What lives here | Loaded when | Cost of getting it wrong |
|---|---|---|---|
| **Always-on** | System prompt, global and project instruction files (`CLAUDE.md`) | Every session, automatically | Paid every session; dilutes attention on everything else |
| **On-demand** | Skills, linked docs, retrieval results, tool output | When the task calls for it | Missed when needed if the trigger is vague; wasted when loaded "just in case" |
| **Memory** | Facts carried across sessions — preferences, decisions, project state | Index always-on; entries recalled when relevant | Stale memories get treated as current fact |
| **Session** | This conversation: the request, files read, results | Grows during the session | Long sessions get noisy, expensive, and mix tasks |
| **Boundaries** | Rules for what must never enter a given context | Enforced on every read | Data from one client, customer, or tenant leaks into another's work |

---

## Your inventory

**System:** `{{system_name}}`
**Type:** `{{own setup / deployed agent / team workspace}}`
**Inventory date:** `{{YYYY-MM-DD}}`

### Always-on

| Source | Path or location | Size (lines / ~tokens) | Scope (global / project / folder) | Maintained by | Last verified |
|---|---|---|---|---|---|
| `{{e.g., global instructions}}` | `{{path}}` | `{{n}}` | `{{scope}}` | `{{who}}` | `{{date}}` |
| `{{e.g., project instructions}}` | `{{path}}` | `{{n}}` | `{{scope}}` | `{{who}}` | `{{date}}` |

**Total always-on size:** `{{n lines / ~tokens}}`

### On-demand

| Source | What triggers loading it | How often it's actually used | Notes |
|---|---|---|---|
| `{{skill / doc / retrieval index / tool}}` | `{{trigger}}` | `{{often / rarely / never}}` | `{{}}` |

### Memory

| Store | Structure (one file per fact / one big file / database) | Entries | Oldest entry | Verified? |
|---|---|---|---|---|
| `{{path or system}}` | `{{structure}}` | `{{n}}` | `{{date}}` | `{{yes/no}}` |

### Boundaries

| Boundary (client / customer / tenant / project) | How it's enforced | Shared places that cross it |
|---|---|---|
| `{{e.g., one folder per client}}` | `{{written rule / permissions / separate account / nothing}}` | `{{downloads, plans, memory, scratch…}}` |

### Session pattern

- Typical session length: `{{short / mixed / long-running}}`
- Do sessions span unrelated tasks? `{{yes/no}}`
- Where do decisions made in a session end up? `{{instruction file / notes / memory / nowhere}}`

---

## Reading the inventory

Once it's filled in, look for these five patterns. Each one points to the file that fixes it.

| Pattern | What it looks like | Fix in |
|---|---|---|
| **Bloated always-on** | Always-on over a few hundred lines; sections only some sessions need | `02-instruction-files.md` |
| **Duplicated truth** | The same rule or fact in two layers, slowly drifting apart | `02-instruction-files.md` |
| **Memory as a junk drawer** | Memories that restate the repo, include runtime state, or have relative dates | `03-memory.md` |
| **Transcript as source of truth** | Decisions that exist only in conversation history | `04-session-hygiene.md` |
| **Unenforced boundaries** | Several clients or customers reachable, no written isolation rule | `05-boundaries.md` |

**Prioritize boundaries first** if that pattern shows up at all. The other four cost money and quality. A boundary failure costs trust, and it can't be undone.

---

## Worked example: a Claude Code setup across many projects

A typical setup for consultants, AI enthusiasts, or anyone building a portfolio while breaking into AI: several personal projects, some public repos, and a few client or freelance folders, all on one machine.

| Layer | What's there | Finding |
|---|---|---|
| Always-on | Global `CLAUDE.md` (~60 lines), versioned in a private repo; one `CLAUDE.md` per project | Healthy size. Global rules are about *how to work*; project files hold project facts. |
| On-demand | ~10 skills (slide decks, brand extraction, a cross-project audit, translation) | The audit walks every project folder — it must never run inside a client session |
| Memory | One file per fact plus a one-line-per-entry index | One entry has grown into tens of KB of session logs — a changelog, not a memory |
| Boundaries | One folder per client, client data never in git | Shared places (plan files, downloads, memory) hold several clients' material with no rule about opening them |
| Session | Mixed; some sessions chain several unrelated tasks | Most decisions land in repos and memory; some live only in chat |

**Priorities this inventory points to:**
1. A written client-isolation rule that covers shared places, and cross-project skills disabled in client sessions (boundaries)
2. A task-switch rule that suggests a fresh session and first checks the notes for the new task are complete (session hygiene)
3. Cut the oversized memory entry back to facts; move the history to the project's own notes (memory)

---

## Next step

Go to `02-instruction-files.md` — unless you found an unenforced boundary. Then go to `05-boundaries.md` first.
