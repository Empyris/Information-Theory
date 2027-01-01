# MacKay · 第 3 章 More about Inference（再谈推断）→ 第 4 章 §4.1（含 Part I 扉页）

> <span style="color:#7f8c8d;">源书：David J.C. MacKay, *Information Theory, Inference, and Learning Algorithms*（Cambridge University Press, 2003）。本块对应原书 **p.49–p.68**，即切片 `Cover信息论_p061-080.pdf`（PDF 第 61–80 页）。
> 说明：文件名与目录名里的 "Cover" 是历史错标 —— 本切片不是 Cover & Thomas《Elements of Information Theory》，页眉 `http://www.inference.phy.cam.ac.uk/mackay/itila/` 可自证。</span>

> <span style="color:#7f8c8d;">术语约定：信息论与推断专名保留英文（likelihood / evidence / marginal likelihood / posterior / prior / Bayes' theorem / model comparison / Occam / ensemble / Shannon information content / entropy / typical set）。首现给中文短注，后文只用原词。习题题干保留英文并标 `[exercise]`；解答（Solutions）完整译出，推导逐步保留。</span>

---

## 3.1 A first inference problem（第一个推断问题）〔续〕

<!-- ===== p061 ===== -->
> <span style="color:#7f8c8d;">p.61 ⇄ 书内 p.49</span>

[Figure 3.1：概率密度 $P(x \mid \lambda)$ 作为 $x$ 的函数图 —— 三条曲线 $\lambda = 2, 5, 10$，横轴 $x$ 从 0 到 20，纵轴密度从 0 到 0.25；三条曲线都是归一化的指数形状]

[Figure 3.2：同一个概率密度 $P(x \mid \lambda)$，改画成 $\lambda$ 的函数 —— 三条曲线对应 $x = 3, 5, 12$，横轴 $\lambda$ 为对数刻度（1 到 100）。这样横过来画时，该函数称为 $\lambda$ 的 likelihood。图中标记出前一幅图所用的三个 $\lambda$ 值：$\lambda = 2, 5, 10$]

[Figure 3.3：$P(x \mid \lambda)$ 作为 $x$ 与 $\lambda$ 两个变量的曲面图 —— 图 3.1 与图 3.2 都是这张曲面的竖直截面]

Steve 写下了「给定 $\lambda$ 时单个 data point 的概率」：

```math
P(x \mid \lambda) = \begin{cases} \dfrac{1}{\lambda}\,\mathrm{e}^{-x/\lambda} \big/ Z(\lambda), & 1 < x < 20 \\ 0, & \text{otherwise} \end{cases} \tag{3.1}
```

其中

```math
Z(\lambda) = \int_1^{20} \mathrm{d}x\;\frac{1}{\lambda}\,\mathrm{e}^{-x/\lambda} = \mathrm{e}^{-1/\lambda} - \mathrm{e}^{-20/\lambda}. \tag{3.2}
```

这看起来足够显然。接着他写下了 Bayes' theorem：

```math
P(\lambda \mid \{x_1, \ldots, x_N\}) = \frac{P(\{x\} \mid \lambda)\,P(\lambda)}{P(\{x\})} \tag{3.3}
```

```math
\propto \frac{1}{\left(\lambda Z(\lambda)\right)^{N}} \exp\left(-\sum_n x_n/\lambda\right) P(\lambda). \tag{3.4}
```

突然间，那个直截了当的分布 $P(\{x_1, \ldots, x_N\} \mid \lambda)$ —— 它定义的是「给定假设 $\lambda$ 时 data 的概率」—— 被整个翻转过来，变成了「给定 data 时假设的概率」。一幅简单的图把单个 data point 的概率 $P(x \mid \lambda)$ 画成 $x$ 的熟悉函数、对不同 $\lambda$ 各画一条（图 3.1）。每条曲线都是无害的指数形状，归一化为面积 1。把同一个函数对固定的 $x$ 改画成 $\lambda$ 的函数，一件值得注意的事情发生了：**峰冒出来了**（图 3.2）。为帮助理解这一个函数的这两种视角，图 3.3 画出了 $P(x \mid \lambda)$ 作为 $x$ 与 $\lambda$ 的函数之曲面图。

对于一个由若干点组成的数据集，例如六点 $\{x\}_{n=1}^{N} = \{1.5, 2, 3, 4, 5, 12\}$，likelihood function $P(\{x\} \mid \lambda)$ 就是 $N$ 个 $\lambda$ 的函数 $P(x_n \mid \lambda)$ 的乘积（图 3.4）。

[Figure 3.4：六点数据集下的 likelihood function $P(\{x\} = \{1.5, 2, 3, 4, 5, 12\} \mid \lambda)$ 作为 $\lambda$ 的函数图 —— 横轴 $\lambda$ 为对数刻度，峰值位于 $\lambda \approx 3$ 附近，量级 $10^{-6}$]

<!-- ===== p062 ===== -->
> <span style="color:#7f8c8d;">p.62 ⇄ 书内 p.50</span>

Steve 把 Bayes' theorem 的实质总结为一句话：

> <span style="color:#00838f;">data 到来之后你对 $\lambda$ 的认识，等于你**原先**知道的 $[P(\lambda)]$，加上 data 告**诉**你的 $[P(\{x\} \mid \lambda)]$。</span>

这里用概率来量化置信度（degree of belief）。为把可能的混淆在根上掐掉，必须强调：正确描述该情形的假设 $\lambda$ **并不是一个随机变量**；Bayesian 使用概率分布 $P$ 这一事实，并不意味着他认为世界会在不同假设所描述的状态之间随机地改变本性。他只是用概率这套记号来表达他对若干互斥的 micro-hypotheses（此处即 $\lambda$ 的各个取值）的信念，而这些 micro-hypotheses 中只有一个实际为真。概率可以表示「在给定假设下的置信度」—— 在我看来这是合理的。

posterior probability distribution (3.4) 是这个问题的**唯一且完整**的解。既不需要发明「estimators」，也不需要发明用来互相比较不同估计量的准则。正统统计学家给出二十种解题方法，再加另外二十种不同准则去判定这些解法中哪个最好；而 Bayesian statistics 对一个提法良好的问题只给一个答案。

> <span style="color:#7f8c8d;">若你在理解本章时遇到困难，我建议先确认自己对习题 3.1 与 3.2（p.47）没有疑问，然后注意它们与习题 3.3 的相似之处。</span>

### Assumptions in inference（推断中的假设）

我们的推断以我们的假设为条件〔例如 prior $P(\lambda)$〕。批评者把这类 priors 视为难题，因为它们是「主观的」；可我看不出还能怎样。不做假设，怎么可能做推断？我认为 Bayesian 方法迫使一个人把这些默会假设明确写出来，这一点价值极大。

**第一**，假设一旦给定，推断就是客观且唯一的 —— 任何掌握相同信息、做出相同假设的人都能完全一致地复现它。例如，给定上面列出的一整套假设 $H$ 与 data $D$，每个人都会同意衰减长度 $\lambda$ 的 posterior probability：

```math
P(\lambda \mid D, H) = \frac{P(D \mid \lambda, H)\,P(\lambda \mid H)}{P(D \mid H)}. \tag{3.5}
```

**第二**，假设一旦明确写出，就更容易被批评、也更容易修改 —— 事实上，我们还可以定量地刻画我们的推断对假设细节的敏感程度。例如，从图 3.2 的 likelihood 曲线可以注意到：在单个 data point 落在 $x = 5$ 的情形下，likelihood function 的峰比 $x = 3$ 的情形更平缓；样本均值 $\bar{x}$ 越接近窗口中央 10.5，prior $P(\lambda)$ 的细节就越重要。在 $x = 12$ 的情形下，likelihood function 根本没有峰 —— 这样的 data 只是排除了较小的 $\lambda$ 取值，对较大的 $\lambda$ 取值的相对概率不给任何信息。所以这种情形下，prior 在小 $\lambda$ 一端的细节不重要，而大 $\lambda$ 一端的 prior 才是重要的。

**第三**，当我们不确定若干替代假设中哪一个最适合某个问题时，可以把这个问题本身当作又一个推断任务。于是给定 data $D$，我们可以用 Bayes' theorem 比较各替代假设 $H$：

```math
P(H \mid D, I) = \frac{P(D \mid H, I)\,P(H \mid I)}{P(D \mid I)}, \tag{3.6}
```

<!-- ===== p063 ===== -->
> <span style="color:#7f8c8d;">p.63 ⇄ 书内 p.51</span>

其中 $I$ 表示最高层的假设，对它们我们不作怀疑。

**第四**，在做出后续预测时，我们可以把对这些假设的不确定性考虑进去。不是选定某一个假设 $H^{*}$、再由此给出关于某个量 $t$ 的预测 $P(t \mid D, H^{*}, I)$；我们改用 sum rule，得到把「对 $H$ 的不确定性」也一并计入的预测：

```math
P(t \mid D, I) = \sum_{H} P(t \mid D, H, I)\,P(H \mid D, I). \tag{3.7}
```

