[首页](../../README.md) · 第 3 层 / 共 10 层

# 第 3 层 · 线性代数

*万物如何一起动*

业界常用工具：numpy.linalg, scikit-learn

**谁需要：** 组合、风险、因子、PCA 降维都会用到。开发岗写风控引擎也要。

本层代码在 [`qtmath/level03_linear_algebra.py`](../../qtmath/level03_linear_algebra.py)，测试在 [`tests/test_level03.py`](../../tests/test_level03.py)。

---

### 3.1 协方差矩阵

$$
\Sigma_{ij} = \mathrm{Cov}(r_i, r_j)
$$

**含义。** 每对资产如何一起动的一张表。

**用在哪赚钱。** 一切组合与风险模型的输入。

把收益排成表：一天一行、一资产一列。每列减均值，乘自己的转置，再除以 T−1。

1. 按日×资产排收益表。
2. 每列减去列均值。
3. 表乘自己的转置。
4. 除以 T − 1，得到样本协方差矩阵 Σ。

**面试。** 为什么协方差矩阵必须半正定？

<details><summary>显示答案</summary>

对任意权重 w，wᵀΣw 是组合方差。方差不能为负，所以对所有 w 都有 wᵀΣw ≥ 0，这正是半正定的定义。特征值语言：Σ 的所有特征值 ≥ 0。若某个「协方差矩阵」有负特征值，就能构造出负风险的组合——那不是真协方差。
</details>

**代码**

```python
import numpy as np
from qtmath.level03_linear_algebra import covariance_matrix, is_positive_semidefinite

returns = np.random.default_rng(2).normal(size=(50, 6))   # 50 days, 6 assets
sigma = covariance_matrix(returns)
print(sigma.shape)                    # (6, 6)
print(is_positive_semidefinite(sigma))  # True
```

---

### 3.2 组合方差

$$
\sigma_p^2 = w^\top \Sigma \  w
$$

**含义。** 由权重和 Σ 算出的组合总风险。

**用在哪赚钱。** 两资产各 20% 波动、ρ=0.5、各 50%：组合波动 ≈ 17.3%。

两资产波动都是 20%，相关 0.5，权重 50/50。

1. 协方差：0.5 × 0.20 × 0.20 = 0.02。
2. Σ = [[0.04, 0.02], [0.02, 0.04]]。
3. wᵀΣw = 0.5²×0.04 + 0.5²×0.04 + 2×0.5×0.5×0.02 = 0.03。
4. √0.03 = 0.1732，即 17.3%。

单独各 20% 波动，混在一起变成 17.3%。资产没变，风险降了。

**面试。** 什么时候分散化真的降低风险？

<details><summary>显示答案</summary>

当 ρ < 1。两资产等波动 σ、权重 50/50：组合波动 = σ × √((1+ρ)/2)。ρ = 1 时就是 σ，没好处；ρ = 0.5 时是 0.866σ；ρ = 0 时是 0.707σ；ρ = −1 时是 0。交叉项 2 w₁ w₂ ρ σ₁ σ₂ 是相关唯一入口，ρ 低于 1 就会让总和小于波动的加权平均。
</details>

**代码**

```python
from qtmath.level03_linear_algebra import covariance_from_vols_corr, portfolio_volatility

sigma = covariance_from_vols_corr([0.2, 0.2], [[1, 0.5], [0.5, 1]])
vol = portfolio_volatility([0.5, 0.5], sigma)
print(round(vol, 3))   # 0.173
```

---

### 3.3 特征值与主成分

$$
\Sigma = Q \Lambda Q^\top, \qquad \text{share}_k = \frac{\lambda_k}{\sum_i \lambda_i}
$$

**含义。** 从很多序列里找出少数隐藏驱动因素。

**用在哪赚钱。** 股票第一主成分大致是市场；收益率曲线：水平、斜率、曲率。

10 只股票，两两相关都是 0.5。

1. 最大特征值 λ₁ = 1 + (10 − 1) × 0.5 = 5.5。
2. 全部特征值之和等于迹，是 10。
3. 占比 = 5.5 / 10 = 55%。
4. 对应特征向量对每只股票权重相同，这就是「市场」。

**面试。** 股票宇宙的第一主成分意味着什么？

<details><summary>显示答案</summary>

