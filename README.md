# Does 23/5 Trading Improve Bitcoin ETF Price Tracking?

Bitcoin trades around the clock, while US spot Bitcoin ETFs trade on a weekday schedule. This Python simulation tests whether extending ETF trading to 23/5 reduces the gap between the ETF mid-price and the value of its underlying Bitcoin. It also tests how much of that benefit depends on overnight price adjustment, the speed of price discovery at reopening, and the bid–ask spread.

## Trading schedules

All session times are New York time. The simulation uses a continuous five-minute UTC grid over 30 days starting November 2, 2026.

| Scenario | ETF trading hours |
| --- | --- |
| **A · Weekday sessions** | Monday–Friday, 4:00 a.m.–8:00 p.m. ET, including premarket and after-hours trading |
| **B · 23/5** | Sunday at 9:00 p.m. through Friday at 8:00 p.m. ET, with 8:00–9:00 p.m. pauses Monday–Thursday |

Bitcoin and the ETF's implied fair value continue to move during closures. The model carries forward the last ETF mid-price internally and records mid-prices and quotes only during open sessions.

## Simulation design

The script first illustrates the model on a single set of price paths, then runs **1,000 paired Monte Carlo simulations** for each of three BTC models.

| BTC model | What it captures |
| --- | --- |
| Geometric Brownian motion (GBM) | Constant annualised volatility |
| GARCH(1,1) | Time-varying volatility and volatility clustering |
| GARCH(1,1) with jumps | Volatility clustering and occasional discontinuous price moves |

All paths start at **$100,000 per BTC**, with zero specified price drift and a **60% annualised volatility target** for the diffusion component. The jump model assumes **33 jumps per year** on average, with zero mean log-jump size and a **7%** standard deviation. The BTC models share Gaussian innovations within each run, and the ETF scenarios share pricing shocks. Fixed seeds make the experiment reproducible.

Each ETF share represents **0.0005 BTC**, so its BTC-implied fair value starts at **$50**. In each open interval, the ETF mid-price closes a fraction of the gap to fair value in log-price terms and receives a pricing shock with a **5 bps** standard deviation.

| Session (ET) | Baseline adjustment speed | Assumed full bid–ask spread |
| --- | ---: | ---: |
| Regular, 9:30 a.m.–4:00 p.m. | 0.95 | 4 bps |
| Premarket and after-hours, 4:00–9:30 a.m. and 4:00–8:00 p.m. | 0.75 | 12 bps |
| Overnight, 9:00 p.m.–4:00 a.m. | 0.40 | 30 bps |

The sensitivity tests set Scenario A's adjustment speed to **0.99** on its first interval after each measured reopening, vary Scenario B's overnight speed across **0.20, 0.40, and 0.70**, and test overnight full spreads of **15, 30, and 50 bps**.

## What the script reports

- **BTC model diagnostics** — realised volatility, maximum absolute five-minute log return, and lag-one autocorrelation of squared returns.
- **ETF price tracking** — absolute mid-price deviations from BTC-implied fair value across open sessions, shared trading hours, and the extra hours available under 23/5.
- **Reopening** — the gap between the last traded mid-price and current fair value before adjustment, and the deviation after the first price update. The main sensitivity comparison evaluates baseline A, fast-reopening A, and B at the same Scenario A reopening timestamps.
- **Quoted execution costs** — the half-spread relative to the mid-price and the signed buy premium relative to fair value. A negative signed premium means the simulated ask is below fair value.
- **Monte Carlo results** — the distribution of paired tracking differences and the share of simulations in which B has lower mean absolute deviation. Figures show reopening deviations and overnight adjustment sensitivity.

Comparing both schedules at identical timestamps isolates their trading and pricing assumptions from differences in the underlying BTC moves. The extra overnight hours answer a separate question about the tracking quality available during that session.


## Limitations

The experiment uses synthetic prices and hypothetical spreads and adjustment speeds. Results show how the model behaves under those assumptions. The trading calendars omit holidays and early closes. The execution model assumes small orders fill at the quoted bid or ask and excludes commissions, market impact, order-book depth, and slippage.
