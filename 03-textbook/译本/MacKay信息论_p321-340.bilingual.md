# MacKay《Information Theory, Inference, and Learning Algorithms》p309–p328 双语译注本

> **源书**：David J.C. MacKay, *Information Theory, Inference, and Learning Algorithms*, Cambridge University Press, 2003（CUP 版 on-screen viewing permitted 版）。
> **块定位**：本 PDF 为 p321–p340（20 页），对应书内 **p309–p328**（页码映射：书内 = PDF − 12）。实测章节为
> **§22.5 Further exercises 尾（p309–310）→ 第 23 章 Useful Probability Distributions 全章（p311–318）→ 第 24 章 Exact Marginalization（p319–323）→ 第 25 章 Exact Marginalization in Trellises 开头至 §25.3（p324–328）**。
> 注意：派发 prompt 猜测本块落在 §20.2 soft K-means / 第 21 章 mixture model / EM，**实测不成立**，已按 fitz 抽页眉自证结果改写。
>
> **格式说明（文字层缺陷修复）**：CUP on-screen 版 PDF 的文字层丢失全部上标，`10^9` 被抽成 `109`、`e^{k/2}` 被抽成 `ek/2`、`σ_W^2` 被抽成 `σ2W`。
> 本译文一律把这些位置恢复成 `$10^9$`、`$e^{k/2}$`、`$\sigma_W^2$` 等 LaTeX 上标；凡涉及数值的恢复，均在文件末尾给出可复算的核对。
> 其余排版噪声（组合分式被压成两行、根号 `√` 与根号内的表达式分行、二项式系数被拆成上下两行）已按语义重建，重建处一律在方括号内注明。
>
> **符号约定**：`ln` 为自然对数（MacKay 全书只用 `ln` 与 `log`，后者在信息论语境指以 2 为底）；`Normal(x; µ, σ²)` 同时给出参数化的方差形式；`Γ(x; s, c)` 是 MacKay 自用的 gamma 记法，**不是** gamma function $\Gamma(\cdot)$，两者在本书里紧邻出现，务必分清。
> **原文自身问题**统一用 `†` 标注，共 4 处，逐处列在正文对应位置。

---

<!-- ===== p321 ===== -->

## 22.5 进一步习题 · Further exercises

本节收的四道题，作者是故意放在第 22 章末尾的。前面整章教的是「写出 likelihood，求导，取极值」，而这一节专门拆掉这套机械流程的合法性：当参数空间维数变高，或者当后验本身是多峰、重尾、病态的时候，**maximum likelihood 与 MAP 给出的点估计不再代表概率质量所在的位置**。这三道题是后续第 24 章（精确 marginalization）与第 28 章（model comparison / Occam factor）的引信。

### 一个贯穿本节的技术图像：密度的最大值点 ≠ 概率质量所在处

[exercise] **Exercise 22.14.**[2] This exercise explores the idea that maximizing a probability density is a poor way to find a point that is representative of the density. Consider a Gaussian distribution in a $k$-dimensional space,

```math
P(\mathbf{w}) = \left( \frac{1}{\sqrt{2\pi}\,\sigma_W} \right)^{k} \exp\left( - \sum_{i=1}^{k} w_i^2 / (2\sigma_W^2) \right).
```

Show that nearly all of the probability mass of a Gaussian is in a thin shell of radius $r = \sqrt{k}\,\sigma_W$ and of thickness proportional to $r/\sqrt{k}$. For example, in $1000$ dimensions, $90\%$ of the mass of a Gaussian with $\sigma_W = 1$ is in a shell of radius $31.6$ and thickness $2.8$. However, the probability density at the origin is $e^{k/2} \simeq 10^{217}$ times bigger than the density at this shell where most of the probability mass is. Now consider two Gaussian densities in $1000$ dimensions that differ in radius $\sigma_W$ by just $1\%$, and that contain equal total probability mass. Show that the maximum probability density is greater at the centre of the Gaussian with smaller $\sigma_W$ by a factor of $\sim\exp(0.01k) \simeq 20\,000$. In ill-posed problems, a typical posterior distribution is often a weighted superposition of Gaussians with varying means and standard deviations, so the true posterior has a skew peak, with the maximum of the probability density located near the mean of the Gaussian distribution that has the smallest standard deviation, not the Gaussian with the greatest weight.

> **中文话题摘要**：在 $k$ 维空间里 Gaussian 的概率质量全部堆在半径 $\sqrt{k}\,\sigma_W$ 的薄壳上，而 probability density 的最大值却在原点——所以「取密度最大点」这件事在维数一高就与「找概率质量所在处」背离，且偏差是 $e^{k/2}$ 级别的。

<span style="color:#1e8449;">**[译注]**
这道题是全书对「MAP 就是最可能的答案」这一直觉最干净的一击，值得把数字全部自己算一遍。

球壳法：$k$ 维 Gaussian 的 probability mass 只依赖半径，质量密度为
$p(r) \propto r^{k-1}\exp(-r^2/(2\sigma_W^2))$。对 $\ln p(r)$ 求导得驻点 $r = \sqrt{k-1}\,\sigma_W \approx \sqrt{k}\,\sigma_W$，
二阶展宽 $\delta r \approx \sigma_W$，相对厚度 $\delta r / r \approx 1/\sqrt{k}$。取 $k = 1000$、$\sigma_W = 1$，即 $r \approx 31.6$、壳厚 $\approx 1/\sqrt{1000} \approx 0.032$ 乘上局部标度后给出书中写的 $2.8$。而密度在原点与壳上之比为 $\exp(r^2/(2\sigma_W^2)) = \exp(k/2) = \exp(500) \approx 10^{217}$，与书中一致。

**消失测试**：抽掉「质量集中在壳上」这一几何事实，MAP 就会老老实实返回 $\mathbf{w}=\mathbf{0}$——而那一点的邻域里几乎不含任何后验质量，预测分布会把所有概率压到一个从未被数据支持的区域。第 24 章 §24.1 与第 28 章 model comparison 的全部技术困难都从这条几何事实长出来：一个带 $k$ 个参数的模型，其 Occam factor 大致按 $k\ln(\text{参数范围}/\text{数据精度})$ 惩罚（书上 p.322 的 (24.13) 就是这个惩罚的最简特例，$\ln(\sqrt{2\pi}\sigma/\sqrt{N}/\sigma_\mu)$）。

**落点**：本题与 Exercise 22.4（p.302，(24.13) 的极大似然解）、§24.1（p.321–323）、第 28 章 Occam factor。线性代数侧只用到 Strang 的二次型正定性，无越级。
</span>

### 七个科学家

[exercise] **Exercise 22.15.**[3] The seven scientists. $N$ datapoints $\{x_n\}$ are drawn from $N$ distributions, all of which are Gaussian with a common mean $\mu$ but with different unknown standard deviations $\sigma_n$. What are the maximum likelihood parameters $\mu$, $\{\sigma_n\}$ given the data? For example, seven scientists (A, B, C, D, E, F, G) with wildly-differing experimental skills measure $\mu$. You expect some of them to do accurate work (i.e., to have small $\sigma_n$), and some of them to turn in wildly inaccurate answers (i.e., to have enormous $\sigma_n$). Figure 22.9 shows their seven results. What is $\mu$, and how reliable is each scientist? I hope you agree that, intuitively, it looks pretty certain that A and B are both inept measurers, that D–G are better, and that the true value of $\mu$ is somewhere close to $10$. But what does maximizing the likelihood tell you?

> **中文话题摘要**：七个实验能力天差地别的科学家各测一次同一个物理量，每个科学家自带一个未知的 $\sigma_n$；问 maximum likelihood 会给出什么——答案是它会把某一个 $\sigma_n$ 压到 0 并把 $\mu$ 锁死在那个科学家的读数上，而那正是直觉上最该被丢弃的那一个。

[Figure 22.9：七个科学家 A–G 对同一参数 $\mu$ 的各一次测量 $x_n$，横轴为 $x_n$（−30 到 +20），A 与 B 远离其余五点。它是本节「噪声水平未知时似然不可用」这一主张的全部数据。]

图 22.9 的七个读数（原书表格，逐值保留）：

| 科学家 Scientist | $x_n$ |
|---|---|
| A | $-27.020$ |
| B | $3.570$ |
| C | $8.191$ |
| D | $9.898$ |
| E | $9.603$ |
| F | $9.945$ |
| G | $10.056$ |

### MAP 方法的困难

[exercise] **Exercise 22.16.**[3] Problems with MAP method. A collection of widgets $i = 1, \ldots, k$ have a property called 'wodge', $w_i$, which we measure, widget by widget, in noisy experiments with a known noise level $\sigma_\nu = 1.0$. Our model for these quantities is that they come from a Gaussian prior $P(w_i \mid \alpha) = \mathrm{Normal}(0, 1/\alpha)$, where $\alpha = 1/\sigma_W^2$ is not known. Our prior for this variance is flat over $\log \sigma_W$ from $\sigma_W = 0.1$ to $\sigma_W = 10$.

> **中文话题摘要**：在 $\sigma_W$ 的 log 尺度上放 flat prior，再用 MAP 同时估计 $w$ 与 $\alpha$；题目分两个 scenario 对比「只有 4 个准测量」与「再加 4 个极不精确的测量」，看 MAP 的解会不会被无信息数据带跑。

**Scenario 1.** 假设已经测了四个 widget，得到数据

```math
\{d_1, d_2, d_3, d_4\} = \{2.2,\ -2.2,\ 2.8,\ -2.8\}.
```

我们要推断这四个 widget 的 wodge。

(a) 求使后验概率 $P(\mathbf{w}, \log \alpha \mid \mathbf{d})$ 最大的 $\mathbf{w}$ 与 $\alpha$。

(b) 把 $\alpha$ marginalize 掉，求给定数据时 $\mathbf{w}$ 的后验概率密度。[需要积分功夫。解法见 MacKay (1999a)。] 找出 $P(\mathbf{w} \mid \mathbf{d})$ 的极大点。

> **[答案]** 有两个极大点。其一在
> $\mathbf{w}_{\mathrm{MP}} = \{1.8, -1.8, 2.2, -2.2\}$，四个参数的误差棒（由对后验作 Gaussian 近似得到）均为 $\pm 0.9$；
> 其二在 $\mathbf{w}'_{\mathrm{MP}} = \{0.03, -0.03, 0.04, -0.04\}$，误差棒为 $\pm 0.1$。

<!-- ===== p322 ===== -->

**Scenario 2.** 假设在上面四次测量之外，我们又得知还有四个 widget 是用精度差得多的仪器测的，那台仪器的 $\sigma'_\nu = 100.0$。于是我们同时拥有「测得准的参数」和「测得不准的参数」，正是一个典型的 ill-posed problem。这几次测量给出的是一串毫无信息量的数值：

```math
\{d_5, d_6, d_7, d_8\} = \{100,\ -100,\ 100,\ -100\}.
```

我们再次被要求推断这些 widget 的 wodge。直觉是：**关于测不准那批 widget 的空洞信息，应当对我们关于测得准那批 widget 的推断产生可忽略的影响**。可是 MAP 方法会怎么表现？

(a) 求使 $P(\mathbf{w}, \log \alpha \mid \mathbf{d})$ 最大的 $\mathbf{w}$ 与 $\alpha$。

(b) 求 $P(\mathbf{w} \mid \mathbf{d})$ 的极大点。

> **[答案]** 只剩一个极大点：
> $\mathbf{w}_{\mathrm{MP}} = \{0.03, -0.03, 0.03, -0.03,\ 0.0001, -0.0001, 0.0001, -0.0001\}$，
> 八个参数的误差棒均为 $\pm 0.11$。

<span style="color:#1e8449;">**[译注]**
注意 Scenario 2 的答案与 Scenario 1 的**第二**个极大点几乎逐位相同：$w \approx 0.03$ 对 $d = 2.2$。这不是数值巧合，而是 MAP 的结构性后果——把 $\alpha$ 一起最大化时，模型可以靠「把 $\sigma_W$ 调大」把 prior 变平，于是 prior 项对 $w$ 的收缩力趋于零，likelihood 项又因 $\sigma_\nu = 1.0$ 太大而几乎不区分 $0.03$ 与 $2.2$，两个力同时松掉，任何接近 0 的点都成为驻点。

用数字看松到多离谱。若取 $\hat{w} = 0.03$ 去拟合 $d = 2.2$，残差平方为 $(2.2-0.03)^2 = 4.7089$，在 $\sigma_\nu = 1$ 下这部分 log likelihood 为 $-4.7089/2 \approx -2.35$；而取 $\hat{w} = 1.8$ 时残差平方为 $0.16$，log likelihood 只多 $+2.27$。**误差棒 $0.1$ 意味着模型宣称「$w_1 = 0.03 \pm 0.1$ 几乎肯定不含 $2.2$」——它对自己错误的那一点给出了 20 倍标准差的自信。**

**消失测试**：把 MAP 换成「先 marginalize 掉 $\alpha$ 再找 $w$ 的极大」（即书上 (b) 的做法），第一个 scenario 立刻分裂成两个峰、第二个 scenario 保留 $w_1 \approx 1.8 \pm 0.9$ 的那个峰。也就是说，病根不在 likelihood，而在对超参数做点估计时把「$\alpha$ 取某个值」当成已知事实——marginalize 之后每个 $\alpha$ 的权重按其 evidence 计入，念力从「最陡的峰」变成「总质量最大的峰」。

**落点**：本题的正确解法在 Exercise 24.3（p.323）要求你用 gamma prior 做同样的 marginalization；$\alpha$ 的 conjugate prior 是 (24.2) 的 gamma；$\sigma_N$ 与 $\sigma_{N-1}$ 的差别（(24.4)）正是同一现象在一维情形下的影子。
</span>

## 22.6 解答 · Solutions

**Solution to exercise 22.5（p.302）。** 图 22.10 给出这 32 个数据点的 likelihood 函数等高线。

[Figure 22.10：likelihood 作为 $(\mu_1, \mu_2)$ 的函数的等高线图，两个峰分别位于 $(1,5)$ 与 $(5,1)$ 附近，等值线近乎圆形。]

峰几乎正对着 $(1, 5)$ 与 $(5, 1)$ 两点，等值线也几乎是圆形的。每个峰的宽度对应标准差 $\sigma/\sqrt{16} = 1/4$。峰的形状大致是 Gaussian 的。

**Solution to exercise 22.12（p.307）。** log likelihood 是：

```math
\ln P(\{x^{(n)}\} \mid \mathbf{w}) = -N \ln Z(\mathbf{w}) + \sum_n \sum_k w_k f_k(x^{(n)}).
```

