[首页](../../README.md) · 第 9 层 / 共 10 层

# 第 9 层 · 微观结构与执行

*优势从哪里漏出去*

业界常用工具：订单簿数据, pandas

**谁需要：** 把纸面优势变成成交后的真钱。开发与交易员都要。

本层代码在 [`qtmath/level09_microstructure.py`](../../qtmath/level09_microstructure.py)，测试在 [`tests/test_level09.py`](../../tests/test_level09.py)。

---

### 9.1 价差与中间价

$$
\text{mid} = \frac{\text{bid} + \text{ask}}{2}, \qquad
\text{spread} = \frac{\text{ask} - \text{bid}}{\text{mid}} \times 10^{4}\ \text{bps}
$$

**含义。** 公允价，以及吃单要付的成本。

**用在哪赚钱。** 来回一趟都要付价差。

买一卖一：100 / 100.2，中间价 100.1，价差 0.2。

中间价 = (买+卖)/2。价差是你吃流动性的即时成本。报价方赚价差，吃单方付价差。

**面试。** 为什么回测必须扣价差？

<details><summary>显示答案</summary>

因为成交不会总在中间价。策略若高频翻转，双边价差会吃掉账面优势。不建模价差的回测，边缘策略会系统性高估。
</details>

**代码**

```python
from qtmath.level09_microstructure import mid_price, spread_bps

print(mid_price(99.98, 100.02))    # 100.0
print(spread_bps(99.98, 100.02))   # 4.0 (bps, up to float rounding)
```

---

### 9.2 订单簿失衡

$$
I = \frac{Q_{\text{bid}}}{Q_{\text{bid}} + Q_{\text{ask}}}, \qquad
P_{w} = \frac{P_{\text{bid}}\  Q_{\text{ask}} + P_{\text{ask}}\  Q_{\text{bid}}}{Q_{\text{bid}} + Q_{\text{ask}}}
$$

**含义。** 哪一边挂单更重。

**用在哪赚钱。** 短期方向信号。加权中间价 = (买价×卖量 + 卖价×买量) / 总量。

订单簿失衡：买量与卖量之差相对总和。

失衡常对极短周期价格变动有预测力，但衰减快，也容易被抢。要连同队列位置和撤单一起看。

**面试。** 失衡预测力为什么通常很短？

<details><summary>显示答案</summary>

因为信息会很快打进价格，且其他人同样盯着。优势窗口可能只有毫秒到秒级；不含延迟与手续费的回测会骗人。
</details>

**代码**

```python
from qtmath.level09_microstructure import book_imbalance, weighted_mid

print(book_imbalance(10, 30))                  # 0.25
print(weighted_mid(99.98, 100.02, 10, 30))     # 99.99
```

---

### 9.3 平方根冲击

$$
\frac{\Delta P}{P} \approx Y \ \sigma \sqrt{\frac{Q}{V}}
$$

**含义。** 大单会推动价格，但冲击小于按比例线性放大。

**用在哪赚钱。** σ=2%，下单量为日成交 1%，Y=1：冲击约 0.2%。

平方根冲击：冲击 ≈ Y σ √(Q/V)。

Q 是你的单量，V 是正常成交量，σ 是波动。下更大单，冲击按平方根变差，不是线性。拆单、延长执行可减冲击。

**面试。** 为什么是平方根而不是线性？

<details><summary>显示答案</summary>

经验规律：流动性随价格深度不均匀，更大的量要挖得更深，但边际冲击递减。线性会高估超大单、低估中等单的真实代价。
</details>

**代码**

```python
from qtmath.level09_microstructure import sqrt_impact

print(sqrt_impact(sigma=0.02, order_size=1, daily_volume=100, y=1.0))  # 0.002
```

---

### 9.4 成交量/时间加权与滑点

$$
\text{VWAP} = \frac{\sum_i p_i q_i}{\sum_i q_i}, \qquad
\text{TWAP} = \frac{1}{n}\sum_{i=1}^{n} p_i
$$

**含义。** 时间加权=按时间等额切；滑点=纸面盈亏 − 真实盈亏。

**用在哪赚钱。** 衡量每笔执行的基准。

VWAP/TWAP：把大单按量或按时间切片。

TWAP 均匀时间切；VWAP 贴合市场量分布。执行短缺 = 成交均价相对决策价/基准价的滑点。

**面试。** VWAP 好就是执行好吗？

<details><summary>显示答案</summary>

不一定。VWAP 是相对基准。市场本身在涨时，你可能「打赢 VWAP」但仍买贵了。还要看短缺、实现短fall 与信息泄露。
</details>

**代码**

```python
from qtmath.level09_microstructure import vwap, twap, implementation_shortfall

print(vwap([100, 101], [10, 30]))                                   # 100.75
print(twap([100, 101]))                                             # 100.5
print(round(implementation_shortfall("buy", 100, [100.1, 100.3], [50, 50]), 6))  # 20.0
```

---

### 9.5 阿维拉内达–斯托伊科夫

$$
r = s - q\ \gamma\ \sigma^{2}\ (T - t), \qquad
\delta_{\text{bid}} + \delta_{\text{ask}} = \gamma\ \sigma^{2}\ (T - t) + \frac{2}{\gamma}\ln\!\left(1 + \frac{\gamma}{k}\right)
$$

**含义。** 价差 = γσ²(T−t) + (2/γ) ln(1+γ/k)。

**用在哪赚钱。** 做市时倾斜报价，好把库存甩出去。

Avellaneda-Stoikov：做市报价围绕保留价格，库存偏移价差。

有库存时，报价向减库存方向倾斜；波动高、风险厌恶高时，价差拉宽。目标是赚价差同时控制库存风险。

**面试。** 库存很大时做市商该怎么做？

<details><summary>显示答案</summary>

把报价移向减仓一侧，甚至暂停加仓方向的报价，必要时主动吃单出清。库存风险会随波动放大，拖着大库存等于暗中赌方向。
</details>

**代码**

```python
from qtmath.level09_microstructure import reservation_price, optimal_spread, as_quotes

print(reservation_price(100, 5, 0.1, 2, 1))        # 98.0
print(round(optimal_spread(0.1, 0.02, 1, 1.5), 4)) # 1.2908
bid, ask = as_quotes(100, 5, 0.1, 2, 1, 1.5)
print(round(bid, 3), round(ask, 3))                # 97.155 98.845 (spread 1.6908 with sigma = 2)
```

---

## 用 AI 练习

把下面贴进 Grok Bot、ChatGPT、Claude 或 Gemini：

```text
你是我的量化面试教练。按顺序考我第 9 层（微观结构与执行），一次一个公式：
1. 价差与中间价
2. 订单簿失衡
3. 平方根冲击
4. VWAP、TWAP、短缺
5. Avellaneda-Stoikov
对每个公式：用两句白话解释，把赚钱例子里的数字算一遍，再问我面试题并等我回答。打分；我错了就指出漏掉的那一步，再出一道数字不同的同类题。
五个都结束后，给我 5 道小测和一份简短复习清单。这是学习，不是投资建议。
```

[上一层：第 8 层 · 组合与风险](../08-portfolio-risk/README.md) · [首页](../../README.md) · [下一层：第 10 层 · 研究与机器学习](../10-research-ml/README.md)
