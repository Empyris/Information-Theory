# 第 13 章 Binary Codes 主体

> 源书：David J.C. MacKay, *Information Theory, Inference, and Learning Algorithms*（Cambridge University Press, 2003, Version 7.2）
>
> 本块 PDF p221-p240 = 书内 **p209-p228**（§13.3 Perfect codes → §13.4 Perfectness is unattainable → §13.5 Weight enumerator function of random linear codes → §13.6 Berlekamp's bats → §13.7 Concatenation of Hamming codes → §13.8 Distance isn't everything → §13.9 The union bound → §13.10 Dual codes → §13.11 Generalizing perfectness to other channels → §13.12 Summary → §13.13 Further exercises → §13.14 Solutions → About Chapter 14）
>
> **页码映射**：PDF p221 ↔ 书内 p209；p222 ↔ p210；p223 ↔ p211；p224 ↔ p212；p225 ↔ p213；p226 ↔ p214；p227 ↔ p215；p228 ↔ p216；p229 ↔ p217；p230 ↔ p218；p231 ↔ p219；p232 ↔ p220；p233 ↔ p221；p234 ↔ p222；p235 ↔ p223；p236 ↔ p224；p237 ↔ p225；p238 ↔ p226；p239 ↔ p227；p240 ↔ p228。即**书内页码 = PDF 页码 − 12**。
>
> <span style="color:#7f8c8d">术语约定：核心术语首现给 `English（中文）`，之后一律用 English 原词；术语体系按 MacKay 用法（codeword / weight / distance / syndrome / weight enumerator function / bounded-distance decoder / union bound / dual），不引入 Cover & Thomas 的命名。习题用 `[exercise]` 标记、题干保留英文原文；原书用 `▷` 前缀标识「书后附解答」的习题（答案在各章末尾的 Solutions 节），译文一并保留这个前缀。公式行内 `$...$`，块级三反引号 math 围栏，编号写在公式末尾的 `\qquad (n.m)` 里；原书插图一律以 `[Figure N：它演示的是什么]` 保留，矩阵按文字层逐位转写并附可复算校验。边注与图注用灰字 span。</span>

<!-- ===== p221（原书 p209） ===== -->
<span style="color:#7f8c8d">书内 p209 ｜ 13.3: Perfect codes</span>

[Figure 13.5：Hamming 空间**未**被「以 codewords 为心的 $t$-球」完美填满的示意图。灰色区域表示到任何 codeword 的 Hamming distance 都大于 $t$ 的点。原书图注特别提醒这是一张**会误导人的**图：对任何 $t$ 较大的高维 code，球与球之间的灰区几乎占据了整个 Hamming 空间。]

#### How happy we would be to use perfect codes（若能大量使用完美码该多好）

如果可选的 perfect codes 数量众多，且 blocklengths 与 rates 覆盖范围很宽，那么它们就是 Shannon 问题的完美解。举例来说，我们可以在噪声水平为 $f$ 的 binary symmetric channel 上通信：挑一个 perfect $t$-error-correcting code，取 blocklength 为 $N$、$t = f^{*} N$，其中 $f^{*} = f + \delta$，而 $N$ 与 $\delta$ 取得使「noise 翻转多于 $t$ 个 bits」的概率令人满意地小。

然而，perfect codes 几乎没有。仅有的非平凡 perfect binary codes 是：

1. **Hamming codes**，即 $t = 1$、blocklength $N = 2^{M}-1$ 的 perfect codes（下文给出定义）；Hamming code 的 rate 随 blocklength $N$ 增大而趋于 1；
2. **blocklength 为奇数的 repetition codes（重复码）**，即 $t = (N-1)/2$ 的 perfect codes；repetition codes 的 rate 以 $1/N$ 趋于零；
3. 一个非凡的 3-error-correcting code，blocklength $N = 23$、含 $2^{12}$ 个 codewords，称为 binary Golay code（二元 Golay 码）。[另一个 2-error-correcting、长度 $N = 11$、定义在三元字母表上的 Golay code，由一位名叫 Juhani Virtakallio 的芬兰足球彩票爱好者在 1947 年发现。]

没有别的 binary perfect codes 了。为什么 perfect codes 如此稀少？是因为像 Hamming code (13.4) 与 Golay code 的参数所满足的那种精确的「数字命理」巧合

```math
1 + \binom{23}{1} + \binom{23}{2} + \binom{23}{3} = 2^{11} \qquad (13.5)
```

都很罕见吗？是否存在大量「几乎完美」的 code，其 $t$-球填满几乎整个空间？

不存在。事实上，那种「以 codewords 为心的 Hamming 球几乎填满 Hamming 空间」的图景（图 13.5）是误导性的：对大多数 code，无论它们是 good codes 还是 bad codes，几乎整个 Hamming 空间都被 $t$-球之间的空隙占据（图 13.5 中灰色的部分）。

立好了这幅阴暗的图景，我们就花点时间把上面提到的那些 perfect codes 的性质补齐。

<!-- ===== p222（原书 p210） ===== -->
<span style="color:#7f8c8d">书内 p210 ｜ 13 — Binary Codes</span>

[Figure 13.6：三个 codewords 的重叠结构图。三个 codeword 分别为 $u_N$、$v_N$、$w_N$（加上全零 codeword 作为参照），图中各段以字母标出「两两重叠」的区域。原图纵轴是 $N$ 个坐标、横轴是三个 codeword，各段的边界归属只能靠图中的字母标注判断；文字层只给出字母 $u, v, w, x$ 与它们的组合关系（下一段正文已完整给出定义），此处不臆造图形细节。]

#### The Hamming codes（Hamming 码）

$(7,4)$ Hamming code 可以定义为这样的 linear code：其 $3 \times 7$ parity-check matrix 的各列包含全部 7 个（$= 2^{3}-1$）长度为 3 的非零向量。由于这 7 个向量各不相同，任何单 bit 翻转都产生一个不同的 syndrome，于是所有单 bit 错误都能被检测并纠正。

我们可以把带有 $M = 3$ 个 parity constraints 的这个 code 推广如下。Hamming codes 是单错误纠正码，由一个 parity-check constraints 的数目 $M$ 决定：blocklength $N = 2^{M}-1$；parity-check matrix 的各列包含全部 $N$ 个长度为 $M$ bits 的非零向量。

最初几个 Hamming codes 的 rate 如下：

| Checks $M$ | $(N,K)$ | $R = K/N$ | 说明 |
|---|---|---|---|
| 2 | $(3,1)$ | 1/3 | repetition code $R_3$ |
| 3 | $(7,4)$ | 4/7 | $(7,4)$ Hamming code |
| 4 | $(15,11)$ | 11/15 | |
| 5 | $(31,26)$ | 26/31 | |
| 6 | $(63,57)$ | 57/63 | |

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 13.4.[2, p.223]**</span> What is the probability of block error of the $(N,K)$ Hamming code to leading order, when the code is used for a binary symmetric channel with noise density $f$?

<span style="color:#7f8c8d">中文话题摘要：写出 $(N,K)$ Hamming code 在噪声密度 $f$ 下 block error 的首阶项——思路是「所有 $t = 1$ 能纠的错被纠掉，剩下的是两个 bit 同时错」，于是答案是一个组合系数乘以 $f^2$。</span>

### 13.4 Perfectness is unattainable – first proof（完美性不可达：第一个证明）

我们将用几种方式说明，有用的 perfect codes 并不存在（这里「有用」指「blocklength $N$ 大，且 rate 既不远于 0 也不远于 1」）。

Shannon 证明：给定任何噪声水平 $f$ 的 binary symmetric channel，都存在 blocklength $N$ 大、rate 可以任意接近 $C(f) = 1 - H_2(f)$、且能实现任意小错误概率的 codes。对大的 $N$，每块的错误数通常约为 $fN$，所以 Shannon 的这些 codes 是「almost-certainly-$fN$-error-correcting」（几乎必然可纠 $fN$ 个错）的 codes。

让我们取噪声 channel 的一个特例，$f \in (1/3, 1/2)$。我们能找到一个大的、$fN$-error-correcting 的 perfect code 吗？好吧，假定已经找到了这样的 code，只考察它其中的三个 codewords。（记住这个 code 的 rate 应是 $R \simeq 1 - H_2(f)$，故它应有极大量的 codewords，数目为 $2^{NR}$。）不失一般性，我们令其中一个 codeword 为全零 codeword，并按图 13.6 所示定义另两个 codeword 与它的重叠。第二个 codeword 在比例为 $u+v$ 的坐标上与第一个不同；第三个 codeword 在比例为 $v+w$ 的坐标上与第一个不同、在比例为 $u+w$ 的坐标上与第二个不同。有比例为 $x$ 的坐标在三个 codewords 中取值全为零。现在，若该 code 是 $fN$-error-correcting 的，其 minimum distance 必须大于
<!-- ===== p223（原书 p211） ===== -->
<span style="color:#7f8c8d">书内 p211 ｜ 13.5: Weight enumerator function of random linear codes</span>

$2fN$，于是

```math
u + v \gt 2f, \quad v + w \gt 2f, \quad \text{and} \quad u + w \gt 2f. \qquad (13.6)
```

把这三个不等式相加再除以二，得

```math
u + v + w \gt 3f. \qquad (13.7)
```

于是若 $f \gt 1/3$，就能推出 $u + v + w \gt 1$，从而 $x \lt 0$，这不可能。这样的 code 不可能存在。所以这个 code 连三个 codewords 都不能有，更不用说 $2^{NR}$ 个。

我们的结论是：Shannon 证明了存在大量能在 $f \gt 1/3$ 的 binary symmetric channel 上通信的 codes，而能这么做的 perfect codes 没有任何一个。

下面我们研究一个更一般的论证，它表明：对一般 rates（除 0 与 1 之外），不存在大的 perfect linear codes。做法是先求出一个 random linear code 的典型距离。

### 13.5 Weight enumerator function of random linear codes（随机线性码的重量枚举函数）

想象这样造一个 code：随机选取 $M \times N$ parity-check matrix $H$ 中的 binary entries。我们该期望什么样的 weight enumerator function？

某一个以 $H$ 为 parity-check matrix 的 code 的 weight enumerator $A(w)_H$，是 weight 为 $w$ 的 codewords 个数，可写成

```math
A(w)_H = \sum_{x:\,|x| = w} \left[ Hx = 0 \right], \qquad (13.8)
```

其中求和遍历一切 weight 为 $w$ 的向量 $x$，而 truth function（真值函数）$[Hx = 0]$ 在 $Hx = 0$ 时等于 $1$、否则等于 $0$。

我们可以求出 $A(w)$ 的期望值

```math
\langle A(w) \rangle = \sum_{H} P(H) A(w)_H \qquad (13.9)
```

```math
= \sum_{x:\,|x|=w} \sum_{H} P(H) \left[ Hx = 0 \right], \qquad (13.10)
```

做法是计算「某个 weight 为 $w \gt 0$ 的词是该 code 的 codeword」这一概率（在我们这个 ensemble 的全部 binary linear codes 上取平均）。由对称性，这个概率只依赖词的 weight $w$，不依赖词的具体样子。整个 syndrome $Hx$ 为零的概率，可以由 syndrome 中 $M$ 个 bits 各自为零的概率相乘得到。syndrome 的每一位 $z_m$ 是 $w$ 个随机 bits 的和（模 2），故 $z_m = 0$ 的概率是 $1/2$。于是 $Hx = 0$ 的概率是

