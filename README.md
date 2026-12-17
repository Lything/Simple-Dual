# Simple-Dual

**Evidence-preserving two-layer framework for logical and catalogue-grounded factual hallucination detection.**

## Current RD1 implementation

- Detector version: `simple-dual-rd1-2.0`
- Source: `src/simple_dual_rd1_v2_0.py`
- The v2.0 implementation includes `L-RECOMMEND-01`.
- Python 3.10+; standard library only.

## RD1 v2.0 controlled-validation files

```text
src/simple_dual_rd1_v2_0.py
data/controlled_validation_dataset_rd1_v2_0.csv
results/controlled_validation_results_rd1_v2_0.jsonl  (pending upload)
results/controlled_validation_label_comparison_rd1_v2_0.csv  (pending upload)
docs/REPRODUCIBILITY_RD1_v2_0.md
SHA256SUMS.txt  (pending raw-byte verification)
```

The controlled dataset contains 64 frozen cases: 16 each for C0, C1, C2 and C3. The source and dataset paths have been created through the text Contents API and read back successfully; byte-for-byte comparison against the original ZIP payload is still pending. The JSONL output, comparison CSV and checksum manifest are not yet published. The v2.0 replay matched all four expected condition patterns (64/64 Four-State Exact Match). This is agreement with constructed, predefined cases, not an estimate of generalised real-world accuracy.

## Reproduce

Run from the repository root:

```bash
python src/simple_dual_rd1_v2_0.py --self-test
python src/simple_dual_rd1_v2_0.py --batch-csv data/controlled_validation_dataset_rd1_v2_0.csv --output results/controlled_validation_results_rd1_v2_0.jsonl
```

Do not use `--require-complete-grid` for the controlled dataset: its `model_id` field contains condition identifiers (`CONTROLLED_C0`–`CONTROLLED_C3`), not provider names.

## Interpretation boundary

`L-RECOMMEND-01` detects response-level co-occurrence of affirmative and negative recommendation expressions and records matched spans. It does not resolve whether both statements concern the same product or customer need. Treat it as a text-level rule indicator, not full semantic target resolution.

## Historical artefacts

The existing root-level files `simple_dual_rd1_final.py`, `standard_64_responses.csv` and `simple_dual_rd1_results.jsonl` are retained as historical artefacts. They must not be confused with the v2.0 controlled dataset and replay output. The historical natural-response JSONL has not been regenerated or provenance-matched to the v2.0 source.
