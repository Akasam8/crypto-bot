# Backtest report

**Nothing is proven.** None of the 8 setup families made money after fees on data they weren't built on, in a way that clearly beat random entries. Live trading stays off. Test mode will still trade the best 3 unproven setups with fake money, so you can watch how they do against real prices and fees. None of them can go live.

Data: 25 coins, hourly candles from 2026-01-01 to 2027-01-01. Setups were picked on 2026-01-09 to 2026-08-25 and judged on 2026-09-01 to 2027-01-01, which they never saw. 252 setup variations were tried in total, so some will look good on training data by pure luck. That's why only the unseen year and the walk forward periods count.

Every trade pays 0.5% Coinbase taker fee plus 0.1% slippage on the way in and again on the way out, so a round trip costs about 1.20%. A trade has to move that much just to break even.

For comparison, over the test period simply holding BTC returned -36.57% and holding all the coins equally returned -5.74%.

## Results by setup

| Setup | Test trades | Win rate | Avg per trade after fees | Profit factor | Beat random? | Walk forward | Verdict |
|---|---|---|---|---|---|---|---|
| Breakout with volume | 0 | n/a | n/a | n/a | n/a | n/a | failed on training |
| Oversold bounce in a BTC uptrend | 0 | n/a | n/a | n/a | n/a | n/a | failed on training |
| Volume spike continuation | 0 | n/a | n/a | n/a | n/a | n/a | failed on training |
| Alt catching up to BTC | 0 | n/a | n/a | n/a | n/a | n/a | failed on training |
| Trend pullback | 0 | n/a | n/a | n/a | n/a | n/a | failed on training |
| Trend breakout | 64 | 50% | +6.50% | 2.46 | no | 1/2 positive | failed |
| Moving average cross | 150 | 41% | +0.83% | 1.15 | no | 1/2 positive | failed |
| Momentum leader | 57 | 54% | +3.10% | 1.61 | no | 0/2 positive | failed |

## Breakout with volume

Failed: nothing was profitable after fees on the training data.

## Oversold bounce in a BTC uptrend

Failed: nothing was profitable after fees on the training data.

## Volume spike continuation

Failed: nothing was profitable after fees on the training data.

## Alt catching up to BTC

Failed: nothing was profitable after fees on the training data.

## Trend pullback

Failed: nothing was profitable after fees on the training data.

## Trend breakout

Best version on training data: `trend_breakout[btc_filter=False,days=20]|168h|timed`. Rule: Price breaks above its highest point of the last 20 days while above its 20 day average. Hold up to 168h, no target, stop about 2x expected move, otherwise sell at the max hold time.

Training: 140 trades, +2.226% per trade, win rate 44%.

Unseen test period: 64 trades, +6.498% per trade after fees (+6.870% if entries filled as maker), win rate 50%, average win +21.87%, average loss -8.88%, profit factor 2.46, worst losing streak 5, 75% of months positive. Exits: target 0%, stop 11%, time 89%.

The same trades slid to random times averaged -0.625%. To pass, the setup had to beat +18.868%, which only 2.5% of random runs reach. Share of random runs that did at least as well as the setup: 9.0%.

By market regime: BTC above 50d avg: yes: 52 trades, +8.817%; BTC above 50d avg: no: 12 trades, -3.549%; high volatility: yes: 47 trades, +8.109%; high volatility: no: 17 trades, +2.046%.

Walk forward inside the training period (picked on 4 months, tested on the next 2): 2026-05-09 to 2026-07-09: 26 trades, -4.267% per trade, -5.895% vs the 75th percentile of random timing; 2026-07-09 to 2026-08-25: 40 trades, +7.360% per trade, +5.558% vs the 75th percentile of random timing.

**Failed because:** didn't clearly beat random entries (6.50% vs 18.87% for the top 2.5% of random runs); walk forward: only 1 of 2 unseen periods made money and beat random timing.

## Moving average cross

Best version on training data: `ma_cross[fast=48,slow=240]|168h|timed`. Rule: The 2 day average crosses above the 10 day average. Hold up to 168h, no target, stop about 2x expected move, otherwise sell at the max hold time.

Training: 324 trades, +0.552% per trade, win rate 40%.

