# Project 01 — Follow the packet

**Phases:** 0 + 1 (weeks 1–6) · **Homelab stages:** 1–2 · **Secondary track:** [K8s networking internals](../../guides/k8s-under-the-hood.md#phase-1--how-a-service-becomes-packets)

## Scenario

You run a small internal service, `pulse`, on your Raspberry Pi. You want to reach it from your Mac:

- by **name**, not IP: `pulse.lab.internal`
- over **HTTPS**, with a certificate your devices trust
- **from home and from outside** (via your tailnet)
- with **only the ports you intend** open on the Pi

Then a friend says "it doesn't load for me". You need to find *which hop* failed, prove it with evidence, and fix it in under 10 minutes.

## Objectives (capabilities, not tools)

By the end you can:

1. Explain the three addresses your Pi has (LAN, WAN/public, tailnet), who assigns each, and what breaks when each one changes.
2. Trace one HTTPS request through every hop: DNS → routing → firewall → TCP → TLS → proxy → app. Show packet or log evidence for each.
3. Predict the symptom of a failure at each hop *before* you trigger it, and be right most of the time.
4. Explain what Tailscale automates by having set up the same thing with raw WireGuard.
5. Make and record a hardware decision (Gate 1) with an ADR.

## Constraints

- **Hardware:** Pi 5 (one Ethernet port + WiFi) and your Mac. The laptop is used if Phase 0 revives it.
- **Network:** ISP router, no static LAN IP, limited control. You *cannot* assume router changes are possible.
- **Budget:** no purchases during this project. Gate 1 is *decided* at the end, not bought at the start.
- **Time:** about 6 weeks at 4–6 h/week. Write-ups count as part of the work, not extra.

---

## Part 0 — Baseline (weeks 1–2)

### Draw first (before any command)

On paper, draw your home network as you currently believe it is:
- every device (Mac, Pi, phone, router, ISP, the internet, Tailscale's coordination server, a DERP relay)
- every IP address you *think* each one has
- arrows for how your Mac reaches the Pi (a) at home via LAN IP and (b) via Tailscale IP

Photograph it → `sketches/YYYY-MM-DD-home-network-before.jpg`

### Predict (write these down before checking)

1. Which device assigned the Pi's LAN IP, and roughly when does that lease expire?
2. Is your router's WAN IP the same as the IP that websites see? (If not, what's in between?)
3. When your Mac (at home) pings the Pi's `100.x` address, does the packet leave your house?
4. If the router reboots and hands the Pi a new LAN IP, what still works and what breaks?

### Experiments

| # | Question | Evidence to collect |
|---|---|---|
| 0.1 | What are all the Pi's addresses? | `ip -br addr`, `ip route`, `tailscale ip` |
| 0.2 | Who gave out the LAN IP? | Router DHCP lease table; on the Pi: `journalctl` / NetworkManager lease info |
| 0.3 | Am I behind CGNAT? | Router WAN IP vs `curl -s ifconfig.me`. Is the WAN IP in `100.64.0.0/10`? |
| 0.4 | Direct or relayed tailnet path? | `tailscale status`, `tailscale ping <pi>`, `tailscale netcheck` |
| 0.5 | Does tailnet traffic between two home devices leave the LAN? | `tcpdump -i any -n udp port 41641` on the Pi while pinging its `100.x` from the Mac. What source IP do you see? |

### Laptop revival (path A / B)

1. Flash a live Linux USB (any mainstream distro).
2. Boot it. Does it reach a desktop or shell? Does it see the internal disk (`lsblk`)?
3. `smartctl -a /dev/<disk>`: look at reallocated/pending sectors, power-on hours and the overall verdict.
4. Run memtest86+ for at least one full pass (overnight is fine).
5. Write `adrs/0001-laptop-path.md`:
   - **Path A** (it works): it becomes the x86 Proxmox node in Phase 3. Note RAM and disk health.
   - **Path B** (it doesn't): stay Pi-only through Phase 2, and open [Gate 2](../../guides/hardware-gates.md) before Phase 3.

### Done when

Your red-pen diagram matches the evidence, `experiments/0001-what-is-my-ip.md` is written, and ADR 0001 exists.

---

## Part 1 — Follow the packet (weeks 3–6)

### Architecture challenge — answer before building

Draw your target design on paper, then answer these in writing at the bottom of this file. **Don't look up a reference architecture first.**

1. **DNS:** Who is authoritative for `lab.internal`? How do clients on your LAN find that server? How do clients on your tailnet find it? (Hint: you may not control your router's DHCP DNS option. What other levers exist?)
2. **Why `.internal`?** Why not `.local` or a made-up TLD like `.lab`? (Look up what `.local` is reserved for, and what happens to an invented TLD if it's ever delegated.)
3. **TLS:** Where does TLS terminate? What talks to the app, and over what? Is that hop encrypted? Should it be?
4. **Trust:** How does your Mac come to trust your certificate? What does a device that *doesn't* trust your CA see?
5. **Firewall:** List exactly which ports should be reachable on the Pi, from which source networks. Is that a host firewall on the Pi, or something else? What's the default policy?
6. **Remote access:** Today it's Tailscale. What does Tailscale do that plain WireGuard doesn't? What's the trust boundary? Who could reach `pulse` if your Tailscale account were compromised?
7. **Single points of failure:** If the Pi's DNS server is down, what breaks? Only `pulse`, or *all* DNS for clients pointed at it?

> Write your answers below under **My design**, then we review. Expect pushback. The first design is supposed to have holes.

### Experiments (each one: draw → predict → observe → red-pen)

| # | Experiment | What you should be able to explain afterwards |
|---|---|---|
| 1.1 | `curl http://<LAN-IP>:8080` vs `curl http://pulse.lab.internal:8080` with tcpdump running | Where the DNS query went, what was asked, what came back, and the full handshake |
| 1.2 | Change the record's IP while a client has it cached; watch with `dig` until it updates | TTL, negative caching, which caches exist (app, OS resolver, your DNS server) |
| 1.3 | Capture a full TCP lifecycle: SYN, SYN-ACK, ACK … FIN. Then connect to a closed port | Handshake, sequence numbers, RST vs timeout |
| 1.4 | Put Caddy in front, with automatic internal TLS. Then redo it with Nginx and a cert from your own CA | What "automatic HTTPS" automated: key generation, CSR, signing, chain, renewal |
| 1.5 | `openssl s_client -connect ... -servername ...` with and without your CA trusted | Chain validation, SNI, which hostname check fails |
| 1.6 | L4 (TCP stream) vs L7 (HTTP) proxying of the same app | What the proxy can see and do at each layer: headers, paths, TLS passthrough |
| 1.7 | Default-deny nftables on the Pi; allow only what your design says | Stateful filtering, `ct state established,related`, rule counters |
| 1.8 | Raw WireGuard tunnel Mac ↔ Pi, alongside Tailscale | Keys, `AllowedIPs` as routing, what NAT traversal and DERP add |

### Failure scenarios (predict the symptom first, then break it)

| Break this | Predict: what does the client see, and how fast? |
|---|---|
| nftables `drop` on 443 | |
| nftables `reject` on 443 | |
| DNS record points at the wrong IP, with TTL 3600 | |
| DNS server stopped | |
| Expired certificate (issue one valid for 1 minute) | |
| App stopped, proxy still running | |
| App bound to `127.0.0.1` only, proxy on another host | |
| WireGuard MTU set too high, then a large response | |

Each one gets a write-up in `failures/` ([template](../../templates/failure-investigation.md)). At least 4 are required. The MTU one is the most interesting.

### Observability toolkit for this project

`tcpdump -i any -nn`, Wireshark, `ss -tanp`, `conntrack -L`, `dig +trace` / `dig @server`, `curl -v --resolve`, `openssl s_client`, `nft list ruleset` (with counters), and the proxy access/error logs.

### AI use in this project

| Delegate | Do yourself first |
|---|---|
| nftables / Caddyfile / Nginx syntax | The architecture answers above |
| "What does this Wireshark field mean?" | Every failure prediction |
| Generating a short-lived test cert | Every diagnosis. Write your hypothesis, *then* ask AI, then compare |

### Deliverables

- [ ] `https://pulse.lab.internal` works from the Mac (LAN and tailnet) with a trusted cert
- [ ] `concepts/request-lifecycle.md`: the full trace, with your corrected diagram
- [ ] ≥ 4 failure reports in `failures/`
- [ ] ADRs: DNS design, TLS/CA approach, firewall policy
- [ ] **Gate 1 ADR**: does a lab router you control unlock enough to justify buying one? ([hardware-gates](../../guides/hardware-gates.md))
- [ ] Retrospective ([template](../../templates/retrospective.md))

### Extension

Phase 2 puts `pulse` under systemd and then in a container you build by hand. Later, K8s Ingress, CoreDNS and Services will feel familiar, because you've built each piece by hand here.

---

## My design

*(Your answers to the architecture challenge go here. Sketch → `sketches/`, link it here.)*
