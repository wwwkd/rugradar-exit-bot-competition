# RugRadar Exit Bot (OKX OnchainOS Competition)

An intent-driven narrative risk execution skill for Web3 portfolios.

## What it does
RugRadar Exit Bot converts natural-language risk intents into safe, explainable de-risking plans.

Example intent:

> 把 AI 叙事仓位降到中性，单次最多卖 20%，滑点上限 1%，先 dry-run。

The skill will:
1. Parse intent constraints (target risk, max sell %, slippage, min notional)
2. Classify assets by narrative (AI/DePIN/Meme/L2/Infra)
3. Score risk and rank de-risk actions
4. Generate default `DRY_RUN` execution plan
5. Enforce hard safety checks before execution
6. Produce post-trade delta report

## Why this is valuable
- Replaces emotional exits with rule-based execution
- Adds auditable safety and explainability
- Reduces manual friction in narrative rotation

## Key guardrails
- Default mode: `DRY_RUN`
- No execution without explicit confirmation
- Per-action sell cap respected
- Abort when slippage exceeds threshold
- Skip trades with non-positive net recovery
- Avoid unknown/sensitive asset types by default

## Repository structure
- `skills/rugradar-exit-bot/SKILL.md` — core skill definition
- `skills/rugradar-exit-bot/references/pitch.md` — competition pitch notes
- `skills/rugradar-exit-bot/references/demo-script.md` — 60s demo script

## Quick demo flow
1. Provide a portfolio with mixed narrative exposure.
2. Prompt the agent with a de-risk intent.
3. Review dry-run actions, fees, and blocked reasons.
4. Confirm one batch execution.
5. Export before/after exposure and cost report.

## Competition angle
This is not a generic trading bot.
It is an **intent -> decision -> execution -> audit** risk-management pipeline tailored for narrative markets.