```math
\sum_{H} P(H) \left[ Hx = 0 \right] = (1/2)^{M} = 2^{-M}, \qquad (13.11)
```

与 $w$ 无关。

weight 为 $w$ 的词的期望个数 (13.10)，就是遍历所有 weight 为 $w$ 的词、把每个词成为 codeword 的概率加起来。weight 为 $w$ 的词有 $\binom{N}{w}$ 个，于是

```math
\langle A(w) \rangle = \binom{N}{w} 2^{-M} \quad \text{for any } w \gt 0. \qquad (13.12)
```

<span style="color:#1e8449;">**[译注]** (13.11)–(13.12) 这一步值得停下来问一句：为什么「某个 weight 为 $w$ 的词成为 codeword」的概率恰好是 $2^{-M}$，与 $w$ 无关？机制是两件事叠起来的——① $H$ 的每个 entry 独立且等概率取 0/1，故 syndrome 的第 $m$ 位 $z_m$ 是 $w$ 个独立随机 bits 的模 2 和，它取 0 的概率恰为 $1/2$；② 不同 $m$ 之间互相独立，于是 $M$ 位同时为 0 的概率是 $(1/2)^{M}$。第二步才是承重的：抽掉「行与行之间的独立性」，比如用循环码那种「下一行是上一行的循环移位」，诸 $z_m$ 就高度相关，$(1/2)^{M}$ 立刻不成立，期望公式 (13.12)、进而 Gilbert–Varshamov 距离 (13.15) 的整个推导都站不住。换句话说，$d_{\mathrm{GV}}$ 不是「任何线性码」的性质，而是**均匀随机 ensemble 的平均性质**，这也正是原文反复强调 averaging over our ensemble 的原因。可复算的验证：取 $M = 3$、$N = 6$、$w = 2$，则 $\langle A(2)\rangle = \binom{6}{2}2^{-3} = 15/8 = 1.875$，而 Hamming 空间里 weight 为 2 的词共有 15 个，即平均每个这样的词有 $1/8$ 的机会落进 code。落点：本页为书内 p211；(13.13)–(13.14) 的 $H_2$ 近似与 $d_{\mathrm{GV}}$ 定义在书内 p212；同款 ensemble 计算见 van Lint 的 *Introduction to Coding Theory* 第 1 章（二手，可对照）；离散侧挂 6.042J 的 *Independence* 与 *Linearity of expectation*（指示变量求和是 (13.9)→(13.10) 的唯一技巧）；工程侧的现实对应是 §12.2 那个 `Rand8[256]` 伪随机置换表——hash function 之所以要用它打散，就是为了让「独立性假设」近似成立。</span>

[Figure 13.7：一个随机的 binary parity-check matrix（随机二元校验矩阵）的排印示意，行数为 $M$、列数为 $N$。原书在本页只给出这个矩阵的排版图，用作 (13.8) 中 $H$ 的具体形象；矩阵中每一位的具体取值是「随机」的示例，其数字在文字层与正文的数字（如 $2^{M}$ 的指数）混排、行对齐不稳定，逐位取值无法可靠复原，故此处不转写，只保留其结构（$M$ 行 $N$ 列、每个 entry 取 0 或 1、行数 $M$ 即 syndrome 方程的条数）。]

<!-- ===== p224（原书 p212） ===== -->
<span style="color:#7f8c8d">书内 p212 ｜ 13 — Binary Codes</span>

对大的 $N$，可用 $\log \binom{N}{w} \simeq N H_2(w/N)$ 与 $R \simeq 1 - M/N$ 写出

```math
\log_2 \langle A(w) \rangle \simeq N H_2(w/N) - M \qquad (13.13)
```

```math
\simeq N\left[ H_2(w/N) - (1 - R) \right] \quad \text{for any } w \gt 0. \qquad (13.14)
```

作为一个具体例子，图 13.8 给出了 $N = 540$、$M = 360$ 的 rate-$1/3$ random linear code 的期望 weight enumerator function。

[Figure 13.8：$N = 540$、$M = 360$ 的 random linear code 的期望 weight enumerator function $\langle A(w) \rangle$，横轴 $w = 0\dots540$，纵轴 $0$ 到约 $6\times 10^{52}$；下图是 $\langle A(w) \rangle$ 的对数坐标图，纵轴自 $10^{-120}$ 到 $10^{60}$。两图共用同一组数据，对数图把 $w \approx 360$ 附近的指数交叉点显出来。]

#### Gilbert–Varshamov distance（Gilbert–Varshamov 距离）

对那些使 $H_2(w/N) \lt (1-R)$ 的 weights，$A(w)$ 的期望小于 $1$；对那些使 $H_2(w/N) \gt (1-R)$ 的 weights，期望大于 $1$。于是我们预期：对大的 $N$，random linear code 的 minimum distance 会接近由下式定义的 $d_{\mathrm{GV}}$：

```math
H_2(d_{\mathrm{GV}}/N) = (1 - R). \qquad (13.15)
```

<span style="color:#00838f">**定义**：这个距离 $d_{\mathrm{GV}} \equiv N H_2^{-1}(1-R)$，称为 rate $R$、blocklength $N$ 下的 Gilbert–Varshamov distance。</span>

Gilbert–Varshamov conjecture（Gilbert–Varshamov 猜想）被广泛相信，它断言：（对大的 $N$）不可能造出 minimum distance 显著大于 $d_{\mathrm{GV}}$ 的 binary codes。

<span style="color:#00838f">**定义**：Gilbert–Varshamov rate（$R_{\mathrm{GV}}$）是在假定 Gilbert–Varshamov 猜想成立的前提下，能用一个 bounded-distance decoder（按 p.207 的定义）可靠通信的最高 rate。</span>

#### Why sphere-packing is a bad perspective, and an obsession with distance is inappropriate（为什么「球填充」是个坏视角，而对距离的执念并不恰当）

若使用 bounded-distance decoder，可容忍的最大噪声水平会使比例为 $f_{\mathrm{bd}} = \tfrac{1}{2} d_{\min}/N$ 的 bits 翻转。于是假定 $d_{\min}$ 等于 Gilbert 距离 $d_{\mathrm{GV}}$ (13.15)，我们有

```math
H_2(2 f_{\mathrm{bd}}) = (1 - R_{\mathrm{GV}}), \qquad (13.16)
```

```math
R_{\mathrm{GV}} = 1 - H_2(2 f_{\mathrm{bd}}). \qquad (13.17)
```

现在到了关键处：Shannon 说什么是可达的？他说通信的最大可能 rate 是 capacity，

```math
C = 1 - H_2(f). \qquad (13.18)
```

于是对给定 rate $R$，按 Shannon 的说法，可容忍的最大噪声水平由

```math
H_2(f) = (1 - R) \qquad (13.19)
```

给出。我们的结论是：设想已选好一个 rate 为 $R$ 的 good code；方程 (13.16) 与 (13.19) 分别定义了 bounded-distance decoder 可容忍的最大噪声 $f_{\mathrm{bd}}$、以及 Shannon 的 decoder 可容忍的最大噪声 $f$。于是

```math
f_{\mathrm{bd}} = f/2. \qquad (13.20)
```

**bounded-distance decoders 永远只能应付 Shannon 证明可容忍的噪声水平的一半！**

[Figure 13.9：Shannon 的 channel capacity $C$ 与 Gilbert rate $R_{\mathrm{GV}}$ 的对照图——后者是使用 bounded-distance decoder 时可达到的最高通信 rate，作为噪声水平 $f$ 的函数，横轴 $f$ 自 $0$ 到 $0.5$、纵轴自 $0$ 到 $1$。原书图注：对任何给定 rate $R$，Shannon 可容忍的最大噪声水平，是一个使用 bounded-distance decoder 的「worst-case-ist」可容忍最大噪声水平的两倍。图中两条曲线的具体形状由 $H_2$ 给出，$C$ 恒为 $1-H_2(f)$、$R_{\mathrm{GV}}$ 为 $1-H_2(2f)$。]

这与 perfect codes 有什么关系？一个 code 是 perfect 的，若其 codewords 周围的 $t$-球互不重叠地填满 Hamming 空间。
<!-- ===== p225（原书 p213） ===== -->
<span style="color:#7f8c8d">书内 p213 ｜ 13.6: Berlekamp's bats</span>

但当用典型的 random linear code 在接近 Shannon limit 的 binary symmetric channel 上通信时，典型被翻转的 bits 数是 $fN$，而 codewords 之间的 minimum distance 也是 $fN$、或者略大一点（如果我们略低于 Shannon limit 的话）。于是在 codewords 周围那些 $fN$-球彼此重叠到这种程度：每个球几乎**包含**它最近邻的球心！

这种重叠之所以不致命，是因为在高维空间里，与重叠相关的那部分体积（图 13.10 中阴影所示）只占任一球体积的极小部分，于是落进该区域的概率极小。

[Figure 13.10：两个重叠的球，其半径几乎等于两球心之间的距离。阴影部分是重叠区；原书用这个图说明：高维时重叠区的体积相对于整个球的体积趋于零，因此「球重叠」并不意味着译码会错。]

这个故事的寓意是：worst-case-ism 可能对你不利，它把你容忍噪声的能力砍掉一半。你必须能在**远超** code 的 minimum distance 的地方继续译码，才能抵达 Shannon limit！

尽管如此，code 的 minimum distance 在实践中仍有意义，因为在某些条件下，minimum distance 主导着一个 code 所犯的错误。

<span style="color:#1e8449;">**[译注]** (13.20) 那句 $f_{\mathrm{bd}} = f/2$ 是全章最硬的一个定量结论，但它的论证方式容易被误读成「高维球重叠所以算错了」，实际上关键恰恰相反：球**确实**重叠，而重叠不致命。把机制拆开：两个半径 $r \approx d_{\min}/2$ 的球，球心距 $d \approx 2r$；在 $N$ 维里，两个球的交集体积与球体积之比随 $N$ 增大而指数衰减——可以用「球体积集中在赤道附近一层薄壳」这条几何事实直接看出（球面上几乎所有的点都在赤道附近，故两球只在极扁的一片里相交）。所以「$fN$-球互相重叠」在 $N$ 大时并不带来 $fN$ 量级的译码错误。抽掉这条几何事实，系统会崩在哪？崩在 **decoder 的设计哲学**：若你以为「球重叠 ⇒ 不可纠」，就会退到 bounded-distance decoder，于是把可容忍噪声砍半（$f_{\mathrm{bd}} = f/2$），在同样 rate 下白白损失一半的噪声余量；而现代 LDPC / turbo 的 message-passing decoder 之所以能做到 $f \to C$ 附近，正是因为它压根不检查「$r$ 是否在某个 $t$-球内」，而是对每个 bit 做后验边缘化。可复算的验证：取 $N = 100$ 与 $r = 40$，用 $H_2$ 近似估 $\log_2(\text{球体积}) = N H_2(r/N) = 100 H_2(0.4) \approx 97.1$ bits，而 $\log_2 2^{N} = 100$ bits，即球体积占全空间的 $2^{-3}$ 左右——半径 40 的球在 100 维里还只占 1/8；随 $N$ 增大这个比例继续指数下降。落点：本页为书内 p213；定量对照见上一块 §13.5 的 (13.16)–(13.20)；几何侧挂 Thomson 实分析里「$\mathbb{R}^N$ 单位球体积随 $N$ 趋于零」的计算（$\pi^{N/2}/\Gamma(N/2+1)$），它正是「高维球几乎不含体积」的另一副面孔；离散侧的组合计数 $\binom{N}{w}$ 与 $H_2$ 的换算是 6.042J 的 *Binomial coefficients / Entropy of distributions* 一节。</span>

