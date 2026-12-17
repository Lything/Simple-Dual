# RD1 v2.0 reproducibility and audit notes

## Files

- `src/simple_dual_rd1_v2_0.py`: source code supplied for the current run. Its internal detector version is `simple-dual-rd1-2.0`.
- `data/controlled_validation_dataset_rd1_v2_0.csv`: 64-row controlled validation input. It contains frozen expected labels and four condition identifiers (`CONTROLLED_C0`–`CONTROLLED_C3`).
- `results/controlled_validation_results_rd1_v2_0.jsonl`: the 64 detector records produced by the v2.0 source for that input.
- `results/controlled_validation_label_comparison_rd1_v2_0.csv`: row-wise comparison of frozen expected status flags and diagnostic-state labels against the observed outputs.

## Code identity

SHA-256 of the source code:

`74a30ba947407d28afdc5341551294d38aa3f05d0a5eb94fcbbdb91be1d7c94e`

Original local upload name: `simple_dual_rd1_final(3).py`.

## Verification performed

- Deterministic self-test: passed.
- Standard reference answers tested: 16.
- Targeted checks: 10, including a recommendation-conflict case.
- Controlled validation input rows: 64.
- Output rows: 64.
- C0: 16/16 clean; C1: 16/16 factual-only; C2: 16/16 logical-only; C3: 16/16 both-layer.
- Exact row-wise agreement with the frozen logical, factual, overall, and diagnostic-state labels: 64/64.

## Reproduction commands

Run from the repository root:

```bash
python src/simple_dual_rd1_v2_0.py --self-test
python src/simple_dual_rd1_v2_0.py --batch-csv data/controlled_validation_dataset_rd1_v2_0.csv --output results/controlled_validation_results_rd1_v2_0.jsonl
```

Do not pass `--require-complete-grid` for this controlled dataset: its `model_id` values are condition labels, not the four provider names expected by the separate natural-response grid validator.

## Interpretation and limitations

The 64/64 result establishes agreement with the frozen labels in this constructed controlled test set. It does not establish generalised detection accuracy, independent human annotation agreement, or performance on a broader naturally occurring response corpus.

The recommendation rule `L-RECOMMEND-01` is implemented as a response-level co-occurrence check for affirmative and negative recommendation phrases. It records evidence spans but does not determine whether the two statements refer to the same product or customer need. This known scope limitation should remain explicit in descriptions of the artefact.

The existing repository files `simple_dual_rd1_final.py`, `standard_64_responses.csv`, and `simple_dual_rd1_results.jsonl` are retained as earlier published artefacts. The new controlled dataset and its v2.0 output are separate files and must not be presented as regenerated versions of those earlier natural-response artefacts.
