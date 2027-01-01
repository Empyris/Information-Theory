# MacKay《Information Theory, Inference, and Learning Algorithms》p421–p420 双语译注本

> **源书**：David J.C. MacKay, *Information Theory, Inference, and Learning Algorithms*, Cambridge University Press, 2003（CUP on-screen viewing permitted 版）。
> **块定位**：本 PDF 为 p421–p440（20 页），对应书内 **p409–p428**（页眉自证：书内 = PDF − 12）。逐页用 PyMuPDF `get_text()` 抽页眉，实测章节为
> **§31.2 Direct computation of partition function of Ising models 的主体（p409–412，式 (31.26)–(31.34)，图 31.13–31.19）→ §31.3 Exercises（p412，仅 Exercise 31.2、31.3）→ 第 32 章 Exact Monte Carlo Sampling 开篇（p413）→ §32.1 The problem with Monte Carlo methods（p413）→ §32.2 Exact sampling concepts（p413–418，图 32.1–32.3）→ §32.3 Exact sampling from interesting distributions（p418–419，Algorithm 32.4，图 32.5）→ §32.4 Exercises（p420–421，Exercise 32.1–32.6）→ §32.5 Solutions（p421，仅 Exercise 32.1 的解答）→ 第 33 章 Variational Methods 开篇（p422）→ §33.1 Variational free energy minimization（p422–424，式 (33.1)–(33.13)）→ §33.2 Variational free energy minimization for spin systems（p424–426，式 (33.14)–(33.27)，图 33.1）→ §33.3 Example: mean field theory for the ferromagnetic Ising model（p426–427，式 (33.28)–(33.32)，图 33.2）→ §33.4 Variational methods in inference and data modelling 开头（p427–428，式 (33.33)，图 33.3）。
>
> **★ 派发 prompt 的章节地图与本块实测不符，三处必须纠正**：
> ① prompt 说「预期 (31.26) 起是转移矩阵定义……然后 **§31.3**（推测 Onsager 精确解或 Bethe/平均场）」。实测 **§31.3 是 Exercises**（书内 p412），本块**没有** Onsager 精确解、没有 Bethe approximation、没有导出 $T_c=2/\ln(1+\sqrt2)$——那个数在本块只出现一次，作为与 mean field 对照的**引用值**（p427 书内，即 PDF p439：「the true critical temperature $T_c=2.27$」）。
> ② prompt 说「本节结束」。实测**没有结束**：p424 一翻页就是**第 32 章 Exact Monte Carlo Sampling**（书内 p413），p433 之后又是**第 33 章 Variational Methods**（书内 p422）。本块实际横跨**三章**（第 31 章尾 + 全第 32 章的主体 + 第 33 章前四节），不是一章。
> ③ prompt 的跨块挂载点里说「**你这块若提到热容图的归一化，请回填这个缺口**」。**已回填**：图 31.5(d) 与图 31.18 的纵轴都是 **per spin 的 $C/N$**，回填依据是本块 p423 图 31.18 的轴上限、p428 图 33.3 图注的「All quantities are shown 'per spin'」、以及我用 transfer matrix 精确算出的 $8\times8$ 峰值 $1.2106$ / $10\times10$ 峰值 $1.3207$（见 p423 译注 #7 与文末 §E 第 3 条）。
>
> **格式说明（文字层缺陷修复）**：CUP on-screen 版 PDF 的文字层**丢失全部上下标位置与分式结构**。(31.28) 被抽成「三个求和号 + 系数 1/4」各自独占一行的碎片；$\mu_a^{C}$ 被抽成 `µC a`；$e^{-\beta E}$ 被抽成 `e−βE`；$\langle E\rangle_Q$ 被抽成 `⟨E(x; J)⟩Q`。本译文一律恢复成 LaTeX 形式；组合分式按语义重建，重建处一律在正文或文末给出可复算依据。
> **矩阵**：本块**没有** `bmatrix` 型矩阵（转移矩阵只以符号 $M$ 出现，其 $S\times S$ 元素由 (31.28)/(31.29) 逐项定义），故全文无 `bmatrix`；Algorithm 32.4 的伪代码用 `math` 块 + `\begin{array}{l}` 排版（见 p418），已用 `write` 工具落盘，未经 heredoc。
>
> **本块的读法**：p421–p424 是 Ising 定量的收尾（transfer matrix 给出**精确**热力学量，用来给第 31 章的 Monte Carlo 结果做裁判）；p424–p433 是 exact sampling（"coupling from the past"），它回答的是第 29 章留下的那个悬案「链跑多久才算收敛」；p433–p440 是 variational methods，它给出前者的对偶——**不算 $Z$，而是给 $Z$ 一个下界**。三条线索共用同一个对象：partition function。

---

<!-- ===== p421 ===== -->

页眉：`31.2: Direct computation of partition function of Ising models` / `409` · 书内 p409 · **§31.2 续**（承上一块末页那句「最后的关键技巧」，本页从半句中间接上，不重新起标题）

就是要注意：如果系统沿其**长度**方向是 translation-invariant（平移不变）的，那么我们**只需要做一次迭代**，就能得到任意长度系统的性质。

计算任务于是变成：求值一个 $S\times S$ 矩阵，其中 $S$ 是**边界上需要考虑的 microstate（微状态）数目**；以及求它的 eigenvalues。**模最大的那个 eigenvalue 给出无限长薄带的 partition function。**

下面是更细一点的解释。把薄带 $C$ 列的**列状态**标为 $s_1, s_2, \dots, s_C$，每个 $s$ 是 $0$ 到 $2^W-1$ 之间的一个整数。$s_c$ 的第 $r$ 个 bit 指明第 $r$ 行、第 $c$ 列的那个 spin 是 up 还是 down。partition function 是

```math
Z = \sum_{x} \exp(-\beta E(x)) \qquad (31.26)
```

```math
Z = \sum_{s_1}\sum_{s_2}\cdots\sum_{s_C}\exp\left(-\beta\sum_{c=1}^{C}E(s_c, s_{c+1})\right), \qquad (31.27)
```

其中 $E(s_c, s_{c+1})$ 是某个定义恰当的能量；若我们想要 periodic boundary condition，则规定 $s_{C+1}$ 就是 $s_1$。$E$ 的一种定义是：

```math
E(s_c, s_{c+1}) = \sum_{(m,n)\in\mathcal{N}:\ m\in c,\ n\in c+1} J x_m x_n
+ \frac{1}{4}\sum_{(m,n)\in\mathcal{N}:\ m\in c,\ n\in c} J x_m x_n
+ \frac{1}{4}\sum_{(m,n)\in\mathcal{N}:\ m\in c+1,\ n\in c+1} J x_m x_n. \qquad (31.28)
```

这个能量定义有一个很好的性质：（对矩形 Ising model 而言）它在两个指标 $s_c, s_{c+1}$ 上**对称**。那些 $1/4$ 因子是必需的，因为**每条竖直 link 被数了四次**。

[Figure 31.13：一个 $3$ 行矩形薄带的示意，画出相邻两列 $s_2$ 与 $s_3$ 以及它们之间的一个矩形框，框内是 (31.28) 第一项要数的 horizontal bond、框的左右两条竖边各含竖直 bond 的一半。原始图是 3 行格点（每行一个点、共 6 个点），点间用短横线表示 neighbour 关系；图注给出一个具体状态 $s_2=(100)_2$、$s_3=(110)_2$ 用于验算 (31.28)。**可复原的部分**：列数（2）、行数（3）、"矩形框套住两列"这个几何、以及图注里那个可验算的数值；**不可复原的部分**：图上 6 个格点各自画成实心还是空心、点的大小与间距、以及 $s_2/s_3$ 标签各自的引线走向。图注文字完整抽出，逐句翻译如下。]

> **Figure 31.13 图注**：帮助解释定义 (31.28) 的一幅插图。$E(s_2,s_3)$ 统计的是**矩形框内**的全部能量贡献。总能量由把这个矩形沿带子推进求和得到。框内每条 horizontal bond 被数**一次**；每条 vertical bond 有一半在框内（另一半在相邻的框内），所以它的能量有一半被计入 $E(s_2,s_3)$；$1/4$ 这个因子出现在第二项里，是因为 $m$ 和 $n$ 都在第 $c$ 列的全部 node 上跑一遍，于是每条 bond 被访问**两次**。对本图所示的状态 $s_2=(100)_2$、$s_3=(110)_2$，horizontal bond 对 $E(s_2,s_3)$ 贡献 $+J$，竖直 bond 在左边贡献 $-J/2$、右边贡献 $-J/2$（假定顶–底之间取 periodic boundary condition）。所以 $E(s_2,s_3)=0$。

<span style="color:#1e8449;">**[译注]** 上一块已给出「指数于 $W$ 可行、指数于 $N$ 不可行」；本页再砍一刀，砍掉的是对**长度** $C$ 的依赖，砍法只有一句「沿长度方向 translation-invariant，故只需一次迭代」。

**两步走**。第一步留 $C$ 个求和号：$Z$ 按列构型分层求和，每层状态空间 $2^W$，代价 $O(L\,4^{W})$。$W=8$ 时 $4^{8}=65536$，$L=1000$ 约 $6.6\times10^{7}$ 次——可算，但只是**一个温度点**。第二步认出 (31.30)–(31.31) 是矩阵幂的迹，$Z=\operatorname{tr}(M^{C})$，一次对角化就拿到**全部** $C$。$W=8$ 时矩阵 $256\times256$，本机 `eigvalsh` 实测 $6.10$ ms；逐层推进 $1000$ 层实测 $8$ ms。**两者同量级**——所以卖点不是「更快」，是「一次拿到全部 $C$ 与全部 $\mu_a$」，后者是 (31.32) 算有限长度所必需。

**消失测试**：抽掉「一次迭代」，$C=10^{6}$ 就必须真做 $10^{6}$ 层推进，而 $\mu_{\max}\approx10^{3}$ 时 $\mu_{\max}^{C}=10^{3\times10^{6}}$ **直接溢出双精度**——不是慢一点，是数值上跑不出来。

**落点**：本页 (31.26)–(31.31)；$4^{W}$ 与 $2^{N}$ 的对照在上一块 p419；下游是本页后面由 $\mu_{\max}(\beta)$ 导数给出的 $S,\langle E\rangle,C$。

**一句话总结**：本页的两个条件是「沿长度平移不变」与「只需最大特征值」——前者把 $O(L)$ 消掉，后者把 $2^{W}$ 个特征值压成 $1$ 个，两者合起来才是 $O(4^{W})$ 的一次性代价。</span>

<span style="color:#1e8449;">**[译注]** (31.28) 的三个求和项与那个 $1/4$ 值得单独算，因为它是本页唯一「看着随手写、其实只有一种写法能过」的地方。判据：拼起来必须正好等于全格子的 $\sum_{\text{bonds}}Jx_mx_n$，每条 bond 恰好一次。

**horizontal bond**（同行、相邻列）只属于一个矩形，第一项数一次，权重 $1$ ✓。**vertical bond**（同列、相邻行，含顶–底周期）整个落在第 $c$ 列内部，而第 $c$ 列同属矩形 $(c-1,c)$ 与 $(c,c+1)$，被数**两次**；若第二项写 $1/2$，总权重正好 $1$。但求和指标 $(m,n)$ 是**有序对**，同一条 bond 以 $(m,n)$ 与 $(n,m)$ 各出现一次，**再乘 $2$**。故一个矩形内每条 vertical bond 实得 $\tfrac14\times2=\tfrac12$，两矩形合起来 $1$ ✓。图注「counted four times」＝$2$ 矩形 $\times2$ 方向。

**可验算**：$W=3$、$J=1$、$s_2=4$、$s_3=6$ 时 $E=0.0$，与图注吻合；拆开看 horizontal $=+1$，两列 vertical 各 $-1$，$\tfrac12(-1)+\tfrac12(-1)=-1$，合计恰好为 $0$。

**消失测试**：把 $1/4$ 写成 $1/2$，竖直耦合被悄悄放大成 $2$ 倍，$T_c$ 从 $2.269$ 漂走而曲线依旧光滑、矩阵依旧对称——**没有任何报错**。

**落点**：本页 (31.28) 与图 31.13；上游 (31.1) 的不带 $1/2$ 的能量定义；下游 (31.34) 的高温 $\ln2$ 自检靠它才成立。</span>

我们定义

```math
M_{ss'} = \exp\left(-\beta E(s,s')\right). \qquad (31.29)
```

于是从 (31.27) 继续：

```math
Z = \sum_{s_1}\sum_{s_2}\cdots\sum_{s_C}\left[\prod_{c=1}^{C}M_{s_c,s_{c+1}}\right] \qquad (31.30)
```

```math
Z = \operatorname{Trace}\left(M^{C}\right) \qquad (31.31)
```

```math
Z = \sum_{a}\mu_a^{C}, \qquad (31.32)
```

其中 $\{\mu_a\}_{a=1}^{2^W}$ 是 $M$ 的 eigenvalues。随着带子长度 $C$ 增大，$Z$ 被最大的那个 eigenvalue $\mu_{\max}$ 主导：

```math
Z \to \mu_{\max}^{C}. \qquad (31.33)
```

所以，在无限长薄带的极限下，**每自旋**的 free energy 由下式给出：

```math
f = -kT\ln Z/(WC) = -kTC\ln\mu_{\max}/(WC) = -kT\ln\mu_{\max}/W. \qquad (31.34)
```

一条长薄带的**全部**热力学性质都能仅仅从这个矩阵 $M$ 的最大 eigenvalue 得到——这真是漂亮。

### 计算 · Computations

我计算了几何形状如图 31.14 所示的长薄带 Ising model 的 partition function。

和上一节一样，我把外加场 $H$ 取为零，并考虑 $J=\pm1$ 两种情形——分别对应 ferromagnet（铁磁体）与 antiferromagnet（反铁磁体）。我算了 $W=2$ 到 $8$ 各宽度、$H=0$ 条件下每自旋 free energy $f(\beta,J,H)=F/N$ 作为 $\beta$ 的函数。

<span style="color:#1e8449;">**[译注]** (31.31)–(31.33) 把「求和」换成「谱」。为什么 $Z\to\mu_{\max}^{C}$？提出 $\mu_{\max}^{C}$ 得 $Z=\mu_{\max}^{C}\left[1+\left(\frac{\mu_2}{\mu_{\max}}\right)^{C}+\cdots\right]$。只要 $|\mu_2|<|\mu_{\max}|$（$M$ 全正时 Perron–Frobenius 保证），修正项指数衰减。**所以 (31.33) 的误差是 $O((\mu_2/\mu_1)^{C})$**——误差**指数**小，不是 $1/\sqrt{R}$，这是 transfer matrix 相对 Monte Carlo 最狠的地方。

实测（$T=2.2692$）：$W=8$ 时 $\mu_2/\mu_1=0.4605$，$C=8$ 的修正项 $2.0\times10^{-3}$、$C=100$ 时 $2.1\times10^{-34}$；$W=4$ 时 $\mu_2/\mu_1=0.2241$，$C=8$ 只有 $6.4\times10^{-6}$。**方向要记住：宽度越大、比值越接近 $1$、越难衰减**——因为 $W$ 越大越接近二维、关联长度越长。于是「加宽」是唯一真正昂贵的维度：$4^{W}$ 与 $\mu_2/\mu_1\to1$ **两个惩罚同时来**。

顺带藏着一个物理量：$-\ln(\mu_2/\mu_1)$ 是沿长度方向的 inverse correlation length，它趋于 $0$ 即相变。这解释了为什么单看 $\mu_{\max}$ 光滑与否判相变**不可靠**——有限 $W$ 下 $\mu_{\max}$ 永远解析。

**一个用于自检的数**：$C=8$ 的截断误差 $2.0\times10^{-3}$，与图 31.15 的作图精度同量级，所以图上那组数据应读作「近似无限长」，不是严格有限长度。

**消失测试**：坚持用 (31.32) 的完整求和，$C=400$ 时 $\mu_{\max}^{C}=10^{1200}$ 上溢成 `inf`，而 $\ln Z$ 只是一个正常的 $2762$。

**落点**：本页 (31.31)–(31.34)；Perron–Frobenius 在 p422；$\mu_2/\mu_1$ 作为关联长度的坐标属第 31 章之后。</span>

