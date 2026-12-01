# Playbook

This is the bot's research on how these coins actually behave. Every number comes from the price history, nothing is a guess.

## The fee hurdle

A round trip costs about 1.20% in fees and slippage. The typical move (median, ignoring direction) is 0.41% over 1 hour, 0.82% over 4 hours and 2.24% over 24 hours. Short holds start in a hole, because the typical 1 to 2 hour move is about the same size as the fees.

## Time of day (UK time)

Busiest hours: 15:00 (0.90% avg move), 16:00 (0.81% avg move), 14:00 (0.81% avg move). Quietest: 11:00 (0.54%), 10:00 (0.54%), 07:00 (0.52%).
Best average hour 21:00 (+6.0 basis points), worst 16:00 (-4.5). These drifts are tiny next to the fees, which is why time of day alone rarely works.

## Weekends

Weekend hours move 0.81x as much as weekday hours, so weekends are quieter.

## Alts and BTC

Alts move with BTC in the same hour (average correlation 0.66, average beta 1.25, so a 1% BTC move comes with about a 1.3% alt move). BTC's move one hour earlier barely predicts the next alt hour (correlation 0.003), so the catch up mostly happens inside the same hour.

## After big BTC days

BTC up 5%+ in a day (11 times): BTC's next day averaged +0.55%, up 36% of the time; alts averaged +1.65%.
BTC down 5%+ in a day (7 times): BTC's next day averaged +1.34%, up 43% of the time; alts averaged +2.47%.

## Market regimes

BTC above its 50 day average: yes: average 24h move +0.48%, up 49% of days, a random 24h long after fees -0.72%.
BTC above its 50 day average: no: average 24h move -0.32%, up 44% of days, a random 24h long after fees -1.50%.
high volatility: yes: average 24h move +0.47%, up 50% of days, a random 24h long after fees -0.73%.
high volatility: no: average 24h move -0.08%, up 45% of days, a random 24h long after fees -1.28%.

## Coins

| Coin | Yearly volatility | Return over the period | Daily volume (USD m) |
|---|---|---|---|
| BTC-USD | 44% | -30% | 764.2 |
| ETH-USD | 58% | -40% | 286.6 |
| ZEC-USD | 122% | +148% | 104.8 |
| XRP-USD | 62% | -53% | 85.0 |
| SOL-USD | 63% | -42% | 83.4 |
| HYPE-USD | 84% | +119% | 38.2 |
| NEAR-USD | 103% | +101% | 25.3 |
| VVV-USD | 152% | +2538% | 8.4 |
| SUI-USD | 83% | -49% | 8.0 |
| ADA-USD | 75% | -61% | 7.6 |
| LINK-USD | 67% | -24% | 7.4 |
| LTC-USD | 58% | -44% | 7.2 |
| DOGE-USD | 66% | -56% | 6.7 |
| UNI-USD | 92% | -11% | 6.7 |
| XLM-USD | 78% | -46% | 6.3 |
| QNT-USD | 104% | +46% | 5.7 |
| TAO-USD | 92% | -30% | 5.2 |
| AERO-USD | 101% | -32% | 4.5 |
| PEPE-USD | 93% | -13% | 4.4 |
| AVAX-USD | 72% | -48% | 4.3 |
| HBAR-USD | 69% | -61% | 4.2 |
| LIGHTER-USD | 140% | +86% | 4.0 |
| ENA-USD | 109% | -55% | 3.6 |
| ONDO-USD | 94% | -38% | 3.6 |
| AAVE-USD | 81% | -41% | 3.3 |

## Verdict from the latest backtest

**Nothing is proven.** None of the 8 setup families made money after fees on data they weren't built on, in a way that clearly beat random entries. Live trading stays off. Test mode will still trade the best 3 unproven setups with fake money, so you can watch how they do against real prices and fees. None of them can go live.


No setup is proven, so nothing can trade live. See the test mode setups in the backtest report for what's being paper traded.

## Risk rules the bot enforces

1. Never risk more than 2.0% of the pot on one trade. Position size comes from the stop distance, capped at £40.
2. At most 2 positions open and 3 new trades a day.
3. Stop for the day after losing £5.
4. Halt completely if the pot falls to £80, until you turn it back on.
5. Spot only, long only. No leverage, margin, futures or perpetuals, ever.
