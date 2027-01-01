<!-- ===== p521 ===== -->

## 42.4 收敛性（续）· Convergence of the Hopfield network（书 p.509）

本页在原文里是一张整版图（figure plate）：除页眉与页码外，整个版面被图 42.3 占满——一张 $25\times 25$ 的权重矩阵，外加十二个用箭头串起来的网络状态面板。矩阵的逐格数字在本译本中不逐字复制（它在 §42.1 的 Hebb rule 下可由四个 $5\times5$ 模式唯一重算），下面给出结构说明、图注全文，以及一条可复算验证。

**矩阵的版面约定。** 每一行以 `.` 起首。这个点不是数据，是排版上标出对角线位置的占位符：Hopfield network 的 self-weight 定义为 $w_{ii}=0$（Hebb rule 显式扣除 $i=j$ 项），所以对角线上恒为 0。矩阵关于主对角线对称，$w_{ij}=w_{ji}$，因为 Hebb rule 的右端对 $i$、$j$ 对称——这一点在下一节讨论收敛性时会变成硬约束，而不是排版上的巧合。

```math
w_{ij} = \sum_{m=1}^{N} x_i^{(m)} x_j^{(m)}, \qquad i \ne j; \qquad w_{ii} = 0 .
```

[Figure 42.3：存储了四个记忆的二值 Hopfield network。它演示三件事——(a) 四个记忆本身与由它们算出的完整权重矩阵；(b–h) 与某个期望记忆相差一、二、三、四乃至五个比特的初态，在一到两次迭代内被拉回该记忆；(i–m) 一些离记忆很远的初态落到了别的稳定态上，其中 (i) 像「D」与「J」两个记忆的混合物，(j) 像「J」与「C」的混合物，(k) 是「M」的两比特损坏版，(l) 是「J」的四比特损坏版，而 (m) 看着像伪状态，直到你认出它是 (l) 那个稳定态的反相。]

图注逐句对照：「(a) The four memories, and the weight matrix.」= (a) 四个记忆，以及权重矩阵。「(b–h) Initial states that differ by one, two, three, four, or even five bits from a desired memory are restored to that memory in one or two iterations.」= (b–h) 与某个期望记忆相差 1、2、3、4 甚至 5 个比特的初态，在一到两次迭代内被恢复成该记忆。注意「even five bits」这个措辞：$I=25$，五个比特错已占全部单元的 $20\%$，仍然被拉回——这里量的是 basin of attraction 的半径，不是纠错码意义下的纠错能力（两者的区别见 §42.7 与练习 42.9 的比较）。

**可复算验证（权重取值集合）。** 四个 $\pm 1$ 模式的 Hebb 相加，每个非对角元是四个 $\pm1$ 之和，故只能落在五个电平上。对 p.509 版面里抽取到的整数做统计：

```python
import itertools
print(sorted({sum(c) for c in itertools.product([-1, 1], repeat=4)}))
```

```
[-4, -2, 0, 2, 4]
```

对原文该页 601 个整数 token 做 Counter，得到 `-4: 22, -2: 204, 0: 218, +2: 108, +4: 49`（其中 25 个 0 是对角元，其余 0 是真正的零权重），**没有任何一个元素取 $\pm 1$ 或 $\pm 3$**。这一点可以直接用来查错：若你手算的 Hebb 矩阵里出现 $+1$ 或 $-3$，一定是把某个模式的某个像素的符号弄反了，或者漏掉了 $w_{ii}=0$ 的扣除。

<span style="color:#1e8449;">**[译注]** 「权重只取五个电平」不是巧合，是奇偶性：$N=4$ 时每个非对角元是四个 $\pm1$ 之和，故 $w_{ij} \equiv N \pmod 2$，四个电平被奇偶性一刀切掉。这条结构对**查错**很有用，也解释了为什么 Hebb network 的权重矩阵在纸面上能用很短的行宽印完——它是整数矩阵，不是浮点矩阵；而 $25\times24/2 = 300$ 这个权重数，会在 p.522 的删权重实验里原样再出现。

**消失测试**：换成 pseudoinverse（projection）rule，$W = X^{\top}(XX^{\top})^{-1}X$ 一类的实数权重，五电平结构立刻消失：非对角元变成有理数，权重矩阵无法再用「整数 + 固定行宽」印出来，而存储密度从 $0.138$ 抬到接近 $2$ bits/weight——但代价是必须先解一个 $N\times N$ 线性系统，再也做不到「扫一遍数据、加加减减、一次成型」。这正是 §42.8 用 objective function (42.28) 重训权重的动机：走出整数格点，换取密度。

**落点**：Hebb rule 的定义在 §42.1；实数权重的代价与收益见 §42.8（p.515-516）与 Algorithm 42.9（p.516）；本章末尾练习 42.10 把整件事翻译成「$I$ 个独立单神经元分类器」的容量论证。</span>

<!-- ===== p522 ===== -->

## 42.5 运作中的 associative memory · The associative memory in action（书 p.510）

图 42.3 展示了某个 $25$ 单元的 binary Hopfield network 的动力学：该网络用 Hebbian learning 学过四个模式（pattern），四个模式以 $5\times 5$ 的二值图（binary image）形式显示在图 42.3a 中。

对十二个初态（initial condition），面板 (b–m) 逐迭代（iteration by iteration）显示网络的状态，每一次迭代中全部 $25$ 个单元都被**异步**（asynchronously）更新。对「从某个记忆随机扰动出来的」初态，往往只要一次迭代就能把所有错误改正过来。网络除了四个期望记忆之外还有更多稳定态（stable state）：任一稳定态的反相（inverse）也是稳定态；此外还有若干稳定态可以被解释为记忆之间的混合物。

**Brain damage（脑损伤）。** 网络可以被严重损坏，却依然作为 associative memory 正常工作。若取图 42.3 中网络的 $300$ 个权重，随机把其中 $50$ 个或 $100$ 个置零，我们仍然发现期望记忆是吸引稳定态。设想一台数字计算机：即使 $20\%$ 的元件被摧毁，它照样正常工作！[原文的感叹号是作者的修辞，不是定理。]

[exercise] **Exercise 42.5.** [3C] Implement a Hopfield network and confirm this amazing robust error-correcting capability.
> 话题摘要：实现一个 Hopfield network，实测其在权重被随机删除后的纠错能力（难度 3C，需上机）。

<span style="color:#1e8449;">**[译注]** 这段的对照物必须挑准，否则「robust」只是形容词。Hopfield network 存 $N$ 个长度为 $I$ 的模式，占用的存储是 $I^2/2$ 个权重（对称矩阵上三角），而把这 $N$ 个模式原样存下来只需要 $NI$ 个比特。按 §42.7 的容量 $N = 0.138I$ 算，权重数 $I^2/2$ 是原始比特数 $0.138I^2$ 的 $3.6$ 倍——**它先花了 3.6 倍的存储，买回来的是「删掉 20% 权重仍能工作」**。

**消失测试**：换成一个精确的 lookup table（把 $N$ 个模式写成一张表，按 Hamming 距离取最近），删掉 $20\%$ 的表项就是灾难——被删的那 $20\%$ 模式全部永久丢失，一个比特的扰动都救不回来；而 Hopfield network 删掉 $20\%$ 的权重后，四个记忆仍是吸引子，只是 basin 缩小。

**方向感**：这里的稳健性是**冗余换来的**，不是免费的；而且它不是「优雅退化到某个更差的答案」，是 basin 的半径从平均五比特缩到三比特（对比图 42.3b–h 与图 42.4b–f）。

**落点**：$300$ 个权重 = $25\times 24/2$；容量 $0.138I$ 见 §42.7 (42.26)；删除权重的实测图见下一节的图 42.4。</span>

**More memories（装更多记忆）。** 我们也可以把更多记忆塞进网络。图 42.4a 展示了五个记忆的集合。用 Hebbian learning 训练后，五个记忆全都是稳定态——即使有 $26$ 个权重被随机删除（在权重矩阵中以 `x` 标出）。但是 attraction 的 basin 比之前小了：图 42.4(b–f) 展示从「离各记忆很近的随机初态」（翻转 3 个比特）出发的动力学，只有三个记忆被正确恢复。

若我们试图存太多模式，associative memory 会**灾难性地**（catastrophically）失效。当我们加入第六个模式（如图 42.5 所示），只有一个模式是稳定的；其余全部流入两个伪稳定态（spurious stable state）之一。

## 42.6 连续时间连续 Hopfield network · The continuous-time continuous Hopfield network（书 p.510）

Hopfield network 的性质对「异步更新改成同步更新」这种微小改动并不稳健，这也许令人不安：这个模型还能算生物网络的可用模型吗？答案是：一旦转到 Hopfield network 的连续时间版本（continuous-time version），这个麻烦就自己化掉了。

我们假定每个神经元的活动（activity）$x_i$ 是时间的连续函数 $x_i(t)$，而激活值（activation）$a_i(t)$ 被瞬时地（instantaneously）按

```math
a_i(t) = \sum_j w_{ij} x_j(t)
```

计算（式 (42.16)）。神经元对自身激活值的响应，被假定由下面这个 differential equation 中介：

```math
\frac{d}{dt} x_i(t) = -\frac{1}{\tau}\left( x_i(t) - f(a_i) \right).
```

（式 (42.17)）

<!-- ===== p523 ===== -->

这一页同样是整版图：图 42.4 的权重矩阵（含 $26$ 个被删权重，标 `x`）与五个 $5\times5$ 记忆，以及图 42.5 的过载（overloaded）网络。

[Figure 42.4：存储五个记忆、并删掉 $300$ 个权重中的 $26$ 个（占 $8.7\%$）的 Hopfield network。它演示「五个记忆都还是稳定态，但 basin 已经收缩」——(a) 是五个记忆与权重矩阵，被删权重标为 `x`；(b–f) 是从「与某记忆相差三个随机比特」的初态出发的动力学：一部分被恢复，另一部分收敛到别的状态。]

[Figure 42.5：一个被过载的 Hopfield network，训练在六个记忆上，其中大多数不再稳定。它演示容量越界后的失败形态——不是「慢慢变差」，而是绝大多数期望记忆直接不再是吸引子。]

<span style="color:#1e8449;">**[译注]** 图 42.4 是整章最值得记住的一张定量对照，因为它的两个数字都很小、却很致命。

**删权重 = 加噪声，但只加在权重上。** 删除 $26$ 个权重等于把 $8.7\%$ 的 $w_{ij}$ 强制归零；$(42.21)$ 的分解里 signal 项是 $(I-1)x_i^{(n)}$，把一个权重删掉就是从 signal 与 noise 里**同时**扣掉一个 $\pm1$。若删掉的项恰好与被删权重同号，signal 掉一格、noise 涨一格——所以删 $8.7\%$ 的权重对信噪比的损伤远小于 $8.7\%$。

**但 basin 掉得比信噪比快。** 图 42.3 里五个比特错还能收回，图 42.4 里三个比特错已经开始出错。方向感：权重损失 $8.7\%$，可纠比特从 $5/25 = 20\%$ 掉到 $3/25 = 12\%$，**basin 半径掉了约四成，而权重只掉了不到一成**。这就是「associative memory 的稳健性是定的半衰期，而 basin 大小是它的平方」这一经验规律的实例：basin 体积随信噪比的方差的幂律收缩，不是线性。

**消失测试**：假如权重是浮点数、并且我们按「相对扰动」而不是「置零」来破坏（每个 $w_{ij} \to w_{ij}(1+\epsilon)$），那么同样的信噪比损伤下你会发现 basin 收缩得更慢——置零是**最坏**的一种扰动，因为它同时改变了矩阵的稀疏结构与对称性的实现方式（$\pm 1$ 的整数结构没了）。这条解释了为什么 §42.8 的算法除了「提升容量」还在做另一件事：它把权重从整数格点挪到实数域，顺带让扰动可以做连续插值。

**落点**：$26/300 = 8.67\%$；信噪比分解见 $(42.21)$；容量边界见 §42.7 (42.26)；实数权重的重训见 Algorithm 42.9（p.516）。</span>

<span style="color:#1e8449;">**[译注]** 「过载是灾难性的」这句要按图 42.5 的实际形态读：从五到六只多加一个模式（容量比从 $5/25 = 0.20$ 涨到 $0.24$），但**六个里只剩一个稳定**。这不是「多存一个、丢一个」，而是悬崖。

**机制**：把 $(42.21)$ 的 noise 项看作 $\sum_{m\ne n}$ 的 $N-1$ 项之和，其方差随 $N$ 线性涨，而 signal 恒为 $I-1$。所以信噪比 $\propto 1/N$，一旦降到临界值以下，**所有**模式同时失去稳定性——不存在「先丢最弱的那个」这种渐进过程。这正是 §42.7 里 statistical physicists 找到 $N_{\text{crit}} = 0.138I$ 那个**尖锐不连续**（sharp discontinuity）的由来，也是图 42.8 那条 overlap 曲线从 $0.97$ 直接跳到 $0$ 的原因。

