# Instruction Files

Always-on instructions — the system prompt, `CLAUDE.md`, a custom GPT's instructions — are the only context the model sees in every single session. That makes them the most powerful layer and the most expensive one. Every line competes with the user's actual request for attention.

The goal is not completeness. The goal is: **everything the model needs in nearly every session, and nothing else.**

---

## Layering: global → project → folder

Most tools load instruction files at several levels and combine them. Use that.

```
Global      ~/.claude/CLAUDE.md          how you work, everywhere
  Project   <repo>/CLAUDE.md             what this project is, its rules and settled decisions
    Folder  <repo>/<area>/CLAUDE.md      how to work in this one area
```

| Level | Belongs here | Does not belong here |
|---|---|---|
| **Global** | Working style, cross-project rules (isolation, task switching, brand), how to treat memory | Anything about one specific project |
| **Project** | What the project is, structure, conventions, settled decisions, where status lives | General working preferences (already global), long reference material (link it) |
| **Folder** | A guided flow for one area (a framework, a sub-app, a client) | Rules that apply to the whole project |

**Rule of thumb:** write each rule at the *lowest* level where it's always true. A rule that holds everywhere goes global. A rule that holds in one folder goes in that folder.

**Version the global file.** Keep it in a private repo and link it into place (e.g., `~/.claude/CLAUDE.md` → `~/code/toolbox/CLAUDE.md`). Your most important instructions then get history, diffs, and a backup — and follow you to a new machine.

---

## What belongs in always-on

An item earns a place in always-on only if **all three** are true:

1. **Needed in most sessions** at this level — not "might be useful"
2. **Not discoverable** — the model can't find it by reading the code or files when it needs it
3. **Stable** — true for weeks, not changing daily (daily-changing things are status; link to the status file)

| Usually belongs | Usually doesn't |
|---|---|
| Rules about how to work ("show me before deleting", "one client per session") | Full reference docs → link them |
| What the project is, in 2–3 lines | Directory listings → the model can `ls` |
| Settled decisions that keep getting re-argued | Current status / to-dos → a status file the instructions point to |
| Where things live (the one path that's hard to guess) | Step-by-step procedures used occasionally → a skill |
| Hard constraints (never commit client data, never push without asking) | History of how you got here → git log, project notes |

---

## Size budget

There's no exact limit, but attention degrades with length, and long files get skimmed by models the way they get skimmed by people.

| Level | Target | Warning sign |
|---|---|---|
| Global | under ~100 lines | You scroll to find a rule you wrote |
| Project | under ~150 lines | It contains a section only one kind of task needs |
| Folder | under ~100 lines | It repeats the project file |

**Your budgets:**

| File | Current size | Target | Over by |
|---|---|---|---|
| `{{global}}` | `{{n}}` | `{{n}}` | `{{n}}` |
| `{{project}}` | `{{n}}` | `{{n}}` | `{{n}}` |

When over budget, move content in this order: procedures → skills; reference → linked docs; status → a status file; history → git or notes.

---

## Structure that gets followed

```markdown
# {{Project}} — Session Briefing

{{2–3 lines: what this is, who it's for}}

## At session start
1. {{The one or two files to read first}}

## Rules
- {{Hard constraints, each with a short "why"}}

## Settled decisions (don't re-debate)
| Decision | Choice | Why |
|---|---|---|

## Where things live
- {{Only the non-obvious paths}}
```

Three habits that matter more than format:

- **Give the reason.** "Never commit client data — git keeps every version, so a deletion request would mean rewriting history" gets applied correctly in cases the rule didn't anticipate. A bare rule gets applied literally.
- **Point, don't copy.** If a rule is fully written somewhere else, the instruction file links to it. Two copies drift; one copy plus a pointer stays true.
- **Name the scope.** "In client sessions, …" or "When working in `src/`, …" — so the model knows when a rule doesn't apply.

---

## Keeping instructions true

Instruction files rot quietly. A path gets renamed, a tool gets replaced, a rule gets superseded — and the file keeps saying the old thing with full confidence.

- **Date the volatile parts.** "As of `{{YYYY-MM-DD}}`" on anything likely to change.
- **Verify on a cadence.** Every `{{30}}` days, or whenever a session trips on a wrong instruction, pick concrete claims (paths, tool names, people) and check them.
- **Fix at the source.** When the model works around a wrong instruction, don't just work around it — update the file in the same session.
- **Review changes like code.** These files shape every future session. Read the diff before committing.

---

## Worked example: trimming a project file

**Before (~280 lines):** project description, full folder tree, 12-step deploy procedure, brand tokens, a status section, a changelog, five general working preferences.

| Section | Moved to | Why |
|---|---|---|
| Folder tree | Deleted | The model can list folders |
| Deploy procedure | A `deploy` skill | Used in ~1 of 20 sessions |
| Brand tokens | `brand/design-system.md`, linked | Reference material, only for visual work |
| Status section | `STATUS.md`, linked | Changes daily |
| Changelog | Deleted (git log has it) | History, not instruction |
| Working preferences | Global `CLAUDE.md` | True in every project |

**After (~70 lines):** what the project is, read-first files, hard rules with reasons, settled decisions, three non-obvious paths.

---

## Next step

Go to `03-memory.md` — memory is where the content you just cut often wants to go, and where it shouldn't.
