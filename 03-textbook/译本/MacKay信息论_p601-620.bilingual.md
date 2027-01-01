# MacKay《Information Theory, Inference, and Learning Algorithms》双语精译 · 书 p.589-608（PDF p601-620）

> **本块定位（逐页页眉实抽自证，非预设）**
>
> | PDF | 书页 | 页眉（实抽） | 内容 |
> |---|---|---|---|
> | 601 | 589 | `50` + `Digital Fountain Codes`（两行）+ 页脚 `589` | **第 50 章首页**；章导言、$q$-ary erasure channel、retransmission 协议、broadcast 论证、Reed–Solomon 码局限起 |
> | 602 | 590 | `590` + `50 — Digital Fountain Codes`；脚注行 `LT stands for 'Luby transform'.` | RS 码 $K(N-K)\log_2 N$ 代价与 $R=K/N$ 预设的困境；LT 码定义、rateless、$K\ln(K/\delta)$ 复杂度、overhead $\sqrt{K}(\ln(K/\delta))^2$；§50.1 编码器两步 |
> | 603 | 591 | `50.2: The decoder` + `591` | §50.2 解码器：消息只有「全不确定 / 全确定」两种；解码算法两步 (50.1)；图 50.1 六面板逐步讲解；§50.3 开头 |
> | 604 | 592 | `592` + `50 — Digital Fountain Codes` | §50.3 度数分布：ideal soliton $\rho$ (50.2)、练习 50.2、robust soliton $\tau$ (50.4)、$S$ (50.3)、$\mu$ (50.5)、$Z$、$K'=KZ$；图 50.2、图 50.3 图注 |
> | 605 | 593 | `50.4: Applications` + `593` | Luby 主定理陈述；图 50.4 图注三组参数；§50.4 应用：storage、RAID 练习 50.3、broadcast 起 |
> | 606 | 594 | `594` + `50 — Digital Fountain Codes` | broadcast 续（$f=0.1\%$ 的一万用户算账）、car/carousel 卫星更新；Further reading（Raptor codes）；§50.5 练习 50.4 |
> | 607 | 595 | `50.5: Further exercises` + `595` | 练习 50.5–50.13 全部 |
> | 608 | 596 | `596` + `50 — Digital Fountain Codes` | §50.6 sparse-graph codes 总结；§50.7 Conclusion（三行）—— **第 50 章在此页结束** |
> | 609 | 597 | 无页眉、无页脚 | `Part VII` + `Appendices`（Part 扉页，纯两行） |
> | 610 | 598 | 无页眉；页脚 `598` | **附录 A 首页**（`A` + `Notation` 两行）；(A.1) 连乘、组合数 (A.2)、$\Gamma(x)$、Stirling (A.3) |
> | 611 | 599 | `A — Notation` + `599` | (A.4) 小 $x$ 展开、$H_2^{-1}$、$f'$ 与 $\dot{x}$、$\Phi(z)$ (A.7)、$\mathbb{E}[r]$、$\lvert x\rvert$、$[A\lvert P]$、转置 (A.8) |
> | 612 | 600 | `600` + `A — Notation` | Trace (A.9)、$\delta_{mn}$、$\delta(x)$ (A.10)、真值函数 (A.11)、`:=` 与 `=` —— **附录 A 在此页结束** |
> | 613 | 601 | 无节号页眉；页脚 `601` | **附录 B 首页**（`B` + `Some Physics`）；§B.1 相变；Boltzmann 分布 (B.1)(B.2)、$N$ 个独立系统 (B.3)(B.4) |
> | 614 | 602 | `602` + `B — Some Physics` | 「只有无穷多状态才有相变」「只有长程关联才有相变」；两个 toy 系统 (B.5)(B.6)(B.7)、$\ln Z$ 两支 (B.9)(B.10) |
> | 615 | 603 | `B.1: About phase transitions` + `603` | 图 B.1/B.2 图注全文；$\beta_c=\ln 2/\epsilon$ (B.11)；方差峰 $N^2\epsilon^2/4$ (B.12)；一阶/连续相变分类起 |
> | 616 | 604 | `604` + `B — Some Physics` | 一阶 vs 连续续；order-parameter 括注；临界点处 typicality 失效（$1/2^{N+1}$ 论证）—— **附录 B 在此页结束** |
> | 617 | 605 | 无节号页眉；页脚 `605` | **附录 C 首页**（`C` + `Some Mathematics`）；§C.1 有限域：域的三条公理、$GF(q)$ 存在性；$GF(2)$ 表 C.1、$GF(p)$、$GF(4)$ 表 C.2/C.3 |
> | 618 | 606 | `606` + `C — Some Mathematics` | $GF(8)$ 多项式映射与完整乘法表；「为什么 Galois 域是线性码的合适语言」；§C.2 左/右特征向量 (C.1)(C.2)、退化、主特征向量、复共轭配对 |
> | 619 | 607 | `C.2: Eigenvectors and eigenvalues` + `607` | 对称矩阵三条性质 (C.3)(C.4)；一般方阵 (C.5)；非负矩阵（Perron–Frobenius 的陈述）；过渡概率矩阵 (C.6) |
> | 620 | 608 | `608` + `C — Some Mathematics` | 表 C.4/C.5/C.6 五个矩阵的特征值特征向量；全 1 向量 $\mathbf{n}$ (C.7)(C.8)、不变分布；零和特征向量；§C.3 微扰论开头 |
>
> **结论**：本块 = **第 50 章全章**（书 589-596，§50.1–§50.7，含 13 道练习）+ **Part VII 扉页**（书 597）+ **附录 A Notation 全篇**（书 598-600）+ **附录 B Some Physics 全篇**（书 601-604）+ **附录 C Some Mathematics 前半**（书 605-608，§C.1–§C.2 完、§C.3 开头）。以上 20 行页眉逐页抽出，**没有一行是预设的**。
>
> **与上游 p581-600 的章节衔接核验（三处上游预判被实测推翻）**
>
> 1. **上游预判「第 49 章在书 589-590 收尾」—— 不成立**。书 589 的页眉直接是 `50` + `Digital Fountain Codes` 两行（章首页版式），书 590 是 `50 — Digital Fountain Codes`。第 49 章**在书 588 之前就已结束**，本块首页即第 50 章首页，**没有任何一页属于第 49 章**。
> 2. **上游预判「不要再等 `About Chapter 50`」—— 正确**，且更进一步：第 50 章**没有** `About Chapter 51` 章前页，练习 50.x 与 §50.7 之后直接是 `Part VII` 扉页（书 597）。
> 3. **上游预判「可能出现 Part VI 收尾页」—— 实测是 `Part VII` 而非 Part VI**。书 597 只有 `Part VII` / `Appendices` 两行，无页码（扉页不排页码），是本块唯一既无页眉也无页脚的一页。
>
> **版式规律（本块 20/20 实测吻合）**：章首页 = 章号 + 章题（两行，无页眉）；偶数书页 = `章号 — 章题`；奇数书页 = `节号: 节名`；**附录首页同章首页体例**（`A`/`B`/`C` + 题名两行），但其后页眉用 `A — Notation` / `B — Some Physics` / `C — Some Mathematics`。**「抽不到节号」不等于续页**——书 601、605、613、617 四个附录首页与书 597 扉页全都抽不到节号，判据是页码奇偶 + 章号跳变 + 是否有页脚页码。

---

<!-- ===== p601 ===== -->

> 页眉自证：本页顶部是 `50` 与 `Digital Fountain Codes` **两行**，页脚只有 `589`——这是**章首页版式**（章号 + 章题分两行，与书 574 第 48 章首页、书 582 第 49 章首页完全同构）。故本页是第 50 章首页，**不是第 49 章的续页**。上游「第 49 章在书 589-590 收尾」的预判在此被推翻。

## 第 50 章 · Digital Fountain Codes（数字喷泉码）（书 p.589）

**Digital fountain codes（数字喷泉码）是面向 erasure channel（擦除信道）的、破纪录的 sparse-graph codes（稀疏图码）。**

erasure channel 极其重要。举例说，走互联网传的文件被切成一个个 packet（包），每个包要么被无错收到，要么根本收不到。描述这种局面的一个简单 channel model 是 $q$-ary erasure channel（$q$ 元擦除信道）：对输入字母表 $\{0,1,2,\dots,q-1\}$ 里的每一个输入，它以概率 $1-f$ 把输入原样传出，以概率 $f$ 传出输出符号 `?`。字母表大小 $q = 2^{l}$，其中 $l$ 是一个包里的比特数。

<span style="color:#2471a3;">**[定义 · $q$-ary erasure channel]**</span> 输入 $x \in \{0,1,\dots,q-1\}$，输出 $y \in \{0,1,\dots,q-1\} \cup \{\verb|?|\}$；$P(y=x \mid x) = 1-f$，$P(y=\verb|?| \mid x) = f$。容量的标准结论是 $C = (1-f)\log_2 q = (1-f)\,l$ bit。

在这样一条信道上通信，常见做法都要用一条从接收端回到发送端的 feedback channel（反馈信道），拿它来控制被擦除包的 retransmission（重传）。比如接收端可以回送消息，指明哪些包缺了，然后这些包被重传。另一种做法是接收端对每个收到的包回送一条 ack（确认）消息；发送端记录哪些包已被确认，重传其余的，直到全部包都被确认。

这些朴素的 retransmission 协议有一个好处：不管擦除概率 $f$ 是多少，它们都能工作。可是学过 Shannon 理论的 purists（原教旨主义者）会觉得这些协议很浪费。如果擦除概率 $f$ 大，第一种协议发回的 feedback 消息条数就会很大。在第二种协议下，接收端很可能最终收到某些包的多份冗余副本，而且 feedback channel 被高强度使用。按 Shannon 的说法，**根本不需要** feedback channel：前向信道的容量是 $(1-f)l$ bit，有没有 feedback 都一样。

<span style="color:#1e8449;">**[译注]** 「有没有 feedback 都一样」这句话在本页是被当作公理引用的，值得把它算到能被反驳的程度。$q$-ary erasure channel 是一个**退化（degraded）**信道：输出 `?` 与输入完全无关，输出 $y\neq\verb|?|$ 则精确等于输入。对这类信道，$I(X;Y)$ 已经等于 $\max_{p(x)} I(X;Y)$，而 feedback 只能提供「过去的输出」，在给定当前输出后它是条件独立的——用链式法则写就是

```math
I(X_{1:N}; Y_{1:N}, \text{feedback}_{1:N-1}) = H(Y_{1:N}) - H(Y_{1:N} \mid X_{1:N}) = N(1-f)\,l,
```

因为 $H(Y_{1:N}\mid X_{1:N}) = N H(f)$（每个包以概率 $f$ 变成 `?`，且各包独立），与 feedback 无关。**消失测试**：如果没有这条「capacity 与 feedback 无关」的结论，你就无法给重传协议定罪，于是「自动重传请求（ARQ）」看起来是无害的实现细节，而不是一个效率上被 Shannon 判死的方案；在 $f = 0.5$、广播场景下你会把同一条内容发两遍以上，带宽利用率停在 $1-f$ 附近而永远上不去。**落点**：第 10 章（$q$-ary erasure channel 的容量）、Cover & Thomas 第 7 章（feedback 不增 capacity 的定理）、练习 50.1（$K=700$ 时的 $1/e$）与本章 §50.4 broadcast 小节（一万用户 $f=0.1\%$ 的算账）。

另有一处常被漏掉的推论：既然 capacity 不含 feedback，那么**去掉** feedback 的代价只体现在「如何让发送端知道该发什么」上，而不体现在速率上。换句话说，把 (50.1) 式的「按需重传」换成「盲目地一直发同一个包的码字」（即 repetition），容量仍是 $(1-f)l$，只是达到它的延迟变长。这解释了为什么 §50.4 的 broadcast 场景要的不是更多 feedback，而是**不用 feedback 也能到容量**的码——fountain 码的存在理由仅此一条。</span>

朴素 retransmission 协议的浪费，在**带擦除的 broadcast channel（广播信道）**这个情形下格外刺眼：一个发送者向许多接收者广播，每个接收者收到的是随机的一部分（比例 $1-f$）的包。如果凡是被一个或更多接收者漏掉的包都必须重传，这些重传将荒谬地冗余——每个接收者其实**早就收到了**重传包中的绝大多数。

所以，我们想要造出这样的 erasure-correcting codes（纠擦除码）：它们不需要 feedback，或者几乎不需要 feedback。经典的纠擦除 block code 叫 Reed–Solomon codes（Reed–Solomon 码）。一个 $(N,K)$ Reed–Solomon 码（建立在大小 $q=2^{l}$ 的字母表上）具有一个理想性质：$N$ 个传输符号中**任意** $K$ 个被收到，原始 $K$ 个源符号就能被恢复出来。〔进一步信息见 Berlekamp (1968) 或 Lin and Costello (1983)；Reed–Solomon 码在 $N < q$ 时存在。〕但 Reed–Solomon 码有一个缺点：它只在 $K$、$N$、$q$ **都小**的时候才有实用性；标准的实现……

<span style="color:#1e8449;">**[译注]** 这里那个方括号里的 `Reed–Solomon codes exist for N < q` 是整章的技术转折点，不是脚注式补充。它意味着字母表大小给 blocklength 封了顶：若每个 packet 是 1500 byte $= 12000$ bit 的以太网 MTU，取 $q = 2^{12000}$ 在数学上合法但在工程上无意义（运算量按 $q$ 的位数爆炸），实际实现必须取 $l = 8$ 即 $q=256$，于是 **$N < 256$**——一个 block 最多 256 个包，也就是约 384 KB 的文件。要在 1 GB 的文件上用它，你必须切块、而切块意味着「任何一块丢了，整个文件就废了」，恰好回到了本页批评的重传困境。**消失测试**：如果没有 LT code 把「blocklength 必须小于 $q$」这条绑掉，大文件分发就只能靠「小 block 拼接 + 逐块 ARQ」，$f$ 一旦波动到高于设计值，接收端就得为一个 256 包的 block 重新下载 384 KB；而 fountain 码只要再抓几个新包。**落点**：书 589 本页该方括号行；下游 §50.1 编码器（度数分布取代 $q$）、练习 50.12（用 RU 快速编码把 fountain 码扩展到小 blocklength）；对照第 47 章 §47.5（$GF(q)$ LDPC 与 $q$ 的代价）。

顺带把 Reed–Solomon 的 O 记号也核对一遍：原文 `cost of order $K(N-K)\log_{2}N$ packet operations` 在 $N = K(1+u)$、$u$ 为 overhead 时是 $O(K^{2}u\log K)$——**关于 $K$ 是二次的**，这才是它「只在 $K$ 小时实用」的算术原因，与 $q$ 的限制是两个独立的瓶颈。$K = 10^{4}$、$u = 0.05$ 时代价约 $10^{8}\times 0.05\times 13.3 = 6.6\times 10^{7}$ 个包运算，而 LT 码的 $K\ln(K/\delta) = 9.9\times 10^{4}$，**差 660 倍**。</span>

---

<!-- ===== p602 ===== -->

> 页眉自证：`590` + `50 — Digital Fountain Codes`。偶数书页 = 章号页眉，故本页是第 50 章**续页**（章导言未完）。页内另有一行独立脚注 `LT stands for 'Luby transform'.`，被 fitz 抽成正文中间的一行。

