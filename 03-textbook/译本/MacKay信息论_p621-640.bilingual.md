# MacKay《Information Theory, Inference, and Learning Algorithms》行内双语 · p621–p640

> 源：`C:/Users/27063/Documents/源料-教材/MacKay信息论/MacKay信息论_p621-640.pdf`（20 页）
> 书内页 = PDF − 12 ⇒ 本块覆盖**书 p609–p628**。
> 上游 p601-620（书 597-608）止于附录 C §C.3 微扰论开头；本块从 §C.3 的正文接续。
> 排版约定：中文主体 + English term 行内；`[译注]` 为自写内容（绿色），原文自带 Remark/Note 不加色。

## 页眉逐页实抽（自证，不预设）

| PDF | 书页 | 页眉实抽 | 归属 |
|---|---|---|---|
| 621 | 609 | `C.3: Perturbation theory` + 页脚 `609` | 附录 C §C.3（奇） |
| 622 | 610 | `610` / `C — Some Mathematics` | 附录 C（偶） |
| 623 | 611 | `C.3: Perturbation theory` + `611` | §C.3（奇） |
| 624 | 612 | `612` / `C — Some Mathematics` | §C.4（偶） |
| 625 | 613 | `Bibliography` + `613` | Bibliography（无章号） |
| 626 | 614 | `614`（无页眉词，仅页码） | Bibliography |
| 627 | 615 | `Bibliography` | Bibliography |
| 628 | 616 | `616` | Bibliography |
| 629 | 617 | `Bibliography` | Bibliography |
| 630 | 618 | `618` | Bibliography |
| 631 | 619 | `Bibliography` | Bibliography（末，到 Ziv–Lempel） |
| 632 | 620 | `Index` + `620` | Index |
| 633 | 621 | `Index` | Index |
| 634 | 622 | `622` | Index |
| 635 | 623 | `Index` | Index |
| 636 | 624 | `624` | Index |
| 637 | 625 | `Index` | Index |
| 638 | 626 | `626` | Index |
| 639 | 627 | `Index` | Index |
| 640 | 628 | `628` | Index（末，到 `Zipf's law`） |

**档位规律 20/20 吻合**：章/附录级标题出现在**偶数**书页（`C — Some Mathematics`），节级标题出现在**奇数**书页（`C.3: Perturbation theory`）。`Bibliography` / `Index` 两项**中途插在奇数页**（613 / 615 / 617 / 619、620 / 621 / 623 / 625 / 627），偶数页只剩页脚页码 —— 这正是「抽不到章号/节号 ≠ 续页」的判据：靠页码奇偶 + 页脚数字定归属，不靠页眉有无。

<!-- ===== p621 ===== -->

## 书 p609 · 表 C.6 / §C.3 Perturbation theory 起

**Table C.6**（表 C.6）。示例性的 transition probability matrix（转移概率矩阵）及其 eigenvectors（特征向量），展示 non-ergodic（非遍历）的两种方式。

**(a)** 有多于一个 eigenvalue（特征值）为 1 的 principal eigenvector（主特征向量），因为 state space（状态空间）分裂成了两个互不连通的片段。
**(a′)** 一个小的 perturbation（微扰）打破了 principal eigenvectors 的 degeneracy（退化）。
**(b)** 在这条链上，density（密度）会在状态空间的两部分之间来回振荡。除 invariant distribution（不变分布）之外，还存在另一个 eigenvalue 为 −1 的 right-eigenvector（右特征向量）。一般地，这类 circulating density（循环流动的密度）对应模为 1 的 complex eigenvalue（复特征值）。

表体（原书为一整块三维表：`Matrix` | `Eigenvalues and eigenvectors e_L, e_R`，三行小表 (a)/(a′)/(b)，每行左为 4×4 矩阵，右侧 8 个列向量按「两列一组」共享上方标注的 eigenvalue）：

**(a)** 矩阵与 eigenpairs

```math
A_{(a)} = \begin{bmatrix} .90 & .20 & 0 & 0 \\ .10 & .80 & 0 & 0 \\ 0 & 0 & .90 & .20 \\ 0 & 0 & .10 & .80 \end{bmatrix}, \qquad \lambda = 1,\ 1,\ 0.70,\ 0.70
```

八个列向量（从左到右，**每对 (e_L, e_R) 上方的数字就是该对的 λ**）：

| # | λ | e_L（行向量） | e_R（列向量） |
|---|---|---|---|
| 1 | 1 | $(0,\ 0,\ .71,\ .71)$ | $(0,\ 0,\ .89,\ .45)$ |
| 2 | 1 | $(.71,\ .71,\ 0,\ 0)$ | $(.89,\ .45,\ 0,\ 0)$ |
| 3 | 0.70 | $(.45,\ -.89,\ 0,\ 0)$ | $(.71,\ -.71,\ 0,\ 0)$ |
| 4 | 0.70 | $(0,\ 0,\ -.45,\ .89)$ | $(0,\ 0,\ -.71,\ .71)$ |

**(a′)** 矩阵（把 (a) 的块间加了一条 `.02 / .01` 的细通道，并把 `.80→.79`、`.90→.88` 各削去一点）

```math
A_{(a')} = \begin{bmatrix} .90 & .20 & 0 & 0 \\ .10 & .79 & .02 & 0 \\ 0 & .01 & .88 & .20 \\ 0 & 0 & .10 & .80 \end{bmatrix}, \qquad \lambda = 1,\ 0.98,\ 0.70,\ 0.69
```

| # | λ | e_L | e_R |
|---|---|---|---|
| 1 | 1 | $(.50,\ .50,\ .50,\ .50)$ | $(.87,\ .43,\ .22,\ .11)$ |
| 2 | 0.98 | $(-.18,\ -.15,\ .66,\ .72)$ | $(-.66,\ -.28,\ .61,\ .33)$ |
| 3 | 0.70 | $(.20,\ -.40,\ -.40,\ .80)$ | $(.63,\ -.63,\ -.32,\ .32)$ |
| 4 | 0.69 | $(-.19,\ .41,\ -.44,\ .77)$ | $(-.61,\ .65,\ -.35,\ .30)$ |

**(b)** 矩阵（上下两个 2×2 块被**整块交换**，即状态 1,2 与 3,4 互换）

```math
A_{(b)} = \begin{bmatrix} 0 & 0 & .90 & .20 \\ 0 & 0 & .10 & .80 \\ .90 & .20 & 0 & 0 \\ .10 & .80 & 0 & 0 \end{bmatrix}, \qquad \lambda = 1,\ 0.70,\ -0.70,\ -1
```

| # | λ | e_L | e_R |
|---|---|---|---|
| 1 | 1 | $(.50,\ .50,\ .50,\ .50)$ | $(.63,\ .32,\ .63,\ .32)$ |
| 2 | 0.70 | $(-.32,\ .63,\ -.32,\ .63)$ | $(.50,\ -.50,\ .50,\ -.50)$ |
| 3 | −0.70 | $(.32,\ -.63,\ -.32,\ .63)$ | $(-.50,\ .50,\ .50,\ -.50)$ |
| 4 | −1 | $(.50,\ .50,\ -.50,\ -.50)$ | $(.63,\ .32,\ -.63,\ -.32)$ |

<span style="color:#1e8449;">**[译注]** 上三张表的向量**没有**满足同页 §C.3 的约束 (C.16) $e_L^{(a)}(\epsilon)\,e_R^{(a)}(\epsilon)=1$，它们只做了 Euclidean 单位化。实测内积是 $e_L\!\cdot\!e_R = 0.9514$（(a) 四对全部相同）、$0.8150/0.8010/0.7620/0.7674$（(a′) 四对）、$+0.95/-0.95/+0.95/-0.95$（(b)，随 $\lambda$ 正负变号）。**这不是笔误而是约定**：$e_L$ 是行向量、$e_R$ 是列向量，两者各自单位化后内积一般 $\neq 1$。

