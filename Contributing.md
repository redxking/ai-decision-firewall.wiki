# Contributing

## Current governance status

This repository does not include an open-source license. Public availability does not itself grant permission to use, modify, or redistribute the work. Contribution acceptance, inbound licensing, DCO or CLA requirements, reviewer authority, code of conduct, support commitments, and merge policy are **`TBD — owner review required`**.

Until those decisions are published, use issues for bounded proposals, questions, and non-sensitive defect reports. Do not assume that an accepted issue or pull request authorizes merge, release, reuse, or operational deployment.

## Safety boundary

Do not submit:

- real incident records or historical organizational telemetry;
- direct or pseudonymous identifiers;
- secrets, credentials, tokens, endpoints, or internal references;
- an approved or proposed real Gate B package;
- source-specific mappings, custody records, approval records, or linkable historical hashes;
- a live or production execution mode;
- write-capable identity, endpoint, network, cloud, or ticketing connectors; or
- claims of deployment, approval, efficacy, security assurance, or operational completion without evidence.

Use synthetic examples and minimal reproductions. The [security policy](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/SECURITY.md#L3-L17) controls vulnerability reporting and prohibited public content.

## Proposed contribution workflow — owner review required

1. Open or identify a scoped issue.
2. State the objective, context, exclusions, dependencies, acceptance criteria, validation evidence, security considerations, and definition of done.
3. Identify affected requirements, risks, ADRs, contracts, and public claims.
4. Keep changes within the repository's synthetic and read-only boundaries unless a separately authorized decision expands scope.
5. Add or update tests for safety-relevant behavior.
6. Update documentation and traceability when behavior or claims change.
7. Run the applicable local checks.
8. Submit for review only after contribution terms and repository policy permit it.
9. Treat reviewer comments, CI, merge, release, and operational authorization as distinct states.

## Developer validation

From the repository root:

```bash
python -m pip install -r requirements.txt
PYTHONPATH=src python -m unittest discover -s tests -v
python run_phase2.py --validate-only
python scripts/generate_phase2_qualification_fixture.py --check
python scripts/generate_gate_b_ce2_campaign.py --validate-plan
python scripts/validate_claim_evidence.py
shasum -a 256 -c MANIFEST.sha256
```

Use temporary or separate output locations when preserving committed baseline artifacts matters. See [[Installation and Developer Setup]]. A successful local run is not a verified GitHub CI result or release.

## Vulnerability reports

Use GitHub private vulnerability reporting or a Security Advisory when available. If no private channel is visible, open a public issue containing only a minimal, non-sensitive description and request private coordination.

Do not publish exploit details, real telemetry, identifiers, secrets, sensitive paths, approval records, or operational information.

## Definition of done

A change is not done until:

- intended behavior is implemented;
- applicable tests pass;
- safety and authority boundaries remain intact;
- requirements and documentation are updated;
- evidence and claims remain correctly bounded;
- no sensitive data is introduced;
- review is complete;
- the exact GitHub state is verified; and
- any required release approval is recorded.

## Sources

- [Installation and test commands](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/README.md#L272-L377)
- [Test coverage](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/tests/README.md)
- [Security reporting](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/SECURITY.md#L9-L17)
- [Licensing status](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/README.md#L490-L492)
