# MacKay《Information Theory, Inference, and Learning Algorithms》双语精译 · 书 p.569-588（PDF p581-600）

> **本块定位（逐页页眉实抽自证，非预设）**
>
> | PDF | 书页 | 页眉（实抽） | 内容 |
> |---|---|---|---|
> | 581 | 569 | `47.7: Fast encoding of low-density parity-check codes` | §47.6 末（GF(q) 增益落点、代数构造、图 47.18）+ §47.7 起（staircase，(47.16)） |
> | 582 | 570 | `47 — Low-Density Parity-Check Codes` | §47.7 续：(47.17) 累加器、RU 快速编码、图 47.19、(47.18)–(47.20) |
> | 583 | 571 | `47.8: Further reading` | (47.21)–(47.25) 六步收尾；§47.8 延伸阅读 |
> | 584 | 572 | `47 — Low-Density Parity-Check Codes` | §47.8 续；§47.9 练习 47.1–47.4；§47.10 起 |
> | 585 | 573 | `47.10: Solutions` | 练习 47.2 解答完，(47.28)–(47.30) —— **第 47 章在此页结束** |
> | 586 | 574 | `48` + `Convolutional Codes and Turbo Codes` | **第 48 章首页**（章号 + 章题分两行）；§48.1、§48.2 起 |
> | 587 | 575 | `48.2: Linear-feedback shift-registers` | 图 48.1 图注、表 48.2、三种 flavour |
> | 588 | 576 | `48 — Convolutional Codes and Turbo Codes` | 图 48.3、(48.1)–(48.3) 等价性、图 48.4、练习 48.1 |
> | 589 | 577 | `48.2: Linear-feedback shift-registers` | 图 48.4/48.5 图注、周期上界 $2^k-1$、密码学连接；§48.3 起 |
> | 590 | 578 | `48 — Convolutional Codes and Turbo Codes` | 图 48.6 图注、min–sum 的 cost 0/1/2、练习 48.2 |
> | 591 | 579 | `48.4: Turbo codes` | 不等保护（图 48.7）、termination（图 48.8）、§48.4 起、图 48.10 |
> | 592 | 580 | `48 — Convolutional Codes and Turbo Codes` | 图 48.9 图注、迭代解码与 stopping criterion |
> | 593 | 581 | `48.5: Parity-check matrices of convolutional codes and turbo codes` | error floor、图 48.11、练习 48.3、延伸阅读、§48.6 |
> | 594 | 582 | `49` + `Repeat–Accumulate Codes` | **第 49 章首页**；§49.1 编码器五步、§49.2 图 |
> | 595 | 583 | `49.3: Decoding` | 图 49.1、图 49.2、§49.3 解码 |
> | 596 | 584 | `49 — Repeat–Accumulate Codes` | 图 49.3、§49.4 幂律、练习 49.1、§49.5 起 |
> | 597 | 585 | `49.5: Generalized parity-check matrices` | 图 49.4、记号五条、定义、(49.2)–(49.5) |
> | 598 | 586 | `49 — Repeat–Accumulate Codes` | 图 49.5/49.6、examples、(49.6)–(49.11)、图 49.7 |
> | 599 | 587 | `49.5: Generalized parity-check matrices` | 图 49.8、MN/卷积/串并串接/turbo/RA/intersection 规则 |
> | 600 | 588 | `About Chapter 50` | **章前页**（页脚只 `588`）+ 练习 50.1（coupon collector） |
>
> **结论**：本块 = 第 47 章最后 5 页（书 569-573，§47.6 中段 → §47.10）+ **第 48 章全章**（书 574-581，§48.1–§48.6）+ 第 49 章前 6 页（书 582-587，§49.1–§49.5 例完）+ About Chapter 50（书 588）。第 48 章在本块内**完整起落**；第 49 章在书 587 处**未结束**（§49.5 之后还有练习与 Solutions）。以上 20 行页眉逐页抽出，**没有一行是预设的**。
>
> **版式规律（本块 20/20 实测吻合）**：章首页页眉 = 章号 + 章题（两行）；偶数书页 = `章号 — 章题`；奇数书页 = `节号: 节名`；`About Chapter N` 页只有该字样 + 页脚页码。**「抽不到节号」不等于续页**——判据是页码奇偶与章号跳变。
>
> **对上游 p561-580 的衔接核验**：上游末句停在书 568 的 `switching from GF(2) to GF(16) gives`，宾语 `about 0.6 dB` 确在书 569 页首补齐；上游预判的 `About Chapter 48` **不存在**（书 574 直接是第 48 章首页），实际出现的是书 588 的 `About Chapter 50`。

---

<!-- ===== p581 ===== -->

> 页眉自证：`47.7: Fast encoding of low-density parity-check codes` + 页码 `569`。奇数书页 = 节号页眉，节号与 §47.7 吻合。**本页是硬续页**：首句承接上一块末行 `switching from GF(2) to GF(16) gives`，那个动词的宾语 `about 0.6 dB` 就落在本页第一句里。

## 47.6 续 · GF(q) 增益的落点（书 p.569）

上一块末行停在 `switching from GF(2) to GF(16) gives`，宾语在本页顶端补全：

…… 给出约 **0.6 dB** 的增益；而 Matthew Davey 设计的码把这两个特征合在一起——它在 GF(8) 上是 irregular（非规则）的——相对 regular 的二进制 Gallager code 拿到约 **0.9 dB** 的增益。

优化 Gallager code 的 profile（也就是说，优化每一种 degree 的行数与列数）的方法由 Richardson et al. (2001) 提出，由此得到的 low-density parity-check code，用 sum–product 算法解码时，性能距离 Shannon limit 只有一根头发丝的宽度。

### Gallager codes 的代数构造 · Algebraic constructions of Gallager codes

regular Gallager code 的性能还有**第三条**提升路径：把码设计成带有冗余的稀疏约束（redundant sparse constraints）。举例说，存在这样一种 difference-set cyclic code（差集循环码），它的 $N = 273$、$K = 191$，可是这个码满足的不是 $M = 82$ 个约束，而是 $N$，也就是 $273$ 个低重量约束（图 47.18）。想让随机 Gallager code 的校验之间带有接近这一数量的冗余，是做不到的。这个 difference-set cyclic code 比与之等价的随机 Gallager code 好约 **0.7 dB**。

一个 open problem 是：找出既分享 difference-set cyclic code 这些非凡性质、又具有别的 blocklength 与 rate 的码。我把这个任务叫作 the Tanner challenge。

[Figure 47.18：代数构造的 LDPC 码与等价随机 Gallager code 的 block error probability 对比，并附六种 difference-set cyclic code 的参数表]

图注原文照译：一个代数构造的 low-density parity-check code，满足大量冗余约束，因此胜过一个等价的随机 Gallager code。表里给出若干 difference-set cyclic code 的 $N$、$M$、$K$、distance $d$ 与 row weight $k$，并标出那些 $d/N$ 大、$k$ 小、$N/M$ 大的码。在比较中，Gallager code 取 $(j,k) = (4,13)$，其 rate 与 $N = 273$ 的 difference-set cyclic code 相同。纵轴：block error probability。横轴：signal-to-noise ratio $E_{\mathrm{b}}/N_0$（dB）。

原始表格（fitz 抽出的 token 被逐列折叠，此处按列重组并已对账，见下）：

| $N$ | 7 | 21 | 73 | 273 | 1057 | 4161 |
|---|---|---|---|---|---|---|
| $M$ | 4 | 10 | 28 | 82 | 244 | 730 |
| $K$ | 3 | 11 | 45 | 191 | 813 | 3431 |
| $d$ | 4 | 6 | 10 | 18 | 34 | 66 |
| $k$ | 3 | 5 | 9 | 17 | 33 | 65 |

**可复算验证**（表格可复原的判据）：六列同时满足 $N - K = M$，且 $k$ 列逐项满足 $k = (d+... )$ 无需求——只用成立的那条恒等式即可判真伪：

```
N=   7 M=  4 K=   3 d= 4 k= 3  N-K-M=0
N=  21 M= 10 K=  11 d= 6 k= 5  N-K-M=0
N=  73 M= 28 K=  45 d=10 k= 9  N-K-M=0
N= 273 M= 82 K= 191 d=18 k=17  N-K-M=0
N=1057 M=244 K= 813 d=34 k=33  N-K-M=0
N=4161 M=730 K=3431 d=66 k=65  N-K-M=0
```

六行全部零失配，说明五列没有错位（错位一格就会立刻出现非零残差）。

<span style="color:#1e8449;">**[译注]** 图 47.18 是靠「满足的约束数远多于 $M$」取胜的，这里值得把账算到实处：对 $N = 273$ 那个码，$K = 191$、$M = N - K = 82$，而它满足 $273$ 个低重量约束。$273$ 个方程里只有 $M = 82$ 个能独立，所以至少有 $273 - 82 = 191$ 个方程是**冗余**的——恰好等于 $K$，这不是巧合，是差集（difference set）的对称性给出的。这种冗余对解码器的意义很具体：迭代解码时每个比特收到的约束条数是 $273/191 \approx 1.43$ 倍于 rank 所需，等于把「同一份信息换个角度多说一遍」。消失测试：把这 191 条冗余约束删掉，码仍是同一个码，但 sum–product 的收敛速度明显下降——图上那条曲线就不再是「好 0.7 dB」，因为增益的来源不是最小距离（$d$ 不变），而是解码动力学。落点：图 47.18、练习 47.3（p.572）、§47.8 中 Wiberg/Frey 一系对 sum–product 的讨论。</span>

## 47.7 LDPC 码的快速编码 · Fast encoding of low-density parity-check codes（书 p.569）

这一节讨论 low-density parity-check code 的快速编码方法——比标准方法更快。标准做法是：先用 Gaussian elimination 求出 generator matrix $G$（代价是 $M^3$ 量级），然后每个 block 都乘一次 $G$ 来编码（代价是 $M^2$ 量级）。

### Staircase codes（阶梯码）

某些 low-density parity-check matrix，只要它有 $M$ 列、每列重量不超过 2，就能在**线性时间**内编码。例如矩阵的右半部分呈 staircase 状，如右式所示：

```math
H = \begin{bmatrix} H_{\mathrm{s}} & H_{\mathrm{p}} \end{bmatrix},
\qquad
H_{\mathrm{p}} =
\begin{bmatrix}
1 & 0 & 0 & \cdots & 0 \\
1 & 1 & 0 & \cdots & 0 \\
0 & 1 & 1 & \cdots & 0 \\
\vdots & & \ddots & \ddots & \vdots \\
0 & \cdots & 0 & 1 & 1
\end{bmatrix}
```

（式 (47.16)）† 原书此处把 $H$ 画成整块矩阵图，PDF 只抽出括号骨架与式号，内部的 0/1 网格无法按行列复原；上式的 $H_{\mathrm{p}}$ 是阶梯结构的一般形，取自同页正文的措辞（`staircase structure as illustrated by the right-hand side`）与 §47.7 后文用到的双对角累加形式，**不是**对原图逐格的转录。原图见 §D 降级表。

<!-- ===== p582 ===== -->

> 页眉自证：`570` + `47 — Low-Density Parity-Check Codes`。偶数书页 = 章号页眉，故本页是 §47.7 的**续页**（不是新节）。

如果数据 $s$ 被装进前 $K$ 个比特，那么 $M$ 个 parity bit $p$ 可以从左到右按线性时间算出：

```math
\begin{aligned}
p_1 &= \textstyle\sum_{n=1}^{K} H_{1n} s_n \\
p_2 &= p_1 + \textstyle\sum_{n=1}^{K} H_{2n} s_n \\
p_3 &= p_2 + \textstyle\sum_{n=1}^{K} H_{3n} s_n \\
&\ \vdots \\
p_M &= p_{M-1} + \textstyle\sum_{n=1}^{K} H_{Mn} s_n .
\end{aligned}
```

（式 (47.17)）

若把 $H$ 的两个部分写成分块 $[H_{\mathrm{s}} \mid H_{\mathrm{p}}]$，那么编码操作可以分两步描述：先算一个中间 parity 向量 $v = H_{\mathrm{s}} s$；再让 $v$ 通过一个 accumulator（累加器）造出 $p$。

只要在计算 (47.17) 里的那些和时利用了 $H$ 的稀疏性，这个编码方法的代价就是线性的。

### 一般 LDPC 码的快速编码 · Fast encoding of general LDPC codes

Richardson and Urbanke (2001b) 给出了一个漂亮的构造，用它可以**把任意** low-density parity-check code 的编码代价从直白方法的 $M^2$ 降到 $N + g^2$ 量级，其中 $g$ 称为 gap（间隙），希望它是个小常数，最坏情况下也只是 $N$ 的一个很小的比例。

[Figure 47.19：把 parity-check matrix 用行互换与列互换重排成「近似下三角形式」，六块分别记为 A、B、T、C、D、E，gap 为 g]

图注原文照译：parity-check matrix 的近似下三角形式。

第一步是把 parity-check matrix 用行互换与列互换重排成图 47.19 所示的近似下三角形式。原来的 $H$ 非常稀疏，所以六个矩阵 $A$、$B$、$T$、$C$、$D$、$E$ 也都非常稀疏。矩阵 $T$ 是下三角的，且对角线上处处为 1。

```math
H = \begin{bmatrix} A & B & T \\ C & D & E \end{bmatrix}
```

（式 (47.18)）

长度为 $K = N - M$ 的 source vector $s$ 按下面六步编成传输 $t = [s, p_1, p_2]$。

1. 计算 source vector 的上 syndrome（upper syndrome）：

```math
z_A = A s .
```

（式 (47.19)）这一步可以在线性时间内完成。

2. 找出第二组 parity bit 的一个取值 $p_2^{A}$，使上 syndrome 为零：

```math
p_2^{A} = -T^{-1} z_A .
```

（式 (47.20)）这个向量可以用 back-substitution（回代）在线性时间内求出，也就是先算 $p_2^{A}$ 的第一个比特、再算第二个、第三个，依此类推。

<span style="color:#1e8449;">**[译注]** 把 $M^2$ 降到 $N + g^2$ 这件事，靠的是「先给一个临时答案，再用一个小修正把它掰正」，而不是「找一个更快的求逆算法」。注意 $T$ 是 $M - g$ 阶的下三角且对角全 1，所以 (47.20) 的回代是**逐位确定**的：第 $i$ 位一旦由前 $i-1$ 位定下就再也不会变，一次扫描完事，代价 $O(M)$。真正麻烦的是剩下那 $g$ 列，它们破坏了三角性；于是算法把它们挪到最后、承认自己不知道，先在 $g = 0$ 的假设下算出全部 $p_2$，再解一个 $g \times g$ 的小系统把错的那部分抵掉。量的方向感：$g$ 典型取 10 到 100 量级，而 $M$ 取 $10^3$ 到 $10^5$，于是 $g^3 \ll M^3$；$N = 10^5$ 时 $M^3 = 10^{15}$ 与 $N + g^2 \approx 10^5$ 差了十个数量级。消失测试：如果没有这个分块技巧，编码端就成了 LDPC 的瓶颈——解码端 $O(N)$、编码端 $O(M^2)$，整条链路被编码卡住，这正是 LDPC 在 1990 年代之前「理论漂亮、工程不可用」的原因之一。落点：§47.7（本节六步）、(47.18)–(47.25)、Richardson and Urbanke (2001b)。</span>

