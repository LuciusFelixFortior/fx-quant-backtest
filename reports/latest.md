# FX Quant 外汇十策略模拟盘

- Updated (UTC): 2026-12-31T14:56:44+00:00 | Runs: 39 | Inception: 2026-12-21T18:36:44.793773+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **14 期权买Put做空方向 Options Long Put $2,000 $2,011.63**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 14 期权买Put做空方向 Options Long Put $2,000 | $2,011.63 | $+11.63 | +0.58% | -0.50% | $1.23 | 0% | $1,950.28 | L0.40xput1 | 0 |
| 2 | 9 双周期趋势 Dual Timeframe | $5,021.37 | $+21.37 | +0.43% | -0.38% | $1.43 | 95% | $6,897.85 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 3 | 1 均线趋势 MA Trend | $5,020.16 | $+20.16 | +0.40% | -0.38% | $1.57 | 86% | $6,424.36 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 4 | 4 EMA交叉 | $5,018.89 | $+18.89 | +0.38% | -0.40% | $1.28 | 86% | $6,423.10 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 5 | 12 做空趋势多空 外汇 Short Trend L/S | $5,013.27 | $+13.27 | +0.27% | -0.39% | $1.48 | 81% | $6,349.55 | EURUSD=X -9%, GBPUSD=X -9%, USDJPY=X +9%, AUDUSD=X -9%, USDCAD=X +9%, USDCHF=X +9%, NZDUSD=X -9%, EURJPY=X -9%, GBPJPY=X -9% | 0 |
| 6 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $2,003.92 | $+3.92 | +0.20% | -0.09% | $0.64 | 0% | $2,005.30 | S0.40xcall1, L0.40xcall1 | 0 |
| 7 | 3 动量多空 Momentum L/S | $5,009.79 | $+9.79 | +0.20% | -0.42% | $4.74 | 95% | $4,988.92 | USDJPY=X +16%, USDCAD=X +16%, USDCHF=X +16%, EURGBP=X -16%, EURJPY=X -16%, GBPJPY=X -16% | 0 |
| 8 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,003.28 | $+3.28 | +0.16% | -0.07% | $1.22 | 0% | $2,007.90 | S0.40xput1, L0.40xput1, S0.40xcall1, L0.40xcall1 | 0 |
| 9 | 11 做空动量多空 外汇 Short Momentum L/S | $5,005.44 | $+5.44 | +0.11% | -0.42% | $2.70 | 90% | $4,990.41 | USDJPY=X +15%, USDCAD=X +15%, USDCHF=X +15%, EURGBP=X -15%, EURJPY=X -15%, GBPJPY=X -15% | 0 |
| 10 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 11 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 12 | 2 唐奇安突破 Donchian | $4,998.85 | $-1.15 | -0.02% | -0.09% | $3.42 | 38% | $5,942.19 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, EURJPY=X -10% | 2 |
| 13 | 8 波动率突破 Vol Breakout | $4,997.32 | $-2.68 | -0.05% | -0.25% | $6.48 | 72% | $5,886.60 | EURUSD=X -9%, GBPUSD=X -9%, USDJPY=X +9%, USDCAD=X +9%, USDCHF=X +9%, NZDUSD=X -9%, EURGBP=X -9%, EURJPY=X -9% | 0 |
| 14 | 7 布林带回归 | $4,992.04 | $-7.96 | -0.16% | -0.24% | $5.36 | 68% | $4,153.13 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, USDCAD=X -8%, USDCHF=X -8%, NZDUSD=X +8%, EURGBP=X +8%, EURJPY=X +8% | 3 |
| 15 | 10 网格回归 Grid-Lite | $4,990.95 | $-9.05 | -0.18% | -0.34% | $5.74 | 76% | $3,736.09 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, USDCAD=X -8%, USDCHF=X -8%, NZDUSD=X +8%, EURGBP=X +8%, EURJPY=X +8%, GBPJPY=X +8% | 0 |
| 16 | 6 RSI均值回归 | $4,984.82 | $-15.18 | -0.30% | -0.47% | $4.21 | 76% | $3,732.66 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, AUDUSD=X +8%, USDCAD=X -8%, USDCHF=X -8%, NZDUSD=X +8%, EURJPY=X +8%, GBPJPY=X +8% | 0 |
| 17 | 5 MACD趋势 | $4,972.18 | $-27.82 | -0.56% | -0.57% | $5.80 | 63% | $5,427.25 | EURUSD=X -9%, USDJPY=X +9%, AUDUSD=X +9%, USDCAD=X -9%, USDCHF=X -9%, NZDUSD=X +9%, EURGBP=X -9% | 3 |
| 18 | 18 期权买跨式 Long Straddle $2,000 | $1,983.16 | $-16.84 | -0.84% | -0.85% | $2.72 | 0% | $1,887.16 | L0.40xcall1, L0.40xput1 | 0 |

Prices: EURUSD=X 1.0575, GBPUSD=X 1.2698, USDJPY=X 162.7780, AUDUSD=X 0.6490, USDCAD=X 1.4434, USDCHF=X 0.8704, NZDUSD=X 0.5338, EURGBP=X 0.8325, EURJPY=X 172.1100, GBPJPY=X 206.7380

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
