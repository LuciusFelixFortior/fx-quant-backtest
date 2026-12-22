# FX Quant 外汇十策略模拟盘

外汇：世界主流前10策略，10个主要货币对。每策略独立 $5,000，多空双向、1倍名义本金、无杠杆。

## 规则（预先写死，不临场改）
- **10 个策略，每策略独立起始 $5,000**（本库共 $50,000 模拟资金），纯模拟，不连券商/交易所、不下真单、不动真钱、无 API key。
- 标的（10 个）：EURUSD=X, GBPUSD=X, USDJPY=X, AUDUSD=X, USDCAD=X, USDCHF=X, NZDUSD=X, EURGBP=X, EURJPY=X, GBPJPY=X
- 隔夜利息/掉期未计入（已标注）；点差以3bps成本近似。做空为模拟记账，无真实借贷。
- 信号用已完成日线（无未来函数），GitHub Actions **每15分钟**跑一次（`*/15 * * * *` UTC，可能延迟几分钟）；单标的上限35%（余下现金）；目标仓位变化 ≥3% 才调仓，单边成本 3 bps 已扣。
- 记账：`state.json`（10 账户状态）、`ledger.csv`（逐策略净值流水）、`trades.csv`（逐笔成交）、`reports/latest.md`（排行榜），每次跑完自动提交回仓库。
- **谁挣钱谁当主力**：满 20 个前向交易日后净值最高者为主力，挑战者须高出 2% 才换主力；亏钱的改策略并记录原因，不改历史账。历史回测只作参考，前向净值才算数。

## 10 策略
| 策略 | 类型 | 参数 |
|---|---|---|
| 1 均线趋势 MA Trend | dual_ma | {"fast": 20, "slow": 60, "gross": 0.95, "min_score": 0.002} |
| 2 唐奇安突破 Donchian | breakout | {"window": 40, "gross": 0.95, "min_score": 0.0} |
| 3 动量多空 Momentum L/S | momentum | {"window": 50, "mom": 20, "top_n": 3, "gross": 0.95} |
| 4 EMA交叉 | ema_cross | {"fast": 12, "slow": 26, "gross": 0.95, "min_score": 0.001} |
| 5 MACD趋势 | macd | {"gross": 0.9, "min_score": 0.0002} |
| 6 RSI均值回归 | rsi_reversion | {"window": 14, "gross": 0.85, "min_score": 0.15} |
| 7 布林带回归 | bollinger_reversion | {"window": 20, "gross": 0.85, "min_score": 1.0} |
| 8 波动率突破 Vol Breakout | vol_breakout | {"gross": 0.9, "min_score": 0.5} |
| 9 双周期趋势 Dual Timeframe | dual_timeframe | {"gross": 0.95, "min_score": 0.005} |
| 10 网格回归 Grid-Lite | grid | {"window": 20, "gross": 0.85, "min_score": 0.25} |

## 本地跑
```bash
python3 -m unittest test_paper -v
python3 paper.py
```
零依赖（Python 标准库），数据源 Yahoo Finance 免费日线，无需 API key。

## 上 GitHub Actions（免费）
1. 建公开仓库 `fx-quant-backtest`（勾 Add README），把本目录文件推上去。
2. 仓库 Actions 页新建 workflow，把 `.github/workflows/paper.yml` 内容贴进去提交（App 无 workflows 权限，必须本人贴一次）。
3. 点 Run workflow 立刻跑第一次；之后每15分钟自动跑、自动提交账本。公开仓 Actions 免费。

## 免责
公开理念的量化近似，非命名投资人本人公式，无背书。模拟收益不代表实盘。实盘须另行明确授权。
