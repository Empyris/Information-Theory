# 第 4 章末 Solutions 与第 5 章 Symbol Codes（符号码）· 双语对照

> 源书：David J.C. MacKay, Information Theory, Inference, and Learning Algorithms (CUP 2003, Version 7.2)，本块 PDF p101-p120 = 书内 p089-p108
>
> <span style="color:#7f8c8d">术语约定：核心信息论术语首现给 `English（中文）`，之后一律使用 English 原词。公式行内 `$...$`，块级三反引号 math 围栏；图以 `[Figure N：描述]` 保留。</span>

<!-- ===== p101 ===== -->
<span style="color:#7f8c8d">书内 p089 ｜ 4.8: Solutions</span>

#### Solution to exercise 4.20（p.86）（exercise 4.20 的解答）

函数 $f(x)$ 有反函数

```math
g(y) = y^{1/y}. \qquad (4.54)
```

注意

```math
\log g(y) = \frac{1}{y} \log y. \qquad (4.55)
```

我通过以 $y$ 为纵轴、$g(y)$ 为横轴画 $g(y)$，得到了 $f(x)$ 的试探性图形。所得图形提示：$f(x)$ 在 $x \in (0, 1)$ 上单值，而且看上去出人意料地行为良好、相当平常；对 $x \in (1, e^{1/e})$，$f(x)$ 是双值的。$f(\sqrt{2})$ 同时等于 2 与 4。对 $x > e^{1/e}$（约 1.44），$f(x)$ 无穷大。不过也可以辩称，这种画 $f(x)$ 的方法只有部分有效——如果我们把 $f$ 定义为函数序列 $x, x^x, x^{x^x}, \ldots$ 的极限；由于在 $x = (1/e)^e$ 处出现 pitchfork bifurcation（叉式分岔），这个序列在 $0 < x \le (1/e)^e \simeq 0.07$ 上没有极限；而在 $x \in (1, e^{1/e})$ 上，序列的极限是单值的——即图中画出的两个值中较低的那个。

[Figure 4.15：$g(y) = y^{1/y}$ 的图形（上图），以及由它反推得到的 $f(x)$ 图形（下方两个小图）。纵轴范围约 0 到 50，横轴 0 到 1.4。]

<!-- ===== p102 ===== -->
<span style="color:#7f8c8d">书内 p090 ｜ 4.8: Solutions ／ 第 5 章开篇</span>

上一章我们看到了一条熵作为平均 information content 度量之基础地位的证明。我们定义了一个使用定长块码的 data compression 方案，并证明：随着 $N$ 增大，可以把 $N$ 个 i.i.d. 变量 $x = (x_1, \ldots, x_N)$ 编码成一个长为 $N(H(X) + \epsilon)$ bit 的块，且错误概率趋于零；而如果我们试图把 $X^N$ 编码成 $N(H(X) - \epsilon)$ bit，那么错误概率实际上就是 1。

我们由此验证了 data compression 的可能性，但证明中定义的块码并没有给出实用算法。本章与下一章我们研究实用的 data compression 算法。上一章的压缩方案使用大的定长块，并且是有损的；下一章我们讨论变长压缩方案，它们对小块尺寸实用，而且无损。

想象一只装满水的橡胶手套。如果我们挤压手套的两个指头，手套的其他某处就必然膨胀，因为水的总体积是常数。（水基本上不可压缩。）同理，如果方案无损，当我们缩短某些结果的 codeword（码字）时，必然有别的 codeword 变长。本章我们将找出「水的体积」在 information theory 中的对应物。

在读第 5 章之前，你应当已经做过 exercise 2.26（p.37）。我们将使用下列关于区间的记号：

- $x \in [1, 2)$ 表示 $x \ge 1$ 且 $x < 2$；
- $x \in (1, 2]$ 表示 $x > 1$ 且 $x \le 2$。

## 5 Symbol Codes（第 5 章 符号码）

本章讨论 variable-length symbol code（变长符号码），它一次编码一个 source symbol，而不是编码 $N$ 个 source symbol 组成的大串。这类码是 lossless（无损）的：与上一章的块码不同，它们保证压缩与解压都不出错；但码有时可能产生比原 source 串更长的编码串。

其思路是：把较短的编码指派给概率较大的结果、较长的编码指派给概率较小的结果，从而在平均意义上实现压缩。

关键问题是：

**symbol code 无损会带来什么后果？** 如果某些 codeword 被缩短，那么其他 codeword 必须加长多少？

**让压缩变得实用。** 我们如何保证一个 symbol code 容易 decoding（解码）？

**optimal symbol code。** 我们应当如何指派 codelength（码长）以取得最佳压缩，而最佳可达的压缩又是多少？

我们再次验证 Shannon information content 与 entropy 的基础地位，证明：

#### <span style="color:#c0392b">Source coding theorem（symbol codes）（symbol code 的信源编码定理）</span>

对 ensemble $X$，存在一种变长编码 $C$，使得一个被编码符号的平均长度 $L(C, X)$ 满足 $L(C, X) \in [H(X), H(X) + 1)$。平均长度等于 entropy $H(X)$ 当且仅当每个结果的 codelength 等于它的 Shannon information content。

我们还将定义一个构造性过程，即 Huffman coding algorithm（Huffman 编码算法），它产生 optimal symbol code。

#### Notation for alphabets（alphabet 的记号）

$\mathcal{A}^N$ 表示由集合 $\mathcal{A}$ 中元素组成的有序 $N$ 元组的集合，也就是所有长度为 $N$ 的串。符号 $\mathcal{A}^+$ 表示由集合 $\mathcal{A}$ 中元素组成的所有有限长度串的集合。

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 5.1（例 5.1）</span>

$\{0, 1\}^3 = \{000, 001, 010, 011, 100, 101, 110, 111\}$。

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 5.2（例 5.2）</span>

$\{0, 1\}^+ = \{0, 1, 00, 01, 10, 11, 000, 001, \ldots\}$。

<!-- ===== p103 ===== -->
<span style="color:#7f8c8d">书内 p091 ｜ 第 5 章章首页</span>

（书内 p091 为第 5 章章首页：整页只有章号「5」与标题「Symbol Codes」，没有其他正文段落，故本章标题已在上一块给出，此处只留页码锚点。）

<!-- ===== p104 ===== -->
<span style="color:#7f8c8d">书内 p092 ｜ 5 -- Symbol Codes</span>

### 5.1 Symbol codes（symbol code）

#### <span style="color:#2471a3;">**[definition]**</span> <span style="color:#2471a3">Definition（定义）：symbol code（符号码）</span>

<span style="color:#00838f">ensemble $X$ 的（二进制）symbol code $C$ 是从 $x$ 的取值范围 $\mathcal{A}_X = \{a_1, \ldots, a_I\}$ 到 $\{0, 1\}^+$ 的一个 mapping（映射）。$c(x)$ 记作与 $x$ 对应的 codeword，$l(x)$ 记作它的长度，$l_i = l(a_i)$。</span>

<span style="color:#00838f">extended code（扩展码）$C^+$ 是从 $\mathcal{A}_X^+$ 到 $\{0, 1\}^+$ 的一个 mapping，由相应的 codeword 不加标点地 concatenation（串接）得到：</span>

```math
c^+(x_1 x_2 \ldots x_N) = c(x_1)c(x_2)\ldots c(x_N). \qquad (5.1)
```

[这里「mapping」一词是「function」的同义词。]

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 5.3（例 5.3）</span>

设 ensemble $X$ 由

```math
\mathcal{A}_X = \{ a, b, c, d \}, \qquad P_X = \{ 1/2, 1/4, 1/8, 1/8 \}
```

定义，其 symbol code 为旁边列出的 $C_0$：

| $a_i$ | $c(a_i)$ | $l_i$ |
|---|---|---|
| a | 1000 | 4 |
| b | 0100 | 4 |
| c | 0010 | 4 |
| d | 0001 | 4 |

使用 extended code，我们可以把 $acdbac$ 编码为

```math
c^+(acdbac) = 100000100001010010000010.
```

一个有用的 symbol code 有三条基本要求。第一，任何编码串都必须有 unique decoding（唯一解码）。第二，symbol code 必须容易解码。第三，码应当取得尽可能多的压缩。

#### Any encoded string must have a unique decoding（任何编码串必须有唯一解码）

#### <span style="color:#2471a3;">**[definition]**</span> <span style="color:#2471a3">Definition（定义）：uniquely decodeable（唯一可译）</span>

<span style="color:#00838f">若在 extended code $C^+$ 下没有两个不同的串具有相同的编码，即</span>

```math
\forall x, y \in \mathcal{A}_X^+, \; x \ne y \Rightarrow c^+(x) \ne c^+(y), \qquad (5.4)
```

