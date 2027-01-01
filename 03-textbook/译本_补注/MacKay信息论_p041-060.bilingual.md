# MacKay · 第 2 章 Probability, Entropy, and Inference（概率、熵与推断）→ §2.3 尾 – §2.10

> <span style="color:#7f8c8d;">源书：David J.C. MacKay, *Information Theory, Inference, and Learning Algorithms*（Cambridge University Press, 2003）。本块对应原书 **p.29–p.48**，即切片 `Cover信息论_p041-060.pdf`（PDF 第 41–60 页）。
> 说明：文件名与目录名里的 "Cover" 是历史错标 —— 本切片不是 Cover & Thomas《Elements of Information Theory》，页眉 `http://www.inference.phy.cam.ac.uk/mackay/itila/` 可自证。</span>

> <span style="color:#7f8c8d;">术语约定：信息论专名一律保留英文（entropy / relative entropy / KL divergence / Jensen's inequality / likelihood / evidence / posterior / ensemble / typical set）。首现给中文短注，后文只用原词。公式块用 `math` fence，行内用单一美元定界，绝不使用双美元定界符。</span>

---

## 2.3 Forward probabilities and inverse probabilities（前向概率与逆概率）

<!-- ===== p041 ===== -->
> <span style="color:#7f8c8d;">p.41 ⇄ 书内 p.29</span>

> <span style="color:#c0392b;">**切勿说「data 的 likelihood」。永远说「parameters 的 likelihood」。likelihood function 不是概率分布。**</span>

（若你想提到某个 likelihood function 所关联的 data，可以说「parameters 在给定 data 下的 likelihood」。）

条件概率 $P(u \mid n_B, N)$ 称为 u 在给定 $n_B$ 下的 **posterior probability**（后验概率）。归一化常数 $P(n_B \mid N)$ 不依赖 u，所以当我们只想评估各替代假设 u 的相对概率时，它的取值并不重要。然而，在大多数稍有复杂度的 data-modelling 问题中，这个量会变得重要，而它被赋予了好几个名字：$P(n_B \mid N)$ 称为 **evidence**，或称 **marginal likelihood**（边缘似然）。

若用 $\theta$ 表示未知 parameters，$D$ 表示 data，$H$ 表示总体的 hypothesis space（假设空间），则一般方程

```math
P(\theta \mid D, H) = \frac{P(D \mid \theta, H)\,P(\theta \mid H)}{P(D \mid H)} \tag{2.27}
```

被写成

```math
\text{posterior} = \frac{\text{likelihood} \times \text{prior}}{\text{evidence}}. \tag{2.28}
```

### Inverse probability and prediction（逆概率与预测）

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 2.6（例 2.6，续）</span>

仍假设 Bill 在 $N = 10$ 次抽取中观察到 $n_B = 3$ 个黑球，让 Fred 从同一个坛中再抽一个球。下一个抽出的球是黑球的概率是多少？〔你应当利用图 2.6 中的 posterior probabilities。〕

**Solution（解答）。** 由 sum rule（求和规则），

```math
P(\text{ball}_{N+1}\ \text{is black} \mid n_B, N) = \sum_u P(\text{ball}_{N+1}\ \text{is black} \mid u, n_B, N)\,P(u \mid n_B, N). \tag{2.29}
```

因为球是从选定的坛中**有放回**地抽出的，所以无论 $n_B$ 与 $N$ 是什么，概率 $P(\text{ball}_{N+1}\ \text{is black} \mid u, n_B, N)$ 就是 $f_u = u/10$。于是

```math
P(\text{ball}_{N+1}\ \text{is black} \mid n_B, N) = \sum_u f_u\,P(u \mid n_B, N). \tag{2.30}
```

代入图 2.6 给出的 $P(u \mid n_B, N)$ 数值，我们得到

```math
P(\text{ball}_{N+1}\ \text{is black} \mid n_B = 3, N = 10) = 0.333. \tag{2.31}
```

∎

**Comment（评注）。** 注意这个用概率论做出的预测，与统计学中流行的做法之间的差别：后者先挑出最可信的单个假设（在此例中就是「坛是 $u = 3$ 号坛」），再假定该假设为真去作预测（那会给出下一个球为黑球的概率 0.3）。正确的预测是**把不确定性考虑进去**的预测 —— 通过对假设 u 的可能取值做 marginalization（边缘化）而得到。这里的边缘化导致预测略微更温和、更不极端。

<!-- ===== p042 ===== -->
> <span style="color:#7f8c8d;">p.42 ⇄ 书内 p.30</span>

### Inference as inverse probability（把推断看作逆概率）

现在考虑下面这道练习，它具有一次简单科学研究的性质。

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 2.7（例 2.7）</span>

Bill 把一枚弯曲的硬币（bent coin）掷 $N$ 次，得到一串正面与反面。我们假设这枚硬币出现正面的概率为 $f_H$；我们并不知道 $f_H$。若 $N$ 次投掷中出现了 $n_H$ 次正面，那么 $f_H$ 的概率分布是什么？（例如 $N$ 可能是 10，$n_H$ 可能是 3；或者，在大量投掷之后，我们可能有 $N = 300$ 而 $n_H = 29$。）在给定 $N$ 次投掷中出现 $n_H$ 次正面的条件下，第 $N+1$ 次结果为正面概率是多少？

> <span style="color:#7f8c8d;">此处的 $P(f)$ 表示概率**密度**（probability density），而不是概率分布。</span>

与例 2.6（p.27）不同，这个问题含有一个主观成分。如果按「概率是随机变量的频率」这一受限的概率定义，本例与十一坛问题并不相同。坛号 u 是随机变量，而硬币的 bias $f_H$ 通常不会被叫作随机变量 —— 它只是一个我们感兴趣的、固定但未知的参数。可是例 2.6 与例 2.7 难道不具有本质上的相似性吗？〔尤其是当 $N = 10$、$n_H = 3$ 的时候！〕

要解例 2.7，我们必须对硬币的 bias $f_H$ 可能是什么做出某个假设。这个定义在 $f_H$ 上的 **prior probability distribution**（先验概率分布）$P(f_H)$，对应十一坛问题里定义在 u 上的 prior。在那个例子中，友好的题目定义直接给出了 $P(u)$。而在现实生活中，我们必须靠假设来指定 priors；这些假设将是主观的，而我们的答案将依赖于它们。对我们 generative model（生成模型）里的其他概率，也完全可以说同样的话。例如，我们假设球是从坛中**独立**抽出的；但 Fred 抽球的动作并不完全随机，序列里难道不可能存在相关性吗？确实可能存在，所以连我们使用的 likelihood function 也依赖于假设。在真实的数据建模问题中，**priors 是主观的，likelihoods 也是主观的。**

我们现在用 $P(\cdot)$ 既表示连续变量上的概率密度，也表示离散变量上的概率，以及逻辑命题的概率。连续变量 $v$ 落在数值 $a$ 与 $b$ 之间（其中 $b > a$）的概率，定义为 $\int_a^b \mathrm{d}v\,P(v)$。量 $P(v)\,\mathrm{d}v$ 是无量纲的。密度 $P(v)$ 则是有量纲的量，其量纲与 $v$ 的量纲互为倒数 —— 这与无量纲的离散概率形成对照。看到概率密度大于 1 时不要惊讶。这是正常的，没有任何问题，只要对任意区间 $(a, b)$ 都有 $\int_a^b \mathrm{d}v\,P(v) \le 1$ 即可。

条件概率密度与联合概率密度的定义方式，与条件概率、联合概率完全一样。

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 2.8. <span style="color:#7f8c8d;">[2]</span>

Assuming a uniform prior on $f_H$, $P(f_H) = 1$, solve the problem posed in example 2.7 (p.30). Sketch the posterior distribution of $f_H$ and compute the probability that the $N+1$th outcome will be a head, for

(a) $N = 3$ and $n_H = 0$;
(b) $N = 3$ and $n_H = 2$;
(c) $N = 10$ and $n_H = 3$;
(d) $N = 300$ and $n_H = 29$.

You will find the beta integral useful:

```math
\int_0^1 \mathrm{d}p_a\; p_a^{F_a}(1-p_a)^{F_b} = \frac{\Gamma(F_a+1)\,\Gamma(F_b+1)}{\Gamma(F_a+F_b+2)} = \frac{F_a!\,F_b!}{(F_a+F_b+1)!}. \tag{2.32}
```

<!-- ===== p043 ===== -->
> <span style="color:#7f8c8d;">p.43 ⇄ 书内 p.31</span>

（接上题）回头看例 2.6（p.27）与方程 (2.31)，也许同样会让你有所启发。

人们有时会把「给未知参数（如 $f_H$）指定一个 prior distribution」与「对该参数的取值做出初始猜测」混为一谈。但 $f_H$ 上的 prior $P(f_H)$ 并不是「起初我猜 $f_H = 1/2$」这样一个简单的陈述。prior 是定义在 $f_H$ 上的概率**密度**，它规定了「$f_H$ 落在任意区间 $(f, f+\delta f)$ 内」这件事的先验置信度（prior degree of belief）。完全可能出现这样的情况：我们对 $f_H$ 的 prior 关于 1/2 对称，于是 $f_H$ 在 prior 下的均值为 1/2。在这种情况下，第一次投掷的 predictive distribution（预测分布）$x_1$ 确实会是

```math
P(x_1 = \text{head}) = \int \mathrm{d}f_H\, P(f_H)\,P(x_1 = \text{head} \mid f_H) = \int \mathrm{d}f_H\, P(f_H)\, f_H = 1/2. \tag{2.33}
```

但对后续各次投掷的预测，将依赖**整个** prior distribution，而不仅是它的均值。

### Data compression and inverse probability（数据压缩与逆概率）

考虑下面这个任务。

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 2.9（例 2.9）</span>

写一个能压缩如下二进制文件的计算机程序：

```
0000000000000000000010010001000000100000010000000000000000000000000000000000001010000000000000110000
1000000000010000100000000010000000000000000000000100000000000000000100000000011000001000000011000100
0000000001001000000000010001000000000000000011000000000000000000000000000010000000000000000100000000
```

所示字符串中含有 $n_1 = 29$ 个 1 与 $n_0 = 271$ 个 0。

