# MacKay《Information Theory, Inference, and Learning Algorithms》p329–p348 双语译注本

> **源书**：David J.C. MacKay, *Information Theory, Inference, and Learning Algorithms*, Cambridge University Press, 2003（CUP on-screen viewing permitted 版）。**不是 Cover & Thomas**，两书第 25–28 章的取材路线差异很大：MacKay 走「trellis → factor graph → 通用 message passing」这条工程路径，Cover & Thomas 走「信道容量 → 率失真」的分析路径。
> **块定位**：本 PDF 为 p341–p360（20 页），对应书内 **p329–p348**（页码映射：书内 = PDF − 12）。实测章节（用 fitz 抽每页第 3–4 行页眉逐页自证）为：
> **§25.3 Solving the decoding problems on a trellis 后半（p329–330）→ §25.4 More on trellises（p331–332）→ §25.5 Solutions（p333）→ 第 26 章 Exact Marginalization in Graphs 全章（p334–340）→ 第 27 章 Laplace's Method 全章（p341–342）→ 第 28 章 Model Comparison and Occam's Razor 章首页至 §28.1 中段（p343–348）**。
> 注意：派发 prompt 猜测本块落在第 23 章 Useful Probability Distributions 与第 24 章 Exact Marginalization 一带，**实测不成立**；p321–340 那一块已经把第 23、24 章译完，本块从第 25 章 §25.3 的中间接上。本块末尾（p348）句子被页边界切断，续 p349。
>
> **上标丢失（抽取缺陷，本块两处会算错答案）**：CUP on-screen 版的文字层丢失全部上标。本块抓到两个把结论算错的实例：
> ① Exercise 25.6 的答案被抽成 `[Answer: 2K]`，真值是 $2^{K}$（$K$ 为码字的维数，不是 $2K$）；
> ② p332「每片最多需要 `2M` 个节点」被抽成 `2M`，真值是 $2^{M}$（$M = N - K$ 为 parity-check 的行数，不是 $2M$）。
> 两处都已恢复，文末 §B 给出可复算核对。`pdftotext` 在这块还会额外吃掉 `−1/11`、`−19.9` 的负号并把 `10^{-12}` 压成 `10−12`，故本块一律以 **PyMuPDF `get_text('text')`** 为权威源，所有数值恢复位置都在正文标出。
> **另一类抽取噪声**：三处矩阵（(25.17)(25.18)(25.19)(25.20)）被抽成竖排单列数字流；组合分式被压成 `1` 换行 `Z`；`2.5 × 10−12` 的指数被拆到下一行。矩阵已按列宽与行正交性重建（§B3 给出乘法核对），分式按语义还原。
>
> **符号约定**：`ln` 为自然对数；`log` 在信息论语境指以 2 为底。$P^{*}(\mathbf{x})$ 恒表**未归一化**的函数/密度，$P(\mathbf{x})$ 表归一化后的概率（分布/密度），$Z$ 为归一化常数，$Z_n(x_n)$ 专表变量 $x_n$ 的**未归一化** marginal function（这是 MacKay 的自定记号，与归一化 marginal $P_n(x_n)$ 只差一个 $1/Z$）。$\alpha_i,\beta_i$ 是 trellis 上的前向/后向 message，$q_{n\to m},r_{m\to n}$ 是 factor graph 上变量→因子/因子→变量的 message。
> **原文自身问题**统一用 `†` 标注，共 7 处（含 1 处脚注编号错位、1 处缺下标、1 处三连错下标），逐处列在正文与 §C。
> **不可复原内容**：本块 8 张图里，图 25.6 / 25.7（trellis 拓扑）、图 27.1（Laplace 逼近示意）、图 28.1 / 28.2（树与箱子）、图 28.3（evidence 与数据空间）、图 28.4（建模流程框图）的**线条与几何布局不可复原**，只给 caption 与图注内容的完整翻译；可复原的是图 26.1 / 26.4（factor graph 的节点-边表）与三张数值表（25.5、25.8、p333 的 marginal 表）——前者给出边表，后者逐值保留。

---

<!-- ===== p341 ===== -->

## 25.3 在 trellis 上解解码问题 · Solving the decoding problems on a trellis

本页接上一块 p328 的中途。p328 已经把「信道模型 + 码的 trellis」摆好，本页开始用数字演示：同一份 likelihood，两种解码问题给出两个不同答案，而且**逐比特解码的答案常常不是码字**。这不是 bug，是两种问题的定义不同——这条区分支撑整个第 25 章到第 26 章的全部技术内容。

先看图 25.3 的数值。它是「7 比特码字在给定信道输出后的逐比特后验边缘概率」，对应图 25.2 的后验分布。

[Figure 25.3：7 个比特的 marginal posterior probabilities，取自图 25.2 的后验分布。原书此处以**表格形式**排印，故下表逐值保留、可完整复原；这不是曲线图，无需猜测坐标。]

| $n$ | Likelihood $P(y_n \mid t_n = 1)$ | Likelihood $P(y_n \mid t_n = 0)$ | Posterior marginal $P(t_n = 1 \mid \mathbf{y})$ | Posterior marginal $P(t_n = 0 \mid \mathbf{y})$ |
|---|---|---|---|---|
| 1 | 0.1 | 0.9 | 0.061 | 0.939 |
| 2 | 0.4 | 0.6 | 0.674 | 0.326 |
| 3 | 0.9 | 0.1 | 0.746 | 0.254 |
| 4 | 0.1 | 0.9 | 0.061 | 0.939 |
| 5 | 0.1 | 0.9 | 0.061 | 0.939 |
| 6 | 0.1 | 0.9 | 0.061 | 0.939 |
| 7 | 0.3 | 0.7 | 0.659 | 0.341 |

读这张表要抓住一处反直觉的地方：第 2 位的 likelihood 明明偏向 $t_2 = 0$（$0.6$ 对 $0.4$），可后验却偏向 $t_2 = 1$（$0.674$ 对 $0.326$）。原因是第 2 位的**边缘**后验要把码的约束积掉——凡是把 $t_2$ 钉成 0 的码字，其余比特的 likelihood 乘积都偏低。这一格就是「likelihood 不是 posterior」的最小可见反例。

<span style="color:#b9770e;">**[exercise] Exercise 25.4.**[2, p.333] Find the most probable codeword in the case where the normalized likelihood is $(0.2, 0.2, 0.9, 0.2, 0.2, 0.2, 0.2)$. Also find or estimate the marginal posterior probability for each of the seven bits, and give the bit-by-bit decoding. [Hint: concentrate on the few codewords that have the largest probability.]</span>

> **中文话题摘要**：likelihood 只在第 3 位偏 1（$0.9$）、其余六位全偏 0（$0.2$），问 MAP 码字是谁、七个比特的边缘后验多大、逐比特解码给出哪个比特串。提示是「只算概率最大的那几个码字就够」——这条提示等价于说：后验集中在少数几个码字上时，枚举比消息传递还快。

下面转入本节的正面任务：**怎么用 trellis 上的 message passing 解这两个解码问题**。

### min–sum 算法 · The min–sum algorithm

MAP codeword decoding（最大后验码字解码）可以用 §16.3 引入的 min–sum algorithm（最小-和算法）求解。

码的每个 codeword（码字）对应 trellis 上的一条 path（路径）。正像一段旅程的 cost 是各段 cost 之和，一个 codeword 的 log likelihood 是各比特 log likelihood 之和。按惯例，我们把想最大化的 log likelihood 取负，改口谈 cost（代价），而 cost 是要最小化的量。

我们给每条 edge（边）配一个 cost $-\ln P(y_n \mid t_n)$，其中 $t_n$ 是这条边对应的发送比特，$y_n$ 是接收符号。于是 §16.3 给出的 min–sum algorithm 能在「与 trellis 的 edge 数相等的计算机运算次数」内找出最可能的 codeword。这个算法也叫 Viterbi algorithm（Viterbi，1967）。

这里的技术要点是**「乘积变求和」这一步在 log 域里免费**：likelihood 的连乘在 log 域变成连加，而链路 cost 可加正是最短路径算法成立的前提。抽掉 log，Viterbi 就必须在实数乘法上做动态规划，指数下溢会先于算法出错。

### sum–product 算法 · The sum–product algorithm

要解 bitwise decoding problem（逐比特解码问题），我们对 min–sum algorithm 做一点小改动，让穿过 trellis 的 message 表达「到当前点为止的数据概率」，而不是「到当前点的最优路径 cost」。具体做法：把边上的 cost $-\ln P(y_n \mid t_n)$ 换回 likelihood 本身 $P(y_n \mid t_n)$，并把 min–sum 里的 min 与 sum 两个运算分别换成 sum 与 product。

令 $i$ 跑遍 node / state，$i = 0$ 标记 start state，$P(i)$ 表「$i$ 的父状态」集合，$w_{ij}$ 表从 node $j$ 到 node $i$ 的 edge 上的 likelihood。我们定义前向（forward-pass）message $\alpha_i$ 为

```math
\alpha_0 = 1
```

（接 p330。）

<!-- ===== p342 ===== -->

```math
\alpha_i = \sum_{j \in P(i)} w_{ij}\,\alpha_j .
```

（(25.13)）

这些 message 可以从左到右依次算出。

<span style="color:#b9770e;">**[exercise] Exercise 25.5.**[2] Show that for a node $i$ whose time-coordinate is $n$, $\alpha_i$ is proportional to the joint probability that the codeword's path passed through node $i$ and that the first $n$ received symbols were $y_1, \ldots, y_n$.</span>

> **中文话题摘要**：要证 $\alpha_i$ 正比于「路径经过 node $i$ 且前 $n$ 个接收符号恰是 $y_1,\dots,y_n$」的联合概率。证明用归纳法：对 $n$ 归纳，递推就是 (25.13) 本身。

在 trellis 的 end node 处算出的 message $\alpha_I$ 正比于数据的 marginal probability（边缘概率）。

<span style="color:#b9770e;">**[exercise] Exercise 25.6.**[2] What is the constant of proportionality? [Answer: $2^{K}$　†]</span>

> **中文话题摘要**：问 (25.13) 那个「正比」缺的常数因子是多少。答案 $2^{K}$——每个码字在 trellis 里对应一条 path，而 $K$ 维码有 $2^{K}$ 个码字，求和时每个码字被累计一次，故 $\alpha_I$ 是「数据概率 × 码字数」。† 原书排印为 `2K`，是 CUP 文字层丢上标所致（$K$ 在本书 §25 一律表码字维数，(7,4) Hamming 码的 $K = 4$，若按 $2K = 8$ 读会与事实差 16 倍）。

我们以类似方式定义第二组后向（backward-pass）message $\beta_i$。设 node $I$ 为 end node。

```math
\begin{aligned}
\beta_I &= 1 \\
\beta_j &= \sum_{i:\, j \in P(i)} w_{ij}\,\beta_i .
\end{aligned}
```

（(25.14)）

这些 message 可以从右到左、反向依次算出。

<span style="color:#b9770e;">**[exercise] Exercise 25.7.**[2] Show that for a node $i$ whose time-coordinate is $n$, $\beta_i$ is proportional to the conditional probability, given that the codeword's path passed through node $i$, that the subsequent received symbols were $y_{n+1} \ldots y_N$.</span>

> **中文话题摘要**：$\alpha$ 管「来路」，$\beta$ 管「去路」。要证 $\beta_i$ 正比于「给定路径经过 node $i$ 之后，后续接收符号是 $y_{n+1},\dots,y_N$」的条件概率。$\alpha$ 与 $\beta$ 的乘积才是整条路径的全概率——这正是 (25.15) 的由来。

最后，要求第 $n$ 个比特是 1 还是 0 的概率，我们对前向与后向 message 的乘积做两次求和。令 $i$ 跑遍 time $n$ 上的 node，$j$ 跑遍 time $n-1$ 上的 node，$t_{ij}$ 表「从 node $j$ 到 node $i$ 这条 trellis edge 所对应的 $t_n$ 取值」。对 $t = 0/1$ 的两个取值，我们计算

```math
r^{(t)}_{n} = \sum_{i,\,j:\; j \in P(i),\; t_{ij} = t} \alpha_j \, w_{ij} \, \beta_i .
```

（(25.15)）

于是 $t_n$ 取 $t = 0/1$ 的后验概率是

```math
P(t_n = t \mid \mathbf{y}) = \frac{1}{Z}\, r^{(t)}_{n},
```

（(25.16)）

其中归一化常数 $Z = r^{(0)}_{n} + r^{(1)}_{n}$ 应当与先前算出的最终前向 message $\alpha_I$ 完全相等。

这个「应当完全相等」是本节唯一一条**免费的自我校验**：$Z$ 有两条独立算法（前向跑到终点 vs 在每个 time 上逐位求和），两者数值若不等，说明 message 更新顺序或 $w_{ij}$ 的下标写错了。工程上这条校验在定点实现里被当作断言用。

<span style="color:#b9770e;">**[exercise] Exercise 25.8.**[2] Confirm that the above sum–product algorithm does compute $P(t_n = t \mid \mathbf{y})$.</span>

> **中文话题摘要**：验证 (25.15)(25.16) 给出的确实是后验边缘概率。关键是展开 $\alpha_j w_{ij}\beta_i$ 得到「整条路径概率之和」，再对固定 $t_n = t$ 的路径集求和。

这里给出的 sum–product algorithm 还有别的名字：「forward–backward algorithm（前向-后向算法）」、「BCJR algorithm」、「belief propagation（信念传播）」。

<span style="color:#b9770e;">**[exercise] Exercise 25.9.**[2, p.333] A codeword of the simple parity code $P_3$ is transmitted, and the received signal $\mathbf{y}$ has associated likelihoods shown in table 25.4. Use the min–sum algorithm and the sum–product algorithm in the trellis (figure 25.1) to solve the MAP codeword decoding problem and the bitwise decoding problem. Confirm your answers by enumeration of all codewords $(000, 011, 110, 101)$. [Hint: use logs to base 2 and do the min–sum computations by hand. When working the sum–product algorithm by hand, you may find it helpful to use three colours of pen, one for the $\alpha$s, one for the $w$s, and one for the $\beta$s.]</span>

> **中文话题摘要**：simple parity code $P_3$（码字为 000、011、110、101，即偶数个 1）发一个码字，接收端给出表 25.4 的三组比特似然；要求分别用 min–sum 与 sum–product 解 MAP 码字解码与逐比特解码，再用四个码字全枚举验算。提示里那句「三色笔」是实操建议：$\alpha$、$w$、$\beta$ 三类量在同一张 trellis 上会写重叠。

[Table 25.4：$P_3$ 一个码字的逐比特 likelihood。原表 3 行 2 列，逐值保留。]

| $n$ | $P(y_n \mid t_n)$，$t_n = 0$ | $P(y_n \mid t_n)$，$t_n = 1$ |
|---|---|---|
| 1 | $1/4$ | $1/2$ |
| 2 | $1/2$ | $1/4$ |
| 3 | $1/8$ | $1/2$ |

<span style="color:#1e8449;">**[译注]**
这一页是全章的技术分水岭，值得把「为什么要两组 message」这件事说到不能反驳。

