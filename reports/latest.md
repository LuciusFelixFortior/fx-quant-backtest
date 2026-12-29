# FX Quant 外汇十策略模拟盘

- Updated (UTC): 2026-12-29T18:06:20+00:00 | Runs: 32 | Inception: 2026-12-21T18:36:44.793773+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **1 均线趋势 MA Trend $5,007.44**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 均线趋势 MA Trend | $5,007.44 | $+7.44 | +0.15% | -0.38% | $1.43 | 95% | $6,898.02 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 2 | 9 双周期趋势 Dual Timeframe | $5,007.44 | $+7.44 | +0.15% | -0.38% | $1.43 | 95% | $6,898.02 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 3 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,002.64 | $+2.64 | +0.13% | -0.07% | $1.22 | 0% | $2,007.90 | S0.40xput1, L0.40xput1, S0.40xcall1, L0.40xcall1 | 0 |
| 4 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $2,002.53 | $+2.53 | +0.13% | -0.09% | $0.64 | 0% | $2,005.30 | S0.40xcall1, L0.40xcall1 | 0 |
| 5 | 4 EMA交叉 | $5,006.24 | $+6.24 | +0.12% | -0.40% | $1.28 | 86% | $6,423.24 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 6 | 14 期权买Put做空方向 Options Long Put $2,000 | $2,000.86 | $+0.86 | +0.04% | -0.50% | $1.23 | 0% | $1,950.28 | L0.40xput1 | 0 |
| 7 | 10 网格回归 Grid-Lite | $5,001.28 | $+1.28 | +0.03% | -0.18% | $5.10 | 68% | $4,160.01 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, USDCAD=X -8%, USDCHF=X -8%, NZDUSD=X +8%, EURJPY=X +8%, GBPJPY=X +8% | 5 |
| 8 | 12 做空趋势多空 外汇 Short Trend L/S | $5,001.21 | $+1.21 | +0.02% | -0.39% | $1.35 | 90% | $6,798.12 | EURUSD=X -9%, GBPUSD=X -9%, USDJPY=X +9%, AUDUSD=X -9%, USDCAD=X +9%, USDCHF=X +9%, NZDUSD=X -9%, EURGBP=X -9%, EURJPY=X -9%, GBPJPY=X -9% | 0 |
| 9 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 10 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 11 | 7 布林带回归 | $4,998.66 | $-1.34 | -0.03% | -0.11% | $4.08 | 34% | $4,153.46 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, EURJPY=X +8% | 2 |
| 12 | 3 动量多空 Momentum L/S | $4,998.44 | $-1.56 | -0.03% | -0.42% | $4.74 | 95% | $4,989.04 | USDJPY=X +16%, USDCAD=X +16%, USDCHF=X +16%, EURGBP=X -16%, EURJPY=X -16%, GBPJPY=X -16% | 0 |
| 13 | 2 唐奇安突破 Donchian | $4,997.13 | $-2.87 | -0.06% | -0.09% | $2.71 | 28% | $5,470.46 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10% | 1 |
| 14 | 6 RSI均值回归 | $4,995.66 | $-4.34 | -0.09% | -0.26% | $4.08 | 68% | $4,156.82 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, AUDUSD=X +8%, USDCAD=X -8%, USDCHF=X -8%, EURJPY=X +8%, GBPJPY=X +8% | 3 |
| 15 | 11 做空动量多空 外汇 Short Momentum L/S | $4,994.69 | $-5.31 | -0.11% | -0.42% | $2.70 | 90% | $4,990.52 | USDJPY=X +15%, USDCAD=X +15%, USDCHF=X +15%, EURGBP=X -15%, EURJPY=X -15%, GBPJPY=X -15% | 0 |
| 16 | 8 波动率突破 Vol Breakout | $4,991.54 | $-8.46 | -0.17% | -0.25% | $5.67 | 18% | $4,988.98 | GBPUSD=X -9%, USDJPY=X +9% | 5 |
| 17 | 5 MACD趋势 | $4,979.66 | $-20.34 | -0.41% | -0.42% | $4.99 | 45% | $5,430.10 | GBPUSD=X -9%, AUDUSD=X +9%, USDCAD=X -9%, USDCHF=X -9%, NZDUSD=X +9% | 3 |
| 18 | 18 期权买跨式 Long Straddle $2,000 | $1,984.93 | $-15.07 | -0.75% | -0.75% | $2.72 | 0% | $1,887.16 | L0.40xcall1, L0.40xput1 | 0 |

Prices: EURUSD=X 1.0635, GBPUSD=X 1.2731, USDJPY=X 162.7160, AUDUSD=X 0.6504, USDCAD=X 1.4400, USDCHF=X 0.8683, NZDUSD=X 0.5364, EURGBP=X 0.8348, EURJPY=X 172.9360, GBPJPY=X 207.1090

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
