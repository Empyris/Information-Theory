# 第 10 章 The Noisy-Channel Coding Theorem 收尾与第 11 章 Error-Correcting Codes & Real Channels（纠错码与真实信道）· 双语对照

> 源书：David J.C. MacKay, *Information Theory, Inference, and Learning Algorithms* (CUP 2003, Version 7.2)
> 本块 PDF p181-p200 = 书内 p169-p188（映射公式：**书页 = PDF 页码 − 12**）
>
> <span style="color:#7f8c8d">术语约定：核心信息论/编码术语首现给 `English（中文）`，之后一律使用 English 原词（capacity / codeword / block code / linear code / erasure / decoder / entropy 保留英文）。公式行内 `$...$`，块级三反引号 math 围栏；图以 `[Figure N：描述]` 保留。习题题干保留英文原文并标 `[exercise]`，例题必译。</span>

<!-- ===== p181 ===== -->
<span style="color:#7f8c8d">书内 p169 ｜ 10.6: Computing capacity</span>

如果那些 bit error 之间存在复杂的相关性，会怎样？为什么不等式 $I(s; \hat{s}) \ge N R(1 - H_2(p_b))$ 仍然成立？

### 10.6 Computing capacity（如何计算 capacity）

<span style="color:#1e8449;">**[译注]**</span> **capacity 之所以"算得出来"，靠的是 $I(X;Y)$ 对输入分布 $p$ 是凹函数——这正好是你刚补过注的 Boyd 那台机器**

$I(X;Y)=H(Y)-H(Y\mid X)$：$H(Y)$ 是 $p$ 的凹函数（$-\sum$ 的凸式），而 $H(Y\mid X)=\sum_x p_x H(Y\mid X=x)$ 对 $p$ **线性**。凹减线性仍凹，于是
$$C=\max_{p}\ I(X;Y)\quad \text{s.t.}\quad \sum_x p_x=1,\ p_x\ge0$$
是一个凸优化问题（最大化凹函数、线性约束）。KKT 给出一阶条件 $\frac{\partial I}{\partial p_x}=\text{const}$（对所有 $p_x>0$），这正是 Blahut–Arimoto 迭代的不动点方程——每轮先算给定 $p$ 下的信道后验 $Q(x\mid y)$，再用它更新 $p$，单调上升收敛到 $C$。抽掉凹性，capacity 就只是一个"定义"而非可计算量，只能对极小的信道枚举；抽掉 KKT，你就看不出迭代为何单调。

挂载（真同构）：Boyd《凸优化》§5.5.3 的 KKT 条件与 §4.2.5 的等式约束消除，正是这里的工具；凹性提供的"局部最优=全局最优"（Boyd §3.1.3）保证了 BA 迭代不会停在次优不动点。这条连接的价值在于：**同一台 KKT 机器，在 Boyd 里解的是几何规划的锥约束，在这里解的是信道容量的分布优化**。

坐标：§10.6（原书 p.169–171，PDF p.181–183），Arimoto (1972) / Blahut (1972) 算法；凹性的论证在同一节，$I$ 的凹性也可由 §2.7 的 Jensen 直接得到。

我们已经证明：channel 的 capacity 就是可靠通信能够达到的最大 rate。那么怎样计算一个给定 discrete memoryless channel 的 capacity 呢？我们需要求出它的 optimal input distribution。一般地，我们可以借助 mutual information 对输入概率的导数，用计算机搜索来找出 optimal input distribution。

> <span style="color:#7f8c8d">原书页边注：§10.6–10.8 包含进阶材料。初读者建议直接跳到 §10.9（p.172）。</span>

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 10.2 [2]（▷ 标记）</span>

Find the derivative of $I(X; Y)$ with respect to the input probability $p_i$, $\partial I(X; Y)/\partial p_i$, for a channel with conditional probabilities $Q_{j \mid i}$.

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 10.3 [2]</span>

Show that $I(X; Y)$ is a concave ⌢ function of the input probability vector $\mathbf{p}$.

（译注：原书用「concave ⌢」表示 concave（凹）、用「convex ⌣」表示 convex（凸），这两个小笑脸/哭脸符号只是提醒你哪个是哪个。）

由于 $I(X; Y)$ 在输入分布 $\mathbf{p}$ 上是 concave 的，任何使 $I(X; Y)$ 取驻点（stationary）的概率分布 $\mathbf{p}$ 都必须是 $I(X; Y)$ 的全局最大点。于是很自然会想把 $I(X; Y)$ 的导数塞进一个求 $I(X; Y)$ 局部最大的例行程序里，即求一个输入分布 $P(x)$ 使得

```math
\frac{\partial I(X; Y)}{\partial p_i} = \lambda \quad \text{for all } i, \qquad (10.22)
```

其中 $\lambda$ 是与约束 $\sum_i p_i = 1$ 相联系的 Lagrange multiplier（拉格朗日乘子）。

然而这个做法可能找不到正确答案，因为 $I(X; Y)$ 的最大值可能由某个对某些输入取 $p_i = 0$ 的分布达到。一个简单的例子是 ternary confusion channel（三值混淆信道）。

**Ternary confusion channel.** $\mathcal{A}_X = \{0, ?, 1\}$，$\mathcal{A}_Y = \{0, 1\}$。

```math
\begin{aligned} P(y = 0 \mid x = 0) &= 1; & P(y = 1 \mid x = 0) &= 0; \\ P(y = 0 \mid x = ?) &= 1/2; & P(y = 1 \mid x = ?) &= 1/2; \\ P(y = 0 \mid x = 1) &= 0; & P(y = 1 \mid x = 1) &= 1. \end{aligned}
```

只要用到输入 $?$，输出就是随机的；其余输入是 reliable inputs（可靠输入）。最大信息率 1 bit 是通过完全不用输入 $?$ 达到的。

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 10.4 [2, p.173]（▷ 标记）</span>

Sketch the mutual information for this channel as a function of the input distribution $\mathbf{p}$. Pick a convenient two-dimensional representation of $\mathbf{p}$.

因此，这个最优化程序必须考虑到：当我们在 $I(X; Y)$ 上往高处爬时，可能会撞上不等式约束 $p_i \ge 0$。

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 10.5 [2, p.174]（▷ 标记）</span>

Describe the condition, similar to equation (10.22), that is satisfied at a point where $I(X; Y)$ is maximized, and describe a computer program for finding the capacity of a channel.

<!-- ===== p182 ===== -->
<span style="color:#7f8c8d">书内 p170 ｜ 10 -- The Noisy-Channel Coding Theorem</span>

#### 有助于寻找 optimal input distribution 的几个结果

**1.** 所有输出都必须被用到。

**2.** $I(X; Y)$ 是 channel 参数的一个 convex ⌣ 函数。

**3.** optimal input distribution 可能有多个，但它们在输出端看起来完全一样。

> <span style="color:#7f8c8d">原书页边注提醒：术语「convex ⌣」表示 convex，「concave ⌢」表示 concave；那个小笑脸与小哭脸的符号只是用来提醒你 convex 与 concave 分别是什么意思。</span>

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 10.6 [2]（▷ 标记）</span>

Prove that no output $y$ is unused by an optimal input distribution, unless it is unreachable, that is, has $Q(y \mid x) = 0$ for all $x$.

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 10.7 [2]</span>

Prove that $I(X; Y)$ is a convex ⌣ function of $Q(y \mid x)$.

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 10.8 [2]</span>

Prove that all optimal input distributions of a channel have the same output probability distribution $P(y) = \sum_x P(x) Q(y \mid x)$.

这些结果，连同「$I(X; Y)$ 是输入概率向量 $\mathbf{p}$ 的 concave ⌢ 函数」这一事实，共同证明了我们在求 symmetric channel 的 capacity 时所使用的那个对称性论证是有效的。如果一个 channel 在一组对称操作下不变——例如互换输入符号、互换输出符号——那么，给定任何不对称（即在这些操作下不不变）的 optimal input distribution，我们都可以把这个 optimal input distribution 与「对原 optimal input distribution 施加对称操作所能得到的一切置换形式」平均起来，造出另一个输入分布。由对称性，这些被置换过的分布必定与原分布有相同的 $I(X; Y)$；于是由 $I$ 的 concavity，这个平均得到的新输入分布必有 $I(X; Y)$ 大于或等于原分布的值。

#### Symmetric channels（对称信道）

为了使用对称性论证，先给 symmetric channel 一个定义会很有帮助。我喜欢 Gallager (1968) 的定义。

<span style="color:#00838f">一个 discrete memoryless channel 是 symmetric channel（对称信道），如果它的输出集合可以被划分成若干子集，使得对每个子集而言，transition probability 矩阵具有这样的性质：每一行（若不止一行）都是其他任一行的 permutation（置换），每一列也都是其他任一列的 permutation。</span>

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 10.9（例 10.9）</span>

下面这个 channel

```math
\begin{aligned} P(y = 0 \mid x = 0) &= 0.7; & P(y = ? \mid x = 0) &= 0.2; & P(y = 1 \mid x = 0) &= 0.1; \\ P(y = 0 \mid x = 1) &= 0.1; & P(y = ? \mid x = 1) &= 0.2; & P(y = 1 \mid x = 1) &= 0.7. \end{aligned} \qquad (10.23)
```

是对称 channel，因为它的输出可以划分成 $(0, 1)$ 与 $?$ 两部分，于是该矩阵可以重写成：

```math
\begin{aligned} P(y = 0 \mid x = 0) &= 0.7; & P(y = 1 \mid x = 0) &= 0.1; \\ P(y = 0 \mid x = 1) &= 0.1; & P(y = 1 \mid x = 1) &= 0.7; \\ P(y = ? \mid x = 0) &= 0.2; & P(y = ? \mid x = 1) &= 0.2. \end{aligned} \qquad (10.24)
```