<span style="color:#00838f">则称码 $C(X)$ 是 uniquely decodeable 的。</span>

上面定义的码 $C_0$ 就是一个 uniquely decodeable 的码的例子。

#### The symbol code must be easy to decode（symbol code 必须容易解码）

如果一个 codeword 一到达就能立刻辨认出它的结束，那么这个 symbol code 是最容易解码的；这意味着任何 codeword 都不能是另一个 codeword 的 prefix（前缀）。[词 $c$ 是另一个词 $d$ 的 prefix，是指存在一个尾串 $t$，使串接 $ct$ 与 $d$ 相同。例如 1 是 101 的 prefix，10 也是。]

我们后面会证明，把 symbol code 限制为 prefix code 不会带来任何性能损失。

#### <span style="color:#2471a3;">**[definition]**</span> <span style="color:#2471a3">Definition（定义）：prefix code（前缀码）</span>

<span style="color:#00838f">若没有任何 codeword 是任何其他 codeword 的 prefix，则称该 symbol code 为 prefix code。</span>

<span style="color:#00838f">prefix code 也称为 instantaneous code（即时码）或 self-punctuating code（自定界码），因为编码串可以从左到右解码，不必向前窥视后续的 codeword。codeword 的结束可以立即辨认。prefix code 是 uniquely decodeable 的。</span>

> <span style="color:#7f8c8d">prefix code 也称为「prefix-free code」或「prefix condition code」。</span>

prefix code 对应于树，如下一页页边的插图所示。

<!-- ===== p105 ===== -->
<span style="color:#7f8c8d">书内 p093 ｜ 5.1: Symbol codes</span>

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 5.4（例 5.4）</span>

码 $C_1 = \{0, 101\}$ 是 prefix code，因为 0 不是 101 的 prefix，101 也不是 0 的 prefix。

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 5.5（例 5.5）</span>

设 $C_2 = \{1, 101\}$。这个码不是 prefix code，因为 1 是 101 的 prefix。

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 5.6（例 5.6）</span>

码 $C_3 = \{0, 10, 110, 111\}$ 是 prefix code。

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 5.7（例 5.7）</span>

码 $C_4 = \{00, 01, 10, 11\}$ 是 prefix code。

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 5.8 [1, p.104]</span>

Is C_2 uniquely decodeable?

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 5.9（例 5.9）</span>

考虑 exercise 4.1（p.66）与 figure 4.2（p.69）。任何能确定 odd ball 以及它是重是轻的称重策略，都可以看成给 24 个可能状态各指派一个 ternary code（三进制码）。这个码是 prefix code。

[页边插图：prefix code 的树形表示。$C_1$ 为 $0$ / $101$（不完备）；$C_3$ 为 $0$ / $10$ / $110$ / $111$；$C_4$ 为 $00$、$01$、$10$、$11$（完备）。]

> <span style="color:#7f8c8d">prefix code 可以在二叉树上表示。complete prefix code（完备前缀码）对应没有未使用分支的二叉树。$C_1$ 是不完备的码。</span>

#### The code should achieve as much compression as possible（码应当取得尽可能多的压缩）

ensemble $X$ 的 symbol code $C$ 的 expected length（期望长度）$L(C, X)$ 是

```math
L(C, X) = \sum_{x \in \mathcal{A}_X} P(x)\, l(x). \qquad (5.5)
```

我们也可以把这个量写成

```math
L(C, X) = \sum_{i=1}^{I} p_i l_i \qquad (5.6)
```

其中 $I = |\mathcal{A}_X|$。

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 5.10（例 5.10）</span>

设

```math
\mathcal{A}_X = \{ a, b, c, d \}, \qquad P_X = \{ 1/2, 1/4, 1/8, 1/8 \}, \qquad (5.7)
```

并考虑码 $C_3$。$X$ 的 entropy 是 1.75 bit，而 $C_3$ 的 expected length $L(C_3, X)$ 也是 1.75 bit。符号序列 $x = (acdbac)$ 被编码为 $c^+(x) = 0110111100110$。$C_3$ 是 prefix code，因此是 uniquely decodeable 的。注意 codeword 长度满足 $l_i = \log_2(1/p_i)$，等价地 $p_i = 2^{-l_i}$。

| $a_i$ | $p_i$ | $h(p_i)$ | $l_i$ | $c(a_i)$ |
|---|---|---|---|---|
| a | 1/2 | 1.0 | 1 | 0 |
| b | 1/4 | 2.0 | 2 | 10 |
| c | 1/8 | 3.0 | 3 | 110 |
| d | 1/8 | 3.0 | 3 | 111 |

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 5.11（例 5.11）</span>

考虑同一个 ensemble $X$ 的定长码 $C_4$。expected length $L(C_4, X)$ 是 2 bit。

| $a_i$ | $c(a_i)$ | $a_i$ | $c(a_i)$ |
|---|---|---|---|
| a | 00 | a | 0 |
| b | 01 | b | 1 |
| c | 10 | c | 00 |
| d | 11 | d | 11 |

（上表左半为 $C_4$，右半为 $C_5$。）

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 5.12（例 5.12）</span>

考虑 $C_5$。expected length $L(C_5, X)$ 是 1.25 bit，小于 $H(X)$。但这个码不是 uniquely decodeable 的。序列 $x = (acdbac)$ 编码为 000111000，它也可以解码为 $(cabdca)$。

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 5.13（例 5.13）</span>

考虑码 $C_6$。这个码的 expected length $L(C_6, X)$ 是 1.75 bit。符号序列 $x = (acdbac)$ 编码为 $c^+(x) = 0011111010011$。

$C_6$ 是 prefix code 吗？不是，因为 $c(a) = 0$ 同时是 $c(b)$ 与 $c(c)$ 的 prefix。

| $a_i$ | $c(a_i)$ | $p_i$ | $h(p_i)$ | $l_i$ |
|---|---|---|---|---|
| a | 0 | 1/2 | 1.0 | 1 |
| b | 01 | 1/4 | 2.0 | 2 |
| c | 011 | 1/8 | 3.0 | 3 |
| d | 111 | 1/8 | 3.0 | 3 |

<!-- ===== p106 ===== -->
<span style="color:#7f8c8d">书内 p094 ｜ 5 -- Symbol Codes</span>

$C_6$ 是 uniquely decodeable 的吗？这并不那么显然。如果你认为它可能不是 uniquely decodeable 的，就试着找一对串 $x$ 与 $y$ 具有相同编码，从而证明它不是。[uniquely decodeable 的定义见 (5.4) 式。]

$C_6$ 当然不易解码。当我们收到 `00` 时，$x$ 可能以 `aa`、`ab` 或 `ac` 开头。一旦收到 `001111`，第二个符号仍然有歧义，因为 $x$ 可能是 `abd. . .` 或 `acd. . .`。但最终，当编码流里出现下一个 0 时，唯一解码就成形了。

$C_6$ 事实上是 uniquely decodeable 的。与 prefix code $C_3$ 比较，我们看到 $C_6$ 的 codeword 是 $C_3$ 的倒序。$C_3$ 是 uniquely decodeable 的，这就证明了 $C_6$ 也是，因为来自 $C_6$ 的任何串都等同于一个来自 $C_3$ 的串倒过来读。

### 5.2 What limit is imposed by unique decodeability?（unique decodeability 施加了什么限制？）

现在我们问：给定一列正整数 $\{l_i\}$，是否存在一个以这些整数为 codeword 长度的 uniquely decodeable 码？在这个阶段，我们忽略不同符号的概率；一旦我们对 unique decodeability 理解得更好，我们再把概率引回来，讨论如何做出 optimal uniquely decodeable symbol code。

在上面那些例子里，我们已经观察到：如果我们取一个像 $\{00, 01, 10, 11\}$ 这样的码，并把其中一个 codeword 缩短，例如 $00 \to 0$，那么只有在把其他 codeword 加长的情况下，我们才能保持 unique decodeability。于是似乎存在一个受约束的预算（budget），我们可以把它花在 codeword 上，较短的 codeword 更贵。

让我们探索这个 budget 的性质。如果我们纯粹用长度为 $l = 3$ 的 codeword 构造一个码，最多能有多少个 codeword 同时保持 unique decodeability？答案是 $2^l = 8$ 个。一旦我们把这八个 codeword 全选完了，还有什么办法能给码再加上某个其他长度的 codeword 同时保持 unique decodeability 吗？看来没有。

<!-- ===== p107 ===== -->
<span style="color:#7f8c8d">书内 p095 ｜ 5.2: What limit is imposed by unique decodeability?</span>

