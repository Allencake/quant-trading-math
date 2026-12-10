[首页](../../README.md) · 第 10 层 / 共 10 层

# 第 10 层 · 研究与机器学习

*不自欺的艺术*

业界常用工具：scikit-learn, xgboost, hmmlearn

**谁需要：** 研究员主攻。第 10 层是过滤器：前面 1–9 做出的结果，哪些是真的。

本层代码在 [`qtmath/level10_research_ml.py`](../../qtmath/level10_research_ml.py)，测试在 [`tests/test_level10.py`](../../tests/test_level10.py)。

---

### 10.1 回测偏差

$$
\text{signal at } t \;\rightarrow\; \text{trade at } t+1
$$

**含义。** 前视偏差、幸存者偏差、数据挖掘、漏掉成本。

**用在哪赚钱。** 多数假回测背后的四种泄漏。

同一根 K 线的收益当信号、又在同一根成交：典型前瞻。

1. 同 bar 成交（前瞻）：噪声上平均每 bar +0.8%。
2. 下一根成交（诚实）：约 −0.01%。
3. 优势从来不存在，是前瞻造成的。

另外还有：存活者偏差、数据窥探、漏掉成本。

**面试。** 说出回测会撒谎的三种方式。

<details><summary>显示答案</summary>

1. 前瞻偏差：用了决策时还没有的信息。修法：t 时刻信号，t+1 成交。
2. 存活者偏差：样本只留活下来的资产，退市输家消失。
3. 数据窥探：试了很多想法只留最好的（见 10.3）。
4. 漏掉成本：价差、手续费、冲击全没扣。
</details>

**代码**

```python
import numpy as np
from qtmath.level10_research_ml import strategy_returns, survivorship_bias

r = np.random.default_rng(1).normal(0, 0.01, 5000)
sig = np.sign(r)                                    # peeks at the same bar
print(round(strategy_returns(sig, r, lag=0).mean(), 4))   # 0.008   (fake)
print(round(strategy_returns(sig, r, lag=1).mean(), 4))   # -0.0001 (honest)
print(survivorship_bias([0.10, 0.06, -0.50, -0.30], [True, True, False, False]))  # 0.24
```

---

### 10.2 滚动向前验证

$$
\text{train [past]} \;\rightarrow\; \text{test [next block]} \;\rightarrow\; \text{roll}
$$

**含义。** 永远在模型没见过的数据上测。清洗重叠标签。

**用在哪赚钱。** 样本外表现唯一诚实的估计。

10 个样本，训练窗 5、测试窗 2、purge 1。

1. Fold 1：训练 0–3（4 被 purge），测试 5–6。
2. 前滚 2。Fold 2：训练 2–5（6 被 purge），测试 7–8。
3. purge 去掉标签伸进测试区的训练样本。

**面试。** 为什么时间序列不能用打乱的 k 折？

<details><summary>显示答案</summary>

打乱会把未来行混进训练集，模型等于偷看了测试之后的数据。收益和标签还在时间上重叠、自相关，测试行在训练里几乎有近亲。分数虚高，实盘对不上。应用前向切分，purge 重叠标签，必要时加 embargo。
</details>

**代码**

```python
from qtmath.level10_research_ml import walk_forward_splits

for train, test in walk_forward_splits(10, 5, 2, purge=1):
    print(train.tolist(), test.tolist())
# [0, 1, 2, 3] [5, 6]
# [2, 3, 4, 5] [7, 8]
```

---

### 10.3 紧缩夏普

$$
SR_0 = \sigma(SR)\left[(1-\gamma)\ \Phi^{-1}\!\left(1-\frac{1}{N}\right) + \gamma\ \Phi^{-1}\!\left(1-\frac{1}{Ne}\right)\right]
$$

**含义。** N 个一文不值的尝试里，最幸运那个会亮出的夏普。

**用在哪赚钱。** N=50、σ(SR)=0.5：你必须打过 1.14。

N=50，σ(SR)=0.5 时的运气线。

1. Φ⁻¹(1−1/50)=Φ⁻¹(0.98)=2.054
2. Φ⁻¹(1−1/(50e))=Φ⁻¹(0.99264)=2.439
3. SR₀=0.5×[(1−0.5772)×2.054 + 0.5772×2.439]=1.14

50 次里最好的 Sharpe=1.0 仍低于运气线，不能当优势。

**面试。** 测了 100 个策略，最好的那个是真的吗？

