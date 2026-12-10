[首页](../../README.md) · 第 1 层 / 共 10 层

# 第 1 层 · 概率

*不确定性的语言*

业界常用工具：numpy, scipy.stats

**谁需要：** 量化研究员（1、2、5、10）、量化开发（1–3、9）、量化交易员（1、7、8、9）、风险量化（2、3、5、8）。人人都从这里开始。

本层代码在 [`qtmath/level01_probability.py`](../../qtmath/level01_probability.py)，测试在 [`tests/test_level01.py`](../../tests/test_level01.py)。

---

### 1.1 贝叶斯法则

$$P(A \mid B) = \frac{P(B \mid A)\ P(A)}{P(B)}$$

**含义。** 有新证据时，更新你的信念。

**用在哪赚钱。** 新闻出来后，更新「市场状态已经切换」的概率。

情景切换先验 10%。坏消息在真切换时出现概率 80%，没切换时 20%。

1. 切换且出消息：0.8 × 0.10 = 0.08。
2. 没切换且出消息：0.2 × 0.90 = 0.18。
3. 出消息总概率：0.08 + 0.18 = 0.26。
4. 新信念：0.08 / 0.26 = 0.31。从 10% 升到 31%。

**面试。** 检测准确率 99%，患病率 1%。你测阳性。患病概率是多少？

<details><summary>显示答案</summary>

按 1 万人算。
1. 患者：1% = 100 人，检出 99% → 99 真阳性。
2. 健康：9900 人，误检 1% → 99 假阳性。
3. 阳性合计：99 + 99 = 198。
4. P(患病|阳性) = 99 / 198 = **50%**。

公式同理：0.99 × 0.01 / (0.99 × 0.01 + 0.01 × 0.99) = 0.0099 / 0.0198 = 0.5。
</details>

**代码**

```python
from qtmath.level01_probability import bayes_posterior

print(bayes_posterior(prior=0.01, p_pos_given_a=0.99, p_pos_given_not_a=0.01))
# 0.5
print(round(bayes_posterior(0.10, 0.80, 0.20), 2))
# 0.31
```

---

### 1.2 期望的线性性

$$E[X + Y] = E[X] + E[Y]$$

**含义。** 和的平均值 = 平均值的和，即使彼此相关也成立。

**用在哪赚钱。** 整本书的期望盈亏 = 每个仓位期望盈亏之和。

一本书持有 1 手 A（期望盈亏 100）和 2 手 B（每手期望 50）。

1. A：1 × 100 = 100。
2. B：2 × 50 = 100。
3. 整本：100 + 100 = 200。
4. A、B 是否同涨同跌无所谓。平均值之和仍是和的平均值。

**面试。** n 张牌随机洗。期望有多少张落在自己原来的位置？

<details><summary>显示答案</summary>

1. 给每张牌一个指示变量：在原位为 1，否则为 0。
2. 每张牌落在原位的概率是 1/n，期望也是 1/n。
3. 指示变量彼此相关，但线性性不管这个。
4. n 张牌加总：n × 1/n = **1**。对任意 n 成立。
</details>

**代码**

```python
from qtmath.level01_probability import expected_fixed_points, expected_portfolio_pnl

print(expected_fixed_points(52))
# 1.0
print(expected_portfolio_pnl([1, 2], [100.0, 50.0]))
# 200.0
```

---

### 1.3 方差

$$\mathrm{Var}(X) = E[X^2] - \left(E[X]\right)^2$$

**含义。** 结果在平均值周围散开有多宽。

**用在哪赚钱。** Var(X+Y)=VarX+VarY+2Cov(X,Y)，这就是分散化为什么有效。

两资产，各自方差 0.04（波动 20%），协方差 0.02（相关 0.5）。各持一半。

1. 直接相加的方差：0.04 + 0.04 + 2 × 0.02 = 0.12。
2. 各一半：权重平方 0.25，方差变成 0.25 × 0.12 = 0.03。
3. 组合波动 √0.03 = 17.3%，低于单独 20%。
4. 若协方差为 0，组合波动约 14.1%。相关越低，分散化越省。

**面试。** 一颗公平骰子一次投掷的方差是多少？

<details><summary>显示答案</summary>

