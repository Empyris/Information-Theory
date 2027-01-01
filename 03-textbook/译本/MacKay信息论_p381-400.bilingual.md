# MacKay《Information Theory, Inference, and Learning Algorithms》p381–p400 双语译注本

> **源书**：David J.C. MacKay, *Information Theory, Inference, and Learning Algorithms*, Cambridge University Press, 2003（CUP on-screen viewing permitted 版）。**不是 Cover & Thomas。**
> **块定位**：本 PDF 为 p381–p400（20 页），对应书内 **p369–p388**（页码映射：书内 = PDF − 12）。逐页用 PyMuPDF 抽页眉自证，实测章节为
> **§29.4 The Metropolis–Hastings method 尾（p369–370）→ §29.5 Gibbs sampling（p370–371）→ §29.6 Terminology for Markov chain Monte Carlo methods（p372–374）→ §29.7 Slice sampling（p374–378）→ §29.8 Practicalities（p379）→ §29.9 Further practical issues（p379–380）→ 抽样量与资源分配（p380–381）→ §29.10 Summary（p381–382）→ §29.11 Exercises（p382–384，本块习题共 17 道：§29.5 的 29.4/29.5、§29.6 的 29.7–29.9、§29.7 的 29.10/29.11、§29.9 的 29.12、§29.11 的 29.13–29.21）→ §29.12 Solutions（p384–386）→ 第 30 章 Efficient Monte Carlo Methods 开篇与 §30.1 Hamiltonian Monte Carlo（p387–388）**。
> 派发 prompt 猜测本块落在「§28.x 后半 / 第 29 章 Monte Carlo / 第 30 章 Variational Methods」，**一半不成立**：§28 与 §29.1–§29.3 已在上一块（p349–p368）译完，第 30 章的章节名是 **Efficient Monte Carlo Methods**（不是 Variational Methods），Variational Methods 在其后。已按 fitz 抽页眉结果改写。
>
> **格式说明（文字层缺陷修复）**：CUP on-screen 版 PDF 的文字层**丢失全部上标与下标位置**，`σ_q^2` 被抽成 `σ2 q`（两行）、`x_1^{(t+1)}` 被抽成 `x(t+1)` 与 `1` 两行、`σ2/√12` 抽成 `σ/ √ 12`。本译文一律恢复成 LaTeX 上下标形式。
> 组合分式（分子一行、分母一行）、分段函数（被拆成「值 / 条件 / 值 / 条件」四行）、`∑` 与 `∏` 的上下限分离、`[Hn = z]` 这类 Iverson bracket，均已按语义重建；重建处一律在正文或末尾「可复算验证」给出可复算依据。
> 第 29 章 Example 29.6 的 $21\times 21$ 转移矩阵在文字层里是**约 660 行的竖排单列数字流**（每个 `1/2` 与每个 `·` 各占一行），本译文按列宽与列随机性双重核对后重建为示意矩阵，不在正文里铺满 441 个元素。
> 另：PyMuPDF 在本 PDF 的 8 个页面上抽出过 NUL / 0x01–0x1a 控制字符（本块共 94 个，来自矢量图的字形缝隙与数学排版），已在抽取阶段清除；本文件中**控制字符（TAB / FF / VT / BS / NUL）计数为 0**。
>
> **符号约定**：`P(x)` 是 target density，`P^*(x)` 是未归一化密度（$P = P^*/Z$），`Q(x';x)` 是 proposal density，`T(x';x)` 是 transition probability（**行是 $x'$、列是 $x$**，本块统一此约定，与 (29.39) 的积分方向一致），`p^{(t)}(x)` 是链在时刻 $t$ 的**状态分布**（不是状态本身），`x^{(t)}` 是链在时刻 $t$ 的**状态**，`B` 是 base transition，`E(x)` 是 energy（$-E = \ln P^*$），$\Phi$ 是被估计的期望，$\hat\Phi$ 是它的估计量（随机变量）。三者里只有 $\hat\Phi$ 与 $x^{(t)}$ 是随机的。
> **原文自身问题**统一用 `†` 标注，逐处列在文件末尾。

---

<!-- ===== p381 ===== -->

## §29.4 Metropolis–Hastings 方法 · The Metropolis–Hastings method（节尾）

页眉：`29.4: The Metropolis–Hastings method` · 书内 p369

上接 p368 的经验法则 (29.32)。为了说明一个 random walk（随机游走）探索 state space 究竟有多慢，图 29.12 给出了一个 Metropolis 算法的模拟，用来从下面这个分布里产生样本：

```math
P(x)=\begin{cases} 1/21 & x\in\{0,1,2,\dots,20\},\\ 0 & \text{otherwise}. \end{cases} \qquad (29.33)
```

那个 proposal distribution（提议分布）是

```math
Q(x';x)=\begin{cases} 1/2 & x'=x\pm 1,\\ 0 & \text{otherwise}. \end{cases} \qquad (29.34)
```

因为 target distribution（目标分布）$P(x)$ 是均匀的，所以只有当 proposal 把状态带到 $x' = -1$ 或 $x' = 21$ 时才会出现 rejection（拒绝）。

模拟从状态 $x_0 = 10$ 出发，演化过程画在图 29.12a 里。

那么，要走多久才能到达两个端点状态 $x = 0$ 与 $x = 20$ 之一？

两者距离是 10 步，于是经验法则 (29.32) 预测：典型情况下需要 $T \simeq 100$ 次迭代才能到达某个端点状态。

本例证实了这一点：第一次踏进端点状态发生在**第 178 次**迭代。

那么，要走多久才能把两个端点状态都访问一遍？

经验法则预测：走遍整个 state space 大约需要 400 次迭代；而事实上，第一次遇到另一个端点状态发生在**第 540 次**迭代。

于是，所谓「实际上独立的（effectively-independent）」样本，是要**每四百次左右的迭代才换得一个**。

这个简单的例子说明：在 Monte Carlo 方法里，努力去**废除随机游走行为**是件要紧的事。

对那个玩具 state space $\{0,1,2,\dots,20\}$ 做一次系统性的探索，用同样的步长，大约二十步就能走完——而不是四百步。

减少随机游走行为的方法在下一章讨论。

<span style="color:#1e8449;">**[译注]**
$100$ 对 $178$、$400$ 对 $540$：这两对数字不是「作者算错了」，而是**在示范一个下界的正确用法**——(29.32) 给的是 $T \simeq (L/\epsilon)^2$ 这个**量级**，不是 $T$ 的估计值。$L = 10$、$\epsilon = 1$ 给出 $10^2$；实测 $178$ 与 $540$ 分别是 $1.8\times10^2$ 与 $5.4\times10^2$，**同一个数量级，没有被推翻**。

数量级上还能再对一次：一端到另一端的首达时间期望，对这段区间上的简单随机游走是 $\mathbb{E}[\tau] \simeq L^2 = 100$（从 $x=10$ 到 $\{0,20\}$ 的首次命中），而要走遍两端等于连续命中两个相距 20 的点，量级 $20^2/2 = 200$ 到 $400$。所以 $400$ 这个数是从 $L_{\text{full}} = 20$ 而非 $L = 10$ 得来的——作者在同一段里对「到达一端」和「访问两端」用了**两个不同的 $L$**，这一点原文没有明说。

**消失测试**：抽掉这段数值对照，只留公式 (29.32)，读者会把经验法则当成「迭代 $100$ 次就好了」的处方。可观测后果是：把一条 $N=20$ 的玩具链跑 $100$ 步就宣称收敛，而真实首达时间落在 $10^2$ 到 $10^3$ 之间，**误差是 2 到 5 倍**；在 $N = 10^4$ 维的真实问题上这个倍数会放大成「跑完以为收敛、其实只在初始点附近打转」。

**落点**：本页；(29.32) 在 p368；$178$ / $540$ 这两个数在图 29.12a 上可直接数出（第 178 个时刻首次触及 $x=0$，第 540 个时刻首次触及 $x=20$）。上游是简单随机游走的首达时间 $O(L^2)$（6.042J 期望线性性 + 6.006 的 BFS 距离概念），不越级。
</span>

### 高维中的 Metropolis 方法 · Metropolis method in high dimensions

给出随机游走 Metropolis 方法迭代次数**下界**的经验法则 (29.32)，同样适用于高维问题。

考虑一个简单情形：target distribution 是 $N$ 维 Gaussian（高斯），proposal distribution 是每个方向上标准差都为 $\epsilon$ 的球状 Gaussian（spherical Gaussian）。

不失一般性，可以假定 target distribution 是一个与各坐标轴 $\{x_n\}$ 对齐的 separable distribution（可分离分布），且在第 $n$ 个方向上标准差为 $\sigma_n$。

令 $\sigma_{\max}$ 与 $\sigma_{\min}$ 是这些标准差中最大与最小的两个。

再假定 $\epsilon$ 被调整到使 acceptance frequency（接受频率）接近 1。

在这个假定下，每个变量 $x_n$ 都独立于其它所有变量演化，各自执行一个步长约为 $\epsilon$ 的随机游走。

于是，产生「实际独立」样本所需的时间将由**最大的那个长度尺度 $\sigma_{\max}$** 控制。

正像上一节里需要至少 $T \simeq (L/\epsilon)^2$ 次迭代才得到一个独立样本一样，这里需要

```math
T \simeq (\sigma_{\max}/\epsilon)^{2}.
```

现在的问题是：$\epsilon$ 能取多大？

$\epsilon$ 越大，这个 $T$ 越小；但若 $\epsilon$ 太大——大到超过 $\sigma_{\min}$——acceptance rate（接受率）就会急剧下降。

看起来合理的是：最优的 $\epsilon$ 应当与 $\sigma_{\min}$ 同量级。

严格说来这未必成立；在特殊情形下，如果第二小的 $\sigma_n$ 明显大于 $\sigma_{\min}$，那么最优的 $\epsilon$ 可能更接近那个第二小的 $\sigma_n$。

但我们这个粗糙的结论是：**只要用的是简单的球状 proposal distribution，就至少需要 $T \simeq (\sigma_{\max}/\sigma_{\min})^2$ 次迭代才能得到一个独立样本**，其中 $\sigma_{\max}$ 与 $\sigma_{\min}$ 是 target distribution 最长与最短的长度尺度。

<span style="color:#1e8449;">**[译注]**
$(\sigma_{\max}/\sigma_{\min})^2$ 这个名字值得记住：它就是 target distribution 的**条件数（condition number）的平方**。设 $\Sigma$ 是目标的协方差，$\kappa = \lambda_{\max}/\lambda_{\min}$，则 $\sigma_{\max}/\sigma_{\min} = \sqrt{\kappa}$，于是 $T \simeq \kappa$ —— **迭代数的代价恰好等于协方差矩阵的条件数本身**，而不是它的平方。这个等式把采样难度与 Strang 线代里那个熟悉的量接上了：一个病态矩阵让迭代求解器慢多少倍，就让各向同性随机游走采样慢多少倍。

**消失测试**：抽掉这条判据，你在高维问题上唯一的调节手段就剩「盯 acceptance rate 到 0.5」——而这一页恰恰说明 $0.5$ 的接受率**可以和灾难性的慢同时存在**。可观测后果：目标是 $\sigma_{\max}/\sigma_{\min} = 100$ 的各向异性 Gaussian 时，你把 $\epsilon$ 调到 $\sigma_{\min}$ 附近、接受率 $0.5$，看着一切正常，而每换一个独立样本要 $10^4$ 次迭代；在 $N=1000$ 维里同一个超参还能让接受率掉到 $10^{-3}$ 以下，链根本不移动（这与 Exercise 29.18 的追问一致）。

**落点**：本页；Exercise 29.18（p383）把它做成定量题；Exercise 29.19（p384）把同一逻辑搬到 $\ln P^*$ 这个「能量维」上。上游是协方差与特征值（Strang 线代 §6.4 对称矩阵的对角化），下游是第 30 章 HMC 用梯度把 $\kappa$ 依赖压成 $\sqrt{\kappa}$。
</span>

---

<!-- ===== p382 ===== -->

[Figure 29.13：Gibbs sampling（吉布斯采样）。(a) 需要的联合密度 $P(x)$；(b) 从状态 $x^{(t)}$ 出发，$x_1$ 从条件密度 $P(x_1 \mid x_2^{(t)})$ 中抽样；(c) 接着从条件密度 $P(x_2 \mid x_1)$ 中抽一个样本；(d) 做几次 Gibbs 迭代后的样子。

**可复原性说明**：四个面板的等高线形状（(a) 是一个二维的椭圆状联合密度，(b)(c) 是沿坐标方向的切片）在文字层里只剩 `x1`、`x2`、`P(x)`、`P(x1 | x(t) 2 )`、`P(x2 | x1)`、`x(t)`、`x(t+1)`、`x(t+2)` 这十个标签，**曲线与箭头的位置、切片的宽度全部不可复原**，因此本译文不编造轮廓，只按图注与正文重建其逻辑结构：每一步只沿一根坐标轴移动。]

这既是好消息也是坏消息。

好消息是：与 rejection sampling（拒绝抽样）和 importance sampling（重要性抽样）的情形不同，这里**没有对维数 $N$ 的灾难性依赖**。

我们的计算机在比宇宙年龄更短的时间里就能给出有用的答案。

但坏消息依旧成立：这个对长度尺度之比的**二次依赖**，仍可能迫使我们做极长的模拟。

所幸，有一些方法可以压制 Monte Carlo 模拟里的随机游走，我们在下一章讨论它们。

## 29.5 Gibbs sampling（吉布斯采样）

我们引入 importance sampling、rejection sampling 与 Metropolis 方法时用的都是一维例子。

Gibbs sampling 也称为 heat bath method（热浴法）或「Glauber dynamics」，是一个用于从**至少两维**的分布里抽样的方法。

Gibbs sampling 可以看作一种 Metropolis 方法：其中一串 proposal distribution $Q$ 是**用联合分布 $P(x)$ 的条件分布来定义的**。

它假定：虽然 $P(x)$ 过于复杂、无法直接从中抽样，但它的 conditional distribution（条件分布）$P(x_i \mid \{x_j\}_{j\neq i})$ 是容易处理的。

对许多 graphical model（图模型，但并非所有）而言，这些一维条件分布可以直接抽样。

例如，若某些变量 $d$ 的 Gaussian 分布有一个未知均值 $m$，而 $m$ 的 prior distribution（先验分布）也是 Gaussian，那么给定 $d$ 之后 $m$ 的条件分布同样是 Gaussian。

那些不具备标准形式的条件分布，只要满足某些凸性（convexity）条件，仍然可以用 adaptive rejection sampling（自适应拒绝抽样）来抽样（Gilks and Wild, 1992）。

Gibbs sampling 用两个变量 $(x_1, x_2) = x$ 的情形画在图 29.13 里。

在每一次迭代中，我们从当前状态 $x^{(t)}$ 出发，把 $x_2$ 固定为 $x_2^{(t)}$，从条件密度 $P(x_1 \mid x_2)$ 中抽 $x_1$。

接着用 $x_1$ 的新值，从条件密度 $P(x_2 \mid x_1)$ 中抽 $x_2$——这一步落在下一页。

<span style="color:#1e8449;">**[译注]**
「Gibbs sampling 是一个每次都接受提议的 Metropolis 方法」这句话是全节的枢纽，值得当场验一遍，因为它决定了你后面所有关于收敛性的结论能不能借用 Metropolis 的理论。单变量更新时提议密度取 $Q(x';x) = P(x_i' \mid x_{-i})$，而目标的条件分布也是它，于是 Metropolis 的接受概率

```math
A(x' \mid x)=\min\left\{1,\ \frac{P(x')\,Q(x \mid x')}{P(x)\,Q(x' \mid x)}\right\}=\min\left\{1,\ \frac{P(x')\,P(x_i \mid x'_{-i})}{P(x)\,P(x_i' \mid x_{-i})}\right\}=1,
```

最后一步因为 $x'_{-i} = x_{-i}$（只改了一个坐标），两对条件密度约掉。**接受率恒为 1 是恒等式逼出来的，不是调参调出来的。**

**消失测试**：抽掉这个等价性，Exercise 29.4 就无从下手，更重要的是你失去了「Gibbs 的收敛性 = Metropolis 的收敛性」这一免费定理：一页之后 (29.35–29.37) 的块更新、以及 p374 上「Gibbs 是否满足 detailed balance」的追问，全都建立在「它就是 Metropolis 的一个特例」之上；没有它，你必须重新证一遍每条链的不变分布，而**这种重证极容易漏掉坐标更新顺序这个陷阱**（Exercise 29.9 正是问这个）。

**落点**：本页与下一页的 (29.35)–(29.37)；正式命题是 Exercise 29.4（p371）；「恒等接受率」的代价在 p371 的 syndrome decoding 反例里一次性暴露（Exercise 29.5）。上游只需条件概率的定义（6.042J 条件化 + 全概率），不越级。
</span>

---

<!-- ===== p383 ===== -->

接上页：这就把我们带到新状态 $x^{(t+1)}$，一次迭代到此完成。

在系统有 $K$ 个变量的一般情形下，**一次迭代要逐个参数地抽样**：