……的 encoding 与 decoding 代价都是 $K(N-K)\log_2 N$ 量级的 packet operations（包运算）。此外，用 Reed–Solomon 码跟用任何 block code 一样，你必须在传输**之前**估计好擦除概率 $f$、并选定码率 $R = K/N$。万一不走运，真实 $f$ 比预期的大，接收端收到的符号少于 $K$ 个，你打算怎么办？我们希望能有一种简单的办法，把码**在飞（on the fly）**地延长，造出一个更低码率的 $(N',K)$ 码。对 Reed–Solomon 码来说，这样的 on-the-fly 办法根本不存在。

有一条更好的路，由 Michael Luby（2002）在他公司 Digital Fountain 开创——那是第一家以 sparse-graph codes 为商业基础的公司。

我在这里讲的 digital fountain codes，即 **LT codes**，是 Luby 于 1998 年发明的。（脚注：LT 代表 `Luby transform`。）digital fountain code 的想法是这样的：编码器是一口喷泉，源源不断地生产水滴（即 encoded packets）；假如原始源文件大小为 $Kl$ bit，每滴含 $l$ 个 encoded bit。于是，任何想接收这个编码后文件的人，只需在喷泉下面端一个桶接水滴，一直接到桶里的水滴数比 $K$ 略多一点，就可以还原原始文件了。

digital fountain codes 是**rateless（无率）**的，意思是：能从源消息生成的 encoded packets 数目潜在上是无限的；而实际生成多少个可以在飞地决定。不管信道上擦除事件的统计特性如何，我们都可以发送足够多的 encoded packets，使解码器恢复出源数据。源数据可以由**任意**一组 $K'$ 个 encoded packets 解出，其中 $K'$ 略大于 $K$（实践中大约大 5%）。

digital fountain codes 的 encoding 与 decoding 复杂度也小得不可思议。以概率 $1-\delta$ 通信 $K$ 个包，平均 encoding 与 decoding 代价都是 $K\ln(K/\delta)$ 量级的 packet operations。

Luby 把这些码称为 **universal（万能）**，因为它们在**每一条** erasure channel 上同时接近最优，而且随着文件长度 $K$ 增长它们变得非常高效。overhead（开销）$K'-K$ 的量级是 $\sqrt{K}\,(\ln(K/\delta))^{2}$。

<span style="color:#1e8449;">**[译注]** 这一页并排出现的三个量级必须分开记账，否则一定会读成同一个东西。① **计算代价** $K\ln(K/\delta)$ 是**包运算**的条数（每条 = 一次 XOR）；② **overhead** $K'-K$ 是**多收的包数**，量级 $\sqrt{K}(\ln(K/\delta))^{2}$；③ 前一行那个 `K(N-K)\log_2 N` 是 Reed–Solomon 的**编码**代价。它们的 $K$ 依赖完全不同：$K\ln(K/\delta)$ 在 $K=10^{4}$、$\delta=0.05$ 时是 $10^{4}\times 9.90 = 9.9\times 10^{4}$；overhead 是 $\sqrt{10^{4}}\times(\ln(2\times 10^{5}))^{2} = 100\times 149 = 1.49\times 10^{4}$，占 $K$ 的 149%——**这个上界极松**，正文下一段自己说实测只有 5%（$=500$ 包）。**消失测试**：如果把 overhead 误当作 $\sqrt{K}\ln(K/\delta)$ 而不是带平方的那个，你在 $K=10^{4}$ 会预测 1221 包的开销、实测 500，然后误判「Luby 的定理算错了」而去重新推导度数分布；反过来，若把计算代价当成 $K\ln K$ 只说「与 $K$ 同阶」，就丢掉了 $\delta$ 这一维——$\delta$ 从 $0.05$ 收到 $10^{-6}$ 只让 $\ln(K/\delta)$ 从 $9.9$ 涨到 $16.8$，代价涨 1.7 倍，这是 fountain 码在存储场景（要求 $10^{-6}$ 级失效）仍然可用的全部依据。**落点**：书 590 本页四行；§50.3 的 $K'=KZ$（$Z$ 的实测值 1.01–1.31，见下页）；Luby (2002) Theorem 1；练习 50.8（优化目标函数取 $N$ 的均值或 95 百分位）。

最后一笔：这三个量级在 $K\to\infty$ 时的**指数**也不同。计算代价是 $K\ln K$（线性乘对数），overhead 是 $\sqrt{K}\ln^{2}K$（**次线性**），Reed–Solomon 的编码代价是 $K^{2}\ln K$（二次）。所以文件越大，fountain 的优势越大——这是「$K$ 增长」这件事同时喂饱了三个量的唯一解释。</span>

### 50.1 A digital fountain's encoder（数字喷泉的编码器）

每个 encoded packet $t_{n}$ 都由源文件 $s_{1}s_{2}s_{3}\dots s_{K}$ 按如下方式产出：

<span style="color:#2471a3;">**[算法 · LT encoder]**</span>

1. 从 degree distribution（度数分布）$\rho(d)$ 中随机选出该包的 degree（度数）$d_{n}$；$\rho$ 的恰当选择取决于源文件大小 $K$，我们稍后讨论。
2. 均匀随机地选出 $d_{n}$ 个**互不相同**的 input packets，令 $t_{n}$ 等于这 $d_{n}$ 个包按模 2 逐位求和（bitwise sum, modulo 2）。这个和可以通过把各包逐次 XOR 起来实现。

这个编码操作定义了一张连接 encoded packets 与 source packets 的图。如果平均度数 $\overline{d}$ 显著小于 $K$，这张图就是 sparse（稀疏）的。我们可以把所得的码看成一种 **irregular low-density generator-matrix code（非规则低密度生成阵码）**。

解码器需要知道每个收到的包的 degree，以及它在图里连到哪些 source packets。这个信息可以用多种方式告知解码器。举例说，如果发送端与接收端有时钟同步，它们可以用同一个伪随机数发生器、以时钟为种子，各自选出每一个随机 degree 与每一组连接。另一种做法是：发送端挑一个随机 key（密钥）$\kappa_{n}$，给定它之后 degree 与连接由伪随机过程决定，再把这个 key 放在包的 header 里发过去。只要包大小 $l$ 远大于 key 大小（key 只需 32 bit 上下），这个 key 引入的 overhead 代价就很小。

<span style="color:#1e8449;">**[译注]** 步骤 2 里那个 `distinct`（互不相同）不是排版讲究，它是**可逆性**的前提。若允许重复，$t_{n}$ 可能异或到同一个包两次而把它抵消掉，于是「$t_{n}$ 是 $d_{n}$ 个源包的异或」这句话的逆命题就不唯一：度数为 2、两个位置相同，$t_{n} = s_{k}\oplus s_{k} = 0$，这个 check node 对解码**零信息**，却照样占着一个包位、照样被图 50.1 的算法当作度数 2 的节点处理，最终使解码在末尾「停下来但没有解出全部 $s$」。这正是 §50.2 里那句 `If there is no such check node, this decoding algorithm halts... and fails` 的物理来源。**量的方向感**：$K=10^{4}$、$\overline{d}=10$ 时，允许重复会以约 $\overline{d}(\overline{d}-1)/(2K) \approx 4.5\times 10^{-3}$ 的概率让单个包出现重复位置，$K' = 10^{4}$ 个包累积到几乎必然至少有一个坏包——所以抽样必须是**无放回**的，实现上就是「随机洗牌取前 $d_{n}$ 个」而不是「独立掷 $d_{n}$ 次」。**落点**：书 590 步骤 2；§50.2 算法第 1 步的括号（halts and fails）；练习 50.10（构造例子说明该解码器次优）；对照第 47 章 §47.4 LDPC 的 parity-check 也是「每个校验连到若干**不同**的比特」。</span>

---

<!-- ===== p603 ===== -->

> 页眉自证：`50.2: The decoder` + `591`。奇数书页 = 节号页眉，节号与 §50.2 完全吻合，故本页是 §50.2 的**起始页**（不是续页）。本页含图 50.1 的位图 token 与图注。

### 50.2 The decoder（解码器）

对 sparse-graph code 来说，在 erasure channel 这个特例下解码格外容易。解码器的任务是从 $t = Gs$ 恢复 $s$，其中 $G$ 是与那张图关联的矩阵。尝试解这个问题的简单办法是 message-passing（消息传递）。若愿意，我们可以把解码算法看成 sum–product algorithm（和积算法），只不过此时所有消息要么是**完全不确定**的消息，要么是**完全确定**的消息。不确定的消息主张：包 $s_{k}$ 可以取任何值，且等概率；确定的消息主张：$s_{k}$ 取某个特定值，概率为 1。

[Figure 50.1：$K=3$ 个源比特、$N=4$ 个编码比特的 digital fountain code 的六面板解码示例，$t_{1}t_{2}t_{3}t_{4}=1011$]

图注原文照译：$K = 3$ 个 source bit 与 $N = 4$ 个 encoded bit 的 digital fountain code 的解码示例。

图 50.1 的六面板是逐步快照，fitz 抽出的 token 只剩 0/1 数值与面板标签（`a)`–`f)`），连线拓扑已被折叠；但**这张图的信息可以完整重建**，因为正文逐面板讲清了每一步的动作。重建如下（源比特在上、check nodes 在下，$\oplus$ 表示模 2 加）：

| 面板 | 图上动作 | $s_{1}$ | $s_{2}$ | $s_{3}$ | $t_{1}$ | $t_{2}$ | $t_{3}$ | $t_{4}$ |
|---|---|---|---|---|---|---|---|---|
| 初态 | 收到 $t_{1}t_{2}t_{3}t_{4} = 1011$ | ? | ? | ? | 1 | 0 | 1 | 1 |
| a) | 唯一度数为 1 的 check node 是 $t_{1}$，连到 $s_{1}$ | ? | ? | ? | **1** | 0 | 1 | 1 |
| b) | 令 $s_{1} = t_{1} = 1$ | **1** | ? | ? | 1 | 0 | 1 | 1 |
| c) | $s_{1}$ 的值加到它连的所有 check 上，再删掉这些边 | 1 | ? | ? | — | 0 | **0** | **0** |
| d) | 现在 $t_{4}$ 只连着 $s_{2}$，令 $s_{2} = t_{4} = 0$ | 1 | **0** | ? | — | 0 | 0 | **0** |
| e) | $s_{2} = 0$ 加到它连的两个 check 上，删边 | 1 | 0 | ? | — | 0 | 0 | — |
| f) | 两个 check 都只连 $s_{3}$，且**给出一致的值**，恢复 $s_{3}$ | 1 | 0 | **1** | — | — | — | — |

（重建依据：正文逐面板文字 + 初值 $t_{1}t_{2}t_{3}t_{4}=1011$ + 「最后两个 check node 都连 $s_{3}$ 且对 $s_{3}$ 的值一致」这一句。**硬不变量**：每一次迭代恰好消去一个源比特，$K=3$ 需要恰好 3 次；总边数在六面板中单调减少。原图的几何布局不可复原，见 §D。）

这种消息的极端简单性，使解码过程也能被极简单地描述。我们把 encoded packets $\{t_{n}\}$ 叫作 **check nodes（校验节点）**。

<span style="color:#2471a3;">**[算法 · LT decoder（peeling / belief propagation on erasure channel）]**</span>

