# Memory

Memory is what lets an AI stop asking the same questions. It's also the layer most likely to quietly make things worse: a memory is written once, recalled for months, and nobody re-reads it until it's wrong in an expensive way.

Good memory is **small, specific, dated, and verified before it's acted on.**

---

## Memory vs. everything else

The first decision for any candidate memory is whether it's memory at all.

| It's really… | Example | Where it goes instead |
|---|---|---|
| **A rule** | "Always show me before deleting files" | Instruction file (`02-instruction-files.md`) — if it should apply every session, it shouldn't depend on recall |
| **A fact the repo already records** | Folder structure, what a function does, past fixes | Nowhere — the model can read the repo and git log |
| **Project status** | "3 of 12 posts published" | The project's status file; memory may point to it |
| **Runtime state** | Last-run dates, counters, snooze timers | A state file the logic reads and writes — disposable, not memory |
| **Only relevant to this conversation** | "We tried approach A first" | Nowhere, unless it becomes a decision |
| **Memory** | "Prefers short answers with the code first", "Client data never goes in git — decided after a privacy concern", "Engagement is fixed-scope; extra requests need a change order" | Memory |

**What qualifies as memory:** non-obvious, stable for weeks, useful across sessions, and not recorded anywhere the model would naturally look.

---

## The four types worth keeping

| Type | What it captures | Example |
|---|---|---|
| **User** | Who the person is: role, expertise, how they like to work | "Senior backend engineer, new to frontend; skip basics, explain CSS choices" |
| **Feedback** | Corrections and confirmed approaches — with the *why* | "Don't summarize at the end of every reply — they read the diff. Why: found it repetitive." |
| **Project** | Ongoing work, goals, constraints not derivable from the code | "Proposal deadline is 2026-03-14 — client's board meets the next day" |
| **Reference** | Pointers to external things | "Bug reports live in the team's issue tracker, project BUGS" |

Feedback memories are the most valuable and the most often skipped. Every correction a user makes is a memory candidate — and so is every time they confirm an approach worked ("yes, exactly like that").

---

## Structure

**One fact per entry.** One entry per file (or row), with a name, a one-line description, and a type. A single growing "notes" file becomes a changelog nobody can recall from.

**A small index that's always loaded.** One line per memory: title + the hook that tells the model when it's relevant. The index is always-on; the entries are on-demand. Keep the index under `{{~50}}` lines.

```markdown
---
name: {{short-kebab-case-slug}}
description: {{one line — used to decide relevance at recall time}}
type: {{user | feedback | project | reference}}
---

{{The fact.}}

**Why:** {{the reason, so edge cases get handled correctly}}
**How to apply:** {{when this should change behavior}}
```

**Link related memories** rather than merging them. Two linked small entries stay accurate; one merged entry grows until it's a document.

---

## Writing rules

- **Absolute dates only.** "Next Thursday" is wrong in a week. Write `2026-03-14`.
- **Include the why** on feedback and project memories. Without it, the rule gets applied in situations it was never meant for.
- **Update, don't duplicate.** Before saving, check whether an existing entry covers it. Edit that one.
- **Delete what turned out wrong.** A wrong memory is worse than none — it's confidently wrong.
- **Never store secrets** — no passwords, tokens, keys, ID numbers, payment data. Memory gets read in many sessions and sometimes in places you didn't plan for.
- **Respect boundaries.** In a multi-client setup, a memory about client A is shared material. Keep it scoped to client A's context, or keep it out of memory and in client A's own folder (`05-boundaries.md`).

---

## Recall rules

Memory reflects what was true when it was written. Treat it as a lead, not a fact.

- **Verify before acting.** A memory that names a file, function, path, or setting must be checked before it's recommended or used. Things get renamed.
- **Memory is background, not instruction.** Recalled memories inform judgment; they don't override what the user asks for now.
- **Notice conflicts.** If a memory contradicts what you see in the repo, the repo wins — and the memory gets fixed or deleted.

---

## Your memory rules

| Setting | Your value |
|---|---|
| Where memory lives | `{{path / system}}` |
| Structure | `{{one file per fact + index / database / other}}` |
| Types you use | `{{user, feedback, project, reference}}` |
| Index size limit | `{{e.g., 50 lines}}` |
| Review cadence | `{{e.g., every 90 days: verify or delete entries not referenced}}` |
| Never saved | `{{secrets, client data, runtime state, …}}` |

---

## Decay

Every memory system grows; few shrink. Schedule the shrinking.

Every `{{90}}` days:
1. List entries not recalled or edited in that window.
2. For each: still true? Still useful? Already captured somewhere better?
3. Delete, merge into the right place, or re-date as verified.

Warning signs that it's time now: the index scrolls; one entry is longer than a page; two entries disagree; the model cites a memory and it's wrong.

---

## Worked example: cleaning up a memory folder

| Entry | Problem | Action |
|---|---|---|
| "Project X" (~40 KB) | Session-by-session log of everything done | Cut to current facts + decisions; history goes to the project's own notes |
| "Repo structure" | Restates the folder tree | Deleted — the model can list it |
| "Reminder last shown 2026-02-01" | Runtime state | Moved to a state file the reminder logic owns |
| "Meeting next Tuesday" | Relative date, now past | Deleted |
| "Prefers tables over long bullet lists" | Good — feedback with no *why* | Kept; added the why after asking |

---

## Next step

Go to `04-session-hygiene.md` — or `05-boundaries.md` first if any memory touched more than one client or customer.