### 13.6 Berlekamp's bats（Berlekamp 的蝙蝠）

一只瞎眼的蝙蝠住在洞里。它绕着洞心飞——洞心对应一个 codeword——它与洞心的典型距离由一个 friskiness parameter（活跃度参数）$f$ 控制。（蝙蝠相对洞心的位移对应 noise vector。）洞的边界由朝洞心伸出的 stalactites（钟乳石）构成（图 13.11）。每根钟乳石都类比于「本 codeword 与另一个 codeword 之间的边界」。钟乳石就像图 13.10 中的阴影区，只是形状被重新画过，以传达「它是一个体积极小的区域」这个意思。

decoding errors 对应蝙蝠的预定轨迹穿进某根钟乳石内部。与不同距离处的钟乳石相撞都是可能的。

若 friskiness 非常小，蝙蝠通常离洞心很近；相撞会很少，而且一旦发生，通常是撞上尖端离中心点最近的那些钟乳石。类似地，在低噪声条件下 decoding errors 会很少，且典型地涉及低 weight 的 codewords。在低噪声条件下，code 的 minimum distance 与那（极小的）错误概率相关。

[Figure 13.11：Berlekamp 对 Hamming 空间「某个 codeword 附近」的示意画法。锯齿状实线围住「以该 codeword 为最近」的全部点；以该 codeword 为心的 $t$-球只占这块空间的一小部分。原书中锯齿线各峰到中心的距离不一，代表不同 weight 的相邻 codewords；各峰的具体远近归属无法从文字层复原，故不臆造具体距离数值。]

<!-- ===== p226（原书 p214） ===== -->
<span style="color:#7f8c8d">书内 p214 ｜ 13.7: Concatenation of Hamming codes</span>

若 friskiness 更高，蝙蝠就常常飞出最长钟乳石所在的那个安全距离 $t$ 之外，但它最常撞上的却是更远处的钟乳石，因为它们数量更多。处在 minimum distance 上的钟乳石只有极少数，所以它们相对不太可能导致错误。类似地，真实纠错码中的错误取决于 weight enumerator function 的性质。

在 friskiness 极高时，蝙蝠总是离洞心很远，几乎全部的相撞都是与远处钟乳石的接触。在这种条件下，蝙蝠的碰撞频率与「从中心到最近一根钟乳石的距离」毫无关系。

<span style="color:#1e8449;">**[译注]** Berlekamp 这个比喻值得当成一条**计算口径**记下来，而不只是修辞。它说的是：错误概率是 $\sum_{w} A(w) \cdot P(w\text{-weight 的 noise 把接收点推过边界})$——真正决定错误的量是**整条** weight enumerator function（或者说距离谱），不是它的第一个非零项。抽掉这条认识，系统会崩在哪？崩在**码的选型评估**：只看 $d_{\min}$ 会得出「低密度生成矩阵码（very bad distance）不可用」的错误结论，而 §13.7 紧接着就用 concatenated Hamming codes 演示了反例：$d = 3^{C}$ 而 $N$ 增长得更快（$d/N \to 0$，属 `bad` distance），可它在 $f = 0.0588$ 的 binary symmetric channel 上 bit error 概率能降到零——是 `good` code family。落点：本页为书内 p214；反例在紧接着的 §13.7（书内 p214–215，Figure 13.12–13.14）；量化工具是上一块的 (13.13)–(13.14) $\langle A(w)\rangle = \binom{N}{w} 2^{-M}$；离散侧的求和技巧（按 weight 分组求和、把组合数换成指数）是 6.042J 的 *Sums and asymptotics* 与 *Stirling / 二项式估计* 一节。再把「钟乳石高度」换成可算的量：错误概率的求和 $\sum_{w} A(w)[\beta(f)]^{w}$ 里，$A(w)$ 与 $[\beta(f)]^{w}$ 一个随 $w$ 上升一个随 $w$ 下降，两者相乘因而有一个鞍点（saddle point），这个鞍点所在的 $w^{*}$ 就是「最典型的致错重量」——它一般既不是 $d_{\min}$，也不是 $N/2$。可复算的验证：取 random linear code 的 $\langle A(w)
可复算的验证：取 random linear code 的 $\langle A(w)\rangle = \binom{N}{w}2^{-M}$，$N = 540$、$M = 360$（书内 p212 的 Figure 13.8 参数）、$f = 0.05$，则 $\beta(f) = 2\sqrt{0.05 \times 0.95} \approx 0.436$、$\log_2\beta \approx -1.198$；对 $\log_2 A(w) + w\log_2\beta$ 求导得鞍点 $w^{*} = N\beta/(1+\beta) \approx 540 \times 0.436/1.436 \approx 164$，而该 ensemble 的 Gilbert–Varshamov 距离满足 $H_2(d_{\mathrm{GV}}/N) = 1-R = 2/3$，即 $d_{\mathrm{GV}}/N \approx 0.174$、$d_{\mathrm{GV}} \approx 94$。于是最致错的重量约为最小距离的 $1.75$ 倍——**只看 $d_{\min}$ 会低估错误概率**。可复算的第二项检查：$w = 164$ 时 $540 H_2(164/540) - 360 + 164\log_2 0.436 \approx -78 \lt 0$，故该 $f$ 下并集界给出的上界仍远小于 $1$（低噪声区间的典型行为）。

### 13.7 Concatenation of Hamming codes（Hamming 码的级联）

多玩一下 Hamming 码的 concatenation（级联）是有教益的——这个概念我们第一次在图 11.6 遇到过——因为我们会由此获得对 good codes 这个概念、以及 code 的 minimum distance 是否相干这一问题的洞见。

我们可以通过在 binary symmetric channel 上依次用若干个 Hamming codes 编码，为噪声密度 $f$ 的该 channel 造一个 concatenated code（级联码）。

下表复述 Hamming codes 的关键性质，以 constraints 的数目 $M$ 为索引。所有 Hamming codes 的 minimum distance 都是 $d = 3$，且能纠正 $N$ 中的 1 个错误。

| 量 | 表达式 |
|---|---|
| blocklength | $N = 2^{M}-1$ |
| number of source bits | $K = N - M$ |
| probability of block error to leading order | $p_B = \frac{3}{N}\binom{N}{2} f^{2}$ |

[Figure 13.12：concatenated Hamming code 的 rate $R$ 随 concatenations 数目 $C$ 变化的曲线，横轴 $C = 0\dots12$、纵轴 $R = 0\dots1$；曲线随 $C$ 增大下降并趋于约 $0.093$ 的水平渐近线。]

若我们通过级联一串 $M$ 递增的 Hamming codes 来造一个 product code（乘积码），我们可以这样选取那些参数 $\{M_c\}_{c=1}^{C}$，使 product code 的 rate

```math
R_C = \prod_{c=1}^{C} \frac{N_c - M_c}{N_c} \qquad (13.21)
```

随 $C$ 增大而趋于一个非零极限。举例来说，若取 $M_1 = 2$、$M_2 = 3$、$M_3 = 4$，等等，则渐近 rate 是 $0.093$（图 13.12）。

blocklength $N$ 是 $C$ 的快速增长函数，所以这些 code 有些不实用。这些 code 的又一个弱点是 minimum distance 不太好（图 13.13）。每个组成用的

[Figure 13.13：concatenated Hamming code 的 blocklength $N_C$（上曲线）与 minimum distance $d_C$（下曲线）随 concatenations 数目 $C$ 变化的图，横轴 $C = 0\dots12$，纵轴为对数尺度（$1$ 到 $10^{25}$）。]

Hamming code 的 minimum distance 都是 3，故第 $C$ 次乘积的 minimum distance 是 $3^{C}$。blocklength $N$ 增长得比 $3^{C}$ 快，于是 $d/N$ 随 $C$ 增大趋于零。对照之下，对典型的 random codes，$d/N$ 趋于一个常数，满足 $H_2(d/N) = 1-R$。因此 concatenated Hamming codes 具有「bad」distance。

尽管这样，结果却是：这一简单的 code 序列对某些 channel 给出 good codes——但不是很好的 codes（回顾 §11.4 关于 `good` 与 `very good` 术语的定义）。我们不去证明这个结果，而只用数值方式探讨它。

图 13.14 给出 concatenated codes 的 bit error probability $p_b$，其中假定各组成 code 按 §11.4 描述的方式依次译码。[这种一次只译一个 code 的译码是次优的，我们在那里已经看到。] 横轴是各 code 的 rate。随着 concatenations 数目增大，rate 降到 $0.093$，错误概率趋于零。图中假定的 channel 是

<!-- ===== p227（原书 p215） ===== -->
<span style="color:#7f8c8d">书内 p215 ｜ 13.8: Distance isn't everything</span>

$f = 0.0588$ 的 binary symmetric channel。这是用这个 concatenated code 所能容忍的最高噪声水平。

[Figure 13.14：concatenated Hamming codes 的 bit error probability 对 rate $R$ 的图，用于 $f = 0.0588$ 的 binary symmetric channel；纵轴 $10^{-14}$ 到 $1$（对数），横轴 $R = 0\dots1$；各点旁标的 blocklength 依次为 $N = 3, 21, 315, 61525, 10^{13}$；实线是该 channel 的 Shannon limit。bit error probability 趋于零而 rate 趋于 $0.093$，故 concatenated Hamming codes 是一个 `good` code family。]

这个故事带来的 take-home message（要带走的话）是：**distance isn't everything**（距离不是一切）。code 的 minimum distance 虽被 coding theorist 广泛膜拜，但对 Shannon 的使命（在有噪 channel 上实现可靠通信）并不具有根本的重要性。

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**▷ Exercise 13.5.[3]**</span> Prove that there exist families of codes with 'bad' distance that are 'very good' codes.

<span style="color:#7f8c8d">中文话题摘要：构造一族 `bad` distance 却是 `very good` 的 code——级联 Hamming 码就是现成例子，题目要你把它写成一般构造并证明 $P_e \to 0$、$d/N \to 0$ 可同时成立。</span>

### 13.8 Distance isn't everything（距离不是一切）

让我们对 minimum distance 的影响取得定量感觉，就 binary symmetric channel 这一特例来做。

#### The error probability associated with one low-weight codeword（与单个低 weight codeword 相关的错误概率）

设一个 binary code 的 blocklength 为 $N$，只有两个 codewords，二者在 $d$ 个位置上不同。为简单起见，设 $d$ 为偶数。若这个 code 用在噪声水平 $f$ 的 binary symmetric channel 上，错误概率是多少？

bit flips 只在两个 codewords 不同的地方才有关系。错误概率由「这 $d$ 个 bits 中有 $d/2$ 个被翻转」的概率主导。其余 bits 怎样都无关，因为 optimal decoder 忽略它们。

```math
P(\text{block error}) \simeq \binom{d}{d/2} f^{d/2} (1-f)^{d/2}. \qquad (13.22)
```

与单个 weight 为 $d$ 的 codeword 相关的这个错误概率画在图 13.15 里。利用二项式系数的近似 (1.16)，

