# 第 6 章末 Solutions · 第 7 章 Codes for Integers · 第 8 章 Dependent Random Variables · 第 9 章开篇 · 双语精译

> 源书：David J.C. MacKay, *Information Theory, Inference, and Learning Algorithms*（Cambridge University Press 2003, Version 7.2）
>
> **本块对应原书 p129–p148**（PDF 页码 = 书内页码 + 12，即本文件 p141–p160 逐页映射书内 p129–p148）。
> 覆盖范围：6.9 Solutions 续（Figure 6.11–6.14 的反例分析、exercise 6.14 解答）／ Part II 扉页 ／ **第 7 章 Codes for Integers**（整数自定界码 C、C̄、C̃，EOF-byte 码，Elias universal code）／ **第 8 章 Dependent Random Variables**（8.1 entropy 补充、8.2–8.3 习题、8.4 解答）／ **第 9 章 Communication over a Noisy Channel 开头**（9.1 big picture、9.2 review、9.3 noisy channels、9.4 Bayes 反演）。
>
> <span style="color:#7f8c8d">术语约定：核心信息论术语首现给 `English（中文）`，之后一律使用 English 原词（entropy / joint entropy / conditional entropy / mutual information / relative entropy / evidence / posterior / likelihood 按 MacKay 体系，不用 Cover & Thomas 的 typical set / AEP / entropy rate）。公式行内 `$...$`，块级用三反引号 math 围栏；图、表、算法一律以 `[Figure N：…]` / `[Table N：…]` / `[Algorithm N：…]` 保留。边注（marginal）用灰字。</span>

<!-- ===== p141 ===== -->
<span style="color:#7f8c8d">书内 p129 ｜ 6.9 Solutions ／ Solution to exercise 6.13（a）（b）</span>

（Solution to exercise 6.13 续）

**(a) 带有长程相关、且中间夹着随机垃圾的 symbol 的 source。** 理想的模型应当捕捉到相关的部分并压缩它；Lempel-Ziv 只能靠记住「夹在中间的那些垃圾」的所有情形来压缩相关特征。举个简单例子，考虑一本电话簿，每一行含一个（旧号码，新号码）对：

```text
285-3820:572-58922
258-8302:593-20102
```

每行 18 个字符，取自 13 个字符的 alphabet $\{0, 1, \ldots, 9, -, :, \epsilon\}$。字符 `-`、`:` 与 `\epsilon` 以可预测的顺序出现，因此，假定所有电话号码都是七位数、并且是随机序列，每行的真实 information content 约为 14 bans（一个 ban 是一个 0 到 9 之间随机整数的 information content）。一个 finite state language model（有限状态语言模型）能轻松捕捉这些数据中的规律性。然而，Lempel-Ziv 算法要花很长时间才能把这样的文件压到每行 14 bans，因为要让它「学会」串 `:ddd` 总是跟着 `-`（对任意三个数字 ddd 都成立），它必须见过所有这些串。所以，只有读过文件数千行之后才能达到近乎最优的压缩。

[Figure 6.11：一个 entropy 低、却不能被 Lempel-Ziv 很好压缩的 source。位序列从左往右读，每一行与上一行在 $f = 5\%$ 的 bit 上不同。图像宽度为 400 像素。]

**(b) 具有长程相关的 source。** 例如以逐行像素序列表示的二维图像：这样一来，垂直相邻的像素在 source 流中相距 $w$ 个位置，$w$ 是图像宽度。再如传真传输：每一行都与上一行非常相似（图 6.11）。真实 entropy 只有每像素 $H_2(f)$，其中 $f$ 是某个像素与其父像素不同的概率。Lempel-Ziv 算法只有在所有长度 $2w = 2400$ 的串都出现过、并且其后继都被记住之后，才能压到 entropy。宇宙中大约只有 $2^{300}$ 个粒子，所以我们可以有把握地说：Lempel-Ziv 码永远捕捉不到这类图像的冗余。

另一种高度冗余的纹理见图 6.12。该图像由在平面上随机撒下水平与竖直的「针」构成。它同时含有长程的垂直相关与水平相关。若把这张图逐像素扫描后喂给 Lempel-Ziv，没有任何实际可行的办法能同时捕捉到这两种相关。

生物计算系统能轻松识别这些图像、以及复杂得多的图像中的冗余；因此我们可以预期，最好的数据压缩算法将来自人工智能方法的发展。

<!-- ===== p142 ===== -->
<span style="color:#7f8c8d">书内 p130 ｜ 6.9 Solutions ／ Solution to exercise 6.13（c）–（f）／ Solution to exercise 6.14</span>

[Figure 6.12：由随机撒在平面上的水平与竖直「针」构成的纹理。图中可见长短不一的横线与竖线交错分布，形成同时具有横向与纵向长程相关的图案。]

**(c) 具有精巧冗余的 source**，例如由计算机生成的文件。比如一个 LaTeX 文件，随后是它被编码成的 PostScript 文件。这一对文件合起来的 information content，大致等于那个 LaTeX 文件单独的 information content。

**(d) Mandelbrot 集的图像。** 这张图的 information content 等于「指定所研究的复平面范围、像素大小以及着色规则」所需的 bit 数。

**(e) 一个受挫反铁磁 Ising model（frustrated antiferromagnetic Ising model）基态的图**（图 6.13），我们将在第 31 章讨论它。与图 6.12 一样，这张二值图像在两个方向上都有有趣的相关。

[Figure 6.13：受挫三角 Ising model 的某个基态。三角形晶格上每个格点取两种状态之一，图上用两种灰度表示；由于三角格子的拓扑，无法让每条边两端的格点都取相反状态，于是出现受挫结构，图案在横向与纵向同时呈现相关。]

**(f) 元胞自动机（cellular automata）** —— 图 6.14 展示了一个 400 个格子的元胞自动机 100 步的状态历史。更新规则是随机选定的：每个格子的新状态取决于它前面五个格子的状态。它的 information content 等于边界上的信息（400 bit）加上传播规则的信息（这里可用 32 bit 描述）。因此，一个 optimal compressor 给出的压缩文件长度将基本是常数，与图像的竖直高度无关。Lempel-Ziv 只有在元胞自动机进入周期极限环之后才能给出这种零代价压缩，而进入极限环很容易需要约 $2^{100}$ 次迭代。

相反，JBIG 压缩方法 —— 它建模「给定局部上下文时某像素的概率」并使用 arithmetic coding —— 会在这些图像上表现良好。

#### Solution to exercise 6.14（p.124）（exercise 6.14 的解答）

对一维 Gauss 分布，$x$ 的 variance $\mathrm{E}[x^2]$ 是 $\sigma^2$。所以，由于 $x$ 的各分量是相互独立的随机变量，$r^2$ 在 $N$ 维下的均值为

```math
\mathrm{E}[r^2] = N\sigma^2. \qquad (6.25)
```

<!-- ===== p143 ===== -->
<span style="color:#7f8c8d">书内 p131 ｜ Solution to exercise 6.14 续 ／ Figure 6.14</span>

[Figure 6.14：一个 400 个格子的元胞自动机 100 步的时间历史。横轴是格子序号（0 到 400），纵轴是时间步（自上而下 100 步），黑白两色表示每个格子在每一步的状态；图案显示由随机更新规则产生的斜向传播结构。]

同理，$r^2$ 的 variance 是 $x^2$ 的 variance 的 $N$ 倍，其中 $x$ 是一维 Gauss 变量。

```math
\mathrm{var}(x^2) = \int dx\, \frac{1}{(2\pi\sigma^2)^{1/2}}\, x^4 \exp\left(-\frac{x^2}{2\sigma^2}\right) - \sigma^4. \qquad (6.26)
```

该积分由 (6.14) 给出为 $3\sigma^4$，所以 $\mathrm{var}(x^2) = 2\sigma^4$。于是 $r^2$ 的 variance 是 $2N\sigma^4$。

对大的 $N$，central-limit theorem（中心极限定理）表明 $r^2$ 服从均值为 $N\sigma^2$、标准差为 $\sqrt{2N}\sigma^2$ 的 Gauss 分布，因此 $r$ 的概率密度同样集中在 $r \simeq \sqrt{N}\sigma$ 附近。

这个壳层的厚度由「把 $r^2$ 的标准差转换成 $r$ 的标准差」给出：对小的 $\Delta r / r$，有 $\Delta \log r = \Delta r / r = (1/2)\Delta \log r^2 = (1/2)(\Delta r^2)/r^2$；于是取 $\Delta(r^2) = \sqrt{2N}\sigma^2$，得 $r$ 的标准差为 $\Delta r = (1/2) r (\Delta r^2)/r^2 = \sigma/\sqrt{2}$。

