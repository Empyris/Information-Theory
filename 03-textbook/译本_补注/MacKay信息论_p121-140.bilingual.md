# 第 6 章 Stream Codes（流码）· 双语精译

> 源书：David J.C. MacKay, *Information Theory, Inference, and Learning Algorithms*（Cambridge University Press 2003, Version 7.2）
>
> **本块对应原书 p109–p128**（PDF 页码 = 书内页码 + 12，即本文件 p121–p140 逐页映射书内 p109–p128）。
> 覆盖范围：Chapter 6 *Stream Codes* 全章 —— 6.1 guessing game、6.2 arithmetic codes、6.3 further applications、6.4 Lempel-Ziv coding、6.5 demonstration、6.6 summary、6.7–6.8 exercises、6.9 solutions（开头部分）。
>
> <span style="color:#7f8c8d">术语约定：核心信息论术语首现给 `English（中文）`，之后一律使用 English 原词（entropy / relative entropy / evidence / posterior / likelihood 等按 MacKay 体系，不用 Cover & Thomas 的 typical set / AEP / entropy rate）。公式行内 `$...$`，块级用三反引号 math 围栏；图、表、算法一律以 `[Figure N：…]` / `[Table N：…]` / `[Algorithm N：…]` 保留。边注（marginal）用灰字。</span>

<!-- ===== p121 ===== -->
<span style="color:#7f8c8d">书内 p109 ｜ About Chapter 6（第 6 章导读）</span>

#### 关于第 6 章（About Chapter 6）

在读第 6 章之前，你应当已经读过上一章（第 5 章 Symbol Codes），并且动手做过其中大部分习题。

我们还会用到一些 Bayesian modelling（贝叶斯建模）的想法，它们出现在 exercise 2.8（p.30）附近。

<!-- ===== p122 ===== -->
<span style="color:#7f8c8d">书内 p110 ｜ 第 6 章开篇 ／ 6.1 The guessing game</span>

## 6 Stream Codes（第 6 章 流码）

本章讨论两种 data compression（数据压缩）方案。

第一种是 arithmetic coding（算术编码），它是个漂亮的方法，与这样一条哲学紧密配套：压缩来自某个 source 的数据，就意味着对该 source 做 probabilistic modelling（概率建模）。截至 1999 年，文本文件最好的压缩方法都用 arithmetic coding；若干 state-of-the-art（最先进）的图像压缩系统也用它。

