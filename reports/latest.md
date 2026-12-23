# FX Quant 外汇十策略模拟盘

- Updated (UTC): 2026-12-23T16:01:55+00:00 | Runs: 8 | Inception: 2026-12-21T18:36:44.793773+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **4 EMA交叉 $5,005.05**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 4 EMA交叉 | $5,005.05 | $+5.05 | +0.10% | -0.18% | $1.28 | 86% | $6,423.72 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 2 | 1 均线趋势 MA Trend | $5,004.74 | $+4.74 | +0.09% | -0.17% | $1.43 | 95% | $6,898.58 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 3 | 9 双周期趋势 Dual Timeframe | $5,004.74 | $+4.74 | +0.09% | -0.17% | $1.43 | 95% | $6,898.58 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 4 | 3 动量多空 Momentum L/S | $5,002.57 | $+2.57 | +0.05% | -0.21% | $3.32 | 95% | $4,992.33 | USDJPY=X +16%, USDCAD=X +16%, USDCHF=X +16%, NZDUSD=X -16%, EURJPY=X -16%, GBPJPY=X -16% | 0 |
| 5 | 8 波动率突破 Vol Breakout | $5,000.29 | $+0.29 | +0.01% | -0.05% | $2.03 | 45% | $6,346.84 | EURUSD=X -9%, GBPUSD=X -9%, AUDUSD=X +9%, EURJPY=X -9%, GBPJPY=X -9% | 1 |
| 6 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 7 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 8 | 5 MACD趋势 | $4,999.46 | $-0.54 | -0.01% | -0.05% | $2.16 | 72% | $4,996.47 | EURUSD=X -9%, GBPUSD=X -9%, AUDUSD=X +9%, USDCHF=X +9%, NZDUSD=X +9%, EURGBP=X +9%, EURJPY=X -9%, GBPJPY=X -9% | 0 |
| 9 | 11 做空动量多空 外汇 Short Momentum L/S | $4,998.65 | $-1.35 | -0.03% | -0.03% | $1.35 | 90% | $4,998.65 | USDJPY=X +15%, USDCAD=X +15%, USDCHF=X +15%, NZDUSD=X -15%, EURJPY=X -15%, GBPJPY=X -15% | 6 |
| 10 | 12 做空趋势多空 外汇 Short Trend L/S | $4,998.65 | $-1.35 | -0.03% | -0.03% | $1.35 | 90% | $6,798.65 | EURUSD=X -9%, GBPUSD=X -9%, USDJPY=X +9%, AUDUSD=X -9%, USDCAD=X +9%, USDCHF=X +9%, NZDUSD=X -9%, EURGBP=X -9%, EURJPY=X -9%, GBPJPY=X -9% | 10 |
| 11 | 2 唐奇安突破 Donchian | $4,998.60 | $-1.40 | -0.03% | -0.03% | $1.14 | 19% | $5,947.83 | GBPUSD=X -10%, GBPJPY=X -10% | 1 |
| 12 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $1,999.37 | $-0.63 | -0.03% | -0.03% | $0.64 | 0% | $2,005.30 | S0.40xcall1, L0.40xcall1 | 2 |
| 13 | 17 期权铁鹰卖方 Iron Condor $2,000 | $1,998.80 | $-1.20 | -0.06% | -0.06% | $1.22 | 0% | $2,007.90 | S0.40xput1, L0.40xput1, S0.40xcall1, L0.40xcall1 | 4 |
| 14 | 14 期权买Put做空方向 Options Long Put $2,000 | $1,998.77 | $-1.23 | -0.06% | -0.06% | $1.23 | 0% | $1,950.28 | L0.40xput1 | 1 |
| 15 | 7 布林带回归 | $4,996.10 | $-3.90 | -0.08% | -0.10% | $1.53 | 51% | $4,149.10 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, EURGBP=X -8%, EURJPY=X +8%, GBPJPY=X +8% | 2 |
| 16 | 10 网格回归 Grid-Lite | $4,994.52 | $-5.48 | -0.11% | -0.18% | $1.79 | 85% | $4,150.45 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, AUDUSD=X +8%, USDCAD=X -8%, USDCHF=X -8%, NZDUSD=X +8%, EURGBP=X -8%, EURJPY=X +8%, GBPJPY=X +8% | 0 |
| 17 | 18 期权买跨式 Long Straddle $2,000 | $1,997.28 | $-2.72 | -0.14% | -0.14% | $2.72 | 0% | $1,887.16 | L0.40xcall1, L0.40xput1 | 2 |
| 18 | 6 RSI均值回归 | $4,992.48 | $-7.52 | -0.15% | -0.20% | $1.78 | 85% | $4,150.46 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, AUDUSD=X +8%, USDCAD=X -8%, USDCHF=X -8%, NZDUSD=X +8%, EURGBP=X -8%, EURJPY=X +8%, GBPJPY=X +8% | 0 |

Prices: EURUSD=X 1.0672, GBPUSD=X 1.2738, USDJPY=X 161.9260, AUDUSD=X 0.6489, USDCAD=X 1.4396, USDCHF=X 0.8669, NZDUSD=X 0.5366, EURGBP=X 0.8376, EURJPY=X 172.7510, GBPJPY=X 206.2290

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