这又是与正统统计学的一处对照：后者习惯「检验」一个默认模型，然后，如果检验在某个「significance level」上「接受该模型」，就**专断地**只用那个模型做预测。

于是 Steve 说服了我：

> <span style="color:#00838f;">probability theory 能触及 ad hoc 方法够不到的地方。</span>

再看几个简单推断问题的例子。

## 3.2 The bent coin（弯曲的硬币）

一枚弯曲硬币被掷 $F$ 次；我们观察到一串由正面与反面构成的序列 $s$（我们用符号 a 与 b 表示两者）。我们想知道这枚硬币的 bias，并预测下一次投掷出现正面的概率。我们在例 2.7（p.30）中第一次遇到这个任务，还会在第 6 章讨论自适应数据压缩时再次遇到它。它也是 Thomas Bayes 在 1763 年发表的那篇文章中研究的原始推断问题。

如同习题 2.8（p.30）那样，我们假定一个均匀 prior distribution，用 likelihood 相乘得到 posterior distribution。批评者可能反对：「这个 prior 是从哪来的？」我不会声称均匀 prior 有任何基本性；后面我们确实会给出非均匀 priors 的例子。prior 是一个主观假设。本书的主题之一是：

> <span style="color:#00838f;">不做假设，你就无法做推断 —— 也无法做数据压缩。</span>

我们把我们的假设命名为 $H_1$。〔稍后我们会引入另一套假设。〕给定 $p_a$，$F$ 次投掷产生一个含 $F_a$ 个 a、$F_b$ 个 b 的序列 $s$ 的概率为

```math
P(s \mid p_a, F, H_1) = p_a^{F_a}(1 - p_a)^{F_b}. \tag{3.8}
```

〔例如 $P(s = \mathrm{aaba} \mid p_a, F = 4, H_1) = p_a p_a (1 - p_a) p_a$。〕我们的第一个模型假定 $p_a$ 的 prior distribution 均匀：

```math
P(p_a \mid H_1) = 1, \quad p_a \in [0, 1] \tag{3.9}
```

且 $p_b \equiv 1 - p_a$。

### Inferring unknown parameters（推断未知参数）

给定长度为 $F$ 的字符串（其中 a 有 $F_a$ 个、b 有 $F_b$ 个），我们关心的是：(a) 推断 $p_a$ 可能取什么值；(b) 预测下一个字符是 a 还是 b。〔预测总是用概率表达。所以「预测下一个字符是否为 a」就等于「计算下一个字符是 a 的概率」。〕

<!-- ===== p064 ===== -->
> <span style="color:#7f8c8d;">p.64 ⇄ 书内 p.52</span>

假定 $H_1$ 为真，则在给定长度为 $F$、计数为 $\{F_a, F_b\}$ 的字符串 $s$ 时，$p_a$ 的 posterior probability 由 Bayes' theorem 给出：

```math
P(p_a \mid s, F, H_1) = \frac{P(s \mid p_a, F, H_1)\,P(p_a \mid H_1)}{P(s \mid F, H_1)}. \tag{3.10}
```

因子 $P(s \mid p_a, F, H_1)$ 作为 $p_a$ 的函数称为 likelihood function，已由式 (3.8) 给出；prior $P(p_a \mid H_1)$ 由式 (3.9) 给出。于是我们对 $p_a$ 的推断是：

```math
P(p_a \mid s, F, H_1) = \frac{p_a^{F_a}(1 - p_a)^{F_b}}{P(s \mid F, H_1)}. \tag{3.11}
```

归一化常数由 Beta 积分（beta integral）给出：

```math
P(s \mid F, H_1) = \int_0^1 \mathrm{d}p_a\; p_a^{F_a}(1 - p_a)^{F_b} = \frac{\Gamma(F_a+1)\Gamma(F_b+1)}{\Gamma(F_a+F_b+2)} = \frac{F_a!\,F_b!}{(F_a+F_b+1)!}. \tag{3.12}
```

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 3.5. <span style="color:#7f8c8d;">[2, p.59]</span>

Sketch the posterior probability $P(p_a \mid s = \mathrm{aba}, F = 3)$. What is the most probable value of $p_a$ (i.e., the value that maximizes the posterior probability density)? What is the mean value of $p_a$ under this distribution?

Answer the same questions for the posterior probability $P(p_a \mid s = \mathrm{bbb}, F = 3)$.

### From inferences to predictions（从推断到预测）

我们关于下一次投掷的预测 —— 即下一次掷出 a 的概率 —— 靠对 $p_a$ 积分得到。这起到了「在预测时把对 $p_a$ 的不确定性考虑进去」的作用。由 sum rule，

```math
P(\mathrm{a} \mid s, F) = \int \mathrm{d}p_a\; P(\mathrm{a} \mid p_a)\,P(p_a \mid s, F). \tag{3.13}
```

给定 $p_a$ 时出现 a 的概率就是 $p_a$，所以

```math
P(\mathrm{a} \mid s, F) = \frac{\int \mathrm{d}p_a\; p_a\; p_a^{F_a}(1 - p_a)^{F_b}}{P(s \mid F)} \tag{3.14}
```

```math
= \frac{\int \mathrm{d}p_a\; p_a^{F_a+1}(1 - p_a)^{F_b}}{P(s \mid F)} \tag{3.15}
```

```math
= \frac{(F_a+1)!\,F_b!}{(F_a+F_b+2)!} \cdot \frac{(F_a+F_b+1)!}{F_a!\,F_b!} = \frac{F_a+1}{F_a+F_b+2}, \tag{3.16}
```

此式被称为 **Laplace's rule**（Laplace 规则）。

## 3.3 The bent coin and model comparison（弯曲硬币与模型比较）

设想一位科学家为我们的 data 提出另一种理论。他断言：信源其实不是一枚弯曲硬币，而是一枚完美规整的骰子，一面涂成正面（'a'），另外五面涂成反面（'b'）。于是参数 $p_a$ —— 在原模型 $H_1$ 中它可以取 0 到 1 之间的任意值 —— 按新假设 $H_0$ 根本不是自由参数；它等于 $1/6$。〔该假设被命名为 $H_0$，使每个模型的下标正好表示它的自由参数个数。〕

在 data 的照耀下，我们如何比较这两个模型？我们想推断 $H_1$ 相对于 $H_0$ 有多可信。

<!-- ===== p065 ===== -->
> <span style="color:#7f8c8d;">p.65 ⇄ 书内 p.53</span>

### Model comparison as inference（把模型比较当作推断）

要做模型比较，我们再把 Bayes' theorem 写一遍，只是这次左端的论点不同。我们想知道在给定 data 时 $H_1$ 有多可信。由 Bayes' theorem，

```math
P(H_1 \mid s, F) = \frac{P(s \mid F, H_1)\,P(H_1)}{P(s \mid F)}. \tag{3.17}
```

同理，$H_0$ 的 posterior probability 为

```math
P(H_0 \mid s, F) = \frac{P(s \mid F, H_0)\,P(H_0)}{P(s \mid F)}. \tag{3.18}
```

两式的归一化常数都是 $P(s \mid F)$，即「得到实际观测到的 data」的总概率。若 $H_1$ 与 $H_0$ 是唯一被考虑的两个模型，则这个概率由 sum rule 给出：

```math
P(s \mid F) = P(s \mid F, H_1)\,P(H_1) + P(s \mid F, H_0)\,P(H_0). \tag{3.19}
```

要算出各假设的 posterior probabilities，我们得给先验概率 $P(H_1)$ 与 $P(H_0)$ 赋值；此例中不妨各取 $1/2$。此外还得算出依赖 data 的两项 $P(s \mid F, H_1)$ 与 $P(s \mid F, H_0)$。我们可以给这些量起名字。量 $P(s \mid F, H_1)$ 度量 data 有多偏向 $H_1$，我们称它为模型 $H_1$ 的 **evidence**。我们已在式 (3.10) 遇到过这个量 —— 它在那里作为我们做的第一个推断（给定 data 推断 $p_a$）的归一化常数出现。

<span style="color:#1e8449;">**[译注]**</span> **先验 $P(H_1)=P(H_0)=1/2$ 不是「无所谓」——它是 Occam 判罚的零点**

模型比较算的是 posterior ratio
$$\frac{P(H_1\mid s,F)}{P(H_0\mid s,F)}=\underbrace{\frac{P(s\mid F,H_1)}{P(s\mid F,H_0)}}_{\text{evidence ratio}}\times\underbrace{\frac{P(H_1)}{P(H_0)}}_{\text{先验比}}.$$
右端两个因子量级完全不同：evidence ratio 随 $F$ 指数增长（$\sim 2^{F\cdot D_{KL}}$），先验比是常数。所以先验只在**数据量小**时决定判决——$F=1$ 时先验主导，$F=250$ 时先验几乎无关。取 $1/2$ 的实际含义是：让判决完全由 evidence 说话。若把先验改成 $0.99:0.01$，需要多积累约 $\log_2 99\approx 6.6$ bit 的证据才能翻盘；这就是「模型比较不客观」这句话的**精确版本**：客观的是 evidence 的增长率，主观的是起点。

