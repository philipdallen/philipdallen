# Philip Allen — evidence index

**Technical program & delivery-operations practitioner working AI-first** — AI workflow design, evaluation, and
automation over six years of B2B SaaS delivery (RegTech, FinTech, LibTech), now public health at the NY
State Donate Life Registry. I build and operate the controls that make agent-produced work trustworthy.

This page is an **evidence index, not a claim sheet**: read down the order, hand the pointers to an agent.
Each public claim carries a numbered reference pinned to the commit it was read at, and every line states
what it does *not* claim.

Everything here is agent-implemented under my direction: agents implement, I specify, review, and verify.
Public artifacts are checkable; private ones are described, not linked. No priority claim — where timing
matters I say "early in practice" aloud, and call it transfer, not invention.

## The order I built it

| # | What it is | Evidence (repo · dates · artifact) | Not claimed |
|---|---|---|---|
| 1 | **Checker.** A Lean 4 pipeline where agents draft and the kernel decides; PleaNP is the same on the P vs NP barrier landscape. | Maith [1] · 2026-07→ · MetaExtractor, GraphEquivalence; PleaNP [2] · 2026-08→ · barrier infrastructure | that I wrote the proofs, or that I am a mathematician; no novel-mathematics claim |
| 2 | **Governance.** Program governance before automation: a metric contract, an SLO, portfolio and risk registers, an operating cadence. | portfolio-ops · 2026-09-20→ · metric contract, SLO, registers (private; described, not linked) | team scale or organizational authority |
| 3 | **Human surface.** A voice-first console where a human decides; blockers surface to a person, not a bot. | portfolio-ops · 2026-09-27→ · voice-first blocker console (private) | production adoption or users |
| 4 | **Reversibility.** Decisions are append-only records you can roll back like code. | portfolio-ops · 2026-11-09→ · recorder and register (private) | formal correctness of the record |
| 5 | **Control room.** A newsroom-style control room: one context on air, deterministic switching, barge-in, typed controls. | portfolio-ops · 2026-11-18→ · control-room docs to voice companion (private) | that it is finished or shipped |
| 6 | **Automation.** A guarded software factory that turns issues/tasks into worker branches, draft PRs, and run records; draft-only, gated, never merges. | factory · 2026-12-24→ (private; described, not linked) | merged autonomy, or that it ships to production |
| — | **Frontier, in progress.** A prose-based proof language over a versioned, Dafny-derived dictionary; negative results kept, not validated. | Prism · 2026-11-16→ (private; described, not linked; at most one sanitized experiment on request) | that it works, or that it is adopted |

**Public board:** HuB [5] — a read-only view of whether the machine is running. It observes the operations; it is not them.

## Public evidence (the lab)
- Maith [1] · PleaNP [2] — the checker (Lean 4).
- ephapse [3] · rubato [4] — research programs on the same controls.

## References (pinned, read 2026-12-28)
1. [Maith](https://github.com/philipdallen/Maith) — README pinned at [`ab3d90ea8c`](https://github.com/philipdallen/Maith/blob/ab3d90ea8c212418580d47fe17fe3dbd358641d2/README.md) (read 2026-12-28).
2. [PleaNP](https://github.com/philipdallen/PleaNP) — README pinned at [`5dd04b7d17`](https://github.com/philipdallen/PleaNP/blob/5dd04b7d17c532b1fbaaafc29bdccec8a50cc213/README.md) (read 2026-12-28).
3. [ephapse](https://github.com/philipdallen/ephapse) — README pinned at [`fdd3100832`](https://github.com/philipdallen/ephapse/blob/fdd31008321acdc5cf2940f2d93c9100cb1c521f/README.md) (read 2026-12-28).
4. [rubato](https://github.com/philipdallen/rubato) — README pinned at [`16dca17bc5`](https://github.com/philipdallen/rubato/blob/16dca17bc5a14e9a371f2661a58158db5c23d8e3/README.md) (read 2026-12-28).
5. [HuB](https://github.com/philipdallen/HuB) — README pinned at [`549f378da9`](https://github.com/philipdallen/HuB/blob/549f378da971482243a65a23f2ce813774fa319a/README.md) (read 2026-12-28).

## Loose ends, kept
Dead ends, repairs, and silent failures (for example, calibration batches dying without an error) stay
in the record. Negatives are part of the evidence, not hidden.

## What this is not
Not assertions to be taken on faith. Not a priority claim. Not a product pitch. If a line cannot be
checked, it is marked described, not linked; and the one thing I ask you to weigh is what I actually
did — direct, specify, and validate.