1. 找一个只连到**一个** source packet $s_{k}$ 的 check node $t_{n}$。（如果不存在这样的 check node，解码算法就在此处停机，无法恢复全部 source packets。）
   (a) 置 $s_{k} = t_{n}$。
   (b) 把 $s_{k}$ 加到所有与 $s_{k}$ 相连的 check $t_{n'}$ 上：
   ```math
   t_{n'} := t_{n'} + s_{k} \qquad \text{for all } n' \text{ such that } G_{n'k} = 1 .
   ```
   （式 (50.1)）
   (c) 删掉所有与 source packet $s_{k}$ 相连的边。
2. 重复第 1 步，直到所有 $\{s_{k}\}$ 都被确定。

<span style="color:#1e8449;">**[译注]** 这个算法就是 sum–product 在 erasure channel 上的**塌缩形态**，而塌缩之后有一条纪律变得不可见、却一样致命：**向外传的必须是 extrinsic 消息，不能是本节点自己的后验**。在一般 sum–product 里写成 $L_{\mathrm{ext}} = L_{\mathrm{post}} - L_{\mathrm{prior}}$；在这里它表现为 (50.1) 的 `for all n' such that G_{n'k} = 1` —— 把 $s_{k}$ 的信息送给**所有与它相连的 check**，而 $s_{k}$ 自己正是从其中一个 check 得来的。听上去像自我循环，实际不是：因为 (c) 紧接着**删掉了所有连边**，那条「来源边」已经不在了，所以后面再被读到的 $s_{k}$ 是「已定值」，不再回传给它的出处。**消失测试**：如果省掉 (c) 的删边，$t_{n}$ 会把自己的值加回自己（$t_{n} := t_{n} + s_{k}$ 而 $s_{k}=t_{n}$ 得 $t_{n} := 0$），于是这个 check 立刻变成恒零，图里所有 0 的传播把大量本可恢复的源比特硬钉死为 0 —— 解码器**照样停机、照样输出一个「解出」的 $s$**，只是它与真值无关。这与第 48 章「turbo 传 full posterior 而非 extrinsic，两轮后幅度指数膨胀、解码器照样收敛给合法码字、BER 差 0.5–1 dB」是同一个 bug 的擦除版；擦除版更危险，因为 $t_{n} := 0$ 是**静默**的，没有幅度饱和可看。**落点**：书 591 步骤 1(b)(c)、(50.1)；§47.3 LDPC 的 row/column update（同理要求 $N(m)\backslash n$）；练习 50.10。</span>

图 50.1 演示了这个解码过程，用的是每个包只含一 bit 的玩具例子。有三个 source packets（上排圆圈）与四个收到的包（下排 check 符号），在算法开始时它们的值是 $t_{1}t_{2}t_{3}t_{4} = 1011$。

第一次迭代时，唯一只连着一个 source bit 的 check node 是第一个 check node（面板 a）。我们把那个 source bit $s_{1}$ 相应地置好（面板 b），丢弃这个 check node，然后把 $s_{1}$ 的值（1）加到与它相连的各 check 上（面板 c），并把 $s_{1}$ 从图上断开。第二次迭代开始时（面板 c），第四个 check node 只连着一个 source bit $s_{2}$。我们把 $s_{2}$ 置为 $t_{4}$（面板 d 里是 0），再把 $s_{2}$ 加到与它相连的两个 check 上（面板 e）。最后我们发现有两个 check node 都连着 $s_{3}$，而**它们对 $s_{3}$ 的值是一致的**（但愿如此！），于是在面板 f 里 $s_{3}$ 被恢复。

### 50.3 Designing the degree distribution（设计度数分布）

degree 的概率分布 $\rho(d)$ 是设计中至关重要的一环：**偶尔**必须出现高 degree 的 encoded packets（也就是 $d$ 与 $K$ 同量级），以保证没有某些 source packet 谁都不连；而**大量**包必须是低 degree 的，这样解码过程……

---

<!-- ===== p604 ===== -->

> 页眉自证：`592` + `50 — Digital Fountain Codes`。偶数书页 = 章号页眉，故本页是 §50.3 的**续页**。本页含图 50.2 与图 50.3 的 token 骨架与图注。

……才能启动、才能持续下去，从而使得 encoding 与 decoding 所涉及的加法运算总数保持很小。对给定的 degree distribution $\rho(d)$，解码过程的统计性质可以用相应版本的 **density evolution（密度演化）** 来预测。

[Figure 50.2：$K=10\,000$、$c=0.2$、$\delta=0.05$ 情形下的 $\rho(d)$ 与 $\tau(d)$ 两条分布曲线]

图注原文照译：$K = 10\,000$、$c = 0.2$、$\delta = 0.05$ 情形下 $\rho(d)$ 与 $\tau(d)$ 的分布，此时 $S = 244$、$K/S = 41$、$Z \simeq 1.3$。分布 $\tau$ 在 $d = 1$ 与 $d = K/S$ 处取最大值。

理想情况下，为了避免冗余，我们希望收到的图具有这样的性质：**每次迭代恰好有一个** check node 的度数为 1。在每次迭代中，当这个 check node 被处理时，图上的度数按这样的方式减少——恰好出现一个新的度数为 1 的 check node。在期望意义上，这个理想行为由 **ideal soliton distribution（理想孤子分布）** 达成：

```math
\begin{aligned}
\rho(1) &= 1/K \\
\rho(d) &= \frac{1}{d(d-1)} \qquad \text{for } d = 2, 3, \dots, K .
\end{aligned}
```

（式 (50.2)）

在这个分布下，期望度数大约是 $\ln K$。

<span style="color:#2471a3;">**[练习 50.2]**</span> **[exercise]** ▷ Exercise 50.2.[2] Derive the ideal soliton distribution. At the first iteration (t = 0) let the number of packets of degree d be h0(d); show that (for d > 1) the expected number of packets of degree d that have their degree reduced to d − 1 is h0(d)d/K; and at the tth iteration, when t of the K packets have been recovered and the number of packets of degree d is ht(d), the expected number of packets of degree d that have their degree reduced to d − 1 is ht(d)d/(K − t). Hence show that in order to have the expected number of packets of degree 1 satisfy ht(1) = 1 for all t ∈ {0, . . . K − 1}, we must to start with have h0(1) = 1 and h0(2) = K/2; and more generally, ht(2) = (K − t)/2; then by recursion solve for h0(d) for d = 3 upwards.

（话题摘要：推导理想孤子分布 (50.2)——从「每一轮期望恰好出现一个度数为 1 的校验」这一要求，用「度数 $d$ 的包被删掉一条边的概率是 $d/(K-t)$」递推回去，得到 $h_{0}(d) = K/(d(d-1))$。）

<span style="color:#1e8449;">**[译注]** 这条练习的机制值得点破，因为它是整章唯一一个「用线性期望反推分布」的推导，也是最容易做错方向的一步。关键量是这个比例 $d/(K-t)$：第 $t$ 轮时还有 $K-t$ 个源比特未定，一个度数为 $d$ 的 check node 的 $d$ 条边**均匀**落在这些源比特上，所以它「恰好被消掉一条边」的概率是 $d/(K-t)$，而且——这是**线性期望**在起作用，不需要独立性——期望减少的条数就是 $h_{t}(d)\cdot d/(K-t)$。于是簿记方程是

```math
h_{t+1}(d) = h_{t}(d) - \frac{h_{t}(d)\,d}{K-t} + \frac{h_{t}(d+1)(d+1)}{K-t},
```

要求 $h_{t}(1) = 1$ 对所有 $t$ 成立，把 $t=0$ 的边界条件代回去，解出 $h_{0}(d) = K/(d(d-1))$（因为 $\sum_{d>1} K/(d(d-1))\cdot d/K = \sum_{d>1} 1/(d-1)$ 与 $h_0(1)=1$ 一起给出 $\sum$ 的望远镜和）。**数值自查**：$K=10^{4}$ 时 $\sum_{d}\rho(d) = 1.0000000000$（我实算，见复算附录 A），而期望度数 $\sum d\rho(d) = 9.787606$，与 $\ln 10^{4} = 9.210340$ 同量级但**高 6.3%**——原文说 `roughly ln K` 是准确的，差在调和数 $\sum_{d=1}^{K-1}1/d = \ln K + \gamma + O(1/K)$ 里那个 Euler 常数 $0.5772$。**消失测试**：没有这个 telescope 性质，你就无法解释为什么 $1/(d(d-1))$ 而不是看起来更自然的 $1/d$ 或 $1/d^{2}$——后者都不满足 $h_{t}(1)\equiv 1$。**落点**：书 592 (50.2) 与练习 50.2；练习 50.4 的 (50.6) 是它加上 $\tau$ 后的版本；§50.3 后文的 density evolution。

把递推在 $K = 10$ 上跑一遍可以把 (50.2) 的数字摊开：$h_{0}(1) = 1$、$h_{0}(2) = 5$、$h_{0}(3) = 10/6 = 1.667$、$h_{0}(4) = 10/12 = 0.833$、$h_{0}(10) = 10/90 = 0.111$，总和 $\sum h_{0}(d) = K = 10$ 恰好用尽预算——也就是说 ideal soliton 是**紧**的：它把「每一轮恰好一个度数 1 的校验」这条要求用尽，一点余量都不留，这就是它一遇涨落就崩的原因（正文下一段）。</span>

这个度数分布实践起来效果很差，因为围绕期望行为的**涨落**使它在解码过程的某一点上极可能**根本没有**度数为 1 的 check nodes；而且，还会有少数 source nodes 一条连接都收不到。一个小的修改就能修好这两个问题。

**robust soliton distribution（鲁棒孤子分布）**多带两个参数 $c$ 与 $\delta$；它被设计成：在整个解码过程中，度数为 1 的 check 的期望个数约为

```math
S \equiv c\,\ln(K/\delta)\,\sqrt{K},
```

（式 (50.3)）

而不是 1。参数 $\delta$ 是这样一个概率的界：在收下某个数目 $K'$ 个包之后，解码仍然无法跑到完成的概率。参数 $c$ 是一个 1 量级的常数——如果我们的目标是**证明** Luby 关于 LT codes 的主定理；不过在实践中它可被视为一个自由参数，取值比 1 稍小能得到好结果。我们定义一个正函数

```math
\tau(d) =
\begin{cases}
\dfrac{S}{K}\dfrac{1}{d} & \text{for } d = 1, 2, \dots, (K/S)-1 \\\
\dfrac{S}{K}\ln(S/\delta) & \text{for } d = K/S \\\
0 & \text{for } d > K/S
\end{cases}
```

（式 (50.4)）

（见 §50.3 下文与练习 50.4，p.594），然后把 ideal soliton distribution $\rho$ 与 $\tau$ 相加再归一化，得到 robust soliton distribution $\mu$：

```math
\mu(d) = \frac{\rho(d) + \tau(d)}{Z},
```

（式 (50.5)）

其中 $Z = \sum_{d}\left[\rho(d) + \tau(d)\right]$。要保证接收端能以至少 $1-\delta$ 的概率把解码跑到完成，所需的 encoded packets 数目是 $K' = KZ$。

<span style="color:#1e8449;">**[译注]** 这一页的法则是全章最值得复算的一处，因为 (50.3)(50.4)(50.5) 与图 50.2 图注里的**四个数字**互相锁定，任写错一个都会立刻对不上。取 $K=10^{4}$、$c=0.2$、$\delta=0.05$：由 (50.3)，$S = 0.2\times\ln(200000)\times 100 = 0.2\times 12.2061\times 100 = 244.12$，与图注 `S = 244` 吻合；$K/S = 10000/244.12 = 40.96$，与图注 `K/S = 41` 吻合；再由 (50.5) 把 $\tau$ 的两支加起来

```math
Z = 1 + \frac{S}{K}\sum_{d=1}^{K/S-1}\frac{1}{d} + \frac{S}{K}\ln\frac{S}{\delta} = 1 + 0.0244\times 4.279 + 0.0244\times 8.493 = 1.3112,
```

与图注 `Z ≃ 1.3` 吻合。**四个数全对**（图 50.4 的另三组参数共五个数也全对，见 §D 与复算附录 B）。**一个必须留意的坑**：这里的 $\ln$ 是**自然对数**，而 MacKay 全书约定 `log` 是 base 2、`ln` 是自然对数（见附录 A 书 598 第一条）。若误用 $\log_2$，$S$ 会整体乘 $\ln 2 = 0.693$，$S$ 从 244 掉到 169，$Z$ 从 1.31 掉到 1.22，$K'$ 少算 900 个包——而**下游一切照跑**，仿真只是效率差 9%，没有报错。**落点**：书 592 (50.3)–(50.5) 与图 50.2 图注；附录 A 书 598 `log` 与 `ln` 的约定；§50.4 Luby 主定理（`K' = K + 2\ln(S/\delta)S` 同用 $\ln$）。

顺便把 $\tau$ 的两根竖条算清：$\tau(1) = S/K = 0.0244$、$\tau(K/S) = (S/K)\ln(S/\delta) = 0.0244\times 8.493 = 0.2072$，**spike 是左端点的 8.5 倍**。图 50.2 图注只说 `τ is largest at d = 1 and d = K/S`，不提前者只有后者的八分之一（见 §E 第 4 条）。这两个「峰」的功能完全不同：$d=1$ 那条负责**启动**（保证第一轮有东西可剥），$d=K/S$ 那条负责**收官**（保证没有源包被漏掉）。</span>

[Figure 50.3：度数为 1 的 check 数 $S$（上图）与量 $K'$（下图）作为 $c$、$\delta$ 两个参数的函数，$K=10\,000$]

图注原文照译：degree-one check 的条数 $S$（上图）与量 $K'$（下图）作为两个参数 $c$ 与 $\delta$ 的函数，$K = 10\,000$。Luby 的主定理证明：存在某个 $c$ 值，使得给定 $K'$ 个收到的包时，解码算法将以概率 $1-\delta$ 恢复 $K$ 个源包。

图 50.3 的两个子图只有轴刻度被抽出（上图纵轴 $0$–$140$、下图上界到 $11\,000$，三条曲线标 $\delta = 0.01, 0.1, 0.9$，横轴为 $c$），**曲线本身不可复原**。但两个子图的全部内容由 (50.3) 与 $K'=KZ$ 解析决定，可逐点重算，见下页 §50.3 末的复算表。

---

<!-- ===== p605 ===== -->

> 页眉自证：`50.4: Applications` + `593`。奇数书页 = 节号页眉，故本页含 §50.4 的起始。本页另含图 50.4 图注（三组 $c,\delta$ 参数）。

Luby（2002）的分析解释了 $\tau$ 的**小 $d$ 端**起什么作用——保证解码过程能**启动**；而 $\tau$ 在 $d = K/S$ 处的那个 **spike（尖峰）** 被加进来，是为了保证每个 source packet 至少被某个 check 连到一次的概率足够高。

Luby 的关键结果是：对某个恰当的常数 $c$ 值，收到 $K' = K + 2\ln(S/\delta)\,S$ 个 check 就能保证全部包以至少 $1-\delta$ 的概率被恢复。在这些示例图中，我把允许的解码失败概率 $\delta$ 设得相当大，因为**实际的**失败概率远小于 Luby 那个保守分析所提示的值。

[Figure 50.4：$K=10\,000$ 时恢复整个文件所需实际包数 $N$ 的三个直方图，三组参数分别对应 $c=0.01/0.03/0.1$]

图注原文照译：恢复一个大小 $K = 10\,000$ 包的文件所需的**实际**包数 $N$ 的直方图。参数如下——最上面的直方图：$c = 0.01$、$\delta = 0.5$（$S = 10$、$K/S = 1010$、$Z \simeq 1.01$）；中间的：$c = 0.03$、$\delta = 0.5$（$S = 30$、$K/S = 337$、$Z \simeq 1.03$）；最下面的：$c = 0.1$、$\delta = 0.5$（$S = 99$、$K/S = 101$、$Z \simeq 1.1$）。

图 50.4 的三个直方图柱体不可复原（fitz 只抽出横轴刻度 $10\,000$–$12\,000$ 与三类参数），但**九个数全部可解析重算并对上**：$S = 9.903 / 29.710 / 99.035$（图注 $10/30/99$）、$K/S = 1009.75 / 336.58 / 100.97$（图注 $1010/337/101$）、$Z = 1.0104 / 1.0311 / 1.1036$（图注 $1.01/1.03/1.1$）。三个 $Z$ 也就是三个直方图的**均值位置**：$K' = 10\,104 / 10\,311 / 11\,036$，即 overhead $1.0\% / 3.1\% / 10.4\%$。

<span style="color:#1e8449;">**[译注]** 图 50.4 与图注合起来给出的是全章唯一一处「保守分析 vs 实测」的对照，而这三个数恰好把 overhead 的成本函数画清楚了。把 $Z$ 的解析式按 $S/K$ 展开：$Z - 1 = (S/K)\left[H_{K/S} + \ln(S/\delta)\right] \approx (S/K)\left[\ln(K/S) + \ln(S/\delta)\right] = (S/K)\ln(K/\delta)$，于是 $K' \approx K + S\ln(K/\delta) = K + c\sqrt{K}\,(\ln(K/\delta))^{2}$——这**正是**书 590 那句 `overhead is of order $\sqrt{K}(\ln(K/\delta))^{2}$` 的来历，$c$ 就是它的常数。三种 $c$ 给出 $1.0\%/3.1\%/10.4\%$，说明 overhead 对 $c$ 近似**线性**（$c$ 涨 10 倍，overhead 涨 10.4 倍）。**方向的判断**：$K=10^{4}$ 时 $c=0.01$ 已把 overhead 压到 1%，但代价是 $S = 10$，$K/S = 1010$——spike 落在 $d=1010$ 处，意味着你要给一部分包分配接近 1/10 文件长度的度数，编码一个包要 XOR 1010 次，于是**编码代价**从 $K\ln(K/\delta) = 9.9\times 10^{4}$ 涨到 $\approx K/S$ 量级的$1010\times$... 更准确地说，spike 贡献的总边数是 $K\ln(S/\delta) = 10^{4}\times\ln(20) = 3.0\times 10^{4}$，仍可接受；但**尾部延迟**（95 百分位，练习 50.8 的目标函数）会被 spike 拖长。**消失测试**：没有这个 $c$ 旋钮，overhead 与编码代价就绑死成一个 trade-off 的**单点**，而实际上它是**一条曲线**，你可以按「文件大小是否远大于 $K$」来选点。**落点**：书 593 图 50.4 图注；书 592 (50.4)(50.5)；练习 50.8（把 $c$ 当优化变量，目标取 $N$ 的均值或 95 百分位）；§50.4 storage 小节（$10^{-3}$/天的损毁率要求 $\delta$ 更小，$c$ 的可用范围被压缩）。</span>

实践中，LT codes 可以被调到这样的程度：原始大小 $K \simeq 10\,000$ 包的文件，以约 5% 的 overhead 被恢复。图 50.4 给出了两组参数设置下所需实际包数的直方图，它们达到的平均 overhead 分别小于 5% 与 10%。

### 50.4 Applications（应用）

digital fountain codes 在非常多的情境下都是出色的解决方案。这里提两个。

**Storage（存储）**

你想为一个大文件做备份，但你知道你的磁带和硬盘全都不可靠——所谓不可靠，是指「某个设备内部的某些存储包永久丢失」这种**灾难性失效**的发生率大约是每天 $10^{-3}$。你应当怎样存这个文件？

可以把 digital fountain 当成喷泉，把 encoded packets **洒遍各处**，洒到每一个可用的存储设备上。之后要恢复这个大小曾是 $K$ 包的备份文件，只需从**任意地方**找到 $K' \simeq K$ 个包即可。损坏的包无所谓：跳过它们，去别处多找几个包就行。

这种存储方法在文件**恢复速度**上也占优势。在硬盘里，标准做法是把一个文件存放在硬盘的连续扇区中，以便快速读取该文件；但如果——偶尔会发生——某个包丢了（因为读磁头瞬间偏离轨道，产生一串该包的纠错码纠正不了的错误），那么整块盘必须转一整圈，把这个包重新送到磁头下面读第二次。转一圈所需的时间会给文件系统带来不受欢迎的延迟。

如果文件改用 digital fountain 原理来存，把数字水滴存放在硬盘上一段或几段连续扇区里，那么你**永远不必**忍受重读一个包的延迟；包丢失变得不那么要紧，硬盘因而可以跑得更快、容忍更高的噪声水平、并减少花在 noisy-channel coding 上的资源。

<span style="color:#2471a3;">**[练习 50.3]**</span> **[exercise]** ▷ Exercise 50.3.[2] Compare the digital fountain method of robust storage on multiple hard drives with RAID (the redundant array of independent disks).

（话题摘要：把「多盘 + fountain 编码」与 RAID 的冗余方案对比——RAID 的冗余是**定量的、按盘位算的**（RAID 5 容忍 1 盘、RAID 6 容忍 2 盘），fountain 的冗余是**按包算的、连续可调的**。）

<span style="color:#1e8449;">**[译注]** 这一段里 `10^{−3} per day` 那个数字是全章唯一一个来自工程的输入，值得把它换算成 fountain 与 RAID 的**判据差**。$10^{-3}$/天的单盘灾难失效，意味着单盘的 MTBF 约 $1000$ 天 $\approx 2.7$ 年；三个盘做 RAID 5 时，一组内任意一盘的失效仍可恢复，但**重建窗口**里（一块 4 TB 盘重建按 100 MB/s 需 $4\times 10^{4}$ s $\approx 11$ 小时）第二块盘失效就全组丢——概率约 $10^{-3}\times 11/24 = 4.6\times 10^{-4}$，**比单盘失效概率还高一个量级**，这是 RAID 5 在大盘时代被弃用的真实原因。fountain 版把这件事变成加法：文件切成 $K$ 包、总冗余率 $1+u$，只要**任意** $(1+u)K$ 个包还在就能恢复，于是失效的判据是「同时在线的包数跌破 $(1+u)K$」而不是「两块盘同时坏」，而前者在 $u=0.05$ 时允许你损失 5% 的包——按 $10^{-3}$/天，一个 100 盘、每盘 1000 包的库里每天期望损坏 100 个包，占 $10^{5}$ 总量的 $0.1\%$，远低于 5% 的预算。**消失测试**：没有「任意 $K'$ 个包即可恢复」这条性质，你就必须记录**哪些**包丢了才能定向修复，而记录本身就要一份可靠的元数据——那正是本章开头批评的「靠 feedback 的重传协议」在存储场景的翻版。**落点**：书 593 本段；练习 50.3；§50.1 编码器「任意 $K'$ 个包」；练习 50.12（小 blocklength 下 fountain 是否仍优于 RAID）。</span>

**Broadcast（广播）**

设想某地区有一万个订户，希望从广播方接收一部数字电影。广播方可以用包的形式把电影发出去……

---

<!-- ===== p606 ===== -->

> 页眉自证：`594` + `50 — Digital Fountain Codes`。偶数书页 = 章号页眉，故本页是 §50.4 broadcast 小节的**续页**。本页含 Further reading 与 §50.5 的第一道练习。

……经由一条广播网——比如一条宽带电话线，或者卫星。

设想并非所有包都在所有家庭被收到。假定每个家庭丢掉其中 $f = 0.1\%$。若采用标准做法，即把文件当成一串没有编码的包直接发，那么每个家庭都得通知广播方它缺的那 $fK$ 个包，并要求重传。而有一万个订户都在请求这样的重传，那就相当于几乎**每一个**包都被请求重传。于是广播方为了确保多数订户收到整部电影，不得不把整场广播重发**两遍**，而多数用户不得不在下载完成前等待大约**两倍**于理想时长的时间。

如果广播方改用 digital fountain 来给电影编码，每个订户可以从**任意** $K' \simeq K$ 个包恢复电影。于是广播只需持续大约 $1.1K$ 个包，而每个家庭极可能已成功恢复整个文件。

另一个应用是向汽车广播数据。设想我们想通过卫星给车载导航数据库发送更新。车有几十万辆，它们只在开在开阔公路上时才能接收数据；**没有 feedback channel**。发送数据的一个标准做法是把它放进一个 **carousel（旋转木马）**，按固定的周期序列循环广播这些包。「是的，一辆车可能过隧道，漏掉几百个包，但等一小时之后 carousel 转完一整圈（但愿如此），它就能把这些漏掉的包收回来；或者也许是第二天……」

如果卫星改用 digital fountain，那么每辆车只需接收等于原始文件大小（加 5%）的数据量。

<span style="color:#1e8449;">**[译注]** 本页那两笔账（一万用户 → 重发两遍；汽车 → 1.1 倍）都能从同一个式子推出来，值得把它写死，因为它是「为什么 feedback 在广播里是负资产」的定量版本。设订户数 $M=10^{4}$、丢包率 $f = 10^{-3}$、每户需要 $K$ 个包。**有序重传**下，某一个特定包被某个特定订户漏掉的概率是 $f$，于是它**被至少一个**订户漏掉的概率是 $1-(1-f)^{M} \approx 1 - e^{-Mf} = 1 - e^{-10}$，即 $0.99995$——几乎所有包都必须重发，与正文那句 `a retransmission request for almost every packet` 精确一致。更狠的是：这类「按需补发」要跑若干轮，$r$ 轮后仍缺的包占 $f^{r}$，但每一轮都要求**全员**在线等待，因此总时长是 $K/f^{r}$ 的形式——$f = 10^{-3}$ 时 $r=1$ 就要 $1000K$，正文说的「两遍」是乐观的情形（假定只补发那些真的被缺的包且请求合并）。**fountain 侧**：$K' = 1.1K$ 只要求每户收到 $1.1K$ 个**任意**包，而每户实际能收到的包数是 $0.999N$（$N$ 为总发数），于是 $N \ge 1.1K/0.999 = 1.101K$，与 $1.1K$ 几乎无差——$f=0.1\%$ 这种小擦除率对 fountain 是免费的，而对有序重传是要命的。**消失测试**：如果去掉「任意 $K'$ 个包」这条，广播时长就变成 $K/(1-f)^{M}$ 而不是 $1.1K$，在 $M=10^{4}$、$f=10^{-3}$ 时前者是 $2.2\times 10^{6}K$ 量级（实际会被 ARQ 轮次终结，但仍是 $10^{3}K$ 量级），差三到四个数量级。**落点**：书 594 本段两处；书 589 的 capacity $(1-f)l$ 与 feedback 无关；练习 50.9（量化 car/carousel 的优势）；练习 50.3（存储场景的同一笔账）。</span>

**Further reading（延伸阅读）**

Digital Fountain 公司卖的编码器与解码器比这里描述的 LT codes 效率还要高，而且对**所有** blocklength 都好用，而不只是 $K$ 在 $10\,000$ 上下这样的大长度。Shokrollahi（2003）给出 **raptor codes**，它是 LT codes 的扩展，编码与解码都是线性时间。

<span style="color:#2471a3;">**[注 · raptor 的位置]**</span> raptor = **ra**pid **tor**nado 的缩写（Shokrollahi 的命名），其结构是「外层一个高码率 LDPC-like precode + 内层 LT code」。关键差别只在**一处**：LT code 的 $\tau$ 里那个 spike 是因为要保证每个源包至少连一次；raptor 把这件事交给 precode 做完，于是内层可以**删掉 spike**、只用 $\rho$ 的小 $d$ 端，overhead 从 $O(\sqrt{K}\ln^{2}(K/\delta))$ 降到 $O(\ln^{2}(K/\delta))$。这正是 $K$ 小时 LT 表现差的原因（$\sqrt{K}$ 项在 $K$ 小时不成比例地大），也是「对所有 blocklength 都好用」这句话的技术内容。

### 50.5 Further exercises（进一步练习）

<span style="color:#2471a3;">**[练习 50.4]**</span> **[exercise]** ▷ Exercise 50.4.[2] Understanding the robust soliton distribution. Repeat the analysis of exercise 50.2 (p.592) but now aim to have the expected number of packets of degree 1 be ht(1) = 1 + S for all t, instead of 1. Show that the initial required number of packets is

```math
h_{0}(d) = \frac{K}{d(d-1)} + \frac{S}{d} \qquad \text{for } d > 1 .
```

（式 (50.6)）

The reason for truncating the second term beyond d = K/S and replacing it by the spike at d = K/S (see equation (50.4)) is to ensure that the decoding complexity does not grow larger than O(K ln K). Estimate the expected number of packets sum_d h0(d) and the expected number of edges in the sparse graph sum_d h0(d) d (which determines the decoding complexity) if the histogram of packets is as given in (50.6). Compare with the expected numbers of packets and edges when the robust soliton distribution (50.4) is used.

（话题摘要：把练习 50.2 的推导目标从 $h_{t}(1)=1$ 改成 $h_{t}(1)=1+S$，得到 $h_{0}(d) = K/(d(d-1)) + S/d$；再算**不截断**时的包数与边数，与**截断后**的 (50.4) 对比，以此证明 truncation 的必要性。）

---

<!-- ===== p607 ===== -->

> 页眉自证：`50.5: Further exercises` + `595`。奇数书页 = 节号页眉，节号与 §50.5 吻合，故本页是 §50.5 的**续页**。本页是纯练习页，无图。

<span style="color:#2471a3;">**[练习 50.5]**</span> **[exercise]** Exercise 50.5.[4] Show that the spike at d = K/S (equation (50.4)) is an adequate replacement for the tail of high-weight packets in (50.6).

（话题摘要：证明 $d = K/S$ 处的 spike 足以替代 (50.6) 里高重量包的尾巴——也就是「用一条度数 $K/S$ 的边一次盖住 $S$ 个源包」这件事，在覆盖率上与「用一整条幂律尾巴慢慢盖」等价，但边数少一个因子。）

<span style="color:#1e8449;">**[译注]** 练习 50.4 与 50.5 是一对，它们的答案合起来正好是本页最硬的一笔账，我把它算到了具体数字。**不截断**（用 (50.6) 全部 $d$）：第二项的边数是 $\sum_{d} (S/d)\cdot d = S\cdot(K - K/S) \approx SK$；**截断 + spike**（用 (50.4)）：spike 处包数 $K\tau(K/S) = S\ln(S/\delta)$、每包度数 $K/S$，边数 $= K\ln(S/\delta)$。取 $K=10^{4}$、$S=244$、$\delta=0.05$：

```math
\frac{\text{tail edges}}{\text{spike edges}} = \frac{2.43\times 10^{6}}{8.49\times 10^{4}} = 28.6 .
```

也就是（我实跑，见复算附录 D）截断把这一项的边数省掉 **28.6 倍**，而覆盖率只从「每源包期望被盖 $S = 244$ 次」降到「$\ln(S/\delta) = 8.49$ 次」——后者仍然远超 1，所以「每个源包至少被连到一次」这条要求照样满足：$1-(1-1/S)^{S\ln(S/\delta)} = 0.99980$，而解析式 $e^{-\ln(S/\delta)} = \delta/S = 2.05\times 10^{-4}$ 与之吻合到第 4 位。**消失测试**：如果不截断，$\sum_{d} h_{0}(d)d \approx K\ln K + SK$，第二项含 $\sqrt{K}$ 因子（因 $S \propto \sqrt{K}$），于是解码复杂度是 $O(K^{1.5})$ 而不是 $O(K\ln K)$——$K=10^{4}$ 时是 $2.4\times 10^{6}$ 对 $9.9\times 10^{4}$，**多 24 倍**的 XOR，在手机端就是能不能实时解码的差别。**落点**：书 594 练习 50.4 (50.6)、书 595 练习 50.5、(50.4) 的 spike；§50.3 正文 `$K\ln(K/\delta)$ 量级`（书 590）；练习 50.6（实验检验 spike 与尾巴各自是否必要）。

包数的一侧也值得对一下：截断版的期望包数是 $\sum_{d}h_{0}(d) = K(1-1/K) + S\sum_{d\le K/S}1/d \approx K + S\ln(K/S) = 10^{4} + 244\times 4.28 = 1.10\times 10^{4}$；不截断版是 $K + S H_{K-1}\approx 10^{4} + 244\times 9.79 = 1.24\times 10^{4}$。包数只差 12%（因为 $\ln K$ 对 $\ln(K/S)$ 差别不大），**边数差 28.6 倍**——这正是「解码复杂度由边数而非包数决定」的教科书式例证：看错了指标，就会得出「截断只省 12%，不值得」的错误结论。</span>

<span style="color:#2471a3;">**[练习 50.6]**</span> **[exercise]** Exercise 50.6.[3C] Investigate experimentally how necessary the spike at d = K/S (equation (50.4)) is for successful decoding. Investigate also whether the tail of ρ(d) beyond d = K/S is necessary. What happens if all high-weight degrees are removed, both the spike at d = K/S and the tail of ρ(d) beyond d = K/S?

（话题摘要：实验考察 spike 与 $\rho$ 在 $d > K/S$ 上的尾巴各自对成功解码的必要性；再把两者**都**删掉（所有高重量度数消失），看会发生什么——预期落在「有源包谁也连不到」这一失效模式上。）

<span style="color:#2471a3;">**[练习 50.7]**</span> **[exercise]** Exercise 50.7.[4] Fill in the details in the proof of Luby's main theorem, that receiving K′ = K + 2 ln(S/δ)S checks ensures that all the source packets can be recovered with probability at least 1 − δ.

（话题摘要：补全 Luby 主定理的证明细节——收下 $K' = K + 2\ln(S/\delta)S$ 个 check 后，全部源包以至少 $1-\delta$ 的概率被恢复。）

<span style="color:#2471a3;">**[练习 50.8]**</span> **[exercise]** Exercise 50.8.[4C] Optimize the degree distribution of a digital fountain code for a file of K = 10 000 packets. Pick a sensible objective function for your optimization, such as minimizing the mean of N, the number of packets required for complete decoding, or the 95th percentile of the histogram of N (figure 50.4).

（话题摘要：为 $K=10\,000$ 的 fountain code 优化度数分布；目标函数自选（$N$ 的均值 vs $N$ 的 95 百分位），后者对应「尾部延迟」，前者对应「平均带宽」，两者会导出不同的最优分布。）

<span style="color:#2471a3;">**[练习 50.9]**</span> **[exercise]** ▷ Exercise 50.9.[3] Make a model of the situation where a data stream is broadcast to cars, and quantify the advantage that the digital fountain has over the carousel method.

（话题摘要：给「向汽车广播数据流」建模，量化 fountain 相对 carousel 的优势——关键量是「一辆车随机到达、随机进入隧道」时的**期望完成时间**。）

<span style="color:#2471a3;">**[练习 50.10]**</span> **[exercise]** Exercise 50.10.[2] Construct a simple example to illustrate the fact that the digital fountain decoder of section 50.2 is suboptimal – it sometimes gives up even though the information available is sufficient to decode the whole file. How does the cost of the optimal decoder compare?

（话题摘要：构造反例说明 §50.2 的 peeling 解码器**次优**——它有时在信息足够时仍然停机失败；再比较最优解码器（高斯消元）的代价。）

<span style="color:#2471a3;">**[练习 50.11]**</span> **[exercise]** ▷ Exercise 50.11.[2] If every transmitted packet were created by adding together source packets at random with probability 1/2 of each source packet's being included, show that the probability that K′ = K received packets suffice for the optimal decoder to be able to recover the K source packets is just a little below 1/2. [To put it another way, what is the probability that a random K × K matrix has full rank?] Show that if K′ = K + ∆ packets are received, the probability that they will not suffice for the optimal decoder is roughly 2^−∆.

（话题摘要：每个包用「各源包以概率 1/2 独立入选」生成，则 $K'=K$ 时最优解码器能恢复的概率**略低于** $1/2$（等价于随机 $K\times K$ 二进制矩阵满秩的概率）；收到 $K' = K+\Delta$ 个包时失败概率约 $2^{-\Delta}$。）

<span style="color:#1e8449;">**[译注]** 练习 50.11 那个 `just a little below 1/2` 是全章最容易被读轻的一句话，它的真值有闭式：$K\times K$ 随机二进制矩阵满秩的概率是

```math
P_{\mathrm{full}}(K) = \prod_{j=1}^{K}\left(1 - 2^{-j}\right),
```

第 $j$ 个因子来自「第 $j$ 列落在前 $j-1$ 列张成的子空间里」的概率 $2^{j-1}/2^{K}$... 更准确地说，$P = \prod_{i=0}^{K-1}(1-2^{i-K})$，两者同值。我实算：$K=1$ 时 $0.5$、$K=2$ 时 $0.375$、$K=3$ 时 $0.328125$、$K=100$ 时 $0.288788$，而极限 $\prod_{j\ge 1}(1-2^{-j}) = 0.288788$。**所以「略低于 1/2」只在 $K=1$ 成立；$K\to\infty$ 的真值是 $0.2888$，比 $1/2$ 低 42%**——考试里若照抄「just a little below 1/2」会答错量级。第二问的 $2^{-\Delta}$ 则精确得多：$K=100$、$\Delta = 1,2,3,5,10$ 时失败概率 $0.4224, 0.2299, 0.1199, 0.03093, 9.762\times 10^{-4}$，与 $2^{-\Delta} = 0.5, 0.25, 0.125, 0.03125, 9.766\times 10^{-4}$ 的比值是 $0.845, 0.920, 0.959, 0.990, 1.000$，**逐项趋近 1**，也就是说 $2^{-\Delta}$ 是欠估 15% 以内的紧近似。**消失测试**：如果没有这 $2^{-\Delta}$ 的指数尾巴，你就无法解释为什么 fountain 的实际 overhead 是「常数 $\times K$」而不是「$\ln K \times K$」——它说明「随机线性组合」本身就是个好码，代价只是每多要 1 bit 安全性就多收一整个包。**落点**：书 595 练习 50.11；练习 50.10（peeling 与最优解码器的差距）；练习 50.12（用 RU 方法做矩阵求逆，把最优解码器跑到可用的复杂度）；对照 §47.7 的 RU 快速编码。

这条练习与练习 50.10 合起来还定出了「peeling 与最优解码器」的**代价差**：peeling 是 $O(K\ln K)$（每条边一次 XOR，边数 $\sim K\ln K$），而最优解码器要对 $K'\times K$ 的矩阵做 Gaussian elimination，代价 $O(K^{3})$。于是「用 $2^{-\Delta}$ 的失败率换 $K^{3}$ 的代价」这件事只在 $K\lesssim 10^{2}$ 时划算——$K = 10^{4}$ 时 $K^{3} = 10^{12}$ 次位运算，而 peeling 只要 $10^{5}$ 次，**差七个数量级**。这正是练习 50.12 要用 RU 方法的动机：把 $K^{3}$ 压到 $N+g^{2}$，才能把「最优解码」的失败率优势拿回来。</span>

<span style="color:#2471a3;">**[练习 50.12]**</span> **[exercise]** ▷ Exercise 50.12.[4C] Implement an optimal digital fountain decoder that uses the method of Richardson and Urbanke (2001b) derived for fast encoding of sparse-graph codes (section 47.7) to handle the matrix inversion required for optimal decoding. Now that you have changed the decoder, you can reoptimize the degree distribution, using higher-weight packets. By how much can you reduce the overhead? Confirm the assertion that this approach makes digital fountain codes viable as erasure-correcting codes for all blocklengths, not just the large blocklengths for which LT codes are excellent.

（话题摘要：用 §47.7 的 RU 快速编码方法来处理最优解码所需的矩阵求逆；换了解码器之后可以用更高重量的包**重新优化**度数分布，问 overhead 能降多少，并验证「这让 fountain 码对**所有** blocklength 都可用」。）

<span style="color:#2471a3;">**[练习 50.13]**</span> **[exercise]** ▷ Exercise 50.13.[5] Digital fountain codes are excellent rateless codes for erasure channels. Make a rateless code for a channel that has both erasures and noise.

（话题摘要：为**同时有擦除与噪声**的信道造一个 rateless code——这是开放式的，提示方向是「把 fountain 的异或换成 sum–product 的软消息」。）

---

<!-- ===== p608 ===== -->

> 页眉自证：`596` + `50 — Digital Fountain Codes`。偶数书页 = 章号页眉。本页之后第 50 章结束（下一页书 597 是 `Part VII` 扉页）。

### 50.6 Summary of sparse-graph codes（稀疏图码总结）

一种为 noisy channel 设计纠错码的简单办法，最早由 Gallager（1962）开创，近来被重新发现并推广，通信理论因此被彻底改写。Gallager 的 low-density parity-check codes 及其现代近亲的**实用**性能，远好于这中间那些年里教科书里塞满的那些码。

对一条 noisy channel 来说，哪种 sparse-graph code 算「最好」，取决于所选的 rate 与 blocklength、允许的 encoding 与 decoding 复杂度，以及偶发的**未检出错误**（undetected errors）是否可以接受。low-density parity-check codes 最通用：几乎任何 rate 与 blocklength 都能容易地造出有竞争力的 low-density parity-check code，而且 low-density parity-check codes 实际上**从不**产生未检出错误。

对 erasure channel 这个特例，最好的 sparse-graph codes 是 digital fountain codes。

<span style="color:#1e8449;">**[译注]** 这一节只有两段，却给全书的「码的选型」定了一条判据，值得把它的**边界**说清楚，因为它常被误读成「fountain 比 LDPC 好」。两者的分工由**信道模型**决定，不由码本身决定：erasure channel 的输出是「符号或 `?`」，接收端**知道**哪一位丢了，所以消息可以只有两种（完全确定 / 完全不确定），解码塌缩成 peeling；noisy channel 的输出是「符号被改成了别的符号」，接收端**不知道**哪一位错了，消息必须是**软**的（对数似然比），靠 sum–product 的边缘化来「猜」。这就是为什么 §50.2 那句 `we can think of the decoding algorithm as the sum–product algorithm ... but all messages are either completely uncertain or completely certain` 不是比喻而是**特例的精确描述**。**量的方向感**：fountain 的 overhead 是 $5\%$（$K=10^{4}$，图 50.4），而 LDPC 在 $f = 0.11$ 的 BSC 上要跑到 $10^{-4}$ 的 BER 需离 Shannon 极限约 $0.3$ dB——一个是**擦除率维度的百分比**，一个是**信噪比维度的分贝**，两者不可换算。「LDPC 从不产生未检出错误」这句是指它的解码器**失败时会报错**（syndrome 非零），而不是「不会解错」；这一点对存储场景是硬要求（宁可报错也不要静默错），而 fountain 在擦除信道里根本不需要这条性质。**消失测试**：如果没有这条分工，你在擦除信道（如 IP 组播、P2P CDN 分片）上会用 LDPC 做软解码，然后发现「擦除位置已知」这份**免费的边信息**被丢掉，白白损失 $(1-f)$ 中被浪费的一部分，且解码复杂度从 $O(K\ln K)$ 涨到 $O(K\,\overline{d})$ 的软消息运算。**落点**：书 596 §50.6；第 47 章 §47.1（LDPC 与 sum–product）、§47.3（row/column update）；书 591 §50.2 的「两种消息」；练习 50.13（两者合一的开放问题）。</span>

### 50.7 Conclusion（结论）

通信问题的最好解法是：

**把一个简单的、伪随机的码，配上一个 message-passing 解码器。**

<span style="color:#2471a3;">**[注 · 这句结论的覆盖范围]**</span> 这句话在第 47 章（LDPC）、第 48 章（turbo）、第 49 章（RA）、第 50 章（fountain）各重复了一次，是全书第五部分（Part V, Channels）的收束。三要素逐一对应：**简单** = 每比特参与的约束数 $O(1)$、且约束本身是 XOR 或等价的软运算；**伪随机** = 用伪随机数决定「谁连谁」（随机性保证距离谱好、无结构的坏模式）；**message-passing** = 解码是局部的、$O(1)$ 次每边、总代价线性于边数。「简单」这一项是有代价的：它把最优解码（高斯消元 / MAP）降级为迭代近似，于是在短 blocklength 上落后（练习 50.10、50.12 就是这条）。**消失测试**：把「伪随机」换掉、改用代数结构化构造（如第 47 章的 difference-set cyclic code），你就必须在设计期知道 blocklength，失去 rateless 性；把「message-passing」换掉、改用 ML 解码，代价从 $O(K\ln K)$ 涨到 $2^{K}$ 量级。**落点**：书 596 §50.7；第 47 章 §47.1 结论、第 48 章 §48.4、第 49 章 §49.6；练习 50.13。

---

<!-- ===== p609 ===== -->

> 页眉自证：本页**既无页眉也无页脚页码**（fitz 只抽出两行）。这是 Part 扉页的标准版式——扉页不排页码。内容为 `Part VII` 与 `Appendices`，故本页是第七部分（附录）的扉页，不是任何章的续页。

## Part VII · Appendices（第七部分 · 附录）（书 p.597）

▽ 本页是纯扉页，原书只有两行：

> **Part VII**
> **Appendices**

**Part VII 的构成**（由本块及相邻块的实抽页眉确定）：附录 A `Notation`（书 598-600）、附录 B `Some Physics`（书 601-604）、附录 C `Some Mathematics`（书 605 起，超出本块页域）。全书正文共六部分（Part I–VI），Part VII 是唯一的附录部分。

<span style="color:#2471a3;">**[注 · 为什么附录要单独成 Part]**</span> 这不是排版习惯。MacKay 的正文（Part I–VI）刻意不含任何背景章节，凡「读者可能不熟、但正文要用」的东西——记号约定、Boltzmann 分布与相变、有限域与特征值——全部后置到附录。这个安排的判据是**可跳过性**：正文每处用到附录结论时都给了页码（例如附录 A 第一条就写 `(See Chapter 2, p.22.)`，正文 §50.3 用 $Z$ 时不需要附录），读者可以只沿着正文的引用链按需进入附录。**代价**：正文因此缺了一块自足的入口，第一次读的人会在第 1 章就被 $H_2$、$\Gamma$、$\delta_{mn}$ 三个记号挡住而没有索引。**落点**：附录 A 书 598-600（本块）、附录 B 书 601-604（本块）、附录 C 书 605 起；正文中 §4.x 的 typicality 依赖附录 B 的相变讨论。

---

<!-- ===== p610 ===== -->

> 页眉自证：本页无页眉（fitz 只抽出内容与页脚 `598`），首两行是 `A` 与 `Notation`——**附录首页体例**（同章首页：编号 + 题名分两行）。故本页是附录 A 首页。

## 附录 A · Notation（记号）（书 p.598）

$P(A \mid B, C)$ 是什么意思？$P(A \mid B, C)$ 读作「在 $B$ 为真且 $C$ 为真的条件下 $A$ 为真的概率」，或者更简短地读作「给定 $B$ 和 $C$ 时 $A$ 的概率」。（见第 2 章，p.22。）

`log` 与 `ln` 是什么意思？在本书中，$\log x$ 表示以 2 为底的对数 $\log_{2} x$；$\ln x$ 表示自然对数 $\log_{\mathrm{e}} x$。

$\hat{s}$ 是什么意思？通常，变量上方的「帽子」表示一个猜测或 estimator（估计量）。所以 $\hat{s}$ 是对 $s$ 之值的一个猜测。

**积分**。$\int f(u)\,\mathrm{d}u$ 与 $\int \mathrm{d}u\,f(u)$ 没有区别。两种写法里被积函数都是 $f(u)$。

$\prod_{n=1}^{N}$ 是什么意思？这像求和 $\sum_{n=1}^{N}$，但它表示的是**乘积**。它读作「$n$ 从 1 到 $N$ 的乘积」。举例说，

```math
\prod_{n=1}^{N} n = 1\times 2\times 3\times\cdots\times N = N! = \exp\left[\sum_{n=1}^{N}\ln n\right].
```

（式 (A.1)）

我喜欢让求和或求积里那个自由变量的名字（这里是 $n$）取求和范围的**小写版**。所以 $n$ 通常跑 $1$ 到 $N$，$m$ 通常跑 $1$ 到 $M$。这是我从 Yaser Abu-Mostafa 那里学来的习惯，我认为它让公式更容易理解。

$\binom{N}{n}$ 是什么意思？它读作「$N$ 选 $n$」，表示从大小为 $N$ 的集合中选出 $n$ 个对象的**无序**子集的方案数。

```math
\binom{N}{n} = \frac{N!}{(N-n)!\,n!} .
```

（式 (A.2)）

这个函数称为 combination function（组合函数）。

$\Gamma(x)$ 是什么？gamma function（伽马函数）定义为 $\Gamma(x) \equiv \int_{0}^{\infty}\mathrm{d}u\;u^{x-1}\mathrm{e}^{-u}$，对 $x > 0$。伽马函数是阶乘函数向实数自变量的延拓。一般地 $\Gamma(x+1) = x\Gamma(x)$；对整数自变量，$\Gamma(x+1) = x!$。digamma function（双伽马函数）定义为 $\Psi(x) \equiv \frac{\mathrm{d}}{\mathrm{d}x}\ln\Gamma(x)$。

对大 $x$（实用上 $0.1 \le x \le \infty$），

```math
\ln\Gamma(x) \simeq \left(x - \tfrac{1}{2}\right)\ln x - x + \tfrac{1}{2}\ln 2\pi + O(1/x);
```

（式 (A.3)）

<span style="color:#1e8449;">**[译注]** 这一页最值得抠的是 (A.3) 那个奇怪的范围 `0.1 ≤ x ≤ ∞`，以及它与本页 (A.2) 的**协同**——因为这两条合起来才是「信息论里几乎所有组合数估计」的来源。(A.3) 是 Stirling 级数的对数形式，主项 $\left(x-\frac{1}{2}\right)\ln x - x + \frac{1}{2}\ln 2\pi$ 在 $x=1$ 处给 $-1 + \frac{1}{2}\ln 2\pi = 0.0811$ 而真值 $\ln\Gamma(1) = 0$，误差 $0.081$——这就是为什么原文写 `for practical purposes` 时要保留 $O(1/x)$ 这一项：它已经含在展开里了，$0.1$ 那么小的 $x$ 也敢用，是因为误差 $O(1/x)$ 在 $x\ge 0.1$ 时不到 $0.1$ nat。**真正有用的是把它代进 (A.2)**：$\ln\binom{N}{n} = \ln\Gamma(N+1) - \ln\Gamma(n+1) - \ln\Gamma(N-n+1)$，令 $N\to\infty$、$n = pN$，三项的 $\ln x$ 主项相消后剩下的正是 $N H_{2}(p)$——即**二项熵**。所以 (A.2)(A.3) 不是「记号的补课」，而是第 1 章 $H_{2}$ 与第 4 章 typical set 的解析支柱。**消失测试**：如果没有 (A.3) 的 $\left(x-\frac{1}{2}\right)$ 那个修正项，你在 $N=100$、$p=0.11$ 处估 $\ln\binom{100}{11}$ 会系统性偏大 $O(\ln N)$ 量级（约 2.3 nat，即 3.3 bit），足以让「$\binom{N}{n}\approx 2^{NH(p)}$」这个近似在 $N\lesssim 10^{3}$ 时不可用——而 coding theorem 的 converse 恰恰在有限 $N$ 上要用它。**落点**：书 598 (A.3)；书 599 (A.4)（小 $x$ 支）；第 1 章 p.5（$H_{2}$ 的定义）、第 4 章 typical set 的 $2^{NH}$ 计数；书 598 (A.2) 的 $\log_{2}$ 与 $\ln$ 混用（$\ln\binom{N}{n}$ 换成 bit 要除 $\ln 2$）。

补一个可查的数值：$x=100$ 时 $\ln\Gamma(100) = 359.134$，而 (A.3) 右端给 $99.5\ln 100 - 100 + 0.919 = 458.20 - 100 + 0.919 = 359.12$，误差 $0.014$；$x=10$ 时误差约 $0.0083$。可见 $O(1/x)$ 那一项在 $x\ge 10$ 时已到千分位，$0.1\le x$ 的宽范围正是这么来的。</span>

---

<!-- ===== p611 ===== -->

> 页眉自证：`A — Notation` + `599`。附录页眉用「字母 — 题名」（与章页眉 `章号 — 章题` 同构），故本页是附录 A 的**续页**。

而对小 $x$（实用上 $0 \le x \le 0.5$）：

```math
\ln\Gamma(x) \simeq \ln\frac{1}{x} - \gamma_{\mathrm{e}}x + O(x^{2}),
```

（式 (A.4)）

其中 $\gamma_{\mathrm{e}}$ 是 Euler 常数。

$H_{2}^{-1}(1 - R/C)$ 是什么意思？正如 $\sin^{-1}(s)$ 表示 $s = \sin(x)$ 的反函数，$H_{2}^{-1}(h)$ 表示 $h = H_{2}(x)$ 的反函数。当人们用 $\sin^{2} x$ 表示 $(\sin x)^{2}$ 时会有潜在混淆——因为那样我们就会指望 $\sin^{-1} s$ 表示 $1/\sin(s)$；因此我喜欢避免使用 $\sin^{2}x$ 这个记号。

<span style="color:#1e8449;">**[译注]** 这一段埋着一个比记号争论更实际的问题：$H_{2}^{-1}$ **不是全局单值的**，用之前必须先钉死分支。$H_{2}(x) = -x\log x - (1-x)\log(1-x)$ 满足 $H_{2}(x) = H_{2}(1-x)$，所以它在 $[0,1]$ 上是**双射的两半**，在 $x=1/2$ 处取最大值 1。书里写 $H_{2}^{-1}(1-R/C)$ 是在 channel coding theorem 的语境下调用的：$1-R/C$ 是「允许的误码率上界」之外的余量，而编码定理的**构造性**一半给的 $R < C$ 要求 $p_{\mathrm{e}}\to 0$，**converse** 一半给的是 $p_{\mathrm{e}} \ge H_{2}^{-1}(1 - R/C)$——这里必须取 $[0,1/2]$ 那支，因为误码率当然小于 $1/2$。取错分支（取 $[1/2,1]$ 那支）会得到「误码率至少 0.89」这种荒谬结论，而表达式本身完全合法。**数值自查**：$R = C/2$ 时 $H_{2}^{-1}(0.5)$ 在 $[0,1/2]$ 上是 $x = 0.11$（因为 $H_{2}(0.11) = 0.5000$，我实算），而另一支给 $0.89$；两者和为 1。**消失测试**：如果没有这条分支纪律，rate-1/2 的 BSC 极限 $f = 0.1100278644$ 就无法从 $H_{2}(f) = 1 - R = 0.5$ 解出来，你会得到两个解并随机取一个，一半的推导直接作废。**落点**：书 599 本段；第 10 章 BSC 的 converse（$H_{2}^{-1}$ 首次出现处）；第 47 章 §47.1 的 rate-1/2 极限 $f = 0.1100278644$ 与 $H_{2}(0.11) = 0.5$（本块复算附录可复核）。

再补一个数量级：$H_{2}^{-1}$ 在 $h$ 接近 $1$ 时**病态**——$H_{2}(1/2-\epsilon) \approx 1 - 2\epsilon^{2}/\ln 2$，故 $h = 1-\eta$ 对应 $\epsilon\approx\sqrt{\eta\ln 2/2}$。$R$ 只差 $1\%$ 的容量时 $\eta = 0.01$、$\epsilon = 0.059$；$R$ 差 $0.01\%$ 时 $\epsilon = 0.0059$——**误差按 $\sqrt{\eta}$ 缩小，所以「逼近容量」这件事在误码率上是平方级变难**。</span>

$f'(x)$ 是什么意思？答案取决于上下文。通常，「撇号」用来表示微分：

```math
f'(x) \equiv \frac{\mathrm{d}}{\mathrm{d}x}f(x);
```

（式 (A.5)）

类似地，一个点表示对时间 $t$ 求导：

```math
\dot{x} \equiv \frac{\mathrm{d}}{\mathrm{d}t}x .
```

（式 (A.6)）

然而，撇号也是一个有用的指示符，表示「另一个变量」，比如「某个变量的一个新取值」。所以举例说，$x'$ 可能表示「$x$ 的新值」。另外，如果有两个整数都跑 $1$ 到 $N$，我常常把这两个整数命名为 $n$ 与 $n'$。

所以我的规则是：**如果撇号出现在一个本可以是函数的表达式里**，比如 $f'(x)$ 或 $h'(y)$，那么它表示微分；否则它指示「另一个变量」。

**error function（误差函数）** 是什么？这个函数的定义各家不同。我把它定义为标准正态分布（方差 = 1）的累积概率：

```math
\Phi(z) \equiv \int_{-\infty}^{z}\exp(-z^{2}/2)/\sqrt{2\pi}\;\mathrm{d}z .
```

（式 (A.7)）

<span style="color:#1e8449;">**[译注]** (A.7) 有两个必须点破的地方，都属于「照抄会出错」的类型。**第一，它把哑变量与被积变量写成了同一个 $z$**——左边的 $z$ 是积分上限（自由变量），右边的 $z$ 是积分变量（被积变量），严格写法应是 $\int_{-\infty}^{z}\exp(-u^{2}/2)/\sqrt{2\pi}\,\mathrm{d}u$。这在数学上是记号滥用，但书里这么写是有意的（与 (A.1) 那段「让自由变量与范围同名」的习惯一致），读的时候把右边的 $z$ 当成 $u$ 即可；若真的按字面理解，会得出「$\Phi(z)$ 与 $z$ 无关」的荒谬结论。**第二，它叫 `error function` 但不是数学库里的 `erf`**：标准定义 $\mathrm{erf}(z) = \frac{2}{\sqrt{\pi}}\int_{0}^{z}\mathrm{e}^{-t^{2}}\mathrm{d}t$，与这里的关系是 $\Phi(z) = \frac{1}{2}\left[1 + \mathrm{erf}(z/\sqrt{2})\right]$；差的因子 $\sqrt{2}$ 在信噪比换算里正好是 $3$ dB，在 dB 坐标上就是整条曲线平移 3 dB。**数值自查**：$\Phi(0) = 1/2$、$\Phi(1) = 0.8413$、$\Phi(1.2816) = 0.9$。**消失测试**：如果不知道这个 $\sqrt{2}$ 的差，你会在 BPSK 的 BER 公式 $P_{\mathrm{b}} = \Phi(-\sqrt{2E_{\mathrm{b}}/N_{0}})$ 里把 $\sqrt{2}$ 丢掉或多乘一次，代价是 1.5 dB 或 3 dB 的 SNR 偏差——量级与本块上游那个「漏掉 $2R$ 会系统性偏 1.76 dB」的坑同级。**落点**：书 599 (A.7)；第 1 章高斯分布、第 11 章（判决与 $Q$ 函数）；书 584 图 49.3 的 $(x/\sigma, E_{\mathrm{b}}/N_{0})$ 换算（同一类 $\sqrt{2}$ 陷阱）。</span>

$\mathbb{E}(r)$ 是什么意思？$\mathbb{E}[r]$ 读作「$r$ 的期望值」或「$r$ 的期望」，它是 $r$ 的均值。表示「期望值」的另一个符号是那一对尖括号 $\langle r\rangle$。

$|x|$ 是什么意思？竖线 `|·|` 有两种含义。如果 $A$ 是一个集合，那么 $|A|$ 表示该集合里元素的个数；如果 $x$ 是一个数，那么 $|x|$ 是 $x$ 的绝对值。

$[A|P]$ 是什么意思？这里 $A$ 与 $P$ 是行数相同的两个矩阵。$[A|P]$ 表示把 $A$ 放在 $P$ 旁边所得到的**双倍宽**矩阵。用这根竖线是为了避免与乘积 $AP$ 混淆。

$x^{\mathrm{T}}$ 是什么意思？上标 T 读作「转置」。转置一个行向量把它变成列向量：

```math
(1,2,3)^{\mathrm{T}} = \begin{bmatrix} 1 \\ 2 \\ 3 \end{bmatrix},
```

（式 (A.8)）

反之亦然。〔通常我的向量（用粗体 $\mathbf{x}$ 表示）都是列向量。〕

类似地，矩阵可以转置。如果 $M_{ij}$ 是矩阵 $M$ 第 $i$ 行第 $j$ 列的元素，而 $N = M^{\mathrm{T}}$，那么 $N_{ji} = M_{ij}$。

---

<!-- ===== p612 ===== -->

> 页眉自证：`600` + `A — Notation`。偶数书页 = 「页 + 字母 — 题名」，故本页是附录 A 的续页，且是**附录 A 的最后一页**（下一页书 601 是附录 B 首页）。

$\operatorname{Trace} M$ 与 $\det M$ 是什么？矩阵的 trace（迹）是对角元素之和：

```math
\operatorname{Trace} M = \sum_{i} M_{ii} .
```

（式 (A.9)）

矩阵的行列式记作 $\det M$。

$\delta_{mn}$ 是什么意思？$\delta$ 矩阵就是单位矩阵（identity matrix）。

```math
\delta_{mn} =
\begin{cases}
1 & \text{if } m = n \\
0 & \text{if } m \neq n .
\end{cases}
```

单位矩阵的另一个名字是 $I$ 或 $\mathbf{1}$。有时我给这个符号加一个下标——$\mathbf{1}_{K}$——用来指示矩阵的大小（$K\times K$）。

$\delta(x)$ 是什么意思？delta function（$\delta$ 函数）具有性质

```math
\int \mathrm{d}x\;f(x)\delta(x) = f(0).
```

（式 (A.10)）

$\delta(S)$ 另一种可能的含义是真值函数，即 $S$ 为真时取 1；但我为那个东西采用了**另一种**记号。毕竟符号 $\delta$ 已经够忙了：除了上面提到的两种角色，它还要充当一个小实数 $\delta$，以及一个增量算子（如 $\delta x$）！

$[\![S]\!]$ 是什么意思？$[\![S]\!]$ 是真值函数，$S$ 为真时取 1、否则取 0。举例说，集合 $T = \{-2,1,3\}$ 中正数的个数可以写成

```math
\sum_{x\in T} [\![x > 0]\!] .
```

（式 (A.11)）

`:=` 与 `=` 有什么区别？在算法中，$x := y$ 表示变量 $x$ 通过把 $y$ 的值赋给它而被**更新**。相反，$x = y$ 是一个**命题**，一个声称 $x$ 等于 $y$ 的陈述。

关于概率分布的进一步定义与记号，见第 23 章与第 29 章。

<span style="color:#1e8449;">**[译注]** 这一页把 $\delta$ 的四种身份并排列了出来，而这条「记号过载」在**信息论里是真会算错**的：同一个 $\delta$ 在本章（书 592 的 (50.3)–(50.5)）表示失败概率上界 $10^{-2}$ 量级的小实数，在 (A.9) 里是 Kronecker $\delta_{mn}$（取值 0/1），在 (A.10) 里是 Dirac $\delta(x)$（**广义函数**，量纲是 $x$ 的倒数），在 (A.11) 的语境里差点又变成真值函数。四者的量纲与运算规则完全不同：Kronecker 只能被求和（$\sum_n\delta_{mn}a_n = a_m$），Dirac 只能在积分号下出现（换元时还要乘 Jacobian），小实数 $\delta$ 参与的是算术不等式。**量的方向感**：把 Dirac 当成 Kronecker 处理（即「$\delta(0)=1$」）会让 $\int f(x)\delta(x)\mathrm{d}x$ 变成 $f(0)\times$（零测度的点）$=0$，整条连续信道的微分熵公式（$h(Y) = h(X) + \mathbb{E}\ln|J|$）都塌掉；反过来把 Kronecker 当成 Dirac，会让 $\sum_n \delta_{mn}$ 这种有限和发散。**消失测试**：如果没有真值函数 $[\![S]\!]$ 这个记号，本书第 2 章「概率 = 期望的指示函数」这条统一定义就无法写成一行，所有 $H(X) = \mathbb{E}\log\frac{1}{P(x)}$ 的推导都得分成有限情形重述一遍。**落点**：书 600 本页四段；第 2 章（$[\![S]\!]$ 用于 $P(x)=\mathbb{E}[\![x=X]\!]$）；书 592 (50.3) 与 (50.5) 的 $\delta$（同一个字母，第三种身份）；第 23/29 章（概率分布的进一步记号）。</span>

---

<!-- ===== p613 ===== -->

> 页眉自证：本页**无页眉**，首两行是 `B` 与 `Some Physics`，页脚 `601`——**附录首页体例**（编号 + 题名分两行）。故本页是附录 B 首页，不是附录 A 的续页。

## 附录 B · Some Physics（一些物理）（书 p.601）

### B.1 About phase transitions（关于相变）

一个状态为 $x$、与温度为 $T = 1/\beta$ 的热浴接触的系统，其概率分布是

```math
P(x \mid \beta) = \frac{1}{Z(\beta)}\exp\left(-\beta E(x)\right).
```

（式 (B.1)）

partition function（配分函数）是

```math
Z(\beta) = \sum_{x}\exp\left(-\beta E(x)\right).
```

（式 (B.2)）

逆温度 $\beta$ 可以被解释为「在熵与能量之间定义的一个**汇率**」。$1/\beta$ 是「必须喂给热浴、以使其熵增加一个 nat 的那个能量」。

<span style="color:#2471a3;">**[定义 · partition function 与自由能]**</span> 由 (B.1)(B.2)，$\ln Z(\beta)$ 是负的**自由能**（乘 $\beta$）：$\ln Z = \beta(F_{\mathrm{free}})$ 的符号约定各处不同，本书只用 $\ln Z$ 本身。两个导数承担全部物理：$\frac{\partial}{\partial\beta}\ln Z = -\mathbb{E}[E]$（能量均值），$\frac{\partial^{2}}{\partial\beta^{2}}\ln Z = \operatorname{var}(E)$（能量方差）。

通常系统还会受到别的参数影响，比如它所在盒子的体积 $V$；此时 $Z$ 也是 $V$ 的函数，$Z(\beta,V)$。

对任何**状态数有限**的系统，$Z(\beta)$ 显然是 $\beta$ 的连续函数，因为它不过是若干指数函数之和。此外，$Z(\beta)$ 对 $\beta$ 的**所有**导数也都连续。

然而，相变这件事的全部要点恰恰在这里：**相变对应于这样一些 $\beta$ 与 $V$ 的取值（称为 critical points，临界点），在这些点上 $Z$ 的导数出现不连续或发散。**

由此我们立刻可以推出：

**只有具有无穷多个状态的系统才能显示相变。**

<span style="color:#1e8449;">**[译注]** 这个推论是附录 B 唯一一条「一句话定理」，而它的证明短到能写在一行里，值得写出来，因为它解释了本书为什么在第 4 章之后要谈物理：$Z(\beta) = \sum_{x}\mathrm{e}^{-\beta E(x)}$ 是**有限个** $\mathrm{e}^{-\beta E(x)}$ 的和，每一项都是 $\beta$ 的整函数（entire），而整函数的有限和仍是整函数；整函数在**任何**点都无穷可微，导数处处连续、处处有限。所以有限状态系统**不可能**有相变的唯一含义就是「不可能有导数发散/不连续」。要看相变，必须让求和变成无穷级数，且让那个级数在某处**停住收敛**——这才是「$N\to\infty$ 极限」的真实作用。**量的方向感**：真实系统的 $N$ 可以到 $10^{23}$，此时 $\ln Z$ 的导数在 $\beta_{\mathrm{c}}$ 附近的变化发生在宽度 $\Delta\beta/\beta_{\mathrm{c}} \sim N^{-1/2}$ 的窗口内（因为方差峰宽 $\propto 1/\sqrt{N}$，下一节 (B.12) 的 $N^{2}\epsilon^{2}/4$ 峰高对应峰宽 $\sim 1/N$，而标准差的相对起伏是 $1/\sqrt{N}$）——对 $N=10^{23}$ 这就是 $10^{-11.5}$，实验上分辨不出，于是「相变」在有限系统里表现为**极陡但光滑**的过渡。**消失测试**：如果不知道「有限状态必无相变」，你会去为 $N=10^{3}$ 的 Ising 模型找精确的临界指数，得到的是伪临界点（pseudo-critical point）随 $N$ 漂移的一串值，然后误以为临界指数依赖于 $N$。**落点**：书 601 (B.1)(B.2)；书 602 的「$N$ 个独立系统不产生相变」与 (B.3)(B.4)；第 4 章 typicality（附录 B 的动机）；统计力学教材的 Lee–Yang 定理（相变的解析结构）。</span>

常常我们还会带上一个描述系统大小的参数 $N$。相变可以在 $N\to\infty$ 的极限里出现。真实系统的 $N$ 也许像 $10^{23}$ 那样。

如果我们只是把 $N$ 个**独立**系统（其配分函数为 $Z^{(1)}(\beta)$）拼在一起来把系统做「大」，那么不会发生任何有趣的事。$N$ 个独立全同系统的配分函数就是

```math
Z^{(N)}(\beta) = \left[Z^{(1)}(\beta)\right]^{N}.
```

（式 (B.3)）

现在，尽管这个函数 $Z^{(N)}(\beta)$ 可以是 $\beta$ 的一个**变化极快**的函数，那也并不意味着它在显示相变。看待配分函数的自然方式是在**对数**里看：

```math
\ln Z^{(N)}(\beta) = N\ln Z^{(1)}(\beta).
```

（式 (B.4)）

---

<!-- ===== p614 ===== -->

> 页眉自证：`602` + `B — Some Physics`。偶数书页 = 「页 + 字母 — 题名」，故本页是 §B.1 的**续页**。

把原系统复制 $N$ 遍，只是把系统的所有性质（比如能量与热容）按因子 $N$ **线性放大**。所以，如果原系统没有显示相变，那么放大后的系统同样不会有。

**只有具有长程关联（long-range correlations）的系统才能显示相变。**

长程关联并不需要有长程的**能量耦合**；举例说，一块磁体只有短程耦合（相邻自旋之间），但这些已经足以造出长程**序（order）**。

**导数发散的那些点为什么有趣？**

$\ln Z$ 的各阶导数描述系统的各种性质：热容（那是二阶导数），以及能量的涨落。如果 $\ln Z$ 的二阶导数在某个温度 $1/\beta$ 处发散，那么该系统在该处的热容就发散——这意味着它可以在**不改变温度**的情况下吸收或释放能量（想想冰水混合物里冰在融化）；当系统在该温度下处于平衡时，它的能量涨落得非常大，与通常的**大数律**行为形成对照：后者中能量只变化 $\sqrt{N}$ 分之一的量级。

**一个能显示相变的玩具系统**

设想 $N$ 个耦合自旋的集合，它们的能量作为其状态 $x\in\{0,1\}^{N}$ 的函数如下：

```math
E(x) =
\begin{cases}
-N\epsilon & x = (0,0,0,\dots,0) \\
0 & \text{otherwise}.
\end{cases}
```

（式 (B.5)）

这个能量函数描述了一个所有自旋都沿「零方向」对齐的基态；该态下每个自旋的能量是 $-\epsilon$。只要**任何一个**自旋改态，能量就是零。这个模型像是一种极端版本的磁性相互作用——它鼓励成对的自旋对齐。

我们可以把它与一个寻常的、由 $N$ 个**独立**自旋组成的系统对照，后者的能量是：

```math
E_{0}(x) = \epsilon\sum_{n}(2x_{n} - 1).
```

（式 (B.6)）

与第一个系统一样，独立自旋系统也有唯一一个基态 $(0,0,0,\dots,0)$，能量为 $-N\epsilon$；而且它有大约 $2^{N}$ 个能量非常接近零的状态。所以，在**低温**与**高温**性质上，独立自旋系统与耦合自旋系统**几乎完全相同**。

耦合自旋系统的配分函数是

```math
Z(\beta) = \mathrm{e}^{\beta N\epsilon} + 2^{N} - 1 .
```

（式 (B.7)）

函数

```math
\ln Z(\beta) = \ln\left(\mathrm{e}^{\beta N\epsilon} + 2^{N} - 1\right)
```

（式 (B.8)）

在图 B.1a 中画出，连同它在低温下的行为

```math
\ln Z(\beta) \simeq N\beta\epsilon, \qquad \beta\to\infty,
```

（式 (B.9)）

以及它在高温下的行为

```math
\ln Z(\beta) \simeq N\ln 2, \qquad \beta\to 0 .
```

（式 (B.10)）

<span style="color:#1e8449;">**[译注]** (B.5)(B.6) 这对能量的「几乎相同」是全篇最精妙的构造，它的机制值得算一遍，因为它是「相变不在能量谱里、而在**熵**里」的精确演示。两者都是两能级谱：基态 $-N\epsilon$（重数 1）、激发态 $0$（重数 $2^{N}-1$）。差别只在**同一个能量值上的状态数**——耦合系统把 $2^{N}-1$ 个态全塞在 $0$ 这一个能量上（巨大简并），独立系统则把 $2^{N}$ 个态**摊开**在能量 $-N\epsilon, -(N-2)\epsilon, \dots, N\epsilon$ 上（二项分布，宽 $\sqrt{N}$）。于是配分函数差别巨大：耦合系统是**两项之和** (B.7)，独立系统是**二项式定理**给出的 $(2\cosh\beta\epsilon)^{N}$。两项之和的 $\ln$ 只有在两项**可比**时才弯（$\mathrm{e}^{\beta N\epsilon}\sim 2^{N}$），那个「弯」是一个宽度 $\sim 1/N$ 的**拐角**，$N\to\infty$ 时拐角变成折点——那就是相变。而 $(2\cosh\beta\epsilon)^{N}$ 的 $\ln$ 是 $N\ln(2\cosh\beta\epsilon)$，对任何 $N$ 都光滑。**量的方向感**：$N=24$、$\epsilon=1$ 时耦合系统的能量方差峰值是 $144$（下一节 (B.12) 的 $N^{2}/4$，我实算 $144.0000$），而独立系统在全温区最大只有 $N\epsilon^{2} = 24$——**差 6 倍**，且前者是**峰**、后者是**单调饱和**。**消失测试**：如果没有「同一能量值上的简并」这个自由度，两个系统的配分函数就同构，你就无法解释为什么「能量谱相同」的两种物质一种会相变另一种不会——这直接否掉了「相变就是能量变得很负」这个直觉。**落点**：书 602 (B.5)–(B.10)；书 603 图 B.1/B.2 的对照与 (B.11)(B.12)；第 4 章 typicality（相变点处 typicality 失效，见书 604）。</span>

---

<!-- ===== p615 ===== -->

> 页眉自证：`B.1: About phase transitions` + `603`。奇数书页 = 节号页眉，节号与 §B.1 吻合，故本页是 §B.1 的续页。本页主要是图 B.1 与图 B.2 两组图注。

（图 B.1 的 token 骨架：三个面板 (a)(b)(c)，纵轴标 `log Z` 与 `var(E)`，横轴标 `beta`，渐近线标 `N beta epsilon` 与 `N log (2)`，`var(E)` 面板标 `N=24` 与 `N=8`。）

[Figure B.1：(a) 一个对大 $N$ 会显示相变的玩具系统的配分函数；(b) 同样内容，$N$ 更大；(c) 两个系统尺寸下能量方差作为 $\beta$ 的函数]

图注原文照译：（a）一个对大 $N$ 会显示相变的玩具系统的配分函数。箭头标出点 $\beta_{\mathrm{c}} = \log 2/\epsilon$。（b）同样内容，但 $N$ 更大。（c）系统的能量方差作为 $\beta$ 的函数，给出两个系统尺寸。随着 $N$ 增大，方差在临界点 $\beta_{\mathrm{c}}$ 处有一个越来越尖的峰。与图 B.2 对照。

（图 B.2 的 token 骨架：两个面板 (a)(b)，纵轴同图 B.1，标 `N beta epsilon`、`N log (2)`、`var(E) N=24`、`var(E) N=8`。）

[Figure B.2：$N$ 个独立自旋所成系统的配分函数 (a) 与能量方差 (b)]

图注原文照译：一个由 $N$ 个独立自旋组成的系统的配分函数（a）与能量方差（b）。配分函数从一个渐近线平缓地变到另一条，与 $N$ 多大无关；能量方差**没有**峰。涨落在高温（小 $\beta$）时最大，并随系统尺寸 $N$ **线性**增长。

箭头标出点

```math
\beta = \frac{\ln 2}{\epsilon}
```

（式 (B.11)）

这两条渐近线在此相交。在 $N\to\infty$ 的极限下，$\ln Z(\beta)$ 的图像在这点上弯得越来越尖（图 B.1b）。

$\ln Z$ 的二阶导数描述系统的能量方差，它在 $\beta = \ln 2/\epsilon$ 处的峰值大致等于

```math
\frac{N^{2}\epsilon^{2}}{4},
```

（式 (B.12)）

这对应于系统有一半时间待在基态、一半时间待在其余状态。

于是，在这个临界点上，该系统的热容正比于 $N^{2}$；每个自旋的热容正比于 $N$，对无限 $N$ 而言就是无穷大——这与远离相变的系统的行为形成对照，后者的每原子热容是一个**有限**数。

作为对比，图 B.2 给出寻常的独立自旋系统的配分函数与能量方差。

<span style="color:#1e8449;">**[译注]** (B.11)(B.12) 是附录 B 唯一两处可用闭式核对的地方，而核完之后会发现那个 $N^{2}\epsilon^{2}/4$ **不是近似而几乎是精确的**——这一点值得讲清。由 (B.7) 记 $u = \beta N\epsilon$、$A = 2^{N}-1$，令 $p = \mathrm{e}^{u}/(\mathrm{e}^{u}+A)$（= 处基态的概率）。因为能量只有两个取值（$-N\epsilon$ 与 $0$），$\operatorname{var}(E) = (N\epsilon)^{2}p(1-p)$ **恒等**成立，无需任何近似；再由 (B.8) 直接求导也得到同一式 $\frac{\partial^{2}}{\partial\beta^{2}}\ln Z = N^{2}\epsilon^{2}p(1-p)$。于是：

- 峰在 $p = 1/2$，即 $\mathrm{e}^{u} = A = 2^{N}-1$，取对数得 $u = \ln(2^{N}-1) \approx N\ln 2$，故 $\beta_{\mathrm{c}} = \ln 2/\epsilon$（(B.11)），与 $N$ 无关；
- 峰值 $= N^{2}\epsilon^{2}/4$（(B.12)），我实算 $N=24$ 得 $144.0000$、$N=8$ 得 $15.9999$，与 $N^{2}/4$ 逐位吻合。

**量的方向感**：峰值 $\propto N^{2}$ 而独立系统的最大值 $\propto N$，所以「峰高/本底」随 $N$ **线性**增长——这正是「相变能被实验看到」的判据：$N=10^{23}$ 时信噪比是 $10^{22}$ 量级。**消失测试**：如果把 (B.12) 错记成 $N\epsilon^{2}/4$（把独立系统的量级套上来），你会预测临界点处的热容与普通系统同阶，于是认为「相变在数值上无法与普通涨落区分」——这会把整个第 4 章 typicality 的失效论证悬空，因为那个论证要的正是「偏离大数律 $N$ 倍」。**落点**：书 603 (B.11)(B.12) 与图 B.1/B.2 图注；书 602 (B.7)(B.8)；书 604 的 typicality 失效一段（$1/2^{N+1}$）。

热容那一句也顺手核一下：热容是 $C = \beta^{2}\frac{\partial^{2}}{\partial\beta^{2}}\ln Z$（这里用 $k_{\mathrm{B}}=1$ 的单位），故 $C$ 的峰也是 $N^{2}\epsilon^{2}/4$ 量级，但**每自旋**的热容是 $C/N \propto N$，$N = 10^{23}$ 时是 $10^{22}$ 量级——而任何远离相变的固体每原子热容是 $O(1)$（Dulong–Petit 的 $3k_{\mathrm{B}}$）。这就是原文 `capacity per atom is a finite number` 那句的定量含义：相变的实验签名不是「热容大」，而是「热容随样品尺寸**线性发散**」——把同一种材料做成 1 mm 与 1 cm 的样品，只有后者会在 $T_{\mathrm{c}}$ 处显示出尖峰。</span>

**更一般地**

相变可以被分类为「一阶（first-order）」相变与「连续（continuous）」相变。在一阶相变中，有一个……

---

<!-- ===== p616 ===== -->

> 页眉自证：`604` + `B — Some Physics`。偶数书页 = 「页 + 字母 — 题名」，故本页是 §B.1 的续页，也是**附录 B 的最后一页**（下一页书 605 是附录 C 首页）。

……或多个 order-parameter（序参量）的不连续变化；在连续相变中，所有 order-parameter 都连续变化。〔什么是 order-parameter？—— 它是系统状态的一个**标量函数**；或者，说得精确些，是这样一个函数的期望。〕

在临界点附近，第 4 章定义的那个 **typicality（典型性）** 概念**不成立**。举例说，我们的玩具系统在它的临界点上有 50% 的机会处于能量为 $-N\epsilon$ 的状态，而大致有 $1/2^{N+1}$ 的机会处于其余那些能量为零的状态中的**每一个**。因此，在这个点上，「$\ln 1/P(x)$ 极可能接近系统的熵」这句话并不成立——这与一个由 $N$ 个 i.i.d. 成分组成的系统不同。

记住：information content（信息量）$\ln 1/P(x)$ 与能量是**紧密相关**的。如果 typicality 成立，那么系统的能量涨落可以忽略；反之亦然。

<span style="color:#1e8449;">**[译注]** 这段是附录 B 的**落点**，也是它与正文第 4 章的接口，值得把数算到能被反驳的程度。typicality 说的是「$\ln 1/P(x)\approx H$ 对几乎所有 $x$ 成立」，即随机变量 $\ln 1/P(X)$ 集中在其均值附近。临界点上这个集中**恰好崩掉**：能量只有两个值，$-N\epsilon$（概率 $1/2$）与 $0$（总概率 $1/2$，摊到 $2^{N}-1$ 个态上，每个约 $1/2^{N+1}$）。于是信息量 $\ln 1/P$ 也**只有两个量级**：基态态是 $\ln 2$（1 bit），其余态每个是 $(N+1)\ln 2$。均值 $\mathbb{E}\ln 1/P = \frac{1}{2}\ln 2 + \frac{1}{2}(N+1)\ln 2 \approx \frac{N}{2}\ln 2$，而**典型值**（概率质量所在）是 $N\ln 2$（因为 $1-2^{-N}$ 的质量都在那一大堆零能量态上）——两者差**因子 2**，这就是「typicality 失效」的定量含义。对照正常系统（$N$ 个 i.i.d.），$\ln 1/P$ 的标准差是 $O(\sqrt{N})$，相对起伏 $O(1/\sqrt{N})$，$N=10^{23}$ 时是 $10^{-11.5}$。**消失测试**：如果不知道临界点处 typicality 失效，你会把第 4 章「$H = \mathbb{E}\ln 1/P$ 且几乎所有样本都给出这个值」当成普适结论，于是用单次采样的 $\ln 1/P(x)$ 去估熵——在相变点上会**系统性低估一半**（得 $N\ln 2$ 而真均值是 $\frac{N}{2}\ln 2$），而在任何正常系统上都对。这个错误在 Monte Carlo 里有一模一样的名字（**rare event / 重要性采样失效**）。**落点**：书 604 本段；第 4 章 typical set 与 $2^{NH}$ 的计数；书 602 (B.5)–(B.7)；书 603 (B.12) 的峰高 $N^{2}\epsilon^{2}/4$（同一件事的方差版本）。</span>

---

<!-- ===== p617 ===== -->

> 页眉自证：本页**无页眉**，首两行是 `C` 与 `Some Mathematics`，页脚 `605`——**附录首页体例**。故本页是附录 C 首页。

## 附录 C · Some Mathematics（一些数学）（书 p.605）

### C.1 Finite field theory（有限域理论）

大多数 linear code（线性码）都用 Galois theory（Galois 理论）的语言表达。

为什么 Galois 域是 linear code 的合适语言？先给一个定义与几个例子。

<span style="color:#2471a3;">**[定义 · field（域）]**</span> 一个 domain（域）$F$ 是一个集合 $F = \{0, F'\}$，使得

1. $F$ 在加法运算 `+` 下构成一个 **Abelian group（交换群）**，其单位元是 $0$；〔Abelian 意思是所有元素都交换，即满足 $a+b = b+a$。〕
2. $F'$ 在乘法运算 `·` 下构成一个 Abelian group；任何元素与 $0$ 相乘都得到 $0$；
3. 这两种运算满足分配律 $(a+b)\cdot c = a\cdot c + b\cdot c$。

举例说，实数构成一个域，其中 `+` 与 `·` 表示寻常的加法与乘法。

**Galois field（Galois 域）** $GF(q)$ 是一个元素个数**有限**为 $q$ 的域。对任何 $q = p^{m}$（$p$ 是素数、$m$ 是正整数）都存在唯一的 Galois 域；除此之外没有别的有限域。

**$GF(2)$。** $GF(2)$ 的加法表与乘法表见表 C.1。这就是模 2 的加法与乘法规则。

| $+$ | $0$ | $1$ | | $\cdot$ | $0$ | $1$ |
|---|---|---|---|---|---|---|
| $0$ | $0$ | $1$ | | $0$ | $0$ | $0$ |
| $1$ | $1$ | $0$ | | $1$ | $0$ | $1$ |

（表 C.1：$GF(2)$ 的加法表与乘法表。）

**$GF(p)$。** 对任何素数 $p$，加法与乘法规则就是寻常的加法与乘法模 $p$。

**$GF(4)$。** 对 $m > 1$ 的 $GF(p^{m})$，其规则**不是**寻常加法与乘法的模 $p^{m}$。举例说，$GF(4)$ 的表（表 C.2）就不是模 4 的加法与乘法规则。注意比如 $1+1 = 0$。

| $+$ | $0$ | $1$ | $A$ | $B$ | | $\cdot$ | $0$ | $1$ | $A$ | $B$ |
|---|---|---|---|---|---|---|---|---|---|---|
| $0$ | $0$ | $1$ | $A$ | $B$ | | $0$ | $0$ | $0$ | $0$ | $0$ |
| $1$ | $1$ | $0$ | $B$ | $A$ | | $1$ | $0$ | $1$ | $A$ | $B$ |
| $A$ | $A$ | $B$ | $0$ | $1$ | | $A$ | $0$ | $A$ | $B$ | $1$ |
| $B$ | $B$ | $A$ | $1$ | $0$ | | $B$ | $0$ | $B$ | $1$ | $A$ |

（表 C.2：$GF(4)$ 的加法表与乘法表。）

那么 $GF(4)$ 该如何描述？结果是：它的元素可以跟**多项式**联系起来。考虑次数为 1、系数是 $GF(2)$ 元素的 $x$ 的多项式函数。表 C.3 列出的这些多项式，若加法与乘法都模多项式 $x^{2}+x+1$、且系数取自 $GF(2)$，就服从 $GF(4)$ 的加法与乘法规则。举例说，$B\cdot B = x^{2} + (1+1)x + 1 = x = A$。每个元素也可以像表 C.3 那样表示成一个 bit pattern，此时加法是按位模 2，乘法用一个相应的进位操作来定义。

| Element | Polynomial | Bit pattern |
|---|---|---|
| $0$ | $0$ | $00$ |
| $1$ | $1$ | $01$ |
| $A$ | $x$ | $10$ |
| $B$ | $x+1$ | $11$ |

（表 C.3：$GF(4)$ 各元素的表示法。）

<span style="color:#1e8449;">**[译注]** 「$GF(4)$ 的规则不是模 4 的规则」这句话必须动手验一次，否则整章的动机看起来是任意的。模 4 的集合 $\{0,1,2,3\}$ 在加法下是交换群 ✓，但**乘法下不是**：元素 $2$ 没有逆元（$2\times 1 = 2$，$2\times 2 = 0$，$2\times 3 = 2$，永远得不到 1），而域的公理 2 要求 $F' = \{1,2,3\}$ 在乘法下成群。所以 $\mathbb{Z}/4$ 不是域。公理化的杀伤力在这里最明显：**域要求每个非零元都可逆**，而这直接等价于「$p^{m}$ 中 $p$ 必须是素数」——$\mathbb{Z}/6$ 也不行（$2$ 与 $3$ 都不可逆），$\mathbb{Z}/p$（$p$ 素）才行，这就是 $GF(p)$；要更大的域只能走「多项式模一个**不可约**多项式」这条路，这正是表 C.3 的 $x^{2}+x+1$（它在 $GF(2)$ 上不可约，因为 $x=0$ 给 1、$x=1$ 给 1，无根）。**数值自查**：$B\cdot B = (x+1)^{2} = x^{2}+2x+1 \equiv x^{2}+1$（系数模 2），再模 $x^{2}+x+1$ 得 $x^{2}+1 - (x^{2}+x+1) = -x \equiv x$（模 2）$= A$ ✓——原文从 $x^{2}+(1+1)x+1$ 直接跳到 $x$，中间「减掉 $x^{2}+x+1$」那一步被省了（见 §E 第 5 条）。**消失测试**：如果没有「不可约多项式」这条路，你就只能用 $GF(p)$，于是 $q$ 只能是素数，$GF(2^{8}) = GF(256)$（以太网、QR 码、AES 的底层域）根本不存在，每一个需要「8 bit 一个符号 + 可逆乘法」的场景都得退回查表或放弃域结构。**落点**：书 605 本页三段与表 C.1–C.3；书 606 的 $GF(8)$ 完整乘法表（同一构造，次数 3）；第 47 章 §47.5 $GF(q)$ LDPC 与 $GF(16)$ 的 0.6 dB 增益；书 606 §C.1 末段（为什么均匀性需要群）。</span>

---

<!-- ===== p618 ===== -->

> 页眉自证：`606` + `C — Some Mathematics`。偶数书页 = 「页 + 字母 — 题名」，故本页是 §C.1 的续页，并含 §C.2 的起始。

**$GF(8)$。** 我们可以用 $\{0,1,A,B,C,D,E,F\}$ 表示 $GF(8)$ 的元素。每个元素都可以映到 $GF(2)$ 上的一个多项式。乘法与加法运算由多项式的乘法与加法给出，模 $x^{3}+x+1$。乘法表如下。

| element | polynomial | binary |
|---|---|---|
| $0$ | $0$ | $000$ |
| $1$ | $1$ | $001$ |
| $A$ | $x$ | $010$ |
| $B$ | $x+1$ | $011$ |
| $C$ | $x^{2}$ | $100$ |
| $D$ | $x^{2}+1$ | $101$ |
| $E$ | $x^{2}+x$ | $110$ |
| $F$ | $x^{2}+x+1$ | $111$ |

（$GF(8)$ 的元素表示法。注意 $x^{3}+x+1$ 在 $GF(2)$ 上不可约：$x=0$ 给 1、$x=1$ 给 $1+1+1 = 1$，无根。）

$GF(8)$ 的乘法表（行、列顺序均为 $0,1,A,B,C,D,E,F$）：

| $\cdot$ | $0$ | $1$ | $A$ | $B$ | $C$ | $D$ | $E$ | $F$ |
|---|---|---|---|---|---|---|---|---|
| $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| $1$ | $0$ | $1$ | $A$ | $B$ | $C$ | $D$ | $E$ | $F$ |
| $A$ | $0$ | $A$ | $C$ | $E$ | $B$ | $1$ | $F$ | $D$ |
| $B$ | $0$ | $B$ | $E$ | $D$ | $F$ | $C$ | $1$ | $A$ |
| $C$ | $0$ | $C$ | $B$ | $F$ | $E$ | $A$ | $D$ | $1$ |
| $D$ | $0$ | $D$ | $1$ | $C$ | $A$ | $F$ | $B$ | $E$ |
| $E$ | $0$ | $E$ | $F$ | $1$ | $D$ | $B$ | $A$ | $C$ |
| $F$ | $0$ | $F$ | $D$ | $A$ | $1$ | $E$ | $C$ | $B$ |

**可复算验证**：这张表的 64 个格子由「多项式模 $x^{3}+x+1$」唯一决定，可以逐格重算。判据取三条恒等式，任一条失败就说明有格子错位：① 交换性 $ab = ba$（表关于主对角线对称）；② 结合律（8³ 组全检）；③ 三个可手算的抽查——$D\cdot D = F$、$E\cdot E = A$、$F\cdot F = B$。我实跑全对（见复算附录 G）。

**为什么 Galois 域与 linear code 相关？** 设想把二进制的 generator matrix $G$ 与二进制向量 $s$ 推广成「元素取自一个更大集合」的矩阵与向量，并把定义乘积 $Gs$ 的加法与乘法也推广。为了给**对称信道**产生一个恰当的输入，方便的性质是：对随机的 $s$，乘积 $Gs$ 以**等概率**产生那个扩大后集合里的**所有**元素。这个均匀分布最容易保证的方式，就是让这些元素在**加法与乘法下都成群**——因为这样的话这些运算不会破坏元素之间的对称性。把乘性群的两个随机元素相乘时，所有元素都以等概率出现。对其他集合（比如整数）就不成立：整数的乘法更可能给出某些元素（那些合数）而不是别的。Galois 域按其定义就避免了这种**破对称**效应。

<span style="color:#1e8449;">**[译注]** 这一段是 §C.1 的真正论点，也是「为什么不直接用整数做字母表」的完整回答，值得把那个「破对称」量化。设字母表是整数 $1,\dots,q-1$，在模 $q$ 下取两个均匀随机元素相乘：若 $q = 8$，乘积的分布严重偏斜——取到偶数的概率是 $\frac{3}{4}$，而取到 $1$ 的概率只有 $\frac{1}{16}$（只有 $1\times1$ 与 $3\times3$ 与 $5\times5$ 与 $7\times7 \equiv 1$ 四种组合）。而在 $GF(8)$ 里，两个非零元素的乘积**恰好是 7 种可能里均匀的**（表里每个非零行都是 $\{1,A,\dots,F\}$ 的一个**排列**——这正是拉丁方/群表的性质）。**量的方向感**：这个差异在编码上直接表现为「随机 $Gs$ 是否均匀」：均匀性给了码字的**对称性**，对称性是后面所有「对任何错误图案都同样好」的论证（第 13 章 ML 解码的距离谱论证、第 47 章 LDPC 的度分布优化）的前提。**消失测试**：如果字母表不是域而只是环（如 $\mathbb{Z}/8$），那么 $G$ 的某些非零元素组合会「乘出 0」（零因子，$2\times4 = 0$），于是两个**不同**的源消息 $s\neq s'$ 可能给出**相同**的码字 $Gs = Gs'$——距离 $0$，这个码彻底失效，而错误只在一个特定的源模式上出现，测试用随机 $s$ 时几乎看不到。**落点**：书 606 本段；表 C.1–C.3 与书 606 的 $GF(8)$ 表；第 13 章（对称信道的对称性论证）；第 47 章 §47.5（$GF(q)$ LDPC）。</span>

### C.2 Eigenvectors and eigenvalues（特征向量与特征值）

方阵 $A$ 的一个 **right-eigenvector（右特征向量）** 是一个非零向量 $e_{R}$，满足

```math
A e_{R} = \lambda e_{R},
```

（式 (C.1)）

其中 $\lambda$ 是与该特征向量关联的 eigenvalue（特征值）。特征值可以是实数或复数，也可以是零。特征向量可以是实的或复的。

矩阵 $A$ 的一个 **left-eigenvector（左特征向量）** 是一个向量 $e_{L}$，满足

```math
e_{L}^{\mathrm{T}} A = \lambda e_{L}^{\mathrm{T}} .
```

（式 (C.2)）

以下关于右特征向量的陈述对左特征向量同样成立。

- 如果矩阵有两个或更多线性无关的右特征向量具有**同一个**特征值，那么该特征值称为矩阵的 **degenerate eigenvalue（退化特征值）**，或重复特征值。这些特征向量的任何线性组合都是同一特征值的另一个右特征向量。
- 矩阵的 **principal right-eigenvector（主右特征向量）**，按定义就是关联特征值**最大**的那个右特征向量。
- 如果实矩阵有一个带复特征值 $\lambda = x + y\mathrm{i}$ 的右特征向量，那么它也有一个带共轭特征值 $\lambda^{*} = x - y\mathrm{i}$ 的右特征向量。

---

<!-- ===== p619 ===== -->

> 页眉自证：`C.2: Eigenvectors and eigenvalues` + `607`。奇数书页 = 节号页眉，故本页是 §C.2 的续页。

**Symmetric matrices（对称矩阵）**

如果 $A$ 是一个实对称 $N\times N$ 矩阵，那么

1. $A$ 的所有特征值与特征向量都是**实**的；
2. $A$ 的每个左特征向量同时也是 $A$ 的、具有同一特征值的右特征向量，反之亦然；
3. 可以找到一组 $N$ 个特征向量与特征值 $\{e^{(a)},\lambda_{a}\}_{a=1}^{N}$ 是 **orthonormal（正交归一）** 的，即

```math
e^{(a)}\cdot e^{(b)} = \delta_{ab};
```

（式 (C.3)）

并且矩阵可以表示成特征向量**外积**的加权和：

```math
A = \sum_{a=1}^{N}\lambda_{a}\left[e^{(a)}\right]\left[e^{(a)}\right]^{\mathrm{T}} .
```

（式 (C.4)）

（尽管我常用 $i$ 与 $n$ 作为大小为 $I$ 与 $N$ 的集合的指标，我仍用指标 $a$ 与 $b$ 跑遍特征向量，即使有 $N$ 个。这是为了避免与特征向量的**分量**混淆，那些分量是用 $n$ 索引的，例如 $e_{n}^{(a)}$。）

**General square matrices（一般方阵）**

一个 $N\times N$ 矩阵可以有多达 $N$ 个互不相同的特征值。**一般情形**下有 $N$ 个特征值、全部互不相同，每个各有一个左特征向量与一个右特征向量。在两个或更多特征值重合的情形下，对每个**非零**的不同特征值，至少各有一个左特征向量与一个右特征向量。

具有**不同**特征值的左、右特征向量互相正交，即

```math
\text{if } \lambda_{a} \neq \lambda_{b} \text{ then } e_{L}^{(a)}\cdot e_{R}^{(b)} = 0 .
```

（式 (C.5)）

<span style="color:#1e8449;">**[译注]** (C.5) 这条双正交性（biorthogonality）是全书所有「谱方法」的支点，而它在**非对称**矩阵上的形式与对称情形有一个必须记住的差别：对称矩阵里 $e_{L} = e_{R}$，一个正交基就够了；非对称矩阵里左右各成一组基，**左基与右基互相正交但各自内部不正交**。这意味着展开系数要写成

```math
A = \sum_{a}\lambda_{a}\,e_{R}^{(a)}\left(e_{L}^{(a)}\right)^{\mathrm{T}},
\qquad\text{即}\qquad
A^{n} = \sum_{a}\lambda_{a}^{n}\,e_{R}^{(a)}\left(e_{L}^{(a)}\right)^{\mathrm{T}},
```

注意那个**共轭配对**：$e_{R}^{(a)}$ 与 $e_{L}^{(a)}$ 必须取**同一个** $a$，靠 (C.5) 把交叉项全部消掉。**消失测试**：如果误以为非对称矩阵也能写成 (C.4) 那种 $\sum\lambda_{a}e_{R}e_{R}^{\mathrm{T}}$，那么在 $A$ 是转移矩阵（下一节）时，$A^{n}$ 的极限会被算成「把所有特征向量都投影一遍」，得到的是一个**对称**的极限矩阵，而真实的 $A^{n}\to \mathbf{1}\pi^{\mathrm{T}}$ 是**秩 1 且不对称**的（$\pi$ 是不变分布）。在 Markov chain 上这就是「收敛到均匀分布」与「收敛到平稳分布」的区别——一个可以差到任意远。**数值自查**：书 608 表 C.6 的 $2\times2$ 例子里，$\lambda = 1$ 的 $e_{L} = (.71,.71)$、$e_{R} = (.36,.93)$，两者内积 $= 0.256+0.660 = 0.916 \neq 1$——所以这对向量**不是**互相归一的，用它们展开时必须除以点积，不能直接套 (C.4)。**落点**：书 607 (C.5)；书 608 表 C.6 与 (C.7)(C.8)；第 24 章（Markov chain 的平稳分布）与第 29 章；§C.3 微扰论（下一节，正是靠双正交基做展开）。

具体到 §C.3 要用的展开，非对称情形的系数公式是

```math
\delta\lambda_{a} = \frac{e_{L}^{(a)\mathrm{T}}\,\delta A\,e_{R}^{(a)}}{e_{L}^{(a)\mathrm{T}}e_{R}^{(a)}},
```

分母那个**点积必须留在**——它是「左右基不同」的全部代价。对称矩阵里分母恒为 1（已归一化），非对称矩阵里它可以是任意值；以表 C.6 的 $Q_{1}$ 为例，$e_{L}(1)\cdot e_{R}(1) = 0.707\times 0.355 + 0.707\times 0.935 = 0.912$，若当成 1 就会把特征值的一阶修正算大 $9.7\%$。</span>

**Non-negative matrices（非负矩阵）**

<span style="color:#2471a3;">**[定义]**</span> 如果一个非零矩阵 $C$ 的所有元素都满足 $C_{mn} \ge 0$，则 $C$ 是一个 **non-negative matrix（非负矩阵）**。类似地，如果一个非零向量 $c$ 的所有元素都满足 $c_{n} \ge 0$，则 $c$ 是一个非负向量。

**性质。** 一个非负矩阵有一个非负的**主特征向量**。它也可能有同一特征值的其他特征向量，那些不一定是非负的。但如果一个非负矩阵的主特征值**不退化**，那么该矩阵只有一个主特征向量 $e^{(1)}$，而且它是非负的。

一般情形下，其余所有特征值的**绝对值**都更小。〔特殊情况下可以有若干个绝对值相同的特征值。〕

**Transition probability matrices（过渡概率矩阵）**

非负矩阵的一个重要例子是 **transition probability matrix（过渡概率矩阵）** $Q$。

<span style="color:#2471a3;">**[定义]**</span> 一个过渡概率矩阵 $Q$ 的**列**是概率向量，也就是说它满足 $Q \ge 0$ 且

```math
\sum_{i} Q_{ij} = 1 \qquad \text{for all } j .
```

（式 (C.6)）

<span style="color:#1e8449;">**[译注]** (C.6) 那个 `for all j` 上的求和指标是 $i$，把「**列**和 = 1」钉死了——这跟绝大多数概率论教材的约定**相反**（那些书写「行和 = 1」、状态用行向量右乘）。这不是口味问题：它决定了整本书里所有 Markov 链的写法都是 $p_{n+1}^{\mathrm{T}} = p_{n}^{\mathrm{T}}Q$，也就是**列向量左乘**，与线性代数教材把向量当列向量的约定一致。换到行和约定时，同一个链的矩阵是这里的**转置**，于是「左特征向量」与「右特征向量」的角色对调，「不变分布是主右特征向量」这句话要改成「主左特征向量」。**量的方向感**：这个差别不影响任何**数值**（转置不改变特征值），只影响你把哪个向量叫 $\pi$；但它会在两处造成实打实的错：① 计算 $\pi$ 时若按行和约定解 $\pi Q = \pi$ 而实际 $Q$ 是列和，会得到 $\mathbf{1}/N$（因为列和已保证 $\mathbf{1}^{\mathrm{T}}Q = \mathbf{1}^{\mathrm{T}}$，任何对称化的猜测都自洽）——一个**看起来对**的均匀分布；② 在 §C.3 的微扰论里，$Q$ 的左右基配错会导致 $\lambda=1$ 的项被消掉，收敛结论变成「不收敛」。**消失测试**：如果没有把列和约定钉死，本页下面 (C.7)(C.8) 那两行「$\mathbf{n}$ 是主**左**特征向量」的推导就无从验证，而它恰恰是「不变分布必须**算**出来、而全 1 向量可以直接写出」这一非对称性的来源。**落点**：书 607 (C.6)；书 608 (C.7)(C.8) 与不变分布的定义；第 24 章 Markov chain；第 29 章（PageRank 型的不变分布计算）。</span>

---

<!-- ===== p620 ===== -->

> 页眉自证：`608` + `C — Some Mathematics`。偶数书页 = 「页 + 字母 — 题名」，故本页是 §C.2 的续页，并含 §C.3 的起始。本页含表 C.4、表 C.5、表 C.6 三个表。

**表 C.4：一些矩阵及其特征向量。** 原表用三栏（Matrix / Eigenvalues / $e_{L}$, $e_{R}$）排版，fitz 把每个矩阵折成了括号碎片，逐格不可复原；但**特征值全部可重算**，特征向量可用「$A e_{R} = \lambda e_{R}$ 与 $e_{L}^{\mathrm{T}}A = \lambda e_{L}^{\mathrm{T}}$」逐条验证。三个矩阵如下（按原表顺序）：

第一个矩阵：

```math
A_{1} = \begin{bmatrix} 1 & 2 & 0 \\ 1 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix},
```

特征值 $\lambda = 2.41,\; 1,\; -0.41$（精确值 $1\pm\sqrt{2}$ 与 $1$）。$e_{R}$ 依次为 $(.82,.58,0)$、$(0,0,1)$、$(-.82,.58,0)$；$e_{L}$ 依次为 $(.58,.82,0)$、$(0,0,1)$、$(-.58,.82,0)$。

第二个矩阵：

```math
A_{2} = \begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix},
```

特征值 $\lambda = 1.62,\; -0.62$（精确值 $(1\pm\sqrt{5})/2$）。$e_{L} = e_{R}$（对称），依次为 $(.53,.85)$、$(.85,-.53)$。

第三个矩阵：

```math
A_{3} = \begin{bmatrix} 1 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 \\ 1 & 0 & 0 & 0 \\ 0 & 0 & 1 & 1 \end{bmatrix},
```

特征值 $\lambda = 1.62,\; 0.5+0.9\mathrm{i},\; 0.5-0.9\mathrm{i},\; -0.62$（真值 $0.5\pm0.866\mathrm{i}$，原表把 $0.866$ 舍成 $0.9$）。两个**实**特征向量与我的实算逐位吻合：$\lambda=1.618$ 的 $(.60,.37,.37,.60)$、$\lambda=-0.618$ 的 $(.37,-.60,-.60,.37)$；**复**特征向量按原表给的 $0.9\mathrm{i}$ 代入并**不**满足 $A_{3}e=\lambda e$（按 $0.866\mathrm{i}$ 解出的是 $(0.25+0.433\mathrm{i},\,-0.5,\,0.5,\,-0.25-0.433\mathrm{i})$），故原表那两列视为**近似值，不逐值复核**。

**表 C.5：用于在 trellis 上生成随机路径的过渡概率矩阵。** 两个矩阵：

```math
Q_{1} = \begin{bmatrix} 0 & .38 \\ 1 & .62 \end{bmatrix},
\qquad
Q_{2} = \begin{bmatrix} 0 & .35 & 0 \\ 0 & 0 & .46 \\ 1 & .65 & .54 \end{bmatrix}.
```

$Q_{1}$ 的列和：$0+1 = 1$、$.38+.62 = 1$ ✓。$Q_{2}$ 的列和：$0+0+1 = 1$、$.35+0+.65 = 1$、$0+.46+.54 = 1$ ✓。两者都满足 (C.6)，这就是「表 C.5 属过渡概率矩阵」的判据（表 C.4 的三个矩阵列和为 $2,3,1$ 等，不满足）。

**表 C.6：过渡概率矩阵及其特征值。** 原表标题在抽出的 token 里只留下「Matrix | Eigenvalues and eigenvectors $e_{L}$, $e_{R}$」一行。两个例子就是上面 $Q_{1}$ 与 $Q_{2}$，其数值见下：
- $Q_{1}$：特征值 $1$、$-0.38$。$\lambda=1$ 的 $e_{L} = (.71,.71)$、$e_{R} = (.36,.93)$；$\lambda=-0.38$ 的 $e_{L} = (-.93,.36)$、$e_{R} = (-.71,.71)$。
- $Q_{2}$：特征值 $1$、$-0.2-0.3\mathrm{i}$、$-0.2+0.3\mathrm{i}$（精确值 $-0.23\pm0.3288\mathrm{i}$）。$\lambda=1$ 的 $e_{L} = (.58,.58,.58)$、$e_{R} = (.14,.41,.90)$。

这个性质可以用全 1 向量 $\mathbf{n} = (1,1,\dots,1)^{\mathrm{T}}$ 重写：

```math
\mathbf{n}^{\mathrm{T}}Q = \mathbf{n}^{\mathrm{T}} .
```

（式 (C.7)）

所以 $\mathbf{n}$ 是 $Q$ 的、特征值为 $\lambda_{1} = 1$ 的**主左特征向量**：

```math
e_{L}^{(1)} = \mathbf{n} .
```

（式 (C.8)）

因为 $Q$ 是非负矩阵，它有一个非负的主**右**特征向量 $e_{R}^{(1)}$。一般情形下，对**遍历（ergodic）**的 Markov 过程，这个特征向量是唯一一个特征值绝对值为 $1$ 的右特征向量（说明性的例外见表 C.6）。这个向量若按 $e_{R}^{(1)}\cdot\mathbf{n} = 1$ 归一化，就称为该过渡概率矩阵的 **invariant distribution（不变分布）**。它是「在 $Q$ 作用下保持不变」的概率密度。与上面我们显式识别出来的主左特征向量不同，**我们通常无法不经过计算就识别出主右特征向量**。

该矩阵最多还可以有 $N-1$ 个其他右特征向量，它们全都与左特征向量 $\mathbf{n}$ 正交，也就是说，它们是 **zero-sum vectors（零和向量）**。

<span style="color:#1e8449;">**[译注]** 这一段有个极容易踩的数值坑，必须点明：**表 C.6 里那个 $e_{R} = (.14,.41,.90)$ 不是概率向量**。它三个分量的和是 $0.145 + 0.414 + 0.899 = 1.458$，而不是 $1$——这正是正文那句 `if we normalize it such that $e_{R}\cdot\mathbf{n}=1$` 存在的原因：必须先除以 $1.458$ 才得到不变分布 $\pi = (0.0995, 0.284, 0.616)$。我实算验证：$A e_{R}$ 的第 1 分量为 $0.35\times 0.414 = 0.1449 \approx 0.145$ ✓、第 2 分量为 $0.46\times 0.899 = 0.4135 \approx 0.414$ ✓、第 3 分量为 $0.145 + 0.65\times0.414 + 0.54\times0.899 = 0.145+0.269+0.485 = 0.899$ ✓，三行全部成立，所以 **$e_{R}$ 确实是 $\lambda=1$ 的右特征向量**，只是未归一化。**消失测试**：如果不做这一步归一化就把它当 $\pi$ 用，你会写出 $\sum_i \pi_i = 1.458$ 的「概率分布」，于是 $H(\pi)$ 算成比真实熵大 $1.458\ln 1.458 \approx 0.55$ nat 的值，而所有下游（信道容量、互信息、KL 散度）都静默偏移；更糟的是在 $Q_{2}$ 这种**每个态都被访问**的链上，$\pi$ 的真实值恰好比较均匀（$0.10/0.28/0.62$），肉眼很难看出它「不该加起来等于 1.46」。**落点**：书 608 本页 (C.7)(C.8) 与不变分布的定义、表 C.6；书 607 (C.6) 的列和约定；第 24 章 Markov chain 的平稳分布；第 29 章（同一条纪律）。

再补一条同类的坑：$Q_{1}$ 的 $e_{R}(\lambda=1) = (0.355,0.935)$ 同样**不**是概率向量（和为 $1.29$），归一化后才是 $\pi = (0.275,0.725)$；而它的 $e_{L}(1) = (.71,.71)$ 归一化后是 $(0.5,0.5)$。三组数各有各的和，**没有一组可以直接当分布用**——这就是正文「通常无法不经计算就识别出主右特征向量」那句的实操含义。</span>

### C.3 Perturbation theory（微扰论）

微扰论在本书中**没有**被使用，但它在本书的领域里很有用。本节我们推导方阵（不要求对称）特征向量与特征值的一阶微扰论。多数关于微扰论的讲述都盯住对称矩阵，可是非对称矩阵（比如转移矩阵）也**值得**被微扰一下！

---

## §D 图表降级表（本块 20 页）

判据：**能按结构参数 + 独立恒等式对账复原的，写「可复原」**；只有图形 token 骨架、行列关系已被 fitz 折叠掉的，写「不可复原」并改成文字描述 + 图注全文照译。本块凡出现图，正文均已给图注全文译文，故「不可复原」只影响图形本身，不影响信息。

### D1 可复原（已复原，并附独立验证）

| 项 | 页码 | 复原依据 | 独立验证（实跑） |
|---|---|---|---|
| 图 50.2 的四个参数 $S / (K/S) / Z$ | 书 592 | 图注直接给出 `S = 244, K/S = 41, Z ≃ 1.3`，且 (50.3)(50.5) 解析可算 | $S = 0.2\ln(2\times10^{5})\times100 = 244.121 \to 244$ ✓；$10000/244.121 = 40.96 \to 41$ ✓；$Z = 1.3112 \to 1.3$ ✓ |
| 图 50.4 的三组 $S / (K/S) / Z$（共 9 个数） | 书 593 | 图注给出三行参数，全部解析可算 | `9.903/29.710/99.035` → 图注 `10/30/99` ✓；`1009.75/336.58/100.97` → `1010/337/101` ✓；`1.0104/1.0311/1.1036` → `1.01/1.03/1.1` ✓ **九个数全对** |
| 图 50.4 的三个均值位置（$K'=KZ$） | 书 593 | 由上一行直接乘 $K$ | $K' = 10104 / 10311 / 11036$，即 overhead $1.0\% / 3.1\% / 10.4\%$ |
| 图 50.3 的三条曲线（$\delta=0.01/0.1/0.9$） | 书 592-593 | 轴刻度可抽出（上图纵轴 $0$–$140$、下图 $10000$–$11000$），曲线由 (50.3) 与 $K'=KZ$ 完全决定 | 给出 $c \times \delta$ 的 $4\times3$ 表（§复算附录 C）：$c=0.1,\delta=0.01$ 时 $S=138.2$（上图可见上限 140 恰好容纳）、$K'=11987$（超下图 $11000$ 上界，故该曲线被裁） |
| 图 50.1 的六面板解码过程 | 书 591 | 正文逐面板文字 + 初值 $t_{1}t_{2}t_{3}t_{4}=1011$ + 「最后两个 check 对 $s_{3}$ 一致」 | 逐面板状态表（正文已给）：$s = (1,0,1)$，$K=3$ 步恰好消完 |
| $GF(8)$ 完整乘法表（64 格） | 书 606 | 由「多项式模 $x^{3}+x+1$」唯一决定，可逐格重算 | 交换性 $\checkmark$、结合律全检（$8^{3}$ 组）$\checkmark$、抽查 $D\cdot D=F$、$E\cdot E=A$、$F\cdot F=B$ 全对（§复算附录 G） |
| $GF(4)$ 表 C.2 与表 C.3（16 + 16 格） | 书 605 | 由「模 $x^{2}+x+1$」重算 | 乘法表逐格复算与原文一致（§复算附录 H） |
| 表 C.6 / $Q_{2}$ 的特征值与不变分布 | 书 608 | $Q_{2}$ 列和全为 1、(C.6) 成立 | 特征值 $\{1, -0.23\pm0.3288\mathrm{i}\}$ 与原文 $\{1, -0.2\pm0.3\mathrm{i}\}$ ✓；$e_{R}(\lambda=1) = (0.145,0.414,0.899) \to (.14,.41,.90)$ ✓；归一化后 $\pi = (0.0993,0.2838,0.6169)$ |
| 表 C.4 三个矩阵的**全部特征值** | 书 608 | 三个矩阵的 0/1/2 元素在 token 中完整（无字符被折） | $A_{1}$：$2.4142, 1, -0.4142$ ✓；$A_{2}$：$1.618, -0.618$ ✓；$A_{3}$：$1.618, 0.5\pm0.866\mathrm{i}, -0.618$ ✓（原表复部写 $0.9$，是 $0.866$ 舍入） |
| 表 C.4 的**两个实**特征向量（$A_{1}$ 共 6 条、$A_{3}$ 共 2 条） | 书 608 | $A e_{R} = \lambda e_{R}$、$e_{L}^{\mathrm{T}}A = \lambda e_{L}^{\mathrm{T}}$ 逐条验 | $A_{1}$ 的 $(.82,.58,0)$、$(.58,.82,0)$、$(0,0,1)$、$(-.82,.58,0)$、$(-.58,.82,0)$ 逐个满足（§复算附录 I）；$A_{3}$ 的 $(.60,.37,.37,.60)$、$(.37,-.60,-.60,.37)$ 逐位吻合 |
| 附录 B 的 (B.11)(B.12) | 书 603 | $Z = \mathrm{e}^{\beta N\epsilon}+2^{N}-1$ 可直接求二阶导 | $\operatorname{var}(E) = N^{2}\epsilon^{2}p(1-p)$ 恒等；峰在 $p=1/2$ 即 $\beta_{\mathrm{c}}=\ln 2/\epsilon$ ✓；峰值 $N=24 \to 144.0000$、$N=8 \to 15.9999$，与 $N^{2}/4$ 逐位吻合 |

### D2 不可复原（只保留结构参数与图注，不逐格编数）

| 项 | 页码 | 丢失了什么 | 正文的替代处理 |
|---|---|---|---|
| 图 50.1 的六面板**几何布局与连线** | 书 591 | 上下圆圈之间的连线拓扑、面板的 $2\times3$ 排布 | 用逐面板状态表代替（源 bit 在上的二分图思想保留）；$K=3$、$N=4$、$t=1011$、$s=(1,0,1)$ 四个硬参数全保留 |
| 图 50.2 的 $\rho(d)$ 与 $\tau(d)$ **曲线形状** | 书 592 | 两条曲线上的每一点——尤其 $d=1$ 与 $d=K/S$ 处两根竖条的高度 | 给出 `τ 在 d=1 与 d=K/S 取最大` 的图注全文，并补算两根竖条的实际高度比 $0.2072/0.0244 = 8.5$ 倍（图注未给这个比，见 §E 第 4 条） |
| 图 50.3 的**三条曲线轨迹** | 书 592-593 | 曲线本身（只有轴刻度与三条 $\delta$ 标签被抽出） | 用 $4\times3$ 的 $(c,\delta)$ 网格解析表代替（§复算附录 C），并指出下图纵轴上限 $11000$ 会把 $c=0.1,\delta=0.01$ 那条（$K'=11987$）裁掉 |
| 图 50.4 的三个**直方图柱体** | 书 593 | 每个 $N$ 取值的频数、分布宽度、尾部长度 | 只给三个均值位置 $10104$、$10311$、$11036$ 与对应的 $c,\delta,S,K/S,Z$；正文补了「95 百分位是尾部指标」的说明（练习 50.8） |
| 图 B.1 与图 B.2 的**曲线与峰形** | 书 603 | `log Z` 的弯曲、`var(E)` 的峰高与峰宽 | 图注全文照译 + (B.11)(B.12) 闭式 + 实算峰值（$144$ vs $24$）；「峰 vs 单调」这一定性特征在正文明确写出 |
| 表 C.4 的**复特征向量两列** | 书 608 | 原表按 $0.9\mathrm{i}$ 代入解的近似向量，与真值 $0.866\mathrm{i}$ 不一致 | 只给按 $0.866\mathrm{i}$ 解出的正确向量，并明说原表那两列不逐值复核 |
| 表 C.5 / C.6 的**左特征向量全表** | 书 608 | 原表 $e_{L}$ 列的 3 条复向量与 1 条实向量顺序（fitz 按栏折叠） | 给出 $\lambda=1$ 那两条（$(.71,.71)$ 与 $(.58,.58,.58)$，可由列和 = 1 直接验证），复向量的模与共轭配对关系用文字描述 |

---

## 术语表（本块首现，15 条）

| English（首次出现页） | 中文 | 本块的处理 |
|---|---|---|
| digital fountain code（书 589） | 数字喷泉码 | 首现给括号，后文留英文 |
| erasure channel / $q$-ary erasure channel（书 589） | 擦除信道 / $q$ 元擦除信道 | 首现给括号，字母表 $q=2^{l}$ 保留 |
| erasure-correcting code（书 589） | 纠擦除码 | 首现给括号 |
| retransmission / acknowledgment（书 589） | 重传 / 确认 | 首现给括号，ack 保留 |
| Reed–Solomon code（书 589） | Reed–Solomon 码 | 专名不译 |
| LT code / Luby transform（书 590） | LT 码 | 不译（缩写即名）；脚注 `LT stands for 'Luby transform'` 已译 |
| rateless（书 590） | 无率 | 首现给括号；**不译作「无速率」** |
| packet operation（书 590） | 包运算 | 首现给括号（= 一次 XOR） |
| degree distribution / $\rho(d)$（书 590） | 度数分布 | 首现给括号，$\rho$ 与 $\tau$、$\mu$ 三个符号保留 |
| ideal soliton distribution（书 592） | 理想孤子分布 | 首现给括号 |
| robust soliton distribution（书 592） | 鲁棒孤子分布 | 首现给括号 |
| spike（书 593） | 尖峰 | 首现给括号，后文留英文 |
| overhead（书 590） | 开销 | 首现给括号 |
| peeling / message-passing（书 591） | 剥离 / 消息传递 | message-passing 不译作「消息传递算法」时保留英文；peeling 首现给括号 |
| partition function（书 601） | 配分函数 | 首现给括号 |
| phase transition / order-parameter（书 601/604） | 相变 / 序参量 | 首现给括号 |
| Galois field $GF(q)$（书 605） | Galois 域 | 专名不译；$GF(2^{m})$ 保留 |
| transition probability matrix（书 607） | 过渡概率矩阵 | 首现给括号；**注意列和约定** |
| invariant distribution（书 608） | 不变分布 | 首现给括号 |

（不译词按纪律保留：digital fountain / LT code / degree distribution / robust soliton / erasure channel / belief propagation / precode / overhead / decoding failure / sparse matrix / sum–product / Gaussian elimination / inactivation / raptor code。§D 中另注意：本块未出现 `precode`、`inactivation` 原文词，属上游预判词而非本块词，不列入本表。）

---

## 复算附录（本块所有数值断言的来源，可独立重跑）

```text
== A. ideal soliton distribution：和与期望度数（对应 (50.2)）==
K=10     sum rho=1.0000000000  mean d=2.928968  ln K=2.302585
K=10000  sum rho=1.0000000000  mean d=9.787606  ln K=9.210340

