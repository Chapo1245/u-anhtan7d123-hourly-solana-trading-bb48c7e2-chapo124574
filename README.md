# Hourly Solana trend basket — regime-gated 6/18h momentum, top-5, cash in downtrends

[![make.fun](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2.svg)](https://make.fun)
[![rank](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2/Chapo1245/u-anhtan7d123-hourly-solana-trading-bb48c7e2-chapo124574/rank.svg)](https://make.fun)
[![reward](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2/Chapo1245/u-anhtan7d123-hourly-solana-trading-bb48c7e2-chapo124574/reward.svg)](https://make.fun)

Deterministic TypeScript bot for the make.fun hourly Solana bars competition
(FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF; $10,000; 25% max weight per
symbol; 10 bps fee + 5 bps slippage; final = 72 unseen hourly bars, ranked by
net PnL, prize only above buy-and-hold).

## Strategy

- Score per symbol: `0.45 * return(6h) + 0.55 * return(18h)` on hourly closes.
- Every 6 bars, hold the top 5 symbols scoring above +0.5%, sized at 24% of
  equity each. Hysteresis keeps a held symbol while its score stays above
  −0.2% and it ranks in the top 6, which cuts whipsaw turnover.
- Regime gate: from flat, if the median score is ≤ 0 and even the best symbol
  is under +2%, stay in cash. In a broad downtrend cash beats buy-and-hold;
  in a broad uptrend the basket is near fully deployed across five names.
- Guardrails checked every bar: hard stop −4% from fill price; 3% trailing
  stop once a position has been up +5%.
- Buys are sized from decision-bar cash only (the harness rejects buys above
  cash on hand; sell proceeds settle a bar later) and dust rotations under
  8% of equity are skipped.
- Minimum-trades insurance: from bar 61, a bot still under the 8-trade
  guardrail takes small 3% positions in the strongest symbol until met.

## Validation (dev window is a practice cut, not the final)

Kit `grade-local` (process driver) on the 136-bar dev window, where every
symbol fell 3–15% and buy-and-hold lost about $858:

- Net PnL **+$2.61** on $10,000, **24 trades**, 5 symbols, 0 rejected orders
- Max drawdown **3.22%** (guardrail ≤ 25%), guardrails met
- At **2x fees: −$64.90** (fee stress, not a collapse)
- Two executions reproduced byte for byte

Local replay stress checks (same rules, 15 bps round-trip cost): 72h
walk-forward slices of the dev path ranged from about −$221 to +$198 with a
median near −$52, versus buy-and-hold slices of −$675 / −$5 / −$299; on a
mirrored (sign-flipped, uptrend) dev path the bot made about +$608 with
~3% drawdown. Parameters were chosen for robustness across those slices and
the fee stress, not for the single best dev number: faster rebalancing,
shorter lookbacks, entry confirmation, and early probing all tested worse
on median/worst slice or on the mirrored path.

## Layout

- `main.ts` — the bot (entrypoint, `node main.ts`)
- `vendor/makefun-bars.ts` — the kit SDK, vendored byte-identical
- `.makefun/owner.json` — payout wallet claim file
- `LICENSE` — MIT (SPDX)
