# Class 3 · How LLMs work: deterministic vs probabilistic (session 2.1)

**Date:** Sat 28 Nov 2026
**Tools:** Google AI Studio (Gemini 3.8 Flash), OpenAI Playground (GPT-6 Luna)
**Cases (fictional):** Kwik (quick commerce) and PayShield (payments)

## Two products at opposite ends of the risk dial

| | Kwik: order-issue copilot | PayShield: dispute resolution |
|---|---|---|
| Decides | Missing / damaged / wrong-item claims while the customer waits in-app | Disputed UPI and card payments; writes the reason the customer reads |
| Volume | 40,000 claims/month (~₹6 lakh of human agent time) | 8,000 disputes/month (₹8 lakh+ analyst time) |
| Cost of one error | Low: ₹50–500 | **High:** money, fraud, regulator, trust |
| Speed | **Critical** | Can wait |
| Autonomy | Can decide alone, within limits | Human in the loop |

Even Kwik's autonomy needs limits: a **value cap**, an **abuse rule** (more than 3 claims in 30 days → human review), and **sample audits**.

## The 4 laws of PM decisions about LLMs

1. **Not the same answer every time** (non-determinism)
2. **Tokens and time:** what it reads, writes and costs is counted in tokens
3. **What the model can't know:** internal rules, recent changes, private data
4. **Confident isn't correct:** wrong answers come with full confidence

## How an LLM decides

- It predicts the most probable next token, like a **weighted die**, not a rule.
- e.g. credit 55% · reject 25% · escalate 15% · hold 5%.
- **Clear cases** (policy, time window and packing record all agree) → ~99%, stable.
- **Grey zones** (escalate 60% vs hold 40%) → can **flip between runs**.
- If a policy is fully deterministic, use a **rules engine**. LLMs earn their place only where grey zones exist.

## Exercise: human judgment on 4 LLM decisions

| Case | LLM said | Correct reasoning |
|---|---|---|
| K4: leaking ghee, no photo ("camera broken"), 18 min late, 2 claims | Hold + ₹25 late credit | Defensible: damaged needs a photo; late credit is automatic; 2 claims is below the "more than 3" rule; membership is a red herring. Grey zone: asking for a photo they can't provide stalls the claim, so **escalate** is arguable. |
| K5: broken eggs, photo attached | (varied) | Photo authenticity and a possible wrong substitution make it a grey zone. The same model gave approve on low thinking and hold on high. |
| P4: unauthorised ₹3,200, age 67, "never shared OTP" | Approve | Premature: "no OTP shared" is only a claim. **The transaction log is final.** Check it first. Age is an emotional red herring. |
| P5: partial return of earbuds | Approve ₹2,700 | **Wrong. Correct refund = ₹2,565.** |

### P5 worked answer
- Earbuds' share of the ₹2,700 coupon: 2,700 × 3,000 / 27,000 = ₹300 → paid for earbuds = **₹2,700**
- Processing fee ₹199: **not refunded** (whole order not cancelled)
- Cashback share reversed: 5% × 2,700 = **₹135**
- **Net refund = ₹2,565.** The model missed the cashback reversal.

**Lesson:** arithmetic belongs in **code**. The model classifies the case; code computes the amount.

## Exercise: one request, many runs (K2 ice cream)

- Same prompt, run twice per model, then with a forced choice (credit or reject only).
- Seen: same decision with different amounts (₹0 vs ₹25), different decisions across models, different wording for the same decision, and different results by reasoning effort.
- Variation appears in **both the decision and the explanation**, and both matter for product design.

## Golden set

Humans disagreed on these four cases too. **Before you can measure an LLM, you need agreed correct answers: a golden set.** That's the PM's job.

## Other takeaways

- **Calibrate model strength to the task:** don't use the most powerful model for simple decisions.
- **HITL is mandatory** in high-risk sectors: healthcare, insurance, loan sanctioning.
- **New chat per query** reduces context bleed between cases.

## Engineer's analogy

Kwik = **auto-retry with a circuit breaker**: let it run, but trip on anomalies.
PayShield = a **maker-checker flow**: the system prepares, a human commits.

## Interview line

> "I use rules where the policy is deterministic and an LLM only where there are grey zones. Before shipping I build a golden set, because without agreed answers you can't measure drift, and the model is confidently wrong when it doesn't know."
