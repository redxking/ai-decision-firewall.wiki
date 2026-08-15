# Security and Safety Boundaries

## Operational-use warning

This repository is a research proof of concept. It is not approved for production integration, operational decision-making, live containment, safety-critical systems, or critical-infrastructure control. Do not connect it to production telemetry, identity providers, action APIs, credentials, or safety-critical targets.

The controlling public warning is in [`SECURITY.md`](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/SECURITY.md#L3-L17).

## Enforced or tested boundaries in the named repository state

- The advisory model has no signing key, target credential, action-broker reference, or direct execution path.
- Free text is untrusted content and never action authority.
- Runtime evidence does not contain evaluator labels or adjudications.
- Missing, stale, conflicted, poisoned, or low-integrity evidence forces abstention, investigation, or human escalation.
- Human-only actions cannot enter an autonomous authorization token.
- Phase 2 read-only modes do not construct an authorization gate, action broker, or target.
- Historical payload access is gated by a current, exact Gate B package before open/hash/count/decode/parse operations.
- Qualification produces closed metadata-only outcomes and exact intake accounting without copying rejected payloads or exception text.
- Governed JSON rejects duplicate object members.
- Audit validation requires an exact ordered eight-stage trace and decision/policy binding.

These are implementation or controlled-behavior claims limited to the identified code, fixtures, tests, and evidence records. They are not proof of an organizational safeguard's effectiveness.

## Security and trust-boundary matrix

| Boundary | Current controls | What remains unproven or absent |
|---|---|---|
| Model to authority | Deterministic policy, independent verifier, scoped synthetic token gate | Independent design assurance; production authorization model |
| Historical payload access | Gate B preflight, exact bindings, restricted paths, staged revalidation | Approver identity/authority, signature authenticity, legal basis, de-identification effectiveness, custody truth |
| Process and filesystem | Bounded reads, path confinement, descriptor-bound outputs, mutation checks | OS-enforced sandbox, same-user isolation, covert-channel and egress proof |
| Data and labels | Contract validation, frozen inputs, deferred adjudication | Independent data provenance; historical representativeness; protection from arbitrary same-process introspection |
| Decision to effect | Structural omission of gate/broker/target in Phase 2 | Production adapters, credentials, idempotency, rollback, independent target readback |
| Audit and evidence | Hash chain, exact stages, decision hashes, manifests, evidence records | Trusted time, external signature, WORM storage, independent custody, wholesale-replacement resistance |
| Public repository | Synthetic fixtures, sanitized evidence, ignored restricted paths | Public GitHub is not an approval, custody, historical-data, or secret store |

The detailed boundary analysis is in [Phase 2 Architecture](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/phase2/ARCHITECTURE.md#L108-L179) and the [Shadow-Mode Safety Case](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/phase2/SHADOW_MODE_SAFETY.md).

## Public-data handling

Do not commit or place in public issues, wiki pages, project items, or discussions:

- real incident records, historical cases, or adjudications;
- direct or pseudonymous identifiers;
- credentials, tokens, secrets, endpoints, or sensitive paths;
- real Gate B approval packages, signatures, custody records, source mappings, or protocol details;
- linkable historical-data digests;
- proprietary telemetry or internal identifiers; or
- exploit details that require private coordination.

Real Gate B material must remain in a restricted system. The public repository can track only bounded, non-sensitive metadata and opaque external references. [ADR-006](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/adr/006_gate_b_machine_readable_preflight.md#L58-L78) states the public-storage restriction.

## Prohibited Phase 2 changes

Without a separately approved architecture and phase gate, Phase 2 must not introduce live action, write-capable target connectors, production credentials, evaluator labels in decision inputs, or downstream flags that merely ask an otherwise effect-capable path not to execute. The [Phase 2 safety case](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/phase2/SHADOW_MODE_SAFETY.md#L104-L117) records the prohibited changes and non-claims.

## Vulnerability reporting

Use GitHub private vulnerability reporting or a Security Advisory when available. If no private channel is visible, publish only a minimal non-sensitive issue requesting private coordination. Do not post secrets, real telemetry, sensitive identifiers, or exploit detail publicly.

## Owner review

Threat acceptance, security owner, incident authority, evidence-custody design, future sandboxing, release security review, and any production or deployment decision are **`TBD — owner review required`**.
