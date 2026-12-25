# FX Quant 外汇十策略模拟盘

- Updated (UTC): 2026-12-25T01:12:20+00:00 | Runs: 14 | Inception: 2026-12-21T18:36:44.793773+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **6 RSI均值回归 $5,005.96**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 6 RSI均值回归 | $5,005.96 | $+5.96 | +0.12% | -0.20% | $2.68 | 60% | $5,428.95 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, USDCAD=X -8%, USDCHF=X -8%, EURGBP=X -8%, GBPJPY=X +8% | 2 |
| 2 | 10 网格回归 Grid-Lite | $5,005.40 | $+5.40 | +0.11% | -0.18% | $2.81 | 51% | $4,155.15 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, EURGBP=X -8%, EURJPY=X +8%, GBPJPY=X +8% | 1 |
| 3 | 7 布林带回归 | $5,002.60 | $+2.60 | +0.05% | -0.10% | $2.30 | 34% | $4,152.48 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, GBPJPY=X +8% | 0 |
| 4 | 8 波动率突破 Vol Breakout | $5,002.05 | $+2.05 | +0.04% | -0.07% | $3.37 | 45% | $5,446.98 | AUDUSD=X +9%, USDCAD=X -9%, USDCHF=X -9%, NZDUSD=X +9%, EURGBP=X -9% | 1 |
| 5 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 6 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 7 | 5 MACD趋势 | $4,999.57 | $-0.43 | -0.01% | -0.07% | $2.83 | 63% | $5,443.89 | GBPUSD=X -9%, AUDUSD=X +9%, USDCAD=X -9%, USDCHF=X -9%, NZDUSD=X +9%, EURGBP=X +9%, GBPJPY=X -9% | 0 |
| 8 | 17 期权铁鹰卖方 Iron Condor $2,000 | $1,999.11 | $-0.89 | -0.04% | -0.07% | $1.22 | 0% | $2,007.90 | S0.40xput1, L0.40xput1, S0.40xcall1, L0.40xcall1 | 0 |
| 9 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $1,998.84 | $-1.16 | -0.06% | -0.09% | $0.64 | 0% | $2,005.30 | S0.40xcall1, L0.40xcall1 | 0 |
| 10 | 2 唐奇安突破 Donchian | $4,996.21 | $-3.79 | -0.08% | -0.08% | $1.43 | 0% | $4,996.21 | cash | 0 |
| 11 | 18 期权买跨式 Long Straddle $2,000 | $1,996.11 | $-3.89 | -0.19% | -0.19% | $2.72 | 0% | $1,887.16 | L0.40xcall1, L0.40xput1 | 0 |
| 12 | 1 均线趋势 MA Trend | $4,989.69 | $-10.31 | -0.21% | -0.38% | $1.43 | 95% | $6,898.45 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 13 | 9 双周期趋势 Dual Timeframe | $4,989.69 | $-10.31 | -0.21% | -0.38% | $1.43 | 95% | $6,898.45 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 14 | 4 EMA交叉 | $4,989.57 | $-10.43 | -0.21% | -0.40% | $1.28 | 86% | $6,423.61 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 15 | 12 做空趋势多空 外汇 Short Trend L/S | $4,984.39 | $-15.61 | -0.31% | -0.39% | $1.35 | 90% | $6,798.53 | EURUSD=X -9%, GBPUSD=X -9%, USDJPY=X +9%, AUDUSD=X -9%, USDCAD=X +9%, USDCHF=X +9%, NZDUSD=X -9%, EURGBP=X -9%, EURJPY=X -9%, GBPJPY=X -9% | 0 |
| 16 | 3 动量多空 Momentum L/S | $4,982.99 | $-17.01 | -0.34% | -0.42% | $4.27 | 95% | $4,987.79 | USDJPY=X +16%, USDCAD=X +16%, USDCHF=X +16%, NZDUSD=X -16%, EURJPY=X -16%, GBPJPY=X -16% | 0 |
| 17 | 14 期权买Put做空方向 Options Long Put $2,000 | $1,992.68 | $-7.32 | -0.37% | -0.44% | $1.23 | 0% | $1,950.28 | L0.40xput1 | 0 |
| 18 | 11 做空动量多空 外汇 Short Momentum L/S | $4,980.07 | $-19.93 | -0.40% | -0.42% | $2.25 | 90% | $4,989.37 | USDJPY=X +15%, USDCAD=X +15%, USDCHF=X +15%, NZDUSD=X -15%, EURJPY=X -15%, GBPJPY=X -15% | 0 |

Prices: EURUSD=X 1.0703, GBPUSD=X 1.2783, USDJPY=X 161.8940, AUDUSD=X 0.6521, USDCAD=X 1.4327, USDCHF=X 0.8618, NZDUSD=X 0.5391, EURGBP=X 0.8368, EURJPY=X 173.1570, GBPJPY=X 206.8750

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
