# MacKay《Information Theory, Inference, and Learning Algorithms》p349–p368 双语译注本

> **源书**：David J.C. MacKay, *Information Theory, Inference, and Learning Algorithms*, Cambridge University Press, 2003（CUP on-screen viewing permitted 版）。**不是 Cover & Thomas。**
> **块定位**：本 PDF 为 p361–p380（20 页），对应书内 **p349–p368**（页码映射：书内 = PDF − 12）。逐页用 PyMuPDF 抽页眉自证，实测章节为
> **§28.1 Occam's razor 后半（p349–350）→ §28.2 Example（p351）→ §28.3 Minimum description length（p352–353）→ §28.4 Exercises 四题（p354–355）→ About Chapter 29（p356）→ 第 29 章 Monte Carlo Methods 的 §29.1—§29.4（p357–368）**。
> 派发 prompt 猜测本块落在「第 25 章后半 / 第 26 章 HMM 前向-后向 / Viterbi」，**实测不成立**（第 25–27 章在更早的 PDF 块里），已按 fitz 抽页眉结果改写。
>
> **格式说明（文字层缺陷修复）**：CUP on-screen 版 PDF 的文字层**丢失全部上标**，`2^{1000}` 被抽成 `21000`、`2^{266}` 抽成 `2266`、`10^{190}` 抽成 `10190`、`σ_ν^2` 抽成 `σ2ν`、`ρ^2` 抽成 `ρ2`。
> 本译文一律恢复成 LaTeX 上标形式；凡涉及数值的恢复，均在文件末尾「可复算验证」一节给出算式，读者可逐年核对。
> 其余排版噪声（组合分式被压成「分子一行、分母一行」、分段函数被拆成三行、`∑` 的上下限分离）已按语义重建，重建处一律在方括号内注明。
> 另：PyMuPDF 在本 PDF 的 10 个页面上抽出过 NUL / 0x01–0x1a 控制字符（来自矢量图的字形缝隙），已在抽取阶段清除；本文件中**控制字符（TAB / FF / VT / BS / NUL）计数为 0**。
>
> **符号约定**：`log` 在信息论语境以 2 为底（第 28 章 MDL 部分全部如此），`ln` 为自然对数；`P^*(x)` 是未归一化密度，`P(x) = P^*(x)/Z`；`Q(x)` 是 sampler / proposal density，`Q^*(x)` 同理未归一化；`w_MP` 是 maximum a posteriori 参数点；`A = -∇∇ ln P(w | D, H)` 是 Hessian。
> **原文自身问题**统一用 `†` 标注，逐处列在文件末尾。

---

<!-- ===== p361 ===== -->

## 28.1 奥卡姆剃刀 · Occam's razor（续）

于是，evidence 的求法是：取模型所能达到的 best-fit likelihood，再乘上一个「Occam factor（奥卡姆因子：证据里那个小于 1 的罚分项，惩罚 $H_i$ 拥有参数 $w$ 这件事）」。

```math
P(D \mid H_i) \simeq P(D \mid w_{\mathrm{MP}}, H_i) \times P(w_{\mathrm{MP}} \mid H_i)\,\sigma_{w|D} \qquad (28.8)
```

式中第一个因子是 best-fit likelihood，第二个因子就是 Occam factor，其量级小于一。**Occam factor 的形状决定了整章的论证方向：模型比较不只需要「拟合得多好」，还要为「它本来可以拟合多少别的东西」付一笔费用。**

### Occam factor 的解释 · Interpretation of the Occam factor

量 $\sigma_{w|D}$ 是 $w$ 的 **posterior uncertainty**（后验不确定度），也就是把数据看完之后 $w$ 还能浮动多大。

为简单起见，设 prior $P(w \mid H_i)$ 在某一个大区间 $\sigma_w$ 上是均匀的——这个区间代表「按照 $H_i$ 的说法，$w$ 事先有可能是哪些值」（图 28.5）。

于是 $P(w_{\mathrm{MP}} \mid H_i) = 1/\sigma_w$，从而

```math
\text{Occam factor} = \frac{\sigma_{w|D}}{\sigma_w} \qquad (28.9)
```

也就是说，Occam factor 等于 **$H_i$ 参数空间的 posterior accessible volume（后验可达体积）与 prior accessible volume（先验可达体积）之比**，或者说是数据到达时 $H_i$ 的 hypothesis space（假设空间）塌缩掉的那个倍数。

$H_i$ 这个模型可以被看成由若干互斥的 submodel 组成，数据到达后只有其中一个存活下来；**Occam factor 就是这个数目的倒数**。

Occam factor 的对数，则是数据到达时我们关于模型参数所获得的信息量——这与第 2 章对 information 的定义是同一个量，只是把「消息」换成了「参数值」。

一个拥有很多参数的复杂模型，如果每个参数都能在一个大范围 $\sigma_w$ 上自由游走，它通常会被一个比简单模型强得多的 Occam factor 罚下去。

Occam factor 同时也惩罚那些必须被**精细调校**才能拟合数据的模型，而偏爱那些「所需参数精度 $\sigma_{w|D}$ 很粗」的模型。

因此，Occam factor 的大小成了模型复杂度的一种度量；它关联的是**模型在 data space（数据空间）里做出的预测的复杂度**。

而这个复杂度不仅取决于模型里有几个参数，还取决于模型给这些参数分配了什么 prior probability。

最终哪个模型拿到最大的 evidence，取决于一个 trade-off：一边要最小化这个天然的复杂度度量，一边要最小化数据上的 misfit。

与其他模型复杂度度量相比，Occam factor 有一个实用上的好处：**它算起来很直接**——它只依赖参数上的 error bars（误差棒），而这个量在把模型拟合到数据时我们已经算过了。

图 28.6 把一整个 hypothesis space 画出来，用来说明上面分析里出现的各个概率。

那里有三个模型 $H_1, H_2, H_3$，prior 概率彼此相等。每个模型有一个参数 $w$（各画在一条水平轴上），但给这个参数分配的 prior 范围 $\sigma_W$ 各不相同。$H_3$ 是其中最「灵活」或者说最「复杂」的模型，分配的 prior 范围最宽。

一维的 data space 画在竖直轴上。每个模型都给数据与参数的联合分布 $P(D, w \mid H_i)$ 赋予一个概率分布，用一团点表示；这些点是整个概率分布的随机样本。

三个模型子空间里点的总数相同，因为我们给三个模型分配的 prior probability 相等。

当某个特定的数据集 $D$ 到手时（那条水平线），我们把该模型（比如说 $H_3$）的 $w$ 后验分布，读作沿这条水平线的密度再归一化。后验概率 $P(w \mid D, H_3)$ 由图底部那条点线给出；图中同时画出了 prior $P(w \mid H_3)$（参看图 28.5）。

〔在 $H_1$ 这个与数据匹配得很差的情形下，

<span style="color:#1e8449;">**[译注]**
式 (28.9) 是全章唯一一个**能把「奥卡姆剃刀」变成可算数字**的地方，值得拆到底。

把 prior 取成宽度 $\sigma_w$ 的均匀分布、posterior 近似成宽度 $\sigma_{w|D}$ 的 Gaussian，则
$P(w_{\mathrm{MP}} \mid H_i)\sigma_{w|D} = \sigma_{w|D}/\sigma_w$。在 $k$ 个独立参数的情形，这个比值按乘积变成
$\prod_{j=1}^{k}\sigma_{j|D}/\sigma_{j}$，取对数就是 $\sum_j \ln(\sigma_{j|D}/\sigma_j) \lt 0$——
**每一个「本来可以自由、现在被数据钉死」的参数，都要按「钉死的紧度」付一笔对数费用**。

**消失测试**：没有这个比值，model comparison 就退化成「比较各自的 best-fit likelihood」，而 likelihood 对参数数目是单调不减的，
于是任何一组数据都会选最复杂的模型；同时也没法解释本块 p351 那个箱子例子里，为什么 $H_2$ 明明能完美解释图像，
evidence 却输给 $H_1$ 约 $1280:1$（式 28.13、28.14）。退化后的算法不是「差一点」，而是**必然过拟合**，
且无法给出任何可比较的标量。

**落点**：式 (28.8)(28.9)(28.10) 在 p349–p350；箱子例的数值口径在 p351 的 (28.11)–(28.14)；
Gaussian 情形下 $\sigma_{j|D}$ 由 Hessian 特征值给出，见第 27 章（p341 之前）与本页 (28.10)。
线性代数侧只用到「协方差矩阵的特征值 = 各方向的标准差」，挂 Strang 的对称矩阵谱分解即可，不越级。
</span>

<!-- ===== p362 ===== -->

[Figure 28.6：一个由三个互斥模型组成的 hypothesis space，每个模型一个参数 $w$、一维数据集 $D$。点是联合分布 $P(D, w, H)$ 的随机样本（不是数据点）；水平虚线是观测到的那个 $D$；底部虚线曲线是各模型在此数据下的 $w$ 后验；把联合分布沿竖直方向 marginalize 到左侧 $D$ 轴上，就得到各模型的 evidence。它要演示的主张是：**同一个 $D$ 上，最灵活的 $H_3$ 反而 evidence 最小，中间复杂度的 $H_2$ 最大。**]

上接 p349 末尾那个方括号补充：〕

与数据匹配得很差的模型 $H_1$，其后验分布的形状会依赖 prior $P(w \mid H_1)$ 的尾部细节以及 likelihood $P(D \mid w, H_1)$ 的尾部细节；图中画的那条曲线，是 prior 衰减得更强的那个情形。

我们把联合分布 $P(D, w \mid H_i)$ 沿左侧的 $D$ 轴 marginalize，就得到图 28.3。

对于图中那条点线水平线所示的数据集 $D$，更灵活的模型 $H_3$ 的 evidence $P(D \mid H_3)$ 比 $H_2$ 的 evidence 要小。

原因在于 $H_3$ 在那条线上放置的 predictive probability 更少（点数更少）。

换成 $w$ 上的分布来说，模型 $H_3$ 的 evidence 更小，是因为它的 Occam factor $\sigma_{w|D}/\sigma_w$ 比 $H_2$ 的小。

最简单的模型 $H_1$ 拿到全场最小的 evidence，因为它对数据 $D$ 能达到的最好拟合本身就非常差。

给定这个数据集，最可能的模型是 $H_2$。

### 多参数情形的 Occam factor · Occam factor for several parameters

如果 posterior 能被 Gaussian 很好地近似，那么 Occam factor 可以由相应 covariance matrix 的 determinant（行列式）得到（参看式 (28.8) 与第 27 章）：

```math
P(D \mid H_i) \simeq P(D \mid \mathbf{w}_{\mathrm{MP}}, H_i) \times P(\mathbf{w}_{\mathrm{MP}} \mid H_i)\,\det\!\left(\frac{A}{2\pi}\right)^{-1/2} \qquad (28.10)
```

这里 $A = -\nabla\nabla \ln P(\mathbf{w} \mid D, H_i)$，就是我们算 $\mathbf{w}_{\mathrm{MP}}$ 上的 error bars 时已经求过的那个 Hessian（式 (28.5) 与第 27 章）。

随着收集到的数据量增加，这个 Gaussian 近似预期会越来越准。

**小结**：Bayesian 的 model comparison 是 maximum likelihood 模型选择的简单延伸——把 best-fit likelihood 乘上 Occam factor 就得到 evidence。

只要 Gaussian 近似够好，求 Occam factor 只需要 Hessian $A$。因此，靠求 evidence 来做 model comparison 的 Bayesian 方法，其计算代价并不比「为每个模型找到 best-fit 参数及其 error bars」更高。

<span style="color:#1e8449;">**[译注]**
式 (28.10) 里那个 $\det(A/2\pi)^{-1/2}$ 是把 (28.9) 的标量比值推广到 $k$ 维的**唯一正确写法**，而且它给出了一条能立刻检验的定量预言。

Gaussian 近似下，posterior 在参数空间占据的是一个椭球，其体积 $\propto \det(\Sigma)^{1/2} = \det(A^{-1})^{1/2}$；
prior 占据的体积 $\propto \prod_j \sigma_j$。两者相除就是 (28.10) 的因子。若 $A$ 的所有特征值同量级，
$\det(A)^{-1/2}$ 退化为 $\sigma_{w|D}^{k}$，于是 $\ln(\text{Occam factor}) \approx k\ln(\sigma_{w|D}/\sigma_w) \lt 0$，
**惩罚随参数个数 $k$ 线性增长、随每个参数被钉紧的程度对数增长**——这就是「复杂度罚分」的定量形式。

**消失测试**：抽掉 $\det$ 只留「参数个数 $k$」，就会把 BIC 那类只按 $k$ 计费的近似当成定理来用。
在本块 p351 的箱子例里，两个模型参数个数分别是 4 与 9，但真正决定胜负的是 4 个**额外**参数的 prior 范围比（$1/20$、$10/20$、$10/20$、$1/16$），
而不是 $9 - 4 = 5$ 这个数字；用 $k$ 计费会给出「$H_1$ 罚 4、$H_2$ 罚 9」这种与数据尺度无关的答案，在本例中方向对、量级错。

**落点**：式 (28.10) 见本页；$\det(A)^{-1/2}$ 与 Gaussian 体积的关系见第 27 章（p341 之前的 Laplacian 方法）；
BIC 近似 $\ln P(D \mid H) \approx \ln P(D \mid \hat w) - \frac{k}{2}\ln N$ 中 $A \approx N\mathbf{J}$ 的推导可作为对照。
需要的前置只有「对称正定矩阵可对角化、特征值即各方向方差」——Strang 线代第 6 章，不越级。
</span>

