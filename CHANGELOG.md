# Changelog

## 2026-12-25 — Code snapshot update

- Added the Code model summary dated 2026-12-25: 67 models, 232 functional outputs / 340 total.
- New models, all run through OpenRouter on the maker's own endpoint: Kimi K3.2 Flash (Moonshot AI, released 2026-12-22) – 2 of 5 outputs functional on the first attempt, chess perft 6 of 6; Muse Ember 1.1 (Meta, released 2026-12-08) – 2 of 5, chess perft 6 of 6; Hy4.1 flash (Tencent, released 2026-12-24) – 3 of 5, no chess result.
- Two answers ended at the output limit and contain no complete file: the New York map of Kimi K3.2 Flash (300,000 tokens) and the chess game of Hy4.1 flash (65,536 tokens). Both count as not functional.
- Kept all earlier snapshots unchanged; all 64 shared rows are identical to 2026-12-21.
- Updated the README tables and data validation notes.

## 2026-12-21 — Code snapshot update

- Added the Code model summary dated 2026-12-21: 64 models, 225 functional outputs / 325 total.
- New models: Claude Opus 5.6 and Claude Sonnet 5.6 (Anthropic, released 2026-12-21) – 5 of 5 outputs functional on the first attempt, chess perft 6 of 6 each.
- The estimated costs of Claude Fable 5.2, Opus 5.5, Sonnet 5.5 and Haiku 5.5 were recalculated from the run transcripts. The earlier estimate assumed that about 90% of all reported tokens were output, which also counted the tool's own instructions and missed answers dropped at the output limit. Average cost per output in USD: Fable 5.2 6.09 → 4.39, Opus 5.5 3.57 → 3.89, Sonnet 5.5 1.62 → 1.25, Haiku 5.5 0.091 → 0.10. The prices per token did not change. Earlier snapshots keep the original values.
- Kept the 2026-12-18, 2026-12-12 and 2026-12-07 snapshots unchanged; 58 of the 62 shared rows are identical to 2026-12-18.
- Updated the README tables and data validation notes.

## 2026-12-18 — Code snapshot update

- Added the Code model summary dated 2026-12-18: 62 models, 215 functional outputs / 315 total.
- New models: Mistral 5 Flash (Mistral, preview, released 2026-12-17) – 4 of 5 outputs functional on the first attempt, chess perft 6 of 6; Mistral 5 Nano (Mistral, preview, released 2026-12-17) – 2 of 5; DeepSeek V4.1 Flash 1214 (DeepSeek, released 2026-12-14) – 3 of 5.
- Kept the 2026-12-12 and 2026-12-07 snapshots unchanged; the export reproduced all 56 rows of the 2026-12-12 snapshot.
- Updated the README tables and data validation notes.
- Same-day correction: the Mistral 5 Flash New York map (no landmarks or labels ever drawn) was reclassified as broken after review, so the snapshot counts 215 functional outputs instead of 216 and Mistral 5 Flash 4 of 5.
- Same-day addition: NVIDIA Nemotron 3.5 Super VL, Nemotron 3 Ultra and Nemotron 3.5 Lightning (OpenRouter, pinned to a full-precision BF16 provider) – 0 of 5 outputs functional on the first attempt each; the snapshot now has 62 models and 315 outputs.

## 2026-12-12 — Code snapshot update

- Added the Code model summary dated 2026-12-12: 56 models, 206 functional outputs / 285 total.
- New model: GPT-6.3 Astra (OpenAI, released 2026-12-11) – 5 of 5 outputs functional on the first attempt, chess perft 6 of 6.
- Kept the 2026-12-07 snapshot unchanged and compared its 55 rows with the AI Lab source data; no discrepancies beyond the last digit of a few rounded costs.
- Updated the README tables and data validation notes.

## 2026-12-10 — Pre-publication data review

- Cross-checked all 13 Images rows against the public aggregate table.
- Rechecked the Code CSV for internal consistency; documented the inability to retrieve its original source again.
- Added data provenance and validation notes and linked them from the README files.
- Added selected, snapshot-specific image benchmark findings.
- Kept the repository private; no license or visibility changes.

## 2026-12-10 — Published aggregate snapshots

- Archived all 55 rows of the Code model summary dated 2026-12-07 (201 functional outputs / 280 total).
- Archived all 13 rows of the Images leaderboard dated 2026-12-10 (130 images, USD 7.19 aggregate cost).
- Added source links, data dictionaries, units and limitations.
- Added direct dataset navigation to the root README.
- Labelled the earlier partial coding extract as legacy and not revalidated during this update.
- Clarified the distinction between estimated code costs and reported image request costs.

## 2026-12-10 — Research repository setup

- Added public-facing methodology overview and interpretation limits.
- Added separate coding and image benchmark directories.
- Added a partial coding leaderboard extract with source date, units and pricing-estimate flags.
- Documented the image benchmark launch and linked the interactive gallery and leaderboard.
- Retained existing citation and copyright notices; no open-source or open-data license added.

Repository visibility remains unchanged.
