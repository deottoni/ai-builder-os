# AI Evals Framework

Most teams ship AI and "monitor it loosely." This framework gives you a systematic approach to knowing whether your AI is working — before and after launch, for customer-facing agents and internal workflows alike.

---

## The mental model

Evals answer three distinct questions. Most teams only answer one.

| Layer | Question | Method |
|---|---|---|
| **Correctness** | Did the AI produce the right output? | Scorecard + test suite |
| **Behavior** | Did the AI act the right way? | LLM-as-judge + human review |
| **Impact** | Did the AI move the metric? | Production signals + A/B |

A mature eval system connects all three — so you can trace a production regression back to a specific failure mode in your prompts, tools, or model.

---

## The eval pyramid

```
           /\
          /  \       Human review
         /    \      Deep dives, flagged cases, anomaly investigation
        /------\
       /        \    Automated evals
      /          \   Golden test suite, runs on every deploy, catches regressions
     /------------\
    /              \  Production signals
   /                \ Metrics, sampling, distribution monitoring — always running
  /________________\
```

**Bottom layer** — always on, low cost, high coverage. Tells you something is wrong.

**Middle layer** — runs on every deploy. Tells you if a change broke something before it hits users.

**Top layer** — expensive, high signal, triggered by anomalies. Tells you *why* something is wrong.

Most teams only have the bottom. The middle layer is what lets you move fast without breaking things.

---

## The two axes

**When:** offline (before ship, controlled) vs. online (after ship, real users)

**Who judges:** LLM-as-judge (scalable, needs calibration) vs. human (high signal, expensive) vs. deterministic (fast, only works for structured outputs)

You need all three judges at different layers of the pyramid.

---

## What's in this framework

| File | What it covers |
|---|---|
| `01-scorecard-design.md` | How to build a rubric for any use case |
| `02-test-suite.md` | Golden examples, coverage, and keeping it fresh |
| `03-llm-as-judge.md` | Setting up the judge correctly and avoiding its failure modes |
| `04-pyramid.md` | The three layers in detail — what to build and in what order |
| `profiles/customer-agent.md` | Framework applied to customer-facing AI agents |
| `profiles/internal-workflow.md` | Framework applied to internal Claude workflows and skills |

---

## How to use this

Open Claude Code in this folder. The `CLAUDE.md` will guide you through building your eval system for your specific use case — it knows what questions to ask and which files to fill in first.

If you prefer to start manually: read `01-scorecard-design.md` first. The scorecard is the foundation everything else builds on.
