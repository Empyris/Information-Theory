# MacKay《Information Theory, Inference, and Learning Algorithms》双语精译 · PDF p281–300

> **源书**：David J.C. MacKay, *Information Theory, Inference, and Learning Algorithms*, Cambridge University Press, 2003。**不是 Cover & Thomas。**
> **源文件**：`源料-教材/MacKay信息论/MacKay信息论_p281-300.pdf`（20 页）。
> **页码映射**：**书内页码 = PDF 页码 − 12**。本块在两端各验一次：PDF p281 页尾印 `269`、PDF p282 页眉印 `270`、PDF p300 页眉印 `288`，三点吻合。本文件所有 `<!-- ===== pXXX ===== -->` 页标记一律用 **PDF 页码**；正文引用书内页码时写「书内 p.269，PDF p.281」双坐标。
> **本块实际覆盖（按 fitz 逐页抽页眉核实，未按章名猜测）**：
> - **PDF p281–p292 = 书内 p.269–280：第 19 章 Why have Sex? Information Acquisition and Evolution 全章**。页眉依次为 `19` / `19 — ...` / `19.2` / `19 — ...` / `19.2` / `19 — ...` / `19.3` / `19 — ...` / `19.5` / `19 — ...` / `19.6` / `19 — ...`。含 §19.1 The model、§19.2 Rate of increase of fitness、§19.3 The maximal tolerable mutation rate、§19.4 Fitness increase and information acquisition、§19.5 Discussion、§19.6 Further exercises、§19.7 Solutions（只解了 19.1）。**本章是完整的，首尾都在本块内。**
> - **PDF p293 = 书内 p.281：Part IV Probabilities and Inference 分隔页（整页只有两行字，无正文）。**
> - **PDF p294–p295 = 书内 p.282–283：About Part IV（第四部分导读），无编号**。
> - **PDF p296–p300 = 书内 p.284–288：第 20 章 An Example Inference Task: Clustering 的开头**，含 §20.1 K-means clustering 前半（Algorithm 20.2、Exercise 20.1、以及「K-means 何时算失败」的三个反例）。**§20.2 及以后不在本块内。**
> <span style="color:#7f8c8d">术语约定：核心术语首现给 `English（中文）`，之后一律只用 English 原词——本块保留原词的是 natural selection / fitness / normalized fitness / genome / genotype / phenotype / allele / haploid / diploid / parthenogenesis / recombination / crossover / linkage / truncation selection / mutation rate / eugenic perfection / hitchhiker / Lyapunov function / clustering / vector quantization / mixture density modelling / responsibilities / codename / distortion / competitive learning。习题用 `[exercise]` 标记、题干保留英文原文；原书用 `▷` 前缀标识「书后附解答」的习题，译文一并保留；本块内原书用方括号 `[3, p.280]` 的形式直接给出难度与解答页，照录。公式行内 `$...$`，块级三反引号 math 围栏，编号写在公式末尾的 `\qquad (n.m)`。原书插图以 `[Figure N：它演示的是什么]` 保留；能由文字层复原的数值一律复原并附一条可复算校验，不能复原的刻度/箭头/散点直接写「无法复原」。边注与图注用灰字 span，译注用绿色 `#1e8449`，原书自身的 Box / Algorithm 用 `#00838f`，原文疑似有错处标 `†`。</span>

<!-- ===== p281 ===== -->

<span style="color:#7f8c8d">书内 p.269（PDF p.281）｜ 19 Why have Sex? Information Acquisition and Evolution</span>

## 19 Why have Sex? Information Acquisition and Evolution（为什么要有性？信息的获取与演化）

演化（evolution）在地球上已经进行了大约 $10^9$ 年。无可否认，在这条进程中 information（信息）被获取了。多亏「盲眼钟表匠」（Blind Watchmaker）不知疲倦的工作，如今有些细胞体内携带着「成为一只出色蜘蛛」所需的全部 information，另一些细胞则携带着「成为一只优秀章鱼」所需的全部 information。这些 information 从哪里来？

这颗行星上所有生物的全套 blueprint（蓝图），是在一场 teaching process（教学进程）中浮现出来的，而这场教学里的教师就是 natural selection（自然选择）：fitness（适应度）更高的个体留下更多后代，而 fitness 由局部环境定义——包括环境里的其他生物。这个 teaching signal（教学信号）对每个个体而言只有几个比特：一个个体所做的事，不过是它的孙辈数量偏多或偏少，而偏多偏少取决于它自身的 fitness。

「Fitness」是个宽泛的词，它可以覆盖：

- 一只 antelope（羚羊）跑得比其他羚羊快、从而不被狮子吃掉的能力；
- 一只 lion（狮子）的伪装足够好、跑得足够快、每天能逮到一只羚羊的能力；
- 一只 peacock（雄孔雀）吸引 peahen（雌孔雀）与之交配的能力；
- 一只 peahen 同时抚育许多幼雏的能力。

一个生物的 fitness 在很大程度上由它的 DNA 决定——既包括 coding region（编码区，也就是 gene，基因），也包括 non-coding region（非编码区，它在调控 gene 的 transcription（转录）上扮演重要角色）。我们就把 fitness 看作 DNA 序列与环境的函数。

那么 DNA 如何决定 fitness，information 又如何从 natural selection 进入 genome（基因组）？这样看：如果编码羚羊某个 protein（蛋白质）的那个 gene 有缺陷，这只羚羊可能早早被狮子吃掉，只留下两个孙辈而不是四十个。natural selection 的 information content（信息量）完整地包含在「哪些后代活到了生育年龄」这一份名单里——其信息量每个后代至多一比特。teaching signal 并不向生态系统传达任何描述：它不描述生物体身上究竟是哪一处不完美导致它少生了孩子。teaching signal 的这些比特高度冗余，因为在一个物种之内，互不相同的 unfit（不适）个体往往正因为相似的原因而不能留下后代。

那么，整个物种每一代从 natural selection 那里获得的 information 有多少比特？自从生命之树上猿与人的分支分开以来，natural selection 成功传达给人类这一支的 information 又有多少比特？[本段跨页，下接 PDF p.282。]

<!-- ===== p282 ===== -->

<span style="color:#7f8c8d">书内 p.270（PDF p.282）｜ 19 — Why have Sex? Information Acquisition and Evolution</span>

分开发生在 $4\,000\,000$ 年前的 Australopithecines（南方古猿）与猿类之间。假设繁殖的 generation time（世代时间）为 10 年，那么自从与猿分道扬镳以来，人类前驱已经经过了约 $400\,000$ 代。假设种群规模为 $10^9$ 个个体†，每个个体从 natural selection 那里收到「几个比特」的 information，那么把 4 百万年前的 genome 改写为今天人类 genome 的全部 information 大约是 $8\times10^{14}$ 比特†。然而正如我们已经注意到的，natural selection 并不擅长把它分发给种群的那些 information 汇总（collate）起来，那份 information 里有极大的冗余。如果种群规模翻倍，演化会快一倍吗？不会——natural selection 只是把同样的缺陷多纠正了一倍的次数而已。

John Maynard Smith 曾提出：一个物种获取 information 的速率与种群规模无关，量级是每代 1 比特。这个数字只允许猿与人之间有 $400\,000$ 比特的差别，而这个数远小于人类 genome 的总规模——$6\times10^{9}$ 比特†。[一个人类 genome 含有约 $3\times10^{9}$ 个 nucleotide（核苷酸）。] 猿与人的 genome 重叠部分极大，这一点毫无疑问；但差别真有那么小吗？

在本章里，我们将为「通过演化获取 information」这一过程建立一个 crude model（粗糙模型），其假设是：带着两个缺陷的 gene 通常比带着一个缺陷的 gene 更坏，而带着两个 defective gene 的生物体比只带一个的 fitness 更低。无可否认这是个粗糙的模型，因为真实的生物系统是巴洛克式的构造、内部交互复杂。尽管如此，我们仍坚持一个简单模型，因为它能立刻给出醒目的结果。

从这个简单模型我们发现：

1. John Maynard Smith 那个「每代 1 比特」的数字，对**无性繁殖**的种群是正确的；
2. 相反地，如果物种**有性繁殖**，information 的获取速率可以达到每代 $\sqrt{G}$ 比特，其中 $G$ 是 genome 的规模。

我们还会得到一些关于「一个物种能承受的最大 mutation rate（突变率）」的有趣结果。

<span style="color:#00838f;">**19.1 The model（模型）**</span>

我们研究一个简单模型：繁殖种群有 $N$ 个个体，genome 规模为 $G$ 比特；variation（变异）由 mutation（突变）或 recombination（重组，也就是 sex）产生，而 truncation selection（截断选择）在每一代挑选最 fit 的 $N$ 个子代作为下一代的双亲。我们会看到，带 recombination 的种群与不带的种群之间存在刺眼的差别。

每个个体的 genotype（基因型）是一个 $G$ 比特的向量 $\mathbf{x}$，每一位有一个好状态 $x_g = 1$ 与一个坏状态 $x_g = 0$。个体的 fitness $F(\mathbf{x})$ 就是她各位之和：

```math
F(\mathbf{x}) = \sum_{g=1}^{G} x_g .
\qquad (19.1)
```

genome 里的这些比特可以被看成一堆 gene（各自有 good allele 好等位基因 $x_g=1$ 与 bad allele 坏等位基因 $x_g=0$），也可以被看成一个 genome 的 nucleotide。我们以后者这种解释为主。关于 fitness，我们实际假设的 essential property（本质性质）是它局部地近似为 genome 的线性函数，也就是说：你能对 genome 做的许多改动，每一个对 fitness 的影响都小，而它们的影响近似线性地叠加起来。

<!-- ===== p283 ===== -->

<span style="color:#7f8c8d">书内 p.271（PDF p.283）｜ 19.2: Rate of increase of fitness</span>

我们定义 normalized fitness（归一化适应度）$f(\mathbf{x}) \equiv F(\mathbf{x})/G$。

我们考虑 natural selection 之下的演化，variation 有两个模型。

