# FX Quant 外汇十策略模拟盘

- Updated (UTC): 2026-12-31T00:11:35+00:00 | Runs: 37 | Inception: 2026-12-21T18:36:44.793773+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **9 双周期趋势 Dual Timeframe $5,018.31**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 9 双周期趋势 Dual Timeframe | $5,018.31 | $+18.31 | +0.37% | -0.38% | $1.43 | 95% | $6,897.91 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 2 | 1 均线趋势 MA Trend | $5,018.17 | $+18.17 | +0.36% | -0.38% | $1.57 | 86% | $6,424.41 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 1 |
| 3 | 14 期权买Put做空方向 Options Long Put $2,000 | $2,006.79 | $+6.79 | +0.34% | -0.50% | $1.23 | 0% | $1,950.28 | L0.40xput1 | 0 |
| 4 | 4 EMA交叉 | $5,016.90 | $+16.90 | +0.34% | -0.40% | $1.28 | 86% | $6,423.14 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 5 | 12 做空趋势多空 外汇 Short Trend L/S | $5,011.38 | $+11.38 | +0.23% | -0.39% | $1.48 | 81% | $6,349.60 | EURUSD=X -9%, GBPUSD=X -9%, USDJPY=X +9%, AUDUSD=X -9%, USDCAD=X +9%, USDCHF=X +9%, NZDUSD=X -9%, EURJPY=X -9%, GBPJPY=X -9% | 1 |
| 6 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $2,003.47 | $+3.47 | +0.17% | -0.09% | $0.64 | 0% | $2,005.30 | S0.40xcall1, L0.40xcall1 | 0 |
| 7 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,003.21 | $+3.21 | +0.16% | -0.07% | $1.22 | 0% | $2,007.90 | S0.40xput1, L0.40xput1, S0.40xcall1, L0.40xcall1 | 0 |
| 8 | 3 动量多空 Momentum L/S | $5,006.28 | $+6.28 | +0.13% | -0.42% | $4.74 | 95% | $4,988.96 | USDJPY=X +16%, USDCAD=X +16%, USDCHF=X +16%, EURGBP=X -16%, EURJPY=X -16%, GBPJPY=X -16% | 0 |
| 9 | 11 做空动量多空 外汇 Short Momentum L/S | $5,002.12 | $+2.12 | +0.04% | -0.42% | $2.70 | 90% | $4,990.45 | USDJPY=X +15%, USDCAD=X +15%, USDCHF=X +15%, EURGBP=X -15%, EURJPY=X -15%, GBPJPY=X -15% | 0 |
| 10 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 11 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 12 | 2 唐奇安突破 Donchian | $4,999.12 | $-0.88 | -0.02% | -0.09% | $3.13 | 38% | $6,893.50 | EURUSD=X -10%, GBPUSD=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 1 |
| 13 | 7 布林带回归 | $4,994.32 | $-5.68 | -0.11% | -0.20% | $4.72 | 42% | $3,728.45 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, EURJPY=X +8%, GBPJPY=X +8% | 2 |
| 14 | 10 网格回归 Grid-Lite | $4,993.64 | $-6.36 | -0.13% | -0.29% | $5.61 | 85% | $3,310.63 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, AUDUSD=X +8%, USDCAD=X -8%, USDCHF=X -8%, NZDUSD=X +8%, EURGBP=X +8%, EURJPY=X +8%, GBPJPY=X +8% | 0 |
| 15 | 8 波动率突破 Vol Breakout | $4,993.08 | $-6.92 | -0.14% | -0.25% | $6.34 | 63% | $6,336.25 | EURUSD=X -9%, GBPUSD=X -9%, USDJPY=X +9%, USDCAD=X +9%, NZDUSD=X -9%, EURGBP=X -9%, EURJPY=X -9% | 1 |
| 16 | 6 RSI均值回归 | $4,986.67 | $-13.33 | -0.27% | -0.43% | $4.21 | 76% | $3,732.68 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, AUDUSD=X +8%, USDCAD=X -8%, USDCHF=X -8%, NZDUSD=X +8%, EURJPY=X +8%, GBPJPY=X +8% | 0 |
| 17 | 5 MACD趋势 | $4,973.44 | $-26.56 | -0.53% | -0.54% | $5.39 | 36% | $4,980.14 | AUDUSD=X +9%, USDCAD=X -9%, USDCHF=X -9%, NZDUSD=X +9% | 0 |
| 18 | 18 期权买跨式 Long Straddle $2,000 | $1,983.12 | $-16.88 | -0.84% | -0.84% | $2.72 | 0% | $1,887.16 | L0.40xcall1, L0.40xput1 | 0 |

Prices: EURUSD=X 1.0600, GBPUSD=X 1.2700, USDJPY=X 162.4040, AUDUSD=X 0.6474, USDCAD=X 1.4426, USDCHF=X 0.8689, NZDUSD=X 0.5349, EURGBP=X 0.8344, EURJPY=X 172.1120, GBPJPY=X 206.2430

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
