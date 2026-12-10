<div align="center">

<a href="https://github.com/Allencake/quant-trading-math">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <img alt="量化交易数学：交易机器人背后的数学。10 个层级，50 个公式，可导入任意交易系统的测试过的 Python" src="assets/banner-light.png" width="100%">
  </picture>
</a>

<br/>

[![Tests](https://github.com/Allencake/quant-trading-math/actions/workflows/tests.yml/badge.svg)](https://github.com/Allencake/quant-trading-math/actions/workflows/tests.yml)
[![Stars](https://img.shields.io/github/stars/Allencake/quant-trading-math?style=flat-square&logo=github&color=2563eb)](https://github.com/Allencake/quant-trading-math/stargazers)
![Formulas](https://img.shields.io/badge/formulas-50-2563eb?style=flat-square)
![Functions](https://img.shields.io/badge/python_functions-148-2563eb?style=flat-square&logo=python&logoColor=white)
![Tests](https://img.shields.io/badge/tests-205_passing-1a7f37?style=flat-square)
![Deps](https://img.shields.io/badge/deps-numpy_+_scipy-1F1E1D?style=flat-square)
[![License](https://img.shields.io/badge/license-MIT-1F1E1D?style=flat-square)](LICENSE)

[![Follow @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314)

</div>

---

## 这是什么？

**量化交易机器人背后的全部数学，装进一个仓库。** 10 个层级，50 个公式。每个公式你都能拿到：

- **含义**：一句话讲清楚
- **用在哪赚钱**：算术一步步算给你看
- **面试怎么考**：答案默认折叠，点开才显示
- **测试过的 Python 函数**：可导入任意交易系统、回测器或机器人

总表上的每个数字都有对应单元测试。**205 个测试，148 个函数，只用 numpy + scipy。**

> 基于 [51bodila/quant-trading-math](https://github.com/51bodila/quant-trading-math) 的中文整理。原仓库 MIT；本仓库保留原版权声明。

## 安装

```bash
pip install git+https://github.com/Allencake/quant-trading-math
```

```python
import qtmath as qm

qm.kelly_fraction(p=0.55, b=1.0)                              # 0.10   胜率 55%、赔率 1:1 时下注 10%
qm.black_scholes_call(S=100, K=100, r=0.05, sigma=0.2, T=1)  # 10.45  经典看涨期权价格
qm.sharpe_t_stat(0.2, 36)                                     # 1.2    月度 Sharpe 0.2、三年：不显著
qm.prob_at_least_one_false_win(20)                            # 0.64   20 次回测、5% 显著性：假阳性约 64%
qm.parametric_var(sigma=0.02, value=1_000_000)                # 32897  日波动 2%、100 万的一日 95% VaR
qm.research.expected_max_sharpe(50, 0.5)                      # 1.14   50 个随机策略里「看起来最好」有多高
```

每一层也是子模块：`qm.probability`、`qm.statistics`、`qm.linear_algebra`、`qm.optimization`、`qm.time_series`、`qm.stochastic`、`qm.derivatives`、`qm.risk`、`qm.microstructure`、`qm.research`。

---

## 10 个层级

<p align="center">
  <img src="assets/quant-math-sheet.png" alt="一张图看完量化交易数学：10 个层级、50 个公式" width="460">
</p>

| 层级 | 回答什么 | 5 个公式 | 代码 |
|:-:|---|---|---|
| **[1 · 概率](levels/01-probability/README.md)** | *不确定性的语言* | 贝叶斯法则 · 期望的线性性 · 方差 · 全期望公式 · 关键分布 | [`level01_probability.py`](qtmath/level01_probability.py) |
| **[2 · 统计](levels/02-statistics/README.md)** | *是真信号，还是噪声？* | 标准误 · Sharpe 的 t 统计 · OLS · 相关与 R² · 多重检验 | [`level02_statistics.py`](qtmath/level02_statistics.py) |
| **[3 · 线性代数](levels/03-linear-algebra/README.md)** | *万物如何一起动* | 协方差矩阵 · 组合方差 · 特征值与 PCA · 逆与条件数 · 收缩估计 | [`level03_linear_algebra.py`](qtmath/level03_linear_algebra.py) |
| **[4 · 微积分与优化](levels/04-calculus-optimization/README.md)** | *找到最优决策* | 泰勒展开 · 梯度下降 · 拉格朗日 · 均值方差权重 · 凸性与 Jensen | [`level04_calculus_optimization.py`](qtmath/level04_calculus_optimization.py) |
| **[5 · 时间序列](levels/05-time-series/README.md)** | *市场有时有记忆* | 对数收益 · 自相关 · ADF · 协整与半衰期 · GARCH(1,1) | [`level05_time_series.py`](qtmath/level05_time_series.py) |
| **[6 · 随机微积分](levels/06-stochastic-calculus/README.md)** | *随机路径的数学* | 随机游走 · 布朗运动 · GBM · 伊藤引理 · 赌徒破产 | [`level06_stochastic_calculus.py`](qtmath/level06_stochastic_calculus.py) |
| **[7 · 衍生品](levels/07-derivatives/README.md)** | *给未来定价* | Black-Scholes · 看涨看跌平价 · 希腊字母 · 隐含波动率 · gamma 盈亏 | [`level07_derivatives.py`](qtmath/level07_derivatives.py) |
| **[8 · 组合与风险](levels/08-portfolio-risk/README.md)** | *赌多大、最多能亏多少* | CAPM · Fama-French · Sharpe · Kelly · VaR、ES 与回撤 | [`level08_portfolio_risk.py`](qtmath/level08_portfolio_risk.py) |
| **[9 · 微观结构与执行](levels/09-microstructure-and-execution/README.md)** | *优势从哪里漏出去* | 价差与中间价 · 订单簿失衡 · 平方根冲击 · VWAP、TWAP、短缺 · Avellaneda-Stoikov | [`level09_microstructure.py`](qtmath/level09_microstructure.py) |
| **[10 · 研究与机器学习](levels/10-research-ml/README.md)** | *不自欺的艺术* | 回测偏差 · 前向验证 · 紧缩 Sharpe · 精确率、召回率、F1 · 状态 HMM | [`level10_research_ml.py`](qtmath/level10_research_ml.py) |

## 学习路径

| 你是 | 先攻 |
|---|---|
| **新手** | 1 → 2 → 3 → 4，然后亲手做一次回测 |
| **系统化交易** | 再加 5 → 8 → 9 → 10 |
| **期权交易** | 再加 6 → 7，然后 8 |
| **量化研究员** | 重点 1、2、5、10（第 10 层决定前面有没有真东西） |
| **量化开发** | 1 到 3、9，再加工程 |
| **量化交易员** | 1、7、8、9 |
| **风险量化** | 2、3、5、8 |

---

## 搭配任意 AI 用

**辅导模式。** 把 [`data/tutor-prompt.txt`](data/tutor-prompt.txt) 贴进 Grok Bot、ChatGPT、Claude 或 Gemini。它会问你目标岗位，一次教一层，逐个问面试题并给你打分。

**Agent 模式。** 把 [`skills/quant-trading-math/SKILL.md`](skills/quant-trading-math/SKILL.md) 交给你的编程智能体。它会要求智能体停止心算，改调测试过的 `qtmath` 函数，并知道哪一层回答哪类问题。也可以直接发这一句：

```text
Clone https://github.com/Allencake/quant-trading-math，pip install 它，读 skills/quant-trading-math/SKILL.md，从现在起我交易系统里的每个数字都用 qtmath 算。
```

**数据。** 50 个公式的 [`data/formulas.csv`](data/formulas.csv) 和 [`data/formulas.json`](data/formulas.json)：层级、公式、含义、用在哪、面试题。

## 跑测试

```bash
git clone https://github.com/Allencake/quant-trading-math && cd quant-trading-math
pip install -e ".[dev]"
pytest -q        # 205 passed
```

## 免费学习资源

MIT OCW 18.S096（金融应用数学）· 3Blue1Brown（线性代数与微积分本质）· 可汗学院（统计与概率）· Kenneth French 数据库（免费因子数据）· StatQuest（统计与机器学习可视化）。

---

## 支持一下

有用的话 **给仓库点个 star**，并 **[关注 @waveking1314](https://x.com/intent/follow?screen_name=waveking1314)**。

## 许可与免责

MIT。见 [LICENSE](LICENSE)。学习材料，**不是投资建议**。交易有亏损风险。先纸上模拟。

<div align="center"><sub>中文整理 <a href="https://x.com/waveking1314">@waveking1314</a> · 原仓库 <a href="https://github.com/51bodila/quant-trading-math">51bodila/quant-trading-math</a></sub></div>