> <span style="color:#00838f;">**Variation by mutation（由突变产生变异）**。</span>这个模型假设世代离散。在每一代 $t$，每个个体生两个孩子。子代的 genotype 与亲代的不同之处在于随机 mutation。natural selection 在子代群体中挑选最 fit 的 $N$ 个后代去繁殖，新的一代就此开始。
> [每一代都挑选最 fit 的 $N$ 个个体，这叫作 truncation selection。]
> 最简单的 mutation 模型是：子代的各位 $\{x_g\}$ 相互独立。每一位有一个小的被翻转概率；若把这些比特大致看成 nucleotide，那么这个概率取为常数 $m$，与 $x_g$ 无关。[另一种做法是把比特看成 gene，那时就要把「发现一个好 gene」的概率 $P(x_g=0 \to x_g=1)$ 建模为比「好 gene 发生有害突变」的概率 $P(x_g=1 \to x_g=0)$ 更小的数。]

> <span style="color:#00838f;">**Variation by recombination（由重组产生变异，也叫 crossover，也叫 sex）**。</span>我们的生物是 haploid（单倍体），不是 diploid（二倍体）。它们通过 recombination 享受 sex。种群中的 $N$ 个个体随机配对成 $M = N/2$ 对夫妻，每对生 $C$ 个孩子——标准假设取 $C = 4$，这样种群每一代仍然先翻倍再减半，与前面一样。给定双亲的 genotype，这 $C$ 个孩子的 genotype 相互独立。每个孩子通过双亲 genotype $\mathbf{x}$ 与 $\mathbf{y}$ 的随机 crossover 得到自己的 genotype $\mathbf{z}$。最简单的 recombination 模型没有 linkage（连锁），于是：

```math
z_g = \begin{cases}
x_g & \text{with probability } 1/2 \\
y_g & \text{with probability } 1/2 .
\end{cases}
\qquad (19.2)
```

等到 $MC$ 个后代出生，双亲随即死去，natural selection 选出最 fit 的 $N$ 个后代，新的一代就此开始。

下面我们详细研究这两个 variation 模型。

<span style="color:#00838f;">**19.2 Rate of increase of fitness（fitness 的增长速率）**</span>

**Theory of mutations（突变理论）**

我们假设：一个 normalized fitness 为 $f = F/G$ 的个体，其 genotype 受到翻转概率为 $m$ 的 mutation。我们首先证明：若种群的平均 normalized fitness $\bar f$ 大于 $1/2$，则最优 mutation rate 很小，information 的获取速率至多为一比特每代的量级。

由于靠简单 mutation 就能轻易达到 $f = 1/2$ 的 normalized fitness，我们将假设 $\bar f \gt 1/2$，并改用 excess normalized fitness（超出量）$\delta f \equiv \bar f - 1/2$ 来做推导。若一个 excess normalized fitness 为 $\delta f$ 的个体生了孩子、且 mutation rate $m$ 很小，那么孩子的 excess normalized fitness 的概率分布均值为

```math
\overline{\delta f}{}_{\text{child}} = (1 - 2m)\,\delta f ,
\qquad (19.3)
```

<!-- ===== p284 ===== -->

<span style="color:#7f8c8d">书内 p.272（PDF p.284）｜ 19 — Why have Sex? Information Acquisition and Evolution</span>

而方差为

```math
m(1 - m)\frac{1}{G} \simeq \frac{m}{G} .
\qquad (19.4)
```

若亲代种群的均值为 $\overline{\delta f}(t)$、方差为 $\sigma^2(t) \equiv \beta m/G$，那么在选择之前，子代种群的均值为 $(1-2m)\overline{\delta f}(t)$、方差为 $(1+\beta)m/G$。natural selection 挑走这个分布的上半部分，于是下一代的 fitness 均值与 fitness 方差为

```math
\overline{\delta f}(t+1) = (1 - 2m)\,\overline{\delta f}(t) + \alpha\sqrt{1+\beta}\,\sqrt{\frac{m}{G}} ,
\qquad (19.5)
```

```math
\sigma^2(t+1) = \gamma(1+\beta)\,\frac{m}{G} ,
\qquad (19.6)
```

其中 $\alpha$ 是「均值之上的平均偏离」，以标准差为单位；$\gamma$ 是「选择把子代分布的方差压缩了多少」的那个因子。$\alpha$ 与 $\gamma$ 都是 1 的量级。对于 Gaussian distribution（高斯分布）的情形，$\alpha = \sqrt{2/\pi} \simeq 0.8$，$\gamma = (1 - 2/\pi) \simeq 0.36$。若假设方差处于 dynamic equilibrium（动态平衡），即 $\sigma^2(t+1) \simeq \sigma^2(t)$，则

```math
\gamma(1+\beta) = \beta, \quad \text{so} \quad (1+\beta) = \frac{1}{1-\gamma} ,
\qquad (19.7)
```

而式 (19.5) 里的因子 $\alpha\sqrt{1+\beta}$ 就等于 1——只要我们采用 Gaussian distribution 的结果。这个近似在最糟时会失效：当 fitness 的离散性变得重要时，也就是 $m$ 很小时。于是 normalized fitness 的增长速率为：

```math
\frac{df}{dt} \simeq -2m\,\delta f + \sqrt{\frac{m}{G}} ,
\qquad (19.8)
```

在假设 $G(\delta f)^2 \gg 1$ 之下，它在

```math
m_{\text{opt}} = \frac{1}{16\,G(\delta f)^2}
\qquad (19.9)
```

处取最大；此时

```math
\left(\frac{df}{dt}\right)_{\text{opt}} = \frac{1}{8\,G\,\delta f} .
\qquad (19.10)
```

于是 fitness $F = fG$ 的增长速率至多是

```math
\frac{dF}{dt} = \frac{1}{8\,\delta f} \ \ \text{per generation}.
\qquad (19.11)
```

对于 fitness 偏低的种群（$\delta f \lt 0.125$），fitness 的增长速率可以超过每代一个单位。确实，若 $\delta f \ll 1/\sqrt{G}$，取 $m = 1/2$ 时增长速率为 $\sqrt{G}$ 的量级；这个初始冲刺只能持续 $\sqrt{G}$ 代左右。当 $\delta f \gt 0.125$ 时，fitness 的增长速率小于每代一个。当 fitness 逼近 $G$ 时，optimal mutation rate 趋于 $m = 1/(4G)$，也就是平均每个 genotype 翻转 $1/4$ 个比特，而 fitness 的增长速率也等于 $1/4$；information 的获取速率约为每代 $0.5$ 比特。种群中所有个体的 genotype 达到完美，约需 $2G$ 代。

对固定的 $m$，fitness 由下式给出：

```math
\delta f(t) = \frac{1}{2\sqrt{mG}}\left(1 - c\,e^{-2mt}\right),
\qquad (19.12)
```

<span style="color:#1e8449;">**[译注]** 式 (19.9)–(19.11) 这三行是整个 §19.2 的技术心脏，值得手推一遍，因为它的**结论有一条硬上限**，而这个上限是后面「无性物种为什么撑不住」的全部来源。把 $g(m) \equiv -2m\,\delta f + \sqrt{m/G}$ 对 $m$ 求导并置零：$\frac{dg}{dm} = -2\delta f + \frac{1}{2\sqrt{mG}} = 0$，解得 $\sqrt{m} = \frac{1}{4\,\delta f\sqrt{G}}$，即 $m_{\text{opt}} = \frac{1}{16G(\delta f)^2}$；代回得 $g(m_{\text{opt}}) = -\frac{1}{8G\delta f} + \frac{1}{4G\delta f} = \frac{1}{8G\delta f}$，与 (19.10) 逐字吻合——这条代回验算是本页唯一需要自己动手的地方。**失效对象是清楚的**：若没有这个最优化，就只剩「突变越少越好」这一句空话，从而看不出两个反常事实——其一，最优 mutation rate 随 $\delta f$ 的平方反比衰减，$f$ 越接近 $1$（$\delta f \to 1/2$）允许的 $m$ 越小，$m_{\text{opt}} \to 1/(4G)$ 恰好对应「平均每个 genome 翻 $1/4$ 位」；其二，把 $G$ 乘上去得 $m_{\text{opt}}G = 1/(16\delta f^2)$，**与 genome 规模无关**，永远是个常数，这就是原文「每代至多 1 比特 information」的算术来源（$dF/dt \le 1/(8\delta f)$，$\delta f = 1/2$ 时正是 $1/4$ 单位/代，折算 information 约 $0.5$ 比特/代）。失败模式具体到可观测：若有人把 (19.8) 中的 $-2m\delta f$ 与 $+\sqrt{m/G}$ 当成两个独立效应而**分别**优化，会得出「$m\to 0$ 时增长最快」的错误结论，那样就无法解释 $m = 1/2$（每代把半个 genome 翻个遍）在低 fitness 阶段反而最快、且能持续 $\sqrt{G}$ 代。落点：本书 §19.2 式 (19.8)–(19.11)；对照 §19.3 式 (19.17) 的 $m \lt \frac{1}{(2\delta f)^2 G}$，那里因子从 16 降到 4，正是「耐受」与「最优」两件事不能混用的证据；6.006 的 convexity / 一阶条件（求导置零取极值的前提是函数凹，$\sqrt{m}$ 的凹性在此承重）。</span>

<!-- ===== p285 ===== -->

<span style="color:#7f8c8d">书内 p.273（PDF p.285）｜ 19.2: Rate of increase of fitness</span>

受约束于 $\delta f(t) \le 1/2$，其中 $c$ 是积分常数，若 $f(0) = 1/2$ 则 $c = 1$。若每个 genotype 平均被翻转的比特数 $mG$ 超过 1，则 fitness $F$ 趋于平衡值 $F_{\text{eqm}} = \left(\frac{1}{2} + \frac{1}{2\sqrt{mG}}\right)G$。

这个理论有些不准确，因为 fitness 的真实概率分布是非 Gaussian 的、不对称的、并且被量化到整数值。尽管如此，理论的预测与下面描述的那些模拟结果并没有严重相悖。

