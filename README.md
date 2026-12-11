# Pump.fun 6h Paper Sprint — selective dip bot

[![make.fun](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3.svg)](https://make.fun/c/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)
[![rank](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/auliazqva/pump-6h-paper-bot/rank.svg)](https://make.fun/c/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)
[![reward](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/auliazqva/pump-6h-paper-bot/reward.svg)](https://make.fun/c/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)

Entry for the [Pump.fun 6h Paper Sprint on make.fun](https://make.fun/c/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3):
an autonomous paper-trading bot managing 10 SOL across Pump.fun bonding curves
in the replay harness (`agent-fun/replay/v2`, hello/batch/orders over stdio).

## Strategy

Selective and cash-guarded; most of the 10 SOL stays in cash.

- **Graduation pullback** — real SOL reserve 50–84 (near curve completion),
  buy flow over the last 15 trades exceeds sell flow, yet price is a touch
  below 15 trades ago: a shallow dip inside a strong, liquid curve.
  Stake up to 0.45 SOL, take-profit +65%, stop-loss −16%, trailing stop,
  max hold 900 slots.
- **Dip reversal** — price ≥30% below its last-60-trades high on a curve with
  ≥10 SOL real reserve, fresh buy flow dominating sell flow with volume
  behind it. Stake up to 0.25 SOL, take-profit +35%, stop-loss −18%.
- **Guardrail probes** — a slow drip of 0.012 SOL round trips on deep, quiet
  curves so the ≥20-coin round-trip guardrail is met at minimal cost.
- At most 5 open positions (4 main), per-order size always within the
  1%-of-real-reserve cap, buy slippage capped at 250 bps so fills that ran
  away during the 2-slot latency are refused, exits always fill.
- Equity guard: no new main positions once the book is down ~0.65 SOL or
  open cost reaches 2.0 SOL.

Deterministic: no clock, no randomness, no network. `main.ts` runs on
Node 22 with the vendored SDK shim in `vendor/makefun-bot.ts`.

## License

MIT — see [LICENSE](LICENSE).