直观上，压缩之所以有效，是因为它利用了文件的可预测性。在此例中，该文件的信源似乎更**倾向**于发出 0 而不是 1。一个能压缩这个文件的数据压缩程序，必然隐含地或明确地在回答这个问题：「这个文件中下一个字符是 1 的概率是多少？」

你觉得这个问题在性质上与例 2.7（p.30）相似吗？我觉得是。本书的主题之一是：**数据压缩与数据建模是同一件事**，两者都应当像例 2.6 的坛子那样，用 inverse probability（逆概率）来处理。例 2.9 在第 6 章解决。

### The likelihood principle（likelihood 原理）

请先解下面两道练习。

[Figure 2.7：例 2.10 的两个坛子示意图 —— 坛 A 与坛 B，每坛三个球，颜色构成不同，框内标注 `A  B`]

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 2.10（例 2.10）</span>

坛 A 中含有三个球：一个黑球、两个白球；坛 B 中含有三个球：两个黑球、一个白球。随机选定其中一个坛，并抽出一个球。抽出的球是黑球。所选之坛为坛 A 的概率是多少？

[Figure 2.8：例 2.11 的两个坛子示意图 —— 坛 A 五个球（`p g c s ...` 等色名标注）、坛 B 五百个球，颜色多样]

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 2.11（例 2.11）</span>

坛 A 中含有五个球：一个黑球、两个白球、一个绿球、一个粉球；坛 B 中含有五百个球：二百个黑球、一百个白球、50 个黄球、40 个青球、30 个赭球、25 个绿球、25 个银球、20 个金球、10 个紫球。〔A 的球中有五分之一是黑球；B 的球中有五分之二是黑球。〕随机选定其中一个坛，并抽出一个球。抽出的球是黑球。此坛为坛 A 的概率是多少？

<!-- ===== p044 ===== -->
> <span style="color:#7f8c8d;">p.44 ⇄ 书内 p.32</span>

你对两个答案注意到了什么？它们的答案是否依赖于每个坛的详细构成？

**其他可能结果及其概率的细节是无关的。** 唯一要紧的是「实际发生的那个结果（这里是抽到黑球）」在不同假设下的概率。我们只需要知道 **likelihood**，即「已发生之 data 的概率如何随假设而变化」。这条关于推断的简单规则，称为 **likelihood principle**（likelihood 原理）。

#### <span style="color:#2471a3;">**[definition]**</span> <span style="color:#c0392b">The likelihood principle（likelihood 原理）</span>

给定 data $d$ 关于 parameters $\theta$ 的 generative model $P(d \mid \theta)$，并且已经观察到一个具体结果 $d_1$，那么**所有推断与预测都应当只依赖于函数 $P(d_1 \mid \theta)$**。

> <span style="color:#00838f;">尽管这条原理如此简单，许多经典统计方法却违反了它。</span>

### 2.4 Definition of entropy and related functions（熵及相关函数的定义）

结果 $x$ 的 **Shannon information content**（香农信息量）定义为

```math
h(x) = \log_2 \frac{1}{P(x)}. \tag{2.34}
```

它以 **bits** 为度量单位。〔「bit」一词也用来表示取值 0 或 1 的变量；希望上下文总能澄清这里指的是两种含义中的哪一种。〕

在接下来的几章里，我们将确立：$h(a_i)$ 确实是事件 $x = a_i$ 的信息量的一个自然度量。到那时，我们会把这个量的名字简称为「the information content」。

表 2.9 的第四列给出了「从一份英文文档中随机取一个字符」时 27 个可能结果的 Shannon information content。结果 $x = z$ 的 Shannon information content 为 10.4 bits，而 $x = e$ 的为 3.5 bits。

#### <span style="color:#2471a3;">**[definition]**</span> <span style="color:#c0392b">Entropy（熵）</span>

**ensemble**（系综）$X$ 的 **entropy** 定义为结果的平均 Shannon information content：

```math
H(X) \equiv \sum_{x \in \mathcal{A}_X} P(x) \log \frac{1}{P(x)}, \tag{2.35}
```

其中约定：当 $P(x) = 0$ 时取 $0 \times \log 1/0 \equiv 0$，因为 $\lim_{\theta \to 0^+} \theta \log 1/\theta = 0$。

与 information content 一样，entropy 也以 bits 度量。

在方便时，我们也可以把 $H(X)$ 写成 $H(\mathbf{p})$，其中 $\mathbf{p}$ 是向量 $(p_1, p_2, \ldots, p_I)$。$X$ 的 entropy 的另一个名字是 $X$ 的 **uncertainty**（不确定性）。

<span style="color:#1e8449;">**[译注]**</span> **entropy 测的是「不确定性」，不是「信息量」——而 $h(x)=\log_2\frac{1}{P(x)}$ 里的 log 是从一条加法要求里逼出来的**

$h(x)$ 的定义式里那个 log 不是习惯，是唯一解。要求三条：① 越稀有的事件信息越多（$h$ 关于 $P$ 单调递减）；② **独立事件的信息量相加**——收到「A 发生」和「B 发生」两条独立消息，总 bit 数应等于各自 bit 数之和；③ 连续性。独立意味着 $P(A,B)=P(A)P(B)$，而只有对数能把乘法变成加法：$h(A,B)=\log\frac{1}{P(A)P(B)}=\log\frac{1}{P(A)}+\log\frac{1}{P(B)}$。换成 $1/P$ 或 $1/P^2$ 这类任何非 log 的单调函数，②立刻崩，于是「两段独立通信的带宽相加」这条工程事实在模型里无法表达，后面所有流码、信道容量的推导都失去可加骨架。反过来，$H(X)$ 取 $h$ 的期望，也不是审美选择：期望是唯一使「分阶段生成」的 log 可加性向下传递的聚合方式（见 §2.5 那条注）。

注意本节的用词：Boyd 的书里没有 entropy，MacKay 在这里给的第二个名字是 **uncertainty**，不是「信息量」。这个区分在两处显形：$H$ 是 ensemble 的属性（对整个分布取平均），$h(x)$ 才是单个结果的；而 $H$ 在 $P$ 均匀时取最大 $\log|\mathcal{A}_X|$——「最大不确定性」造句成立，「最大信息量」造句不成立（均匀分布恰恰什么都没告诉你）。

约定 $0\log\frac10\equiv0$ 值得单独点出：它不是魔改，而是 $g(\theta)=\theta\log\frac1\theta$ 在 $\theta\to0^+$ 时的极限，即把 $g$ 连续延拓到 $0$。抽掉这个约定，任何有零概率结果的 ensemble 的 entropy 都变成"未定义"，而实际分布普遍带零项（如 $P(x)=\frac12,\frac14,\frac14,0$），公式 (2.35) 会处处不可用。这和 Thomson 里「函数在开集上连续即可延拓到边界点」是同一件事，只是这里延拓点是 $0$ 而不是区间端点。

坐标：§2.4（书页 32，PDF 44；译文页标记 `p.44 ⇄ 书内 p.32`），式 (2.34)(2.35)；唯一性公理的完整版见 Cover & Thomas《Elements of Information Theory》§2.1 Theorem 2.1.1（三条公理 ⟹ $H$ 唯一到常数倍）。挂载：6.042J 对数把乘法化加法、期望的线性；Thomson 实分析极限与连续延拓。


#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 2.12（例 2.12）</span>

在英文文档中随机选取一个字母，其 entropy 约为 4.11 bits（假定其概率如表 2.9 所示）。我们把这个数算出来，靠的是在概率分布 $p_i$（表第三列）下对 $\log 1/p_i$（表第四列）取平均。

| $i$ | $a_i$ | $p_i$ | $h(p_i)$ |
|:--:|:--:|:--:|:--:|
| 1 | a | .0575 | 4.1 |
| 2 | b | .0128 | 6.3 |
| 3 | c | .0263 | 5.2 |
| 4 | d | .0285 | 5.1 |
| 5 | e | .0913 | 3.5 |
| 6 | f | .0173 | 5.9 |
| 7 | g | .0133 | 6.2 |
| 8 | h | .0313 | 5.0 |
| 9 | i | .0599 | 4.1 |
| 10 | j | .0006 | 10.7 |
| 11 | k | .0084 | 6.9 |
| 12 | l | .0335 | 4.9 |
| 13 | m | .0235 | 5.4 |
| 14 | n | .0596 | 4.1 |
| 15 | o | .0689 | 3.9 |
| 16 | p | .0192 | 5.7 |
| 17 | q | .0008 | 10.3 |
| 18 | r | .0508 | 4.3 |
| 19 | s | .0567 | 4.1 |
| 20 | t | .0706 | 3.8 |
| 21 | u | .0334 | 4.9 |
| 22 | v | .0069 | 7.2 |
| 23 | w | .0119 | 6.4 |
| 24 | x | .0073 | 7.1 |
| 25 | y | .0164 | 5.9 |
| 26 | z | .0007 | 10.4 |
| 27 | - | .1928 | 2.4 |
| | | $\sum_i p_i \log_2 \frac{1}{p_i}$ | 4.1 |

<span style="color:#7f8c8d;">Table 2.9 ── 从英文文档中随机取一字符时，各结果 a–z 与空格（-）的 Shannon information content（原书 Table 2.9）。</span>

<!-- ===== p045 ===== -->
> <span style="color:#7f8c8d;">p.45 ⇄ 书内 p.33</span>

我们现在来记下 entropy 函数的一些性质。

- $H(X) \ge 0$，等号成立当且仅当（iff）某个 $i$ 有 $p_i = 1$。〔「iff」意为「if and only if」（当且仅当）。〕
- 当 $\mathbf{p}$ 为均匀分布时，entropy 取最大值：

```math
H(X) \le \log(|\mathcal{A}_X|) \quad \text{with equality iff } p_i = 1/|\mathcal{A}_X| \text{ for all } i. \tag{2.36}
```

> <span style="color:#7f8c8d;">记号说明：竖线「$|\cdot|$」有两种含义。若 $\mathcal{A}_X$ 是集合，则 $|\mathcal{A}_X|$ 表示 $\mathcal{A}_X$ 中元素的个数；若 $x$ 是数，则 $|x|$ 表示 $x$ 的绝对值。</span>

**redundancy**（冗余度）度量的是 $H(X)$ 与其最大可能值 $\log(|\mathcal{A}_X|)$ 之间的相对差。$X$ 的 redundancy 为：

