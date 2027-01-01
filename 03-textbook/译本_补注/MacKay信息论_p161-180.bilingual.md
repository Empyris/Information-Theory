# 第 9 章 Communication over a Noisy Channel（含噪信道上的通信）后半 · 双语对照

> 源书：David J.C. MacKay, *Information Theory, Inference, and Learning Algorithms* (CUP 2003, Version 7.2)
> 本块 PDF p161-p180 = 书内 **p149-p168**（§9.5 Information conveyed by a channel → §10.5 The non-achievable region）
>
> **页码映射**：PDF p161 ↔ 书内 p149；p162 ↔ p150；p163 ↔ p151；p164 ↔ p152；p165 ↔ p153；p166 ↔ p154；p167 ↔ p155；p168 ↔ p156；p169 ↔ p157；p170 ↔ p158；p171 ↔ p159；p172 ↔ p160；p173 ↔ p161（第 10 章导读页）；p174 ↔ p162（第 10 章章首页）；p175 ↔ p163；p176 ↔ p164；p177 ↔ p165；p178 ↔ p166；p179 ↔ p167；p180 ↔ p168。即**书页 = PDF 页码 − 12**。
>
> <span style="color:#7f8c8d">术语约定：核心信息论术语首现给 `English（中文）`，之后一律使用 English 原词（channel / capacity / ensemble / mutual information / typical / codeword / block code 保留英文）。公式行内 `$...$`，块级三反引号 math 围栏；图以 `[Figure N：描述]` 保留。习题题干保留英文原文并标 `[exercise]`，例题必译。</span>

<!-- ===== p161 ===== -->
<span style="color:#7f8c8d">书内 p149 ｜ 9.5: Information conveyed by a channel</span>

因此 `x = 1` 仍然比 `x = 0` 更不可能，尽管它已经不像原先那么不可能了。

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 9.2 [1, p.157]</span>

Now assume we observe $y = 0$. Compute the probability of $x = 1$ given $y = 0$.

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 9.3（例 9.3）</span>

考虑一个 error probability（错误概率）$f = 0.15$ 的 Z channel（Z 信道）。设 input ensemble（输入 ensemble）为 $P_X : \{p_0 = 0.9,\ p_1 = 0.1\}$。假设我们观测到 $y = 1$。

```math
P(x = 1 \mid y = 1) = \frac{0.85 \times 0.1}{0.85 \times 0.1 + 0 \times 0.9} = \frac{0.085}{0.085} = 1.0. \qquad (9.6)
```

于是，给定输出 $y = 1$，我们对输入就变得完全确定。

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 9.4 [1, p.157]</span>

Alternatively, assume we observe $y = 0$. Compute $P(x = 1 \mid y = 0)$.

### 9.5 Information conveyed by a channel（一个信道传递了多少信息）

现在我们来考虑：有多少信息能够通过一个 channel 被传递出去。用 operational（操作式）的说法，我们感兴趣的是找出使用该 channel 的方式，使得所有被传递的 bit 都能以可忽略的 error probability 被恢复出来。用数学的说法，在给定某个 input ensemble $X$ 之后，我们可以用 mutual information（互信息）来度量输出关于输入传递了多少信息：

```math
I(X; Y) \equiv H(X) - H(X \mid Y) = H(Y) - H(Y \mid X). \qquad (9.7)
```

我们的目标是把这两种想法联系起来。让我们对上面几个 channel 计算 $I(X; Y)$。

#### 计算 mutual information 的提示

我们往往会以 $I(X; Y) = H(X) - H(X \mid Y)$ 的形式来思考 $I(X; Y)$，即：当我们观察输出 $Y$ 时，输入 $X$ 的不确定性被减少了多少。但就实际计算而言，改去计算 $H(Y) - H(Y \mid X)$ 通常更方便。

[Figure 9.1：joint information、marginal entropy、conditional entropy 与 mutual entropy 之间的关系图。$H(X)$ 与 $H(Y)$ 两个圆相交，交集为 $I(X; Y)$，各自挖掉交集剩下的部分为 $H(X \mid Y)$ 与 $H(Y \mid X)$，两圆并集为 $H(X, Y)$。原书页边注：「这张图很重要，所以我把它展示两次。」]

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 9.5（例 9.5）</span>

再次考虑 binary symmetric channel（二进制对称信道），取 $f = 0.15$、$P_X : \{p_0 = 0.9,\ p_1 = 0.1\}$。上面我们已经隐含算出了 marginal probabilities（边缘概率）$P(y)$：$P(y = 0) = 0.78$；$P(y = 1) = 0.22$。mutual information 是：

```math
I(X; Y) = H(Y) - H(Y \mid X).
```

<!-- ===== p162 ===== -->
<span style="color:#7f8c8d">书内 p150 ｜ 9 -- Communication over a Noisy Channel</span>

那 $H(Y \mid X)$ 是什么？它按定义是对 $x$ 加权求和 $\sum_x P(x) H(Y \mid x)$；但对每个 $x$ 取值，$H(Y \mid x)$ 都相同：$H(Y \mid x = 0)$ 是 $H_2(0.15)$，$H(Y \mid x = 1)$ 也是 $H_2(0.15)$。所以

```math
I(X; Y) = H(Y) - H(Y \mid X) = H_2(0.22) - H_2(0.15) = 0.76 - 0.61 = 0.15\ \text{bits}. \qquad (9.8)
```

这可以与 source（信源）的 entropy $H(X) = H_2(0.1) = 0.47$ bits 相对照。

注意：这里我们用到了 binary entropy function（二元熵函数）$H_2(p) \equiv H(p, 1-p) = p \log \frac{1}{p} + (1-p)\log \frac{1}{(1-p)}$。在整本书中，$\log$ 一律指 $\log_2$。

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 9.6（例 9.6）</span>

现在换到 Z channel，$P_X$ 同上。$P(y = 1) = 0.085$。

```math
I(X; Y) = H(Y) - H(Y \mid X) = H_2(0.085) - \left[ 0.9\,H_2(0) + 0.1\,H_2(0.15) \right] = 0.42 - (0.1 \times 0.61) = 0.36\ \text{bits}. \qquad (9.9)
```

source 的 entropy 同上，是 $H(X) = 0.47$ bits。请注意：Z channel 的 mutual information $I(X; Y)$ 比同样 $f$ 的 binary symmetric channel 的 mutual information 更大。Z channel 是一个更可靠的 channel。

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 9.7 [1, p.157]</span>

Compute the mutual information between $X$ and $Y$ for the binary symmetric channel with $f = 0.15$ when the input distribution is $P_X = \{p_0 = 0.5,\ p_1 = 0.5\}$.

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 9.8 [2, p.157]</span>

Compute the mutual information between $X$ and $Y$ for the Z channel with $f = 0.15$ when the input distribution is $P_X : \{p_0 = 0.5,\ p_1 = 0.5\}$.

#### 最大化 mutual information

在上面的例子里我们观察到：输入与输出之间的 mutual information 依赖于所选的 input ensemble。

让我们假定我们希望通过对 input ensemble 作最优选择，使 channel 所传递的 mutual information 达到最大。我们把 channel 的 capacity（容量）定义为它的最大 mutual information。

channel $Q$ 的 capacity 是：

```math
C(Q) = \max_{P_X} I(X; Y). \qquad (9.10)
```

达到该最大值的分布 $P_X$ 称为 optimal input distribution（最优输入分布），记作 $P_X^*$。[可能存在多个 optimal input distribution 取得相同的 $I(X; Y)$ 值。]

在第 10 章我们将证明：capacity 确实度量了每单位时间能够在该 channel 上无错传输的最大信息量。

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 9.9（例 9.9）</span>

考虑 $f = 0.15$ 的 binary symmetric channel。上面我们取 $P_X = \{p_0 = 0.9,\ p_1 = 0.1\}$，得到 $I(X; Y) = 0.15$ bits。

<!-- ===== p163 ===== -->
<span style="color:#7f8c8d">书内 p151 ｜ 9.6: The noisy-channel coding theorem</span>

我们还能做到多好？由对称性，optimal input distribution 是 $\{0.5, 0.5\}$，capacity 是

```math
C(Q_{\text{BSC}}) = H_2(0.5) - H_2(0.15) = 1.0 - 0.61 = 0.39\ \text{bits}. \qquad (9.11)
```

我们稍后会为这个对称性论证给出理由。如果对对称性论证有任何怀疑，我们总可以退回对 mutual information $I(X; Y)$ 作显式最大化，

```math
I(X; Y) = H_2\big((1-f)p_1 + (1-p_1)f\big) - H_2(f) \qquad (\text{figure } 9.2). \qquad (9.12)
```

[Figure 9.2：binary symmetric channel 在 $f = 0.15$ 时的 mutual information $I(X; Y)$ 随 input distribution（横轴 $p_1$ 从 0 到 1）变化的曲线。纵轴 0 到 0.4，曲线在 $p_1 = 0.5$ 处取峰值约 0.39。]

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 9.10（例 9.10）</span>

noisy typewriter（含噪打字机）。optimal input distribution 是 $x$ 上的均匀分布，给出 $C = \log_2 9$ bits。

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 9.11（例 9.11）</span>

考虑 $f = 0.15$ 的 Z channel。要确定 optimal input distribution 就没那么直接了。我们对 $P_X = \{p_0, p_1\}$ 显式地算出 $I(X; Y)$。首先需要算出 $P(y)$。其中 $y = 1$ 的概率最容易写下来：

