# Boundaries

Every other layer in this framework is about getting the right context in. This one is about keeping the wrong context out.

If your AI can reach material from more than one client, customer, or tenant, boundaries are your highest-priority context problem. The other layers cost quality and money when they fail. A boundary failure costs trust — and it can't be undone. Once client A's pricing has been in a session drafting client B's proposal, you can't prove it didn't shape the result.

---

## Where boundaries matter

| Setup | The boundary | Typical leak |
|---|---|---|
| Consultant / agency using one AI setup for several clients | Client ↔ client | A search across all client folders surfaces another client's file; "what we did for X" carried into Y's deliverable |
| Deployed agent serving many customers | Customer ↔ customer | Retrieval returns another customer's record; conversation memory shared across users |
| Personal setup mixing work and personal | Employer ↔ personal ↔ side projects | Personal finances in a work session; employer material in a public repo |
| Team workspace | Team ↔ team, or role ↔ role | Restricted docs reachable from a general assistant |

---

## The rules

**1. One boundary-holder per session.** A session works for one client (one customer, one tenant). Switching means a new session — not a preference, a rule (`04-session-hygiene.md`).

**2. Scope every read.** Searches, listings, and file reads stay inside the active boundary plus explicitly generic, boundary-free places (shared templates, a generic toolbox). Never search the parent folder that contains every client.

**3. Treat shared places as dangerous.** Some places hold material from every boundary by nature: plan files, memory, scratch folders, downloads, a shared drive. Before opening anything there, confirm it belongs to the active boundary — filter by name (`grep -l "<client>"`) and open only the matches. Never open a file just to find out whose it is.

**4. Never carry content across.** No names, decisions, wording, designs, data, or prices from one boundary in another's work. Reusable patterns are extracted into a generic place, stripped of every identifying detail, and only from there reused.

**5. Tools that cross boundaries stay out.** Any skill, agent, or automation that walks many folders (an audit, a search-everything tool, a scheduled reminder that scans projects) is disabled inside boundary-scoped sessions.

**6. Keep boundary data out of permanent stores.** Git keeps every version forever — honoring a deletion request or a contract's destroy-at-end clause would mean rewriting history. Client data lives in per-client storage you can delete, not in a repo.

---

## When something leaks

It will happen eventually — a search a bit too wide, a shared file opened before checking.

1. **Say so, plainly.** "I opened a file that belongs to another client." No quiet workarounds.
2. **Don't use any of it.** Not as inspiration, not as a "pattern".
3. **Assess.** Did it reach an output (a draft, a commit, a message)? If yes, that output gets fixed before it goes anywhere.
4. **Recommend a fresh session** if the leaked material could influence the rest of the work.
5. **Fix the cause.** Which rule would have prevented it? Tighten that rule in the instruction file.

---

## Enforcement levels

Written rules are the floor. Stronger enforcement is better where the stakes justify it.

| Level | Mechanism | Strength |
|---|---|---|
| 1 | Written rule in the global instruction file | Relies on the model following it |
| 2 | Per-boundary folders + sessions started inside them | Natural scoping; reads outside are visible and deliberate |
| 3 | Tooling disabled by location (e.g., cross-project skills off in client folders) | Removes the most common leak path |
| 4 | Separate accounts / OS users / tenants per client | The AI physically can't reach other boundaries |
| 5 | For deployed agents: per-customer retrieval filters and memory keyed by customer ID, enforced in code | Required for any multi-customer product |

**Your setup:**

| Boundary | Current level | Target level | Gap |
|---|---|---|---|
| `{{e.g., client ↔ client}}` | `{{1–5}}` | `{{1–5}}` | `{{what's missing}}` |

---

## A global rule you can adapt

```markdown
## Clients: one client per context, never mixed

Each client folder is a sealed context. A session works on one client.

- Stay inside the active client's folder. Never read, search, list, or summarize
  another client's folder. Scope searches to that folder plus generic repos.
- Shared places (plans, memory, scratch, downloads, drives) hold every client's
  files. Filter by client name before opening; never open a file to find out whose it is.
- If another client's material comes into context by accident, say so, don't use it,
  and suggest a fresh session.
- Never carry names, decisions, wording, designs, data, or prices across clients.
  Reusable patterns go to the generic repo first, stripped of client detail.
- Switching client = new session. No exceptions.
```

---

## Worked example: closing a boundary gap

**Finding (from the inventory):** one Claude Code setup used for two clients. Per-client folders existed, but a scheduled "repo health" reminder offered to scan all projects at the start of *every* session — including sessions started inside a client folder.

| Gap | Fix | Level |
|---|---|---|
| Cross-project skill offered in client sessions | Reminder logic skips entirely when the session starts inside the clients folder | 3 |
| No rule about shared places | Added the "filter by client name before opening" rule | 1 |
| Client session leftovers in a shared transcripts folder | Deleted by exact path, without opening them | — |
| A client-specific tool sitting in the generic toolbox repo | Moved into that client's own folder, out of git | 2 |

---

## Next step

Fill in your profile in `profiles/` as the reference document for your setup.
