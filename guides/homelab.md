# Progressive homelab

**Rule:** add a component only when a problem forces it. Each stage has an exit test. Don't move on until you pass it.

## Starting hardware

| Device | Role | Notes |
|---|---|---|
| Raspberry Pi 5 + SSD | Always-on node: DNS, proxy, small services, later a K3s node | arm64. One Ethernet + WiFi. Tailscale already set up. |
| Old laptop (status unknown) | x86 hypervisor (Proxmox) if it revives | Phase 0 decides this: [ADR 0001](../adrs/), path A/B |
| Mac | Client, workstation, packet analysis (Wireshark) | Not a server. Keep it that way. |
| ISP router | Upstream. Limited control. | Treat as "the internet's edge you don't own" |

Purchases happen only through [hardware gates](hardware-gates.md).

---

## Stage 1 — Linux services & knowing your network (Phase 0–1)

- **Build:** A network map with real addresses. `pulse` v0 running on the Pi, reached by IP.
- **Why:** You can't debug a network you can't draw.
- **Problem it solves:** "Static IP via Tailscale" confusion. Not knowing what assigns what.
- **Concepts:** DHCP, private/CGNAT ranges, NAT, routes, sockets, `systemd` basics, SSH keys.
- **Decisions:** DHCP reservation (if the router allows it) vs static config on the Pi vs relying on DNS/overlay names. Write down the trade-off.
- **Experiments:** Project 01 Part 0 (0.1–0.5).
- **Failure tests:** Router reboot → which addresses change, and what breaks?
- **Exit test:** You can explain all three Pi addresses and predict what a router reboot does.

## Stage 2 — DNS, TLS, reverse proxy, host firewall, secure access (Phase 1)

- **Build:** CoreDNS for `lab.internal`, Caddy then Nginx, your own CA, default-deny nftables, raw WireGuard next to Tailscale.
- **Why:** Names, encryption and access control are what every managed service gives you (Route 53, ACM, ALB, security groups, Client VPN). Build each one by hand once.
- **Problem it solves:** Reach services by name, securely, only from where you intend.
- **Concepts:** DNS chain + caching, TLS + PKI, L4/L7 proxying, stateful firewalls, VPN cryptography and routing.
- **Decisions:** Where DNS lives, where TLS terminates, firewall default policy, the tailnet trust boundary.
- **Experiments:** Project 01 Part 1 (1.1–1.8).
- **Failure tests:** drop vs reject, stale DNS, an expired cert, the backend down, MTU.
- **Exit test:** Someone breaks one hop without telling you. You find which one in under 10 minutes and show the evidence.
- **Gate 1 decision** at the end of this stage.

## Stage 3 — Containers & single-node operations (Phase 2)

