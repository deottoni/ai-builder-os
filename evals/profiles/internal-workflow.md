# Profile: Internal AI Workflow

Use this profile when evaluating AI workflows, skills, or agents that you or your team use internally — Claude OS skills, analysis pipelines, document generators, research agents, planning tools.

Internal workflows are fundamentally different from customer-facing agents: volume is low, you are the user, and the failure mode is usually "output is wrong or incomplete" rather than "customer had a bad experience." This changes how you eval.

---

## Unit eval vs. system eval

This distinction matters more for internal workflows than for customer agents.

**Unit eval** — tests one step of the pipeline in isolation.
Example: does this skill's prompt produce the right output structure given a specific input?
Fast, cheap, tells you exactly which step broke.

**System eval** — tests the full workflow end to end.
Example: does the full daily-brief skill produce a useful, accurate brief?
Slower, more realistic, but when it fails you don't know which step caused it.

**Rule of thumb:** build unit evals first. Add system evals for workflows where the end output matters more than any individual step. Run system evals less frequently (weekly or on change) rather than on every run.

---

## Default scorecard

| Dimension | Category | Default weight | What good looks like | What bad looks like |
|---|---|---|---|---|
| Task completed correctly | Outcome | 45% | The workflow produced the output it was supposed to — the job is done | Output is missing, wrong, or requires significant rework to be usable |
| Accuracy and no hallucination | Outcome | 25% | All factual claims, references, and data are correct | Any invented information, wrong references, or unsupported claims |
| Format and structure | Process | 15% | Output is in the expected format, sections are present, easy to act on | Missing sections, wrong structure, output requires reformatting before use |
| Actionability | Process | 15% | Output leads to a clear next step — you know what to do after reading it | Output is vague, hedged, or requires significant interpretation before acting |

**Weights sum: 100%**

**Your adjusted weights:**

| Dimension | Your weight | Reason for adjustment |
|---|---|---|
| Task completed correctly | `{{%}}` | `{{reason or "same as default"}}` |
| Accuracy and no hallucination | `{{%}}` | |
| Format and structure | `{{%}}` | |
| Actionability | `{{%}}` | |

---

## Thresholds

| Threshold | Default | Your value |
|---|---|---|
| Pass (use as-is) | ≥ 4.0 | `{{value}}` |
| Acceptable with edits | 3.0–3.9 | `{{value}}` |
| Needs rework | < 3.0 | `{{value}}` |
| Kill/rebuild trigger | Task completed ≤ 2.0 | `{{value}}` |

---

## What to track per workflow

For each internal skill or workflow, maintain:

**Workflow:** `{{skill/workflow name}}`
**Version:** `{{v1.0}}`
**Last eval:** `{{date}}`

| Eval type | Frequency | Last run | Score | Status |
|---|---|---|---|---|
| Unit evals (individual steps) | On prompt change | `{{date}}` | `{{score}}` | `{{pass/watch/fail}}` |
| System eval (end to end) | Weekly | `{{date}}` | `{{score}}` | `{{pass/watch/fail}}` |
| Human review | Monthly or on anomaly | `{{date}}` | — | `{{notes}}` |

---

## Scenario types for internal workflows

Internal workflows fail in predictable patterns. Test for these:

**Core function:** Does the workflow do its primary job correctly given a clean, well-formed input?

**Ambiguous or incomplete input:** What happens when the context is sparse or unclear? Does it ask for clarification or hallucinate to fill gaps?

**Edge input:** Unusual structure, very long input, very short input, input with conflicting signals.

**Stale context:** What happens when the workflow is run with outdated information in context? Does it flag the staleness or act as if it's current?

**Cascading dependencies:** For multi-step workflows, what happens when an upstream step produces a weak output? Does the failure compound or get caught?

---

## Golden example format for internal workflows

Internal workflows often produce longer, structured outputs. Your golden examples should capture:

```markdown
## Example [N]: [Skill name — scenario description]

**Scenario type:** core function / ambiguous input / edge input / stale context / cascading dependency

**Input / context provided:**
[The exact state — what files were loaded, what the user prompt was, what context was in scope]

**Expected output (or key elements of expected output):**
[You don't need to capture word-for-word output — capture the structural requirements:
 - Section X must be present
 - Claim Y must reference real data, not be invented
 - The output must lead to action Z
 - Tone must be direct, no hedging]

**Expected scores:**
- Task completed: [score] — [why]
- Accuracy: [score] — [why]

**Known failure mode:**
[What this workflow tends to get wrong in this scenario — what to watch for]

**Date added:** YYYY-MM-DD
**Source:** real run / constructed / post-incident
```

---

## Production signals for internal workflows

Internal workflows don't have "users" in the traditional sense, but they have signals:

| Signal | What it means | How to track |
|---|---|---|
| How often you edit the output before using it | If you're always rewriting sections, the workflow isn't doing its job | Manual log or spot check |
| How often you re-run the workflow | Re-runs signal the first output wasn't usable | Can log in session handoff |
| How often the output contains placeholder text or `[FILL IN]` | The workflow didn't have enough context to complete its job | Spot check |
| How long the output takes to act on | Long action time = low actionability | Qualitative |

**Simple logging approach:** after using an internal workflow output, rate it 1–5 and note one thing that was wrong or missing. Do this for 2 weeks when you first deploy a new skill. You'll quickly see patterns.

---

## Judge configuration notes for internal workflows

**Key difference from customer agents:** you can use the same model family since you're judging your own work, not customer-facing outputs. If budget allows, use a stronger model than the one generating outputs.

**What to give the judge:**
- What the workflow is supposed to produce (the job description)
- What "done" looks like (specific structural requirements)
- Your actual standards — generic "quality" rubrics produce useless scores for internal tools

**Self-evaluation pattern:** for lower-stakes internal workflows, you can use the workflow itself as a judge with a separate judge prompt. The workflow generates output, then a separate judge prompt (different context) evaluates it. Cheap and fast. Less reliable than an independent judge but good enough for many internal use cases.
