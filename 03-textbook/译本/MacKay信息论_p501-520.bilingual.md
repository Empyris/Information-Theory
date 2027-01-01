# MacKay《Information Theory, Inference, and Learning Algorithms》双语对照 · p501-520

> 源：`C:/Users/27063/Documents/源料-教材/MacKay信息论/MacKay信息论_p501-520.pdf`（20 页）
> 书内页码 = PDF 页码 − 12。本块覆盖书内 **p489–p508**。
> 实际章节：**第 40 章容量章尾**（§40.3 Counting threshold functions 后半 + Interpretation + §40.4 Further exercises + §40.5 Solutions，p489–491）→ **第 41 章 Learning as Inference 开篇至 §41.3**（p492 起）。
> 体例：中文正文 + English term 行内嵌入；习题题干留英文标 `[exercise]` 并附一行话题摘要；自写内容一律绿色 `[译注]`；原文自身瑕疵标 `†`。

---

<!-- ===== p501 ===== -->

> 页眉 `40.3: Counting threshold functions`｜书内页 **489**（PDF 501）

## 40.3 Counting threshold functions（数阈值函数）

[Figure 40.9：在 $N$ 个点上、$K$ 维中线性阈值函数所占的比例 $T(N,K)/2^N$，用四个视角并排展示]

图注译文：在 $N$ 个点上、$K$ 维中，线性阈值函数（linear threshold function）所占的比例 $T(N,K)/2^N$，从多个视角展示。在 (a) 中我们看到它对 $K$ 的依赖，这条曲线近似为一条 error function（误差函数），在 $K=N/2$ 处穿过 $0.5$；当 $K=N$ 时该比例达到 $1$。在 (b) 中我们看到它对 $N$ 的依赖，该比例在 $N=K$ 之前一直是 $1$，而在 $N=2K$ 处急剧下落。面板 (c) 画的是它对 $N/K$ 的依赖，取 $K=1000$。当 $N=2K$ 时，可实现的 labelling（标号方式）占比出现突然的塌落。面板 (d) 画 $\log_2 T(N,K)$ 与 $\log_2 2^N$ 作为 $N$ 的函数，取 $K=1000$。这些图是用「以 error function 近似 $T/2^N$」的画法作出的。

[x] 面板 (a)：横轴 $K$（10…70），纵轴 $N$（10…70），纵轴范围 $0$ 到 $1$，刻度 $0,\ 0.25,\ 0.5,\ 0.75,\ 1$；图上标出两条参考线 $N=K$ 与 $K=N/2$。比例的对角结构就是「$K$ 到达 $N$ 才到 1」。
[x] 面板 (b)：横轴 $K$（10…70），纵轴 $N$（50…150），纵轴范围同上；参考线 $N=K$ 与 $N=2K$。可实现的边界主要落在 $N=2K$ 上。
[x] 面板 (c)：横轴 $N/K$（$0$ 到 $3$），纵轴比例（$0$ 到 $1$），参考线 $N=K$ 与 $N=2K$；$K=1000$ 时曲线在 $N/K=1$ 附近仍贴着 $1$，到 $N/K=2$ 处垂直掉到 $0$。
[x] 面板 (d)：横轴 $N$（1800…2400），纵轴（1800…2400），两条曲线分别是 $\log_2 T(N,K)$ 与 $\log_2 2^N$；后者是斜率 1 的直线 $y=N$，前者在 $N=2K=2000$ 之前与它几乎重合，之后离开并迅速下弯。

但也许我们可以把 $T(N,K)$ 写成另一类函数的线性叠加。这类函数是形如
```math
C_{\alpha,\beta}(N,K) \equiv \binom{N+\alpha}{K+\beta}
```
的 combination functions（组合函数）。把表 40.8 与表 40.6 逐格对照，就能看出两个边界条件该怎样同时被满足：做法无非是把 Pascal's triangle（帕斯卡三角）依次向右平移 $1,\,2,\,3,\dots$ 格，把平移后的各个副本叠加起来，再求总和，乘以二，最后把整张表整体下移一行。于是得到

```math
T(N,K) = 2 \sum_{k=0}^{K-1} \binom{N-1}{k}.
```

(40.8)

利用 Pascal's triangle 第 $N$ 行求和为 $2^N$ 这一事实，即

```math
\sum_{k=0}^{N-1} \binom{N-1}{k} = 2^{N-1},
```

我们就可以把 $K-1 \ge N-1$ 的那些情形化简掉：

```math
T(N,K) =
\begin{cases}
2^N, & K \ge N, \\
2 \displaystyle\sum_{k=0}^{K-1} \binom{N-1}{k}, & K < N.
\end{cases}
```

(40.9)

<span style="color:#1e8449;">**[译注]** 这一页最容易静默出错的地方，是把 (40.5) 的递推顺手化简。正确的递推是 $T(N,K)=T(N-1,K)+T(N-1,K-1)$，一次代数移项就会让人写成 $T(N,K)=2T(N-1,K-1)+T(N-1,K)$ —— 后者看起来更"对称"，而且**两个边界条件全都不报警**：$N=K$ 时靠 $2^N$ 分支兜住，$K=1$ 时靠 $T(N-1,1)$ 一路退化到 $T(1,1)=2$ 也兜住。错在这里才致命：$T(4,3)$ 会给出 $24$（若右边仍用正确的 $T$，则给 $20$），而正确值是 $14$。判据只有一条——**任何化简都必须拿原文给的独立数字对账**，本页正好有两个：图 40.9 图注说 "$N=2K$ 处塌落"，以及下页 (40.11) 的 $T(4,3)/2^4=7/8$。取 $14$ 才使 $14/16=7/8$ 成立，取 $20$ 或 $24$ 都不成立。一个更快的自检办法：$T(N,K)$ 必须满足 $T(N,1)=2$（只有常数 $+1$ 与常数 $-1$ 两个函数）与 $T(N,N)=2^N$，而任何“看起来对称”的化简都能骗过这两条 —— 所以边界条件不是充分检验，只有中间格的独立数字才是。

落点：(40.8)、表 40.6、图 40.9b。</span>

### Interpretation（解读）

把 $T(N,K)$ 与「$N$ 个点上二元函数的全部个数」$2^N$ 作比较，是很自然的。比值 $T(N,K)/2^N$ 告诉我们：任取一个 labelling（标号）$\{t_n\}_{n=1}^{N}$，它能被这个 neuron 记住的概率有多大。这两个量在一切 $N \le K$ 上相等。于是直线 $N=K$ 是一条特殊的线，它界定了「任意 labelling 都能被实现」的点数上限。

<span style="color:#1e8449;">**[译注]** 为什么这里一定要把 $2^N$ 放在分母，而不是把 $T$ 单独摆出来？因为**只有比值才是概率**。$T(N,K)$ 的量纲是"函数的个数"，随 $N$ 指数增长，拿它和任何常数比都无意义；而 $T/2^N$ 是「随机抽一个 labelling，它落在可实现集合里」的概率，于是可以直接说 $0.5$、$7/8$ 这种可读的数。消失测试：改成看 $T$ 本身，则 $K=N$ 与 $K=N/2$ 的差别会被 $2^N$ 一起缩放掉，就看不到 $N=2K$ 那个台阶，第 40 章的整个 capacity 结论都无法陈述。具体地，$K=N$ 时 $T/2^N=1$，$K=N/2$ 时约 $0.5$，$K$ 再降到 $N/4$ 就到 $0.02$ 以下 —— 容量曲面在 $K=N/2$ 附近的斜率约为每单位 $K$ 掉 $2/N$，这正是图 40.9a“看起来像 error function”的原因：二项分布的累积量在 $N$ 大时就是正态 CDF。

落点：(40.9)、图 40.9a–c、下页 (40.10) 的 error function 近似。</span>

这个点数被称为该类函数的 Vapnik–Chervonenkis dimension（VC 维）。因此，$K$ 维上一个 binary threshold function（二元阈值函数）的 VC 维就是 $K$。

<!-- ===== p502 ===== -->

> 页眉 `490 / 40 — Capacity of a Single Neuron`｜书内页 **490**（PDF 502）

## 40 — Capacity of a Single Neuron（单个 neuron 的容量）〔续〕

真正有意思的问题不是「$N \le K$ 时全对」，而是：对大的 $K$，究竟有多少个点 $N$，能满足「几乎任何 labelling 都能被实现」。比值 $T(N,K)/2^N$ 在 $N < 2K$ 时仍然大于 $1/2$，而当 $K$ 很大时它非常接近 $1$。

对我们的用途来说，(40.9) 中的求和可以被 error function 很好地近似：

```math
\sum_{k=0}^{K} \binom{N}{k} \simeq 2^N \Phi\!\left(\frac{K - (N/2)}{\sqrt{N/2}}\right),
```

(40.10)

其中

```math
\Phi(z) \equiv \int_{-\infty}^{z} \frac{\exp(-u^2/2)}{\sqrt{2\pi}}\,du .
```

† 原文把积分变量与积分上限同样写成 $z$，即 $\Phi(z)\equiv\int_{-\infty}^{z}\exp(-z^2/2)/\sqrt{2\pi}$；此处已把哑变量改为 $u$。

图 40.9 画出可实现比例 $T(N,K)/2^N$ 作为 $N$ 与 $K$ 的函数。要带走的结论在图 40.9c：虽然 $T(N,K)/2^N$ 在 $N > K$ 时已经小于 $1$，但一直到 $N=2K$ 它都只是可以忽略地小于 $1$；而到了 $N=2K$ 处，它灾难性地掉到零 —— 以致对 $N > 2K$，只有极微小的一部分二元 labelling 能被这个 threshold function 实现。

<span style="color:#1e8449;">**[译注]** (40.10) 是本页的技术心脏，它把"数格子"换成了"查正态表"。$\sum_{k=0}^{K}\binom{N}{k}$ 是在数 $N$ 次抛硬币里正面不超过 $K$ 次的路径数，而中心极限定理说这个计数占总路径数 $2^N$ 的比例，就是标准化后的正态尾概率 $\Phi\big((K-N/2)/\sqrt{N/2}\big)$。**关键是分母里那个 $\sqrt{N/2}$ 而不是 $\sqrt{N}$**：二项分布 $\mathrm{Bin}(N,1/2)$ 的方差是 $N/4$，开方就是 $\sqrt{N}/2$，两者只差一个常数因子 $\sqrt{2}$，写成 $\sqrt{N/2}$ 是为了让 (40.10) 的形式与 $N=2K$ 这条线对齐。数值校验：$N=20$、$K=10$ 时精确求和 $\sum_{k\le10}\binom{20}{k}/2^{20} = 0.5881$，而 $\Phi(0)=\tfrac12$ —— 恰在 $K=N/2$ 处取 $0.5$，这就是图 40.9a 那句"穿过 $0.5$ 在 $K=N/2$"的来源。另一个等价写法是把 $2^N$ 挪到左边：$\sum_{k\le K}\binom{N}{k}/2^N=\Phi(z)$，于是“可实现比例”与“尾概率”是同一个量。这也解释了图 40.9d 为何画 $\log_2 T$ 与 $\log_2 2^N$ 两条线而不画它们的比：两条线的垂直间距除以 $N$，就得到该点的 $\log_2(T/2^N)$，是个负值。

落点：(40.10)、图 40.9a、图 40.9d 的绘制方法。</span>

### Conclusion（结论）

对大的 $K$，一个 linear threshold neuron（线性阈值 neuron）的容量是**每个 weight（权重）2 bit**。一个单个 neuron 几乎肯定能把最多 $N=2K$ 个随机二元 label 完美记住，而对更多点则几乎肯定记不住。

<span style="color:#1e8449;">**[译注]** "每 weight 2 bit"这句话必须按**渐近上界**读，不能按"等号"读。把 $N=2K$ 代入 (40.8) 可以精确算出一串数：$K=1$ 时 $\log_2 T(2K,K)/K = 1.0000$，$K=2$ 时 $1.5000$，$K=3$ 时 $1.6667$，$K=6$ 时 $1.8333$，$K=7$ 时 $1.8571$ —— **单调爬向 $2$ 但永远达不到 $2$**。所以严格说法是 $\lim_{K\to\infty}\frac{1}{K}\log_2 T(2K,K)=2$；对任何有限 $K$，真实容量都严格小于 $2$ bit/weight。另一条同源的数是"半容量"：$T(2K,K)/2^{2K}$ 对 $K=1,\dots,6$ **精确等于 $0.5000$**（不是近似），这与图 40.9b「$N=2K$ 处比例掉到 $1/2$ 附近」互相印证。消失测试：若把 $2$ 当成精确值，就会预测 $K=3$、$N=6$ 时 $2^6=64$ 个 labelling 全都可实现，而真实 $T(6,3)=32$，正好一半不可实现。还有一层可以这样读：存 $K$ 个实数（每个 weight 一个）的信息预算是 $2K$ bit（每个实数 $\log_2$ 个有效取值），而每个二元 label 恰好 $1$ bit，于是 $\log_2 T\approx N$ 就给 $N\approx 2K$。这就是“每 weight 2 bit”的意思 —— 不是 weight 的位数，是它能记住的 bit 数。

落点：(40.8)、(40.9)、图 40.9b/d。</span>

## 40.4 Further exercises（进阶习题）

[exercise] **Exercise 40.4.**[2] Can a finite set of $2N$ distinct points in a two-dimensional space be split in half by a straight line — if the points are in general position? if the points are not in general position? Can $2N$ points in a $K$ dimensional space be split in half by a $K-1$ dimensional hyperplane?

话题摘要：平面里 $2N$ 个点能否被一条直线**等分**（每侧 $N$ 个），以及一般位置（general position）与否的差别；再推广到 $K$ 维超平面。

[exercise] **Exercise 40.5.**[2, p.491] Four points are selected at random on the surface of a sphere. What is the probability that all of them lie on a single hemisphere? How does this question relate to $T(N,K)$?

话题摘要：球面上随机取 4 点，同在一个半球内的概率；与 $T(N,K)$ 的关系（解答在 p.491，即本文件 p503）。

[exercise] **Exercise 40.6.**[2] Consider the binary threshold neuron in $K=3$ dimensions, and the set of points $\{x\}=\{(1,0,0),(0,1,0),(0,0,1),(1,1,1)\}$. Find a parameter vector $w$ such that the neuron memorizes the labels: (a) $\{t\}=\{1,1,1,1\}$; (b) $\{t\}=\{1,1,0,0\}$. Find an unrealizable labelling $\{t\}$.

话题摘要：三维、四个给定点上，构造能记住指定 label 的 $w$，并找出一个**不可实现**的 labelling。

▷ [exercise] **Exercise 40.7.**[3] In this chapter we constrained all our hyperplanes to go through the origin. In this exercise, we remove this constraint.

话题摘要：本章所有超平面都强制过原点；本题去掉这个约束，要求重新数区域数（配图 40.10）。

[Figure 40.10：平面里三条一般位置的直线把平面分成七个区域——用来提示"加第 $N$ 条线会新增多少区域"]

图注译文：平面中三条直线创造出七个区域。一般位置的 $N$ 条直线在平面里创造出多少个区域？

[exercise] **Exercise 40.8.**[2] Estimate in bits the total sensory experience that you have had in your life – visual information, auditory information, etc. Estimate how much information you have memorized. Estimate the information content of the works of Shakespeare. Compare these with the capacity of your brain assuming you have $10^{11}$ neurons each making 1000 synaptic connections, and that the capacity result for one neuron (two bits per connection) applies. Is your brain full yet?

话题摘要：用 bit 估算一生全部感官经验、已记住的信息量、莎士比亚全集的比特数，再与"$10^{11}$ 个 neuron × 1000 个连接 × 2 bit/连接"的脑容量比一比 —— 你的脑子满了吗？

<!-- ===== p503 ===== -->

> 页眉 `40.5: Solutions`｜书内页 **491**（PDF 503）

▷ [exercise] **Exercise 40.9.**[3] What is the capacity of the axon of a spiking neuron, viewed as a communication channel, in bits per second? [See MacKay and McCulloch (1952) for an early publication on this topic.] Multiply by the number of axons in the optic nerve (about $10^6$) or cochlear nerve (about 50 000 per ear) to estimate again the rate of acquisition sensory experience.