<!-- ===== p183 ===== -->
<span style="color:#7f8c8d">书内 p171 ｜ 10.7: Other coding theorems</span>

对称性之所以有用，是因为——我们将在后面某一章看到——在 symmetric channel 上，capacity 通信可以由 linear code（线性码）达到。

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 10.10 [2]</span>

Prove that for a symmetric channel with any number of inputs, the uniform distribution over the inputs is an optimal input distribution.

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 10.11 [2, p.174]（▷ 标记）</span>

Are there channels that are not symmetric whose optimal input distributions are uniform? Find one, or prove there are none.

### 10.7 Other coding theorems（其他编码定理）

我们这一章证明的 noisy-channel coding theorem 相当一般，适用于任何 discrete memoryless channel；但它也相当不具体。该定理只说明：用 blocklength $N$ 足够大的码，可以达到 error probability 为 $\epsilon$、rate 为 $R$ 的可靠通信。定理并没有说，要达到给定的 $R$ 与 $\epsilon$，$N$ 需要多大。

可以推测，$\epsilon$ 越小、$R$ 越接近 $C$，$N$ 就得越大。

#### <span style="color:#c0392b">Noisy-channel coding theorem -- version with explicit N-dependence（带显式 N 依赖的版本）</span>

<span style="color:#00838f">对一个 discrete memoryless channel、一个 blocklength $N$ 与一个 rate $R$，存在长度为 $N$ 的 block code，其平均 error probability 满足：</span>

```math
p_B \le \exp\left[-N E_r(R)\right] \qquad (10.25)
```

<span style="color:#00838f">其中 $E_r(R)$ 是该 channel 的 random-coding exponent（随机编码指数），对 $0 \le R < C$ 而言是 $R$ 的一个 convex ⌣、递减、正的函数。random-coding exponent 也称为 reliability function（可靠性函数）。[借助 expurgation 论证还可以说明：存在某些 block code，其 maximal probability of error $p_{BM}$ 也是 $N$ 的指数小量。]</span>

$E_r(R)$ 的定义见 Gallager (1968), p. 139。当 $R \to C$ 时 $E_r(R)$ 趋于零；这个函数的典型行为见图 10.8。

[Figure 10.8：一条典型的 random-coding exponent 曲线。横轴是 $R$（从 0 到 $C$），纵轴是 $E_r(R)$；曲线在 $R = 0$ 处取最大值，单调下降，在 $R = C$ 处降到零。]

对有意义的 channel 计算 random-coding exponent 是一件很有挑战性的工作，人们为此投入了大量精力。即便对 binary symmetric channel 这样的简单 channel，$E_r(R)$ 也没有简单的表达式。

#### 以 blocklength 为函数的 error probability 下界

上面陈述的定理断言：存在某些码，其 $p_B$ 小于 $\exp[-N E_r(R)]$。但 error probability 能有多小？它可能小得多吗？

<span style="color:#00838f">对 discrete memoryless channel 上任何长度为 $N$ 的码，假定所有源 message 等概率使用，则 error probability 满足</span>

```math
p_B \succeq \exp\left[-N E_{sp}(R)\right], \qquad (10.26)^\dagger
```

<!-- ===== p184 ===== -->
<span style="color:#7f8c8d">书内 p172 ｜ 10 -- The Noisy-Channel Coding Theorem</span>

<span style="color:#00838f">其中函数 $E_{sp}(R)$ 是该 channel 的 sphere-packing exponent（球堆积指数），对 $0 \le R < C$ 而言是 $R$ 的一个 convex ⌣、递减、正的函数。</span>

关于该结果的精确陈述与更多参考文献，见 Gallager (1968), p. 157。

† 说明：式 (10.26) 中的关系符号在 PDF 文字层中缺失（只余 `p_B` 与 `exp[...]` 两段），按球堆积界（sphere-packing bound）的数学语义补为「$\succeq$」，即 $p_B$ 是「不小于某个指数小量」的关系；此处记号以语义推定，原书该符号是一表示「下界」的复合不等号。

### 10.8 Noisy-channel coding theorems and coding practice（编码定理与编码实践）

设想一位顾客想为某个含噪 channel 买一套纠错码与 decoder。上面描述的结果允许我们提供如下服务：如果他告诉我们他 channel 的性质、想要的 rate $R$ 与想要的 error probability $p_B$，那么我们先算出相关的函数 $C$、$E_r(R)$、$E_{sp}(R)$，然后就可以告诉他：存在一个用特定 blocklength $N$ 的解决方案；而且事实上几乎任何在该 blocklength 下随机选取的码都能完成这件事。

不幸的是，我们还没搞清楚怎样在实践中实现这些 encoder 与 decoder；对 $N$ 很大的 random code 实现 encoder 与 decoder 的代价会是 $N$ 的指数级。

更进一步，就实用而言，顾客不太可能确切知道自己面对的是什么 channel。于是 Berlekamp (1980) 建议：处理纠错的明智做法是设计出各种编码–解码系统，并把它们的性能画在一系列理想化 channel 上、作为 channel 噪声水平的函数。这些图表（其中一张画在 p.568）可以拿给顾客看，顾客就能在现有的各种系统之间挑选，而不必说明他真正以为自己的 channel 是什么样子。以这种态度对待实际问题，函数 $E_r(R)$ 与 $E_{sp}(R)$ 的重要性就下降了。

### 10.9 Further exercises（进一步习题）

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 10.12 [2]</span>

A binary erasure channel with input $x$ and output $y$ has transition probability matrix:

```math
Q = \begin{pmatrix} 1-q & 0 \\ q & q \\ 0 & 1-q \end{pmatrix}
```

Find the mutual information $I(X; Y)$ between the input and output for general input distribution $\{p_0, p_1\}$, and show that the capacity of this channel is $C = 1 - q$ bits.

A Z channel has transition probability matrix:

```math
Q = \begin{pmatrix} 1 & q \\ 0 & 1-q \end{pmatrix}
```

Show that, using a $(2, 1)$ code, two uses of a Z channel can be made to emulate one use of an erasure channel, and state the erasure probability of that erasure channel. Hence show that the capacity of the Z channel, $C_Z$, satisfies $C_Z \ge \frac{1}{2}(1-q)$ bits. Explain why the result $C_Z \ge \frac{1}{2}(1-q)$ is an inequality rather than an equality.

<!-- ===== p185 ===== -->
<span style="color:#7f8c8d">书内 p173 ｜ 10.10: Solutions</span>

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 10.13 [3, p.174]</span>

A transatlantic cable contains $N = 20$ indistinguishable electrical wires. You have the job of figuring out which wire is which, that is, to create a consistent labelling of the wires at each end. Your only tools are the ability to connect wires to each other in groups of two or more, and to test for connectedness with a continuity tester. What is the smallest number of transatlantic trips you need to make, and how do you do it? How would you solve the problem for larger $N$ such as $N = 1000$?

As an illustration, if $N$ were 3 then the task can be solved in two steps by labelling one wire at one end $a$, connecting the other two together, crossing the Atlantic, measuring which two wires are connected, labelling them $b$ and $c$ and the unconnected one $a$, then connecting $b$ to $a$ and returning across the Atlantic, whereupon on disconnecting $b$ from $c$, the identities of $b$ and $c$ can be deduced.

This problem can be solved by persistent search, but the reason it is posed in this chapter is that it can also be solved by a greedy approach based on maximizing the acquired information. Let the unknown permutation of wires be $x$. Having chosen a set of connections of wires $C$ at one end, you can then make measurements at the other end, and these measurements $y$ convey information about $x$. How much? And for what set of connections is the information that $y$ conveys about $x$ maximized?

### 10.10 Solutions（习题解答）

#### Solution to exercise 10.4（p.169）

若输入分布是 $\mathbf{p} = (p_0, p_?, p_1)$，

```math
\begin{aligned} P(y = 0 \mid x = 0) &= 1, & P(y = 1 \mid x = 0) &= 0, \\ P(y = 0 \mid x = ?) &= 1/2, & P(y = 1 \mid x = ?) &= 1/2, \\ P(y = 0 \mid x = 1) &= 0, & P(y = 1 \mid x = 1) &= 1, \end{aligned}
```

则 mutual information 是

```math
I(X; Y) = H(Y) - H(Y \mid X) = H_2(p_0 + p_?/2) - p_?. \qquad (10.27)
```

我们可以用两种办法为这个函数画出好的草图：仔细考察函数本身，或者考察几个特例。

为作图方便，我对 $\mathbf{p}$ 采用二维表示，取 $p_0$ 与 $p_1$ 为自变量，于是 $\mathbf{p} = (p_0, p_?, p_1) = (p_0,\ 1 - p_0 - p_1,\ p_1)$。

**By inspection（直接考察）.** 若取 $p^* \equiv p_0 + p_?/2$ 与 $p_?$ 作为两个自由度，mutual information 就变得非常简单：$I(X; Y) = H_2(p^*) - p_?$。再换回 $p_0 = p^* - p_?/2$ 与 $p_1 = 1 - p^* - p_?/2$，就得到下面左图所示的草图。这个函数像一条沿 $p_0$、$p_1$ 增大方向上升的隧道。要得到所需的 $I(X; Y)$ 图，我们必须把这条隧道落在可行概率 simplex（单纯形）之外的部分剥掉；办法是重画这个曲面，只显示 $p_0 > 0$ 且 $p_1 > 0$ 的部分。函数的完整图形见右图。

[Figure：左图是 $(p_0, p_1)$ 平面上 $I(X; Y) = H_2(p_0 + p_?/2) - p_?$ 的曲面草图，两个横轴范围都是 $-0.5$ 到 $1$，纵轴 $-1$ 到 $1$；右图是同一曲面限制在 $p_0, p_1 \in [0,1]$、$p_0 + p_1 \le 1$ 的可行 simplex 内的那一片，纵轴 0 到 1。]

