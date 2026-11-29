# ztaf-adoption

The adoption methodology for the Zero-Trust Agent Framework: the staged practice model by which an organization adopts and operates zero-trust agency — inventory, mandates, decision points, evidence, and Tough Grades — with the full playbook, the practice maturity model, and worked scenario patterns.

| Field | Value |
|---|---|
| Authority | Normative for Zero-TAF adoption practice (methodology level) |
| Tier | T1 |
| Wave | W1 (methodology) · extended W6 (playbook, maturity model, scenarios — CR-ZTAF-008) |
| Version | 0.2.0 |
| Status | Active |
| Licence | MIT |

## What this repository owns

- `docs/adoption-methodology.md` — the five-stage methodology (Inventory → Mandate → Instrument → Prove → Operate), roles, anti-patterns, and the first-90-days quick start.
- `docs/playbook.md` — the operating procedures: roles in the org chart, stage-by-stage practice, federation beyond the first domain, procurement guidance, the incident runbook.
- `docs/maturity-model.md` — the **Zero-Trust Agency Maturity Model (AM-0..AM-5)** for the practising organization — a distinct axis from the Tough Grades, which grade delegated decisions, not organizations.
- `docs/scenarios/` — worked adoption patterns, all rebuilt from first principles: [enterprise](docs/scenarios/enterprise.md) (multi-domain federation), [government](docs/scenarios/government.md) (public-sector accountability and anchoring), [CSP](docs/scenarios/csp.md) (network-operations fleet, scaling the RAN exemplar).

## What this repository does not own

- The definition of Zero-TAF — [ztaf-foundations](https://github.com/Zero-TAF/ztaf-foundations).
- Normative clauses — [ztaf-spec](https://github.com/Zero-TAF/ztaf-spec). This methodology is practice guidance; it does not issue conformance requirements.
- The certification of anyone — the scheme plan lives in `ztaf-governance/plans/`; nothing here certifies.
- The maturity model's *packaging* into the Assessment-Models ecosystem — recorded as an owner-gated follow-up (content authority stays here).

## The maturity-placement decision (2026-11-29)

The owner deferred the placement question on 2026-11-22; on 2026-11-29 the recommended split was executed: **content authority in this repository**, with a conforming `maturity-model-zero-trust-agency` package in the Assessment-Models ecosystem (their repository standard + registry) recorded as the next owner-gated step. Revisitable by CR.
