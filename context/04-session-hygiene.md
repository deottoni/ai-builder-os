# Session Hygiene

Every turn in a session re-processes the whole conversation. A session that started on a bug fix and drifted through a migration, a doc rewrite, and a brainstorm is paying for all of it on every message — and the model is weighing old, unrelated history against the task in front of it.

Session hygiene is two habits: **start fresh when the task changes**, and **make sure nothing important lives only in the transcript.**

---

## When to start a fresh session

| Situation | Fresh session? | Why |
|---|---|---|
| Revising the same artifact, follow-up questions on the same thread | No | The history *is* the context |
| More feedback on work still in progress | No | Same |
| A new, independent task — different files, different concern | **Yes** | Old history is noise and cost |
| Switching client, customer, or tenant | **Always** | Boundary, not preference (`05-boundaries.md`) |
| The session has been compacted/summarized several times | Usually | Summaries lose detail; a clean start from good notes beats a lossy summary |
| The model keeps referring to an earlier, abandoned approach | Yes | The old approach is still in context, pulling on decisions |

The test: **would a new session, given only the project's notes, do this task as well as this one?** If yes, switch. If no, the notes aren't good enough yet — fix that first.

---

## The handoff check

Before switching, check the durable notes for the *next* task — not the current one. Look specifically for things decided in this session that never got written down:

- [ ] **Decisions** — "we're using X, not Y" — and the reason
- [ ] **Rejected approaches** — what was tried and why it didn't work, so the next session doesn't retry it
- [ ] **Patterns established** — a visual style, a naming convention, a tone that got approved
- [ ] **Open questions** — what's still undecided and who decides it
- [ ] **Where status lives** — the file a fresh session should read first

Name the gaps concretely ("the decision to keep the old copy for now isn't written anywhere"), not vaguely ("notes might be incomplete"). Then close them before switching.

---

## Notes are the source of truth, not the transcript

A transcript is a terrible place for a decision to live: it's long, it gets summarized, it disappears when the session ends, and nobody searches it.

| Kind of thing | Durable home |
|---|---|
| How to work in this project | Project instruction file |
| What's done, what's next | Status file (e.g., `STATUS.md`, `ROLLOUT.md`, a plan file) |
| Why something is the way it is | Settled-decisions table, or a commit message |
| Facts about the person or ongoing context | Memory (`03-memory.md`) |
| The work itself | The repo |

**At the end of meaningful work, update the status file in the same session.** It takes a minute now and saves the next session from reconstructing it.

---

## Long sessions

Sometimes one long session is right — a migration, a multi-step cleanup, a guided setup. Keep them healthy:

- **One task, many steps** is fine. **Many tasks** is the problem.
- **Write as you go.** After each completed step, the result goes somewhere durable — a commit, a status line — not just into the chat.
- **Don't re-litigate.** Once a decision is made, it's made. Re-deriving it from scratch wastes the context the session has built up.
- **Leave a resume point.** If the session might end mid-task, the status file says exactly where it stopped and what the next step is.

---

## Your session rules

| Rule | Your choice |
|---|---|
| Who flags a task switch | `{{the AI proactively / the user / both}}` |
| What counts as a switch | `{{different project, different concern, different client…}}` |
| Handoff check required before switching? | `{{yes / no}}` |
| Status file per project | `{{name and location}}` |
| Hard switch triggers | `{{e.g., any change of client — no exceptions}}` |

A rule worth making always-on (global instruction file):

```markdown
## Task-switching: prompt to start fresh

When a request reads as a new, independent task — different files or concern,
not a continuation — say so and suggest a fresh session, with the reason.
Before suggesting it, check the notes for the NEW task: name any decisions,
patterns, or rejected approaches from this session that aren't written down
yet, and offer to add them first. Never make switching mandatory.
```

---

## Worked example: one session, three tasks

A session started as "delete some leftover files", moved to "commit changes across two repos", then "migrate a Drive folder to a new account", then "restructure a framework repo."

| Task | Same session? | What made it work |
|---|---|---|
| Cleanup → commits | Fine | Both part of the same audit plan, worked item by item |
| Drive migration | Borderline | Scoped tightly; the decision (new owner, old copy kept for now) went into the storage playbook and memory before moving on |
| Framework restructure | Better as fresh | New concern, new repo — a good point to switch, after checking the repo's notes captured the scope decision |

---

## Next step

Go to `05-boundaries.md`.