Gauss 分布在壳层上一点 $x_{\text{shell}}$（此处 $r = \sqrt{N}\sigma$）的概率密度为

```math
\begin{aligned}
P(x_{\text{shell}}) &= \frac{1}{(2\pi\sigma^2)^{N/2}} \exp\left(-\frac{N\sigma^2}{2\sigma^2}\right) \\
&= \frac{1}{(2\pi\sigma^2)^{N/2}} \exp\left(-\frac{N}{2}\right).
\end{aligned} \qquad (6.27)
```

而在原点的概率密度是

```math
P(x = 0) = \frac{1}{(2\pi\sigma^2)^{N/2}}. \qquad (6.28)
```

于是 $P(x_{\text{shell}})/P(x = 0) = \exp(-N/2)$。在 typical radius 处的概率密度比原点处的密度小 $e^{-N/2}$ 倍。若 $N = 1000$，则原点的概率密度比它大 $e^{500}$ 倍。

<!-- ===== p144 ===== -->
<span style="color:#7f8c8d">书内 p132 ｜ 第 7 章 Codes for Integers 开篇</span>

## 7 Codes for Integers（第 7 章 整数的编码）

> <span style="color:#7f8c8d">边注：这一章是一段旁白（aside），可以安全跳过。</span>

**Solution to exercise 6.22（p.127）**

要讨论整数的编码，我们需要一些定义。

**正整数 $n$ 的 standard binary representation（标准二进制表示）** 记作 $c_b(n)$，例如 $c_b(5) = 101$，$c_b(45) = 101101$。

**正整数 $n$ 的 standard binary length（标准二进制长度）** $l_b(n)$ 是串 $c_b(n)$ 的长度。例如 $l_b(5) = 3$，$l_b(45) = 6$。

标准二进制表示 $c_b(n)$ 对整数而言不是 uniquely decodeable（唯一可译）的码，因为我们无法知道一个整数在哪里结束。例如 $c_b(5) c_b(5)$ 与 $c_b(45)$ 完全相同。如果在收到每个整数之前我们就知道它的 standard binary length，那它就会是唯一可译的。

注意到所有正整数的标准二进制表示都以 1 开头，我们就可以定义另一种表示：

**正整数 $n$ 的 headless binary representation（无头二进制表示）** 记作 $c_B(n)$，例如 $c_B(5) = 01$，$c_B(45) = 01101$，$c_B(1) = \epsilon$（其中 $\epsilon$ 表示空串）。

如果我们知道整数的长度 $l_b(n)$，这种表示就是唯一可译的。

那么，怎样才能为整数造出一个唯一可译的码？可以区分出两种策略。

1. **Self-delimiting codes（自定界码）。** 我们先用某种方式传达整数的长度 $l_b(n)$，而它本身也是一个正整数；然后传达整数 $n$ 本身，用 $c_B(n)$。
2. **Codes with `end of file' characters（带「文件结束」字符的码）。** 我们把整数编码成长度为 $b$ 个 bit 的块，并保留 $2^b$ 个 symbol 中的一个，赋予它「end of file」的特殊含义。把整数编码成块的方案要安排得使这个保留 symbol 不会因其他目的而被用到。

最简单的、唯一可译的整数码是 unary code（一元码），它可以被看成带 end of file 字符的码。

<!-- ===== p145 ===== -->
<span style="color:#7f8c8d">书内 p133 ｜ 第 7 章 ／ unary code ／ Code C 与 Code C̄</span>

**Unary code（一元码）。** 整数 $n$ 的编码是：发送 $n - 1$ 个 0，随后跟着一个 1。

| $n$ | $c_U(n)$ |
|---|---|
| 1 | `1` |
| 2 | `01` |
| 3 | `001` |
| 4 | `0001` |
| 5 | `00001` |
| $\vdots$ | $\vdots$ |
| 45 | `000000000000000000000000000000000000000000001` |

unary code 的长度是 $l_U(n) = n$。

如果 $n$ 上的概率分布是 $p_U(n) = 2^{-n}$，那么 unary code 就是整数的 optimal code。

**Self-delimiting codes（自定界码）**

我们可以用 unary code 来编码 $n$ 的二进制编码的长度，从而做出一个自定界码：

**Code $\bar{C}$。** 我们先发送 $l_b(n)$ 的 unary code，随后发送 $n$ 的 headless binary representation。

```math
\bar{c}(n) = c_U[l_b(n)]\, c_B(n). \qquad (7.1)
```

Table 7.1 给出若干整数的码。上划线表示把每个串划分成 $c_U[l_b(n)]$ 与 $c_B(n)$ 两部分。我们也可以等价地把 $\bar{c}(n)$ 看成「$l_b(n) - 1$ 个 0」后面接 $n$ 的标准二进制表示 $c_b(n)$。

codeword $\bar{c}(n)$ 的长度为 $\bar{l}(n) = 2 l_b(n) - 1$。

码 $\bar{C}$ 隐含的 $n$ 上概率分布可以分解成 $l$ 上的分布与「给定长度时整数上的均匀分布」两部分之积：

```math
P(l) = 2^{-l}, \qquad (7.2)
```

```math
P(n \mid l) = \begin{cases} 2^{-l+1} & l_b(n) = l \\ 0 & \text{otherwise}. \end{cases} \qquad (7.3)
```

| $n$ | $c_b(n)$ | $l_b(n)$ | $\bar{c}(n)$ |
|---|---|---|---|
| 1 | `1` | 1 | `1` |
| 2 | `10` | 2 | `010` |
| 3 | `11` | 2 | `011` |
| 4 | `100` | 3 | `00100` |
| 5 | `101` | 3 | `00101` |
| 6 | `110` | 3 | `00110` |
| $\vdots$ | | | |
| 45 | `101101` | 6 | `00000101101` |

（上表为 Table 7.1：Code $\bar{C}$。上划线在原文中用来标出 $c_U[l_b(n)]$ 与 $c_B(n)$ 的分界，本表用独立列替代。）

现在，对上面这个码 $\bar{C}$ 而言，传达长度的 header 占用的 bit 数总是与整数的标准二进制表示一样多（上下差一个）。如果我们预期会遇到大整数（大文件），这种表示就显得次优，因为它导致所有文件都占据其未编码大小的两倍。我们可以不用 unary code 来编码长度 $l_b(n)$，而用 $C$ 本身。

**Code $\bar{\bar{C}}$。** 我们用 $\bar{C}$ 发送长度 $l_b(n)$，随后发送 $n$ 的 headless binary representation。

```math
\bar{\bar{c}}(n) = \bar{c}[l_b(n)]\, c_B(n). \qquad (7.4)
```

把这个过程迭代下去，我们可以定义一串码。

**Code $\bar{\bar{\bar{C}}}$。**

```math
\bar{\bar{\bar{c}}}(n) = \bar{\bar{c}}[l_b(n)]\, c_B(n). \qquad (7.5)
```

**Code $\bar{\bar{\bar{\bar{C}}}}$。**

```math
\bar{\bar{\bar{\bar{c}}}}(n) = \bar{\bar{\bar{c}}}[l_b(n)]\, c_B(n). \qquad (7.6)
```

| $n$ | $\bar{\bar{c}}(n)$ | $\bar{\bar{\bar{c}}}(n)$ |
|---|---|---|
| 1 | `1` | `1` |
| 2 | `0100` | `01000` |
| 3 | `0101` | `01001` |
| 4 | `01100` | `010100` |
| 5 | `01101` | `010101` |
| 6 | `01110` | `010110` |
| $\vdots$ | | |
| 45 | `0011001101` | `0111001101` |

（上表为 Table 7.2：Code $\bar{\bar{C}}$ 与 $\bar{\bar{\bar{C}}}$。原文表题为「$\bar{\bar{C}}$ and $\bar{\bar{\bar{C}}}$」，PDF 文字层把上划线的重数丢掉了；逐值复算确认第一列是 $\bar{\bar{c}}(n)$、第二列是 $\bar{\bar{\bar{c}}}(n)$ —— 例 $n = 4$：$\bar{\bar{c}}(4) = \bar{c}(3)\,c_B(4) = $ `011` + `00` = `01100`，与表中一致。）

> <span style="color:#7f8c8d">译本复算：$n = 1 \ldots 10000$ 全部满足 $\bar{l}(n) = 2 l_b(n) - 1$；上表逐行按 (7.1) 机械生成，与书中值一致（例：$n = 45$，$l_b(45) = 6$，$c_U(6) = $ `000001`，$c_B(45) = $ `01101`，故 $\bar{c}(45) = $ `00000101101`，共 11 bit，与 Table 7.1 中的值逐 bit 相同）。</span>
<!-- ===== p146 ===== -->
<span style="color:#7f8c8d">书内 p134 ｜ 第 7 章 ／ Codes with end-of-file symbols ／ Exercise 7.1 ／ tiny file</span>

**Codes with end-of-file symbols（带 end-of-file symbol 的码）**

我们也可以做基于 byte 的表示。（这里 `byte' 一词用得宽松，指任何定长 bit 串，不只是 8 bit 长的串。）如果我们以某个 base 编码这个数，例如十进制，那么每个 digit（数码）可以用一个 byte 表示。要把 0 到 9 的一个 digit 表示在 byte 中，我们需要 4 bit。因为 $2^4 = 16$，这就剩下 6 个多余的四 bit symbol $\{1010, 1011, 1100, 1101, 1110, 1111\}$，它们不对应任何十进制 digit。我们可以把它们用作 end-of-file symbol，标记正整数结束。