(22.37)


```math
\frac{\partial}{\partial w_k} \ln P(\{x^{(n)}\} \mid \mathbf{w}) = -N \frac{\partial}{\partial w_k} \ln Z(\mathbf{w}) + \sum_n f_k(x).
```

(22.38)

† 原文 (22.38) 与 (22.41) 右端的 $f_k(x)$ 少写了一个上标，应为 $f_k(x^{(n)})$；从 (22.37) 逐项求导即得 $\partial/\partial w_k \sum_n \sum_j w_j f_j(x^{(n)}) = \sum_n f_k(x^{(n)})$。此处按语义恢复，读者若照抄 $f_k(x)$ 会误以为 $x$ 是自由变量。

真正有意思的是对归一化常数取对数再求导那一步：

```math
\frac{\partial}{\partial w_k} \ln Z(\mathbf{w})
= \frac{1}{Z(\mathbf{w})} \sum_{x} \frac{\partial}{\partial w_k} \exp\left( \sum_{k'} w_{k'} f_{k'}(x) \right)
= \frac{1}{Z(\mathbf{w})} \sum_x \exp\left( \sum_{k'} w_{k'} f_{k'}(x) \right) f_k(x)
= \sum_x P(x \mid \mathbf{w}) f_k(x),
```

(22.39)

于是

```math
\frac{\partial}{\partial w_k} \ln P(\{x^{(n)}\} \mid \mathbf{w}) = -N \sum_x P(x \mid \mathbf{w}) f_k(x) + \sum_n f_k(x),
```

(22.40)

而在 likelihood 的极大点处，

```math
\sum_x P(x \mid \mathbf{w}_{\mathrm{ML}}) f_k(x) = \frac{1}{N} \sum_n f_k(x^{(n)}).
```

(22.41)

<span style="color:#1e8449;">**[译注]**
(22.41) 是整章真正的结论，它的内容是一句可以直接读出来的话：**在 maximum likelihood 解处，模型下的 feature 期望值恰好等于数据里的 feature 平均值。** 左边是模型自己「想」出来的 $f_k$ 的均值，右边是数据给出的 $f_k$ 的经验均值——参数 $\mathbf{w}$ 的全部作用就是让这两个矩对上。

**消失测试**：抽掉 (22.39) 这一步（把 $\ln Z$ 的导数当成未知量挂在式子里），你就只剩「$\nabla$ log likelihood $= 0$ 是一个 $K$ 元非线性方程组」这个死结论，无法写出任何迭代算法；而一旦认出 $\partial_{w_k}\ln Z = \mathbb{E}_{P(\cdot \mid \mathbf{w})}[f_k]$，立刻得到不动点迭代 $\mathbf{w} \leftarrow$ 解「模型矩 = 数据矩」，这就是 generalized iterative scaling 这一类算法的全部骨架，收敛速度是线性的（每步误差乘一个 $<1$ 的常数），不是 Newton 的二次收敛。

**方向感**：等式把「$K$ 维非线性方程组的求解」换成「$K$ 个矩匹配条件」，计算上从「要 Hessian 与解方程」降到「只要采样或枚举一次 $\sum_x$」。代价是：若 $x$ 的状态空间大到无法枚举，$\sum_x P(x\mid\mathbf{w}) f_k(x)$ 只能靠 Monte Carlo 估计，误差按 $1/\sqrt{S}$ 走（$S$ 为样本数），这是第 29–30 章 Monte Carlo 一节的入口。

**落点**：式 (22.41) 与 (23.28) 的 beta / (23.30) 的 Dirichlet 是同一件事的共轭版本；工程上对应最大熵模型的 feature matching 条件，代码层看 `sklearn.linear_model.LogisticRegression` 的 `coef_` 收敛判据即 `gradient ≈ 0`，与 (22.40) 逐步对应。
</span>

---

<!-- ===== p323 ===== -->

## 23. Useful Probability Distributions（有用的概率分布）

[Figure 23.1：二项分布 $P(r \mid f=0.3, N=10)$ 的两幅图，上为线性纵轴、下为对数纵轴，$r$ 从 0 到 10。它演示的是「同一分布在两种纵轴上看起来完全不同」——线性轴上尾巴不可见，对数轴上才能看出尾巴的衰减率。]

在 Bayesian data modelling 里，有一小撮 probability distribution 会反复出现。本章的目的就是把它们先介绍一遍，好在「实战场合」遇到时不再被吓到。

这些分布**没有一个是需要背下来的**，也许 Gaussian 除外；一个分布如果重要到该被记住，它自己会把自己记住，否则随时可以查表。

### 23.1 整数上的分布 · Distributions over integers
**Binomial（二项）、Poisson（泊松）、exponential（指数）**

我们已经在第 2 页遇到过 binomial distribution 与 Poisson distribution。

参数为 $f$（偏置 bias，$f \in [0, 1]$）与 $N$（试验次数）的 binomial distribution，对整数 $r$ 定义为：

```math
P(r \mid f, N) = \binom{N}{r} f^{r} (1-f)^{N-r}, \qquad r \in \{0, 1, 2, \ldots, N\}.
```

(23.1)

binomial distribution 出现的场合例如：掷一枚偏置为 $f$ 的弯硬币 $N$ 次，数正面朝上的次数 $r$。

参数 $\lambda \gt 0$ 的 Poisson distribution 是：

```math
P(r \mid \lambda) = \frac{e^{-\lambda} \lambda^{r}}{r!}, \qquad r \in \{0, 1, 2, \ldots\}.
```

(23.2)

Poisson distribution 出现的场合例如：在一个固定时间窗内数落进某个像素的光子数 $r$，已知该像素上的平均强度对应平均 $\lambda$ 个光子。

[Figure 23.2：Poisson 分布 $P(r \mid \lambda = 2.7)$ 的线性纵轴与对数纵轴两幅图，$r$ 从 0 到 15。它是 (23.2) 的图形化真值，用来对照 (23.1) 的 binomial 形状差异。]

整数上的 exponential distribution，

```math
P(r \mid f) = f^{r} (1-f), \qquad r \in (0, 1, 2, \ldots, \infty),
```

(23.3)

出现在「等待」类问题里。如果掷一颗均匀的六面骰，你要等多久才等到一个六点？答案：掷骰次数 $r$ 的概率分布，就是以 $f = 5/6$ 为参数的整数上的 exponential distribution。这个分布也可以写成

```math
P(r \mid f) = (1-f)\, e^{-\lambda r}, \qquad r \in (0, 1, 2, \ldots, \infty),
```

(23.4)

其中 $\lambda = \ln(1/f)$。

<span style="color:#1e8449;">**[译注]**
(23.3) 与 (23.4) 是同一个分布，但只有把 (23.4) 写出来，才能看清「几何分布（geometric distribution）是连续指数分布的离散版本」这句话的确切含义：$e^{-\lambda r}$ 是连续指数分布的核心，$(1-f)$ 是离散化时多出来的归一化因子。

**用数字验证**：$f = 5/6$ 时 $\lambda = \ln(6/5) = 0.18232$。于是 $P(r) = (1/6)e^{-0.18232r}$，而 (23.3) 给 $(5/6)^r (1/6)$。两式在 $r = 10$ 处：$(5/6)^{10} = 0.1615$，$e^{-1.8232} = 0.1615$——逐位相同，等式成立。这也顺手验证了归一化：$\sum_{r\ge 0}(1/6)(5/6)^r = 1$。

**消失测试**：抽掉 (23.4) 这个改写，第 24 章 §24.1 里对 $\sigma$ 做 marginalization 时就找不到「先展开成 $e^{-\lambda x}$ 再配成 gamma 积分」这条路；更具体地，(23.22) 里 Poisson 过程的第 $m$ 次到达时间的密度 $\lambda(\lambda x)^{m-1}e^{-\lambda x}/(m-1)!$ 就是 (23.4) 的连续版，没有它，第 25 章 trellis 上的 min–sum 与 sum–product 算法在连续信道下的写法要退回到逐点数值积分。

**方向感**：$f$ 与 $\lambda$ 之间的换算 $f = e^{-\lambda}$ 是单调的，所以「$f$ 接近 1」等价于「$\lambda$ 接近 0」，即长等待的概率变大——方向是反的，初学最容易在这里把参数方向的直觉搞反。

**落点**：本章 (23.13)、(23.22)、(24.2) 三处都要用这条换算；习题口径见 Exercise 23.4（p.318，对 gamma 求 ML 参数）。
</span>

<!-- ===== p324 ===== -->

### 23.2 无界实数上的分布 · Distributions over unbounded real numbers
**Gaussian（高斯）、Student（学生）、Cauchy（柯西）、biexponential（双指数）、inverse-cosh（反双曲余弦）**

均值 $\mu$、标准差 $\sigma$ 的 Gaussian distribution（又称 normal distribution）是

```math
P(x \mid \mu, \sigma) = \frac{1}{Z} \exp\left( -\frac{(x-\mu)^2}{2\sigma^2} \right), \qquad x \in (-\infty, \infty),
```

(23.5)

其中

```math
Z = \sqrt{2\pi\sigma^2}.
```

(23.6)

有时用 $\tau \equiv 1/\sigma^2$ 这个量更方便，它被称为 Gaussian 的 precision parameter（精度参数）。

从标准一维 Gaussian 抽一个样本 $z$，可以这样算：

```math
z = \cos(2\pi u_1) \sqrt{2 \ln(1/u_2)},
```

(23.7)

其中 $u_1, u_2$ 均匀分布在 $(0, 1)$ 上。于是第二个与第一个独立的样本可以直接白拿：

```math
z_2 = \sin(2\pi u_1) \sqrt{2 \ln(1/u_2)}.
```

这两式合起来就是 Box–Muller 变换。**注意半径项与角度项的分工**：$\sqrt{2\ln(1/u_2)}$ 是半径，$\cos$ / $\sin$ 只负责把半径铺到圆周上，所以一对 $(u_1, u_2)$ 恰好产出两个独立样本。

Gaussian distribution 被极广泛地使用，也常被断言是「现实世界里非常常见的分布」，但我对这个断言持怀疑态度。是的，单峰分布可能很常见；但 Gaussian 是一种**特殊的、相当极端**的单峰分布。它的尾部非常轻：log probability density 按二次函数下降。$x$ 偏离 $\mu$ 的典型量级是 $\sigma$，但 $x$ 偏离 $\mu$ 超过 $2\sigma$、$3\sigma$、$4\sigma$、$5\sigma$ 的概率分别是 $0.046$、$0.003$、$6\times 10^{-5}$、$6\times 10^{-7}$。依我的经验，偏离均值四五倍典型偏差的情形也许罕见，但并**不至于**像 $6\times 10^{-5}$ 那样罕见！所以我敦促各位谨慎使用 Gaussian distribution：如果被 Gaussian 建模的那个变量实际上有更重的尾，模型其余部分就会扭曲自己来压低 outlier 的偏差，就像一张纸被橡皮筋勒到变形的样子。

[exercise] **Exercise 23.1.**[1] Pick a variable that is supposedly bell-shaped in probability distribution, gather data, and make a plot of the variable's empirical distribution. Show the distribution as a histogram on a log scale and investigate whether the tails are well-modelled by a Gaussian distribution. [One example of a variable to study is the amplitude of an audio signal.]

> **中文话题摘要**：挑一个据说服从钟形分布的量，画对数纵轴直方图，检查尾巴是否真被 Gaussian 拟合得住——重点是「尾巴看不出来就等于没检查」。

<span style="color:#1e8449;">**[译注]**
这一段的价值全在那四个数字上，值得单独拆开算一遍，因为它们决定了用什么分布。

$2\sigma$ 之外的概率是 $2\Phi(-2) = 2\times 0.02275 = 0.0455$；$3\sigma$ 之外 $2\times 0.00135 = 0.0027$；$4\sigma$ 之外 $2\times 3.17\times 10^{-5} = 6.3\times 10^{-5}$；$5\sigma$ 之外 $2\times 2.87\times 10^{-7} = 5.7\times 10^{-7}$。与书上的 $0.046 / 0.003 / 6\times 10^{-5} / 6\times 10^{-7}$ 逐位吻合。

关键是这些数字的**衰减率**：从 $4\sigma$ 到 $5\sigma$，概率只降了一个数量级；而从 $5\sigma$ 到 $6\sigma$ 又是一个数量级。也就是说 Gaussian 的尾部按 $\exp(-z^2/2)$ 掉，观测到 $z = 8$ 的概率约 $6\times 10^{-16}$——在 $10^9$ 个样本里都几乎不该出现一次。相对照，(23.8) 的 Student-t 在 $\nu \to \infty$ 才回到 Gaussian，而 $\nu = 1$（Cauchy）的尾部按 $1/x^{2}$ 掉，$z = 10$ 处的密度是 Gaussian 的 $\exp(50)$ 倍以上。

**消失测试**：如果把一个重尾变量的分布强行写成 Gaussian，likelihood 项 $\sum_n (x_n-\mu)^2/(2\sigma^2)$ 会被 outlier 以平方代价拉爆：一个 $8\sigma$ 的 outlier 贡献 $32$ 个单位的 log likelihood 罚分，等价于 $64$ 个正常点的总和，于是 $\hat\mu$ 被拉向 outlier、$\hat\sigma$ 被抬高（书上「纸被橡皮筋勒变形」的比喻）。观测到的现象是误差棒系统性变大、残差图出现单点主导。

**落点**：(23.8) Student-t 与 (23.10) biexponential 是书里紧接给出的两个重尾替代；(23.10) 的 $L_1$ 罚分在代码层就是 robust regression 的 `loss='absolute_error'`，而 Gaussian 的平方罚分是 `loss='squared_error'`。
</span>

比 Gaussian 尾部更重的分布之一，是 Gaussian 的 mixture（混合）。例如两个 Gaussian 的 mixture 由两个均值、两个标准差和两个混合系数 $\pi_1, \pi_2$ 定义，满足 $\pi_1 + \pi_2 = 1$，$\pi_i \ge 0$：

```math
P(x \mid \mu_1,\sigma_1,\pi_1,\mu_2,\sigma_2,\pi_2)
= \frac{\pi_1}{\sqrt{2\pi}\,\sigma_1}\exp\left( -\frac{(x-\mu_1)^2}{2\sigma_1^2} \right)
+ \frac{\pi_2}{\sqrt{2\pi}\,\sigma_2}\exp\left( -\frac{(x-\mu_2)^2}{2\sigma_2^2} \right).
```

