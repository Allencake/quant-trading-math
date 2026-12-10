[首页](../../README.md) · 第 2 层 / 共 10 层

# 第 2 层 · 统计

*是真信号，还是噪声？*

业界常用工具：statsmodels, scipy

**谁需要：** 人人都要会判断「是信号还是噪声」。研究员和风险岗尤其重。

本层代码在 [`qtmath/level02_statistics.py`](../../qtmath/level02_statistics.py)，测试在 [`tests/test_level02.py`](../../tests/test_level02.py)。

---

### 2.1 标准误

$$
SE = \frac{\sigma}{\sqrt{n}}
$$

**含义。** 一个平均值有多不确定。

**用在哪赚钱。** 告诉你「平均每笔交易」是不是真的大于零。

100 笔交易，每笔收益标准差 2%，平均收益 0.2%。

1. $SE = 0.02 / \sqrt{100}$
2. $SE = 0.02 / 10 = 0.002$，也就是 0.2%。
3. 平均值（0.2%）距离零只有一个标准误，还不够有说服力。

**面试。** 要把误差减半，需要多少倍数据？

<details><summary>显示答案</summary>

4 倍数据。$SE \propto 1/\sqrt{n}$，所以 $SE/2$ 需要 $\sqrt{n'} = 2\sqrt{n}$，即 $n' = 4n$。σ = 0.02 时：n = 100 得 0.002，n = 400 得 0.001。
</details>

**代码**

```python
from qtmath.level02_statistics import standard_error

print(standard_error(0.02, 100))  # 0.002
print(standard_error(0.02, 400))  # 0.001  (4x data, half the error)
```

---

### 2.2 夏普的 t 统计量

$$
t \approx SR \times \sqrt{T}
$$

**含义。** 收益序列的信噪比（夏普与 T 用同一时间单位）。

**用在哪赚钱。** 月夏普 0.2、共 36 个月 → t=1.2，不显著。

月度 Sharpe 0.2，共 36 个月。

1. $\sqrt{36} = 6$
2. $t = 0.2 \times 6 = 1.2$
3. 常见门槛是 $|t| > 2$。所以 1.2 不够。

**面试。** 年化 Sharpe 1，做了 4 年：t 是多少？

<details><summary>显示答案</summary>

$t = 1 \times \sqrt{4} = 2$。卡在门槛上，谈不上强证据。若 Sharpe 只有 0.5 还想 t = 2，需要 $T = (2/0.5)^2 = 16$ 年。
</details>

**代码**

```python
from qtmath.level02_statistics import sharpe_t_stat

print(sharpe_t_stat(0.2, 36))  # 1.2
print(sharpe_t_stat(1.0, 4))   # 2.0
```

---

### 2.3 普通最小二乘回归

$$
\beta = (X^{\top} X)^{-1} X^{\top} y
$$

**含义。** 最佳线性拟合权重。单变量时：β = Cov(x,y)/Var(x)。

**用在哪赚钱。** 对冲比例、因子暴露、信号权重。

用 x 对冲 y。样本：x = (1,2,3,4,5)，y = (2,3,5,4,6)。

1. 均值：$\bar{x} = 3$，$\bar{y} = 4$。
2. $\sum (x - \bar{x})(y - \bar{y}) = 6$。
3. $\sum (x - \bar{x})^2 = 10$。
4. $\beta = 6 / 10 = 0.6$。对冲 1 单位 y，持有 0.6 单位 x。

**面试。** 普通最小二乘的 β 公式怎么来的？

<details><summary>显示答案</summary>

最小化平方误差 $S(a, b) = \sum (y_i - a - b x_i)^2$。

1. $\partial S / \partial a = 0$ 得 $a = \bar{y} - b \bar{x}$。
2. $\partial S / \partial b = 0$ 得 $\sum x_i (y_i - a - b x_i) = 0$。
3. 代入 a：$\sum (x_i - \bar{x})(y_i - \bar{y}) = b \sum (x_i - \bar{x})^2$。
4. 所以 $b = \mathrm{Cov}(x, y) / \mathrm{Var}(x)$。
</details>

**代码**

```python
from qtmath.level02_statistics import ols_beta_one_variable

x = [1, 2, 3, 4, 5]
y = [2, 4, 5, 4, 5]
print(round(ols_beta_one_variable(x, y), 2))  # 0.6
```

---

### 2.4 相关与判定系数

$$
\rho = \frac{\mathrm{Cov}(X, Y)}{\sigma_X \  \sigma_Y}
\qquad
R^2 = 1 - \frac{SS_{res}}{SS_{tot}}
$$

**含义。** 两列序列贴得多紧，以及模型解释了多少波动。

**用在哪赚钱。** 市场上极小的 R² 也可能是真实可交易的优势。

相关只看直线关系。R² 是回归解释掉的方差比例。

**面试。** 相关为 0，就一定独立吗？

<details><summary>显示答案</summary>

Corr(X, X²) = 0，但它们不独立。

1. $\mathrm{Cov}(X, X^2) = E[X^3] - E[X]\ E[X^2]$。
2. X 关于 0 对称，所以 $E[X] = 0$ 且 $E[X^3] = 0$。
3. 协方差为 0，相关也为 0。
4. 但知道 X 就精确知道 X²。相关只看见直线联系。
</details>

**代码**

```python
import numpy as np
from qtmath.level02_statistics import correlation

x = np.array([-2, -1, 0, 1, 2.0])
print(correlation(x, x**2))  # 0.0
```

---

### 2.5 多重检验

$$
P(\geq 1 \text{ false win}) = 1 - (1 - \alpha)^{N}
$$

**含义。** 想法测得够多，总会有靠运气过关的。

**用在哪赚钱。** 20 次检验、显著性 5%：至少出一个假赢家的概率约 64%。

20 个互不相关的回测，显著性水平 5%。

1. 单次测试不造假阳性的概率：1 − 0.05 = 0.95。
2. 20 次全干净：$0.95^{20} \approx 0.358$。
3. 至少一次假阳性：1 − 0.358 = 0.642，约 64%。

**面试。** 测了很多策略后，最好的那个为什么可疑？

<details><summary>显示答案</summary>

你挑它是因为它是一堆结果里最好的。N 个噪声结果里的最优会系统性偏高，哪怕每个想法都没优势。20 次、5% 水平，期望假阳性 $20 \times 0.05 = 1$ 个。修法：把跑过的测试全数清楚，用更严门槛如 Bonferroni（α/N，这里 0.25%），并在搜索从未碰过的数据上确认。
</details>

**代码**

```python
from qtmath.level02_statistics import prob_at_least_one_false_win

print(round(prob_at_least_one_false_win(20, 0.05), 2))  # 0.64
```

---

## 用 AI 练习

把下面贴进 Grok Bot、ChatGPT、Claude 或 Gemini：

```text
你是我的量化面试教练。按顺序考我第 2 层（统计），一次一个公式：
1. 标准误
2. Sharpe 的 t 统计
3. OLS 回归
4. 相关与 R²
5. 多重检验
对每个公式：用两句白话解释，把赚钱例子里的数字算一遍，再问我面试题并等我回答。打分；我错了就指出漏掉的那一步，再出一道数字不同的同类题。
五个都结束后，给我 5 道小测和一份简短复习清单。这是学习，不是投资建议。
```

[上一层：第 1 层 · 概率](../01-probability/README.md) · [首页](../../README.md) · [下一层：第 3 层 · 线性代数](../03-linear-algebra/README.md)