[Figure 13.15：与单个 weight 为 $d$ 的 codeword 相关的错误概率 $\binom{d}{d/2} f^{d/2}(1-f)^{d/2}$，作为 $f$ 的函数；纵轴对数（$10^{-20}$ 到 $1$），横轴 $f = 0.0001\dots0.1$；各曲线标 $d = 10, 20, 30, 40, 50, 60$。]

我们可以进一步近似

```math
P(\text{block error}) \simeq \left[ 2 f^{1/2} (1-f)^{1/2} \right]^{d} \qquad (13.23)
```

```math
\equiv \left[ \beta(f) \right]^{d}, \qquad (13.24)
```

其中 $\beta(f) = 2 f^{1/2}(1-f)^{1/2}$ 称为该 channel 的 Bhattacharyya parameter（Bhattacharyya 参数）。
<!-- ===== p228（原书 p216） ===== -->
<span style="color:#7f8c8d">书内 p216 ｜ 13.9: The union bound ｜ 13.10: Dual codes</span>

现在考虑一个距离为 $d$ 的一般 linear code。它的 block error probability 必定至少为 $\binom{d}{d/2} f^{d/2}(1-f)^{d/2}$，与 code 的 blocklength $N$ 无关。由于这一点，一列 blocklength $N$ 递增而距离固定为 $d$（即具有「very bad」distance）的 codes，在任何 binary symmetric channel 上都不可能使 block error probability 趋于零。因此，如果我们感兴趣的是造出具有极小极小错误概率的顶级纠错码，我们或许会避开 bad distance 的 code。不过，从实用角度出发，我们应该更仔细地看图 13.15。在第 1 章里我们论证过，disk drive 用的 code 需要小于约 $10^{-18}$ 的错误概率。若 disk drive 的原始错误概率约为 $0.001$，则与距离 $d = 20$ 的单个 codeword 相关的错误概率小于 $10^{-24}$。若 disk drive 的原始错误概率约为 $0.01$，则与距离 $d = 30$ 的单个 codeword 相关的错误概率小于 $10^{-20}$。因此，就实用而言，一个 code 并不必须具有好的 distance。举例来说，blocklength 为 10 000、已知含许多 weight 为 32 的 codewords 的 codes，仍然能以极小的错误概率纠正 weight 为 320 的错误。

我不希望你因此以为我在推荐使用 bad distance 的 codes；在第 47 章我们将讨论 low-density parity-check codes（低密度校验码），那是我最喜欢的 codes，它既有出色的性能又有好的 distance。

### 13.9 The union bound（并集界）

code 在 binary symmetric channel 上的错误概率，可以用「与单个 codeword 相关的错误概率」(13.24) 的适当倍数相加，借助其 weight enumerator function 来界住：

```math
P(\text{block error}) \le \sum_{w \gt 0} A(w) \left[ \beta(f) \right]^{w}. \qquad (13.25)
```

<span style="color:#1e8449;">**[译注]** union bound 在这里的用法要说清边界，否则很容易把它当成精确等式。它计算的是「$r$ 落进**任一**其他 codeword 的译码区」这一并集的概率，做法是把各个别事件的概率直接相加，于是把「同一个 noise 向量同时接近两个以上 codeword」的情形**重复计入**了。为什么它在低噪声 $f$ 下准？因为 (13.24) 里每项按 $[\beta(f)]^{w}$ 指数衰减，$f$ 很小时 $w$ 越大项越小，求和被少数最小 weight 的 codewords 主导，而这些事件几乎互斥（一个噪声向量很难同时把接收点推到两个相距 $d_{\min}$ 的 codeword 附近），故并集界近似取等。高噪声时恰恰相反：$f \to 1/2$ 时 $\beta(f) \to \sqrt{2}/2 \lt 1$ 但衰减极慢，大量中等 weight 项一起贡献，重数效应让上界远离真值。抽掉这条边界认识会崩在**可达 rate 的解读**上：Exercise 13.6 用 (13.25) 当等式解出的 $R_{\mathrm{UB}}(f)$ 只是一个「穷人版」估计，若把它当成 capacity 的精确值，就会误判某个 code family 已到极限。落点：本页为书内 p216 的 (13.25)；Exercise 13.6 紧随其后；下一章（Ch.14，书内 p229 起）正是把这个界严格化为 noisy-channel coding theorem 的证明——那里靠的是「typical noise vector 的个数」而不是「所有 error pattern 的并集」；离散侧的一般并集界写法见 6.042J 的 *Probability: union bound*。</span>

这个不等式是 union bound（并集界）的一个例子；它在低噪声水平 $f$ 下准确，在高噪声水平下不准确，因为当错误同时与多于一个 codeword 混淆时，它把那些贡献重复计入了。

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**▷ Exercise 13.6.[3]**</span> Poor man's noisy-channel coding theorem. Pretending that the union bound (13.25) is accurate, and using the average weight enumerator function of a random linear code (13.14) (section 13.5) as $A(w)$, estimate the maximum rate $R_{\mathrm{UB}}(f)$ at which one can communicate over a binary symmetric channel. Or, to look at it more positively, using the union bound (13.25) as an inequality, show that communication at rates up to $R_{\mathrm{UB}}(f)$ is possible over the binary symmetric channel.

<span style="color:#7f8c8d">中文话题摘要：「穷人版」noisy-channel coding theorem——把并集界当等式，代入随机线性码的平均 weight enumerator，用 saddle-point（鞍点）法估出可达 rate $R_{\mathrm{UB}}(f)$。</span>

在下一章中，我们将通过分析一个 binary linear code 用 syndrome decoding 时的错误概率、并使用 union bound，来证明 Shannon 的 noisy-channel coding theorem（针对 symmetric binary channels），从而证明存在非常好的 linear codes。

### 13.10 Dual codes（对偶码）

一个在 coding theory 中有相当重要性、尽管本书不会立刻用到的概念，是线性纠错码的 dual（对偶）这一想法。

一个 $(N,K)$ linear error-correcting code 可以看作由 $K$ 个独立 basis codewords 的一切组合相加所生成的 $2^{K}$ 个 codewords 之集合。该 code 的 generator matrix 由这 $K$ 个 basis codewords 组成，习惯上写成行向量。例如，$(7,4)$ Hamming code 的 generator matrix（取自 p.10）是

```math
G = \begin{pmatrix}
1 & 0 & 0 & 0 & 1 & 0 & 1 \\
0 & 1 & 0 & 0 & 1 & 1 & 0 \\
0 & 0 & 1 & 0 & 1 & 1 & 1 \\
0 & 0 & 0 & 1 & 0 & 1 & 1
\end{pmatrix} \qquad (13.26)
```

它的十六个 codewords 列在表 1.14（p.9）中。这个 code 的 codewords 是四个向量 $[1\ 0\ 0\ 0\ 1\ 0\ 1]$、$[0\ 1\ 0\ 0\ 1\ 1\ 0]$、$[0\ 0\ 1\ 0\ 1\ 1\ 1]$、$[0\ 0\ 0\ 1\ 0\ 1\ 1]$ 的线性组合。

一个 $(N,K)$ code 也可以用 $M \times N$ 的 parity-check matrix（其中 $M = N-K$）描述，即满足

```math
Ht = 0 \qquad (13.27)
```

的向量 $\{t\}$ 的集合。

<!-- ===== p229（原书 p217） ===== -->
<span style="color:#7f8c8d">书内 p217 ｜ 13.10: Dual codes</span>

看这个方程的一种方式是：$H$ 的每一行都规定了一个向量，而若 $t$ 是 codeword，它就必须与该向量正交。

<span style="color:#1e8449;">**[译注]**</span> **dual code 不是编码理论的额外工具，而是 Strang 那四个子空间换了一身衣服：$C=\operatorname{row}G$，$C^{\perp}=\operatorname{row}H$**

看清楚维数就够了：$C$ 由 $K$ 个 basis codewords 张成（$\dim C=K$），$C^\perp$ 由 $H$ 的 $M$ 行张成（$\dim C^\perp=M$），而 $K+M=N$ 且 $C\cap C^\perp=\{0\}$（若 $t$ 与自己正交则 $t\cdot t=0$，在 $\mathbb{F}_2$ 上意味着 $t=0$）。于是 $\mathbb{F}_2^N=C\oplus C^\perp$——这就是 $\dim\ker A+\dim\operatorname{row}A=n$ 与 $N(A)^\perp=\operatorname{row}A$ 的同一张图，只是把 $A$ 换成了 $H$："把 generator matrix 与 parity-check matrix 互换"这件事，等价于在图上把两个子空间对调。

抽掉这层理解，会以为 dual 是编码理论独有的构造；实际上它的全部用处来自**它把「码」与「约束」拆成两条正交的轴**：$C$ 内的向量彼此差异大（给距离），$C^\perp$ 内的向量给出可测量的约束（syndrome $z=Hr$ 就是 $r$ 在 $C^\perp$ 那组基上的坐标）。§1.2 的 syndrome 解码之所以只要 8 项查表，正是因为 $C^\perp$ 只有 3 维。

数字：Hamming(7,4) 的 $C^\perp$ 是 $(7,3)$ simplex code，8 个码字里除零向量外重量**全为 4**——它的 weight enumerator 是 $A(w)=[1,0,0,0,7,0,0,0]$，与 $C$ 的 $[1,0,0,7,7,7,0,1]$ 通过 MacWilliams 恒等式一一对应。这条恒等式是「dual 到底能算出什么」的答案：$C^\perp$ 的清单能反解出 $C$ 的清单。

挂载（真同构）：Boyd 的对偶锥 $K^{**}=K$ 也是"取两次对偶回到自己"，但那里必须附加 closed 才能成立（见我对 §2.6 的注）；有限维线性码里 $C^{\perp\perp}=C$ 白送，因为没有闭性这回事——**同一个代数动作，一处要条件、一处不要，差别全在"闭"这个拓扑性质上**。

坐标：§13.10（原书 p.217–219，PDF p.229–231），式 (13.26)(13.27)；$H=[P\mid I_3]$ 与原书 p.12 一致。

<span style="color:#00838f">**generator matrix 规定了 $K$ 个向量，一切 codewords 都可由它们拼出；parity-check matrix 规定了一组 $M$ 个向量，一切 codewords 都与它们正交。一个 code 的 dual，就是把 generator matrix 与 parity-check matrix 互换而得到的。**</span>

<span style="color:#00838f">**定义**：一切与某个 code $C$ 中全部 codewords 都正交的长度 $N$ 的向量所成的集合，称为该 code 的 dual（对偶码），记作 $C^{\perp}$。</span>

若 $t$ 与 $h_1$、$h_2$ 都正交，则它也与 $h_3 \equiv h_1 + h_2$ 正交；所以一切 codewords 与 $H$ 的 $M$ 行的任何线性组合都正交。于是 parity-check matrix 各行的一切线性组合所成的集合，就是 dual code。

对我们的 Hamming $(7,4)$ code，parity-check matrix 是（取自 p.12）

```math
H = \left[ P \mid I_3 \right] = \begin{pmatrix}
1 & 1 & 1 & 0 & 1 & 0 & 0 \\
0 & 1 & 1 & 1 & 0 & 1 & 0 \\
1 & 0 & 1 & 1 & 0 & 0 & 1
\end{pmatrix}. \qquad (13.28)
```

$(7,4)$ Hamming code $H_{(7,4)}$ 的 dual 就是表 13.16 所示的 code。

<span style="color:#7f8c8d">表 13.16：$(7,4)$ Hamming code 之 dual 的八个 codewords（可与表 1.14，p.9 对照）。原书为边注表，按语义重建。</span>