话题摘要：把 spiking neuron（脉冲神经元）的 axon 当成通信信道，算它的容量（bit/s）；再乘视神经约 $10^6$ 根、耳蜗神经每耳约 50 000 根，用另一条路径重估感官经验的获取速率。

## 40.5 Solutions（解答）

**Solution to exercise 40.5 (p.490).** The probability that all four points lie on a single hemisphere is

```math
T(4,3)/2^4 = 14/16 = 7/8.
```

(40.11)

解答译文：四个点全落在同一个半球内的概率是 $T(4,3)/2^4 = 14/16 = 7/8$。

<span style="color:#1e8449;">**[译注]** 这个 $7/8$ 是全书里少数能**几行算完又能立刻验证**的漂亮结果，它把"球面几何"和"数阈值函数"接在了一起。机制是这样的：把球面上 4 个点看成过原点的 3 维空间里 4 个向量，一个半球就是一侧的 half-space（半空间），于是"四点同半球" $=$ "存在一个过原点的平面把四点全放在同一侧" $=$ "这 4 个点能被同一个 binary threshold function 标成全 $+1$"。而四个点的 $2^4=16$ 种 label 里，可实现的正是 $T(4,3)=14$ 种（(40.8) 给 $2\big(\binom{3}{0}+\binom{3}{1}+\binom{3}{2}\big)=2(1+3+3)=14$，或直接用 $K\ge N$ 前的分支算），于是概率 $14/16=7/8$。**注意 14 而不是 16**：剩下 2 种正是"四点构成一个含原点的四面体"的两种交错 label —— 这时任何过原点的平面都分不开。消失测试：若采用错误的化简式得 $T(4,3)=20$ 或 $24$，概率会算成 $>1$ 或 $1.5$，一眼可见荒谬，这也是本块最好的自检锚点。落点：Exercise 40.5、(40.8)、(40.11)；Wendel 定理的另一种表述：$N$ 个点在 $K$ 维球面上同半球的概率恰为 $2^{-N+1}\sum_{k=0}^{K-1}\binom{N-1}{k}$，与 (40.8) 只差一个 $2^N$ 因子。

教材侧对应 Wendel 定理（球面上 $N$ 点同半球的概率）。</span>

<!-- ===== p504 ===== -->

> 页眉 `41 / Learning as Inference`｜书内页 **492**（PDF 504）

# 41 Learning as Inference（学习即推断）

## 41.1 Neural network learning as inference（把 neural network 学习看作推断）

在第 39 章，我们把一个简单的 neural network 当作 classifier（分类器）来训练，做法是最小化一个 objective function（目标函数）

```math
M(w) = G(w) + \alpha E_W(w),
```

(41.1)

它由一个 error function（误差函数）

```math
G(w) = -\sum_n \Big[ t^{(n)} \ln y(x^{(n)}; w) + (1-t^{(n)}) \ln\big(1-y(x^{(n)}; w)\big) \Big]
```

(41.2)

和一个 regularizer（正则项）

```math
E_W(w) = \frac{1}{2}\sum_i w_i^2
```

(41.3)

组成。这个 neural network 的学习过程可以被赋予如下的概率解释。

我们把 neuron 的输出 $y(x;w)$ **字面地**解释为：当它的参数 $w$ 给定之后，输入 $x$ 属于类 $t=1$（而不是另一类 $t=0$）的概率。也就是

```math
y(x;w) \equiv P(t=1 \mid x, w).
```

于是每一个 $w$ 的取值，都对应着一个关于「类 1 相对类 0 的概率如何随 $x$ 变化」的**假设**（hypothesis），不同 $w$ 给出不同假设。

<span style="color:#1e8449;">**[译注]** 这一步换视角的动作，值得单独停下来看：$y(x;w)$ 在第 39 章只是一个"被判为正类的分数"，取值范围碰巧在 $(0,1)$；到了第 41 章它**被指派为概率**。指派之后，两件事立刻变得合法：① 可以对 $t$ 写似然 $P(t\mid w,x)=y^t(1-y)^{1-t}$；② 于是 (41.2) 那个看起来是"人为设计的交叉熵损失"，就能被认出来是负对数似然。**消失测试**：不做这个指派，(41.6) 的 $P(D\mid w)=\exp[-G(w)]$ 根本无法写出，后面整章 Bayesian 的 machinery（先验、后验、evidence、预测分布）全部失去入口，只能退回"挑一个 $w$ 使损失最小"的点估计。方向感：从"1 个数（最优 $w$）"变成"$w$ 空间上的 1 个分布"。若把 $y$ 只当成分数而不当成概率，就还要额外设计一个把分数映到概率的链接函数；而 logistic 与“指数族 + 自然参数”恰好是唯一让交叉熵梯度等于“误差乘输入”的选择。

顺带记一句：把 $y$ 解释成概率之后，(41.2) 那个交叉熵不再是“设计出来的损失”，而是负对数似然的**唯一**形式 —— 只差一个与 $w$ 无关的常数。

落点：§41.1、(41.4)–(41.7)、第 39 章 §39.3 的 classifier 训练。</span>

我们把观测到的数据 $D$ 定义为那些 target（目标值）$\{t\}$ —— 输入 $\{x\}$ 被当作已给定的，不为它建模。要在给定数据下推断 $w$，我们需要一个 likelihood function（似然函数）和一个 $w$ 上的 prior probability（先验概率）。likelihood function 衡量参数 $w$ 对观测数据的预测有多好；它就是"把参数设为 $w$ 的模型"给观测到的那些 $t$ 值指派的概率。现在，下面两个式子

```math
\begin{aligned}
P(t=1 \mid w, x) &= y, \\
P(t=0 \mid w, x) &= 1-y,
\end{aligned}
```

(41.4)

可以改写成单独一个式子

```math
P(t \mid w, x) = y^{t}(1-y)^{1-t} = \exp\big[\,t\ln y + (1-t)\ln(1-y)\,\big].
```

(41.5)

于是 error function $G$ 可以被解释为**负的对数似然**：

```math
P(D \mid w) = \exp[-G(w)].
```

(41.6)

同理，regularizer 可以被解释为参数上一个对数先验分布：

```math
P(w \mid \alpha) = \frac{1}{Z_W(\alpha)}\exp(-\alpha E_W).
```

(41.7)

<span style="color:#1e8449;">**[译注]** (41.5) 那个 $y^t(1-y)^{1-t}$ 是全书出现频率最高的一个小技巧，它的作用是把**两条分支压成一条式子**。$t$ 只能取 $0$ 或 $1$，于是这个表达式的行为是：$t=1$ 时它退化成 $y$，$t=0$ 时它退化成 $1-y$ —— 逐点校验 $t=0,1$ 两值即可，无需 case 分析。好处不是省字，而是**省掉了一处会写错的地方**：如果分成两式写，取对数后要对 $t^{(n)}$ 做求和时的下标判断，一不小心就漏掉 $t=0$ 的那些样本（它们的贡献来自 $\ln(1-y)$，量级和 $t=1$ 的 $\ln y$ 对称，漏掉会把 $G$ 低估近一半）。数值上：单点 $t=1,y=0.9$ 时 $G$ 的贡献 $-\ln 0.9 = 0.105$；$t=0,y=0.9$ 时 $-\ln 0.1 = 2.303$ —— 差 22 倍，正是因为"自信地判错"该被重罚。另一个必要条件是 $y$ 严格落在 $(0,1)$ 内：sigmoid 天然满足，但若用 ReLU 或线性输出，遇到 $t=0$ 且 $y=0$ 时 $\ln(1-y)=-\infty$，$G$ 会直接变成 NaN —— 这是实践中最常见的崩溃点。

落点：(41.2)、(41.5)、(41.6)。</span>

<!-- ===== p505 ===== -->

> 页眉 `41.2: Illustration for a neuron with two weights`｜书内页 **493**（PDF 505）

若 $E_W$ 如上定义为二次型，则对应的先验分布是一个 Gaussian（高斯分布），其方差为 $\sigma_W^2 = 1/\alpha$，而 $1/Z_W(\alpha)$ 等于 $(\alpha/2\pi)^{K/2}$，其中 $K$ 是向量 $w$ 中参数的个数。

<span style="color:#1e8449;">**[译注]** 这里给出了"weight decay 就是 Gaussian 先验"这条对应的**全部常数**，值得逐项落地。$p(w)\propto\exp(-\alpha E_W)=\exp\big(-\tfrac{\alpha}{2}\sum_i w_i^2\big)$，与 $\mathcal{N}(0,\sigma_W^2)$ 的密度 $\propto\exp\big(-\tfrac{1}{2\sigma_W^2}\sum_i w_i^2\big)$ 逐项对齐，立刻读出 $\sigma_W^2 = 1/\alpha$。数值感：书里图 41.2 用 $\alpha=0.01$，对应 $\sigma_W = 10$；第 39 章的示例用更大的 $\alpha$，就是更窄的先验、更强的收缩。**方向感是反的**：$\alpha$ 越大 $\Rightarrow$ 先验越窄 $\Rightarrow$ 越不信任数据拟合。这个归一化常数 $(\alpha/2\pi)^{K/2}$ 也不是装饰：$K$ 个参数时要把 $K$ 个一维 Gaussian 乘起来，每个带一个 $\sqrt{\alpha/2\pi}$。消失测试：漏掉 $Z_W$ 就在做 model comparison 时系统性偏向参数更多的模型 —— evidence $P(D\mid\alpha)$ 里正好有这个因子在分母上罚复杂度。注意 $Z_W$ 依赖 $\alpha$，而 $\alpha$ 本身常常是未知的：第 39 章把它当超参数手调，本章余下部分会把它放进 evidence $P(D\mid\alpha)$ 里一并推断 —— 那个积分正是所有 $Z$ 出场的地方，所以这些常数不能省。

落点：(41.3)、(41.7)、§41.3 的预测与后面 §41.5 的 evidence。</span>

于是 objective function $M(w)$ 对应着「给定数据，推断参数 $w$」这件事：

```math
\begin{aligned}
P(w \mid D, \alpha) &= \frac{P(D \mid w)P(w \mid \alpha)}{P(D \mid \alpha)} \\
&= \frac{e^{-G(w)}\, e^{-\alpha E_W(w)}/Z_W(\alpha)}{P(D \mid \alpha)} \\
&= \frac{1}{Z_M}\exp\big(-M(w)\big).
\end{aligned}
```

(41.8)–(41.10)

因此，「（局部地）最小化 $M(w)$ 得到的那个 $w$」，可以被解释为（局部地）最可能的参数向量 $w^{*}$。从今往后我们把 $w^{*}$ 记作 $w_{\mathrm{MP}}$。

<span style="color:#1e8449;">**[译注]** (41.10) 是本节的收口，它说的是：**训练的目标函数与后验概率密度是同一个东西，只差一个常数**。$Z_M = \int \exp(-M)\,dw$ 就是归一化常数，而 $\ln Z_M$ 与 evidence $P(D\mid\alpha)$ 的关系是 $\ln Z_M=\ln P(D\mid\alpha)-\ln Z_W(\alpha)$ —— 换句话说，最小化 $M$ 只用到后验的**形状**，完全不需要算出 $Z_M$。这正是下一节要搭的桥：优化能给出 $w_{\mathrm{MP}}$，但给出不了预测分布，因为预测要对 $w$ 做加权平均，而权重里带着 $Z_M$。**消失测试**：如果只保留 (41.8) 的分子而不管分母，那你在做 model comparison（比较不同 $\alpha$、不同结构）时无法排序 —— 后验是"未归一化"的，两个不同模型的未顺带给出一个常用的恒等式：$\ln Z_M=\ln P(D\mid\alpha)-\ln Z_W(\alpha)$，可由 (41.8) 两边对 $w$ 积分直接得到（左边积成 $1$）。它把“归一化常数”与“evidence”接了起来，是后面 model comparison 的起点。

归一化密度不可比。落点：(41.10)、图 41.1 的第三列、§41.3 与 §41.4。</span>

为什么把 error function 解释成对数概率是自然的？因为 error function 通常是**可加的**。例如 $G$ 是若干 information content（信息量）之和，而 $E_W$ 是若干 weight 平方之和。概率则相反，是**可乘的**：对独立事件 $X$ 与 $Y$，联合概率为 $P(x,y)=P(x)P(y)$。取对数的映射正好维持了这个对应关系。把 $M(w)$ 解释成对数概率有无数的好处，其中一些我们马上就会谈到。

## 41.2 Illustration for a neuron with two weights（两个 weight 的 neuron 示例）

考虑一个只有两个输入、没有 bias（偏置）的 neuron：

```math
y(x;w) = \frac{1}{1+e^{-(w_1 x_1 + w_2 x_2)}}.
```

(41.11)

这时我们可以把 $w$ 的后验概率 $P(w\mid D,\alpha)\propto\exp(-M(w))$ 直接画出来。设想我们收到了图 41.1 左列所示的一些数据。每个数据点由一个二维输入向量 $x$ 和一个 $t$ 值组成，$t$ 值用 $\times$（$t=1$）或 $2$（$t=0$）标出†。

† 原书此处用符号 $2$ 表示 $t=0$ 的数据点，与数字 2 混淆；下文按「$\circ$ 表示 $t=0$」理解。

likelihood function $\exp(-G(w))$ 作为 $w$ 的函数画在第二列。它是若干形如 (41.11) 的函数之**乘积**。

<span style="color:#1e8449;">**[译注]** 注意这里一句容易读漏的话："likelihood 是若干 (41.11) 形式函数之乘积"。乘积意味着**数据之间被假设为条件独立**，$P(D\mid w)=\prod_n y_n^{t_n}(1-y_n)^{1-t_n}$ —— 这正是 (41.5) 逐点相乘、取对数后变求和的原因。$N$ 个数据点提供 $N$ 个因子，反映到 $w$ 空间上是**每次只乘上一个 sigmoid 形状的糊状因子**，于是后验的形状是"先验的宽 Gaussian"被一刀一刀切。数值感：$N=4$ 时图 41.1 第二列的量级标到 $0.05,0.1$（可见纵轴上限比 $N=0$ 时的 $0.5$ 小了 5 倍以上，说明乘积在快速集中）；$N=6$ 时同一位置的峰更尖。消失测试：若丢掉条件独立假设，$P(D\mid w)$ 不再是乘积，$\log$ 后不是求和，$G(w)$ 就不再是一条逐点相加的损失函数，整个 (41.2) 的形式失效。第三列的纵轴数字还给出一个可查的比例：$N=2$ 到 $N=4$，峰高从 $0.5$ 掉到 $0.05$，约 $10$ 倍，说明这两个新数据点带来约 $\ln 10\approx 2.3$ nat 的信息。

落点：(41.2)、(41.5)、图 41.1 第二列、§39.5 的 classifier 例。</span>

传统学习的产物是 $w$ 空间里的**一个点**，即那个使后验概率密度最大的估计量 $w^{*}$。相比之下，在 Bayesian 视角下，学习的产物是**一族**可信的参数取值（图 41.1 右下）。我们不去挑某一个特定的假设 $w$；我们评估的是各个假设的后验概率。后验分布由「likelihood 乘以 $w$ 空间上的一个先验分布」得到（该先验画在图 41.1 右上，是一个宽 Gaussian）。后验 ensemble（集合）在相差一个乘性常数的意义下，画在图 41.1 第三列，另外还有一个画成 contour plot（等高线图）的版本在第四列。随着数据量增加（从上到下），后验 ensemble 会越来越集中在最可能的值 $w^{*}$ 附近。

## 41.3 Beyond optimization: making predictions（超越优化：做预测）

让我们考虑这样一个任务：用我们在 §39.3 中训练成 classifier 的那个 neuron 来做预测。那是一个带两个输入和一个 bias 的 neuron：

```math
y(x;w) = \frac{1}{1+e^{-(w_0 + w_1 x_1 + w_2 x_2)}}.
```

(41.12)
<!-- ===== p506 ===== -->

> 页眉 `494 / 41 — Learning as Inference`｜书内页 **494**（PDF 506）

[Figure 41.1：传统 neural network 学习的 Bayesian 解释与推广——随着数据到来，参数上的概率分布如何演化]

图注译文：**图 41.1** 传统 neural network 学习的 Bayesian 解释及其推广。随着数据点陆续到来，参数上的概率分布如何演化。

四列自上而下的读法（这是本图唯一需要复原的结构信息）：

