# System Architecture

## Current boundary

The AI Decision Firewall is an in-process Python proof of concept. Phase 1 demonstrates a complete transaction against synthetic inputs and an in-memory action simulator. Phase 2 wraps the evidence, model, policy, and verifier path with governed offline replay controls and terminates at a counterfactual decision. It does not extend the action surface.

The verified repository contains no approved Gate B package, historical payload, live-feed adapter, production connector, or deployed shadow service. The authoritative current boundary is stated in the [Phase 2 architecture](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/phase2/ARCHITECTURE.md#L3-L7).

## Phase 1 synthetic transaction

```text
Synthetic evidence
      |
      v
Schema and evidence-quality assessment --> traceable evidence record
      |
      v
Allow-listed features --> advisory risk model
      |                       |
      +-----------+-----------+
                  v
        deterministic policy
                  |
                  v
        independent verifier
                  |
          approved reversible action?
             /              \
           no                yes
           |                  |
  abstain or escalate   scoped authorization token
                              |
                              v
                    in-memory action broker
                              |
                              v
                    post-action verification
                              |
                              v
                     hash-chained audit
```

This path exists to test separation of responsibility and failure handling. It uses synthetic inputs and an in-memory target. It is not a production integration. The repository provides the [logical architecture diagram](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/architecture/02_logical_architecture.png) and [decision-state diagram](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/architecture/03_decision_state_machine.png).

## Phase 2 governed read-only flow

```text
Configuration and manifest control bytes
                  |
          historical origin?
          /               \
        yes                no
         |                  |
Gate B authority,       path and payload
custody, and binding    validation
checks                   |
         |                |
         +--------+-------+
                  v
      freeze and reverify exact inputs
                  |
    fail-dataset or bounded qualification
                  |
     accepted cases passed in memory
                  |
 normalization -> evidence -> model -> policy -> verifier
                  |
       mandatory execution suppression
                  |
 counterfactual decision + exact audit trace
                  |
 deferred adjudication + metrics + evidence
```

For historical origin, an invalid, missing, stale, unbound, or unsafe Gate B package must stop processing before cases or adjudications are opened, hashed, counted, decoded, or parsed. The full normative flow appears in the [Phase 2 logical flow](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/phase2/ARCHITECTURE.md#L9-L41).

## Component allocation

| Component | Source | Responsibility |
|---|---|---|
| Execution modes | [`src/adf_poc/execution.py`](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/src/adf_poc/execution.py) | Define the explicit synthetic, historical-replay, and shadow-read-only boundaries; reject unknown or effect-capable modes. |
| Evidence and engine | [`evidence.py`](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/src/adf_poc/evidence.py), [`engine.py`](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/src/adf_poc/engine.py) | Assess evidence, invoke the advisory model, apply policy, invoke the independent verifier, and record the decision path. |
| Deterministic policy | [`policy.py`](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/src/adf_poc/policy.py), [`config/policy.json`](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/config/policy.json) | Produce a proposal from code-owned thresholds and allow-listed actions. |
| Independent verifier | [`verifier.py`](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/src/adf_poc/verifier.py) | Recheck evidence, policy, identity, asset, and action constraints before authorization is possible. |
| Phase 1 authorization and simulation | [`actions.py`](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/src/adf_poc/actions.py) | Issue case- and action-scoped synthetic tokens and exercise an in-memory target only in synthetic simulation. |
| Replay contracts | [`contracts/v0.2.0/`](https://github.com/redxking/ai-decision-firewall/tree/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/contracts/v0.2.0), [`replay/contracts.py`](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/src/adf_poc/replay/contracts.py) | Validate versions, structure, semantics, governance, and prohibited label fields. |
| Gate B preflight | [`replay/gate_b.py`](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/src/adf_poc/replay/gate_b.py), [authorization schema](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/contracts/v0.2.0/gate-b-authorization.schema.json) | Check roles, validity, scope, safety controls, exact bindings, restricted paths, and frozen thresholds before historical payload access. |
| Qualification and normalization | [`qualification.py`](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/src/adf_poc/replay/qualification.py), [`normalizer.py`](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/src/adf_poc/replay/normalizer.py) | Produce closed metadata-only qualification outcomes and deterministic canonical cases. |
| Replay harness | [`harness.py`](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/src/adf_poc/replay/harness.py) | Freeze/reverify inputs, withhold adjudications, enforce decision-only execution and exact audit binding, then generate evidence artifacts. |
| Audit | [`audit.py`](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/src/adf_poc/audit.py) | Build and validate the SHA-256-linked audit chain. |

The complete allocation table is in [Phase 2 Architecture lines 43–60](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/phase2/ARCHITECTURE.md#L43-L60).

## Trust boundaries

1. **Gate B authority and custody:** application-level structure and byte binding; not proof of approver identity, legal authority, de-identification, signatures, or custody truth.
2. **Dataset:** untrusted, bounded, digest- and count-checked, frozen, and confined. A manifest is evidence about a dataset, not a trust anchor.
3. **Qualification and accounting:** every nonblank source occurrence is accepted or quarantined; fatal conditions abort. Accepted records are not thereby true or representative.
4. **Canonical context:** break-glass and criticality claims must agree with authoritative structured evidence.
5. **Labels and adjudication:** evaluator information is frozen but withheld from the decision runner until decision and audit closure.
6. **Decision to effect:** read-only modes cannot reach the Phase 1 authorization, broker, or target path.
7. **Audit:** exact stage and binding checks provide internal consistency, not independent custody or trusted time.

See the [trust-boundary definitions](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/phase2/ARCHITECTURE.md#L108-L142).

## Deployment view and unresolved decisions

The current implementation is an offline, single-host development harness. Any Phase 3 live-shadow architecture requires separate approval, read-only service identities, tenant and network controls, retention rules, stop conditions, monitoring, and incident response. Any action-enabled phase requires another threat model, non-production environment, rollback, independent target readback, and explicit authorization.

Owners, deployment platform, trust zones, service identities, retention policy, and future integration interfaces are **`TBD — owner review required`**.
