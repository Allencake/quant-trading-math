[首页](../../README.md) · 第 8 层 / 共 10 层

# 第 8 层 · 组合与风险

*赌多大、最多能亏多少*

业界常用工具：numpy, cvxpy

**谁需要：** 决定下多大、最多能亏多少。交易员与风险岗核心层。

本层代码在 [`qtmath/level08_portfolio_risk.py`](../../qtmath/level08_portfolio_risk.py)，测试在 [`tests/test_level08.py`](../../tests/test_level08.py)。

---

### 8.1 资本资产定价模型

$$E[R_i] = r_f + \beta_i \left(E[R_m] - r_f\right), \qquad \beta_i = \frac{\mathrm{Cov}(R_i, R_m)}{\mathrm{Var}(R_m)}$$

**含义。** 只因为承担市场风险，你该期望拿到的回报。

**用在哪赚钱。** 把真阿尔法与单纯的市场暴露分开。

CAPM：期望超额收益 = β × 市场超额收益。

β = Cov(r, r_m)/Var(r_m)。高 β 资产在模型里应有更高期望收益；α 是相对 CAPM 的超额。

**面试。** α 和 β 实务上怎么用？

<details><summary>显示答案</summary>

β 解释「跟市场绑多紧」；α 才是你声称的主动收益。先把 β 暴露降下来（或对冲掉），再谈 α 是否经得起成本与多重检验。
</details>

**代码**

```python
from qtmath.level08_portfolio_risk import capm_expected_return, alpha

exp = capm_expected_return(1.5, 0.03, 0.08)
print(round(exp, 4))                         # 0.105
print(round(alpha(0.12, 1.5, 0.03, 0.08), 4))  # 0.015
```

---

### 8.2 法马–弗伦奇三因子

$$R_i - r_f = \alpha + b\ \mathrm{MKT} + s\ \mathrm{SMB} + h\ \mathrm{HML} + \varepsilon$$

**含义。** 市场、规模、价值解释了股票收益的很大部分。

**用在哪赚钱。** 检查你的「阿尔法」是不是只是规模或价值倾斜。

Fama-French：市场之外加规模、价值等因子。

三因子/五因子把收益分解到可复制的风格上。你的「α」可能只是没减干净的 SMB/HML。

**面试。** 为什么多因子模型比单 CAPM 重要？

<details><summary>显示答案</summary>

因为很多表面上的 α，其实是风格暴露。多因子把这些暴露标出来，剩下的才更像真正的特异收益。
</details>

**代码**

```python
from qtmath.level08_portfolio_risk import fama_french_expected_excess

x = fama_french_expected_excess(0.0, 1.0, 0.5, 0.3, 0.06, 0.02, 0.03)
print(round(x, 4))  # 0.079
# With real data: ols_factor_loadings(excess_returns, factors) -> [alpha, b, s, h]
```

---

### 8.3 夏普比率

$$SR = \frac{R - r_f}{\sigma}, \qquad SR_{year} = SR_{day} \times \sqrt{252}$$

**含义。** 单位风险换来的超额收益。

**用在哪赚钱。** 日夏普 0.1 ≈ 年化 1.59。

Sharpe = 超额收益 / 波动。

年化时注意收益与波动同一频率。Sharpe 不区分尾部；高 Sharpe 仍可能有很难看的回撤。

**面试。** Sharpe 1 算好吗？

<details><summary>显示答案</summary>

看策略类型与样本长度。对很多公开策略，1 已经不错；但短样本的 Sharpe 1 可能是运气（见 2.2、10.3）。还要看回撤、容量和成本后的净 Sharpe。
</details>

**代码**

```python
from qtmath.level08_portfolio_risk import annualize_sharpe

print(round(annualize_sharpe(0.1), 2))  # 1.59
# From a return series: sharpe_ratio(daily_returns, rf=0.0)
```

---

### 8.4 凯利公式

$$f^* = \frac{bp - q}{b}, \qquad f^* = \frac{\mu - r}{\sigma^2}$$

**含义。** 最大化长期增长率的下注比例。

**用在哪赚钱。** p=0.55、赔率 1:1：下注 10%。多数老手只下半凯利。

凯利比例 f* = p − (1−p)/b（赔率 b、胜率 p）。

p=0.55、b=1 → f*=0.10。全凯利路径极颠簸；实务常用半凯利或更小。

**面试。** 为什么人们常用半凯利？

<details><summary>显示答案</summary>

因为 p、b 都是估计出来的，估偏时全凯利很容易过度下注。半凯利牺牲一点渐近增长率，换大幅更平滑的路径和更低的破产风险。
</details>

**代码**

```python
from qtmath.level08_portfolio_risk import kelly_bet_fraction

f = kelly_bet_fraction(0.55, 1.0)
print(round(f, 4), round(f / 2, 4))  # 0.1 0.05
# Continuous version: kelly_continuous(mu, rf, sigma)
```

---

### 8.5 风险价值、期望亏空、回撤

$$\mathrm{VaR}_{95} = 1.645\ \sigma V, \qquad \mathrm{ES}_{95} = \frac{\sigma\ \varphi(1.645)}{0.05}\ V$$

**含义。** 糟糕一天的亏损，以及更糟区间的平均亏损。

**用在哪赚钱。** 100 万美元、日波动 2%：VaR 约 3.29 万，ES 约 4.13 万。最大回撤=峰到谷最大跌幅。

参数 VaR：日波动 2%，组合 100 万，95% 一日 VaR。

约 1.65 × 0.02 × 1,000,000 ≈ 32,897。ES（CVaR）看的是超过 VaR 之后的平均损失，比 VaR 更关注尾巴。

**面试。** VaR 的主要缺陷是什么？

<details><summary>显示答案</summary>

它不描述「坏于 VaR」时有多坏；且在组合层面可能不满足次可加性（次可加性风险度量更喜欢 ES）。肥尾下正态 VaR 还会低估。
</details>

**代码**

```python
from qtmath.level08_portfolio_risk import parametric_var, parametric_es, max_drawdown

print(round(parametric_var(0.02, 1_000_000)))  # 32897
print(round(parametric_es(0.02, 1_000_000)))   # 41254
print(round(max_drawdown([100, 120, 90, 110, 80, 130]), 4))  # 0.3333
```

---

## 用 AI 练习

把下面贴进 Grok Bot、ChatGPT、Claude 或 Gemini：

```text
你是我的量化面试教练。按顺序考我第 8 层（组合与风险），一次一个公式：
1. CAPM
2. Fama-French
3. Sharpe
4. Kelly
5. VaR、ES 与回撤
对每个公式：用两句白话解释，把赚钱例子里的数字算一遍，再问我面试题并等我回答。打分；我错了就指出漏掉的那一步，再出一道数字不同的同类题。
五个都结束后，给我 5 道小测和一份简短复习清单。这是学习，不是投资建议。
```

[上一层：第 7 层 · 衍生品](../07-derivatives/README.md) · [首页](../../README.md) · [下一层：第 9 层 · 微观结构与执行](../09-microstructure-and-execution/README.md)
