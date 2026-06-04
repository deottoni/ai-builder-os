# The Eval Pyramid

Three layers. Each answers a different question. Each requires a different investment.

```
           /\
          /  \       LAYER 3: Human review
         /    \      Why is it failing?
        /------\
       /        \    LAYER 2: Automated evals
      /          \   Did something break?
     /------------\
    /              \  LAYER 1: Production signals
   /                \ Is something wrong?
  /________________\
```

Build bottom-up. Most teams skip layer 2. That's the one that makes the difference.

---

## Layer 1 — Production signals

**What it answers:** Is something wrong right now?

**How it works:** Metrics and sampling running continuously in production. You're not scoring outputs here — you're watching aggregate signals that indicate the system is degrading.

**What to track:**

| Signal | What it tells you |
|---|---|
| Primary success metric | Whether the AI is delivering business value (conversion, completion, resolution rate) |
| Escalation rate | If it's climbing, the system is failing to handle cases it should |
| User override/correction rate | Users editing or redoing the AI's work |
| Latency p95 | Experience degradation, often precedes quality degradation |
| Error/fallback rate | Tool failures, timeouts, empty outputs |

**Sampling:** Pull a random sample of interactions daily or weekly. Score them manually or with the judge. Track average score over time. A dip here triggers layer 3.

**Your Layer 1 setup:**

| Signal | Where it's tracked | Alert threshold | Current baseline |
|---|---|---|---|
| `{{metric_1}}` | `{{tool/dashboard}}` | `{{threshold}}` | `{{value}}` |
| `{{metric_2}}` | `{{tool/dashboard}}` | `{{threshold}}` | `{{value}}` |
| Escalation rate | `{{tool/dashboard}}` | `{{threshold}}` | `{{value}}` |
| Weekly sample score | Manual / judge | `{{threshold}}` | `{{value}}` |

**Sample cadence:** `{{daily / weekly / on-demand}}`
**Sample size:** `{{N interactions per review}}`

---

## Layer 2 — Automated evals

**What it answers:** Did a recent change break something?

**How it works:** Run your golden test suite through your judge automatically whenever something changes — prompt update, model change, tool modification, new context added. Scores are compared to baseline. Any regression blocks the change.

This is the layer most teams skip. Without it, you only find regressions after users hit them.

**Trigger conditions — run automated evals when:**

- [ ] Prompt changed (any file in the system prompt chain)
- [ ] Model version updated
- [ ] Tool definitions changed
- [ ] New context or knowledge added
- [ ] Weekly scheduled run (catches silent drift)

**Your automated eval setup:**

| Trigger | Suite to run | Pass threshold | Blocking? |
|---|---|---|---|
| Prompt change | Full suite | `{{threshold}}` | Yes |
| Model update | Full suite | `{{threshold}}` | Yes |
| Tool change | Relevant subset | `{{threshold}}` | Yes |
| Weekly scheduled | Full suite | `{{threshold}}` | No — review only |

**Baseline scores** (set these after your first calibrated run):

| Test example | Composite baseline | Per-dimension baselines |
|---|---|---|
| `{{example_1}}` | `{{score}}` | `{{dim1: score, dim2: score}}` |
| `{{example_2}}` | `{{score}}` | `{{dim1: score, dim2: score}}` |

**Regression threshold:** Flag any example that drops `{{e.g., 0.5 points}}` from baseline.

---

## Layer 3 — Human review

**What it answers:** Why is it failing, and what specifically needs to change?

**How it works:** You or a team member reviews specific interactions in detail. Not random sampling — triggered by an anomaly in layers 1 or 2. The goal is root cause, not score.

**Trigger conditions:**
- Layer 1 metric drops below alert threshold
- Layer 2 automated eval flags a regression
- A user complaint or trust incident
- Periodic deep dive (monthly recommended even without anomalies)

**Root cause categories:** When you find a failure in human review, classify it:

| Root cause | Fix |
|---|---|
| Prompt gap | The system prompt doesn't handle this case — add instruction |
| Tool failure | A tool returned wrong data or failed silently — fix the tool or add error handling |
| Model limitation | The model can't handle this reliably at any prompt — consider model change or scope restriction |
| Context missing | The AI lacked information it needed — add retrieval or inject context |
| Edge case | One-off failure, not systematic — add to test suite, monitor for recurrence |
| Scope issue | The AI tried to handle something it shouldn't — tighten the guardrails |

**Human review log:**

| Date | Triggered by | Interactions reviewed | Root causes found | Actions taken |
|---|---|---|---|---|
| `{{date}}` | `{{layer 1 / layer 2 / incident}}` | `{{N}}` | `{{list}}` | `{{list}}` |

---

## Minimum viable pyramid

If you're just starting and don't have capacity to build all three layers, this is the order:

1. **Layer 1 first** — Define your production metrics and start tracking. Even manual weekly sampling counts.
2. **Layer 2 second** — Build 10 golden examples and a judge prompt. Run manually before any prompt change. Automate later.
3. **Layer 3 third** — You're already doing this informally. Formalize the root cause classification so fixes are systematic.

Don't wait for all three to be perfect before shipping. A Layer 1 only system with a committed weekly review is better than no system at all.

---

## Your pyramid status

| Layer | Status | What's missing |
|---|---|---|
| Layer 1 — Production signals | `{{not started / partial / active}}` | `{{gaps}}` |
| Layer 2 — Automated evals | `{{not started / partial / active}}` | `{{gaps}}` |
| Layer 3 — Human review | `{{not started / partial / active}}` | `{{gaps}}` |