显然，拥有不止一个 end-of-file symbol 是冗余的，所以更高效的码会把整数编成 base 15，只用第十六个 symbol $1111$ 作为标点字符。把这个想法一般化，我们可以为 base 3、base 7、以及任何形如 $2^n - 1$ 的 base 做出类似的基于 byte 的整数码。

| $n$ | $c_3(n)$ | $c_7(n)$ |
|---|---|---|
| 1 | `01` `11` | `001` `111` |
| 2 | `10` `11` | `010` `111` |
| 3 | `01` `00` `11` | `011` `111` |
| … | | |
| 45 | `01` `10` `00` `00` `11` | `110` `011` `111` |

[Table 7.3：两个带 end-of-file symbol 的码，$C_3$ 与 $C_7$。原书用空格显示 byte 边界（$C_3$ 的 block 是 2 bit、$C_7$ 的 block 是 3 bit），每行最后那个保留符号 —— $C_3$ 的 `11`、$C_7$ 的 `111` —— 就是「到此结束」的标点；本表用代码块标出同样的分组。]

> <span style="color:#7f8c8d">译本复算：$45 = 1200_3$（因 $1 \times 27 + 2 \times 9 + 0 + 0 = 45$），故 $c_3(45)$ 的数值部分是四个 2 bit 组 `01` `10` `00` `00`，再接 EOF 组 `11`；又 $45 = 63_7$（因 $6 \times 7 + 3 = 45$），故 $c_7(45)$ 是 `110` `011` 再接 `111`。两组都与书中逐 bit 相同，也说明 base 必须是 $2^k - 1$ 才能让「每个 digit 占 $k$ bit、留出一个全 1 的标点」同时成立。</span>


这些码几乎都是 complete 的（回忆：若一个码满足 Kraft inequality 且取等号，则称它是 complete 的）。它们剩下的低效之处在于：它们还提供了编码整数零与空串的能力，而这两者都不是我们需要的。

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 7.1 [2, p.136]</span>

Consider the implicit probability distribution over integers corresponding to the code with an end-of-file character.

(a) If the code has eight-bit blocks (i.e., the integer is coded in base 255), what is the mean length in bits of the integer, under the implicit distribution?

(b) If one wishes to encode binary files of expected size about one hundred kilobytes using a code with an end-of-file character, what is the optimal block size?

**Encoding a tiny file（编码一个极小的文件）**

为了演示上面讨论的各个码，现在我们用每个码来编码一个小文件，它只有 14 个字符：

```text
Claude Shannon .
```

- 如果我们把 ASCII 字符映射到七位 symbol（例如十进制下 C = 67、l = 108 等），这 14 个字符的文件就对应整数

```text
n = 167 987 786 364 950 891 085 602 469 870 (decimal)
```

> <span style="color:#7f8c8d">译本复算：把 `Claude Shannon` 的 14 个 ASCII 字符各写成 7 bit 并依次拼接，得到 98 bit 串，其十进制值正是上述数字（`int(''.join(format(ord(c), '07b') for c in 'Claude Shannon'), 2) = 167987786364950891085602469870`，与书中值逐位相同）；$2^{97} \approx 1.58 \times 10^{29}$，与该值同量级，说明 98 bit 恰好用满。</span>

- $n$ 的 unary code 由这么多个（减一的）0，再加一个 1 构成。如果把所有海洋都变成墨水，并且每立方毫米写一百个 bit，这些墨水也许才够写出 $c_U(n)$。

- $n$ 的标准二进制表示是这个长度为 98 的 bit 序列：

```text
c_b(n) = 1000011110110011000011110101110010011001010100000
         1010011110100011000011101110110111011011111101110
```

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 7.2 [2]</span>

Write down or describe the following self-delimiting representations of the above number $n$: $\bar{c}(n)$, $\bar{\bar{c}}(n)$, $\bar{\bar{\bar{c}}}(n)$, $\bar{\bar{\bar{\bar{c}}}}(n)$, $c_3(n)$, $c_7(n)$, and $c_{15}(n)$. Which of these encodings is the shortest? [Answer: $c_{15}$.]

<!-- ===== p147 ===== -->
<span style="color:#7f8c8d">书内 p135 ｜ 第 7 章 ／ Comparing the codes ／ Algorithm 7.4</span>

**Comparing the codes（比较这些码）**

有人会用这样一句话回答「两个码中哪一个更优？」：「对 $n \gt k$，码 1 更优；对 $n \lt k$，码 2 更优。」但我主张这种回答没有抓住要点：**任何 complete code 都对应一个使它最优的 prior（先验）；你不应该说别的码比它更优。** 别的码对其他 prior 才是最优的。应当去思考这些隐含的 prior，从而为自己的应用得到最好的码。

注意：你不能免费地在两个码之间切换、哪个短就用哪个。一旦这样做，就必须以某种方式把消息加长，以指明用的是两个码中的哪一个。如果这靠一个前导 bit 来完成，就会发现所得的码是次优的，因为它不满足 Kraft equality，正如 exercise 5.33（p.104）所讨论的。