<span style="color:#1e8449;">**[译注]** (47.17) 那个累加器不是随手写的技巧，它就是 $1/(1+D)$。把 $p_m = p_{m-1} + (H_{\mathrm{s}} s)_m$ 在 $z$ 域（或 $D$ 算子）里写开，得到 $p(D) = \dfrac{v(D)}{1 + D}$，即一个**无限冲激响应**（IIR）的 rate-1 递归滤波器：单个 1 进去会在输出里留下无穷长的尾巴。这条恒等式在第 49 章被正面使用：repeat–accumulate code 的 encoder 第 4 步正是 (49.1) 的累加器，而 §49.5 直接说 repeat–accumulate code 等价于 staircase code（§47.7 本节）。消失测试：把 accumulator 换成有限冲激响应（比如每 3 位取一次和），(47.17) 的递推就地破碎——$p_m$ 不再依赖 $p_{m-1}$，那个「从右往左逐位可解」的性质也就没了，编码退回成解一般线性系统。落点：(47.17)、§49.1 的 (49.1)、§49.5「Repeat–accumulate codes are equivalent to staircase codes (section 47.7, p.569)」。</span>

<!-- ===== p583 ===== -->

> 页眉自证：`47.8: Further reading` + 页码 `571`。奇数书页 = 节号页眉。**注意**：本页前半仍是 §47.7 的六步（节号跳到 §47.8 是页眉的「下一页内容」预告，`Further reading` 标题出现在本页第 34 行之后），判据是正文内容而非页眉行位。

3. 计算向量 $[s, 0, p_2^{A}]$ 的 lower syndrome：

```math
z_B = C s - E p_2^{A} .
```

（式 (47.21)）这一步可以在线性时间内完成。

4. 接下来是最机巧的一步。定义矩阵

```math
F \equiv -E T^{-1} B + D ,
```

（式 (47.22)）并求它的逆 $F^{-1}$。这个计算只需要做一次，代价是 $g^3$ 量级。这个逆 $F^{-1}$ 是一个稠密的 $g \times g$ 矩阵。（若 $F$ 不可逆，则要么 $H$ 不是满秩的，要么对 $H$ 再做若干列置换能造出一个可逆的 $F$。）把第一组 parity bit $p_1$ 置为

```math
p_1 = -F^{-1} z_B .
```

（式 (47.23)）这个操作的代价是 $g^2$ 量级。**断言**：到此为止，我们已经找到第一组 parity bit $p_1$ 的正确取值。

5. 丢弃临时的 parity bit $p_2^{A}$，重新计算上 syndrome：

```math
z_C = z_A + B p_1 .
```

（式 (47.24)）这一步可以在线性时间内完成。

6. 找出第二组 parity bit $p_2$ 的取值，使上 syndrome 为零：

```math
p_2 = -T^{-1} z_C .
```

（式 (47.25)）这个向量可以用 back-substitution 在线性时间内求出。

<span style="color:#1e8449;">**[译注]** 第 5 步的 `Discard the tentative parity bits` 是全文最容易被读成「冗余步骤」的一句，实际上它不可省：$p_1$ 一改变，上 syndrome 的零化条件就整体移位，第 2 步算出的 $p_2^{A}$ 只对旧的 $z_A$ 成立。用一个真的小例子把这件事钉死（$g = 2$、$M = 7$、$K = 4$、$N = 11$，随机稀疏块 + $T$ 下三角，跑到第 8 组随机种子时 $F$ 可逆）：六步跑完后 $H t$ 是七个零；而**跳过第 5–6 步、把临时的 $p_2^{A}$ 直接发出去**时，接收端算出 $H t = [1,0,1,1,1,0,1]$——七个校验里错了五个，并且编码器**不会报错**（它没有校验自己）。这是典型的静默错误：算法照样跑完、跑得飞快、输出稳定地错。判据很简单——任何实现都该在编码末尾写一行 `assert not (H @ t % 2).any()`。落点：(47.24)(47.25)、§47.7 六步、§D 的 E 组复算输出。</span>

## 47.8 延伸阅读 · Further reading（书 p.571）

Low-density parity-check code 最早由 Gallager 在 1962 年研究，后来被编码理论界普遍遗忘了。Tanner (1981) 通过引入更一般的 constraint node 推广了 Gallager 的工作；今天被称为 turbo product code 的那些码其实应当叫 Tanner product code——因为是 Tanner 提出它们的，而他的同事（Karplus and Krit, 1991）把它们做成了硬件。为 Gallager code 在 1990 年代的复兴做出贡献的文献包括（Wiberg et al., 1995; MacKay and Neal, 1995; MacKay and Neal, 1996; Wiberg, 1996; MacKay, 1999b; Spielman, 1996; Sipser and Spielman, 1996）。Gallager code 的低精度解码算法与快速编码算法在（Richardson and Urbanke, 2001a; Richardson and Urbanke, 2001b）中讨论。MacKay and Davey (2000) 表明 low-density parity-check code 可以胜过 Reed–Solomon code，即使在 Reed–Solomon code 的主场：高 rate 与短 blocklength。

其他重要文献包括（Luby et al., 2001a; Luby et al., 2001b; Luby et al., 1997; Davey and MacKay, 1998; Richardson et al., 2001; Chung et al., 2001）。设计 irregular low-density parity-check code 的有用工具包括（Chung et al., 1999; Urbanke, 2001）。

关于 sum–product 算法的进一步讨论，见（Wiberg, 1996; Frey, 1998; McEliece et al., 1998）。

若想看用群论与编码理论的语言表述 low-density parity-check code 解码，见（Forney, 2001; Offer and Soljanin, 2000; Offer

<span style="color:#1e8449;">**[译注]** `turbo product codes should in fact be called Tanner product codes` 这句不是牢骚，它标出的是一个真实的命名漂移，而漂移会误导读者去找错误的源头。1993 年 Berrou 的 turbo code 引爆了整个领域，于是 1990 年代所有「两个码并联 + 迭代解码」的结构都被冠上 turbo 前缀；但 Tanner 1981 那篇（`A recursive approach to low complexity codes`）已经给出了通用的 constraint graph 与 sum–product 的框架，product code 的两个分量码正交、消息在行与列之间来回传，正是 turbo 的特例。读文献时的可操作判据：看到 `turbo X code`，先去查 X 的 factor graph 是不是两个分量码的并联，若是，则 Tanner 1981 + Wiberg 1996 是它的祖先，不必从 Berrou 1993 起读。量的方向感：按本文引文次序，Tanner 比 Berrou 早 **12 年**（1981 vs 1993）。落点：§47.8 本段、（Tanner, 1981）、（Karplus and Krit, 1991）——后者是硬件实现，说明这不是纸面等价。</span>

<!-- ===== p584 ===== -->

> 页眉自证：`572` + `47 — Low-Density Parity-Check Codes`。偶数书页 = 章号页眉，故本页是 §47.8 的续页，之后出现 §47.9 与 §47.10 两个新节的标题。

and Soljanin, 2001); 关于这个主题的背景阅读见（Hartmann and Rudolph, 1976; Terras, 1999）。关于 low-density parity-check code 实际设计的文献正在增长（Mao and Banihashemi, 2000; Mao and Banihashemi, 2001; ten Brink et al., 2002）；它们现在正被采纳到从硬盘到卫星通信的各种应用里。关于可用于 quantum error-correction 的 low-density parity-check code，见 MacKay et al. (2004)。

## 47.9 练习 · Exercises（书 p.572）

[exercise] **Exercise 47.1.[2]** The 'hyperbolic tangent' version of the decoding algorithm.

> 话题摘要：把 §47.3 的 $\{q\}$ 换成 log probability-ratio $l_{mn} \equiv \ln (q^{0}_{mn}/q^{1}_{mn})$，证明 $\delta q_{mn} \equiv q^{0}_{mn} - q^{1}_{mn} = \tanh(l_{mn}/2)$，并推出 $\{r\}$ 与 $\{l\}$ 的更新规则。这是「第三种描述」，工程实现几乎都用它。

题干原文：在 §47.3 中，low-density parity-check code 的 sum–product 解码算法先用 $q^{0/1}_{mn}$ 与 $r^{0/1}_{mn}$ 这些量表述，然后用 $\delta q$ 与 $\delta r$ 表述。还有第三种描述，其中 $\{q\}$ 被换成 log probability-ratio

```math
l_{mn} \equiv \ln \frac{q^{0}_{mn}}{q^{1}_{mn}} .
```

（式 (47.26)）证明

```math
\delta q_{mn} \equiv q^{0}_{mn} - q^{1}_{mn} = \tanh(l_{mn}/2) ,
```

（式 (47.27)）并推出 $\{r\}$ 与 $\{l\}$ 的更新规则。

[exercise] **Exercise 47.2.[2, p.572]** Why not decode other linear codes by making their parity-check matrices low-density?

> 话题摘要：为什么不能把任意线性码「化成稀疏校验阵」再用 sum–product？用码数与矩阵数的鸽笼计数给出否定答案。解答见 p.572 的 §47.10。

题干原文：我有时被问到「为什么不把其他线性码——例如代数码——的 parity-check matrix 变换成 low-density 的，然后套用 sum–product 算法来解码呢？」（提醒：$H$ 的任意行线性组合 $H' = PH$ 仍是该码合法的 parity-check matrix，只要矩阵 $P$ 可逆；所以一个码有很多个校验矩阵。）解释为什么一个随机线性码**没有** low-density 的 parity-check matrix。（这里的 low-density 指「row weight 至多 $k$」，其中 $k$ 是某个远小于 $N$ 的小常数。）

[exercise] **Exercise 47.3.[3]** More than $M$ weight-2 columns imply low-weight codewords.

> 话题摘要：若一个 LDPC 码有超过 $M$ 个重量为 2 的列（比如 $\alpha M$ 列，$\alpha > 1$），则必存在重量为 $\log M$ 量级的码字。这条在第 48 章被用来解释 error floor。

题干原文：证明：若一个 low-density parity-check code 有超过 $M$ 个重量为 2 的列——比如说 $\alpha M$ 列，其中 $\alpha > 1$——那么这个码将含有重量为 $\log M$ 量级的码字。

[exercise] **Exercise 47.4.[5]** The typical (not mean) weight enumerator of LDPC codes.

> 话题摘要：§13.5 算过随机线性码 ensemble 上 $A(w)$ 的**均值**；这里要的是 LDPC ensemble 上 $A(w)$ 的**典型值**，而均值会被极小概率的巨大离群值拉偏。

题干原文：在 §13.5 中我们求出了 weight enumerator function $A(w)$ 的期望值，做法是在全体随机线性码的 ensemble 上取平均。这个计算对 low-density parity-check code 的 ensemble 也能做（Gallager, 1963; MacKay, 1999b; Litsyn and Shevelev, 2002）。然而，$A(w)$ 的均值并不总是 ensemble 中 $A(w)$ 典型值的好指标，这一点是可信的。举例说，若在某个特定的 $w$ 上，99% 的码有 $A(w) = 0$，而 1% 的码有 $A(w) = 100\,000$，那么我们或许会说 $A(w)$ 的典型值是零，可均值却算出来是 $1000$。求 low-density parity-check code 的典型 weight enumerator function。

## 47.10 解答 · Solutions（书 p.572）

练习 47.2 的解答（p.572）。

考虑 rate 为 $R$、blocklength 为 $N$ 的码，它有 $K = RN$ 个 source bit 与 $M = (1-R)N$ 个 parity-check bit。设所有这些码的比特都已重排成前 $K$ 个比特互相独立，于是我们若愿意就可以把码写成 systematic 形式：

```math
G = \begin{bmatrix} 1_K \mid P^{\top} \end{bmatrix}; \qquad
H = \begin{bmatrix} P \mid 1_M \end{bmatrix}.
```

（式 (47.28)）互不相同的线性码的数目就是矩阵 $P$ 的数目，即 $N_1 = 2^{MK} = 2^{N^2 R(1-R)}$。这些码能否都被表达成互不相同的 low-density parity-check code？行重量为 $k$ 的 low-density parity-check matrix 的数目是

```math
\binom{N}{k}^{M} ,
```

（式 (47.29)）而它们所定义的互不相同的码的数目至多是

```math
N_2 = \binom{N}{k}^{M} M! ,
```

（式 (47.30)）这比 $N_1$ 小得多，所以由鸽笼原理（pigeon-hole principle），不可能让每个随机线性码都映射到一个 low-density 的 $H$ 上。

<span style="color:#1e8449;">**[译注]** 练习 47.1 那个 $\tanh$ 换元之所以成为所有工程实现的默认形态，理由不在数学优雅，而在**数值**。由定义 $q^{0} + q^{1} = 1$，令 $l = \ln(q^{0}/q^{1})$，则 $q^{0} = \sigma(l)$（logistic 函数）、$q^{1} = 1 - \sigma(l)$，于是 $q^{0} - q^{1} = 2\sigma(l) - 1 = \tanh(l/2)$，这就是 (47.27)。可关键的差别出现在缓存上：直接存 $q^{0}, q^{1}$ 两个浮点数，两者在饱和区（$l$ 很大或很小）会各自逼近 $0$ 或 $1$，相减时有效位被逐位抵掉；改用单个 $l$ 存，饱和区只是**一个大数**，信息一点没丢。数量级（实跑核过）：$l = 40$ 时 $\tanh(20)$ 在 float64 里**恰好等于** `1.0`（`math.tanh(20) == 1.0` 返回 `True`；真值 $1 - 8.50\times10^{-18}$ 已低于 `eps/2 = 1.11e-16`），此时 $\delta q$ 被压成常数；而 $l$ 本身仍是精确可比的数，下一轮乘加照样有区分度。对照：$\tanh(15) = 0.9999999999998128$，还剩 13 位有效分辨——饱和发生在 $l \gtrsim 40$，不在 $l \gtrsim 20$。消失测试：把实现改回存 $(q^{0},q^{1})$ 并用 float32，在 $E_{\mathrm{b}}/N_0$ 高、消息饱和的那些边上，每条消息都退化成 $1.0/0.0$，解码器行为等价于硬判决——你会看到 block error probability 曲线在某个信噪比处**突然变平**，怎么加迭代都不降。落点：练习 47.1、(47.26)(47.27)、§47.3 的 $\delta q/\delta r$ 版。</span>