```math
P(y = 1) = p_1 (1 - f). \qquad (9.13)
```

于是 mutual information 是：

```math
I(X; Y) = H(Y) - H(Y \mid X) = H_2\big(p_1(1-f)\big) - \big(p_0 H_2(0) + p_1 H_2(f)\big) = H_2\big(p_1(1-f)\big) - p_1 H_2(f). \qquad (9.14)
```

[Figure 9.3：Z channel 在 $f = 0.15$ 时的 mutual information $I(X; Y)$ 随 input distribution（横轴 $p_1$）变化的曲线。纵轴 0 到 0.7，曲线在 $p_1 \approx 0.445$ 处取峰值约 0.685，明显偏离 $p_1 = 0.5$。]

这是 $p_1$ 的一个非平凡函数，见图 9.3。对 $f = 0.15$，它在 $p_1^* = 0.445$ 处取最大。我们算得 $C(Q_Z) = 0.685$。注意 optimal input distribution 并不是 $\{0.5, 0.5\}$。通过比使用输入符号 1 更频繁地使用输入符号 0，我们可以多传递一点信息。

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 9.12 [1, p.158]</span>

What is the capacity of the binary symmetric channel for general $f$?

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 9.13 [2, p.158]</span>

Show that the capacity of the binary erasure channel with $f = 0.15$ is $C_{\text{BEC}} = 0.85$. What is its capacity for general $f$? Comment.

### 9.6 The noisy-channel coding theorem（含噪信道编码定理）

我们定义的这个「capacity」看上去有可能是对 channel 所传递信息量的一种度量；但尚不明显的是——而这正是我们将在下一章证明的东西——capacity 是否真的度量了数据 block 能够在那个 channel 上以任意小 error probability 传输的速率。

我们作如下定义。

channel $Q$ 上的一个 $(N, K)$ block code（分组码）是一列 $S = 2^K$ 个 codeword（码字）

```math
\{ x(1), x(2), \ldots, x(2^K) \}, \qquad x^{(s)} \in \mathcal{A}_X^N,
```

每个 codeword 长度都是 $N$。用这个码，我们可以把一个 signal $s \in \{1, 2, 3, \ldots, 2^K\}$ 编码为 $x^{(s)}$。[codeword 的个数 $S$ 是整数，但通过选定一个 codeword 所指定的 bit 数 $K \equiv \log_2 S$ 不一定是整数。]

<!-- ===== p164 ===== -->
<span style="color:#7f8c8d">书内 p152 ｜ 9 -- Communication over a Noisy Channel</span>

码的 rate（码率）是 $R = K/N$ bits per channel use（每次使用信道所传的 bit 数）。[我们对任何 channel 都采用这个 rate 定义，不只是输入为二进制的 channel；但请注意，有时学界习惯把输入符号数为 $q$ 的 channel 上码的 rate 定义为 $K/(N \log q)$。]

$(N, K)$ block code 的 decoder（解码器）是从长度为 $N$ 的 channel 输出串集合 $\mathcal{A}_Y^N$ 到 codeword 标号 $\hat{s} \in \{0, 1, 2, \ldots, 2^K\}$ 的一个 mapping（映射）。多出来的符号 $\hat{s} = 0$ 可以用来表示「失败」。

给定 channel、给定被编码 signal 上的概率分布 $P(s_{\text{in}})$，一个码连同 decoder 的 probability of block error（块错误概率）是：

```math
p_B = \sum_{s_{\text{in}}} P(s_{\text{in}}) \, P(s_{\text{out}} \ne s_{\text{in}} \mid s_{\text{in}}). \qquad (9.15)
```

maximal probability of block error（最大块错误概率）是

```math
p_{BM} = \max_{s_{\text{in}}} P(s_{\text{out}} \ne s_{\text{in}} \mid s_{\text{in}}). \qquad (9.16)
```

channel code 的 optimal decoder 是使 probability of block error 最小的那个。它把一个输出 $y$ 解码为使 posterior probability（后验概率）$P(s \mid y)$ 最大的输入 $s$。

```math
P(s \mid y) = \frac{P(y \mid s) P(s)}{\sum_{s'} P(y \mid s') P(s')} \qquad (9.17)
```

```math
\hat{s}_{\text{optimal}} = \arg\max P(s \mid y). \qquad (9.18)
```

通常假定 $s$ 上取均匀先验分布，此时 optimal decoder 同时也是 maximum likelihood decoder（最大似然解码器），即把输出 $y$ 映射到使 likelihood（似然）$P(y \mid s)$ 最大的输入 $s$ 的那个 decoder。

bit error 的概率 $p_b$ 是这样定义的：设 codeword 编号 $s$ 用一个长 $K$ bit 的二进制向量 $\mathbf{s}$ 表示；$p_b$ 就是 $s_{\text{out}}$ 的某一位不等于 $s_{\text{in}}$ 对应位的平均概率（对全部 $K$ 个 bit 取平均）。

#### <span style="color:#c0392b">Shannon's noisy-channel coding theorem (part one)（Shannon 含噪信道编码定理·第一部分）</span>

对每一个 discrete memoryless channel（离散无记忆信道），都联系着一个非负数 $C$（称为 channel capacity），它具有如下性质：对任意 $\epsilon > 0$ 与任意 $R < C$，当 $N$ 足够大时，存在一个长度为 $N$、rate $\ge R$ 的 block code 以及一个 decoding algorithm，使得 maximal probability of block error $< \epsilon$。

[Figure 9.4：$R$–$p_{BM}$ 平面上被 Shannon 含噪信道编码定理第一部分所断言为 achievable（可达）的那块区域：$R < C$ 且 $p_{BM}$ 任意的部分。]

#### 对 noisy typewriter channel 验证该定理

在 noisy typewriter 的情形下，我们可以很容易地验证该定理，因为我们可以用一个长度为 $N = 1$ 的 block code 造出完全无错的通信方案：我们只用字母 B、E、H、……、Z，也就是每隔两个字母取一个（每三个字母取一个）。这些字母构成输入 alphabet 的一个 non-confusable subset（不可混淆子集，见图 9.5）。任何输出都能被唯一解码。这个 non-confusable subset 中的输入个数是 9，因此该系统的无错信息率是 $\log_2 9$ bits，它等于我们在例 9.10（p.151）中算出的 capacity $C$。

<!-- ===== p165 ===== -->
<span style="color:#7f8c8d">书内 p153 ｜ 9.7: Intuitive preview of proof</span>

[Figure 9.5：noisy typewriter 的 non-confusable 输入子集。26 个字母加连字符排成一圈，每个输入映射到它自身与左右邻居（各概率 1/3）。取 B、E、H、…、Z 这一组（共 9 个）后，任意输出只可能来自其中一个输入，因此可唯一解码。]

[Figure 9.6：由 transition probability（转移概率）为 0.15 的 binary symmetric channel 导出的 extended channels（扩展信道），分别取 $N = 1$、$N = 2$、$N = 4$。$N = 1$ 是两点互连；$N = 2$ 是 4×4 的方格；$N = 4$ 是 16×16 的方格，交叉线越靠中心越粗（概率越大）。]

这如何翻译成定理的各个说法？下表给出解释。

| 定理的说法 | 它如何适用于 noisy typewriter |
|---|---|
| 对每一个 discrete memoryless channel，都联系着一个非负数 $C$。 | capacity $C$ 是 $\log_2 9$。 |
| 对任意 $\epsilon > 0$ 与 $R < C$，当 $N$ 足够大时， | 不管 $\epsilon$ 与 $R$ 是什么，我们都把 blocklength（块长）$N$ 取为 1。 |
| 存在一个长度为 $N$、rate $\ge R$ 的 block code | 该 block code 是 $\{B, E, \ldots, Z\}$。$K$ 的值由 $2^K = 9$ 给出，故 $K = \log_2 9$，于是这个码的 rate 是 $\log_2 9$，大于所要求的 $R$ 值。 |
| 以及一个 decoding algorithm， | decoding algorithm 把收到的字母映射到码中最近的字母； |
| 使得 maximal probability of block error $< \epsilon$。 | maximal probability of block error 为零，从而小于给定的 $\epsilon$。 |

### 9.7 Intuitive preview of proof（证明的直觉预览）

#### Extended channels（扩展信道）

为了对任意给定的 channel 证明该定理，我们考虑相应于 channel 被使用 $N$ 次的 extended channel。extended channel 有 $|\mathcal{A}_X|^N$ 个可能的输入 $x$ 与 $|\mathcal{A}_Y|^N$ 个可能的输出。由 binary symmetric channel 与由 Z channel 得到的 extended channels 分别画在图 9.6 与图 9.7 中，取 $N = 2$ 与 $N = 4$。

<!-- ===== p166 ===== -->
<span style="color:#7f8c8d">书内 p154 ｜ 9 -- Communication over a Noisy Channel</span>

[Figure 9.7：由 transition probability 为 0.15 的 Z channel 导出的 extended channels（$N = 1, 2, 4$）。每一列对应一个输入，每一行是一个不同的输出。因为 Z channel 把输入 0 无错传出、把输入 1 以概率 0.15 翻成 0，所以每个输入列的分布是「一个大概率格 + 若干小概率格」的稀疏图案，随 $N$ 增大而更稀疏。]

