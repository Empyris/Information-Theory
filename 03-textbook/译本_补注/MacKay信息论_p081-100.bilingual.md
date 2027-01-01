# 第 4 章 The Source Coding Theorem（信源编码定理）· 双语对照

> 源书：David J.C. MacKay, Information Theory, Inference, and Learning Algorithms (CUP 2003, Version 7.2)，本块 PDF p081-p100 = 书内 p069-p088
>
> <span style="color:#7f8c8d">术语约定：核心信息论术语首现给 `English（中文）`，之后一律使用 English 原词。公式行内 `$...$`，块级三反引号 math 围栏；图以 `[Figure N：描述]` 保留。</span>

<!-- ===== p081 ===== -->
<span style="color:#7f8c8d">书内 p069 ｜ 4.1: How to measure the information content of a random variable?</span>

[Figure 4.2：weighing problem（天平称重问题）的一个最优解。每一步有两个方框：左框显示哪些 hypothesis（假设）仍然可能；右框显示下一次称重要上秤的球。24 个 hypothesis 记作 1+, . . . , 12-，例如 1+ 表示 1 号球是 odd ball（异球）且它是 heavy（偏重）的。称重通过列出两侧盘上的球名来书写，两侧之间用一条线分开；例如在第一次称重中，球 1、2、3、4 放在左边，球 5、6、7、8 放在右边。在每一组三支箭头中，上方箭头指向左边更重的情形，中间箭头指向右边更重的情形，下方箭头指向两边 balanced（平衡）的情形。三个被标注的点对应 impossible（不可能）的结果。]

（承接上一页）于是，一个会用到这类结果的策略，有时必须花更长时间才能找到正确答案。

「结果应当尽可能接近 equiprobable（等概率）」这一洞见，使得寻找最优策略变得容易。第一次称重必须把 24 个可能 hypothesis 分成三组、每组八个。随后第二次称重的选法必须给出 hypothesis 的 3:3:2 划分。

于是我们或许可以这样下结论：

> 当结果上的 probability distribution（概率分布）是 uniform（均匀）时，一个随机实验的结果保证是信息量最大的。

这个结论与你在解 exercise 2.25（p.37）时证明过的 entropy（熵）的性质一致：如果所有结果等概率 $p_i = 1/|\mathcal{A}_X|$，那么 ensemble（系综）$X$ 的 entropy 最大。

#### Guessing games（猜数游戏）

在 twenty questions（二十问）游戏里，一个人心里想一个物体，另一个人通过问答案为 yes/no 的问题来猜这个物体是什么，例如「它是活的吗？」或「它是人吗？」。目标是用尽可能少的问题确定这个物体。玩这个游戏的最佳策略是什么？为简单起见，设想我们玩的是 twenty questions 里相当乏味的一种版本，叫做 sixty-three（六十三）。

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 4.3（例 4.3）</span>

游戏 sixty-three。要用多少个 yes/no 问题，才能确定 0 到 63 之间的一个整数 $x$？

直觉上，最好的问题会接连把 64 种可能划分成大小相等的集合。六个问题就够了。一个合理的策略问下列问题：

```math
\begin{aligned}
1 &: \quad \text{is } x \ge 32?\\
2 &: \quad \text{is } x \bmod 32 \ge 16?\\
3 &: \quad \text{is } x \bmod 16 \ge 8?\\
4 &: \quad \text{is } x \bmod 8 \ge 4?\\
5 &: \quad \text{is } x \bmod 4 \ge 2?\\
6 &: \quad \text{is } x \bmod 2 = 1?
\end{aligned}
```

[记号 $x \bmod 32$ 读作「$x$ 模 32」，表示 $x$ 除以 32 之后的余数；例如 $35 \bmod 32 = 3$，$32 \bmod 32 = 0$。]

这些问题的答案，如果从 {yes, no} 翻译成 {1, 0}，就给出 $x$ 的 binary expansion（二进制展开），例如 $35 \to 100011$。$\square$

<!-- ===== p082 ===== -->
<span style="color:#7f8c8d">书内 p070 ｜ 4 -- The Source Coding Theorem</span>

这个例子里各结果的 Shannon information content（Shannon 信息量）是多少？如果我们假设 $x$ 的所有取值等可能，那么这些问题的答案是相互 independent（独立）的，每个答案的 Shannon information content 都是 $\log_2(1/0.5) = 1$ bit；获得的 Shannon information 总量总是六个 bit。此外，我们从这些问题中学到的数 $x$ 是一个六 bit 的二进制数。我们的提问策略定义了一种把随机变量 $x$ 编码成二进制文件的方式。

到此为止，Shannon information content 是说得通的：它度量的是一个编码 $x$ 的二进制文件的长度。然而，我们还没有研究结果概率不等的 ensemble。在那里，Shannon information content 是否仍然说得通？

<!-- ===== p083 ===== -->
<span style="color:#7f8c8d">书内 p071 ｜ 4.1: How to measure the information content of a random variable?</span>

[Figure 4.3：一局 submarine（潜艇）游戏。潜艇在第 49 次尝试时被击中。]

#### The game of submarine: how many bits can one bit convey?（submarine 游戏：一个 bit 能传递多少 bit？）

在 battleships（战舰）游戏里，每个玩家把一支舰队藏在用方格网表示的海域中。每一轮，一个玩家向对方海域的某一格开火，试图击中对方的船。对诸如「G3」这样被选中的格子，回应可能是「miss（未中）」、「hit（击中）」或「hit and destroyed（击中并击沉）」。

在 battleships 的一个乏味版本里，这个版本叫做 submarine，每个玩家只把一艘潜艇藏在 $8 \times 8$ 网格的某一格里。图 4.3 显示了游戏进行中的几幅画面：圆圈代表正在被开火的格子，而 $\cdot$ 表示结果为 miss 的格子，记作 $x = n$；潜艇在第 49 次尝试时被击中（结果 $x = y$，用符号 $\bullet$ 表示）。

玩家每打一枪都定义一个 ensemble。两个可能的结果是 $\{y, n\}$，分别对应 hit 与 miss，它们的概率取决于棋盘的状态。开始时，$P(y) = 1/64$，$P(n) = 63/64$。在第二次射击时，如果第一枪没中，$P(y) = 1/63$，$P(n) = 62/63$。在第三次射击时，如果前两枪都没中，$P(y) = 1/62$，$P(n) = 61/62$。

从一个结果 $x$ 获得的 Shannon information 是 $h(x) = \log(1/P(x))$。如果我们运气好，第一枪就击中潜艇，那么

```math
h(x) = h^{(1)}(y) = \log_2 64 = 6 \text{ bits}. \qquad (4.8)
```

现在看来，一个二值结果能够传达六个 bit，也许显得有点奇怪。但我们学到了藏身之处，它本来可以是 64 个格子中的任何一个；所以，靠一个幸运的二值问题，我们确实学到了六个 bit。

如果第一枪没中呢？从这个结果获得的 Shannon information 是

```math
h(x) = h^{(1)}(n) = \log_2 \frac{64}{63} = 0.0227 \text{ bits}. \qquad (4.9)
```

这说得通吗？并不那么显然。我们继续往下走。如果第二枪也没中，第二个结果的 Shannon information content 是

```math
h^{(2)}(n) = \log_2 \frac{63}{62} = 0.0230 \text{ bits}. \qquad (4.10)
```

如果我们连打三十二枪都没中（每次都打新格子），获得的 Shannon information 总量是

```math
\begin{aligned}
&\log_2 \frac{64}{63} + \log_2 \frac{63}{62} + \cdots + \log_2 \frac{33}{32}\\
&\quad = 0.0227 + 0.0230 + \cdots + 0.0430 = 1.0 \text{ bit}. \qquad (4.11)
\end{aligned}
```

<!-- ===== p084 ===== -->
<span style="color:#7f8c8d">书内 p072 ｜ 4 -- The Source Coding Theorem</span>

为什么是这个整数？那么，我们学到了什么？我们现在知道潜艇不在我们开过火的 32 个格子中的任何一个里；学到这个事实，就相当于玩一局 sixty-three（p.70），把「$x$ 是不是我打过的那三十二个格子对应的数字之一？」作为第一个问题，并收到答案「不是」。这个答案排除了 half of the hypotheses（一半假设），所以它给了我们一个 bit。

在 48 次不中之后，获得的信息是两个 bit：未知位置已经被缩小到原 hypothesis 空间（假设空间）的四分之一。

