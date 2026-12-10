# AI image generation benchmark

## December 10, 2026 snapshot

[Leaderboard CSV](2026-12-10-leaderboard.csv) contains all 13 model rows from the published aggregate table, retrieved on 2026-12-10.

The benchmark covers 13 models from 12 providers, ten common tasks, and 130 returned images. The reported aggregate cost is USD 7.19, which reconciles to the CSV. All 130 requests returned images; this does not establish that all task requirements were met.

- [Primary source and gallery](https://prompts.sk/ai-lab/images.html?sort=score)
- [Live leaderboard](https://prompts.sk/ai-lab/images-models.html)
- [Public methodology](https://prompts.sk/ai-lab/images-method.html)

## Selected findings

Within this specific ten-task snapshot:

| Finding | Model | Observed value |
| --- | --- | --- |
| Highest displayed task-adherence score | GPT Image 2.6 Sunburst | 87/100 |
| Lowest average reported cost | Muse Image | USD 0.010 per image |
| Fastest average response | Recraft V4.1 Pro | 6 seconds |
| Lowest displayed cost per requirement point | Muse Image | USD 0.0016 |
| Highest average resolution | MiniMax H3 Image | 16.8 megapixels |

FLUX 3.1 combines a displayed score of 81/100 with an average reported cost of USD 0.015 and a mean response time of seven seconds. These observations describe the tested configurations only and are not universal purchasing recommendations.

All 13 rows were cross-checked against the published aggregate source on 2026-12-10. See [data provenance and validation](../../DATA_VALIDATION.md).

## Data dictionary

| Column | Meaning |
| --- | --- |
| snapshot_date | Date stated in the source table |
| model, provider | Published labels |
| model_release_date | Release date displayed by the source, not separately verified against providers |
| score | Displayed task adherence score, 0–100 |
| requirement_points, requirement_max | Checklist points earned and available |
| images_returned, requests | Counts of returned images and submitted requests |
| avg_cost_usd_per_image | Mean reported request cost in USD |
| total_cost_usd | Aggregate request cost in USD |
| cost_usd_per_requirement_point | Displayed cost per checklist point, in USD |
| avg_time_seconds | Mean request-to-image time in seconds |
| avg_resolution_mpx | Mean image resolution in megapixels |

Displayed values retain the source's precision and rounding. Each model receives a single attempt per task. The results are conditional on model configuration, provider and task mix; they do not establish universal reliability or aesthetic quality.

The full prompt cookbook, scoring prompts, original images and internal workflows are not distributed here.