<!-- ===== p186 ===== -->
<span style="color:#7f8c8d">书内 p174 ｜ 10 -- The Noisy-Channel Coding Theorem</span>

**Special cases（特例）.** 在特例 $p_? = 0$ 下，channel 是无噪二进制 channel，$I(X; Y) = H_2(p_0)$。

在特例 $p_0 = p_1$ 下，$H_2(p_0 + p_?/2)$ 这一项等于 1，故 $I(X; Y) = 1 - p_?$。

在特例 $p_0 = 0$ 下，channel 是 error probability 为 0.5 的 Z channel。画这个我们在上一章已经会了（图 9.3）。

[Figure 10.9：ternary confusion channel 的 mutual information 的骨架图。横轴 $p_0$（0 到 1）与 $p_1$（0 到 1），纵轴 $I$（0 到 1）；先在 $p_? = 0$ 的边界上画出 $I = H_2(p_0)$ 的拱形，再在 $p_0 = p_1$ 的对角线上画出 $I = 1 - p_?$ 的直线，两条边界把整个曲面「撑」起来。]

这些特例使我们能够构造出图 10.9 所示的骨架。

#### Solution to exercise 10.5（p.169）

$\mathbf{p}$ 使 $I(X; Y)$ 取最大的充要条件是

```math
\left. \begin{aligned} \frac{\partial I(X;Y)}{\partial p_i} &= \lambda \quad \text{and} \quad p_i > 0 \\ \frac{\partial I(X;Y)}{\partial p_i} &\le \lambda \quad \text{and} \quad p_i = 0 \end{aligned} \right\} \quad \text{for all } i, \qquad (10.28)
```

其中 $\lambda$ 是一个常数，它与 capacity 的关系为 $C = \lambda + \log_2 e$。

这个结果可以用于一个计算导数的计算机程序，让程序中各概率 $p_i$ 按相应导数之差的 proportion（比例）增量或减量。

这个结果对懒惰但善于猜测的人类 capacity 求解者也有用：猜出 optimal input distribution 之后，只需确认式 (10.28) 成立即可。

#### Solution to exercise 10.11（p.171）

我们当然预期存在「非对称、但 optimal input distribution 是均匀分布」的 channel，因为发明一个 channel 时我们有 $I(J - 1)$ 个自由度，而 optimal input distribution 只有 $(I - 1)$ 维；于是，在一个 symmetric channel 周围的 $I(J - 1)$ 维扰动空间中，我们预期存在一个维数为 $I(J - 1) - (I - 1) = I(J - 2) + 1$ 的扰动子空间，使 optimal input distribution 保持不变。

下面是一个显式的例子，有点像 Z channel。

```math
Q = \begin{pmatrix} 0.9585 & 0.0415 & 0.35 & 0.0 \\ 0.0415 & 0.9585 & 0.0 & 0.35 \\ 0 & 0 & 0.65 & 0 \\ 0 & 0 & 0 & 0.65 \end{pmatrix} \qquad (10.29)^\dagger
```

† 说明：上式行列由 PDF 文字层的坐标重建核对（4 行 × 4 列，每行 4 个元素，已逐格对齐）。注意其**列和**均为 1、**行和**分别为 1.35、1.35、0.65、0.65 —— 与本书 §9.6 中 $Q(y \mid x)$ 按行归一的约定不符。唯一与数值自洽的读法是把它按列读作 $Q(y \mid x)$（列 = 输入 $x$，行 = 输出 $y$），即一个 4 输入、4 输出的 channel。此处记号与全书其他矩阵不一致（疑为排版时的转置），读者按列归一理解即可。

#### Solution to exercise 10.13（p.173）

对任何 $N > 2$，这个标号问题只需两趟行程即可解决——跨大西洋各一趟。

用信息论方法处理这个问题的关键一步，是写下一个划分（partition，即把一部分 wire 连接成子集这一组合对象）的 information content。若 $N$ 根 wire 被归成 $g_1$ 个大小为 1 的子集、$g_2$ 个大小为 2 的子集、……，则这样的划分的个数是

```math
\Omega = \frac{N!}{\prod_r (r!)^{g_r}\, g_r!}, \qquad (10.30)
```

而这样一个划分的 information content 就是这个量的对数。在 greedy（贪心）策略中，我们选第一个划分，使这个 information content 最大。

我们可以玩的一个游戏是：把 $g_r$ 当作实数，在约束 $\sum_r g_r r = N$ 之下最大化这个 information content。给该约束引进一个 Lagrange multiplier $\lambda$，则导数为

```math
\frac{\partial}{\partial g_r}\left( \log \Omega + \lambda \sum_r g_r r \right) = -\log r! - \log g_r + \lambda r, \qquad (10.31)
```

<!-- ===== p187 ===== -->
<span style="color:#7f8c8d">书内 p175 ｜ 10.10: Solutions</span>

令其为零，就得到一个相当漂亮的表达式

```math
g_r = \frac{e^{\lambda r}}{r!}; \qquad (10.32)
```

最优的 $g_r$ 正比于一个 Poisson distribution（泊松分布）！把 $g_r$ 代回约束 $\sum_r g_r r = N$，即可解出 Lagrange multiplier，得到隐式方程

```math
N = \mu e^{\mu}, \qquad (10.33)
```

其中 $\mu \equiv e^{\lambda}$ 是 Lagrange multiplier 的一个方便的重新参数化。图 10.10a 给出 $\mu(N)$ 的图形；图 10.10b 给出 $\mu = 2.2$ 时推得的那组非整数赋值 $g_r$，以及与之相近的整数 $g_r = \{1, 2, 2, 1, 1\}$，后者启发我们把第一个划分取为 $(a)(bc)(de)(fgh)(ijk)(lmno)(pqrst)$。这个划分在另一端产生一个随机划分，其 information content 为 $\log \Omega = 40.4$ bits，远多于我们为了推断跨大西洋的 permutation 所需获取的总信息量 $\log 20! \simeq 61$ bits 的一半。[相比之下，若把所有 wire 两两相连，所产生的 information content 只有约 29 bits。] 第二个划分怎么选留给读者。适合采用 Shannon 式的做法：在另一端取一个随机划分，用同一组 $\{g_r\}$；你需要确保两个划分尽可能彼此不同。

[Figure 10.10：用 Lagrange multiplier 近似求解电缆标号问题。(a) 参数 $\mu$ 作为 $N$ 的函数；横轴 $N$ 从 1 到 1000（对数轴），纵轴 $\mu$ 从 0.5 到 5.5，其中 $\mu(20) = 2.2$ 被标出。(b) 函数 $g_r = \mu^r/r!$ 的非整数值用折线表示，横轴 $r$ 从 1 到 10、纵轴 $g$ 从 0 到 2.5；由这些非整数值所启发的整数 $g_r$ 用叉号标出，落在 $g_r = 1, 2, 2, 1, 1$ 五个整数格上。]

若 $N \ne 2, 5, 9$，则这个标号问题有一些特别容易实现的解，称为 Knowlton–Graham partition（Knowlton–Graham 划分）：把 $\{1, \ldots, N\}$ 用两种方式 $A$ 与 $B$ 划分成不相交集合，并满足条件——对每一对 $j, k$，至多有一个元素同时出现在某个基数为 $j$ 的 $A$ 集合与某个基数为 $k$ 的 $B$ 集合中（Graham, 1966; Graham and Knowlton, 1968）。

<!-- ===== p188 ===== -->
<span style="color:#7f8c8d">书内 p176 ｜ About Chapter 11（第 11 章导读页）</span>

#### About Chapter 11（关于第 11 章）

在读第 11 章之前，你应当已经读过第 9 章与第 10 章。你还需要熟悉 Gaussian distribution（高斯分布）。

**One-dimensional Gaussian distribution（一维高斯分布）.** 若随机变量 $y$ 是 Gaussian 的，均值 $\mu$、方差 $\sigma^2$，我们写作

```math
y \sim \text{Normal}(\mu, \sigma^2), \quad \text{or} \quad P(y) = \text{Normal}(y; \mu, \sigma^2), \qquad (11.1)
```

那么 $y$ 的分布是：

```math
P(y \mid \mu, \sigma^2) = \frac{1}{\sqrt{2\pi\sigma^2}} \exp\left[-(y - \mu)^2 / 2\sigma^2\right]. \qquad (11.2)
```

[我对概率密度与概率都用同一个符号 $P$。]

逆方差 $\tau \equiv 1/\sigma^2$ 有时称为该 Gaussian distribution 的 precision（精度）。

**Multi-dimensional Gaussian distribution（多维高斯分布）.** 若 $\mathbf{y} = (y_1, y_2, \ldots, y_N)$ 服从多元 Gaussian 分布，则

```math
P(\mathbf{y} \mid \mathbf{x}, \mathsf{A}) = \frac{1}{Z(\mathsf{A})} \exp\left(-\frac{1}{2}(\mathbf{y} - \mathbf{x})^{\text{T}} \mathsf{A} (\mathbf{y} - \mathbf{x})\right), \qquad (11.3)
```

其中 $\mathbf{x}$ 是该分布的均值，$\mathsf{A}$ 是 variance–covariance matrix（方差–协方差矩阵）之逆，归一化常数为 $Z(\mathsf{A}) = (\det(\mathsf{A}/2\pi))^{-1/2}$。

这个分布具有这样的性质：$y_i$ 的方差 $\Sigma_{ii}$、以及 $y_i$ 与 $y_j$ 的协方差 $\Sigma_{ij}$ 由

```math
\Sigma_{ij} \equiv \mathbb{E}\left[(y_i - \bar{y}_i)(y_j - \bar{y}_j)\right] = \left[\mathsf{A}^{-1}\right]_{ij} \qquad (11.4)
```

给出，其中 $\mathsf{A}^{-1}$ 是矩阵 $\mathsf{A}$ 之逆。

