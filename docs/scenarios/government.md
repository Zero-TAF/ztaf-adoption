# Scenario: Public-Sector Agency

**Rebuilt from first principles on the Zero-TAF clause set — no external collaboration materials.** A worked adoption pattern for a government agency deploying agents that act in citizen and back-office processes.

## Why the framework fits government specifically

Government agent deployments fail on **legitimacy**, not capability: a decision affecting a citizen's entitlement, licence, or benefit must be traceable to a legal authority, executed within bound discretion, and reconstructable on request. That is precisely the mandate chain (authority from a named accountable principal, attenuated, expiring), the per-action enforcement, and the independent evidence regime. Tough Grades produce the evidence regime oversight bodies ask for; they are not legal conformity (ASM-7) — the agency's compliance work consumes the evidence, on its own authority.

## The estate (illustrative composite)

| Domain | Agents | Decision classes | Floor |
|---|---|---|---|
| Citizen services | Case-triage agents, entitlement calculators | Determine eligibility; issue standard certificates | TG-2 (evidence-anchored TG-3 for entitlement decisions) |
| Procurement back office | Intake agents, compliance-check agents | Accept filings; flag non-compliance; draft award recommendations | TG-2; **recommendations are advice-only** — award decisions stay human (a domain-level authority boundary written into the mandate) |
| Internal operations | Records agents, scheduling agents | Records lifecycle actions; publish notices | TG-1/TG-2 |

## What government adds to the standard practice

1. **Named accountability is statutory.** Chain roots name accountable officers; the mandate register is auditable by internal and external oversight bodies on request — the export + verification protocol (EVD-3) exists exactly for the "prove it" request.
2. **Advice vs decision is a mandate boundary.** Classes that only *prepare* human decisions (recommendations, drafts) are separate classes with `advice-only` outcome scopes; their records show the human decision event separately (OVR-4).
3. **Erasure and retention co-exist with append-only evidence.** EVD-5's profile concern is live here: personal data in records is cryptographically abstracted where retention law requires, while the chain and the mandate binding survive (the store document's compatibility notes).
4. **Transparency anchoring early.** TG-3 with an independent transparency service is the default for entitlement-adjacent classes: the receipt trail is what turns "the system says so" into a verifiable record for a tribunal or ombudsman.
5. **Proportionality via grade floors.** Low-risk back-office classes run at TG-1/TG-2 — the framework is not a compliance tax on every script; the five axes put the weight where the exposure is.

## Rollout sequence

1. Pilot in **procurement back office** (advice-only classes; lowest citizen harm; fastest Stage-4 loop).
2. Citizen services next, with anchoring: eligibility *calculations* enforced first (TG-2), *issuance* classes at TG-3 after must-fail sets include the entitlement-specific negatives (dead citizen records, duplicate entitlements, out-of-scheme requests).
3. Internal operations rides the rails.

## Exit criteria (first quarter)

Advice-only classes enforced; the first entitlement class at TG-2 with an anchoring plan; the oversight body briefed with a grade card and a live evidence export they verified themselves (CC-12's demonstration is the deliverable that buys trust).