| $C^{\perp}$ 的 8 个 codewords |
|---|
| 0000000 |
| 0010111 |
| 0101101 |
| 0111010 |
| 1001110 |
| 1011001 |
| 1100011 |
| 1110100 |

这一对 codes 有一个或许出乎意料的性质：dual $H^{\perp}_{(7,4)}$ 被包含在 code $H_{(7,4)}$ **自身**之内——dual code 里的每个词都是原 $(7,4)$ Hamming code 的 codeword。这个关系可用集合记号写成

```math
H^{\perp}_{(7,4)} \subset H_{(7,4)}. \qquad (13.29)
```

「对偶向量集可能与 codeword 向量集重叠」这件事，若我们把向量想成实向量就反直觉——一个向量怎么能与自己正交？但当我们在模二算术里工作时，许多非零向量确实与自身正交！

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**▷ Exercise 13.7.[1, p.223]**</span> Give a simple rule that distinguishes whether a binary vector is orthogonal to itself, as is each of the three vectors $[1\ 1\ 1\ 0\ 1\ 0\ 0]$, $[0\ 1\ 1\ 1\ 0\ 1\ 0]$, and $[1\ 0\ 1\ 1\ 0\ 0\ 1]$.

<span style="color:#7f8c8d">中文话题摘要：给出「二元向量与自身正交」的判据——答案是 weight 为偶；这题是 (13.29) 与「偶 weight」性质之间的桥梁。</span>

#### Some more duals（更多对偶的例子）

一般地，若一个 code 有 systematic generator matrix（系统型生成矩阵）

```math
G = \left[ I_K \mid P^{T} \right], \qquad (13.30)
```

其中 $P$ 是 $K \times M$ 矩阵，则其 parity-check matrix 是

```math
H = \left[ P \mid I_M \right]. \qquad (13.31)
```

<!-- ===== p230（原书 p218） ===== -->
<span style="color:#7f8c8d">书内 p218 ｜ 13 — Binary Codes</span>

<span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 13.8（例 13.8）</span>

repetition code $R_3$ 的 generator matrix 是

```math
G = \begin{pmatrix} 1 & 1 & 1 \end{pmatrix}; \qquad (13.32)
```

其 parity-check matrix 是

```math
H = \begin{pmatrix} 1 & 1 & 0 \\ 1 & 0 & 1 \end{pmatrix}. \qquad (13.33)
```

两个 codewords 是 $[1\ 1\ 1]$ 与 $[0\ 0\ 0]$。dual code 的 generator matrix 是

```math
G^{\perp} = H = \begin{pmatrix} 1 & 1 & 0 \\ 1 & 0 & 1 \end{pmatrix} \qquad (13.34)
```

或者等价地，通过行相加把 $G^{\perp}$ 改成系统型：

```math
G^{\perp} = \begin{pmatrix} 1 & 0 & 1 \\ 0 & 1 & 1 \end{pmatrix}. \qquad (13.35)
```

我们把这个 dual code 称为 simple parity code（简单奇偶校验码）$P_3$；它就是那个带一个 parity-check bit（等于两个 source bits 之和）的 code。该 dual code 的四个 codewords 是 $[1\ 1\ 0]$、$[1\ 0\ 1]$、$[0\ 0\ 0]$、$[0\ 1\ 1]$。

在这个例子里，code 与 dual 共有的唯一向量是全零 codeword。

#### Goodness of duals（对偶码的「好坏」）

若一列 codes 是「good」的，它们的 duals 也 good 吗？各种情形都能造出例子：good codes 配 good duals（random linear codes）；bad codes 配 bad duals；以及 good codes 配 bad duals。最后一类尤其重要：许多最先进的 codes 具有「其 dual 是 bad」的性质。经典例子是 low-density parity-check code，它的 dual 是 low-density generator-matrix code。

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**▷ Exercise 13.9.[3]**</span> Show that low-density generator-matrix codes are bad. A family of low-density generator-matrix codes is defined by two parameters $j, k$, which are the column weight and row weight of all rows and columns respectively of $G$. These weights are fixed, independent of $N$; for example, $(j,k) = (3,6)$. [Hint: show that the code has low-weight codewords, then use the argument from p.215.]

<span style="color:#7f8c8d">中文话题摘要：证明低密度生成矩阵码是 `bad`——先指出它必然含 weight 小的 codeword，再套用 p.215 那个「低 weight codeword 给出与 $N$ 无关的错误概率」的论证。</span>

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 13.10.[5]**</span> Show that low-density parity-check codes are good, and have good distance. (For solutions, see Gallager (1963) and MacKay (1999b).)

<span style="color:#7f8c8d">中文话题摘要：证明低密度校验码既 good 又有好 distance——这题是全书最难的练习之一，需要 LDPC 的 density evolution / 集合论界，答案指向 Gallager 1963 与 MacKay 1999b。</span>

#### Self-dual codes（自对偶码）

$(7,4)$ Hamming code 具有「dual 被包含在 code 自身中」的性质。若一个 code 被包含在其 dual 中，则称它是 self-orthogonal（自正交）的。举例来说，$(7,4)$ Hamming code 的 dual 就是一个 self-orthogonal code。看出这一点的一条途径是：$H$ 的任意两行之间的重叠（overlap）都是偶数。包含其 dual 的 codes 在 quantum error-correction（量子纠错）中很重要（Calderbank and Shor, 1996）。

考察 self-dual 的 codes 是一件耐人寻味、虽未必有用的事。若一个 code $C$ 的 dual 与该 code 完全相同，则它是 self-dual（自对偶）的：

```math
C^{\perp} = C. \qquad (13.36)
```

可以推出 self-dual codes 的一些性质：
<!-- ===== p231（原书 p219） ===== -->
<span style="color:#7f8c8d">书内 p219 ｜ 13.11: Generalizing perfectness to other channels</span>

1. 若一个 code 是 self-dual 的，则它的 generator matrix 同时也是该 code 的一个 parity-check matrix。
2. self-dual codes 的 rate 为 $1/2$，即 $M = K = N/2$。
3. 所有 codewords 的 weight 都是偶数。

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**▷ Exercise 13.11.[2, p.223]**</span> What property must the matrix $P$ satisfy, if the code with generator matrix $G = [I_K \mid P^{T}]$ is self-dual?

<span style="color:#7f8c8d">中文话题摘要：问 $G = [I_K \mid P^{T}]$ 自对偶时 $P$ 必须满足什么——答案是 $P^{T}P = I_K$（模 2 正交矩阵）。</span>

#### Examples of self-dual codes（自对偶码的例子）

1. repetition code $R_2$ 是 self-dual code 的一个简单例子。

```math
G = H = \begin{pmatrix} 1 & 1 \end{pmatrix}. \qquad (13.37)
```

2. 最小的非平凡 self-dual code 是下面这个 $(8,4)$ code。

```math
G = \left[ I_4 \mid P^{T} \right] = \begin{pmatrix}
1 & 0 & 0 & 0 & 0 & 1 & 1 & 1 \\
0 & 1 & 0 & 0 & 1 & 0 & 1 & 1 \\
0 & 0 & 1 & 0 & 1 & 1 & 0 & 1 \\
0 & 0 & 0 & 1 & 1 & 1 & 1 & 0
\end{pmatrix}. \qquad (13.38)
```

<span style="color:#7f8c8d">矩阵校验（可复算）：四行 weight 均为 4（偶数）；任意两行之内积模 2 均为 0（$G G^{T} = 0$），故 self-orthogonal；rank $= 4$ 且 $K = N/2 = 4$，故 self-dual。此即 extended Hamming $[8,4,4]$ 码。</span>

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**▷ Exercise 13.12.[2, p.223]**</span> Find the relationship of the above $(8,4)$ code to the $(7,4)$ Hamming code.

<span style="color:#7f8c8d">中文话题摘要：问这个 $(8,4)$ 码与 $(7,4)$ Hamming 码的关系——答案是「给 Hamming 码加一个全体 bits 的奇偶校验位、再把前四位重排」即得。</span>

#### Duals and graphs（对偶与图）

设一个 code 由一个图表示：图中节点有两类，parity-check constraints（校验约束）与 equality constraints（相等约束），它们由边相连，边代表 code 的各个 bits（并非所有 bits 都需要被传输）。

dual code 的图，就是把所有 parity-check 节点换成 equality 节点、反之亦然而得到的。Forney (2001) 把这类图称为 normal graph（正规图）。

#### Further reading（延伸阅读）

duals 在 coding theory 里之所以重要，是因为涉及某个 code 的函数（例如 codewords 上的后验分布）可以通过一个 Fourier transform 变换成 dual code 上的函数。关于有限群上 Fourier 分析的通俗入门，见 Terras (1999)。另见 MacWilliams and Sloane (1977)。

### 13.11 Generalizing perfectness to other channels（把完美性推广到其他信道）

既然为 binary symmetric channel 寻找 perfect codes 的努力已经放弃，我们不妨换个 channel 来自我安慰。若一个 code 能恢复任意 $u$ 个被擦除的 bits、而从不能多于 $u$ 个，我们就可以把它称为「binary erasure channel 上的 perfect $u$-error-correcting code」。不过，对于这样的 code，惯用的术语不是「perfect」，而是 **maximum distance separable code**（最大距离可分码），即 MDS code。

<span style="color:#7f8c8d">边注（原书页侧）：在 binary erasure channel 的 perfect $u$-error-correcting code 里，冗余 bits 数必须是 $N - K = u$。</span>

正如我们在 exercise 11.10 (p.190) 中已经注意到的，$(7,4)$ Hamming code 不是 MDS code。它能恢复**某些** 3 个被擦除 bits 的集合，但不是全部。若被擦除的 3 个 bits 恰好对应一个 weight 为 3 的 codeword，那么就有一个 bit 的信息不可恢复。这就是为什么 $(7,4)$ code 对 RAID 系统是个差劲的选择。

<!-- ===== p232（原书 p220） ===== -->
<span style="color:#7f8c8d">书内 p220 ｜ 13.12: Summary ｜ 13.13: Further exercises</span>

maximum distance separable code 的一个极小例子，是 parity-check matrix 为 $H = [1\ 1\ 1]$ 的 simple parity-check code $P_3$。这个 code 有 4 个 codewords，全都是偶校验。所有 codewords 之间相隔的距离为 2。任何单个被擦除的 bit 都可以通过把它设为另外两个 bits 的奇偶值而恢复。repetition codes 也是 maximum distance separable codes。

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**▷ Exercise 13.13.[5, p.224]**</span> Can you make an $(N,K)$ code, with $M = N-K$ parity symbols, for a $q$-ary erasure channel, such that the decoder can recover the codeword when any $M$ symbols are erased in a block of $N$? [Example: for the channel with $q = 4$ symbols there is an $(N,K) = (5,2)$ code which can correct any $M = 3$ erasures.]

<span style="color:#7f8c8d">中文话题摘要：问 $q$ 元擦除信道上能否造出「任意 $M$ 个符号被擦除都能恢复」的 MDS 码；二元时只有 repetition 与 simple parity 两类，$q \gt 2$ 时 MDS 码大量存在（Reed–Solomon）。</span>

对 $q \gt 2$ 的 $q$-ary erasure channel，MDS codes 大量存在，其中最著名、用得最广的是 Reed–Solomon codes。只要 field size $q$ 大于 blocklength $N$，任意 rate 的 MDS block codes 都能找到。（延伸阅读见 Lin and Costello (1983)。）

