# AI Builder OS

Practical systems for people who build with AI — not theory, not tutorials. Frameworks I built and use, made generic enough for anyone to run.

Each system is designed to be filled in for your use case. Open Claude Code in any framework folder — its `CLAUDE.md` will guide you through the setup.

---

## What's here

| Framework | What it is | Status |
|---|---|---|
| [`evals/`](evals/) | Scorecard design, test suites, LLM-as-judge, the eval pyramid | ✅ Available |
| [`prompts/`](prompts/) | Pattern library, versioning, A/B testing, one-off flow | ✅ Available |
| [`context/`](context/) | Context engineering — what's always loaded, what's remembered, what's isolated, when sessions end | ✅ Available |

The three answer one question together: **is what I built reliable?** Prompts are how each instruction is written, context is what surrounds it, evals tell you whether the whole thing works.

### Related, in separate repos

| Looking for | Go to |
|---|---|
| Ready-made agents — customer-facing and internal | [AI Agent Framework](https://github.com/deottoni/ai-agent-framework) |
| Deciding whether to build with AI, specs, cost and model trade-offs | [AI PM OS](https://github.com/deottoni/ai-pm-os) |
| Getting set up with Claude from zero | [Zero to Claude](https://github.com/deottoni/zero-to-claude) |

---

## How to use any framework

1. Navigate to the framework folder
2. Open Claude Code: `claude` in that folder
3. The `CLAUDE.md` will ask you the right questions and guide you through filling it in
4. Or: read the `README.md` first if you want the concept before the setup

These aren't templates you fill in once and forget. They're living systems — designed to improve as you use them.

---

## Who this is for

Anyone building seriously with AI: engineers, PMs, founders, solo builders. The curve is steeper for non-technical builders but the frameworks work regardless — the concepts are the same, the implementation varies by how deep you go.

---

## Built by

Andre Ottoni — Staff PM leading AI Labs. Previously shipped AI agents from 0 to thousands of paying customers at Housecall Pro (+15pp lead conversion, 90%+ same-call activation). Now running AI product at Practice Better.

[andreottoni.com](https://andreottoni.com)
