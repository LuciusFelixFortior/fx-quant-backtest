# FX Quant 外汇十策略模拟盘

- Updated (UTC): 2026-12-24T20:53:38+00:00 | Runs: 13 | Inception: 2026-12-21T18:36:44.793773+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **10 网格回归 Grid-Lite $5,006.23**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 10 网格回归 Grid-Lite | $5,006.23 | $+6.23 | +0.12% | -0.18% | $2.68 | 60% | $4,580.39 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, USDCHF=X -8%, EURGBP=X -8%, EURJPY=X +8%, GBPJPY=X +8% | 2 |
| 2 | 6 RSI均值回归 | $5,005.72 | $+5.72 | +0.11% | -0.20% | $2.42 | 60% | $4,576.79 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, AUDUSD=X +8%, USDCAD=X -8%, USDCHF=X -8%, GBPJPY=X +8% | 1 |
| 3 | 7 布林带回归 | $5,003.43 | $+3.43 | +0.07% | -0.10% | $2.30 | 34% | $4,152.48 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, GBPJPY=X +8% | 1 |
| 4 | 8 波动率突破 Vol Breakout | $5,000.88 | $+0.88 | +0.02% | -0.07% | $3.24 | 36% | $4,996.93 | AUDUSD=X +9%, USDCAD=X -9%, USDCHF=X -9%, NZDUSD=X +9% | 1 |
| 5 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 6 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 7 | 5 MACD趋势 | $4,997.62 | $-2.38 | -0.05% | -0.07% | $2.83 | 63% | $5,443.90 | GBPUSD=X -9%, AUDUSD=X +9%, USDCAD=X -9%, USDCHF=X -9%, NZDUSD=X +9%, EURGBP=X +9%, GBPJPY=X -9% | 0 |
| 8 | 17 期权铁鹰卖方 Iron Condor $2,000 | $1,998.88 | $-1.12 | -0.06% | -0.07% | $1.22 | 0% | $2,007.90 | S0.40xput1, L0.40xput1, S0.40xcall1, L0.40xcall1 | 0 |
| 9 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $1,998.57 | $-1.43 | -0.07% | -0.09% | $0.64 | 0% | $2,005.30 | S0.40xcall1, L0.40xcall1 | 0 |
| 10 | 2 唐奇安突破 Donchian | $4,996.21 | $-3.79 | -0.08% | -0.08% | $1.43 | 0% | $4,996.21 | cash | 0 |
| 11 | 18 期权买跨式 Long Straddle $2,000 | $1,996.76 | $-3.24 | -0.16% | -0.16% | $2.72 | 0% | $1,887.16 | L0.40xcall1, L0.40xput1 | 0 |
| 12 | 1 均线趋势 MA Trend | $4,989.70 | $-10.30 | -0.21% | -0.38% | $1.43 | 95% | $6,898.47 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 13 | 9 双周期趋势 Dual Timeframe | $4,989.70 | $-10.30 | -0.21% | -0.38% | $1.43 | 95% | $6,898.47 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 14 | 4 EMA交叉 | $4,989.63 | $-10.37 | -0.21% | -0.40% | $1.28 | 86% | $6,423.62 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 15 | 12 做空趋势多空 外汇 Short Trend L/S | $4,984.39 | $-15.61 | -0.31% | -0.39% | $1.35 | 90% | $6,798.55 | EURUSD=X -9%, GBPUSD=X -9%, USDJPY=X +9%, AUDUSD=X -9%, USDCAD=X +9%, USDCHF=X +9%, NZDUSD=X -9%, EURGBP=X -9%, EURJPY=X -9%, GBPJPY=X -9% | 0 |
| 16 | 3 动量多空 Momentum L/S | $4,983.65 | $-16.35 | -0.33% | -0.42% | $4.27 | 95% | $4,987.81 | USDJPY=X +16%, USDCAD=X +16%, USDCHF=X +16%, NZDUSD=X -16%, EURJPY=X -16%, GBPJPY=X -16% | 2 |
| 17 | 11 做空动量多空 外汇 Short Momentum L/S | $4,980.69 | $-19.31 | -0.39% | -0.42% | $2.25 | 90% | $4,989.38 | USDJPY=X +15%, USDCAD=X +15%, USDCHF=X +15%, NZDUSD=X -15%, EURJPY=X -15%, GBPJPY=X -15% | 2 |
| 18 | 14 期权买Put做空方向 Options Long Put $2,000 | $1,992.03 | $-7.97 | -0.40% | -0.44% | $1.23 | 0% | $1,950.28 | L0.40xput1 | 0 |

Prices: EURUSD=X 1.0708, GBPUSD=X 1.2792, USDJPY=X 161.9100, AUDUSD=X 0.6518, USDCAD=X 1.4350, USDCHF=X 0.8627, NZDUSD=X 0.5392, EURGBP=X 0.8369, EURJPY=X 173.3080, GBPJPY=X 207.0540

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