```math
1 - \frac{H(X)}{\log |\mathcal{A}_X|}. \tag{2.37}
```

本书不会用到「redundancy」，所以我没有给它指定符号。

$X, Y$ 的 **joint entropy**（联合熵）为：

```math
H(X, Y) = \sum_{xy \in \mathcal{A}_X \mathcal{A}_Y} P(x, y) \log \frac{1}{P(x, y)}. \tag{2.38}
```

对**独立**随机变量，entropy 是可加的：

```math
H(X, Y) = H(X) + H(Y) \quad \text{iff } P(x, y) = P(x)P(y). \tag{2.39}
```

到目前为止，我们对 information content 的定义只适用于有限集合 $\mathcal{A}_X$ 上的离散概率分布。这些定义可以推广到无限集，尽管此时 entropy 可能是无限的。连续集上概率密度的情形将在 §11.3 讨论。与 entropy 有关的其他重要定义与练习，将在 §8.1 陆续出现。

### 2.5 Decomposability of the entropy（entropy 的可分解性）

entropy 函数满足一条递归性质，计算 entropies 时非常有用。为方便起见，我们将把记号放宽一些，从而可以把 $H(X)$ 写成 $H(\mathbf{p})$，其中 $\mathbf{p}$ 是与 ensemble $X$ 相关联的概率向量。

先用一个例子说明这条性质。设想随机变量 $x \in \{0, 1, 2\}$ 是这样产生的：先掷一枚公平硬币，决定 $x$ 是否为 0；然后，若 $x$ 不为 0，再掷一次公平硬币，决定 $x$ 取 1 还是 2。$x$ 的概率分布为

```math
P(x = 0) = \frac{1}{2}; \qquad P(x = 1) = \frac{1}{4}; \qquad P(x = 2) = \frac{1}{4}. \tag{2.40}
```

$X$ 的 entropy 是多少？我们可以暴力地算出来：

```math
H(X) = \tfrac{1}{2}\log 2 + \tfrac{1}{4}\log 4 + \tfrac{1}{4}\log 4 = 1.5; \tag{2.41}
```

也可以用下面的分解，其中 $x$ 的取值是**逐步**揭示的。设想先得知 $x$ 是否为 0，然后，若 $x$ 不为 0，再得知它取的是哪个非零值。「$x$ 是否为 0」这一揭示，等价于

<!-- ===== p046 ===== -->
> <span style="color:#7f8c8d;">p.46 ⇄ 书内 p.34（接上页：跨页句子在此继续）</span>

揭示一个概率分布为 $\{1/2, 1/2\}$ 的二元变量。这次揭示的 entropy 为 $H(1/2, 1/2) = \tfrac{1}{2}\log 2 + \tfrac{1}{2}\log 2 = 1$ bit。若 $x$ 不为 0，我们随后得知第二次掷币的结果。这同样是一个概率分布为 $\{1/2, 1/2\}$ 的二元变量，其 entropy 也是 1 bit。然而我们只有一半的时候才会经历第二次揭示，所以 entropy 可以写成：

```math
H(X) = H(1/2, 1/2) + \tfrac{1}{2}\,H(1/2, 1/2). \tag{2.42}
```

推广之，我们对任意概率分布 $\mathbf{p} = \{p_1, p_2, \ldots, p_I\}$ 的 entropy 所做的观察是：

```math
H(\mathbf{p}) = H(p_1, 1-p_1) + (1-p_1)\,H\!\left(\frac{p_2}{1-p_1}, \frac{p_3}{1-p_1}, \ldots, \frac{p_I}{1-p_1}\right). \tag{2.43}
```

写成公式时，这条性质显得遗憾地丑陋；然而它其实是一条简单的性质，而且是一条你应当用起来的性质。

<span style="color:#1e8449;">**[译注]**</span> **可分解性 $H(X,Y)=H(X)+H(Y|X)$ 是概率链式法则在 log 下变成加法——它是所有 sequential 算法的合法性来源**

概率侧的事实是 $P(x,y)=P(x)P(y\,|\,x)$。取 $-\log$ 后乘法变加法，于是
$$H(X,Y)=\sum_{x,y}P(x,y)\log\frac{1}{P(x)P(y|x)}=H(X)+\sum_x P(x)\sum_y P(y|x)\log\frac{1}{P(y|x)}=H(X)+H(Y|X).$$
(2.42) 那个三分支例子只是这条恒等式在 $x\in\{0,1,2\}$ 上的特例：$H(\frac12,\frac14,\frac14)=1+\frac12\cdot 1=1.5$。别把它当技巧，它是「按阶段生成」这个建模结构与「按阶段编码」这个算法结构之间的桥：只要数据确实是分阶段产生的（先掷硬币决定是不是 0，再掷一次决定 1 还是 2），entropy 就自动按阶段相加，于是编码器可以逐阶段分配码字长度而不损失最优性。

抽掉它，一切 sequential 算法退化成枚举：Huffman 的分块构造（§5.5）无法论证最优、arithmetic coding（§6.2）无法逐符号更新区间、HMM 的 forward 算法无法线性递推、「按 token 计算 per-token loss 再相加等于整句的 $-\log P$」这条训练时的记账规则也不成立。做语言模型时你在 loss 上除以 token 数，用的正是这条可加性。

挂载：6.042J 条件概率链式法则 $P(A\cap B)=P(A)P(B|A)$（同一恒等式，只是取了对数）；6.006 动态规划的最优子结构（「整体最优 = 阶段最优之和」在这里是精确等式，不是不等式，所以比 DP 的论证更强）。

坐标：§2.5（书页 33–34，PDF 45–46），式 (2.40)–(2.42)；一般形式即 chain rule for entropy，MacKay 在 §8.1（书页 141+，PDF 153+）再次使用。


再进一步推广，对任意 $m$，entropy 都具有下述性质：

```math
\begin{aligned}
H(\mathbf{p}) ={}& H\big[(p_1 + p_2 + \cdots + p_m),\ (p_{m+1} + p_{m+2} + \cdots + p_I)\big] \\
&+ (p_1 + \cdots + p_m)\,H\!\left(\frac{p_1}{p_1 + \cdots + p_m}, \ldots, \frac{p_m}{p_1 + \cdots + p_m}\right) \\
&+ (p_{m+1} + \cdots + p_I)\,H\!\left(\frac{p_{m+1}}{p_{m+1} + \cdots + p_I}, \ldots, \frac{p_I}{p_{m+1} + \cdots + p_I}\right).
\end{aligned} \tag{2.44}
```

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 2.13（例 2.13）</span>

一个信源从字母表 $\mathcal{A} = \{0, 1, \ldots, 9, \mathrm{a}, \mathrm{b}, \ldots, \mathrm{z}\}$ 中产生一个字符 $x$：以概率 $1/3$，$x$ 是数字（$0, \ldots, 9$）；以概率 $1/3$，$x$ 是元音（a, e, i, o, u）；以概率 $1/3$，它是 21 个辅音之一。所有数字等概率，元音与辅音亦然。估计 $X$ 的 entropy。

**Solution（解答）。**

```math
\log 3 + \tfrac{1}{3}(\log 10 + \log 5 + \log 21) = \log 3 + \tfrac{1}{3}\log 1050 \approx \log 30 \ \text{bits}.
```

∎

### 2.6 Gibbs' inequality（Gibbs 不等式）

> <span style="color:#7f8c8d;">Leibler 里的「ei」读法与 heist 中的相同。</span>

定义在同一字母表 $\mathcal{A}_X$ 上的两个概率分布 $P(x)$ 与 $Q(x)$ 之间的 **relative entropy**（相对熵），或称 **Kullback–Leibler divergence**（KL 散度），为

```math
\mathrm{D}_{\mathrm{KL}}(P\,\|\,Q) = \sum_x P(x) \log \frac{P(x)}{Q(x)}. \tag{2.45}
```

relative entropy 满足 **Gibbs' inequality**（Gibbs 不等式）

```math
\mathrm{D}_{\mathrm{KL}}(P\,\|\,Q) \ge 0 \tag{2.46}
```

且等号仅在 $P = Q$ 时成立。注意：一般而言，交换分布 $P$ 与 $Q$ 时 relative entropy 并不对称 —— 通常 $\mathrm{D}_{\mathrm{KL}}(P\,\|\,Q) \ne \mathrm{D}_{\mathrm{KL}}(Q\,\|\,P)$，所以 $\mathrm{D}_{\mathrm{KL}}$ 尽管有时被叫作「KL distance」（KL 距离），严格说来并不是一种距离。relative entropy 在 pattern recognition（模式识别）、neural networks（神经网络）以及信息论中都很重要。

Gibbs 不等式很可能是本书中最重要的不等式。它以及许多其他不等式，都可以借助 **convexity**（凸性）这一概念来证明。

<span style="color:#1e8449;">**[译注]**</span> **Gibbs 不等式是全书唯一的「不等式母机」——一行证明，抽掉它四条结论同时崩**

证明只要一行，用的是 $\log$ 的凹性（Jensen）：$-\mathrm{D}_{\mathrm{KL}}(P\|Q)=\sum_x P(x)\log\frac{Q(x)}{P(x)}\le\log\sum_x P(x)\frac{Q(x)}{P(x)}=\log 1=0$。注意 $\sum_x Q(x)=1$ 正是这一步的落脚点——没有「两边同字母表、概率和都为 1」，不等式不成立（$Q$ 不是概率分布时 $D_{KL}$ 可以为负）。

抽掉它，这几条立刻失去依据：① $H(X)\le\log|\mathcal{A}_X|$，等号仅在均匀分布取到——即「最大熵 = 均匀」，这是最大熵建模、Jaynes 一切推断的出发点；② 任何「给定约束求最大 entropy 分布」的求解失去最优性证书（只能用 Lagrange 乘子算出驻点，却无法证明它是全局最大；反过来有 Gibbs 就能给对偶间隙）；③ 变分推断的 ELBO 单调上升（EM 每次迭代不降的证明全靠 $D_{KL}\ge0$）；④ Huffman / arithmetic code 的平均码长 $\ge H$ 这条下界（见 §5.1）。