如果我们在第 49 枪击中潜艇，此时还剩 16 个格子呢？这个结果的 Shannon information content 是

```math
h^{(49)}(y) = \log_2 16 = 4.0 \text{ bits}. \qquad (4.12)
```

所有结果的 Shannon information content 总量是

```math
\begin{aligned}
&\log_2 \frac{64}{63} + \log_2 \frac{63}{62} + \cdots + \log_2 \frac{17}{16} + \log_2 \frac{16}{1}\\
&\quad = 0.0227 + 0.0230 + \cdots + 0.0874 + 4.0 = 6.0 \text{ bits}. \qquad (4.13)
\end{aligned}
```

所以一旦我们知道潜艇在哪里，获得的 Shannon information content 总量就是六个 bit。

这个结果与我们在潜艇还剩多少个格子可挑时击中它无关——在 (4.13) 式中是 16 个。如果击中时还剩 $n$ 个格子可挑，那么获得的信息总量是

```math
\begin{aligned}
&\log_2 \frac{64}{63} + \log_2 \frac{63}{62} + \cdots + \log_2 \frac{n+1}{n} + \log_2 \frac{n}{1}\\
&\quad = \log_2 \frac{64}{63} \cdot \frac{63}{62} \cdots \frac{n+1}{n} \cdot \frac{n}{1} = \log_2 \frac{64}{1} = 6 \text{ bits}. \qquad (4.14)
\end{aligned}
```

到目前这些例子教给我们什么？我认为 submarine 这个例子相当有说服力地支持了如下主张：Shannon information content 是信息量的一个合理度量。而 sixty-three 这个游戏表明，Shannon information content 可以与「编码一个随机实验结果的文件有多大」紧密相关，这就暗示了它与 data compression（数据压缩）之间可能的联系。

万一你还没被说服，我们再看一个例子。

#### The Wenglish language（Wenglish 语言）

Wenglish 是一门类似英语的语言。Wenglish 的句子由词组成，词从 Wenglish 词典中随机抽取；该词典含 $2^{15} = 32{,}768$ 个词，所有词长都是五个字符。词典中的每个词，都是按图 2.1 中 a. . . z 上的概率分布随机取五个字母构造出来的。

词典中的一些条目按字母顺序列在图 4.4 中。注意词典中的词数（32,768）远小于长度为五个字母的全部可能词数 $26^5 \simeq 12{,}000{,}000$。

由于字母 z 的概率约为 1/1000，词典中只有 32 个词以字母 z 开头。相比之下，字母 a 的概率约为 0.0625，有 2048 个词以字母 a 开头。在那 2048 个词中，有两个以 az 开头，有 128 个以 aa 开头。

[Figure 4.4：Wenglish 词典。]

设想我们正在读一份 Wenglish 文档，并随着字符一个个被我们获得，讨论它们的 Shannon information content。如果我们

<!-- ===== p085 ===== -->
<span style="color:#7f8c8d">书内 p073 ｜ 4.2: Data compression</span>

一次一个词地把文本拿到手，那么每个五字符词的 Shannon information content 是 $\log 32{,}768 = 15$ bits，因为 Wenglish 以等概率使用它所有的词。于是每个字符的平均 information content 是三个 bit。

现在我们看一次一个字符读这份文档时的 information content。比如说，如果一个词的首字母是 a，那么 Shannon information content 是 $\log_2 1/0.0625 = 4$ bits。如果首字母是 z，Shannon information content 是 $\log_2 1/0.001 \approx 10$ bits。因此在第一个字符上，information content 变化极大。然而一个词中五个字符的 information content 总量恰好是 15 bits；所以跟在首字母 z 之后的那些字母，每字符的平均 information content 低于跟在首字母 a 之后的字母。一个罕见的首字母（如 z）确实比一个常见的首字母传达了更多关于「这个词是什么」的信息。

同理，在英语里，如果罕见的字符出现在词首（例如 xyl. . .），那么我们往往能立即辨认出整个词；而以常见字符开头的词（例如 pro. . .）则需要更多字符才能辨认出来。

### 4.2 Data compression（数据压缩）

前面的例子支持了这个想法：一个结果的 Shannon information content 是它的信息量的一个自然度量。improbable（不大可能的）结果确实比 probable（可能的）结果传达更多信息。现在我们通过考察「描述一次实验的结果需要多少个 bit」来讨论一个 source（信源）的 information content。

如果我们能够证明，可以把来自某个特定 source 的数据压缩成一个文件，该文件每 source symbol（信源符号）占 $L$ 个 bit 且能可靠地恢复数据，那么我们就会说，该 source 的平均 information content 至多是每符号 $L$ 个 bit。

> <span style="color:#7f8c8d">[note] 这里我们使用「bit」一词的含义是「一个取两个值的符号」，不要把它与 information content 的单位混为一谈。</span>

#### Example: compression of text files（例：文本文件的压缩）

一个文件由一串 byte（字节）组成。一个 byte 由 8 个 bit 组成，它的十进制取值可以在 0 到 255 之间。一个典型的文本文件由 ASCII character set（ASCII 字符集）构成（十进制取值 0 到 127）。这个字符集只用到 byte 八个 bit 中的七个。

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 4.4 [1, p.86]</span>

By how much could the size of a file be reduced given that it is an ASCII file? How would you achieve this reduction?

<!-- ===== p086 ===== -->
<span style="color:#7f8c8d">书内 p074 ｜ 4 -- The Source Coding Theorem</span>

直觉上，如下断言似乎是合理的：一个 ASCII 文件所含的信息量是同样大小的任意文件的 7/8，因为在我们还没看这个文件之前，八个 bit 里就已经有一个是已知的了。这是 redundancy（冗余）的一个简单例子。大多数数据 source 还有进一步的 redundancy：英语文本文件以不等的频率使用 ASCII 字符；某些字母对出现的概率高于其他字母对；而只要给定上下文和对文本的 semantic understanding（语义理解），整个词都可以预测出来。

#### 一些简单的 data compression 方法，它们定义了 information content 的度量

度量一个随机变量 information content 的一种方法，就是简单地去数可能结果的个数 $|\mathcal{A}_X|$。（集合 $A$ 中元素的个数记作 $|A|$。）如果我们给每个结果一个二进制名字，那么每个名字的长度就是 $\log_2 |\mathcal{A}_X|$ bit，前提是 $|\mathcal{A}_X|$ 恰好是 2 的幂。于是我们作如下定义。

#### <span style="color:#2471a3;">**[definition]**</span> <span style="color:#2471a3">Definition（定义）：raw bit content（原始 bit 含量）</span>

<span style="color:#00838f">$X$ 的 raw bit content 是</span>

```math
H_0(X) = \log_2 |\mathcal{A}_X|. \qquad (4.15)
```

<span style="color:#00838f">$H_0(X)$ 是「总能把 ensemble $X$ 中的一个结果确定出来的二进制问题个数」的下界。它是一个 additive（可加的）量：有序对 $x, y$ 有 $|\mathcal{A}_X||\mathcal{A}_Y|$ 个可能结果，其 raw bit content 满足</span>

```math
H_0(X, Y) = H_0(X) + H_0(Y). \qquad (4.16)
```

这个 information content 的度量不包含任何 probabilistic（概率的）成分，与它对应的编码规则也不「压缩」source 数据，它只是把每个结果映射成一个定长的二进制串。

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 4.5 [2, p.86]</span>

Could there be a compressor that maps an outcome x to a binary code c(x), and a decompressor that maps c back to x, such that every possible outcome is compressed into a binary code of length shorter than H0(X) bits?

尽管一个简单的计数论证就表明，不可能做出一个能让所有文件都变小的可逆压缩程序，业余压缩爱好者却经常宣称自己发明了这样的程序——甚至还宣称，把自己的压缩器反复作用于已压缩文件，就能进一步压缩它们。更奇怪的是，专利已经被授予这些当代炼金术士。进一步的阅读材料见 comp.compression 的 frequently asked questions（常见问题）。

一个「压缩器」要真正压缩文件，只有两条路：

1. lossy compressor（有损压缩器）压缩某些文件，但把某些文件映射到同一个编码。我们假定用户要求完美恢复 source 文件，所以一旦碰上这些 confusable files（可混淆文件）中的某一个，就导致失败（不过在 image compression 这类应用中，lossy compression 被视为可接受）。我们用 $\delta$ 记 source 串属于那些 confusable files 的概率，于是 lossy compressor 有一个 $\delta$ 的失败概率。如果 $\delta$ 可以做得非常小，那么 lossy compressor 在实践中可能是有用的。