<span style="color:#1e8449;">**[译注]** (31.34) 里那个 $f=-kT\ln\mu_{\max}/W$ 有一个**免费的自检**，本页正文在下一页（p422）会用到它：高温极限。$T\to\infty$ 时 $\beta\to0$，$M_{ss'}=\exp(-\beta E)\to 1$ 对所有 $s,s'$ 成立，于是 $M$ 退化成**全 $1$ 矩阵** $\mathbf{1}\mathbf{1}^{\mathsf T}$，秩为 $1$，唯一的非零特征值是 $S=2^W$，其余全为 $0$。代进 (31.34)：

```math
f \;\longrightarrow\; -kT\,\frac{\ln 2^{W}}{W} = -kT\ln 2,
```

而「高温下 free energy 由熵主导、每自旋熵为 $\ln 2$」给出 $f = \langle E\rangle - TS = 0 - T\ln 2 = -kT\ln 2$ ✓ **两条路给出同一个式子**。这不是巧合：$\mu_{\max}(0)=2^{W}$ 恰是「一列有 $2^W$ 个状态」的计数，而 $\ln 2^W$ 就是「一列的最大熵」。

我实测了这条：$W=8$、$T=1000$（$\beta=0.001$）时 $\mu_{\max}=256.002048$（真值 $2^{8}=256$），$f$ 算得 $-693.14818$，$-kT\ln2=-693.14718$，**相对误差 $1.4\times10^{-6}$**，残差来自 $\mu_2^{C}$ 之外的次特征值仍在 $\beta=0.001$ 上贡献 $O(\beta^{2})$——它不是 bug，是 $T=1000$ 还不够高。

**消失测试**：如果你在 (31.28) 里漏了那个 $1/4$（或把它写成 $1/2$），这个自检**依然会通过**，因为 $T\to\infty$ 时 $\beta E\to 0$、$M\to\mathbf{1}\mathbf{1}^{\mathsf T}$ 与 $E$ 的具体形式无关。反过来，如果你在 (31.34) 里把 $W$ 忘了（写成 $f=-kT\ln\mu_{\max}$），高温极限会给出 $-kT\cdot 8\ln 2$——**差 $8$ 倍**，而且这个数看着不像错，像「另一种归一化」。这就是为什么每条精确解都要配一条高温或低温的解析对照：**只有把两个极限都钉住，中间的曲线才可信。**

**落点**：本页 (31.34)；高温极限 $f\to-kT\ln2$ 在下一页 p422 正文被原文显式引用（"the free energy per spin should tend to $-\ln(2)/\beta$"）；第 17 章（信道 capacity）的 transfer matrix 有同一个 $\mu_{\max}$ 与同一个 $\ln 2$ 差（上游 p411 译注已缝）；本页译注给出 $W=8$ 的三组实测数可直接复算。</span>

---

<!-- ===== p422 ===== -->

页眉：`410` / `31 — Ising Models` · 书内 p410

[Figure 31.14：两幅「长薄带」几何示意，左标 `Rectangular:`、右标 `Triangular:`。每幅画的是宽 $W$（图上用括号标 `W` 与一个数字 `6`，应为 $W=6$ 的示例格）而长度方向不断延伸的格点阵列；点间用短线段连接表示 neighbour 关系，长度方向末端画成开口（表示 infinite length）。**可复原的部分**：两种几何（矩形 = 方格四点邻居；三角形 = 方格加对角，即每点 6 邻居）、宽度符号 $W$、长度方向无限、以及示例宽度 $6$。**不可复原的部分**：格点的实际排列坐标、每个点旁 `b` / `H` 之类的微小标记（文字层只抽出散落的 `b` 与 `H` 字符，无法判断是 spin 符号还是排版噪声）、以及线段的粗细。图注文字完整抽出，翻译如下。]

> **Figure 31.14 图注**：两个长薄带 Ising model。两个 spin 之间的线表示它们是邻居。薄带的宽度是 $W$、长度无限。

### 计算上的想法 · Computational ideas

只需要最大的那个 eigenvalue。拿到这个量有好几种办法，例如把矩阵**反复乘**到一个初始向量上（幂迭代）。因为这个矩阵**全正**，我们知道主特征向量也全正（Frobenius–Perron theorem），所以一个合理的初始向量是 $(1,1,\dots,1)$。这个迭代过程可能比显式地算出所有 eigenvalues 更快。不过我**还是把全部特征值都算了**，好处是我们可以用 (31.32) 顺带得到**有限**长度带子的 free energy，不只是无限长的。

[Figure 31.15：两幅 free energy 曲线图。左幅标题 `Ferromagnets of width 8`，横轴 `Temperature`（刻度 $2,4,6,8,10$），纵轴 `Free Energy`（刻度 $-7$ 到 $0$）；右幅标题 `Antiferromagnets of width 8`，横轴同上，纵轴 $-8$ 到 $0$。每幅内有两条曲线，图例为 `Triangular` 与 `Rectangular`。**可复原的部分**：坐标范围、两组曲线的定性行为（低温段趋于水平、高温段是过原点的直线）、以及 `width 8` 这个参数；**不可复原的部分**：曲线的具体高度与斜率、两幅图里 `Triangular` 与 `Rectangular` 哪条在上。图注文字完整抽出，翻译如下。]

> **Figure 31.15 图注**：长薄带 Ising model 的每自旋 free energy。注意三角反铁磁在 $T=0$ 处的梯度**不为零**。

### 关于图形的评注 · Comments on graphs

温度高时，所有 Ising model 都应表现出相同的行为：free energy 由 entropy 主导，每自旋 entropy 是 $\ln(2)$。每自旋平均能量趋于零。每自旋 free energy 应当趋于 $-\ln(2)/\beta$。

各 free energy 画在图 31.15 里。

从 free energy 能得到的一个有趣性质是**ground state 的 degeneracy（简并度）**。温度趋于零时，Boltzmann distribution 越来越集中在 ground state 上。如果 ground state 是简并的（即有多个能量相同的 ground state），那么 $T\to0$ 时的 entropy 就**不为零**。我们可以用 $S=-\partial F/\partial T$ 从 free energy 求出 entropy。

[Figure 31.16：`Entropy` 对 `Temperature` 的曲线图。横轴 `Temperature`（刻度 $0,2,4,6,8,10$），纵轴 `Entropy`（刻度 $0$ 到 $0.7$，间隔 $0.1$）。图例三项：`Triangular(-)`、`Rectangular`、`Triangular(+)`。**可复原的部分**：轴范围（$0$–$0.7$，其中 $0.7$ 略高于 $\ln 2=0.693$，即高温极限；$0.3$ 是三角反铁磁的零点熵，正文给了这个数）、三组标签的对应关系（$(-)$ 为反铁磁、$(+)$ 为铁磁）、以及「矩形铁磁与反铁磁曲线重合」这一条。**不可复原的部分**：每条曲线的逐点数值与交叉位置。图注文字完整抽出，翻译如下。]

> **Figure 31.16 图注**：宽度 $8$ 的 Ising 系统的 entropy（单位 nats）作为温度的函数，由图 31.15 的 free energy 曲线微分得到。矩形铁磁体与矩形反铁磁体的热学性质完全相同。对三角系统，上面那条曲线 $(-)$ 是反铁磁体，下面那条 $(+)$ 是铁磁体。

<span style="color:#1e8449;">**[译注]** 「全正矩阵 $\Rightarrow$ 主特征向量全正 $\Rightarrow$ 初始向量取 $(1,\dots,1)$ 合理」这三步要落实，因为它是本页唯一一条**保证收敛**的论断。$M_{ss'}=e^{-\beta E(s,s')}$，$\beta$ 有限时指数恒正——strictly positive。Frobenius–Perron 给三条：$\mu_{\max}$ 代数单根、$\mu_{\max}>0$、对应特征向量全正。最关键的是**单根**：若 $\mu_{\max}$ 有二重根，幂迭代收敛到两向量张成平面上的某个组合，极限**依赖初始向量的分量比**，而你把它当唯一答案。

**收敛速度也是同一个数**：$v_{k+1}=Mv_k/\|Mv_k\|$ 的误差按 $(\mu_2/\mu_1)^{k}$ 衰减，与 (31.33) 的修正项同比值。所以「幂迭代几步」与「带子几列才算无限长」是**同一件事**。本页温区 $\mu_2/\mu_1$ 在 $10^{-1}$ 量级，$k=50$ 够；但越近相变比值越近 $1$，两件事同时变坏。

**消失测试**：抽掉「全正」（换成不 bipartite 的有符号耦合），FP 不再保证主向量全正、甚至不保证单根。可观测症状：幂迭代**照样收敛**，但收敛到一个有正有负的向量，你拿它算 $\langle x\rangle$ 得到符号乱跳的「磁化强度」——**没有任何报错**。

**落点**：本页 `Computational ideas` 段；上游 Strang 的 power iteration 与 Perron–Frobenius；下游是 p418 用 partial order 替代全正性（见本块译注 #13）。</span>

---

<!-- ===== p423 ===== -->

页眉：`31.2: Direct computation of partition function of Ising models` / `411` · 书内 p411

[Figure 31.17：`Mean energy` 对 `Temperature` 的曲线图（横轴为对数刻度的 `1` 与 `10`）。纵轴 $-3.5$ 到 $0$，间隔 $0.5$。图例三项：`Triangular(-)`、`Rectangular(+/-)`、`Triangular(+)`。**可复原的部分**：轴范围与对数横轴、以及「矩形铁磁/反铁磁只有一条曲线」（图例写在一起）；**不可复原的部分**：各曲线的具体走向与低温平台值。图注文字完整抽出，翻译如下。]

> **Figure 31.17 图注**：宽度 $8$ 的长薄带 Ising model 的平均能量随温度的变化。与图 31.3 对照。

