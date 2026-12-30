# FX Quant 外汇十策略模拟盘

- Updated (UTC): 2026-12-30T03:48:36+00:00 | Runs: 34 | Inception: 2026-12-21T18:36:44.793773+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **1 均线趋势 MA Trend $5,008.56**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 均线趋势 MA Trend | $5,008.56 | $+8.56 | +0.17% | -0.38% | $1.43 | 95% | $6,897.98 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 2 | 9 双周期趋势 Dual Timeframe | $5,008.56 | $+8.56 | +0.17% | -0.38% | $1.43 | 95% | $6,897.98 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 3 | 4 EMA交叉 | $5,007.32 | $+7.32 | +0.15% | -0.40% | $1.28 | 86% | $6,423.21 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 4 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,002.86 | $+2.86 | +0.14% | -0.07% | $1.22 | 0% | $2,007.90 | S0.40xput1, L0.40xput1, S0.40xcall1, L0.40xcall1 | 0 |
| 5 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $2,002.84 | $+2.84 | +0.14% | -0.09% | $0.64 | 0% | $2,005.30 | S0.40xcall1, L0.40xcall1 | 0 |
| 6 | 14 期权买Put做空方向 Options Long Put $2,000 | $2,002.46 | $+2.46 | +0.12% | -0.50% | $1.23 | 0% | $1,950.28 | L0.40xput1 | 0 |
| 7 | 12 做空趋势多空 外汇 Short Trend L/S | $5,002.27 | $+2.27 | +0.05% | -0.39% | $1.35 | 90% | $6,798.09 | EURUSD=X -9%, GBPUSD=X -9%, USDJPY=X +9%, AUDUSD=X -9%, USDCAD=X +9%, USDCHF=X +9%, NZDUSD=X -9%, EURGBP=X -9%, EURJPY=X -9%, GBPJPY=X -9% | 0 |
| 8 | 10 网格回归 Grid-Lite | $5,000.42 | $+0.42 | +0.01% | -0.18% | $5.36 | 68% | $4,160.31 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, USDCAD=X -8%, USDCHF=X -8%, EURGBP=X +8%, EURJPY=X +8%, GBPJPY=X +8% | 1 |
| 9 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 10 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 11 | 3 动量多空 Momentum L/S | $4,999.39 | $-0.61 | -0.01% | -0.42% | $4.74 | 95% | $4,989.01 | USDJPY=X +16%, USDCAD=X +16%, USDCHF=X +16%, EURGBP=X -16%, EURJPY=X -16%, GBPJPY=X -16% | 0 |
| 12 | 2 唐奇安突破 Donchian | $4,997.93 | $-2.07 | -0.04% | -0.09% | $2.71 | 28% | $5,470.45 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10% | 0 |
| 13 | 7 布林带回归 | $4,997.82 | $-2.18 | -0.04% | -0.13% | $4.08 | 34% | $4,153.46 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, EURJPY=X +8% | 0 |
| 14 | 11 做空动量多空 外汇 Short Momentum L/S | $4,995.59 | $-4.41 | -0.09% | -0.42% | $2.70 | 90% | $4,990.50 | USDJPY=X +15%, USDCAD=X +15%, USDCHF=X +15%, EURGBP=X -15%, EURJPY=X -15%, GBPJPY=X -15% | 0 |
| 15 | 6 RSI均值回归 | $4,994.18 | $-5.82 | -0.12% | -0.28% | $4.08 | 68% | $4,156.80 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, AUDUSD=X +8%, USDCAD=X -8%, USDCHF=X -8%, EURJPY=X +8%, GBPJPY=X +8% | 0 |
| 16 | 8 波动率突破 Vol Breakout | $4,991.48 | $-8.52 | -0.17% | -0.25% | $6.07 | 45% | $5,437.85 | EURUSD=X -9%, GBPUSD=X -9%, USDJPY=X +9%, USDCAD=X +9%, EURGBP=X -9% | 3 |
| 17 | 5 MACD趋势 | $4,979.44 | $-20.56 | -0.41% | -0.43% | $5.26 | 45% | $4,533.65 | AUDUSD=X +9%, USDCAD=X -9%, USDCHF=X -9%, NZDUSD=X +9%, EURJPY=X +9% | 2 |
| 18 | 18 期权买跨式 Long Straddle $2,000 | $1,984.20 | $-15.80 | -0.79% | -0.79% | $2.72 | 0% | $1,887.16 | L0.40xcall1, L0.40xput1 | 0 |

Prices: EURUSD=X 1.0625, GBPUSD=X 1.2725, USDJPY=X 162.7660, AUDUSD=X 0.6498, USDCAD=X 1.4416, USDCHF=X 0.8678, NZDUSD=X 0.5370, EURGBP=X 0.8347, EURJPY=X 172.8920, GBPJPY=X 207.1060

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
