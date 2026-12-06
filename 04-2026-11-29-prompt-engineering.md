# Class 4 · Laws 3–4 and prompt engineering: structure beats model (session 2.2)

**Date:** Sun 29 Nov 2026
**Setup:** AI Studio, gemini-3.8-flash, thinking Low, **a new chat for every run**

## Tokens and cost

- ~¾ of a word per token. **Input and output are both billed.** Attached documents, instructions and chat history all count as input.
- **Context window:** the most tokens the model can hold at once (system prompt + whole chat + documents + the answer being written). Measured in tokens, not characters (~4 English characters per token; Indian languages use more).
- **Output costs ~5× input.** Gemini 3.8 Flash pricing in the class sheet: $0.75 per million input tokens, $3.75 per million output tokens (thinking counts as output).
- Thinking modes can explode cost: one query went from 642 to ~27,000 output tokens on extra-high thinking, **with no quality gain**.
- Audio and video are far more expensive than images. Batch processing ≈ 50% cheaper. Long context costs more.
- PM trade-off: **quality vs token cost vs latency.**

**How to read tokens in AI Studio:** hover the count above the answer and note input and output separately, never "total" (Regenerate adds the old answer). The counter at the top of the chat is the whole chat's context, not one run.

## Law 3: what the model can't know, and the fix for each gap

| Gap | Kwik example | Fix |
|---|---|---|
| Internal company policy | Kwik Pass instant credit rules | Put the rules in the prompt; ask the support-ops lead |
| New since training | Monsoon alert pauses the late credit | Update the prompt on a schedule |
| Public but after training | Fraud watchlist for a gadget merchant | **Live lookup tool** (retraining is slow and expensive) |
| Private customer data | Past claims history | **System integration**, not the prompt |

## Law 4: confident isn't correct

The model gives no signal when it's guessing. Asking it *"how sure are you?"* is not evidence. Design must catch errors: rules, evals, human review.

## The 5 principles of prompting

| # | Principle | What it adds | Kwik / FitTrack example |
|---|---|---|---|
| 1 | **Give direction** | Role, audience, goal, context, constraints, tone | "You are a Kwik claims reviewer. Your reader is the customer." |
| 2 | **Specify format** | Structure and length: output as a contract | Four fixed lines: `ITEM_DECISION`, `ITEM_CREDIT_RS`, `LATE_CREDIT_RS`, `REASON` |
| 3 | **Provide examples** | A good example + an edge case | One solved claim, **never the test case itself** |
| 4 | **Evaluate quality** | Checks or a golden set, run more than once | Do K2's four lines match across two runs? |
| 5 | **Divide labour** | Steps; arithmetic to code | Classify → apply rule → compute amount |

## Exercise: FitTrack release note, V0 → V4 (my group's results)

Task: turn an engineering changelog into a user-facing release note. Scored on 5 checks: accurate (internal items left out), no jargon, ≤120 words, leads with the biggest benefit, CSV marked Premium + one call to action.

| Ver | Practice added | Tokens in | Tokens out | Sec | ₹/run | Quality |
|---|---|---|---|---|---|---|
| V0 | Bare request | 202 | 1,333 | 17 | 0.49 | 10% |
| V1 | **Direction** | 344 | 192 | 4.7 | 0.09 | **80%** |
| V2 | Format | 369 | 1,283 | 14.9 | 0.48 | 80% |
| V3 | Examples | 413 | 101 | 4.1 | **0.07** | 80% |
| V4 | Divide labour | 473 | 443 | 6.9 | 0.19 | **100%** |

**Findings:**
- **Direction moved quality most (10 → 80%)** and cut cost ~5×, because the model stopped rambling. This was the class consensus.
- **Output tokens drive cost**, not input.
- V2 regressed on cost: the format block didn't cap length.
- V4 hit 100% but cost ~3× V3 because it **printed its working**. Fix: "show only the final note."
- Fine for a once-per-release note; at 40,000 runs/month the extra cost matters.

## Bonus: Prompt A vs Prompt B (K4)

- **Prompt A** = policy + case + *"Make no mistakes. Double-check."* → buys nothing (hold + ₹25).
- **Prompt B** = role + reader + **internal rules** (Kwik Pass instant credit up to ₹300 with no photo; monsoon pauses late credit) + an escape route ("if unclear, ESCALATE") + a fixed output contract → **CREDIT ₹289, late ₹0.**
- **Lesson:** giving the model the **unwritten rules** changes the answer completely. "Be careful" doesn't.

K2 with the output contract: left at the door at 12:42, reported melted at 12:50 → **REJECT ₹0** (rule 7: after drop-off it's the customer's responsibility) + **LATE ₹25** (rule 8: 14 min > 10).

## Production prompt checklist (keep this)

- Role and reader
- The rules, including the unwritten ones
- Which rule wins when they conflict
- What to do when unsure (an escape route: ESCALATE or ask)
- Output as a contract: fixed fields, allowed values, one amount
- One compact solved example, never your test case
- Steps for multi-part work; arithmetic to code
- How you'll judge it: a golden set, run more than once

## Engineer's analogies

- Direction = interface Javadoc · Format = method signature / DTO · Examples = test fixtures · Evaluate = test suite run repeatedly · Divide labour = splitting a god-method.
- Context window = **JVM heap**: everything must fit at once, and stuffing it with irrelevant objects hurts.

## Interview line

> "Structure beats model. In one exercise, adding direction alone took quality from 10% to 80% and cut cost five-fold on the same model. Output tokens drive the bill, so I specify format and length and keep arithmetic in code."