它是股票一起动得最猛的那个方向。股票宇宙里载荷通常同号，所以近似等权篮子：市场因子。占比是总方差里被这一个「市场」数字解释掉的比例。10 只、ρ = 0.5 时是 5.5/10 = 55%。后面的成分是离散、行业、风格，且与第一主成分正交。
</details>

**代码**

```python
import numpy as np
from qtmath.level03_linear_algebra import pca_components

n = 10
corr = np.full((n, n), 0.5) + 0.5 * np.eye(n)
shares, loadings = pca_components(corr, k=1)
print(round(float(shares[0]), 2))   # 0.55
```

---

### 3.4 逆矩阵与条件数

$$
\kappa = \frac{\lambda_{\max}}{\lambda_{\min}}
$$

**含义。** κ 很大时，Σ⁻¹ 会把小误差放大爆炸。

**用在哪赚钱。** 原始优化器权重在噪声数据上为什么炸掉。

两资产相关 0.99、方差都是 1。

1. 特征值：1 + 0.99 = 1.99，以及 1 − 0.99 = 0.01。
2. 条件数 κ = 1.99 / 0.01 = 199。
3. 输入里 1% 的误差，权重里可以放大到约 199%。

**面试。** 为什么样本协方差在资产很多时几乎不可逆？

<details><summary>显示答案</summary>

N = 500、T = 250 天时，样本 Σ 的秩最多 T−1 = 249，至少 251 个特征值为 0，κ 无穷大，Σ 不可逆。即使 T 略大于 N，最小特征值也又小又噪，κ 仍然巨大。优化器要用 Σ⁻¹，会在纯噪声方向上开出很大多空仓。修法：更多数据、更少资产、因子模型，或收缩估计（3.5）。
</details>

**代码**

```python
from qtmath.level03_linear_algebra import condition_number, min_variance_weights

sigma = [[1, 0.99], [0.99, 1]]
print(round(condition_number(sigma), 1))   # 199.0

nasty = [[0.04, 0.0419], [0.0419, 0.0441]]
print(min_variance_weights(nasty).round(1))  # [ 7.3 -6.3]
```

---

### 3.5 收缩估计

$$
\hat{\Sigma} = \delta F + (1 - \delta) S
$$

**含义。** 把噪声大的样本矩阵 S 与简单目标 F 混合（勒杜瓦–沃尔夫）。

**用在哪赚钱。** 更稳的权重和风险估计。

S = [[1, 0.8], [0.8, 1]]，目标 F = 单位阵，δ = 0.5。

1. 0.5 × F = [[0.5, 0], [0, 0.5]]。
2. 0.5 × S = [[0.5, 0.4], [0.4, 0.5]]。
3. 相加 = [[1, 0.4], [0.4, 1]]。相关从 0.8 收到 0.4。

**面试。** 为什么要把样本协方差往目标上收缩？

<details><summary>显示答案</summary>

样本矩阵 S 无偏：平均等于真值。但数据少时方差大，样本之间跳来跳去，极端特征值过于极端。目标 F 有偏（忽略真实结构），但几乎没方差。掺在一起：牺牲一点偏差，换掉大量方差。选好的 δ 会让总误差（偏差平方 + 方差）下降。Ledoit-Wolf 用数据选 δ：噪声越大、收缩越多。
</details>

**代码**

```python
import numpy as np
from qtmath.level03_linear_algebra import shrink_covariance

S = np.array([[1.0, 0.8], [0.8, 1.0]])
F = np.eye(2)
print(shrink_covariance(S, F, 0.5))
# [[1.  0.4]
#  [0.4 1. ]]
```

---

## 用 AI 练习

把下面贴进 Grok Bot、ChatGPT、Claude 或 Gemini：

```text
你是我的量化面试教练。按顺序考我第 3 层（线性代数），一次一个公式：
1. 协方差矩阵
2. 组合方差
3. 特征值与 PCA
4. 逆与条件数
5. 收缩估计
对每个公式：用两句白话解释，把赚钱例子里的数字算一遍，再问我面试题并等我回答。打分；我错了就指出漏掉的那一步，再出一道数字不同的同类题。
五个都结束后，给我 5 道小测和一份简短复习清单。这是学习，不是投资建议。
```

[上一层：第 2 层 · 统计](../02-statistics/README.md) · [首页](../../README.md) · [下一层：第 4 层 · 微积分与优化](../04-calculus-optimization/README.md)