== B. 图 50.2 / 图 50.4 参数对账（S = c*ln(K/delta)*sqrt(K), Z = 1 + (S/K)H + (S/K)ln(S/delta)）==
fig50.2        c=0.20 d=0.05 -> S=244.121 (round 244)  K/S=  40.96  Z=1.3112  K'=13112
fig50.4 top    c=0.01 d=0.50 -> S=  9.903 (round  10)  K/S=1009.75  Z=1.0104  K'=10104
fig50.4 mid    c=0.03 d=0.50 -> S= 29.710 (round  30)  K/S= 336.58  Z=1.0311  K'=10311
fig50.4 bot    c=0.10 d=0.50 -> S= 99.035 (round  99)  K/S= 100.97  Z=1.1036  K'=11036
（与图注 244/41/1.3 与 10/1010/1.01、30/337/1.03、99/101/1.1 逐项吻合）

== C. 图 50.3 的 (c, delta) 网格（K=10000）==
          d=0.01            d=0.1             d=0.9
c=0.01  S= 13.8 K'= 10199  S= 11.5 K'= 10139  S=  9.3 K'= 10092
c=0.03  S= 41.4 K'= 10596  S= 34.5 K'= 10417  S= 27.9 K'= 10276
c=0.05  S= 69.1 K'= 10994  S= 57.6 K'= 10696  S= 46.6 K'= 10461
c=0.10  S=138.2 K'= 11987  S=115.1 K'= 11390  S= 93.2 K'= 10921

