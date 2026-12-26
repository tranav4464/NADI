# NADI: Network-Adaptive Decision Intelligence for Water Safety

NADI is an evidence-separated decision system for prioritising limited confirmatory water-quality tests under uncertainty. It combines calibrated microbial-risk estimation, explicit model disagreement, fixed-budget adaptive information selection, hydraulic and simulation stress tests, and auditable decision outputs in one reproducible research framework.

The central contribution is the controlled integration of these components under separate evidence contracts. Each result is labelled as laboratory-confirmed, observed, model-estimated, or simulated, so the system distinguishes what was measured from what was inferred and what was stress-tested computationally.

## Research contribution

NADI provides a reproducible workflow for a decision problem that is often treated as a single prediction task:

> Given a limited testing budget and uncertain, heterogeneous evidence, which locations or observations should be tested first, and how should the decision update when new results arrive?

The framework contributes:

- leakage-aware microbial-risk modelling from authentic laboratory-linked observations;
- calibrated risk intervals and explicit model-disagreement signals;
- fixed-budget SDAIF selection for sequential confirmatory testing;
- separate evaluation tracks for authentic observations, real-network hydraulics, and simulated network stress tests;
- provenance manifests, claim-to-evidence matrices, locked result records, and reproducible audit trails;
- decision cards that expose uncertainty and evidence type instead of presenting model output as automatic actuation.

These capabilities support a strong, testable research contribution while preserving the boundary between benchmark evidence and future clinical, municipal, or sensor deployment.

## Validated scope

The primary validated scope is retrospective testing prioritisation using authentic UK Environment Agency laboratory observations. The repository does **not** claim direct sensor-based *E. coli* detection, biological validation of a drinking-water pipe network, or completed municipal deployment.

Four evidence tracks are kept separate:

| Track | Purpose | Evidence status |
|---|---|---|
| Authentic microbial risk | Estimate risk and prioritise confirmatory testing | Laboratory-linked observations |
| Real-network hydraulics | Reconstruct pressure/state behaviour | Observed or reconstructed network data |
| Network simulation | Stress-test conditional source tracing and placement | Simulated |
| Transfer and telemetry | Examine robustness and domain shift | Dataset-specific |

## Repository structure

| Directory | Purpose |
|---|---|
| `src/nadi/` | Reusable decision, calibration, uncertainty, hydraulic, and simulation modules |
| `configs/canonical/` | Guarded canonical experiment configurations |
| `scripts/` | Reproduction, acquisition, evaluation, audit, and packaging entry points |
| `tests/` | Unit, semantic, integrity, provenance, and claim-boundary tests |
| `data/` | Dataset manifests and reproducible data contracts; external downloads are not bundled |
| `data_processed/` | Small, explicitly documented processed artifacts needed by canonical checks |
| `results/` | Structured canonical results and locked evaluation records |
| `reports/` | Performance matrices, audit records, and evidence summaries |
| `docs/` | Methods, evidence boundaries, reproducibility, and submission documentation |
| `figures/` | Publication and research-companion figures |
| `notebooks/` | Executable research companions |
| `dist/` | Reviewer-facing dossier and release assets |

## Reproducibility

Create a clean environment rather than relying on a system installation:

```powershell
python -m venv .venv
.\\.venv\\Scripts\\python.exe -m pip install --upgrade pip
.\\.venv\\Scripts\\python.exe -m pip install -r requirements-lock.txt -e .
```

Run the guarded canonical workflow with unique run identifiers:

```powershell
.\\.venv\\Scripts\\nadi.exe prepare-authentic --config configs\\canonical\\prepare_authentic.json --run-id prepare_review_001
.\\.venv\\Scripts\\nadi.exe train-risk --config configs\\canonical\\train_risk.json --run-id train_review_001
.\\.venv\\Scripts\\nadi.exe calibrate-risk --config configs\\canonical\\calibrate_risk.json --run-id calibrate_review_001
.\\.venv\\Scripts\\nadi.exe evaluate-authentic --config configs\\canonical\\authentic_xylem.json --run-id authentic_review_001
.\\.venv\\Scripts\\nadi.exe evaluate-sdaif --config configs\\canonical\\evaluate_sdaif.json --run-id decision_review_001
.\\.venv\\Scripts\\nadi.exe evaluate-hydraulics --config configs\\canonical\\evaluate_hydraulics.json --run-id hydraulic_review_001
.\\.venv\\Scripts\\nadi.exe run-simulation --config configs\\canonical\\simulation_net3.json --run-id simulation_review_001
.\\.venv\\Scripts\\nadi.exe audit --config configs\\canonical\\audit.json --run-id audit_review_001
.\\.venv\\Scripts\\nadi.exe run-tests --config configs\\canonical\\run_tests.json --run-id tests_review_001
```

The canonical CLI refuses to overwrite an existing run ID and records a hashed manifest for each run. Read [`docs/CLEAN_ENV_REPRODUCTION.md`](docs/CLEAN_ENV_REPRODUCTION.md), [`docs/DATA_AND_EVIDENCE.md`](docs/DATA_AND_EVIDENCE.md), and [`docs/CLAIM_MATRIX.md`](docs/CLAIM_MATRIX.md) before interpreting any result.

## Data and evidence boundary

External datasets are acquired through documented scripts and verified against `provenance/resource_manifest.json`. They are intentionally not committed to this public repository because of size, licensing, and redistribution constraints. The repository therefore contains the acquisition instructions, checksums, preprocessing contracts, and result artifacts needed to audit the workflow without redistributing third-party data.

The public release is not a claim that all external data are permanently mirrored by GitHub. For complete internal continuity, the authors maintain a separate private archive containing permitted data snapshots, run records, local audits, and development material.

## Verification

Run the test suite with:

```powershell
.\\.venv\\Scripts\\python.exe -m pytest -q
```

The CI workflow runs the clean-environment checks. The final claim-to-evidence mapping is in [`docs/CLAIM_MATRIX.md`](docs/CLAIM_MATRIX.md), and the current release audit is in [`reports/final_acceptance_audit.md`](reports/final_acceptance_audit.md).

## Citation and use

If you use the implementation or evidence records, cite the repository using [`CITATION.cff`](CITATION.cff). See [`CONTRIBUTING.md`](CONTRIBUTING.md) and [`SECURITY.md`](SECURITY.md) for contribution and responsible-disclosure guidance.
