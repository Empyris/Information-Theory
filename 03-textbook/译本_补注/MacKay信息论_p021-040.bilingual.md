# MacKay《Information Theory, Inference, and Learning Algorithms》：第 1 章后半 §1.2–§1.6 与第 2 章开头 §2.1–§2.2

> <span style="color:#7f8c8d;">源书：David J.C. MacKay, *Information Theory, Inference, and Learning Algorithms* (Cambridge UP, 2003)，本块对应原书 p.9–p.28｜源文件 `Cover信息论_p021-040.pdf`（20 页）｜行内双语，术语首现 `English（中文）`、后文只留 English</span>

> <span style="color:#7f8c8d;">**接续说明**：本块从原书 §1.2 的中段开始（上一块 `Cover信息论_p001-020.bilingual.md` 结束于 `Block codes — the (7, 4) Hamming code` 的引入段）。源文件名沿用上游切块命名 `Cover信息论`，实际所译为 MacKay 原书。</span>

<!-- ===== p021 ===== -->

> <span style="color:#7f8c8d;">原书 p.9｜§1.2：(7, 4) Hamming 码的编码规则、表 1.14、generator matrix</span>

一个 block code（分组码）是一条规则，把一个长度为 $K$ 的源比特序列 $s$ 转换成一条长度为 $N$ 比特的发送序列 $t$。为了加入冗余，我们让 $N$ 大于 $K$。在 linear block code（线性分组码）中，多出来的 $N-K$ 个比特是原来 $K$ 个比特的线性函数；这些多出来的比特称为 parity-check bits（奇偶校验比特）。线性分组码的一个例子是 (7, 4) Hamming code（Hamming 码），它对每 $K = 4$ 个源比特发送 $N = 7$ 个比特。

[Figure 1.13：用三个相交的圆表示 (7, 4) Hamming 码编码的图示。(a) 三个圆两两相交，七个位置分别放 $t_1,t_2,t_3,t_4,t_5,t_6,t_7$——四个源比特 $s_1s_2s_3s_4$ 放在两两相交的中央区域（图中标 $s_1\ s_3\ s_2$ 与 $t_7$、$st$ 一带），三个 parity-check bits 放在三个圆各自只属于本部的那一块。(b) 一个具体例子：源比特取 $s = 1000$ 时的发送码字。它演示的是：每个 parity-check bit 恰好属于一个圆，因此每个圆给出一个 parity constraint（奇偶约束），三个圆给出三个约束。]

这个码的编码操作如图 1.13 所示。我们把七个发送比特安排在三个相交的圆里。前四个发送比特 $t_1t_2t_3t_4$ 被设为等于四个源比特 $s_1s_2s_3s_4$。parity-check bits（奇偶校验比特）$t_5t_6t_7$ 被设为使得每个圆内的 parity（奇偶性）都是 even（偶）：第一个奇偶校验比特是前三个源比特的奇偶性（也就是说，如果这三个比特之和为偶，它就是 0，如果和为奇，它就是 1）；第二个是后三个源比特的奇偶性；第三个奇偶比特是源比特一、三、四的奇偶性。

作为例子，图 1.13b 给出了 $s = 1000$ 情形下的发送码字。表 1.14 给出了四个源比特的 $2^{4} =$ 十六种取法各自生成的码字。这些码字有一个特殊性质：任意两个码字之间至少有三个比特不同。

[Table 1.14：(7, 4) Hamming 码的十六个码字 $\{t\}$，按源比特 $s$ 的取值列出：`0000`→`0000000`、`0001`→`0001011`、`0010`→`0010111`、`0011`→`0011100`、`0100`→`0100110`、`0101`→`0101101`、`0110`→`0110001`、`0111`→`0111010`、`1000`→`1000101`、`1001`→`1001110`、`1010`→`1010010`、`1011`→`1011001`、`1100`→`1100011`、`1101`→`1101000`、`1110`→`1110100`、`1111`→`1111111`。它演示的是：任意一对码字之间至少相差三个比特（即 minimum distance（最小距离）为 3），这正是这个码能纠正任意单个比特错误的原因。]

因为 Hamming 码是线性码，它可以用矩阵简洁地写出来。发送码字 $t$ 由源序列 $s$ 通过一个线性操作得到：

```math
t = G^{T}s, \qquad (1.25)
```

其中 $G$ 是该码的 generator matrix（生成矩阵），

```math
G^{T} =
\begin{bmatrix}
1 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 \\
1 & 1 & 1 & 0 \\
0 & 1 & 1 & 1 \\
1 & 0 & 1 & 1
\end{bmatrix}, \qquad (1.26)
```

而编码操作 (1.25) 使用 modulo-2 arithmetic（模 2 算术，$1+1=0$、$0+1=1$ 等等）。

在编码操作 (1.25) 中，我假定了 $s$ 与 $t$ 是 column vector（列向量）。如果它们改为 row vector（行向量），那么这个方程就换成

```math
t = sG, \qquad (1.27)
```

<!-- ===== p022 ===== -->

> <span style="color:#7f8c8d;">原书 p.10｜generator matrix 的行向量解读、(7, 4) Hamming 码的解码问题</span>

其中

```math
G =
\begin{bmatrix}
1 & 0 & 0 & 0 & 1 & 0 & 1 \\
0 & 1 & 0 & 0 & 1 & 1 & 1 \\
0 & 0 & 1 & 0 & 1 & 1 & 0 \\
0 & 0 & 0 & 1 & 0 & 1 & 1
\end{bmatrix}. \qquad (1.28)
```

> <span style="color:#7f8c8d;">边注：我觉得右乘 (1.25) 比左乘 (1.27) 更好理解。不过许多编码理论的教材采用左乘的约定 (1.27–1.28)。</span>

generator matrix (1.28) 的各行可以看作是在一个七维二进制空间中定义了四个 basis vector（基向量）。十六个码字由这些向量的全部可能 linear combination（线性组合）得到。

### Decoding the (7, 4) Hamming code（(7, 4) Hamming 码的解码）

当我们发明一个更复杂的编码器 $s \to t$ 时，解码接收向量 $r$ 的任务就不那么直截了当了。记住：任何一个比特都可能被翻转，包括 parity bits（奇偶校验比特）。

如果我们假设信道是 binary symmetric channel（二元对称信道）、并且所有源向量等概率，那么 optimal decoder（最优解码器）所找的源向量 $s$，是使编码 $t(s)$ 与接收向量 $r$ 在最少比特上不同的那个。[为什么是这样，请参见 likelihood（似然）函数 (1.23)。]我们可以通过度量 $r$ 与表 1.14 中十六个码字各自的距离，然后挑最近的那个，来解这个解码问题。有没有更高效的办法来找出最可能的源向量？

### Syndrome decoding for the Hamming code（Hamming 码的 syndrome 解码）

对 (7, 4) Hamming 码，解码问题有一个图形化的解法，它基于编码图 1.13。

作为第一个例子，让我们假设传输的是 $t = 1000101$，而噪声翻转了第二个比特，于是接收向量是 $r = 1000101 \oplus 0100000 = 1100101$。我们把接收向量按图 1.15a 写进三个圆里，然后看这三个圆各自的奇偶性是否为偶。奇偶性不是偶的那些圆在图 1.15b 中用虚线画出。解码任务是找出能解释这些奇偶规则违反的最小翻转比特集合。[违反 parity checks（奇偶校验）的模式称为 syndrome（伴随式），可以写成一个二进制向量——例如在图 1.15b 中，syndrome 是 $z = (1, 1, 0)$，因为前两个圆「不高兴」（奇偶性为 1），而第三个圆「高兴」（奇偶性为 0）。]

为了完成解码任务，我们问这个问题：我们能不能找到一个唯一的比特，它位于所有「不高兴」的圆之内、并且位于所有「高兴」的圆之外？如果能，那么翻转这个比特就能解释所观察到的 syndrome。在图 1.15b 所示的情形中，比特 $r_2$ 位于两个不高兴的圆之内、且位于那个高兴的圆之外；没有其他单个比特具有这个性质，所以 $r_2$ 是唯一能够解释该 syndrome 的单个比特。

让我们再做几个例子。图 1.15c 展示了当某个奇偶校验比特 $t_5$ 被噪声翻转时会发生什么。只有一个校验被违反。只有 $r_5$ 位于这个不高兴的圆之内、且位于另外两个高兴的圆之外，所以 $r_5$ 被认定为唯一能够解释该 syndrome 的单个比特。

如果中间那个比特 $r_3$ 被接收为翻转的，图 1.15d 表明三个校验全被违反；只有 $r_3$ 位于三个圆之内，所以 $r_3$ 被认定为可疑比特。

<!-- ===== p023 ===== -->

> <span style="color:#7f8c8d;">原书 p.11｜图 1.15、算法 1.16（syndrome 查表）、两比特错误的情形、一般线性码的 syndrome 解码</span>