如果我们做一个码，其中包含一个长度为一的 codeword「0」，其他 codeword 都是长度三，那会怎样？我们能有多少个长度为三的 codeword？如果只考虑 prefix code，那么我们只能有四个长度为三的 codeword，即 $\{100, 101, 110, 111\}$。其他码呢？还有别的选择长度 3 的 codeword 的办法能给出更多 codeword 吗？直觉上我们认为不太可能。一个长度为 3 的 codeword，其代价似乎是长度 1 的 codeword 的 $2^2 = 4$ 分之一。

我们定义一个总量为 1 的 budget，可以花在 codeword 上。如果我们把长度为 $l$ 的 codeword 的代价设为 $2^{-l}$，那么我们就有一个与上面讨论的例子相符的定价系统。长度为 3 的 codeword 每个花 1/8；长度为 1 的 codeword 每个花 1/2。我们可以把 budget 花在任何 codeword 上。如果我们超出 budget，那么这个码肯定不是 uniquely decodeable 的。反过来，如果

```math
\sum_i 2^{-l_i} \le 1, \qquad (5.8)
```

这个条件称为 Kraft inequality（Kraft 不等式），那么这个码就可能（虽然不必然）是 uniquely decodeable 的。

#### <span style="color:#2471a3;">**[theorem]**</span> <span style="color:#c0392b">The Kraft inequality（Kraft 不等式）</span>

<span style="color:#00838f">设 $C$ 是一个 uniquely decodeable 的码，其 codeword 长度为 $l_1, \ldots, l_I$。那么</span>

```math
\sum_i 2^{-l_i} \le 1. \qquad (5.9)
```

我们希望得到 uniquely decodeable 的码；prefix code 是 uniquely decodeable 的，而且容易解码。所以，如果我们能把注意力限制在 prefix code 上，日子会好过些。幸运的是，对任何 source 都存在一个同时是 prefix code 的 optimal symbol code。

#### <span style="color:#2471a3;">**[theorem]**</span> <span style="color:#c0392b">Kraft inequality and prefix codes（Kraft 不等式与 prefix code）</span>

给定一组满足 Kraft 不等式的 codeword 长度，存在一个以这些长度为 codeword 长度的 uniquely decodeable prefix code。

Kraft 不等式也许更准确的叫法是 Kraft–McMillan inequality：Kraft 证明了若不等式成立，则存在具有给定长度的 prefix code。McMillan（1956）证明其逆命题：unique decodeability 蕴含该不等式成立。

<span style="color:#1e8449;">**[译注]**</span> **Kraft 不等式的力量全在"反向"那一半：给定长度表，它保证 prefix code 一定造得出来——这是整个第 5 章的可行域**

预算式 $\sum_i 2^{-l_i}\le 1$ 的经济学解释：长度 $l$ 的 codeword 占码空间 $2^{-l}$ 的份额，因为二叉树上一旦在某节点放码字，它的整棵子树（$2^{-l}$ 个叶位）全部被封死。正向（prefix code $\Rightarrow$ 不等式）只排除不可能的长度表；**反向（不等式 $\Rightarrow$ 存在 prefix code）才给出构造**：把长度按升序排，依次在「最左可用位置」放码字、封其子树，由于预算不超 1，永远不会走到树外。抽掉反向，Huffman 之后所有"最优码长是多少"的讨论都失去可行域——你只能说"这些长度不违反必要条件"，无法宣称"所以我能造出来"。

数字检验：长度表 $\{1,3,3,3,3\}$ 的预算 $=\frac12+4\cdot\frac18=1$，等号成立 $\Rightarrow$ 完备码，恰是 $\{0,100,101,110,111\}$；把其中一个 3 改成 2 得 $0.5+0.25+3\times0.125=1.125>1$，立刻不可实现。

挂载（真同构，不是术语对照）：Kraft 的"子树封死"就是 6.042J 的节点容量计数（深度 $l$ 的子树有 $2^{-l}$ 的叶位比例），与 Ch6 arithmetic coding 的**区间嵌套**是同一件事的二叉版与实数版：那里一个字串占 $[0,1)$ 里长度等于其概率的区间，这里一个码字占树上一个 $2^{-l}$ 的子树。

坐标：§5.2（原书 p.95，PDF p.107），式 (5.8)(5.9)；证明用 $\left(\sum 2^{-l_i}\right)^N$ 的计数论证（式 (5.10)），即把 $N$ 个码字并置后仍不能超过 $2^{N\max l}$ 个位置。

#### [proof] *Proof of the Kraft inequality（Kraft 不等式的证明）*

定义 $S = \sum_i 2^{-l_i}$。考虑量

```math
S_N = \left( \sum_i 2^{-l_i} \right)^N = \sum_{i_1=1}^{I} \sum_{i_2=1}^{I} \cdots \sum_{i_N=1}^{I} 2^{-(l_{i_1} + l_{i_2} + \cdots + l_{i_N})} . \qquad (5.10)
```

指数上的量 $(l_{i_1} + l_{i_2} + \cdots + l_{i_N})$ 就是串 $x = a_{i_1} a_{i_2} \ldots a_{i_N}$ 的编码长度。对每一个长度为 $N$ 的串 $x$，上面的和式中恰有一项。引入数组 $A_l$，它统计有多少个串 $x$ 的编码长度为 $l$。于是，定义 $l_{\min} = \min_i l_i$ 与 $l_{\max} = \max_i l_i$：

```math
S_N = \sum_{l = N l_{\min}}^{N l_{\max}} 2^{-l} A_l . \qquad (5.11)
```

现在假定 $C$ 是 uniquely decodeable 的，即对所有 $x \ne y$ 有 $c^+(x) \ne c^+(y)$。把注意力集中在编码长度为 $l$ 的那些 $x$ 上。长度为 $l$ 的二进制串总共有 $2^l$ 个，所以必然有 $A_l \le 2^l$。于是

```math
S_N = \sum_{l = N l_{\min}}^{N l_{\max}} 2^{-l} A_l \le \sum_{l = N l_{\min}}^{N l_{\max}} 1 = N l_{\max}. \qquad (5.12)
```

因此对所有 $N$ 都有 $S_N \le N l_{\max}$。现在，如果 $S$ 大于 1，那么随着 $N$ 增大，$S_N$ 会是一个指数增长函数，而对足够大的 $N$，指数函数总会超过像 $l_{\max} N$ 这样的多项式。但我们的结果（$S_N \le N l_{\max}$）对任何 $N$ 都成立。因此 $S \le 1$。$\square$

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 5.14 [3, p.104]</span>

Prove the result stated above, that for any set of codeword lengths {l_i} satisfying the Kraft inequality, there is a prefix code having those lengths.

<!-- ===== p108 ===== -->
<span style="color:#7f8c8d">书内 p096 ｜ 5 -- Symbol Codes</span>

[Figure 5.1：symbol coding budget（符号编码预算）。每个 codeword（长度为 $l$）的「代价」$2^{-l}$ 用它所写方框的大小表示。构造 uniquely decodeable 码时可用的总预算为 1。图中把 candidate codeword 按长度排列成货架：最长一行的方框标着 0000, 0001, 0010, 0011, 0100, 0101, 0110, 0111, 1000, 1001, 1010, 1011, 1100, 1101, 1110, 1111（各占 1/16 预算），上一行是 000, 001, 010, 011, 100, 101, 110, 111（各占 1/8），再上一行是 00, 01, 10, 11（各占 1/4），再上一行是 0, 1（各占 1/2）。你可以把这张图看作一个 codeword 超市：codeword 按长度排成过道，每个 codeword 的代价由它在货架上方框的大小表示。如果你取走的 codeword 代价之和超过预算，你的码就不是 uniquely decodeable 的。]

[Figure 5.2：5.1 节中 $C_0$、$C_3$、$C_4$、$C_6$ 各自选中的 codeword 集合。]

Kraft 不等式的一个图示视角可能有助于你解这道练习。想象我们正在挑选 codeword 以构造一个 symbol code。我们可以把所有候选 codeword 画在一个超市里，超市用方框面积显示 codeword 的「代价」（图 5.1）。可用的总预算——也就是 Kraft 不等式右端的那个「1」——画在一侧。5.1 节讨论过的某些码见图 5.2。注意那些 prefix code（$C_0$、$C_3$、$C_4$）具有这样的性质：在任何被选中的 codeword 的右侧，没有被选中的 codeword —— 因为 prefix code 对应树。注意 complete prefix code 对应没有未使用分支的完备树。