比较整数码的另一种方式，是考虑一列概率分布，例如 $n \ge 1$ 上的单调概率分布，然后给各个码排名：它们编码这些分布中的任何一个有多好。如果一个码对某个给定类别中的任何分布，其平均长度都在理想平均长度的某个倍数之内，那么它就称为 `universal' code（通用码）。

让我再说一遍。我们这里遇到的是另一种世界观 —— 与上面主张的「找出整数上的好 prior」不同，许多理论家研究的是这样一个问题：造出「对一大类 prior 而言都是相当好的码」的码。这里通常考虑的 prior 类，是满足下面两条的 prior 集合：(a) 在整数上指派单调递减的概率；(b) entropy 有限。

上面讨论的若干码都是 universal 的。另一个优雅地超越整个自定界码序列的码，是 Elias 的「universal code for integers」（Elias, 1975）：它实际上是从所有码 $C, \bar{C}, \ldots$ 中自动挑选。它的工作方式是发送一列消息，每条消息编码下一条消息的长度，并用单个 bit 指明这条消息是不是最终那个整数（按其 standard binary representation）。因为长度是正整数，而所有正整数都以 `1` 开头，所以所有前导的 1 都可以省掉。

<span style="color:#1e8449;">**[译注]**</span> **整数码必须自定界：没有分隔符时，"码字在哪里结束"只能由码字自己携带**

机制：如果只把 $n$ 写成二进制，接收端无法知道后面还有几位属于 $n$。解法是**递归地先发长度**：$C(n)$ 用固定宽度，$\bar C(n)$ 发"$C(n)$ 的长度 + $C(n)$"，$\bar{\bar C}(n)$ 再套一层，直到某层长度落进可判定的范围（Elias 的 universal code 用"终止于 1"来封顶，等价于自动挑选层数）。每套一层多花约 $\log\log n$ 位，总长 $\approx \log n + \log\log n + \cdots$，是双对数收敛的级数，因此总开销只比 $\log n$ 多一点点。

抽掉自定界，整数码只能用在定长块里：无法把整数序列拼成一条流，也无法在流中间插入——这就是为什么通信协议里长度字段必须自带边界，否则一个错位就全盘皆错。词表码与整数码的分工也在此：Kraft 管的是**给定长度表能不能造前缀码**（§5.2），这一章管的是**长度本身怎么传**。

挂载（真同构，不是术语对照）：这就是 utf-8 与 protobuf varint 的做法——首字节的高位标记后面跟着几个续字节，长度信息编码在码字内部；也是 Huffman 码字能直接拼接的原因（prefix property 保证边界）。三者数学上是同一件事：**码字自定界 = 码字集合前缀无关**。

坐标：第 7 章（原书 p.133–137，PDF p.145–149），$C/\bar C/\bar{\bar C}$ 的定义、Algorithm 7.4、Table 7.5（Elias universal code）。

[Algorithm 7.4：Elias 的整数 encoder。生成过程从右往左进行：

```text
Write '0'
Loop {
    if floor(log2(n)) == 0 then halt
    Prepend cb(n) to the written string
    n := floor(log2(n))
}
```

]

$C_{\text{Elias}}$ 的 encoder 见 algorithm 7.4。编码是从右往左生成的。Table 7.5 给出所得的 codeword。

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 7.3 [2]</span>

Show that the Elias code is not actually the best code for a prior distribution that expects very large integers. (Do this by constructing another code and specifying how large $n$ must be for your code to give a shorter length than Elias's.)

<!-- ===== p148 ===== -->
<span style="color:#7f8c8d">书内 p136 ｜ Table 7.5：Elias 的 universal code</span>

| $n$ | $c(n)$ | $n$ | $c(n)$ | $n$ | $c(n)$ | $n$ | $c(n)$ |
|---|---|---|---|---|---|---|---|
| 1 | `0` | 9 | `1110010` | 31 | `10100111110` | 256 | `1110001000000000` |
| 2 | `100` | 10 | `1110100` | 32 | `101011000000` | 365 | `1110001011011010` |
| 3 | `110` | 11 | `1110110` | 45 | `101011011010` | 511 | `1110001111111110` |
| 4 | `101000` | 12 | `1111000` | 63 | `101011111110` | 512 | `11100110000000000` |
| 5 | `101010` | 13 | `1111010` | 64 | `1011010000000` | 719 | `11100110110011110` |
| 6 | `101100` | 14 | `1111100` | 127 | `1011011111110` | 1023 | `11100111111111110` |
| 7 | `101110` | 15 | `1111110` | 128 | `10111100000000` | 1024 | `111010100000000000` |
| 8 | `1110000` | 16 | `10100100000` | 255 | `10111111111110` | 1025 | `111010100000000010` |

（上表为 Table 7.5：Elias 的「universal」整数码，$n = 1$ 到 1025 的部分示例。原文以四栏并排排版，本表按 $n$ 从小到大重排成八列。）

> <span style="color:#7f8c8d">译本复算：按 Algorithm 7.4 逐字实现（先写 `0`；循环中若 $\lfloor \log_2 n \rfloor = 0$ 则停机，否则把 $c_b(n)$ 前插到已写串前面、并令 $n := \lfloor \log_2 n \rfloor$），对表中 32 个 $n$ 全部重算，**32 项与书中值逐 bit 相同**。例：$n = 4$，先写 `0`，前插 $c_b(4) = $ `100` 得 `1000`，$n := 2$；前插 $c_b(2) = $ `10` 得 `101000`，$n := 1$，停机，结果 `101000` 与表中一致。</span>

<!-- ===== p149 ===== -->
<span style="color:#7f8c8d">书内 p137 ｜ Solutions（exercise 7.1）／ Part II 扉页</span>

#### Solutions（解答）

#### Solution to exercise 7.1（p.134）（exercise 7.1 的解答）

在一个把整数表示成某个 base $q$ 的码里，end-of-file symbol 的用法对应这样一个信念：当前字符是「这个数的最后一个字符」的概率为 $1/(q + 1)$。因此，这个码所匹配的 prior 在整数长度上放了一个指数先验分布。

**(a)** 期望的字符数是 $q + 1 = 256$，所以整数的期望长度是 $256 \times 8 \simeq 2000$ bit。

**(b)** 我们希望找到 $q$ 使 $q \log q \simeq 800\,000$ bit。$2^{15}$ 与 $2^{16}$ 之间的 $q$ 值满足这个条件，所以假定只有一个 end-of-file 字符，16 bit 的块大致就是最优块大小。

<!-- ===== p150 ===== -->
<span style="color:#7f8c8d">书内 p138 ｜ Part II Noisy-Channel Coding ／ 第 8 章 Dependent Random Variables ／ 8.1</span>

# Part II ｜ Noisy-Channel Coding（有噪信道编码）

## 8 Dependent Random Variables（第 8 章 相依随机变量）

在上三章讨论 data compression 时，我们把注意力集中在来自一个极简单概率分布的随机向量 $x$ 上，也就是那种各分量 $x_n$ 彼此独立的可分（separable）分布。

本章我们考虑各随机变量相互依赖的 joint ensemble（联合总体）。这份材料有两个动机。第一，现实世界的数据有有趣的相关性，所以要把数据压缩做好，我们就需要知道如何与包含依赖关系的模型打交道。第二，一个输入为 $x$、输出为 $y$ 的 noisy channel（有噪信道）定义一个联合总体，其中 $x$ 与 $y$ 相依 —— 如果它们独立，就不可能通过该信道通信 —— 所以有噪信道上的通信（第 9–11 章的主题）是用 joint ensemble 的 entropy 来描述的。

### 8.1 More about entropy（entropy 的更多内容）

本节给出与 entropy 有关的定义与习题，接续 section 2.4。

$X, Y$ 的 **joint entropy（联合熵）** 是：

```math
H(X, Y) = \sum_{xy \in \mathcal{A}_X \mathcal{A}_Y} P(x, y) \log \frac{1}{P(x, y)}. \qquad (8.1)
```

entropy 对独立随机变量是可加的：

```math
H(X, Y) = H(X) + H(Y) \quad \text{iff} \quad P(x, y) = P(x)P(y). \qquad (8.2)
```

**给定 $y = b_k$ 时 $X$ 的 conditional entropy（条件熵）** 是概率分布 $P(x \mid y = b_k)$ 的 entropy：

```math
H(X \mid y = b_k) = \sum_{x \in \mathcal{A}_X} P(x \mid y = b_k) \log \frac{1}{P(x \mid y = b_k)}. \qquad (8.3)
```

**给定 $Y$ 时 $X$ 的 conditional entropy** 是「给定 $y$ 时 $X$ 的条件熵」在 $y$ 上的平均。

```math
\begin{aligned}
H(X \mid Y) &= \sum_{y \in \mathcal{A}_Y} P(y) \left[ \sum_{x \in \mathcal{A}_X} P(x \mid y) \log \frac{1}{P(x \mid y)} \right] \\
&= \sum_{xy \in \mathcal{A}_X \mathcal{A}_Y} P(x, y) \log \frac{1}{P(x \mid y)}.
\end{aligned} \qquad (8.4)
```

它度量的是：当 $y$ 已知之后，关于 $x$ 仍剩下的平均不确定性。

<!-- ===== p151 ===== -->
<span style="color:#7f8c8d">书内 p139 ｜ 8.1 More about entropy</span>

<span style="color:#7f8c8d">边注：$X$ 的 marginal entropy（边缘熵）就是 $X$ 的 entropy $H(X)$ 的另一个名字，用它与上面列出的各种 conditional entropy 相区别。</span>

**information content 的链式法则（Chain rule for information content）。** 由概率的 product rule，equation (2.6)，我们得到：

```math
\log \frac{1}{P(x, y)} = \log \frac{1}{P(x)} + \log \frac{1}{P(y \mid x)}, \qquad (8.5)
```

因此

```math
h(x, y) = h(x) + h(y \mid x). \qquad (8.6)
```

用文字说：$x$ 与 $y$ 的 information content，等于 $x$ 的 information content 加上给定 $x$ 时 $y$ 的 information content。

**entropy 的链式法则（Chain rule for entropy）。** joint entropy、conditional entropy 与 marginal entropy 之间的关系是：

```math
H(X, Y) = H(X) + H(Y \mid X) = H(Y) + H(X \mid Y). \qquad (8.7)
```

用文字说：$X$ 与 $Y$ 的不确定性，等于 $X$ 的不确定性加上给定 $X$ 时 $Y$ 的不确定性。

$X$ 与 $Y$ 之间的 **mutual information（互信息）** 是

```math
I(X; Y) \equiv H(X) - H(X \mid Y), \qquad (8.8)
```

它满足 $I(X; Y) = I(Y; X)$，以及 $I(X; Y) \ge 0$。它度量的是：学到 $y$ 的值之后，关于 $x$ 的不确定性的平均减少量；反过来也一样 —— 它是 $x$ 关于 $y$ 所传递的平均信息量。

**给定 $z = c_k$ 时 $X$ 与 $Y$ 的 conditional mutual information（条件互信息）**，是在联合总体 $P(x, y \mid z = c_k)$ 中随机变量 $X$ 与 $Y$ 之间的 mutual information，

```math
I(X; Y \mid z = c_k) = H(X \mid z = c_k) - H(X \mid Y, z = c_k). \qquad (8.9)
```

**给定 $Z$ 时 $X$ 与 $Y$ 的 conditional mutual information** 是上述条件互信息在 $z$ 上的平均。

```math
I(X; Y \mid Z) = H(X \mid Z) - H(X \mid Y, Z). \qquad (8.10)
```

不会再定义任何其他的「三项 entropy」。例如，像 $I(X; Y; Z)$ 与 $I(X \mid Y; Z)$ 这样的表达式是非法的。但你可以在表达式 $I(X; Y \mid Z)$ 的三个位置中的每一个里，放入任意多个变量的合取 —— 例如 $I(A, B; C, D \mid E, F)$ 是可以的：它度量的是，在已知 $e$ 与 $f$ 的前提下，$c$ 与 $d$ 平均传递了多少关于 $a$ 与 $b$ 的信息。

图 8.1 展示了联合总体总 entropy $H(X, Y)$ 可以怎样分解。这张图很重要。

<!-- ===== p152 ===== -->
<span style="color:#7f8c8d">书内 p140 ｜ Figure 8.1 ／ 8.2 Exercises</span>

[Figure 8.1：joint information、marginal entropy、conditional entropy 与 mutual entropy 之间的关系。整条横条的高度是 $H(X, Y)$；左段是 $H(X)$，右段是 $H(Y)$，两者重叠部分是 $I(X; Y)$；左段不重叠部分标 $H(X \mid Y)$，右段不重叠部分标 $H(Y \mid X)$。注意与图 8.2 的 Venn 图表示相对照。]

### 8.2 Exercises（8.2 节 习题）

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 8.1 [1]</span>

Consider three independent random variables $u$, $v$, $w$ with entropies $H_u$, $H_v$, $H_w$. Let $X \equiv (U, V)$ and $Y \equiv (V, W)$. What is $H(X, Y)$? What is $H(X \mid Y)$? What is $I(X; Y)$?

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 8.2 [3, p.142]</span>

Referring to the definitions of conditional entropy (8.3-8.4), confirm (with an example) that it is possible for $H(X \mid y = b_k)$ to exceed $H(X)$, but that the average, $H(X \mid Y)$, is less than $H(X)$. So data are helpful — they do not increase uncertainty, on average.

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 8.3 [2, p.143]</span>

Prove the chain rule for entropy, equation (8.7). [ $H(X, Y) = H(X) + H(Y \mid X)$ ].

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 8.4 [2, p.143]</span>

Prove that the mutual information $I(X; Y) \equiv H(X) - H(X \mid Y)$ satisfies $I(X; Y) = I(Y; X)$ and $I(X; Y) \ge 0$.

[Hint: see exercise 2.26 (p.37) and note that

```math
I(X; Y) = D_{\mathrm{KL}}(P(x, y) \| P(x)P(y)). \qquad (8.11)
```

]

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 8.5 [4]</span>

The `entropy distance' between two random variables can be defined to be the difference between their joint entropy and their mutual information:

```math
D_H(X, Y) \equiv H(X, Y) - I(X; Y). \qquad (8.12)
```

Prove that the entropy distance satisfies the axioms for a distance — $D_H(X, Y) \ge 0$, $D_H(X, X) = 0$, $D_H(X, Y) = D_H(Y, X)$, and $D_H(X, Z) \le D_H(X, Y) + D_H(Y, Z)$. [Incidentally, we are unlikely to see $D_H(X, Y)$ again but it is a good function on which to practise inequality-proving.]

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 8.6 [2, p.147]</span>

A joint ensemble $XY$ has the following joint distribution.

| $P(x, y)$ | $x = 1$ | $x = 2$ | $x = 3$ | $x = 4$ |
|---|---|---|---|---|
| $y = 1$ | 1/8 | 1/16 | 1/32 | 1/32 |
| $y = 2$ | 1/16 | 1/8 | 1/32 | 1/32 |
| $y = 3$ | 1/16 | 1/16 | 1/16 | 1/16 |
| $y = 4$ | 1/4 | 0 | 0 | 0 |

（上表为原书页内表格的重建。原文以行标签 `y` 与列标签 `x` 排出 4×4 矩阵。译本复算：行和均为 $1/4$，列和为 $1/2, 1/4, 1/8, 1/8$，总和为 1。）

What is the joint entropy $H(X, Y)$? What are the marginal entropies $H(X)$ and $H(Y)$? For each value of $y$, what is the conditional entropy $H(X \mid y)$? What is the conditional entropy $H(X \mid Y)$? What is the conditional entropy of $Y$ given $X$? What is the mutual information between $X$ and $Y$?

<!-- ===== p153 ===== -->
<span style="color:#7f8c8d">书内 p141 ｜ 8.3 Further exercises ／ 三变量 entropy ／ data-processing theorem</span>

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 8.7 [2, p.143]</span>

Consider the ensemble $XYZ$ in which $\mathcal{A}_X = \mathcal{A}_Y = \mathcal{A}_Z = \{0, 1\}$, $x$ and $y$ are independent with $P_X = \{p, 1 - p\}$ and $P_Y = \{q, 1 - q\}$ and

```math
z = (x + y) \bmod 2. \qquad (8.13)
```

(a) If $q = 1/2$, what is $P_Z$? What is $I(Z; X)$?

(b) For general $p$ and $q$, what is $P_Z$? What is $I(Z; X)$? Notice that this ensemble is related to the binary symmetric channel, with $x$ = input, $y$ = noise, and $z$ = output.

[Figure 8.2：一种会误导人的 entropy 表示（请与图 8.1 对照）。这里把 $H(X)$ 与 $H(Y)$ 画成两个部分重叠的圆（Venn 图）：左圆独有部分标 $H(X \mid Y)$，右圆独有部分标 $H(Y \mid X)$，交集标 $I(X; Y)$，而两圆并集的外框标为 $H(X, Y)$。图 8.3 沿用同一种画法却更糟。]

**Three term entropies（三项 entropy）**

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 8.8 [3, p.143]</span>

Many texts draw figure 8.1 in the form of a Venn diagram (figure 8.2). Discuss why this diagram is a misleading representation of entropies. Hint: consider the three-variable ensemble $XYZ$ in which $x \in \{0, 1\}$ and $y \in \{0, 1\}$ are independent binary variables and $z \in \{0, 1\}$ is defined to be $z = x + y \bmod 2$.

### 8.3 Further exercises（8.3 节 进阶习题）

**The data-processing theorem（数据处理定理）**

data processing theorem 断言：数据处理只能破坏信息。

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 8.9 [3, p.144]</span>

Prove this theorem by considering an ensemble $WDR$ in which $w$ is the state of the world, $d$ is data gathered, and $r$ is the processed data, so that these three variables form a Markov chain

```math
w \rightarrow d \rightarrow r, \qquad (8.14)
```

that is, the probability $P(w, d, r)$ can be written as

```math
P(w, d, r) = P(w) P(d \mid w) P(r \mid d). \qquad (8.15)
```

Show that the average information that $R$ conveys about $W$, $I(W; R)$, is less than or equal to the average information that $D$ conveys about $W$, $I(W; D)$.

这个定理既是对 data processing 的警示，也同样是对我们「information」定义的警示！

<!-- ===== p154 ===== -->
<span style="color:#7f8c8d">书内 p142 ｜ Inference and information measures ／ 8.4 Solutions（8.2 起）</span>

**Inference and information measures（推断与信息度量）**

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 8.10 [2]</span> The three cards（三张卡片）

(a) 一张卡片两面都是白色；一张两面都是黑色；还有一张一面白一面黑。把三张卡片洗乱、朝向随机化。抽出一张放在桌上，朝上的一面是黑色。它朝下那一面是什么颜色？（解这个推断问题。）

(b) 看到朝上一面是否传达了关于朝下一面颜色的信息？讨论这一情形中的 information content 与 entropy。令朝上一面的颜色取值为 $u$、朝下一面的颜色取值为 $l$。设想我们随机抽一张卡片、并且同时得知 $u$ 与 $l$。$u$ 的熵 $H(U)$ 是多少？$l$ 的熵 $H(L)$ 是多少？$U$ 与 $L$ 之间的 mutual information $I(U; L)$ 是多少？

**Entropies of Markov processes（Markov 过程的 entropy）**

#### <span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">Exercise 8.11 [3]</span>

In the guessing game, we imagined predicting the next letter in a document starting from the beginning and working towards the end. Consider the task of predicting the reversed text, that is, predicting the letter that precedes those already known. Most people find this a harder task. Assuming that we model the language using an $N$-gram model (which says the probability of the next character depends only on the $N - 1$ preceding characters), is there any difference between the average information contents of the reversed language and the forward language?