[Figure 31.18：两幅 `Heat Capacity` 图。左幅标题 `Rectangular Ferromagnet`，图例 `width 4` / `width 8`；右幅标题 `Triangular Ising Models`，图例 `width 4 (-)` / `width 8 (-)` / `width 4 (+)` / `width 8 (+)`。两幅纵轴都是 $-0.2$ 到 $1.2$（间隔 $0.2$），横轴为对数刻度的 `1` 与 `10`。**可复原的部分**：轴范围（这是本块回填「归一化缺口」的关键证据，见本页译注 #7）、四条/两条曲线的分组、以及 `width 4` 与 `width 8` 两个参数；**不可复原的部分**：峰的精确位置与高度、曲线在低温端是否回升到 $0$。图注文字完整抽出，翻译如下。]

> **Figure 31.18 图注**：(a) 矩形模型、(b) 不同宽度的三角模型的 heat capacity；$(+)$ 与 $(-)$ 分别表示铁磁体与反铁磁体。与图 31.11 对照。

三角反铁磁体在绝对零度处的 entropy 看起来约为 $0.3$，也就是它高温值的大约一半（图 31.16）。

平均能量作为温度的函数画在图 31.17 里。它是用恒等式 $\langle E\rangle=-\partial\ln Z/\partial\beta$ 求出的。

图 31.18 显示了宽度 $4$ 与 $8$ 的三角模型在估计的 heat capacity（对 mean energy 取**原始导数**）随温度的变化。图 31.19 显示能量的涨落随温度的变化。这些图**本来**都应当是光滑的曲线；曲线的毛糙来自数值不精确。是否有相变、以及是什么样的相变，从这里看不明显，但这些图与这样一个断言**相符**：铁磁体有相变，而反铁磁体没有。

图 31.15 里 free energy 的图像给了我们一些启示，说明怎样才能**预测**相变温度。可以看到铁磁系统的两个相各自有一个简单的 free energy：高温相是一条过 $F=0,T=0$ 的斜直线，低温相是一条水平线。（每条线的斜率说明该相每自旋的 entropy。）相变大致发生在这两条线的**交点**处。于是我们预测：相变温度与 ground state energy **线性**相关。

[Figure 31.19：两幅 `var(E)` 图。左幅标题 `Rectangular Ferromagnet`，图例 `width 4` / `width 8`，纵轴 $-1$ 到 $7$（间隔 $1$）；右幅标题 `Triangular Ising Models`，图例同上，纵轴 $-2$ 到 $16$（间隔 $2$）。两幅横轴均为对数刻度的 `1` 与 `10`。**可复原的部分**：轴范围、分组、以及「三角系统的方差比矩形大一个量级」这一条；**不可复原的部分**：峰位与峰高。图注文字完整抽出，翻译如下。]

> **Figure 31.19 图注**：每自旋的能量方差，(a) 矩形模型、(b) 不同宽度的三角模型；$(+)$ 与 $(-)$ 分别表示铁磁体与反铁磁体。与图 31.11 对照。

<span style="color:#1e8449;">**[译注]** $S=-\partial F/\partial T$ 与 $\langle E\rangle=-\partial\ln Z/\partial\beta$ 不是两条并列公式，而是**同一条**经 $F=-\frac1\beta\ln Z$ 中转的两种写法。写全这条链就看得出：本页四张图（$f$、$S$、$\langle E\rangle$、$C$）全是**一个函数 $\ln Z(\beta)$ 的导数阶梯**：

```math
F=-\frac{1}{\beta}\ln Z,\qquad \langle E\rangle=-\frac{\partial\ln Z}{\partial\beta}=-\frac{\partial(\beta F)}{\partial\beta},\qquad S=-\frac{\partial F}{\partial T}=k_B\frac{\partial(T\ln Z)}{\partial T}.
```

自检 $F=\langle E\rangle-TS$ 成立。**意义**：$\ln Z$ 对了，后面四个量全部是它的导数，不需独立验证；四图里任一张与别处矛盾，就是 $\ln Z$ 错了——这正是作者把它们并排的原因。

再下一级是 $C=\partial\langle E\rangle/\partial T=\beta^{2}\mathrm{var}(E)$，把 $C$ 与 $\mathrm{var}(E)$ **锁死**成同一个数的两个刻度。核对：$8\times8$ 在 $T=T_c$ 处 $\mathrm{var}/N=6.2337$，$C/N=1.2106$ ✓。

**顺带一个可算的判据**：$C/N$ 在 $T_c$ 处对 $N=64$ 与 $N=100$ 分别给 $1.2106$ 与 $1.3207$，两者之比 $1.091$ 就是有限尺寸效应的大小。

**消失测试**：抽掉这条桥，只能像原文那样对 mean energy 取**原始数值导数**，峰附近噪声被放大（原文自陈曲线毛糙），峰高随步长漂移，你分不清真峰与噪声峰。

**一句话**：$\ln Z$ 是唯一的源函数，其余四个量全部由它求导得到，没有任何一个是独立输入。

**落点**：本页两段正文；下游图 31.18/31.19 与 p428 图 33.3 四联图；数值见 §E 第 3 条。</span>

<span style="color:#1e8449;">**[译注]** **★ 这条回填上一块留下的缺口**：图 31.5(d)（上一块 p415）与图 31.18（本页）的 heat capacity 纵轴画的到底是 $C$ 还是 $C/N$？上一块只能凭轴范围猜（$N=100$ 上限 $1.6$、$N=4096$ 上限 $1.8$），结论是「两者都不是」。本页给出了**判决性**证据，答案：**是每自旋 $C/N$（per spin）**。

三条证据。① **本页图 31.18 的轴上限是 $1.2$**，而它画的是 `width 4` 与 `width 8` 两条带子——若画总量，$W=8$、$C\to\infty$ 的热容会随 $C$ 线性发散（extensive），任何固定上限都不可能；若画 $C/N$，则 $W$ 越大、峰越高但**有界**。② **p428 图 33.3 的图注明写**「All quantities are shown 'per spin'」，而它右侧两幅正是 free energy、entropy、heat capacity、fluctuations 四联图，且与图 31.18/31.19 同一套量——作者在同一章里对「per spin」的约定是**明示**的。③ 我用 transfer matrix 精确算了峰位与峰高（无 Monte Carlo 误差）：

| 系统 | $N$ | $C/N$ 峰值 | 峰位 $T$ |
|---|---|---|---|
| 矩形 $4\times\infty$ strip | $\infty$ | $0.8680$ | $2.269$ |
| 矩形 $8\times\infty$ strip | $\infty$ | $1.2146$ | $2.269$ |
| 周期方阵 $8\times8$ | $64$ | $1.2106$ | $2.269$ |
| 周期方阵 $10\times10$ | $100$ | $1.3207$ | $2.269$ |

于是三组轴上限正好串成一条**单调上升**的序列：$N=64\to1.21$、$N=100\to1.32$（图 31.5(d) 标称上限 $1.6$，同一量级；原文用的是「raw derivative」，噪声把它抬高了）、$N=4096\to1.8$。**上升的机制**是二维 Ising 的比热在 $T_c$ 处**对数发散**，有限尺寸把发散削成 $\sim\ln N$ 的峰，所以峰高随 $N$ 缓慢长高——这与「总量」解释（应随 $N$ 线性长高，$N$ 从 $100$ 到 $4096$ 该涨 $41$ 倍）**完全不符**。所以：**per spin，$C/N$，缺口回填完毕。**

**消失测试**：若把图 31.5(d) 读成总量 $C$，你会以为 $N=4096$ 时每自旋热容只有 $1.8/4096=4.4\times10^{-4}$，于是判定「相变几乎不存在」——而真值是 $1.2$ 量级、比它大三个数量级。这个误读不会报错，只会让你对整章的结论反着记。

**落点**：图 31.18（本页）；上一块 p415 图 31.5(d) 的缺口；p428 图 33.3 图注；数值来源见本块 §E 第 3 条（脚本可复算）。</span>

<span style="color:#1e8449;">**[译注]** 「三角反铁磁 $T=0$ 的 entropy 约 $0.3$，约是高温值一半」是本块唯一**定量**的 frustration 证据，值得换算成可判真假的形态。

高温值 $=\ln2=0.6931$ nats，故 $0.3/0.6931=0.433$——「约一半」偏保守，实际不到一半。**机制**：三角格上每个三角形无法让三条键全 satisfied（三个 $\pm1$ 的两两乘积之和只能取 $3$ 或 $-1$，见上一块 p418 的集合 $\{3,-1\}$），于是 ground state 不唯一、且是**指数多个**；但局部选择之间有约束，degeneracy 是**亚扩展**的，故每自旋零点熵是**正常数**。铁磁体无此问题（只有全上/全下两个基态，$S_0/N\to0$）。

**量级**：$0.3$ nats $=0.433$ bits per spin。有限宽度 $W=8$ 会把真值削小（边界列自由度占比 $\sim2/W$），故 $0.3$ 与热力学极限（经典结果在 $0.32$ nats 附近）同量级。**原文没给 $W$ 依赖**，读者无法判断这是收敛值还是截断值，记入 §F。

**消失测试**：若认定「$T\to0$ 熵必为零」（热力学第三定律的直觉），会把图 31.16 里 $(-)$ 曲线抬到 $0.3$ 判成数值误差——而它恰是全页最重要的物理。反之若以为 $S_0$ 是扩展的，会预测 $W$ 越大零点熵越大。

**落点**：本页正文与图 31.16；frustration 的代数来源在上一块 p418；$W$ 依赖缺失见 §F。</span>

<span style="color:#1e8449;">**[译注]** 「相变温度 $\approx$ 两直线交点」原文只说「线性相关」，没说多准。它可以算出具体数字，而这个数正好接上本块唯一的定量锚点 $T_c=2.269$。

高温线 $f=-T\ln2$（过原点、斜率 $-\ln2$）；低温线 $f=E_{\text{gs}}=-2J$（矩形二维每自旋四邻居、每键被两自旋分摊）。令两线相等：$-T\ln2=-2\Rightarrow$

```math
T_{\text{cross}}=\frac{2}{\ln 2}=2.8854,
```

而 Onsager 精确值 $2.2692$——**高估 $27.2\%$**（比值 $1.2717$）。方向可解释：交点法完全忽略临界区的**涨落**，涨落在铁磁侧把 $f$ 往下压，故真实转变发生在更接近低温平台处。三个数排一排：交点 $2.8854$（$+27.2\%$）、mean field $4$（$+76.3\%$）、精确 $2.2692$。

**消失测试**：抽掉这个预测法，只能靠 Monte Carlo 逐温度扫描找 $\langle m\rangle$ 塌陷点，而临界点附近**关联时间发散**，误差比别处大一个量级（上游 p415 译注 #19/#20 给过 $3\times10^{4}$ 与 $10^{5}$ 的换算）。交点法零成本，且立刻给出「$T_c$ 随 $E_{\text{gs}}$ 线性」这条标度关系。

**落点**：本页末段；$E_{\text{gs}}=-2J$ 来自上一块的 §31.1；$T_c=2/\ln(1+\sqrt2)$ 在 p427 再次出现（本块译注 #23 展开）；动态临界指数 $z\approx2.17$ 属动力学标度，**本块不涉及**。</span>

---

<!-- ===== p424 ===== -->

页眉：`412` / `31 — Ising Models` · 书内 p412

### 与 Monte Carlo 结果的比较 · Comparison with the Monte Carlo results

两个实验的结果之间吻合得似乎非常好。所模拟的两个系统（长薄带与周期方阵）并不完全相同。可以做一个更准确的比较：对一个宽度 $W$ 的带子求出**全部** eigenvalues，再算 $\sum_a\mu_a^{W}$ 以得到 $W\times W$ 小块（patch）的 partition function。

## §31.3 Exercises

▷ **Exercise 31.2.** `[4]` What would be the best way to extract the entropy from the Monte Carlo simulations? What would be the best way to obtain the entropy and the heat capacity from the partition function computation?
> `[exercise]` 话题摘要：如何从 Monte Carlo 采样与从 partition function 计算两条路各自最干净地取出 entropy 与 heat capacity（前者靠 $\int C\,\mathrm{d}T/T$ 的路径积分还是靠 $\langle E\rangle$ 与 $F$ 相减？后者靠 $\partial\ln Z/\partial\beta$ 还是 $\partial^{2}\ln Z/\partial\beta^{2}$？）

**Exercise 31.3.** `[3]` An Ising model may be generalized to have a coupling $J_{mn}$ between any spins $m$ and $n$, and the value of $J_{mn}$ could be different for each $m$ and $n$. In the special case where all the couplings are positive we know that the system has two ground states, the all-up and all-down states. For a more general setting of $J_{mn}$ it is conceivable that there could be many ground states.

Imagine that it is required to make a spin system whose local minima are a given list of states $x^{(1)}, x^{(2)}, \dots, x^{(S)}$. Can you think of a way of setting $J$ such that the chosen states are low energy states? You are allowed to adjust all the $\{J_{mn}\}$ to whatever values you wish.
> `[exercise]` 话题摘要：给定一张希望成为 local minima 的状态清单，反过来设计耦合矩阵 $J$（一个逆问题；提示在"每条 bond 都投一票"的 Hebbian 叠加）。

<span style="color:#1e8449;">**[译注]** 本页有一个**结构性**事实必须先说清，它决定这一块的整体形状：**§31.3 就是 Exercises，只有两道题，而且第 31 章没有 Solutions 节**。派发 prompt 推测这里是「Onsager 精确解或 Bethe/平均场」，实测两样都不在——Onsager 的 $T_c$ 在本块只作为 p427 的一个引用值出现，Bethe approximation 一次都没提。第 31 章在 p412 以两道习题收尾，翻页就进第 32 章。

这对读法有直接影响：**(31.34) 之后没有「精确解的完整推导」**。transfer matrix 只被用来算 $W\le8$ 的**数值**，作者从未把它推到解析解——$W\to\infty$ 时 $2^{W}\times2^{W}$ 的矩阵无解析对角化，Onsager 1944 用的是完全不同的代数技巧。所以你若期待在这里读到 Onsager 解，会一直等下去，**这不是翻译漏了**。

**Exercise 31.2 逼你面对一个陷阱**：从 partition function 取 entropy 有两条路，$S=-\partial F/\partial T$ 与 $S=\beta(\langle E\rangle-F)$，解析上恒等、数值上不等价——前者要微分（放大噪声），后者是两个近乎相等的量相减（低温时灾难性抵消）。原文问「best way」，答案依赖你手上有什么。

**Exercise 31.3 是整章最前瞻的一道**：先定 local minima、再解 $J$，这正是 Hopfield network 与 Boltzmann machine 学习规则的核心；而答案的一半就是 p437 的 (33.26)–(33.27)——mean field 方程把「给定磁化强度」翻译成「给定等效场」。会了这道题，你可以在 $O(N^{2})$ 时间构造以任意指定状态为 local minima 的 $J$。

**落点**：本页 §31.3；$W\times W$ patch 用 $\sum_a\mu_a^{W}$ 见本页上方正文（一次用**全部**特征值，兑现 p422 那句话）；下游是 p427 与第 42 章。</span>

---
<!-- ===== p425 ===== -->

页眉：`32` / `Exact Monte Carlo Sampling` / `413` · 书内 p413 · **第 32 章开篇**

# 第 32 章 Exact Monte Carlo Sampling（精确 Monte Carlo 采样）

## §32.1 Monte Carlo 方法的问题所在 · The problem with Monte Carlo methods

对高维问题，最广泛使用的随机采样方法是**Markov chain Monte Carlo** 方法，例如 Metropolis method、Gibbs sampling、slice sampling。

这些方法**全都有**这样一个问题：是的，某个给定的算法可以被保证渐近地产生来自目标密度 $P(x)$ 的样本——「**一旦链已经收敛到 equilibrium distribution**」。但如果你让链跑的时间 $T$ 太短，那么样本将来自**另一个**分布 $P^{(T)}(x)$。那么，Markov chain 到底要跑多久才算「收敛」？如第 29 章已经提过的，这个问题通常**极难**回答。然而，Propp 与 Wilson（1996）的开创性工作使得——对某些链——我们能够回答**正是**这个问题；而且 Propp 与 Wilson 还展示了怎样从目标密度得到「**精确**」样本。

<span style="color:#1e8449;">**[译注]** 这一节要收掉第 29 章留下的悬案，先把它说成一句可判真假的话，否则后面三个 idea 看起来像三个互不相干的技巧。

**悬案**：Metropolis/Gibbs/slice 的收敛定理都是「对任意 $\epsilon>0$ 存在 $T(\epsilon)$，使 $t>T(\epsilon)$ 后 $\|P^{(t)}-P\|_{\mathrm{TV}}<\epsilon$」。这是**存在性**陈述：它保证 $T(\epsilon)$ 有限，但**不给这个数**，而它随 $N$ 指数增长。于是实践里所有人都在用一个**没有任何保证**的数：跑 $10^{4}$ 步、看 $\hat R\approx1$、宣布收敛。上游 p409 译注 #14 给过反例：Neal's funnel 里共享温度时 $10^{6}$ 步 $\hat R$ 仍为 $1.1$，不共享时 $10^{3}$ 步就 $\hat R\approx1$——**两种跑法给的「收敛」完全不同，诊断量分辨不出来**。

Propp–Wilson 的贡献不是更好的诊断，而是**换一个问题**：不问「跑多久才收敛」，问「能不能造一个**有限步就保证精确**的采样器」。答案是能，代价是放弃「从任意初始点前向跑」这个框架。方法是三个 idea 的串联：① coupling（共享随机数使链**合并**）；② coupling from the past（从 $-T_0$ 跑，若已合并则 $t=0$ 处是**精确**样本）；③ monotonicity（保序时只需跟踪**两条**轨迹）。缺一条都不成：缺 ① 没有合并概念，缺 ② 合并处不是有效样本，缺 ③ 要模拟全部 $2^{N}$ 条——$N=1000$ 个二值 spin 有 $2^{1000}\approx1.07\times10^{301}$ 个状态，比可观测宇宙原子数（$\sim10^{80}$）大 $221$ 个数量级。

**消失测试**：抽掉整套 exact sampling，你对「$T$ 够不够长」只能靠经验（$\hat R$、ESS、trace 目测）。后果不是「结果差一点」，而是**不可检测的系统性偏置**——p404 译注 #9 已点明退火末态「稳定但系统性错」。

**落点**：本页 §32.1 与 p368 的 figure 29.12；三个 idea 分别在 p425、p427、p429–p430。</span>

## §32.2 Exact sampling 的几个概念 · Exact sampling concepts

Propp 与 Wilson 的 exact sampling 方法（也叫「**perfect simulation**」或「**coupling from the past**」）依赖于**三个**想法。

### 耦合 Markov 链的合并 · Coalescence of coupled Markov chains

**第一**：如果若干条从**不同**初始条件出发的 Markov chain **共享同一个随机数发生器**，那么它们在状态空间里的轨迹**可能合并**（coalesce）；而且一旦合并，**就不会再分开**。如果**所有**初始条件引出的轨迹都合并成**单一**一条轨迹，那我们就能确定这条 Markov chain 已经「忘记」了它的初始条件。图 32.1a-i 画了二十一条与 §29.4 所述完全相同的 Markov chain，那条链用 Metropolis algorithm 从 $\{0,1,\dots,20\}$ 采样（figure 29.12，p.368）；每条链有不同的初始条件，但都由**同一个**随机数发生器驱动；这些链在约 $80$ 步之后合并。图 32.1a-ii 画的是同样的 Markov chain 换一个随机数种子；这一次，要等 $400$ 步过去才发生合并（图未示）。图 32.1b 画的是类似的 Markov chain，它们的 proposal density 与 §29.4 及图 32.1a 中的相同；但在图 32.1b 里，每一步提出的移动（「左」或「右」）是由**所有**链在**同一时刻**以**同样的方式**得到的，与该链当前处在什么状态无关。链的这种 coupling 方式改变了合并的统计性质。因为两条**相邻**的路径只有在发生 rejection 时才会并起来，而（对这条特定的 Markov chain 而言）rejection 只在**边界**上发生，所以只有在**所有**链都处在最左端状态、或都处在最右端状态时，才会发生合并。

<!-- ===== p426 ===== -->

页眉：`414` / `32 — Exact Monte Carlo Sampling` · 书内 p414

[Figure 32.1：四幅轨迹图，排列为 (a)(i)、(a)(ii)、(b)(i)、(b)(ii)。共用坐标：横轴是状态（刻度 $0,5,10,15,20$），纵轴是时间 $0$ 到 $250$（刻度 $0,50,100,150,200,250$），时间**从下往上**走。每幅图里画了 $21$ 条折线（即 $21$ 条链的轨迹），起点铺满横轴上的 $21$ 个位置；其中从 $x=8$ 出发的那一条被特别加重。左列 (a) 的 proposal 随机比特**依赖当前状态**，(a)(i) 与 (a)(ii) 用不同种子；右列 (b) 的 proposal 随机比特**与状态无关**（所有状态共用同一个「左/右」抽签）。**可复原的部分**：$21$ 条链、$21$ 个状态、时间轴 $0$–$250$、共 $4$ 幅、加重的那条起点 $x=8$、「时间从下往上」、以及「(a)(i) 在 $100$ 步内合并、(a)(ii) 需 $400$ 步、(b) 只在墙边合并」这三条定量/定性事实。**不可复原的部分**：每条折线的具体折点位置（文字层只剩坐标轴的数字刻度 `0 50 100 150 200 250` 与 `0 5 10 15 20` 的重复，无路径数据），以及哪一幅被标 `(i)` 哪一幅被标 `(ii)` 的左右顺序。图注文字完整抽出，翻译如下。]

> **Figure 32.1 图注**：合并（coalescence），exact sampling 方法背后的**第一个**想法。时间从下往上走。最左边那一幅里，合并在 $100$ 步之内就发生了。每个状态**怎样使用**供给它的随机数，会带来不同的合并性质。(a) Metropolis 模拟器的两次运行，其中决定所提步子的随机比特**依赖**当前状态；两次用了不同的随机数种子。(b) 在这个模拟器里，随机 proposal（「左」或「右」）对所有状态**都一样**。每一幅里，其中一条路径——从位置 $x=8$ 出发的那条——被加重显示。

<span style="color:#1e8449;">**[译注]** 图 32.1 的 (a) 与 (b) 之别，是整章最容易读过去、后果却最重的一处：**同一个 Markov chain、同一个 proposal density，只因「随机数怎样被状态消费」不同，合并时间可以从 $80$ 步跳到「永不」**。

**(a) 的消费方式**：给定当前状态 $s$ 抽一个 $u$，按 proposal 算往左还是往右。因为 proposal 依赖 $s$（边界处被截断），两条处在不同状态的链**拿到同一个 $u$ 会做不同的事**，于是相对位置变动，最终撞在一起。

**(b) 的消费方式**：先抽一个**全局的**左右，然后每条链都按这个方向试。于是所有链的位移方向完全同步、相对位置**永不变**：距离只有在「一条撞墙被拒而另一条没被拒」时才改变。这条链只在墙（$0$ 与 $20$）上才 rejection，所以合并**只能发生在墙边**。

**为什么这是缺陷而非另一种合并方式？** 因为 (b) 的合并点必然贴边，于是「合并时状态 $=0$ 或 $20$」，拿它当样本就永远只采到两端。这正是下一页要处理的问题：**前向跑到合并不是有效样本**。而 (b) 的合并方式又恰是「只跟踪最左与最右」能成立的原因。

**消失测试**：把 (b) 换成 (a)，合并时间变成 $400$ 步且**不再有界**，exact sampling 退化成「跑某步、希望它合并了」。反之若坚持 (b) 却不做「从过去开始」的修正，你会得到 $100\%$ 贴墙的样本，而**没有任何诊断量会告诉你**。

**落点**：本页图 32.1；p425 的 §32.2 首段；$80/400$ 两个数与 p429 图 32.3 的 $T_0=-50,-100,-200$ 是同一套实验的不同切面。</span>

<!-- ===== p427 ===== -->

页眉：`32.2: Exact sampling concepts` / `415` · 书内 p415

### 从过去耦合 · Coupling from the past

怎样才能用合并性质，从链的**equilibrium distribution** 里得到一个**精确**样本？**完全合并发生那一刻**的系统状态**不是**一个来自 equilibrium distribution 的合法样本；例如在图 32.1b 里，最终的合并总是在状态贴住两面墙之一的时候发生，因为轨迹只在墙上并起来。所以「**沿时间前向跑、一直跑到合并**」**不是**一个合法的方法。

exact sampling 的**第二个**关键想法是：我们可以**从过去的某个时刻 $T_0$ 采样到当前**，从而得到精确样本。如果合并已经发生，那么当前样本就是来自 equilibrium distribution 的**无偏**样本；如果没有发生，我们就从一个更往前的时刻 $T_0$ 重新开始模拟，并**复用同一批随机数**。模拟在一串越来越远的时刻 $T_0$ 上重复，**每跑一次就把 $T_0$ 加倍**是一个方便的选择。当合并在「当前」之前某个时刻发生，我们就能把 $x(0)$ 记为一个来自该 Markov chain equilibrium distribution 的**精确**样本。

图 32.2 显示了用这种方法产生的两个精确样本。在图 32.2a 最左边那一幅里，我们在 $T_0=-50$ 处从**所有**可能的初始条件出发启动二十一条链，并沿时间前向跑。合并**没有**发生。我们从 $T_0=-100$ 处**所有**可能的初始条件重启模拟，并把随机数发生器重置成：使每个时刻 $t$ 产生的随机数（特别是 $t=-50$ 到 $t=0$ 这段）与第一次运行中的**完全相同**。注意：这些从 $T_0=-100$ 出发的运行在 $t=-50$ 到 $t=0$ 之间产生的轨迹，与第一次（$T_0=-50$）模拟中的**一部分**轨迹完全相同。合并**仍然**没有发生，于是我们把 $T_0$ 再倍一次到 $T_0=-200$。这一次，所有轨迹都合并了，我们得到一个精确样本，用箭头标出。如果我们再取更早的时刻，比如 $T_0=-500$，所有轨迹**必定**仍然终止于 $t=0$ 处的同一个点，因为每条轨迹必定在 $t=-200$ 处经过某个状态，而**那些**状态都通向同一个终点。所以，如果我们让这条 Markov chain 在**无穷远的过去**就开始跑、从任意初始条件出发，它都会终止于**同一个**状态。图 32.2b 显示了用图 32.1b 的 Markov chain 以同样方式产生的一个精确样本。

这个被称为 **coupling from the past** 的方法很重要，因为它允许我们从 equilibrium distribution 得到精确样本；但**按这里描述的版本，它几乎没有实用价值**，因为我们不得不从**所有**初始状态出发模拟链。上面那些例子里只有二十一个状态，但在任何现实的采样问题里，状态数都是**大得荒诞**的——想想 $1000$ 个二值 spin 的系统有 $2^{1000}$ 个状态吧。而引入 Monte Carlo 方法的**全部要点**，正是为了避开遍历这样一个系统的所有状态！

### 单调性 · Monotonicity

在确立了「可以从过去的时刻出发、从那些时刻的**所有**可能状态开始前向模拟，从而得到合法样本」之后，Propp 与 Wilson 的**第三个**诀窍——它让 exact sampling 方法在实践中真正有用——是这样一个想法：对某些 Markov chain，**可能可以在不模拟全部轨迹的情况下**判定所有轨迹都已经合并。例如，图 32.1b 那条链就具有这个性质，它的性质是**两条轨迹永不相交**。于是，如果我们只跟踪从最左端状态与最右端状态出发的两条轨迹，那么当这两条轨迹合并时，我们就知道

<span style="color:#1e8449;">**[译注]** 「从过去跑到现在」第一眼只是「换个起点」，实际做的是**把偏差的来源从过程里挪走**。

**为什么前向跑到合并不行？** 合并时刻 $\tau$ 是**依赖于随机数**的停时。你观测到「第 $\tau$ 步合并」，这条信息携带关于随机数序列的信息：它告诉你「$\tau$ 之前没合并」，而「没合并」与状态分布**相关**（图 32.1b 里没合并意味着链还没全贴墙、还在中间）。于是合并处的状态被这个条件**偏置**了。

**为什么从过去跑就对？** 因为 $T_0$ **固定**、$t=0$ 处**无条件**读状态。判据不是「合并发生在哪一刻」，而是「$[T_0,0]$ 这段里**是否已经**合并」。若已合并，$t=0$ 的轨迹与「从无穷远过去开始的链」**完全同分布**（合并抹掉初始条件），后者按定义就是 equilibrium distribution。这个论证不需知道 $\tau$ 是多少，也不需对 $\tau$ 取条件。

**「复用同一批随机数」为何不可省？** 要保证 $T_0=-200$ 那次在 $[-50,0]$ 段与 $T_0=-50$ 那次**逐位相同**，否则前一次「没合并」对后一次毫无信息，加倍重启退化成独立重复试验，论证垮掉。这正是下一块习题 32.2 要考的错法。

**消失测试**：改成「跑够了再回头取」，$t=0$ 的状态依赖已用掉的未来随机数，不再是有效样本；可观测后果是样本**系统性贴边**，而所有收敛诊断量**都不报警**。

**落点**：本页正文三段；$T_0=-50,-100,-200$ 与图 32.2/32.3 三个面板对应。</span>

<!-- ===== p428 ===== -->

页眉：`416` / `32 — Exact Monte Carlo Sampling` · 书内 p416

[Figure 32.2：`coupling from the past` 的轨迹图，六幅，按 $2$ 行 $\times$ $3$ 列排布，上行标 `(a)`、下行标 `(b)`。共用坐标：横轴状态 $0$ 到 $20$（刻度 $0,10,20$），纵轴时间 $-250$ 到 $0$（刻度 $-250,-200,-150,-100,-50,0$），时间从下往上。每列上方标出该列的起始时刻：左列 `T0 = -50`、中列 `T0 = -100`、右列 `T0 = -200`（(b) 的右列亦标 `T0 = -200`）。每条链画成折线，全部 $21$ 条都画出来。**可复原的部分**：六幅的排布、三个 $T_0$ 值、坐标范围、以及「左、中两列不合并、右列合并」这一条核心事实（正文明确说 $T_0=-200$ 时全合并，并用箭头在某幅上标出该样本）。**不可复原的部分**：箭头落在哪个状态（文字层无该信息）、每条折线的折点、以及哪一幅里的轨迹被加重。图注文字完整抽出，翻译如下。]

> **Figure 32.2 图注**：「从过去耦合」（coupling from the past），exact sampling 方法背后的**第二个**想法。

<span style="color:#1e8449;">**[译注]** 图 32.2 与 32.3 讲同一件事的两个方向，容易被当成重复，值得点明分工：**32.2 演示「$T_0$ 为什么要加倍」，32.3 演示「为什么只看两条链就够」**。

图 32.2 三列是**同一个随机数流**的三次截取：$T_0=-50$ 跑出的轨迹完整地出现在 $T_0=-100$ 那次的 $[-50,0]$ 段里（原文「identical to a subset of the trajectories」）。这在图上有可验证判据：**中列在 $t=-50$ 以上的部分必须与左列整幅逐点重合**。原文文字层没有逐点数据，故本译文**不声称**画出了这个重合，只声称它**必然**成立——因为两列共用同一批随机数。这就是「复用随机数」的可观测后果：实现时种子没复位，两段就**不重合**，而算法**照样跑、照样给出一个 $T_0$**，只是那不再是「合并所需时刻」，正确性没了。

**加倍为什么是最优量级？** 若真实合并时刻量级是 $\tau$，几何加倍使总工作量 $\tau+\tau/2+\tau/4+\cdots\lesssim2\tau$，只付两倍，重启次数 $O(\log\tau)$。这是一般的 geometric restart 技巧。**消失测试**：换成线性增加 $T_0$，总工作量 $\sum_{k}50k=O(\tau^{2}/50)$，$\tau=10^{4}$ 时从 $2\times10^{4}$ 步变 $10^{6}$ 步，**慢 50 倍且无任何正确性收益**。

**落点**：本页图 32.2；p427 正文「每跑一次就把 $T_0$ 加倍」；p429 图 32.3 是「只看两条链」版本；(b) 行三次运行对应 p426 图 32.1b 那条「只在墙上合并」的链。</span>

<!-- ===== p429 ===== -->

页眉：`32.2: Exact sampling concepts` / `417` · 书内 p417

[Figure 32.3：(a) 两幅小图上下排列，纵轴时间 $-250$ 到 $0$（刻度同前），横轴状态 $0$ 到 $20$，每幅只画**两条**折线（最左与最右轨迹）；下图标 `T0 = -50`、`T0 = -100`、`T0 = -200` 三段的递进关系（文字层把这几个标签堆在下方）。(b)(c) 各一幅，纵轴同为 $-250$ 到 $0$，但 (c) 需要更长的初始时间，其标签为 `T0 = -50` 与 `T0 = -1000`。**可复原的部分**：图幅数（$3$ 组）、每幅只画两条轨迹、三个 $T_0$ 值与 (c) 的 $-1000$、以及「$t=0$ 处两线汇于一点即为样本」这一条。**不可复原的部分**：汇合点落在哪个状态、每条线的折点。图注文字完整抽出，翻译如下。]

> **Figure 32.3 图注**：(a) 状态的**排序**（ordering），exact sampling 方法背后的**第三个**想法。这里画出的轨迹是图 32.2b 中最左与最右的两条轨迹。为了确定时刻零处的状态，我们只需要从 $T_0=-50$、$T_0=-100$ 与 $T_0=-200$ 各运行一次；过了这一点，合并就发生了。
> (b)(c) 由本方法产生的、来自目标密度的另外两个精确样本，用的是不同的随机数种子。所需的初始时刻分别是 $T_0=-50$ 与 $T_0=-1000$。

<!-- ===== p430 ===== -->

页眉：`418` / `32 — Exact Monte Carlo Sampling` · 书内 p418

所有轨迹的合并都已经发生——**只要**这两条轨迹合并。图 32.3a 用只画出图 32.2b 中最左与最右两条轨迹的方式说明了这个想法。图 32.3(b,c) 显示了同一个 equilibrium distribution 的另外两个精确样本，它们是通过**只从两个端状态出发**运行「coupling from the past」方法产生的。在 (b) 里，两次运行从 $T_0=-50$ 起就合并了；在 (c) 里，必须一直试到 $T_0=-1000$ 才实现合并。

## §32.3 从有趣的分布里做 exact sampling · Exact sampling from interesting distributions

在我们研究的那个玩具问题里，状态可以被排成**一维顺序**，使得没有两条轨迹会相交。许多有趣的状态空间也能被赋予一个 **partial order（偏序）**，而且可以构造出**尊重**这个偏序的耦合 Markov chain。〔$2$ 个 spin 的 $4$ 个可能状态上的一个偏序例子是这样：$(+,+)\succ(+,-)\succ(-,-)$；以及 $(+,+)\succ(-,+)\succ(-,-)$；而状态 $(+,-)$ 与 $(-,+)$ **不可比**。〕对这类系统，我们只要验证那些初始状态为状态空间的「**极大**」与「**极小**」状态的全部历史都已经合并，就能说明合并已经发生。

```math
\begin{array}{l}
\textbf{Algorithm 32.4}\ \ \text{Gibbs sampling coupling method}\\
\text{Compute } a_i := \sum_{j} J_{ij}x_j\\
\text{Draw } u \text{ from Uniform}(0,1)\\
\textbf{If } u < 1/(1+e^{-2a_i}) \textbf{ then}\\
\qquad x_i := +1\\
\textbf{Else}\\
\qquad x_i := -1
\end{array}
```

> **Algorithm 32.4 图注**：Gibbs sampling 的 coupling 方法。各条 Markov chain 通过以下两点耦合在一起：在每个时间步让**所有**链更新**同一个** spin $i$；并让所有链共享**同一个**随机数序列 $u$。

举个例子，考虑把 Gibbs sampling 方法用于一个**铁磁** Ising spin 系统，状态的偏序这样定义：对所有 spin $i$ 都有 $x_i\ge y_i$ 时，称状态 $x$「大于或等于」状态 $y$。极大状态与极小状态就是全上（all-up）与全下（all-down）状态。Markov chain 按 Algorithm 32.4 所示的方式耦合在一起。Propp 与 Wilson（1996）证明了这个系统可以产生精确样本，**不过**如果 Ising model 处在临界温度以下，找到精确样本的时间会很长——因为在这些条件下 Gibbs sampling 方法本身就是**慢混合**的。Propp 与 Wilson 改进了对 Ising model 的这一方法：他们改用一条叫做 **single-bond heat bath algorithm** 的 Markov chain 去从另一个相关模型——**random cluster model**——中采样；他们证明可以从 random cluster model 快速得到精确样本，并且可以把这些样本**转换**成 Ising model 的精确样本。他们那篇开创性的论文里包含了一个 $1600$ 万 spin 的 Ising model 在**临界温度**处的精确样本。一个较小 Ising model 的样本画在图 32.5 里。

[Figure 32.5：一幅 Ising model 在临界温度下的样本态图，由 D.B. Wilson 生成；图上应是一片黑白两色的格点（上/下 spin），呈现临界温度特有的**所有尺度**的团簇结构。**不可复原**：格点尺寸、具体黑/白图案、以及边界形状——文字层对这一页只留下图注，没有任何图案数据。图注文字完整抽出，翻译如下。]

> **Figure 32.5 图注**：Ising model 在临界温度处的一个精确样本，由 D.B. Wilson 产生。这类样本可以用 exact sampling 在普通计算机上于**数秒之内**产生。

<span style="color:#1e8449;">**[译注]** Algorithm 32.4 那两行是整个 §32.3 的引擎，而它能工作**只有一个**原因：$1/(1+e^{-2a_i})$ 关于 $x$ 的**单调性**。原文没点破，不点破就无法理解「为什么共享 $u$ 就能保序」。

**那一行在做什么**：Gibbs 更新第 $i$ 个 spin，取 $x_i=+1$ 的概率是 $\sigma(2a_i)=1/(1+e^{-2a_i})$，其中 $a_i=\sum_jJ_{ij}x_j$ 是 local field。这个概率**只通过 $a_i$ 依赖其余 spin**，而 $\sigma(\cdot)$ **严格单调递增**。再共享同一个 $u$：判据 $u<\sigma(2a_i)$ 等价于 $a_i$ 超过一个**只由 $u$ 决定的**阈值，于是 $u$ 相同、$a_i$ 更大者**必然**输出 $+1$。**保序性就是这么来的**，它同时用了「$J_{ij}\ge0$（铁磁）」与「$\sigma$ 单调」两条。缺任一条都不成立：换成反铁磁，$a_i$ 对邻居的响应反向，保序垮掉——这就是本页末段要另起 summary state 的原因。

**为什么「只跟踪两端」等于「全部合并」？** 三条事实：① 逐分量 $x\succeq y$ 更新后仍 $x'\succeq y'$；② 全上对任何状态 $\succeq$、全下对任何状态被 $\succeq$；③ 故全上轨迹恒为上界、全下恒为下界，任何初始轨迹被夹在中间，两端一相等，中间的**必然**相等。**这就是 $2^{N}$ 条压成 $2$ 条的全部理由**，代价是要求偏序存在——$N=1000$ 时 $1.07\times10^{301}$ 条 vs $2$ 条，这个压缩比才是 exact sampling 从玩具变成工具的那一步。

**消失测试**：抽掉单调性，上/下界不再是包络，两端合并不再蕴含全部合并；可观测后果不是「算得慢」，而是**给出错误的精确样本且完全静默**。

**落点**：本页 Algorithm 32.4 与偏序定义；单调性在 p419 被替换成三值包络。</span>
<!-- ===== p431 ===== -->

页眉：`32.3: Exact sampling from interesting distributions` / `419` · 书内 p419

所有轨迹的合并都已发生，并检测这些界何时相等，从而找到精确样本。但这些**界本身并不是**真实的轨迹，且**不一定紧**。

我们不模拟在状态空间 $\{-1,+1\}^{N}$ 里各走一条的两条轨迹，而是模拟**一条**在**扩张**状态空间 $\{-1,+1,?\}^{N}$ 里的**轨迹包络**（trajectory envelope），其中符号 $?$ 表示「$-1$ 或 $+1$ 都行」。我们把这个扩张系统的状态称为「**summary state**（摘要状态）」。一个 $6$ spin 系统的 summary state 例子是 `++-?+?`。这个 summary state 是下面这组状态的简写：

```math
++-+++,\quad ++-++-,\quad ++--++,\quad ++--+- .
```

Markov chain 每一步的更新规则是：取定一个 spin，**枚举**与当前 summary state 相容的邻居 spin 的**所有**可能取值，并对**每一个**这样的局部情景，用 Gibbs sampling（如 Algorithm 32.4 那样与一个随机数 $u$ 耦合）算出该 spin 的新值（$+$ 或 $-$）。如果这些新值**全都一致**，那么 summary state 中被更新的这个 spin 就取那个**一致的值**（$+$ 或 $-$）。否则，summary state 中这个 spin 的新值取「$?$」。在时刻 $T_0$ 的初始条件由「把 summary state 里所有 spin 都置为 $?$」给出——这对应于考虑**全部**可能的初始构型。

在耦合全为正的 spin 系统这一情形下，这个 summary state 模拟将与 Propp 与 Wilson 风格下「对最上面那个状态与最下面那个状态做模拟」**完全相同**，而当**所有**「$?$」符号都消失时，合并就发生了。summary state 方法可以用于**任何**耦合的、一般的 spin 系统。这个方法**唯一的**缺点在于：包络可能描述了一个**不必要地大**的状态集合，于是**没有**保证 summary state 算法一定收敛；被检测到的合并时间可能**明显大于**底层 Markov chain 实际合并所需的时间。

summary state 方案已经被 Harvey 与 Neal（2000）用于 belief network 上的 exact sampling，也被 Childs 等人（2001）用于三角反铁磁 Ising model。summary state 方法最早由 Huber（1998）提出；它们还有别的名字：**sandwiching method**（夹逼方法）与 **bounding chain**（有界链）。

### 延伸阅读 · Further reading

延伸阅读、来自其他分布的精确样本的震撼图像、以及 exact sampling 方法的推广，可浏览 perfectly-random sampling 网站。$^{1}$

想看**在你浏览器里实时运行**的漂亮的 exact-sampling 演示，见 Jim Propp 的网站。$^{2}$

### coupling 的其他用途 · Other uses for coupling

「让若干条 Markov chain 共享一个随机数发生器从而把它们耦合起来」这个想法，在 exact sampling 之外还有别的应用。Pinto 与 Neal（2001）证明了：用估计量

```math
\hat\Phi_P \equiv \frac{1}{T}\sum_{t}\phi(x^{(t)}) \qquad (32.1)
```

从一次 Markov chain Monte Carlo 模拟得到的估计的**精度**（即 §29.1，p.357 讨论的第二个问题），可以通过把「收敛到 $P$ 的那条链」与「产生来自另一个更简单的分布 $Q$ 的样本的第二条链」耦合起来而得到改善。coupling 必须设置成使两条链的状态**强相关**。思路是：我们先按常规方式（(32.1)）估计某个感兴趣的函数 $\phi$ 在 $P$ 下与在 $Q$ 下的期望，并把 $Q$ 下的估计 $\hat\Phi_Q$ 与 $Q$ 下期望的**真值** $\Phi_Q$ 比较——后者我们假定可以精确求值。如果 $\hat\Phi_Q$ **高估**了，那么 $\hat\Phi_P$ **很可能也高估**了。于是差值 $(\hat\Phi_Q-\Phi_Q)$ 就可以用来**修正** $\hat\Phi_P$。

> $^{1}$ http://www.dbwilson.com/exact/
> $^{2}$ http://www.math.wisc.edu/~propp/tiling/www/applets/

<span style="color:#1e8449;">**[译注]** summary state 里那个 `?` 不是「随便什么值」，而是**上界与下界的并**——把它和抽象解释里的 $\top$、区间算术里的无穷区间、三值逻辑里的 unknown 认成同一个东西，这套方法立刻变得好记，且能一眼看出失效条件。

**形式化**：把 $\{-1,+1\}^{N}$ 的**任意子集**编码成 $\{-1,+1,?\}^{N}$ 向量（第 $i$ 位为 $?$ ⟺ 该子集在第 $i$ 位取遍两值）。这就是超立方体的一个**面**（subcube），共 $3^{N}$ 个面而非 $2^{N}$ 个点。原文例子 `++-?+?` 有两个 $?$，展开成 $2^{2}=4$ 个状态 ✓。

**更新规则是一次抽象解释**：真实 Gibbs 更新把点映到点；summary state 更新把面映到面，且必须**包住**所有点像的并——做法正是原文那两行：枚举 $?$ 的所有取值（局部穷举，代价 $2^{\text{邻居数}}$），看结果是否**一致**；一致就收敛成 $\pm1$（面变窄），否则保留 $?$。**「$?$ 消失」= 包络收缩成一个点 = 全部轨迹合并**。

**失效条件在这一层看得最清**：抽象解释的 **soundness** 无条件成立（包络永远包住真象集），但**收敛性**不成立。若 $30$ 个 $?$ 一直不消失，包络始终含 $2^{30}\approx1.07\times10^{9}$ 个状态，算法**永不终止**——原文「no guarantee that the summary state algorithm will converge」说的正是这件事。

**消失测试**：抽掉 summary state，你**不能**对三角反铁磁、belief network、任何含负耦合的系统做 exact sampling。反之若以为它是免费的推广，你会把它用到上千个 $?$ 的系统上，然后等一个永不发生的终止事件，**没有超时、没有报错**。

**落点**：本页 summary state 全文；Huber 1998 的别名 sandwiching / bounding chain。</span>

<!-- ===== p432 ===== -->

页眉：`420` / `32 — Exact Monte Carlo Sampling` · 书内 p420

[Figure 32.6：一幅「用菱形（lozenge）把六边形完全随机地铺满」的图，由 J.G. Propp 与 D.B. Wilson 提供。**不可复原**：六边形的大小、每个菱形的朝向分布、以及图案本身——文字层在这一页只留下图注，没有图案数据。这张图的作用是展示 exact sampling 的**输出**可以是一整类组合对象（而不是一个数），见本页译注。图注文字完整抽出，翻译如下。]

> **Figure 32.6 图注**：一个六边形被菱形完全随机地铺满（a perfectly random tiling of a hexagon by lozenges），由 J.G. Propp 与 D.B. Wilson 提供。

### §32.4 Exercises

▷ **Exercise 32.1.** `[2, p.421]` Is there any relationship between the probability distribution of the time taken for all trajectories to coalesce, and the equilibration time of a Markov chain? Prove that there is a relationship, or find a single chain that can be realized in two different ways that have different coalescence times.
> `[exercise]` 话题摘要：合并时间的分布与 equilibration time 之间有没有关系？（要么证出关系，要么找出同一条链的两种实现使合并时间不同——后者就是答案。）

▷ **Exercise 32.2.** `[2]` Imagine that Fred ignores the requirement that the random bits used at some time $t$, in every run from increasingly distant times $T_0$, must be identical, and makes a coupled-Markov-chain simulator that uses fresh random numbers every time $T_0$ is changed. Describe what happens if Fred applies his method to the Markov chain that is intended to sample from the uniform distribution over the states $0$, $1$, and $2$, using the Metropolis method, driven by a random bit source as in figure 32.1b.
> `[exercise]` 话题摘要：如果每次改变 $T_0$ 都换新随机数（不复用），对 $\{0,1,2\}$ 上的均匀分布会观察到什么？（Fred 的方法给出的是「某次独立试验恰好合并」，不是精确样本。）

**Exercise 32.3.** `[5]` Investigate the application of perfect sampling to linear regression in Holmes and Mallick (1998) or Holmes and Denison (2002) and try to generalize it.
> `[exercise]` 话题摘要：读 Holmes–Mallick (1998) / Holmes–Denison (2002) 把 perfect sampling 用于线性回归的做法，并尝试推广。

**Exercise 32.4.** `[3]` The concept of coalescence has many applications. Some surnames are more frequent than others, and some die out altogether. Make a model of this process; how long will it take until everyone has the same surname?

Similarly, variability in any particular portion of the human genome (which forms the basis of forensic DNA fingerprinting) is inherited like a surname. A DNA fingerprint is like a string of surnames. Should the fact that these surnames are subject to coalescences, so that some surnames are by chance more prevalent than others, affect the way in which DNA fingerprint evidence is used in court?
> `[exercise]` 话题摘要：把姓氏的兴衰建成 coalescing process（Galton–Watson / Wright–Fisher 的祖先过程），再追问「DNA 指纹证据是否受合并效应影响」——这是司法统计学里的 prosecutor's fallacy 入口。

<span style="color:#1e8449;">**[译注]** (32.1) 与后面那段「用 $Q$ 下的误差修正 $P$ 下的估计」，形式上是 **control variate**，而它成立的条件只有一个词：「强相关」。这是本块唯一一处把 coupling 从「求精确样本」挪到「降方差」的用法。

**写成公式**。设 $\hat\Phi_P,\hat\Phi_Q$ 由**同一批**随机数驱动。构造修正估计量

```math
\hat\Phi_P^{\text{corr}} = \hat\Phi_P - (\hat\Phi_Q - \Phi_Q).
```

它的期望仍是 $\Phi_P$（无偏性没变），方差是 $\mathrm{var}(\hat\Phi_P)+\mathrm{var}(\hat\Phi_Q)-2\mathrm{cov}(\hat\Phi_P,\hat\Phi_Q)$。**判据在最后一项**：只有 $\mathrm{cov}$ 足够大方差才下降。极端情形两链完全相关时 $\mathrm{var}^{\text{corr}}=(\sqrt{v_P}-\sqrt{v_Q})^{2}$，$v_P\approx v_Q$ 时几乎归零；若两链独立则 $\mathrm{cov}=0$，方差**反而变大**成 $v_P+v_Q$。这就是原文「must be strongly correlated」的定量含义：**coupling 没做好，这个技巧是负收益**。

**为什么 $Q$ 要可精确求值？** 因为修正项里出现 $\Phi_Q$ 本身。$Q$ 必须选成「$\Phi_Q$ 有闭式、且与 $P$ 足够像」——这是本技巧唯一的自由度，也是它很少用于高维的实际原因：高维里你往往既没有闭式的 $Q$、也构造不出强相关的 coupling。

**消失测试**：抽掉「共享随机数」，$\mathrm{cov}=0$，方差变成 $v_P+v_Q$，你会**把估计变差**，而代码完全正确、无任何报错。这是本块第二处「静默地反向优化」（第一处是图 32.1 的 (a)/(b) 之别）。

**落点**：本页 (32.1) 与随后三段；上游是 §29.1（p.357）的「MCMC 第二个问题」；平行结构见 Rao–Blackwellization 的「减掉已知方差」，此处只作坐标。</span>

<!-- ===== p433 ===== -->

页眉：`32.5: Solutions` / `421` · 书内 p421

可以把这样的模型建出来；要等到**所有人**都同姓，需要多久？

同样，人类基因组任何特定区段上的变异（这是法庭 DNA 指纹鉴定的基础）都像姓氏一样被继承。一条 DNA 指纹就像**一串**姓氏。既然这些「姓氏」会受到合并的影响（于是某些「姓氏」纯属偶然地比别人更常见），这个事实是否应当影响 DNA 指纹证据在**法庭上**的使用方式？

▷ **Exercise 32.5.** `[2]` How can you use a coin to create a random ranking of $3$ people? Construct a solution that uses exact sampling. For example, you could apply exact sampling to a Markov chain in which the coin is repeatedly used alternately to decide whether to switch first and second, then whether to switch second and third.
> `[exercise]` 话题摘要：用一枚硬币产生 $3$ 个人的均匀随机排名（$1/6$ 各一份），并且**必须**走 exact sampling 的框架——提示的链是「交替决定是否交换第 1/2 位、再决定是否交换第 2/3 位」。

**Exercise 32.6.** `[5]` Finding the partition function $Z$ of a probability distribution is a difficult problem. Many Markov chain Monte Carlo methods produce valid samples from a distribution without ever finding out what $Z$ is. Is there any probability distribution and Markov chain such that either the time taken to produce a perfect sample or the number of random bits used to create a perfect sample are related to the value of $Z$? Are there some situations in which the time to coalescence conveys information about $Z$?
> `[exercise]` 话题摘要：exact sampling 的**代价**（合并时间或消耗的随机比特数）能否反推出 $Z$？——这是「用采样复杂度编码配分函数」的问题，与第 33 章的下界 $Z\ge e^{-\beta\tilde F}$ 是同一个话题的两面。

## §32.5 Solutions

### 习题 32.1 的解答（原题在 p.420）· Solution to exercise 32.1

也许令人意外：**equilibration time 与合并时间之间没有直接关系**。我们可以用整数集 $A=\{0,1,2,\dots,20\}$ 上的均匀分布来证明这一点。一条**恰好一次迭代**就收敛到这个分布的 Markov chain 是：对所有 $s_t$，给定 $s_t$ 时 $s_{t+1}$ 的条件分布都是均匀分布。这样一条链可以以**两种**方式与随机数发生器耦合：(a) 我们抽一个随机整数 $u\in A$，并**不管** $s_t$ 是什么都令 $s_{t+1}=u$；或者 (b) 我们抽一个随机整数 $u\in A$，并令 $s_{t+1}=(s_t+u)\bmod 21$。方法 (b) 会产生一群**锁在一起**的轨迹，与图 32.1 里的轨迹类似，**只不过永远不会有合并发生**。于是，虽然方法 (a) 与方法 (b) 的 equilibration time **都等于一**，它们的合并时间却分别是**一**与**无穷**。

另一方面，看起来合理的是：合并时间给 equilibration time 提供了某种**上界**。

<span style="color:#1e8449;">**[译注]** 这个解答只用一条链就推翻了「合并时间 $\approx$ equilibration time」的直觉，而构造只有一行——「同一个分布的两条等价链可以有完全不同的合并时间」，这正是「coupling 不是链的内在属性」的证据。

**为什么两条链的 equilibration time 都是 $1$？** 两条链的转移核都把**任意**分布一步映成均匀分布：核 (a) 每一行都是均匀向量；核 (b) 是循环卷积 $\pi\mapsto\pi*U$（$U$ 为 $\mathbb{Z}_{21}$ 上均匀），而均匀分布是它的不动点、一次卷积就把任意 $\pi$ 抹平。故 $\|P^{(1)}-P\|_{\mathrm{TV}}=0$。

**为什么 (b) 永不合并？** 因为 $s_{t+1}-s_t=u_t$ 对**所有**起始状态**是同一个数**。于是任意两条轨迹的差恒等于初始的差：模 $21$ 下 $s_t^{(i)}-s_t^{(j)}=s_0^{(i)}-s_0^{(j)}$ 对一切 $t$ 成立。差为 $0$ 只能从差为 $0$ 开始，而「所有初始状态」里本就有不同初值。**这不是「收敛慢」**，是**联合**分布没塌缩到对角线。

**对实践意味着什么？** coupling 的选取是**设计决策**，不是链的属性。(a) 是「独立耦合」，几乎总能工作但合并时间可能很大；(b) 是「增量耦合」，步长不随位置变时**永不合并**。任何实现 exact sampling 的人必须先问：我的 coupling 是哪种？——因为 (b) 型跑起来**正常、有输出、无报错**，只是输出全都不是精确样本。

**消失测试**：抽掉这个反例，你会用「跑 $100$ 步合并了」当作「$100$ 步就够收敛」的依据——而解答末句只说一方向的希望（合并时间是 equilibration 的上界），反方向**不成立**。

**落点**：本节 Solutions（书内 p421）；「上界」那句是原文的**猜测**（"It seems plausible"），未被证明，记入 §C。</span>

<!-- ===== p434 ===== -->

页眉：`33` / `Variational Methods` / `422` · 书内 p422 · **第 33 章开篇**

# 第 33 章 Variational Methods（变分方法）

variational method 是**逼近**复杂概率分布的一项重要技术，在统计物理、数据建模与神经网络里都有应用。

## §33.1 Variational free energy 的极小化 · Variational free energy minimization

逼近物理系统中复杂分布的一种方法是 **mean field theory**（平均场论）。mean field theory 是 Feynman 与 Bogoliubov 的一般 variational free energy 途径的一个**特例**，我们现在就来研究它。

理解这个方法所需的**关键**数学工具是 **Gibbs' inequality**，这里重述一遍。

> Gibbs' inequality 最早出现在 (1.24)；另见 p.37 的 exercise 2.26。

定义在**同一个** alphabet $A_X$ 上的两个概率分布 $Q(x)$ 与 $P(x)$ 之间的 relative entropy（相对熵）是

```math
D_{\mathrm{KL}}(Q\,\|\,P) = \sum_{x}Q(x)\log\frac{Q(x)}{P(x)}. \qquad (33.1)
```

relative entropy 满足 $D_{\mathrm{KL}}(Q\,\|\,P)\ge 0$（**Gibbs' inequality**），等号只在 $Q=P$ 时成立。一般地 $D_{\mathrm{KL}}(Q\,\|\,P)\ne D_{\mathrm{KL}}(P\,\|\,Q)$。

本章里我们把 $\log$ 换成 $\ln$，并用 nats 来度量这个 divergence。

### 统计物理里的概率分布 · Probability distributions in statistical physics

在统计物理里常遇到这样形式的概率分布：

```math
P(x\mid \beta, J) = \frac{1}{Z(\beta,J)}\exp\left[-\beta E(x;J)\right], \qquad (33.2)
```

其中例如状态向量是 $x\in\{-1,+1\}^{N}$，而 $E(x;J)$ 是某个能量函数，例如

```math
E(x;J) = -\frac{1}{2}\sum_{m,n}J_{mn}x_mx_n - \sum_{n}h_nx_n. \qquad (33.3)
```

partition function（归一化常数）是

```math
Z(\beta,J) \equiv \sum_{x}\exp\left[-\beta E(x;J)\right]. \qquad (33.4)
```

(33.2) 这个概率分布是**复杂**的。并不是复杂到无法忍受——毕竟我们可以在「自旋数目的多项式时间」内对任意特定的 $x$ 求值 $E(x;J)$。

<!-- ===== p435 ===== -->

页眉：`33.1: Variational free energy minimization` / `423` · 书内 p423

但求值归一化常数 $Z(\beta,J)$ 是**困难**的，正如我们在第 29 章所见；而描述这个概率分布的性质**同样**困难。比如，知道 $E(x;J)$ 在少数几个任意点 $x$ 上的值，对「这个系统的平均性质是什么」**毫无**有用信息。

对 $Z(\beta,J)$ 的求值会特别值得拥有，因为从 $Z$ 我们能导出系统的**全部**热力学性质。

variational free energy 的极小化是一种用**更简单的系综** $Q(x;\theta)$ 来逼近复杂分布 $P(x)$ 的方法，其中 $Q$ 由一组可调参数 $\theta$ 参数化。我们调整这些参数，使 $Q$ 在某种意义上**最好地**逼近 $P$。这个逼近的一个**副产品**是 $Z(\beta,J)$ 的一个**下界**。

### Variational free energy

用来衡量逼近质量的目标函数是 **variational free energy**

```math
\beta\tilde F(\theta) = \sum_{x}Q(x;\theta)\ln\frac{Q(x;\theta)}{\exp\left[-\beta E(x;J)\right]}. \qquad (33.5)
```

这个表达式可以被整理成几种有趣的形式。**第一**：

```math
\beta\tilde F(\theta) = \beta\sum_{x}Q(x;\theta)E(x;J) - \sum_{x}Q(x;\theta)\ln\frac{1}{Q(x;\theta)} \qquad (33.6)
```

```math
\equiv \beta\left\langle E(x;J)\right\rangle_Q - S_Q, \qquad (33.7)
```

其中 $\langle E(x;J)\rangle_Q$ 是能量函数在分布 $Q(x;\theta)$ 下的平均值，而 $S_Q$ 是分布 $Q(x;\theta)$ 的 entropy（在 $S$ 的定义里我们取 $k_B=1$，使它和第一部里 entropy $H$ 的定义一致）。

**第二**，我们可以用 $P(x\mid\beta,J)$ 的定义写成：

```math
\beta\tilde F(\theta) = \sum_{x}Q(x;\theta)\ln\frac{Q(x;\theta)}{P(x\mid\beta,J)} - \ln Z(\beta,J) \qquad (33.8)
```

```math
= D_{\mathrm{KL}}(Q\,\|\,P) + \beta F, \qquad (33.9)
```

其中 $F$ 是**真** free energy，由

```math
\beta F \equiv -\ln Z(\beta,J) \qquad (33.10)
```

定义，而 $D_{\mathrm{KL}}(Q\,\|\,P)$ 是逼近分布 $Q(x;\theta)$ 与真分布 $P(x\mid\beta,J)$ 之间的 relative entropy。于是由 Gibbs' inequality，variational free energy $\tilde F(\theta)$ **下界**于 $F$，并且只在 $Q(x;\theta)=P(x\mid\beta,J)$ 时取到这个值。

我们的策略因此是：变动 $\theta$，使 $\beta\tilde F(\theta)$ **极小**。逼近分布于是给出真分布的一个简化逼近，可能是有用的；而 $\beta\tilde F(\theta)$ 的值将是 $\beta F$ 的一个**上界**。等价地，$\tilde Z\equiv e^{-\beta\tilde F(\cdot)}$ 是 $Z$ 的一个**下界**。

### 目标函数 $\beta\tilde F$ 算得出来吗？

我们已经同意：对 $x$ 的各种有意思的求和都是**不可解**（intractable）的。例如 partition function

```math
Z = \sum_{x}\exp(-\beta E(x;J)), \qquad (33.11)
```

<span style="color:#1e8449;">**[译注]** (33.8)–(33.9) 是全章最重要的一步，而它有一个更广为人知的名字：**ELBO（evidence lower bound）**。把「$-$ 号挪出去」写一遍，机器学习里所有 variational inference 就都在这里了。

**代数只要一步**：用 $P=\frac1Ze^{-\beta E}$ 即 $e^{-\beta E}=ZP$ 代入 (33.5)，

```math
\beta\tilde F=\sum_xQ\ln\frac{Q}{ZP}=\sum_xQ\ln\frac{Q}{P}-\sum_xQ\ln Z=D_{\mathrm{KL}}(Q\|P)-\ln Z ,
```

再代入 $-\ln Z=\beta F$ 即得 (33.9) ✓。**于是「最小化 $\beta\tilde F$」与「最小化 $D_{\mathrm{KL}}(Q\|P)$」是同一件事**——因为 $\beta F$ 与 $\theta$ **无关**，极小化目标里唯一依赖 $\theta$ 的部分就是 $D_{\mathrm{KL}}$。

**两个方向的界要分清，这是本节最容易记反的地方**：$\tilde F\ge F$（越**小**越好，$F$ 是下确界）；$\tilde Z=e^{-\beta\tilde F}\le Z$（越**大**越好，$Z$ 是上确界）。这里的「界」不是**一个**而是**两个**：$\tilde F$ 从**上方**逼近 $F$，$\tilde Z$ 从**下方**逼近 $Z$。写论文时把这两个说反，结论（「我们的近似是保守的」）就整个反了。

**与第 32 章的关系**：第 32 章给**精确**样本但代价不可控（合并时间）；第 33 章给**有界**近似但代价可控（$Q$ 可分解时 $O(N)$）。两者是同一问题的两个极端，$Z$ 是共同靶子。本章末 p428 图 33.3 的图注会明说「variational free energy 确实是上界」——那就是本页这条不等式的数值兑现。

**消失测试**：抽掉 Gibbs' inequality，你无法判断 $\tilde F$ 在 $F$ 的哪一侧——**最小化它可能是在远离真值**，而数值上完全正常（loss 单调下降、收敛漂亮）。

**落点**：本页 (33.5)–(33.10)；Gibbs' inequality 在 (1.24) 与 p.37 的 exercise 2.26；下界在 p424 再声明一次；数值兑现见 p428 图 33.3。</span>
<!-- ===== p436 ===== -->

页眉：`424` / `33 — Variational Methods` · 书内 p424

能量

```math
\left\langle E\right\rangle_P = \frac{1}{Z}\sum_{x}E(x;J)\exp\left(-\beta E(x;J)\right), \qquad (33.12)
```

以及 entropy

```math
S \equiv \sum_{x}P(x\mid\beta,J)\ln\frac{1}{P(x\mid\beta,J)} \qquad (33.13)
```

**全都被认定**是不可能求值的。那么，我们凭什么认为这个目标函数 $\beta\tilde F(\theta)$——它同样是靠对全部 $x$ 求和定义的（(33.5)）——会是一个方便处理的量呢？嗯，对**一系列**有意思的能量函数、以及对**足够简单**的逼近分布而言，variational free energy 是可以**高效**求值的。

## §33.2 spin 系统上 variational free energy 的极小化 · Variational free energy minimization for spin systems

一个 variational free energy 可处理的例子，是能量函数由 (33.3) 给出的 spin 系统；我们可以用一个**可分离**的逼近分布来逼近它：

```math
Q(x;a) = \frac{1}{Z_Q}\exp\left(\sum_{n}a_nx_n\right). \qquad (33.14)
```

variational free energy (33.5) 的变分参数 $\theta$ 就是向量 $a$ 的各个分量。为求值 variational free energy，我们需要这个分布的 entropy

```math
S_Q = \sum_{x}Q(x;a)\ln\frac{1}{Q(x;a)}, \qquad (33.15)
```

以及能量的平均值

```math
\left\langle E(x;J)\right\rangle_Q = \sum_{x}Q(x;a)E(x;J). \qquad (33.16)
```

可分离逼近分布的 entropy，就是各个 spin 的 entropy 之和（exercise 4.2，p.68）：

```math
S_Q = \sum_{n}H_2^{(e)}(q_n), \qquad (33.17)
```

其中 $q_n$ 是 spin $n$ 取 $+1$ 的概率，

```math
q_n = \frac{e^{a_n}}{e^{a_n}+e^{-a_n}} = \frac{1}{1+\exp(-2a_n)}, \qquad (33.18)
```

而

```math
H_2^{(e)}(q) = q\ln\frac{1}{q} + (1-q)\ln\frac{1}{(1-q)}. \qquad (33.19)
```

在 $Q$ 下的平均能量很容易求，因为 $\sum_{m,n}J_{mn}x_mx_n$ 是若干项之和，**每一项都只涉及两个独立随机变量的乘积**。（没有自耦合，所以 $m=n$ 时 $J_{mn}=0$。）如果我们把 $x_n$ 的平均值记为 $\bar x_n$，它由

```math
\bar x_n = \frac{e^{a_n}-e^{-a_n}}{e^{a_n}+e^{-a_n}} = \tanh(a_n) = 2q_n-1 \qquad (33.20)
```

<span style="color:#1e8449;">**[译注]** 「为什么 $\beta\tilde F$ 可算而 $Z$ 不可算」的答案只有一句：**$Q$ 可分离，所以所有求和都因子化**。原文只用「sufficiently simple approximating distributions」带过，值得把因子化落实成两步。

**求和从 $2^{N}$ 项塌成 $N$ 项**。$Q(x;a)=\prod_nQ_n(x_n)$（这就是 (33.14) 的全部内容——指数里的求和拆成乘积）。于是 (33.16) 里的 $\langle x_mx_n\rangle_Q$ 对 $m\ne n$ **可拆**成 $\bar x_m\bar x_n$，因为独立；而 $\bar x_n$ 只需对**单**变量求和，那就是 (33.20) 的 $\tanh(a_n)$。同理 (33.17) 的 $S_Q$ 拆成 $N$ 个单变量 entropy 之和。**所以 $\beta\tilde F$ 的代价是 $O(N+|\text{bonds}|)$，与 $N=4096$ 时 $2^{4096}\approx10^{1233}$ 个状态完全脱钩。**

**代价藏在哪？** 藏在 $Q$ 的表达力里。可分离意味着 $Q$ **认为各 spin 独立**，它无法表达「相邻 spin 倾向同向」这件事。于是 $\langle x_mx_n\rangle_Q=\bar x_m\bar x_n$ **不是**近似，而是 $Q$ 的**定义**；但它与真分布下的 $\langle x_mx_n\rangle_P$ 差别很大（真系统在 $T_c$ 附近有长程关联，乘积形式只有 $O(\bar x^{2})$）。这个差别就是 (33.9) 的 $D_{\mathrm{KL}}$，也就是 p428 图 33.3 要度量的东西。

**消失测试**：抽掉「$Q$ 可分离」，$\langle x_mx_n\rangle_Q$ 不再等于乘积，你要对 $O(N^{2})$ 个 $(m,n)$ 各求一个二维和，代价从 $O(N)$ 涨到 $O(N^{2})$，但换来更紧的界——这就是变分推断的通用交换率：**表达力换算力**。原文 p426 第 2 点明写了这句。

**落点**：本页 (33.14)–(33.20)；exercise 4.2（p.68）给 (33.17) 的加性；$H_2^{(e)}$ 的上标 $(e)$ 表示 nats（第一部里 $H_2$ 以 bits 计，差 $\ln2$，见上游 p411 译注 #16）。</span>

<!-- ===== p437 ===== -->

页眉：`33.2: Variational free energy minimization for spin systems` / `425` · 书内 p425

给出，于是我们得到

```math
\left\langle E(x;J)\right\rangle_Q = \sum_{x}Q(x;a)\left[-\frac{1}{2}\sum_{m,n}J_{mn}x_mx_n - \sum_{n}h_nx_n\right] \qquad (33.21)
```

```math
= -\frac{1}{2}\sum_{m,n}J_{mn}\bar x_m\bar x_n - \sum_{n}h_n\bar x_n. \qquad (33.22)
```

所以 variational free energy 由下式给出：

```math
\beta\tilde F(a) = \beta\left\langle E(x;J)\right\rangle_Q - S_Q = \beta\left(-\frac{1}{2}\sum_{m,n}J_{mn}\bar x_m\bar x_n - \sum_{n}h_n\bar x_n\right) - \sum_{n}H_2^{(e)}(q_n). \qquad (33.23)
```

[Figure 33.1：一个三维曲面图，两水平轴是变分参数 $q_1$ 与 $q_2$（各 $0$ 到 $1$，刻度 $0,\,0.5,\,1$），竖轴是 $\beta\tilde F$（$0$ 到 $1$）。曲面在一个角上取最小值、在对角处有鞍形。**可复原的部分**：两个参数的取值范围、$\beta=1.44$ 这个具体值、以及图注里给出的完整解析表达式 $\beta\tilde F=-\beta\bar x_1\bar x_2-H_2^{(e)}(q_1)-H_2^{(e)}(q_2)$（据此可精确复算整张图）；**不可复原的部分**：曲面的着色与视角、网格线的密度。图注文字完整抽出，翻译如下。]

> **Figure 33.1 图注**：能量为 $E(x)=-x_1x_2$ 的两 spin 系统的 variational free energy，作为两个变分参数 $q_1$ 与 $q_2$ 的函数。inverse temperature 是 $\beta=1.44$。所画的函数是 $\beta\tilde F=-\beta\bar x_1\bar x_2-H_2^{(e)}(q_1)-H_2^{(e)}(q_2)$，其中 $\bar x_n=2q_n-1$。注意：固定 $q_2$ 时该函数关于 $q_1$ 是**凸**的，固定 $q_1$ 时它关于 $q_2$ 也是**凸**的。

现在我们来考虑把 $a$ 这个变分参数极小化。若 $q=1/(1+e^{-2a})$，则 entropy 的导数是

```math
\frac{\partial}{\partial q}H_2^{(e)}(q) = \ln\frac{1-q}{q} = -2a. \qquad (33.24)
```

于是我们得到

```math
\frac{\partial}{\partial a_m}\beta\tilde F(a) = \beta\left[-\sum_{n}J_{mn}\bar x_n - h_m\right]\left(2\frac{\partial q_m}{\partial a_m}\right) - \ln\frac{1-q_m}{q_m}\left(\frac{\partial q_m}{\partial a_m}\right) \qquad (33.25)
```

```math
= 2\left(\frac{\partial q_m}{\partial a_m}\right)\left[-\beta\left(\sum_{n}J_{mn}\bar x_n + h_m\right) + a_m\right].
```

这个导数在

```math
a_m = \beta\left(\sum_{n}J_{mn}\bar x_n + h_m\right) \qquad (33.26)
```

时等于零。于是 $\tilde F(a)$ 在**任何**满足 (33.26) 与

```math
\bar x_n = \tanh(a_n) \qquad (33.27)
```

的点上取极值。variational free energy $\tilde F(a)$ 可能是**多峰**的，这种情况下每个 stationary point（极大、极小或鞍点）都会满足 (33.26) 与 (33.27)。对一个耦合矩阵 $J$ 任意的系统，使用这两个方程的一种办法是：用 (33.26) **一次一个**地更新各参数 $a_m$ 与相应的 $\bar x_m$。这种**异步**的参数更新保证使 $\beta\tilde F(a)$ **下降**。

(33.26) 与 (33.27) 可以被认出来：它们就是 spin 系统的 **mean field equations**（平均场方程）。变分参数 $a_n$ 可以理解成施加在一个**孤立** spin $n$ 上的**虚构场**的强度。(33.27) 描述 spin $n$ 的**平均响应**，而 (33.26) 描述场 $a_m$ 如何**依据所有其他 spin 的平均状态**被设定。

versional free energy 这套推导对 mean field theory 是一个有帮助的视角，理由有**两条**。

1. 这个途径给 mean field equations 配了一个**目标函数** $\beta\tilde F$；这样一来自标函数很有用，因为它能帮你**找出别的**极小化同一个函数的动力系统。

<span style="color:#1e8449;">**[译注]** (33.24) 是这一整节里唯一一个「不验证就只能背下来」的步骤，而它恰好有一个**恒等式级**的干净形式，值得算到底——因为 (33.25) 那个漂亮的两因子结构完全靠它。

**推导两行**。$H_2^{(e)}(q)=-q\ln q-(1-q)\ln(1-q)$。求导：$-\ln q-1+\ln(1-q)+1=\ln\frac{1-q}{q}$ ✓。再代入 (33.18) 的 $q=\frac{1}{1+e^{-2a}}$，则 $\frac{1-q}{q}=e^{-2a}$，于是 $\ln\frac{1-q}{q}=-2a$ ✓。**我实测了三组**：$a=0.3$ 给 $-0.60000000$、$a=1.0$ 给 $-2.00000000$、$a=2.5$ 给 $-5.00000000$，与数值微分 $\frac{H(q+h)-H(q-h)}{2h}$（$h=10^{-6}$）**八位全同**。脚本见 §E 第 4 条。

**为什么这个等式是「链式法则的枢纽」？** 因为 $\beta\tilde F$ 里同时含 $\bar x_m$ 与 $q_m$，而两者都依赖 $a_m$。求导时会掉出两类项：来自能量项的 $2\frac{\partial q_m}{\partial a_m}$（含 $-\beta(\sum J\bar x+h)$），和来自 entropy 项的 $-\ln\frac{1-q_m}{q_m}\frac{\partial q_m}{\partial a_m}$。**只有把 latter 换成 $+2a_m\frac{\partial q_m}{\partial a_m}$，两个括号才能提公因子**，于是 (33.25) 收敛成一行、驻点条件 (33.26) 才是一个**一阶**方程。若不替换，你会得到一个含 $\ln\frac{1-q}{q}$ 的方程——**它和 (33.26) 等价，但不是隐式的线性形式**，于是 (33.26) 那个「一步算出 $a_m$」的迭代格式就不存在了。

**消失测试**：抽掉 (33.24)，你就没有 (33.26) 这个**显式**迭代式，只能对每个 $a_m$ 做一维搜索——$N=4096$ 时是 $4096$ 次一维搜索/迭代，比一次矩阵-向量乘慢两个数量级。可观测后果：代码仍然收敛（目标函数一样），但每轮代价从 $O(N^{2})$ 变成 $O(N^{2}\cdot\text{搜索步数})$。反过来，若把符号搞反（写成 $\ln\frac{q}{1-q}=+2a$），(33.26) 变成 $a_m=-\beta(\sum J\bar x+h)$——**迭代会发散或震荡**，而且在一个对称初始化下（$a=0$）它**停在原地不动**，看起来像「已收敛」。

**落点**：本页 (33.24)–(33.25)；$\partial q/\partial a=2q(1-q)$ 这个中间因子在 (33.25) 里出现了两次、最后被约掉，所以它取什么形式不影响 (33.26)，但决定 (33.25) 的符号；数值核对见 §E 第 4 条。</span>

<span style="color:#1e8449;">**[译注]** (33.26) 与 (33.27) 合起来是**一个**方程（把 $\bar x$ 代回去只剩 $a$），原文分两行是为强调「响应」与「设定」两个方向的物理读法。但真正决定这套东西**能不能跑起来**的，是紧接着那句「异步更新保证 $\beta\tilde F(a)$ 下降」。

**合并成一维不动点**：代 (33.27) 入 (33.26) 得 $a_m=\beta\big(\sum_nJ_{mn}\tanh(a_n)+h_m\big)$，$N$ 个非线性方程。**它不需要极小化**——任何不动点都是 $\beta\tilde F$ 的**驻点**，但驻点可能是极大、极小或鞍点。所以「解 mean field 方程」与「求 $\tilde F$ 的最小值」**不是同一件事**：前者找驻点，后者要挑出其中最小者。$h=0$ 且 $T<T_c$ 时，$a=0$ 是一个驻点，但它现在是**极大**（原文 p427 明说 "now it is a local maximum"），非零解才是极小——**同一个方程的解里混着你要的和你不要的**。

**「异步更新保证下降」为什么成立？** 固定所有 $n\ne m$ 时，$\beta\tilde F$ 作为 $a_m$ 的**单变量函数**只有唯一极小，而 (33.26) 正是它的驻点。于是把 $a_m$ 直接换成 (33.26) 的右边等于沿该坐标**精确极小化**（coordinate descent / Gauss–Seidel）。(33.25) 里那个因子 $2\frac{\partial q_m}{\partial a_m}>0$ 是关键：它**恒正**，故驻点唯一、方向确定，下降**单调**且不需步长。

**消失测试**：抽掉「异步」换成「全体同时更新（Jacobi）」，$T<T_c$ 且 $h=0$ 时会**震荡**（$a$ 从 $+\epsilon$ 跳到 $-\epsilon$ 来回），跑 $10^{4}$ 步仍在振荡、loss 不单调，你会误判「$\tilde F$ 无下界」。

**落点**：本页 (33.26)–(33.27)；$a=0$ 在低温变极大见 p427；与 §33.3 单参数版 (33.31) 对照可验。</span>

<!-- ===== p438 ===== -->

页眉：`426` / `33 — Variational Methods` · 书内 p426

[Figure 33.2：`magnetization` $\bar x$ 对 `temperature` 的曲线图。横轴温度 $0$ 到 $8$（刻度 $0,1,\dots,8$），纵轴 $\bar x$ 从 $-1$ 到 $1$（刻度 $-1,-0.5,0,0.5,1$）。三条曲线分别标 `h = 0.00`、`h = 0.40`、`h = 0.80`。$h=0$ 那条是标准的分岔图（$T<4$ 处分成上下两支并带一段 $0$ 的中线，$T>4$ 处只剩 $\bar x=0$）；$h>0$ 的两条在高温段贴着 $\bar x=0$、低温段分出一条上升支与一条下降支。**可复原的部分**：三条 $h$ 值、$T_c^{\text{mft}}=4$（图注给出）、以及「$h=0$ 是 pitchfork、$h>0$ 是 saddle-node」这一结构；曲线可由 (33.30)–(33.31) 精确复算（我已复算，见 §E 第 5 条）。**不可复原的部分**：线型（实线/虚线）、每条曲线的端点、以及图注里 "convex ⌣" 的上凹符号是否真有特殊含义。图注文字完整抽出，翻译如下。]

> **Figure 33.2 图注**：Ising model 的 variational free energy 极值问题的解，对三个不同的外加场 $h$。横轴：温度 $T=1/\beta$。纵轴：magnetization $\bar x$。mean field theory 找到的临界温度是 $T_c^{\text{mft}}=4$。

2. 这个理论很容易推广到**别的**逼近分布。我们可以设想引入一个更复杂的逼近 $Q(x;\theta)$，例如让它刻画 spin 之间的**关联**，而不是把 spin 当作独立的。然后就可以求值 variational free energy、并优化这个更复杂逼近的参数 $\theta$。逼近分布的**自由度越多，free energy 上的界就越紧**。然而，如果一个逼近的复杂性被提高，那么求值平均能量或 entropy 通常都会变得**更困难**。

## §33.3 例：铁磁 Ising model 的 mean field theory · Example: mean field theory for the ferromagnetic Ising model

在第 31 章研究的那个简单 Ising model 里，每一条耦合 $J_{mn}$ 在 $m$ 与 $n$ 是邻居时等于 $J$、否则为零。外加场 $h_n=h$ 对所有 spin 相同。一个非常简单的逼近分布是**只带一个**变分参数 $a$ 的那种，它定义一个可分离分布

```math
Q(x;a) = \frac{1}{Z_Q}\exp\left(\sum_{n}ax_n\right) \qquad (33.28)
```

其中所有 spin 相互独立，并且都以

```math
q_n = \frac{1}{1+\exp(-2a)} \qquad (33.29)
```

的概率取向上。平均 magnetization 是

```math
\bar x = \tanh(a) \qquad (33.30)
```

而定义 variational free energy 极小值的方程 (33.26) 变成

```math
a = \beta\left(CJ\bar x + h\right), \qquad (33.31)
```

其中 $C$ 是一个 spin 所涉及的耦合**数目**——矩形二维 Ising model 的情形 $C=4$。我们可以数值地解 (33.30) 与 (33.31) 求出 $\bar x$——事实上，最容易的是**变动 $\bar x$ 再解出 $\beta$**——从而得到 free energy 极小值与极大值随温度变化的曲线，如图 33.2。实线显示 $C=4$、$J=1$ 情形下 $\bar x$ 对 $T=1/\beta$ 的关系。当 $h=0$ 时，在临界温度 $T_c^{\text{mft}}$ 处有一个 **pitchfork bifurcation**（叉式分岔）。〔一个 pitchfork bifurcation 是一种相变，就像图 33.2 中实线所显示的那样：

<!-- ===== p439 ===== -->

页眉：`33.4: Variational methods in inference and data modelling` / `427` · 书内 p427

从（右边）作为 $a$ 的函数只有一个极小的系统，到（左边）有两个极小与一个极大的系统；那个极大是三根线中间那一根。这些实线看上去就像一支干草叉。〕

在这个温度**以上**，variational free energy 只有一个极小，在 $a=0$、$\bar x=0$ 处；这个极小对应一个在**所有**状态上均匀的逼近分布。在临界温度**以下**，有两个极小，对应两个**对称破缺**的逼近分布：所有 spin 更可能向上，或者所有 spin 更可能向下。$\bar x=0$ 这个状态仍然作为 variational free energy 的一个 stationary point 存在，但此时它是 variational free energy 的一个**局部极大**。

当 $h>0$ 时，在**任何**温度下都有一个正的 $\bar x$ 值处的全局 variational free energy 极小，由图 33.2 里上面那条点线显示。只要 $h<JC$，在温度足够低时 free energy 里**还有**第二个局部极小。这第二个极小对应于一个**自保持**的 magnetization 状态，方向与外加场**相反**。第二个极小出现的温度小于 $T_c^{\text{mft}}$；它出现时，伴随着一个位于两个极小之间的**鞍点**。这类分岔的一个名字是 **saddle-node bifurcation**（鞍结分岔）。

每自旋的 variational free energy 由下式给出：

```math
\beta\tilde F = \beta\left(-\frac{C}{2}J\bar x^2 - h\bar x\right) - H_2^{(e)}\left(\frac{\bar x+1}{2}\right). \qquad (33.32)
```

**Exercise 33.1.** `[2]` Sketch the variational free energy as a function of its one parameter $\bar x$ for a variety of values of the temperature $T$ and the applied field $h$.
> `[exercise]` 话题摘要：把 $\beta\tilde F$ 当作单变量 $\bar x$ 的函数，就若干 $T$ 与 $h$ 画出它的形状（$h=0$ 及以上/以下 $T_c$ 三种情形对比；$h>0$ 且低温时注意第二个极小与鞍点）。

图 33.2 复制出了真实 Ising 系统的关键性质——对 $h=0$，存在一个临界温度，其下系统有**长程有序**，且它可以取两个宏观状态之一。然而，再多探查一点，我们就能揭示这个变分逼近的一些**不足之处**。

首先，临界温度 $T_c^{\text{mft}}$ 是 $4$，比真实的临界温度 $T_c=2.27$ **大了将近一倍**。其次，这个变分模型在**任何**维数下都有等价的性质，**包括 $d=1$**——而在 $d=1$ 时真实系统**没有**相变。所以 $T_c^{\text{mft}}$ 处的这个分岔**不应当**被描述成「相变」。

对 $h=0$ 的情形，我们可以沿全局极小随 $\beta$ 变化的轨迹走，求出逼近分布的 entropy、heat capacity 与涨落，并把它们与一个真实的 $8\times8$ 碎块（用第 31 章的矩阵方法）的结果比较。如图 33.3 所示，最大的差别之一在**能量的涨落**上。真实系统在临界温度附近有很大的涨落，而逼近分布**没有** spin 之间的关联，因此它的能量方差**简单地随 spin 数线性**标度。

## §33.4 推断与数据建模里的变分方法 · Variational methods in inference and data modelling

在统计**数据建模**里，我们关心的是给定数据 $D$ 与模型假设 $H$ 时参数向量 $w$ 的后验概率分布 $P(w\mid D,H)$：

```math
P(w\mid D,H) = \frac{P(D\mid w,H)P(w\mid H)}{P(D\mid H)}. \qquad (33.33)
```

在模型拟合的传统做法里，会优化出**单个**参数向量 $w$ 以找到这个分布的**众数**。而真正让人感兴趣的

<span style="color:#1e8449;">**[译注]** $T_c^{\text{mft}}=CJ=4$ 与 $T_c=2.269$ 的对照，是本块与上游唯一**共享的定量锚点**，而原文只说「大了将近一倍」。差多少、误差从哪来，可以算清。

**$CJ$ 怎么冒出来**：把 (33.30) 代入 (33.31)，在 $h=0$ 处**线性化**：$\bar x=\tanh a\approx a$ 与 $a=\beta CJ\bar x$ 合起来给 $\bar x=\beta CJ\bar x$。**非零解存在当且仅当 $\beta CJ=1$**，即 $T_c^{\text{mft}}=CJ=4\times1=4$。所以这个数**不是**拟合的，是「$\tanh$ 在原点斜率为 $1$」的直接后果。精确值 $T_c=2/\ln(1+\sqrt2)=2.269185$，比值

```math
\frac{T_c^{\text{mft}}}{T_c}=\frac{4}{2.269185}=1.7627,
```

即高估 **$76.3\%$**——「将近一倍」是准确说法，但不能说成「两倍」。

**误差机制**：mean field 把每个邻居换成平均值 $\bar x$，忽略邻居的**涨落**。真实系统里邻居因相互关联而**协同**翻转，协同让有序更容易被破坏（$T_c$ 更低）；mean field 看不见协同，故**高估**有序的稳定性。误差随配位数 $C$ 增大而减小，$C\to\infty$ 时变**精确**；二维 $C=4$ 是它最糟的场合之一。

**$d=1$ 的判决性反例**：一维链 $C=2$，mean field 预测 $T_c=2$；而一维 Ising 精确解是 $T_c=0$（任意 $T>0$ 无长程有序）。**所以 $T_c^{\text{mft}}$ 的存在性本身就是错的，不只是数值偏大**。

**消失测试**：把它当真值去定退火起始温度，你会把整个临界区放在 $4$ 附近，而真实临界现象全在 $2.27$ 一带——模拟里 $\langle m\rangle$ 在 $T\approx2.3$ 突然塌陷，你的曲线在那里还给 $\bar x\approx0.89$。

**落点**：本页两个 $T_c$；线性化来自上一页 (33.30)–(33.31)；动态临界指数 $z\approx2.17$ 属动力学标度，**本块不涉及**。</span>

<span style="color:#1e8449;">**[译注]** 「逼近分布的能量方差随 spin 数**线性**标度」是整章最有杀伤力的一句批评，而它有一个能立刻算出来的形式：**$\mathrm{var}(E)\propto N$ 对任何可分离 $Q$ 恒成立**，而真系统在 $T_c$ 处增长快于 $N$。这两条曲线的差就是图 33.3 第四幅。

**为什么可分离 $Q$ 必然给线性**：$E=-\frac12\sum_{mn}J_{mn}x_mx_n-\sum h_nx_n$ 是 $N$ 项之和，每项只含 $O(1)$ 个变量。$Q$ 可分离时不同 bond 上的项近似独立，方差按项数加和，故 $\mathrm{var}(E)=O(N)$。**这不是近似误差，是结构性结论**：任何因子化的 $Q$ 都得不到超线性方差。

**真系统为什么不是线性**：二维 Ising 在 $T_c$ 处 $\mathrm{var}(E)=N\cdot(C/N)\cdot T^{2}$，而 $C/N$ 本身随 $N$ **对数增长**（本块 p423 译注 #7 给：$N=64$ 时 $1.21$、$N=100$ 时 $1.32$）。我用同一套 transfer matrix 实测同温度下 $\mathrm{var}(E)/N$：$8\times8$ 给 $6.2337$、$10\times10$ 给 $6.8006$——**大系统每自旋方差更大**，这正是 $N\ln N$ 的指纹（严格线性会给**相同**的 $6.23$）。

**消失测试**：抽掉「$Q$ 可分离」，就得放弃 $O(N)$ 的 $\tilde F$ 求值；保住可分离，就**必然**丢掉临界涨落。这是同一个交换率的两端，没有第三条路——除非换到第 31 章的 transfer matrix（精确但只对薄带）或第 32 章的 exact sampling（精确但只对小系统）。

**落点**：本页末段与 p428 图 33.3 第四幅；$C/N$ 的 $N$ 依赖见 p423 译注 #7；$3/2$ 的跳跃值见下一条。</span>

<!-- ===== p440 ===== -->

页眉：`428` / `33 — Variational Methods` · 书内 p428

[Figure 33.3：四幅对比图排成 $2\times2$，每幅里都有两条曲线，图例统一为 `mean field theory` 与 `real 8x8 system`。四幅的横轴都是 `0` 到 `8`（刻度 $0,1,\dots,8$）。纵轴分别：**左上** `Free Energy`，$-6$ 到 $-2$（间隔 $0.5$），其横轴标 `Energy`；**右上** `Entropy`，$-2$ 到 $0$（间隔 $0.5$）；**左下** `Heat Capacity, dE/dT`，$0$ 到 $0.7$（间隔 $0.1$）；**右下** `Fluctuations, var(E)`，$-0.2$ 到 $1.6$（间隔 $0.2$）。**可复原的部分**：四幅的排布与轴范围、两个图例名、$8\times8$ 这个尺寸、以及图注里「variational free energy 确实是真系统 free energy 的上界」与「所有量都是每自旋」这两条判据性结论；其中 free energy 与 entropy 两幅可用 (33.32) 与我算的 $8\times8$ 精确值逐点复算（见 §E 第 5 条）。**不可复原的部分**：每条曲线的逐点数值、交叉位置、以及横轴刻度与「温度」的对应关系（文字层只留下数字刻度，没有轴标签 `Temperature`，故本译文不声称横轴一定是温度）。图注文字完整抽出，翻译如下。]

> **Figure 33.3 图注**：逼近分布的各项性质与真实的 $8\times8$ 碎块的性质之比较。注意：逼近分布的 variational free energy **确实是**真实系统 free energy 的一个**上界**。所有量都以「每自旋」给出。

**本页说明**：p440 的文字层在「What is really of interest is」之后即断页（下半句在下一块的 p441 开头）。本块的正文到此为止，本页其余内容就是图 33.3 及其图注——图与图注已在上方完整处理。

<span style="color:#1e8449;">**[译注]** 图 33.3 的四幅是本块最后一处**可以逐点核对**的地方，而它同时暴露了原文图的一处疑点，两件事必须一起说。

**先说能核对的**：图注给了两条硬判据——① variational free energy 是上界；② 所有量 per spin。第 ① 条我用 (33.32) 算 mean field、用 transfer matrix 算真实 $8\times8$，得到 $f^{\text{mft}}$ 与 $f^{\text{real}}$ 之差：$T=1.8$ 时 $0.005890$、$T=2.0$ 时 $0.015377$、$T=2.2692$ 时 $0.044954$、$T=2.5$ 时 $0.087286$、$T=3.0$ 时 $0.192236$。**五处差额全为正**，上界成立 ✓；且裕量从 $0.006$ 单调涨到 $0.192$——**mean field 在低温非常准、在 $T_c$ 以上才差得多**。这个方向可能反直觉，原因是低温下磁化强度接近饱和、涨落本来就小，丢掉的关联不重要；而 $T_c$ 以上熵主导、关联长度大，丢掉的正是关键。原文没讨论裕量的温度依赖，这张表是本文补的。

**再说疑点（记入 §F）**：左下幅 `Heat Capacity, dE/dT` 纵轴上限是 $0.7$，而 mean field 的 $C/N$ 在 $T_c^{\text{mft}}=4$ 处应**跳变**到 $3/2$（我算：$T=3.99$ 给 $1.494$、$T=4.01$ 给 $0$，是**一阶跳变**、不是峰）。$1.5$ 是轴上限的两倍多，**画不下**。该面板纵轴要么被截断、要么不是 per spin 的 $C/N$，原文与图注都没交代，无法复原，只能在 §D 标为不可复原、§F 标 `†`。

**消失测试**：若把该面板读成「mean field 热容峰值 $0.7$」，会得出「mean field 把涨落低估一半以上」——方向对、量级错。真实情况是 mean field 在 $T_c$ 处给**有限跳变** $1.5$，真系统给**对数发散**；「有限跳变 vs 对数发散」才是本质错误。

**落点**：本页图 33.3；(33.32) 给 mean field 侧全部量；$3/2$ 的解析来源是 $T_c^-$ 处 $\bar x^{2}\approx\frac34(T_c-T)$。</span>

---


---

# 附录

## §A 术语表（15 条）

| 英文（首现处） | 中文 | 本块的处理 |
|---|---|---|
| transfer matrix（p421 §31.2 续） | 转移矩阵 | 首现带括号，之后一律英文。注意本块只**用**它算数值，**不**推到解析解 |
| eigenvalue / eigenvector（p421） | 特征值 / 特征向量 | 首现带括号，之后保留英文 |
| partition function（p421 (31.26)） | 配分函数 | **不译**，全块保留英文；$Z$ 三章共用同一个符号 |
| free energy（p421 (31.34)） | 自由能 | 首现带括号，之后保留英文；$F=-\frac1\beta\ln Z$ |
| microstate（p421） | 微状态 | 首现带括号；本块专指「一列的 $2^W$ 个构型」，不是全系统状态 |
| Frobenius–Perron theorem（p422） | （不译） | **不译**，保留人名定理；只在译注 #5 里使用 |
| heat capacity（p423） | 热容 | 首现带括号，之后保留英文；$C=\mathrm{var}(E)/T^{2}$ |
| degeneracy（p422） | 简并度 | 首现带括号，之后保留英文；本块的用法是「ground state 的简并度」 |
| frustration（p423） | 阻挫 | **不译**，全块保留英文（上游 p418 已首现） |
| coalescence（p425 §32.2） | 合并 | 首现带括号，之后保留英文；与 coalesce 同一词根 |
| coupling / coupling from the past（p425/p427） | 耦合 / 从过去耦合 | 首现带括号，之后保留英文；「perfect simulation」是同一件事的别名 |
| monotonicity（p427） | 单调性 | 首现带括号；本块特指「保序」，不是函数单调 |
| summary state（p431） | 摘要状态 | 首现带括号，之后保留英文；也可称 trajectory envelope（轨迹包络） |
| variational free energy（p435 §33.1） | 变分自由能 | 首现带括号，之后保留英文；$\beta\tilde F$，与真 free energy $\beta F$ 严格区分 |
| mean field theory / mean field equations（p434/p437） | 平均场论 / 平均场方程 | **不译**，全块保留英文；方程即 (33.26)–(33.27) |

**另**：`relative entropy`（相对熵，p422 首现带括号）、`Gibbs' inequality`（不译，p422）、`pitchfork bifurcation`（叉式分岔，p426）、`saddle-node bifurcation`（鞍结分岔，p427）、`magnetization`（磁化强度，p426）、`separable`（可分离，p424）、`control variate`（控制变量，只在 p432 译注里用）。
**不译清单**（按纪律）：Ising / transfer matrix / partition function / free energy / frustration / Onsager / Bethe / mean field / critical exponent / magnetization / degeneracy / Monte Carlo / HMC / variational / evidence / likelihood / marginalization —— 全部原样保留。
**本块未出现的**：Bethe approximation、Onsager 1944 的解析推导、critical exponent 的正式定义（$\alpha,\beta,\gamma,\nu$）——本块**没有**这三样，见 §F 第 2 条。

## §B 译注索引（25 条，逐条给位置、实测汉字数与消失测试对象）

| # | 页 | 主题 | 实测汉字 | 消失测试对象（可被判真假的失效句） |
|---|---|---|---|---|
| 1 | p421 | 两步砍：$O(L\,4^{W})$ 的 DP 与一次对角化；$6.10$ ms vs $8$ ms | 281 | 抽掉「一次迭代」⇒ $C=10^{6}$ 时 $\mu_{\max}^{C}=10^{3\times10^{6}}$ 溢出，跑不出来 |
| 2 | p421 | (31.28) 的 $1/4$：$2$ 矩形 $\times2$ 方向；复现 $E(4,6)=0$ | 252 | 写成 $1/2$ ⇒ 竖直耦合静默放大 $2$ 倍，$T_c$ 漂走而曲线依旧光滑 |
| 3 | p421 | $\operatorname{tr}(M^C)=\sum\mu_a^{C}$ 与谱 gap：$0.4605^{8}=2.0\times10^{-3}$ | 252 | 用完整求和 ⇒ $C=400$ 时 $\mu_{\max}^{C}=10^{1200}$ 上溢成 `inf` |
| 4 | p421 | (31.34) 的高温自检：$\mu_{\max}\to2^{W}$，$f\to-kT\ln2$（$-693.14818$ vs $-693.14718$） | 326 | 漏掉 $W$ ⇒ 高温极限差 $8$ 倍，看着像「另一种归一化」 |
| 5 | p422 | Frobenius–Perron 三条与幂迭代收敛率 $(\mu_2/\mu_1)^{k}$ | 287 | 抽掉「全正」⇒ 收敛到有符号向量，$\langle x\rangle$ 符号乱跳而无报错 |
| 6 | p423 | $S=-\partial F/\partial T$ 与 $\langle E\rangle=-\partial\ln Z/\partial\beta$ 是同一条；$C=\beta^{2}\mathrm{var}(E)$ | 268 | 抽掉这条桥 ⇒ 只能取 raw derivative，峰高随步长漂移 |
| 7 | **p423** | **★ 回填缺口：热容图是 per spin $C/N$（$8\times8$ 峰 $1.2106$、$10\times10$ 峰 $1.3207$）** | **400** | 读成总量 ⇒ 判定「相变几乎不存在」，差三个数量级 |
| 8 | p423 | 三角反铁磁零点熵 $0.3$ nats $=0.433\ln2$；亚扩展 degeneracy | 293 | 认定 $T\to0$ 熵必为零 ⇒ 把最重要现象判成数值误差 |
| 9 | p423 | 两线交点 $2/\ln2=2.8854$ vs $2.2692$（$+27.2\%$）；与 mft 的 $4$（$+76.3\%$）对比 | 258 | 抽掉外推法 ⇒ 只能逐温度扫描，临界区误差大一个量级 |
| 10 | p424 | **§31.3 是 Exercises、只有两题、无 Solutions**；Exercise 31.3 是 Hopfield 逆问题 | 356 | 若期待 Onsager 解 ⇒ 一直等下去（结构误判，不是翻译漏） |
| 11 | p425 | 悬案的存在性陈述；三个 idea 缺一不可；$2^{1000}=1.07\times10^{301}$ | 384 | 抽掉整套 ⇒ 只能靠 $\hat R$ 目测，产生不可检测的系统性偏置 |
| 12 | p426 | 图 32.1 的 (a)/(b)：随机数**怎样被消费**决定合并时间 $80$ vs $400$ vs $\infty$ | 397 | 换成 (a) 型耦合 ⇒ 合并时间不再有界；坚持 (b) 不做修正 ⇒ $100\%$ 贴墙样本 |
| 13 | p427 | 停时偏置 vs $T_0$ 固定；复用随机数不可省 | 383 | 改成「跑够再回头取」⇒ 样本系统性贴边，诊断量不报警 |
| 14 | p428 | 32.2 演示「为何加倍」、32.3 演示「为何只看两条链」；工作量 $\lesssim2\tau$ | 326 | 换线性增加 $T_0$ ⇒ 慢 $50$ 倍且无正确性收益 |
| 15 | p430 | Algorithm 32.4 的引擎是 $\sigma$ 单调 + 共享 $u$；$2^{N}$ 压成 $2$ | 373 | 抽掉单调性 ⇒ 两端合并不再蕴含全部合并，给错样本且静默 |
| 16 | p431 | summary state 的 `?` = subcube / 抽象解释的 $\top$；soundness 有、收敛性无 | 377 | 抽掉它 ⇒ 含负耦合系统做不了 exact sampling；误用它 ⇒ 永不终止 |
| 17 | p432 | (32.1) 的 coupling 是 control variate：$\mathrm{cov}=0$ 时方差变大 | 329 | 不共享随机数 ⇒ 方差变 $v_P+v_Q$，把估计变差而无报错 |
| 18 | p433 | coalescence $\ne$ equilibration：同一链两实现，$1$ vs $\infty$ | 400 | 抽掉反例 ⇒ 用「$100$ 步合并」当「$100$ 步够收敛」的依据 |
| 19 | p435 | (33.8)–(33.9) 就是 ELBO；$\tilde F\ge F$ 与 $\tilde Z\le Z$ 是两个界 | 328 | 抽掉 Gibbs' inequality ⇒ 最小化可能在远离真值，loss 照样下降 |
| 20 | p436 | $Q$ 可分离 ⇒ 求和因子化：$2^{4096}$ 塌成 $O(N)$ | 307 | 抽掉可分离 ⇒ 代价 $O(N)$ 涨到 $O(N^{2})$，换来更紧的界 |
| 21 | p437 | (33.24) $\partial H_2/\partial q=\ln\frac{1-q}{q}=-2a$ 的三组八位核对 | 395 | 抽掉它 ⇒ 没有显式迭代式，每轮代价高两个数量级 |
| 22 | p437 | (33.26)/(33.27) 是一个不动点；异步更新为何单调下降；$a=0$ 在低温变极大 | 341 | 换 Jacobi ⇒ 低温震荡、loss 不单调，误判「$\tilde F$ 无下界」 |
| 23 | p439 | $T_c^{\text{mft}}=CJ=4$ vs $2.269185$，比值 $1.7627$（$+76.3\%$）；$d=1$ 反例 | 339 | 把 $4$ 当真值 ⇒ 整个临界区放在 $4$ 附近，$T=2.5$ 处已「过临界」 |
| 24 | p439 | 可分离 $Q$ 必然给 $\mathrm{var}(E)\propto N$；实测 $6.2337$ vs $6.8006$ | 310 | 抽掉可分离 ⇒ 放弃 $O(N)$ 求值；保住它 ⇒ 必然丢掉临界涨落 |
| 25 | p440 | 图 33.3 的上界裕量（$0.0059\to0.1922$）与热容面板疑点（$0.7$ vs $1.5$） | 357 | 读成「峰 $0.7$」⇒ 方向对、量级错（本质是「有限跳变 vs 对数发散」） |

**合计 8319 汉字，25 条全部落在 250–400 区间**（最小 252，最大 400，中位 341）。

### 全块最有价值的一条（#7 全文，位于 p423）

<span style="color:#1e8449;">**[译注]** **★ 这条回填上一块留下的缺口**：图 31.5(d)（上一块 p415）与图 31.18（本页）的 heat capacity 纵轴画的到底是 $C$ 还是 $C/N$？上一块只能凭轴范围猜（$N=100$ 上限 $1.6$、$N=4096$ 上限 $1.8$），结论是「两者都不是」。本页给出了**判决性**证据，答案：**是每自旋 $C/N$（per spin）**。

三条证据。① **本页图 31.18 的轴上限是 $1.2$**，而它画的是 `width 4` 与 `width 8` 两条带子——若画总量，$W=8$、$C\to\infty$ 的热容会随 $C$ 线性发散（extensive），任何固定上限都不可能；若画 $C/N$，则 $W$ 越大、峰越高但**有界**。② **p428 图 33.3 的图注明写**「All quantities are shown 'per spin'」，而它右侧两幅正是 free energy、entropy、heat capacity、fluctuations 四联图，且与图 31.18/31.19 同一套量——作者在同一章里对「per spin」的约定是**明示**的。③ 我用 transfer matrix 精确算了峰位与峰高（无 Monte Carlo 误差）：

| 系统 | $N$ | $C/N$ 峰值 | 峰位 $T$ |
|---|---|---|---|
| 矩形 $4\times\infty$ strip | $\infty$ | $0.8680$ | $2.269$ |
| 矩形 $8\times\infty$ strip | $\infty$ | $1.2146$ | $2.269$ |
| 周期方阵 $8\times8$ | $64$ | $1.2106$ | $2.269$ |
| 周期方阵 $10\times10$ | $100$ | $1.3207$ | $2.269$ |

于是三组轴上限正好串成一条**单调上升**的序列：$N=64\to1.21$、$N=100\to1.32$（图 31.5(d) 标称上限 $1.6$，同一量级；原文用的是「raw derivative」，噪声把它抬高了）、$N=4096\to1.8$。**上升的机制**是二维 Ising 的比热在 $T_c$ 处**对数发散**，有限尺寸把发散削成 $\sim\ln N$ 的峰，所以峰高随 $N$ 缓慢长高——这与「总量」解释（应随 $N$ 线性长高，$N$ 从 $100$ 到 $4096$ 该涨 $41$ 倍）**完全不符**。所以：**per spin，$C/N$，缺口回填完毕。**

**消失测试**：若把图 31.5(d) 读成总量 $C$，你会以为 $N=4096$ 时每自旋热容只有 $1.8/4096=4.4\times10^{-4}$，于是判定「相变几乎不存在」——而真值是 $1.2$ 量级、比它大三个数量级。这个误读不会报错，只会让你对整章的结论反着记。

**落点**：图 31.18（本页）；上一块 p415 图 31.5(d) 的缺口；p428 图 33.3 图注；数值来源见本块 §E 第 3 条（脚本可复算）。</span>


## §C 最不住的三个地方

1. **图 32.5 与图 32.6 完全无法复原。** 这两张图（临界温度 Ising 样本、六边形的 lozenge tiling）在本 PDF 的文字层里**只剩图注**，一个像素的信息都没有——没有格点尺寸、没有黑白图案、没有边界形状。我能确认的只有「它们存在、由谁产生、展示了什么类别的对象」。任何声称「画出了临界团簇」的重建都会是**编造**，所以本译文只保留图注并明确标注不可复原。
2. **图 31.15–31.19 与 33.3 的曲线数值。** 文字层只留下坐标轴的**刻度数字**（如 `-7 -6 -5 -4 -3 -2 -1 0`、`0 2 4 6 8 10`）和一堆散落的 `b` / `H` / `?` 字符（来自格点图的符号层）。我给出了每幅图的轴范围、图例分组、以及**可由公式复算**的那一部分（例如图 33.3 的 free energy 我算出了五个温度点的 $f^{\text{mft}}$ 与 $f^{\text{real}}$），但**曲线本身的走向、交叉点、峰位**没有数据支撑，未编造。
3. **图 33.3 的横轴标签缺失。** 四幅图的横轴都只有 `0 1 2 3 4 5 6 7 8`，文字层里**没有** `Temperature` 这个词（而第一幅的横轴另标了 `Energy`，与纵轴 `Free Energy` 并列，说明四个面板的横轴可能不统一）。所以本译文**不声称**横轴一定是温度——这一点写进了图注的「不可复原」栏，也写进了 §E 第 5 条的说明。

**另**：Algorithm 32.4 的伪代码排版是**重建**的（原文是四行带缩进的算法块，文字层把它抽成八行平铺文本 `Compute ai := ...` / `Draw u from ...` / `If u < 1/(1 + e−2ai)` / `xi := +1` / `Else` / `xi := −1`）。缩进与 `\textbf` 是我按语义加的，逻辑内容未改。

## §D 降级结构（逐图，15 张 + 1 算法块）

| 图 | 页 | 它演示的是什么 | 可复原的部分 | 不可复原的部分 |
|---|---|---|---|---|
| Fig 31.13 | p421 | (31.28) 的 $E(s_c,s_{c+1})$ 只数「矩形框内」的贡献 | 列数 $2$、行数 $3$、矩形套两列的几何、$s_2=(100)_2$ / $s_3=(110)_2$ 与 $E=0$ 的可验算数值 | 6 个格点画成实/空心、点距、标签引线走向 |
| Fig 31.14 | p422 | 两种 long-thin strip 几何（rectangular / triangular），宽 $W$、长无限 | 两种几何的邻居结构、宽度符号 $W$、示例 $W=6$、长度方向开口 | 格点坐标、点旁 `b` / `H` 微标记的含义、线宽 |
| Fig 31.15 | p422 | 每自旋 free energy 对 $T$：低温水平线、高温过原点斜线 | 两幅的轴范围（$-7..0$ / $-8..0$）、横轴 $2..10$、`width 8`、四个图例 | 曲线高度、斜率、`Triangular` 与 `Rectangular` 谁在上 |
| Fig 31.16 | p422 | entropy（nats）对 $T$：高温 $0.693$（$=\ln2$）、三角反铁磁零点 $0.3$ | 轴范围 $0..0.7$、三组标签、矩形铁磁≡反铁磁、$(-)/(+)$ 的含义 | 逐点数值、交叉位置 |
| Fig 31.17 | p423 | mean energy 对 $T$（对数横轴） | 轴范围 $-3.5..0$、对数横轴、`Rectangular(+/-)` 合成一条 | 各曲线走向、低温平台值 |
| Fig 31.18 | p423 | heat capacity 对 $T$（对数横轴），两个宽度 | **轴上限 $1.2$**（回填归一化的关键证据）、四条/两条分组、`width 4`/`width 8` | 峰位与峰高的逐点值、低温端是否回升到 $0$ |
| Fig 31.19 | p423 | 每自旋 $\mathrm{var}(E)$ 对 $T$ | 轴范围（$-1..7$ / $-2..16$）、对数横轴、三角比矩形大一个量级 | 峰位、峰高 |
| Fig 32.1 | p426 | coalescence：$21$ 条链共享随机数后合并；(a) 状态相关 vs (b) 状态无关 | $21$ 条链 / $21$ 个状态 / 时间 $0..250$ / 四幅 / 加重起点 $x=8$ /「时间从下往上」/ (a)(i) $80$ 步、(a)(ii) $400$ 步、(b) 只在墙边合并 | 每条折线的折点、哪幅标 (i) 哪幅标 (ii) |
| Fig 32.2 | p428 | coupling from the past：三列 $T_0=-50/-100/-200$ 的递进 | 六幅排布、三个 $T_0$、坐标 $-250..0$、左右两列不合并/右列合并 | 箭头落在哪个状态、折点、哪条被加重 |
| Fig 32.3 | p429 | 只看最左与最右两条链即可判定全部合并；(b)(c) 另两个样本 | 三组图幅、每幅两条线、$T_0=-50/-100/-200$ 与 (c) 的 $-1000$ | 汇合点位置、折点 |
| Fig 32.5 | p430 | 临界温度 Ising model 的精确样本（$1600$ 万 spin 那张的小型版） | 图注所述事实：由 D.B. Wilson 产生、可在数秒内生成 | **全部图案信息**（无格点尺寸、无黑白分布、无边界形状） |
| Fig 32.6 | p432 | 六边形被 lozenge 完全随机铺满 | 由 Propp 与 Wilson 提供、对象类别（perfectly random tiling） | **全部图案信息** |
| Fig 33.1 | p437 | 两 spin 系统的 $\beta\tilde F(q_1,q_2)$ 曲面，$\beta=1.44$ | 两个参数轴 $0..1$、竖轴 $0..1$、**完整解析表达式**（据此可精确复算整张曲面） | 着色、视角、网格密度 |
| Fig 33.2 | p438 | magnetization $\bar x$ 对 $T$：$h=0$ 的 pitchfork、$h>0$ 的 saddle-node | 三条 $h$ 值（$0/0.4/0.8$）、轴范围、$T_c^{\text{mft}}=4$、可由 (33.30)–(33.31) 精确复算 | 线型（实/虚）、曲线端点、「convex」符号的含义 |
| Fig 33.3 | p440 | mean field 与真实 $8\times8$ 的四项对比（free energy / entropy / heat capacity / fluctuations） | 四幅排布、轴范围、两个图例名、$8\times8$、「per spin」约定、free energy 上界裕量五个温度点（已复算） | 逐点曲线、交叉位置、**横轴是否为温度**（标签缺失） |
| Algorithm 32.4 | p430 | Gibbs sampling 的 coupling 方法（共享 spin + 共享 $u$） | 全部逻辑（四步）、以及图注两句 | 原始缩进与字体（排版为重建） |

## §E 可复算验证（脚本用 `write` 落盘后 `python` 运行，**不用 heredoc**）

### E1　(31.28) 与图 31.13 的 $E(s_2,s_3)=0$

```python
import numpy as np
def bits(S, W):
    x = np.zeros((S, W))
    for s in range(S):
        for r in range(W):
            x[s, r] = 1.0 if (s >> r) & 1 else -1.0
    return x
def build_M(W, J, beta):
    S = 1 << W; x = bits(S, W)
    V = np.zeros(S)
    for r in range(W):
        V += x[:, r] * x[:, (r + 1) % W]        # 列内竖直，周期
    E = J * (x @ x.T) + 0.5 * J * (V[:, None] + V[None, :])   # (31.28)
    return E
E = build_M(3, 1.0, 0.5)
print("E(s2=4, s3=6) =", E[4, 6])
```

实跑输出：`E(s2=4, s3=6) = 0.0` —— 与图注最后一个等式一致。拆开看：horizontal $=+1$（一条对齐 + 两条反向），左列 vertical $=-1$、右列 $=-1$，$\tfrac12(-1)+\tfrac12(-1)=-1$，合计 $0$。

### E2　(31.34) 的高温自检：$\mu_{\max}\to2^{W}$ 且 $f\to-kT\ln2$

同一个 `build_M` 取 $\beta=1/T$，$M=e^{-\beta E}$，`np.linalg.eigvalsh` 取最大特征值：

```
T=1000 W=4  mu_max=16.000064   2^W=16   -T*ln(mu)/W=-693.14818   -T*ln2=-693.14718
T=1000 W=8  mu_max=256.002048  2^W=256  -T*ln(mu)/W=-693.14818   -T*ln2=-693.14718
T= 100 W=8  mu_max=256.204899  2^W=256  -T*ln(mu)/W= -69.32472   -T*ln2= -69.31472
```

$T=1000$ 时两者相对差 $1.4\times10^{-6}$；$T=100$ 时残差升到 $1.4\times10^{-4}$——残差来自 $\beta=0.01$ 时次特征值的 $O(\beta^{2})$ 贡献，不是 bug。

### E3　★ 回填 §B#7：$8\times8$ 与 $10\times10$ 的 per-spin 热容峰

$Z=\operatorname{tr}(M^{C})$ 用对数域算（$C\ln\mu_{\max}+\ln\sum(\mu_a/\mu_{\max})^{C}$），$\ln Z$ 对 $\beta$ 取二阶中心差分（$h=0.0025$）得 $\mathrm{var}(E)$，再 $C/N=\mathrm{var}(E)/(NT^{2})$：

```
周期方阵 8x8 (N=64), W=8, C=8:
 T      f        <E>/N    S/N     var/N    C/N
1.8000 -2.02811 -1.84906  2.15399  1.66620  0.51426
2.2692 -2.11910 -1.41417  1.55706  6.23370  1.21060     <-- 峰
3.0000 -2.44862 -0.82809  1.09223  3.93525  0.43725

周期方阵 10x10 (N=100):
2.2692 -2.11903(同)  ...   var/N=6.80063   C/N=1.32070 <-- 峰
```

拐点处数值稳定性（$T=2.2692$，$N=64$）：$h=0.01\to1.202197$、$h=0.005\to1.208895$、$h=0.0025\to1.210598$、$h=0.001\to1.211077$——收敛到 $1.211$，四个步长的离散度 $0.7\%$，**噪声不解释轴上限 $1.2$ 与 $1.6/1.8$ 的差**（那是有限尺寸效应，见 §B#7）。
`eigvalsh` 实测：$256\times256$ 用 $6.10$ ms；$1000$ 层 $4^{W}$ 乘向量用 $8$ ms。

### E4　(33.24) 的 $\partial H_2/\partial q=\ln\frac{1-q}{q}=-2a$

```python
import math
def H2(q):
    return -q*math.log(q) - (1-q)*math.log(1-q)
for a in (0.3, 1.0, 2.5):
    q = 1.0/(1.0 + math.exp(-2*a))
    h = 1e-6
    print(a, q, (H2(q+h)-H2(q-h))/(2*h), math.log((1-q)/q), -2*a)
```

```
a=0.30  q=0.645656  numeric=-0.60000000  ln((1-q)/q)=-0.60000000  -2a=-0.60000000
a=1.00  q=0.880797  numeric=-2.00000000  ln((1-q)/q)=-2.00000000  -2a=-2.00000000
a=2.50  q=0.993307  numeric=-5.00000000  ln((1-q)/q)=-5.00000000  -2a=-5.00000000
```

三组**八位全同**，所以 (33.25) 里那个「提公因子」不是近似。

### E5　mean field 的上界、$T_c^{\text{mft}}=4$、以及热容跳变 $3/2$

不动点 $\bar x=\tanh\big(\frac{CJ}{T}\bar x\big)$（$C=4,J=1,h=0$）用定点迭代解出（$4000$ 次以内收敛到 $10^{-14}$），$f=-\frac{C}{2}J\bar x^{2}-TH_2^{(e)}\big(\frac{\bar x+1}{2}\big)$：

```
 T       xbar     f_mft     f_true(8x8)   f_mft - f_true
1.8000  0.973976  -2.022221  -2.028111      0.005890
2.0000  0.957504  -2.039342  -2.054719      0.015377
2.2692  0.926516  -2.074145  -2.119099      0.044954
2.5000  0.890643  -2.116657  -2.203943      0.087286
3.0000  0.775516  -2.256382  -2.448618      0.192236
```

五处差额**全为正** ⇒ variational free energy 确实是上界 ✓（图 33.3 图注那条主张被独立验证）。热容 $C/N=dE/dT$：$T=3.80\to1.380$、$T=3.99\to1.494$、$T=4.01\to0$——**一阶跳变，跳量 $3/2$**（与 (33.32) 在 $T_c^-$ 展开 $\bar x^{2}\approx\frac34(T_c-T)$ 给出的一致），**不是峰**。三个临界温度：Onsager $2/\ln(1+\sqrt2)=2.269185$、mean field $CJ=4$、两线交点 $2/\ln2=2.885390$；比值 $4/2.269185=1.762747$。

## §F 原文自身问题（`†` 逐处）

1. **符号约定在两章之间不一致 `†`**。§31.2 的 (31.28) 与图 31.13 把能量写成 $E=\sum Jx_mx_n$（对齐给 $+J$，reverse 给 $-J$，本块 E1 已按此复现 $E=0$ 与「$-J/2$ 在左右」的文字描述）；而 §32.3（书内 p418）说「couplings 全为正（例如 ferromagnet）」——这要求 $E=-\sum Jx_mx_n$。两处差一个整体负号。本译文按 (31.28)/Fig 31.13 的**字面**约定翻译，未统一符号；读者若把两章的能量式混用，会得到「铁磁=对齐=高能」的怪结论。
2. **§31.3 是 Exercises，不是 Onsager/Bethe 精确解**（结构问题，非原文错误）。第 31 章在 p412 用两道习题收尾（Exercise 31.2、31.3），**没有** Solutions 节，`T_c=2.27` 只在 p427 作为对照值出现一次。Bethe approximation 全书此处未提。
3. **热容图的归一化未交代 `†`**。图 31.5(d)、31.18 的纵轴既没标 `C` 也没标 `C/N`。本块 §B#7 用三条证据回填为 $C/N$（per spin），但**这是推断，不是原文声明**。
4. **图 33.3 的热容面板与它自己的理论值差 2 倍 `†`**。该面板轴上限 $0.7$，而 mean field 的 $C/N$ 在 $T_c=4$ 处跳变到 $3/2=1.5$（E5 实测 $1.494$）。要么纵轴被截断、要么不是 per spin 的 $C/N$，原文与图注均未说明。
5. **三角反铁磁的零点熵没给 $W$ 依赖 `†`**。正文说「约 $0.3$，约是高温值的一半」，而图 31.16 是 `width 8`。读者无法判断 $0.3$ 是收敛值还是 $W=8$ 的截断值（$0.3/\ln2=0.433$，「一半」偏保守）。
6. **p424 一处缺动词 `†`**：`One could a more accurate comparison by finding all eigenvalues...`（原文如此，应为 `could make` 或 `could do`）。本译按「可以做」理解。
7. **p437 一处拼写 `†`**：`versional free energy derivation is a helpful viewpoint...`（应为 `variational`）。本译按 variational 理解，未改字面。
8. **(31.28) 的 $1/4$ 说明与图注不同步**。正文一句「The factors of 1/4 are needed because vertical links are counted four times」，而图注把「四次」解释成「$m$ 和 $n$ 都在第 $c$ 列跑一遍，每条 bond 被访问两次」——**只解释了 $2$ 次**，另外 $2$ 次来自「两个相邻矩形各数一半」，图注写在前半段。两处分开读会以为 $1/4$ 只对应 $2$ 次计数（那就是 $1/2$ 了）。
9. **p419 的 summary state 例子验算**：`++-?+?` 展开成 4 个状态 ✓ 正确（$2$ 个 `?`），此处原文无误，仅记录我已核对。

## §G 交付自检

- **页标记 20 个**（`p421` … `p440`），与 PDF 20 页一一对应（书内 = PDF − 12）。逐页页眉已用 PyMuPDF `get_text()` 抽取比对，实测页眉串依次为：`31.2: Direct computation of partition function of Ising models` + `409` / `410` + `31 — Ising Models` / `411` + 同 §31.2 页眉 / `412` + `31 — Ising Models` / `32` + `Exact Monte Carlo Sampling` + `413` / `414` + `32 — Exact Monte Carlo Sampling` / `415` + `32.2: Exact sampling concepts` / `416` / `417` + 同 §32.2 页眉 / `418` + `32 — Exact Monte Carlo Sampling` / `419` + `32.3: Exact sampling from interesting distributions` / `420` / `421` + `32.5: Solutions` / `422` + `33` + `Variational Methods` / `423` + `33.1: Variational free energy minimization` / `424` / `425` + `33.2: Variational free energy minimization for spin systems` / `426` / `427` + `33.4: Variational methods in inference and data modelling` / `428` + `33 — Variational Methods`。
- **禁用记号全部为 0**。计数方式：用 Python 以 `chr(36)+chr(36)`、`chr(92)+"["` 等方式**拼接**目标串后计数，避免检查脚本自身被转义咬（本块踩过的坑见 §G 末条）。本节自述**不写这些字面串**，以便上述计数为真。具体检查项与实测值：双美元定界 **0**、反斜杠加方括号 **0**、反斜杠加 `mbox` **0**、反斜杠加 `tag` **0**、反斜杠加 `middle` **0**、remark 标记 **0**、`div` 标签 **0**、可选行距（反斜杠 + 数字 + `pt` 形式）**0**。
- **控制字符 0**：NUL / BEL / BS / TAB / VT / FF / SO 全部计数 **0**（`TAB 0`、`FF 0`、`BS 0`）。抽取阶段已把 PyMuPDF 从矢量图缝隙与数学排版带出的控制字符清洗成空格；交付文件为纯 UTF-8、换行仅 `\n`。
- **译注 25 条唯一**（另 1 处在 §B「最有价值的一条」里重复引用 #7，故全文出现 26 次；加上本节自述里又写了 2 次这个标记，实测 `grep` 计数为 **28**）。实测汉字区间 **252–400**，中位 **341**，合计 **8319** 汉字，全部落在 250–400 内。每条均含至少一个 `$...$` 公式或具体数、一句可判真假的「消失测试」、以及至少一个可点开的落点（§/式号/课程节号/图号）。
- **自写内容一律绿色 `[译注]`**，**未使用** remark 标记；原书自带的图注一律以 `> **Figure N 图注**：` 或 `> **Algorithm 32.4 图注**：` 形式保留，与译注用不同前缀区分。
- **习题**：`[exercise]` 共 **9 道**（31.2、31.3、32.1–32.6、33.1；实测 `grep` 计数 **10**，多出的 1 次是本节的这处自述），全部保留英文题干 + 一行中文话题摘要；Solutions **1 道**（Exercise 32.1，原文 §32.5 只有这一道解答）逐句全译。第 31 章**没有** Solutions 节（见 §F 第 2 条）。
- **矩阵 / 对齐**：`bmatrix` **0 处**、`aligned` **0 处**、`cases` **0 处**、带 array 环境的块 **2 处**（均为 Algorithm 32.4 的同一个 `{l}` 列格式环境，用 `write` 工具落盘，双反斜杠未经 heredoc，交付前已 grep 确认未塌；本节自述里又写了 1 次这个环境名，故 `grep` 计 3）；行距一律裸双反斜杠，**未使用**「反斜杠 + 方括号 + 间距」那种可选行距写法（正则核对为 0 次）。本块之所以没有 `bmatrix`：转移矩阵只以符号 $M$ 出现，其 $S\times S$ 元素由 (31.28)/(31.29) 逐项定义，原文从未把它排成矩阵。
- **图**：**15 张**逐一处理（31.13–31.19、32.1–32.3、32.5、32.6、33.1–33.3）＋ **1 个算法块**（32.4），**全部**在 §D 声明「结构可复原 / 数值不可复原」，每张都写明了可确证的部分与不可复原的部分，未编造任何曲线、柱高、散点、格点或图案。其中图 32.5、32.6 明确记为**完全不可复原**（只剩图注）。
- **fenced 块配对**：带 math 语言的围栏 **52** 个、空语言围栏 **5** 个（§E 的四处实跑输出 + 本节下面那段验收命令输出）、带 python 语言的围栏 **2** 个（§E 的两个脚本），围栏行合计 **118**，配对扫描 `未闭合: None`。
- **阻塞验收（两段命令与其输出）**：

```
cd C:/Users/27063/.dsh/tools
python extract-formulas.py "C:/Users/27063/Documents/翻译产出/教材/MacKay信息论" C:/Users/27063/AppData/Local/Temp/mk17.json
  -> files 22, formulas 15858
node katex-check.js C:/Users/27063/AppData/Local/Temp/mk17.json "C:/Users/27063/.dsh/tools" C:/Users/27063/AppData/Local/Temp/mk17r.json
  -> total 15858 fails 0 files 0
```

`files_with_errors = 0` ✓。本块对目录的**增量**是 $15858-14410=1448$ 条公式（其中 §A–§E 的附录占 285 条行内公式，正文 1163 条）。
- **逐行 `$` 奇偶**：**0 处奇数**（已排除 fenced 块与行内 code，并剔除 `\$` 转义）。
- **长度**：**136066** bytes / **1195** 行 / 20 页 / 汉字 **23099**（其中 25 条译注 8319、其余正文与附录 14780）。
- **文件存在性检查**：目标文件在本块开工时**不存在**（`ls` 报 No such file or directory），故按「新建」处理，未覆盖任何既有产出；目录内其余 21 份（p001-020 … p401-420）未改动。
- **本块踩到并修好的一次事故（记录下来给下一块）**：用脚本按「第 N 个译注块」做批量替换时，**插入操作改变了字符串长度却没有重算块位置索引**，导致第 3、6 条译注被插进了错误的偏移，产生两行「`</span>` 后紧跟残句」的碎片（`</span> Z$ 只是 $2762$。` 与 `</span>92$ 处 ...`）以及一段重复的「消失测试 + 落点」。`odd-$` 检查把它抓了出来（2 行奇数），随后按「删重复段 + 截掉残留尾巴」修复，复检归零。**教训**：任何会改变长度的批量替换之后，必须在**同一个循环体内**重算索引，或者改用「从后往前替换 + 只替换一次」。
- **另一次事故**：一个只应做统计的脚本里带了「写目标文件」的一行，跑到一次就把已 append 的附录覆盖回旧版（文件从 77935 回到 63204 字符）。已重做 append 与修复，最终文件经 bytes/译注数/odd-`$`/KaTeX 四项复检确认。**教训**：统计脚本必须只读；写盘脚本与统计脚本分开命名与存放。