== D. 练习 50.4 / 50.5：尾巴 vs spike 的边数账（K=10000, S=244, delta=0.05）==
tail (untruncated) edges      = 2430240     (approx S*K = 2440000)
spike edges = K*ln(S/delta)   =   84929
ratio tail/spike              =    28.6
coverage per source: tail = S = 244.0 ; spike = ln(S/delta) = 8.493
spike: 1-(1-1/S)^(S*ln(S/delta)) = 0.999799 ; delta/S = 0.000205

== E. 练习 50.11：随机二进制矩阵满秩概率 ==
P_full(K) = prod_{i=0}^{K-1}(1 - 2^(i-K))
K=1   = 0.500000
K=2   = 0.375000
K=3   = 0.328125
K=100 = 0.288788
limit prod_{j>=1}(1-2^-j) = 0.288788
K=100 extra= 1  P(fail)=4.224e-01   2^-1=5.000e-01  ratio=0.845
K=100 extra= 2  P(fail)=2.299e-01   2^-2=2.500e-01  ratio=0.920
K=100 extra= 3  P(fail)=1.199e-01   2^-3=1.250e-01  ratio=0.959
K=100 extra= 5  P(fail)=3.093e-02   2^-5=3.125e-02  ratio=0.990
K=100 extra=10  P(fail)=9.762e-04   2^-10=9.766e-04 ratio=1.000

