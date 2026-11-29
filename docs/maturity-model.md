# The Zero-Trust Agency Maturity Model

**Version 0.2.0 — 2026-11-29.** The maturity model for an organization *practising* Zero-TAF. **Placement decision (2026-11-29):** the model's content lives here, with the adoption methodology it measures; packaging it into the Assessment-Models ecosystem (a conforming `maturity-model-zero-trust-agency` repository under their repository standard, registered in their assessment-registry) is recorded as the owner-gated follow-up. Content authority stays with the trust programme; packaging standardization is theirs.

## What maturity grades — and what it does not

Tough Grades (TG-0..TG-4) attach to **mandates and decision classes** — the assurance of delegated decisions. Maturity (AM-0..AM-5) attaches to **the practising organization** — how far the five-stage methodology is institutionalised. They are different axes and neither substitutes for the other: an organization can run one TG-3 decision class (maturity AM-2) or be AM-4 with a long tail of TG-1 classes. The honest pairing is reported as a matrix, not a single number.

## The levels

| Level | Name | The organization... | Evidence to claim it |
|---|---|---|---|
| AM-0 | Unaware | Has agents acting on standing privilege with no decision inventory. | (none — this is the honest default) |
| AM-1 | Inventorying | Has enumerated agents and decision classes; scored the five risk axes; knows where standing privilege lives. Stage 1 begun. | The agent-and-decision inventory, current within a quarter. |
| AM-2 | Mandating | Every consequential decision class has a mandate with a named chain root and a target grade; tooling chosen. Stages 1–2 done. | The mandate register; grade targets set conservatively. |
| AM-3 | Instrumenting | The decision point runs in shadow mode on the highest-scoring classes; evidence flows to an append-only store; credentials brokered post-authorisation. Stage 3 done. | Shadow-mode decision records in the evidence export; grade register marked shadow (ENF-8). |
| AM-4 | Proving | Must-fail runs pass; grades assigned on evidence; behavioural baselines exist; first classes enforced. Stage 4 done. | ztaf-audit grade cards (PASS at claimed grades); eval baselines; the shadow→enforce transition records. |
| AM-5 | Operating | Enforced classes operate with oversight on cases; incidents demote grades and are re-proven; the inventory is re-swept on estate change; the practice spreads to new domains without heroics. Stage 5 is the steady state. | Continuous: fresh audit reports per class, incident-demotion records, the rolling inventory. |

## Scoring rules

1. A level is claimed **only with its evidence** (ASM-3 discipline applied to ourselves); maturity inflation is a conformance failure of the practice, not a reporting choice.
2. Levels are cumulative: AM-4 claims AM-1..3 artifacts too.
3. The unit of maturity is the **domain** (a scoped estate, e.g. "payments", "RAN fault management") — an organization reports a per-domain matrix, and the honest headline is the minimum across consequential domains.
4. Regression is normal and recorded: an incident that demotes a class's grade re-opens Stage 4 for that domain (AM-4 → AM-3 for the affected domain until re-proven).