[Figure 9.8：(a) 相应于 typical inputs（典型输入）$x$ 的一些 typical outputs（典型输出）落在 $\mathcal{A}_Y^N$ 中的位置：每个 typical 输入 $x$ 对应一个圆，圆内是该输入下典型的 $y$ 集合。(b) 从 (a) 中挑出互不重叠的那些 typical 集合——这就是 non-confusable 的子集。此图可与图 9.5 中 noisy typewriter 的解对照。]

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 9.14 [2, p.159]</span>

Find the transition probability matrices $Q$ for the extended channel, with $N = 2$, derived from the binary erasure channel having erasure probability 0.15. By selecting two columns of this transition probability matrix, we can define a rate-1/2 code for this channel with blocklength $N = 2$. What is the best choice of two columns? What is the decoding algorithm?

为了证明 noisy-channel coding theorem，我们要利用大的 blocklength $N$。直觉的想法是：当 $N$ 很大时，extended channel 看上去很像 noisy typewriter。任何特定的输入 $x$ 都很可能产生落在输出 alphabet 的一个小子空间——即给定该输入时的 typical output set（典型输出集）——里的输出。于是我们就能找到一个 non-confusable 的输入子集，它们产生的输出序列基本上互不相交。对给定的 $N$，让我们考虑一种产生这种 non-confusable 输入子集的办法，并数一数它含有多少个互不相同的输入。

想象我们从 ensemble $X^N$ 中抽取输入序列 $x$ 交给 extended channel，这里 $X$ 是输入 alphabet 上任意的 ensemble。回想第 4 章的 source coding theorem，并考虑 probable output sequences（可能出现的输出序列）$y$ 的个数。typical 输出序列 $y$ 的总数是 $2^{N H(Y)}$，它们的概率都差不多。而对任何特定的 typical 输入序列 $x$，大约有 $2^{N H(Y \mid X)}$ 个可能出现的序列。这些 $\mathcal{A}_Y^N$ 的子集在图 9.8a 中用圆圈表示。

现在我们想象把自己限制到 typical 输入 $x$ 的一个子集上，使得相应的 typical output 集合互不重叠，如图 9.8b 所示。于是我们可以通过用 typical $y$ 集合的大小 $2^{N H(Y)}$ 去除以每个 typical-$y$-集合的大小 $2^{N H(Y \mid X)}$，来给出 non-confusable 输入个数的上界。若这些输入是从 typical 输入集合 $x \sim X^N$ 中挑出来的，则 non-confusable 输入的个数 $\le 2^{N H(Y) - N H(Y \mid X)} = 2^{N I(X; Y)}$。

<!-- ===== p167 ===== -->
<span style="color:#7f8c8d">书内 p155 ｜ 9.8: Further exercises</span>

如果 $X$ 取为使 $I(X; Y)$ 最大化的那个 ensemble，这个界的最大值就达到，此时 non-confusable 输入的个数 $\le 2^{NC}$。于是渐近地，每一轮至多能传 $C$ bits、而不能更多，并且 error probability 可以忽略。$\square$

这一番勾勒并没有严格证明可靠通信真的可能——那是我们下一章的任务。

### 9.8 Further exercises（进一步习题）

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 9.15 [3, p.159]</span>

Refer back to the computation of the capacity of the Z channel with $f = 0.15$.

(a) Why is $p_1^*$ less than 0.5? One could argue that it is good to favour the 0 input, since it is transmitted without error – and also argue that it is good to favour the 1 input, since it often gives rise to the highly prized 1 output, which allows certain identification of the input! Try to make a convincing argument.

(b) In the case of general $f$, show that the optimal input distribution is

```math
p_1^* = \frac{1/(1-f)}{1 + 2^{\left(H_2(f)/(1-f)\right)}}. \qquad (9.19)
```

(c) What happens to $p_1^*$ if the noise level $f$ is very close to 1?

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 9.16 [2, p.159]</span>

Sketch graphs of the capacity of the Z channel, the binary symmetric channel and the binary erasure channel as a function of $f$.

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 9.17 [2]（▷ 标记：书中提示此题为「带陷阱」的题）</span>

What is the capacity of the five-input, ten-output channel whose transition probability matrix is

```math
Q = \begin{pmatrix} 0.25 & 0 & 0 & 0 & 0.25 & 0.25 & 0 & 0 & 0 & 0.25 \\ 0.25 & 0.25 & 0 & 0 & 0 & 0.25 & 0.25 & 0 & 0 & 0 \\ 0 & 0.25 & 0.25 & 0 & 0 & 0 & 0.25 & 0.25 & 0 & 0 \\ 0 & 0 & 0.25 & 0.25 & 0 & 0 & 0 & 0.25 & 0.25 & 0 \\ 0 & 0 & 0 & 0.25 & 0.25 & 0 & 0 & 0 & 0.25 & 0.25 \end{pmatrix} \qquad (9.20)
```

（原书此矩阵在图旁另配了一条曲线图：横轴为 $x \in \{0,1,2,3,4\}$，纵轴为输出标号 $0,\ldots,9$，五条曲线各自覆盖四个相邻输出。）

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 9.18 [2, p.159]</span>

Consider a Gaussian channel with binary input $x \in \{-1, +1\}$ and real output alphabet $\mathcal{A}_Y$, with transition probability density

```math
Q(y \mid x, \alpha, \sigma) = \frac{1}{\sqrt{2\pi\sigma^2}} e^{-\frac{(y - x\alpha)^2}{2\sigma^2}}, \qquad (9.21)
```

where $\alpha$ is the signal amplitude.

(a) Compute the posterior probability of $x$ given $y$, assuming that the two inputs are equiprobable. Put your answer in the form

```math
P(x = 1 \mid y, \alpha, \sigma) = \frac{1}{1 + e^{-a(y)}}. \qquad (9.22)
```

<!-- ===== p168 ===== -->
<span style="color:#7f8c8d">书内 p156 ｜ 9 -- Communication over a Noisy Channel</span>

Sketch the value of $P(x = 1 \mid y, \alpha, \sigma)$ as a function of $y$.

(b) Assume that a single bit is to be transmitted. What is the optimal decoder, and what is its probability of error? Express your answer in terms of the signal-to-noise ratio（信噪比）$\alpha^2/\sigma^2$ and the error function（误差函数，即 Gaussian distribution 的累积分布函数）,

```math
\Phi(z) \equiv \int_{-\infty}^{z} \frac{1}{\sqrt{2\pi}} e^{-\frac{z'^2}{2}} \, dz'. \qquad (9.23)
```

[注意：这里 $\Phi(z)$ 这个 error function 的定义可能与别人的定义不一致。]

#### Pattern recognition as a noisy channel（把模式识别看成一个含噪信道）

我们可以把许多 pattern recognition（模式识别）问题用通信 channel 的语言来思考。考虑识别手写数字（比如信封上的邮政编码）的情形。写数字的人想从集合 $\mathcal{A}_X = \{0, 1, 2, 3, \ldots, 9\}$ 中传递一条 message；这个被选中的 message 就是 channel 的输入。从 channel 出来的东西是纸上的一幅墨迹图案。如果把墨迹图案用 256 个二值 pixel 表示，那么 channel $Q$ 的输出就是一个随机变量 $y \in \mathcal{A}_Y = \{0, 1\}^{256}$。这个 alphabet 中一个元素的样子见页边插图。

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 9.19 [2]</span>

Estimate how many patterns in $\mathcal{A}_Y$ are recognizable as the character '2'. [The aim of this problem is to try to demonstrate the existence of as many patterns as possible that are recognizable as 2s.]

[Figure 9.9：更多「2」的写法。页边一列手写数字 2 的变体样本，笔迹差异极大，用来提示同一个语义类别下图案的空间有多么庞大。]

讨论人们可以怎样为 channel $P(y \mid x = 2)$ 建模。估计概率分布 $P(y \mid x = 2)$ 的 entropy。

做 pattern recognition 的一种策略是：对输入的每个取值 $x = \{0, 1, 2, 3, \ldots, 9\}$ 各建一个 $P(y \mid x)$ 模型，然后用 Bayes' theorem（贝叶斯定理）由 $y$ 反推 $x$。

```math
P(x \mid y) = \frac{P(y \mid x) P(x)}{\sum_{x'} P(y \mid x') P(x')}. \qquad (9.24)
```

这种策略称为 full probabilistic modelling（完全概率建模）或 generative modelling（生成式建模）。当今的语音识别系统本质上就是这么工作的。除了 channel model $P(y \mid x)$ 之外，还要用一个先验概率分布 $P(x)$；在字符识别与语音识别两种情形下，这个先验都是一个 language model（语言模型），它规定在给定上下文、以及该语言已知的文法与统计规律下，下一个字符/词的概率。

#### Random coding（随机编码）

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 9.20 [2, p.160]</span>

Given twenty-four people in a room, what is the probability that there are at least two people present who have the same birthday (i.e., day and month of birth)? What is the expected number of pairs of people with the same birthday? Which of these two questions is easiest to solve? Which answer gives most insight? You may find it helpful to solve these problems and those that follow using notation such as $A$ = number of days in year = 365 and $S$ = number of people = 24.

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 9.21 [2]（▷ 标记）</span>