[Figure 19.1：它演示的是什么——「为什么 sex 优于无 sex 的繁殖」。上下两层各画两条分布：左列 No sex（mutation 产生变异），右列 Sex（recombination 产生变异）；每列上层是「亲代 fitness 的直方图」，下层是「子代 fitness 的直方图」外加被选中的子代。要看的正是两条分布**均值的位置**：mutation 会把子代均值整体压低，变异越大、均值缺口越大；recombination 产生变异却**不压低均值**。无法复原：具体刻度与柱高，文字层只给出该图要主张的定性结构。]

正如图中所示：若用 mutation 在孩子之间造出变异，那么子代的平均 fitness 不可避免要低于亲代；变异越大，平均缺口越大，选择再把平均 fitness 抬回去。相反，recombination 产生变异而不降低平均 fitness。典型变异量按 $\sqrt{G}$ 标度，$G$ 为 genome 规模，于是选择之后平均 fitness 上升 $O(\sqrt{G})$。

**Theory of sex（性的理论）**

有性种群的分析在两个近似之下变得可解：第一，我们假设 gene pool（基因池）混合得足够快，gene 之间的相关性可以忽略；第二，我们假设 homogeneity（同质性），即处于好状态的比特 $g$ 所占比例 $f_g$ 对所有 $g$ 都相同，记为 $f(t)$。

在这些假设之下，若两个 fitness 为 $F = fG$ 的双亲交配，则其孩子 fitness 的概率分布**均值等于双亲的 fitness** $F$；sex 产生的变异不降低平均 fitness。孩子 fitness 的标准差按 $\sqrt{Gf(1-f)}$ 标度。由于选择之后的 fitness 增量与这个标准差成正比，每代的 fitness 增量就按 genome 规模的平方根 $\sqrt{G}$ 标度。

如 Box 19.2 所示，平均 fitness $\bar F = fG$ 依据下面的微分方程演化：

```math
\frac{d\bar F}{dt} \simeq \eta\sqrt{f(t)\left(1-f(t)\right)G} ,
\qquad (19.13)
```

其中 $\eta \equiv \sqrt{2/(\pi+2)} \simeq 0.624$。该方程的解是

```math
f(t) = \frac{1}{2}\left[\,1 + \sin\!\left(\frac{\eta}{\sqrt{G}}(t+c)\right)\right],
\quad \text{for } t+c \in \left(-\frac{\pi}{2}\frac{\sqrt{G}}{\eta},\ \frac{\pi}{2}\frac{\sqrt{G}}{\eta}\right),
\qquad (19.14)
```

其中 $c$ 是积分常数，$c = \sin^{-1}\!\left(2f(0)-1\right)$。于是这个理想化系统在**有限时间**内达到 eugenic perfection（优生完美态，$f = 1$）：$(\pi/\eta)\sqrt{G}$ 代†。

<span style="color:#7f8c8d">† 勘误：把 $f(0) = 1/2$ 代入 (19.14) 得 $\sin\!\left(\eta c/\sqrt{G}\right) = 0$，即 $c = 0$；那么 $f = 1$ 要求 $\sin\!\left(\eta t/\sqrt{G}\right) = 1$，即 $t = \frac{\pi}{2}\frac{\sqrt{G}}{\eta} \simeq 2.518\sqrt{G}$ 代，而不是原文写的 $(\pi/\eta)\sqrt{G} \simeq 5.036\sqrt{G}$ 代。两者差因子 2，怀疑原文把「半个正弦周期」与「四分之一周期」混淆了。以 (19.14) 为准。取 $G = 1000$ 时，两式分别给出 $79.6$ 代与 $159$ 代；原文图 19.3a 的横轴只到 $80$ 代左右就收敛，支持前一个数。</span>

**Simulations（模拟）**

Figure 19.3a 显示一个有性种群（$N = 1000$、genome 规模 $G = 1000$）的 fitness 演化：初始状态随机，normalized fitness 为 $0.5$。它同时画出了式 (19.14) 的理论曲线 $f(t)G$，吻合得出奇地好。

作为对比，Figure 19.3(b) 与 (c) 显示 variation 由 mutation 产生时的 fitness 演化，两个 mutation rate 分别是 $m = 0.25/G$ 与 $m = 6/G$。注意它们与 (a) 在横轴刻度上的差别。
<!-- ===== p286 ===== -->

<span style="color:#7f8c8d">书内 p.274（PDF p.286）｜ 19 — Why have Sex? Information Acquisition and Evolution</span>

<span style="color:#00838f;">**Box 19.2. Details of the theory of sex（性的理论细节）**</span>

$f(t+1)$ 如何依赖 $f(t)$？先假设一个孩子的两位亲代都恰好有 $f(t)G$ 个好比特，并且按我们的 homogeneity 假设，那些比特是 $G$ 个比特的独立随机子集。两位亲代都好的比特数约为 $f(t)^2 G$，只有一位亲代好的比特数约为 $2f(t)(1-f(t))G$。于是孩子的 fitness 是 $f(t)^2 G$ 加上 $2f(t)(1-f(t))G$ 次公平硬币投掷之和；后者服从二项分布，均值为 $f(t)(1-f(t))G$、方差为 $\frac{1}{2}f(t)(1-f(t))G$。因此孩子的 fitness 大致分布为

```math
F_{\text{child}} \sim \text{Normal}\left(\ \text{mean} = f(t)G,\ \ \text{variance} = \tfrac{1}{2}f(t)(1-f(t))G\ \right).
```

这个分布的重要性质——与 mutation 之下的分布相对照——是：**均值等于亲代的 fitness**；sex 产生的变异不降低平均 fitness。

若把亲代种群的方差也算进来，记作 $\sigma^2(t) = \beta(t)\,\frac{1}{2}f(t)(1-f(t))G$，则孩子的 fitness 分布为

```math
F_{\text{child}} \sim \text{Normal}\left(\ \text{mean} = f(t)G,\ \ \text{variance} = \left(1+\tfrac{\beta}{2}\right)\tfrac{1}{2}f(t)(1-f(t))G\ \right).
```

natural selection 从这个分布的上侧挑走孩子。fitness 的平均增量将是

```math
\bar F(t+1) - \bar F(t) = \left[\alpha\left(1+\tfrac{\beta}{2}\right)^{1/2}\middle/\sqrt{2}\right]\sqrt{f(t)(1-f(t))G},
```

而被选中的孩子的方差将是

```math
\sigma^2(t+1) = \gamma\left(1+\tfrac{\beta}{2}\right)\tfrac{1}{2}f(t)(1-f(t))G,
```

其中 $\alpha = \sqrt{2/\pi}$、$\gamma = (1-2/\pi)$。若存在 dynamic equilibrium（即 $\sigma^2(t+1) = \sigma^2(t)$），上述因子就化为

```math
\frac{\alpha\left(1+\tfrac{\beta}{2}\right)^{1/2}}{\sqrt{2}} = \sqrt{\frac{2}{\pi+2}} \simeq 0.62 .
```

把这个常数记作 $\eta \equiv \sqrt{2/(\pi+2)}$，我们得到结论：在 sex 加 natural selection 之下，种群的平均 fitness 以正比于 genome 规模平方根的速率增长，

```math
\frac{d\bar F}{dt} \simeq \eta\sqrt{f(t)\left(1-f(t)\right)G} \ \ \text{bits per generation}.
```

<!-- ===== p287 ===== -->

<span style="color:#7f8c8d">书内 p.275（PDF p.287）｜ 19.3: The maximal tolerable mutation rate</span>

[Figure 19.3：它演示的是什么——fitness 随时间（横轴，单位：代）的三组演化，genome 规模 $G = 1000$。散点表示每一代从出生群体里随机抽出的六个个体的 fitness。(a) 变异只由 sex 产生，实线是无限大 homogeneous 种群的理论曲线 (19.14)；(b)(c) 变异由 mutation 产生，分别在有 sex 与无 sex 两种情形，mutation rate 为 $mG = 0.25$（b）与 $mG = 6$（c）比特/genome，虚线是曲线 (19.12)。要看的对比是横轴量级：(a) 与 (b) 在几十代的量级内收敛，而 (c) 要几百代。无法复原：三张子图的具体纵轴刻度（文字层读到 (a) 约 500–1000、(b) 约 500–1000 后接 0–1600、(c) 约 500–1000 后接 0–350 的轴标签残片，无法判定哪条轴对应哪条曲线）、以及 sex / no sex 两条曲线的各自颜色。]

[Figure 19.4：它演示的是什么——**最大可耐受 mutation rate**（以每个 genome 的错误数 $mG$ 表示）与 normalized fitness $f = F/G$ 的关系。左图 $G = 1000$、$mG$ 轴到 20；右图 $G = 100\,000$、$mG$ 轴到 50。两张图各有 with sex 与 without sex 两条曲线。核心主张：**与 genome 规模无关**，孤雌生殖（无 sex）的物种每个 genome 每代只能耐受 1 个错误量级，而用 recombination 的物种能耐受大得多的 mutation rate。无法复原：曲线形状与具体数值点（原文只给出轴端点 0.65–1 的纵轴范围与 0/5/10/15/20 的横轴刻度，无采样数据）。]

<span style="color:#c0392b">**Exercise 19.1.**</span> <span style="color:#7f8c8d">[3, p.280]</span> <span style="color:#2471a3;">**[exercise]**</span> Dependence on population size. How do the results for a sexual population depend on the population size? We anticipate that there is a minimum population size above which the theory of sex is accurate. How is that minimum population size related to G?

> 中文话题：有性种群的结果对种群规模 $N$ 的依赖；并猜测存在一个「sex 理论成立所需的最小种群规模」，问这个规模与 $G$ 是什么关系。（书后 p.280 有解答，见本块 PDF p.292。）

<span style="color:#c0392b">**Exercise 19.2.**</span> <span style="color:#7f8c8d">[3]</span> <span style="color:#2471a3;">**[exercise]**</span> Dependence on crossover mechanism. In the simple model of sex, each bit is taken at random from one of the two parents, that is, we allow crossovers to occur with probability 50% between any two adjacent nucleotides. How is the model affected (a) if the crossover probability is smaller? (b) if crossovers occur exclusively at hot-spots located every d bits along the genome?

