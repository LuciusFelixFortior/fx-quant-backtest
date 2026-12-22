# FX Quant 外汇十策略模拟盘

- Updated (UTC): 2026-12-22T16:15:05+00:00 | Runs: 4 | Inception: 2026-12-21T18:36:44.793773+00:00
- 10 strategies x $5,000 paper. Leader: **10 网格回归 Grid-Lite $5,003.38**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 10 网格回归 Grid-Lite | $5,003.38 | $+3.38 | +0.07% | -0.09% | $1.53 | 68% | $4,150.70 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, AUDUSD=X +8%, USDCHF=X -8%, EURGBP=X -8%, EURJPY=X +8%, GBPJPY=X +8% | 2 |
| 2 | 6 RSI均值回归 | $5,002.25 | $+2.25 | +0.05% | -0.08% | $1.40 | 60% | $3,725.21 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, AUDUSD=X +8%, USDCHF=X -8%, EURJPY=X +8%, GBPJPY=X +8% | 2 |
| 3 | 7 布林带回归 | $5,000.59 | $+0.59 | +0.01% | -0.07% | $1.27 | 34% | $3,299.98 | EURUSD=X +8%, GBPUSD=X +8%, EURJPY=X +8%, GBPJPY=X +8% | 1 |
| 4 | 8 波动率突破 Vol Breakout | $4,998.56 | $-1.44 | -0.03% | -0.05% | $1.62 | 54% | $5,898.26 | GBPUSD=X -9%, AUDUSD=X +9%, USDCAD=X -9%, NZDUSD=X +9%, EURJPY=X -9%, GBPJPY=X -9% | 2 |
| 5 | 5 MACD趋势 | $4,998.53 | $-1.47 | -0.03% | -0.04% | $1.49 | 81% | $4,548.76 | EURUSD=X -9%, GBPUSD=X -9%, AUDUSD=X +9%, USDCAD=X +9%, USDCHF=X +9%, NZDUSD=X +9%, EURGBP=X +9%, EURJPY=X -9%, GBPJPY=X -9% | 0 |
| 6 | 2 唐奇安突破 Donchian | $4,998.39 | $-1.61 | -0.03% | -0.03% | $0.86 | 0% | $4,998.39 | cash | 1 |
| 7 | 1 均线趋势 MA Trend | $4,994.00 | $-6.00 | -0.12% | -0.16% | $1.43 | 95% | $6,898.58 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 8 | 9 双周期趋势 Dual Timeframe | $4,994.00 | $-6.00 | -0.12% | -0.16% | $1.43 | 95% | $6,898.58 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 9 | 4 EMA交叉 | $4,993.68 | $-6.32 | -0.13% | -0.17% | $1.28 | 86% | $6,423.72 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 10 | 3 动量多空 Momentum L/S | $4,992.20 | $-7.80 | -0.16% | -0.18% | $1.90 | 95% | $4,997.86 | USDJPY=X +16%, USDCHF=X +16%, NZDUSD=X -16%, EURGBP=X +16%, EURJPY=X -16%, GBPJPY=X -16% | 0 |

Prices: EURUSD=X 1.0702, GBPUSD=X 1.2789, USDJPY=X 161.6200, AUDUSD=X 0.6504, USDCAD=X 1.4349, USDCHF=X 0.8645, NZDUSD=X 0.5386, EURGBP=X 0.8365, EURJPY=X 172.9070, GBPJPY=X 206.6960

MaxDD = max drawdown from peak (incl. $5,000 start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no leverage (FX 1x gross cap). Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
