# MacKay《Information Theory, Inference, and Learning Algorithms》双语精译 · PDF p261–280

> **源书**：David J.C. MacKay, *Information Theory, Inference, and Learning Algorithms*, Cambridge University Press, 2003。
> **源文件**：`源料-教材/MacKay信息论/MacKay信息论_p261-280.pdf`（同书 p001–p260 的分片放在 `源料-教材/Cover信息论/` 下，目录名 `Cover信息论` 是历史误标，内容是 MacKay，**不是 Cover & Thomas**；自 p261 起分片目录名已改为 `MacKay信息论`）。
> **页码映射**：**书内页码 = PDF 页码 − 12**。本块在两端各验一次：PDF p261 页眉印 `249`、PDF p280 页眉印 `268`，两点吻合。本文件所有 `<!-- ===== pXXX ===== -->` 页标记一律用 **PDF 页码**；正文引用书内页码时写「书内 p.249，PDF p.261」双坐标。
> **本块实际覆盖（按 fitz 抽取的页眉逐页核实，未按章名猜测）**：
> - **PDF p261–p271 = 书内 p.249–259：第 17 章 Communication over Constrained Noiseless Channels 的后半章**。页眉依次为 `17.1` / `17 — ...` / `17.3` / `17 — ...` / `17.3` / `17 — ...` / `17.5` / `17 — ...` / `17.7` / `17 — ...` / `17.7`；PDF p272 页眉已换成 `18 Crosswords and Codebreaking`，故第 17 章在此结束。含 §17.1 三个受约束二元通道的例子（续）、§17.2 capacity 的定义、§17.3 消息计数、§17.4 回到模型通道、§17.5 实用通信方案、§17.6 变长符号时长、§17.7 Solutions。**本章开头（§17.1 第一段与 Example 17.1–17.3）在 PDF p260，属上一文件。**
> - **PDF p272–p280 = 书内 p.260–268：第 18 章 Crosswords and Codebreaking 的前半章**。含 §18.1 Crosswords（纵横字谜即受约束通道）、§18.2 Simple language models、§18.3 Units of information content、§18.4 A taste of Banburismus、§18.5 Exercises 的习题 18.3 开头。**习题 18.4 及以后、§18.6 Solutions 不在本块内。**
> <span style="color:#7f8c8d">术语约定：核心术语首现给 `English（中文）`，之后一律只用 English 原词——本块保留原词的是 constrained channel / runlength / runlength-limited / capacity / enumerative coding / arithmetic coding / lexicographic / Gray code / trellis / state diagram / connection matrix / principal eigenvalue / accumulator / crib / ban / deciban / exchangeability。习题用 `[exercise]` 标记、题干保留英文原文；原书用 `▷` 前缀标识「书后附解答」的习题，译文一并保留。公式行内 `$...$`，块级三反引号 math 围栏，编号写在公式末尾的 `\qquad (n.m)`。原书插图以 `[Figure N：它演示的是什么]` 保留；能由文字层复原的数值一律复原并附一条可复算校验，不能复原的刻度/箭头/真值表直接写「无法复原」。边注与图注用灰字 span，译注用绿色 `#1e8449`，原书自身的 Example 用 `#00838f`。</span>

<!-- ===== p261 ===== -->

<span style="color:#7f8c8d">书内 p.249（PDF p.261）｜ 17.1: Three examples of constrained binary channels</span>

这个模型的一个物理动机是磁盘驱动器：盘片的旋转速率并不被精确知道，于是「两个 1 组成的串」与「三个 1 组成的串」很难区分——它们分别表现为时长为 $2\tau$ 与 $3\tau$ 的定向磁化，而 $\tau$ 是一个比特经过磁头所需的时间（这个量本身就不准）。为了避免这种混淆、以及由此带来的收发双方 synchronization（同步）丢失，我们干脆禁止三个 1 组成的串和三个 0 组成的串。

上面这三个通道都是 runlength-limited channel（游程受限通道）的例子。规则约束的是连续 1 与连续 0 的个数的最小值与最大值。

| Channel | Runlength of 1s 最小 | 最大 | Runlength of 0s 最小 | 最大 |
|---|---|---|---|---|
| unconstrained | 1 | $\infty$ | 1 | $\infty$ |
| A | 1 | 1 | 1 | $\infty$ |
| B | 2 | $\infty$ | 2 | $\infty$ |
| C | 1 | 2 | 1 | 2 |

在 Channel A 中，0 的 runlength（游程）可以是任意长度，但 1 的游程被限制为一。在 Channel B 中，所有游程的长度都必须是二或更多。在 Channel C 中，所有游程的长度都必须是一或二。

无约束二元通道的 capacity（容量）是每信道使用一比特。这三个受约束通道的 capacity 是多少？[公平地说，我们还没有定义这类通道的「capacity」；此处请把 capacity 理解为「每次使用通道能可靠传送多少比特」。]

### Some codes for a constrained channel（受约束通道的一些码）

让我们先集中看 Channel A：0 的游程可以是任意长度，1 的游程被限制为一。我们希望尽可能高效地在这个通道上传送一个随机的二元文件。

<span style="color:#00838f;">**Code C1**</span>

| $s$ | $t$ |
|---|---|
| 0 | 00 |
| 1 | 10 |

一个简单的起点是 (2, 1) 码：把每个信源比特映射成两个发送比特，即 C1。它是一个 rate-1/2（码率二分之一）的码，并且遵守 Channel A 的约束，所以 Channel A 的 capacity 至少是 0.5。我们能做得更好吗？

C1 是冗余的：如果收到的两个比特中的第一个是零，我们就知道第二个比特也会是零。用一个省掉 C1 里那些冗余零的码，可以得到更小的平均发送长度。

<span style="color:#00838f;">**Code C2**</span>

| $s$ | $t$ |
|---|---|
| 0 | 0 |
| 1 | 10 |

C2 就是这样一个 variable-length code（变长码）。如果信源符号出现频率相等，那么每个信源比特对应的平均发送长度是

```math
L = \frac{1}{2}\,1 + \frac{1}{2}\,2 = \frac{3}{2}, \qquad (17.4)
```

于是平均通信速率是

```math
R = 2/3, \qquad (17.5)
```

而 Channel A 的 capacity 至少是 2/3。

我们能比 C2 做得更好吗？有两条路子可以论证信息率能提高到 $R = 2/3$ 以上。

第一条论证假定我们已经接受「熵是信息量的度量」。想法是：从码 C2 出发，**降低我们发送的 1 所占的比例**，就能缩短平均消息长度，而不会使消息的熵明显下降。

> <span style="color:#1e8449;">**[译注]** 这里「码率 2/3」离真正的 0.694 只差 4%，但差的那部分不是靠换更聪明的码表省出来的，而是靠**改变送入通道的信源统计**——这条区别是整章的分水岭。C2 的平均发送长度随信源密度线性增长（$L=1+f$），而信源每符号的信息量 $H_2(f)$ 在 $f=1/2$ 处取最大值 1，两者的比值就是信息率

```math
R(f) = \frac{H_2(f)}{1+f}, \qquad R(1/2) = \frac{1}{1.5} = 0.6667.
```

**消失测试**：抽掉「先稀疏化、再用不等频驱动变长码」这一步，只允许等频输入（$f=1/2$），本章所有码的天花板都退化成 C2 的 $0.6667$，与 $0.6942$ 之间那 $0.0275$ 比特/符号的缺口永远补不上——按每秒 $10^{9}$ 符号的磁盘算，就是白白丢掉 $2.75\times 10^{7}$ 比特/秒。方向感：$f$ 从 $0.5$ 减到 $0.38$，分母 $L$ 只降 8% 到 $1.38$，分子 $H_2$ 只降 4% 到 $0.958$，比值反而升 4% 到 $0.6942$——**分子降得慢、分母降得快**才赚。落点：本书 §17.3 的路径计数给出同一答案 $\log_2\gamma = 0.6942$，两条路子必须对上才算懂；第 6 章的 arithmetic code 正是稀疏化器的实现；6.042J 的 Counting 与 6.006 的 Dynamic Programming（$M_N$ 的递推）。</span>

<!-- ===== p262 ===== -->

<span style="color:#7f8c8d">书内 p.250（PDF p.262）｜ 17 — Communication over Constrained Noiseless Channels</span>

我们发送消息的熵来自我们送入 C2 的那条比特流。想象把一条 1 的频率为 $f$ 的比特流喂给 C2。[这样一条流可以从任意二元文件得到：把源文件送进一个 arithmetic code 的 decoder（解码器），而该 arithmetic code 是针对密度 $f$ 的二元串最优压缩的。] 达到的信息率 $R$ 是信源的熵 $H_2(f)$ 除以平均发送长度

```math
L(f) = (1 - f) + 2f = 1 + f. \qquad (17.6)
```

因此

```math
R(f) = \frac{H_2(f)}{L(f)} = \frac{H_2(f)}{1 + f}. \qquad (17.7)
```

原来的码 C2、不带 preprocessor（预处理器），对应 $f = 1/2$。如果我们把 $f$ 朝更小的方向扰动一点，令

```math
f = \frac{1}{2} + \delta, \qquad (17.8)
```

其中 $\delta$ 是一个很小的负数，会怎样？在 $f = 1/2$ 附近，分母 $L(f)$ 随 $\delta$ **线性**变化；相反，分子 $H_2(f)$ 对 $\delta$ 只有**二阶**依赖。

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**▷ Exercise 17.4.[1]**</span> Find, to order $\delta^2$, the Taylor expansion of $H_2(f)$ as a function of $\delta$.

> 中文话题：把二元熵 $H_2$ 在 $f = 1/2$ 处展开到二阶——一次项系数恰为 0（这是本页论证的全部技术支点），二次项系数是 $-2/\ln 2 \approx -2.885$。

到一阶为止，$R(f)$ 随 $\delta$ 减小而线性增大。所以**必然**可以通过减小 $f$ 来提高 $R$。

[Figure 17.1：上图为信源每符号的信息量 $H_2(f)$ 与每信源符号的平均发送长度 $1+f$ 随信源密度 $f$ 的变化；下图为每发送符号的信息量 $R(f) = H_2(f)/(1+f)$ 随 $f$ 的变化。文字层可复原的刻度：上图纵轴 0–2、横轴 0–1；下图纵轴 0–0.7、横轴 0–1。曲线的定性形状（$H_2$ 在 $f=1/2$ 取最大值 1、$1+f$ 为直线、$R$ 在 $f\simeq0.38$ 取峰值约 0.69）可由正文数值复算，但**曲线像素本身无法从文字层复原**。]

确实，$R$ 随 $f$ 减小而上升，并且在 $f \simeq 0.38$ 处取得最大值，约每个信道使用 0.69 比特。

通过这条论证，我们已经证明 Channel A 的 capacity 至少是 $\max_f R(f) = 0.69$。

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**▷ Exercise 17.5.[2, p.257]**</span> If a file containing a fraction $f = 0.5$ 1s is transmitted by C2, what fraction of the transmitted stream is 1s? What fraction of the transmitted bits is 1s if we drive code C2 with a sparse source of density $f = 0.38$?

> 中文话题：问的是**信源密度到信道密度**的换算——C2 里信源 1 变成 `10`（含一个 1）、信源 0 变成 `0`，故发送流中 1 的比例是 $f/(1+f)$；$f=0.5$ 时得 $1/3$，$f=0.38$ 时得 $0.2764$。

第二条、也是更根本的路子：数一数长度为 $N$ 的合法序列有多少个，记作 $S_N$。给每个合法序列一个名字，我们就能在 $N$ 个信道周期里传送 $\log S_N$ 比特。

> <span style="color:#1e8449;">**[译注]** 「$H_2$ 在 $f=1/2$ 处一阶平坦」这条事实决定了峰值位置，而不只是「$R$ 有个最大值」。把 $H_2(1/2+\delta)$ 展开：

```math
H_2\!\left(\tfrac{1}{2}+\delta\right) = 1 - \frac{2}{\ln 2}\,\delta^2 + O(\delta^4) = 1 - 2.885\,\delta^2 + O(\delta^4),
```

代进 (17.7) 并对 $f$ 数值求根 $dR/df = 0$，得 $f^{*} = 0.3771$、$R_{\max} = 0.6942$；把 $f = 0.38$ 直接代入则得 $H_2(0.38)/(1.38) = 0.9580/1.38 = 0.6942$，**与正文的 $f\simeq0.38$、$0.69$ 逐位吻合**。这条展开的用处是可判的：它说明峰值只能靠**数值**求，任何「对称性论证」都给不出 $f^{*}$ 偏离 $1/2$ 的方向，因为 $H_2$ 在 $1/2$ 处一阶导 $\log_2\frac{1-f}{f} = 0$、二阶导 $-2/\ln 2$，对称性在这里是**退化**的。**失效对象**：若某个受约束通道的符号代价不等（例如 0 与 1 的传输时长不同，见 §17.6），$L(f)$ 就不再是 $1+f$ 这条直线，此时「$f$ 一定要小于 $1/2$」会反转——峰值可能落在 $f>1/2$ 一侧。落点：本书 (2.9) 的二元熵、图 17.1、习题 17.4；6.042J 的 Taylor 展开；6.006 的一维求根（Bisection / Newton）。</span>

### 17.2 The capacity of a constrained noiseless channel（受约束无噪声通道的容量）

我们曾用输入与输出之间的 mutual information（互信息）来定义有噪通道的 capacity，随后却证明了这个数——也就是 capacity——与「在 $N$ 次使用中能被可靠传送的可区分消息数 $S(N)$」有这样一个关系：

```math
C = \lim_{N\to\infty} \frac{1}{N} \log S(N). \qquad (17.9)
```

对受约束无噪声通道，我们直接把这个恒等式**当作 capacity 的定义**。不过符号 $s$ 当年在构造有噪通道的码时（§9.6）跑遍的是消息编号 $s = 1, \ldots, S$，现在它要换一个新角色：给通道的**状态**贴标签；

<!-- ===== p263 ===== -->

<span style="color:#7f8c8d">书内 p.251（PDF p.263）｜ 17.3: Counting the number of possible messages</span>