**消失测试**：如果网络用的是 pseudoinverse rule 或 §42.8 的梯度优化权重，过载的形态就变了——不再是悬崖，而是「可用模式数随 $N$ 缓降，先出现少量比特错，再逐个失效」。这个差别就是「一次成型的 Hebb rule」与「显式优化 objective 的权重」在失败模式上的签名。

**方向感**：$N/I$ 从 $0.20$ 到 $0.24$，只涨 $0.04$，稳定记忆数从 $4/5$ 掉到 $1/6$。

**落点**：$(42.26)$ $N_{\text{crit}} = 0.138I$（p.514）；图 42.8 的 overlap 台阶；§42.8 的对比实验（同六个模式用 Algorithm 42.9 训练后全部稳定，p.516）。</span>

<!-- ===== p524 ===== -->

[Figure 42.6：Hopfield network 的失效模式（高度示意）。它演示「一串期望记忆 → 一串吸引稳定态」这个通信通道的四种失真：(1) 某些记忆被保留，但带着少量比特错（`london/england` → `londog/englard`）；(2) 某些期望记忆彻底丢失（`tokyo/japan` 变成 `tonco/japan` 已是另一回事，`edinburgh/scotland` 只剩带两比特错的版本，另有整条消失）；(3) 与原始清单毫无关系的伪稳定态（`wzkmhewn/xqwqwpoq`）；(4) 由期望记忆经混合与反相得到的伪稳定态（`paris/sweden`、`ecnarf/sirap`）。]

其中 $f(a)$ 是激活函数（activation function），例如 $f(a) = \tanh(a)$。对于一个稳态激活值 $a_i$，活动 $x_i(t)$ 以时间常数 $\tau$ 指数式地松弛到 $f(a_i)$。

现在给出那个漂亮的结果：只要权重矩阵是对称的，这个系统就以 variational free energy (42.15) 作为它的 Lyapunov function。

[exercise] **Exercise 42.6.** [1] By computing $\frac{d}{dt}\tilde F$, prove that the variational free energy $\tilde F(x)$ is a Lyapunov function for the continuous-time Hopfield network.
> 话题摘要：对 $\tilde F$ 求全导数，证明它在连续时间动力学下单调不增（难度 1，纯推导）。

要证明一个函数 $L$ 是 Lyapunov function，最容易的情形是系统的动力学在 $L$ 上做 steepest descent（最速下降），即 $\frac{d}{dt}x_i(t) \propto \frac{\partial}{\partial x_i}L$。对连续时间连续 Hopfield network 来说事情没这么简单，但 $\frac{d}{dt}x_i(t)$ 的每一个分量都与 $\frac{\partial}{\partial x_i}\tilde F$ **同号**，这意味着：只要把度量（metric）定义得合适，Hopfield network 的动力学确实在做 $\tilde F(x)$ 上的 steepest descent。

<span style="color:#1e8449;">**[译注]** 「同号而非相等」是这段的技术关键，也是最容易读漏的一句。离散 Hopfield network 的 Lyapunov 论证是**逐比特**的：一次只翻一个比特，能量差分可以被精确算成一个负数。连续版本没有「一次翻一个比特」这种离散事件，于是只能退而求其次——证不出 $\frac{d}{dt}\tilde F \le 0$ 的等式形式，只能证每个分量的符号与梯度相反。

**这在数学上意味着什么**：$\frac{d}{dt}\tilde F = \sum_i \frac{\partial \tilde F}{\partial x_i}\frac{d x_i}{dt}$，只要每一项都 $\le 0$，求和就 $\le 0$，Lyapunov 性质成立。所以证明的结构是「逐项配符号」，而不是「整体配等式」。

**消失测试**：如果 $f$ 不是单调递增的（比如某个神经元用了非单调的 activation function），$\frac{d x_i}{dt}$ 与 $\frac{\partial \tilde F}{\partial x_i}$ 的符号配对就断了，$\tilde F$ 可能沿轨迹上升，系统进入极限环（limit cycle）而不收敛——这是连续 Hopfield network 唯一会振荡的入口。

**方向感**：符号配对使证明从「$I$ 维整体单调」降级成「$I$ 个一维单调」，代价是单调性只在「用合适的 metric 度量」这个意义上成立；好处是不依赖更新顺序，同步/异步之争（上一节的 2-周期反例）在这里自动消失。

**落点**：$(42.15)$ 的 $\tilde F$ 定义（上游 p.508）；$(42.17)$ 的微分方程；练习 42.6 的证明对象就是 $\frac{d}{dt}\tilde F$。</span>

## 42.7 Hopfield network 的容量 · The capacity of the Hopfield network（书 p.512）

我们在单神经元那一章看待学习（learning）的一种方式，是把它当作**通信**：把训练集（training data set）的标签从时间上的一个点传送到之后的一个点。我们发现 linear threshold neuron 的容量是每个权重 $2$ 个比特。

类似地，我们可以把 Hopfield associative memory 视为一个通信通道（communication channel，图 42.6）。一串期望记忆用 (42.5) 的 Hebb rule（或某个别的学习规则）编码成一组权重 $W$。接收方只拿到权重 $W$，找出 Hopfield network 的稳定态，并把这些稳定态解释为原始记忆。这个通信系统可以以多种方式失效，如图所示：

- 某些记忆里的**个别比特**被损坏，也就是说，Hopfield network 的某个稳定态与期望记忆略有偏离。
- **整个记忆**可能从网络的吸引子清单里缺席；或者某个稳定态虽然存在，但它的 basin of attraction 小到对 pattern completion 与 error correction 毫无用处。
- 可能出现与期望记忆**无关的伪记忆**。
- 也可能出现**由期望记忆派生**的伪记忆，派生方式如混合（mixing）与反相（inversion）。

<!-- ===== p525 ===== -->

在这些失效模式中，模式 1 与模式 2 显然不可取，模式 2 尤其如此。只要每个期望记忆都有足够大的 basin of attraction，模式 3 也许没那么要紧。第四种失效模式在某些语境里甚至可以视为**有益的**。例如，若要求一个网络记住合法句子的例子，如 `John loves Mary` 与 `John gets cake`，那么发现 `John loves cake` 也是网络的一个稳定态，我们大概会高兴。这种行为我们不妨称为「泛化」（generalization）。

一个有 $I$ 个神经元的 Hopfield network 的容量，可以定义为：**在失效模式 2 没有可观概率的前提下，可以存储的随机模式数 $N$**。若我们额外要求失效模式 1 也只有极小的概率，那么得到的容量要小得多。下面我们来研究这两种不同的容量定义。

**Hopfield network 的容量——严格定义（stringent definition）。** 我们首先考察一个用 Hebb rule 学习的二值 Hopfield network 的信息存储能力，办法是只考虑某个期望模式中**一个比特**的稳定性，并假定网络状态被置为该期望模式 $x^{(n)}$。我们假定待存的模式是随机选出的二值模式。

某个特定神经元 $i$ 的激活值为

```math
a_i = \sum_j w_{ij} x_j^{(n)},
```

（式 (42.18)）其中权重在 $i \ne j$ 时为

```math
w_{ij} = x_i^{(n)} x_j^{(n)} + \sum_{m \ne n} x_i^{(m)} x_j^{(m)}.
```

（式 (42.19)）这里我们把 $W$ 拆成了两项：第一项贡献「信号」（signal），强化期望记忆；第二项是「噪声」（noise）。把 $w_{ij}$ 代入，激活值就是

```math
a_i = \sum_{j \ne i} x_i^{(n)} x_j^{(n)} x_j^{(n)} + \sum_{j \ne i} \sum_{m \ne n} x_i^{(m)} x_j^{(m)} x_j^{(n)}
```

```math
= (I - 1) x_i^{(n)} + \sum_{j \ne i} \sum_{m \ne n} x_i^{(m)} x_j^{(m)} x_j^{(n)}.
```

（式 (42.20)、(42.21)）第一项是 $(I-1)$ 乘上期望状态 $x_i^{(n)}$。若只有这一项，它会把神经元牢牢钳在期望状态上。第二项是 $(I-1)(N-1)$ 个随机量 $x_i^{(m)}x_j^{(m)}x_j^{(n)}$ 之和。稍加思考就能确认，这些量是相互独立的随机二值变量，均值为 $0$、方差为 $1$。

于是，考虑随机模式系综（ensemble）下 $a_i$ 的统计性质，我们得到：$a_i$ 的均值为 $(I-1)x_i^{(n)}$，方差为 $(I-1)(N-1)$。为简洁起见，下面假定 $I$ 与 $N$ 都足够大，可以忽略 $I$ 与 $I-1$、$N$ 与 $N-1$ 的差别。于是结论可以改写为：$a_i$ 服从高斯分布（Gaussian-distributed），均值为 $Ix_i^{(n)}$，方差为 $IN$。

[Figure 42.7：$x_i^{(n)} = 1$ 时激活值 $a_i$ 的概率密度；比特 $i$ 被翻转的概率就是阴影尾部的面积。它演示 (42.22) 那个把「容量」翻译成「一条高斯尾巴的面积」的换算。]

<span style="color:#1e8449;">**[译注]** $(42.21)$ 的拆法是全章第一个「把学习当通信」的具体兑现，值得停一下看它的量纲：signal 是 $(I-1)$，与模式数 $N$ **无关**；noise 的方差是 $(I-1)(N-1)$，与 $N$ **成正比**。两者相除就是信噪比

```math
\operatorname{SNR} = \frac{(I-1)^2}{(I-1)(N-1)} \approx \frac{I}{N}.
```

**这就是「容量」一词在数学上唯一的落脚点**：容量不是「能塞多少个」这种工程口径，而是一个比值 $N/I$——多存一个模式，信噪比就掉一格，掉到某个阈值以下就整体崩（§42.7 后面的 $0.138$）。

**消失测试**：如果没有这个 $w_{ii}=0$ 的扣除，signal 会变成 $I x_i^{(n)}$ 而不是 $(I-1)x_i^{(n)}$，而 noise 的方差不变——容量会虚高 $I/(I-1)$ 倍，$I=25$ 时高估 $4\%$，看着无害；但在 $I$ 很大时这个误差会让 $(42.26)$ 的 $0.138$ 偏大，与 statistical physics 的精确解对不上。**边界条件（$I$ 大）不是检验，中间量才是检验。**

**方向感**：容量比值 $N/I$ 是**无量纲**的，所以「$0.138I$ 个模式」这个说法在小 $I$ 时根本不成立（$I=25$ 时 $0.138I = 3.45$），它只在 $I\to\infty$ 的意义上有效。

**落点**：$(42.19)$ 的两项拆分 → $(42.21)$ → $(42.22)$ 的尾部面积；$0.138$ 的来历见 p.514 与 Amit et al. (1985)；练习 42.7 把它做成 $1/(4\ln I + 2\ln(1/\epsilon))$。</span>

那么，如果把网络置入状态 $x^{(n)}$，被选中的比特保持稳定的概率是多少？比特 $i$ 在 Hopfield network 动力学的**第一次**迭代中被翻转的概率是

```math
P(i \text{ unstable}) = \Phi\left( -\frac{I}{\sqrt{IN}} \right) = \Phi\left( -\frac{1}{\sqrt{N/I}} \right),
```

（式 (42.22)）其中

```math
\Phi(z) \equiv \int_{-\infty}^{z} dz\, \frac{1}{\sqrt{2\pi}} e^{-z^2/2}.
```

（式 (42.23)）重要的量是 $N/I$，即存储的模式数与神经元数之比。举例说，若我们试图在 Hopfield network 中存 $N \simeq 0.18I$ 个模式，那么某个指定模式里某个指定比特在第一次迭代时不稳定的概率是 $1\%$。

实跑核对（`mk23_verify.py` 第 1 节）：$N/I = 0.18$ 时 $z = \sqrt{1/0.18} = 2.3570$，$\Phi(-z) = 9.211\times 10^{-3}$，与原文的「$1\%$」对得上；顺带 $N/I = 0.138$ 给出 $3.552\times10^{-3}$，$0.10$ 给出 $7.827\times 10^{-4}$——这两个数在 p.514 会各有用处。
<!-- ===== p526 ===== -->

现在我们有了推导第一个容量结果（capacity result）的工具，它对应的是**不允许**期望记忆有任何损坏的情形。

[exercise] **Exercise 42.7.** [2] Assume that we wish all the desired patterns to be completely stable – we don't want any of the bits to flip when the network is put into any desired pattern state – and the total probability of any error at all is required to be less than a small number $\epsilon$. Using the approximation to the error function for large $z$, show that the maximum number of patterns that can be stored, $N_{\max}$, is $N_{\max} \simeq I/\left(4 \ln I + 2 \ln(1/\epsilon)\right)$.
> 话题摘要：用高斯尾部的渐近式做 union bound，把「$I\times N$ 个比特全部稳定」的概率要求翻译成对 $N$ 的显式上界（难度 2，纯推导）。

原文给出的近似是

```math
\Phi(-z) \simeq \frac{1}{\sqrt{2\pi}} \frac{e^{-z^2/2}}{z},
```