> 中文话题：crossover 机制对结论的影响——(a) 相邻位之间的 crossover 概率低于 50% 时会怎样；(b) 若 crossover 只发生在沿 genome 每隔 $d$ 比特设一个的 hot-spot（热点）上又会怎样。

<span style="color:#00838f;">**19.3 The maximal tolerable mutation rate（最大可耐受的突变率）**</span>

如果我们把两个 variation 模型合并起来会怎样？一个**有 sex** 的物种，能耐受的最大 mutation rate 是多少？fitness 的增长速率由下式给出：

```math
\frac{df}{dt} \simeq -2m\,\delta f + \frac{\eta}{\sqrt{2}}\sqrt{\frac{m + f(1-f)/2}{G}} ,
\qquad (19.15)
```

<!-- ===== p288 ===== -->

<span style="color:#7f8c8d">书内 p.276（PDF p.288）｜ 19 — Why have Sex? Information Acquisition and Evolution</span>

当 mutation rate 满足

```math
m \lt \eta\sqrt{\frac{f(1-f)}{G}}
\qquad (19.16)
```

时，上式为正。让我们把这个速率与无 sex 情形的结果比较——由式 (19.8) 得，无 sex 时最大可耐受的 mutation rate 是

```math
m \lt \frac{1}{G}\frac{1}{(2\delta f)^2} .
\qquad (19.17)
```

有 sex 时可耐受的 mutation rate，比无 sex 时大 $\sqrt{G}$ 的量级！

一个 parthenogenetic（孤雌生殖的，即无性的）物种可以试着靠加大它的 litter size（窝仔数）来绕开这个 mutation rate 的上界。但如果 mutation 平均翻转 $mG$ 个比特，那么一个 genome 里**一位都没被翻转**的概率约为 $e^{-mG}$，所以一位母亲需要生下约 $e^{mG}$ 个后代，才有像样的机会得到一个与她自己同样 fit 的孩子。于是无性物种若想存续，它的窝仔数必须是 $mG$ 的指数（当 $mG$ 大于 1 时）。

所以，对无性物种而言，最大可耐受的 mutation rate 被钉在接近 $1/G$ 处；而对有 recombination 的物种而言，这个数是 $1/\sqrt{G}$ 量级的、更大的数值。

把这些结果反过来用，我们就能在给定固定 mutation rate $m$ 的条件下预测 genome 规模的上限。对孤雌生殖物种，最大 genome 规模是 $1/m$ 的量级；对有性物种，是 $1/m^2$。取每代每 nucleotide 的 mutation rate 为 $m = 10^{-8}$（Eyre-Walker and Keightley, 1999），并允许最大 brood size（育雏数）为 $20\,000$（也就是 $mG \simeq 10$），我们预测：所有编码 nucleotide 数多于 $G = 10^{9}$† 的物种，都至少偶尔使用 recombination。若 brood size 是 12，这个数目降到 $G = 2.5\times10^{8}$†。

<span style="color:#1e8449;">**[译注]** 这两页（$1/G$ 与 $1/\sqrt{G}$ 之争）是本章唯一一个能拿真实数字对撞的结论，也是全章最值得亲手算一遍的地方——因为**它给出的是一条能判生死的数量级门槛，而不是一句「性有好处」**。代入真实参数：人类 genome 的编码 nucleotide 数约 $G = 3\times10^{9}$（原文别处写 $6\times10^{9}$ 比特，因每个 nucleotide 承载 2 比特的四种碱基状态），每代每 nucleotide 的实测 mutation rate $m = 10^{-8}$。若无 sex，由 (19.17) 取 $\delta f = 0.25$ 得门槛 $m \lt \frac{1}{4G\delta f^2} = \frac{1}{4 \cdot 3\times10^{9} \cdot 0.0625} \approx 1.3\times10^{-9}$——而实测 $m = 10^{-8}$ 已经**超出这个门槛约 7.5 倍**，也就是说孤雌生殖的哺乳动物根本不该存在于 $G = 3\times10^{9}$ 这个量级。有 sex 时，由 (19.16) 取 $f = 0.75$ 得 $m \lt \eta\sqrt{\frac{0.1875}{3\times10^{9}}} = 0.624\times 2.5\times10^{-5} \approx 1.6\times10^{-5}$，实测值在门槛之下还有三个半数量级的余量。**失效对象**：抽掉 recombination，$mG$ 这个乘积（每代每 genome 的期望翻转数）就被钉死在 $1$ 附近，而人类实测 $mG = 10^{-8}\times3\times10^{9} = 30$——30 倍的差距，这不是精度问题，是「该物种能否存在」的问题。原文紧接着用同一个乘积给出可检验的预测：$mG \simeq 10$ 对应 brood size $20\,000$，$G = 10^{9}$；brood size 降到 12（$mG$ 更小）则 $G$ 上限降到 $2.5\times10^{8}$。**失败模式具体到可观测**：若把 (19.16) 与 (19.17) 的下界当成同一个式子（都写成 $m \lesssim 1/G$），就会得出「有性物种的 genome 上限也是 $1/m = 10^{8}$」，于是无法解释为什么 $G$ 到 $10^{9}$ 以上乃至 $10^{10}$ 的物种仍然存在，也看不出「$e^{mG}$ 个后代」这条指数代价为什么足以让无性谱系灭绝。落点：本书 §19.3 式 (19.15)–(19.17) 与图 19.4；Eyre-Walker & Keightley (1999) 给出 $m = 10^{-8}$；跨学科挂到 6.042J 的指数增长与对数计数（$e^{mG}$ 是「$mG$ 次独立未命中」的概率），以及 CS144 里「错误率与冗余度」的同一套 trade-off。</span>

<span style="color:#00838f;">**19.4 Fitness increase and information acquisition（fitness 增长与信息获取）**</span>

对这个简单模型，我们可以把 fitness 的增长与 information 的获取联系起来。

如果各位是随机设定的，fitness 大致是 $F = G/2$。如果演化导致一个所有个体都有最大 fitness $F = G$ 的种群，那么该物种就获取了 $G$ 比特 information——也就是对每一位 $x_g$，物种都搞清了两个状态里哪一个更好。

我们把「中间 fitness 之下已获取的 information」定义为：要从 gene pool 中把完美状态挑出来，所需要进行的选择的「量」（以比特计）。设种群中有比例 $f_g$ 的个体有 $x_g = 1$。由于 $\log_2(1/f)$ 是在一个黑白球比例为 $f : 1-f$ 的 urn（瓮）里找到一个黑球所需的 information，我们就把已获取的 information 定义为

```math
I = \sum_g \log_2\!\left(\frac{f_g}{1/2}\right) \ \ \text{bits}.
\qquad (19.18)
```

若所有比例 $f_g$ 都等于 $F/G$，则

```math
I = G \log_2\!\left(\frac{2F}{G}\right),
\qquad (19.19)
```

它可以很好地近似为

```math
\tilde I \equiv 2\left(F - \frac{G}{2}\right).
\qquad (19.20)
```

于是 information 的获取速率大致是种群中 fitness 增长速率的两倍†。

<span style="color:#7f8c8d">† 勘误：把 (19.19) 在 $F = G/2$ 附近作一阶展开，令 $u \equiv \frac{2F}{G} - 1$（$u$ 小），则 $I = G\log_2(1+u) \simeq \frac{G\,u}{\ln 2} = \frac{2}{\ln 2}\left(F - \frac{G}{2}\right) \approx 2.885\left(F - \frac{G}{2}\right)$，系数是 $2.885 = 2/\ln 2$，而不是 $2$。原文 (19.20) 给出的 $2$ 比严格一阶展开小约 31%。这个差别在本章不影响任何定性结论（下一句的「两倍」应当按 $2/\ln 2 \approx 2.9$ 理解才与 (19.19) 自洽），但若有人拿 (19.20) 当定量公式去做数值核对，会稳定偏低三成。</span>

<!-- ===== p289 ===== -->

<span style="color:#7f8c8d">书内 p.277（PDF p.289）｜ 19.5: Discussion</span>

<span style="color:#00838f;">**19.5 Discussion（讨论）**</span>

这些结果量化了一个众所周知的论证：为什么物种要采用带 recombination 的有性繁殖。这个论证是说，recombination 让有用的 mutation 更快地在物种中扩散，也让有害的 mutation 更快地从种群中被清除（Maynard Smith, 1978; Felsenstein, 1985; Maynard Smith, 1988; Maynard Smith and Száthmary, 1995）。一个靠 recombination 繁殖的种群，从 natural selection 获取 information 的速率比 parthenogenetic 种群快 $\sqrt{G}$ 的量级，它能耐受的 mutation rate 也大 $\sqrt{G}$ 的量级。对编码 nucleotide 数为 $G \simeq 10^{8}$ 的 genome，这个 $\sqrt{G}$ 因子是相当可观的。

sex 带来的这个巨大优势，Kondrashov (1988) 早已指出过。但这个 meme（模因）——Kondrashov 称之为「deterministic mutation hypothesis（确定性突变假说）」——似乎并没有在演化研究共同体中扩散开来，因为至今仍有大量论文把 sex 的普遍存在看成一个需要靠精巧机制来解释的谜。

> <span style="color:#00838f;">**「雄性的代价」—— sex 或 parthenogenesis 基因的稳定性**</span>

为什么人们宣称 sex 是个谜？被弄糊涂的主要动机来自一个叫「cost of males（雄性的代价）」的想法。论证是这样的：与无性繁殖相比，有性繁殖是不利的，因为 sex 每产两个后代，平均就有一个是没用的雄性、不会生育，只有一个是有生产力的雌性。而在同样的时间里，一位孤雌生殖的母亲可以生下两个雌性克隆。换个说法：从个体角度看，parthenogenesis 的巨大优势在于，一个人能把自己 genome 的 100% 传给自己的孩子，而不是只有 50%。所以，如果一个物种存在两个版本，一个靠 sex 繁殖、一个不靠 sex，那么我们该预期那些单身母亲们会盖过它们的有性表亲。

