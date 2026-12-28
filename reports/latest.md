# FX Quant 外汇十策略模拟盘

- Updated (UTC): 2026-12-28T08:20:53+00:00 | Runs: 28 | Inception: 2026-12-21T18:36:44.793773+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **17 期权铁鹰卖方 Iron Condor $2,000 $2,001.44**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,001.44 | $+1.44 | +0.07% | -0.07% | $1.22 | 0% | $2,007.90 | S0.40xput1, L0.40xput1, S0.40xcall1, L0.40xcall1 | 0 |
| 2 | 10 网格回归 Grid-Lite | $5,003.37 | $+3.37 | +0.07% | -0.18% | $3.96 | 60% | $4,583.15 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, AUDUSD=X +8%, USDCHF=X -8%, NZDUSD=X +8%, EURGBP=X -8% | 5 |
| 3 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $2,000.82 | $+0.82 | +0.04% | -0.09% | $0.64 | 0% | $2,005.30 | S0.40xcall1, L0.40xcall1 | 0 |
| 4 | 7 布林带回归 | $5,000.11 | $+0.11 | +0.00% | -0.10% | $3.70 | 26% | $4,578.27 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8% | 0 |
| 5 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 6 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 7 | 6 RSI均值回归 | $4,999.51 | $-0.49 | -0.01% | -0.20% | $3.44 | 60% | $5,430.71 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, AUDUSD=X +8%, USDCAD=X -8%, USDCHF=X -8%, EURGBP=X -8% | 1 |
| 8 | 1 均线趋势 MA Trend | $4,996.83 | $-3.17 | -0.06% | -0.38% | $1.43 | 95% | $6,898.15 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 9 | 9 双周期趋势 Dual Timeframe | $4,996.83 | $-3.17 | -0.06% | -0.38% | $1.43 | 95% | $6,898.15 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 10 | 4 EMA交叉 | $4,996.80 | $-3.20 | -0.06% | -0.40% | $1.28 | 86% | $6,423.35 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 11 | 2 唐奇安突破 Donchian | $4,996.02 | $-3.98 | -0.08% | -0.09% | $2.42 | 10% | $4,521.39 | USDJPY=X +10% | 1 |
| 12 | 8 波动率突破 Vol Breakout | $4,995.39 | $-4.61 | -0.09% | -0.17% | $4.45 | 45% | $4,544.02 | USDJPY=X +9%, AUDUSD=X +9%, USDCAD=X -9%, EURGBP=X -9%, GBPJPY=X +9% | 3 |
| 13 | 12 做空趋势多空 外汇 Short Trend L/S | $4,991.14 | $-8.86 | -0.18% | -0.39% | $1.35 | 90% | $6,798.24 | EURUSD=X -9%, GBPUSD=X -9%, USDJPY=X +9%, AUDUSD=X -9%, USDCAD=X +9%, USDCHF=X +9%, NZDUSD=X -9%, EURGBP=X -9%, EURJPY=X -9%, GBPJPY=X -9% | 0 |
| 14 | 5 MACD趋势 | $4,989.23 | $-10.77 | -0.22% | -0.22% | $3.91 | 63% | $5,440.84 | GBPUSD=X -9%, AUDUSD=X +9%, USDCAD=X -9%, USDCHF=X -9%, NZDUSD=X +9%, EURGBP=X +9%, GBPJPY=X -9% | 0 |
| 15 | 3 动量多空 Momentum L/S | $4,988.77 | $-11.23 | -0.22% | -0.42% | $4.27 | 95% | $4,987.58 | USDJPY=X +16%, USDCAD=X +16%, USDCHF=X +16%, NZDUSD=X -16%, EURJPY=X -16%, GBPJPY=X -16% | 0 |
| 16 | 11 做空动量多空 外汇 Short Momentum L/S | $4,985.52 | $-14.48 | -0.29% | -0.42% | $2.25 | 90% | $4,989.17 | USDJPY=X +15%, USDCAD=X +15%, USDCHF=X +15%, NZDUSD=X -15%, EURJPY=X -15%, GBPJPY=X -15% | 0 |
| 17 | 14 期权买Put做空方向 Options Long Put $2,000 | $1,993.10 | $-6.90 | -0.35% | -0.50% | $1.23 | 0% | $1,950.28 | L0.40xput1 | 0 |
| 18 | 18 期权买跨式 Long Straddle $2,000 | $1,988.76 | $-11.24 | -0.56% | -0.56% | $2.72 | 0% | $1,887.16 | L0.40xcall1, L0.40xput1 | 0 |

Prices: EURUSD=X 1.0685, GBPUSD=X 1.2763, USDJPY=X 162.7560, AUDUSD=X 0.6489, USDCAD=X 1.4360, USDCHF=X 0.8651, NZDUSD=X 0.5368, EURGBP=X 0.8369, EURJPY=X 173.8520, GBPJPY=X 207.7230

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