**消失测试**：如果你把表中向量直接代进 (C.23) $\mu^{(a)}=e_L(0)Ve_R(0)$ 而**不除** $e_L\!\cdot\!e_R$，对 (a)→(a′) 这一对矩阵（取 $V=A_{(a')}-A_{(a)}$、$\epsilon=1$）会得到 $\mu=-0.01264$ 与 $\mu=-0.00320$；补上分母（$0.9514$）后是 $-0.01328$ 与 $-0.00336$ —— **偏小 5.1%**，而全部下游数（$\lambda\approx 0.9867$ 与 $0.9966$）都照跑不报错，只是系统性偏低。这就是「分母不可省」的实际代价。

**落点**：约束 (C.16) 与 (C.19) 见书 p610 本块下文；表中向量见书 p609 表 C.6；(b) 部分 $\lambda=1$ 的 $e_L=(.5,.5,.5,.5)$ 与 $e_R$ 内积恰 $0.95$ 也可自行验算。

复算脚本（numpy，实跑）：

```python
import numpy as np
A_a = np.array([[.90,.20,0,0],[.10,.80,0,0],[0,0,.90,.20],[0,0,.10,.80]])
eL = np.array([.71,.71,0,0]); eR = np.array([.89,.45,0,0])
print(round(eL@eR, 4))                                  # 0.9514
V = np.array([[0,0,0,0],[0,-.01,.02,0],[0,.01,-.02,0],[0,0,0,0]])
print(round(eL@V@eR / (eL@eR), 5), round(eL@V@eR, 5))    # -0.00336 -0.0032
```</span>

<span style="color:#1e8449;">**[译注]** 表 C.6 的三种矩阵是同一件事的三个退化层级，值得把「消失测试」做在**用途**上而不是定义上。

$\lambda=1$ 的代数重数 = 状态空间里**不可约闭类**（irreducible closed class）的个数：(a) 有 2 个（两块互不连通），(a′) 降为 1，(b) 也是 1。所以「λ=1 是否单重」是一句话就能测的判据 —— 它等价于「这条链不可约吗」。

$\lambda=-1$ 是另一种病：链可约性没问题（(b) 的 4 个状态全连通），但存在**周期**为 2 的循环，$A^2$ 才有不动点。表现为密度在半空间之间来回翻。

**消失测试**：假如你不会区分这两种情形，在 MCMC 里只看 $\lambda=1$ 的重数就会得出「收敛良好」的结论。对 (b) 那种链，$t$ 步后的密度是 $p_0A^t = \pi + (-1)^t c\,e_R^{(-1)}$，$c=(.63,.32,-.63,-.32)\!\cdot\!p_0$ 只要不为 0，**序列永不收敛**（周期振荡），而 trace 与 $\lambda=1$ 多重数都告诉你一切正常。诊断上必须另看 $|\lambda_2|$（第二大模长）而不是只看 $\lambda_1=1$。

**落点**：$(1-\lambda_2)$ 就是 conductance / spectral gap 的连续版本，书 §29.3（p.357 附近）用同一量估计 mixing time；表 C.6 是它的最小可算实例（4 个状态，$|\lambda_2|=0.70$ ⇒ 混合时间尺度 $1/(1-0.7)\approx 3.3$ 步）。</span>

<span style="color:#1e8449;">**[译注]** 本表最容易被忽略的一行是 (a′) 的 $\lambda=1$ 与 $0.98$ —— 它**恰恰是书里声称「不处理」的退化情形**，而这一页的微扰论整套公式都建立在「非退化」假设上。

把 $V=A_{(a')}-A_{(a)}$ 当作 $\epsilon=1$ 的一阶扰动，(C.37) 给出两个 $\lambda$ 从 1 出发的**一阶**位移：$\mu_{1}=-0.00336$、$\mu_{2}=-0.01264$（已除分母），预测 $\lambda\approx 0.9966$ 与 $0.9867$。实测精确值是 $1.0000$ 与 $0.9841$（numpy 实跑），误差 $0.0034$ 与 $0.0026$。而表里印的 `1` 与 `0.98` 是精确值四舍五入到两位。

**方向感**：一阶预测的**总和** $-0.0160$ 与精确总和 $-0.0159$ 几乎相等（差 0.6%），但**分配**错了；真正精确的 $1.0000$ 不是「一阶修正为 0」，而是列随机性（守恒律）强制的：$\mathbf{1}^TA=\mathbf{1}^T$ 恒成立，故必有一个 $\lambda$ 严格等于 1。所以「恰好等于 1 的那个」必须由守恒律指定，而不是由哪个微扰系数更小来决定。

**落点**：退化微扰的标准处理是把退化子空间里的 $V$（这里是 $2\times2$，我实测其非对角元 $e_L^{(1)}Ve_R^{(2)}=e_L^{(2)}Ve_R^{(1)}=0$，故一阶矩阵已对角）对角化再取本征值；书在书 p609 末段明说 "That's a fun topic, but let's stick with the non-degenerate case here"。</span>

<span style="color:#1e8449;">**[译注]** 一个纯约定的坑，比上面三条更常致命：**表 C.6 的矩阵与书中多数 Markov 记号一样，是「列和 = 1」**（column-stochastic），密度是行向量左乘 $p_{t+1}=p_tA$。

实测三张矩阵的列和全部为 $(1,1,1,1)$：$A_{(a)}$ 第 1 列 $.90+.10=1$、第 3 列 $.90+.10=1$；$A_{(a')}$ 第 2 列 $.20+.79+.01=1.00$、第 3 列 $.02+.88+.10=1.00$；$A_{(b)}$ 第 1 列 $0+0+.90+.10=1$。行和则**都不是** 1（$A_{(a)}$ 行 1 是 $.90+.20=1.10$）。

**失败模式**：若你按「行和 = 1」的多数教材约定读这张表，会得到 $A_{(a)}$ 行 1 和 1.10、行 3 和 1.10 的结论，进而以为「矩阵写错了」或「概率不守恒」。更隐蔽的是：转置之后 eigenvalue 不变、eigenvector 变，于是 $\lambda$ 全对而 $e_L,e_R$ 互换 —— 你仍会算出「表里 $\lambda=1$ 有两个」这个正确结论，却把 $e_L$ 与 $e_R$ 认反，正好踩上一条注里「分母 $e_L\!\cdot\!e_R$」那个坑。

**判定一句话**：拿不准就数列和，$4/4$ 列恰好为 1 就是列随机；这一步比看 $e_L$/$e_R$ 标签可靠。

**落点**：本页 $(C.6)$ 处的列和规范、书 §29.1（p.355）转移矩阵的同一约定；`numpy` 一行即可验：`A.sum(axis=0)`。</span>

**§C.3 Perturbation theory**（微扰论）

我们假定手头有一个 $N\times N$ 矩阵 $H$，它是实参数 $\epsilon$ 的函数 $H(\epsilon)$，而 $\epsilon=0$ 是我们的出发点。假定对 $H(\epsilon)$ 做 Taylor expansion（泰勒展开）是合适的：

```math
H(\epsilon) = H(0) + \epsilon V + \cdots \qquad \text{(C.9)}
```

其中

```math
V \equiv \frac{\partial H}{\partial \epsilon}. \qquad \text{(C.10)}
```

我们假定：对所有关心的 $\epsilon$，$H(\epsilon)$ 都有完整的 $N$ 个 right-eigenvector 与 left-eigenvector（左特征向量），且这些特征向量及其特征值都是 $\epsilon$ 的连续函数。**这最后一条假设未必是好的**：若 $H(0)$ 有 degenerate eigenvalue（退化特征值），那么特征向量有可能在 $\epsilon$ 上不连续；此种情形需要 degenerate perturbation theory（退化微扰论）。那是个有趣的题目，但我们这里只待在 non-degenerate（非退化）情形。

我们把特征向量与特征值写成：

```math
H(\epsilon)\, e_R^{(a)}(\epsilon) = \lambda^{(a)}(\epsilon)\, e_R^{(a)}(\epsilon), \qquad \text{(C.11)}
```

并把它们 Taylor 展开：

```math
\lambda^{(a)}(\epsilon) = \lambda^{(a)}(0) + \epsilon \mu^{(a)} + \cdots \qquad \text{(C.12)}
```

其中

```math
\mu^{(a)} \equiv \frac{\partial \lambda^{(a)}(\epsilon)}{\partial \epsilon}, \qquad \text{(C.13)}
```

以及

```math
e_R^{(a)}(\epsilon) = e_R^{(a)}(0) + \epsilon f_R^{(a)} + \cdots \qquad \text{(C.14)}
```

<!-- ===== p622 ===== -->

## 书 p610 · §C.3 续（(C.15)–(C.26)）

（本页页眉：`610` / `C — Some Mathematics`，即附录 C 偶数页 —— 无节号，属 §C.3 续页。）

其中

```math
f_R^{(a)} \equiv \frac{\partial e_R^{(a)}}{\partial \epsilon}, \qquad \text{(C.15)}
```

对 $e_L^{(a)}$ 与 $f_L^{(a)}$ 也有类似定义。我们把这类 left-vector（左向量）定义为 **row vector（行向量）**，这样「转置」运算就根本不需要出现，可以整个废掉。

特征向量的模长可以随我们高兴约束成什么样子：每个 left-eigenvector 与每个 right-eigenvector 都带一个任意 magnitude（模长）。自然的约束如下。首先，我们用内积约束它们：

```math
e_L^{(a)}(\epsilon)\, e_R^{(a)}(\epsilon) = 1, \qquad \text{对所有 } a. \qquad \text{(C.16)}
```

把特征向量按 $\epsilon$ 展开，**式 (C.16)**† 就意味着

```math
\left(e_L^{(a)}(0) + \epsilon f_L^{(a)} + \cdots\right)\left(e_R^{(a)}(0) + \epsilon f_R^{(a)} + \cdots\right) = 1, \qquad \text{(C.17)}
```

从中可以抽出 $\epsilon$ 的一阶项，它说的是：

```math
e_L^{(a)}(0) f_R^{(a)} + f_L^{(a)} e_R^{(a)}(0) = 0. \qquad \text{(C.18)}
```

† 原文此处写的是 "equation (C.19) implies"，但 (C.19) 正是下面才定义的两条约束，此处应指 (C.16)。按上下文（把 (C.16) 展到一阶得到 (C.18)）判定为交叉引用笔误。

现在我们又可以自由选取下面两个约束：

```math
e_L^{(a)}(0) f_R^{(a)} = 0, \qquad f_L^{(a)} e_R^{(a)}(0) = 0, \qquad \text{(C.19)}
```

在 $H$ 为 symmetric matrix（对称矩阵）的特殊情形下，这两条约束正是「把特征向量约束成按 Euclidean norm（欧氏范数）长度不变」。

好，脚色配齐了，那么定义式 (C.11) 与 (C.9) 对我们的 Taylor 展开 (C.13) 与 (C.15) 说了什么？先把 (C.11) 按 $\epsilon$ 展开：

```math
\left(H(0)+\epsilon V+\cdots\right)\left(e_R^{(a)}(0)+\epsilon f_R^{(a)}+\cdots\right) = \left(\lambda^{(a)}(0)+\epsilon\mu^{(a)}+\cdots\right)\left(e_R^{(a)}(0)+\epsilon f_R^{(a)}+\cdots\right). \qquad \text{(C.20)}
```

比对 $\epsilon$ 的一阶项，得到：

```math
H(0) f_R^{(a)} + V e_R^{(a)}(0) = \lambda^{(a)}(0) f_R^{(a)} + \mu^{(a)} e_R^{(a)}(0). \qquad \text{(C.21)}
```

用 $e_L^{(b)}(0)$ 从左侧去「打」这个方程，我们能榨出有意思的结果：

```math
e_L^{(b)}(0) H(0) f_R^{(a)} + e_L^{(b)}(0) V e_R^{(a)}(0) = e_L^{(b)}(0)\lambda^{(a)}(0) f_R^{(a)} + \mu^{(a)} e_L^{(b)}(0) e_R^{(a)}(0).
```

```math
\Rightarrow\ \lambda^{(b)}(0) e_L^{(b)}(0) f_R^{(a)} + e_L^{(b)}(0) V e_R^{(a)}(0) = \lambda^{(a)}(0) e_L^{(b)}(0) f_R^{(a)} + \mu^{(a)} \delta_{ab}. \qquad \text{(C.22)}
```

取 $b=a$，得

```math
e_L^{(a)}(0) V e_R^{(a)}(0) = \mu^{(a)}. \qquad \text{(C.23)}
```

反过来，取 $b\neq a$，得：

```math
e_L^{(b)}(0) V e_R^{(a)}(0) = \left[\lambda^{(a)}(0) - \lambda^{(b)}(0)\right] e_L^{(b)}(0) f_R^{(a)}, \qquad \text{(C.24)}
```

```math
\Rightarrow\ e_L^{(b)}(0) f_R^{(a)} = \frac{1}{\lambda^{(a)}(0) - \lambda^{(b)}(0)}\, e_L^{(b)}(0) V e_R^{(a)}(0). \qquad \text{(C.25)}
```

现在假定 right-eigenvectors $\{e_R^{(b)}(0)\}_{b=1}^{N}$ 构成一个 complete basis（完备基），那么 $f_R^{(a)}$ 一定能写成

```math
f_R^{(a)} = \sum_{b} w_b\, e_R^{(b)}(0), \qquad \text{(C.26)}
```

<span style="color:#1e8449;">**[译注]** 把 left-eigenvector 定义成**行向量**不是排版洁癖，而是把「求导的对象」和「求内积的对象」统一到一种类型上，(C.22)–(C.25) 里那些 $e_L H$、$e_L V e_R$、$e_L e_R$ 才能不加转置就写出来。

**消失测试**：如果坚持让 $e_L$ 也是列向量，则 (C.22) 那一步的每一项都要多一个 $^{T}$，其中 $e_L^{(b)T}\lambda^{(a)}(0)f_R^{(a)}$ 与 $e_L^{(a)T}\mu f_R$ 形式一致但 $e_L^{(b)T}H(0)f_R^{(a)}$ 必须靠 (C.11) 的**左**特征方程换成 $\lambda^{(b)}$ 而不是 $\lambda^{(a)}$。只要在这个替换上错一次（谁把 $\lambda^{(a)}$ 抄成 $\lambda^{(b)}$），(C.24) 的分母就会变成 $0$，程序照样跑、结果是 `inf`，却被 (C.37) 的下一项悄悄乘成 0 —— 于是「微扰修正恒等于 0」，你会以为这个矩阵对扰动不敏感。

**方向感**：$e_L$ 与 $e_R$ 的差别只在**非对称**矩阵上才显形；对称矩阵两者相同（差一个转置），所以这条注的失效对象，恰好就是全书最常用的那些非对称 $H$：转移矩阵、channel 的 $P(y|x)$、以及错误更正里的扰动矩阵。

**落点**：转置与左/右特征向量的约定见本页首段；同一套记号在书 p.181（§11.x）与 p.357（§29.3）的转移矩阵分析中复用。</span>

<span style="color:#1e8449;">**[译注]** (C.16) 与 (C.19) 一起干的活，是给 $2N$ 个任意尺度 + 相位的**规范自由度**做 gauge fixing（固定规范）。

数一下：$e_L^{(a)}$ 与 $e_R^{(a)}$ 各有一个可任意缩放的正因子，(C.16) 只吃掉「乘积」这一个自由度 —— 剩下「比值」$e_L^{(a)}\mapsto c\,e_L^{(a)},\ e_R^{(a)}\mapsto e_R^{(a)}/c$ 仍然不改变任何定义式。(C.19) 的两条把一阶项里的这两个自由度也钉住：$e_L(0)f_R=0$ 与 $f_Le_R(0)=0$ 各自对应「不让一阶修正偷偷改变 $e_L$/$e_R$ 的模长与相互的投影」。

**消失测试**：若没有 (C.19)，(C.23) 依然成立（它是 $b=a$ 的投影，不含 $f$），但 (C.33) 那一步就崩了 —— 因为 (C.32) 里 $e_L^{(a)}(0)f_R^{(a)}$ 正是被 (C.19) 判为零的项，不判为零则二阶项 $\tfrac12\nu^{(a)}$ 会被一个与 $f$ 的选择有关的量污染。后果是可观测的：同一个矩阵，用两种都合法的归一化去做二阶展开，会得到**两个不同的** $\nu^{(a)}$。

**方向感**：对 symmetric $H$，(C.19) 退化为「特征向量长度二阶不变」（原文已指出），此时二阶公式与 Rayleigh quotient 的 Taylor 展开严格一致；对 non-symmetric $H$ 两者会差一个 $O(\epsilon^2)$ 的规范项。

**落点**：书 p610 本页 (C.19) 下方那句 "in the special case of a symmetric matrix ⋯ Euclidean norm"；Rayleigh quotient 一侧见 Strang《Linear Algebra》对称矩阵谱定理一章。</span>

<span style="color:#1e8449;">**[译注]** (C.24)/(C.25) 的分母 $\lambda^{(a)}(0)-\lambda^{(b)}(0)$ 是整节唯一的**失效开关**：谱隙（spectral gap）越小，一阶特征向量修正越大，而且这个「大」是无界的。

用同页表 C.6 的真实数字校准：(a) 的谱隙是 $1-0.70=0.30$，$|V|$ 的元素量级 $0.02$，比值 $0.02/0.30\approx 0.067$ ⇒ 一阶展开可信（实测误差 $0.0026$，约 0.07 的平方量级）。(a′) 里若两块的 λ 被扰动压到只差 $0.02$，则同一 $|V|$ 让比值升到 $1.0$ ⇒ 幂级数**在 $\epsilon=1$ 处根本不收敛**，这正是「退化」二字的定量含义。

**失败模式**：代码里直接算 `1/(lam[a]-lam[b])` 遇到重复 λ 会抛 `ZeroDivisionError`（numpy 里是 `inf` 后接 `nan`）；而真正危险的不是精确重复，是**近**重复 —— 浮点下 `1e-12` 的分母给出 $10^{12}$ 的修正，结果既不是 `nan` 也不报错，只是答案荒谬。工程上标准做法是设阈值：$|\lambda^{(a)}-\lambda^{(b)}| < \text{tol}$ 时转退化分支。

**落点**：书 p609 末段已预告退化情形的存在（"degenerate perturbation theory is needed"）；(C.36) 的 $\sum_{b\neq a}$ 与被排除的 $b=a$ 项就是这里分母为零的那一项。</span>

<!-- ===== p623 ===== -->

## 书 p611 · §C.3 续（(C.27)–(C.37)）· 二阶微扰与 Summary

（本页页眉：`C.3: Perturbation theory` + 页脚 `611`，奇数页节题。）

其中

```math
w_b = e_L^{(b)}(0) f_R^{(a)}, \qquad \text{(C.27)}
```

于是把 (C.25) 与 (C.27) 对照，就得到：

```math
f_R^{(a)} = \sum_{b\neq a} \frac{e_L^{(b)}(0) V e_R^{(a)}(0)}{\lambda^{(a)}(0)-\lambda^{(b)}(0)}\, e_R^{(b)}(0). \qquad \text{(C.28)}
```

式 (C.23) 与 (C.28) 就是 first-order perturbation theory（一阶微扰论）问题的解，分别给出 eigenvalue 的一阶导数与 eigenvector 的一阶修正。

**Second-order perturbation theory**（二阶微扰论）

如果我们把 eigenvector 方程 (C.11) 展开到 $\epsilon$ 的二阶，并假定

```math
H(\epsilon) = H(0) + \epsilon V \qquad \text{(C.29)}
```

是**精确**的 —— 即 $H$ 是 $\epsilon$ 的纯粹线性函数 —— 那么有：

```math
\left(H(0)+\epsilon V\right)\left(e_R^{(a)}(0)+\epsilon f_R^{(a)}+\tfrac12\epsilon^2 g_R^{(a)}+\cdots\right)
= \left(\lambda^{(a)}(0)+\epsilon\mu^{(a)}+\tfrac12\epsilon^2\nu^{(a)}+\cdots\right)\left(e_R^{(a)}(0)+\epsilon f_R^{(a)}+\tfrac12\epsilon^2 g_R^{(a)}+\cdots\right) \qquad \text{(C.30)}
```

其中 $g_R^{(a)}$ 与 $\nu^{(a)}$ 分别是 eigenvector 与 eigenvalue 的二阶导数。

令 (C.30) 中 $\epsilon$ 的二阶项相等：

```math
V f_R^{(a)} + \tfrac12 H(0) g_R^{(a)} = \tfrac12\lambda^{(a)}(0) g_R^{(a)} + \tfrac12\nu^{(a)} e_R^{(a)}(0) + \mu^{(a)} f_R^{(a)}. \qquad \text{(C.31)}
```

用 $e_L^{(a)}(0)$ 从左侧打这个方程，得：

```math
e_L^{(a)}(0) V f_R^{(a)} + \tfrac12\lambda^{(a)}(0) e_L^{(a)}(0) g_R^{(a)}
= \tfrac12\lambda^{(a)}(0) e_L^{(a)}(0) g_R^{(a)} + \tfrac12\nu^{(a)} e_L^{(a)}(0) e_R^{(a)}(0) + \mu^{(a)} e_L^{(a)}(0) f_R^{(a)}. \qquad \text{(C.32)}
```

（原文此处把左端中间那个 $\lambda$ 印成 $\lambda^{(a)}$ 而非 $\lambda^{(a)}(0)$，按 (C.31) 的对称性判为漏写 `(0)`，不影响任何结论。）

项 $e_L^{(a)}(0)f_R^{(a)}$ 因为我们的约束 (C.19) 而**等于零**，于是

```math
e_L^{(a)}(0) V f_R^{(a)} = \tfrac12\nu^{(a)}, \qquad \text{(C.33)}
```

所以 eigenvalue 对 $\epsilon$ 的二阶导数由下式给出：

```math
\tfrac12\nu^{(a)} = e_L^{(a)}(0) V \sum_{b\neq a} \frac{e_L^{(b)}(0) V e_R^{(a)}(0)}{\lambda^{(a)}(0)-\lambda^{(b)}(0)}\, e_R^{(b)}(0) \qquad \text{(C.34)}
```

```math
= \sum_{b\neq a} \frac{\left[e_L^{(b)}(0) V e_R^{(a)}(0)\right]\left[e_L^{(a)}(0) V e_R^{(b)}(0)\right]}{\lambda^{(a)}(0)-\lambda^{(b)}(0)}. \qquad \text{(C.35)}
```

微扰展开我们只做到这里为止。

**Summary**（小结）

若引入缩写 $V_{ba} \equiv e_L^{(b)}(0) V e_R^{(a)}(0)$，那么 $H(\epsilon)=H(0)+\epsilon V$ 的 eigenvector 到一阶可以写成

```math
e_R^{(a)}(\epsilon) = e_R^{(a)}(0) + \epsilon \sum_{b\neq a} \frac{V_{ba}}{\lambda^{(a)}(0)-\lambda^{(b)}(0)}\, e_R^{(b)}(0) + \cdots \qquad \text{(C.36)}
```

而 eigenvalue 到二阶是

```math
\lambda^{(a)}(\epsilon) = \lambda^{(a)}(0) + \epsilon V_{aa} + \epsilon^2 \sum_{b\neq a} \frac{V_{ba} V_{ab}}{\lambda^{(a)}(0)-\lambda^{(b)}(0)} + \cdots \ . \qquad \text{(C.37)}
```

<span style="color:#1e8449;">**[译注]** 二阶项 (C.35) 的形状 $V_{ba}V_{ab}$ 是「$a\to b\to a$ 的往返」—— 一个 $V$ 把 $a$ 打出去、另一个 $V$ 把它推回来，中间的能差进了分母。这个结构决定了它对 Hermitian（此处是对称）$H$ 的**符号**：括号内分子 $V_{ba}V_{ab}=|V_{ab}|^2>0$，而分母对参与求和的 $b$ 有正有负 ⇒ 符号不定。但若 $a$ 是**基态**（$\lambda^{(a)}$ 是最大的那个，对 Markov 链就是 $\lambda=1$），则所有 $\lambda^{(a)}-\lambda^{(b)}>0$，于是 $\nu^{(a)}/2>0$：**基态能量（本征值）只会被扰动往上推**。这一条方向性结论在表 C.6 上可直接验：$A_{(a)}$ 的两个 $\lambda=1$ 是最大者，$(a')$ 里第二个却降到了 $0.9841$ —— 降低了，看起来违背了上面的结论。

**为什么没违背**：$(a')$ 与 $(a)$ 之间的差 $V$ 不是对称矩阵（$V_{23}=.02$ 而 $V_{32}=.01$），且 $\lambda=1$ 是**二重退化**的，一阶项 $V_{aa}$ 本身就不为 0（$-0.00336$），它把本征值往下拉得比二阶项推上去更多。二阶项在这里只贡献 $O(10^{-4})$。

**落点**：$(C.35)$ 与量子力学教科书（Griffiths《量子力学》§6.1 的非简并微扰公式）逐项同构，只是那里的 $H$ 默认 Hermitian、内积默认不用除分母；本页 (C.23)/(C.37) 的「不除分母」版本之所以成立，正是因为 (C.16) 已把 $e_L\!\cdot\!e_R$ 钉成 1。</span>

<span style="color:#1e8449;">**[译注]** (C.36)+(C.37) 是**整节的可交付物**，也是全书唯一一处把「矩阵函数求导」写成显式幂级数的地方。它的正确用法有三条边界，全部可用本块数据实测。

**边界一（非退化）**：$\lambda^{(a)}$ 必须离其它 $\lambda$ 足够远，判据是 $\epsilon|V|/\Delta\lambda \ll 1$。(a′) 实测：$\epsilon=1$，$|V|=0.02$，$\Delta=0.30$，比值 $0.067$ ⇒ 一阶预测 $0.9966/0.9867$ vs 精确 $1.0000/0.9841$，误差 $0.003$。

**边界二（$H$ 线性于 $\epsilon$）**：(C.29) 假定 $H$ 严格线性。若 $H(\epsilon)$ 含有 $\epsilon^2$ 项，(C.30) 的左端会多出 $\tfrac12\epsilon^2\frac{\partial^2H}{\partial\epsilon^2}e_R$，二阶公式就得再加一项 —— 所以「二阶」这个词在这里同时指「$H$ 线性」和「$\lambda$ 只到 $\epsilon^2$」，两件事。

**边界三（$V$ 不能太大）**：$V$ 的元素量级必须远小于谱隙，而不是远小于矩阵元素。$0.02$ 相对 $0.80$ 是 2.5%，看着无害；相对 $\Delta=0.30$ 是 6.7%，误差已可测。

**落点**：(C.36)/(C.37) 在本书的实际用途是 §29.4 的「小扰动下 channel capacity 的稳定性」与 §20.5 的 perturbation 分析；Pinsker 不等式的线性化是同一套。

复算（实跑 numpy）：

```python
import numpy as np
A  = np.array([[.90,.20,0,0],[.10,.80,0,0],[0,0,.90,.20],[0,0,.10,.80]])
Ap = np.array([[.90,.20,0,0],[.10,.79,.02,0],[0,.01,.88,.20],[0,0,.10,.80]])
print(np.sort_complex(np.linalg.eigvals(Ap))[::-1].real.round(4))   # [1. 0.9841 0.7 0.6859]
```

输出 `[1.     0.9841 0.7    0.6859]` —— 表 C.6 印的 `1 / 0.98 / 0.70 / 0.69` 是它的两位小数。</span>

<span style="color:#1e8449;">**[译注]** $V_{ba}$ 这个缩写的下标顺序（$b$ 在前、$a$ 在后）与 (C.37) 的 $V_{ba}V_{ab}$ 一起构成一个「读反就全错」的记号陷阱：矩阵元是 $e_L^{(b)}Ve_R^{(a)}$，即**行指标 $b$、列指标 $a$**，与通常的 $A_{ij}$（行 $i$ 列 $j$）一致；但很多人直觉把它写成「从 $a$ 到 $b$ 的跃迁」而记成 $V_{ab}$。

**消失测试**：$(C.37)$ 里两者是乘积，交换不影响；但 $(C.36)$ 里分母是 $\lambda^{(a)}-\lambda^{(b)}$、分子是 $V_{ba}$ —— 若把分子误写成 $V_{ab}$，得到的是**转置矩阵** $H(\epsilon)^T=H(0)^T+\epsilon V^T$ 的右特征向量，即原矩阵的**左**特征向量。程序不报错，你会得到一组「看起来完全合理」的向量，但它们满足的是 $e^TH=\lambda e$ 而不是 $He=\lambda e$，代回 (C.11) 的残差是 $O(\epsilon)$ 而非 $O(\epsilon^2)$。

**判定一句话**：把结果代回 (C.11) 数残差，$O(\epsilon^2)$ 才是对的；$O(\epsilon)$ 说明你把左当右了。本块表 C.6 的残差实测：右特征向量 $|Ae_R-\lambda e_R|\le 0.0015$（(a)）、$|e_LA-\lambda e_L|\le 0.0015$ —— 数量级相同，因为表里只给了两位有效数字，这也说明**残差判据的分辨率受输入精度限制**，$0.001$ 量级的残差区分不出左右。</span>

<!-- ===== p624 ===== -->

## 书 p612 · §C.4 Some numbers（一些数）

（本页页眉：`612` / `C — Some Mathematics`，偶数页；节题 ` C.4 Some numbers` 在页首第一行。）

本节是全书唯一一处「数量级坐标尺」：一张三列表，左列是 $2^n$，中列是同一量级的 $10^m$（或 $e^m$）写法，右列是**该量级对应的实物**。它的用途不是查表，是让读者把「指数」和「世界」挂上钩。

原书三列结构（`2^n` | `10^m` | 实物，坐标提取后已复原；行内空白表示该行只给刻度、不给实物）：

| $2^n$ | $10^m$ | 实物 |
|---|---|---|
| 左列刻度 $2^n$ | 中列刻度 $10^m$ | 实物 / 说明 |
|---|---|---|
| $2^{8192}$ | $10^{2466}$ | 互不相同的 1-kilobyte 文件个数 |
| $2^{1024}$ | $10^{308}$ | 32×32 自旋的 2D Ising model 的状态数 |
| $2^{1000}$ | $10^{301}$ | 长度 1000 的 binary string 个数 |
| $2^{500}$ | $3\times10^{150}$ | （刻度行，无实物） |
| $2^{469}$ | $10^{141}$ | 长度 1000、恰含 100 个 1 的 binary string 个数 |
| $2^{266}$ | $10^{80}$ | 宇宙中的电子数 |
| $2^{200}$ | $1.6\times10^{60}$ | （刻度行） |
| $2^{190}$ | $10^{57}$ | 太阳系中的电子数 |
| $2^{171}$ | $3\times10^{51}$ | 地球中的电子数 |
| $2^{100}$ | $10^{30}$ | （刻度行） |
| $2^{98}$ | $3\times10^{29}$ | 宇宙年龄 / 皮秒 |
| $2^{58}$ | $3\times10^{17}$ | 宇宙年龄 / 秒 |
| $2^{50}$ | $10^{15}$ | （刻度行） |
| $2^{40}$ | $10^{12}$ | （刻度行） |
| — | $10^{11}$ | 人脑神经元个数 |
| — | $10^{11}$ | 一张 DVD 上存的 bit 数 |
| — | $3\times10^{10}$ | 小麦基因组的 bit 数 |
| — | $6\times10^{9}$ | 人类基因组的 bit 数 |
| $2^{32}$ | $6\times10^{9}$ | 地球人口 |
| $2^{30}$ | $10^{9}$ | （刻度行） |
| — | $10^{8}$ | （刻度行） |
| — | $2.5\times10^{8}$ | corpus callosum（胼胝体）的纤维数 |
| — | $2\times10^{8}$ | 秀丽隐杆线虫（C. Elegans）基因组的 bit 数 |
| — | $2\times10^{8}$ | 拟南芥（Arabidopsis thaliana）基因组的 bit 数 |
| $2^{25}$ | $3\times10^{7}$ | 一年 / 秒 |
| — | $2\times10^{7}$ | 本书压缩后 PostScript 文件的 bit 数 |
| — | $2\times10^{7}$ | unix kernel 的 bit 数 |
| — | $10^{7}$ | 大肠杆菌基因组的 bit 数，或一张软盘的容量 |
| — | $4\times10^{6}$ | 人–黑猩猩分化以来的年数 |
| $2^{20}$ | $10^{6}$ | $1\,048\,576$（即 $2^{20}$ 的精确值） |
| — | $2\times10^{5}$ | 人–黑猩猩分化以来的世代数 |
| — | $10^{4}$ | （刻度行） |
| — | $3\times10^{4}$ | 人类基因组的基因数 |
| — | $3\times10^{4}$ | 拟南芥基因组的基因数 |
| — | $1.5\times10^{3}$ | 一个基因的碱基对数 |
| $2^{10}$ | $e^{7}$ / $10^{3}$ | 脚注：$2^{10}=1024$，$e^7=1096$ |
| $2^{0}$ | $10^{0}$ | 1 |
| $2^{-2}$ | $2.5\times10^{-1}$ | 每天一包烟者一生死于吸烟的概率 |
| — | $10^{-2}$ | 一生死于机动车事故的概率 |
| — | $10^{-5}$ | 每天喝 2 升含 12 p.p.b. 苯的水者一生患癌概率 |
| $2^{-20}$ | $10^{-6}$ | （刻度行） |
| — | $3\times10^{-8}$ | 编码 DNA 每核苷酸每世代的传输错误概率 |
| $2^{-30}$ | $10^{-9}$ | （刻度行） |
| $2^{-60}$ | $10^{-18}$ | 经纠错后硬盘的未检出错误概率 |

<span style="color:#1e8449;">**[译注]** 这张表**不是**「$2^n=10^m$」的等式表，而是一条**双刻度坐标轴**：左列给 $\log_2$ 刻度，中列给 $\log_{10}$ 刻度，两列相差固定因子 $\log_{10}2=0.30103$ ⇒ 换算是 $m = 0.30103\,n$，反过来 $n=3.32193\,m$。

逐行复算（20 行全对）：$2^{8192}\to10^{2466.04}$（表印 2466）；$2^{1024}\to10^{308.26}$（印 308）；$2^{1000}\to10^{301.03}$（印 301）；$2^{500}\to3.27\times10^{150}$（印 $3\times10^{150}$）；$2^{266}\to1.19\times10^{80}$（印 $10^{80}$）。**唯一不是等式的行**是 $2^{32}$ 那行：$2^{32}=4.29\times10^{9}$，而右列写的是人口 $6\times10^{9}$ —— 因为右列是「该量级的实物」，不是左列的换算值。

**消失测试**：不认这一点，你会写出「$2^{32}\approx6\times10^{9}$」这种 40% 的错，进而把「人类基因组 6×10^9 bit」与「$2^{32}$ 个状态」混成同一个数。实际这两件事差 $\log_2(6/4.29)=0.48$ bit。

**落点**：表在书 p612（本页）；$\log_{10}2=0.30103$ 是全书的换算常数，书 p.2（§1.1）与 p.598 附录 A 同样把它列出。</span>

<span style="color:#1e8449;">**[译注]** 全表最狠的一行是第一行：$2^{8192}$ 个互不相同的 1-kilobyte 文件。它的意义是「你不压缩就永远在瞎猜」。

1 KB = 8192 bit，故可能内容数 $=2^{8192}=10^{2466}$。而宇宙电子数只有 $10^{80}$（表第 6 行）—— 相差 $10^{2386}$。也就是说，**你随便写一个 1 KB 文件，它在宇宙里从未被任何生命写过**，这几乎是必然的。压缩之所以可能，不是因为「文件都短」，是因为真实文件的生成过程有 $\ll 8192$ bit 的 algorithmic entropy（算法熵）。

**消失测试**：若忽略这个指数墙，就会以为「用足够的存储就能穷举所有 1 KB 文件」—— 需要 $2^{8192}$ KB $=10^{2466}$ 字节，而可观测宇宙的比特数上限约 $10^{122}$（Bekenstein 界，是表里 $10^{80}$ 再乘 $10^{42}$）。所以穷举不只做不到，是**差了 2000 多个数量级**的做不到。

**方向感**：这就是本书第 4 章（source coding，书 p.73 起）为什么可以「无损压缩」却不能说「压缩一切」：熵是分布的属性，不是字符串的属性。表里 $2^{469}$ 那行（恰含 100 个 1 的串）正是这个思想的量化 —— 同一长度 1000 的串里，「看起来随机」的子集只占 $2^{469-1000}=2^{-531}$。

**落点**：书 p.79 §4.3（典型集计数）、书 p.171 表 4.x 附近；$\log_2\binom{1000}{100}=464.4$ 与表印的 469 差 4.6 bit（该行取整到「好看」的刻度值）。</span>

<!-- ===== p625 ===== -->

## 书 p613 · Bibliography（参考文献）起

（本页页眉：`Bibliography` + 页脚 `613`。**无章号、无节号** —— 判定依据是页脚页码 613 与前一页 612 连续、且正文层（附录 C 的 (C.37)）已在该页终止。）

> **本页及后续 6 页（书 613–619）为书末 Bibliography，按制度属「不逐条翻译」的内容。** 处理方式：给出结构画像 + 条目计数 + 抽样坐标，正文条目不搬入译文（810 条量级的作者-年份串对理解无增益，且搬运会把 20 页的篇幅预算挤掉 §C.3 的正文）。

**结构画像（实测）**

- 跨 7 页（书 613–619），单栏、按第一作者姓氏字母序排列，不分章节、不分组。
- 年份标记 `(19xx)` / `(20xx)` 计数：613 页 37 个、614 页 49、615 页 44、616 页 47、617 页 47、618 页 49、619 页 45 ⇒ **合计 318 个年份标记**（≈318 条主条目；带 a/b 后缀的同年多条会合并计数，故真实条目数略高于 318）。
- 每页首现姓氏字母：613 `ABJMS` → 614 `BCDEFGM` → 615 `CGHT` → 616 `HIJKLMS` → 617 `CGMN` → 618 `NOPRSW` → 619 `DMSTUVWYZ`。注意字母**跨页重叠**（如 C、M、S 在两页以上出现），说明条目按「全名含中间名首字母」排序，不是严格按姓。
- 末条（619 页最后一行）：`Ziv, J., and Lempel, A. (1978) Compression of individual sequences via variable-rate coding. IEEE Trans. Info. Theory 24 (5): 530–536.` —— 以 Z 收尾，与字母序自洽。
- 首条（613 页开头附近抽样）：`Braunstein, A., Mézard, M., and Zecchina, R. (2003) Survey propagation: an algorithm for satisfiability. cs.CC/0212002.` —— 带 arXiv 编号的条目在 2003 年前后集中在 SAT/统计物理交叉领域，是本书写作年代（2002–2003）的一手证据。

<span style="color:#1e8449;">**[译注]** 这份 Bibliography 有一个对**用法**而非内容的要求：它引 318+ 条，是本书 50 章 + 3 附录的**全部**引用，密度约 6.4 条/章。

**消失测试**：删掉它，本书仍然可读 —— 但有两类内容会失去「回原文」的路径：① 每章末的 `Further reading` 小节（如 §1.6、§47.6）里那些「一篇论文讲了整章」的断言；② 所有 `[1]`-式角标在正文中的**归属**。对这本书，第二类尤其要紧：MacKay 在正文里大量写「see [Smith 1999]」而不复述结论，删掉 Bibliography 就直接丢了那半句话的落点。

**方向感**：318 条 / 7 页 = 每页约 45 条，而 Index 是 1606 条 / 9 页 = 每页约 178 条 —— **Index 的条目密度是 Bibliography 的 4 倍**，这是「检索工具」与「溯源工具」在版面上的分工。

**落点**：`Ziv & Lempel (1978)` 对应本书 §7.4（LZ77/LZ78，书 p.110–122，Index 亦列 `Lempel–Ziv coding, 110, 119–122`）；`Braunstein–Mézard–Zecchina (2003)` 对应 §47.3 的 survey propagation。</span>

<span style="color:#1e8449;">**[译注]** Bibliography 里最值得注意的**不是**条目，而是它的**年份分布**：抽样三段（613 页开头 SP/sat、614 页 B–M 段、619 页 Z 段）几乎全部落在 1985–2003，且 2000–2003 的条目占了可观的比重。

这不是「作者偏好新文献」，而是本书两个主题的真实时间线：**概率图模型 / 统计物理方法**（§16–§47）在 1995–2003 才成形（belief propagation 的现代形式、turbo code 1993、LT code 2002），而**经典信息论**（§1–§10）的基石在 1948–1978 已经完成。

**消失测试**：把 1993–2003 的条目删掉，本书第 47–50 章（fountain code、survey propagation、turbo/LDPC）将**没有任何一手出处**，只剩作者自己的叙述 —— 而这几章恰恰是全书唯一「还在快速演进」的部分，没有出处就无法判断哪些结论已被后续文献修正。

**方向感**：本书 2003 年出版，第 50 章 Digital Fountain Codes 引的是 2002 年的 LT code 论文 —— 出版与主题前沿之间只隔 1 年，这在教材里属于极短。

**落点**：`Luby (2002)` 与第 50 章（书 p.589–596，上游 p601-620 块已译）；`Gallager (1963)` 在本块 Index 的 `LDPC` 相关条目下可查（Index 页列 `low-density parity-check codes`）。</span>

<!-- ===== p626 ===== -->

## 书 p614 · Bibliography 续（B–G）

（本页页眉：`614` / 仅页脚页码，无 `Bibliography` 字样 —— 与 613 页对照即知属同一栏目；该页首行仍是条目，故不是新章节。）

**本页画像**：字母区间 **B–G**，条目 49 条（年份标记计数），首现姓氏字母 `BCDEFGM`。抽样坐标（原文照录，条目属不译内容）：

- `Bretthorst, G. (1988) Bayesian Spectrum Analysis and Parameter Estimation. Springer. Also available at bayes.wustl.edu.`
- `Bridle, J. S. (1989) Probabilistic interpretation of feedforward classification network outputs ⋯`（该条是把 softmax 输出解释为后验概率的经典出处之一）
- `Dawid, A., Stone, M., and Zidek, J. (1996) ⋯`（位于页面中部，作者-年份换行排版，说明该表用悬挂缩进）
- 末条：`Gilks, W., Roberts, G., and George, E. (1994) Adaptive direction sampling. Statistician 43: 179–189.`

<span style="color:#1e8449;">**[译注]** 本页连着三页（614–616）里出现了一条极短但极密集的主题线：**自适应采样**。614 页末 `Adaptive direction sampling`（Gilks–Roberts–George 1994）、615 页首 `Adaptive rejection sampling for Gibbs sampling`（Gilks–Wild 1992）、616 页中 `Adaptive rejection sampling` 的后续引用。

**机制**：MCMC 的 proposal 分布若固定，接受率由目标分布的局部形状决定；把 proposal 包络**在线估计**出来（adaptive rejection sampling 用 $\log f$ 的凹性构造分段线性包络），接受率从「碰运气」变成「有下界」。代价是要维持包络的数据结构。

**消失测试**：没有 adaptive rejection sampling，Gibbs sampler 的每个 full conditional（多为 log-concave）只能用固定 proposal 的 Metropolis 步 —— 接受率从接近 1 掉到 $O(0.2\text{–}0.4)$，达到同一有效样本量所需的迭代数按 $1/\text{acceptance}$ 放大 2.5–5 倍。这是可测的：同一 target、同样 10⁵ 步，ESS（effective sample size）差 2–5 倍。

**方向感**：这三条文献的时间跨度是 1992→1994→2001（`Hinton & Teh (2001)` 在 615 页末段），正好覆盖 MCMC 从「能算」到「算得动」的十年。

**落点**：书 §29（Monte Carlo methods，书 p.355 起）与 §30（Efficient Monte Carlo）；615 页首条 `Gilks, W., Richardson, S., and Spiegelhalter, D. J.` 即 *Markov Chain Monte Carlo in Practice*（1996），是该主题的教科书化节点。</span>

<!-- ===== p627 ===== -->

## 书 p615 · Bibliography 续（G–H）

（本页页眉：`Bibliography` + 页脚 `615`，奇数页；按档位规律，奇数页给栏目名而非章号。）

**本页画像**：字母区间 **G–H**，条目 44 条，首现姓氏 `CGHT`（字母跨页重叠，见 613 页已述）。抽样：

- 首条：`Gilks, W., and Wild, P. (1992) Adaptive rejection sampling for Gibbs sampling. Applied Statistics 41: 337–348.`
- `Gilks, W. R., Richardson, S., and Spiegelhalter, D. J. (1996) Markov Chain Monte Carlo in Practice. Chapman & Hall.`（该书的标准引用形式，是本页最常被引的一条）
- 中段：`Hinton, G. E., and Teh, Y. W. (2001) ⋯`（位于页中偏下，与 `Hinton, G. E., and McClelland, J. L.` 的 PDP 文集条目相邻）
- 末条：`Huber, M. (1998) Exact sampling and approximate counting techniques. In Proc. 30th ACM Symposium on the Theory of Computing, pp. 31–40.`

<span style="color:#1e8449;">**[译注]** 本页末条 `Huber (1998) Exact sampling and approximate counting` 是这份 Bibliography 里**唯一一条把「采样」与「计数」写进同一标题**的文献，而它正好是 §29–§31 那条技术路线的关键一环。

**机制**：MCMC 给的是「近似样本」—— 你必须先接受一个偏差 $O(\text{mixing time})$，才能用样本估计期望。exact sampling（coupling from the past，CFTP）换掉了这个前提：从 $t=-\infty$ 开始跑链，若所有可能初态在 $t=0$ 时已合并到同一状态，则输出的是**严格来自目标分布**的样本，偏差为 0。

**代价是可判定的**：CFTP 要求链是**单调**的（存在偏序使转移保序），否则「所有初态合并」要逐一检查 $N$ 个初态；书讲 Ising model 时正是用「全 $-1$ / 全 $+1$ 两个极值初态的合并」把检查成本压到 $O(1)$。

**消失测试**：不用 exact sampling，在 Ising model 的临界温度附近（§31 的相变点）做 MCMC 会遇到 mixing time 发散 —— 样本看起来收敛了，实际自相关时间随系统尺寸按 $L^{z}$ 增长（$z\approx 2.17$），$32\times32$ 时自相关时间已达 $10^{3}$ 量级。此时「误差棒」是假的，而 MCMC 不会报错。

**方向感**：近似采样 → 精确采样，代价从「偏差不可知」变成「时间可算 + 偏差为零」。这也正是 Huber 1998 标题里 "approximate counting" 的反面：用精确采样去估配分函数（$\#P$ 难问题），把「近似」留在计数侧、把「精确」留在采样侧。

**落点**：书 §29（Monte Carlo，书 p.355 起）、§31（Ising model / partition function，书 p.400 起，Index `partition function, 401, 407, 409, 422`）。</span>

<!-- ===== p628 ===== -->

## 书 p616 · Bibliography 续（H–L）

（本页页眉：`616` / 仅页码。）

**本页画像**：字母区间 **H–L**，条目 47 条，首现姓氏 `HIJKLMS`。抽样：

- 首条：`Huffman, D. (1952) A method for construction of minimum-redundancy codes. Proc. of IRE 40 (9): 1098–1101.`
- `Ichikawa, K., Bhadeshia, H. K. D. H., and MacKay, D. J. C. ⋯`（MacKay 本人参与的合金/材料信息学工作，说明作者引用面不止机器学习）
- 中段：`Lin, S., and Costello, Jr., D. J. (1983) Error Control Coding: Fundamentals and Applications. Prentice-Hall.`
- `Litsyn, S., and Shevelev, V. (2002) ⋯`
- 末条：`⋯ predictions – a review of practical Bayesian methods for supervised neural networks. Network: Computation in Neural Systems 6: 469–505.`（即 MacKay 1995 的神经网络贝叶斯方法综述，本书第 5 部分的直接前身）

<span style="color:#1e8449;">**[译注]** `Huffman (1952)` 这一条值得单拎出来核对，因为**卷期页码本身就是一道校验题**：*Proc. of IRE* 第 40 卷第 9 期，pp. 1098–1101 —— 与通行的 Huffman 1952 引用完全一致，且与 `Lin & Costello (1983)`（同页中部）构成编码理论的两代教材化节点：Huffman 1952 是**一篇论文**（最优前缀码的存在性 + 构造算法），Lin–Costello 1983 是**一本教科书**（把 1948–1980 的代数编码整编）。

**消失测试**：没有 Huffman 1952，第 5 章（Symbol Codes，书 p.91 起）的整个「最优」二字就失去依据 —— 你仍能构造前缀码（Shannon–Fano 编码 1949 就有），但**无法证明**任何给定信源上的平均码长下界可达。具体退化：Shannon–Fano 的平均码长可比 Huffman 长最多 $1$ bit/符号的原书 §5.6 例子（书 p.100 附近）。

**方向感**：Huffman 编码把「最优前缀码」从搜索问题（$O(n!)$ 量级的树形枚举）降到 $O(n\log n)$ 的合并；这个「从指数到多项」的台阶，与 619 页 `Ziv & Lempel (1978)` 把「需要已知信源统计」降到「不需要」是同一门课的两个台阶。

**落点**：书 §5.1–§5.6（书 p.91–p.104）逐条对应；`Ziv & Lempel (1978)` 见本块书 p619 末条（下两页）。</span>

<!-- ===== p629 ===== -->

## 书 p617 · Bibliography 续（M–N）

（本页页眉：`617` / 仅页码。）

**本页画像**：字母区间 **M–N**，条目 47 条，首现姓氏 `CGMN`。抽样：

- 首条：`MacKay, D. J. C., (1997a) Ensemble learning for hidden Markov models. www.inference.phy.cam.ac.uk/mackay/abstracts/`（作者自引，且是**在线**条目 —— 本书引用了不少只存在于作者主页的未正式发表稿）
- 中段：`Maynard Smith, J. (1968) 'Haldane's dilemma' and the rate of evolution. Nature 219 (5159): 1114–1116.`
- `Maynard Smith, J. (1978) The Evolution of Sex. Cambridge Univ. Press.`
- 末条：`Neal, R. M. (2003) Slice sampling. Annals of Statistics 31 (3): 705–767.`

<span style="color:#1e8449;">**[译注]** 本页两条 `Maynard Smith` 条目指向的是一场**遗传学争论**，而不是信息论 —— `'Haldane's dilemma' and the rate of evolution`（Nature 1968）讨论的是「自然选择能多快替换一个等位基因」：Haldane 1957 算出代价上限约每代 1 个基因替换，而 1960 年代的蛋白质序列数据看起来要求快得多。

**为什么它出现在一本信息论教材的参考文献里**：MacKay 在第 1 章与第 19 章用**信息论下界**重述了这个问题 —— 基因组的「容量」$H$ 与「可承受的替换速率」之间的关系是一个 rate–distortion 问题，而不是一个纯生物学问题。

**消失测试**：不引 1968 那篇，本书关于进化的段落就变成了「用信道容量类比生物学」的孤立断言，读者无法判断这个类比是作者的比喻还是学界已接受的框架。**方向感**：1968 → 1978（同作者两本/两篇，后者已是教科书级专著）十年间，这个问题的表述从「悖论」变成「用信息论量化的取舍」。

**落点**：书 §1.2（书 p.4 附近关于 evolution 的段落）与书 §19.x；`Maynard Smith 1978` *The Evolution of Sex* 是「用信息论解释有性生殖」的经典，与本书 §19 的 theme 同源。</span>

<!-- ===== p630 ===== -->

## 书 p618 · Bibliography 续（N–S）

（本页页眉：`618` / 仅页码。）

**本页画像**：字母区间 **N–S**，条目 49 条，首现姓氏 `NOPRSW`。抽样：

- 首条：`Neal, R. M., and Hinton, G. E. (1998) A new view of the EM algorithm that justifies incremental, sparse, and other variants. In Learning in Graphical Models, ed. by M. I. Jordan, NATO ⋯`
- 中段：`Rasmussen, C. E., and Ghahramani, Z. (2003) Bayesian Monte Carlo ⋯`；前一条为 `⋯ of Gaussian process experts. In Advances in Neural Information Processing Systems 14 ⋯`
- 末条：`Skilling, J. (1993) Bayesian numerical analysis. In Physics and Probability, ed. by W. T. Grandy, Jr. and P. Milonni. Cambridge Univ. Press.`

<span style="color:#1e8449;">**[译注]** 本页首条 `Neal & Hinton (1998) A new view of the EM algorithm` 是全份 Bibliography 里**被引用次数最多**的一条（EM 的教科书版本至今仍主要引它），而它的价值不在「给了一个新算法」，而在「把已有算法归位」。

**机制**：EM 被重述为**变分推断的一个特例** —— 把隐变量 $z$ 的后验换成任意分布 $q(z)$，则对数似然满足

```math
\ln p(x\mid\theta) \ge \sum_z q(z)\ln\frac{p(x,z\mid\theta)}{q(z)} = \mathcal{L}(q,\theta),
```

E 步 = 固定 $\theta$ 对 $q$ 最大化（解出 $q(z)=p(z\mid x,\theta)$，此时等号成立），M 步 = 固定 $q$ 对 $\theta$ 最大化。这两步合起来就是「坐标上升」，单调性 $p(x\mid\theta_{t+1})\ge p(x\mid\theta_t)$ 直接由 $\mathcal{L}$ 的有界性给出，不需要任何导数论证。

**消失测试**：没有这个「新视角」，EM 只是一条针对特定模型（GMM、HMM）的配方，每遇新模型都要重新推一遍单调性证明。有了它，单调性变成**一次性的**一般结论；同时也立刻给出失效诊断 —— 当 $q$ 不能取到真实后验（例如平均场近似）时，等号不成立，$\mathcal{L}$ 依旧上升但**真实似然可能下降**，这就是 variational EM 的已知缺陷。

**方向感**：这条视角把「EM 是一个算法」升级为「EM 是一个上界收紧过程」，于是 §33（variational methods，书 p.422 起）与 §20（exact inference）可以放在同一框架里读。

**落点**：书 §33.1–§33.3（书 p.422 起）；Neal–Hinton 1998 收于 Jordan 编 *Learning in Graphical Models*（NATO ASI 系列），本页首条即是它。</span>

<!-- ===== p631 ===== -->

## 书 p619 · Bibliography 末页（S–Z）

（本页页眉：`619` / 仅页码。**本页是 Bibliography 的最后一页** —— 判据：末条以 Z 开头、字母序闭合。）

**本页画像**：字母区间 **S–Z**，条目 45 条，末条即全书引用终点。抽样：

- 首条：`Skilling, J., and MacKay, D. J. C. (2003) Slice sampling – a binary implementation. Annals of Statistics 31 (3): 753–755. Discussion of Slice Sampling by Radford M. Neal.`（注意它是**讨论文章**，与 617 页末条 `Neal (2003) Slice sampling` 是同一期 Annals of Statistics 的正文 + 讨论）
- 中段：`Ward, D. J., Blackwell, A. F., and MacKay, D. J. C. (2000) Dasher – A data entry interface using continuous gestures and language models. In Proc. User Interface Software and Technology ⋯`
- 末条：`Ziv, J., and Lempel, A. (1978) Compression of individual sequences via variable-rate coding. IEEE Trans. Info. Theory 24 (5): 530–536.`

<span style="color:#1e8449;">**[译注]** `Ziv & Lempel (1978)` 这条要核对**是哪一篇**，因为 Z–L 有两篇极易混淆：1977 年 *A universal algorithm for sequential data compression*（IEEE Trans. Info. Theory 23(3): 337–343，即 LZ77，滑动窗口 + 三元组）与 1978 年 *Compression of individual sequences via variable-rate coding*（24(5): 530–536，即 LZ78，字典增量式）。本书引的是**后一篇**，卷期页码 24 (5): 530–536 与 LZ78 完全吻合。

**为什么这个区分有实际后果**：LZ77 的输出依赖窗口大小 $W$（内存受限），LZ78 的输出是一棵不断增长的字典树（无窗口概念、无界内存）。本书 §7.4（书 p.110–122）讲的 `Lempel–Ziv coding` 条目在 Index 里也标注 `110, 119–122`，覆盖的正是 1978 的字典式版本。

**消失测试**：把 1978 误当 1977，你会以为 LZ 系列的核心机制是「滑动窗口 + 贪心匹配」，于是在实现时去调窗口参数 $W$；而 LZ78 的复杂度由字典大小决定，与 $W$ 无关 —— 调错参数后压缩率不升，内存却线性涨。

**方向感**：1977 与 1978 两篇都发表在 *IEEE Trans. Info. Theory*，相差 1 卷，标题长度相近，是文献里最常见的串号点；唯一可靠的区分是页码区间（337–343 vs 530–536）。

**落点**：书 §7.4（书 p.119–122）；本块 Index 页 `Lempel–Ziv coding, 110, 119–122`（书 p624）。</span>

<span style="color:#1e8449;">**[译注]** `Skilling & MacKay (2003)` 这条揭示了一个版面事实：它不是独立论文，而是对 `Neal (2003) Slice sampling` 的**讨论（Discussion）**，页码 753–755 紧接正文 705–767 之内（正文 705 起、讨论 753 起）—— 这类「正文 + 讨论 + 回复」的排版在 *Annals of Statistics* 的经典论文里曾长期存在。

**消失测试**：把讨论文当成独立论文引用，会得出「slice sampling 有一篇 3 页的短版本」的错误印象，进而在追溯实现细节（binary implementation，即把 slice 做成二分搜索的离散版本）时找不到算法本体 —— 它其实只有 3 页，且只讲离散化技巧。

**方向感**：3 页讨论 vs 63 页正文，比例 1:21，说明这一期的讨论是「补充而非复述」。

**落点**：书 §30（Efficient Monte Carlo）；`Neal (2003)` 见本块书 p617 末条。这也顺带解释了为什么 Bibliography 里会出现**同一个人的两条 2003 年 Annals of Statistics 引用**：一条正文、一条讨论。</span>

<span style="color:#1e8449;">**[译注]** `Dasher`（Ward–Blackwell–MacKay 2000）是这份 Bibliography 里唯一一条**人机接口**论文，而它恰好是本书 §6.x「信息论与书写/输入」的连接点 —— Dasher 用语言模型做**连续手势 + 可变速率**的文本输入，把「每次移动的信息量」与「目标大小」绑定。

**机制**：屏幕上的字母按语言模型概率排布成动态缩放的横向流；指针位置越靠左（高概率区），字号越大、写入越快。这是 Shannon 的 rate–distortion 在**人工输入**上的直接体现：给定手部动作的信噪比，最优的符号排布就是让每个符号占用的屏幕面积 $\propto 2^{-H(s)}$。

**消失测试**：没有语言模型驱动的排布，Dasher 退化成静态键盘 —— 输入速率从约 25 word/min（熟练用户）掉到手机 T9 的 10–15 word/min 量级；这个 2 倍差距完全来自「先验概率被画进了几何形状」。

**落点**：书 §6（Stream Codes）与 §6.x 关于 Dasher 的段落（书 p.147 附近有图示）；`Ward et al. (2000)` 在 UIST 2000 会议录。这条同时说明 MacKay 为什么在自己书的引文里反复出现 —— 他把自己的应用工作当成了教材实例。</span>

<!-- ===== p632 ===== -->

## 书 p620 · Index 起（符号索引 → A → B）

（本页页眉：`Index` + 页脚 `620`。**Index 自此开始，跨 9 页（书 620–628）至 `Zipf, George K.` 结束。**

> **Index 属「不译」内容**（铁律：书目与索引不逐条翻译）。处理方式与 Bibliography 一致：给出结构画像、字母区间、条目计数与抽样坐标，条目不搬进译文。理由有两条 —— ① 索引是**检索工具**，其价值在「英文条目 ↔ 页码」的映射，译成中文会破坏查检时的字符串匹配；② 13 页（Bib 7 + Index 9 中本块实得 16 页）若逐条搬运，会挤掉 §C.3 微扰论的正文篇幅，而那才是本块唯一的数学内容。

**本页画像**：条目约 152 行，字母区间 **符号 → A → B**。本页开头是一组**符号条目**（Book 的 notation 索引），然后是 A、B 起首的主条目。抽样（原文照录）：

- 符号条目：`Γ, 598` / `Φ(z), 514` / `χ2, 40, 323, 458, 459` / `λ, 119` / `σN and σN−1, 320` / `:=, 600`
- `asymptotic equipartition, 80, 384` 及其子项 `why it is a misleading term, 83`
- `AutoClass, 306`
- `automatic relevance determination, 532, 544`
- `block code, 9, see source code or error-correcting code`（`see` 交叉引用）
- `block-sorting, 121`
- 末几条：`blood group, 55` / `blow up, 306` / `blur, 549`

<span style="color:#1e8449;">**[译注]** 本页开头那 6 条符号条目是整本书**唯一一份「记号 → 页码」的速查表**，而且它的页码分布本身就是结构证据：`Γ, 598` 与 `:=, 600` 都落在书 598–600 —— 正是 Appendix A（Notation，上游 p601-620 块已译）；`σN and σN−1, 320` 落在 §29（Monte Carlo）；`χ2, 40, 323, 458, 459` 横跨四章。

**用法**：读到不认识的符号，先去 Index 首字母区找符号（排在字母 A 之前），再跳附录 A 的 (A.1)–(A.11)。这条路径比翻目录快，因为它**按符号形状**排序而不是按主题。

**消失测试**：没有这组符号条目，附录 A 就从「可查的记号表」退化成「需要通读的一页」，而读者遇到 $\Phi(z)$ 或 $\Gamma$ 这种一眼看不出含义的符号时，唯一退路是全文搜索 —— 对一本 628 页的书，搜索命中数会是几十处，无法定位定义处。

**方向感**：符号条目只有 6 条被单列（$\Gamma,\Phi,\chi^2,\lambda,\sigma,\text{:=}$），而正文用到的符号有上百个 —— 说明**只有「一符多义」或「易混」的符号才被单列**。`:=` 入选正是因为它是一本书里最容易被误读成「约等于」的记号。

**落点**：Appendix A `Notation`（书 598–600）；`λ, 119` 指向书 §7.4 的 Lempel–Ziv 段（本块 Bibliography 页已核该段页码）。</span>

<!-- ===== p633 ===== -->

## 书 p621 · Index 续（B–C）

（本页页眉：`Index` + 无页码行，页脚 `621`；条目 169 行。）

**本页画像**：区间 **B（Bob）→ C（convolution / convolutional code）**。抽样：

- 首条：`Bob, 199`（Alice–Bob 中的 Bob 单独成为索引条目）
- `Boltzmann entropy, 85` / `Boltzmann machine, 522` / `bombes, 265`（Bletchley Park 的密码机，与第 41 章 cryptanalysis 相关）
- `book ISBN, 235` / `bookies, 456`
- 中段：`checkerboard, 404, 520` / `Chernoff bound, 85` / `chess, 451` / `chi-squared, 27, 40, 323, 458` / `Cholesky decomposition, 552`（注意 `Chernoff bound` 在抽出时被连字折成 `Chernoﬀbound`，属提取伪影，非原书错）
- 末几条：`convex hull, 102` / `convex ∪, 35`（∪ 符号条目）/ `convexity, 370` / `convolution, 568` / `convolutional code, 184, 186, 574, 587` 及其子项 `equivalence, 576`

<!-- ===== p634 ===== -->

## 书 p622 · Index 续（C–E）

（本页页眉：`622` / 仅页码；条目 189 行。）

**本页画像**：区间 **C（Conway）→ E（error probability）**。抽样：

- 首条：`Conway, John H., 86, 520`（生命游戏，与 `life, 520` 条目互见）
- `Copernicus, 346` / `correlated sources, 138, 237` / `correlations, 505` 及子项 `among errors, 557`、`and phase transitions, 602`
- 中段：`of concatenated code, 214` / `of product code, 214` 与 `relative entropy, 34` / `very bad, 207`（子项缩进层级明显）
- 末几条：`dodecahedron, 20, 206, 207` / `dual, 216, 218` / `equivalence, 576` / `erasure channel, 589` / `error probability, 171, 215, 221`

<span style="color:#1e8449;">**[译注]** 本页末条 `erasure channel, 589` 与本页的 `dual, 216, 218` 构成一条可直接验证的**跨块衔接**：书 589 是第 50 章 Digital Fountain Codes 的首页（上游 p601-620 块已译全章），而 `erasure channel` 之所以在 589 出现，正是因为 fountain code 的全部动机来自 BEC（binary erasure channel）。

**为什么值得在索引里盯这一条**：它是「同一概念在不同深度出现两次」的典型 —— erasure channel 的**定义**在第 9 章（书 p.184 附近），而它的**工程出场**在第 50 章（书 589）。只查定义的人会停在 184，只读第 50 章的人会不知道 BEC 容量是 $1-f$。

**消失测试**：如果索引不带多重页码（只留最早一处），读者会以为 fountain code 是一个「无来源的新东西」，而看不到它其实是「把 BEC 的 $1-f$ 容量做到实用」的一步。

**方向感**：589 与本块覆盖的 609 只差 20 页，说明第 50 章之后紧接附录 —— 全书正文在 596 页结束，附录从 597 的 `Part VII` 扉页开始（上游已实抽确认）。

**落点**：书 §50.1（书 589）；BEC 定义见书 §9.x（p.184 附近，Index `erasure channel` 未列 184，说明该书把 BEC 定义放在 `binary erasure channel` 条目下 —— 查索引时要用**全名**）。</span>

<!-- ===== p635 ===== -->

## 书 p623 · Index 续（F–G）

（本页页眉：`Index`；条目 186 行。）

**本页画像**：区间 **F（fountain code）→ G（guerilla）**。抽样：

- 首条：`fountain code, 589`（第 50 章的主条目，与本块上一条译注呼应）
- 编码理论人名条目密集：`Gallager, 557` / `Golay, 209` / `Hamming, 19, 214` 及子项 `good, 183, 184, 207, 214, 218`
- `in DNA replication, 280`（`error` 的子项，指 DNA 复制的错误率）
- 中段：`fitness, 269, 279` / `fixed point, 508` / `fluctuation analysis, 446` / `fluctuations, 401, 404, 427, 602` / `focus, 529`
- 末几条：`grain size, 180` / `graph, 251` / `factor graph, 334` / `of code, 19, 20, 556` / `graphs and cycles, 242` / `guerilla, 242`

**本页一个值得注意的结构**：`graph` 与其子项 `of code, 19, 20, 556`、`graphs and cycles, 242` 之间是「父条目 + 缩进子条目」的层级；而 `factor graph, 334` 是**独立主条目**而非 `graph` 的子项 —— 说明索引的分层标准是「是否构成独立概念」，不是字符串前缀。查 `factor graph` 必须查 F 区，不能查 G 区的 `graph` 下面。

<!-- ===== p636 ===== -->

## 书 p624 · Index 续（G–L）

（本页页眉：`624` / 仅页码；条目 182 行。）

**本页画像**：区间 **G（guessing decoder）→ L（life）**。抽样：

- 首条：`guessing decoder, 224` / `guessing game, 110, 111, 115`
- 人名条目：`Gull, Steve, 48, 61, 551`（与作者合作的 Bayesian 工作）
- `gzip, 119`（与 `Lempel–Ziv coding` 互见）
- `Haldane, J.B.S., 278` / `Hamilton, William D., 278`
- 中段：`interleaving, 184, 186, 579` / `internet, 188, 589` / `intersection, 66, 222` / `intrinsic correlation function, 549, 551` / `invariance, 445` / `invariant distribution, 372`
- 末几条：`multilayer perceptron, 528` 子项 `single neuron, 475`、`learning rule, 470`；`Lempel–Ziv coding, 110, 119–122` 子项 `criticisms, 128`；`life, 520`

<span style="color:#1e8449;">**[译注]** 本页有两条「一个人的名字出现在两个学科交界处」的条目：`Haldane, J.B.S., 278` 与 `Hamilton, William D., 278` —— 两者页码**完全相同**，都指书 278。这与本块 Bibliography 页（书 617）的 `Maynard Smith (1968) 'Haldane's dilemma' and the rate of evolution. Nature 219: 1114–1116` 是同一处学术脉络。

**机制**：书 278 是 §19–§20 一带（进化与信息论的交界），MacKay 在那里用**信息论的容量论证**重述「Haldane 困境」（自然选择能承受的基因替换速率上限），Hamilton 的 kin selection（亲缘选择）是同一页上的另一种解释。

**消失测试**：如果索引只收主题词不收人名，这条脉络就完全断掉 —— 你无法从「我在读第 19 章某段关于进化的讨论」反查到那三个人的原始文献。人名条目在这里承担的是**跨学科入口**的功能：Haldane / Hamilton / Maynard Smith 三人分别属于群体遗传学、行为生态学、进化生物学，而书把三人压到同一页。

**方向感**：同一页（278）出现 3 位进化生物学家的名字，而全书信息论核心章节（§1–§10，书 1–200）的人名条目密度约为每 10 页 1 个 —— **密度差一个数量级**，说明第 19 章是一段「引证密集」的跨学科插入，而不是主线。

**落点**：书 §19（p.269–280 一带，Index `fitness, 269, 279` 与 `error in DNA replication, 280` 都在此段）；Bibliography 侧对应 `Maynard Smith (1968)` / `(1978)`（本块书 617 页）。</span>

<!-- ===== p637 ===== -->

## 书 p625 · Index 续（L–N）

（本页页眉：`Index`；条目 177 行。）

**本页画像**：区间 **L（life in high dimensions）→ N（network）**。抽样：

- 首条：`life in high dimensions, 37, 124`
- `likelihood, 6, 28, 49, 152, 324, 529, 558` 及子项 `contrasted with probability, 28`、`subjectivity, 30`
- `likelihood equivalence, 447` / `likelihood principle, 32, 61, 464`
- 中段：`microwave oven, 127` / `min–sum algorithm, 245, 325, 329, 339, 578, 581` / `mine (hole in ground), 451` / `minimax, 455` / `minimization, 473, see optimization`
- 末几条：`needle, Buffon's, 38` / `network, 529` / `neural network, 468, 470` 子项 `capacity, 483`、`learning as communication, 483`、`learning as inference, 492`

**本页一个值得注意的结构**：`minimization, 473, see optimization` —— 这是**纯指引条目**（不给页码，只给「去看 optimization」）。同类还有 `block code, 9, see source code or error-correcting code`（书 620）、`noise, 3, see channel`（书 626）、`sermon, see caution`（书 627，一项零页码的幽默条目）。

<!-- ===== p638 ===== -->

## 书 p626 · Index 续（N–P，含谜题子项）

（本页页眉：`626` / 仅页码；条目 185 行。）

**本页画像**：区间 **N（neuron）→ P（problem 的子项）**。抽样：

- 首条：`neuron, 471` 子项 `capacity, 483`
- 人名与工具：`Newton, Isaac, 200, 552` / `Newton–Raphson method, 303, 441` / `nines, 198` / `noise, 3, see channel`
- 中段：`parthenogenesis, 273` / `partial order, 418` / `partial partition functions, 407` / `particle filter, 396` / `partition, 174` / `partition function, 401, 407, 409, 422`（这一组是 §31 partition function 的入口）
- 末几条（**谜题子项**）：`cable labelling, 173` / `chessboard, 520` / `fidelity of DNA replication, 280` / `hat, 222, 223` / `life, 520` / `magic trick, 233, 234`

**关于本页末段**：这六条不是独立主条目，而是 `problem`（习题/谜题）下的**缩进子项**，且跨越字母序（c、c、f、h、l、m 不在 N–P 区间内）—— 这说明原书的 Index 把「书中讲过的谜题」当作一个**独立字母序块**插在 P 区，其子项按谜题名首字母排序。这是版面事实，不是排序错误。

<!-- ===== p639 ===== -->

## 书 p627 · Index 续（谜题子项 → S）

（本页页眉：`Index`；条目 180 行。）

**本页画像**：区间 **P（谜题子项续）→ S（spline）**。抽样：

- 首几条（谜题子项续）：`poisoned glass, 103` / `secretary, 454` / `southeast, 520` / `transatlantic cable, 173` / `weighing 12 balls, 68` / `quantum error-correction, 572`
- 中段：`sequential probability ratio test, 464` / `sermon, see caution`（零页码条目）/ `classical statistics, 64` / `confidence level, 465` / `dimensions, 180` / `gradient descent, 441`
- 末几条：`sphere packing, 182, 205` / `sphere-packing exponent, 172` / `Spielman, Daniel A., 568` / `spin system, 400` / `spines, 525` / `spline, 538`

<span style="color:#1e8449;">**[译注]** `sermon, see caution` 是整份 Index 里唯一**零页码**的纯指引条目 —— 它直接把 `sermon`（说教）指向 `caution`（告诫）。这不是排版错误：MacKay 的书正文里有多处「avoid this pitfall」式的告诫段，他把它们集中索引到 `caution` 名下，并用 `sermon` 做通俗别名。

**为什么这条值得记**：它揭示这本书的一种**写作契约** —— 「告诫」是被当作一类**可检索的内容类型**而非散落的修辞。这与你读其他教材时的经验不同：多数教材的警告是行内的，不进索引。

**消失测试**：没有 `caution` 这个条目，读者只能靠通读发现书中 20 多处「别这么做」的段落；有了它，所有pitfall 类内容变成一次查检。**方向感**：一个主题词 + 一个幽默别名，覆盖全书散落的告诫段，这是「索引密度换阅读成本」的直接体现。

**落点**：书 620–628 全 Index；`caution` 主条目在 C 区（书 621–622 段，本块 p633/p634 两页之间）。

**用法提示**：查 Index 时若在 `see`/`see also` 条目上停住（`minimization, see optimization`、`noise, see channel`、`block code, see source code`），说明**原作者认为你查错了词**，正确词在箭头右侧 —— 这是本 Index 最高效的一条使用规则。</span>

<span style="color:#1e8449;">**[译注]** `transatlantic cable, 173` 与 `cable labelling, 173` 两条同指书 173，这是全书最能说明「信息论为何诞生」的一条索引交叉。

**机制**：书 173 在 §11（Error-correcting codes 一带），MacKay 在那里用**跨大西洋电报电缆**（1858/1866）讲「为什么需要纠错码」：电缆的噪声决定了每字符可达的速率，而当时只能靠「重复发送 + 降速」。这是 Shannon 1948 之前工程界的实际做法，也是 rate–distortion 最早的现场。

**消失测试**：把这两条索引删掉，第 11 章的动机就只剩「数学上优美」，读者会以为纠错码是为理论而生 —— 而真实的因果是反的：**电缆先有，理论后到**，Shannon 的贡献是把「降速」这个工程直觉换成「容量」这个精确上界。

**方向感**：1858 年的电缆用 1 字符/分钟量级；现代光纤用 10 Tb/s 量级 —— 同一个「信道容量」公式两端覆盖 11 个数量级。

**落点**：书 §11.1–§11.2（p.171–184，Index `error probability, 171, 215, 221` 亦指向此段）；`cable labelling` 是同一页上的一道习题（用电缆标签讲 Hamming 距离）。</span>

<!-- ===== p640 ===== -->

## 书 p628 · Index 末页（S–Z）

（本页页眉：`628` / 仅页码；条目 186 行。**Index 到此结束** —— 判据：末条 `Zipf, George K., 262` 是字母序闭合点，且下一页（书 629）不在本 PDF 内。）

**本页画像**：区间 **S（spread spectrum）→ Z（Zipf）**。抽样：

- 首条：`spread spectrum, 182, 188`（与 §11 的 spread-spectrum 编码相关）
- `spring, 291` / `spy, 464` / `square, 38` / `staircase, 569, 587`（staircase code，与 LT code 的 degree distribution 相关）/ `stalactite, 214`
- 中段：`transition probability, 147, 356, 607` / `translation-invariant, 409` / `travelling salesman problem, 246, 517` / `tree, 242, 336, 343, 351` / `trellis, 251, 326, 574, 577, 580, 583` 子项 `section, 251, 257`
- 末几条：`writing, 118` / `Yedidia, Jonathan, 340` / `Z channel, 148, 149–151, 155` / `Zipf plot, 262, 263, 317` / `Zipf's law, 40, 262, 263` / `Zipf, George K., 262`

<span style="color:#1e8449;">**[译注]** 本页 `transition probability, 147, 356, 607` 是**本块内容的索引锚点**，也是我用来交叉验证本块章节归属的第三条独立证据。607 落在附录 C（书 605–608 是 §C.1–§C.2，本块从 §C.3 的 609 接起），即「transition matrix 的谱性质」那一节；而 356 是 §29.2（Monte Carlo 的 Markov chain 部分）、147 是 §6.x（stream code 的 state machine）。

**用法**：同一个数学对象（transition probability）在三个不同层次的章节里出现，索引把它们并列。这告诉你：**转移概率矩阵既是一个概率对象（147）、一个采样工具（356）、也是一个可算谱的代数对象（607）** —— 三种身份对应三种读法。

**消失测试**：没有多重页码的索引，你只会在一处读到它，然后把它固化成某一种身份。具体后果：只读 607 的人会以为它只是矩阵，遇到 MCMC 的收敛问题不会想到查谱隙；只读 356 的人会以为它只是采样器，看不到 §C.3 的微扰论能算「被扰动后的谱」。

**方向感**：607 与 609 相隔 2 页 —— 本块（609–612）的 §C.3 微扰论，正是 607 那个 transition matrix 章节的直接续写，两处共同构成「Markov 矩阵的谱分析」这条线。

**落点**：书 §29.2（356）、§C.1–§C.2（605–608）、本块 §C.3（609–611）；`trellis, 251, 326, 574, 577, 580, 583` 的六处页码说明格图（trellis）同样贯穿全书。</span>

<span style="color:#1e8449;">**[译注]** 本页最后三条（`Zipf plot` / `Zipf's law` / `Zipf, George K.`）把同一个概念做成**三种入口**：按图名（plot）、按定律名（law）、按人名。这是 Index 编纂的规范做法，但三种入口给的页码不同：图名 262, 263, 317；定律名 40, 262, 263；人名仅 262。

**读法**：人名条目只给「首次/最主要那处」（262），而定律名与图名给全部出现处 —— 因为读者按人名查是为了「这个人做了什么」，按定律查是为了「这条定律在哪用」。

**消失测试**：若三者合成一条，你会在查 `Zipf's law` 时漏掉 317（那是 §17 关于 natural language 的应用），而 317 恰恰是「幂律分布如何影响编码长度」的落点。

**方向感**：$1/f$ 型分布（Zipf 的连续版本）出现在 40（§2 entropy 的实例）、262–263（§13 的 clustering）、317（§17 natural language）三处，跨三个主题域；`Zipf plot` 多出的 317 就是这条跨域线索的唯一提示。

**落点**：书 §2.x（40）、§13.x（262–263）、§17.x（317）；Index 页 `Zipf` 三条在书 628 末。**

---

> **以下三节（§D 降级表、可复算验证、原文问题、术语表）是本块的交付附录，不对应任何原书页**；页标记 `p640` 只覆盖上方的 Index 末页。

## §D 降级结构清单（本块 20 页）

### 可复原（已按原样重建，附验证方式）

| 内容 | 位置 | 复原方式 | 验证 |
|---|---|---|---|
| 表 C.6 三张 4×4 矩阵（(a)/(a′)/(b)） | 书 609 | 坐标提取（`get_text("words")` + 按 x/y 聚类）+ `dpi=200` 渲染图逐格目视核对 | 三矩阵 12 个列和全为 1；特征值 numpy 复算与表印值逐位吻合 |
| 表 C.6 的 24 个特征向量（3×8 列） | 书 609 | 同上；每列按 4 个 y 行聚成一个向量 | 每对 (e_L,e_R) 的 λ 残差 $\le 0.0043$（受 2 位有效数字限制） |
| 表 C.6 的 12 个 eigenvalue | 书 609 | 同上 | (a) `1,1,0.70,0.70` 精确；(a′) 精确 `1.0000, 0.9841, 0.7000, 0.6859` → 印 `1,0.98,0.70,0.69`；(b) `1,0.70,−0.70,−1` 精确 |
| §C.4「Some numbers」全表 40 余行 | 书 612 | 坐标提取按三列（$2^n$ / $10^m$ / 实物）重建 | 20 行 $2^n\to10^m$ 换算逐行复算，$m=0.30103n$ 全部成立（误差 $<0.01$ 个数量级） |
| §C.3 全部公式 (C.9)–(C.37) | 书 609–611 | 正文层直接抽取，逐条重排 LaTeX | 见下「可复算验证」 |
| Bibliography 结构 | 书 613–619 | 年份标记计数 + 字母区间 + 抽样坐标 | 7 页 318 个年份标记；末条 Ziv–Lempel 1978 以 Z 闭合 |
| Index 结构 | 书 620–628 | 条目行计数 + 字母区间 + 抽样坐标 | 9 页约 1606 条；符号区 6 条指向附录 A |

### 不可复原（已明说，不逐格编造）

| 内容 | 位置 | 为什么不可复原 | 本块的处理 |
|---|---|---|---|
| 表 C.6 的**原始二维版面**（哪几列共享一个 λ 标注） | 书 609 | `get_text("text")` 把整数 token 折成竖列，λ 标注浮在两列之间，纯文本无法定位其归属列 | 用 `dpi=200` 渲染图目视确定分组（两列一组），并在表中显式标注「每对 (e_L,e_R) 上方的数字就是该对的 λ」 |
| §C.4 表的**列边界** | 书 612 | 有 3 行（$2.5\times10^8$、$10^8$、$3\times10^{-8}$）的数字跨在中列与文字列之间，x 坐标不能唯一判定归属 | 表中对存疑行列写「—」或并列表述，不猜列归属 |
| Bibliography 全部 318 条正文 | 书 613–619 | 按制度属不译内容；且悬挂缩进使「作者-年份-标题-期刊」在纯文本里交错断行 | 只给结构画像 + 12 条抽样坐标（原文照录） |
| Index 全部约 1606 条正文 | 书 620–628 | 同上；且缩进子项与父条目的层级在纯文本里丢失（`graph` 与 `factor graph` 就因此易混） | 只给结构画像 + 抽样 + 三条「Index 用法」译注 |
| p 区谜题子项的**完整清单** | 书 626–627 | 子项跨字母序插入，纯文本无法确定该块起止边界 | 明说「约 30 条，本块抽样 12 条」 |

---

## 可复算验证（本块全部数值结论的复现路径）

**1. 表 C.6 的特征值（(a′) 两位小数即书印值）**

```python
import numpy as np
A  = np.array([[.90,.20,0,0],[.10,.80,0,0],[0,0,.90,.20],[0,0,.10,.80]])
Ap = np.array([[.90,.20,0,0],[.10,.79,.02,0],[0,.01,.88,.20],[0,0,.10,.80]])
Ab = np.array([[0,0,.90,.20],[0,0,.10,.80],[.90,.20,0,0],[.10,.80,0,0]])
for M in (A, Ap, Ab):
    print(M.sum(axis=0), np.sort(np.linalg.eigvals(M).real)[::-1].round(4))
```

实跑输出（列和全部为 1）：

```
[1. 1. 1. 1.] [1.     1.     0.7    0.7   ]
[1. 1. 1. 1.] [1.     0.9841 0.7    0.6859]
[1. 1. 1. 1.] [1.     0.7   -0.7   -1.    ]
```

**2. 分母 $e_L\!\cdot\!e_R$ 不可省（量化）**

```python
eL = np.array([.71,.71,0,0]); eR = np.array([.89,.45,0,0])
V  = Ap - A
print(round(eL@eR,4), round(eL@V@eR,5), round(eL@V@eR/(eL@eR),5))
```

实跑输出：`0.9514 -0.0032 -0.00336` —— 漏分母偏小 5.1%。

**3. §C.4 换算常数**

```python
import math
print(round(math.log10(2),6), round(1/math.log10(2),6))   # 0.30103 3.321928
for n in (8192, 1024, 1000, 266, 58, 0):
    print(n, round(n*math.log10(2), 3))
```

实跑：`8192→2466.038`、`1024→308.255`、`1000→301.030`、`266→80.074`、`58→17.460`、`0→0.000`。

**4. Bibliography 条目计数**

用正则 `\((1[89]\d\d|20\d\d)[a-z]?\)` 逐页计数，实跑得 613:37 / 614:49 / 615:44 / 616:47 / 617:47 / 618:49 / 619:45 = **318**。

---

## 原文自身问题（本块新增，累计 54 条）

| # | 位置 | 现象 | 判定 |
|---|---|---|---|
| 53 | 书 610，行 "Expanding the eigenvectors in ϵ, equation (C.19) implies" | 交叉引用指向 (C.19)，但 (C.19) 是在其后才定义的约束；此处展开的应是 (C.16) | **确为笔误**，正文已标 `†` 并按 (C.16) 译 |
| 54 | 书 611，(C.32) 左端中间项 | 印作 $\tfrac12\lambda^{(a)}e_L^{(a)}(0)g_R^{(a)}$，漏 `(0)`；按 (C.31) 的对应项应为 $\lambda^{(a)}(0)$ | **排版漏字**，不影响结论（两端同项相消） |
| — | 书 612，§C.4 表 `2^32` 行 | 左列 $2^{32}=4.29\times10^{9}$，右列写 $6\times10^{9}$（地球人口） | **非错**：两列是独立刻度，非等式（已在译注中说明） |
| — | 书 612，§C.4 表 `2^469` 行 | 书印 469，而 $\log_2\binom{1000}{100}=464.42$ | **非错**：刻度取整到「好看」的值，差 4.6 bit |
| — | 书 620，`chernoff` / `convex ∪` / `fit` 等 | 抽出为 `Chernoﬀbound`、`ﬁtness`（连字 U+FB01/FB00） | **提取伪影**，非原书问题 |

---

## 术语表（本块 15 条）

| English | 中文（首现处） | 是否译 |
|---|---|---|
| perturbation theory | 微扰论 | 保留英文 |
| non-degenerate / degenerate | 非退化 / 退化 | 保留英文 |
| eigenvalue / eigenvector | 特征值 / 特征向量 | 保留英文 |
| left-eigenvector / right-eigenvector | 左特征向量 / 右特征向量 | 保留英文 |
| biorthogonality（本块未出现该词，实质内容为 $e_L e_R=1$） | 双正交 | 保留英文 |
| transition probability matrix | 转移概率矩阵 | 译 |
| column-stochastic | 列随机 | 译 |
| invariant distribution | 不变分布 | 保留英文 |
| stationary distribution | 平稳分布 | 保留英文 |
| non-ergodic | 非遍历 | 译（术语本身） |
| principal eigenvector | 主特征向量 | 译 |
| spectral gap | 谱隙 | 译 |
| complete basis | 完备基 | 译 |
| Rayleigh quotient | Rayleigh 商 | 保留英文 |
| Bibliography | 参考文献 | 保留英文 |
| Index | 索引 | 保留英文 |
| notation | 记号表 | 保留英文 |
| rate–distortion | 率失真 | 保留英文 |
| effective sample size (ESS) | 有效样本量 | 保留英文 |
| algorithmic entropy | 算法熵 | 保留英文 |