The birthday problem may be related to a coding scheme. Assume we wish to convey a message to an outsider identifying one of the twenty-four people. We could simply communicate a number $s$ from $\mathcal{A}_S = \{1, 2, \ldots, 24\}$, having agreed a mapping of people onto numbers; alternatively, we could convey a number from $\mathcal{A}_X = \{1, 2, \ldots, 365\}$, identifying the day of the year that is the selected person's birthday (with apologies to leapyearians). [The receiver is assumed to know all the people's birthdays.] What, roughly, is the probability of error of this communication scheme, assuming it is used for a single transmission? What is the capacity of the communication channel, and what is the rate of communication attempted by this scheme?

<!-- ===== p169 ===== -->
<span style="color:#7f8c8d">书内 p157 ｜ 9.9: Solutions</span>

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 9.22 [2]（▷ 标记）</span>

Now imagine that there are $K$ rooms in a building, each containing $q$ people. (You might think of $K = 2$ and $q = 24$ as an example.) The aim is to communicate a selection of one person from each room by transmitting an ordered list of $K$ days (from $\mathcal{A}_X$). Compare the probability of error of the following two schemes.

(a) As before, where each room transmits the birthday of the selected person.

(b) To each $K$-tuple of people, one drawn from each room, an ordered $K$-tuple of randomly selected days from $\mathcal{A}_X$ is assigned (this $K$-tuple has nothing to do with their birthdays). This enormous list of $S = q^K$ strings is known to the receiver. When the building has selected a particular person from each room, the ordered string of days corresponding to that $K$-tuple of people is transmitted.

What is the probability of error when $q = 364$ and $K = 1$? What is the probability of error when $q = 364$ and $K$ is large, e.g. $K = 6000$?

### 9.9 Solutions（习题解答）

#### Solution to exercise 9.2（p.149）

若假定我们观测到 $y = 0$，

```math
P(x = 1 \mid y = 0) = \frac{P(y = 0 \mid x = 1) P(x = 1)}{\sum_{x'} P(y \mid x') P(x')} \qquad (9.25)
```

```math
= \frac{0.15 \times 0.1}{0.15 \times 0.1 + 0.85 \times 0.9} \qquad (9.26)
```

```math
= \frac{0.015}{0.78} = 0.019. \qquad (9.27)
```

#### Solution to exercise 9.4（p.149）

若我们观测到 $y = 0$，

```math
P(x = 1 \mid y = 0) = \frac{0.15 \times 0.1}{0.15 \times 0.1 + 1.0 \times 0.9} \qquad (9.28)
```

```math
= \frac{0.015}{0.915} = 0.016. \qquad (9.29)
```

#### Solution to exercise 9.7（p.150）

$y = 1$ 的概率是 0.5，所以 mutual information 是：

```math
I(X; Y) = H(Y) - H(Y \mid X) \qquad (9.30)
```

```math
= H_2(0.5) - H_2(0.15) \qquad (9.31)
```

```math
= 1 - 0.61 = 0.39\ \text{bits}. \qquad (9.32)
```

#### Solution to exercise 9.8（p.150）

我们再次用 $I(X; Y) = H(Y) - H(Y \mid X)$ 计算 mutual information。$y = 0$ 的概率是 0.575，而

<!-- ===== p170 ===== -->
<span style="color:#7f8c8d">书内 p158 ｜ 9 -- Communication over a Noisy Channel</span>

$H(Y \mid X) = \sum_x P(x) H(Y \mid x) = P(x = 1) H(Y \mid x = 1) + P(x = 0) H(Y \mid x = 0)$，于是 mutual information 是：

```math
I(X; Y) = H(Y) - H(Y \mid X) \qquad (9.33)
```

```math
= H_2(0.575) - \left[ 0.5 \times H_2(0.15) + 0.5 \times 0 \right] \qquad (9.34)
```

```math
= 0.98 - 0.30 = 0.679\ \text{bits}. \qquad (9.35)
```

#### Solution to exercise 9.12（p.151）

由对称性，optimal input distribution 是 $\{0.5, 0.5\}$。于是 capacity 是

```math
C = I(X; Y) = H(Y) - H(Y \mid X) \qquad (9.36)
```

```math
= H_2(0.5) - H_2(f) \qquad (9.37)
```

```math
= 1 - H_2(f). \qquad (9.38)
```

你想不借助对称性就求出 optimal input distribution 吗？我们可以对 input ensemble 为 $\{p_0, p_1\}$ 的一般情形算出 mutual information 来做：

```math
I(X; Y) = H(Y) - H(Y \mid X) \qquad (9.39)
```

```math
= H_2\big(p_0 f + p_1(1-f)\big) - H_2(f). \qquad (9.40)
```

对 $p$ 的依赖只出现在第一项 $H_2\big(p_0 f + p_1(1-f)\big)$ 里，而这一项在把自变量设为 0.5 时取最大。取 $p_0 = 1/2$ 即给出该值。

#### Solution to exercise 9.13（p.151）

**Answer 1.** 由对称性，optimal input distribution 是 $\{0.5, 0.5\}$。要算 capacity，最方便的做法是把 mutual information 写成 $I(X; Y) = H(X) - H(X \mid Y)$。conditional entropy（条件熵）$H(X \mid Y)$ 是 $\sum_y P(y) H(X \mid y)$；当 $y$ 已知时，只有当 $y = ?$ 时 $x$ 才不确定，而这件事发生的概率是 $f/2 + f/2$，所以 conditional entropy $H(X \mid Y)$ 是 $f H_2(0.5)$。

```math
C = I(X; Y) = H(X) - H(X \mid Y) \qquad (9.41)
```

```math
= H_2(0.5) - f H_2(0.5) \qquad (9.42)
```

```math
= 1 - f. \qquad (9.43)
```

binary erasure channel 有 $f$ 这么一部分时间处于失效状态。它的 capacity 恰好是 $1 - f$，也就是该 channel 可靠的那部分时间比例。这个结果看起来非常合理，但要用它来编码从而在该 channel 上可靠地通信却远不是显然的事。

**Answer 2.** 另一种做法是不援引上面假定的对称性，而从 input ensemble $\{p_0, p_1\}$ 出发。$y = ?$ 的概率是 $p_0 f + p_1 f = f$，而当我们收到 $y = ?$ 时，$x$ 的后验概率与先验概率相同，所以：

```math
I(X; Y) = H(X) - H(X \mid Y) \qquad (9.44)
```

```math
= H_2(p_1) - f H_2(p_1) \qquad (9.45)
```

```math
= (1 - f) H_2(p_1). \qquad (9.46)
```

当 $p_1 = 1/2$ 时，这个 mutual information 取得其最大值 $(1-f)$。

<!-- ===== p171 ===== -->
<span style="color:#7f8c8d">书内 p159 ｜ 9.9: Solutions</span>

[Figure 9.10：(a) 由 erasure probability 为 0.15 的 binary erasure channel 导出的 extended channel（$N = 2$）：$3 \times 3 = 9$ 个输入串（00、01、0?、10、11、1?、?0、?1、??）与 9 个输出串之间的转移，同一个输入行的三个可能输出分别是原样、擦掉一位、擦掉两位。(b) 由 codeword `00` 与 `11` 两列组成的 block code。(c) 这个码的 optimal decoder：把落在上半四个输出格（00、10、01、11 一带）的判为 $\hat{m} = 1$（原文图示按行标注 $\hat{m} = 2/1/0$，$\hat{m}=0$ 表示放弃），把落在下半四个输出格的判为 $\hat{m} = 2$（即 `11` 一路），输出为 `??` 时判为失败。]

#### Solution to exercise 9.14（p.153）

extended channel 见图 9.10。该 channel 在 $N = 2$ 时的最好码，是选取重叠最小的两列，例如列 `00` 与列 `11`。decoding algorithm 这样规定：若 extended channel 的输出落在上面四行之内就返回 `00`，落在下面四行之内就返回 `11`，若输出是 `??` 就放弃。

#### Solution to exercise 9.15（p.155）

在例 9.11（p.151）中我们已经证明，Z channel 的输入与输出之间的 mutual information 是

```math
I(X; Y) = H(Y) - H(Y \mid X) = H_2\big(p_1(1-f)\big) - p_1 H_2(f). \qquad (9.47)
```

我们把这个表达式对 $p_1$ 求导，小心不要把 $\log_2$ 与 $\log_e$ 混起来：

```math
\frac{d}{dp_1} I(X; Y) = (1-f) \log_2 \frac{1 - p_1(1-f)}{p_1(1-f)} - H_2(f). \qquad (9.48)
```

令该导数为零，并用 exercise 2.17（p.36）练出来的技巧整理，我们得到：

```math
p_1^* (1-f) = \frac{1}{1 + 2^{H_2(f)/(1-f)}}, \qquad (9.49)
```

所以 optimal input distribution 是

```math
p_1^* = \frac{1/(1-f)}{1 + 2^{\left(H_2(f)/(1-f)\right)}}. \qquad (9.50)
```

当噪声水平 $f$ 趋于 1 时，这个表达式趋于 $1/e$（可以用 L'Hôpital's rule 证明）。

对一切 $f$ 值，$p_1^*$ 都小于 $1/2$。关于「为什么输入 1 用得比输入 0 少」的一个粗略直觉是：使用输入 1 时含噪 channel 会把 entropy 注入到接收到的串中；而使用输入 0 时噪声的 entropy 为零。

#### Solution to exercise 9.16（p.155）

这三个 channel 的 capacity 如图 9.11 所示。对任何 $f < 0.5$，BEC 是 capacity 最高的 channel，而 BSC 最低。