单个分量 $y_i$ 的 marginal distribution $P(y_i)$ 是 Gaussian 的；任何分量子集的联合边缘分布是多元 Gaussian 的；而任何子集在给定另一子集取值下的条件密度，例如 $P(y_i \mid y_j)$，也是 Gaussian 的。

<!-- ===== p189 ===== -->
<span style="color:#7f8c8d">书内 p177 ｜ 第 11 章章首页 ／ 11.1 The Gaussian channel</span>

## 11 Error-Correcting Codes & Real Channels（第 11 章 纠错码与真实信道）

我们已经证明的 noisy-channel coding theorem 表明：对任何含噪 channel，都存在可靠 error-correcting code（纠错码）。本章处理两个问题。

第一，许多实际 channel 的输入与输出是实数而不是离散的。对这些 continuous channel（连续信道），Shannon 能告诉我们什么？数字信号又该怎样映射成模拟波形、以及反过来？

第二，实用的 error-correcting code 是怎样造出来的？相对于 Shannon 所证明的可能性，实践中达到了什么水平？

### 11.1 The Gaussian channel（高斯信道）

最流行的实输入、实输出 channel 模型是 Gaussian channel。

Gaussian channel 有实输入 $x$ 与实输出 $y$。给定 $x$ 时 $y$ 的条件分布是 Gaussian distribution：

```math
P(y \mid x) = \frac{1}{\sqrt{2\pi\sigma^2}} \exp\left[-(y - x)^2 / 2\sigma^2\right]. \qquad (11.5)
```

这个 channel 的输入与输出都是连续的，但在时间上是离散的。下面我们将看到，某些连续时间 channel 与离散时间 Gaussian channel 等价。

这个 channel 有时称为 additive white Gaussian noise (AWGN) channel（加性白高斯噪声信道）。

与离散 channel 一样，我们也将讨论在这个 channel 上能达到多大的无错信息通信率。

#### 从连续时间 channel 引出的动机

考虑一个输入与输出在时间上都连续的物理（比方说电气的）channel。我们送入 $x(t)$，出来的则是 $y(t) = x(t) + n(t)$。

我们的传输是有功率代价的。一段长度为 $T$ 的传输，其平均功率可被约束为：

```math
\int_0^T dt\, [x(t)]^2 / T \le P. \qquad (11.6)
```

收到的 signal 被假定与 $x(t)$ 相差一个 additive noise（加性噪声）$n(t)$（例如 Johnson noise，约翰逊噪声），我们把它建模为白 Gaussian 噪声。这个噪声的大小由 noise spectral density（噪声谱密度）$N_0$ 来量化。

<!-- ===== p190 ===== -->
<span style="color:#7f8c8d">书内 p178 ｜ 11 -- Error-Correcting Codes and Real Channels</span>

这样的 channel 怎样才能用来传递信息？考虑把一个由 $N$ 个实数 $\{x_n\}_{n=1}^{N}$ 组成的集合，用一段时长 $T$ 的 signal 送出去，这段 signal 由 orthonormal basis functions（标准正交基函数）$\varphi_n(t)$ 的加权组合构成，

```math
x(t) = \sum_{n=1}^{N} x_n \varphi_n(t), \qquad (11.7)
```

其中 $\int_0^T dt\, \varphi_n(t)\varphi_m(t) = \delta_{nm}$。接收方于是可以算出这些标量：

```math
y_n \equiv \int_0^T dt\, \varphi_n(t) y(t) = x_n + \int_0^T dt\, \varphi_n(t) n(t) \qquad (11.8)
```

```math
\equiv x_n + n_n \qquad (11.9)
```

对 $n = 1 \ldots N$ 成立。若没有噪声，$y_n$ 就会等于 $x_n$。白 Gaussian 噪声 $n(t)$ 给估计值 $y_n$ 加上一个标量噪声 $n_n$。这个噪声是 Gaussian 的：

```math
n_n \sim \text{Normal}(0, N_0/2), \qquad (11.10)
```

其中 $N_0$ 是上面引入的 spectral density。于是，这样使用的连续 channel 等价于式 (11.5) 所定义的 Gaussian channel。功率约束 $\int_0^T dt\, [x(t)]^2 \le PT$ 定义了 signal 幅度 $x_n$ 上的一个约束，

```math
\sum_n x_n^2 \le PT \quad \Rightarrow \quad \overline{x_n^2} \le \frac{PT}{N}. \qquad (11.11)
```

[Figure 11.1：三个基函数 $\varphi_1(t)$、$\varphi_2(t)$、$\varphi_3(t)$，以及它们的一个加权组合 $x(t) = \sum_{n=1}^{N} x_n \varphi_n(t)$，其中 $x_1 = 0.4$、$x_2 = -0.2$、$x_3 = 0.1$。]

在回到 Gaussian channel 之前，我们把连续 channel 的 bandwidth（带宽，以 Hertz 计）定义为：

```math
W = \frac{N^{\max}}{2T}, \qquad (11.12)
```

其中 $N^{\max}$ 是在长度 $T$ 的区间内能够产生的 orthonormal functions 的最大个数。这个定义可以由「用最高频率为 $W$ 的标准正交余弦与正弦曲线构造一段时长 $T$ 的带限 signal」来理解。orthonormal functions 的个数是 $N^{\max} = 2WT$。这个定义还与 Nyquist sampling theorem（奈奎斯特采样定理）相关：若一段 signal 中出现的最高频率是 $W$，那么该 signal 可以由一串间隔为 Nyquist interval（奈奎斯特间隔）$\Delta t = 1/2W$ 秒的离散采样点上的取值完全确定。

于是，使用一个带宽为 $W$、noise spectral density 为 $N_0$、功率为 $P$ 的实连续 channel，等价于每秒 $N/T = 2W$ 次使用一个噪声水平为 $\sigma^2 = N_0/2$、并受 signal 功率约束 $\overline{x_n^2} \le P/2W$ 的 Gaussian channel。

#### $E_b/N_0$ 的定义

想象 Gaussian channel $y_n = x_n + n_n$ 与某个编码系统一起使用，以每个 channel use $R$ bits 的 rate 传输二进制源 bit。我们怎样比较两个通信率 $R$ 不同、所用功率 $\overline{x_n^2}$ 也不同的编码系统呢？传输的 rate $R$ 大是好事；用的功率小也是好事。

习惯上，我们用「每源 bit 的功率」$E_b = \overline{x_n^2}/R$ 与 noise spectral density $N_0$ 之比，来度量经过 rate 补偿的 signal-to-noise ratio：

```math
E_b/N_0 = \frac{\overline{x_n^2}}{2\sigma^2 R}. \qquad (11.13)
```

$E_b/N_0$ 是无量纲的，但通常用 decibel（分贝）为单位报告；所给的值是 $10\log_{10} E_b/N_0$。$E_b/N_0$ 是用来比较 Gaussian channel 上各种编码方案的措施之一。

<!-- ===== p191 ===== -->
<span style="color:#7f8c8d">书内 p179 ｜ 11.2: Inferring the input to a real channel</span>

### 11.2 Inferring the input to a real channel（推断实信道的输入）

#### 「脉冲的最优检测」

1944 年，Shannon 写了一份备忘录（Shannon, 1993），讨论的问题是：给定两个形状已知、分别用向量 $\mathbf{x}_0$ 与 $\mathbf{x}_1$ 表示的脉冲，其中有一个经过含噪 channel 传了过来，怎样最好地区分它们。这是一个 pattern recognition 问题。这里假定噪声是 Gaussian 的，概率密度为

```math
P(\mathbf{n}) = \left[\det\left(\frac{\mathsf{A}}{2\pi}\right)\right]^{1/2} \exp\left(-\frac{1}{2}\mathbf{n}^{\text{T}}\mathsf{A}\mathbf{n}\right), \qquad (11.14)
```

其中 $\mathsf{A}$ 是噪声的 variance–covariance matrix 之逆，是一个对称正定矩阵。（若 $\mathsf{A}$ 是单位矩阵的倍数 $\mathsf{I}/\sigma^2$，则噪声是「白」的；对更一般的 $\mathsf{A}$，噪声是「有色」的。）

[Figure 11.2：两个脉冲 $\mathbf{x}_0$ 与 $\mathbf{x}_1$，表示为 31 维向量（图中画出它们作为时间的函数），以及其中之一的一个含噪版本 $\mathbf{y}$。]

那么，在源 signal 为 $s$（取 0 或 1）的条件下收到向量 $\mathbf{y}$ 的概率是

```math
P(\mathbf{y} \mid s) = \left[\det\left(\frac{\mathsf{A}}{2\pi}\right)\right]^{1/2} \exp\left(-\frac{1}{2}(\mathbf{y} - \mathbf{x}_s)^{\text{T}}\mathsf{A}(\mathbf{y} - \mathbf{x}_s)\right). \qquad (11.15)
```

optimal detector（最优检测器）基于后验概率比：

```math
\frac{P(s = 1 \mid \mathbf{y})}{P(s = 0 \mid \mathbf{y})} = \frac{P(\mathbf{y} \mid s = 1)}{P(\mathbf{y} \mid s = 0)} \cdot \frac{P(s = 1)}{P(s = 0)} \qquad (11.16)
```

```math
= \exp\left(-\frac{1}{2}(\mathbf{y} - \mathbf{x}_1)^{\text{T}}\mathsf{A}(\mathbf{y} - \mathbf{x}_1) + \frac{1}{2}(\mathbf{y} - \mathbf{x}_0)^{\text{T}}\mathsf{A}(\mathbf{y} - \mathbf{x}_0) + \ln\frac{P(s = 1)}{P(s = 0)}\right) = \exp\left(\mathbf{y}^{\text{T}}\mathsf{A}(\mathbf{x}_1 - \mathbf{x}_0) + \theta\right), \qquad (11.17)
```

其中 $\theta$ 是一个与收到的向量 $\mathbf{y}$ 无关的常数，