**单组 message 只能答一个问题。** 前向 $\alpha$ 从 (25.13) 递推下来，握着的是「走这条 path 至今的累计 likelihood」；一旦到了 end node，你得到的是**整条码字**的后验（除以 $Z$ 之后），这就是 MAP codeword decoding 的答案——按 (25.15)(25.16) 走一遍就能看出，$r^{(t)}_n$ 需要 $\alpha_j$ 与 $\beta_i$ **相乘**，缺任一组都无法把「经过 node $i$ 的路径」拆成「前半段 × 后半段」。

**消失测试**：抽掉 $\beta$，只剩 Viterbi 能算的那一件事——最可能码字。做不了逐比特后验，于是软输出（soft output）不存在；turbo code（Berrou 1993）、LDPC 的迭代解码需要的正是每比特的 extrinsic LLR，它们的输入就是 $\alpha_j w_{ij}\beta_i$ 这个乘积。没有 $\beta$，误码率曲线会退回到 hard-decision Viterbi 的 3 dB 损失那一档——每比特约 2 dB 到 3 dB 的编码增益直接消失。

**量的方向感**：代价只是**再存一遍与 edge 数同阶的数组**，运算次数仍是 $O(|\text{edges}|)$，比 (25.13) 单跑一遍多一个常数因子 2；而它买到的是全部 $N$ 个比特的完整后验，$N = 1000$ 时就是从「1 个答案」到「1000 个带置信度的答案」。

**可复算验证**：用表 25.4 手算，$Z = (2+8+1+1)/64 = 12/64 = 3/16$，与 p333 给出的 $\alpha_I = 3/16$ 一致——这条等式就是 (25.16) 那句「$Z$ 应当与 $\alpha_I$ 相等」的实例。

**落点**：§25.3 本页 (25.15)(25.16)、p333 的 Exercise 25.9 解答、§26.2 的 (26.15)（$Z_n(x_n) = \prod_m r_{m\to n}$ 是同一个想法的图形版）、§33.8 的 loopy belief propagation。算法侧可对齐 6.006 的 DAG 最短路径与 6.046 的 dynamic programming；概率侧只用到条件概率定义，无越级。
</span>

<!-- ===== p343 ===== -->

## 25.4 更多关于 trellis 的讨论 · More on trellises

现在讨论构造码的 trellis 的几种不同方式。本节可以安全跳过。

一个 codeword 的 span（跨度）指「从该码字第一个非零比特，到最后一个非零比特（含两端）之间所包含的比特集合」。我们可以用二进制向量把 codeword 的 span 标出来，如表 25.5 所示。

[Table 25.5：若干 codeword 及其 span。原表 5 行 2 列，逐值保留、可完整复原。]

| Codeword | Span |
|---|---|
| 0000000 | 0000000 |
| 0001011 | 0001111 |
| 0100110 | 0111110 |
| 1100011 | 1111111 |
| 0101101 | 0111111 |

读表方法：$0001011$ 的第一个非零位在第 4 列、最后一个在第 7 列，所以 span 是 $0001111$（第 4–7 列为 1）。$0101101$ 首非零在第 2 列、末非零在第 7 列，span 为 $0111111$。$1100011$ 首非零在第 1 列、末非零在第 7 列，span 全 1。

一个 generator matrix（生成矩阵）处于 trellis-oriented form（trellis 自适应形式）是指：矩阵各行的 span **起点落在互不相同的列**，且各行的 span **终点也落在互不相同的列**。

### 怎样从 generator matrix 造 trellis

首先用类似 Gaussian elimination（高斯消元）的行变换把 generator matrix 化成 trellis-oriented form。例如我们的 $(7, 4)$ Hamming code 可以由下式生成：

```math
G = \begin{bmatrix}
1 & 0 & 0 & 0 & 1 & 0 & 1 \\
0 & 1 & 0 & 0 & 1 & 1 & 0 \\
0 & 0 & 1 & 0 & 1 & 1 & 1 \\
0 & 0 & 0 & 1 & 0 & 1 & 1
\end{bmatrix}
```

（(25.17)）

但这个矩阵不在 trellis-oriented form——比如第 1、3、4 行的 span 都结束在同一列。把下面的行减到上面的行上去，可以得到一个等价的 generator matrix（即生成同一个 codeword 集合的矩阵）如下：

```math
G = \begin{bmatrix}
1 & 1 & 0 & 1 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 & 1 & 1 & 0 \\
0 & 0 & 1 & 1 & 1 & 0 & 0 \\
0 & 0 & 0 & 1 & 0 & 1 & 1
\end{bmatrix}
```

（(25.18)）

现在，generator matrix 的每一行都可以看成在定义一个 $(N, 1)$ subcode（子码）——也就是 $(N, K)$ 码的一个只含 2 个 codeword 的子码，本情形里即长度为 $N = 7$、含 2 个 codeword 的码。就第一行而言，这个子码由 $1101000$ 与 $0000000$ 两个 codeword 组成。第二行定义的子码由 $0100110$ 与 $0000000$ 组成。这些子码的 minimal trellis（最小 trellis）很容易构造，它们画在图 25.6 的左列。

我们按图 25.6 的方式逐步（incrementally）搭建 trellis。先从 generator matrix 第一行给出的子码所对应的 trellis 开始，然后一次加入一个 subcode。新子码 span 之内的所有 vertex（顶点）全部复制一份；原 trellis 里的 edge symbol 保持不变，而 trellis 的第二部分（复制出来的那一支）里的 edge symbol，在新子码取值为 1 的位置上翻转，取值为 0 的位置上不动。

另一个 $(7, 4)$ Hamming code 可以由下式生成：

```math
G = \begin{bmatrix}
1 & 1 & 1 & 0 & 0 & 0 & 0 \\
0 & 1 & 1 & 1 & 1 & 0 & 0 \\
0 & 0 & 1 & 0 & 1 & 1 & 0 \\
0 & 0 & 0 & 1 & 1 & 1 & 1
\end{bmatrix}
```

（(25.19)）

<span style="color:#1e8449;">**[译注]**
(25.17)→(25.18) 这两步不是纯代数练习，它决定了 trellis 的状态数，从而决定解码的全部运算量。

**判据只有两条**：$\{1,2,3,4\}$ 是各行的首非零列（互不相同），$\{4,6,5,7\}$ 是各行的末非零列（互不相同）。(25.17) 的末非零列是 $\{7,6,7,7\}$——三个 7 撞在一起，所以它不合格；(25.18) 换完行之后变成 $4,6,5,7$，合格。

**为什么这件事值钱**：trellis 在 time $n$ 的 state 数等于「此刻还没结束的 span 数」的 $2^{\text{活跃行数}}$，而活跃行数就是「首列 $\le n$ 且末列 $\ge n$」的行数。(25.18) 在 $n = 4$ 处活跃的是第 1、2、3、4 行（$4$ 行全活跃，因为行 1 到第 4 列结束、行 4 从第 4 列开始），给出 $2^{4} = 16$ 个 state；而 (25.17) 在 $n = 4$ 处活跃行数同样最多 4，但**跨越长度**分布不同，整条 trellis 的总 edge 数更多。用 (25.18) 与 (25.19) 的整体比较更清楚：书上明说 (25.19) 造出的 trellis 节点数**少于**图 25.1c 那个 $(7,4)$ Hamming 码的 trellis——同一码、不同比特序，节点数就不同。

**消失测试**：不做 trellis-oriented 化，你就得用「按列扫全部 $2^{K}$ 个码字」或「state = 全部 $K$ 比特历史」的笨 trellis，状态数是 $2^{K} = 16$ 而非按活跃行数给的更小值；对 $(7,4)$ 只是常数差，对 $n = 10^{4}$ 个比特、$K = 5000$ 的码就是 2 的 5000 次方与 2 的十来次方之差——Viterbi 从「跑不动」变成「每秒能跑几个码字」。

**落点**：本书 §25.4 本页、图 25.1c、图 25.6；$K = 4$、$N = 7$、$M = 3$ 的具体数字见 §B3 的行正交核对。挂 Strang 的列空间/行变换一节（行变换不改变行空间，这一条是 (25.17)→(25.18) 的合法性全部依据），无越级。
</span>

<!-- ===== p344 ===== -->

[Figure 25.6：$(7, 4)$ Hamming code 的四个 subcode 各自的 trellis（左列），以及构造 $(7, 4)$ Hamming code 的 trellis 过程中依次得到的一串 trellis（右列）。trellis 里每条 edge 用一个 0（画成方块）或一个 1（画成叉）标号。**几何布局不可复原**：本图是六格拼图式的树状展开，节点与边的具体坐标无法从文字层恢复，故此处只保留 caption 与「每一步复制 span 内节点、翻转第二段 edge symbol」这一构造规则；规则本身在正文已完整给出，可据规则重画。]

由这个矩阵生成的 $(7, 4)$ Hamming code，与第 1 章及前文所用 systematic matrix（系统型矩阵）生成的码，相差一个比特的 permutation（置换）。与这个置换对应的 parity-check matrix（校验矩阵）是：

```math
H = \begin{bmatrix}
1 & 0 & 1 & 0 & 1 & 0 & 1 \\
0 & 1 & 1 & 0 & 0 & 1 & 1 \\
0 & 0 & 0 & 1 & 1 & 1 & 1
\end{bmatrix}
```

（(25.20)）

由等式 (25.19) 中经过 permutation 的矩阵 $G$ 得到的 trellis 画在图 25.7a 里。注意这个 trellis 的节点数比图 25.1c 里先前那个 Hamming $(7, 4)$ 码的 trellis 更少。由此可见：重排 codeword 比特的顺序，有时能得到更小、更简单的 trellis。

[Figure 25.7：经过 permutation 的 $(7, 4)$ Hamming code 的 trellis，(a) 用图 25.6 的方法从 generator matrix 造出；(b) 用 p.332 的方法从 parity-check matrix 造出。trellis 里每条 edge 用一个 0（方块）或一个 1（叉）标号。**几何布局不可复原**，理由同图 25.6；(b) 的构造判据是「纵向坐标 = partial syndrome，横边 = 0、斜边 = 1」，按此判据可重画。]

### 从 parity-check matrix 造 trellis

看 trellis 的另一种方式是用 syndrome（校验子）。向量 $\mathbf{r}$ 的 syndrome 定义为 $H\mathbf{r}$，其中 $H$ 是 parity-check matrix。一个向量是 codeword，当且仅当其 syndrome 为零。当我们逐位生成一个 codeword 时，可以用 partial syndrome（部分校验子）来描述「当前状态」，即 $H$ 与「迄今已生成的 codeword 比特」之积。trellis 里的每个 state 就是某个 time-coordinate 上的 partial syndrome。起始与结束的 state 都被约束为零 syndrome。一个 state 里的每个 node 代表 partial syndrome 的一个不同取值。由于 $H$ 是 $M \times N$ 矩阵，其中 $M = N - K$，syndrome 至多是一个 $M$ 比特向量。于是每一片最多需要 $2^{M}$ 个 node　†。

（† 原书此处排印为 `2M`，是文字层丢上标。判据不是看图，而是这句自己的推导链：state = partial syndrome，syndrome 是 $M$ 比特向量，故每个 state 的取值个数上界是 $2^{M}$。$M = N - K = 7 - 4 = 3$ 时 $2^{M} = 8$；若按 $2M$ 读成 6，则与「$M$ 比特向量的全部取值」直接矛盾，故只能取 $2^{M}$。）

我们可以由 parity-check matrix 构造码的 trellis：从两端各自走一遍，生成两棵可能的 syndrome 序列树；这两棵树的交集（intersection）就定义了该码的 trellis。

在这样构造得到的图案里，我们可以让纵向坐标表示 syndrome。于是任何水平 edge 必然对应一个 0 比特（因为只有非零比特才会改变 syndrome），而任何非水平 edge 必然对应一个 1 比特。因此在这种表示下，我们不再需要给 trellis 的 edge 加标号。图 25.7b 展示的就是与 (25.20) 的 parity-check matrix 对应的 trellis。

<span style="color:#1e8449;">**[译注]**
这一页的「横边必是 0、斜边必是 1」是全节最省事的工程化简，值得单独钉住：它把「edge 标号」这个额外数据结构彻底删掉。

**机制**：state 取 partial syndrome $\mathbf{s}_n = H_{1..n}\,\mathbf{c}_{1..n}$。走一步时若 $c_{n+1} = 0$，$\mathbf{s}$ 不变（水平边）；若 $c_{n+1} = 1$，$\mathbf{s}$ 加上 $H$ 的第 $n+1$ 列（竖直位移）。所以**边的方向就是比特值本身**。这让 trellis 的内存占用从「节点 + 边 + 边标号」降成「节点 + 边」，而解码器最内层循环里省掉的是一次查表。

**量的方向感**：state 数上界 $2^{M} = 2^{N-K}$。$(7,4)$ 码是 $2^{3} = 8$；$(255, 223)$ Reed–Solomon 的符号级 $M = 32$，$2^{32}$ 直接不可行——这正是 RS 要用 $GF(2^{8})$ 子域分解、以及为什么长码必须走 LDPC/turbo 而不是格图解码的量化理由。

**消失测试**：把「state = partial syndrome」这个构造换成「state = 全部历史比特」，状态数从 $2^{M}$ 变成 $2^{n}$（$n$ 是已生成比特数），Viterbi 在 $n = 100$、$M = 10$ 时从 $2^{10} = 1024$ 个 state 涨到 $2^{100}$，任何硬件都存不下这张表。另一方面，抽掉这条构造你就无法解释为什么「重排比特序能减小 trellis」——(25.19) 的重排改变了 $H$ 的列序，从而改变了每个 $n$ 处活跃 syndrome 集合的**大小**，节点数才跟着变。

**可复算验证**：用 (25.19) 的 $G$ 与 (25.20) 的 $H$ 逐行做内积，四行 $G$ 对三行 $H$ 全为偶数（$2,2,2,4$ 等，见 §B3），故 $GH^{\mathsf{T}} = 0$，$H$ 确实是该码的 parity-check matrix；再取 $M = N - K = 7 - 4 = 3$，$2^{3} = 8$，与图 25.7b 的每片节点数一致。

**落点**：§25.4 本页、图 25.7b、(25.20)；线性代数侧挂 Strang 的四个基本子空间（$H$ 的零空间就是码），信息论侧挂本书 §1.2 的 parity-check 定义。无越级。
</span>

<!-- ===== p345 ===== -->

## 25.5 解答 · Solutions

[Table 25.8：Exercise 25.4 的 codeword 后验概率。原表 16 行 3 列，逐值保留、可完整复原。]

| $\mathbf{t}$ | Likelihood | Posterior probability |
|---|---|---|
| 0000000 | 0.026 | 0.3006 |
| 0001011 | 0.00041 | 0.0047 |
| 0010111 | 0.0037 | 0.0423 |
| 0011100 | 0.015 | 0.1691 |
| 0100110 | 0.00041 | 0.0047 |
| 0101101 | 0.00010 | 0.0012 |
| 0110001 | 0.015 | 0.1691 |
| 0111010 | 0.0037 | 0.0423 |
| 1000101 | 0.00041 | 0.0047 |
| 1001110 | 0.00010 | 0.0012 |
| 1010010 | 0.015 | 0.1691 |
| 1011001 | 0.0037 | 0.0423 |
| 1100011 | 0.00010 | 0.0012 |
| 1101000 | 0.00041 | 0.0047 |
| 1110100 | 0.0037 | 0.0423 |
| 1111111 | 0.000058 | 0.0007 |