[Figure 9.11：Z channel、binary symmetric channel、binary erasure channel 三者的 capacity 随 $f$（横轴 0 到 1）变化的曲线。BEC 是直线 $1-f$ 位于最上方；BSC 是 $1 - H_2(f)$ 位于最下方；Z channel 介于两者之间。三条线在 $f = 0.5$ 附近相交，在 $f > 0.5$ 后 Z channel 反而最高。]

#### Solution to exercise 9.18（p.155）

给定 $y$，后验概率比的对数是

```math
a(y) = \ln \frac{P(x = 1 \mid y, \alpha, \sigma)}{P(x = -1 \mid y, \alpha, \sigma)} = \ln \frac{Q(y \mid x = 1, \alpha, \sigma)}{Q(y \mid x = -1, \alpha, \sigma)} = \frac{2\alpha y}{\sigma^2}. \qquad (9.51)
```

<!-- ===== p172 ===== -->
<span style="color:#7f8c8d">书内 p160 ｜ 9 -- Communication over a Noisy Channel</span>

用我们从 exercise 2.17（p.36）学到的技巧，把它改写成

```math
P(x = 1 \mid y, \alpha, \sigma) = \frac{1}{1 + e^{-a(y)}}. \qquad (9.52)
```

optimal decoder 选出最可能的假设；这件事只要看 $a(y)$ 的符号就能做到。若 $a(y) > 0$ 就判 $\hat{x} = 1$。error probability 是

```math
p_b = \int_{-\infty}^{0} dy\, Q(y \mid x = 1, \alpha, \sigma) = \int_{-\infty}^{-x\alpha} dy\, \frac{1}{\sqrt{2\pi\sigma^2}} e^{-\frac{y^2}{2\sigma^2}} = \Phi\!\left(\frac{-x\alpha}{\sigma}\right). \qquad (9.53)
```

#### Random coding（随机编码）

#### Solution to exercise 9.20（p.156）

$S = 24$ 个生日从 $A = 365$ 天中随机抽出的、彼此都不同的概率是

```math
\frac{A(A-1)(A-2)\cdots(A-S+1)}{A^S}. \qquad (9.54)
```

两人（或更多人）共有一个生日的概率就是 1 减去这个量；对 $S = 24$、$A = 365$ 它约为 0.5。这种精确回答问题的做法信息量不大，因为看不出概率究竟在 $S$ 取什么值时从接近 0 变成接近 1。

人数对数是 $S(S-1)/2$，而某一特定对共有一个生日的概率是 $1/A$，所以 collision（碰撞）数的期望是

```math
\frac{S(S-1)}{2} \cdot \frac{1}{A}. \qquad (9.55)
```

这个答案更有教益。当 $S \ll \sqrt{A}$ 时 collision 的期望数极小，当 $S \gg \sqrt{A}$ 时很大。

对小的 $S$，我们还可以这样近似「所有生日都不同」的概率：

```math
\frac{A(A-1)(A-2)\cdots(A-S+1)}{A^S} = (1)(1 - 1/A)(1 - 2/A)\cdots(1 - (S-1)/A) \qquad (9.56)
```

```math
\simeq \exp(0)\exp(-1/A)\exp(-2/A)\cdots\exp(-(S-1)/A) \simeq \exp\!\left(-\frac{1}{A}\sum_{i=1}^{S-1} i\right) = \exp\!\left(-\frac{S(S-1)/2}{A}\right). \qquad (9.57)
```

[译注] <span style="color:#1e8449">**「随机编码」为什么是信息论的证明引擎，以及为什么它在这里出现得如此突兀。**

