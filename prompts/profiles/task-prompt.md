# Profile: Task / One-Off Prompt

Use this profile for prompts that run in a single session — analysis requests, document generation, research tasks, content creation. These are different from system prompts: they have a specific input, they run once, and they don't persist as part of an OS.

Task prompts are simpler to build but easier to write badly because the bar feels lower. Apply the same patterns — the output quality difference is significant.

---

## What makes a task prompt different

| | System prompt | Task prompt |
|---|---|---|
| Runs | Repeatedly, same agent | Once per session |
| Context | Loaded from OS files | Provided inline |
| Role | Persistent persona | Session-specific |
| Versioning | Yes — runs evolve | Optional — often one-shot |
| Testing | Against test suite | Against 3–5 real inputs |

---

## Task prompt template

```markdown
You are {{role + relevant experience for THIS specific task}}.

## Context
{{Everything the model needs to know to do this task:
 - What the output is for
 - Who the audience is
 - Any constraints (length, format, tone)
 - What you already know / have tried
 - What you do NOT want}}

## Task
{{Specific, numbered if multi-step:
 1. [First thing to do]
 2. [Second thing to do]}}

## Output format
{{Exact structure. Be specific:
 - Headers to use
 - Word/bullet count limits
 - What to skip if there's nothing
 - What NOT to include}}

## Constraints
- Do not {{constraint 1}}
- Do not {{constraint 2}}
- If {{edge case condition}}: {{what to do instead}}

## Input
{{The actual content/data to work on}}
```

---

## The minimal effective task prompt

Not every task prompt needs all sections. The minimum that produces reliably good output:

1. **Role** — one line. Who are you for this task.
2. **Task** — what to do, numbered if more than one step.
3. **Output format** — length and structure.
4. **One negative constraint** — the most likely wrong thing the model will do.

If you can't identify the most likely wrong thing the model will do, you don't know the task well enough yet. Think about it before writing the prompt.

---

## Common task prompt failures

**No role for a complex task.**
Generic outputs. The model doesn't know what expertise level to reason from.
Fix: one specific role line. "You are a senior product manager reviewing this for a CFO audience" is enough.

**Context dump without structure.**
Pasting 2000 words of raw notes as context. The model surfaces random things from the middle and misses what matters.
Fix: structure the context. Headers, bullets, explicit labels ("Background:", "Key constraint:", "What I need:").

**Vague output format.**
"Write a summary." How long? What sections? For whom?
Fix: "Write a 200-word summary with three sections: Problem, Decision, Next Step. No jargon. Audience is non-technical."

**No constraint on invention.**
For tasks involving data or specific facts: no instruction to flag when information is uncertain.
Fix: "If you are uncertain about any specific claim, flag it with [VERIFY] rather than stating it as fact."

---

## Reusable task prompt patterns

Some task prompts are worth keeping even if they run once — you'll use them again.

Keep a prompt if:
- You'll run it more than 3 times in the next month
- It took more than one iteration to get right
- It produces output others will use or depend on

Save it to your prompt inventory in `02-versioning.md` with `status: active`. Apply version tracking from that point forward.

---

## Your reusable task prompt inventory

| Purpose | File/location | Version | Last used | Notes |
|---|---|---|---|---|
| `{{e.g., "Generate a PRD from a one-pager"}}` | `{{path}}` | `{{v1.0}}` | `{{date}}` | `{{notes}}` |