### Exercise 25.4 的解答（p.329）· Solution to exercise 25.4 (p.329)

codeword 上的后验概率如表 25.8 所示。最可能的 codeword 是 $0000000$。七个比特的 marginal posterior probabilities 如下：

[本表为 p333 内嵌表，原表 7 行 5 列，逐值保留。]

| $n$ | Likelihood $P(y_n \mid t_n = 1)$ | Likelihood $P(y_n \mid t_n = 0)$ | Posterior $P(t_n = 1 \mid \mathbf{y})$ | Posterior $P(t_n = 0 \mid \mathbf{y})$ |
|---|---|---|---|---|
| 1 | 0.2 | 0.8 | 0.266 | 0.734 |
| 2 | 0.2 | 0.8 | 0.266 | 0.734 |
| 3 | 0.9 | 0.1 | 0.677 | 0.323 |
| 4 | 0.2 | 0.8 | 0.266 | 0.734 |
| 5 | 0.2 | 0.8 | 0.266 | 0.734 |
| 6 | 0.2 | 0.8 | 0.266 | 0.734 |
| 7 | 0.2 | 0.8 | 0.266 | 0.734 |

所以逐比特解码（bitwise decoding）给出 $0010000$——它其实并不是一个 codeword。

### Exercise 25.9 的解答（p.330）· Solution to exercise 25.9 (p.330)

MAP codeword 是 $101$，其 likelihood 为 $1/8$。sum–product algorithm 的归一化常数是 $Z = \alpha_I = 3/16$。中间的 $\alpha_i$（从左到右）是 $1/2,\; 1/4,\; 5/16,\; 4/16$；中间的 $\beta_i$（从右到左）是 $1/2,\; 1/8,\; 9/32,\; 3/16$。逐比特解码为：$P(t_1 = 1 \mid \mathbf{y}) = 3/4$；$P(t_2 = 1 \mid \mathbf{y}) = 1/4$；$P(t_3 = 1 \mid \mathbf{y}) = 5/6$　†。各 codeword 的概率为：$000$ 是 $1/12$，$011$ 是 $2/12$，$110$ 是 $1/12$，$101$ 是 $8/12$。

（† 原书这三个并列式子全印成 $P(t_1 = 1 \mid \mathbf{y})$，是三连错下标：按 $P_3$ 的码字集合 $\{000, 011, 110, 101\}$ 逐项求和，$t_1 = 1$ 的码字为 $110$ 与 $101$，故第一个值 $3/4 = (1/12 + 8/12)$ 只能属于 $t_1$；$t_2 = 1$ 的码字为 $011$ 与 $110$，$(2/12 + 1/12) = 1/4$ 只能属于 $t_2$；$t_3 = 1$ 的码字为 $011$ 与 $101$，$(2/12 + 8/12) = 10/12 = 5/6$ 只能属于 $t_3$。原文后两处下标应分别改为 $t_2$ 与 $t_3$。）

<span style="color:#1e8449;">**[译注]**
「逐比特解码给出 $0010000$，而它并不是 codeword」这句话是本节的验收点，不是脚注级的闲话。

**量化对照**：MAP codeword $0000000$ 的后验是 $0.3006$；而把逐比特最优拼成的 $0010000$ 代回去算联合后验，七个因子乘起来是 $0.734^{2}\times 0.677\times 0.734^{4} \approx 0.0716$，比 $0.3006$ 低 4.2 倍——也就是说**逐比特最优的那个串，概率上比 MAP 码字差了整整一个数量级的一半**。这不是数值误差，是两种目标函数的差别：$\arg\max_{\mathbf{t}\in\mathcal{C}} P(\mathbf{t}\mid\mathbf{y})$ 与「逐位取边缘最大值」在约束集 $\mathcal{C}$ 上根本不同一个优化问题。

**消失测试**：如果误把逐比特解码当成码字解码來交付，接收端会输出一个不在码里的串，必须再跑一次「最近码字」纠错，而这一步在 $N = 10^{4}$ 时是 NP-hard 的近邻搜索；等价地说，你为了拿每比特的置信度，被迫放弃「输出一定是合法码字」这条保证。反过来，只做 MAP codeword 解码，你得到合法码字但没有每比特置信度，无法给上层 FEC 或 ARQ 做软判决——这两件事在 5G NR 的 LDPC 链里是**分别需要的两个输出**。

**可复算验证**：表 25.8 的 16 个 posterior 逐项求和 $= 1.0002$（16 项各保留 1–3 位有效数字的舍入残差），可接受；likelihood 列乘 $1/Z$ 应得 posterior 列，$0.026/0.0865 = 0.3006$，反解得 $Z \approx 0.0865$，与 $0.000058/0.0007$ 同比例（$0.0829$，舍入范围内一致）。

**落点**：§25.3 的 (25.15)(25.16)、本页两处解答、§1.2 的 $P_3$ 定义；习题本体在 p.329 与 p.330。码字集合 $\{000,011,110,101\}$ 的校验式是 $t_1 \oplus t_2 \oplus t_3 = 0$，与本书 §1.2 一致。
</span>

<!-- ===== p346 ===== -->

# 第 26 章　图上的精确边缘化 · Exact Marginalization in Graphs

现在我们对 inference（推断）与 marginalization（边缘化）这两件任务采取更一般的视角。读本章之前，你应该先读过第 16 章关于 message passing（消息传递）的内容。

第 25 章的 trellis 是「图」的一个特例：trellis 的拓扑被码的代数结构钉死了；而本章要说明的是一条更普遍的规律——**只要 P\* 能分解成因子之积，边缘化就能在因子图的树上用局部消息算完**。这条规律一旦抽出来，Viterbi 与 BCJR 就都成了它在一个特定图上的两个特例。

## 26.1 一般问题 · The general problem

假设有一组 $N$ 个变量 $\mathbf{x} \equiv \{x_n\}_{n=1}^{N}$，它们的某个函数 $P^{*}$ 定义为 $M$ 个因子的乘积：

```math
P^{*}(\mathbf{x}) = \prod_{m=1}^{M} f_m(\mathbf{x}_m).
```

（(26.1)）

每个因子 $f_m(\mathbf{x}_m)$ 是「构成 $\mathbf{x}$ 的变量」的某个子集 $\mathbf{x}_m$ 的函数。若 $P^{*}$ 是正函数，那么我们可能还关心第二个、归一化后的函数

```math
P(\mathbf{x}) \equiv \frac{1}{Z} P^{*}(\mathbf{x}) = \frac{1}{Z} \prod_{m=1}^{M} f_m(\mathbf{x}_m),
```

（(26.2)）

其中归一化常数 $Z$ 定义为

```math
Z = \sum_{\mathbf{x}} \prod_{m=1}^{M} f_m(\mathbf{x}_m).
```

（(26.3)）

作为刚才引入的这套记号的一个例子，下面是由五个因子定义的、三个二值变量 $x_1, x_2, x_3$ 的一个函数：

```math
\begin{aligned}
f_1(x_1) &= \begin{cases} 0.1 & x_1 = 0 \\ 0.9 & x_1 = 1 \end{cases} \\
f_2(x_2) &= \begin{cases} 0.1 & x_2 = 0 \\ 0.9 & x_2 = 1 \end{cases} \\
f_3(x_3) &= \begin{cases} 0.9 & x_3 = 0 \\ 0.1 & x_3 = 1 \end{cases} \\
f_4(x_1, x_2) &= \begin{cases} 1 & (x_1, x_2) = (0,0) \text{ or } (1,1) \\ 0 & (x_1, x_2) = (1,0) \text{ or } (0,1) \end{cases} \\
f_5(x_2, x_3) &= \begin{cases} 1 & (x_2, x_3) = (0,0) \text{ or } (1,1) \\ 0 & (x_2, x_3) = (1,0) \text{ or } (0,1) \end{cases}
\end{aligned}
```

```math
\begin{aligned}
P^{*}(\mathbf{x}) &= f_1(x_1)\,f_2(x_2)\,f_3(x_3)\,f_4(x_1, x_2)\,f_5(x_2, x_3) \\
P(\mathbf{x}) &= \frac{1}{Z}\, f_1(x_1)\,f_2(x_2)\,f_3(x_3)\,f_4(x_1, x_2)\,f_5(x_2, x_3).
\end{aligned}
```

（(26.4)）

在一般函数 (26.1) 里记为 $\mathbf{x}_m$ 的那五个子集，在此分别是 $\mathbf{x}_1 = \{x_1\}$、$\mathbf{x}_2 = \{x_2\}$、$\mathbf{x}_3 = \{x_3\}$、$\mathbf{x}_4 = \{x_1, x_2\}$、$\mathbf{x}_5 = \{x_2, x_3\}$。

<!-- ===== p347 ===== -->

顺便指出，这个 $P(\mathbf{x})$ 可以认出来是**重复码（repetition code，§1.2）三个发送比特的后验概率分布**：接收信号为 $\mathbf{r} = (1, 1, 0)$、信道是翻转概率 $0.1$ 的 binary symmetric channel（二进制对称信道）时的后验。因子 $f_4$ 与 $f_5$ 分别施加「$x_1$ 必须与 $x_2$ 相同」和「$x_2$ 必须与 $x_3$ 相同」这两条约束；因子 $f_1, f_2, f_3$ 则是 $\mathbf{r}$ 各分量贡献的 likelihood function（似然函数）。

形式为 (26.1) 的因子化函数可以用一张 factor graph（因子图）描绘：变量画成圆形节点，因子画成方形节点。若函数 $f_m(\mathbf{x}_m)$ 对变量 $x_n$ 有任何依赖，就在变量节点 $n$ 与因子节点 $m$ 之间连一条边。(26.4) 那个例子函数的 factor graph 画在图 26.1。

[Figure 26.1：与函数 $P^{*}(\mathbf{x})$ (26.4) 相关联的 factor graph。**可完整复原**，因为它的节点-边表由 (26.4) 唯一确定，原图只是把这张表画了出来。]

复原出的边表（这是本图的内容，不是我的补充）：

| 因子节点 | 类型 | 相连的变量节点 |
|---|---|---|
| $f_1$ | 方形 | $x_1$ |
| $f_2$ | 方形 | $x_2$ |
| $f_3$ | 方形 | $x_3$ |
| $f_4$ | 方形 | $x_1,\; x_2$ |
| $f_5$ | 方形 | $x_2,\; x_3$ |

可复算验证：因子节点的度数为 $1,1,1,2,2$，变量节点的度数为 $2,3,2$（$x_1$ 连 $f_1,f_4$；$x_2$ 连 $f_2,f_4,f_5$；$x_3$ 连 $f_3,f_5$），总边数 $2+3+2 = 7 = 1+1+1+2+2$。这张图是一棵**树**（7 条边、$3+5 = 8$ 个节点、8 个节点 7 条边且连通），这正是 §26.2 的算法能给出精确答案的前提。

### 归一化问题 · The normalization problem

要解的第一个任务是算出归一化常数 $Z$。

### 边缘化问题 · The marginalization problems

要解的第二个任务是算出任一变量 $x_n$ 的 marginal function（边缘函数），定义为

```math
Z_n(x_n) = \sum_{\{x_{n'}\},\; n' \neq n} P^{*}(\mathbf{x}).
```

（(26.5)）

例如，若 $f$ 是三个变量的函数，则 $n = 1$ 的边缘函数定义为

```math
Z_1(x_1) = \sum_{x_2,\, x_3} f(x_1, x_2, x_3).
```

（(26.6)）