> <span style="color:#7f8c8d">译本注：这一问的答案藏在「$N$-gram 模型把条件方向固定为从左到右」这件事里：若语言模型本身是前向的，那么反向预测所需的期望 information content 与正向并不相同；但若把模型换成真正的双向模型（或把 $N$-gram 视为对联合分布的一种近似），两者的平均 information content 只差模型误差项。MacKay 在此只想提示：**「读起来更难」不等于「信息量更大」**，难易感与 entropy 是两件事。</span>

### 8.4 Solutions（8.4 节 解答）

#### Solution to exercise 8.2（p.140）（exercise 8.2 的解答）

$H(X \mid y)$ 超过 $H(X)$ 的例子见 exercise 8.6（p.140）（取 $y = 3$）。

我们可以把表达式转成 relative entropy（用 Bayes 定理），再援引 Gibbs' inequality（exercise 2.26（p.37）），来证明不等式 $H(X \mid Y) \le H(X)$：

```math
\begin{aligned}
H(X \mid Y) &= \sum_{y \in \mathcal{A}_Y} P(y) \left[ \sum_{x \in \mathcal{A}_X} P(x \mid y) \log \frac{1}{P(x \mid y)} \right] \\
&= \sum_{xy \in \mathcal{A}_X \mathcal{A}_Y} P(x, y) \log \frac{1}{P(x \mid y)} \qquad (8.16) \\
&= \sum_{xy} P(x) P(y \mid x) \log \frac{P(y)}{P(y \mid x) P(x)} \qquad (8.17) \\
&= \sum_x P(x) \log \frac{1}{P(x)} + \sum_x P(x) \sum_y P(y \mid x) \log \frac{P(y)}{P(y \mid x)}. \qquad (8.18)
\end{aligned}
```

最后一个表达式是一族 relative entropy 之和，即在分布 $P(y \mid x)$ 与 $P(y)$ 之间。所以

```math
H(X \mid Y) \le H(X) + 0, \qquad (8.19)
```

等号当且仅当对所有 $x$ 与 $y$ 都有 $P(y \mid x) = P(y)$ 时成立（也就是 $X$ 与 $Y$ 独立时）。

<!-- ===== p155 ===== -->
<span style="color:#7f8c8d">书内 p143 ｜ 8.4 Solutions（8.3、8.4）</span>

#### Solution to exercise 8.3（p.140）（exercise 8.3 的解答）

entropy 的链式法则来自联合概率的分解：

```math
\begin{aligned}
H(X, Y) &= \sum_{xy} P(x, y) \log \frac{1}{P(x, y)} \qquad (8.20) \\
&= \sum_{xy} P(x) P(y \mid x) \left[ \log \frac{1}{P(x)} + \log \frac{1}{P(y \mid x)} \right] \qquad (8.21) \\
&= \sum_x P(x) \log \frac{1}{P(x)} + \sum_x P(x) \sum_y P(y \mid x) \log \frac{1}{P(y \mid x)} \qquad (8.22) \\
&= H(X) + H(Y \mid X). \qquad (8.23)
\end{aligned}
```

#### Solution to exercise 8.4（p.140）（exercise 8.4 的解答）

mutual information 的对称性：

```math
\begin{aligned}
I(X; Y) &= H(X) - H(X \mid Y) \qquad (8.24) \\
&= \sum_x P(x) \log \frac{1}{P(x)} - \sum_{xy} P(x, y) \log \frac{1}{P(x \mid y)} \qquad (8.25) \\
&= \sum_{xy} P(x, y) \log \frac{P(x \mid y)}{P(x)} \qquad (8.26) \\
&= \sum_{xy} P(x, y) \log \frac{P(x, y)}{P(x)P(y)}. \qquad (8.27)
\end{aligned}
```

这个表达式在 $x$ 与 $y$ 中是对称的，所以

```math
I(X; Y) = H(X) - H(X \mid Y) = H(Y) - H(Y \mid X). \qquad (8.28)
```

我们可以用两种办法证明 mutual information 非负。第一种是从

```math
I(X; Y) = \sum_{x, y} P(x, y) \log \frac{P(x, y)}{P(x)P(y)} \qquad (8.29)
```

继续往下：它是个 relative entropy，用 Gibbs' inequality（在 p.44 证明）即可断言它 $\ge 0$，等号仅在 $P(x, y) = P(x)P(y)$ 时成立，也就是 $X$ 与 $Y$ 独立时。

另一种办法是对下式用 Jensen's inequality：

```math
- \sum_{x, y} P(x, y) \log \frac{P(x)P(y)}{P(x, y)} \ge - \log \sum_{x, y} P(x, y) \frac{P(x)P(y)}{P(x, y)} = \log 1 = 0. \qquad (8.30)
```

<!-- ===== p156 ===== -->
<span style="color:#7f8c8d">书内 p144 ｜ 8.4 Solutions（8.7、8.8、8.9）</span>

#### Solution to exercise 8.7（p.141）（exercise 8.7 的解答）

$z = x + y \bmod 2$。

(a) 若 $q = 1/2$，则 $P_Z = \{1/2, 1/2\}$，且 $I(Z; X) = H(Z) - H(Z \mid X) = 1 - 1 = 0$。

(b) 对一般的 $q$ 与 $p$，$P_Z = \{pq + (1 - p)(1 - q),\ p(1 - q) + q(1 - p)\}$。mutual information 是 $I(Z; X) = H(Z) - H(Z \mid X) = H_2(pq + (1 - p)(1 - q)) - H_2(q)$。

**Three term entropies（三项 entropy）**

#### Solution to exercise 8.8（p.141）（exercise 8.8 的解答）

用 Venn 图来描述 entropy 会误导读者，至少有两条理由。

第一，人们习惯把 Venn 图理解为描述集合的图形；但在图 8.2 里画出的「集合」$H(X)$ 与 $H(Y)$ 究竟是什么？那些集合的元素又是什么？我认为这张图会诱导初学者做不恰当的类比。例如，有些学生会以为随机结果 $(x, y)$ 对应图中的某个点，于是把 entropy 与概率混淆。

第二，用 Venn 图来描述，会让人以为所有区域都对应正的量。在两随机变量这一特殊情形下，$H(X \mid Y)$、$I(X; Y)$、$H(Y \mid X)$ 确实都是正的量。可一旦进入三变量总体，我们就会得到一个「看起来都是正面积」的图，而其中某些面积实际上可能对应负的量。图 8.3 正确地表示了诸如

```math
H(X) + H(Z \mid X) + H(Y \mid X, Z) = H(X, Y, Z) \qquad (8.31)
```

这样的关系。但它给人一种误导性的印象：conditional mutual information $I(X; Y \mid Z)$ 小于 mutual information $I(X; Y)$。事实上，标着 A 的那块面积可以对应负的量。考虑联合总体 $(X, Y, Z)$，其中 $x \in \{0, 1\}$ 与 $y \in \{0, 1\}$ 是独立的二值变量，而 $z \in \{0, 1\}$ 被定义为 $z = x + y \bmod 2$。这时显然 $H(X) = H(Y) = 1$ bit，又 $H(Z) = 1$ bit，而 $H(Y \mid X) = H(Y) = 1$，因为这两个变量独立。所以 $X$ 与 $Y$ 之间的 mutual information 为零：$I(X; Y) = 0$。然而，一旦观测到 $z$，$X$ 与 $Y$ 就变得相依了 —— 在已知 $z$ 的前提下知道 $x$，就告诉你 $y$ 是什么：$y = z - x \bmod 2$。所以 $I(X; Y \mid Z) = 1$ bit。于是，标着 A 的那块面积必须对应 $-1$ bit，这张图才能给出正确答案。

[Figure 8.3：又一种会误导人的 entropy 表示（图 8.2 的续）。三个圆分别代表 $H(X)$、$H(Y)$、$H(Z)$，两两交叠；图中标出 $I(X; Y)$、$H(X \mid Y, Z)$、$A$、$I(X; Y \mid Z)$、$H(Y \mid X, Z)$、$H(Z \mid X)$、$H(Z \mid Y)$、$H(Z \mid X, Y)$ 等区域，其中 A 区被单独标出 —— 按文中例子，它必须取 $-1$ bit。]

上面的例子绝不是刻意构造的特例。输入为 $X$、噪声为 $Y$、输出为 $Z$ 的 binary symmetric channel 就是这种情况：$I(X; Y) = 0$（输入与噪声独立），但 $I(X; Y \mid Z) \gt 0$（一旦你看到输出，未知的输入与未知的噪声就紧密相关了！）。

因此，只有在读者清楚「正面积也可能代表负的量」这一前提下，Venn 图表示才是有效的。记住这个附注之后，用集合来解释 entropy 仍然是有帮助的（Yeung, 1991）。

