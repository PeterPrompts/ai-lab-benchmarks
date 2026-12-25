# AI coding benchmark

## December 25, 2026 snapshot (current)

- [Model summary CSV](2026-12-25-model-summary.csv): all 67 rows of the published aggregate model table, exported on 2026-12-25 from the AI Lab source data behind the live leaderboard.
- Primary source: https://prompts.sk/ai-lab/models.html
- Change since December 21: three new models, all run through OpenRouter on the maker's own endpoint – Kimi K3.2 Flash (Moonshot AI, released 2026-12-22) – 2 of 5 outputs functional on the first attempt, chess perft 6 of 6; Muse Ember 1.1 (Meta, released 2026-12-08) – 2 of 5, chess perft 6 of 6; Hy4.1 flash (Tencent, released 2026-12-24) – 3 of 5, no chess result.
- Two answers ended at the output limit and contain no complete file: the New York map of Kimi K3.2 Flash (300,000 tokens) and the chess game of Hy4.1 flash (65,536 tokens). Both count as not functional.

The source reports five tasks and 340 outputs, of which 232 were functional on the first attempt (68%). The CSV row totals reconcile to both counts. One model has ten outputs rather than five (Step 5), as shown in the source. Of the 62 models with a chess perft result, 40 passed all six checks.

## December 21, 2026 snapshot (previous)

- [Model summary CSV](2026-12-21-model-summary.csv): all 64 rows of the published aggregate model table, exported on 2026-12-21 from the AI Lab source data behind the live leaderboard.
- Primary source: https://prompts.sk/ai-lab/models.html
- Change since December 18: two new models, Claude Opus 5.6 and Claude Sonnet 5.6 (Anthropic, both released 2026-12-21, run in Claude Code) – 5 of 5 outputs functional on the first attempt and chess perft 6 of 6 each.
- Cost revision: The estimated costs of Claude Fable 5.2, Opus 5.5, Sonnet 5.5 and Haiku 5.5 were recalculated from the run transcripts. The earlier estimate assumed that about 90% of all reported tokens were output, which also counted the tool's own instructions and missed answers dropped at the output limit. Average cost per output in USD: Fable 5.2 6.09 → 4.39, Opus 5.5 3.57 → 3.89, Sonnet 5.5 1.62 → 1.25, Haiku 5.5 0.091 → 0.10. The prices per token did not change. Earlier snapshots keep the original values.

The source reports five tasks and 325 outputs, of which 225 were functional on the first attempt (69%). The CSV row totals reconcile to both counts. One model has ten outputs rather than five (Step 5), as shown in the source. Of the 60 models with a chess perft result, 38 passed all six checks.

## December 18, 2026 snapshot (earlier)

- [Model summary CSV](2026-12-18-model-summary.csv): all 62 rows of the published aggregate model table, exported on 2026-12-18 from the AI Lab source data behind the live leaderboard.
- Primary source: https://prompts.sk/ai-lab/models.html
- Change since December 12: three new models – Mistral 5 Flash (Mistral, preview, released 2026-12-17; 4 of 5 outputs functional on the first attempt – its New York map shows no landmarks or labels and was reclassified as broken; chess perft 6 of 6), Mistral 5 Nano (Mistral, preview, released 2026-12-17; 2 of 5) and DeepSeek V4.1 Flash 1214 (DeepSeek, released 2026-12-14; 3 of 5). Added later the same day: NVIDIA Nemotron 3.5 Super VL, Nemotron 3 Ultra and Nemotron 3.5 Lightning (run through OpenRouter on a full-precision BF16 provider, as NVIDIA has no endpoint of its own there) – 0 of 5 outputs functional on the first attempt each.

The source reports five tasks and 315 outputs, of which 215 were functional on the first attempt (68%). The CSV row totals reconcile to both counts. One model has ten outputs rather than five (Step 5), as shown in the source. Of the 58 models with a chess perft result, 36 passed all six checks.

## December 12, 2026 snapshot (earlier)

- [Model summary CSV](2026-12-12-model-summary.csv): all 56 rows of the published aggregate model table, exported on 2026-12-12 from the AI Lab source data behind the live leaderboard.
- Primary source: https://prompts.sk/ai-lab/models.html
- Change since December 7: one new model, GPT-6.3 Astra (OpenAI, released 2026-12-11, run through the OpenAI API): 5 of 5 outputs functional on the first attempt, chess perft 6 of 6.

The source reports five tasks and 285 outputs, of which 206 were functional on the first attempt (72%, rounded). The CSV row totals reconcile to both counts. One model has ten outputs rather than five (Step 5), as shown in the source. Of the 53 models with a chess perft result, 33 passed all six checks.

## December 7, 2026 snapshot (earlier)

- [Model summary CSV](2026-12-07-model-summary.csv): all 55 rows of the published aggregate model table, retrieved on 2026-12-10.
- Primary source: https://prompts.sk/ai-lab/
- Public methodology: https://prompts.sk/ai-lab/method.html

The source reports five tasks and 280 outputs, of which 201 were functional on the first attempt (72%, rounded). The CSV row totals reconcile to both counts. One model has ten outputs rather than five (Step 5), as shown in the source. Of the 52 models with a chess perft result, 32 passed all six checks.

**Validation note:** The archived CSV passed internal consistency checks on 2026-12-10. On 2026-12-12 its 55 rows were compared with the AI Lab source data for the same models and matched at the displayed precision (only the last digit of a few rounded cost values differs in formatting). See [data provenance and validation](../../DATA_VALIDATION.md).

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

[2026-12-10-selected-results.csv](2026-12-10-selected-results.csv) is a legacy eight-row extract with different metrics from an indexed English leaderboard. It is not directly comparable with the model summary above and could not be independently revalidated during this update. Prefer the latest dated model summary for current repository use; do not combine it with this extract.

No internal prompts, code or execution traces are distributed here.
