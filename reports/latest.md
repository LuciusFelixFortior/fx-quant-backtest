# FX Quant 外汇十策略模拟盘

- Updated (UTC): 2026-12-30T11:42:42+00:00 | Runs: 35 | Inception: 2026-12-21T18:36:44.793773+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **1 均线趋势 MA Trend $5,015.51**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 均线趋势 MA Trend | $5,015.51 | $+15.51 | +0.31% | -0.38% | $1.43 | 95% | $6,897.95 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 2 | 9 双周期趋势 Dual Timeframe | $5,015.51 | $+15.51 | +0.31% | -0.38% | $1.43 | 95% | $6,897.95 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 3 | 4 EMA交叉 | $5,014.26 | $+14.26 | +0.29% | -0.40% | $1.28 | 86% | $6,423.18 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 4 | 14 期权买Put做空方向 Options Long Put $2,000 | $2,005.36 | $+5.36 | +0.27% | -0.50% | $1.23 | 0% | $1,950.28 | L0.40xput1 | 0 |
| 5 | 12 做空趋势多空 外汇 Short Trend L/S | $5,008.86 | $+8.86 | +0.18% | -0.39% | $1.35 | 90% | $6,798.06 | EURUSD=X -9%, GBPUSD=X -9%, USDJPY=X +9%, AUDUSD=X -9%, USDCAD=X +9%, USDCHF=X +9%, NZDUSD=X -9%, EURGBP=X -9%, EURJPY=X -9%, GBPJPY=X -9% | 0 |
| 6 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $2,003.20 | $+3.20 | +0.16% | -0.09% | $0.64 | 0% | $2,005.30 | S0.40xcall1, L0.40xcall1 | 0 |
| 7 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,002.99 | $+2.99 | +0.15% | -0.07% | $1.22 | 0% | $2,007.90 | S0.40xput1, L0.40xput1, S0.40xcall1, L0.40xcall1 | 0 |
| 8 | 3 动量多空 Momentum L/S | $5,004.55 | $+4.55 | +0.09% | -0.42% | $4.74 | 95% | $4,988.99 | USDJPY=X +16%, USDCAD=X +16%, USDCHF=X +16%, EURGBP=X -16%, EURJPY=X -16%, GBPJPY=X -16% | 0 |
| 9 | 11 做空动量多空 外汇 Short Momentum L/S | $5,000.49 | $+0.49 | +0.01% | -0.42% | $2.70 | 90% | $4,990.48 | USDJPY=X +15%, USDCAD=X +15%, USDCHF=X +15%, EURGBP=X -15%, EURJPY=X -15%, GBPJPY=X -15% | 0 |
| 10 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 11 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 12 | 2 唐奇安突破 Donchian | $4,998.02 | $-1.98 | -0.04% | -0.09% | $2.99 | 28% | $6,418.73 | EURUSD=X -10%, GBPUSD=X -10%, EURJPY=X -10% | 2 |
| 13 | 10 网格回归 Grid-Lite | $4,996.20 | $-3.80 | -0.08% | -0.24% | $5.61 | 85% | $3,310.65 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, AUDUSD=X +8%, USDCAD=X -8%, USDCHF=X -8%, NZDUSD=X +8%, EURGBP=X +8%, EURJPY=X +8%, GBPJPY=X +8% | 2 |
| 14 | 7 布林带回归 | $4,995.78 | $-4.22 | -0.08% | -0.17% | $4.34 | 51% | $4,153.20 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, USDCAD=X -8%, EURJPY=X +8%, GBPJPY=X +8% | 2 |
| 15 | 8 波动率突破 Vol Breakout | $4,992.38 | $-7.62 | -0.15% | -0.25% | $6.21 | 54% | $5,887.02 | EURUSD=X -9%, GBPUSD=X -9%, USDJPY=X +9%, USDCAD=X +9%, EURGBP=X -9%, EURJPY=X -9% | 1 |
| 16 | 6 RSI均值回归 | $4,989.05 | $-10.95 | -0.22% | -0.39% | $4.08 | 68% | $4,156.79 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, AUDUSD=X +8%, USDCAD=X -8%, USDCHF=X -8%, EURJPY=X +8%, GBPJPY=X +8% | 0 |
| 17 | 5 MACD趋势 | $4,974.55 | $-25.45 | -0.51% | -0.52% | $5.39 | 36% | $4,980.15 | AUDUSD=X +9%, USDCAD=X -9%, USDCHF=X -9%, NZDUSD=X +9% | 1 |
| 18 | 18 期权买跨式 Long Straddle $2,000 | $1,983.87 | $-16.13 | -0.81% | -0.81% | $2.72 | 0% | $1,887.16 | L0.40xcall1, L0.40xput1 | 0 |

Prices: EURUSD=X 1.0609, GBPUSD=X 1.2709, USDJPY=X 162.4480, AUDUSD=X 0.6480, USDCAD=X 1.4438, USDCHF=X 0.8680, NZDUSD=X 0.5356, EURGBP=X 0.8347, EURJPY=X 172.3020, GBPJPY=X 206.4150

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
