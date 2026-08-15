# Release and Change-Control Process

## Verified current state

The repository contains:

- a version in [`pyproject.toml`](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/pyproject.toml#L5-L10);
- a release history in [`CHANGELOG.md`](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/CHANGELOG.md);
- a repository integrity snapshot in [`MANIFEST.sha256`](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/MANIFEST.sha256);
- requirements traceability;
- machine-readable claim-evidence records;
- automated tests; and
- a [CI workflow](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/.github/workflows/ci.yml) for pull requests and pushes to `main`.

The CI workflow runs Python 3.11 and 3.12 tests, validates Phase 2 inputs and qualification, exercises the read-only replay path, validates the Gate B campaign plan and three evidence profiles, and checks the repository manifest. The exact `main` commit used to initialize this wiki has a [completed successful CI run](https://github.com/redxking/ai-decision-firewall/actions/runs/31862251094). That observation verifies the named Actions run only; it is not a security scan, release approval, tag, GitHub Release, pilot, deployment, or operational authorization.

At initialization, the repository had no GitHub tags or GitHub Releases. No release was created by this documentation setup.

## Current claim-control rule

A passing test may block or permit code progression, but it does not automatically authorize a broader public claim. Each result must remain bound to its exact system, source reference, configuration, data origin, harness, evidence artifacts, review state, limitations, and prohibited inferences. See the [claim release rule](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/docs/phase2/CLAIM_EVIDENCE_STANDARD.md#L125-L127).

The integrity manifest is a repository snapshot, not an external trust anchor.

## Proposed change workflow — owner review required

1. **Define scope.** Identify effects on architecture, authority, security, contracts, tests, evidence, documentation, or public claims.
2. **Assess boundaries.** Confirm the change does not introduce a live mode, write-capable connector, credential, historical data, or expanded authority without a separately approved gate.
3. **Update traceability.** Link requirements, implementation, tests, documentation, risks, and ADRs.
4. **Validate locally.** Run applicable tests and evidence validators. Record this only as local validation activity.
5. **Commit the exact state.** Bind evidence and claims to the resulting commit.
6. **Verify GitHub state.** Confirm the push, exact commit, CI conclusion, and manifest result on GitHub.
7. **Review claims.** Match wording to the applicable CE class and carry limitations and prohibited inferences forward.
8. **Authorize publication.** Obtain the named release owner's approval.
9. **Publish and verify.** Create a tag or release only when authorized, then verify the resulting GitHub URL and state.
10. **Monitor and revoke.** Preserve failures and counterexamples; pause or revoke claims when expiry, incidents, source changes, or validation failures occur.

This workflow is a **proposal** derived from existing repository controls. It is not a recorded owner-approved policy.

## State vocabulary

Use these states separately:

- Proposed
- Created
- Updated
- Validated locally
- Committed
- Pushed
- CI verified
- Release approved
- Published
- Operationally authorized
- Executed
- Verified complete

Do not infer a later state from an earlier one.

## Owner decisions required

- Release owner and backup authority
- Version and tag policy
- Required reviewers
- Branch and merge policy
- Evidence-retention policy
- Release rollback and claim-revocation process
- Criteria for security review
- Whether GitHub Releases will be used
- Milestone and target-date governance

All remain **`TBD — owner review required`**.
