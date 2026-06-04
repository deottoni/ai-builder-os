# Scorecard Design

The scorecard is the foundation of your eval system. Everything else — your test suite, your judge prompt, your production monitoring — is built on top of it.

A scorecard defines: what you measure, how you measure it, and how much each thing matters.

---

## The three dimension categories

Every AI system has the same three categories of things worth measuring. The weights shift by use case, but the categories don't.

**Outcome** — Did the user get what they needed?
This is always your highest-weighted dimension. It's the proxy for business impact. If the outcome is right, most other things can be improved. If the outcome is wrong, nothing else matters.

**Process** — Did the AI take the right path?
Tool use, escalation decisions, reasoning steps. Matters more for agentic systems where the path has consequences (wrong tool call = bad data, wrong escalation = lost customer). Lower weight for simpler generation tasks.

**Behavior** — Did it sound right and stay safe?
Tone, hallucination, policy compliance, brand voice. This is the floor, not the ceiling. Over-weighting behavior is the most common mistake — it's easy to spot and easy to score, so teams pile on here while under-measuring outcome.

---

## Your scorecard

Fill in the table below for your use case. Start with 3–5 dimensions. You can add more once you've run the first evals and see where signal is weak.

**Use case:** `{{use_case_name}}`
**System type:** `{{customer-facing agent / internal workflow / other}}`

| Dimension | Category | Weight | What "good" looks like | What "bad" looks like | Score scale |
|---|---|---|---|---|---|
| `{{dimension_1}}` | Outcome | `{{%}}` | `{{description}}` | `{{description}}` | 1–5 |
| `{{dimension_2}}` | Outcome | `{{%}}` | `{{description}}` | `{{description}}` | 1–5 |
| `{{dimension_3}}` | Process | `{{%}}` | `{{description}}` | `{{description}}` | 1–5 |
| `{{dimension_4}}` | Behavior | `{{%}}` | `{{description}}` | `{{description}}` | 1–5 |
| `{{dimension_5}}` | Behavior | `{{%}}` | `{{description}}` | `{{description}}` | 1–5 |

**Weights must sum to 100%.**

---

## Rubric design rules

**Be specific.** Vague dimensions produce inconsistent scores. "Quality" is not a dimension. "Did the AI correctly identify the customer's intent before taking action?" is a dimension.

**Define both ends of the scale.** A 5 and a 1 must be described in concrete terms. If your judge (human or LLM) can't tell a 3 from a 4, your rubric isn't specific enough.

**One thing per dimension.** If a dimension is doing two jobs, split it. "Tone and accuracy" should be two dimensions — they fail independently.

**Weight by business consequence.** Ask: if this dimension scores badly, what breaks? If the answer is "customer doesn't get what they need" or "we lose money" — high weight. If the answer is "it sounds a bit formal" — low weight.

---

## Score scale

Use 1–5 for all dimensions. Standardizing the scale makes aggregation clean and makes it easier to calibrate judges.

| Score | Meaning |
|---|---|
| 5 | Excellent — fully meets the standard for this dimension |
| 4 | Good — meets the standard with minor gaps |
| 3 | Acceptable — partial success, noticeable gaps |
| 2 | Poor — significant failure on this dimension |
| 1 | Unacceptable — complete failure, would damage trust or revenue |

---

## Composite score calculation

```
Composite score = Σ (dimension_score × dimension_weight)
```

Example with three dimensions:
- Customer outcome: score 4, weight 50% → 2.0
- Escalation decision: score 5, weight 30% → 1.5
- Tone: score 3, weight 20% → 0.6
- **Composite: 4.1 / 5.0**

---

## Pass/fail thresholds

Define these before you start scoring. Don't set them after seeing results.

| Threshold | Your value | Meaning |
|---|---|---|
| Pass (ship) | `{{e.g., ≥ 4.0}}` | Ready for production |
| Watch | `{{e.g., 3.0–3.9}}` | Ship with monitoring, investigate root cause |
| Block | `{{e.g., < 3.0}}` | Do not ship, return to iteration |
| Kill trigger | `{{e.g., any dimension ≤ 1.5}}` | Immediate rollback regardless of composite |

---

## Worked example: customer-facing scheduling agent

| Dimension | Category | Weight | Good (5) | Bad (1) |
|---|---|---|---|---|
| Customer got what they needed | Outcome | 45% | Appointment booked, question answered, or clear next step given | Customer left without resolution, wrong action taken |
| Correct intent identification | Process | 25% | AI identified the right goal before acting | AI acted on wrong assumption, required correction |
| Escalation decision | Process | 15% | Escalated when appropriate, handled autonomously when appropriate | Failed to escalate a situation that needed human, or escalated unnecessarily |
| Tone and brand voice | Behavior | 10% | Warm, clear, professional — matches brand | Robotic, confusing, or off-brand |
| No hallucination | Behavior | 5% | All factual claims accurate | Invented information, wrong hours/prices/policies |

Pass threshold: ≥ 4.0 | Kill trigger: Customer outcome ≤ 2.0 on any session

---

## Next step

Once your scorecard is filled in, go to `02-test-suite.md` to build your golden examples — the specific interactions you'll score against this rubric.
