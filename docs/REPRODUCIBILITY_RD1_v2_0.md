# RD1 v2.0 reproducibility and audit notes

## Controlled validation

The frozen controlled dataset contains 64 rows: 16 each for C0 (clean), C1 (factual-only), C2 (logical-only) and C3 (combined). The RD1 v2.0 implementation reproduced all predefined labels, with 64/64 Four-State Exact Match.

This is specification agreement on known-by-construction cases, not generalised detector accuracy or an independently human-annotated benchmark.

## Self-test and replay

The supplied RD1 v2.0 source passed 16 catalogue-derived reference-answer checks and 10 targeted checks. The controlled CSV was replayed without altering its UTF-8 BOM, response text or expected labels. The batch run did not apply provider-grid enforcement because the controlled CSV uses condition labels in its model_id field.

Run from the repository root:

```bash
python src/simple_dual_rd1_v2_0.py --self-test
python src/simple_dual_rd1_v2_0.py --batch-csv data/controlled_validation_dataset_rd1_v2_0.csv --output results/controlled_validation_results_rd1_v2_0.jsonl
```

Do not pass `--require-complete-grid` for this controlled dataset.

## L-RECOMMEND-01 scope

The rule searches one response for affirmative and negative recommendation expressions and records matched text spans. It does not resolve whether the statements refer to the same product or customer need. Paraphrase robustness, varied negation scope, cross-product attribution and independent human adjudication remain outside the demonstrated test.

## Historical natural-response archive

The root-level `standard_64_responses.csv` and `simple_dual_rd1_results.jsonl` are retained historical materials. Their exact generating source version has not been established against RD1 v2.0; they are not represented as fresh v2.0 outputs.
