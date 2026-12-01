# Engineering landscape (researched Dec 2026)

**Tags:**
- **[Established]** — long-standing engineering practice with broad evidence.
- **[Trend]** — measured in recent surveys/research; direction is clear, durability isn't.
- **[Prediction]** — my reasoned extrapolation from the evidence. Could be wrong.
- **[Speculation]** — plausible, weakly supported. Don't plan around it.

Sources are primary (official reports, specs, research) unless noted. Survey numbers are self-reported, so treat them as directional. **Re-check before the month-6 direction ADR**, because this field moves fast.

---

## 1. AI-assisted software engineering

- **[Trend]** About 90% of software professionals use AI at work (DORA 2025, ~5,000 respondents). AI adoption now correlates with *higher* delivery throughput, but still with *instability* in software delivery. [DORA 2025 report][dora25], [Google Cloud announcement][dora25-blog]
- **[Trend]** DORA's central finding is that AI is an **amplifier**: it magnifies strong engineering systems and dysfunctional ones alike. Teams with loosely coupled architectures and fast feedback loops benefit most. [DORA 2025][dora25]
- **[Trend]** Trust is low even as usage rises. In the 2025 Stack Overflow survey, more developers distrust AI output accuracy (46%) than trust it (~33%). [Stack Overflow 2025 press release][so25]
- **[Trend]** Perceived and measured productivity can diverge. In METR's randomized controlled trial (16 experienced open-source developers on their own large repos, early-2025 tools), AI use made tasks **19% slower**, while the developers believed it made them ~20% faster. METR explicitly cautions against generalizing to all developers and settings. [METR study][metr]

**Implication for you:**
- **[Prediction]** Skills that get *amplified*: systems understanding, troubleshooting method, design judgment, verification (knowing whether output is right).
- **[Prediction]** Tasks most automated: boilerplate config, syntax lookup, first drafts of scripts and manifests.
- **[Prediction]** The METR result is the important warning for a learner. Feeling productive with AI is not the same as being productive. This is why the roadmap makes you **predict and diagnose first, then consult AI**.

## 2. Platform engineering

- **[Trend]** DORA 2025 reports ~90% of organizations use an internal developer platform and ~76% have dedicated platform teams. Platform quality correlates with an organization's ability to get value from AI. [DORA 2025][dora25], [Google Cloud announcement][dora25-blog]
- **[Established]** Treating the platform as a product (user feedback, clear task outcomes) is the recurring success factor in DORA's platform research. [DORA: platform engineering capability][dora-platform]

**Implication:**
- **[Prediction]** Platform + AI is a compounding combination, not a competing one. Phase 4 → Phase 5 is designed around this.

## 3. Kubernetes and AI infrastructure

- **[Trend]** 82% of container users run Kubernetes in production (up from 66% in 2023). 66% of organizations hosting generative AI models use Kubernetes for some or all inference. [CNCF Annual Survey 2025 announcement][cncf25], [report][cncf25-report]
- **[Trend]** AI in production is still early: only ~7% of organizations deploy models daily, over half don't train models at all, and 44% don't yet run AI/ML workloads on K8s. [CNCF 2025][cncf25]
- **[Prediction]** The near-term demand is in *running* models (serving, scaling, observing, securing inference) more than training them. That's infra work, and it favors your background over a data-science pivot.
- **[Speculation]** "AI infrastructure engineer" may become as distinct a role as "SRE" did. Plausible, but job titles are volatile. Choose based on what you enjoy in Phases 5–6.

## 4. Agents and tool use

- **[Established practice, current guidance]** Anthropic distinguishes *workflows* (LLMs and tools orchestrated through predefined code paths) from *agents* (the model directs its own process and tool use). It recommends starting with the simplest solution, often a direct API call or a workflow, and adding agent autonomy only when the task needs it. [Anthropic — Building effective agents][anthropic-agents]
- **[Trend]** The Model Context Protocol (MCP) has become a common standard for connecting models to tools. The 2026-07-28 spec revision moved to a stateless core (removing the initialize handshake and session header) and deprecated the older HTTP+SSE transport in favor of Streamable HTTP. [MCP spec][mcp-spec], [MCP 2026-07-28 release post][mcp-blog]. *Verify the current revision when you build in Phase 5. SDKs and specs move quickly.*
- **[Established, for security]** Prompt injection is the top risk in the OWASP Top 10 for LLM Applications, and "excessive agency" (too much functionality, permission or autonomy) is also listed. The mitigations are classic security: least privilege enforced *outside* the model, and separating untrusted content from instructions. [OWASP GenAI Top 10][owasp-llm]