先看机制。上面这一页属于 9.8 节的 Random coding 小节，而这一小节的内容居然全是生日问题（exercise 9.20–9.22）。抽掉随机编码这个想法，整个 noisy-channel coding theorem 的证明会崩在哪？会崩在**存在性与可计算性的分离**上。定理断言「存在一个好码」，但没有任何人知道在 $N$ 很大时怎么构造它、更没法逐个检查某个具体码的 $p_{BM}$。MacKay 的整条证明路线是三步替换：① 不评估某个特定码的错误概率，而评估**所有码的平均**错误概率 $\langle p_B\rangle$；② 用 union bound 把平均值压到 $2\delta$ 以下；③ 用 expurgation（剔除最差的一半 codeword）把「平均小」升级成「maximal 小」。第 ① 步之所以能做，是因为「随机抽 $S$ 个 codeword」这个装置让 $S$ 个 codeword 之间、以及 codeword 与噪声之间**互相独立**——独立性一倒，$\langle p_B\rangle \le \delta + \sum_{s'=2}^{2^{NR'}} 2^{-N(I(X;Y)-3\beta)}$ 这个求和就直接退化成一个无法求和的未知项，$(2^{NR'}-1)$ 个 rival codeword 就不再是「各自独立地以 $2^{-NI}$ 的概率撞上典型集」，证明立刻断掉。所以第 10 章第 10.3 节（PDF p176-179）全部重量压在这个独立性上。

生日问题正是这个机制的最小可玩模型。把 $S$ 个人看作 $S$ 个 codeword，把 $A = 365$ 天看作 output alphabet 的大小，把「两人同生日」看作「两个 codeword 的典型集重叠 / 两个 codeword 在下游不可分辨」。exercise 9.20 逼你算两件事：精确的「至少一对相同」概率（$1 - A!/(A^S (A-S)!)$，$S=24$ 时约 0.5，这个 0.5 反直觉所以是著名的 birthday paradox），以及 collision 数的期望 $S(S-1)/(2A)$。后者的关键性质是**期望的线性性不需要独立性**——这就是 union bound 的原型：$\Pr[\bigcup_i A_i] \le \sum_i \Pr[A_i]$。而转折点在 $S \sim \sqrt{A}$：$S \ll \sqrt{A}$ 时碰撞罕见，$S \gg \sqrt{A}$ 时碰撞必然。翻译成编码语言：codeword 数 $S = 2^{NR}$ 与 output 空间大小 $2^{NH(Y)}$ 相比，临界点是 $2^{NR} \sim 2^{NH(Y)/2}$，即 $R \sim H(Y)/2$；而真正的阈值要从「$S$ 个典型集互不重叠」推出，得 $R < I(X;Y)$。exercise 9.22 就是这一步的显式推演：$q = 364$ 人、$K$ 个房间、$K$ 个日期组成的串，方案 (b)（给每个 $K$-tuple 随机指派一串日期，与真实生日无关）在 $K$ 很大时的错误概率会从「几乎必然错」翻成「几乎必然对」——这正是 random coding 的 shannon 式魔法在玩具规模上的复现。

再看可点开的落点。书本落点：§10.3「Proof of the noisy-channel coding theorem」（PDF p176-179，书内 p164-167）的 random coding + typical-set decoding 五步流程；§10.10 Solutions 里 exercise 10.13（PDF p185-186，书内 p173-174）用 $N = 20$ 条不可分辨的跨大西洋电缆把这件事算成具体数字——那是把 $C = 1 - H_2(p_b)$ 反解成「$p_b$ 要多小才可能」的实例。上游落点：第 4 章 source coding theorem 的典型集计数（$2^{NH}$ 与 $2^{N(H+\beta)}$ 的界），因为 jointly-typical 的证明就是把 source coding 的证明逐字搬过去（PDF p175 的 Theorem 证明开头明说「let the pair $x, y$ play the role of $x$」）。平行落点（跨学科）：6.042J 里 union bound 与「期望线性性不需独立性」；6.041 里 birthday paradox 作为「期望比概率更好算」的标准例子；CSAPP 里 hash table 的 load factor 与碰撞期望 $\lambda^2/2$ 同构——把 $A$ 换成 bucket 数、$S$ 换成 key 数，碰撞期望的公式一模一样。实现落点：真实的 random linear code（LDPC、Polar）无法真的「随机抽」，但在构造时用伪随机置换矩阵逼近随机性；`ITILA` 官方仓库（github.com/limix/... 之外，作者主页 inference.phy.cam.ac.uk/mackay/itila/ 提供源码包）里 `randcode.m`、`make_random_code.m` 就是 MacKay 自己用来做 exercise 9.20-9.22 数值验证的脚本。前沿落点：随机编码的「平均好」不给出高效 decoder，这是 coding theory 六十年的主轴问题；Polar code（Arıkan 2008，arXiv:0807.3917）是第一个**构造性**达到 capacity 且 $O(N\log N)$ 可译的码族，2016 年被 5G eMBB 控制信道采纳——你可以把它读成「MacKay 证明里那个『存在』终于被换成『显式构造』」。

我不打算在这里替原文圆场：上面 9.57 式的 $\exp(-S(S-1)/2A)$ 只在小 $S$ 时成立（要求 $S \ll \sqrt{A}$ 才好用），而 exercise 9.20 问的 $S = 24$、$A = 365$ 恰好落在 $\sqrt{A} \approx 19.1$ 附近，此时近似值 $\exp(-276/365) \approx 0.47$ 与精确值 0.4611 差约 2%，勉强能用但不能当精确答案报。这个近似边界原文没提醒。</span>

<!-- ===== p173 ===== -->
<span style="color:#7f8c8d">书内 p161 ｜ About Chapter 10（第 10 章导读页）</span>

#### About Chapter 10（关于第 10 章）

在读第 10 章之前，你应当已经读过第 4 章与第 9 章。exercise 9.14（p.153）特别推荐先做。

#### Cast of characters（角色表）

| 记号 | 含义 |
|---|---|
| $Q$ | the noisy channel（含噪信道） |
| $C$ | channel 的 capacity |
| $X^N$ | 用来生成 random code（随机码）的那个 ensemble |
| $\mathcal{C}$ | 一个 random code |
| $N$ | codeword 的长度 |
| $x^{(s)}$ | 一个 codeword，码中的第 $s$ 个 |
| $s$ | 被选中的那个 codeword 的编号（助记：the source selects $s$，信源选 $s$） |
| $S = 2^K$ | 码中 codeword 的总数 |
| $K = \log_2 S$ | 从 $S$ 个 codeword 中选一个所传递的 bit 数（假定等概率选取） |
| $\mathbf{s}$ | 编号 $s$ 的二进制表示 |
| $R = K/N$ | 码的 rate，单位是 bits per channel use（有时写作 $R'$） |
| $\hat{s}$ | decoder 对 $s$ 的猜测 |

<!-- ===== p174 ===== -->
<span style="color:#7f8c8d">书内 p162 ｜ 第 10 章章首页 ／ 10.1 The theorem</span>

## 10 The Noisy-Channel Coding Theorem（第 10 章 含噪信道编码定理）

### 10.1 The theorem（定理本身）

这个定理有三部分，两部分是正面的、一部分是否面的。主要的正面结果就是第一条。

[Figure 10.1：$R$–$p_b$ 平面上待证明可达到（1、2）与不可达到（3）的区域示意：横轴 $R$ 到 $C$ 为止，纵轴 $p_b$ 从 0 起；区域 1 是 $R < C$ 且 $p_b$ 任意小的那块，区域 2 是由 $R = C/(1 - H_2(p_b))$ 曲线所围的、$p_b > 0$ 时向右扩展的那块，区域 3 是曲线右侧的不可达区。]

**1.** 对每个 discrete memoryless channel，channel capacity

```math
C = \max_{P_X} I(X; Y) \qquad (10.1)
```

具有如下性质：对任意 $\epsilon > 0$ 与任意 $R < C$，当 $N$ 足够大时，存在一个长度为 $N$、rate $\ge R$ 的码以及一个 decoding algorithm，使得 maximal probability of block error $< \epsilon$。

**2.** 如果可以接受某个 bit error probability $p_b$，那么最高到 $R(p_b)$ 的 rate 都是 achievable（可达）的，其中

```math
R(p_b) = \frac{C}{1 - H_2(p_b)}. \qquad (10.2)
```

**3.** 对任何 $p_b$，大于 $R(p_b)$ 的 rate 都不可达。

### 10.2 Jointly-typical sequences（联合典型序列）

我们把上一章的直觉预览形式化。

我们将把 codeword $x^{(s)}$ 定义为取自 ensemble $X^N$，并考虑随机选取一个 codeword 以及相应的 channel 输出 $y$，由此定义一个联合 ensemble $(XY)^N$。我们将使用 typical-set decoder（典型集解码器），它把收到的 signal $y$ 解码为 $s$，当且仅当 $x^{(s)}$ 与 $y$ 是 jointly typical（联合典型）的——这个词随后马上定义。

证明的核心于是落在确定两个概率上：(a) 真实输入 codeword 与输出序列不是 jointly typical 的概率；(b) 某个错误输入 codeword 与输出是 jointly typical 的概率。我们将证明：当 $N$ 大时，只要 codeword 数少于 $2^{NC}$ 且 ensemble $X$ 是 optimal input distribution，这两个概率都趋于零。

#### Joint typicality（联合典型性）

长度均为 $N$ 的一对序列 $x, y$ 称为（在容差 $\beta$ 下）关于分布 $P(x, y)$ jointly typical，如果

$x$ 对 $P(x)$ 是 typical 的，即

```math
\left| \frac{1}{N} \log \frac{1}{P(x)} - H(X) \right| < \beta,
```

$y$ 对 $P(y)$ 是 typical 的，即

```math
\left| \frac{1}{N} \log \frac{1}{P(y)} - H(Y) \right| < \beta,
```

并且 $x, y$ 对 $P(x, y)$ 是 typical 的，即

```math
\left| \frac{1}{N} \log \frac{1}{P(x, y)} - H(X, Y) \right| < \beta.
```

<!-- ===== p175 ===== -->
<span style="color:#7f8c8d">书内 p163 ｜ 10.2: Jointly-typical sequences</span>

jointly-typical set（联合典型集）$J_{N\beta}$ 就是所有长度为 $N$ 的 jointly typical 序列对的集合。

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example（例）</span>

下面是长度为 $N = 100$ 的一对 jointly typical 序列，所用 ensemble $P(x, y)$ 中 $P(x)$ 取 $(p_0, p_1) = (0.9, 0.1)$，而 $P(y \mid x)$ 对应一个噪声水平为 0.2 的 binary symmetric channel。

```
x  1111111111000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
y  0011111111000000000000000000000000000000000000000000000000000000000000000000000000111111111111111111
```

注意 $x$ 有 10 个 1，因而对概率 $P(x)$ 是 typical 的（在任何容差 $\beta$ 下都是）；$y$ 有 26 个 1，因而对 $P(y)$ 是 typical 的（因为 $P(y = 1) = 0.26$）；而 $x$ 与 $y$ 在 20 个 bit 上不同，这正是该 channel 下翻转 bit 数的典型值。

#### <span style="color:#c0392b">Joint typicality theorem（联合典型性定理）</span>

设 $x, y$ 取自 ensemble $(XY)^N$，该 ensemble 由

```math
P(x, y) = \prod_{n=1}^{N} P(x_n, y_n)
```

给出。那么

1. $x, y$ 是（在容差 $\beta$ 下）jointly typical 的概率当 $N \to \infty$ 时趋于 1；
2. jointly typical 序列的个数 $|J_{N\beta}|$ 接近 $2^{N H(X, Y)}$。精确地说，

```math
|J_{N\beta}| \le 2^{N(H(X,Y) + \beta)}; \qquad (10.3)
```

3. 若 $x' \sim X^N$ 与 $y' \sim Y^N$，即 $x'$ 与 $y'$ 是独立抽取的、且其 marginal distribution 与 $P(x, y)$ 的相同，那么 $(x', y')$ 落入 jointly-typical set 的概率约为 $2^{-N I(X; Y)}$。精确地说，

```math
P\big((x', y') \in J_{N\beta}\big) \le 2^{-N(I(X;Y) - 3\beta)}. \qquad (10.4)
```

**Proof（证明）.** 第 1、2 部分由 law of large numbers（大数律）给出，其证明照搬第 4 章 source coding theorem 的证明。对第 2 部分，让序列对 $x, y$ 扮演 source coding theorem 里 $x$ 的角色，把那里的 $P(x)$ 换成概率分布 $P(x, y)$ 即可。

对第三部分，

```math
P\big((x', y') \in J_{N\beta}\big) = \sum_{(x,y) \in J_{N\beta}} P(x) P(y) \qquad (10.5)
```

```math
\le |J_{N\beta}| \, 2^{-N(H(X) - \beta)} \, 2^{-N(H(Y) - \beta)} \qquad (10.6)
```

```math
\le 2^{N(H(X,Y) + \beta) - N(H(X) + H(Y) - 2\beta)} \qquad (10.7)
```

```math
= 2^{-N(I(X;Y) - 3\beta)}. \qquad \square \qquad (10.8)
```

jointly-typical set 的卡通式示意图见图 10.2。两个独立的 typical 向量是 jointly typical 的概率为

```math
P\big((x', y') \in J_{N\beta}\big) \simeq 2^{-N I(X; Y)} \qquad (10.9)
```

因为相互独立的 typical 序列对的总数是虚线矩形的面积 $2^{N H(X)} 2^{N H(Y)}$，而 jointly-typical 对的个数大致是 $2^{N H(X, Y)}$，于是命中一个 jointly-typical 对的概率大致是

```math
2^{N H(X,Y)} / 2^{N H(X) + N H(Y)} = 2^{-N I(X; Y)}. \qquad (10.10)
```

<!-- ===== p176 ===== -->
<span style="color:#7f8c8d">书内 p164 ｜ 10 -- The Noisy-Channel Coding Theorem</span>

[Figure 10.2：jointly-typical set 的示意图。横方向表示 $\mathcal{A}_X^N$，即长度为 $N$ 的所有输入串的集合；纵方向表示 $\mathcal{A}_Y^N$，即长度为 $N$ 的所有输出串的集合。外框包含所有想得到的输入–输出对。每一个点代表一对 jointly typical 序列 $(x, y)$。jointly-typical 序列的总数约为 $2^{N H(X, Y)}$。框上标注了各条边的典型集大小：横轴方向 $2^{N H(X)}$、纵轴方向 $2^{N H(Y)}$，以及给定 $y$ 时 $x$ 的条件典型集 $2^{N H(X \mid Y)}$ 与给定 $x$ 时 $y$ 的条件典型集 $2^{N H(Y \mid X)}$；点云只占据「细长对角带」这一小块。]

### 10.3 Proof of the noisy-channel coding theorem（含噪信道编码定理的证明）

#### Analogy（一个比方）

想象我们想证明：在一百个婴儿组成的班里，存在一个体重不到 10 kg 的婴儿。单个婴儿既难抓又难称。Shannon 解决这个任务的办法是把所有婴儿一把抱起来，一起放到一台大秤上称。[Figure 10.3：Shannon 用来证明「有一个婴儿体重不到 10 kg」的办法——把整班婴儿一次性放上大秤。] 如果我们发现他们的平均体重小于 10 kg，那么必然至少存在一个体重小于 10 kg 的婴儿——实际上必然有很多个！Shannon 的办法不能保证揭示出一个体重不足的孩子，因为它依赖于班里只有极少数大象。但如果我们用他的办法，得出总重小于 1000 kg，那么任务就解决了。

#### From skinny children to fantastic codes（从瘦孩子到奇妙的好码）

我们想证明：存在一个码与一个 decoder，其 error probability 很小。要评估任何特定编码–解码系统的 error probability 并不容易。Shannon 的创新之处在于：他并不去构造一个好的编码–解码系统再评估它的 error probability，而是计算**所有码的**平均 block error probability，并证明这个平均值很小。既然平均很小，就必然存在个别码，其 block error probability 很小。

#### Random coding and typical-set decoding（随机编码与典型集解码）

考虑下面这个编码–解码系统，其 rate 是 $R'$。

**1.** 我们固定 $P(x)$，并按照

```math
P(x) = \prod_{n=1}^{N} P(x_n) \qquad (10.11)
```

随机生成 $(N, N R') = (N, K)$ 码 $\mathcal{C}$ 的 $S = 2^{N R'}$ 个 codeword。一个 random code 的示意画在图 10.4a 中。

<!-- ===== p177 ===== -->
<span style="color:#7f8c8d">书内 p165 ｜ 10.3: Proof of the noisy-channel coding theorem</span>

[Figure 10.4：(a) 一个 random code：在 $\mathcal{A}_X^N$ 空间里随机撒下若干个 codeword $x^{(1)}, x^{(2)}, x^{(3)}, x^{(4)}, \ldots$，各自的典型输出圆散布在 $\mathcal{A}_Y^N$ 中，有些圆互不重叠、有些重叠。(b) typical set decoder 的几个解码例子：与任何 codeword 都不 jointly typical 的序列 $y_a$ 被解码为 $\hat{s} = 0$；只与 codeword $x^{(3)}$ jointly typical 的 $y_b$ 被解码为 $\hat{s} = 3$；同理 $y_c$ 被解码为 $\hat{s} = 4$；与多于一个 codeword jointly typical 的 $y_d$ 被解码为 $\hat{s} = 0$。]

**2.** 这个码为发送方与接收方双方所知。

**3.** 从 $\{1, 2, \ldots, 2^{N R'}\}$ 中选出一条 message $s$，并发送 $x^{(s)}$。收到的 signal 是 $y$，满足

```math
P(y \mid x^{(s)}) = \prod_{n=1}^{N} P\big(y_n \mid x_n^{(s)}\big). \qquad (10.12)
```

**4.** 收到的 signal 由 typical-set decoding 解码。

**Typical-set decoding（典型集解码）.** 若 $(x^{(\hat{s})}, y)$ 是 jointly typical 且不存在另外的 $s'$ 使 $(x^{(s')}, y)$ 也是 jointly typical，则把 $y$ 解码为 $\hat{s}$；否则宣布失败（$\hat{s} = 0$）。

这不是 optimal decoding algorithm，但它足够好，而且更容易分析。typical-set decoder 示意见图 10.4b。

**5.** 若 $\hat{s} \ne s$，就发生了 decoding error。

有三种我们可以区分的 error probability。第一种是特定码 $\mathcal{C}$ 的 block error probability，即

```math
p_B(\mathcal{C}) \equiv P(\hat{s} \ne s \mid \mathcal{C}). \qquad (10.13)
```

这个量对任何给定的码都很难评估。

第二种是把这个 block error probability 对所有码取平均，

```math
\langle p_B \rangle \equiv \sum_{\mathcal{C}} P(\hat{s} \ne s \mid \mathcal{C}) P(\mathcal{C}). \qquad (10.14)
```

<!-- ===== p178 ===== -->
<span style="color:#7f8c8d">书内 p166 ｜ 10 -- The Noisy-Channel Coding Theorem</span>

幸运的是，这个量比第一个量 $P(\hat{s} \ne s \mid \mathcal{C})$ 好算得多。$\langle p_B \rangle$ 恰好就是「上一页那个五步流程在第 5 步发生 decoding error」的概率。

第三种是码 $\mathcal{C}$ 的 maximal block error probability，

```math
p_{BM}(\mathcal{C}) \equiv \max_{s} P(\hat{s} \ne s \mid s, \mathcal{C}), \qquad (10.15)
```

这是我们最关心的量：我们希望证明存在一个具有所需 rate 的码 $\mathcal{C}$，其 maximal block error probability 很小。

我们先求平均 block error probability $\langle p_B \rangle$ 来抵达这个结果。一旦证明它可以被压到任意给定的小的数以下，我们就立刻推出：必然至少存在一个码 $\mathcal{C}$，其 block error probability 也小于这个小的数。最后，我们再说明：这个 block error probability 令人满意地小、但 maximal block error probability 未知（而且可以想象会非常大）的码，可以被改造为一个 rate 略小、而其 maximal block error probability 也保证很小的码。我们改造的办法是把它最差的 50% codeword 扔掉。

因此我们现在开始求平均的 block error probability。

#### Probability of error of typical-set decoder（typical-set decoder 的错误概率）

<span style="color:#1e8449;">**[译注]**</span> **typical-set decoder 的错误概率只能靠"三个互斥事件 + union bound"来压——少任何一件，存在性证明就断**

（分工声明：§9.8 页边那条注讲的是 random coding 这个**思想**为何出现、生日问题如何做它的玩具模型；这里只看 §10.3 里**具体的错误事件怎样被拆开与压下去**，两者互补。）

把错误事件拆成：① $(x^{(1)},y)$ 本身不 jointly typical（由 joint typicality theorem 第一部分，概率 $\to0$）；② 存在某个 $s'\ne1$ 使 $(x^{(s')},y)$ 也 jointly typical。第二件用 union bound：$\Pr\le (2^{NR}-1)\cdot 2^{-N(I(X;Y)-\delta)}$，当 $R<I(X;Y)$ 时指数小。这里有两个承重假设：**码本独立随机采样**（否则各 $s'$ 的典型事件不独立，union bound 之后还要处理相关性），以及**典型性阈值 $\delta$ 足够小**（保证单个错误对概率是 $2^{-N(I-\delta)}$ 而非只有多项式小）。抽掉任一条，第二条界不成立，$P_e\to0$ 的结论无从谈起。