```math
\theta = -\frac{1}{2}\mathbf{x}_1^{\text{T}}\mathsf{A}\mathbf{x}_1 + \frac{1}{2}\mathbf{x}_0^{\text{T}}\mathsf{A}\mathbf{x}_0 + \ln\frac{P(s = 1)}{P(s = 0)}. \qquad (11.18)
```

如果检测器必须作决定（即猜 $s = 1$ 或 $s = 0$），那么使 error probability 最小的决定就是猜最可能的那个假设。我们可以用一个判别函数（discriminant function）写出最优决定：

```math
a(\mathbf{y}) \equiv \mathbf{y}^{\text{T}}\mathsf{A}(\mathbf{x}_1 - \mathbf{x}_0) + \theta \qquad (11.19)
```

判据为

```math
\begin{aligned} a(\mathbf{y}) &> 0 \;\to\; \text{guess } s = 1 \\ a(\mathbf{y}) &< 0 \;\to\; \text{guess } s = 0 \\ a(\mathbf{y}) &= 0 \;\to\; \text{guess either.} \end{aligned} \qquad (11.20)
```

注意 $a(\mathbf{y})$ 是收到的向量的线性函数，

```math
a(\mathbf{y}) = \mathbf{w}^{\text{T}}\mathbf{y} + \theta, \qquad (11.21)
```

其中 $\mathbf{w} \equiv \mathsf{A}(\mathbf{x}_1 - \mathbf{x}_0)$。[Figure 11.3：用来区分 $\mathbf{x}_0$ 与 $\mathbf{x}_1$ 的权重向量 $\mathbf{w} \propto \mathbf{x}_1 - \mathbf{x}_0$。]

### 11.3 Capacity of Gaussian channel（Gaussian channel 的 capacity）

到此为止，我们只度量了离散变量的 joint、marginal 与 conditional entropy。为了定义连续变量所传递的信息，我们必须处理两件事——real line 的无限长度，以及实数的无限精度。

<!-- ===== p192 ===== -->
<span style="color:#7f8c8d">书内 p180 ｜ 11 -- Error-Correcting Codes and Real Channels</span>

#### Infinite inputs（无限输入）

在一次 Gaussian channel 的使用中，我们能传递多少信息？如果允许我们把任意实数 $x$ 送进 Gaussian channel，我们就能通过取 $x = d_1 d_2 d_3 \ldots d_N 000 \ldots 000$ 来传递一长串 $N$ 个数字 $d_1 d_2 d_3 \ldots d_N$。仅仅一次传输所传递的无错信息量就可以通过增大 $N$ 而变得任意大，而通信也可以通过增大 $x$ 末尾 0 的个数而变得任意可靠。不过，大输入通常伴随某种功率代价，更不必说接收方可接受的 dynamic range（动态范围）上的实际限制。

因此习惯上对每个输入 $x$ 引进一个 cost function（代价函数）$v(x)$，并把码约束为平均代价 $\bar{v}$ 小于或等于某个最大值。含输入代价函数的 generalized channel coding theorem（广义信道编码定理）是可以证明的——见 McEliece (1977)。结果是得到一个作为所允许代价之函数的 channel capacity $C(\bar{v})$。对 Gaussian channel 我们假定代价

```math
v(x) = x^2 \qquad (11.22)
```

使输入的「平均功率」$\overline{x^2}$ 受到约束。上面我们在实电气 channel 的情形下为这个代价函数给出了动机——物理功耗确实与 $x$ 呈二次关系。约束 $\overline{x^2} = \bar{v}$ 使得我们无法在一次 Gaussian channel 使用中传递无限多的信息。

#### Infinite precision（无限精度）

[Figure 11.4：(a) 一个概率密度 $P(x)$。问题是：我们能定义这个密度的「entropy」吗？(b) 我们可以对一串颗粒度（grain-size）$g$ 递减的概率分布计算 entropy，但这些 entropy 趋于 $\int P(x)\log\frac{1}{P(x)g}dx$，而它与 $g$ 有关：$g$ 每减半，entropy 就上涨一 bit。$\int P(x)\log\frac{1}{P(x)}dx$ 是一个不合法的积分。]

对实变量，人们很自然会想直接把求和换成积分来定义 joint、marginal 与 conditional entropy，但这个操作并不是良定义的。当我们把一个区间细分成越来越小的分段时，离散分布的 entropy 会发散（以颗粒度的对数发散，见图 11.4）。而且，对一个有量纲的量取对数也是不允许的，比如概率密度 $P(x)$（其量纲是 $[x]^{-1}$）。

不过，有一个 information measure 的极限是良态的，那就是 mutual information——而这正是真正要紧的那个量，因为它度量的是一个变量关于另一个变量传递了多少信息。在离散情形，

```math
I(X; Y) = \sum_{x,y} P(x, y) \log \frac{P(x, y)}{P(x)P(y)}. \qquad (11.23)
```

现在，由于 $\log$ 的自变量是同一个空间上两个概率之比，因此让 $P(x, y)$、$P(x)$、$P(y)$ 是概率密度并把求和换成积分是没问题的：

```math
I(X; Y) = \int dx\,dy\, P(x, y) \log \frac{P(x, y)}{P(x)P(y)} \qquad (11.24)
```

```math
= \int dx\,dy\, P(x) P(y \mid x) \log \frac{P(y \mid x)}{P(y)}. \qquad (11.25)
```

现在我们可以对 Gaussian channel 提出这些问题：(a) 在约束 $\overline{x^2} = v$ 下，什么概率分布 $P(x)$ 使 mutual information 最大？(b) 最大的 mutual information 是否仍然像离散 channel 那样，度量为这个实 channel 的最大无错通信率？

<!-- ===== p193 ===== -->
<span style="color:#7f8c8d">书内 p181 ｜ 11.3: Capacity of Gaussian channel</span>

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 11.1 [3, p.189]</span>

Prove that the probability distribution $P(x)$ that maximizes the mutual information (subject to the constraint $\overline{x^2} = v$) is a Gaussian distribution of mean zero and variance $v$.

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 11.2 [2, p.189]（▷ 标记）</span>

Show that the mutual information $I(X; Y)$, in the case of this optimized distribution, is

```math
C = \frac{1}{2} \log\left(1 + \frac{v}{\sigma^2}\right). \qquad (11.26)
```

这是一个重要的结果。我们看到，Gaussian channel 的 capacity 是 signal-to-noise ratio $v/\sigma^2$ 的函数。

#### 在输入为 Gaussian 分布时作推断

若 $P(x) = \text{Normal}(x; 0, v)$ 且 $P(y \mid x) = \text{Normal}(y; x, \sigma^2)$，则 $y$ 的边缘分布是 $P(y) = \text{Normal}(y; 0, v + \sigma^2)$，而在输出为 $y$ 时输入的后验分布是：

```math
P(x \mid y) \propto P(y \mid x) P(x) \qquad (11.27)
```

```math
\propto \exp\left(-(y - x)^2/2\sigma^2\right)\exp\left(-x^2/2v\right) \qquad (11.28)
```

```math
= \text{Normal}\left(x;\ \frac{v}{v + \sigma^2}y,\ \left(\frac{1}{v} + \frac{1}{\sigma^2}\right)^{-1}\right). \qquad (11.29)
```

[从 (11.28) 到 (11.29) 的一步是靠对指数配方（completing the square）完成的。] 这个公式值得仔细研究。后验分布的均值 $\frac{v}{v + \sigma^2}y$ 可以看成两样东西的加权组合：最贴合输出的那个值 $x = y$，以及最贴合先验的那个值 $x = 0$：

```math
\frac{v}{v + \sigma^2}y = \frac{1/\sigma^2}{1/v + 1/\sigma^2}y + \frac{1/v}{1/v + 1/\sigma^2}\cdot 0. \qquad (11.30)
```

权重 $1/\sigma^2$ 与 $1/v$ 正是我们在 (11.28) 中相乘的那两个 Gaussian 的 precision：先验与 likelihood。后验分布的 precision 是这两个 precision 之和。这是一个普遍的性质：只要有两个独立的信息源通过 Gaussian 分布为某个未知变量提供信息，它们的 precision 就相加。[这是那条更著名的关系「独立变量相加时方差相加」的对偶。]

#### Gaussian channel 的 noisy-channel coding theorem

我们已经算出了一个最大的 mutual information。它是否对应着最大可能的无错信息传输速率？证明这一点的一种办法，是定义一串由 Gaussian channel 导出的离散 channel，输入与输出个数递增，并证明这些 channel 的最大 mutual information 趋于所断言的 $C$。离散 channel 的 noisy-channel coding theorem 适用于这每一个导出 channel，于是我们就得到了连续 channel 的一个 coding theorem。另外一种办法是，针对 Gaussian channel 给出一个直觉论证。

<!-- ===== p194 ===== -->
<span style="color:#7f8c8d">书内 p182 ｜ 11 -- Error-Correcting Codes and Real Channels</span>

#### 含噪信道编码定理的几何图景：sphere packing（球堆积）

把一串输入 $x = (x_1, \ldots, x_N)$ 与相应的输出 $y$ 看成 $N$ 维空间中的两个点。当 $N$ 大时，噪声功率极可能（按比例）接近 $N\sigma^2$。因此输出 $y$ 极可能落在以 $x$ 为中心、半径 $\sqrt{N\sigma^2}$ 的球面附近。同样，若原始 signal $x$ 是在平均功率约束 $\overline{x^2} = v$ 之下随机生成的，则 $x$ 很可能落在以原点为中心、半径 $\sqrt{Nv}$ 的球附近；而由于 $y$ 的总平均功率是 $v + \sigma^2$，收到的 signal $y$ 很可能落在以原点为中心、半径 $\sqrt{N(v + \sigma^2)}$ 的球面上。

$N$ 维空间中半径为 $r$ 的球的体积是