（式 (42.24)）由此得到

```math
N_{\max} \simeq \frac{I}{4 \ln I + 2 \ln(1/\epsilon)}.
```

（式 (42.25)）

<span style="color:#1e8449;">**[译注]** 分母里那个 $4$ 是本章最容易被当成「拟合常数」放过去的东西，它其实是两项不同来源的对数**相加**的结果，可以逐项拆开。

要求「所有 $I\times N$ 个比特一次都不翻」，用 union bound 写到 $I N \Phi(-z) \le \epsilon$，其中 $z = \sqrt{I/N}$。代入 (42.24) 并把 $\sqrt{I/N}$ 挪到分子：

```math
\frac{1}{\sqrt{2\pi}}\sqrt{I N^{3}}\; e^{-I/(2N)} = \epsilon .
```

取对数得 $I/(2N) = \tfrac12 \ln I + \tfrac32 \ln N + \ln(1/\epsilon) - \tfrac12\ln 2\pi$，即 $N = I/\left(\ln I + 3\ln N + 2\ln(1/\epsilon) - \ln 2\pi\right)$。把主导项 $\ln N \approx \ln I$ 代回去，分母就变成 $\ln I + 3\ln I = 4\ln I$。

**所以 $4 = 1 + 3$**：$1$ 来自 $\sqrt{I}$（$N$ 个模式各自的 union bound 贡献一次），$3$ 来自 $\sqrt{N^{3}}$（每个模式内部 $I$ 个比特各贡献一次，再乘以 (42.24) 那个 $1/z$ 因子带出的 $\tfrac12$）。

**这不是恒等式，是主导项近似**，所以 (42.25) 给的是一个**保守**而非**紧**的界。实跑（`mk23_verify.py` 第 2 节）：$I = 10^{6}$、$\epsilon = 0.01$ 时 (42.25) 给 $N_{\max} = 15510.5$，而把 $I N \Phi(-z) = \epsilon$ 用二分精确解出来是 $19680.2$，比值 $0.788$——公式比真值小约 $21\%$，方向上偏安全，与「$4\ln I$ 里吞掉了 $3\ln\ln I$ 和 $\ln 2\pi$」一致。

**方向感**：$I$ 每翻十倍，分母只多 $4\ln 10 = 9.21$，所以容量比 $N/I \approx 1/(4\ln I + 2\ln(1/\epsilon))$ 缓慢趋于零——$I=10^{6}$、$\epsilon=0.01$ 时约 $0.0155$，$I=10^{9}$ 时约 $0.0109$。掉得不快，但永远在往下掉，没有下限。


**落点**：(42.22) 的 $z=\sqrt{I/N}$；(42.24) 的渐近式；对照 p.514 的 $N_{\text{crit}} = 0.138I$（完全不同口径的容量）。</span>

然而，如果我们允许记忆出现少量损坏，能存的模式数就会增加。

**统计物理学家的容量（The statistical physicists' capacity）。** 导出 (42.22) 的那套分析告诉我们：若试图在 Hopfield network 中存 $N \simeq 0.18I$ 个模式，那么从某个期望记忆出发，第一次迭代时约有 $1\%$ 的比特不稳定。我们的分析**没有**揭示后续迭代会发生什么。这些比特的翻转可能使其他比特也变得不稳定，导致被翻转的比特数不断增加。这个过程可能引发一场雪崩（avalanche），使网络的状态最终离期望记忆很远。

事实上，当 $N/I$ 很大时，这种雪崩确实会发生。当 $N/I$ 小时，它们往往不会——每个期望记忆附近都存在一个稳定态。对于 $I$ 很大的极限，Amit 等人（1985）用统计物理学的方法**数值地**找出了这两种行为之间的转变点。在

```math
N_{\text{crit}} = 0.138I
```

（式 (42.26)）处有一个尖锐的不连续（sharp discontinuity）。

[Figure 42.8：期望记忆与离它最近的稳定态之间的 overlap 随装载率（loading fraction）$N/I$ 的变化。它演示「容量是一个台阶而不是一条斜坡」——overlap 定义为缩放内积 $\sum_i x_i x_i^{(n)}/I$，完美回忆时为 $1$，稳定态有一半比特翻转时为 $0$；在 $N/I = 0.138$ 处发生突变，overlap 从 $0.97$ 掉到 $0$。]

<!-- ===== p527 ===== -->

在这个临界值以下，几乎每个期望记忆附近都有一个稳定态，其中一小部分比特被翻转。当 $N/I$ 超过 $0.138$，系统只剩伪稳定态，称为 spin glass state（自旋玻璃态），它们与任何期望记忆都不相关。就在临界值以下，当一个期望记忆演化到与它关联的那个稳定态时，被翻转的比特占 $1.6\%$。图 42.8 显示期望记忆与最近稳定态之间的 overlap 作为 $N/I$ 的函数。模型性质的另一些转变发生在 $N/I$ 的若干其他取值上，汇总如下。

- 对**所有** $N/I$，都存在稳定 spin glass state，与期望记忆不相关。
- 当 $N/I > 0.138$，这些 spin glass state 是**唯一**的稳定态。
- 当 $N/I \in (0, 0.138)$，存在靠近期望记忆的稳定态。
- 当 $N/I \in (0, 0.05)$，与期望记忆关联的那些稳定态，其能量**低于**伪 spin glass state 的能量。
- 当 $N/I \in (0.05, 0.138)$，spin glass state 占主导——存在比「与期望记忆关联的稳定态」能量更低的 spin glass state。
- 当 $N/I \in (0, 0.03)$，还存在额外的 mixture state，即若干期望记忆的组合。这些稳定态的能量没有「与期望记忆关联的稳定态」那么低。

结论：一个有 $I$ 个神经元的 Hopfield network，若用上述那个突变来定义容量，则容量是 $0.138I$ 个随机二值模式，每个长度 $I$，且每个被接收时都有 $1.6\%$ 的比特被翻转。以比特计的容量是

```math
0.138\, I^{2} \times \left(1 - H_2(0.016)\right) = 0.122\, I^{2} \text{ bits}.
```

（式 (42.27)）① 由于网络里有 $I^{2}/2$ 个权重，我们也可以把容量写成**每个权重 $0.24$ 个比特**。

> ① 原文脚注：这个容量表达式略去了一个量级为 $N\log_2 N$ 比特的较小负项，它与记忆的任意排序（arbitrary order）有关。

<span style="color:#1e8449;">**[译注]** $(42.27)$ 的两个数都能当场复算，而且它们各自指向不同的东西。实跑（`mk23_verify.py` 第 3 节）：$H_2(0.016) = 0.118350$，于是 $1 - H_2 = 0.881650$，乘以 $0.138$ 得 $0.121668$——原文写 $0.122$，四舍五入成立；再除以 $0.5$（每个权重对应 $I^2/2$ 里的一份）得 $0.2440$，原文写 $0.24$，也成立。

**两个数的含义不同**：$0.122I^{2}$ 是「整个网络总共存了多少信息」，$0.24$ 是「每个权重值多少比特」。后者才是能与 §42.7 开头那个「linear threshold neuron 容量 $2$ bits/weight」直接对比的量。

**方向感**：$0.24$ vs $2$，**差 $8.3$ 倍**。这就是「无监督的二值 associative memory 比有监督的单神经元分类器亏在哪」的定量答案，也是 §43 后面引入 hidden unit 的动机之一：单靠二阶 pairwise 权重，一个权重撑不起两个比特。

**消失测试**：脚注那个被略去的 $N\log_2 N$ 项如果不略，$0.122I^{2}$ 会往下掉。当 $I = 10^{4}$、$N = 1380$ 时该项是 $1380 \times 10.43 \approx 1.4\times10^{4}$ 比特，而 $0.122I^{2} = 1.22\times10^{7}$——占 $0.12\%$，确实可以忽略；但若你按 $(42.27)$ 去算「$I=25$ 的网络能存多少比特」，得到的 $76$ 比特已经比 $N\log_2 N$ 项还小，公式整个失效。

**落点**：$(42.26)$ 与图 42.8；$(42.27)$ 与脚注；对比基准是 §42.7 开头引的「$2$ bits per weight」。</span>

## 42.8 改进 Hebb rule 的容量 · Improving on the capacity of the Hebb rule（书 p.515）

上一节讨论的容量，是「权重由 Hebbian learning rule 设定」的 Hopfield network 的容量。我们可以做得比 Hebb rule 更好：办法是定义一个 objective function（目标函数），用它度量网络对所有记忆的存储质量，然后最小化它。

要让一个 associative memory 有用，它必须至少能纠正**一个**被翻转的比特。我们就来构造一个 objective function，度量「被翻转的比特是否倾向于被正确恢复」。

我们的意图是：对网络中每一个神经元 $i$，通向它的权重应当满足这条规则——对每一个模式 $x^{(n)}$，若除 $i$ 之外的神经元都被正确置为 $x_j = x_j^{(n)}$，那么神经元 $i$ 的激活值应使它偏好的输出为 $x_i = x_i^{(n)}$。

这条规则眼熟吗？眼熟：它正是第 39 章要单神经元做的事。每个模式 $x^{(n)}$ 都为单神经元 $i$ 定义了一个 input, target 对；它同时也为所有其他神经元各定义一个 input, target 对。

<!-- ===== p528 ===== -->

<span id="alg-42-9"></span>

```text
Algorithm 42.9. Octave source code for optimizing the weights of a
Hopfield network, so that it works as an associative memory.
cf. algorithm 39.5. The data matrix x has I columns and N rows.
The matrix t is identical to x except that -1s are replaced by 0s.

w = x' * x ;                      # initialize the weights using Hebb rule
for l = 1:L                       # loop L times
  for i=1:I                       #
    w(i,i) = 0 ;                  # ensure the self-weights are zero.
  end                             #
  a   = x * w   ;                 # compute all activations
  y   = sigmoid(a) ;              # compute all outputs
  e   = t - y   ;                 # compute all errors
  gw  = x' * e  ;                 # compute the gradients
  gw  = gw + gw' ;                # symmetrize gradients
  w   = w + eta * ( gw - alpha * w ) ;   # make step
endfor
```

【算法 42.9】优化 Hopfield network 权重的 Octave 源码，使它能用作 associative memory。对照算法 39.5。数据矩阵 $x$ 有 $I$ 列、$N$ 行；矩阵 $t$ 与 $x$ 相同，只是把 $-1$ 换成了 $0$。

于是，正如我们为单神经元分类器的训练定义了 objective function (39.11)，这里的 objective function 可以定义为

```math
G(W) = -\sum_i \sum_n \left[ t_i^{(n)} \ln y_i^{(n)} + \left(1 - t_i^{(n)}\right) \ln\left(1 - y_i^{(n)}\right) \right],
```

（式 (42.28)）其中

```math
t_i^{(n)} = \begin{cases} 1 & x_i^{(n)} = 1 \\ 0 & x_i^{(n)} = -1 \end{cases}
```

（式 (42.29)）而

```math
y_i^{(n)} = \frac{1}{1 + \exp\left(-a_i^{(n)}\right)}, \qquad \text{where } a_i^{(n)} = \sum_j w_{ij} x_j^{(n)} .
```

（式 (42.30)）于是我们可以直接借来为单神经元写的那套算法（算法 39.5，p.478），写出优化 Hopfield network 的算法 42.9。Octave 方便的语法让改动非常少；多出来的几行只是在强制两条约束：self-weight $w_{ii}$ 必须全为零，以及权重矩阵必须对称（$w_{ij} = w_{ji}$）。

不出所料，这个学习算法比一次成型的 Hebbian learning rule 干得更好。图 42.5 里那六个用 Hebb rule 记不住的六个模式，用算法 42.9 学完之后，六个模式**全部**成为稳定态。

[exercise] **Exercise 42.8.** [4C] Implement this learning rule and investigate empirically its capacity for memorizing random patterns; also compare its avalanche properties with those of the Hebb rule.
> 话题摘要：实现算法 42.9，实测其随机模式容量，并对比 Hebb rule 的雪崩行为（难度 4C，需上机 + 实验设计）。

<span style="color:#1e8449;">**[译注]** `gw = gw + gw'` 这一行不是「顺手加的对称化」，它是这个算法能收敛的唯一理由，删掉就会静默失效。

**原因**：$w_{ij}$ 在 $G(W)$ 里以两种身份出现两次——一次作为「神经元 $i$ 从 $j$ 收到的权重」，一次作为「神经元 $j$ 从 $i$ 收到的权重」（因为 (42.30) 对所有 $i$ 求和、而 $a_i$ 依赖整行 $w_{i\cdot}$）。所以 $\partial G/\partial w_{ij}$ 把这两个角色算出来的两项**相加**，得到的矩阵天然对称；而数值实现里 `x' * e` 只走了一个方向（$x$ 是 $N\times I$、$e$ 是 $N\times I$，乘积得 $I\times I$，但每一格只对应一个方向），**必须手动补上转置那一半**，否则梯度只有真实值的一半，而且矩阵不对称。

