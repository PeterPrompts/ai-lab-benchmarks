# Data provenance and validation

Last review: 2026-12-18.

This repository contains dated, aggregate benchmark snapshots. It is not a complete reproduction package or a live API.

| Snapshot | Source | Validation status |
| --- | --- | --- |
| [Images, 2026-12-10](benchmarks/images/2026-12-10-leaderboard.csv) | [Published aggregate table](https://prompts.sk/ai-lab/images.html?sort=score) | All 13 model rows cross-checked against the published table; no discrepancies found. |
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

## Code checks (2026-12-18)

- 62 unique model rows and consistent CSV structure.
- Sum of output counts: 315; first-attempt functional outputs: 215 (68.25%, rounded to 68%).
- 58 models have a chess perft result; 36 of them passed all six checks.
- The three NVIDIA Nemotron rows have no functional first-attempt output, so their technical and UX averages are empty (these are measured on working originals only); Nemotron 3.5 Lightning returned no chess code, so its perft values are empty too.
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
