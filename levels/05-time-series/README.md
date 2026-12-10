[首页](../../README.md) · 第 5 层 / 共 10 层

# 第 5 层 · 时间序列

*市场有时有记忆*

业界常用工具：statsmodels, arch

**谁需要：** 系统化交易、配对、波动建模。研究员主攻层之一。

本层代码在 [`qtmath/level05_time_series.py`](../../qtmath/level05_time_series.py)，测试在 [`tests/test_level05.py`](../../tests/test_level05.py)。

---

### 5.1 对数收益

$$
r_t = \ln\!\left(\frac{P_t}{P_{t-1}}\right), \qquad \sigma_{\text{yr}} = \sigma_{\text{day}}\sqrt{252}
$$

**含义。** 可以随时间直接相加的收益。

**用在哪赚钱。** 日波动 1% ≈ 年化 15.9%。

价格从 100 到 110。

1. 简单收益：(110−100)/100 = 10%。
2. 对数收益：ln(110/100) = ln(1.1) ≈ 0.0953 = 9.53%。
3. 多期对数收益可直接相加；简单收益要连乘。

**面试。** 为什么量化更常用对数收益？

<details><summary>显示答案</summary>

可加性：多日对数收益之和 = 区间总对数收益。也更接近正态、对称处理涨跌。从对数收益还原价格用 exp。
</details>

**代码**

```python
from qtmath.level05_time_series import log_returns, annualize_vol

print(log_returns([100, 101]))   # [0.00995033]
print(annualize_vol(0.01))       # 0.15874507866387544
```

---

### 5.2 自相关

$$
\rho_k = \operatorname{Corr}(r_t,\  r_{t-k})
$$

**含义。** 今天对明天有没有信息？

**用在哪赚钱。** 正：动量。负：均值回归。

看收益序列是否「记得」过去。

自相关 ρ_k = Corr(r_t, r_{t−k})。日收益通常 ρ_1 接近 0；波动率和成交量常有明显正自相关。

**面试。** 收益自相关接近 0，是否意味着不能预测？

<details><summary>显示答案</summary>

只说明线性、同尺度的预测很弱。波动、尾部、跨资产关系仍可能可预测。而且微观结构噪声会掩盖很短周期的自相关。
</details>

**代码**

```python
from qtmath.level05_time_series import autocorrelation

x = [1, -1, 1, -1, 1, -1]
print(autocorrelation(x, 1))     # -0.8333333333333334
```

---

### 5.3 平稳性（ADF）

$$
\Delta y_t = \alpha + \gamma\  y_{t-1} + \sum_{i=1}^{p} \phi_i\  \Delta y_{t-i} + \varepsilon_t
$$

**含义。** 拒绝 γ=0，说明序列会回到均值附近。

**用在哪赚钱。** 只有平稳的价差才适合做回归交易。

ADF 检验：序列是否有单位根（非平稳）。

原假设：有单位根。统计量越负、越拒绝非平稳。价格常无法拒绝；收益通常拒绝（平稳）。

**面试。** 价格非平稳、收益平稳，对回测意味着什么？

<details><summary>显示答案</summary>

不要直接对价格做相关/回归当信号，否则容易伪回归。先差分或取收益，再谈预测。协整是「非平稳之间仍有平稳组合」的例外（见 5.4）。
</details>

**代码**

```python
import numpy as np
from qtmath.level05_time_series import adf_test

rng = np.random.default_rng(42)
returns = rng.normal(0, 0.01, 1000)
prices = 100 * np.exp(np.cumsum(returns))
print(adf_test(prices)["stationary_5pct"])    # False
print(adf_test(returns)["stationary_5pct"])   # True
```

---

### 5.4 协整与半衰期

$$
s_t = \ln A_t - \beta \ln B_t, \qquad t_{1/2} = -\frac{\ln 2}{\lambda}
$$

**含义。** 两价格被拴在一起，以及价差合拢有多快。

**用在哪赚钱。** 配对交易。λ=−0.05 → 半衰期约 13.9 天。

两价格协整：价差均值回复，半衰期 10 天。

半衰期 half-life = ln(2) / |κ|，κ 是价差 AR(1) 的回复速度。半衰期 10 天 → 约两周回到一半。

**面试。** 半衰期很长的协整对交易意味着什么？

<details><summary>显示答案</summary>

回复太慢，资金占用久，期间可能结构性断裂。半衰期要和成本、容量、你的持有期匹配；很长就更像「 pen 着等」，不像交易优势。
</details>

**代码**

```python
from qtmath.level05_time_series import half_life

print(half_life(-0.05))          # 13.862943611198904
```

---

### 5.5 GARCH(1,1)

$$
\sigma_t^2 = \omega + \alpha\  \varepsilon_{t-1}^2 + \beta\  \sigma_{t-1}^2, \qquad \bar\sigma^2 = \frac{\omega}{1 - \alpha - \beta}
$$

**含义。** 波动会扎堆：平静接平静，风暴接风暴。

**用在哪赚钱。** 预测波动用来定仓。长期方差 = ω/(1−α−β)。

GARCH(1,1)：今日方差依赖昨日方差与昨日冲击。

σ_t² = ω + α ε_{t−1}² + β σ_{t−1}²。α+β 接近 1 表示波动很持久。大冲击后，条件波动会抬高一段时间。

**面试。** α+β = 0.98 说明什么？

<details><summary>显示答案</summary>

波动冲击衰减很慢：每天只忘掉约 2%。风险预测、仓位缩放必须承认这种持久性；用很长的无条件波动当「今天的风险」会反应太慢或太钝。
</details>

**代码**

```python
from qtmath.level05_time_series import garch_long_run_variance, garch_next_variance

print(garch_long_run_variance(0.00001, 0.08, 0.9))        # 0.0005 (0.00049999...)
print(garch_next_variance(0.00001, 0.08, 0.9, 0.03, 0.0005))  # 0.000532
```

---

## 用 AI 练习

把下面贴进 Grok Bot、ChatGPT、Claude 或 Gemini：

```text
你是我的量化面试教练。按顺序考我第 5 层（时间序列），一次一个公式：
1. 对数收益
2. 自相关
3. ADF
4. 协整与半衰期
5. GARCH(1,1)
对每个公式：用两句白话解释，把赚钱例子里的数字算一遍，再问我面试题并等我回答。打分；我错了就指出漏掉的那一步，再出一道数字不同的同类题。
五个都结束后，给我 5 道小测和一份简短复习清单。这是学习，不是投资建议。
```

[上一层：第 4 层 · 微积分与优化](../04-calculus-optimization/README.md) · [首页](../../README.md) · [下一层：第 6 层 · 随机微积分](../06-stochastic-calculus/README.md)