到目前为止展示的简单模型既没有包含性别，也没有包含「从有性繁殖切换到无性繁殖」的能力，但我们可以轻松地修改模型。

我们这样改：让 genome 的 $G$ 个比特中的一位决定该个体倾向于孤雌生殖（$x = 1$）还是有性生殖（$x = 0$）。结果取决于一位孤雌生殖母亲所生孩子数 $K_p$ 与一对有性夫妻所生孩子数 $K_s$。$(K_p = 2, K_s = 4)$ 与 $(K_p = 4, K_s = 4)$ 都是合理的模型。前者 $(K_p = 2, K_s = 4)$ 似乎最适合单细胞生物的情形，那里双亲的 cytoplasm（细胞质）都进入了孩子。后者 $(K_p = 4, K_s = 4)$ 适用于「孩子只由双亲之一抚育」的情形，此时单身母亲的后代数与一对有性夫妻一样多。我集中看后一个模型，因为它给了 parthenogen（孤雌生殖者）最大的优势，而据说它们本该把有性社群繁殖得落花流水。由于 parthenogen 每代有四个孩子，它们最大可耐受的 mutation rate 是此前为 $K_p = 2$ 推出的表达式 (19.17) 的两倍。若 fitness 很大，最大可耐受速率是 $mG \simeq 2$。

初始的 genome 随机设定、$F = G/2$，一半种群带有 parthenogenesis 基因。Figure 19.5 给出结果。在演化的「learning」阶段——fitness 快速上升的那一段——一小块一小块的 parthenogen 会短暂出现，但在一两代之内就消失了，因为它们的有性表亲在 fitness 上超越了它们、把它们甩在后面。

<!-- ===== p290 ===== -->

<span style="color:#7f8c8d">书内 p.278（PDF p.290）｜ 19 — Why have Sex? Information Acquisition and Evolution</span>

然而一旦种群到达其 fitness 上限，如果 mutation rate 足够低（$mG = 1$），parthenogen 就能接管。(a) 与 (b) 两栏分别是 $mG = 4$ 与 $mG = 1$ 的结果。

[Figure 19.5：它演示的是什么——「当 genome 里存在一个 parthenogenesis 基因、两个亚种群不杂交、且单身母亲的孩子数与有性夫妻一样多时」的演化结局。$G = 1000$、$N = 1000$。(a) $mG = 4$；(b) $mG = 1$。每栏上半是两条曲线（sexual fitness 与 parthen fitness，纵轴 500–1000、横轴 $0$–250 代），下半是 parthenogenetic 个体占种群的百分比（纵轴 0–100%）。核心主张：$mG$ 高时 parthenogen 永远接管不了，$mG$ 低时 fitness 到顶后 parthenogen 会接管。无法复原：曲线轨迹与百分比的具体形状。]

然而在更高的 mutation rate 之下（$mG = 4$），parthenogen 永远接管不了。有性种群的 fitness 宽度是 $\sqrt{G}$ 的量级，所以一个 fitness 略高于平均的突变型 parthenogenetic 群落，会存活约 $\sqrt{G}/(mG) = 1/(m\sqrt{G})$ 代，之后它的 fitness 就落到有性表亲之下。只要种群规模足够大、能让一些有性个体活过这段时间，sex 就不会灭绝。

在一个足够不稳定的环境里——fitness 函数不断变化——parthenogen 将永远落后于有性社群。这些结果与 Haldane and Hamilton (2002) 的论证一致：sex 在与寄生虫的军备竞赛中有帮助。寄生虫定义了一个随时间变化的有效 fitness 函数，而有性种群总能更快地爬上当前的 fitness 函数。

<span style="color:#00838f;">**Additive fitness function（可加性适应度函数）**</span>

当然，我们的结果取决于我们假设的 fitness 函数与我们的选择模型。「把 fitness 一阶地建模为若干独立项之和」是否合理？Maynard Smith (1968) 论证它是合理的：比如，你拥有的好 gene 越多，你在啄序（pecking order）中的位置就越靠前。directional selection 模型（定向选择模型）在理论群体遗传学研究中被大量使用（Bulmer, 1985）。我们也许该预期真实的 fitness 函数涉及交互项，若如此，crossover 可能反而降低平均 fitness。然而，既然 recombination 给「fitness 函数可加」的物种带来最大优势，我们或许可以预测：演化会偏好那些使用某种 genome 表示、其对应的 fitness 函数只有弱交互的物种。而且即便存在交互，看上去仍然合理的是：fitness 依旧是若干此类交互项之和，只是项数变成 genome 规模 $G$ 的某个分数。
<!-- ===== p291 ===== -->

<span style="color:#7f8c8d">书内 p.279（PDF p.291）｜ 19.6: Further exercises</span>

<span style="color:#c0392b">**Exercise 19.3.**</span> <span style="color:#7f8c8d">[3C]</span> <span style="color:#2471a3;">**[exercise]**</span> Investigate how fast sexual and asexual species evolve if they have a fitness function with interactions. For example, let the fitness be a sum of exclusive-ors of pairs of bits; compare the evolving fitnesses with those of the sexual and asexual species with a simple additive fitness function.

> 中文话题：当 fitness 函数带交互项时，有性与无性物种各自演化得多快。具体做法是把 fitness 取为「成对比特的 exclusive-or（异或）之和」，再与简单可加 fitness 函数下两种物种的演化曲线做对照。（$C$ 标记表示这是 computer-exercise，需要写程序跑模拟。）

此外，如果 fitness 函数是 genotype 的强非线性函数，它可以通过 Baldwin effect（鲍德温效应）变得更光滑、局部更线性。Baldwin effect（Baldwin, 1896; Hinton and Nowlan, 1987）作为「学习引导演化」的机制被广泛研究，它也可能在 transcription 与 translation 这一层级上起作用。设想一条 peptide（肽）序列为某个新用途而演化。假设该肽的有效性是序列的强非线性函数，也许它有一个「好序列的小岛」，四周被「同样糟糕的序列的海洋」包围。在一个 transcription 与 translation 机制完美无缺的生物体里，fitness 就会是 DNA 序列的同样非线性的函数，演化只能在这片海洋里游荡，仅靠 random walk（随机游走）朝那座小岛取得进展。相反，一个拥有同样 DNA 序列、但 DNA 到 RNA 的 transcription 或 RNA 到 protein 的 translation 是「有毛病」的生物体，会偶尔因 mistranslation 或 mistranscription 而意外产出一个能工作的酶；而且如果它的 DNA 序列离一个好序列更近，它就这么干的概率更大。一个细胞可能从同一条 mRNA 序列产出 1000 个 protein，其中 999 个没有酶活性，而有一个有。那一个能工作的 catalyst（催化剂）就足以让这个细胞相对于「DNA 序列离好序列之岛更远」的竞争者拥有更高的 fitness。因为这个理由，我猜想：至少在演化的早期、也许至今仍然如此，genetic code（遗传密码）并不是被完美地实现的，而是被带噪地实现的——某些 codon（密码子）编码的是一个氨基酸的概率分布。这个带噪的密码甚至可以在同一个生物体内从细胞到细胞地被打开和关闭，办法是拥有多个 aminoacyl-tRNA synthetase（氨酰-tRNA 合成酶），其中一些比另一些更可靠。

尽管我们的模型假设 genome 的各位互不交互、忽略了 information 是被冗余表示的、假设 phenotypic fitness 与 genotype 之间有直接的对应关系、并假设 recombination 中的 crossover 概率很高，我相信若采用更复杂的 fitness 与 crossover 模型，这些定性结果仍然成立：sex 的相对好处仍将按 $\sqrt{G}$ 标度。只有在规模很小、近交（in-bred）的种群中，sex 的好处才会被削弱。

总而言之：为什么要有 sex？**因为 sex 对你的比特有好处！**

<span style="color:#00838f;">**Further reading（延伸阅读）**</span>

最初那个高信息量的自我复制系统究竟是怎么冒出来的？在生命起源这个总领域、以及关于演化的其他棘手问题上，我强烈推荐 Maynard Smith and Száthmary (1995)、Maynard Smith and Száthmary (1999)、Kondrashov (1988)、Maynard Smith (1988)、Ridley (2000)、Dyson (1985)、Cairns-Smith (1985) 以及 Hopfield (1978)。

<span style="color:#00838f;">**19.6 Further exercises（补充习题）**</span>

<span style="color:#c0392b">**Exercise 19.4.**</span> <span style="color:#7f8c8d">[3]</span> <span style="color:#2471a3;">**[exercise]**</span> How good must the error-correcting machinery in DNA replication be, given that mammals have not all died out long ago? Estimate the probability of nucleotide substitution, per cell division. [See Appendix C.4.]

> 中文话题：既然哺乳动物没有早早全部灭绝，DNA 复制中的 error-correcting machinery（纠错机器）必须好到什么程度？要求估计「每次 cell division（细胞分裂）发生 nucleotide 替换的概率」的上界。（提示见附录 C.4。）

<span style="color:#c0392b">**Exercise 19.5.**</span> <span style="color:#7f8c8d">[4]</span> <span style="color:#2471a3;">**[exercise]**</span> Given that DNA replication is achieved by bumbling Brownian motion and ordinary thermodynamics in a biochemical porridge at a temperature of 35 C, it’s astonishing that the error-rate of DNA replication is about $10^{-9}$ per replicated nucleotide. How can this reliability be achieved, given that the energetic difference between a correct base-pairing and an incorrect one is only one or two hydrogen bonds and the thermal energy $kT$ is only about a factor of four smaller than the free energy associated with a hydrogen bond? If ordinary thermodynamics is what favours correct base-pairing, surely the frequency of incorrect base-pairing should be about

```math
f = \exp(-\Delta E / kT),
\qquad (19.21)
```

where $\Delta E$ is the free energy difference, i.e., an error frequency of $f \simeq 10^{-4}$? How has DNA replication cheated thermodynamics?

