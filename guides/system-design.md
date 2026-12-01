# System design — a framework you practice weekly

**Format:** one exercise a week, about 45 minutes, **on paper first**. Photograph it → `sketches/`. A short write-up → `design-exercises/` ([template](../templates/design-exercise.md)). Bring it for review. I'll challenge it rather than hand you the "ideal" answer.

## The reusable framework (work through it in order, and don't skip to boxes and arrows)

| # | Step | Questions you must answer |
|---|---|---|
| 1 | **Requirements** | What must it do (functional)? What qualities (latency, availability, durability, consistency)? What is explicitly *out* of scope? |
| 2 | **Constraints** | Budget, team size, existing systems, compliance, deadline. Constraints decide more than requirements do. |
| 3 | **Estimates** | Users → requests/sec (average *and* peak) → data per request → storage per day/year → bandwidth. Rough numbers, written down. |
| 4 | **API / interface** | What operations? Sync or async? What does the client wait for? |
| 5 | **Data model & storage** | What entities? Access patterns *first*, then the store. Read-heavy or write-heavy? What must never be lost? |
| 6 | **Components & data flow** | Draw the path of one write and one read end to end. Where is state? Where is it cached? |
| 7 | **Networking & edge** | DNS, LB, TLS termination, regions, what's public vs private. |
| 8 | **AuthN / AuthZ** | Who is the caller, how is that proven, and what may they do? Service-to-service identity? |
| 9 | **Scale** | Which component hits its limit first at 10×? 100×? What changes: vertical scaling, horizontal scaling, partitioning, caching, async processing? |
| 10 | **Failure modes** | For each component: what if it's down, slow, or wrong? What degrades gracefully, and what fails hard? Blast radius? |
| 11 | **Observability** | What are the SLIs? Which dashboard tells you "healthy" in 5 seconds? What alerts, and who gets paged? |
| 12 | **Security** | Attack surface, secrets, data at rest/in transit, least privilege, abuse (rate limiting). |
| 13 | **Cost** | What dominates cost? What happens to cost at 10×? |
| 14 | **Trade-offs & decision** | What did you give up, and why is that acceptable *for these constraints*? Which choice would you revisit first if requirements changed? |

> The step people skip is 3 (estimates). The step that separates seniors from juniors is 14 (trade-offs). The step that matters most in real life is 10 (failure).

## The constraint-escalation ladder

Take one system and push it up the ladder over several weeks. Re-draw at each rung, and red-pen what had to change.

| Rung | New constraint | What it usually forces you to learn |
|---|---|---|
| 1 | 100 users, one region, best effort | Simplicity. A single box is a valid answer. |
| 2 | 10,000 users | Connection pooling, caching, stateless app tier, LB |
| 3 | 10× traffic spike for 15 minutes | Autoscaling lag, queues as buffers, load shedding, rate limits |
| 4 | A dependency is down for 30 minutes | Timeouts, retries with jitter, circuit breaking, degraded modes |
| 5 | A dependency adds 500 ms of latency | Tail latency, fan-out amplification, async vs sync boundaries |
| 6 | Data grows 100× | Partitioning/sharding, archival, index cost, backfills |
| 7 | Users in 3 continents | Multi-region, data residency, consistency vs latency, DNS-based routing |
| 8 | 99.99% availability required | Error budgets, redundancy at every layer, deploy safety, cost of nines |

## Exercise sequence (6 months)

Pick from these; they overlap with what you're building, on purpose:

| Months | Systems | Ladder rungs |
|---|---|---|
| 1–2 | URL shortener, a DNS-based service discovery, `pulse` itself, a webhook delivery service | 1–3 |
| 3–4 | Rate limiter, job queue/scheduler, a link-in-bio platform (like your day job, so check it against reality), notification fan-out | 2–6 |
| 5–6 | Metrics/log ingestion pipeline, an LLM gateway (routing, caching, rate limiting, cost tracking), a model-serving platform, a multi-region read-heavy API | 4–8 |

## How we review (what to expect from me)

1. You present the requirements and estimates. I'll check the numbers first.
2. You walk through one write and one read. I'll ask "what if this is slow/down?" at each hop.
3. I'll push one ladder rung up and ask what breaks.
4. I'll call out complexity that your constraints don't justify. "Kafka for 100 users" is a fail, not a flex.
5. You write down the one trade-off you'd defend in an interview.

## Ground it in reality

Once a month, compare one of your designs with a real engineering write-up (company engineering blogs, post-mortems, the Google SRE book). Note where reality differed and why. Those differences teach more than the designs that matched.
