# Scenario: Multi-Domain Enterprise

**Rebuilt from first principles on the Zero-TAF clause set — no external collaboration materials.** A worked adoption pattern for an organization running agents across several business domains.

## The estate (illustrative composite)

Three domains, one shared trust infrastructure:

| Domain | Agents | Highest-scoring decision classes | Domain grade floor |
|---|---|---|---|
| Payments operations | Refund desk agents, reconciliation agents | Issue refunds; move funds between internal accounts | TG-2 (TG-3 for inter-account moves) |
| Infrastructure operations | Fault triage agents, capacity agents | Restart/resize production components; change traffic weightings | TG-3 (irreversible at scale) |
| Engineering productivity | Coding agents, release agents | Merge to production; modify infrastructure-as-code | TG-2 |

## Rollout sequence

1. **Domain 1 (payments) — the pilot.** Full Stages 1–5 on the [payments-safr exemplar](https://github.com/Zero-TAF/ztaf-examples/tree/main/payments-safr) pattern: one decision class enforced within a quarter.
2. **Federation point.** Domain 2 onboards onto the **same** decision-point fleet (topology T3, central gateway) with its own mandates and a TG-3 floor. If this needs new plumbing, fix the fleet, not the process (playbook §3).
3. **Domain 3 rides the rails:** coding agents bootstrap from cards; the interesting classes are merge-to-production (escalation on protected branches) and IaC changes (TG-3 floor; irreversible blast radius).
4. **Steady state:** per-domain grade cards in the monthly audit; the maturity matrix reported per domain (maturity model §Scoring rule 3); the minimum across consequential domains is the headline.

## What differs per domain

| Axis | Payments | Infrastructure | Engineering |
|---|---|---|---|
| Reversibility | Compensating transactions exist | Restarts reversible; deletions not | Git revert exists; prod data does not |
| Regulatory exposure | High (financial conduct) | Medium (availability duties) | Low–medium (licence provenance) |
| Overside the five axes | Budgets bind hardest | Blast radius binds hardest | Egress and provenance bind hardest |

The five axes make the differences **explicit instead of argued**: each domain's floor falls out of its axis scores, and the audit shows the arithmetic.

## Trust infrastructure

- One evidence plane; anchoring (TG-3+) for the infrastructure domain first — its incidents are the ones that reach regulators and newspapers.
- One registry; domain-scoped mandate chains (`ZT-MND-pay-*`, `ZT-MND-infra-*`, `ZT-MND-eng-*` prefixes keep the register legible).
- Oversight rotas per domain; the assurance function reads every domain's grade cards.

## First-quarter exit criteria

Payments classes enforced with PASS grade cards; infrastructure in shadow with baselines; engineering inventoried with mandates drafted; the maturity matrix honestly reported (expect AM-3 payments / AM-2 infra / AM-1 engineering).