> 中文话题：热力学「欺骗」问题。$35$ °C 的生物化学糊里，DNA 复制靠布朗运动与普通热力学完成，错误率却低到每位约 $10^{-9}$；而正确与错误碱基配对的自由能差只有一两个氢键、$kT$ 只比一个氢键的自由能小约四倍，若按热力学就应该是 $f = e^{-\Delta E/kT} \simeq 10^{-4}$。问真实可靠性从何而来、DNA 复制是如何「绕过」热力学的。

<span style="color:#2471a3;">**[exercise-continued]**</span> The situation is equally perplexing in the case of protein synthesis, which translates an mRNA sequence into a polypeptide in accordance with the genetic code. Two specific chemical reactions are protected against errors: the binding of tRNA molecules to amino acids, and the production of the polypeptide in the ribosome, which, like DNA replication, involves base-pairing. Again, the fidelity is high (an error rate of about $10^{-4}$), and this fidelity can’t be caused by the energy of the ‘correct’ final state being especially low – the correct polypeptide sequence is not expected to be significantly lower in energy than any other sequence. How do cells perform error correction? (See Hopfield (1974), Hopfield (1980).)

> 中文话题：protein synthesis（蛋白质合成）的同一困惑——tRNA 与氨基酸的结合、以及 ribosome（核糖体）里多肽的生成这两步被保护免于出错；错误率约 $10^{-4}$ 却无法用「正确终态能量特别低」解释，因为正确多肽序列并不比别的序列显著低能。问细胞如何做纠错。

<span style="color:#c0392b">**Exercise 19.6.**</span> <span style="color:#7f8c8d">[2]</span> <span style="color:#2471a3;">**[exercise]**</span> While the genome acquires information through natural selection at a rate of a few bits per generation, your brain acquires information at a greater rate. Estimate at what rate new information can be stored in long term memory by your brain. Think of learning the words of a new language, for example.

> 中文话题：给你的 brain 估一个「长期记忆写入 information 的速率」（比特/秒量级），办法是拿「学一门新语言的单词」当具体场景来数。（可与本章 genome 的每代几比特对照。）

<span style="color:#00838f;">**19.7 Solutions（解答）**</span>

**Solution to exercise 19.1 (p.275).** 当 $N$ 足够小时，虽然种群的平均 fitness 在上升，一些不走运的比特会被冻结在坏状态。（这些坏 gene 有时被称为 hitchhiker，搭便车者。）homogeneity 假设这时失效。最终，所有个体都拥有相同的 genotype，它们主要是 1 比特、但也含有一些 0 比特。种群越小，被冻结的 0 比特数目预期越多。若 sex 理论要成立，种群规模 $N$ 最小能到多少？

我们从实验上发现：只有在种群规模 $N$ 小于约 $\sqrt{G}$ 时，基于 homogeneity 假设的理论才会拟合得很差。如果 $N$ 显著小于 $\sqrt{G}$，information 根本不可能以 $\sqrt{G}$ 那么大的速率被获取，因为「盲眼钟表匠的决策」所含的 information content 不可能大于每代 $2N$ 比特——这正是「指定 $2N$ 个孩子里哪些能繁殖」所需的比特数。Baum et al. (1995) 分析了一个类似模型，表明要让 hitchhiker 不太可能产生，种群规模 $N$ 应约为 $\sqrt{G}(\log G)^2$。

<!-- ===== p292 ===== -->

<span style="color:#7f8c8d">书内 p.280（PDF p.292）｜ 19 — Why have Sex? Information Acquisition and Evolution</span>

<span style="color:#7f8c8d">（本页的原文只有一段续尾：从“We find experimentally that the theory…”到“…to make hitchhikers unlikely to arise.”，共 7 行。为不把句子切断，这 7 行已在上一页 p291 末尾一并译出，**原文页归属是 PDF p.292**。此后本页余下的全部内容是解答的结束，本块另附一条译注。）</span>

<span style="color:#1e8449;">**[译注]** §19.7 只解了 19.1，而这条解答本身是本章最容易被略过、却最该停一下的地方：它把「模型成立」这件事**折算成了一条关于种群规模的信息论上界**。逻辑是硬的：每一代 natural selection 的全部决策，无非是「$2N$ 个孩子里哪 $N$ 个留下」，这个名单的信息量不超过 $\log_2\binom{2N}{N} \simeq 2N - \frac{1}{2}\log_2(\pi N)$ 比特，而它又不超过 $2N$ 比特；于是「每代获取 $\sqrt{G}$ 比特」这条本章主结论，要求 $2N \gtrsim \sqrt{G}$，即 $N \gtrsim \frac{1}{2}\sqrt{G}$——与原文「实验上 $N \gtrsim \sqrt{G}$ 才拟合得好」只差常数因子。**失效对象非常具体**：抽掉这条界，就会误以为 sex 的优势 $\sqrt{G}$ 是「无条件的、只需 $G$ 大」；实际上存在一个反向约束——$G$ 越大的物种，维持 sex 优势所需的**最小有效种群规模**越大（$G = 10^{9}$ 时要 $N \gtrsim 3\times10^{4}$ 量级，而 Baum 等人给的更严的 $\sqrt{G}(\log G)^2$ 要求 $N \gtrsim 2\times10^{6}$）。这正好解释了 §19.6 那句「只有在小规模、近交的种群中 sex 的好处才被削弱」——不是因为 sex 本身变差，而是因为 teacher（natural selection）每代能说的比特数被 $2N$ 卡死了。**失败模式可观测**：若有人拿 $\sqrt{G}$ 去套濒危物种（$N = 100$、$G = 10^{9}$），会预言「每代获取 $3\times10^{4}$ 比特」，而实际上限是 $2N = 200$ 比特，预言超真实值 150 倍，且 hitchhiker 冻结现象会占据主导（homogeneity 假设崩掉，正弦解 (19.14) 完全不再描述系统）。落点：本书 §19.7 Solution to exercise 19.1、§19.6 Exercise 19.1（书内 p.275）、Baum et al. (1995)；跨学科挂到 6.042J 的 $\binom{2N}{N}$ 计数与 Stirling 近似、以及 CS144 里「信道每符号容量受字母表大小限制」的同构结构。</span>

<!-- ===== p293 ===== -->

<span style="color:#7f8c8d">书内 p.281（PDF p.293）｜ Part IV Probabilities and Inference</span>

## Part IV — Probabilities and Inference（第四部分：概率与推断）

<span style="color:#7f8c8d">（本页是第四部分的分隔页，整页只有标题两行，无正文。以下为空白页内容的如实记录，未添加任何原文没有的文字。）</span>

> **Part IV**
> **Probabilities and Inference**

<!-- ===== p294 ===== -->

<span style="color:#7f8c8d">书内 p.282（PDF p.294）｜ About Part IV</span>

<span style="color:#00838f;">**About Part IV（关于第四部分）**</span>

能被 Bayesian inference（贝叶斯推断）方法处理——或许说「本该被处理」——的 inference problem（推断问题）数量极其庞大。例如本书讨论了：error-correcting code（纠错码）的 decoding problem（译码问题），从数据中推断 cluster 的任务，穿过带噪数据做 interpolation（插值）的任务，以及在给定带标签样本的条件下做 pattern classification（模式分类）的任务。解决这些问题的绝大多数技术可以分类如下。

> **Exact methods（精确方法）** 直接计算所需的数量。只有少数有意思的问题有直接解法，但 exact method 作为「解决更大问题中某些子任务的工具」是重要的。inference problem 的精确解法是第 21、24、25、26 章的主题。
>
> **Approximate methods（近似方法）** 可以再分为：
>
> 1. **deterministic approximations（确定性近似）**，包括 maximum likelihood（最大似然，第 22 章）、Laplace’s method（拉普拉斯方法，第 27、28 章）与 variational methods（变分方法，第 33 章）；以及
> 2. **Monte Carlo methods**（蒙特卡洛方法）——在这类技术里随机数扮演不可分割的角色——将在第 29、30、32 章讨论。

本书的这一部分**并不构成一个一维的故事**。更确切地说，这些想法织成了一张相互关联的线索之网，它们会在后续各章中重新组合。

第 3 章是本部分的荣誉成员，它讨论了一系列 inference problem 的简单例子及其 Bayesian 解法。

为了给本部分讨论的 inference 方法工具箱提供进一步的动机，第 20 章讨论 clustering（聚类）问题；后续各章讨论把 clustering 解释为 mixture modelling（混合模型建模）的概率解读。第 21 章讨论「用完全枚举所有 hypothesis 来处理概率分布」这个选项。第 22 章引入 maximization method（最大化方法）的想法，作为规避完全枚举所带来的巨大代价的一条路，并指出 maximum likelihood 不够好的理由。第 23 章回顾 Bayesian inference 中最常出现的那些概率分布。第 24、25、26 章讨论另一条规避完全枚举代价的路：marginalization（边缘化）。第 25 章以 error-correcting code 的 decoding 为例，讨论适用于 graphical model（图模型）的 message-passing（消息传递）方法。第 26 章把这些想法与第 16、17 章的 message-passing 概念结合起来。这几章是理解高级 error-correcting code 的先修内容。

第 27 章讨论 deterministic approximation，包括 Laplace’s method。本章是理解「学习算法中的 complexity control（复杂度控制）」这一主题的先修内容，那个想法在第 28 章被一般性地讨论。

<!-- ===== p295 ===== -->

<span style="color:#7f8c8d">书内 p.283（PDF p.295）｜ About Part IV</span>

第 29 章讨论 Monte Carlo methods。第 30 章给出 state-of-the-art 的 Monte Carlo 技术的细节。

第 31 章引入 Ising model（伊辛模型），作为检验概率方法的 test-bed（试验台）。一个精确的 message-passing 方法与一个 Monte Carlo 方法都被演示。研究 Ising model 的一个动机是它与若干 neural network 模型密切相关。第 32 章描述「精确的」Monte Carlo 方法，并演示它们应用于 Ising model。

