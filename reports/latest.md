# FX Quant 外汇十策略模拟盘

- Updated (UTC): 2026-12-24T15:37:26+00:00 | Runs: 12 | Inception: 2026-12-21T18:36:44.793773+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **6 RSI均值回归 $5,008.45**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 6 RSI均值回归 | $5,008.45 | $+8.45 | +0.17% | -0.20% | $2.29 | 51% | $4,151.42 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, AUDUSD=X +8%, USDCHF=X -8%, GBPJPY=X +8% | 2 |
| 2 | 10 网格回归 Grid-Lite | $5,008.20 | $+8.20 | +0.16% | -0.18% | $2.42 | 42% | $3,729.54 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, EURJPY=X +8%, GBPJPY=X +8% | 2 |
| 3 | 7 布林带回归 | $5,004.29 | $+4.29 | +0.09% | -0.10% | $2.17 | 26% | $4,577.91 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8% | 2 |
| 4 | 8 波动率突破 Vol Breakout | $5,004.14 | $+4.14 | +0.08% | -0.05% | $3.10 | 45% | $4,547.28 | GBPUSD=X +9%, AUDUSD=X +9%, USDCAD=X -9%, USDCHF=X -9%, NZDUSD=X +9% | 1 |
| 5 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 6 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 7 | 5 MACD趋势 | $4,998.37 | $-1.63 | -0.03% | -0.07% | $2.83 | 63% | $5,443.91 | GBPUSD=X -9%, AUDUSD=X +9%, USDCAD=X -9%, USDCHF=X -9%, NZDUSD=X +9%, EURGBP=X +9%, GBPJPY=X -9% | 0 |
| 8 | 17 期权铁鹰卖方 Iron Condor $2,000 | $1,998.59 | $-1.41 | -0.07% | -0.07% | $1.22 | 0% | $2,007.90 | S0.40xput1, L0.40xput1, S0.40xcall1, L0.40xcall1 | 0 |
| 9 | 2 唐奇安突破 Donchian | $4,996.21 | $-3.79 | -0.08% | -0.08% | $1.43 | 0% | $4,996.21 | cash | 0 |
| 10 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $1,998.24 | $-1.76 | -0.09% | -0.09% | $0.64 | 0% | $2,005.30 | S0.40xcall1, L0.40xcall1 | 0 |
| 11 | 18 期权买跨式 Long Straddle $2,000 | $1,997.56 | $-2.44 | -0.12% | -0.16% | $2.72 | 0% | $1,887.16 | L0.40xcall1, L0.40xput1 | 0 |
| 12 | 1 均线趋势 MA Trend | $4,985.60 | $-14.40 | -0.29% | -0.38% | $1.43 | 95% | $6,898.49 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 13 | 9 双周期趋势 Dual Timeframe | $4,985.60 | $-14.40 | -0.29% | -0.38% | $1.43 | 95% | $6,898.49 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 14 | 4 EMA交叉 | $4,985.07 | $-14.93 | -0.30% | -0.40% | $1.28 | 86% | $6,423.64 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 15 | 3 动量多空 Momentum L/S | $4,981.64 | $-18.36 | -0.37% | -0.42% | $3.80 | 95% | $4,988.73 | USDJPY=X +16%, USDCAD=X +16%, USDCHF=X +16%, EURGBP=X -16%, EURJPY=X -16%, GBPJPY=X -16% | 2 |
| 16 | 12 做空趋势多空 外汇 Short Trend L/S | $4,980.50 | $-19.50 | -0.39% | -0.39% | $1.35 | 90% | $6,798.56 | EURUSD=X -9%, GBPUSD=X -9%, USDJPY=X +9%, AUDUSD=X -9%, USDCAD=X +9%, USDCHF=X +9%, NZDUSD=X -9%, EURGBP=X -9%, EURJPY=X -9%, GBPJPY=X -9% | 0 |
| 17 | 11 做空动量多空 外汇 Short Momentum L/S | $4,978.79 | $-21.21 | -0.42% | -0.42% | $1.80 | 90% | $4,990.27 | USDJPY=X +15%, USDCAD=X +15%, USDCHF=X +15%, EURGBP=X -15%, EURJPY=X -15%, GBPJPY=X -15% | 2 |
| 18 | 14 期权买Put做空方向 Options Long Put $2,000 | $1,991.25 | $-8.75 | -0.44% | -0.44% | $1.23 | 0% | $1,950.28 | L0.40xput1 | 0 |

Prices: EURUSD=X 1.0714, GBPUSD=X 1.2809, USDJPY=X 161.9400, AUDUSD=X 0.6532, USDCAD=X 1.4330, USDCHF=X 0.8622, NZDUSD=X 0.5400, EURGBP=X 0.8361, EURJPY=X 173.4200, GBPJPY=X 207.3990

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