现在我们可以把符号的概率 $\{p_i\}$ 放回来了。给定一组符号概率（例如图 2.1 中的英语语言概率），我们如何做出最好的 symbol code，即 expected length $L(C, X)$ 尽可能小的那个？而那个最小可达的 expected length 又是多少？如何指派 codeword 长度并不显然。如果我们把短 codeword 给概率较大的符号，expected length 可能减小；另一方面，由 Kraft 不等式，缩短某些 codeword 必然导致其他 codeword 加长。

<!-- ===== p109 ===== -->
<span style="color:#7f8c8d">书内 p097 ｜ 5.3: What's the most compression that we can hope for?</span>

### 5.3 What's the most compression that we can hope for?（我们能期望的最大压缩是多少？）

我们希望最小化码的 expected length，

```math
L(C, X) = \sum_i p_i l_i . \qquad (5.13)
```

你可能已经猜到，entropy 作为码的 expected length 的下界出现。

#### <span style="color:#2471a3;">**[theorem]**</span> <span style="color:#c0392b">Lower bound on expected length（expected length 的下界）</span>

uniquely decodeable 码的 expected length $L(C, X)$ 以 $H(X)$ 为下界。

#### [proof] *Proof（证明）*

我们定义 implicit probabilities（隐含概率）$q_i \equiv 2^{-l_i}/z$，其中 $z = \sum_i 2^{-l_i}$，于是 $l_i = \log \frac{1}{q_i} - \log z$。然后我们使用 Gibbs' inequality（Gibbs 不等式）$\sum_i p_i \log \frac{1}{q_i} \ge \sum_i p_i \log \frac{1}{p_i}$（等号成立当 $q_i = p_i$），以及 Kraft 不等式 $z \le 1$：

```math
\begin{aligned}
L(C, X) &= \sum_i p_i l_i = \sum_i p_i \log \frac{1}{q_i} - \log z \qquad (5.14)\
&\ge \sum_i p_i \log \frac{1}{p_i} - \log z \qquad (5.15)\
&\ge H(X). \qquad (5.16)
\end{aligned}
```

等式 $L(C, X) = H(X)$ 只有在 Kraft 等式 $z = 1$ 成立、并且 codelength 满足 $l_i = \log(1/p_i)$ 时才能达到。$\square$

这是一个重要的结果，所以我们再说一遍：

#### <span style="color:#2471a3;">**[theorem]**</span> <span style="color:#c0392b">Optimal source codelengths（最优的 source codelength）</span>

<span style="color:#00838f">expected length 只在 codelength 等于 Shannon information content 时才被最小化、并且等于 $H(X)$：</span>

```math
l_i = \log_2(1/p_i). \qquad (5.17)
```

#### <span style="color:#2471a3;">**[theorem]**</span> <span style="color:#c0392b">Implicit probabilities defined by codelengths（由 codelength 定义的隐含概率）</span>

<span style="color:#00838f">反过来，任何一组 codelength $\{l_i\}$ 都隐含地定义一个 probability distribution $\{q_i\}$，</span>

```math
q_i \equiv 2^{-l_i}/z, \qquad (5.18)
```

<span style="color:#00838f">对这些概率而言，那些 codelength 就是 optimal codelength。如果码是 complete 的，那么 $z = 1$，implicit probabilities 由 $q_i = 2^{-l_i}$ 给出。</span>

<!-- ===== p110 ===== -->
<span style="color:#7f8c8d">书内 p098 ｜ 5 -- Symbol Codes</span>

### 5.4 How much can we compress?（我们能压缩多少？）

所以，我们不能压缩到 entropy 之下。那么我们能期望多接近 entropy 呢？

#### <span style="color:#2471a3;">**[theorem]**</span> <span style="color:#c0392b">Theorem 5.1（定理 5.1）：Source coding theorem for symbol codes（symbol code 的信源编码定理）</span>

对 ensemble $X$，存在一个 prefix code $C$，其 expected length 满足

```math
H(X) \le L(C, X) < H(X) + 1. \qquad (5.19)
```

#### [proof] *Proof（证明）*

我们把这些 codelength 设成略大于最优长度的整数：

```math
l_i = \lceil \log_2(1/p_i) \rceil \qquad (5.20)
```

其中 $\lceil l \rceil$ 表示大于或等于 $l$ 的最小整数。[我们并不是断言 optimal code 必然使用这些长度，我们只是选择这些长度，因为它们可以用来证明定理。]

我们通过确认 Kraft 不等式成立，来检查存在具有这些长度的 prefix code。

```math
\sum_i 2^{-l_i} = \sum_i 2^{-\lceil \log_2(1/p_i) \rceil} \le \sum_i 2^{-\log_2(1/p_i)} = \sum_i p_i = 1. \qquad (5.21)
```

然后我们确认

```math
L(C, X) = \sum_i p_i \lceil \log(1/p_i) \rceil < \sum_i p_i \left( \log(1/p_i) + 1 \right) = H(X) + 1. \qquad (5.22)
```

$\square$

#### The cost of using the wrong codelengths（使用错误 codelength 的代价）

如果我们使用的码，其长度不等于 optimal codelength，那么平均消息长度会比 entropy 大。

如果真实概率是 $\{p_i\}$，而我们使用一个长度为 $l_i$ 的 complete code，那么可以把这些长度看作定义了 implicit probabilities $q_i = 2^{-l_i}$。从 (5.14) 式继续，平均长度是

```math
L(C, X) = H(X) + \sum_i p_i \log \frac{p_i}{q_i}, \qquad (5.23)
```

也就是说，它超出 entropy 的量正是 relative entropy $D_{KL}(p||q)$（定义见 p.34）。

[Figure 5.3：一个需要 symbol code 的 ensemble（英语单字母统计）。

| $x$ | $P(x)$ | $x$ | $P(x)$ | $x$ | $P(x)$ |
|---|---|---|---|---|---|
| a | 0.0575 | j | 0.0006 | s | 0.0567 |
| b | 0.0128 | k | 0.0084 | t | 0.0706 |
| c | 0.0263 | l | 0.0335 | u | 0.0334 |
| d | 0.0285 | m | 0.0235 | v | 0.0069 |
| e | 0.0913 | n | 0.0596 | w | 0.0119 |
| f | 0.0173 | o | 0.0689 | x | 0.0073 |
| g | 0.0133 | p | 0.0192 | y | 0.0164 |
| h | 0.0313 | q | 0.0008 | z | 0.0007 |
| i | 0.0599 | r | 0.0508 | 空格 | 0.1928 |]

### 5.5 Optimal source coding with symbol codes: Huffman coding（symbol code 的最优 source coding：Huffman coding）

给定一组概率 $P$，我们如何设计一个 optimal prefix code？例如，对图 5.3 所示的英语语言 ensemble，最好的 symbol code 是什么？当我们说「optimal」时，先假定我们的目标是最小化 expected length $L(C, X)$。

#### How not to do it（不要这样做）

人们可能试图把集合 $\mathcal{A}_X$ 大致分成两半，然后继续对子集二分，从而从根开始定义一个二叉树。这种构造的精神是对的，就像称重问题那样，但它不一定最优；它达到的是 $L(C, X) \le H(X) + 2$。

#### The Huffman coding algorithm（Huffman 编码算法）

现在我们给出一个漂亮而简单的算法，用来找 optimal prefix code。诀窍是反着构造码，从 codeword 的尾部开始；我们从叶节点开始构造这棵二叉树。

<span style="color:#1e8449;">**[译注]**</span> **Huffman 的最优性靠交换论证，不靠任何公式——抽掉它，你只剩 $L\le H+1$ 的 Shannon–Fano 上界**

算法本身（反复合并两个最小概率）只是一行代码；正确性在证明里：最优树中概率最小的两个符号**可以**被摆成最深的兄弟对（若不在，把它们与最深的一对交换，$L$ 不增——因为最深的码字最长，交换不会让短码字变长）。这一步成立后，合并后的问题与原问题的最优值满足同一递推，归纳即得。抽掉交换论证，"合并最小两者"就只是启发式：它仍会产出一个 prefix code，但你无法宣称它达到 $\min L$，也就无法把 §5.4 的界 $H\le L<H+1$ 收成一个**紧的**最优值陈述。

结构性代价必须记住：最优性只在 symbol code 类里成立。$H=0.01$ bit/符号的源，Huffman 仍要付 $\ge 1$ bit/符号（每个码字至少 1 bit），这不是算法差，是类的天花板——突破它必须上**块码或 arithmetic coding**（Ch6）。

挂载：6.006 里 greedy 正确性一律靠交换论证（区间调度、Huffman 本身是最标准的例子）；这个"证明套路在算法里通用"的连接比"贪心不一定最优"这种口号有用。

坐标：§5.5（原书 p.100–104，PDF p.112–116），Algorithm 5.4；下界 $L\ge H$ 在 §5.3 用 Gibbs 不等式给（原书 p.97–98），$L<H+1$ 在 §5.4（原书 p.99）。