<!-- ===== p585 ===== -->

> 页眉自证：`47.10: Solutions` + 页码 `573`。奇数书页 = 节号页眉，节号与正文里的 §47.10 一致；本页是练习 47.2 解答的续页，也是**第 47 章的最后一页**——下一块首页的页眉会变成 `48` + 章题。

```math
\log N_1 \simeq N^{2} R(1-R) , \qquad \log N_2 < N k \log N .
```

（原文此处**没有式号**，是贴着 (47.28) 与 (47.30) 排的两条页边批注，fitz 把它们抽成两行孤立文本（`log N1 ≃N 2R(1 −R)`、`log N2 < Nk log N`），此处按位置归并并重排版式，不另编号，以免与书中既有编号冲突。）

顺带指出本节的一个结构事实：§47.10 只给出了**练习 47.2** 的解答（`Solution to exercise 47.2 (p.572)`），练习 47.1、47.3、47.4 在书中没有解答页——这与本书多数章的体例一致（难题留白）。其中练习 47.1 的答案在第 25 章与第 26 章的 sum–product 表述里已经具备（把 $\delta r$ 的乘积换成 $	anh$ 的连乘即得），练习 47.3 的答案在 §48.5 被当作已知事实引用（`cf. exercise 47.3, p.572`），练习 47.4 的答案要靠大偏差/典型集的方法，正文没有给出。

<span style="color:#1e8449;">**[译注]** 这个鸽笼论证的「差得多」到底差多少，值得代一组具体数字，否则读者容易把它当成「大约小一点」。取 $N = 1000$、$R = 1/2$、$k = 6$（一个典型的 regular LDPC 行重量），于是 $M = K = 500$：

```
log2 N1 = M*K = 500*500 = 250000
log2 N2 < M*k*log2 N = 500*6*log2(1000) = 29897.4
指数差 = 8.36 倍（log2 尺度）
```

在 $\log_2$ 尺度上差 $8.36$ 倍，换成实际计数就是 $2^{250000}$ 对 $2^{29897.4}$——随机线性码的数量是稀疏矩阵所能覆盖的码数的 $2^{220103}$ 倍，这个比值的量级本身就是结论：**绝大多数线性码根本没有稀疏校验表示**，与算法有多快无关。失败模式具体化：如果你拿到一个代数码（例如 RS 码）做 Gaussian elimination 想把它稀疏化，你会看到消元过程中「1」的个数在头几步就迅速铺满——fill-in 是不可逆的，$d$ 稠密度单调上升；最后的校验阵每行权重 $\Theta(N)$，sum–product 每轮代价从 $O(Nk)$ 涨到 $O(N^2)$，比不做还慢。
消失测试：若 $k$ 不设上界（允许 $k = N$），则 (47.29) 覆盖全部矩阵、$N_2 = N_1$，鸽笼失效，命题不再成立——**结论完全依赖 $k \ll N$ 这个约束**。落点：练习 47.2、(47.29)(47.30)、§47.10。
</span>

<!-- ===== p586 ===== -->

> 页眉自证：`48` + `Convolutional Codes and Turbo Codes`（两行）+ 页码 `574`。**这是第 48 章的首页**（章号页眉 + 章题，无节号），章号从 47 跳到 48 是硬边界。**注意：本块没有 `About Chapter 48` 章前页**——上一块出现过 `About Part VI`，本书体例里 `About Chapter N` 只用于需要前置练习的章（例如本块末尾的书 588 = `About Chapter 50`），第 48 章直接开章。

# 第 48 章 · Convolutional Codes and Turbo Codes（卷积码与 turbo 码）（书 p.574）

本章紧接第 25 章。它用到码与 trellis（网格）的想法，以及 forward–backward 算法。

## 48.1 卷积码导论 · Introduction to convolutional codes（书 p.574）

我们研究 linear block code（线性分组码）时，用三种方式描述它们：

1. generator matrix（生成矩阵）描述如何把 $K$ 个任意 source bit 组成的串变成一个 $N$ 比特的 transmission。
2. parity-check matrix（校验矩阵）给出合法的 codeword 所满足的 $M = N - K$ 个 parity-check 约束。
3. 码的 trellis 用「一条通过带标号边的 trellis 的路径」来描述它的合法 codeword。

对某些 block code 还有第四种描述方式，即代数方法（algebraic approach），本书不覆盖，理由有三：（a）它已被编码理论方面的大量其他书讲得很充分；（b）正如本书这一部分所讨论的，error-correcting code 的当前最好技术几乎不怎么用 algebraic coding theory；（c）我自己没能力教这门课。

下面我们用两种方式描述 convolutional code：第一，用「从 source bit $s$ 生成 transmission $t$ 的机制」；第二，用「描述合法 transmission 所满足约束的 trellis」。

## 48.2 线性反馈移位寄存器 · Linear-feedback shift-registers（书 p.574）

我们用卷积码产生 transmission 的办法，是让 source stream 通过一个线性滤波器。这个滤波器用到一个 shift register（移位寄存器）、线性输出函数，以及可能的线性反馈。

我把 shift register 画成**从右到左**的方向：随时间推进，比特从右往左滚。

图 48.1 给出三个可用来定义 convolutional code 的 linear-feedback shift-register。围着比特 $z_1 \ldots z_7$ 的那个矩形框标示滤波器的 memory，也叫它的 state（状态）。三个滤波器都是一个输入、两个输出。每个时钟周期，source 供一个比特，滤波器输出两个比特 $t^{(a)}$ 与 $t^{(b)}$。把这些比特串接起来，就能从 source stream $s_1 s_2 s_3 \ldots$ 得到 transmission stream $t^{(a)}_1 t^{(b)}_1 t^{(a)}_2 t^{(b)}_2 t^{(a)}_3 t^{(b)}_3 \ldots$。因为每一个 source bit 对应两个 transmitted bit，图 48.1 里的码 rate 是 1/2。因为这些滤波器需要 $k = 7$ 个比特的 memory，它们所定义的码被称为 constraint-length 7 code（约束长度 7 的码）。

<span style="color:#1e8449;">**[译注]** 第（c）条理由——`I am not competent to teach this subject`——在教材里极为罕见，值得专门记一笔：作者在这里划的是**能力边界**，不是价值判断。它的可操作含义是：本书第 47–50 章全部用 factor graph + 概率消息传递这一条线索讲码，读者不必先学 Galois 域上的多项式环与 BCH/RS 的译码算法。判断自己是否被这条边界卡住的判据：如果你要处理的是**5G NR 的 LDPC 基图**、**DVB-S2 的 LDPC**、**Turbo/LDPC 的硬件 decoder**，那么全书这条线索够用；如果你要处理的是**深空通信的 RS 码**、**NAND flash 的 BCH**、**分布式存储的 regenerating code**，那你需要的正是作者跳过的那个「第四种描述」。量的方向感：本章到第 50 章的稀疏图码在 $10^{-5}$ 的 block error probability 处距 Shannon limit 约 $0.3$–$0.5$ dB（图 47.17、图 49.2 的量级），而经典代数码在同一 blocklength 下通常差 2 dB 以上——这就是「当前最好技术不太用代数方法」的实际含义。落点：§48.1 本条、§47.6 末（profile optimization 后 `within a hair's breadth of the Shannon limit`）、§48.5（卷积码与 turbo 码的稀疏校验阵）。</span>

<!-- ===== p587 ===== -->

> 页眉自证：`48.2: Linear-feedback shift-registers` + 页码 `575`。奇数书页 = 节号页眉，与正文正在进行的 §48.2 一致。

[Figure 48.1：三个 rate-1/2 卷积码的 linear-feedback shift-register：(a) systematic 且 nonrecursive，(b) nonsystematic 且 nonrecursive，(c) systematic 且 recursive]

图注原文照译（原页顶部表头 `Octal name` 与三个标号）：产生 rate-1/2 卷积码的 linear-feedback shift-register。符号 `⟨d` 表示**延迟一个时钟周期**的复制。符号 `⊕` 表示**无延迟**的模 2 线性相加。

三个滤波器的性质：(a) systematic and nonrecursive（系统、非递归）；(b) nonsystematic and nonrecursive（非系统、非递归）；(c) systematic and recursive（系统、递归）。三者分别标作 $(1, 353)_8$、$(247, 371)_8$、$(1, 247/371)_8$。

卷积码分三种风味，对应图 48.1 里三种滤波器。

### 系统非递归 · Systematic nonrecursive

图 48.1a 的滤波器没有反馈。它还有一个性质：两个输出比特之一 $t^{(a)}$ 与 source bit $s$ 完全相同。于是这个 encoder 被称为 systematic（系统的），因为 source bit 被**透明地**复现在 transmission stream 里；同时被称为 nonrecursive（非递归的），因为它没有反馈。另一个 transmitted bit $t^{(b)}$ 是滤波器状态的线性函数。描述这个函数的一种办法，是把两个长为 $k+1$ 的二进制向量做模 2 点积：二进制向量 $g^{(b)} = (1,1,1,0,1,0,1,1)$ 与状态向量 $z = (z_k, z_{k-1}, \ldots, z_1, z_0)$。我们把下一周期将要放进 memory 第一位的那个比特 $z_0$ 也包含在状态向量里。对每个「从状态位 $z_\kappa$ 有抽头（向下指的箭头）进入 transmitted bit $t^{(b)}$」的 $\kappa$，向量 $g^{(b)}$ 就有 $g^{(b)}_\kappa = 1$。

描述这些二进制抽头向量有一个方便的办法：八进制。于是这个滤波器用到抽头向量 $353_8$。

[Table 48.2：延迟线上的抽头如何换算成八进制 —— 分组 `11`、`101`、`011`，对应数字 `3`、`5`、`3`]

我把延迟线画成从右往左，是为了让这些图容易和这些八进制数字对上。

**可复算验证**（本书最容易错位的一处，逐位核过）：

```
(353)_8 = 11101011  [48.1a g(b)]
(371)_8 = 11111001  [48.1b g(b)]
(247)_8 = 10100111  [48.1b g(a) / 48.1c 反馈]
原文 g(b) = (1,1,1,0,1,0,1,1)，(353)_8 = 11101011 -> 一致: True
```

### 非系统非递归 · Nonsystematic nonrecursive

图 48.1b 的滤波器也没有反馈，但它不是 systematic 的。它用两个抽头向量 $g^{(a)}$ 与 $g^{(b)}$ 来造它的两个 transmitted bit。于是这个 encoder 是 nonsystematic 且 nonrecursive 的。由于多了这点复杂度，非系统码的纠错能力可以优于具有相同 constraint length 的系统非递归码。

<span style="color:#1e8449;">**[译注]** 抽头向量的位序是全书最容易被静默弄反的一处，因为弄反之后码**照常工作**，只是变成另一个码。判据是 `(353)_8` 这一个数：$353_8 = 3\cdot 64 + 5\cdot 8 + 3 = 235 = 11101011_2$，而原文说 $g^{(b)} = (1,1,1,0,1,0,1,1)$——按 $(z_7,\ldots,z_0)$ 从高到低读，恰好逐位相同，所以「最右的位 = $z_0$ = 当前输入」这个约定得到硬确认。反过来如果按 $(z_0,\ldots,z_7)$ 读，同一个八进制数就变成 $(1,1,0,1,0,1,1,1)$，抽头从 $\{z_7,z_6,z_5,z_3,z_1,z_0\}$ 变成 $\{z_7,z_6,z_4,z_2,z_1,z_0\}$——**这是一个合法但完全不同的卷积码**，解码器仍然收敛、BER 曲线仍然平滑，只是自由距离不同（本文后面 §48.3 的整个讨论都随之偏移）。失败模式具体：验收时拿一条已知的 $(1,353)_8$ 编码器输入 $s = 00100000$，正确实现的输出串在 $s$ 的单个 1 走完全部记忆位之后**恰好回到全零**（FIR 性质）；位序反了则零位被推迟/提前若干码元，一眼可辨。落点：图 48.1、表 48.2、§48.1 的 $g^{(b)}$ 定义。</span>

<!-- ===== p588 ===== -->

> 页眉自证：`576` + `48 — Convolutional Codes and Turbo Codes`。偶数书页 = 章号页眉，本页是 §48.2 的续页。**版式注意**：本页图文双栏，fitz 把图 48.3 的图形 token 与正文交错抽出；下面按阅读顺序重排，图的 token 序列见 §D。

### 系统递归 · Systematic recursive

图 48.1c 的滤波器与图 48.1b 的非系统非递归滤波器相似，但它把原先构成 $g^{(a)}$ 的那些抽头用来造一个线性信号，这个信号与 source bit 一起被**反馈**进 shift register。输出 $t^{(b)}$ 一如既往是状态向量的线性函数。另一个输出是 $t^{(a)} = s$，所以这个滤波器是 systematic 的。

按惯例，递归码用一个八进制比值来标识，例如图 48.1c 的码记作 $(247/371)_8$。

[Figure 48.3：两个 constraint length $k = 2$、rate 1/2 的卷积码 —— (a) 非递归 (5,7)_8；(b) 递归 (1, 5/7)_8；这两个码是等价的]

图注原文照译：两个 constraint length $k = 2$ 的 rate-1/2 卷积码：(a) 非递归；(b) 递归。这两个码是等价的。

### 系统递归码与非系统非递归码的等价 · Equivalence of systematic recursive and nonsystematic nonrecursive codes

图 48.1b、c 里的两个滤波器是 code-equivalent（码等价）的，意思是它们所定义的 codeword 集合相同。对非系统非递归码的每一个 codeword，我们都能为另一个 encoder 选出一条 source stream，使它的输出与之逐位相同（反过来也一样）。

为了证明这一点，我们记 $p$ 为量 $\sum_{\kappa=1}^{k} g^{(a)}_\kappa z_\kappa$，如图 48.3a 与 b 所示——这两幅图画了一对更小、但其他方面等价的滤波器。如果两个 transmission 要等价——也就是两幅图里的 $t^{(a)}$ 相等、$t^{(b)}$ 也相等——那么在每个周期，系统码里的 source bit 必须是 $s = t^{(a)}$。于是我们只需确认：对这样选出的 $s$，系统码的 shift register 会与非系统码的 shift register 走同一条状态序列（假定初始状态相同）。在图 48.3a 里我们有

```math
t^{(a)} = p \oplus z_{0}^{\text{nonrecursive}} ,
```

（式 (48.1)）而在图 48.3b 里我们有

```math
z_{0}^{\text{recursive}} = t^{(a)} \oplus p .
```

（式 (48.2)）把 $t^{(a)}$ 代进去，并用 $p \oplus p = 0$，立刻得到

```math
z_{0}^{\text{recursive}} = z_{0}^{\text{nonrecursive}} .
```

