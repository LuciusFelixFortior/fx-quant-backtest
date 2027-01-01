# FX Quant 外汇十策略模拟盘

- Updated (UTC): 2027-01-01T09:51:52+00:00 | Runs: 42 | Inception: 2026-12-21T18:36:44.793773+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **14 期权买Put做空方向 Options Long Put $2,000 $2,016.20**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 14 期权买Put做空方向 Options Long Put $2,000 | $2,016.20 | $+16.20 | +0.81% | -0.50% | $1.23 | 0% | $1,950.28 | L0.40xput1 | 0 |
| 2 | 9 双周期趋势 Dual Timeframe | $5,030.94 | $+30.94 | +0.62% | -0.38% | $1.43 | 95% | $6,897.78 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 3 | 1 均线趋势 MA Trend | $5,029.17 | $+29.17 | +0.58% | -0.38% | $1.57 | 86% | $6,424.30 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 4 | 4 EMA交叉 | $5,027.91 | $+27.91 | +0.56% | -0.40% | $1.28 | 86% | $6,423.03 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 5 | 12 做空趋势多空 外汇 Short Trend L/S | $5,021.82 | $+21.82 | +0.44% | -0.39% | $1.48 | 81% | $6,349.50 | EURUSD=X -9%, GBPUSD=X -9%, USDJPY=X +9%, AUDUSD=X -9%, USDCAD=X +9%, USDCHF=X +9%, NZDUSD=X -9%, EURJPY=X -9%, GBPJPY=X -9% | 0 |
| 6 | 3 动量多空 Momentum L/S | $5,017.92 | $+17.92 | +0.36% | -0.42% | $4.74 | 95% | $4,988.86 | USDJPY=X +16%, USDCAD=X +16%, USDCHF=X +16%, EURGBP=X -16%, EURJPY=X -16%, GBPJPY=X -16% | 0 |
| 7 | 11 做空动量多空 外汇 Short Momentum L/S | $5,013.15 | $+13.15 | +0.26% | -0.42% | $2.70 | 90% | $4,990.36 | USDJPY=X +15%, USDCAD=X +15%, USDCHF=X +15%, EURGBP=X -15%, EURJPY=X -15%, GBPJPY=X -15% | 0 |
| 8 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $2,004.30 | $+4.30 | +0.21% | -0.09% | $0.64 | 0% | $2,005.30 | S0.40xcall1, L0.40xcall1 | 0 |
| 9 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,003.33 | $+3.33 | +0.17% | -0.07% | $1.22 | 0% | $2,007.90 | S0.40xput1, L0.40xput1, S0.40xcall1, L0.40xcall1 | 0 |
| 10 | 8 波动率突破 Vol Breakout | $5,004.21 | $+4.21 | +0.08% | -0.25% | $6.75 | 72% | $5,887.28 | EURUSD=X -9%, GBPUSD=X -9%, USDJPY=X +9%, USDCAD=X +9%, USDCHF=X +9%, NZDUSD=X -9%, EURGBP=X -9%, EURJPY=X -9% | 1 |
| 11 | 2 唐奇安突破 Donchian | $5,001.16 | $+1.16 | +0.02% | -0.09% | $4.13 | 48% | $6,416.21 | EURUSD=X -10%, GBPUSD=X -10%, USDCHF=X +10%, EURGBP=X -10%, EURJPY=X -10% | 1 |
| 12 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 13 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 14 | 7 布林带回归 | $4,984.55 | $-15.45 | -0.31% | -0.42% | $5.74 | 76% | $3,726.55 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, USDCAD=X -8%, USDCHF=X -8%, NZDUSD=X +8%, EURGBP=X +8%, EURJPY=X +8%, GBPJPY=X +8% | 1 |
| 15 | 10 网格回归 Grid-Lite | $4,982.82 | $-17.18 | -0.34% | -0.53% | $6.00 | 76% | $3,735.81 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, USDCAD=X -8%, USDCHF=X -8%, NZDUSD=X +8%, EURGBP=X +8%, EURJPY=X +8%, GBPJPY=X +8% | 0 |
| 16 | 6 RSI均值回归 | $4,976.29 | $-23.71 | -0.47% | -0.66% | $4.59 | 51% | $4,147.54 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, USDCHF=X -8%, EURJPY=X +8%, GBPJPY=X +8% | 0 |
| 17 | 5 MACD趋势 | $4,966.71 | $-33.29 | -0.67% | -0.67% | $6.87 | 63% | $6,315.25 | EURUSD=X -9%, GBPUSD=X -9%, AUDUSD=X +9%, USDCHF=X -9%, NZDUSD=X +9%, EURGBP=X -9%, EURJPY=X -9% | 2 |
| 18 | 18 期权买跨式 Long Straddle $2,000 | $1,983.34 | $-16.66 | -0.83% | -0.85% | $2.72 | 0% | $1,887.16 | L0.40xcall1, L0.40xput1 | 0 |

Prices: EURUSD=X 1.0552, GBPUSD=X 1.2667, USDJPY=X 162.5500, AUDUSD=X 0.6478, USDCAD=X 1.4464, USDCHF=X 0.8743, NZDUSD=X 0.5319, EURGBP=X 0.8315, EURJPY=X 171.7860, GBPJPY=X 206.3050

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
