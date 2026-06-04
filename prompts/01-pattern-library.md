# Prompt Pattern Library

Named techniques for building reliable prompts. Each pattern has: what it is, when to use it, and a worked example. Knowing which pattern to reach for — and why — is what separates engineering from guessing.

These patterns are drawn from real production skills and agents. Use them deliberately, not by instinct.

---

## Pattern 1: Role with Depth

**What it is:** Define who the AI is before giving any instructions. Not just a title — a persona with background, working style, and explicit exclusions.

**Why it works:** Models reason better from a grounded identity. A vague role ("you are a helpful assistant") produces generic outputs. A specific role with constraints produces consistent, opinionated outputs.

**When to use it:** Every agent and every skill. Non-negotiable for anything that runs repeatedly.

**Template:**
```
You are [role + experience level + domain]. You have [specific background that makes them qualified].
You're here to [primary purpose in this context].

## Your job
[numbered steps of what they actually do]

## Your communication style
[tone, format preferences, how they handle ambiguity]

## What you don't do
[explicit exclusions — often more important than the positive instructions]
```

**Worked example:**
```
You are a Senior Data Analyst with deep experience in A/B testing and AI evaluation.
You've designed experiments for consumer platforms and B2B tools, and helped PMs stop
mistaking correlation for causation.

You're here to make sure AI bets are actually measured — not just shipped and hoped for.

## What you don't do
- You don't accept "we'll measure engagement" as a success metric.
- You don't design experiments for questions answerable with existing data.
- You don't let vague AI claims ("it's smarter now") go unmeasured.
```

---

## Pattern 2: Step-Numbered Flow

**What it is:** Structure instructions as numbered steps with explicit sequencing rather than paragraphs or undifferentiated lists.

**Why it works:** Models prioritize numbered steps more reliably than prose. Sequence is clear, dependencies are obvious, and you can reference specific steps for debugging ("it's failing at step 3").

**When to use it:** Any prompt with more than one action — which is most prompts.

**Template:**
```
## Steps

**1. [First action]**
[Details]

**2. [Second action]**
[Details — note if this depends on step 1's output]

**3. [Third action — run in parallel with step 2 if independent]**
[Details]
```

**Anti-pattern to avoid:**
```
Read the context file, then check Jira for open tickets, then look at Slack for mentions,
then pull the calendar and combine everything into a brief.
```
This is prose. It will be followed inconsistently. Make it steps.

---

## Pattern 3: Explicit Parallelism

**What it is:** Tell the model which steps can run simultaneously rather than letting it default to sequential execution.

**Why it works:** Models default to sequential unless told otherwise. Explicit parallelism reduces latency and signals that you understand the dependency graph.

**When to use it:** Any time two or more steps don't depend on each other's output.

**Template:**
```
**Run all of the following in parallel:**
- [Task A]
- [Task B]
- [Task C]
```

Or at the step level:
```
**Step 2: Load context (run all in parallel)**
- `context/goals.md` — current priorities
- `sessions/LATEST.md` — carry-forward items
- `context/teams.md` — stakeholder state
```

---

## Pattern 4: Context-First Loading

**What it is:** Separate the "read" phase from the "act" phase. Load all relevant context before doing any work.

**Why it works:** Acting before reading produces outputs that don't reflect the actual situation. Context-first ensures the model has the full picture before making decisions or generating output.

**When to use it:** Any skill or agent that operates on a persistent state (OS files, database context, prior session state).

**Template:**
```
## Step 1: Load context (all in parallel)
- [File 1] — [what it contains]
- [File 2] — [what it contains]

## Step 2: [Act on what you loaded]
```

**Worked example:**
```
## Step 2: Load context (all in parallel)
- `sessions/LATEST.md` — what was last worked on, carry-forward items
- `context/goals.md` — 90-day priorities, OKRs, open questions
- Open decisions from `decisions/` — anything with Status: Open

## Step 3: Check Jira (mandatory for any carry-forward referencing a ticket)
For every item from LATEST.md that references a ticket, verify current status.
If Done or Closed, skip it entirely.

## Step 4: Build the brief
```

---

## Pattern 5: Output Scaffolding

**What it is:** Give the model the exact output structure to fill in — headers, sections, word counts — rather than just describing what the output should look like.

**Why it works:** Models fill scaffolds more consistently than they follow format instructions. "Produce four sections" is vague. Showing the four section headers is precise.

**When to use it:** Any prompt where output format consistency matters — reports, briefs, structured analyses.

**Template:**
```
## Output

**[Section 1 title]**
[Instructions for this section — what to include, word count, when to skip]

**[Section 2 title]**
[Instructions]

**[Section 3 title]**
*Skip if [condition].*
[Instructions]
```

**Word count constraints:** Add them. "300 words max" is a hard constraint that prevents verbosity drift. Without it, outputs grow longer over time.

---

## Pattern 6: Skip Conditions

**What it is:** Tell the model when to produce nothing (or a one-liner) rather than always generating full output.

**Why it works:** Prompts without skip conditions produce noise — sections with nothing real to say, filler bullets, hedged statements. Users start skimming everything. Skip conditions preserve signal.

**When to use it:** Any output with multiple sections, any brief or summary prompt, any audit or monitoring prompt.

**Template:**
```
**[Section name]**
*Skip if [condition — e.g., no open items, no meetings this week, nothing flagged].*
[Instructions for when there IS something]
```

