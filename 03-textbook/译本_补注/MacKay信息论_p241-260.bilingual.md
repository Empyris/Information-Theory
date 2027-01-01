# MacKay《Information Theory, Inference, and Learning Algorithms》双语精译 · PDF p241–260

> **源书**：David J.C. MacKay, *Information Theory, Inference, and Learning Algorithms*, Cambridge University Press, 2003。
> **源文件**：`源料-教材/Cover信息论/Cover信息论_p241-260.pdf`（目录名 "Cover信息论" 是历史误标，实际是 MacKay，**不是 Cover & Thomas**）。
> **页码映射**：**书内页码 = PDF 页码 − 12**。本文件内所有 `<!-- ===== pXXX ===== -->` 页标记一律用 **PDF 页码**；正文里引用书内页码时写作「书内 p229」。
> **本块实际覆盖（以 PDF 文字层为准，不按章节标题硬套）**：
> - PDF p241–244 = 书内 p229–232：**第 14 章 Very Good Linear Codes Exist 全章**（§14.1 信源/信道定理同时证明、§14.2 线性 hash 码压缩、Notes）
> - PDF p245–252 = 书内 p233–240：**第 15 章 Further Exercises on Information Theory**（纯习题章，Exercise 15.1–15.21 + 15.12 解答）
> - PDF p253–259 = 书内 p241–247：**第 16 章 Message Passing**（§16.1 Counting、§16.2 Path-counting、§16.3 最低代价路径、§16.4 小结、§16.5 习题、§16.6 解答）
> - PDF p260 = 书内 p248：**第 17 章 Communication over Constrained Noiseless Channels 开头**（§17.1 三个约束二元信道例子）
> **术语约定**：首次出现写 `English（中文）`，之后只用 English 原词。习题题干保留英文原文并标 `[exercise]`，每题附一行中文话题摘要。
> **译注约定**：自写内容一律 `**[译注]**` + 绿色 `<span style="color:#1e8449;">`，与原书自身的 remark / theorem 配色严格区分。

<!-- ===== p241 ===== -->

## 第 14 章 Very Good Linear Codes Exist（存在极好的线性码）

本章我们用**一次计算**同时证明 binary symmetric channel（二元对称信道）的 source coding theorem（信源编码定理）与 noisy-channel coding theorem（信道编码定理）。

顺带说一句：这个证明对远比 binary symmetric channel 更一般的 channel model 也成立，不限于二元对称信道。例如它可以改造到输出非二元的情形、time-varying（时变）的情形，以及有 memory（记忆）的情形，只要这些 channel 的输入是二元、并且满足某种对称性，参见 §10.6。

### 14.1 A simultaneous proof of the source coding and noisy-channel coding theorems（信源编码定理与信道编码定理的同时证明）

我们考虑一个线性纠错码，它由二元 parity-check matrix（校验矩阵）$H$ 定义。该矩阵有 $M$ 行、$N$ 列。证明的后面我们会让 $N$ 与 $M$ 一起增大，并保持 $M \propto N$。这个码的 rate（码率）满足

```math
R \ \ge\ 1 - \frac{M}{N}. \qquad (14.1)
```

如果 $H$ 的所有行都 linear independent（线性无关），则上式取等号，$R = 1 - M/N$。下文中我们假定等号成立。性急的读者可以自己算出随机二元矩阵 $H$ 的 expected rank（期望秩，它非常接近 $M$），并考察差值 $M - \mathrm{rank}$ 对证明其余部分的影响（影响可以忽略）。

选出一个 codeword（码字）$t$，它满足

```math
Ht = 0 \bmod 2, \qquad (14.2)
```

binary symmetric channel 再叠上 noise（噪声）$x$，得到接收信号

```math
r = t + x \bmod 2. \qquad (14.3)
```

> 本节中 $x$ 一律指 channel 叠加的 noise，**不是** channel 的输入。

receiver（接收端）的目标是用 syndrome-decoding（伴随式译码）的思路，从 $r$ 同时推断 $t$ 与 $x$。syndrome decoding 最早在 §1.2（书内 p10–11）引入。receiver 计算 syndrome（伴随式）

```math
z = Hr \bmod 2 = Ht + Hx \bmod 2 = Hx \bmod 2. \qquad (14.4)
```

syndrome 只取决于 noise $x$，于是 decoding problem（译码问题）变成：找出满足下式的最可能的 $x$，

```math
Hx = z \bmod 2. \qquad (14.5)
```

<!-- ===== p242 ===== -->

这个对 noise vector（噪声向量）的最佳估计 $\hat{x}$，随后从 $r$ 里减掉，就得到对 $t$ 的最佳猜测。我们要证明的是：只要 $R \lt 1 - H(X) = 1 - H_2(f)$，其中 $f$ 是 binary symmetric channel 的 flip probability（翻转概率），那么对随机 $H$ 而言，这个 syndrome-decoding 问题的最优 decoder（译码器）的 error probability（错误概率）随 $N$ 增大而趋于零。

<span style="color:#1e8449;">**[译注]**</span> **一次典型性论证能同时给出两个定理，是因为 §14.1 先把「纠错」归约成了「估计噪声」——剩下的是两个 $2^{NH}$ 相除**

关键一步是式 (14.4)：syndrome $z=Hr=Hx$ **只依赖噪声**，与发出的码字无关。于是译码问题从「从 $r$ 猜 $t$」变成「从 $z$ 猜 $x$」，而这件事两侧都已有计数：① 噪声串 $x$ 是 $N$ 长的二值序列，其典型集大小是 $2^{NH(X)}$（这是第 4 章信源侧的计数）；② 码本由随机 $H$ 定义，满足 $Hx=z$ 的解的期望个数是 $2^{N-K}$（这是第 10 章信道侧的计数）。两数一除得 $2^{N-K}\cdot 2^{-NH(X)}\ll1$，即 $R=K/N<1-H_2(f)$。抽掉这次归约，你就得分别写第 4 章与第 10 章两套证明，看不出**压缩与纠错是同一条不等式的两个方向**：压缩问"典型集多大"，纠错问"典型集之间会不会重叠"。

边界也得说清，别把这当成完整答案：证明只对随机 $H$ 且 $\operatorname{rank}H\approx M$ 成立，只给**存在性**（好码本以高概率存在），不给出可线性时间译码的构造。这正是 §16 还要讲 message passing 的原因——把"存在"变成"可算"，中间隔着 60 年（LDPC 1963 被遗忘、1995 重发现）。

挂载：6.042J 的计数与期望线性（这里不需要独立性，正是 union bound 的用法）；与本书 §10.5 的 Fano converse 互补：那条证明「$R>C$ 不可能」，这条证明「$R<C$ 可行且不必用两套工具」。

坐标：§14.1（原书 p.233–237，PDF p.245–249），式 (14.1)–(14.5)；§13.5 的 $\langle A(w)\rangle$ 与 §13.9 的 union bound 是它的两块砖。

我们通过研究一个**次优**策略来证明这一结果。最优 decoder 与这个 typical-set decoder（典型集译码器）都不容易实现，但 typical-set decoder 更容易分析。

typical-set decoder 检查 noise vector 的 typical set（典型集）$T$，即那些满足 $\log 1/P(x') \simeq N H(X)$ 的 noise vector $x'$ 组成的集合，然后逐一看是否有某个 typical vector $x'$ 满足观测到的 syndrome

```math
Hx' = z. \qquad (14.6)
```

若恰好有一个 typical vector 满足它，typical set decoder 就报告该向量为假设的 noise vector。若没有任何 typical vector 匹配观测到的 syndrome，或者多于一个匹配，则 typical set decoder 报告出现 error（错误）。

> 我们会省略那些让 typical-set 定义变得严格的 $\epsilon$ 与 $\beta$。有兴趣的读者请回到 §4.4，把这些细节补进本证明。

给定矩阵 $H$，typical-set decoder 的错误概率可写成两项之和

```math
P_{\mathrm{TS}\,|\,H} = P^{(\mathrm{I})} + P^{(\mathrm{II})}_{\mathrm{TS}\,|\,H}, \qquad (14.7)
```

其中 $P^{(\mathrm{I})}$ 是「真实 noise vector $x$ 本身并非 typical」的概率，$P^{(\mathrm{II})}_{\mathrm{TS}\,|\,H}$ 是「真实 $x$ 是 typical，但至少还有另一个 typical vector 与它撞在同一个 syndrome 上」的概率。第一项随 $N$ 增大而消失，这是我们在第 4 章初次研究 typical set 时已经证明过的。我们把注意力放在第二项上。

复述一下：想象真实的 noise vector 是 $x$；若存在某个不同于 $x$ 的 typical noise vector $x'$ 满足 $H(x' - x) = 0$，我们就出错。为此使用 truth function（真值函数）

```math
\big[H(x' - x) = 0\big], \qquad (14.8)
```