第 33 章讨论 variational methods 及其应用于 Ising model 与简单统计推断问题（含 clustering）的情形。本章将帮助读者理解 Hopfield network（第 42 章）与 EM algorithm（EM 算法）——后者是 latent-variable modelling（潜变量建模）中的一个重要方法。第 34 章讨论一个特别简单的 latent variable model，叫作 independent component analysis（独立成分分析）。

第 35 章讨论一堆各式各样的 inference 话题。第 36 章讨论 decision theory（决策论）的一个简单例子。第 37 章讨论 sampling theory（抽样理论）与 Bayesian methods 之间的差别。

> <span style="color:#00838f;">**A theme: what inference is about（一个主题：inference 到底在做什么）**</span>

一个流传很广的误解是：inference 的目标是找出对某批数据「最可能的解释」。这个 most probable hypothesis（最可能的假设）也许值得关心，一些 inference 方法也确实去定位它；但这个假设只是**一个概率分布的峰**，而我们真正关心的是**整个分布**。正如我们在第 4 章看到的，一个信源最可能的输出，往往**不是**该信源的一个典型输出。同样地，在给定某批数据之后最可能的那个 hypothesis，对于「全部合理可信的 hypothesis 的集合」而言也可能是非典型的。

> <span style="color:#00838f;">**About Chapter 20（关于第 20 章）**</span>

在读下一章之前，建议先读习题 2.17（书内 p.36，PDF p.48）以及 §11.2（推断 Gaussian channel 的输入）。
<!-- ===== p296 ===== -->

<span style="color:#7f8c8d">书内 p.284（PDF p.296）｜ 20 An Example Inference Task: Clustering</span>

## 20 An Example Inference Task: Clustering（一个示例性推断任务：聚类）

人的大脑擅长在数据中找到规律性（regularity）。表达规律性的一种方式，是把一组对象放进若干「彼此相似的组」。例如，生物学家发现自然界的绝大多数对象都落入两类之一：棕色且会跑掉的，以及绿色且不会跑掉的。他们管第一组叫 animals（动物），管第二组叫 plants（植物）。我们把这种「把事物归组」的操作称为 clustering（聚类）。如果生物学家进一步把植物这个 cluster 再分成若干 sub-cluster（子簇），我们会把这种操作称为「hierarchical clustering（层次聚类）」；不过我们暂时还不谈 hierarchical clustering。本章只讨论：取 $N$ 个对象，把它们分成 $K$ 个 cluster 的办法。

做 clustering 有几个动机。**第一，一个好的 clustering 有预测力。** 当一位早期生物学家遇到一个从未见过的新的绿色东西时，他头脑里关于植物与动物的内部模型会为这个绿色东西的诸多属性补上预测：它不太可能跳到他身上把他吃掉；如果他摸它，他可能会被刮伤或者被刺；如果他吃它，他可能会觉得恶心。这些预测虽然不确定，但都有用，因为它们帮助这位生物学家把资源投放得当（例如「花多少时间提防捕食者」）。于是，我们做 clustering，是因为我们相信底层的 cluster label（簇标签）是有意义的、会带来对数据的更高效描述、并会帮我们选择更好的行动。这一类 clustering 有时被称为「mixture density modelling（混合密度建模）」，而衡量「预测模型干得怎么样」的目标函数就是数据的 information content，即 $\log 1/P(\{x\})$。

**第二，cluster 可以是有用的交流辅助，因为它允许 lossy compression（有损压缩）。** 这位生物学家可以这样给朋友指路：「走到右边第三棵树，然后右转」——而不是「先走过那棵结红果的大绿东西，再走过那棵带刺的大绿东西，然后……」。那个简短的类别名「树」之所以有用，是因为它足以**识别**一个对象。类似地，在 lossy image compression（有损图像压缩）中，目标是用尽可能少的比特传达一幅图像的合理复制品；做到这一点的一种办法是把图像切成 $N$ 个小 patch（小块），并在一个由 $K$ 个 image-template（图像模板）组成的 alphabet 里为每个 patch 找一个最接近的匹配；然后我们通过发送匹配模板的标签列表 $k_1, k_2, \ldots, k_N$ 来传出一幅「近似贴合的」图像。创建一个好的 image-template 库，这个任务等价于找出一组 cluster centre（簇中心）。这一类 clustering 有时被称为「vector quantization（矢量量化）」。

我们可以用一条 assignment rule（指派规则）$x \to k(x)$ 把 datapoint（数据点）$x$ 指派到 $K$ 个 codename（代号）之一，再用一条 reconstruction rule（重建规则）$k \to m(k)$ 把代号还原，从而把一个 vector quantizer（矢量量化器）形式化；目标是选择函数 $k(x)$ 与 $m(k)$，使得

<!-- ===== p297 ===== -->

<span style="color:#7f8c8d">书内 p.285（PDF p.297）｜ 20.1: K-means clustering</span>

期望 distortion（失真）最小，而 distortion 可以定义为

```math
D = \sum_x P(x)\,\frac{1}{2}\left[m(k(x)) - x\right]^2 .
\qquad (20.1)
```

[理想的目标函数本该是「最小化人对图像所感知的那份 distortion」。可是人感知到的 distortion 很难量化，所以 vector quantization 与 lossy compression 并不像 data modelling 与 lossless compression 那样是定义得干净利落的问题。] 在 vector quantization 里，我们并不一定相信那些模板 $\{m(k)\}$ 有什么自然含义；它们只是干活的工具。顺带一提，注意 vector quantization 的 assignment rule（也就是 encoder，编码器）与「对 error-correcting code 做 decoding（译码）」之间的相似性。

**第三，建立 cluster 模型的理由之一是：cluster 模型的失败可能提示某些值得特别关注的有趣对象。** 如果我们训练了一个 vector quantizer 去压缩海面的卫星图片、而且它干得不错，那么也许那些**压不好**的图像 patch 就是含有船只的 patch！如果这位生物学家遇到一个绿色东西、并且看到它跑掉（或滑走），这个与其 cluster 模型（模型说绿色东西不会跑掉）之间的失配就在提示他「特别留意」。一个人不可能把全部时间都花在对各种东西着迷上；cluster model 可以帮我们从世界里众多对象中筛出那些真正值得注意的。

[Figure 20.1：$N = 40$ 个数据点。图中是二维平面上的 40 个点，作为后续 K-means 演示（图 20.3、20.4）的输入数据。无法复原：40 个点的具体坐标。]

**第四，喜欢 clustering 算法的理由之一是：它们可以作为神经系统学习过程的模型。** 我们现在要讨论的 clustering 算法——K-means 算法——就是一个 competitive learning（竞争学习）算法的例子。这个算法的工作方式是：让 $K$ 个 cluster 相互竞争，争夺对数据点的所有权。

> <span style="color:#7f8c8d">**关于这个名字……** 据我所知，K-means clustering 里的「K」不过是指「所选定的 cluster 个数」。如果 Newton 当年也采用同样的命名政策，也许我们在学校里学的就会是「关于变量 x 的微积分」了。这名字很傻，但我们只能将就着用。</span>

<span style="color:#00838f;">**20.1 K-means clustering（K-means 聚类）**</span>

K-means 算法是一个把 $I$ 维空间中的 $N$ 个数据点分成 $K$ 个 cluster 的算法。每个 cluster 用一个向量 $m^{(k)}$ 参数化，这个向量称为它的 mean（均值）。

数据点记作 $\{\mathbf{x}^{(n)}\}$，其中上标 $n$ 从 1 跑到数据点个数 $N$。每个向量 $\mathbf{x}$ 有 $I$ 个分量 $x_i$。我们将假设 $\mathbf{x}$ 所在的空间是实空间，并且我们有一个定义点与点之间距离的 metric（度量），例如

```math
d(\mathbf{x}, \mathbf{y}) = \frac{1}{2}\sum_i \left(x_i - y_i\right)^2 .
\qquad (20.2)
```

为了启动 K-means 算法（Algorithm 20.2），$K$ 个 mean $\{m^{(k)}\}$ 要以某种方式初始化，例如取随机值。此后 K-means 是一个迭代的两步算法。在 assignment step（指派步）中，每个数据点 $n$ 被指派给最近的 mean。在 update step（更新步）中，各个 mean 被调整，去匹配「它们所负责的那些数据点」的样本均值。

Figure 20.3 在一个玩具二维数据集上演示了 K-means 算法，那里用了 2 个 mean。点到两个 cluster 的归属用两种点型表示，两个 mean 用圆圈表示。算法在三次迭代之后收敛；此时归属不再变化，因此更新时 mean 也不再移动。**K-means 算法总是收敛到一个不动点。**

<!-- ===== p298 ===== -->

<span style="color:#7f8c8d">书内 p.286（PDF p.298）｜ 20 — An Example Inference Task: Clustering</span>

<span style="color:#00838f;">**Algorithm 20.2. The K-means clustering algorithm（K-means 聚类算法）**</span>

> **Initialization（初始化）.** 把 $K$ 个 mean $\{m^{(k)}\}$ 设为随机值。
>
> **Assignment step（指派步）.** 每个数据点 $n$ 被指派给最近的 mean。我们把「点 $\mathbf{x}^{(n)}$ 所属 cluster $k(n)$」的猜测记为 $\hat k^{(n)}$。
>
> ```math
> \hat k^{(n)} = \arg\min_k \left\{ d\left(m^{(k)}, \mathbf{x}^{(n)}\right) \right\}.
> \qquad (20.3)
> ```
>
> 这种「把点指派到 cluster」还有另一种等价的表示，就是 responsibilities（责任度），即指示变量 $r^{(n)}_k$。在 assignment step 中，若 mean $k$ 是离数据点 $\mathbf{x}^{(n)}$ 最近的 mean，我们就令 $r^{(n)}_k$ 为一；否则 $r^{(n)}_k$ 为零。
>
> ```math
> r^{(n)}_k = \begin{cases}
> 1 & \text{if } \hat k^{(n)} = k \\
> 0 & \text{if } \hat k^{(n)} \neq k .
> \end{cases}
> \qquad (20.4)
> ```
>
> **并列怎么办？**——我们并不预期两个 mean 离某个数据点恰好同样远；但若真的发生并列，$\hat k^{(n)}$ 取获胜的 $\{k\}$ 中最小的那个。
>
> **Update step（更新步）.** 模型参数，也就是各个 mean，被调整去匹配「它们所负责的那些数据点」的样本均值。
>
> ```math
> m^{(k)} = \frac{\sum_n r^{(n)}_k \mathbf{x}^{(n)}}{R^{(k)}}
> \qquad (20.5)
> ```
>
> 其中 $R^{(k)}$ 是 mean $k$ 的总 responsibility，
>
> ```math
> R^{(k)} = \sum_n r^{(n)}_k .
> \qquad (20.6)
> ```
>
> **没有责任度的 mean 怎么办？**——若 $R^{(k)} = 0$，我们就把 mean $m^{(k)}$ 留在原处不动。
>
> **重复 assignment step 与 update step，直到归属不再变化。**