还有一个必须记清的性质：$D_{KL}$ **不对称、不满足三角不等式**，所以它是 divergence 而不是 metric。这与 6.042J 里等价关系三条件（自反、对称、传递）的分界线完全一致：把 $\mathrm{D}_{\mathrm{KL}}$ 当距离用，就会写出「$d(p,q)=d(q,p)$」的错误推理（$D_{KL}(P\|Q)\ne D_{KL}(Q\|P)$ 是最常见的坑）；它在 $P=Q$ 时为 0，但"为 0 则相等"这条成立靠的是 Gibbs 不等式本身，不是定义。

坐标：§2.6（书页 34–35，PDF 46–47），式 (2.45)(2.46)；Jensen 证明在 §2.7 之后（书页 37，PDF 49；译文行 931 附近「我们用 Jensen's inequality 来证明 Gibbs' inequality」）；$H\le\log|\mathcal{A}|$ 与 Huffman 下界见 §5.1（书页 89+，PDF 101+）。挂载：6.042J 等价关系与度量的区别；Boyd《凸优化》§3.1.3 一阶条件与 §3.1.8 Jensen 不等式。


<!-- ===== p047 ===== -->
> <span style="color:#7f8c8d;">p.47 ⇄ 书内 p.35</span>

### 2.7 Jensen's inequality for convex functions（凸函数的 Jensen 不等式）

「convex」与「concave」这两个词可以按「convex-smile」（凸＝微笑）与「concave-frown」（凹＝皱眉）来记。这套命名有有益的冗余性：人可能忘记 convex 与 concave 哪个朝上，但把微笑与皱眉搞混要难得多。

#### <span style="color:#2471a3;">**[definition]**</span> <span style="color:#c0392b">Convex functions（凸函数）</span>

若函数 $f(x)$ 在 $(a, b)$ 上的每一条弦都位于函数图像**上方**（如图 2.10 所示），则称 $f(x)$ 在 $(a, b)$ 上是 **convex** 的；也就是说，对一切 $x_1, x_2 \in (a, b)$ 与 $0 \le \lambda \le 1$，都有

```math
f(\lambda x_1 + (1-\lambda)x_2) \le \lambda f(x_1) + (1-\lambda)f(x_2). \tag{2.47}
```

若对一切 $x_1, x_2 \in (a, b)$，上式仅在 $\lambda = 0$ 与 $\lambda = 1$ 时取等号，则称 $f$ 是 **strictly convex**（严格凸）的。

对 concave（凹函数）与 strictly concave（严格凹函数），定义类似。

一些 strictly convex 函数：

- $x^2$、$\mathrm{e}^{x}$ 与 $\mathrm{e}^{-x}$（对一切 $x$）；
- $\log(1/x)$ 与 $x \log x$（对 $x > 0$）。

[Figure 2.10：凸性定义示意图 —— 曲线上两点 $(x_1, f(x_1))$、$(x_2, f(x_2))$ 连成弦，弦在曲线上方；图中标注 $\lambda f(x_1) + (1-\lambda)f(x_2)$、$f(x^*)$、$x^* = \lambda x_1 + (1-\lambda)x_2$]

[Figure 2.11：几个凸函数的曲线图 —— 依次为 $x^2$、$\mathrm{e}^{-x}$、$\log \frac{1}{x}$、$x \log x$，横轴取 $-1$ 到 $3$ 区间]

#### <span style="color:#2471a3;">**[theorem]**</span> <span style="color:#c0392b">Jensen's inequality（Jensen 不等式）</span>

若 $f$ 是 convex function，$x$ 是随机变量，则

```math
\mathbb{E}\left[f(x)\right] \ge f\left(\mathbb{E}[x]\right), \tag{2.48}
```

其中 $\mathbb{E}$ 表示 expectation（期望）。若 $f$ 是 strictly convex 的，且 $\mathbb{E}\left[f(x)\right] = f(\mathbb{E}[x])$，则随机变量 $x$ 是常数。

对 concave function，Jensen's inequality 也可以改写，只需把不等号方向反转。

Jensen's inequality 有一个物理版本，如下所述。

> <span style="color:#00838f;">若把一组质量 $p_i$ 放在凸曲线 $f(x)$ 上的位置 $(x_i, f(x_i))$ 处，那么这些质量的质心（centre of gravity）位于 $\left(\mathbb{E}[x], \mathbb{E}[f(x)]\right)$，它落在曲线**上方**。</span>

[Figure 2.10 右侧标注：Centre of gravity（质心）]

若这还不能说服你，那么不妨做下面这道练习。

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 2.14. <span style="color:#7f8c8d;">[2, p.41]</span>

Prove Jensen's inequality.

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 2.15（例 2.15）</span>

三个正方形的平均面积 $\bar{A} = 100\ \mathrm{m}^2$，它们边长的平均值为 $\bar{l} = 10\ \mathrm{m}$。关于这三个正方形中最大的那个，能说什么？〔用 Jensen's inequality。〕

**Solution（解答）。** 设 $x$ 为正方形的边长，并令 $x$ 在三条边长 $l_1, l_2, l_3$ 上各取概率 $1/3$。于是我们掌握的信息是 $\mathbb{E}[x] = 10$ 与 $\mathbb{E}[f(x)] = 100$，其中 $f(x) = x^2$ 是把边长映射为面积的函数。这是一个 strictly convex function。我们注意到等号 $\mathbb{E}[f(x)] = f(\mathbb{E}[x])$ 竟然成立，因此 $x$ 是常数，三条边长必然全部相等。最大正方形的面积为 $100\ \mathrm{m}^2$。∎

<!-- ===== p048 ===== -->
> <span style="color:#7f8c8d;">p.48 ⇄ 书内 p.36</span>

### Convexity and concavity also relate to maximization（凸性与凹性也关系到取极大值）

若 $f(\mathbf{x})$ 是 concave 的，且存在某点使

```math
\frac{\partial f}{\partial x_k} = 0 \quad \text{for all } k, \tag{2.49}
```

则 $f(\mathbf{x})$ 在该点取得最大值。

**逆命题不成立**：若 concave 的 $f(\mathbf{x})$ 在某 $\mathbf{x}$ 处取最大值，未必有那里的梯度 $\nabla f(\mathbf{x})$ 等于零。例如 $f(x) = -|x|$ 在 $x = 0$ 处取最大值，而其导数在该处未定义；又如对概率 $p \in (0, 1)$，$f(p) = \log(p)$ 在取值范围的边界 $p = 1$ 处取最大值，那里 $\mathrm{d}f(p)/\mathrm{d}p = 1$。

### 2.8 Exercises（习题）

#### Sums of random variables（随机变量之和）

> <span style="color:#7f8c8d;">这道练习意在帮你思考 central-limit theorem（中心极限定理）：它说的是，若独立随机变量 $x_1, x_2, \ldots, x_N$ 具有均值 $\mu_n$ 与有限方差 $\sigma_n^2$，则在 $N$ 很大时，和 $\sum_n x_n$ 的分布趋于均值 $\sum_n \mu_n$、方差 $\sum_n \sigma_n^2$ 的正态（Gaussian）分布。</span>

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 2.16. <span style="color:#7f8c8d;">[3, p.41]</span>

(a) Two ordinary dice with faces labelled $1, \ldots, 6$ are thrown. What is the probability distribution of the sum of the values? What is the probability distribution of the absolute difference between the values?

(b) One hundred ordinary dice are thrown. What, roughly, is the probability distribution of the sum of the values? Sketch the probability distribution and estimate its mean and standard deviation.

(c) How can two cubical dice be labelled using the numbers $\{0, 1, 2, 3, 4, 5, 6\}$ so that when the two dice are thrown the sum has a uniform probability distribution over the integers $1$–$12$?

(d) Is there any way that one hundred dice could be labelled with integers such that the probability distribution of the sum is uniform?

#### Inference problems（推断问题）

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 2.17. <span style="color:#7f8c8d;">[2, p.41]</span>

If $q = 1 - p$ and $a = \ln p/q$, show that

```math
p = \frac{1}{1 + \exp(-a)}. \tag{2.50}
```

Sketch this function and find its relationship to the hyperbolic tangent function $\tanh(u) = \dfrac{\mathrm{e}^{u} - \mathrm{e}^{-u}}{\mathrm{e}^{u} + \mathrm{e}^{-u}}$.

It will be useful to be fluent in base-2 logarithms also. If $b = \log_2 p/q$, what is $p$ as a function of $b$?

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 2.18. <span style="color:#7f8c8d;">[2, p.42]</span>

Let $x$ and $y$ be dependent random variables with $x$ a binary variable taking values in $\mathcal{A}_X = \{0, 1\}$. Use Bayes' theorem to show that the log posterior probability ratio for $x$ given $y$ is

```math
\log \frac{P(x = 1 \mid y)}{P(x = 0 \mid y)} = \log \frac{P(y \mid x = 1)}{P(y \mid x = 0)} + \log \frac{P(x = 1)}{P(x = 0)}. \tag{2.51}
```

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 2.19. <span style="color:#7f8c8d;">[2, p.42]</span>

Let $x$, $d_1$ and $d_2$ be random variables such that $d_1$ and $d_2$ are conditionally independent given a binary variable $x$. Use Bayes' theorem to show that the posterior probability ratio for $x$ given $\{d_i\}$ is

```math
\frac{P(x = 1 \mid \{d_i\})}{P(x = 0 \mid \{d_i\})} = \frac{P(d_1 \mid x = 1)}{P(d_1 \mid x = 0)}\,\frac{P(d_2 \mid x = 1)}{P(d_2 \mid x = 0)}\,\frac{P(x = 1)}{P(x = 0)}. \tag{2.52}
```

<!-- ===== p049 ===== -->
> <span style="color:#7f8c8d;">p.49 ⇄ 书内 p.37</span>

#### Life in high-dimensional spaces（高维空间中的生活）

概率分布与体积在高维空间里有一些出人意料的性质。

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 2.20. <span style="color:#7f8c8d;">[2, p.42]</span>

Consider a sphere of radius $r$ in an $N$-dimensional real space. Show that the fraction of the volume of the sphere that is in the surface shell lying at values of the radius between $r - \epsilon$ and $r$, where $0 < \epsilon < r$, is:

```math
f = 1 - \left(1 - \frac{\epsilon}{r}\right)^{N}. \tag{2.53}
```

