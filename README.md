# Simple-Dual

**Evidence-preserving two-layer framework for logical and catalogue-grounded factual hallucination detection.**

## Current implementation

- Current RD1 detector version: `simple-dual-rd1-2.0`
- Current source file: [`src/simple_dual_rd1_v2_0.py`](src/simple_dual_rd1_v2_0.py)
- The v2.0 implementation includes the `L-RECOMMEND-01` logical rule.
- Python 3.10 or later is recommended. The implementation uses the Python standard library; no third-party package installation is required for the supplied commands.

## Repository contents added for RD1 v2.0

```text
src/
  simple_dual_rd1_v2_0.py
data/
  controlled_validation_dataset_rd1_v2_0.csv
 results/
  controlled_validation_results_rd1_v2_0.jsonl
 docs/
  REPRODUCIBILITY_RD1_v2_0.md
 SHA256SUMS.txt
```

The existing root-level files `simple_dual_rd1_final.py`, `standard_64_responses.csv`, and `simple_dual_rd1_results.jsonl` are retained as previously published artefacts. They refer to the earlier implementation / original four-model response dataset and its archived outputs. They should not be confused with the RD1 v2.0 controlled validation files added here.

## Reproduce the RD1 v2.0 checks

Run these commands from the repository root:

```bash
python src/simple_dual_rd1_v2_0.py --self-test
python src/simple_dual_rd1_v2_0.py \
  --batch-csv data/controlled_validation_dataset_rd1_v2_0.csv \
  --output results/controlled_validation_results_rd1_v2_0.jsonl
```

**Important:** Do not add `--require-complete-grid` when running the controlled validation CSV. That option checks the separate Q1-Q16 by four-provider response grid. The controlled file instead uses `CONTROLLED_C0`, `CONTROLLED_C1`, `CONTROLLED_C2`, and `CONTROLLED_C3` as condition identifiers. The returned provider-grid check is therefore not the acceptance criterion for this dataset; the 64 frozen expected labels should be compared row-by-row with the 64 detector outputs.

## Controlled-validation snapshot

The supplied run contains 64 cases (16 cases per condition):

| Condition | Intended outcome | Observed outcome | Cases matched |
|---|---|---|---:|
| C0 | No detected hallucination | (logical=0, factual=0, overall=0) | 16/16 |
| C1 | Factual-only | (logical=0, factual=1, overall=1) | 16/16 |
| C2 | Logical-only | (logical=1, factual=0, overall=1) | 16/16 |
| C3 | Both layers | (logical=1, factual=1, overall=1) | 16/16 |

A row-wise comparison of all three status flags and the diagnostic-state label is provided in `results/controlled_validation_label_comparison_rd1_v2_0.csv`; all 64 rows match the frozen labels. This is **controlled implementation verification**, not an estimate of generalised accuracy on naturally occurring model responses or an independently human-annotated benchmark.

## Scope note for L-RECOMMEND-01

`L-RECOMMEND-01` detects the co-occurrence, within one response, of at least one affirmative recommendation expression and at least one negative recommendation expression. It records the matched text spans. The current rule does not resolve whether the two recommendations concern the same product or the same customer requirement. Its scope should therefore be interpreted as a rule-based text-level conflict indicator, not full semantic resolution of recommendation targets.
