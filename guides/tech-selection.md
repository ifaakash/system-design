# Technology selection & investigation

You're naturally curious. That's an asset, and the main risk to this plan. This file is the filter.

## Part 1 — Should I explore this technology? (5-minute rubric)

Score each 0–2. Write the score in [BACKLOG.md](../BACKLOG.md).

| # | Question | 0 | 1 | 2 |
|---|---|---|---|---|
| 1 | Does it solve a problem I **currently** have? | No | A problem I'll have soon | Yes, I'm blocked right now |
| 2 | Does it deepen an important **fundamental**? | Pure tool knowledge | Somewhat | It exposes a mechanism (networking, OS, consistency…) |
| 3 | Is it relevant to my **long-term direction**? | No | Maybe | Clearly |
| 4 | Can I **experiment** with it on my hardware? | No | Partially | Yes, cheaply |
| 5 | Does it **build on** what I know? | Totally new stack | Some overlap | Direct extension |
| 6 | Is there a **better thing to learn first**? | Yes, clearly | Maybe | No, this is the prerequisite |
| 7 | **Genuinely useful** or just trending? | Mostly hype | Unclear | Proven in production, documented by engineers who run it |
| 8 | **Learning value ÷ time** | Weeks for little | Fair | High insight per hour |

**Decision:**
- **≥ 13 and it fits the current phase** → it can become the next experiment.
- **≥ 13 but doesn't fit the phase** → backlog, tagged with the phase where it would fit.
- **9–12** → backlog.
- **≤ 8** → note it as "seen" and let it go.
- **Hard rule:** if question 1 scores 0, it doesn't enter the primary project, whatever the total.

**Focus limits:** 1 primary project · 1 secondary track · 1 weekly design exercise. Promoting something means demoting something else.

## Part 2 — Technology Investigation Framework (10 points)

Use this when a technology *passes* the rubric and you want to understand it rather than just deploy it. The output goes to `investigations/<tech>.md` ([template](../templates/tech-investigation.md)). Start with a paper sketch of how you think it works.

| # | Lens | Questions |
|---|---|---|
| 1 | **Problem** | What problem does it solve? What would happen if it didn't exist? |
| 2 | **Before** | How did engineers solve this without it? What would a basic hand-rolled version look like? (Build the basic version if it's cheap; it's the fastest way to understand the real thing.) |
| 3 | **Architecture** | Components, how they interact, key concepts. Draw it. |
| 4 | **Data flow** | What enters, how it moves, where it's stored, what happens to it. |
| 5 | **Failure** | What can fail? What if a dependency is unavailable? How does it behave during failure? How would I diagnose it? |
| 6 | **Scale** | Behavior at small scale; what changes at large scale; bottlenecks; architectural changes required. |
| 7 | **Security** | Who can access it, which permissions are needed, attack surface, how to secure it. |
| 8 | **Alternatives** | What else solves this, how they differ, and when I'd choose each. |
| 9 | **Cloud** | The AWS-managed version vs self-hosted/open-source. What are the trade-offs (cost, control, ops burden, lock-in)? |
| 10 | **Trade-offs** | What complexity it introduces, what benefit it provides, what problems it solves, what problems it *creates*. |

**Scope it:** an investigation is 1–3 sessions, not a month. If you can't fill in Failure and Trade-offs from your own experiments, you haven't finished. If you can fill in everything from docs alone, you skipped the experiments.

## Worked example (scored for you, so you can calibrate)

**"Should I learn Kafka now?"** (Phase 1)
Problem now: 0 · Fundamental: 2 (logs, partitions, consumer groups) · Direction: 1 · Experiment: 1 (heavy on a Pi) · Builds on: 1 · Better first: 0 (queues + idempotency with Redis/Postgres first) · Useful: 2 · Value/time: 1 → **8** → seen, let go. Re-score in Phase 3 *if* a design exercise needs a replayable log.
