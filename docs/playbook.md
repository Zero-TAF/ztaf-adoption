# The Zero-TAF Adoption Playbook

**Version 0.2.0 — 2026-11-29.** The stage-by-stage operating procedures behind the [five-stage methodology](adoption-methodology.md): how the practice is organised, rolled out beyond the first domain, audited, and recovered from incidents. Normative-free — this is practice guidance; the clauses live in ztaf-spec.

## 1. Operating model — roles in the org chart

The methodology's five roles map onto ordinary functions; no new department is required.

| Role | Typical home | What they own day-to-day |
|---|---|---|
| Mandate author | Domain owner (business/service side) | The mandate register; five-axis scoring; chain roots named to accountable humans |
| Decision-point operator | Platform/engineering | The decision point fleet; shadow→enforce transitions; topology declarations (T1–T4) |
| Evidence custodian | Platform or audit engineering | The append-only stores; exports; transparency anchoring at TG-3+ |
| Approver | The domain's existing escalation rota | Ruling on decision cases from evidence bundles |
| Assurer | Audit/risk function | Grade cards (ztaf-audit); incident demotions; independent verification |

Two structural rules: the **approver of a decision class never operates the agent** taking it; and the **assurer reports outside the decision-point operator's line** (reviewer independence, inherited from the estate's governance pattern). Small organisations may combine roles — except those two.

## 2. Stage procedures

### Stage 1 — Inventory (per domain)
1. Sweep with the estate owners, not just the agent team: credentials inventory + agent inventory + "who can spend/move/delete what".
2. Decision classes are written as **operator sentences** ("approve a refund up to €500"), then normalised to tool/operation pairs; the class list is the policy's backbone.
3. Five-axis scoring in one sitting with the domain owner; scores are recorded with a one-line rationale each (they are re-read at every audit).
4. Output committed: the inventory (a CR in the adopting organisation's own repo discipline if it has one).

### Stage 2 — Mandate
1. One mandate per decision class family; constraints from the registered vocabulary; budgets always (cumulative authority, AUT-6).
2. Chain roots: **named humans**, never roles that outlive accountability; the root's mandate is the constitution of the domain's agency.
3. Target grades conservative (TG-1/TG-2) — grade ambition is earned in Stage 4, not assumed here.

### Stage 3 — Instrument
1. Stand up the decision plane per the [topologies](https://github.com/Zero-TAF/ztaf-architecture/blob/main/docs/deployment-topologies.md): T1 for a first pilot domain; declare the topology and its grade ceiling.
2. Bootstrap agents from their profiles/cards (the Agentic Operations adapters or an equivalent); **everything lands shadow-marked**.
3. Wire the evidence store before the first action: an action that cannot be evidenced does not execute (EVD-6) — so the store is on the critical path from day one.

### Stage 4 — Prove
1. Must-fail runs from the [conformance fixtures](https://github.com/Zero-TAF/ztaf-conformance) plus domain-specific must-fail cases the mandate author writes.
2. Behavioural baseline from the shadow window (ztaf-eval); canaries planted for the classes that touch egress or money.
3. `ztaf-audit` the bundle; fix failures; the grade card is the Stage-4 exit artifact.
4. Only now flip shadow→enforce, class by class, recording each transition.

### Stage 5 — Operate
1. Oversight operates on cases; approval latency and false-block rate are tracked (OVR-6) — oversight quality is a metric, not a vibe.
2. The audit calendar: monthly `ztaf-audit` per domain; quarterly landscape/claims refresh; the inventory re-swept on estate change.
3. Incidents: demote the class's grade (ASM-6), run the incident runbook (§5), re-prove through Stage 4.

## 3. Rollout beyond the first domain

- **Federate by domain, not by team:** each domain runs its own Stages 1–2 (its mandates are its own), sharing one decision-point fleet and one evidence plane (T3/T4 topology) once a second domain starts.
- **The second domain is the real test** of the operating model: if it needs new plumbing rather than new mandates, the fleet was built domain-specific by accident.
- **Grade floors by domain risk:** set a domain minimum grade (e.g. irreversible infrastructure actions never below TG-3) as operator policy — floors are the knob that keeps federated fleets honest.
- **The practice spreads through the exemplars:** new domains start from the closest [worked example](https://github.com/Zero-TAF/ztaf-examples), not from a blank page.

## 4. Procurement guidance (what to demand of vendors)

Any vendor claiming "agent governance" or "zero-trust agents" should be asked for, in this order: (1) a deployment bundle in the audit shape (policy + claims + fixtures + evidence export); (2) the grade card from an independent run of `ztaf-audit`; (3) the must-fail results — did their enforcement actually fail when attacked; (4) which topology they deploy and its grade ceiling. A vendor who cannot produce (1) is selling a dashboard.

## 5. Incident runbook (grade demotion flow)

1. Freeze the affected class: deny-by-default via the grade register (set evidenced grade below required).
2. Export and preserve the evidence window (the chain is append-only — preserve, never repair).
3. Root-cause with the decision records: the mandate hash, rule applied, and action hash make the timeline reconstructable without trusting anyone's memory.
4. Fix, then re-prove through Stage 4 for the affected class only; re-grade; record the demotion and restoration as evidence, not minutes.

## 6. Anti-patterns (operational)

| Anti-pattern | Correction |
|---|---|
| "Pilot forever" | A shadow mode older than a quarter without a Grade-card exit is a stalled practice — name the blocker in the audit. |
| Grades as badges | Grade cards are per decision class and dated; a wall of badges without per-class cards is theatre. |
| Central mandate team | Mandates are written by domain owners; a central team writing everyone's mandates recreates the disconnect Stage 1 exists to close. |
| Evidence plane as "the audit team's system" | The store is on the enforcement critical path (EVD-6) — owned by the platform, consumed by audit. |