1. E[X] = (1+2+3+4+5+6)/6 = 3.5。
2. E[X²] = (1+4+9+16+25+36)/6 = 91/6 ≈ 15.1667。
3. Var = 91/6 − 3.5² = **35/12 ≈ 2.92**。
</details>

**代码**

```python
from qtmath.level01_probability import variance, variance_of_sum

print(round(variance([1, 2, 3, 4, 5, 6]), 2))
# 2.92
print(round((0.25 * variance_of_sum(0.04, 0.04, 0.02)) ** 0.5, 3))
# 0.173
```

---

### 1.4 全期望公式

$$E[X] = E\big[\ E[X \mid Y]\ \big] = \sum_y P(Y=y)\ E[X \mid Y=y]$$

**含义。** 按各情景发生的概率，对情景内平均值再取平均。

**用在哪赚钱。** 按各市场状态下的回报加权，给一笔交易定价。

一笔交易：平静市（70%）赚 10，压力市（30%）亏 20。

1. 平静：0.7 × 10 = 7。
2. 压力：0.3 × (−20) = −6。
3. 期望收益：7 − 6 = 1。

**面试。** 掷骰子直到第一次出 6，期望要掷几次？

<details><summary>显示答案</summary>

设期望次数为 E，对第一次投掷条件化。
1. 概率 1/6 出 6，用了 1 次。
2. 概率 5/6 没出，用了 1 次后重来：1 + E。
3. E = 1/6 × 1 + 5/6 × (1 + E) = 1 + 5/6 E。
4. 所以 E/6 = 1，E = **6**。一般是 1/p。
</details>

**代码**

```python
from qtmath.level01_probability import expected_trials_until_success, total_expectation

print(expected_trials_until_success(1 / 6))
# 6.0
print(total_expectation([0.7, 0.3], [10, -20]))
# 1.0
```

---

### 1.5 关键分布

$$\text{Geometric: } E = \frac{1}{p} \qquad \text{Poisson: } P(k) = \frac{\lambda^k e^{-\lambda}}{k!} \qquad \text{Normal: } 68\% \ /\  95\% \ /\  99.7\%$$

**含义。** 随机性通常长什么样。

**用在哪赚钱。** 泊松描述订单到达；正态描述收益，但真实收益尾更肥。

订单平均每秒到 3 笔（泊松，λ = 3）。

1. 恰好 2 笔：3² × e⁻³ / 2 = 9 × 0.0498 / 2 = 0.224。
2. 至多 2 笔：P(0)+P(1)+P(2) ≈ 0.0498 + 0.1494 + 0.2240 = 0.423。
3. 收益的正态说 99.7% 日子落在 3 个标准差内。真实市场比正态更常破这个。

**面试。** 期望掷多少次才能见到骰子全部 6 个面？

<details><summary>显示答案</summary>

收集者问题。按「新面」一段段等。
1. 第一个新面：p = 6/6，等 1 次。
2. 第二个：p = 5/6，等 6/5 = 1.2。
3. 第三 1.5，第四 2，第五 3，第六 6。
4. 合计：1 + 1.2 + 1.5 + 2 + 3 + 6 = **14.7**。等于 6 × (1+1/2+…+1/6)。
</details>

**代码**

```python
from qtmath.level01_probability import coupon_collector_expectation, poisson_pmf, normal_coverage

print(round(coupon_collector_expectation(6), 1))
# 14.7
print(round(poisson_pmf(2, 3.0), 3), [round(normal_coverage(k), 3) for k in (1, 2, 3)])
# 0.224 [0.683, 0.954, 0.997]
```

---

## 用 AI 练习

把下面贴进 Grok Bot、ChatGPT、Claude 或 Gemini：

```text
你是我的量化面试教练。按顺序考我第 1 层（概率），一次一个公式：
1. 贝叶斯法则
2. 期望的线性性
3. 方差
4. 全期望公式
5. 关键分布（几何、泊松、正态、收集者）
对每个公式：用两句白话解释，把赚钱例子里的数字算一遍，再问我面试题并等我回答。打分；我错了就指出漏掉的那一步，再出一道数字不同的同类题。
五个都结束后，给我 5 道小测和一份简短复习清单。这是学习，不是投资建议。
```

[首页](../../README.md) · [下一层：第 2 层 · 统计](../02-statistics/README.md)