抽掉这个认识会犯两个错：① 以为更大的 evidence 永远更强（忽略了 prior 的平移）；② 把 evidence ratio 当 likelihood ratio 用（前者含 Occam factor，后者不含）。

挂载：6.042J 全概率公式 $P(s\mid F)=\sum_H P(s\mid F,H)P(H)$ 是这里唯一用到的工具——$P(H_i)$ 就是那组权重；实分析里 log 的单调性保证「比例」与「log 差」同序。

坐标：§3.3.1（原书 p.53–54，PDF p.65–66），式 (3.17)–(3.21)；数值表在 Table 3.5（同页）。

> <span style="color:#00838f;">模型比较是怎么运转的：**一个模型的 evidence，通常就是先前那次 Bayesian 推断的归一化常数。**</span>

我们在 (3.12) 中算出了模型 $H_1$ 的归一化常数。模型 $H_0$ 的 evidence 非常简单，因为这个模型没有需要推断的参数。记 $p_0 = 1/6$，我们有

<span style="color:#1e8449;">**[译注]**</span> **Occam factor 的来历：evidence 是**对参数积分**，不是取最大 likelihood——那个积分自带体积惩罚 $\sigma_{\text{post}}/\sigma_{\text{prior}}$**

$$P(s\mid F,H_1)=\int P(s\mid F,p_a,H_1)\,P(p_a\mid H_1)\,\mathrm{d}p_a \approx P(s\mid F,\hat p_a,H_1)\times\frac{\sigma_{\text{post}}}{\sigma_{\text{prior}}}.$$

右端的两个因子各有名字：第一项是「最佳拟合」，第二项就是 **Occam factor**，它总小于 1，且**参数越多、先验越宽、后验越窄，罚得越狠**。机制：参数空间里只有一小片（宽度 $\sigma_{\text{post}}$）能解释数据，而先验把概率铺在宽度 $\sigma_{\text{prior}}$ 上，积分只捞回这一小片的比例。抽掉「积分」改成 $\max_{p_a}$，复杂模型永远赢（多一个参数，最大值只增不减，且总能拟合噪声）——这就是为什么最大 likelihood 不能用于模型比较，而 Bayesian 的 evidence 自动实现 Occam 剃刀，不需要外加正则项。

数字：弯曲硬币例子中，$H_1$ 有一个参数 $p_a$，$F$ 次投掷后后验宽度 $\sigma_{\text{post}}\sim 1/\sqrt F$，先验宽度 $O(1)$，于是 $\log$ Occam factor $\approx -\tfrac12\log F$。这解释了译文紧接着的那条习题结论：支持 $H_0$ 的 log evidence **最多以 $\log F$ 增长**，而支持 $H_1$ 的可以线性于 $F$ 增长——两条增长率的差，就是「证据积累速度」的定量版本。

挂载：这是「$\int$ 与 $\sup$ 的差就是惩罚」这一条实分析事实的直接后果（$\int f\,p\le \sup f$，等号仅在 $p$ 为点质量时成立）；6.042J 的计数直觉（可选集合的大小比 = 概率比）给出同一图像。

坐标：§3.3.1 Model comparison as inference（原书 p.53，PDF p.65），式 (3.17)–(3.21)；Occam 的系统讨论在 §28（原书 p.343，PDF p.355）。

```math
P(s \mid F, H_0) = p_0^{F_a}(1 - p_0)^{F_b}. \tag{3.20}
```

于是模型 $H_1$ 对模型 $H_0$ 的 posterior probability ratio 为

```math
\frac{P(H_1 \mid s, F)}{P(H_0 \mid s, F)} = \frac{P(s \mid F, H_1)\,P(H_1)}{P(s \mid F, H_0)\,P(H_0)} \tag{3.21}
```

```math
= \frac{F_a!\,F_b!}{(F_a+F_b+1)!} \Big/ p_0^{F_a}(1 - p_0)^{F_b}. \tag{3.22}
```

这个 posterior probability ratio 的一些数值列于表 3.5。前五行说明：有些结果偏向一个模型，有些偏向另一个。没有任何结果与两个模型**完全**不相容。data 量小的时候（比如说六次投掷），通常不会出现两个模型中有一个压倒性更可信的情况。但 data 多了以后，只要 $F_a:F_b$ 偏离 $1:5$，任何这样的数据集给出的、反对 $H_0$ 的 evidence 就会累积起来。你无法预先知道需要多少 data 才能相当确定哪个理论为真。这取决于 $p_a$ 是什么。

较简单的模型 $H_0$ 因为没有可调参数，能够以最大的幅度落败 —— 赔率可能达到成百上千比一而对其不利。较复杂的模型则永远不会以很大幅度落败；不存在一个在模型 $H_1$ 下真正极不可能出现的数据集。

<!-- ===== p066 ===== -->
> <span style="color:#7f8c8d;">p.66 ⇄ 书内 p.54</span>

| $F$ | Data $(F_a, F_b)$ | $P(H_1 \mid s, F) \big/ P(H_0 \mid s, F)$ | 反向读数 |
|:--:|:--:|:--:|:--:|
| 6 | (5, 1) | 222.2 | |
| 6 | (3, 3) | 2.67 | |
| 6 | (2, 4) | 0.71 | $= 1/1.4$ |
| 6 | (1, 5) | 0.356 | $= 1/2.8$ |
| 6 | (0, 6) | 0.427 | $= 1/2.3$ |
| 20 | (10, 10) | 96.5 | |
| 20 | (3, 17) | 0.2 | $= 1/5$ |
| 20 | (0, 20) | 1.83 | |

<span style="color:#7f8c8d;">Table 3.5 ── 「弯曲硬币」问题中模型 $H_1$ 与 $H_0$ 的比较结果。模型 $H_0$ 断言 $p_a = 1/6$、$p_b = 5/6$。（原书 Table 3.5；最后一列为原书在页边给出的倒数读法。）</span>

[Figure 3.6：bent coin 投掷在三种不同真实条件下累积时，「支持 $H_1$ 的 evidence」的典型行为（三列分别对应 $H_0$ 为真 $p_a = 1/6$、$H_1$ 为真 $p_a = 0.25$、$H_1$ 为真 $p_a = 0.5$）。横轴为投掷次数 $F$（0–200）；左侧纵轴为 $\ln\left[P(s \mid F, H_1) / P(s \mid F, H_0)\right]$，右侧纵轴给出对应的 $P(s \mid F, H_1)/P(s \mid F, H_0)$ 数值（$1/100$ 到 $1000/1$）。三行是不同的独立仿真实验]

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 3.6. <span style="color:#7f8c8d;">[2]</span>

Show that after $F$ tosses have taken place, the biggest value that the log evidence ratio

```math
\log \frac{P(s \mid F, H_1)}{P(s \mid F, H_0)} \tag{3.23}
```

can have scales linearly with $F$ if $H_1$ is more probable, but the log evidence in favour of $H_0$ can grow at most as $\log F$.

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 3.7. <span style="color:#7f8c8d;">[3, p.60]</span>

Putting your sampling theory hat on, assuming $F_a$ has not yet been measured, compute a plausible range that the log evidence ratio might lie in, as a function of $F$ and the true value of $p_a$, and sketch it as a function of $F$ for $p_a = p_0 = 1/6$, $p_a = 0.25$, and $p_a = 1/2$. [Hint: sketch the log evidence as a function of the random variable $F_a$ and work out the mean and standard deviation of $F_a$.]

### Typical behaviour of the evidence（evidence 的典型行为）

图 3.6 画出了若干仿真实验中 log evidence ratio 作为投掷次数 $F$ 的函数。左侧的实验里 $H_0$ 为真；右侧的实验里 $H_1$ 为真，且 $p_a$ 取 0.25 或 0.5。

我们会在后面某一章进一步讨论模型比较。

<!-- ===== p067 ===== -->
> <span style="color:#7f8c8d;">p.67 ⇄ 书内 p.55</span>

## 3.4 An example of legal evidence（一个法庭证据的例子）

下面这个例子说明：Bayesian inference 里「priors」远不是全部。

> <span style="color:#00838f;">两个人在犯罪现场留下了各自的血迹。一名嫌疑人 Oliver 接受检验，发现是 'O' 型血。两处血迹的血型分别是 'O' 型（当地人群中的常见类型，频率 60%）与 'AB' 型（罕见类型，频率 1%）。这些 data（现场发现 'O' 型与 'AB' 型血）是否为「Oliver 是当时在场的两人之一」这一命题提供了证据？</span>

一个粗心的律师可能会声称：嫌疑人的血型出现在现场，就是「他在场」这一理论的正向证据。但事实并非如此。