几何版本更好记：把 $y$ 的典型球体积与混淆球体积相除，得 $\le 2^{-N(I-R)}$——这就是 §10.3 与第 11 章 Gaussian 情形球体积论证的同一个算式（式 (11.32)），离散与连续只差一个球体积公式。

坐标：§10.3（原书 p.163–166，PDF p.175–178）；joint typicality theorem 在 §10.2（原书 p.159，PDF p.171）。

使用 typical-set decoding 时有两个错误来源。要么 (a) 输出 $y$ 与所发送的 codeword $x^{(s)}$ 不是 jointly typical，要么 (b) $\mathcal{C}$ 中存在某个别的 codeword 与 $y$ 是 jointly typical。

由码构造的对称性，对所有码取平均的 error probability 不依赖于被选中的 $s$ 值；不妨设 $s = 1$。

**(a)** 输入 $x^{(1)}$ 与输出 $y$ 不是 jointly typical 的概率，由 joint typicality theorem 第一部分（p.163）可知趋于零。我们给这个概率的上界起个名字，叫 $\delta$，它满足当 $N \to \infty$ 时 $\delta \to 0$；对任何想要的 $\delta$，我们都能找到一个 blocklength $N(\delta)$ 使得 $P\big((x^{(1)}, y) \notin J_{N\beta}\big) \le \delta$。

**(b)** 对给定的 $s' \ne 1$，$x^{(s')}$ 与 $y$ 是 jointly typical 的概率，由第三部分可知 $\le 2^{-N(I(X;Y) - 3\beta)}$。而需要考虑的对手 $s'$ 有 $(2^{N R'} - 1)$ 个。

于是平均 error probability $\langle p_B \rangle$ 满足：

```math
\langle p_B \rangle \le \delta + \sum_{s'=2}^{2^{N R'}} 2^{-N(I(X;Y) - 3\beta)} \qquad (10.16)
```

```math
\le \delta + 2^{-N(I(X;Y) - R' - 3\beta)}. \qquad (10.17)
```

不等式 (10.16) 用各种足以造成错误的事件 $s'$ 的概率 $P_{s'}$ 之和去界定总错误概率 $P_{\text{TOT}}$，

```math
P_{\text{TOT}} \le P_1 + P_2 + \cdots,
```

这称为 union bound（并集界）。仅当这些不同致错事件从不同时发生时，它才取等号。

只要

```math
R' < I(X; Y) - 3\beta, \qquad (10.18)
```

增大 $N$ 就能把平均 error probability (10.17) 压到 $< 2\delta$。

我们几乎到了。我们做三处修改：

**1.** 我们在证明中把 $P(x)$ 取为 channel 的 optimal input distribution。此时条件 $R' < I(X; Y) - 3\beta$ 变成 $R' < C - 3\beta$。

<!-- ===== p179 ===== -->
<span style="color:#7f8c8d">书内 p167 ｜ 10.4: Communication (with errors) above capacity</span>

