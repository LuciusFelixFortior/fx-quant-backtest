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


## 今日数据快照（2026-12-22）

数据时间 2026-12-22T08:43:29+00:00（UTC，北京时间 +8 小时），前向模拟第 3 轮，每策略起始 $5,000。
下表为该时点净值/盈亏快照；实时数据以 `reports/latest.md` 与 `ledger.csv` 为准（GitHub Actions 每15分钟更新，历史账本不改）。

| 策略 | 净值 | 盈亏 | 收益 |
|---|---|---|---|
| 8 波动率突破 Vol Breakout | $5,000.57 | $+0.57 | +0.01% |
| 5 MACD趋势 | $5,000.15 | $+0.15 | +0.00% |
| 2 唐奇安突破 Donchian | $4,999.67 | $-0.33 | -0.01% |
| 6 RSI均值回归 | $4,998.97 | $-1.03 | -0.02% |
| 10 网格回归 Grid-Lite | $4,998.91 | $-1.09 | -0.02% |
| 3 动量多空 Momentum L/S | $4,998.28 | $-1.72 | -0.03% |
| 7 布林带回归 | $4,998.24 | $-1.76 | -0.04% |
| 4 EMA交叉 | $4,998.00 | $-2.00 | -0.04% |
| 1 均线趋势 MA Trend | $4,997.35 | $-2.65 | -0.05% |
| 9 双周期趋势 Dual Timeframe | $4,997.35 | $-2.65 | -0.05% |

## 风险分析（新增 analytics.py）

- `python3 analytics.py` 或 `python3 paper.py --analytics`：离线读 `ledger.csv`/`trades.csv`，输出每策略盈亏、最大回撤（峰值含 $5,000 起点）、当前回撤、每步 Sharpe/Sortino（按记账步长，不年化，避免误导）、累计费用、成交笔数。
- `python3 paper.py --check`：离线校验配置（10 策略、标的、费用），不联网、不交易。
- 排行榜 `reports/latest.md` 新增列：盈亏、最大回撤、累计费用、目标总敞口。外汇多空双向、总敞口上限1倍：净敞口接近0不等于没风险，要看总敞口；未计隔夜利息/掉期。
- 测试：`python3 -m unittest test_paper test_analytics -v`（零依赖，标准库）。
- 仍是纯模拟：不连券商/交易所、不下真单、无 API key；实盘不在本仓库范围内。


## 2026-12-23 新增：做空 + 期权（$2,000）+ 今日存档

- 新增 8 策略（原 10 策略与历史账本不动）：11 做空动量多空、12 做空趋势多空（各 $5,000 模拟，单标的 ±35% 上限、总敞口 ≤90%、借券成本按 1%/年代理扣除）；13 买 Call、14 买 Put、15 卖 Put 价差、16 卖 Call 价差（期权做空）、17 铁鹰卖方、18 买跨式（各 **$2,000** 模拟）。
- 期权为合成 Black-Scholes 定价（标的 EURUSD=X，已实现波动率、30 天到期、≤7 天滚动、分数合约 0.01 步进以适配 $2,000 账户），无期权链数据、无 API key；卖方只做**有保护价差/铁鹰**，最大亏损封顶（保证金占用 ≤50%），绝不裸卖。
- 外汇库原 10 策略本就多空，本次再加 2 个显式做空策略与 6 个外汇期权合成策略；其余四库（价值/成长/宏观/加密）同样全部加做空与期权。
- 排行榜按收益率排序（$5,000 与 $2,000 账户混排可比）。
- **风险门槛**：以上全部纯模拟、不填 key、不实盘。实盘做空原门槛不变：IBKR 保证金账户净值 ≥ US$2,000 后才谈多空，且须用户另行明确授权；期权实盘还需期权交易权限审批。
- 今日数据存档：`archive/2026-12-23/`（ledger/trades/state/latest 快照，取自 GitHub Actions 当日运行）。
