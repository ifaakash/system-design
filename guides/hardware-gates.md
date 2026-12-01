# Hardware gates

You're open to buying hardware **only if it unlocks learning you can't get otherwise**. So purchases go through gates. At each gate you write an ADR ([template](../templates/adr.md)) answering:

1. **Problem:** What can't I learn or do right now? Be specific: name the experiment.
2. **Unlock:** Which concepts or experiments does this enable?
3. **Cheapest option:** Is there a $0 or near-$0 way to get 80% of it (VM, software, existing device)?
4. **Without it:** What do I lose if I skip it? Is that acceptable?
5. **Cost of ownership:** Power, noise, maintenance time, another thing that can break.

The ADR is itself design practice. Saying "no" is a valid result.

---

## Laptop paths (decided in Phase 0)

| | Path A — laptop works | Path B — laptop is dead |
|---|---|---|
| Phases 0–2 | Pi + laptop | Pi only (enough for Phases 0–2) |
| Phase 3+ | Laptop = Proxmox host | Open Gate 2 |
| Check | `smartctl` clean, memtest passes, ≥ 8 GB RAM | — |

If the internal disk is bad but the rest works, an inexpensive SSD replacement is a *repair*, not a gate. Note it in ADR 0001.

## Gate 1 — A network you control (end of Phase 1)

- **The limit you'll have hit:** The ISP router decides DHCP, DNS hand-out, port forwarding and segmentation. You can't experiment with routing, NAT, VLANs or DHCP options on hardware you don't own.
- **Candidate:** A small OpenWrt-capable travel router, set up as a *lab network* behind the ISP router (a double-NAT you control).
- **Unlocks:** Your own DHCP (options, reservations, lease behavior), your own DNS hand-out, NAT you configure, firewall zones, VLANs, routing between home and lab, and a realistic "edge" to break.
- **Cheaper alternatives to evaluate in the ADR:**
  - A USB-Ethernet adapter for the Pi, turning the Pi into a Linux router with nftables. Cheaper, but the Pi is then your router *and* your server.
  - A Linux router VM on Proxmox (path A only). Free, but VM networking adds a layer of indirection.
- **Say no if:** Phase 1 experiments were fully satisfying on host firewalls, and you'd rather spend the time on Phase 2.

## Gate 2 — A virtualization host (before Phase 3, path B only)

- **The limit you'll have hit:** Phase 3 needs several independent hosts to simulate partitions and replica failover. The Pi alone can't host that.
- **Candidate:** A used x86 mini PC with 16–32 GB RAM and an SSD.
- **Cheaper alternatives:** Multiple containers on the Pi with separate network namespaces (partial realism). Short-lived cloud VMs (pay per hour; turn them off).
- **Say no if:** A containers-on-Pi simulation lets you do the Phase 3 failure experiments convincingly.

## Gate 3 — A managed switch (optional, Phase 4)

- **The limit you'd hit:** Wanting real L2 segmentation (VLAN trunks to Proxmox, isolating an IoT/untrusted segment).
- **Candidate:** A small managed switch with 802.1Q VLAN support.
- **Say no if:** Gate 1 was "no", or Proxmox bridge VLANs cover what you want to learn.

## Things that do not pass a gate in the next 6 months

- A GPU. Inference mechanics can be learned on CPU with llama.cpp in Phase 6. If the month-6 direction ADR says AI infra, rent cloud GPUs by the hour first.
- Rack gear, NAS appliances, more Pis "for a real cluster". Three VMs teach the same distributed-systems lessons.