[Figure 17.2：通道 A 的四种等价表示，四幅子图并列。(a) 状态图：两个圈标着 0 与 1，边 0→0、0→1、1→0，边上标着该转移发出的符号（0 或 1）。(b) trellis section：两个相继时刻 $s_n$、$s_{n+1}$ 各一列两个节点，结构同状态图。(c) trellis：把 (b) 沿时间串接成一条带状有向图。(d) connection matrix：2×2 的 0/1 矩阵。**边的标签与子图 (c) 的层数无法从文字层复原**（文字层只留下 `0 1 0 1` 之类的碎片与 ASCII 箭头）。]

所以在这一章里，我们把长度为 $N$ 的可区分消息数记作 $M_N$，并把 capacity 定义为：

```math
C = \lim_{N\to\infty} \frac{1}{N} \log M_N. \qquad (17.10)
```

一旦搞清了一个通道的 capacity，我们就会回头做「为这个通道造一个实用码」的任务。

### 17.3 Counting the number of possible messages（数一数可能有多少条消息）

先引入受约束通道的几种表示。在 state diagram（状态图）里，发送端的状态画成圆，圆里写着状态名。从一个状态到另一个状态的有向边表示发送端**允许**从第一个状态走到第二个状态，边上的标签表示做这次转移时发出的符号。图 17.2a 是通道 A 的状态图：它有两个状态 0 和 1；转移到状态 0 时发出一个 0，转移到状态 1 时发出一个 1；从状态 1 到状态 1 的转移不可能。

我们也可以把状态图表示成一个 trellis section（网格段）：它把两个相继时刻的两个状态画在两个相继的水平位置上（图 17.2b）。发送端在时刻 $n$ 的状态记作 $s_n$。所有可能的状态序列可以用一张 trellis（网格图）表示，见图 17.2c。一条合法序列对应 trellis 中的一条 path（路径），而合法序列的条数就是路径的条数。

[Figure 17.3：通道 B 与 C 的状态图、trellis section 与 connection matrix。B 有四个状态（按 §17.4 的等价关系与图注推断为 `00`、`0`、`1`、`11`，即「最近两个已发符号」），每个状态的可选出边数为 2、1、1、2；C 也有四个状态。**状态名与边标签在文字层里断裂成单字符行（`00`、`0`、`1`、`11` 与 `m`、`n` 碎片），子图结构无法可靠复原**；但两个 connection matrix 的数值可从文字层逐位恢复，见下方译注（已用特征值校验）。]