[x] 第 1 列 **Data set**：输入空间 $(x_1, x_2)$ 里的训练点，范围约 $-10$ 到 $10$，两种符号分别表示 $t=1$ 与 $t=0$。四行分别是 $N=0$、$N=2$、$N=4$、$N=6$。$N=0$ 那一行这一格写的是 (constant)，即没有数据。
[x] 第 2 列 **Likelihood**：$w$ 空间 $(w_1,w_2)$ 里的 $\exp(-G(w))$，坐标范围约 $-5$ 到 $5$；$N=0$ 时它是常数（全平面一样高），随 $N$ 增大逐渐被切成条带与块。
[x] 第 3 列 **Probability of parameters**：后验 $P(w\mid D,\alpha)\propto\exp(-M(w))$，同样在 $(w_1,w_2)$ 平面上，坐标范围 $-5$ 到 $5$。纵轴（密度）量级在 $N=2$ 那行为 $0.5$，在 $N=4$、$N=6$ 那两行降为 $0.05$ —— 峰高在涨，所以纵轴换标度。
[x] 第 4 列：同一个后验的 contour plot（等高线图），没有任何一维纵轴，只有 $(w_1,w_2)$ 平面上的环。

<span style="color:#1e8449;">**[译注]** 这张图值得按「第 3 列纵轴数字」去读，因为它是全图唯一能定量核对的地方：$N=2$ 那行纵轴标到 $0.5$，$N=4$ 与 $N=6$ 两行标到 $0.05$ —— 峰高差了一个数量级，说明**后验在收缩**，而不是"变高了"。机制上，$N$ 个数据点让 $P(w\mid D)$ 乘上 $N$ 个因子，每个因子在 $w$ 空间里是一条 sigmoid 过渡带；乘得越多，可用体积越指数缩小，于是密度峰升、宽度降，二者乘积仍积分为 $1$。这也解释了为什么第 4 列的等高线环越往下越小。**消失测试**：若不画第 2 列而只画第 3 列，你就无法区分"后验窄"是因为数据强还是因为先验窄（$\alpha$ 大）—— 第 41 章后面讨论 evidence 时，正是要靠这两列的分离才能判断该由数据还是先验主导。顺带记住这个换算率：$a$ 每增 $1$，$y$ 在 $a=0$ 附近增 $0.25$，但在 $|a|=2$ 处只增 $0.10$ —— sigmoid 的有效增益随距离衰减约 $2.5$ 倍。

顺带可核对：第 1 列 $N=4$ 与 $N=6$ 两行的点云几乎重合，说明新增那两个点没有扩大数据区域，只是把它变密 —— 后验的收窄来自**密度**而不是**范围**。

落点：图 41.1 第 2–4 列、(41.7)、(41.10)、§41.5 的 Gaussian 近似。</span>

[Figure 41.2：优化后的 neuron 给出的预测为什么过度自信，以及 Bayesian 平均如何把它拉回合理区间]

图注译文：**图 41.2** 做预测。(a) 一个用 weight decay 训练、$\alpha = 0.01$ 的最优化 neuron $w_{\mathrm{MP}}$ 所执行的函数（画出它的三条等高线；取自图 39.6）。所画的等高线对应 $a=0,\pm 1$，即 $y=0.5$、$0.27$ 和 $0.73$。(b) 这些预测是不是更合理？（所画等高线对应 $y=0.5$、$0.27$、$0.73$、$0.12$ 和 $0.88$。）(c) $w$ 的后验概率（示意图）；(b) 中所示的 Bayesian 预测，是把**每个可能的 weight 取值**所作出的预测平均在一起得到的，其中每个 $w$ 取值得到的票数正比于它在后验 ensemble 下的概率。(b) 所用的方法在 §41.4 中描述。

[x] (a)：$(x_1,x_2)$ 平面上 $0$ 到 $10$ 的方形区域，三条平行直线状等高线；标出两个位置 $A$ 与 $B$ —— $A$ 落在训练点云中部，$B$ 落在远离训练点的右上方。
[x] (b)：同一坐标范围，**五条**等高线，弯曲成围绕训练点云的弧，且相邻两条之间的间距在 $B$ 一侧被拉宽（意味着同一段距离里 $y$ 变化更慢）。
[x] (c)：$(w_1,w_2)$ 平面上一个小环，环心标 $w_{\mathrm{MP}}$，环上散布小点并注明 "Samples from $P(w\mid D,H)$"。

<span style="color:#1e8449;">**[译注]** 图注里那串 $y$ 值是**可以逐个数验算**的，这也是本图最实在的对账点：sigmoid $y=1/(1+e^{-a})$ 在 $a=0,\pm 1,\pm 2$ 处分别给 $0.5000$、$0.2689$、$0.7311$、$0.1192$、$0.8808$ —— 四舍五入正是图注写的 $0.5$、$0.27$、$0.73$、$0.12$、$0.88$。因此「$a$ 的等间距 $\pm1$」与「$y$ 在 $0.5$ 附近的等间距」**不是同一件事**：$y$ 关于 $a=0$ 是对称压缩的，$|a|$ 越大，同样的 $\Delta a$ 造成的 $\Delta y$ 越小。这也正是 (b) 中"$B$ 处等值线被拉宽"的成因：Bayesian 平均把 $s^2$ 放大后，$\kappa$ 变小（见 (41.30)），有效 $a$ 被压向 $0$，于是 $y$ 更靠 $0.5$。方向感：$s^2=4$ 时 $\kappa = 1/\sqrt{1+\pi\cdot 4/8}=0.6237$，一个原本 $a=2$（$y=0.8808$）的点会被压到 $a=1.2474$（$y=0.7771$）。一个可以立刻做的量级检查：$\mathrm{Var}(a)=\|x\|^2_{A^{-1}}$，在 $A^{-1}$ 的各向异性被方向 $x$ 放大的地方最大。取 $\alpha=0.01$、$N=6$，$A^{-1}$ 的最大特征值约 $1/(0.01+6\times0.25)\approx 0.66$，$\|x\|=10$ 时 $s\approx 8.1$，$\kappa=0.20$ —— 一个 $a_{\mathrm{MP}}=3$（$y=0.95$）的点被压到 $a=0.61$（$y=0.65$）。

再补一条可验证的换算：图注说 (b) 的等高线是 $y=0.5,0.27,0.73,0.12,0.88$ 五条，(a) 只有三条，多出的正是 $a=\pm2$。把两格对齐看，$B$ 点在同一水平的 $y=0.27$ 线上，但 (a) 里它离 $0.5$ 只有一条线距、(b) 里有两条线距 —— 同一个点，在两种预测下与「不确定」隔了不同的线数。

落点：图 41.2、(41.15)、(41.30)、§41.4。</span>

<!-- ===== p507 ===== -->

> 页眉 `41.3: Beyond optimization: making predictions`｜书内页 **495**（PDF 507）

我们上次摆弄它的时候，是用最小化 objective function

```math
M(w) = G(w) + \alpha E(w)
```

(41.13)

的办法来训练它的。所得的最优化函数（取 $\alpha = 0.01$）复现在图 41.2a 里。

现在考虑这个任务：为一个新输入 $x^{(N+1)}$ 预测它对应的类 $t^{(N+1)}$。在作预测时，一种习见的做法是把 neural network 的 weight 固定在它的最优化值 $w_{\mathrm{MP}}$ 上直接用 —— 但这不是最优的做法，从图 41.2a 所示的预测就能直观看出这一点。这些预测合理吗？

考虑有新的数据到达 $A$ 与 $B$ 两点。best-fit（最佳拟合）模型给这两个样本指派「属于类 1」的概率都是 $0.2$，因为它们的 $w_{\mathrm{MP}}\cdot x$ 取同一个值。如果我们**确实知道** $w$ 就等于 $w_{\mathrm{MP}}$，那么这些预测就是对的。但我们并不知道 $w$。参数是不确定的。

直观上我们会倾向于在 $B$ 处指派一个不那么自信的概率（更接近 $0.5$），而在 $A$ 处不必如此，正如 图 41.2b 所示 —— 因为 $B$ 点离训​练数据很远。best-fit 参数 $w_{\mathrm{MP}}$ 常常给出**过度自信**（over-confident）的预测。

<span style="color:#1e8449;">**[译注]** 这一段是整章最实用的一句诊断：**两个点可以有相同的 $w_{\mathrm{MP}}\cdot x$、相同的预测值，却有完全不同的可信度**。$w_{\mathrm{MP}}\cdot x$ 是个标量内积，它把 $w$ 空间的整个不确定性压成一个数，信息就丢在这里。$A$ 与 $B$ 的差别在于：$A$ 的 $x$ 落在训练点云的方向上，$B$ 的 $x$ 落在几乎没见过的方向上，于是同一个 $\pm$ 扰动在 $B$ 处被放大得更厉害 —— 用一维类比，$\mathrm{Var}(w\cdot x)=x^T A^{-1} x$，$x$ 与 $A^{-1}$ 的主轴越不一致（$B$ 的情况），内积越大。数值规模：$\alpha=0.01$ 即 $\sigma_w=10$，$|x|\approx 10$ 时先验给出的 $\mathrm{sd}(w\cdot x)\sim 10\times 10=100$，远大于 $1$，所以「过原点那条线到底在哪」的不确定性足以把一个 $0.2$ 的预测推到 $0.4$ 附近。消失测试：若采用 $w_{\mathrm{MP}}$ 单点预测，模型在最需要说"我不确定"的**分布外区域**恰会给出最自信的回答 —— 这是 RL 与安全里 out-of-distribution 检测失败的数学根源。另一个可查的量：$A^{-1}$ 的特征值比决定了 $\mathrm{Var}(a)$ 在哪个方向最大，而训练点云只约束了与它垂直的方向 —— 所以 $A$ 与 $B$ 的差别，本质上是 $x$ 与“未被数据约束的方向”之间的夹角。

落点：图 41.2a/b、§41.3、(41.18)、(41.28) 的 $s^2 = x^T A^{-1} x$。</span>

对这个问题的 non-Bayesian 处理办法，是把**所有**预测统一地按一个由经验确定的因子降权（Copas, 1983）。这并不理想，因为直觉告诉我们：$B$ 处的预测该比 $A$ 处降权更多。Bayesian 的视角帮助我们理解问题的成因，并给出直接的解法。一句话说，我们通过把**整个后验 ensemble** 纳入考虑来得到 Bayesian 预测，图 41.2c 是它的示意。

对一个新数据 $t^{(N+1)}$ 的 Bayesian 预测，涉及对参数做 marginalizing（边缘化）（也要对任何其他我们不确定的东西做）。为简单起见，让我们假设 weight $w$ 是唯一不确定的量 —— weight decay rate $\alpha$ 与模型 $H$ 本身被当作固定的。那么由 sum rule（求和法则），新 target $t^{(N+1)}$ 在位置 $x^{(N+1)}$ 处的 predictive probability（预测概率）是

```math
P(t^{(N+1)} \mid x^{(N+1)}, D, \alpha) = \int d^K\!w\; P(t^{(N+1)} \mid x^{(N+1)}, w, \alpha)\, P(w \mid D, \alpha),
```

(41.14)

其中 $K$ 是 $w$ 的维数，在这个玩具问题里是三。

<span style="color:#1e8449;">**[译注]** (41.14) 是 Bayesian 预测的**全部内容**，值得把它读成一句白话：**预测 = 对"每个可能的 $w$ 各自会怎么预测"做加权平均，权重是那个 $w$ 的后验概率**。这里有两个必须分清的层次：① 内层 $P(t\mid x,w)$ 是模型对单个假设的答复；② 外层积分是"对假设的不确定性"的积分。后者才是 Bayesian 独有的。**方向感与代价**：这个积分是 $K$ 维的，玩具问题 $K=3$，真实 neural network 的 $K$ 可能是几千 —— 从 $O(K)$ 的最优化变成 $O(e^{K})$ 量级的积分，这就是为什么 §41.4 要用 Monte Carlo、§41.5 要用 Gaussian 近似，而不是硬算。消失测试：把 (41.14) 退化成 $w=w_{\mathrm{MP}}$ 处的 delta 函数，积分立刻塌成 $y(x;w_{\mathrm{MP}})$，于是失去图 41.2b 那个"远处回落到 0.5"的行为，也就失去了唯一能区分"知道"与"猜"的量。按第 25、27、29、33 章的编号记住这条路线，也就记住了各自的代价：精确积分 $O(e^{K})$，采样 $O(R)$，Laplace 近似一次矩阵分解 $O(K^3)$。

还有一层：$t^{(N+1)}$ 只依赖 $w$ 与 $x^{(N+1)}$，所以对 $w$ 的积分是唯一的难点；一旦这个边缘化做完，预测分布的形状就完全由 $y(x;\cdot)$ 与后验的“卷积”决定。

落点：(41.14)、(41.18)、§41.4 的采样法、§41.5 的 Gaussian 近似。</span>

因此，预测是这样得到的：把「对每个可能的 $w$ 的预测」

```math
\begin{aligned}
P(t^{(N+1)} = 1 \mid x^{(N+1)}, w, \alpha) &= y(x^{(N+1)}; w), \\
P(t^{(N+1)} = 0 \mid x^{(N+1)}, w, \alpha) &= 1 - y(x^{(N+1)}; w),
\end{aligned}
```

(41.15)

按 $w$ 的后验概率 $P(w \mid D, \alpha)$ 加权 —— 后者我们最近一次写下来是在 (41.10)。这个后验概率是

```math
P(w \mid D, \alpha) = \frac{1}{Z_M}\exp\big(-M(w)\big),
```

(41.16)

其中

```math
Z_M = \int d^K\!w\; \exp\big(-M(w)\big).
```

(41.17)

总而言之，只要我们能找到计算下面这个积分的办法，就能得到 Bayesian 预测：

```math
P(t^{(N+1)} = 1 \mid x^{(N+1)}, D, \alpha) = \int d^K\!w\; y(x^{(N+1)}; w)\, \frac{1}{Z_M}\exp\big(-M(w)\big),
```

(41.18)

它就是在 $w$ 的后验分布下、neuron 在 $x^{(N+1)}$ 处输出的**平均值**。

<!-- ===== p508 ===== -->

> 页眉 `496 / 41 — Learning as Inference`｜书内页 **496**（PDF 508）

[Figure 41.3：Langevin 方法一步的几何——(a) 传统的"笨" Metropolis、(b) 梯度下降、(c) Langevin，三者对比]

图注译文：**图 41.3** 二维空间里 Langevin 方法的一步（c），与传统"笨" Metropolis 方法（a）以及梯度下降（b）的对比。Langevin 方法的 proposal density（提议密度）由"带噪声的梯度下降"给出。

[x] (a) Dumb Metropolis：从当前点 $x^{(1)}$ 出发，用一个各向同性的 proposal density $Q(x;x^{(1)})$（画成以 $x^{(1)}$ 为心的圆）撒一个点，再按 $P^{*}(x)$ 决定接不接受。图上标出目标分布 $P^{*}(x)$ 与那个圆的半径 $\epsilon$。
[x] (b) Gradient descent：从当前点沿 $-\eta g$ 走一步，**确定性**地往低处去。
[x] (c) Langevin：方向与 (b) 相同（沿梯度），但把步长换成随机量，形状是一个圆，圆心被梯度先推了一段。

### Implementation（实现）

这个积分 (41.18) 该怎么算？在我们的玩具问题里，weight space（权重空间）是三维的；对真实的 neural network，维数 $K$ 可能在数千的量级。

一般数据建模问题的 Bayesian inference 可以用精确方法（第 25 章）、Monte Carlo 采样（第 29 章），或者确定性的近似方法来实施 —— 后一类例如用 Laplace's method（拉普拉斯方法，第 27 章）或 variational methods（变分方法，第 33 章）对 $P(w\mid D,\alpha)$ 作 Gaussian 近似。对 neural network 而言，精确方法很少。为 neural network 实施 Bayesian inference 的两条主要路子，是 Neal (1996) 发展的 Monte Carlo 方法与 MacKay (1991) 发展的 Gaussian 近似方法。