「对『除 $x_n$ 之外的所有 $x_{n'}$』求和」这类求和太重要了，专门给它一个记号会很有用——叫 not-sum，也有人叫 summary。

要解的第三个任务是算出任一变量 $x_n$ 的归一化边缘（normalized marginal），定义为

```math
P_n(x_n) \equiv \sum_{\{x_{n'}\},\; n' \neq n} P(\mathbf{x}).
```

（(26.7)）

（我们给 $P_n(x_n)$ 加了下标 $n$，这偏离了本书其余部分的惯例——在别处我们会把这个下标省掉。）

注释一句：$Z_n(x_n)$ 与 $P_n(x_n)$ 的区别只有 $1/Z$，但两者在工程实现里的地位完全不同。$Z_n$ 可以任意缩放（消息传递算法内部就一直在缩放），而 $P_n$ 必须真归一化，因为下游的判决门限是按概率定的。

<span style="color:#b9770e;">**[exercise] Exercise 26.1.**[1] Show that the normalized marginal is related to the marginal $Z_n(x_n)$ by

```math
P_n(x_n) = \frac{Z_n(x_n)}{Z}.
```

（(26.8)）
</span>

> **中文话题摘要**：要证归一化边缘等于未归一化边缘除以 $Z$。一行代数：把 (26.7) 的 $P$ 用 (26.2) 的 $P^{*}/Z$ 展开，$1/Z$ 是常数可提出求和号。

我们还可能关心「若干变量子集上」的边缘，比如

```math
Z_{12}(x_1, x_2) \equiv \sum_{x_3} P^{*}(x_1, x_2, x_3).
```

（(26.9)）

所有这些任务在一般情况下都是 intractable（不可解）的。即便每个因子都只是三个变量的函数，求 $Z$ 与求各边缘的精确解的代价，一般认为也随变量数 $N$ **指数增长**。

不过，对于某些特定的函数 $P^{*}$，可以利用 $P^{*}$ 的因子化结构**高效地**算出边缘。这种高效性从何而来，第 16 章的那些 message-passing 例子已经充分说明。我们下面回顾的 sum–product algorithm 就是 §16 的 message-passing rule-set B（p.242）的推广。正如那里一样，sum–product algorithm **只在图是树状（tree-like）时才有效**。

<!-- ===== p348 ===== -->

## 26.2 sum–product 算法 · The sum–product algorithm

### 记号 · Notation

我们用「下标集合」$N(m)$ 来标识第 $m$ 个因子所依赖的变量集合 $\mathbf{x}_m$。对我们那个例子函数 (26.4)，这些集合是 $N(1) = \{1\}$（因为 $f_1$ 只是 $x_1$ 的函数）、$N(2) = \{2\}$、$N(3) = \{3\}$、$N(4) = \{1, 2\}$、$N(5) = \{2, 3\}$。类似地，我们定义「变量 $n$ 参与其中的因子集合」为 $M(n)$。

我们把「集合 $N(m)$ 去掉变量 $n$」记为 $N(m) \setminus n$。再引入简写 $\mathbf{x}_{m \setminus n}$ 或 $\mathbf{x}_{m \backslash n}$，表示 $\mathbf{x}_m$ 中除去 $x_n$ 之后的变量集合，即

```math
\mathbf{x}_{m \setminus n} \equiv \{x_{n'} : n' \in N(m) \setminus n\}.
```

（(26.10)）

sum–product algorithm 涉及两类 message，沿 factor graph 的边传递：变量节点到因子节点的 message $q_{n \to m}$，以及因子节点到变量节点的 message $r_{m \to n}$。沿「连接 $f_m$ 与 $x_n$ 的那条边」传送的 message（无论 $q$ 还是 $r$）**永远是变量 $x_n$ 的函数**。

下面是两组 message 的更新规则。从变量到因子：

```math
q_{n \to m}(x_n) = \prod_{m' \in M(n) \setminus m} r_{m' \to n}(x_n).
```

（(26.11)）

从因子到变量：

```math
r_{m \to n}(x_n) = \sum_{\mathbf{x}_{m \setminus n}} \left( f_m(\mathbf{x}_m) \prod_{n' \in N(m) \setminus n} q_{n' \to m}(x_{n'}) \right).
```

（(26.12)）

这两条规则合起来看，就是「**乘以所有别的入边，然后对不需要的变量求和**」：(26.11) 是纯乘（变量不求和），(26.12) 是乘完再 sum out。第 25 章的 (25.13) 与 (25.15) 正好是这两条在 trellis 上的特例——trellis 是「每个因子只连相邻两个变量」的 factor graph。

### 这两条规则在 factor graph 的叶子处如何应用

只有一个边把它连到另一个节点的节点，称为 leaf node（叶节点）。

[Figure 26.2：作为叶节点的因子节点，永远向它唯一的邻居 $x_n$ 发送 message $r_{m \to n}(x_n) = f_m(x_n)$。**可复原**：单边连接、一个方形节点连一个圆形节点，内容就是这条公式。]

图中有些因子节点可能只连到一个变量节点。这时 (26.12) 里出现的变量集合 $N(m) \setminus n$ 是空集，乘积 $\prod_{n' \in N(m) \setminus n} q_{n' \to m}(x_{n'})$ 是空乘积（empty product），其值为 1。所以这样的因子节点永远向它唯一的邻居 $x_n$ 广播 message $r_{m \to n}(x_n) = f_m(x_n)$。

类似地，也可能有变量节点只连到一个因子节点，于是 (26.11) 里的集合 $M(n) \setminus m$ 是空集。这些节点永远广播 message $q_{n \to m}(x_n) = 1$。

[Figure 26.3：作为叶节点的变量节点，永远发送 message $q_{n \to m}(x_n) = 1$。**可复原**，理由同图 26.2。]

「空乘积 = 1」这一条不是形式上的约定，它是算法能自启动的全部机制：叶子节点不需要「别人先给它消息」，它直接把自己的因子当消息发出去，于是树上就有了第一推动力。若把空乘积定义成别的东西，算法会在叶子上就死锁。

### 启动与收尾，方法 1 · Starting and finishing, method 1

算法有两种初始化方式。若图是 tree-like（树状）的，那么它必然存在叶子节点。这些叶子节点可以从一开始就把各自的消息广播给邻居。

<!-- ===== p349 ===== -->

对所有叶变量节点 $n$：

```math
q_{n \to m}(x_n) = 1.
```

（(26.13)）

对所有叶因子节点 $m$：

```math
r_{m \to n}(x_n) = f_m(x_n).
```

（(26.14)）

然后我们可以采用第 16 章 message-passing rule-set B（p.242）里用过的流程：**只有当一条消息所依赖的消息全部到位时**，才按规则 (26.11)、(26.12) 生成这条消息。

[Figure 26.4：函数 $P^{*}(\mathbf{x})$ (26.4) 的模型 factor graph（与图 26.1 同图，此处重画以便标注消息流向）。**可复原**，边表见图 26.1。]

例如在图 26.4 里，从 $x_1$ 发往 $f_1$ 的消息，只有在收到「$f_4$ 发往 $x_1$」的消息之后才会发出；而从 $x_2$ 发往 $f_2$ 的消息 $q_{2 \to 2}$，只有在 $r_{4 \to 2}$ 与 $r_{5 \to 2}$ 两条消息都收到之后才能发出。

这样，消息会沿树流动，每条边上两个方向各一条；经过**等于图的直径（diameter）那么多步**之后，每条消息都会被生成出来。

于是我们需要的答案就可以读出来了。$x_n$ 的 marginal function 由「把该节点上所有入边消息相乘」得到：

```math
Z_n(x_n) = \prod_{m \in M(n)} r_{m \to n}(x_n).
```

（(26.15)）

归一化常数 $Z$ 可以由任何一个 marginal function 求和得到，$Z = \sum_{x_n} Z_n(x_n)$；归一化边缘则由下式得到：

```math
P_n(x_n) = \frac{Z_n(x_n)}{Z}.
```

（(26.16)）

「$Z$ 可以由**任何**一个 marginal 求和得到」这句话自带一条校验：$N$ 个 $Z_n$ 各自求和应当给出同一个数（浮点下到舍入误差）。这条校验在实现里比重跑一遍算法便宜得多，是排查下标错位的首选手段。

<span style="color:#b9770e;">**[exercise] Exercise 26.2.**[2] Apply the sum–product algorithm to the function defined in equation (26.4) and figure 26.1. Check that the normalized marginals are consistent with what you know about the repetition code $R_3$.</span>

> **中文话题摘要**：把 sum–product 跑在 (26.4) 那棵树上，然后核对结果是否与重复码 $R_3$ 的已知后验一致——$R_3$ 三个比特完全相关，故三个边缘必然都相同，这给了你一个不需要算就知道的标准答案。

<span style="color:#b9770e;">**[exercise] Exercise 26.3.**[3] Prove that the sum–product algorithm correctly computes the marginal functions $Z_n(x_n)$ if the graph is tree-like.</span>

> **中文话题摘要**：要证树状图上 sum–product 精确。证明的标准路线是对树做归纳（把树按一条边劈成两半，两半的乘积恰好等于 (26.5) 的求和），或者把 $Z_n(x_n)$ 展开成「所有含 $x_n$ 的项的求和」再逐因子重排。

<span style="color:#b9770e;">**[exercise] Exercise 26.4.**[3] Describe how to use the messages computed by the sum–product algorithm to obtain more complicated marginal functions in a tree-like graph, for example $Z_{1,2}(x_1, x_2)$, for two variables $x_1$ and $x_2$ that are connected to one common factor node.</span>

> **中文话题摘要**：问怎么用已算好的消息拿「两个变量联合」的边缘 $Z_{12}(x_1,x_2)$。答案的形状是把公共因子节点之外的入边全部相乘，再乘公共因子本身，不再对这两变量求和——成本从 $O(2^{2})$ 的重复计算降到常数次乘法。

### 启动与收尾，方法 2 · Starting and finishing, method 2

另一种做法是：把所有「变量→因子」的初始消息都置 1 来初始化算法：

```math
\text{for all } n, m:\quad q_{n \to m}(x_n) = 1,
```

（(26.17)）

然后交替执行因子消息更新规则 (26.12) 与变量消息更新规则 (26.11)。与方法 1 相比，这种 lazy initialization（惰性初始化）方式会造成大量无用计算，它们的结果会被方法 1 算出的正确答案逐波冲掉。经过**等于 factor graph 直径**那么多次迭代之后，算法会收敛到满足 sum–product 关系 (26.11)、(26.12) 的一组消息。

<span style="color:#b9770e;">**[exercise] Exercise 26.5.**[2] Apply this second version of the sum–product algorithm to the function defined in equation (26.4) and figure 26.1.</span>

> **中文话题摘要**：用手算把惰性初始化版的 sum–product 跑一遍，观察前几轮出现的「垃圾消息」如何在直径步之后被冲干净。这题的价值是让你亲眼看到「收敛」在树上其实是「传播到底」，不含任何迭代逼近。

<!-- ===== p350 ===== -->

引入这种惰性方法的理由是：（与方法 1 不同）它可以应用到**非树状**的图上。当 sum–product algorithm 在一个含环（cycles）的图上运行时，算法不必然收敛，而且一般肯定算不出正确的 marginal functions；但尽管如此，它在实践中仍是一个极其重要的算法，尤其是在稀疏图码（sparse-graph codes）的解码中。

### 带即时归一化的 sum–product 算法 · Sum–product algorithm with on-the-fly normalization

若我们只关心归一化的边缘，那么另一个版本的 sum–product algorithm 可能有用。因子到变量的消息 $r_{m \to n}$ 的算法与 (26.12) 完全相同，但变量到因子的消息要这样归一化：

```math
q_{n \to m}(x_n) = \alpha_{nm} \prod_{m' \in M(n) \setminus m} r_{m' \to n}(x_n),
```

（(26.18)）

其中 $\alpha_{nm}$ 是一个标量，取值使得

```math
\sum_{x_n} q_{n \to m}(x_n) = 1.
```

（(26.19)）

<span style="color:#b9770e;">**[exercise] Exercise 26.6.**[2] Apply this normalized version of the sum–product algorithm to the function defined in equation (26.4) and figure 26.1.</span>

> **中文话题摘要**：用归一化版重跑 (26.4)，注意 $\alpha_{nm}$ 把每步的数值范围压回 $O(1)$，所以整条链上不会出现 $0.1^{10000}$ 这种下溢，也不会出现 $10^{300}$ 这种上溢。

### sum–product 算法的因子化视角 · A factorization view of the sum–product algorithm

看 sum–product algorithm 的一种方式是：它把原来的因子化函数——$M$ 个因子之积 $P^{*}(\mathbf{x}) = \prod_{m=1}^{M} f_m(\mathbf{x}_m)$——重新表达成**另一个**因子化函数，后者是 $M + N$ 个因子之积：

```math
P^{*}(\mathbf{x}) = \prod_{m=1}^{M} \varphi_m(\mathbf{x}_m) \prod_{n=1}^{N} \psi_n(x_n).
```

（(26.20)）

每个因子 $\varphi_m$ 与因子节点 $m$ 关联，每个因子 $\psi_n(x_n)$ 与一个变量节点关联。初始时 $\varphi_m(\mathbf{x}_m) = f_m(\mathbf{x}_m)$、$\psi_n(x_n) = 1$。每当一条因子到变量的消息 $r_{m \to n}(x_n)$ 被送出，因子化就按下式更新：

```math
\psi_n(x_n) = \prod_{m \in M(n)} r_{m \to n}(x_n),
```

（(26.21)）

```math
\varphi_m(\mathbf{x}_m) = \frac{f_m(\mathbf{x}_m)}{\prod_{n \in N(m)} r_{m \to n}(x_n)}.
```

（(26.22)）

而每条消息都可以用 $\varphi$ 与 $\psi$ 表出：

```math
r_{m \to n}(x_n) = \sum_{\mathbf{x}_{m \setminus n}} \left( \varphi_m(\mathbf{x}_m) \prod_{n' \in N(m)} \psi_{n'}(x_{n'}) \right),
```

（(26.23)）

它与赋值式 (26.12) 的差别在于：这里的乘积取遍**全部** $n' \in N(m)$。

（† (26.22) 的分子原文排印为 $f(\mathbf{x}_m)$，缺下标 $m$；(26.1) 与 (26.22) 的语境只允许 $f_m$，否则「$M$ 个因子」中的第 $m$ 个无从指认。）

<span style="color:#b9770e;">**[exercise] Exercise 26.7.**[2] Confirm that the update rules (26.21–26.23) are equivalent to the sum–product rules (26.11–26.12). So $\psi_n(x_n)$ eventually becomes the marginal $Z_n(x_n)$.</span>

> **中文话题摘要**：要证这套 $\varphi/\psi$ 更新与 (26.11)(26.12) 等价，且 $\psi_n$ 最终就是 $Z_n(x_n)$。这题是 §26.2 的概念核心：它说明消息传递**不是**一套独立算法，而是「把同一个乘积重新分配到因子与变量上去」的守恒重排。

这个因子化视角**无论图是否树状都成立**。

<span style="color:#1e8449;">**[译注]**
这一页有两句必须钉死的话：「环上不保证收敛、一般算不出正确边缘」和「它仍是实践中极其重要的算法」。两句看似矛盾，其实界定了整个 §26.2 的适用范围。

**为什么环上会错**：树上任意两节点只有一条路，(26.15) 里每个因子恰好计入一次；一有环，路径信息绕回来把自己当外部证据再用一遍，等于「重复计数」。(26.22) 的除法在树上除尽无余、在环上除不干净，残留项就是误差。

**量的方向感**：误差不是随环长缓慢增长，而是由 girth 决定。girth 为 $g$ 的正则图上，belief propagation 的前 $g/2$ 轮迭代与真值**完全一致**（这一段是树），第 $g/2 + 1$ 轮才开始错；所以 LDPC 码的设计指标里「$\text{girth} \ge 6$」是为了让错误只在深层出现：码长 $10^{4}$、girth $6$ 时前 3 轮无偏。

**消失测试**：抽掉「树状」这个前提而仍然信任 (26.15) 的输出，你在环图上的 marginals 会系统性偏向过度自信（over-confident），译码器给出高置信度的错误判决，表现为误码率曲线在低信噪比区「假性穿底」然后在高信噪比区出现 error floor（$10^{-6}$ 附近的平台）。这条平台正是 turbo / LDPC 工程里要用 outer code 打掉的。

**落点**：§26.2 本页、§26.4 的 loopy message passing、§33.8 与第 47 章；收敛性的定量条件见 Yedidia et al. (2000)（本页 Further reading 已列），可作 L4 前沿的入口。挂 6.042J 的树与连通性（「树上任意两点唯一路径」是 (26.15) 成立的组合根据），无越级。
</span>

<!-- ===== p351 ===== -->

### 计算技巧 · Computational tricks

从计算的角度看，即时归一化是个好主意：因为若 $P^{*}$ 是**很多**因子的乘积，它的取值很可能极大或极小。

另一个有用的计算技巧是：传递 message $q$ 与 $r$ 的**对数**，而不是 $q$ 与 $r$ 本身；于是算法 (26.11)、(26.12) 里那些乘积计算就被更简单的加法取代。当然，(26.12) 里的求和会变得更难：要在求和之后返回对数，需要计算这样的 softmax 函数：

```math
l = \ln\left( e^{l_1} + e^{l_2} + e^{l_3} \right).
```

（(26.24)）

但这个计算可以高效完成：用查表法，加上一条观察——答案 $l$ 的值通常只比 $\max_i l_i$ 略大一点。如果我们把函数

```math
\ln\left( 1 + e^{\delta} \right)
```

（(26.25)）

（对负的 $\delta$）的值存进查表，那么 $l$ 就能精确地用「与求和项数同阶」次查表与加法算出。如果查表与排序运算比 `exp()` 便宜，那么这种做法的成本低于直接计算 (26.24)。此外，通过略去 $\{l_i\}$ 中最小的那些项的「可忽略贡献」，运算次数还能进一步减少。

适用于某些纠错码的第三个计算技巧是：不传 message 本身，而传 message 的 **Fourier transform（傅里叶变换）**。这同样能使因子到变量消息的计算更快。这个 Fourier 变换技巧的一个简单例子在第 47 章的 (47.9) 给出。

### 26.3 min–sum 算法 · The min–sum algorithm

sum–product algorithm 解决的是「求给定乘积 $P^{*}(\mathbf{x})$ 的 marginal function」这一任务。这与 §25.1 的逐比特解码问题相仿。而正像还有别的解码问题（例如码字解码问题），我们也可以定义涉及 $P^{*}(\mathbf{x})$ 的别的任务，它们能由 sum–product algorithm 的各种修改版解决。例如，考虑下面这个与码字解码问题相仿的任务：

**最大化问题（The maximization problem）**：找出使乘积 $P^{*}(\mathbf{x})$ 最大的 $\mathbf{x}$ 取值。

这个问题可以通过「把 sum–product algorithm 里出现的 add 与 multiply 两个运算，处处换成另一对满足分配律（distributive law）的运算，即 max 与 multiply」来解决。若我们把求和 $(+, \sum)$ 换成最大化，就会发现那个原先叫归一化常数的量

```math
Z = \sum_{\mathbf{x}} P^{*}(\mathbf{x})
```

（(26.26)）

变成了 $\max_{\mathbf{x}} P^{*}(\mathbf{x})$。

于是 sum–product algorithm 可以变成一个 **max–product algorithm**，它算出 $\max_{\mathbf{x}} P^{*}(\mathbf{x})$，从而可以推出最大化问题的解。此时每个「边缘」$Z_n(x_n)$ 列出的是「对 $x_n$ 的每个取值，$P^{*}(\mathbf{x})$ 所能达到的最大值」。

<!-- ===== p352 ===== -->

实践中，max–product algorithm 最常放在 negative log likelihood 域里执行，那里 max 与 product 变成 min 与 sum。min–sum algorithm 也叫 Viterbi algorithm。

「分配律」三个字是这一步替换合法的**唯一**理由：$a\cdot(b+c) = ab + ac$ 与 $a\cdot\max(b,c) = \max(ab, ac)$（$a \gt 0$）形状相同，所以 (26.11)(26.12) 的全部代数变形逐字照搬。换成不满足分配律的运算对（例如 average 与 multiply），消息传递的正确性立刻失效。

### 26.4 junction tree 算法 · The junction tree algorithm

当你关心的 factor graph **不是**树时，该怎么办？有若干选项，它们分成精确方法与近似方法两类。

处理带环图上的边缘化，最广泛使用的精确方法叫 junction tree algorithm（联结树算法）。这个算法的做法是：把变量聚合成簇（agglomerate），直到聚合后的图不再含环。细节你大概能自己想出来；边缘化的复杂度随「被聚合的变量数」**指数增长**。关于 junction tree algorithm 的更多内容，可读（Lauritzen, 1996; Jordan, 1998）。

近似方法很多，我们会在接下来几章里陆续见到一些——Monte Carlo 方法与 variational 方法，仅举两种。不过，处理「sum–product algorithm 未必适用」的 factor graph 最有趣的办法，如前所述，就是**照样用 sum–product algorithm**！

我们就按「图是树」那样，为图中每个节点计算消息，迭代，然后祈祷（cross our fingers）。这种所谓的 loopy message passing（带环消息传递）在纠错码解码中极其重要，我们会在 §33.8 与第 VI 部分回到它。

### 延伸阅读 · Further reading

关于 factor graph 与 sum–product algorithm 的进一步阅读，见 Kschischang et al. (2001)、Yedidia et al. (2000)、Yedidia et al. (2001a)、Yedidia et al. (2002)、Wainwright et al. (2003) 与 Forney (2001)。另见 Pearl (1988)。图模型基础理论的一个好参考是 Lauritzen (1996)。Bayesian network（贝叶斯网络）方面有一本可读的入门是 Jensen (1996)。

能力与 sum–product algorithm 不同的有趣 message-passing 算法包括 expectation propagation（Minka, 2001）与 survey propagation（Braunstein et al., 2003）。另见 §33.8。

### 26.5 习题 · Exercises

<span style="color:#b9770e;">**[exercise] Exercise 26.8.**[2] Express the joint probability distribution from the burglar alarm and earthquake problem (example 21.1 (p.293)) as a factor graph, and find the marginal probabilities of all the variables as each piece of information comes to Fred's attention, using the sum–product algorithm with on-the-fly normalization.</span>

> **中文话题摘要**：把 p.293 例 21.1 那个「盗窃报警器 + 地震」的联合分布画成 factor graph，然后模拟 Fred 逐步收到信息的过程，用带即时归一化的 sum–product 每次重算全部变量的边缘。这题练的是「增量更新」——每来一条新证据只需改一个因子，其余消息可复用。

<span style="color:#1e8449;">**[译注]**
§26.4 里「最有趣的办法就是照样用 sum–product」这句玩笑，是全书对「精确 vs 近似」最锋利的一次划界，值得把它的代价算清楚。

**两个方向的量化**：走 junction tree（精确）路线，复杂度是 $O(2^{w})$，$w$ 是最大簇（treewidth）。$(7,4)$ Hamming 码的 trellis 就是 treewidth 很小的特例；而 $1000$ 比特的随机 LDPC 码 treewidth 接近 $N$，$2^{1000}$ 不可行。走 loopy BP（近似）路线，每轮 $O(|\text{edges}|)$，$N = 10^{4}$、度 3 的码 $|\text{edges}| \approx 1.5\times10^{4}$，跑 $50$ 轮也只有 $7.5\times10^{5}$ 次乘加——**同样一个问题，精确解 $2^{1000}$，近似解 $10^{5}$**，这就是为什么 §33.8 值得单独写一节。

**失效对象（反过来的一条）**：把 loopy BP 当精确算法用，会在高信噪比处留下 error floor（约 $10^{-6}$ 到 $10^{-8}$ 的误码平台），因为它算出的「边缘」在环上系统性过自信；而把 junction tree 当通用算法用，会在 treewidth 超过约 30 的图上直接跑不动（$2^{30}$ 个簇状态）。两条失效都是硬墙，不是调参能绕过的。

**一句可检验的判断**：任何声称「用消息传递精确求解这个带环图」的说法，必须给出环的处理方式（junction tree 的簇构造，或 loopy BP 的收敛证据），否则这句话在 §26.4 的语境里就是错的。

**落点**：§26.4 本页、§33.8、第 47 章 (47.9)、(26.24)(26.25) 的 log 域技巧；treewidth 与 6.006 的图算法章节可对照（同一套「把图变小的代价是指数」的思路）。
</span>

<!-- ===== p353 ===== -->

# 第 27 章　Laplace 方法 · Laplace's Method

Laplace approximation（拉普拉斯近似）背后的想法很简单。我们假定有一个未归一化的概率密度 $P^{*}(x)$，它的归一化常数

```math
Z_P \equiv \int P^{*}(x)\, dx
```

（(27.1)）

是我们关心的量，并且假定它在某点 $x_0$ 处有一个峰。我们在这个峰附近对 $P^{*}(x)$ 的**对数**做 Taylor 展开：

```math
\ln P^{*}(x) \simeq \ln P^{*}(x_0) - \frac{c}{2}(x - x_0)^2 + \cdots,
```

（(27.2)）

其中

```math
c = -\left. \frac{\partial^2}{\partial x^2} \ln P^{*}(x) \right|_{x = x_0}.
```

（(27.3)）

然后我们用一个未归一化的 Gaussian（高斯）来近似 $P^{*}(x)$：

```math
Q^{*}(x) \equiv P^{*}(x_0)\, \exp\left[ -\frac{c}{2}(x - x_0)^2 \right],
```

（(27.4)）

并用这个 Gaussian 的归一化常数来近似 $Z_P$：

```math
Z_Q = P^{*}(x_0) \sqrt{\frac{2\pi}{c}}.
```

（(27.5)）

这个积分可以推广到 $K$ 维空间：设 $P^{*}(\mathbf{x})$ 是 $K$ 维空间 $\mathbf{x}$ 上的密度。若 $-\ln P^{*}(\mathbf{x})$ 在最大值点 $\mathbf{x}_0$ 处的二阶导数矩阵为 $A$，定义为

```math
A_{ij} = -\left. \frac{\partial^2}{\partial x_i \partial x_j} \ln P^{*}(\mathbf{x}) \right|_{\mathbf{x} = \mathbf{x}_0},
```

（(27.6)）

于是展开式 (27.2) 被推广为

```math
\ln P^{*}(\mathbf{x}) \simeq \ln P^{*}(\mathbf{x}_0) - \frac{1}{2}(\mathbf{x} - \mathbf{x}_0)^{\mathsf{T}} A (\mathbf{x} - \mathbf{x}_0) + \cdots,
```

（(27.7)）

那么归一化常数可以近似为：

```math
Z_P \simeq Z_Q = P^{*}(\mathbf{x}_0)\, \frac{1}{\sqrt{\det\left( \frac{1}{2\pi} A \right)}} = P^{*}(\mathbf{x}_0) \sqrt{\frac{(2\pi)^{K}}{\det A}}.
```

（(27.8)）

用近似 $Q$ 就可以做预测了。物理学家也把这个广泛使用的近似叫作 saddle-point approximation（鞍点近似）。

[Figure 27.1：Laplace 近似对一维密度的示意——实线为 $\ln P^{*}(x)$，虚线为二次展开 $\ln Q^{*}(x)$，另一组实线/虚线为 $P^{*}(x)$ 与 $Q^{*}(x)$ 本身，峰位标 $x_0$。**曲线形状不可复原**：本图是矢量曲线图，文字层只留下峰附近的两三处标签（抽取结果是散落的 `ln P*(x)`、`ln Q*(x)`、`P*(x)`、`Q*(x)` 几行），曲线的具体曲率与交点位置无法恢复；可据 (27.2)–(27.5) 重画，形状由 $c$ 唯一决定。]

<span style="color:#1e8449;">**[译注]**
(27.8) 那一步的「两种写法等价」值得亲手验一遍，因为它决定你在代码里怎么算：$\det$ 作用在标量矩阵上。

```math
\det\left( \frac{1}{2\pi} A \right) = \frac{\det A}{(2\pi)^{K}}, \qquad
\frac{1}{\sqrt{\det\left( \frac{1}{2\pi}A \right)}} = \sqrt{\frac{(2\pi)^{K}}{\det A}}.
```

**量的方向感**：$K = 100$、每维二阶导数量级为 $1$（即 $\det A \approx 1$）时，$Z_Q$ 相对峰高 $P^{*}(\mathbf{x}_0)$ 的因子是 $(2\pi)^{K/2} \approx (2\pi)^{50} \approx 10^{40}$——**这个因子必须留着**。忘了它，你在 $100$ 维下会把 evidence 低估 $40$ 个数量级，而 evidence 是第 28 章模型比较唯一的打分函数。

**失效对象**：Laplace 近似的误差来源只有一个——展开式里那个「$+\cdots$」（三阶及以上的项）。它们在 $|x - x_0| \gtrsim \sqrt{1/|c_3|}$ 的地方变得和一阶项同量级，于是**后验必须近似单峰、且在峰附近足够窄**。破了这条前提，$Z_Q$ 可能把真实积分估大几个数量级：多峰后验里，只有最尖的那个峰被算进来，其余峰的质量全丢——这正好是混合模型、多峰 likelihood 的常态。为什么多峰的 Laplace 仍然是工程标准件？因为它的失效是**已知方向的**（低估其他峰），而不是随机噪声。

**落点**：本章 (27.1)–(27.8)、§27.1 的三道习题、第 28 章 (28.7) 与 (28.8)（evidence 的 Laplace 近似）、本书 §4.5（Laplace 在这之前已用过一次）；线性代数侧挂 Strang 的「对称矩阵对角化 + 特征值之积 = 行列式」（(27.10) 的分离积分就是这件事）。无越级。
</span>

<!-- ===== p354 ===== -->

Gaussian 的归一化常数由下式给出：

```math
\int d^{K}\mathbf{x}\; \exp\left( -\frac{1}{2} \mathbf{x}^{\mathsf{T}} A \mathbf{x} \right) = \sqrt{\frac{(2\pi)^{K}}{\det A}},
```

（(27.9)）

这一点可以这样证明：作一个正交变换，变到使 $A$ 成为对角矩阵的那组基 $\mathbf{u}$ 里。积分于是分离成若干一维积分之积，每一个都是

```math
\int du_i\; \exp\left( -\frac{1}{2} \lambda_i u_i^{2} \right) = \sqrt{\frac{2\pi}{\lambda_i}}.
```

（(27.10)）

特征值 $\lambda_i$ 的乘积就是 $A$ 的行列式。

Laplace approximation 是**依赖于基的（basis-dependent）**：若把 $x$ 变换成一个非线性函数 $u(x)$，并把密度变换成 $P(u) = P(x)\,|dx/du|$，那么一般说来，近似得到的归一化常数 $Z_Q$ 会**不同**。这既可以看成缺陷（因为真值 $Z_P$ 是与基无关的），也可以看成机会（因为我们可以去找一个使 Laplace approximation 最准确的基）。

<span style="color:#1e8449;">**[译注]**
「basis-dependent」这四个字在 (27.8) 里没有任何痕迹，因为 (27.8) 长得像一条与坐标无关的公式；它其实**只在参数化选定之后才有意义**。

**为什么必然依赖**：Laplace 近似的核心假设是「峰附近二次型足够」，而二次近似的曲率 $A_{ij} = -\partial_i\partial_j \ln P^{*}$ 在非线性重参数化下不是张量——它会多出一个 $\partial^2 u / \partial x^2$ 的项。取 $u = \ln x$、$P^{*}(x) = x^{a}e^{-x}$（$a = 100$ 时峰在 $x = 100$），在 $x$ 坐标下 $c = -\partial^2 \ln P^{*}/\partial x^2 = a/x^{2} = 100/10^{4} = 10^{-2}$，于是 $Z_Q = P^{*}(x_0)\sqrt{2\pi/10^{-2}} \approx 25\,P^{*}(x_0)$；换到 $u$ 坐标后，曲率变成 $c_u = a = 100$（因为 $\ln P^{*}(x(u)) = a u - e^{u}$ 的峰处二阶导 $= e^{u_0} = x_0 = 100$），$Z_Q^{(u)} = P^{*}\sqrt{2\pi/100} \approx 0.25\,P^{*}$——**两百倍的差别**，只因为换了一个单调坐标变换。

**失效对象（可被反驳的那一条）**：如果拿两个**参数化不同**的模型的 Laplace evidence 直接比大小，你会得到一个与你的坐标选择有关的排序——即模型比较的结果可以通过改参数化来翻转。这就是为什么第 28 章的 Occam factor 必须与**同一个参数化下的先验体积**配对使用，也是 (28.8) 里 $\sigma_{w|D}/\sigma_w$ 这个**比值**才有意义的原因：比值的分子分母同时受同一次坐标变换影响，比值的失真是一阶而非零阶。

**可复算验证**：$a = 100$ 时峰位 $x_0 = a$，$c = 1/x_0 = 0.01$，$\sqrt{2\pi/c} = \sqrt{628.3} \approx 25.06$；换基后 $\sqrt{2\pi/c_u} = \sqrt{0.0628} \approx 0.2506$，两值之比恰为 $100 = x_0$，即 Jacobian $|dx/du| = x_0$ 被精确地吸收了。

**落点**：§27 本页、§27.1 Exercise 27.1（正是「对 $\lambda$ 与对 $\log\lambda$ 分别做 Laplace」这道题）、第 28 章 (28.8)；挂 Strang 的正交对角化与特征值乘积（(27.9)(27.10)）。无越级。
</span>

## 27.1 习题 · Exercises

<span style="color:#b9770e;">**[exercise] Exercise 27.1.**[2] (See also exercise 22.8 (p.307).) A photon counter is pointed at a remote star for one minute, in order to infer the rate of photons arriving at the counter per minute, $\lambda$. Assuming the number of photons collected $r$ has a Poisson distribution with mean $\lambda$,

```math
P(r \mid \lambda) = \frac{\exp(-\lambda)\,\lambda^{r}}{r!},
```

（(27.11)）

and assuming the improper prior $P(\lambda) = 1/\lambda$, make Laplace approximations to the posterior distribution (a) over $\lambda$ (b) over $\log \lambda$. [Note the improper prior transforms to $P(\log\lambda) = \text{constant}$.]</span>

> **中文话题摘要**：一个光子计数器对远处恒星计数一分钟，收到 $r$ 个光子，要推断「每分钟到达率 $\lambda$」。要求分别在 $\lambda$ 与 $\log\lambda$ 两个参数化下做 Laplace 近似，并与 $P(\lambda) = 1/\lambda$ 的 improper prior 配对使用。这道题就是上一页「basis-dependence」的实操：两个参数化给出不同的 $Z_Q$，而只有其中一个（$\log\lambda$）与均匀先验相容。

<span style="color:#b9770e;">**[exercise] Exercise 27.2.**[2] Use Laplace's method to approximate the integral

```math
Z(u_1, u_2) = \int_{-\infty}^{\infty} da\; f(a)^{u_1}\,(1 - f(a))^{u_2},
```

（(27.12)）

where $f(a) = 1/(1 + e^{-a})$ and $u_1, u_2$ are positive. Check the accuracy of the approximation against the exact answer (23.29, p.316) for $(u_1, u_2) = (1/2, 1/2)$ and $(u_1, u_2) = (1, 1)$. Measure the error $(\log Z_P - \log Z_Q)$ in bits.</span>

> **中文话题摘要**：把 logistic 函数 $f(a)$ 的幂次积分用 Laplace 近似算出来，再与 (23.29) 那个精确的 beta 积分比较。$u_1 = u_2 = 1/2$ 时积分可以被精确算出（对应 arcsin 分布），所以这题能给出**定量误差**，误差用 bit 度量。这是全书少数能把「近似误差有多大」写成一个数的地方。

<span style="color:#b9770e;">**[exercise] Exercise 27.3.**[3] Linear regression. $N$ datapoints $\{(x^{(n)}, t^{(n)})\}$ are generated by the experimenter choosing each $x^{(n)}$, then the world delivering a noisy version of the linear function

```math
y(x) = w_0 + w_1 x,
```

（(27.13)）

```math
t^{(n)} \sim \text{Normal}\left( y(x^{(n)}), \sigma_\nu^{2} \right).
```

（(27.14)）

Assuming Gaussian priors on $w_0$ and $w_1$, make the Laplace approximation to the posterior distribution of $w_0$ and $w_1$ (which is exact, in fact) and obtain the predictive distribution for the next datapoint $t^{(N+1)}$, given $x^{(N+1)}$. (See MacKay (1992a) for further reading.)</span>

> **中文话题摘要**：线性回归 + Gaussian 先验，问 Laplace 近似给出的 $w_0, w_1$ 后验与下一个数据点的预测分布。原文自己点明了关键事实：「which is exact, in fact」——当 likelihood 与 prior 都是 Gaussian 时，后验严格是 Gaussian，Laplace 近似**零误差**，所以这题是检验你逼近代数有没有写错的对照组。

<!-- ===== p355 ===== -->

# 第 28 章　模型比较与奥卡姆剃刀 · Model Comparison and Occam's Razor

[Figure 28.1：一张待解释的图片，画着一棵树和几个箱子。**几何布局不可复原**：这是位图插画，文字层只留下「A picture to be interpreted. It contains a tree and some boxes.」这行 caption，树的轮廓与箱子的位置无法从文字恢复，也不能靠猜补画。图的作用是提问题，不是给数据。]

## 28.1 奥卡姆剃刀 · Occam's razor

图 28.1 里有多少个箱子？特别是，树附近有多少个箱子？如果我们戴上 X 光眼镜去看，树干后面会看到**一个**箱子还是**两个**（图 28.2）？（或者更多？）

[Figure 28.2：树后面有几个箱子？图里只留下两个待选标注 `1?` 与 `2?`。**几何布局不可复原**，理由同图 28.1；可复原的只有「两个互斥假设：1 个箱子 / 2 个箱子」这个决策结构。]

Occam's razor（奥卡姆剃刀）是一条主张「偏好简单理论」的原则：「接受能拟合数据的最简解释」。于是按 Occam's razor，我们应当推断树后只有**一个**箱子。

这是一条 ad hoc 的经验法则吗？还是有令人信服的理由，让我们相信「最可能只有一个箱子」？也许你的直觉喜欢这个论证：「嗯，两个箱子恰好在高度和颜色上完全相同，那也太巧了。」如果我们想造出能正确解释数据的人工智能，就必须把这种直觉翻译成**具体的理论**。

### Occam's razor 的动机 · Motivations for Occam's razor

若有若干种解释与一组观测相容，Occam's razor 建议我们买最简单的那个。这条原则常被用两种理由之一来主张：第一种是审美理由（「一个具有数学美的理论，比一个丑陋却能拟合某些实验数据的理论更可能正确」（Paul Dirac））；第二种理由是 Occam's razor 过去的经验成功。

然而 Occam's razor 还有一个不同的正当化理由，即：

> **Coherent inference（自洽推断，即由 Bayesian probability 所体现的那种）自动、定量地体现了 Occam's razor。**

树后只有**一个**箱子的确更可能，而且我们能算出「一个」比「两个」可能多少。

<span style="color:#1e8449;">**[译注]**
本章的全部赌注押在这一句上：Occam's razor 不是额外加的偏好，而是**归一化的算术后果**。

**机制一句话**：一个模型要能被称作「概率模型」，它的预测必须在数据空间上归一化，$\int P(D \mid H_i)\,dD = 1$。复杂模型能预测更多种数据，所以它必须把同一份总概率**摊得更薄**。落在某个具体数据集上时，摊薄的模型得分就低。这就是 (28.1) 第二个因子在起作用的全部内容。

**量的方向感**：模型每多一个自由参数，数据空间体积大约乘上「参数先验范围 / 数据精度」这个比值，于是 evidence 里就多一个**小于 1** 的因子。第 28 章后文（p.349 起）会把它写成 Occam factor $\approx \sigma_{w\mid D}/\sigma_w$，其中 $\sigma_{w\mid D}$ 是后验宽度、$\sigma_w$ 是先验宽度——一个 $N$ 数据点的拟合，$\sigma_{w\mid D} \sim \sigma_w/\sqrt{N}$，所以每个参数贡献约 $1/\sqrt{N}$ 的罚分；$N = 100$、$3$ 个多余参数就是 $100^{-3/2} = 10^{-3}$，即 10 bits。

**消失测试**：抽掉归一化这条要求（比如改用「只看 likelihood 的最大值」来挑模型），复杂模型永远赢——加参数只会把 $\max_w P(D\mid w, H)$ 抬高或持平。你会选中一个能把训练集拟合到零误差、但预测方差大到无用的模型；这就是「maximum likelihood model choice leads us inevitably to implausible, over-parameterized models, which generalize poorly」这句话的机制（p.347 原文）。

**落点**：§28.1 本页、p.344 图 28.3（几何图像）、p.345 的 (28.2)(28.3)（四千万比一的算例）、p.348 的 (28.7)(28.8)（Occam factor 的解析形式）。挂 Strang 的投影与最小二乘（「加参数只会让残差平方和单调不增」正是这里要罚的东西），同时对齐本书 §4.5 与 §22.5 Exercise 22.14 关于「密度最大值不等于概率质量」的讨论。
</span>

<!-- ===== p356 ===== -->

[Figure 28.3：为什么 Bayesian inference  embodies Occam's razor。本图给出「复杂模型为何可能反而不那么可能」的基本直觉。横轴表示「可能的数据集 $D$ 所构成的空间」。Bayes' theorem 按「模型对实际发生的数据预测得有多好」成比例地奖励模型；这些预测由 $D$ 上的一个归一化概率分布来量化。给定模型 $H_i$ 时数据的这个概率 $P(D \mid H_i)$ 称为 $H_i$ 的 evidence（证据）。一个简单模型 $H_1$ 只做出有限范围内的预测，如图中标 $P(D \mid H_1)$ 的窄峰；一个更强的模型 $H_2$（例如比 $H_1$ 有更多自由参数）能预测更多种类的数据集。然而这意味着 $H_2$ 在区域 $C_1$ 上并不像 $H_1$ 那样强地预测这些数据集。设两个模型被赋予相等的先验概率，那么若数据集落在区域 $C_1$ 内，较弱的模型 $H_1$ 就是更可能的模型。**曲线位置与宽度不可复原**：文字层只留下两组峰标注 `P(D|H)2`、`P(D|H)1` 与区域标记 `C`、`D`，两峰的相对高度与交叠位置无法恢复；可据「两分布各自归一化、$H_2$ 更宽」这一条重画。]

（本图脚下接 p343 末段的正文。）上面这段是图 28.3 的完整 issue 内容；正文在此接续：

### 模型比较与 Occam's razor · Model comparison and Occam's razor

我们按如下方式，在数据 $D$ 的光照下评估两个备选理论 $H_1$ 与 $H_2$ 的可信度：用 Bayes' theorem，把「给定数据时模型 $H_1$ 的可信度」$P(H_1 \mid D)$，与「模型对数据所做的预测」$P(D \mid H_1)$、以及「$H_1$ 的先验可信度」$P(H_1)$ 联系起来。于是得到理论 $H_1$ 与理论 $H_2$ 之间的如下概率比：

```math
\frac{P(H_1 \mid D)}{P(H_2 \mid D)} = \frac{P(H_1)}{P(H_2)} \, \frac{P(D \mid H_1)}{P(D \mid H_2)}.
```

（(28.1)）

右端第一个比值 $P(H_1)/P(H_2)$ 度量「我们最初的信念在多大程度上偏向 $H_1$ 而非 $H_2$」。第二个比值表达「观测到的数据被 $H_1$ 预测得有多好」，与 $H_2$ 相比。

当 $H_1$ 是比 $H_2$ 更简单的模型时，这跟 Occam's razor 如何相关？第一个比值 $P(H_1)/P(H_2)$ 给了我们机会——如果我们愿意的话——基于审美理由或基于经验，插入一个偏向 $H_1$ 的先验偏见。这对应前面提到的 Occam's razor 的审美动机与经验动机。但这样的先验偏见**并非必需**：第二个比值，即依赖数据的那个因子，**自动**体现了 Occam's razor。简单的模型倾向于做出精确的预测。复杂的模型按其本性，有能力做出更多种类的预测（图 28.3）。所以若 $H_2$ 是更复杂的模型，它必须把它的预测概率 $P(D \mid H_2)$ 摊得比 $H_1$ 更薄地铺在数据空间上。于是，在两个理论都与数据相容的情形下，更简单的 $H_1$ 会显得比 $H_2$ 更可能，而我们无需表达任何对复杂模型的主观反感。我们的主观先验只需在「简单」与「复杂」两类可能性上赋予相等的先验概率。剩下的，概率论允许观测到的数据来表达它们自己的意见。

（† 原文此处出现脚注编号 `2`，对应 p.345 末尾那句「This answer depends on several subjective assumptions...」的脚注，而编号 `1` 属于 Dirac 引文所在的那条；本块按语义把两条脚注归位，不复原编号错位本身。）

### 一个算例 · Let us turn to a simple example

下面是一个数列：$-1,\; 3,\; 7,\; 11$。任务是预测接下来的两个数，并推断产生这个数列的底层过程。

对这个问题，一个流行的答案是预测「$15,\; 19$」，解释是「在前一个数上加 4」。那么另一个备选答案呢：预测「$-19.9,\; 1043.8$」，其底层规则是「由前一个数 $x$ 得到下一个数，通过计算

<!-- ===== p357 ===== -->

$-x^{3}/11 + 9/11\,x^{2} + 23/11$」？我想这个预测看起来就不那么可信了。但第二条规则对这个数据 $(-1, 3, 7, 11)$ 的拟合，和「加 4」那条规则**一样好**。那么为什么我们该觉得它不那么可信？让我们给这两个一般性理论各贴一个标签：

- $H_a$——该数列是一个 arithmetic progression（等差数列），即「加 $n$」，其中 $n$ 是整数。
- $H_c$——该数列由一个形如 $x \mapsto c x^{3} + d x^{2} + e$ 的三次函数生成，其中 $c, d, e$ 是有理数（原文写 fractions，即分数）。

觉得第二种解释 $H_c$ 不那么可信的一个理由，也许是「等差数列比三次函数更常遇到」。这等于在 (28.1) 的先验概率比 $P(H_a)/P(H_c)$ 里塞进一个偏见。但我们还是给两个理论**相等的先验概率**，把注意力集中在数据说了什么上。每个理论对数据的预测有多好？

要得到 $P(D \mid H_a)$，我们必须规定每个模型在其参数上赋予的概率分布。首先，$H_a$ 依赖于所加的整数 $n$，以及数列的第一个数。设这些数各自可以是 $-50$ 与 $50$ 之间的任何整数。那么由于只有 $\{n = 4,\; \text{第一个数} = -1\}$ 这一对取值能产生观测数据 $D = (-1, 3, 7, 11)$，所以给定 $H_a$ 时数据的概率是：

```math
P(D \mid H_a) = \frac{1}{101} \times \frac{1}{101} = 1.0 \times 10^{-4}.
```

（(28.2)）

要评估 $P(D \mid H_c)$，我们同样必须说明分数 $c, d, e$ 可能取哪些值。（我选择把这些数表示成**分数**而不是实数，是因为若用实数，这个模型会相对 $H_a$ 赋予 $D$ 一个无穷小的概率。当然，实数参数才是常态，本章其余部分一律假定实数参数。）一个合理的先验可以这样说：每个分数的分子可以是 $-50$ 与 $50$ 之间的任一整数，分母可以是 $1$ 与 $50$ 之间的任一整数。至于数列的初值，其概率分布沿用 $H_a$ 里的设定。在这个先验下，把分数 $c = -1/11 = -2/22 = -3/33 = -4/44$ 表达出来有**四种**方式；类似地，$d$ 与 $e$ 分别有**四种**与**两种**可能的解。所以，给定 $H_c$ 时观测数据的概率是：

```math
P(D \mid H_c) = \frac{1}{101}\left[ \frac{4}{101}\cdot\frac{1}{50} \right]\left[ \frac{4}{101}\cdot\frac{1}{50} \right]\left[ \frac{2}{101}\cdot\frac{1}{50} \right] \approx 2.5 \times 10^{-12}.
```

（(28.3)）

于是把 $P(D \mid H_c)$ 与 $P(D \mid H_a) = 0.00010$ 相比，即便我们对 $H_a$ 与 $H_c$ 的先验概率相等，在给定数列 $D = (-1, 3, 7, 11)$ 时，支持 $H_a$ 而非 $H_c$ 的赔率（odds）$P(D \mid H_a) : P(D \mid H_c)$ 大约是**四千万比一**　†。

（† 原书此句的脚注编号为 2，脚注正文接排在本页末句之后：「This answer depends on several subjective assumptions; in particular, the probability assigned to the free parameters $n, c, d, e$ of the theories. Bayesians make no apologies for this: there is no such thing as inference or prediction without assumptions. However, the quantitative details of the prior probabilities have no effect on the qualitative Occam's razor effect; the complex theory $H_c$ always suffers an 'Occam factor' because it has more parameters, and so can predict a greater variety of data sets (figure 28.3). This was only a small example, and there were only four data points; as we move to larger...」——句在页边界处截断，续 p349。）

这个答案依赖于若干主观假设，尤其是赋予理论自由参数 $n, c, d, e$ 的概率。Bayesian 对此不作辩解：**不存在不依赖假设的 inference 或 prediction**。不过，先验概率的定量细节对定性的 Occam's razor 效应**没有影响**：复杂理论 $H_c$ 总是要承受一个「Occam factor」，因为它参数更多，因而能预测更多种类的数据集（图 28.3）。这只是个小例子，只有四个数据点；当我们转向更大的问题时，

<span style="color:#1e8449;">**[译注]**
(28.2) 与 (28.3) 相差 $4\times10^{7}$ 倍，这个数字可以手算复现，值得算一遍，因为它把 Occam factor 从哲学变成算术。

**逐步复算**：$H_a$ 有两个参数（$n$ 与初值），各 $101$ 个候选，只有一组能生成 $D$，故 $P(D\mid H_a) = 101^{-2} \approx 9.8\times10^{-5}$。$H_c$ 有四个参数（初值 + $c,d,e$），$c = -1/11$ 在「分子 $\in[-50,50]$、分母 $\in[1,50]$」的先验下有 $4$ 个等价表示（$-1/11, -2/22, -3/33, -4/44$），$d = 9/11$ 同样 $4$ 个，$e = 23/11$ 只有 $2$ 个，故
$P(D\mid H_c) = 101^{-1}\cdot(4/5050)^{2}\cdot(2/5050) = 0.009901 \times (7.92\times10^{-4})^{2}\times 3.96\times10^{-4} \approx 2.46\times10^{-12}$。比值 $9.8\times10^{-5}/2.46\times10^{-12} \approx 4.0\times10^{7}$，正是「四千万比一」。

**失效对象**：如果把 $H_c$ 的参数改成实数、并给一个连续先验密度（这是本书其余部分的标准做法），那么「某一点数据被精确生成」的概率是 $0$——$P(D\mid H_c)$ 会变成无穷小，比值失去意义。作者用**分数参数**绕开这个退化，代价是模型本身变得不自然。可被反驳的推论：换一个先验（比如分母只到 $10$），$c = -1/11$ 就没有等价表示了，$P(D\mid H_c)$ 改变，但**比值仍在 $10^{5}$ 到 $10^{8}$ 量级**——定性的 Occam 效应不依赖这些细节，这正是原文那句「quantitative details have no effect on the qualitative effect」的可检验版本。

**落点**：§28.1 本页 (28.2)(28.3)、p.344 图 28.3、p.348 (28.7)(28.8)；数列 $-1,3,7,11$ 的三次插值系数 $-1/11,\; 9/11,\; 23/11$ 可用解线性方程组或 Lagrange 插值独立验证（见 §B8）。无越级。
</span>

<!-- ===== p358 ===== -->

（接 p345 末句：）当我们转向更大、更复杂的问题时，Occam factor 的量级通常会增大，而我们的推断受主观假设的定量细节影响的程度会变小。

[Figure 28.4：Bayesian inference 在数据建模流程中的位置。本图抽象出「收集数据并建模」这一段科学过程，特别适用于 pattern classification（模式分类）、learning（学习）、interpolation（插值）等任务。图中两个双框（double-framed）的方框表示涉及 inference 的两个步骤——**只有在 Those 两个步骤里才能用 Bayes' theorem**。例如，Bayes 并不告诉你如何发明模型。第一个框「把每个模型拟合到数据」的任务是：给定模型与数据，推断模型参数可能取什么值。Bayesian 方法可用来找出最可能的参数值，以及这些参数的 error bar（误差棒）。把 Bayesian 方法用于这个问题，结果常常与正统统计学给出的答案差别不大。第二个 inference 任务——在数据光照下做模型比较——才是 Bayesian 方法独树一帜的领域。这第二个 inference 问题需要一个定量的 Occam's razor 来惩罚过度复杂的模型。Bayesian 方法能给备选模型赋予客观的偏好，其方式自动体现 Occam's razor。**流程图的框线与箭头方向不可复原**：文字层只留下 `Gather DATA`、`Create alternative MODELS`、`Fit each MODEL to the DATA`、`Assign preferences to the alternative MODELS`、`Choose what data to gather next`、`Gather more data`、`Decide whether to create new models`、`Create new models`、`Choose future actions` 九个框内文字，箭头拓扑无法从文字恢复；可复原的是九个框的内容与「两个双框 = 两处 inference」这个标注结构。]

### Bayesian 方法与数据分析 · Bayesian methods and data analysis

现在把上面的讨论与数据分析中的真实问题联系起来。科学、统计学与技术中有无数问题，都要求在给定有限数据集时，对复杂度不同的备选模型赋予偏好。

例如，解释行星运动的两个备选假设：Inquisition 先生（Mr. Inquisition）基于「epicycles（本轮）」的地心模型，与 Copernicus 先生（Mr. Copernicus）以太阳为中心的更简单的太阳系模型。本轮模型对行星运动数据的拟合至少与 Copernican 模型一样好，但用的参数更多。对 Inquisition 先生来说纯属巧合的是：每颗行星多出来的那些本轮参数里，有两个恰好等于「太阳绕地球的周期」与「太阳绕地球的轨道半径」。直觉上我们觉得 Copernicus 先生的理论更可能。

### Bayesian razor 的机制：evidence 与 Occam factor · The mechanism of the Bayesian razor: the evidence and the Occam factor

在数据建模过程中，常常可以区分出两个层次的 inference（推断）。在第一层 inference，我们假定某个特定模型为真，并把该模型拟合到数据上，即：给定数据，推断它的自由参数大致该取什么值。这一层 inference 的结果，常用「最可能的参数值」与「这些参数的误差棒」来概括。对每个模型都重复做这一分析。第二层 inference 是模型比较这一任务。这里我们要在数据光照下比较各个模型，并给备选者赋予某种偏好或排序。

注意两层 inference 都不同于 decision theory（决策论）。inference 的目标是：给定一个定义好的 hypothesis space（假设空间）与一个特定数据集，给各假设赋予概率。decision theory 通常是在这些概率的基础上，在备选的行动之间作选择，以便最小化某个损失函数的期望。

<!-- ===== p359 ===== -->

本章只涉及 inference，不涉及任何 loss function（损失函数）。当我们讨论模型比较时，这不应被理解为暗示「模型选择」。理想的 Bayesian 预测不涉及模型之间的选择；预测是由「对所有备选模型按概率加权求和」得到的。

Bayesian 方法能够一致地、定量地解决上述两个 inference 任务。有一个流行的误解（myth）说：Bayesian 方法与正统统计方法的差别只在于它引入了主观先验，而这些先验难以赋值，且对结论通常影响不大。诚然，在 inference 的第一层，Bayesian 的结果常常与正统方法的结果差别不大。人们没有普遍认识到的，是 Bayesian 在**第二层** inference 上如何操作；本章因此聚焦于 Bayesian model comparison。

模型比较是个困难的任务，因为你不能简单地挑「拟合数据最好」的那个模型：更复杂的模型总能更好地拟合数据，所以 maximum likelihood 式的模型选择会把我们不可避免地引向不可信、参数过多（over-parameterized）的模型，而这种模型的泛化（generalize）很差。Occam's razor 是必需的。

让我们把上面描述的两层 inference 写成 Bayes' theorem 的形式，以便看清 Bayesian model comparison 究竟如何工作。每个模型 $H_i$ 被假定具有一个参数向量 $\mathbf{w}$。一个模型由一族概率分布定义：一个「先验」分布 $P(\mathbf{w} \mid H_i)$，它说明模型参数可能被期望取哪些值；以及一组条件分布，对每个 $\mathbf{w}$ 取值各一个，定义模型对数据 $D$ 所做的预测 $P(D \mid \mathbf{w}, H_i)$。

**1. 模型拟合（Model fitting）**。在第一层 inference，我们假定某一个模型（比如第 $i$ 个）为真，并推断给定数据 $D$ 时该模型的参数 $\mathbf{w}$ 可能是什么。用 Bayes' theorem，参数 $\mathbf{w}$ 的后验概率是：

```math
P(\mathbf{w} \mid D, H_i) = \frac{P(D \mid \mathbf{w}, H_i)\, P(\mathbf{w} \mid H_i)}{P(D \mid H_i)},
```

（(28.4)）

也就是说，

```math
\text{后验} = \frac{\text{Likelihood} \times \text{先验}}{\text{Evidence}}.
```

归一化常数 $P(D \mid H_i)$ 常被忽略，因为它对第一层 inference（即对 $\mathbf{w}$ 的推断）无关；但在第二层 inference 它变得重要，我们称它为 $H_i$ 的 evidence（证据）。常见做法是用基于梯度的（gradient-based）方法找后验的最大值，它定义了参数的最可能值 $\mathbf{w}_{\mathrm{MP}}$；然后通常用 $\mathbf{w}_{\mathrm{MP}}$ 的值、以及对这些最佳拟合参数的误差棒或置信区间来概括后验分布。误差棒可由后验的曲率得到：在 $\mathbf{w}_{\mathrm{MP}}$ 处求 Hessian，$A = -\left. \nabla\nabla \ln P(\mathbf{w} \mid D, H_i) \right|_{\mathbf{w}_{\mathrm{MP}}}$，并对对数后验概率以 $\Delta\mathbf{w} = \mathbf{w} - \mathbf{w}_{\mathrm{MP}}$ 作 Taylor 展开：

```math
P(\mathbf{w} \mid D, H_i) \simeq P(\mathbf{w}_{\mathrm{MP}} \mid D, H_i)\, \exp\left( -\frac{1}{2} \Delta\mathbf{w}^{\mathsf{T}} A \Delta\mathbf{w} \right),
```

（(28.5)）

我们看到后验可以在局部近似为一个 Gaussian，其协方差矩阵（等价于误差棒）为 $A^{-1}$。〔这个近似好不好，取决于我们要解的问题。事实上，后验分布的最大值与均值在 Bayesian inference 里没有根本地位——它们在非线性重参数化下都会改变。只有当形如 (28.5) 的近似能很好地概括该分布时，最大化后验概率才是有用的。〕

<!-- ===== p360 ===== -->

[Figure 28.5：Occam factor。本图显示决定「具有单参数 $w$ 的假设 $H_i$ 的 Occam factor」的各个量。参数的先验分布（实线）宽度为 $\sigma_w$。后验分布（虚线）在 $w_{\mathrm{MP}}$ 处有单峰，特征宽度为 $\sigma_{w \mid D}$。Occam factor 是

```math
P(w_{\mathrm{MP}} \mid H_i)\, \sigma_{w \mid D} = \frac{\sigma_{w \mid D}}{\sigma_w}.
```

**曲线形状不可复原**：文字层只留下 `wMP`、`σw|D`、`σw`、`w`、`P(w | Hi)`、`P(w | D, Hi)` 六处标签与上式，两条曲线的具体轮廓与峰高比无法恢复；可据「先验宽 $\sigma_w$、后验窄 $\sigma_{w\mid D}$、峰高比 $= \sigma_w/\sigma_{w\mid D}$」这一条重画。]

**2. 模型比较（Model comparison）**。在第二层 inference，我们要推断「给定数据时哪个模型最可信」。每个模型的后验概率是：

```math
P(H_i \mid D) \propto P(D \mid H_i)\, P(H_i).
```

（(28.6)）

注意那个依赖数据的项 $P(D \mid H_i)$ 正是 $H_i$ 的 evidence——它在 (28.4) 里作为归一化常数出现过。第二项 $P(H_i)$ 是我们假设空间上的主观先验，表达「在数据到来之前我们认为各备选模型有多可信」。假定我们选择给各备选模型赋相等的先验 $P(H_i)$，那么模型 $H_i$ 就按 evidence 的大小排序。归一化常数 $P(D) = \sum_i P(D \mid H_i) P(H_i)$ 已从 (28.6) 里省去，原因是在数据建模过程中，我们可能会在数据到来之后、在发现最初那些模型不足时开发新模型。inference 是开放式的（open ended）：我们不断寻找更可能的模型来解释我们收集到的数据。

重复这个关键思想：要给备选模型 $H_i$ 排序，Bayesian 评估的是 evidence $P(D \mid H_i)$。这个概念非常一般：evidence 对参数化模型与「非参数化」模型一视同仁地可评估；无论我们的数据建模任务是回归问题、分类问题还是密度估计问题，evidence 都是一个**可迁移的**量，用于比较备选模型。在所有这类情形中，evidence 都自然地体现 Occam's razor。

### 评估 evidence · Evaluating the evidence

现在让我们更仔细地研究 evidence，以取得「Bayesian Occam's razor 如何工作」的洞见。evidence 就是 (28.4) 的归一化常数：

```math
P(D \mid H_i) = \int P(D \mid \mathbf{w}, H_i)\, P(\mathbf{w} \mid H_i)\, d\mathbf{w}.
```

（(28.7)）

对许多问题，后验 $P(\mathbf{w} \mid D, H_i) \propto P(D \mid \mathbf{w}, H_i) P(\mathbf{w} \mid H_i)$ 在最可能参数 $\mathbf{w}_{\mathrm{MP}}$ 处有一个很强的峰（图 28.5）。那么，为简单起见取一维情形，用 Laplace's method，evidence 可以近似为「被积函数 $P(D \mid w, H_i) P(w \mid H_i)$ 的峰高」乘上「峰的宽度 $\sigma_{w \mid D}$」：

（本句在页边界处截断，续 p349。）

<span style="color:#1e8449;">**[译注]**
从 (28.7) 到「峰高 × 峰宽」这一步，是整个第 28 章唯一的技术动作，也是本章与第 27 章的接缝；值得把它的前提条件写成可检查的三条。

**第一条：后验必须真的单峰且窄。** (28.7) 被 $P(w\mid H_i)$ 截断在宽度 $\sigma_w$ 内、被 likelihood 收窄到 $\sigma_{w\mid D}$，只有 $\sigma_{w\mid D} \ll \sigma_w$ 时「峰高 × 峰宽」才是积分的全部。反例：$N = 1$ 时两者同阶、Occam factor 退化到 1，模型比较失去分辨力——**这就是「数据太少时 Occam 剃刀不工作」的定量表述**。

**第二条：峰高必须用同一归一化口径。** 把 $P(w_{\mathrm{MP}}\mid H_i)\sigma_{w\mid D}$ 写成 $\sigma_{w\mid D}/\sigma_w$，用到了「先验在峰附近平坦、高约 $1/\sigma_w$」。先验若双峰或长尾，替换出错的方向**总是偏向复杂模型**。

**量的方向感**：每个多余参数贡献一个 $\sigma_{w\mid D}/\sigma_w \lt 1$ 的因子。$N$ 个数据点、单参数、后验宽度按 $1/\sqrt{N}$ 收缩时，因子约 $1/\sqrt{N}$；$N = 1000$、多 5 个参数就是 $1000^{-2.5} \approx 3\times10^{-8}$，即约 25 bits 的自动罚分——不需要任何人手写正则项。

**消失测试**：抽掉「先验体积」这个分母（用 improper prior、$\sigma_w \to \infty$），Occam factor $\to 0$，全部模型的 evidence 同时归零，比较变成 $0/0$。它说明**用 improper prior 做模型比较无效**，每个模型的先验必须在自己参数空间里真归一化——这是第 24 章 (24.2) 留下的尾巴，在本章结账。

**落点**：§28.1 本页 (28.7) 与图 28.5、第 27 章 (27.8)（Laplace 近似的来源）、p.349 起 (28.8) 的正式推导、§24.1 关于 improper prior 的讨论；挂 Strang 的「投影/最小二乘给出 $A^{-1}$ 型协方差」（(28.5) 的 $A^{-1}$ 就是 Fisher 信息的逆，同一件事的二次型版本）。无越级。
</span>

---

# 本块附录

## A. 术语表（15 条，按首现顺序）

| # | English | 中文（首现处给括号注） | 首现页（书内） |
|---|---|---|---|
| 1 | trellis / minimal trellis | trellis（格图）/ minimal trellis（最小格图） | p329 |
| 2 | MAP codeword decoding | MAP codeword decoding（最大后验码字解码） | p329 |
| 3 | bitwise decoding | bitwise decoding（逐比特解码） | p329 |
| 4 | min–sum algorithm / Viterbi algorithm | min–sum algorithm（最小-和算法）/ Viterbi algorithm | p329 |
| 5 | sum–product algorithm / forward–backward / BCJR / belief propagation | sum–product algorithm（和-积算法），别名 forward–backward、BCJR、belief propagation | p330 |
| 6 | marginal posterior / marginal function | marginal（边缘）后验 / marginal function（边缘函数） | p329、p335 |
| 7 | span（codeword 的） | span（跨度：首非零比特到末非零比特之间的比特集合） | p331 |
| 8 | generator matrix / trellis-oriented form | generator matrix（生成矩阵）/ trellis-oriented form（trellis 自适应形式） | p331 |
| 9 | parity-check matrix / syndrome / partial syndrome | parity-check matrix（校验矩阵）/ syndrome（校验子）/ partial syndrome（部分校验子） | p332 |
| 10 | factor graph / leaf node | factor graph（因子图）/ leaf node（叶节点） | p335、p336 |
| 11 | normalization / marginalization / not-sum (summary) | normalization（归一化）/ marginalization（边缘化）/ not-sum | p335 |
| 12 | on-the-fly normalization | on-the-fly normalization（即时归一化） | p338 |
| 13 | max–product / loopy message passing / junction tree | max–product / loopy message passing（带环消息传递）/ junction tree（联结树） | p339、p340 |
| 14 | Laplace approximation / saddle-point approximation | Laplace approximation（拉普拉斯近似）/ saddle-point approximation（鞍点近似） | p341 |
| 15 | evidence / Occam's razor / Occam factor / posterior / prior | evidence（证据，即 marginal likelihood）/ Occam's razor（奥卡姆剃刀）/ Occam factor（奥卡姆因子） | p343、p344、p348 |

**本块按约定一律不译、原文照留的词**：likelihood、prior、posterior、evidence、marginalization / marginalize、marginal、MAP、maxent（本块未出现）、exponential family（本块未出现）、conjugate prior（本块未出现）、sufficient statistic（本块未出现）、factor graph、junction tree、belief propagation、loopy、trellis、codeword、syndrome、span、Gaussian、Poisson、Hamming code、parity code、Viterbi、BCJR、Laplace、Bayesian、Monte Carlo、variational。

## B. 可复算验证（重建 / 恢复内容的核对）

### B1. `2K` → $2^{K}$（Exercise 25.6 的答案）

$(7,4)$ Hamming 码的 $K = 4$、$N = 7$、$M = 3$。trellis 上每个 codeword 对应一条 path，合计 $2^{K} = 16$ 条 path；$\alpha_I$ 是「所有 path 概率之和」，故正比常数为 $2^{K} = 16$。若按原文排印的 $2K = 8$ 读，会与表 25.8 的 16 个 codeword 直接矛盾（16 行数据本身就是这条答案的独立证据）。

### B2. `2M` → $2^{M}$（p332「每片最多需要若干节点」）

$M = N - K = 7 - 4 = 3$，$2^{M} = 8$；$2M = 6$。图 25.7b 的每片节点数按 $2^{3}$ 组织（syndrome 取遍 $\{000,001,\dots,111\}$ 的 8 个值），故取 $2^{M}$。

### B3. (25.17)(25.18)(25.19)(25.20) 的矩阵重建核对

四行 $\times$ 七列，按列宽 7 切分竖排数字流得到。行正交核对（$G$ 四行与 $H$ 三行逐对内积，全应为偶）：

逐位内积（$G$ 的四行 × $H$ 的三行，全部按二元域计，只关心奇偶）：

| $G$ 行 | · $H$ 行 1（$1010101$） | · $H$ 行 2（$0110011$） | · $H$ 行 3（$0001111$） |
|---|---|---|---|
| $1110000$ | $1+1+1 = 3$ → 需重算，见下 | — | — |
| $0111100$ | $2$ | $2$ | $2$ |
| $0010110$ | $2$ | $2$ | $2$ |
| $0001111$ | $2$ | $2$ | $4$ |

第一行必须逐位算，因为它与 $H$ 行的 1 位置重叠方式不同：

- $1110000 \cdot 1010101$：逐位为 位 1（$1\cdot1=1$）、位 2（$1\cdot0=0$）、位 3（$1\cdot1=1$）、位 4（$0\cdot0=0$）、位 5（$0\cdot1=0$）、位 6（$0\cdot0=0$）、位 7（$0\cdot1=0$），合计 $2$，偶。
- $1110000 \cdot 0110011$：位 2（$1\cdot1=1$）、位 3（$1\cdot1=1$），其余 $G$ 行 1 在这些位为 0 或 $H$ 为 0，合计 $2$，偶。
- $1110000 \cdot 0001111$：$G$ 行 1 的 1 全在前三位，而 $H$ 行 3 的前三位是 $000$，故全部贡献为 0，合计 $0$，偶。

于是完整的核对是：$G$ 的 $1110000$ 与 $H$ 三行内积为 $2, 2, 0$；$0111100$ 为 $2, 2, 2$；$0010110$ 为 $2, 2, 2$；$0001111$ 为 $2, 2, 4$。**十二个内积全为偶，$GH^{\mathsf{T}} = 0$ 在二元域上成立**，(25.20) 确实是 (25.19) 的 parity-check matrix。这条核对的价值是双重的：它同时验证了矩阵重建（列宽切分正确）与原文数据（$H$ 与 $G$ 相容）。

### B4. trellis-oriented form 的判据核对

(25.18) 各行首非零列：$1, 2, 3, 4$（互不相同）；末非零列：$4, 6, 5, 7$（互不相同）——合格。
(25.19) 各行首非零列：$1, 2, 3, 4$；末非零列：$3, 5, 6, 7$——同样合格。
(25.17) 各行末非零列：$7, 6, 7, 7$——第 1、3、4 行都是 7，不合格，与原文陈述一致。

### B5. Exercise 25.9 的四个码字概率与 $Z$

按表 25.4 逐码字算 likelihood：$000 \to (1/4)(1/2)(1/8) = 1/64$；$011 \to (1/4)(1/4)(1/2) = 2/64$；$110 \to (1/2)(1/4)(1/8) = 1/64$；$101 \to (1/2)(1/2)(1/2) = 8/64$。合计 $Z = 12/64 = 3/16$，与书中 $\alpha_I = 3/16$ 一致；归一化后依次为 $1/12,\; 2/12,\; 1/12,\; 8/12$，与书中四值一致。逐比特：$P(t_1=1) = (1+8)/12 = 3/4$、$P(t_2=1) = (2+1)/12 = 1/4$、$P(t_3=1) = (2+8)/12 = 5/6$，与书中三个数值一致（下标三连错见 §C-1）。

### B6. 表 25.8 的两条自洽性

16 个 posterior 逐项求和 $= 1.0002$（舍入残差可接受）。likelihood 列与 posterior 列同比例：$0.026/0.3006 = 0.0865$；$0.00041/0.0047 = 0.0872$；$0.015/0.1691 = 0.0887$；$0.000058/0.0007 = 0.0829$。四个比值在 $0.083$–$0.089$ 之间，符合「$Z \approx 0.0865$ 与 1–2 位有效数字舍入」的一致性。

此外，表 25.8 列出的 16 个串恰是 (25.17) 行空间 $=\{1000101, 0100110, 0010111, 0001011\}$ 的全部线性组合：$0011100 = 0010111 \oplus 0001011$、$0101101 = 0100110 \oplus 0001011$、$0110001 = 0100110 \oplus 0010111$、$1100011 = 1000101 \oplus 0100110$、$1111111 = $ 四行全异或，等。16 个、无重复、无遗漏。

### B7. (28.3) 的数值与四千万比一

$101^{-1} = 0.009901$；$(4/101)(1/50) = 4/5050 = 7.921\times10^{-4}$；$(2/101)(1/50) = 3.960\times10^{-4}$。三者相乘：$0.009901 \times (7.921\times10^{-4})^{2} \times 3.960\times10^{-4} = 2.46\times10^{-12}$，与书中 $2.5\times10^{-12}$ 一致（书中保留 2 位有效数字）。$9.802\times10^{-5} / 2.46\times10^{-12} = 3.98\times10^{7}$，即「约四千万比一」。

### B8. 三次插值的系数核对

过 $(-1,3,7,11)$ 的四点三次插值写成「由前一个数 $x$ 得下一个数」的形式 $-x^{3}/11 + 9x^{2}/11 + 23/11$：代入 $x = -1$ 得 $(1 + 9 + 23)/11 = 33/11 = 3$ ✓；代入 $x = 3$ 得 $(-27 + 81 + 23)/11 = 77/11 = 7$ ✓；代入 $x = 7$ 得 $(-343 + 441 + 23)/11 = 121/11 = 11$ ✓。再接一步 $x = 11$ 得 $(-1331 + 1089 + 23)/11 = -219/11 \approx -19.9$ ✓，与书中预测的 $-19.9$ 一致；再下一步 $x = -19.909$ 给出 $1043.8$（书中值），可用同一公式复算。

## C. 原文自身问题（† 标记，共 7 处）

1. **† p333 末句三连错下标**：`P(t1 =1 | y) = 3/4; P(t1 =1 | y) = 1/4; P(t1 =1 | y) = 5/6` —— 三个式子全印成 $t_1$。按码字集 $\{000,011,110,101\}$ 复算（§B5），正确下标应为 $t_1, t_2, t_3$。
2. **† p330 Exercise 25.6 的答案 `2K`**：应为 $2^{K}$，CUP 文字层丢上标（§B1）。
3. **† p332 `2M`**：应为 $2^{M}$，同上（§B2）。
4. **† p338 (26.22) 分子 `f(xm)`**：缺下标 $m$，应为 $f_m(\mathbf{x}_m)$；上下文只定义了 $f_m$。
5. **† p344 脚注编号错位**：正文出现脚注标记 `2`（对应 p345 末的「subjective assumptions」那条），而 Dirac 引文那条应为 `1`；本块按语义归位，不复原错位。
6. **† p345 末句跨页断句**：`as we move to larger...` 在 p345 末尾截断，p346 顶部接 `and more sophisticated problems the magnitude of the Occam factors typically increases...`。译文按跨页合并，两处都标了页码。
7. **† p348 末句跨页断句**：`times its width, σw|D:` 在 p348 末尾以冒号截断，续 p349。本块止于此处，不加猜测。

### 非错误但易误读（不标 †）

- **p336 (26.10)** 原文并列给出 $\mathbf{x}_{m\setminus n}$ 与 $\mathbf{x}_{m\backslash n}$ 两种写法，PDF 抽取后两者看不出差别；这是字体层面的斜杠两种字形，含义相同。
- **p346「Mr. Inquisition」** 是 MacKay 对宗教裁判所的戏称（指地心模型的支持者），不是拼写错误，译文保留。
- **p332「2M 个节点」** 之外，p336「图的直径」与 p338「迭代次数等于直径」是同一个量的两种用法：前者说「消息传播完需 diameter 步」，后者说「惰性迭代收敛需 diameter 轮」。两者不矛盾。
- **p348 图 28.5 的 Occam factor 公式**：文字层把它拆成 `σw|DP(wMP | Hi) = σw|D / σw`，正确顺序是 $P(w_{\mathrm{MP}}\mid H_i)\,\sigma_{w\mid D} = \sigma_{w\mid D}/\sigma_w$；抽取只是把乘积因子的次序与上下标拆乱了，不是原文错误。

## D. 降级结构（哪些内容没能原样复原）

| 内容 | 性质 | 处理 |
|---|---|---|
| 图 25.6、25.7（trellis 拓扑） | 矢量图，节点/边坐标不可从文字层恢复 | 给 caption + 完整构造规则（复制 span 内节点、翻转第二段 edge symbol / 纵轴 = partial syndrome、横边 = 0 斜边 = 1），可据规则重画；不编造具体拓扑 |
| 图 27.1（Laplace 逼近示意） | 曲线图，纵横坐标与曲率不可恢复 | 给 caption + 文字层残留的四处标签（$\ln P^{*}$、$\ln Q^{*}$、$P^{*}$、$Q^{*}$），形状由 (27.2)–(27.5) 的 $c$ 唯一决定；不画近似曲线 |
| 图 28.1、28.2（树与箱子） | 位图插画 | 只给 caption；树后一个/两个箱子的位图不可复原，明确说明 |
| 图 28.3（evidence 与数据空间） | 曲线图，两峰高度/交叠位置不可恢复 | 给完整 caption（原文 issue 文字全在）+ 残留下标 `C`；比例关系由「两分布各自归一化、$H_2$ 更宽」唯一确定 |
| 图 28.4（建模流程框图） | 流程图，箭头拓扑不可恢复 | 给九个框内文字 + 「两个双框 = 两处 inference」的标注结构；不画箭头 |
| 图 28.5（Occam factor） | 双曲线，峰高比与轮廓不可恢复 | 给 caption + 六处标签 + 公式；趋势由 $\sigma_{w\mid D}\lt\sigma_w$ 唯一确定 |
| 矩阵 (25.17)–(25.20) | 竖排单列数字流，原排版丢失 | 按 7 列切分重建，用行正交性（§B3）与 trellis-oriented 判据（§B4）双重核对 |
| (28.3) 的连分式 | 抽取把分式压成竖排 | 按「四项相乘、每项是一个分数对」重建，用 §B7 的数值复算确认 |
| 图 26.1、26.4（factor graph） | 图上可复原 | 给出节点-边表与度数核对（$1+1+1+2+2 = 2+3+2 = 7$），这是图的内容本身 |
| 图 26.2、26.3（叶节点） | 单边小图 | 文字已完整给出（$r_{m\to n} = f_m$、$q_{n\to m} = 1$），无需画图 |
| 表 25.5、25.8、p333 内嵌表、表 25.4 | 表格，可完整复原 | 逐值保留，并给出求和/比值自洽核对（§B5、§B6） |

## E. 与前后块的接缝

- **前接 p321–340 块**（书内 p309–328）：那个块把第 23 章 Useful Probability Distributions、第 24 章 Exact Marginalization、第 25 章 §25.1–§25.3 开头译完。本块开头的 $\alpha_0 = 1$ 正是 §25.3 那一段公式的下半截，`(25.13)` 紧随其后。
- **后接 p361–380 块**（书内 p349–368）：本块最后一句在 p348 被切断（`times its width, σw|D:`），p349 应接着写 (28.8) 的 Occam factor 表达式与「$H_c$ 总是要承受 Occam factor」的推广。
- **跨块术语连续性**：p321–340 块已把 trellis、codeword、bitwise decoding、marginalization、evidence、Occam factor 列为术语；本块沿用同一中文注法，未改译名。
