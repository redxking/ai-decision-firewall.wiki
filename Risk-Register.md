# Risk Register

This register summarizes risks already identified by the repository. It does not assign organizational risk acceptance. Final risk level, owner, treatment decision, and due date remain **`TBD — owner review required`**.

| ID | Risk | Current controls or evidence | Unresolved exposure |
|---|---|---|---|
| RR-001 | Policy and verifier can share a common design defect because they use shared configuration. | Separate deterministic components and safety tests. | Separation does not establish independent design or independent recomputation. |
| RR-002 | Synthetic-to-real distribution shift can make model and decision metrics misleading. | Synthetic origin is explicit; evidence rules separate synthetic, historical, and live results. | No approved historical or live dataset has been evaluated. |
| RR-003 | The Phase 2 harness is a same-process Python application, not an OS security boundary. | Path confinement, bounded reads, structural read-only modes, and negative tests. | No OS-enforced sandbox, authorized escape/egress campaign, or same-user isolation proof. |
| RR-004 | The audit chain demonstrates internal consistency but lacks trusted time and independent custody. | Hash chaining, exact eight-stage validation, and decision/policy cross-binding. | A writer can replace and recompute the complete chain; no WORM or external signature exists. |
| RR-005 | Gate B machine conformance can be mistaken for organizational authority. | Closed schema, exact roles, validity checks, bindings, and fail-closed preflight. | Software cannot authenticate legal authority, identity, signatures, de-identification effectiveness, or custody truth. |
| RR-006 | Record qualification can hide survivorship bias if accepted-record results are separated from full intake. | `input = accepted + quarantined`, reason counts, and complete-intake requirements. | No historical intake or representative missingness distribution exists. |
| RR-007 | Operational action controls are incomplete and outside the current phase. | Phase 2 has no live mode, broker, target, or action credential. | No production key management, token-replay control, broker idempotency, independent target readback, or executable rollback. |
| RR-008 | Current evidence lacks independent assurance. | Machine-readable records and explicit `SELF` review classification. | No blind internal-independent or external-independent reproduction. |
| RR-009 | Public contribution and reuse governance are undefined. | README states that no open-source license is included. | License, inbound contribution terms, review authority, and code-of-conduct decisions remain unresolved. |
| RR-010 | Legacy v0.1 documents can be read as current if their version context is lost. | Current README and Phase 2 documentation state the present boundary. | CONOPS and the original T&E plan describe future modes and older test results that require explicit historical framing. |

## Interpretation rules

- “Open” or “unresolved” does not mean a risk has been accepted.
- A passing synthetic test does not close an operational risk.
- `0/n` means no event was observed in those trials; it does not mean zero risk.
- A future Gate B approval would authorize only the bounded historical-processing scope. It would not close live-shadow or operational-action risks.
- Risks involving real data, identities, approvals, custody, or vulnerabilities must not include sensitive details in this public register.
- The project field risk ratings are planning judgments, not formal risk acceptance.

## Review fields to complete after owner decision

- Accountable owner
- Risk level and rationale
- Treatment: mitigate, avoid, transfer, or accept
- Target milestone and date
- Evidence required for closure
- Residual-risk approver
- Revalidation trigger
- Current status

## Sources

- [Security and safety case](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/SECURITY_AND_SAFETY_CASE.md)
- [Model risks](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/MODEL_CARD.md#L25-L38)
- [Phase 2 trust boundaries and architectural nonclaims](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/phase2/ARCHITECTURE.md#L108-L179)
- [Claim-evidence current boundary](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/phase2/CLAIM_EVIDENCE_STANDARD.md#L107-L127)
- [Repository licensing statement](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/README.md#L490-L492)
