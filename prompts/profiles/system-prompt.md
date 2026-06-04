# Profile: System Prompt / Skill Architecture

Use this profile when building or auditing a CLAUDE.md, a skill file, an agent definition, or any prompt that runs as part of a persistent AI OS — not a one-off session.

System prompts are different from task prompts: they run repeatedly, they define identity and context for an entire session, and they're harder to change without unintended side effects. Engineer them more carefully.

---

## Architecture for a well-structured skill

```
[Frontmatter]         ← version, status, triggers
[Role definition]     ← who the AI is, not just what it does
[Context loading]     ← what to read before acting
[Step-numbered flow]  ← the actual procedure
[Output scaffolding]  ← exact format, word count, skip conditions
[Negative constraints] ← what must not happen
[Proactive offer]     ← what to offer at the end
```

Every section should be present for any skill used more than once. Missing sections are the cause of most skill quality drift.

---

## Skill file template

```markdown
---
name: {{skill-name}}
version: v1.0
status: active
description: {{One line — what this skill does and when to use it}}
triggers:
  - {{trigger phrase 1}}
  - {{trigger phrase 2}}
---

You are {{role + experience + domain}}. {{What makes you qualified for this specific task.}}
You're here to {{primary purpose in this context}}.

## Your job

When invoked:

**1. {{First step — usually context loading}}**
{{Details. If multiple files, list them. Note if parallel.}}

**2. {{Second step}}**
{{Details. Note dependencies on step 1 if any.}}

**3. {{Third step — run in parallel with step 2 if independent}}**
{{Details.}}

## Output

{{Section name}}
*Skip if {{condition}}.*
{{What goes here, how long, what format}}

{{Section name}}
{{Details}}

[Total: {{N}} words max / bullets max]

After output: "{{Proactive offer — what to say next}}"

## What you must NOT do
- Do not {{constraint 1 — based on specific failure mode}}
- Do not {{constraint 2}}
- Do not {{constraint 3}}
```

---

## CLAUDE.md architecture patterns

CLAUDE.md is a special case — it's the root prompt for a session, not a skill. It should be structured differently:

**What belongs in CLAUDE.md:**
- Who you're working with (role, working style)
- The OS structure (what files exist, what they contain)
- Standing instructions that apply to ALL sessions
- Session start protocol (what to load, in what order)
- Skill catalog (what skills exist and how to invoke them)

**What does NOT belong in CLAUDE.md:**
- Task-specific instructions → those go in skill files
- Content that changes often → that goes in context files (goals.md, etc.)
- Information specific to one project → that goes in project files

**CLAUDE.md size check:** if your CLAUDE.md is longer than 300 lines, it's probably doing too much. Extract task-specific logic into skills.

---

## Common system prompt failures

**The vague role.**
"You are a helpful product management assistant." This produces inconsistent outputs because the model fills undefined behavior with generic defaults. Fix: role with depth — background, working style, explicit exclusions.

**Instructions in prose.**
A paragraph of instructions instead of numbered steps. The model follows it less reliably and you can't debug which instruction is being ignored. Fix: step-numbered flow.

**No skip conditions.**
Every section produces output even when there's nothing real to say. Briefs get noisy. Users start skimming. Fix: explicit skip condition on every optional section.

**Standing instructions buried in the middle.**
Critical behavioral rules (like "always verify Jira tickets before surfacing blockers") buried in the middle of a long CLAUDE.md. The model's attention is recency-biased — it over-weights the beginning and end. Fix: put critical standing instructions in a clearly labeled section near the top, or at the end as a final rules block.

**Skills that duplicate CLAUDE.md logic.**
A skill does something that CLAUDE.md already instructs. Now you have two sources of truth that can drift. Fix: CLAUDE.md defines standing behavior, skills define triggered procedures. No overlap.

---

## Your system prompt inventory

| Prompt / Skill | Version | Last audited | Missing patterns | Priority |
|---|---|---|---|---|
| `CLAUDE.md` | `{{version}}` | `{{date}}` | `{{gaps}}` | `{{high/med/low}}` |
| `{{skill_name}}` | | | | |