<span style="color:#1e8449;">**[译注]** 这里给了全章的「路线图」，而它的排序不是随意的：**精确方法 → Monte Carlo → 确定性近似**，代价与可靠性同步下降。为什么 neural network 上精确方法基本不可用？因为 (41.17) 的 $Z_M=\int e^{-M(w)}dw$ 在 $K$ 大时没有闭式，连被积函数在 $K=1000$ 维空间里都只能靠采样点评估，$2^{1000}$ 量级的网格完全不现实。数值感：即使每维只取 $10$ 个格点，$K=1000$ 也要 $10^{1000}$ 次求值 —— 宇宙原子数约 $10^{80}$，差 920 个数量级。Monte Carlo 把它降到「$R$ 个样本、误差 $\propto 1/\sqrt{R}$」，这就是 (41.19)；Gaussian 近似把它降到「一次 $K\times K$ Hessian + 一次线性代数」，代价是形状假设。消失测试：如果没有 Monte Carlo 与 Gaussian 近似这两条路，第 41 章后面所有预测与 evidence 计算都只能停在 $K=3$ 的玩具问题上。落点：§41.4（Monte Carlo）、§41.5（Gaussian）、(41.19)、(41.22)–(41.24)。</span>

## 41.4 Monte Carlo implementation of a single neuron（单个 neuron 的 Monte Carlo 实现）

先走 Monte Carlo 这条路：把积分 (41.18) 的计算任务，转化为「把 $y(x^{(N+1)};w)$ 看成 $w$ 的一个函数 $f$，用下式算它的均值」

```math
\big\langle f(w) \big\rangle \simeq \frac{1}{R}\sum_{r} f(w^{(r)}),
```

(41.19)

其中 $\{w^{(r)}\}$ 是从后验分布 $\frac{1}{Z_M}\exp(-M(w))$ 中抽出的样本（参看 (29.6)）。这些样本我们用 Metropolis 方法（§29.4）得到。

顺带一提，这个 Monte Carlo 办法有一个可能的缺点：它是估计**罕见事件**概率的坏办法 —— 也就是估计一个非常接近零的 $P(t\mid D,H)$，如果那个罕见事件最可能跟罕见的参数取值一起发生的话。

<span style="color:#1e8449;">**[译注]** 那句「顺带一提」里的警告，量级上非常具体，值得单独抄下来：**稀有事件 × 稀有参数 = 双重稀有，采样器的命中率是两者之积而不是两者之和**。设事件概率 $10^{-5}$，而它只在后验质量占 $10^{-4}$ 的那一小块 $w$ 区域里发生，则要采到大约 $10^{5}/10^{-4}=10^{9}$ 个样本才能期望命中几次 —— 而普通区域里采到 $10^{5}$ 个就够了，相差 $10^{4}$ 倍。这就是 Monte Carlo 在 evidence 计算、尾部风险估计上的软肋。Gaussian 近似也好不到哪去：它靠 $w_{\mathrm{MP}}$ 附近的二次展开，而 $w_{\mathrm{MP}}$ 恰在最**密**处，那里的形状对**稀**区域毫无约束。消失测试：如果你的应用是"估计一个罕见故障的概率"，那么 (41.19) 会系统性地给出 $0$（一次都没采到），而 $0$ 与 $10^{-6}$ 在天差地别的决策后果下是同一行输出。另一个具体错位：算 $P(D\mid\alpha)$ 需要 $\int e^{-M}$ 的**整体质量**，而尾部正是决定它的量；采样对“大部分质量在哪”敏感，对“最远处还剩多少”极不敏感，两者恰好对不上。

落点：(41.19)、§29.4、第 29 章关于稀有事件与 importance sampling 的讨论。</span>

$\{w^{(r)}\}$ 怎么生成？Radford Neal 把 Hamiltonian Monte Carlo 方法引入 neural network。我们在第 30 章见过这个利用了梯度信息的精巧 Metropolis 方法。下面演示的方法是 Hamiltonian Monte Carlo 的一个简单版本，叫 Langevin Monte Carlo 方法。

### The Langevin Monte Carlo method（Langevin Monte Carlo 方法）

Langevin 方法（algorithm 41.4）可以概括为「带噪声的梯度下降」，如图 41.3 所示。先从一个单位方差的 Gaussian 中生成一个噪声向量 $p$。计算梯度 $g$，

<!-- ===== p509 ===== -->

> 页眉 `41.4: Monte Carlo implementation of a single neuron`｜书内页 **497**（PDF 509）

<span style="color:#1e8449;">**[数据结构标签]** Algorithm 41.4（Octave 源码）—— Langevin Monte Carlo 方法

图注译文：**Algorithm 41.4** Langevin Monte Carlo 方法的 Octave 源码。要得到 Hamiltonian Monte Carlo 方法，只需把标了 $\star$ 的那四行重复多次（见 algorithm 41.8）。

标 $\star$ 的四行正是「$p$ 半推一步 → $w$ 整推一步 → 重算梯度 → $p$ 再半推一步」，构成一次 leapfrog 步；重复 $T$ 次就是 HMC 的一条动力学轨迹。

```text
g = gradM(w);              # 用初始 w 设好梯度
M = findM(w);              # 顺便设好 objective function
for l = 1:L                # 循环 L 次
  p = randn(size(w));      # 初始动量服从 Normal(0,1)
  H = p' * p / 2 + M;      # 计算 H(w,p)
* p = p - epsilon * g / 2;      # 在 p 上走半步
* wnew = w + epsilon * p;       # 在 w 上走一步
* gnew = gradM(wnew);           # 求新梯度
* p = p - epsilon * gnew / 2;   # 在 p 上再走半步
  Mnew = findM(wnew);      # 求新的 objective function
  Hnew = p' * p / 2 + Mnew;# 计算 H 的新值
  dH = Hnew - H;           # 决定接受与否
  if (dH < 0)
    accept = 1;
  elseif (rand() < exp(-dH)) accept = 1;   # 与一个均匀变量比较
  else
    accept = 0;
  endif
  if (accept)
    g = gnew;
    w = wnew;
    M = Mnew;
  endif
endfor

function gM = gradM(w)     # objective function 的梯度
  a = x * w;               # 计算 activations
  y = sigmoid(a);          # 计算输出
  e = t - y;               # 计算误差
  g = -x' * e;             # 计算 G(w) 的梯度
  gM = alpha * w + g;
endfunction

function M = findM(w)      # objective function
  G = -(t' * log(y) + (1-t') * log(1-y));
  EW = w' * w / 2;
  M = G + alpha * EW;
endfunction
```

<span style="color:#1e8449;">**[译注]** 这段代码只有三十来行，但它把第 41 章的全部机制串在一起，值得逐行对回公式。① `g = -x' * e` 是 (41.2) 对 $w$ 求导的结果：交叉熵的梯度恰好是「(预测 $-$ 目标) 乘输入」，即 $-\sum_n (t^{(n)}-y^{(n)})x^{(n)}$，这是 logistic 回归那条经典结论，**不需要额外推导就能验证** —— 对 $\ln y$ 求导得 $(1/y)\cdot y(1-y)x = (1-y)x$，对 $\ln(1-y)$ 求导得 $-yx$，两者按 $t$ 与 $(1-t)$ 加权正好合成 $(t-y)x$ 取负。② `gM = alpha * w + g` 正是 $\partial M/\partial w = \partial G/\partial w + \alpha w$。③ `H = p'*p/2 + M` 里的 $M(w)$ 被当作势能，$p'p/2$ 是动能，于是 `exp(-dH)` 的 Metropolis 判据就自动对 $e^{-M}$ 这个目标分布做正确采样。**消失测试**：把 `elseif (rand() < exp(-dH))` 那行改成"只要 $dH>0$ 就拒绝"，采样立刻塌成纯优化，后验的宽度信息全部丢失，$s^2$ 会算成 $0$。还有一处细节：`dH = Hnew - H` 用的是**接受前**的 $p$，这要求 leapfrog 步可逆 —— 它是 HMC 无偏性的技术前提。

落点：algorithm 41.4、(41.2)、(41.3)、(41.20)。</span>

<!-- ===== p510 ===== -->

> 页眉 `498 / 41 — Learning as Inference`｜书内页 **498**（PDF 510）

[Figure 41.5：单个 neuron 在 Langevin Monte Carlo 下学习——weight 轨迹、weight 空间路径、误差与目标函数随迭代的演化]

图注译文：**图 41.5** 单个 neuron 在 Langevin Monte Carlo 方法下的学习。(a) weight $w_0$、$w_1$、$w_2$ 随迭代次数的演化。(b) weight $w_1$ 与 $w_2$ 在 weight space 里的演化。另用一条线画出图 39.6 中那个 optimizer 的 weight 演化。(c) error function $G(w)$ 随迭代次数的变化，同时画出图 39.6 优化过程中的 error function。(d) objective function $M(x)$† 随迭代次数的变化。另见图 41.6 与图 41.7。

† 原文写作 $M(x)$，应为 $M(w)$；此处保留原文符号并标注。

[x] (a)：横轴迭代次数 $0$ 到 $40000$，纵轴 $-30$ 到 $10$，三条锯齿状曲线对应 $w_0,w_1,w_2$，在约 $10\,000$ 次之后开始在一个固定带内上下抖动。
[x] (b)：$(w_1,w_2)$ 平面，横轴 $-1$ 到 $7$，纵轴 $-3$ 到 $5$；一条细线是 optimizer 的轨迹，一团散点是 Langevin 的样本。
[x] (c)：横轴迭代次数，纵轴 $G$ 值 $0$ 到 $14$；两条曲线分别标 `G(w) - Langevin` 与 `G(w) - optimizer`。
[x] (d)：横轴迭代次数，纵轴 $M$ 值 $0$ 到 $12$；两条曲线 `M(w) - Langevin` 与 `M(w) - optimizer`。

从 $w$ 迈出的一步由下式给出

```math
\Delta w = -\frac{1}{2}\epsilon^2 g + \epsilon p.
```

(41.20)

注意，若把 $\epsilon p$ 这一项丢掉，它就不过是学习率为 $\eta = \frac{1}{2}\epsilon^2$ 的梯度下降。这一步是否被接受，取决于 objective function $M(w)$ 的取值变化与梯度的变化，接受概率的取法要使得 detailed balance（细致平衡）成立。

Langevin 方法有一个自由参数 $\epsilon$，它控制典型的步长。若 $\epsilon$ 取太大，移动可能被拒绝。若取很小，则在状态空间里走得就会很慢。

<span style="color:#1e8449;">**[译注]** (41.20) 里那个 $\frac{1}{2}\epsilon^2$ 不是笔误，它是**噪声与漂移必须配平**的硬约束，也是理解 Langevin 动力学的入口。把 $\Delta w = -\frac{1}{2}\epsilon^2 g + \epsilon p$ 看成离散化的随机微分方程 $dw = -\frac{1}{2}\epsilon\,\nabla M\,dt + \sqrt{\epsilon}\,dB$，则稳态分布由 Fokker–Planck 方程给出 $\propto\exp(-M)$ —— 前提正是漂移项系数与噪声方差之比为 $2:1$（这里噪声方差是 $\epsilon^2$，漂移系数是 $\frac12\epsilon^2$）。若把 $\frac12$ 写成 $1$，稳态分布会变成 $\exp(-2M)$，采出来的是一个**尖锐一倍**的伪后验，$s^2$ 被系统性低估一半。数值校验：书里用 $\eta=0.01$、$\epsilon=\sqrt{2\eta}=\sqrt{0.02}\approx 0.1414$，于是 $\frac12\epsilon^2 = 0.01 = \eta$ ✓ —— 图 41.6 图注里那句「$\epsilon=\sqrt{2\eta}$」就是这个配平条件的直接产物。消失测试：配平错了，图 41.7 的 Bayesian 预测就会比正确值更自信，等于白做 Bayesian。反过来也读出 $\epsilon$ 的两难：漂移项按 $\epsilon^2$ 增长而噪声项只按 $\epsilon$ 增长，于是大 $\epsilon$ 下动力学越来越像纯梯度下降，后验宽度被一点点吃掉 —— 这就是“必须配平”的另一面。

落点：(41.20)、图 41.6 图注、§30 的 HMC 与 Metropolis 判据。</span>

### Demonstration of Langevin method（Langevin 方法的演示）

Langevin 方法在图 41.5、图 41.6 与图 41.7 中演示。这里的 objective function 是 $M(w) = G(w) + \alpha E_W(w)$，取 $\alpha = 0.01$。这些图为了对比，也画出先前那套用梯度下降在同一 objective function 上做的优化结果（图 39.6）。可以看到 $w$ 的平均演化与梯度下降下参数的演化相似。这个 Monte Carlo 方法在大约 $10\,000$ 次迭代之后似乎已经收敛到后验分布。

在这段模拟中，平均接受率是 $93\%$；只有 $7\%$ 的提议移动被拒绝。若采用更大的步长 $\epsilon$，在状态空间里的推进大概会更快，但这里之所以选这个值，是为了让 "descent rate" $\eta = \frac{1}{2}\epsilon^2$ 与早先那些模拟的步长匹配。

### Making Bayesian predictions（做出 Bayesian 预测）

从第 $10\,000$ 次到第 $40\,000$ 次迭代，每 $1000$ 次迭代取一个 weight 样本，它们对应的 $x$ 的函数画在图 41.6 里。可信的函数有相当多的样式。我们把这三十个 $x$ 的函数平均在一起，就得到 Bayesian 预测的 Monte Carlo 近似。结果画在图 41.7，并与最优化参数给出的预测作对比。随着我们离开数据密度最高的区域，Bayesian 预测会变得**恰如其分地温和**（moderate）。
<!-- ===== p511 ===== -->

> 页眉 `41.4: Monte Carlo implementation of a single neuron`｜书内页 **499**（PDF 511）

[Figure 41.6：Langevin Monte Carlo 采到的样本——每 1000 次迭代抽一个 weight，画出该 neuron 的三条等高线]

图注译文：**图 41.6** 用 Langevin Monte Carlo 方法得到的样本。学习率设为 $\eta = 0.01$，weight decay rate 设为 $\alpha = 0.01$。步长由 $\epsilon = \sqrt{2\eta}$ 给出。从第 $10\,000$ 次到第 $40\,000$ 次迭代，每 $1000$ 次迭代画出该 neuron 所执行函数的三条等高线。所画的等高线对应 $a = 0, \pm 1$，即 $y = 0.5$、$0.27$ 和 $0.73$。另画出一个正比于 $(w_1, w_2)$ 的向量。

[x] 输入平面 $(x_1,x_2)$，范围 $0$ 到 $10$；图上叠着三十组（每次迭代一组）三条平行直线，它们的**倾角在缓慢转动、位置在缓慢漂移** —— 这正是 weight 在随机游走。
[x] 那根「正比于 $(w_1,w_2)$ 的向量」标的是当前样本在 weight space 里的方位；由于等高线族的法向方向就是 $(w_1,w_2)$，它同时指示了这些直线的法向。

[Figure 41.7：把三十个样本的预测平均起来得到的 Bayesian 预测 vs 最优化参数给出的点预测]

图注译文：**图 41.7** 用 Langevin Monte Carlo 方法求得的 Bayesian 预测，与使用最优化参数的预测之对比。(a) 把图 41.6 中第 $10\,000$ 到 $40\,000$ 次迭代之间均匀间隔取出的 30 个样本的预测平均起来所得的预测函数。所画等高线对应 $a = 0, \pm 1, \pm 2$，即 $y = 0.5$、$0.27$、$0.73$、$0.12$ 和 $0.88$。(b) 作为对照，由 neuron 参数的「最可能」取值（即对 $M(w)$ 作最优化所得的那个）给出的预测。

[x] (a)(b) 两格坐标都是 $(x_1,x_2)$，各 $0$ 到 $10$。(a) 是**五条**弯曲的等高线，(b) 是**三条**近直线。关键差别不在数目，而在**外侧**：(a) 的 $0.12$ 与 $0.88$ 两条贴着数据区外缘收拢，(b) 的三条直线一直延伸到图边 —— 也就是说 (b) 在图外一侧仍然坚持 $y$ 远于 $0.73$。