把「嫌疑人与一名身份不明者曾在场」这一命题记为 $S$。与之对立的 $\bar{S}$ 表示「来自人群的两名身份不明者曾在场」。本题的 prior 是命题 $S$ 与 $\bar{S}$ 之间的先验概率比。这个量对最终判决很重要，应当基于本案中其他一切可得信息。我们这里的任务只是评估 data $D$ 带来的贡献，即 likelihood ratio $P(D \mid S, H)/P(D \mid \bar{S}, H)$。在我看来，陪审团的任务一般应当是：把每一件可采信的独立证据各自仔细评估出的 likelihood ratios 逐一相乘，再乘以一个同样仔细论证过的先验概率。〔这一观点为许多统计学家所认同，但博学的英国上诉法官们最近不同意 —— 他们实际上推翻了一次审判的裁决，理由是陪审员被教会用 Bayes' theorem 处理复杂的 DNA 证据。〕

给定 $S$ 时 data 的概率，等于「从人群中随机抽出的那一名身份不明者具有 AB 型血」的概率：

```math
P(D \mid S, H) = p_{AB} \tag{3.24}
```

（因为给定 $S$，我们已经知道其中一处血迹是 O 型）。给定 $\bar{S}$ 时 data 的概率，等于「从人群中随机抽出的两名身份不明者分别为 O 型与 AB 型」的概率：

```math
P(D \mid \bar{S}, H) = 2\,p_{O}\,p_{AB}. \tag{3.25}
```

这些式子里的 $H$ 表示一组假设：曾有两人在场并留下血迹；且「某种解释下身份不明者的血型概率分布」等于人群频率。

相除，得到 likelihood ratio：

```math
\frac{P(D \mid S, H)}{P(D \mid \bar{S}, H)} = \frac{1}{2 p_{O}} = \frac{1}{2 \times 0.6} = 0.83. \tag{3.26}
```

所以这些 data 实际上**弱弱地**构成了**反对**「Oliver 在场」这一设想的证据。

这个结果可能令人意外，让我们从几个角度来审它。先考虑另一名嫌疑人 Alberto，他是 AB 型血。直觉上，这些 data 确实为「该嫌疑人在场」这一理论 $S$（相对于零假设 $\bar{S}$）提供了证据。确实，此情形下的 likelihood ratio 是：

<!-- ===== p068 ===== -->
> <span style="color:#7f8c8d;">p.68 ⇄ 书内 p.56</span>

```math
\frac{P(D \mid S, H)}{P(D \mid \bar{S}, H)} = \frac{1}{2\,p_{AB}} = 50. \tag{3.27}
```

现在把情形微调一下：设想 99% 的人是 O 型血，其余是 AB 型血，人群中只有这两种血型。现场的 data 与之前相同。再考虑一次：这些 data 如何影响我们对 Oliver（O 型血嫌疑人）与 Alberto（AB 型血嫌疑人）的信念。直觉上，我们仍然相信罕见 AB 型血的出现是「Alberto 在场」的正向证据。但「现场检出 O 型血」这一事实，是否偏向「Oliver 在场」这一假设呢？如果是，那就意味着：无论嫌疑人是谁，这些 data 都让他更可能在场 —— 于是人群中的每个人都会受到更大的怀疑，这显然荒谬。这些 data 可以与任一血型的任何嫌疑人共存，但如果它们为某些理论提供了证据，就**必然**同时为另一些理论提供了反证。

换一种方式来想这件事：设想现场不是两处血迹而是十处；并且整个当地人群只有一百人，其中九十名是 O 型血嫌疑人、十名是 AB 型血嫌疑人。考虑某个特定的 O 型嫌疑人 Oliver：在没有任何其他信息、血检结果尚未到来之前，他在现场的机会是十分之一，因为我们知道一百名嫌疑人中有十人曾在场。现在我们拿到血检结果：十处血迹中有九处是 AB 型，一处是 O 型。这是否让「Oliver 曾在场」更可能了？不是 —— 现在他在场的机会只有九十分之一，因为我们知道在场者中只有一人是 O 型。

最后，写出一般情形的公式也许更有助于直觉：现场发现 $n_O$ 处 O 型血迹、$n_{AB}$ 处 AB 型血迹，共 $N$ 人；身份不明者来自一个频率为 $p_O$、$p_{AB}$ 的大人群（可能还有其他血型）。任务是评估两个假设的 likelihood ratio：$S$，「O 型嫌疑人（Oliver）与 $N-1$ 名身份不明者留下了 $N$ 处血迹」；以及 $\bar{S}$，「$N$ 名身份不明者留下了 $N$ 处血迹」。假设 $\bar{S}$ 下 data 的概率，就是「从人群中随机抽取 $N$ 人、恰好得到 $n_O$ 名 O 型与 $n_{AB}$ 名 AB 型」的概率：

```math
P(n_O, n_{AB} \mid \bar{S}) = \frac{N!}{n_O!\,n_{AB}!}\; p_O^{\,n_O}\, p_{AB}^{\,n_{AB}}. \tag{3.28}
```

而在假设 $S$ 下，我们需要的是其余 $N-1$ 人的分布：

```math
P(n_O, n_{AB} \mid S) = \frac{(N-1)!}{(n_O-1)!\,n_{AB}!}\; p_O^{\,n_O-1}\, p_{AB}^{\,n_{AB}}. \tag{3.29}
```

likelihood ratio 为：

```math
\frac{P(n_O, n_{AB} \mid S)}{P(n_O, n_{AB} \mid \bar{S})} = \frac{n_O/N}{p_O}. \tag{3.30}
```

这是一个有教益的结果。likelihood ratio —— 即这些 data 对「Oliver 是否在场」这一问题的贡献 —— 只取决于「他的血型在观测 data 中的频率」与「该血型在人群中的背景频率」之比。它与现场发现的其他血型的计数无关，也与它们在人群中的频率无关。

<!-- ===== p069 ===== -->
> <span style="color:#7f8c8d;">p.69 ⇄ 书内 p.57</span>

如果 O 型血迹的数目多于假设 $\bar{S}$ 下预期的平均数，那么 data 就为「Oliver 在场」提供了证据。反之，如果 O 型血迹的数目少于 $\bar{S}$ 下的预期数，那么 data 就降低了「他在场」这一假设的概率。在 $n_O/N = p_O$ 这一特殊情形下，无论 data 与假设 $S$ 多么相容，这些 data 都不为任何一方提供证据。

## 3.5 Exercises（习题）

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 3.8. <span style="color:#7f8c8d;">[2, p.60]</span>

The three doors, normal rules.（三扇门，常规规则）

On a game show, a contestant is told the rules as follows:

> <span style="color:#00838f;">There are three doors, labelled 1, 2, 3. A single prize has been hidden behind one of them. You get to select one door. Initially your chosen door will not be opened. Instead, the gameshow host will open one of the other two doors, and he will do so in such a way as not to reveal the prize. For example, if you first choose door 1, he will then open one of doors 2 and 3, and it is guaranteed that he will choose which one to open so that the prize will not be revealed.</span>
> <span style="color:#00838f;">At this point, you will be given a fresh choice of door: you can either stick with your first choice, or you can switch to the other closed door. All the doors will then be opened and you will receive whatever is behind your final choice of door.</span>

Imagine that the contestant chooses door 1 first; then the gameshow host opens door 3, revealing nothing behind the door, as promised. Should the contestant (a) stick with door 1, or (b) switch to door 2, or (c) does it make no difference?

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 3.9. <span style="color:#7f8c8d;">[2, p.61]</span>

The three doors, earthquake scenario.（三扇门，地震情景）

Imagine that the game happens again and just as the gameshow host is about to open one of the doors a violent earthquake rattles the building and one of the three doors flies open. It happens to be door 3, and it happens not to have the prize behind it. The contestant had initially chosen door 1.

Repositioning his toupée, the host suggests, 'OK, since you chose door 1 initially, door 3 is a valid door for me to open, according to the rules of the game; I'll let door 3 stay open. Let's carry on as if nothing happened.'

Should the contestant stick with door 1, or switch to door 2, or does it make no difference? Assume that the prize was placed randomly, that the gameshow host does not know where it is, and that the door flew open because its latch was broken by the earthquake.

[A similar alternative scenario is a gameshow whose confused host forgets the rules, and where the prize is, and opens one of the unchosen doors at random. He opens door 3, and the prize is not revealed. Should the contestant choose what's behind door 1 or door 2? Does the optimal decision for the contestant depend on the contestant's beliefs about whether the gameshow host is confused or not?]

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 3.10. <span style="color:#7f8c8d;">[2]</span>

Another example in which the emphasis is not on priors. You visit a family whose three children are all at the local school. You don't

<!-- ===== p070 ===== -->
> <span style="color:#7f8c8d;">p.70 ⇄ 书内 p.58</span>

know anything about the sexes of the children. While walking clumsily round the home, you stumble through one of the three unlabelled bedroom doors that you know belong, one each, to the three children, and find that the bedroom contains girlie stuff in sufficient quantities to convince you that the child who lives in that bedroom is a girl. Later, you sneak a look at a letter addressed to the parents, which reads 'From the Headmaster: we are sending this letter to all parents who have male children at the school to inform them about the following boyish matters. . . '.

