# Daily practice away from the keyboard (10–20 min)

For days without the laptop or lab: commuting, travel, lunch, a tired evening. All you need is a phone and a paper notebook. It's optional and cumulative, and **it doesn't replace the weekend build**. It keeps the thread alive so you never have to "catch up".

**Rules**
- 10–20 minutes, one activity. Stop when the timer ends.
- Capture **one line** in [inbox.md](../inbox.md) (GitHub mobile, or a phone note you paste in later). Triage it on the weekend.
- On days with a weekday lab session, skip this. The session counts.

## Weekly rotation (default; swap days freely)

| Day | Activity | Why it works |
|---|---|---|
| **Mon** | **Redraw from memory.** Redraw the system you're building (or one concept: the TLS handshake, the path of a K8s Service) with no notes. Then check. The gaps are your review list. | Retrieval practice. Recalling beats re-reading. |
| **Tue** | **Predict the symptom.** Write 3 failure cards: *"If ___ breaks, the client sees ___ after ___ seconds, and I'd confirm it with ___."* Test one at your next lab session. | Trains the core troubleshooting skill: hypothesis before evidence. |
| **Wed** | **AI Socratic tutor.** An LLM on your phone quizzes you on the current phase's concept (prompt below). You answer, it probes. | Uses AI to sharpen your thinking instead of replacing it. |
| **Thu** | **Read one real thing.** A public post-mortem, an RFC section, or the docs page for your next experiment. Write: what failed, how it was detected, what you'd have checked first. | Real failures beat invented ones. |
| **Fri** | **Napkin math / design kata.** 10-minute mini design on paper with estimates: "a webhook service for 1M events/day: req/s, storage/month, what breaks first?" | Estimation is the step most people skip. |
| **Sat/Sun** | Usually hands-on days. If not: an **AI tabletop incident** (prompt below), plus the **weekly AI radar**. | Incident practice with no lab required. |
| **Any day** | **Explain it out loud.** A 2-minute voice memo explaining a concept to a junior engineer. Where you stumble is the gap. | The Feynman technique: fluency ≠ understanding. |

## Copy-paste prompts

**Socratic tutor (Wed)**
```
I'm learning <concept, e.g. "how a TLS 1.3 handshake works"> as a DevOps engineer.
Quiz me one question at a time, starting easy and getting harder. Do NOT give me the
answer — when I'm wrong or vague, ask a follow-up question that exposes the gap.
After 6 questions, summarise what I seem to understand and what I don't.
```

**Tabletop incident (weekend)**
```
Act as my homelab during an incident. Setup: <paste the current topology from your notes>.
Pick a realistic hidden failure (don't tell me). Describe only the user-visible symptom.
I'll ask for evidence by naming commands (e.g. `ss -tanp`, `dig`, `journalctl -u pulse`);
reply with plausible output only. Don't hint. When I state a root cause, tell me if I'm
right, then show the cleanest diagnostic path I could have taken.
```
> Caveat: simulated command output can be unrealistic. Use this to practice the *reasoning*. Check any surprising "fact" in the lab.

**Design interviewer (Fri, optional)**
```
Interview me on designing <system> for <constraint>. Ask for requirements and estimates
first. Push back on every component with "what if this is slow or down?". Don't propose
a design yourself. End by naming the weakest part of my design.
```

## What to read, by phase (Thu)

Primary sources and engineering write-ups. Pick one short section, not a whole document.

| Phase | Read |
|---|---|
| 0–1 Networking | [RFC 9293 (TCP)](https://www.rfc-editor.org/rfc/rfc9293), the state machine section · [RFC 8446 (TLS 1.3)](https://www.rfc-editor.org/rfc/rfc8446), the §2 protocol overview · [Tailscale: How NAT traversal works](https://tailscale.com/blog/how-nat-traversal-works) · [WireGuard whitepaper](https://www.wireguard.com/papers/wireguard.pdf) |
| 2 Linux | `man 7 cgroups`, `man 7 namespaces` (readable on the web) · [Brendan Gregg: USE method](https://www.brendangregg.com/usemethod.html) |
| 3 State & failure | [Google SRE book](https://sre.google/sre-book/table-of-contents/), chapters on handling overload and cascading failures · [AWS Builders' Library](https://aws.amazon.com/builders-library/): timeouts, retries and backoff with jitter · [SRE Workbook: alerting on SLOs](https://sre.google/workbook/alerting-on-slos/) |
| 4 Platform | [Kubernetes docs: controllers](https://kubernetes.io/docs/concepts/architecture/controller/) · [Argo CD architecture](https://argo-cd.readthedocs.io/en/stable/operator-manual/architecture/) |
| 5–6 AI | [Anthropic: Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) · [OWASP GenAI Top 10](https://genai.owasp.org/llm-top-10/) · [MCP spec overview](https://modelcontextprotocol.io/specification/latest) |
| Any time | Public post-mortems: [danluu/post-mortems](https://github.com/danluu/post-mortems), a curated list of real incidents |

## Weekly AI radar (15 min)

This is how you keep up without falling for hype. Do it once a week, on your phone.

1. **Sources, primary only:** release notes/changelogs for tools in your roadmap (Kubernetes, Prometheus, MLflow, the MCP spec), announcements from the model provider you use, and at most one survey or research item.
2. **One question per item:** *"Does this change a decision in my roadmap or my lab?"*
   - Usually the answer is no, so let it go.
   - If yes, add one line to [inbox.md](../inbox.md).
3. **Monthly:** promote inbox items into [landscape-research](landscape-research.md) with a tag ([Established]/[Trend]/[Prediction]/[Speculation]), or into [BACKLOG](../BACKLOG.md) with a rubric score.

Using AI to summarize long release notes is fine. Read the original for anything that would change a decision.