### 13.12 Summary（小结）

Shannon 为 binary symmetric channel 构造的 codes 几乎总能纠正 $fN$ 个错误，但它们并不是 $fN$-error-correcting codes。

**为什么 code 的 distance 关系不大——几条理由**

1. Shannon limit 表明，最好的 codes 必须能应付的噪声水平，是 bounded-distance decoder 所能容忍的最大噪声水平的两倍。
2. 当 binary symmetric channel 的 $f \gt 1/4$ 时，任何带 bounded-distance decoder 的 code 都根本无法通信；但 Shannon 说这样的 channel 上存在 good codes。
3. concatenation 表明：即使 distance 是 bad 的，我们也能得到好的性能。

**对「一个 code 是否为 good code」这个问题而言，相关的是整条 weight enumerator function。**

good codes 与 distance 性质之间的关系，在 exercise 13.14 (p.220) 里有进一步讨论。

### 13.13 Further exercises（进一步习题）

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 13.14.[3, p.224]**</span> A codeword $t$ is selected from a linear $(N,K)$ code $C$, and it is transmitted over a noisy channel; the received signal is $y$. We assume that the channel is a memoryless channel such as a Gaussian channel. Given an assumed channel model $P(y \mid t)$, there are two decoding problems.

The **codeword decoding problem** is the task of inferring which codeword $t$ was transmitted given the received signal.

The **bitwise decoding problem** is the task of inferring for each transmitted bit $t_n$ how likely it is that that bit was a one rather than a zero.

<span style="color:#7f8c8d">中文话题摘要：定义 codeword decoding 与 bitwise decoding 两个问题，并要求证明它们的最优译码错误概率之间的关系（即 Theorem 13.1 的 $p_B \ge p_b \ge \frac{1}{2}\frac{d_{\min}}{N} p_B$）。</span>

<!-- ===== p233（原书 p221） ===== -->
<span style="color:#7f8c8d">书内 p221 ｜ 13.13: Further exercises</span>

考虑这两个 decoding 问题的最优 decoders。请通过证明下面这个定理，来证明最优 bitwise-decoder 的错误概率与最优 codeword-decoder 的错误概率密切相关。

<span style="color:#c0392b">**Theorem 13.1**</span>　<span style="color:#00838f">若一个 binary linear code 的 minimum distance 为 $d_{\min}$，则对任何给定 channel，最优 bitwise decoder 的 codeword bit error probability $p_b$ 与 maximum likelihood decoder 的 block error probability $p_B$ 满足：</span>

```math
p_B \ge p_b \ge \frac{1}{2}\frac{d_{\min}}{N} p_B. \qquad (13.39)
```

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 13.15.[1]**</span> What are the minimum distances of the $(15,11)$ Hamming code and the $(31,26)$ Hamming code?

<span style="color:#7f8c8d">中文话题摘要：问 $(15,11)$ 与 $(31,26)$ Hamming 码的 minimum distance——答案是两者都为 3（Hamming 家族恒为 $t=1$）。</span>

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**▷ Exercise 13.16.[2]**</span> Let $A(w)$ be the average weight enumerator function of a rate-$1/3$ random linear code with $N = 540$ and $M = 360$. Estimate, from first principles, the value of $A(w)$ at $w = 1$.

<span style="color:#7f8c8d">中文话题摘要：从基本原理估计 $A(1)$——直接用 $\binom{N}{1}2^{-M} = 540 \cdot 2^{-360}$ 的量级，体会「weight 1 几乎不可能」。 </span>

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 13.17.[3C]**</span> A code with minimum distance greater than $d_{\mathrm{GV}}$. A rather nice $(15,5)$ code is generated by this generator matrix, which is based on measuring the parities of all the $\binom{5}{3} = 10$ triplets of source bits:

```math
G = \begin{pmatrix}
1 & \cdot & \cdot & \cdot & \cdot & \cdot & 1 & 1 & 1 & \cdot & \cdot & 1 & 1 & \cdot & 1 \\
\cdot & 1 & \cdot & \cdot & \cdot & 1 & \cdot & 1 & \cdot & 1 & 1 & \cdot & \cdot & 1 & \cdot \\
\cdot & \cdot & 1 & \cdot & \cdot & 1 & 1 & \cdot & \cdot & 1 & \cdot & \cdot & 1 & 1 & \cdot \\
\cdot & \cdot & \cdot & 1 & \cdot & 1 & \cdot & 1 & 1 & \cdot & \cdot & 1 & \cdot & 1 & \cdot \\
\cdot & \cdot & \cdot & \cdot & 1 & \cdot & 1 & 1 & \cdot & \cdot & 1 & 1 & \cdot & \cdot & 1
\end{pmatrix}. \qquad (13.40)
```

<span style="color:#7f8c8d">矩阵校验（可复算）：$5 \times 15$，前 5 列构成 $I_5$（各列 weight 均为 1），后 10 列各 weight 为 3（每个后置 bit 是某个三元组的奇偶值），故每行 weight $= 1 + \binom{4}{2} = 7$。以上三条均由脚本按文字层逐位解析后验证通过。</span>

Find the minimum distance and weight enumerator function of this code.

<span style="color:#7f8c8d">中文话题摘要：求这个 $(15,5)$ 码的 minimum distance 与 weight enumerator function，并注意它的 $d$ 超过了上一条练习里 random linear code 的 $d_{\mathrm{GV}}$——这是「GV 猜想不是定理」的具体反例。</span>

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 13.18.[3C]**</span> Find the minimum distance of the 'pentagonful' low-density parity-check code whose parity-check matrix is

```math
H = \begin{pmatrix}
1 & \cdot & \cdot & \cdot & 1 & 1 & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot \\
1 & 1 & \cdot & \cdot & \cdot & \cdot & 1 & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot \\
\cdot & 1 & 1 & \cdot & \cdot & \cdot & \cdot & 1 & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot \\
\cdot & \cdot & 1 & 1 & \cdot & \cdot & \cdot & \cdot & 1 & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot \\
\cdot & \cdot & \cdot & 1 & 1 & \cdot & \cdot & \cdot & \cdot & 1 & \cdot & \cdot & \cdot & \cdot & \cdot \\
\cdot & \cdot & \cdot & \cdot & 1 & \cdot & \cdot & \cdot & \cdot & 1 & \cdot & \cdot & \cdot & 1 & \cdot \\
\cdot & \cdot & \cdot & \cdot & \cdot & 1 & \cdot & \cdot & \cdot & \cdot & 1 & \cdot & \cdot & \cdot & 1 \\
\cdot & \cdot & \cdot & \cdot & \cdot & \cdot & 1 & \cdot & \cdot & \cdot & \cdot & 1 & \cdot & \cdot & 1 \\
\cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & 1 & \cdot & \cdot & \cdot & \cdot & 1 & 1 & \cdot \\
\cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & 1 & \cdot & \cdot & \cdot & \cdot & 1 & 1
\end{pmatrix}. \qquad (13.41)
```

<span style="color:#7f8c8d">矩阵校验（可复算）：$10 \times 15$，每行 weight 恰为 3，每列 weight 恰为 2，共 30 个 1（$= 10 \times 3 = 15 \times 2$，即 Petersen 图每条边 = 一个 bit）；GF(2) 上 rank $= 9$，故 $K = 15 - 9 = 6$，与原文「十行中有九行独立」完全吻合。上表由脚本按文字层逐位解析并验证上述四项后重建。</span>

Show that nine of the ten rows are independent, so the code has parameters $N = 15$, $K = 6$. Using a computer, find its weight enumerator function.

<span style="color:#7f8c8d">中文话题摘要：先证明十行中只有九行独立（于是 $N=15, K=6$），再用计算机求 weight enumerator function；正文与 Figure 13.17 指出该图就是 Petersen 图。</span>

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**▷ Exercise 13.19.[3C]**</span> Replicate the calculations used to produce figure 13.12. Check the assertion that the highest noise level that's correctable is 0.0588. Explore alternative concatenated sequences of codes. Can you find a better sequence of concatenated codes – better in the sense that it has either higher asymptotic rate $R$ or can tolerate a higher noise level $f$?

<span style="color:#7f8c8d">中文话题摘要：复现 Figure 13.12 的计算，核对 $0.0588$ 这个最高可纠噪声，并试着找更好的级联序列（更高渐近 rate 或更高可容忍 $f$）。</span>

[Figure 13.17：pentagonful low-density parity-check code 的图——15 个 bit 节点（圆圈）与 10 个 parity-check 节点（三角形）。原书图注指出这个图就是 Petersen 图（每个节点度数 3、共 15 条边）。边的具体连接次序在文字层中只以 (13.41) 的矩阵形式出现，此处以矩阵为准，图形不另行臆造。]
<!-- ===== p234（原书 p222） ===== -->
<span style="color:#7f8c8d">书内 p222 ｜ 13 — Binary Codes</span>

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 13.20.[3, p.226]**</span> Investigate the possibility of achieving the Shannon limit with linear block codes, using the following counting argument. Assume a linear code of large blocklength $N$ and rate $R = K/N$. The code's parity-check matrix $H$ has $M = N-K$ rows. Assume that the code's optimal decoder, which solves the syndrome decoding problem $Hn = z$, allows reliable communication over a binary symmetric channel with flip probability $f$. How many 'typical' noise vectors $n$ are there? Roughly how many distinct syndromes $z$ are there? Since $n$ is reliably deduced from $z$ by the optimal decoder, the number of syndromes must be greater than or equal to the number of typical noise vectors. What does this tell you about the largest possible value of rate $R$ for a given $f$?

<span style="color:#7f8c8d">中文话题摘要：用计数论证证 Shannon limit——典型噪声向量数 $2^{NH_2(f)}$、不同 syndrome 数 $2^{M}$，前者不能多于后者，于是 $R \le 1 - H_2(f)$；这条论证在下一章会被写成严格证明。</span>

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**▷ Exercise 13.21.[2]**</span> Linear binary codes use the input symbols 0 and 1 with equal probability, implicitly treating the channel as a symmetric channel. Investigate how much loss in communication rate is caused by this assumption, if in fact the channel is a highly asymmetric channel. Take as an example a Z-channel. How much smaller is the maximum possible rate of communication using symmetric inputs than the capacity of the channel? [Answer: about 6%.]

<span style="color:#7f8c8d">中文话题摘要：对 Z-channel 比较「限定等概率二元输入时的最高 rate」与真正 capacity，答案损失约 6%——量化说明 linear binary code 的隐含假设代价有多大。</span>

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 13.22.[2]**</span> Show that codes with 'very bad' distance are 'bad' codes, as defined in section 11.4 (p.183).

