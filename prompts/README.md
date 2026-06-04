# Prompt Engineering System

Prompt engineering is not a skill — it's a system. Most people write prompts. This framework helps you engineer them: patterns you reach for deliberately, versions you track with reasoning, changes you test before shipping.

---

## The three layers

**Architecture** — how you structure a prompt. The techniques and patterns that make prompts reliable vs. brittle.

**Versioning** — treating prompts like code. What changed, why, what we expected. Without this, improvements are invisible and regressions are mysteries.

**Testing** — knowing if a change made things better. Prompt A/B testing is the offline eval phase — same test suite, same judge, prompt variant as the variable.

These three layers connect. You can't test what you don't version. You can't version what you don't understand architecturally.

---

## How prompt testing fits into evals

```
PROMPT CHANGE
     ↓
Run both versions against eval test suite  ←── evals/02-test-suite.md
     ↓
Score with LLM judge                       ←── evals/03-llm-as-judge.md
     ↓
Higher composite score wins
     ↓
Document in version log → ship → monitor with production signals
                                           ←── evals/04-pyramid.md Layer 1
```

Prompt testing belongs in **pre-ship (offline evals)**. After you ship the winner, the eval pyramid's online layer monitors it in production. The two frameworks share the same test suite and judge — you build them once, use them for both.

---

## What's in this framework

| File | What it covers |
|---|---|
| `01-pattern-library.md` | Named techniques with when to use each + worked examples |
| `02-versioning.md` | Semantic versioning for prompts/skills, change logs, rollback |
| `03-testing.md` | A/B testing prompt variants using your eval infrastructure |
| `04-one-off-flow.md` | Systematized flow for generating prompts via meta-prompting |
| `profiles/system-prompt.md` | Applied patterns for CLAUDE.md / skill architecture |
| `profiles/task-prompt.md` | Applied patterns for one-off / session prompts |

---

## How to use this

Open Claude Code in this folder. The `CLAUDE.md` will guide you through auditing your existing prompts and building your versioning and testing system.

Start with `01-pattern-library.md` — knowing which patterns you're already using (and which you're missing) is the fastest way to improve.
