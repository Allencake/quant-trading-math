[首页](../../README.md) · 第 4 层 / 共 10 层

# 第 4 层 · 微积分与优化

*找到最优决策*

业界常用工具：scipy.optimize, cvxpy

**谁需要：** 定仓、优化、理解凸性。交易和研究都碰得到。

本层代码在 [`qtmath/level04_calculus_optimization.py`](../../qtmath/level04_calculus_optimization.py)，测试在 [`tests/test_level04.py`](../../tests/test_level04.py)。

---

### 4.1 泰勒展开

$$f(x+h) \approx f(x) + f'(x)\ h + \tfrac{1}{2} f''(x)\ h^2$$

**含义。** 在某点附近近似任意光滑函数。

**用在哪赚钱。** 期权盈亏 ≈ Δ·dS + ½Γ·dS² + Θ·dt。

用一阶泰勒近似 √101。

取 f(x)=√x，在 x=100：f=10，f′=1/(2×10)=0.05，h=1。
f(101)≈10+0.05×1=10.05。二阶项 ½×(−1/4000)×1=−0.000125，得 10.049875。真值约 10.0498756。

**面试。** √101 的一阶近似是多少？

<details><summary>显示答案</summary>

大约 10.05。f(x)=√x 在 x=100：f=10，f′=0.05，h=1 → 10 + 0.05 = 10.05。加上二阶修正后约 10.049875。
</details>

**代码**

```python
from qtmath.level04_calculus_optimization import sqrt_taylor, option_pnl_taylor

print(round(sqrt_taylor(101, 10), 2))              # 10.05
print(option_pnl_taylor(0.5, 0.1, -0.02, 2.0, 1))  # 1.18
```

---

### 4.2 梯度下降

$$\theta \leftarrow \theta - \eta\ \nabla L(\theta)$$

**含义。** 沿着误差坡面一步步往下走。

**用在哪赚钱。** 几乎所有机器学习模型都这么训练。

最小化 f(x)=x²，步长 η=0.1，从 x=1 出发。

1. 梯度 f′=2x。在 x=1：梯度 2。
2. 更新：1 − 0.1×2 = 0.8。
3. 再一步：0.8 − 0.1×1.6 = 0.64。
4. 继续会收敛到 0。

**面试。** 步长太大或太小会怎样？

<details><summary>显示答案</summary>

太大：会越过最优点，甚至发散（比如 η=1.1 在 x² 上会来回放大）。太小：收敛极慢，浪费算力。实战用线搜索或自适应步长（Adam 等）。
</details>

**代码**

```python
from qtmath.level04_calculus_optimization import gradient_descent, gd_converges

grad = lambda t: 2 * t                               # L = theta^2
print(gradient_descent(grad, [1.0], 1.5, 5))         # [-32.]  (diverging)
print(gd_converges(1.5, 2.0), gd_converges(0.1, 2.0))  # False True
```

---

### 4.3 拉格朗日乘数

$$\nabla f = \lambda\ \nabla g$$

**含义。** 在约束条件下求最优。

**用在哪赚钱。** 固定风险或预算下最大化收益。

约束优化：最大化收益，权重和为 1。

拉格朗日把约束乘上 λ 加进目标。对权重和 λ 求导，解出最优权重与影子价格 λ。

**面试。** 拉格朗日乘数 λ 在组合里代表什么？

<details><summary>显示答案</summary>

约束变松一点时，目标改善多少——影子价格。权重和为 1 的约束下，λ 是「多 1 块钱预算」能多带来的最优目标值。
</details>

**代码**

```python
from qtmath.level04_calculus_optimization import lagrange_max_product

x, y, best = lagrange_max_product(10)
print(x, y, best)   # 5.0 5.0 25.0
```

---

### 4.4 均值–方差权重

$$w^* = \frac{1}{\gamma}\ \Sigma^{-1}\mu$$

**含义。** 权重随期望收益变大、随风险缩小（马科维茨）。

**用在哪赚钱。** 组合构建的底座。

均值 μ、协方差 Σ、风险厌恶 γ 下的均值方差权重。

无约束时 w* ∝ Σ⁻¹ μ。风险厌恶越大，仓位整体缩小。有权重和为 1 时再用拉格朗日。

**面试。** 为什么实盘很少直接用原始均值方差权重？

<details><summary>显示答案</summary>

因为输入极敏感：μ 和 Σ 估计噪声大，Σ⁻¹ 会放大噪声，得到极端多空。实务上会收缩、加约束、或用风险平价等更稳的规则。
</details>

**代码**

```python
import numpy as np
from qtmath.level04_calculus_optimization import mean_variance_weights

print(mean_variance_weights([0.10], [[0.04]], gamma=2))   # [1.25]
cov = np.array([[0.04, 0.0396], [0.0396, 0.04]])
print(mean_variance_weights([0.10, 0.101], cov).round(2))  # [0.01 2.51]
```

---

### 4.5 凸性与詹森不等式

$$E[f(X)] \ge f(E[X]) \quad \text{for convex } f$$

**含义。** 弯曲函数的平均 ≠ 平均后再套函数。

**用在哪赚钱。** 波动拖累：增长 ≈ 均值 − σ²/2。均值 10%、波动 20% → 约 8%。

Jensen：对凸函数 f，E[f(X)] ≥ f(E[X])。

方差是凸的，所以随机仓位的期望效用/风险往往差于固定在均值的仓位。期权价格也因收益凸性含有波动价值。

**面试。** 凸性如何解释为什么波动有价值？

<details><summary>显示答案</summary>

若收益对标的是凸的（如看涨期权），Jensen 说随机标的下的期望收益 ≥ 标的取均值时的收益。多出来的就是波动带来的价值；波动越大，凸性越值钱。
</details>

**代码**

```python
from qtmath.level04_calculus_optimization import volatility_drag_growth, round_trip_return

print(round(volatility_drag_growth(0.10, 0.20), 2))  # 0.08
print(round(round_trip_return(0.5, -0.5), 2))        # -0.25
```

---

## 用 AI 练习

把下面贴进 Grok Bot、ChatGPT、Claude 或 Gemini：

```text
你是我的量化面试教练。按顺序考我第 4 层（微积分与优化），一次一个公式：
1. 泰勒展开
2. 梯度下降
3. 拉格朗日
4. 均值方差权重
5. 凸性与 Jensen
对每个公式：用两句白话解释，把赚钱例子里的数字算一遍，再问我面试题并等我回答。打分；我错了就指出漏掉的那一步，再出一道数字不同的同类题。
五个都结束后，给我 5 道小测和一份简短复习清单。这是学习，不是投资建议。
```

[上一层：第 3 层 · 线性代数](../03-linear-algebra/README.md) · [首页](../../README.md) · [下一层：第 5 层 · 时间序列](../05-time-series/README.md)
