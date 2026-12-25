# Data provenance and validation

Last review: 2026-12-25.

This repository contains dated, aggregate benchmark snapshots. It is not a complete reproduction package or a live API.

| Snapshot | Source | Validation status |
| --- | --- | --- |
| [Images, 2026-12-10](benchmarks/images/2026-12-10-leaderboard.csv) | [Published aggregate table](https://prompts.sk/ai-lab/images.html?sort=score) | All 13 model rows cross-checked against the published table; no discrepancies found. |
| [Code, 2026-12-25](benchmarks/code/2026-12-25-model-summary.csv) | [AI Lab model leaderboard](https://prompts.sk/ai-lab/models.html) | Exported from the AI Lab source data behind the published leaderboard and compared with the 2026-12-21 snapshot; the only change is three new models. |
| [Code, 2026-12-21](benchmarks/code/2026-12-21-model-summary.csv) | [AI Lab model leaderboard](https://prompts.sk/ai-lab/models.html) | Exported from the AI Lab source data behind the published leaderboard and compared with the 2026-12-18 snapshot; the only changes are two new models and four revised cost estimates. |
| [Code, 2026-12-18](benchmarks/code/2026-12-18-model-summary.csv) | [AI Lab model leaderboard](https://prompts.sk/ai-lab/models.html) | Exported from the AI Lab source data behind the published leaderboard. The same export run for the 2026-12-12 date reproduced all 56 rows of that snapshot exactly. |
| [Code, 2026-12-12](benchmarks/code/2026-12-12-model-summary.csv) | [AI Lab model leaderboard](https://prompts.sk/ai-lab/models.html) | Exported from the AI Lab source data behind the published leaderboard; all 56 rows checked against the leaderboard at the displayed precision. |
| [Code, 2026-12-07](benchmarks/code/2026-12-07-model-summary.csv) | [AI Lab](https://prompts.sk/ai-lab/) | Internal consistency checked on 2026-12-10; on 2026-12-12 all 55 rows matched the AI Lab source data for the same models at the displayed precision (rounding of a few cost values differs only in the last digit). |
| [Earlier Code extract](benchmarks/code/2026-12-10-selected-results.csv) | [English model leaderboard](https://prompts.sk/en/ai-lab/models.html) | Legacy partial extract; source revalidation pending. Not recommended for combined analysis. |

## Images checks

- 13 unique models across 12 providers.
- All model labels, release dates, scores, requirement points, counts, reported costs, times and resolutions match the published aggregate table at the displayed precision.
- 130 returned images from 130 requests; 10 tasks per model.
- Sum of displayed model-level total costs: USD 7.19.
- Release dates are source-reported rather than independently confirmed with model providers.

## Code checks (2026-12-25)

- 67 unique model rows and consistent CSV structure.
- Sum of output counts: 340; first-attempt functional outputs: 232 (68.24%, rounded to 68%).
- 62 models have a chess perft result; 40 of them passed all six checks.
- The 64 rows shared with the 2026-12-21 snapshot are identical apart from the date column.
- Two answers ended at the output limit and contain no complete file: the New York map of Kimi K3.2 Flash (300,000 tokens) and the chess game of Hy4.1 flash (65,536 tokens). Both count as not functional; their cost is included in the average cost per output. Hy4.1 flash therefore has no perft values.
- The perft result covers move generation only: the chess outputs of Kimi K3.2 Flash and Muse Ember 1.1 passed it, but neither page was playable on the first attempt.

## Code checks (2026-12-21)

- 64 unique model rows and consistent CSV structure.
- Sum of output counts: 325; first-attempt functional outputs: 225 (69.23%, rounded to 69%).
- 60 models have a chess perft result; 38 of them passed all six checks.
- Of the 62 rows shared with the 2026-12-18 snapshot, 58 are identical apart from the date column; the other four differ only in the estimated cost.
- The estimated costs of Claude Fable 5.2, Opus 5.5, Sonnet 5.5 and Haiku 5.5 were recalculated from the run transcripts. The earlier estimate assumed that about 90% of all reported tokens were output, which also counted the tool's own instructions and missed answers dropped at the output limit. Average cost per output in USD: Fable 5.2 6.09 → 4.39, Opus 5.5 3.57 → 3.89, Sonnet 5.5 1.62 → 1.25, Haiku 5.5 0.091 → 0.10. The prices per token did not change. Earlier snapshots keep the original values.
- For the two new models and the revised rows, the cost is output tokens × the public output price; input tokens are not included. Output tokens of the four revised models are partly inferred from the growth of the context, because their transcripts do not record every request in full.

## Code checks (2026-12-18)

- 62 unique model rows and consistent CSV structure.
- Sum of output counts: 315; first-attempt functional outputs: 215 (68.25%, rounded to 68%).
- 58 models have a chess perft result; 36 of them passed all six checks.
- The three NVIDIA Nemotron rows have no functional first-attempt output; their technical and UX averages are measured on the broken originals like every other row. Nemotron 3.5 Lightning returned no chess code, so its perft values are empty.
- The 56 rows shared with the 2026-12-12 snapshot are identical apart from the date column; three rows were new at first publication; the three NVIDIA Nemotron rows were added later the same day.

## Code checks (2026-12-12)

- 56 unique model rows and consistent CSV structure.
- Sum of output counts: 285; first-attempt functional outputs: 206 (72.28%, rounded to 72%).
- 53 models have a chess perft result; 33 of them passed all six checks.
- Costs per output are computed from the total estimated cost divided by the number of outputs and rounded to two significant digits (two decimals at USD 1 and above).

## Code checks (2026-12-07)

- 55 unique model rows and consistent CSV structure.
- Sum of output counts: 280; first-attempt functional outputs: 201 (71.79%, rounded to 72%).
- Functional counts do not exceed output counts; technical and UX scores are within 0–100.
- Chess check counts do not exceed their denominators; missing values are retained.
- These checks establish internal consistency only, not a fresh match against the original published source.

## Publication practice

- Preserve dated snapshots; do not silently overwrite prior results with newer model versions or pricing.
- Record the original source, snapshot date, metric definitions, units and any known limitations.
- Keep estimates distinct from reported request costs.
- Review new exports against the source before release.
- Exclude internal prompts, complete cookbooks, proprietary evaluation code, raw execution traces, credentials, infrastructure configuration and unpublished customer data.
- No general open-data license is granted; see [NOTICE.md](NOTICE.md).