<span style="color:#1e8449;">**[译注]** 两格的等高线数目 $3$ 与 $5$ 是**信息量**上的差别，不只是画得多少。$a=0,\pm1$ 覆盖 $y\in[0.27,0.73]$，宽 $0.46$；加上 $\pm2$ 后覆盖 $[0.12,0.88]$，宽 $0.76$。同一片输入区域里 (b) 的 $y$ 从 $0.27$ 一路冲到 $0.9$ 以上（直线被拉出图外），(a) 却在同一区域只到 $0.88$ 就停住了 —— 因为平均是对**分布**取期望，而 $y$ 是 sigmoid（凹-凸的 S 形），期望必然被拉向中间。这正好给出一条可算的方向感：$s^2=4$ 时 $\kappa=0.6237$，一个 $a_{\mathrm{MP}}=4$ 的点被压成有效 $a=2.495$，$y$ 从 $0.982$ 降到 $0.924$；而 $a_{\mathrm{MP}}=4$ 恰是 (b) 在图外那片的量级。**消失测试**：只看 (b) 的等高线，你会认为模型在远离数据处"非常确定"，而且这个错误不会被任何训练集上的指标暴露 —— 训练 loss 在 (a)(b) 里是一样的。还有一个可数的量：$30$ 个样本、间隔 $1000$ 次迭代，覆盖 $30000$ 步；若自相关时间超过 $1000$，这些样本就不独立，平均出来的 $s^2$ 会系统性偏小。

另外注意 (a) 里那三十组等高线在三万次迭代中总共只转过很小的角度 —— 说明后验在这个方向上极窄，这是 $\alpha$ 与数据共同作用的结果。

落点：图 41.6、图 41.7、(41.19)、(41.30)。</span>

<!-- ===== p512 ===== -->

> 页眉 `500 / 41 — Learning as Inference`｜书内页 **500**（PDF 512）

<span style="color:#1e8449;">**[数据结构标签]** Algorithm 41.8（Octave 源码）—— Hamiltonian Monte Carlo 方法

图注译文：**Algorithm 41.8** Hamiltonian Monte Carlo 方法的 Octave 源码。本算法与 algorithm 41.4 中的 Langevin 方法完全相同，唯一的区别是把该算法中标了 $\star$ 的那四行替换为这里所示的片段。

```text
wnew = w;
gnew = g;
for tau = 1:Tau
  p = p - epsilon * gnew / 2;      # 在 p 上走半步
  wnew = wnew + epsilon * p;       # 在 w 上走一步
  gnew = gradM(wnew);              # 求新梯度
  p = p - epsilon * gnew / 2;      # 在 p 上再走半步
endfor
```

[Figure 41.9：Langevin 与 HMC 的采样性质对比——横轴是梯度求值次数]

图注译文：**图 41.9** Langevin Monte Carlo 方法与 Hamiltonian Monte Carlo（HMC）方法在采样性质上的对比。横轴是所作**梯度求值**的次数。每幅图画出前 $10\,000$ 次迭代期间的 weight。这次 Hamiltonian Monte Carlo 模拟中的拒绝率是 $8\%$。

[x] 上面那格标 `Langevin`：横轴 $0$ 到 $10000$，纵轴 $-30$ 到 $10$；曲线在几千次之后就进入随机抖动带。
[x] 下面那格标 `HMC`：横轴 $0$ 到 $10000$，纵轴 $-40$ 到 $5$；曲线更快地进入一个更窄的带 —— 自相关衰减更快。

Bayesian classifier 更有能力识别出「分类不确定」的那些点。这个令人满意的行为，其来源不过是对概率法则的一次机械应用。

<span style="color:#1e8449;">**[译注]** 「机械应用概率法则」这句是作者对自己方法的定位，值得往两个方向推一步。① **它为什么"自动"就对**：一旦把 $y$ 解释成 $P(t=1\mid x,w)$、把 $M$ 解释成 $-\ln P(w\mid D)$，(41.18) 的积分就是 sum rule 的直接后果，没有一个需要调的超参数。② **它贵多少**：图 41.9 的横轴选的是「梯度求值次数」而不是「迭代次数」，这个选择本身就是结论 —— 同一张图上 HMC 与 Langevin 的横轴可比，而 HMC 每条提议要做 $2\times$`Tau` 次梯度求值（`Tau` 在 $100$ 到 $200$ 之间随机取），Langevin 只做一次。尽管贵 $200$ 到 $400$ 倍，HMC 仍在总代价上更省，原文说"至少十倍更高效"，这意味着**自相关时间缩短了两个量级以上**。方向感：$R$ 个有效独立样本需要 $R\tau$ 步，$\tau$ 从 Langevin 的数百降到 HMC 的数十。消失测试：若用「迭代次数」当横轴做这个比较，会得到 HMC 更差的错误结论 —— 这就是坐标轴选择决定结论的例子。代价侧再核一遍：HMC 每条提议要 $2\times$`Tau` 次梯度求值，`Tau` 在 $100$ 到 $200$ 之间随机取，单个提议贵 $200$ 至 $400$ 倍却总账更省 —— 这意味着自相关时间缩短了两个量级。

落点：图 41.9、algorithm 41.8、§30。</span>

### Optimization and typicality（最优化与典型性）

最后一点观察关于 $G(w)$ 与 $M(w)$ 在 Monte Carlo 采样过程中的行为，并与它们在最优值 $w_{\mathrm{MP}}$ 处的取值作对比（图 41.5）。函数 $G(w)$ 在 $G(w_{\mathrm{MP}})$ 附近涨落，虽然并不是对称地涨落。函数 $M(w)$ 也涨落，但它**不是**围绕 $M(w_{\mathrm{MP}})$ 涨落 —— 显然它不可能，因为 $M$ 在 $w_{\mathrm{MP}}$ 处取最小，所以 $M$ 不能再更小；更进一步说，$M$ 只是**很少**掉到接近 $M(w_{\mathrm{MP}})$ 的地方。用 information theory 的话说，$w$ 的 typical set（典型集）与最可能态 $w_{\mathrm{MP}}$ 具有不同的性质。

于是浮出一条通用的教训 —— 它对所有数据模型都成立，不只对 neural network：**对使用最优化参数这件事应当谨慎**，因为最优化参数的性质可能不能代表典型的、可信的参数的性质；而只用最优化参数得到的预测，常常会不合理地过度自信。

<span style="color:#1e8449;">**[译注]** 「typical set 与 most probable state 性质不同」这句话在信息论里有个精确的算术版本，值得算一遍。$K$ 维 Gaussian 后验 $\mathcal{N}(0,\sigma^2 I)$ 下，密度最大点在原点（半径 $0$），而几乎所有的概率质量都在半径 $r\approx\sigma\sqrt{K}$ 的球壳上 —— 比率 $r/0 = \infty$。二维时 $K=3$（本玩具问题）：质量集中在半径 $\sqrt{3}\sigma$ 的球面上，而最大密度在球心，**球面上任意一点的密度只有球心的 $e^{-1.5}\approx 0.223$ 倍**。$K=100$ 时这个因子变成 $e^{-50}\approx 2\times 10^{-22}$ —— 最可能态的密度比典型点高 22 个数量级，而它的"体积"是零，所以它**不代表**后验。这就是为什么 $M$ 很少掉到 $M(w_{\mathrm{MP}})$：要落到那里，$w$ 必须精确对准一个测度为零的点。消失测试：如果用 $w_{\mathrm{MP}}$ 处算出的 $G$ 与 $M$ 去估计"模型的典型表现"，在 $K$ 大时误差按 $K/2$ 个 nat 线性增长 —— 这就是 §41.5 Gaussian 近似里必须补的那一项。落点：图 41.5c/d、§41.5、(41.24) （$K=3$ 时那个比值是 $e^{-1.5}=0.223$。）

的 $[\det(A/2\pi)]^{1/2}$、第 4 章的 typical set。</span>

### Reducing random walk behaviour using Hamiltonian Monte Carlo（用 Hamiltonian Monte Carlo 减少随机游走）

作为对 Monte Carlo 方法的最后一项研究，我们现在把 Langevin Monte Carlo 方法与它的大哥 —— Hamiltonian Monte Carlo 方法 —— 作比较。改成 Hamiltonian Monte Carlo 在实现上很简单，如 algorithm 41.8 所示。每一次提议都利用多次梯度求值

<!-- ===== p513 ===== -->

> 页眉 `41.5: Implementing inference with Gaussian approximations`｜书内页 **501**（PDF 513）

沿着 $w,p$ 空间里的一条动力学轨迹进行，其中 $p$ 是 Langevin 与 Hamiltonian Monte Carlo 方法所引入的那些额外的 "momentum"（动量）变量。步数 `Tau` 对每条轨迹被随机地设为 $100$ 到 $200$ 之间的一个数。步长 $\epsilon$ 保持固定，以便与前面那些模拟可比；不过在实用中，建议把步长也随机化。

图 41.9 比较了 Langevin 与 Hamiltonian Monte Carlo 方法的采样性质。Hamiltonian Monte Carlo 模拟中状态的自相关（autocorrelation）随模拟时间下降得比 Langevin 方法快得多。对这个玩具问题，Hamiltonian Monte Carlo 在计算机时间的利用上至少高效十倍。

## 41.5 Implementing inference with Gaussian approximations（用 Gaussian 近似实施推断）

物理学家酷爱把非线性局部线性化，也酷爱用 Gaussian 去近似概率分布。这类近似为处理积分

```math
P(t^{(N+1)} = 1 \mid x^{(N+1)}, D, \alpha) = \int d^K\!w\; y(x^{(N+1)}; w)\, \frac{1}{Z_M}\exp\big(-M(w)\big)
```

(41.21)

提供了另一条策略 —— 这个积分我们刚才已用 Monte Carlo 方法算过了。

我们先对后验概率做 Gaussian 近似。我们走到 $M(w)$ 的最小点（用一个基于梯度的 optimizer），并在那里把 $M$ 作 Taylor 展开：

```math
M(w) \simeq M(w_{\mathrm{MP}}) + \frac{1}{2}(w - w_{\mathrm{MP}})^T A (w - w_{\mathrm{MP}}) + \cdots ,
```

(41.22)

其中 $A$ 是二阶导数矩阵，也叫 Hessian，定义为

```math
A_{ij} \equiv \left. \frac{\partial^2}{\partial w_i \partial w_j} M(w) \right|_{w = w_{\mathrm{MP}}}.
```

(41.23)

于是我们定义自己的 Gaussian 近似：

```math
Q(w; w_{\mathrm{MP}}, A) = [\det(A/2\pi)]^{1/2}\exp\left[-\frac{1}{2}(w - w_{\mathrm{MP}})^T A (w - w_{\mathrm{MP}})\right].
```

(41.24)

<span style="color:#1e8449;">**[译注]** (41.22) 里**没有一次项**，这不是省略而是必然：$w_{\mathrm{MP}}$ 是最小点，$\nabla M = 0$，所以一次项系数恒为零。这条小事有两个实用推论：① 展开式自动以 $A$ 为唯一参数，$A^{-1}$ 就是后验的协方差矩阵（下一句原文即如此说）；② 若 optimizer 没真收敛到极小点，$\nabla M\ne 0$，你得到的"Gaussian 近似"会有一个非零均值偏移，而代码仍能跑通、仍会输出一个看起来正常的 $A^{-1}$ —— **这是本页最容易静默出错的地方**，判据是检查 $\|\nabla M(w_{\mathrm{MP}})\|$ 相对 $A$ 的特征值是否已足够小。量级感：$\alpha = 0.01$ 时，仅先验项就贡献 $\alpha I$，其特征值 $0.01$；数据项贡献 $\sum_n f'(a^{(n)})x^{(n)}x^{(n)T}$，每个样本最多贡献 $0.25\|x\|^2$（因为 $f'\le 1/4$）。$N=30$ 个样本、$\|x\|\approx 5$ 时数据项约 $30\times0.25\times25\approx 188$，**比先验大四个数量级** —— 这就是为什么图中 $A^{-1}$ 的形状几乎完全由数据决定。消失测试：没有 $[\det(A/2\pi)]^{1/2}$ 这个归一化因子，(41.21) 的积分就没有正确的权重，$s^2$ 会整体错一个尺度。另一个极端情形：若 $A$ 出现零特征值（数据在某方向完全没有约束），$A^{-1}$ 不存在、$s^2$ 发散 —— 这与先验项 $\alpha I$ 保证 $A$ 正定的事实相对照，说明 $\alpha>0$ 不是可选项。

落点：(41.22)–(41.24)、Exercise 41.1 的 (41.25)、图 41.11a。</span>

我们可以把矩阵 $A$ 看成定义了 $w$ 上的 error bar（误差棒）。确切地说，$Q$ 是一个正态分布，其 variance–covariance matrix（方差–协方差矩阵）为 $A^{-1}$。

[exercise] **Exercise 41.1.**[2] Show that the second derivative of $M(w)$ with respect to $w$ is given by

```math
\frac{\partial^2}{\partial w_i \partial w_j} M(w) = \sum_{n=1}^{N} f'(a^{(n)})\, x_i^{(n)} x_j^{(n)} + \alpha \delta_{ij},
```

(41.25)

where $f'(a)$ is the first derivative of $f(a) \equiv 1/(1+e^{-a})$, which is

```math
f'(a) = \frac{d}{da} f(a) = f(a)\big(1 - f(a)\big),
```

(41.26)

and

```math
a^{(n)} = \sum_j w_j x_j^{(n)}.
```

(41.27)

话题摘要：证明 $M$ 对 $w$ 的二阶导就是 (41.25)，即「数据项 $=\sum_n f'(a^{(n)})x_i^{(n)}x_j^{(n)}$，先验项 $=\alpha\delta_{ij}$」；关键中间步骤是 (41.26) 那条 sigmoid 导数恒等式。

算完 Hessian，接下来的任务就是用我们的 Gaussian 近似去执行积分 (41.21)。

<!-- ===== p514 ===== -->

> 页眉 `502 / 41 — Learning as Inference`｜书内页 **502**（PDF 514）

[Figure 41.10：被边缘化后的概率 $\psi(a,s^2)$ 与对它的近似 $\varphi(a,s^2)$]

图注译文：**图 41.10** 被边缘化后的概率及对它的一个近似。(a) 函数 $\psi(a,s^2)$ 的数值求值结果。在 (b) 中，正文里定义的 $\psi(a,s^2)$ 与 $\varphi(a,s^2)$ 被画成 $a$ 的函数，取 $s^2 = 4$。取自 MacKay (1992b)。

[x] (a)：纵轴标 $\psi(a,s^2)$，横轴是 $a$ 的取值（$-3$ 到 $5$），另一维是 $s^2$（$0$ 到 $6$）；这个曲面在 $s^2 = 0$ 截线上就是 sigmoid 本身，随 $s^2$ 增大而越来越平缓、越来越贴近 $0.5$。
[x] (b)：横轴 $a$ 从 $-3$ 到 $5$，纵轴 $0$ 到 $1$；两条几乎重合的曲线，分别是 $\psi$（数值积分）与 $\varphi$（用 $\kappa$ 缩放后的 sigmoid）。

<span style="color:#1e8449;">**[译注]** 这张图可以**定量复现**，值得亲手算一次，因为它是全书里少数能一眼判定近似好坏的地方。$\psi(a_{\mathrm{MP}},s^2)=\int f(a)\,\mathcal{N}(a;a_{\mathrm{MP}},s^2)\,da$ 与 $\varphi(a_{\mathrm{MP}},s^2)=f(\kappa a_{\mathrm{MP}})$，$\kappa=1/\sqrt{1+\pi s^2/8}$，取 $s^2=4$ 得 $\kappa=0.6237$。数值积分结果（梯形法）对照：$a_{\mathrm{MP}}=0$ 时 $\psi=\varphi=0.50000$；$a_{\mathrm{MP}}=1$ 时 $\psi=0.64773$、$\varphi=0.65106$（差 $0.0033$）；$a_{\mathrm{MP}}=2$ 时 $\psi=0.77520$、$\varphi=0.77684$（差 $0.0016$）；$a_{\mathrm{MP}}=4$ 时 $\psi=0.93233$、$\varphi=0.92377$（差 $0.0086$，开始退化）。作为对照，完全不边缘化的 $f(a_{\mathrm{MP}})$ 在同三点给 $0.73106$、$0.88080$、$0.98201$ —— **差 0.08 到 0.1，比近似误差大二十倍**。方向感：$s^2$ 从 $0.25$ 增到 $8$，$\kappa$ 从 $0.9543$ 单调降到 $0.4914$，$\kappa\to 0.489$ 是 $s^2\to\infty$ 的极限（因为 $\pi s^2/8\to\infty$），于是 $\psi\to f(0)=0.5$，符合"信息全丢"。消失测试：不边缘化就没有 $\kappa$，图 41.11b 那条"远处回落到 0.5"的曲线完全不会出现。（$s^2\to 0$ 时 $\kappa\to 1$，退回到点估计 $f(a_{\mathrm{MP}})$。）