These two sources of evidence establish that at least one of the three children is a girl, and that at least one of the children is a boy. What are the probabilities that there are (a) two girls and one boy; (b) two boys and one girl?

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 3.11. <span style="color:#7f8c8d;">[2, p.61]</span>

Mrs S is found stabbed in her family garden. Mr S behaves strangely after her death and is considered as a suspect. On investigation of police and social records it is found that Mr S had beaten up his wife on at least nine previous occasions. The prosecution advances this data as evidence in favour of the hypothesis that Mr S is guilty of the murder. 'Ah no,' says Mr S's highly paid lawyer, 'statistically, only one in a thousand wife-beaters actually goes on to murder his wife. So the wife-beating is not strong evidence at all. In fact, given the wife-beating evidence alone, it's extremely unlikely that he would be the murderer of his wife – only a 1/1000 chance. You should therefore find him innocent.'

Is the lawyer right to imply that the history of wife-beating does not point to Mr S's being the murderer? Or is the lawyer a slimy trickster? If the latter, what is wrong with his argument?

[Having received an indignant letter from a lawyer about the preceding paragraph, I'd like to add an extra inference exercise at this point: Does my suggestion that Mr. S.'s lawyer may have been a slimy trickster imply that I believe all lawyers are slimy tricksters? (Answer: No.)]

> <span style="color:#7f8c8d;">脚注 1：在美国，估计每年有两百万名女性被伴侣虐待。1994 年有 4739 名女性成为凶杀受害者，其中 1326 名（28%）被丈夫或男友杀害。来源：`http://www.umn.edu/mincava/papers/factoid.htm`、`http://www.gunfree.inter.net/vpc/womenfs.htm`。</span>

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 3.12. <span style="color:#7f8c8d;">[2]</span>

A bag contains one counter, known to be either white or black. A white counter is put in, the bag is shaken, and a counter is drawn out, which proves to be white. What is now the chance of drawing a white counter? [Notice that the state of the bag, after the operations, is exactly identical to its state before.]

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 3.13. <span style="color:#7f8c8d;">[2, p.62]</span>

You move into a new house; the phone is connected, and you're pretty sure that the phone number is 740511, but not as sure as you would like to be. As an experiment, you pick up the phone and dial 740511; you obtain a 'busy' signal. Are you now more sure of your phone number? If so, how much?

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 3.14. <span style="color:#7f8c8d;">[1]</span>

In a game, two coins are tossed. If either of the coins comes up heads, you have won a prize. To claim the prize, you must point to one of your coins that is a head and say 'look, that coin's a head, I've won'. You watch Fred play the game. He tosses the two coins, and he

<!-- ===== p071 ===== -->
> <span style="color:#7f8c8d;">p.71 ⇄ 书内 p.59（习题 3.14 续）</span>

points to a coin and says 'look, that coin's a head, I've won'. What is the probability that the other coin is a head?

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 3.15. <span style="color:#7f8c8d;">[2, p.63]</span>

A statistical statement appeared in *The Guardian* on Friday January 4, 2002:

> <span style="color:#00838f;">When spun on edge 250 times, a Belgian one-euro coin came up heads 140 times and tails 110. 'It looks very suspicious to me', said Barry Blight, a statistics lecturer at the London School of Economics. 'If the coin were unbiased the chance of getting a result as extreme as that would be less than 7%'.</span>

〔译：一枚比利时一欧元硬币以边缘为轴旋转 250 次，出现正面 140 次、反面 110 次。伦敦经济学院统计学讲师 Barry Blight 说：「在我看来这非常可疑。若这枚硬币是无偏的，得到如此极端结果的概率不足 7%。」〕

But do these data give evidence that the coin is biased rather than fair? [Hint: see equation (3.22).]

## 3.6 Solutions（解答）

#### <span style="color:#2471a3;">**[solution]**</span> Solution to exercise 3.1（习题 3.1 的解答，p.47）

设 data 为 $D$。假定先验概率相等，

```math
\frac{P(A \mid D)}{P(B \mid D)} = \frac{1}{2}\cdot\frac{3}{2}\cdot\frac{1}{1}\cdot\frac{3}{2}\cdot\frac{1}{2}\cdot\frac{2}{2}\cdot\frac{1}{2} = \frac{9}{32} \tag{3.31}
```

于是 $P(A \mid D) = 9/41$。

> <span style="color:#7f8c8d;">〔上述七项依次是 data $5, 3, 9, 3, 8, 4, 7$ 每次投掷的「A 的面数 / B 的面数」之比；两骰各 20 面，故公共因子 $1/20$ 相消。〕</span>

#### <span style="color:#2471a3;">**[solution]**</span> Solution to exercise 3.2（习题 3.2 的解答，p.47）

在给定各假设时 data 的概率为：

```math
P(D \mid A) = \frac{3 \cdot 1 \cdot 2 \cdot 1 \cdot 3 \cdot 1 \cdot 1}{20^{7}} = \frac{18}{20^{7}} \tag{3.32}
```

```math
P(D \mid B) = \frac{2 \cdot 2 \cdot 2 \cdot 2 \cdot 2 \cdot 1 \cdot 2}{20^{7}} = \frac{64}{20^{7}} \tag{3.33}
```

```math
P(D \mid C) = \frac{1 \cdot 1 \cdot 1 \cdot 1 \cdot 1 \cdot 1 \cdot 1}{20^{7}} = \frac{1}{20^{7}}. \tag{3.34}
```

所以

```math
P(A \mid D) = \frac{18}{18 + 64 + 1} = \frac{18}{83}; \quad P(B \mid D) = \frac{64}{83}; \quad P(C \mid D) = \frac{1}{83}. \tag{3.35}
```

<!-- ===== p072 ===== -->
> <span style="color:#7f8c8d;">p.72 ⇄ 书内 p.60</span>

[Figure 3.7：两种不同数据集下，弯曲硬币的 bias $p_a$ 的 posterior probability —— (a) $P(p_a \mid s = \mathrm{aba}, F = 3) \propto p_a^{2}(1 - p_a)$，横轴 $p_a$ 从 0 到 1；(b) $P(p_a \mid s = \mathrm{bbb}, F = 3) \propto (1 - p_a)^{3}$，横轴同一区间]

#### <span style="color:#2471a3;">**[solution]**</span> Solution to exercise 3.5（习题 3.5 的解答，p.52）

(a) $P(p_a \mid s = \mathrm{aba}, F = 3) \propto p_a^{2}(1 - p_a)$。$p_a$ 的最可能取值（即使 posterior probability density 最大的那个值）为 $2/3$。$p_a$ 的均值为 $3/5$。

见图 3.7a。

(b) $P(p_a \mid s = \mathrm{bbb}, F = 3) \propto (1 - p_a)^{3}$。$p_a$ 的最可能取值为 0。$p_a$ 的均值为 $1/5$。

见图 3.7b。

[Figure 3.8：支持 $H_1$ 的 log evidence 作为 $F$ 的函数时「可信取值范围」—— 三列分别对应 $H_0$ 为真（$p_a = 1/6$）、$H_1$ 为真（$p_a = 0.25$）、$H_1$ 为真（$p_a = 0.5$）。左侧纵轴为 $\log\left[P(s \mid F, H_1)/P(s \mid F, H_0)\right]$，右侧纵轴给出对应的比值数值。实线表示随机变量 $F_a$ 取其均值 $F_a = p_a F$ 时的 log evidence；点线（近似地）表示 $F_a$ 处于其第 2.5 或第 97.5 百分位时的 log evidence]

#### <span style="color:#2471a3;">**[solution]**</span> Solution to exercise 3.7（习题 3.7 的解答，p.54）

图 3.8 中的曲线是这样得到的：先求 $F_a$ 的均值与标准差，然后把 $F_a$ 取为「均值 ± 两倍标准差」以得到 $F_a$ 的 95% 可信取值范围，再算出三个对应的 log evidence ratio 值。

#### <span style="color:#2471a3;">**[solution]**</span> Solution to exercise 3.8（习题 3.8 的解答，p.57）

记 $H_i$ 为「奖品在第 $i$ 扇门后」这一假设。我们做如下假设：三个假设 $H_1, H_2, H_3$ 先验等概率，即

```math
P(H_1) = P(H_2) = P(H_3) = \frac{1}{3}. \tag{3.36}
```

在选门 1 之后，我们收到的 datum 是 $D = 3$ 或 $D = 2$ 之一（分别表示主持人打开了 3 号门或 2 号门）。我们假定这两种可能结果具有如下概率：若奖品在 1 号门后，主持人可以自由选择；此情形下我们假定他在 $D = 2$ 与 $D = 3$ 之间随机选取；否则主持人的选择是被迫的，概率为 0 与 1。

