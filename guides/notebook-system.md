# Notebook system

**Goal:** notes that help future-you debug and design, not a pile of disconnected facts. Keep it lightweight: markdown in this repo, paper sketches as photos, Git as history.

## Where things go

| You did... | Write... | Folder | Template |
|---|---|---|---|
| Ran a test to answer a question | Experiment note | `experiments/NNNN-slug.md` | [experiment](../templates/experiment.md) |
| Broke something (on purpose or not) and diagnosed it | Failure report | `failures/NNNN-slug.md` | [failure-investigation](../templates/failure-investigation.md) |
| Chose between options | ADR | `adrs/NNNN-slug.md` | [adr](../templates/adr.md) |
| Evaluated a technology in depth | Investigation | `investigations/<tech>.md` | [tech-investigation](../templates/tech-investigation.md) |
| Did the weekly design exercise | Design write-up | `design-exercises/YYYY-MM-DD-slug.md` | [design-exercise](../templates/design-exercise.md) |
| Finished a project/phase | Retrospective | `projects/NN-*/retro.md` | [retrospective](../templates/retrospective.md) |
| Now understand a concept | Concept note (short, evergreen) | `concepts/<concept>.md` | none: ≤ 1 page, a diagram + "how it works" + "how it fails" |
| Drew anything | Photo | `sketches/YYYY-MM-DD-<topic>-before\|after.jpg` | — |

Numbering: zero-padded 4-digit counters per folder (`0001`, `0002`, …). It's cheap and keeps things sorted.

## Linking conventions

- Every experiment/failure links its sketch(es) and the concept notes it touched.
- Concept notes link *back* to the experiments that taught them. That's how a concept note collects real evidence over time.
- ADRs link to the experiment that informed them.
- Use relative markdown links: `[TCP handshake](../concepts/tcp-handshake.md)`.

## The two fields that matter most

Every template has:
- **Mental model (drawn before):** your sketch and predictions, made *before* observing.
- **What my diagram got wrong:** the red-pen diff.

These two fields are the whole learning method. If you only have time to fill in two fields, fill in these.

## Why failure reports matter more than they look

In Phase 5 they become the **evaluation dataset** for the AI infra assistant. A well-written failure report (clear symptoms, evidence, root cause) is a labeled test case. Write them as if a stranger will be graded against them.

## Commit habit

Commit at the end of each session with a message that says what you learned, not what you did: `learned: drop vs reject timing on nftables`, not `add notes`. `git log --oneline` then becomes a learning journal.

## What not to do

- Don't copy documentation into notes. Link to it and write only what *you* observed or concluded.
- Don't build a tagging taxonomy. Folders + links are enough at this scale.
- Don't polish. A rough note written today beats a perfect note never written.