== F. 附录 B：两能级系统的方差峰（精确，非近似）==
N= 8  beta_c=ln2  P(ground)=0.500978474  var(E)= 15.9999  N^2/4= 16.0
N=24  beta_c=ln2  P(ground)=0.500000015  var(E)=144.0000  N^2/4=144.0
独立自旋系统：var(E)=N*eps^2 -> N=24 时 24.0（无峰，单调饱和）

== G. GF(8) 乘法表逐格复算（mod x^3+x+1）==
commutative: True    associative (8^3 combos): True
0 0 0 0 0 0 0 0 0
1 0 1 A B C D E F
A 0 A C E B 1 F D
B 0 B E D F C 1 A
C 0 C B F E A D 1
D 0 D 1 C A F B E
E 0 E F 1 D B A C
F 0 F D A 1 E C B
D*D = F   E*E = A   F*F = B   A*C = B
（与原文表 8 行逐项一致）

== H. GF(4) 乘法表（mod x^2+x+1）==
0 0 0 0 0
1 0 1 A B
A 0 A B 1
B 0 B 1 A
B*B = A （原文 `B·B = x^2+(1+1)x+1 = x = A` 复现 ✓）

== I. 表 C.4 / C.5 / C.6 特征值与特征向量（numpy）==
C.4a [[1,2,0],[1,1,0],[0,0,1]]  colsum [2 3 1]
   lam=2.4142  eR=[0.816 0.577 0.   ]  eL=[0.577 0.816 0.   ]
   lam=1.0     eR=[0. 0. 1.]           eL=[0. 0. 1.]
   lam=-0.4142 eR=[0.816 -0.577 0.]    eL=[-0.577 0.816 0.]