#### Solution to exercise 8.9（p.141）（exercise 8.9 的解答）

对任何联合总体 $XYZ$，下面的 mutual information 链式法则都成立。

```math
I(X; Y, Z) = I(X; Y) + I(X; Z \mid Y). \qquad (8.32)
```

现在，在 $w \rightarrow d \rightarrow r$ 的情形下，给定 $d$ 时 $w$ 与 $r$ 独立，所以 $I(W; R \mid D) = 0$。把链式法则用两次，我们有：

```math
I(W; D, R) = I(W; D) \qquad (8.33)
```

以及

```math
I(W; D, R) = I(W; R) + I(W; D \mid R), \qquad (8.34)
```

所以

```math
I(W; R) - I(W; D) \le 0. \qquad (8.35)
```

> <span style="color:#7f8c8d">译本补一句：把 (8.33) 与 (8.34) 的右边相减得 $I(W; D) - I(W; R) = I(W; D \mid R) \ge 0$，这才是 (8.35) 的完整来源 —— 也就是说，处理之后的数据 $R$ 关于 $W$ 的信息量不会超过原始数据 $D$。这正是 data processing theorem。</span>

<!-- ===== p157 ===== -->
<span style="color:#7f8c8d">书内 p145 ｜ About Chapter 9（第 9 章导读）</span>

#### 关于第 9 章（About Chapter 9）

在读第 9 章之前，你应当已经读过第 1 章，做过 exercise 2.26（p.37），以及 exercise 8.2–8.7（pp.140–141）。

<!-- ===== p158 ===== -->
<span style="color:#7f8c8d">书内 p146 ｜ 第 9 章 Communication over a Noisy Channel ／ 9.1 The big picture</span>

## 9 Communication over a Noisy Channel（第 9 章 在有噪信道上通信）

### 9.1 The big picture（全局图景）

[Figure 9.1：一个完整的通信系统框图。自上而下的数据流：`Source` → `Source coding`（其内部是 `Compressor`）→ `Channel coding`（其内部是 `Encoder`）→ 标着 $E$ 的 `Noisy channel` → `Decoder` → `Decompressor` → 交付端。箭头之间的标注为：源到压缩器之间是原始文本，压缩器到编码器之间是压缩后的 bit 串，编码器送入信道的是受保护的码字，信道输出送进解码器，解压后还原出文本。]

在第 4–6 章，我们讨论了以 block code、symbol code 和 stream code 做的 source coding。我们隐含地假定：从 compressor 到 decompressor 的信道是无噪的。真实信道是有噪的。现在我们要用两章篇幅讨论 noisy-channel coding 这个主题 —— 即通过有噪信道做无错通信的根本可能性与根本限制。channel coding 的目的是让有噪信道表现得像无噪信道。我们将假定待传输的数据已经过一个好的 compressor，所以这个 bit 流没有明显的冗余。承担传输任务的 channel code 会重新放回一种特殊类型的冗余，其设计目的是让含噪的接收信号可解码。

设想我们以每秒 1000 bit 的速率、取 $p_0 = p_1 = 1/2$，通过一个以概率 $f = 0.1$ 翻转 bit 的有噪信道传输。信息传输速率是多少？我们或许会猜：用每秒期望错误数去减，速率就是每秒 900 bit。但这并不正确，因为接收方并不知道错误发生在哪里。考虑噪声大到「接收 symbol 与发送 symbol 相互独立」的情形：这对应 $f = 0.5$ 的噪声水平，因为仅凭运气就有一半接收 symbol 是对的。而当 $f = 0.5$ 时，一点信息都没传过去。

根据我们学过的 entropy 知识，看起来合理的是：传输的信息量应当用 source 与接收信号之间的 mutual information 来度量，也就是 source 的 entropy 减去「给定接收信号时 source 的 conditional entropy」。

下面我们复习 conditional entropy 与 mutual information 的定义。然后考察：能否用这样的有噪信道做可靠通信。我们将证明：对任何信道 $Q$ 都存在一个非零速率 —— capacity（容量）$C(Q)$ —— 在它以下，信息可以以任意小的错误概率被送达。

<!-- ===== p159 ===== -->
<span style="color:#7f8c8d">书内 p147 ｜ 9.2 Review of probability and information ／ 9.3 Noisy channels</span>

### 9.2 Review of probability and information（概率与信息复习）

作为例子，我们取 exercise 8.6（p.140）中的联合分布 $XY$。边缘分布 $P(x)$ 与 $P(y)$ 显示在表的边栏上。

| $P(x, y)$ | $x = 1$ | $x = 2$ | $x = 3$ | $x = 4$ | $P(y)$ |
|---|---|---|---|---|---|
| $y = 1$ | 1/8 | 1/16 | 1/32 | 1/32 | 1/4 |
| $y = 2$ | 1/16 | 1/8 | 1/32 | 1/32 | 1/4 |
| $y = 3$ | 1/16 | 1/16 | 1/16 | 1/16 | 1/4 |
| $y = 4$ | 1/4 | 0 | 0 | 0 | 1/4 |
| $P(x)$ | 1/2 | 1/4 | 1/8 | 1/8 | |

joint entropy 是 $H(X, Y) = 27/8$ bit。marginal entropy 是 $H(X) = 7/4$ bit、$H(Y) = 2$ bit。

我们可以对每个 $y$ 值算出 $x$ 的条件分布，以及每个条件分布的 entropy：

| $P(x \mid y)$ | $x = 1$ | $x = 2$ | $x = 3$ | $x = 4$ | $H(X \mid y)$ / bit |
|---|---|---|---|---|---|
| $y = 1$ | 1/2 | 1/4 | 1/8 | 1/8 | 7/4 |
| $y = 2$ | 1/4 | 1/2 | 1/8 | 1/8 | 7/4 |
| $y = 3$ | 1/4 | 1/4 | 1/4 | 1/4 | 2 |
| $y = 4$ | 1 | 0 | 0 | 0 | 0 |
| | | | | | $H(X \mid Y) = 11/8$ |

注意：$H(X \mid y = 4) = 0$ 小于 $H(X)$，而 $H(X \mid y = 3)$ 却大于 $H(X)$。所以在某些情形下，学到 $y$ 反而会增加我们对 $x$ 的不确定性。还要注意：虽然 $P(x \mid y = 2)$ 与 $P(x)$ 是不同的分布，但条件 entropy $H(X \mid y = 2)$ 等于 $H(X)$。所以得知 $y$ 是 2 这件事改变了我们关于 $x$ 的知识，却没有减少 $x$ 的不确定性（以 entropy 衡量）。不过平均而言，学到 $y$ 确实传递了关于 $x$ 的信息，因为 $H(X \mid Y) \lt H(X)$。

也可以算出 $H(Y \mid X) = 13/8$ bit。mutual information 是 $I(X; Y) = H(X) - H(X \mid Y) = 3/8$ bit。

> <span style="color:#7f8c8d">译本复算（全部命中书中数值）：$H(X, Y) = 3.375 = 27/8$；$H(X) = 1.75 = 7/4$；$H(Y) = 2$；四个条件 entropy 依次为 $1.75, 1.75, 2, 0$，加权得 $H(X \mid Y) = (1/4)(1.75 + 1.75 + 2 + 0) = 1.375 = 11/8$；$H(Y \mid X) = 1.625 = 13/8$；$I(X; Y) = 1.75 - 1.375 = 0.375 = 3/8$。</span>

### 9.3 Noisy channels（有噪信道）

**discrete memoryless channel（离散无记忆信道）$Q$** 由输入 alphabet $\mathcal{A}_X$、输出 alphabet $\mathcal{A}_Y$、以及一组 conditional probability distribution $P(y \mid x)$ 刻画，每个 $x \in \mathcal{A}_X$ 对应一个。

这些 transition probability（转移概率）可以写成一个矩阵

```math
Q_{j|i} = P(y = b_j \mid x = a_i). \qquad (9.1)
```

我通常让输出变量 $j$ 索引行、输入变量 $i$ 索引列，于是 $Q$ 的每一列都是一个概率向量。按这个约定，可以由输入上的概率分布 $p_X$ 通过右乘得到输出的概率 $p_Y$：

```math
p_Y = Q p_X. \qquad (9.2)
```

<!-- ===== p160 ===== -->
<span style="color:#7f8c8d">书内 p148 ｜ 9.3 常用信道模型（续） ／ 9.4 Inferring the input given the output</span>

[Figure 9.3（原书无编号的小图）：Binary erasure channel 的转移示意图。左侧输入结点 0、1，右侧输出结点 0、?、1；0→0 与 1→1 各以概率 $1-f$ 直达，0→? 与 1→? 各以概率 $f$ 汇入中间的擦除态，0→1 与 1→0 的转移概率为 0。]