Evaluate $f$ for the cases $N = 2$, $N = 10$ and $N = 1000$, with (a) $\epsilon/r = 0.01$; (b) $\epsilon/r = 0.5$.

Implication: points that are uniformly distributed in a sphere in $N$ dimensions, where $N$ is large, are very likely to be in a thin shell near the surface.

> <span style="color:#7f8c8d;">〔原文此处 $\epsilon$ 因排版丢失；按上下文与式 (2.53) 补回。〕</span>

#### Expectations and entropies（期望与熵）

你大概熟悉「计算 $x$ 的某个函数的期望」这个想法：

```math
\mathbb{E}\left[f(x)\right] = \overline{f(x)} = \sum_x P(x) f(x). \tag{2.54}
```

但当函数 $f(x)$ 本身依赖于概率 $P(x)$ 时，你可能就不那么习惯去算这个期望了。接下来几个例子处理的正是这一疑虑。

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 2.21. <span style="color:#7f8c8d;">[1, p.43]</span>

Let $p_a = 0.1$, $p_b = 0.2$, and $p_c = 0.7$. Let $f(a) = 10$, $f(b) = 5$, and $f(c) = 10/7$. What is $\mathbb{E}[f(x)]$? What is $\mathbb{E}[1/P(x)]$?

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 2.22. <span style="color:#7f8c8d;">[2, p.43]</span>

For an arbitrary ensemble, what is $\mathbb{E}[1/P(x)]$?

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 2.23. <span style="color:#7f8c8d;">[1, p.43]</span>

Let $p_a = 0.1$, $p_b = 0.2$, and $p_c = 0.7$. Let $g(a) = 0$, $g(b) = 1$, and $g(c) = 0$. What is $\mathbb{E}[g(x)]$?

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 2.24. <span style="color:#7f8c8d;">[1, p.43]</span>

Let $p_a = 0.1$, $p_b = 0.2$, and $p_c = 0.7$. What is the probability that $P(x) \in [0.15, 0.5]$? What is

```math
P\left(\log \frac{P(x)}{0.2} > 0.05\right)?
```

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 2.25. <span style="color:#7f8c8d;">[3, p.43]</span>

