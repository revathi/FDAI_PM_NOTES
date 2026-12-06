# Class 1 · The agentic PDLC and the Frame-to-Ship spine (P0–P3)

**Date:** Sun 15 Nov 2026 · Module M1, live session 2
**Case:** Meridian, an expense-claims engagement run as a forward-deployed (FD) team

## The big idea

Before any model, prompt or agent: **frame the business outcome, get it signed, then build.** Every stage ends with a **client sign-off gate**. If the client rejects a stage, you loop back.

## P0 · Frame: outcome and baseline

- Spend day 1–1.5 at the client: look at the exceptions, run 2–3 short interviews with users and reviewers, agree rough numbers.
- **Two baselines get signed:**
  1. **Outcome (value at stake):** e.g. 240 grey-zone claims × 20 min each ≈ **80 hours/month** saved if the agent gets review time down to 8 min.
  2. **Guardrail:** the **current human error rate** (finance audits a sample and finds **~4%** wrong). The agent may make this better, never worse.
- **Type 1 vs Type 2 errors:** a claim that should have failed went through / a claim that should have passed was rejected. Baseline both *before* the agent arrives.
- **Psychology point:** organisations shrug off human mistakes but count every agent mistake. If you don't baseline the human error rate, the first agent error gets judged against perfection.
- **No tech talk with the client at this stage.** Latency, eval scores and golden datasets mean nothing to them. The P0 gate is only the signed baseline and outcome.

### Four stakeholder personas

| Persona | Who | Holds the outcome as |
|---|---|---|
| Sponsor | Pays | End result and ROI, with realistic expectations |
| Champion | Signs off | "Does my life get simpler?" |
| User | Reviewers | Workflow and UX. They deliver the speed |
| Blocker | Compliance / finance controller | The guardrail: "4% must not get worse" |

## P1 · Map the work: what needs an agent

- Watch the review queue for a day or two and tag claim types.
- **Form fixes (no agent):** missing receipts (~300), unapproved vendor (~150), duplicates (~110). Ship a standard rule or form fix.
- **Grey zones (agent targets):** travel over limit (~90, top priority), meals & entertainment, vendor-category ambiguity, mixed cases.
- Gate: **users and the champion** confirm the mapping.

## P1/P2 · Define done: the golden set

- Collect the claims **reviewers disagree on**, and get finance and compliance to agree on the right answer.
- **Start with 5–15 golden cases, not 100.** Assume the spec will miss things and iterate on live data.
- The cases reveal an **unwritten rule**, e.g. *"waive up to 10% over the limit when the client approved the trip."* Nobody had ever written it down.
- Score on ~50 existing cases. Check two things: **right action?** and **right extraction?** (receipts, approvals).
- Example failure: currency converted at filing date instead of booking date → add a historical-rates tool.

## P3 · Govern before shipping

- Governance is **pre-ship work**, not an afterthought.
- Define what the agent **reads** (claims, receipts, policy, vendor list) and **doesn't** (payroll, bank details).
- **Autonomy dial (4 levels):** draft/summarise → recommend → act with human approval → act autonomously. Meridian: *recommend only*, grey-zone claims below a set amount.
- **Kill switch** to stop all agents at once; **audit log** (input, decision, rule used, timestamp) readable by the client.
- Compliance signs the spec before ship.

## P4–P6 · Hand over, adopt and prove, platformise

- **Hand over:** the client champion joins the final sprint. Success = *"I can run this alone, read the audit log, and kill it if needed."*
- **Adopt & prove (example after 1 month):** review time 20 → 9 min; error rate 4% → 3.5%; 82% of recommendations accepted, 18% overturned. **18% overrides is not failure.** The signed outcome was met.
- **Platformise:** write a memo to the platform team (pattern, evidence, why it repeats), e.g. an "approved exception" field in the policy engine.

## How this differs from Agile

| | Agile | Agentic PDLC |
|---|---|---|
| Requirements | Exist; PO writes stories | Often **don't exist**: you extract unwritten rules from disagreements |
| Done | Pass/fail acceptance criteria | **Eval score** on a golden set + guardrail; probabilistic |
| Measured | Velocity, output | **Business outcome** signed on day 1 |
| First decision | What to build | **What not to build with AI** |
| After release | Next story | Never done: live data feeds new failures back into evals |

A sprint review checks *we built the thing right*. The P0 gate checks *it's the right thing* and freezes a pre-AI baseline.

## Other points

- **P0–P3 is not a standard.** No standards body; Microsoft and Palantir describe similar setups. In interviews say "the agentic delivery lifecycle I follow" and explain why each gate exists.
- **PRDs are not dead:** they get shorter, iterative, and increasingly written for agents.
- **Hallucination:** frame tolerance against the **process baseline**, not zero. Zero error costs ~10× more.

## Engineer's analogy

The P0 baseline is like capturing **legacy-system metrics before a migration** (throughput, error rate, signed by ops). Without it, every post-migration debate is opinion.

## Interview lines

> "A sprint review validates we built the thing right. The P0 gate validates it's the right thing, and freezes a pre-AI baseline: value at stake plus the current human error rate, signed by the sponsor and compliance."

> "I don't start with RAG and a model choice. I start with the value at stake and the error rate the business already tolerates."