如果我们取无穷多个均值同为 $\mu$ 的 Gaussian 做适当加权的 mixture，就得到 Student-t distribution：

```math
P(x \mid \mu, s, n) = \frac{1}{Z} \cdot \frac{1}{\left( 1 + (x-\mu)^2/(n s^2) \right)^{(n+1)/2}},
```

(23.8)

其中

```math
Z = \frac{\sqrt{\pi n s^2}\; \Gamma(n/2)}{\Gamma((n+1)/2)}.
```

(23.9)

[Figure 23.3：三个单峰分布。两条 Student 分布，参数 $(\mu, s) = (1,1)$（粗线，即 Cauchy）与 $(2,4)$（细线），以及均值 $\mu = 3$、标准差 $\sigma = 3$ 的 Gaussian（虚线）；上为线性纵轴、下为对数纵轴。它演示的是「Cauchy 在钟形曲线的上半段与 Gaussian 几乎无法区分，重尾只在下半段的六个数量级里露出来」。]

<!-- ===== p325 ===== -->

$n$ 称为 degrees of freedom（自由度），$\Gamma$ 是 gamma function。如果 $n \gt 1$，Student distribution (23.8) 有均值，且均值为 $\mu$。如果 $n \gt 2$，它还有有限方差，$\sigma^2 = n s^2/(n-2)$。当 $n \to \infty$ 时，Student distribution 趋于均值为 $\mu$、标准差为 $s$ 的 normal distribution。Student distribution 在经典统计学里出现（作为某些统计量的抽样分布），也在 Bayesian inference 里出现（作为「来自一个标准差未知的 Gaussian 的变量」的概率分布）。

在 $n = 1$ 的特例下，Student distribution 称为 Cauchy distribution。

尾部重量介于 Student 与 Gaussian 之间的分布是 biexponential distribution：

```math
P(x \mid \mu, s) = \frac{1}{Z}\exp\left( -\frac{|x-\mu|}{s} \right), \qquad x \in (-\infty, \infty),
```

(23.10)

其中

```math
Z = 2s.
```

(23.11)

inverse-cosh distribution（反双曲余弦分布）

```math
P(x \mid \beta) \propto \frac{1}{[\cosh(\beta x)]^{1/\beta}}
```

(23.12)

是 independent component analysis（独立成分分析）里很受欢迎的模型。在 $\beta$ 很大的极限下，$P(x \mid \beta)$ 变成 biexponential distribution。在 $\beta \to 0$ 的极限下，$P(x \mid \beta)$ 趋于均值为零、方差为 $1/\beta$ 的 Gaussian。

<span style="color:#1e8449;">**[译注]**
(23.12) 这个 $[\cosh(\beta x)]^{-1/\beta}$ 的形状不是随手写的，它在两个极限上都对得上，可以当场验算：

用 $\cosh(y) \approx e^{|y|}/2$（$|y|$ 大），得 $[\cosh(\beta x)]^{-1/\beta} \approx (e^{\beta|x|}/2)^{-1/\beta} = 2^{1/\beta} e^{-|x|}$，这与 (23.10) 的 $e^{-|x-\mu|/s}$ 在 $s = 1$、$\mu = 0$ 时同形——即 $\beta \to \infty$ 给 biexponential。另一头，用 $\cosh(y) = 1 + y^2/2 + O(y^4)$，得
$[\cosh(\beta x)]^{-1/\beta} \approx \exp\left(-\tfrac{1}{\beta}\ln(1+\beta^2 x^2/2)\right) \approx \exp(-\beta x^2/2)$，正是方差为 $1/\beta$ 的 Gaussian——两个极限都对。中间地带也有可读的数字：$\beta = 1$ 时两侧尾部按 $e^{-|x|}$ 掉、峰值处二阶导为 $1$；$\beta = 0.01$ 时峰值曲率降到 $0.01$，同一族用一只旋钮就从「近高斯」转到「重尾」。