- **Build:** `pulse` v1 under systemd with resource limits → a hand-built container → Docker.
- **Why:** So that "container" means *namespaces + cgroups + an image*, not magic.
- **Problem it solves:** Process isolation, resource control, repeatable runtime.
- **Concepts:** Processes, PID 1, cgroups v2, namespaces, overlayfs, the OOM killer, logs and disk.
- **Decisions:** What supervises the process (systemd vs Docker restart policy), where logs go, limits.
- **Experiments:** See Phase 2 in [ROADMAP](../ROADMAP.md#phase-2--under-the-hood-weeks-710).
- **Failure tests:** OOM, disk-full, inode exhaustion, fd leak, crash loop, zombie.
- **Exit test:** Given a dead service and only `journalctl`, `dmesg` and `/proc`, you write the post-mortem timeline.

## Stage 4 — Virtualization & multiple hosts (Phase 3)

- **Build:** Proxmox on the laptop (path A) or the Gate 2 machine (path B). 3–4 VMs + the Pi = a small multi-host network.
- **Why:** Distributed failure (partitions, a slow dependency, a node dying) needs more than one machine.
- **Problem it solves:** Simulating independent hosts cheaply.
- **Concepts:** Hypervisor types, virtual NICs and bridges, VM vs container isolation, snapshots, overcommit.
- **Decisions:** Bridge vs NAT networking for VMs, how VMs reach the Pi, resource allocation.
- **Experiments:** Partition two VMs with nftables; add latency with `tc netem`; snapshot → break → roll back.
- **Failure tests:** Host memory overcommit, a VM disk filling the host, the bridge misconfigured.
- **Exit test:** You can draw the full L2/L3 path from a VM to the Pi and back, including the bridge.

## Stage 5 — Monitoring, logging, backups, recovery (Phase 3 → 4)

- **Build:** Prometheus + Grafana + Loki (node_exporter everywhere, `pulse` metrics), restic backups, a tested restore.
- **Why:** Phase 3 failures are invisible without metrics. A backup that has never been restored isn't a backup.
- **Problem it solves:** Seeing the system, and getting it back.
- **Concepts:** Pull vs push metrics, cardinality, retention, log indexing (Loki labels vs full-text), RPO/RTO, 3-2-1.
- **Decisions:** What to scrape, retention, where backups go (a second disk? the Mac? cloud object storage?), restore drill cadence.
- **Experiments:** Kill Prometheus. What do you lose? Restore Postgres to a new host and time it.
- **Failure tests:** The monitoring host down (who watches the watcher?), a full disk on the TSDB, a corrupt backup.
- **Exit test:** A timed restore drill, with an RTO you measured and wrote down.

## Stage 6 — K3s (Phase 4)

- **Build:** K3s across the Pi + VMs.
- **Why now, not earlier:** By now you'll have hit the problems it solves: multiple services, multiple nodes, two CPU architectures, manual deploys, restarts.
- **Concepts:** Reconcile loops, control plane, Services/kube-proxy, CNI, Ingress, probes.
- **Decisions:** Control-plane placement, the datastore (SQLite vs embedded etcd), CNI choice (keep the default unless you can name why).
- **Failure tests:** Node loss, the control plane down (do running pods keep running?), image pull failure from an architecture mismatch.
- **Exit test:** You can explain where a packet goes from Ingress to pod, and you can *show* the iptables/nftables rules that make it happen.

## Stage 7 — GitOps & platform (Phase 4)

- **Build:** Registry, multi-arch builds, Argo CD, SOPS secrets, a "new service" template.
- **Why:** Remove toil. Git becomes the source of truth.
- **Concepts:** Desired-state drift, pull-based deploys, secrets at rest, golden paths.
- **Decisions:** Repo structure (app vs config repos), promotion flow, secret handling.
- **Failure tests:** Bad deploy + rollback, registry down, drift, rebuild the cluster from Git alone.
- **Exit test:** Delete the cluster. Rebuild it to a working `pulse` from Git + backups, and time it.

## Stage 8 — AI-assisted operations (Phase 5–6)

- **Build:** A read-only MCP infra assistant over your telemetry. Later, approved actions. The ML model is served on the platform.
- **Why:** Everything above is now the context an AI operator needs, and the attack surface it has.
- **Concepts:** Tool permissions, prompt injection, evals, LLM tracing. ML lifecycle and drift.
- **Decisions:** Permission enforcement layer, workflow vs agent, approval UX.
- **Failure tests:** Injection via logs, wrong diagnosis, tool timeouts.
- **Exit test:** The assistant correctly diagnoses ≥ 7/10 of your past failure reports, with zero unauthorized actions in red-team tests.

---

## Topology evolution (sketch targets, not answers)

```
Stage 1–2:   Mac ──WiFi── ISP router ──── Pi (DNS, proxy, pulse)
                               └── internet ── Tailscale coord / DERP

Stage 4–5:   + laptop/Proxmox ── VMs (pg, redis, workers, monitoring)
             (Gate 1 yes → lab router between ISP router and lab devices)

Stage 6–8:   K3s: Pi (arm64) + VMs (x86) ── Argo CD ← Git
             assistant (MCP) ─read-only→ Prometheus / Loki / kube API
```
