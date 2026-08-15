# Architecture Decision Log

The repository contains six architecture decision records. Their recorded status is preserved below; this page does not create or retroactively approve new decisions.

| ADR | Recorded status | Decision |
|---|---|---|
| [ADR-001 — Model-agnostic control plane](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/adr/001_model_agnostic_control_plane.md) | Accepted | Treat the model as a replaceable recommender. Keep policy, verification, authorization, execution, and audit separate. |
| [ADR-002 — Synthetic data first](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/adr/002_synthetic_data_first.md) | Accepted with limitations | Use synthetic data first to validate interfaces and safety boundaries. Do not make operational-performance claims. |
| [ADR-003 — Reversible actions only](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/adr/003_reversible_actions_only.md) | Accepted | Limit the Phase 1 simulator to allow-listed, low-impact actions; retain high-impact actions as human-only. |
| [ADR-004 — Free text is not authority](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/adr/004_free_text_is_not_authority.md) | Accepted | Free text can be evidence but cannot grant authority or satisfy action-policy conditions. |
| [ADR-005 — Code-owned read-only execution modes](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/adr/005_code_owned_read_only_execution_modes.md) | Accepted for the Phase 2 starter | Historical replay and shadow modes are structurally read-only; no live-action mode exists. |
| [ADR-006 — Machine-readable Gate B preflight](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/adr/006_gate_b_machine_readable_preflight.md) | Accepted for Phase 2.2 preflight; no historical pilot approved | Require Gate B before historical payload access. Structural conformance is necessary but not sufficient evidence of authority. |

## Interpretation

- ADR acceptance means the design decision is recorded in the repository.
- It does not establish deployment, operational approval, external review, or risk acceptance.
- ADR-005 defines `shadow_read_only` semantics; it does not prove a live shadow deployment.
- ADR-006 requires a conforming preflight record before historical payload access. Machine validation cannot authenticate authority, signatures, legal basis, effective de-identification, custody truth, or historical efficacy.

## Record gaps

The current ADRs do not consistently record:

- decision date;
- decision owner or deciders;
- review authority;
- affected release;
- implementation evidence;
- superseded or superseding ADR;
- revalidation trigger; or
- accepted residual risk.

These fields are **`TBD — owner review required`**.

## Proposed maintenance rule — owner review required

Preserve accepted ADRs as historical records. Material reversals should use a new ADR that identifies the superseded decision, rationale, migration impact, validation required, and approving authority. Do not silently rewrite an accepted decision to make later implementation appear pre-authorized.
