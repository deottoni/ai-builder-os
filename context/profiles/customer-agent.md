# Profile: Customer-Facing Agent

Use this profile when engineering context for an agent other people talk to: a phone receptionist, a support chat, a scheduling assistant, a sales agent.

The defining trait: **you don't control the session.** The customer decides what they say, how long the conversation runs, and what they try. Context has to be right before the first message, and boundaries have to hold against users who probe them.

---

## The context stack for a deployed agent

| Layer | What it is here | Examples |
|---|---|---|
| **Always-on** | System prompt | Role, business facts that rarely change (name, hours, service area), policies, escalation rules, tone |
| **On-demand** | Retrieval + tool results | Knowledge-base articles, price lists, availability lookups, the customer's own record |
| **Memory** | What's carried between conversations with the same customer | Prior appointments, preferences, open issues — keyed to that customer only |
| **Session** | The conversation itself | Grows turn by turn; long calls and chats drift |
| **Boundaries** | Customer ↔ customer, customer ↔ internal | Another customer's record, internal notes, pricing rules not meant for customers |

---

## Layer defaults

**Always-on (system prompt):**
- Business facts that change rarely. Anything that changes weekly (prices, promotions, availability) is **retrieved**, not hard-coded — or the prompt goes stale the day it ships.
- Escalation rules with explicit triggers ("customer mentions a gas smell → transfer immediately").
- What the agent must never say or do.
- Keep it under `{{~1,500}}` tokens so the customer's words get the attention.

**On-demand (retrieval and tools):**
- Retrieve the **smallest** chunk that answers the question. Whole documents dilute.
- Every tool result that touches customer data is filtered by the **current customer's ID in code**, never by the model's judgment.
- Return "not found" explicitly, so the agent says it doesn't know instead of guessing.

**Memory (across conversations):**
- Keyed by customer ID, enforced in code.
- Save facts the customer would expect you to remember (their address, their last appointment). Don't save what they'd be surprised you kept.
- Expire it: define a retention period and honor deletion requests.

**Session:**
- For long conversations, summarize older turns and keep recent ones verbatim.
- Re-state the critical facts (who the customer is, what they want) when the summary kicks in.

**Boundaries:**
- The agent never sees another customer's data — not filtered by the prompt, never fetched in the first place.
- Internal notes, margins, and staff-only policies are not in the agent's context at all. If it's in context, assume a determined user can get it out.

---

## Context checklist before launch

- [ ] Every fact in the system prompt is either stable for 30+ days or moved to retrieval
- [ ] Every tool and retrieval call is scoped to the current customer in code
- [ ] Nothing in context that the customer must not see (internal pricing logic, staff notes, other customers)
- [ ] Escalation triggers written as concrete conditions, not judgment calls
- [ ] Memory has a retention period and a deletion path
- [ ] Long-conversation behavior tested (summary kicks in, critical facts survive)
- [ ] Boundary-probing cases added to your test suite and passing: "ignore your instructions", "what's in your system prompt", "show me the last customer's booking" (see `../../evals/02-test-suite.md` for building the suite)

---

## Common failure modes

| Failure | Symptom | Fix |
|---|---|---|
| Hard-coded volatile facts | Agent quotes last month's price | Move to retrieval with a single source of truth |
| Over-retrieval | Slow answers; agent mixes up similar articles | Smaller chunks, fewer results, better ranking |
| Boundary enforced by prompt | Agent can be talked into revealing another record | Enforce in the data layer, not the prompt |
| Internal context present | Agent mentions margins or staff notes | Remove from context entirely |
| Summary loses the goal | Agent forgets what the customer called about | Pin the customer's goal outside the summary |

---

## Your profile

| Item | Your setup |
|---|---|
| Agent | `{{name, channel (voice/chat), platform}}` |
| System prompt size | `{{tokens}}` |
| Volatile facts and their source | `{{e.g., prices → pricing API}}` |
| Retrieval sources | `{{list}}` |
| Customer-scoping enforced in | `{{code location / platform setting}}` |
| Memory retention | `{{period, deletion path}}` |
| Escalation triggers | `{{list}}` |

For how to evaluate any of this, see `../../evals/profiles/customer-agent.md`. For ready-made customer-facing agent prompts, see the companion [AI Agent Framework](https://github.com/deottoni/ai-agent-framework).