<details><summary>显示答案</summary>

不能只看原始 Sharpe。N=100、σ(SR)=0.5 时，纯运气也期望最好约 1.27。只有明显超过这条线才开始像真的，然后再要紧缩 Sharpe 概率、前向验证，以及你试过（含扔掉的）想法的诚实计数。
</details>

**代码**

```python
from qtmath.level10_research_ml import expected_max_sharpe, deflated_sharpe_ratio

print(round(expected_max_sharpe(50, 0.5), 2))    # 1.14
print(round(expected_max_sharpe(100, 0.5), 2))   # 1.27
# probability the best of 100 tries is real, if its per-period Sharpe is 0.3 over 250 bars
print(round(deflated_sharpe_ratio(0.3, 100, 0.1, 250), 3))  # 0.766
```

---

### 10.4 精确率、召回率、F1

$$
P = \frac{TP}{TP+FP}, \qquad R = \frac{TP}{TP+FN}, \qquad F_1 = \frac{2PR}{P+R}
$$

**含义。** 你说「是」时有多准，以及真赢家抓到多少。

**用在哪赚钱。** 用来评判「接还是跳过」的元标签过滤器。

过滤器说「做」10 次，对 8 次（TP=8, FP=2）；总共 16 个真机会，漏了 8 个（FN=8）。

1. P = 8/(8+2)=0.8
2. R = 8/(8+8)=0.5
3. F1 = 2×0.8×0.5 / 1.3 = 0.615

**面试。** 准确率 99%，模型为什么可能仍然没用？

<details><summary>显示答案</summary>

类别极不均衡。若只有 1% 的 bar 是真机会，永远说「不做」也有 99% 准确率，但一个也抓不到：召回率=0，F1=0。准确率奖励多数类。应看精确率、召回率、F1，以及每笔实际利润。
</details>

**代码**

```python
from qtmath.level10_research_ml import f1_score, classification_metrics

print(round(f1_score(8, 2, 8), 3))   # 0.615
m = classification_metrics([1] + [0] * 99, [0] * 100)
print(m["accuracy"], m["recall"])    # 0.99 0.0
```

---

### 10.5 状态模型（隐马尔可夫）

$$
P(s_t \mid s_{t-1}) = A, \qquad A_{ij} = P(s_t = j \mid s_{t-1} = i)
$$

**含义。** 隐藏的市场状态，从收益里推断出来。

**用在哪赚钱。** 按状态开关策略。

转移矩阵 A=[[0.9,0.1],[0.2,0.8]]。

1. 状态 1 期望停留 1/(1−0.9)=10 根；状态 2：1/(1−0.8)=5 根。
2. 长期占比 π=(2/3, 1/3)，因为 πA=π。
3. 每个新收益用贝叶斯更新状态概率（第 1 层）。

**面试。** 给状态打标签时如何避免前瞻？

<details><summary>显示答案</summary>

用滤波概率 P(状态 t | 收益到 t 为止)，不要用平滑或 Viterbi 全样本标签——那些已经「看见」未来。HMM 参数只在交易期之前的数据上拟合（滚动/扩展窗），并且标签延后一根再交易。
</details>

**代码**

```python
from qtmath.level10_research_ml import stationary_distribution, expected_duration, hmm_filter

A = [[0.9, 0.1], [0.2, 0.8]]
print(stationary_distribution(A).round(3))   # [0.667 0.333]
print(expected_duration(A).round(1))         # [10.  5.]
p = hmm_filter([0.01, -0.05], [[0.9, 0.1], [0.1, 0.9]], [0.01, -0.04], [0.01, 0.03])
print(p.round(3))                            # [[0.923 0.077] [0.    1.   ]]
```

---

## 用 AI 练习

把下面贴进 Grok Bot、ChatGPT、Claude 或 Gemini：

```text
你是我的量化面试教练。按顺序考我第 10 层（研究与机器学习），一次一个公式：
1. 回测偏差
2. 前向验证
3. 紧缩 Sharpe
4. 精确率、召回率、F1
5. 状态模型（HMM）
对每个公式：用两句白话解释，把赚钱例子里的数字算一遍，再问我面试题并等我回答。打分；我错了就指出漏掉的那一步，再出一道数字不同的同类题。
五个都结束后，给我 5 道小测和一份简短复习清单。这是学习，不是投资建议。
```

[上一层：第 9 层 · 微观结构与执行](../09-microstructure-and-execution/README.md) · [首页](../../README.md)