> <span style="color:#7f8c8d">Algorithm 5.4（算法 5.4）：Huffman coding algorithm</span>

1. 取 alphabet 中概率最小的两个符号。这两个符号将得到最长的 codeword，且这两个 codeword 长度相等，只在最后一位上不同。

2. 把这两个符号合并成一个符号，并重复。

由于每一步都使 alphabet 的大小减一，所以在 $|\mathcal{A}_X| - 1$ 步之后，这个算法就给所有符号指派好了串。

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 5.15（例 5.15）</span>

设 $\mathcal{A}_X = \{ a, b, c, d, e \}$，$P_X = \{ 0.25, 0.25, 0.2, 0.15, 0.15 \}$。

| $x$ | step 1 | step 2 | step 3 | step 4 |
|---|---|---|---|---|
| a | 0.25 | 0.25 | 0.25 | 0.55 $\to$ 1.0 |
| b | 0.25 | 0.25 | 0.45 | 0.45 |
| c | 0.2 | 0.2 | 0.3 | – |
| d | 0.15 | 0.3 | – | – |
| e | 0.15 | – | – | – |

codeword 则由把这些二进制数字倒序串接得到：$C = \{00, 10, 11, 010, 011\}$。Huffman 算法选出的 codelength（表 5.5 第 4 列）在某些情况下比理想 codelength（即 Shannon information content $\log_2 1/p_i$，第 3 列）更长，在另一些情况下更短。这个码的 expected length 是 $L = 2.30$ bit，而 entropy 是 $H = 2.2855$ bit。$\square$

| $a_i$ | $p_i$ | $h(p_i)$ | $l_i$ | $c(a_i)$ |
|---|---|---|---|---|
| a | 0.25 | 2.0 | 2 | 00 |
| b | 0.25 | 2.0 | 2 | 10 |
| c | 0.2 | 2.3 | 2 | 11 |
| d | 0.15 | 2.7 | 3 | 010 |
| e | 0.15 | 2.7 | 3 | 011 |

（上表为 Table 5.5：Huffman 算法产生的码。）

如果在某一步有不止一种方式选取概率最小的两个符号，那么可以任意选择——码的 expected length 不依赖于这个选择。

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 5.16 [3, p.105]</span>

Prove that there is no better symbol code for a source than the Huffman code.

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 5.17（例 5.17）</span>

我们可以对图 2.1 引入的 alphabet 上的 probability distribution 做一个 Huffman code。结果见图 5.6。这个码的 expected length 是 4.15 bit；该 ensemble 的 entropy 是 4.11 bit。注意所分配的 codelength 与理想 codelength $\log_2 1/p_i$ 之间的差异。

#### Constructing a binary tree top-down is suboptimal（自顶向下构造二叉树是次优的）

在前面几章我们研究过称重问题，其中我们构造 ternary 或 binary 树。我们注意到，balanced trees（平衡树）——在每一步、两个可能结果都尽可能接近 equiprobable 的树——似乎描述了最高效的实验。这为「entropy 是 information content 的度量」提供了直观动机。

<!-- ===== p111 ===== -->
<span style="color:#7f8c8d">书内 p099-p100 ｜ 5.5: Optimal source coding with symbol codes: Huffman coding</span>

[Figure 5.6：英语语言 ensemble（monogram statistics，单字母统计）的 Huffman code。表中列 $a_i$、$p_i$、$\log_2 1/p_i$、$l_i$、$c(a_i)$：

| $a_i$ | $p_i$ | $\log_2 1/p_i$ | $l_i$ | $c(a_i)$ |
|---|---|---|---|---|
| a | 0.0575 | 4.1 | 4 | 0000 |
| b | 0.0128 | 6.3 | 6 | 001000 |
| c | 0.0263 | 5.2 | 5 | 00101 |
| d | 0.0285 | 5.1 | 5 | 10000 |
| e | 0.0913 | 3.5 | 4 | 1100 |
| f | 0.0173 | 5.9 | 6 | 111000 |
| g | 0.0133 | 6.2 | 6 | 001001 |
| h | 0.0313 | 5.0 | 5 | 10001 |
| i | 0.0599 | 4.1 | 4 | 1001 |
| j | 0.0006 | 10.7 | 10 | 1101000000 |
| k | 0.0084 | 6.9 | 7 | 1010000 |
| l | 0.0335 | 4.9 | 5 | 11101 |
| m | 0.0235 | 5.4 | 6 | 110101 |
| n | 0.0596 | 4.1 | 4 | 0001 |
| o | 0.0689 | 3.9 | 4 | 1011 |
| p | 0.0192 | 5.7 | 6 | 111001 |
| q | 0.0008 | 10.3 | 9 | 110100001 |
| r | 0.0508 | 4.3 | 5 | 11011 |
| s | 0.0567 | 4.1 | 4 | 0011 |
| t | 0.0706 | 3.8 | 4 | 1111 |
| u | 0.0334 | 4.9 | 5 | 10101 |
| v | 0.0069 | 7.2 | 8 | 11010001 |
| w | 0.0119 | 6.4 | 7 | 1101001 |
| x | 0.0073 | 7.1 | 7 | 1010001 |
| y | 0.0164 | 5.9 | 6 | 101001 |
| z | 0.0007 | 10.4 | 10 | 1101000001 |
| 空格 | 0.1928 | 2.4 | 2 | 01 |]

然而，optimal code 并不总能通过贪心的自顶向下方法构造出来，即把 alphabet 接连划分成尽可能接近 equiprobable 的子集。

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 5.18（例 5.18）</span>

求下面这个 ensemble 的 optimal binary symbol code：

```math
\mathcal{A}_X = \{ a, b, c, d, e, f, g \}, \qquad (5.24)
```

以及 $P_X = \{ 0.01, 0.24, 0.05, 0.20, 0.47, 0.01, 0.02 \}$。

注意贪心自顶向下方法可以把集合分成两个概率都是 $1/2$ 的子集 $\{a, b, c, d\}$ 与 $\{e, f, g\}$，而 $\{a, b, c, d\}$ 又可以分成概率为 $1/4$ 的子集 $\{a, b\}$ 与 $\{c, d\}$；所以贪心自顶向下方法给出的码是表 5.7 第三列所示，其 expected length 为 2.53。Huffman coding algorithm 给出的是第四列所示的码，其 expected length 为 1.97。$\square$

| $a_i$ | $p_i$ | Greedy（贪心） | Huffman |
|---|---|---|---|
| a | .01 | 000 | 000000 |
| b | .24 | 001 | 01 |
| c | .05 | 010 | 0001 |
| d | .20 | 011 | 001 |
| e | .47 | 10 | 1 |
| f | .01 | 110 | 000001 |
| g | .02 | 111 | 00001 |

（上表为 Table 5.7：贪心构造的码与 Huffman 码的对比。）

### 5.6 Disadvantages of the Huffman code（Huffman code 的缺点）

Huffman 算法为一个 ensemble 产生 optimal symbol code，但故事并未到此结束。「ensemble」一词与「symbol code」一语都需要仔细留意。

#### Changing ensemble（变化的 ensemble）

如果我们希望传达来自某个不变 ensemble 的一串结果，那么 Huffman code 可能很方便。但合适

<!-- ===== p112 ===== -->
<span style="color:#7f8c8d">书内 p101 ｜ 5 -- Symbol Codes</span>

的 ensemble 会变化。例如，如果我们压缩文本，那么符号频率会随上下文变化：在英语里，字母 u 跟在 q 之后的概率远高于跟在 e 之后（图 2.3）。而且，随着我们学到文本 source 的统计性质，我们对这些依赖上下文的符号频率的知识也会变化。

Huffman code 不能优雅地处理变化的 ensemble 概率。一种蛮力做法是：每当符号上的概率发生变化，就重算 Huffman code。另一种态度是放弃自适应的选项，转而事先把整个文件跑一遍，算出一个好的概率分布，然后在整个传输过程中固定使用它。在这种方案下，码本身也必须被传送。这样的技术不仅笨重且受限，而且次优，因为指定码的初始消息与文档本身有部分 redundancy。因此这种技术浪费 bit。

#### The extra bit（多出的那一个 bit）