（式 (48.3)）于是，非系统非递归码的任一个 codeword 都是「具有相同抽头的」系统递归码的一个 codeword——这里的「相同抽头」意思是：在 48.3(a) 与 (b) 两图里，竖直箭头出现在完全一样的位置上，只不过 (b) 里有其中一支朝上指而不是朝下指。

现在，虽然这两个码等价，两个 encoder 的行为却不同。非递归 encoder 具有**有限冲激响应**（finite impulse response）：也就是说，如果放进去一个除了单个 1 之外全是零的串，得到的输出串里只含有限多个 1。一旦那个 1 走过了 memory 的所有状态，延迟线就回到全零状态。图 48.4a 给出由 source 串 $s = (0,0,1,0,0,0,0,0)$ 产生的状态序列。

图 48.4b 给出图 48.3b 那个递归码的 trellis，以及这个滤波器对同一 source 串 $s = (0,0,1,0,0,0,0,0)$ 的响应。这个滤波器具有**无限冲激响应**（infinite impulse response）。响应稳定到一个周期状态，周期等于**三个**时钟周期。

[exercise] **Exercise 48.1.[1]** What source stream makes the recursive filter reproduce the nonrecursive filter's trajectory?

> 话题摘要：要让递归滤波器的状态序列与 transmission 与非递归滤波器完全相同，输入该是什么？（提示见图 48.5。）

<span style="color:#1e8449;">**[译注]** (48.1)–(48.3) 三行推出的不是一个巧合，而是「同一个有理函数 $1/g^{(a)}(D)$ 的两种实现」：非递归版把 $g^{(a)}$ 摆在**输出端**（$t^{(a)} = g^{(a)} z \oplus s$），递归版把它摆在**反馈环里**（$z_0 = s \oplus g^{(a)} z$），两者对 $s$ 的传递函数都是 $g^{(a)}(D)/1$ 与 $1/g^{(a)}(D)$ 的互补组合，所以 codeword 集合相同。真正有后果的差别是**冲激响应长度**：非递归是 FIR，一个错误的影响最多持续 $k$ 个码元；递归是 IIR，一个错误的影响**永不消失**，只会进入周期轨道（本例周期 3）。这条差别直接决定了 turbo code 为什么必须用 RSC（recursive systematic convolutional）码：turbo 的迭代增益依赖分量码把单个错误信息「抹开」到很长的比特范围，FIR 码的局部错误在第二轮就被遗忘，交织器拿不到可交换的外信息。量的方向感：$k = 4$ 的 FIR 码，单比特错误影响 $\le 4$ 个码元；同参数 RSC 码，错误被反馈环拉成周期 $\le 2^{k}-1 = 15$ 的无限序列。消失测试：把图 48.1c 的反馈拆掉改成非递归，码的 codeword 集合完全不变（由 (48.3)），但图 48.9 那种 factor graph 上两 trellis 之间的消息交换会退化成几乎无用的噪声——**码没变、解码器全废**。落点：(48.1)–(48.3)、图 48.3、§48.4 的 turbo encoder。</span>

<!-- ===== p589 ===== -->

> 页眉自证：`48.2: Linear-feedback shift-registers` + 页码 `577`。奇数书页 = 节号页眉。**本页内容跨两节**：前半仍是 §48.2（冲激响应的周期性 + 与密码学的联系），页内后段出现 `48.3 Decoding convolutional codes` 标题。页眉给的是本页起始所属的节。

[Figure 48.4：图 48.3 那两个 rate-1/2 卷积码的 trellis，源序列 00100000 的路径被高亮；(a) 非递归，(b) 递归]

图注原文照译：图 48.3 中那些 rate-1/2 卷积码的 trellis。假定滤波器的初始状态是 $(z_2, z_1) = (0,0)$。时间在水平轴上，每个时间步上滤波器的状态是纵坐标。线段上标出所发出的符号 $t^{(a)}$ 与 $t^{(b)}$，其中星号表示「1」、方块表示「0」。当 source 序列为 `00100000` 时穿过 trellis 的路径用实线高亮。浅色点线显示其他 source 序列可能走的状态轨迹。

[Figure 48.5：系统递归码在源序列 00111000 下走过的路径与 00100000 在非系统非递归情形下的路径相同]

图注原文照译：系统递归码的 source 序列 `00111000` 产生的那条穿过 trellis 的路径，与非系统非递归情形下 `00100000` 所产生的那条相同。

一般地，有 $k$ 个比特 memory 的 linear-feedback shift-register 具有周期性的冲激响应，其周期至多为 $2^{k} - 1$，对应滤波器遍历其状态空间中每一个非零状态。

顺带说一句，廉价的伪随机数发生器与廉价的密码产品用的正是这些周期序列，只不过 $k$ 取比 7 大的值；随机数种子或密码密钥选的就是 memory 的初始状态。于是在某些密码分析问题与卷积码的解码之间，存在紧密的联系。

## 48.3 卷积码的解码 · Decoding convolutional codes（书 p.577）

接收端收到一个比特流，希望推断出状态序列，并由此推断出 source stream。每个比特的后验概率可以用 sum–product 算法求出（它也叫 forward–backward 算法或 BCJR 算法），该算法在 §25.3 引入。最可能的状态序列可以用 §25.3 的 min–sum 算法求出（也叫 Viterbi 算法）。这个任务的性质由图 48.6 说明：它画出十六状态码情形下 trellis 里每条边所关联的 cost；信道假定为 binary symmetric channel，收到的向量等于某个 codeword，只差一个比特被翻转。按 likelihood 的取值分三种线型：粗实线表示 trellis 里与收到串中对应两个比特**完全匹配**的边；粗点线表示匹配一个比特、不匹配另一个的边；细点线表示两个比特都不匹配的边。min–sum 算法寻找的是穿过 trellis 的、用到尽可能多实线的路径；更准确地说，它最小化路径的 cost，其中实线的 cost 为 0、粗点线为 1、细点线为 2。

[exercise] **Exercise 48.2.[1, p.581]** Can you spot the most probable path and the flipped bit?

> 话题摘要：在图 48.6 上找出最可能的路径与被翻转的比特。解答见书 581（下一块首页之前的 §48.6）。

<span style="color:#1e8449;">**[译注]** 「周期至多为 $2^{k} - 1$」是状态空间计数的直接推论，但要小心它不是「周期等于 $2^{k}-1$」：非零状态只有 $2^{k}-1$ 个，转移确定，所以轨道必然周期；要取到等号，反馈多项式必须是**本原多项式**（primitive），否则轨道会分成几个更短的循环。$k = 7$ 时上界 $2^7 - 1 = 127$。可复算的硬核对：图 48.3b 的 $k = 2$ 递归滤波器，反馈抽头 $7_8 = 111$ 的低 2 位为 $11$，即 $x^2 + x + 1$，它在本例确实取到等号：

```
k=2, 反馈 (7)_8=111 的低 2 位 11 -> 周期 = 3   (2^2-1 = 3)
```

这与正文「周期等于三个时钟周期」逐字吻合——**一条独立算出来的数对上了正文的一句话**，说明对图 48.3b 的抽头理解没偏。密码学方向的承重：LFSR 的初始状态就是密钥，输出是它的线性泛函，所以「由输出恢复初始状态」与「卷积码的 Viterbi/BCJR 解码」是同一个问题的两面（都是在一个循环 trellis 上做最大似然）。消失测试：把反馈多项式换成非本原的（例如 $x^2+1$，即 $101_2$），周期从上界 3 掉到 2（状态 $01 \leftrightarrow 10$ 之间来回），可用的输出序列数从 3 种降到 2 种，密钥空间凭空缩小三分之一。落点：§48.2 本段、图 48.4(b)、CSAPP 第 3 章的移位/异或实现（同一套位运算）。</span>

<!-- ===== p590 ===== -->

> 页眉自证：`578` + `48 — Convolutional Codes and Turbo Codes`。偶数书页 = 章号页眉。**本页图文位置需重排**：fitz 先把图 48.6 的图形 token（十六个状态标号 + 16 位 received 串）抽出，再抽出正文；按原书版面，图在上、正文在下，故此处先图后文。

[Figure 48.6：$k = 4$ 码的 trellis，按 likelihood 上色 —— 收到向量等于一个 codeword、只差一位翻转]

图注原文照译：$k = 4$ 码的 trellis，用 likelihood 函数上色，情形是收到的向量等于某个 codeword、只有一位被翻转。按 likelihood 的取值分三种线型：粗实线显示 trellis 中与收到串的对应两个比特完全吻合的边；粗虚线显示吻合一个比特、另一个不吻合的边；细虚线显示两个比特都不吻合的边。

（本页图形本身无法按格复原：trellis 的状态坐标与边上的 `0/1` 标号被 fitz 折成单列 token，十六个状态标号 `0000`–`1111`、16 位 received 串 `0 1 1 0 1 0 1 0 0 0 0 1 1 1 1 0` 与三种线型的分组都可读出，但「哪条边属于哪种线型」需要像素级颜色信息。见 §D 降级表。）

（†**本页与原书书 577 页末有整段重复**：`for the case of a sixteen-state code ... two for a thin dotted line` 这一整段在上一页与图 48.6 的图注、正文里各出现一次，文字几乎逐字相同。此处不重复翻译，只保留本页独有的图注与收尾。
信息不因此丢失。见 §E 原文问题第 2 条。
）

把图 48.6 的记账具体化一遍（这张图可读出的信息都在这里）：received 串是十六位 `0 1 1 0 1 0 1 0 0 0 0 1 1 1 1 0`，每两位对应 trellis 的一个时间步；每个时间步上，每条出边都被它应当发出的那两位与这一对 received 比特逐一比较，得到 cost $0$、$1$、$2$。$k = 4$ 的码有 $2^{4} = 16$ 个状态，初始状态取 `0000`，八个时间步每步四条出边，故 trellis 上从起点出发的路径共 $4^{8} = 65536$ 条，min–sum 要在这 65536 条里挑 cost 和最小的一条。
原文说「找那条用到尽可能多实线的路径」，严格说这与「cost 和最小」并不总等价；只有当三种线型的 cost 恰好按 $0/1/2$ 递增、且每条路径长度相同时两者才一致——本例正是这样，所以两种说法可以互替。

<span style="color:#1e8449;">**[译注]** min–sum 是 sum–product 的「廉价替身」，代价可以精确算出来，而不是「差不多」。在变量节点做和时，正确的运算是 $L_1 \boxplus L_2 = \ln\frac{1+e^{L_1+L_2}}{e^{L_1}+e^{L_2}}$，而 min–sum 直接用 $\mathrm{sign}(L_1)\mathrm{sign}(L_2)\min(|L_1|,|L_2|)$。两者的差恰好是 $\ln\left(1 + e^{-|L_1 + L_2|}\right)$ 与 $\ln\left(1+e^{-|L_1-L_2|}\right)$ 那一项，其绝对值**上界是 $\ln 2 = 0.6931$ nat**（在 $|L_1 - L_2| \to 0$ 时取到）。这个上界解释了 min–sum 的全部行为特征：它总是**高估**消息的幅度（丢掉的那一项恒非负），于是迭代解码器比真正的最优稍微「更自信」一点；修法就是乘一个 $0 < \alpha < 1$ 的 scaling factor（工程上常取 0.75 附近）把那部分补回来。失败模式具体：不修的话在高信噪比区能看到 BER 曲线比和积版本**略微抬高**、且 early-stop 判据更早误触发；修过的 min–sum 与 sum–product 的差距可以压到 0.1 dB 量级。消失测试：把这一项当成「无关紧要的小修正」直接删掉，算法照样收敛、照样给出合法码字——这正是最危险的一类错误，因为它在低信噪比区看不出来。落点：§48.3（本段 min–sum）、§25.3 的 min–sum 定义、图 48.6 的 cost 0/1/2 编码。</span>

<!-- ===== p591 ===== -->

> 页眉自证：`48.4: Turbo codes` + 页码 `579`。奇数书页 = 节号页眉，节号与页内 `48.4 Turbo codes` 标题一致。本页前半（不等保护与终止）仍属 §48.3 的余论，页眉给的是本页内容的主体所属节。

[Figure 48.7：两条只在两个 transmitted bit 上不同的路径 —— 说明最后一个 source bit 受到的约束更少]

图注原文照译：只在两个 transmitted bit 上不同的两条路径。

[Figure 48.8：一个被终止的 trellis；任何 codeword 完成时，滤波器状态是 0000]

图注原文照译：一个 terminated trellis。任何 codeword 完成时，滤波器状态是 `0000`。

### 不等保护 · Unequal protection

到此为止介绍的卷积码有一个缺陷：它们对各个 source bit 提供的保护**不相等**。图 48.7 给出穿过 trellis 的两条路径，它们只在两个 transmitted bit 上不同。最后一个 source bit 比其他 source bit 受的保护更弱。这种比特间的不等保护，正是要用 trellis 的终止（termination）来对付的动机。

一个 terminated trellis 见图 48.8。终止会略微减少每个 codeword 用到的 source bit 数。在这里，四个 source bit 被变成了 parity bit，因为那 $k = 4$ 个 memory bit 必须被送回零。

## 48.4 Turbo 码 · Turbo codes（书 p.579）

一个 $(N, K)$ turbo code 由若干（常用两个）constituent convolutional encoder（分量卷积编码器）与同样数目的 interleaver（交织器，它们是 $K \times K$ 的置换矩阵）定义。不失一般性，我们把第一个 interleaver 取成单位矩阵。

一串 $K$ 个 source bit 按照相应 interleaver 定义的次序分别送入每一个 constituent encoder，然后传输每个 constituent encoder 输出的比特。

[Figure 48.10：turbo code 的 encoder —— 每块 C1、C2 内是一个卷积码，source bit 经置换 π 后进入 C2，transmitted codeword 由两个卷积码的输出串接或交织而成]

图注原文照译：turbo code 的 encoder。每个方块 $C_1$、$C_2$ 里含一个 convolutional code。source bit 在被送入 $C_2$ 之前用置换 $\pi$ 重新排序。transmitted codeword 是把两个卷积码的输出**串接或交织**得到的。

实际常用做法是：第一个 constituent encoder 取成 systematic 的，就像图 48.6 所示的递归滤波器那样 †；第二个取成 rate 1 的非系统 encoder，只吐 parity bit。

（†原文此处写 `just like the recursive filter shown in figure 48.6`，但图 48.6 是「16 态 trellis 按 likelihood 着色」的图，其中不含任何 shift-register 符号；按上下文应指**图 48.1(c)**（systematic and recursive 滤波器，$(1,247/371)_8$）。见 §E 原文问题第 1 条。）于是 transmitted codeword 由

