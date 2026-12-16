# Verification

Local backtest of `main.py` (entry unchanged in this commit) against the
kit dev dataset: 136 hourly bars per symbol (FARTCOIN, JITOSOL, POPCAT,
RAY, SOL, WETH, WIF), orders filled at the next bar's open, 15 bps of
fee plus slippage charged per side, positions flattened at the final
close. Buy-and-hold is an equal slice of every symbol bought at the
first tradable fill and held to the end. This is a local simulation,
not the house grader; pool price impact is ignored (dev depths make it
negligible at these sizes).

| Window | Bot PnL | Buy-and-hold | Trades | Max drawdown |
| --- | ---: | ---: | ---: | ---: |
| First 72 bars | −$272.24 | −$674.83 | 18 | −5.19% |
| Last 72 bars | −$90.60 | −$299.35 | 9 | −1.29% |
| Full 136 bars | −$272.24 | −$858.12 | 18 | −5.19% |

Rolling 72-bar windows (starts every 8 bars): the bot beat buy-and-hold
in 6 of 9, with at least 9 trades and max drawdown no worse than
−5.2% in every window — inside the guardrails (≥8 trades, ≤25%
drawdown). The full-136 figure equals the first-72 figure because the
strategy stops opening trend positions after bar 66 of the 72-bar
final window it is designed for.

Determinism: two identical runs over the first 72 bars produced
byte-identical reply lines. `python3 -m py_compile main.py` passes;
the bot uses only the Python standard library and reads no clock,
environment, or randomness.

Honest expectation: the dev window is a down market where cash defence
flatters this design, and the final window is forward and unseen.
Expect breakeven-or-worse; nothing here promises beating buy-and-hold
live.
