# 第 11 章 Error-Correcting Codes and Real Channels 收尾 · 第 III 部分扉页 · 第 12 章 Hash Codes

> 源书：David J.C. MacKay, *Information Theory, Inference, and Learning Algorithms*（Cambridge University Press, 2003, Version 7.2）
>
> 本块 PDF p201-p220 = 书内 **p189-p208**（§11.10 Solutions → Part III 扉页 → About Chapter 12 → §12.1 The information-retrieval problem → §12.2 Hash codes → §12.3 Collision resolution → §12.4 Planning for collisions → §12.5 Other roles for hash codes → §12.6 Further exercises → §12.7 Solutions → About Chapter 13 → §13.1 Distance properties of a code → §13.2 Obsession with distance → §13.3 Perfect codes）
>
> **页码映射**：PDF p201 ↔ 书内 p189；p202 ↔ p190；p203 ↔ p191；p204 ↔ p192；p205 ↔ p193；p206 ↔ p194；p207 ↔ p195；p208 ↔ p196；p209 ↔ p197；p210 ↔ p198；p211 ↔ p199；p212 ↔ p200；p213 ↔ p201；p214 ↔ p202；p215 ↔ p203；p216 ↔ p204；p217 ↔ p205；p218 ↔ p206；p219 ↔ p207；p220 ↔ p208。即**书内页码 = PDF 页码 − 12**。
>
> <span style="color:#7f8c8d">术语约定：核心术语首现给 `English（中文）`，之后一律用 English 原词；术语体系按 MacKay 用法（hash function / hash table / collision / weight / syndrome / distance / one-way hash function），不引入 Cover & Thomas 的命名。习题用 `[exercise]` 标记、题干保留英文原文；原书用 `▷` 前缀标识「书后附解答」的习题（答案在各章末尾的 Solutions 节），译文一并保留这个前缀。公式行内 `$...$`，块级三反引号 math 围栏，编号写在公式末尾的 `\qquad (n.m)` 里；原书插图一律以 `[Figure N：它演示的是什么]` 保留，不静默丢弃。边注与图注用灰字 span。</span>

<!-- ===== p201（原书 p189） ===== -->
<span style="color:#7f8c8d">书内 p189 ｜ 11.10: Solutions</span>

## 11.10 Solutions（第 11.10 节 解答）

**Solution to exercise 11.1 (p.181)（练习 11.1 的解答）.**

对 power constraint（功率约束）引入一个 Lagrange multiplier（拉格朗日乘子）$\lambda$，对 $P(x)$ 的 normalization（归一化）约束引入另一个乘子 $\mu$。

```math
F = I(X;Y) - \lambda \int dx\, P(x) x^2 - \mu \int dx\, P(x) \qquad (11.36)
```

```math
= \int dx\, P(x) \left[ \int dy\, P(y \mid x) \ln \frac{P(y \mid x)}{P(y)} - \lambda x^2 - \mu \right]. \qquad (11.37)
```

对 $P(x^{*})$ 做 functional derivative（泛函导数）：

```math
\frac{\delta F}{\delta P(x^{*})} = \int dy\, P(y \mid x^{*}) \ln \frac{P(y \mid x^{*})}{P(y)} - \lambda x^{*2} - \mu - \int dx\, P(x) \int dy\, P(y \mid x) \frac{1}{P(y)} \frac{\delta P(y)}{\delta P(x^{*})}. \qquad (11.38)
```

最后一个因子 $\delta P(y)/\delta P(x^{*})$ 用 $P(y) = \int dx\, P(x) P(y \mid x)$ 求出，等于 $P(y \mid x^{*})$；于是末项整体「collapse in a puff of smoke」（化成一缕烟）变成 $1$，并被吸收进 $\mu$ 项。

代入 $P(y \mid x) = \exp\!\left(-(y-x)^2 / 2\sigma^2\right) / \sqrt{2\pi\sigma^2}$，并令导数为零：

```math
\int dy\, P(y \mid x) \ln \frac{P(y \mid x)}{P(y)} - \lambda x^2 - \mu' = 0 \qquad (11.39)
```

```math
\Rightarrow\ \int dy\, \frac{\exp\!\left(-(y-x)^2/2\sigma^2\right)}{\sqrt{2\pi\sigma^2}} \ln\left[ P(y)\sigma \right] = -\lambda x^2 - \mu' - \tfrac{1}{2}. \qquad (11.40)
```

这个条件必须对一切 $x$ 都被 $\ln[P(y)\sigma]$ 满足。把 $\ln[P(y)\sigma]$ 写成 Taylor expansion（泰勒展开）$a + by + cy^2 + \cdots$，则只有二次函数 $\ln[P(y)\sigma] = a + cy^2$ 能满足约束 (11.40)。（任何更高阶的项 $y^p$，$p \gt 2$，都会在右侧产生 $x^p$ 项，而右侧并不存在这些项。）因此 $P(y)$ 是 Gaussian（高斯分布）。我们只要用 Gaussian 的 input distribution（输入分布）$P(x)$，即可得到这个最优的 output distribution（输出分布）。

**Solution to exercise 11.2 (p.181)（练习 11.2 的解答）.**

给定方差为 $v$ 的 Gaussian input distribution，输出分布是 $\mathrm{Normal}(0, v + \sigma^2)$，因为 $x$ 与 noise（噪声）是独立随机变量，而独立随机变量的 variances（方差）相加。mutual information 为：

```math
I(X;Y) = \int dx\,dy\, P(x)P(y \mid x) \log P(y \mid x) - \int dy\, P(y) \log P(y) \qquad (11.41)
```

```math
= \tfrac{1}{2}\log \frac{1}{\sigma^2} - \tfrac{1}{2}\log \frac{1}{v + \sigma^2} \qquad (11.42)
```

```math
= \tfrac{1}{2}\log\left( 1 + \frac{v}{\sigma^2} \right). \qquad (11.43)
```

**Solution to exercise 11.4 (p.186)（练习 11.4 的解答）.**

该 channel 的 capacity 是 $1$ 减去它加入的 noise 的信息含量。那份信息含量，按 chunk（块）计，是「该 chunk 是否 bursty（成串出错）」这一选择的 entropy $H_2(b)$，加上以概率 $b$ 出现的翻转比特的 entropy $N$，于是每 chunk 合计 $H_2(b) + Nb$（粗略地说；当 $N$ 大时准确）。所以按 bit 计，对 $N = 100$，capacity 是

```math
C = 1 - \left( \frac{1}{N} H_2(b) + b \right) = 1 - 0.207 = 0.793. \qquad (11.44)
```

对照之下，interleaving（交织）把 error bursts 当作独立错误处理，使该 channel 被当成错误概率 $f = 0.2 \times 0.5 = 0.1$ 的 binary symmetric channel，其 capacity 约为 $0.53$。

<span style="color:#1e8449;">**[译注]** (11.44) 与 0.53 的对比，值得盯住机制而不只是记住 1.6 倍这个数。burst channel 的 capacity 之所以高于 interleaving 之后的 BSC，不是因为「burst 更友好」，而因为 interleaving **主动扔掉了一个可观测的量**：burst 内部各 bit 出错是强相关的，interleaving 把这份相关性打散、再当成独立噪声去编码，于是 decoder 面前的信道看起来更糟。抽掉「burst 结构」这个概念，系统会崩在哪？崩在 channel model 的**选择**环节：一切 code 设计的第一颗螺丝是「你在哪个 ensemble 上取平均」，一旦把 burst 误标成 BSC，后续所有 rate 预算就按 $1 - H_2(0.1) = 0.531$ 而不是 $0.793$ 来定，等于自愿放弃约 33% 的带宽。这是 MacKay 全书反复讲的 worst-case-ism 的一个财务版本：把结构化噪声摊平成无结构噪声，付出的是 rate。落点：本题解属书内 p189（本页）；「结构化噪声 → 更高 capacity」的完整处理见书 §11.4（书内 p183，`good` / `very good` code 的定义处）；离散侧的对偶工具挂在 6.042J 的 *Conditional expectation and conditional probability* 单元——conditional entropy 小 ⇒ 联合编码优于分开编码，那条链在 6.042J 只做到「条件化降低方差」，往上接到「条件化降低 rate 预算」需要本书 §11.4 的 coding 定义作桥。</span>
<!-- ===== p202（原书 p190） ===== -->
<span style="color:#7f8c8d">书内 p190 ｜ 11 — Error-Correcting Codes and Real Channels</span>

interleaving 丢掉了关于 errors 相关性的有用信息。理论上，如果用一个显式把 bursts 当作 bursts 处理的 code 和 decoder，我们能快约 $(0.79/0.53) \simeq 1.6$ 倍地通信。

**Solution to exercise 11.5 (p.188)（练习 11.5 的解答）.**

(a) 把 exercise 11.1 与 11.2 的结果合起来，我们推断：实输入 $x$、信噪比 $v/\sigma^2$ 的 Gaussian channel 的 capacity 是

```math
C = \tfrac{1}{2} \log\left( 1 + \frac{v}{\sigma^2} \right). \qquad (11.45)
```

(b) 若输入被约束为 binary，$x \in \{\pm\sqrt{v}\}$，则 capacity 由等概率使用这两个输入达到。capacity 退化成一个颇为凌乱的积分：

```math
C'' = \int_{-\infty}^{\infty} dy\, N(y;0) \log N(y;0) - \int_{-\infty}^{\infty} dy\, P(y) \log P(y), \qquad (11.46)
```

其中 $N(y;x) \equiv (1/\sqrt{2\pi}) \exp\left[-(y-x)^2/2\right]$ †，$x \equiv \sqrt{v}/\sigma$，且 $P(y) \equiv [N(y;x) + N(y;-x)]/2$。这个 capacity 小于无约束的 capacity (11.45)，但当信噪比小时，两个 capacity 的数值很接近。

<span style="color:#7f8c8d">† 原书 p190 此处印作 $\exp[(y-x)^2/2]$，**指数上漏了负号**。这不是 OCR 问题（文字层干净），而是原书排印错误：照它写，$N(y;x)$ 在 $|y| \to \infty$ 时发散、根本不归一，于是 (11.46) 里 $\int dy\, N(y;0)\log N(y;0)$ 发散，整条 $C''$ 无定义。按同页 (11.46) 自身的用法（$N$ 必须是概率密度、且 $P(y) = [N(y;x)+N(y;-x)]/2$ 要是混合密度）以及 §11.10 对 exercise 11.1 的解里写出的正确形式 $\exp\!\left(-(y-x)^2/2\sigma^2\right)/\sqrt{2\pi\sigma^2}$，此处应为 $\exp[-(y-x)^2/2]$。译文按语义纠正，原文错式在此记录。</span>