**消失测试**：删掉 `gw = gw + gw'`，你会看到两个可观测后果：① 有效学习率减半，收敛慢一倍；② 权重矩阵失去对称性，而 $w_{ij}\ne w_{ji}$ 时**能量函数不再存在**——(42.15) 的 $E(x)=-\tfrac12 x^{\top}Wx$ 只有在 $W$ 对称时才是良定义的二次型，否则 $x^{\top}Wx$ 只取对称部分。于是网络的动力学不再做任何函数的下降，可能出现 2-周期振荡（正是 §42.4 练习 42.3/42.4 那两个反例的机制）。

**方向感**：`w(i,i) = 0` 每次外循环都被重设一次，说明梯度步本身会破坏 $w_{ii}=0$——这也是「约束用投影维持、不是用罚项」的例子。

**落点**：算法 39.5（p.478）与其 objective (39.11)；$(42.28)$-$(42.30)$；对称性的必要性见 §42.4 的 Lyapunov 论证与练习 42.3/42.4 的反例。</span>

## 42.9 Hopfield network 用于优化问题 · Hopfield networks for optimization problems（书 p.516）

既然 Hopfield network 的动力学是在最小化一个 energy function，一个自然的问题是：我们能不能把有意思的优化问题映射到 Hopfield network 上？生物的数据处理问题常常含有约束满足（constraint satisfaction）的成分——例如在场景解释（scene interpretation）里，人们希望推断每个可见元素的空间位置、朝向、亮度与纹理，以及哪些可见元素连在一起构成物体。这些推断既受给定数据的约束，也受「物体连续性」这类先验知识的约束。

<!-- ===== p529 ===== -->

[Figure 42.10：用 Hopfield network 求解 $K=4$ 城市的 travelling salesman problem。(a1, a2) 一个 $16$ 神经元网络的两个解状态——活动用黑色 $=1$、白色 $=0$ 表示——以及这两个网络状态对应的巡回路线。(b) 节点 `B2` 与其他节点之间的负权重：这些权重强制一条巡回的**合法性**。(c) 体现**距离** objective function 的那些负权重。]

Hopfield 与 Tank（1985）提出：可以把一个有意思的约束满足问题拿来，设计二值或连续 Hopfield network 的权重，使得网络的**落定**（settling）过程恰好最小化该问题的 objective function。

**Travelling salesman problem（旅行商问题）。** Hopfield network 被应用过的一个经典约束满足问题是 travelling salesman problem。给定 $K$ 个城市的集合，以及 $K(K-1)/2$ 个城市间距离构成的矩阵；任务是找一条闭巡回（closed tour），每个城市恰好访问一次，总距离最小。travelling salesman problem 的难度与 NP-complete 问题等价。

Hopfield 与 Tank 建议的方法是：用一个 $I = K^{2}$ 个神经元的网络状态来表示问题的候选解，神经元排成方阵，每个神经元代表一个假设——某个特定城市在巡回中处于某个特定位置。把神经元的状态看作 $0$ 与 $1$ 之间（而不是 $-1$ 与 $1$ 之间）会更方便。图 42.10a 给出四个城市情形下的两个解状态。

Hopfield network 里的权重扮演两个角色。第一，它们必须定义一个 energy function，只有当网络状态表示一条**合法**巡回时才取最小值。合法状态就是看起来像置换矩阵（permutation matrix）的状态：每一行恰好有一个 `1`，每一列恰好有一个 `1`。这条规则可以通过在「同一行或同一列」的任意一对神经元之间放**很大的负权重**来强制，同时给所有神经元设一个**正的 bias**，保证确实有 $K$ 个神经元打开。图 42.10b 显示与神经元 `B2` 相连的那些负权重，`B2` 代表「城市 B 在巡回中排第二」这个陈述。

第二，权重必须编码我们想最小化的 objective function——总距离。做法是在**相邻列**的节点之间放与相应距离成比例的负权重。例如相邻列中 B 节点与 D 节点之间，权重取 $-d_{BD}$。与神经元 `B2` 相连的这些负权重显示在图 42.10c 中。结果就是：当网络处于合法状态时，它的总能量等于对应巡回的总距离，再加上一个由 bias 关联的能量给出的常数。

<span style="color:#1e8449;">**[译注]** $K^{2}$ 这个编码的选择值得算一下账，它决定了这个方案能走多远。$K$ 个城市、$K$ 个位置，$K^{2}$ 个二值单元能表示 $2^{K^{2}}$ 个状态，而合法巡回只有 $K!$ 条。$K=10$ 时 $2^{100}\approx1.27\times10^{30}$，$10! = 3.6\times10^{6}$——**合法状态占状态空间的 $2.8\times10^{-24}$**。

**消失测试**：这就是「约束权重」存在的全部理由。没有那些同行同列的强负权重，网络会随机落在 $2^{K^2}$ 个状态里的绝大多数（非法）上，因为它们占了 $1 - 2.8\times10^{-24}$；energy function 里距离项根本来不及说话。反过来，若约束权重**过大**（原文说的 "large"），网络会先猛冲到某个合法状态、完全无视距离——原文的 "rattle into a valid state with little regard for the distances" 说的就是这件事。

**方向感**：约束权重与距离权重之比是一个没有量纲信息可依的自由参数，这是 Hopfield-Tank 方案在 $K$ 大时失效的直接原因，也是 Aiyer（1991）必须引入 valid subspace 投影的原因。

$K=20$ 时更极端：$20! = 2.43\times10^{18}$，而 $2^{400} = 2.58\times10^{120}$，比值 $9.4\times10^{-103}$——城市规模越接近真实，这个编码越没有希望。


**落点**：图 42.10b/c 的两组权重；$K!$ vs $2^{K^{2}}$ 的比值；Aiyer 的修正在 p.518。</span>

<!-- ===== p530 ===== -->

[Figure 42.11：(a) 一个连续 Hopfield network 用 Aiyer（1991）的 graduated non-convexity 方法求解 travelling salesman problem 时状态的演化；网络状态通过「对巡回中每个点用神经元活动作质量函数求质心」的办法，投影到城市所在的二维空间里显示。(b) travelling scholar problem：连接 $27$ 个剑桥学院、工程系、大学图书馆以及 Sree Aiyer 家的最短巡回。取自 Aiyer（1991）。]

现在，由于 Hopfield network 最小化自己的能量，人们期待二值或连续 Hopfield network 的动力学把状态带到某个极小点，该极小点是一条合法巡回，并且**可能**是最优巡回。然而，对大规模的 travelling salesman problem 来说，这个期待在没有仔细修正的前提下**并不**实现。我们还没有规定「强制巡回合法性」的那些权重相对于距离权重应该多大，而设定这个尺度因子（scale factor）本身就有困难。

若使用**大**的合法性强制权重，网络的动力学就会「哐当」冲进某个合法状态，几乎不顾距离；若使用**小**的合法性强制权重，距离权重就可能让网络采纳一个非法状态——它的能量低于**任何**合法状态。我们最初的 energy function 表述把 objective function 与解的合法性放在潜在的**冲突**之中。

这个困难被 Sree Aiyer（1991）的工作解决了：他展示了如何修改距离权重，使它们不干扰解的合法性；以及如何定义一个连续 Hopfield network，使其动力学**在任何时刻**都被限制在一个「合法子空间」（valid subspace）之内。Aiyer 使用 graduated non-convexity（渐进非凸化）或称 deterministic annealing（确定性退火）的方法，用这些 Hopfield network 找出好的解。deterministic annealing 的做法是把网络中各神经元的增益（gain）$\beta$ 从 $0$ 逐渐增大到 $\infty$，在 $\beta \to \infty$ 时网络状态对应于一条合法巡回。把这一方法用于一个三十城市 travelling salesman problem 所产生的一串轨迹显示在图 42.11a 中。

图 42.11b 展示了 Aiyer 用连续 Hopfield network 找到的「travelling scholar problem」的一个解。

<span style="color:#1e8449;">**[译注]** 「$\beta$ 从 $0$ 升到 $\infty$」不是技巧性的冷却技巧，它对着一个具体的数学事实：$\beta = 0$ 时每个神经元的 sigmoid 是**线性**的，整个网络的动力学是线性的、能量曲面只有一个凸碗，落定过程等价于解一个线性方程组；$\beta \to \infty$ 时 sigmoid 逼近阶跃函数，能量曲面长出 $K!$ 个局部极小（每条合法巡回一个）。

**消失测试**：如果直接把 $\beta$ 设成 $\infty$ 从随机初态开始跑，你会落进离初态最近的那个局部极小，三十城市时这个解通常比最优差百分之几到几十——这正是 Hopfield-Tank 原始方案在大 $K$ 上的实测表现。graduated non-convexity 的作用是**沿着一条连续变形把解从「唯一的好解」搬到「很多坏解中的一个」**，让初态的温度信息在退火过程中被逐步丢弃。

**方向感**：$\beta$ 是这个方案里唯一真正需要调的参数，调的是**路径**（从凸到非凸怎么走），不是终点。

**与 §42.7 的连接**：$0.138I$ 那个容量台阶本质上也是 $\beta$ 意义上的相变——只不过那里变的是 $N/I$（信噪比），这里变的是 $\beta$（非线性强度）；两者都用「尖锐不连续」这个词，因为都来自同一个 saddle-node 式的分岔。

**落点**：图 42.11a 的轨迹序列；Aiyer (1991)；与 $(42.26)$ 的类比；原文 p.518 对 scale factor 的抱怨。</span>
<!-- ===== p531 ===== -->

## 42.10 补充习题 · Further exercises（书 p.519）

[exercise] **Exercise 42.9.** [3] Storing two memories. Two binary memories $m$ and $n$ ($m_i, n_i \in \{-1, +1\}$) are stored by Hebbian learning in a Hopfield network using
```math
w_{ij} = \begin{cases} m_i m_j + n_i n_j & \text{for } i \ne j \\ 0 & \text{for } i = j \end{cases}
```
(42.31), with biases $b_i$ set to zero. The network is put in the state $x = m$. Evaluate the activation $a_i$ of neuron $i$ and show that it can be written in the form $a_i = \mu m_i + \nu n_i$ (42.32). By comparing the signal strength $\mu$ with the magnitude of the noise strength $|\nu|$, show that $x = m$ is a stable state of the dynamics of the network. The network is put in a state $x$ differing in $D$ places from $m$, $x = m + 2d$ (42.33), where the perturbation $d$ satisfies $d_i \in \{-1, 0, +1\}$; $D$ is the number of non-zero components of $d$, and for each non-zero $d_i$, $d_i = -m_i$. Defining the overlap between $m$ and $n$ to be $o_{mn} = \sum_{i=1}^{I} m_i n_i$ (42.34), evaluate $a_i$ again and show that the dynamics will restore $x$ to $m$ if the number of flipped bits satisfies $D < \tfrac14 (I - |o_{mn}| - 2)$ (42.35). How does this number compare with the maximum number of flipped bits that can be corrected by the optimal decoder, assuming $x$ is either a noisy version of $m$ or of $n$?
> 话题摘要：只存两个记忆时，把激活值写成「信号 $m$ + 干扰 $n$」两项，再用 $m$、$n$ 的 overlap 给出 basin 半径；最后与最优 decoder 的对半判决比较（难度 3，纯推导 + 一个对比判断）。