当命题 $H(x' - x) = 0$ 为真时它取值一，否则取值零。

于是对给定的 noise $x$，我们可以给出 type II 错误个数的一个上界：

```math
[\text{给定 } x \text{ 与 } H \text{ 时的错误个数}] \ \le\ \sum_{\substack{x':\, x' \in T \\ x' \ne x}} \big[H(x' - x) = 0\big]. \qquad (14.9)
```

真实的错误个数要么是零要么是一；而右边求和式在某些情况下会超过一，那些情况是有多个 typical noise vector 共享同一个 syndrome。

> 式 (14.9) 就是一个 union bound（并集界）。

现在对 $x$ 取平均，写出 type-II 错误的概率：

```math
P^{(\mathrm{II})}_{\mathrm{TS}\,|\,H} \ \le\ \sum_{x \in T} P(x) \sum_{\substack{x':\, x' \in T \\ x' \ne x}} \big[H(x' - x) = 0\big]. \qquad (14.10)
```

接着，我们对所有线性码取平均——也就是对 $H$ 取平均。只要证明平均的 type-II 错误概率趋于零，就证明了**存在**错误概率趋于零的线性码；事实上还证明了几乎所有线性码都极好。

我们把对全体二元矩阵 $H$ 的平均记作 $\langle\dots\rangle_H$。平均的 type-II 错误概率是

```math
\bar{P}^{(\mathrm{II})}_{\mathrm{TS}} = \sum_{H} P(H) P^{(\mathrm{II})}_{\mathrm{TS}\,|\,H} = \big\langle P^{(\mathrm{II})}_{\mathrm{TS}\,|\,H} \big\rangle_H \qquad (14.11)
```

<!-- ===== p243 ===== -->

```math
= \Bigg\langle \sum_{x \in T} P(x) \sum_{\substack{x':\, x' \in T \\ x' \ne x}} \big[H(x' - x) = 0\big] \Bigg\rangle_H \qquad (14.12)
```

```math
= \sum_{x \in T} P(x) \sum_{\substack{x':\, x' \in T \\ x' \ne x}} \Big\langle \big[H(x' - x) = 0\big] \Big\rangle_H. \qquad (14.13)
```

注意量 $\big\langle \big[H(x' - x) = 0\big] \big\rangle_H$ 我们在计算随机线性码的 expected weight enumerator function（期望重量枚举函数）时就碰到过（§13.5）：对任意非零二元向量 $v$，对所有矩阵 $H$ 取平均后 $Hv = 0$ 的概率是 $2^{-M}$。因此

```math
\bar{P}^{(\mathrm{II})}_{\mathrm{TS}} = \left( \sum_{x \in T} P(x) \right) (|T| - 1)\, 2^{-M} \qquad (14.14)
```

```math
\le\ |T|\, 2^{-M}, \qquad (14.15)
```

其中 $|T|$ 表示 typical set 的大小。回想第 4 章的结论：typical set 里大约有 $2^{N H(X)}$ 个 noise vector。所以

```math
\bar{P}^{(\mathrm{II})}_{\mathrm{TS}} \ \le\ 2^{N H(X)} 2^{-M}. \qquad (14.16)
```

这个错误概率上界随 $N$ 增大要么趋于零要么指数增长（记住 $N$ 增大时我们保持 $M$ 与 $N$ 成正比）。它趋于零的条件是

```math
H(X) \lt M/N. \qquad (14.17)
```

代入 $R = 1 - M/N$，我们就这样证明了 binary symmetric channel 的 noisy-channel coding theorem：**任何满足下式的 rate，都存在极好的线性码**

```math
R \lt 1 - H(X), \qquad (14.18)
```

其中 $H(X)$ 是 channel noise 的 per bit entropy（每比特熵）。

<span style="color:#2471a3;">**Exercise 14.1.**</span> `[exercise]` *Redo the proof for a more general channel.*

> 中文话题：把上述「典型集 + union bound + 对 $H$ 取平均」的论证推广到一般信道——关键是找什么量的期望值对应 $2^{-M}$。

### 14.2 Data compression by linear hash codes（用线性 hash 码做数据压缩）

刚才玩的这局 decoding 游戏，也可以换个视角看成 uncompresssion（解压缩）游戏。世界按源 $P(x)$ 产生一个二元 noise vector $x$。这个 noise 有 redundancy（冗余，只要 flip probability 不等于 0.5）。我们用一个 linear compressor（线性压缩器）压它：把 $N$ 比特输入 $x$（即 noise）映射到 $M$ 比特输出 $z$（即 syndrome）。我们的 uncompresssion 任务就是从输出 $z$ 恢复输入 $x$。压缩器的 rate 是

```math
R_{\mathrm{compressor}} \equiv M/N. \qquad (14.19)
```

> 在这里的 rate 定义中，我们不管「线性冗余」这种可能性。

我们刚得到的结果是：只要 $H(X) \lt M/N$，对几乎任何 $H$，decoding 问题都能以趋于零的错误概率解出。这个结果立刻证明了 source coding theorem（信源编码定理）：

<span style="color:#00838f;">**定理（线性压缩的存在性）**：给定熵为 $H(X)$ 的二元源 $X$ 与所要求的压缩 rate $R \gt H(X)$，存在一个线性压缩器 $x \to z = Hx \bmod 2$，其 rate $M/N$ 恰等于所要求的 $R$，并存在配套的解压器，使得压缩几乎无损。</span>

这个定理不仅对 independent identically distributed（独立同分布）符号的源成立，也对任何能定义 typical set 的源成立：例如有 memory 的源、time-varying 的源；唯一要求是源是 ergodic（遍历的）。

<!-- ===== p244 ===== -->

### Notes（注释）

这个证明「码是好的」的方法，可以推广到其他线性码，例如 low-density parity-check codes（低密度校验码，MacKay, 1999b；Aji et al., 2000）。对每个码，我们只需要一个对它 expected weight enumerator function 的近似。

> <span style="color:#1e8449;">**[译注]** 这一节值得当作「一个计算、两个定理」的模板记住。式 (14.16) 的 $2^{NH(X)}2^{-M}$ 里，$NH(X)$ 是典型噪声集的规模，$2^{M}$ 是 syndrome 空间的大小：两者之比 $2^{N(H(X)-M/N)}$ 就是「随机噪声撞进同一个 syndrome 的期望次数」。把它翻过来读，同一个比值又变成「压缩后残留的不确定性」。抽掉这个「$|T|\,2^{-M}$」的量，你会崩在两处：其一，noisy-channel coding theorem 只剩下 Shannnel 的随机编码存在性证明，拿不到「线性码也行」这个更强的结论；其二，$R \gt H(X)$ 的线性压缩器无法构造性论证，只能退回枚举典型集的非构造证明。用 §13.5 的 $\langle A(w)\rangle = \binom{N}{w}2^{-M}$ 复算一遍同一件事：$w$ 取典型噪声重量 $w = fN$ 时 $\log_2\langle A(w)\rangle \approx N[H_2(f) - M/N]$，指数为负即 (14.17)。落点：本书 §13.5、§4.4；6.042J 的 Linearity of expectation 与 Union bound 两节。</span>

<!-- ===== p245 ===== -->

## 第 15 章 Further Exercises on Information Theory（信息论进阶习题）

本章最激动人心的习题——它们会把你带到信息论的更深处——放在本章靠后的位置。

### Refresher exercises on source coding and noisy channels（信源编码与噪声信道的复习题）

<span style="color:#2471a3;">**Exercise 15.1.**</span> `[exercise]` *Let $X$ be an ensemble with $\mathcal{A}_X = \{0, 1\}$ and $P_X = \{0.995, 0.005\}$. Consider source coding using the block coding of $X^{100}$ where every $x \in X^{100}$ containing 3 or fewer 1s is assigned a distinct codeword, while the other $x$s are ignored. (a) If the assigned codewords are all of the same length, find the minimum length required to provide the above set with distinct codewords. (b) Calculate the probability of getting an $x$ that will be ignored.*

> 中文话题：稀有小概率符号的块编码——数一数「含不超过 3 个 1」的 100 位串有多少个，取定长码需要多少位；再算被忽略（不编码）的概率，即 $\sum_{n \ge 4} \binom{100}{n} 0.005^n 0.995^{100-n}$。

<span style="color:#2471a3;">**Exercise 15.2.**</span> `[exercise]` *Let $X$ be an ensemble with $P_X = \{0.1, 0.2, 0.3, 0.4\}$. The ensemble is encoded using the symbol code $C = \{0001, 001, 01, 1\}$. Consider the codeword corresponding to $x \in X^N$, where $N$ is large. (a) Compute the entropy of the fourth bit of transmission. (b) Compute the conditional entropy of the fourth bit given the third bit. (c) Estimate the entropy of the hundredth bit. (d) Estimate the conditional entropy of the hundredth bit given the ninety-ninth bit.*

> 中文话题：非前缀等长化后的比特流统计——前几个比特受码字边界影响，熵不等于 1；到第一百个比特时已进入「典型稳态」，$H$ 与 $H(\text{bit}_n \mid \text{bit}_{n-1})$ 都趋近信道/源的极限值。

<span style="color:#2471a3;">**Exercise 15.3.**</span> `[exercise]` *Two fair dice are rolled by Alice and the sum is recorded. Bob's task is to ask a sequence of questions with yes/no answers to find out this number. Devise in detail a strategy that achieves the minimum possible average number of questions.*

> 中文话题：11 个可能和的概率是三角形分布 $\{1,2,3,4,5,6,5,4,3,2,1\}/36$；Huffman 式的二十问策略，平均问题数下界就是该分布的 entropy。

<span style="color:#2471a3;">**Exercise 15.4.**</span> `[exercise]` *How can you use a coin to draw straws among 3 people?*

> 中文话题：用公平硬币在三人间做**等概率**抽签——两次抛掷给 4 个结果，需要处理「多出来的那个」而不引入偏差（拒绝采样 / 三进制编码）。

<span style="color:#2471a3;">**Exercise 15.5.**</span> `[exercise]` *In a magic trick, there are three participants: the magician, an assistant, and a volunteer. The assistant, who claims to have paranormal abilities, is in a soundproof room. The magician gives the volunteer six blank cards, five white and one blue. The volunteer writes a different integer from 1 to 100 on each card, as the magician is watching. The volunteer keeps the blue card. The magician arranges the five white cards in some order and passes them to the assistant. The assistant then announces the number on the blue card. How does the trick work?*

> 中文话题：五张白卡的**排列**携带 $\log_2 5! = \log_2 120 \approx 6.9$ 比特，而「从 6 个数里选 1 个」需要 $\log_2 6 \approx 2.585$ 比特；关键在于魔术师还能自由选择把哪五张白卡按什么次序传出——本题让你找出这个编码。

<!-- ===== p246 ===== -->

<span style="color:#2471a3;">**Exercise 15.6.**</span> `[exercise]` *How does this trick work? "Here's an ordinary pack of cards, shuffled into random order. Please choose five cards from the pack, any that you wish. Don't let me see their faces. No, don't give them to me: pass them to my assistant Esmerelda. She can look at them. Now, Esmerelda, show me four of the cards. Hmm … nine of spades, six of clubs, four of hearts, ten of diamonds. The hidden card, then, must be the queen of spades!" The trick can be performed as described above for a pack of 52 cards. Use information theory to give an upper bound on the number of cards for which the trick can be performed.*

> 中文话题：这是 Fitch Cheney 的五张牌把戏。四张展示牌有 $4! = 24$ 种次序（约 $\log_2 24 \approx 4.58$ 比特），要记住的是「第五张是哪一张」；用抽屉原理证明牌数上限 $n$ 必须满足 $n \le 124$ 之类的不等式（本题要求的就是这个界）。

<span style="color:#2471a3;">**Exercise 15.7.**</span> `[exercise]` *Find a probability sequence $p = (p_1, p_2, \ldots)$ such that $H(p) = \infty$.*

> 中文话题：构造一个熵发散的可数分布——例如 $p_n \propto 1/(n \log^2 n)$ 这类重尾序列，验证 $\sum p_n \log 1/p_n = \infty$。

<span style="color:#2471a3;">**Exercise 15.8.**</span> `[exercise]` *Consider a discrete memoryless source with $\mathcal{A}_X = \{a, b, c, d\}$ and $P_X = \{1/2, 1/4, 1/8, 1/8\}$. There are $4^8 = 65\,536$ eight-letter words that can be formed from the four letters. Find the total number of such words that are in the typical set $T_{N\beta}$ (equation 4.29) where $N = 8$ and $\beta = 0.1$.*

> 中文话题：直接数典型集——按 (4.29) 的定义 $| \frac{1}{N}\log 1/P(x) - H | \lt \beta$，$H = 1.75$ 比特，$N=8$ 时须逐个多重集计数再乘排列数。

<span style="color:#2471a3;">**Exercise 15.9.**</span> `[exercise]` *Consider the source $\mathcal{A}_S = \{a, b, c, d, e\}$, $P_S = \{1/3, 1/3, 1/9, 1/9, 1/9\}$ and the channel whose transition probability matrix is $Q$ (15.1). Note that the source alphabet has five symbols, but the channel alphabet $\mathcal{A}_X = \mathcal{A}_Y = \{0, 1, 2, 3\}$ has only four. Assume that the source produces symbols at exactly $3/4$ the rate that the channel accepts channel symbols. For a given (tiny) $\epsilon \gt 0$, explain how you would design a system for communicating the source's output over the channel with an average error probability per source symbol less than $\epsilon$. Be as explicit as possible. In particular, do not invoke Shannon's noisy-channel coding theorem.*

> 中文话题：源有 5 个符号、信道字母表只有 4 个符号，但源速率只是信道的 $3/4$——要求你**显式构造**一套分组映射 + 编码 + 译码，而不许引用存在性定理。
>
> <span style="color:#1e8449;">**[原文公式无法从文字层复原]** (15.1) 的转移矩阵在本 PDF 的文字层里排布错乱：可见到的三段数字是 `1 0 0 0 0`、`0 2/3 0 0 1`、`0 1 0 0 1/3`，末行只剩一个 `0`。这与正文自陈的「源 5 符号、信道输入输出各 4 符号」相矛盾（$Q$ 应为 $5 \times 4$），故**不作重建、不臆造**。可核验的锚点只有：源速率 = 信道符号率的 $3/4$，即每 4 个信道符号时间送 3 个源符号。</span>

<span style="color:#2471a3;">**Exercise 15.10.**</span> `[exercise]` *Consider a binary symmetric channel and a code $C = \{0000, 0011, 1100, 1111\}$; assume that the four codewords are used with probabilities $\{1/2, 1/8, 1/8, 1/4\}$. What is the decoding rule that minimizes the probability of decoding error? [The optimal decoding rule depends on the noise level $f$ of the binary symmetric channel. Give the decoding rule for each range of values of $f$, for $f$ between $0$ and $1/2$.]*

> 中文话题：MAP 译码与 ML 译码的分歧——先验不等（$1/2$ vs $1/8$）时，低噪声区间用最大似然、高噪声区间改用最大后验，中间存在切换点 $f$；本题要你算出各区间。

<span style="color:#2471a3;">**Exercise 15.11.**</span> `[exercise]` *Find the capacity and optimal input distribution for the three-input, three-output channel whose transition probabilities are $Q$ (15.2).*

```math
Q = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 2/3 & 1/3 \\ 0 & 1/3 & 2/3 \end{bmatrix}. \qquad (15.2)
```

> 中文话题：第一行是「无噪声直通」，第二三行构成一个二元对称信道；求 capacity 与 optimal input distribution（提示：直通符号要不要用、用多少）。

<!-- ===== p247 ===== -->

<span style="color:#2471a3;">**Exercise 15.12.**</span> `[exercise]` *The input to a channel $Q$ is a word of 8 bits. The output is also a word of 8 bits. Each time it is used, the channel flips exactly one of the transmitted bits, but the receiver does not know which one. The other seven bits are received without error. All 8 bits are equally likely to be the one that is flipped. Derive the capacity of this channel. Show, by describing an explicit encoder and decoder that it is possible reliably (that is, with zero error probability) to communicate 5 bits per cycle over this channel.*

> 中文话题：一个「必定翻一位」的 8 位信道——求 capacity（提示：噪声熵是 $\log_2 8 = 3$ 比特），再显式给出 (8,5) 码达到零错误。
>
> <span style="color:#1e8449;">**[译注]** 这道题的答案恰好说明「capacity 是上确界、不是可达的率」这一区分有多要紧。噪声在 8 个位置中均匀选一个，$H(X) = \log_2 8 = 3$ 比特，于是 $C = 8 - 3 = 5$ 比特；但 (14.18) 的证明只给出「$R \lt C$ 时错误概率可趋于零」。这里之所以能在 $R = 5$ **恰等于** $C$ 时做到零错误，是因为噪声结构特殊（恰好翻一位，且错误模式集合大小为 8，与 syndrome 数 $2^{3}$ 相同）。抽掉「恰好一位」这个约束（改成「至多一位」），容量式子立刻变成另一个值，且 $R=C$ 处的零错误也随之消失——这就是本书反复强调的：capacity 表达式本身不告状，告状的是错误概率随 $N$ 的行为。落点：本书 §9.x 的 noisy-channel coding theorem（书内 p145 起）、§13.3 的 perfect code 计数 (13.2)；6.042J 的 Counting 一节。</span>

<span style="color:#2471a3;">**Exercise 15.13.**</span> `[exercise]` *A channel with input $x \in \{a, b, c\}$ and output $y \in \{r, s, t, u\}$ has conditional probability matrix: $Q$ as printed in the margin. What is its capacity?*

```math
Q = \begin{bmatrix} 1/2 & 0 & 0 & 1/2 \\ 1/2 & 0 & 0 & 1/2 \\ 1/2 & 0 & 0 & 1/2 \end{bmatrix}.
```

（原书此矩阵排在该题页边，**没有编号**，此处不加编号以免与 (15.3) 混淆。）

> 中文话题：行完全相同的信道——输入信息被彻底抹掉，capacity 为零（三行一模一样，输出与输入无关）。
>
> <span style="color:#1e8449;">**[原文问题]** 这一页的图形文字层把三个输入的标签 `a b c` 与三行概率分开排出，且页边图形（$a,b,c$ 到 $r,s,t,u$ 的连线）的箭头归属无法从文字层复原；上面矩阵的三行**在文字层中是同一组数字重复三次**，我按「不得静默丢弃、也不得臆造」处理：保留可读的数字，并明说连线归属不可复原。</span>

<span style="color:#2471a3;">**Exercise 15.14.**</span> `[exercise]` *The ten-digit number on the cover of a book known as the ISBN incorporates an error-detecting code. The number consists of nine source digits $x_1, x_2, \ldots, x_9$, satisfying $x_n \in \{0, 1, \ldots, 9\}$, and a tenth check digit whose value is given by $x_{10} = \left( \sum_{n=1}^{9} n x_n \right) \bmod 11$. Here $x_{10} \in \{0, 1, \ldots, 9, 10\}$. If $x_{10} = 10$ then the tenth digit is shown using the roman numeral X.*

*Show that a valid ISBN satisfies $\left( \sum_{n=1}^{10} n x_n \right) \bmod 11 = 0$. Imagine that an ISBN is communicated over an unreliable human channel which sometimes modifies digits and sometimes reorders digits. Show that this code can be used to detect (but not correct) all errors in which any one of the ten digits is modified (for example, `1-010-00000-4` → `1-010-00080-4`). Show that this code can be used to detect all errors in which any two adjacent digits are transposed (for example, `1-010-00000-4` → `1-100-00000-4`). What other transpositions of pairs of non-adjacent digits can be detected? If the tenth digit were defined to be $x_{10} = \left( \sum_{n=1}^{9} n x_n \right) \bmod 10$, why would the code not work so well? (Discuss the detection of both modifications of single digits and transpositions of digits.)*

**Table 15.1. Some valid ISBNs.** `[表：两个合法 ISBN 实例，连字符只为便于阅读]`

| ISBN | 分解 |
|---|---|
| `0-521-64298-1` | $x_1..x_9 = 0,5,2,1,6,4,2,9,8$；$x_{10} = 1$ |
| `1-010-00000-4` | $x_1..x_9 = 1,0,1,0,0,0,0,0,0$；$x_{10} = 4$ |

> 中文话题：ISBN-10 的模 11 校验——验证「单个数字被改」与「相邻两位对调」都能检出，并说明为什么模 10 不行（10 不是素数，相邻对调的差值 $a-b$ 可能被 10 整除）。

<!-- ===== p248 ===== -->

<span style="color:#2471a3;">**Exercise 15.15.**</span> `[exercise]` *A channel with input $x$ and output $y$ has transition probability matrix:*

```math
Q = \begin{bmatrix} 1-f & f & 0 & 0 \\ f & 1-f & 0 & 0 \\ 0 & 0 & 1-g & g \\ 0 & 0 & g & 1-g \end{bmatrix}.
```

（原书该矩阵分两半印在页边，**无编号**。）

*Assuming an input distribution of the form $P_X = \left\{ \frac{p}{2}, \frac{p}{2}, \frac{1-p}{2}, \frac{1-p}{2} \right\}$, write down the entropy of the output, $H(Y)$, and the conditional entropy of the output given the input, $H(Y \mid X)$. Show that the optimal input distribution is given by $p = \frac{1}{1 + 2^{-H_2(g) + H_2(f)}}$, where $H_2(f) = f \log_2 \frac{1}{f} + (1-f)\log_2 \frac{1}{(1-f)}$. Remember $\frac{d}{dp} H_2(p) = \log_2 \frac{1-p}{p}$. Write down the optimal input distribution and the capacity of the channel in the case $f = 1/2$, $g = 0$, and comment on your answer.*

> 中文话题：两个互不连通的二元对称子信道并联——$H(Y \mid X)$ 是 $f$ 与 $g$ 的凸组合，对 $p$ 求导得最优输入分布；$f=1/2, g=0$ 时恰是「一个全噪声子信道 + 一个无噪声子信道」的极端情形。

<span style="color:#2471a3;">**Exercise 15.16.**</span> `[exercise]` *What are the differences in the redundancies needed in an error-detecting code (which can reliably detect that a block of data has been corrupted) and an error-correcting code (which can detect and correct errors)?*

> 中文话题：检错与纠错所需的 redundancy（冗余位）为何差一个量级——检错只要「不同错误模式落到不同 syndrome」，纠错还要「把每个 syndrome 唯一指派回一个错误模式」。

### Further tales from information theory（信息论的更多故事）

下面这些习题让你自己去发现信息论中一些更出人意料的结论。

<span style="color:#2471a3;">**Exercise 15.17.**</span> `[exercise]` *Communication of information from correlated sources. Imagine that we want to communicate data from two data sources $X^{(A)}$ and $X^{(B)}$ to a central location $C$ via noise-free one-way communication channels (figure 15.2a). The signals $x^{(A)}$ and $x^{(B)}$ are strongly dependent, so their joint information content is only a little greater than the marginal information content of either of them. For example, $C$ is a weather collator who wishes to receive a string of reports saying whether it is raining in Allerton ($x^{(A)}$) and whether it is raining in Bognor ($x^{(B)}$). The joint probability of $x^{(A)}$ and $x^{(B)}$ might be $P(x^{(A)}, x^{(B)})$ as in (15.3). The weather collator would like to know $N$ successive values of $x^{(A)}$ and $x^{(B)}$ exactly, but, since he has to pay for every bit of information he receives, he is interested in the possibility of avoiding buying $N$ bits from source A and $N$ bits from source B. Assuming that variables $x^{(A)}$ and $x^{(B)}$ are generated repeatedly from this distribution, can they be encoded at rates $R_A$ and $R_B$ in such a way that $C$ can reconstruct all the variables, with the sum of information transmission rates on the two lines being less than two bits per cycle?*

```math
P(x^{(A)}, x^{(B)}): \quad \begin{array}{c|cc} & x^{(A)}=0 & x^{(A)}=1 \\ \hline x^{(B)}=0 & 0.49 & 0.01 \\ x^{(B)}=1 & 0.01 & 0.49 \end{array} \qquad (15.3)
```

**Figure 15.2**（书内 p233 的跨页图，说明文字在下一 PDF 页 p249）：`[Figure 15.2：它演示的是相关源的可达速率区——(a) 两个相关源 X(A)、X(B) 分别编码成速率 R_A、R_B 的传输，经无噪声信道送到接收端 C，虚线箭头表示两者的相关性；(b) 可达速率区：即使 R_A 小于 H(X(A))、R_B 小于 H(X(B))，两条串仍能无误送达]`

> 中文话题：Slepian–Wolf 分布式源编码——两个相关源各编各的，总速率可以低于 $H(X^{(A)}) + H(X^{(B)})$，只要 $R_A \gt H(X^{(A)} \mid X^{(B)})$ 等三个条件成立。

<!-- ===== p249 ===== -->

**Figure 15.3**（下页 p250 的图，说明文字在此）：`[Figure 15.3：它演示的是多址接入信道（multiple access channel）——(a) 两个发送端、一个接收端的一般多址信道；(b) 一个二元多址信道，输出等于两输入之和；(c) 可达速率区]`

**Figure 15.4**：`[Figure 15.4：它演示的是广播信道（broadcast channel）的结构——x 是信道输入，y(A) 与 y(B) 是两个输出]`

> 中文话题（承上题）：可达速率区的形状由「两条串能否互相当噪声」决定——图 15.2 的答案就是 Slepian–Wolf 区域。

这道题的答案见图 15.2，需要你自己给出论证。

在 $X^{(A)}$ 与 $X^{(B)}$ 两个相关源的一般情形下，存在给两个发送端的码，可以把 $X^{(A)}$ 与 $X^{(B)}$ **都**可靠地送到 $C$，只要同时满足：来自 $X^{(A)}$ 的信息率 $R_A$ 超过 $H(X^{(A)} \mid X^{(B)})$；来自 $X^{(B)}$ 的信息率 $R_B$ 超过 $H(X^{(B)} \mid X^{(A)})$；以及总信息率 $R_A + R_B$ 超过 joint entropy（联合熵）$H(X^{(A)}, X^{(B)})$（Slepian and Wolf, 1973）。

于是在上面 $x^{(A)}$、$x^{(B)}$ 的例子中，每个发送端的速率必须大于 $H_2(0.02) = 0.14$ 比特，总速率 $R_A + R_B$ 必须大于 $1.14$ 比特，例如 $R_A = 0.6$、$R_B = 0.6$。确实存在达到这些速率的码。你的任务就是弄清楚这为什么成立。试着找一个显式方案，让其中一个源以明文发送，即 $t^{(B)} = x^{(B)}$，另一个源被编码。

> <span style="color:#1e8449;">**[译注]** 这条结论（Slepian–Wolf）之所以反直觉，是因为它把「压缩」与「协作」解耦了：两个编码器**不许通信**，却仍能达到联合压缩的极限。机制在于把 $X^{(B)}$ 的串当成本端已知的 side information（边信息），先在 $X^{(A)}$ 里用 $\binom{N}{k}$ 分箱（binning），只发箱号 $R_A \approx H(X^{(A)} \mid X^{(B)})$，接收端再靠 $x^{(B)}$ 在箱内定位。用题给数字复算：$H_2(0.02) = -0.02\log_2 0.02 - 0.98\log_2 0.98 \approx 0.1414$ 比特，故 $R_A + R_B \gt 1.1414$，取 $0.6+0.6 = 1.2$ 有余量。抽掉 binning 这一层，你只能各自独立压缩到 $H(X^{(A)}) = H(X^{(B)}) = 1$ 比特，总率触底在 2 比特——**整整多付 0.86 比特**，这就是「不协作」的代价。落点：Slepian & Wolf (1973), *IEEE Trans. IT* 19(4):471–480（一手）；本书 §10.x 的 typical set 论证；6.042J 的 Binomial coefficients 与 Counting。</span>

<span style="color:#2471a3;">**Exercise 15.18.**</span> `[exercise]` *Multiple access channels. Consider a channel with two sets of inputs and one output – for example, a shared telephone line (figure 15.3a). A simple model system has two binary inputs $x^{(A)}$ and $x^{(B)}$ and a ternary output $y$ equal to the arithmetic sum of the two inputs, that's 0, 1 or 2. There is no noise. Users A and B cannot communicate with each other, and they cannot hear the output of the channel. If the output is a 0, the receiver can be certain that both inputs were set to 0; and if the output is a 2, the receiver can be certain that both inputs were set to 1. But if the output is 1, then it could be that the input state was $(0,1)$ or $(1,0)$. How should users A and B use this channel so that their messages can be deduced from the received signals? How fast can A and B communicate?*

> 中文话题：加法多址信道——输出 1 是「撞车」的歧义态；要点是用分组与时间对齐让撞车位置不重叠，从而 $R_A + R_B \gt 1$ 也可达。

显然 A、B 到接收端的总信息率不可能是两比特。另一方面，达到总信息率 $R_A + R_B = 1$ 比特是容易的。那么能否在 $R_A + R_B \gt 1$ 的速率对上实现可靠通信？答案见图 15.3。多用户信道的一些实用码由 Ratzer 给出。

<span style="color:#2471a3;">**Exercise 15.19.**</span> `[exercise]` *Broadcast channels. A broadcast channel consists of a single transmitter and two or more receivers. The properties of the channel are defined by a conditional distribution $Q(y^{(A)}, y^{(B)} \mid x)$. (We'll assume the channel is memoryless.) The task is to add an encoder and two decoders to enable reliable communication of a common message at rate $R_0$ to both receivers, an individual message at rate $R_A$ to receiver A, and an individual message at rate $R_B$ to receiver B. The capacity region of the broadcast channel is the convex hull of the set of achievable rate triplets $(R_0, R_A, R_B)$.*

> 中文话题：广播信道的容量区——同一个输入要同时喂两个接收端，「公共消息」与「各别消息」如何分层复用。

<!-- ===== p250 ===== -->

这类信道的一个简单基准方案是 time-sharing（时分复用）。若两条子信道各自的容量是 $C_A$ 与 $C_B$，那么把传输时间的 $\phi_A$ 比例分给信道 A、$\phi_B = 1 - \phi_A$ 分给信道 B，就能达到

```math
(R_0, R_A, R_B) = \phi_A\,(0, C_A, 0) + \phi_B\,(0, 0, C_B).
```

**Figure 15.5**：`[Figure 15.5：它演示的是简单 time-sharing 能达到的速率区——横轴 R_A、纵轴 R_B 上两条轴上的点连成直线，线上及线下的速率对可达]`

（上式是原书页面上被文字层截断的那一行的**重建**，依据是紧随其后的文字「devoting a fraction φ_A of the transmission time to channel A」；可复算校验：$\phi_A = 1$ 时退化为 $(0, C_A, 0)$，$\phi_A = 0$ 时退化为 $(0, 0, C_B)$，且 $R_A/C_A + R_B/C_B = 1$，与图 15.5 的直线一致。）

不过我们能做得比这更好。打个比方：想象你同时对着一个美国人和一个白俄罗斯人说话；你既精通美式英语也精通白俄罗斯语，而你的两位听众各自听不懂对方的语言。如果每个听众都能分辨「某个词是不是自己那种语言」，那么还能额外给他们传一条二元文件——用它的比特决定下一个传出的词取美式英语文本还是白俄罗斯语文本。每个听众把听得懂的词串起来就得到自己的消息，同时也能恢复那串二元比特。

广播信道的一个例子是两条 binary symmetric channel 共用同一个输入。这两半信道的 flip probability 分别是 $f_A$ 与 $f_B$。我们假定 A 那一半更好，即 $f_A \lt f_B \lt 1/2$。（一个密切相关的信道是 degraded broadcast channel（退化广播信道），其条件概率使得这些随机变量构成 Markov chain 的结构，即 $y^{(B)}$ 是 $y^{(A)}$ 的进一步退化版本。）

**Figure 15.6**：`[Figure 15.6：它演示的是「按噪声水平设计的码」有多脆——横轴噪声水平 f，纵轴可靠通信率 R；实线是为噪声 $f_A$ 设计的 Shannonesque 码，虚线是为 $f_B$ 设计的]`

<span style="color:#2471a3;">**Exercise 15.20.**</span> `[exercise]` *Variable-rate error-correcting codes for channels with unknown noise level. In real life, channels may sometimes not be well characterized before the encoder is installed. As a model of this situation, imagine that a channel is known to be a binary symmetric channel with noise level either $f_A$ or $f_B$. Let $f_B \gt f_A$, and let the two capacities be $C_A$ and $C_B$. Those who like to live dangerously might install a system designed for noise level $f_A$ with rate $R_A \simeq C_A$; in the event that the noise level turns out to be $f_B$, our experience of Shannon's theories would lead us to expect that there would be a catastrophic failure to communicate information reliably (solid line in figure 15.6).*

> 中文话题：未知噪声水平下的变速率码——「按最优噪声设计」与「按最坏噪声设计」之间还有一个中间策略，本题要你构造它。

<!-- ===== p251 ===== -->

**Figure 15.7**：`[Figure 15.7：它演示的是「想要的」变速率码——横轴噪声水平 f，纵轴率 R；只要 $f$ 落在 $[f_A, f_B]$ 内，高优先级比特都能可靠送达，噪声更低时再额外送低优先级比特]`

保守的做法是按最坏情形设计系统，装一个速率 $R_B \simeq C_B$ 的码（图 15.6 的虚线）。若实际情况是较低的噪声水平 $f_A$，管理者会因为白扔了容量差 $C_A - R_B$ 而感到后悔。

那么，能否造出这样一个系统：无论噪声水平如何，都以某个速率 $R_0$ 可靠传输；并且在噪声低时，还能传一些额外的「低优先级」比特，如图 15.7 所示？这种码在 $f_A$ 到 $f_B$ 之间的所有噪声水平下都可靠送出高优先级比特，而在噪声水平为 $f_A$ 或更低时，连低优先级比特也一并送出。

这个问题在数学上与前一个问题是等价的，即 degraded broadcast channel。那里较低的通信率叫 $R_0$，而「噪声低时才传低优先级比特」的速率叫 $R_A$。

**Figure 15.8**：`[Figure 15.8：它演示的是「未知噪声水平」信道的可达区——取 $f_A = 0.01$、$f_B = 0.1$，虚线是简单 time-sharing 能达的 $R_A, R_B$，实线是更巧妙的方案能达的速率]`

图 15.8 给出了 $f_A = 0.01$、$f_B = 0.1$ 情形的一个示例答案。（该图同时画出了两条半信道噪声水平为 $f_A = 0.01$、$f_B = 0.1$ 的广播信道的可达区。）我得承认：简单 time-sharing 的解答与巧妙解答之间的差距，小得令我失望。

在第 50 章我们会讨论广播信道中特殊的一类——erasure channels（擦除信道），其中每个符号要么被无误收到、要么被擦除。这类码有个漂亮性质：它们是 rateless（无速率）的——发送多少个符号是**边发边定**的，无论信道的擦除统计如何，都能保证可靠通信。

<span style="color:#2471a3;">**Exercise 15.21.**</span> `[exercise]` *Multiterminal information networks are both important practically and intriguing theoretically. Consider the following example of a two-way binary channel (figure 15.9a,b): two people both wish to talk over the channel, and they both want to hear what the other person is saying; but you can hear the signal transmitted by the other person only if you are transmitting a zero. What simultaneous information rates from A to B and from B to A can be achieved, and how? Everyday examples of such networks include the VHF channels used by ships, and computer ethernet networks (in which all the devices are unable to hear anything if two or more devices are broadcasting simultaneously).*

> 中文话题：双向信道（two-way channel）——只有自己发 0 时才听得见对方，这是「以太网冲突」的信息论原型；求双向同时可达的速率。

显然用简单 time-sharing 可以在两个方向上都达到 $1/2$ 的速率。但这两个信息率能否做得更大？一般双向信道的容量至今仍是 open problem（开放问题）。不过对上面讨论的简单二元信道，我们可以就可达点得到一些有意思的结果，如图 15.9c 所示。存在能达到图中边界以内速率的码。也可能还存在更好的码。

### Solutions（解答）

**Solution to exercise 15.12（书内 p235）。** $C(Q) = 5$ 比特。最后一问的提示：存在一个涉及简单 $(8, 5)$ 码的方案。

<!-- ===== p252 ===== -->

**Figure 15.9**（整页图）：`[Figure 15.9：它演示的是双向信道——(a) 一般双向信道：两人各有输入、各自收到对方信号的函数；(b) 二元双向信道的规则：两张小表分别给出每对输入 (x(A), x(B)) 对应的输出 y(A)、y(B)（「只有你发 0 时对方才听得见你」）；(c) 该二元双向信道的可达区：实线以下可达，虚线是简单 time-sharing 能达的「显然可达」区]`

> 中文话题（承上题）：图 (b) 两个小表的**逐格数值在文字层里完全丢失**，只留下 `y(A): x(A) 0 1 / x(B) 0 / 1` 这样的行列骨架与 `0 1 / 0 0` 等碎片；我按纪律保留骨架并明说**无法复原**，不臆造表项。可确认的定性事实来自正文：「只有当自己发 0 时才听得见对方」，以及图 (c) 的几何形状：可达区严格包含虚线所围的 time-sharing 三角形。

<!-- ===== p253 ===== -->

## 第 16 章 Message Passing（消息传递）

本书的一个主题是：用简单的分布式硬件完成复杂的计算。事实证明，相当多有意思的问题都能用 message-passing algorithm（消息传递算法）解决——简单的消息在简单处理器之间**局部**传递，运行一段时间后，全局问题就解出来了。

### 16.1 Counting（计数）

举例：一列士兵在雾中行进。指挥官想完成「数清这一列有多少士兵」这个复杂计算。这个问题有两种解法。

第一种解法要用昂贵的硬件：指挥官与士兵们响亮的嗓门。指挥官可以吼「全体士兵一分钟内向**我**报到！」，然后仔细听士兵们一个个答「Molesworth 到，长官！」「Fotherington–Thomas 到，长官！」等等。这个解法依赖好几件昂贵的硬件：每个士兵与指挥官之间必须有可靠的双向通信信道；指挥官必须能同时听清所有收到的消息——哪怕有几百个士兵——并且还得会数数；而且士兵们必须吃得饱，才有力气隔着可能很远的距离喊回来。

第二种求这个全局函数（士兵人数）的办法，不需要全局通信硬件、不需要高智商、也不需要好伙食；我们只要求每个士兵能与队列中**相邻的两个**士兵交换单个整数，并且会「给一个数加一」。每个士兵遵守以下规则：

<span style="color:#c0392b;">**Algorithm 16.1. Message-passing rule-set A（消息传递规则集 A）**</span>

1. 如果你是队列最前面那个士兵，就对你后面的士兵说数字「一」。
2. 如果你是队列最后面那个士兵，就对你前面的士兵说数字「一」。
3. 如果前面或后面的某个士兵对你说了某个数字，就把它加一，再把新数字说给你另一侧的士兵。

如果聪明的指挥官不仅会给一个数加一，还会把两个数相加，那么他只要把三项加起来就能得出全局士兵人数：

<!-- ===== p254 ===== -->

- 前面的士兵对他说的那个数（它等于前面士兵的总数），
- 后面的士兵对指挥官说的那个数（它是后面的总数），
- 一（把指挥官自己算进去）。

这个解法只需要局部通信硬件与简单运算（整数的存储与加法）。

**Figure 16.2**：`[Figure 16.2：它演示的是规则集 A 下士兵自报人数——指挥官把前面士兵报来的「3」、后面士兵报来的「1」和自己这「1」相加，推出总共 5 名士兵]`

#### Separation（可分离性）

这个巧妙的把戏利用的是「士兵总数」的一个深刻性质：它可以写成「某点前面的士兵数」与「该点后面的士兵数」之和，而这两个量可以**分别**计算，因为指挥官把它们**分开了**。

如果士兵们不是排成一列、而是在一片区域里乱走（swarm），那就不能这么容易地把他们分成两组。图 16.3 中的游击队员无法用上面的规则集 A 数清，因为游击队员虽然也有邻居（连线的邻居），但说不清谁「在前」谁「在后」；而且，由于他们之间的连接图含有 cycles（环），环上的某人（比如 Jim）无法把这一群分成「前面那伙」与「后面那伙」两组。

**Figure 16.3**：`[Figure 16.3：它演示的是游击队员的「蜂群」——每个人有若干邻居（连线），但没有全局的「前/后」方向，且连接图含环]`

如果游击队员的网络是一个**不含环**的图，那么用修改过的消息传递算法就能数清他们。规则集 B 就是用来数「连接构成无环图（也叫 tree，树）的游击队员」的消息传递算法，如图 16.4 所示。树上任何一个游击队员都能从收到的消息推算出总数。

**Figure 16.4**：`[Figure 16.4：它演示的是「连接成树」的游击队员蜂群——没有环，因此每个节点都能通过收集邻居消息算出全树总数]`

> <span style="color:#1e8449;">**[译注]** 这一节真正立住的命题只有一句：**全局计数能否局部化，取决于图有没有环以及有没有一个「割点」把问题劈成两半**。规则集 A 成立的充要条件是「指挥官所在位置是一个 cut vertex（割点），把线性队列劈成前后两段」；一旦上环，任何点都不再是割点，$N$ 的加法分解就失效——你会看到算法停住（每个节点都在等邻居，谁也不敢先报），或者报出重复计数的错值。量化的方向感在这里很清楚：树上有 $N$ 个节点、$N-1$ 条边，消息恰好 $2(N-1)$ 条、两轮走完；含一个环（$N$ 条边）时消息在环上无限绕，永远不收敛。抽掉「无环」这条，sum–product 退化成「在环上做信念传播」，收敛性没有保证——这正是本书第 25、26、47 章反复回来的地方。落点：本书 §16.2（路径计数的前向/后向算法就是树上 sum–product）、§16.4 的 separability；6.006 的 Trees 与 Graph Traversal 两讲；6.042J 的 Trees 与 Directed graphs 两节。</span>

<!-- ===== p255 ===== -->

<span style="color:#c0392b;">**Algorithm 16.5. Message-passing rule-set B（消息传递规则集 B）**</span>

1. 数清你的邻居个数，记作 $N$。
2. 记录你已从邻居收到的消息条数 $m$，以及每条消息的值 $v_1, v_2, \ldots, v_N$。令 $V$ 为你已收到消息的累计和。
3. 如果你已收到的消息条数 $m$ 等于 $N - 1$，那就找出那个还没给你发消息的邻居，把数 $V + 1$ 告诉它。
4. 如果你已收到的消息条数等于 $N$，那么：
   (a) 数 $V + 1$ 就是所求的总数。
   (b) 对每个邻居 $n$：对邻居 $n$ 说出数 $V + 1 - v_n$。

**Figure 16.6**：`[Figure 16.6：它演示的是三角形排布的 41 × 41 网格——从 A 到 B 共有多少条路径？（图中画出了其中一条）]`

<!-- ===== p256 ===== -->

### 16.2 Path-counting（路径计数）

比数士兵更深刻的任务，是数清穿过一个 grid（网格）的路径条数，以及弄清有多少条路径经过网格中某个给定的点。

图 16.6 画出一个矩形网格，以及一条从 A 到 B 穿行其间的路径。所谓 valid path（合法路径），指从 A 出发、只靠向右与向下两种移动抵达 B 的路径。我们要问三个问题：

1. 从 A 到 B 有多少条这样的路径？
2. 若从 A 到 B 随机选一条路径，它经过网格中某个特定节点的概率是多少？（这里的「随机」指所有路径被选中的概率完全相等。）
3. 怎样从 A 到 B 选出一条随机路径？

数清从 A 到 B 的全部路径，看起来并不简单。路径条数预计相当大——即便允许的网格只是一条仅三个节点宽的斜带，仍有大约 $2^{N/2}$ 条可能路径。

**Figure 16.7**：`[Figure 16.7：它演示的是可分离性——任何从 A 到 P 的路径都经由 P 的上游邻居 M 或 N 进入 P，所以「A 到 P 的路径数」等于「A 到 M 的路径数」加「A 到 N 的路径数」]`

计算上的突破在于意识到：求路径数**不必**逐条列举所有路径。在网格里任取一点 P，考虑从 A 到 P 的路径条数。每一条从 A 到 P 的路径，必然经由 P 的某个上游邻居（「上游」指上方或左方）进入 P。所以「从 A 到 P 的路径数」等于「从 A 到这些邻居的路径数」之和。

这个 message-passing algorithm 在图 16.8 中用一个小网格演示：十个顶点、十二条有向边。我们从 A 发出消息「1」开始。任何节点一旦收到它所有上游邻居的消息，就把它们的和送给它的下游邻居。到了 B，数字 5 浮现出来：我们**没有**列举全部路径，却数出了从 A 到 B 的路径条数。

作为 sanity check（合理性检查），图 16.9 画出了那五条不同的 A 到 B 路径。

**Figure 16.8**：`[Figure 16.8：它演示的是前向传播（forward pass）中传递的消息——每个节点把上游消息求和后送往下游]`

**Figure 16.9**：`[Figure 16.9：它演示的是那五条合法路径的逐一展开]`

数清全部路径之后，我们就可以转向更有挑战的问题：计算「随机路径经过某给定顶点」的概率，以及如何生成一条随机路径。

#### Probability of passing through a node（经过某个节点的概率）

除了 forward pass（前向传播），再做一次 backward pass（后向传播），我们就能推出有多少条路径经过每个节点；除以总路径数，就得到「随机选中的路径经过该节点」的概率。图 16.10 的表格里，左下角是后向传播的消息，右上角是原来的前向消息。把某个顶点上的这两个数相乘，就得到经过该顶点的路径总数。例如，有 4 条路径经过中心顶点。

**Figure 16.10**：`[Figure 16.10：它演示的是前向与后向两套消息同时在表里——每个顶点处「前向消息 × 后向消息」= 经过该点的路径数]`

图 16.11 给出了三角形排布的 $41 \times 41$ 网格上的这个计算结果。每个色块的面积正比于经过对应节点的概率。

**Figure 16.11**：`[Figure 16.11：它演示的是 (a) 经过每个节点的概率（色块面积正比于概率），(b) 按该概率分布随机选出的一条路径]`

> <span style="color:#1e8449;">**[译注]** 「前向消息乘后向消息」这一步是全书最可复用的一个技巧，值得单独钉住：设顶点 $P$ 的前向消息为 $f_P$（从 A 到 P 的路径数）、后向消息为 $b_P$（从 P 到 B 的路径数），则经过 P 的路径数恰为 $f_P \cdot b_P$，而总路径数 $= f_B = b_A$。用图 16.10 的小网格复算：中心顶点的 $f \cdot b = 2 \times 2 = 4$，与正文「四条路径经过中心顶点」一致；且 $\sum_{P} f_P b_P$ 是按「路径×经过点数」计权，不等于总路径数 5——所以「除以总数」只能逐点做，不能整体归一。抽掉这条乘法分解，你只剩「枚举所有路径再统计」，复杂度从 $O(\#\text{节点})$ 退化为 $O(\#\text{路径}) = O(2^{N})$：$41\times41$ 网格里总路径数 $\binom{80}{40} \approx 1.08 \times 10^{23}$，任何枚举都跑不完。落点：本书 §16.3、§25.x（sum–product 译码）、§16.6 的解答；6.006 的 Dynamic Programming 讲次（「前缀×后缀」正是 LCS/编辑距离的同款分解）；6.042J 的 Counting（$\binom{80}{40}$ 的估计用 Stirling）。</span>

<!-- ===== p257 ===== -->

<span style="color:#2471a3;">**Exercise 16.1.**</span> `[exercise]` *If one creates a 'random' path from A to B by flipping a fair coin at every junction where there is a choice of two directions, is the resulting path a uniform random sample from the set of all paths? [Hint: imagine trying it for the grid of figure 16.8.]*

> 中文话题：逐岔口抛公平硬币 ≠ 均匀随机路径——因为不同路径的岔口数量不同，概率就成了 $2^{-k}$ 而非 $1/5$。

这里有个精巧的洞见值得你自己体会到，我希望你能享受自己想出它的那份满足感。

<span style="color:#2471a3;">**Exercise 16.2.**</span> `[exercise]` *Having run the forward and backward algorithms between points A and B on a grid, how can one draw one path from A to B uniformly at random? (Figure 16.11.)*

> 中文话题：给定前向与后向消息，如何**均匀**抽一条路径——每一步按后向消息的比例选方向（这正是 (16.6) 的解答里给出的「加权偏硬币」）。

用来数「到 B 的路径数」的这套 message-passing algorithm，是 sum–product algorithm（和积算法）的一个例子。所谓「sum」，发生在每个节点把它所有前驱送来的消息相加之时；「product」在这里没被点名，但你可以把那个和看成一个加权和——只不过所有被加项的权重恰好都等于 1。

### 16.3 Finding the lowest-cost path（求最低代价路径）

设想你想尽快从 Ambridge（A）赶到 Bognor（B）。图 16.12 画出了各种可能路线，并标出穿越图中每条边所需的小时数。例如路线 A–I–L–N–B 的代价是 8 小时。我们想在不显式算出所有路径代价的前提下找出最低代价路径。可以高效地做到这一点：对每个节点，求出「从 A 到该节点的最低代价」。这些量可用消息传递从节点 A 起算出来。这个 message-passing algorithm 叫 min–sum algorithm（最小和算法），也叫 Viterbi algorithm（维特比算法）。

**Figure 16.12**：`[Figure 16.12：它演示的是 Ambridge 到 Bognor 的路线图——8 个城市节点 A, H, I, J, K, L, M, N, B 与带权有向边（权重 = 小时数）]`

为简洁起见，我们把「从节点 A 到节点 x 的最低代价路径的代价」简称为「x 的代价」。每个节点一旦知道了它所有可能前驱的代价，就可以把自己的代价广播给它的后继。我们手动走一遍算法。A 的代价是零。我们把这个消息传给 H 与 I。消息沿图中每条边传递时，都要加上该边的代价。于是 H 与 I 的代价分别是 4 与 1（图 16.13a）。同理，J 与 L 的代价分别是 6 与 2。但 K 呢？从边 H–K 过来的消息说「存在一条从 A 经 H 到 K、代价为 5 的路径」；而从边 I–K 我们又得知另一条代价为 3 的路径（图 16.13b）。min–sum 算法把 K 的代价取为这些值中的最小者（这就是那个「min」），并通过**只保留**边 I–K、剪掉其他指向 K 的边，记录下哪条是进入 K 的最小代价路线（图 16.13c）。图 16.13d 与 e 给出算法余下的两轮迭代，结果是存在一条从 A 到 B、代价为 6 的路径。

[若 min–sum 算法遇到 tie（并列），即到某节点的最低代价路径不止一条，那么它可以在这些路线中任选一条。]

<!-- ===== p258 ===== -->

我们可以从 B 回溯（backtracking），沿着幸存边的痕迹一路走回 A，从而恢复出这条最低代价路径。

> <span style="color:#1e8449;">**[重建说明]** 原文此句只写「backtracking from B … the lowest-cost path is」然后接图；具体路径名与逐段代价在文字层里**没有**（Figure 16.13 的边与标注是矢量图，抽取不到）。按正文给出的各轮代价——$d(A)=0$、$d(H)=4$、$d(I)=1$、$d(J)=6$、$d(L)=2$、$d(K)=3$、$d(B)=6$——重建为 **A–I–K–M–B**，逐段验算 $1 + 2 + 2 + 1 = 6$ 与 $d(B)=6$ 相符；但**中间节点 M 的入边归属无法从文字层复原**，此路径仅供参考，以原书 Figure 16.13e 为准。</span>

**Figure 16.13**：`[Figure 16.13：它演示的是 min–sum 消息传递算法的五轮迭代 (a)–(e)——逐轮算出到达各节点的代价，并剪掉非最省的入边，最终给出 A 到 B 的最低代价路线]`

#### Other applications of the min–sum algorithm（min–sum 算法的其他应用）

设想你管理一套从原材料经大量工序得到产品的生产流程。你想找出流程中的 critical path（关键路径），也就是那部分正在拖住生产的工序集合。如果关键路径上的任何工序能快一点，从原材料到产品的总时间就会缩短。一组工序的关键路径可以用 min–sum 算法求出。

在第 25 章，min–sum 算法将被用于纠错码的译码。

> <span style="color:#1e8449;">**[译注]** min–sum 与 sum–product 是同一个骨架的两种 semiring（半环）运算：把「加」换成「取最小」、把「乘」换成「加」，前向传播的形式完全不变。这个替换能成立的前提是**图无环**（或有确定的加工次序）；一旦有环且含负权边，min–sum 就会在环上不断「改进」下去而不终止。用图 16.12 验一遍：到 K 的两条入边给出 5 与 3，取小得 3，这正是 Dijkstra 的第一步松弛；全图跑完得 $d(B) = 6$，与正文一致。抽掉「取小」这一步（改成求和），你得到的是「路径计数」而非「最短路」——同一张图、同一套消息，答案从 6 变成 5 条路径。落点：本书 §16.6、§25.x（Viterbi 译码）、§42.9（神经网络的 TSP 方法）；6.006 的 Shortest Paths 讲次（Dijkstra 的松弛就是 min–sum 的原地版本）、Dynamic Programming 讲次（Viterbi = HMM 上的 DP）；6.042J 的 Partial orders 一节。</span>

### 16.4 Summary and related ideas（小结与相关思想）

有些全局函数具有 separability（可分离性）。例如「从 A 到 P 的路径数」可以分解为「从 A 到 M（P 左边那个点）的路径数」与「从 A 到 N（P 上方那个点）的路径数」之和。这类函数能用消息传递高效计算。

另一些函数则不具备这样的可分离性，例如：

1. 一支队伍中生日相同的士兵**对数**；
2. 身高相同（四舍五入到厘米）的士兵所构成的**最大组**的大小；
3. 一个旅行商访问队伍中每个士兵的最短回路长度。

机器学习的一项挑战，就是为这类问题寻找低代价的解法。「找出一个大的、彼此近似相等的变量子集」这个问题可以用神经网络方法解决（Hopfield and Brody, 2000；Hopfield and Brody, 2001）。旅行商问题的神经方法将在 §42.9 讨论。

### 16.5 Further exercises（进阶习题）

<span style="color:#2471a3;">**Exercise 16.3.**</span> `[exercise]` *Describe the asymptotic properties of the probabilities depicted in figure 16.11a, for a grid in a triangle of width and height $N$.*

> 中文话题：三角网格中「经过某点的概率」的渐近形状——中心高、边缘低，其轮廓在多维极限下趋于什么分布（提示：$\binom{n}{k}$ 的高斯近似）。

<span style="color:#2471a3;">**Exercise 16.4.**</span> `[exercise]` *In image processing, the integral image $I(x, y)$ obtained from an image $f(x, y)$ (where $x$ and $y$ are pixel coordinates) is defined by*

```math
I(x, y) \equiv \sum_{x' \le x} \sum_{y' \le y} f(x', y').
```

*Show that the integral image $I(x, y)$ can be efficiently computed by message passing. Show that, from the integral image, some simple functions of the image can be obtained. For example, give an expression for the sum of the image intensities $f(x, y)$ for all $(x, y)$ in a rectangular region extending from $(x_1, y_1)$ to $(x_2, y_2)$.*

> 中文话题：integral image（积分图）就是二维前缀和——可用两趟消息传递算出；矩形区域和用容斥原理一次查表即得。
>
> <span style="color:#1e8449;">**[重建说明]** 上式在原 PDF 的文字层里只剩 `I(x, y) ≡ \sum_x \sum_y`（上下标与 $f$ 全部丢失），我按 integral image 的通行定义重建为二维前缀和，并给可复算校验：取 $2\times2$ 图像 $f(1,1)=1$、$f(1,2)=2$、$f(2,1)=3$、$f(2,2)=4$（1-based 下标），则 $I(1,1)=1$、$I(1,2)=3$、$I(2,1)=4$、$I(2,2)=10$；矩形和公式 $I(x_2,y_2) - I(x_1-1, y_2) - I(x_2, y_1-1) + I(x_1-1, y_1-1)$ 在单格 $(2,2)$ 上给出 $10 - 3 - 4 + 1 = 4 = f(2,2)$ ✓，在整幅 $(1,1)$–$(2,2)$ 上（边界项按 $I(\cdot, 0) = I(0, \cdot) = 0$ 处理）给出 $10 - 0 - 0 + 0 = 10$ ✓。**本题的重建公式必须配 1-based 下标约定**，按此约定复算即可对上。</span>

<!-- ===== p259 ===== -->

### 16.6 Solutions（解答）

**Solution to exercise 16.1（书内 p244）。** 因为图 16.8 的网格里共有五条路径，它们在均匀采样下每条的概率都必须是 $1/5$。但基于公平抛硬币的策略产生的路径，其概率只能取 $1/2$ 的幂——而 $1/5$ 不是 $2$ 的负整数次幂。

**Solution to exercise 16.2（书内 p245）。** 要做出均匀随机游走，每一步都应当在每个岔口用一枚**不同**的偏硬币来选择，其偏置正比于该岔口两个选项上射来的**后向**消息。例如离开 A 之后的第一个选择：从东边过来的是消息「3」，从南边过来的是消息「2」，所以应当以概率 $3/5$ 向东、以概率 $2/5$ 向南。图 16.11b 里的路径就是这样生成的。

> <span style="color:#1e8449;">**[译注]** 解答 16.2 给出的是**精确**的均匀采样器，值得把它的正确性单独验一遍，因为它同时也是「拒绝采样不行、按局部比例就行」的分界例证。设某岔口的两个下游分支分别有 $b_E$、$b_S$ 条通往 B 的路径，则该点总路径数 $f \cdot (b_E + b_S)$，按比例走东分支的概率为 $b_E/(b_E + b_S)$ 时，「选中某条具体路径」的概率沿路逐段相乘恰好等于 $1/(\text{总路径数})$——在图 16.8 上复算：起点 $b_E = 3$、$b_S = 2$，走东后为 $3$ 条中的一条（$1/3$），故 $P = (3/5)(1/3) = 1/5$ ✓，与「五条路径等概率」一致。抽掉按后向消息加权这一步、改成逐岔口公平硬币（即习题 16.1），你会得到 $P = 2^{-k}$ 且 $k$ 随路径而变，采样**有偏**：走岔口多的那条路的路径概率低，最终分布偏离 $1/5$ 达 $1/4 - 1/5 = 1/20$ 这个量级以上。落点：本书 §16.2 与 §16.6；6.006 的 Dynamic Programming 讲次（后向消息即后缀 DP 表）；6.042J 的 Conditional probability 与 Independence 两节。</span>

<!-- ===== p260 ===== -->

## 第 17 章 Communication over Constrained Noiseless Channels（在受约束的无噪声信道上通信）

本章研究如何在一个 constrained noiseless channel（受约束的无噪声信道）上高效通信——所谓受约束信道，指输入字母表里的字符串并非都能被传过去。

我们用到第 16 章引入的想法：图的全局性质可以由局部的消息传递算法算出。

### 17.1 Three examples of constrained binary channels（三个受约束二元信道的例子）

受约束信道可由「哪些字符串被允许」的规则来定义。

<span style="color:#00838f;">**Example 17.1（Channel A）**</span> 在 Channel A 中，每个 1 后面必须至少跟一个 0。

Channel A：禁止出现子串 `11`。

作为这个模型的动机，考虑这样一个信道：1 用电磁能量脉冲表示，而产生这些脉冲的器件在发出一个脉冲之后需要一个时钟周期的 recovery time（恢复时间）才能发出下一个脉冲。

<span style="color:#00838f;">**Example 17.2（Channel B）**</span> Channel B 的规则是：所有 1 必须成组出现、每组至少两个；所有 0 也必须成组出现、每组至少两个。

Channel B：禁止出现 `101` 与 `010`。

作为这个模型的动机，考虑这样一个磁盘驱动器：相邻的比特被写在盘片表面同一条磁道上的相邻位置；0 与 1 用两种相反的磁化取向表示。`101` 与 `010` 这类串被禁止，是因为被相反取向的磁畴包围的**孤立**磁畴不稳定，于是 `101` 可能变成 `111` 之类。

<span style="color:#00838f;">**Example 17.3（Channel C）**</span> Channel C 的规则是：允许的最大 runlength（游程长度）为二，即每个符号最多重复一次。

Channel C：禁止出现 `111` 与 `000`。

> <span style="color:#1e8449;">**[原文缺失说明]** 上述三个例子后面各有一句「A valid string for this channel is …」，但**其后的示例字符串在文字层里完全丢失**（这三段示例串在原书中用特殊字体/图形排出，fitz 与 pdfplumber 抽取均未得到任何字符）。按纪律保留句子位置并明说无法复原，不臆造示例串；读者可按各例的禁用规则自行构造，例如 Channel A 的 `1001101010`、Channel B 的 `11001100`、Channel C 的 `00110011` 均为合法串（这是按规则**构造**的校验串，不是原文）。</span>
>
> <span style="color:#1e8449;">**[译注]** 这一节只是开头，但已经埋下全章的关键量：受约束信道的容量不是 $1$，而是 $\log_2 \lambda_{\max}$，其中 $\lambda_{\max}$ 是该信道**允许串的 adjacency matrix（邻接矩阵）的最大特征值**。用 Channel A 验一遍：状态取「上一个符号是 0」与「上一个符号是 1」，允许的转移是 $0\to 0$、$0\to 1$、$1\to 0$，矩阵 $\begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}$，其特征值 $\lambda = (1 \pm \sqrt{5})/2$，于是 capacity $= \log_2 \varphi \approx 0.6942$ 比特每信道符号——**比 1 少三成**。抽掉「用邻接矩阵谱半径算容量」这条路，你只能靠枚举长度为 $N$ 的合法串数 $N_N$ 再取 $\lim \frac{1}{N}\log_2 N_N$，$N = 20$ 时就有 $\varphi^{20}/\sqrt{5} \approx 6765$ 条要数，$N=40$ 时约 $1.66\times10^{8}$ 条——枚举立刻不可行。落点：本书 §17.2 起（容量与最大特征值）、§17.x 的 run-length-limited code（磁记录里的 RLL 码正是 Channel B/C 的实用编码）；Strang 线代第 6 章（特征值与对角化，$\lambda_{\max}$ 由 Perron 性质保证为正实数）；6.006 的 Dynamic Programming 讲次（$N_N$ 的递推就是 DP）。</span>