[Figure 1.15：(7, 4) Hamming 码解码的图示（五幅小图 (a)–(e)）。(a) 把接收向量写进图 1.13 的那三个相交圆里。(b)(c)(d) 分别对应「发送向量如图 1.13b、且某个比特被翻转」的情形，被违反的 parity checks 用虚线圆高亮；每幅图中标注出的那一个比特（$r_2$、$r_5$、$r_3$）就是最能解释该 syndrome 的可疑比特，而它恰好就是真正被翻转的比特。(e) 两个比特 $s_3$ 与 $t_7$ 被翻转的情形；(e') 是解码算法的输出——最可能的可疑比特被判为 $r_2$（图中画圈标出）。它演示的是：seven 个比特中总有一个比特最能解释每一种 syndrome，即每一种「违反/满足」的模式；一对一错误时它就是真正出错的比特，而对某些两比特错误它会给出错误答案。]

[Algorithm 1.16：(7, 4) Hamming 码 optimal decoder（最优解码器）在假设 binary symmetric channel（二元对称信道）、噪声水平 $f$ 很小的前提下的动作表。按 syndrome $z$（列出各项奇偶校验是否被违反，违反 1、满足 0，顺序依次为 $r_5, r_6, r_7$ 所对应的校验）查表：$z = 000$ 时无动作；$z = 001$ 时翻转 $r_7$；$010$ 时翻转 $r_6$；$011$ 时翻转 $r_4$；$100$ 时翻转 $r_5$；$101$ 时翻转 $r_1$；$110$ 时翻转 $r_2$；$111$ 时翻转 $r_3$。它演示的是：七个非零 syndrome 与七种单比特错误模式一一对应，所以查表即可解码。]

如果你试着翻转这七个比特中的任何一个，你会发现每种情形得到的 syndrome 都不同——七个非零 syndrome，每个比特一个。还有一个 syndrome，就是全零 syndrome。所以，如果信道是噪声水平 $f$ 很小的 binary symmetric channel（二元对称信道），那么正如算法 1.16 所示，最优解码器根据 syndrome 最多翻转一个比特。每个 syndrome 也可能由别的噪声模式造成，但任何具有同一 syndrome 的其他噪声模式必定更不可能，因为它涉及更多次噪声事件。

如果噪声实际上翻转了不止一个比特，会怎样？图 1.15e 展示了两个比特 $r_3$ 与 $r_7$ 被接收为翻转时的情形。syndrome 是 $110$，它使我们怀疑单个比特 $r_2$；于是我们的最优解码算法翻转这个比特，得到一个含三个错误的解码模式，如图 1.15e' 所示。如果我们使用最优解码算法，任何两比特的错误模式都会导致一个含三个错误的七比特解码向量。

### General view of decoding for linear codes: syndrome decoding（线性码解码的一般观点：syndrome 解码）

我们也可以用矩阵来表述线性码的解码问题。前四个接收比特 $r_1r_2r_3r_4$ 自称是那四个源比特；接收比特 $r_5r_6r_7$ 自称是源比特的奇偶性，其定义由 generator matrix $G$ 给出。我们针对接收比特 $r_1r_2r_3r_4$ 算出三个 parity-check bits，再看它们是否与那三个接收比特 $r_5r_6r_7$ 相符。这两个三元组之间的差（模 2）称为接收向量的 syndrome（伴随式）。如果 syndrome 为零——如果三个奇偶校验都「高兴」——那么接收向量就是一个码字，最可能的解码结果就是

<!-- ===== p024 ===== -->

> <span style="color:#7f8c8d;">原书 p.12｜parity-check matrix $H$、习题 1.4、maximum-likelihood decoder、(7, 4) Hamming 码性质小结</span>

读出它的前四个比特。如果 syndrome 非零，那么这个块的噪声序列就非零，而 syndrome 就是指向最可能错误模式的指针。

syndrome 向量的计算是一个线性操作。如果我们定义 $3\times4$ 矩阵 $P$，使方程 (1.26) 中的矩阵可以写成

```math
G^{T} =
\begin{bmatrix}
I_4 \\ P
\end{bmatrix}, \qquad (1.29)
```

其中 $I_4$ 是 $4\times4$ 的 identity matrix（单位矩阵），那么 syndrome 向量就是 $z = Hr$，其中 parity-check matrix（奇偶校验矩阵）$H$ 由 $H = \left[-P \mid I_3\right]$ 给出；在模 2 算术下 $-1 \equiv 1$，所以

```math
H = \left[P \mid I_3\right] =
\begin{bmatrix}
1 & 1 & 1 & 0 & 1 & 0 & 0 \\
0 & 1 & 1 & 1 & 0 & 1 & 0 \\
1 & 0 & 1 & 1 & 0 & 0 & 1
\end{bmatrix}. \qquad (1.30)
```

该码的所有码字 $t = G^{T}s$ 都满足

```math
Ht =
\begin{bmatrix}
0 \\ 0 \\ 0
\end{bmatrix}. \qquad (1.31)
```

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 1.4.[1 ]**</span> Prove that this is so by evaluating the $3\times4$ matrix $HG^{T}$.

由于接收向量由 $r = G^{T}s + n$ 给出，syndrome-decoding（伴随式解码）问题就是：找出满足方程

```math
Hn = z \qquad (1.32)
```

的最可能的噪声向量 $n$。

能解这个问题的解码算法称为 maximum-likelihood decoder（最大似然解码器）。我们将在后面的各章讨论这类解码问题。

### Summary of the (7, 4) Hamming code's properties（(7, 4) Hamming 码性质小结）

每一个可能的 7 比特接收向量，要么本身是一个码字，要么与某个码字只差一次翻转。

由于有三个奇偶约束，每个约束可能被违反也可能不被违反，因此共有 $2\times2\times2 = 8$ 个不同的 syndrome。它们可以分成：七个非零 syndrome——每个对应一种单比特错误模式——以及全零 syndrome，对应无噪声的情形。

<span style="color:#1e8449;">**[译注]**</span> **syndrome 把 $2^7$ 个可能接收向量压成 8 类，靠的是 $H$ 是线性映射——这就是 Strang 的维数公式在纠错码里的样子**

$z=Hr\in\mathbb{F}_2^3$。$\ker H$ 的维数是 $7-3=4$（就是那 16 个码字），而 $z$ 只取 8 个值，于是 $2^7=128$ 个接收向量被切成 8 个**大小相等**的类（每个 16 个向量），每类共享同一个 syndrome。解码器要做的只是查一张 8 行的表：$z\mapsto$ 最可能的噪声模式。

为什么这个压缩是合法的：$H(r+n)=Hr+Hn$，噪声与数据在同一条线性通道上相加，所以「接收向量长什么样」可以拆成「数据部分（被 $\ker H$ 吸收）」+「噪声部分（由 $z$ 标记）」。抽掉线性（换一个非线性码），syndrome 这个同态就没了，解码只能枚举全部 $2^7$ 个候选——这正是 §1.2 末尾「一般线性码的 syndrome 解码」能推广、而任意码不能的原因。

挂载两个真同构：① Strang 的 $\dim\ker A+\dim\operatorname{im}A=n$ 在这里就是 $4+3=7$；② 6.042J 的**等价关系与划分**：$x\sim y\iff Hx=Hy$ 是等价关系，8 个 syndrome 就是 8 个等价类，$\mathbb{F}_2^7/\ker H$ 是一个 partition——查表解码就是在 partition 上取值。这两条不是类比，是同一件事的不同语言。

坐标：§1.2 syndrome 解码（原书 p.11–13，PDF p.23–25），Algorithm 1.16 与 parity-check matrix $H=[-P\mid I_3]$；8 个 syndrome 的分类在原书 p.13。


最优解码器在 syndrome 为零时不做任何动作，否则就利用这张「非零 syndrome → 单比特错误模式」的映射表，把可疑比特翻回去。

<!-- ===== p025 ===== -->

> <span style="color:#7f8c8d;">原书 p.13｜block error 与 bit error 概率（式 1.33–1.34）、图 1.17、习题 1.5–1.8、code 性能小结</span>

如果四个解码比特 $\hat{s}_1, \hat{s}_2, \hat{s}_3, \hat{s}_4$ 不全与源比特 $s_1, s_2, s_3, s_4$ 相符，就发生了一次 decoding error（解码错误）。block error probability（块错误概率）$p_B$ 是一个块中有一个或多个解码比特未能与对应源比特相符的概率：

```math
p_B = P(\hat{s} \neq s). \qquad (1.33)
```

bit error probability（比特错误概率）$p_b$ 是一个解码比特未能与对应源比特相符的平均概率：

```math
p_b = \frac{1}{K}\sum_{k=1}^{K} P(\hat{s}^{k} \neq s^{k}). \qquad (1.34)
```

在 Hamming 码的情形中，只要噪声在七个比特的块中翻转了不止一个比特，就会发生解码错误。于是块错误概率就是块中有两个或更多比特被翻转的概率。这个概率按 $O(f^{2})$ 的规模变化，和重复码 `R3` 的误码概率一样。但要注意，Hamming 码以更高的 rate（码率）通信，$R = 4/7$。

图 1.17 展示了一幅二值图像在 binary symmetric channel（二元对称信道）上用 (7, 4) Hamming 码传输的结果。约 7% 的解码比特出错。注意这些错误是相关的：常常有两三个相邻的解码比特被翻转。

[Figure 1.17：用 (7, 4) Hamming 码把 10 000 个源比特通过 $f = 10\%$ 的 binary symmetric channel 传输的完整链路示意（`s → encoder → t → channel → r → decoder → ŝ`），并配有解码后的图像。它演示的是：与图 1.11 的 `R3` 相比，Hamming 码的码率提高到 $4/7$，但解码后的比特错误概率不降反升，约为 7%——错误还倾向于成串出现。]

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 1.5.[1 ]**</span> This exercise and the next three refer to the (7, 4) Hamming code. Decode the received strings:

(a) $r = 1101011$
(b) $r = 0110110$
(c) $r = 0100111$
(d) $r = 1111111$.

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 1.6.[2, p.17]**</span> (a) Calculate the probability of block error $p_B$ of the (7, 4) Hamming code as a function of the noise level $f$ and show that to leading order it goes as $21f^{2}$.

(b) **[$3$ ]** Show that to leading order the probability of bit error $p_b$ goes as $9f^{2}$.

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 1.7.[2, p.19]**</span> Find some noise vectors that give the all-zero syndrome (that is, noise vectors that leave all the parity checks unviolated). How many such noise vectors are there?

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 1.8.[2 ]**</span> I asserted above that a block decoding error will result whenever two or more bits are flipped in a single block. Show that this is indeed so. [In principle, there might be error patterns that, after decoding, led only to the corruption of the parity bits, with no source bits incorrectly decoded.]

### Summary of codes' performances（各种码的性能小结）

图 1.18 展示了重复码与 Hamming 码的性能。它还展示了一族线性分组码的性能，这族码是 Hamming 码的推广，称为 BCH codes（BCH 码）。

这张图表明，我们可以用线性分组码取得比重复码更好的性能；但渐近情形看上去仍然不妙。

<!-- ===== p026 ===== -->

> <span style="color:#7f8c8d;">原书 p.14｜图 1.18、习题 1.9–1.11、§1.3 开头</span>

[Figure 1.18：repetition codes、$(7,4)$ Hamming 码与 BCH codes 在 $f = 0.1$ 的 binary symmetric channel 上 error probability $p_b$ 对 rate $R$ 的关系图，左右两幅分别是线性纵轴与对数纵轴。左图纵轴 $p_b \in [0, 0.1]$，标出 $R1$、$R5$、$R3$ 与 $H(7,4)$；右图纵轴为对数刻度，标出 $H(7,4)$、$BCH(15,7)$、$BCH(31,16)$、$BCH(511,76)$、$BCH(1023,101)$。两图都标 `more useful codes`（更有用的码）指向右下方。它演示的是：BCH 码族随块长增大越来越靠近右下方（码率与 $p_b$ 同时改善），但在给定的 $R$ 上 $p_b$ 仍随块长增大而缓慢恶化——渐近上仍看不到 $p_b \to 0$ 的希望，这正是 §1.3 要问的问题。]

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 1.9.[4, p.19]**</span> Design an error-correcting code and a decoding algorithm for it, estimate its probability of error, and add it to figure 1.18. [Don't worry if you find it difficult to make a code better than the Hamming code, or if you find it difficult to find a good decoder for your code; that's the point of this exercise.]

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 1.10.[3, p.20]**</span> A (7, 4) Hamming code can correct any one error; might there be a (14, 8) code that can correct any two errors?

Optional extra: Does the answer to this question depend on whether the code is linear or nonlinear?

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 1.11.[4, p.21]**</span> Design an error-correcting code, other than a repetition code, that can correct any two errors in a block of size $N$.

## 1.3 What performance can the best codes achieve?（最好的码能达到什么性能？）

看起来，在解码后的 bit-error probability（比特错误概率）$p_b$（我们想压低它）与 rate（码率）$R$（我们想保持它大）之间有一种权衡。这种权衡如何刻画？$(R, p_b)$ 平面中哪些点是可达的？这个问题由 Claude Shannon 在他 1948 年的开创性论文中提出，在那篇论文里他既创立了 information theory（信息论）这门学科，又解决了它的大部分基本问题。

在那个时候，人们普遍相信 $(R, p_b)$ 平面中「可达」与「不可达」点之间的边界是一条经过原点的曲线 $(R, p_b) = (0,0)$；若果真如此，那么为了达到 vanishingly small（趋于零的）错误概率 $p_b$，就必须把码率相应地压到接近零。「No pain, no gain.（没有付出就没有收获。）」

然而 Shannon 证明了一个非凡的结果：可达点与不可达点之间的边界在 $R$ 轴上相交于一个非零值 $R = C$，如图 1.19 所示。对任意信道，都存在一些码，使得以非零码率通信时错误概率 $p_b$ 可以任意小。本书的前半部分（第 I–III 部分）将致力于理解这个非凡的结果，它被称为 noisy-channel coding theorem（带噪信道编码定理）。

### Example: $f = 0.1$（例：$f = 0.1$）

能以任意小的 $p_b$ 进行通信的最大码率，称为信道的 capacity（容量）。噪声水平为 $f$ 的 binary symmetric channel 的容量公式是

<!-- ===== p027 ===== -->

> <span style="color:#7f8c8d;">原书 p.15｜图 1.19、容量公式 (1.35)、Shannon 的「两碟」对话、§1.4 Summary</span>

[Figure 1.19：Shannon noisy-channel coding theorem（带噪信道编码定理）的示意图，即 $f = 0.1$ 的 binary symmetric channel 上可达 $(R, p_b)$ 区域的边界。实线曲线即 Shannon limit（Shannon 极限），曲线左侧标注 `achievable`（可达）、右侧标注 `not achievable`（不可达），曲线与 $R$ 轴交于 $R = C \simeq 0.53$；图中还标出 $R1$、$R3$、$R5$、$H(7,4)$ 等教科书码的位置；左右两幅分别为线性与对数纵轴。图注给出定界曲线的方程 $R = C/(1 - H_2(p_b))$，其中 $C$ 与 $H_2$ 由式 (1.35) 定义。它演示的是：与图 1.18 相比，$p_b \to 0$ 时 $R$ 并不趋于 0，而是趋于一个正的 $C$——所有教科书码都离这条极限曲线很远。]

```math
C(f) = 1 - H_2(f) = 1 - \left[f\log_2\frac{1}{f} + (1-f)\log_2\frac{1}{1-f}\right]; \qquad (1.35)
```

我们前面讨论的噪声水平 $f = 0.1$ 的那个信道，容量是 $C \simeq 0.53$。让我们看看这在带噪磁盘驱动器上意味着什么。重复码 `R3` 能以 $R = 1/3$ 的码率在这个信道上以 $p_b = 0.03$ 通信。所以我们知道如何从三块带噪的 1 gigabyte（吉字节）驱动器造出一块 $p_b = 0.03$ 的 1 吉字节磁盘驱动器。我们也知道如何从六十块带噪的 1 吉字节驱动器造出一块 $p_b \simeq 10^{-15}$ 的 1 吉字节驱动器（习题 1.3，p.8）。而现在 Shannon 路过，看见我们在摆弄磁盘驱动器和码，说道：

> <span style="color:#7f8c8d;">「你想达到什么性能？$10^{-15}$？你不需要六十块磁盘驱动器——你只要两块驱动器就能拿到那个性能（因为 $1/2$ 小于 $0.53$）。而如果你想要 $p_b = 10^{-18}$ 或者 $10^{-24}$ 或者随便多少，你也用两块驱动器就能做到！」</span>

[严格地说，上面这些话未必完全正确，因为正如我们将看到的，Shannon 证明他的 noisy-channel coding theorem 时研究的是块长不断增大的 block code 序列，而所需的块长可能比 1 gigabyte（我们磁盘驱动器的大小）还大；在那种情形下，Shannon 也许会说：「好吧，用那些小磁盘驱动器你做不到，但如果你有两块带噪的 1 terabyte（太字节）驱动器，你就能用它们造出一块高质量 1 太字节驱动器。」]

## 1.4 Summary（小结）

### The (7, 4) Hamming Code（(7, 4) Hamming 码）

通过在一个 7 比特的块中纳入三个 parity-check bits（奇偶校验比特），就可能检测并纠正每个块中的任意单比特错误。

### Shannon's noisy-channel coding theorem（Shannon 带噪信道编码定理）

信息可以以非零的码率、以任意小的错误概率在带噪信道上传输。

<span style="color:#1e8449;">**[译注]**</span> **这句小结故意把两条断言压成一句：$R<C$ 可行、$R>C$ 不可行——后半句才是信息论真正独特的地方**

「可以以非零的码率、以任意小的错误概率传输」只说了一半。定理的第二半是**converse**：$R>C$ 时 $P_e$ 有正下界（§10.5 给出不可达区域）。抽掉 converse，信息论就退化成「存在好码」的构造性陈述，无法回答「为什么 $f=0.1$ 时 $R_9$ 再努力也只能到 $1/9$ 而 $C\approx0.5$ 却可达」这类反直觉事实——注意 $R_9$ 的码率 $1/9\approx0.111$ 远低于 $C$，它性能差不是因为违反 capacity，而是因为**具体码没到极限**。区分「定理的上界」与「某个码的表现」是这一章最容易混的地方。

数值对照（$f=0.1$，BSC）：$C=1-H_2(0.1)=1-0.469=0.531$ bit/use；$R_9$ 用 9 次通道传 1 bit，即 $0.111$；Hamming(7,4) 是 $0.571>C$，所以它**必然**有不可消除的错误率（实际 $\approx 1.5\times10^{-2}$ 量级），这不是码设计得不好，是越界了。

挂载：6.006 里「算法下界 vs 某个算法的复杂度」是同一种区分（比较排序 $\Omega(n\log n)$ 是下界，冒泡的 $O(n^2)$ 只是某个算法）；Thomson 实分析的 $\sup$/$\max$ 之别同样在此显形。

坐标：§1.4 小结（原书 p.16，PDF p.28）；完整证明在 §10（原书 p.149–160，PDF p.161–172），converse 与 Fano 不等式见 §10.5。


<!-- ===== p028 ===== -->

> <span style="color:#7f8c8d;">原书 p.16｜§1.4 小结续、§1.5 进阶习题（习题 1.12）、§1.6 解答开始</span>

information theory（信息论）既讨论通信的局限，也讨论通信的可能性。noisy-channel coding theorem（带噪信道编码定理）——我们将在第 10 章证明它——同时断言：在高于容量的任何码率上，可靠通信是不可能的；而在直到容量的所有码率上，可靠通信都是可能的。

接下来的几章将通过讨论如何度量 information content（信息含量），以及与之紧密相关的 data compression（数据压缩）主题，为这个结果打下基础。

## 1.5 Further exercises（进阶习题）

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 1.12.[2, p.21]**</span> Consider the repetition code $R_9$. One way of viewing this code is as a concatenation of $R_3$ with $R_3$. We first encode the source stream with $R_3$, then encode the resulting output with $R_3$. We could call this code `$R_3^{2}$'. This idea motivates an alternative decoding algorithm, in which we decode the bits three at a time using the decoder for $R_3$; then decode the decoded bits from that first decoder using the decoder for $R_3$.

Evaluate the probability of error for this decoder and compare it with the probability of error for the optimal decoder for $R_9$.

Do the concatenated encoder and decoder for $R_3^{2}$ have advantages over those for $R_9$?

## 1.6 Solutions（解答）

**Solution to exercise 1.2 (p.7).（习题 1.2 的解答）** 如果三个比特的块中有两个或更多比特被翻转，`R3` 就会犯错。所以 `R3` 的误码概率是两项之和：三个比特全被翻转的概率 $f^{3}$；以及恰好两个比特被翻转的概率 $3f^{2}(1-f)$。[如果这些表达式不显然，见例 1.1（p.1）：它们就是 $P(r = 3 \mid f, N = 3)$ 与 $P(r = 2 \mid f, N = 3)$。]

```math
p_b = p_B = 3f^{2}(1-f) + f^{3} = 3f^{2} - 2f^{3}. \qquad (1.36)
```

当 $f$ 小时，这个概率由 $3f^{2}$ 这一项主导。

关于这个问题的进一步讨论，见习题 2.38（p.39）。

**Solution to exercise 1.3 (p.8).（习题 1.3 的解答）** 重复码 $R_N$ 的误码概率，由 $N/2$ 个比特被翻转的概率主导，对奇数 $N$ 它按如下规模变化：

```math
\binom{N}{N/2} f^{N/2}(1-f)^{N/2}. \qquad (1.37)
```

> <span style="color:#7f8c8d;">边注：Notation: $\lfloor N/2 \rfloor$ denotes the smallest integer greater than or equal to $N/2$.（记号：$\lfloor N/2 \rfloor$ 表示不小于 $N/2$ 的最小整数。）</span>

项 $\binom{N}{K}$ 可以用 binary entropy function（二元熵函数）来近似：

```math
\frac{1}{N+1}2^{NH_2(K/N)} \le \binom{N}{K} \le 2^{NH_2(K/N)}, \qquad (1.38)
```

其中这个近似引入的误差是 $O(N^{-1/2})$ 量级的，如方程 (1.17) 所示。于是

```math
p_b = p_B \simeq 2^{N}\left(f(1-f)\right)^{N/2} = \left(4f(1-f)\right)^{N/2}. \qquad (1.39)
```

令它等于所需的数值 $10^{-15}$，我们求得 $N \simeq \frac{2\log 10^{-15}}{\log 4f(1-f)} = 68$。

这个答案偏了一点，因为我们所用的近似高估了 $\binom{N}{K}$，而且我们没有区分 $\lfloor N/2 \rfloor$ 与 $N/2$。

<!-- ===== p029 ===== -->

> <span style="color:#7f8c8d;">原书 p.17｜习题 1.3 解答续（迭代求 $N \approx 61$）、习题 1.6 解答开始</span>

一个稍微更仔细的答案（不显式做数值计算）如下。把 $\binom{N}{K}$ 的近似取到下一阶，我们得到：

```math
\binom{N}{N/2} \simeq 2^{N}\sqrt{\frac{2}{\pi N}}. \qquad (1.40)
```

这个近似可以从精确版的 Stirling 近似 (1.12) 证明，也可以通过考虑 $p = 1/2$ 的 binomial distribution（二项分布）并注意到

```math
1 = \sum_{K}\binom{N}{K}2^{-N} \simeq \binom{N}{N/2}2^{-N}\sum_{r=-N/2}^{N/2} e^{-r^{2}/2\sigma^{2}} \simeq \binom{N}{N/2}2^{-N}\sqrt{2\pi\sigma^{2}}, \qquad (1.41)
```

其中 $\sigma^{2} = N/4$，由此得到方程 (1.40)。在这一项里，$\lfloor N/2 \rfloor$ 与 $N/2$ 的区别并不重要，因为 $\binom{N}{K}$ 在 $K = N/2$ 处取最大值。

于是（对奇数 $N$）误码概率的主导阶为

```math
p_b \simeq N\binom{N}{(N+1)/2} f^{(N+1)/2}(1-f)^{(N-1)/2} \qquad (1.42)
```

```math
\simeq 2^{N}\sqrt{\frac{2}{\pi N/2}}\; f\left[f(1-f)\right]^{(N-1)/2} \simeq \frac{1}{\sqrt{\pi N/8}}\, f\left[4f(1-f)\right]^{(N-1)/2}. \qquad (1.43)
```

方程 $p_b = 10^{-15}$ 可以写成

```math
\frac{(N-1)}{2} \simeq \frac{\log 10^{-15} + \log\sqrt{\pi N/8}}{\log 4f(1-f)}, \qquad (1.44)
```

> <span style="color:#7f8c8d;">边注：In equation (1.44), the logarithms can be taken to any base, as long as it's the same base throughout. In equation (1.45), I use base 10.（在方程 (1.44) 中，对数可以取任意底，只要全式底数一致。在方程 (1.45) 中我用以 10 为底。）</span>

它可以对 $N$ 迭代求解，第一次迭代从 $\hat{N}^{(1)} = 68$ 开始：

```math
\frac{(\hat{N}^{(2)} - 1)}{2} \simeq \frac{-15 + 1.7}{-0.44} \simeq 29.9 \quad \Rightarrow \quad \hat{N}^{(2)} \simeq 60.9. \qquad (1.45)
```

这个答案被证明是稳定的，所以 $N \simeq 61$ 就是使 $p_b \simeq 10^{-15}$ 的块长。

**Solution to exercise 1.6 (p.13).（习题 1.6 的解答）**

(a) Hamming 码的块错误概率是六项之和——即一个块中出现 2、3、4、5、6 或 7 个错误的概率。

```math
p_B = \sum_{r=2}^{7}\binom{7}{r} f^{r}(1-f)^{7-r}. \qquad (1.46)
```

到主导阶，它按如下规模变化：

```math
p_B \simeq \binom{7}{2} f^{2} = 21f^{2}. \qquad (1.47)
```

(b) Hamming 码的比特错误概率小于块错误概率，因为一次块错误很少会破坏解码块中的所有比特。主导阶行为可以通过考察最可能的情形——噪声向量的 weight（重量）为二——的结果来得到。解码器会错误地再翻转第三个比特，于是被修改过的接收向量（长度 7）与发送向量在三个比特上不同。也就是说，如果我们对全部七个比特取平均，那么一个随机选中的比特被翻转的概率，到主导阶，是块错误概率的 $3/7$ 倍。现在，我们真正关心的是

<!-- ===== p030 ===== -->

> <span style="color:#7f8c8d;">原书 p.18｜习题 1.6 解答续、Hamming 码的对称性证明（式 1.49–1.53）</span>

一个源比特被翻转的概率。在这三个被翻转的比特中，parity bits（奇偶校验比特）与源比特谁更可能？还是说当噪声向量重量为二时，七个比特同样可能被破坏？Hamming 码在它对这七个比特提供的保护上，实际上是完全对称的（假设是 binary symmetric channel（二元对称信道））。[这个对称性可以这样证明：说明一个奇偶校验比特的角色可以与一个源比特交换，而所得出的码仍然是一个 (7, 4) Hamming 码；见下文。]任何一个比特最终被破坏的概率，对全部七个比特都相同。所以（对源比特而言的）比特错误概率，就是块错误概率的七分之三。

```math
p_b \simeq \frac{3}{7}p_B \simeq 9f^{2}. \qquad (1.48)
```

### Symmetry of the Hamming (7, 4) code（Hamming (7, 4) 码的对称性）

为了证明 (7, 4) 码对所有比特的保护是均等的，我们从 parity-check matrix（奇偶校验矩阵）

```math
H =
\begin{bmatrix}
1 & 1 & 1 & 0 & 1 & 0 & 0 \\
0 & 1 & 1 & 1 & 0 & 1 & 0 \\
1 & 0 & 1 & 1 & 0 & 0 & 1
\end{bmatrix}. \qquad (1.49)
```

出发。若用 permutation（置换）$(t_1t_2t_3t_4t_5t_6t_7) \to (t_5t_2t_3t_4t_1t_6t_7)$ 重排这七个比特，则七个发送比特之间的对称性最容易看出来。于是我们可以把 $H$ 重写为：

```math
H =
\begin{bmatrix}
1 & 1 & 1 & 0 & 1 & 0 & 0 \\
0 & 1 & 1 & 1 & 0 & 1 & 0 \\
0 & 0 & 1 & 1 & 1 & 0 & 1
\end{bmatrix}. \qquad (1.50)
```

现在，如果我们取 $t$ 所满足的任意两个奇偶约束并把它们相加，就得到另一个奇偶约束。例如，第一行断言 $t_5 + t_2 + t_3 + t_1 = \text{even}$，第二行断言 $t_2 + t_3 + t_4 + t_6 = \text{even}$，而这两个约束之和是

```math
t_5 + 2t_2 + 2t_3 + t_1 + t_4 + t_6 = \text{even}; \qquad (1.51)
```

我们可以丢掉 $2t_2$ 与 $2t_3$ 这两项，因为无论 $t_2$、$t_3$ 取什么，它们都是偶的；于是我们推出了奇偶约束 $t_5 + t_1 + t_4 + t_6 = \text{even}$，如果愿意的话，我们可以把它作为第四行加进奇偶校验矩阵。[满足 $Ht = 0$ 的向量集合不会改变。]于是我们定义

```math
H =
\begin{bmatrix}
1 & 1 & 1 & 0 & 1 & 0 & 0 \\
0 & 1 & 1 & 1 & 0 & 1 & 0 \\
0 & 0 & 1 & 1 & 1 & 0 & 1 \\
1 & 0 & 0 & 1 & 1 & 1 & 0
\end{bmatrix}. \qquad (1.52)
```

第四行是上面两行之和（模二）。注意第二、三、四行都是第一行的 cyclic shifts（循环移位）。如果在加入这第四个冗余约束之后，我们把第一个约束丢掉，就得到一个新的奇偶校验矩阵 $H'$：

```math
H' =
\begin{bmatrix}
0 & 1 & 1 & 1 & 0 & 1 & 0 \\
0 & 0 & 1 & 1 & 1 & 0 & 1 \\
1 & 0 & 0 & 1 & 1 & 1 & 0
\end{bmatrix}, \qquad (1.53)
```

它对所有码字仍然满足 $H't = 0$，而且它看上去就像 (1.50) 中起始的 $H$，只不过所有列都向右移动了一

<!-- ===== p031 ===== -->

> <span style="color:#7f8c8d;">原书 p.19｜对称性证明续、cyclic codes、习题 1.7 与 1.9 解答（图 1.20）</span>

位，而最右边那一列从左端重新出现（各列的一个 cyclic permutation（循环置换））。

这就建立了七个比特之间的对称性。把上述步骤再重复五次，我们可以为同一个原始码一共造出七个不同的 $H$ 矩阵，每一个都把各个比特指派到不同的角色上。

我们也可以为这个码构造超级冗余的七行奇偶校验矩阵

```math
H'' =
\begin{bmatrix}
1 & 1 & 1 & 0 & 1 & 0 & 0 \\
0 & 1 & 1 & 1 & 0 & 1 & 0 \\
0 & 0 & 1 & 1 & 1 & 0 & 1 \\
1 & 0 & 0 & 1 & 1 & 1 & 0 \\
0 & 1 & 0 & 0 & 1 & 1 & 1 \\
1 & 0 & 1 & 0 & 0 & 1 & 1 \\
1 & 1 & 0 & 1 & 0 & 0 & 1
\end{bmatrix}. \qquad (1.54)
```

这个矩阵是「冗余的」，意思是它的各行张成的空间只有三维，而不是七维。

这个矩阵也是一个 cyclic matrix（循环矩阵）。每一行都是第一行的循环置换。

> <span style="color:#2471a3;">**[definition]**</span> <span style="color:#c0392b">**Definition（定义）——Cyclic codes（循环码）.**</span> 如果在比特 $t_1 \ldots t_N$ 上存在某种排序，使得一个线性码具有循环的奇偶校验矩阵，那么这个码就被称为 cyclic code（循环码）。
>
> 这类码的码字也具有循环性质：一个码字的任意循环置换仍是一个码字。
>
> 例如，Hamming (7, 4) 码在按上面那种方式排序比特时，由码字 `1110100` 与 `1011000` 的全部七个循环移位、以及码字 `0000000` 与 `1111111` 组成。

循环码是纠错码代数方法的基石。不过本书后面不会再使用它们，因为它们已经被 sparse-graph codes（稀疏图码）取代了（第 VI 部分）。

**Solution to exercise 1.7 (p.13).（习题 1.7 的解答）** 有十五个非零噪声向量给出全零 syndrome；它们恰好就是 Hamming 码的十五个非零码字。注意：由于 Hamming 码是线性的，任意两个码字之和仍是码字。

### Graphs corresponding to codes（与码对应的图）

[Figure 1.20：(7, 4) Hamming 码的图表示：7 个圆代表 bit nodes（比特节点），3 个方块代表 parity-check nodes（奇偶校验节点）；每个方块与它那一个奇偶校验所涉及的那四个比特相连，图中的边只存在于圆与方块之间。它演示的是：这个 bipartite graph（二分图）与奇偶校验矩阵 (1.30) 一一对应——方块对应 $H$ 的行，圆对应 $H$ 的列，$H$ 中的每个 1 对应一条边。]

**Solution to exercise 1.9 (p.14).（习题 1.9 的解答）** 回答这个问题时，你很可能会发现，发明新的码比给它们找到最优解码器要容易。设计码的办法有很多，下面只是其中一条思路。我们造一个与 (7, 4) Hamming 码相似、但更大的线性分组码。

许多码都可以方便地用图来表示。在图 1.13 中，我们引入了 (7, 4) Hamming 码的图形表示。如果我们把那张图中那些大圆——每一个都表示某四个特定比特的奇偶性为偶——换成与这四个比特相连的 parity-check node（奇偶校验节点），就得到如图 1.20 所示的 (7, 4) Hamming 码的 bipartite graph（二分图）表示。7 个圆是 7 个发送比特。3 个方块是奇偶校验节点（不要与 3 个奇偶校验比特混淆，后者是最外围的三个圆）。这个图是一个「二分」图，因为它的节点分成两类——比特与校验

<!-- ===== p032 ===== -->

> <span style="color:#7f8c8d;">原书 p.20｜dodecahedron code（图 1.21）、LDPC 码（图 1.22）、习题 1.10 解答开始</span>

——而边只存在于不同类的节点之间。图与码的奇偶校验矩阵 (1.30) 之间的关系很简单：每个奇偶校验节点对应 $H$ 的一行，每个比特节点对应 $H$ 的一列；$H$ 中每有一个 1，对应的一对节点之间就有一条边。

注意到线性码与图之间的这层联系之后，发明线性码的一种办法就是直接去想一个二分图。例如，把一个 dodecahedron（正十二面体）的顶点称为奇偶校验节点，并在正十二面体的每条棱上放一个发送比特，就得到一个漂亮的二分图。这个构造定义了一个奇偶校验矩阵，其中每一列的 weight（重量）为 2，每一行的重量为 3。[一个二进制向量的 weight（重量）是它所含 1 的个数。]

[Figure 1.21：定义 (30, 11) dodecahedron code（正十二面体码）的图。30 个圆是 30 个发送比特（放在正十二面体的棱上），20 个三角形是 20 个奇偶校验（对应顶点）。它演示的是：每个比特恰好参与两个校验（列重 2），每个校验恰好涉及三个比特（行重 3）；其中有一个奇偶校验是冗余的，所以独立约束只有 19 个。]

[Figure 1.22：一个 rate-1/4（码率 1/4）的 low-density parity-check code（低密度奇偶校验码，Gallager 码）的图，块长 $N = 16$，奇偶校验约束 $M = 12$。每个白圆代表一个发送比特，每个比特参与 $j = 3$ 个由方块表示的约束，节点之间的边是随机放置的。它演示的是：好的线性码其图通常比正十二面体的图纠缠得多，无法平铺在平面上。（更多内容见第 47 章。）]

这个码有 $N = 30$ 个比特，看起来有 $M_{\text{apparent}} = 20$ 个奇偶校验约束。实际上只有 $M = 19$ 个独立约束；第 20 个约束是冗余的（也就是说，如果 19 个约束被满足，第 20 个就自动被满足）；因此源比特数目是 $K = N - M = 11$。这个码是一个 (30, 11) 码。

为这个码找到解码算法很难，但我们可以通过找出它最低重量的码字来估计它的错误概率。如果我们把原正十二面体某一个面周围的所有比特都翻转，那么所有奇偶校验都会被满足；所以这个码有 12 个重量为 5 的码字，每个面对应一个。既然最低重量的码字重量为 5，我们就说这个码的 distance（距离）为 $d = 5$；(7, 4) Hamming 码的距离为 3，能够纠正所有的单比特翻转错误。距离为 5 的码可以纠正所有双比特翻转错误，但有一些三比特翻转错误它纠正不了。所以这个码的错误概率（假设是 binary symmetric channel（二元对称信道））至少对低噪声水平 $f$ 而言，将由一个 $f^{3}$ 阶的项主导，或许大致是

```math
12\binom{5}{3} f^{3}(1-f)^{27}. \qquad (1.55)
```

当然，并没有义务去造那些图能够像这个码一样画在平面上的码；最好的线性码虽然有简洁的图描述，但它们的图更纠缠，就像图 1.22 那个微小的 (16, 4) 码所展示的那样。

此外，也没有理由只固守线性码；确实有些 nonlinear codes（非线性码）——其码字不能由像 $Ht = 0$ 这样的线性方程定义——具有非常好的性质。但是非线性码的编码与解码是更棘手的任务。

**Solution to exercise 1.10 (p.14).（习题 1.10 的解答）** 首先让我们假设我们造的是线性码，并用 syndrome decoding（伴随式解码）来解它。如果有 $N$ 个发送比特，那么重量不超过二的可能的错误模式数目是

```math
\binom{N}{2} + \binom{N}{1} + \binom{N}{0}. \qquad (1.56)
```

对 $N = 14$，那是 $91 + 14 + 1 = 106$ 个模式。现在，每一个可区分的错误模式都必须产生一个不同的 syndrome；而 syndrome 是一个 $M$ 比特的列表，所以 syndrome 的最大可能数目是 $2^{M}$。对一个 (14, 8) 码，$M = 6$，所以最多有 $2^{6} = 64$ 个 syndrome。重量不超过二的错误模式数目 106 大于 syndrome 的数目 64，所以我们可以立即排除存在一个能纠正两个错误的 (14, 8) 码的可能性。

<!-- ===== p033 ===== -->

> <span style="color:#7f8c8d;">原书 p.21｜计数论证（式 1.57–1.58）、习题 1.11 与 1.12 的解答（concatenated codes）</span>

同样的计数论证对非线性码也完全适用。当解码器收到 $r = t + n$ 时，它的目标是从 $r$ 同时推断出 $t$ 与 $n$。如果发送方可以从一个大小为 $S_t$ 的码中任选一个发送向量 $t$，而信道可以从一个大小为 $S_n$ 的集合中任选一个噪声向量，并且这两个选择都能从接收到的比特串 $r$（它只是至多 $2^{N}$ 个可能串之一）中恢复出来，那么必然有

```math
S_t S_n \le 2^{N}. \qquad (1.57)
```

于是，对一个 $(N, K)$ 的能纠正两个错误的码，无论线性还是非线性，都有

```math
2^{K}\left[\binom{N}{2} + \binom{N}{1} + \binom{N}{0}\right] \le 2^{N}. \qquad (1.58)
```

**Solution to exercise 1.11 (p.14).（习题 1.11 的解答）** 造能纠正多个错误的码有各种策略，我强烈建议你自己想出一两个来。

如果你的办法使用线性码，例如一个带 $M$ 个奇偶校验的码，那么记住上一题给出的计数论证会很有帮助，以便预估你可能需要多少个奇偶校验 $M$。

能纠正任意两个错误的码的例子，有 p.20 的 (30, 11) dodecahedron code（正十二面体码），以及将在 p.221 引入的 (15, 6) pentagonful code（五边形码）。关于如何从只能纠正一个错误的码造出能纠正多个错误的码，还有若干简单的想法，在 §13.7 讨论。

**Solution to exercise 1.12 (p.16).（习题 1.12 的解答）** $R_3^{2}$ 的误码概率，到主导阶，是

```math
p_b(R_3^{2}) \simeq 3\left[p_b(R_3)\right]^{2} = 3(3f^{2})^{2} + \cdots = 27f^{4} + \cdots, \qquad (1.59)
```

而 $R_9$ 的误码概率由五个比特被翻转的概率主导：

```math
p_b(R_9) \simeq \binom{9}{5} f^{5}(1-f)^{4} \simeq 126f^{5} + \cdots. \qquad (1.60)
```

因此 $R_3^{2}$ 的解码过程是次优的，因为存在重量为四的噪声向量会使它发生解码错误。

然而它的优点是所需的计算资源更小：只需记住三个比特、并数到三，而不是数到九。

这个简单的码说明了一个重要的概念。concatenated codes（级联码）在实践中被广泛使用，因为 concatenation（级联）允许用简单的编码与解码硬件来实现大的码。一些最著名的实用码就是级联码。

<!-- ===== p034 ===== -->

> <span style="color:#7f8c8d;">原书 p.22｜第 2 章 Probability, Entropy, and Inference 开篇与 §2.1(Probabilities and ensembles)</span>

# 2 Probability, Entropy, and Inference（概率、熵与推断）

本章及其姊妹章第 8 章要花一些篇幅讨论记号。正如 White Knight（白骑士）区分了歌、歌的名字、以及歌的名字的称呼（Carroll, 1998），我们有时也需要小心区分：一个 random variable（随机变量）、该随机变量的取值、以及断言该随机变量取某个特定值的 proposition（命题）。不过在任何一个具体的章节里，我都会使用尽可能简单友好的记号，即使冒着惹恼纯正读者的风险。例如，如果某件事「以概率 1 为真」，我通常就简单地说它「为真」。

[Figure 2.1：一个英语言文档中随机选取一个字母时 27 个结果上的 probability distribution（概率分布），以白色方块面积表示各结果的概率。表中列出 $i$、字母 $a_i$ 与概率 $p_i$：a 0.0575、b 0.0128、c 0.0263、d 0.0285、e 0.0913、f 0.0173、g 0.0133、h 0.0313、i 0.0599、j 0.0006、k 0.0084、l 0.0335、m 0.0235、n 0.0596、o 0.0689、p 0.0192、q 0.0008、r 0.0508、s 0.0567、t 0.0706、u 0.0334、v 0.0069、w 0.0119、x 0.0073、y 0.0164、z 0.0007、空格 0.1928（这些数值估计自 *The Frequently Asked Questions Manual for Linux*）。它演示的是：27 个可能字母（a–z 加一个空格字符 `-`）上确实存在一个高度不均匀的分布——空格的频率几乎是任何字母的三倍，而 j、q、z 的频率低到千分之一量级。]

## 2.1 Probabilities and ensembles（概率与 ensemble）

> <span style="color:#2471a3;">**[definition]**</span> <span style="color:#c0392b">**Definition（定义）：Ensemble.**</span> 一个 ensemble $X$ 是一个三元组 $(x, A_X, P_X)$，其中 outcome（结果）$x$ 是一个 random variable（随机变量）的取值，该随机变量取一组可能值之一，$A_X = \{a_1, a_2, \ldots, a_i, \ldots, a_I\}$，各值对应的概率为 $P_X = \{p_1, p_2, \ldots, p_I\}$，且 $P(x = a_i) = p_i$，$p_i \ge 0$，以及 $\sum_{a_i \in A_X} P(x = a_i) = 1$。

名字 $A$ 是「alphabet（字母表）」的助记。ensemble 的一个例子是从一个英语言文档中随机选出的一个字母。这个 ensemble 如图 2.1 所示。共有二十七个可能的字母：a–z，加上一个空格字符 `-`。

> <span style="color:#7f8c8d;">**Abbreviations（缩写）.** 有时会用更简短的记号。例如 $P(x = a_i)$ 可以写成 $P(a_i)$ 或 $P(x)$。</span>

> <span style="color:#7f8c8d;">**Probability of a subset（子集的概率）.** 如果 $T$ 是 $A_X$ 的一个子集，那么：</span>

```math
P(T) = P(x \in T) = \sum_{a_i \in T} P(x = a_i). \qquad (2.1)
```

例如，如果我们把图 2.1 中的元音定义为 $V$，即 $V = \{a, e, i, o, u\}$，那么

```math
P(V) = 0.06 + 0.09 + 0.06 + 0.07 + 0.03 = 0.31. \qquad (2.2)
```

> <span style="color:#2471a3;">**[definition]**</span> <span style="color:#c0392b">**Definition（定义）——Joint ensemble（联合 ensemble）.**</span> 一个 joint ensemble $XY$ 是一个 ensemble，其中每个 outcome 是一个有序对 $x, y$，$x \in A_X = \{a_1, \ldots, a_I\}$，$y \in A_Y = \{b_1, \ldots, b_J\}$。
> 我们把 $P(x, y)$ 称为 $x$ 与 $y$ 的 joint probability（联合概率）。
> 写有序对时逗号是可选的，所以 $xy \equiv x, y$。
> **N.B.** 在联合 ensemble $XY$ 中，两个变量未必独立。

<!-- ===== p035 ===== -->

> <span style="color:#7f8c8d;">原书 p.23｜图 2.2（bigram 分布）、marginal probability、conditional probability、例 2.1</span>

[Figure 2.2：一个英语言文档（*The Frequently Asked Questions Manual for Linux*）中 27×27 个可能的 bigrams（双字母组）$xy$ 上的概率分布，横轴为第二个字母 $y$（a–z 与空格），纵轴为第一个字母 $x$（同）。它演示的是：bigram 分布远不像单字母分布那样均匀——大部分概率质量集中在少数格子上（例如 `q` 后面几乎总是 `u`，空格前后的字母组合有强偏好），这正是「相邻字母不独立」的可视证据。]

> <span style="color:#7f8c8d;">**Marginal probability（边缘概率）.** 我们可以用求和从联合概率 $P(x, y)$ 得到边缘概率 $P(x)$：</span>

```math
P(x = a_i) = \sum_{y \in A_Y} P(x = a_i, y). \qquad (2.3)
```

同样地，用更简短的记号，$y$ 的边缘概率是：

```math
P(y) = \sum_{x \in A_X} P(x, y). \qquad (2.4)
```

### Conditional probability（条件概率）

```math
P(x = a_i \mid y = b_j) \equiv \frac{P(x = a_i, y = b_j)}{P(y = b_j)} \quad \text{if } P(y = b_j) \neq 0. \qquad (2.5)
```

[如果 $P(y = b_j) = 0$，那么 $P(x = a_i \mid y = b_j)$ 没有定义。]

我们把 $P(x = a_i \mid y = b_j)$ 读作「在 $y$ 等于 $b_j$ 的给定下，$x$ 等于 $a_i$ 的概率」。

<span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">**Example 2.1（例 2.1）**</span> joint ensemble（联合 ensemble）的一个例子，是由一个英语言文档中两个相继字母组成的有序对 $XY$。可能的 outcome 是诸如 aa、ab、ac 以及 zz 这样的有序对；在它们之中，我们可以预料 ab 与 ac 比 aa 与 zz 更可能。对两个相邻字符的联合概率分布的一个估计，以图形方式画在图 2.2 中。

这个联合 ensemble 有一个特殊性质：它的两个边缘分布 $P(x)$ 与 $P(y)$ 完全相同。它们都等于图 2.1 所示的 monogram（单字母）分布。

从这个联合 ensemble $P(x, y)$ 出发，我们可以通过分别对行与列做归一化，得到条件分布 $P(y \mid x)$ 与 $P(x \mid y)$（图 2.3）。概率 $P(y \mid x = q)$ 是在给定第一个字母是 q 时第二个字母的概率分布。正如你在图 2.3a 中所见，在给定第一个字母 $x$ 是 q 时第二个字母 $y$ 的两个最可能的取值

<!-- ===== p036 ===== -->

> <span style="color:#7f8c8d;">原书 p.24｜图 2.3（条件分布）、product rule / sum rule / Bayes' theorem、independence、习题 2.2</span>

是 u 与 `-`（空格）。（q 后面常常跟空格，因为源文档大量使用了 FAQ 这个词。）

概率 $P(x \mid y = u)$ 是在给定第二个字母 $y$ 是 u 时第一个字母 $x$ 的概率分布。正如你在图 2.3b 中所见，在给定 $y = u$ 时 $x$ 的两个最可能的取值是 n 与 o。

[Figure 2.3：条件概率分布，两幅 27×27 的图。(a) $P(y \mid x)$：每一行给出 bigram $xy$ 中给定第一个字母 $x$ 时第二个字母 $y$ 的条件分布。(b) $P(x \mid y)$：每一列给出给定第二个字母 $y$ 时第一个字母 $x$ 的条件分布。它演示的是：条件化会显著集中概率质量——例如 $x = q$ 那一行只在 u 与空格上有显著质量，$y = u$ 那一列只在 n 与 o 上有显著质量。]

我们往往不直接写出联合概率，而是用一组条件概率来定义一个 ensemble。下列概率论法则会很有用。（$H$ 表示这些概率所基于的 assumptions（假设）。）

**Product rule（乘规则）**——由条件概率的定义得到：

```math
P(x, y \mid H) = P(x \mid y, H)P(y \mid H) = P(y \mid x, H)P(x \mid H). \qquad (2.6)
```

这条规则也叫 chain rule（链规则）。

**Sum rule（和规则）**——边缘概率定义的一个改写：

```math
P(x \mid H) = \sum_{y} P(x, y \mid H) \qquad (2.7)
```

```math
= \sum_{y} P(x \mid y, H)P(y \mid H). \qquad (2.8)
```

**Bayes' theorem（Bayes 定理）**——由乘规则得到：

```math
P(y \mid x, H) = \frac{P(x \mid y, H)P(y \mid H)}{P(x \mid H)} \qquad (2.9)
```

```math
= \frac{P(x \mid y, H)P(y \mid H)}{\sum_{y'} P(x \mid y', H)P(y' \mid H)}. \qquad (2.10)
```

> <span style="color:#2471a3;">**[definition]**</span> <span style="color:#c0392b">**Definition（定义）——Independence（独立）.**</span> 两个随机变量 $X$ 与 $Y$ 独立（有时写作 $X \perp\!\!\!\perp Y$）当且仅当
>
> ```math
> P(x, y) = P(x)P(y). \qquad (2.11)
> ```

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 2.2.[1, p.40]**</span> Are the random variables X and Y in the joint ensemble of figure 2.2 independent?

<!-- ===== p037 ===== -->

> <span style="color:#7f8c8d;">原书 p.25｜例 2.3（疾病检测与 Bayes 定理）、§2.2 开头</span>

我说过，我们常常用一组条件概率来定义一个 ensemble。下面这个例子说明这个想法。

<span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">**Example 2.3（例 2.3）**</span> Jo 有一种针对某种可怕疾病的检测。我们用变量 $a$ 表示 Jo 的健康状态，用 $b$ 表示检测结果。

```math
a = 1 \equiv \text{Jo has the disease} \qquad (2.12)
```

```math
a = 0 \equiv \text{Jo does not have the disease.}
```

检测结果要么是「阳性」（$b = 1$），要么是「阴性」（$b = 0$）；这个检测的可靠度是 95%：在真正患该病的人当中，有 95% 的情形返回阳性结果；在没有患该病的人当中，有 95% 的情形得到阴性结果。最后一条背景信息是：在 Jo 这个年龄与背景的人当中，有 1% 患有该病。

好——Jo 做了检测，结果是阳性。Jo 患该病的概率是多少？

**Solution（解）** 我们把所给的各项概率都写下来。检测的可靠度给出了给定 $a$ 时 $b$ 的条件概率：

```math
\begin{aligned}
P(b=1 \mid a=1) &= 0.95, &\quad P(b=1 \mid a=0) &= 0.05, \\
P(b=0 \mid a=1) &= 0.05, &\quad P(b=0 \mid a=0) &= 0.95;
\end{aligned} \qquad (2.13)
```

而疾病的流行率告诉我们 $a$ 的边缘概率：

```math
P(a=1) = 0.01, \qquad P(a=0) = 0.99. \qquad (2.14)
```

从边缘概率 $P(a)$ 与条件概率 $P(b \mid a)$，我们可以推出联合概率 $P(a, b) = P(a)P(b \mid a)$ 以及我们感兴趣的任何其他概率。例如，由和规则，$b = 1$ 的边缘概率——得到阳性结果的概率——是

```math
P(b=1) = P(b=1 \mid a=1)P(a=1) + P(b=1 \mid a=0)P(a=0). \qquad (2.15)
```

Jo 收到了阳性结果 $b = 1$，她关心的是她患该病（即 $a = 1$）这件事有多大可能。街上的普通人可能会被这句话骗住：「这个检测的可靠度是 95%，所以 Jo 的阳性结果意味着 Jo 患该病的概率是 95%」——但这是不正确的。推断问题的正确解法要用 Bayes' theorem（Bayes 定理）来求。

```math
P(a=1 \mid b=1) = \frac{P(b=1 \mid a=1)P(a=1)}{P(b=1 \mid a=1)P(a=1) + P(b=1 \mid a=0)P(a=0)} \qquad (2.16)
```

```math
= \frac{0.95 \times 0.01}{0.95 \times 0.01 + 0.05 \times 0.99} \qquad (2.17)
```

```math
= 0.16. \qquad (2.18)
```

所以，尽管结果是阳性，Jo 患该病的概率只有 16%。

## 2.2 The meaning of probability（概率的含义）

概率可以用两种方式来使用。

概率可以描述随机实验中结果的频率，但给「频率」和「随机」这两个词下非循环的定义是个挑战——说一枚抛出硬币出现正面的频率是 $1/2$ 究竟是什么意思？如果我们说这个频率是长序列中正面的平均比例，我们就得定义「平均」；而不用一个与概率同义的词，就很难定义「平均」！我不打算去解开这个哲学上的结。

<!-- ===== p038 ===== -->

> <span style="color:#7f8c8d;">原书 p.26｜Cox axioms（Box 2.4）、Bayesian viewpoint</span>

概率也可以更一般地用来描述对不涉及随机变量的命题的相信程度——例如「在给定证据的情况下，S 先生是 S 夫人凶手的概率」（他要么是、要么不是，陪审团的职责就是评估他作案有多大可能）；「Thomas Jefferson 与他的一个奴隶生下孩子的概率」；「Shakespeare 的剧作是 Francis Bacon 写的概率」；或者举一个当代的例子，「某张支票上的某个签名是真迹的概率」。

普通人对这两种使用概率的方式都很乐意，但有些概率论书籍把概率限制为只指可重复随机实验中结果的频率。

> <span style="color:#2471a3;">**[definition]**</span> <span style="color:#c0392b">**Definition（定义）——Notation（记号）.**</span> 用 $B(x)$ 表示「对命题 $x$ 的相信程度」。$x$ 的否定（not-$x$）写作 $\bar{x}$。对条件命题「在假定命题 $y$ 为真的前提下 $x$」的相信程度，用 $B(x \mid y)$ 表示。
>
> **Axiom 1（公理 1）.** 相信程度可以排序；如果 $B(x)$ 比 $B(y)$「大」，且 $B(y)$ 比 $B(z)$「大」，那么 $B(x)$ 比 $B(z)$「大」。[推论：相信程度可以映射到实数上。]
>
> **Axiom 2（公理 2）.** 对命题 $x$ 及其否定 $\bar{x}$ 的相信程度是相互关联的。存在一个函数 $f$ 使得
>
> ```math
> B(\bar{x}) = f\left[B(x)\right].
> ```
>
> **Axiom 3（公理 3）.** 对命题 $x, y$ 的合取（$x$ 且 $y$）的相信程度，与对条件命题 $x \mid y$ 的相信程度、以及对命题 $y$ 的相信程度相互关联。存在一个函数 $g$ 使得
>
> ```math
> B(x, y) = g\left[B(x \mid y), B(y)\right].
> ```
>
> <span style="color:#7f8c8d;">Box 2.4 图注：The Cox axioms（Cox 公理）。如果一组信念满足这些公理，那么它们可以被映射到满足 $P(\text{false}) = 0$、$P(\text{true}) = 1$、$0 \le P(x) \le 1$ 以及概率诸规则的概率上：$P(\bar{x}) = 1 - P(x)$，以及 $P(x, y) = P(x \mid y)P(y)$。（Cox, 1946）</span>

尽管如此，只要相信程度满足称为 Cox axioms（Cox 公理）的简单一致性规则（Cox, 1946）（图 2.4），它们就可以被映射到概率上。因此概率可以用来描述 assumptions（假设），也可以用来描述在这些假设之下的 inferences（推断）。概率的规则保证：如果两个人作出相同的假设并收到相同的数据，那么他们会得出完全相同的结论。这种把概率更一般地用来量化信念的做法，称为 Bayesian viewpoint（Bayesian 观点）。它也被称为概率的主观解释，因为这些概率依赖于假设。拥护用 Bayesian 方法做数据建模与模式识别的人并不把这种主观性看作缺陷，因为在他们看来，

> 你不作假设就无法做推断。

本书会不时把 Bayesian 方法是有意义的这一点当作理所当然，但要提醒读者，这并不是一个已被普遍接受的立场——20 世纪的大部分时间里，统计学领域被非 Bayesian 方法所主导，在那些方法中概率只允许描述随机变量。两种方法之间的巨大差别在于：

<!-- ===== p039 ===== -->

> <span style="color:#7f8c8d;">原书 p.27｜§2.3 Forward probabilities and inverse probabilities、习题 2.4 与 2.5、例 2.6</span>

Bayesian 派也使用概率来描述推断。

## 2.3 Forward probabilities and inverse probabilities（正向概率与逆向概率）

概率计算常常落入两类之一：forward probability（正向概率）与 inverse probability（逆向概率）。下面是一个正向概率问题的例子：

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 2.4.[2, p.40]**</span> An urn contains $K$ balls, of which $B$ are black and $W = K - B$ are white. Fred draws a ball at random from the urn and replaces it, $N$ times.

(a) What is the probability distribution of the number of times a black ball is drawn, $n_B$?

(b) What is the expectation of $n_B$? What is the variance of $n_B$? What is the standard deviation of $n_B$? Give numerical answers for the cases $N = 5$ and $N = 400$, when $B = 2$ and $K = 10$.

正向概率问题涉及一个 generative model（生成模型），它描述一个被假定会产生某些数据的 process（过程）；任务是计算某个依赖于该数据的量的概率分布或期望。下面是另一个正向概率问题的例子：

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 2.5.[2, p.40]**</span> An urn contains $K$ balls, of which $B$ are black and $W = K - B$ are white. We define the fraction $f_B \equiv B/K$. Fred draws $N$ times from the urn, exactly as in exercise 2.4, obtaining $n_B$ blacks, and computes the quantity

```math
z = \frac{(n_B - f_B N)^{2}}{N f_B(1 - f_B)}. \qquad (2.19)
```

What is the expectation of $z$? In the case $N = 5$ and $f_B = 1/5$, what is the probability distribution of $z$? What is the probability that $z < 1$? [Hint: compare $z$ with the quantities computed in the previous exercise.]

与正向概率问题一样，inverse probability（逆向概率）问题也涉及一个过程的生成模型，但不是计算该过程所产生的某个量的概率分布，而是计算该过程中一个或多个未被观察的变量在给定被观察变量下的条件概率。这必然要用到 Bayes' theorem（Bayes 定理）。

<span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">**Example 2.6（例 2.6）**</span> 有十一个坛子，用 $u \in \{0, 1, 2, \ldots, 10\}$ 标号，每个坛子里装有十个球。坛子 $u$ 装有 $u$ 个黑球与 $10 - u$ 个白球。Fred 随机选一个坛子 $u$，从该坛子有放回地抽取 $N$ 次，得到 $n_B$ 个黑球与 $N - n_B$ 个白球。Fred 的朋友 Bill 在一旁看着。如果 $N = 10$ 次抽取之后已经抽到了 $n_B = 3$ 个黑球，那么在 Bill 看来，Fred 所用的坛子是坛子 $u$ 的概率是多少？（Bill 不知道 $u$ 的取值。）

**Solution（解）** 随机变量 $u$ 与 $n_B$ 的联合概率分布可以写成

```math
P(u, n_B \mid N) = P(n_B \mid u, N)P(u). \qquad (2.20)
```

从 $u$ 与 $n_B$ 的联合概率，我们可以得到给定 $n_B$ 时 $u$ 的条件分布：

```math
P(u \mid n_B, N) = \frac{P(u, n_B \mid N)}{P(n_B \mid N)} \qquad (2.21)
```

```math
= \frac{P(n_B \mid u, N)P(u)}{P(n_B \mid N)}. \qquad (2.22)
```

<!-- ===== p040 ===== -->

> <span style="color:#7f8c8d;">原书 p.28｜图 2.5 与 2.6、后验概率的计算、inverse probability 的术语</span>

[Figure 2.5：Bill 与 Fred 的坛子问题中 $u$ 与 $n_B$ 的联合概率（$N = 10$ 次抽取后），横轴为 $n_B = 0 \ldots 10$，纵轴为 $u = 0 \ldots 10$。它演示的是：联合概率按二维网格分布，$u$ 的边缘概率是各行的和（每行都相同，均为 $1/11$），而第 3 列（$n_B = 3$）归一化后给出图 2.6 的后验分布。]

$u$ 的边缘概率是 $P(u) = \frac{1}{11}$，对所有 $u$ 成立。你解习题 2.4（p.27）时已经写出了给定 $u$ 与 $N$ 时 $n_B$ 的概率 $P(n_B \mid u, N)$。[你确实在做那些强烈推荐的习题，对吧？]如果我们定义 $f_u \equiv u/10$，那么

```math
P(n_B \mid u, N) = \binom{N}{n_B} f_u^{n_B}(1 - f_u)^{N - n_B}. \qquad (2.23)
```

分母 $P(n_B \mid N)$ 呢？这是 $n_B$ 的边缘概率，我们可以用和规则得到它：

```math
P(n_B \mid N) = \sum_{u} P(u, n_B \mid N) = \sum_{u} P(u)P(n_B \mid u, N). \qquad (2.24)
```

所以给定 $n_B$ 时 $u$ 的条件概率是

```math
P(u \mid n_B, N) = \frac{P(u)P(n_B \mid u, N)}{P(n_B \mid N)} \qquad (2.25)
```

```math
= \frac{1}{P(n_B \mid N)} \cdot \frac{1}{11}\binom{N}{n_B} f_u^{n_B}(1 - f_u)^{N - n_B}. \qquad (2.26)
```

这个条件分布可以通过把图 2.5 的第 3 列归一化得到，画在图 2.6 中。归一化常数，即 $n_B$ 的边缘概率，是 $P(n_B = 3 \mid N = 10) = 0.083$。后验概率 (2.26) 对所有的 $u$ 都成立，包括端点 $u = 0$ 与 $u = 10$，那里分别有 $f_u = 0$ 与 $f_u = 1$。给定 $n_B = 3$ 时 $u = 0$ 的后验概率等于零，因为如果 Fred 是从坛子 0 里抽，那不可能抽到任何黑球。$u = 10$ 的后验概率同样是零，因为那个坛子里没有白球。其余的假设 $u = 1, 2, \ldots, 9$ 都有非零的后验概率。

[Figure 2.6：给定 $n_B = 3$、$N = 10$ 时 $u$ 的条件概率（即后验概率），横轴为 $u = 0 \ldots 10$，纵轴为概率。表中列出 $u$ 与 $P(u \mid n_B = 3, N = 10)$：0 为 0、1 为 0.063、2 为 0.22、3 为 0.29、4 为 0.24、5 为 0.13、6 为 0.047、7 为 0.0099、8 为 0.00086、9 为 0.0000096、10 为 0。它演示的是：数据把后验质量集中在 $u = 3$ 附近（与观测到的 3 个黑球相符），而 $u = 0$ 与 $u = 10$ 这两个端点被数据彻底排除。]

### Terminology of inverse probability（逆向概率的术语）

在逆向概率问题中，给 Bayes' theorem 中出现的那些概率起名字会很方便。在方程 (2.25) 中，我们把边缘概率 $P(u)$ 称为 $u$ 的 prior probability（先验概率），而 $P(n_B \mid u, N)$ 称为 $u$ 的 likelihood（似然）。要注意，likelihood 与 probability 这两个词并不是同义词。量 $P(n_B \mid u, N)$ 同时是 $n_B$ 与 $u$ 的函数。对固定的 $u$，$P(n_B \mid u, N)$ 定义了 $n_B$ 上的一个概率。对固定的 $n_B$，$P(n_B \mid u, N)$ 定义了 $u$ 的 likelihood（似然）。
