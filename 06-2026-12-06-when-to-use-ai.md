# Class 6 · When to use AI, and when a simpler solution wins (session 2.4)

**Date:** Sun 6 Dec 2026
**Faculty:** a Director of Product at a warehouse-robotics company (ex-PayPal, Microsoft, Amazon)
**Framing:** today is the *first judgment call*; later sessions (6.2 guardrails, 6.3 token economics, 6.4 agentic-or-not decision tree) make it rigorous.

## What a PM does: Learn → Build → Launch

- **Learn:** understand and define the problem, market and competitor analysis, customer discovery, vision, roadmap, KPIs.
- **Build:** PRD (what and why), backlog and stories, **trade-offs and scoping**, prototypes, working in the **product triad** (PM + engineering + design).
- **Launch:** rollout plan and gates, documentation, sales/support handover, feedback triage, outcome review.
- PMs traditionally spend most of their time in **Build**. AI should free time to move into **Learn** (goal: grow learn-phase time from ~10–12 to 15–20 hours/week).

## Tips from the faculty

- **What separates high-impact PMs: trade-offs and scoping.** Resources are never unlimited.
- **Prioritise your own week:** the PM list is too long for one person. Each week pick what matters most; backlog the rest; decide what to offload to AI.
- **AI is an assistant, not an owner.** Final decisions and accountability stay with the human. AI-written documents nobody truly owns erode trust in meetings.

## The three tags

| Tag | When | Rule of thumb |
|---|---|---|
| 🧑 **Human** | Simple, relational or judgment-led | A person does it directly |
| ⚡ **Agent** | **Multi-step, many sources, high volume** | Worth building an agent |
| *(no tag)* | Everything else | An **AI assist** (one prompt) or an **ordinary tool** is enough |

## Learn: AI or human?

| Activity | Vote | What stays human |
|---|---|---|
| Customer interviews | Split | Running the interview, follow-ups, reading emotion. AI: pick participants, transcribe, extract pain points |
| Feedback & ticket synthesis | Split (AI-led) | Which themes matter; spotting the rare critical one |
| Usage & funnel analysis | Split (tool-led) | Choosing metrics, interpreting *why*. Numbers from analytics, not the LLM |
| Market & competitor scan | Split (AI-led) | Verifying facts and sources; the "so what" |
| Problem framing & sizing | **Human-led** | Framing the problem; validating sizing assumptions |
| Prioritising roadmap bets | **Human-led** | The bet and its trade-offs |

## Build: answer key

| Activity | AI does | Human keeps | Tag |
|---|---|---|---|
| PRD, specs, acceptance criteria | Drafts sections; turns criteria into test cases | Problem, scope, out-of-scope; are criteria testable? | assist |
| Backlog & story writing | Splits epics into stories; flags duplicates | Priority, sprint goal, intent | **⚡ Agent** |
| Scoping trade-offs | Lists options and risks per cut | Negotiates with eng & design; **decides scope** | **🧑 Human** |
| Prototypes & mockups | First screens incl. empty and error states | What it must prove; user tests | assist |
| Gap & edge-case review | Second reviewer; lists missing cases | Which gaps matter; domain knowledge | assist |
| UAT & release readiness | Runs the checklist; compiles open issues | **Signs go/no-go**; accepts known risks | **⚡ Agent** |

## Launch: answer key

| Activity | AI does | Human keeps | Tag |
|---|---|---|---|
| Rollout plan & gates | Drafts checklist and timeline | Pilot group, gate criteria, **go decision** | **🧑 Human** |
| Release notes, FAQs | Drafts from spec and tickets; tailors per audience | Accuracy, promises, tone | assist |
| Sales & support handover | Briefing and likely questions | Runs the session, hard questions, trust | **🧑 Human** |
| Adoption monitoring | Tracks usage; alerts on drops | Sets thresholds; decides the action | assist |
| Feedback & bug triage | **Tags, routes, de-duplicates** | Severity; customer communication | **⚡ Agent** |
| Outcome & ROI review | **Pulls the numbers**; drafts comparison to targets | Writes the story; **owns the verdict** | assist |

**Only 3 of 12 Build/Launch activities earned an agent**: backlog, UAT, feedback triage. Each is repetitive, multi-source and high-volume.

## My corrections (lessons from my own drafts)

- **Framing is the most human task**, not the AI's. Sizing is number work with human-checked assumptions.
- **"AI generates ROI" is wrong:** numbers come from finance and analytics data; AI compiles and explains; the human owns the verdict.
- **AI doesn't fix bugs:** it clusters and routes; engineers fix; the PM sets severity.
- **PRD:** the PM owns *what and why*; *how* is engineering; AI drafts.

## Prioritisation frameworks (raised by classmates)

- **MoSCoW:** Must / Should / Could / Won't (this time). Keep Musts to ~60% of effort; the "Won't" list stops scope creep.
- **RICE:** (Reach × Impact × Confidence) ÷ Effort.
- **Value vs effort 2×2:** quick wins, big bets, fill-ins, money pits.
- **Kano:** basic, performance, delighters. **ICE** for experiments. **WSJF** in SAFe programmes.
- AI can compute scores; the PM owns the inputs (impact and confidence are judgment) and the call.

## Takeaway

Don't ask "can AI do this task?" **Break the task into steps** and place each step: human, rule/tool, AI assist, or agent.

## Interview line

> "I decompose the work and place AI only where it adds value: humans keep judgment and accountability, rules and tools handle anything deterministic, AI assists with drafting and analysis, and I build an agent only when the work is multi-step, multi-source and high-volume. Most work lands in the assist bucket; an agent is the exception, not the default."
