# Context Engineering Framework

Prompts get the attention. Context does most of the work. The same model with the same prompt behaves like a different system depending on what else is in its window: which instructions are always loaded, what it remembers, what it pulls in on demand, and what it is never allowed to see.

This framework helps you design that deliberately — for your own AI setup (Claude Code, a personal AI OS) and for agents you deploy to other people.

---

## The mental model

Context engineering answers four questions. Most setups only answer the first, and only by accident.

| Question | Layer | Failure when it's missing |
|---|---|---|
| **What does the model always know?** | Always-on instructions (system prompt, `CLAUDE.md`) | Re-explaining the same rules every session, or an instruction file so bloated nothing in it gets followed |
| **What does it pull in only when needed?** | On-demand context (skills, files, retrieval, tools) | Everything loaded "just in case" — slow, expensive, diluted attention |
| **What does it carry between sessions?** | Persistent memory | Re-deriving settled decisions, or stale memories treated as fact |
| **What must it never see together?** | Boundaries | One customer's or client's data surfacing in another's work |

And one question about time:

| Question | Layer | Failure when it's missing |
|---|---|---|
| **When does a session end?** | Session hygiene | One long session sprawling across unrelated tasks — expensive, noisy, decisions living only in a transcript |

---

## The context stack

```
   ┌──────────────────────────────┐
   │  Boundaries                  │   what never enters — wraps everything below
   │  ┌────────────────────────┐  │
   │  │  Session               │  │   this conversation: the task, files read, tool output
   │  ├────────────────────────┤  │
   │  │  On-demand             │  │   skills, docs, retrieval — loaded when relevant
   │  ├────────────────────────┤  │
   │  │  Memory                │  │   facts carried across sessions — small, verified
   │  ├────────────────────────┤  │
   │  │  Always-on             │  │   instructions loaded every time — smallest, most stable
   │  └────────────────────────┘  │
   └──────────────────────────────┘
```

**The core rule:** push everything as far *up* the stack as it can go. Always-on is the most expensive real estate you have — every token there is paid for in every session and competes with everything else for attention. Something belongs in always-on only if it's needed in nearly every session *and* the model can't find it on its own.

---

## How context fits with prompts and evals

```
prompts/   → how a single instruction is written
context/   → what surrounds it, and when       ← you are here
evals/     → whether the whole thing works
```

A context change is a system change. Moving a rule from always-on to a skill, or adding a memory, can change behavior as much as rewriting a prompt — test it the same way (`../prompts/03-testing.md`, `../evals/02-test-suite.md`).

---

## What's in this framework

| File | What it covers |
|---|---|
| `01-context-inventory.md` | Map what's in each layer of your system today — the starting point |
| `02-instruction-files.md` | Always-on instructions: layering, what belongs, size budgets, keeping them true |
| `03-memory.md` | Persistent memory: what to save, what never to save, structure, decay |
| `04-session-hygiene.md` | When to start fresh, handoffs, and making notes the source of truth |
| `05-boundaries.md` | Isolation between clients, customers, and projects — and what to do when it leaks |
| `profiles/personal-ai-os.md` | Framework applied to a solo builder's Claude Code setup across many projects |
| `profiles/customer-agent.md` | Framework applied to a deployed agent that talks to customers |

---

## How to use this

Open Claude Code in this folder. The `CLAUDE.md` will guide you through an inventory of your current context and then fix the biggest gaps first.

If you prefer to start manually: fill in `01-context-inventory.md`. You can't engineer context you haven't mapped.