[Figure 10.5：expurgation 如何起作用。(a) 在一个典型的 random code 中，有一小部分 codeword 卷入 collision（碰撞）——某些 codeword 对彼此足够近，以致其中任一被发送时的 error probability 都不小。(b) 我们从 random code 中把所有这类可混淆的 codeword 删掉，得到一个新码。所得码的 codeword 略少一些，因而 rate 略低，但其 maximal probability of error 大大降低。]

**2.** 由于对所有码取平均的 error probability $< 2\delta$，必然存在一个码，其平均 block error probability $p_B(\mathcal{C}) < 2\delta$。

**3.** 为了说明不仅平均的、连 maximal 的 error probability $p_{BM}$ 也能做小，我们改造这个码，扔掉最差的一半 codeword——也就是最容易产生错误的那些。留下来的那些，其 conditional probability of error 必定都小于 $4\delta$。我们用这些剩下的 codeword 定义一个新码。这个新码有 $2^{N R' - 1}$ 个 codeword，即我们把 rate 从 $R'$ 降到 $R' - 1/N$（当 $N$ 大时是微不足道的降低），并取得 $p_{BM} < 4\delta$。这个技巧称为 expurgation（剔除）(figure 10.5)。所得码未必是该 rate 与该长度下的最好码，但它仍足以证明 noisy-channel coding theorem，而这正是我们此处要做的。

总之，我们可以「构造」一个 rate 为 $R' - 1/N$ 的码（其中 $R' < C - 3\beta$），其 maximal probability of error $< 4\delta$。只要令 $R' = (R + C)/2$、$\delta = \epsilon/4$、$\beta < (C - R')/3$，并取 $N$ 足够大使其余条件成立，就得到所陈述的定理。定理的第一部分于是证毕。$\square$

### 10.4 Communication (with errors) above capacity（在 capacity 之上带错通信）

[Figure 10.6：定理第一部分所证明为 achievable 的那部分 $R$–$p_b$ 平面：$R < C$ 时 $p_b$ 可以压到任意小。原书附注：我们已经证明 maximal probability of block error $p_{BM}$ 可做得任意小，因此 bit error probability $p_b$ 也一样，因为 $p_b$ 必定小于 $p_{BM}$。]

我们已经对任何 discrete memoryless channel 证明了图 10.6 所示 $R$–$p_b$ 平面某一部分的可达性。我们已说明：可以把任何含噪 channel 变成一个本质无噪的二进制 channel，rate 最高到每轮 $C$ bits。现在我们把这个可达区域的右边界扩展到非零 error probability 的情形。[这称为 rate-distortion theory（率失真理论）。]

我们用一个新技巧来做这件事。既然我们知道能把含噪 channel 变成一个 rate 更小的完美 channel，那么就足以只考虑在无噪 channel 上带错通信的问题。如果允许出错，我们能在无噪 channel 上通信得多快？

考虑一个无噪二进制 channel，并假定我们强迫以高于其 capacity（1 bit）的 rate 通信。例如，若要求发送方以 $R = 2$ bits per cycle 尝试通信，那么他实际上必须扔掉一半的信息。如果目标是使 bit error probability 尽可能小，怎样才能做得最好？一个简单策略是只传源 bit 的 $1/R$ 那一部分，其余忽略。接收方对缺失的 $1 - 1/R$ 那部分随机猜测，

<!-- ===== p180 ===== -->
<span style="color:#7f8c8d">书内 p168 ｜ 10 -- The Noisy-Channel Coding Theorem</span>

于是平均 bit error probability 是

```math
p_b = \frac{1}{2}(1 - 1/R). \qquad (10.19)
```

这个策略对应的曲线在图 10.7 中用虚线画出。

我们可以做得比这更好（就最小化 $p_b$ 而言），办法是把被破坏的风险均匀分摊到所有 bit 上。事实上，我们可以达到 $p_b = H_2^{-1}(1 - 1/R)$，即图 10.7 中的实线曲线。那么，这个最优值怎样才能达到呢？

[Figure 10.7：achievable 点 $(R, p_b)$ 上的一个简单界与 Shannon 的界。横轴 $R$ 从 0 到 2.5，纵轴 $p_b$ 从 0 到 0.3。实线标 Optimum，是 $p_b = H_2^{-1}(1 - 1/R)$；虚线标 Simple，是 $p_b = \tfrac{1}{2}(1 - 1/R)$，位于实线上方，说明简单策略更差。两条线在 $R = 1$ 处都降到 $p_b = 0$。]

我们重用一件刚刚开发出来的工具，即含噪 channel 的 $(N, K)$ 码，并把它倒过来用，让 decoder 去定义一个 lossy compressor（有损压缩器）。具体来说，我们取一个用于 binary symmetric channel 的优秀 $(N, K)$ 码。假定这样的码 rate 为 $R' = K/N$，并能纠正 transition probability 为 $q$ 的 binary symmetric channel 所引入的错误。渐近地，存在 rate 为 $R'$ 且满足 $R' \simeq 1 - H_2(q)$ 的码。回想：若把这样一个达到 capacity 的长度为 $N$ 的码接到一个 binary symmetric channel 上，那么 (a) 输出的概率分布接近均匀，因为输出的 entropy 等于源的 entropy（$N R'$）加上噪声的 entropy（$N H_2(q)$）；并且 (b) 在这种情形下，该码的 optimal decoder 通常会把收到的长度为 $N$ 的向量映射到一个与收到的向量差 $q N$ 个 bit 的发送向量。

我们拿想发送的 signal，把它切成长度为 $N$ 的 block（是的，是 $N$，不是 $K$）。把每个 block 送进 decoder，得到一个长度更短、为 $K$ bit 的 signal，我们把它通过无噪 channel 传出去。要解码这次传输，我们把这条 $K$ bit message 送进原码的 encoder。重构出来的 message 会有若干 bit 与原始 message 不同——典型地是 $q N$ 个。于是 bit error probability 会是 $p_b = q$。这个 lossy compressor 的 rate 是 $R = N/K = 1/R' = 1/(1 - H_2(p_b))$。

现在，把这个 lossy compressor 接到我们那个 capacity 为 $C$ 的无错通信器上，我们就证明了最高可达到由下式定义的曲线的通信：

```math
R = \frac{C}{1 - H_2(p_b)}. \qquad \square \qquad (10.20)
```

关于 rate-distortion theory 的进一步阅读，见 Gallager (1968), p. 451，或 McEliece (2002), p. 75。

### 10.5 The non-achievable region (part 3 of the theorem)（不可达区域：定理第三部分）

<span style="color:#1e8449;">**[译注]**</span> **converse 才是 capacity 之所以是"硬边界"的原因：$R>C$ 时 $P_e$ 有正下界，靠 Fano 不等式把错误率与熵桥起来**

Fano：$H(S\mid\hat S)\le 1+P_e\log(2^{NR}-1)\approx 1+P_eNR$。左边又被 capacity 侧压住（$H(S\mid\hat S)\ge H(S)-I\ge NR-NC$），两式联立得 $P_e\ge 1-\frac{C}{R}-\frac{1}{NR}$，故 $R>C$ 时 $P_e$ 不可能趋 0。抽掉这一步，capacity 只是一个"可达速率的上确界"，无法排除"也许有更聪明的码能越过它"——所有工程直觉（为什么不能靠加大功率无限提速、为什么调制阶数有上限）都失去硬依据。

顺带纠正一个常见误读：越过 capacity 不等于"完全不能通信"，而是**错误率随 $R$ 增大单调上升**（§10.4 的曲线给出"软着陆"：把过载部分丢给 lossy compression，等价于在 $R>C$ 时故意引入受控失真）。这与"超频一定烧坏"不同，更像"超频后每提升一档，误码率按指数付账"。

挂载：Thomson 实分析里 sup 的"达不到"与 max 的"达到"之别；6.006 的下界证明（下界不告诉你算法，但排除一切算法）。

坐标：§10.5（原书 p.167，PDF p.179），Fano 不等式与不可达区域的证明；§10.4 的过载曲线在原书 p.167 前一页（PDF p.178）。

源、encoder、含噪 channel 与 decoder 定义了一条 Markov chain（马尔可夫链）：

```math
s \to x \to y \to \hat{s}
```

```math
P(s, x, y, \hat{s}) = P(s) P(x \mid s) P(y \mid x) P(\hat{s} \mid y). \qquad (10.21)
```

data processing inequality（数据处理不等式，exercise 8.9, p.141）必定适用于这条链：$I(s; \hat{s}) \le I(x; y)$。此外，由 channel capacity 的定义，$I(x; y) \le N C$，故 $I(s; \hat{s}) \le N C$。

假定某系统达到 rate $R$ 与 bit error probability $p_b$；那么 mutual information $I(s; \hat{s})$ 满足 $\ge N R\big(1 - H_2(p_b)\big)$。但 $I(s; \hat{s}) > N C$ 不可达，因此 $R > \dfrac{C}{1 - H_2(p_b)}$ 不可达。$\square$

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 10.1 [3]</span>

Fill in the details in the preceding argument. If the bit errors between $\hat{s}$ and $s$ are independent then we have $I(s; \hat{s}) = N R(1 - H_2(p_b))$.

---

<span style="color:#7f8c8d">本文件覆盖 PDF p161-p180 = 书内 p149-p168。第 10 章的证明与 capacity 计算续于下一块（PDF p181 起）。</span>
