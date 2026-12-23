# FX Quant 外汇十策略模拟盘

- Updated (UTC): 2026-12-23T08:37:20+00:00 | Runs: 7 | Inception: 2026-12-21T18:36:44.793773+00:00
- 10 strategies x $5,000 paper. Leader: **1 均线趋势 MA Trend $5,001.87**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 均线趋势 MA Trend | $5,001.87 | $+1.87 | +0.04% | -0.17% | $1.43 | 95% | $6,898.58 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 2 | 9 双周期趋势 Dual Timeframe | $5,001.87 | $+1.87 | +0.04% | -0.17% | $1.43 | 95% | $6,898.58 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURGBP=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 3 | 4 EMA交叉 | $5,001.50 | $+1.50 | +0.03% | -0.18% | $1.28 | 86% | $6,423.72 | EURUSD=X -10%, GBPUSD=X -10%, USDJPY=X +10%, AUDUSD=X -10%, USDCAD=X +10%, USDCHF=X +10%, NZDUSD=X -10%, EURJPY=X -10%, GBPJPY=X -10% | 0 |
| 4 | 8 波动率突破 Vol Breakout | $5,000.14 | $+0.14 | +0.00% | -0.05% | $1.89 | 54% | $6,798.06 | EURUSD=X -9%, GBPUSD=X -9%, AUDUSD=X +9%, USDCAD=X -9%, EURJPY=X -9%, GBPJPY=X -9% | 0 |
| 5 | 3 动量多空 Momentum L/S | $4,999.53 | $-0.47 | -0.01% | -0.21% | $3.32 | 95% | $4,992.33 | USDJPY=X +16%, USDCAD=X +16%, USDCHF=X +16%, NZDUSD=X -16%, EURJPY=X -16%, GBPJPY=X -16% | 0 |
| 6 | 10 网格回归 Grid-Lite | $4,998.30 | $-1.70 | -0.03% | -0.11% | $1.79 | 85% | $4,150.45 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, AUDUSD=X +8%, USDCAD=X -8%, USDCHF=X -8%, NZDUSD=X +8%, EURGBP=X -8%, EURJPY=X +8%, GBPJPY=X +8% | 2 |
| 7 | 2 唐奇安突破 Donchian | $4,998.25 | $-1.75 | -0.04% | -0.03% | $1.00 | 10% | $5,473.09 | GBPJPY=X -10% | 1 |
| 8 | 7 布林带回归 | $4,997.79 | $-2.21 | -0.04% | -0.07% | $1.27 | 34% | $3,299.98 | EURUSD=X +8%, GBPUSD=X +8%, EURJPY=X +8%, GBPJPY=X +8% | 0 |
| 9 | 5 MACD趋势 | $4,997.74 | $-2.26 | -0.05% | -0.05% | $2.16 | 72% | $4,996.47 | EURUSD=X -9%, GBPUSD=X -9%, AUDUSD=X +9%, USDCHF=X +9%, NZDUSD=X +9%, EURGBP=X +9%, EURJPY=X -9%, GBPJPY=X -9% | 2 |
| 10 | 6 RSI均值回归 | $4,996.26 | $-3.74 | -0.07% | -0.12% | $1.78 | 85% | $4,150.46 | EURUSD=X +8%, GBPUSD=X +8%, USDJPY=X -8%, AUDUSD=X +8%, USDCAD=X -8%, USDCHF=X -8%, NZDUSD=X +8%, EURGBP=X -8%, EURJPY=X +8%, GBPJPY=X +8% | 1 |

Prices: EURUSD=X 1.0679, GBPUSD=X 1.2764, USDJPY=X 161.7550, AUDUSD=X 0.6495, USDCAD=X 1.4370, USDCHF=X 0.8668, NZDUSD=X 0.5367, EURGBP=X 0.8364, EURJPY=X 172.6880, GBPJPY=X 206.4450

MaxDD = max drawdown from peak (incl. $5,000 start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no leverage (FX 1x gross cap). Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