<span style="color:#7f8c8d">中文话题摘要：证明「very bad distance（$d$ 为常数）」的 codes 必然是 `bad` codes（$P_e$ 不趋于零），把 §13.8 的 (13.22) 论证一般化。</span>

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 13.23.[3]**</span> One linear code can be obtained from another by puncturing. Puncturing means taking each codeword and deleting a defined set of bits. Puncturing turns an $(N,K)$ code into an $(N',K)$ code, where $N' \lt N$. Another way to make new linear codes from old is shortening. Shortening means constraining a defined set of bits to be zero, and then deleting them from the codewords. Typically if we shorten by one bit, half of the code's codewords are lost. Shortening typically turns an $(N,K)$ code into an $(N',K')$ code, where $N - N' = K - K'$. Another way to make a new linear code from two old ones is to make the intersection of the two codes: a codeword is only retained in the new code if it is present in both of the two old codes. Discuss the effect on a code's distance-properties of puncturing, shortening, and intersection. Is it possible to turn a code family with bad distance into a code family with good distance, or vice versa, by each of these three manipulations?

<span style="color:#7f8c8d">中文话题摘要：讨论 puncture（删位）、shorten（限零后删位）、intersection（取交）三种操作对距离性质的影响，并问哪种操作能把 bad distance 家族变 good（或反之）。</span>

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 13.24.[3, p.226]**</span> Todd Ebert's 'hat puzzle'. Three players enter a room and a red or blue hat is placed on each person's head. The colour of each hat is determined by a coin toss, with the outcome of one coin toss having no effect on the others. Each person can see the other players' hats but not his own. No communication of any sort is allowed, except for an initial strategy session before the group enters the room. Once they have had a chance to look at the other hats, the players must simultaneously guess their

<!-- ===== p235（原书 p223） ===== -->
<span style="color:#7f8c8d">书内 p223 ｜ 13.14: Solutions</span>

own hat's colour or pass. The group shares a three-million-dollar prize if at least one player guesses correctly and no players guess incorrectly.

<span style="color:#7f8c8d">边注（原书页侧）：若你已经知道这个帽子谜题，可以试试「苏格兰版」规则——只有当所有人都猜对时，整组才得奖。在「改良苏格兰版」里，所有人都必须猜对，且有**两轮**猜：第一轮就猜的人离开房间，剩下的人在第二轮必须猜。团队应采用什么策略来最大化获胜机会？</span>

同样的游戏可以玩任意人数的版本。一般问题是找一种团队策略使其获奖机会最大。请找出三人组与七人组的最佳策略。[提示：做完三与七之后，你也许能解出十五。]

<span style="color:#7f8c8d">中文话题摘要：三人帽谜题要求给出最优策略——本质是用 $(7,4)$ Hamming 码的覆盖半径 1 性质，把「全部帽色状态」按「是否为 codeword」二分。</span>

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 13.25.[5]**</span> Estimate how many binary low-density parity-check codes have self-orthogonal duals. [Note that we don't expect a huge number, since almost all low-density parity-check codes are 'good', but a low-density parity-check code that contains its dual must be 'bad'.]

<span style="color:#7f8c8d">中文话题摘要：估计「dual 自正交」的二元 LDPC 码有多少个，并用「good 与 bad 互相排斥」这条约束解释为何结果应该很少。</span>

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 13.26.[2C]**</span> In figure 13.15 we plotted the error probability associated with a single codeword of weight $d$ as a function of the noise level $f$ of a binary symmetric channel. Make an equivalent plot for the case of the Gaussian channel, showing the error probability associated with a single codeword of weight $d$ as a function of the rate-compensated signal-to-noise ratio $E_b/N_0$. Because $E_b/N_0$ depends on the rate, you have to choose a code rate. Choose $R = 1/2$, $2/3$, $3/4$, or $5/6$.

<span style="color:#7f8c8d">中文话题摘要：把 Figure 13.15 换成 Gaussian channel 版本——横轴改为 rate-compensated 信噪比 $E_b/N_0$，需先选定 $R$（$1/2$、$2/3$、$3/4$ 或 $5/6$）。</span>

### 13.14 Solutions（解答）

**Solution to exercise 13.4 (p.210)（练习 13.4 的解答）.**

block error 的首阶概率是 $p_B = \frac{3}{N}\binom{N}{2} f^{2}$。

**Solution to exercise 13.7 (p.217)（练习 13.7 的解答）.**

一个 binary vector 与自身垂直，当且仅当它的 weight 为偶数，即含偶数个 1。

**Solution to exercise 13.11 (p.219)（练习 13.11 的解答）.**

self-dual code 有两套等价的 parity-check matrix，$H_1 = G = [I_K \mid P^{T}]$ 与 $H_2 = [P \mid I_K]$；两者必须能通过行相加彼此等价，即存在矩阵 $U$ 使 $U H_2 = H_1$，于是

```math
\left[ UP \mid U I_K \right] = \left[ I_K \mid P^{T} \right]. \qquad (13.42)
```

比较这个方程两边的右半，得 $U = P^{T}$，于是左半成为

```math
P^{T} P = I_K. \qquad (13.43)
```

因此，若 generator matrix 为 $G = [I_K \mid P^{T}]$ 的 code 是 self-dual 的，则 $P$ 是模 2 的正交矩阵；反之亦然。

**Solution to exercise 13.12 (p.219)（练习 13.12 的解答）.**

$(8,4)$ 与 $(7,4)$ 这两个 codes 关系极为密切。$(8,4)$ code 的 parity-check matrix 为

```math
H = \left[ P \mid I_4 \right] = \begin{pmatrix}
0 & 1 & 1 & 1 & 1 & 0 & 0 & 0 \\
1 & 0 & 1 & 1 & 0 & 1 & 0 & 0 \\
1 & 1 & 0 & 1 & 0 & 0 & 1 & 0 \\
1 & 1 & 1 & 0 & 0 & 0 & 0 & 1
\end{pmatrix}, \qquad (13.44)
```

它是通过如下两步由 $(7,4)$ Hamming code 得到的：(a) 追加一个额外的 parity-check bit，可以把它看作 $(7,4)$ Hamming code 全部七个 bits 的奇偶值；(b) 重排前四个 bits。

<span style="color:#7f8c8d">矩阵校验（可复算）：$4 \times 8$，右半为 $I_4$，四行 weight 均为 4；与 (13.38) 的 $G$ 逐行做模 2 内积全为 0（$HG^{T} = 0$），故它确实是该 $(8,4)$ 码的 parity-check matrix。</span>
<!-- ===== p236（原书 p224） ===== -->
<span style="color:#7f8c8d">书内 p224 ｜ 13.14: Solutions</span>

**Solution to exercise 13.13 (p.220)（练习 13.13 的解答）.**

若一个 $(N,K)$ code（$M = N-K$ 个 parity symbols）具有这样的性质：decoder 能在 $N$ 个符号的块中任意 $M$ 个符号被擦除时恢复 codeword，则称该 code 是 maximum distance separable（MDS）的。

除了 repetition codes 与 simple parity codes 之外，不存在 MDS binary codes。对 $q \gt 2$，可以找到一些 MDS codes。

举一个简单例子：以下是 8-ary erasure channel 上的一个 $(9,2)$ code。这个 code 依 GF(8) 的乘法与加法规则定义，那些规则见 Appendix C.1。输入字母表的元素是 $\{0, 1, A, B, C, D, E, F\}$，code 的 generator matrix 是

```math
G = \begin{pmatrix}
1 & 0 & 1 & A & B & C & D & E & F \\
0 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1
\end{pmatrix}. \qquad (13.45)
```

所得的 64 个 codewords 是：

```text
000000000  011111111  0AAAAAAAA  0BBBBBBBB  0CCCCCCCC  0DDDDDDDD  0EEEEEEEE  0FFFFFFFF
101ABCDEF  110BADCFE  1AB01EFCD  1BA10FEDC  1CDEF01AB  1DCFE10BA  1EFCDAB01  1FEDCBA10
A0ACEB1FD  A1BDFA0EC  AA0EC1BDF  AB1FD0ACE  ACE0AFDB1  ADF1BECA0  AECA0DF1B  AFDB1CE0A
B0BEDFC1A  B1AFCED0B  BA1CFDEB0  BB0DECFA1  BCFA1B0DE  BDEB0A1CF  BED0B1AFC  BFC1A0BED
C0CBFEAD1  C1DAEFBC0  CAE1DC0FB  CBF0CD1EA  CC0FBAE1D  CD1EABF0C  CEAD10CBF  CFBC01DAE
D0D1CAFBE  D1C0DBEAF  DAFBE0D1C  DBEAF1C0D  DC1D0EBFA  DD0C1FAEB  DEBFAC1D0  DFAEBD0C1
E0EF1DBAC  E1FE0CABD  EACDBF10E  EBDCAE01F  ECABD1FE0  EDBAC0EF1  EE01FBDCA  EF10EACDB
F0FDA1ECB  F1ECB0FDA  FADF0BCE1  FBCE1ADF0  FCB1EDA0F  FDA0FCB1E  FE1BCF0AD  FF0ADE1BC
```

<span style="color:#7f8c8d">表内校验（可复算）：表中恰有 $8 \times 8 = 64$ 个长度为 9 的码字，等于 $(s_1, s_2) \in \mathrm{GF}(8)^2$ 的全部组合数 $2^{K} = 2^{6}$；每个非零码字都不含符号 0（即 weight 为 9），这正是 MDS 的表现（任意 $M = 7$ 个符号被擦除仍可恢复）。以上 64 条按文字层逐行转写，读者可用 (13.45) 与 Appendix C.1 的 GF(8) 运算独立复算。</span>

**Solution to exercise 13.14 (p.220)（练习 13.14 的解答）.**

**Quick, rough proof of the theorem.** 设 $x$ 表示重建出的 codeword 与发出的 codeword 之差。对任何给定的 channel 输出 $r$，在 $x$ 上都有一个后验分布。这个后验分布只在属于该 code 的向量 $x$ 上为正；下面各求和都遍历 codewords $x$。block error probability 是

```math
p_B = \sum_{x \ne 0} P(x \mid r). \qquad (13.46)
```

对所有 bits 取平均的平均 bit error probability 是

```math
p_b = \sum_{x \ne 0} P(x \mid r) \frac{w(x)}{N}, \qquad (13.47)
```

其中 $w(x)$ 是 codeword $x$ 的 weight。现在非零 codewords 的 weights 满足

```math
1 \ge \frac{w(x)}{N} \ge \frac{d_{\min}}{N}. \qquad (13.48)
```

把不等式 (13.48) 代入定义 (13.46, 13.47)，得到

```math
p_B \ge p_b \ge \frac{d_{\min}}{N} p_B, \qquad (13.49)
```

其右侧比所陈述的结果 (13.39) 强了一倍。为了让证明严密，我把结果稍微削弱了一点。

**Careful proof.** 该定理把最优 block decoding 算法与最优 bitwise decoding 算法的性能联系起来。

我们引入另一对 decoding 算法，称为 block-guessing decoder 与 bit-guessing decoder。想法是：这两个算法与最优 block decoder、最优 bitwise decoder 相似，但更便于分析。

现在我们定义这些 decoders。设 $x$ 表示推断出的 codeword。对任何给定的 code：

<!-- ===== p237（原书 p225） ===== -->
<span style="color:#7f8c8d">书内 p225 ｜ 13.14: Solutions</span>

**The optimal block decoder** 返回使后验概率 $P(x \mid r)$ 最大的 codeword $x$；该后验正比于 likelihood $P(r \mid x)$。这个 decoder 的错误概率称为 $p_B$。

**The optimal bit decoder** 对 $N$ 个 bits 中的每一位 $x_n$，返回使后验概率 $P(x_n = a \mid r) = \sum_{x} P(x \mid r)\left[ x_n = a \right]$ 最大的那个 $a$ 值。这个 decoder 的错误概率称为 $p_b$。

**The block-guessing decoder** 按后验概率 $P(x \mid r)$ 所给的概率分布返回一个随机 codeword $x$。这个 decoder 的错误概率称为 $p^{G}_{B}$。

**The bit-guessing decoder** 对 $N$ 个 bits 中的每一位 $x_n$，从概率分布 $P(x_n = a \mid r)$ 中返回一个随机 bit。这个 decoder 的错误概率称为 $p^{G}_{b}$。

定理断言：最优 bit error probability $p_b$ 之上被 $p_B$ 界住、之下被 $p_B$ 的某个给定倍数界住（(13.39)）。

(13.39) 左边的那个不等式是平凡成立的——若一个 block 对了，它所有的组成 bits 都对；所以如果最优 block decoder 优于最优 bit decoder，我们就能用 block decoder 造出一个更好的 bit decoder。

我们这样来证右边那个不等式：

(a) bit-guessing decoder 差不多和最优 bit decoder 一样好：

```math
p^{G}_{b} \le 2 p_b; \qquad (13.50)
```

(b) bit-guessing decoder 的错误概率与 block-guessing decoder 的错误概率由下式联系：

```math
p^{G}_{b} \ge \frac{d_{\min}}{N} p^{G}_{B}. \qquad (13.51)
```

于是，由于 $p^{G}_{B} \ge p_B$，我们有

```math
p_b \gt \frac{1}{2} p^{G}_{b} \ge \frac{1}{2}\frac{d_{\min}}{N} p^{G}_{B} \ge \frac{1}{2}\frac{d_{\min}}{N} p_B. \qquad (13.52)
```

下面我们证明这两条引理。

**Near-optimality of guessing（猜译的近似最优性）**：先考虑单个 bit 的情形，后验概率为 $\{p_0, p_1\}$。最优 bit decoder 的错误概率是

```math
P_{\text{optimal}} = \min(p_0, p_1). \qquad (13.53)
```

guessing decoder 从 0 与 1 中取。真值也按同样的概率分布。猜者与真值相符的概率是 $p^{2}_{0} + p^{2}_{1}$；不相符的概率就是猜错概率

```math
P_{\text{guess}} = 2 p_0 p_1 \le 2 \min(p_0, p_1) = 2 P_{\text{optimal}}. \qquad (13.54)
```

由于 $p^{G}_{b}$ 是许多这类错误概率 $P_{\text{guess}}$ 的平均，而 $p_b$ 是对应的最优错误概率 $P_{\text{optimal}}$ 的平均，我们就得到 $p^{G}_{b}$ 与 $p_b$ 之间所希望的关系 (13.50)。
<!-- ===== p238（原书 p226） ===== -->
<span style="color:#7f8c8d">书内 p226 ｜ 13.14: Solutions</span>

**Relationship between bit error probability and block error probability（bit 错误概率与 block 错误概率之间的关系）**：bit-guessing 与 block-guessing 两个 decoders 可以合在一个系统里：我们可以先从联合分布 $P(x_n, x \mid r)$ 中抽一个样本 $(x_n, x)$，然后丢弃 $x$ 的值，就得到来自边缘分布 $P(x_n \mid r)$ 的一个样本 $x_n$。

我们可以区分两种情形：被丢弃的 $x$ 值是正确的 codeword，或者不是。于是 bit-guessing decoder 的 bit error 概率可以写成两项之和：

```math
p^{G}_{b} = P(x\ \text{correct}) P(\text{bit error} \mid x\ \text{correct}) + P(x\ \text{incorrect}) P(\text{bit error} \mid x\ \text{incorrect})
```

```math
= 0 + p^{G}_{B} P(\text{bit error} \mid x\ \text{incorrect}).
```

现在，每当猜出的 $x$ 不正确时，真 $x$ 与它至少在 $d$ 个 bits 上不同，所以这些情形下 bit error 的概率至少是 $d/N$。于是

```math
p^{G}_{b} \ge \frac{d}{N} p^{G}_{B}.
```

$\square$

**Solution to exercise 13.20 (p.222)（练习 13.20 的解答）.**

「典型」noise vectors $n$ 的数目约为 $2^{N H_2(f)}$。不同 syndromes $z$ 的数目是 $2^{M}$。于是可靠通信蕴含

```math
M \ge N H_2(f), \qquad (13.55)
```

或者，用 rate $R = 1 - M/N$ 表示，

```math
R \le 1 - H_2(f), \qquad (13.56)
```

这个界与信道的 capacity 精确吻合。这条论证会在下一章被转化为一个证明。

**Solution to exercise 13.24 (p.222)（练习 13.24 的解答）.**

在三人情形下，这一组人有四分之三的机会获胜。

四分之三的时候，两名玩家的帽色相同，第三名玩家的帽色相反。只要出现这种情况，该组人用如下策略就能每战必胜：每名玩家看另外两名玩家的帽子。若两顶帽子颜色不同，他就 pass（跳过）。若两顶帽子颜色相同，他就猜自己的帽子是相反的颜色。

这样，每当帽色分布是「两顶一色、一顶另一色」时，都会有一名玩家猜对，其余人 pass，该组获胜。然而当所有帽子同色时，三名玩家都会猜错，该组失败。

当任何特定玩家猜一个颜色时，他猜对的概率确实只有 50:50。该组之所以有 75% 的胜率，是因为他们的策略保证了：当玩家们猜错时，是**一大群**人同时猜错。

对更多玩家，目标是保证「大多数时候无人猜错、偶尔所有人同时猜错」。在 7 名玩家的游戏里，有一种策略能让该组每 8 局赢 7 局。在 15 名玩家的游戏里，该组能每 16 局赢 15 局。

如果你还没想出 7 人与 15 人团队的获胜策略，我建议先把三人游戏的解，用三维超立方体上「获胜状态与失败状态的位置」来想，然后再横向联想。

<!-- ===== p239（原书 p227） ===== -->
<span style="color:#7f8c8d">书内 p227 ｜ 13.14: Solutions</span>

若玩家人数 $N = 2^{r} - 1$，最优策略可以用一个长度为 $N$ 的 Hamming code 来定义，获奖概率是 $N/(N+1)$。每位玩家被赋予一个编号 $n \in 1 \dots N$。两种颜色映到 0 与 1。他们帽子的任何状态都可以看成从某个 binary channel 接收到的 received vector。一个长度为 $N$ 的随机 binary vector，要么以概率 $1/(N+1)$ 是 Hamming code 的 codeword，要么恰好与某个 codeword 相差一个 bit。每位玩家看其余所有 bits，并考虑自己的 bit 是否能被设成某个颜色而使整个状态成为 codeword（这可以用 Hamming code 的 decoder 推断出来）。若能，则该玩家猜自己的帽子是另一种颜色。若该状态实际上就是 codeword，则所有玩家都会猜，且都会猜错。若该状态不是 codeword，则只有一名玩家会猜，且他的猜测是对的。若使用 $(7,4)$ Hamming code 的循环表示（p.19），要把七名玩家训练成遵循最优策略是很容易的。

<span style="color:#1e8449;">**[译注]** 帽子谜题之所以出现在编码理论章末，不是因为它有趣，而是因为它把「perfect code 的覆盖性质」翻译成了一个**零通信的分布式协议**，而这条翻译正是 $t = 1$ Hamming code 的定义在起承重作用。机制：Hamming code 的 16 个 codewords 把 $\{0,1\}^{7}$ 的 128 个状态划分成 16 个「1-球」（每个球 8 个状态：球心 + 7 个单 bit 变体），这是 §13.3 的完美性；而「球」在这里的含义是「玩家能推出的候选状态集合」。若状态落在球心（codeword，概率 $1/8$），7 个人都会以为自己是「偏离者」于是都猜，全错；若状态在球的壳上（概率 $7/8$），恰好一个人看到的状态「离 codeword 差一位」而其余六人看到的「已经是 codeword」，于是只有那一个人猜，且猜对。抽掉「每个状态到某 codeword 的距离 $\le 1$」这条覆盖性质，系统就崩：若存在某个状态到所有 codewords 的距离都 $\ge 2$，则没有任何玩家会猜（全 pass），该组直接失去这次机会——胜率从 $7/8$ 掉到更低，而这正是 $N = 2^{r}-1$ 这个特定人数才最优的原因。落点：本题解答在书内 p227（本页）；完美性定义与计数在本书 §13.3（PDF p220，属上一块，(13.1)–(13.4)）；「覆盖半径 vs 最小距离」这对概念的正式区分见书 §13.3 与 Cover & Thomas 的第 1 章 sphere-packing bound（二手，可作对照）；离散侧工具是 6.042J 的 *Sets, functions, relations* 与 *Counting*（$2^{r}-1$ 个非零向量的划分）；同一场博弈的博弈论分析（相关均衡）可查 arXiv:1103.1713 一类文献，但那是另一个视角，不与编码论证等价。</span>

<!-- ===== p240（原书 p228） ===== -->
<span style="color:#7f8c8d">书内 p228 ｜ About Chapter 14</span>

## About Chapter 14（第 14 章导读）

在这一章里，我们将把此前遇到的几个想法汇到一起，做成一个漂亮而简短的证明。我们将同时证明 Shannon 的 noisy-channel coding theorem（针对 symmetric binary channels）与他 source coding theorem（针对 binary sources）。虽然这个证明与本书前面许多章有关联，但并非必须把它们全读过。

在 noisy-channel coding 这一侧，我们的证明会比第 10 章给出的证明更具构造性；在第 10 章我们证明的是「几乎任何 random code 都是 very good 的」。这里我们将证明「几乎任何 **linear** code 都是 very good 的」。我们会用到 typical sets 的想法（第 4 章与第 10 章），并借用上一章对 random linear codes 的 weight enumerator function 的计算（§13.5）。

在 source coding 这一侧，我们的证明将表明：random linear hash functions 可以用于压缩可压缩的 binary sources，从而与第 12 章建立联系。

<span style="color:#1e8449;">**[译注]** 这一页是全书的枢纽，值得单独标出，因为它预告的证明把三块看似独立的内容缝在一起：§13.5 的 $\langle A(w)\rangle = \binom{N}{w}2^{-M}$（组合计数）、§4/§10 的 typical set（$2^{NH}$ 个典型序列）、以及 §12 的 random linear hash（把 $N$ bits 压到 $M$ bits 的线性映射）。为什么这三块能拼成同一个证明？因为**同一个线性映射在两个方向上各扮演一个角色**：作为 parity-check matrix 时，它定义 code（信道编码，把 $K$ bits 映到 $N$ bits，抗噪）；作为 generator matrix 时，它定义 hash（信源压缩，把 $N$ bits 映到 $M$ bits，去冗余）。抽掉「同一个矩阵、两个方向」这层认识，系统会崩在哪？崩在你对「压缩与纠错为何共用一套数学」的理解上：会以为 source coding 与 channel coding 是两门手艺，而实际上 Shannon 的 separation theorem 之所以成立（先压缩再编码不损失渐近最优性），正是靠这条线性映射的对偶性——这也解释了本书 §13.10 为什么专门讨论 dual codes：duals 就是同一份矩阵的另一种读法。落点：本页为书内 p228；证明本身在第 14 章（书内 p229 起，属下一块）；§13.5 的公式在 (13.12)–(13.14)（PDF p223–224）；§12 的 hash 在 (12.6)–(12.8)（PDF p214–215）；线代侧的对应物是 Strang 的四个基本子空间与「$N = \text{rank} + \text{nullity}$」——parity-check 矩阵的行空间就是 dual code，零空间就是 code 本身。</span>