Huffman code 的一个同样严重的问题，是那个看起来无害的、相对于理想平均长度 $H(X)$ 的「extra bit」——如定理 5.1 所证，Huffman code 达到的长度满足 $H(X) \le L(C, X) < H(X) + 1$。因此 Huffman code 每个符号产生 0 到 1 bit 的开销。如果 $H(X)$ 很大，那么这点开销只是不重要的分数级增加。但对许多应用而言，entropy 可能低到每符号一个 bit，甚至更小，于是开销 $L(C, X) - H(X)$ 可能主导编码后的文件长度。以英语文本为例：在某些上下文中，长的字符串可能高度可预测。例如在上下文 `strings_of_ch` 中，人们可能以每个 0.99 的概率预测接下来的九个符号是 `aracters_`。传统 Huffman code 被迫为每个字符至少用一个 bit，于是总代价是九 bit，而实际传达的信息几乎为零（准确地说，总共 0.13 bit）。给定好的模型时，英语的 entropy 约为每字符一个 bit（Shannon, 1948），所以 Huffman code 很可能效率很低。

对 Huffman code 的传统补救办法是用它们压缩符号块，例如我们在第 4 章讨论过的「extended sources」$X^N$。每个块的开销至多 1 bit，所以每符号开销至多 $1/N$ bit。对足够大的块，extra bit 问题可以消除——但代价是：(a) 失去简单 Huffman coding 优雅的 instantaneous decodeability；(b) 必须计算所有相关串的概率并构造相应的 Huffman 树。人们最终会显式地计算数量巨大的串的概率与码，而其中大多数串根本不会出现。（见 exercise 5.29（p.103）。）

#### Beyond symbol codes（超越 symbol code）

于是，Huffman code 虽然被广泛吹捧为「optimal」，在实践中却有许多缺陷。它们是 optimal symbol code，但就实用目的而言，我们并不想要一个 symbol code。

Huffman code 的这些缺陷由 arithmetic coding（算术编码）弥补，后者摆脱了「每个符号必须译成整数个 bit」这一限制。Arithmetic coding 是下一章的主题。

<!-- ===== p113 ===== -->
<span style="color:#7f8c8d">书内 p102 ｜ 5.6: Disadvantages of the Huffman code</span>

### 5.7 Summary（小结）

#### <span style="color:#2471a3;">**[theorem]**</span> <span style="color:#c0392b">Kraft inequality（Kraft 不等式）</span>

如果一个码是 uniquely decodeable 的，那么它的长度必须满足

```math
\sum_i 2^{-l_i} \le 1. \qquad (5.25)
```

对任何满足 Kraft 不等式的长度，都存在具有这些长度的 prefix code。

#### <span style="color:#2471a3;">**[theorem]**</span> <span style="color:#c0392b">Optimal source codelengths（最优的 source codelength）</span>

一个 ensemble 的 optimal source codelength 等于其 Shannon information content，

```math
l_i = \log_2 \frac{1}{p_i}, \qquad (5.26)
```

反过来，任何一组 codelength 都定义 implicit probabilities

```math
q_i = \frac{2^{-l_i}}{z}. \qquad (5.27)
```

relative entropy $D_{KL}(p||q)$ 度量的是：当 ensemble 的真实概率分布是 $p$，而我们使用 implicit probabilities 为 $q$ 的码时，每符号浪费了多少 bit。

#### <span style="color:#2471a3;">**[theorem]**</span> <span style="color:#c0392b">Source coding theorem for symbol codes（symbol code 的信源编码定理）</span>

对 ensemble $X$，存在一个 prefix code，其 expected length 满足

```math
H(X) \le L(C, X) < H(X) + 1. \qquad (5.28)
```

Huffman coding algorithm 迭代地产生一个 optimal symbol code。在每一轮迭代中，把概率最小的两个符号合并。

### 5.8 Exercises（习题）

<!-- ===== p114 ===== -->
<span style="color:#7f8c8d">书内 p102 ｜ 5 -- Symbol Codes</span>

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 5.19 [2]</span>

Is the code {00, 11, 0101, 111, 1010, 100100, 0110} uniquely decodeable?

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 5.20 [2]</span>

Is the ternary code {00, 012, 0110, 0112, 100, 201, 212, 22} uniquely decodeable?

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 5.21 [3, p.106]</span>

Make Huffman codes for X^2, X^3 and X^4 where A_X = {0, 1} and P_X = {0.9, 0.1}. Compute their expected lengths and compare them with the entropies H(X^2), H(X^3) and H(X^4).

Repeat this exercise for X^2 and X^4 where P_X = {0.6, 0.4}.

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 5.22 [2, p.106]</span>

Find a probability distribution {p_1, p_2, p_3, p_4} such that there are two optimal codes that assign different lengths {l_i} to the four symbols.

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 5.23 [3]</span>

(Continuation of exercise 5.22.) Assume that the four probabilities {p_1, p_2, p_3, p_4} are ordered such that p_1 >= p_2 >= p_3 >= p_4 >= 0. Let Q be the set of all probability vectors p such that there are two optimal codes with different lengths. Give a complete description of Q. Find three probability vectors q^(1), q^(2), q^(3), which are the convex hull of Q, i.e., such that any p in Q can be written as

```math
p = \lambda_1 q^{(1)} + \lambda_2 q^{(2)} + \lambda_3 q^{(3)}, \qquad (5.29)
```

where {lambda_i} are positive.

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 5.24 [1]</span>

Write a short essay discussing how to play the game of twenty questions optimally. [In twenty questions, one player thinks of an object, and the other player has to guess the object using as few binary questions as possible, preferably fewer than twenty.]

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 5.25 [2]</span>

Show that, if each probability p_i is equal to an integer power of 2 then there exists a source code whose expected length equals the entropy.

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 5.26 [2, p.106]</span>

Make ensembles for which the difference between the entropy and the expected length of the Huffman code is as big as possible.

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 5.27 [2, p.106]</span>

A source X has an alphabet of eleven characters {a, b, c, d, e, f, g, h, i, j, k}, all of which have equal probability, 1/11.

Find an optimal uniquely decodeable symbol code for this source. How much greater is the expected length of this optimal code than the entropy of X?

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 5.28 [2]</span>

Consider the optimal symbol code for an ensemble X with alphabet size I from which all symbols have identical probability p = 1/I. I is not a power of 2.

Show that the fraction f^+ of the I symbols that are assigned codelengths equal to

```math
l^+ \equiv \lceil \log_2 I \rceil \qquad (5.30)
```

satisfies

```math
f^+ = 2 - \frac{2^{l^+}}{I} \qquad (5.31)
```

and that the expected length of the optimal symbol code is

```math
L = l^+ - 1 + f^+. \qquad (5.32)
```

By differentiating the excess length Delta L = L - H(X) with respect to I, show that the excess length is bounded by

```math
\Delta L \le \frac{1}{\ln 2} - \frac{\ln \ln 2}{\ln 2} - 1 = 0.086. \qquad (5.33)
```

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 5.29 [2]</span>

Consider a sparse binary source with P_X = {0.99, 0.01}. Discuss how Huffman codes could be used to compress this source efficiently. Estimate how many codewords your proposed solutions require.

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 5.30 [2]</span>

Scientific American carried the following puzzle in 1975.

The poisoned glass. `Mathematicians are curious birds', the police commissioner said to his wife. `You see, we had all those partly filled glasses lined up in rows on a table in the hotel kitchen. Only one contained poison, and we wanted to know which one before searching that glass for fingerprints. Our lab could test the liquid in each glass, but the tests take time and money, so we wanted to make as few of them as possible by simultaneously testing mixtures of small samples from groups of glasses. The university sent over a

<!-- ===== p115 ===== -->
<span style="color:#7f8c8d">书内 p103 ｜ 5.8: Exercises</span>

mathematics professor to help us. He counted the glasses, smiled and said:

` "Pick any glass you want, Commissioner. We'll test it first."
` "But won't that waste a test?" I asked.
` "No," he said, "it's part of the best procedure. We can test one glass first. It doesn't matter which one."
` "How many glasses were there to start with?" the commissioner's wife asked.
` "I don't remember. Somewhere between 100 and 200."

What was the exact number of glasses?

Solve this puzzle and then explain why the professor was in fact wrong and the commissioner was right. What is in fact the optimal procedure for identifying the one poisoned glass? What is the expected waste relative to this optimum if one followed the professor's strategy? Explain the relationship to symbol coding.

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 5.31 [2, p.106]</span>

Assume that a sequence of symbols from the ensemble X introduced at the beginning of this chapter is compressed using the code C3. Imagine picking one bit at random from the binary encoded sequence c = c(x_1)c(x_2)c(x_3).... What is the probability that this bit is a 1?

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 5.32 [2, p.107]</span>

How should the binary Huffman encoding scheme be modified to make optimal symbol codes in an encoding alphabet with q symbols? (Also known as `radix q'.)

#### Mixture codes（混合码）