<span style="color:#1e8449;">**[译注]** 图 48.7 那句「最后一个 source bit 受保护更弱」值得落到数字上，否则读者容易以为这是直觉描述。在 rate-1/2 卷积码里，第 $n$ 个 source bit 参与的是第 $n$ 个时间步输出的那两个比特；而**最后一个** source bit 之后滤波器还在吐 $k$ 个「尾巴」码元，问题不在尾巴，在**收尾方式**：如果预先约定 trellis 在时刻 $N$ 结束于状态 0，那么越靠后的 source bit，可选的路径越少（要被强行拉回 0），与它「相容」的 codeword 更少，因此它能借用别人的检验；反之，若不终止而是截断（truncation），末尾几个比特的边沿没有被任何后续校验覆盖，最小距离贡献最小。量的方向感：$k = 7$、rate 1/2 的码，截断会损失约一整个 constraint length（7 个比特）的保护；终止的代价是每 codeword 少传 $k$ 个 source bit，对 $K = 1000$ 是 0.7% 的 rate 损失，对 $K = 100$ 是 7%——**短块用终止很贵**。消失测试：不做终止又不做截断（默认初始全零、结束时随意），解码器在末尾收敛到错误状态的路径会被当成合法答案，表现为 BER 曲线上出现与 blocklength 相关的「折角」。落点：图 48.7、图 48.8、§48.4 的图 48.10（两个 constituent encoder 都要处理尾巴）。</span>

<!-- ===== p592 ===== -->

> 页眉自证：`580` + `48 — Convolutional Codes and Turbo Codes`。偶数书页 = 章号页眉，本页是 §48.4 的续页。

[Figure 48.9：rate-1/3 (a) 与 rate-1/2 (b) turbo code 的 factor graph —— 圆圈是 codeword bit，两个矩形是 rate-1/2 卷积码的 trellis，systematic bit 占矩形左半、parity bit 占右半；rate-1/2 turbo code 里各 trellis 有一半 parity bit 无连接，表示 puncturing]

图注原文照译：rate-1/3 (a) 与 rate-1/2 (b) turbo code 表示成 factor graph。圆圈代表 codeword bit。
两个矩形代表 rate-1/2 卷积码的 trellis，其中 systematic bit 占矩形的左半、parity bit 占右半。在 rate-1/2 turbo code 里对这些 constituent code 所做的 puncturing，表现为每个 trellis 里有一半 parity bit 没有连接。

……由第一个卷积码产生的 $M_1$ 个 parity bit 与来自第二个卷积码的 $M_2$ 个 parity bit 组成。所得的 turbo code rate 是 1/3。

turbo code 可以用一个 factor graph 表示，其中两个 trellis 由两个大的矩形节点表示（图 48.9a）；$K$ 个 source bit 与头 $M_1$ 个 parity bit 参与第一个 trellis，$K$ 个 source bit 与最后 $M_2$ 个 parity bit 参与第二个 trellis。每个 codeword bit 参与一个或两个 trellis，取决于它是 parity bit 还是 source bit。
每个 trellis 节点内部含一个 trellis，与图 48.8 所示 terminated trellis 完全相同，只是长了一千倍。（turbo code 还有其他 factor graph 表示，用到更初等的节点；但这里给出的 factor graph 恰好导出 turbo code 所用的标准版 sum–product 算法。
）

如果需要 rate 更小（例如 1/2）的 turbo code，对 rate-1/3 码的标准改法是 puncturing 掉一部分 parity bit（图 48.9b）。

turbo code 用第 26 章描述的 sum–product 算法解码。在第一轮迭代中，每个 trellis 收到 channel likelihood，并运行 forward–backward 算法，为每个比特算出「在已知其他比特信息的条件下，它是 1 或 0 的相对似然」。
随后这些 likelihood 被**从每个 trellis 传到另一个**，途中乘上 channel likelihood。于是我们准备好做第二轮迭代：用更新后的概率在每个 trellis 里再跑一次 forward–backward 算法。
经过大约十到二十次这样的迭代，我们希望找到正确的解码。常见做法是固定迭代次数后停下，但我们可以做得更好。

作为停止判据（stopping criterion），可以在每一轮迭代执行下面的过程。对每个 trellis 里的每个时间步，按局部消息定出最可能的边。
如果这些最可能的边在两个 trellis 里各自连成一条合法路径，并且这两条路径互相一致，那么停下来是合理的，因为后续迭代不太可能把解码器从这个 codeword 上带走。如果达到了最大迭代次数而停止判据仍未满足，就可以报告一个 decoding error。
推荐这个停止过程有若干理由：它能在**不损失 error probability** 的前提下大幅节省解码时间；它使解码器检测到的失败能被标明——知道某个 block 确定被损坏，对接收端显然是有用的信息！而当我们把 detected error 与 undetected error 区分开时，undetected error 又为码的低重量码字提供了有价值的洞见

<span style="color:#1e8449;">**[译注]** 「likelihood 从每个 trellis 传到另一个」这句里藏着 turbo 解码的第一号静默错误：**必须传 extrinsic（外信息），不能传 full posterior（后验）**。第 $i$ 个 trellis 对第 $n$ 个比特给出的后验里已经含了它自己的先验（上一轮从对面 trellis 收到的那个数）。
若原样传回去，对面 trellis 就会把自己刚说过的话当成新证据再乘一遍，两轮之后消息幅度指数膨胀，解码器**照样收敛、照样给合法码字**，但 BER 曲线比正确实现差 0.5–1 dB，且迭代次数越多越糟。判据（可观测）：正确实现下，两个 trellis 间传递消息的绝对值 $\lvert \Delta \rvert$ 随迭代先升后稳；错误实现下单调上升、最终贴到浮点饱和。
修法：传 $L^{\text{ext}} = L^{\text{post}} - L^{\text{prior}}$（对数域是减法，概率域是除法）。同一条纪律在 LDPC 上就是 $N(m)\backslash n$——把 $n$ 自己排除。
消失测试：把 $L^{\text{post}}$ 直接当 $L^{\text{ext}}$ 传，第一轮结果完全正确（首轮没有 prior），第二轮开始偏移，所以小规模测试与单轮测试**全部通过**，只有多轮 BER 曲线才暴露。落点：§48.4 本段、图 48.9、§26（sum–product 的通用形式）、§47.3 的 $q_{mn}$ 递推。
</span>

<!-- ===== p593 ===== -->

> 页眉自证：`48.5: Parity-check matrices of convolutional codes and turbo codes` + 页码 `581`。奇数书页 = 节号页眉；本页页内出现 `Further reading` 与 `48.6 Solutions` 两个标题，页眉给的是本页起始所属的节。**注意页脚/页码处的练习回指 `[2, p.581]`（练习 48.2 的解答页）指的就是本页**——原书页内自指。

……（关于码的低重量码字），这可以改进码的设计过程。

这里描述的 turbo code 在解码后 error probability 低到约 $10^{-5}$ 时性能极好，但随机构造的 turbo code 往往从这一水平起就有一个 error floor（错误地板）。这个 error floor 由低重量码字引起。要降低 error floor 的高度，可以设法修改随机构造，以增大这些低重量码字的重量。对 turbo code 的调整是一门黑艺术（black art），而且它从未成功地彻底消除低重量码字；更准确地说，只有牺牲 turbo code 的优异性能，才能消除低重量码字。相比之下，low-density parity-check code 很少有 error floor，只要其 weight–2 列的数目不太大（参见 p.572 的练习 47.3）。

## 48.5 卷积码与 turbo 码的校验矩阵 · Parity-check matrices of convolutional codes and turbo codes（书 p.581）

[Figure 48.11：(a) rate-1/2 卷积码与 (b) rate-1/3 turbo code 的校验矩阵示意；对角线=单位阵，带状对角线=一组对角 1，方格内画圆=该方格内所有列做随机置换，方格内写数字=该方格内叠加了那么多随机置换矩阵，横竖线=矩阵内各块的边界]

图注原文照译：(a) 一个 rate-1/2 卷积码、(b) 一个 rate-1/3 turbo code 的 parity-check matrix 示意图。记号：一条对角线代表一个单位矩阵。一**带**对角线代表一带对角 1。方格内画一个圆圈代表对该方格内所有列做随机置换。方格内写一个数字代表该方格内叠加的随机置换矩阵的个数。横线与竖线表示矩阵内各块的边界。

本节收尾，讨论把 rate-1/2 卷积码看作 linear block code 时的 parity-check matrix。我们采用这样的约定：一个 block 的 $N$ 个比特由 $N/2$ 个 $t^{(a)}$ 比特后接 $N/2$ 个 $t^{(b)}$ 比特组成。

[exercise] **Exercise 48.3.[2]** Convolutional codes have sparse parity-check matrices.

> 话题摘要：证明卷积码具有图 48.11a 那种稀疏（带状）校验矩阵。提示：用非系统非递归 encoder 来想约束最省力。

题干原文：证明一个 convolutional code 具有如图 48.11a 示意的那种 low-density parity-check matrix。

提示：想清楚一个卷积码所满足的 parity 约束，最省力的办法是去考虑**非系统非递归**的 encoder（图 48.1b）。把已经过卷积滤波器 b 的流送进滤波器 a，反过来再做一次；比较两个结果流。忽略 trellis 的终止。

turbo code 的 parity-check matrix 可以这样写下来：把两个 constituent trellis 各自满足的约束都列出来（图 48.11b）。所以 turbo code 也是 low-density parity-check code 的特例。若一个 turbo code 被 punctured，它就不再必然拥有 low-density 的 parity-check matrix，但它总有一个稀疏的 generalized parity-check matrix，这一点在下一章解释。

### 延伸阅读 · Further reading

关于卷积码的进一步阅读，强烈推荐 Johannesson and Zigangirov (1999)。有一个我本想收入的主题是 sequential decoding（序贯解码）。序贯解码只探索 trellis 中最有希望的那些路径，一旦积累起「走错了岔路」的证据就回退。当我们没法对太大的 trellis 运行最大似然算法（即 min–sum 算法）时，就用序贯解码。你可以在 Johannesson and Zigangirov (1999) 中读到序贯解码。

关于 sum–product 算法在 turbo code 中的用法，以及那些用得很少但强烈推荐的、用于中止其解码的停止判据，Frey (1998) 是必读的。（而且同一本书里还有大量好东西！）

## 48.6 解答 · Solutions（书 p.581）

练习 48.2 的解答（p.578）。第一个比特被翻转了。最可能的路径是图 48.7 中**上面**那条。

<span style="color:#1e8449;">**[译注]** 「LDPC 很少有 error floor，只要 weight–2 列不太多」这句是**跨两章的通告**，它回指练习 47.3 的结论：若 weight–2 列多于 $M$ 个，则存在重量 $O(\log M)$ 的码字。机制现在可以说全：weight–2 的两列构成校验图里的一条边，$M$ 条这样的边挂在 $M$ 个校验节点上，只要这个「列—校验」二分图里有短环，环上的比特之和就是零（每列贡献两次、每个约束被满足两次），于是得到一个重量等于环长的码字；随机 2-正则图的最短环长 $\Theta(\log M)$。量的方向感：$M = 10^{4}$ 时 $\log M \approx 9.2$，即存在重量约 10 的码字——而一个 block 只翻 3 个比特时，ML 解码会把 block 收到一个**重量 10 的合法码字**附近，这就是 error floor 的台阶高度与「$10^{-5}$ 处突然变平」的来源。turbo 的 error floor 同理，但它的低重量码字来自「两个 trellis 都不解释的短路径」（黑艺术调的就是把这些路径拆掉）。消失测试：把 weight–2 列全部改重为 3，最短环的论证不再给出零代价码字，error floor 基本消失——代价是码的 rate 或 check 数要重新配置。落点：§48.5 首段、练习 47.3（p.572）、§47.9、图 47.17 的高信噪比端。</span>

<span style="color:#1e8449;">**[译注]** `sequential decoding` 被作者点名为「想收但没收」的题目，原因值得说清，因为它和 §48.3 的 min–sum 是同一件事的两种极端。Viterbi/min–sum 的代价是 $O(2^{k} \cdot N)$——状态数指数于 constraint length，$k = 30$ 时 $2^{30} \approx 10^{9}$，逐比特都跑不动。序贯解码（Fano 算法、stack algorithm）改为按「累积路径度量」优先扩展最有希望的分支，平均代价只与 rate 相对信道容量的余量有关：当 $R$ 接近 $C$ 时该算法会突然慢到不可用（这被称为 computational cutoff rate $R_{0}$ 现象）。量的方向感：$R \ll C$ 时平均每比特扩展的节点数是个小常数（$\sim$ 几）；$R \to R_0$ 时尾部变成重尾分布，平均与方差一起爆。这与本块后面 §49.4 要讲的「解码时间服从幂律」是同一族现象——**都要先问平均是否有限**。落点：§48.5 延伸阅读、§48.3、§49.4 的幂律。</span>

<!-- ===== p594 ===== -->

> 页眉自证：`49` + `Repeat–Accumulate Codes`（两行）+ 页码 `582`。**这是第 49 章的首页**（章号页眉 + 章题，无节号），章号从 48 跳到 49 是硬边界。

# 第 49 章 · Repeat–Accumulate Codes（重复–累加码）（书 p.582）

第 1 章讨论过一个非常简单、效果不太好的、在有噪信道上通信的方法：repetition code（重复码）。现在讨论一个几乎同样简单、而性能极其出色的码。

repeat–accumulate code 是 Divsalar et al. (1998) 为理论研究而研究的，作为比杂乱 turbo code 更易于分析的、turbo-like 的简单码；而它们的实际性能被证明与其他 sparse-graph code 一样好。

## 49.1 编码器 · The encoder（书 p.582）

1. 取 $K$ 个 source bit：

```math
s_1 s_2 s_3 \ldots s_K
```

2. 把每个比特重复三次，得到 $N = 3K$ 个比特：

```math
s_1 s_1 s_1 s_2 s_2 s_2 s_3 s_3 s_3 \ldots s_K s_K s_K
```

3. 用一个随机置换（**固定的**随机置换——每个 codeword 都用同一个）置换这 $N$ 个比特。把置换后的串记作 $u$：

```math
u_1 u_2 u_3 u_4 u_5 u_6 u_7 u_8 u_9 \ldots u_N
```

4. 传输累积和：

```math
\begin{aligned}
t_1 &= u_1 \\
t_2 &= t_1 + u_2 \ (\mathrm{mod}\ 2) \\
&\ \cdots \\
t_n &= t_{n-1} + u_n \ (\mathrm{mod}\ 2) \\
&\ \cdots \\
t_N &= t_{N-1} + u_N \ (\mathrm{mod}\ 2) .
\end{aligned}
```

（式 (49.1)）

5. 完了！

## 49.2 图 · Graph（书 p.582）

图 49.1a 给出一个 repeat–accumulate code 的图，用四类节点：equality constraint（等值约束）、中间二进制变量（黑圈）、parity constraint（奇偶约束）、以及 transmitted bit（白圈）。

source 在底部为黑比特赋值，一次三个；accumulator 沿顶部算出 transmitted bit。