C.4b [[0,1],[1,1]]  colsum [1 2]
   lam=1.618  eR=eL=[0.526 0.851]
   lam=-0.618 eR=eL=[0.851 -0.526]
C.4c 4x4  colsum [2 1 1 2]
   lam=1.618       eR=eL=[0.602 0.372 0.372 0.602]
   lam=0.5+0.866i  eR=[0.25+0.433i, -0.5, 0.5, -0.25-0.433i]
   lam=0.5-0.866i  eR=[0.25-0.433i, -0.5, 0.5, -0.25+0.433i]
   lam=-0.618      eR=eL=[-0.372 0.602 0.602 -0.372]
C.5a / C.6 [[0,.38],[1,.62]]  colsum [1 1]
   lam=1     eR=[0.355 0.935]  eL=[0.707 0.707]
   lam=-0.38 eR=[0.707 -0.707] eL=[0.935 -0.355]
C.5b / C.6 3x3  colsum [1 1 1]
   lam=1              eR=[0.145 0.414 0.899]  eL=[0.577 0.577 0.577]
   lam=-0.23+0.3288i  eR=[-0.315-0.45i, 0.63, -0.315+0.45i]
   lam=-0.23-0.3288i  eR=[-0.315+0.45i, 0.63, -0.315-0.45i]
