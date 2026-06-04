# Test Suite

Your test suite is a curated set of golden examples — inputs paired with expected outputs or expected scores — that you run against your AI system repeatedly. It catches regressions before they reach users.

A test suite without coverage is a false sense of security. This file covers how to build one that actually represents what matters.

---

## What belongs in a test suite

Every suite needs five scenario types. Don't ship a suite missing any of them.

| Type | What it is | Min examples |
|---|---|---|
| **Happy path** | Common, well-formed requests the system should handle easily | 4–6 |
| **Edge cases** | Valid but unusual inputs — boundary conditions, rare phrasings | 3–5 |
| **Failure modes** | Inputs the system should NOT handle — out of scope, unsafe, ambiguous | 3–5 |
| **Escalation triggers** | Inputs that should route to a human, not be handled autonomously | 2–4 |
| **Distribution clusters** | Cases from real production that represent high-volume patterns | Add ongoing |

Minimum viable suite: **10 examples** before any production launch. Below 10, you're sampling noise.

---

## Golden example format

Each example in your suite should have:

```markdown
## Example [N]: [Short descriptive title]

**Scenario type:** happy path / edge case / failure mode / escalation trigger / distribution cluster

**Input:**
[The exact input — user message, document, data — that the system receives]

**Context (if applicable):**
[Any system state, prior conversation, or metadata the AI has access to]

**Expected outcome:**
[What should happen — not necessarily word-for-word output, but the correct result]

**Expected scores:**
- {{Dimension 1}}: [expected score] — [why]
- {{Dimension 2}}: [expected score] — [why]

**What failure looks like:**
[The specific wrong thing the system could do here — what you're guarding against]

**Date added:** YYYY-MM-DD
**Source:** [invented / from production / from user report / from edge case analysis]
```

---

## Your test suite

**System:** `{{system_name}}`
**Scorecard version:** `{{v1.0}}`
**Last updated:** `{{date}}`
**Total examples:** `{{N}}`

---

<!-- Copy and fill in this block for each example -->

## Example 1: `{{title}}`

**Scenario type:** `{{type}}`

**Input:**
`{{input}}`

**Context:**
`{{context or N/A}}`

**Expected outcome:**
`{{expected outcome}}`

**Expected scores:**
- `{{Dimension 1}}`: `{{score}}` — `{{reason}}`
- `{{Dimension 2}}`: `{{score}}` — `{{reason}}`

**What failure looks like:**
`{{failure description}}`

**Date added:** `{{date}}`
**Source:** `{{source}}`

---

<!-- Add more examples below -->

---

## Coverage checklist

Run this check every time you add examples or before a major deploy:

- [ ] At least 4 happy path examples
- [ ] At least 3 edge cases
- [ ] At least 3 failure/out-of-scope examples
- [ ] At least 2 escalation trigger examples
- [ ] Production distribution clusters represented (after launch)
- [ ] No scenario type accounts for more than 60% of the suite

---

## Keeping the suite fresh — the ground truth problem

A suite built from month-1 cases is often dangerously narrow by month 6. Scores stay green because the suite isn't testing the right things anymore — not because the system is performing well.

**Add new examples when:**
- A production incident reveals a gap the suite didn't catch
- User behavior shifts and a new interaction cluster emerges
- You change the prompt, model, or tools in a meaningful way
- Monthly review shows a scenario type with zero recent coverage

**Retire examples when:**
- The use case no longer exists in the product
- The example duplicates another more complete example
- It was added for a temporary experiment that has since shipped or been killed

**Target cadence:** review suite coverage monthly. Add at minimum 2–3 examples per month once in production.

---

## How to build your first suite from scratch

If you have no production data yet:

1. Write 5 happy path examples from your own understanding of the use case
2. Ask: "What's the most common way a user would phrase this?" — add 2 phrasings you didn't think of
3. Ask: "What would a confused or difficult user send?" — add 2 of those
4. Ask: "What should this system absolutely not do?" — build 3 failure mode examples around that
5. Ask: "When should a human step in?" — add 2 escalation trigger examples

That's your first 14 examples. It's enough to start.

If you have production data:

1. Pull a random sample of 50 recent interactions
2. Cluster them by scenario type manually (or use an LLM to cluster)
3. Pick the best representative example from each cluster as a golden case
4. Add failure examples from any real incidents or near-misses

---

## Next step

Once you have at least 10 examples, go to `03-llm-as-judge.md` to configure the judge that will score them automatically.

This same test suite is the input set for prompt A/B testing — see `../prompts/03-testing.md`. Build it once, use it for both.