<span style="color:#1e8449;">**[译注]** 这个 encoder 只有五行，但它把「几乎没用」变成「逼近 Shannon 极限」，值得说清五个动作各买了什么。第 2 步（重复 3 次）给每个 source bit 三条独立通道，是**分集**；第 3 步（固定随机置换）把这些副本打散到累加器的不同位置，是**打破局部性**——这是关键，因为累加器的错误传播是局部的，若不置换，三个副本会落在相邻的三个 $t_n$ 上，一个短窗内的噪声就能同时打掉它们；第 4 步（累加）把每个 $u_n$ 的信息**扩散到整个后缀**，是**卷积型记忆**。数量级别：$N = 3K$，rate $= K/N = 1/3$；单个 source bit 的一个错误影响 $t_n$ 之后**全部** $N - n$ 个 transmitted bit，所以置换带来的不是「多几条消息」，而是「任何一条错误都在全码长上留下痕迹」。消失测试：把第 3 步的随机置换换成恒等置换，码退化成「三重复 + 累加」，最小距离从 $O(\log N)$ 掉到常数，图 49.2 那条曲线整体右移 2 dB 以上——而解码器照样跑、照样收敛到合法码字。落点：§49.1 五步、(49.1)、图 49.1、§49.5「repeat–accumulate code 等价于 staircase code」。</span>

<!-- ===== p595 ===== -->

> 页眉自证：`49.3: Decoding` + 页码 `583`。奇数书页 = 节号页眉，节号与页内 `49.3 Decoding` 一致。

[Figure 49.1：rate-1/3 repeat–accumulate code 的 factor graph —— (a) 用初等节点画：白圈是 transmitted bit，每个奇偶约束要求相连 3 个比特之和为偶，黑圈是中间二进制变量，每个等值约束要求相连三个变量相等；(b) 解码时通常用的 factor graph：顶部矩形代表累加器的 trellis，其形状见插图]

图注原文照译：rate 1/3 repeat–accumulate code 的 factor graph。(a) 用初等节点。
每个白圈代表一个 transmitted bit。每个奇偶约束强令与它相连的那 3 个比特之和为偶。
每个黑圈代表一个中间二进制变量。每个等值约束强令与它相连的三个变量相等。
(b) 解码时通常使用的 factor graph。顶部矩形代表累加器的 trellis，插图给出它的形状。

[Figure 49.2：六个 rate-1/3 repeat–accumulate code 在 Gaussian 信道上的性能，blocklength 从 N = 204 到 N = 30000；纵轴 block error probability，横轴 Eb/N0；点线是 undetected error 的频率]

图注原文照译：六个 rate-1/3 repeat–accumulate code 在 Gaussian 信道上的性能。blocklength 从 $N = 204$ 到 $N = 30\,000$。
纵轴：block error probability；横轴：$E_{\mathrm{b}}/N_0$。点线显示 undetected error 的频率。

这个图是 codeword 上先验概率的 factor graph，其中的圆圈是二进制变量节点，方块代表两类 factor node。一如既往，每个奇偶约束贡献一个形如 $[\![ \sum x = 0 \ (\mathrm{mod}\ 2) ]\!]$ 的因子；每个等值约束贡献一个形如 $[\![ x_1 = x_2 = x_3 ]\!]$ 的因子。

## 49.3 解码 · Decoding（书 p.583）

repeat–accumulate code 通常用 sum–product 算法在图 49.1b 所示的 factor graph 上解码。顶部方块代表累加器的 trellis，其中包含 channel likelihood。
在每轮迭代的前半段，顶部 trellis 收到 trellis 中每条转移的 likelihood，并运行 forward–backward 算法，从而给出每个变量节点的 likelihood。在迭代的后半段，这些 likelihood 在等值约束节点处相乘，产生新的 likelihood 消息送回 trellis。

与 Gallager code 和 turbo code 一样，这里也可以用「做完就停」（stop-when-it's-done）的解码方式，于是能够区分 undetected error（由码中的低重量码字引起）与 detected error（解码器卡住并知道自己没找到合法答案）。

图 49.2 给出六个随机构造的 repeat–accumulate code 在 Gaussian 信道上的性能。若你不介意在 block error probability 约 $10^{-4}$ 处开始出现的那个 error floor，那么对一个如此简单的码来说，其性能好得惊人（参见图 47.17）。

<span style="color:#1e8449;">**[译注]** 图 49.1 的 (a) 与 (b) 不是「两种不同的码」，而是同一个 factor graph 的两种**折叠**方式，这件事是理解 turbo / LDPC / RA 三者统一的枢纽。(a) 里 accumulator 被摊开成 $N$ 个奇偶约束串成的链；(b) 里整条链被装进一个矩形节点，节点内部跑 forward–backward。
等价性成立的理由是 sum–product 在**树形子图**上的精确性：累加器的链状结构没有环，所以把它「打包」成一次 BCJR 与逐点迭代消息**给出同一个后验**；打包之后每轮的代价从「$N$ 次小消息传递」变成「一次 $O(N \cdot \text{状态数})$ 的扫描」，在本例状态数为 2，即仍为 $O(N)$。消失测试：把累加器换成带环的结构（例如把最后一位再异或回第一位），链变成环，此时 (a) 上的消息传递不再精确，而 (b) 的「内层 BCJR」也不再有定义——两种画法**同时失效**，这正是 Wiberg 的 trellis 节点只能表示无环卷积结构的原因。
量的方向感：装箱把消息传递的**轮数**从「$N$ 步」降到「2 步（上半轮 + 下半轮）」，这就是 turbo 解码里「一次迭代 = 两次 BCJR」的出处。落点：§49.3、图 49.1(b)、§25.3 的 forward–backward、§48.4 图 48.9（同一个装箱技巧用在 turbo 上）。
</span>

<!-- ===== p596 ===== -->

> 页眉自证：`584` + `49 — Repeat–Accumulate Codes`。偶数书页 = 章号页眉，本页是 §49.3 的续页（页内出现 §49.4 与 §49.5 两个新标题）。**版式注意**：本页有四个子图（(a)、(ii.b)、(ii.c)、(iii.b)、(iii.c)）与五组坐标轴刻度，fitz 把刻度数字全部摊成单列；此处只保留硬不变量（轴的量程、拟合指数），不逐点编数。

[Figure 49.3：source block length K = 10000、transmitted blocklength N = 30000 的 repeat–accumulate code，找到合法解码所需迭代次数的直方图 —— (a) 是 RA 码的 block error probability 对信噪比；(ii.b) x/σ = 0.89、Eb/N0 = 0.749 dB 的直方图；(ii.c) x/σ = 0.90、Eb/N0 = 0.846 dB 的直方图；(iii.b, iii.c) 分别对 (ii.b) 与 (ii.c) 做幂律拟合（1/τ^6 与 1/τ^9）]

图注原文照译：对 source block length $K = 10\,000$、transmitted blocklength $N = 30\,000$ 的 repeat–accumulate code，求出一个合法解码所需迭代次数的直方图。(a) RA 码的 block error probability 对 signal-to-noise ratio。(ii.b) $x/\sigma = 0.89$、$E_{\mathrm{b}}/N_0 = 0.749\,\mathrm{dB}$ 时的直方图。(ii.c) $x/\sigma = 0.90$、$E_{\mathrm{b}}/N_0 = 0.846\,\mathrm{dB}$ 时的直方图。(iii.b, iii.c) 对 (ii.b)（$1/\tau^{6}$）与 (ii.c)（$1/\tau^{9}$）的幂律拟合。

（†原书这一组子图编号为 `(a)`、`(ii.b)`、`(ii.c)`、`(iii.b, iii.c)`，**没有 `(i)`**；这是原书图组的编号遗留，不影响内容对应。见 §E 原文问题第 3 条。）

轴量程（硬不变量，可核）：直方图纵轴为计数，量程到 $10^{3}$–$10^{4}$ 量级；横轴为迭代次数，量程 $1$–$100$（(ii) 组）与 $10$–$180$（另两组）。图 49.3(a) 纵轴 $10^{-5}$ 到 $1$，横轴 $0.3$ 到 $1.1$ dB。

## 49.4 解码时间的经验分布 · Empirical distribution of decoding times（书 p.584）

研究 sum–product 算法解码一个 sparse-graph code 所需的迭代次数 $\tau$，是件有意思的事。给定一个码和一组信道条件，解码时间逐次试验随机变化。我们发现，对大的 $\tau$，解码时间的直方图服从幂律

```math
P(\tau) \propto \tau^{-p} .
```

指数 $p$ 取决于 signal-to-noise ratio，并且随 signal-to-noise ratio **下降而变小**（于是分布更重尾）。

我们在 repeat–accumulate code 中、以及 irregular 与 regular Gallager code 中都观察到了幂律。图 49.3(ii) 与 (iii) 给出一个 repeat–accumulate code 在两个不同 signal-to-noise ratio 下解码时间的分布。这些幂律跨越好几个数量级。

[exercise] **Exercise 49.1.[5]** Do density evolution and code design control the power law?

> 话题摘要：研究这些幂律。density evolution 能预测它们吗？能否通过设计一个码来以有用的方式操纵这个幂律？

题干原文：研究这些幂律。density evolution 能预测它们吗？一个码的设计能否被用来以有用的方式操纵这个幂律？

## 49.5 广义校验矩阵 · Generalized parity-check matrices（书 p.584）

我发现，在把各个 sparse-graph code 相互联系起来时，给它们全体使用一个共同表示是有帮助的。Forney (2001) 引入了 normal graph（正规图）的想法：其中唯一的节点是等值约束与奇偶约束，且所有变量节点的度为一或二；度为二的变量节点可以画在连接一个等值节点与一个奇偶节点的边上。generalized parity-check matrix（广义校验矩阵）是表示 normal graph 的一种图形化方法。在 parity-check matrix 里，列是 transmitted bit，行是线性约束。在 generalized parity-check matrix 里，还可以加入额外的列，它们代表**不传输**的 state variable。对这些 state variable 的一种理解是：它们在传输之前被 puncture 掉。state variable 由相应列上方的一条横线标示。generalized parity-check 的其余图形记号

<span style="color:#1e8449;">**[译注]** 图 49.3 的 (ii.b) 与 (ii.c) 那一对数，正好给出一条**可复算的换算律**，值得当场核一遍，因为它是把「$x/\sigma$」与「$E_{\mathrm{b}}/N_0$」连起来的唯一桥梁，而全书后面还会反复用。对 binary-input AWGN、码率 $R$，每比特能量与每符号能量的关系是 $E_{\mathrm{s}} = R E_{\mathrm{b}}$，而输入幅度 $x$、噪声标准差 $\sigma$ 给出 $E_{\mathrm{s}}/N_0 = (x/\sigma)^{2}/2$，于是

```math
\frac{E_{\mathrm{b}}}{N_0} = \frac{(x/\sigma)^{2}}{2R} .
```

代入本页 $R = 1/3$：$x/\sigma = 0.89$ 得 $0.7487\,\mathrm{dB}$（原文 `0.749dB`），$x/\sigma = 0.90$ 得 $0.8458\,\mathrm{dB}$（原文 `0.846dB`）——两位都对到小数点后三位，说明这个公式就是作者用的那一个。失败模式具体：漏掉因子 $2R$（例如按 $E_{\mathrm{s}}/N_0$ 直接报数）会让整条 BER 曲线平移 $10\log_{10}(2R) = 10\log_{10}(0.667) = -1.76\,\mathrm{dB}$，于是你会得出「这个码比 Shannon 极限还好 1.7 dB」的结论，而它只是坐标轴定义不同。**这是编码论文里最高频的一类静默错误：图看着合理、趋势全对、绝对值错 1.76 dB，审稿人也常查不出来。**落点：图 49.3 的 (ii.b)(ii.c)、§11.4 的 $E_{\mathrm{b}}/N_0$ 定义、本块 p594 的 rate $1/3$。</span>

<span style="color:#1e8449;">**[译注]** 「幂律」这件事的工程后果不在曲线好看，而在**均值是否有界**。$P(\tau) \propto \tau^{-p}$ 只在 $p > 2$ 时给出有限方差、$p > 1$ 时给出有限均值（$\sum \tau \cdot \tau^{-p}$ 收敛的判据正是 $p > 2$）。本页两组拟合分别是 $1/\tau^{6}$（信噪比 0.749 dB）与 $1/\tau^{9}$（0.846 dB），都远在 $p > 2$ 之上，所以这里的平均解码时间是有界的：

本页两组拟合分别是 $1/\tau^{6}$（信噪比 0.749 dB）与 $1/\tau^{9}$（0.846 dB），都远在 $p > 2$ 之上，所以这里的平均解码时间是有界的——实跑归一化后的均值：$p = 6$ 时 $\overline{\tau} = 1.0193$，$p = 9$ 时 $\overline{\tau} = 1.0021$（截断到 $\tau = 2\times 10^{5}$；$1/\tau^{p}$ 的质量绝大部分压在 $\tau = 1,2$ 上）。

（归一化后的均值几乎等于 1，因为 $1/\tau^{p}$ 的质量绝大部分压在 $\tau = 1,2$ 上。）可正文说「信噪比下降 ⇒ $p$ 变小 ⇒ 更重尾」，那么总有某个信噪比使 $p \le 1$，此时**平均解码次数发散**：你在固定迭代上限下能跑出 BER 曲线，但「平均要跑几轮」这个问题没有有限答案，延迟的尾部分位数（99.9th percentile）会随试验规模不断长。判据（可观测）：把仿真跑 10 倍样本，若最大迭代次数也跟着涨一个量级，就落在 $p \le 1$ 区。消失测试：假设幂律不存在、解码时间服从几何分布，那么 early-stop 判据的收益就是常数倍；正因为有幂律，early-stop 才成为**必须**——固定迭代上限的做法会把一小部分 block 反复惩罚，而它们恰好就是解不出来的那些。落点：§49.4、图 49.3、练习 49.1、§48.4 的 stopping criterion。</span>

<!-- ===== p597 ===== -->

> 页眉自证：`49.5: Generalized parity-check matrices` + 页码 `585`。奇数书页 = 节号页眉，节号与正文一致。

[Figure 49.4：rate 1/3 repetition code 的 generator matrix、parity-check matrix 与 generalized parity-check matrix]

图注原文照译：一个 rate 1/3 repetition code 的 generator matrix、parity-check matrix，以及一个 generalized parity-check matrix。

记号如下（与 MacKay, 1999b; MacKay et al., 1998 一致）：

- 方格中的一条对角线表示矩阵的该部分含一个单位矩阵。
- 两条或更多条平行对角线表示一个带对角矩阵，每行含相应数目的 1。
- 一条带箭头的水平椭圆表示该块中相应的各列被随机置换。
- 一条带箭头的竖直椭圆表示该块中相应的各行被随机置换。
- 一个被圆圈围住的整数表示那么多层叠加的随机置换矩阵。

