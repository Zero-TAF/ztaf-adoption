# Scenario: Communications Service Provider (CSP)

**Rebuilt from first principles on the Zero-TAF clause set — no external collaboration materials are used or cited (owner ruling, 2026-11-22).** A worked adoption pattern for a network operator running agents in network operations. The worked reference implementation is the [aop-ran-anomaly exemplar](https://github.com/Zero-TAF/ztaf-examples/tree/main/aop-ran-anomaly) — a RAN fault-management agent — which this scenario scales to a fleet.

## Why network operations is the sharpest CSP case

Network actions have the framework's worst axis profile: high blast radius (a wrong restart or parameter push takes regions offline), mixed reversibility (parameter tunes reversible; deletions and migrations not), and regulatory exposure (availability obligations). The five axes therefore force high floors: **irreversible or region-scale actions are TG-3 minimum, with anchoring** — the evidence trail is what an incident review will ask for.

## The estate (illustrative composite)

| Domain | Agents | Decision classes | Floor |
|---|---|---|---|
| RAN operations | Anomaly triage agents, parameter agents | Tune cell parameters; restart cells; rebalance sector capacity | TG-2; TG-3 for restart/migration classes |
| Core & transport | Capacity agents, failover agents | Drain/shift traffic; fail over nodes | TG-3 |
| Security operations | Triage agents, containment agents | Isolate a suspicious host; rotate credentials; open incident cases | TG-2; containment actions TG-3 |

## CSP-specific practice

1. **The anomalous-agent problem is inverted here.** CSPs are simultaneously the deployers of operations agents and the defenders detecting *other people's* autonomous agents (scanning, credential-stuffing, fleet attacks). Zero-TAF serves both faces: the same decision-point/evidence machinery governs your agents (Stages 1–5) and your behavioural verification (canaries, drift, off-mandate rates) is the detector for agents you did not deploy. The [LLM Agent Honeypot](https://arxiv.org/abs/2503.04917) line of work — autonomous-agent detection in the wild — is the defensive analogue; this scenario uses the framework's own canary mechanics (ASM-4) on both sides.
2. **Change windows are mandate validity.** Maintenance-window authority is expressed as `temporal-window` constraints on the mandate — the agent literally cannot act outside the window, and the decision point denies without an escalation rather than "asking nicely".
3. **Escalation is the NOC handoff.** Threshold exceedances produce evidence bundles into the existing NOC escalation rota (playbook §1 — approvers from the domain's own rota); the governed handoff pattern is the one the AOP programme's exemplar reconciled (CR-044 lineage): the agent prepares and files; the human decides.
4. **Fleet-scale anchoring.** A region incident review wants months of decision records: batch-root anchoring (the transparency profile) from the start on restart/migration classes — one signed statement per batch, per-record inclusion proofs on demand.
5. **Vendor network equipment stays inside containment.** Element managers exposed to agents are declared capabilities with provenance-verified integration (CON-4); an element manager that cannot present provenance is not agent-reachable.

## Rollout sequence

1. **RAN anomaly triage** (the exemplar domain, shadow → enforce on tune-parameter classes; restart classes shadow while behavioural baselines accumulate).
2. **Security operations containment** (TG-3 floors; canaries planted in fleet decoys).
3. **Core & transport** last (highest blast radius; anchored evidence from day one).

## Exit criteria (first quarter)

RAN tune classes enforced at TG-2 with grade cards; restart classes shadowed with baselines and a TG-3 anchoring plan; the NOC escalation rota ruling on real bundles; the maturity matrix reported (AM-3 RAN / AM-1 others).