Q2 归一化：raw eR=[-0.1447,-0.4135,-0.8989] sum=-1.4572
          pi = [0.0993 0.2838 0.6169]  sum=1.0
```

---

## §E 原文自身问题（本块发现 5 处，正文相应位置标 †）

1. **书 592（PDF 604）式 (50.4) 的 $d = K/S$ 不是整数**：$\tau$ 定义在 $d = 1,2,\dots,(K/S)-1$ 与 $d = K/S$ 上，但 $K/S$ 一般非整数（图 50.2 自己的参数就是 $10000/244.121 = 40.96$）。度数必须是整数，故实现时必须取 $\lfloor K/S\rfloor$ 或 $\lceil K/S\rceil$，而原书从未说明取哪一个；两种取法给出的 $Z$ 差约 $O(1/S)$，对 $S = 244$ 可忽略，但对 $S = 10$（图 50.4 上图）就不小。†
2. **书 595（PDF 607）练习 50.11 的 `just a little below 1/2` 严重低估**：$\prod_{j\ge1}(1-2^{-j})$ 的真值是 $0.288788$，比 $1/2$ 低 **42%**，不是「略低于」。只有 $K=1$ 时正好是 $1/2$（$K=2$ 是 $0.375$）。†
3. **书 599（PDF 611）式 (A.7) 把积分上限与积分变量写成同一个 $z$**：$\Phi(z)\equiv\int_{-\infty}^{z}\exp(-z^{2}/2)/\sqrt{2\pi}\,\mathrm{d}z$，右端的 $z$ 应为哑变量 $u$。书内其他处（(A.1) 的 $\sum_n$）都遵守「自由变量与范围同名」的习惯，此处是同一个习惯的**越界使用**。†
4. **书 592（PDF 604）图 50.2 图注 `τ is largest at d = 1 and d = K/S` 未给两者差距**：实算 $\tau(1) = S/K = 0.0244$、$\tau(K/S) = (S/K)\ln(S/\delta) = 0.2072$，**差 8.5 倍**，图上两根竖条高度不同阶。只说「都最大」会让读者以为二者等高。†
5. **书 605（PDF 617）$GF(4)$ 的乘法例子跳步**：原文 `B·B = x^2 + (1+1)x + 1 = x = A` 从 $x^{2}+1$ 直接跳到 $x$，省略了「再对 $x^{2}+x+1$ 取模」这一步（$x^{2}+1 \equiv -x \equiv x$）。按字面读会得出「$x^{2}+1 = x$」。†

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
| 书 578 图 48.6 三种线型归属（需 `get_pixmap(dpi=200)` 渲染后逐边判色） | 不属本块页域，未触及，**仍待办** |

**本块新增待办（2 条）**

- **书 592-593（PDF 604-605）图 50.2 与图 50.3 的曲线形状**：若要复原，需把两页渲染成 PNG 后逐点读曲线。当前以解析表代替（§D2、复算附录 B/C），**信息不损**（曲线由 (50.3)(50.5) 唯一决定），优先级低。
- **书 608（PDF 620）表 C.4 的两列复特征向量**：原表按 $0.9\mathrm{i}$（近似）给出的复向量不满足 $A_{3}e=\lambda e$。若确认原书是否另有约定（例如 $e_{L}$ 与 $e_{R}$ 的复共轭配对是否标反），需查 CUP 2003 印本原页。优先级低（特征值已全部复核通过）。

---

## 给下一块的章节建议（p621-640，书 609-628）

- **本块末页书 608 是 §C.3 微扰论的起始一行**（`Perturbation theory is not used in this book...`），下一块首页（书 609）必然接着 §C.3 的推导。**逐页抽页眉自证**：附录 C 尚未结束，页眉仍应是 `C — Some Mathematics`（偶页）与 `C.3: Perturbation theory`（奇页）。
- 附录 C 之后大概率是**附录 D 或索引（Bibliography / Index）**——注意书的末段体例：附录用 `A`/`B`/`C` 字母，其后可能是 `Bibliography`（无字母编号）与 `Index`。**这两类页的页眉极可能抽不到章号/节号**，判据仍是页码奇偶 + 页脚页码 + 是否连续正文。
- 若进入 Index，**Index 不逐条翻译**（体例：只译标题与页码说明，条目保留原样），并要在 §D 里声明「索引页属不可复原/不译」。
- §C.3 微扰论与第 24 章（Markov chain 收敛）、第 29 章（同）强相关；本块已把 (C.5) 双正交性与「不变分布必须归一化」两处纪律钉住，下一块可以直接引用。
- 上游复算基准里 `(353)_8 = 11101011`、`(x/\sigma)` 到 dB 的 $2R$ 因子、`H_2(0.11)=0.5`、`1.6679880978201e13` 等在本块**均未用到**（本块是第 50 章 + 三个附录，与第 47-49 章无直接数值交叉）。