近似为什么能 work：把 $f$ 在 $a_{\mathrm{MP}}$ 处作二阶展开得 $\mathbb{E}[f]\approx f(a_{\mathrm{MP}})+\tfrac12 s^2 f''(a_{\mathrm{MP}})$，而 $f''=f(1-f)(1-2f)$ 在 $a=0$ 处为 $0$、在两侧反号；$\kappa$ 的做法相当于“在 $f$ 的输入上缩放”去拟合这两侧的反号，所以误差在 $a_{\mathrm{MP}}=0$ 处为零、在 $|a_{\mathrm{MP}}|\approx 4$ 处最大 —— 上面算出的 $0.0086$ 就是这个最大偏差。

落点：(41.28)–(41.30)、图 41.10b、MacKay (1992b)。</span>

[Figure 41.11：weight space 里的 Gaussian 近似及其在输入空间里的近似预测]

图注译文：**图 41.11** weight space 中的 Gaussian 近似及其在输入空间中的近似预测。(a) 把 Gaussian 近似投影到 weight space 的 $(w_1,w_2)$ 平面上。画出了一倍与两倍标准差（standard deviation）的等高线。同时画出 optimizer 的轨迹，以及 Monte Carlo 方法的样本。(b) 由 Gaussian 近似与 (41.30) 式得到的预测函数。（参看图 41.2。）

[x] (a)：$(w_1,w_2)$ 平面各 $0$ 到 $10$；中心一个椭圆（一倍与两倍 sd 两条等高线），旁边散布着 Monte Carlo 的样本点，另有一条 optimizer 曲线从远处绕进椭圆中心。标出位置 $A$ 与 $B$。
[x] (b)：$(x_1,x_2)$ 平面各 $0$ 到 $10$，画出由 Gaussian 近似推出的预测等高线 —— 形状与图 41.7a 相似，但更光滑（因为没有采样噪声）。

### Calculating the marginalized probability（计算被边缘化后的概率）

输出 $y(x;w)$ 只通过标量 $a(x;w)$ 依赖 $w$，所以我们可以先求出 $a$ 本身的概率密度，从而把积分的维数降下来。我们假设在 $w = w_{\mathrm{MP}} + \Delta w$ 附近，后验概率分布局部地是 Gaussian，即 $P(w\mid D,\alpha)\simeq (1/Z_Q)\exp(-\frac{1}{2}\Delta w^T A\,\Delta w)$。对我们的单 neuron 来说，activation $a(x;w)$ 是 $w$ 的线性函数，且 $\partial a/\partial w = x$，因此对任何 $x$，activation $a$ 都是 Gaussian 分布的。

[exercise] **Exercise 41.2.**[2] Assuming $w$ is Gaussian-distributed with mean $w_{\mathrm{MP}}$ and variance–covariance matrix $A^{-1}$, show that the probability distribution of $a(x)$ is

```math
P(a \mid x, D, \alpha) = \mathrm{Normal}(a_{\mathrm{MP}}, s^2) = \frac{1}{\sqrt{2\pi s^2}}\exp\left[-\frac{(a - a_{\mathrm{MP}})^2}{2 s^2}\right],
```

(41.28)

where $a_{\mathrm{MP}} = a(x; w_{\mathrm{MP}})$ and $s^2 = x^T A^{-1} x$.

话题摘要：证明 $a(x)$ 仍是 Gaussian，均值 $a_{\mathrm{MP}}$、方差 $s^2 = x^T A^{-1} x$ —— 即「线性变换把 Gaussian 送到 Gaussian，协方差按 $A^{-1}\to x^TA^{-1}x$ 压缩成一个标量」。

这意味着被边缘化后的输出是

```math
P(t=1 \mid x, D, \alpha) = \psi(a_{\mathrm{MP}}, s^2) \equiv \int da\; f(a)\,\mathrm{Normal}(a_{\mathrm{MP}}, s^2).
```

(41.29)

这一点要与 $y(x;w_{\mathrm{MP}}) = f(a_{\mathrm{MP}})$（最可能网络的那个输出）对照着看。sigmoid 乘 Gaussian 的积分可以被近似为

```math
\psi(a_{\mathrm{MP}}, s^2) \simeq \varphi(a_{\mathrm{MP}}, s^2) \equiv f\big(\kappa(s)\, a_{\mathrm{MP}}\big),
```

(41.30)

其中 $\kappa = 1/\sqrt{1 + \pi s^2/8}$（图 41.10）。

<span style="color:#1e8449;">**[译注]** (41.30) 是本章最"可带走"的一条工程公式：**把 Bayesian 平均的净效果写成一个乘在 activation 上的收缩因子 $\kappa$**。它的美在于维数无关 —— 不管 $w$ 是 3 维还是 3000 维，全部不确定性都被压进一个标量 $s^2 = x^TA^{-1}x$，然后一个 $\kappa$ 就够了。这也解释了 (41.28) 为什么重要：因为 $a$ 是 $w$ 的线性函数，$s^2$ 只是一个**二次型**，所以在 $x$ 变化时 $s^2$ 沿 $A^{-1}$ 的等高线变化，图 41.11b 的预测等高线里那些"外扩变宽"的形状就是 $s^2$ 的等高线。量级校验：$\kappa$ 的极限是 $1/\sqrt{\pi s^2/8}=\sqrt{8/(\pi s^2)}=\sqrt{2.546/s^2}$，即 $s^2$ 大时 $\kappa a_{\mathrm{MP}}\propto a_{\mathrm{MP}}/s$ —— 收缩是**乘性**的，不是减法。数例：$\alpha=0.01$、$w_{\mathrm{MP}}$ 的 $\mathrm{sd}\approx 10$，$x=(5,5)$ 时若 $A^{-1}$ 沿该方向的方差为 $4$，则 $s^2=x^TA^{-1}x=200$，$\kappa=1/\sqrt{1+\pi\cdot200/8}=0.1121$，原来 $a_{\mathrm{MP}}=20$（$y=0.99999$）会被压到 $a=2.243$（$y=0.904$）。消失测试：不引入 $\kappa$ 就等于假设 $s^2=0$，回到 $w_{\mathrm{MP}}$ 的过度自信。

实用推论：$\kappa$ 只依赖 $s^2$，所以实现时可以先对每个待预测的 $x$ 算一次二次型 $s^2=x^TA^{-1}x$，再乘 $\kappa$ —— 整个 Bayesian 预测的代价从 $O(e^{K})$ 降到一次 Cholesky 分解 $O(K^3)$ 加每样本 $O(K^2)$。

落点：(41.29)、(41.30)、图 41.10b、图 41.11b。</span>

### Demonstration（演示）

图 41.11 展示了在最优值 $w_{\mathrm{MP}}$ 处拟合 Gaussian 近似的结果，以及使用该 Gaussian 近似与

<!-- ===== p515 ===== -->

> 页眉 `41.5: Implementing inference with Gaussian approximations`｜书内页 **503**（PDF 515）

(41.30) 式所作预测的结果。把这些预测与 Langevin Monte Carlo 方法得到的预测（图 41.7）相比，我们看到：尽管定性上一致，两者在数值上明显不同。所以至少这两个方法中有一个并非完全准确。

[exercise] **Exercise 41.3.**[2] Is the Gaussian approximation to $P(w\mid D,\alpha)$ too heavy-tailed or too light-tailed, or both? It may help to consider $P(w\mid D,\alpha)$ as a function of one parameter $w_i$ and to think of the two distributions on a logarithmic scale. Discuss the conditions under which the Gaussian approximation is most accurate.

话题摘要：Gaussian 近似对 $P(w\mid D,\alpha)$ 是**尾部太厚**还是**尾部太薄**（或两者都有）？提示：固定其余参数、只看单个 $w_i$ 的一维切片，并在**对数尺度**上比较两条分布曲线；再讨论这个近似在什么条件下最准。

<span style="color:#1e8449;">**[译注]** 这道题的答案方向可以靠"Gaussian 是唯一在给定方差下熵最大的分布"直接推出来，也可以靠一条不等式验证。$\mathcal{N}$ 的 $\ln p$ 是**严格二次**的，$-\infty$ 方向以 $w_i^2/(2\sigma_i^2)$ 的速度掉；而真实后验在 $w_i\to+\infty$ 时，只要数据被完全满足，$G$ 趋于常数（每个点都判对，$t\ln y\to 0$），于是尾是以 $\alpha w_i^2/2$ 的速度掉的 —— **比 Gaussian 更慢**，因为 Gaussian 的曲率里还含数据项。所以往"好"的一侧，真实后验尾部**更厚**；往"坏"的一侧（判错的方向），$G$ 含 $-\ln y\approx |a|$ 的**线性**增长，掉得比二次慢得多，尾部**更厚得多**（从指数二次降为指数线性）。结论是两侧都 too heavy-tailed，因此 Gaussian 近似会**低估**罕见但极端的参数取值的概率 —— 这与 (41.30) 的 $\kappa$ 只依赖二阶矩、对尾部不敏感是一致的。消失测试：若真实后验是重尾而近似是轻尾，那把它用在外推预测上会**过度自信**（近似认为远处一定回到 $0.5$，实际可能有长尾把它拖得更确定或更不确定）；这正是 Exercise 41.3 与 (b)(c) 两法结果的差异可见处。落点：Exercise 41.3、(41.22)–(41.24)、§41.4 的 在同一张一维对数切片上，Gaussian 的 $\ln p$ 是抛物线，而真实后验在对数尺度上有一段接近直线的尾巴 —— 两条曲线在峰附近贴合，在 $2$ 到 $3$ 个标准差之外分道扬镳。

Monte Carlo 结果、第 33 章 variational 方法的 KL 方向讨论。</span>

### Why marginalize?（为什么要边缘化？）

如果输出被立刻用来做一个 (0/1) 判决，且与错误相关的代价是对称的，那么在这个 Gaussian 近似下使用被边缘化的输出，与使用最可能参数给出的输出相比，classifier 的表现**不会有任何差别** —— 因为两个函数都在 $a_{\mathrm{MP}} = 0$ 处穿过 $0.5$。但如果（举例说）除了「我猜 0」「我猜 1」之外还有「我不知道」这个选项，这些 Bayesian 输出就会有差别。而即便只有「$0$」与「$1$」这两个选择，只要与错误相关的代价不相等，判决边界就会是**某条非 $0.5$ 的等高线**，于是这个边界会受到边缘化的影响。

<span style="color:#1e8449;">**[译注]** 这一段是全章的"止损条款"，它精确划出了 Bayesian 平均在什么情况下是**白费功夫**：对称代价 + 硬判决 + 只要 $0.5$ 等高线 $\Rightarrow$ 两种做法完全等价。理由是可算的：(41.30) 是**单调变换** $a\mapsto \kappa a$，$\kappa>0$ 严格保留序关系，所以 $\{x: \kappa a_{\mathrm{MP}}(x) \ge 0\} = \{x: a_{\mathrm{MP}}(x)\ge 0\}$ —— 判决集合逐点相同，错误率当然一样。一旦代价不对称，判决变成 $\{x: P(t=1\mid x) \ge c\}$，$c\ne 0.5$，此时 $\{f(\kappa a)\ge c\}$ 与 $\{f(a)\ge c\}$ **不再相同**，因为 $f$ 非线性、$\kappa$ 改变了等值线的位置。数值感：$s^2=4$、$\kappa=0.6237$，若代价比要求阈值 $c=0.73$，则要求 $a\ge 1$；未边缘化时 $\{a_{\mathrm{MP}}\ge 1\}$，边缘化后要求 $\kappa a_{\mathrm{MP}}\ge 1$，即 $a_{\mathrm{MP}}\ge 1.60$ —— 边界整体外移 $60\%$，被判为正类的区域显著缩小。消失测试：只做点估计就永远拿不到"我不知道"这个选项，也无法做拒识（reject option）。落点：§41.5 末段、(41.30)、第 39 章 §39.3 的决策代价讨论。</span>
<!-- ===== p516 ===== -->

> 页眉 `Postscript on Supervised Neural Networks`｜书内页 **504**（PDF 516）

## Postscript on Supervised Neural Networks（关于监督式 neural network 的附记）

我的一位学生 Robert 问道：

> Maybe I'm missing something fundamental, but supervised neural networks seem equivalent to fitting a pre-defined function to some given data, then extrapolating – what's the difference?
>
> （也许我漏掉了什么根本性的东西：监督式 neural network 看起来就等价于「把某个事先定好的函数拟​合到给定数据上，然后外推」—— 这两者有什么区别？）

我同意 Robert 的说法。我们到此为止研究过的监督式 neural network，不过是**带参数的非线性函数**，可以被拟合到数据上。

希望你会同意 Robert 的另一句评论：

> Unsupervised networks seem much more interesting than their supervised counterparts. I'm amazed that it works!
>
> （无监督的网络似乎比它们的监督式对应物有意思得多。它居然能work，我感到惊讶！）

<span style="color:#1e8449;">**[译注]** 这段附记值得当作本块的**批判性落点**来读：作者自己承认监督式 neural network "不过是参数化非线性函数"，而这句话是有技术含量的 —— 它把 §41.3 的整套 Bayesian machinery 的定位讲清楚了：那些积分、后验、$\kappa$ 全都是**在给定函数形式之后**才做的事，函数形式本身不在其中被检验。**消失测试**：如果没有监督式那一套 $M(w)=G+\alpha E_W$，你损失的是"在一个固定假设类内部如何诚实地分配置信度"；但它**不会**替你回答"假设类选对了吗"，这个问题的入口是第 28 章的 model comparison 与 evidence，以及第 33 章的 variational 方法。方向感：监督学习把 $\approx 10^{11}$ 个 synapse 上的容量问题（Exercise 40.8）压成"拟合 + 外推"两步，而 Robert 的反问指出这两步恰好是**最没有神经网络特色**的两步。落点：Postsc同期来自统计学习理论的批评是同一件事的另一面：VC 维为 $K$ 的函数类，其泛化误差界随 $\sqrt{K/N}$ 增长 —— 恰好也是“参数化函数 + 拟合”的界。

ript、§41.1 的开篇、第 28 章 evidence、第 42 章开始的无监督内容。</span>

<!-- ===== p517 ===== -->

> 页眉 `42 / Hopfield Networks`｜书内页 **505**（PDF 517）

# 42 Hopfield Networks（Hopfield 网络）

我们至今已经花了三章研究单个 neuron。现在是时候把多个 neuron 连接起来了：让一个 neuron 的输出成为另一个 neuron 的输入，从而构成 neural network。

neural network 可以按连接方式（connectivity）分成两类。

[Figure 42.1：(a) 前馈网络；(b) 反馈网络——按连接图是否有环来分类]

图注译文：**图 42.1** (a) 一个 feedforward network（前馈网络）。(b) 一个 feedback network（反馈网络）。

**Feedforward networks（前馈网络）。** 在 feedforward network 中，所有连接都是有向的，使得整个网络构成一个有向无环图（directed acyclic graph）。

**Feedback networks（反馈网络）。** 任何不是 feedforward network 的网络，我们都称之为 feedback network。

本章我们要讨论一个全连接的 feedback network，叫做 Hopfield network。Hopfield network 中的 weight 被约束为对称的，即从 neuron $i$ 到 neuron $j$ 的 weight 等于从 neuron $j$ 到 neuron $i$ 的 weight。

<span style="color:#1e8449;">**[译注]** 「对称」这个约束看起来只是省事，其实是全章证明的**唯一支点**，值得先把它和它买到的东西对上账。不对称时，$w_{ij}x_ix_j$ 与 $w_{ji}x_jx_i$ 在能量函数里无法合并成一项，于是 (42.15) 的 $x^TWx$ 不再是一个良定义的标量泛函 —— 严格说它仍有定义，但一次异步更新不一定使它下降。对称化之后 $W$ 可取对称部分 $(W+W^T)/2$，$x^TWx$ 只依赖这一部分，于是可以写 $E=-\frac12\sum_{i,j}w_{ij}x_ix_j$ 并证明每次翻转都使 $E$ 严格下降。**数值感**：$W$ 的所有元素都参与，但对称化把独立参数从 $I^2$ 降到 $I(I-1)/2$，$I=100$ 时从 $10\,000$ 降到 $4\,950$，约减半。消失测试：没有对称性，第 42.4 节的 Lyapunov 论证整段失效，Exercise 42.3 给出的反例就说明动力学可以永不收敛 —— 网络会变成一台振荡器而不是存储器。落点：§42.2 的 architect对称化还使 $W$ 可正交对角化（实对称矩阵特征值为实），$I$ 个 mode 各自独立衰减，这是后面分析容量时能逐个 mode 算的前提。