一个诱人的想法是：由若干个给不同符号指派不同长度 codeword 的 symbol code 构造一个「metacode」，然后在这些码之间切换，选用那个给当前符号指派最短 codeword 的码。显然我们不能免费这样做。如果希望在两个码之间选择，那么必须把消息加长，以指明正在使用两个码中的哪一个。如果我们用一个前导 bit 来表明这个选择，就会发现所得码是次优的，因为它不完备（也就是说，它不满足 Kraft 等式）。

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 5.33 [3, p.108]</span>

Prove that this metacode is incomplete, and explain why this combined code is suboptimal.

### 5.9 Solutions（解答）

#### Solution to exercise 5.8（p.93）

是的，$C_2 = \{1, 101\}$ 是 uniquely decodeable 的，尽管它不是 prefix code，因为没有两个不同的串会映射到同一个串；只有 codeword $c(a_2) = 101$ 含有符号 0。

#### Solution to exercise 5.14（p.95）

我们想证明：对任何满足 Kraft 不等式的 codeword 长度集合 $\{l_i\}$，都存在具有这些长度的 prefix code。只需设想图 5.8 所示的那些 codeword 处在一个「codeword 超市」里（大小表示代价），证明就很容易得到。我们想象一次买一个 codeword，从最短的 codeword（即最大的那份采购）开始，使用图 5.8 右侧所示的预算。我们从 codeword 超市的一端（比如说顶部）出发，买下所需长度的第一个 codeword。我们在超市里向下前进 $2^{-l}$ 的距离，买下所需的下一个长度的 codeword，如此继续。由于 codeword 长度越来越长、相应区间越来越短，我们总能买到与最近一次采购相邻的 codeword，所以预算不会有浪费。于是到第 $I$ 个 codeword 时，我们已经沿超市向下前进了 $\sum_{i=1}^{I} 2^{-l_i}$ 的距离；如果 $\sum_i 2^{-l_i} \le 1$，我们就能买下全部 codeword 而不会耗尽预算。

[Figure 5.8：codeword 超市与 symbol coding budget。每个 codeword（长度为 $l$）的「代价」$2^{-l}$ 由它所处方框的大小表示。构造 uniquely decodeable 码时可用的总预算是 1。]

#### Solution to exercise 5.16（p.99）

Huffman coding 最优性的证明，取决于证明算法中的关键一步——把概率最小的两个符号赋予相等的码长——不会导致比任何其他码更长的 expected length。我们可以用反证法证明这一点。

假设概率最小的两个符号（记作 $a$ 与 $b$，Huffman 算法会给它们指派等长 codeword）在任何 optimal symbol code 中长度并不相等。那个 optimal symbol code 是某个别的竞争码，其中这两个 codeword 长度 $l_a$ 与 $l_b$ 不相等，且 $l_a < l_b$。不失一般性，我们可以假设这个别的码是 complete prefix code，因为 uniquely decodeable 码的任何一组 codelength 都可以由某个 prefix code 实现。

<!-- ===== p116 ===== -->
<span style="color:#7f8c8d">书内 p106 ｜ 5 -- Symbol Codes</span>

在这个竞争码中，必然存在另一个符号 $c$，其概率 $p_c$ 大于 $p_a$，且它在竞争码中的长度大于或等于 $l_b$；因为 $b$ 的 codeword 必然有一个长度相同或更大的相邻 codeword——complete prefix code 从不会有一个长度为最大值的孤立 codeword。

考虑交换 $a$ 与 $c$ 的 codeword（图 5.9），于是 $a$ 用原本属于 $c$ 的较长 codeword 编码，而比 $a$ 更可能的 $c$ 得到较短的 codeword。显然这减小了码的 expected length。expected length 的变化量是 $(p_a - p_c)(l_c - l_a)$。这样我们就与「竞争码是最优的」这一假设矛盾。因此，把相等的编码长度赋予概率最小的两个符号是合理的。

Huffman coding 产生 optimal symbol code。$\square$

[Figure 5.9：证明 Huffman coding 给出 optimal symbol code。假定那个被称为最优的竞争码给概率最小的两个符号 $a$ 与 $b$ 指派了不等长的 codeword。把竞争码中 $a$ 与 $c$ 的 codeword 互换（其中 $c$ 在竞争码中的长度与 $b$ 一样长），我们就能得到一个比竞争码更好的码。这说明竞争码并非最优。表中列出符号、概率、Huffman codeword、竞争码 codeword、修改后的竞争码 codeword。]

#### Solution to exercise 5.21（p.102）

当 $\mathcal{A}_X = \{0, 1\}$、$P_X = \{0.9, 0.1\}$ 时，$X^2$ 的一个 Huffman code 是 $\{00, 01, 10, 11\} \to \{1, 01, 000, 001\}$。这个码的 $L(C, X^2) = 1.29$，而 entropy $H(X^2)$ 是 0.938。

$X^3$ 的一个 Huffman code 是

```math
\{000, 100, 010, 001, 101, 011, 110, 111\} \to \{1, 011, 010, 001, 00000, 00001, 00010, 00011\}.
```

其 expected length 为 $L(C, X^3) = 1.598$，而 entropy $H(X^3)$ 是 1.4069。

$X^4$ 的一个 Huffman code 把十六个 source 串映射为下列 codelength：

```math
\{0000, 1000, 0100, 0010, 0001, 1100, 0110, 0011, 0101, 1010, 1001, 1110, 1101, 1011, 0111, 1111\} \to \{1, 3, 3, 3, 4, 6, 7, 7, 7, 7, 7, 9, 9, 9, 10, 10\}.
```

其 expected length 为 $L(C, X^4) = 1.9702$，而 entropy $H(X^4)$ 是 1.876。

当 $P_X = \{0.6, 0.4\}$ 时，$X^2$ 的 Huffman code 长度为 $\{2, 2, 2, 2\}$；expected length 是 2 bit，entropy 是 1.94 bit。$X^4$ 的一个 Huffman code 见表 5.10。expected length 是 3.92 bit，entropy 是 3.88 bit。

| $a_i$ | $p_i$ | $l_i$ | $c(a_i)$ |
|---|---|---|---|
| 0000 | 0.1296 | 3 | 000 |
| 0001 | 0.0864 | 4 | 0100 |
| 0010 | 0.0864 | 4 | 0110 |
| 0100 | 0.0864 | 4 | 0111 |
| 1000 | 0.0864 | 3 | 100 |
| 1100 | 0.0576 | 4 | 1010 |
| 1010 | 0.0576 | 4 | 1100 |
| 1001 | 0.0576 | 4 | 1101 |
| 0110 | 0.0576 | 4 | 1110 |
| 0101 | 0.0576 | 4 | 1111 |
| 0011 | 0.0576 | 4 | 0010 |
| 1110 | 0.0384 | 5 | 00110 |
| 1101 | 0.0384 | 5 | 01010 |
| 1011 | 0.0384 | 5 | 01011 |
| 0111 | 0.0384 | 4 | 1011 |
| 1111 | 0.0256 | 5 | 00111 |

（上表为 Table 5.10：$p_0 = 0.6$ 时 $X^4$ 的 Huffman code。第 3 列是所分配的 codelength，第 4 列是 codeword。某些概率相同的串，例如第四行与第五行，得到了不同的 codelength。）

#### Solution to exercise 5.22（p.102）

概率集合 $\{p_1, p_2, p_3, p_4\} = \{1/6, 1/6, 1/3, 1/3\}$ 引出两组不同的 optimal codelength，因为在 Huffman coding algorithm 的第二步，我们可以选择三种可能的配对中的任何一种。我们可以把它们放进定长码 $\{00, 01, 10, 11\}$，或者用码 $\{000, 001, 01, 1\}$。两个码的 expected length 都是 2。

另一个解是 $\{p_1, p_2, p_3, p_4\} = \{1/5, 1/5, 1/5, 2/5\}$。

第三个解是 $\{p_1, p_2, p_3, p_4\} = \{1/3, 1/3, 1/3, 0\}$。

#### Solution to exercise 5.26（p.103）

设 $p_{\max}$ 是 $p_1, p_2, \ldots, p_I$ 中最大的概率。expected length $L$ 与 entropy $H$ 之差不会大于 $\max(p_{\max}, 0.086)$（Gallager, 1978）。

要看这个奇怪的 0.086 是怎么来的，请参见 exercise 5.27–5.28。

#### Solution to exercise 5.27（p.103）

长度减 entropy $= 0.086$。

<!-- ===== p117 ===== -->
<span style="color:#7f8c8d">书内 p107 ｜ 5.9: Solutions</span>

#### Solution to exercise 5.31（p.104）

这个题有两种正确解法，以及一种流行的错误解法。我们先给出错误答案：