```math
V(r, N) = \frac{\pi^{N/2}}{\Gamma(N/2 + 1)} r^N. \qquad (11.31)
```

现在考虑构造一个基于 non-confusable inputs 的通信系统，即各输入所对应的球彼此不发生显著重叠。non-confusable inputs 的最大个数 $S$ 由「可能的 $y$ 所在球的体积」除以「给定 $x$ 时 $y$ 所在球的体积」给出：

```math
S \le \left( \frac{\sqrt{N(v + \sigma^2)}}{\sqrt{N\sigma^2}} \right)^{N} \qquad (11.32)
```

于是 capacity 被界定为：

```math
C = \frac{1}{N}\log M \le \frac{1}{2}\log\left(1 + \frac{v}{\sigma^2}\right). \qquad (11.33)^\dagger
```

† 记号说明：式 (11.33) 里的 $M$ 就是本段上文的 $S$（non-confusable inputs 的最大个数）。原文在同一条推导里先后用 $S$ 与 $M$ 两个字母表示同一个量，属记号不一致；此处照录并标出。

用上一章那种更细致的论证可以确立等号成立。

#### 回到连续 channel

回想：使用一个带宽为 $W$、noise spectral density 为 $N_0$、功率为 $P$ 的实连续 channel，等价于每秒 $N/T = 2W$ 次使用一个 $\sigma^2 = N_0/2$、并受约束 $\overline{x_n^2} \le P/2W$ 的 Gaussian channel。把 Gaussian channel 的 capacity 结果代进去，我们得到连续 channel 的 capacity 为：

```math
C = W \log\left(1 + \frac{P}{N_0 W}\right) \quad \text{bits per second}. \qquad (11.34)
```

这个公式给出了关于实际通信中各种权衡的洞见。想象我们有一个固定的功率约束。要用这份功率，最好的带宽是多少？引进 $W_0 = P/N_0$，即 signal-to-noise ratio 为 1 的那个带宽，则图 11.5 画出 $C/W_0 = (W/W_0)\log(1 + W_0/W)$ 作为 $W/W_0$ 的函数。capacity 增长到渐近值 $W_0\log e$。就固定功率下的 capacity 而言，用大带宽在低 signal-to-noise ratio 下传输，远远优于用窄带宽在高 signal-to-noise ratio 下传输；这就是宽带通信方法（例如 3G 手机里用的「direct sequence spread-spectrum」（直接序列扩频）方案）的一个动机。当然，你并不是一个人在用频谱，你若占用大带宽，你的电磁邻居们可能不会高兴；所以出于社会原因，工程师们常常不得不将就于「高功率、窄带宽」的发射机。

[Figure 11.5：实 channel 的 capacity 与带宽的关系：$C/W_0 = (W/W_0)\log(1 + W_0/W)$ 作为 $W/W_0$ 的函数。横轴带宽（$W/W_0$）从 0 到 6，纵轴 capacity（$C/W_0$）从 0 到 1.4；曲线从 $(0, 1.44)$ 处起始、单调上升并趋于水平渐近线 $1$（以 $e$ 为底时是 $\log e \approx 1.4427$，图中渐近线标为 1）。]

<!-- ===== p195 ===== -->
<span style="color:#7f8c8d">书内 p183 ｜ 11.4: What are the capabilities of practical error-correcting codes?</span>

### 11.4 What are the capabilities of practical error-correcting codes?（实用纠错码能做到什么？）

几乎所有码都是好的，但几乎所有码在实现 encoder 与 decoder 时都需要查表，且表的规模是 blocklength $N$ 的指数级。而 coding theorem 恰恰要求 $N$ 很大。

所谓 practical error-correcting code（实用纠错码），我们指的是能在合理时间内完成编码与解码的码，例如所花时间随 blocklength $N$ 呈 polynomial（多项式）增长——最好是线性增长。

#### Shannon limit 在实践中并未达到

noisy-channel coding theorem 的非构造性证明表明：对任何含噪 channel 都存在好的 block code，而且事实上几乎所有 block code 都是好的。但要写出一个显式而实用的 encoder 与 decoder，使其和 Shannon 所承诺的一样好，仍是一个未解决的问题。

**Very good codes（极好的码）.** 对给定 channel，若一族 block code 在直到该 channel capacity 的任何通信率下都能取得任意小的 error probability，则称它们为该 channel 的「very good」码。

**Good codes（好的码）.** Good codes 是这样一些码族：在直到某个最大速率（可能小于给定 channel 的 capacity）的非零通信率下，都能取得任意小的 error probability。

**Bad codes（坏的码）.** Bad codes 是这样一些码族：它们不能取得任意小的 error probability，或者只能靠把 information rate 降到零才能取得任意小的 error probability。repetition code（重复码）就是 bad code family 的一个例子。（Bad codes 对实用目的未必无用。）

**Practical codes（实用的码）.** Practical codes 是这样一些码族：能在随 blocklength 呈多项式的时间和空间内完成编码与解码。

#### 大多数成熟码都是 linear codes

让我们复习 block code 的定义，然后补充 linear block code 的定义。

channel $Q$ 上的 $(N, K)$ block code 是一列 $S = 2^K$ 个 codeword $\{x(1), x(2), \ldots, x(2^K)\}$，每个长度都是 $N$：$x^{(s)} \in \mathcal{A}_X^N$。待编码的 signal $s$（取自大小为 $2^K$ 的 alphabet）被编码为 $x^{(s)}$。

<span style="color:#00838f">linear $(N, K)$ block code（线性分组码）是这样一种 block code：其 codeword $\{x^{(s)}\}$ 构成 $\mathcal{A}_X^N$ 的一个 $K$ 维子空间。编码操作可以用一个 $N \times K$ 的二进制矩阵 $G^{\text{T}}$ 表示：若待编码的 signal（用二进制记号）是 $\mathbf{s}$（一个长 $K$ bit 的向量），则编码后的 signal 是 $\mathbf{t} = G^{\text{T}}\mathbf{s} \bmod 2$。</span>

<span style="color:#00838f">codeword $\{\mathbf{t}\}$ 可以定义为满足 $H\mathbf{t} = 0 \bmod 2$ 的向量集合，其中 $H$ 是该码的 parity-check matrix（校验矩阵）。</span>

```math
G^{\text{T}} = \begin{pmatrix} 1 & \cdot & \cdot & \cdot \\ \cdot & 1 & \cdot & \cdot \\ \cdot & \cdot & 1 & \cdot \\ \cdot & \cdot & \cdot & 1 \\ 1 & 1 & 1 & \cdot \\ \cdot & 1 & 1 & 1 \\ 1 & \cdot & 1 & 1 \end{pmatrix}
```

例如 §1.2 的 $(7, 4)$ Hamming code 取 $K = 4$ 个 signal bit $\mathbf{s}$，把它们的原样发送出去，随后再发三个 parity-check bit。$N = 7$ 个被发送的符号由 $G^{\text{T}}\mathbf{s} \bmod 2$ 给出。

coding theory（编码理论）诞生于 Hamming 的工作：他发明了一族实用的 error-correcting code，每一个都能在一个长度为 $N$ 的 block 中纠正一个错误，其中 repetition code R3 与 $(7, 4)$ 码是最简单的两个。

<!-- ===== p196 ===== -->
<span style="color:#7f8c8d">书内 p184 ｜ 11 -- Error-Correcting Codes and Real Channels</span>

自那以后，大多数成熟码都是 Hamming 码的推广：Bose–Chaudhury–Hocquenhem codes、Reed–Müller codes、Reed–Solomon codes、Goppa codes，如此等等。

#### Convolutional codes（卷积码）

另一族 linear code 是 convolutional code（卷积码），它不把源数据流分块，而是连续地读入并发送 bit。被发送的 bit 是过去源 bit 的线性函数。通常，产生发送 bit 的规则是把当前源 bit 送入一个长度为 $k$ 的 linear-feedback shift-register（线性反馈移位寄存器），并在每一轮发送该寄存器状态的一个或多个线性函数。由此得到的发送 bit 流，就是源数据流与一个 linear filter（线性滤波器）的卷积。这个滤波器的 impulse-response（冲激响应）可以是有限长或无限长的，取决于反馈移位寄存器的选择。

我们将在第 48 章讨论卷积码。

#### Linear codes 是「好的」吗？

人们可能会问：Shannon limit 在实践中达不到，是因为 linear code 天生不如 random code 好吗？答案是否定的——noisy-channel coding theorem 对 linear code 依然可证，至少对某些 channel 可以（见第 14 章），只不过这些证明和 Shannon 对 random code 的证明一样是非构造性的。

linear code 在编码端容易实现。解码 linear code 是否也容易呢？未必。一般的解码问题（在方程 $G^{\text{T}}\mathbf{s} + \mathbf{n} = \mathbf{r}$ 中求 maximum likelihood 的 $\mathbf{s}$）事实上是 NP-complete 的（Berlekamp et al., 1978）。[NP-complete 问题指的是这样一类计算问题：它们全都同样难，而且人们普遍相信一般情形下求解需要指数级计算机时间。] 所以注意力集中在那些存在快速 decoding algorithm 的码族上。

#### Concatenation（级联）

构造具有实用 decoder 的码的一个技巧是 concatenation（级联）的想法。

一个 encoder–channel–decoder 系统 $C \to Q \to D$ 可以看成定义了一个

```math
C' \to \underbrace{C \to Q \to D}_{Q'} \to D'
```

的 super-channel（超级信道）$Q'$，其 error probability 更小，但错误之间存在复杂的相关性。我们可以为这个 super-channel $Q'$ 造一个 encoder $C'$ 与 decoder $D'$。由外层码 $C'$ 与随后的内层码 $C$ 一起构成的码，称为 concatenated code（级联码）。

