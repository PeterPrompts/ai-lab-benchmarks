# AI coding benchmark

## December 7, 2026 snapshot

- [Model summary CSV](2026-12-07-model-summary.csv): all 55 rows of the published aggregate model table, retrieved on 2026-12-10.
- Primary source: https://prompts.sk/ai-lab/
- Public methodology: https://prompts.sk/ai-lab/method.html

The source reports five tasks and 280 outputs, of which 201 were functional on the first attempt (72%, rounded). The CSV row totals reconcile to both counts. One model has ten outputs rather than five (Step 5), as shown in the source. Of the 52 models with a chess perft result, 32 passed all six checks.

**Validation note:** The archived CSV passed internal consistency checks on 2026-12-10; the original online table could not be retrieved again during this review. See [data provenance and validation](../../DATA_VALIDATION.md).

## Data dictionary

| Column | Meaning |
| --- | --- |
| snapshot_date | Date stated in the source table |
| model, provider | Labels as published |
| functional_first_attempt | Number of outputs functional on the first attempt |
| outputs | Denominator shown by the source |
| avg_technical_score | Mean automated technical score, 0–100 |
| avg_ux_score | Mean automated UX score, 0–100 |
| chess_perft_passed, chess_perft_total | Passed chess checks and total; empty when unavailable |
| avg_estimated_cost_usd_per_output | Approximate cost in USD per output, as displayed; 0 is not a claim that deployment is free |

Costs are approximate and reflect the source's pricing assumptions. These are aggregate metrics, not raw test traces or an overall ranked score.

## Earlier partial extract

[2026-12-10-selected-results.csv](2026-12-10-selected-results.csv) is a legacy eight-row extract with different metrics from an indexed English leaderboard. It is not directly comparable with the model summary above and could not be independently revalidated during this update. Prefer the December 7 model summary for current repository use; do not combine the two datasets.

No internal prompts, code or execution traces are distributed here.