(c) 若输出被 thresholded（做门限判决），Gaussian channel 就变成 binary symmetric channel，其 transition probability 由 p156 定义的 error function $\Phi$ 给出。capacity 为

```math
C'' = 1 - H_2(f), \quad \text{其中} f = \Phi(\sqrt{v}/\sigma). \qquad (11.47)
```

[Figure 11.9：capacity 随信噪比 $\sqrt{v}/\sigma$ 的变化，图中自上而下三条曲线分别是 $C$、$C'$、$C''$；下方那张是同一组数据的 log–log 图。原文既未在本页给出 $C'$ 的解析式，(11.46) 又把它标成 $C''$，两处标签互相冲突；曲线与公式的对应关系无法从文字层复原，故此处不作臆测。]

<span style="color:#7f8c8d">边注（图 11.9 旁）：Capacities（每幅图中自上而下）$C$、$C'$、$C''$，对信噪比 $\sqrt{v}/\sigma$ 作图。下方那张是 log–log 图。</span>

**Solution to exercise 11.9 (p.188)（练习 11.9 的解答）.**

RAID 系统有若干种。最容易理解的一种由 7 块 disk drive（磁盘驱动器）组成，以 $4/7$ 的 rate 存数据，用的是一份 $(7,4)$ Hamming code：每相继的 4 个 bits 被编码，七个 codeword bits 各写入一块 disk。两块、或许三块 disk 挂掉后，其余仍可恢复数据。这里的 effective channel model（有效信道模型）是 binary erasure channel（二元擦除信道），因为假定我们能判断某块 disk 已死。

对某些三块死盘的选择，数据是不可能恢复的；你看得出为什么吗？

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**▷ Exercise 11.10.[2, p.190]**</span> Give an example of three disk drives that, if lost, lead to failure of the above RAID system, and three that can be lost without failure.

<span style="color:#7f8c8d">中文话题摘要：举出「失掉即失败」的三块盘与「失掉也不失败」的三块盘，并解释二者的结构差别。</span>

**Solution to exercise 11.10 (p.190)（练习 11.10 的解答）.**

$(7,4)$ Hamming code 的 codewords 中有 weight 为 3 的。若损失的三块 disk 恰好对应其中一个 codeword，则其余四块盘只能恢复关于四个 source bits 的 3 个 bits 的信息；第四个 bit 丢了。[cf. exercise 13.13 (p.220)，取 $q = 2$：不存在 binary MDS codes。这个亏空在 §13.11 还会讨论。]

任何其他三块盘的组合都可以安全失掉，因为 generator matrix 对应的那个 $4 \times 4$ submatrix（子矩阵）可逆。

更好的 code 是 digital fountain（数字喷泉）——见第 50 章。

<span style="color:#1e8449;">**[译注]** 「某些三块盘失掉就完蛋」不是偶然的坏运气，而是 linear code 的结构性后果，机制值得说透。设 generator matrix 为 $G$（$4 \times 7$），第 $j$ 列写第 $j$ 块盘。失掉三块盘 = 删掉三列，得到 $4 \times 4$ 方阵 $G_{S}$；能否恢复等价于 $\det G_{S} \neq 0$ 在 GF(2) 上是否成立。而「删三列后奇异」的充要条件是：存在非零 source vector $s$，使 $sG$ 在这三列上全为零、整体却非零——即存在 weight $\le 3$ 且支撑落在 $S$ 内的 codeword，这正是原文说的「三块盘对应一个 weight-3 codeword」。抽掉这条「weight 分布 ↔ 可恢复性」的桥，系统崩在哪？崩在 RAID 设计阶段的容量预算：工程师会以为「任意三块盘冗余」等于「防三故障」，实际上 $(7,4)$ Hamming 的 $d = 3$ 只保证 $t = 1$，$4/7$ 这个 rate 换来的是**平均**可靠性，不是**最坏**可靠性。落点：本题在书内 p190（本页）；反面（$q \gt 2$ 时 MDS 码大量存在，Reed–Solomon 即一例）见书 §13.11（书内 p219，本块 p232）；GF(2) 上的可逆性判定属 6.042J 的 *Modular arithmetic* 与线性方程组单元；工程侧对照读 CSAPP 第 6 章 §6.2 的 disk 组织（那里只讲 striping 与 parity，不讲 weight 分布，两者拼起来才完整）。</span>

<!-- ===== p203（原书 p191） ===== -->
<span style="color:#7f8c8d">书内 p191 ｜ Part III</span>

## Part III：Further Topics in Information Theory（第 III 部分　信息论的进一步专题）

<span style="color:#c0392b">**Part III　Further Topics in Information Theory（第 III 部分　信息论的进一步专题）**</span>

<span style="color:#7f8c8d">[本页只有分部扉页，原书无正文。PDF p203 除页眉页脚外，文字层仅有上述一行。]</span>

<!-- ===== p204（原书 p192） ===== -->
<span style="color:#7f8c8d">书内 p192 ｜ About Chapter 12</span>

## About Chapter 12（第 12 章导读）

在第 1–11 章里，我们集中处理了 information theory 与 coding theory 的两个侧面：**source coding（信源编码）**——压缩信息，以便高效使用数据传输与存储的 channel；以及 **channel coding（信道编码）**——对信息做冗余编码，以便检测并纠正通信 errors。

在这两个领域里，我们都从忽略实际考虑起步，专注于 coding 的理论极限与可能性问题；随后再讨论实用的 source-coding 与 channel-coding 方案，把重心移向 computational feasibility（计算可行性）。但比较各种 encoding 方案的首要判据，始终是 code 就其所需 channel 资源而言的 efficiency：最好的 source codes 是达到最大压缩的那些；最好的 channel codes 是在给定错误概率下以最高 rate 通信的那些。

本章我们把视角稍微挪一下，把 **information retrieval（信息检索）的易用性**当成首要目标。结果是：在 channel coding 研究里理论上有用的那些 random codes，对快速 information retrieval 也同样有用。

高效的信息检索是大脑似乎不费力就能解决的问题之一；而 content-addressable memory（内容可寻址存储）是我们考察 neural networks 时会研究的题目之一。

<span style="color:#1e8449;">**[译注]** 这一页是全书的一次换轴，值得标出来，否则读者会把第 12 章当成「编码理论的旁支」读过去。前三部分（Ch.1–11）的优化变量是 **rate**：给定错误概率，把 code 效率推向 Shannon limit。第 12 章把优化变量换成 **查询代价**：给定 $S$ 条记录，把「由 $x$ 找 $s$」的时间与空间压到最小。两个问题的数学形状相同（都是 $N$ bits $\to$ $M$ bits 的映射），但失败模式完全不同：code 的失败是「decoder 返回了错的 codeword」，hash 的失败是「返回一个非零 $s$ 而 $x(s) \neq x$」——后者可以靠一次逐 bit 比较就检出，前者不能。抽掉这个区分，系统会崩在哪？崩在「拿 parity-check 的直觉去设计 hash」这一步：你会去在意 minimum distance，而 hash 的正确性判据是 collision 概率加上**可复核性**（p197 的 decoding 段正是靠一次 $x$ 与 $x(s)$ 的逐 bit 比较把假阳性清零）。落点：本页为书内 p192；content-addressable memory 见本书第 39–40 章（Hopfield network，书内 p503 起）；机器侧对照读 CSAPP 第 6 章：cache 的 tag 比较本质上就是「hash + 一次比对」，set index 是 hash 的低位、tag 是被保留的高位，两者的取舍与 §12.3「表太小了怎么办」是同一个 tradeoff。</span>
<!-- ===== p205（原书 p193） ===== -->
<span style="color:#7f8c8d">书内 p193 ｜ 12 ｜ 12.1: The information-retrieval problem</span>

## 12　Hash Codes: Codes for Efficient Information Retrieval（第 12 章　哈希码：面向高效信息检索的编码）

### 12.1 The information-retrieval problem（信息检索问题）

information-retrieval（信息检索）问题的一个简单例子，是实现一个电话簿服务：给定一个人的姓名，返回 (a) 该人确实登记在册的确认；(b) 其电话号码与其他细节。我们可以把这个任务形式化如下，其中 $S$ 是必须存入电话簿的姓名条数。

[Figure 12.1：本问题的「演员表」（cast of characters）——三个数量级一览。原书以边注框排版，此处按语义重建为表格。]

| 量 | 符号与量级 |
|---|---|
| string length（串长） | $N \simeq 200$ |
| number of strings（已存串数） | $S \simeq 2^{23}$ |
| number of possible strings（可能串总数） | $2^{N} \simeq 2^{200}$ |

给定一张由 $S$ 个长度 $N$ bits 的 binary strings 组成的列表 $\{x^{(1)}, \dots, x^{(S)}\}$，其中 $S$ 显著小于可能串的总数 $2^{N}$。我们把 $x^{(s)}$ 里的上标 $s$ 称作该串的 record number（记录号）。这个设定的意思是：$s$ 按顾客被加入电话簿的次序遍历，$x^{(s)}$ 就是顾客 $s$ 的姓名。为简单起见，我们假定所有人姓名长度相同。姓名长度也许是 $N = 200$ bits，而我们想存一千万名顾客的细节，于是 $S \simeq 10^{7} \simeq 2^{23}$。我们忽略两位顾客姓名完全相同的可能性。

任务是构造从 $s$ 到 $x^{(s)}$ 的映射的 inverse（逆映射），即做一个系统：给定一个串 $x$，若存在 $s$ 使 $x = x^{(s)}$，就返回该 $s$；否则报告不存在这样的 $s$。（一旦拿到 record number，我们就能去另一块满是电话号码的 memory 里查 memory location $s$，取出所需号码。）解决这个任务的目标，是让所用 computational resources 最少：一方面是存 $x \to s$ 这个逆映射所占的 memory 量，另一方面是算出该逆映射所需的时间。而且，最好这个逆映射的实现方式还容许在少量机时内把新串加入电话簿。

#### 一些标准解法

