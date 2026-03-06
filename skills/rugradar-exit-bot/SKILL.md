---
name: rugradar-exit-bot
description: Manage narrative-risk crypto portfolios with intent-driven de-risking and rebalancing. Use when user asks to reduce exposure for a sector/theme (AI, DePIN, Meme, L2, etc.), rotate weak assets into stronger ones, or exit underperformers with explicit safety checks, dry-run planning, and one-click execution confirmation.
---

Build a **risk-first execution plan** before any transaction.

## Objective
Convert user intent like “把 AI 叙事仓位降到中性” into:
1) asset classification,
2) risk scoring,
3) executable route plan,
4) post-trade report.

## Required flow
1. **Parse intent**
   - Extract: narrative basket, target risk level, max single-action sell %, max slippage, min notional.
2. **Inventory & classify**
   - Group assets by narrative tag (AI/DePIN/Meme/L2/Infra).
   - Mark non-tradable / sensitive assets (staking receipts, LP tokens, bridged wrappers, potential scam contracts).
3. **Score risk (simple and explainable)**
   - Momentum: 24h / 7d relative weakness.
   - Liquidity: depth and spread proxy.
   - Volatility: short-window realized volatility.
   - Concentration: position size concentration.
   - Optional signal: narrative heat decay from social mentions.
4. **Generate dry-run plan (default)**
   - Propose staged exits/rebalances ordered by risk score.
   - For each action show: token, side, notional, estimated slippage, estimated fees, expected net effect.
5. **Safety checks (hard stops)**
   - Abort if slippage > threshold.
   - Abort if estimated net recovery <= 0.
   - Abort if any action exceeds user max single-action %.
6. **Confirmation gate**
   - Ask explicit confirmation before execution.
   - Execute one batch only per confirmation.
7. **Execution & report**
   - Return before/after exposure by narrative.
   - Return realized costs, skipped actions, and why skipped.

## Guardrails (non-negotiable)
- Default mode = `DRY_RUN`.
- Never execute without explicit user confirmation.
- Never touch unknown/high-risk contracts automatically.
- Skip tiny dust actions when fees dominate.
- Keep an audit trail summary suitable for posting in competition deliverables.

## Suggested output format
- **Intent Summary**
- **Risk Snapshot (Before)**
- **Proposed Actions (Dry Run)**
- **Skipped/Blocked Actions + Reasons**
- **Execution Confirmation Prompt**
- **Post-Execution Delta (if executed)**

## Competition demo script (short)
- User: “把 AI 叙事仓位降到中性，单次最多卖 20%。”
- Agent: outputs dry-run with ranked actions + fees/slippage + safety checks.
- User confirms.
- Agent executes one batch and outputs exposure delta report.
