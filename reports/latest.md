# FX Quant 外汇十策略模拟盘

- Updated (UTC): 2026-12-28T01:14:47+00:00 | Runs: 27 | Inception: 2026-12-21T18:36:44.793773+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **6 RSI均值回归 $5,005.38**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 6 RSI均值回归 | $5,005.38 | $+5.38 | +0.11% | -0.20% | $3.32 | 68% | $5,003.37 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, AUDUSD=X +8%, USDCAD=X -8%, USDCHF=X -8%, EURGBP=X -8%, GBPJPY=X +8% | 2 |
| 2 | 10 网格回归 Grid-Lite | $5,005.01 | $+5.01 | +0.10% | -0.18% | $3.32 | 51% | $4,154.38 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, EURGBP=X -8%, EURJPY=X +8%, GBPJPY=X +8% | 1 |
| 3 | 7 布林带回归 | $5,003.47 | $+3.47 | +0.07% | -0.10% | $3.70 | 26% | $4,578.28 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8% | 4 |
| 4 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,000.97 | $+0.97 | +0.05% | -0.07% | $1.22 | 0% | $2,007.90 | S0.40xput1, L0.40xput1, S0.40xcall1, L0.40xcall1 | 0 |
| 5 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $2,000.17 | $+0.17 | +0.01% | -0.09% | $0.64 | 0% | $2,005.30 | S0.40xcall1, L0.40xcall1 | 0 |
| 6 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 7 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 8 | 8 波动率突破 Vol Breakout | $4,999.06 | $-0.94 | -0.02% | -0.10% | $4.05 | 54% | $4,997.45 | USDJPY=X +9%, AUDUSD=X +9%, USDCAD=X -9%, USDCHF=X -9%, NZDUSD=X +9%, EURGBP=X -9% | 2 |
| 9 | 2 唐奇安突破 Donchian | $4,996.16 | $-3.84 | -0.08% | -0.09% | $2.28 | 0% | $4,996.16 | cash | 0 |
| 10 | 5 MACD趋势 | $4,994.87 | $-5.13 | -0.10% | -0.11% | $3.91 | 63% | $5,440.85 | GBPUSD=X -9%, AUDUSD=X +9%, USDCAD=X -9%, USDCHF=X -9%, NZDUSD=X +9%, EURGBP=X +9%, GBPJPY=X -9% | 1 |
| 11 | 1 均线趋势 MA Trend | $4,990.34 | $-9.66 | -0.19% | -0.38% | $1.43 | 95% | $6,898.17 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 12 | 9 双周期趋势 Dual Timeframe | $4,990.34 | $-9.66 | -0.19% | -0.38% | $1.43 | 95% | $6,898.17 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 13 | 4 EMA交叉 | $4,990.25 | $-9.75 | -0.19% | -0.40% | $1.28 | 86% | $6,423.37 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 14 | 12 做空趋势多空 外汇 Short Trend L/S | $4,985.00 | $-15.00 | -0.30% | -0.39% | $1.35 | 90% | $6,798.27 | EURUSD=X -9%, GBPUSD=X -9%, USDJPY=X +9%, AUDUSD=X -9%, USDCAD=X +9%, USDCHF=X +9%, NZDUSD=X -9%, EURGBP=X -9%, EURJPY=X -9%, GBPJPY=X -9% | 0 |
| 15 | 3 动量多空 Momentum L/S | $4,983.71 | $-16.29 | -0.33% | -0.42% | $4.27 | 95% | $4,987.60 | USDJPY=X +16%, USDCAD=X +16%, USDCHF=X +16%, NZDUSD=X -16%, EURJPY=X -16%, GBPJPY=X -16% | 0 |
| 16 | 11 做空动量多空 外汇 Short Momentum L/S | $4,980.74 | $-19.26 | -0.39% | -0.42% | $2.25 | 90% | $4,989.18 | USDJPY=X +15%, USDCAD=X +15%, USDCHF=X +15%, NZDUSD=X -15%, EURJPY=X -15%, GBPJPY=X -15% | 0 |
| 17 | 14 期权买Put做空方向 Options Long Put $2,000 | $1,990.57 | $-9.43 | -0.47% | -0.50% | $1.23 | 0% | $1,950.28 | L0.40xput1 | 0 |
| 18 | 18 期权买跨式 Long Straddle $2,000 | $1,990.20 | $-9.80 | -0.49% | -0.49% | $2.72 | 0% | $1,887.16 | L0.40xcall1, L0.40xput1 | 0 |

Prices: EURUSD=X 1.0702, GBPUSD=X 1.2786, USDJPY=X 162.0260, AUDUSD=X 0.6515, USDCAD=X 1.4347, USDCHF=X 0.8622, NZDUSD=X 0.5386, EURGBP=X 0.8368, EURJPY=X 173.3530, GBPJPY=X 207.1460

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
