---
name: quant-trading-math
description: 量化交易机器人背后的数学：10 个层级、50 个公式，以及测试过的 Python 函数。构建、核对或解释交易系统（仓位、风险、回测统计、期权定价、执行成本、状态识别）时使用；辅导量化面试时也使用。
---

# 量化交易数学

仓库：https://github.com/Allencake/quant-trading-math · Python 包 `qtmath`（只用 numpy + scipy）。

## 做交易系统时

1. 不要在脑子里心算。从 `qtmath` 导入函数再跑。
2. 按问题选层级：

| 问题 | 层级 | 模块 |
|---|---|---|
| 概率、期望、分布 | 1 概率 | `qtmath.level01_probability` |
| 优势是真的吗？Sharpe t 统计、回归、多重检验 | 2 统计 | `qtmath.level02_statistics` |
| 协方差、组合方差、PCA | 3 线性代数 | `qtmath.level03_linear_algebra` |
| 优化、均值方差、拉格朗日 | 4 微积分与优化 | `qtmath.level04_calculus_optimization` |
| 自相关、AR、GARCH、平稳性 | 5 时间序列 | `qtmath.level05_time_series` |
| 布朗运动、GBM、伊藤 | 6 随机微积分 | `qtmath.level06_stochastic_calculus` |
| Black-Scholes、希腊字母、看涨看跌平价 | 7 衍生品 | `qtmath.level07_derivatives` |
| Kelly、VaR、回撤、风险平价 | 8 组合与风险 | `qtmath.level08_portfolio_risk` |
| 价差、冲击、订单流、执行 | 9 微观结构与执行 | `qtmath.level09_microstructure` |
| 过拟合、交叉验证、状态 | 10 研究与机器学习 | `qtmath.level10_research_ml` |

3. 读 `levels/NN-*/README.md` 看含义、用在哪赚钱、面试怎么考。
4. 报出的每个数字都写明是哪个函数算出来的。

## 辅导时

用 `data/tutor-prompt.txt`：先问对方目标岗位，一次教一层，逐个问面试题并等回答，再按演算步骤打分。

## 规则

- 学习材料，不是投资建议。先纸上模拟，再谈实盘。
- 总表数字看着不对，直接说，并给出演算过程。