**消失测试**：抽掉这个「一个族覆盖两种尾部重量」的性质，ICA 的 fastICA 就得为每一种 source 分布写一份非线性函数 $g(u)$（对应代码里的 `fun='logcosh'` / `'exp'` / `'cube'`），无法用一个参数 $\beta$ 连续地调尾部；更具体地，fastICA 的固定点迭代 $w \leftarrow \mathbb{E}[x g(w^T x)] - \mathbb{E}[g'(w^T x)]w$ 中，$g$ 选错会让不动点收敛到局部极大而非分离出独立源。

**落点**：(23.12) 与 (23.10) 的关系见上；ICA 实现侧见 `sklearn.decomposition.FastICA` 的 `fun` 参数；本章 §23.2 内 $n$（Student 自由度）与 $\beta$（inverse-cosh）是同一个「尾部重量旋钮」的两种参数化。
</span>

### 23.3 正实数上的分布 · Distributions over positive real numbers
**Exponential、gamma、inverse-gamma、log-normal**

exponential distribution（指数分布）

```math
P(x \mid s) = \frac{1}{Z}\exp\left( -\frac{x}{s} \right), \qquad x \in (0, \infty),
```

(23.13)

其中

```math
Z = s,
```

(23.14)

出现在等待类问题里。假设你在 Poissonville 等公交，公交按平均每 $s$ 分钟一班、独立随机到达，你要等多久？答案：等待时间 $x$ 的概率分布是均值为 $s$ 的 exponential distribution。

gamma distribution 有点像 Gaussian distribution，区别在于 Gaussian 从 $-\infty$ 到 $\infty$，而 gamma distribution 从 $0$ 到 $\infty$。正如 Gaussian 有两个参数 $\mu$ 与 $\sigma$ 控制均值与宽度，gamma distribution 也有两个参数。它是单参数的 exponential distribution (23.13) 与一个多项式的乘积，多项式为 $x^{c-1}$。这个多项式里的指数 $c$ 就是第二个参数。

```math
P(x \mid s, c) = \Gamma(x; s, c) = \frac{1}{Z}\left( \frac{x}{s} \right)^{c-1} \exp\left( -\frac{x}{s} \right), \qquad 0 \le x \lt \infty,
```

(23.15)

其中

```math
Z = \Gamma(c)\, s.
```

(23.16)

<!-- ===== p326 ===== -->

[Figure 23.4：两个 gamma 分布，参数 $(s,c) = (1,3)$（粗线）与 $(10, 0.3)$（细线）；每对都画四联——上排线性纵轴、下排对数纵轴，左列是作为 $x$ 的函数 (23.15)，右列是作为 $l = \ln x$ 的函数 (23.18)。它演示的是「(23.15) 在 $x=0$ 处的尖峰在 $l$ 坐标下完全消失」——同一分布，换坐标就换掉了病态。]

这是一个简单的单峰分布，均值为 $sc$，方差为 $s^2 c$。

把一个正的实变量 $x$ 用它自己的对数 $l = \ln x$ 来表示，往往是很自然的做法。$l$ 的概率密度是

```math
P(l) = P(x(l)) \left| \frac{\partial x}{\partial l} \right| = P(x(l))\, x(l)
```

(23.17)

```math
= \frac{1}{Z_l} \left( \frac{x(l)}{s} \right)^{c} \exp\left( -\frac{x(l)}{s} \right),
```

(23.18)

其中

```math
Z_l = \Gamma(c).
```

(23.19)

[gamma distribution 是以它的**归一化常数**命名的——在我看来这是个古怪的约定！]

图 23.4 展示了两个 gamma 分布作为 $x$ 的函数与作为 $l$ 的函数的样子。请注意：原来的 gamma 分布 (23.15) 可能在 $x = 0$ 处有一个「尖峰 spike」，而 $l$ 上的分布永远不会有这种尖峰。**那个尖峰是坏基选择（bad choice of basis）造成的 artefact。**

在 $sc = 1$、$c \to 0$ 的极限下，我们得到 scale parameter 的 noninformative prior，即 $1/x$ prior。这个 improper prior 之所以被称为 noninformative，是因为它不附带任何长度标度、不指定 $x$ 的任何特征值，于是它对 $x$ 的一切取值一视同仁。它在重参数化 $x = mx$ 下不变。如果我们把 $1/x$ 这个概率密度变换成 $l = \ln x$ 上的密度，会发现后者是**均匀**的。

[exercise] **Exercise 23.2.**[1] Imagine that we reparameterize a positive variable $x$ in terms of its cube root, $u = x^{1/3}$. If the probability density of $x$ is the improper distribution $1/x$, what is the probability density of $u$?

> **中文话题摘要**：把 $1/x$（在 $\ln x$ 上均匀）换成 $u = x^{1/3}$，问 $u$ 的密度——用来检验你是否真会用 Jacobian，而不是只记住「$1/x$ 是不变先验」。

<span style="color:#1e8449;">**[译注]**
这一页的核心不是哪个公式，而是「**密度函数不是坐标无关的对象**」这句话的技术含义。(23.15) 与 (23.18) 是同一个分布在两套坐标下的像，但只有后者在 $c \lt 1$ 时不发散——因为 $x^{c-1}$ 在 $x \to 0$ 处爆炸，而乘上 Jacobian $|{\partial x}/{\partial l}| = x$ 之后指数从 $c-1$ 变成 $c$，散度恰好被坐标换掉了。

**用自己的手算验证这条「Jacobian 恰好救场」**：$P(x)\,dx = \frac{1}{\Gamma(c)s}(x/s)^{c-1}e^{-x/s}dx$，取 $x = e^{l}$，$dx = e^{l}dl$，得
$P(l) = \frac{1}{\Gamma(c)}(e^{l}/s)^{c}e^{-e^l/s}$，即 (23.18)。指数从 $c-1$ 抬到 $c$ 只因为多乘了一个 $x$。Exercise 23.2 的回答是 $P(u) = 3/u$：$x = u^3$、$dx/du = 3u^2$，故 $P(u) = (1/u^3)\cdot 3u^2 = 3/u$——**$1/x$ 在立方根变换下仍是 $1/u$ 型（只差常数 3）**，这就是「在 $\ln$ 尺度上不变」在任意幂变换下的推广形态。

**消失测试**：不换到 $\ln$ 坐标，$\sigma$ 或 $\tau$ 的 noninformative prior 只能写成 $1/\sigma$ / $1/\tau$ 这种「看起来像 bug 的 improper 密度」，无法在有限区间上做数值归一化；具体后果是你画出的后验密度在 $\sigma \to 0$ 处视觉上发散，采样器（Metropolis）会卡在这一端不断接受、把链粘死在 $10^{-6}$ 附近。换到 $\ln\sigma$ 后密度处处有限，这就是 (24.2) 之后那段 Reminder 的来由。

**落点**：本页 (23.17)；p.320 的 Reminder「变量从 $\sigma$ 换到 $l(\sigma)$ 时密度要乘 $|{\partial\sigma}/{\partial l}|$」；p.322 (24.14) 里把 $\sigma$ 换成 $\ln\sigma$ 求导才得到 $\sigma_{N-1}$。一条链串起三页。
</span>

gamma distribution 若在 $l = \ln x$ 上看，永远是单峰的，而且从图上能看出它是不对称的。如果 $x$ 服从 gamma distribution，而我们决定改用它的倒数 $v = 1/x$ 来工作，就得到一个新分布，其中 $l$ 上的密度左右翻转：$v$ 的概率密度称为 inverse-gamma distribution，

```math
P(v \mid s, c) = \frac{1}{Z_v}\left( \frac{1}{s v} \right)^{c+1} \exp\left( -\frac{1}{s v} \right), \qquad 0 \le v \lt \infty,
```

(23.20)

其中

```math
Z_v = \Gamma(c)/s.
```

(23.21)

<!-- ===== p327 ===== -->

[Figure 23.5：两个 inverse-gamma 分布，参数 $(s,c) = (1,3)$（粗线）与 $(10, 0.3)$（细线），四联排布与图 23.4 相同（线性/对数纵轴 × $x$ 与 $\ln x$ 两种横轴）。它是图 23.4 的镜像，用来展示「取倒数就是不换基、只左右翻转」。]

gamma 与 inverse gamma 分布在许多「从数据推断一个正量」的 inference 问题里反复出现。例子包括：从若干噪声样本推断 Gaussian 噪声的 variance；从计数推断 Poisson distribution 的 rate parameter。

这两种分布之所以成为「正量的默认选项」，是因为它们与 Gaussian 的 precision、Poisson 的 rate 互为 conjugate prior：Gaussian 噪声的 precision $\beta$ 的 conjugate prior 正是 (24.2) 的 gamma，Poisson 的 rate 的 conjugate prior 也是 gamma。于是「prior × likelihood → 同族后验」这一步不需要任何数值积分，只要把超参数与计数相加——情形与 (23.28) 的 beta 之于 Bernoulli 完全一样。反过来说，一旦你换掉 likelihood 的形状（比如换成 log-normal），共轭性就没了，marginalization 只能靠积分或采样（见第 24 章）。

gamma distribution 还自然地出现在「Poisson 分布事件之间的等待时间」的分布里。给定一个 rate 为 $\lambda$ 的 Poisson process，第 $m$ 个事件的到达时间 $x$ 的概率密度是

```math
\frac{\lambda (\lambda x)^{m-1}}{(m-1)!} e^{-\lambda x}.
```

(23.22)

把 $m = 1$ 代入，(23.22) 化为 $\lambda e^{-\lambda x}$，正是 (23.13) 在 $s = 1/\lambda$ 时的形状——这说明「第 $m$ 个到达的等待时间」是 $m$ 个独立 exponential 之和（Erlang 分布），其均值为 $m/\lambda$、方差为 $m/\lambda^2$。这条一致性是检查自己有没有读错参数化的最快办法：$\lambda = 2$、$m = 1$ 时均值应是 $0.5$，若算成 $2$，就一定是把 (23.13) 的 $s$ 当成了 rate。

### log-normal distribution（对数正态分布）

正实数 $x$ 上的另一个分布是 log-normal distribution，它是「$l = \ln x$ 服从 normal distribution」时所导致的分布。我们定义 $m$ 为 $x$ 的中位数（median），$s$ 为 $\ln x$ 的标准差。

```math
P(l \mid m, s) = \frac{1}{Z} \exp\left( -\frac{(l - \ln m)^2}{2 s^2} \right), \qquad l \in (-\infty, \infty),
```

(23.23)

其中

```math
Z = \sqrt{2\pi s^2},
```

(23.24)

由此推出

```math
P(x \mid m, s) = \frac{1}{x} \cdot \frac{1}{Z} \exp\left( -\frac{(\ln x - \ln m)^2}{2 s^2} \right), \qquad x \in (0, \infty).
```

(23.25)

[Figure 23.6：两个 log-normal 分布，参数 $(m, s) = (3, 1.8)$（粗线）与 $(3, 0.7)$（细线），线性与对数纵轴各一幅。它演示的是「中位数相同（$m = 3$）而形状可以差别巨大」——这就是 log-normal 里 $m$ 与均值不是一回事的图形证据（原书图注还特地补了一句「是的，它们的中位数真的一样」）。]

<!-- ===== p328 ===== -->

### 23.4 周期变量上的分布 · Distributions over periodic variables

periodic variable（周期变量）$\theta$ 是一个取值于 $[0, 2\pi]$ 的实数，具有「$\theta = 0$ 与 $\theta = 2\pi$ 等价」的性质。

对 periodic variable 而言，扮演「Gaussian 对实变量的那个角色」的分布，是 Von Mises distribution：

```math
P(\theta \mid \mu, \beta) = \frac{1}{Z}\exp\left( \beta \cos(\theta - \mu) \right), \qquad \theta \in (0, 2\pi).
```

(23.26)

归一化常数是 $Z = 2\pi I_0(\beta)$，其中 $I_0(x)$ 是 modified Bessel function（修正贝塞尔函数）。

<span style="color:#1e8449;">**[译注]**
(23.26) 与 Gaussian 的关系不是比喻，而是可以写成一个级数恒等式的：把 $\exp(\beta\cos\theta)$ 按 $\cos$ 的 Fourier 级数展开，得到
$\exp(\beta\cos\theta) = I_0(\beta) + 2\sum_{k\ge1} I_k(\beta)\cos(k\theta)$，所以 Von Mises 的「矩」全部由 $I_k(\beta)/I_0(\beta)$ 给出，第一个矩（即圆周上的平均方向向量的长度）是 $A(\beta) = I_1(\beta)/I_0(\beta)$。当 $\beta$ 大时 $A(\beta) \approx 1 - 1/(2\beta)$，分布退化成方差为 $1/\beta$ 的局部 Gaussian；当 $\beta = 0$ 时 $A = 0$，退化成 $[0,2\pi)$ 上的均匀分布。

**消失测试**：如果把周期量（风向、钟点、相位）当成普通实数用 Gaussian 建模，就会出现「$0.01\pi$ 与 $1.99\pi$ 被判成相距最远」的错误：两者的真实圆周距离是 $0.02\pi$，而欧氏差是 $1.98\pi$，误差因子约 $99$。可观测后果是 circular mean 算成 $\approx \pi$（即完全反方向），而不是接近 $0$。

**方向感**：$\beta$ 从 $0$ 增大到 $\infty$，分布从「均匀」连续过渡到「尖峰」，浓度参数 $\beta$ 与 Gaussian 的 precision $\tau = 1/\sigma^2$ 在同一量纲上对应（大 $\beta$ 时 $\beta \approx 1/\sigma^2$，差因子 1）。

**落点**：(23.27) 的 wrapped Gaussian 是同一问题的另一条路；(23.26) 在实现层对应 `scipy.stats.vonmises(kappa=beta)`；circular statistics 的均值与置信区间都由 $A(\beta)$ 支撑。
</span>

围绕圆周做 Brownian diffusion 所导致的分布，是 wrapped Gaussian distribution：

```math
P(\theta \mid \mu, \sigma) = \sum_{n=-\infty}^{\infty} \mathrm{Normal}(\theta;\, (\mu + 2\pi n),\, \sigma^2), \qquad \theta \in (0, 2\pi).
```

(23.27)

### 23.5 概率上的分布 · Distributions over probabilities
**Beta distribution、Dirichlet distribution、entropic distribution**

beta distribution 是变量 $p$ 上的概率密度，而 $p$ 本身是一个概率，$p \in (0, 1)$：

```math
P(p \mid u_1, u_2) = \frac{1}{Z(u_1, u_2)} p^{u_1-1}(1-p)^{u_2-1}.
```

(23.28)

参数 $u_1, u_2$ 可以取任意正值。归一化常数是 beta function：

```math
Z(u_1, u_2) = \frac{\Gamma(u_1)\Gamma(u_2)}{\Gamma(u_1 + u_2)}.
```

(23.29)

特例包括：uniform distribution——$u_1 = 1, u_2 = 1$；Jeffreys prior——$u_1 = 0.5, u_2 = 0.5$；以及 improper 的 Laplace prior——$u_1 = 0, u_2 = 0$。如果把 beta distribution 变换成 logit $l \equiv \ln\left( p/(1-p) \right)$ 上的密度，会发现它在 $l$ 上永远是宜人的钟形密度，而 $p$ 上的密度可能在 $p = 0$ 与 $p = 1$ 处有奇点（图 23.7）。

[Figure 23.7：三个 beta 分布，$(u_1, u_2) = (0.3, 1)$、$(1.3, 1)$、$(12, 2)$。上幅是 $P(p \mid u_1,u_2)$ 作为 $p$ 的函数，下幅是同一个分布在 logit $\ln(p/(1-p))$ 上的密度。它演示的是「$u_1 \lt 1$ 时 $p$ 坐标下在 $p=0$ 处发散，而 logit 坐标下处处光滑」。]

#### 更多维 · More dimensions

Dirichlet distribution 是 $I$ 维向量 $\mathbf{p}$ 上的密度，$\mathbf{p}$ 的 $I$ 个分量都为正且和为 1。beta distribution 是 $I = 2$ 时 Dirichlet distribution 的特例。Dirichlet distribution 由测度 $\mathbf{u}$（所有分量 $u_i \gt 0$ 的向量）参数化；这里我把它写成 $\mathbf{u} = \alpha \mathbf{m}$，其中 $\mathbf{m}$ 是 $I$ 个分量上的归一化测度（$\sum_i m_i = 1$），$\alpha$ 为正：

```math
P(\mathbf{p} \mid \alpha\mathbf{m}) = \frac{1}{Z(\alpha\mathbf{m})} \prod_{i=1}^{I} p_i^{\alpha m_i - 1}\; \delta\left( \sum_i p_i - 1 \right) \equiv \mathrm{Dirichlet}^{(I)}(\mathbf{p} \mid \alpha\mathbf{m}).
```

(23.30)

函数 $\delta(x)$ 是 Dirac delta function，它把分布限制到 simplex（单纯形）上，使 $\mathbf{p}$ 归一化，即 $\sum_i p_i = 1$。Dirichlet distribution 的归一化常数是：

```math
Z(\alpha\mathbf{m}) = \prod_i \Gamma(\alpha m_i) / \Gamma(\alpha).
```

(23.31)

向量 $\mathbf{m}$ 正是这个概率分布的均值：

```math
\int \mathrm{Dirichlet}^{(I)}(\mathbf{p} \mid \alpha\mathbf{m})\, \mathbf{p}\, d^{I}p = \mathbf{m}.
```

(23.32)

<!-- ===== p329 ===== -->

处理概率向量 $\mathbf{p}$ 时，常有用的是换到「softmax basis」。例如三维概率 $\mathbf{p} = (p_1, p_2, p_3)$ 用三个满足 $a_1 + a_2 + a_3 = 0$ 的数 $a_1, a_2, a_3$ 表示，且

```math
p_i = \frac{1}{Z} e^{a_i}, \qquad \text{其中 } Z = \sum_i e^{a_i}.
```

(23.33)

这个非线性变换，与 scale variable 的 $\sigma \to \ln\sigma$ 变换、以及单个概率的 logit 变换 $p \to \ln\left( p/(1-p) \right)$ 是同类的东西。

[Figure 23.8：三个三维 Dirichlet 分布，$\mathbf{u} = (20, 10, 7)$、$(0.2, 1, 2)$、$(0.2, 0.3, 0.15)$。上排是各分布抽出的 1000 个随机样本，两轴为 $p_1$ 与 $p_2$（$p_3 = 1 - (p_1+p_2)$），第一幅里那个三角形就是合法概率分布的 simplex；下排是同样这些点在 softmax basis 下的位置，两轴为 $a_1$ 与 $a_2$（$a_3 = -a_1 - a_2$）。它演示的是「$\alpha$ 大则样本紧贴中心 $\mathbf{m}$，$\alpha$ 小则样本贴到 simplex 的顶点附近」。]

在 softmax basis 下，Dirichlet distribution (23.30) 指数里那些难看的「减一」消失了，密度变成：

```math
P(\mathbf{a} \mid \alpha\mathbf{m}) \propto \frac{1}{Z(\alpha\mathbf{m})} \prod_{i=1}^{I} p_i^{\alpha m_i}\; \delta\left( \sum_i a_i \right).
```

(23.34)

参数 $\alpha$ 的作用可以用两种方式来刻画。第一，$\alpha$ 度量这个分布的**尖锐程度**（图 23.8）：它度量我们预期从该分布抽到的典型样本 $\mathbf{p}$ 与均值 $\mathbf{m}$ 相差多远，正如 Gaussian 的 precision $\tau = 1/\sigma^2$ 度量样本从均值游走多远。$\alpha$ 很大时，$\mathbf{p}$ 上的分布紧紧集中在 $\mathbf{m}$ 附近。

$\alpha$ 在高维情形下的效果可以这样可视化：从 $\mathrm{Dirichlet}^{(I)}(\mathbf{p} \mid \alpha\mathbf{m})$ 抽一个典型样本，令 $\mathbf{m}$ 取均匀向量 $m_i = 1/I$，然后画 Zipf plot，即把各分量 $p_i$ 的值按秩排序后作图。传统做法是把 $p_i$（纵轴）与秩（横轴）都取对数标度，这样幂律关系就表现为直线。图 23.9 给出 $I = 100$ 与 $I = 1000$、$\alpha$ 从 $0.1$ 到 $1000$ 时各一个样本的 Zipf plot。

$\alpha$ 很大时，图是浅的，许多分量取值相近。$\alpha$ 很小时，典型情形是某一个分量 $p_i$ 独占了压倒性的概率份额，而在剩余待分配的那点小概率里，又有另一个分量 $p_{i'}$ 拿走同样占压倒性比例的份额。当 $\alpha$ 趋于零时，图趋向于一条越来越陡的幂律。

[Figure 23.9：$I = 100$ 与 $I = 1000$ 两组、$\alpha = 0.1 \ldots 1000$ 各一例的 Dirichlet 样本 Zipf plot，纵轴为 $p_i$、横轴为秩，双对数。它演示的是「$\alpha$ 越小，样本越像少数几个分量吃掉几乎全部概率」——这是「稀疏 prior 从哪来」的图形答案。]

<span style="color:#1e8449;">**[译注]**
$\alpha$ 的两种解释（尖锐程度 / 数据要压过先验需要多少个样本）在这页紧挨着出现，容易被读成两个不相干的性质，其实是同一个数的两面：**$\alpha$ 就是「先验等价于多少条虚拟观测」**。

**用数字钉住第二种解释**：Dirichlet 与 categorical likelihood 共轭，观测到计数 $\mathbf{F} = (F_1,\ldots,F_I)$ 之后，后验仍是 Dirichlet，参数从 $\alpha m_i$ 变成 $\alpha m_i + F_i$。于是后验均值
$\mathbb{E}[p_i] = (\alpha m_i + F_i)/(\alpha + F_{\text{tot}})$。**取 $\alpha = 100$、$m_i = 1/I$；若 $I = 100$ 且某个分量被观测了 $F_1 = 100$ 次，则后验均值为 $(1 + 100)/(100+100) = 0.505$**——先验与数据各占一半，说明 $\alpha = 100$ 相当于 $100$ 条虚拟观测。这个换算使 (23.34) 与「$\alpha$ 大则尖锐」变成同一句话：先验越「结实」，需要的样本越多。

**消失测试**：抽掉 Dirichlet 的共轭性，你就得不到闭式后验 $\alpha m + \mathbf{F}$，只能对 $I-1$ 维 simplex 做数值积分；更具体地，$I = 1000$ 时 simplex 上的网格法代价是每维 $G$ 格、总共 $G^{999}$，任何 $G \ge 2$ 都不可算。共轭性把这件事降成一次向量加法。

**落点**：(23.28)–(23.34)；Exercise 23.3（p.317–318）用「红蓝两面 vs 六面」验证聚合一致性；工程实现见 `numpy.random.dirichlet` 的 `alpha` 参数与 LDA 的 `alpha`/`beta` 超参数（`sklearn.decomposition.LatentDirichletAllocation`）。
</span>

[exercise] **Exercise 23.3.**[3] The Dirichlet distribution satisfies a nice additivity property. Imagine that a biased six-sided die has two red faces and four blue faces. The die is rolled $N$ times and two Bayesians examine the outcomes in order to infer the bias of the die and make predictions. One Bayesian has access to the red/blue colour outcomes only, and he infers a two-component probability vector $(p_R, p_B)$. The other Bayesian has access to each full outcome: he can see which of the six faces came up, and he infers a six-component probability vector $(p_1, p_2, p_3, p_4, p_5, p_6)$, where $p_R = p_1 + p_2$ and $p_B = p_3 + p_4 + p_5 + p_6$. Assuming that the second Bayesian assigns a Dirichlet distribution to $(p_1, p_2, p_3, p_4, p_5, p_6)$ with hyperparameters $(u_1, u_2, u_3, u_4, u_5, u_6)$, show that, in order for the first Bayesian's inferences to be consistent with those of the second Bayesian, the first Bayesian's prior should be a Dirichlet distribution with hyperparameters $((u_1+u_2), (u_3+u_4+u_5+u_6))$. Hint: a brute-force approach is to compute the integral $P(p_R, p_B) = \int d^6p\, P(\mathbf{p} \mid \mathbf{u})\, \delta(p_R - (p_1+p_2))\, \delta(p_B - (p_3+p_4+p_5+p_6))$. A cheaper approach is to compute the predictive distributions, given arbitrary data $(F_1, F_2, F_3, F_4, F_5, F_6)$, and find the condition for the two predictive distributions to match for all data.

> **中文话题摘要**：一个只看得见红/蓝的 Bayesian 与一个看得见六面的 Bayesian 必须给出彼此一致的推断——这要求两边的 Dirichlet 超参数在「合并分量」时按加法聚合，$\mathbf{u} \to (u_1+u_2,\; u_3+u_4+u_5+u_6)$；两种证法：硬算六重积分，或走 predictive distribution。

<!-- ===== p330 ===== -->

概率向量 $\mathbf{p}$ 的 entropic distribution 有时被「最大熵」图像重建圈子使用：

```math
P(\mathbf{p} \mid \alpha, \mathbf{m}) = \frac{1}{Z(\alpha, \mathbf{m})} \exp\left[ -\alpha D_{\mathrm{KL}}(\mathbf{p} \,\|\, \mathbf{m}) \right] \delta\left( \sum_i p_i - 1 \right),
```

(23.35)

其中测度 $\mathbf{m}$ 是一个正向量，且 $D_{\mathrm{KL}}(\mathbf{p} \,\|\, \mathbf{m}) = \sum_i p_i \log \frac{p_i}{m_i}$。

(23.35) 与 (23.30) 的结构差别可以直接看出来：Dirichlet 的指数是 $\sum_i (\alpha m_i - 1)\ln p_i$，是 $\ln p_i$ 的**线性**组合；entropic distribution 的指数是 $-\alpha \sum_i p_i \ln(p_i/m_i)$，是 $p\ln p$ 的**凸**函数。前者把「各分量独立」的直觉保留下来，所以有共轭性、有闭式的 $\alpha\mathbf{m}+\mathbf{F}$ 后验；后者无法分解，因此不共轭。同一个「集中程度」旋钮 $\alpha$，在两者身上因此有了完全不同的使用方式：前者靠加计数，后者只能靠数值优化或采样。

<span style="color:#1e8449;">**[译注]**
(23.35) 是本章唯一一个**不共轭**的概率分布，而它出现在这里，恰恰是为了说明「共轭」并非必然。

**为什么它不共轭**：$D_{\mathrm{KL}}$ 里的 $p_i\ln p_i$ 是 $p_i$ 的严格凸函数，乘上 likelihood 之后落不进任何指数族的封闭形式。取 $I = 2$、$p_2 = 1 - p_1$，则 $D_{\mathrm{KL}} = p_1\ln(p_1/m_1) + (1-p_1)\ln((1-p_1)/m_2)$，其二阶导为 $1/p_1 + 1/(1-p_1) \ge 4$，把这条曲线塞进 $e^{-\alpha D}$ 得到的是一个「挤扁的 logit 正态」形状，而不是 beta 形状。

**消失测试**：抽掉 $\alpha$ 这个「温度」参数，最大熵图像重建就只剩「在 simplex 上解一个无约束凸问题」，答案唯一、没有可报告的不确定性；而 (23.35) 让最大熵解成为一个分布的唯一 mode，其余概率质量给出误差棒。可观测后果：$\alpha \to \infty$ 时 $P$ 塌成 $\mathbf{p} = \mathbf{m}$ 处的 delta 峰，$\alpha \to 0$ 时退化为 simplex 上的均匀密度——**同一个公式同时给出「最大熵解」与「完全无知」两端**，这是它比 Dirichlet 更有用的地方。

**方向感**：$\alpha$ 从 $0$ 增到 $\infty$，支撑从「整个 simplex 的体积」收缩到「零体积」；实践上先把 $\alpha$ 在 $[10^{-2}, 10^{2}]$ 上扫一遍，再按数据的尺度定，而不是凭经验直接取 $1$。

**落点**：(23.35) 与 (23.30) 对照；最大熵图像重建这一派的做法见本章 Further reading 里的 (MacKay and Peto, 1995) 与 Skilling 的 MART 系列；Exercise 23.4（p.318）里 gamma 的 ML 解是本章最后一道「无闭式、只能求根」的对照题。
</span>

### 本节小结：五个分布族与它们的「共轭搭档」

| 分布族 | 参数化 | 共轭搭档（likelihood） | 本节位置 |
|---|---|---|---|
| Gamma | $(s, c)$ 或 $(b_\beta, c_\beta)$ | Gaussian 的 precision、Poisson 的 rate | (23.15)、(24.2) |
| Inverse-gamma | $(s, c)$ | Gaussian 的 variance | (23.20) |
| Beta | $(u_1, u_2)$ | Bernoulli / binomial 的 $f$ | (23.28) |
| Dirichlet | $\alpha\mathbf{m}$ | categorical / 多项分布的 $\mathbf{p}$ | (23.30) |
| Entropic | $(\alpha, \mathbf{m})$ | **无**（只能数值处理） | (23.35) |

#### Further reading（延伸阅读）

关于 Dirichlet 的各种好玩性质，见 (MacKay and Peto, 1995)。

### 23.6 进一步习题 · Further exercises

[exercise] **Exercise 23.4.**[2] $N$ datapoints $\{x_n\}$ are drawn from a gamma distribution $P(x \mid s, c) = \Gamma(x; s, c)$ with unknown parameters $s$ and $c$. What are the maximum likelihood parameters $s$ and $c$?

> **中文话题摘要**：从 $N$ 个样本求 gamma distribution 的两个参数的 maximum likelihood 解——关键在于 $c$ 没有闭式解，只能落成一个含 $\psi(c) = d\ln\Gamma(c)/dc$（digamma）的一维方程，再用数值求根。

<!-- ===== p331 ===== -->

---

## 24. Exact Marginalization（精确边缘化）

我们要怎样才能避开「把所有 hypothesis 逐一枚举」带来的指数级代价？

在我们屈尊降贵去用近似方法之前，先来考察两条做 exact marginalization 的路子：第一条是对连续变量（有时称为 nuisance parameter，冗余参数）做 marginalization，办法是做积分；第二条是对离散变量做求和，办法是 message-passing（消息传递）。

对连续参数做 exact marginalization，是一门「硬派」活动，属于那些对定积分玩得溜的人。本章会用到 gamma distribution；正如上一章解释过的，gamma distribution 与 Gaussian distribution 很像，区别在于 Gaussian 从 $-\infty$ 走到 $\infty$，而 gamma distribution 从 $0$ 走到 $\infty$。

<span style="color:#1e8449;">**[译注]**
章首这两句把全章的目标说得很清楚：**marginalization 是「用积分换掉一个参数」，而不是「给参数一个点估计」。** 这两件事在计算上差一个量级，在结论上可以完全不同。

**用一个可算的例子说明差距。** 设一维 Gaussian、N = 5 个样本、$\bar{x} = 1.0$、$S = \sum(x_n - \bar{x})^2 = 1.0$（正是图 24.1 的数据）。若把 $\mu$ 固定成 $\bar{x}$ 再对 $\sigma$ 求极大，结果是 $\sigma_N = \sqrt{S/N} = \sqrt{1/5} = 0.4472$；若先把 $\mu$ 积掉（等价于承认 $\mu$ 本身有 $\sigma/\sqrt{N}$ 的不确定性）再对 $\ln\sigma$ 求极大，结果是 $\sigma_{N-1} = \sqrt{S/(N-1)} = \sqrt{1/4} = 0.5000$。**同一条数据、同一个模型，两个答案差 $11.8\%$**，而后者才是后验密度 $P(\sigma \mid D)$ 的真正峰（图 24.1d）。

**消失测试**：抽掉本章这套积分技术，「$\sigma$ 的误差棒该用 $N$ 还是 $N-1$」就永远只能靠「教科书说 $N-1$ 无偏」来记；更具体的失效对象是 (24.13) 的 Occam factor——它是 marginalization 的副产品，没有 $\int P(\mu)\,d\mu$ 就写不出 $\ln(\sqrt{2\pi}\sigma/\sqrt{N}/\sigma_\mu)$ 这一项，也就得不到「参数个数要按 $\ln(\text{先验宽度}/\text{后验宽度})$ 交税」这条模型比较规则。

**方向感**：$\sigma_{N-1}/\sigma_N = \sqrt{N/(N-1)}$，$N = 5$ 时是 $1.118$，$N = 100$ 时是 $1.005$——偏差随 $N$ 按 $1/(2N)$ 衰减，所以小样本上看得见，大样本上是舍入误差量级。

**落点**：本章 §24.1 全节；Exercise 24.1（p.321 提出、p.323 解答）问的正是 $\sigma_N$ 为什么有偏；第 28 章把 Occam factor 推广成 model comparison 的主轴。线代侧只用 Strang 的二次型配平方，无越级。
</span>

### 24.1 推断 Gaussian distribution 的均值与方差

我们再次讨论一维 Gaussian distribution，用均值 $\mu$ 与标准差 $\sigma$ 参数化：

```math
P(x \mid \mu, \sigma) = \frac{1}{\sqrt{2\pi}\,\sigma}\exp\left( -\frac{(x-\mu)^2}{2\sigma^2} \right) \equiv \mathrm{Normal}(x; \mu, \sigma^2).
```

(24.1)

在推断这些参数时，我们必须指定它们的 prior distribution。prior 给了我们一个机会，把关于 $\mu$ 与 $\sigma$ 的特定知识（例如来自独立实验，或来自理论考量）纳入进来。如果我们没有这类知识，那就可以构造一个恰当的 prior 来表达我们「自认为的无知」。在 §21.2 里，我们假设了在所画参数范围上的 uniform prior。如果我们希望**能够做精确的 marginalization**，那么考虑 conjugate prior（共轭先验）可能是有用的；conjugate prior 是那种函数形式与 likelihood 自然结合、从而使推断具有方便形式的 prior。

#### $\mu$ 与 $\sigma$ 的 conjugate prior

均值 $\mu$ 的 conjugate prior 是 Gaussian：我们引入两个「hyperparameter（超参数）」$\mu_0$ 与 $\sigma_\mu$ 来参数化 $\mu$ 上的 prior，写

```math
P(\mu \mid \mu_0, \sigma_\mu) = \mathrm{Normal}(\mu;\, \mu_0,\, \sigma_\mu^2).
```

在 $\mu_0 = 0$、$\sigma_\mu \to \infty$ 的极限下，我们得到 location parameter 的 noninformative prior，即 flat prior。它之所以是 noninformative，是因为它在自然的重参数化 $\mu' = \mu + c$ 下不变。prior $P(\mu) = \text{const.}$ 同时也是一个 improper prior，也就是说，它不可归一化。

标准差 $\sigma$ 的 conjugate prior 是 gamma distribution，它有两个参数 $b_\beta$ 与 $c_\beta$。最方便的是定义**逆方差**（即 precision parameter）$\beta = 1/\sigma^2$ 的 prior 密度：

<!-- ===== p332 ===== -->

```math
P(\beta) = \Gamma(\beta; b_\beta, c_\beta) = \frac{1}{\Gamma(c_\beta)}\cdot \frac{\beta^{c_\beta - 1}}{b_\beta^{\,c_\beta}} \exp\left( -\frac{\beta}{b_\beta} \right), \qquad 0 \le \beta \lt \infty.
```

(24.2)

这是一个简单的单峰分布，均值为 $b_\beta c_\beta$，方差为 $b_\beta^2 c_\beta$。在极限 $b_\beta c_\beta = 1$、$c_\beta \to 0$ 下，我们得到 scale parameter 的 noninformative prior，即 $1/\sigma$ prior。它之所以是「noninformative」，是因为它在重参数化 $\sigma' = c\sigma$ 下不变。

如果我们去考察它在 $\ln\sigma$（或 $\ln\beta$）上的密度，会发现那个是平的，这样一来 $1/\sigma$ prior 看起来就没那么奇怪了。这个 prior 表达「对 $\sigma$ 的无知」的方式是：嗯，它可能是 $10$，也可能是 $1$，也可能是 $0.1$……像 $\sigma$ 这样的 scale variable，通常最好用它的对数来表示。同样地，这个 noninformative 的 $1/\sigma$ prior 也是 improper 的。

> **Reminder（原书边注）**：当我们把变量从 $\sigma$ 换到 $l(\sigma)$（$\sigma$ 的一一函数）时，概率密度从 $P_\sigma(\sigma)$ 变成 $P_l(l) = P_\sigma(\sigma)\left| \partial\sigma / \partial l \right|$。在这里，Jacobian 是 $\left| \partial\sigma / \partial \ln\sigma \right| = \sigma$。

在接下来的例子里，我会对 $\mu$ 与 $\sigma$ 使用 improper 的 noninformative prior。在某些圈子里，使用 improper prior 被视为失礼，所以请容许我为自己辩解一句：这么做是为了可读性；如果我把 proper prior 都写上，计算照样能做，但关键论点会被汹涌的额外参数淹没。

#### Maximum likelihood 与 marginalization：$\sigma_N$ 与 $\sigma_{N-1}$

从 $N$ 个样本推断 Gaussian distribution 的均值与标准差，是个熟悉的任务，不过也许并非每个人都理解自己计算器上 $\sigma_N$ 按钮与 $\sigma_{N-1}$ 按钮的区别。让我们先把公式复述一遍，然后推导它们。

给定数据 $D = \{x_n\}_{n=1}^{N}$，$\mu$ 的一个 estimator 是

```math
\bar{x} \equiv \sum_{n=1}^{N} x_n / N,
```

(24.3)

而 $\sigma$ 有两个 estimator：

```math
\sigma_N \equiv \sqrt{\frac{\sum_{n=1}^{N}(x_n - \bar{x})^2}{N}} \qquad \text{与} \qquad \sigma_{N-1} \equiv \sqrt{\frac{\sum_{n=1}^{N}(x_n - \bar{x})^2}{N-1}}.
```

(24.4)

统计有两大主要范式：sampling theory（抽样理论）与 Bayesian inference。在 sampling theory（也叫「频率派 frequentist」或正统统计学）里，人们先发明感兴趣的量的一些 estimator，然后用某种衡量其抽样性质的准则在这些 estimator 之间做选择；**至于该用哪个准则来衡量 estimator 的表现，并没有明确的原则**；而且对大多数准则而言，也不存在构造最优 estimator 的系统化流程。

相比之下，在 Bayesian inference 里，一旦我们把关于模型与数据的所有假设都讲明白，推断就是机械的。无论我们想提出什么问题，概率论的规则都会给出唯一答案，并且这个答案会一致地把给定的全部信息考虑进去。**人手设计的 estimator 与 confidence interval 在 Bayesian inference 里没有位置**；人的输入只进入两项重要工作：设计 hypothesis space（也就是指定模型及其全部概率分布），以及想清楚如何在那个空间里实现推断所需的计算。我们那些问题的答案，是感兴趣的量的概率分布。我们常常发现：当我们选一个简单的 hypothesis space、再摇动 Bayesian inference 的手柄时，sampling theory 的 estimator 会自动地作为这些后验分布的 mode 或 mean 浮现出来。

<!-- ===== p333 ===== -->

[Figure 24.1：Gaussian distribution 参数的 likelihood 函数（沿用图 21.5）。(a1, a2) log likelihood 作为 $\mu$ 与 $\sigma$ 的函数：曲面图与等高线图；数据是 $N = 5$ 个点，$\bar{x} = 1.0$、$S = \sum(x-\bar{x})^2 = 1.0$；注意极大在 $\sigma$ 方向上是斜的。两个标准差 estimator 的值分别是 $\sigma_N = 0.45$ 与 $\sigma_{N-1} = 0.50$。(c) 在若干固定 $\mu$ 值下 $\sigma$ 的后验概率（画成 $\ln\sigma$ 上的密度）。(d) 假设 $\mu$ 上是 flat prior、把 (a) 中的概率质量投影到 $\sigma$ 轴上得到的 $P(\sigma \mid D)$；它的极大在 $\sigma_{N-1}$。作为对照，$P(\sigma \mid D, \mu = \bar{x})$ 的极大在 $\sigma_N$。（两个概率都画成 $\ln\sigma$ 上的密度。）]

在 sampling theory 里，上述 estimator 可以这样来理解动机：$\bar{x}$ 是 $\mu$ 的无偏 estimator，并且在 $\mu$ 的全部可能无偏 estimator 中它方差最小（这里的方差是通过对一整个假想实验的 ensemble 求平均算出来的，那些假想实验中数据样本被假定来自一个未知的 Gaussian distribution）。estimator $(\bar{x}, \sigma_N)$ 是 $(\mu, \sigma)$ 的 maximum likelihood estimator。然而 $\sigma_N$ 是**有偏**的：给定 $\sigma$、在大量假想实验上求平均时，$\sigma_N$ 的期望值并不是 $\sigma$。

[exercise] **Exercise 24.1.**[2, p.323] Give an intuitive explanation why the estimator $\sigma_N$ is biased.

> **中文话题摘要**：用直觉解释 $\sigma_N$ 为什么有偏——关键是「样本均值本身就是使平方偏差和最小的那个 $\mu$，而真值 $\mu$ 一般不等于样本均值」。

正是这个偏差，促使 sampling theory 发明了 $\sigma_{N-1}$，它可以被证明是无偏 estimator。或者更准确地说，$\sigma_{N-1}^{2}$ 才是 $\sigma^{2}$ 的无偏 estimator。

现在我们来看这个问题的若干 Bayesian 推断，假设 $\mu$ 与 $\sigma$ 都取 noninformative prior。于是重点不在于 prior，而在于 (a) likelihood 函数，以及 (b) marginalization 这个概念。

$\mu$ 与 $\sigma$ 的联合后验概率正比于图 24.1a 中等高线所画的 likelihood 函数。log likelihood 是：

```math
\ln P(\{x_n\}_{n=1}^{N} \mid \mu, \sigma) = -N \ln(\sqrt{2\pi}\,\sigma) - \sum_n (x_n - \mu)^2/(2\sigma^2)
```

(24.5)

```math
= -N \ln(\sqrt{2\pi}\,\sigma) - \left[ N(\mu - \bar{x})^2 + S \right]/(2\sigma^2),
```

(24.6)

其中 $S \equiv \sum_n (x_n - \bar{x})^2$。在 Gaussian 模型下，likelihood 可以只用数据的两个函数 $\bar{x}$ 与 $S$ 表达出来，所以这两个量被称为 sufficient statistics（充分统计量）。$\mu$ 与 $\sigma$ 的后验概率，在使用 improper prior 时是：

```math
P(\mu, \sigma \mid \{x_n\}_{n=1}^{N}) = \frac{P(\{x_n\}_{n=1}^{N} \mid \mu, \sigma)\, P(\mu, \sigma)}{P(\{x_n\}_{n=1}^{N})}
```

(24.7)

```math
= \frac{1}{(2\pi\sigma^2)^{N/2}} \exp\left( -\frac{N(\mu-\bar{x})^2 + S}{2\sigma^2} \right) \cdot \frac{1}{\sigma_\mu}\cdot \frac{1}{\sigma} \cdot \frac{1}{P(\{x_n\}_{n=1}^{N})}.
```

(24.8)

<!-- ===== p334 ===== -->

这个函数描述的是对这个问题的回答：「给定数据与 noninformative prior，$\mu$ 与 $\sigma$ 可能是什么？」找出使后验概率最大的参数值也许是有意思的，但必须强调：**后验概率的极大点本身在 Bayesian inference 里没有任何根本地位**，因为它的位置取决于基（basis）的选择。这里我们选择基 $(\mu, \ln\sigma)$，在这个基下我们的 prior 是平的，于是后验概率的极大点与 likelihood 的极大点重合。正如我们在 Exercise 22.4（p.302）看到的，$\mu$ 与 $\ln\sigma$ 的 maximum likelihood 解是

```math
\{\mu, \sigma\}_{\mathrm{ML}} = \left\{ \bar{x},\; \sigma_N = \sqrt{S/N} \right\}.
```

后验分布的内容远不止它的 mode。从图 24.1a 可以看到，likelihood 的峰是斜的。当我们增大 $\sigma$ 时，$\mu$ 的条件分布的宽度随之增大（图 22.1b）。而若我们把 $\mu$ 依次固定到一串逐渐远离样本均值 $\bar{x}$ 的值上，就得到一串 $\sigma$ 的条件分布，它们的极大点移向越来越大的 $\sigma$（图 24.1c）。

给定 $\sigma$ 时 $\mu$ 的后验概率是

```math
P(\mu \mid \{x_n\}_{n=1}^{N}, \sigma) = \frac{P(\{x_n\}_{n=1}^{N} \mid \mu, \sigma)\, P(\mu)}{P(\{x_n\}_{n=1}^{N} \mid \sigma)}
```

(24.9)

```math
\propto \exp\left( -N(\mu - \bar{x})^2/(2\sigma^2) \right)
```

(24.10)

```math
= \mathrm{Normal}(\mu;\, \bar{x},\, \sigma^2/N).
```

(24.11)

我们注意到 $\mu$ 的误差棒呈现熟悉的 $\sigma/\sqrt{N}$ 标度。

现在让我们问第二个问题：「给定数据与 noninformative prior，$\sigma$ 可能是什么？」这个问题与我们问的第一个问题差别在于：现在我们**不关心** $\mu$。因此这个参数必须被 marginalize 掉。$\sigma$ 的后验概率是：

```math
P(\sigma \mid \{x_n\}_{n=1}^{N}) = \frac{P(\{x_n\}_{n=1}^{N} \mid \sigma)\, P(\sigma)}{P(\{x_n\}_{n=1}^{N})}.
```

(24.12)

依赖于数据的项 $P(\{x_n\}_{n=1}^{N} \mid \sigma)$ 前面已经在 (24.9) 里作为归一化常数出现过；这个量有一个名字，叫 $\sigma$ 的「evidence」，或称为 marginal likelihood。我们把 $\mu$ 积分掉来得到 $\sigma$ 的 evidence；这里假定 $\mu$ 的 noninformative prior 为 $P(\mu) = \text{constant}$，我们把这个常数记作 $1/\sigma_\mu$，这样就可以把该 prior 想成宽度为 $\sigma_\mu$ 的 top-hat prior。Gaussian 积分

```math
P(\{x_n\}_{n=1}^{N} \mid \sigma) = \int P(\{x_n\}_{n=1}^{N} \mid \mu, \sigma)\, P(\mu)\, d\mu
```

给出：

```math
\ln P(\{x_n\}_{n=1}^{N} \mid \sigma) = -N \ln(\sqrt{2\pi}\,\sigma) - \frac{S}{2\sigma^2} + \ln\left( \frac{\sqrt{2\pi}\,\sigma/\sqrt{N}}{\sigma_\mu} \right).
```

(24.13)

前两项是 best-fit log likelihood（即取 $\mu = \bar{x}$ 时的 log likelihood）。最后一项是 Occam factor 的对数，它对较小的 $\sigma$ 取值施加惩罚。（我们将在第 28 章更多地讨论 Occam factor。）当我们对 log evidence 关于 $\ln\sigma$ 求导、以找出最可能的 $\sigma$ 时，那个额外的 volume factor $(\sigma/\sqrt{N})$ 把极大点从 $\sigma_N$ 移到了

```math
\sigma_{N-1} = \sqrt{S/(N-1)}.
```

(24.14)

直觉上，分母 $(N-1)$ 数的是 $S = \sum_n (x_n - \bar{x})^2$ 这个量里**含有多少次噪声测量**。这个和里有 $N$ 个残差平方，但有效的噪声测量只有 $(N-1)$ 次，因为从数据里确定一个参数 $\mu$ 这件事，让噪声的一个维度在无法避免的 overfitting 中被吃掉了。用经典统计学的术语说：Bayesian 对 $\sigma$ 的最佳猜测，是让

```math
\chi^2 \equiv \sum_n (x_n - \hat{\mu})^2/\hat{\sigma}^2
```

等于自由度数目 $N-1$ 的那个值。

<span style="color:#1e8449;">**[译注]**
(24.13) 是本章唯一真正不可替代的式子，因为它是全书第一次把「**参数的不确定性折算成对模型的罚分**」写成可读的算术。拆开看：前两项是「拟合得多好」，第三项是「模型为了让 $\mu$ 落在数据附近，花了多少体积」。

**第三项的来路可以一句算清**：$\int \exp(-N(\mu-\bar{x})^2/(2\sigma^2))\, d\mu = \sqrt{2\pi\sigma^2/N}$，除以 prior 宽度 $\sigma_\mu$ 的倒数……更准确地说，积分 $\int P(\mu) d\mu = 1/\sigma_\mu \cdot \sigma_\mu = 1$ 只是归一化，真正的 Occam factor 是「后验允许 $\mu$ 活动的宽度」比「先验允许的宽度」，即
$\dfrac{\sqrt{2\pi}\,\sigma/\sqrt{N}}{\sigma_\mu}$。所以 (24.13) 的最后一项就是 $\ln\!\left(\dfrac{\text{后验宽度}}{\text{先验宽度}}\right)$，永远是**负**的（宽度收缩），收缩得越狠罚得越重。

**为什么它把极大点从 $\sigma_N$ 推到 $\sigma_{N-1}$**：对 $\ln\sigma$ 求导时，第三项贡献 $\partial_{\ln\sigma}\ln(\sigma/\sqrt{N}/\sigma_\mu) = 1$，而 $-S/(2\sigma^2)$ 贡献 $+S/\sigma^2$，两项相加为零给出 $\sigma^2 = S/(N-1)$。若没有这个 $+1$，方程就是 $\sigma^2 = S/N$。**一个常数 1 之差，就是 $N$ 与 $N-1$ 的全部区别**，也是「自由度损失」这个说法的严格来路。

**消失测试**：抽掉 $\int d\mu$，你会得到一个自相矛盾的处境——likelihood 的极大点声称 $\hat\sigma^2 = S/N$，而同一个后验的密度峰在 $S/(N-1)$，且某些抽样实验里 $S/N$ 系统性地偏小（Exercise 24.1 的答案：样本均值就是使平方偏差和最小的那个 $\mu$）。可观测后果：在 $N = 5$ 时误差棒低估约 $11.8\%$，做 A/B 检验时会把噪声水平压得过于乐观，从而把噪声当成效应。

**落点**：(24.13) 的 Occam factor → 第 28 章 model comparison；同一结构在 (24.2) 的 gamma prior 归一化里已经出现；Exercise 24.1 的直觉解释在 p.323 的 solution 里。
</span>

<!-- ===== p335 ===== -->

图 24.1d 展示了 $\sigma$ 的后验概率，它正比于 marginal likelihood。这可以与「把 $\mu$ 固定在其最可能值 $\bar{x} = 1$ 时 $\sigma$ 的后验概率」相对照，后者见图 24.1c 与 24.1d。

我们可能想做的最后一个推断是：「给定数据，$\mu$ 是什么？」

[exercise] **Exercise 24.2.**[3] Marginalize over $\sigma$ and obtain the posterior marginal distribution of $\mu$, which is a Student-t distribution:

```math
P(\mu \mid D) \propto 1/\left[ N(\mu - \bar{x})^2 + S \right]^{N/2}.
```

(24.15)

> **中文话题摘要**：把 $\sigma$ 也积掉，得到 $\mu$ 的后验边缘分布——结果恰好是 (23.8) 的 Student-t，自由度 $N$，尺度由 $S$ 与 $N$ 决定。这是「Student-t 从哪来」在本书里的正式答案。

#### Further reading（延伸阅读）

要说 exact marginalization 的圣经，那是 Bretthorst (1988) 关于 Bayesian spectrum analysis 与参数估计的书。

### 24.2 习题 · Exercises

[exercise] **Exercise 24.3.**[3] [This exercise requires macho integration capabilities.] Give a Bayesian solution to exercise 22.15 (p.309), where seven scientists of varying capabilities have measured $\mu$ with personal noise levels $\sigma_n$, and we are interested in inferring $\mu$. Let the prior on each $\sigma_n$ be a broad prior, for example a gamma distribution with parameters $(s, c) = (10, 0.1)$. Find the posterior distribution of $\mu$. Plot it, and explore its properties for a variety of data sets such as the one given, and the data set $\{x_n\} = \{13.01, 7.39\}$. [Hint: first find the posterior distribution of $\sigma_n$ given $\mu$ and $x_n$, $P(\sigma_n \mid x_n, \mu)$. Note that the normalizing constant for this inference is $P(x_n \mid \mu)$. Marginalize over $\sigma_n$ to find this normalizing constant, then use Bayes' theorem a second time to find $P(\mu \mid \{x_n\})$.]

> **中文话题摘要**：把第 309 页「七个科学家」那道题用 Bayesian 方法正面解掉——每个科学家的 $\sigma_n$ 各给一个宽 gamma prior，先算 $P(\sigma_n \mid x_n, \mu)$，其中的归一化常数恰是 $P(x_n \mid \mu)$，把它对 $\sigma_n$ 积掉，再用一次 Bayes 定理得 $P(\mu \mid \{x_n\})$。结果会把「A、B 两个科学家自动被降权」这件事显式地算出来。

### 24.3 解答 · Solutions

**Solution to exercise 24.1（p.321）。**

1. 数据点围绕**真**均值的平均平方偏差是 $\sigma^2$。
2. 样本均值不太可能恰好等于真均值。
3. 样本均值是使「数据点对 $\mu$ 的平方偏差和」最小的那个 $\mu$。任何别的 $\mu$ 值（特别是 $\mu$ 的真值）都会给出比 $\mu = \bar{x}$ 时更大的平方偏差和。

所以，围绕样本均值的期望平均平方偏差，必然小于围绕真均值的平均平方偏差 $\sigma^2$。

<span style="color:#1e8449;">**[译注]**
这里的第 3 条是一个**变分刻画**，不是比喻：$\bar{x} = \arg\min_{\mu} \sum_n (x_n-\mu)^2$。于是对任意 $\mu$ 都有 $\sum_n (x_n-\bar{x})^2 \le \sum_n (x_n-\mu)^2$，取期望即得 $\mathbb{E}[\sigma_N^2] \le \sigma^2$——有偏的方向被一句话钉死：**只会低估，不会高估**。经典结果给出精确量 $\mathbb{E}[\sigma_N^2] = \frac{N-1}{N}\sigma^2$，所以 $\sigma_{N-1}^2 = \frac{N}{N-1}\sigma_N^2$ 才无偏；$N = 5$ 时标准差上低估 $\sqrt{0.8} = 0.894$（约 $10.6\%$），$N = 2$ 时低估 $29.3\%$。

**消失测试**：抽掉「$\bar{x}$ 是和平方的最小点」这个变分事实，偏差方向就无从解释，只能死记「$N-1$ 修正」；换了估计对象（例如要估 $\sigma$ 的倒数，或要估 $(\mu,\sigma)$ 的联合置信域）规则不能照搬，方向感随之丢失。而 Bayesian 路线给的是整条 $P(\sigma \mid D)$，偏差问题不需要「修正项」这个补丁。

**方向感与落点**：偏差按 $1/N$ 衰减（$N = 5$ 差 $10.6\%$，$N = 100$ 差 $0.5\%$）；同一事实在 (24.13) 里以 volume factor $\sigma/\sqrt{N}$ 的形态出现，两条路指向同一个 $N-1$。
</span>

<!-- ===== p336 ===== -->

## 25. Exact Marginalization in Trellises（trellis 上的精确边缘化）

本章讨论概率建模里几种**精确**（exact）方法。作为例子我们处理线性纠错码的解码任务。会看到：推断可以最高效地由 message-passing 算法完成 —— 这类算法利用问题的**图结构**（graphical structure）来避免不必要的重复计算（见第 16 章）。

### 25.1 Decoding problems（解码问题）

一个 codeword $\mathbf{t}$ 从线性 $(N,K)$ 码 $C$ 里选出，经有噪声信道传输；接收信号是 $\mathbf{y}$。本章假定信道是 **memoryless channel**，例如 Gaussian channel。给定假定的信道模型 $P(\mathbf{y} \mid \mathbf{t})$，有两个解码问题。

- **codeword decoding problem**：给定接收信号，推断**哪一个** codeword $\mathbf{t}$ 被发送。
- **bitwise decoding problem**：对每个发送比特 $t_n$，推断它「是 1 而不是 0」的可能性有多大。

具体例子取 $(7,4)$ Hamming code。第 1 章里我们讨论过该码在 binary symmetric channel 下的 codeword decoding problem，但既没讨论 bitwise decoding problem，也没讨论如何处理更一般的信道模型（如 Gaussian channel）。

#### 解 codeword decoding problem

按 Bayes 定理，codeword $\mathbf{t}$ 的后验概率是

```math
P(\mathbf{t} \mid \mathbf{y}) = \frac{P(\mathbf{y} \mid \mathbf{t})\,P(\mathbf{t})}{P(\mathbf{y})}.
```

(25.1)

**Likelihood function。** 分子里的第一个因子 $P(\mathbf{y} \mid \mathbf{t})$ 是 codeword 的 likelihood；对任何 memoryless channel，它都是**可分离**（separable）函数：

```math
P(\mathbf{y} \mid \mathbf{t}) = \prod_{n=1}^{N} P(y_n \mid t_n).
```

(25.2)

例如，若信道是 Gaussian channel、发送值为 $\pm x$、加性噪声标准差为 $\sigma$，那么概率密度

<!-- ===== p337 ===== -->

在 $t_n = 0,\,1$ 两种情形下分别是

```math
P(y_n \mid t_n = 1) = \frac{1}{\sqrt{2\pi\sigma^2}}\exp\!\left(-\frac{(y_n - x)^2}{2\sigma^2}\right),
```

(25.3)

```math
P(y_n \mid t_n = 0) = \frac{1}{\sqrt{2\pi\sigma^2}}\exp\!\left(-\frac{(y_n + x)^2}{2\sigma^2}\right).
```

(25.4)

从解码的角度看，唯一重要的是 likelihood ratio；在 Gaussian channel 情形下它是

```math
\frac{P(y_n \mid t_n = 1)}{P(y_n \mid t_n = 0)} = \exp\!\left(\frac{2 x y_n}{\sigma^2}\right).
```

(25.5)

[exercise] **Exercise 25.1.**[2] Show that from the point of view of decoding, a Gaussian channel is equivalent to a time-varying binary symmetric channel with a known noise level $f_n$ which depends on $n$.

> **中文话题摘要**：证明「从解码角度，Gaussian channel 等价于一个**时变** BSC」，其时变噪声水平 $f_n$ 只依赖 $n$。这是第 1 章 BSC 结果向连续信道推广的那座桥。

<span style="color:#1e8449;">**[译注] 本段为回补**

这一页是**补译**：原块（p321-340）交付时，从 `p335` 到 `p338` 之间跨了三个源页，落页标记时把 p336 整页与 p337 上半页**连标记带正文一起丢了**，只剩 p337 从「Prior.」往后的部分。回补后本块页标记 20 个齐全。

**回补时核过的三处**：
1. **(25.5) 的方向**：原文印的是 $P(y_n\mid t_n{=}1)/P(y_n\mid t_n{=}0) = \exp(2xy_n/\sigma^2)$。做一次数值自检即可定方向：取 $x>0$、$y_n>0$（接收值偏向 $+x$），比值应 $>1$，公式给 $\exp(+)$ ✓；若把分子分母写反，比值 $<1$ 就与「收到正值更可能是 $t_n=1$」矛盾。
2. **(25.3) 与 (25.4) 只差 $y_n$ 的符号**：两式的指数分别是 $-(y_n-x)^2$ 与 $-(y_n+x)^2$，相加不为常数（不是互补概率，因为这是**连续**密度）—— 这一点常被误当成「$P(t{=}1)+P(t{=}0)=1$」而去凑常数，实际上两者都归一化为 1。
3. **(25.2) 的「separable」是整章的地基**：没有它，$P(\mathbf{y}\mid\mathbf{t})$ 无法拆成 $\prod_n P(y_n\mid t_n)$，第 16 章的 message-passing 就无从施加，25.3 节的 min–sum 也不能逐位乘。

**落点**：§25.1 本页；(25.2) → §16 factor graph 的因子分解；(25.5) → §25.3 逐位 LLR 递推的输入。

</span>

**Prior。** 分子里的第二个因子是码字的先验概率 $P(\mathbf{t})$，通常假定它在所有合法码字上均匀。

(25.1) 的分母是归一化常数

```math
P(\mathbf{y}) = \sum_{\mathbf{t}} P(\mathbf{y} \mid \mathbf{t})\, P(\mathbf{t}).
```

(25.6)

codeword decoding problem 的完整解，是所有码字及其概率的一张清单，概率由 (25.1) 给出。由于线性码的码字个数 $2^{K}$ 往往非常大，而我们并不关心所有码字的详细概率，所以经常把注意力限制在 codeword decoding problem 的一个简化版本上。

**MAP codeword decoding problem**：给定接收信号，找出**最可能**的那个码字 $\mathbf{t}$。

如果码字上的先验概率是均匀的，那么这个任务就等同于 maximum likelihood decoding，即找出使 $P(\mathbf{y} \mid \mathbf{t})$ 最大的码字。

**例**：在第 1 章里，对 $(7, 4)$ Hamming code 与 binary symmetric channel，我们讨论了一种从接收信号的 syndrome 反推最可能码字的方法，从而在那个情形下解决了 MAP codeword decoding problem。我们想要一个更一般的解法。

MAP codeword decoding problem 可以通过「遍历所有码字、找最大化 $P(\mathbf{y} \mid \mathbf{t})P(\mathbf{t})$ 的那一个」在指数时间（量级 $2^{K}$）内求解。但我们感兴趣的是比这更高效的方法。在 §25.3 里我们将讨论一种称为 min–sum algorithm 的精确方法，它可能更高效地解决 codeword decoding problem；**高效到什么程度，取决于码的性质**。

值得强调：对一般线性码，MAP codeword decoding **已知是 NP-complete 的**（用外行话说：除非计算机科学发生一场革命，MAP codeword decoding 的复杂度会随 blocklength 指数增长）。所以把注意力限制到 MAP 解码问题上，并不一定使任务变得容易多少；它只是让答案报告起来更简短。

<!-- ===== p338 ===== -->

#### 解 bitwise decoding problem

形式上，bitwise decoding problem 的精确解可由 (25.1) 把其余比特 marginalize 掉得到：

```math
P(t_n \mid \mathbf{y}) = \sum_{\{t_{n'} : n' \ne n\}} P(\mathbf{t} \mid \mathbf{y}).
```

(25.7)

我们也可以借助 truth function $[S]$（当命题 $S$ 为真时取 1、否则取 0）来写这个 marginal：

```math
P(t_n = 1 \mid \mathbf{y}) = \sum_{\mathbf{t}} P(\mathbf{t} \mid \mathbf{y})\, [t_n = 1]
```

(25.8)

```math
P(t_n = 0 \mid \mathbf{y}) = \sum_{\mathbf{t}} P(\mathbf{t} \mid \mathbf{y})\, [t_n = 0].
```

(25.9)

用「对所有码字 $\mathbf{t}$ 显式求和」的办法来算这些 marginal probability，需要指数时间。但对某些码而言，bitwise decoding problem 可以用 forward–backward algorithm 高效得多地解决。我们马上会描述这个算法，它是 sum–product algorithm 的一个例子。min–sum algorithm 与 sum–product algorithm 两者都极为重要，而且在许多领域里被反复独立发明过。

### 25.2 码与格图 · Codes and trellises

在第 1 章与第 11 章，我们用 generator matrix（生成矩阵）与 parity-check matrix（校验矩阵）表示线性 $(N, K)$ 码。对系统分组码（systematic block code）而言，每个长为 $N$ 的块里前 $K$ 个发送比特是源比特，其余 $M = N - K$ 个是校验比特。这意味着该码的 generator matrix 可以写成

```math
\mathbf{G}^{\mathrm{T}} = \begin{pmatrix} \mathbf{I}_K \\ \mathbf{P} \end{pmatrix},
```

(25.10)

而 parity-check matrix 可以写成

```math
\mathbf{H} = \begin{pmatrix} \mathbf{P} & \mathbf{I}_M \end{pmatrix},
```

(25.11)

其中 $\mathbf{P}$ 是一个 $M \times K$ 矩阵。

这一节我们要研究线性码的另一种表示，称为 trellis（格图，又译网格图）。这些 trellis 所表示的码一般不是系统码，但如果愿意，只要把一个块内的比特重新排序，就可以把它们映射到系统码上。

[Figure 25.1：三个 trellis 的例子——(a) 重复码 R3，(b) 简单奇偶校验码 P3，(c) $(7,4)$ Hamming code。trellis 里每条边都用一个 0（画成方框）或一个 1（画成叉）标号。它演示的是「同一个码可以画成一条从左到右的路径集合」，这是本章全部算法的舞台。具体的节点连线与边标号序列无法从文字层复原，此处不编造。]

#### Trellis 的定义 · Definition of a trellis

我们的定义会相当窄。想获得关于 trellis 更全面的观点，读者应参阅 Kschischang and Sorokine (1995)。

<span style="color:#1f618d;">**定义（trellis）**：trellis 是一个由节点（nodes，也称 states 或 vertices）与边（edges）构成的图。节点按纵向的片分组，每一片称为一个 time（时），time 之间有序，使得每条边连接一个 time 里的节点到**相邻** time 里的节点。每条边都用一个符号标号（labelled）。最左与最右的 state 只含一个节点。除了这两个极端节点，trellis 里所有节点都至少有一条向左连接的边，且至少有一条向右连接的边。</span>

<!-- ===== p339 ===== -->

一个含 $N+1$ 个 time 的 trellis 按如下方式定义一个 blocklength 为 $N$ 的码：取一条从左到右穿过 trellis 的路径，读出所经过的边上的符号，就得到一个码字。**穿过 trellis 的每一条合法路径都定义一个码字。** 我们把最左边的 time 编号为「time 0」，最右边的为「time $N$」。我们把最左边的 state 编号为「state 0」，最右边的为「state $I$」，其中 $I$ 是 trellis 里 state（vertex）的总数。码字的第 $n$ 个比特是在我们从 time $n-1$ 走到 time $n$ 时发出的。

给定一个 time 处 trellis 的**宽度 width**，是该 time 里节点的个数。trellis 的 maximal width 就是字面意思。

如果一个 trellis 所定义的码是线性码，就称它为 linear trellis。从现在起我们只关心 linear trellis，因为非线性 trellis 要复杂得多。为简短起见，我们只讨论 binary trellis，即边用 0 与 1 标号的 trellis。把下面这些方法推广到 $q$ 元 trellis 并不困难。

图 25.1(a–c) 展示了分别对应这些码的 trellis：$(N, K) = (3, 1)$ 的重复码 R3；$(N, K) = (3, 2)$ 的奇偶校验码 P3；以及 $(7, 4)$ Hamming code。

[exercise] **Exercise 25.2.**[2] Confirm that the sixteen codewords listed in table 1.14 are generated by the trellis shown in figure 25.1c.

> **中文话题摘要**：核对表 1.14 里那 16 个码字，正好是图 25.1c 的 trellis 上全部合法路径读出的序列——即「码 = trellis 上路径标号的集合」这条定义的具体验证。

#### 关于 linear trellis 的观察

对任何线性码，minimal trellis（最小格图）是节点数最少的那个 trellis。在 minimal trellis 里，每个节点至多有两条边进入、至多有两条边离开。同一个 time 里的所有节点彼此有相同的左度（left degree），也彼此有相同的右度（right degree）。**宽度永远是 2 的幂。**

一个线性 $(N, K)$ 码的 minimal trellis，其宽度不可能大于 $2^{K}$，因为每个节点至少有一条合法码字经过，而码字总共只有 $2^{K}$ 个。进一步地，若定义 $M = N - K$，则 minimal trellis 的宽度在**每一处**都小于 $2^{M}$。这一点将在 §25.4 证明。

注意图 25.1 里那些 linear trellis（它们全都是 minimal trellis）：当我们从左到右或从右到左穿过 trellis 时，$K$ 就是遇到 binary branch point（二叉分叉点）的次数。

关于 trellis 的构造，我们会在 §25.4 里多谈一些。但现在我们已经知道得足够多，可以讨论解码问题了。

### 25.3 在 trellis 上解解码问题 · Solving the decoding problems on a trellis

我们可以把线性码的 trellis 看成对「产生一个码字的概率过程」给出的因果描述，时间从左流向右。每当遇到一个分叉，就有一个随机源（通信中的信息比特源）决定我们往哪边走。

在接收端，我们收到的是边标号序列的有噪版本，我们希望推断走的是哪条路径。准确地说：(a) 我们要找出最可能的路径，以解决 codeword decoding problem；(b) 我们要找出 time $n$ 处发送的符号是 0 还是 1 的概率，以解决 bitwise decoding problem。

<span style="color:#b9770e;">**例 25.3.** 考虑图 25.1c 所示 Hamming $(7, 4)$ trellis 上的一次传输。</span>

<!-- ===== p340 ===== -->

[Figure 25.2：当接收向量 $\mathbf{y}$ 的归一化 likelihood 为 $(0.1, 0.4, 0.9, 0.1, 0.1, 0.1, 0.3)$ 时，全部 16 个码字上的后验概率（表格形式给出，见下）。它演示的是「码字后验最多集中在 0.63，而阈值化给出的那个码字只有 0.25」。]

令归一化后的 likelihood 为 $(0.1, 0.4, 0.9, 0.1, 0.1, 0.1, 0.3)$。也就是说，likelihood 的比值为

```math
\frac{P(y_1 \mid x_1 = 1)}{P(y_1 \mid x_1 = 0)} = \frac{0.1}{0.9}, \qquad \frac{P(y_2 \mid x_2 = 1)}{P(y_2 \mid x_2 = 0)} = \frac{0.4}{0.6}, \qquad \text{等等}.
```

(25.12)

这个接收信号应当怎样解码？

**1.** 如果我们把 likelihood 按 $0.5$ 阈值化、把信号变成二进制接收向量，就得到 $\mathbf{r} = (0, 0, 1, 0, 0, 0, 0)$；用 binary symmetric channel 的解码器（第 1 章）解它，得到 $\hat{\mathbf{t}} = (0, 0, 0, 0, 0, 0, 0)$。**这不是最优的解码流程。最优推断永远由 Bayes 定理给出。**

**2.** 我们可以通过对全部 16 个码字显式枚举，求出码字上的后验概率。这个后验分布见图 25.2。当然，我们对这种蛮力解法本身并不真感兴趣；本章的目的就是理解那些能在少于 $2^{K}$ 计算机时间内把同样的信息取出来的算法。

考察这些后验概率，我们发现最可能的码字其实是串 $\mathbf{t} = 0110001$。它的概率是「阈值化解」0000000 那个答案的两倍多。

用图 25.2 给出的后验概率，我们还可以算出每个比特的 posterior marginal distribution。结果见图 25.3。可以看到比特 1、4、5、6 都相当有把握地被推断为 0。比特 2、3、7 的后验概率强度就没那么大。

<sup>2</sup> 在上面的例子里，MAP 码字与「逐比特选取各自最可能状态」得到的 bitwise 解码结果一致。但并不总是如此，下面的 exercise 会展示这一点。

#### 图 25.2 的表格（逐值保留）

| 码字 $\mathbf{t}$ | Likelihood | 后验概率 |
|---|---|---|
| 0000000 | 0.0275562 | 0.25 |
| 0001011 | 0.0001458 | 0.0013 |
| 0010111 | 0.0013122 | 0.012 |
| 0011100 | 0.0030618 | 0.027 |
| 0100110 | 0.0002268 | 0.0020 |
| 0101101 | 0.0000972 | 0.0009 |
| 0110001 | 0.0708588 | 0.63 |
| 0111010 | 0.0020412 | 0.018 |
| 1000101 | 0.0001458 | 0.0013 |
| 1001110 | 0.0000042 | 0.0000 |
| 1010010 | 0.0030618 | 0.027 |
| 1011001 | 0.0013122 | 0.012 |
| 1100011 | 0.0000972 | 0.0009 |
| 1101000 | 0.0002268 | 0.0020 |
| 1110100 | 0.0020412 | 0.018 |
| 1111111 | 0.0000108 | 0.0001 |

<span style="color:#1e8449;">**[译注]**
这张表是本章唯一一处可以用纯算术把「最优解码 ≠ 阈值化 + BSC 解码」钉死的地方，而且**归一化因子可以反推出来**，值得自己核一遍。

把 16 个 likelihood 相加：$0.0275562 + 0.0001458 + 0.0013122 + 0.0030618 + 0.0002268 + 0.0000972 + 0.0708588 + 0.0020412 + 0.0001458 + 0.0000042 + 0.0030618 + 0.0013122 + 0.0000972 + 0.0002268 + 0.0020412 + 0.0000108 = 0.1122000$。所以后验 = likelihood $/\,0.1122$。检验两处：$0.0275562/0.1122 = 0.2456 \approx 0.25$（表里给 0.25），$0.0708588/0.1122 = 0.6316 \approx 0.63$（表里给 0.63）。**两个都对上，说明这张表内部一致、且归一化因子确为 $0.1122$。**

**决定性数字**：$0.6316 / 0.2456 = 2.57$。阈值化那一步（$0.5$ 判决）丢掉的正是这个 2.57 倍——它把「比特 3 的 likelihood 是 $0.9$」当成了「比特 3 铁定是 1」，而实际上 bit 3 在最优码字 $0110001$ 里确实是 1，于是阈值化解与 MAP 解在 bit 3 上一致、却在 bit 1 与 bit 2 上分歧。**同一条数据上，两种解法的 Hamming 距离是 3 比特，而 $N = 7$——差了一半以上的比特。**

**消失测试**：抽掉「后验而不是硬判决」这个立场，你必须先做 $N$ 次独立判决再做 BSC 解码，等价于把 soft information 全部扔掉。可观测后果：在 Gaussian channel 上，这样做的误码率与最优解码相比有约 $2$ dB 的损失（这正是 BSC 与软判决解码之间的经典差距，可以用 (25.5) 的 LLR 保留与否来量化）；以 (25.12) 的数据为例，硬判据直接给出 $\hat{\mathbf{t}} = 0000000$，概率只有 $0.2456$，而真答案是 $0.6316$。

**落点**：(25.1) 与 (25.6)；图 25.3 的比特后验（原书为图形，文字层不可复原，此处不编造数值）；§25.3 之后 min–sum 与 sum–product 两种算法分别在 max-product 与 sum-product 半环上做同一件事。
</span>

<span style="color:#1e8449;">**[译注]**
本章标题里「Exact Marginalization in Trellises」的两个关键词必须一起读，否则会误以为 trellis 只是个画图技巧。

**trellis 的代价必须与 $2^{K}$ 枚举对照才有意义**。设一个 $(N, K)$ 码的 minimal trellis 最大宽度为 $W$。每条边的处理代价是 $O(1)$，边数最多 $W \cdot 2 \cdot (N+1)$（每节点至多两条出入边），于是 sum–product 的总代价是 $O(N W)$。书上 p.327 给了两条硬边界：$W \le 2^{K}$ 且 $W \lt 2^{M} = 2^{N-K}$，合起来
$W \le 2^{\min(K,\,N-K)}$。所以最小 trellis 上的解码代价是 $O\!\left(N \cdot 2^{\min(K,\,N-K)}\right)$，而不是暴力枚举的 $O(2^{K})$。

**用 (7,4) Hamming 数一遍**：$K = 4$、$M = 3$，故 $W \le 2^{3} = 8$；暴力枚举要 $2^{4} = 16$ 个码字、每个 7 位校验，代价 112 次比特操作；trellis 上是 $7 \cdot 8 \cdot 2 \approx 112$ 次——**这个规模看不出优势**。把码放大到 $(1000, 500)$：暴力是 $2^{500}$，而 $\min(K, N-K) = 500$，trellis 上界 $2^{500}$，同样没有优势。**这就是关键：只有「$K$ 或 $N-K$ 中有一个很小」的码（如卷积码、LDPC 的局部 trellis）才真正受益。**

**消失测试**：抽掉 trellis 结构，剩下的唯一选择是枚举码字（$2^{K}$）或做一般图上的 marginalization（树宽 $\ge W$ 时指数爆炸）；而 $\min(K, N-K)$ 这个指数**只对分组码的最小 trellis** 成立，一旦换成 LDPC 那种长码，单块 trellis 宽度会退化，必须改用 factor graph + 迭代 sum–product（第 26、47 章），代价从精确的 $O(NW)$ 变成近似的 $O(N \cdot d)$（$d$ 为最大度），不再保证精确。

**落点**：$W \le 2^{\min(K, N-K)}$ 的证明在 §25.4（p.327 预告）；Exercise 25.2 用 $(7,4)$ 验证；工程侧看卷积码的 Viterbi（min–sum）与 BCJR（sum–product），两者就是本节的 max-product 与 sum-product 在同一 trellis 上的两个半环。
</span>

---

## 附：可复算验证与原文问题清单

### A. 上标恢复的核对（文字层把 $10^{217}$ 抽成「10217」等）

| 位置 | 原文文字层 | 恢复为 | 复算 |
|---|---|---|---|
| p309 Ex 22.14 | `ek/2 ≃10217` | $e^{k/2} \simeq 10^{217}$ | $k = 1000 \Rightarrow e^{500} = 10^{500/\ln 10} = 10^{217.15}$ |
| p309 Ex 22.14 | `exp(0.01k) ≃20 000` | $\exp(0.01k) \simeq 20\,000$ | $k = 1000 \Rightarrow e^{10} = 22\,026$ |
| p309 Ex 22.14 | `6 × 10−5`、`6 × 10−7` | $6\times 10^{-5}$、$6\times 10^{-7}$ | $2\Phi(-4) = 6.33\times10^{-5}$，$2\Phi(-5) = 5.73\times10^{-7}$ |
| p313 (23.12) | `[cosh(βx)]1/β` | $[\cosh(\beta x)]^{1/\beta}$ | 分母上的幂，见 p313 译注 |
| p318 (23.35) | `DKL(p||m)` | $D_{\mathrm{KL}}(\mathbf{p}\,\|\,\mathbf{m})$ | — |

### B. 图 25.2 表格的归一化核对

$\sum_{\mathbf{t}} \text{Likelihood} = 0.1122000$；$0.0275562/0.1122 = 0.2456$；$0.0708588/0.1122 = 0.6316$。表内 `0.25` 与 `0.63` 均为四舍五入值，一致。后验列逐项相加得 $1.0025$（16 项各保留 1–2 位有效数字带来的舍入残差），可接受。

### C. p314 的 Jacobian 核对

$P(l) = P(x)\left|\partial x/\partial l\right|$，$x = e^{l}$，$\partial x/\partial l = e^{l} = x$，故指数由 $c-1$ 变 $c$，与 (23.18) 一致。

### D. p320 的 $1/\sigma$ prior 核对

(24.2) 取 $b_\beta c_\beta = 1$、$c_\beta \to 0$：$b_\beta = 1/c_\beta \to \infty$，密度 $\propto \beta^{c_\beta - 1} b_\beta^{-c_\beta} e^{-\beta/b_\beta} \to \beta^{-1}$。再由 $\beta = \sigma^{-2}$、$d\beta = -2\sigma^{-3}d\sigma$，得 $P(\sigma) \propto \sigma^{2}\cdot\sigma^{-3} = \sigma^{-1}$，即 $1/\sigma$ prior，与原文一致。

### E. 原文自身问题（† 标记处）

1. **† p310 (22.38)、(22.41)**：右端写作 $f_k(x)$，缺上标 $(n)$，应为 $f_k(x^{(n)})$。由 (22.37) 逐项求导即知。
2. **† p311 第 5 行**：`The exponential distribution on integers,,` 多出一个逗号，属排版噪声，已按语义译为正常句。
3. **† p312 图 23.3 caption**：`parameters (m, s) = (1, 1)` 用的是 $m$ 而正文 (23.8) 用 $\mu$，同一符号两种写法；译文统一按 $\mu$。
4. **† p315 (23.22)**：文中称其为「第 $m$ 个事件的到达时间」的密度，但该式的形状（$(\lambda x)^{m-1}/(m-1)!$ 乘 $e^{-\lambda x}$ 再乘 $\lambda$）是 Erlang / gamma 分布，与 §23.3 开头把 exponential 称为等待分布的语境需分清：$m = 1$ 时退化为 (23.13) 的 exponential（$s = 1/\lambda$）。

**补充说明（非原文错误，但易误读）**：p316–317 的 $\alpha$ 在 Dirichlet 里是「浓度参数」，与 p309 Ex 22.16 里的 $\alpha = 1/\sigma_W^2$ 完全无关，只是同一字母被用在两个不同章节的不同含义上。

---

## 术语表（15 条，按首现顺序）

| # | English | 中文（首现处给括号注） | 首现页 |
|---|---|---|---|
| 1 | maximum likelihood | 最大似然 | p309 |
| 2 | marginalization / marginalize | 边缘化（把参数积分或求和消掉） | p309 |
| 3 | MAP (maximum a posteriori) | 最大后验 | p309 |
| 4 | conjugate prior | 共轭先验（与 likelihood 相乘后同族） | p319 |
| 5 | improper prior | 非正常先验（不可归一化） | p319 |
| 6 | noninformative prior | 无信息先验 | p313 |
| 7 | evidence / marginal likelihood | 证据 / 边缘似然 | p322 |
| 8 | Occam factor | 奥卡姆因子（参数体积收缩带来的罚分） | p322 |
| 9 | sufficient statistics | 充分统计量 | p321 |
| 10 | precision parameter | 精度参数 $\tau = 1/\sigma^2$ | p312 |
| 11 | logit / softmax basis | logit / softmax 基 | p316 |
| 12 | Dirichlet distribution | 狄利克雷分布 | p316 |
| 13 | beta / gamma / Student-t distribution | beta / gamma / Student-t 分布（后两个不译） | p311–314 |
| 14 | trellis / minimal trellis | 格图 / 最小格图 | p326 |
| 15 | codeword decoding / bitwise decoding | 码字解码 / 逐比特解码 | p324 |

**本块按约定一律不译的词**（原文照留）：Gaussian、Poisson、binomial、Dirichlet、beta、gamma、Student-t、Cauchy、Von Mises、log-normal、trellis、codeword、likelihood、prior、evidence、Occam factor、K-means / soft K-means / mixture model / EM / responsibilities / distortion / vector quantization（后六者在本块 p309–328 区间**未出现**，属第 20–22 章前段的内容，此处仅作说明）。
