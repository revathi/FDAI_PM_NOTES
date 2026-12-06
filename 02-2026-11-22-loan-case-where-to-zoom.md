# Class 2 · Where to zoom: which phase your context demands (loan origination case)

**Date:** Sun 22 Nov 2026 · Module M1, live session 3
**Case:** A loan-software (LOS) vendor's forward-deployed team at an NBFC lending working capital to MSMEs. All figures fictional.

## The brief

The business head wants loan turnaround time (TAT) cut from **7 days to 2** by quarter end, without hurting approval rate or RBI KYC and risk compliance.

## The business in one minute

- **NBFC:** lends like a bank but can't take public deposits. Profit ≈ volume × spread − losses − operating cost.
- **Working-capital loans are urgent.** A small business needs the money this week. Slow TAT loses customers to faster lenders, so speed is revenue, not just efficiency.
- **Journey:** RM collects documents → **login** (file enters the LOS; *"login" is lending jargon, not a user login*) → credit review & queries → sanction papers → KYC → risk → compliance → disbursal.
- **Sales vs credit:** sales is measured on volume and wants faster approvals; credit is measured on loan quality and wants safer ones. Each blames the other; each sees only its own clock.
- **Credit vs compliance:** credit asks *should we lend?* (judgment on the borrower). Compliance asks *did we follow the rules?* (evidence and process). Kept separate for independence: **maker-checker**.

## What the five interviews showed

- LOS shows **5 days from login**; sales adds **~2 days pre-login** chasing documents (invisible to the LOS) → the 7 days.
- Credit says it decides in 1 day; sales says credit sits on files for 3. **Don't take sides; trace real files.**
- Every desk touches a file for **under an hour**, yet files sit for days → the delay is **waiting and rework**, not work.
- KYC name mismatches surface as late as **day 5** and bounce the file back to the customer.
- Underwriters make outside-policy calls on more than half their files; **none are tagged**, so risk can't explain the **3.1%** early-delinquency figure.
- Half of customers send documents to RMs' **personal WhatsApp**.
- A previous **AI scorecard was shelved** because nobody could explain its scores.

## The six-block frame (A–F)

| Block | Answer |
|---|---|
| **A · Problem** | TAT is slow and not measured end to end: pre-login chasing is invisible, and rework from bad documents, late KYC and untagged deviations adds delay, while risk and compliance controls must be preserved. *No solution named.* |
| **B · Baseline** | 5 days from login (reported) · ~2 days pre-login (estimate) · ~1,200 logins/month · 62% approval · 3.1% 90-day bucket. Each number carries a **source and confidence**. |
| **C · Work map** | Docs → login → credit & queries → sanction → KYC → risk → compliance, with **return loops** back to the customer. |
| **D · Client state** | Pre-login not in the LOS; deviations untagged; no end-to-end TAT owner; prior AI pilot shelved. |
| **E · Key result + guardrails** | 7 → 2 days (clock defined by the business head). Guardrails: 3.1% must not worsen; 100% KYC/screening evidence and decline reasons; **PII** only through approved channels; **fairness** monitored across segments; approval rate and drop-off watched. |
| **F · Where to zoom** | P0 stage 0 (define the clock) or stage 1 (map the real work). Both are defensible; justify yours in two lines. |

Two edge points worth raising:
- **PII:** the baseline is already broken (WhatsApp), so it's a guardrail *and* a finding.
- **Bias:** untagged personal deviations by sector may already encode unfair treatment, and an AI trained on past decisions would scale it. Tagging deviations makes fairness measurable.

## Answer key: getting from 7 to 2 days

| Step | Today | Target | Lever |
|---|---|---|---|
| Pre-login chase | 2.0 | 0.5 | One consolidated document ask at first contact |
| Query loop | 1.5 | 0.25 | Correctness checked at upload |
| Credit decision | 1.0 | 0.5 | Memo drafted, deviations tagged |
| Checks (KYC etc.) | 1.0 | 0 added | Run **at login, in parallel** with credit |
| Post-approval docs | 1.5 | 0.75 | Templates |
| **Total** | **7.0** | **2.0** | |

- 2.0 is reached **only if every step moves**. Leave sanction documents at 1.5 and the floor is **2.75 days**.
- **"A team that builds only agents cannot reach 2 days."** Most of the saving comes from process changes.

## What gets an agent, what gets a rule

| Work | Call |
|---|---|
| Which documents a file needs | **Form:** checklist at first contact + upload link |
| Whether documents are correct | **Model extracts, rules validate** |
| Chasing the customer | **Rule:** one ask, capped reminders, RM handoff |
| Sanction documents | **Template** |
| Policy drift | **No AI:** write the top recurring deviations into the policy |

**"Model extracts, rules validate":** the model reads the messy document and pulls fields; deterministic rules decide pass or fail. Every decision stays explainable, which directly answers the shelved-scorecard problem.

### Pitfalls
- An agent that ticks the document checklist → *"Why pay a model to tick a list?"*
- Treating "complete" as "present" → credit's complaint is *wrong* documents, not missing ones.
- More reminders over WhatsApp → customers drop off when chased too often.

### Should KYC move first?
Split it. **Identity KYC and screening** (name match, ID verification, watchlists) can run at login, which kills the day-5 bounce. **Risk review of deviations** and **final compliance sign-off** stay after credit because they check the deal, which doesn't exist yet. Confirm with the compliance head that no regulation fixes the current order.

## Conversations to schedule

| Conversation | Who decides | Produces | Stage |
|---|---|---|---|
| Define the 7 → 2 clock and the owner | Business head | Signed key result | 0 |
| Trace ~10 real files (1 vs 3 days) | Business head arbitrates | Reconciled timeline | 1 |
| Document checklist per loan type | Credit head | One agreed checklist | 2 |
| Deviation categories and policy update | Risk head | Deviation taxonomy, approval rights | 2 |
| KYC in parallel, approved channel, PII | Compliance head | Approved sequence and evidence rules | 4 |
| Guardrail thresholds (3.1%, approval, bias) | Business head + risk | Signed guardrails, monitoring plan | 0 / 4 |

## Engineer's analogies

- Shifting KYC left = moving validation from a downstream service to the **API gateway**: fail fast at the front door.
- Credit + KYC in parallel = `CompletableFuture.allOf(credit, kyc)`, joining only at compliance sign-off.
- The query loop = a form that validates **one field per submit**. Validate everything at once, before submit.

## Interview line

> "I size the gap step by step before deciding where AI goes. In a loan TAT case, 7 → 2 days needed every step to move, and most of the saving came from resequencing and templates. AI went only where judgment or messy documents were involved; the model extracts and rules validate."