有些 concatenated code 利用了 interleaving（交织）的想法。我们把数据按 block 读入，每个 block 的尺寸大于各构成码 $C$ 与 $C'$ 的 blocklength。用码 $C'$ 把一个 block 的数据编码之后，在 block 内部把各 bit 重新排序，使得当这个 block 被送入第二个码 $C$ 时，原本相邻的 bit 彼此被分开。interleaver（交织器）的一个简单例子是 rectangular code（矩形码）或 product code（乘积码）：数据被排成一个 $K_2 \times K_1$ 的 block，先用一个 $(N_1, K_1)$ linear code 横向编码，再用一个 $(N_2, K_2)$ linear code 纵向编码。

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 11.3 [3]（▷ 标记）</span>

Show that either of the two codes can be viewed as the inner code or the outer code.

作为一个例子，图 11.6 展示了一个 product code：我们先用 repetition code R3（也称为 Hamming code $H(3, 1)$）

<!-- ===== p197 ===== -->
<span style="color:#7f8c8d">书内 p185 ｜ 11.4: What are the capabilities of practical error-correcting codes?</span>

[Figure 11.6：一个 product code。(a) 一个串 `1011` 用由两个 Hamming 码（$H(3,1)$ 与 $H(7,4)$）构成的 concatenated code 编码后的矩阵。(b) 一个翻转 5 个 bit 的噪声图案（用 ⋆ 标出被翻转的位置）。(c) 收到的向量。(d) 用横向 $(3,1)$ decoder 解码之后的结果，(e) 随后再用纵向 $(7,4)$ decoder 之后的结果——解码出的向量与原始向量相符。(d′, e′) 若以相反顺序解码，则仍留下三个错误。]

横向编码、再用 $H(7, 4)$ 纵向编码。这个 concatenated code 的 blocklength 是 27。† 每个 codeword 中的源 bit 数是四个，由那个小矩形标出。

† 更正：原文此处写 blocklength $= 27$，与它自身的构造不符。按正文与图 11.6 的实际结构推：$K_1 = 1$（$H(3,1)$ 每次吃 1 个源 bit）、$K_2 = 4$，横向编码得 $4 \times 3 = 12$ 位，再对 3 列各做 $(7,4)$ 纵向编码，得 $3 \times 7 = 21$ 位；图 11.6(a)(c) 的方阵正是 7 行 × 3 列 = 21 格。故 blocklength 应为 **21**，不是 27。此处按数学语义纠正并标 †，不照抄原数。

我们可以用一种（虽非最优但）方便的方式解码：按某种顺序对各个子码分别使用它们各自的 decoder。最合理的做法是先解那个 rate 最低、因而纠错能力最强的码。

图 11.6(c–e) 展示了如下情形：我们收到图 11.6a 的 codeword，但带有一些错误（如图所示 5 个 bit 被翻转），先施加 $H(3, 1)$ 的 decoder，再施加 $H(7, 4)$ 的 decoder。第一个 decoder 纠正了其中三个错误，但在第二行那两个 bit error 处错误地改动了第三位。$(7, 4)$ decoder 随后能把这三个错误全部纠正。

图 11.6(d′–e′) 展示了以相反顺序解这两个码时的情形。在第一、二列各有两个错误，于是 $(7, 4)$ decoder 反而引入了两个额外的错误。它纠正了第三列的那一个错误。$(3, 1)$ decoder 随后清理掉四个错误，但错误地推断出第二位。

#### Interleaving（交织）

interleaving 的动机是：通过把一个码中原本相邻的 bit 分散开，我们就得以忽略内层码所产生的错误之间那些复杂的相关性。也许内层码会把整个 codeword 弄坏；但这个 codeword 是被一次一个 bit 地分散到外层码的若干个 codeword 上去的。于是我们就可以把内层码引入的错误当作独立的来处理。

#### Other channel models（其他信道模型）

除了 binary symmetric channel 与 Gaussian channel，编码理论家心里还装着更复杂的 channel。

**Burst-error channels（突发错误信道）** 是实践中重要的模型。Reed–Solomon codes 用元素个数很大的 Galois field（伽罗瓦域，见附录 C.1；例如 $2^{16}$ 个元素）作为它的输入 alphabet，从而自动获得一定程度的抗 burst-error 能力：即使连续 17 个 bit 被破坏，在 Galois field 表示下也只有 2 个连续符号被破坏。concatenation 与 interleaving 能进一步提供对 burst error 的保护。用在数字光盘上的级联 Reed–Solomon 码能够纠正长度达 4000 bit 的 burst。

<!-- ===== p198 ===== -->
<span style="color:#7f8c8d">书内 p186 ｜ 11 -- Error-Correcting Codes and Real Channels</span>

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 11.4 [2, p.189]（▷ 标记）</span>

The technique of interleaving, which allows bursts of errors to be treated as independent, is widely used, but is theoretically a poor way to protect data against burst errors, in terms of the amount of redundancy required. Explain why interleaving is a poor method, using the following burst-error channel as an example. Time is divided into chunks of length $N = 100$ clock cycles; during each chunk, there is a burst with probability $b = 0.2$; during a burst, the channel is a binary symmetric channel with $f = 0.5$. If there is no burst, the channel is an error-free binary channel. Compute the capacity of this channel and compare it with the maximum communication rate that could conceivably be achieved if one used interleaving and treated the errors as independent.

**Fading channels（衰落信道）** 是除出现时间以外与 Gaussian channel 一样的实 channel：其接收功率被假定随时间变化。移动中的手机是一个重要例子。入射的无线电信号会被附近物体反射，从而形成干涉图案，手机收到的 signal 强度随其位置变化。当手机天线移动过与无线电信号波长相当的距离（几厘米）时，接收功率很容易变化 10 decibel（十倍）。

### 11.5 The state of the art（技术水平现状）

在 Gaussian channel 上通信，已知最好的码是哪些？所有实用码都是 linear code，并且要么基于 convolutional code，要么基于 block code。

#### Convolutional codes，以及基于它们的码

**Textbook convolutional codes（教科书式卷积码）.** 卫星通信的「事实标准」纠错码是一个 constraint length（约束长度）为 7 的 convolutional code。卷积码在第 48 章讨论。

**Concatenated convolutional codes（级联卷积码）.** 上述卷积码可以作为某个 concatenated code 的内层码，其外层码是一个使用八 bit 符号的 Reed–Solomon code。这个码曾用于深空通信系统，例如 Voyager 探测器。关于 Reed–Solomon code 的进一步阅读，见 Lin and Costello (1983)。

**The code for Galileo（Galileo 任务用的码）.** 一个格式相同、但卷积码的 constraint length 更长（15）、Reed–Solomon 码也更大的码由 Jet Propulsion Laboratory 开发（Swanson, 1988）。这个码的细节在 JPL 之外没有发表，解码只能用装满一屋子专用硬件的设备完成。1992 年，这是已知最好的 rate 1/4 的码。

**Turbo codes（Turbo 码）.** 1993 年，Berrou、Glavieux 与 Thitimajshima 报告了关于 turbo code 的工作。turbo code 的 encoder 基于两个卷积码的 encoder。源 bit 被分别送入两个 encoder，送入其中一路时源 bit 的次序被随机置换（permutation），然后把每个构成码产生的 parity bit 全部发送出去。解码算法则是迭代式地做：用每个构成码的标准 decoding algorithm 解它，然后把输出

[Figure 11.7：turbo code 的 encoder。每个方框 $C_1$、$C_2$ 内是一个 convolutional code。源 bit 在被送入 $C_2$ 之前用一个 permutation $\pi$ 重新排序。被发送的 codeword 由两个卷积码的输出 concatenation 或 interleave 而成。这个随机 permutation 在码的设计阶段选定，此后固定不变。]

<!-- ===== p199 ===== -->
<span style="color:#7f8c8d">书内 p187 ｜ 11.6: Summary</span>

作为另一个 decoder 的输入。这个解码算法是名为 sum–product algorithm（和积算法）的 message-passing algorithm（消息传递算法）的一个实例。

turbo code 在第 48 章讨论，message passing 在第 16、17、25、26 章讨论。

#### Block codes

**Gallager's low-density parity-check codes（Gallager 的低密度校验码）.** 已知在 Gaussian channel 上最好的 block code 是由 Gallager 在 1962 年发明的，但随即被编码理论界大多数人遗忘。它们在 1995 年被重新发现，并被证明具有出色的理论与实用性质。与 turbo code 一样，它们用 message-passing 算法解码。

[Figure 11.8：一个低密度 parity-check matrix 及其对应图（Tanner 图），属于一个 rate-1/4、blocklength $N = 16$、约束数 $M = 12$ 的低密度 parity-check code。每个白圈代表一个被发送的 bit。每个 bit 参与 $j = 3$ 个约束，约束用方框表示。每个约束强制它所连接的 $k = 4$ 个 bit 之和为偶数。这个码是一个 $(16, 4)$ 码。当 blocklength 增大到 $N \simeq 10\,000$ 时，可获得卓越的性能。]

我们将在第 47 章讨论这些漂亮而简单的码。

上述各种码在 Gaussian channel 上的性能比较见 p.568 的图 47.17。

### 11.6 Summary（本章小结）

random code 是好的，但它们需要指数级的资源来编码和解码。

非随机的码大多不如 random code 那样好。对一个非随机的码，编码也许容易，但即便是定义很简单的 linear code，解码问题依然非常困难。

最好的实用码 (a) 采用非常大的 block size；(b) 基于半随机的码构造；(c) 利用基于概率的解码算法。

### 11.7 Nonlinear codes（非线性码）

实际使用的大多数码是线性的，但并非全部。数字音轨是以二进制图案的形式编码到电影胶片上的。影响胶片的可能错误涉及灰尘与划痕，前者产生大量 1，后者产生大量 0。我们希望没有任何 codeword 看起来像全 1 或全 0，这样才容易检测出由灰尘与划痕引起的错误。数字影院音响系统所使用的一种码，是一个非线性的 $(8, 6)$ 码，由 $\binom{8}{4}$ 个权为 4 的二进制图案中的 64 个构成。

