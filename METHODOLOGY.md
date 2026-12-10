# Benchmark methodology — public overview

Prompts AI Lab compares AI model outputs under defined tasks and evaluation conditions. This document describes the public-facing approach, not the internal evaluation implementation.

## Coding

Models receive identical zero-shot tasks. First-attempt outputs are published without manual modification; separately labelled fixes are not equivalent to first-attempt success. Evaluation considers task requirements, whether outputs load, technical quality, usability, cost and generation time.

Public methodology: https://prompts.sk/en/ai-lab/method.html

## Images

The image benchmark compares models on common tasks and reports selected quality, cost and time metrics. See the live image benchmark and its methodology for task-specific definitions.

- Gallery: https://prompts.sk/ai-lab/images.html
- Leaderboard: https://prompts.sk/ai-lab/images-models.html
- Methodology: https://prompts.sk/ai-lab/images-method.html

## Interpretation and limitations

- Results are task-, version- and configuration-specific, not universal model rankings.
- Single-attempt evaluations do not establish population-level reliability or statistical significance.
- Costs depend on provider pricing, configuration and measurement date; estimates are labelled where applicable.
- Coding and image scores are not directly comparable.
- Archived selections may differ from the live leaderboard; incomplete extracts are explicitly labelled.
- AI-assisted evaluation may contain errors and subjective judgments.

The full cookbook, internal evaluator prompts, scoring implementation, application code and orchestration are outside this repository's scope.
