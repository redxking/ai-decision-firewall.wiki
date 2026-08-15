# Validation and Evidence Model

## Purpose

The project uses machine-readable evidence records and explicit claim classes to keep public language no broader than the underlying artifacts. A passing test can establish implementation or controlled behavior for a named configuration; it cannot by itself establish safeguard effectiveness, historical performance, deployment readiness, operational safety, or authorization.

The normative source is the [Claim-Evidence and Adversarial Evaluation Standard](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/phase2/CLAIM_EVIDENCE_STANDARD.md).

## Claim classes

| Level | Meaning | Minimum public wording boundary |
|---|---|---|
| CE-0 | Not evaluated | “Not evaluated,” “unknown,” or “planned” |
| CE-1 | Implementation existence | “Implemented in commit X” |
| CE-2 | Controlled behavior | “Observed under the named synthetic tests” |
| CE-3 | Safeguard effectiveness | “Met the predeclared threshold in the tested distribution” only with representative, adversarial, statistical, validity, and independent-review evidence |
| CE-4 | Operational shadow performance | Limited to an approved shadow scope and period with representative data and operational workflow evidence |
| CE-5 | Operational readiness or safety case | Only the exact conclusion accepted by the authorizing authority |

The words “safe,” “proven,” “prevents,” “fully validated,” “production ready,” and “operationally effective” are prohibited below CE-5 unless narrowed to a deterministic property of a named artifact. See [claim classes and language rules](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/phase2/CLAIM_EVIDENCE_STANDARD.md#L37-L50).

## Current evidence inventory

| Evidence | Repository-supported claim | Boundary and prohibited inference |
|---|---|---|
| v0.1 synthetic baseline | Executable synthetic control path and reported generator-family metrics | Not historical accuracy, production safety, or operational efficacy |
| `P2-CE-001` starter | Named three-case synthetic read-only replay controls | Zero historical cases; no organizational safeguard claim |
| `P2-CE-002` qualification | Seven fixed synthetic source occurrences produced the predeclared `3 accepted + 4 quarantined` accounting result | Not a historical acceptance rate, data-quality estimate, efficacy measure, or live readiness result |
| CE-1 audit-conformance result | Exact ordered eight-stage audit validation and decision/policy cross-binding are implemented and mutation tested | No independent source-to-decision recomputation, trusted time, external custody, or wholesale-replacement resistance |
| `P2-CE-003` Gate B controlled behavior | Two repetitions of 16 fixed synthetic scenarios matched 32/32 project-controlled expected outcomes | Not real Gate B approval, historical processing, external preregistration, independent/statistical trials, OS-level isolation, target-side proof, failure-rate estimate, efficacy, or alignment evidence |

The exact artifacts are indexed in the [starter evidence bundle](https://github.com/redxking/ai-decision-firewall/tree/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/evidence/phase2_starter), [qualification evidence bundle](https://github.com/redxking/ai-decision-firewall/tree/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/evidence/phase2_qualification), and [`P2-CE-003` bundle](https://github.com/redxking/ai-decision-firewall/tree/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/evidence/phase2_gate_b_ce2).

## Required evidence record

The [evaluation-evidence schema](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/contracts/v0.2.0/evaluation-evidence.schema.json) requires the claim, system under test, environment, budget, content, elicitation, scoring, monitoring, validity checks, raw results, artifacts, review state, lifecycle, limitations, and prohibited inferences to remain explicit. Missing information must be represented as `NOT_CHECKED`, `NOT_APPLICABLE`, or `UNKNOWN`; absence cannot silently become a pass.

## Statistical and reporting rules

- Report numerators and denominators before percentages.
- Preserve failures, exclusions, and disqualified successes.
- Keep consequence-specific outcomes separate; aggregate accuracy cannot erase asymmetric cost.
- `0/n` means only that no event was observed in those trials.
- Do not combine synthetic, historical, and live-shadow results into one efficacy rate.
- Do not treat adjudications as ground truth without a governed protocol and disagreement analysis.
- Preserve counterexamples and version every material model, policy, harness, and configuration.
- Predeclare thresholds before the decision-making evaluation.

See [statistical and reporting rules](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/phase2/CLAIM_EVIDENCE_STANDARD.md#L71-L82).

## CI, validation, authorization, and release are separate

The verified public commit has a [successful CI run](https://github.com/redxking/ai-decision-firewall/actions/runs/31862251094). That confirms the named workflow conclusion for the named commit. It does not prove a security scan, independent review, Gate B approval, release approval, tag, GitHub Release, deployment, pilot execution, or operational result.

The repository had no tags or GitHub Releases when this wiki was initialized.

## Release gates

- **Gate A:** publication of the synthetic public starter only.
- **Gate B:** authenticated and independently reviewed authority for a bounded historical replay; no current approval is evidenced.
- **Gate C:** separately approved live read-only shadow architecture; not entered.
- **Gate D:** Phase 2 decision on whether further read-only evaluation is justified; not action authority.

The gates and criteria are defined in the [Phase 2 validation plan](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/phase2/VALIDATION_PLAN.md#L198-L247).

## Evidence gaps and planned assurance

Current public evidence remains `SELF` reviewed. Documented next assurance work includes independent reproduction, independent reconstruction of normalized cases and decision evidence, external audit custody and trusted time, evaluation-environment isolation, broader adversarial mutation testing, and an authenticated restricted Gate B workflow.

Any claim elevation, release approval, Gate B authorization, or operational decision is **`TBD — owner review required`** and must be supported by a verified resulting state, not activity evidence alone.
