# One-Off Prompt Flow

For prompts outside your OS — a one-time analysis, a tool you're setting up, a prompt you're building for someone else. The "go to an LLM, get a prompt, iterate" flow is the right instinct. This file systematizes it so the output is reusable and not starting from scratch next time.

---

## The flow

```
1. Dump your intent (unstructured is fine)
      ↓
2. Run the meta-prompt to generate a structured draft
      ↓
3. Iterate 1–2 rounds on the draft
      ↓
4. Test against 3–5 real inputs before committing
      ↓
5. Save with version block if you'll reuse it
```

---

## Step 1: Dump your intent

Don't try to write the prompt from scratch. Write a brief in plain language:

```
What I need: [what the prompt should do]
Who/what is the AI in this context: [role or persona]
What context does it have: [what information is available to it]
What should the output look like: [format, length, structure]
What it should never do: [constraints, common failure modes]
Example of a good output: [optional but helpful]
```

Messy is fine. The meta-prompt cleans it up.

---

## Step 2: Meta-prompt

Paste your brief into this prompt. Run it in a fresh session.

```
You are a prompt engineer helping me write a production-quality prompt.

Here is my intent in plain language:
[paste your brief here]

Write a structured prompt using these patterns:
1. Role with depth — who is the AI, what's their background, what do they explicitly NOT do
2. Step-numbered flow — numbered steps, not prose instructions
3. Output scaffolding — exact output structure with section headers and word count constraints
4. Negative constraints — explicit "do not" instructions based on common failure modes
5. Skip conditions — define when the prompt should produce nothing or a minimal output

Return the prompt only. No explanation, no preamble.
After the prompt, add:
- 3 test inputs I should run it against to validate it
- 2 things to watch for that might indicate the prompt is failing
```

---

## Step 3: Iterate

After the meta-prompt generates a draft, review for:

- Is the role specific enough? A vague role produces generic outputs.
- Are the "do not" constraints based on real failure modes I've seen, or generic?
- Does the output scaffolding match what I actually need?
- Is there anything the model will default to that I didn't explicitly constrain?

One round of iteration is usually enough. If you're doing three or more rounds, the intent brief was too vague — go back to step 1.

---

## Step 4: Test before committing

Run the prompt against at least 3 inputs before treating it as done:

1. A clean, well-formed input (happy path)
2. An ambiguous or incomplete input (edge case)
3. An input the prompt should decline or flag (out-of-scope or failure mode)

If all three produce reasonable outputs: done. If not: fix the specific failure before committing.

---

## Step 5: Save it

If you might use this prompt again, save it with a version block:

```yaml
---
version: v1.0
created: YYYY-MM-DD
status: active
purpose: [one line — what this prompt does]
---
```

Add it to your prompt inventory in `02-versioning.md`. Even one-off prompts often turn into recurring ones — starting with versioning costs 2 minutes and saves a lot of rebuilding.

---

## Prompt quality checklist

Before committing any prompt — generated or handcrafted:

- [ ] Role is specific (not "you are a helpful assistant")
- [ ] At least 2 negative constraints defined
- [ ] Output format is scaffolded or constrained (word count, sections, skip conditions)
- [ ] Tested against at least 3 inputs including one failure mode
- [ ] No instruction that requires the model to invent information it doesn't have
- [ ] If it has required inputs: question-first behavior defined for missing values
