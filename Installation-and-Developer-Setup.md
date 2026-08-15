# Installation and Developer Setup

## Supported baseline

- Python `3.11` or later
- Package version `0.2.0a4` at the verified source anchor
- Runtime dependencies: `numpy>=1.26,<3` and `jsonschema>=4.23,<5`

See [`pyproject.toml`](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/pyproject.toml#L5-L16).

## Clone and create an environment

```bash
git clone https://github.com/redxking/ai-decision-firewall.git
cd ai-decision-firewall

python -m venv .venv

# Linux/macOS
source .venv/bin/activate

# Windows PowerShell
# .venv\Scripts\Activate.ps1

python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Run the Phase 1 synthetic baseline safely

The default `python run_poc.py` command regenerates tracked `data/` and `outputs/baseline/` artifacts. Use separate output paths when you need to preserve the committed baseline:

```bash
python run_poc.py \
  --data-dir /tmp/adf-data \
  --output-dir /tmp/adf-output
```

This is a synthetic simulator run. It is not an operational test or production connection.

## Run the test suite

```bash
PYTHONPATH=src python -m unittest discover -s tests -v
```

The committed test inventory emphasizes safety and evidence invariants. The repository describes 101 tests at this source baseline; a local run is evidence only for the exact local checkout and environment. See [`tests/README.md`](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/tests/README.md).

## Validate Phase 2 synthetic inputs without invoking the engine

```bash
python run_phase2.py --validate-only

python run_phase2.py \
  --config config/phase2_qualification.json \
  --validate-only
```

Both committed configurations use synthetic fixtures. No runnable historical configuration or approved Gate B package is committed.

## Run the offline read-only synthetic fixtures

```bash
python run_phase2.py
python run_phase2.py --config config/phase2_qualification.json
```

The harness writes ignored artifacts under `outputs/replay/` and refuses to overwrite a nonempty run directory. Under the built-in tested path, Phase 2 does not issue an authorization token, construct a broker or target, or produce an operational effect.

## Validate deterministic fixtures and evidence

```bash
python scripts/generate_phase2_qualification_fixture.py --check
python scripts/generate_gate_b_ce2_campaign.py --validate-plan

python scripts/validate_claim_evidence.py

python scripts/validate_claim_evidence.py \
  --record contracts/v0.2.0/examples/phase2-qualification-evidence-record.json \
  --profile P2-CE-002

python scripts/validate_claim_evidence.py \
  --record contracts/v0.2.0/examples/phase2-gate-b-ce2-evidence-record.json \
  --profile P2-CE-003

shasum -a 256 -c MANIFEST.sha256
```

The Gate B campaign `--check` mode performs a new verification execution and does not extend the published denominator. Any change to a bound source, plan, schema, fixture, model, policy, generator, validator, seed, budget, or evaluation time requires a new evidence record. Do not overwrite published results.

## Rebuild the engineering document

```bash
python -m pip install -r requirements-docs.txt
python docs/build_engineering_doc.py
```

Rendered DOCX/PDF output should be visually inspected after generation; successful file creation is not sufficient quality evidence.

## Current CI observation

The verified `main` commit has a [completed successful CI run](https://github.com/redxking/ai-decision-firewall/actions/runs/31862251094) covering Python 3.11 and 3.12, Phase 2 validation and synthetic runs, evidence validators, and manifest verification. This does not establish a security scan, release, deployment, historical pilot, or operational completion.

## Restrictions

- Do not point the harness at real historical or production data without a separately authenticated and approved Gate B package in a restricted environment.
- Do not add secrets, credentials, endpoints, or sensitive identifiers.
- Do not connect Phase 2 to a write-capable system.
- Do not interpret `shadow_read_only` as a current deployed capability.
- Do not infer release approval from local tests or CI success.

The full command source and side-effect warnings are in [README lines 272–377](https://github.com/redxking/ai-decision-firewall/blob/c9e7e63d9cd1d6abe80cd813a061e3bad64c1e43/README.md#L272-L377).
