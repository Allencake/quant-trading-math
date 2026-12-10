[首页](../../README.md) · 第 6 层 / 共 10 层

# 第 6 层 · 随机微积分

*随机路径的数学*

业界常用工具：numpy（蒙特卡洛）

**谁需要：** 期权、衍生品定价、连续时间模型。先有直觉再推公式。

本层代码在 [`qtmath/level06_stochastic_calculus.py`](../../qtmath/level06_stochastic_calculus.py)，测试在 [`tests/test_level06.py`](../../tests/test_level06.py)。

---

### 6.1 随机游走

$$S_t = S_0 + \sum_{i=1}^{t} X_i, \qquad \operatorname{Var}(S_t - S_0) = t\ \sigma^2$$

**含义。** 距离随 √时间增长，不是随时间线性增长。

**用在哪赚钱。** 为什么风险按持有期平方根缩放。

对称随机游走：每步 +1 或 −1，概率各 1/2。

n 步后位置期望为 0，方差为 n，典型偏离约 √n。这是「风险随时间开根号涨」的原型。

**面试。** 为什么随机游走的标准差按 √n 增长？

<details><summary>显示答案</summary>

独立同分布步长方差相加：Var(S_n)=nσ²，所以标准差是 σ√n。价格若近似随机游走，不确定性按时间开根号放大，不是按时间线性放大。
</details>

**代码**

```python
from qtmath.level06_stochastic_calculus import random_walk_typical_distance

print(random_walk_typical_distance(100))  # 10.0
```

---

### 6.2 布朗运动

$$W_t \sim \mathcal{N}(0,\ t), \qquad (dW)^2 = dt$$

**含义。** 连续随机游走，步子彼此独立。

**用在哪赚钱。** 一切连续时间价格模型的积木。

布朗运动 W_t：连续版随机游走。

W_0=0，增量独立，W_t−W_s ~ N(0, t−s)。路径连续但几乎处处不可微；二次变差等于 t。

**面试。** 布朗运动二次变差为什么是 t？

<details><summary>显示答案</summary>

把 [0,t] 切成小段，增量平方和的期望等于各段时间长度之和 = t。极限下二次变差收敛到 t。这也是伊藤公式多出一项的原因。
</details>

**代码**

```python
from qtmath.level06_stochastic_calculus import simulate_brownian_motion, quadratic_variation

w = simulate_brownian_motion(n_steps=100_000, t=1.0, seed=3)[0]
print(round(quadratic_variation(w), 1))  # 1.0  (sum of (dW)^2 is about t)
```

---

### 6.3 几何布朗运动

$$dS = \mu S\ dt + \sigma S\ dW \quad\Longrightarrow\quad S_t = S_0 \exp\!\Big(\big(\mu - \tfrac{\sigma^2}{2}\big)t + \sigma W_t\Big)$$

**含义。** 解：Sₜ = S₀ exp((μ−σ²/2)t + σWₜ)。

**用在哪赚钱。** 标准股价模型，也是蒙特卡洛定价引擎。

几何布朗运动：dS = μS dt + σS dW。

解为 S_t = S_0 exp((μ−σ²/2)t + σW_t)。对数正态；期望 E[S_t]=S_0 e^{μt}。漂移里要减 σ²/2，来自伊藤修正。

**面试。** 为什么 GBM 的指数里是 μ−σ²/2，不是 μ？

<details><summary>显示答案</summary>

因为伊藤引理：对 f=log S，二阶项 −½σ² 来自 (dW)²=dt。若只用普通微积分会漏掉这项，长期中位数和均值会对不上。
</details>

**代码**

```python
from qtmath.level06_stochastic_calculus import gbm_terminal_price, gbm_expected_price

print(round(float(gbm_terminal_price(100, 0.10, 0.20, 1.0, 0.0)), 2))  # 108.33
print(round(gbm_expected_price(100, 0.10, 1.0), 2))                    # 110.52
```

---

### 6.4 伊藤引理

$$df = \Big(f_t + \mu f_x + \tfrac{1}{2}\sigma^2 f_{xx}\Big)\ dt + \sigma f_x\ dW$$

**含义。** 随机过程的链式法则，多一项 ½σ²。

**用在哪赚钱。** 布莱克–舒尔斯怎么推出来的，波动拖累从哪来。

伊藤引理：随机过程上的链式法则。

df = (f_t + μ f_x + ½ σ² f_xx) dt + σ f_x dW。多出的 ½ σ² f_xx dt 就是二次变差贡献。

**面试。** 普通链式法则和伊藤差在哪？

<details><summary>显示答案</summary>

普通法则没有 ½ σ² f_xx dt。布朗运动路径粗糙，(dW)² 不能当 0。漏掉这项会错定价、错漂移。
</details>

**代码**

```python
from qtmath.level06_stochastic_calculus import ito_log_drift, volatility_drag

print(round(ito_log_drift(0.10, 0.20), 4))  # 0.08
print(round(volatility_drag(0.20), 4))      # 0.02
```

---

### 6.5 鞅与赌徒破产

$$E[X_{t+1} \mid \text{now}] = X_t, \qquad P(\text{win}) = \frac{i}{N}$$

**含义。** 公平游戏里，任何下注系统都没有优势。

**用在哪赚钱。** 从 30 开始，公平硬币赌到 100 或 0：赢的概率 30%。

赌徒破产：有限资金、正期望或负期望下的破产概率。

若每局胜率 p、目标资金 N、当前 i，破产概率有闭式。p=1/2 时是线性的；p≠1/2 时是几何比。

**面试。** 即使有正期望，为什么仍可能几乎必然破产？

<details><summary>显示答案</summary>

若下注相对资金过大，波动会在期望发挥作用前把你打到 0。凯利/半凯利就是在正期望下控制破产与增长的折中。
</details>

**代码**

```python
from qtmath.level06_stochastic_calculus import gamblers_ruin_win_probability, doubling_strategy_ruin_probability

print(gamblers_ruin_win_probability(30, 100))                  # 0.3
print(round(doubling_strategy_ruin_probability(1023), 6))      # 0.000977
```

---

## 用 AI 练习

把下面贴进 Grok Bot、ChatGPT、Claude 或 Gemini：

```text
你是我的量化面试教练。按顺序考我第 6 层（随机微积分），一次一个公式：
1. 随机游走
2. 布朗运动
3. GBM
4. 伊藤引理
5. 赌徒破产
对每个公式：用两句白话解释，把赚钱例子里的数字算一遍，再问我面试题并等我回答。打分；我错了就指出漏掉的那一步，再出一道数字不同的同类题。
五个都结束后，给我 5 道小测和一份简短复习清单。这是学习，不是投资建议。
```

[上一层：第 5 层 · 时间序列](../05-time-series/README.md) · [首页](../../README.md) · [下一层：第 7 层 · 衍生品](../07-derivatives/README.md)
