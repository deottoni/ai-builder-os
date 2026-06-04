# Prompt Versioning

Git tracks what changed. Versioning tracks why it changed and whether it helped. Without that second layer, prompt history is a diff with no context — you can't learn from it and you can't roll back confidently.

Treat prompts like code: every meaningful change gets a version, a reason, and a result.

---

## What counts as a version bump

**Bump the version** when:
- You change the role definition or persona
- You add, remove, or reorder instructions
- You add or remove few-shot examples
- You change output format or constraints
- You add a negative constraint based on a failure you observed
- You change which context files are loaded

**Don't bump** for:
- Typo fixes
- Rephrasing that doesn't change meaning
- Formatting-only changes (whitespace, markdown style)

---

## Semantic versioning for prompts

Use `vMAJOR.MINOR` — two levels is enough.

| Change type | Version bump | Example |
|---|---|---|
| Structural change — new role, major restructure, new section | MAJOR | v1.0 → v2.0 |
| Behavioral change — new instruction, new constraint, new example | MINOR | v1.0 → v1.1 |

`v1.0` is always your first working version. Don't version drafts — version when it's in use.

---

## Where to track versions

Add a version block to the top of every skill or prompt file you want to track:

```yaml
---
version: v1.2
last_changed: YYYY-MM-DD
status: active  # active / deprecated / experimental
---
```

And maintain a changelog at the bottom of the file:

```markdown
## Changelog

### v1.2 — YYYY-MM-DD
**Changed:** Added negative constraint on Jira ticket surfacing
**Why:** Was surfacing closed tickets as blockers — OS was behind Jira reality
**Result:** Eliminated false blockers in daily brief. No regression on other outputs.

### v1.1 — YYYY-MM-DD
**Changed:** Added skip condition to OS health section
**Why:** Was generating filler content when nothing was stale
**Result:** Cleaner output, section only appears when there's something real

### v1.0 — YYYY-MM-DD
Initial version.
```

---

## Your prompt inventory

Track all active prompts/skills/agents here. This is your single source of truth for what's running and what version it's at.

| Prompt / Skill / Agent | Version | Status | Last changed | Notes |
|---|---|---|---|---|
| `{{skill_name}}` | `{{v1.0}}` | `{{active}}` | `{{date}}` | `{{notes}}` |

---

## The version log entry format

Every version bump gets one of these. Fill it in at the time of the change — not after the fact.

```markdown
### v[X.Y] — YYYY-MM-DD
**Changed:** [What specifically changed — one sentence]
**Why:** [What failure or observation prompted this — what was wrong before]
**Hypothesis:** [What you expect this change to do]
**Result:** [Fill in after testing — did it work? Any regressions?]
**Rolled back:** [Yes/No — if yes, why]
```

**Result is the most important field.** Fill it in after you test. If you never fill in Result, you have a changelog without learning.

---

## Rollback protocol

If a version makes things worse:

1. Revert the file to the previous version (git checkout is fine)
2. Update the version log: set `Rolled back: Yes` with the reason
3. Bump the version number to the next minor (don't reuse the old number)
4. Add a new entry explaining the rollback

Example:
```markdown
### v1.3 — 2026-06-10
**Changed:** Replaced few-shot examples with detailed format instructions
**Why:** Thought instructions would be more flexible than examples
**Hypothesis:** Easier to maintain, same output quality
**Result:** Output quality dropped — format was inconsistent across runs
**Rolled back:** Yes — examples outperform instructions for this output type.
Lesson: few-shot > instruction for format-sensitive outputs.

### v1.4 — 2026-06-10
Restored v1.2 state after v1.3 rollback. No functional change from v1.2.
```

---

## Deprecation

When a skill or prompt is replaced or retired:

1. Set `status: deprecated` in the frontmatter
2. Add a final changelog entry: what replaced it and why
3. Don't delete — keep deprecated prompts for reference

Old prompts are learning artifacts. A deprecated v1.0 often explains why v2.0 is designed the way it is.