### 11.8 Errors other than noise（噪声之外的错误）

接收方不确定性的另一个来源，是关于所发送 signal $x(t)$ 的时序的不确定性。在通常的编码理论与信息论中，发送方的时间 $t$ 与接收方的时间 $u$ 被假定为完全同步。但如果接收方收到一个 signal $y(u)$，其中接收方的时间 $u$ 是发送方时间 $t$ 的一个不完美已知的函数 $u(t)$，那么这个 channel 用于通信的 capacity 就会降低。与我们到此为止讨论的同步 channel 相比，这类 channel 的理论是不完整的。甚至连带同步错误的 channel 的 capacity 都还不知道（Levenshtein, 1966; Ferreira et al., 1997）；在带同步错误的 channel 上可靠通信的码仍是一个活跃的研究领域（Davey and MacKay, 2001）。

<!-- ===== p200 ===== -->
<span style="color:#7f8c8d">书内 p188 ｜ 11 -- Error-Correcting Codes and Real Channels</span>

#### Further reading（进一步阅读）

关于 spread-spectrum 方法历史的综述，见 Scholtz (1982)。

### 11.9 Exercises（习题）

#### The Gaussian channel（Gaussian channel 相关）

##### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 11.5 [2, p.190]（▷ 标记）</span>

Consider a Gaussian channel with a real input $x$, and signal to noise ratio $v/\sigma^2$.

(a) What is its capacity $C$?

(b) If the input is constrained to be binary, $x \in \{\pm\sqrt{v}\}$, what is the capacity $C'$ of this constrained channel?

(c) If in addition the output of the channel is thresholded using the mapping

```math
y \to y' = \begin{cases} 1 & y > 0 \\ 0 & y \le 0, \end{cases} \qquad (11.35)
```

what is the capacity $C''$ of the resulting channel?

(d) Plot the three capacities above as a function of $v/\sigma^2$ from 0.1 to 2. [You'll need to do a numerical integral to evaluate $C'$.]

##### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 11.6 [3]（▷ 标记）</span>

For large integers $K$ and $N$, what fraction of all binary error-correcting codes of length $N$ and rate $R = K/N$ are linear codes? [The answer will depend on whether you choose to define the code to be an ordered list of $2^K$ codewords, that is, a mapping from $s \in \{1, 2, \ldots, 2^K\}$ to $x^{(s)}$, or to define the code to be an unordered list, so that two codes consisting of the same codewords are identical. Use the latter definition: a code is a set of codewords; how the encoder operates is not part of the definition of the code.]

#### Erasure channels（擦除信道相关）

##### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 11.7 [4]（▷ 标记）</span>

Design a code for the binary erasure channel, and a decoding algorithm, and evaluate their probability of error. [The design of good codes for erasure channels is an active research area (Spielman, 1996; Byers et al., 1998); see also Chapter 50.]

##### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 11.8 [5]（▷ 标记）</span>

Design a code for the $q$-ary erasure channel, whose input $x$ is drawn from $0, 1, 2, 3, \ldots, (q-1)$, and whose output $y$ is equal to $x$ with probability $(1-f)$ and equal to $?$ otherwise. [This erasure channel is a good model for packets transmitted over the internet, which are either received reliably or are lost.]

##### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 11.9 [3, p.190]</span>

How do redundant arrays of independent disks (RAID) work? These are information storage systems consisting of about ten disk drives, of which any two or three can be disabled and the others are able to still able to reconstruct any requested file. What codes are used, and how far are these systems from the Shannon limit for the problem they are solving? How would you design a better RAID system? Some information is provided in the solution section. See http://www.acnc.com/raid2.html; see also Chapter 50.

> <span style="color:#7f8c8d">原书页边注（关于 RAID 的缩写）：有些人说 RAID 代表「redundant array of inexpensive disks」（廉价磁盘冗余阵列），但我觉得这种说法很傻——即使磁盘很贵，RAID 依然是个好主意！</span>

[译注] <span style="color:#1e8449">**从「球堆积」到 5G：capacity 公式 $C = \frac{1}{2}\log(1 + v/\sigma^2)$ 的承重位置，以及为什么 $E_b/N_0 = -1.59$ dB 是工程界的宪法线。**

先看机制。§11.3 得到 $C = \frac{1}{2}\log_2(1 + v/\sigma^2)$ bits per channel use（PDF p193，式 11.26），§11.4 又把它翻译成带宽形式 $C = W\log_2(1 + P/N_0W)$（式 11.34）。抽掉这个结果，整个数字通信工程会崩在哪？会崩在**「给定功率和带宽，究竟能跑多快」这件事上失去硬上界**。具体地说，调制方式（QAM 星座有多大）、编码码率（rate 1/2 还是 8/9）、天线数量（MIMO 几层）、乃至频段拍卖的每 MHz 定价，都是拿这条曲线当标尺的：任何方案如果报告的点落在曲线之上，只可能是算错了或者测错了。这个公式不是「参考」，它是**测量坐标系本身**。

第二个更锋利的东西藏在 $E_b/N_0$ 里。由 $C = \frac{1}{2}\log_2(1 + v/\sigma^2)$ 与 $E_b/N_0 = v/(2\sigma^2 R)$（式 11.13）联立，在 $R \to C$（即信道被用到极限、误码率趋零）时解出 $E_b/N_0 \ge \frac{2^C - 1}{C}\cdot\frac{1}{2}$，令 $C \to 0$ 取极限得 $\lim = \ln 2 = 0.693$，换成分贝是 $10\log_{10}(0.693) = -1.59$ dB。这条 $-1.59$ dB 就是著名的 Shannon limit（香农极限）：**任何在 AWGN 信道上以任意低误码率传输的方案，其每信息 bit 的能量都不可能低于这个值**。它是一条真正的下界，不受编码技术进步的侵蚀——六十年来所有码的进展都只是在无限逼近它，而没有越过它。你可以这样检验这条线的现实重量：LTE/5G 的链路自适应算法里，MCS（modulation and coding scheme）表的每一行都对应一个「达到某个 $E_b/N_0$ 时需要多低的码率才不掉话」的阈值，而表格的下端就是逼近 $-1.59$ dB 的窄带极限；卫星链路的 link budget 计算同样是先把 $E_b/N_0$ 预算出来，再除以 $-1.59$ dB 得到「理论上还剩多少 dB 的编码增益可挖」。

再看可点开的落点。书本落点：§11.3（PDF p193，式 11.26 与 11.28-11.30 的 Gaussian 后验）与 §11.4 的几何证明（PDF p194，式 11.31-11.33 的球体积相除）；$E_b/N_0$ 的定义在 PDF p190（式 11.13，含页边注「$E_b/N_0$ 无量纲，但通常用 $10\log_{10}$ 的分贝报告」）；性能对比图在 p.568 的 Figure 47.17（各实用码相对 Shannon limit 的位置，是全书最实用的一张图）。上游落点：第 8 章 differential entropy（微分熵）——$C = \frac{1}{2}\log(1+v/\sigma^2)$ 本质是「Gaussian 在给定方差下微分熵最大」这一事实的推论（MacKay 用 Exercise 11.1 让你自己证），挂到 6.041 概率里的「Gaussian 是熵最大的连续分布」，以及 Strang 线代里的正定矩阵与二次型（式 11.14 的 $\mathsf{A}$ 是精度矩阵，$\det \mathsf{A}$ 出现在归一化常数里，这正是多元 Gaussian 的概率密度公式）。平行落点：球堆积论证（式 11.32）与 6.046J 里「高维球的体积几乎全集中在一层薄壳上」同构——把「球体积之比的 $N$ 次方开根」读成「每个维度上信噪比贡献一个因子」，就能看出为什么 capacity 与维数成线性、而不是指数。实现落点：`ITILA` 官方源码包里的 `gauss.m`、`capacity_of_gaussian_channel.m` 做数值验证；真实系统里 LDPC 码的 Tanner 图与 sum-product 解码在 MacKay 的 `ldpc` 源码包（作者主页提供，`decode.c` / `mod2dense.c`）里可读——那正是他 1995 年后推动 LDPC 复兴时写的代码。前沿落点：turbo code（Berrou, Glaviceux & Thitimajshima, 1993, ICC 会议论文）与 LDPC 的稀疏图构造；Polar code（Arıkan, 2008, arXiv:0807.3917）是第一个被证明**构造性**达到 capacity 且 $O(N\log N)$ 可译的码族，2016 年进入 5G eMBB 控制信道标准；在有限码长 $N$ 下的可达界（finite blocklength，Polyanskiy–Poor–Verdú 2010, arXiv:0712.0146）是目前 5G URLLC 场景真正在用的理论工具，因为 URLLC 要求 $N$ 只有几百、延迟 1 ms，渐近的 Shannon limit 根本不够紧。

最后不替原文圆场。原文 §11.4 说「几乎所有码都是好的，但几乎所有码实现需要 $N$ 的指数级查表」，紧接着 §11.5 又列出 LDPC 与 turbo 这些「好的且实用的」码——这不是矛盾，但 MacKay 没有把逻辑缝合点讲明：随机码「好」的证明用的是 average over codes，而实用解码器能工作靠的是**稀疏图上的局部 message passing 恰好收敛**，这两者之间没有一般性的定理搭桥（LDPC 的良好性能至今仍主要靠 density evolution 与实测，而非严格证明）。读者很容易误以为「LDPC 就是那个 random code 的实现」。这一点原文没有提醒，我把话挑明。</span>

---

<span style="color:#7f8c8d">本文件覆盖 PDF p181-p200 = 书内 p169-p188。第 11 章续于下一块（PDF p201 起，书内 p189 起，为 11.9 习题解答与第 12 章）。</span>
