# FX Quant 外汇十策略模拟盘

- Updated (UTC): 2026-12-23T01:48:32+00:00 | Runs: 6 | Inception: 2026-12-21T18:36:44.793773+00:00
- 10 strategies x $5,000 paper. Leader: **10 网格回归 Grid-Lite $5,003.09**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 10 网格回归 Grid-Lite | $5,003.09 | $+3.09 | +0.06% | -0.09% | $1.53 | 68% | $4,150.70 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, AUDUSD=X +8%, USDCHF=X -8%, EURGBP=X -8%, EURJPY=X +8%, GBPJPY=X +8% | 0 |
| 2 | 6 RSI均值回归 | $5,001.66 | $+1.66 | +0.03% | -0.08% | $1.66 | 76% | $4,575.28 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, AUDUSD=X +8%, USDCAD=X -8%, USDCHF=X -8%, EURGBP=X -8%, EURJPY=X +8%, GBPJPY=X +8% | 2 |
| 3 | 7 布林带回归 | $5,000.41 | $+0.41 | +0.01% | -0.07% | $1.27 | 34% | $3,299.98 | EURUSD=X +8%, GBPUSD=X +8%, EURJPY=X +8%, GBPJPY=X +8% | 0 |
| 4 | 8 波动率突破 Vol Breakout | $4,998.91 | $-1.09 | -0.02% | -0.05% | $1.89 | 54% | $6,798.06 | EURUSD=X -9%, GBPUSD=X -9%, AUDUSD=X +9%, USDCAD=X -9%, EURJPY=X -9%, GBPJPY=X -9% | 2 |
| 5 | 5 MACD趋势 | $4,998.73 | $-1.27 | -0.03% | -0.05% | $1.89 | 54% | $4,996.74 | GBPUSD=X -9%, AUDUSD=X +9%, NZDUSD=X +9%, EURGBP=X +9%, EURJPY=X -9%, GBPJPY=X -9% | 2 |
| 6 | 2 唐奇安突破 Donchian | $4,998.39 | $-1.61 | -0.03% | -0.03% | $0.86 | 0% | $4,998.39 | cash | 0 |
| 7 | 1 均线趋势 MA Trend | $4,994.04 | $-5.96 | -0.12% | -0.17% | $1.43 | 95% | $6,898.58 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 8 | 9 双周期趋势 Dual Timeframe | $4,994.04 | $-5.96 | -0.12% | -0.17% | $1.43 | 95% | $6,898.58 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 9 | 4 EMA交叉 | $4,993.67 | $-6.33 | -0.13% | -0.18% | $1.28 | 86% | $6,423.72 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 10 | 3 动量多空 Momentum L/S | $4,990.81 | $-9.19 | -0.18% | -0.21% | $3.32 | 95% | $4,992.33 | USDJPY=X +16%, USDCAD=X +16%, USDCHF=X +16%, NZDUSD=X -16%, EURJPY=X -16%, GBPJPY=X -16% | 2 |

Prices: EURUSD=X 1.0700, GBPUSD=X 1.2787, USDJPY=X 161.6570, AUDUSD=X 0.6506, USDCAD=X 1.4345, USDCHF=X 0.8649, NZDUSD=X 0.5389, EURGBP=X 0.8364, EURJPY=X 172.9000, GBPJPY=X 206.6870

MaxDD = max drawdown from peak (incl. $5,000 start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no leverage (FX 1x gross cap). Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