### 9.4 Inferring the input given the output（由输出推断输入）

如果我们假定信道的输入 $x$ 来自某个 ensemble $X$，就得到一个 joint ensemble $XY$，其中随机变量 $x$ 与 $y$ 具有 joint distribution：

```math
P(x, y) = P(y \mid x)P(x). \qquad (9.3)
```

那么，若我们收到某个特定符号 $y$，输入符号 $x$ 是什么？通常我们不会确切知道。我们可以用 Bayes' theorem 写出输入的后验分布：

```math
P(x \mid y) = \frac{P(y \mid x)P(x)}{P(y)} = \frac{P(y \mid x)P(x)}{\sum_{x'} P(y \mid x')P(x')}. \qquad (9.4)
```

#### <span style="color:#c0392b">Example 9.1（例 9.1）</span>

考虑一个错误概率 $f = 0.15$ 的 binary symmetric channel。设输入 ensemble 为 $P_X : \{p_0 = 0.9, p_1 = 0.1\}$。假定我们观测到 $y = 1$。

<span style="color:#1e8449;">**[译注]**</span> **同一个观测，MAP 与 ML 会给出相反判决——先验不是装饰，它决定 §9.5 之后所有核算的起点**

用本节 Example 9.1 的数字点破：$Q$ 是 $f=0.15$ 的 BSC，先验 $P_X=\{0.9,0.1\}$，观测到 $y=1$。**ML 准则**只看似然 $Q(y\mid x)$：$0.85>0.15$，判 $x=1$。**MAP 准则**乘上先验：$P(x=1\mid y=1)=0.085/0.22=0.39<0.5$，判 $x=0$。同一份观测、同一条信道，两个准则给出相反答案——差别全在「先验偏置 $\log_2\frac{0.9}{0.1}\approx3.17$ bit 能否压过似然比 $\log_2\frac{0.85}{0.15}\approx2.50$ bit」。抽掉先验这一项，接下来所有以 $I(X;Y)$ 为枢纽的陈述都会失去定义域：capacity 是 $C=\max_{P_X}I(X;Y)$，**最大化就是对先验取**，没有 $P_X$ 连容量都写不出来。

工程含义（真实系统里这条会咬人）：turbo/LDPC 的 APP 解码器最小化的是 bit error rate，那是 MAP 家族；若误把 ML 当最优，在对称信道上恰好同序、看不出问题，一旦信道非对称（擦除、衰落、有记忆）判决就系统性偏移。

挂载：6.042J 的 Bayes 公式与全概率公式（后验 = 似然 × 先验 / 证据）；机器学习的「MAP = ML + 先验（+ 正则）」是同一件事的算法版本。

坐标：§9.4（原书 p.148–149，PDF p.160–161），式 (9.3)(9.4)(9.5)；页边「译本复算」已给出 $0.22$ 与 $0.3864$ 的算术。

```math
P(x = 1 \mid y = 1) = \frac{P(y = 1 \mid x = 1)P(x = 1)}{\sum_{x'} P(y \mid x')P(x')} = \frac{0.85 \times 0.1}{0.85 \times 0.1 + 0.15 \times 0.9} = \frac{0.085}{0.22} = 0.39. \qquad (9.5)
```

> <span style="color:#7f8c8d">译本复算：分母 $P(y = 1) = 0.85 \times 0.1 + 0.15 \times 0.9 = 0.085 + 0.135 = 0.22$；后验 $0.085/0.22 = 0.3864 \simeq 0.39$。注意这个数大于先验 $p_1 = 0.1$ 却仍远小于 $1/2$ —— 因为 $f = 0.15$ 虽小，先验却强烈偏向 0；这正是 §9.4 想让你养成的习惯：**看到输出只是把 belief 往哪边推一点，而不是直接判定输入**。</span>

---

<!-- ===== 译者注 ===== -->

#### <span style="color:#1e8449;">[译注] "信息"为什么不能当集合来数 —— Figure 8.2/8.3 的负面积，与第二编全部定理的唯一引擎（对应 p139–p148）</span>

**机制：抽掉哪一条，整个第二编就崩。**

本块里最容易被当成"记号琐事"跳过的一句，其实是全书的承重墙：$I(X; Y) \equiv H(X) - H(X \mid Y) \ge 0$（式 8.8）。为什么它重要？因为**信道容量**（第 10 章的 channel coding theorem：$R < C(Q)$ 时可任意可靠地传输）的说服力，全部来自「mutual information 是某种可以用一次传输"结算"的量，且它不会为负」这一条。抽掉 $I \ge 0$：capacity 的下界论证立刻失效 —— 你无法再说"接收符号平均而言没有带来负的信息"，也就无法把"可解码"与"信息量"挂上钩，第 11 章 Hamming code 的"每 bit 花多少冗余"的核算也跟着散架。也就是说，$I(X;Y) \ge 0$ 之于第二编，等于"能量守恒"之于力学：不是一条结论，是所有核算的记账规则。

**三种证明，同一个引擎。** 原书给了两条（p.139–140、p.143），加上 §8.4 的 8.9 解答构成第三条，但它们在数学上是同一件事：
- 式 (8.11)：$I(X;Y) = D_{\mathrm{KL}}(P(x,y) \,\|\, P(x)P(y))$，而 relative entropy 非负是 **Gibbs' inequality**（原书 p.44 有证明）。
- 式 (8.30)：直接对 $-\sum P \log \frac{P(x)P(y)}{P(x,y)}$ 用 **Jensen's inequality**（$\log$ 是凹函数）。
- cross-entropy 视角：$-\sum_{x,y} P(x,y)\log P(x)P(y) \ge -\sum P(x,y)\log P(x,y)$，即"用错误的联合分布去算平均码长，一定更长"。

三者的共同内核只有一句话：**$\log$ 的凹性**。这条你已经有的工具（6.041 里 Jensen 用来证 $E[X^2] \ge (E X)^2$；Strang 线代里 $\log\det$ 的凹性带来同样形状的不等式）在这里给出了信息论的"不可能性"半边。

**Venn 图为什么骗人（exercise 8.8 的真正内容）。** 原书说"图 8.1 很重要"，紧接着用一整页说明为什么把它画成圆是误导。机制很清楚：Venn 图的可加性以"集合的测度非负"为前提，而 $H$ 与 $I$ 的可加性只保证某些组合非负。取 exercise 8.8 的 $z = x + y \bmod 2$（$x, y$ 独立）：$I(X;Y) = 0$，但 $I(X; Y \mid Z) = 1$ bit —— 于是图里那块标为 $I(X;Y)$ 的区域必须是 $-1$ bit，等式才配平。这不是构造出来的怪例：**binary symmetric channel 本身就是这个结构**（输入 $X$、噪声 $Y$、输出 $Z$；输入与噪声独立，但一旦看到输出，未知输入与未知噪声就紧密相关）。所以"用集合理解 entropy"只在附加"面积可为负"的告诫后才成立（Yeung, 1991 的 I-measure 正是把这条补丁形式化）。

**落点（可点开）。** 式 8.1–8.12 全在 p.139；Gibbs 的原证明在 p.44（exercise 2.26 之后）；负面积的具体例子是 exercise 8.8（p.141）与其解答（p.143）；同一结构在第 9 章 §9.4 变成 Bayes 后验（式 9.4–9.5，p.148），在第 10 章变成 channel coding theorem 的 $C = \max_{P_X} I(X;Y)$。真实系统里的承重位置：LDPC / Turbo code 的迭代译码器就是在 **belief propagation** 里反复结算 $I(X;Y \mid Z)$ 型的量 —— 若 $I$ 可以为负，"置信度"就没有意义。作为对照的源码级落点：`zlib` 的 Huffman 表构造（`trees.c` 的 `build_tree()`）用的正是"error 越小越好"的同一种记账法，而 error 就是 relative entropy 的估计（Kraft 的等号在此被强制满足，见 exercise 6.22 与第 7 章的 complete code 讨论）。

**L4 你今天能做的一行验证。** 用 exercise 8.6 的表算 $\sum P \log \frac{P(x,y)}{P(x)P(y)}$，应得 $3/8$ bit（原书 p.147 给的 $I(X;Y)$），再用 Jensen 式 (8.30) 从另一侧复算一次 —— 两次都 $= 3/8$，而"Venn 面积"若按字面加减会得到 $0$。这就是那 1/8 与 3/8 之间差别的来源。

（本注中的"三种证明同源"与负面积机制是笔者对原文的整理，不是原书逐字内容；原书分散在 p.44、p.139–140、p.141–143 三处。）
