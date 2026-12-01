# Backlog

Interesting technologies parked until they solve a problem you have. Score them with the [rubric](guides/tech-selection.md) (0–16). Re-score monthly. Promote only through the rubric, and only by demoting something else.

| Technology | Problem it would solve | Score | Fits phase | Un-park trigger |
|---|---|---|---|---|
| Kafka | Ordered, replayable event log at scale | 8 | 3+ | A design exercise needs replay or multiple independent consumers |
| RabbitMQ | Routing-rich message broker | — | 3 | Redis lists/streams hit a limit you can name |
| Vault | Dynamic secrets, PKI, leasing | — | 4+ | SOPS stops being enough (dynamic DB creds, short-lived certs) |
| Keycloak | Central identity / SSO / OIDC | — | 4+ | More than 2 self-hosted UIs needing login |
| OPNsense / pfSense | Dedicated firewall/router OS | — | 1–2 | Gate 1 ADR says yes *and* hardware allows two NICs |
| ModSecurity + OWASP CRS | WAF in front of the proxy | — | 2+ | After Phase 1. A good investigation: compare it with AWS WAF using the 10-point framework |
| Suricata | IDS/IPS | — | 2+ | Gate 1 lab router exists (you need a place to see traffic) |
| Pi-hole | DNS filtering for the household | — | 1 | Only if CoreDNS is understood first. Pi-hole is a product, CoreDNS is the mechanism |
| MinIO | S3-compatible object storage | — | 4 | Backup or model-artifact storage needs an S3 API locally |
| Service mesh (Linkerd/Istio) | mTLS + traffic policy between services | — | — | Many services, multi-team. Not in this plan |
| eBPF / Cilium | Kernel-level networking and observability | — | 2/4 | Strong candidate after month 6 if the direction is platform/SRE |
| vLLM | High-throughput LLM serving | — | 6+ | Month-6 ADR says AI infra → time-boxed cloud-GPU experiment |
| OpenTelemetry Collector | Vendor-neutral telemetry pipeline | — | 3/5 | Traces across pulse services, or LLM span collection |