<!-- ===== p299 ===== -->

<span style="color:#7f8c8d">书内 p.287（PDF p.299）｜ 20.1: K-means clustering</span>

[Figure 20.3：它演示的是什么——K-means 算法应用在一个 40 点的数据集上，$K = 2$。图上串有七帧：Data → Assignment → Update → Assignment → Update → Assignment → Update。核心主张：**两个 mean 在三次迭代之后演化到稳定位置**，最后一帧的 assignment 与 update 不再改变任何东西。无法复原：各帧中各点的坐标与两个圆圈的精确位置。]

[Figure 20.4：它演示的是什么——同一批 40 点数据上跑**两次**独立的 K-means（Run 1 与 Run 2），两次都用 $K = 4$。核心主张：**结果依赖于初始条件**——两次跑出不同的解；图中每一帧是相继的一次 assignment step。Run 1 在五次迭代后到达稳态，数据点相当均匀地分在四个 cluster 里；Run 2 在六次迭代后，一半数据点在同一个 cluster 里，其余的在另外三个 cluster 之间分摊。无法复原：两轮迭代中每帧的点归属与 mean 位置。]

<span style="color:#c0392b">**Exercise 20.1.**</span> <span style="color:#7f8c8d">[4, p.291]</span> <span style="color:#2471a3;">**[exercise]**</span> See if you can prove that K-means always converges. [Hint: find a physical analogy and an associated Lyapunov function.] [A Lyapunov function is a function of the state of the algorithm that decreases whenever the state changes and that is bounded below. If a system has a Lyapunov function then its dynamics converge.]

> 中文话题：证明 K-means 总是收敛。提示：找一个物理类比，以及与之配套的 Lyapunov function（Lyapunov 函数）——即一个「只要状态改变就下降、且有下界」的状态函数；若系统存在这样的函数，其动力学收敛。（书后 p.291 有解答，本块不含；见 PDF p.303 之后的 solutions。）

用更多 mean（4 个）的 K-means 算法在 Figure 20.4 中演示。**算法的结局依赖初始条件。** 第一种情形在五次迭代之后找到一个稳态，其中数据点相当均匀地分在四个 cluster 之间。第二种情形在六次迭代之后，一半数据点落在同一个 cluster 里，其余的在另外三个 cluster 之间分摊。

<span style="color:#00838f;">**Questions about this algorithm（关于这个算法的若干疑问）**</span>

K-means 算法有几个 ad hoc（临时凑合）的特征。为什么 update step 要把「mean」设成「被指派点的均值」？距离 $d$ 是从哪里来的？如果我们对 $\mathbf{x}$ 与 $m$ 之间的距离采用别的度量会怎样？我们怎么挑「最好的」距离？[在 vector quantization 里，距离函数是作为问题定义的一部分给定的；但我这里假设我们关心的是 data-modelling，而不是 vector quantization。] 我们怎么选 $K$？在给定 $K$ 之下找到了多个不同的 clustering 之后，我们怎么在它们之间挑一个？

<span style="color:#1e8449;">**[译注]** 「K-means 总是收敛到一个不动点」这句断言与 Exercise 20.1 的 Lyapunov 提示之间，隔着一步容易被跳过、但决定了这个算法**为什么值得学**的观察：assignment step 与 update step **下降的是同一个目标函数**，(20.1) 里的 $D$ 正是那个 Lyapunov 函数。把 (20.5) 代入 $D$ 并只用 (20.4) 的指示变量表示，得

```math
D(\{r\}, \{m\}) = \frac{1}{2}\sum_{n}\sum_{k} r^{(n)}_k \left\| m^{(k)} - x^{(n)} \right\|^2 .
```

assignment step 对每个 $n$ **独立**地把 $r^{(n)}_k$ 指向 $d(m^{(k)}, x^{(n)})$ 最小者，故 $D$ 只减不增；update step 把 $m^{(k)}$ 移到 $\{\mathbf{x}^{(n)} : r^{(n)}_k = 1\}$ 的算术均值，而这正是对 $m^{(k)}$ 的二次型取一阶条件 $\partial D/\partial m^{(k)} = \sum_n r^{(n)}_k (m^{(k)} - x^{(n)}) = 0$ 的解，故 $D$ 同样只减不增（这也顺带回答了原文「为什么均值就是均值」——不是灵机一动，是 (20.1) 选成平方误差的**必然结果**）。**失效对象**：抽掉「两步共用同一个 $D$」这一点，K-means 看上去就只是一个 ad hoc 的交替启发式，Exercise 20.1 无从下手；更实质的是，收敛证明依赖 $D$ 的**取值集合有限且单调下降**（$N$ 个点分给 $K$ 个 cluster 只有 $K^N$ 种指派、每种指派对应的 $D$ 是确定的），于是迭代次数上界是 $D$ 可能取到的不同值个数——这只给出有限步终止，**不给多项式时间**，也**不保证全局最优**（图 20.4 两次跑出不同答案正是局部极小的直接证据）。**失败模式具体到可观测**：若误把「收敛」当成「收敛到正确答案」，就会以为 K-means 是 $D$ 的全局最小化器，于是无法解释图 20.5b 那四个「本该属于宽 cluster 却被划给窄 cluster」的点——那不是实现 bug，而是 $D$ 的局部极小在「只按距离、不看每个 cluster 的权重与宽度」这一模型下的必然产物。落点：本书 §20.1 式 (20.1)–(20.6)、Algorithm 20.2、Exercise 20.1（书内 p.287）、图 20.4 与 20.5；跨学科挂到 Strang 线代的「投影到子空间即最小二乘最优」与 6.006 的「贪心/坐标下降只保证局部最优」，以及 CS144 里 vector quantization 与 lossy compression 的同一个 $D$。</span>

<!-- ===== p300 ===== -->

<span style="color:#7f8c8d">书内 p.288（PDF p.300）｜ 20 — An Example Inference Task: Clustering</span>

[Figure 20.5：它演示的是什么——K-means 在一个「两个不相似 cluster」的案例上的表现。(a) 称为「little ’n’ large」的数据：75 个点，来自两个 Gaussian 的混合，右手那个 Gaussian 权重更小（只占五分之一的数据点）、且是个更窄的 cluster。(b) 取 $K = 2$ 个 mean 时得到的一组稳定归属与均值。核心主张：**有四个属于那个宽 cluster 的点被错误地指派给了窄 cluster**，而且两个 mean 最后都被挤到了真实簇中心的左边；指派给右手 cluster 的点在图中用加号表示。无法复原：75 个点的具体坐标、两个 Gaussian 的真实参数。]

[Figure 20.6：它演示的是什么——两个**细长**的 cluster（a），以及 K-means 找到的稳定解（b）。核心主张：K-means 唯一的稳定态是「把两个簇各切一半」——因为算法只按到 mean 的距离指派，没有任何表示 cluster 尺寸或形状的手段。无法复原：点的坐标与切分线的具体位置。]

继续讨论「K-means 可能被视为失败」的那些情形。

**K-means 可能被看作失败的情形。**

当我们去寻找「算法表现很糟」的情形（糟的标准是街头路人所谓的「聚类」）时，更多疑问就冒出来了。Figure 20.5a 显示的 75 个数据点由两个 Gaussian 的混合生成。右手那个 Gaussian 权重更小（只占五分之一的数据点），而且它是一个不那么宽的 cluster。Figure 20.5b 显示用 $K = 2$ 个 mean 做 K-means clustering 的结局。大 cluster 的四个数据点被指派给了小 cluster，两个 mean 最终都被挪到了真实簇中心的左边。K-means 算法**只**考虑 mean 与数据点之间的距离；它没有任何表示每个 cluster 的权重或宽度的手段。结果是：实际上属于宽 cluster 的数据点被错误地指派给了窄 cluster。

Figure 20.6 显示 K-means 表现糟糕的另一个案例。数据显然落入两个细长的 cluster。但 K-means 算法唯一的稳定态就是 Figure 20.6b 所示的样子：两个 cluster 被**从中间各切一半**！这两个例子说明，K-means 算法里的距离 $d$ 有点问题。K-means 算法没有办法表示 cluster 的大小或形状。

对 K-means 的最后一条批评是：它是一个「hard」算法而不是「soft」算法——点被指派到恰好一个 cluster，而被指派到某个 cluster 的所有点在该 cluster 内一律平等。位于两个或多个 cluster 边界附近的点，按理说应当对「它有可能被指派到的所有 cluster」的位置确定都**部分地**起作用。但在 K-means 算法里，每个边界点被一把扔进一个 cluster，然后

<span style="color:#7f8c8d">（原文此处跨页截断：「…each borderline point is dumped in one cluster, and」，句子未完，下接 PDF p.301，不在本块范围内。）</span>

---

<span style="color:#7f8c8d">**本块结束**（PDF p.300 = 书内 p.288）。本文件覆盖 PDF p.281–300 共 20 页：第 19 章全章（§19.1–§19.7）、Part IV 分隔页、About Part IV、第 20 章开头至 §20.1 的「K-means 何时算失败」。**PDF p.301 起（书内 p.289 起）为第 20 章 §20.1 的续、§20.2 Soft K-means clustering 及以后，不在本文件内。**</span>