Unseen test period: 150 trades, +0.828% per trade after fees (+1.180% if entries filled as maker), win rate 41%, average win +14.93%, average loss -9.11%, profit factor 1.15, worst losing streak 16, 50% of months positive. Exits: target 0%, stop 15%, time 85%.

The same trades slid to random times averaged -1.721%. To pass, the setup had to beat +2.973%, which only 2.5% of random runs reach. Share of random runs that did at least as well as the setup: 13.0%.

By market regime: BTC above 50d avg: yes: 77 trades, +4.406%; BTC above 50d avg: no: 73 trades, -2.947%; high volatility: yes: 104 trades, +4.239%; high volatility: no: 46 trades, -6.885%.

Walk forward inside the training period (picked on 4 months, tested on the next 2): ? to ?: nothing passed training; 2026-07-09 to 2026-08-25: 76 trades, +0.800% per trade, +0.577% vs the 75th percentile of random timing.

**Failed because:** profit factor 1.15 below 1.2; didn't clearly beat random entries (0.83% vs 2.97% for the top 2.5% of random runs); only 50% of test months were positive; walk forward: only 1 of 2 unseen periods made money and beat random timing.

## Momentum leader

Best version on training data: `momentum_leader[top=3]|168h|tight`. Rule: Once a day, buy a coin that's in the top 3 for 7 day gains, up on the week, while BTC is above its 50 day average. Hold up to 168h, target about 1x expected move, stop about 1x.

Training: 110 trades, +1.019% per trade, win rate 54%.

Unseen test period: 57 trades, +3.096% per trade after fees (+3.456% if entries filled as maker), win rate 54%, average win +15.09%, average loss -11.20%, profit factor 1.61, worst losing streak 6, 50% of months positive. Exits: target 49%, stop 21%, time 30%.

The same trades slid to random times averaged -1.284%. To pass, the setup had to beat +9.910%, which only 2.5% of random runs reach. Share of random runs that did at least as well as the setup: 18.5%.

By market regime: BTC above 50d avg: yes: 57 trades, +3.096%; high volatility: yes: 31 trades, +5.729%; high volatility: no: 26 trades, -0.042%.

Walk forward inside the training period (picked on 4 months, tested on the next 2): 2026-05-09 to 2026-07-09: 18 trades, -1.760% per trade, -2.073% vs the 75th percentile of random timing; 2026-07-09 to 2026-08-25: 31 trades, +0.697% per trade, -2.516% vs the 75th percentile of random timing.

**Failed because:** didn't clearly beat random entries (3.10% vs 9.91% for the top 2.5% of random runs); only 50% of test months were positive; walk forward: only 0 of 2 unseen periods made money and beat random timing.

## Test mode setups (unproven)

These looked best over the whole year, which is exactly the data they were picked on, so their numbers are flattering. Test mode trades them with fake money to find out if they hold up on new prices.

**Trend breakout**: Price breaks above its highest point of the last 20 days while above its 20 day average, with BTC above its 50 day average. Hold up to 168h, no target, stop about 2x expected move, otherwise sell at the max hold time. Past year: 164 trades, 44% wins, +4.51% per trade after fees. Last 4 months alone: 52 trades, +8.82% per trade.

**Momentum leader**: Once a day, buy a coin that's in the top 3 for 7 day gains, up on the week, while BTC is above its 50 day average. Hold up to 168h, target about 2x expected move, stop about 1x. Past year: 136 trades, 48% wins, +2.75% per trade after fees. Last 4 months alone: 43 trades, +5.04% per trade.

**Oversold bounce in a BTC uptrend**: RSI(14) drops below 25 while BTC is above its 50 day average. Hold up to 168h, no target, stop about 2x expected move, otherwise sell at the max hold time. Past year: 215 trades, 40% wins, +1.02% per trade after fees. Last 4 months alone: 83 trades, +2.74% per trade.

## Caveats

Trades on different coins often fire at the same time because crypto moves together, so the real number of independent bets is smaller than the trade count. The live bot also caps open positions, so it can't take every signal the backtest took. Spreads and fills on small coins can be worse than the slippage assumed here. Markets change, which is why the backtest reruns every month and drops setups that stop working.
