# FX Quant 外汇十策略模拟盘

- Updated (UTC): 2026-12-29T02:35:00+00:00 | Runs: 30 | Inception: 2026-12-21T18:36:44.793773+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **10 网格回归 Grid-Lite $5,006.84**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 10 网格回归 Grid-Lite | $5,006.84 | $+6.84 | +0.14% | -0.18% | $4.34 | 34% | $5,010.81 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, USDCHF=X -8% | 0 |
| 2 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,001.98 | $+1.98 | +0.10% | -0.07% | $1.22 | 0% | $2,007.90 | S0.40xput1, L0.40xput1, S0.40xcall1, L0.40xcall1 | 0 |
| 3 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $2,001.33 | $+1.33 | +0.07% | -0.09% | $0.64 | 0% | $2,005.30 | S0.40xcall1, L0.40xcall1 | 0 |
| 4 | 6 RSI均值回归 | $5,002.48 | $+2.48 | +0.05% | -0.20% | $3.70 | 42% | $5,431.21 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, USDCAD=X -8%, USDCHF=X -8% | 1 |
| 5 | 7 布林带回归 | $5,000.62 | $+0.62 | +0.01% | -0.10% | $3.70 | 26% | $4,578.27 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8% | 0 |
| 6 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 7 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 8 | 8 波动率突破 Vol Breakout | $4,998.47 | $-1.53 | -0.03% | -0.17% | $4.99 | 45% | $3,644.60 | USDJPY=X +9%, AUDUSD=X +9%, USDCAD=X -9%, EURJPY=X +9%, GBPJPY=X +9% | 3 |
| 9 | 2 唐奇安突破 Donchian | $4,995.90 | $-4.10 | -0.08% | -0.09% | $2.42 | 10% | $4,521.39 | USDJPY=X +10% | 0 |
| 10 | 1 均线趋势 MA Trend | $4,993.38 | $-6.62 | -0.13% | -0.38% | $1.43 | 95% | $6,898.08 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 11 | 9 双周期趋势 Dual Timeframe | $4,993.38 | $-6.62 | -0.13% | -0.38% | $1.43 | 95% | $6,898.08 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 12 | 4 EMA交叉 | $4,992.23 | $-7.77 | -0.16% | -0.40% | $1.28 | 86% | $6,423.29 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 13 | 5 MACD趋势 | $4,989.54 | $-10.46 | -0.21% | -0.22% | $4.59 | 54% | $4,087.83 | EURUSD=X +9%, AUDUSD=X +9%, USDCAD=X -9%, USDCHF=X -9%, NZDUSD=X +9%, EURJPY=X +9% | 5 |
| 14 | 12 做空趋势多空 外汇 Short Trend L/S | $4,987.87 | $-12.13 | -0.24% | -0.39% | $1.35 | 90% | $6,798.18 | EURUSD=X -9%, GBPUSD=X -9%, USDJPY=X +9%, AUDUSD=X -9%, USDCAD=X +9%, USDCHF=X +9%, NZDUSD=X -9%, EURGBP=X -9%, EURJPY=X -9%, GBPJPY=X -9% | 0 |
| 15 | 3 动量多空 Momentum L/S | $4,985.93 | $-14.07 | -0.28% | -0.42% | $4.74 | 95% | $4,989.08 | USDJPY=X +16%, USDCAD=X +16%, USDCHF=X +16%, EURGBP=X -16%, EURJPY=X -16%, GBPJPY=X -16% | 0 |
| 16 | 14 期权买Put做空方向 Options Long Put $2,000 | $1,993.84 | $-6.16 | -0.31% | -0.50% | $1.23 | 0% | $1,950.28 | L0.40xput1 | 0 |
| 17 | 11 做空动量多空 外汇 Short Momentum L/S | $4,982.83 | $-17.17 | -0.34% | -0.42% | $2.70 | 90% | $4,990.56 | USDJPY=X +15%, USDCAD=X +15%, USDCHF=X +15%, EURGBP=X -15%, EURJPY=X -15%, GBPJPY=X -15% | 0 |
| 18 | 18 期权买跨式 Long Straddle $2,000 | $1,986.91 | $-13.09 | -0.65% | -0.65% | $2.72 | 0% | $1,887.16 | L0.40xcall1, L0.40xput1 | 0 |

Prices: EURUSD=X 1.0677, GBPUSD=X 1.2785, USDJPY=X 162.7160, AUDUSD=X 0.6517, USDCAD=X 1.4355, USDCHF=X 0.8650, NZDUSD=X 0.5384, EURGBP=X 0.8349, EURJPY=X 173.7020, GBPJPY=X 208.0110

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