第二种是 Lempel-Ziv coding，一种 `universal'（通用）方法，其设计哲学是：我们想要单个压缩算法，它对任何 source 都能干得还算像样。事实上，对许多现实生活中的 source，这种算法所谓的 universal 性质只在数据量大到不切实际的极限下才成立；但即便如此，Lempel-Ziv 压缩仍被广泛使用，而且常常有效。

### 6.1 The guessing game（猜字游戏）

作为理解这两种压缩方法的动机，先看一个典型英文文本文件里的 redundancy（冗余）。这类文件的冗余有若干层次：例如，它包含的 ASCII 字符出现频率并不相等；某些相邻字母对出现的概率高于其他对；而给定上下文、并且对文本有语义理解时，整个词都是可以被预测出来的。

为了展示英文的冗余，以及一种奇特的压缩方式，我们可以设想一场 guessing game（猜字游戏）：让一位说英语的人反复尝试预测文本文件中的下一个字符。

为简单起见，假定允许的 alphabet（字母表）由 26 个大写字母 A, B, C, …, Z 再加一个空格 `-` 组成。游戏要求受试者反复猜下一个字符，唯一反馈是猜对还是猜错，一直猜到猜对为止。猜对之后，我们记下识别该字符共用了多少次猜，然后用同样方式请他猜下一个字符。

让一个人来猜一个句子时，其中一句话给出了如下结果。每个字符下方列出所需的猜次数。

```text
THERE-IS-NO-REVERSE-ON-A-MOTORCYCLE-
1 1 1 5 1 1 2 1 1 2 1 1 15 1 17 1 1 1 2 1 3 2 1 2 2 7 1 1 1 1 4 1 1 1 1 1
```

注意：很多时候下一个字母一次就猜中；而另一些时候，尤其是音节开头，需要猜更多次。

这场游戏和这些结果给了我们什么？第一，它们从英语母语者的视角展示了英文的冗余。第二，这场游戏可以被用于一种 data compression 方案，如下所述。

<!-- ===== p123 ===== -->
<span style="color:#7f8c8d">书内 p111 ｜ 6.1 The guessing game ／ 6.2 Arithmetic codes</span>

上面列出的那串数字 `1, 1, 1, 5, 1, …`，是把文本呈现给受试者后得到的。受试者对给定字母最多会猜 27 次，所以受试者为我们做的事情是：把 27 个字母 $\{A, B, C, \ldots, Z, -\}$ 做一个时变的 mapping（映射），映到 27 个数字 $\{1, 2, 3, \ldots, 27\}$ 上，而这 27 个数字可以看成新 alphabet 里的 symbol（符号）。符号总数并没有减少，但因为他使用其中某些符号的频率远高于其他符号 —— 例如 1 和 2 —— 所以这串新符号应当很容易压缩。

那数字串 `1, 1, 1, 5, 1, …` 的解压（uncompression）又该怎么做？解压时我们手上没有原始串 `THERE…`，只有编码后的序列。设想受试者有一个完全相同的双胞胎，也跟我们一起玩这场猜字游戏，就像我们已知源文本一样。如果我们在他猜的次数恰好等于给定数字时叫停他，那么他刚刚猜中的正是正确字母，于是我们可以说「对，就是这个」，然后转向下一个字符。另一种做法是：如果没有同卵双胞胎可用，我们也可以只借助一个人类来设计压缩系统，办法如下。我们选定窗口长度 $L$，也就是展示给这个人的上下文字符数。对长度为 $L$ 的全部 $27^L$ 种可能串，逐一问他「你预测下一个字符是什么？」以及「如果这个预测错了，你接下来会猜什么？」。把他们的回答对 $26 \times 27^L$ 个问题列成表之后，我们就可以在 encoder（编码器）和 decoder（解码器）两端各放一份这份巨大的表，用来替代那两个人类双胞胎。这样的 language model（语言模型）称为 $L$ 阶 Markov model（L 阶马尔可夫模型）。

这些系统显然不现实，无法用于实际压缩，但它们展示了若干条我们马上要用到的原理。

### 6.2 Arithmetic codes（算术编码）

在讨论变长 symbol code、以及构造它们的 optimal（最优）Huffman algorithm 时，我们在收尾处指出了 Huffman code 的两个实际缺陷与理论缺陷（section 5.6）。

这些缺陷由 arithmetic codes 矫正，它由 Elias、Rissanen 和 Pasco 各自发明，后来由 Witten et al. (1987) 做成实用方案。在 arithmetic code 中，probabilistic modelling 与 encoding 运算被清楚分开。整个系统与猜字游戏相当像：人类预测者被 source 的 probabilistic model 取代。当 source 产出每个 symbol 时，概率模型给出下一个 symbol 所有可能取值的 predictive distribution（预测分布），也就是一列正数 $\{p_i\}$，其和为 1。如果我们选择把 source 建模成具有某个已知分布的 i.i.d. symbol，那么预测分布每次都相同；但 arithmetic coding 同样可以毫不费力地处理复杂的 adaptive model（自适应模型），它们给出依赖上下文的预测分布。预测模型通常实现在一个计算机程序里。

<span style="color:#1e8449;">**[译注]**</span> **arithmetic coding 突破的正是符号码那个"每符号至少 1 bit"的天花板：码长直接等于 $-\log P(x)$**

机制：把整条消息 $x_1x_2\ldots x_N$ 映成 $[0,1)$ 里一个长度恰为 $P(x)$ 的子区间，输出该区间的任一内点（足够多 bit 即唯一确定）；编码长度 $\approx \log_2\frac{1}{P(x)}$，于是平均长度 $\approx H$，**误差可以做到远小于 1 bit/消息**，而不是 1 bit/符号。关键在于它不对齐符号边界，所以能"把半个 bit 借给下一个符号"。解码靠同一个累积分布 $F$ 做二分：给定点 $y$，反复查它在哪一段，逐个恢复符号。工程实现要把无限精度换成整数区间 $[\text{low},\text{high})$ 加 renormalization（区间落进 $[0,0.5)$ 或 $[0.5,1)$ 时输出一个 bit 并把区间放大两倍），否则精度会被浮点位数卡死——这一点与 CSAPP 第 2 章"定点运算必须自己管标度与溢出"是同一类工程约束。

代价：arithmetic code 是**脆弱**的——任一 bit 出错，后续区间全错（无自同步），所以存储/传输必须配 ECC（原文 §6.6 明说）。这就是它和 LZ 共享的弱点。

挂载：区间嵌套即 6.042J 的区间套与二进制展开（$[0,1)$ 上的前缀决定区间）；与 Kraft 的"子树占 $2^{-l}$"是同一机制在实数轴上的版本（见 §5.2）。

坐标：§6.2（原书 p.110–116，PDF p.122–128），式 (6.4) 与 Figure 6.4 的 `bbba2` 例子；renormalization 的实用细节见 Witten et al. (1987)。

encoder 利用模型的预测造出一个 binary string（二进制串）。decoder 则利用这个模型的「同卵双胞胎」（正如猜字游戏中那样）来解释这个二进制串。

设 source alphabet 为 $\mathcal{A}_X = \{a_1, \ldots, a_I\}$，其中第 $I$ 个 symbol $a_I$ 具有特殊含义「传输结束」（end of transmission）。source 吐出序列 $x_1, x_2, \ldots, x_n, \ldots$。source 未必产出 i.i.d. symbol。我们假定为 encoder 提供了一个计算机程序，它给出在已出现序列条件下的预测概率分布

$P(x_n = a_i \mid x_1, \ldots, x_{n-1})$。


<!-- ===== p124 ===== -->
<span style="color:#7f8c8d">书内 p112 ｜ 6.2 Arithmetic codes</span>

也就是在已出现的序列 $x_1, \ldots, x_{n-1}$ 下，$a_i$ 的 predictive probability distribution（预测概率分布）：$P(x_n = a_i \mid x_1, \ldots, x_{n-1})$。接收端有一个完全相同的程序，产出同一个预测概率分布 $P(x_n = a_i \mid x_1, \ldots, x_{n-1})$。

[Figure 6.1：二进制串在实数轴 $[0, 1)$ 上定义的区间。左侧竖轴标出 $0.00$、$0.25$、$0.50$、$0.75$、$1.00$ 五个刻度，右侧标注对应的二进制表示与串。串 `01` 取出 $[0.25, 0.50)$ 这一段，串 `01101` 取出其中更窄的一段，刻度 1 附近标着指针 $T$ 起始位置，图底部标注 `1`。这张图在第 5 章讨论 symbol-code supermarket（符号码超市）时已经出现过同款。]

#### Concepts for understanding arithmetic coding（理解算术编码的几个概念）

**区间的记号。** 区间 $[0.01, 0.10)$ 指 0.01 与 0.10 之间的所有数，包含 $0.010 \equiv 0.01000\ldots$，但不包含 $0.100 \equiv 0.10000\ldots$。

一段二进制传输在 0 到 1 的实数轴上定义一个区间。例如串 `01` 被解释为二进制实数 $0.01\ldots$，它对应二进制下的区间 $[0.01, 0.10)$，也就是十进制下的区间 $[0.25, 0.50)$。

更长的串 `01101` 对应更小的区间 $[0.01101, 0.01110)$。由于 `01101` 以第一个串 `01` 为 prefix（前缀），新区间是 $[0.01, 0.10)$ 的子区间。因此，一个 1 MB 的二进制文件（$2^{23}$ bit）可以被看成在 0 与 1 之间指定一个数，精度约为两百万个十进制位 —— 两百万个十进制数字，因为每个 byte 译成略多于两个十进制数字。

现在，我们也可以把实数轴 $[0, 1)$ 划分成 $I$ 个区间，长度分别等于概率 $P(x_1 = a_i)$，如图 6.2 所示。

[Figure 6.2：一个 probabilistic model 在实数轴 $[0, 1)$ 上定义出的区间。竖轴自下而上标出 $0.00$、$P(x_1 = a_1)$、$P(x_1 = a_1) + P(x_1 = a_2)$、……、$P(x_1 = a_1) + \ldots + P(x_1 = a_{I-1})$、$1.0$，各段分别标为 $a_1$、$a_2$、……、$a_I$；$a_1$ 与 $a_2$ 两段内部又画出更细的分段，标着 $a_2 a_1$、$a_2 a_5$ 等，用来示意下一层细分。]

接着，我们可以取每个区间 $a_i$，把它再细分成记作 $a_i a_1, a_i a_2, \ldots, a_i a_I$ 的区间，使得 $a_i a_j$ 的长度正比于 $P(x_2 = a_j \mid x_1 = a_i)$。实际上区间 $a_i a_j$ 的长度恰好就是 joint probability（联合概率）

```math
P(x_1 = a_i, x_2 = a_j) = P(x_1 = a_i) P(x_2 = a_j \mid x_1 = a_i). \qquad (6.1)
```

把这个过程迭代下去，区间 $[0, 1)$ 就可以划分成一列区间，分别对应所有可能的有限长串 $x_1 x_2 \ldots x_N$，并且一个区间的长度等于在给定模型下该串的概率。

<!-- ===== p125 ===== -->
<span style="color:#7f8c8d">书内 p113 ｜ 6.2 Arithmetic codes ／ Algorithm 6.3 ／ Example：压弯硬币的抛掷</span>

[Algorithm 6.3：arithmetic coding（算术编码）。为串 $x_1 x_2 \ldots x_N$ 迭代地找出区间 $[u, v)$ 的过程：

```text
u := 0.0
v := 1.0
p := v - u
for n = 1 to N {
    Compute the cumulative probabilities Qn and Rn   (6.2, 6.3)
    v := u + p * Rn(xn | x1, ..., xn-1)
    u := u + p * Qn(xn | x1, ..., xn-1)
    p := v - u
}
```

]

#### Formulae describing arithmetic coding（描述算术编码的公式）

图 6.2 所描绘的过程可以明确写出来。区间由下累积概率与上累积概率定义：

```math
Q_n(a_i \mid x_1, \ldots, x_{n-1}) \equiv \sum_{i'=1}^{i-1} P(x_n = a_i \mid x_1, \ldots, x_{n-1}), \qquad (6.2)
```

```math
R_n(a_i \mid x_1, \ldots, x_{n-1}) \equiv \sum_{i'=1}^{i} P(x_n = a_i \mid x_1, \ldots, x_{n-1}). \qquad (6.3)
```

（$Q_n$ 是把下标 $i$ 之前的所有概率累加起来，$R_n$ 是把下标 $i$ 及其之前的概率累加起来；两者之差正是 $P(x_n = a_i \mid \cdot)$，即第 $i$ 个 symbol 在当前上下文下的预测概率。）

当第 $n$ 个 symbol 到达时，我们在第 $n-1$ 层区间上按 $Q_n$ 与 $R_n$ 定义的点做细分。例如，从第一个 symbol 开始，区间 `a_1`、`a_2` 与 `a_I` 分别是

```math
a_1 \leftrightarrow [Q_1(a_1), R_1(a_1)) = [0, P(x_1 = a_1)), \qquad (6.4)
```

```math
a_2 \leftrightarrow [Q_1(a_2), R_1(a_2)) = [P(x_1 = a_1), P(x_1 = a_1) + P(x_1 = a_2)), \qquad (6.5)
```

以及

```math
a_I \leftrightarrow [Q_1(a_I), R_1(a_I)) = [P(x_1 = a_1) + \ldots + P(x_1 = a_{I-1}), 1.0). \qquad (6.6)
```

Algorithm 6.3 描述了通用流程。

要编码一个串 $x_1 x_2 \ldots x_N$，我们找出对应 $x_1 x_2 \ldots x_N$ 的区间，然后发送一个二进制串，使它的区间落在该区间之内。这种编码可以边走边做（on the fly），下面就来演示。

#### Example: compressing the tosses of a bent coin（例：压缩一枚弯硬币的抛掷结果）

设想我们看着一枚弯硬币（bent coin）被抛若干次（参见 example 2.7（p.30）与 section 3.2（p.51））。硬币抛出的两种 outcome（结果）记作 a 与 b。第三种可能是实验被中止，这一事件用 `end of file' symbol「2」表示。因为硬币是弯的，我们预期 a 与 b 的概率不相等，但事先并不知道哪一个更可能。

**Encoding（编码）**

设 source string（源串）为 `bbba2`。我们逐个 symbol 地过这个串，用模型算出在迄今已知串条件下下一个 symbol 的概率分布。

<!-- ===== p126 ===== -->
<span style="color:#7f8c8d">书内 p114 ｜ Example：bent coin 的编码过程 ／ Figure 6.4</span>

设这些概率为：

| Context（序列如上） | $P(\mathrm{a})$ | $P(\mathrm{b})$ | $P(2)$ |
|---|---|---|---|
| （空） | $P(\mathrm{a}) = 0.425$ | $P(\mathrm{b}) = 0.425$ | $P(2) = 0.15$ |
| `b` | $P(\mathrm{a} \mid \mathrm{b}) = 0.28$ | $P(\mathrm{b} \mid \mathrm{b}) = 0.57$ | $P(2 \mid \mathrm{b}) = 0.15$ |
| `bb` | $P(\mathrm{a} \mid \mathrm{bb}) = 0.21$ | $P(\mathrm{b} \mid \mathrm{bb}) = 0.64$ | $P(2 \mid \mathrm{bb}) = 0.15$ |
| `bbb` | $P(\mathrm{a} \mid \mathrm{bbb}) = 0.17$ | $P(\mathrm{b} \mid \mathrm{bbb}) = 0.68$ | $P(2 \mid \mathrm{bbb}) = 0.15$ |
| `bbba` | $P(\mathrm{a} \mid \mathrm{bbba}) = 0.28$ | $P(\mathrm{b} \mid \mathrm{bbba}) = 0.57$ | $P(2 \mid \mathrm{bbba}) = 0.15$ |

（上表为原书页内表格：每个上下文下的 next-symbol 概率。表中数字来自 §6.2 末的 Bayesian 模型与 Laplace 规则 (6.7)：把剩余 0.85 的概率按 $(F_{\mathrm{a}} + 1) : (F_{\mathrm{b}} + 1)$ 分给 a 与 b。本译本复算结果：空上下文 $0.85 \times \tfrac{1}{2} = 0.425$；`b` 上下文 $0.85 \times \tfrac{1}{3} = 0.2833$、$0.85 \times \tfrac{2}{3} = 0.5667$；`bb` 上下文 $0.85 \times \tfrac{1}{4} = 0.2125$、$0.85 \times \tfrac{3}{4} = 0.6375$；`bbb` 上下文 $0.85 \times \tfrac{1}{5} = 0.17$、$0.85 \times \tfrac{4}{5} = 0.68$；`bbba` 上下文 $0.85 \times \tfrac{2}{6} = 0.2833$、$0.85 \times \tfrac{4}{6} = 0.5667$，与表中两位小数值逐格吻合。）

图 6.4 给出相应的区间。区间 `b` 是 $[0, 1)$ 中间那 0.425 的一段；区间 `bb` 是 `b` 中间那 0.567 的一段；如此类推。

[Figure 6.4：串 `bbba2` 传输过程中 arithmetic coding 的图解。左侧把单位区间 $[0, 1)$ 按 `a`、`b`、`2` 三级切开（b 占中间的 0.425），再在 `b` 内部继续细分出 `ba`、`bb`、`b2`，在 `bb` 内部细分出 `bba`、`bbb`、`bb2`，在 `bbb` 内部细分出 `bbba`、`bbbb`、`bbb2`；紧邻每条分隔线标出累计位置。中间一列是 5 位二进制细分 $00000$ 到 $11111$，以及它们对应的二进制前缀 $0$、$00$、$001$、$01$、$010$、$011$、$1$、$10$、$100$、$101$、$11$、$110$、$111$。右侧是 `bbba2` 邻域的放大：标出二进制小区间 $10010111$、$10011000$、……、$10011111$，标出 `bbbaa`、`bbbab`、`bbba2` 三条分隔线，并在其中标出被框住的串 $100111101$。]

<!-- ===== p127 ===== -->
<span style="color:#7f8c8d">书内 p115 ｜ 6.2 Arithmetic codes ／ Decoding ／ The big picture</span>

观察到第一个 symbol `b` 时，encoder 知道编码串将以 `01`、`10` 或 `11` 开头，但不知道是哪个。encoder 暂时什么都不写，转而查看下一个 symbol，它是 `b`。区间 `bb` 完全落在区间 `1` 之内，所以 encoder 可以写出第一个 bit：`1`。第三个 symbol `b` 把区间收窄了一点，但还不足以使它完全落在区间 `10` 之内。只有再读到下一个 `a` 时，我们才能发出更多 bit。区间 `bbba` 完全落在区间 `1001` 之内，所以 encoder 在已写出的 `1` 后面补上 `001`。最后，当 `2` 到达时，我们需要一个终止编码的流程。把区间 `bbba2` 放大（图 6.4 右侧），可以看到被标出的区间 $100111101$ 完全被 `bbba2` 包含，所以只要在后面附加 `11101`，编码即可完成。

> <span style="color:#7f8c8d">译本复算校验（可用 §6.2 的 Laplace 模型精确复现）：把 (6.2)(6.3) 与 Algorithm 6.3 逐层迭代，得到 `b` $[0.425000, 0.850000)$、`bb` $[0.545417, 0.786250)$、`bbb` $[0.596594, 0.750125)$、`bbba` $[0.596594, 0.622694)$、`bbba2` $[0.618779, 0.622694)$。于是：`bb` $\subset[0.5, 1)$（可用 `1`）；`bbb` 的右端点 $0.750125 \gt 0.75$，确实「不能完全落入 `10`」；`bbba` $\subset[0.5625, 0.625)$（可用 `1001`）；在所有 9 位二进制前缀中，完全落在 `bbba2` 内的恰好只有 $100111101 = [0.619140625, 0.62109375)$ 这一个。四个结论与书中叙述逐条吻合。</span>

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 6.1 [2, p.127]</span>

Show that the overhead required to terminate a message is never more than 2 bits, relative to the ideal message length given the probabilistic model $H$, $h(x \mid H) = \log[1/P(x \mid H)]$.

这是一个重要结果。arithmetic coding 几乎就是最优的：message length（消息长度）总是落在整个 source string 的 Shannon information content 的两 bit 之内，因此 expected message length 落在整条消息 entropy 的两 bit 之内。

**Decoding（解码）**

decoder 收到串 `100111101`，逐个 symbol 地过它。首先，用与 encoder 完全相同的程序算出概率 $P(\mathrm{a})$、$P(\mathrm{b})$、$P(2)$，并推出区间 `a`、`b`、`2`。一旦检查了前两个 bit `10`，就可以确定原始串必定以 `b` 开头，因为区间 `10` 完全落在区间 `b` 之内。decoder 随后用模型算出 $P(\mathrm{a} \mid \mathrm{b})$、$P(\mathrm{b} \mid \mathrm{b})$、$P(2 \mid \mathrm{b})$，并推出区间 `ba`、`bb`、`b2` 的边界。继续下去，读到 `1001` 时我们解出第二个 b，读到 `100111` 时解出第三个 b，如此类推；整个二进制串读完之后，`bbba2` 被无歧义地识别出来。有了「`2` 表示消息结束」这一约定，decoder 就知道该停止解码。

**Transmission of multiple files（多个文件的传输）**

怎样用 arithmetic coding 在二进制信道上传输若干个不同文件？一旦 `2` 字符被传过去，我们就设想 decoder 被重置到初始状态。第一个文件学到的统计量不会被转移到第二个文件。不过，如果我们确实相信要压缩的这些文件之间存在关系，我们可以换一种方式定义 alphabet，引入第二个 end-of-file 字符，它标记文件的结束，但指示 encoder 与 decoder 继续使用同一个 probabilistic model。

**The big picture（全局图景）**

注意：要传输一个含 $N$ 个字母的串，encoder 与 decoder 都只需要计算 $N |\mathcal{A}|$ 个 conditional probability（条件概率）—— 即实际遇到的每个上下文里每个可能字母的概率 —— 这与猜字游戏中完全一样。这项代价可以与「使用大块尺寸的 Huffman code」的做法相对照（那是为了削减 section 5.6 讨论的「每 symbol 至多 1 bit 的开销」）：在后一种做法里，所有可能出现的块序列都必须被考虑，其概率都必须被求值。

注意 arithmetic coding 有多么灵活：它可用于任何 source alphabet 与任何 encoded alphabet（编码字母表）。source alphabet 的规模与 encoded alphabet 的规模都可以随时间改变。arithmetic coding 可用于任何 probability distribution，而该分布可以随上下文彻底改变。

此外，如果我们希望编码字母表的 symbol（比如 0 与 1）以不相等的频率被使用，那也很容易安排：按所需频率成比例地细分右侧区间即可。

**How the probabilistic model might make its predictions（概率模型可以怎样做预测）**

arithmetic coding 这项技术并不强制你以任何特定方式产生预测概率，但预测分布可以很自然地由一个 Bayesian model 给出。

<!-- ===== p128 ===== -->
<span style="color:#7f8c8d">书内 p116 ｜ 6.2 Arithmetic codes ／ Laplace 规则与 Bayesian 模型细节</span>

[Figure 6.5：一个简单 Bayesian probabilistic model 所定义的区间。图中从左到右画出长度为 1 到 5 的若干串的区间：`a` 一侧向下展开出 `aa`、`aaa`、`aaaa`，`b` 一侧向上展开出 `bb`、`bbb`、`bbbb`，中间夹着 `aab`、`abb`、`aba`、`baa`、`bab`、`bba`、`bbab`、`bbba` 等串，以及以 `2` 结尾的串 `a2`、`aa2`、`ab2`、`ba2`、`bb2`、`b2`；右侧一列是 4 位、5 位二进制细分 $00000$ 到 $11111$ 及其前缀。一个区间的宽度正比于该串的概率。这个模型预判 source 偏向 a 与 b 之中的某一个，因此含大量 a 或大量 b 的序列，其区间比同长度的 50:50 序列更大。]

图 6.4 是用一个简单模型生成的：它总是把 0.15 的概率指派给 `2`，把剩下的 0.85 指派给 a 与 b，并按 Laplace's rule（拉普拉斯规则）给出的比例来分：

```math
P_L(\mathrm{a} \mid x_1, \ldots, x_{n-1}) = \frac{F_{\mathrm{a}} + 1}{F_{\mathrm{a}} + F_{\mathrm{b}} + 2}, \qquad (6.7)
```

其中 $F_{\mathrm{a}}(x_1, \ldots, x_{n-1})$ 是迄今为止 a 出现的次数，$F_{\mathrm{b}}$ 是 b 的计数。这些预测对应一个简单的 Bayesian model：它预期并适应一个文件内 source symbol a 与 b 使用频率不相等的情形。

图 6.5 展示了长度不超过 5 的若干个串所对应的区间。注意：如果到目前为止的串里含大量 b，那么 b 相对 a 的概率就被提高；反过来，如果出现很多 a，a 就变得更可能。记住，更大的区间编码时需要的 bit 更少。

#### Details of the Bayesian model（Bayesian 模型的细节）

在强调了「任何模型都可以用 —— arithmetic coding 并不绑定于某组特定概率」之后，下面解释前一个例子中用到的那个简单自适应概率模型；我们第一次遇到这个模型是在 exercise 2.8（p.30）。

**Assumptions（假设）**

该模型用参数 $p_2$、$p_{\mathrm{a}}$、$p_{\mathrm{b}}$ 描述（定义见下），注意不要把它们与某个特定上下文里的预测概率混淆，例如 $P(\mathrm{a} \mid s = \mathrm{baa})$。一枚标着 a 与 b 的弯硬币被抛了某个次数 $l$，而 $l$ 事先未知。硬币抛出 a 的概率是 $p_{\mathrm{a}}$，$p_{\mathrm{b}} = 1 - p_{\mathrm{a}}$；这些参数 $p_{\mathrm{a}}$、$p_{\mathrm{b}}$ 事先未知。源串 $s = \mathrm{baaba}2$ 表示 $l$ 为 5，且 outcome 序列为 baaba。

<!-- ===== p129 ===== -->
<span style="color:#7f8c8d">书内 p117 ｜ 6.2 Arithmetic codes ／ 模型的三条假设与 Laplace 规则的联系</span>

1. 假定串长 $l$ 服从指数概率分布

```math
P(l) = (1 - p_2)^{l} p_2 . \qquad (6.8)
```

这个分布对应这样的假设：每个字符处出现终止 symbol `2` 的概率是常数 $p_2$。

2. 假定串中的非终止字符按独立随机的原则取自一个概率为 $P = \{p_{\mathrm{a}}, p_{\mathrm{b}}\}$ 的 ensemble（总体）；概率 $p_{\mathrm{a}}$ 在整条串内固定为某个未知值，它可以取 0 与 1 之间的任何位置。在给定 $p_{\mathrm{a}}$ 的条件下（只要我们知道它），下一个 symbol 是 a 的概率为 $(1 - p_2) p_{\mathrm{a}}$。在给定 $p_{\mathrm{a}}$ 的条件下，一条长度为 $F$ 的未终止串等于某个指定串 $s$ —— 该串包含两种 outcome 的计数 $\{F_{\mathrm{a}}, F_{\mathrm{b}}\}$ —— 的概率是 Bernoulli distribution（伯努利分布）：

```math
P(s \mid p_{\mathrm{a}}, F) = p_{\mathrm{a}}^{F_{\mathrm{a}}} (1 - p_{\mathrm{a}})^{F_{\mathrm{b}}} . \qquad (6.9)
```

3. 假定 $p_{\mathrm{a}}$ 的 prior distribution（先验分布）是均匀的，

```math
P(p_{\mathrm{a}}) = 1, \quad p_{\mathrm{a}} \in [0, 1], \qquad (6.10)
```

并定义 $p_{\mathrm{b}} \equiv 1 - p_{\mathrm{a}}$。要假定 $p_{\mathrm{a}}$ 的其他先验也很容易，其中 beta distribution（贝塔分布）处理起来最方便。

这个模型在 section 3.2 中研究过。我们需要的关键结果，是在给定迄今的串 $s$ 的条件下下一个 symbol 的预测分布。下一个字符是 a 还是 b 的概率（假定它不是 `2`）在 equation (3.16) 中已经导出，它恰好就是 Laplace's rule (6.7)。

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 6.2 [3]</span>

Compare the expected message length when an ASCII file is compressed by the following three methods.

**Huffman-with-header.** Read the whole file, find the empirical frequency of each symbol, construct a Huffman code for those frequencies, transmit the code by transmitting the lengths of the Huffman codewords, then transmit the file using the Huffman code. (The actual codewords don't need to be transmitted, since we can use a deterministic method for building the tree given the codelengths.)

**Arithmetic code using the Laplace model.**

```math
P_L(\mathrm{a} \mid x_1, \ldots, x_{n-1}) = \frac{F_{\mathrm{a}} + 1}{\sum_{a'} (F_{a'} + 1)} . \qquad (6.11)
```

**Arithmetic code using a Dirichlet model.** This model's predictions are:

```math
P_D(\mathrm{a} \mid x_1, \ldots, x_{n-1}) = \frac{F_{\mathrm{a}} + \alpha}{\sum_{a'} (F_{a'} + \alpha)} , \qquad (6.12)
```

where $\alpha$ is fixed to a number such as 0.01. A small value of $\alpha$ corresponds to a more responsive version of the Laplace model; the probability over characters is expected to be more nonuniform; $\alpha = 1$ reproduces the Laplace model.

Take care that the header of your Huffman message is self-delimiting. Special cases worth considering are (a) short files with just a few hundred characters; (b) large files in which some characters are never used.

（译本注：$\sum_{a'}$ 对 alphabet 中所有 symbol 求和，$F_{a'}$ 是该 symbol 迄今出现的次数；Laplace 模型即 $\alpha = 1$ 的特例。分母是归一化常数，保证预测分布在所有候选 next symbol 上求和为 1。）

<!-- ===== p130 ===== -->
<span style="color:#7f8c8d">书内 p118 ｜ 6.3 Further applications of arithmetic coding ／ Dasher</span>

### 6.3 Further applications of arithmetic coding（算术编码的进一步应用）

**Efficient generation of random samples（高效生成随机样本）**

arithmetic coding 不仅提供了压缩「据信来自某个给定模型的串」的办法，也提供了从模型生成随机串的办法。设想把一根针随机扎进单位区间，而这条线已按概率 $p_i$ 成比例地划分为若干子区间；那么你的针落在区间 $i$ 内的概率就是 $p_i$。

所以要由某个模型生成一个 sample（样本），我们只需把普通的随机 bit 送入该模型的 arithmetic decoder。无限随机 bit 序列对应在直线 $[0, 1)$ 上随机选一个点，于是 decoder 会按假定分布随机选出一个串。这种算术方法保证所用的随机 bit 数非常接近做该选择所需的最小可能值 —— 在「随机数很贵」的领域，这是一个要点！[这不是玩笑。大量金钱被花在软硬件里生成随机 bit 上。随机数是有价值的。]

这一技术的一个简单用法，是生成具有非均匀分布 $\{p_0, p_1\}$ 的随机 bit。

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 6.3 [2, p.128]</span>

Compare the following two techniques for generating random symbols from a nonuniform distribution $\{p_0, p_1\} = \{0.99, 0.01\}$:

(a) The standard method: use a standard random number generator to generate an integer between $1$ and $2^{32}$. Rescale the integer to $(0, 1)$. Test whether this uniformly distributed random variable is less than 0.99, and emit a 0 or 1 accordingly.

(b) Arithmetic coding using the correct model, fed with standard random bits.

Roughly how many random bits will each method use to generate a thousand samples from this sparse distribution?

**Efficient data-entry devices（高效的数据录入设备）**

当我们把文本输入计算机时，会做出某种手势 —— 也许敲键盘、用指针划写、或者用鼠标点击；一个高效的 text entry（文本录入）系统，就是输入给定字符串所需手势数目很少的系统。

可以把书写（writing）看成 data compression 的逆过程。在 data compression 中，目标是把给定文本串映成少量 bit；而在 text entry 中，我们希望少量手势序列产出我们想要的文本。

```
Compression:   text  →  bits
Writing:       text  ←  gestures
```

把一个 arithmetic coder 反过来用，我们就能得到由连续指点手势驱动的、information-efficient 的文本录入设备（Ward et al., 2000）。这个系统叫 Dasher：用户不断放大单位区间，以定位到与自己想输入的串对应的区间，风格与图 6.4 相同。一个 language model（与文本压缩中用的完全相同）控制各区间的大小，使得概率大的串能被快速轻易地定位到。练一小时之后，新手用一根手指驱动 Dasher 就能达到约每分钟 25 个单词 —— 大约是他们在普通键盘上十指盲打速度的一半。甚至可以用注视方向（gaze direction）驱动 Dasher，实现免手操作的每分钟 25 词（Ward and MacKay, 2002）。Dasher 作为自由软件在多个平台上可用。

<!-- ===== p131 ===== -->
<span style="color:#7f8c8d">书内 p119 ｜ 6.4 Lempel-Ziv coding</span>


### 6.4 Lempel-Ziv coding（LZ 编码）

Lempel-Ziv 算法被广泛用于 data compression（例如 `compress` 与 `gzip` 命令），其哲学与 arithmetic coding 不同。这里 modelling 与 coding 之间没有分界，也没有做显式 modelling 的机会。

**Basic Lempel-Ziv algorithm（基本 LZ 算法）**

压缩方法是：用一个 substring（子串）替换成指向该子串更早一次出现的 pointer（指针）。例如若串为 $1011010100010\ldots$，我们把它解析成一个有序字典（dictionary），其中每一项都是此前没有出现过的子串，解析如下：$\epsilon$、1、0、11、01、010、00、10、……。我们把空子串 $\epsilon$ 作为字典中的第一个子串，并按各子串从 source 中出现的顺序排列字典。每经过一个逗号，我们就沿输入序列的下一部分往后读，直到读到一个此前没有被划出来的子串为止。稍加思索即可确认：这个子串比字典中更早出现过的某个子串恰好长一个 bit。这意味着我们可以这样编码每个子串：给出一个指针指向其 prefix（前缀）早先的出现位置，然后发送新子串与早先子串相差的那一个额外 bit。若到第 $n$ 个 bit 时我们已枚举了 $s(n)$ 个子串，那么指针值可以用 $\log_2 s(n)$ 个 bit 给出。于是上述序列的码如下表第四行所示（为清楚起见加了标点），上两行则给出源串与 $s(n)$ 的值：

| 项 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| source substring | 1 | 0 | 11 | 01 | 010 | 00 | 10 |
| $s(n)$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| $s(n)$ binary | 000 | 001 | 010 | 011 | 100 | 101 | 110 |
| (pointer, bit) | ($\epsilon$, 1) | (0, 0) | (01, 1) | (10, 1) | (100, 0) | (010, 0) | (001, 0) |

（上表为原书中「basic Lempel-Ziv parsing」表的重建。译本复算：对串 `1011010100010` 做贪心最长匹配解析，得到子串 $\epsilon$、1、0、11、01、010、00、10（共 7 个非空子串）；指针取「该前缀在字典中的序号」的二进制，宽度按 $\lceil \log_2 s(n) \rceil$ 随 $s(n)$ 递增（从 0 bit 起，实际序列为 0,1,2,2,3,3,3），逐项与书中 (pointer, bit) 行相同；拼出的输出串为 `100011101100001000010`（21 bit），与书中编码逐 bit 相同。表中 `s(n) binary` 行按原文写法统一用 3 位定宽，那只是示意、不是实际指针宽度 —— 书中把这两行并列而不加说明，容易读错，已列入文末「原文自身的问题」。）

注意我们发出的第一个指针是空的，因为那时字典里只有一个子串 —— 空串 $\epsilon$ —— 要传达「选它作前缀」这件事不需要任何 bit。编码后的串是 `100011101100001000010`。在这个简单例子里，编码实际上比源串更长，因为源串里没有明显的冗余。

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 6.4 [2]</span>

Prove that any uniquely decodeable code from $\{0, 1\}^{+}$ to $\{0, 1\}^{+}$ necessarily makes some strings longer if it makes some strings shorter.

（译本注：这是第 5 章「codeword 超市预算」的连续性论证 —— 若把某些串压短，编码映射在字典序上不可能处处保序，必然有别的串被拉长。）

<!-- ===== p132 ===== -->
<span style="color:#7f8c8d">书内 p120 ｜ 6.4 Lempel-Ziv coding ／ Decoding ／ Theoretical properties</span>

上述算法把许多串拉长，一个原因是它效率不高 —— 它会发多余的 bit；换个说法，它的码不是 complete（完备）的。一旦字典中某个子串的两个 children（子结点）都已被加入字典，我们就可以确定它不会再被用到（除了可能作为我们终止消息协议的一部分）；所以此时我们本可以把它从子串字典中删掉，并把后面的子串统一前移一格，从而缩短后续指针消息的长度。等价地，我们可以把第二个前缀写到原来父结点占据的位置上。第二个不必要的开销，是这些情况下仍然发送新 bit —— 一个前缀第二次被使用时，我们可以确定下一个 bit 是什么。

**Decoding（解码）**

解码端同样需要一个同卵双胞胎：一边解码数据，一边构建子串字典。

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 6.5 [2, p.128]</span>

Encode the string `000000000000100000000000` using the basic Lempel-Ziv algorithm described above.

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 6.6 [2, p.128]</span>

Decode the string

```text
00101011101100100100011010101000011
```

that was encoded using the basic Lempel-Ziv algorithm.

**Practicalities（实务）**

在这段描述里，我没有讨论终止一个串的方法。

Lempel-Ziv 算法有许多变体，全都利用同一个想法，但在字典管理等流程上各不相同。由此生成的程序很快，但它们压缩英文文本的表现虽然有用，却达不到 arithmetic coding 文献里设定的标准。

**Theoretical properties（理论性质）**

与我们上三章讨论的 block code、Huffman code、arithmetic coding 方法形成对照：Lempel-Ziv 算法在定义时完全没提及 source 的 probabilistic model。然而，对任何 ergodic source（遍历源，即在足够长的时间尺度上无记忆的源），都可以证明 Lempel-Ziv 算法渐近地把数据压缩到 source 的 entropy。这就是它被称为 `universal'（通用）压缩算法的原因。关于这一性质的证明，见 Cover and Thomas (1991)。

<span style="color:#1e8449;">**[译注]**</span> **LZ 的 "universal" 不是免费午餐：它只保证 $n\to\infty$ 时码率 $\to H$（ergodic 源），且对低 entropy 但结构差的源会输给 arithmetic coding**

机制：LZ 把"出现过的串"换成一个指针，指针宽度 $\lceil\log_2 s(n)\rceil$ 随字典大小增长，因此有**两个必然的损失项**：① 指针的 $\log\log$ 级开销；② 短消息来不及建立字典。抽掉"只在渐近意义下 universal"这个限定，就会误以为 LZ 可以取代模型化的编码——原文用 Table 6.7 给了直接反例：对 $P(1)=0.01$ 的无记忆二值源（$H\approx 0.081$ bit），匹配模型的 arithmetic coder 接近 $H$，而 LZ 系程序差得多，因为这种源**几乎没有重复子串**可记。反过来对英文文本，LZ 表现良好（重复结构丰富）。所以 "universal" 的正确读法是：不假设源分布也能渐进到 $H$，但常数与收敛速度都没有保证，且在有限长度上可能被模型化方法大幅击败。

工程含义（他最该带走的）：选择压缩器不是比"谁更先进"，而是比"源里有没有可利用的重复/结构"。这与 CSAPP 第 6 章 cache 同理——局部性利用要求工作集稳定，LZ 要求重复模式稳定，只是层次不同；两者都不能凭空创造可压缩性。

坐标：§6.4（原书 p.119–121，PDF p.131–133），basic LZ parsing 表与解码；Table 6.7 的对比在 §6.6 小结（原书 p.127，PDF p.139）；"对 any ergodic source 渐近达到 entropy 的倍数"这一陈述在原书 p.121。

不过，它实现压缩的方式仅仅是记住已经出现过的 substring，以便它们再次出现时有个短名字。对那些 source 而言，达到这种 universal 表现所需的渐近时间尺度可能长得不切实际，因为需要记住的 typical substring 数目可能极大。该算法在实践中的可用表现，反映的是这样一个事实：许多文件里含有对某些短字符序列的多次重复，而这是该算法很擅长的一类冗余。

<!-- ===== p133 ===== -->
<span style="color:#7f8c8d">书内 p121 ｜ 6.4 Common ground ／ 6.5 Demonstration</span>

**Common ground（共同基础）**

我强调了 arithmetic coding 与 Lempel-Ziv coding 背后的哲学差异。不过它们之间有共同基础：原则上，人们可以设计自适应概率模型、并由此得到 `universal' 的 arithmetic code，也就是那种能在某类 source 上渐近地把任何 source 压缩到其 entropy 的某个倍数（最好就是 1 倍）之内的模型。然而就实用目的而言，我认为只有把 source 的类严重限制住，这样的 universal model 才可能被构造出来。一个能发现任何 source 概率分布的通用压缩机，那将是一个通用人工智能！而通用人工智能至今还不存在。

### 6.5 Demonstration（演示）

一个用于探索 arithmetic coding 的交互式辅助工具 `dasher.tcl` 可用。

Radford Neal 编写的一个 arithmetic-coding 软件演示包由编码模块与解码模块组成，使用者自己再补一个定义 probabilistic model 的模块。需要强调：并不存在任何单个通用的 arithmetic-coding 压缩机；对每一类 source 都得重新写一个模型。Radford Neal 的包中含有一个简单的自适应模型，与 section 6.2 演示的 Bayesian model 类似。用这个 Laplace 模型得到的结果应当被看作一个基本 benchmark（基准），因为它是最简单的概率模型 —— 它只是假设文件中的字符独立地来自一个固定 ensemble。随着文件被读取，符号 $\{a_i\}$ 的计数 $\{F_i\}$ 会被重新缩放并取整，使所有计数落在 1 与 256 之间。

一个 state-of-the-art 的、用于含文本与图像的文档的压缩机 DjVu 使用了 arithmetic coding。它对二进制 alphabet 使用一个精心设计的近似 arithmetic coder，称为 Z-coder（Bottou et al., 1998），比上面描述的 arithmetic coding 软件快得多。Z-coder 用到的一个巧妙技巧是：自适应模型只是偶尔才更新（以节省计算机时间），而何时更新的决定，由 arithmetic encoder 是否发出了某个 bit 伪随机地控制。

<!-- ===== p134 ===== -->
<span style="color:#7f8c8d">书内 p122 ｜ 6.5 Demonstration ／ Table 6.6 与 6.7 ／ 6.6 Summary</span>

二进制图像的 JBIG 图像压缩标准使用带上下文相关模型的 arithmetic coding，该模型按类似 Laplace 规则的规则自适应。PPM（Teahan, 1995）是文本压缩的领先方法，它使用 arithmetic coding。

基于 Lempel-Ziv 的程序很多。`gzip` 基于一个称为 `LZ77' 的 Lempel-Ziv 版本（Ziv and Lempel, 1977）；`compress` 基于 `LZW'（Welch, 1984）。依我的经验，最好的是 `gzip`，`compress` 在大多数文件上都更差。

`bzip` 是一个 block-sorting（块排序）文件压缩机，它利用一个灵巧的 hack，称为 Burrows-Wheeler transform（BWT，Burrows and Wheeler, 1994）。这个方法不基于显式的 probabilistic model，且只对大于几千字符的文件才表现良好；但在实践中，对那些「字符的上下文是该字符的良好预测器」的文件，它是非常有效的压缩机。

**Compression of a text file（一个文本文件的压缩）**

Table 6.6 给出把这些程序应用于包含本章正文的 LaTeX 文件（大小 20 942 bytes）时，所花的计算机时间（秒）与达到的压缩效果。

| Method | Compression time / sec | Compressed size（%age of 20 942） | Uncompression time / sec |
|---|---|---|---|
| Laplace model | 0.28 | 12 974（61%） | 0.32 |
| `gzip` | 0.10 | 8 177（39%） | 0.01 |
| `compress` | 0.05 | 10 816（51%） | 0.05 |
| `bzip` | — | 7 495（36%） | — |
| `bzip2` | — | 7 640（36%） | — |
| `ppmz` | — | 6 800（32%） | — |

（上表为 Table 6.6：对同一文本文件比较各种压缩算法。PDF 文字层丢失了部分时间列，故留空；压缩后大小与百分比逐项按原文抄录。）

**Compression of a sparse file（一个稀疏文件的压缩）**

有意思的是，`gzip` 并不总是表现这么好。Table 6.7 给出把这些程序应用于一个含 $10^6$ 个字符的文本文件时所达到的压缩效果，该文件中每个字符是 0 或 1，概率分别为 0.99 与 0.01。Laplace 模型与这个 source 相当匹配，benchmark arithmetic coder 表现良好，`compress` 紧随其后；`gzip` 最差。这个 source 的理想模型会把文件压到约 $10^6 H_2(0.01)/8 \approx 10\,100$ bytes。Laplace 模型压缩机达不到这个表现，因为它只用 8 bit 精度实现。`ppmz` 压缩机压缩得最好，但花的时间多得多。

| Method | Compression time / sec | Compressed size / bytes | Uncompression time / sec |
|---|---|---|---|
| Laplace model | 0.45 | 14 143（1.4%） | 0.57 |
| `gzip` | 0.22 | 20 646（2.1%） | 0.04 |
| `gzip --best` | 1.63 | 15 553（1.6%） | 0.05 |
| `compress` | 0.13 | 14 785（1.5%） | 0.03 |
| `bzip` | 0.30 | 10 903（1.09%） | 0.17 |
| `bzip2` | 0.19 | 11 260（1.12%） | 0.05 |
| `ppmz` | 533 | 10 447（1.04%） | 535 |

（上表为 Table 6.7：对 $10^6$ 个字符、99% 为 0、1% 为 1 的随机文件比较各种压缩算法。原文各行标签与时间列在 PDF 文字层中有错位，上表按数值大小与常识对应关系重建：`ppmz` 那一行的 533 秒与 535 秒明显是它的耗时，故归入该行。）

**6.6 Summary（小结）**

上三章我们研究了三类 data compression code。

**Fixed-length block codes（定长块码，第 4 章）。** 它们是从固定数目的 source symbol 到定长二进制消息的 mapping。只有极小一部分 source string 被赋予编码。这些码在「把 entropy 识别为可压缩性的度量」这件事上很有趣，但实用价值不大。

<!-- ===== p135 ===== -->
<span style="color:#7f8c8d">书内 p123 ｜ 6.6 Summary ／ 6.7 Exercises on stream codes</span>

**Symbol codes（符号码，第 5 章）。** symbol code 对 source alphabet 中的每个 symbol 使用一个变长码，码长是由各 symbol 概率决定的整数长度。Huffman's algorithm 对给定的一组 symbol 概率构造出 optimal symbol code。

每个 source string 都有唯一可译的编码；而若 source symbol 确实来自所假定的分布，则 symbol code 把每字符的期望长度 $L$ 压到区间 $[H, H + 1)$ 内。source 的统计涨落可能使实际长度比这个平均长度更长或更短。

若 source 与所假定的分布匹配得不好，则平均长度会因 source 分布与码的隐含分布之间的 relative entropy $D_{\mathrm{KL}}$ 而增加。对 entropy 很小的 source，symbol code 每读一个 source symbol 至少得发出一个 bit；要压到每 source symbol 一个 bit 以下，只能借助把 source 数据装进 block 这种笨重的做法。

**Stream codes（流码）。** 与 symbol code 相比，stream code 的显著性质是：它不被约束为「每从 source 流中读一个 symbol 就至少发出一个 bit」。因此大量 source symbol 可以被编码成较少的 bit。用 symbol code 只能靠把 source 流切块才能获得这种性质。

- Arithmetic codes 把 probabilistic model 与一个 encoding 算法结合起来：该算法把每个串与 $[0, 1)$ 的一个子区间对应，区间大小等于该串在模型下的概率。这种码几乎是 optimal 的，意思是串 $x$ 的压缩长度与给定 probabilistic model 下 $x$ 的 Shannon information content 非常接近。arithmetic code 契合这样的哲学：好的压缩要求 data modelling，形式是自适应的 Bayesian model。
- Lempel-Ziv codes 的自适应性体现在它会记住已经出现过的串。它们建立在这样的哲学上：我们对 source 的概率分布一无所知，我们要的是一个无论该分布是什么都能干得相当好的压缩算法。

arithmetic code 与 Lempel-Ziv code 有一处共同弱点：只要压缩文件的任何一个 bit 被改动，它们都无法正确解码。所以如果压缩文件要被存储或通过含噪介质传输，error-correcting code（纠错码）就是必不可少的。在有噪信道上做可靠通信，是 Part II 的主题。

### 6.7 Exercises on stream codes（流码习题）

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 6.7 [2]</span>

Describe an arithmetic coding algorithm to encode random bit strings of length $N$ and weight $K$ (i.e., $K$ ones and $N - K$ zeroes) where $N$ and $K$ are given.

For the case $N = 5$, $K = 2$, show in detail the intervals corresponding to all source substrings of lengths 1-5.

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 6.8 [2, p.128]</span>

How many bits are needed to specify a selection of $K$ objects from $N$ objects? ($N$ and $K$ are assumed to be known and the selection of $K$ objects is unordered.) How might such a selection be made at random without being wasteful of random bits?

<!-- ===== p136 ===== -->
<span style="color:#7f8c8d">书内 p124 ｜ 6.7 Exercises on stream codes</span>

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 6.9 [2]</span>

A binary source $X$ emits independent identically distributed symbols with probability distribution $\{f_0, f_1\}$, where $f_1 = 0.01$. Find an optimal uniquely-decodeable symbol code for a string $x = x_1 x_2 x_3$ of three successive samples from this source.

Estimate (to one decimal place) the factor by which the expected length of this optimal code is greater than the entropy of the three-bit string $x$.

[ $H_2(0.01) \simeq 0.08$, where $H_2(x) = x \log_2 (1/x) + (1 - x) \log_2 (1/(1 - x))$. ]

An arithmetic code is used to compress a string of 1000 samples from the source $X$. Estimate the mean and standard deviation of the length of the compressed file.

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 6.10 [2]</span>

Describe an arithmetic coding algorithm to generate random bit strings of length $N$ with density $f$ (i.e., each bit has probability $f$ of being a one) where $N$ is given.

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 6.11 [2]</span>

Use a modified Lempel-Ziv algorithm in which, as discussed on p.120, the dictionary of prefixes is pruned by writing new prefixes into the space occupied by prefixes that will not be needed again. Such prefixes can be identified when both their children have been added to the dictionary of prefixes. (You may neglect the issue of termination of encoding.) Use this algorithm to encode the string `0100001000100010101000001`. Highlight the bits that follow a prefix on the second occasion that that prefix is used. (As discussed earlier, these bits could be omitted.)

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 6.12 [2, p.128]</span>

Show that this modified Lempel-Ziv code is still not `complete', that is, there are binary strings that are not encodings of any string.

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 6.13 [3, p.128]</span>

Give examples of simple sources that have low entropy but would not be compressed well by the Lempel-Ziv algorithm.

### 6.8 Further exercises on data compression（数据压缩进阶习题）

以下习题，急于学习有噪信道的读者可以跳过。

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 6.14 [3, p.130]</span>

Consider a Gaussian distribution in $N$ dimensions,

```math
P(x) = \frac{1}{(2\pi\sigma^2)^{N/2}} \exp\left(-\frac{\sum_n x_n^2}{2\sigma^2}\right). \qquad (6.13)
```

Define the radius of a point $x$ to be $r = \left(\sum_n x_n^2\right)^{1/2}$. Estimate the mean and variance of the square of the radius, $r^2 = \sum_n x_n^2$.

You may find helpful the integral

```math
\int dx\, \frac{1}{(2\pi\sigma^2)^{1/2}}\, x^4 \exp\left(-\frac{x^2}{2\sigma^2}\right) = 3\sigma^4, \qquad (6.14)
```

though you should be able to estimate the required quantities without it.

<!-- ===== p137 ===== -->
<span style="color:#7f8c8d">书内 p125 ｜ 6.8 Further exercises ／ Figure 6.8</span>

（Exercise 6.14 续）Assuming that $N$ is large, show that nearly all the probability of a Gaussian is contained in a thin shell of radius $\sqrt{N}\sigma$. Find the thickness of the shell.

Evaluate the probability density (6.13) at a point in that thin shell and at the origin $x = 0$ and compare. Use the case $N = 1000$ as an example. Notice that nearly all the probability mass is located in a different part of the space from the region of highest probability density.

[Figure 6.8：$N$ 维 Gauss 分布之 typical set（典型集）的示意表示。图中只画出半径方向一条轴：刻度 $\sqrt{N}\sigma$ 处标注「probability density is maximized here」（概率密度在此处最大），更外侧一圈虚线壳层标注「almost all probability mass is here」（几乎所有概率质量在此处），两者位置明显分开，用来演示「概率密度最大处」与「概率质量所在处」不是同一个地方。]

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 6.15 [2]</span>

Explain what is meant by an optimal binary symbol code. Find an optimal binary symbol code for the ensemble:

```math
\mathcal{A} = \{\mathrm{a}, \mathrm{b}, \mathrm{c}, \mathrm{d}, \mathrm{e}, \mathrm{f}, \mathrm{g}, \mathrm{h}, \mathrm{i}, \mathrm{j}\},
```

```math
P = \left\{ \frac{1}{100}, \frac{2}{100}, \frac{4}{100}, \frac{5}{100}, \frac{6}{100}, \frac{8}{100}, \frac{9}{100}, \frac{10}{100}, \frac{25}{100}, \frac{30}{100} \right\},
```

and compute the expected length of the code.

> <span style="color:#7f8c8d">译本复算：$H = \sum_i p_i \log_2 (1/p_i) = 2.7821$ bits。用 Huffman 算法得到一组码长 $\{6, 6, 5, 4, 4, 4, 3, 3, 2, 2\}$（对应 j, i, h, … 由概率降序排列），码字例如 `j` = `11`、`i` = `01`、`h` = `001`、`g` = `000`、`f` = `1011`、`e` = `1001`、`d` = `1000`、`c` = `10101`、`b` = `101001`、`a` = `101000`。Kraft 和 $\sum_i 2^{-l_i} = 1$（完备码），期望长度 $\sum_i p_i l_i = 2.81$ bits，落在 $[H, H+1)$ 之内且只比 $H$ 多 0.028 bit。</span>

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 6.16 [2]</span>

A string $y = x_1 x_2$ consists of two independent samples from an ensemble

```math
X: \mathcal{A}_X = \{\mathrm{a}, \mathrm{b}, \mathrm{c}\}; \quad P_X = \left\{ \frac{1}{10}, \frac{3}{10}, \frac{6}{10} \right\}.
```

What is the entropy of $y$? Construct an optimal binary symbol code for the string $y$, and find its expected length.

<!-- ===== p138 ===== -->
<span style="color:#7f8c8d">书内 p126 ｜ 6.8 Further exercises ／ Exercise 6.18（变长 symbol 的 source coding）</span>

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 6.17 [2]</span>

Strings of $N$ independent samples from an ensemble with $P = \{0.1, 0.9\}$ are compressed using an arithmetic code that is matched to that ensemble. Estimate the mean and standard deviation of the compressed strings' lengths for the case $N = 1000$. [ $H_2(0.1) \simeq 0.47$ ]

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 6.18 [3]</span> Source coding with variable-length symbols.

> 在讲 source coding 的那几章里，我们假定编码目标是二进制 alphabet $\{0, 1\}$，且两个 symbol 应当等频使用。本题探讨：如果不同 symbol 的传输时间不同，编码 alphabet 应当怎样使用。

一个穷学生免费用电话跟朋友通信：他选一个整数 $n \in \{1, 2, 3 \ldots\}$，让朋友的电话响 $n$ 声，然后在第 $n$ 声响到一半时挂断。这个过程被重复，于是一串 symbol $n_1 n_2 n_3 \ldots$ 被接收到。最优的通信方式是什么？如果选大的整数 $n$，消息传输就更久；如果只用小的整数 $n$，那么每个 symbol 承载的信息量就少。我们的目标是让单位时间内信息传输的速率最大化。

假定传输 $n$ 次响铃并重新拨号所需时间为 $l_n$ 秒。考虑 $n$ 上的一个概率分布 $\{p_n\}$。定义每 symbol 的平均时长为

```math
L(\mathbf{p}) = \sum_n p_n l_n \qquad (6.15)
```

<!-- ===== p139 ===== -->
<span style="color:#7f8c8d">书内 p127 ｜ Exercise 6.18 续 ／ 6.19–6.22 ／ 6.9 Solutions 起</span>

以及每 symbol 的熵为

```math
H(\mathbf{p}) = \sum_n p_n \log_2 \frac{1}{p_n}, \qquad (6.16)
```

请证明：要使平均每秒信息率最大，各 symbol 必须以如下形式的概率被使用

```math
p_n = \frac{1}{Z} 2^{-\beta l_n}, \qquad (6.17)
```

其中 $Z = \sum_n 2^{-\beta l_n}$，而 $\beta$ 满足隐式方程

```math
\beta = \frac{H(\mathbf{p})}{L(\mathbf{p})}, \qquad (6.18)
```

也就是说，$\beta$ 就是通信的速率。请证明这两个方程 (6.17)(6.18) 蕴含：$\beta$ 必须被设定得使

```math
\log Z = 0. \qquad (6.19)
```

假定信道具有性质

```math
l_n = n \ \text{seconds}, \qquad (6.20)
```

求出最优分布 $\mathbf{p}$，并证明最大信息率为每秒 1 bit。

若把 $\mathbf{p}$ 设为 $(1/2, 1/2, 0, 0, 0, 0, \ldots)$ —— 即只选 symbol $n = 1$ 与 $n = 2$，且两者等概率 —— 每秒信息率与之相比如何？

讨论上面导出的结果 (6.17)(6.19) 与 source coding 理论中的 Kraft inequality 之间的关系。

一个随机二进制 source，怎样才能被高效地编码成 symbol 序列 $n_1 n_2 n_3 \ldots$，以便在 (6.20) 定义的信道上传输？

> <span style="color:#7f8c8d">译本推导校验：用 Lagrange multiplier（拉格朗日乘子）对 $\max_{\mathbf{p}} H(\mathbf{p}) / L(\mathbf{p})$ 求驻点，得到 $-\log_2 p_n - 1/\ln 2 - \lambda l_n - \mu = 0$，即 $p_n \propto 2^{-\beta l_n}$，正是 (6.17)。再把 (6.17) 代回熵：$H = \sum_n p_n (\beta l_n + \log_2 Z) = \beta L + \log_2 Z$，与 (6.18) 联立即得 $\log_2 Z = 0$，也就是 $Z = 1$。(6.19) 因此不是额外假定，而是前两式的推论 —— 这一点正是题目要求你「show」的内容。</span>

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 6.19 [1]</span> How many bits does it take to shuffle a pack of cards?

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 6.20 [2]</span>

In the card game Bridge, the four players receive 13 cards each from the deck of 52 and start each game by looking at their own hand and bidding. The legal bids are, in ascending order 1♣, 1♦, 1♥, 1♠, 1NT, 2♣, 2♦, …, 7♠, 7NT, and successive bids must follow this order; a bid of, say, 2♦ may only be followed by higher bids such as 2♥ or 3♣ or 7NT. (Let us neglect the `double' bid.)

The players have several aims when bidding. One of the aims is for two partners to communicate to each other as much as possible about what cards are in their hands.

Let us concentrate on this task.

(a) After the cards have been dealt, how many bits are needed for North to convey to South what her hand is?

(b) Assuming that E and W do not bid at all, what is the maximum total information that N and S can convey to each other while bidding? Assume that N starts the bidding, and that once either N or S stops bidding, the bidding stops.


#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 6.21 [2]</span>

My old `arabic' microwave oven had 11 buttons for entering cooking times, and my new `roman' microwave has just five. The buttons of the roman microwave are labelled `10 minutes', `1 minute', `10 seconds', `1 second', and `Start'; I'll abbreviate these five strings to the symbols M, C, X, I, $\Sigma$. To enter one minute and twenty-three seconds (1:23), the arabic sequence is

```math
123\Sigma, \qquad (6.21)
```

and the roman sequence is

```math
\mathrm{CXXIII}\Sigma. \qquad (6.22)
```

Each of these keypads defines a code mapping the 3599 cooking times from 0:01 to 59:59 into a string of symbols.

[Figure 6.9：微波炉的两种替代键盘。左表为 `arabic`（阿拉伯）键盘：三列数字键 1 2 3 ／ 4 5 6 ／ 7 8 9，下方 0，再加一个启动键；右表为 `roman`（罗马）键盘：M、C、X、I、$\Sigma$ 五个键，M 对应 10 分钟、C 对应 1 分钟、X 对应 10 秒、I 对应 1 秒。表中并给出示例：$123 \leftrightarrow$ MX、$456 \leftrightarrow$ C I$_2$、$789$、$0$ 与 $02$ 等对照。]

(a) Which times can be produced with two or three symbols? (For example, 0:20 can be produced by three symbols in either code: XX$\Sigma$ and 20$\Sigma$.)

(b) Are the two codes complete? Give a detailed answer.

(c) For each code, name a cooking time that it can produce in four symbols that the other code cannot.

(d) Discuss the implicit probability distributions over times to which each of these codes is best matched.

(e) Concoct a plausible probability distribution over times that a real user might use, and evaluate roughly the expected number of symbols, and maximum number of symbols, that each code requires. Discuss the ways in which each code is inefficient or efficient.

(f) Invent a more efficient cooking-time-encoding system for a microwave oven.

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 6.22 [2, p.132]</span>

Is the standard binary representation for positive integers (e.g. $c_b(5) = 101$) a uniquely decodeable code?

Design a binary code for the positive integers, i.e., a mapping from $n \in \{1, 2, 3, \ldots\}$ to $c(n) \in \{0, 1\}^{+}$, that is uniquely decodeable. Try to design codes that are prefix codes and that satisfy the Kraft equality $\sum_n 2^{-l_n} = 1$.

> Motivations: any data file terminated by a special end of file character can be mapped onto an integer, so a prefix code for integers can be used as a self-delimiting encoding of files too. Large files correspond to large integers. Also, one of the building blocks of a `universal' coding scheme — that is, a coding scheme that will work OK for a large variety of sources — is the ability to encode integers. Finally, in microwave ovens, cooking times are positive integers!

Discuss criteria by which one might compare alternative codes for integers (or, equivalently, alternative self-delimiting codes for files).

### 6.9 Solutions（6.9 节 解答）

#### Solution to exercise 6.1（p.115）（exercise 6.1 的解答）

最坏情形是：要表示的那个区间恰好紧贴在一个 binary interval（二进制区间）的内侧。这时我们可以选图中所示两个二进制区间中的任意一个。这些二进制区间

<!-- ===== p140 ===== -->
<span style="color:#7f8c8d">书内 p128 ｜ 6.9 Solutions（6.1、6.3、6.5、6.6、6.8、6.12、6.13 起）</span>

（Solution 6.1 续）……这些二进制区间不小于 $P(x \mid H)/4$，因此二进制编码的长度不超过

```math
\log_2 \frac{1}{P(x \mid H)} + \log_2 4 ,
```

也就是比理想消息长度多两个 bit。

[Figure 6.10：arithmetic coding 在最坏情形下的终止。左侧竖条标为 `Source string's interval`（源串区间），高度 $P(x \mid H)$；右侧两条并列的二进制区间（`Binary intervals`），其中一条标记为选中；图中注明这两个二进制区间都不小于 $P(x \mid H)/4$。]

#### Solution to exercise 6.3（p.118）（exercise 6.3 的解答）

标准方法每个生成的 symbol 要用 32 个随机 bit，因此生成一千个样本需要 32 000 bit。

arithmetic coding 平均每个生成的 symbol 约用 $H_2(0.01) \simeq 0.081$ bit，因此生成一千个样本约需 83 bit（假定终止开销约 2 bit）。

1 的个数的涨落会使实际长度在这个均值附近波动，标准差约为 21。

> <span style="color:#7f8c8d">译本复算：长度约为 $14.5 + 6.64k$，其中 $k$ 是 1 的个数、$-\log_2 0.01 = 6.64$、$-\log_2 0.99 = 0.0145$；而 $k \sim \mathrm{Binomial}(1000, 0.01)$ 的标准差为 $\sqrt{1000 \times 0.01 \times 0.99} = 3.15$，故长度标准差约 $6.64 \times 3.15 = 20.9 \approx 21$，与书中数字一致。</span>

#### Solution to exercise 6.5（p.120）（exercise 6.5 的解答）

编码是 `010100110010110001100`，它来自如下解析

```math
0,\ 00,\ 000,\ 0000,\ 001,\ 00000,\ 000000 \qquad (6.23)
```

其编码为

```math
(\epsilon, 0),\ (1, 0),\ (10, 0),\ (11, 0),\ (010, 1),\ (100, 0),\ (110, 0). \qquad (6.24)
```

> <span style="color:#7f8c8d">译本复算：对串 `000000000000100000000000` 做贪心最长匹配，得到解析 $0, 00, 000, 0000, 001, 00000, 000000$（与 (6.23) 逐项一致）；指针取「该前缀在字典中的序号」的三位二进制（$\log_2 7 \approx 3$），拼出的输出串恰为 `010100110010110001100`（21 bit），与书中答案逐 bit 相同。</span>

#### Solution to exercise 6.6（p.120）（exercise 6.6 的解答）

解码结果为

```math
0100001000100010101000001.
```

#### Solution to exercise 6.8（p.123）（exercise 6.8 的解答）

本题与 exercise 6.7（p.123）等价。

从 $N$ 个对象中选出 $K$ 个，需要 $\log_2 \binom{N}{K}$ bit，约等于 $N H_2(K/N)$ bit。这种选择可以用 arithmetic coding 来做。该选择对应一个长度为 $N$ 的二进制串，其中为 1 的 bit 表示哪些对象被选中。开始时，1 的概率是 $K/N$，0 的概率是 $(N - K)/N$。此后，在已发出的长度为 $n$ 的串含 $k$ 个 1 的条件下，1 的概率是 $(K - k)/(N - n)$，0 的概率是 $1 - (K - k)/(N - n)$。

> <span style="color:#7f8c8d">译本复算：$N = 1000$、$K = 100$ 时 $\log_2 \binom{1000}{100} = 469.0$ bit，而 $N H_2(0.1) = 469.0$ bit，两者一致到小数点后一位 —— 该算术编码的代价正好是组合数的对数，一分不浪费。</span>

#### Solution to exercise 6.12（p.124）（exercise 6.12 的解答）

这个修改版 Lempel-Ziv 码仍然不是 `complete'（完备）的，因为例如在收满五个前缀之后，指针只能取串 000、001、010、011、100 之一，而不可能是 101、110 或 111。因此有些二进制串无法作为编码被产生出来。

#### Solution to exercise 6.13（p.124）（exercise 6.13 的解答）

entropy 低、却不能被 Lempel-Ziv 很好压缩的 source，例子包括下面这些（原文续于书内 p129，见下一份文件 p141）：

---

<!-- ===== 译者注 ===== -->

#### <span style="color:#1e8449;">[译注] pointer 是 LZ 全部的"压缩预算"来源 —— 从 §6.4 的 dictionary 到 gzip 的滑动窗口（对应 p119–p128）</span>

**机制：抽掉哪一件东西，整个 LZ 体系就崩了。**

LZ 的压缩不是来自「猜下一个符号」，而是来自**把重复内容折算成指向旧内容的编号**。设一次解析得到 $t$ 个 phrase（短语），第 $i$ 个 phrase 的 pointer 宽度是 $\lceil \log_2 i \rceil$ bit，外带 1 bit 新符号。于是整个文件的总码长约为 $\sum_{i=1}^{t} (\lceil \log_2 i \rceil + 1) \le t \log_2 t + 2t$ bit —— 注意这个上界里**没有 $n$（文件长度）**，只有 phrase 数 $t$。这就是全部机制：文件越长、重复越多，$t$ 相对 $n$ 越小，平均每字符摊到的 bit 就越少；而每个 phrase 的**内容重复部分在这个式子里零成本**。现在抽掉 pointer：重复的内容必须以原样再发一遍，$t$ 换成 $n$，压缩率即刻回到 1 —— 不是变差，是**概念本身消失**（那就只剩定长或 Huffman 编码，见 §6.6 对三类 code 的分类）。原文 p.119 那句"用 pointer 指向此前出现处"就是这条机制的完整陈述，表里 `(pointer, bit)` 一行的宽度变化（$11\to$ `01`、$010\to$ `100`、$10\to$ `001`）是它唯一的具体证据。

**原文自身的两处不严谨（照实说，不替作者圆场）。**

其一，p.119 正文说 pointer 用 $\lceil \log_2 s(n) \rceil$ bit，但同一张表的 `s(n) binary` 行把 $s(n)=1,2,\ldots,7$ 一律写成三位二进制（`001`…`111`）；而 `(pointer, bit)` 行用的却是**变宽**指针（$s(n)=2$ 时 `0`、$s(n)=3$ 时 `01`）。这两行不可能同时是 $\lceil \log_2 s(n) \rceil$ 的实现 —— 前者是"三位定宽示意"，后者才是实际编码。其二，$s(n)$ 被定义为"到第 $n$ 个 bit 时已枚举的子串数"，但表中 $s(n)=0$ 对应的是 $\lambda$ 这一列，而指针是从 $\lambda$ 之后才开始发的；也就是说 $s(n)$ 到底是"已枚举数"还是"下一个可用编号"，全文没有统一，读者需自己按 `(pointer, bit)` 行反推（该行自洽：$11$ 的前缀是 $1$ 号，宽 $\lceil\log_2 3\rceil = 2$ bit ⇒ `01`）。

**承重与消失测试。** 今天你按的每一次 `gzip`，都是 LZ77 的一个变体（Ziv and Lempel, 1977，书 p.121 明说）：窗口 32 KB、三段式查找用 hash chain，源码位置 `zlib/deflate.c` 的 `longest_match()` 与 `deflate_slow()`。消失测试：把 `longest_match()` 短路成"永远不命中"，deflate 就退化成它自己的第二级 —— 纯 Huffman（`trees.c` 的 `build_tree()`），对本章这种 20 942 bytes 的 LaTeX 文本会重新落到表 6.6 中 50% 量级那一档（`gzip` 的 39% 里有相当部分来自 LZ 层；精确拆分数字书中未给，此处标 `[未定位]`）。反方向的消失测试更锋利：把 pointer 宽度固定成 32 bit（不做 $\lceil \log_2 s(n)\rceil$ 变宽），短文件的压缩就会**变成负收益** —— 这正是 p.119 那句"在这个简单例子里编码反而更长"的成因，也是 gzip 对小文件（< 几百字节）常常不压缩的原因。

**L2 平行（挂到你已经学过的节点）。** CSAPP 的 cache 与 LZ 的 dictionary 是同一个机制在两个层次上的投影：都是**利用时间局部性，把"再次访问长东西"替换成"一个短编号"**。cache 命中时，地址（短编号）替代了 DRAM 往返（长内容），省的是 latency 与带宽；LZ 命中时，pointer（短编号）替代了重复字节，省的是 bit。差别在失配代价的方向：cache 失配只慢，LZ 失配只亏长度，都不会出错 —— 所以两者都不需要正确性证明，只需要**收益核算**。6.042J 的 pigeonhole principle 则直接给出 exercise 6.4 的一句话证明：若某些串被压短，映射不可能是单射（$|\{0,1\}^{\le L}| < |\{0,1\}^{\le L+1}|$），必有一些串被拉长。

**L1 上游 = Kraft 预算的时间版。** exercise 6.18（p.125–126）把"code 长度预算"从 bit 换成**秒**：符号 $n$ 耗时 $l_n = n$ 秒，最优分布是 $p_n \propto 2^{-\beta l_n}$，且 $\log Z = 0$ —— 这正好是 Kraft inequality $\sum_n 2^{-l_n} \le 1$ 在"代价是时间而非长度"时取等号的版本，$\beta$ 就是每秒钟传输的信息率。也就是说：Kraft 不等式不是"二进制"的性质，它是**任何可加资源预算**的性质（6.041 里你见过同样的形式：约束下的最大 entropy 用 Lagrange multiplier 求解，$\beta$ 就是那个乘子）。这条连接是全章最值得记住的一句。

**L4 你今天就能做的验证。** 生成 $10^6$ 个字符、1% 为 1 的偏置文件，跑 `gzip -9` 与 `bzip2 -9`，对照表 6.7 的 20 646 / 11 260 bytes，看现代实现在这个"LZ 不擅长"的 source 上补回来多少 —— 若 `bzip2` 接近 $10^6 H_2(0.01)/8 \simeq 10\,100$ bytes（表中 ppmz 已达 10 447），说明 LZ 的失效点确实在"重复结构不存在"，而不在"实现不好"。

（本节公式均为笔者的粗估与核对，不是原书内容；原书未给 LZ 码长的界。）
