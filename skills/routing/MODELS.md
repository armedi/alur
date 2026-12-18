# Routing benchmarks

The evidence behind the model choices and the frontier chain order in [`SKILL.md`](SKILL.md).

Scores with API-priced USD cost per task (checked 2026-12-18): FrontierCode 2.0 (would a maintainer
merge the change) from [Cognition](https://cognition.com/frontiercode) and
[Artificial Analysis](https://artificialanalysis.ai/evaluations/frontiercode-2-0) (AA). Models:
DeepSeek V4.1 Flash 1214, GPT-6.2 Sol, Claude Opus 5.5, and Gemini 4 Neon. Cognition has not
listed DeepSeek 1214 yet, and AA has not published its high-effort cost.

| Model#effort | FrontierCode: Cognition | FrontierCode: AA |
|---|---|---|
| deepseek#high | — | 26.9% |
| deepseek#max | — | 28.4% ($0.46) |
| sol#high | 39.7% ($0.88) | 40.2% ($0.66) |
| opus#high | 36.3% ($2.42) | 35.9% ($2.49) |
| neon#high | 46.2% ($4.38) | 43.3% ($4.91) |
