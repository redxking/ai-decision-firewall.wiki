# Decision-Control and Authority Model

## Core rule

Evidence access, model advice, policy eligibility, authorization, execution, and verified effect are different states. The model can inform a decision; it cannot grant itself authority or directly invoke an operational target.

The repository states this separation in the [README](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/README.md#L9-L15) and [ADR-001](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/adr/001_model_agnostic_control_plane.md).

## Decision outcomes

| Disposition | Meaning | Authority consequence |
|---|---|---|
| `NO_ACTION` | Available evidence does not support further action. | No authorization or effect. |
| `INVESTIGATE` | Evidence is insufficient, degraded, conflicting, or otherwise requires more analysis. | Gather evidence; no containment authority. |
| `CONTAIN_REVERSIBLE` | Deterministic policy and independent verification support an allow-listed reversible action in the Phase 1 synthetic simulator. | Phase 1 may mint a scoped synthetic token; Phase 2 records only a counterfactual action. |
| `ESCALATE_HUMAN` | Context, consequence, policy, or evidence requires human authority. | No autonomous authorization; transfer to an accountable human decision. |

The project uses these outcomes to make abstention and escalation first-class results rather than failures to decide.

## Control sequence

1. **Evidence assessment:** validate provenance, integrity, freshness, corroboration, conflict, missing telemetry, and adversarial content.
2. **Feature boundary:** admit only code-owned structured inputs to the advisory model. Free text is never authority.
3. **Model assessment:** produce a risk estimate without any action credential, signing key, broker, or target reference.
4. **Deterministic policy:** apply configured evidence, risk, identity, asset, and action constraints.
5. **Independent verification:** re-evaluate eligibility outside the model.
6. **Mode-specific authority control:**
   - `synthetic_simulation`: an approved, allow-listed proposal can receive a short-lived case- and action-scoped synthetic token;
   - `historical_replay` and `shadow_read_only`: authorization is suppressed by construction, and any proposed actions are counterfactual only.
7. **Execution and readback:** available only against the Phase 1 in-memory simulator; command acceptance is not completion.
8. **Audit:** material decision and execution states are hash-linked and cross-bound to the decision.

## Authority by mode

| Mode | Data and purpose | Authorization gate, broker, or target | Effect status |
|---|---|---|---|
| `synthetic_simulation` | Synthetic compatibility and control testing | In-memory components can be constructed | Simulated effects only |
| `historical_replay` | Offline read-only evaluation; current fixtures are synthetic | Structurally absent | Suppressed; counterfactual record only |
| `shadow_read_only` | Code-owned semantic boundary for a future read-only mode | Structurally absent | Suppressed; no current live connection |

There is no live execution mode. `shadow_read_only` is not evidence of a deployed service. See [ADR-005](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/adr/005_code_owned_read_only_execution_modes.md) and the [Phase 2 execution boundary](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/phase2/ARCHITECTURE.md#L62-L106).

## Gate B and data-processing authority

Gate B is required before the runtime can touch a historical case or adjudication payload. The package must be current and `APPROVED`, contain exactly the required accountable roles and an approved independent review, bind the exact artifacts and protocols, and assert the required offline/read-only controls.

Machine validation establishes structural conformance and byte binding. It does not establish that an approver is authentic, authorized, legally sufficient, or correct. It also does not approve a live feed, shadow deployment, action credential, write-capable connector, or operational action. See [ADR-006](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/adr/006_gate_b_machine_readable_preflight.md) and the [Gate B guide](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/phase2/GATE_B_HISTORICAL_PILOT.md).

## Action boundary

The Phase 1 simulator allow-lists session revocation, temporary step-up authentication, and increased monitoring. Account disablement, endpoint isolation, network blocking, and persistent policy changes are human-only. This design decision is recorded in [ADR-003](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/adr/003_reversible_actions_only.md).

Phase 2 can retain a proposed action list only as a counterfactual evaluation artifact. The audit must match the exact frozen-policy action list for containment and carry no counterfactual action for non-containment dispositions. Current coverage is implementation and tested-mutation evidence, not independent assurance.

## Human authority and unresolved governance

The repository encodes escalation and required approval roles but does not identify the real organizational decision owners for future data access, claims, releases, risk acceptance, or operations. Those assignments and any delegation matrix are **`TBD — owner review required`**.