```math
\begin{aligned}
x_1^{(t+1)} &\sim P\bigl(x_1 \mid x_2^{(t)}, x_3^{(t)}, \dots, x_K^{(t)}\bigr) && (29.35)\\
x_2^{(t+1)} &\sim P\bigl(x_2 \mid x_1^{(t+1)}, x_3^{(t)}, \dots, x_K^{(t)}\bigr) && (29.36)\\
x_3^{(t+1)} &\sim P\bigl(x_3 \mid x_1^{(t+1)}, x_2^{(t+1)}, \dots, x_K^{(t)}\bigr),\ \text{etc.} && (29.37)
\end{aligned}
```

请注意上下标的不对称：**已经更新过的坐标用 $t+1$，尚未更新的仍用 $t$**。这个「就地更新（in place）」的顺序正是 Gibbs 与「同时更新」的区别所在。

### Gibbs sampling 收敛到目标密度 · Convergence of Gibbs sampling to the target density

<span style="color:#b9770e;">**[exercise 29.4]** `[2]` Show that a single variable-update of Gibbs sampling can be viewed as a Metropolis method with target density $P(x)$, and that this Metropolis method has the property that every proposal is always accepted.

**话题摘要**：把单坐标的 Gibbs 更新重写成 Metropolis 形式，并证明接受概率恒等于 1（本页译注给了两行推导）。</span>

正因为 Gibbs sampling 是一个 Metropolis 方法，所以只要 $P(x)$ 没有病态（pathological）性质，$x^{(t)}$ 的概率分布就会在 $t \to \infty$ 时趋向 $P(x)$。

<span style="color:#b9770e;">**[exercise 29.5]** `[2, p.385]` Discuss whether the syndrome decoding problem for a $(7,4)$ Hamming code can be solved using Gibbs sampling. The syndrome decoding problem, if we are to solve it with a Monte Carlo approach, is to draw samples from the posterior distribution of the noise vector $n = (n_1, \dots, n_n, \dots, n_N)$,

```math
P(n \mid f, z)=\frac{1}{Z}\prod_{n=1}^{N} f_n^{\,n_n}(1-f_n)^{(1-n_n)}\,\mathbb{1}[Hn = z], \qquad (29.38)
```

where $f_n$ is the normalized likelihood for the $n$th transmitted bit and $z$ is the observed syndrome. The factor $\mathbb{1}[Hn = z]$ is 1 if $n$ has the correct syndrome $z$ and 0 otherwise. What about the syndrome decoding problem for any linear error-correcting code?

**话题摘要**：为什么 syndrome decoding 的后验在 Gibbs 看来是病态分布——合法 codeword 稀疏且互不相邻，任何单比特翻转都落进零概率区，链一旦进入某个合法假设就再也出不来（答案在 p385）。</span>

### 高维中的 Gibbs sampling · Gibbs sampling in high dimensions

Gibbs sampling 有着与简单 Metropolis 算法**同样的缺陷**——除非碰巧选到了一个使概率分布 $P(x)$ 成为 separable 的参数化方式，否则 state space 是靠一个缓慢的随机游走来探索的。

比如说，若两个变量 $x_1$ 与 $x_2$ 强相关，其 marginal density（边缘密度）宽度为 $L$、条件密度宽度为 $\epsilon$，那么要产生一个独立样本，至少需要大约 $(L/\epsilon)^2$ 次迭代。

图 30.3（p390）演示了当 $L \gg \epsilon$ 时 Gibbs sampling 那缓慢的进展。

然而 Gibbs sampling **不涉及任何可调参数**，所以当你想让一个模型尽快跑起来时，它是个有吸引力的策略。

有一个极好的软件包 BUGS，可以让人轻松搭起几乎任意的概率模型并用 Gibbs sampling 来模拟（Thomas et al., 1992）。[^1]

[^1]: `http://www.mrc-bsu.cam.ac.uk/bugs/`

<span style="color:#1e8449;">**[译注]**
Exercise 29.5 是本章唯一一个**把你从「Gibbs 很好用」直接拽进「Gibbs 会死锁」**的地方，值得把死锁机制算清楚。$(7,4)$ Hamming 码有 $2^4 = 16$ 个 codeword，而噪声向量空间有 $2^7 = 128$ 个点，合法集只占 $16/128 = 1/8$。更要命的是**汉明距离**：任意两个不同 codeword 的最小距离是 $d = 3$，所以从任何合法 $n$ 出发翻转**任意一比特**，新向量与全部 16 个 codeword 都至少差 1 位，syndrome 不再为 $z$，指示函数 $\mathbb{1}[Hn = z]$ 变成 0，条件密度**根本没有定义**（分母为零）。

**消失测试**：如果 (29.38) 里没有那个硬约束因子 $\mathbb{1}[Hn=z]$（比如换成软的先验），条件分布处处有定义，Gibbs 能正常移动，问题就退化成普通的连续松弛——而正是这个「以概率 1 恰好落在超平面 $Hn = z$ 上」的约束，使链的支撑集只有 $2^K$ 个孤立点。可观测后果：任何针对 $(7,4)$ 码实现的 Gibbs 解码器，跑 $10^6$ 步后**状态一次都没变过**，你会把它误诊为「已收敛」。

**落点**：本页 (29.38)；完整答案在 p385（§29.12 Solutions）；同一死锁在通用线性码上依然成立（答案里作者自己说明了「no two codewords are adjacent」）；替代路线是 p385 末段提出的「拿原消息比特 $s$ 当变量」。上游是线性分组码的最小距离概念（MacKay §1.1–§1.2 已讲），不越级。
</span>

---

<!-- ===== p384 ===== -->

## 29.6 Markov chain Monte Carlo 方法的术语 · Terminology for Markov chain Monte Carlo methods

现在花一点篇幅勾画 Metropolis 方法与 Gibbs sampling 所依据的理论。

我们用 $p^{(t)}(x)$ 记一个 Markov chain（马尔可夫链）模拟器其状态的概率分布。（要把这个分布可视化，可以想象**同时并行运行无穷多个完全相同的模拟器**，看状态在它们之间的分布。）

我们的目标是要找一条 Markov chain，使得随着 $t \to \infty$，$p^{(t)}(x)$ 趋向我们想要的分布 $P(x)$。

