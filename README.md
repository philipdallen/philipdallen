# Philip Allen

**An evidence index, not a claim sheet.** A human reads down the order; your agent checks the pointers. Every line says what it does *not* claim.

I direct agent-implemented work: I specify, review, and verify, and agents do most of the implementation. Public artifacts below are checkable; private ones are described, not linked. I make no priority claim here. Where timing matters I say "early in practice" out loud, and call it transfer, not invention.

## The order I built it

| # | What it is | Evidence (repo · dates · artifact) | Not claimed |
|---|---|---|---|
| 1 | **Checker.** A Lean 4 pipeline where agents draft and the kernel decides, directed by a non-mathematician. | [Maith](https://github.com/philipdallen/Maith) · 2026-07→ · `MetaExtractor`, `GraphEquivalence`; [PleaNP](https://github.com/philipdallen/PleaNP) · 2026-08→ · barrier infrastructure | that I wrote the proofs, or that I am a mathematician; no novel-mathematics claim |
| 2 | **Governance.** Program governance before automation: a metric contract, an SLO, portfolio and risk registers, an operating cadence. | portfolio-ops · 2026-09-20→ · metric contract, SLO, registers (private; described, not linked) | team scale or organizational authority |
| 3 | **Human surface.** A voice-first console where a human decides; blockers surface to a person, not a bot. | portfolio-ops · 2026-09-27→ · voice-first blocker console (private) | production adoption or users |
| 4 | **Reversibility.** Decisions are append-only records you can roll back like code. | portfolio-ops · 2026-11-09→ · recorder and register (private) | formal correctness of the record |
| 5 | **Control room.** A newsroom-style control room: one context on air, deterministic switching, barge-in, typed controls. | portfolio-ops · 2026-11-18→ · control-room docs to voice companion (private) | that it is finished or shipped |
| 6 | **Automation.** A software factory that runs under the console: task pools, a brief (goal/files/verify) and a two-phase gate, draft-only PRs (never merges), layer-E records. | portfolio-ops · 2026-12-24→ · factory plus brief and gate protocols (private) | merged autonomy; it opens drafts and stops |
| 7 | **Frontier, in progress.** A prose-based proof language over a versioned, Dafny-derived dictionary; negative results kept, not validated. | Prism · 2026-11-16→ (private; described, not linked; at most one sanitized experiment on request) | that it works, or that it is adopted |

**Public board:** [HuB](https://github.com/philipdallen/HuB) — a read-only view of whether the machine is running. It observes the operations; it is not them.

## Public evidence
- [Maith](https://github.com/philipdallen/Maith) — the checker.
- [PleaNP](https://github.com/philipdallen/PleaNP) — the checker, alongside Maith.

## Loose ends, kept
Dead ends, repairs, and silent failures (for example, calibration batches dying without an error) stay in the record. The negatives are part of the evidence, not hidden.

## What this is not
Not a list of assertions to be taken on faith. Not a priority claim. Not a product pitch. If a line cannot be checked, it is marked described, not linked; and the thing I actually did, direct and specify and validate, is the only thing I ask you to weigh.
