# Roadmap

This page summarizes the repository-declared roadmap while keeping implementation, synthetic observation, authorization, execution, and verified completion separate. It is not a deployment schedule. Accountable owners and target dates are **`TBD — owner review required`**.

| Phase | Repository-supported state | Evidence and authorization boundary |
|---|---|---|
| Phase 0 — Concept convergence | Documented as complete | Problem narrowed to privileged-identity containment. This is a project-design conclusion, not operational approval. |
| Phase 1 — Synthetic baseline | Implemented in the repository | Synthetic generator, advisory model, policy, verifier, simulated action path, audit, tests, and documentation. Operational efficacy is not claimed. |
| Phase 2 — Replay and data-contract discovery | Phase 2.3 implementation present | Read-only modes, qualification, Gate B preflight, audit conformance, and synthetic evidence packages exist. Every committed fixture contains zero historical cases. |
| Next Phase 2 increment | Planned; depends on external authority | Obtain an authenticated, independently reviewed, restricted Gate B package before historical payload access. No such approved package is evidenced. |
| Phase 3 — Live shadow | Planned; not entered | Requires a separately approved deployment architecture, read-only identities, network and tenant controls, monitoring, retention, stop conditions, and assurance testing. |
| Phase 4 — Controlled test-tenant actions | Planned | Reversible actions against non-production identities under explicit change control, rollback, independent readback, and stop conditions. |
| Phase 5 — Limited operational pilot | Planned | Small approved population with human approval for all actions until evidence-based gates are met. |
| Phase 6 — Productization | Planned | Multi-tenant controls, integrations, continuous calibration, supply-chain controls, workflows, and sector-specific consequence models. |

The authoritative phase descriptions and exit conditions are in the [engineering roadmap](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/ROADMAP.md).

## Release and authorization gates

### Gate A — Public starter

Gate A concerns publication of source code and synthetic fixtures only. The [Phase 2 validation plan](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/phase2/VALIDATION_PLAN.md#L198-L214) requires applicable tests, synthetic-only inputs, no credentials or production endpoints, integrity and traceability checks, evidence records, and limitations adjacent to results.

A workflow definition, local run, accepted edit, commit, or connector action is not proof that the exact public commit passed CI or was released.

### Gate B — Approved historical replay

Gate B requires an authenticated external package with five accountable approval roles, an independent review, exact artifact bindings, custody and de-identification evidence, frozen sampling and stop conditions, and restricted handling. The repository contains the schema, a deliberately non-authorizing public draft, templates, preflight implementation, tests, and a synthetic campaign. It does not contain or prove an approved Gate B package.

### Gate C — Live read-only shadow

Gate C has not been entered. A `shadow_read_only` enumeration is an execution semantic, not a deployed shadow service. Entry requires the additional controls listed in the [validation plan](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/phase2/VALIDATION_PLAN.md#L229-L241).

### Gate D — Phase 2 decision

A future Phase 2 decision may recommend further read-only evaluation. It cannot authorize autonomous action based only on replay model performance.

## Near-term evidence-backed work

The repository identifies two distinct next paths:

1. **Engineering:** harden independent recomputation, evidence custody, trusted time, and adversarial validation.
2. **External governance:** decide whether to assemble an authenticated Gate B package in a restricted system and, only after verified approval, consider a small offline historical pilot.

These paths must remain separate so engineering readiness is not mistaken for approval or execution authority. See [Roadmap lines 21–25](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/ROADMAP.md#L21-L25).

## Owner decisions required

- Roadmap owner and accountable phase-gate authority
- Target milestones and dates
- Gate A release approval for any proposed public release
- Whether to initiate Gate B package development
- Required independent-review level
- Risk-acceptance and stop authority
- Criteria for cancelling, pausing, or advancing each phase

All remain **`TBD — owner review required`**.
