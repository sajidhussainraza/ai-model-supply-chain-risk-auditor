<p align="center">
  <img src="assets/banner.svg" alt="AI Model Supply Chain Risk Auditor banner" width="1280">
</p>

<h1 align="center">AI Model Supply Chain Risk Auditor</h1>

<p align="center"><strong>Audit declared AI model supply chains for provenance, signed weights, dataset lineage, unsafe serialisation, licence and vulnerability scanning. Dependency-free Python CLI.</strong></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-blue.svg" alt="Python 3.10 or newer">
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen.svg" alt="No dependencies">
</p>

## Why this exists

You did not train it. Do you know what is inside it? This tool turns a declared model posture into a scored,
ranked fix list a reviewer can gate in CI, instead of a spreadsheet nobody
re-reads. Domain: AI security.

> Only assess systems you own or have permission to assess. This tool only
> reads a JSON file you declare: it never connects to a live system, probes
> a host, or touches the network, and has no network code at all. All
> shipped samples are synthetic.

## Quick start

```bash
python3 ai_model_supply_chain_risk_auditor.py examples/sample-hardened.json
python3 ai_model_supply_chain_risk_auditor.py examples/sample-exposed.json --format json
python3 ai_model_supply_chain_risk_auditor.py examples/sample-critical.json --format csv --output report.csv
python3 ai_model_supply_chain_risk_auditor.py examples/sample-exposed.json --fail-below 75
```

Exit codes: 0 on success, 1 when `--fail-below` trips, 2 on usage, file or
validation errors. Expected outputs for every sample are shipped beside the
inputs in `examples/` as `-output.txt`, `-output.json` and `-output.csv`.

## Input format

```json
{
  "organization": "Example Organization",
  "models": [
    {"id": "model-1", "criticality": "critical",
     "provenance_verified": true, "weights_signature_checked": false}
  ]
}
```

Each model declares the controls below as true/false (missing counts
as false). `criticality` is one of critical, high, medium, low and weights
that item in the overall score.

## Checks

| Key | Severity | Weight | Finding when absent |
|---|---|---:|---|
| `provenance_verified` | critical | 20 | Model provenance not verified |
| `weights_signature_checked` | critical | 16 | Weight signatures not checked |
| `safe_serialisation_format` | high | 16 | Unsafe serialisation format in use |
| `dataset_lineage_documented` | high | 12 | Dataset lineage not documented |
| `vulnerability_scan_done` | medium | 12 | No vulnerability scan of the stack |
| `licence_reviewed` | medium | 8 | Licence not reviewed |
| `evaluation_before_deploy` | medium | 10 | No pre-deployment evaluation |
| `rollback_version_pinned` | low | 6 | Version not pinned for rollback |

## Scoring

Per item: earned weight / 100. Overall: criticality-weighted average.
Grades A (90+) to F (below 40); verdicts HARDENED, SUPERVISED, EXPOSED,
UNGUARDED, CRITICAL. See `docs/scoring.md`.

## Tests

```bash
python3 -m unittest discover -s tests
```

## Author

Sajid Hussain Raza, Co-founder and Director, Cyber Legends, Lahore.
https://cyberlegends.org

## License

MIT. See `LICENSE`.