2. lossless compressor（无损压缩器）把所有文件映射到不同的编码；如果它缩短了某些文件，就必然使另一些文件变长。我们设法设计压缩器，使得「文件被拉长」的概率很小，而「文件被缩短」的概率很大。

本章我们讨论一个简单的 lossy compressor。在随后的章节中我们讨论 lossless compression 方法。

### 4.3 Information content defined in terms of lossy compression（用 lossy compression 定义 information content）

无论构造哪一类压缩器，我们都需要想办法把不同结果的概率考虑进来。设想比较两个文本文件的 information content——一个文件里 128 个 ASCII 字符等概率使用，另一个文件里字符按它们在英语文本中的频率使用。我们能否定义一个 information content 的度量，把这两个文件区分开来？直觉上，后一个文件每字符所含的信息更少，因为它更可预测。

<!-- ===== p087 ===== -->
<span style="color:#7f8c8d">书内 p075 ｜ 4.3: Information content defined in terms of lossy compression</span>

利用「某些符号概率更小」这一知识，一种简单做法是：设想把观测值 recode（重新编码）到一个更小的 alphabet（字母表）上——从而失去编码某些不大可能符号的能力——然后度量新 alphabet 的 raw bit content。例如，在压缩英语文本时我们可以冒个险，猜最不频繁的字符不会出现，做一个缩减的 ASCII 码，略去字符 { !, @, #, %, ^, *, ~, <, >, /, \, _, {, }, [, ], | }，这样就把 alphabet 缩小了十七个。我们愿意承担的风险越大，最终得到的 alphabet 就越小。

我们引入一个参数 $\delta$ 来描述使用这种压缩方法时承担的风险：$\delta$ 是「结果 $x$ 没有名字」的概率。

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 4.6（例 4.6）</span>

设

```math
\mathcal{A}_X = \{ a, b, c, d, e, f, g, h \}, \qquad (4.17)
```

以及 $P_X = \{\, \tfrac{1}{4}, \tfrac{1}{4}, \tfrac{1}{4}, \tfrac{3}{16}, \tfrac{1}{64}, \tfrac{1}{64}, \tfrac{1}{64}, \tfrac{1}{64} \,\}$。

这个 ensemble 的 raw bit content 是 3 bit，对应 8 个二进制名字。但注意 $P(x \in \{a, b, c, d\}) = 15/16$。所以如果我们愿意承担 $\delta = 1/16$ 的风险（即 $x$ 没有名字），那么四个名字就够了——是「每个 $x \in \mathcal{A}_X$ 都有名字」时所需名字数的一半。

Table 4.5 给出了在 $\delta = 0$ 与 $\delta = 1/16$ 两种情况下可以给各结果的二进制名字。当 $\delta = 0$ 时编码结果需要 3 bit；当 $\delta = 1/16$ 时只需 2 bit。

[Table 4.5：两种失败概率 $\delta$ 下给结果的二进制名字。

| $\delta = 0$ | | $\delta = 1/16$ | |
|---|---|---|---|
| $x$ | $c(x)$ | $x$ | $c(x)$ |
| a | 000 | a | 00 |
| b | 001 | b | 01 |
| c | 010 | c | 10 |
| d | 011 | d | 11 |
| e | 100 | e | – |
| f | 101 | f | – |
| g | 110 | g | – |
| h | 111 | h | – |]

现在把这个想法形式化。要做一个风险为 $\delta$ 的压缩策略，我们取尽可能小的子集 $S$，使得 $x$ 不在 $S$ 中的概率小于或等于 $\delta$，即 $P(x \in S) \ge 1 - \delta$。对每个 $\delta$ 的取值，我们于是可以定义一个新的 information content 度量——这个最小子集 $S$ 的大小之对数。[在若干元素概率相同的 ensemble 中，可能存在若干个包含不同元素的最小（同大小）子集，但重要的只是它们的大小（彼此相等），故我们不再纠缠这个歧义。]

#### <span style="color:#2471a3;">**[definition]**</span> <span style="color:#2471a3">Definition（定义）：smallest $\delta$-sufficient subset（最小 $\delta$-充分子集）</span>

<span style="color:#00838f">最小的 $\delta$-sufficient subset $S_\delta$ 是 $\mathcal{A}_X$ 的满足</span>

```math
P(x \in S_\delta) \ge 1 - \delta \qquad (4.18)
```

<span style="color:#00838f">的最小子集。子集 $S_\delta$ 可以这样构造：把 $\mathcal{A}_X$ 的元素按概率递减排序，从最可能的元素开始逐个加入，直到总概率达到 $(1-\delta)$。</span>

给最小 sufficient 子集的每个元素指派一个二进制名字，就得到一个 data compression code（数据压缩码）。这个压缩方案引出如下 information content 度量。

#### <span style="color:#2471a3;">**[definition]**</span> <span style="color:#2471a3">Definition（定义）：essential bit content（本质 bit 含量）</span>

<span style="color:#00838f">$X$ 的 essential bit content 是</span>

```math
H_\delta(X) = \log_2 |S_\delta|. \qquad (4.19)
```

注意 $H_0(X)$ 是 $H_\delta(X)$ 在 $\delta = 0$ 时的特例（若对所有 $x \in \mathcal{A}_X$ 都有 $P(x) > 0$）。[当心：不要把 $H_0(X)$ 和 $H_\delta(X)$ 与图 4.1 展示的函数 $H_2(p)$ 混淆。]

图 4.6 把 Example 4.6 的 ensemble 的 $H_\delta(X)$ 作为 $\delta$ 的函数画了出来。

<!-- ===== p088 ===== -->
<span style="color:#7f8c8d">书内 p076 ｜ 4 -- The Source Coding Theorem</span>

[Figure 4.6：(a) $X$ 的结果（来自 Example 4.6（p.75）），按概率排序；(b) essential bit content $H_\delta(X)$。图上标注显示作为 $\delta$ 函数的最小 sufficient set。注意 $H_0(X) = 3$ bit 而 $H_{1/16}(X) = 2$ bit。图中阶梯依次为 $\{a,b,c,d,e,f,g,h\}$、$\{a,b,c,d,e,f,g\}$、$\{a,b,c,d,e,f\}$、$\{a,b,c,d,e\}$、$\{a,b,c,d\}$、$\{a,b,c\}$、$\{a,b\}$、$\{a\}$。]

#### Extended ensembles（扩展 ensemble）

如果我们压缩 source 的符号块，这个压缩方法会更有用吗？

我们现在转向这样的例子：结果 $x = (x_1, x_2, \ldots, x_N)$ 是来自同一个 ensemble $X$ 的 $N$ 个 independent identically distributed（独立同分布，i.i.d.）随机变量构成的串。我们把 ensemble $(X_1, X_2, \ldots, X_N)$ 记作 $X^N$。记住 entropy 对 independent 变量是可加的（exercise 4.2（p.68）），所以 $H(X^N) = N H(X)$。

#### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 4.7（例 4.7）</span>

考虑 $N$ 次 bent coin（弯曲硬币）投掷构成的串，$x = (x_1, x_2, \ldots, x_N)$，其中 $x_n \in \{0, 1\}$，概率为 $p_0 = 0.9$、$p_1 = 0.1$。最可能的串 $x$ 是那些含 0 最多的串。如果 $r(x)$ 是 $x$ 中 1 的个数，那么

```math
P(x) = p_0^{N-r(x)}\, p_1^{r(x)}. \qquad (4.20)
```

要评估 $H_\delta(X^N)$，我们必须找到最小的 sufficient subset $S_\delta$。这个子集将包含所有满足 $r(x) = 0, 1, 2, \ldots$ 直到某个 $r_{\max}(\delta) - 1$ 的 $x$，以及满足 $r(x) = r_{\max}(\delta)$ 的那部分 $x$。图 4.7 和图 4.8 画出了 $N = 4$ 与 $N = 10$ 两种情况下 $H_\delta(X^N)$ 对 $\delta$ 的图形。那些台阶就是 $|S_\delta|$ 改变 1 的 $\delta$ 值，而阶梯斜率发生变化的尖点，正是 $r_{\max}$ 改变 1 的点。

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 4.8 [2, p.86]</span>

What are the mathematical shapes of the curves between the cusps?

对于图 4.6–4.8 所示的例子，$H_\delta(X^N)$ 强烈依赖于 $\delta$ 的取值，所以它似乎不像一个基本的、有用的 information content 定义。但是我们要考察当 $N$（即 $X^N$ 中 independent 变量的个数）增大时会发生什么。我们将发现一个值得注意的结果：$H_\delta(X^N)$ 变得几乎与 $\delta$ 无关——而且对所有 $\delta$ 它都非常接近 $N H(X)$，其中 $H(X)$ 是其中一个随机变量的 entropy。

图 4.9 用 Example 4.7 的二值 ensemble 说明了这一 asymptotic（渐近的）趋势。随着 $N$ 增大，$\frac{1}{N} H_\delta(X^N)$ 成为一个越来越平坦的函数，

<!-- ===== p089 ===== -->
<span style="color:#7f8c8d">书内 p077 ｜ 4.3: Information content defined in terms of lossy compression</span>

[Figure 4.7：(a) 当 $p_1 = 0.1$ 时 ensemble $X^4$ 的十六个结果，按概率排序。(b) essential bit content $H_\delta(X^4)$。上方示意条用竖线长度（不成比例）标出各串的概率。图中标注的分组依次为 $1111$、$1101, 1011, \ldots$、$0110, 1010, \ldots$、$0010, 0001, \ldots$、$0000$。]

[Figure 4.8：$N = 10$ 个二值变量（$p_1 = 0.1$）时的 $H_\delta(X^{10})$。图中曲线标注 $N = 4$ 与 $N = 10$。]

[Figure 4.9：$N = 10, 2^{10}, \ldots, 10^{10}$ 个二值变量（$p_1 = 0.1$）时 $\frac{1}{N} H_\delta(X^N)$ 随 $\delta$ 的变化。$N$ 越大曲线越平。]

<!-- ===== p090 ===== -->
<span style="color:#7f8c8d">书内 p078 ｜ 4 -- The Source Coding Theorem</span>

除了靠近 $\delta = 0$ 与 $\delta = 1$ 的两条尾巴之外。只要我们被允许一个极小的 error probability（错误概率）$\delta$，压缩到 $N H$ bit 就是可能的。即使我们被允许一个大的 error probability，我们也仍然只能压缩到 $N H$ bit。这就是 source coding theorem（信源编码定理）。

[Figure 4.10：上面十五个串是从 $X^{100}$ 中取出的样本，其中 $p_1 = 0.1$、$p_0 = 0.9$。最下面两个串是这个 ensemble 中概率最大与概率最小的串。最后一列给出这些随机串的 log-probabilities（对数概率），可与 entropy $H(X^{100}) = 46.9$ bits 相比较。各样本的 $\log_2 P(x)$ 依次为 $-50.1$、$-37.3$、$-65.9$、$-56.4$、$-53.2$、$-43.7$、$-46.8$、$-56.4$、$-37.3$、$-43.7$、$-56.4$、$-37.3$、$-56.4$、$-59.5$、$-46.8$；全零串为 $-15.2$，全一串为 $-332.1$。]

#### <span style="color:#2471a3;">**[theorem]**</span> <span style="color:#c0392b">Theorem 4.1（定理 4.1）：Shannon's source coding theorem（Shannon 信源编码定理）</span>

设 $X$ 是一个 entropy 为 $H(X) = H$ bit 的 ensemble。给定 $\epsilon > 0$ 与 $0 < \delta < 1$，存在一个正整数 $N_0$，使得对所有 $N > N_0$ 有

```math
\left| \frac{1}{N} H_\delta(X^N) - H \right| < \epsilon. \qquad (4.21)
```

### 4.4 Typicality（典型性）

为什么增大 $N$ 有帮助？我们来考察来自 $X^N$ 的长串。Table 4.10 显示了 $N = 100$、$p_1 = 0.1$ 时来自 $X^N$ 的十五个样本。一个含有 $r$ 个 1 和 $N - r$ 个 0 的串 $x$，其概率为

```math
P(x) = p_1^{r} (1 - p_1)^{N-r}. \qquad (4.22)
```

含有 $r$ 个 1 的串的个数是

```math
n(r) = \binom{N}{r}. \qquad (4.23)
```

于是 1 的个数 $r$ 服从 binomial distribution（二项分布）：

```math
P(r) = \binom{N}{r} p_1^{r} (1 - p_1)^{N-r}. \qquad (4.24)
```

这些函数画在图 4.11 中。$r$ 的均值是 $N p_1$，其标准差是 $\sqrt{N p_1 (1 - p_1)}$（p.1）。如果 $N$ 是 100，那么

```math
r \simeq N p_1 \pm \sqrt{N p_1 (1 - p_1)} \simeq 10 \pm 3. \qquad (4.25)
```

<!-- ===== p091 ===== -->
<span style="color:#7f8c8d">书内 p079 ｜ 4.4: Typicality</span>

[Figure 4.11：typical set $T$ 的解剖。对 $p_1 = 0.1$ 以及 $N = 100$ 与 $N = 1000$，这些图分别显示：$n(r)$，即含 $r$ 个 1 的串的个数；单个含 $r$ 个 1 的串的概率 $P(x)$；同一概率的对数尺度；以及含 $r$ 个 1 的全部串的总概率 $n(r)P(x)$。横轴是 $r$。$\log_2 P(x)$ 那张图还用虚线标出 $\log_2 P(x)$ 的均值 $= -N H_2(p_1)$，当 $N = 100$ 时等于 $-46.9$，当 $N = 1000$ 时等于 $-469$。typical set 只包含 $\log_2 P(x)$ 接近这个值的串。标以 $T$ 的区间显示第 4.4 节定义的集合 $T_N$：左边是 $N = 100$、$\delta = 0.29$，右边是 $N = 1000$、$\delta = 0.09$。]

<!-- ===== p092 ===== -->
<span style="color:#7f8c8d">书内 p080 ｜ 4 -- The Source Coding Theorem</span>

如果 $N = 1000$，那么

```math
r \simeq 100 \pm 10. \qquad (4.26)
```

注意随着 $N$ 变大，$r$ 的 probability distribution 变得更集中，这里的含义是：虽然 $r$ 可能取值的范围以 $N$ 的速度增长，但 $r$ 的标准差只以 $\sqrt{N}$ 的速度增长。$r$ 最可能落在一个小范围的取值里，这又意味着结果 $x$ 也最可能落在一个相应的小结果子集中，我们把这个子集称为 typical set（典型集）。

#### Definition of the typical set（typical set 的定义）

让我们对具有 alphabet $\mathcal{A}_X$ 的任意 ensemble $X$ 定义 typicality（典型性）。我们对典型串的定义会用到串的概率。一个由 $N$ 个符号组成的长串，通常大约含有 $p_1 N$ 个第一个符号、$p_2 N$ 个第二个符号，等等。因此这个串的概率大致是

```math
P(x)_{\text{typ}} = P(x_1)P(x_2)P(x_3)\ldots P(x_N) \simeq p_1^{(p_1 N)} p_2^{(p_2 N)} \ldots p_I^{(p_I N)}, \qquad (4.27)
```

于是典型串的 information content 是

```math
\log_2 \frac{1}{P(x)} \simeq N \sum_i p_i \log_2 \frac{1}{p_i} = N H. \qquad (4.28)
```

所以随机变量 $\log_2 1/P(x)$（也就是 $x$ 的 information content）极可能取值接近 $N H$。我们把 typicality 的定义建立在这一观察之上。

<span style="color:#00838f">我们把 $\mathcal{A}_X^N$ 中的 typical elements 定义为那些概率接近 $2^{-NH}$ 的元素。</span>（注意 typical set 与 smallest sufficient subset 不同，它并不包含 $\mathcal{A}_X^N$ 中概率最大的那些元素；但我们将会证明，这些最可能的元素贡献的概率可以忽略。）

我们引入一个参数 $\delta$，用它来定义「概率必须多接近 $2^{-NH}$ 才算典型」。我们把典型元素构成的集合称为 typical set $T_N$：

<span style="color:#1e8449;">**[译注]**</span> **typical set 的定义故意不用「概率最大的那些串」——因为最大的那几个串合起来概率趋于 0**

定义 (4.29) 是 $\left|\frac1N\log_2\frac{1}{P(x)}-H\right|<\delta$，即**按 information content 的密度**筛选，而不是按 $P(x)$ 排序取前 $2^{NH}$ 个。机制：$P(x)$ 的最大值出现在最"偏"的串（如 $p_1=0.1$ 时的全 0 串，$P=0.9^{1000}\approx 10^{-46}$），但这些串只有极少数个，其总概率 $\to0$；反过来 typical 串每个概率都是 $2^{-NH\pm\delta}$，数量 $2^{NH}$（主导阶），且总概率 $\to1$。两条陈述合起来才是 AEP：**概率 $1$ 集中在体积占比 $\to 0$ 的集合上**。

抽掉这个定义方式（改用"取概率最大的串"）会怎样：压缩定理的证明立刻断——因为你无法保证被编码的集合覆盖几乎全部概率，$P_e\to0$ 的结论没有来源。这也解释了为什么 §4.5 里必须先证 $\Pr(x\in T_N)\to1$ 再证 $|T_N|\le 2^{N(H+\delta)}$（两条夹出压缩率）。

数字：$N=1000$、$p_1=0.1$ 时 $r\simeq 100\pm10$（译文式 (4.26)），典型串概率 $\approx 2^{-469}$，典型集大小 $\approx 2^{469+o(N)}$，而 $|\mathcal{A}^N|=2^{1000}$——占比 $2^{-531}$，却承载几乎全部概率。

挂载：大数定律在这里以 $\sqrt N$ 的形式出现（$r$ 的标准差 $\sqrt{Np(1-p)}$；6.042J 二项分布 + Thomson 的收敛概念）；「按密度筛 vs 按值排序」的区别，与 6.006 里「取 top-$k$ 大元素」和「取覆盖 99% 权重的最小子集」是两种不同问题同构。

坐标：§4.4（原书 p.79–81，PDF p.91–93），定义与式 (4.27)–(4.29)；两条性质的证明在 §4.5（原书 p.81–83，PDF p.93–95）。


```math
T_N \equiv \left\{ x \in \mathcal{A}_X^N : \left| \frac{1}{N} \log_2 \frac{1}{P(x)} - H \right| < \delta \right\}. \qquad (4.29)
```

我们将证明：无论我们选取什么样的 $\delta$ 值，随着 $N$ 增大，typical set 都包含几乎全部概率。

这个重要结果有时被称为「asymptotic equipartition」（渐近均分）原理。

#### <span style="color:#c0392b">`Asymptotic equipartition' principle（渐近均分原理）</span>

对由 $N$ 个 independent identically distributed（i.i.d.）随机变量 $X^N = (X_1, X_2, \ldots, X_N)$ 构成的 ensemble，当 $N$ 足够大时，结果 $x = (x_1, x_2, \ldots, x_N)$ 几乎必然属于 $\mathcal{A}_X^N$ 的一个子集，该子集只有 $2^{N H(X)}$ 个成员，每个成员的概率「接近」$2^{-N H(X)}$。

注意如果 $H(X) < H_0(X)$，那么 $2^{N H(X)}$ 只是可能结果总数 $|\mathcal{A}_X^N| = |\mathcal{A}_X|^N = 2^{N H_0(X)}$ 的一个极小部分。

> <span style="color:#1e8449">[note] 之所以选用 equipartition 一词，是想表达「typical set 的成员概率大致相等」这个意思。[这不应被理解得太字面，所以我在「asymptotic equipartition」上加了引号；见 p.83。]</span>

> <span style="color:#1e8449">[note] equipartition 的第二个含义来自热物理，指经典系统的每个自由度具有相同的平均能量 $\frac{1}{2} k_B T$。这里并不指这第二个含义。</span>

<!-- ===== p093 ===== -->
<span style="color:#7f8c8d">书内 p081 ｜ 4.5: Proofs</span>

[Figure 4.12：示意图，把 ensemble $X^N$ 中所有串按概率排序，并标出 typical set $T_N$。纵轴是 $\log_2 P(x)$，图中标出的串从全 1 串（如 $1111111111110\ldots11111110111$）一路到全 0 串（如 $0000000000000\ldots00000000000$）。]

「asymptotic equipartition」原理等价于下面这句话：

#### <span style="color:#c0392b">Shannon's source coding theorem（Shannon 信源编码定理，文字陈述）</span>

$N$ 个各有 entropy $H(X)$ 的 i.i.d. 随机变量，当 $N \to \infty$ 时，可以压缩到多于 $N H(X)$ 个 bit，而信息损失的风险可以忽略；反过来说，如果把它们压缩到少于 $N H(X)$ 个 bit，那么几乎必然会有信息损失。

这两个定理是等价的，因为我们可以定义一个压缩算法，给 typical set 中的每个 $x$ 指派一个长度为 $N H(X)$ bit 的独特名字。

<span style="color:#1e8449;">**[译注]**</span> **信源编码定理的证明只需一句话式的构造：给 typical set 的每个成员一个 $NH$ bit 的名字——剩下的全是计数**

抽掉这个构造，定理就只剩"AEP"这个定性陈述。合法性的三条算术：① $\Pr(x\in T_N)\to1$（所以漏掉的成员造成的错误概率 $\to0$）；② $|T_N|\le 2^{N(H+\delta)}$（所以 $N(H+\delta)$ bit 的名字足够，编号是 $1..|T_N|$）；③ 反过来若码率 $<H-\delta$，则长度为 $N(H-\delta)$ 的名字最多标出 $2^{N(H-\delta)}$ 个串，而 typical set 更大，必有一半以上的典型串无法区分，错误概率不趋于 0（counting 论证，也就是 converse）。

注意这个定理**不含任何算法**：它只说「存在」这样的映射（给典型集编号，非典型串随意映射），所以它是存在性定理，不是压缩算法——真正的算法要到第 5、6 章（Huffman、arithmetic）才出现，而它们必须付出 $\le 1$ bit/符号或有限精度区间的小损失。这条分工与 §1.3 的噪声信道定理完全同构。

挂载：这就是 6.006 里「判定问题 vs 构造问题」的差别（存在性证明用计数，不给出可执行算法）；计数本身是 6.042J 的 pigeonhole：$2^{N(H-\delta)}$ 个名字无法标出 $2^{NH}$ 个成员。

坐标：§4.4 末（原书 p.81，PDF p.93），信源编码定理的文字陈述；严格证明 §4.5（原书 p.81–85，PDF p.93–97），含 $\Pr(x\in T_N)\to1$ 的两步夹逼。


### 4.5 Proofs（证明）

如果觉得这一节难懂，可以跳过。

#### The law of large numbers（大数定律）

我们对 source coding theorem 的证明要用到大数定律。

一个实随机变量的 mean（均值）与 variance（方差）是

```math
E[u] = \bar{u} = \sum_u P(u)\, u
```

以及

```math
\operatorname{var}(u) = \sigma^2 = E[(u - \bar{u})^2] = \sum_u P(u)\, (u - \bar{u})^2.
```

> <span style="color:#1e8449">[note] 技术说明：严格说，我在这里假设 $u$ 是取自有限离散 ensemble $X$ 的样本 $x$ 的函数 $u(x)$。那么求和 $\sum_u P(u) f(u)$ 应当写成 $\sum_x P(x) f(u(x))$。这意味着 $P(u)$ 是一族有限个 delta 函数之和。这个限制保证了 $u$ 的 mean 与 variance 存在，而对一般的 $P(u)$ 未必如此。</span>

#### <span style="color:#2471a3;">**[theorem]**</span> <span style="color:#c0392b">Chebyshev's inequality 1（Chebyshev 不等式 1）</span>

设 $t$ 是一个非负实随机变量，设 $\alpha$ 是一个正实数。那么

```math
P(t \ge \alpha) \le \frac{\bar{t}}{\alpha}. \qquad (4.30)
```

[proof] *Proof（证明）：* $P(t \ge \alpha) = \sum_{t \ge \alpha} P(t)$。我们把每一项乘以 $t/\alpha \ge 1$，得到 $P(t \ge \alpha) \le \sum_{t \ge \alpha} P(t)\, t/\alpha$。再把（非负的）遗漏项加上去，得到 $P(t \ge \alpha) \le \sum_t P(t)\, t/\alpha = \bar{t}/\alpha$。$\square$

<!-- ===== p094 ===== -->
<span style="color:#7f8c8d">书内 p082 ｜ 4 -- The Source Coding Theorem</span>

#### <span style="color:#2471a3;">**[theorem]**</span> <span style="color:#c0392b">Chebyshev's inequality 2（Chebyshev 不等式 2）</span>

设 $x$ 是一个随机变量，设 $\alpha$ 是一个正实数。那么

```math
P\left( (x - \bar{x})^2 \ge \alpha \right) \le \sigma_x^2 / \alpha. \qquad (4.31)
```

[proof] *Proof（证明）：* 取 $t = (x - \bar{x})^2$，并应用上一个命题。$\square$

#### <span style="color:#2471a3;">**[theorem]**</span> <span style="color:#c0392b">Weak law of large numbers（弱大数定律）</span>

取 $x$ 为 $N$ 个 independent 随机变量 $h_1, \ldots, h_N$ 的平均，它们有共同的均值 $\bar{h}$ 与共同的方差 $\sigma_h^2$：$x \equiv \frac{1}{N} \sum_{n=1}^N h_n$。那么

```math
P\left( (x - \bar{h})^2 \ge \alpha \right) \le \sigma_h^2 / (N \alpha). \qquad (4.32)
```

[proof] *Proof（证明）：* 由证明 $\bar{x} = \bar{h}$ 以及 $\sigma_x^2 = \sigma_h^2/N$ 得到。$\square$

我们关心的是 $x$ 非常接近均值的情形（$\alpha$ 很小）。无论 $\sigma_h^2$ 有多大，无论要求的 $\alpha$ 有多小，也无论我们希望「$(x - \bar{h})^2 \ge \alpha$ 的概率」有多小，我们总可以通过取足够大的 $N$ 来达到它。

#### Proof of theorem 4.1（p.78）（定理 4.1 的证明）

我们把大数定律应用到随机变量 $\frac{1}{N} \log_2 \frac{1}{P(x)}$ 上，其中 $x$ 取自 ensemble $X^N$。这个随机变量可以写成 $N$ 个 information content $h_n = \log_2(1/P(x_n))$ 的平均，其中每一个都是均值为 $H = H(X)$、方差为 $\sigma^2 \equiv \operatorname{var}[\log_2(1/P(x_n))]$ 的随机变量。（每一项 $h_n$ 都是第 $n$ 个结果的 Shannon information content。）

我们再次用参数 $N$ 与 $\delta$ 定义 typical set：

```math
T_N = \left\{ x \in \mathcal{A}_X^N : \left| \frac{1}{N} \log_2 \frac{1}{P(x)} - H \right| < \delta \right\}. \qquad (4.33)
```

对所有 $x \in T_N$，$x$ 的概率满足

```math
2^{-N(H+\delta)} < P(x) < 2^{-N(H-\delta)}. \qquad (4.34)
```

而由大数定律，

```math
P(x \in T_N) \ge 1 - \frac{\sigma^2}{N \delta^2}. \qquad (4.35)
```

我们由此证明了「asymptotic equipartition」原理。随着 $N$ 增大，对任何 $\delta$，$x$ 落入 $T_N$ 的概率都趋近 1。这个结果与 source coding 有什么关系？

我们必须把 $T_N$ 与 $H_\delta(X^N)$ 联系起来。我们要证明：对任意给定的 $\epsilon$，存在足够大的 $N$，使得 $H_\delta(X^N) \simeq N H$。

**Part 1（第一部分）：** $\frac{1}{N} H_\delta(X^N) < H + \epsilon$。

集合 $T_N$ 并不是压缩的最佳子集。所以 $T_N$ 的大小给出 $H_\delta$ 的一个上界。我们通过计算 $T_N$ 最大可能有多大，来说明 $H_\delta(X^N)$ 必须多小。我们可以自由地把 $\delta$ 设成任何方便的值。$T_N$ 的成员所能具有的最小概率是 $2^{-N(H+\delta)}$，而 $T_N$ 包含的总概率不可能大于 1。所以

```math
|T_N|\, 2^{-N(H+\delta)} < 1, \qquad (4.36)
```

也就是说，typical set 的大小被界住：

```math
|T_N| < 2^{N(H+\delta)}. \qquad (4.37)
```

[Figure 4.13：定理两部分的示意图。给定任意 $\epsilon$ 与 $\delta$，我们证明：当 $N$ 足够大时，$\frac{1}{N} H_\delta(X^N)$ 落在 (1) 直线 $H + \epsilon$ 之下，(2) 直线 $H - \epsilon$ 之上。纵轴标出 $H+\epsilon$、$H$、$H-\epsilon$，横轴标 $\delta$ 从 0 到 1。]

如果我们取 $\delta = \epsilon$，并取 $N_0$ 使 $\frac{\sigma^2}{N_0 \delta^2} \le \delta$，那么 $P(T_N) \ge 1 - \delta$，于是集合 $T_N$ 就成了「$H_\delta(X^N) \le \log_2 |T_N| < N(H + \epsilon)$」这一事实的见证。

<!-- ===== p095 ===== -->
<span style="color:#7f8c8d">书内 p083 ｜ 4.6: Comments</span>

**Part 2（第二部分）：** $\frac{1}{N} H_\delta(X^N) > H - \epsilon$。

设想有人声称第二部分不成立——说对任意 $N$，最小的 $\delta$-sufficient subset $S_\delta$ 都比上述不等式所允许的更小。我们可以利用自己的 typical set 来表明他一定错了。记住我们可以自由地把 $\delta$ 设成自己选定的任何值。我们取 $\delta = \epsilon/2$，于是我们的任务是证明：一个满足 $|S_\delta| \le 2^{N(H-\epsilon/2)}$ 且达到 $P(x \in S_\delta) \ge 1 - \delta$ 的子集 $S_\delta$ 不可能存在（对大于某个待定的 $N_0$ 的 $N$ 而言）。

那么，让我们考虑落入这个更小的竞争子集 $S_\delta$ 的概率。该子集的概率是

```math
P(x \in S_\delta) = P(x \in S_\delta \cap T_N) + P(x \in S_\delta \cap \bar{T}_N), \qquad (4.38)
```

其中 $\bar{T}_N$ 表示补集 $\{x \notin T_N\}$。第一项的最大值出现在「$S_\delta \cap T_N$ 含有 $2^{N(H-\epsilon/2)}$ 个全取最大概率 $2^{-N(H-\delta)}$ 的结果」之时。第二项所能取的最大值是 $P(x \notin T_N)$。于是：

```math
P(x \in S_\delta) \le 2^{N(H-\epsilon/2)}\, 2^{-N(H-\delta)} + \frac{\sigma^2}{N\delta^2} = 2^{-N(\epsilon/2 - \delta)} + \frac{\sigma^2}{N\delta^2}. \qquad (4.39)
```

现在我们可以取 $\delta = \epsilon/2$，并取 $N_0$ 使 $P(x \in S_\delta) < 1 - \delta$，这就表明 $S_\delta$ 不可能满足 sufficient subset 的定义。因此任何大小为 $|S_\delta| \le 2^{N(H-\epsilon)}$ 的子集概率都小于 $1 - \delta$，于是按 $H_\delta$ 的定义，$H_\delta(X^N) > N(H - \epsilon)$。

因此对足够大的 $N$，函数 $\frac{1}{N} H_\delta(X^N)$ 在 $0 < \delta < 1$ 上基本上是 $\delta$ 的常函数，正如 图 4.9 与 图 4.13 所示。$\square$

### 4.6 Comments（评论）

source coding theorem（p.78）有两部分：$\frac{1}{N} H_\delta(X^N) < H + \epsilon$ 与 $\frac{1}{N} H_\delta(X^N) > H - \epsilon$。两个结果都很有意思。

第一部分告诉我们：即使 error probability $\delta$ 极小，为了以可忽略的错误概率指定一个长为 $N$ 个符号的串 $x$，每符号所需的 bit 数 $\frac{1}{N} H_\delta(X^N)$ 也不必超过 $H + \epsilon$ bit。我们只需对错误有极小的容忍度，所需 bit 数就从 $H_0(X)$ 显著降到 $(H + \epsilon)$。

如果我们对压缩错误更加宽容，会发生什么？第二部分告诉我们：即使 $\delta$ 非常接近 1，以至于大多数时候都会出错，指定 $x$ 所需的每符号平均 bit 数仍然必须至少是 $H - \epsilon$ bit。这两个极端告诉我们：无论我们对错误的具体容忍度是多少，指定 $x$ 所需的每符号 bit 数都是 $H$ bit；不多也不少。

#### Caveat regarding `asymptotic equipartition'（关于「asymptotic equipartition」的告诫）

我把「asymptotic equipartition」几个字加了引号，是因为重要的一点：不要以为 typical set $T_N$ 的元素真的彼此概率大致相同。它们的概率只在「$\log_2 \frac{1}{P(x)}$ 的值互相在 $2\delta N$ 之内」这个意义上相近。那么，随着 $\delta$ 减小，如果要保持对 typical set 质量的上界 $P(x \in T_N) \ge 1 - \frac{\sigma^2}{N\delta^2}$ 不变，$N$ 必须怎么增大？$N$ 必须按 $1/\delta^2$ 增长；所以，如果我们把 $\delta$ 写成 $c/\sqrt{N}$（$c$ 为某常数），那么

<!-- ===== p096 ===== -->
<span style="color:#7f8c8d">书内 p084 ｜ 4 -- The Source Coding Theorem</span>

typical set 中最可能的串，将比 typical set 中最不可能的串大约 $2^{c\sqrt{N}}$ 倍。随着 $\delta$ 减小，$N$ 增大，这个比值 $2^{c\sqrt{N}}$ 指数增长。所以我们只在弱意义上拥有「equipartition」！

#### Why did we introduce the typical set?（我们为什么要引入 typical set？）

块压缩的最佳子集（按定义）是 $S_\delta$，而不是某个 typical set。那么我们何苦引入 typical set？答案是：我们可以数 typical set。我们知道它的所有元素概率「几乎相同」（$2^{-NH}$），并且知道整个集合的概率几乎为 1，所以 typical set 必定大约有 $2^{NH}$ 个元素。没有 typical set 的帮助（它与 $S_\delta$ 非常相似），要数清 $S_\delta$ 里有多少元素是很困难的。

### 4.7 Exercises（习题）

#### Weighing problems（称重问题）

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 4.9 [1]</span>

While some people, when they first encounter the weighing problem with 12 balls and the three-outcome balance (exercise 4.1 (p.66)), think that weighing six balls against six balls is a good first weighing, others say `no, weighing six against six conveys no information at all'. Explain to the second group why they are both right and wrong. Compute the information gained about which is the odd ball, and the information gained about which is the odd ball and whether it is heavy or light.

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 4.10 [2]</span>

Solve the weighing problem for the case where there are 39 balls of which one is known to be odd.

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 4.11 [2]</span>

You are given 16 balls, all of which are equal in weight except for one that is either heavier or lighter. You are also given a bizarre two-pan balance that can report only two outcomes: `the two sides balance' or `the two sides do not balance'. Design a strategy to determine which is the odd ball in as few uses of the balance as possible.

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 4.12 [2]</span>

You have a two-pan balance; your job is to weigh out bags of flour with integer weights 1 to 40 pounds inclusive. How many weights do you need? [You are allowed to put weights on either pan. You're only allowed to put one flour bag on the balance at a time.]

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 4.13 [4, p.86]</span>

(a) Is it possible to solve exercise 4.1 (p.66) (the weighing problem with 12 balls and the three-outcome balance) using a sequence of three fixed weighings, such that the balls chosen for the second weighing do not depend on the outcome of the first, and the third weighing does not depend on the first or second?

(b) Find a solution to the general N-ball weighing problem in which exactly one of N balls is odd. Show that in W weighings, an odd ball can be identified from among N = (3^W - 3)/2 balls.

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 4.14 [3]</span>

You are given 12 balls and the three-outcome balance of exercise 4.1; this time, two of the balls are odd; each odd ball may be heavy or light, and we don't know which. We want to identify the odd balls and in which direction they are odd.

(a) Estimate how many weighings are required by the optimal strategy. And what if there are three odd balls?

(b) How do your answers change if it is known that all the regular balls weigh 100 g, that light balls weigh 99 g, and heavy ones weigh 110 g?

<!-- ===== p097 ===== -->
<span style="color:#7f8c8d">书内 p085 ｜ 4.7: Exercises</span>

#### Source coding with a lossy compressor, with loss $\delta$（带损失 $\delta$ 的 lossy compressor 下的 source coding）

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 4.15 [2, p.87]</span>

Let P_X = {0.2, 0.8}. Sketch (1/N)H_delta(X^N) as a function of delta for N = 1, 2 and 1000.

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 4.16 [2]</span>

Let P_Y = {0.5, 0.5}. Sketch (1/N)H_delta(Y^N) as a function of delta for N = 1, 2, 3 and 100.

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 4.17 [2, p.87]</span>

(For physics students.) Discuss the relationship between the proof of the `asymptotic equipartition' principle and the equivalence (for large systems) of the Boltzmann entropy and the Gibbs entropy.

#### Distributions that don't obey the law of large numbers（不服从大数定律的分布）

我们在本章用到的 law of large numbers 表明：$N$ 个 i.i.d. 随机变量的均值，其 probability distribution 会随着 $N$ 增大而变窄，宽度按 $1/\sqrt{N}$ 缩小。然而我们只对离散随机变量证明了这个性质，也就是只对取有限个可能值的实数值证明了它。许多具有连续概率分布的随机变量也满足大数定律，但有一些重要的分布不满足。某些连续分布既没有 mean 也没有 variance。

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 4.18 [3, p.88]</span>

Sketch the Cauchy distribution

```math
P(x) = \frac{1}{Z}\, \frac{1}{x^2 + 1}, \qquad x \in (-\infty, \infty). \qquad (4.40)
```

What is its normalizing constant Z? Can you evaluate its mean or variance?

Consider the sum z = x_1 + x_2, where x_1 and x_2 are independent random variables from a Cauchy distribution. What is P(z)? What is the probability distribution of the mean of x_1 and x_2, x_bar = (x_1 + x_2)/2? What is the probability distribution of the mean of N samples from this Cauchy distribution?

#### Other asymptotic properties（其他渐近性质）

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 4.19 [3]</span>

Chernoff bound. We derived the weak law of large numbers from Chebyshev's inequality (4.30) by letting the random variable t in the inequality P(t >= alpha) <= t_bar/alpha be a function, t = (x - x_bar)^2, of the random variable x we were interested in.

Other useful inequalities can be obtained by using other functions. The Chernoff bound, which is useful for bounding the tails of a distribution, is obtained by letting t = exp(s x).

Show that

```math
P(x \ge a) \le e^{-s a} g(s), \quad \text{for any } s > 0 \qquad (4.41)
```

and

```math
P(x \le a) \le e^{-s a} g(s), \quad \text{for any } s < 0 \qquad (4.42)
```

<!-- ===== p098 ===== -->
<span style="color:#7f8c8d">书内 p086 ｜ 4 -- The Source Coding Theorem</span>

where g(s) is the moment-generating function of x,

```math
g(s) = \sum_x P(x)\, e^{s x}. \qquad (4.43)
```

#### Curious functions related to $p \log 1/p$（与 $p \log 1/p$ 有关的有趣函数）

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 4.20 [4, p.89]</span>

This exercise has no purpose at all; it's included for the enjoyment of those who like mathematical curiosities.

Sketch the function

```math
f(x) = x^{x^{x^{\cdots}}} \qquad (4.44)
```

for x >= 0. Hint: Work out the inverse function to f - that is, the function g(y) such that if x = g(y) then y = f(x) - it's closely related to p log 1/p.

### 4.8 Solutions（解答）

#### Solution to exercise 4.2（p.68）（exercise 4.2 的解答）

设 $P(x, y) = P(x)P(y)$。那么

```math
\begin{aligned}
H(X, Y) &= \sum_{xy} P(x)P(y) \log \frac{1}{P(x)P(y)} \qquad (4.45)\
&= \sum_{xy} P(x)P(y) \log \frac{1}{P(x)} + \sum_{xy} P(x)P(y) \log \frac{1}{P(y)} \qquad (4.46)\
&= \sum_x P(x) \log \frac{1}{P(x)} + \sum_y P(y) \log \frac{1}{P(y)} \qquad (4.47)\
&= H(X) + H(Y). \qquad (4.48)
\end{aligned}
```

#### Solution to exercise 4.4（p.73）

ASCII 文件的大小可以缩减为原来的 $7/8$。这个缩减可以通过块码实现：把 8 byte 的块映射成 7 byte 的块，做法是把 56 个携带信息的 bit 复制进 7 个 byte，并丢掉每个字符的最后一位。

#### Solution to exercise 4.5（p.74）

pigeon-hole principle（鸽笼原理）说的是：你不能把 16 只鸽子放进 15 个洞而不把某个洞用两次。

同理，你不能给 $\mathcal{A}_X$ 个结果指派长度 $l$ 短于 $\log_2 |\mathcal{A}_X|$ bit 的独特二进制名字，因为这样的二进制名字只有 $2^l$ 个，而 $l < \log_2 |\mathcal{A}_X|$ 蕴含 $2^l < |\mathcal{A}_X|$，所以压缩器至少有两个不同的输入会被压缩到同一个输出文件。

#### Solution to exercise 4.8（p.76）

在尖点之间，所有概率变化量都相等，而 $T_\delta$ 中元素个数在每一步改变 1。所以 $H_\delta$ 随 $(\delta - \delta_{\text{step}})$ 对数式变化。

#### Solution to exercise 4.13（p.84）

这个解由 Dyson 与 Lyness 在 1946 年找到，并由 John Conway 在 1999 年以下面这种优雅形式给出。请注意：符号 A、B、C 既用来给球命名，又用来给天平的盘命名，又用来给结果命名，还用来给 odd ball 的可能状态命名！

(a) 用下列序列给 12 个球编号：

```math
\text{AAB \quad ABA \quad ABB \quad ABC \quad BBC \quad BCA \quad BCB \quad BCC \quad CAA \quad CAB \quad CAC \quad CCA}
```

而在

<!-- ===== p099 ===== -->
<span style="color:#7f8c8d">书内 p087 ｜ 4.8: Solutions</span>

```math
\begin{aligned}
&\text{1st}\quad \text{AAB ABA ABB ABC} \;\big|\; \text{BBC BCA BCB BCC}\
&\text{2nd weighings put AAB CAA CAB CAC in pan A, ABA ABB ABC BBC in pan B.}\
&\text{3rd}\quad \text{ABA BCA CAA CCA} \;\big|\; \text{AAB ABB BCB CAB}
\end{aligned}
```

现在，在给定的一次称重中，一个盘最终会处于

- canonical position（C），即两边平衡时它所在的位置，或者

- 高于该位置（A），或者

- 低于该位置（B），

所以三次称重为每个盘确定了一个由这三个字母组成的三字母序列。

如果两个序列都是 CCC，那么就没有 odd ball。否则，恰好对一个盘而言，其序列在上述 12 个序列之中，这个序列就命名了 odd ball；而该球的重量是 Above 还是 Below 正常值，取决于该盘是 A 还是 B。

(b) 在 $W$ 次称重中，同样可以从

```math
N = (3^W - 3)/2 \qquad (4.49)
```

个球中找出 odd ball：用由 A、B、C 组成、第一个变化是 A 到 B、或 B 到 C、或 C 到 A 的全部非常量 $W$ 字母序列给球编号，并在第 $w$ 次称重时把那些第 $w$ 个字母为 A 的球放在盘 A，把那些第 $w$ 个字母为 B 的球放在盘 B。

#### Solution to exercise 4.15（p.85）

当 $N = 1, 2, 1000$ 时，$\frac{1}{N} H_\delta(X^N)$ 作为 $\delta$ 的函数的曲线画在图 4.14 中。注意 $H_2(0.2) = 0.72$ bit。

[Figure 4.14：纵轴为 $\frac{1}{N} H_\delta(X)$，横轴为 $\delta$，对象是 $N = 1, 2, 100$ 个概率 $p_1 = 0.4$ 的二值变量。图中标注的分段值：$N = 1$ 时 $\delta \in (0, 0.2]$ 给出 1，$\delta \in (0.2, 1]$ 给出 0；$N = 2$ 时 $\delta \in (0, 0.04]$ 给出 2，$\delta \in (0.04, 0.2]$ 给出 0.79，$\delta \in (0.2, 0.36]$ 给出 0.5，$\delta \in (0.36, 1]$ 给出 0。]

#### Solution to exercise 4.17（p.85）

Gibbs entropy 是 $k_B \sum_i p_i \ln \frac{1}{p_i}$，其中 $i$ 取遍系统的所有状态。这个 entropy 与 ensemble 的 Shannon entropy 等价（相差因子 $k_B$）。

Gibbs entropy 可以对任意 ensemble 定义，而 Boltzmann entropy 只对 microcanonical ensemble（微正则系综）定义，后者具有在一组可达状态上均匀的概率分布。Boltzmann entropy 定义为 $S_B = k_B \ln \Omega$，其中 $\Omega$ 是 microcanonical ensemble 的可达状态数。这与该受约束 ensemble 的 perfect information content $H_0$ 等价（相差因子 $k_B$）。microcanonical ensemble 的 Gibbs entropy 平凡地等于 Boltzmann entropy。

<!-- ===== p100 ===== -->
<span style="color:#7f8c8d">书内 p088 ｜ 4 -- The Source Coding Theorem</span>

现在考虑一个 thermal distribution（热分布，即 canonical ensemble，正则系综），其中状态 $x$ 的概率是

```math
P(x) = \frac{1}{Z} \exp\left( -\frac{E(x)}{k_B T} \right). \qquad (4.50)
```

借助这个 canonical ensemble，我们可以联系上一个相应的 microcanonical ensemble，即总能量被固定为该 canonical ensemble 平均能量（固定到某个精度 $\Delta$ 之内）的 ensemble。现在，把总能量固定到精度 $\Delta$，等价于把 $\ln 1/P(x)$ 的值固定到 $k_B T \Delta$ 之内。我们对 typical set $T_N$ 的定义恰恰是：它由所有那些 $\log P(x)$ 值非常接近 $\log P(x)$ 在 canonical ensemble 下均值 $-N H(X)$ 的元素构成。因此，microcanonical ensemble 等价于 canonical ensemble 的 typical set 上的均匀分布。

于是，我们对「asymptotic equipartition」原理的证明就（在系统能量可分离为若干 independent 项之和的情形下）证明了：如果把 microcanonical ensemble 的能量约束为等于 canonical ensemble 的平均能量，那么 microcanonical ensemble 的 Boltzmann entropy 非常接近（对大的 $N$ 而言）canonical ensemble 的 Gibbs entropy。

#### Solution to exercise 4.18（p.85）

Cauchy distribution 的归一化常数是

```math
Z = \int_{-\infty}^{\infty} \frac{dx}{x^2 + 1} = \Big[ \arctan x \Big]_{-\infty}^{\infty} = \frac{\pi}{2} + \frac{\pi}{2} = \pi, \qquad (4.51)
```

即 $P(x) = \frac{1}{\pi (x^2+1)}$。这个分布的 mean 与 variance 都是未定义的。（该分布关于零对称，但这并不意味着它的均值为零。均值是一个发散积分的值。）和 $z = x_1 + x_2$（其中 $x_1$ 与 $x_2$ 都服从 Cauchy distribution）的概率密度由 convolution（卷积）给出：

```math
P(z) = \frac{1}{\pi^2} \int_{-\infty}^{\infty} dx_1 \frac{1}{x_1^2 + 1} \cdot \frac{1}{(z - x_1)^2 + 1}, \qquad (4.52)
```

用标准方法经过一番不小的劳动后可得

```math
P(z) = \frac{1}{2\pi} \cdot \frac{4}{z^2 + 4} = \frac{2}{\pi (z^2 + 4)}, \qquad (4.53)
```

我们认出这是宽度参数为 2 的 Cauchy distribution（原分布的宽度参数为 1）。这意味着两点的均值 $\bar{x} = (x_1 + x_2)/2 = z/2$ 服从宽度参数为 1 的 Cauchy distribution。推广开来，从 Cauchy distribution 取 $N$ 个样本，其均值服从 Cauchy distribution，参数与单个样本相同。均值的 probability distribution 不会按 $1/\sqrt{N}$ 变窄。

central-limit theorem（中心极限定理）不适用于 Cauchy distribution，因为它没有有限的 variance。

另一种通往 (4.53) 式的巧妙方法，是利用 Cauchy distribution 的 Fourier transform，它是一个双指数 $e^{-|s|}$。实空间中的卷积对应 Fourier 空间中的乘法，所以 $z$ 的 Fourier transform 就是 $e^{-|2s|}$。做逆变换，我们得到 (4.53) 式。