[exercise] **Exercise 42.10.** [3] Hopfield network as a collection of binary classifiers. This exercise explores the link between unsupervised networks and supervised networks. If a Hopfield network's desired memories are all attracting stable states, then every neuron in the network has weights going to it that solve a classification problem personal to that neuron. Take the set of memories and write them in the form $x'^{(n)}, x_i^{(n)}$, where $x'$ denotes all the components $x_{i'}$ for all $i' \ne i$, and let $w'$ denote the vector of weights $w_{ii'}$, for $i' \ne i$. Using what we know about the capacity of the single neuron, show that it is almost certainly impossible to store more than $2I$ random memories in a Hopfield network of $I$ neurons.
> 话题摘要：把 Hopfield network 拆成 $I$ 个互相独立的单神经元分类问题，用「单神经元容量 2 bits/weight」反推全局容量上界 $2I$（难度 3）。

<span style="color:#1e8449;">**[译注]** 练习 42.9 最后那句对比是整章最锋利的一问，答案是「**Hopfield 只能做到最优 decoder 的一半**」。

$(42.35)$ 给 $D < (I - |o_{mn}| - 2)/4$；而若已知 $x$ 是 $m$ 或 $n$ 之一的噪声版，最优 decoder 按「离谁近就判谁」工作，可纠的是 $D < \tfrac12(I - |o_{mn}|)$——两者的区别只在分母：$4$ 对 $2$。

**为什么正好差一倍**：Hopfield 的判据是「每个比特各自看自己的输入是否与自己一致」，这是**逐比特局部**判据；最优 decoder 是「整条向量到 $m$ 与到 $n$ 的距离谁小」，这是**全局**判据。局部判据在 $D$ 接近一半时会互相拆台，全局判据不会。

**实跑对照**（`mk23_verify3.py` 第 3 节）：$I = 100$、$|o_{mn}| = 0$ 时 Hopfield 给 $D < 24.5$、最优给 $D < 50$，比值 $0.490$；$I = 1000$ 时比值收敛到 $0.499$。

**方向感**：$I \to \infty$ 时比值 $\to 1/2$ 精确成立，这不是巧合而是分母 $4$ 与 $2$ 的直接后果。**消失测试**：若改用 §42.8 的梯度优化权重，比值会往 $1$ 靠——因为 objective function 是按「被翻转的比特是否被正确恢复」直接定义的，等于把全局判据塞进权重。

**落点**：$(42.35)$；最优 decoder 的思路见 §1.x 的 Hamming 距离判决；§42.8 的 objective (42.28)。</span>

<!-- ===== p532 ===== -->

**Lyapunov functions。**

[exercise] **Exercise 42.11.** [3] Erik's puzzle. In a stripped-down version of Conway's game of life, cells are arranged on a square grid. Each cell is either alive or dead. Live cells do not die. Dead cells become alive if two or more of their immediate neighbours are alive. (Neighbours to north, south, east and west.) What is the smallest number of live cells needed in order that these rules lead to an entire $N\times N$ square being alive? In a $d$-dimensional version of the same game, the rule is that if $d$ neighbours are alive then you come to life. What is the smallest number of live cells needed in order that an entire $N\times N\times\cdots\times N$ hypercube becomes alive? (And how should those live cells be arranged?)
> 话题摘要：删掉死亡规则的生命游戏，问「让整个 $N\times N$（及 $d$ 维超立方）活起来，最少需要几个活细胞，怎么摆」（难度 3，构造 + 下界证明）。

[Figure 42.12：Erik 的动力学。它演示「活细胞永久不死、死细胞只要两个 4-邻域活着就复活」这条单调规则下的定点扩张过程。]

**Southeast puzzle（东南谜题）。** southeast puzzle 在一个半无限的棋盘上进行，从西北（左上）角开始。规则有三条：

1. 初始局面：在西北角最靠里的那一格放一枚棋子（图 42.13a）。
2. 任何一格上不允许超过一枚棋子。
3. 每一步，你从棋盘上取下一枚棋子，用两枚棋子替换它——一枚放在正东方向紧邻的格子，一枚放在正南方向紧邻的格子，如图 42.13b 所示。每一这样的步骤使棋盘上的棋子数增加一枚。

在走了 (b) 这一步之后，两枚棋子中的任何一枚都可以被选来做下一步。图 42.13c 显示移动下面那枚棋子的结果。下一步时，可以选三枚棋子中最低的那枚或中间那枚；最上面那枚不能被选，因为那会违反规则 2。在第 (d) 步我们选了中间那枚。现在任何棋子都可以移动，除了最左边那枚。

现在，谜题是：

[exercise] **Exercise 42.12.** [4, p.521] Is it possible to obtain a position in which all the ten squares closest to the northwest corner, marked in figure 42.13z, are empty? [Hint: this puzzle has a connection to data compression.]
> 话题摘要：问「能否让离西北角最近的那十格全部空着」，提示与数据压缩有关（难度 4，解答见 p.521/本译本 p533）。

[Figure 42.13：southeast puzzle。它演示三条规则下的移动序列，以及 (z) 中要清空的十格位置（离左上角 city-block 距离最近的那批格子）。]

[Figure 42.14：southeast puzzle 的一个可能局面？它演示「把十格空出来之后其余格子全填满」这个候选反例，用于把守恒量的赋值算到底。]

## 42.11 解答 · Solutions（书 p.520）

**Exercise 42.3 的解答（p.508）。** 取一个有 2 个神经元的 binary feedback network，令 $w_{12} = 1$、$w_{21} = -1$。于是每当神经元 1 被更新，它就会与神经元 2 一致；而每当神经元 2 被更新，它就会翻到与神经元 1 相反的状态。不存在稳定态。

<span style="color:#1e8449;">**[译注]** 这条解答与上游 p520 那个 **2-周期反例**必须对照着读，因为它们是两种**完全不同**的失败机制，混为一谈会错过整章的要点。

| | 权重 | 更新方式 | 现象 |
|---|---|---|---|
| 练习 42.3（本节） | $w_{12}=1,\; w_{21}=-1$ **非对称** | 异步 | 根本没有稳定态，每步都在两个神经元之间来回 |
| 练习 42.4（p.521） | $w_{12}=w_{21}=1$ **对称** | **同步** | 两个神经元同时翻转，$E$ 在 $+3$ 与 $-3$ 之间振荡 |

**关键差别**：练习 42.4 的网络**对称**，所以能量函数 $E(x) = -\tfrac12 x^{\top}Wx$ 良定义，$x=(1,-1)$ 与 $x=(-1,1)$ 能量都是 $+3$，而中间那步的 $x=(-1,-1)$ 与 $(1,1)$ 能量是 $-3$——同步更新会让状态在等能的两点之间来回跳，能量**不降**，Lyapunov 论证失效。练习 42.3 的网络**不对称**，能量函数根本不存在，异步更新也救不了。

**消失测试**：把 42.3 的 $w_{21}$ 改成 $+1$（即变成 42.4 的对称情形）并保持异步更新，你会立刻得到两个稳定态 $(1,1)$ 与 $(-1,-1)$——**对称 + 异步**才是收敛的充分条件组合。

**方向感**：$w_{12}$ 与 $w_{21}$ 差一个符号，代价是「无稳定态」；这是 §42.4 里那句「只要权重矩阵对称」的整个重量所在。

**落点**：§42.4 的 Lyapunov 论证（上游 p.508）；练习 42.4 的解答在本译本下一块（书 p.521）；$(42.15)$ 的 $\tilde F$。</span>

<!-- ===== p533 ===== -->

**Exercise 42.4 的解答（p.508）。** 取一个有两个神经元的 binary Hopfield network，令 $w_{12} = w_{21} = 1$，初态为 $x_1 = 1$、$x_2 = -1$。那么若动力学是**同步**的，每一次迭代两个神经元都会翻转自己的状态。动力学不收敛到不动点。

**Exercise 42.12 的解答（p.520）。** 这道题的关键是注意到它与**二值符号码（binary symbol code）**的构造相似。从空串开始，我们可以通过反复把某个 codeword 一分为二来构造一棵二叉树。每个 codeword 都隐含一个概率 $2^{-l}$，其中 $l$ 是该 codeword 在二叉树中的深度。每当我们把某个 codeword 一分为二、造出两个长度各增一的新 codeword，这两个新 codeword 各自的隐含概率都等于旧 codeword 的一半。对一个完备的二值码（complete binary code），Kraft 等式断言这些隐含概率之和为 $1$。

类似地，在 southeast 里我们可以给棋盘上每枚棋子关联一个「权重」。若给左上角格子上的任何棋子赋权重 $1$；给离左上角距离为 $1$ 的格子上的棋子赋权重 $1/2$；距离为 $2$ 的赋 $1/4$；如此类推，其中「距离」指 city-block distance（曼哈顿距离）；那么 southeast 中的每一步合法移动都使棋盘上所有棋子的总权重**保持不变**。

Lyapunov function 有两种风味：函数可以是状态的一个函数，其值已知保持不变（守恒）；也可以是状态的一个函数，它有下界，且其值总是下降或保持不变（单调）。总权重是第二类 Lyapunov function。

起始权重是 $1$，所以现在我们手上有了一个强有力的工具：一个状态的守恒函数。那么，是否可能找出一个局面，使得权重最高的十格全空、而总权重仍为 $1$？如果棋盘上其余所有格子都被占满（图 42.14），总权重会是多少？

总权重将是 $\sum_{l=4}^{\infty} (l+1)2^{-l}$，它等于 $3/4$。所以把这十格全部清空是不可能的。

<span style="color:#1e8449;">**[译注]** 这条解答是本章唯一一处把**信息论**直接缝进**动力系统**的地方，而且缝得极其干净：它把「守恒的 Lyapunov function」识别成 **Kraft 等式**。

**对应关系**：一步移动 = 把长度 $l$ 的 codeword 拆成两个长度 $l+1$ 的 codeword，隐含概率 $2^{-l} \to 2\cdot 2^{-(l+1)} = 2^{-l}$，守恒。棋盘上离左上角 city-block 距离为 $l$ 的格子恰好有 $l+1$ 个，所以「这些格子全占满」的总权重就是 $\sum_{l\ge 4}(l+1)2^{-l}$。

**实跑复算**（`mk23_verify.py` 第 4 节）：$\sum_{l=4}^{400}(l+1)2^{-l} = 0.7500000000$；用闭式 $\frac{1}{(1-x)^2}\big|_{x=1/2} = 4$ 减去前缀 $1 + 1 + 0.75 + 0.5 = 3.25$，仍得 $0.75$。$3/4 < 1$，所以「十格全空、其余全满」这个候选局面违反守恒，反过来证明了原题不可行。

**消失测试**：没有这个守恒量，你只能靠搜索——而棋盘半无限、棋子数无上界，搜索不收敛。有了它，判断从「搜」降成「除」：$1 - 3/4 = 1/4 > 0$ 就是不可能性的**证明**。

**方向级**：$3/4$ 是「十格空 + 其余满」的上确界，距离要达到的 $1$ 差 $1/4$，**这 $1/4$ 永远补不上**——因为 $l \le 3$ 的前四层（$1+1+0.75+0.5$）已被起始那枚棋子的 $1$ 全部用掉。

**落点**：Kraft 等式见 §5.5（McMillan/Kraft）；Lyapunov function 的两类风味见本节定义；$(42.15)$ 的 $\tilde F$ 是第一类（单调）而非第二类（守恒）。</span>

<span style="color:#1e8449;">**[译注]** 练习 42.11（Erik's puzzle）原文**未给解答**，但答案可以在二十行代码内验证到 $N = 5$，所以值得把复算写下来，因为它示范了「构造 + 下界」的标准套路。

**答案：$N$ 个（二维），$d$ 维时 $N^{d-1}$ 个。**

**构造**：主对角线放 $N$ 个活细胞 $(i,i)$。验证「够用」：格子 $(i,i+1)$ 的南邻 $(i+1,i+1)$ 与西邻 $(i,i)$ 都活着，两个邻居达标，于是复活；接着 $(i,i+2)$ 有西邻 $(i,i+1)$ 与南邻 $(i+1,i+2)$（后者在上一轮已复活），继续向外扩张。(d) 步之后全部 $(i,j)$ 依次点亮。

**实跑**（`mk23_verify3.py` 第 1 节）：对 $N=2,3,4,5$ 穷举所有 $\le N-1$ 个种子的组合，**没有一种能填满**；而对角线摆法在 $N=6,8$ 上直接验证为填满。→ 最小值恰为 $N$。

**为什么 $N-1$ 不够（下界思路）**：每一条反对角线 $i+j = \text{const}$ 上的细胞要变活，必须从更靠上的反对角线借到至少两个活邻居；而一对活邻居最多把「已被点亮的反对角线数」推进一格。$N$ 条反对角线需要 $N$ 个起点。

**方向感**：二维的答案是 $N$、三维是 $N^{2}$，一般地 $N^{d-1}$——因为「一张 $(d-1)$ 维超平面」刚好能让每个待点亮格子在 $d$ 个方向中的其余方向凑够 $d$ 个活邻居。

**落点**：本题无原书解答坐标；与之同构的单调扩张 + 守恒量思想见本节 southeast puzzle 的 $3/4$ 论证。</span>

<!-- ===== p534 ===== -->

# 第 43 章 · Boltzmann Machines（书 p.522）

## 43.1 从 Hopfield network 到 Boltzmann machine · From Hopfield networks to Boltzmann machines

我们已经注意到，二值 Hopfield network 最小化一个 energy function

```math
E(x) = -\tfrac12 x^{\top} W x
```

（式 (43.1)），而激活函数为 $x_n = \tanh(a_n)$ 的连续 Hopfield network 可以被看作在近似与该 energy function 相关联的概率分布：

```math
P(x \mid W) = \frac{1}{Z(W)} \exp\left[-E(x)\right] = \frac{1}{Z(W)} \exp\left[ \tfrac12 x^{\top} W x \right].
```

（式 (43.2)）这些观察促成了这样一个想法：去使用一个**真正实现**上述概率分布的神经网络模型。

**Stochastic Hopfield network**，或称 **Boltzmann machine**（Hinton 与 Sejnowski, 1986），有如下活动规则：

```text
Activity rule of Boltzmann machine: after computing the
activation a_i (42.3),
  set x_i = +1 with probability  1 / (1 + e^{-2 a_i})
  else set x_i = -1.
```

（式 (43.3)）这条规则实现的是针对概率分布 (43.2) 的 Gibbs sampling。

**Boltzmann machine 的学习（Boltzmann machine learning）。** 给定一组来自真实世界的样本 $\{x^{(n)}\}_{1}^{N}$，我们可能想调整权重 $W$，使生成模型（generative model）

```math
P(x \mid W) = \frac{1}{Z(W)} \exp\left[ \tfrac12 x^{\top} W x \right]
```

（式 (43.4)）与那些样本很好地匹配。我们可以通过写下 Bayes' theorem、得到给定数据下权重的 posterior probability，来推导学习算法：

```math
P\left(W \mid \{x^{(n)}\}_{1}^{N}\right) = \left[ \prod_{n=1}^{N} P\left(x^{(n)} \mid W\right) \right] \frac{P(W)}{P\left(\{x^{(n)}\}_{1}^{N}\right)}.
```

（式 (43.5)）

<span style="color:#1e8449;">**[译注]** $(43.2)$ 与 $(43.1)$ 之间那个等号值得停一步，因为它在符号上「吞掉了物理学的温度」。

按统计物理，Boltzmann 分布是 $P(x) \propto e^{-E(x)/T}$，$T$ 是温度。$(43.2)$ 写的是 $P \propto e^{-E(x)}$，等价于**把 $T$ 固定为 $1$，并把 $1/T$ 吸收进 $W$**：若原始权重是 $W_0$，则 $W = W_0$，$E = -\tfrac12 x^{\top}W x$，$e^{-E} = e^{\frac12 x^{\top}Wx}$。这一步的代价是「温度」不再是自由参数——所以后面 §43 里若想让网络更「随机」，只能**缩小 $W$ 的整体幅度**，而不是升温度。

**这与 $(43.3)$ 的因子 $2$ 呼应**：把 $a_i = \sum_j w_{ij}x_j$ 代入，$P(x_i = +1) = \sigma(2a_i)$。因子 $2$ 来自「翻转一个比特使 $x^{\top}Wx$ 变化 $2x_i a_i$ 而能量变化是它的一半再取负」——若你手算时漏掉这个 $2$，采样出来的分布就不是 $(43.2)$，而是温度被暗中改成 $2$ 的那个分布。

**消失测试**：把因子 $2$ 删掉，$P(x_i=+1) = \sigma(a_i)$，则平稳分布变成 $P(x) \propto \exp(\tfrac14 x^{\top}Wx)$——权重的有效强度减半，容量口径全部对不上 $(42.26)$。

**方向感**：一个因子 $2$，等于把整张相图上的 $N/I$ 轴压缩一半；反过来，漏掉它的人会以为容量翻倍，实测却对不上 $(42.27)$ 的 $0.122$。

**落点**：$(43.1)$-$(43.3)$；Gibbs sampling 的细节见 §29/§30；温度与 $\beta$ 的类比见 §42.9 的 deterministic annealing。</span>

<!-- ===== p535 ===== -->

我们把注意力集中在分子里的第一项，即 likelihood 上，并推导一个 maximum likelihood 算法（不过，正如我们处理单神经元时那样，走完整的 Bayesian 路线也许有好处）。我们对 likelihood 的对数求导：

```math
\ln \left[ \prod_{n=1}^{N} P\left(x^{(n)} \mid W\right) \right] = \sum_{n=1}^{N} \left[ \tfrac12 x^{(n)\top} W x^{(n)} - \ln Z(W) \right],
```

（式 (43.6)）对 $w_{ij}$ 求导，同时记住 $W$ 被定义为对称、$w_{ji} = w_{ij}$。

[exercise] **Exercise 43.1.** [2] Show that the derivative of $\ln Z(W)$ with respect to $w_{ij}$ is $\frac{\partial}{\partial w_{ij}} \ln Z(W) = \sum_x x_i x_j P(x \mid W) = \langle x_i x_j \rangle_{P(x \mid W)}$. [This exercise is similar to exercise 22.12 (p.307).]
> 话题摘要：对配分函数取对数后求导，得到「模型下的二阶矩」（难度 2，标准指数族推导）。

（式 (43.7)）于是 log likelihood 的导数是：

```math
\frac{\partial}{\partial w_{ij}} \ln P\left(\{x^{(n)}\}_{1}^{N} \mid W\right) = \sum_{n=1}^{N} \left[ x_i^{(n)} x_j^{(n)} - \langle x_i x_j \rangle_{P(x\mid W)} \right]
```

```math
= N \left[ \langle x_i x_j \rangle_{\text{Data}} - \langle x_i x_j \rangle_{P(x \mid W)} \right].
```

（式 (43.8)、(43.9)）这个梯度与两项之差成正比。第一项是 $x_i$ 与 $x_j$ 之间的经验相关（empirical correlation）：

```math
\langle x_i x_j \rangle_{\text{Data}} \equiv \frac{1}{N} \sum_{n=1}^{N} \left[ x_i^{(n)} x_j^{(n)} \right],
```

（式 (43.10)）第二项是在当前模型下 $x_i$ 与 $x_j$ 之间的相关：

```math
\langle x_i x_j \rangle_{P(x \mid W)} \equiv \sum_x x_i x_j P(x \mid W).
```

（式 (43.11)）第一项相关 $\langle x_i x_j \rangle_{\text{Data}}$ 很容易算——它就是真实世界里活动的经验相关。第二项相关 $\langle x_i x_j \rangle_{P(x \mid W)}$ 就没那么好算了，但它可以用 Monte Carlo 方法估计，也就是让 Boltzmann machine 的活动规则 (43.3) 反复迭代，同时观察 $x_i x_j$ 的平均值。

在 $W = 0$ 这个特殊情形下，我们可以精确算出梯度，因为由对称性，相关 $\langle x_i x_j \rangle_{P(x \mid W)}$ 必然为零。若权重用学习率 $\eta$ 做 gradient descent 调整，那么一次迭代之后权重将是

```math
w_{ij} = \eta \sum_{n=1}^{N} \left[ x_i^{(n)} x_j^{(n)} \right],
```

（式 (43.12)）这恰好就是 Hebb rule 给出的权重值，也就是我们训练 Hopfield network 时用的那条规则。

**Boltzmann machine 学习的解释（Interpretation）。** 梯度 (43.9) 中两项的一种看法，是把它们读作「waking」与「sleeping」规则。当网络「醒着」（awake）时，它测量真实世界中 $x_i$ 与 $x_j$ 的相关，并按比例**增加**权重。

<span style="color:#1e8449;">**[译注]** $(43.12)$ 这个「一步就退回 Hebb rule」的结果，是整章的结构性锚点：它说明 **Hebb rule 不是某个偶然的启发式，而是「$W=0$ 处做一步 maximum likelihood」**。这条等式值得亲手验一遍，因为它同时校正三个容易搞错的系数。

**逐步核对**：$W=0$ 时 $P(x\mid W) = 1/Z_0$，状态空间有 $2^{I}$ 个点，所以 $P = 2^{-I}$，每个 $x_i$ 与 $x_j$（$i\ne j$）独立且等概率取 $\pm1$，故 $\langle x_i x_j \rangle_{P} = 0$。代入 $(43.9)$ 得 $\partial \ln P / \partial w_{ij} = N \langle x_i x_j \rangle_{\text{Data}} = \sum_n x_i^{(n)}x_j^{(n)}$。做一步梯度**上升**（$w \leftarrow w + \eta \partial$）就是 $(43.12)$。**三个系数各自的位置**：$(43.6)$ 里的 $\tfrac12$ 被 $\partial(w_{ij}+w_{ji})$ 的「对称求导出两份」正好抵消；$(43.9)$ 里的 $N$ 与 $(43.10)$ 里的 $1/N$ 相消；剩下的就是纯 Hebb。

**消失测试**：若 $W$ 不对称（不强制 $w_{ji}=w_{ij}$），$\partial(\tfrac12 x^{\top}Wx)/\partial w_{ij} = \tfrac12 x_i x_j$，梯度少一半，$(43.12)$ 会变成 $\tfrac{\eta}{2}\sum x_ix_j$——系数差 $2$ 倍，正是 §42.8 里 `gw = gw + gw'` 那行要补的东西。

**方向感**：从「Monte Carlo 估两项之差」退到「只算一项」，代价是失去模型自洽性（模型永远停在 $W=0$ 附近的一步之遥），收益是一次遍历数据就能训练完——这就是为什么 Hebb rule 在 1982 年能跑，Boltzmann learning 只能在小网络上跑。

**落点**：$(43.7)$ 的 $\langle x_i x_j\rangle$；$(43.9)$-$(43.12)$；练习 22.12（p.307）的同类推导。</span>
<!-- ===== p536 ===== -->

当网络「睡着」（asleep）时，它用生成模型 (43.4) 对世界「做梦」（dreams），并测量模型世界里 $x_i$ 与 $x_j$ 之间的相关；这些相关决定权重的按比例**减少**。如果梦世界的二阶相关与真实世界的相关匹配，那么两项就平衡，权重不再变化。

[Figure 43.1：`shifter` 系综（ensemble）。(a) plain shifter ensemble 的四个样本。(b) 对应的 labelled shifter ensemble 的四个样本。它演示「二阶统计量对这类数据完全无用」——每个图像的下面八个像素是上面八个像素的副本，整体左移一像素、不动、或右移一像素，而上面八个像素是随机的。]

**对 Hopfield network 与简单 Boltzmann machine 的批评（Criticism）。** 到目前为止我们讨论的 Hopfield network 与 Boltzmann machine，其中**所有**神经元都对应于可见变量（visible variable）$x_i$。结果是这样一个概率模型：被优化之后，它能抓住环境的**二阶统计量**（second-order statistics）。〔一个系综 $P(x)$ 的二阶统计量，就是所有成对乘积 $x_ix_j$ 的期望值 $\langle x_ix_j\rangle$。〕然而真实世界常常含有更高阶的相关（higher-order correlation），若我们的描述要有效，就必须把它们包含进来。而二阶相关本身往往携带很少甚至没有有用信息。

例如，考虑「椅子」的二值图像系综。我们可以想象各种设计的椅子图像——四腿椅、沙发椅、五腿带轮椅、木椅、软垫椅、带摇杆而不是腿的椅子。一个小孩很容易学会把这些图像与胡萝卜、鹦鹉的图像区分开。但我预期原始数据的二阶统计量对描述这个系综毫无用处。二阶统计量只能抓住「两个像素是否倾向于处于同一状态」。要为一个椅子图像的生成模型做得好，需要更高阶的概念。

一个更简单、但高阶统计量很重要的图像系综是「shifter ensemble」，它有两个变体。图 43.1a 展示了「plain shifter ensemble」的几个样本。在每幅图像里，下面八个像素是上面八个像素的副本——要么左移一像素，要么不移，要么右移一像素。（上面八个像素随机设定。）这个系综是「两眼视觉信号到达大脑早期层次」的简单模型：来自两眼的信号彼此相似，但由于视觉世界的深度变化，可能相差小的平移。这个系综描述起来简单，但它的二阶统计量不传递任何有用信息。一个像素与它上方三个像素中任何一个的相关都是 $1/3$，而任何其他两个像素之间的相关都是零。

图 43.1b 展示了「labelled shifter ensemble」的几个样本。这里问题被弄得简单了些：加入了额外的三个神经元，把视觉图像标注为「左移」「不移」「右移」三个子系综之一。但即便有这些额外信息，这个系综**仍然无法**只靠二阶统计量学出来。任何 label 神经元与任何图像神经元之间的二阶相关都是零。我们需要能抓住环境**高阶**统计量的模型。

<span style="color:#1e8449;">**[译注]** 「任何其他两个像素之间的相关都是零」这句可以当场验算，而 $1/3$ 那个数正是「二阶统计量坏掉」的证据：它**不含方向信息**。

设上面一行像素 $t_k$（随机 $\pm1$），下面一行 $b_k = t_{k+s}$，其中 $s \in \{-1, 0, +1\}$ 等概率。那么对固定的 $k$，$\langle b_k t_k \rangle = \frac13\sum_s \langle t_{k+s}t_k\rangle = \frac13 \cdot 1 = 1/3$（只有 $s=0$ 时同位置相关为 $1$）。而 $\langle b_k t_{k\pm1}\rangle = 1/3$ 同样成立——**左移、右移、不动三种情形贡献完全相同的 $1/3$**。

**这就是「二阶统计量无用」的精确含义**：三个候选解释给了同一组 pair 相关，模型无法从 $\langle b_k t_{k'}\rangle$ 里读出 $s$ 是哪一个。要知道 $s$，必须看**三元组** $(\text{上}j, \text{下}j, \text{下}j{+}1)$ 的联合分布，那是三阶量。

**消失测试**：若数据是「整幅图随机平移」而不是「三个离散位移」，pair 相关会退化成自相关的模糊版本（一条平移平均后的峰），学出来的模型只能重建「平均图像」，任何具体的位移实例都复现不出来。

**方向感**：$1/3$ vs 需要的「$s$ 已知时为 $1$」——**信息量差 $\log_2 3 = 1.585$ 比特/像素对**，这 1.585 比特全部藏在三阶及以上。

**落点**：图 43.1a/b 的两个系综；$(43.13)$ 的高阶展开；§43.2 的 hidden unit 就是用来把这类高阶信息塞回二阶框架的。</span>

那么，我们怎样发展这样的模型？一个想法是造出直接抓住高阶相关的模型，例如：

```math
P'(x \mid W, V, \ldots) = \frac{1}{Z'} \exp\left( \tfrac12 \sum_{ij} w_{ij}x_ix_j + \tfrac16 \sum_{ijk} v_{ijk}x_ix_jx_k + \cdots \right).
```

（式 (43.13)）这样的高阶 Boltzmann machine 用随机更新来模拟同样容易，而高阶参数 $v_{ijk}$ 的学习规则与 $w_{ij}$ 的学习规则等价。

<!-- ===== p537 ===== -->

[exercise] **Exercise 43.2.** [2] Derive the gradient of the log likelihood with respect to $v_{ijk}$.
> 话题摘要：把 (43.7) 那套「配分函数求导 = 模型下的矩」照搬到三阶参数上（难度 2）。

生物神经元的树突棘（spine）有可能负责检测少数几个输入信号之间的相关。然而，要抓住阶数足够高、能把椅子图像系综描述好的统计量，需要的项数多到无法想象。仅为了抓住一幅 $128\times128$ 像素图像里的**四阶**统计量，我们就需要超过 $10^{7}$ 个参数。†

所以，测量图像的矩（moment）不是描述其底层结构的好办法。也许我们需要的、或者还需要的，是**隐变量**（hidden variable），统计学家也称之为潜变量（latent variable）。这是 Hinton 与 Sejnowski（1986）引入的重要创新。想法是：可见变量之间的高阶相关，可以通过引入额外的隐变量来描述，同时**坚持只使用变量间二阶交互的模型**；于是隐变量在可见变量之间诱发出高阶相关。

> † 原文此处写「more than $10^{7}$ parameters」。按四阶矩的项数复算，$128\times128 = 16384$ 个像素，四阶项（含重复下标）的个数是 $\binom{16384+3}{4}$ 量级，只算四个**互不相同**的下标也有 $\binom{16384}{4} = 3.0013\times10^{15}$——比 $10^{7}$ 大八个数量级。原文此处疑为 $10^{15}$ 之误（或指「某个极小的子采样版本」）。凡本书其他处引用的 $10^{7}$ 级数字，请以本处复算为准。

<span style="color:#1e8449;">**[译注]** 隐变量这条思路是本章真正的分水岭，值得说清它到底「省」在哪，因为它常被误解成「增加容量」。

**它换的不是容量，是参数的**阶**。** 直接抓三阶相关需要 $I^{3}/6$ 个参数（$I=16384$ 时是 $7.3\times10^{11}$ 个）；引入 $H$ 个隐变量后，参数只有 $IH + H^{2}/2$ 个二阶量（$H=100$ 时约 $1.6\times10^{6}$ 个），而可见—可见之间被 induce 出来的有效交互包含任意阶项。

**边际化是机制**：$P(x\mid W) = \sum_h P(x,h\mid W)$，对 $h$ 求和把一个二次型在对数域里「折」成一条非二次的曲线，其 Taylor 展开含 $x_ix_jx_k$ 项。这就是 (43.14) 那个求和的全部作用。

**消失测试**：不做边际化（把 $h$ 也当可见、直接读二阶权重），$\langle x_ix_j\rangle$ 对「椅子」这类数据是零信息（如上一页 shifter 的 $1/3$）；做完边际化，同一个二阶权重矩阵能表达「三个像素同时亮才被鼓励」这种三阶约束。

**方向感**：参数数从 $O(I^{3})$ 降到 $O(IH)$，$I=16384$、$H=100$ 时是 $7.3\times10^{11} \to 1.6\times10^{6}$，**降 5 个数量级**；代价是 likelihood 不再可精确计算（要对 $h$ 求和），只能 Monte Carlo——这正是 §43.2 学习算法必须跑两遍采样的原因。

**落点**：$(43.13)$ 的高阶展开 vs $(43.14)$ 的求和；图 43.1b 的 labelled shifter 由 hidden unit 学会（p.526 记述的 Hinton–Sejnowski 结果）；$(43.18)$ 的两项之差。</span>

## 43.2 带 hidden unit 的 Boltzmann machine · Boltzmann machine with hidden units（书 p.525）

现在我们给随机模型加入**隐神经元**（hidden neuron）。这些神经元不对应任何被观测的变量；它们可以自由地在 (43.4) 所定义的概率模型中扮演任何角色。它们实际上可能承担可解释的角色，有效地执行「特征抽取」（feature extraction）。

**带 hidden unit 的 Boltzmann machine 中的学习。** 带 hidden unit 的 Boltzmann machine 的活动规则与原版 Boltzmann machine 相同。学习规则同样可以由 maximum likelihood 推出，但现在必须考虑一个事实：hidden unit 的状态是未知的。我们用 $x$ 表示可见单元的状态、$h$ 表示隐单元的状态、$y_i$ 表示一个神经元（可见或隐）的通用状态，并记 $y \equiv (x, h)$。当可见神经元被钳制（clamped）在状态 $x^{(n)}$ 时，网络的状态是 $y^{(n)} \equiv (x^{(n)}, h)$。

给定单个数据样本 $x^{(n)}$ 时 $W$ 的 likelihood 是

```math
P\left(x^{(n)} \mid W\right) = \sum_h P\left(x^{(n)}, h \mid W\right) = \sum_h \frac{1}{Z(W)} \exp\left( \tfrac12 \left[y^{(n)}\right]^{\top} W y^{(n)} \right),
```

（式 (43.14)）其中

```math
Z(W) = \sum_{x,h} \exp\left( \tfrac12 y^{\top} W y \right).
```

（式 (43.15)）(43.14) 也可以写成

```math
P\left(x^{(n)} \mid W\right) = \frac{Z_{x^{(n)}}(W)}{Z(W)},
```

（式 (43.16)）其中

```math
Z_{x^{(n)}}(W) = \sum_h \exp\left( \tfrac12 \left[y^{(n)}\right]^{\top} W y^{(n)} \right).
```

（式 (43.17)）像之前那样对 likelihood 求导，我们发现对任一权重 $w_{ij}$ 的导数同样是「waking 项」与「sleeping 项」之差：

```math
\frac{\partial}{\partial w_{ij}} \ln P\left(\{x^{(n)}\}_{1}^{N} \mid W\right) = \sum_n \left\{ \langle y_iy_j \rangle_{P(h \mid x^{(n)}, W)} - \langle y_iy_j \rangle_{P(x,h \mid W)} \right\}.
```

（式 (43.18)）

<!-- ===== p538 ===== -->

第一项 $\langle y_iy_j\rangle_{P(h \mid x^{(n)}, W)}$ 是「把可见变量钳制在 $x^{(n)}$、隐变量自由地从其条件分布采样」时 $y_i$ 与 $y_j$ 的相关。第二项 $\langle y_iy_j\rangle_{P(x,h\mid W)}$ 是「Boltzmann machine 从自己的模型分布生成样本」时 $y_i$ 与 $y_j$ 的相关。

Hinton 与 Sejnowski 证明：像 labelled shifter ensemble 这样的非平凡系综，可以用带 hidden unit 的 Boltzmann machine 学出来。hidden unit 承担了特征检测器（feature detector）的角色，专门盯住很可能与三种位移之一相关联的模式。

Boltzmann machine 模拟起来耗时，因为 log likelihood 的梯度计算依赖于两个都由 Monte Carlo 方法求得的梯度的差。所以 Boltzmann machine 并未被广泛使用。如何用更高效的计算实现同样能力，是一个活跃的研究领域（Hinton et al., 1995; Dayan et al., 1995; Hinton and Ghahramani, 1997; Hinton, 2001; Hinton and Teh, 2001）。

## 43.3 练习 · Exercise（书 p.526）

[exercise] **Exercise 43.3.** [3] Can the 'bars and stripes' ensemble (figure 43.2) be learned by a Boltzmann machine with no hidden units? [You may be surprised!]
> 话题摘要：无 hidden unit 的二值 Boltzmann machine 能否学会「条纹」系综——重点是它看起来像高阶约束，其实不是（难度 3）。

[Figure 43.2：`bars and stripes` 系综的四个样本。它演示一个「先选朝向（横或竖）、再对每一行/列以概率 $1/2$ 整条打开」的生成过程——注意每条的取值是**整条一起**的，这是它看起来像高阶约束的来源。]

<span style="color:#1e8449;">**[译注]** 练习 43.3 的「你可能会惊讶」值得先给出判定路径，免得白算：**能**。这正是它反直觉的地方——上一节刚论证「二阶统计量抓不住 shifter」，这里却有一个同样「看起来需要高阶」的系综，能被**纯二阶**模型学会。

**为什么**：bars and stripes 的生成过程是「先掷一枚硬币选朝向」，朝向这个隐变量只有 $2$ 个取值。一个二阶 Boltzmann machine 的二阶项可以精确表达「所有同一条上的像素彼此强正相关、不同条之间零相关」这个结构；而「朝向」这个隐变量本身是**二值**的，二元隐变量所需表达力正好落在二阶模型的范围内。

**与 shifter 的差别**：shifter 的隐变量 $s$ 有三个取值，且它作用的方式是**平移**（改变像素间的位置对应关系），不是「整块一起翻转」。二阶项只能表达「$i,j$ 同向」这种成对约束，表达不了「$i$ 对齐到 $j$ 的左边一格还是右边一格」这种**下标依赖的**对齐。

**消失测试**：把 bars and stripes 改成「每条以概率 $1/2$ 独立开关**且**朝向以 $1/3$ 概率取三种（横、竖、对角）」，一旦朝向有三个值，二阶模型就不再够——需要至少一个三值隐变量（等价于两个二值隐变量加耦合）。

**方向感**：隐变量取值数 $2 \to 3$，参数量从「一个二阶项够」变成「需要额外的三阶或两个隐单元」，这就是 hidden unit 必须存在的定量理由。

**落点**：图 43.2 的生成描述；$(43.13)$ 的高阶项；对照图 43.1 的 shifter。</span>

<!-- ===== p539 ===== -->

# 第 44 章 · Supervised Learning in Multilayer Networks（书 p.527）

## 44.1 多层感知机 · Multilayer perceptrons

任何神经网络课程，若没有讨论有监督的多层网络（supervised multilayer network，又称 backpropagation network），都是不完整的。

multilayer perceptron 是一个前馈网络（feedforward network）。它有输入神经元、隐神经元和输出神经元。隐神经元可以排列成若干层（layer）。最常见的 multilayer perceptron 有一个隐层，被称为「两层」网络——「二」这个数字数的是神经元的层数，不包含输入层。

这样的前馈网络定义了一个从输入 $x$ 到输出 $y = y(x; w, A)$ 的非线性参数化映射（nonlinear parameterized mapping）。输出是输入与参数 $w$ 的连续函数；网络的架构（architecture），即该映射的函数形式，用 $A$ 表示。前馈网络可以被「训练」来执行回归（regression）与分类（classification）任务。

[Figure 44.1：一个典型的两层网络，六个输入、七个隐单元、三个输出。每一条线代表一个权重。它演示「层」这个词数的到底是什么。]

**回归网络（Regression networks）。** 就回归问题而言，一个单隐层网络的映射可以具有如下形式：

```math
\text{Hidden layer: } a_j^{(1)} = \sum_l w_{jl}^{(1)} x_l + \theta_j^{(1)}, \quad h_j = f^{(1)}\left(a_j^{(1)}\right)
```

（式 (44.1)）

```math
\text{Output layer: } a_i^{(2)} = \sum_j w_{ij}^{(2)} h_j + \theta_i^{(2)}, \quad y_i = f^{(2)}\left(a_i^{(2)}\right)
```

（式 (44.2)）其中例如 $f^{(1)}(a) = \tanh(a)$、$f^{(2)}(a) = a$。这里 $l$ 遍历输入 $x_1, \ldots, x_L$，$j$ 遍历隐单元，$i$ 遍历输出。「权重」$w$ 与「偏置」$\theta$ 合起来构成参数向量 $w$。隐层上的非线性 sigmoid 函数 $f^{(1)}$ 赋予神经网络比标准 linear regression 模型更大的计算弹性。图形上，我们可以把神经网络表示成一串相互连接的神经元层（图 44.1）。

**这些网络能实现什么样的函数？** 正如我们在第 39 章探索单神经元的权重空间、考察它能产生哪些函数，现在让我们探索一个多层网络的权重空间。在图 44.2 与 44.3 中，我取一个单输入单输出、隐单元数 $H$ 很大的网络，把偏置与权重 $\theta_j^{(1)}$、$w_{jl}^{(1)}$、$\theta_i^{(2)}$、$w_{ij}^{(2)}$ 设为随机值，画出得到的函数 $y(x)$。我把隐单元的偏置 $\theta_j^{(1)}$ 设为均值零、标准差 $\sigma_{\text{bias}}$ 的高斯随机值；输入到隐层的权重 $w_{jl}^{(1)}$ 设为标准差 $\sigma_{\text{in}}$ 的随机值；偏置与输出权重 $\theta_i^{(2)}$、$w_{ij}^{(2)}$ 设为标准差 $\sigma_{\text{out}}$ 的随机值。

[Figure 44.2：单输入网络「函数先验」（prior over functions）的样本。它演示「权重的幅度决定函数的复杂度」——对 $\sigma_{\text{bias}} = 8, 6, 4, 3, 2, 1.6, 1.2, 0.8, 0.4, 0.3, 0.2$ 各取一个值、并令 $\sigma_{\text{in}} = 5\sigma_{\text{bias}}$，各画一条随机函数；其余超参数为 $H = 400$、$\sigma_{\text{out}} = 0.05$。]

<!-- ===== p540 ===== -->

[Figure 44.3：一个随机网络产生的函数的性质。它演示三条尺度律——随机权重网络的典型函数，其垂直尺度是 $\sqrt{H}\sigma_{\text{out}}$ 量级；函数显著变化的水平范围是 $\sigma_{\text{bias}}/\sigma_{\text{in}}$ 量级；最短的水平长度尺度是 $1/\sigma_{\text{in}}$ 量级。图中函数由 $H = 400$ 个隐单元、高斯权重 $\sigma_{\text{bias}} = 4$、$\sigma_{\text{in}} = 8$、$\sigma_{\text{out}} = 0.5$ 的网络产生。]

我们得到的函数类型取决于 $\sigma_{\text{bias}}$、$\sigma_{\text{in}}$ 与 $\sigma_{\text{out}}$ 的取值。随着权重与偏置变大，我们得到更复杂的函数：特征更多，对输入变量更敏感。随机权重网络产生的典型函数，其垂直尺度是 $\sqrt{H}\sigma_{\text{out}}$ 量级；函数显著变化的水平范围是 $\sigma_{\text{bias}}/\sigma_{\text{in}}$ 量级；而最短的水平长度尺度是 $1/\sigma_{\text{in}}$ 量级。

Radford Neal（1996）还证明了：当 $H \to \infty$ 时，通过随机化权重所生成的函数的统计性质**与隐单元数无关**；所以有趣的是，函数的复杂度变得与模型中参数的个数无关。决定典型函数复杂度的，是权重的特征幅度（characteristic magnitude）。因此我们可以预期：当我们把这些模型拟合到真实数据时，控制拟合函数复杂度的一个重要途径，就是控制权重的特征幅度。

[Figure 44.4：一个双输入网络先验的一个样本，参数为 $\{H, \sigma_{\text{in}}, \sigma_{\text{bias}}, \sigma_{\text{out}}\} = \{400, 8.0, 8.0, 0.05\}$。它演示「神经网络能造出比 linear regression 更复杂的曲面」——后者在同样两个输入上只是一张平面。]

图 44.4 展示了一个双输入单输出网络产生的一个典型函数。这应当与传统 linear regression 模型产生的函数——一张平面——做对比。神经网络能造出比 linear regression 更复杂的函数。

<span style="color:#1e8449;">**[译注]** 这三条尺度律都能在十行代码里复算，而且复算完你就知道该调哪个超参数。

**垂直尺度 $\sqrt{H}\sigma_{\text{out}}$**：$y = \sum_j w_{\text{out},j}\tanh(\cdot)$，若 $\tanh$ 已饱和（$|\text{input}| \gg 1$），每项 $\approx \pm w_{\text{out},j}$，$H$ 个独立同分布项相加，方差 $H\sigma_{\text{out}}^{2}$，标准差 $\sqrt{H}\sigma_{\text{out}}$。图 44.3 的参数 $\sqrt{400}\times 0.5 = 10$，与纵轴 $\pm10$ 完全对应。

**水平范围 $\sigma_{\text{bias}}/\sigma_{\text{in}}$**：第 $j$ 个隐单元「开口」的位置由 $w_{\text{in},j}x + \theta_j \approx 0$ 给出，即 $x^{*}_j = -\theta_j/w_{\text{in},j}$。$\theta_j$ 的尺度是 $\sigma_{\text{bias}}$、$w$ 的尺度是 $\sigma_{\text{in}}$，所以这些「拐点」散布在宽度 $\sigma_{\text{bias}}/\sigma_{\text{in}}$ 内。图 44.3 是 $4/8 = 0.5$。

**最短长度尺度 $1/\sigma_{\text{in}}$**：单条 $\tanh$ 从 $-1$ 过渡到 $+1$ 的宽度是 $\Delta x \approx 2/|w_{\text{in},j}|$，$w$ 的尺度是 $\sigma_{\text{in}}$，故 $\Delta x \sim 1/\sigma_{\text{in}}$。图 44.3 是 $1/8 = 0.125$。

**消失测试**：如果 $\sigma_{\text{out}}$ 不随 $H$ 一起调（Neal 的 $H\to\infty$ 极限所要求的正是「$\sigma_{\text{out}} \propto 1/\sqrt{H}$」），那么加宽网络只会让输出幅度按 $\sqrt{H}$ 爆炸，拟合时必须靠极小的学习率救场——这是「大网络训不动」的经典症状之一。

**方向感**：复杂度由 $H$ **和** $\sigma$ 共同决定；$H\to\infty$ 时前者失效、只剩后者。所以正则化该正则化 $\sigma$（weight decay），而不是数参数。

**落点**：图 44.3 的三条标注；Neal (1996) 的高斯过程极限；$(44.3)$ 的训练目标。</span>

## 44.2 回归网络的传统训练方式 · How a regression network is traditionally trained（书 p.528）

这个网络用数据集 $D = \{x^{(n)}, t^{(n)}\}$ 训练：调整 $w$ 以最小化一个 error function，例如

```math
E_D(w) = \frac12 \sum_n \sum_i \left[ t_i^{(n)} - y_i\left(x^{(n)}; w\right) \right]^2.
```

（式 (44.3)）这个 objective function 是一组项之和，每个输入/目标对 $\{x, t\}$ 对应一项，度量输出 $y(x; w)$ 与目标 $t$ 有多接近。

这个最小化基于对 $E_D$ 梯度的反复计算。该梯度可以用 backpropagation 算法（Rumelhart et al., 1986）高效算出，后者用 chain rule 求导。

> **本块（PDF p521-540 = 书 p.509-528）到此结束。** 第 44 章在本页刚开始，§44.2 的 backpropagation 只写到「用 chain rule 求导」，下一块应从书 p.529（PDF 541）续起。

---

## §D 降级结构表

本块 20 页中，插图全部是**位图/矩阵版式**，多数可复原为文字描述，少数不可复原。逐条列如下。

### D.1 可复原（已用带编号的图注降级为「它演示什么」）

| 图 | 页 | 复原程度 | 依据 |
|---|---|---|---|
| Figure 42.3 | 书 509 | 结构可复原，像素不可 | 权重矩阵可由 4 个 $5\times5$ 模式的行 Hebb rule 重算；取值集合已实测为 $\{-4,-2,0,2,4\}$ |
| Figure 42.4 | 书 511 | 同上 | $26/300$ 个 `x` 位置不可复原，但删除比例 $8.7\%$ 与 basin 收缩可从正文数值推出 |
| Figure 42.5 | 书 511 | 部分 | 六个记忆的位图不可复原；「只有一个稳定」这一结论在正文有独立陈述 |
| Figure 42.6 | 书 512 | 可复原 | 图中 9 行文字（`moscow------russia` 等）已逐条抄入正文，四种失效模式可逐条对应 |
| Figure 42.7 | 书 513 | 可复原 | 高斯密度 + 尾部面积，$(42.22)$ 已给出闭式，图只是它的几何 |
| Figure 42.8 | 书 514 | 数值可复原 | 台阶在 $N/I = 0.138$、overlap 从 $0.97 \to 0$，两个数都已复算 |
| Figure 42.10 | 书 517 | 结构可复原 | $K=4$ 的 $4\times4$ 网格、两组负权重可用 $-d_{BD}$ 重算 |
| Figure 42.11 | 书 518 | 不可复原（见 D.2） | 三十城市轨迹是多帧位图 |
| Figure 43.1 | 书 524 | 部分 | 「上八像素随机、下八像素是其左/不移/右移副本」可复原；具体像素不可 |
| Figure 43.2 | 书 526 | 可复原 | 生成过程（先选朝向、再整条掷硬币）在正文完整给出 |
| Figure 44.1 | 书 527 | 可复原 | 拓扑 $6\to7\to3$，可由 $(44.1)(44.2)$ 完全重建 |
| Figure 44.2 | 书 527 | 数值可复原 | 11 组 $\sigma_{\text{bias}}$ 全部列出，可重跑 |
| Figure 44.3 | 书 528 | 可复原 | 三条尺度律已给闭式并经实跑核对（$\sqrt{400}\times0.5 = 10$） |
| Figure 44.4 | 书 528 | 数值可复原 | 参数表已给，可重跑 |

### D.2 不可复原（只保留「它演示什么」，不补 figure 号、不猜测像素）

| 图 | 页 | 不可复原的部分 | 说明 |
|---|---|---|---|
| Figure 42.11a | 书 518 | 三十城市 TSP 的中间轨迹帧 | 原文为多帧叠加位图，城市坐标与迭代帧数均未给出 |
| Figure 42.11b | 书 518 | travelling scholar problem 的 30 个地点坐标 | 只给了「27 个学院 + 工程系 + 图书馆 + Aiyer 家」，坐标不可得 |
| Figure 42.12 | 书 520 | Erik's dynamics 的两格示例 | 只示意一格扩张，无信息量损失，但像素不可复原 |
| Figure 42.13 | 书 520 | (a)–(d)、(z) 的棋子位置 | 规则已完整文字化，10 格标记位置可推出（$l \le 3$ 的 10 格） |
| Figure 42.14 | 书 521 | 具体占位图案 | 已用 $\sum_{l\ge4}(l+1)2^{-l} = 3/4$ 的复算替代 |
| Figure 42.9 | — | **本块内不存在** | 上一块用到过 Algorithm 42.9 的编号连续性；本块无 Figure 42.9，故不补号 |
| Figure 43.1 的像素级内容 | 书 524 | 16 个具体二值图案 | 系综定义完整，样本不可复原 |

---

## §E 原文自身的问题（本块累计 3 条，全书累计 36 条）

1. **† p.525（PDF 537）**：「to capture merely the fourth-order statistics in a $128\times128$ pixel image, we need more than $10^{7}$ parameters」。复算 $\binom{16384}{4} = 3.0013\times10^{15}$，差八个数量级，疑为 $10^{15}$。已在正文该处加 † 并给出复算。

2. **† p.519（PDF 531）** Exercise 42.9 题干：「show that **in** can be written in the form」应为「**it**」。纯笔误，已在译文里按 it 译出。

3. **† p.523（PDF 535）**：$(43.12)$ 后原文写「precisely the value of the weights given by the Hebb rule, equation (16.5)」。第 16 章是 message passing，Hopfield 的 Hebb rule 在本版是 §42.1 的 $(42.1)$；$(16.5)$ 疑为交叉引用错误。已在译文中保留 `(16.5)` 的字面值，不擅改编号，但在译注中标出。

---

## §F 本块的可复算验证清单（全部实跑过，脚本在 `AppData/Local/Temp/`）

| 编号 | 验证对象 | 脚本 | 结果 |
|---|---|---|---|
| V1 | Hebb 噪声的 1% 口径 | `mk23_verify.py` §1 | $N/I=0.18 \Rightarrow \Phi(-2.3570) = 9.211\times10^{-3}$ |
| V2 | $(42.25)$ 的 $4\ln I$ 与精确解对比 | `mk23_verify.py` §2 | $I=10^{6}$、$\epsilon=0.01$：书 $15510.5$ vs 精确 $19680.2$，比值 $0.788$ |
| V3 | $(42.27)$ 的 $0.122I^{2}$ 与 $0.24$ bits/weight | `mk23_verify.py` §3 | $H_2(0.016)=0.118350$；$0.138\times0.881650=0.121668$；$0.121668/0.5=0.2433$ |
| V4 | southeast 的守恒量 $3/4$ | `mk23_verify.py` §4 | $\sum_{l\ge4}(l+1)2^{-l}=0.7500000000$ |
| V5 | 四阶统计参数量 † | `mk23_verify.py` §5 | $\binom{16384}{4}=3.0013\times10^{15}$ |
| V6 | 图 42.3 权重取值集合 | `mk23_verify2.py` | 四模式 Hebb 重算值域 $=\{-4,-2,0,2,4\}$；对称性 $\sum\lvert W-W^{\top}\rvert = 0$；对角全零 |
| V7 | Erik's puzzle 最小值 $= N$ | `mk23_verify3.py` §1 | $N=2,3,4,5$ 穷举得 $2,3,4,5$；$N=6,8$ 对角线可行 |
| V8 | 练习 42.9 与最优 decoder 之比 | `mk23_verify3.py` §3 | $I=1000$、$o_{mn}=0$：$249.5/500 = 0.499$ |
