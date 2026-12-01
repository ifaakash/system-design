# system-design — engineering notebook

A notebook for learning how systems work by building, breaking, and explaining them.
It's not a course tracker. Every file here should be useful to future-me debugging something real.

## The method (every experiment, every phase)

```
DRAW  →  PREDICT  →  BUILD / OBSERVE  →  DIFF THE DIAGRAM  →  WRITE IT DOWN
paper     "I expect     tcpdump, ss,        red pen on the        experiment /
sketch    X because Y"  logs, metrics       original sketch       failure / ADR
```

The red-pen diff is the learning. If the sketch was 100% right, the experiment was too easy.

## Current focus

| Slot | What | Where |
|---|---|---|
| **Primary** | Phase 0 → Project 01: *Follow the packet* | [projects/01-follow-the-packet](projects/01-follow-the-packet/README.md) |
| **Secondary** | K8s under the hood (Phase 1 track) | [guides/k8s-under-the-hood.md](guides/k8s-under-the-hood.md) |
| **Weekly** | One paper system-design exercise | [guides/system-design.md](guides/system-design.md) |
| **AI thread** | Phase 0: API key + spend cap, explain my evidence | [ROADMAP § AI thread](ROADMAP.md#the-ai-thread-ai-in-every-phase-not-just-at-the-end) |
| **Daily (no laptop)** | 10–20 min rotation + weekly AI radar | [guides/daily-afk.md](guides/daily-afk.md) |
| **Parked** | Everything else | [BACKLOG.md](BACKLOG.md) |

Update this table when the focus changes. If it lists more than one primary item, something is wrong.

## Map

| Need | File |
|---|---|
| The plan: profile, gaps, direction, 6-month phases, what to do this week | [ROADMAP.md](ROADMAP.md) |
| Homelab stages + exit criteria | [guides/homelab.md](guides/homelab.md) |
| When (and whether) to buy hardware | [guides/hardware-gates.md](guides/hardware-gates.md) |
| AI / MLOps exploration path | [guides/ai-mlops-path.md](guides/ai-mlops-path.md) |
| System design framework + constraint ladder | [guides/system-design.md](guides/system-design.md) |
| Weekly routine + resuming after a gap | [guides/routine.md](guides/routine.md) |
| Daily practice with no laptop + AI radar | [guides/daily-afk.md](guides/daily-afk.md) |
| Quick captures from phone | [inbox.md](inbox.md) |
| How this notebook is organised | [guides/notebook-system.md](guides/notebook-system.md) |
| Should I learn technology X? | [guides/tech-selection.md](guides/tech-selection.md) |
| Industry landscape (cited, claims tagged) | [guides/landscape-research.md](guides/landscape-research.md) |
| K8s internals secondary track | [guides/k8s-under-the-hood.md](guides/k8s-under-the-hood.md) |
| Templates | [templates/](templates/) |

## Folders

```
sketches/          photos/scans of paper diagrams — name: YYYY-MM-DD-<topic>-before.jpg / -after.jpg
experiments/       one file per experiment            (templates/experiment.md)
failures/          one file per failure investigated  (templates/failure-investigation.md)
adrs/              numbered decisions: 0001-*.md      (templates/adr.md)
investigations/    technology deep dives              (templates/tech-investigation.md)
design-exercises/  weekly paper designs, written up   (templates/design-exercise.md)
concepts/          short evergreen notes: "how TCP handshake works", "what a cgroup is"
projects/          one folder per project, with a retrospective at the end
```

## Original brief → where it's answered

| # | Section | File |
|---|---|---|
| 1–6 | Profile, strengths, gaps, domain map, direction, priorities | [ROADMAP.md](ROADMAP.md) |
| 7–8 | 6-month roadmap, project ladder | [ROADMAP.md](ROADMAP.md) |
| 9 | Progressive homelab | [guides/homelab.md](guides/homelab.md) |
| 10 | AI / MLOps path | [guides/ai-mlops-path.md](guides/ai-mlops-path.md) |
| 11 | System design framework | [guides/system-design.md](guides/system-design.md) |
| 12 | Weekly routine (+ daily practice with no laptop) | [guides/routine.md](guides/routine.md), [guides/daily-afk.md](guides/daily-afk.md) |
| 13 | Knowledge management | [guides/notebook-system.md](guides/notebook-system.md) + [templates/](templates/) |
| 14 | Technology exploration framework | [guides/tech-selection.md](guides/tech-selection.md) |
| 15 | What to start this week | [ROADMAP.md § 15](ROADMAP.md#15-what-to-start-this-week) |
| 16 | First project | [projects/01-follow-the-packet](projects/01-follow-the-packet/README.md) |
| — | Research (cited) | [guides/landscape-research.md](guides/landscape-research.md) |