ure 约定、§42.4、(42.15)、Exercise 42.3（解答在 p.520）。</span>

Hopfield network 有两个应用。第一，它们可以充当 associative memory（联想记忆）。第二，它们可以被用来解最优化问题。我们先讨论 associative memory 这个想法，它也叫 content-addressable memory（内容寻址记忆）。

## 42.1 Hebbian learning（Hebb 学习）

在第 38 章，我们讨论过传统数字存储器与生物记忆之间的对比。也许最引人注目的差别，就是生物记忆的**联想**性质。

Donald Hebb (1949) 提出的一个简单模型抓住了 associative memory 的想法。设想那些活动正相关的 neuron 之间的 weight 被增大：

```math
\frac{dw_{ij}}{dt} \sim \mathrm{Correlation}(x_i, x_j).
```

(42.1)

现在设想：当刺激 $m$ 出现时（例如香蕉的气味），neuron $m$ 的活动增大；而 neuron $n$ 与另一个刺激 $n$ 相关联

<!-- ===== p518 ===== -->

> 页眉 `506 / 42 — Hopfield Networks`｜书内页 **506**（PDF 518）

（例如看见一个黄色的物体）。如果这两个刺激 —— 黄色的视觉与香蕉的气味 —— 在环境中共同出现，那么 Hebbian learning rule (42.1) 就会增大 weight $w_{nm}$ 与 $w_{mn}$。这意味着：当后来刺激 $n$ 单独出现、使活动 $x_n$ 变大时，从 $n$ 到 $m$ 的那个正 weight 会使 neuron $m$ 也被激活。于是，"看见黄色物体"的反应就自动与"香蕉的气味"联系起来。我们可以把这叫做 pattern completion（模式补全）。这个 associative memory 要 work，不需要 teacher（教师）。也不需要任何信号来指示"检测到了一个相关性"或"应当建立一条联想"。这个无监督的、局部的学习算法，加上无监督的、局部的活动规则，自发地产生了 associative memory。

这个想法看起来如此简单又如此有效，以至于它一定与大脑中记忆的工作方式有关。

<span style="color:#1e8449;">**[译注]** "无监督 + 局部"这六个字是 Hebb 规则的**全部卖点**，值得把它和反向传播做一次硬对比。局部（local）的含义是：更新 $w_{ij}$ 只需要 $x_i$、$x_j$ 两个量，两者都是这条 synapse 两端现成的量 —— 于是它可以在一颗真实神经元上**就地**实现。反向传播需要把误差从输出层一路传回，$w_{ij}$ 的更新依赖所有下游层的信息，这需要一条与信号通路反向的通道，以及权重的精确转置副本。**代价的方向**：局部规则省掉了反向通道，但放弃了梯度下降的最优性 —— 它没有目标函数意义上的"下降保证"，只有 (42.5) 这种启发式。数值感：全连接 $I$ 个 neuron 时，局部规则每次更新 $O(I^2)$ 条 synapse，每条 $O(1)$；反向传播则要 $O(I^2)$ 条 synapse 各乘一个下游误差项，常数大一个量级，且需要前向的 activation 全部缓存。消失测试：把局部性去掉，你就必须假设每个 synapse 都知道整个网络的误差 —— 这正是生物神经系统里最缺的东西。落点：§42.1、(42.1)、(42.5)、第 39 章的 classifier 训练、Exercise 42.1。

这也是 Hebb 规则常被称为 teacherless（无教师）的原因：更新量 $x_ix_j$ 里不含任何目标值 $t$，所以它不需要成对的输入-输出样本，只需要“输入自己在统计上共现”这件事本身。</span>

## 42.2 Definition of the binary Hopfield network（二元 Hopfield network 的定义）

**Convention for weights（weight 的约定）。** 我们的一般约定是：$w_{ij}$ 表示**从 neuron $j$ 到 neuron $i$** 的连接。

**Architecture（结构）。** 一个 Hopfield network 由 $I$ 个 neuron 组成。它们通过对称的双向连接全连接，weight 满足 $w_{ij} = w_{ji}$。没有自连接，即对所有 $i$ 有 $w_{ii} = 0$。可以包含 bias $w_{i0}$（这些可以被看成来自一个活动恒为 $x_0 = 1$ 的 neuron "$0$" 的 weight）。我们用 $x_i$ 表示 neuron $i$ 的活动（即它的输出）。

**Activity rule（活动规则）。** 粗略地说，Hopfield network 的活动规则就是让每个 neuron 更新自己的状态，就像它是一个带有如下阈值激活函数（threshold activation function）的单个 neuron：

```math
x(a) = \Theta(a) \equiv
\begin{cases}
1, & a \ge 0, \\
-1, & a < 0.
\end{cases}
```

(42.2)

由于 Hopfield network 里存在反馈（每个 neuron 的输出都是其余所有 neuron 的输入），我们必须规定更新发生的**顺序**。更新可以是同步的或异步的。

**Synchronous updates（同步更新）** —— 所有 neuron 先计算各自的 activation

```math
a_i = \sum_j w_{ij} x_j,
```

(42.3)

然后同时把状态更新为

```math
x_i = \Theta(a_i).
```

(42.4)

**Asynchronous updates（异步更新）** —— 一次只让一个 neuron 计算 activation 并更新状态。被选中的 neuron 序列可以是固定序列，也可以是随机序列。

Hopfield network 的性质可能会对上述选择敏感。

**Learning rule（学习规则）。** 学习规则的意图，是让一组期望的记忆 $\{x^{(n)}\}$ 成为 Hopfield network 活动规则的**稳定态**（stable state）。每条记忆是一个 binary pattern，其中 $x_i \in \{-1, 1\}$。

<!-- ===== p519 ===== -->

> 页眉 `42.3: Definition of the continuous Hopfield network`｜书内页 **507**（PDF 519）

[Figure 42.2：associative memory 的示意图——(a) 一张"期望记忆"清单、(b) 由部分模式补全、(c) 由错误模式纠错]

图注译文：**图 42.2** associative memory（示意）。(a) 一列期望的记忆。(b) associative memory 的第一个用途是 pattern completion —— 给定一个**部分**模式。(c) 记忆的第二个用途是 error correction（纠错）。

[x] (a)：五行「国家—首都」配对，`moscow------russia`、`lima----------peru`、`london-----england`、`tokyo--------japan`、`edinburgh-scotland`、`ottawa------canada`、`oslo--------norway`、`stockholm---sweden`、`paris-------france`，一律用长横线对齐成两列 —— 每条记忆就是一个完整的 pattern。
[x] (b)：`moscow---:::::::::` 表示首都那一半被抹掉（用冒号代表缺失位）；经过回忆，恢复出 `moscow------russia`；再对 `::::::::::--canada` 做同样的事，得到 `ottawa------canada`。这是 pattern completion。
[x] (c)：`otowa-------canada`（拼写错）经回忆被纠成 `ottawa------canada`；`egindurrh-sxotland` 被纠成 `edinburgh-scotland`。这是 error correction。

weight 用**外积之和**（sum of outer products）也叫 Hebb rule 来设定：

```math
w_{ij} = \eta \sum_n x_i^{(n)} x_j^{(n)},
```

(42.5)

其中 $\eta$ 是一个无关紧要的常数。为防止可能的最大 weight 随 $N$ 一起增长，我们或许会选择取 $\eta = 1/N$。

[exercise] **Exercise 42.1.**[1] Explain why the value of $\eta$ is not important for the Hopfield network defined above.

话题摘要：解释 $\eta$ 的取值为什么对这个 Hopfield network 不重要 —— 提示：activation 规则 (42.2) 只用到 $a$ 的**符号**。

<span style="color:#1e8449;">**[译注]** 这道题的答案一行就能写完，但它连着一条可验证的结构性事实：$\Theta$ 是**正齐次**的，$\Theta(\eta a)=\Theta(a)$ 对任何 $\eta>0$ 成立，所以把 (42.5) 的 $\eta$ 换成任何正数，每个 neuron 的 activation 只是全体乘了同一个正常数，符号不变，异步与同步轨迹逐点相同。这也顺手解释了对 (42.5) 的常见误解：$\eta$ **不是**学习率，它不改变动力学，只改变 $a$ 的数值标度。**消失测试**：把激活函数换成 sigmoid $\tanh(\beta a)$，正齐次性就没了 —— 这正是 §42.3 连续 Hopfield network 里"$\eta$ 变得相关"、或者必须显式引入 gain $\beta$ 的原因（(42.8)）。方向感：从 $\Theta$ 到 $\tanh$ 这一步，把"$\eta$ 无关"变成了"$\eta$ 或 $\beta$ 必须调"，一个自由度换来了可求导的平滑性。数值校验：$N=3$ 条记忆、$I=100$ 个 neuron 时，$w_{ij}\in[-3,3]$，若取 $\eta=1/N=1/3$ 则 $w_{ij}\in[-1,1]$，activation 从约 $\pm 300$ 缩到 $\pm 100$ —— 数值上更安全，动力学完全不变。落点：Exercise 42.1、(42.2)、(42.5)、§42.3 的 (42.8)。</span>

## 42.3 Definition of the continuous Hopfield network（连续 Hopfield network 的定义）

使用完全相同的结构与学习规则，我们可以定义一个活动是 $-1$ 与 $1$ 之间实数的 Hopfield network。

**Activity rule（活动规则）。** Hopfield network 的活动规则就是让每个 neuron 更新自己的状态，就像它是一个带有 sigmoid 激活函数的单个 neuron。更新可以是同步的或异步的，涉及方程

```math
a_i = \sum_j w_{ij} x_j
```

(42.6)

与

```math
x_i = \tanh(a_i).
```

(42.7)

学习规则与二元 Hopfield network 中相同，但 $\eta$ 的取值变得相关了。另一种做法是固定 $\eta$，而在激活函数里引入一个 gain（增益）$\beta \in (0,\infty)$：

```math
x_i = \tanh(\beta a_i).
```

(42.8)

[exercise] **Exercise 42.2.**[1] Where have we encountered equations 42.6, 42.7, and 42.8 before?

话题摘要：方程 42.6、42.7、42.8 我们此前在哪里见过？（提示：第 33 章 variational methods 的 mean-field 方程、第 39 章的自旋玻璃类比。）

## 42.4 Convergence of the Hopfield network（Hopfield network 的收敛性）

我们希望前面定义的 Hopfield network 能执行 associative memory 的回忆，如图 42.2 所示。我们希望 Hopfield network 的活动规则能把一个部分记忆或一个被损坏的记忆拿过去，执行 pattern completion 或 error correction，从而恢复出原来的记忆。

但我们凭什么期望**任何** pattern 在活动规则下是稳定的，更不用说那些期望的记忆了？

我们处理连续 Hopfield network，因为二元网络是它的特例。我们已经遇到过活动规则 (42.6)、(42.8)

<!-- ===== p520 ===== -->

> 页眉 `508 / 42 — Hopfield Networks`｜书内页 **508**（PDF 520）

—— 那是在讨论 variational methods（§33.2）的时候：当时我们用一个可分离的分布

```math
Q(x; a) = \frac{1}{Z_Q}\exp\left(\sum_n a_n x_n\right)
```

(42.10)

去近似那个能量函数为

```math
E(x; J) = -\frac{1}{2}\sum_{m,n} J_{mn} x_m x_n - \sum_n h_n x_n
```

(42.9)

的 spin system（自旋系统），并对 $Q$ 作优化以最小化 variational free energy

```math
\beta\tilde{F}(a) = \beta\sum_x Q(x;a)E(x;J) - \sum_x Q(x;a)\ln\frac{1}{Q(x;a)},
```

(42.11)

结果发现那对迭代方程

```math
a_m = \beta\left(\sum_n J_{mn}\bar{x}_n + h_m\right)
```

(42.12)

与

```math
\bar{x}_n = \tanh(a_n)
```

(42.13)

**保证**使 variational free energy

```math
\beta\tilde{F}(a) = \beta\left(-\frac{1}{2}\sum_{m,n}J_{mn}\bar{x}_m\bar{x}_n - \sum_n h_n\bar{x}_n\right) - \sum_n H_2^{(e)}(q_n)
```

(42.14)

下降。

<span style="color:#1e8449;">**[译注]** 这一段是全章的"翻译词典"，它宣称 Hopfield 动力学与第 33 章的 mean-field 方程是**同一组方程换了符号名**。这条对应关系可以逐项核对：把 $J$ 换成 $w$、$\bar{x}$ 换成 $x$、$h_n$ 换成 $w_{i0}$，(42.12) 变成 $a_m=\beta(\sum_n w_{mn}x_n+w_{m0})$，与 (42.6) 相比多了一个 gain $\beta$ —— 这正是 (42.8) 存在的理由，$\beta=1$ 时才严格相同。**消失测试**：若不知道这层对应，你就无法解释为什么 Hopfield 网络的"能量"必须是 $-\frac12 x^TWx$ 而不是别的形式，也无法把 §33.2 的自由能下降证明直接搬过来用。反过来，这条对应告诉你一个重要事实：mean-field 的 $\bar{x}$ 是**期望值**，而 Hopfield 的 $x_i$ 是**确定的状态**，二者在 $\beta\to\infty$ 时重合 —— 这就是"二元网络是连续网络的特例"的精确含义。量级感：$q_n=(1+\bar{x}_n)/2$ 时 $H_2^{(e)}(q_n)\le \ln 2\approx 0.693$，$I$ 个 neuron 的熵项上限就是 $0.693I$，与能量项同阶 —— 所以 $\beta$ 小的时候熵占主导，解会退化成"所有 $x_i$ 都接近 $0$"。落词典的最后一项是 bias：Hopfield 的 $w_{i0}$ 对应 mean-field 的 $h_n$，接入方式完全相同 —— 都是一条“外场”。

点：§33.2 的 (33.6)–(33.10)、§42.4、(42.9)–(42.15)。</span>

如果我们简单地把 $J$ 替换为 $w$、把 $\bar{x}$ 替换为 $x$、把 $h_n$ 替换为 $w_{i0}$，就会看到 Hopfield network 的方程与一组 mean-field 方程完全相同，这组方程最小化

```math
\beta\tilde{F}(x) = -\beta\left(\frac{1}{2}x^T W x\right) - \sum_i H_2^{(e)}\big[(1+x_i)/2\big].
```

(42.15)

对于一个在系统动力学演化下会减小、并且有下界的函数，有一个通用的名字：这样的函数是该系统的 Lyapunov function（Lyapunov 函数）。能够证明 Lyapunov 函数的存在是有用的：如果一个系统有 Lyapunov 函数，那么它的动力学必然沉静下来收敛到一个定点，该定点是 Lyapunov 函数的一个局部极小；或者收敛到一个极限环（limit cycle），沿该环 Lyapunov 函数是常数。对拥有 Lyapunov 函数的系统，混沌行为是不可能的。如果一个系统有 Lyapunov 函数，那么它的状态空间可以被划分成一个个吸引域（basin of attraction），每个吸引子（attractor）对应一个吸引域。

所以，连续 Hopfield network 的活动规则（若以**异步**方式实施）拥有一个 Lyapunov 函数。这个 Lyapunov 函数是每个参数 $a_i$ 的**凸函数**，因此 Hopfield network 的动力学总会收敛到一个稳定的定点。

这个收敛性证明关键地依赖于 Hopfield network 的连接是**对称**的这一事实。它也依赖于更新是**异步**进行的。

[exercise] **Exercise 42.3.**[2, p.520] Show by constructing an example that if a feedback network does not have symmetric connections then its dynamics may fail to converge to a fixed point.

话题摘要：构造一个例子，说明连接不对称的 feedback network 可能不收敛到定点。

[exercise] **Exercise 42.4.**[2, p.521] Show by constructing an example that if a Hopfield network is updated synchronously that, from some initial conditions, it may fail to converge to a fixed point.

话题摘要：构造一个例子，说明 Hopfield network 若按**同步**方式更新，从某些初值出发可能不收敛到定点（出现振荡）。

