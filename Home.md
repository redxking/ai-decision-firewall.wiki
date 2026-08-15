# AI Decision Firewall

This wiki is the navigation and governance layer for the public AI Decision Firewall proof of concept. It summarizes the repository; it does not replace the versioned source, tests, contracts, evidence records, or architecture decisions.

## Current verified repository state

- **Evidence anchor:** [`c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43`](https://github.com/redxking/ai-decision-firewall/commit/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43) on `main`
- **Current code:** `v0.2.0-alpha.4`, described by the repository as the Phase 2.3 audit-conformance and synthetic Gate B campaign increment
- **Validated baseline:** `v0.1.0` synthetic proof of concept
- **Current operating boundary:** offline synthetic replay, synthetic record qualification, and historical-pilot preflight only
- **Not evidenced:** organizational historical data, an approved Gate B package, historical-pilot execution, live telemetry, deployed shadow mode, operational connectors, production integration, live containment, or an approved public release

The status and non-claim language above comes directly from the [README status block](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/README.md#L3-L15) and the [Phase 2 architecture boundary](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/phase2/ARCHITECTURE.md#L3-L7).

## Wiki map

| Topic | Page |
|---|---|
| Mission, bounded problem, objectives, and non-objectives | [[Project Overview and Objectives]] |
| Logical flow, components, interfaces, and deployment boundary | [[System Architecture]] |
| Separation of evidence, model advice, policy, verification, authorization, and effects | [[Decision-Control and Authority Model]] |
| Security constraints, public-data handling, trust boundaries, and non-claims | [[Security and Safety Boundaries]] |
| Local development, validation, and safe use of generated outputs | [[Installation and Developer Setup]] |
| Claim classes, evidence records, test evidence, and release-gate semantics | [[Validation and Evidence Model]] |
| Repository-declared phases and unresolved decision points | [[Roadmap]] |
| Evidence-backed risks and owner-review gaps | [[Risk Register]] |
| Index of the six existing ADRs | [[Architecture Decision Log]] |
| Current controls and a proposed owner-review workflow | [[Release and Change-Control Process]] |
| Contribution and security-reporting boundaries | [[Contributing]] |
| Common scope, evidence, Gate B, licensing, and operational-status questions | [[Frequently Asked Questions]] |

## Interpretation rules

1. **Source files control.** If a wiki statement conflicts with a versioned artifact, the versioned artifact governs for that commit.
2. **Testing is not authorization.** A passing unit test, preflight, synthetic replay, or claim-evidence validator does not authorize historical-data access, a pilot, deployment, operational use, or a release.
3. **Gate B is a boundary, not a completed event.** The repository implements machine-readable preflight logic and publishes synthetic controlled-behavior evidence. It does not contain a real approved Gate B package or evidence that a historical pilot ran.
4. **Evidence classes limit language.** Current public results are implementation or controlled-behavior evidence for named synthetic artifacts. Stronger effectiveness, shadow-performance, readiness, or safety claims require the higher evidence classes defined in the [claim-evidence standard](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/phase2/CLAIM_EVIDENCE_STANDARD.md#L37-L50).
5. **Unknown decisions remain unknown.** Dates, accountable owners, release authority, contribution governance, licensing, and future-phase authorization are recorded as `TBD — owner review required` unless a current repository artifact establishes them.

## Primary source map

- [README](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/README.md)
- [Phase 2 documentation](https://github.com/redxking/ai-decision-firewall/tree/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/phase2)
- [Architecture decisions](https://github.com/redxking/ai-decision-firewall/tree/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/adr)
- [Contracts](https://github.com/redxking/ai-decision-firewall/tree/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/contracts/v0.2.0)
- [Evidence bundles](https://github.com/redxking/ai-decision-firewall/tree/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/evidence)
- [Test inventory](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/tests/README.md)
- [Security policy](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/SECURITY.md)
- [Engineering roadmap](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/ROADMAP.md)

## Owner review

This starter wiki is an evidence-indexed public documentation layer. Its governance assignments, milestone timing, and any decision to advance beyond synthetic/offline work are **TBD — owner review required**.