**Implication:** Phase 5 builds a workflow first, then an agent, and measures both. Read-only access is enforced by RBAC, not by the prompt.

## 5. AI observability and MLOps tooling

- **[Trend]** OpenTelemetry has GenAI semantic conventions (model spans, agent spans, metrics, events), but as of late 2026 they're still in **Development** status, not Stable, and have moved to a dedicated repository. Expect attribute names to change. [OTel GenAI semconv][otel-genai], [semantic-conventions-genai repo][otel-genai-repo]
- **[Trend]** MLflow 3 repositioned MLflow around GenAI as well as classic ML: tracing, GenAI evaluation (including LLM judges) and prompt/app version tracking, alongside the classic tracking and registry. [MLflow 3 release][mlflow3], [MLflow 3 launch post][mlflow3-blog]

**Implication:** MLflow covers both Phase 5 (tracing) and Phase 6 (tracking/registry), so it's one tool to learn instead of two.

## 6. Reliability engineering (stable foundations)

- **[Established]** SLOs, error budgets, eliminating toil, blameless post-mortems. [Google SRE book][sre-book]
- **[Established]** USE method (Utilization, Saturation, Errors per resource) for systematic performance analysis. [Brendan Gregg — USE method][use]
- **[Established]** RED method (Rate, Errors, Duration per service) for request-driven services. [Grafana — RED method][red]

These don't change with AI trends. They're the method that makes you a better *user* of AI diagnosis, because you know what evidence to ask for.

---

## Summary for your direction decision

| Claim | Tag | Supports |
|---|---|---|
| AI amplifies existing engineering quality | Trend (DORA) | Systems depth first (Phases 0–4) |
| Platform quality ↔ AI value | Trend (DORA) | Platform before AI (Phase 4 → 5) |
| K8s is the dominant inference substrate | Trend (CNCF) | K8s internals as the secondary track |
| Orgs mostly run models, few train | Trend (CNCF) | AI *infra*, not data science |
| Perceived ≠ measured AI productivity | Trend (METR, one RCT) | Predict-first method; evals in Phase 5 |
| Agent security = least privilege outside the model | Established (OWASP) | RBAC-enforced read-only assistant |
| GenAI observability standards not yet stable | Trend (OTel) | Don't over-invest in one tracing schema |

[dora25]: https://dora.dev/dora-report-2025/
[dora25-blog]: https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report
[dora-platform]: https://dora.dev/capabilities/platform-engineering/
[so25]: https://stackoverflow.co/company/press/archive/stack-overflow-2025-developer-survey/
[metr]: https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/
[cncf25]: https://www.cncf.io/announcements/2026/01/20/kubernetes-established-as-the-de-facto-operating-system-for-ai-as-production-use-hits-82-in-2025-cncf-annual-cloud-native-survey/
[cncf25-report]: https://www.cncf.io/reports/the-cncf-annual-survey-2025/
[anthropic-agents]: https://www.anthropic.com/engineering/building-effective-agents
[mcp-spec]: https://modelcontextprotocol.io/specification/latest
[mcp-blog]: https://blog.modelcontextprotocol.io/posts/2026-07-28/
[owasp-llm]: https://genai.owasp.org/llm-top-10/
[otel-genai]: https://opentelemetry.io/docs/specs/semconv/gen-ai/
[otel-genai-repo]: https://github.com/open-telemetry/semantic-conventions-genai
[mlflow3]: https://mlflow.org/releases/3
[mlflow3-blog]: https://mlflow.org/blog/mlflow-3-launch
[sre-book]: https://sre.google/sre-book/table-of-contents/
[use]: https://www.brendangregg.com/usemethod.html
[red]: https://grafana.com/blog/2018/08/02/the-red-method-how-to-instrument-your-services/