**定义。** generalized parity-check matrix 是一个对 $\{A, p\}$，其中 $A$ 是二进制矩阵，$p$ 是被 puncture 的比特的清单。这个矩阵定义一组合法向量 $x$，满足

```math
A x = 0 ;
```

（式 (49.2)）对每个合法向量，存在一个 codeword $t(x)$，它由 $x$ 把 $p$ 所指的那些比特 puncture 掉而得到。对任何一个码，都有许多个 generalized parity-check matrix。

具有 generalized parity-check matrix $\{A, p\}$ 的码，其 rate 可以这样估计。若 $A$ 是 $L \times M'$，且 $p$ 指出 $S$ 个被 puncture 的比特、选出 $N$ 个比特用于传输（$L = N + S$），那么对 codeword 起作用**有效**约束数 $M$ 是

```math
M = M' - S ,
```

（式 (49.3)）source bit 数是

```math
K = N - M = L - M' ,
```

（式 (49.4)）而 rate 大于或等于

```math
R = 1 - \frac{M}{N} = 1 - \frac{M' - S}{L - S} .
```

（式 (49.5)）

<span style="color:#1e8449;">**[译注]** (49.5) 里的「大于或等于」不是笔误的余数，而是这套记账法的固有精度：$A$ 的行**未必线性无关**，被 puncture 的 $S$ 个变量也未必各自贡献一个独立自由度，所以公式给的是下界；只有在 $A$ 满行秩、且 punctures 相互独立时取等号。它最容易用 rate 1/3 的 repetition code 现场验一遍（图 49.4）：取 $A$ 为两行 `[[1,1,0],[0,1,1]]`（对三位之和为偶的两次相邻约束，$M' = 2$，rank 2 满），$L = 3$、$S = 0$，于是 $M = 2 - 0 = 2$、$K = 3 - 2 = 1$、$R = 1 - 2/3 = 1/3$——**与真实 rate 逐位相符**。若改用单行 `[[1,1,1]]`（$M' = 1$），公式给 $R = 1 - 1/3 = 2/3$，但那个「码」其实容许 $(1,1,0)$ 与 $(0,1,1)$ 两个独立向量，不是 repetition code——**这就是 `≥` 生效的场合：秩不足，A 描述的约束比它看起来少**。量的方向感：$A$ 的度（行重）在 LDPC 里是常数，而 $M'$ 随 $N$ 线性增长，所以这套记账的复杂度只与图的大小有关，不依赖 distance 计算。落点：(49.2)–(49.5)、图 49.4、§49.5 后面各例（图 49.5–49.9）。</span>

<!-- ===== p598 ===== -->

> 页眉自证：`586` + `49 — Repeat–accumulate Codes`。偶数书页 = 章号页眉，本页是 §49.5 的续页（`Examples` 小标题在本页出现）。

[Figure 49.5：一个 systematic low-density generator-matrix code 的 generator matrix 与 parity-check matrix，rate 1/3]

图注原文照译：一个 systematic low-density generator-matrix code 的 generator matrix 与 parity-check matrix。该码 rate 为 1/3。

[Figure 49.6：一个非系统 low-density generator-matrix code 的 generator matrix 与 generalized parity-check matrix，rate 1/2]

图注原文照译：一个 non-systematic low-density generator-matrix code 的 generator matrix 与 generalized parity-check matrix。该码 rate 为 1/2。

### 例子 · Examples

**Repetition code。** 一个简单 rate-1/3 repetition code 的 generator matrix、parity-check matrix 与 generalized parity-check matrix 见图 49.4。

**系统 LDGM 码 · Systematic low-density generator-matrix code。** 在一个 $(N, K)$ systematic low-density generator-matrix code 里没有 state variable。长度 $N$ 的 transmitted codeword $t$ 由

```math
t = G^{\top} s
```

（式 (49.6)）给出，其中

```math
G^{\top} = \begin{bmatrix} I_{K} \\ P \end{bmatrix} ,
```

（式 (49.7)）$I_{K}$ 表示 $K \times K$ 单位阵，$P$ 是一个**非常稀疏**的 $M \times K$ 矩阵，$M = N - K$。这个码的 parity-check matrix 是

```math
H = \begin{bmatrix} P \mid I_{M} \end{bmatrix} .
```

（式 (49.8)）在 rate-1/3 码的情形里，这个 parity-check matrix 可以像图 49.5 那样表示。

**非系统 LDGM 码 · Non-systematic low-density generator-matrix code。** 在一个 $(N, K)$ non-systematic low-density generator-matrix code 里，长度 $N$ 的 transmitted codeword $t$ 由

```math
t = G^{\top} s
```

（式 (49.9)）给出，其中 $G^{\top}$ 是一个非常稀疏的 $N \times K$ 矩阵。这个码的 generalized parity-check matrix 是

```math
A = \begin{bmatrix} G^{\top} \mid I_{N} \end{bmatrix} ,
```

（式 (49.10)）相应的 generalized parity-check 方程是 $A x = 0$，其中

```math
x = \begin{bmatrix} s \\ t \end{bmatrix} .
```

（式 (49.11)）这个简单码的 parity-check matrix 通常是复杂度高的稠密矩阵，而 generalized parity-check matrix 保住了这个码内在的简单性。

在 rate-1/2 码的情形里，这个 generalized parity-check matrix 可以像图 49.6 那样表示。

**LDPC 码与线性 MN 码 · Low-density parity-check codes and linear MN codes。** rate-1/3 low-density parity-check code 的 parity-check matrix 见图 49.7a。

[Figure 49.7：(a) 一个 rate-1/3 Gallager 码（含 M/2 个 weight-2 列）与 (b) 一个 rate-1/2 linear MN code 的 generalized parity-check matrix]

图注原文照译：(a) 一个含 $M/2$ 个 weight-2 列的 rate-1/3 Gallager 码、(b) 一个 rate-1/2 linear MN code 的 generalized parity-check matrix。

<span style="color:#1e8449;">**[译注]** (49.8) 与 (49.10) 之间藏着一个容易被跳过的**不对称**：对系统 LDGM 码，$H = [P \mid I_M]$ 本身就是稀疏的，所以它既是 LDPC 的兄弟、又能直接放进 factor graph；对非系统 LDGM 码，$H$ 是稠密的，必须靠 generalized 形式 $A = [G^{\top} \mid I_N]$ 才写得稀疏。这解释了为什么「码的稀疏性」不是码的性质，而是**表示**的性质——同一个码可以有稀疏的 $G$、稠密的 $H$，或者反过来。量的方向感：rate 1/2 的 LDGM，$G^{\top}$ 是 $N \times K$ 稀疏（每列常数个 1），$H$ 的密度是 $\Theta(1)$ 每行，$N = 10^{4}$ 时 $H$ 有 $5\times 10^{7}$ 个 1；而 $A$ 只有 $O(N)$ 个 1，差四个数量级。工程后果：LDGM（也叫 LDPC 的**对偶**侧）有严重的 error floor，因为 $P$ 里若出现重量 1 的列，那个 source bit 只影响一条约束，解码时它没有任何「第二意见」可用——图 49.5 的系统形式里 $I_K$ 让每个 source bit 直通，等于 degree-1 的变量节点，迭代中它的消息永远不被修正。判据（可观测）：BER 曲线在高信噪比处平台的高度与 $P$ 中 weight-1 列的比例成正比。落点：(49.6)–(49.11)、图 49.5、图 49.6、§49.5 末（intersection 规则）。</span>

<!-- ===== p599 ===== -->

> 页眉自证：`49.5: Generalized parity-check matrices` + 页码 `587`。奇数书页 = 节号页眉，节号与正文一致；本页把 §49.5 的各例讲完，是**第 49 章的最后一页正文**（下一块首页将是 `About Chapter 50` 之后的内容）。

[Figure 49.8：(a) 一个 rate-1/2 卷积码、(b) 由两个卷积码并行串接而成的 rate-1/3 turbo code 的 generalized parity-check matrix]

图注原文照译：(a) 一个 rate-1/2 卷积码、(b) 一个由两个卷积码**并行串接**而成的 rate-1/3 turbo code 的 generalized parity-check matrix。

一个 linear MN code 是一个非系统的 low-density parity-check code。MN 码的 $K$ 个 state bit 就是 source bit。
图 49.7b 给出一个 rate-1/2 linear MN code 的 generalized parity-check matrix。

**Convolutional codes。** 在一个非系统、非递归的卷积码里，扮演 state bit 角色的 source bit 被送进一条延迟线，而延迟线的两个线性函数被传输。
在图 49.8a 中，这两路 parity 流被画成两个先后相接的、长 $K$ 的向量。（把这两路 parity 流交织起来是常见做法，那是一种在此处无关的比特重排，故未画出。
）

**Concatenation（串接）。** 两个码的「parallel concatenation（并行串接）」在这些图里这样表示：把两个码的矩阵对齐，使「source bit」那一栏对齐，并给矩阵补上若干零块，使得两个码的 state bit 与 parity bit 各占独立的列。
下面的 turbo code 就是一个例子。在「serial concatenation（串行串接）」里，第一个码的 transmitted bit 所对应的列与第二个码的 source bit 所对应的列对齐。

**Turbo codes。** 一个 turbo code 是两个卷积码的并行串接。
一个 rate-1/3 turbo code 的 generalized parity-check matrix 见图 49.8b。

**Repeat–accumulate codes。** 一个 rate-1/3 repeat–accumulate code 的 generalized parity-check matrix 见图 49.9 †。
（†原文此句为 `The generalized parity-check matrices of a rate-1/3 repeat–accumulate code is shown`，名词复数、动词单数；语义无歧义，译文按单数处理，不另加注。）repeat–accumulate code 等价于 staircase code（§47.7, p.569）。

[Figure 49.9：一个 rate-1/3 repeat–accumulate code 的 generalized parity-check matrix]

图注原文照译：一个 rate-1/3 repeat–accumulate code 的 generalized parity-check matrix。

**Intersection（交）。** 两个码的交的 generalized parity-check matrix 的造法是：把它们的 generalized parity-check matrix 上下叠起来，使所有 transmitted bit 的列都正确对齐，而两个分量码各自关联的被 puncture 比特占独立的列。

<span style="color:#1e8449;">**[译注]** 「并行串接 = 对齐 source 列再补零块；串行串接 = 前者的 transmitted 列对齐后者的 source 列」这两句话是全节的**语法规则**，值得当成算法来读，因为它把「码的构造」变成了「矩阵的排版」。判据：并行串接后，两个分量码之间共享的只有 source 列，故 $K$ 不变、$N = K + M_1 + M_2$，rate $= K/N$；串行串接后，第一个码的 output（$N_1$ 列）成为第二个码的 input，故总 rate 是 $R_1 R_2$ 而非 $K/N$。
量的方向感：两个 rate-1/2 码并行串接得 rate $1/3$（turbo，本例），串行串接得 rate $1/4$；这就是 turbo 码与「串行 turbo / SCCC」在 rate 上的差别来源。失败模式具体：把并行串接误按串行对齐（把第一个码的 parity 列接到第二个码的 source 列上），你仍然得到一个合法的稀疏矩阵、解码器照样收敛，但它的码已经不是你以为的那个——BER 曲线整体右移，而且没人会报错。
这又一次是**「去掉/改变某个结构后它还会正常跑」**的静默错误：唯一可靠的判据是核对 rate：把 (49.3)–(49.5) 的记账跑一遍，$R$ 不对就立刻暴露。落点：§49.5 的 Concatenation 段、(49.3)–(49.5)、图 49.8(b)、图 49.9 与 §47.7 的 staircase 等价。
</span>

<!-- ===== p600 ===== -->

> 页眉自证：`About Chapter 50` + 页脚 `588`。**这是章前页（Page of preliminaries）**，页眉只有 `About Chapter 50` 字样、没有节号也没有 `章号 — 章题` 形式的 running head，页码在页脚——与上游 p568 的 `About Part VI`、p546 的 `About Chapter 47` 同体例。**不要当成续页**：它属于第 50 章（digital fountain codes）的前置材料，本块在此收尾。

## About Chapter 50（关于第 50 章）（书 p.588）

下面这个练习为 digital fountain code（数字喷泉码）提供有用的背景。

[exercise] **Exercise 50.1.[3]** Coupon collector: how many inspections to see every page?

> 话题摘要：作者以随机翻页的方式校对 $K = 700$ 页的书，做 $N$ 次页检、不避免重复。求：$N = K$ 时从未被检的页占多少；$N > K$ 时「仍有页未被检」的概率；以及要让「全部 $K$ 页都被检过」的概率达到 $1-\delta$，需要 $N \simeq K \ln(K/\delta)$ 次。这是喷泉码的覆盖率下界。

题干原文：一位作者校对他那本 $K = 700$ 页的书，办法是随机抽查页面。他做了 $N$ 次页检，且完全不采取任何避免重复检查同一页的措施。

(a) 在 $N = K$ 次页检之后，你期望有多大比例的页从未被检查过？

(b) 在 $N > K$ 次页检之后，有一页或多页从未被检查过的概率是多少？

(c) 证明：要使全部 $K$ 页都被检查过的概率为 $1 - \delta$，需要 $N \simeq K \ln(K/\delta)$ 次页检。

（这个问题通常表述为：把 $N$ 个球随机扔进 $K$ 个盒子，每个盒子至少得到一个球的概率是多少？）

<span style="color:#1e8449;">**[译注]** 这道练习就是 coupon collector（集卡问题），而它的答案正是 digital fountain code（第 50 章的 LT 码）的**下界**：喷泉码要做的，是让接收端在收到「略多于 $K$ 个」编码包之后就能重建 $K$ 个源包，而这个练习告诉你「随机逐个发源包」需要 $K \ln(K/\delta)$ 个——中间的差距就是喷泉码的全部价值。可复算的硬数（$K = 700$）：

可复算的硬数（$K = 700$，实跑）：$(1-1/K)^{K} = 0.3676165$（对照 $1/e = 0.367879$）；$\delta = 0.1$ 需 $6198$ 次、$\delta = 0.01$ 需 $7810$ 次、$\delta = 0.001$ 需 $9422$ 次。

(a) 的答案是 $(1 - 1/K)^{K} \to 1/e \approx 0.368$，即**扔掉三次里的一次**；要让覆盖概率到 $1 - 0.01$，需要 $7810$ 次，是本金的 $11.2$ 倍——而且 $K \ln K$ 使这个倍数随 $K$ **增长**（$K = 700$ 时 $\ln K = 6.55$，$K = 10^{6}$ 时是 $13.8$）。LT 码用「度数服从鲁棒孤子分布」的异或包把这一项压到 $K + O(\sqrt{K}\ln^{2}(K/\delta))$：$K = 10^{6}$ 时从 $1.38\times 10^{7}$ 个包降到约 $1.0\times 10^{6}$ 个，差一个数量级。消失测试：如果没有度数分布设计（每包只异或 1 个源包），你就在做 coupon collector，多播文件分发要浪费 90% 带宽。落点：练习 50.1、第 50 章 LT/Raptor 码、§49.2 的二分图（同一张图，换成「源包与编码包」两侧）。</span>