Prove the assertion that $H(X) \le \log(|\mathcal{A}_X|)$ with equality iff $p_i = 1/|\mathcal{A}_X|$ for all $i$. ($|\mathcal{A}_X|$ denotes the number of elements in the set $\mathcal{A}_X$.) [Hint: use Jensen's inequality (2.48); if your first attempt to use Jensen does not succeed, remember that Jensen involves both a random variable and a function, and you have quite a lot of freedom in choosing these; think about whether your chosen function $f$ should be convex or concave.]

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 2.26. <span style="color:#7f8c8d;">[3, p.44]</span>

Prove that the relative entropy (equation (2.45)) satisfies $\mathrm{D}_{\mathrm{KL}}(P\,\|\,Q) \ge 0$ (Gibbs' inequality) with equality only if $P = Q$.

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 2.27. <span style="color:#7f8c8d;">[2]</span>

Prove that the entropy is indeed decomposable as described in equations (2.43–2.44).

<!-- ===== p050 ===== -->
> <span style="color:#7f8c8d;">p.50 ⇄ 书内 p.38</span>

[Figure：习题 2.28 的二叉树示意 —— 先用 bias 为 $f$ 的弯曲硬币决定结果落在 $\{0, 1\}$ 还是 $\{2, 3\}$，再用 bias 为 $g$ 或 $h$ 的第二、第三枚弯曲硬币决定具体取值；图中标注 $g_0$、$f$、$1-g$、$d$、$1-f$、$h$、$1-h$ 与 $0,1,2,3$]

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 2.28. <span style="color:#7f8c8d;">[2, p.45]</span>

A random variable $x \in \{0, 1, 2, 3\}$ is selected by flipping a bent coin with bias $f$ to determine whether the outcome is in $\{0, 1\}$ or $\{2, 3\}$; then either flipping a second bent coin with bias $g$ or a third bent coin with bias $h$ respectively. Write down the probability distribution of $x$. Use the decomposability of the entropy (2.44) to find the entropy of $X$. [Notice how compact an expression is obtained if you make use of the binary entropy function $H_2(x)$, compared with writing out the four-term entropy explicitly.] Find the derivative of $H(X)$ with respect to $f$. [Hint: $\mathrm{d}H_2(x)/\mathrm{d}x = \log((1-x)/x)$.]

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 2.29. <span style="color:#7f8c8d;">[2, p.45]</span>

An unbiased coin is flipped until one head is thrown. What is the entropy of the random variable $x \in \{1, 2, 3, \ldots\}$, the number of flips? Repeat the calculation for the case of a biased coin with probability $f$ of coming up heads. [Hint: solve the problem both directly and by using the decomposability of the entropy (2.43).]

### 2.9 Further exercises（进阶习题）

#### Forward probability（前向概率）

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 2.30. <span style="color:#7f8c8d;">[1]</span>

An urn contains $w$ white balls and $b$ black balls. Two balls are drawn, one after the other, without replacement. Prove that the probability that the first ball is white is equal to the probability that the second is white.

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 2.31. <span style="color:#7f8c8d;">[2]</span>

A circular coin of diameter $a$ is thrown onto a square grid whose squares are $b \times b$ ($a < b$). What is the probability that the coin will lie entirely within one square? [Ans: $(1 - a/b)^2$]

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 2.32. <span style="color:#7f8c8d;">[3]</span>

Buffon's needle. A needle of length $a$ is thrown onto a plane covered with equally spaced parallel lines with separation $b$. What is the probability that the needle will cross a line? [Ans, if $a < b$: $2a/\pi b$] [Generalization – Buffon's noodle: on average, a random curve of length $A$ is expected to intersect the lines $2A/\pi b$ times.]

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 2.33. <span style="color:#7f8c8d;">[2]</span>

Two points are selected at random on a straight line segment of length 1. What is the probability that a triangle can be constructed out of the three resulting segments?

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 2.34. <span style="color:#7f8c8d;">[2, p.45]</span>

An unbiased coin is flipped until one head is thrown. What is the expected number of tails and the expected number of heads?

Fred, who doesn't know that the coin is unbiased, estimates the bias using $\hat{f} \equiv h/(h + t)$, where $h$ and $t$ are the numbers of heads and tails tossed. Compute and sketch the probability distribution of $\hat{f}$.

N.B., this is a forward probability problem, a sampling theory problem, not an inference problem. Don't use Bayes' theorem.

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 2.35. <span style="color:#7f8c8d;">[2, p.45]</span>

Fred rolls an unbiased six-sided die once per second, noting the occasions when the outcome is a six.

(a) What is the mean number of rolls from one six to the next six?
(b) Between two rolls, the clock strikes one. What is the mean number of rolls until the next six?

<!-- ===== p051 ===== -->
> <span style="color:#7f8c8d;">p.51 ⇄ 书内 p.39（习题 2.35 续）</span>

(c) Now think back before the clock struck. What is the mean number of rolls, going back in time, until the most recent six?

(d) What is the mean number of rolls from the six before the clock struck to the next six?

(e) Is your answer to (d) different from your answer to (a)? Explain.

> <span style="color:#7f8c8d;">这道练习还有另一个版本：Fred 在 Poissonville 的一个公交站等车，那里的公交车独立地随机到达（一个 Poisson process），平均每六分钟一班。Fred 到站后，平均要等多久才有车？〔6 分钟。〕那么，他刚错过的那班车与他要赶上的那班车之间，时间间隔是多少？〔12 分钟。〕请解释这个表面上的悖论。并注意它与 Clockville 情形的对照 —— 那里车次精确地每隔 6 分钟一班。你可以核实：在 Clockville，车站的平均等待时间是 3 分钟，而错过的那班车与下一班车之间的间隔是 6 分钟。</span>

#### Conditional probability（条件概率）

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 2.36. <span style="color:#7f8c8d;">[2]</span>

You meet Fred. Fred tells you he has two brothers, Alf and Bob.

What is the probability that Fred is older than Bob?

Fred tells you that he is older than Alf. Now, what is the probability that Fred is older than Bob? (That is, what is the conditional probability that $F > B$ given that $F > A$?)

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 2.37. <span style="color:#7f8c8d;">[2]</span>

The inhabitants of an island tell the truth one third of the time. They lie with probability 2/3.

On an occasion, after one of them made a statement, you ask another 'was that statement true?' and he says 'yes'.

What is the probability that the statement was indeed true?

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 2.38. <span style="color:#7f8c8d;">[2, p.46]</span>

Compare two ways of computing the probability of error of the repetition code R3, assuming a binary symmetric channel (you did this once for exercise 1.2 (p.7)) and confirm that they give the same answer.

> <span style="color:#7f8c8d;">式 (1.18) 给出的是：在给定接收向量 $r$ 时，输入 $s$ 的 posterior probability。</span>

Binomial distribution method. Add the probability that all three bits are flipped to the probability that exactly two bits are flipped.

Sum rule method. Using the sum rule, compute the marginal probability that $r$ takes on each of the eight possible values, $P(r)$. [$P(r) = \sum_s P(s)P(r \mid s)$.] Then compute the posterior probability of $s$ for each of the eight values of $r$. [In fact, by symmetry, only two example cases $r = (000)$ and $r = (001)$ need be considered.] Notice that some of the inferred bits are better determined than others. From the posterior probability $P(s \mid r)$ you can read out the case-by-case error probability, the probability that the more probable hypothesis is not correct, $P(\text{error} \mid r)$. Find the average error probability using the sum rule,

```math
P(\text{error}) = \sum_r P(r)\,P(\text{error} \mid r). \tag{2.55}
```

<!-- ===== p052 ===== -->
> <span style="color:#7f8c8d;">p.52 ⇄ 书内 p.40</span>

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 2.39. <span style="color:#7f8c8d;">[3C, p.46]</span>

The frequency $p_n$ of the $n$th most frequent word in English is roughly approximated by

```math
p_n \simeq \begin{cases} \dfrac{0.1}{n}, & \text{for } n \in 1, \ldots, 12\,367 \\ 0, & n > 12\,367. \end{cases} \tag{2.56}
```

[This remarkable $1/n$ law is known as Zipf's law, and applies to the word frequencies of many languages (Zipf, 1949).] If we assume that English is generated by picking words at random according to this distribution, what is the entropy of English (per word)? [This calculation can be found in 'Prediction and entropy of printed English', C.E. Shannon, Bell Syst. Tech. J. 30, pp.50–64 (1950), but, inexplicably, the great man made numerical errors in it.]

### 2.10 Solutions（解答）

#### <span style="color:#2471a3;">**[solution]**</span> Solution to exercise 2.2（习题 2.2 的解答，p.24）

否，它们并不独立。若独立，则所有条件分布 $P(y \mid x)$ 都会是 $y$ 的同一函数，与 $x$ 无关（参见图 2.3）。

#### <span style="color:#2471a3;">**[solution]**</span> Solution to exercise 2.4（习题 2.4 的解答，p.27）

我们定义比例 $f_B \equiv B/K$。

```math
f_B \equiv B/K. \tag{2.57}
```

(a) 黑球个数服从二项分布（binomial distribution）：

```math
P(n_B \mid f_B, N) = \binom{N}{n_B}\, f_B^{\,n_B}\,(1 - f_B)^{N-n_B}.
```

(b) 该分布的均值与方差为：

```math
\mathbb{E}[n_B] = N f_B \tag{2.58}
```

```math
\mathrm{var}[n_B] = N f_B (1 - f_B). \tag{2.59}
```

这两个结果在例 1.1（p.1）中推导过。$n_B$ 的标准差为 $\sqrt{\mathrm{var}[n_B]} = \sqrt{N f_B(1 - f_B)}$。

当 $B/K = 1/5$、$N = 5$ 时，$n_B$ 的期望与方差分别为 1 与 $4/5$，标准差为 0.89。

当 $B/K = 1/5$、$N = 400$ 时，$n_B$ 的期望与方差分别为 80 与 64，标准差为 8。

#### <span style="color:#2471a3;">**[solution]**</span> Solution to exercise 2.5（习题 2.5 的解答，p.27）

量

```math
z = \frac{(n_B - f_B N)^2}{N f_B (1 - f_B)}
```

的分子可以辨认为 $(n_B - \mathbb{E}[n_B])^2$；分母等于 $n_B$ 的方差（式 2.59），而按定义，方差正是分子的期望。所以 $z$ 的期望为 1。〔像 $z$ 这样度量 data 对期望值的偏离的随机变量，有时称为 $\chi^2$（卡方）。〕

在 $N = 5$、$f_B = 1/5$ 的情形下，$N f_B$ 为 1，$\mathrm{var}[n_B]$ 为 $4/5$。分子有五个可能取值，其中只有一个小于 1：$(n_B - f_B N)^2 = 0$ 对应概率 $P(n_B = 1) = 0.4096$；所以 $z < 1$ 的概率是 0.4096。

<!-- ===== p053 ===== -->
> <span style="color:#7f8c8d;">p.53 ⇄ 书内 p.41</span>

#### <span style="color:#2471a3;">**[solution]**</span> Solution to exercise 2.14（习题 2.14 的解答，p.35）

我们希望证明：给定性质

```math
f(\lambda x_1 + (1-\lambda)x_2) \le \lambda f(x_1) + (1-\lambda)f(x_2), \tag{2.60}
```

则在 $\sum_i p_i = 1$、$p_i \ge 0$ 时，

```math
\sum_{i=1}^{I} p_i f(x_i) \ge f\left(\sum_{i=1}^{I} p_i x_i\right). \tag{2.61}
```

我们从右端出发，用递归方式推进。（本证明不处理某些 $p_i = 0$ 的情形；此类细节留给吹毛求疵的读者。）第一行我们使用 convexity 的定义 (2.60)，取 $\lambda = p_1 / \sum_{i=1}^{I} p_i = p_1$；第二行取 $\lambda = p_2 / \sum_{i=2}^{I} p_i$。

```math
\begin{aligned}
f\left(\sum_{i=1}^{I} p_i x_i\right) &= f\left(p_1 x_1 + \sum_{i=2}^{I} p_i x_i\right) \\
&\le p_1 f(x_1) + \left(\sum_{i=2}^{I} p_i\right) f\!\left(\frac{\sum_{i=2}^{I} p_i x_i}{\sum_{i=2}^{I} p_i}\right) \\
&\le p_1 f(x_1) + \left(\sum_{i=2}^{I} p_i\right)\left[\frac{p_2}{\sum_{i=2}^{I} p_i} f(x_2) + \frac{\sum_{i=3}^{I} p_i}{\sum_{i=2}^{I} p_i} f\!\left(\frac{\sum_{i=3}^{I} p_i x_i}{\sum_{i=3}^{I} p_i}\right)\right],
\end{aligned} \tag{2.62}
```

如此依此类推。∎

#### <span style="color:#2471a3;">**[solution]**</span> Solution to exercise 2.16（习题 2.16 的解答，p.36）

(a) 对结果 $\{2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12\}$，概率为 $P = \left\{\tfrac{1}{36}, \tfrac{2}{36}, \tfrac{3}{36}, \tfrac{4}{36}, \tfrac{5}{36}, \tfrac{6}{36}, \tfrac{5}{36}, \tfrac{4}{36}, \tfrac{3}{36}, \tfrac{2}{36}, \tfrac{1}{36}\right\}$。

(b) 单枚骰子的取值为均值 3.5、方差 $35/12$。所以一百枚之和的均值为 350、方差为 $3500/12 \simeq 292$；由 central-limit theorem，其概率分布大致为 Gaussian（但被限制在整数上），均值与方差如上。

(c) 要得到均匀分布的和，我们必须从一些分布「尖峭」、概率质量集中在极端的随机变量出发。唯一解是：一枚普通骰子，另一枚骰子六面标成 $6, 6, 6, 0, 0, 0$。

(d) 可以，均匀分布有若干构造方式，例如把第 $r$ 枚骰子标成 $\{0, 1, 2, 3, 4, 5\} \times 6^{r}$。

> <span style="color:#7f8c8d;">值得思考：这个均匀分布与 central-limit theorem 矛盾吗？</span>

#### <span style="color:#2471a3;">**[solution]**</span> Solution to exercise 2.17（习题 2.17 的解答，p.36）

```math
a = \ln \frac{p}{q} \quad \Rightarrow \quad \frac{p}{q} = \mathrm{e}^{a} \tag{2.63}
```

```math
\text{and } q = 1 - p \text{ gives } \quad \frac{p}{1-p} = \mathrm{e}^{a} \tag{2.64}
```

```math
\Rightarrow \quad p = \frac{\mathrm{e}^{a}}{\mathrm{e}^{a} + 1} = \frac{1}{1 + \exp(-a)}. \tag{2.66}
```

<!-- ===== p054 ===== -->
> <span style="color:#7f8c8d;">p.54 ⇄ 书内 p.42</span>

双曲正切是

```math
\tanh(a) = \frac{\mathrm{e}^{a} - \mathrm{e}^{-a}}{\mathrm{e}^{a} + \mathrm{e}^{-a}},
```

所以

```math
\begin{aligned}
f(a) \equiv \frac{1}{1 + \exp(-a)} &= \frac{1}{2}\left(\frac{1 - \mathrm{e}^{-a}}{1 + \mathrm{e}^{-a}} + 1\right) \\
&= \frac{1}{2}\,\frac{\mathrm{e}^{a/2} - \mathrm{e}^{-a/2}}{\mathrm{e}^{a/2} + \mathrm{e}^{-a/2}} + \frac{1}{2} = \frac{1}{2}\left(\tanh(a/2) + 1\right). \tag{2.67}
\end{aligned}
```

在 $b = \log_2 p/q$ 的情形下，我们可以重复步骤 (2.63–2.65)，把 $\mathrm{e}$ 换成 2，得到

```math
p = \frac{1}{1 + 2^{-b}}. \tag{2.68}
```

#### <span style="color:#2471a3;">**[solution]**</span> Solution to exercise 2.18（习题 2.18 的解答，p.36）

```math
P(x \mid y) = \frac{P(y \mid x)\,P(x)}{P(y)} \tag{2.69}
```

```math
\Rightarrow \quad \frac{P(x = 1 \mid y)}{P(x = 0 \mid y)} = \frac{P(y \mid x = 1)}{P(y \mid x = 0)}\,\frac{P(x = 1)}{P(x = 0)} \tag{2.70}
```

```math
\Rightarrow \quad \log \frac{P(x = 1 \mid y)}{P(x = 0 \mid y)} = \log \frac{P(y \mid x = 1)}{P(y \mid x = 0)} + \log \frac{P(x = 1)}{P(x = 0)}. \tag{2.71}
```

#### <span style="color:#2471a3;">**[solution]**</span> Solution to exercise 2.19（习题 2.19 的解答，p.36）

$d_1$ 与 $d_2$ 在给定 $x$ 下的条件独立性意味着

```math
P(x, d_1, d_2) = P(x)\,P(d_1 \mid x)\,P(d_2 \mid x). \tag{2.72}
```

这使得 posterior probability ratio 可以分解为一串因子之积 —— 每个 data point 一个因子 —— 再乘以 prior probability ratio。

```math
\frac{P(x = 1 \mid \{d_i\})}{P(x = 0 \mid \{d_i\})} = \frac{P(\{d_i\} \mid x = 1)}{P(\{d_i\} \mid x = 0)}\,\frac{P(x = 1)}{P(x = 0)} \tag{2.73}
```

```math
= \frac{P(d_1 \mid x = 1)}{P(d_1 \mid x = 0)}\,\frac{P(d_2 \mid x = 1)}{P(d_2 \mid x = 0)}\,\frac{P(x = 1)}{P(x = 0)}. \tag{2.74}
```

#### Life in high-dimensional spaces（高维空间中的生活）

#### <span style="color:#2471a3;">**[solution]**</span> Solution to exercise 2.20（习题 2.20 的解答，p.37）

$N$ 维空间中半径为 $r$ 的超球体积其实是

```math
V(r, N) = \frac{\pi^{N/2}\,r^{N}}{(N/2)!}, \tag{2.75}
```

但你并不需要知道这个。对本题，我们只需要它对 $r$ 的依赖关系：$V(r, N) \propto r^{N}$。于是 $(r - \epsilon, r)$ 中的体积占比为

```math
\frac{r^{N} - (r - \epsilon)^{N}}{r^{N}} = 1 - \left(1 - \frac{\epsilon}{r}\right)^{N}. \tag{2.76}
```

本题所要求各情形下的壳层体积占比为：

| | $N = 2$ | $N = 10$ | $N = 1000$ |
|:--|:--:|:--:|:--:|
| $\epsilon/r = 0.01$ | 0.02 | 0.096 | 0.99996 |
| $\epsilon/r = 0.5$ | 0.75 | 0.999 | $1 - 2^{-1000}$ |

注意：无论 $\epsilon$ 多小，只要 $N$ 足够大，几乎全部概率质量都落在厚度为 $\epsilon$ 的表面壳层里。

<!-- ===== p055 ===== -->
> <span style="color:#7f8c8d;">p.55 ⇄ 书内 p.43</span>

#### <span style="color:#2471a3;">**[solution]**</span> Solution to exercise 2.21（习题 2.21 的解答，p.37）

$p_a = 0.1$、$p_b = 0.2$、$p_c = 0.7$，$f(a) = 10$、$f(b) = 5$、$f(c) = 10/7$。

```math
\mathbb{E}[f(x)] = 0.1 \times 10 + 0.2 \times 5 + 0.7 \times 10/7 = 3. \tag{2.77}
```

对每个 $x$ 都有 $f(x) = 1/P(x)$，所以

```math
\mathbb{E}[1/P(x)] = \mathbb{E}[f(x)] = 3. \tag{2.78}
```

#### <span style="color:#2471a3;">**[solution]**</span> Solution to exercise 2.22（习题 2.22 的解答，p.37）

对一般的 $X$，

```math
\mathbb{E}[1/P(x)] = \sum_{x \in \mathcal{A}_X} P(x)\,\frac{1}{P(x)} = \sum_{x \in \mathcal{A}_X} 1 = |\mathcal{A}_X|. \tag{2.79}
```

#### <span style="color:#2471a3;">**[solution]**</span> Solution to exercise 2.23（习题 2.23 的解答，p.37）

$p_a = 0.1$、$p_b = 0.2$、$p_c = 0.7$，$g(a) = 0$、$g(b) = 1$、$g(c) = 0$。

```math
\mathbb{E}[g(x)] = p_b = 0.2. \tag{2.80}
```

#### <span style="color:#2471a3;">**[solution]**</span> Solution to exercise 2.24（习题 2.24 的解答，p.37）

```math
P\left(P(x) \in [0.15, 0.5]\right) = p_b = 0.2. \tag{2.81}
```

```math
P\left(\log \frac{P(x)}{0.2} > 0.05\right) = p_a + p_c = 0.8. \tag{2.82}
```

#### <span style="color:#2471a3;">**[solution]**</span> Solution to exercise 2.25（习题 2.25 的解答，p.37）

这类问题有两种切入方式：或者对待极大化的函数求导、求极值点、再证明它是全局最大值 —— 这一策略有风险，因为函数的最大值可能落在空间边界上、落在导数不等于零的地方；或者，精心选择一个不等式来确立答案。第二种方法干净得多。

**Proof by differentiation (not the recommended method)（用微分证明，不推荐）。** 由于对 $\ln 1/p$ 求导比对 $\log_2 1/p$ 略容易，我们暂时改用自然对数来度量 $H(X)$，这相当于把它按因子 $\log_2 \mathrm{e}$ 缩放。

```math
H(X) = \sum_i p_i \ln \frac{1}{p_i} \tag{2.83}
```

```math
\frac{\partial H(X)}{\partial p_i} = \ln \frac{1}{p_i} - 1 \tag{2.84}
```

我们在约束 $\sum_i p_i = 1$ 下求极大，该约束可用 Lagrange multiplier（拉格朗日乘子）施加：

```math
G(\mathbf{p}) \equiv H(X) + \lambda\left(\sum_i p_i - 1\right) \tag{2.85}
```

```math
\frac{\partial G(\mathbf{p})}{\partial p_i} = \ln \frac{1}{p_i} - 1 + \lambda. \tag{2.86}
```

在极值点处，

```math
\ln \frac{1}{p_i} - 1 + \lambda = 0 \tag{2.87}
```

```math
\Rightarrow \quad \ln \frac{1}{p_i} = 1 - \lambda, \tag{2.88}
```

所以所有 $p_i$ 都相等。这个极值点确实是最大值，可由曲率看出：

```math
\frac{\partial^2 G(\mathbf{p})}{\partial p_i \partial p_j} = -\frac{1}{p_i}\,\delta_{ij}, \tag{2.89}
```

它是负定的（negative definite）。∎

<!-- ===== p056 ===== -->
> <span style="color:#7f8c8d;">p.56 ⇄ 书内 p.44（习题 2.25 的第二种证明）</span>

**Proof using Jensen's inequality (recommended method)（用 Jensen 不等式证明，推荐方法）。** 先回顾一下这条不等式。

> <span style="color:#00838f;">若 $f$ 是 convex function，$x$ 是随机变量，则 $\mathbb{E}[f(x)] \ge f(\mathbb{E}[x])$。若 $f$ 是 strictly convex 的，且 $\mathbb{E}[f(x)] = f(\mathbb{E}[x])$，则随机变量 $x$ 是常数（以概率 1）。</span>

用 Jensen's inequality 做证明的诀窍，在于选对函数、选对随机变量。我们可以定义

```math
f(u) = \log \frac{1}{u} = -\log u \tag{2.90}
```

（这是个 convex function），并把 $H(X) = \sum_i p_i \log \frac{1}{p_i}$ 看成 $f(u)$ 在 $u = P(x)$ 下的均值；但这样走不通 —— 它会给出**方向相反**的不等式。若改而定义

```math
u = 1/P(x), \tag{2.91}
```

就得到：

```math
H(X) = -\mathbb{E}\left[f(1/P(x))\right] \le -f\left(\mathbb{E}[1/P(x)]\right); \tag{2.92}
```

而由习题 2.22（p.37）我们知道 $\mathbb{E}[1/P(x)] = |\mathcal{A}_X|$，所以

```math
H(X) \le -f(|\mathcal{A}_X|) = \log |\mathcal{A}_X|. \tag{2.93}
```

等号仅在随机变量 $u = 1/P(x)$ 为常数时成立，也就是说，对所有 $x$ 都有 $P(x)$ 相同。∎

#### <span style="color:#2471a3;">**[solution]**</span> Solution to exercise 2.26（习题 2.26 的解答，p.37）

```math
\mathrm{D}_{\mathrm{KL}}(P\,\|\,Q) = \sum_x P(x) \log \frac{P(x)}{Q(x)}. \tag{2.94}
```

我们用 Jensen's inequality 来证明 Gibbs' inequality。令 $f(u) = \log 1/u$，并令 $u = Q(x)/P(x)$。则

```math
\mathrm{D}_{\mathrm{KL}}(P\,\|\,Q) = \mathbb{E}\left[f\left(Q(x)/P(x)\right)\right] \tag{2.95}
```

```math
\ge f\left(\sum_x P(x)\,\frac{Q(x)}{P(x)}\right) = f\left(\sum_x Q(x)\right) = \log 1 = 0, \tag{2.96}
```

等号仅在 $u = Q(x)/P(x)$ 为常数时成立，即 $Q(x) = P(x)$。∎

**Second solution（第二个解）。** 上述证明中的 expectation 是关于概率分布 $P(x)$ 取的。另一个解法改用 $Q(x)$ 来施加 Jensen's inequality。我们定义 $f(u) = u \log u$，并令 $u = P(x)/Q(x)$。则

```math
\mathrm{D}_{\mathrm{KL}}(P\,\|\,Q) = \sum_x Q(x)\,\frac{P(x)}{Q(x)} \log \frac{P(x)}{Q(x)} = \sum_x Q(x)\, f\!\left(\frac{P(x)}{Q(x)}\right) \tag{2.97}
```

```math
\ge f\left(\sum_x Q(x)\,\frac{P(x)}{Q(x)}\right) = f(1) = 0, \tag{2.98}
```

等号仅在 $u = P(x)/Q(x)$ 为常数时成立，即 $Q(x) = P(x)$。∎

<!-- ===== p057 ===== -->
> <span style="color:#7f8c8d;">p.57 ⇄ 书内 p.45</span>

#### <span style="color:#2471a3;">**[solution]**</span> Solution to exercise 2.28（习题 2.28 的解答，p.38）

```math
H(X) = H_2(f) + f\,H_2(g) + (1 - f)\,H_2(h). \tag{2.99}
```

#### <span style="color:#2471a3;">**[solution]**</span> Solution to exercise 2.29（习题 2.29 的解答，p.38）

先有 $x - 1$ 个反面、随即出现一个正面（于是第一次正面出现在第 $x$ 次投掷）的概率是

```math
P(x) = (1 - f)^{x-1} f. \tag{2.100}
```

若第一次投掷是反面，那么未来的概率分布看起来与第一次投掷之前完全一样。于是我们得到 entropy 的递归表达：

```math
H(X) = H_2(f) + (1 - f)\,H(X). \tag{2.101}
```

整理得

```math
H(X) = H_2(f)/f. \tag{2.102}
```

#### <span style="color:#2471a3;">**[solution]**</span> Solution to exercise 2.34（习题 2.34 的解答，p.38）

反面个数 $t$ 的概率为

```math
P(t) = \left(\frac{1}{2}\right)^{t}\frac{1}{2}, \quad \text{for } t \ge 0. \tag{2.103}
```

正面个数的期望按题目设定为 1。反面个数的期望是

```math
\mathbb{E}[t] = \sum_{t=0}^{\infty} t \left(\frac{1}{2}\right)^{t}\frac{1}{2}, \tag{2.104}
```

可以有好几种方法证明它等于 1。例如，由于掷出一个反面之后的处境与开局处境等价，我们可以写下递推关系

```math
\mathbb{E}[t] = \tfrac{1}{2}\left(1 + \mathbb{E}[t]\right) + \tfrac{1}{2}\,0 \quad \Rightarrow \quad \mathbb{E}[t] = 1. \tag{2.105}
```

在 $f = 1/2$ 的前提下，「估计量」（estimator）$\hat{f} = 1/(1 + t)$ 的概率分布绘于图 2.12。$\hat{f}$ 的概率就是相应 $t$ 取值的概率。

[Figure 2.12：估计量 $\hat{f} = 1/(1+t)$ 在 $f = 1/2$ 时的概率分布曲线 —— 横轴 $\hat{f}$ 从 0 到 1，纵轴概率从 0 到 0.5，质量集中在 $\hat{f}$ 较小的一端]

#### <span style="color:#2471a3;">**[solution]**</span> Solution to exercise 2.35（习题 2.35 的解答，p.38）

(a) 从一个六到下一个六之间的平均投掷次数是六（假定我们从两个六中的第一个之后开始计数）。下一个六出现在第 $r$ 次投掷的概率，是「此前 $r - 1$ 次都没出六」的概率乘以「这一次出六」的概率：

```math
P(r_1 = r) = \left(\frac{5}{6}\right)^{r-1}\frac{1}{6}, \quad \text{for } r \in \{1, 2, 3, \ldots\}. \tag{2.106}
```

这个「投掷次数 $r$」的概率分布可以称为 exponential distribution（指数分布），因为

```math
P(r_1 = r) = \mathrm{e}^{-\alpha r}/Z, \tag{2.107}
```

其中 $\alpha = \ln(6/5)$，$Z$ 是归一化常数。

(b) 从钟声响起之时到下一个六之间的平均投掷次数是六。

(c) 逆着时间往回看，从此刻回到最近一个六之间的平均投掷次数也是六。

<!-- ===== p058 ===== -->
> <span style="color:#7f8c8d;">p.58 ⇄ 书内 p.46</span>

(d) 从钟响之前的那个六，到钟响之后的那个六，平均投掷次数是 (b) 与 (c) 两答案之和再减一，即十一。

(e) 与其直接解释 (a) 与 (d) 的差别，不如再给一个提示。设想 Poissonville 的公交车独立地随机到达（一个 Poisson process），平均每六分钟一班。设想乘客以均匀的速率到达车站，被公交车毫不延迟地捞走，于是两班车之间的间隔保持不变。那些跟在前车间隔大于六分钟之后到达的车，会变得过度拥挤。乘客代表抱怨说：有三分之二的乘客发现自己挤在过度拥挤的车上。公交运营方则声称：「不不 —— 我们只有三分之一的班次是拥挤的。」这两个说法能同时为真吗？

[Figure 2.13：从一次六到下一次六的投掷次数 $r_1$ 的概率分布（实线），$P(r_1 = r) = \left(\tfrac{5}{6}\right)^{r-1}\tfrac{1}{6}$；以及从下午 1 点前那个六到下一个六的投掷次数 $r_{\text{tot}}$ 的概率分布（虚线），$P(r_{\text{tot}} = r) = r\left(\tfrac{5}{6}\right)^{r-1}\tfrac{1}{6}$。$P(r_1 > 6)$ 约为 $1/3$，$P(r_{\text{tot}} > 6)$ 约为 $2/3$。$r_1$ 的均值为 6，$r_{\text{tot}}$ 的均值为 11]

#### <span style="color:#2471a3;">**[solution]**</span> Solution to exercise 2.38（习题 2.38 的解答，p.39）

**Binomial distribution method（二项分布法）。** 由习题 1.2 的解答，$p_B = 3f^2(1 - f) + f^3$。

**Sum rule method（sum rule 法）。** $r$ 的八个取值的边缘概率，可用下式说明：

```math
P(r = 000) = \tfrac{1}{2}(1 - f)^3 + \tfrac{1}{2}f^3, \tag{2.108}
```

```math
P(r = 001) = \tfrac{1}{2}f(1 - f)^2 + \tfrac{1}{2}f^2(1 - f) = \tfrac{1}{2}f(1 - f). \tag{2.109}
```

posterior probabilities 由下式代表：

```math
P(s = 1 \mid r = 000) = \frac{f^3}{(1 - f)^3 + f^3} \tag{2.110}
```

以及

```math
P(s = 1 \mid r = 001) = \frac{\tfrac{1}{2}f^2(1 - f)}{\tfrac{1}{2}f(1 - f)^2 + \tfrac{1}{2}f^2(1 - f)} = f. \tag{2.111}
```

于是这些代表性情形下的出错概率为

```math
P(\text{error} \mid r = 000) = \frac{f^3}{(1 - f)^3 + f^3} \tag{2.112}
```

以及

```math
P(\text{error} \mid r = 001) = f. \tag{2.113}
```

注意：虽然 $R_3$ 的平均出错概率约为 $3f^2$，但在给定 $r$ 的条件下，任何一个特定位出错的概率要么约为 $f^3$，要么为 $f$。

用 sum rule 求平均出错概率：

```math
\begin{aligned}
P(\text{error}) &= \sum_r P(r)\,P(\text{error} \mid r) \\
&= 2\left[\tfrac{1}{2}(1 - f)^3 + \tfrac{1}{2}f^3\right]\frac{f^3}{(1 - f)^3 + f^3} + 6\left[\tfrac{1}{2}f(1 - f)\right] f.
\end{aligned}
```

> <span style="color:#7f8c8d;">前两项对应 $r = 000$ 与 $111$ 两种情形；其余六项对应其他结果，它们出现的概率相同、出错概率也相同，都是 $f$。</span>

于是

```math
P(\text{error}) = f^3 + 3f^2(1 - f).
```

#### <span style="color:#2471a3;">**[solution]**</span> Solution to exercise 2.39（习题 2.39 的解答，p.40）

entropy 为每个词 9.7 bits。

<!-- ===== p059 ===== -->
> <span style="color:#7f8c8d;">p.59 ⇄ 书内 p.47</span>

### About Chapter 3（关于第 3 章）

如果你急着进入信息论、数据压缩与噪声信道的内容，可以直接跳到第 4 章。然而数据压缩与数据建模是紧密相连的，所以等你读到第 6 章时，大概会想回到本章来。在读第 3 章之前，先看看下面几道练习会有好处。

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 3.1. <span style="color:#7f8c8d;">[2, p.59]</span>

A die is selected at random from two twenty-faced dice on which the symbols $1$–$10$ are written with nonuniform frequency as follows.

| Symbol | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|:--|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| Number of faces of die A | 6 | 4 | 3 | 2 | 1 | 1 | 1 | 1 | 1 | 0 |
| Number of faces of die B | 3 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 |

The randomly chosen die is rolled 7 times, with the following outcomes: $5, 3, 9, 3, 8, 4, 7$.

What is the probability that the die is die A?

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 3.2. <span style="color:#7f8c8d;">[2, p.59]</span>

Assume that there is a third twenty-faced die, die C, on which the symbols $1$–$20$ are written once each. As above, one of the three dice is selected at random and rolled 7 times, giving the outcomes: $3, 5, 4, 8, 3, 9, 7$.

What is the probability that the die is (a) die A, (b) die B, (c) die C?

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 3.3. <span style="color:#7f8c8d;">[3, p.48]</span>

Inferring a decay constant（推断衰减常数）

Unstable particles are emitted from a source and decay at a distance $x$, a real number that has an exponential probability distribution with characteristic length $\lambda$. Decay events can be observed only if they occur in a window extending from $x = 1\ \mathrm{cm}$ to $x = 20\ \mathrm{cm}$. $N$ decays are observed at locations $\{x_1, \ldots, x_N\}$. What is $\lambda$?

```
*  **  *   *    *     *
              x
```

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 3.4. <span style="color:#7f8c8d;">[3, p.55]</span>

Forensic evidence（法庭证据）

Two people have left traces of their own blood at the scene of a crime. A suspect, Oliver, is tested and found to have type 'O' blood. The blood groups of the two traces are found to be of type 'O' (a common type in the local population, having frequency 60%) and of type 'AB' (a rare type, with frequency 1%). Do these data (type 'O' and 'AB' blood were found at scene) give evidence in favour of the proposition that Oliver was one of the two people present at the crime?

<!-- ===== p060 ===== -->
> <span style="color:#7f8c8d;">p.60 ⇄ 书内 p.48</span>

## 3 More about Inference（再谈推断）

> <span style="color:#00838f;">「Bayes' theorem 为「描述在噪声信道上传递的消息之推断」提供了正确的语言」—— 这并不是一个有争议的说法，第 1 章（p.6）我们已经这样用过它。但奇怪的是，一旦涉及其他推断问题，Bayes' theorem 的使用却并不那么普遍。</span>

### 3.1 A first inference problem（第一个推断问题）

我在剑桥读本科时，有幸受教于 Steve Gull 的 supervisions（小班辅导）。在圣约翰学院他那间凌乱的办公室里，坐在他的书桌前，我问他：一道古老的 Tripos 考题（习题 3.3）应当怎么解？

> <span style="color:#00838f;">不稳定粒子自源中发射出，在距离 $x$ 处衰变，$x$ 是实数，服从特征长度为 $\lambda$ 的指数概率分布。只有当衰变事件落在 $x = 1\ \mathrm{cm}$ 到 $x = 20\ \mathrm{cm}$ 的窗口之内时，才能被观测到。在位置 $\{x_1, \ldots, x_N\}$ 观测到 $N$ 次衰变。$\lambda$ 是多少？</span>

```
*  **  *   *    *     *
              x
```

我为这道题挠了好一阵头。我所受的教育提供了几种解决此类推断问题的路径：构造未知参数的「estimators」（估计量）；或者把模型「拟合」到 data 上，或拟合到 data 的某个加工版本上。

既然无约束指数分布的均值为 $\lambda$，那么考察样本均值 $\bar{x} = \sum_n x_n / N$、看看能否由它得到某个估计量 $\hat{\lambda}$，看起来是合理的。显然，估计量 $\hat{\lambda} = \bar{x}^{-1}$ 在 $\lambda \ll 20\ \mathrm{cm}$ 时是恰当的，但当分布右端的截断变得显著时就不行了；稍加巧思、引入一些 ad hoc 的分箱（bins），可以为 $\lambda \ll 20\ \mathrm{cm}$ 构造出不错的估计量。但没有任何一个显然的估计量能在所有条件下都管用。

我也找不到一种令人满意的做法，去把密度 $P(x \mid \lambda)$ 拟合到由 data 导出的直方图上。我卡住了。

这类问题以及类似问题的一般解法是什么？每当面对一个新的推断问题，是否总得在黑暗中摸索恰当的「estimators」、并为寻找「最佳」估计量（不管那是什么意思）而操心？