```math
\begin{aligned}
P(D = 2 \mid H_1) &= 1/2, & P(D = 2 \mid H_2) &= 0, & P(D = 2 \mid H_3) &= 1 \\
P(D = 3 \mid H_1) &= 1/2, & P(D = 3 \mid H_2) &= 1, & P(D = 3 \mid H_3) &= 0
\end{aligned} \tag{3.37}
```

现在用 Bayes' theorem 计算各假设的 posterior probabilities：

```math
P(H_i \mid D = 3) = \frac{P(D = 3 \mid H_i)\,P(H_i)}{P(D = 3)} \tag{3.38}
```

```math
P(H_1 \mid D = 3) = \frac{(1/2)(1/3)}{P(D = 3)}, \quad P(H_2 \mid D = 3) = \frac{(1)(1/3)}{P(D = 3)}, \quad P(H_3 \mid D = 3) = \frac{(0)(1/3)}{P(D = 3)}. \tag{3.39}
```

分母 $P(D = 3)$ 为 $(1/2)$，因为它就是这个 posterior distribution 的归一化常数。于是

```math
P(H_1 \mid D = 3) = 1/3, \quad P(H_2 \mid D = 3) = 2/3, \quad P(H_3 \mid D = 3) = 0. \tag{3.40}
```

所以，参赛者应当换到 2 号门，以获得最大的中奖机会。

许多人觉得这个结果令人意外。有两种办法让它更直观。一是和朋友玩三十次这个游戏，记录「换门就中奖」的频率。另一种是做一个思想实验：游戏用一百万扇门来玩。规则现在变成：参赛者选一扇门，然后主持人以 999 998 扇门的方式打开，绝不泄露奖品，留下参赛者所选的那扇门与另一扇门关着。参赛者此时可以坚持或换门。想象参赛者面对一百万扇门，其中 1 号门与 234 598 号门没被打开，而 1 号门是参赛者最初的选择。你认为奖品在哪里？

<!-- ===== p073 ===== -->
> <span style="color:#7f8c8d;">p.73 ⇄ 书内 p.61</span>

#### <span style="color:#2471a3;">**[solution]**</span> Solution to exercise 3.9（习题 3.9 的解答，p.57）

若 3 号门是被地震打开的，推断结果就不一样了 —— 即使视觉上现场看起来一样。data 的性质变了，data 的概率也变了。可能出现的 data 结果，首先是「任何数量的门都可能被打开」：我们可以把八种可能结果标为 $d = (0,0,0), (0,0,1), (0,1,0), (1,0,0), (0,1,1), \ldots, (1,1,1)$。其次，还可能是「地震打开一扇或多扇门之后奖品变得可见」。所以 data $D$ 由 $d$ 的取值以及「奖品是否被揭露」这一陈述组成。要说出这些结果的概率是多少很难，因为它们取决于我们对门闩可靠性以及地震性质的信念；但我们可以在不指明每个 $d$ 的 $P(d \mid H_i)$ 数值的情况下，把所需的后验概率提取出来。唯一要紧的，是对实际发生的那个 $D$ 而言各量 $P(D \mid H_1)$、$P(D \mid H_2)$、$P(D \mid H_3)$ 的**相对**取值。〔这就是我们在 §2.3 遇到的 likelihood principle。〕实际发生的 $D$ 是「$d = (0,0,1)$，且奖品不可见」。首先，$P(D \mid H_3) = 0$ 显然成立，因为「奖品不可见」这一 datum 与 $H_3$ 不相容。其次，假定参赛者选了 1 号门，那么 $P(D \mid H_1)$ 与 $P(D \mid H_2)$ 相比如何？假定地震对游戏节目参赛者的决策并不敏感，则这两个量由对称性必然相等。我们不知道 3 号门脱铰的可能性有多大，但无论多大，在奖品位于 1 号门后与位于 2 号门后这两种情形下，它脱铰的可能性一样大。所以，既然 $P(D \mid H_1) = P(D \mid H_2)$，我们得到：

```math
P(H_1 \mid D) = \frac{P(D \mid H_1)(1/3)}{P(D)} = 1/2, \quad P(H_2 \mid D) = \frac{P(D \mid H_2)(1/3)}{P(D)} = 1/2, \quad P(H_3 \mid D) = \frac{P(D \mid H_3)(1/3)}{P(D)} = 0. \tag{3.41}
```

此时两个可能的假设等概率。

[Figure 3.9：第二个三扇门问题中「一切事物的概率」表 —— 假定地震刚刚发生。行是奖品所在（door 1 / door 2 / door 3），列是地震打开了哪些门（none / 1 / 2 / 3 / 1,2 / 1,3 / 2,3 / 1,2,3），格内为相应联合概率；$p_3$ 表示「只有 3 号门被地震打开」的概率]

如果我们进一步假定主持人知道奖品在哪里、并且可能在做欺骗性举动，答案可能还要修改，因为我们必须把主持人的话也当作 data 的一部分。

糊涂了？务必把这两个游戏节目问题弄清楚，非常值得。别担心 —— 我第一次遇到第二个问题时也栽了。

遇到一个令人困惑的概率问题时，有一条普遍规则极有帮助：

> <span style="color:#00838f;">Always write down the probability of everything.（永远把一切事物的概率写下来。）</span>
>
> <span style="color:#7f8c8d;">—— Steve Gull</span>

从这个联合概率出发，任何想要的推断都可以机械地得到（图 3.9）。

#### <span style="color:#2471a3;">**[solution]**</span> Solution to exercise 3.11（习题 3.11 的解答，p.58）

律师引用的那个统计量，指的是「随机抽取一名打妻子的人，他随后会谋杀妻子」的概率。而「在妻子已被谋杀的前提下，丈夫是凶手的概率」完全是另一个量。

<!-- ===== p074 ===== -->
> <span style="color:#7f8c8d;">p.74 ⇄ 书内 p.62</span>

要推出后者，我们需要对「妻子被他人谋杀」的概率追加假设。如果她住在一个随机凶杀频发的街区，那么这个概率很大，于是（在缺少其他证据时）「丈夫是凶手」的后验概率可能并不很高。但在更太平的地区，很可能的情况是：如果你被发现遭到谋杀，最可能谋杀你的就是你最亲近的亲属之一。

让我们借助 p.58 上的统计数字算出一些示例数值。令 $m = 1$ 表示「一名女性已被谋杀」这一命题；$h = 1$ 表示「是丈夫干的」；$b = 1$ 表示「他在谋杀发生前那一年里打过她」。命题「是别人干的」记为 $h = 0$。为计算 posterior probability $P(h = 1 \mid b = 1, m = 1)$，我们需要定义 $P(h \mid m = 1)$、$P(b \mid h = 1, m = 1)$ 与 $P(b = 1 \mid h = 0, m = 1)$。由统计数字可以读出 $P(h = 1 \mid m = 1) = 0.28$。又若一亿名女性中有两百万名被殴打，则 $P(b = 1 \mid h = 0, m = 1) = 0.02$。最后，我们需要 $P(b \mid h = 1, m = 1)$ 的取值：如果一个男人谋杀了妻子，那么这有多大可能是他第一次对她动手？我猜这相当不可能；所以也许 $P(b = 1 \mid h = 1, m = 1)$ 取 0.9 或更大。

于是由 Bayes' theorem，

```math
P(h = 1 \mid b = 1, m = 1) = \frac{0.9 \times 0.28}{0.9 \times 0.28 + 0.02 \times 0.72} \simeq 95\%. \tag{3.42}
```

要让 p.58 上那位律师的油滑之处显形，一个办法是构造出与他逻辑结构完全相同、却明显是错误的论证。例如，律师完全可以说：「S 夫人不仅被谋杀了，她还是在下午 4:02 到 4:03 之间被谋杀的。从统计上讲，每一百万名打妻子的人里只有一个真的会在下午 4:02 到 4:03 之间谋杀妻子。所以打妻子根本不是有力证据。事实上，仅凭打妻子的证据，他在这个时段以这种方式谋杀妻子的可能性极低 —— 只有百万分之一的机会。」

#### <span style="color:#2471a3;">**[solution]**</span> Solution to exercise 3.13（习题 3.13 的解答，p.58）

有两个假设。$H_0$：你的号码是 740511；$H_1$：它是别的号码。data $D$ 是「我拨 740511 时听到忙音」。给定各假设时 $D$ 的概率是多少？若你的号码就是 740511，那么我们预期必然听到忙音：

```math
P(D \mid H_0) = 1.
```

另一方面，若 $H_1$ 为真，那么所拨号码返回忙音的概率小于 1，因为还可能有别的结果（例如回铃音，或「号码不可达」信号）。这个概率 $P(D \mid H_1)$ 的取值，取决于「一个与你号码相近的随机电话号码是有效号码」的概率 $\alpha$，以及「你拨一个有效号码时得到忙音」的概率 $\beta$。