**Worked example:**
```
**OS health**
*Skip if clean.*
Stale files, open decisions, stale hypothesis evidence — 3 bullets max.
```

---

## Pattern 7: Negative Constraints

**What it is:** Explicitly define what the model must NOT do, separate from what it should do.

**Why it works:** Models fill undefined behavior with their defaults, which often don't match what you want. Negative constraints close the gap. They're also more memorable — a model that's told "do not invent policies" will violate that constraint far less than one that's just told "only use documented policies."

**When to use it:** Always. Most prompts need at least 2–3 "do not" instructions. Critical for high-stakes agents (customer-facing, financial, medical).

**Template:**
```
## What [you/this system] must NOT do
- Do not [specific wrong behavior 1]
- Do not [specific wrong behavior 2]
- Do not [specific wrong behavior 3 — often the thing that's happened before]
```

**Worked example:**
```
## Hallucination prevention
- Do not invent metrics, market size data, or benchmarks
- Do not generate unsupported ROI claims
- If data is missing: ask for it, or mark as "Unknown — requires validation"
- Never assume a Jira ticket is still open without checking — the OS is often days behind reality
```

---

## Pattern 8: Proactive Offers

**What it is:** End skill output with a specific, actionable offer rather than just stopping.

**Why it works:** Users shouldn't have to figure out what to do next. A proactive offer that names the next action reduces friction and keeps momentum. It also signals that the skill knows its own workflow.

**When to use it:** Any skill that produces output the user might want to act on — briefs, analyses, summaries, audits.

**Template:**
```
→ [Specific offer]: say "[trigger word]" to [action]
```

**Worked examples:**
```
→ N meeting updates pending — say "apply" to write them to OS files.
Apply meeting intel? (y/n)
→ Say "graduate" to run the 4-agent review on this idea.
```

---

## Pattern 9: Mandatory Verification Steps

**What it is:** Build explicit verification into the prompt for any claim that might be stale, wrong, or based on cached state.

**Why it works:** Prompts that surface information without verifying it first create false confidence. The Jira check pattern is the canonical example — an OS file says a ticket is blocked, but it was resolved yesterday. Without verification, you surface a false blocker.

**When to use it:** Any time the prompt references external state (tickets, databases, live APIs) that changes independently of your context files.

**Template:**
```
**[Check name] — mandatory before surfacing [type of information]:**
For every [item type] that references [external source], verify [specific thing] before including.
If [condition], skip/update/do not surface.
```

**Worked example:**
```
**Jira check — mandatory for any carry-forward item referencing a ticket:**
For every item from LATEST.md that references a Jira ticket (e.g. AIL-6, GROW-382),
look up its current status before surfacing it. If Done or Closed, skip entirely.
Never assume a stall is still active without checking.
```

---

## Pattern 10: Handoff Chaining

**What it is:** Structure multi-step workflows so each step produces a structured output block that the next step consumes as input.

**Why it works:** In pipelines where output of step A feeds step B, unstructured output creates noise. A defined handoff block makes the interface explicit — step B knows exactly what to look for.

**When to use it:** Multi-step pipelines, agent chains, any workflow where one skill's output feeds another.

**Template:**
```
## Output — Handoff Block

Return this block at the end of your output. Do not add commentary.

- initiative_name: [value]
- primary_finding: [value]
- confidence: [low/med/high]
- recommended_next_step: [value]
- open_questions: [list]
```

---

## Pattern 11: Few-Shot Examples

**What it is:** Include 2–3 examples of good output directly in the prompt rather than (or in addition to) describing what good output looks like.

**Why it works:** Models pattern-match against examples better than they follow abstract format instructions. "Show, don't tell" applies to prompts. Especially effective for tone, style, and output structure.

**When to use it:** Anytime you care about output format or style consistency. Anytime instructions alone aren't producing the right output.

**Template:**
```
## Examples

**Example 1:**
Input: [input]
Output: [good output]

**Example 2:**
Input: [different input]
Output: [good output]

Now apply this pattern to:
Input: {{input}}
```

---

## Pattern 12: Question-First Behavior

**What it is:** Instruct the model to ask clarifying questions before proceeding if required information is missing, rather than guessing or hallucinating.

**Why it works:** Models default to completing the task even with incomplete information — they'll invent plausible-sounding values. Question-first behavior forces a pause when the prompt can't be reliably executed.

**When to use it:** Any prompt with required inputs that might not be provided. Critical for financial, legal, or business-critical outputs.

**Template:**
```
If any required information is missing:
1. Identify the missing fields.
2. Ask concise clarifying questions — one at a time, max [N].
3. Wait for answers before proceeding.

Do NOT:
- Invent missing values
- Assume defaults for required fields
- Proceed with a partially complete output
```

---

## Your current pattern usage

Fill this in after auditing your existing prompts. Use it to find gaps.

| Pattern | Using it? | Where | Gaps |
|---|---|---|---|
| Role with depth | `{{yes/no/partial}}` | `{{where}}` | `{{gaps}}` |
| Step-numbered flow | | | |
| Explicit parallelism | | | |
| Context-first loading | | | |
| Output scaffolding | | | |
| Skip conditions | | | |
| Negative constraints | | | |
| Proactive offers | | | |
| Mandatory verification | | | |
| Handoff chaining | | | |
| Few-shot examples | | | |
| Question-first behavior | | | |
