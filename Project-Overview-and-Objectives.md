# Project Overview and Objectives

## Problem

A model score or recommendation is not action authority. Operational evidence can be incomplete, stale, contradictory, duplicated, or adversarially manipulated. The consequence of an incorrect containment decision also varies by identity, asset, mission, and timing.

The project therefore treats privileged-identity containment as an evidence-and-authority problem, not only as a classification problem. The bounded question is whether suspicious privileged-identity activity should result in `NO_ACTION`, `INVESTIGATE`, `CONTAIN_REVERSIBLE`, or `ESCALATE_HUMAN`.

## Objective

The proof of concept demonstrates a decision-control architecture that separates:

1. evidence ingestion and quality assessment;
2. allow-listed feature extraction;
3. advisory model assessment;
4. deterministic policy;
5. independent verification;
6. scoped authorization;
7. simulated execution;
8. post-action verification; and
9. audit and claim evidence.

This separation is visible in the [README problem and scope](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/README.md#L17-L45), [concept of operations](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/CONCEPT_OF_OPERATIONS.md#L3-L23), and [model-agnostic control-plane decision](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/adr/001_model_agnostic_control_plane.md).

## Design principles

- The model is replaceable and has no direct action authority.
- Free text is untrusted evidence, not authority.
- Ground-truth labels remain outside runtime decisions.
- Missing, conflicted, poisoned, or low-integrity evidence forces abstention, investigation, or escalation.
- Human-only actions cannot enter an autonomous authorization token.
- Command acceptance is not treated as verified completion.
- Historical replay and shadow semantics remain structurally read-only.
- Public claims must remain no broader than their evidence records.

The executable safety invariants are summarized in the [README authority model](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/README.md#L219-L239) and the [security and safety case](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/SECURITY_AND_SAFETY_CASE.md).

## Scope at the verified baseline

The repository contains a reproducible synthetic baseline and offline Phase 2 controls. It includes deterministic synthetic fixtures, a logistic advisory model, policy and verification logic, simulated reversible actions for the Phase 1 compatibility path, read-only replay modes, versioned contracts, qualification controls, Gate B preflight logic, audit validation, tests, and machine-readable evidence records.

The Phase 2 objective is to expose data, mapping, timing, evidence-conflict, abstention, and adjudication assumptions before operational integration. It is not a mechanism for tuning against a replay corpus to improve apparent scores. See the [Phase 2 objective](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/phase2/README.md#L27-L31).

## Explicit non-objectives and absent capabilities

The verified repository state does not establish or include:

- organizational historical records;
- an approved Gate B authorization package;
- authenticated external approval or custody evidence;
- a completed historical replay or pilot;
- a live data feed or deployed shadow service;
- a production action connector;
- production credentials or key management;
- an autonomous generative-language-model agent;
- operational efficacy, production safety, or authorization for live containment; or
- an approved GitHub release.

## Decisions requiring owner review

- Whether privileged-identity containment remains the preferred entry use case.
- Whether to pursue an externally governed Gate B package.
- Who owns claims, release approval, risk acceptance, and phase-gate decisions.
- What evidence threshold would justify an approved historical pilot.
- Whether any future live-shadow or controlled-action phase should proceed.

All remain **`TBD — owner review required`**.

## Status language

Use these terms separately: synthetic testing, preflight readiness, authorization, execution, and verified completion. Evidence of one state must not be used as evidence of a later state.

## Sources

- [Repository status and bounded decision](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/README.md#L3-L15)
- [Problem statement and POC scope](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/README.md#L17-L45)
- [Phase 2 current status](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/phase2/README.md#L3-L25)
- [Claim-evidence boundary](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/phase2/CLAIM_EVIDENCE_STANDARD.md#L3-L11)