据我的电话簿规模估计，剑桥大约有 75 000 个有效号码，长度都是六位数字。所以随机一个六位数字号码有效的概率约为 $75\,000/10^{6} = 0.075$。若把以 0、1、9 开头的号码排除在随机选择之外，则概率 $\alpha$ 约为 $75\,000/700\,000 \simeq 0.1$。若假定电话号码是成簇分布的，那么记错的号码比随机号码更可能有效；所以在 $H_1$ 为真的前提下，我们猜的那个号码有效的概率 $\alpha$ 可能大于 0.1。无论如何，$\alpha$ 必定在 0.1 与 1 之间。我们可以把这个不确定性带着往下算，看它在最后到底有多要紧。

拨一个有效号码时得到忙音的概率 $\beta$，等于你认为「在你试着拨号的那一刻，处于占线或未挂好状态的话机」所占的比例。这个比例随城镇、随时段而变。在剑桥的白天，我猜大约 1% 的话机占线；凌晨四点则可能是 0.1% 或更低。

概率 $P(D \mid H_1)$ 是 $\alpha$ 与 $\beta$ 的乘积，即约为 $0.1 \times 0.01 = 10^{-3}$。按我们的估计，拨一个随机号码而得到忙音的机会约为千分之一；若有效号码成簇很强，则为百分之一；若在凌晨拨号，则为万分之一。

这些 data 如何影响你对自己号码的信念？后验概率比等于 likelihood ratio 乘先验概率比：

```math
\frac{P(H_0 \mid D)}{P(H_1 \mid D)} = \frac{P(D \mid H_0)}{P(D \mid H_1)}\,\frac{P(H_0)}{P(H_1)}. \tag{3.43}
```

likelihood ratio 约为 100 比 1 或 1000 比 1，所以后验概率比会朝有利于 $H_0$ 的方向摆动 100 或 1000 倍。若 $H_0$ 的先验概率是 0.5，则后验概率为

```math
P(H_0 \mid D) = \frac{P(H_0 \mid D)/P(H_1 \mid D)}{1 + P(H_0 \mid D)/P(H_1 \mid D)} \simeq 0.99 \ \text{or}\ 0.999. \tag{3.44}
```

> <span style="color:#7f8c8d;">〔式 (3.44) 的分子在扫描件中因排版丢失，此处按上下文（后验概率比 $R = P(H_0 \mid D)/P(H_1 \mid D)$，且 $P(H_0 \mid D) = R/(1+R)$）补回。〕</span>

<!-- ===== p075 ===== -->
> <span style="color:#7f8c8d;">p.75 ⇄ 书内 p.63</span>

#### <span style="color:#2471a3;">**[solution]**</span> Solution to exercise 3.15（习题 3.15 的解答，p.59）

我们比较模型 $H_0$（硬币公平）与 $H_1$（硬币有偏，其 bias 的先验取均匀分布 $P(p \mid H_1) = 1$）。〔在我看来，用均匀先验是合理的，因为我知道有些硬币 —— 比如美国的一分硬币 —— 以边缘为轴旋转时 bias 很严重；所以 $p = 0.01$、$p = 0.1$ 或 $p = 0.95$ 这些情形并不会让我意外。〕

当我提到 $H_0$（硬币公平）时，一个学究式的人会说：「竟然去考虑硬币公平，太荒谬了 —— 任何硬币必定在某种程度上是有偏的。」我当然同意。所以请学究们善意地把 $H_0$ 理解为「硬币在千分之一的精度内是公平的，即 $p \in 0.5 \pm 0.001$」。

likelihood ratio 为：

```math
\frac{P(D \mid H_1)}{P(D \mid H_0)} = \frac{140!\,110!}{251!} \Big/ 2^{-250} = 0.48. \tag{3.45}
```

[Figure 3.10：在两种假设下「正面个数」的概率分布 —— $H_0$ 表示硬币公平，$H_1$ 表示硬币有偏且其 bias 的先验为均匀分布。观测结果（$D = 140$ 次正面）给出的弱证据**支持** $H_0$，即「硬币公平」这一假设。横轴为 0 到 250 次正面，纵轴概率密度 0 到 0.05；图中标出 $H_0$（窄峰，位于 125 附近）与 $H_1$（宽分布）]

所以这些 data 几乎不为任何一方提供证据；事实上，它们提供了**弱**证据（二比一）支持 $H_0$！

「不，不」，相信有偏的人反驳道，「你那愚蠢的均匀 prior 并不代表我对有偏硬币的 bias 的先验信念 —— 我预期只有很小的 bias」。为了尽可能对 $H_1$ 宽厚，让我们看看若把 prior 设得「有先见之明」，它能表现得多好。我们允许形如

```math
P(p \mid H_1, \alpha) = \frac{1}{Z(\alpha)}\, p^{\alpha-1}(1-p)^{\alpha-1}, \quad \text{where } Z(\alpha) = \Gamma(\alpha)^{2}/\Gamma(2\alpha) \tag{3.46}
```

的 prior（这是 Beta distribution；原始的均匀 prior 由 $\alpha = 1$ 重现）。通过调整 $\alpha$，$H_1$ 相对 $H_0$ 的 likelihood ratio

```math
\frac{P(D \mid H_1, \alpha)}{P(D \mid H_0)} = \frac{\Gamma(140+\alpha)\,\Gamma(110+\alpha)\,\Gamma(2\alpha)\,2^{250}}{\Gamma(250+2\alpha)\,\Gamma(\alpha)^{2}}, \tag{3.47}
```

<!-- ===== p076 ===== -->
> <span style="color:#7f8c8d;">p.76 ⇄ 书内 p.64</span>

可以略微增大。图 3.11 给出了若干 $\alpha$ 取值下的结果。即使取最有利的 $\alpha$（$\alpha \simeq 50$），likelihood ratio 也只能达到约二比一，支持 $H_1$。

| $\alpha$ | $P(D \mid H_1, \alpha) \big/ P(D \mid H_0)$ |
|:--:|:--:|
| 0.37 | 0.25 |
| 1.0 | 0.48 |
| 2.7 | 0.82 |
| 7.4 | 1.3 |
| 20 | 1.8 |
| 55 | 1.9 |
| 148 | 1.7 |
| 403 | 1.3 |
| 1096 | 1.1 |

<span style="color:#7f8c8d;">Table / Figure 3.11 ── 对若干先验分布 hyperparameter $\alpha$ 取值的 likelihood ratio（data 为 250 次投掷中 140 次正面）。</span>

结论是：这些 data 并不「非常可疑」。它们最多只能被解释为「以二比一的强度支持两个假设中的某一个」。

这些软弱的 likelihood ratios 是 priors 过于拘束造成的吗？有没有办法得出「非常可疑」的结论？按 likelihood 的意义与 data 最匹配的 prior，是把 $p$ 以概率一钉在 $f \equiv 140/250$ 的那个 prior。我们把这个模型叫 $H^{*}$。其 likelihood ratio 为 $P(D \mid H^{*})/P(D \mid H_0) = 2^{250} f^{140}(1 - f)^{110} = 6.1$。所以，这些 data 对「不存在 bias」这一假设所能凑出的最强证据，是六比一。

| $\alpha$ | $P(D \mid H_1, \alpha) \big/ P(D \mid H_0)$ |
|:--:|:--:|
| 0.37 | 0.32 |
| 1.0 | 0.61 |
| 2.7 | 1.0 |
| 7.4 | 1.6 |
| 20 | 2.2 |
| 55 | 2.3 |
| 148 | 1.9 |
| 403 | 1.4 |
| 1096 | 1.2 |

<span style="color:#7f8c8d;">Table / Figure 3.12 ── 当 data 为 250 次试验中 141 次正面时，对若干 hyperparameter $\alpha$ 取值的 likelihood ratio。</span>

既然我们正在注意「抽样理论」统计学所产生的荒谬误导性答案（比如我们刚解完的那道题里 7% 的 p-value），那就再补一刀。如果对数据集做一点微小改动 —— 把 250 次投掷中的正面数从 140 增加到 141 —— 我们会发现 p-value 跌到那个神秘数值 0.05 以下（p-value 为 0.0497）。抽样理论统计学家会欣然尖叫：「得到像 141 次正面这样极端结果的概率小于 0.05 —— 因此我们在 5% 的 significance level 上拒绝零假设。」正确的答案由图 3.12 中若干 $\alpha$ 取值给出。此表中值得强调的数值有两个：一是 $H_1$ 使用标准均匀 prior 时的 likelihood ratio，它是 1:0.61，**支持**零假设 $H_0$；二是从 $H_1$ 角度看最有利的 $\alpha$ 取值，也只能给出约 2.3:1 的 likelihood ratio 支持 $H_1$。

**Be warned!（警告！）** p-value 为 0.05 常被解读为「赔率约以二十比一不利于零假设」。但此例的真相是：这些证据或者略微支持零假设，或者（依 prior 的选择）至多以 2.3 比一不利于它。

经典统计学的 p-values 与「significance levels」应当以极度审慎的态度对待。**避开它们！** 说教到此结束。

<!-- ===== p077 ===== -->
> <span style="color:#7f8c8d;">p.77 ⇄ 书内 p.65</span>

