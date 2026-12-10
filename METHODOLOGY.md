# Benchmark methodology — public overview

Prompts AI Lab compares AI model outputs under defined tasks and evaluation conditions. This document describes the public-facing approach, not the internal evaluation implementation.

## Coding

Models receive common zero-shot tasks. First-attempt outputs are retained without manual modification; separately labelled fixes are not equivalent to first-attempt success. Published aggregates distinguish functional results, automated technical quality, UX, estimated cost and chess rule checks where available.

Public methodology: https://prompts.sk/ai-lab/method.html

## Images

Models receive the same image generation or editing task with one attempt per model and task. The public benchmark reports task adherence, cost, generation time and image resolution. Two AI reviewers evaluate requirement fulfilment, with human approval; subjective visitor preferences are evaluated separately.

- Gallery: https://prompts.sk/ai-lab/images.html?sort=score
- Leaderboard: https://prompts.sk/ai-lab/images-models.html
- Methodology: https://prompts.sk/ai-lab/images-method.html

## Interpretation and limitations

- Results are task-, version- and configuration-specific, not universal model rankings.
- Single-attempt evaluations do not establish population-level reliability or statistical significance.
- Code costs are estimates from the source; image costs are reported request costs.
- Coding and image scores are not directly comparable.
- Archived snapshots preserve source dates and displayed precision; they may differ from live results.
- AI-assisted evaluation may contain errors and subjective judgments.
- Public aggregate data is not a fully reproducible benchmark package.

The full cookbook, internal evaluator prompts, scoring implementation, application code and orchestration are outside this repository's scope.
