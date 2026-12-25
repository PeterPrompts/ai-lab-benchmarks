# Prompts AI Lab

Independent AI Model Benchmarks & Applied AI Research

Prompts AI Lab is an AI evaluation initiative by Prompts s. r. o., focused on practical AI model capabilities, real-world performance, reliability, generation costs and output quality.

**Live benchmark:** https://prompts.sk/ai-lab/

## Published benchmark snapshots

| Benchmark | Snapshot | Models | Tasks | Outputs | Results |
| --- | --- | ---: | ---: | ---: | --- |
| Code | 2026-12-25 | 67 | 5 | 340 | [Model summary CSV](benchmarks/code/2026-12-25-model-summary.csv) · earlier snapshots [2026-12-21](benchmarks/code/2026-12-21-model-summary.csv), [2026-12-18](benchmarks/code/2026-12-18-model-summary.csv), [2026-12-12](benchmarks/code/2026-12-12-model-summary.csv), [2026-12-07](benchmarks/code/2026-12-07-model-summary.csv) |
| Images | 2026-12-10 | 13 | 10 | 130 | [Leaderboard CSV](benchmarks/images/2026-12-10-leaderboard.csv) |

### AI Coding Benchmark

Models complete common zero-shot tasks. The December 25 snapshot reports 232 of 340 outputs functional on the first attempt (68%). Results include functional outcomes, technical and UX measurements, chess perft results and estimated generation costs.

- [Benchmark documentation and data definitions](benchmarks/code/README.md)
- [Live interactive benchmark](https://prompts.sk/ai-lab/)
- [Public methodology](https://prompts.sk/ai-lab/method.html)

### AI Image Generation Benchmark

Models receive common image generation and editing tasks. The December 10 snapshot covers 13 models from 12 providers and 130 returned images, with a reported total generation cost of USD 7.19. Scores reflect task requirements rather than aesthetic preference.

- [Benchmark documentation and data definitions](benchmarks/images/README.md)
- [Live image gallery](https://prompts.sk/ai-lab/images.html?sort=score)
- [Live image model leaderboard](https://prompts.sk/ai-lab/images-models.html)
- [Public image methodology](https://prompts.sk/ai-lab/images-method.html)

## Repository scope

This repository archives selected research findings and published aggregate evaluation data. Prompts.sk remains the primary source for interactive results and the latest model comparisons.

The internal evaluation framework, orchestration workflows, proprietary implementation, complete testing cookbook, source code and unpublished prompts are outside this repository's scope.

## Methodology and limitations

Benchmark results represent specific model versions, tasks and evaluation conditions. Single-attempt results should not be interpreted as universal measurements of model reliability or overall model capabilities.

- [Public methodology overview](METHODOLOGY.md)
- [Data provenance and validation](DATA_VALIDATION.md)
- [Update history](CHANGELOG.md)
- [Citation metadata](CITATION.cff)
- [Copyright and usage notice](NOTICE.md)

## About Prompts

Prompts s. r. o. is a Slovak technology company focused on applied artificial intelligence, AI consulting, automation and digital solutions.

Website: https://prompts.sk  
Hugging Face: [Prompts organization profile](https://huggingface.co/prompts-sk)  
Contact: info@prompts.sk

## Copyright

Copyright (c) 2026 Prompts s. r. o.

No general open-source or open-data license is granted. Third-party model outputs and materials may be subject to their respective terms and rights. See [NOTICE.md](NOTICE.md).
