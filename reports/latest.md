# FX Quant 外汇十策略模拟盘

- Updated (UTC): 2026-12-24T01:45:25+00:00 | Runs: 10 | Inception: 2026-12-21T18:36:44.793773+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **10 网格回归 Grid-Lite $5,001.14**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 10 网格回归 Grid-Lite | $5,001.14 | $+1.14 | +0.02% | -0.18% | $2.17 | 60% | $4,577.24 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, USDCHF=X -8%, EURGBP=X -8%, EURJPY=X +8%, GBPJPY=X +8% | 1 |
| 2 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 3 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 4 | 6 RSI均值回归 | $4,999.46 | $-0.54 | -0.01% | -0.20% | $2.04 | 68% | $4,150.43 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, AUDUSD=X +8%, USDCAD=X -8%, USDCHF=X -8%, EURJPY=X +8%, GBPJPY=X +8% | 1 |
| 5 | 8 波动率突破 Vol Breakout | $4,999.14 | $-0.86 | -0.02% | -0.05% | $2.97 | 36% | $4,997.81 | AUDUSD=X +9%, USDCAD=X -9%, USDCHF=X -9%, NZDUSD=X +9% | 6 |
| 6 | 7 布林带回归 | $4,998.44 | $-1.56 | -0.03% | -0.10% | $1.78 | 34% | $3,300.27 | EURUSD=X +8%, GBPUSD=X +8%, EURJPY=X +8%, GBPJPY=X +8% | 2 |
| 7 | 5 MACD趋势 | $4,997.99 | $-2.01 | -0.04% | -0.05% | $2.70 | 72% | $5,894.28 | GBPUSD=X -9%, AUDUSD=X +9%, USDCAD=X -9%, USDCHF=X -9%, NZDUSD=X +9%, EURGBP=X +9%, EURJPY=X -9%, GBPJPY=X -9% | 3 |
| 8 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $1,999.16 | $-0.84 | -0.04% | -0.04% | $0.64 | 0% | $2,005.30 | S0.40xcall1, L0.40xcall1 | 0 |
| 9 | 1 均线趋势 MA Trend | $4,997.35 | $-2.65 | -0.05% | -0.17% | $1.43 | 95% | $6,898.54 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 10 | 9 双周期趋势 Dual Timeframe | $4,997.35 | $-2.65 | -0.05% | -0.17% | $1.43 | 95% | $6,898.54 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 11 | 17 期权铁鹰卖方 Iron Condor $2,000 | $1,998.88 | $-1.12 | -0.06% | -0.06% | $1.22 | 0% | $2,007.90 | S0.40xput1, L0.40xput1, S0.40xcall1, L0.40xcall1 | 0 |
| 12 | 4 EMA交叉 | $4,997.15 | $-2.85 | -0.06% | -0.18% | $1.28 | 86% | $6,423.69 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 13 | 2 唐奇安突破 Donchian | $4,996.99 | $-3.01 | -0.06% | -0.06% | $1.28 | 10% | $5,471.86 | GBPJPY=X -10% | 1 |
| 14 | 3 动量多空 Momentum L/S | $4,994.38 | $-5.62 | -0.11% | -0.21% | $3.32 | 95% | $4,992.31 | USDJPY=X +16%, USDCAD=X +16%, USDCHF=X +16%, NZDUSD=X -16%, EURJPY=X -16%, GBPJPY=X -16% | 0 |
| 15 | 18 期权买跨式 Long Straddle $2,000 | $1,996.94 | $-3.06 | -0.15% | -0.15% | $2.72 | 0% | $1,887.16 | L0.40xcall1, L0.40xput1 | 0 |
| 16 | 12 做空趋势多空 外汇 Short Trend L/S | $4,991.64 | $-8.36 | -0.17% | -0.17% | $1.35 | 90% | $6,798.61 | EURUSD=X -9%, GBPUSD=X -9%, USDJPY=X +9%, AUDUSD=X -9%, USDCAD=X +9%, USDCHF=X +9%, NZDUSD=X -9%, EURGBP=X -9%, EURJPY=X -9%, GBPJPY=X -9% | 0 |
| 17 | 14 期权买Put做空方向 Options Long Put $2,000 | $1,996.63 | $-3.37 | -0.17% | -0.17% | $1.23 | 0% | $1,950.28 | L0.40xput1 | 0 |
| 18 | 11 做空动量多空 外汇 Short Momentum L/S | $4,990.87 | $-9.13 | -0.18% | -0.18% | $1.35 | 90% | $4,998.62 | USDJPY=X +15%, USDCAD=X +15%, USDCHF=X +15%, NZDUSD=X -15%, EURJPY=X -15%, GBPJPY=X -15% | 0 |

Prices: EURUSD=X 1.0683, GBPUSD=X 1.2763, USDJPY=X 161.7910, AUDUSD=X 0.6510, USDCAD=X 1.4357, USDCHF=X 0.8645, NZDUSD=X 0.5381, EURGBP=X 0.8367, EURJPY=X 172.7720, GBPJPY=X 206.4570

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
