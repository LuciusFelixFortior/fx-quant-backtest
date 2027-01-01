# FX Quant 外汇十策略模拟盘

- Updated (UTC): 2027-01-01T02:03:07+00:00 | Runs: 41 | Inception: 2026-12-21T18:36:44.793773+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **14 期权买Put做空方向 Options Long Put $2,000 $2,019.24**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 14 期权买Put做空方向 Options Long Put $2,000 | $2,019.24 | $+19.24 | +0.96% | -0.50% | $1.23 | 0% | $1,950.28 | L0.40xput1 | 0 |
| 2 | 9 双周期趋势 Dual Timeframe | $5,032.24 | $+32.24 | +0.64% | -0.38% | $1.43 | 95% | $6,897.81 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 3 | 1 均线趋势 MA Trend | $5,030.46 | $+30.46 | +0.61% | -0.38% | $1.57 | 86% | $6,424.33 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 4 | 4 EMA交叉 | $5,029.20 | $+29.20 | +0.58% | -0.40% | $1.28 | 86% | $6,423.06 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 5 | 12 做空趋势多空 外汇 Short Trend L/S | $5,023.04 | $+23.04 | +0.46% | -0.39% | $1.48 | 81% | $6,349.52 | EURUSD=X -9%, GBPUSD=X -9%, USDJPY=X +9%, AUDUSD=X -9%, USDCAD=X +9%, USDCHF=X +9%, NZDUSD=X -9%, EURJPY=X -9%, GBPJPY=X -9% | 0 |
| 6 | 3 动量多空 Momentum L/S | $5,019.78 | $+19.78 | +0.40% | -0.42% | $4.74 | 95% | $4,988.89 | USDJPY=X +16%, USDCAD=X +16%, USDCHF=X +16%, EURGBP=X -16%, EURJPY=X -16%, GBPJPY=X -16% | 0 |
| 7 | 11 做空动量多空 外汇 Short Momentum L/S | $5,014.91 | $+14.91 | +0.30% | -0.42% | $2.70 | 90% | $4,990.38 | USDJPY=X +15%, USDCAD=X +15%, USDCHF=X +15%, EURGBP=X -15%, EURJPY=X -15%, GBPJPY=X -15% | 0 |
| 8 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $2,004.35 | $+4.35 | +0.22% | -0.09% | $0.64 | 0% | $2,005.30 | S0.40xcall1, L0.40xcall1 | 0 |
| 9 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,002.95 | $+2.95 | +0.15% | -0.07% | $1.22 | 0% | $2,007.90 | S0.40xput1, L0.40xput1, S0.40xcall1, L0.40xcall1 | 0 |
| 10 | 8 波动率突破 Vol Breakout | $5,005.71 | $+5.71 | +0.11% | -0.25% | $6.61 | 63% | $6,337.83 | EURUSD=X -9%, GBPUSD=X -9%, USDJPY=X +9%, USDCAD=X +9%, NZDUSD=X -9%, EURGBP=X -9%, EURJPY=X -9% | 1 |
| 11 | 2 唐奇安突破 Donchian | $5,002.14 | $+2.14 | +0.04% | -0.09% | $3.99 | 38% | $6,891.49 | EURUSD=X -10%, GBPUSD=X -10%, EURGBP=X -10%, EURJPY=X -10% | 2 |
| 12 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 13 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 14 | 7 布林带回归 | $4,983.41 | $-16.59 | -0.33% | -0.42% | $5.61 | 68% | $3,302.98 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, USDCAD=X -8%, NZDUSD=X +8%, EURGBP=X +8%, EURJPY=X +8%, GBPJPY=X +8% | 1 |
| 15 | 10 网格回归 Grid-Lite | $4,981.70 | $-18.30 | -0.37% | -0.53% | $6.00 | 76% | $3,735.82 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, USDCAD=X -8%, USDCHF=X -8%, NZDUSD=X +8%, EURGBP=X +8%, EURJPY=X +8%, GBPJPY=X +8% | 1 |
| 16 | 6 RSI均值回归 | $4,975.17 | $-24.83 | -0.50% | -0.66% | $4.59 | 51% | $4,147.54 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, USDCHF=X -8%, EURJPY=X +8%, GBPJPY=X +8% | 3 |
| 17 | 5 MACD趋势 | $4,967.77 | $-32.23 | -0.64% | -0.65% | $6.60 | 45% | $5,421.47 | AUDUSD=X +9%, USDCHF=X -9%, NZDUSD=X +9%, EURGBP=X -9%, EURJPY=X -9% | 4 |
| 18 | 18 期权买跨式 Long Straddle $2,000 | $1,985.07 | $-14.93 | -0.75% | -0.85% | $2.72 | 0% | $1,887.16 | L0.40xcall1, L0.40xput1 | 0 |

Prices: EURUSD=X 1.0540, GBPUSD=X 1.2677, USDJPY=X 162.7500, AUDUSD=X 0.6478, USDCAD=X 1.4464, USDCHF=X 0.8740, NZDUSD=X 0.5319, EURGBP=X 0.8315, EURJPY=X 171.5450, GBPJPY=X 206.2970

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