对 information-retrieval 问题，最简单也最笨的两种解法是 look-up table（查找表）与 raw list（原始列表）。

**The look-up table（查找表）** 是一块大小为 $2^{N} \log_2 S$ 的 memory，其中 $\log_2 S$ 是存放一个 $1$ 到 $S$ 之间整数所需的 memory 量。在这 $2^{N}$ 个位置中，除对应某串 $x^{(s)}$ 的位置 $x$ 写入 $s$ 的值以外，其余都写零。

look-up table 又简单又快，但前提是有足够 memory 放这张表，且在该 memory 里查表项的成本与 memory 大小无关。可是按我们对任务的定义，$N$ 约为 200 bits 或更多，于是所需 memory 的量级会是 $2^{200}$；这个解法完全不可能。别忘了，太阳系里的粒子数也不过约 $2^{190}$。

**The raw list（原始列表）** 是一张按 $s$ 的值排序的、由有序对 $(s, x^{(s)})$ 组成的简单列表。由 $x$ 到 $s$ 的映射靠搜索这张串表来实现：从顶部开始，把进来的串 $x$ 与每条记录 $x^{(s)}$ 比较，直到找到匹配。这个系统极易维护，用的 memory 也少，约 $SN$ bits，但用起来很慢——平均要做五百万次两两比较。

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**▷ Exercise 12.1.[2, p.202]**</span> Show that the average time taken to find the required string in a raw list, assuming that the original names were chosen at random, is about $S + N$ binary comparisons. (Note that you don't have to compare the whole string of length $N$, since a comparison can be terminated as soon as a mismatch occurs; show that you need on average two binary comparisons per incorrect string match.) Compare this with the worst-case search time – assuming that the devil chooses the set of strings and the search key.

<span style="color:#7f8c8d">中文话题摘要：证明平均搜索代价约 $S + N$ 次二元比较，其中「不匹配串平均只花 2 次比较」是关键；再与「魔鬼选串、魔鬼选 key」的最坏情形对照。</span>

电话簿实际采用的标准做法，比 look-up table 与 raw list 都更好：用按字母排好的列表。

**Alphabetical list（字母序列表）**。把各串 $\{x^{(s)}\}$ 按字母序排好。查一条记录现在通常比 raw list 快，因为我们可以利用这份 sortedness（有序性）：比如把电话簿翻到中间那页，把那里看到的姓名与目标串比较；若目标「大于」中间那个串，我们就知道所需串（如果存在）必在字母序目录的后半；否则查前半。迭代这个「对半切」的过程，我们就能在 $\lceil \log_2 S \rceil$ 次 string comparison 内确定目标串、或确定该串不在册。随着搜索推进，每次 string comparison 所期望的二元比较次数会趋于增大，但所需二元比较的总数不会超过 $\lceil \log_2 S \rceil N$。

所需 memory 量与 raw list 相同。

向数据库加入新串时，必须把它插到表中的正确位置。找到那个位置约需 $\lceil \log_2 S \rceil$ 次二元比较。

我们能改进这套行之有效的字母序表吗？让我们从几个新视角来看这个任务。

<span style="color:#1e8449;">**[译注]**</span> **hash 的收益与代价落在同一个数上：$T$ 与 $M^2$ 之比——$T$ 不够大时，hash 表退化成一堆短链表**

把前面三种解法当成三次「资源交易」看，才看得出 hash 是第四次交易而不是优化：look-up table 花 $2^{N}\log_2 S$ 的 memory 买 $O(1)$ 查表；raw list 花 $SN$ 的 memory 买 $O(S)$ 的搜索；字母序表花同样的 memory 买 $O(\log S)$，但代价是**必须可排序**（串上的全序）且插入要移位。hash 表花 $T\log_2 S$ 的 memory，买**期望** $O(1)$——期望这个词背后是 birthday 计数：$M$ 次查询投进 $T$ 个桶，期望碰撞对数 $\approx M^2/(2T)$。抽掉条件 $T\gtrsim M^2$，碰撞就从稀有事件变成必然事件，每次查询要扫一个长度约 $M/T$ 的桶；$T$ 再小下去，hash 表在行为上退化成 raw list（只是分成了 $T$ 段）。

数字：$S=2^{23}$ 条记录、$M=10^6$ 次查询时，要让期望碰撞数 $<1$ 需 $T\approx 5\times10^{11}$——比记录数大五个数量级。这正是 §12.4 把「$T$ 该多大」当独立问题处理的原因。

挂载（真同构，不是术语对照）：CSAPP 第 6 章 cache 的 set index 就是把地址 hash 到组，**直接映射 cache 的冲突率算式与这里完全相同**（$n^2/(2S)$，$n$ 为工作集行数、$S$ 为组数）；6.006 里「哈希表期望 $O(1)$」之所以要写明假设（$T\propto n$ 且 hash 均匀），也是同一件事。三处的失效模式一致：$T$ 相对活动元素太少时，冲突主导性能。

坐标：§12.1（原书 p.201–203，PDF p.213–215）的三种标准解法与 Figure 12.1 演员表；碰撞期望与 $T$ 的选取在 §12.4（原书 p.206，PDF p.218）。

任务是构造一个从 $N$ bits 到 $\log_2 S$ bits 的映射 $x \to s$。这是个 pseudo-invertible（伪可逆）映射，因为对任何映到非零 $s$ 的 $x$，顾客数据库里都存着把我们从 $s$ 带回去的配对 $(s, x^{(s)})$。我们此前在哪儿见过「从 $N$ bits 映到 $M$ bits」这个想法？

我们碰到过两次。第一次是在 source coding 里，我们研究过把 $N$ 个符号的串映射到列表中某一个 label 的 block codes。information retrieval 这个任务，与「为典型集压缩码造一个 encoder」这件事相似（那件事我们其实从未真正解决）。

第二次把 bit strings 映到另一维数的 bit strings，是在研究 channel codes 的时候。那里我们考虑从 $K$ bits 到 $N$ bits 的 code，$N$ 大于 $K$，并用 random codes 取得了理论进展。

在 hash codes 里，我们把这两个概念合到一起：我们要研究从 $N$ bits 映到 $M$ bits 的 random codes，其中 $M$ 小于 $N$。

思路是把原来的高维空间映下来，映到一个低维空间；在那个低维空间里，实现我们刚才否决掉的笨办法（look-up table）是可行的。

[Figure 12.2：修订后的演员表——引入 hash 之后各量的量级。原书为边注框，此处按语义重建为表格。]

| 量 | 符号与量级 |
|---|---|
| string length | $N \simeq 200$ |
| number of strings | $S \simeq 2^{23}$ |
| size of hash function（hash 输出长度） | $M \simeq 30$ bits |
| size of hash table（表大小） | $T = 2^{M} \simeq 2^{30}$ |

<!-- ===== p206（原书 p194） ===== -->
<span style="color:#7f8c8d">书内 p194 ｜ 12 — Hash Codes: Codes for Efficient Information Retrieval</span>

<span style="color:#1e8449;">**[译注]** 上面两张「演员表」是全章唯一真正的定量骨架，抽掉它，后面所有「$T$ 该多大」的讨论都会变成无根的空谈。为什么 $M \simeq 30$ 是关键数字而不是随手取的值？因为 table 大小 $T = 2^{M}$ 要压到「能装进真实 memory」的量级：$2^{30}$ 个单元的表格、每单元 4 字节，就是 4 GB 量级的上限附近；而 $2^{200}$ 是不可能。这条从 $2^{200}$ 到 $2^{30}$ 的压缩比约为 $10^{-51}$，它一次性把 lookup 的 O(1) 换成了可以支付的成本，代价是 collision 从「不可能」变成「必然」（(12.6) 的期望值为 46566，见 p202 的解）。抽掉「$M$ 必须显著小于 $N$、又必须让 $T$ 略大于 $S$」这两条约束中的任何一条，系统就崩：$M$ 取 $N$ 则 memory 爆掉，$M$ 取得太小则 bucket 里挤满串、lookup 退化成 raw list 的 $O(S)$ 线性扫描。可点开验证的落点：$S \simeq 10^{7} \simeq 2^{23}$ 与 $T = 2^{30}$ 的比值 $T/S = 2^{7} = 128$，正是原文 p195 所说「比 $S$ 大一点，比如说十倍」这一档的合理邻域；而 $2^{200}$ 与「太阳系粒子数 $2^{190}$」的比值只有 $2^{10} = 1024$，也就是原文那句「别忘了」的量化含义。结构性的对照读 6.042J 的 *Counting / Pigeonhole principle* 单元：pigeonhole 只告诉你「$M \lt N$ 必有 collision」，而这里需要的是「collision 的**期望个数**是多少」——从存在性走到期望值，正是 (12.6) 那一步。</span>

<!-- ===== p207（原书 p195） ===== -->
<span style="color:#7f8c8d">书内 p195 ｜ 12.2: Hash codes</span>

### 12.2 Hash codes（哈希码）

先描述 hash code 如何工作，再研究理想化 hash codes 的性质。hash code 借助一个称为 hash function（哈希函数）的 pseudo-random function（伪随机函数）来实现 information-retrieval 问题的解：它把 $N$-bit 串 $x$ 映到 $M$-bit 串 $h(x)$，其中 $M$ 小于 $N$。$M$ 的典型取法是让「table size」$T \simeq 2^{M}$ 比 $S$ 稍大一点——比如说大十倍。举例来说，若我们预期 $S$ 约一百万，就可能把 $x$ 映成一个 30-bit 的 hash $h$（不管每个条目 $x$ 的大小 $N$ 是多少）。hash function 是某个固定的确定性函数，理想情况下应当与一个固定的 random code 无法区分。就实用而言，hash function 必须计算得快。

hash function 的两个简单例子：

**Division method（除法取余法）**。table size $T$ 取素数，最好是一个不接近 $2$ 的幂的素数。hash 值就是整数 $x$ 除以 $T$ 的余数。

**Variable string addition method（变长串加法）**。此法假定 $x$ 是一个 byte 串，table size $T = 256$。把 $x$ 的各字符按模 256 相加。这个 hash function 有个缺陷：它把互为 anagram（字母异位词）的串映到同一个 hash 上。

改进办法是：每加完一个字符，就把running total（累计值）过一个固定的 pseudorandom permutation（伪随机置换）。在 table size $\le 65536$ 的 **variable string exclusive-or method**（变长串异或法）里，串以这种方式被 hash 两次，两次的初始累计值分别取 $0$ 与 $1$（algorithm 12.3）。结果是一个 16-bit hash。

选定 hash function $h(x)$ 之后，我们按如下方式实现信息检索器。（见 figure 12.4。）

**Encoding（编码侧）**。创建一块名为 hash table（哈希表）的 memory，大小为 $2^{M} b$ 个 memory unit，其中 $b$ 是表示 $0$ 到 $S$ 之间一个整数所需的 memory 量。这张表初始时全部置零。每条 memory $x^{(s)}$ 都过一遍 hash function，并在 hash 表中对应所得向量 $h^{(s)} = h(x^{(s)})$ 的位置写入整数 $s$——除非该表项已被占用；那种情况下我们说 $x^{(s)}$ 与某个更早的 $x^{(s')}$ 发生了 collision（碰撞），两者碰巧有同一个 hash code。collision 可用多种方式处理——我们马上讨论几种——但先把基本图景讲完。
<!-- ===== p208（原书 p196） ===== -->
<span style="color:#7f8c8d">书内 p196 ｜ 12 — Hash Codes: Codes for Efficient Information Retrieval</span>

[Algorithm 12.3：变长串异或法的 C 实现（作者 Thomas Niemann），从一个串 $x$ 生成取值范围 $0 \dots 65535$ 的 hash $h$。原书排版为边注代码框，此处按文字层逐行保留代码本身。]

```c
unsigned char Rand8[256];
// This array contains a random permutation from 0..255 to 0..255
int Hash(char *x) {
  // x is a pointer to the first char;
  int h;                    // *x is the first character
  unsigned char h1, h2;
  if (*x == 0) return 0;    // Special handling of empty string
  h1 = *x; h2 = *x + 1;     // Initialize two hashes
  x++;                      // Proceed to the next character
  while (*x) {
    h1 = Rand8[h1 ^ *x];    // Exclusive-or with the two hashes
    h2 = Rand8[h2 ^ *x];    // and put through the randomizer
    x++;
  }                         // End of string is reached when *x=0
  h = ((int)(h1)<<8) |      // Shift h1 left 8 bits and add h2
      (int) h2 ;
  return h ;                // Hash is concatenation of h1 and h2
}
```

[Figure 12.4：hash 用于信息检索的机制图。左侧是 $S$ 条长度为 $N$ bits 的 strings，经 hash function 映到 $M$ bits 的 hashes，再落到大小为 $T = 2^{M}$ 的 hash table 各行；对每个串 $x^{(s)}$ 算出 $h = h(x^{(s)})$，把 $s$ 的值写进 hash 表的第 $h$ 行；表中空白行填零。原图的多条箭头（哪些 $x^{(s)}$ 落到同一行）取决于具体 hash 函数取值，文字层无法复原箭头归属，此处只保留结构与原文图注给出的规则。]

<!-- ===== p209（原书 p197） ===== -->
<span style="color:#7f8c8d">书内 p197 ｜ 12.3: Collision resolution</span>

**Decoding（解码侧）**。要取出与目标向量 $x$ 对应的那条信息，我们算出 $x$ 的 hash，并看 hash 表中对应位置。若那里是零，我们就立刻知道串 $x$ 不在数据库中。这个回答的代价是一次 hash-function 求值，加上在大小为 $2^{M}$ 的表里的一次查表。反之，若表中有一个非零表项 $s$，则有两种可能：要么向量 $x$ 确实等于 $x^{(s)}$；要么向量 $x^{(s)}$ 是另一个碰巧与目标 $x$ 有相同 hash code 的向量。（还有第三种可能：这个非零表项也许与我们尚未讨论的 collision-resolution 系统有关。）

要检查 $x$ 是否确实等于 $x^{(s)}$，我们取出这个试探性答案 $s$，在原来的正向数据库里查出 $x^{(s)}$，把它与 $x$ 逐 bit 比较；若匹配，就把 $s$ 作为所需答案报告。这次成功的检索，总代价是一次 hash-function 求值、一次在大小为 $2^{M}$ 的表里查表、一次在大小为 $S$ 的表里查表，以及 $N$ 次二元比较——这可能比 §12.1 里给出的那些简单解法便宜得多。

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**▷ Exercise 12.2.[2, p.202]**</span> If we have checked the first few bits of $x^{(s)}$ with $x$ and found them to be equal, what is the probability that the correct entry has been retrieved, if the alternative hypothesis is that $x$ is actually not in the database? Assume that the original source strings are random, and the hash function is a random hash function. How many binary evaluations are needed to be sure with odds of a billion to one that the correct entry has been retrieved?

<span style="color:#7f8c8d">中文话题摘要：先用 likelihood ratio 把「逐 bit 相符」换算成 odds，再反推「要多少 bit 才够十亿比一」，本质仍是 Bayes 反演。</span>

只要 hash function $h(x)$ 能作用于任意长度的串，这套 hash 信息检索法就可以用于任意长度的 $x$。

### 12.3 Collision resolution（碰撞消解）

我们将研究两种消解 collision 的方式：表内追加（appending in table）与异地存放（storing elsewhere）。

**Appending in table（表内追加）**

编码时，若发生 collision，我们就沿 hash 表继续往下，把 $s$ 的值写进下一个当前为零的可用位置。若在碰到零之前就走到表底，则从表头继续。

解码时，若我们算出 $x$ 的 hash code，发现表中所含的 $s$ 并不指向一个与线索 $x$ 相符的 $x^{(s)}$，就沿 hash 表继续往下，直到要么找到一个 $x^{(s)}$ 确实与线索 $x$ 相符的 $s$（此时完成），要么碰到一个零（此时我们知道线索 $x$ 不在数据库中）。

对这个方法而言，表的大小显著大于 $S$ 是本质要求。若 $2^{M} \lt S$，编码规则就会卡住，最后那些串无处可放。

**Storing elsewhere（异地存放）**

更稳健、更灵活的方法是用指针指向额外的 memory 块，把撞车的串存在那里。具体做法很多。举例来说，我们可以在 hash 表的第 $h$ 个位置存一个指针（必须能与合法的 record number $s$ 区分开），指向一个「bucket（桶）」，所有 hash code 为 $h$ 的串都排成一个有序表存在该桶里。编码器在创建 hash 表与 buckets 的过程中，把每个 bucket 内的串按字母序排好。

解码器只需去相应 bucket 里看，然后对那里面短短的串表做一次简短的字母序搜索。

这种把串存进 buckets 的做法，允许把 hash 表做得相当小——这在实用上可能有益。我们可以把它做得小到几乎所有串都卷入 collision，于是所有 bucket 里都只有少量串。要在 bucket 中辨识出哪个串与线索 $x$ 相符，只需少量二元比较。

<span style="color:#1e8449;">**[译注]** §12.3 两种 collision resolution 放在一起看，才能看出「表大小」这个旋钮真正在换什么。Appending in table（开放寻址）把 collision 的代价推到**后续位置**，于是表必须显著大于 $S$（$2^{M} \lt S$ 时编码会卡死——这是原文唯一的硬性失败条件）；Storing elsewhere（链接 / bucket）把代价推到**表外的指针**，于是表可以故意做小。抽掉「collision 必然存在」这个前提，两者都会退化成毫无意义的复杂度：如果 $M = N$，hash 就是无损映射，根本不需要 resolution。而正因为 $M \lt N$ 是 chapter 的出发点（p195 的 Figure 12.2：$2^{200} \to 2^{30}$），resolution 不是补丁，而是**这套方案的组成部分**。落点：本页为书内 p197；期望 collision 数的定量结果在 §12.4 与 exercise 12.3 的解（书内 p202，(12.6)）；「装填因子与开放寻址代价」的工程细节读 CSAPP 第 6 章 §6.4 cache 的 set-associativity 与 conflict miss——组相联就是「bucket」在硬件里的形态，而直接映射 cache 的 thrashing 正是 appending 策略在小表下的病；离散侧的期望值计算在 6.042J 的 *Expectation / Linearity of expectation* 单元（线性期望不要求独立，这正是 (12.6) 能直接用 $\binom{S}{2}/T$ 的原因）。</span>
<!-- ===== p210（原书 p198） ===== -->
<span style="color:#7f8c8d">书内 p198 ｜ 12.4: Planning for collisions ｜ 12.5: Other roles for hash codes</span>

### 12.4 Planning for collisions: a birthday problem（为碰撞做规划：一个生日问题）

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 12.3.[2, p.202]**</span> If we wish to store $S$ entries using a hash function whose output has $M$ bits, how many collisions should we expect to happen, assuming that our hash function is an ideal random function? What size $M$ of hash table is needed if we would like the expected number of collisions to be smaller than 1? What size $M$ of hash table is needed if we would like the expected number of collisions to be a small fraction, say 1%, of $S$? [Notice the similarity of this problem to exercise 9.20 (p.156).]

<span style="color:#7f8c8d">中文话题摘要：算出期望 collision 数 $S(S-1)/(2T)$，再反解「期望小于 1」需要 $M \gt 2\log_2 S$、「只有 1% 的串撞车」只需 $M \gt \log_2 S + \log_2(1/f)$；这两条 scaling 是全节的结论。</span>

### 12.5 Other roles for hash codes（哈希码的其他角色）

#### Checking arithmetic（核对算术）

若你想核对一次手算的加法，nine casting out（弃九法）可能有用。在弃九法里，我们取各加数的所有数字之和（模九），再与被认为答案的各数字之和（模九）比较。[稍加练习，这些和可以算得比原式整体加法快得多。]

<span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 12.4（例 12.4）</span>

在边注所示的计算中，$189 + 1254 + 238$ 各数字之和模九为 $7$，而 $1+6+8+1$ 之和模九也是 $7$。于是这个计算通过了弃九检验。

<span style="color:#7f8c8d">边注（原书公式旁竖排）：$189 + 1254 + 238 = 1681$。</span>

弃九法给出了 hash function 的一个简单例子。对任何形如 $a + b + c + \cdots$ 的加法式，其中 $a, b, c, \dots$ 是十进制数，我们定义 $h \in \{0,1,2,3,4,5,6,7,8\}$ 为

```math
h(a + b + c + \cdots) = \text{sum modulo nine of all digits in } a, b, c, \dots ; \qquad (12.1)
```

于是十进制算术有一个好性质：若

```math
a + b + c + \cdots = m + n + o + \cdots \qquad (12.2)
```

则 hash 值 $h(a+b+c+\cdots)$ 与 $h(m+n+o+\cdots)$ 相等。

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**▷ Exercise 12.5.[1, p.203]**</span> What evidence does a correct casting-out-nines match give in favour of the hypothesis that the addition has been done correctly?

<span style="color:#7f8c8d">中文话题摘要：把「弃九相符」当作 datum，写出 posterior ratio；答案取决于对错误模型的假设——若错误是「乘 10」或「换位相邻数字」这两类，弃九完全看不见，证据为零。</span>

<!-- ===== p211（原书 p199） ===== -->
<span style="color:#7f8c8d">书内 p199 ｜ 12.5: Other roles for hash codes</span>

#### Error detection among friends（友方之间的错误检测）

两个文件是否相同？若两个文件在同一台机器上，我们尽可逐 bit 比较。但若两个文件分处两台机器，最好能有办法在不把其中一个文件从 A 传到 B 的前提下，确认两者完全相同。[而且即使我们真的把其中一个传过去了，我们仍然希望有办法确认它收到时未被改动！]

这个问题可以用 hash codes 解决。设 Alice 与 Bob 分别是两个文件的持有者；Alice 把文件发给了 Bob，双方想确认它无误地收到了。若 Alice 算出她那文件的 hash 并发给 Bob，Bob 用同一个 $M$-bit hash function 算出他那文件的 hash，而两个 hash 相符，则 Bob 可以推断：两个文件几乎必然是同一个。

<span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 12.6（例 12.6）</span>

false negative（假阴性）的概率是多少？也就是：已知两个文件确实不同，而两个 hash 仍然相同的概率是多少？

设 hash function 是随机的，且造成两文件不同的过程对 hash function 一无所知，则 false negative 的概率是 $2^{-M}$。

一个 32-bit hash 给出的 false negative 概率约为 $10^{-10}$。常见做法是使用一种称为 32-bit cyclic redundancy check（32 位循环冗余校验）的 linear hash function 来检测文件中的错误。（cyclic redundancy check 是一组 32 个 parity-check bits，类似于 $(7,4)$ Hamming code 的那 3 个 parity-check bits。）

若要求 false-negative rate 小于十亿分之一，只要错误来自 noise，$M = 32$ bits 就足够。

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**▷ Exercise 12.7.[2, p.203]**</span> Such a simple parity-check code only detects errors; it doesn't help correct them. Since error-correcting codes exist, why not use one of them to get some error-correcting capability too?

<span style="color:#7f8c8d">中文话题摘要：问「既然有纠错码，为什么文件校验还用只查不纠的 CRC」；答案要走信息量账——指明 8 个坏 bit 的位置就要约 180 bits。</span>

#### Tamper detection（防篡改检测）

若两个文件的差异不是单纯「noise」，而是由对手造成的呢？设有一位聪明的伪造者 Fiona，她改动原文件，做出一份声称是 Alice 文件的伪件。Alice 怎样才能为该文件生成一个 digital signature（数字签名），使 Bob 能确认无人改动过它？又怎样才能防止 Fiona 窃听 Alice 的签名、再把它贴到别的文件上？

我们假定 Alice 为文件算出一个 hash function 并安全地发给 Bob。若 Alice 为文件算的是像 linear cyclic redundancy check 这样的简单 hash function，而 Fiona 知道这就是校验文件完整性的方法，那么 Fiona 可以对她选定的改动做完之后，用 linear algebra 轻松地另找出 32 个左右的单个 bits，把这些 bit 翻转就能把文件的 hash function 还原成原值。**linear hash functions 对伪造者不提供任何安全性。**

因此我们必须要求 hash function 难以求逆，使无人能构造出「改动之后 hash function 不受影响」的篡改。但我们仍希望 hash function 易于计算，这样 Bob 不必为验证收到的每个文件花上几小时。这样一种「易算、难逆」的 hash function 称为 one-way hash function（单向哈希函数）。找出这类函数是 cryptography（密码学）的活跃研究领域之一。

<!-- ===== p212（原书 p200） ===== -->
<span style="color:#7f8c8d">书内 p200 ｜ 12 — Hash Codes: Codes for Efficient Information Retrieval</span>

自由软件社区广泛使用、用于确认两个文件没有差异的 hash function 是 MD5，它产生 128-bit hash。它的工作原理细节相当复杂，涉及绕来绕去的 exclusive-or-ing、if-ing 与 and-ing。<sup>1</sup>

即使有了好的 one-way hash function，只要 Fiona 能接触到 hash function，上面描述的数字签名仍然易受攻击。Fiona 可以拿被篡改的文件，再去搜寻对它的一点微小改动，使它的 hash 与 Alice 文件的原始 hash 相符。这要花些时间——若 hash function 是 32 bits，平均约 $2^{32}$ 次尝试——但最终 Fiona 会找到一份与给定 hash 相符的篡改文件。

要能抵御伪造，数字签名要么得有足够多的 bits，使这种随机搜索耗时过久；要么 hash function 本身必须保密。

**Fiona 必须对大约 $2^{M}$ 个文件做 hash 才能作弊。$2^{32}$ 次文件改动并不算多，所以 32-bit hash function 不足以防止伪造。**

另一位有伪造动机的人是 Alice 自己。举例来说，她可能就某场比赛的结果下注，却不愿公开自己的预测；一种下注方法是把她那份注的 hash 发给赌注登记人 Bob。事后再把注的细节发给 Bob。每个人都可以确认她的注与此前公布的 hash 一致。[这种「秘密公布」的方法，Isaac Newton 与 Robert Hooke 想确立科学想法的优先权而又不愿泄露时都用过。Hooke 的 hash function 是字母排序，如把 UT TENSIO, SIC VIS 变成 anagram CEIIINOSSSTTUV 那样。] 这样的 protocol 依赖一个假设：事后 Alice 无法改动她的注而不让 hash 出错。要用多大的 hash function 才能确保 Alice 无法作弊？答案与上面为击败 Fiona 所需的 hash 大小不同，因为 Alice 是两份文件的作者。Alice 可以通过搜寻「hash 彼此相同的两份文件」来作弊。举例来说，若她想以一份注的价钱下两份注，她可以造出大量（$N_1$ 个）注一的版本（彼此只在细节上有微小差别），以及大量（$N_2$ 个）注二的版本，把它们全部 hash 一遍。若两个不同类型的注的 hash 之间出现 collision，她就可以提交那个共同的 hash，从而给自己买到「两份注任选其一」的选择权。

<span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 12.8（例 12.8）</span>

若 hash 有 $M$ bits，$N_1$ 与 $N_2$ 要多大，Alice 才有较大机会找到两个 hash 相同的不同注？

这是个 birthday problem（生日问题），像 exercise 9.20 (p.156) 一样。若聚会上有 $N_1$ 个 Montague 与 $N_2$ 个 Capulet，每人被分配一个 $M$ bits 的「生日」，则一个 Montague 与一个 Capulet 之间碰撞的期望个数是

```math
N_1 N_2 2^{-M}, \qquad (12.3)
```

<sup>1</sup> http://www.freesoft.org/CIE/RFC/1321/3.htm
<!-- ===== p213（原书 p201） ===== -->
<span style="color:#7f8c8d">书内 p201 ｜ 12.6: Further exercises</span>

所以要最小化被 hash 的文件数 $N_1 + N_2$，Alice 应取 $N_1$ 与 $N_2$ 相等，于是她需要 hash 约 $2^{M/2}$ 个文件，才能找到两个相符的。

**Alice 必须对约 $2^{M/2}$ 个文件做 hash 才能作弊。[这是 Fiona 所需 hash 数的平方根。]**

若 Alice 能动用 $C = 10^{6}$ 台计算机、算 $T = 10$ 年，每台机器一次 hash 用时 $t = 1$ ns，则这个下注通信系统要能防住 Alice 的不诚实，必须 $M \gg 2\log_2 (CT/t) \simeq 160$ bits。

#### Further reading（延伸阅读）

hash codes 的圣经是 Knuth (1968) 第 3 卷。我强烈推荐 Doug McIlroy 的 spell 程序的故事，见 *Programming Pearls*（Bentley, 2000）§13.8。这个惊人的软件用一块 64 KB 的数据结构，存下了 75 000 词词典中所有词的拼法。

<span style="color:#1e8449;">**[译注]** 本页两个 $\sqrt{\cdot}$ 的差别是整章最容易被记混的地方，值得钉死机制：Fiona 面对的是**给定的** hash 值，她要在 $2^{M}$ 个候选里命中一个点，期望 $2^{M}$ 次；Alice 面对的是**自己造两个**候选集合，只要集合内任意一对相撞即可，而 pair 的个数是 $N_1 N_2$，于是 $N_1 N_2 \simeq 2^{M}$、$N_1 = N_2 \simeq 2^{M/2}$。这就是 birthday bound：命中「指定点」与命中「任意一对」的代价差平方根。抽掉这条区分，系统会崩在哪？崩在**安全参数的选择**：一个 128-bit hash 对 Fiona 是 $2^{128}$（不可行），对 Alice 却只有 $2^{64}$（历史上 MD5 的 collision 就是这样被造出来的，1996 年后普遍改用 160-bit 以上的 SHA-1，2005 年后 SHA-1 的 $2^{80}$ 也被王小云等人的 collision attack 击穿，故今天的工程实践用 SHA-256）。这也直接解释了原文那个 $M \gg 160$ bits 的估值：$2\log_2(10^{6} \cdot 10\,\text{年}/1\,\text{ns}) = 2\log_2(3.15\times 10^{23}) \approx 157$，只算 Alice 一侧的 birthday 成本，不算 Fiona 的。落点：本页为书内 p201；birthday 期望值 $\binom{S}{2}/T$ 的推导见 exercise 12.3 的解（书内 p202，(12.6)）；同构问题在书内 p156 的 exercise 9.20（生日与同姓概率）；离散工具的落点是 6.042J 的 *Expectation* 与 *Binomial coefficients* 单元（$\binom{S}{2}$ 的线性期望是唯一需要的技巧）；硬件侧的哈希加速（SIMD / 专用 SHA 指令）读 CSAPP 第 5 章 §5.12 关于指令级并行的讨论。</span>

### 12.6 Further exercises（进一步习题）

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 12.9.[1]**</span> What is the shortest the address on a typical international letter could be, if it is to get to a unique human recipient? (Assume the permitted characters are [A-Z,0-9].) How long are typical email addresses?

<span style="color:#7f8c8d">中文话题摘要：把「全球唯一收件人」当成一次 hash 设计——用字母数字表的大小与人数反推最短地址长度，再与真实 email 地址长度比较，看现实冗余有多大。</span>

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 12.10.[2, p.203]**</span> How long does a piece of text need to be for you to be pretty sure that no human has written that string of characters before? How many notes are there in a new melody that has not been composed before?

<span style="color:#7f8c8d">中文话题摘要：估计「人类全部书写物」的总字符数与字符表大小，算出多长的串才可能从未被写过；再把同一估计套到旋律上，比较两者的碰撞尺度。</span>

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**▷ Exercise 12.11.[3, p.204]**</span> Pattern recognition by molecules. Some proteins produced in a cell have a regulatory role. A regulatory protein controls the transcription of specific genes in the genome. This control often involves the protein's binding to a particular DNA sequence in the vicinity of the regulated gene. The presence of the bound protein either promotes or inhibits transcription of the gene.

(a) Use information-theoretic arguments to obtain a lower bound on the size of a typical protein that acts as a regulator specific to one gene in the whole human genome. Assume that the genome is a sequence of $3 \times 10^{9}$ nucleotides drawn from a four letter alphabet {A, C, G, T}; a protein is a sequence of amino acids drawn from a twenty letter alphabet. [Hint: establish how long the recognized DNA sequence has to be in order for that sequence to be unique to the vicinity of one gene, treating the rest of the genome as a random sequence. Then discuss how big the protein must be to recognize a sequence of that length uniquely.]

(b) Some of the sequences recognized by DNA-binding regulatory proteins consist of a subsequence that is repeated twice or more, for example the sequence

```math
\text{GCCCCCCACCCCTGCCCCC} \qquad (12.4)
```

is a binding site found upstream of the alpha-actin gene in humans. Does the fact that some binding sites consist of a repeated subsequence influence your answer to part (a)?

<span style="color:#7f8c8d">中文话题摘要：用「全基因组内唯一」这一要求，反推识别序列的最短长度与蛋白质的最小尺寸；再讨论识别位点里重复子序列如何让更小的蛋白（二聚体）达到同样的特异性。</span>

<!-- ===== p214（原书 p202） ===== -->
<span style="color:#7f8c8d">书内 p202 ｜ 12.7: Solutions</span>

### 12.7 Solutions（解答）

**Solution to exercise 12.1 (p.194)（练习 12.1 的解答）.**

先想象把串 $x$ 与另一个随机串 $x^{(s)}$ 比较。两串第一个 bit 相符的概率是 $1/2$；第二个 bit 相符的概率是 $1/2$。设我们一遇到第一个不匹配就停止比较，则相符次数的期望是 $1$，故比较次数的期望是 $2$（exercise 2.34, p.38）。

设正确的串在 raw list 里位于随机位置，则找到它之前平均要与 $S/2$ 个串比较，这花掉 $2S/2$ 次二元比较；再与正确的串比较要花 $N$ 次二元比较。于是若各串是随机选的，总期望为 $S + N$ 次二元比较。

最坏情形（在实践中确实可能发生）是：其余的串与搜索 key 极为相似，于是每找到一个不匹配都要一长串比较。最坏情形是正确串在列表末尾，且其余所有串只在最后一个 bit 上与之不同，此时需要 $SN$ 次二元比较。

**Solution to exercise 12.2 (p.197)（练习 12.2 的解答）.**

对两个假设 $H_0: x^{(s)} = x$ 与 $H_1: x^{(s)} \neq x$，数据「$x^{(s)}$ 与 $x$ 的前若干个 bits 相等」所提供的 likelihood ratio（似然比）是

```math
\frac{P(\text{Datum} \mid H_0)}{P(\text{Datum} \mid H_1)} = \frac{1}{1/2} = 2. \qquad (12.5)
```

若前 $r$ 个 bits 全部相符，则 likelihood ratio 是 $2^{r}$ 比 $1$。发现 30 个 bits 相符时，假定我们从未知先验出发（odds 为 $1:1$），则支持 $H_0$ 的 odds 已达十亿比一。[若要一个完整的答案，我们还应当把「hash 表项 $s$ 曾在 $h(x)$ 处被找到」这条先验信息所提供的证据算进去。这个事实是支持 $H_0$ 的进一步证据。]

**Solution to exercise 12.3 (p.198)（练习 12.3 的解答）.**

设 hash function 的输出字母表大小为 $T = 2^{M}$。若 $M$ 恰等于 $\log_2 S$，我们就有恰好够用的 bits 让每个 entry 有自己唯一的 hash。在一份随机 hash function 下，某一对特定表项相撞的概率是 $1/T$。对数为 $S(S-1)/2$。于是 pair 之间碰撞数的期望恰为

```math
\frac{S(S-1)}{2T}. \qquad (12.6)
```

若希望它小于 $1$，则需要 $T \gt S(S-1)/2$，即

```math
M \gt 2\log_2 S. \qquad (12.7)
```

也就是需要两倍于 $\log_2 S$ 的 bits——$\log_2 S$ 本来已够给每个 entry 一个唯一名字。

若我们乐于接受偶发 collision，且涉及名字的 $f$ 这一比例，则需要 $T \gt S/f$（因为某个特定名字被撞的概率是 $f \simeq S/T$），于是

```math
M \gt \log_2 S + \log_2[1/f], \qquad (12.8)
```

<span style="color:#1e8449;">**[译注]** 这条练习的解把「$T$ 该多大」从一个经验值变成三档可算的预算，而三档的差别正是两个 scaling 的差别：(12.7) 要求 $T \sim S^{2}$（严格无碰撞），(12.8) 只要求 $T \sim S$（按比例容忍碰撞）。为什么差一个幂次？因为「无碰撞」是一个**全称命题**——要对所有 $\binom{S}{2}$ 个 pair 都成立，用 union bound 得到的期望就是 $\binom{S}{2}/T$；而「只有小比例的串被撞」是一个**统计命题**——只需单个名字的碰撞概率 $S/T$ 小。抽掉这条区分，系统会崩在哪？崩在容量规划的说辞上：把「table 大十倍」当成「保证不碰撞」是常见的误解，实际上 $T = 2^{30}$、$S = 10^{7}$ 时（Figure 12.2 的取值），期望碰撞数是 46566 个——**必然撞车**，所以 §12.3 的 collision resolution 不是可选优化，而是能否工作的前提。可复算的验证：$S(S-1)/(2T) = 10^{7}\cdot(10^{7}-1)/(2\cdot 2^{30}) \approx 4.66\times 10^{4}$，与 $2\log_2 S = 46$ bits 这一门槛对照，实际只给了 $M = 30$，故碰撞数远大于 1，与 (12.7) 一致。落点：本题在书内 p202；同构的 birthday 计算见书内 p156 的 exercise 9.20 与 p201 的 Example 12.8；离散侧工具在 6.042J 的 *Linearity of expectation*（对每个 pair 用指示变量求和，无需独立性）与 *Counting* 单元。</span>
<!-- ===== p215（原书 p203） ===== -->
<span style="color:#7f8c8d">书内 p203 ｜ 12.7: Solutions</span>

这意味着当 $f \simeq 0.01$ 时，我们需要在 $\log_2 S$ 之上再加 7 bits。

要注意的重点是两种情形下 $T$ 随 $S$ 的 scaling（(12.7)、(12.8)）。若希望 hash function 无碰撞，则必须有 $T$ 大于约 $S^{2}$；若乐于接受少量碰撞，则 $T$ 只需是 $S$ 的量级。

**Solution to exercise 12.5 (p.198)（练习 12.5 的解答）.**

两个假设 $H_+$ =「计算正确」与 $H_-$ =「计算不正确」的后验概率比为：先验概率比 $P(H_+)/P(H_-)$ 乘以 likelihood ratio $P(\text{match} \mid H_+)/P(\text{match} \mid H_-)$。第二个因子就是本题的答案。分子 $P(\text{match} \mid H_+) = 1$。分母的值取决于我们对错误的模型：若我们知道这位人肉计算者容易犯「把答案乘 10」或「对调相邻数字」这类错误，而这两类错误都不影响 hash 值，那么 $P(\text{match} \mid H_-)$ 也可能等于 $1$，于是一次正确的相符对 $H_+$ 毫无证据。但若假定错误「从 hash function 的角度看是随机的」，则假阳性的概率是 $P(\text{match} \mid H_-) = 1/9$，于是一次正确相符给出 $9:1$ 支持 $H_+$ 的证据。

**Solution to exercise 12.7 (p.199)（练习 12.7 的解答）.**

如果你给一个 $N$-bit 的大文件配上很小的 $M = 32$ 个额外 hash bits，你就得到相当好的错误检测——某个错误未被检出的概率是 $2^{-M}$，小于十亿分之一。要做纠错则需要多得多的 check bits，其数目取决于预期中的损坏类型与文件大小。举例来说，若一兆字节的文件中恰有八个随机 bits 被损坏，那么指明哪些 bit 被损坏约需 $\log_2 \binom{2^{23}}{8} \simeq 23 \times 8 \simeq 180$ bits；而一个成功的纠错码所用的 parity-check bits 数目，按 exercise 1.10 的计数论证（解答见 p.20），必须至少是这个数。

**Solution to exercise 12.10 (p.201)（练习 12.10 的解答）.**

我们想知道串长 $L$，使得「该串与人类全部书写物的任何一部分相符」这件事极不可能。让我们估计这些书写物总计约等于每个在世者一本书，每本书含两百万字符（200 页，每页 10 000 字符）——那就是 $10^{16}$ 个字符，取自一个比如说 37 个字符的字母表。

一个随机选取的长度 $L$ 的串，在人类著作全集的某处相符的概率是 $1/37^{L}$。所以相符次数的期望是 $10^{16}/37^{L}$，当 $L \ge 16/\log_{10} 37 \simeq 10$ 时微不足道。由于人类书写物存在冗余与重复，$L \simeq 10$ 这个数可能还是高估。

所以，如果你想写点独一无二的东西，坐下来写十个字符的串吧。但别写 gidnebinzz，因为那个串我已经想过了。

至于新旋律：若我们只关注音高序列、忽略时值与重音，并假定每个音可跳至多一个八度，则每个音有 23 种选择。第一个音的音高是任意的。在这个颇为难听的「Schönberg 式」曲调 ensemble 里，长度为 $r$ 个音的旋律有 $23^{r-1}$ 条；例如长度为 $r = 5$ 有 250 000 条。限制允许的音程会压低这个数字；把时值与重音算进去又会抬高它。[若把允许音程限制为同音重复与全音或半音，压缩尤其严重；『欢乐颂』的旋律听起来那么单调，原因是不是这个？] 有记录的作曲大约不到一百万部。若你在有生之年的每一周学 100 条新旋律，到 50 岁时你学会 250 000 条。基于

<!-- ===== p216（原书 p204） ===== -->
<span style="color:#7f8c8d">书内 p204 ｜ 12 — Hash Codes: Codes for Efficient Information Retrieval</span>

在『猜曲调』（guess that tune）这个游戏上的经验，我的印象是：许多四音序列在旋律间是共通的，而五音序列之间的碰撞数则小得多——大多数著名的五音序列都是唯一的。

<span style="color:#7f8c8d">边注（原书页侧）：在 guess that tune 游戏里，一名玩家选一条旋律，唱出越来越多个音，其他参与者猜整条旋律。Parsons code 是与之相关的一种旋律 hash function：每一对相邻音，若第二个音更高就编码为 U（up），音高相等编为 R（repeat），否则编为 D（down）。这个 hash function 效果如何，可在 http://musipedia.org/ 查看。</span>

**Solution to exercise 12.11 (p.201)（练习 12.11 的解答）.**

(a) 设这个 DNA-binding protein（DNA 结合蛋白）识别长度为 $L$ 个 nucleotides 的序列。也就是说，它优先结合到那段 DNA 序列上，而不结合到整个基因组中任何其他 DNA 片段上。（现实中，被识别的序列可能含一些 wildcard（通配）字符，例如 TATAA\*A 中的 \* 表示「A、C、G、T 中任意一个」；所以准确地说，我们假定被识别的序列含 $L$ 个非通配字符。）

假定基因组其余部分是「随机的」，即序列由等概率的随机 nucleotides A、C、G、T 组成——这显然不真，但对我们的计算不会有太大影响——那么在整个长 $N$ 个 nucleotides 的基因组中，目标序列不再出现于别处的概率约为

```math
\left( 1 - (1/4)^{L} \right)^{N} \simeq \exp\left( -N (1/4)^{L} \right), \qquad (12.9)
```

它接近 $1$ 的条件是

```math
N 4^{-L} \ll 1, \qquad (12.10)
```

也就是

```math
L \gt \log N / \log 4. \qquad (12.11)
```

取 $N = 3 \times 10^{9}$，我们要求被识别的序列长于 $L_{\min} = 16$ 个 nucleotides。

这对蛋白质的大小意味着什么？

- 一个弱下界可以从这样一个假定得到：蛋白序列本身的信息含量大于它所偏好结合的核苷酸序列的信息含量（上面已论证后者至少 32 bits）。这给出最小蛋白长度 $32/\log_2(20) \simeq 7$ 个氨基酸。
- 现实地想，蛋白识别 DNA 序列大概要让它与目标序列中全部十六个 nucleotides 接触。若该蛋白是单体（monomer），它必须大到能同时接触 DNA 上十六个 nucleotides。DNA 一个含十个核苷酸的螺旋圈长 3.4 nm，故连续十六个核苷酸长 5.4 nm。于是蛋白质的直径必须约 5.4 nm 或更大。蛋清溶菌酶（egg-white lysozyme）是一个小的球状蛋白，长 129 个氨基酸，直径约 4 nm。假定体积正比于序列长度、且体积按直径的立方 scaling，则一个直径 5.4 nm 的蛋白，其序列长度必须是 $2.5 \times 129 \simeq 324$ 个氨基酸。

(b) 但若目标序列由一段重复两次的子序列组成，我们就可以用一个小得多的蛋白蒙混过去：它只识别那段子序列，并且只有在能形成 dimer（二聚体）、且两半都结合到被识别序列上时才与 DNA 强结合。把蛋白直径减半，我们现在只需一个长度大于 $324/8 = 40$ 个氨基酸的蛋白。比这更短的蛋白，本身无法充当特异于某一个基因的调控蛋白，因为它实在太小，做不出足够特异的匹配——它可用的表面没有足够的信息含量。

<span style="color:#1e8449;">**[译注]** (12.9)–(12.11) 这三步是全章唯一一次把「唯一性」做成可算的判据，值得记住它的形状：它其实是**无碰撞概率**的 Poisson 近似。把基因组其余部分看成 $N$ 个长度为 $L$ 的独立窗口，每个窗口等于目标序列的概率是 $4^{-L}$，于是「不再出现」的概率是 $(1 - 4^{-L})^{N} \approx e^{-N 4^{-L}}$，要求它接近 1 就得到 $N 4^{-L} \ll 1$，取对数落成 $L \gt \log_4 N$。这与 (12.6) 是同一条式子换了皮：$S$ 换成 $N$、$T$ 换成 $4^{L}$——唯一的区别是这里把 $L$ 当自变量求解。为什么 $L_{\min} = 16$ 是那种「刚好够用」的数字而不是「够用有余」？因为 $4^{16} = 2^{32}$ 才刚超过 $3\times 10^{9} \approx 2^{31.5}$，只余 0.5 bit 的余量，所以原文紧接着说「16 个核苷酸只能勉强唯一」。抽掉这条「唯一性需要多少 bits」的算法，分子生物学里「转录因子为何识别 8–20 bp 的位点」这个问题就没有量纲可依：8 bp 只有 $4^{8} = 65536$ 种组合，在 $3\times10^9$ 的基因组里平均要出现四万多次，不可能特异。落点：本题在书内 p204；同类计算的 source coding 版本见书 §4（typical set 的 $2^{NH}$ 计数）；离散侧工具在 6.042J 的 *Counting* 与 *Approximations*（$1-x \approx e^{-x}$ 那一节）；实测数据可查 JASPAR 数据库的 motif 长度分布（一手来源，非本书）。</span>

<!-- ===== p217（原书 p205） ===== -->
<span style="color:#7f8c8d">书内 p205 ｜ About Chapter 13</span>

## About Chapter 13（第 13 章导读）

在第 8–11 章，我们为任何输入输出字母表的通用 channel 建立了 Shannon 的 noisy-channel coding theorem。coding theory 里极大一部分注意力集中在输入为 binary 的 channel 这一特例上。把注意力限制在这类 channel 上使问题简化，并把我们带进一个格外丰富的世界——本书只能浅尝。

本章的目标之一是点出 Shannon 的目标（在有噪 channel 上实现可靠通信）与 coding theory 界许多人表面上追求的目标之间的一种对照。许多 coding theorist 把「把尽可能多的球、以尽可能大的半径、互不重叠地塞进一个 $N$ 维空间」当成自己的根本问题。找到能再挤进几个球的 packing 的人会得奖。这固然是一个迷人的数学题目，但我们将看到：最大化 code 中 codewords 之间 distance 这一目标，与 Shannon 的可靠通信目标只有一层微弱的联系。

<span style="color:#1e8449;">**[译注]** 这一页是全章立场宣言，读第 13 章时最好一直挂在眼前，否则会把 §13.2–§13.5 当成「编码理论的标准内容」而不明白作者为什么要反复驳它。作者要区分的是两个目标函数：coding theorist 的 **maximize $d_{\min}$**（等价于在 $N$ 维 Hamming 空间里塞球），与 Shannon 的 **maximize rate subject to $P_e \to 0$**。二者在低噪声区间几乎一致，在高噪声区间彻底分叉，而分叉的定量结果就是 §13.5 末的 $f_{\mathrm{bd}} = f/2$——bounded-distance decoder 能容忍的噪声只有 Shannon 的一半。抽掉这条区分，系统会崩在哪？崩在**译码器设计**上：如果只按 minimum distance 做 bounded-distance decoding（$t = \lfloor (d-1)/2 \rfloor$），那么当噪声超过 $t$ 时译码器就直接宣告失败，而实测中真正需要的是「在最可能的那些错误模式上继续工作」——这正是 MacKay 后面要推的 LDPC / turbo 一类 iterative decoder 的立意（书 §47 起）。落点：本页为书内 p205；定量对照见 §13.5（书内 p212–213，(13.16)–(13.20)）；「球在高维空间几乎不含体积」这一点与 Thomson 实分析里测度集中/体积公式 $\text{Vol}_N \propto r^{N}$ 的几何直觉直接相关（高维球的体积集中在赤道附近的薄壳）；工程侧对着读 CSAPP 第 5 章「程序的性能」——最坏情形优化与平均情形优化的差别，在那里以 branch prediction 与 cache 的形式出现，是同一种 worst-case-ism 的硬件版本。</span>
<!-- ===== p218（原书 p206） ===== -->
<span style="color:#7f8c8d">书内 p206 ｜ 13 ｜ 13.1: Distance properties of a code ｜ 13.2: Obsession with distance</span>

## 13　Binary Codes（第 13 章　二进制码）

我们已经为任何输入输出字母表的通用 channel 建立了 Shannon 的 noisy-channel coding theorem。coding theory 里有极大一部分注意力集中在输入为 binary 的 channel 这一特例上，第一个隐含的选择就是 binary symmetric channel。

给定 binary symmetric channel 时，一个 code 的最优 decoder 找出与 received vector（接收向量）最接近的 codeword——最近是指 Hamming distance（汉明距离）最近。两个 binary vectors 之间的 Hamming distance，就是两向量取值不同的坐标个数。若 noise 把我们从发送的 codeword $t$ 带到某个 received vector $r$，而 $r$ 离另一个 codeword 更近，则发生 decoding error。于是 codewords 之间的距离与 decoding error 的概率相关。

<span style="color:#7f8c8d">边注（原书页内例）：Hamming distance 例——$00001111$ 与 $11001101$ 之间的 Hamming distance 是 $3$。</span>

### 13.1 Distance properties of a code（码的距离性质）

一个 code 的 distance（距离）是其任意两个 codewords 之间最小的间隔。

<span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 13.1（例 13.1）</span>

$(7,4)$ Hamming code（p.8）的距离是 $d = 3$。它的所有 codeword 对至少相差 3 bits。它能纠正的最大错误数为 $t = 1$；一般来说，距离为 $d$ 的 code 是 $\lfloor (d-1)/2 \rfloor$-error-correcting（可纠 $\lfloor (d-1)/2 \rfloor$ 个错）的。

距离更精确的说法是 code 的 minimum distance（最小距离）。code 的 distance 常记为 $d$ 或 $d_{\min}$。

下面我们把注意力限制在 linear codes（线性码）上。在 linear code 中，所有 codewords 具有相同的距离性质，于是我们可以通过数「到全零 codeword 的距离」来概括该 code 各 codeword 之间的全部距离。

一个 code 的 weight enumerator function（重量枚举函数）$A(w)$，定义为该 code 中 weight（重量）为 $w$ 的 codewords 个数。weight enumerator function 也称为该 code 的 distance distribution（距离分布）。

<span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 13.2（例 13.2）</span>

$(7,4)$ Hamming code 与 dodecahedron code（十二面体码）的 weight enumerator function 分别见图 13.1 与图 13.2。

[Figure 13.1：左为 $(7,4)$ Hamming code 的图（graph），右为其 weight enumerator function 的柱状图，横轴 $w = 0\dots7$。原书该表为边注排版，此处按语义重建为表格。]

| $w$ | $A(w)$ |
|---|---|
| 0 | 1 |
| 3 | 7 |
| 4 | 7 |
| 7 | 1 |
| Total | 16 |

### 13.2 Obsession with distance（对距离的执念）

由于一个 code 能保证纠正的最大错误数 $t$ 与其距离 $d$ 由 $t = \lfloor (d-1)/2 \rfloor$ 相关（$d$ 为奇数时 $d = 2t+1$，$d$ 为偶数时 $d = 2t+2$），许多 coding theorist 把注意力放在 code 的 distance 上，为给定大小寻找 distance 尽可能大的 code。实用 coding theory 的很大一部分，集中在那些对 weight 不超过其 code 半距离 $t$ 的一切 error patterns 都给出最优 decoding 的 decoders 上。

<!-- ===== p219（原书 p207） ===== -->
<span style="color:#7f8c8d">书内 p207 ｜ 13.2: Obsession with distance</span>

[Figure 13.2：上为定义 $(30,11)$ dodecahedron code 的图（圆圈是 30 个被传输的 bits，三角形是 20 个 parity checks，其中一个是冗余的），中为其 weight enumerator function（实线），虚线给出所有同尺寸 generator matrix 的 random linear codes 的平均 weight enumerator function；下图为同一组函数的对数坐标图。原表为边注，按语义重建如下。]

| $w$ | $A(w)$ | $w$ | $A(w)$ |
|---|---|---|---|
| 0 | 1 | 13 | 180 |
| 5 | 12 | 14 | 240 |
| 8 | 30 | 15 | 272 |
| 9 | 20 | 16 | 345 |
| 10 | 72 | 17 | 300 |
| 11 | 120 | 18 | 200 |
| 12 | 100 | 19 | 120 |
| | | 20 | 36 |
| | | Total | 2048 |

<span style="color:#7f8c8d">表内校验：各项之和 $= 2048 = 2^{11}$，与 $(30,11)$ 码的 $2^{K}$ 个 codewords 相符；最小非零 weight 为 5，故 $d_{\min} = 5$、$t = 2$。</span>

bounded-distance decoder（有界距离译码器）是这样一种 decoder：若 received binary vector $r$ 到某个 codeword 的距离小于或等于 $t$，则返回该最近的 codeword；否则返回失败信息。

「超过 $t$ 个错误就不去尝试译码」的理由也许是：「我们不能保证纠正超过 $t$ 个错误，那就懒得试——谁会关心一个能纠正某些 weight 大于 $t$ 的 error pattern、却纠不了另一些的 decoder 呢？」这种失败主义态度是 worst-case-ism（最坏情形主义）的一例，那是一种流传甚广的精神疾患，本书意在治它。

事实是：bounded-distance decoders 达不到 binary symmetric channel 的 Shannon limit<sup>∗</sup>；只有那种常常纠正超过 $t$ 个错误的 decoder 才能达到。纠错码的最先进水平，其 decoders 的工作范围远远超出 code 的 minimum distance。

<span style="color:#7f8c8d">[脚注 ∗ 的正文未出现在本页文字层，无法复原其内容，此处不作补写。]</span>

#### Definitions of good and bad distance properties（「好」「坏」距离性质的定义）

给定一族 blocklength $N$ 递增、rate 趋于某个极限 $R \gt 0$ 的 codes，我们也许能把这族 code 归入下列类别之一——它们与前面（p.183）定义的 `good` / `bad` codes 诸类有些相似：

- 若 $d/N$ 趋于一个大于零的常数，则称一列 codes 具有「good」distance。
- 若 $d/N$ 趋于零，则称一列 codes 具有「bad」distance。
- 若 $d$ 趋于一个常数，则称一列 codes 具有「very bad」distance。

[Figure 13.3：一个 rate-$1/2$ low-density generator-matrix code（低密度生成矩阵码）的图。最右边 $M$ 个被传输的 bits 各连接到一个互不相同、单一的 parity constraint；最左边 $K$ 个被传输的 bits 各连接到少数几个 parity constraints。]

<span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 13.3（例 13.3）</span>

low-density generator-matrix code 是一种 linear code，其 $K \times N$ 的 generator matrix $G$ 每行只含少量（$d_0$ 个）1，与 $N$ 多大无关。这样的 code 的 minimum distance 至多为 $d_0$，故 low-density generator-matrix codes 具有「very bad」distance。

拥有大距离固然不是坏事，但我们后面会看到，为什么把重心放在 distance 上可能并不健康。

<!-- ===== p220（原书 p208） ===== -->
<span style="color:#7f8c8d">书内 p208 ｜ 13.3: Perfect codes</span>

[Figure 13.4：Hamming 空间的一部分被「以 codewords 为心的 $t$-球」完美填满的示意图（perfect code 的情形）。]

### 13.3 Perfect codes（完美码）

Hamming 空间中以点 $x$ 为中心的一个 $t$-sphere（$t$-球，或称半径为 $t$ 的球），是与 $x$ 的 Hamming distance 小于或等于 $t$ 的点的集合。

$(7,4)$ Hamming code 有一个漂亮的性质：若以它的 16 个 codewords 为心各放一个 1-球，这些球互不重叠地完美填满 Hamming 空间。正如第 1 章所见，每个长度 7 的 binary vector 到 Hamming code 的某个 codeword 的距离恰好不超过 $t = 1$。

<span style="color:#00838f">**定义**：若以某 code 的各 codewords 为心的 $t$-球集合互不重叠地填满 Hamming 空间，则该 code 是一个 perfect $t$-error-correcting code（完美 $t$ 纠错码）。（见图 13.4。）</span>

让我们回顾一下演员表。codewords 个数是 $S = 2^{K}$。整个 Hamming 空间的点数是 $2^{N}$。半径为 $t$ 的 Hamming 球的点数（体积）是

```math
\sum_{w=0}^{t} \binom{N}{w}. \qquad (13.1)
```

要使一个 code 在给定参数下是 perfect 的，我们要求 $S$ 乘以 $t$-球的点数等于 $2^{N}$：

```math
\text{for a perfect code:}\quad 2^{K} \sum_{w=0}^{t} \binom{N}{w} = 2^{N} \qquad (13.2)
```

或等价地

```math
\sum_{w=0}^{t} \binom{N}{w} = 2^{N-K}. \qquad (13.3)
```

对 perfect code 而言，一个球内的 noise vectors 数目必须等于可能的 syndromes（校验子）数目。$(7,4)$ Hamming code 满足这条「数字命理」（numerological）条件，因为

```math
1 + \binom{7}{1} = 2^{3}. \qquad (13.4)
```

<span style="color:#1e8449;">**[译注]** (13.1)–(13.4) 把「完美」这件事从几何图像压成一条整数方程，这条方程的威力在于它是**必要条件**：任何候选参数 $(N, K, t)$ 若不是整数解，就一定不存在 perfect code。抽掉它，你会以为「球填充」只是示意画法，实际上它是可判定的算术门槛。为什么 $(7,4)$ 能成而 $(15,11)$ 也能成？因为 Hamming 家族的参数是 $N = 2^{M}-1$、$K = N-M$、$t = 1$，代入 (13.3) 得 $1 + (2^{M}-1) = 2^{M}$，恒成立——这正是原文说 Hamming code 天然完美（$t=1$ 时球体积恰好等于 syndrome 空间的全部元素数）。而 (13.4) 的 $1 + 7 = 8 = 2^{3}$ 只是 $M = 3$ 的特例。反过来，为什么 $t \ge 2$ 时几乎无解？因为左边的 $\sum_{w\le t}\binom{N}{w}$ 随 $N$ 按 $N^{t}/t!$ 增长，右边的 $2^{N-K}$ 随 $N$ 指数增长，两者要在每个 $N$ 上恰好相等是极苛刻的整数巧合；书内 §13.3 后面（PDF p221，属下一块）会给出这条方程在 $t\ge2$ 时「几乎无解」的结论，只有 repetition codes 与 Golay 码例外。抽掉这条「整数方程即必要条件」的意识，系统会崩在哪？崩在搜索完美码的资源分配上：1950 年代大量人力在找 $t \ge 2$ 的二元完美码，直到 Tietäväinen (1973) 与 Zinoviev–Leontiev 用这条方程的推广（加 sphere packing 的界）证明「除 Hamming / repetition / Golay 外不存在」，搜索才算有了终点。落点：本页为书内 p208；Golay 码的同类校验见下一块（PDF p221，书内 p209，(13.5)：$1+23+253+1771 = 2048 = 2^{11}$，可用 Python 的 math.comb 复算）；离散侧工具是 6.042J 的 *Binomial coefficients* 与 *Pigeonhole*（(13.3) 的本质就是「点数必须能整除」，即一个 pigeonhole 计数）；线代侧对应 Strang 的「子空间维数与零空间维数之和为 $N$」——$2^{N-K}$ 恰是 syndrome 空间的元素个数，$K$ 是 code 的维数、$N-K$ 是校验子空间维数。</span>