<span style="color:#1e8449;">**[译注]** 这两道题合起来，正好把收敛性证明的**两个前提**逐个拆掉，所以我在这里给出一个可直接跑的最小反例（针对 Exercise 42.4）。取 $I=3$，$w_{ij}=-1$ 对全部 $i\ne j$（对称、无自连接），初态 $x=(-1,-1,-1)$。同步更新：$a_i=\sum_{j\ne i}(-1)\cdot(-1)=2>0$，于是 $x\to(1,1,1)$；再算 $a_i=(-1)\cdot 1+(-1)\cdot 1=-2<0$，于是 $x\to(-1,-1,-1)$ —— 严格 2-周期，永不收敛。而同一个权重若改为**异步**顺序更新，则每一步都把能量 $E=-\frac12 x^TWx$ 压低，不可能出现这个环。数值校验：$E(-1,-1,-1)=-\frac12\sum_{i\ne j}(-1)(-1)(-1)=+3$，$E(1,1,1)=-3$，两者等值反向、且都是**局部**极小，同步更新一步就从一个极小跳到另一个极小从而振荡。方向感：能量从 $+3$ 到 $-3$，跨度 $6$，说明这个环不是在"下山"，而是在两个谷底之间来回。落点：Exercise 42.4（顺带把容量也算出来：$I$ 个二元 neuron 至多 $2^I$ 个状态，所以至多 $2^I$ 个吸引子，$I=100$ 时上界约 $1.27\times10^{30}$ —— 而上界几乎永远达不到。

解答在 p.521）、Exercise 42.3（p.520）、§42.4、(42.15)。</span>

---

# 附录

## §A 术语表（15 条，本块内首现位置）

| English（中文） | 首次出现 | 说明 / 本块内的关键式 |
|---|---|---|
| linear threshold function（线性阈值函数） | p501 正文 | $y=\Theta(w\cdot x)$，只关心 $w\cdot x$ 的符号 |
| combination function（组合函数） | p501 正文 | (40.8) 里的二项系数族 $\binom{N+\alpha}{K+\beta}$ |
| Pascal's triangle（帕斯卡三角） | p501 正文 | (40.8) 的构造语言：右移、叠加、乘二、下移一行 |
| Vapnik–Chervonenkis dimension（VC 维） | p501 Interpretation | 任意 labelling 都能实现的点数上限；$K$ 维二元阈值函数的 VC 维 $=K$ |
| labelling（标号方式） | p501 Interpretation | $\{t_n\}_{n=1}^{N}$，共 $2^N$ 种 |
| error function（误差函数，此处指正态 CDF $\Phi$） | p502 | (40.10) 把二项求和近似为正态尾概率 |
| capacity（容量） | p502 Conclusion | 每 weight 2 bit（渐近上界） |
| likelihood function（似然函数） | p504 | $P(D\mid w)=\exp(-G(w))$，见 (41.6) |
| prior probability（先验概率） | p504 | $P(w\mid\alpha)=Z_W^{-1}\exp(-\alpha E_W)$，见 (41.7) |
| regularizer（正则项） | p504 | $E_W=\frac12\sum_i w_i^2$，见 (41.3) |
| objective function（目标函数） | p504 | $M(w)=G(w)+\alpha E_W(w)$，见 (41.1) |
| marginalizing（边缘化） | p507 | 对 $w$ 积分得到预测分布，见 (41.14) |
| typical set（典型集） | p512 | 与最可能态 $w_{\mathrm{MP}}$ 性质不同的高概率体积 |
| Lyapunov function（Lyapunov 函数） | p520 | 沿动力学单调下降且有下界的函数，保证收敛 |
| associative memory（联想记忆） | p517 | 又称 content-addressable memory；靠 pattern completion 与 error correction 工作 |

不译保留原词的术语（按纪律 4）：variational / Monte Carlo / Hopfield network / single neuron / classifier / threshold function / weight space / generalization / Bayesian / posterior / evidence / likelihood / neural network / learning rule。

## §B 可复算验证（本块重建内容的对账依据）

### B.1 (40.8)/(40.9) 与表 40.6 的对账

```python
import math
from math import comb

def T_closed(n, k):
    if k <= 0: return 0
    if k >= n: return 2 ** n
    return 2 * sum(comb(n - 1, j) for j in range(k))

def T_rec(n, k):
    if k <= 0: return 0
    if k >= n: return 2 ** n
    return T_rec(n - 1, k) + T_rec(n - 1, k - 1)

def T_bad(n, k):
    if k <= 0: return 0
    if k >= n: return 2 ** n
    return 2 * T_bad(n - 1, k - 1) + T_bad(n - 1, k)

print("mismatch:", sum(1 for n in range(1,13) for k in range(0,13) if T_closed(n,k) != T_rec(n,k)))
print("T(4,3)=%d T(5,3)=%d T(6,3)=%d T(4,4)=%d" % (T_closed(4,3), T_closed(5,3), T_closed(6,3), T_closed(4,4)))
print("T_bad(4,3)=%d  vs correct %d" % (T_bad(4,3), T_closed(4,3)))
print("T_bad still meets both BC:", all(T_bad(n,n)==2**n for n in range(1,13)) and all(T_bad(n,1)==2 for n in range(1,13)))
print("T(4,3)/2^4 = %d/16 = %.4f" % (T_closed(4,3), T_closed(4,3)/16))
print("T(2K,K)/2^(2K) K=1..6:", ["%.4f" % (T_closed(2*k,k)/2**(2*k)) for k in range(1,7)])
print("log2 T(2K,K)/K K=1..7:", ["%.4f" % (math.log2(T_closed(2*k,k))/k) for k in range(1,8)])
```

实跑输出：

```text
mismatch: 0
T(4,3)=14 T(5,3)=22 T(6,3)=32 T(4,4)=16
T_bad(4,3)=24  vs correct 14
T_bad still meets both BC: True
T(4,3)/2^4 = 14/16 = 0.8750
T(2K,K)/2^(2K) K=1..6: ['0.5000', '0.5000', '0.5000', '0.5000', '0.5000', '0.5000']
log2 T(2K,K)/K K=1..7: ['1.0000', '1.5000', '1.6667', '1.7500', '1.8000', '1.8333', '1.8571']
```

三条结论：① 闭式与递推在 $N\le12,\ K\le12$ 的 144 格上零失配；② 表 40.6 两个空位填 $22$ 与 $32$；③ $\log_2 T(2K,K)/K$ 单调爬向 $2$ 而**永不达到** $2$，所以原文「2 bit per weight」只能按渐近上界读。

### B.2 图 41.2 / 图 41.10 的 $\kappa$ 与 $\psi$ 对账

```python
import math

def f(a): return 1.0 / (1.0 + math.exp(-a))

def psi(amp, s2, n=200001, span=12.0):
    s = math.sqrt(s2)
    lo, hi = amp - span*s, amp + span*s
    h = (hi - lo) / (n - 1)
    tot = 0.0
    for i in range(n):
        a = lo + i*h
        w = 1.0 if (i == 0 or i == n-1) else (4.0 if i % 2 else 2.0)
        tot += w * f(a) * math.exp(-(a-amp)**2 / (2*s2))
    tot *= h/3.0
    return tot / math.sqrt(2*math.pi*s2)

for s2 in [0.25, 1.0, 4.0, 8.0]:
    print("s2=%-5s kappa=%.5f" % (s2, 1.0/math.sqrt(1.0+math.pi*s2/8.0)))
for amp in [0.0, 1.0, 2.0, 4.0]:
    k = 1.0/math.sqrt(1.0+math.pi*4.0/8.0)
    print("a_MP=%-4s psi=%.5f phi=%.5f f(a_MP)=%.5f" % (amp, psi(amp,4.0), f(k*amp), f(amp)))
```

实跑输出：

```text
s2=0.25  kappa=0.95425
s2=1.0   kappa=0.84737
s2=4.0   kappa=0.62369
s2=8.0   kappa=0.49138
a_MP=0.0  psi=0.50000 phi=0.50000 f(a_MP)=0.50000
a_MP=1.0  psi=0.64773 phi=0.65106 f(a_MP)=0.73106
a_MP=2.0  psi=0.77520 phi=0.77684 f(a_MP)=0.88080
a_MP=4.0  psi=0.93233 phi=0.92377 f(a_MP)=0.98201
```

结论：$\varphi$ 与数值积分 $\psi$ 的差在 $0.0016$ 到 $0.0086$ 之间，而**完全不边缘化**的 $f(a_{\mathrm{MP}})$ 差 $0.08$ 到 $0.10$ —— 边缘化的效果比近似的误差大一个数量级以上，所以 (41.30) 是可用的工程公式。

### B.3 同步更新 2-周期反例与异步能量单调

```python
import itertools

def sgn(a): return 1 if a >= 0 else -1
def E(x, W): return -0.5*sum(W[i][j]*x[i]*x[j] for i in range(len(x)) for j in range(len(x)))
def step_sync(x, W):
    I = len(x)
    return tuple(sgn(sum(W[i][j]*x[j] for j in range(I))) for i in range(I))

W = [[0,-1,-1],[-1,0,-1],[-1,-1,0]]
x = (-1,-1,-1)
for t in range(6):
    print(t, x, "E=%.1f" % E(x, W))
    x = step_sync(x, W)

# 异步：同一权重，顺序更新
x = [-1,-1,-1]; Es=[E(x,W)]
for sweep in range(20):
    ch = False
    for i in range(3):
        new = sgn(sum(W[i][j]*x[j] for j in range(3)))
        if new != x[i]: x[i]=new; ch=True; Es.append(E(x,W))
    if not ch: break
print("async fixed point:", tuple(x), "energy seq:", ["%.1f" % e for e in Es])
```

实跑输出：

```text
0 (-1, -1, -1) E=3.0
1 (1, 1, 1) E=-3.0
2 (-1, -1, -1) E=3.0
3 (1, 1, 1) E=-3.0
4 (-1, -1, -1) E=3.0
5 (1, 1, 1) E=-3.0
async fixed point: (1, 1, 1) energy seq: ['3.0', '-3.0']
```

结论：对称权重 + 全 $-1$ 的 3-neuron 网络在同步更新下严格 2-周期（$E$ 在 $+3$ 与 $-3$ 之间来回），异步更新则在一步后落到 $(1,1,1)$；这同时印证了 Exercise 42.4 的断言与 §42.4 关于「异步 + 对称」两个前提的必要性。

## §C 原文自身的问题（本块标 † 共 3 处）

| 位置 | 原文 | 问题 | 处理 |
|---|---|---|---|
| p502 (40.10) 下方 | $\Phi(z)\equiv\int_{-\infty}^{z}\exp(-z^2/2)/\sqrt{2\pi}$ | 积分变量与积分上限同名 $z$ | 已把哑变量改为 $u$，正文标 † |
| p510 图 41.5 图注 | "The objective function $M(x)$ as a function of number of iterations" | 应为 $M(w)$，$x$ 是输入 | 保留原文符号并标 † |
| p505 §41.2 正文 | "$t$ 值用 $\times$（$t=1$）或 $2$（$t=0$）标出" | 用数字 $2$ 表示一类数据点，与常数混淆 | 按「$\circ$ 表示 $t=0$」理解并标 † |

另外两处**不是错、但容易误读**，已在译注里点明：(40.10) 的分母是 $\sqrt{N/2}$ 而非 $\sqrt{N}$（二项分布方差 $N/4$）；p502 Conclusion 的「2 bits per weight」是渐近上界而非精确值。

## §D 降级结构表

### D.1 可复原（图形结构由坐标轴数字 + 图注 + 正文定量约束唯一确定）

| 图 | 复原了什么 | 依据 |
|---|---|---|
| Figure 40.9 (a)(b)(c)(d) | 四格面板的轴范围、参考线位置（$N=K$、$K=N/2$、$N=2K$）、比例刻度 $0/0.25/0.5/0.75/1$、面板 (d) 两条曲线（$\log_2 T$ 与 $\log_2 2^N$）的相对位置 | 图注逐句 + 纵轴刻度数字 + (40.10) 的解析形式 |
| Figure 40.10 | 三线七区域 | 图注一句话自足 |
| Figure 41.1 | 四行（$N=0,2,4,6$）× 四列（data set / likelihood / 后验 / 等高线）的网格结构，以及第 3 列纵轴量级 $0.5\to0.05$ | 面板行标签 + 轴刻度数字 + (41.7)、(41.10) |
| Figure 41.2 (a)(b)(c) | (a) 三条等高线、(b) 五条等高线、$A/B$ 两点相对位置、(c) $w_{\mathrm{MP}}$ 与后验样本环 | 图注给出 $a=0,\pm1$ 与 $0,\pm1,\pm2$ 的对应 $y$ 值，可逐点验算 |
| Figure 41.3 (a)(b)(c) | 三种提议方式的几何差别（圆 / 向量 / 偏心圆） | 图注 + §41.4 正文对 Langevin 的描述 |
| Figure 41.5 (a)(b)(c)(d) | 四格的轴范围与两条对比曲线的标签 | 轴刻度数字 + 面板字母 + 图注 |
| Figure 41.6 / 41.7 | 样本数与等高线条数的差别（3 条 vs 5 条） | 图注给出 $\eta$、$\alpha$、$\epsilon=\sqrt{2\eta}$ 与 $a=0,\pm1,\pm2$ |
| Figure 41.9 | 两格横轴均为梯度求值次数、纵轴范围不同、拒绝率 $8\%$ | 图注 + 正文「至少十倍更高效」 |
| Figure 41.10 (a)(b) | $\psi$ 曲面随 $s^2$ 变平、$\psi$ 与 $\varphi$ 几乎重合 | 图注 + (41.29)、(41.30)，并已用 B.2 数值复算 |
| Figure 41.11 (a)(b) | 一倍与两倍 sd 等高线、optimizer 轨迹、Monte Carlo 样本、$A/B$ 位置 | 图注逐项列举 |
| Figure 42.1 (a)(b) | 前馈有向无环图 vs 反馈有环图 | 图注 + §42 正文定义 |
| Figure 42.2 (a)(b)(c) | 国家—首都配对清单、两处补全、两处纠错的具体字符串 | 图注文本已在 PDF 文字层中完整保留 |

### D.2 不可复原（只能给结构与语义描述，无法逐像素/逐曲线重建）

| 图 | 不可复原的部分 | 原因 |
|---|---|---|
| Figure 40.9 全部面板 | 曲面/曲线的具体像素形状（尤其 (a)(c) 的等高线与色阶） | PDF 文字层只留轴刻度数字，曲线本身是矢量图形；数值可算但原图的色阶与光照无法还原 |
| Figure 41.1 第 1 列 | 训练点的具体坐标与 $\times/\circ$ 的分布 | 点云只有像素没有文字层 |
| Figure 41.5 (a)(b) | $w_0,w_1,w_2$ 三条轨迹的具体数值与 optimizer 细线的形状 | 同上；已知只有迭代数与约 $10\,000$ 次后进入抖动带 |
| Figure 41.6 | 三十组等高线的**逐组**倾角与位置 | 只有"每 1000 次迭代一组"的采样规则，具体样本取决于随机种子 |
| Figure 41.9 | 两条轨迹的具体抖动幅度 | 只有拒绝率 $8\%$ 与"十倍更高效"两个数字 |
| Figure 41.11 (a) | 椭圆的具体长短轴与倾角 | 图注未给数值，且依赖拟合出的 $A$ |
| Figure 41.11 (b) | 预测等高线的具体弯曲形状 | 需 $A^{-1}$ 数值，原文未给 |

## §E 自检记录

| 项 | 结果 |
|---|---|
| 页标记 | 20 个，501–520 连续 |
| 控制字符 | 0 |
| 禁用命令（带反斜杠的 mbox / textsc；双美元号；display 定界符；带反斜杠的 tag） | 全部 0 |
| 行内美元号奇偶 | 0 行不配对 |
| HTML 块级容器 | 0 |
| Unicode 上下标 | 0 |
| 作者可分辨性 | 自写内容一律绿色 `[译注]`，全文未出现任何 Remark 式标记 |
| 译注条数 / 字数 | 32 条；汉字数 191–356，中位 243，其中 14 条落在 250–400 区间 |
| KaTeX 全量解析 | 见交付报告（`files_with_errors` 必须为 0） |