> [note] **Erroneous answer（错误答案）。** 「我们可以先以概率 $p_i$ 随机选一个 source symbol $x_i$，然后从 $c(x_i)$ 中随机取一个 bit 来随机选出一个 bit。若定义 $f_i$ 为 $c(x_i)$ 中取值为 1 的 bit 所占比例，则
>
> ```math
> P(\text{bit is 1}) = \sum_i p_i f_i \qquad (5.34)
> ```
>
> ```math
> = 1/2 \times 0 + 1/4 \times 1/2 + 1/8 \times 2/3 + 1/8 \times 1 = 1/3." \qquad (5.35)
> ```

这个答案是错的，因为它掉进了 bus-stop fallacy（公交站谬误），即 exercise 2.35（p.38）引入的那个谬误：如果公交随机到达，而我们对「从一辆车到下一辆车的平均时间」感兴趣，那么必须区分两种可能的平均值：(a) 从随机选中的一辆车到下一辆车的平均时间；(b) 从你刚错过的那辆车到下一辆车的平均公交间隔。第二种「平均」是第一种的两倍，因为在一个随机时刻等车，会使你的选择偏向那些跟在大间隔之后的车。你不太可能恰好赶上一辆在前一辆车之后 10 秒才到的车！同理，符号 $c$ 与 $d$ 被编码成比 $a$ 更长的二进制串，所以当我们从压缩串中随机取一个 bit 时，我们更可能落在属于 $c$ 或 $d$ 的 bit 上，而不是 (5.34) 式中期望给出的概率。所有概率都需要按 $l_i$ 放大再重新归一化。

> [note] **Correct answer in the same style（同样风格的正确答案）。** 每次编码符号 $x_i$ 时，都往二进制串里加入 $l_i$ 个 bit，其中 $f_i l_i$ 个是 1。每符号加入的 1 的期望个数是
>
> ```math
> \sum_i p_i f_i l_i, \qquad (5.36)
> ```
>
> 而每符号加入的 bit 总数期望是
>
> ```math
> \sum_i p_i l_i. \qquad (5.37)
> ```
>
> 所以传输串中 1 所占比例是
>
> ```math
> P(\text{bit is 1}) = \frac{\sum_i p_i f_i l_i}{\sum_i p_i l_i} \qquad (5.38)
> ```
>
> ```math
> = \frac{1/2 \times 0 + 1/4 \times 1 + 1/8 \times 2 + 1/8 \times 3}{7/4} = \frac{7/4}{7/4} = 1/2.
> ```

对一般的 symbol code 与一般的 ensemble，(5.38) 式这个期望就是正确答案。但在本例中，我们可以用一个更有力的论证。

> [note] **Information-theoretic answer（信息论答案）。** 编码串 $c$ 是最优压缩器的输出，这个压缩器把来自 $X$ 的样本压缩到期望长度为 $H(X)$ bit。我们不能指望把这数据再压缩下去。但如果概率 $P(\text{bit is 1})$ 不等于 1/2，那么就有可能把二进制串进一步压缩（比如用块压缩码）。因此 $P(\text{bit is 1})$ 必须等于 1/2；实际上，压缩流中任何 $l$ 个 bit 的序列取任何特定值的概率都必须是 $2^{-l}$。完美压缩器的输出永远是完美的随机 bit。

> [note] 换句话说，如果概率 $P(\text{bit is 1})$ 不等于 1/2，那么压缩串每 bit 的 information content 至多是 $H_2(P(1))$，它会小于 1；但这与「我们能从 $c$ 恢复原始数据」相矛盾，所以压缩串每 bit 的 information content 必须是 $H(X)/L(C, X) = 1$。

| $a_i$ | $c(a_i)$ | $p_i$ | $l_i$ |
|---|---|---|---|
| a | 0 | 1/2 | 1 |
| b | 10 | 1/4 | 2 |
| c | 110 | 1/8 | 3 |
| d | 111 | 1/8 | 3 |

（上表为码 $C_3$ 的 codeword 与 codelength。）

#### Solution to exercise 5.32（p.104）

编码 alphabet 有 $q$ 个符号时，通用的 Huffman coding algorithm 与二进制情形有一处不同。把 $q$ 个符号合并为 1 个符号，会使符号数减少 $q - 1$。所以如果一开始有 $A$ 个符号，那么只有当 $A \bmod (q-1) = 1$ 时，我们最终才会得到一棵完整的 $q$ 叉树。

<!-- ===== p118 ===== -->
<span style="color:#7f8c8d">书内 p108 ｜ 5 -- Symbol Codes</span>

否则我们知道，无论做出什么样的 prefix code，它必然是一棵不完备的树，缺失叶节点的个数（模 $q-1$）等于 $A \bmod (q-1) - 1$。例如，若为八个符号构造三叉树，那么树中不可避免地会缺一个叶节点。

optimal $q$ 叉码的做法是把这些多余的叶节点放在树的最长分支上。这可以通过往原始 source 符号集中加入适当数目的符号来实现，这些额外符号的概率全为零。于是叶节点总数就等于 $r(q-1) + 1$，其中 $r$ 为某整数。随后像二进制 Huffman coding algorithm 那样，反复取概率最小的 $q$ 个符号，用单个符号替换它们。

#### Solution to exercise 5.33（p.104）

我们想表明，贪心的 metacode（那个挑出最短编码的码）实际上是次优的，因为它违反 Kraft 不等式。

我们假设每个符号 $x$ 都得到每个候选码 $C_k$ 所指派的长度 $l_k(x)$。设有 $K$ 个备选码，并且我们可以用一个长度为 $\log K$ bit 的 header（头）来标明正在使用哪个码。那么 metacode 指派的长度 $l'(x)$ 由下式给出：

```math
l'(x) = \log_2 K + \min_k l_k(x). \qquad (5.39)
```

我们计算 Kraft 和：

```math
S = \sum_x 2^{-l'(x)} = \frac{1}{K} \sum_x 2^{-\min_k l_k(x)}. \qquad (5.40)
```

我们把集合 $\mathcal{A}_X$ 划分成互不重叠的子集 $\{A_k\}_{k=1}^{K}$，使得子集 $A_k$ 包含 metacode 通过码 $k$ 发送的所有符号 $x$。那么

```math
S = \frac{1}{K} \sum_k \sum_{x \in A_k} 2^{-l_k(x)}. \qquad (5.41)
```

现在，若某个子码 $k$ 满足 Kraft 等式

```math
\sum_{x \in \mathcal{A}_X} 2^{-l_k(x)} = 1, \qquad (5.42)
```

那么必然有

```math
\sum_{x \in A_k} 2^{-l_k(x)} \le 1,
```

等号只当所有符号 $x$ 都在 $A_k$ 里时才成立，而那将意味着我们只使用了 $K$ 个码中的一个。所以

```math
S \le \frac{1}{K} \sum_{k=1}^{K} 1 = 1, \qquad (5.43)
```

等号只当 (5.42) 式对所有码 $k$ 都取等号时才成立。但所有符号不可能同时属于所有互不重叠的子集 $\{A_k\}_{k=1}^{K}$，所以我们不可能让 (5.42) 式对所有 $k$ 都成立。因此 $S < 1$。

<!-- ===== p119 ===== -->
<span style="color:#7f8c8d">书内 p108（续）｜ 5.9: Solutions</span>

看清 mixture code 次优的另一种方式，是考察它所定义的那棵二叉树。考虑两个码的特殊情形。我们发出的第一个 bit 表明正在使用哪个码。现在，在一个 complete code 中，任何后续的二进制串都是合法的串。但一旦我们知道正在使用（比如说）码 A，我们就知道后面只能是一个 codeword，它对应某个在码 A 下比在码 B 下编码更短的符号 $x$。所以有些串是无效的延续，于是 mixture code 不完备，因而次优。

关于这个问题的进一步讨论以及它与 probabilistic modelling（概率建模）的关系，请阅读 28.3 节以及 Frey (1998) 中关于「bits back coding」的内容。

<!-- ===== p120 ===== -->
<span style="color:#7f8c8d">书内 p108 ｜ 5 -- Symbol Codes</span>

（书内 p108 是本章正文的收尾页，其内容——$q$ 叉 Huffman 的叶节点数 $r(q-1)+1$、exercise 5.33 的 Kraft 和计算、以及 mixture code 次优性的第二种（二叉树）论证与对 28.3 节 / Frey (1998) 的引用——已按其跨页顺序并入上面的 p118 与 p119 两块。此处只留页码锚点，不重复内容，以免注水。）

---

<span style="color:#7f8c8d">本文件覆盖 PDF p101-p120 = 书内 p089-p108。下一块 PDF（p121-140）自书内 p109 起，为第 6 章 Stream Codes（含 arithmetic coding）。</span>