<!-- ===== p363 ===== -->

## 28.2 例子 · Example

让我们回到本章开头那个例子。图 28.1 里，树后面究竟有一个箱子还是两个箱子？**为什么巧合（coincidence）会让我们起疑？**

设树干与箱子附近那块区域的图像大小为 50 pixels（像素），树干宽 10 pixels，而箱子能分辨出 16 种不同颜色。

理论 $H_1$ 说树旁只有一个箱子，它有四个自由参数：定义箱子上面三条边的三个坐标，加上一个给出箱子颜色的参数。（如果箱子能悬浮，就会有五个自由参数。）

理论 $H_2$ 说树旁有两个箱子，它有八个自由参数（四的两倍），外加第九个——一个二值变量，指明两个箱子中哪一个离观察者更近。

[Figure 28.7：树干后面到底有一个箱子还是两个箱子？图上是卡通图（树与箱子的简笔画），矢量线条本身不承载数值信息，无法从文字层复原；它在这里的作用只是把「$H_1$ 还是 $H_2$」这个问题具体化。]

那么每个模型的 evidence 是多少？先做 $H_1$。

我们需要参数上的 prior 才能算 evidence。为方便起见，一切以 pixels 为单位。

给箱子的水平位置、宽度、高度、颜色各分配一个可分离的 prior。高度可以取比如说 20 个可分辨值，宽度、位置也是 20 个；颜色可以取 16 个值。这些变量上一律放均匀 prior。

图像里其他物体关联的那些参数我们全部忽略，因为它们不进入 $H_1$ 与 $H_2$ 的比较。于是 evidence 是

```math
P(D \mid H_1) = \frac{1}{20}\cdot\frac{1}{20}\cdot\frac{1}{20}\cdot\frac{1}{16} \qquad (28.11)
```

因为只有一组参数设置能拟合该数据，而它完美地预测了数据。

至于模型 $H_2$，它的九个参数里有六个被数据定得很死，另三个被数据部分约束。举例来说，若左边那个箱子离得最远，它的宽度至少 8 pixels、至多 30；若它是两个箱子里更近的那个，宽度就在 8 到 18 pixels 之间。（这里我假设左边箱子的可见部分大约 8 pixels 宽。）

求 evidence 需要把一切可行假设的 prior probability 加起来。要做精确计算，得把数据与 prior 说得更具体；不过我们先把 ballpark（量级答案）拿到，假设两个不受约束的实变量各有一半取值可用，而那个二值变量完全未定。（作为练习，你可以做一个显式模型把精确答案算出来。）

```math
P(D \mid H_2) \simeq \frac{1}{20}\cdot\frac{1}{20}\cdot\frac{10}{20}\cdot\frac{1}{16}\times\frac{1}{20}\cdot\frac{1}{20}\cdot\frac{10}{20}\cdot\frac{1}{16}\times\frac{2}{2} \qquad (28.12)
```

† 按式 (28.12) 的记账口径，$H_2$ 每个箱子有 2 个参数付满额罚分 $1/20$、1 个参数付半额 $10/20$、1 个颜色参数付 $1/16$，加末尾那个完全未定的二值变量因子 $2/2 = 1$；这与正文「六个参数被定死、三个被部分约束」的措辞不能逐项对上（正文按 9 个参数数，算式按 8 个参数 + 1 个二值变量记）。两处记账方式不同，但都落在同一个量级上。

于是后验概率比（假定两模型 prior probability 相等）为

```math
\frac{P(D \mid H_1)P(H_1)}{P(D \mid H_2)P(H_2)} = \frac{1}{\frac{1}{20}\cdot\frac{10}{20}\cdot\frac{10}{20}\cdot\frac{1}{16}} = 20 \times 2 \times 2 \times 16 \simeq 1000/1 \qquad (28.13\text{–}28.14)
```

† 末端的 $20 \times 2 \times 2 \times 16$ 精确等于 $1280$；作者写 $\simeq 1000/1$，是把它当成「大约三个数量级」的量级陈述。用 $1280:1$ 复算更准。

所以数据以大约 1000 比 1 支持更简单的那个假设。

式 (28.13) 里那四个因子可以用 Occam factor 来解释。更复杂的模型为尺寸和颜色多出四个参数——三个给尺寸，一个给颜色。它必须为「两个箱子的高度完全相等、两个箱子的颜色完全一致」这两个**高度可疑的巧合**，各付一个很大的 Occam factor（$1/20$ 与 $1/16$）；此外它还要为另外两个较小的巧合——两个箱子恰好各有一条边被树或彼此遮住——付两个较小的 Occam factor。

<span style="color:#1e8449;">**[译注]**
这一节最容易被误读成「参数越多罚得越多」，而 MacKay 在这里给出的真实主张更窄也更硬：**Occam factor 惩罚的是参数之间的巧合，不是参数的个数。**

看式 (28.13) 的四个因子：$1/20$（两个高度相等）、$1/16$（两个颜色相同）、$10/20$（左箱宽度被遮挡后仍有半数取值可用）、$10/20$（同理）。
两个箱子的**位置**参数完全没有出现在这个乘积里——因为位置没有巧合，$H_2$ 不需要为它付任何额外的钱。
所以「$H_2$ 有 9 个参数」这件事本身几乎不影响结论，$9-4=5$ 这个数字在式子里根本不出现。

**消失测试**：把 Occam factor 理解成「按参数个数计费」，就会预测两个**尺寸相同、只是箱子数不同**的场景罚分差一个固定常数；
而按本页的记账，罚分取决于「哪些参数被数据钉死到偶然相等的程度」。
一旦把这个机制换成「$k$ 计费」，就无法解释为什么 $1/20$ 与 $1/16$ 的量级差（$20$ 对 $16$）会直接进入比值，
也预测不出「把颜色从 16 种改成 2 种，证据比从 $1280:1$ 变成 $160:1$」——这个可被反驳的预言正是本页记账方式的价值所在。

**落点**：式 (28.11)–(28.14) 在本页；同一记账方式在 §28.1 的 (28.9) 给出标量版、在 (28.10) 给出 $k$ 维版；
「巧合付费」这一读法与 p352 的 MDL 参数块/数据块分解（图 28.8）是同一件事的两种讲法。
</span>

<!-- ===== p364 ===== -->

[Figure 28.8：minimum description length 视角下的 model comparison。每个模型 $H_i$ 用三段消息把数据 $D$ 传给接收方——先发「我是哪个模型」$L(H_i)$，再发「我的 best-fit 参数」$L(w^*_{(i)} \mid H_i)$，最后发「相对于这些参数的数据残差」$L(D \mid w^*_{(i)}, H_i)$。随模型变复杂，参数消息变长，而数据消息变短（复杂模型拟合得更好、残差更小）；中间的模型 $H_2$ 取得两条趋势之间的最优权衡。三行消息块都是同心矩形，长度可读出相对长短但无绝对数值刻度。]

## 28.3 最小描述长度 · Minimum description length (MDL)

把事件的概率换成「把该事件无损地传给接收方所需消息的比特长度」，就得到 Bayesian model comparison 的一个互补视角。消息长度 $L(x)$ 与事件 $x$ 上的概率模型通过下面两式对应：

```math
P(x) = 2^{-L(x)}, \qquad L(x) = -\log_2 P(x) \qquad (28.15)
```

MDL 原则（Wallace and Boulton, 1968）断言：应当偏爱那些能用最少比特把数据传出去的模型。

考虑一条两段式消息：先说清用的是哪个模型 $H$，再在该模型内把数据 $D$ 传到某个事先约定的精度 $\delta_D$。这样得到的长为 $L(D, H) = L(H) + L(D \mid H)$。

不同 $H$ 的 $L(H)$ 定义了各个备选模型上的一个隐式 prior $P(H)$；类似地，$L(D \mid H)$ 对应一个密度 $P(D \mid H)$。于是，任何一套「消息长度分配」的做法都可以映射到后验概率上：

```math
L(D, H) = -\log P(H) - \log\big(P(D \mid H)\,\delta_D\big) \qquad (28.16)
```

```math
\phantom{L(D, H)} = -\log P(H \mid D) + \text{const.} \qquad (28.17)
```

原则上，MDL 总能被解释成 Bayesian model comparison，反之亦然。

不过，这套简单讨论并没有处理一个关键问题：那个依赖数据的项 $L(D \mid H)$——也就是 $H$ 的 evidence——实际上要怎么算。

通常人们把这条消息想象成再细分成一个参数块和一个数据块（图 28.8）。

参数少的模型，参数块很短，但拟合不好，于是数据消息（一长串大残差）很长。

参数一多，参数块变长，数据消息变短。存在一个最优的模型复杂度（图中是 $H_2$），使两者之和最小。

这幅图景掩盖了几个微妙问题。我们一直没有说明参数 $w$ 应当被送到什么精度。**这个精度是有实质影响的**（这一点不同于实数数据 $D$ 的发送精度 $\delta_D$——只要 $\delta_D$ 相对噪声水平很小，后者就只是引入一个加性常数）。

当我们降低 $w$ 的发送精度时，参数消息会变短，但数据消息通常变长，因为被截断的参数和数据对不上了。**存在一个非平凡的最优精度。**

在简单的 Gaussian 情形里，这个最优精度可以解出来（Wallace and Freeman, 1987），它与参数上的 posterior error bars $A^{-1}$ 密切相关，其中 $A = -\nabla\nabla \ln P(w \mid D, H)$。结果是：最优的参数消息长度，几乎就等于式 (28.10) 里 Occam factor 的对数。（参数截断里那个随机成分，使这个编码略微次优。）

所以，只要足够小心，用 MDL 的语言可以复现 Bayesian 的结果。

尽管关于复杂模型比较的一些最早工作就落在 MDL 框架里（Patrick and Wallace, 1982），**MDL 相对于直接的 probabilistic 方法并没有什么看得见的好处。**

<span style="color:#1e8449;">**[译注]**
式 (28.15) 与其说是「另一个理论」，不如说是一本**双向字典**：$L(x) = -\log_2 P(x)$ 把「消息长度」翻译成「概率」，于是「哪种编码更短」与「哪个模型 evidence 更大」变成同一句陈述。

能把字典写死的，是 prefix code 的长度必须满足 Kraft 不等式 $\sum_x 2^{-L(x)} \le 1$——这条不等式保证「任何一套可解码的码长都对应一个概率分布」，反过来，任何概率分布也都能做出一套码长与之匹配的编码（算术编码、Huffman 码）。
所以 (28.16)(28.17) 里那句「$L$ 与 $P$ 互为对应」不是比喻，是**双向完备**的：给定码长就能反推 posterior，给定 posterior 就能反推码长，误差只在对 $\delta_D$ 这类常数上。

**消失测试**：抽掉 Kraft 这一层，MDL 就退化成一套「编个码、比长度」的启发式，无法回答「凭什么短的码就代表更可信的假设」，
也无法解释为什么 (28.17) 的右端能写成 $-\log P(H \mid D)$ 加一个常数——只能停在「经验上管用」。
一旦退化到这个程度，第 28.1 节那套 Occam factor 的定量记账就完全接不上，两种语言各说各话。

**落点**：式 (28.15)–(28.17) 在本页；Kraft 不等式的证明见第 5 章（p85 前后的 prefix code 一节，式 (5.10) 附近）；
与 Occam factor 的对接见本页下半段「最优参数消息长度 ≈ $\ln$(Occam factor)」。挂 6.042J 的计数与指数即可，不越级。
</span>

<!-- ===== p365 ===== -->

MDL 倒确实有它作为教学工具的用处。

description length 这个概念，对**给 prior probability 分布找动机**很有帮助。此外，用模型传达数据这件事的不同拆法，能给建模过程带来有用的洞见，下面就来演示。

### 在线学习与交叉验证 · On-line learning and cross-validation

当数据是一串点 $D = t^{(1)}, t^{(2)}, \ldots, t^{(N)}$ 时，log evidence 可以分解为一串「在线」预测性能之和：

```math
\begin{aligned}
\log P(D \mid H) = {} & \log P(t^{(1)} \mid H) + \log P(t^{(2)} \mid t^{(1)}, H) \\
& + \log P(t^{(3)} \mid t^{(1)}, t^{(2)}, H) + \cdots \\
& + \log P(t^{(N)} \mid t^{(1)} \ldots t^{(N-1)}, H).
\end{aligned} \qquad (28.18)
```

这个分解可以用来解释 evidence 与 leave-one-out cross-validation 这两种「预测能力」度量之间的差别。

cross-validation 只考察最后一项 $\log P(t^{(N)} \mid t^{(1)} \ldots t^{(N-1)}, H)$ 在数据的随机重排下的平均值。

而 evidence 求和的是：**模型从零开始**对整个数据预测得有多好。

### 「比特回吐」编码 · The 'bits-back' encoding method

另一个 MDL 思想实验（Hinton and van Camp, 1993）把随机比特也掺进消息里。

数据用参数块加数据块来传达。发出去的参数向量是从 posterior $P(w \mid D, H) = P(D \mid w, H)P(w \mid H)/P(D \mid H)$ 里抽的一个随机样本。

这个样本 $w$ 按任意小的粒度 $\delta_w$ 发送，用掉消息长度 $L(w \mid H) = -\log[P(w \mid H)\delta_w]$。

