# FX Quant 外汇十策略模拟盘

- Updated (UTC): 2026-12-24T07:56:41+00:00 | Runs: 11 | Inception: 2026-12-21T18:36:44.793773+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **10 网格回归 Grid-Lite $5,002.35**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 10 网格回归 Grid-Lite | $5,002.35 | $+2.35 | +0.05% | -0.18% | $2.17 | 60% | $4,577.24 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, USDCHF=X -8%, EURGBP=X -8%, EURJPY=X +8%, GBPJPY=X +8% | 0 |
| 2 | 6 RSI均值回归 | $5,001.09 | $+1.09 | +0.02% | -0.20% | $2.04 | 68% | $4,150.42 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, AUDUSD=X +8%, USDCAD=X -8%, USDCHF=X -8%, EURJPY=X +8%, GBPJPY=X +8% | 0 |
| 3 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 4 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 5 | 7 布林带回归 | $4,999.96 | $-0.04 | -0.00% | -0.10% | $1.91 | 42% | $3,725.15 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, EURJPY=X +8%, GBPJPY=X +8% | 1 |
| 6 | 8 波动率突破 Vol Breakout | $4,999.80 | $-0.20 | -0.00% | -0.05% | $2.97 | 36% | $4,997.81 | AUDUSD=X +9%, USDCAD=X -9%, USDCHF=X -9%, NZDUSD=X +9% | 0 |
| 7 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $1,999.05 | $-0.95 | -0.05% | -0.05% | $0.64 | 0% | $2,005.30 | S0.40xcall1, L0.40xcall1 | 0 |
| 8 | 17 期权铁鹰卖方 Iron Condor $2,000 | $1,998.94 | $-1.06 | -0.05% | -0.06% | $1.22 | 0% | $2,007.90 | S0.40xput1, L0.40xput1, S0.40xcall1, L0.40xcall1 | 0 |
| 9 | 5 MACD趋势 | $4,997.07 | $-2.93 | -0.06% | -0.07% | $2.83 | 63% | $5,443.92 | GBPUSD=X -9%, AUDUSD=X +9%, USDCAD=X -9%, USDCHF=X -9%, NZDUSD=X +9%, EURGBP=X +9%, GBPJPY=X -9% | 1 |
| 10 | 2 唐奇安突破 Donchian | $4,996.21 | $-3.79 | -0.08% | -0.08% | $1.43 | 0% | $4,996.21 | cash | 1 |
| 11 | 1 均线趋势 MA Trend | $4,995.08 | $-4.92 | -0.10% | -0.19% | $1.43 | 95% | $6,898.51 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 12 | 9 双周期趋势 Dual Timeframe | $4,995.08 | $-4.92 | -0.10% | -0.19% | $1.43 | 95% | $6,898.51 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 13 | 4 EMA交叉 | $4,994.95 | $-5.05 | -0.10% | -0.20% | $1.28 | 86% | $6,423.67 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 14 | 3 动量多空 Momentum L/S | $4,992.51 | $-7.49 | -0.15% | -0.21% | $3.32 | 95% | $4,992.29 | USDJPY=X +16%, USDCAD=X +16%, USDCHF=X +16%, NZDUSD=X -16%, EURJPY=X -16%, GBPJPY=X -16% | 0 |
| 15 | 18 期权买跨式 Long Straddle $2,000 | $1,996.73 | $-3.27 | -0.16% | -0.16% | $2.72 | 0% | $1,887.16 | L0.40xcall1, L0.40xput1 | 0 |
| 16 | 12 做空趋势多空 外汇 Short Trend L/S | $4,989.49 | $-10.51 | -0.21% | -0.21% | $1.35 | 90% | $6,798.59 | EURUSD=X -9%, GBPUSD=X -9%, USDJPY=X +9%, AUDUSD=X -9%, USDCAD=X +9%, USDCHF=X +9%, NZDUSD=X -9%, EURGBP=X -9%, EURJPY=X -9%, GBPJPY=X -9% | 0 |
| 17 | 11 做空动量多空 外汇 Short Momentum L/S | $4,989.10 | $-10.90 | -0.22% | -0.22% | $1.35 | 90% | $4,998.61 | USDJPY=X +15%, USDCAD=X +15%, USDCHF=X +15%, NZDUSD=X -15%, EURJPY=X -15%, GBPJPY=X -15% | 0 |
| 18 | 14 期权买Put做空方向 Options Long Put $2,000 | $1,995.46 | $-4.54 | -0.23% | -0.23% | $1.23 | 0% | $1,950.28 | L0.40xput1 | 0 |

Prices: EURUSD=X 1.0689, GBPUSD=X 1.2771, USDJPY=X 161.9190, AUDUSD=X 0.6517, USDCAD=X 1.4360, USDCHF=X 0.8646, NZDUSD=X 0.5385, EURGBP=X 0.8368, EURJPY=X 173.0080, GBPJPY=X 206.7350

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
