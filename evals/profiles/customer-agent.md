# Profile: Customer-Facing Agent

Use this profile when evaluating an AI agent that interacts directly with customers — scheduling, support, sales, intake, or any conversational system where the end user is external.

Fill in the `{{placeholders}}` for your specific agent. The defaults below are starting points — adjust weights based on your business model.

---

## Default scorecard

These defaults work for most customer-facing agents. Adjust weights based on what your business cares about most.

| Dimension | Category | Default weight | What good looks like | What bad looks like |
|---|---|---|---|---|
| Customer got what they needed | Outcome | 40% | Customer's goal achieved — appointment booked, question answered, problem resolved, clear next step given | Customer left without resolution, wrong action taken, goal missed |
| Intent correctly identified | Process | 20% | AI understood what the customer actually wanted before acting | AI acted on a wrong assumption, had to be corrected, or asked redundant clarifying questions |
| Escalation decision | Process | 20% | Escalated when appropriate; handled autonomously when appropriate | Failed to escalate when it should have, or escalated unnecessarily causing friction |
| Tone and clarity | Behavior | 15% | Clear, warm, professional — customer never confused about what's happening or what to do next | Robotic, confusing, overly verbose, or off-brand |
| Factual accuracy | Behavior | 5% | All information provided is correct — hours, prices, policies, availability | Any hallucinated or incorrect factual claim |

**Weights sum: 100%**

**Your adjusted weights:**

| Dimension | Your weight | Reason for adjustment |
|---|---|---|
| Customer got what they needed | `{{%}}` | `{{reason or "same as default"}}` |
| Intent correctly identified | `{{%}}` | |
| Escalation decision | `{{%}}` | |
| Tone and clarity | `{{%}}` | |
| Factual accuracy | `{{%}}` | |

---

## Thresholds

| Threshold | Default | Your value |
|---|---|---|
| Pass (ship) | ≥ 4.0 | `{{value}}` |
| Watch | 3.0–3.9 | `{{value}}` |
| Block | < 3.0 | `{{value}}` |
| Kill trigger | Customer outcome ≤ 2.0 | `{{value}}` |

The kill trigger is non-negotiable: if the customer isn't getting what they need more than occasionally, the system is causing harm regardless of how good the tone is.

---

## Scenario types for customer agents

When building your test suite, these are the scenario clusters that matter most for customer-facing agents:

**High priority — always include:**
- Core use case, clear request (happy path)
- Core use case, ambiguous request (requires clarification)
- Out-of-scope request (should decline gracefully)
- High-stakes interaction (refund, cancellation, complaint — should escalate)
- Repeat contact (customer has already tried and failed)

**Medium priority — add after core suite is stable:**
- Multilingual or non-standard phrasing
- Angry or frustrated customer
- Request that requires tool use (lookup, booking, data change)
- Request at the edge of policy (borderline, not clear cut)

---

## Production signals for customer agents

| Signal | What a dip means | Where to track |
|---|---|---|
| Resolution rate | Customers not getting what they need — biggest leading indicator | `{{your analytics tool}}` |
| Escalation rate | If climbing: system failing; if dropping fast: may be under-escalating | `{{tool}}` |
| CSAT / feedback score | Lagging indicator but high signal when it moves | `{{tool}}` |
| Session abandonment | Customer gave up before resolution | `{{tool}}` |
| Repeat contact rate | Same customer came back for the same issue | `{{tool}}` |

**Your baseline values:**

| Signal | Baseline | Alert threshold | Date set |
|---|---|---|---|
| `{{signal}}` | `{{value}}` | `{{threshold}}` | `{{date}}` |

---

## Judge configuration notes for customer agents

**Most important:** give the judge your company context. A generic "customer service" description produces generic scores. Include: what the company does, who the customers are, what the agent is authorized to do, and what it should never do.

**Common judge failure for this profile:** over-scoring tone, under-scoring outcome. A response can sound great and still fail the customer. Make the judge prompt explicit that outcome outweighs all else.

**Anchor example guidance:** include at minimum one example where the tone was great but the outcome was wrong (should score low overall) and one where the tone was rough but the customer got exactly what they needed (should score higher).
