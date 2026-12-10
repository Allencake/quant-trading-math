[首页](../../README.md) · 第 7 层 / 共 10 层

# 第 7 层 · 衍生品

*给未来定价*

业界常用工具：py_vollib, QuantLib

**谁需要：** 期权交易员、做市、波动率交易。

本层代码在 [`qtmath/level07_derivatives.py`](../../qtmath/level07_derivatives.py)，测试在 [`tests/test_level07.py`](../../tests/test_level07.py)。

---

### 7.1 布莱克–舒尔斯

$$C = S\ N(d_1) - K e^{-rT} N(d_2)$$

**含义。** d₁ = [ln(S/K)+(r+σ²/2)T]/(σ√T)，d₂ = d₁ − σ√T。

**用在哪赚钱。** S=K=100，r=5%，σ=20%，T=1：看涨 ≈ 10.45。

Black-Scholes 看涨：S=100, K=100, r=5%, σ=20%, T=1。

d1、d2 算完后，C = S N(d1) − K e^{−rT} N(d2) ≈ 10.45。这是无分红权的理论价。

**面试。** BS 的关键假设有哪些？

<details><summary>显示答案</summary>

标的服从 GBM、波动率常数、无摩擦无跳、可连续对冲、利率常数等。现实有波动率微笑、跳空和交易成本，所以 BS 是起点不是终点。
</details>

**代码**

```python
from qtmath.level07_derivatives import black_scholes_call

call = black_scholes_call(S=100, K=100, r=0.05, sigma=0.2, T=1)
print(round(call, 2))   # 10.45
```

---

### 7.2 看涨看跌平价

$$C - P = S - K e^{-rT}$$

**含义。** 看涨与看跌被锁在一起。

**用在哪赚钱。** 同上例：看跌 = 10.45 − 100 + 95.12 = 5.57。

看涨看跌平价：C − P = S − K e^{−rT}（欧式、无股息）。

同一执行价：若平价被破坏，可构造静态套利。有股息时把 S 换成折现后的远期因子。

**面试。** 平价被破坏时怎么套利？

<details><summary>显示答案</summary>

若 C−P 高于 S−Ke^{−rT}：卖看涨、买看跌、买标的、借现金（或反向）。持有到到期，各态收益抵消，锁住无风险利润（理想无摩擦世界）。
</details>

**代码**

```python
from qtmath.level07_derivatives import put_from_call, parity_gap

print(round(put_from_call(10.45, S=100, K=100, r=0.05, T=1), 2))        # 5.57
print(round(parity_gap(10.45, 4.57, S=100, K=100, r=0.05, T=1), 2))     # 1.0
```

---

### 7.3 希腊值

$$\Delta = \frac{\partial V}{\partial S}, \quad \Gamma = \frac{\partial^2 V}{\partial S^2}, \quad \Theta = \frac{\partial V}{\partial t}, \quad \nu = \frac{\partial V}{\partial \sigma}$$

**含义。** 价格对各项风险怎么反应。

**用在哪赚钱。** 用它们对冲。上例 Δ = N(d₁) = 0.64。

希腊字母：对参数的敏感度。

Delta≈对冲比率；Gamma=Delta 的变化；Vega 对波动；Theta 对时间；Rho 对利率。做市商靠 Delta 对冲，吃的是波动与 Gamma/Theta 交换。

**面试。** 为什么短久期、平值期权 Gamma 最大？

<details><summary>显示答案</summary>

平值附近 Delta 对 S 最敏感；临近到期时，价格稍微一动就从虚值跳到实值，Delta 陡变，Gamma 冲高。这也是临期风险管理最难的区域。
</details>

**代码**

```python
from qtmath.level07_derivatives import delta, gamma, vega, theta

print(round(delta(100, 100, 0.05, 0.2, 1), 2))   # 0.64
print(round(gamma(100, 100, 0.05, 0.2, 1), 4))   # 0.0188
print(round(vega(100, 100, 0.05, 0.2, 1), 2))    # 37.52 (per 1.00 of vol)
print(round(theta(100, 100, 0.05, 0.2, 1), 2))   # -6.41 (per year)
```

---

### 7.4 隐含波动率

$$\sigma_{\text{imp}} \text{ such that } \mathrm{BS}(\sigma_{\text{imp}}) = \text{market price}$$

**含义。** 市场正在定价进去的波动率。

**用在哪赚钱。** 对比隐含 vs 已实现波动，找贵/便宜的期权。

隐含波动率：让 BS 价等于市价的 σ。

同一标的不同执行价/到期的 IV 形成微笑或偏斜。交易的是 IV，不是历史波动。

**面试。** 为什么会有波动率微笑？

<details><summary>显示答案</summary>

因为真实收益有肥尾、跳空，且需求不对称（如指数看跌保护）。BS 假设常数 σ，市场用更高的 IV 给尾部行权价「补」这些风险。
</details>

**代码**

```python
from qtmath.level07_derivatives import implied_vol

iv = implied_vol(10.45, S=100, K=100, r=0.05, T=1)
print(round(iv, 3))   # 0.2
```

---

### 7.5 伽马盈亏

$$\text{P\&L} \approx \tfrac{1}{2}\ \Gamma\  S^2 \left(\sigma_{\text{realized}}^2 - \sigma_{\text{implied}}^2\right) dt$$

**含义。** 做了德尔塔对冲的期权，已实现波动打赢隐含就赚钱。

**用在哪赚钱。** 波动率交易的核心。

Gamma 盈亏：对冲时随标的波动赚或亏。

长 Gamma 在标的大动时倾向赚钱，但每天付 Theta。短 Gamma 收时间价值，怕缺口。近似：Gamma P&L ≈ ½ Γ (ΔS)²。

**面试。** 长 Gamma 一定赚钱吗？

<details><summary>显示答案</summary>

不一定。要标的实现波动够大，且对冲执行好，才能盖过付出的 Theta 和成本。波动小、磨时间，长 Gamma 会慢亏。
</details>

**代码**

```python
from qtmath.level07_derivatives import gamma, gamma_pnl, breakeven_move

g = gamma(100, 100, 0.05, 0.2, 1)
print(round(gamma_pnl(g, 100, 0.30, 0.20, 1 / 252), 4))   # 0.0186
print(round(breakeven_move(0.20, 100, 1 / 252), 2))       # 1.26
```

---

## 用 AI 练习

把下面贴进 Grok Bot、ChatGPT、Claude 或 Gemini：

```text
你是我的量化面试教练。按顺序考我第 7 层（衍生品），一次一个公式：
1. Black-Scholes
2. 看涨看跌平价
3. 希腊字母
4. 隐含波动率
5. gamma 盈亏
对每个公式：用两句白话解释，把赚钱例子里的数字算一遍，再问我面试题并等我回答。打分；我错了就指出漏掉的那一步，再出一道数字不同的同类题。
五个都结束后，给我 5 道小测和一份简短复习清单。这是学习，不是投资建议。
```

[上一层：第 6 层 · 随机微积分](../06-stochastic-calculus/README.md) · [首页](../../README.md) · [下一层：第 8 层 · 组合与风险](../08-portfolio-risk/README.md)
