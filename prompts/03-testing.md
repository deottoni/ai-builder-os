# Prompt A/B Testing

Prompt testing is how you know a change made things better — not just different. Without it, you're iterating by feel. With it, you have a measurable before/after that compounds into a systematically better system over time.

Prompt A/B testing belongs in the **pre-ship phase** — it's offline evaluation with prompt variant as the variable. After you've tested and picked a winner, ship it, then monitor with production signals (Layer 1 of the eval pyramid).

---

## How it connects to evals

You don't need separate infrastructure for prompt testing. You use your eval system:

```
PROMPT CHANGE HYPOTHESIS
         ↓
Create variant B (keep variant A as control)
         ↓
Run both against your test suite          ←── evals/02-test-suite.md
         ↓
Score both with your LLM judge            ←── evals/03-llm-as-judge.md
         ↓
Compare composite scores
         ↓
Ship the winner → monitor in production   ←── evals/04-pyramid.md Layer 1
         ↓
Log result in version log                 ←── prompts/02-versioning.md
```

Same test suite. Same judge. Prompt variant is the only variable. This is exactly what you'd run in LangSmith — the framework is just self-contained.

---

## The testing workflow

### Step 1: Write a hypothesis

Before creating a variant, write a hypothesis. This forces clarity on what you're changing and why.

```markdown
**Hypothesis:** If I [specific change to the prompt], then [specific dimension of the scorecard]
will [direction] because [mechanism].

**What I'm changing:** [Exact change — one thing at a time]
**Why I think it will help:** [Evidence — failure I observed, pattern that should work, prior result]
**What I'm NOT changing:** [Everything else — isolate the variable]
```

**One change at a time.** If you change the role definition AND add few-shot examples, you won't know which one helped. Test them separately.

---

### Step 2: Create the variant

Duplicate the prompt file. Name it clearly:

```
skill.md          ← variant A (current / control)
skill-v2-test.md  ← variant B (candidate)
```

Make exactly the change described in your hypothesis. Nothing else.

---

### Step 3: Run both against the test suite

Run every test case in your suite through both variants. Record the raw outputs.

If you have many test cases, prioritize:
1. The scenario type most relevant to the change (if you changed escalation logic, weight escalation trigger cases)
2. Regression cases — scenarios where the current version works well, to confirm you haven't broken them

**Minimum test run:** 10 cases. Fewer than 10 and you're sampling noise.

---

### Step 4: Score with the judge

Run the judge on both sets of outputs. For each test case:

| Test case | Variant A score | Variant B score | Delta |
|---|---|---|---|
| `{{case_1}}` | `{{score}}` | `{{score}}` | `{{+/-}}` |
| `{{case_2}}` | | | |

Calculate average composite score for each variant across all test cases.

---

### Step 5: Decide

| Result | Decision |
|---|---|
| Variant B composite ≥ 0.3 higher than A, no regressions | Ship variant B |
| Variant B composite 0.1–0.3 higher, no regressions | Ship variant B, monitor closely |
| Variant B roughly equal to A | Your hypothesis was wrong — don't ship, learn from it |
| Variant B higher overall but regression on specific scenario type | Investigate before shipping |
| Variant A still wins | Rollback hypothesis. Why did it fail? Update your model. |

**Regression threshold:** if any individual test case drops by more than 0.5 points, investigate before shipping regardless of overall score.

---

### Step 6: Log the result

Update the version log in `02-versioning.md` with the result. The **Result** field is mandatory — this is where the learning lives.

```markdown
### v1.3 — YYYY-MM-DD
**Changed:** Added two few-shot examples for output format
**Why:** Output format was inconsistent across runs — especially on edge case inputs
**Hypothesis:** Examples will produce more consistent structure than instructions
**Result:** Composite score improved 0.4 points (3.8 → 4.2). Format consistency up significantly.
  Slight regression on very short inputs — added a skip condition to handle.
**Rolled back:** No
```

---

## Your test log

Track all prompt tests here. A test is not complete until Result is filled in.

| Date | Prompt/skill | Hypothesis | Variant A score | Variant B score | Decision | Result |
|---|---|---|---|---|---|---|
| `{{date}}` | `{{skill}}` | `{{hypothesis}}` | `{{score}}` | `{{score}}` | `{{ship/rollback/inconclusive}}` | `{{what you learned}}` |

---

## Common failure modes in prompt testing

**Testing too many things at once.**
You changed the role, added examples, and rewrote the output format. Variant B wins. You don't know why. Next change, you can't build on the insight.
Fix: one change per test.

**Test suite doesn't cover the change.**
You changed escalation logic but your test suite has no escalation trigger cases. Variant B scores the same. You ship it. It breaks in production.
Fix: before testing a change, confirm your test suite has cases that exercise exactly what you changed. Add them if not.

**Not testing regressions.**
You only ran the new test cases you added for this change. Variant B looks great. You didn't run the full existing suite. Production breaks on a scenario you weren't thinking about.
Fix: always run the full test suite, not just new cases.

**Declaring a winner too fast.**
Variant B scores 0.1 points higher across 5 test cases. You call it a win.
Fix: 0.1 points across 5 cases is noise. Require at least 0.3 point improvement across 10+ cases to declare a winner with confidence.

---

## Running tests without dedicated tooling

You don't need LangSmith or a dedicated eval platform to run this. You can do it manually:

1. Open two Claude sessions side by side
2. Paste variant A in one, variant B in the other
3. Run each test case in both sessions
4. Copy outputs into a comparison doc
5. Run the judge prompt on each output
6. Score and compare

It's slower, but it works. Once you're running tests weekly, invest in tooling. Until then, manual is fine.

**With LangSmith or similar:** set up a dataset from your test suite, run both prompt variants as separate chains, compare scoring in the eval view. Same logic, automated execution.