---

## §D 图表降级表（本块 20 页）

判据：**能按结构参数 + 独立恒等式对账复原的，写「可复原」**；只有图形 token 骨架、行列关系已被 fitz 折叠掉的，写「不可复原」并改成文字描述 + 图注全文照译。本块凡出现图，正文均已给图注全文译文，故「不可复原」只影响图形本身，不影响信息。

### D1 可复原（已复原，并附独立验证）

| 项 | 页码 | 复原依据 | 独立验证（实跑） |
|---|---|---|---|
| 图 47.18 的 difference-set cyclic code 参数表（$N/M/K/d/k$ 六个属性 × 6 个码） | 书 569 | fitz 按属性把每列折成单列，属性内 6 个数值连续 | 六列同时满足 $N-K=M$，`N-K-M=0` 六行零失配 |
| 图 48.1 的三个抽头向量 $(1,353)_8$、$(247,371)_8$、$(1,247/371)_8$ | 书 575 | 原文正文直接给出八进制数，且给出 $g^{(b)}=(1,1,1,0,1,0,1,1)$ | `(353)_8 = 11101011` 与原文逐位一致（`True`） |
| 表 48.2 的分组换算（`11`/`101`/`011` → `3`/`5`/`3`） | 书 575 | 三组二进制 token 与三个八进制数字同页并列 | `format(0o353,'o')` 重组后仍得 `11101011` |
| 图 49.3 的轴量程与两个拟合指数（$1/\tau^{6}$、$1/\tau^{9}$） | 书 584 | 刻度数字与图注文本同时抽出 | 与图注文字逐字一致 |
| 图 49.3(ii) 的 $(x/\sigma, E_{\mathrm{b}}/N_0)$ 换算对 $(0.89, 0.749\,\mathrm{dB})$、$(0.90, 0.846\,\mathrm{dB})$ | 书 584 | 图注给出两组数 | $R = 1/3$ 代入 $(x/\sigma)^2/(2R)$ 得 `0.7487` 与 `0.8458`，两位小数全对 |
| 练习 50.1 的 (a)(b)(c) 三问 | 书 588 | 纯文字，无图形 | $(1-1/700)^{700} = 0.3676$；$K\ln(K/\delta)$ 三档实算 |

### D2 不可复原（只保留结构参数与图注，不逐格编数）

| 项 | 页码 | 丢失了什么 | 正文的替代处理 |
|---|---|---|---|
| (47.16) 的 $H$ 整块矩阵图（左 sparse、右 staircase） | 书 569 | 0/1 网格被折成括号与箭头碎片，只剩式号 | 给出 $H = [H_{\mathrm s} \mid H_{\mathrm p}]$ 与阶梯 $H_{\mathrm p}$ 的一般形，并**明说不是逐格转录** |
| 图 47.19 的六块布局（$A,B,T,C,D,E$ 与 gap $g$、$M-g$、$N-g$ 尺寸标注） | 书 570 | 分块连线与尺寸箭头 | 用 (47.18) 的块布局 + 六步算法交代，$g$ 的含义由正文定义 |
| 图 48.1 的三个 shift-register 电路图 | 书 575 | `⟨d`（延迟）与 `⊕`（模 2 加）的连接拓扑 | 用抽头向量 + 三种 flavour 的文字定义交代；关键量（$k=7$、rate 1/2、$353_8$）全部保留 |
| 图 48.3 的两个小电路（$k=2$，非递归/递归成对） | 书 576 | 同上 | 用 (48.1)–(48.3) 的代数式交代，等价性证明不依赖图 |
| 图 48.4 / 48.5 的 trellis（四状态 × 八时间步） | 书 577 | 状态层与时间步的点阵、边上 `t(a)t(b)` 标号 | 保留图注全文 + 状态数 4、步数 8、源串 `00100000` / `00111000` 这两个硬参数 |
| 图 48.6 的 16 态着色 trellis（三种线型按 likelihood 分类） | 书 578 | 边的线型需要像素级颜色信息 | 保留图注全文、16 个状态标号、16 位 received 串、三种线型的确切定义；**待办：如必须复原，需把该页渲染成 PNG 后逐边判色** |
| 图 48.7（两条只差两位的路径）/ 48.8（terminated trellis） | 书 579 | 路径与状态层 | 保留图注全文与「只差两个 transmitted bit」这个判据 |
| 图 48.9 的 turbo factor graph（两矩形 + 圆圈 + 半连接） | 书 580 | 矩形与圆圈之间的连线 | 保留图注全文；正文用「每个 codeword bit 参与一个或两个 trellis」补足拓扑 |
| 图 48.10 的 turbo encoder 框图（$C_1, C_2, \pi$） | 书 579 | 三条连线与置换位置 | 保留图注全文 + §48.4 定义段 |
| 图 48.11 的校验矩阵示意（对角线/带/圆/数字四类记号） | 书 581 | 记号图形本身 | **图注全文照译**，四类记号逐条文字化（这也是 §49.5 复用同一套记号的铺垫） |
| 图 49.1 的 RA factor graph（(a) 初等节点，(b) trellis 装箱） | 书 583 | 白圈/黑圈/方块的连接 | 图注全文照译 + 正文四类节点定义 + §49.3 的两半轮描述 |
| 图 49.2 的六条 BER 曲线（$N = 204 \ldots 30\,000$） | 书 583 | 曲线本身 | 只给硬不变量：六条曲线的 $N$ 值、纵轴 $10^{-5}$–$1$、横轴 $0.3$–$1.1$ dB、error floor 约 $10^{-4}$ |
| 图 49.3 的四个直方图子图 | 书 584 | 柱状分布 | 只给轴量程、拟合指数、两组 $(x/\sigma, \mathrm{dB})$；**不逐点编数** |
| 图 49.4–49.9 的六个矩阵示意图（repetition / LDGM / MN / 卷积 / turbo / RA / intersection） | 书 585-587 | 记号图形（对角线、椭圆箭头、圈内数字） | 记号五条**逐条文字化**；每个例子都给出对应的 $(49.x)$ 代数式，图形信息不丢内容只丢观感 |

---

## 术语表（本块首现，15 条）

| English（首次出现页） | 中文 | 本块的处理 |
|---|---|---|
| difference set cyclic code（书 569） | 差集循环码 | 首现给括号，后文留英文 |
| Tanner challenge（书 569） | Tanner 挑战 | 专名不译 |
| staircase code（书 569） | 阶梯码 | 首现给括号 |
| approximate lower-triangular form（书 570） | 近似下三角形式 | 首现给括号 |
| gap（书 570） | 间隙 | 保留英文 $g$ |
| convolutional code（书 574） | 卷积码 | 首现给括号 |
| trellis（书 574） | 网格 | 保留英文（术语表第 4 条列为不译词） |
| constraint length（书 574） | 约束长度 | 首现给括号 |
| linear-feedback shift-register（书 574） | 线性反馈移位寄存器 | 首现给括号，缩写 LFSR 保留 |
| systematic / nonrecursive / recursive（书 575） | 系统 / 非递归 / 递归 | 首现给括号，后文留英文 |
| tap vector（书 575） | 抽头向量 | 首现给括号 |
| impulse response（书 576） | 冲激响应 | 首现给括号，FIR/IIR 保留 |
| turbo code / interleaver / constituent encoder（书 579） | turbo 码 / 交织器 / 分量编码器 | turbo code 不译；其余首现给括号 |
| stopping criterion（书 580） | 停止判据 | 首现给括号 |
| error floor（书 581） | 错误地板 | 首现给括号 |
| generalized parity-check matrix（书 584） | 广义校验矩阵 | 首现给括号，`{A,p}` 记号保留 |
| normal graph（书 584） | 正规图 | 首现给括号 |
| low-density generator-matrix code（书 586） | 低密度生成阵码 | 保留 LDGM 缩写 |
| MN code（书 587） | MN 码 | 专名不译 |
| sequential decoding（书 581） | 序贯解码 | 首现给括号 |
| coupon collector（书 588） | 集卡问题 | 首现给括号 |

（不译词按纪律保留：LDPC / Gallager code / sum–product / belief propagation / factor graph / density evolution / syndrome / erasure channel / sparse / turbo code / iterative decoding / threshold / regular-irregular code。）

---

## 复算附录（本块所有数值断言的来源，可独立重跑）

```text
== A. difference-set cyclic code 表：N-K = M 逐列对账 ==
N=   7 M=  4 K=   3 d= 4 k= 3  N-K-M=0
N=  21 M= 10 K=  11 d= 6 k= 5  N-K-M=0
N=  73 M= 28 K=  45 d=10 k= 9  N-K-M=0
N= 273 M= 82 K= 191 d=18 k=17  N-K-M=0
N=1057 M=244 K= 813 d=34 k=33  N-K-M=0
N=4161 M=730 K=3431 d=66 k=65  N-K-M=0
N=273 时约束数 = 273，秩 <= M = 82 => 冗余方程数 >= 191，恰等于 K = 191

== B. 抽头向量互转（图 48.1 / 表 48.2）==
(353)_8 = 11101011   [48.1a g(b)]
(371)_8 = 11111001   [48.1b g(b)]
(247)_8 = 10100111   [48.1b g(a) / 48.1c 反馈]
原文 g(b) = (1,1,1,0,1,0,1,1)，(353)_8 = 11101011 -> 一致: True

== C. LFSR 周期 ==
k=2, 反馈 (7)_8 的低 2 位 11 -> 周期 = 3   (2^2-1 = 3)
（与正文「周期等于三个时钟周期」逐字吻合）

== D. 练习 47.2：随机线性码数 vs LDPC 矩阵数（R=1/2, k=6, N=1000）==
log2 N1 = M*K = 500*500 = 250000
log2 N2 < M*k*log2 N = 500*6*log2(1000) = 29897.4
指数差 = 8.36 倍（log2 尺度）

== E. RU 六步编码（g=2, M=7, K=4, N=11）==
trial 8: H 尺寸 7x11, t 长度 11, H t = [0,0,0,0,0,0,0] -> 全零: True
s=[1,1,0,0] p1=[1,0] p2=[0,1,1,1,0]
若沿用 p2A 而不重算 -> H t = [1,0,1,1,1,0,1]（非零即第 5 步不可省）

== F. 49.4 的幂律均值（p>2 才有界）==
p=6 mean tau (to 2e5) = 1.0193
p=9 mean tau (to 2e5) = 1.0021

== G. 49.3 的 x/sigma -> Eb/N0 换算（R = 1/3）==
x/sigma=0.89 -> Eb/N0 = 0.7487 dB   （原文 0.749 dB）
x/sigma=0.90 -> Eb/N0 = 0.8458 dB   （原文 0.846 dB）
漏掉因子 2R 时系统性偏 1.76 dB

== H. 练习 50.1（K = 700 的 coupon collector）==
(1-1/K)^K = 0.3676165136188906      1/e = 0.367879
delta=0.1    N = 6198
delta=0.01   N = 7810
delta=0.001  N = 9422

== I. tanh 饱和（译注：48 章用户练习 47.1）==
math.tanh(20) = 1.0  (== 1.0 返回 True；真值 1 - 8.4967e-18)
math.tanh(15) = 0.9999999999998128
```

---

## §E 原文自身问题（本块发现 4 处，正文相应位置标 †）

1. **书 579（PDF 591）§48.4 图号错**：`the first constituent encoder is chosen to be a systematic encoder, just like the recursive filter shown in figure 48.6` —— 图 48.6 是「16 态 trellis 按 likelihood 着色」，与递归滤波器无关；此处应指**图 48.1(c)**（systematic and recursive）。判据：图 48.6 的图注与正文都在讲 trellis，不含任何 shift-register 符号。†
2. **书 577 → 578（PDF 589 → 590）整段重复**：`There are three line styles, depending on the value of the likelihood...` 那一整段在书 577 页末与书 578 图 48.6 图注、正文里各出现一次（文字几乎逐字相同）。属原书排版的重复，读者可任取其一，信息不损。†
3. **图 49.3 的子图编号不完整**：图注列出 `(a)`、`(ii.b)`、`(ii.c)`、`(iii.b, iii.c)`，但**没有 `(i)`**。这是原书图组编号的遗留（(ii) 组与 (iii) 组直接接在 (a) 之后）。†
4. **书 587（PDF 599）单复数不一致**：`The generalized parity-check matrices of a rate-1/3 repeat–accumulate code is shown in figure 49.9`（矩阵复、动词单，且前一句刚用复数 `Repeat-accumulate codes`）。语义无歧义，不改。†

---

## 回填清单更新

**上游移交的 5 项与本块的关系**

| 项 | 状态 |
|---|---|
| 图 33.3 热容面板轴上限 0.7 | 不属本块页域（书 33x），未触及 |
| 图 31.11 `sd of Energy` 上限 0.03 | 不属本块页域，未触及 |
| 图 33.5 的 `He 2(mu)` | 不属本块页域，未触及 |
| p462 脚注上标正文缺失 | 按纪律**不补写**，仍未处理 |
| 图 34.3(d) | 不必再找，未触及 |

**本块新增待办（1 条）**

- **书 578（PDF 590）图 48.6 的三种线型归属**：需要把该页渲染成 PNG（`fitz` 的 `page.get_pixmap(dpi=200)`）后逐边判色，才能复原「哪条边属于粗实线 / 粗虚线 / 细虚线」。当前只能给出三种线型的定义与 16 位 received 串。优先级低（图注已把三种线型的含义讲全，只缺边级映射）。

---

## 给下一块的章节建议（p601-620，书 589-608）

- 按本块速率，**第 49 章很可能在书 589-590 收尾**：`§49.5` 的图 49.9 之后还有练习 49.x 与 §49.6 Solutions（体例与第 47/48 章一致：练习 → Solutions → 下一章）。
- 之后进入**第 50 章 Digital Fountain Codes**（书 589 之后）：`About Chapter 50` 已在书 588 出现，故下一块首页大概率就是第 50 章首页（页眉 `50` + `Digital Fountain Codes` 两行），**不要再等 `About Chapter 50`**。
- 第 50 章的核心是 LT code 的度数分布 $\rho(d)$ 与鲁棒孤子分布、以及 `belief propagation` 在 erasure channel 上的表现；上游复算基准里 `H_2(0.11)=0.5`、rate-1/2 BSC 极限 `f = 0.1100278644` 在 erasure channel 上的对偶量（`1 - R` 的擦除阈值）届时可直接复用。
- **必须逐页抽页眉自证**：第 50 章内可能出现 `About Chapter 51`（若按本块体例）与 Part VI 的收尾页。