## Part I — Data Compression（第一编：数据压缩）

<!-- ===== p078 ===== -->
> <span style="color:#7f8c8d;">p.78 ⇄ 书内 p.66</span>

### About Chapter 4（关于第 4 章）

本章讨论如何度量一次随机实验结果的 information content。

本章有几处难点。若你觉得数学细节吃力，就粗略读过、继续前行 —— 即使不掌握本章的工具，你也能享受第 5、6 章。

在读第 4 章之前，你应当已读过第 2 章，并做过习题 2.21–2.25 与 2.16（pp.36–37），以及下面这道习题 4.1。

下面这道习题意在帮你思考「如何度量 information content」。

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 4.1. <span style="color:#7f8c8d;">[2, p.69]</span>

– Please work on this problem before reading Chapter 4.（请在第 4 章之前先做这道题。）

You are given 12 balls, all equal in weight except for one that is either heavier or lighter. You are also given a two-pan balance to use. In each use of the balance you may put any number of the 12 balls on the left pan, and the same number on the right pan, and push a button to initiate the weighing; there are three possible outcomes: either the weights are equal, or the balls on the left are heavier, or the balls on the left are lighter. Your task is to design a strategy to determine which is the odd ball and whether it is heavier or lighter than the others in as few uses of the balance as possible.

While thinking about this problem, you may find it helpful to consider the following questions:

> (a) How can one measure information?
>
> (b) When you have identified the odd ball and whether it is heavy or light, how much information have you gained?
>
> (c) Once you have designed a strategy, draw a tree showing, for each of the possible outcomes of a weighing, what weighing you perform next. At each node in the tree, how much information have the outcomes so far given you, and how much information remains to be gained?
>
> (d) How much information is gained when you learn (i) the state of a flipped coin; (ii) the states of two flipped coins; (iii) the outcome when a four-sided die is rolled?
>
> (e) How much information is gained on the first step of the weighing problem if 6 balls are weighed against the other 6? How much is gained if 4 are weighed against 4 on the first step, leaving out 4 balls?

> <span style="color:#7f8c8d;">[notation 边注] 记号一览：$x \in A$ 表示 $x$ 是集合 $A$ 的成员；$S \subset A$ 表示 $S$ 是 $A$ 的子集；$S \subseteq A$ 表示 $S$ 是 $A$ 的子集或等于 $A$；$V = B \cup A$ 表示 $V$ 是集合 $B$ 与 $A$ 的并集；$V = B \cap A$ 表示 $V$ 是 $B$ 与 $A$ 的交集；$|A|$ 表示集合 $A$ 中元素的个数。</span>

<!-- ===== p079 ===== -->
> <span style="color:#7f8c8d;">p.79 ⇄ 书内 p.67</span>

## 4 The Source Coding Theorem（信源编码定理）

### 4.1 How to measure the information content of a random variable?（如何度量一个随机变量的 information content？）

接下来几章我们要讨论概率分布与随机变量。绝大多数时候，用马虎点的记号就够了；但偶尔我们需要精确的记号。以下就是我们在第 2 章确立的记号。

#### <span style="color:#2471a3;">**[definition]**</span> <span style="color:#c0392b">Ensemble（系综）</span>

一个 **ensemble** $X$ 是一个三元组 $(x, \mathcal{A}_X, P_X)$，其中结果 $x$ 是某个随机变量的取值，该随机变量取遍一个可能值集合中的某一个，

```math
\mathcal{A}_X = \{a_1, a_2, \ldots, a_i, \ldots, a_I\},
```

各值具有概率

```math
P_X = \{p_1, p_2, \ldots, p_I\}, \quad \text{with } P(x = a_i) = p_i,\ p_i \ge 0 \text{ and } \sum_{a_i \in \mathcal{A}_X} P(x = a_i) = 1.
```

我们如何度量这样一个 ensemble 中结果 $x = a_i$ 的 information content？本章要考察两条主张：

1. **Shannon information content**

```math
h(x = a_i) \equiv \log_2 \frac{1}{p_i} \tag{4.1}
```

是结果 $x = a_i$ 的 information content 的一个合理度量；以及

2. **ensemble 的 entropy**

```math
H(X) = \sum_i p_i \log_2 \frac{1}{p_i} \tag{4.2}
```

是该 ensemble 的**平均** information content 的一个合理度量。

[Figure 4.1：Shannon information content $h(p) = \log_2 \frac{1}{p}$ 与 binary entropy function $H_2(p) = H(p, 1-p) = p \log_2 \frac{1}{p} + (1-p)\log_2 \frac{1}{1-p}$ 作为 $p$ 的函数图。左图 $h(p)$ 在 $p \to 0$ 时发散（$p=0.001$ 时 $h=10.0$；$p=0.01$ 时 6.6；$p=0.1$ 时 3.3；$p=0.2$ 时 2.3；$p=0.5$ 时 1.0），右图 $H_2(p)$ 呈帽形，$p=0.5$ 时取最大值 1]

图 4.1 给出了概率为 $p$ 的结果的 Shannon information content 作为 $p$ 的函数。一个结果越不可能，其 Shannon information content 越大。图 4.1 同时还给出了 **binary entropy function**（二元熵函数）

```math
H_2(p) = H(p, 1-p) = p \log_2 \frac{1}{p} + (1-p)\log_2 \frac{1}{1-p}, \tag{4.3}
```

它是字母表与概率分布为 $\mathcal{A}_X = \{\mathrm{a}, \mathrm{b}\}$、$P_X = \{p, 1-p\}$ 的那个 ensemble $X$ 的 entropy。

<!-- ===== p080 ===== -->
> <span style="color:#7f8c8d;">p.80 ⇄ 书内 p.68</span>

### Information content of independent random variables（独立随机变量的 information content）

为什么 $\log 1/p_i$ 会与 information content 有关？为什么不是 $p_i$ 的某个别的函数？这个问题我们稍后会详细探讨；但先注意函数 $h(x) = \log 1/p(x)$ 的这个漂亮性质。

设想你去了解两个**独立**随机变量 $x$ 与 $y$ 的取值。独立的定义是：概率分布可分解为乘积

```math
P(x, y) = P(x)P(y). \tag{4.4}
```

直觉上，我们可能希望任何「获得的信息量」的度量都具备**可加性** —— 也就是说，对于独立随机变量 $x$ 与 $y$，「同时得知 $x$ 与 $y$ 所得的信息」应当等于「只得知 $x$ 所得的信息」加上「只得知 $y$ 所得的信息」。

结果 $x, y$ 的 Shannon information content 是

```math
h(x, y) = \log \frac{1}{P(x, y)} = \log \frac{1}{P(x)P(y)} = \log \frac{1}{P(x)} + \log \frac{1}{P(y)}, \tag{4.5}
```

所以它确实满足

```math
h(x, y) = h(x) + h(y), \quad \text{if } x \text{ and } y \text{ are independent}. \tag{4.6}
```

#### <span style="color:#2471a3;">**[exercise]**</span> Exercise 4.2. <span style="color:#7f8c8d;">[1, p.86]</span>

Show that, if $x$ and $y$ are independent, the entropy of the outcome $x, y$ satisfies

```math
H(X, Y) = H(X) + H(Y). \tag{4.7}
```

用文字说：**对独立变量，entropy 是可加的。**

下面我们用一些例子来探讨这些想法；随后在 §4.4 以及第 5、6 章中，我们将证明 Shannon information content 与 entropy 同「描述一次实验结果所需的比特数」有关。

### The weighing problem: designing informative experiments（称球问题：设计有信息量的实验）

你解出称球问题（习题 4.1，p.66）了吗？确定吗？注意：三次使用天平（读数分别为「左重」「右重」「平衡」）时，可设想的结果数为 $3^{3} = 27$，而世界的可能状态数为 24：那个异球可以是十二个球中的任意一个，且它可能偏重或偏轻。所以原则上这个问题三次称量可解 —— 但两次不行，因为 $3^{2} < 24$。

若你已知道如何在三次称量中确定异球及其偏重偏轻，可以继续读下去。若你还没找到一种**总能**在三次内达成的策略，我鼓励你再想想习题 4.1。

你的策略为什么最优？你那一串称量究竟凭什么让有用的信息尽可能快地积累起来？答案是：在一个最优流程的每一步，三种结果（「左重」「右重」「平衡」）都尽可能接近等概率。一个最优解示于图 4.2。

[Figure 4.2：称球问题的最优策略树 —— 每个节点是一次称量，三条分支对应「左重 / 平衡 / 右重」，叶子标出异球的身份与偏重偏轻。原图印在下页（p.69），本切片（止于 p.68）只包含图号引用]

次优的策略 —— 例如第一步把 1–6 号球放在一盘、7–12 号球放在另一盘相称 —— 并不能让所有结果等概率：这两组球**永远不可能平衡**，所以只可能出现「左重」与「右重」两种结果。这样一个二元结果只能排除一半的可能假设，