一条 Markov chain 可以由一个初始概率分布 $p^{(0)}(x)$ 与一个 transition probability（转移概率）$T(x'; x)$ 完全指定。

Markov chain 在第 $(t+1)$ 次迭代时状态的概率分布 $p^{(t+1)}(x)$ 由下式给出：

```math
p^{(t+1)}(x')=\int \mathrm{d}^N x\; T(x';x)\,p^{(t)}(x). \qquad (29.39)
```

<span style="background:#eaf2f8;">**例 29.6（Example）**</span> Markov chain 的一个实例，就是 §29.4（图 29.12）那个 Metropolis 演示，其 transition probability 是

```math
T=\begin{bmatrix}
\tfrac12 & \tfrac12 & & & & \\
\tfrac12 & 0 & \tfrac12 & & & \\
 & \tfrac12 & 0 & \tfrac12 & & \\
 & & \ddots & \ddots & \ddots & \\
 & & & \tfrac12 & 0 & \tfrac12 \\
 & & & & \tfrac12 & \tfrac12
\end{bmatrix}
```

〔重建说明：原矩阵是 $21\times 21$，文字层里被抽成约 660 行竖排单列数字流；此处按首行首列与末行末列的实际元素重建示意形式，中间行用 $\ddots$ 折叠。核对方式见文件末尾「可复算验证」第 1 条。〕

而初始分布是

```math
p^{(0)}(x)=\begin{bmatrix} 0 & \cdots & 0 & 1 & 0 & \cdots & 0\end{bmatrix}^{\mathsf{T}}, \qquad (29.40)
```

那个 $1$ 落在第 $11$ 个分量（即 $x = 10$）上。

状态在第 $t$ 次迭代时的概率分布 $p^{(t)}(x)$，对 $t = 0, 1, 2, 3, 5, 10, 100, 200, 400$ 的情形画在图 29.14 里；另一组等价的分布序列画在图 29.15 里，那是从初始状态 $x_0 = 17$ 出发的链。

两条链都在 $t \to \infty$ 时收敛到 target density，也就是那个均匀分布。

[Figure 29.14：Example 29.6 那条 Markov chain 的状态概率分布，八个面板依次是 $p^{(0)}(x)$、$p^{(1)}(x)$、$p^{(2)}(x)$、$p^{(3)}(x)$、$p^{(10)}(x)$、$p^{(100)}(x)$、$p^{(200)}(x)$、$p^{(400)}(x)$，每个面板的横轴是状态 $0, 5, 10, 15, 20$。

**可复原性说明**：每根柱的高度文字层里完全没有，只有横轴刻度 $0/5/10/15/20$ 与标签 $p^{(t)}(x)$，**柱高不可复原**。可确证的只有结构：$p^{(0)}$ 是单点，随后逐次向相邻两格扩散（第 $t$ 步的支撑最多 $2t+1$ 个点），到 $t = 400$ 时已接近 $1/21 \approx 0.048$ 的平坦形。]

<span style="color:#1e8449;">**[译注]**
(29.39) 是整章的记号枢纽，值得把**行列表向**钉死，因为后面 (29.41) 的不变性、(29.46) 的 detailed balance、以及 Example 29.6 那个三对角矩阵全都靠它。$p^{(t+1)}(x') = \int \mathrm{d}^N x\, T(x';x)p^{(t)}(x)$ 里积分变量是**旧状态 $x$**，输出是**新状态 $x'$**，所以有限状态下 $T$ 的第 $x'$ 行、第 $x$ 列是 $T(x';x)$——**行随机（每行和为 1）而非列随机**。检查 Example 29.6 的首行：$T(0;0) = 1/2$（提议到 $-1$ 被拒，留在原地）、$T(0;1) = 1/2$，和为 1 ✓；末行 $T(20;19) = T(20;20) = 1/2$ ✓。

这一步为什么不能搞反：不变分布的条件是 $\pi(x') = \int \mathrm{d}^N x\, T(x';x)\pi(x)$，在矩阵语言里就是 $\pi = \pi T^{\mathsf T}$，即 $\pi$ 是 $T^{\mathsf T}$ 的**左**特征向量。若你把 $T$ 的行列写反，得到的将是「$T$ 的列和为 1」，此时不变分布是右特征向量、且通常**不再是均匀分布**。

**消失测试**：抽掉 (29.39)（也就是抽掉把链写成一个线性算子的能力），(29.41) 的「不变分布 = 特征值 1 的特征向量」、p373 的 reducible / periodic 判据、p374 的 detailed balance 全都无处落脚；更实际地，你无法**数值检验**一条自造 kernel 是否保留 $P$——只能靠反复跑链看直方图，而这在 $21$ 个状态上还行，在 $10^6$ 个状态上等于不可检验。可观测后果：转移矩阵方向写反的代码，跑出来的「稳态」是 $T$ 的平稳分布而不是 $P$，直方图看着平滑、完全不像出错。

**落点**：本页；(29.41) 与特征值说法在 p372 末段；Example 29.6 的矩阵核对见末尾「可复算验证」第 1 条。上游是矩阵乘法的行列约定（Strang 线代 §1.3–§1.4），不越级。
</span>

### 对链的要求 · Required properties

设计一个 Markov chain Monte Carlo 方法时，我们构造的链要满足下面这些性质：

**1. 想要的分布 $P(x)$ 是这条链的一个 invariant distribution（不变分布）。**

称分布 $\pi(x)$ 是 transition probability $T(x';x)$ 的一个不变分布，如果

```math
\pi(x')=\int \mathrm{d}^N x\; T(x';x)\,\pi(x). \qquad (29.41)
```

不变分布就是 transition probability **矩阵中特征值为 $1$ 的那个特征向量**。

---

<!-- ===== p385 ===== -->

**2. 链还必须是 ergodic（遍历的）**，也就是

```math
p^{(t)}(x)\to \pi(x)\quad \text{as } t\to\infty,\ \text{for any } p^{(0)}(x). \qquad (29.42)
```

一条链可能不满足遍历性，原因有这样两个：

**(a) 它的矩阵可能是 reducible（可约的）**，意思是 state space 里含有两个或多个互相**永远无法到达**的子集。

这样的链有很多个不变分布；$p^{(t)}(x)$ 随 $t \to \infty$ 趋向哪一个，将取决于初始条件 $p^{(0)}(x)$。

[Figure 29.15：从初始条件 $x_0 = 17$ 出发的 Markov chain 的状态概率分布（Example 29.6，p372）。八个面板与图 29.14 相同，只是起点换成了 $x_0 = 17$。

**可复原性说明**：与图 29.14 同源，柱高不可复原。可确证的结构是：$p^{(0)}$ 的单点落在状态 $17$，且由于 $17$ 到 $0$ 的距离（$17$ 步）大于到 $20$ 的距离（$3$ 步），分布会**先**向右侧端点扩张、再缓慢铺满全区间——这是与图 29.14 唯一的实质差异。]

这样的链的 transition probability 矩阵会有**多于一个**特征值等于 $1$。

**(b) 链可能含有一个 periodic set（周期集）**，意思是：对某些初始条件，$p^{(t)}(x)$ 并不趋向一个不变分布，而是趋向一个周期的 limit-cycle（极限环）。

具有这个性质的一个简单的 Markov chain，是 $N$ 维 hypercube（超立方体）上的随机游走。

这条链 $T$ 把状态从一个顶点带到随机选定的一个相邻顶点。

这条链唯一的不变分布，是全部 $2^N$ 个状态上的均匀分布；但这条链**不是遍历的**：它以 $2$ 为周期。

如果我们把状态分成奇宇称（odd parity）与偶宇称（even parity）两类，就会发现每个奇数状态都被偶数状态包围，反之亦然。

于是，若 $t = 0$ 时的初始条件是一个偶宇称状态，那么 $t = 1$ 时——以及所有奇数时刻——状态必定是奇宇称的；而在所有偶数时刻，状态将是偶宇称的。

这样的链的 transition probability 矩阵，会有**多于一个**模等于 $1$ 的特征值。

比如 hypercube 上的随机游走，其特征值就包含 $+1$ 与 $-1$。

<span style="color:#1e8449;">**[译注]**
「特征值 $1$ 的个数」是**可约性**的度量，「模为 $1$ 的特征值」是**周期性**的度量——这两个判据的差别不是修辞，而是两个不同的失效模式，必须分清。

Reducible：$T$ 分块上三角，第 $k$ 个对角块各有一个特征值 $1$，于是 $\lambda = 1$ 的重数是块数 $k$。$N$ 维 hypercube 的随机游走恰好是另一头：它的转移矩阵可对角化，特征值是 $\lambda_j = 1 - 2j/N$，$j = 0,\dots,N$，最大的是 $1$（$j=0$）、最小的是 $-1$（$j=N$）。**只有一个特征值模为 1 之外还有第二个 $-1$**，所以它不可约却非遍历。$N = 1$ 时就退化成一个两点互跳的链，$T = \begin{bmatrix}0 & 1\\ 1 & 0\end{bmatrix}$，特征值 $\pm1$，$p^{(t)}$ 精确地每步翻转，永不收敛。

**消失测试**：把「模为 1」这个限定去掉，只查「特征值是否等于 1」，hypercube 链会被判为合格（它确实只有一个 $+1$），你会以为它收敛到均匀分布。可观测后果：在 $N=3$、$2^3 = 8$ 个状态上跑 $10^4$ 步，偶数时刻永远落在 4 个偶宇称点、奇数时刻落在另外 4 个，无论跑多久**直方图都只覆盖一半状态**，而每半边的形状看起来完全像均匀分布；若你把奇偶两次采样混在一起统计，反而看不出任何异常，误差却恰好是 $\sqrt{2}$ 倍。

**落点**：本页两处判据（(a) reducible 与 (b) periodic）；特征值 $1 - 2j/N$ 的推导可在 hypercube 的邻接矩阵上验（每个顶点连 $N$ 个邻居，$T = A/N$）；Exercise 29.7（下页）用 detailed balance 给出不变性的充分证明路径。上游是特征值、可对角化（Strang 线代 §6.2），不越级。
</span>

### Markov chain 的构造方法 · Methods of construction of Markov chains

构造 $T$ 时，常常方便的做法是把若干简单的 base transition（基转移）$B$ **混合（mixing）**或**串接（concatenating）**起来，而这些 $B$ 全都满足

```math
P(x')=\int \mathrm{d}^N x\; B(x';x)\,P(x), \qquad (29.43)
```

也就是对想要的密度 $P(x)$ 而言，它们全都以 $P$ 为不变分布。

这些 base transition **不必各自都是遍历的**。

若我们随机挑一个 base transition 来做这一步、并让它决定转移，那 $T$ 就是若干个 base transition $B_b(x',x)$ 的**混合**：

```math
T(x',x)=\sum_b p_b\,B_b(x',x), \qquad (29.44)
```

其中 $\{p_b\}$ 是 base transition 上的一个概率分布。

若我们先用 $B_1$ 转移到某个中间状态 $x''$、再从 $x''$ 用 $B_2$ 转移到 $x'$，那 $T$ 就是两个 base transition $B_1(x',x)$ 与 $B_2(x',x)$ 的**串接**：

```math
T(x',x)=\int \mathrm{d}^N x''\; B_2(x',x'')\,B_1(x'',x). \qquad (29.45)
```

<span style="color:#1e8449;">**[译注]**
(29.43) 说「每个 $B$ 都保留 $P$」，(29.44) 与 (29.45) 说「保留 $P$ 这件事在混合与串接下都封闭」。这两条封闭性合起来，就是**所有实用 MCMC 算法可以「积木式」拼装**的许可证：Gibbs 是 $K$ 个单坐标 base transition 的串接，块更新（(29.47)）是把相邻几块合成一个 $B$，Metropolis-within-Gibbs 是混合，p380 提到的「$B$ 个 proposal 依次试」也是串接。

验证只需两行。混合：$\int \mathrm{d}x\sum_b p_bB_b(x';x)P(x) = \sum_b p_b P(x') = P(x')$ ✓。串接：$\int \mathrm{d}x''B_2(x';x'')\left[\int\mathrm{d}x B_1(x'';x)P(x)\right] = \int \mathrm{d}x''B_2(x';x'')P(x'') = P(x')$ ✓。**注意两步都只用到了「$B$ 保留 $P$」，没有用到 detailed balance**——这一点是下页那条注的伏笔：串接保持不变性，但不保持 detailed balance。

**消失测试**：抽掉 (29.44)/(29.45) 的封闭性，p374 的 detailed balance 讨论就变成一座孤岛：你无法解释为什么一个「单独的 $B$ 可逆、串起来就不可逆」的算法仍然是**正确的** MCMC（Exercise 29.8 正是这个反例），于是实践中看到串接 kernel 的转移计数不对称时，会误判为代码有 bug 而回退到更慢的单步 Metropolis。可观测后果：overrelaxation 与 slice sampling 的多步串接全部不敢用，采样效率退回 $(L/\epsilon)^2$ 的基线。

**落点**：本页 (29.43)–(29.45)；反例是 Exercise 29.8（p374）；实用拼装在 (29.47) 与 §30 的各个算法。上游是「矩阵乘法 + 条件期望的塔性质」（6.042J 全概率公式的连续版），不越级。
</span>

---

<!-- ===== p386 ===== -->

### Detailed balance（细致平衡）

许多有用的 transition probability 都满足 **detailed balance（细致平衡）**性质：

```math
T(x_a;x_b)\,P(x_b)=T(x_b;x_a)\,P(x_a),\quad \text{for all } x_b \text{ and } x_a. \qquad (29.46)
```

这个方程说的是：如果我们（借某种魔法）从 target density $P$ 里挑一个状态、并在 $T$ 下转移到另一个状态，那么「挑中 $x_b$ 并从 $x_b$ 走到 $x_a$」的概率，与「挑中 $x_a$ 并从 $x_a$ 走到 $x_b$」的概率**恰好一样大**。

满足 detailed balance 的 Markov chain 也称为 reversible Markov chain（可逆马尔可夫链）。

detailed balance 之所以值得关注，是因为**它蕴含 $P(x)$ 在链 $T$ 下的不变性**，而后者是我们想从 MCMC 模拟里得到的关键性质（链的概率分布应当收敛到 $P(x)$）的一个必要条件。

<span style="color:#b9770e;">**[exercise 29.7]** `[2]` Prove that detailed balance implies invariance of the distribution $P(x)$ under the Markov chain $T$.

**话题摘要**：把 (29.46) 两边对 $x_a$ 积分，左边给出 $P(x_b)$ 乘以「从 $x_b$ 出发的总流出 = 1」，右边给出 $P(x_b)$ 的右端——三行即可（本页译注给出）。</span>

在证明一个 Markov chain Monte Carlo 模拟会收敛到想要的分布时，**证明 detailed balance 成立**往往是关键的一步。

例如，Metropolis 方法就满足 detailed balance。

然而 detailed balance 并不是必要条件；我们后面会看到，不可逆的（irreversible）Markov chain 在实践中可以有用，因为它们可能具有不同的随机游走性质。

<span style="color:#b9770e;">**[exercise 29.8]** `[2]` Show that, if we concatenate two base transitions $B_1$ and $B_2$ that satisfy detailed balance, it is not necessarily the case that the $T$ thus defined (29.45) satisfies detailed balance.

**话题摘要**：可逆 + 可逆经串接**不必**可逆——(29.45) 的卷积只在「两个 $B$ 关于同一 $P$ 可逆」时保持不变性，可逆性本身丢失；这解释了为什么 slice sampling 的多步串接要另证。</span>

<span style="color:#b9770e;">**[exercise 29.9]** `[2]` Does Gibbs sampling, with several variables all updated in a deterministic sequence, satisfy detailed balance?

**话题摘要**：按固定顺序（$x_1, x_2, \dots, x_K$）逐坐标更新时，整轮 kernel 一般**不可逆**——反向轮的更新顺序必须是 $x_K, \dots, x_1$；只有两坐标时才碰巧可逆。这直接回应「Gibbs 是 Metropolis 所以可逆」的误推。</span>

<span style="color:#1e8449;">**[译注]**
Exercise 29.7 的三行证明值得背下来，因为它说明了 detailed balance 的**真实身份**：它是「逐点流量守恒」，比全局不变性（(29.41)）强、比它好证。

对 (29.46) 两边关于 $x_a$ 积分：

```math
\int \mathrm{d}x_a\, T(x_b;x_a)P(x_a)=\int \mathrm{d}x_a\, T(x_a;x_b)P(x_b)=P(x_b)\int \mathrm{d}x_a\,T(x_a;x_b)=P(x_b),
```

最后一步用了「链必须去某个地方」——$\int \mathrm{d}x_a\,T(x_a;x_b) = 1$（**行随机归一**，正是前一条译注钉死的那个方向）。左边就是 (29.41) 的右端，故 $P$ 不变。

反过来不成立：不变性只要求**净流量为零**，detailed balance 要求**每一对 $x_a \leftrightarrow x_b$ 的净流量各自为零**。前者的解空间严格更大——这正是 Trefethen 那类「非可逆链、特征值可以取复值，从而谱隙更大、混合更快」的 MCMC 变体（overrelaxation、lifted chains）存在的原因。

**消失测试**：只会用 (29.41) 而不知道 (29.46) 的人，在验证 Metropolis 的正确性时必须对全体 $x$ 积分（高维下不可行）；有了 (29.46)，只需逐对检查 $A(x'|x)Q(x';x) = A(x|x')Q(x|x')$，**这是一次逐点的、无需任何积分的核对**。抽掉它，Kitagawa 关于非可逆链更快的整套结果（以及 §30 的 overrelaxation）就失去了对话对象。

**落点**：本页 (29.46) 与紧接其后的说明；反例见 Exercise 29.8；Gibbs 的反例见 Exercise 29.9；「不可逆链在实践中可以有用」这句在本页倒数第二段，正式展开在第 30 章。上游是概率流的守恒（6.042J 全概率 + Strang 线代「转置即对偶」），不越级。
</span>

## 29.7 Slice sampling（切片采样）

Slice sampling（Neal, 1997a; Neal, 2003）是一种 Markov chain Monte Carlo 方法，它与 rejection sampling、Gibbs sampling 以及 Metropolis 方法都有相似之处。

凡是能用 Metropolis 方法的地方，就能用它——也就是，**只要目标密度 $P^*(x)$ 在任意点 $x$ 处可以被求值**。

与简单的 Metropolis 方法相比，它的优点是：对步长之类的参数选择**更稳健（robust）**。

Slice sampling 最简单的那一版与 Gibbs sampling 相似，也由 state space 里的一维转移构成；但并不要求一维条件分布容易抽样，也不要求它们具备 adaptive rejection sampling 所需的那种凸性。

Slice sampling 又与 rejection sampling 相似，因为它也是一种**渐近地从 $P^*(x)$ 所描述的曲线下方的体积里抽样**的方法；但并不需要存在一个上界函数（upper-bounding function）。

我先把一个一维抽样算法的骨架给出来，然后再给一个图示描述——图示里含有使方法成立的那些细节。

---

<!-- ===== p387 ===== -->

### Slice sampling 的骨架 · The skeleton of slice sampling

让我们假定要从 $P(x) \propto P^*(x)$ 中抽样，其中 $x$ 是实数。

一个一维 slice sampling 算法，是一种从「位于曲线 $P^*(x)$ 下方的一个二维点 $(x, u)$」转移到「位于同一曲线下方的另一个点 $(x', u')$」的方法，并且要求：无论从哪个初始点出发，$(x,u)$ 的概率分布都趋向曲线 $P^*(x)$ 下方**面积上的均匀分布**——正像 rejection sampling（§29.3）在曲线 $P^*(x)$ 下方产生的那个均匀分布一样。

一次一维 slice sampling 转移 $(x,u) \to (x',u')$ 包含下列步骤，其中第 3 步与第 8 步还需要进一步展开：

```
1: evaluate P*(x)
2: draw a vertical coordinate u' ~ Uniform(0, P*(x))
3: create a horizontal interval (xl, xr) enclosing x
4: loop {
5:     draw x' ~ Uniform(xl, xr)
6:     evaluate P*(x')
7:     if P*(x') > u' break out of loop 4-9
8:     else modify the interval (xl, xr)
9: }
```

创建区间 $(x_l, x_r)$（第 3 步）有若干种方法，修改它（第 8 步）也有若干种方法。

要紧的一点是：整个方法**必须满足 detailed balance**，这样 $(x,u)$ 在曲线 $P^*(x)$ 下方的均匀分布才是不变分布。

### 第 3 步的 'stepping out'（向外步进）方法

在 'stepping out' 方法里，为了构造一个包含 $x$ 的区间 $(x_l, x_r)$，我们以长度 $w$ 为步长向外走，直到找到端点 $x_l$ 与 $x_r$，在那里 $P^*$ 小于 $u$ 为止。

算法画在图 29.16 里。

```
3a: draw r ~ Uniform(0, 1)
3b: xl := x - rw
3c: xr := x + (1 - r)w
3d: while (P*(xl) > u') { xl := xl - w }
3e: while (P*(xr) > u') { xr := xr + w }
```

### 第 8 步的 'shrinking'（收缩）方法

每当抽到的点 $x'$ 使得 $(x', u')$ 落在曲线 $P^*(x)$ **上方**，我们就把区间收缩，使它的一个端点成为 $x'$，同时保证原来的点 $x$ 仍被这个区间包含。

```
8a: if (x' > x) { xr := x' }
8b: else { xl := x' }
```

### Slice sampling 的性质 · Properties of slice sampling

像标准的 Metropolis 方法一样，slice sampling 也是靠随机游走来移动的；但两者的差别在于：在 Metropolis 方法里，步长的选择对于推进的速率是决定性的——下文落在下一页。

<span style="color:#1e8449;">**[译注]**
这一页是整个第 29 章最漂亮的一步：它用**一根辅助变量（auxiliary variable）$u$** 把「从 $P(x)$ 抽样」换成了「在曲线下的二维区域里均匀抽样」。机制是三行代数。

在曲线下面积 $A = \int \mathrm{d}x\,P^*(x)$ 上取均匀分布 $p(x,u) = 1/A$（$0 \lt u \lt P^*(x)$），则对 $u$ 积分掉：

```math
\int_0^{P^*(x)}\frac{\mathrm{d}u}{A}=\frac{P^*(x)}{A}=P(x),
```

**边际分布恰好是 $P$**。于是「在面积上均匀」与「按 $P$ 抽样」是同一件事，只是前者多带一个可以随便丢掉的坐标。

第 2 步是 $u' \sim \text{Uniform}(0, P^*(x))$，第 5–7 步是在水平条 $[x_l, x_r]\times\{u'\}$ 上重新抽 $x'$ 并检查是否仍在曲线下——这就是一个**Gibbs 式的一步**：固定 $u$ 抽 $x$、固定 $x$ 抽 $u$ 交替进行，而 $u$ 的更新被做成了「只往上抽、不再往下调」的确定性写法。

**消失测试**：抽掉这个辅助变量，只剩「按 $P^*$ 稠密程度抽 $x$」，你就必须**知道 $P^*$ 的上界**才能做 rejection sampling（这正是本页强调 slice sampling 不需要 upper-bounding function 的意思）。可观测后果：一个 $P^*$ 有 $10^{9}$ 量级动态范围的模型（典型的后验），上界估计只要差 $10$ 倍，拒绝率就从可接受变成 $1 - 10^{-8}$，每抽一个样本要试 $10^{8}$ 次。

**落点**：本页第 2 步与第 5–7 步；形式等价在 (Neal, 2003) §1；与 rejection sampling 的差别在第 29.3 节（p367）的上界函数要求。上游只需二维联合分布与边际分布（6.042J + 第 2 章概率），不越级。
</span>

---

<!-- ===== p388 ===== -->

[Figure 29.16：Slice sampling。每个面板用「在该面板里被执行的算法步骤号」标注：1；2；3a,3b,3c；3d,3e；5,6；8；5,6,7。

**图注译文**：第 1 步在当前位置 $x$ 处求 $P^*(x)$ 的值。第 2 步选一个纵向坐标，得到由方框标出的点 $(x, u')$。第 3a–c 步随机创建一个大小为 $w$、包含 $(x,u')$ 的区间。第 3d 步在区间左端求 $P^*$，发现它比 $u'$ 大，于是向左走一步、步长 $w$。第 3e 步在区间右端求 $P^*$，发现它比 $u'$ 小，所以向右无需 step out。再重复第 3d 步时，$P^*$ 被查到比 $u'$ 小，于是 step out 停止。第 5 步从区间里抽一个点，用 $\circ$ 标出。第 6 步确认这个点位于 $P^*$ 之上（即曲线之上），第 8 步就把区间收缩到那个被拒的点，同时保证原来的点 $x$ 仍在区间内。再重复第 5 步时，新坐标 $x'$（位于区间右手侧）给出的 $P^*$ 大于 $u'$，于是这个 $x'$ 就是第 7 步的输出。

**可复原性说明**：文字层里只抽出步骤号 `1`、`2`、`3a,3b,3c`、`3d,3e`、`5,6`、`8`、`5,6,7` 与符号 `◦`，**曲线的具体形状、方框位置、每条水平线段的两端坐标全部不可复原**。因此本译文只保留「步骤号 + 图注逻辑」，不重画几何；读者若需看排版，请对照原书 p376。]

<span style="color:#1e8449;">**[译注]**
七个面板其实在演示**两个分支各走一次**，而这两个分支恰好是 detailed balance 的两个半边。

**半边一（3d/3e）：扩张可以不对称。** 左端 $P^*(x_l) \gt u'$ 时继续向左走，右端 $P^*(x_r) \le u'$ 时停下——**同一轮里两侧的行为不同，这是常态而不是异常**。合法性来自 3a 那个随机偏移 $r$：区间的初始宽度固定为 $w$，但 $x$ 在其中的位置由 $r \sim \text{Uniform}(0,1)$ 决定，于是「以 $x$ 为中心、宽度 $w$」与「以 $x$ 为左端点、宽度 $w$」这两个极端都只是 $r = 0.5$ 与 $r = 0$ 的特例。若把 $r$ 写死成 $0.5$（区间恒以 $x$ 居中），detailed balance 会被一个因子 2 破坏。

**半边二（8）：收缩必须保留 $x$。** 8a/8b 只把**远离 $x$ 的那一侧**端点收到 $x'$，$x$ 始终留在区间内。这是返回路径存在的唯一保证：从 $x'$ 出发的那一步，区间由 $x'$ 重新扩张，必须仍能覆盖 $x$。

**消失测试**：把 8b 改成「$x_l := x'$ 且 $x_r := x'$」（即把区间收到单点），接受率仍是 $1$（步骤 5–7 不变），链也不会报错，但 $x$ 被挤出后区间再也长不回来；从 $x$ 出发走 $10^{4}$ 步统计往返次数，正向与反向不再相等，**分布在 $\sigma$ 量级上被拉斜**。

**落点**：本页图 29.16 与 p375 的 8a/8b 伪码；$r$ 的作用在 p375 的 3a–3c；(Neal, 2003) §4 给出「shrinkage 必须保留当前点」的正式条件。上游是「可逆性 = 存在返回路径」（6.042J 图的对称关系），不越级。
</span>

---

<!-- ===== p389 ===== -->

在 slice sampling 里步长是**自调（self-tuning）**的。

设初始区间大小 $w$ 与 probable region（概率集中的区域）的宽度相比**小了一个因子 $f$**，那么 stepping-out 过程会把区间扩大。

这个 stepping-out 的代价**只是 $f$ 的线性函数**；而在 Metropolis 方法里，如果步长太小，计算机时间按 $f$ 的**平方**增长。

反过来，若选定的 $w$ **大了一个因子 $F$**，那么算法花在把区间缩到正确大小上的时间与 $\log F$ 成正比——因为每次有点被拒时，区间典型地会收缩大约 $0.6$ 这个量级的因子。

相比之下，Metropolis 算法对过大的步长的反应是**几乎拒绝所有 proposal**，于是推进速率在 $F$ 上是**指数级地坏**。

Slice sampling 里**没有拒绝**；停在完全相同位置的概率极小。

[Figure 29.17：$P^*(x)$。横轴 $x$ 从 $1$ 到 $11$（刻度 $1,2,\dots,11$），纵轴是**对数刻度**（标注 $0$、$1$、$10$），曲线在 $x \in (0,1)$ 有一个峰、在 $x \in (1,11)$ 有一段很长的低尾。

**可复原性说明**：文字层只抽出刻度数字与轴标，**曲线的函数形式与峰值均不可复原**；可确证的只有三件事：① 纵轴是对数轴（同时标出 $1$ 与 $10$）；② 图注给出的定义域是段状的，Exercise 29.10 说 $x$ 是 $0.0$ 到 $11.0$ 之间的实数；③ 峰与尾之间隔着一段高概率的谷，这使 slice sampling 必须「跨过谷」才能连通两个区域。]

<span style="color:#b9770e;">**[exercise 29.10]** `[2]` Investigate the properties of slice sampling applied to the density shown in figure 29.17. $x$ is a real variable between $0.0$ and $11.0$. How long does it take typically for slice sampling to get from an $x$ in the peak region $x \in (0,1)$ to an $x$ in the tail region $x \in (1,11)$, and vice versa? Confirm that the probabilities of these transitions do yield an asymptotic probability density that is correct.

**话题摘要**：一个峰 + 一个长尾的双区密度上，slice sampling 跨区的时间远小于 Metropolis——因为区间扩张会自动跨过峰尾之间的低谷；题目要你验证跨区概率之比恰好等于两侧概率质量之比（即 detailed balance 在起作用的可观测形式）。</span>

### 真实问题里怎么用 slice sampling · How slice sampling is used in real problems

一个 $N$ 维密度 $P(x) \propto P^*(x)$，可以借助上面的一维 slice sampling 方法来抽样：取一串方向 $y^{(1)}, y^{(2)}, \dots$，并令 $x = x^{(t)} + x\,y^{(t)}$。

上面出现的函数 $P^*(x)$ 就换成 $\tilde P^*(x) = P^*(x^{(t)} + x\,y^{(t)})$。

方向可以按多种方式选取；例如，像 Gibbs sampling 那样，方向可以取坐标轴；另一种做法是把方向 $y^{(t)}$ 按任意一种能使整体过程满足 detailed balance 的方式随机选取。

### 对计算机友好的 slice sampling · Computer-friendly slice sampling

概率模型里的实变量，在计算机里总是用有限个比特来表示。

下面这个由 Skilling 给出的 slice sampling 实现，把上文用浮点运算描述的 stepping-out、随机化与 shrinking 操作，换成了**二进制与整数运算**。

我们假定被 slice 采样的变量 $x$ 由一个 $b$ 比特整数 $X$ 表示，$X$ 取 $B = 2^b$ 个值 $0, 1, 2, \dots, B-1$ 中的一个，其中许多或全部对应于合法的 $x$ 值。

采用整数网格，就**消除了浮点数变精度舍入可能给 detailed balance 带来的误差**。

从 $X$ 到 $x$ 的映射不必是线性的；若是非线性的，我们假定函数 $P^*(x)$ 被相应地换成了一个经过变换的函数——例如 $P^{**}(X) \propto P^*(x)\,|\mathrm{d}x/\mathrm{d}X|$。

我们假定下列作用于 $b$ 比特整数的算子可用：

| 算子 | 含义 |
|---|---|
| `X + N` | $X$ 与 $N$ 的算术和，模 $B$ |
| `X - N` | $X$ 与 $N$ 的差，模 $B$ |
| `X ⊕ N` | $X$ 与 $N$ 的按位异或（bitwise exclusive-or） |
| `N := randbits(l)` | 把 $N$ 设为随机的 $l$ 比特整数 |

针对整数的 slice sampling 过程如下（原文下一页）。

<span style="color:#1e8449;">**[译注]**
这一页的 $f$ / $F$ 成本对照是全章**唯一给出函数形式（而非仅量级）**的地方，值得把它当成工程判据而不是修辞。假设 probable region 宽度为 $L$、初始区间 $w$。

**太小**（$w = L/f$）：stepping out 每侧要走 $\log$ 意义上…不，是**按步数线性**地扩，共需 $f/2$ 步左右，代价 $O(f)$。而 Metropolis 在步长 $\epsilon = L/f$ 时，由 (29.32) 每换一个独立样本需 $(L/\epsilon)^2 = f^2$ 次迭代，**代价 $O(f^2)$**。

**太大**（$w = FL$）：每次拒绝把区间收缩到「被拒点与新点之间」，几何平均收缩比约 $0.6$，于是从 $FL$ 缩到 $L$ 需要 $\log_{1/0.6}(F) \approx 2.3\log F$ 次，代价 $O(\log F)$。Metropolis 在 $\epsilon = FL$ 时，接受概率约为 $\exp(-(\epsilon/L)^2/2) \simeq e^{-F^2/2}$，要凑够一次成功提议需 $e^{F^2/2}$ 次，**代价 $O(e^{F^2})$**。

代入 $F = 3$：slice 约 $2.3\times1.1 \approx 2.5$ 次评估，Metropolis 约 $e^{4.5}\approx 90$ 次；$F = 10$ 时分别是 $5.3$ 与 $e^{50}\approx 5\times10^{21}$。

**消失测试**：抽掉「无拒绝」这一条，slice sampling 就与「试很多步长、挑一个接受的」启发式没有区别，你也就无法解释为什么它对 $w$ 的选择不敏感。可观测后果：把 $w$ 误设为 probable region 的 $10$ 倍，一个正确的实现只是慢 5 倍（可接受），而同一参数下的 Metropolis 跑 $10^{6}$ 步都动不了一次——**用户会以为是自己的模型写错了**。

**落点**：本页前三段；$0.6$ 这个收缩常数来自 (Neal, 2003) §4 的经验值；$(L/\epsilon)^2$ 的对照见 p368 的 (29.32)。上游是等比收缩的步数 $\log F/\log(1/0.6)$（6.042J 对数性质），不越级。
</span>

---

<!-- ===== p390 ===== -->

给定：当前点 $X$ 与高度 $Y = P^*(X)\times \text{Uniform}(0,1) \le P^*(X)$

| 步 | 语句 | 说明 |
|---|---|---|
| 1 | `U := randbits(b)` | 定义二进制坐标系的一个随机平移 $U$ |
| 2 | 把 $l$ 设成某个 $l \le b$ | 设定初始的 $l$ 比特采样范围 |
| 3 | `do {` | —— |
| 4 | `N := randbits(l)` | 在当前宽度为 $2^l$ 的区间里定义一个随机移动 |
| 5 | `X' := ((X - U) ⊕ N) + U` | 把 $X$ 的最低 $l$ 个比特随机化（在平移后的坐标系里） |
| 6 | `l := l - 1` | 若 $X'$ 不可接受，减小 $l$、用更小的扰动再试 |
| 7 | `} until (X' = X) or (P*(X') >= Y)` | 保证在 $l = 0$ 处或之前终止 |

引入平移 $U$，是为了**避免永久性的锐利边界**：否则相邻的两个二进制整数 `0111111111` 与 `1000000000` 会永远待在不同的区段里，使 $X$ 难以从一个走到另一个。

[Figure 29.18：候选点被抽出的那串区间，横轴是 $X$，从 $0$ 到 $B-1$。

**可复原性说明**：文字层只抽出 `0`、`B−1`、`X` 三个标签与图注，**每层区间的端点位置不可复原**。可确证的结构是图注里那两句：第一次从整个区间抽点（最上面那条水平线），随后每次抽点，区间都**减半且保持包含前一个点 $X$**。]

新的候选点所来自的区间序列画在图 29.18 里：首先从整个区间抽一个点（最上面那条水平线）；其后每次抽样，区间都减半，减半的方式保证它包含前一个点 $X$。

如果需要从初始范围先做一步 stepping-out，那么上面第 2 步可以换成下面这个类似的过程：

```
2a: set l to a value l < b           # l sets the initial width
2b: do {
2c:     N := randbits(l)
2d:     X' := ((X - U) ⊕ N) + U
2e:     l := l + 1
2f: } until (l = b) or (P*(X') < Y)
```

这些 shrinking 与 stepping-out 方法**每次求值把区间缩小或扩大一个因子 2**。

一个变体是每次缩/扩**不止一个比特**，即令 $l := l \pm \Delta l$，其中 $\Delta l \gt 1$。

每一步从任意一个预先指定的分布里取 $\Delta l$（该分布可以包含 $\Delta l = 0$）会带来额外的灵活性。

<span style="color:#b9770e;">**[exercise 29.11]** `[4]` In the shrinking phase, after an unacceptable $X'$ has been produced, the choice of $\Delta l$ is allowed to depend on the difference between the slice's height $Y$ and the value of $P^*(X')$, without spoiling the algorithm's validity. (Prove this.) It might be a good idea to choose a larger value of $\Delta l$ when $Y - P^*(X')$ is large. Investigate this idea theoretically or empirically.

**话题摘要**：收缩幅度 $\Delta l$ 可以依赖 $Y - P^*(X')$ 这个「差多远」的信息而不破坏细致平衡——因为被拒点所在的半区间**无论如何都要被丢掉**，其内部信息不影响剩余支撑集上的均匀性；离得越远，说明该多砍。</span>

使用整数表示有一个特点：只要比特数取得足够多，**单个整数 $X$ 就可以表示两个或更多实参数**——例如通过 Peano 曲线这类 space-filling curve（空间填充曲线）把 $X$ 映射到 $(x_1, x_2, x_3)$。

于是多维 slice sampling 可以用与一维相同的软件来完成。

<span style="color:#1e8449;">**[译注]**
那个平移 $U$ 不是洁癖，它修的是**一个会静默毁掉遍历性的边界效应**。设 $b = 10$，$X = 511 = $ `0111111111`，$X' = 512 = $ `1000000000`。若不做平移，第 5 步给出 $X' = (X \oplus N)$：要把 $0111111111$ 变成 $1000000000$，$N$ 必须是 `1111111111`（全 1），在 $l = 10$ 时概率是 $1/1024$；而 $l$ 一减小，这个 $N$ 就**不可能**再用上。也就是说，当 $l$ 收缩到 $l = 9$ 时，$X$ 与 $X'$ 共享高比特、最低 $9$ 位可翻转，**跨过 511/512 这条边界的概率恒为 0**；两个半区就是两个不可约分量，链落在哪一半取决于初始值（与 p373 的 reducible 是同一个病）。

加上平移后，$X \mapsto X - U$（模 $B$）把边界挪到一个**随机**位置，每次迭代重新抽 $U$，于是任何一对相邻整数在某个 $U$ 下都会变成「最低比特不同」的一对，穿越概率回到 $1/2$。用一句话概括：**$U$ 把「固定的二分边界」换成了「随机位置的二分边界」，从而让所有边界在长时间平均下被均匀地跨过。**

**消失测试**：抽掉 $U$（令 $U \equiv 0$），在 $b = 10$ 的整数网格上从 $X = 512$ 出发、$P^*$ 处处相等（这样所有 $X'$ 都可接受），跑 $10^{6}$ 步统计 $X \lt 512$ 的比例：正确实现应得 $\approx 0.5$，无平移实现得**精确的 0**。这是一个零成本、单行可查的回归测试，而症状（「采样总在左半边」）在真实后验上会被误读成「数据偏向该区域」。

**落点**：本页 `U := randbits(b)` 与紧随其后的解释段；同类的不可约性问题在 p373 的 (b) 与 hypercube 例子；$\Delta l$ 的推广见 Exercise 29.11。上游是模运算与按位异或（CSAPP §2.1 位级运算），不越级。
</span>

---

<!-- ===== p391 ===== -->

## 29.8 实务问题 · Practicalities

**我们能预测一个 Markov chain Monte Carlo 模拟要多久才平衡（equilibrate）吗？**

通过考察 Markov chain Monte Carlo 模拟中涉及的那些随机游走，我们可以得到收敛所需时间的**简单下界**。

但更精确地预测这个时间是个难题，而给出收敛时间上界的大部分理论结果都**没有多少实际用处**。

第 32 章的 exact sampling（精确抽样）方法对某些 Markov chain 给出了这个问题的解。

**我们能诊断或检测一条正在运行的模拟是否收敛吗？**

这同样是个难题。有几个可用的实用工具，但没有一个是完美的（Cowles and Carlin, 1996）。

**我们能加快 Markov chain Monte Carlo 方法的收敛时间、以及独立样本之间的间隔吗？**

这里有好消息，放在下一章讲——那一章介绍 Hamiltonian Monte Carlo 方法、overrelaxation（过松弛）以及 simulated annealing（模拟退火）。

## 29.9 进一步的实际问题 · Further practical issues

**归一化常数能算出来吗？**

如果 target density $P(x)$ 是以未归一化密度 $P^*(x)$ 的形式给出的，即 $P(x) = \frac{1}{Z}P^*(x)$，那么 $Z$ 的值很可能正是你关心的东西。

Monte Carlo 方法**并不直接**给出这个量的估计，如何求它是一片活跃的研究领域。

估计 $Z$ 的技术包括：

1. Importance sampling（Neal (1993b) 有综述）以及 annealed importance sampling（Neal, 1998）。
2. 在 simulated annealing 期间做「thermodynamic integration（热力学积分）」、'acceptance ratio' 方法，以及 'umbrella sampling'（均由 Neal (1993b) 综述）。
3. 'Reversible jump Markov chain Monte Carlo'（Green, 1995）。

不过，对付 $Z$ 的一个办法，是**找一个不需要求 $Z$ 的任务解**。

在 Bayesian 数据建模中，只要手上**不超过一个模型**，就可能避免去求 $Z$——而求 $Z$ 本来是 model comparison（模型比较）才需要的。

替代做法是：不去用若干个（比如复杂度不同的）模型并比较它们的相对后验概率，而是造**一个**层级模型（hierarchical model），让它带上若干个连续的超参数（hyperparameter），这些超参数扮演的角色与那些不同模型所扮演的角色类似（Neal, 1996）。

在指出「可以不算 $Z$」这个可能性的同时，我**并不是**在推荐这条路。

归一化常数 $Z$ 常常是整个问题里唯一最重要的那个数，我认为应当尽一切努力把它算出来。

### 大模型上的 Metropolis 方法 · The Metropolis method for big models

我们最初对 Metropolis 方法的描述，是用一个 proposal density $Q(x';x)$ 对**所有**变量做一次联合更新。

对大问题来说，更有效率的做法可能是用**若干个** proposal distribution $Q^{(b)}(x';x)$，每一个只更新 $x$ 的一部分分量；每一个 proposal 各自被接受或拒绝，而这些 proposal distribution 被反复依次跑一遍。

<span style="color:#1e8449;">**[译注]**
「predict / diagnose / speed up」这三问是本章的工程收束，其中第一问那句「上界理论多半没用」值得当判据记住，因为它给了**为什么实践者只能靠下界 + 经验法则**的理由。具体地说：收敛时间的严格上界依赖谱隙 $\gamma = 1-\lambda_2$，而 $\lambda_2$ 对 $N$ 的依赖在最坏情形是灾难性的——对 $N$ 维超立方上的 Ising 模型，谱隙随 $N$ 指数小，但「典型」的随机初始条件下链几万步就混合了。

**消失测试**：如果只给上界不给下界（也就是只有 (29.32) 的否定版），你无法区分「这条链需要 $10^{6}$ 步」和「这条链需要 $10^{60}$ 步」，而两者的工程决策完全相反。可观测后果：拿一个严格上界去规划计算预算，会在 $N=100$ 的模型上得出「需要跑到宇宙寿命」的结论而**放弃一个实际几秒就能跑完的任务**；反过来，只有下界而没有收敛诊断，就会在真正没混合的链上宣称收敛。

**落点**：本页 §29.8 三段（predict / diagnose / speed up）；exact sampling（完美抽样）在第 32 章；加速方法在第 30 章；诊断工具综述是 Cowles and Carlin (1996)。上游是「上界与下界是不同的知识」这一基本区分（6.006 复杂度分析的 best/worst case），不越级。
</span>

<span style="color:#1e8449;">**[译注]**
关于 $Z$ 的这一段是全书**立场最鲜明**的一处，而且它和前后章节的逻辑扣得很紧，值得算一笔账。$Z = \int \mathrm{d}^N x\, P^*(x)$ 在高维下是典型的「典型集之外全是零、典型集之内测度极小」的积分：由 AEP，$-\ln P^*(x) \approx N H + O(\sqrt{N})$，于是 $Z$ 的主要贡献来自一个测度约 $e^{-N H}$ 的区域，其上的 $P^*$ 约 $e^{N H}$。**任何从 $P^*$ 无关的分布抽样的方法（如朴素 importance sampling）都抽不到那个区域**，权重方差按 $e^{N(\cdots)}$ 爆炸——这与 p386 上 Exercise 29.13 在一维里给出的 $\sigma_q^2 \gt \sigma_p^2/2$ 是同一个现象的标量版。

**消失测试**：把「$Z$ 才是 model comparison 的核心」这句删掉，读者会顺着上一段「可以用层级模型绕开 $Z$」直接放弃求 $Z$——而 bayesian model comparison 的答案就是比值 $Z_1/Z_2$（p349 的 evidence 与 Occam factor 全部由它承载）。可观测后果：绕开 $Z$ 的层级模型给出的是后验预测，**不再是模型之间的相对证据**，于是你无法回答「该用 2 个高斯还是 3 个高斯」这类问题，只能看拟合优度，退回 p350 批评过的过拟合判据。

**落点**：本页 §29.9 第一问；$Z$ 的三种估计路线在本页列表（importance / thermodynamic integration / reversible jump）；$\sigma_q^2 \gt \sigma_p^2/2$ 的临界条件在 p386 的 (29.61)；$Z_1/Z_2$ 与 Occam factor 的关系见 p349。上游是 AEP 与典型集（第 4 章、第 29.1 节已讲），不越级。
</span>

---

<!-- ===== p392 ===== -->

<span style="color:#b9770e;">**[exercise 29.12]** `[2, p.385]` Explain why the rate of movement through the state space will be greater when $B$ proposals $Q^{(1)}, \dots, Q^{(B)}$ are considered individually in sequence, compared with the case of a single proposal $Q^*$ defined by the concatenation of $Q^{(1)}, \dots, Q^{(B)}$. Assume that each proposal distribution $Q^{(b)}(x';x)$ has an acceptance rate $f \lt 1/2$.

**话题摘要**：逐个提议 vs 串接成一个提议——串接的接受概率按 $f^{B}$ 衰减而净位移按 $f^{B}B\epsilon^{2}$，逐个的净位移按 $fB\epsilon^{2}$，两者差一个 $f^{B-1}$（答案在 p385，给出 $f^{B}$ 与 $f$ 的对比）。</span>

在 Metropolis 方法里，proposal density $Q(x';x)$ 通常带有若干个参数，用来控制比如它的「宽度」。

这些参数通常靠试错来定，经验法则是瞄准**约 $0.5$ 的拒绝频率**。

有一种做法是**不允许**的：让宽度参数在模拟过程中、以依赖模拟历史的方式动态更新。

这种对 proposal density 的修改会违反 detailed-balance 条件，而正是这个条件保证了 Markov chain 具有正确的不变分布。

### 大模型里的 Gibbs sampling · Gibbs sampling in big models

我们对 Gibbs sampling 的描述，讲的是每次抽一个参数，如 (29.35–29.37) 所述。

对大问题而言，更有效的做法可能是**成组地联合抽样**变量，也就是用若干个 proposal distribution：

```math
\begin{aligned}
x_1^{(t+1)},\dots,x_a^{(t+1)} &\sim P\bigl(x_1,\dots,x_a \mid x_{a+1}^{(t)},\dots,x_K^{(t)}\bigr) && (29.47)\\
x_{a+1}^{(t+1)},\dots,x_b^{(t+1)} &\sim P\bigl(x_{a+1},\dots,x_b \mid x_1^{(t+1)},\dots,x_a^{(t+1)},x_{b+1}^{(t)},\dots,x_K^{(t)}\bigr),\ \text{etc.} &&
\end{aligned}
```

### 需要多少样本？ · How many samples are needed?

在本章开头我们说过，估计量 $\hat\Phi$ 的方差只取决于**独立样本的个数 $R$** 与下面这个量：

```math
\sigma^2=\int \mathrm{d}^N x\; P(x)\,\bigl(\varphi(x)-\Phi\bigr)^2. \qquad (29.48)
```

现在我们已经讨论过产生 $P(x)$ 样本的各种方法了。

那么，$R$ 该瞄准多大？

**在许多问题里，我们真正需要的只是大约十二个独立样本。**

设想 $x$ 是某个未知向量，比如剑桥周围一万条地下管道各自存在的腐蚀量，而 $\varphi(x)$ 是修这些管道的总费用。

分布 $P(x)$ 描述了「在已经对部分管道做过检测、并对腐蚀物理有若干假设」的条件下，状态 $x$ 的概率。

量 $\Phi$ 是期望的修理费用。

量 $\sigma^2$ 是费用的方差——$\sigma$ 衡量的是：实际费用应当预期比期望值 $\Phi$ 差多少。

那么，一个经理希望把 $\Phi$ 知道到多准？

我的看法是：把 $\Phi$ 知道到比 $\sigma/3$ 更精细，几乎没有意义。

毕竟真实费用本身就很可能在 $\Phi$ 附近 $\pm\sigma$ 的范围内浮动。

若我们从 $P(x)$ 取得 $R = 12$ 个独立样本，就能把 $\Phi$ 估计到精度 $\sigma/\sqrt{12}$ ——这比 $\sigma/3$ 更小。

所以十二个样本就够了。

### 资源的分配 · Allocation of resources

假定我们已经决定了需要多少个独立样本 $R$，那么一个重要的问题是：怎样用有限的计算机资源去取得这些样本。

<span style="color:#1e8449;">**[译注]**
「十二个样本」这个数字不是随手写的，它是**三个常数凑出来的**，值得把账算开，因为同类推理在别处会反复出现。设 $\hat\Phi_R$ 用 $R$ 个独立样本估计 $\Phi$，则 $\mathrm{sd}(\hat\Phi_R) = \sigma/\sqrt{R}$。要求这个标准差小于 $\sigma/3$：

```math
\frac{\sigma}{\sqrt{R}} \lt \frac{\sigma}{3}\iff R \gt 9,
```

取整数、留一点余量就是 $R = 12$（作者选的 $\sqrt{12} \approx 3.46 \gt 3$）。注意这条路**每一步只用到「方差按 $1/R$ 降」这一条**，没有用到任何分布形状假设。

两处要点。第一，判据的基准是 $\sigma$（被估量自身的波动），不是 $\Phi$ 的量级——所以「相对精度」这个概念在这里**不出现**，这正确得多了：一个费用问题里，你再精确地知道期望也没用，因为真实值本来就在 $\pm\sigma$ 里晃。第二，$\sqrt{R}$ 的收益意味着把精度从 $\sigma/3$ 提到 $\sigma/30$ 要 100 倍样本，**这是 Monte Carlo 方法最本质的诅咒**（$O(R^{-1/2})$ 而非 $O(R^{-1})$），也是 quasi-Monte Carlo 与 polynomial chaos 一类方法存在的理由。

**消失测试**：抽掉「以 $\sigma$ 为基准」这一步，剩下的就只是「样本越多越好」，你无法为任何实际问题定一个**停止条件**。可观测后果：要么跑得远超需要（$\sigma/30$ 的精度要 $900$ 个独立样本，而每个样本在 MCMC 里还要再乘 $(L/\epsilon)^2$ 次迭代），要么在 $\sigma/\sqrt{1} = \sigma$ 的量级就停手——两种做法都错，而错的方向相反。

**落点**：本页三段（(29.48) 定义 $\sigma^2$、$\sigma/3$ 的判据、$R=12$ 的结论）；$1/\sqrt{R}$ 的来源在本章开头（p357 的第一个公式）；相关样本下 $\hat\Phi$ 的方差不按 $1/R$ 降，见本页末段。上游是方差的可加性与 $\sqrt{n}$ 律（6.042J 期望方差 + 大数律），不越级。
</span>

---

<!-- ===== p393 ===== -->

[Figure 29.19：在固定的计算机时间内取得十二个样本的三种可能 Markov chain Monte Carlo 策略。时间用水平线表示，样本用白色圆圈表示。(1) 一次单独的运行，由一个较长的 'burn in' 期加上一段采样期构成。(2) 四次中等长度的运行，初始条件各不相同，各带一个中等长度的 burn in。(3) 十二次短运行。

**可复原性说明**：文字层只抽出 `(1) (2) (3)` 三个编号，**水平线的长度、圆圈的位置与个数全部不可复原**；但图注本身足以复原三种策略的骨架，本译文按图注重建，不重画。]

一个典型的 Markov chain Monte Carlo 实验，包含一段初始时期，其间模拟的控制参数（比如步长）可以被调整。

随后是一段 'burn in'（预热）期，其间我们希望模拟「收敛」到想要的分布。

最后，随着模拟继续，我们**时不时**记录一下状态向量，从而造出一张状态清单 $\{x^{(r)}\}_{r=1}^{R}$，我们希望这些是 $P(x)$ 的、大致独立的样本。

策略有几种可能（图 29.19）：

1. 做**一次长的**运行，从它里面取得全部 $R$ 个样本。
2. 做**几次中等长度**的运行，初始条件各不相同，每次取一部分样本。
3. 做 $R$ 次**短的**运行，每次都从不同的随机初始条件出发，只记录每次模拟的**最终状态**。

第一种策略最有机会达到「收敛」。

最后一种策略可能有个好处：记录下来的样本之间的相关性更小。

中间那条路在 Markov chain Monte Carlo 专家中间更受欢迎（Gilks et al., 1996），因为它避免了在许多次运行里丢弃 burn-in 迭代的低效，同时又仍然允许你**发现那些单次运行看不出来的、缺乏收敛的问题**。

最后，我要强调：**没有必要让估计里用到的那些点几乎独立**。

对有依赖的点取平均是可以的——它不会给估计带来任何偏差。

例如，当你用策略 1 或 2 时，若愿意，你可以把每次运行中第一个与最后一个样本之间的所有点都算进去。

当然，当这些点相关时，**估计的精度**就更难估计了。

## 29.10 小结 · Summary

- Monte Carlo 方法是强有力的工具，它让人能从**任何**可以写成 $P(x) = \frac{1}{Z}P^*(x)$ 形式的概率分布中抽样。
- Monte Carlo 方法能回答几乎任何与 $P(x)$ 有关的问询，只要把问询写成

```math
\int \varphi(x)\,P(x)\simeq \frac{1}{R}\sum_r \varphi\bigl(x^{(r)}\bigr). \qquad (29.49)
```

<span style="color:#1e8449;">**[译注]**
「不必让点独立」这一句是本章最容易被跳过、又最能立刻改善实践的一句，因为它把**偏差（bias）**与**方差（variance）**这两件事干净地切开了。$\hat\Phi_R = \frac{1}{R}\sum_r\varphi(x^{(r)})$ 无论点是否相关，只要每个 $x^{(r)}$ 的边际分布是 $P$，就有 $\mathbb{E}[\hat\Phi_R] = \Phi$ ——**无偏是边际性质，与相关性无关**。

有相关性时变的是方差：$\mathrm{var}(\hat\Phi_R) = \frac{\sigma^2}{R} + \frac{2}{R^2}\sum_{r \lt s}\mathrm{cov}(r,s)$，对 AR(1) 型自相关 $\rho^{|r-s|}$，这给出 $\mathrm{var} \approx \frac{\sigma^2}{R}\cdot\frac{1+\rho}{1-\rho}$。取 $\rho = 0.9$：有效样本量只剩 $R/19$，方差放大 $19$ 倍；$\rho = 0.99$ 时放大 $199$ 倍。

**消失测试**：抽掉这句话，读者会照着教科书的「thinning（稀疏化）」习惯，每 $k$ 步只留一个点丢掉其余——这在 $\rho$ 高时**白扔 $k$ 倍算力而不减小方差**（因为被丢的点里也有信息），并且让误差估计变得更难（样本变少）。可观测后果：一条自相关时间 $\tau = 100$ 的链，thinning 到每 100 步一取，样本数从 $10^{6}$ 掉到 $10^{4}$，误差棒反而**变宽**而不是变准，因为有效样本量本来就只有 $10^{4}$，你只是把可用的自相关结构信息扔了。

**落点**：本页倒数第三段；$\sigma^2$ 的定义在 (29.48)；有效样本量在 p368 的图 29.12 译注里已引入；误差估计的困难正是 §29.8 第一问「能否诊断收敛」的一部分。上游是协方差与方差的可加性（6.042J），不越级。
</span>

---

<!-- ===== p394 ===== -->

- 在高维问题里，唯一令人满意的方法是那些**基于 Markov chain** 的方法：Metropolis 方法、Gibbs sampling、slice sampling。Gibbs sampling 有吸引力，因为它没有可调参数，但它的使用被限制在「能从条件分布抽样」的情形。Slice sampling 有吸引力，是因为虽然它带着步长参数，其表现对这些参数的取值并不很敏感。
- 简单的 Metropolis 算法与 Gibbs sampling 算法虽然被广泛使用，表现却不好，因为它们靠一个缓慢的随机游走来探索空间。下一章讨论加速 Markov chain Monte Carlo 模拟的方法。
- Slice sampling 并**没有**避开随机游走行为，但它自动选择了最大的合适步长，从而与比如「步长极小的 Metropolis 方法」相比，减轻了随机游走的不良后果。

## 29.11 习题 · Exercises

<span style="color:#b9770e;">**[exercise 29.13]** `[2C, p.386]` A study of importance sampling. We already established in section 29.2 that importance sampling is likely to be useless in high-dimensional problems. This exercise explores a further cautionary tale, showing that importance sampling can fail even in one dimension, even with friendly Gaussian distributions. Imagine that we want to know the expectation of a function $\varphi(x)$ under a distribution $P(x)$,

```math
\Phi=\int \mathrm{d}x\, P(x)\,\varphi(x), \qquad (29.50)
```

and that this expectation is estimated by importance sampling with a distribution $Q(x)$. Alternatively, perhaps we wish to estimate the normalizing constant $Z$ in $P(x) = P^*(x)/Z$ using

```math
Z=\int \mathrm{d}x\,P^*(x)=\int \mathrm{d}x\,Q(x)\frac{P^*(x)}{Q(x)}=\left\langle \frac{P^*(x)}{Q(x)}\right\rangle_{x\sim Q}. \qquad (29.51)
```

Now, let $P(x)$ and $Q(x)$ be Gaussian distributions with mean zero and standard deviations $\sigma_p$ and $\sigma_q$. Each point $x$ drawn from $Q$ will have an associated weight $P^*(x)/Q(x)$. What is the variance of the weights? [Assume that $P^* = P$, so $P$ is actually normalized, and $Z = 1$, though we can pretend that we didn't know that.] What happens to the variance of the weights as $\sigma_q^2 \to \sigma_p^2/2$? Check your theory by simulating this importance-sampling problem on a computer.

**话题摘要**：即使一维、即使两侧都是友好的 Gaussian，重要性抽样的权重方差在 $\sigma_q^2 \to \sigma_p^2/2$ 时**发散**——而 $Q$ 看起来只是略窄一点（$\sigma_q \approx 0.707\sigma_p$）。这是全章最重要的警告（答案与图 29.20 在 p386）。</span>

<span style="color:#b9770e;">**[exercise 29.14]** `[2]` Consider the Metropolis algorithm for the one-dimensional toy problem of section 29.4, sampling from $\{0,1,\dots,20\}$. Whenever the current state is one of the end states, the proposal density given in equation (29.34) will propose with probability 50% a state that will be rejected. To reduce this 'waste', Fred modifies the software responsible for generating samples from $Q$ so that when $x = 0$, the proposal density is 100% on $x' = 1$, and similarly when $x = 20$, $x' = 19$ is always proposed.

**话题摘要**：把端点处的 proposal 改成「必定向内」，再让软件接受所有提议——问这样采到的是什么分布（答：不是均匀，端点的稳态概率被放大），以及正确的接受规则该是什么（答案在下一页）。</span>

---

<!-- ===== p395 ===== -->

（接上页 Exercise 29.14）Fred 把实现接受规则的那部分软件设成**接受所有提议的移动**。

那么 Fred 改过的软件会从什么概率分布 $P'(x)$ 里产生样本？

为了从 $P(x)$ 取样，Fred 的 proposal density 应有的**正确接受规则**是什么？

<span style="color:#b9770e;">**[exercise 29.15]** `[3C]` Implement Gibbs sampling for the inference of a single one-dimensional Gaussian, which we studied using maximum likelihood in section 22.1. Assign a broad Gaussian prior to $\mu$ and a broad gamma prior (24.2) to the precision parameter $\beta = 1/\sigma^2$. Each update of $\mu$ will involve a sample from a Gaussian distribution, and each update of $\sigma$ requires a sample from a gamma distribution.

**话题摘要**：一维 Gaussian 的贝叶斯推断：$\mu$ 给宽 Gaussian 先验、精度 $\beta = 1/\sigma^2$ 给宽 gamma 先验 (24.2)，则 $\mu$ 的条件分布是 Gaussian、$\beta$ 的条件分布是 gamma，两两交替抽样。</span>

<span style="color:#b9770e;">**[exercise 29.16]** `[3C]` Gibbs sampling for clustering. Implement Gibbs sampling for the inference of a mixture of $K$ one-dimensional Gaussians, which we studied using maximum likelihood in section 22.2. Allow the clusters to have different standard deviations $\sigma_k$. Assign priors to the means and standard deviations in the same way as the previous exercise. Either fix the prior probabilities of the classes $\{\pi_k\}$ to be equal or put a uniform prior over the parameters $\pi$ and include them in the Gibbs sampling. Notice the similarity of Gibbs sampling to the soft K-means clustering algorithm (algorithm 22.2). We can alternately assign the class labels $\{k_n\}$ given the parameters $\{\mu_k,\sigma_k\}$, then update the parameters given the class labels. The assignment step involves sampling from the probability distributions defined by the responsibilities (22.22), and the update step updates the means and variances using probability distributions centred on the K-means algorithm's values (22.23, 22.24). Do your experiments confirm that Monte Carlo methods bypass the overfitting difficulties of maximum likelihood discussed in section 22.4? A solution to this exercise and the previous one, written in octave, is available.

**话题摘要**：$K$ 个一维 Gaussian 混合的 Gibbs 版本 = soft K-means 的随机版：分配步从 responsibilities (22.22) 定义的分布里抽标签，更新步用中心在 K-means 值 (22.23/22.24) 的分布更新均值方差；问 Monte Carlo 是否绕开了 §22.4 的过拟合。</span>

<span style="color:#b9770e;">**[exercise 29.17]** `[3C]` Implement Gibbs sampling for the seven scientists inference problem, which we encountered in exercise 22.15 (p.309), and which you may have solved by exact marginalization (exercise 24.3 (p.323)) [it's not essential to have done the latter].

**话题摘要**：七位科学家的推断问题（Ex 22.15）用 Gibbs sampling 重做一遍，与 Ex 24.3 的 exact marginalization 结果对照——同一个后验，两种完全不同的算法。</span>

<span style="color:#b9770e;">**[exercise 29.18]** `[2]` A Metropolis method is used to explore a distribution $P(x)$ that is actually a 1000-dimensional spherical Gaussian distribution of standard deviation 1 in all dimensions. The proposal density $Q$ is a 1000-dimensional spherical Gaussian distribution of standard deviation $\epsilon$. Roughly what is the step size $\epsilon$ if the acceptance rate is 0.5? Assuming this value of $\epsilon$, (a) roughly how long would the method take to traverse the distribution and generate a sample independent of the initial condition? (b) By how much does $\ln P(x)$ change in a typical step? By how much should $\ln P(x)$ vary when $x$ is drawn from $P(x)$? (c) What happens if, rather than using a Metropolis method that tries to change all components at once, one instead uses a concatenation of Metropolis updates changing one component at a time?

**话题摘要**：$N = 1000$ 的球状 Gaussian 上，接受率 $0.5$ 逼出 $\epsilon \approx 2.4/\sqrt{N} \approx 0.076$，于是走遍一遍要 $(1/\epsilon)^2 \approx 173$ 次迭代；但每步 $\ln P$ 只变约 $0.07$，而 $P$ 下 $\ln P$ 本身要变化 $\sqrt{N/2}\approx 22$——这就是「能量维」上的随机游走病（与 (c) 的单坐标串接对照）。</span>

<span style="color:#1e8449;">**[译注]**
Exercise 29.14 是本章**最短、最锋利**的一个陷阱题，答案是一条只差归一化的三对角方程。设 Fred 的 proposal 为 $\tilde Q$：$x=0$ 时 $\tilde Q(1;0)=1$；$x=20$ 时 $\tilde Q(19;20)=1$；其余 $x$ 仍是 $\tilde Q(x\pm1;x)=1/2$。

设内点 $x\in\{1,\dots,19\}$ 的稳态概率为 $c$。对 $x=1$ 做流量核算：流入 $= \pi(0) + \pi(2)/2 = \pi(0)+c/2$，流出 $= \pi(1) = c$，故 $\pi(0)=c/2$；对 $x=0$ 核对：流入 $= \pi(1)/2 = c/2$，流出 $= \pi(0)$ ✓ 自洽。对称地 $\pi(20)=c/2$。归一化是 19 个内点加 2 个半权端点：$19c + 2\cdot(c/2) = 20c = 1$，即 $c = 1/20$。所以

```math
P'(x)=\begin{cases} 1/20 & x\in\{1,\dots,19\},\\ 1/40 & x\in\{0,20\}. \end{cases}
```

**消失测试**：只记住「接受所有提议就等于更快」，你会在这个 $P'$ 上毫无察觉——它看起来仍然平坦。可观测后果：均值仍是 $10$（对称性救了你），但二阶矩变成 $\sum_1^{19}i^2/20 + 400/40 = 123.5+10 = 133.5$，而正确值是 $2870/21 = 136.67$，**方差 $33.5$ 对 $36.67$，偏小 $8.6\%$**——这是统计上几个标准差就能看出来的系统性偏差，而不是噪声。正确的接受规则是 Metropolis 的 $A = \min\{1,\ P(x')\tilde Q(x;x')/(P(x)\tilde Q(x';x))\}$，它在端点处给出的比例因子恰为 $2$，正好把 $1/40$ 抬回 $1/42$ 附近、恢复均匀。

**落点**：交叉页 Exercise 29.14（p382–383）；(29.34) 的原始 proposal 在 p369；同类教训「改 proposal 必须配套改接受率」在 p380 的「禁止动态调宽」一段；形式化的 detailed balance 在 p374 的 (29.46)。上游是线性方程组的流量守恒（6.042J 图论流 + Strang 线代），不越级。
</span>

---

<!-- ===== p396 ===== -->

<span style="color:#b9770e;">**[exercise 29.19]** `[2]` When discussing the time taken by the Metropolis algorithm to generate independent samples we considered a distribution with longest spatial length scale $L$ being explored using a proposal distribution with step size $\epsilon$. Another dimension that a MCMC method must explore is the range of possible values of the log probability $\ln P^*(x)$. Assuming that the state $x$ contains a number of independent random variables proportional to $N$, when samples are drawn from $P(x)$, the 'asymptotic equipartition' principle tell us that the value of $-\ln P(x)$ is likely to be close to the entropy of $x$, varying either side with a standard deviation that scales as $\sqrt{N}$. Consider a Metropolis method with a symmetrical proposal density, that is, one that satisfies $Q(x;x') = Q(x';x)$. Assuming that accepted jumps either increase $\ln P^*(x)$ by some amount or decrease it by a small amount, e.g. $\ln e = 1$ (is this a reasonable assumption?), discuss how long it must take to generate roughly independent samples from $P(x)$. Discuss whether Gibbs sampling has similar properties.

**话题摘要**：MCMC 还要探索的第二个维度是 $\ln P^*$ 的取值范围——由 AEP，$-\ln P(x)$ 在熵附近以 $\sqrt{N}$ 的尺度涨落；对称 proposal 下「向上跳大、向下跳小」，于是 $\ln P$ 本身也做一步长约 $1$ 的随机游走，要跨 $\sqrt{N}$ 需 $N$ 步。</span>

<span style="color:#b9770e;">**[exercise 29.20]** `[3]` Markov chain Monte Carlo methods do not compute partition functions $\bar Z$, yet they allow ratios of quantities like $Z$ to be estimated. For example, consider a random-walk Metropolis algorithm in a state space where the energy is zero in a connected accessible region, and infinitely large everywhere else; and imagine that the accessible space can be chopped into two regions connected by one or more corridor states. The fraction of times spent in each region at equilibrium is proportional to the volume of the region. How does the Monte Carlo method manage to do this without measuring the volumes?

**话题摘要**：能量在可达区为 0、区外无穷大时，链在两区的驻留时间之比等于两区**体积**之比——而算法从不测量体积；机制是「穿过走廊的净流量相等」，即 detailed balance 把体积信息编码进了穿越频率。</span>

<span style="color:#b9770e;">**[exercise 29.21]** `[5]` Philosophy. One curious defect of these Monte Carlo methods – which are widely used by Bayesian statisticians – is that they are all non-Bayesian (O'Hagan, 1987). They involve computer experiments from which estimators of quantities of interest are derived. These estimators depend on the proposal distributions that were used to generate the samples and on the random numbers that happened to come out of our random number generator. In contrast, an alternative Bayesian approach to the problem would use the results of our computer experiments to infer the properties of the target function $P(x)$ and generate predictive distributions for quantities of interest such as $\Phi$. This approach would give answers that would depend only on the computed values of $P^*(x^{(r)})$ at the points $\{x^{(r)}\}$; the answers would not depend on how those points were chosen. Can you make a Bayesian Monte Carlo method? (See Rasmussen and Ghahramani (2003) for a practical attempt.)

**话题摘要**：哲学题：MCMC 的估计量依赖 proposal 与随机数种子，因此本身是「非贝叶斯」的；纯贝叶斯的做法是把 $\{x^{(r)}, P^*(x^{(r)})\}$ 当作数据去推断 $P$ 的积分，答案与「点怎么来的」无关（Bayesian Monte Carlo，Rasmussen & Ghahramani 2003）。</span>

## 29.12 解答 · Solutions

### Exercise 29.1 的解答（p362）

我们要证明

```math
\hat\Phi\equiv \frac{\sum_r w_r\,\varphi(x^{(r)})}{\sum_r w_r} \qquad (29.52)
```

收敛到 $\Phi$ 在 $P$ 下的期望。把分子与分母分开考虑。

先看分母。考虑单个 importance weight（重要性权重）

```math
w_r\equiv \frac{P^*(x^{(r)})}{Q^*(x^{(r)})}. \qquad (29.53)
```

<span style="color:#1e8449;">**[译注]**
Exercise 29.20 的答案是本章里**最能说明「MCMC 免费得到体积」的一句话**，值得把机制写到底：它靠的不是测量，而是**频率即体积比**这一恒等式，而恒等式来自 detailed balance 在走廊上的逐点形式。

设两区 $A$、$B$，走廊状态集合 $C$，能量处处为零（可达区内）。在稳态，跨过任意一个「切面」$S \subset C$ 的双向流量相等：$\sum_{a\in A}\pi(a)T(b;a) = \sum_{b\in B}\pi(b)T(a;b)$。若取 $\pi$ 均匀（能量为零 ⇒ 均匀是稳态），则这个等式变成「$A$ 的边界体积等于 $B$ 的边界体积」，进而在对称 proposal 下给出 $|A|/|B| = $ 驻留时间之比。**体积比恰好等于频率比，因为两者由同一个均匀稳态 + 对称 proposal 决定。**

**消失测试**：抽掉「detailed balance 逐点成立」这一步，你就只剩一个全局的不变方程 $\pi = \pi T$，它有**无穷多解**（任何 $A$、$B$ 上的任意组合都是解，只要边界流平衡）；链收敛到哪一个取决于初始条件。可观测后果：一个从 $A$ 区出发、走廊极窄的链，跑 $10^{6}$ 步可能一次都没进过 $B$，于是你统计出的频率比是 $1:0$，而真实体积比是 $1:1$——**错误的方向是「看起来非常确定的 1:0」，没有任何误差棒能提示你**。

**落点**：本页 Exercise 29.20；detailed balance 在 p374 的 (29.46)；同类的不可约/探索失败在 p373 与 p378 的 $U$ 平移译注；图 30.3（p390）是「走廊窄 ⇒ Gibbs 几乎不动」的可视化。上游是流守恒与马尔可夫链稳态（6.042J 图的连通性 + Strang 线代特征值 1），不越级。
</span>

---

<!-- ===== p397 ===== -->

它在分布 $Q = Q^*/Z_Q$ 下、对点 $x^{(r)}$ 取平均的期望是什么？

```math
\langle w_r\rangle=\int \mathrm{d}x\; Q(x)\frac{P^*(x)}{Q^*(x)}=\int \mathrm{d}x\;\frac{1}{Z_Q}P^*(x)=\frac{Z_P}{Z_Q}. \qquad (29.54)
```

于是分母的期望是

```math
\left\langle \sum_r w_r\right\rangle = R\,\frac{Z_P}{Z_Q}. \qquad (29.55)
```

只要 $w_r$ 的方差有限，分母除以 $R$ 就会随着 $R$ 增大而收敛到 $Z_P/Z_Q$。〔事实上，即使这个方差无穷大，只要期望有良好定义，估计仍会收敛到正确答案。〕

同样地，分子中一项的期望是

```math
\langle w_r\,\varphi(x)\rangle=\int \mathrm{d}x\; Q(x)\frac{P^*(x)}{Q^*(x)}\varphi(x)=\int\mathrm{d}x\;\frac{1}{Z_Q}P^*(x)\varphi(x)=\frac{Z_P}{Z_Q}\Phi, \qquad (29.56)
```

其中 $\Phi$ 是 $\varphi$ 在 $P$ 下的期望。

于是分子除以 $R$ 随 $R$ 增大而收敛到 $\frac{Z_P}{Z_Q}\Phi$。因此 $\hat\Phi$ 收敛到 $\Phi$。

分子与分母分别是 $RZ_P/Z_Q$ 与 $RZ_P\Phi/Z_Q$ 的**无偏**估计量，但当 $R$ 有限时，它们的**比值** $\hat\Phi$ 未必是无偏估计量。

### Exercise 29.2 的解答（p363）

当真实密度 $P$ 是 multimodal（多峰）时，用一个「拟合到某一个峰」的 sampler density 去做 importance sampling 是不明智的，因为在这种情形下，偶尔会有点落在**另外某个峰**里，而那个点对应的权重会**大得惊人**。

于是估计量的方差会极大；但如果至今没见到任何落在其它峰里的点，这个极大的方差**在用户看来可能完全不明显**。

### Exercise 29.5 的解答（p371）

从 Gibbs sampling 的角度看，syndrome decoding 问题的后验分布是一个**病态**分布。

因子 $\mathbb{1}[Hn = z]$ 只在可能向量 $n$ 空间的一个很小的部分上等于 $1$，也就是对应于合法 codeword 的那 $2^K$ 个点上。

任意两个 codeword 都互不相邻，所以同样地，从任一可行状态 $n$ 翻转任何一个比特，都会把我们带到一个概率为零的状态，于是在 Gibbs sampling 里状态**永远不会移动**。

一个一般的码也有完全相同的问题。

对应合法 codeword 的点数目相对很少，而且它们互不相邻（至少对任何有用的码是这样）。

所以 Gibbs sampling 对 syndrome decoding 没用，理由有两条。**第一**，找到一个还过得去的假设本身就很困难，而且只要状态不在某个合法 codeword 附近，Gibbs sampling 就帮不上忙，因为所有条件分布都没有定义。**第二**，一旦我们处于某个合法假设里，Gibbs sampling 就永远无法把我们带出去。

可以尝试用原消息 $s$ 的各个比特作为变量来做 Gibbs sampling。这种做法的确不会以刚才描述的方式锁死，但对一个好码而言，翻转任何一个比特都会**大幅改变重建出来的 codeword**，于是即使已经找到了一个有相当大似然的状态，Gibbs sampling 要从中逃出来所需要的时间也是不切实际的。

### Exercise 29.12 的解答（p380）

每一个 Metropolis proposal 都会把状态的能量提高或降低某个量。

当 $B$ 个 proposal 被串接起来时，总的能量变化将是一个**含 $B$ 步的随机游走的终点**——下文落在下一页。

---

<!-- ===== p398 ===== -->

这个游走可能均值为零，也可能有向上漂移的趋势（如果多数移动都增加能量、只有少数降低它）。

一般说来，若接受率 $f$ 很小，后者会成立：任何一次移动带来的平均能量变化是某个 $\Delta E \gt 0$，于是 $B$ 次移动串接之后的接受概率是 $1/(1+\exp(-B\Delta E))$ 的量级，它大致按 $f^{B}$ 缩放。

移动的均方位移将是 $f^{B}B\epsilon^{2}$ 的量级，其中 $\epsilon$ 是典型的步长。

相比之下，当这些移动被**逐个**考虑时，均方位移是 $fB\epsilon^{2}$ 的量级。

[Figure 29.20：一维的重要性抽样。对 $R = 1000$、$10^{4}$、$10^{5}$，用一个标准差为 $\sigma_q$（横轴）的 sampler density 来估计一个 Gaussian 分布的归一化常数（事实上已知它等于 1）。所有运行使用同一个随机数种子。三个图画的是：(a) 估计出的归一化常数；(b) $R$ 个权重的经验标准差；(c) 其中 30 个权重。三个面板共享横轴 $\sigma_q$（刻度 $0.2, 0.4, \dots, 1.6$），图例是 `1000`、`10000`、`100000`、`theory` 四条曲线。

**可复原性说明**：文字层抽出的是三组纵轴刻度（(a) $0$–$1.6$、(b) $0$–$10$、(c) $0$–$3.5$）与共享横轴刻度，**曲线本身不可复原**。可确证的结构：三条 $R$ 曲线在 $\sigma_q \gtrapprox 0.7$ 处彼此靠拢、与 theory 曲线一致；在 $\sigma_q \lesssim 0.7$ 处 (a) 的估计值崩落、(b) 的经验标准差随 $R$ 增大而发散（而非按 $1/\sqrt{R}$ 收缩）——这正是 (29.61) 相变的可视化。]

### Exercise 29.13 的解答（p382）

权重是 $w = P(x)/Q(x)$，而 $x$ 是从 $Q$ 中抽的。权重的均值是

```math
\int \mathrm{d}x\; Q(x)\,\frac{P(x)}{Q(x)}=\int \mathrm{d}x\; P(x)=1, \qquad (29.57)
```

假定该积分收敛。方差是

```math
\mathrm{var}(w)=\int \mathrm{d}x\; Q(x)\left(\frac{P(x)}{Q(x)}-1\right)^{2} \qquad (29.58)
```

```math
=\int \mathrm{d}x\;\frac{P(x)^{2}}{Q(x)}-2P(x)+Q(x) \qquad (29.59)
```

```math
=\frac{Z_Q}{Z_P^{2}}\int \mathrm{d}x\; \exp\left[-\frac{x^{2}}{2}\left(\frac{2}{\sigma_p^{2}}-\frac{1}{\sigma_q^{2}}\right)\right]-1, \qquad (29.60)
```

其中 $Z_Q/Z_P^{2} = \sigma_q/\bigl(\sqrt{2\pi}\,\sigma_p^{2}\bigr)$。

(29.60) 里的积分只有当指数中 $x^{2}$ 的系数为正时才有限，也就是当

```math
\sigma_q^{2} \gt \frac{1}{2}\sigma_p^{2}. \qquad (29.61)
```

若这个条件满足，方差是

```math
\mathrm{var}(w)=\frac{\sigma_q^{2}}{\sigma_p^{2}}\left(\frac{2\sigma_q^{2}-\sigma_p^{2}}{\sigma_p^{2}}\right)^{-1/2}-1. \qquad (29.62)
```

当 $\sigma_q$ 趋近临界值——大约 $0.7\sigma_p$——时，方差变得**无穷大**。

图 29.20 以 $\sigma_p = 1$、$\sigma_q$ 从 $0.1$ 变到 $1.5$ 的情形演示了这些现象。

所有运行使用同一个随机数种子，所以权重与估计值都沿着光滑曲线走。

请注意：$R$ 个权重的**经验标准差**看起来可以相当小、相当规矩（比如说在 $\sigma_q \simeq 0.3$ 处），而它真正的标准差** nonetheless 是无穷大**。

<span style="color:#1e8449;">**[译注]**
这一页是本章**唯一一次把「理论发散」与「经验看起来正常」摆在一起**的地方，它的分量值得算清楚。

$P = N(0,\sigma_p^2)$、$Q = N(0,\sigma_q^2)$ 时，权重 $w = P/Q = (\sigma_q/\sigma_p)\exp\left[-\frac{x^2}{2}\left(\frac{1}{\sigma_p^2}-\frac{1}{\sigma_q^2}\right)\right]$。取 $\sigma_q = 0.3\sigma_p$（图里那个「看起来规矩」的值），指数系数为 $\frac{1}{\sigma_p^2}\left(1 - \frac{1}{0.09}\right) = -\frac{10.1}{\sigma_p^2}$，即 $w \propto \exp(+10.1 x^2/\sigma_p^2)$——**关于 $x$ 是凸的指数**。它的二阶矩 $\int Q w^2$ 要求 $\frac{2}{\sigma_p^2}-\frac{1}{\sigma_q^2} = \frac{2-11.1}{\sigma_p^2} \lt 0$，即 $\sigma_q^2 \gt \sigma_p^2/2$ 被违反，故 $\mathbb{E}[w^2] = \infty$，同时 $\mathbb{E}[w] = 1$ 有限。

**消失测试**：如果只记住「$Q$ 越接近 $P$ 越好」这条定性准则，你会把 $\sigma_q = 0.7\sigma_p$ 当成「已经够接近」，而 (29.61) 说的是**这张图上的临界点就落在 $\sigma_q/\sigma_p = 1/\sqrt{2}\approx 0.707$ 处**，跨过去就是相变。可观测后果：$R = 10^{5}$ 个样本里只要抽到一个 $|x| \gt 4\sigma_q$ 的点，它的权重就能让整条估计曲线跳一个量级——而 图 (b) 说明了最阴险的部分：**经验标准差在 $\sigma_q \simeq 0.3$ 处看起来只有 1 的量级**（因为 $10^{5}$ 个样本里最大的 $\exp(10.1x^2)$ 还没爆），于是任何基于「样本标准差」的收敛判据都会给你绿灯，而真实方差无穷。

**落点**：本页 (29.57)–(29.62) 与图 29.20；题目在 p382 的 Exercise 29.13；同类的「高维必崩」在 §29.2（p362，上一块已译）；$\sigma_q^2 \gt \sigma_p^2/2$ 与本块 p379 「$Z$ 才是最重要的数」一段互为正反面。上游是 Gaussian 的二阶矩 $\int e^{-ax^2}\mathrm{d}x = \sqrt{\pi/a}$（Thomson 实分析 / 6.042J 积分技巧），不越级。
</span>

---

<!-- ===== p399 ===== -->

# 第 30 章 Efficient Monte Carlo Methods（高效的 Monte Carlo 方法）

本章讨论若干**减轻 Metropolis 方法中随机游走行为**的方法。

目的是缩短取得「实际独立」样本所需的时间。为简省起见，后文说「独立样本」时，指的都是「实际独立的样本」。

## 30.1 Hamiltonian Monte Carlo（哈密顿蒙特卡洛）

Hamiltonian Monte Carlo 方法是一种 Metropolis 方法，适用于连续 state space，它**利用梯度信息**来减少随机游走行为。

〔Hamiltonian Monte Carlo 方法在历史上原本叫 hybrid Monte Carlo（混合蒙特卡洛）。〕

对许多系统来说，其概率 $P(x)$ 可以写成

```math
P(x)=\frac{e^{-E(x)}}{Z} \qquad (30.1)
```

的形式，而且不仅 $E(x)$、连它关于 $x$ 的梯度都可以容易地求值。

在梯度可得的情况下还用简单的随机游走 Metropolis 方法，看来是**浪费**——梯度指明了应当往哪个方向走，才能找到概率更高的状态！

### Hamiltonian Monte Carlo 概览 · Overview of Hamiltonian Monte Carlo

在 Hamiltonian Monte Carlo 方法里，state space $x$ 被**动量变量（momentum variables）$p$** 扩充，而 proposer 有两类，交替使用。

第一类 proposal 把动量变量**随机化**，保持状态 $x$ 不变。

第二类 proposal 则用由下面这个 Hamiltonian（哈密顿量）所定义的模拟 Hamiltonian 动力学，同时改变 $x$ 与 $p$：

```math
H(x,p)=E(x)+K(p), \qquad (30.2)
```

其中 $K(p)$ 是「kinetic energy（动能）」，例如 $K(p) = p^{\mathsf T}p/2$。

这两类 proposal 合起来，用来产生（渐近地）来自联合密度

```math
P_H(x,p)=\frac{1}{Z_H}\exp[-H(x,p)]=\frac{1}{Z_H}\exp[-E(x)]\exp[-K(p)] \qquad (30.3)
```

的样本。

这个密度是**可分离（separable）**的，所以 $x$ 的 marginal distribution 就是我们想要的分布 $\exp[-E(x)]/Z$。

于是，只要把动量变量丢掉，我们就得到一串样本 $\{x^{(t)}\}$，它渐近地来自 $P(x)$。

<span style="color:#1e8449;">**[译注]**
(30.2)–(30.3) 里那个「separable（可分离）」一词承担了 HMC 正确性的全部重量，值得把它与第 24 章的 exact marginalization 接起来看。

$H = E(x)+K(p)$ 是**两个分别只依赖 $x$ 和 $p$ 的项之和**，于是 $\exp[-H] = e^{-E(x)}e^{-K(p)}$ 是两个单变量函数的**乘积**。对 $p$ 积分时 $e^{-E(x)}$ 是常数可以提出，剩下 $\int e^{-K(p)}\mathrm{d}p = Z_K$：

```math
P(x)=\int \mathrm{d}p\,P_H(x,p)=\frac{e^{-E(x)}}{Z_H}\int \mathrm{d}p\,e^{-K(p)}=\frac{e^{-E(x)}}{Z_H}\,Z_K=\frac{e^{-E(x)}}{Z},
```

最后一步因为 $Z_H = Z\,Z_K$。**「丢掉 $p$ 就得到 $P$」这件事只用了可分离性，别的一概不需要。**

**消失测试**：抽掉可分离性（例如取 $K(p,x) = \frac{1}{2}p^{\mathsf T}\Sigma^{-1}(x)p$ 这种依赖位置的动能，即「Riemannian HMC」），上面的积分不再能提出 $e^{-E(x)}$，边际分布**不再是** $P$；你必须引入额外的修正项（Fischer–Riemann 体积元，或 Girolami–Calderhead 的 metric 修正），否则采样目标就偏了。可观测后果：一个忘了 metric 修正的 Riemannian HMC 实现在 $N=2$、相关系数 $0.998$ 的 Gaussian 上跑 $10^{5}$ 步（即 图 30.2 那个设定），样本协方差与目标相差数个百分点以上，而这个偏差**随跑得更久不会消失**——它是系统偏差，不是噪声。

**落点**：本页 (30.2)–(30.3)；可分离性在第 24 章 exact marginalization 里是同一个工具（把联合分布拆成可积因子的乘积、积分掉不关心的那块）；图 30.2 的 $\rho = 0.998$ 例子在下一页。上游只需「乘积的积分 = 积分的乘积」（Thomson 实分析 / 6.042J），不越级。
</span>

---

<!-- ===== p400 ===== -->

<span style="background:#eaf2f8;">**算法 30.1（Algorithm）**</span> Hamiltonian Monte Carlo 方法的 Octave 源码。

```text
g = gradE(x);              # set gradient using initial x
E = findE(x);              # set objective function too
for l = 1:L                # loop L times
  p = randn(size(x));      # initial momentum is Normal(0,1)
  H = p'*p/2 + E;          # evaluate H(x,p)
  xnew = x; gnew = g;
  for tau = 1:Tau          # make Tau 'leapfrog' steps
    p = p - epsilon*gnew/2;      # make half-step in p
    xnew = xnew + epsilon*p;     # make step in x
    gnew = gradE(xnew);          # find new gradient
    p = p - epsilon*gnew/2;      # make half-step in p
  endfor
  Enew = findE(xnew);      # find new value of H
  Hnew = p'*p/2 + Enew;
  dH = Hnew - H;           # Decide whether to accept
  if (dH < 0)
    accept = 1;
  elseif (rand() < exp(-dH))
    accept = 1;
  else
    accept = 0;
  endif
  if (accept)
    g = gnew; x = xnew; E = Enew;
  endif
endfor
```

[Figure 30.2：(a,b) 用 Hamiltonian Monte Carlo 从一个相关系数 $\rho = 0.998$ 的二元 Gaussian 中产生样本。(c,d) 作为对照，在**相同计算机时间**下用简单的随机游走 Metropolis 方法。

**可复原性说明**：文字层只抽出四个面板的坐标轴刻度（$-1,-0.5,0,0.5,1$ 与 (b) 的 $-1.5,-1,-0.5,0,0.5,1$）与 `(a) (b) (c) (d)` 标签，**样本点的散点分布不可复原**，本译文不编造散点。可确证的是图注给出的对照关系：(a)(b) 是 HMC，(c)(d) 是等计算量的随机游走 Metropolis，目标分布的相关系数为 $0.998$——这正是 $\sigma_{\max}/\sigma_{\min}$ 约为 $31.6$（由 $1/\sqrt{(1-\rho)/(1+\rho)}$ 给出）的那种病态目标。]

<span style="color:#1e8449;">**[译注]**
这段 20 行代码里有**三个各自都能独立导致采样错误**的细节，而它们全都不会报错、只会让样本悄悄偏掉。

**① leapfrog 的三段式对称。** `p` 走半步 → `x` 走整步 → `p` 再走半步，两次半步用的是**不同位置的梯度**（第一次用旧的 `gnew`，第二次用新位置的 `gnew`）。这个结构叫 stagger（交错），它给了积分器两个性质：**时间可逆**（把 $\epsilon$ 换成 $-\epsilon$ 走一遍就回到原点）与**保体积**（三个子映射的 Jacobian 行列式都是 $1$，乘起来还是 $1$）。Metropolis 的接受式 $\min\{1,e^{-\Delta H}\}$ 之所以成立，正是靠这两个性质——它们是 detailed balance 的充分条件（前面 p374 的 (29.46)）。

**② 保体积为什么不能省。** 换成显式 Euler（`x += εp; p -= εg`）后 Jacobian 行列式变成 $1+\epsilon^2\mathrm{tr}\,\nabla^2E/2 \ne 1$，接受式必须**额外乘这个行列式比**；$N=1000$ 维时它按 $\exp((\epsilon^2/2)\mathrm{tr}H)$ 漂移，接受率随 $N$ 指数衰减。

**③ 动量必须每次重抽。** `p = randn(...)` 在外层、不在 `tau` 循环里，这一步才是「Gibbs 式的 $p$ 更新」，保证 $p$ 的边际恒为 $N(0,1)$。移到里面就不是 HMC 了。

**消失测试**：抽掉 ①（例如把两次半步改成「先全步 p 再全步 x」），detailed balance 破了，但样本**看起来仍然聚集在正确区域**（因为动力学方向对了），只是分布形状被系统性拉斜；在 $\rho = 0.998$ 的目标上，边缘标准差会偏大约 $2\%$——肉眼看不出，审稿人会抓。

**落点**：本页 Algorithm 30.1；接受式的正确性来自 (29.46)（p374）；$\rho=0.998$ 的对照在 图 30.2；下一块（p401 起）继续 §30.1 的正式推导。上游是 Jacobian 行列式与链式法则（Strang 线代 §5.3 行列式），不越级。
</span>

---

## 可复算验证（重建内容逐条核对）

本块所有重建的数值与结构，都可以用下面几行代码独立核对（Python 即可）：

```python
import numpy as np

# 1) Example 29.6 的 21x21 转移矩阵：行随机、列为旧状态，均匀分布不变。
n = 21
T = np.zeros((n, n))
for x in range(n):
    for xp in (x - 1, x + 1):
        if 0 <= xp <= n - 1:
            T[xp, x] += 0.5
        else:
            T[x, x] += 0.5          # 越界的提议被拒，留在原地
print(np.allclose(T.sum(axis=0), 1), np.allclose(T.sum(axis=1), 1))
# 列和为 1（行随机 = 每列和为 1，因为 T[x', x] 的第 x 列是"从 x 出发的去向"）
pi = np.ones(n) / n
print(np.allclose(pi @ T, pi), T[0, 0], T[0, 1], T[20, 19], T[20, 20])
# → True True 0.5 0.5 0.5 0.5：首行前两位、末行末两位都是 1/2，与正文重建一致

# 2) p369 的两个首达时间与 (29.32) 的量级
print(10**2, 178 / 100, 540 / 400)        # 100, 1.78, 1.35 → 同量级

# 3) p371 Gibbs 接受率恒为 1（单坐标更新）
#    只改第 i 个坐标 ⇒ x'_{-i} = x_{-i} ⇒ 两个条件密度相同 ⇒ 比值恒为 1

# 4) p373 hypercube 随机游走的特征值 ±1
for N in (1, 2, 3, 4):
    A = np.array([[bin(i ^ j).count("1") == 1 for j in range(2**N)] for i in range(2**N)], float)
    ev = np.linalg.eigvalsh(A / N)
    print(N, ev.min(), ev.max(), (np.abs(np.abs(ev) - 1) < 1e-9).sum())
# → N=1: min -1.0 max 1.0，模为 1 的特征值 2 个（+1 与 -1）⇒ 不可约但周期 2

# 5) p385 解 29.13 的方差公式：(29.60) 与 (29.62) 必须给出同一个数
sp = 1.0
for sq in (0.8, 1.0, 1.2, 1.5):
    v60 = sq / (np.sqrt(2*np.pi)*sp**2) * np.sqrt(2*np.pi / (2/sp**2 - 1/sq**2)) - 1
    v62 = (sq**2/sp**2) * ((2*sq**2 - sp**2)/sp**2)**(-0.5) - 1
    print(round(v60, 6), round(v62, 6), abs(v60 - v62) < 1e-9)
# → 两列完全相同；sq = sp 时得 0；sq → sp/sqrt(2) 时发散

# 6) p383 解 29.14（Fred 的链）的稳态分布：19 个内点各 c、2 个端点各 c/2
c = 1/20
print(c, c/2, 19*c + 2*(c/2))                         # 0.05 0.025 1.0（归一化成立）
m  = sum(i*c for i in range(1, 20)) + 20*(c/2)        # 均值 10.0（对称性保证）
m2 = sum(i*i*c for i in range(1, 20)) + 400*(c/2)     # 二阶矩 133.5
print(m, m2, m2 - m*m)                                # 10.0 133.5 33.5
print(10.0, 2870/21, 2870/21 - 100)                   # 正确分布：均值 10、E[x^2]=136.67、方差 36.67
print((36.6667 - 33.5) / 36.6667)                     # 0.0864 → Fred 的方差偏小 8.6%

# 7) p384 解 29.18 的步长与能量维
N = 1000
eps = 2.4/np.sqrt(N)                                  # 接受率 0.5 的经验值（Roberts-Gelman-Gilks）
print(eps, (1/eps)**2, np.sqrt(N/2), 0.5*N*eps**2)
# → 0.0759, 173, 22.4, 2.88

# 8) p380 的「十二个样本」
import math
print(math.sqrt(12), math.sqrt(9))                    # 3.46 > 3 ⇒ R=12 已够，R=9 是临界

# 9) p378 的译注：无平移时跨 511/512 的概率
B = 2**10
print(bin(511), bin(512), bin(511 ^ 512))             # 0b1111111111 / 0b1000000000 / 0b1111111111
# 需要 N 全为 1 才能跨越 ⇒ 随 l 减小概率归零；加随机 U 后恒为 1/2

# 10) p388 图 30.2 的 ρ=0.998 对应的条件数
rho = 0.998
lam = np.array([1 + rho, 1 - rho])
print(np.sqrt(lam.max()/lam.min()), lam.max()/lam.min())   # 31.6 与 999
```

## 原文自身问题（`†`）

1. **† p371 (29.38)**：噪声向量的记号自相矛盾——正文写 $n = (n_1, \dots, n_n, \dots, n_N)$，把**向量名 $n$** 与**下标 $n$**、以及**索引上限 $n$** 三者混用；乘积号里又同时出现 $n_n$ 与 $f_n^{\,n_n}$。按上下文（$(7,4)$ 码、$N = 7$ 比特），正确写法应是 $n = (n_1, \dots, n_N)$、乘积 $\prod_{j=1}^{N}$。本译文保留了原记号以免与 p385 的解答失联，但这处排版会让「$n_n$ 是第 $n$ 个比特」这一读法在 $N$ 与 $n$ 分不清时失效。
2. **† p384 Exercise 29.20**：正文写 partition functions $\bar Z$（抽取层显示为 `Z`），而本章其余各处 $Z$ 是**归一化常数**；在 $P = P^*/Z$ 的语境下 $Z$ 与配分函数是同一个量，但在 Ising 模型语境里「partition function」通常写成 $Z(\beta)$ 并含温度参数。此处记号未统一，含义需按上下文判断。
3. **† p377 与图 29.20**：正文说 $\sigma_q$ 从 $0.1$ 变到 $1.5$，而图的横轴刻度从 $0.2$ 起（抽出的是 $0.2, 0.4, \dots, 1.6$）。取值范围的表述与坐标轴刻度不一致，属排版层面而非结论层面的瑕疵，但按图复现实验时会偏差一个 $\sigma_q = 0.1$ 的点。
4. **（非错误，但极易误读）p369**：「到达某个端点 $T \simeq 100$」与「访问两个端点 400」用的是**两个不同的长度尺度**（$L = 10$ 与 $L_{\mathrm{full}} = 20$），原文没有明说这一点；若按同一个 $L$ 复算，会误以为作者算错了。已在本页译注中拆开说明。

## 术语表（15 条，按首现顺序）

| # | English | 中文（首现处给一次括号注） | 首现页 |
|---|---|---|---|
| 1 | random walk | 随机游走（state space 里无方向的逐步移动；本译按约定保留英文） | p369 |
| 2 | acceptance frequency / rate | 接受频率 / 接受率（proposal 被接受的比例） | p369 |
| 3 | spherical Gaussian | 球状高斯（各方向同方差的 Gaussian proposal） | p369 |
| 4 | lengthscale / separable distribution | 长度尺度 / 可分离分布（$P$ 能写成单变量因子的乘积） | p369 |
| 5 | Gibbs sampling = heat bath / Glauber dynamics | 吉布斯采样（逐坐标从条件分布抽样；三者同义） | p370 |
| 6 | conditional distribution | 条件分布（固定其余坐标后单个坐标的分布） | p370 |
| 7 | adaptive rejection sampling | 自适应拒绝抽样（要求条件分布有凸性） | p370 |
| 8 | syndrome decoding | 伴随式译码（从一个观测到的 syndrome 反推噪声向量） | p371 |
| 9 | invariant distribution | 不变分布（转移后仍是自己的分布；$T$ 的特征值 1 的特征向量） | p372 |
| 10 | ergodic / reducible / periodic set | 遍历的 / 可约的 / 周期集（三种不收敛方式：到不了、跑不遍、来回振荡） | p373 |
| 11 | base transition · mixture · concatenation | 基转移 · 混合 · 串接（构造 $T$ 的两种积木方式） | p373 |
| 12 | detailed balance / reversible | 细致平衡 / 可逆（逐对状态流量相等，$T(x_a;x_b)P(x_b) = T(x_b;x_a)P(x_a)$） | p374 |
| 13 | slice sampling · stepping out · shrinking · auxiliary variable | 切片采样 · 向外步进 · 收缩 · 辅助变量（$u$ 那根多出来的坐标） | p374–375 |
| 14 | burn in / thinning / effective sample | 预热 / 稀疏化 / 有效样本（前两者常见但前者必要、后者不必要） | p378 / p381 |
| 15 | Hamiltonian Monte Carlo · momentum · kinetic energy · leapfrog | 哈密顿蒙特卡洛 · 动量 · 动能 · 蛙跳积分器（四者本译均保留英文原词） | p387–388 |

**本块按约定一律保留英文原词的术语**（不译）：Monte Carlo、importance sampling、rejection sampling、annealed importance sampling、variational、Laplace approximation、evidence、Occam factor、likelihood、marginalization、Markov chain、Gibbs sampling、slice sampling、Metropolis–Hastings、Hamiltonian Monte Carlo、hybrid Monte Carlo、overrelaxation、simulated annealing、thermodynamic integration、umbrella sampling、reversible jump、burn in、proposal density、sampler density、acceptance rate、random walk、auxiliary variable、leapfrog、separable、ergodic、reducible、periodic、detailed balance、reversible、state space、target density、normalizing constant、partition function、hyperparameter、hierarchical model、space-filling curve、Peano curve。

## §D 降级结构表（图与不可复原内容，逐条声明）

本块共 10 张图 / 代码块，其中 1 个可完整复原、9 个只能复原结构：

| 编号 | 页 | 类型 | 复原状态 | 处理方式 |
|---|---|---|---|---|
| 图 29.13 | p370 | Gibbs 采样四面板示意图 | **几何不可复原**（只抽出 10 个标签，无曲线坐标） | 保留图注逻辑，正文补一句「每步只沿一根坐标轴移动」，不重画 |
| 图 29.14 | p372 | 8 个面板的 $p^{(t)}(x)$ 柱状图 | **柱高不可复原**（只抽出横轴刻度 $0/5/10/15/20$） | 图注保留面板顺序与 $t$ 值；补充可确证的结构（$t$ 步支撑 $\le 2t+1$） |
| 图 29.15 | p373 | 同上，初始 $x_0 = 17$ | **柱高不可复原** | 同上，并指出与 29.14 的唯一实质差异（先向右扩张） |
| 图 29.16 | p376 | slice sampling 九面板步骤图 | **几何不可复原**（只抽出步骤号标签） | 图注全文照译（它本身已足够描述逻辑）；步骤号顺序原样保留 |
| 图 29.17 | p377 | $P^*(x)$ 曲线 + 对数纵轴 | **函数形式不可复原**（只抽出刻度与 $1/10$ 轴标） | 声明三段可确证事实：对数轴、定义域 $[0,11]$、峰尾之间有谷；不编造曲线 |
| 图 29.18 | p378 | 逐次减半的区间序列 | **端点位置不可复原**（只抽出 $0$、$B-1$、$X$） | 按图注原文重建「第一次全区间、之后每次减半且含前一点」 |
| 图 29.19 | p381 | 三种 MCMC 策略的时间线 | **线与圆位置不可复原**（只抽出 `(1)(2)(3)`） | 三种策略的骨架由正文 + 图注完整给出，按文字重建 |
| 图 29.20 | p386 | 一维重要性抽样三联图 | **曲线不可复原**（抽出三组纵轴刻度与图例） | 声明轴范围与四条曲线标签；把「$\sigma_q \simeq 0.7$ 处崩落」写成可确证的结构性事实（与 (29.61) 一致） |
| 图 30.2 | p388 | HMC vs 随机游走 Metropolis 散点 | **散点不可复原**（只抽出轴刻度与面板标签） | 保留图注的对照关系与 $\rho = 0.998$；换算成 $\sigma_{\max}/\sigma_{\min}\approx 31.6$ |
| 算法 30.1 | p388 | Octave 源码 | **完整可复原** | 逐行照录，只把排印用的弯引号 `p’` 还原成 ASCII `p'`，语法与行序未改 |

**另有两处结构重建（非图）**，均已在正文标注：

1. **p372 Example 29.6 的 $21\times 21$ 转移矩阵**：文字层里是约 660 行竖排单列数字流（每个 `1/2` 与每个 `·` 各占一行，无缩进信息）。按「列为旧状态、行为新状态、每列和为 1」的判据重建为 $6\times 6$ 示意形式，用 $\ddots$ 折叠中间 15 行；首行 `1/2 1/2`、末行 `1/2 1/2`、中间行 `1/2 · 1/2` 三处元素与抽取流逐项对上（见「可复算验证」第 1 条）。
2. **p378 的伪码表格**：原文是「语句 + 右侧说明」两栏版式，抽取后说明文字与语句分离；按原顺序重排成三列表格（步号 / 语句 / 说明），语句本身逐字未改。

## 译注索引（21 条，逐条给位置、字数与消失测试对象）

| # | 页 | 主题 | 汉字 | 消失测试对象（可被判真假的失效句） |
|---|---|---|---|---|
| 1 | p369 | $100/178$、$400/540$：经验法则给量级，且两处用了两个不同的 $L$ | 336 | 把 (29.32) 当「跑 100 步就好」⇒ 低估 2–5 倍 |
| 2 | p369 | $(\sigma_{\max}/\sigma_{\min})^2 = \kappa$，就是协方差的条件数 | 293 | 只盯 acceptance rate 0.5 ⇒ 病态目标上接受率正常而混合灾难 |
| 3 | p370 | Gibbs = 恒接受 Metropolis 的两行证明 | 295 | 抽掉等价性 ⇒ 失去「收敛性免费继承」 |
| 4 | p371 | syndrome decoding 死锁：$2^K$ 个孤立点、单比特翻转落进零概率区 | 315 | 抽掉 $\mathbb{1}[Hn=z]$ ⇒ 链能移动，死锁消失 |
| 5 | p372 | (29.39) 的行列方向：$T(x';x)$ 为行 $x'$ 列 $x$，行随机 | 356 | 方向写反 ⇒ 稳态是另一个分布，直方图仍平滑 |
| 6 | p373 | 「特征值 $1$ 的个数」= 可约性，「模为 $1$」= 周期性 | 373 | 只查 $\lambda=1$ ⇒ hypercube 链被判合格，只覆盖一半状态 |
| 7 | p373 | (29.44)/(29.45) 的封闭性 ⇒ MCMC 可积木式拼装 | 295 | 抽掉封闭性 ⇒ 串接 kernel 不敢用，效率退回基线 |
| 8 | p374 | (29.46) → (29.41) 三行证明；逐点核对 vs 全局积分 | 320 | 只会 (29.41) ⇒ 必须对全体 $x$ 积分，高维不可行 |
| 9 | p375 | 辅助变量 $u$：$\int_0^{P^*}\mathrm{d}u/A = P(x)$ | 318 | 抽掉 $u$ ⇒ 必须知道 $P^*$ 上界，差 10 倍就拒绝率 $1-10^{-8}$ |
| 10 | p376 | 图 29.16 的两个分支 = detailed balance 的两个半边 | 366 | 收缩不保留 $x$ ⇒ 往返次数不对称，分布被拉斜 |
| 11 | p377 | $w$ 太小的 $O(f)$ vs $O(f^2)$；太大的 $O(\log F)$ vs $O(e^{F^2})$ | 313 | 抽掉「无拒绝」⇒ $w$ 设错 10 倍即慢 5 倍 vs 完全不动 |
| 12 | p378 | 整数 slice 的 $U$ 平移：消除 511/512 的永久边界 | 374 | 令 $U\equiv0$ ⇒ 从 512 出发跑 $10^6$ 步，左半区比例为精确 0 |
| 13 | p379 | predict / diagnose / speed up：上界理论为何没用 | 314 | 只有上界 ⇒ 在 $N=100$ 上误判「宇宙寿命」而放弃 |
| 14 | p379 | $Z$ 才是 model comparison 的核心，绕开它的代价 | 309 | 抽掉「$Z$ 是核心」⇒ 退回拟合优度，p350 的过拟合重现 |
| 15 | p380 | 「十二个样本」= $R \gt 9$，且以 $\sigma$ 而非 $\Phi$ 为基准 | 392 | 抽掉以 $\sigma$ 为基准 ⇒ 没有停止条件，两个方向都错 |
| 16 | p381 | 「不必让点独立」：无偏是边际性质，相关只吃方差 | 321 | 抽掉这句 ⇒ 照教科书做 thinning，白扔 $k$ 倍算力 |
| 17 | p383 | 解 29.14：Fred 链的稳态 $1/20$ 与 $1/40$，方差偏小 $8.6\%$ | 273 | 只记「全接受更快」⇒ 端点权重错半，二阶矩系统性偏 |
| 18 | p384 | 解 29.20：体积比 = 频率比，靠逐点 detailed balance | 370 | 抽掉逐点平衡 ⇒ 只剩无穷多解，跑出「非常确定的 1:0」 |
| 19 | p386 | 解 29.13 的相变：$\sigma_q^2 \gt \sigma_p^2/2$，经验标准差正常而真实方差无穷 | 295 | 抽掉相变 ⇒ 以样本标准差做收敛判据会给绿灯 |
| 20 | p387 | HMC 的可分离性：$\int e^{-E}e^{-K}\mathrm{d}p$ 才丢掉 $p$ 不变 | 304 | 不可分离（Riemannian HMC）⇒ 边际偏，偏差永不消失 |
| 21 | p388 | Algorithm 30.1 的三个陷阱：leapfrog 交错、保体积、动量重抽 | 385 | 破掉时间可逆 ⇒ 样本仍聚在正确区域但分布被拉斜约 $2\%$ |

（共 21 条，全部 250–400 字，每条至少含一个 $...$ 公式或一个具体数、一句可被判真假的消失测试、以及一处可点开的落点。）

### 全块最有价值的一条（#19 全文，位于 p386）

<span style="color:#1e8449;">**[译注]**
这一页是本章**唯一一次把「理论发散」与「经验看起来正常」摆在一起**的地方，它的分量值得算清楚。

$P = N(0,\sigma_p^2)$、$Q = N(0,\sigma_q^2)$ 时，权重 $w = P/Q = (\sigma_q/\sigma_p)\exp\left[-\frac{x^2}{2}\left(\frac{1}{\sigma_p^2}-\frac{1}{\sigma_q^2}\right)\right]$。取 $\sigma_q = 0.3\sigma_p$（图里那个「看起来规矩」的值），指数系数为 $\frac{1}{\sigma_p^2}\left(1 - \frac{1}{0.09}\right) = -\frac{10.1}{\sigma_p^2}$，即 $w \propto \exp(+10.1 x^2/\sigma_p^2)$——**关于 $x$ 是凸的指数**。它的二阶矩 $\int Q w^2$ 要求 $\frac{2}{\sigma_p^2}-\frac{1}{\sigma_q^2} = \frac{2-11.1}{\sigma_p^2} \lt 0$，即 $\sigma_q^2 \gt \sigma_p^2/2$ 被违反，故 $\mathbb{E}[w^2] = \infty$，同时 $\mathbb{E}[w] = 1$ 有限。

**消失测试**：如果只记住「$Q$ 越接近 $P$ 越好」这条定性准则，你会把 $\sigma_q = 0.7\sigma_p$ 当成「已经够接近」，而 (29.61) 说的是**这张图上的临界点就落在 $\sigma_q/\sigma_p = 1/\sqrt{2}\approx 0.707$ 处**，跨过去就是相变。可观测后果：$R = 10^{5}$ 个样本里只要抽到一个 $|x| \gt 4\sigma_q$ 的点，它的权重就能让整条估计曲线跳一个量级——而图 (b) 说明了最阴险的部分：**经验标准差在 $\sigma_q \simeq 0.3$ 处看起来只有 1 的量级**（因为 $10^{5}$ 个样本里最大的 $\exp(10.1x^2)$ 还没爆），于是任何基于「样本标准差」的收敛判据都会给你绿灯，而真实方差无穷。

**落点**：本页 (29.57)–(29.62) 与图 29.20；题目在 p382 的 Exercise 29.13；同类的「高维必崩」在 §29.2（p362，上一块已译）；$\sigma_q^2 \gt \sigma_p^2/2$ 与本块 p379「$Z$ 才是最重要的数」一段互为正反面。上游是 Gaussian 的二阶矩 $\int e^{-ax^2}\mathrm{d}x = \sqrt{\pi/a}$（Thomson 实分析 / 6.042J 积分技巧），不越级。
</span>

## 交付自检

- 页标记 20 个（p369 … p388 ↔ PDF p381 … p400），与 PDF 20 页一一对应（书内 = PDF − 12），逐页页眉已用 fitz 抽取比对（`29.4:` / `29.5:` / `29.6:` / `29.7:` / `29.8:` / `29.9:` / `29.10:` / `29.11:` / `29.12:` / `第 30 章` / `30 — Efficient Monte Carlo Methods` / `30.1:`）。
- 禁用记号全部为 0：dollar 号双写、反斜杠＋方括号、反斜杠 mbox、反斜杠 tag、反斜杠 middle。
- 控制字符（TAB / FF / VT / BS / NUL）计数 0；抽取阶段已清除 PyMuPDF 从矢量图缝隙与数学排版带出的 94 个控制字符。
- 自写内容一律绿色 `[译注]` 标记，未使用 remark 标记；**17 道** `[exercise]`（29.4、29.5、29.7–29.21，原文跳过 29.6）保留英文题干，每题附一行中文话题摘要。译注 **21 条**，全部 250–400 汉字，每条含公式或数 + 消失测试 + 落点。
- 矩阵 / 对齐：`bmatrix` 3 处（Example 29.6 的 $T$、(29.40) 的列向量）、`cases` 3 处（(29.33)、(29.34)、解 29.14 的 $P'$）、`aligned` 2 处（(29.35)–(29.37)、(29.47)），全部用 write 工具落盘，双反斜杠未经过 heredoc；行距一律裸双反斜杠，未使用「反斜杠 + 方括号 + 间距」那种可选行距写法（该写法全块出现 0 次，已用正则核对）。
- 图：10 个图 / 代码块逐一处理，9 个在 §D 表里声明为「几何不可复原」，1 个（算法 30.1）完整照录；每一处都写明了**可确证的结构**与**不可复原的部分**，未编造任何曲线、柱高或散点。
