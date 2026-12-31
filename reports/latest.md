# FX Quant 外汇十策略模拟盘

- Updated (UTC): 2026-12-31T06:42:01+00:00 | Runs: 38 | Inception: 2026-12-21T18:36:44.793773+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **14 期权买Put做空方向 Options Long Put $2,000 $2,008.45**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 14 期权买Put做空方向 Options Long Put $2,000 | $2,008.45 | $+8.45 | +0.42% | -0.50% | $1.23 | 0% | $1,950.28 | L0.40xput1 | 0 |
| 2 | 9 双周期趋势 Dual Timeframe | $5,018.99 | $+18.99 | +0.38% | -0.38% | $1.43 | 95% | $6,897.88 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 3 | 1 均线趋势 MA Trend | $5,018.62 | $+18.62 | +0.37% | -0.38% | $1.57 | 86% | $6,424.39 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 4 | 4 EMA交叉 | $5,017.36 | $+17.36 | +0.35% | -0.40% | $1.28 | 86% | $6,423.12 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 5 | 12 做空趋势多空 外汇 Short Trend L/S | $5,011.82 | $+11.82 | +0.24% | -0.39% | $1.48 | 81% | $6,349.58 | EURUSD=X -9%, GBPUSD=X -9%, USDJPY=X +9%, AUDUSD=X -9%, USDCAD=X +9%, USDCHF=X +9%, NZDUSD=X -9%, EURJPY=X -9%, GBPJPY=X -9% | 0 |
| 6 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $2,003.65 | $+3.65 | +0.18% | -0.09% | $0.64 | 0% | $2,005.30 | S0.40xcall1, L0.40xcall1 | 0 |
| 7 | 3 动量多空 Momentum L/S | $5,008.30 | $+8.30 | +0.17% | -0.42% | $4.74 | 95% | $4,988.94 | USDJPY=X +16%, USDCAD=X +16%, USDCHF=X +16%, EURGBP=X -16%, EURJPY=X -16%, GBPJPY=X -16% | 0 |
| 8 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,003.28 | $+3.28 | +0.16% | -0.07% | $1.22 | 0% | $2,007.90 | S0.40xput1, L0.40xput1, S0.40xcall1, L0.40xcall1 | 0 |
| 9 | 11 做空动量多空 外汇 Short Momentum L/S | $5,004.04 | $+4.04 | +0.08% | -0.42% | $2.70 | 90% | $4,990.43 | USDJPY=X +15%, USDCAD=X +15%, USDCHF=X +15%, EURGBP=X -15%, EURJPY=X -15%, GBPJPY=X -15% | 0 |
| 10 | 2 唐奇安突破 Donchian | $5,000.27 | $+0.27 | +0.01% | -0.09% | $3.13 | 38% | $6,893.48 | EURUSD=X -10%, GBPUSD=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 11 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 12 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 13 | 8 波动率突破 Vol Breakout | $4,994.10 | $-5.90 | -0.12% | -0.25% | $6.48 | 72% | $5,886.62 | EURUSD=X -9%, GBPUSD=X -9%, USDJPY=X +9%, USDCAD=X +9%, USDCHF=X +9%, NZDUSD=X -9%, EURGBP=X -9%, EURJPY=X -9% | 1 |
| 14 | 7 布林带回归 | $4,993.01 | $-6.99 | -0.14% | -0.23% | $4.97 | 60% | $3,728.19 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, USDCHF=X -8%, NZDUSD=X +8%, EURJPY=X +8%, GBPJPY=X +8% | 2 |
| 15 | 10 网格回归 Grid-Lite | $4,992.87 | $-7.13 | -0.14% | -0.31% | $5.74 | 76% | $3,736.11 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, USDCAD=X -8%, USDCHF=X -8%, NZDUSD=X +8%, EURGBP=X +8%, EURJPY=X +8%, GBPJPY=X +8% | 1 |
| 16 | 6 RSI均值回归 | $4,986.23 | $-13.77 | -0.28% | -0.44% | $4.21 | 76% | $3,732.67 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, AUDUSD=X +8%, USDCAD=X -8%, USDCHF=X -8%, NZDUSD=X +8%, EURJPY=X +8%, GBPJPY=X +8% | 0 |
| 17 | 5 MACD趋势 | $4,974.10 | $-25.90 | -0.52% | -0.54% | $5.39 | 36% | $4,980.13 | AUDUSD=X +9%, USDCAD=X -9%, USDCHF=X -9%, NZDUSD=X +9% | 0 |
| 18 | 18 期权买跨式 Long Straddle $2,000 | $1,982.96 | $-17.04 | -0.85% | -0.85% | $2.72 | 0% | $1,887.16 | L0.40xcall1, L0.40xput1 | 0 |

Prices: EURUSD=X 1.0591, GBPUSD=X 1.2695, USDJPY=X 162.4110, AUDUSD=X 0.6494, USDCAD=X 1.4415, USDCHF=X 0.8703, NZDUSD=X 0.5345, EURGBP=X 0.8340, EURJPY=X 171.9620, GBPJPY=X 206.1720

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
