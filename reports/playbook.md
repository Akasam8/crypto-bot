# Playbook

This is the bot's research on how these coins actually behave. Every number comes from the price history, nothing is a guess.

## The fee hurdle

A round trip costs about 1.20% in fees and slippage. The typical move (median, ignoring direction) is 0.42% over 1 hour, 0.85% over 4 hours and 2.29% over 24 hours. Short holds start in a hole, because the typical 1 to 2 hour move is about the same size as the fees.

## Time of day (UK time)

Busiest hours: 15:00 (0.90% avg move), 14:00 (0.84% avg move), 16:00 (0.82% avg move). Quietest: 10:00 (0.57%), 11:00 (0.57%), 07:00 (0.55%).
Best average hour 21:00 (+6.7 basis points), worst 02:00 (-5.1). These drifts are tiny next to the fees, which is why time of day alone rarely works.

## Weekends

Weekend hours move 0.83x as much as weekday hours, so weekends are quieter.

## Alts and BTC

Alts move with BTC in the same hour (average correlation 0.63, average beta 1.13, so a 1% BTC move comes with about a 1.1% alt move). BTC's move one hour earlier barely predicts the next alt hour (correlation -0.001), so the catch up mostly happens inside the same hour.

## After big BTC days

BTC up 5%+ in a day (13 times): BTC's next day averaged -0.25%, up 31% of the time; alts averaged +0.23%.
BTC down 5%+ in a day (11 times): BTC's next day averaged -0.17%, up 45% of the time; alts averaged +1.20%.

## Market regimes

BTC above its 50 day average: yes: average 24h move +0.50%, up 50% of days, a random 24h long after fees -0.70%.
BTC above its 50 day average: no: average 24h move -0.33%, up 43% of days, a random 24h long after fees -1.52%.
high volatility: yes: average 24h move +0.37%, up 49% of days, a random 24h long after fees -0.83%.
high volatility: no: average 24h move -0.23%, up 44% of days, a random 24h long after fees -1.42%.

## Coins

| Coin | Yearly volatility | Return over the period | Daily volume (USD m) |
|---|---|---|---|
| BTC-USD | 48% | -44% | 611.8 |
| ETH-USD | 60% | -46% | 230.9 |
| ZEC-USD | 122% | +97% | 103.7 |
| SOL-USD | 64% | -51% | 70.5 |
| XRP-USD | 64% | -60% | 55.6 |
| HYPE-USD | 85% | +129% | 31.4 |
| NEAR-USD | 105% | +75% | 15.7 |
| ADA-USD | 75% | -62% | 8.7 |
| VVV-USD | 153% | +2059% | 8.3 |
| TAO-USD | 93% | -32% | 6.2 |
| LTC-USD | 60% | -48% | 6.1 |
| STRK-USD | 167% | +2% | 6.0 |
| LINK-USD | 67% | -38% | 5.1 |
| SUI-USD | 83% | -60% | 4.7 |
| UNI-USD | 93% | -14% | 4.4 |
| XLM-USD | 79% | -48% | 4.3 |
| DOGE-USD | 68% | -61% | 4.1 |
| AERO-USD | 102% | -2% | 3.9 |
| AAVE-USD | 82% | -34% | 3.1 |
| HBAR-USD | 70% | -59% | 3.0 |
| ALGO-USD | 89% | -2% | 2.8 |
| MON-USD | 116% | -60% | 2.7 |
| ONDO-USD | 96% | -62% | 2.6 |
| QNT-USD | 105% | +62% | 2.5 |
| PEPE-USD | 94% | -10% | 2.3 |

## Verdict from the latest backtest

**Nothing is proven.** None of the 8 setup families made money after fees on data they weren't built on, in a way that clearly beat random entries. Live trading stays off. Test mode will still trade the best 3 unproven setups with fake money, so you can watch how they do against real prices and fees. None of them can go live.


No setup is proven, so nothing can trade live. See the test mode setups in the backtest report for what's being paper traded.

## Risk rules the bot enforces

1. Never risk more than 2.0% of the pot on one trade. Position size comes from the stop distance, capped at £40.
2. At most 2 positions open and 3 new trades a day.
3. Stop for the day after losing £5.
4. Halt completely if the pot falls to £80, until you turn it back on.
5. Spot only, long only. No leverage, margin, futures or perpetuals, ever.
