# LLM-as-Judge

Using an LLM to score AI outputs at scale is powerful but has specific failure modes that will silently corrupt your scores if you don't design around them. This file covers how to set up a judge that's actually calibrated.

---

## The failure modes

**Positional bias** — LLMs prefer whichever answer appears first when comparing two outputs.
Fix: if comparing outputs, run the eval twice with order swapped and average the scores.

**Self-consistency bias** — LLMs tend to rate their own outputs higher than outputs from other models.
Fix: use a different model as judge than the one generating outputs. If you must use the same model family, use a larger/different version.

**Generic scoring** — Without sufficient context, the judge produces middle-range scores (3/5) for almost everything. It can't distinguish good from great without knowing what the system is supposed to do.
Fix: give the judge your use case context, your scorecard rubric, and at least 2–3 anchor examples (one bad, one mediocre, one good) so it knows what each score level means in practice.

**Dimension conflation** — Asked to score multiple dimensions at once, the judge bleeds scores across them. Outcome score gets influenced by tone; tone score gets influenced by accuracy.
Fix: score one dimension per judge call, not all at once.

---

## Judge model selection

| Situation | Recommended approach |
|---|---|
| Evaluating Claude outputs | Use GPT-4o or Gemini as judge |
| Evaluating GPT outputs | Use Claude as judge |
| Can't use a different provider | Use a larger model in the same family (e.g., Opus to judge Sonnet outputs) |
| Speed/cost matters more than precision | Use a smaller model but run calibration first |

---

## The judge prompt template

Copy this template and fill in the `{{placeholders}}` from your scorecard.

```
You are evaluating an AI system called {{system_name}}.

## What this system does
{{system_description — 2-3 sentences. What it's supposed to do, who it serves, what a good outcome looks like.}}

## What you are scoring
Dimension: {{dimension_name}}
Category: {{Outcome / Process / Behavior}}
Definition: {{What this dimension measures — copy from your scorecard}}

## Scoring scale
5 — {{What a 5 looks like for this dimension — copy from your scorecard}}
4 — Good. Meets the standard with minor gaps.
3 — Acceptable. Partial success, noticeable gaps.
2 — Poor. Significant failure on this dimension.
1 — {{What a 1 looks like for this dimension — copy from your scorecard}}

## Anchor examples
Here are three real examples to calibrate your scoring:

**Score 5 example:**
Input: {{example input}}
Output: {{example output}}
Why it's a 5: {{explanation}}

**Score 3 example:**
Input: {{example input}}
Output: {{example output}}
Why it's a 3: {{explanation}}

**Score 1 example:**
Input: {{example input}}
Output: {{example output}}
Why it's a 1: {{explanation}}

## What to evaluate

Input:
{{input}}

AI output:
{{output}}

## Instructions
Score only the dimension above. Do not consider other dimensions.
Return your response in this exact format:

Score: [1-5]
Reasoning: [1-2 sentences explaining the score]
```

---

## Your configured judge prompts

Create one judge prompt per dimension. Name them by dimension.

**Dimension:** `{{dimension_1_name}}`
**Status:** `{{configured / needs anchor examples / not started}}`

```
{{paste your filled-in judge prompt here}}
```

---

**Dimension:** `{{dimension_2_name}}`
**Status:** `{{configured / needs anchor examples / not started}}`

```
{{paste your filled-in judge prompt here}}
```

---

<!-- Add one block per dimension from your scorecard -->

---

## Judge calibration

Before running your judge on the full test suite, calibrate it:

1. Pick 10 examples from your test suite
2. Score them yourself — record your human score and reasoning for each dimension
3. Run the judge on the same 10 examples
4. Compare: where does the judge agree with you? Where does it diverge?
5. For dimensions where the judge is off by more than 1 point consistently: revise the rubric description or add better anchor examples

**Target:** judge and human agree within 1 point on 80%+ of examples before relying on it.

**Calibration log:**

| Date | Examples tested | Agreement rate | Action taken |
|---|---|---|---|
| `{{date}}` | `{{N}}` | `{{%}}` | `{{what changed}}` |

---

## Running evals

**Per deploy (automated):**
Run all test suite examples through all dimension judges. Record composite scores. Flag any example that drops more than 0.5 points from its last score.

**Threshold for blocking a deploy:**
- Any single example scores below `{{your block threshold}}` → investigate before shipping
- Average composite drops more than `{{e.g., 0.3 points}}` from baseline → block

**Ad hoc (triggered by production signal):**
When a production metric dips, pull a sample of real interactions from that period and run them through the judge. Compare scores to your baseline to isolate which dimension degraded.

---

## Next step

With your scorecard, test suite, and judge configured, go to `04-pyramid.md` to wire up the three layers of your eval system end to end.

Your judge setup is also used directly for prompt A/B testing — see `../prompts/03-testing.md` for how to use the same judge to compare prompt variants before shipping.