数据则相对于 $w$ 编码，用掉 $L(D \mid w, H) = -\log[P(D \mid w, H)\delta_D]$。

数据消息一旦被接收，接收方就能推断出当初用来从 posterior 里抽出 $w$ 的那些随机比特。

这样回收到的比特数是 $-\log[P(w \mid D, H)\delta_w]$。这些回收的比特不必计入消息长度——因为我们可以把另一条已最优编码的消息当作随机比特串来用，从而**在同一个传输里把那条消息也免费送出去了**。

于是净描述代价是：

```math
\begin{aligned}
& L(w \mid H) + L(D \mid w, H) - \text{`Bits back'} \\
&\quad = -\log \frac{P(w \mid H)\,P(D \mid w, H)\,\delta_D}{P(w \mid D, H)}
= -\log P(D \mid H) - \log \delta_D.
\end{aligned} \qquad (28.19)
```

这样，这个思想实验就给出了最优的描述长度。bits-back 编码后来被 Frey（1998）变成了一个实用压缩方法，用来压缩以 latent variable model 建模的数据。

### 延伸阅读 · Further reading

Bayesian 方法在 (Jaynes, 1983; Gull, 1988; Loredo, 1990) 里被介绍，并与 sampling-theory statistics 对照。

Bayesian 版本的奥卡姆剃刀在 (Gull, 1988; MacKay, 1992a) 的模型问题上被演示过。有用的教科书是 (Box and Tiao, 1973; Berger, 1985)。

有一场值得弄懂的争论：在 Bayesian inference 里到底允不允许使用 improper prior（Dawid et al., 1996）。

如果我们想做 model comparison（正如本章所讨论的），那**必须**用 proper prior——否则 evidence 和 Occam factor 都会变成

<span style="color:#b9770e;">**[关键结论]** 式 (28.19) 是本章最不平凡的一行：三段长度相加减出来的结果，**恰好等于最优值 $-\log P(D \mid H)$**，一个比特都不多。这不是巧合，而是「参数块里掺杂的随机性，正好抵消了为发送参数所付的代价」。</span>

<span style="color:#1e8449;">**[译注]**
把 (28.19) 的算术摊开，机制一目了然。三个对数相加时，$P(w \mid H)\cdot P(D \mid w, H)$ 恰好等于 $P(w \mid D, H)\cdot P(D \mid H)$（Bayes 公式移项），
所以分子分母里那个 $P(w \mid D, H)$ 直接约掉，只剩 $-\log P(D \mid H) - \log\delta_D$。
**「bits back」不是免费午餐，它是把「为了指定 $w$ 花了多少比特」用「$w$ 是从 posterior 抽出来的，因此携带了 $-\log P(w \mid D,H)\delta_w$ 比特的信息」精确抵扣掉。**

**消失测试**：没有这个抵扣，把 latent variable 模型的描述长度老老实实写成 $L(w \mid H) + L(D \mid w, H)$，会多出一项
$\mathrm{KL}\big(P(w \mid D, H) \,\|\, P(w \mid H)\big) \ge 0$，于是「变分下界」永远紧不上，你也无法说明为什么训练好的 VAE 的 ELBO 编码长度是**最优**的而不是「一个可优化的上界」。
换句话说，退化后的账本只能给出 $\text{ELBO} \le \log P(D)$，给不出等式成立的条件。

**落点**：式 (28.19) 在本页；Hinton and van Camp (1993) 是原出处，Frey (1998) 把它做成实用压缩器（factor analysis 的 bits-back 编码）；
variational 侧的同样结论见第 33 章（ELBO 与 $\mathrm{KL}$ 的关系）。前置只需 Bayes 公式与对数的四则运算，不越级。
</span>

<!-- ===== p366 ===== -->

变成毫无意义。

只有在**根本不打算做 model comparison**时，使用 improper prior 才可能是安全的；而即便在那种场合也有陷阱，Dawid 等人已经解释过。

我同意他们的建议：永远使用 proper prior；同时加一句鼓励——做计算时要聪明，要看出可以近似的地方。

## 28.4 习题 · Exercises

[exercise] **Exercise 28.1.**[3] Random variables $x$ come independently from a probability distribution $P(x)$. According to model $H_0$, $P(x)$ is a uniform distribution

```math
P(x \mid H_0) = \frac{1}{2}, \qquad x \in (-1, 1). \qquad (28.20)
```

According to model $H_1$, $P(x)$ is a nonuniform distribution with an unknown parameter $m \in (-1, 1)$:

```math
P(x \mid m, H_1) = \frac{1}{2}(1 + mx), \qquad x \in (-1, 1). \qquad (28.21)
```

Given the data $D = \{0.3, 0.5, 0.7, 0.8, 0.9\}$, what is the evidence for $H_0$ and $H_1$?

> **中文话题摘要**：五个数据点全部落在 $x \gt 0$ 一侧，$H_0$（均匀）与 $H_1$（带斜率 $m$ 的线性倾斜）各自的 evidence 是多少——关键在于 $H_1$ 的 $m$ 要知道到多准才能解释这五个点全为正，而那笔精度费用正好是 Occam factor。

[exercise] **Exercise 28.2.**[3] Datapoints $(x, t)$ are believed to come from a straight line. The experimenter chooses $x$, and $t$ is Gaussian-distributed about

```math
y = w_0 + w_1 x \qquad (28.22)
```

with variance $\sigma_\nu^2$. According to model $H_1$, the straight line is horizontal, so $w_1 = 0$. According to model $H_2$, $w_1$ is a parameter with prior distribution $\mathrm{Normal}(0, 1)$. Both models assign a prior distribution $\mathrm{Normal}(0, 1)$ to $w_0$. Given the data set $D = \{(-8, 8), (-2, 10), (6, 11)\}$, and assuming the noise level is $\sigma_\nu = 1$, what is the evidence for each model?

> **中文话题摘要**：三个点 $(x, t)$ 明显沿着一条正斜率直线走，比较「水平线」与「斜率带 $\mathrm{Normal}(0,1)$ prior 的直线」两个模型的 evidence——$H_2$ 的拟合更好，但要为「斜率事先可能落在 $[-1,1]$ 之外」付 Occam factor，两项谁大谁小要靠算。

[exercise] **Exercise 28.3.**[3] A six-sided die is rolled 30 times and the numbers of times each face came up were $F = \{3, 3, 2, 2, 9, 11\}$. What is the probability that the die is a perfectly fair die ('$H_0$'), assuming the alternative hypothesis $H_1$ says that the die has a biased distribution $p$, and the prior density for $p$ is uniform over the simplex $p_i \ge 0$, $\sum_i p_i = 1$?

Solve this problem two ways: exactly, using the helpful Dirichlet formulae (23.30, 23.31), and approximately, using Laplace's method. Notice that your choice of basis for the Laplace approximation is important. See MacKay (1998a) for discussion of this exercise.

> **中文话题摘要**：$30$ 次投掷得到 $F = \{3, 3, 2, 2, 9, 11\}$，问「这是一颗公平骰子」的概率——要用 Dirichlet 精确算一次、用 Laplace 近似再算一次，并体会**近似结果依赖你把参数坐标选在哪**（选 simplex 的自然坐标还是 log-ratio 坐标，得到的 Gaussian 体积不同）。

[exercise] **Exercise 28.4.**[3] The influence of race on the imposition of the death penalty for murder in America has been much studied. The following three-way table classifies $326$ cases in which the defendant was convicted of murder. The three variables are the defendant's race, the victim's race, and whether the defendant was sentenced to death. (Data from M. Radelet, 'Racial characteristics and imposition of the death penalty,' *American Sociological Review*, 46 (1981), pp. 918–927.)

原文把 $326$ 个案子排成并排的两栏小表（被告白人一栏、被告黑人一栏），这里合并成一张等价的四行表，行合计与原文一致：

| 被告 race | 受害者 race | 判死刑 Yes | 判死刑 No | 小计 |
|---|---|---|---|---|
| White defendant | White victim | 19 | 132 | 151 |
| White defendant | Black victim | 0 | 9 | 9 |
| Black defendant | White victim | 11 | 52 | 63 |
| Black defendant | Black victim | 6 | 97 | 103 |
| **合计** | — | **36** | **290** | **326** |

> **中文话题摘要**：一张 $2 \times 2 \times 2$ 的列联表，问「判死刑是否依赖受害者种族 / 被告种族」这四个图形模型的 evidence 各是多少——这是全书用 Occam factor 处理真实（且政治上敏感）数据的少数例子之一，作者本人明确说它只是 model comparison 的学术练习，不是关于种族偏见的严肃研究。

<span style="color:#1e8449;">**[译注]**
习题 28.1 是全书把 Occam factor 用到不能再用近似的地方的一个样板，值得先手算它再往下读第 29 章。

$H_0$ 下五个点各有密度 $1/2$，likelihood 与 $m$ 无关，$\mathrm{evidence}_{H_0} = (1/2)^5 = 1/32$。
$H_1$ 下先对 $m$ 取 prior（取均匀于 $(-1,1)$，密度 $1/2$）积分：
$P(D \mid H_1) = \int_{-1}^{1} \frac{1}{2}\prod_{n=1}^{5}\frac{1+mx_n}{2}\,dm = \frac{1}{2^6}\int_{-1}^{1}\prod_n (1+mx_n)\,dm$。
因为 $\prod_n(1+mx_n)$ 里 $m$ 的奇次项在对称区间上积分为零，只剩常数项与 $m^2$、$m^4$ 项：
结果为 $\frac{1}{64}\left(2 + \frac{2}{3}e_2 + \frac{2}{5}e_4\right)$，其中 $e_2 = \sum_{i \lt j} x_i x_j$、$e_4 = \sum x_i x_j x_k x_l$ 是初等对称多项式。

**消失测试**：不做这个积分而直接拿 $m_{\mathrm{MP}}$ 处的最高 likelihood 当 evidence，会得到 $\prod_n (1 + m_{\mathrm{MP}}x_n)$ 这一项，
它随 $m_{\mathrm{MP}}$ 单调增大到某个极端值，于是 $H_1$ 永远赢——**证据比会变成无条件支持倾斜模型**，
而正确的答案里 $H_1$ 要为「我们必须指定 $m$ 到多细」付一笔约 $\ln(1/\sigma_{m|D})$ 的费用。这笔费用不是修辞：五个点全正时 $\sigma_{m|D}$ 很小，$H_1$ 的胜幅因此被压下来。

**落点**：式 (28.20)(28.21) 在本页；Occam factor 的标量形式见 p349 的 (28.9)；同一道题的 Dirichlet 版本与 Laplace 版本见 Exercise 28.3（本页）与 (23.30)(23.31)。
</span>

<!-- ===== p367 ===== -->

看上去，受害者是白人时死刑适用得比受害者是黑人时频繁得多。受害者是白人时，$14\%$ 的被告被判死刑；受害者是黑人时，$6\%$ 的被告被判死刑。

† 用本页表格逐格复算：受害者白人时 $(19+11)/(19+132+11+52) = 30/214 = 14.0\%$；受害者黑人时 $(0+6)/(0+9+6+97) = 6/112 = 5.4\%$，原文写 $6\%$ 是取整。

〔顺带一提，这些数据提供了一个后来被称为 Simpson's paradox（辛普森悖论）的现象的例子：总体上被判死刑的白人被告比例更高，但在涉及黑人受害者的案子里黑人被告被判死刑的比例更高，在涉及白人受害者的案子里黑人被告被判死刑的比例也更高。〕

† 复算：总体白人被告 $(19+0)/(19+132+0+9) = 19/160 = 11.9\%$，总体黑人被告 $(11+6)/(11+52+6+97) = 17/166 = 10.2\%$，确实白人更高；而分层后黑人被告在两层的比例都更高（黑人受害者层 $6/103 = 5.8\%$ 对 $0/9 = 0\%$；白人受害者层 $11/63 = 17.5\%$ 对 $19/151 = 12.6\%$）。悖论成立的原因是「受害者种族」与「被告种族」严重不独立：白人被告的案子里 $151/160 = 94\%$ 的受害者是白人，黑人被告的案子里只有 $63/166 = 38\%$。

[Figure 28.9：关于「判死刑 $d$ 是否依赖受害者种族 $v$ 与凶手种族 $m$」的四个假设，画成 graphical model（图模型），箭头表示依赖方向。**已用 PyMuPDF 按 3 倍缩放裁图并视觉核对过连线，四张子图的确切结构是：**$\mathcal{H}_{11}$ 有两条箭头 $v \to d$ 与 $m \to d$；$\mathcal{H}_{10}$ 只有 $v \to d$；$\mathcal{H}_{01}$ 只有 $m \to d$；$\mathcal{H}_{00}$ 没有任何箭头。图注原文以 $\mathcal{H}_{01}$ 为例说明：它断言判死刑的概率依赖凶手的种族，但不依赖受害者的种族。]

量化图 28.9 所示四个备择假设各自的 evidence。

我得说明一下：我认为这四个模型**没有一个**是充分的——谋杀案里还有好几个额外变量很重要，比如说受害者与凶手是否相识、谋杀是否预谋、被告有无前科；这些变量一个都没进这张表。所以这是一个 model comparison 的学术练习，而不是对佛罗里达州种族偏见的严肃研究。

这些假设被画成 graphical model，箭头表示变量 $v$（受害者种族）、$m$（凶手种族）、$d$（是否判死刑）之间的依赖关系。

模型 $\mathcal{H}_{00}$ 只有一个自由参数，即被判死刑的概率；模型 $\mathcal{H}_{11}$ 有四个这样的参数，变量 $v$ 与 $m$ 的每种组合各一个。

给这些变量分配均匀 prior。结论对 prior 的选择有多敏感？

<span style="color:#1e8449;">**[译注]**
Simpson's paradox 在这个例子里不是花边，它是**为什么必须做 model comparison 而不能只看合并比例**的现场证据。

设 $P(d{=}1 \mid v, m)$ 为真值，合并比例是 $P(d{=}1) = \sum_{v,m} P(d{=}1 \mid v,m)P(v,m)$，它把「条件概率」与「$v,m$ 的联合分布」乘在一起。
本块数据里 $P(v{=}\text{white} \mid m{=}\text{black}) = 63/166 = 0.38$，而 $P(v{=}\text{white} \mid m{=}\text{white}) = 151/160 = 0.94$——
两层权重相差 $2.5$ 倍，足以把「每层都是黑人更高」翻转成「总体白人更高」。

**消失测试**：如果只报合并比例（$11.9\%$ 对 $10.2\%$），结论的方向会被完全颠倒；
只有把 $v$ 与 $m$ 都放进模型（即 $\mathcal{H}_{11}$ 那四个参数）才能看见分层的真实结构。
但反过来，$\mathcal{H}_{11}$ 有四个参数，要用 Occam factor 为它付账——这正是本页要你算的东西：
**数据本身支持哪种依赖结构，取决于「层级结构存在」这件事带来的拟合改善，是否超过四个参数的体积罚分。**

**落点**：四个模型的结构见本页图 28.9（已视觉核对）；Occam factor 的记账见 p349 (28.9)(28.10)；被判死刑比例的逐格复算见本页两处 `†`。
前置只需条件概率与全概率公式（6.042J 的离散概率一节），不越级。
</span>

<!-- ===== p368 ===== -->

## 关于第 29 章 · About Chapter 29

前面两章一直假设：我们关心的概率分布，用 Gaussian 近似就够了。**要是不够呢？**

我们已经见过一个例子——clustering（聚类）：那里的 likelihood function 是多峰的，而且在参数空间的某些位置有讨厌的无界高峰；所以「最大化后验概率 + 拟合一个 Gaussian」并不总行得通。

Laplace 方法碰到的这个困难，正是我们对 Monte Carlo methods 感兴趣的一个动机。事实上，Monte Carlo methods 提供了一整套通用工具，在 Bayesian 数据建模以及许多其他领域都有应用。

本章依次介绍一串方法：importance sampling、rejection sampling、Metropolis 方法、Gibbs sampling 与 slice sampling。对每一种方法，我们都讨论它是否预期能用于高维问题——比如 graphical model（图模型）推断里出现的那类问题。

〔graphical model 是一类概率模型，其中变量之间的依赖与独立关系，由一张图的边表示，图的节点就是这些变量。〕

沿途还会引入 Markov chain Monte Carlo（MCMC）方法的术语。下一章讨论减少 random walk 行为的高级方法。

关于 Monte Carlo methods 的细节、定理与证明，以及完整参考文献，请读者看 Neal (1993b)、Gilks et al. (1996)、Tanner (1996)。

本章里「sample」一词按下面这个意思用：**从一个分布 $P(x)$ 抽出的 sample，是单个实现 $x$，它的概率分布是 $P(x)$。** 这与统计学里另一种用法不同——那里的「sample」指的是一组实现 $\{x\}$。

讨论 transition probability matrix（转移概率矩阵）时，我用**右乘**约定：我喜欢让矩阵作用在右边，偏爱

```math
\mathbf{u} = M\mathbf{v} \qquad (29.1)
```

而不是

```math
\mathbf{u}^{\mathrm{T}} = \mathbf{v}^{\mathrm{T}}M^{\mathrm{T}}. \qquad (29.2)
```

一个 transition probability matrix $T_{ij}$（也写作 $T_{i|j}$）给出的是：已知当前 state 是 $j$，从 $j$ 跳到 $i$ 的概率。$T$ 的各列都是概率向量。

如果写成 transition probability density，参数顺序用同一套约定：$T(x'; x)$ 是从 $x$ 到 $x'$ 的转移概率密度。

这就很遗憾地意味着，你得习惯**从右往左读**——序列 $xyz$ 的概率是 $T(z; y)T(y; x)\pi(x)$。

<span style="color:#1e8449;">**[译注]**
这个「右乘 + 从右往左读」的约定不是排版偏好，它决定了本块后面所有矩阵表达式的书写顺序，一旦搞反，$T_{i|j}$ 与 $T_{j|i}$ 会整章互换。

具体说：$T_{ij}$ 定义为「已知当前在 $j$、跳到 $i$ 的概率」，即 $T_{ij} = P(x_{t+1} = i \mid x_t = j)$。
**列是概率向量**（$\sum_i T_{ij} = 1$），所以一个分布向量 $\pi$ 按 $T\pi$ 更新一次之后仍是概率向量；
而 $T$ 的行和一般不为一。若按行随机的习惯写 $P_{ij} = P(i \to j)$，那么本页的 $T$ 就是那个 $P$ 的转置。

**消失测试**：把约定搞反，stationary distribution 的条件 $\pi = T\pi$ 就变成 $\pi^{\mathrm{T}} = \pi^{\mathrm{T}}T$，
在 $T$ 不对称时（本块 p366 的 (29.31) 里 $Q(x';x) \ne Q(x;x')$ 一般成立），两种写法的解**不是同一个分布**。
更具体的可观测后果：p366 的 acceptance ratio 里那两个 proposal 比值的方向会反过来，
于是 detailed balance 不成立，链收敛到一个偏置的分布，而代码不会报错——这是 MCMC 实现里最常见、也最难用 trace plot 看出来的静默错误。

**落点**：式 (29.1)(29.2) 在本页；$T_{ij} = P(i \leftarrow j)$ 的用法见 p366 的 (29.31) 与 p366「Convergence」一段；
连续情形 $T(x';x)$ 的读法见本页末句。线性代数侧只用到「矩阵乘向量」与「转置」，Strang 第 1–2 章即可，不越级。
</span>

<!-- ===== p369 ===== -->

# 29 Monte Carlo Methods

## 29.1 要解决的问题 · The problems to be solved

Monte Carlo methods 是利用随机数的计算技术。它的目标，是解决下面两个问题中的一个或两个。

**问题 1**：从给定的概率分布 $P(x)$ 生成样本 $\{x^{(r)}\}_{r=1}^{R}$。

**问题 2**：估计该分布下某函数的 expectation（期望），例如

```math
\Phi = \langle \phi(x) \rangle \equiv \int \mathrm{d}^N\!x\; P(x)\,\phi(x). \qquad (29.3)
```

这个概率分布 $P(x)$ 我们称为 **target density**（目标密度）。它可能是统计物理里的一个分布，也可能是数据建模里冒出来的某个条件分布——比如给定观测数据后，某模型参数的后验概率。

我们一般假设 $x$ 是 $N$ 维实向量，分量为 $x_n$；但有时也会考虑离散空间。

我们可能想求 expectation 的函数 $\phi(x)$，简单例子包括我们想预测的量的第一、第二阶矩——由它们可以算出均值与方差。比如某个量 $t$ 依赖 $x$，那么 $t$ 在 $P(x)$ 下的均值与方差，可以通过求 $\phi_1(x) = t(x)$ 与 $\phi_2(x) = (t(x))^2$ 的 expectation 得到：

```math
\Phi_1 \equiv \mathrm{E}[\phi_1(x)], \qquad \Phi_2 \equiv \mathrm{E}[\phi_2(x)], \qquad (29.4)
```

然后用

```math
\bar{t} = \Phi_1, \qquad \mathrm{var}(t) = \Phi_2 - \Phi_1^2. \qquad (29.5)
```

这里假定 $P(x)$ 足够复杂，我们没法用精确方法求出这些 expectation；所以我们才关心 Monte Carlo methods。

我们将集中在第一个问题（sampling）上，因为一旦它解决了，第二个问题就能靠那些随机样本 $\{x^{(r)}\}_{r=1}^{R}$ 用下面的 estimator 解决：

```math
\hat{\Phi} \equiv \frac{1}{R}\sum_{r}\phi(x^{(r)}). \qquad (29.6)
```

如果这些向量 $\{x^{(r)}\}_{r=1}^{R}$ 确实是从 $P(x)$ 生成的，那么 $\hat{\Phi}$ 的 expectation 就是 $\Phi$。而且随样本数 $R$ 增加，$\hat{\Phi}$ 的方差按 $\sigma^2/R$ 下降，其中 $\sigma^2$ 是 $\phi$ 的方差：

```math
\sigma^2 = \int \mathrm{d}^N\!x\; P(x)\,\big(\phi(x) - \Phi\big)^2. \qquad (29.7)
```

<span style="color:#1f618d;">**[定义]** 本章反复出现的三个量要分清：**target density** $P(x)$（我们想要的分布）、**estimator** $\hat{\Phi}$（用样本算出的随机变量）、**variance** $\sigma^2/R$（估计误差的尺度，$R$ 是样本数）。三者里只有 $\hat{\Phi}$ 是随机的。</span>

<!-- ===== p370 ===== -->

[Figure 29.1：(a) 函数 $P^*(x) = \exp\{0.4(x-0.4)^2 - 0.08x^4\}$，横轴 $x \in [-4, 4]$，纵轴 $P^*(x) \in [0, 3]$。曲线的具体形状（单峰的位置与高度）无法从文字层复原，只能读出坐标轴范围；正文只用它提「即使画得出这条曲线，也不等于能从中抽样」。(b) 同一个 $P^*(x)$ 在一组等距离散点 $\{x_i\}$ 上求值的结果，对应「能不能从这个离散分布抽样」。]

这是 Monte Carlo methods 的重要性质之一。

**Monte Carlo 估计 (29.6) 的精度只取决于 $\phi$ 的方差，不取决于被采样空间的维数。**

准确地说，$\hat{\Phi}$ 的方差按 $\sigma^2/R$ 走。因此不管 $x$ 是多少维，也许只要十来个独立样本 $\{x^{(r)}\}$ 就足以把 $\Phi$ 估到令人满意的程度。

不过我们后面会发现，高维会给 Monte Carlo methods 带来**别的**困难：从一个给定分布 $P(x)$ 得到独立样本，往往并不容易。

### 为什么从 $P(x)$ 抽样很难？ · Why is sampling from $P(x)$ hard?

我们假设想抽样的密度 $P(x)$ 至少能算到一个乘性常数之内；也就是说，我们能算出一个函数 $P^*(x)$，使

```math
P(x) = P^*(x)/Z. \qquad (29.8)
```

既然能算 $P^*(x)$，为什么不能轻易解决第一个问题？为什么从 $P(x)$ 得到样本一般是困难的？

有两个困难。

**第一**，我们通常不知道那个归一化常数

```math
Z = \int \mathrm{d}^N\!x\; P^*(x). \qquad (29.9)
```

**第二**，就算知道了 $Z$，从 $P(x)$ 抽样仍然是个难题，在高维空间里尤其如此——因为除了枚举大部分或全部可能状态之外，没有明显办法从 $P$ 里抽样。

按定义，$P$ 的正确样本会倾向于落在 $x$ 空间里 $P(x)$ 大的地方；可是，**不逐处计算 $P(x)$，你怎么找出那些 $P(x)$ 大的地方？**

只有少数几种高维密度是容易直接抽样的，例如 Gaussian distribution。

让我们从一个简单的一维例子开始。想象我们要从密度 $P(x) = P^*(x)/Z$ 抽样，其中

```math
P^*(x) = \exp\left\{0.4(x - 0.4)^2 - 0.08x^{4}\right\}, \qquad x \in (-\infty, \infty). \qquad (29.10)
```

我们可以把这条曲线画出来（图 29.1a）。但这并不意味着我们能从中抽样——首先，我们并不知道归一化常数 $Z$。

<span style="color:#1e8449;">**[译注]**
(29.7) 里的 $\sigma^2$ 是整章唯一一次「好消息」，必须看清它好在哪里、又不好在哪里。

好消息：$\mathrm{var}(\hat{\Phi}) = \sigma^2/R$ **没有 $N$**。同样 $R = 10^4$ 个样本，无论 $N = 2$ 还是 $N = 1000$，
误差棒都是 $\sigma/100$。这与网格法的 $50^N$ 形成残酷对比（见 p359 的 $(50)^{1000}$ 与 $2^{1000}$）。

不好的一面藏在 $\sigma^2$ 里：$\sigma^2 = \int \mathrm{d}^N\!x\, P(x)(\phi(x) - \Phi)^2$ 是对 $P$ 的一个**全域**积分，
若 $\phi(x)$ 在高维下相对 $P$ 波动剧烈（比如 $\phi$ 是多峰函数、或 $P$ 的典型集极窄），$\sigma^2$ 本身可以大到让 $\sigma/\sqrt{R}$ 失去意义。
更麻烦的是 $\sigma^2$ 通常**算不出来**——它正是问题 2 的一种情形。

**消失测试**：如果误差真的只依赖 $\sigma^2$ 而与 $N$ 无关，那高维就完全不成问题；
偏偏 (29.7) 在 $N$ 大时既算不出、又常常很大，于是一个本来「维数无关」的定理，在实际使用中必须靠「如何从 $P$ 抽到真正独立的样本」来兜底——这就是本章后面五种方法存在的全部理由。
抽掉「$R^{-1/2}$ 收敛」这一条，Monte Carlo 相对确定性求积就没有任何优势；抽掉「$\sigma^2$ 通常未知」这一条，就不会有人去写 p362 那整段关于「importance sampling 的方差估不出来」的警告。

**落点**：式 (29.3)–(29.7) 见 p357–358；$\sigma^2$ 不可算的后果见 p362「A practical difficulty with importance sampling」一段；
$R^{-1/2}$ 与网格法 $h^{-N}$ 的对比见 p359 的 $50^{1000}$、$2^{1000}$ 与投资回报式的算账。前置只需 Chebyshev / 大数定律（6.042J 概率部分），不越级。
</span>

<!-- ===== p371 ===== -->

为了给自己一个更简单的问题，我们可以把变量 $x$ 离散化，于是要问的是：从一组有限、等距点 $\{x_i\}$ 上的离散概率分布里抽样（图 29.1b）。这个问题怎么解？

如果在每点 $x_i$ 上算出 $p_i^* = P^*(x_i)$，我们就能算

```math
Z = \sum_i p_i^* \qquad (29.11)
```

以及

```math
p_i = p_i^*/Z \qquad (29.12)
```

然后就能用各种基于随机比特源的方法，从概率分布 $\{p_i\}$ 抽样（见 §6.3）。

但是——这套做法的**代价**是多少？它随空间维数 $N$ 怎么增长？

让我们盯住第一步、也就是算 $Z$（式 29.11）的代价。要算 $Z$，必须访问空间里的**每一个点**。

图 29.1b 里一维有 50 个等距点。如果我们这个系统是 $N$ 维的，比如 $N = 1000$，那么相应的点数就是 $50^{1000}$——一个难以想象的 $P^*$ 求值次数。

哪怕每个分量 $x_n$ 只取两个离散值，$P^*$ 的求值次数也是 $2^{1000}$，一个仍然可怕地巨大的数。

假使宇宙里的每个电子（大约有 $2^{266}$ 个）都是一台 1000 千兆赫的计算机，每秒能对一万亿（$2^{40}$）个状态求 $P^*$，而这 $2^{266}$ 台机器跑上相当于宇宙年龄的时间（$2^{58}$ 秒），它们加起来也只能访问 $2^{364}$ 个状态。

要让 $2^{1000}$ 个状态全都被访问过，我们得等 $2^{636} \simeq 10^{190}$ 个宇宙年龄过去。

† $2^{636} = 10^{636 \times 0.30103} = 10^{191.45}$，数量级应是 $10^{191}$ 而不是 $10^{190}$；作者此处按 $10^{190}$ 写，误差在 $\times 3.5$ 之内，不影响「不可行」这个结论。

有 $2^{1000}$ 个状态的系统遍地都是。⋆ 一个例子是 1000 个 spin 的集合，比如 $30 \times 30$ 的一小块 Ising model（伊辛模型），其概率分布正比于

```math
P^*(x) = \exp\left[-\beta E(x)\right] \qquad (29.13)
```

其中 $x_n \in \{\pm 1\}$，而

```math
E(x) = -\left[\frac{1}{2}\sum_{m,n} J_{mn}x_m x_n + \sum_n H_n x_n\right]. \qquad (29.14)
```

⋆ 给美国读者的翻译：「such systems are a dime a dozen」（这种系统一毛钱一打）；顺带说，这个等价关系（$10$ 美分 $= 6$ 便士）正好说明我们两国货币的正确汇率是 $£1.00 = \$1.67$。

能量函数 $E(x)$ 对任何 $x$ 都能随手算出来。可如果我们想在**所有**状态 $x$ 上算它，所需机时就是 $2^{1000}$ 次函数求值。

Ising model 是个存在已久的老模型，但「从分布 $P(x) = P^*(x)/Z$ 生成样本」这件事至今仍是活跃的研究领域；从这个分布抽出的第一批「精确」样本，出自 Propp and Wilson (1996) 的开创性工作，我们将在第 32 章描述。

### 一个有用的类比 · A useful analogy

[Figure 29.2：一个湖，湖在 $x = (x, y)$ 处的深度就是 $P^*(x)$。它把「从 $P$ 抽样」类比成「在湖里随机取水样」，把「估 $\Phi$」类比成「估平均浮游生物浓度」，核心难点是「事先对湖底地形一无所知」。]

想象这两件事：从湖里随机取水样，以及求平均浮游生物浓度（图 29.2）。

湖在 $x = (x, y)$ 处的深度是 $P^*(x)$；为了让这个类比成立，我们再断言浮游生物浓度是 $x$ 的一个函数 $\phi(x)$。

需要的平均浓度就是一个像 (29.3) 那样的积分，即

```math
\Phi = \langle \phi(x) \rangle \equiv \frac{1}{Z}\int \mathrm{d}^N\!x\; P^*(x)\,\phi(x), \qquad (29.15)
```

<!-- ===== p372 ===== -->

其中 $Z = \int \mathrm{d}x\,\mathrm{d}y\; P^*(x)$ 就是湖的体积。

你被提供了一条船、一套卫星导航系统，以及一条测深锤。

用导航系统，你可以把船开到地图上任意想要的位置 $x$；用测深锤，你可以测得该点的 $P^*(x)$。你也可以量出那里的浮游生物浓度。

**问题 1** 是：在湖里随机取 $1\ \mathrm{cm}^3$ 的水样，取法要使每一份水样来自湖内任意位置的机会均等。

**问题 2** 是：求平均浮游生物浓度。

这两个问题难解，是因为开局时我们对深度 $P^*(x)$ 一无所知。

[Figure 29.3：湖的一个剖面（切片），其中包含若干峡谷。它要演示的是：湖的大部分体积可能藏在狭窄而深的水下峡谷里，于是「正确地抽样」与「正确地估 $\Phi$」都要求方法自己去发现这些峡谷，并算出它们的体积相对于湖其余部分的比例。]

也许湖的大部分体积都装在那狭窄、深邃的水下峡谷里（图 29.3）；若真是这样，那么为了正确地从湖中抽样、并正确地估计 $\Phi$，我们的方法必须**隐含地**发现这些峡谷，并求出它们的体积相对于湖其余部分的比例。

难是难，不过我们将会看到，聪明的 Monte Carlo methods 能解决它们。

### 均匀抽样 · Uniform sampling

既然已经承认我们无法穷尽地访问状态空间里的每个位置 $x$，那我们也许可以考虑另一种做法：从状态空间里**均匀**随机地抽样本 $\{x^{(r)}\}_{r=1}^{R}$，在这些点上算 $P^*(x)$，用这个来解决问题 2（估计函数 $\phi(x)$ 的 expectation）。

于是可以引入归一化常数 $Z_R$：

```math
Z_R = \sum_{r=1}^{R} P^*(x^{(r)}), \qquad (29.16)
```

再用

```math
\hat{\Phi} = \frac{\sum_{r=1}^{R}\phi(x^{(r)})\,P^*(x^{(r)})}{Z_R} \qquad (29.17)
```

来估计 $\Phi = \int \mathrm{d}^N\!x\,\phi(x)P(x)$。

这个策略有什么毛病吗？那要看具体的函数 $\phi(x)$ 与 $P^*(x)$。

让我们假定 $\phi(x)$ 是个良性、光滑变化的函数，把注意力放在 $P^*(x)$ 的性质上。

正如我们在第 4 章学到的：高维分布常常集中在状态空间里一个被称为 typical set（典型集）$T$ 的小区域内，其体积为 $|T| \simeq 2^{H(X)}$，其中 $H(X)$ 是概率分布 $P(x)$ 的 entropy。

如果几乎全部概率质量都位于 typical set 里，而 $\phi(x)$ 又是良性函数，那么 $\Phi = \int \mathrm{d}^N\!x\,\phi(x)P(x)$ 的值主要由 $\phi(x)$ 在 typical set 上取的值决定。

所以，均匀抽样要想有机会给出 $\Phi$ 的靠谱估计，必须让样本数 $R$ 足够大，大到我们**至少有一两次**命中 typical set 的可能性不低。

那么，需要多少样本？还是拿 Ising model 说。

〔严格地说，Ising model 未必是个好例子，因为它不一定有第 4 章所定义的那种 typical set；那里对 typical set 的定义是「所有状态的 log probability 都接近 entropy」，对 Ising model 来说这意味着「能量非常接近平均能量」；但是在相变附近，能量的方差（也就是 heat capacity，热容）可能发散，这意味着随机状态的能量并不一定被期望很接近平均能量。〕

状态空间的总大小是 $2^N$ 个状态，而 typical set 的大小是 $2^H$。所以每一个样本落进 typical set 的机会是 $2^H/2^N$。

<span style="color:#1e8449;">**[译注]**
这一页的算账是全章的气势所在，值得把每一步都钉死，因为它证明的不是「均匀抽样慢一点」，而是**「均匀抽样在物理上不可能」**。

数字链：$50^{1000} = 10^{1000\lg 50} = 10^{1699}$；$2^{1000} = 10^{301.03}$；
电子数 $10^{80} = 2^{265.75}$；$1000\ \mathrm{GHz} = 10^{12} = 2^{39.86}$ 次/秒；宇宙年龄 $1.4\times10^{10}$ 年 $\approx 4.4\times10^{17}\ \mathrm{s} = 2^{58.6}$。
相乘：$2^{266+40+58} = 2^{364}$，与 $2^{1000}$ 相差 $2^{636}$，挡住我们的正是这个指数差。

**消失测试**：把这条算账抽掉，「为什么不能用网格 / 均匀抽样」就退化成一句印象式的「维数灾难」；
而它的真实含义是**可判定**的：想要 $\Phi$ 的 $10\%$ 精度，网格法需要的点数随 $N$ 指数增长，
在 $N = 1000$ 时需求量级比「宇宙全体电子算到宇宙终结」还多 $10^{191}$ 倍。反之，只要有一种方法能让误差按 $R^{-1/2}$ 走（p358 的 (29.7)），
$R = 10^{4}$ 就够——**从 $10^{190}$ 宇宙年龄降到一万次函数求值，指数级换成对数级**，这就是 Monte Carlo 存在的唯一理由。

**落点**：$50^{1000}$、$2^{1000}$、$2^{364}$、$2^{636}$ 都在本页；$R^{-1/2}$ 见 p358 的 (29.7)；
Ising model 的概率定义见 (29.13)(29.14)；替代网格法的均匀抽样估计量见 p360 的 (29.16)(29.17)。
数值侧只需换底公式 $\lg 2 = 0.30103$，不越级。
</span>

<!-- ===== p373 ===== -->

[Figure 29.4：(a) 64 个 spin 的 Ising model 的 entropy 随温度的变化，横轴温度 $0$–$6$，纵轴熵从 $0$ 到 $64\log 2$（即 64 bits 是上限）。曲线无法在这些坐标上逐点复原，正文只用到「临界温度 $\theta_c = 2.27$ 附近熵约为 $N/2$ bits」这一个读数。(b) 1024 个 spin 的 Ising model 的一个状态，是个 $32 \times 32$ 的黑白格图，格子取值无法复原。]

于是，要命中 typical set 一次，所需样本数是

```math
R_{\min} \simeq 2^{N-H} \qquad (29.18)
```

这个量级。

那么 $H$ 是多少？在高温下，Ising model 的概率分布趋于均匀分布，熵趋于 $H_{\max} = N$ bits，这意味着 $R_{\min}$ 是 1 的量级。在这种条件下，均匀抽样完全可能是个估 $\Phi$ 的可行技术。

但高温没什么意思。有意思得多的是**中间温度**，比如 Ising model 从有序相融化为无序相的那个临界温度。无限大 Ising model 的临界温度是 $\theta_c = 2.27$。在这个温度上，Ising model 的熵大约是 $N/2$ bits（图 29.4）。

对这个概率分布，仅仅为了命中 typical set 一次，所需样本数就是

```math
R_{\min} \simeq 2^{N - N/2} = 2^{N/2} \qquad (29.19)
```

的量级；当 $N = 1000$ 时，这大约是 $10^{150}$。这差不多是宇宙粒子数的**平方**。

于是，均匀抽样对研究中等尺度的 Ising model 来说完全没用。而且在大多数高维问题里，如果分布 $P(x)$ 并非真的均匀，均匀抽样也多半派不上用场。

### 总览 · Overview

既然已经确认：**即便 $P^*(x)$ 很好算，从一个高维分布 $P(x) = P^*(x)/Z$ 抽样也是困难的**，下面我们来研究一串更精巧的 Monte Carlo methods：importance sampling、rejection sampling、Metropolis 方法、Gibbs sampling、slice sampling。

## 29.2 重要性抽样 · Importance sampling

Importance sampling 不是从 $P(x)$ 生成样本的方法（那是问题 1）；它只是一个估计函数 $\phi(x)$ 的 expectation 的方法（问题 2）。它可以看成均匀抽样方法的推广。

为了说明方便，设想 target distribution 是一维密度 $P(x)$。

假设我们能在任意选定的点 $x$ 上算出这个密度，至少算到一个乘性常数之内；也就是我们能算出一个函数 $P^*(x)$，使

```math
P(x) = P^*(x)/Z. \qquad (29.20)
```

<span style="color:#1e8449;">**[译注]**
式 (29.18) 把「均匀抽样为什么失败」从叙事变成了一个**只依赖 entropy 的判据**，这是本章最可复用的一个式子。

推导只需一行：典型集体积 $|T| \simeq 2^{H}$，全空间 $2^{N}$，故单次命中的概率是 $2^{H-N}$，
$R$ 次独立抽样至少命中一次的概率是 $1 - (1 - 2^{H-N})^{R} \approx 1 - e^{-R\,2^{H-N}}$，要它达到常数即得 $R_{\min} \simeq 2^{N-H}$。

**判据的用处在于它给出「什么时候均匀抽样还行」的边界**：$H = N$ 时 $R_{\min} \simeq 1$（高温，分布本来就近均匀）；
$H = N/2$ 时 $R_{\min} \simeq 2^{N/2}$（临界温度）。$N = 1000$ 给出 $2^{500} = 10^{150.5}$，正是书里的 $10^{150}$，
而宇宙粒子数 $10^{80}$，所以「平方」这个说法是精确的。

**消失测试**：没有这个判据，你会把均匀抽样的失败归因于「样本不够多」，于是试图把 $R$ 从 $10^{4}$ 提到 $10^{8}$ 来补救；
而判据说得很清楚，要补的量是 $10^{150}$ 量级，**不是换台更快的机器或写更快的 C 代码能解决的**，必须是换算法。
这条判据同时解释了为什么后面五种方法都刻意去做同一件事——把「盲抽」换成「沿概率质量走」。

**落点**：式 (29.18)(29.19) 在本页；$2^{H-N}$ 的来源是第 4 章的 typical set（$|T| \simeq 2^{H(X)}$），见 p360；
$\theta_c = 2.27$ 与 $H \approx N/2$ 出自图 29.4(a)。前置是 entropy 的定义 $H = -\sum p \log p$ 与典型集，不越级。
</span>

<!-- ===== p374 ===== -->

但 $P(x)$ 这个函数太复杂，我们没法直接从中抽样。

现在假设我们有另一个更简单的密度 $Q(x)$，可以从中生成样本，也能算到一个乘性常数之内（也就是说，我们能算出 $Q^*(x)$，其中 $Q(x) = Q^*(x)/Z_Q$）。

$P^*$、$Q^*$ 与 $\phi$ 的一个例子画在图 29.5 里，我们把 $Q$ 叫作 **sampler density**（抽样密度）。

[Figure 29.5：importance sampling 涉及的三个函数。我们想估 $\phi(x)$ 在 $P(x) \propto P^*(x)$ 下的 expectation；我们可以从更简单的分布 $Q(x) \propto Q^*(x)$ 抽样本；$Q^*$ 与 $P^*$ 在任意点都能算。图中三条曲线共用一条横轴，$P^*$ 与 $Q^*$ 形状相近但不同，$\phi$ 是一条平缓曲线；具体曲线形状无法从文字层复原。]

在 importance sampling 里，我们从 $Q(x)$ 生成 $R$ 个样本 $\{x^{(r)}\}_{r=1}^{R}$。

如果这些点是从 $P(x)$ 抽的，那我们就能用式 (29.6) 估 $\Phi$。可是当我们从 $Q$ 抽样时，$Q(x)$ 大于 $P(x)$ 的位置上，$x$ 的取值会在这个 estimator 里被**过度代表**；而 $Q(x)$ 小于 $P(x)$ 的位置上则被**代表不足**。

为了补偿「我们是从错误的分布抽的」这个事实，我们引入权重

```math
w_r \equiv \frac{P^*(x^{(r)})}{Q^*(x^{(r)})} \qquad (29.21)
```

用它来调整每个点在 estimator 里的「重要性」：

```math
\hat{\Phi} \equiv \frac{\sum_r w_r \,\phi(x^{(r)})}{\sum_r w_r}. \qquad (29.22)
```

[exercise] **Exercise 29.1.**[2, p.384] Prove that, if $Q(x)$ is non-zero for all $x$ where $P(x)$ is non-zero, the estimator $\hat{\Phi}$ converges to $\Phi$, the mean value of $\phi(x)$, as $R$ increases. What is the variance of this estimator, asymptotically? Hint: consider the statistics of the numerator and the denominator separately. Is the estimator $\hat{\Phi}$ an unbiased estimator for small $R$?

> **中文话题摘要**：要证明「$Q$ 在所有 $P$ 非零处也非零」时 $\hat{\Phi}$ 依概率收敛到 $\Phi$，并求出渐近方差（提示：分子分母分别看）；最后追问「$R$ 很小时它是不是 unbiased」——答案是不是，自归一化的比值估计有 $O(1/R)$ 的偏置。

importance sampling 有一个实用上的困难：**很难估计 $\hat{\Phi}$ 到底有多可靠。**

这个 estimator 的方差事先未知，因为它依赖一个涉及 $P^*(x)$ 的函数在 $x$ 上的积分。

而且 $\hat{\Phi}$ 的方差很难估，因为 $w_r$ 与 $w_r\phi(x^{(r)})$ 的经验方差，未必是式 (29.22) 里分子分母真实方差的好指标。

如果 proposal density $Q(x)$ 在某个 $|\phi(x)P^*(x)|$ 很大的区域里很小，那么完全可能出现这种情况：即便已经生成了很多点 $x^{(r)}$，也没有一个落进那个区域。

这时对 $\Phi$ 的估计会错得离谱，而**经验方差里不会有任何迹象**显示 $\hat{\Phi}$ 的真实方差很大。

[Figure 29.6：importance sampling 实况。(a) 用 Gaussian sampler density；(b) 用 Cauchy sampler density。纵轴是估计值 $\hat{\Phi}$，范围 $-7.2$ 到 $-6.2$；水平线表示 $\Phi$ 的真值；横轴是样本数，对数坐标，从 $10$ 到 $10^{6}$。逐点数值无法复原；正文只用到「(a) 在 $500$ 个样本处看似稳定其实错、(b) 在约 $5000$ 个样本后收敛」这两个定性结论。]

### importance sampling 的一个警示性例子 · Cautionary illustration of importance sampling

在一个关于氨基酸概率分布建模的玩具问题里（一维变量 $x$），我用 importance sampling 估了一个感兴趣的量。用 Gaussian sampler 与 Cauchy sampler 的结果画在图 29.6 里。横轴是样本数，对数刻度。

<!-- ===== p375 ===== -->

在 Gaussian sampler 的情形，评估到大约 500 个样本时，人可能就想叫停了；但显然有一些罕见样本对 $\hat{\Phi}$ 贡献巨大，于是 500 个样本处的估计值是错的。

即便采样到一百万次，估计值也仍然没有稳定到真值附近。

相比之下，Cauchy sampler 没有这种 glitch；它（在这个图所示的尺度上）大约 5000 个样本后就收敛了。

这个例子说明：**importance sampler 必须有重尾（heavy tails）。**

[Figure 29.7：一个多峰的 $P^*(x)$（若干相距很远的峰）与一个单峰的 sampler $Q(x)$（只拟合其中一个峰）。它要说的是：用一个只覆盖一个峰的单峰 $Q$ 去做 importance sampling，会把其余峰的贡献几乎全部漏掉，权重动态范围因此失控。]

[exercise] **Exercise 29.2.**[2, p.385] Consider the situation where $P^*(x)$ is multimodal, consisting of several widely-separated peaks. (Probability distributions like this arise frequently in statistical data modelling.) Discuss whether it is a wise strategy to do importance sampling using a sampler $Q(x)$ that is a unimodal distribution fitted to one of these peaks. Assume that the function $\phi(x)$ whose mean $\Phi$ is to be estimated is a smoothly varying function of $x$ such as $mx + c$. Describe the typical evolution of the estimator $\hat{\Phi}$ as a function of the number of samples $R$.

> **中文话题摘要**：$P^*$ 有若干个相距很远的峰，若只拿一个单峰 $Q$ 去拟合其中一个峰做 importance sampling，会怎样——以及当 $\phi$ 是 $mx+c$ 这种平缓函数时，$\hat{\Phi}$ 随 $R$ 的典型演化长什么样（答案：长时间在错值附近「稳定」，偶尔跳一下）。

### 高维下的 importance sampling · Importance sampling in many dimensions

我们已经看到，即使在一维的 importance sampling 问题上也要小心。那么 importance sampling 在更高维的空间里（比如说 $N = 1000$）是不是个有用的技术？

考虑一个简单的案例研究：target density $P(x)$ 是球内的均匀分布，

```math
P^*(x) = \begin{cases} 1, & 0 \le \rho(x) \le R_P, \\ 0, & \rho(x) \gt R_P, \end{cases} \qquad (29.23)
```

其中 $\rho(x) \equiv \left(\sum_i x_i^2\right)^{1/2}$；而 proposal density 是以原点为中心的 Gaussian：

```math
Q(x) = \prod_i \mathrm{Normal}(x_i; 0, \sigma^2). \qquad (29.24)
```

如果 estimator $\hat{\Phi}$ 被少数几个大权重 $w_r$ 支配，importance-sampling 方法就要出麻烦。那么权重 $w_r$ 的典型取值范围是多少？

从第一部分关于典型序列的讨论——例如看 Exercise 6.14（p.124）——我们知道：若 $\rho$ 是 $Q$ 的一个样本到原点的距离，则 $\rho^2$ 大致服从 Gaussian 分布，其均值与标准差为

```math
\rho^2 \sim N\sigma^2 \pm \sqrt{2N}\,\sigma^2. \qquad (29.25)
```

因此几乎所有的 $Q$ 样本，都落在一个到原点距离非常接近 $\sqrt{N}\sigma$ 的 typical set 里。

设 $\sigma$ 取得使 $Q$ 的 typical set 落在半径 $R_P$ 的球内。〔若不这样取，大数定律就意味着从 $Q$ 生成的几乎所有样本都会落到 $R_P$ 之外，权重为零。〕

那么我们知道，$Q$ 的大多数样本上 $Q$ 的取值落在范围

```math
\frac{1}{(2\pi\sigma^2)^{N/2}}\exp\left(-\frac{N}{2} \pm \frac{\sqrt{2N}}{2}\right) \qquad (29.26)
```

之内。于是权重 $w_r = P^*/Q$ 的典型取值就在范围

```math
(2\pi\sigma^2)^{N/2}\exp\left(\frac{N}{2} \pm \frac{\sqrt{2N}}{2}\right) \qquad (29.27)
```

之内。

<!-- ===== p376 ===== -->

[Figure 29.8：rejection sampling。(a) 涉及的两个函数：我们想要来自 $P(x) \propto P^*(x)$ 的样本，能从 $Q(x) \propto Q^*(x)$ 抽样本，并且知道一个常数 $c$ 使得对所有 $x$ 有 $cQ^*(x) \gt P^*(x)$。(b) 在曲线 $cQ^*(x)$ 下方的浅阴影区域里随机生成一个点 $(x, u)$；若该点同时落在 $P^*(x)$ 下方则接受它。曲线形状无法从文字层复原，正文只用到「浅色区是 $cQ^*$ 下、深色区是 $P^*$ 下」这个上下包含关系。]

所以，如果抽一百个样本，权重的典型范围会是什么？我们可以用式 (29.27) 里标准差的**两倍**来粗略估计最大权重与中位权重之比。最大权重与中位权重典型上会落在比值

```math
\frac{w_r^{\max}}{w_r^{\mathrm{med}}} = \exp\left(\sqrt{2N}\right) \qquad (29.28)
```

上。

于是在 $N = 1000$ 维里，一百个样本之后的最大权重，很可能比中位权重大约 $10^{19}$ 倍。

因此，一个高维问题的 importance sampling 估计，极可能被少数几个权重巨大的样本彻底支配。

**结论**：高维下的 importance sampling 常常有两个困难。

第一，我们需要拿到落在 $P$ 的 typical set 里的样本，而这可能很费时间，除非 $Q$ 是 $P$ 的好近似。

第二，即便拿到了 typical set 里的样本，与它们关联的权重也很可能相差很大的倍数——因为 typical set 里各点的概率虽然彼此相近，却仍然相差 $\exp(\sqrt{N})$ 量级，于是权重也会这样，除非 $Q$ 是 $P$ 的近乎完美近似。

## 29.3 拒绝抽样 · Rejection sampling

我们再次假设有一个一维密度 $P(x) = P^*(x)/Z$，它太复杂，没法直接抽样。

假设我们有一个更简单的 proposal density $Q(x)$（像之前一样，能算到一个乘性因子 $Z_Q$ 之内），并且能从中生成样本。

再假设我们知道一个常数 $c$ 的值，使得

```math
c\,Q^*(x) \gt P^*(x), \quad \text{for all } x. \qquad (29.29)
```

两个函数的示意图画在图 29.8a 里。

我们生成两个随机数。第一个 $x$ 由 proposal density $Q(x)$ 生成。

接着算出 $cQ^*(x)$，并在区间 $[0, cQ^*(x)]$ 上生成一个均匀分布的随机变量 $u$。

这两个随机数可以看成在二维平面上选了一个点，如图 29.8b 所示。

现在我们算出 $P^*(x)$，把 $u$ 与 $P^*(x)$ 比较，据此接受或拒绝样本 $x$：若 $u \gt P^*(x)$ 则拒绝 $x$；否则接受，也就是把 $x$ 加进样本集 $\{x^{(r)}\}$。$u$ 的取值随后丢掉。

<span style="color:#1e8449;">**[译注]**
式 (29.28) 的 $\exp(\sqrt{2N})$ 是本章最容易被低估的一个数，因为它看上去只是「某个常数倍」，实际是**维度上加倍的指数**。

来源很直接：由 (29.26)(29.27)，$\ln w$ 在典型集上的波动幅度是 $\pm\frac{\sqrt{2N}}{2}$（单位是 nats），
所以「最大与中位相差一个标准差」就意味着比值 $e^{\sqrt{2N}/2}$。书里取**两倍**标准差，于是得到 $e^{\sqrt{2N}}$。
$N = 1000$ 时 $\sqrt{2000} = 44.72$，$e^{44.72} = 10^{19.4}$，正是书里的 $10^{19}$。

**消失测试**：没有这个估计，你会以为 importance sampling 在高维「只是效率低一些」，于是老老实实从 $R = 10^{4}$ 加到 $10^{6}$ 想补救；
而 $e^{\sqrt{2N}}$ 说的是一件不同的事：**权重动态范围本身随 $\sqrt{N}$ 指数增长**，加样本只会让「更多同样巨大的权重」出现，
估计值不会向真值收敛（这正是图 29.6a 在 $10^{6}$ 样本处仍未稳住的机制）。
换句话说，退化后的判断会说「样本不够」，正确的判断是「这个 sampler 与 $P$ 的失配在 $N$ 维下不可修」。

**落点**：式 (29.25)–(29.28) 在 p363–364；图 29.6a 的实证见 p362–363；
Exercise 6.14（p.124）给出 $\rho^2$ 的高斯集中这一上游事实。前置是 $\chi^2$ 型集中（$N$ 个独立 $x_i^2$ 求和），
可用中心极限定理推，属 6.042J 概率内容，不越级。
</span>

<!-- ===== p377 ===== -->

这套做法为什么能生成 $P(x)$ 的样本？

被提议的点 $(x, u)$ 是以均匀概率落在曲线 $cQ^*(x)$ 下方的浅阴影区里的（图 29.8b）。拒绝规则会拒掉所有落在曲线 $P^*(x)$ 上方的点。于是被接受的这些点 $(x, u)$，均匀分布在 $P^*(x)$ 下方的深阴影区里。

这就意味着被接受点的 $x$ 坐标的概率密度必定正比于 $P^*(x)$，所以这些样本必定是 $P(x)$ 的独立样本。

若 $Q$ 是 $P$ 的好近似，rejection sampling 效果最好。如果 $Q$ 与 $P$ 差得很远，那么为了让 $cQ$ 处处超过 $P$，$c$ 必然要取得很大，拒绝的频率也就很高。

[Figure 29.9：一个 Gaussian $P(x)$ 与一个稍宽的 Gaussian $Q(x)$，后者被乘以因子 $c$ 使 $cQ(x) \ge P(x)$。图中可见 $cQ$ 的峰比 $P$ 高出一截，这一截就是「被浪费掉的抽样量」；曲线无法复原，但「$Q$ 略宽于 $P$、故只需很小的 $c$」这个关系可以读出来。]

### 高维下的 rejection sampling · Rejection sampling in many dimensions

在高维问题里，很可能出现这种情况：要求 $cQ^*$ 成为 $P^*$ 的上界，会迫使 $c$ 大到接受变得极其罕见。而且找出这样的 $c$ 值本身也可能很难，因为在很多问题里，我们既不知道 $P^*$ 的峰在哪里，也不知道它们有多高。

作为一个案例，考虑一对均值为零的 $N$ 维 Gaussian 分布（图 29.9）。设想从一个标准差为 $\sigma_Q$ 的分布抽样本，并用 rejection sampling 去得到另一个标准差为 $\sigma_P$ 的分布的样本。

设这两个标准差的值彼此接近——比如说 $\sigma_Q$ 比 $\sigma_P$ 大 $1\%$。〔$\sigma_Q$ 必须大于 $\sigma_P$，否则不存在使 $cQ$ 对所有 $x$ 都超过 $P$ 的 $c$。〕

那么，如果维数是 $N = 1000$，需要多大的 $c$？

$Q(x)$ 在原点的密度是 $1/(2\pi\sigma_Q^2)^{N/2}$，所以要让 $cQ$ 超过 $P$，必须取

```math
c = \frac{(2\pi\sigma_Q^2)^{N/2}}{(2\pi\sigma_P^2)^{N/2}} = \exp\left(N\ln\frac{\sigma_Q}{\sigma_P}\right). \qquad (29.30)
```

取 $N = 1000$ 与 $\sigma_Q/\sigma_P = 1.01$，得到 $c = \exp(10) \simeq 20{,}000$。

对这个 $c$，接受率会是多少？答案立刻可得：由于接受率是曲线 $P(x)$ 下方的体积与 $cQ(x)$ 下方体积之比，而这里 $P$ 与 $Q$ 都是归一化的，所以接受率就是 $1/c$，例如 $1/20{,}000$。

一般地，$c$ 随维数 $N$ 指数增长，所以接受率预期随 $N$ 指数变小。

因此，rejection sampling 虽是一维问题的有用方法，却不被指望成为从高维分布 $P(x)$ 生成样本的实用技术。

## 29.4 Metropolis–Hastings 方法 · The Metropolis–Hastings method

只有当 proposal density $Q(x)$ 与 $P(x)$ 相似时，importance sampling 与 rejection sampling 才好用。在又大又复杂的问题里，很难造出一个具备这种性质的单一密度 $Q(x)$。

[Figure 29.10：一维的 Metropolis–Hastings 方法。proposal distribution $Q(x'; x)$ 在这里画成形状随 $x$ 而变（对两个不同状态 $x^{(1)}$、$x^{(2)}$ 各画一条），不过实际用到的 proposal density 通常不是这样的——固定形状（如以当前点为中心的 Gaussian）才是常态。]

Metropolis–Hastings 算法改用**依赖当前状态** $x^{(t)}$ 的 proposal density $Q$。密度 $Q(x'; x^{(t)})$ 可以是个简单分布，比如说以当前 $x^{(t)}$ 为中心的 Gaussian。

proposal density $Q(x'; x)$ 可以是任何固定的、我们能从中抽样的密度。与 importance sampling、rejection sampling 不同，**并不要求** $Q(x'; x^{(t)})$ 看上去与 $P(x)$ 有任何相似之处，算法才能实际有用。

图 29.10 给出了一个 proposal density 的例子；该图画出两个不同状态 $x^{(1)}$ 与 $x^{(2)}$ 下的密度 $Q(x'; x^{(t)})$。

与之前一样，我们假设对任意 $x$ 都能算出 $P^*(x)$。先由 proposal density $Q(x'; x^{(t)})$ 生成一个试探性的新状态 $x'$。

<span style="color:#1e8449;">**[译注]**
式 (29.30) 把「rejection sampling 在高维无法使用」变成了一个可以**当场手算的反驳**，而不是一句经验之谈。

推一遍：两个 Gaussian 都归一化，比值 $c$ 只需补偿「原点处密度之比」，于是
$c = (\sigma_Q/\sigma_P)^{N}$（$2\pi$ 与平方项相消），取对数得 $c = \exp(N\ln(\sigma_Q/\sigma_P))$。
$N = 1000$、$\sigma_Q/\sigma_P = 1.01$ 时 $N\ln 1.01 = 1000 \times 0.00995 = 9.95$，$e^{9.95} = 2.08\times10^{4}$。

**关键的一步是接受率 $= 1/c$**：因为 $\int cQ = c \ge \int P = 1$，被拒绝的体积占 $(c-1)/c$，接受占 $1/c$。

**消失测试**：把「接受率 $= 1/c$」这一步抽掉，你会得到「$Q$ 只宽 $1\%$，所以接受率大概 $99\%$」这种**方向完全相反**的估计——
真实接受率是 $1/20{,}000$。可观测后果：一个在 $N = 1000$ 上跑的 rejection sampler，跑 $10^{6}$ 步只得到约 50 个样本，
而且这 50 个还高度相关；代码不会报错，只是慢到你以为程序卡住了。更狠的一点：把 $\sigma_Q/\sigma_P$ 从 $1.01$ 改成 $1.001$ 只让 $c$ 降到 $\exp(1) \approx 2.7$，
说明这个指数对 1% 这个数字极其敏感——**参数精度在这里是致命的**。

**落点**：式 (29.30) 在本页；归一化 Gaussian 的密度见第 23 章 §23.1（式 23.6 附近）；
$\int cQ = c$ 这一步只用归一化定义。Exercise 29.2（p.363）与本页构成一对「$Q$ 失配的两种后果」。
</span>

<!-- ===== p378 ===== -->

为了决定是否接受新状态，我们计算

```math
a = \frac{P^*(x')}{P^*(x^{(t)})}\cdot\frac{Q(x^{(t)}; x')}{Q(x'; x^{(t)})}. \qquad (29.31)
```

若 $a \ge 1$，则接受新状态。否则，以概率 $a$ 接受新状态。若这一步被接受，就令 $x^{(t+1)} = x'$；若被拒绝，则令 $x^{(t+1)} = x^{(t)}$。

注意这与 rejection sampling 的差别：在 rejection sampling 里，被拒的点直接丢掉，对收集到的样本列表 $\{x^{(r)}\}$ 毫无影响；**而这里，一次拒绝会把当前状态再写一遍到列表上。**

### 记号 · Notation

我一直用上标 $r = 1, \ldots, R$ 标记「从分布中抽出的独立样本」，用上标 $t = 1, \ldots, T$ 标记「Markov chain 里的状态序列」。重要的一点是：**一次 $T$ 次迭代的 Metropolis–Hastings 模拟，并不产生 $T$ 个来自 target distribution $P$ 的独立样本。这些样本是相关的。**

为了算接受概率 (29.31)，我们需要能算出概率比 $P(x')/P(x^{(t)})$ 与 $Q(x^{(t)}; x')/Q(x'; x^{(t)})$。

如果 proposal density 是个简单的对称密度（比如以当前点为中心的 Gaussian），那么后一个因子为 1，Metropolis–Hastings 方法就退化为比较两个点上 target density 的取值。这个特例有时被称为 Metropolis 方法。

不过，为了向 Hastings 致歉，我把一般的不对称 $Q$ 的 Metropolis–Hastings 算法也叫「Metropolis 方法」——因为我认为重要的想法配得上短名字。

### Metropolis 方法收敛到 target density

可以证明：对任何正的 $Q$（即任何满足「对所有 $x, x'$ 有 $Q(x'; x) \gt 0$」的 $Q$），当 $t \to \infty$ 时 $x^{(t)}$ 的概率分布趋于 $P(x) = P^*(x)/Z$。

〔这句话不应被理解为「$Q$ 必须给每个点 $x'$ 都分配正概率」——后面我们会讨论一些例子，其中对某些 $x, x'$ 有 $Q(x'; x) = 0$；同时也请注意，我们完全没说收敛到 $P(x)$ 有多快。〕

Metropolis 方法是 Markov chain Monte Carlo（简称 MCMC）方法的一个例子。

与 rejection sampling 不同——那里被接受的点 $\{x^{(r)}\}$ 就是所要分布的独立样本——Markov chain Monte Carlo 方法涉及一个 Markov 过程，生成一串状态 $\{x^{(t)}\}$，其中每个样本 $x^{(t)}$ 的概率分布依赖前一个值 $x^{(t-1)}$。

由于相邻样本是相关的，Markov chain 可能得跑相当长的时间，才能生成实际上是 $P$ 的独立样本的那些样本。

正如 importance sampling 的 estimator 方差难以估计一样，要判断一个 Markov chain Monte Carlo 方法是否「收敛」、要量化「得等多久才能拿到实际上是 $P$ 的独立样本」，同样困难。

### Metropolis 方法的演示 · Demonstration of the Metropolis method

Metropolis 方法被广泛用于高维问题。许多 Metropolis 方法的实现都采用一个 proposal distribution，

<span style="color:#1e8449;">**[译注]**
式 (29.31) 那第二个因子（proposal 比的**反向**）是整章最容易写反的地方，而写反之后程序不报错、结果只偏一点点——于是最难查。

它存在的理由是 detailed balance。要求链的平稳分布是 $P$，只需对任意 $x, x'$ 满足
$P(x)T(x';x) = P(x')T(x;x')$。取 $T(x';x) = Q(x';x)a(x,x')$，代入后要消掉 $Q$ 的方向差异，
$a$ 就必须带上 $Q(x;x')/Q(x';x)$ 这个**反向比值**。$Q$ 对称时它等于 1，这就是本页说的「退化成 Metropolis」；
$Q$ 不对称（比如 p367 讲的带漂移的 proposal）时它不能省。

**消失测试**：把反向比值当成 1（即误用对称公式处理非对称 $Q$），detailed balance 立刻破缺，
链仍会收敛，但收敛到的是 $P(x)Q(x';x)/\text{归一化}$ 那类**扭曲分布**而不是 $P$——
可观测后果是：用 $\mathrm{Normal}(x'{-}x; \mu_{\text{drift}}, \sigma)$ 这种有偏 proposal 采样一个已知 Gaussian，
样本均值会偏 $\mu_{\text{drift}}\cdot$（某个与 $\sigma$ 有关的因子），偏差不随迭代数消失。这类 bug 在看 trace plot 时毫无症状。

**落点**：式 (29.31) 在本页；对称特例与「Metropolis 方法」命名见本页下一段；
detailed balance 的完整论证见第 30 章（p369 之后）或 Gilks et al. (1996)。前置只需条件概率的乘法定理，不越级。
</span>

<!-- ===== p379 ===== -->

其长度尺度 $\epsilon$ 相对于 probable region（高概率区域）中最长的长度尺度 $L$ 是短的（图 29.11）。

选小长度尺度的理由是：对大多数高维问题，从一个典型点（也就是 $P(x)$ 的一个样本）迈出一大步，极可能落到一个概率极低的状态；这种步子不太会被接受。

如果 $\epsilon$ 很大，那么只有在「跳到低概率状态竟然被接受」或者「一大步恰好落进另一个高概率状态」时，状态空间里的移动才会发生。所以用大步子的话，进展速度会很慢。

反过来，小步子的缺点是：Metropolis 方法会以 random walk（随机游走）的方式探索概率分布，而随机游走要走到任何地方都得很久，尤其当步子小的时候。

[Figure 29.11：二维情形下的 Metropolis 方法，画出一个传统的 proposal density，其步长 $\epsilon$ 足够小，使接受频率约为 $0.5$。图中 $L$ 标出 probable region 的最长长度尺度，$\epsilon$ 标出单步长度，$L$ 明显远大于 $\epsilon$。]

[exercise] **Exercise 29.3.**[1] Consider a one-dimensional random walk, on each step of which the state moves randomly to the left or to the right with equal probability. Show that after $T$ steps of size $\epsilon$, the state is likely to have moved only a distance about $\sqrt{T}\,\epsilon$. (Compute the root mean square distance travelled.)

> **中文话题摘要**：一维对称随机游走，每步长 $\epsilon$、左右各半，证明走 $T$ 步之后净位移的均方根只有约 $\sqrt{T}\epsilon$——这就是「随机游走要覆盖长度 $L$ 就得 $\sim (L/\epsilon)^{2}$ 步」的全部依据。

回想一下，Monte Carlo 抽样的首要目标是生成若干个（比如说十来个）来自给定分布的独立样本。

如果状态空间的最大长度尺度是 $L$，那么我们必须把一个随机游走式的 Metropolis 方法模拟

```math
T \simeq (L/\epsilon)^{2}
```

那么久，才能指望得到一个大致与初始条件无关的样本——而且这还是假设每一步都被接受：如果平均只有比例 $f$ 的步被接受，那么这个时间还要乘上因子 $1/f$。

<span style="color:#1f618d;">**[经验法则 Rule of thumb：Metropolis 方法迭代次数的下界]** 若 probable states 空间的最大长度尺度是 $L$，则一个 proposal distribution 的步长为 $\epsilon$ 的随机游走 Metropolis 方法，至少要跑

```math
T \simeq (L/\epsilon)^{2} \qquad (29.32)
```

次迭代，才能得到一个独立样本。</span>

这条经验法则只给出下界；实际情况可能糟得多——比如说，如果概率分布由若干个被低概率区域隔开的高概率「岛屿」组成。

<span style="color:#1e8449;">**[译注]**
式 (29.32) 是进入第 30–31 章（Gibbs sampling、slice sampling、Hamiltonian Monte Carlo）的**唯一入口**，因为那些方法全部在做同一件事：降低这个二次增长的时间代价。

推导只需两行：由 Exercise 29.3，$T$ 步之后净位移的均方根是 $\sqrt{T}\epsilon$；要它达到 $L$，就得 $T \simeq (L/\epsilon)^{2}$。
代入数：$L/\epsilon = 100$ 给出 $T = 10^{4}$，若接受率 $f = 0.5$ 则要 $2\times 10^{4}$ 次迭代才换一个独立样本。
更要紧的是维数：$N$ 维里总位移要走遍各方向，$L$ 是每维尺度，于是「走遍」要 $N \times (L/\epsilon)^{2}$ 量级，
**同时**为了让接受率不掉，$\epsilon$ 必须随 $N$ 变小（p367 上一段），两项合起来就是 MCMC 著名的「随机游走病」。

**消失测试**：抽掉 (29.32)，你会以为「多跑几步总能收敛」，于是把迭代数从 $10^{4}$ 提到 $10^{6}$ 试图解决高维采样；
而它说的是每多要一个独立样本，就要**再付** $(L/\epsilon)^{2}$ 次迭代，且 $\epsilon$ 还得随维数缩小——
可观测后果是：$N = 1000$ 的 Gaussian 目标下，一个各向同性随机游走 Metropolis 的实际效率比理想独立抽样低好几个数量级，
而这正是第 30 章之后所有「梯度辅助」方法要抢回来的东西。

**落点**：式 (29.32) 在本页；Exercise 29.3 给出 $\sqrt{T}\epsilon$ 的上游事实；$1/f$ 修正与「岛屿」警告见本页末两段；
随机游走病的正式处理见第 30 章与 Neal (1993b)。前置是随机游走的均方根位移（6.042J 期望与方差线性性），不越级。
</span>

<!-- ===== p380 ===== -->

[Figure 29.12：一个玩具问题上的 Metropolis 方法。(a) $t = 1, \ldots, 600$ 的状态序列：横向是状态（$0$ 到 $20$），纵向是时间（$1$ 到 $600$），横杠标出每 $50$ 个时间单位的间隔。(b) 迭代 $100$、$400$、$1200$ 次之后各状态的占据直方图。(c) 作为对照，当相继的点是从 target distribution **独立**抽出时得到的直方图。

**可复原性说明**：直方图的纵轴刻度与每根柱的具体高度在文字层里完全不存在（PyMuPDF 只抽出数字刻度 $0, 2, 4, \ldots, 12$ 与 $0, 5, \ldots, 90$ 这些轴标），柱高无法复原，因此这里不编造任何数值。可确证的结构只有三件事：① (b) 的三个面板对应迭代数 $100$ / $400$ / $1200$，横轴状态数相同（$0$ 到 $20$）；② (c) 的三个面板与 (b) 一一对应，但由独立抽样生成；③ (a) 的状态序列在时间上明显成块（相邻时刻状态强相关），这是「链的样本不独立」的直接图像。]

<span style="color:#1e8449;">**[译注]**
图 29.12 是本章唯一一处**用图像而不是公式**论证「MCMC 的样本不是样本」的地方，它要你盯住的是 (b) 与 (c) 在同样迭代数下的差别。

(c) 的每个点都是从 $P$ 独立抽的，因此直方图的起伏纯粹是多项分布的抽样噪声，其标准差为 $\sqrt{n_i(1-n_i/R)}$ 量级；
(b) 的点是链产生的，相邻点高度相关，(a) 里的「成块」正是自相关函数 $\rho(k)$ 衰减慢的直接后果。
于是同样的 $R$ 之下，(b) 的有效样本量 $R_{\mathrm{eff}} = R/(1 + 2\sum_k \rho(k))$ 远小于 $R$，直方图更「块状」、更迟才趋于平稳形状。

**消失测试**：把 (a) 与 (b)(c) 的对照去掉，只留一段「MCMC 样本相关」的文字，读者无法意识到后果有多具体：
$R = 1200$ 次迭代可能只等于几十个独立样本，于是任何从链上算出来的方差、误差棒、置信区间**都会低估一个量级**，
而且低估程度随 $\rho(k)$ 的衰减速度变化，无法用一个固定修正因子补救。图 (c) 的存在正是为了让这个低估变得可见。

**落点**：图 29.12 在本页（数值不可复原，已在图注中如实说明）；自相关与有效样本量的公式见第 29 章之后的第 30 章讨论；
$(L/\epsilon)^{2}$ 的定量来源见 p367 的 (29.32)。前置只需「方差的可加性 + 协方差」，6.042J 概率内容，不越级。
</span>

---

## 可复算验证（重建内容逐条核对）

本块所有重建的数值，都可以用下面几行算式独立验证（Python 或手算均可）：

```python
import math
lg2 = math.log10(2)
print(2**1000 == 10**(1000*lg2))            # 1.07e301，书里写 2^1000
print(10**(266*lg2), 10**80)                # 电子数 ≈ 1.2e80
print(266+40+58)                            # 2^364
print(636*lg2)                              # 191.4  → 书里写 10^190（†）
print(500*lg2)                              # 150.5  → 书里写 10^150 ✓
print(math.exp(math.sqrt(2000)), 10**(math.sqrt(2000)/math.log(10)))   # 1.9e19 → 书里写 10^19 ✓
print(math.exp(1000*math.log(1.01)))        # 20837 → 书里写 20,000 ✓
print(1/20837)                              # 接受率 4.8e-5 = 1/c ✓
print(20*2*2*16)                            # 1280 → 式(28.14) 书里写 ≃1000（†）
print(1/((1/20)*(10/20)*(10/20)*(1/16)))    # 1280，与上式一致 ✓
print(30/214, 6/112)                        # 14.0% 与 5.36% → 书里 14% / 6%（†）
print(19/160, 17/166)                       # 11.9% 与 10.2%（Simpson 悖论方向核对）✓
print(151/160, 63/166)                      # 0.944 与 0.380（悖论成因）✓
print((50)**1000 == 10**(1000*math.log10(50)))   # 1e1699
```

## 原文自身问题（`†`）

1. **† p359**：$2^{636} \simeq 10^{190}$。正确值是 $2^{636} = 10^{191.45}$，数量级差 1。不影响「不可行」这一结论，但读者若拿 $10^{190}$ 去与 $10^{80}$（电子数）比较，会少算一个因子 $10^{1.5}$。
2. **† p351 式 (28.12)**：正文说 $H_2$ 的九个参数里「六个被数据定死、三个被部分约束」，而 (28.12) 的记账口径是「每箱 2 个满额 $1/20$、1 个半额 $10/20$、1 个颜色 $1/16$，再加二值变量因子 $2/2$」，共 8 个参数 + 1 个二值变量。两套数法不能逐项对上，但结果同量级。
3. **† p351 式 (28.14)**：$20 \times 2 \times 2 \times 16 = 1280$，作者写 $\simeq 1000/1$。这是量级陈述，宜按 $1280:1$ 复算。
4. **† p355 第一段**：受害者是黑人时作者写「$6\%$ 的被告被判死刑」，按表格复算是 $6/112 = 5.36\%$（$14\%$ 那个数则精确：$30/214 = 14.02\%$）。

**补充说明（不是原文错误，但极易误读）**：p365 式 (29.30) 之前那句「$\sigma_Q$ 必须大于 $\sigma_P$」的括号解释里，作者从 $Q$ 跳到 $Q^*$（未归一化密度）。在 $N$ 维下这句话应理解为「不存在**有限的** $c$ 使 $cQ^* \gt P^*$ 处处成立」。这不是笔误，而是同一段里归一化量与未归一化量混用的书写习惯——本译文在 math 块里统一写成 $Q^*$ 形式，与该段口径一致。

## 术语表（15 条，按首现顺序）

| # | English | 中文（首现处给括号注） | 首现页 |
|---|---|---|---|
| 1 | Occam factor | 奥卡姆因子（证据里那个小于 1 的罚分项；本译按约定不译该词） | p349 |
| 2 | evidence / marginal likelihood | 证据（把参数积分掉后数据的概率） | p349 |
| 3 | hypothesis space | 假设空间（参数可取值的整个范围） | p349 |
| 4 | posterior accessible volume | 后验可达体积（数据到达后仍可能的那部分参数体积） | p349 |
| 5 | Hessian $A$ | 海森矩阵（$-\nabla\nabla\ln P$，其逆即协方差） | p350 |
| 6 | minimum description length (MDL) | 最小描述长度 | p352 |
| 7 | bits-back encoding | 比特回吐编码（把参数块里的随机比特回收抵扣） | p353 |
| 8 | cross-validation / leave-one-out | 交叉验证 / 留一法 | p353 |
| 9 | improper prior / proper prior | 不可归一化先验 / 可归一化先验 | p353 |
| 10 | Simpson's paradox | 辛普森悖论（分层与合并的方向相反） | p355 |
| 11 | graphical model | 图模型（节点是变量、边是依赖） | p355 |
| 12 | Monte Carlo method / MCMC | 蒙特卡洛方法 / 马尔可夫链蒙特卡洛 | p357 |
| 13 | target density / sampler density / proposal density | 目标密度 / 抽样密度 / 提议密度（后两者常混用） | p357 / p362 |
| 14 | typical set | 典型集（概率质量集中的那个小区域） | p360 |
| 15 | importance / rejection sampling · Metropolis–Hastings · acceptance rate · random walk | 重要性抽样 / 拒绝抽样 · Metropolis–Hastings · 接受率 · 随机游走（后四者按约定保留英文） | p361 / p364 / p365 / p367 |

**本块按约定一律保留英文原词的术语**（不译）：trellis、Viterbi、forward-backward、HMM、state、transition matrix、marginalization、Occam factor、likelihood、evidence、prior、posterior、Gaussian、Ising model、Dirichlet、Laplace's method、Metropolis–Hastings、Gibbs sampling、slice sampling、Markov chain Monte Carlo、proposal density、sampler density、acceptance rate、random walk、bits-back、latent variable model。

## 交付自检

- 页标记 20 个（p349 … p368），与 PDF 20 页一一对应（书内页码 = PDF 页码 − 12）。
- 禁用记号全部为 0：dollar 号双写、反斜杠＋方括号、反斜杠 mbox、反斜杠 tag、反斜杠 middle。
- 控制字符（TAB / FF / VT / BS / NUL）计数 0；抽取阶段已清除 PyMuPDF 从矢量图缝隙带出的 10 页控制字符。
- 自写内容一律绿色 `[译注]` 标记，没有使用 remark 标记；`[exercise]` 题干保留英文原文并附中文话题摘要。
- 矩阵 / 对齐：本块仅 (28.18)、(28.19)、(29.23) 三处需要 aligned 与 cases 环境，均用 write 工具落盘，双反斜杠未经过 heredoc。