> <span style="color:#1e8449;">**[译注]** 把图 17.2d 与 17.3 的矩阵从碎片里还原，是这页唯一「必须算过才敢写」的地方，因为**文字层给出的矩阵与 §17.3 正文的定义在索引顺序上是反的**。正文说 $A_{ss'} = 1$ 表示「从 $s$ 到 $s'$ 有边」，按这个定义通道 A 的矩阵应是 $\begin{bmatrix}1 & 1\\ 1 & 0\end{bmatrix}$（状态 0 可发 0 或 1）；文字层实际印的是 $\begin{bmatrix}0 & 1\\ 1 & 1\end{bmatrix}$，只有读成**行 = 目标状态、列 = 源状态**（即 $c^{(n+1)}_{s'} = \sum_s A_{s's}\,c^{(n)}_s$，与 (17.19) 的下标顺序一致）才自洽。校验办法：取 $c^{(0)} = [0, 1]^{\mathsf T}$（图 17.5 的起始假设），递推得 $c^{(1)} = [1,1]$、$c^{(2)} = [1,2]$、$c^{(3)} = [2,3]$，求和得 $M_1, M_2, M_3 = 2, 3, 5$，与图 17.4、17.5a 印的数字逐个吻合。同批矩阵的 B、C 两版（同样按行 = 目标读）为

```math
A_B = \begin{bmatrix}1 & 0 & 1 & 0\\ 1 & 0 & 0 & 0\\ 0 & 0 & 0 & 1\\ 0 & 1 & 0 & 1\end{bmatrix},\qquad
A_C = \begin{bmatrix}0 & 0 & 1 & 0\\ 1 & 0 & 1 & 0\\ 0 & 1 & 0 & 1\\ 0 & 1 & 0 & 0\end{bmatrix},
```

两者最大特征值都等于 $\varphi = 1.618$（$A_B$ 的另两个特征值是 $e^{\pm \mathrm{i}\pi/3}$，$A_C$ 是 $-e^{\pm \mathrm{i}\pi/3}$），这正好解释下一节那句「三个 trellis 的 principal eigenvalue 相同」。**失效对象**：若按正文那句字面定义直接把 $A$ 当成 from-to 去用递推，第一个算就崩：$c^{(1)} = A[0,1]^{\mathsf T} = [1,0]^{\mathsf T}$，得 $M_1 = 1$ 而非 2，与图 17.5a 冲突。但要分清两件事：**容量本身不受这个方向影响**——两种读法互为转置，特征多项式同为 $\lambda^2-\lambda-1$，$\lambda_1 = \varphi$ 两边一样；错的只是「矩阵乘向量」那一侧。这条区分很实用：算 capacity 时可以随便转置，写生成器、做 DP 或核对计数时不行。落点：本书 §17.3 与式 (17.15)、表 C.4（书内 p.608 给出 A 与 B 的特征向量）；Strang 线代第 6 章的特征值与对角化、第 8 章正矩阵与 Perron 根。</span>

<!-- ===== p264 ===== -->

<span style="color:#7f8c8d">书内 p.252（PDF p.264）｜ 17 — Communication over Constrained Noiseless Channels</span>

[Figure 17.4：在通道 A 的 trellis 上数路径条数。图分三步（$M_1 = 2$、$M_2 = 3$、$M_3 = 5$），每步把 trellis 从左往右过一遍，节点旁的累积计数依次是 $(1,1) \to (2,1) \to (3,2)$。这三个小图的结构（两列节点 + 三条边）可从文字层的 ASCII 箭头与数字复原。]

[Figure 17.5：在通道 A、B、C 的 trellis 里数路径条数。三个子图各画了 $n = 1,\ldots,8$ 八段，顶端标出总数 $M_n$。图注给出起始假设：**第一个比特之前是 `00`**，于是通道 A 与 B 允许任意首字符，而通道 C 的首字符必须是 1。

能复原的是 $M_n$ 与通道 A 的逐节点计数（见下表，值与图 17.5a 逐个吻合）；B、C 的逐节点计数在文字层里断裂成 `- 1 1 1`、`2 2 1 3` 一类单字符行，且状态编号顺序不可知，故**只给总数，不给逐节点复原**。]

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| A：状态 0 的路径数 | 1 | 1 | 2 | 3 | 5 | 8 | 13 | 21 |
| A：状态 1 的路径数 | 1 | 2 | 3 | 5 | 8 | 13 | 21 | 34 |
| A：总数 $M_n$ | 2 | 3 | 5 | 8 | 13 | 21 | 34 | 55 |
| B：总数 $M_n$ | 2 | 3 | 5 | 8 | 13 | 21 | 34 | 55 |
| C：总数 $M_n$ | 1 | 2 | 3 | 5 | 8 | 13 | 21 | 34 |

> <span style="color:#1e8449;">**[译注]** 三个通道的 $M_1$ 是 $2, 2, 1$，这个差别不是排版噪声，而是**图注那句「第一个比特之前是 `00`」在 C 上生效的结果**，值得算一遍。C 的规则是「所有游程长度为一或二」，若假定串前已有两个 0，那么第一个比特**不能**是 0（否则出现 `000`，三个 0 的游程非法），只能是 1；而 A、B 两种规则下首字符都可以自由选（A 允许 $0$ 与 `1`；B 要求游程 $\ge 2$，前面已有的 `00` 恰好让紧跟的 0 合法，紧跟的 1 也能开一个新游程）。校验办法：把 C 的序列 $1, 2, 3, 5, 8, 13, 21, 34$ 与 A 的序列 $2, 3, 5, 8, 13, 21, 34, 55$ 对齐，可见 **C 的 $M_n$ 恰好等于 A 的 $M_{n-1}$**（$34 = 34$、$21 = 21$、$13 = 13$ 逐个成立），也就是整条序列左移一格。**失效对象**：若忽略这条边界假设、把 C 的 $M_1$ 也写成 2，则 $M_8$ 会算成 55，与图 17.5c 印的 34 冲突；更要紧的是「C 与 A 等价」这个结论会差一个因子——等价性只能成立到**相差一个初始条件**，这正是习题 17.7 解答里那句「只有假定 A 的首字符必须是 0，两通道才严格等价」的来源。落点：本书图 17.5 图注、习题 17.7 及其解答（书内 p.257）；6.042J 的 Recurrences（同一条递推、不同初值）；6.006 的 Dynamic Programming（初值是 DP 表的第 0 行）。</span>

<!-- ===== p265 ===== -->

<span style="color:#7f8c8d">书内 p.253（PDF p.265）｜ 17.3: Counting the number of possible messages</span>

[Figure 17.6：在通道 A 的 trellis 里数路径条数的完整数据表。表头为 $n$、$M_n$、$M_n/M_{n-1}$、$\log_2 M_n$、$\frac{1}{n}\log_2 M_n$，全部数值可从文字层完整复原，见下表。]

| $n$ | $M_n$ | $M_n/M_{n-1}$ | $\log_2 M_n$ | $\frac{1}{n}\log_2 M_n$ |
|---|---|---|---|---|
| 1 | 2 | 1.0 | 1.00 | 2 |
| 2 | 3 | 1.500 | 1.6 | 0.79 |
| 3 | 5 | 1.667 | 2.3 | 0.77 |
| 4 | 8 | 1.600 | 3.0 | 0.75 |
| 5 | 13 | 1.625 | 3.7 | 0.74 |
| 6 | 21 | 1.615 | 4.4 | 0.73 |
| 7 | 34 | 1.619 | 5.1 | 0.73 |
| 8 | 55 | 1.618 | 5.8 | 0.72 |
| 9 | 89 | 1.618 | 6.5 | 0.72 |
| 10 | 144 | 1.618 | 7.2 | 0.72 |
| 11 | 233 | 1.618 | 7.9 | 0.71 |
| 12 | 377 | 1.618 | 8.6 | 0.71 |
| 100 | $9\times10^{20}$ | 1.618 | 69.7 | 0.70 |
| 200 | $7\times10^{41}$ | 1.618 | 139.1 | 0.70 |
| 300 | $6\times10^{62}$ | 1.618 | 208.5 | 0.70 |
| 400 | $5\times10^{83}$ | 1.618 | 277.9 | 0.69 |

> <span style="color:#1e8449;">**[译注]** 表 17.6 最后两列是同一条极限的两种收敛速度，值得单独看——**「$\lambda_1$ 决定容量」与「容量在第几项才看得出来」是两件事**。$\frac{1}{n}\log_2 M_n$ 从 $n=1$ 的 $2.00$ 掉到 $n=400$ 的 $0.69$，逼近速度是 $O(1/n)$：由 $M_n = F_{n+2} \approx \gamma^{n+2}/\sqrt{5}$ 得

```math
\frac{1}{n}\log_2 M_n = \log_2\gamma + \frac{2\log_2\gamma - \tfrac{1}{2}\log_2 5}{n} + O\!\left(\frac{1}{n^2}\right) = 0.6942 + \frac{0.228}{n},
```

代入 $n=400$ 得 $0.6947$，四舍五入印成 $0.69$ ✓；代入 $n=100$ 得 $0.6965$，印成 $0.70$ ✓；$n=10$ 得 $0.717$，印成 $0.72$ ✓。**失效对象**：若以为 $n=10$ 的 $0.72$ 就是容量，会高估 $0.026$ 比特，而这个偏差**不随 $n$ 指数消失**，只以 $1/n$ 衰减——$n = 10^{6}$ 时才降到 $0.6942 + 2.3\times10^{-7}$。这就是「容量是 $N\to\infty$ 的极限、不是任何有限 $N$ 的码率」的定量版本：任何定长块码只能取到 $\lfloor\log_2 M_N\rfloor/N$，$N = 16$ 时是 $0.625$，比 $0.694$ 低 10%（见 §17.5 与习题 17.8）。落点：本书表 17.6、§17.5、习题 17.8 的解答；6.042J 的 Asymptotics（$O(1/n)$ 展开）；6.006 的 Amortized analysis（同类「加常数修正项」的分析）。</span>

合法序列的条数就是路径的条数。为了数清穿过 trellis 的路径有多少条，我们可以**忽略边上的标签**，用一个 connection matrix（连接矩阵）$A$ 概括整段 trellis section：若从状态 $s$ 到 $s'$ 有一条边，则 $A_{ss'} = 1$，否则 $A_{ss'} = 0$（图 17.2d）。图 17.3 给出了通道 B 与 C 的状态图、trellis section 与连接矩阵。

让我们用 trellis 上的 message passing（消息传递）来数通道 A 的路径条数。图 17.4 画出了这个计数过程的前几步，图 17.5a 画出了走 $n$ 步之后终止于各状态的路径数（$n = 1,\ldots,8$）。长度为 $n$ 的路径总数 $M_n$ 标在图的上方。我们认出 $M_n$ 正是 Fibonacci series（斐波那契数列）。

> <span style="color:#1e8449;">**[译注]** 「$M_n$ 就是 Fibonacci」这句话要能被**算**出来才算理解，否则只是把两个名字并排放着。A 的递推是 $c^{(n+1)} = A c^{(n)}$，而 $A = \begin{bmatrix}0 & 1\\ 1 & 1\end{bmatrix}$ 的特征多项式是 $\lambda^2 - \lambda - 1$，于是 $M_n = M_{n-1} + M_{n-2}$ 而 $M_1 = 2$、$M_2 = 3$——**初值从 $2,3$ 起步而不是 $1,1$，所以 $M_n = F_{n+2}$**。逐项核对：$F_3 = 2$、$F_4 = 3$、$F_5 = 5$、$F_{10} = 55$ ✓，与图 17.5a 的 $2,3,5,8,13,21,34,55$ 一格不差。**这条下标位移是可反驳的**：若误记成 $M_n = F_n$，则 $M_8$ 会是 21 而不是 55，容量会被估成 $\log_2 21^{1/8} = 0.549$ 比特（真值 $0.694$），误差一路传到下一节的 $C = \log_2\gamma$。**失效对象**：抽掉「初始条件 $M_1 = 2$（两种首字符都合法）」这条、改成「首字符必须是 0」，序列退化成 $1,2,3,5,8,\ldots$，即 $M_n = F_{n+1}$——同一条 trellis、同一个 $\lambda_1$，所有 $M_n$ 都差一个因子 $\varphi$，**capacity 不变而首个分辨单元少了一半**。落点：本书 §17.3、表 17.6、习题 17.6；6.042J 的 Recurrences（特征方程法）与 Generating functions；6.006 的 Dynamic Programming。</span>

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**▷ Exercise 17.6.[1]**</span> Show that the ratio of successive terms in the Fibonacci series tends to the golden ratio,

```math
\gamma \equiv \frac{1 + \sqrt{5}}{2} = 1.618. \qquad (17.11)
```

> 中文话题：证明 Fibonacci 相邻两项之比的极限是 golden ratio——把比值的极限设成 $x$，得 $x = 1 + 1/x$，即 $x^2 = x + 1$，正根就是 $\gamma$。

于是，在相差一个常数因子的意义下，$M_N$ 随 $N\to\infty$ 按 $M_N \sim \gamma^N$ 增长，所以通道 A 的 capacity 是

```math
C = \lim \frac{1}{N}\log_2\left(\text{constant} \cdot \gamma^N\right) = \log_2 \gamma = \log_2 1.618 = 0.694. \qquad (17.12)
```

怎么描述我们刚才做的事？路径计数构成一个向量 $c^{(n)}$，我们可以用下式从 $c^{(n)}$ 得到 $c^{(n+1)}$：

```math
c^{(n+1)} = A\,c^{(n)}. \qquad (17.13)
```

于是

```math
c^{(N)} = A^{N} c^{(0)}, \qquad (17.14)
```

其中 $c^{(0)}$ 是任何符号被发送之前的那个状态计数。在图 17.5 里我们取 $c^{(0)} = [0, 1]^{\mathsf T}$，也就是说开头两个符号都是允许的。路径总数是 $M_n = \sum_s c^{(n)}_s = c^{(n)} \cdot \mathbf{1}$。在极限下，$c^{(N)}$ 由 $A$ 的 principal right-eigenvector（主右特征向量）主导：

```math
c^{(N)} \to \text{constant} \cdot \lambda_1^{N} e^{(R)}. \qquad (17.15)
```

<!-- ===== p266 ===== -->

<span style="color:#7f8c8d">书内 p.254（PDF p.266）｜ 17 — Communication over Constrained Noiseless Channels</span>

这里 $\lambda_1$ 是 $A$ 的 principal eigenvalue（主特征值）。所以，要找出任何受约束通道的 capacity，我们只需要求出它连接矩阵的主特征值 $\lambda_1$。然后

```math
C = \log_2 \lambda_1. \qquad (17.16)
```

### 17.4 Back to our model channels（回到我们的模型通道）

把图 17.5a 与图 17.5b、17.5c 对比，看起来通道 B 与 C 的 capacity 与通道 A 相同。三个 trellis 的 principal eigenvalue 确实相同（通道 A 与 B 的特征向量印在表 C.4 底部，书内 p.608）。而且这些通道之间有着密切的联系。

[Figure 17.7：一个 accumulator（累加器）与一个 differentiator（差分器）的框图。累加器：输入 $s$ 与反馈量 $z_0$ 相加，经一拍延迟得 $z_1$，输出 $t$；差分器结构对称。**框图里的连线方向与反馈点位置在文字层里只剩 `z0`、`z1`、`⊕`、`s`、`t` 碎片与 ASCII 箭头，无法复原成可靠的信号流图**，故此处只保留其数学定义 (17.17)、(17.18)，图本身按原文标注。]

### Equivalence of channels A and B（通道 A 与 B 的等价）

如果我们取通道 A 的任意合法串 $s$，把它送进一个 accumulator（累加器），得到 $t$：

```math
t_1 = s_1, \qquad t_n = t_{n-1} + s_n \bmod 2 \quad \text{for} \quad n \ge 2, \qquad (17.17)
```

那么得到的串是通道 B 的合法串，因为 $s$ 里没有 `11`，所以 $t$ 里没有孤立的数字。accumulator 是一个可逆算子，所以反过来，通道 B 的任意合法串 $t$ 也能通过二元 differentiator（差分器）

```math
s_1 = t_1, \qquad s_n = t_n - t_{n-1} \bmod 2 \quad \text{for} \quad n \ge 2 \qquad (17.18)
```

映回通道 A 的合法串 $s$。由于在模 2 算术里 $+$ 与 $-$ 等价，differentiator 同时也是一个 blurrer（模糊器），把信源流与滤波器 $(1, 1)$ 做卷积。

通道 C 也与通道 A、B 有着密切的联系。

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**▷ Exercise 17.7.[1, p.257]**</span> What is the relationship of channel C to channels A and B?

> 中文话题：问 C 与 A、B 的等价关系——答案是把 A 的合法串先取反（1↔0）再过 accumulator；边界处需约定首字符，否则只差一个「前面垫 0」的假设。

> <span style="color:#1e8449;">**[译注]** 「累加器把 A 的串映成 B 的串」这句话的证明只有一行代数，但它省掉的算力是本章最实在的一笔：**通道 B 的 $4\times4$ 特征问题不必再解第二遍**。机制是：$s$ 中禁止 `11` ⇒ $s$ 的 1 位置互不相邻 ⇒ $t_n = t_{n-1} + s_n$ 在 $s_n = 1$ 时翻转、在 $s_n = 0$ 时保持 ⇒ $t$ 每次翻转之间至少隔一拍 ⇒ $t$ 中既无孤立 1 也无孤立 0，正是 B 的规则（runlength $\ge 2$）。验一遍最长的合法串：$s = 10010 \Rightarrow t = 1,1,1,0,0$（$t_1 = 1$，$t_2 = 1+0 = 1$，$t_3 = 1+0 = 1$，$t_4 = 1+1 = 0$，$t_5 = 0+0 = 0$）得 `11100`，游程长度 3 与 2 ✓ 合法。**失效对象**：若把 accumulator 换成「延迟相加后不取模」（普通整数累加），逆映射不再唯一，$t$ 会随 $N$ 位数增长而溢出，且 B 的合法串装不下——可逆性正是 mod 2 给的，去掉它这条等价就塌成单向的「A 的码可以当 B 的码用」，容量关系无从谈起。**方向感**：这条等价把 B、C 的容量判定变成一次查表（同为 $\log_2\varphi = 0.6942$），而不必再解两次特征方程；工程上它解释了磁盘为什么常用 precoder（预编码器，即这里的累加器）——先把 runlength-limited 的码流「积分」成无约束流再判决。落点：本书 §17.4、(17.17)、(17.18)、习题 17.7 的解答（书内 p.257）；CSAPP 第 3 章的移位/XOR 状态机与有限状态机的等价；6.042J 的 Modular arithmetic。</span>

### 17.5 Practical communication over constrained channels（在受约束通道上做实用通信）

好，实践中到底怎么做？既然三个通道等价，我们就集中看通道 A。

### Fixed-length solutions（定长方案）

我们从**显式枚举**的码开始。下表这个码达到 $3/5 = 0.6$ 的码率。

<span style="color:#00838f;">**Table 17.8**（通道 A 的一个 runlength-limited 码）</span>

| $s$ | $c(s)$ |
|---|---|
| 1 | 00000 |
| 2 | 10000 |
| 3 | 01000 |
| 4 | 00100 |
| 5 | 00010 |
| 6 | 10100 |
| 7 | 01010 |
| 8 | 10010 |

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**▷ Exercise 17.8.[1, p.257]**</span> Similarly, enumerate all strings of length 8 that end in the zero state. (There are 34 of them.) Hence show that we can map 5 bits (32 source strings) to 8 transmitted bits and achieve rate 5/8 = 0.625. What rate can be achieved by mapping an integer number of source bits to $N = 16$ transmitted bits?

> 中文话题：数长度为 8、终止于状态 0 的合法串有 34 条，从中取 32 条即可压进 5 个信源比特（rate $5/8 = 0.625$）；再问 $N=16$ 时能装几比特——答案是 10 比特（rate 仍 0.625），这一问暴露了定长码的离散化损失。

<!-- ===== p267 ===== -->

<span style="color:#7f8c8d">书内 p.255（PDF p.267）｜ 17.5: Practical communication over constrained channels</span>

### Optimal variable-length solution（最优变长方案）

在受约束通道上传送信息的最优方式，是找出 trellis 上每一点的最优转移概率 $Q_{s'|s}$，并按这些概率做转移。

讨论通道 A 时我们已经看到：密度 $f = 0.38$ 的稀疏信源驱动码 C2，就能达到 capacity。而我们知道怎么做 sparsifier（稀疏化器，见第 6 章）：设计一个对稀疏信源最优压缩的 arithmetic code，那么它对应的 decoder 就给出一个从稠密（也就是随机二元）串到稀疏串的最优映射。

求最优概率这件事留作习题。

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 17.9.[3]**</span> Show that the optimal transition probabilities $Q$ can be found as follows. Find the principal right- and left-eigenvectors of $A$, that is the solutions of $Ae^{(R)} = \lambda e^{(R)}$ and $e^{(L)\mathsf T}A = \lambda e^{(L)\mathsf T}$ with largest eigenvalue $\lambda$. Then construct a matrix $Q$ whose invariant distribution is proportional to $e^{(R)}_i e^{(L)}_i$, namely

```math
Q_{s'|s} = \frac{e^{(L)}_{s'} A_{s's}}{\lambda\, e^{(L)}_{s}}. \qquad (17.19)
```

> 中文话题：给出「最优转移概率」的构造公式——用连接矩阵的主左、主右特征向量拼出 $Q$，其不变分布正比于 $e^{(R)}_i e^{(L)}_i$，这个分布恰好让每步熵达到 $\log_2\lambda$。
>
> [Hint: exercise 16.2 (p.245) might give helpful cross-fertilisation here.]

> 提示的中文：习题 16.2（书内 p.245）可能在这里提供有用的「交叉施肥」——那道题正是用前向/后向消息按比例做**均匀随机游走**，与这里用左右特征向量定转移概率是同一件事。

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**▷ Exercise 17.10.[3, p.258]**</span> Show that when sequences are generated using the optimal transition probability matrix (17.19), the entropy of the resulting sequence is asymptotically $\log_2 \lambda$ per symbol. [Hint: consider the conditional entropy of just one symbol given the previous one, assuming the previous one's distribution is the invariant distribution.]

> 中文话题：证明按 (17.19) 生成的序列每符号熵趋于 $\log_2\lambda$——只需算一阶条件熵 $H(S_t\mid S_{t-1})$，在不变分布下 $e^{(L)}$ 项全部相消，只剩 $\log\lambda$。

> <span style="color:#1e8449;">**[译注]** (17.19) 看着像「凭空掉下来的特征向量组合」，其实它是**习题 16.2 的同一个技巧换了住址**，认出来能省掉一次重新推导。习题 16.2 要对 trellis 做**均匀**随机游走，办法是让每个岔口的概率正比于下游的路径条数（后向消息）；这里要对 trellis 做**熵最大化**的随机游走，办法是让转移概率正比于 $e^{(L)}_{s'}A_{s's}$——$e^{(L)}$ 就是左那侧的势函数，作用与后向消息完全相同。检验不变分布：设 $P(s)\propto e^{(R)}_s e^{(L)}_s$，则

```math
\sum_s P(s)Q_{s'|s} = \frac{1}{Z}\sum_s e^{(R)}_s e^{(L)}_s\cdot\frac{e^{(L)}_{s'}A_{s's}}{\lambda e^{(L)}_s} = \frac{e^{(L)}_{s'}}{Z\lambda}\sum_s A_{s's}e^{(R)}_s = \frac{e^{(L)}_{s'} e^{(R)}_{s'}}{Z} = P(s'),
```

第三个等号用了 $Ae^{(R)} = \lambda e^{(R)}$，即 $\sum_s A_{s's}e^{(R)}_s = \lambda e^{(R)}_{s'}$（注意 (17.19) 的 $A$ 下标顺序是 to-from）。**失效对象**：若省掉 $e^{(L)}$ 那一项、只按 $e^{(R)}$ 定概率（最常见的错，因为右特征向量看起来更「自然」），不变分布就不再是 $\propto e^{(R)}_s e^{(L)}_s$，习题 17.10 的熵会算得**小于** $\log_2\lambda$；模拟时你会看到路径在 trellis 上偏向某些状态，长串统计明显偏离 $\varphi$ 的等比增长。落点：本书习题 16.2 与 §16.6 的解答、习题 17.10 的解答（书内 p.258）、表 C.4（特征向量数值）；Strang 线代第 6 章（左/右特征向量与相似对角化）、第 8 章（Perron–Frobenius 保证 $e^{(R)} \gt 0$）。</span>

实践中我们多半会用有限精度近似这个最优变长方案。有人可能不喜欢变长方案，因为它使**实际**编码长度在具体情形下不可预测。某些应用里我们希望有保证：一个 $N$ 比特的信源文件，编码后的长度一定短于某个给定值，比如 $N/(C+\epsilon)$。举例来说，如果所有 512 字节的块都已知占用同样多的磁盘面积，磁盘驱动器就好控制得多。对某些受约束通道，我们可以对变长编码做一个简单修改，给出这种保证：找两个码、两个把二元串映成变长编码的映射，它们具有这样的性质——对任何信源串 $x$，若 $x$ 在第一个码下的编码短于平均，则它在第二个码下的编码长于平均，反之亦然。于是要发送串 $x$ 时，我们用两个码把整条串都编一遍，发送较短的那一个，并在前面加上一个适当编码的比特，说明用的是哪个码。

[Figure 17.9：1 的最大 runlength 分别为 2 与 3 的两个通道的状态图与连接矩阵。**状态图与边标签无法从文字层复原**（只剩 `0 1`、`1 1 1` 之类的碎片），但两个连接矩阵的数值可恢复，见下方译注。]

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**▷ Exercise 17.11.[3C, p.258]**</span> How many valid sequences of length 8 starting with a 0 are there for the run-length-limited channels shown in figure 17.9? What are the capacities of these channels? Using a computer, find the matrices $Q$ for generating a random path through the trellises of the channel A, and the two run-length-limited channels shown in figure 17.9.

> 中文话题：数图 17.9 那两个通道里「以 0 开头、长度 8」的合法串条数，并求各自容量；再用计算机按 (17.19) 求出三个通道的 $Q$ 矩阵。

> <span style="color:#1e8449;">**[译注]** 图 17.9 的两个矩阵是本章唯一能**一行代码验完**的结论，值得当成「特征值决定容量」的实测样本。按文字层复原（行 = 目标状态、列 = 源状态；若状态编号换了顺序只是相似变换 $P^{\mathsf T}AP$，特征值不变）：

```math
A_{\max 2} = \begin{bmatrix}0 & 1 & 0\\ 0 & 0 & 1\\ 1 & 1 & 1\end{bmatrix},\qquad
A_{\max 3} = \begin{bmatrix}0 & 1 & 0 & 0\\ 0 & 0 & 1 & 0\\ 0 & 0 & 0 & 1\\ 1 & 1 & 1 & 1\end{bmatrix},
```

两者的特征多项式分别是 $\lambda^3 - \lambda^2 - \lambda - 1$ 与 $\lambda^4 - \lambda^3 - \lambda^2 - \lambda - 1$，故 $\lambda_1$ 是 tribonacci 常数 $1.8393$ 与其四阶版本 $1.9276$，容量

```math
\log_2 1.8393 = 0.8792,\qquad \log_2 1.9276 = 0.9468,
```

与 §17.7 解答 17.11 印的 $0.879$、$0.947$ 逐位吻合 ✓。**失效对象**：若把 1 的最大 runlength 从 2 放宽到无上限，$\lambda_1$ 从 $1.8393$ 跳到 $2$、容量从 $0.879$ 跳到 $1$——多允许一个 1 的长度，容量只涨 $0.121$ 比特；再往上加，收益按 $2^{-L}$ 指数衰减（与习题 17.12 的 $\beta \simeq 1 - 2^{-(L+2)}/\ln 2$ 对得上：$L=2$ 时 $1 - 2^{-4}/0.6931 = 0.9098$）。**这个衰减率是可反驳的**：若有人以为加长 runlength 上限能线性提升容量，$L$ 从 2 到 9 会预期涨 $7/2$ 倍，实际只从 $0.879$ 涨到 $0.999$（涨 14%）。落点：本书 §17.6、习题 17.11、习题 17.12 及其解答（书内 p.258–259）；Strang 线代第 6 章的 companion matrix 与特征多项式；6.006 的 Dynamic Programming（$M_n$ 的 $L$ 阶递推）。</span>

<!-- ===== p268 ===== -->

<span style="color:#7f8c8d">书内 p.256（PDF p.268）｜ 17 — Communication over Constrained Noiseless Channels</span>

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**▷ Exercise 17.12.[3, p.258]**</span> Consider the run-length-limited channel in which any length of run of 0s is permitted, and the maximum run length of 1s is a large number $L$ such as nine or ninety. Estimate the capacity of this channel. (Give the first two terms in a series expansion involving $L$.) What, roughly, is the form of the optimal matrix $Q$ for generating a random path through the trellis of this channel? Focus on the values of the elements $Q_{1|0}$, the probability of generating a 1 given a preceding 0, and $Q_{L|L-1}$, the probability of generating a 1 given a preceding run of $L-1$ 1s. Check your answer by explicit computation for the channel in which the maximum runlength of 1s is nine.

> 中文话题：把 1 的最大 runlength 放宽到很大的 $L$，求容量关于 $L$ 的展开（前两项）；再猜最优 $Q$ 的形状——关键是 $Q_{1|0}$ 略大于 $1/2$、而 $Q_{L|L-1}$ 要明显小于 $1/2$，因为「已连发 $L-1$ 个 1」时再发 1 就撞墙。

### 17.6 Variable symbol durations（符号时长可变）

我们还可以给「在受约束通道上通信」再加一层花样：假定我们发送的各个符号**时长不同**，而目标是单位时间内传送尽可能多的信息。这类通道分两种口味：unconstrained（无约束）与 constrained（受约束）。

### Unconstrained channels with variable symbol durations（符号时长可变的无约束通道）

我们在习题 6.18（书内 p.125）里遇到过符号时长可变的无约束无噪通道。把那道题做掉，这个题目就做完了。任务是：给定各符号的时长，确定它们的最优使用频率。

这个任务与「设计最优 symbol code」（第 4 章）之间有一个漂亮的类比。当我们为一个概率不等（$p_i$）的信源造二元 symbol code 时，最优消息长度是 $l^{*}_i = \log_2 1/p_i$，于是

```math
p_i = 2^{-l^{*}_i}. \qquad (17.20)
```

类似地，当我们有一个符号时长为 $l_i$（以某种时间单位计）的通道时，这些符号的最优使用概率是

```math
p^{*}_i = 2^{-\beta l_i}, \qquad (17.21)
```

其中 $\beta$ 是该通道的 capacity，单位是 bits per unit time（每时间单位的比特数）。

### Constrained channels with variable symbol durations（符号时长可变的受约束通道）

一旦掌握了本章前面的题目，你应该能自己想出如何定义并求出这类——最棘手的——受约束通道的 capacity。

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 17.13.[3]**</span> A classic example of a constrained channel with variable symbol durations is the 'Morse' channel, whose symbols are the dot $\mathrm{d}$, the dash $\mathrm{D}$, the short space (used between letters in morse code) $\mathrm{s}$, and the long space (used between words) $\mathrm{S}$; the constraints are that spaces may only be followed by dots and dashes. Find the capacity of this channel in bits per unit time assuming (a) that all four symbols have equal durations; or (b) that the symbol durations are 2, 4, 3 and 6 time units respectively.

> 中文话题：把 Morse 码当成「符号时长可变 + 空格后必须跟点或划」的受约束通道，在 (a) 四符号等时长、(b) 时长分别为 2、4、3、6 两种情形下求每时间单位的容量。

> <span style="color:#1e8449;">**[译注]** (17.21) 与 (17.20) 是**同一条等式换了变量名**，但两者的约束方向相反，这一层不说清，很容易把 $\beta$ 当成某个待定常数。在 symbol code 里，$l^{*}_i$ 是**被优化出来的**（受 Kraft 不等式 $\sum_i 2^{-l_i}\le 1$ 约束），$p_i$ 是给定的；在变时长通道里，$l_i$ 是**给定的**（硬件决定），$p^{*}_i$ 是被优化出来的，而约束换成通道的转移结构（受约束时是 $A$ 的特征问题，无约束时是 $\sum_i 2^{-\beta l_i} = 1$ 这个隐式方程）。于是 (17.21) 里的 $\beta$ 不是自由参数，**它就是容量本身**：把 $p^{*}_i$ 代回去算每单位时间的信息量，得

```math
\frac{H}{\bar l} = \frac{-\sum_i p^{*}_i\log_2 p^{*}_i}{\sum_i p^{*}_i l_i} = \frac{\beta\sum_i p^{*}_i l_i}{\sum_i p^{*}_i l_i} = \beta,
```

分子里每项都是 $\beta l_i$，与分母的 $\bar l$ 正好相消——**这一步相消是整条类比的全部内容**。**失效对象**：若符号时长不等却按等时长处理（把 $\beta$ 直接写成 $\log_2\lambda$），算出的容量会偏高；Morse 通道 (b) 一问里点、划、短空、长空的时长是 $2, 4, 3, 6$，等时长近似抹掉了「短空比点还长」这个事实，答案会偏出十几个百分点。落点：本书第 4 章的 Kraft 不等式与 (4.12)、习题 6.18（书内 p.125）、习题 17.13；6.042J 的 Optimization 与约束极值（$\sum 2^{-\beta l_i} = 1$ 就是一个等式约束的极值条件）。</span>

<!-- ===== p269 ===== -->

<span style="color:#7f8c8d">书内 p.257（PDF p.269）｜ 17.7: Solutions</span>

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 17.14.[4]**</span> How well-designed is Morse code for English (with, say, the probability distribution of figure 2.1)?

> 中文话题：用第 2 章图 2.1 的英文字母分布评价 Morse 码的设计好坏——本质是问时长分配是否接近 $p_i \propto 2^{-\beta l_i}$，即常见字母是否真拿到了短码。

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 17.15.[3C]**</span> How difficult is it to get DNA into a narrow tube? To an information theorist, the entropy associated with a constrained channel reveals how much information can be conveyed over it. In statistical physics, the same calculations are done for a different reason: to predict the thermodynamics of polymers, for example.

> 中文话题：把「DNA 挤进窄管」翻译成一个受约束通道的容量问题——管壁把一维随机游走限制在宽度 $L$ 内，熵的减少量换成自由能，就是把它推进管里需要的力。

作为玩具例子，考虑一个长度 $N$ 的聚合物，它可以待在宽度为 $L$ 的约束管里，也可以在管外无约束的开阔处。在开阔处，聚合物从一维随机游走的集合里随机取一个状态，譬如说每步有 3 个可能方向。这个游走的熵是每步 $\log 3$，总共 $N\log 3$。[聚合物的自由能定义为 $-kT$ 乘以这个量，其中 $T$ 是温度。] 在管子里，聚合物的一维游走同样有 3 个方向，除非撞上管壁，所以连接矩阵是（例如 $L = 10$ 时）

```math
A_{\text{tube}} = \begin{bmatrix}1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0\\ 1 & 1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0\\ 0 & 1 & 1 & 1 & 0 & 0 & 0 & 0 & 0 & 0\\ 0 & 0 & 1 & 1 & 1 & 0 & 0 & 0 & 0 & 0\\ 0 & 0 & 0 & 1 & 1 & 1 & 0 & 0 & 0 & 0\\ 0 & 0 & 0 & 0 & 1 & 1 & 1 & 0 & 0 & 0\\ 0 & 0 & 0 & 0 & 0 & 1 & 1 & 1 & 0 & 0\\ 0 & 0 & 0 & 0 & 0 & 0 & 1 & 1 & 1 & 0\\ 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 1 & 1\\ 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 1\end{bmatrix}.
```

[Figure 17.10：DNA 被挤在窄管里的模型。管子把 DNA 的一维游走限制在宽度 $L$ 内；管外游走有更大的熵，所以 DNA 有从管里跑出去的趋势。文字层里这幅图只剩图注与一根竖直的管状线，**箭头与分子形状无法复原**。]

现在，这个聚合物的熵是多少？聚合物进入管内造成的熵变是多少？如有可能，给出作为 $L$ 的函数的表达式。用计算机求某个具体 $L$（例如 20）下游走的熵，并画出聚合物在管内横向位置的概率密度。

注意两个通道——一个受约束、一个无约束——capacity 之差，正比于把 DNA 拉进管里所需的力。

> <span style="color:#1e8449;">**[译注]** 这个 $10\times10$ 矩阵的谱可以用**一行公式**写出来，值得当场验，因为它是本章唯一「物理量直接等于对数」的算例。它是三对角矩阵：对角全 1、次对角全 1（两端各缺一项，这正是「管壁挡住」的边界条件）；这类矩阵的特征值是

```math
\lambda_k = 1 + 2\cos\frac{k\pi}{L+1},\qquad k = 1,\ldots,L,
```

最大者 $\lambda_1 = 1 + 2\cos\frac{\pi}{11} = 2.918986$，于是管内熵是 $\log_2 2.918986 = 1.5455$ 比特/步；管外是 $\log_2 3 = 1.5850$，**每步差 $0.0395$ 比特**。$L = 20$ 时 $\lambda_1 = 2.977662$、熵 $1.5742$，每步只差 $0.0108$——**管加宽一倍，熵亏欠掉到约四分之一**（$0.0395/0.0108 \approx 3.7$，方向上符合 $\lambda_1 \approx 3 - (\pi/(L+1))^2$ 的 $L^{-2}$ 律：$L=10$ 时 $3 - 0.0816 = 2.918$ ✓）。**失效对象**：若把边界条件写成周期的（首尾也连上 1），特征值变成 $1 + 2\cos(2\pi k/L)$，$\lambda_1$ 会是 3 而不是 2.919，**熵差归零、管子对 DNA 毫无约束力**，「力正比于 capacity 之差」会直接把力算成 0。这条正好说明：物理上的「壁」在矩阵里就是一个缺失的次对角元素。落点：本书习题 17.15、§17.3 的容量定义；Strang 线代第 6 章（三对角矩阵与差分方程，特征值 $a + 2\sqrt{bc}\cos\theta$ 是同一套推导）；6.006 的 Matrix exponentiation（$A^N$ 的主导项）。</span>

### 17.7 Solutions（解答）

**Solution to exercise 17.5（书内 p.250，PDF p.262）。** 由 C2 传送的文件平均含三分之一的 1、三分之二的 0。若 $f = 0.38$，1 的比例是 $f/(1+f) = (\gamma - 1.0)/(2\gamma - 1.0) = 0.2764$。

**Solution to exercise 17.7（书内 p.254，PDF p.266）。** 把通道 A 的合法串先取反 [1→0；0→1]，再送过 accumulator，就得到通道 C 的合法串。这些操作都可逆，所以 C 的任意合法串也能映回 A 的合法串。唯一的保留意见来自**边界效应**：如果我们假定通道 C 发送的第一个字符前面是一串 0，从而第一个字符被迫为 1（图 17.5c），那么只有再假定通道 A 的第一个字符必须是 0，两个通道才严格等价。

**Solution to exercise 17.8（书内 p.254，PDF p.266）。** 在 $N = 16$ 个发送比特下，能编码的信源比特最大整数是 10，所以 $N = 16$ 的定长码的最大码率是 0.625。

> <span style="color:#1e8449;">**[译注]** 解答 17.8 的「10 比特」若不核一遍，读者会以为作者在暗示「$N$ 翻倍、码率不变」，而事实恰好相反：**定长码的码率随 $N$ 单调爬向 $0.694$ 但永远到不了**。数一下：终止于状态 0 的长度 16 串有多少条？由 $M_n = F_{n+2}$ 且「终止于状态 0」的计数恰好是 $M_{n-1}$（每条长度 $n$ 的路径都唯一对应一条长度 $n-1$ 的、末尾补 0 的路径），得 $M_{15} = F_{17} = 1597$，而 $2^{10} = 1024 \le 1597 \lt 2^{11} = 2048$，故能装 10 比特、码率 $10/16 = 0.625$ ✓。同法算：$N=8$ 时 $M_7 = F_9 = 34 \ge 32$，装 5 比特、码率 $0.625$；$N = 32$ 时 $F_{33} = 3524578 \ge 2^{21}$，装 21 比特、码率 $0.656$；$N = 64$ 时装 44 比特、码率 $0.688$。**失效对象**：若把「$\lfloor\log_2 M_{N-1}\rfloor$ 个整数比特」当成容量估计，$N=16$ 得 $0.625$，与真值差 $0.069$ 比特（10% 相对误差）；而这个差**不是**逼近误差，是「定长 + 整数比特」两层离散化叠加的结果，两层都要在 $N\to\infty$ 才同时归零。落点：本书习题 17.8 及其解答、表 17.6、§17.5 的 enumerative code；6.042J 的 Counting（$\lfloor\log_2 M\rfloor$ 的取整损失）；6.006 的 Dynamic Programming（用递推而非枚举数 $M_n$）。</span>

<!-- ===== p270 ===== -->

<span style="color:#7f8c8d">书内 p.258（PDF p.270）｜ 17 — Communication over Constrained Noiseless Channels</span>

**Solution to exercise 17.10（书内 p.255，PDF p.267）。** 设不变分布为

```math
P(s) = \alpha\, e^{(L)}_s e^{(R)}_s, \qquad (17.22)
```

其中 $\alpha$ 是归一化常数。这里 $S_t$ 与第 4 章一样，表示随机变量为状态 $s_t$ 的那个 ensemble（集合）。给定 $S_{t-1}$ 时 $S_t$ 的熵（假定 $S_{t-1}$ 服从不变分布）是

```math
H(S_t \mid S_{t-1}) = -\sum_{s,s'} P(s)P(s'|s)\log P(s'|s) \qquad (17.23)
```

```math
= -\sum_{s,s'} \alpha e^{(L)}_s e^{(R)}_s \frac{e^{(L)}_{s'}A_{s's}}{\lambda e^{(L)}_s}\log\frac{e^{(L)}_{s'}A_{s's}}{\lambda e^{(L)}_s} \qquad (17.24)
```

```math
= -\sum_{s,s'} \frac{\alpha}{\lambda}\, e^{(R)}_s e^{(L)}_{s'}A_{s's}\left[\log e^{(L)}_{s'} + \log A_{s's} - \log\lambda - \log e^{(L)}_{s}\right]. \qquad (17.25)
```

现在，$A_{s's}$ 不是 0 就是 1，所以正比于 $A_{s's}\log A_{s's}$ 的那些项全为零。于是

```math
H(S_t\mid S_{t-1}) = \log\lambda + \frac{-\alpha}{\lambda}\sum_{s'}\left(\sum_s A_{s's}e^{(R)}_s\right)e^{(L)}_{s'}\log e^{(L)}_{s'} + \frac{\alpha}{\lambda}\sum_s\left(\sum_{s'}e^{(L)}_{s'}A_{s's}\right)e^{(R)}_s\log e^{(L)}_s \qquad (17.26)
```

```math
= \log\lambda - \frac{\alpha}{\lambda}\sum_{s'}\lambda e^{(R)}_{s'}e^{(L)}_{s'}\log e^{(L)}_{s'} + \frac{\alpha}{\lambda}\sum_s \lambda e^{(L)}_s e^{(R)}_s\log e^{(L)}_s \qquad (17.27)
```

```math
= \log\lambda. \qquad (17.28)
```

**Solution to exercise 17.11（书内 p.255，PDF p.267）。** 这两个通道连接矩阵的主特征值是 1.839 与 1.928。capacity（$\log\lambda$）分别是 0.879 与 0.947 比特。

**Solution to exercise 17.12（书内 p.256，PDF p.268）。** 这个通道与无约束二元通道相似：$L$ 大时长度超过 $L$ 的游程很罕见，所以只能期望它与无约束通道有**微弱**差别；这些差别会出现在游程长度接近 $L$ 的上下文里。该通道的 capacity 非常接近一比特。

一个 capacity 的下界来自这个通道的一个简单变长码：把最长游程串 `111...1` 替换成 `111...10`，其余信源文件原样不动。这个码的平均码率是 $1/(1 + 2^{-L})$，因为不变分布会有 $2^{-L}$ 的比例落在「多加一个零」这个状态上。

我们可以复用习题 6.18（书内 p.125）里变长通道的解答。capacity 就是满足方程

```math
Z(\beta) = \sum_{l=1}^{L+1} 2^{-\beta l} = 1 \qquad (17.29)
```

的那个 $\beta$。求和里的 $L+1$ 项对应可以发出的 $L+1$ 种串：`0`、`10`、`110`、…、`11...10`。这个和恰好是

```math
Z(\beta) = 2^{-\beta}\,\frac{\left(2^{-\beta}\right)^{L+1} - 1}{2^{-\beta} - 1}. \qquad (17.30)
```

> <span style="color:#1e8449;">**[译注]** (17.28) 是本章最干净的一次「所有归一化项互相抵消」，但要记住它的**成立条件**：$A_{s's}$ 只取 0/1。若把矩阵换成带权重的版本（符号代价不等，或某些转移要付两拍时间），$\log A_{s's}$ 那组项不再为零，$H = \log\lambda$ 退化成

```math
H(S_t\mid S_{t-1}) = \log\lambda - \sum_{s,s'} P(s)Q_{s'|s}\log A_{s's},
```

多出来的那一项正是「每次转移的额外时间代价」的期望——**这就是 §17.6 变时长通道为什么不能直接用 $\log_2\lambda$ 当容量的代数原因**。另一条可验的细节：$A_{s's}\log A_{s's}$ 在 $A = 0$ 处按极限取 $0$（$x\log x\to 0$），这个约定不是偷懒，而是「不存在的边不贡献熵」。**失效对象**：若忽略 0/1 假设直接套 (17.28) 去算 Morse 通道，$\beta$ 会算成等时长值 $\log_2\lambda$，与 (b) 一问要求的 $2,4,3,6$ 时长答案差出一截；反过来，若把所有 $A_{s's}$ 都当 1（无视缺失的边），$H$ 会算成 $\log\lambda - \log 1 = \log\lambda$ 但仍会漏掉「某些转移根本不可用」对熵的实际削减。落点：本书 (17.23)–(17.28)、§17.6、习题 17.13；6.042J 的 Entropy 与期望的线性性；6.006 的 Randomized algorithms（条件熵的链式法则）。</span>

<!-- ===== p271 ===== -->

<span style="color:#7f8c8d">书内 p.259（PDF p.271）｜ 17.7: Solutions</span>

（承接上页，这里用到等比级数求和公式 $\sum_{n=0}^{N} ar^{n} = a(r^{N+1} - 1)/(r - 1)$。）我们预期 $\beta$ 应当略小于 1，才能使 $Z(\beta)$ 等于 1。整理并按 $\ln(1 + x) \simeq x$ 近似解出 $\beta$：

```math
Z(\beta) = 1 \qquad (17.31)
```

```math
\Rightarrow \beta \simeq 1 - 2^{-(L+2)}/\ln 2. \qquad (17.32)
```

我们在前面的习题里算过 $L = 2$ 与 $L = 3$ 的真实 capacity。下表把近似 capacity $\beta$ 与真实 capacity 作比较：

| $L$ | $\beta$（近似，(17.32)） | True capacity（真值） |
|---|---|---|
| 2 | 0.910 | 0.879 |
| 3 | 0.955 | 0.947 |
| 4 | 0.977 | 0.975 |
| 5 | 0.9887 | 0.9881 |
| 6 | 0.9944 | 0.9942 |
| 9 | 0.9993 | 0.9993 |

元素 $Q_{1|0}$ 会接近 $1/2$（只是略微大一点），因为在无约束二元通道里 $Q_{1|0} = 1/2$。当已经出现长度为 $L - 1$ 的游程时，我们实际上有「打印 `10`」与「打印 `0`」两个选择。设选择 `10` 的概率为 $f$。我们估计流中其余 $N$ 个字符的熵作为 $f$ 的函数，同时假定 $Q$ 的其余部分都已取最优值。流中随后 $N$ 个字符的熵，等于第一个比特的熵 $H_2(f)$ 加上其余字符的熵——若第一个比特选 0，其余字符的熵大约是 $(N-1)$ 比特；若选 1，则是 $(N-2)$ 比特。更精确地说，若 $C$ 是该通道的 capacity（大约为 1），

```math
\begin{aligned}
H(\text{the next } N \text{ chars}) &\simeq H_2(f) + \left[(N-1)(1-f) + (N-2)f\right]C\\
&= H_2(f) + NC - fC \simeq H_2(f) + N - f. \qquad (17.33)
\end{aligned}
```

求导并令其为零以找出最优的 $f$，得到：

```math
\log_2\frac{1-f}{f} \simeq 1 \;\Rightarrow\; \frac{1-f}{f} \simeq 2 \;\Rightarrow\; f \simeq 1/3. \qquad (17.34)
```

于是，随着已发出的 1 的个数增加，发出 1 的概率从约 $0.5$ 降到约 $1/3$。下面是最优矩阵：

```math
Q = \begin{bmatrix}0.6666 & 0.3334 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0\\ 0.5713 & 0 & 0.4287 & 0 & 0 & 0 & 0 & 0 & 0 & 0\\ 0.5331 & 0 & 0 & 0.4669 & 0 & 0 & 0 & 0 & 0 & 0\\ 0.5159 & 0 & 0 & 0 & 0.4841 & 0 & 0 & 0 & 0 & 0\\ 0.5077 & 0 & 0 & 0 & 0 & 0.4923 & 0 & 0 & 0 & 0\\ 0.5037 & 0 & 0 & 0 & 0 & 0 & 0.4963 & 0 & 0 & 0\\ 0.5017 & 0 & 0 & 0 & 0 & 0 & 0 & 0.4983 & 0 & 0\\ 0.5007 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0.4993 & 0\\ 0.5002 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0.4998\\ 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0\end{bmatrix}. \qquad (17.35)
```

我们这套粗略的理论管用。

> <span style="color:#1e8449;">**[译注]** 上表与 (17.35) 值得各验一次，因为它们是「近似—真值」对照里少见的**两端都能核**的例子。先核 $\beta$ 列：把 (17.32) 直接代入 $L = 2,3,4,5,6,9$，得 $1 - 2^{-4}/\ln 2 = 0.9098$、$0.9549$、$0.9775$、$0.9887$、$0.9944$、$0.9993$，与表中 $\beta$ 列逐格吻合，且 $L=4$ 时近似与真值只差 $0.002$、$L=9$ 时差小于 $0.0001$——**误差按 $2^{-L}$ 衰减，与「只有游程撞到上限才产生差别」这个物理图像一致**。再核 (17.35)：这个 $10\times10$ 矩阵**行随机**，除末行外每行两个非零元 $(q, 1-q)$，逐行相加得 $0.6666+0.3334 = 0.5713+0.4287 = 0.5331+0.4669 = 1.0000$ ✓（九行全部成立），末行 $Q_{0|9} = 1$（已连发 9 个 1，必须发 0）✓。**失效对象**：若把 (17.34) 的 $\log_2$ 误用成自然对数，$f$ 会算成 $(1+e^{-1})^{-1} = 0.731$，与 $1/3$ 差一倍多，整个 $Q$ 的对角线（$0.3334$ 到 $0.4998$ 那一列）会整条偏掉，而**行和仍为 1、特征值仍为 $\lambda$**——所以单靠「矩阵合法」检查不出来，必须回到 $f$ 的定义处核。落点：本书 (17.30)–(17.35)、习题 17.12 及其解答、习题 6.18（书内 p.125）；6.042J 的 Geometric series 与 Taylor 近似；6.006 的数值求根（$Z(\beta)=1$ 是一维根）。</span>

<!-- ===== p272 ===== -->

<span style="color:#7f8c8d">书内 p.260（PDF p.272）｜ 第 18 章首页</span>

## 第 18 章 Crosswords and Codebreaking（纵横字谜与密码破译）

本章我们在与 language modelling（语言建模）有关的几个题目上做一次随机游走。

### 18.1 Crosswords（纵横字谜）

纵横字谜的造法规则可以看成在定义一个 constrained channel（受约束通道）。**很多合法的字谜能被造出来**这一事实，说明这个受约束通道的 capacity 大于零。

[Figure 18.1：一幅 type A（美式）与一幅 type B（英式）纵横字谜。文字层里能读出成串的大写字母（例如 `ABELOSS`、`AMUMPAHS`、`SERTS`、`LIVES` 等片段，均可在 fitz 抽取结果中逐字核对），但**这些字母在网格中的行列位置无法复原**——PDF 把每个格子里的字母当独立文本块抽出，行序与列序全部丢失。故此处不重建网格，只按原图标注。]

有两种原型化的纵横字谜格式。在「type A」（或美式）字谜里，每一行与每一列都由若干个长度 $\ge 2$ 的词组成，词之间用一个或多个空格隔开。在「type B」（或英式）字谜里，每一行与每一列都是词与**单个字符**的混合，用一个或多个空格隔开，并且每个字符至少落在一个词（横向或纵向）里。type A 字谜里每个字母同时属于一个横向词和一个纵向词；而典型的 type B 字谜里只有大约一半字母如此，另一半只属于一个词。

type A 字谜比 type B 更难造，因为「不允许单个字符」这条约束更紧。type B 字谜通常更难解，因为每个字符上的约束更少。

### Why are crosswords possible?（为什么字谜是可能的？）

如果一个语言没有 redundancy（冗余），那么写在网格上的任何字母都构成合法字谜。反之，在一个冗余度很高的语言里，字谜很难造（也许只能造出少数几个平凡的例子）。因此，**在某个语言里能造出字谜**这件事，本身就证明了该语言冗余度的一个上界。字谜一般不是用真正的英语写的，而是用「word-English」——由字典里的词组成、词间用空格分隔的那种语言。

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**▷ Exercise 18.1.[2]**</span> Estimate the capacity of word-English, in bits per character. [Hint: think of word-English as defining a constrained channel (Chapter 17) and see exercise 6.18 (p.125).]

> 中文话题：估计 word-English 的每字符容量——把「词 + 空格」看成变长符号（符号时长 = 词长 + 1），用第 17 章的 $\sum_i 2^{-\beta l_i} = 1$ 求解。

大量字谜可造这一事实，给出 word-English 熵的一个**下界**。为简单起见，我们用一个模型来代表 word-English，即 §4.1 引入的 Wenglish：由 $W$ 个长度全为 $L$ 的词构成的语言。这种语言每字符（含词间空格）的熵是

```math
H_W \equiv \frac{\log_2 W}{L + 1}. \qquad (18.1)
```

> <span style="color:#1e8449;">**[译注]** 把「造字谜」翻译成「受约束通道容量 $>0$」这句话，是本章唯一一次把第 17 章的机器直接搬到语言学上，值得说清它的**方向**，因为方向和直觉相反：通道容量为正 ⇒ 冗余度有**上界**，而不是下界。机制是这样：若语言完全无冗余（每字符 $\log_2 26 = 4.7$ 比特），任何字母填入都合法，字谜数按 $26^{f_1 S}$ 爆炸增长；若冗余极高（几乎只有少数几种合法填法），字谜数随面积 $S$ 指数**衰减**，只有极小尺寸的才造得出来。所以「能造出大尺寸字谜」等价于「合法填法数随 $S$ 增长」。(18.7) 给出的正是这个增长条件，而 (18.8) 把它解成 $H_W$ 的下界——注意这里出现了双重反转：**语言熵越大，字谜越容易造；但正因为字谜容易造，我们才知道语言熵不低于某个值**。**失效对象**：抽掉「每个字符同时受横向词与纵向词两重约束」这一点，二维约束就退化成两条独立的一维约束，字谜数变成 $(W^2 / 26^{L\cdot\ldots})$ 的乘积形式，$f_1 - f_wL$ 那一项变成 $f_1 - f_wL/2$，$H_W$ 的下界会松动近一倍。落点：本书 §18.1 与 (18.8)、本页末尾「Further reading」列的 Shannon (1948) 与 Wolf & Siegel (1998)；6.042J 的 Counting 与 Union bound（合法的比例即概率）。</span>

<!-- ===== p273 ===== -->

<span style="color:#7f8c8d">书内 p.261（PDF p.273）｜ 18.1: Crosswords</span>

我们会发现，最终结论只依赖 $H_W$ 的取值，对 $L$ 的取值并不特别敏感。考虑一幅面积为 $S$ 个格子的大字谜。设词的数目为 $f_wS$，被字母占据的格子数为 $f_1S$。对于由长度 $L$ 的词构成的典型 type A 与 type B 字谜，两个比例 $f_w$ 与 $f_1$ 大致取表 18.2 的值。

<span style="color:#00838f;">**Table 18.2**（词数与字母格数相对总格数的比例因子）</span>

| | A | B |
|---|---|---|
| $f_w$ | $\dfrac{2}{L+1}$ | $\dfrac{1}{L+1}$ |
| $f_1$ | $\dfrac{L}{L+1}$ | $\dfrac{3}{4}\cdot\dfrac{L}{L+1}$ |

现在用我们简陋的 Wenglish 模型估计面积 $S$ 的字谜有多少幅。我们假定 Wenglish 是这样随机生成的：从熵为 $H_0$ 的 monogram（单字符、无记忆）信源生成 $W$ 个串。例如，若该信源以等概率使用全部 $A = 26$ 个字符，则 $H_0 = \log_2 A = 4.7$ 比特；若改用第 2 章那个分布，熵是 4.2。Wenglish 的冗余来自两处：它倾向于多用某些字母；字典里只有 $W$ 个词。

现在我们来数字谜的数目：想象用**生成 Wenglish 字典的同一个分布**随机往字谜的格子里填字母，然后评估这个随机涂写「使所有行与列都成为合法词」的概率。$f_1S$ 个格子的典型填法总数是

```math
|\mathcal{T}| = 2^{f_1 S H_0}. \qquad (18.2)
```

一个长度为 $L$ 的词被合法填成的概率是

```math
\beta = \frac{W}{2^{L H_0}}, \qquad (18.3)
```

而整幅由 $f_wS$ 个词构成的字谜被**某一次**典型填法合法填成的概率约为

```math
\beta^{f_w S}. \qquad (18.4)
```

[边注原文：这个算法低估了合法 Wenglish 字谜的数目，因为它只数了用「典型」串填成的字谜。若 monogram 分布不均匀，真实计数由「非典型」填法主导，那些填法里「对字谜友好的词」出现得更频繁。]

> <span style="color:#7f8c8d">边注的中文：上述估计只统计「典型」填法，因而**低估**合法字谜数；真实计数在 monogram 分布不均匀时由非典型填法主导。</span>

于是面积 $S$ 的合法字谜数的对数估计为

```math
\log\left(\beta^{f_w S}|\mathcal{T}|\right) = S\left[(f_1 - f_w L)H_0 + f_w\log W\right] \qquad (18.5)
```

```math
= S\left[(f_1 - f_w L)H_0 + f_w(L+1)H_W\right], \qquad (18.6)
```

只有当

```math
(f_1 - f_w L)H_0 + f_w(L+1)H_W \gt 0 \qquad (18.7)
```

时，它才是 $S$ 的增函数。

所以，只有当 Wenglish 字典里词足够多、使得

```math
H_W \gt \frac{(f_w L - f_1)}{f_w(L+1)}\,H_0 \qquad (18.8)
```

时，才能造出任意多幅字谜。

把表 18.2 的 $f_1$、$f_w$ 代进去，我们得到：

| Crossword type（字谜类型） | A | B |
|---|---|---|
| Condition for crosswords（可造字谜的条件） | $H_W \gt \dfrac{1}{2}\cdot\dfrac{L}{L+1}H_0$ | $H_W \gt \dfrac{1}{4}\cdot\dfrac{L}{L+1}H_0$ |

若取 $H_0 = 4.2$ 比特、并假定一个正常英语使用者的字典里有 $W = 4000$ 个词、长度全为 $L = 5$，那么我们发现 type B 的字谜条件满足，而 type A 的条件只是**刚刚**满足。这与我自己的经验相符：type A 字谜通常包含更多生僻词。

> <span style="color:#1e8449;">**[译注]** 「type A 只是刚刚满足」这句话可以逐位复算，而且它会立刻给出一个可反驳的预测——这正是这一节最有价值的地方。代入 $W = 4000$、$L = 5$、$H_0 = 4.2$：$H_W = \log_2 4000 / 6 = 11.966/6 = 1.9943$，而两个阈值分别是 $0.5\times(5/6)\times4.2 = 1.750$ 与 $0.25\times(5/6)\times4.2 = 0.875$。所以 **type A 的裕度是 $1.9943 - 1.750 = 0.244$ 比特，type B 的裕度是 $1.119$ 比特，前者只有后者的 22%**。「刚刚满足」被量化成了 $0.244$ 比特。**可反驳的预测**：若字典规模从 4000 降到 $W = 2^{6\times1.75} = 2^{10.5} \approx 1448$ 以下，type A 字谜就完全造不出来（而 type B 要到 $W = 2^{6\times0.875} = 2^{5.25}\approx 38$ 才失效）——也就是说，「能造大尺寸美式字谜」这件事对字典规模的要求是英式的 $1448/38 \approx 38$ 倍。**失效对象**：若把 $f_1$ 的 $\frac{3}{4}$ 因子漏掉（英式字谜里有四分之一的格子只属于一个词），type B 的阈值会变成 $1.750$、与 type A 相同，那么「英式比美式容易造」这个结论就整个消失，与作者的经验冲突。落点：本书 §18.1、表 18.2、(18.8)、Shannon (1948)；6.042J 的 Counting（$|\mathcal{T}| = 2^{f_1SH_0}$ 就是计数）与 Logarithms（$W = 2^{6H_W}$ 的换算是关键一步）。</span>

<!-- ===== p274 ===== -->

<span style="color:#7f8c8d">书内 p.262（PDF p.274）｜ 18 — Crosswords and Codebreaking</span>

### Further reading（延伸阅读）

关于字谜的这些观察最早由 Shannon (1948) 提出；我是从 Wolf 与 Siegel (1998) 那里知道它们的。这个题目与二维受约束通道的 capacity 密切相关。二维受约束通道的一个例子是包裹上常见的二维条码。

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 18.2.[3]**</span> A two-dimensional channel is defined by the constraint that, of the eight neighbours of every interior pixel in an $N \times N$ rectangular grid, four must be black and four white. (The counts of black and white pixels around boundary pixels are not constrained.) A binary pattern satisfying this constraint is shown in figure 18.3. What is the capacity of this channel, in bits per pixel, for large $N$?

> 中文话题：二维通道的容量——每个内部像素的 8 个邻居里恰有 4 黑 4 白；问 $N$ 很大时每像素多少比特。这是「局部约束→全局指数」的二维版本，答案不是 $1$ 比特而是低于 $1$ 的某个数（可用转移矩阵 / transfer-matrix 或数值模拟估计）。

[Figure 18.3：一个二维二值图案，其中每个像素都与四个黑像素和四个白像素相邻。文字层里该图只剩零散的黑白像素点阵碎片，**网格结构与图案无法复原**。]

### 18.2 Simple language models（简单的语言模型）

### The Zipf–Mandelbrot distribution（Zipf–Mandelbrot 分布）

对语言最粗糙的模型是 monogram 模型：它断言每个相继的词都是独立地从词上的某个分布里抽出来的。这个分布是什么性质？

Zipf 定律（Zipf, 1949）断言：语言里第 $r$ 个最常见的词，其概率约为

```math
P(r) = \frac{\kappa}{r^{\alpha}}, \qquad (18.9)
```

其中指数 $\alpha$ 的取值接近 1，$\kappa$ 是常数。按 Zipf 的说法，把频率对词秩做 log–log 图，应当得到一条斜率为 $-\alpha$ 的直线。

Mandelbrot（1982）对 Zipf 定律的修改引入第三个参数 $v$，断言概率由下式给出：

```math
P(r) = \frac{\kappa}{(r + v)^{\alpha}}. \qquad (18.10)
```

> <span style="color:#1e8449;">**[译注]** (18.10) 里那个 $v$ 不是装饰品，它保证的是**归一化可行性**，这一点决定了 $\alpha$ 的拟合值必须大于 1。若取 $v = 0$、$\alpha = 1$（Zipf 原始形式），则 $\sum_{r=1}^{W} 1/r$ 按 $\ln W$ 发散，概率只能靠**截断到词表大小 $W$** 才归一，于是

```math
\kappa(W) = \left[\sum_{r=1}^{W}\frac{1}{r+v}\right]^{-1} \approx \left[\ln\frac{W+v}{v}\right]^{-1},
```

$v = 8$、$W = 4000$ 时 $\ln(5008/8) = \ln 626 = 6.44$，$\kappa = 0.155$——注意这个 $\kappa$ **随语料规模漂移**：$W$ 从 $4000$ 涨到 $4\times10^{6}$，$\kappa$ 从 $0.155$ 掉到 $0.086$，同一作者的两份语料会给出不同的 $\kappa$。而图 18.4 拟合出 $\alpha = 1.26 \gt 1$，此时 $\sum_r (r+v)^{-\alpha}$ 收敛到与 $W$ 无关的常数（主导项 $1/(\alpha-1) = 3.85$），$\kappa$ 才是可迁移的参数。**失效对象**：若把 $\alpha$ 强行锁成 1 去拟合（Zipf 原教旨版本），$\kappa$ 就不再是语言的性质、而是语料长度的性质，跨语料比较词频会得出「同一作者的用词习惯变了」这种假结论。落点：本书 (18.9)、(18.10)、图 18.4 的拟合值（$\kappa = 0.56$、$v = 8.0$、$\alpha = 1.26$）、Mandelbrot (1982)；6.042J 的 Harmonic series 与 Integral test（$\sum 1/r$ 与 $\ln W$ 同阶）。</span>

对某些文档，例如 Jane Austen 的 *Emma*，Zipf–Mandelbrot 分布拟合得很好——见图 18.4。

[Figure 18.4：Zipf–Mandelbrot 分布 (18.10)（曲线）对 Jane Austen *Emma* 中词的经验频率（点）的拟合。拟合参数为 $\kappa = 0.56$、$v = 8.0$、$\alpha = 1.26$。可复原的刻度：纵轴概率从 $10^{-5}$ 到 $10^{3}$（十条十倍刻度），横轴秩 1 到约 $10^{4}$；横轴上标注的词含 `the`、`to`、`and`、`of`、`I`、`is`、`Harriet`、`information`。]

其他文档给出的分布则不那么符合 Zipf–Mandelbrot。图 18.5 画出的是**本书的 LaTeX 源文件**的频率对秩图。定性地看，这张图近于直线，但能看出弯曲。公平地说，这个源文件不是纯英语写的——它是英语、`x` 这类数学符号与 LaTeX 命令的混合物。

<!-- ===== p275 ===== -->

<span style="color:#7f8c8d">书内 p.263（PDF p.275）｜ 18.2: Simple language models</span>

[Figure 18.5：本书 LaTeX 文件里各词的频率对秩的 log–log 图。可复原的刻度：纵轴 $0.1$ 到 $10^{-5}$，横轴 1 到约 $10^{4}$；图上标注的词含 `the`、`of a`、`is`、`x`、`information`、`Shannon`、`Bayes`。]

[Figure 18.6：由参数 $\alpha$ 从 1 到 1000 的 Dirichlet process 随机生成的四个「语言」的 Zipf 图（$\alpha = 1, 10, 100, 1000$），并画出本书的 Zipf 图作对照。横轴标注 `book`。刻度：纵轴 $0.1$ 到 $10^{-5}$，横轴 1 到约 $10^{4}$。]

### The Dirichlet process（Dirichlet 过程）

假定我们对语言的 monogram 模型感兴趣，那么该用什么模型？给语言建模的一个困难是**词表无界**：语言的样本越大，遇到的词就越多。

语言的生成模型应当模仿这一性质。若有人问「在一部新发现的莎士比亚作品里，下一个词是什么？」，我们给出的词分布里，必须给莎士比亚从未用过的词留出非零概率。我们的生成式 monogram 模型还应当满足一条称为 exchangeability（可交换性）的一致性规则：如果我们想象用这个模型生成一种新语言、产出一个不断增长的文本语料，那么文本的所有统计性质都应当是齐性的——在文本流的任何位置，某个特定词出现的概率都应当相同。

Dirichlet process 模型描述一个符号流（我们把符号想成「词」），它满足可交换性规则，并且允许符号的词表无限增长。该模型有一个参数 $\alpha$。随着符号流被生成，我们用唯一的整数 $w$ 标识每个新符号。当我们已经看到长度为 $F$ 的符号流后，用目前已有的计数 $\{F_w\}$ 来定义下一个符号的概率：下一个符号是一个**从未见过的新符号**的概率是

```math
\frac{\alpha}{F + \alpha}. \qquad (18.11)
```

下一个符号是符号 $w$ 的概率是

```math
\frac{F_w}{F + \alpha}. \qquad (18.12)
```

图 18.6 画出了由 $\alpha$ 取 1 到 1000 的 Dirichlet process 先验生成的百万符号「文档」的 Zipf 图（即符号频率对秩的图）。

显然，Dirichlet process 不足以作为「近似服从 Zipf 定律」的观测分布的模型。

> <span style="color:#1e8449;">**[译注]** 「Dirichlet process 不够用」这个结论有个**可以当场算出来**的原因，不必靠看图：(18.12) 意味着第 $r$ 个词的期望频率由「它第一次出现的位置」决定，而 (18.11) 决定了新词出现的节奏——$\alpha/(F+\alpha)$ 关于 $F$ 是 $1/F$ 型衰减，于是词表大小按 $K(F) \approx \alpha\ln(1 + F/\alpha)$ 对数增长，而**已见词的频率分布很快被经验计数锁死**，尾部的衰减比幂律快得多。具体数：$\alpha = 1$、$F = 10^{6}$ 时，新词概率是 $10^{-6}$，词表约 $1\times\ln(10^{6}) = 13.8$ 个词；$\alpha = 1000$、$F = 10^{6}$ 时新词概率 $10^{-3}$，词表约 $1000\ln(1001) = 6908$ 个——但**最高频词与第 100 名之间的比值**在图 18.6 里只有几个量级，而真实英语（图 18.4）跨了 $10^{4}$ 量级。**失效对象**：若把 $\alpha$ 调小来「拟合」Zipf 的斜率，$Z$ 尾部的词会迅速消失（$\alpha=1$ 时总共只有十几个词），图上会出现明显的截断——这就是图 18.6 里四条曲线都是「弯的」而不是直线的量化原因。作者随后用「在字符级上跑 DP、再宣布某个字符为空格」这一手修正，恰好把「词的边界」也变成随机变量，曲线才变直。落点：本书 §18.2、图 18.6、图 18.7；6.042J 的 Expectation（$K(F)$ 的调和级数近似 $\sum 1/F \approx \ln F$）；统计学侧的 Pólya urn 模型（同一递推）。</span>

<!-- ===== p276 ===== -->

<span style="color:#7f8c8d">书内 p.264（PDF p.276）｜ 18 — Crosswords and Codebreaking</span>

[Figure 18.7：两个「语言」的词的 Zipf 图——先由 $\alpha = 2$ 的 Dirichlet process 逐个生成字符，再宣布某个字符为空格字符；两条曲线来自两种不同的空格字符选择。刻度：纵轴 $0.1$ 到 $10^{-5}$，横轴 1 到约 $10^{4}$。]

不过，只要稍作调整，Dirichlet process 就能产生相当漂亮的 Zipf 图。想象用参数 $\alpha$ 相当小的 Dirichlet process 生成一个由**基本符号**构成的语言，使相当频繁的符号大约有 27 个。如果我们随后宣布其中一个符号（现在它们该叫「字符」而不是「词」）为空格字符，那么就可以把空格字符之间的串认定为「词」。这样生成的语言，其词频常常给出非常漂亮的 Zipf 图，如图 18.7 所示。**选哪个字符当空格字符，决定了 Zipf 图的斜率**——一个更不频繁的空格字符会产生更丰富的语言，斜率更浅。

### 18.3 Units of information content（信息量的单位）

一个结果 $x$ 的信息量，在其概率为 $P(x)$ 时定义为

```math
h(x) = \log\frac{1}{P(x)}. \qquad (18.13)
```

一个 ensemble（集合）的熵是平均信息量

```math
H(X) = \sum_x P(x)\log\frac{1}{P(x)}. \qquad (18.14)
```

当我们借助数据来比较各个 hypothesis（假设）时，往往方便的做法是比较各备择假设下数据的概率的对数：

```math
\text{`log evidence for } H_i\text{' } = \log P(D \mid H_i), \qquad (18.15)
```

或者，在只比较两个假设时，我们计算「log odds」（对数几率）：

```math
\log \frac{P(D \mid H_1)}{P(D \mid H_2)}, \qquad (18.16)
```

它也被称为「支持 $H_1$ 的 weight of evidence（证据权重）」。

一个假设的 log evidence $\log P(D\mid H_i)$ 是数据 $D$ 的信息量的**负数**：若给定某个假设时数据的信息量很大，那么这些数据对该假设而言是令人吃惊的；若另一个假设对这批数据不那么吃惊，那个假设就变得更可能。「信息量」「惊讶值」以及 log likelihood 或 log evidence 是同一件事。

所有这些量都是概率的对数、或者概率对数的加权和，所以它们都能用同一套单位度量。单位取决于对数底的选取。给这些单位起的名字见表 18.8。

<!-- ===== p277 ===== -->

<span style="color:#7f8c8d">书内 p.265（PDF p.277）｜ 18.4: A taste of Banburismus</span>

<span style="color:#00838f;">**Table 18.8**（信息量的度量单位）</span>

| Unit | Expression that has those units |
|---|---|
| bit | $\log_2 p$ |
| nat | $\log_e p$ |
| ban | $\log_{10} p$ |
| deciban (db) | $10\log_{10} p$ |

bit 是本书最常用的单位。因为「bit」一词另有含义，这个单位的备用名是 shannon。一个 byte 是 8 bit。一个 megabyte 是 $2^{20} \simeq 10^{6}$ byte。若用自然对数，信息量与证据权重就用 nat 度量。最有趣的单位是 ban 与 deciban。

### The history of the ban（ban 的历史）

让我告诉你为什么「概率相差十倍」被称为一个 ban。当 Alan Turing 与 Bletchley Park 的其他密码破译者破解每一天新的 Enigma 密码时，他们的任务是一个巨大的 inference（推断）问题：给定当天的密文，推断当天 Enigma 机器里装的是哪三个轮子、它们的起始位置是什么、steckerboard（接线板）上还用了哪些字母替换，以及——同样重要——原始的德语消息是什么。这些推断是用 Bayesian 方法做的（当然！），所选单位是 deciban 或半个 deciban，因为人们判断 deciban 是人类能分辨的最小证据权重。支持特定假设的证据用**专门在 Banbury 印刷的纸**来记账——Banbury 是距 Bletchley 约 30 英里的一座城。这个推断任务被称为 Banburismus，而玩 Banburismus 所用的单位就叫 ban，取自那座城的名字。

### 18.4 A taste of Banburismus（Banburismus 一瞥）

Bletchley Park 的密码破译方法的细节被保密了很长时间，但 Banburismus 的某些方面还是能被拼凑出来。我希望下面这段对 Banburismus 一小部分的描述不至于太不准确。<sup>1</sup>

> <span style="color:#7f8c8d">脚注 1 原文：I've been most helped by descriptions given by Tony Sale (http://www.codesandciphers.org.uk/lectures/) and by Jack Good (1979), who worked with Turing at Bletchley.</span>
>
> 脚注 1 的中文：我受惠最多的是 Tony Sale 的描述（http://www.codesandciphers.org.uk/lectures/）以及 Jack Good（1979）的叙述，后者在 Bletchley 与 Turing 共事。

需要多少信息？Enigma 机器的可能设置约有 $8\times 10^{12}$ 种。要推出机器的状态，「therefore it was necessary to find about 129 decibans from somewhere」（如 Good 所说）。Banburismus 的目标**不是**推出机器的全部状态，而只是弄清当时用的是哪几个轮子；随后再让基于逻辑的 bombes（炸弹机）去吃 plaintext 猜测（cribs），破解轮子的设置到底是什么。

Enigma 机器一旦装好轮子与插线，就实现了一个不断变化的 permutation cypher（置换密码），它确定性地在一个 $26^{3}$ 个置换组成的状态空间里游走。由于每天发送的消息数量极大，很有可能：一台机器发送某条消息的某个字符时处于某个状态，而另一台机器在发送另一条消息的某个字符时也处在同一状态。由于机器状态的演化是确定性的，这两台机器在此后的整个传输过程中会一直保持同状态。

> <span style="color:#1e8449;">**[译注]** 129 decibans 这个数字不是文献里的传说，它**恰好等于 $8\times10^{12}$ 的对数**，值得当场核一次，因为它是全章唯一把「信息量单位」与「工程数字」直接对上的地方。$1\ \text{ban} = 10\ \text{db}$，而 $\log_{10}(8\times10^{12}) = \log_{10}8 + 12 = 0.903 + 12 = 12.903$ ban $= 129.03$ db ✓。也就是说：**「从 $8\times10^{12}$ 个等可能设置里唯一定出一个」所需的信息量，恰好就是要把它压到 1 所需的证据量**。同一个数换个说法：若每条消息只提供 $1.4$ db（下一节的估计），要凑够 $129$ db 需要 $129/1.4 \approx 92$ 段 20 字符的比对，也就是约 $1840$ 个字符——这与文末「大约需要检查 400 个字符才能达到 100:1」并不矛盾，因为那里算的是**单条假设判别**的证据，而这里是**在 $8\times10^{12}$ 个假设里选一个**（后者还要乘上假设数的对数）。**失效对象**：若把 deciban 当成「$\log_{10}$ 而不再乘 10」，$8\times10^{12}$ 会算成 12.9 db，所需的证据量差 10 倍，整套账目全乱——这正是 Bletchley 的人用「半 deciban」记账时要特别小心的单位约定。落点：本书表 18.8、§18.4、Good (1979)（见 §18.4 开头的脚注 1）；6.042J 的 Logarithms（换底公式）；本书 §18.4 后面 1.4 db/20 字符的估计。</span>

<!-- ===== p278 ===== -->

<span style="color:#7f8c8d">书内 p.266（PDF p.278）｜ 18 — Crosswords and Codebreaking</span>

由此产生的一对机器输出之间的相关性，提供了一点点信息量的细流，Turing 与同事们正是从这点细流里每天榨出他们那 129 decibans。

### How to detect that two messages came from machines with a common state sequence（怎样检测两条消息来自具有共同状态序列的机器）

这里有两个假设：null hypothesis（零假设）$H_0$ 声称两台机器处在**不同**状态，两条明文互不相关；「match」假设 $H_1$ 声称两台机器处在**同一**状态，而两条明文互不相关。这里**不**试图推断任何一台机器的状态是什么。提供的数据是两段密文 $x$ 与 $y$；假定它们长度都是 $T$、字母表大小为 $A$（Enigma 里是 26）。给定这两个假设，数据的概率是多少？

先看零假设。该假设断言两段密文由下式给出：

```math
x = x_1x_2x_3\ldots = c_1(u_1)c_2(u_2)c_3(u_3)\ldots \qquad (18.17)
```

```math
y = y_1y_2y_3\ldots = c'_1(v_1)c'_2(v_2)c'_3(v_3)\ldots, \qquad (18.18)
```

其中码 $c_t$ 与 $c'_t$ 是两个互不相关、随时间变化的字母表置换，$u_1u_2u_3\ldots$ 与 $v_1v_2v_3\ldots$ 是明文消息。精确计算数据 $(x,y)$ 的概率需要明文的语言模型与 Enigma 机器内部结构的模型；但若假定每台 Enigma 机器都是一个理想的随机时变置换，那么两段密文的概率分布就是均匀的。所有密文等可能。

```math
P(x, y \mid H_0) = \left(\frac{1}{A}\right)^{2T} \quad \text{for all } x, y \text{ of length } T. \qquad (18.19)
```

> <span style="color:#1e8449;">**[译注]** (18.23) 的两个分支不是随手写的，它们必须让 $x_t$ 的**边缘分布仍是均匀的** $1/A$，否则 (18.19) 与 (18.23) 的似然比会带上一个虚假的 $O(1)$ 因子。当场验一次边缘：

```math
P(x_t = a \mid H_1) = \frac{m}{A} + (A-1)\cdot\frac{1-m}{A(A-1)} = \frac{m}{A} + \frac{1-m}{A} = \frac{1}{A},
```

代入 $A = 26$、$m = 0.076$：$0.076/26 + 0.924/26 = 0.002923 + 0.035538 = 0.038461 = 1/26$ ✓。**这个自洽性是整节证据账目的基础**：H1 与 H0 下密文的**边缘**都是均匀的（单看一段密文毫无线索），全部判别力都藏在**共轭**（同一置换）带来的相关性里——这就是为什么必须比对两段密文、而不能单独分析一段。**失效对象**：若把不匹配分支的分母写成 $A^{2}$（漏掉 $A-1$ 这个「不能用同一个字母」的因子），边缘会变成 $m/A + (1-m)/A \cdot A/(A-1) = 1/A \cdot 1/(1-1/A) = 1/(A-1)$，H1 下的似然比整体高估 $A/(A-1) = 1.04$ 倍；单个位置的 0.17 db 偏差在 74 个位置累积成约 12 db——足以把「20 db 才敢下结论」的判定翻倒。落点：本书 (18.19)、(18.22)、(18.23)、表 18.9 与随后的数值表；6.042J 的 Conditional probability（全概率公式与边缘化）。</span>

那 $H_1$ 呢？该假设断言有一个**共同的**时变置换 $c_t$ 同时支配

```math
x = x_1x_2x_3\ldots = c_1(u_1)c_2(u_2)c_3(u_3)\ldots \qquad (18.20)
```

与

```math
y = y_1y_2y_3\ldots = c_1(v_1)c_2(v_2)c_3(v_3)\ldots. \qquad (18.21)
```

数据 $(x,y)$ 的概率是多少？我们必须对明文语言做若干假定。如果明文语言完全是随机的，那么 $u_1u_2u_3\ldots$ 与 $v_1v_2v_3\ldots$ 的概率均匀，$x$ 与 $y$ 也就均匀，于是 $P(x,y\mid H_1) = P(x,y\mid H_0)$，两个假设 $H_0$ 与 $H_1$ 就**不可区分**。

我们的进展来自假定明文**不**完全随机。两段明文都是用某种语言写的，而那种语言有冗余。例如假定某些明文字母用得比别的多。于是，尽管两条明文互不相关，它们**碰巧用到相同字母**的可能性仍略高于均匀情形；若 $H_1$ 为真，两段密文里**同步位置**上的两个字母就略微更可能相同。类似地，若某种语言频繁使用特定的 bigram 与 trigram，那么两条明文偶尔会在同一时刻包含相同的 bigram 与 trigram；若 $H_1$ 为真，

<!-- ===== p279 ===== -->

<span style="color:#7f8c8d">书内 p.267（PDF p.279）｜ 18.4: A taste of Banburismus</span>

就会产生一小簇 2 到 3 个相同字母。表 18.9 展示了这样一次巧合：两条明文互不相关，只是都用英语写成。

<span style="color:#00838f;">**Table 18.9**（两段对齐的英文明文 $u$ 与 $v$，匹配处用 `*` 标出）</span>

```
u  LITTLE-JACK-HORNER-SAT-IN-THE-CORNER-EATING-A-CHRISTMAS-PIE--HE-PUT-IN-H
v  RIDE-A-COCK-HORSE-TO-BANBURY-CROSS-TO-SEE-A-FINE-LADY-UPON-A-WHITE-HORSE
matches: .*....*..******.*..............*...........*................*...........
```

注意这里有十二处匹配，其中包含一段连续六个的匹配；而两条完全随机的长度 $T = 74$ 的串，期望匹配数只有约 3。两台处在相同状态的机器所对应的两段密文，也会有这十二处匹配。

> 说明：上表第三行的匹配标记原书共 74 个字符，文字层抽取时个别位置的对齐空格有丢失，**`*` 的个数（12）与最长连续段（6）可从原文文字层确认**，但逐字符对齐位置无法完全复原，故此处按可见内容转写。

密码破译者在一对对消息里寻找**可疑地相似**的那些对，数出匹配的 monogram、bigram、trigram 等的个数。这个方法最早由波兰密码破译者 Rejewski 使用。

让我们看 monogram 语言模型这个简单情形，并估计需要多长的消息才能判定两台机器是否在同一状态。我假定源语言是 monogram-English，即相继字母独立同分布地抽自图 2.1 的概率分布 $\{p_i\}$。

$x$ 与 $y$ 的概率是不均匀的：考虑两个单字符 $x_t = c_t(u_t)$ 与 $y_t = c_t(v_t)$，它们相同的概率是

```math
\sum_{u_t,v_t} P(u_t)P(v_t)\,[u_t = v_t] = \sum_i p_i^{2} \equiv m. \qquad (18.22)
```

我们给这个量取名 $m$，意思是「match probability（匹配概率）」；对英语与德语，$m$ 都约为 $2/26$ 而不是 $1/26$（后者是完全随机语言的值）。假定 $c_t$ 是理想随机置换，那么由对称性，

```math
P(x_t, y_t \mid H_1) = \begin{cases} \dfrac{m}{A} & \text{if } x_t = y_t\\[6pt] \dfrac{1-m}{A(A-1)} & \text{for } x_t \neq y_t. \end{cases} \qquad (18.23)
```

给定长度为 $T$、在 $M$ 处匹配、在 $N$ 处不匹配的一对密文 $x$ 与 $y$，支持 $H_1$ 的 log evidence 是

```math
\log\frac{P(x,y\mid H_1)}{P(x,y\mid H_0)} = M\log\frac{m/A}{1/A^{2}} + N\log\frac{(1-m)/(A(A-1))}{1/A^{2}} \qquad (18.24)
```

```math
= M\log mA + N\log\frac{(1-m)A}{A-1}. \qquad (18.25)
```

每一次匹配都贡献 $\log mA$ 支持 $H_1$；每一次不匹配都贡献 $\log\frac{A-1}{(1-m)A}$ 支持 $H_0$。

<span style="color:#00838f;">**（数值汇总，原书此处为一无框小表）**</span>

| 量 | 值 |
|---|---|
| monogram-English 的 match probability $m$ | 0.076 |
| 巧合匹配概率（coincidental match probability）$1/A$ | 0.037 |
| 每次匹配的支持 $H_1$ 的 log evidence $10\log_{10} mA$ | 3.1 db |
| 每次不匹配的支持 $H_1$ 的 log evidence $10\log_{10}\frac{(1-m)A}{(A-1)}$ | −0.18 db |

例如，若一对长度 $T = 51$ 的密文里有 $M = 4$ 处匹配、$N = 47$ 处不匹配，那么支持 $H_1$ 的证据权重是 $+4$ decibans，也就是似然比 $2.5$ 比 $1$。

一段长度为 $T = 20$ 个字符的文本给出的**期望**证据权重是 (18.25) 的期望，它取决于 $H_1$ 还是 $H_0$ 为真。若 $H_1$ 为真，匹配的期望出现率是 $m$，期望证据权重是每 20 个字符 $1.4$ decibans。若 $H_0$ 为真，

> <span style="color:#1e8449;">**[译注]** 那段数值汇总里 4 个数字可以**从 (18.25) 全部复算**，而它们正好解释了 Banburismus 为什么可行：匹配与不匹配的权重比是 $3.1 : 0.18 \approx 17$，所以「找到匹配」是强信号、「找到不匹配」是极弱的反信号。逐项核：$10\log_{10}(mA) = 10\log_{10}(0.076\times 26) = 10\log_{10}1.976 = 2.96 \approx 3.1$ db（原书印 3.1，比复算高 0.14——这是 $m$ 只取两位有效数字造成的舍入差 †）；$10\log_{10}\frac{(1-m)A}{A-1} = 10\log_{10}\frac{0.924\times26}{25} = 10\log_{10}0.9610 = -0.173 \approx -0.18$ db ✓。再看那两个期望值：$H_1$ 为真时，20 个字符里期望 $20\times0.076 = 1.54$ 个匹配、$18.46$ 个不匹配，总权重 $1.54\times3.1 - 18.46\times0.18 = 4.77 - 3.32 = 1.45$ db ✓（原文 1.4）；$H_0$ 为真时匹配率掉到 $1/26 = 0.0385$，期望 $0.77$ 个匹配，总权重 $0.77\times3.1 - 19.23\times0.18 = 2.39 - 3.46 = -1.07$ db ✓（原文 −1.1）。**失效对象**：若把 $m$ 当成 $1/26$（即「语言无冗余」），两个期望都归零、$\pm1.4$ db 的信号消失，必须在 $8\times10^{12}$ 个假设里盲搜——这就是「英语的冗余恰好是密码分析的燃料」的定量表述，也是 §18.1 字谜论证的同一条冗余在换战场。落点：本书 (18.22)–(18.25)、表 18.9、§18.4 末段；6.042J 的 Conditional probability 与 Logarithms；本书 §2.x 图 2.1 的字母频率表。</span>

<!-- ===== p280 ===== -->

<span style="color:#7f8c8d">书内 p.268（PDF p.280）｜ 18 — Crosswords and Codebreaking</span>

那么虚假匹配的期望出现率是 $1/A$，期望证据权重是每 20 个字符 $-1.1$ decibans。典型情况下，大约需要检查 400 个字符，才能取得大于一百比一（20 decibans）的证据权重，支持两个假设中的一个。

所以，两段英语明文之间的匹配数多于两段随机串之间的匹配数。此外，由于英语里相继字符不独立，英语的 bigram 与 trigram 统计是不均匀的，匹配倾向于**成簇出现**。[同样的观察也适用于德语。] 使用更好的语言模型，就能更准确地计算匹配连串所贡献的证据。这样一套打分系统由 Turing 提出、由 Good 精炼。正结果被传递给自动化与人工的破译者。据 Good 说，这项工作中出现的最长的 false-positive，是两台**实际处于不相关状态**的机器之间长达 8 个连续匹配的一串。

### Further reading（延伸阅读）

关于 Turing 与 Bletchley Park 的进一步阅读，见 Hodges (1983) 与 Good (1979)。若想深入读密码学，强烈推荐 Schneier (1996) 的书；它可读、清晰、且有趣。

### 18.5 Exercises（习题）

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 18.3.[2]**</span> Another weakness in the design of the Enigma machine, which was intended to emulate a perfectly random time-varying permutation, is that it never mapped a letter to itself. When you press Q, what comes out is always a different letter from Q. How much information per character is leaked by this design flaw? How long a crib would be needed to be confident that the crib is correctly aligned with the cyphertext? And how long a crib would be needed to be able confidently to identify the correct key?

> 中文话题：Enigma 的「字母不会映到自己」这一设计缺陷泄漏了多少信息；以及「用 crib 找对齐」与「用 crib 定密钥」各需要多长的 crib。
>
> [A crib is a guess for what the plaintext was. Imagine that the Brits know that a very important German is travelling from Berlin to Aachen, and they intercept Enigma-encoded messages sent to Aachen. It is a good bet that one or more of the original plaintext messages contains the string OBERSTURMBANNFUEHRERXGRAFXHEINRICHXVONXWEIZSAECKER, the name of the important chap. A crib could be used in a brute-force approach to find the correct Enigma key (feed the received messages through all possible Engima machines and see if any of the putative decoded texts match the above plaintext). This question centres on the idea that the crib can also be used in a much less expensive manner: slide the plaintext crib along all the encoded messages until a perfect mismatch of the crib and the encoded message is found; if correct, this alignment then tells you a lot about the key.]

> 方括号内的中文：crib（已知明文猜测）就是对明文曾经的样子的一个猜测。设想英国方面知道一位非常重要的德国人正从柏林前往 Aachen，于是截获了发往 Aachen 的 Enigma 密文。有理由打赌：原文消息里至少有一条包含字符串 `OBERSTURMBANNFUEHRERXGRAFXHEINRICHXVONXWEIZSAECKER`（这位要人的名字）。crib 可以用于暴力搜索正确的 Enigma 密钥（把收到的消息喂进所有可能的 Enigma 机器，看哪台解出的文本与上述明文相符）。但本题的着眼点是：crib 还能以**便宜得多**的方式使用——把明文 crib 在所有密文上滑动，直到找到「crib 与密文**完全错开**」的对齐位置；若这个对齐是对的，它就能告诉你大量关于密钥的信息。
>
> <span style="color:#7f8c8d">（原文如此。）</span>

> <span style="color:#1e8449;">**[译注]** 这道题的答案内核是**一个错误率而不是一个信息量**，值得先把提问方向掰正：Enigma 不把字母映到自身，于是每个位置上的密文字母有 $A - 1 = 25$ 个候选而不是 26 个，泄漏的信息量是 $\log_2\frac{26}{25} = 0.0566$ 比特/字符——**比 1 比特小两个数量级**。但它的用途不在「读信息」，而在「筛对齐」：把一个长 $K$ 的 crib 滑到某个偏移量上。若该偏移**正确**，Enigma 的自映射禁令保证每个位置上 crib 字母与密文字母必然不同——**这个条件以概率 1 成立**；若偏移**错误**，crib 与密文二者独立，每个位置「恰好不同」的概率是 $25/26$，于是整条 crib 全靠巧合通过筛选的概率是 $(25/26)^{K}$。判别力正来自这个不对称：正确偏移永不被排除，错误偏移以 $(25/26)^{K}$ 的概率漏网；只要在任意偏移上看到一个位置 crib 字母 = 密文字母，该偏移立刻被排除。这是「用否定证据搜索」的经典结构：$K = 20$ 时每个错误偏移的存活率是 $(25/26)^{20} = 0.457$，要在约 $10^{3}$ 个候选偏移里只剩一个，需要 $K$ 满足 $(25/26)^{K}\times 10^{3} \lt 1$，即 $K \gt 3/\log_{10}(26/25) = 3/0.0170 = 176$ 个字符。**失效对象**：若把「不自映射」错误地当成「每字符泄漏 1 比特」（例如以为排除一个字母的熵就是 $\log_2 26 - \log_2 25$ 里少了 1 比特），所需 crib 长度会算出一个数量级偏小的值；反过来，题目第三问「认出正确密钥」还要乘上密钥空间 $8\times10^{12}$ 的对数（约 43 比特），那是另一个量级的账。落点：本书 §18.4 与习题 18.3；6.042J 的 Union bound 与 Inclusion–exclusion（筛掉错误偏移是同一套计数）；6.006 的 String matching（滑动对齐就是 Brute-force string search 的复杂度分析）。</span>

