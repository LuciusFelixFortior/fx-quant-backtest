# FX Quant 外汇十策略模拟盘

- Updated (UTC): 2026-12-30T18:45:08+00:00 | Runs: 36 | Inception: 2026-12-21T18:36:44.793773+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **1 均线趋势 MA Trend $5,017.27**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 均线趋势 MA Trend | $5,017.27 | $+17.27 | +0.35% | -0.38% | $1.43 | 95% | $6,897.93 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 2 | 9 双周期趋势 Dual Timeframe | $5,017.27 | $+17.27 | +0.35% | -0.38% | $1.43 | 95% | $6,897.93 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 3 | 4 EMA交叉 | $5,015.80 | $+15.80 | +0.32% | -0.40% | $1.28 | 86% | $6,423.16 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 4 | 14 期权买Put做空方向 Options Long Put $2,000 | $2,006.15 | $+6.15 | +0.31% | -0.50% | $1.23 | 0% | $1,950.28 | L0.40xput1 | 0 |
| 5 | 12 做空趋势多空 外汇 Short Trend L/S | $5,010.53 | $+10.53 | +0.21% | -0.39% | $1.35 | 90% | $6,798.03 | EURUSD=X -9%, GBPUSD=X -9%, USDJPY=X +9%, AUDUSD=X -9%, USDCAD=X +9%, USDCHF=X +9%, NZDUSD=X -9%, EURGBP=X -9%, EURJPY=X -9%, GBPJPY=X -9% | 0 |
| 6 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $2,003.35 | $+3.35 | +0.17% | -0.09% | $0.64 | 0% | $2,005.30 | S0.40xcall1, L0.40xcall1 | 0 |
| 7 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,003.12 | $+3.12 | +0.16% | -0.07% | $1.22 | 0% | $2,007.90 | S0.40xput1, L0.40xput1, S0.40xcall1, L0.40xcall1 | 0 |
| 8 | 3 动量多空 Momentum L/S | $5,006.12 | $+6.12 | +0.12% | -0.42% | $4.74 | 95% | $4,988.97 | USDJPY=X +16%, USDCAD=X +16%, USDCHF=X +16%, EURGBP=X -16%, EURJPY=X -16%, GBPJPY=X -16% | 0 |
| 9 | 11 做空动量多空 外汇 Short Momentum L/S | $5,001.97 | $+1.97 | +0.04% | -0.42% | $2.70 | 90% | $4,990.46 | USDJPY=X +15%, USDCAD=X +15%, USDCHF=X +15%, EURGBP=X -15%, EURJPY=X -15%, GBPJPY=X -15% | 0 |
| 10 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 11 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 12 | 2 唐奇安突破 Donchian | $4,998.77 | $-1.23 | -0.02% | -0.09% | $2.99 | 28% | $6,418.72 | EURUSD=X -10%, GBPUSD=X -10%, EURJPY=X -10% | 0 |
| 13 | 7 布林带回归 | $4,995.12 | $-4.88 | -0.10% | -0.18% | $4.46 | 60% | $4,577.66 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, USDCAD=X -8%, USDCHF=X -8%, EURJPY=X +8%, GBPJPY=X +8% | 1 |
| 14 | 10 网格回归 Grid-Lite | $4,994.59 | $-5.41 | -0.11% | -0.27% | $5.61 | 85% | $3,310.64 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, AUDUSD=X +8%, USDCAD=X -8%, USDCHF=X -8%, NZDUSD=X +8%, EURGBP=X +8%, EURJPY=X +8%, GBPJPY=X +8% | 0 |
| 15 | 8 波动率突破 Vol Breakout | $4,992.89 | $-7.11 | -0.14% | -0.25% | $6.21 | 54% | $5,887.01 | EURUSD=X -9%, GBPUSD=X -9%, USDJPY=X +9%, USDCAD=X +9%, EURGBP=X -9%, EURJPY=X -9% | 0 |
| 16 | 6 RSI均值回归 | $4,987.67 | $-12.33 | -0.25% | -0.41% | $4.21 | 76% | $3,732.69 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, AUDUSD=X +8%, USDCAD=X -8%, USDCHF=X -8%, NZDUSD=X +8%, EURJPY=X +8%, GBPJPY=X +8% | 1 |
| 17 | 5 MACD趋势 | $4,973.80 | $-26.20 | -0.52% | -0.53% | $5.39 | 36% | $4,980.15 | AUDUSD=X +9%, USDCAD=X -9%, USDCHF=X -9%, NZDUSD=X +9% | 0 |
| 18 | 18 期权买跨式 Long Straddle $2,000 | $1,983.43 | $-16.57 | -0.83% | -0.83% | $2.72 | 0% | $1,887.16 | L0.40xcall1, L0.40xput1 | 0 |

Prices: EURUSD=X 1.0604, GBPUSD=X 1.2707, USDJPY=X 162.3640, AUDUSD=X 0.6475, USDCAD=X 1.4432, USDCHF=X 0.8688, NZDUSD=X 0.5354, EURGBP=X 0.8343, EURJPY=X 172.1320, GBPJPY=X 206.3000

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
