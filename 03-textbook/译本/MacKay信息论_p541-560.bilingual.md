<!-- ===== p541 ===== -->

> 页眉自证：`44.3: Neural network learning as inference` / 页码 `529`（书页 529 = PDF 541 − 12）。本页上半是 §44.2 的收尾，第 22 行起 §44.3。

**Weight decay（权重衰减）。** 常常还会加入 regularization（regularization，也叫 weight decay（权重衰减）），把 objective function 改成：

```math
M(w) = \beta E_D + \alpha E_W ,
```

（式 (44.4)）其中例如

```math
E_W = \frac{1}{2}\sum_i w_i^{2} .
```

这个附加项偏好较小的 $w$ 取值，并降低一个模型 overfit（过拟合）训练数据中噪声的倾向。

Rumelhart et al. (1986) 证明了 multilayer perceptron（多层感知机）是可以被训练出来的——方法是在 $M(w)$ 上做 gradient descent（梯度下降）——去发现非平凡（non-trivial）问题的解，例如判定一幅图像是否对称。这些网络已被成功地应用到各种各样的真实世界任务上，范围之广从朗读英文文本（Sejnowski and Rosenberg, 1987）到为多镜面望远镜调焦（Angel et al., 1990）。

## 44.3 把神经网络学习看作推断 · Neural network learning as inference（书 p.529）

上面这个神经网络学习过程可以给出如下的概率解释。[这里我们重述并推广第 41 章的讨论。]

error function 被解释为在定义一个 noise model。$\beta E_D$ 就是负对数似然（negative log likelihood）：

```math
P(D \mid w, \beta, H) = \frac{1}{Z_D(\beta)} \exp\left( -\beta E_D \right) .
```

（式 (44.5)）于是，使用 sum-squared error $E_D$（式 (44.3)）就对应于对 target 变量作 Gaussian noise 的假设，而参数 $\beta$ 定义了噪声水平 $\sigma^{2}_{\nu} = 1/\beta$。

类似地，regularizer 被解释成参数上的对数先验概率分布（log prior probability distribution）：

```math
P(w \mid \alpha, H) = \frac{1}{Z_W(\alpha)} \exp\left( -\alpha E_W \right) .
```

（式 (44.6)）若 $E_W$ 如上定义为二次型，则对应的 prior distribution 是方差 $\sigma^{2}_{W} = 1/\alpha$ 的 Gaussian。概率模型 $H$ 指定网络的 architecture $A$、likelihood (44.5) 与 prior (44.6)。

于是 objective function $M(w)$ 就对应于「给定数据、对参数 $w$ 做推断」这件事：

```math
P(w \mid D, \alpha, \beta, H)
= \frac{P(D \mid w, \beta, H)\,P(w \mid \alpha, H)}{P(D \mid \alpha, \beta, H)}
= \frac{1}{Z_M} \exp\left( -M(w) \right) .
```

（式 (44.7)(44.8)）由（局部）最小化 $M(w)$ 找到的 $w$，就被解释为（局部）最可能的参数向量 $w_{\text{MP}}$。

把 $M(w)$ 解释成对数概率，在这一步并没有加进多少新东西。但当我们继续做别的推断时，新的工具就会浮现。不过先让我把 classification network 的概率解释确立下来——同一套工具对它同样适用。

<span style="color:#1e8449;">**[译注]** (44.4) 写了 $\alpha$、$\beta$ 两个系数，但**真正决定收缩强度的只有比值**。把 (44.5) 与 (44.6) 代进 (44.7) 再取负对数：$M(w) = \beta E_D + \alpha E_W$，而 $\frac{1}{\beta}M(w) = E_D + \frac{\alpha}{\beta}E_W$ 与原式给出同一个 $\arg\min$。所以 weight decay 的强度是

```math
\lambda = \frac{\alpha}{\beta} = \frac{\sigma^{2}_{\nu}}{\sigma^{2}_{W}} ,
```

即「噪声方差 ÷ 先验方差」，量纲是 $1/(w$ 的量纲$)^{2}$。**方向感**：把 $\lambda$ 直接猜成 $10^{-3}$ 这种无量纲数是没意义的，先得看 target 的量级。

**消失测试**：若把 $\alpha$、$\beta$ 当两个独立旋钮在二维网格上扫，你会跑出一大片等高线的平台——因为沿 $\lambda$ 一维就够了，另有一维是多余的；更糟的是 §44.4 的 evidence 会同时给出 $\hat\alpha$ 与 $\hat\beta$，若不懂它们只以比值进入目标函数，就会把「证据偏好大的 $\beta$」误读成「模型变好了」。

**复算**：取 $E_D = 0.5$、$E_W = 2$、$\beta = 10$、$\alpha = 0.5$，得 $M = 6.0$；而 $E_D + \lambda E_W = 0.5 + 1.0 = 1.5$，两式的 $\arg\min$ 由 $\lambda = 0.05$ 唯一决定，$\beta$ 只改变目标函数的单位、不改变最小值的位置。

**失败模式的具体形态**：如果把 $\alpha$ 与 $\beta$ 各自按数值大小排序、去找「哪个超参数更关键」，结论会随数据单位翻转 —— 把 target 从米换成毫米，$\sigma^{2}_{\nu}$ 缩小 $10^{6}$ 倍、$\lambda$ 同比缩小，而 evidence 报出的 $\hat\alpha$ 数字不变。单看 $\hat\alpha$ 的数值是无意义的，只有比值 $\hat\alpha/\hat\beta$ 有物理含义。

**落点**：(44.4)–(44.8)；第 41 章（书 p.487-500）对同一分解的重复推导；练习 41.2 就是要你把它化成 $\lambda$ 的单参数形式。</span>

<span style="color:#1e8449;">**[译注]** (44.8) 里的 $Z_M$ 被原文一句话带过，可它正是 MAP 与真正 Bayesian 的分界线。$M(w)$ 只决定 $\arg\max$；$Z_M = \int \exp(-M(w))\,dw$ 决定归一化，物理上等于「模型在多大体积的参数空间里都说得过去」。

**量的方向感**：对二次型 $E_W$，Gaussian 积分给出 $Z_M \propto \alpha^{W/2}$（$W$ = 参数个数），这个 $W/2$ 次幂就是后面 Occam factor 的来源——参数越多，$Z_M$ 被 $\alpha$ 抬得越高，越难被证据支持。

**消失测试**：只留 $w_{\text{MP}}$、丢掉 $Z_M$，你就拿不到 (44.7) 的分母 $P(D\mid\alpha,\beta,H)$，选 $\alpha$ 只能退回 cross-validation：误差随折数抖动、无法求梯度、控制参数一多就退化成网格搜索。有了 $Z_M$，选 $\alpha$ 变成一条平滑可微的曲线（图 44.5e）。

**复算**：一维情形 $E_W = w^{2}/2$、$E_D = (w-1)^{2}$、$\alpha = \beta = 1$，则 $M(w) = 1.5w^{2} - 2w + 1$，$w_{\text{MP}} = 2/3$、$M(w_{\text{MP}}) = 1/3$，而归一化常数 $Z_M = \int e^{-M}dw = 1.036966$ —— 这个数在纯 MAP 路线里彻底消失。

**失败模式**：把 $w_{\text{MP}}$ 当成「参数的点估计」直接代进下游计算，会系统性地低估不确定性；$Z_M$ 越小（先验越紧），低估越严重。在 $W$ 维参数空间里，被丢掉的那份后验体积按 $\alpha^{-W/2}$ 增长，$W$ 一大就完全失真。

**落点**：(44.8)；第 28 章（模型比较与 Occam factor，书 p.343-356）；§45.2 的 marginal likelihood 是它在函数空间上的版本。</span>

<!-- ===== p542 ===== -->

> 页眉自证：`530` / `44 — Supervised Learning in Multilayer Networks`（书页 530 = PDF 542 − 12）。本章偶数页页眉只印页码与章名，章节边界靠页码判断。

#### Binary classification networks（二值分类网络）

若数据集里的 target $t$ 是二值分类标签 $(0,1)$，自然要用一个神经网络，其输出 $y(x; w, A)$ 被界在 0 与 1 之间，并被解释为概率 $P(t{=}1 \mid x, w, A)$。例如，一个带单隐层的网络可以由前向传播方程 (44.1) 与 (44.2) 描述，取 $f^{(2)}(a) = 1/(1+e^{-a})$。此时 error function $\beta E_D$ 被换成负对数似然：

```math
G(w) = -\left[ \sum_n t^{(n)} \ln y(x^{(n)}; w) + \left(1 - t^{(n)}\right) \ln\left(1 - y(x^{(n)}; w)\right) \right] .
```

（式 (44.9)）total objective function 于是是 $M = G + \alpha E_W$。注意这里**不含参数 $\beta$**（因为不存在 Gaussian noise）。

#### Multi-class classification networks（多类分类网络）

对于多类分类问题，我们可以用一个向量 $t$ 来表示 target：其中单个元素置 1 指示正确类别，其余元素置 0。这种情形下适合用「softmax」网络，它的输出相互耦合、求和为 1，并被解释为类概率 $y_i = P(t_i{=}1 \mid x, w, A)$。方程 (44.2) 的最后一步被替换成：

```math
y_i = \frac{e^{a_i}}{\sum_{i'} e^{a_{i'}}} .
```

（式 (44.10)）此情形下的负对数似然是

```math
G(w) = -\sum_n \sum_i t_i^{(n)} \ln y_i(x^{(n)}; w) .
```

（式 (44.11)）与 regression network 的情形一样，最小化 objective function $M(w) = G + \alpha E_W$ 对应于 (44.8) 那种形式的推断。在这个解释之上可以搭出各种有用的结果。

<span style="color:#1e8449;">**[译注]** (44.9) 里**没有 $\beta$ 不是笔误**：$\beta$ 的来源是 Gaussian noise 的方差 $\sigma^{2}_{\nu}$，而二值标签没有「方差」这个自由度可调。把 $t \in \{0,1\}$ 看成 Bernoulli 抽样，likelihood 是 $y^{t}(1-y)^{1-t}$，取负对数正好是 (44.9)，其归一化常数已经是 1。

**方向感**：回归网络有两个超参数 $(\alpha, \beta)$，二值分类网络只剩一个 $(\alpha)$——这直接决定了 §44.4 里 evidence 要优化几维。

**消失测试**：若硬用 squared error 配 sigmoid，梯度里会多出 sigmoid 的导数因子：$\partial E/\partial a = (y-t)\,y(1-y)$。当网络**自信地错**（$y \to 0$ 而 $t=1$）时 $y(1-y) \to 0$，梯度趋于零，训练卡死在那儿；而 (44.9) 的梯度是 $y - t$，恰恰在自信地错时最大。

**复算**：$y = 0.01$、$t = 1$ 时，(44.9) 给 $G = -\ln 0.01 = 4.605170$，梯度 $\partial G/\partial a = y - t = -0.99$；同一点用平方误差得 $E = 0.490050$、梯度 $-0.009801$ —— 差 $101.01$ 倍，这就是「自信地错」时 cross-entropy 还能推、平方误差推不动的定量差别。

**代价的方向**：(44.9) 在 $y$ 趋于 $0$ 或 $1$ 时有 $\ln 0$ 的数值问题，实现时必须把 $y$ 截断到 $[\epsilon, 1-\epsilon]$（常用 $\epsilon = 10^{-15}$），或者改用 log-sum-exp 的写法；否则一个饱和的 sigmoid 就能让整批梯度变成 NaN。

**落点**：(44.9) 与 (44.2) 的 $f^{(2)}(a) = 1/(1+e^{-a})$；§41.2 的 logistic 回归是 $D$ 只有一个样本点时的特例；练习 44.1 用 (44.12) 的互信息给分类器打分，正是这套 likelihood 的「检验版」。</span>

<span style="color:#1e8449;">**[译注]** (44.10) 的 softmax 在这里是**必需**而非装饰：二分类时 sigmoid 一个输出就够，多分类若用 $K$ 个独立 sigmoid，输出不求和为 1，「概率」解释当场失效——$K=10$ 个类可以同时报出 $0.9$，总和 $9$。

**量的方向感**：softmax 的耦合是约束 $\sum_i y_i = 1$ 的实现；配上 (44.11)，梯度化简成干净的一步

```math
\frac{\partial G}{\partial a_i} = y_i - t_i ,
```

没有 $y_i(1-y_i)$ 因子。计算代价只多一个 log-sum-exp，$O(K)$。

**消失测试**：去掉归一化、把 (44.11) 用在独立 sigmoid 上，你得到 $K$ 个互不竞争的二元问题；在 digit recognition 这种**互斥**任务上，模型会给出两个类同时为 0.9 的自相矛盾预测，而负对数似然仍然有限、不会报错——这才是危险处。

**复算**：$a = (1, 2, 3)$ 时 softmax 给 $(0.09003, 0.24473, 0.66524)$、和为 $1.00000$；若换成三个独立 sigmoid 得 $(0.73106, 0.88080, 0.95257)$、和为 $2.56443$ —— 后者在互斥任务上不可解释。

**实现注意**：softmax 必须用「先减去最大值」的写法，即 $y_i = e^{a_i - m}/\sum_{i'} e^{a_{i'} - m}$（$m = \max_i a_i$）。这与原式数学等价，但数值上安稳；不这么做时 $a_i$ 达到几百就会直接溢出成 inf。

**落点**：(44.10)(44.11)；练习 44.1 的分类器 A–E 全是 $K=2$ 的退化版；第 41 章习题里的 softmax 与 §44.4 的 evidence 共用同一 likelihood。</span>

## 44.4 监督式前馈神经网络的贝叶斯方法之好处 · Benefits of the Bayesian approach to supervised feedforward neural networks（书 p.530）

从统计学的角度看，supervised neural network 不过是 nonlinear curve-fitting（非线性曲线拟合）装置。然而曲线拟合并不是一件平凡的任务。一个插值模型的有效复杂度（effective complexity）至关重要，如图 44.5 所示。考虑一个影响模型复杂度的控制参数，例如 regularization constant $\alpha$（weight decay parameter）。当把这个控制参数朝着「增加模型复杂度」的方向变动时（从图 44.5a–c 往下走，并在图 44.5d 中从左向右移动），模型能达到的对训练数据的最佳拟合变得越来越好。然而模型的实测表现——test error——先下降、然后重新上升。过复杂的模型会 overfit 数据、泛化很差。这个问题同样会让 multilayer perceptron 的 architecture 选择、radial basis function network（径向基函数网络）中基函数的半径选择、乃至任何多维 regression 问题中输入变量本身的选择变得纠结。因此，为模型控制参数找到适合当前数据的取值，是一个重要且非平凡的问题。
<!-- ===== p543 ===== -->

> 页眉自证：`44.4: Benefits of the Bayesian approach to supervised feedforward neural networks` / 页码 `531`（书页 531 = PDF 543 − 12）。

[Figure 44.5：模型复杂度的优化。它演示一条完整的「过拟合—证据」对照链：过度复杂的模型在训练集上更好、在测试集上更差，而 evidence 不需要测试集就能把复杂度自动定在中间。面板 (a)–(c) 是一个 radial basis function model（径向基函数模型）对「一个输入变量、一个输出变量」的简单数据集的插值；随 regularization constant 变化使模型复杂度上升（从 (a) 到 (c)），插值函数能越来越贴地拟合训练数据，但过了某一点模型的泛化能力（test error）开始恶化。面板 (d) 是 training error 与 test error 关于 model control parameters 的两条曲线；面板 (e) 是 log probability(data | control parameters) 关于同一横轴的曲线。概率论允许我们**不需要测试集**就优化这些控制参数。]

图注逐句对照：「Optimization of model complexity.」= 模型复杂度的优化。「Panels (a–c) show a radial basis function model interpolating a simple data set with one input variable and one output variable.」= 面板 (a)–(c) 展示一个 radial basis function model（径向基函数模型）对一个「一输入、一输出」的简单数据集做插值。「As the regularization constant is varied to increase the complexity of the model (from (a) to (c)), the interpolant is able to fit the training data increasingly well, but beyond a certain point the generalization ability (test error) of the model deteriorates.」= 当 regularization constant 被改变、使模型复杂度上升时（从 (a) 到 (c)），插值函数对训练数据的拟合越来越好；但过了某一点，模型的泛化能力（test error）开始变差。「Probability theory allows us to optimize the control parameters without needing a test set.」= 概率论让我们可以在不需要测试集的情况下优化这些控制参数。

> **本图的可复原边界**：原图是位图，面板 (a)–(c) 的散点坐标、基函数中心 $\{c_h\}$、面板 (d)(e) 的坐标轴刻度与线形都无法逐点复原。可复原的只有**定性特征**与**两条曲线的关系**：据 (44.4)–(44.8)，(d) 中 training error 单调下降、(e) 中 log evidence 呈单峰（峰值落在 44.5b 对应的复杂度，见下文「使 evidence 最大的 $\alpha$ 显示在图 44.5b」），因此 (d) 的 test error 必然是 U 形。这三条是本块能硬核对的不变量。

**过拟合问题可以用贝叶斯方法来控制模型复杂度，从而得到解决。**

若我们给模型一个概率解释，就可以评估不同控制参数取值下的 evidence。正如第 28 章所解释的，过复杂的模型结果反而**更不可能**（less probable），而 evidence $P(\text{Data} \mid \text{Control Parameters})$ 可以当作优化模型控制参数的目标函数（图 44.5e）。使 evidence 最大的那个 $\alpha$ 取值被显示在图 44.5b 中。

用贝叶斯方法优化模型控制参数有**四个**重要优点。(1) 不涉及「test set」或「validation set」，因此全部可用的训练数据都可以同时用于模型拟合与模型比较。(2) regularization constant 可以在线（on-line）优化，即与普通模型参数的优化同时进行。(3) 贝叶斯目标函数**不是噪声的**（not noisy），这与 cross-validation 度量形成对比。(4) evidence 关于控制参数的梯度可以算出来，使得同时优化**大量**控制参数成为可能。

<span style="color:#1e8449;">**[译注]** 四条优点里 (1) 与 (3) 最容易被当成营销话术，其实都能落到具体的量上。

**(1) 的实义是「有效样本量」**：留出法把 $N$ 个点切成 $N_{\text{tr}}$ 与 $N_{\text{val}}$，模型只见 $N_{\text{tr}}$，比较只能用 $N_{\text{val}}$；而 evidence 用全部 $N$ 个点同时做拟合与比较。在 $N$ 很小的场合（比如 §45 的高维小样本回归）这不是方便，是**能不能做**的问题：留出 20% 后剩 8 个点时，$N_{\text{val}}=2$，交叉验证的方差量级是 $1/\sqrt{2}\approx 0.7$，比要比较的差异还大。

**(3) 的实义是可微**：交叉验证误差是「重新训练 $k$ 次」得到的阶梯状函数，关于 $\alpha$ 不可微、也没法给梯度；evidence 有解析梯度 $\partial \ln Z / \partial \ln \alpha = W/2 - \alpha E_W$（对二次型 $E_W$，$W$ 为参数个数），这一条正是 (4) 的前提。

**消失测试**：去掉 evidence，(4) 立刻失效——你只剩网格搜索，且代价随控制参数个数指数增长：10 个控制参数各 10 个候选就是 $10^{10}$ 次训练。

（§28.2 的 Occam factor 推导与 (28.18) 是同一件事在参数空间里的版本。）

**落点**：(44.7) 的分母；第 28 章（书 p.343-356）的 Occam factor 推导；§45.2 把同一件事搬到函数空间。</span>

概率建模也以自然的方式处理不确定性。它提供了一个唯一的处方——**marginalization（边缘化）**——来把「关于参数的不确定性」纳入预测；这个程序产生更好的预测，正如我们在第 41 章所见。图 44.6 显示了一个已训练神经网络的预测上的 error bar（误差棒）。

[Figure 44.6：一个已训练 regression network 的预测上的误差棒。它演示「预测该带多宽的置信区间」这件事本身是怎么从参数后验里自动生出来的：实线是在数据点上训练出的 multilayer perceptron 在最佳拟合参数处的预测，虚线是**仅由参数 $w$ 的不确定性**产生的那一对误差棒；注意误差棒在数据稀疏的地方变宽。]

<span style="color:#1e8449;">**[译注]** 图 44.6 的虚线不是「模型的均方误差」，而是**参数后验传过去的方差**，这两者在数学上是不同的东西。对 (44.5)(44.6) 的 Gaussian 模型，预测 $y(x^{*})$ 的后验方差是

```math
\sigma^{2}(x^{*}) = \frac{1}{\beta} + g^{\top} A^{-1} g , \qquad A = \beta \nabla\nabla E_D + \alpha I ,
```

前一项是**噪声**（无论多少数据都不会消失，这就是为什么数据点上误差棒也不为零），后一项是**参数不确定性**（$g = \partial y(x^{*};w)/\partial w$，$A^{-1}$ 是后验协方差）。

**量的方向感**：数据稀疏处 $g$ 的方向上 $A$ 约束弱、$A^{-1}$ 大，误差棒变宽；数据密集处 $A$ 被多个样本加厚、$A^{-1}$ 缩小，误差棒收到噪声底 $1/\sqrt{\beta}$。所以两条虚线应该**在数据中心处夹紧、在边缘张开**——图 44.6 的定性特征正是这个。

**消失测试**：只报最佳拟合曲线（实线）而不做 marginalization，你无法区分「这里没数据」和「这里数据说就是 0」——这正是 §41 强调过的失效模式：单点估计在稀疏区给出与密集区同样自信的断言。

**落点**：(44.5)–(44.8)；第 41 章（书 p.487-500）用一维例子手算过同一个 $A^{-1}$；Neal (1996) 的 Laplace 近似即此式的高斯版。</span>

#### Implementation of Bayesian inference（贝叶斯推断的实现）

正如第 41 章所提到的，多层网络的贝叶斯推断可以用 Monte Carlo sampling（蒙特卡罗抽样）来实现，也可以用采用 Gaussian approximation（高斯近似）的确定性方法来实现（Neal, 1996; MacKay, 1992c）。

<!-- ===== p544 ===== -->

> 页眉自证：`532` / `44 — Supervised Learning in Multilayer Networks`（书页 532 = PDF 544 − 12）。本页第 12 行起 §44.5。

在「用贝叶斯框架做数据建模」这件事之内，改进我们的概率模型是很容易的。例如，若我们相信某个问题里有些输入变量可能与要被预测的量**无关**，但不知道是哪些，我们就可以定义一个有多个 hyperparameter（超参数）的新模型，把「输入变量相关性不确定」这个观念编码进去（MacKay, 1994b; Neal, 1996; MacKay, 1995b）；这类模型随后会从数据中自动推断出：哪些输入变量对这个问题是相关的。

<span style="color:#1e8449;">**[译注]** 这段话是 automatic relevance determination（ARD，自动相关性判定）的一句话版，它与本章前面所有内容的区别在于**超参数不再是一个标量**。

前面 (44.4) 只有一个 $\alpha$、一个 $\beta$；ARD 把 $E_W = \frac{1}{2}\sum_i w_i^{2}$ 拆成按输入分组的若干组，每组一个 $\alpha_k$：

```math
E_W = \frac{1}{2}\sum_{k} \alpha_k \sum_{i \in \text{group } k} w_i^{2} .
```

**机制**：evidence 关于 $\alpha_k$ 的最优点满足 $\alpha_k^{\text{MP}} = \gamma_k / (2 E_{W,k})$，其中 $\gamma_k \in [0, W_k]$ 是「有效参数个数」。若第 $k$ 个输入无用，其权重被证据推到 0 附近，$\gamma_k \to 0$、$\alpha_k \to \infty$，该输入被**软删除**——权重不是被人工置零，而是被后验压成 0。

**量的方向感**：这一步把「特征选择」从离散搜索（$2^{I}$ 个子集）变成连续优化（$I$ 个 $\alpha_k$ 的梯度下降），$I=100$ 时是 $10^{30}$ 与 $100$ 之别的规模差。

**消失测试**：只有单个 $\alpha$，所有权重被同一强度收缩，无法表达「这一维无用、那一维有用」；你会看到无用输入的权重被压小但**压不到零**，预测方差仍被它污染。

（Bishop §7.2 的 relevance vector machine 是同一机制在稀疏核方法侧的版本。）

**落点**：MacKay (1994b)「Bayesian methods for backpropagation networks」；MacKay (1995b) 的 soft weight sharing；Neal (1996) 的 §5；本页超参数只是 (44.4) 的 $\alpha$ 从标量升为向量。</span>

## 44.5 练习 · Exercises（书 p.532）

[exercise] **Exercise 44.1.** [4] *How to measure a classifier's quality.* You've just written a new classification algorithm and want to measure how well it performs on a test set, and compare it with other classifiers. What performance measure should you use? There are several standard answers. Let's assume the classifier gives an output $y(x)$, where $x$ is the input, which we won't discuss further, and that the true target value is $t$. In the simplest discussions of classifiers, both $y$ and $t$ are binary variables, but you might care to consider cases where $y$ and $t$ are more general objects also.

The most widely used measure of performance on a test set is the **error rate** – the fraction of misclassifications made by the classifier. This measure forces the classifier to give a 0/1 output and ignores any additional information that the classifier might be able to offer – for example, an indication of the firmness of a prediction. Unfortunately, the error rate does not necessarily measure how informative a classifier's output is. Consider frequency tables showing the joint frequency of the 0/1 output of a classifier (horizontal axis), and the true 0/1 variable (vertical axis). The numbers that we'll show are percentages.

> 话题摘要：怎么衡量一个分类器的好坏。[4] 题干要求你比较 error rate、$(e^{+}, e^{-})$ 对、error-reject curve（ROC）、以及 (44.12) 的互信息四种度量，并给出分类器 A–E 的互信息数值。判据是「换个代价比会不会翻盘」。

The error rate $e$ is the sum of the two off-diagonal numbers, which we could call the **false positive rate** $e^{+}$ and the **false negative rate** $e^{-}$. Of the following three classifiers, A and B have the same error rate of 10% and C has a greater error rate of 12%.

**Classifier A**

| | $y=0$ | $y=1$ |
|---|---|---|
| $t=0$ | 90 | 0 |
| $t=1$ | 10 | 0 |

**Classifier B**

| | $y=0$ | $y=1$ |
|---|---|---|
| $t=0$ | 80 | 10 |
| $t=1$ | 0 | 10 |

**Classifier C**

| | $y=0$ | $y=1$ |
|---|---|---|
| $t=0$ | 78 | 12 |
| $t=1$ | 0 | 10 |

但这显然说明：分类器 A——它对所有样本一律猜结果是 0——根本没有传达关于 $t$ 的任何信息；而分类器 B 的输出是有信息量的：若 $y=0$，我们可以确信 $t$ 真的是 0；若 $y=1$，则 $t=1$ 的机会是 50%，相比之下先验概率 $P(t{=}1)=0.1$。分类器 C 比 B 稍逊信息量，但仍比无信息的分类器 A 有用得多。

**常识如何给分类器排名**：（最好）B > C > A（最差）。

**error rate 如何给分类器排名**：（最好）A = B > C（最差）。

改进 error rate 这个性能度量的一条途径，是报出那一对 $(e^{+}, e^{-})$，即 false positive error rate 与 false negative error rate；对分类器 A 与 B，它们分别是 $(0, 0.1)$ 与 $(0.1, 0)$。在两类错误带有**不同代价**的应用里，区分这两个错误概率格外重要。然而「error rate 对」这个度量也有几个问题：

- 第一，若我只告诉你分类器 A 的 error rate 是 $(0, 0.1)$、B 的是 $(0.1, 0)$，你并不能一眼看出分类器 A 其实**一文不值**。我们理应有一个性能度量，能给 A 打最差的分数！

<span style="color:#1e8449;">**[译注]** † 这三张表里藏着一个术语陷阱，而且它在原文自己的口径里就有两套数。表里印的是**联合**百分比 $P(t, y)$（每张表加起来恰好 100），于是 $e^{+} = P(t{=}0, y{=}1)$、$e^{-} = P(t{=}1, y{=}0)$。可「false positive **rate**」通常指条件概率 $P(y{=}1 \mid t{=}0)$。两套口径差一个因子

```math
\frac{1}{P(t{=}0)} = \frac{1}{0.9} = 1.1111 ,
```

于是 B 的 $e^{+}$ 是 $0.1111$ 而非 $0.1$，D 的 $6\%$ 实为 $6.67\%$。

**消失测试**：混淆口径的后果不是差 1 个百分点，而是**排序可能翻盘**——若两个分类器的 $P(t{=}1)$ 不同（例如测试集类别不平衡、或来自两个不同来源），联合口径会把「先验不同」混进「分类器好坏」里；用条件口径比较才干净。

**方向感**：本页所有 $e^{+}, e^{-}$ 换算成条件概率只需乘 $1.1111$，$e$ 本身（非对角之和）不受影响。

**复算**：分类器 B 的 $e^{+}$ 联合口径 $10\%$、条件口径 $11.11\%$；分类器 D 的 $6\%$ 与 $6.67\%$；换算因子统一是 $1/P(t{=}0) = 1.1111$。

**为什么这件事值得标出来**：本书后面所有「信息量」度量（(44.12) 的互信息、§8 的熵）用的都是**联合**分布；联合口径与条件口径只差一个先验因子，而这个因子在同类比较中会约掉 —— 只有在跨数据集、或类别比例不同时才会咬人。这正是练习 44.1 想让你自己撞上的那一点。

**落点**：本页三张表；§44.5 后续对 D/E 的 $(e^{+},e^{-},r)=(6\%,0\%,11\%)$；练习 44.1 后半要求用 (44.12) 打分的正是这件事的正解。</span>

<!-- ===== p545 ===== -->

> 页眉自证：`44.5: Exercises` / 页码 `533`（书页 533 = PDF 545 − 12）。

- 第二，若我们转向多类分类问题（例如数字识别），错误的**种类**数会从 2 涨到 $10\times 9 = 90$——类 $t$ 与类 $t'$ 的每一种混淆各一种。我们希望能有一种合理的方式，把这 90 个数压成**一个可排序的数**，而且比 error rate 更有意义。

不喜欢 error rate 的另一个理由，是它不给分类器「准确说明自己不确定性」这件事计分。考虑这样一些分类器：它们有三个可用输出——`0`、`1`，以及一个拒识类别 `?`，表示分类器不确定。

考虑分类器 D 与 E，它们的频率表如下（百分比）：

**Classifier D**

| | $y=0$ | $y=?$ | $y=1$ |
|---|---|---|---|
| $t=0$ | 74 | 10 | 6 |
| $t=1$ | 0 | 1 | 9 |

**Classifier E**

| | $y=0$ | $y=?$ | $y=1$ |
|---|---|---|---|
| $t=0$ | 78 | 6 | 6 |
| $t=1$ | 0 | 5 | 5 |

这两个分类器都有 $(e^{+}, e^{-}, r) = (6\%, 0\%, 11\%)$。但它们是好得一样的分类器吗？把分类器 E 与 C 比一比：这两个分类器是**等价**的。E 只是化了妆的 C——我们可以这样造出 E：取 C 的输出，在 C 说 `1` 时**掷一枚硬币**，来决定给出输出 `1` 还是 `?`。所以 E 等于 C，于是劣于 B。现在把 D 与 B 比一比。你能否为「D 是比 B 信息量更大的分类器、因而优于 E」这个说法给出理由？然而 D 与 E 的 $(e^{+}, e^{-}, r)$ 分数完全相同。

[Figure 44.7：一条 error-reject curve（错误—拒识曲线）。它演示「把所有可能的拒识率下的 error rate 连成一条曲线」这件事；有些人把曲线下的面积当作分类器质量的度量。横轴是 rejection rate（拒识率），纵轴是 error rate（错误率）。]

图注逐句对照：「An error-reject curve.」= 一条 error-reject curve（错误—拒识曲线）。「Some people use the area under this curve as a measure of classifier quality.」= 有些人把这条曲线下的面积用作分类器质量的度量。

人们常画 error-reject curve（也叫 ROC curve；ROC 代表 'receiver operating characteristic'）——它在 $r$ 从 0 变到 1 的过程中给出总的 $e = (e^{+} + e^{-})$ 对 $r$ 的依赖关系，并用这些曲线比较分类器（图 44.7）。[在二分类问题的特殊情形下，也可以改画 $e^{+}$ 对 $e^{-}$。] 但如我们所见，error rate 可能是没有分辨力的性能度量。那么，把一种 error rate 画成另一种的函数，会让 error rate 的这个弱点消失吗？

就这道练习而言：要么构造一个显式例子，说明 error-reject curve 及其下方面积**不一定**是比较分类器的好方法；要么证明它们**是**。

作为比较分类器的一个建议性替代方法，考虑输出与 target 之间的 mutual information（互信息）：

```math
I(T;Y) \equiv H(T) - H(T \mid Y) = \sum_{y,t} P(y)\,P(t \mid y) \log \frac{P(t)}{P(t \mid y)} ,
```

（式 (44.12)）它度量分类器的输出传达了关于 target 的多少比特。请对上面的分类器 A–E 算出互信息。调查这个性能度量，并讨论它是否是一个有用的度量。它有实际的缺点吗？

<span style="color:#1e8449;">**[译注]** 这道题有**确定的数值答案**，而且算出来的排序同时判了 error rate 与 $(e^{+},e^{-},r)$ 两个度量的死刑。按 (44.12) 对五张表直接算（$P(t{=}1)=0.1$ 固定）：

```math
\begin{array}{c|ccccc}
 & A & B & C & D & E \\ \hline
I(T;Y)\ \text{(bits)} & 0 & 0.268996 & 0.250309 & 0.275008 & 0.250309
\end{array}
```

三条结论都能量化。

**(i) A 精确为 0**：$Y$ 退化（恒为 0），故 $H(T\mid Y)=H(T)$，互信息恒等于 0——它给了「最差分数」，正是原文要的那个度量。

**(ii) D > B，差 0.006 bits**：$0.275008 - 0.268996 = 0.006012$。这正面回答了原文「你能否为『D 比 B 更有信息量』给理由」——理由是 $D$ 把 $11\%$ 的样本标成 `?`（几乎不含错），把剩下的判得更准：$P(t{=}1\mid y{=}1)$ 从 B 的 $0.5$ 抬到 D 的 $0.6$。

**(iii) E 与 C 精确相等**：$I_E - I_C = 0.000000000$。这正是「E 是掷硬币造出来的 C」的定量铁证——随机化不改变互信息（数据处理不等式取等号），所以 $(e^{+},e^{-},r)$ 相同**不是巧合**，而 D 与 E 分数相同**恰恰是**该度量的缺陷：它只看边际计数，看不见「在哪个类别上放弃」。

**消失测试**：换成 error rate，$A=B=10\%$、$C=12\%$，排序变成 $A=B>C$，与常识 $B>C>A$ 完全反向。

**落点**：(44.12)；§2.4（互信息的定义，书 p.24-28）；练习 8.1-8.3 的「信息量度量」谱系；ROC 的等价形式见 §44.5 后半。</span>

<span style="color:#1e8449;">**[译注]** 练习要求「构造反例或证明」，反例就藏在 (44.12) 与 $e=e^{+}+e^{-}$ 的差别里：**$e$ 隐含了 $1:1$ 的代价比**。设两类错误的代价是 $C_{+}$（把 $t{=}0$ 判成 1）与 $C_{-}$（把 $t{=}1$ 判成 0），期望损失是 $C_{+}e^{+} + C_{-}e^{-}$。取两个分类器

```math
F:\ (e^{+}, e^{-}) = (0.20,\ 0), \qquad G:\ (e^{+}, e^{-}) = (0,\ 0.005) .
```

在 $C_{+}=C_{-}$ 时 $F$ 的损失 $0.20$ 远大于 $G$ 的 $0.005$，两者排序一致；但把 $C_{-}/C_{+} = 1000$（漏诊代价远超误诊，正是医学筛查的典型比例）代入：$F$ 损失 $0.20$、$G$ 损失 $5.0$，**排序翻盘**，而 error-reject curve 与它的面积对此完全无感——AUC 只对 $(e^{+},e^{-})$ 的**等权**凸组合敏感。

**方向感**：AUC 因此不是「分类器质量」而是「某一族代价比下质量的积分」，把它当成与代价无关的标量，等于偷偷假设了 $C_{+}=C_{-}$。

**消失测试**：用 $e=e^{+}+e^{-}$ 排序，一个 $e^{-}=0.5\%$ 的漏诊分类器会被判得比 $e^{+}=20\%$ 的过度报警分类器「更好」——在 $1000:1$ 的代价下恰好反过来。

**落点**：练习 44.1 的「或证明它们是好方法」这一岔；Fawcett (2006)「An introduction to ROC analysis」的 §2 明确写出 AUC 的代价假设；§44.5 前文「区分两类错误格外重要」一句就是伏笔。</span>
<!-- ===== p546 ===== -->

> 页眉自证：本页是章前导言页，页脚只有页码 `534`（书页 534 = PDF 546 − 12），无章节 running head，标题为 `About Chapter 45`。第 45 章正文从下一页（书 535）起。

## 关于第 45 章 · About Chapter 45（书 p.534）

像 multilayer perceptron（多层感知机）这样的 feedforward neural network 是非线性回归与分类问题上的常用工具。从贝叶斯视角看，选择一个神经网络模型可以被看作**在非线性函数上定义了一个先验概率分布**，而神经网络的学习过程可以被解释为「关于未知函数的后验概率分布」。（有些学习算法搜索后验概率最大的那个函数，另一些 Monte Carlo 方法则从这个后验里抽取样本。）

在「网络很大、但其余一切照常」的极限下，Neal (1996) 证明：贝叶斯神经网络所蕴含的「非线性函数上的先验分布」落在一类被称为 Gaussian process（高斯过程）的概率分布之中。神经网络模型的 hyperparameter 决定了该 Gaussian process 的特征长度尺度（characteristic lengthscale）。Neal 的这一观察引出一个想法：**把参数化网络丢掉，直接与 Gaussian process 打交道**。于是「优化网络参数」的那些计算，就被换成「使用 Gaussian process 协方差矩阵」的简单矩阵运算。

在本章里我将综述 Williams and Rasmussen (1996)、Neal (1997b)、Barber and Williams (1997) 以及 Gibbs and MacKay (2000) 在这个想法上的工作，并评估：在监督式 regression 与 classification 任务上，feedforward network 是否**已经被取代**（superceded）。

▷**Exercise 45.1.** [3] I regret that this chapter is rather dry. There's no simple explanatory examples in it, and few pictures. This exercise asks you to create interesting pictures to explain to yourself this chapter's ideas.

> 话题摘要：本章确实干巴（作者自陈），题目要求你自己画图给自己解释本章思想——即把「先验在函数空间上」这件事可视化。难度 [3]，不需要计算，需要动手作图。

本书中计算机演示的源码（用自由语言 **octave** 编写）可在下列网址获得：

- `http://www.inference.phy.cam.ac.uk/mackay/itprnn/software.html`

Radford Neal 的 Gaussian process 软件可在下列网址获得：

- `http://www.cs.toronto.edu/~radford/`

<span style="color:#1e8449;">**[译注]** 「大网络 = Gaussian process」这条结论之所以反直觉，是因为它说**参数个数趋于无穷时模型反而变简单**：参数无穷多，但函数上的先验只有一个核（kernel）。

**机制**：单隐层网络写成 $y(x) = \sum_{h=1}^{H} v_h \tanh(w_h x + b_h)$，其中 $v_h,w_h,b_h$ 独立同分布、零均值。$H$ 个独立同分布项之和，按中心极限定理趋近 Gaussian；只要同时让 $\sigma^{2}_{v} \propto 1/H$（等价于上一页的 $\sqrt{H}\sigma_{\text{out}}$ 保持常数），协方差就收敛到一个**有限**的核

```math
C(x, x') = \sigma^{2}_{v} H \, \mathbb{E}_{w,b}\left[\tanh(wx+b)\tanh(wx'+b)\right] \Big|_{\sigma^{2}_{v}H = \text{const}} ,
```

它与 $H$ 无关。

**量的方向感**：有限 $H$ 与 $H\to\infty$ 的偏差，按 Berry–Esseen 的分布收敛速率是 $O(1/\sqrt{H})$；图 44.3 用的 $H=400$ 对应 $1/20 = 5\%$，也就是说「$H=400$ 的网络已经相当接近它的 GP 极限」这句话是可被数值检验的，而不是口号。

**消失测试**：没有「$\sigma_v \propto H^{-1/2}$」这个缩放，取 $H\to\infty$ 时协方差按 $H$ 发散，先验退化成「无穷大的函数」，GP 极限不存在——你看到的现象是加宽网络后输出幅度爆炸，而非收敛到某个核。

**落点**：Neal (1996) 第 2 章（单隐层网络的 GP 极限）；Williams (1996) 的等价核推导；图 44.3 与本章 §45.2 的 (45.19)–(45.22) 是同一件事的两个方向（后者从基函数出发、前者从随机权重出发）。</span>

<!-- ===== p547 ===== -->

> 页眉自证：本页起为第 45 章正文，章标题 `45 Gaussian Processes` 印于页首；页脚页码 `535`（书页 535 = PDF 547 − 12）。本页末句 `Kalman filters, widely used` 跨页，续于 p548 首行。

# 第 45 章 · Gaussian Processes（高斯过程）（书 p.535）

在 Rumelhart、Hinton 与 Williams (1986) 那篇关于神经网络中监督学习的论文发表之后，人们用 multilayer perceptron、radial basis function 这类非线性参数模型对高维数据中的关系做经验建模的兴趣猛增。

在这些建模方法的贝叶斯解释中，我们假定有一个由参数 $w$ 参数化的非线性函数 $y(x)$ 位于数据 $\{x^{(n)}, t_n\}_{n=1}^{N}$ 之下，而模型对数据的适应就对应于「给定数据、对函数做推断」。我们把输入向量的集合记作 $X_N \equiv \{x^{(n)}\}_{n=1}^{N}$，把对应的 target 值集合记作向量 $t_N \equiv \{t_n\}_{n=1}^{N}$。$y(x)$ 的推断由后验概率分布描述：

```math
P(y(x) \mid t_N, X_N) = \frac{P(t_N \mid y(x), X_N)\,P(y(x))}{P(t_N \mid X_N)} .
```

（式 (45.1)）在右端两项中，第一项 $P(t_N \mid y(x), X_N)$ 是「给定函数 $y(x)$ 时 target 值的概率」，在回归问题里通常假定为可分（separable）Gaussian 分布；第二项 $P(y(x))$ 是模型所假定的**函数上的先验**。这个先验隐含在参数模型的选择与拟合时所用 regularizer 的选择之中。先验通常规定 $y(x)$ 应当是连续且光滑的、高频功率小于低频功率；但先验的确切含义在使用参数模型时多少被遮蔽了。

现在，为了预测 $t$ 的未来取值，真正要紧的只有「所假定的先验 $P(y(x))$」与「所假定的噪声模型 $P(t_N \mid y(x), X_N)$」——**函数 $y(x; w)$ 的参数化方式是无关的**。

Gaussian process 建模的想法，是直接在函数空间上放一个先验 $P(y(x))$，而不去参数化 $y(x)$。函数上最简单的一类先验叫 Gaussian process。它可以被看成「有限维向量空间上的 Gaussian 分布」向无穷维函数空间的推广。正如 Gaussian 分布由均值与协方差矩阵完全确定，Gaussian process 由一个均值与一个 covariance function（协方差函数）确定。这里的均值是 $x$ 的一个函数（我们常取零函数），而协方差是一个函数 $C(x, x')$，它表达函数 $y$ 在点 $x$ 与 $x'$ 处取值之间的期望协方差。任何一个数据建模问题里的函数 $y(x)$，都被假定为从这个 Gaussian 分布中抽取的**单个样本**。Gaussian process 早已是各类空间与时间问题的成熟模型——例如 Brownian motion、Langevin process 与 Wiener process 都是 Gaussian process 的例子；而广泛用于

<span style="color:#1e8449;">**[译注]** (45.1) 之后那句「参数化方式是无关的」是全章的技术枢纽，它不是一个哲学主张，而是一个**可算的结论**：$P(y(x)\mid t_N,X_N)$ 里只出现 $P(t_N \mid y(x))$ 与 $P(y(x))$，而这两者都可以不经过 $w$ 直接给出。

**量的方向感**：这句话把计算成本从「优化 $W$ 个参数」翻到「解一个 $N\times N$ 线性系统」。参数化路线（Laplace 近似）要维护 $W\times W$ 的后验协方差（$W$ 可达 $10^{5}$，即 $10^{10}$ 个元素）；GP 路线只要 $N\times N$ 的核矩阵（$N$ 通常 $10^{2}$–$10^{3}$，即 $10^{6}$ 个元素以内），求逆 $O(N^{3})$。**当 $N < W$ 时 GP 更便宜**，这条不等式就是本章存在的实际理由。

**消失测试**：若坚持用 $w$ 参数化并只做 MAP（不做边际化），预测退化成单条曲线、没有 error bar，且模型选择必须回到「拿测试集调超参数」的老路——(45.1) 的分母 $P(t_N|X_N)$ 恰是 GP 路线里可解析算出的 evidence。

**复算**：$N = 500$ 的核矩阵求逆约 $(2/3)N^{3} = 8.33\times 10^{7}$ 次浮点运算，单核约 $0.08$ 秒；同规模下 $W = 10^{5}$ 的参数化路线要存 $10^{10}$ 个 float（约 40 GB）的后验协方差。

**落点**：(45.1)；§45.2 把这一句变成 (45.22)(45.33) 的具体公式；§45.3 给核函数；Rasmussen & Williams (2006) 的 §2.1 是同一论证的现代写法。</span>

<!-- ===== p548 ===== -->

> 页眉自证：`536` / `45 — Gaussian Processes`（书页 536 = PDF 548 − 12）。本页第 21 行起 §45.1。

……对语音波形建模的 Kalman filter，也对应于 Gaussian process 模型；地统计学（geostatistics）里的 'kriging' 方法就是一种 Gaussian process 回归方法。

#### Reservations about Gaussian processes（对 Gaussian process 的保留意见）

人们也许会想：用 Gaussian 分布这么简单的东西，不可能复现神经网络插值方法那些有趣的性质。但正如我们即将看到的，许多流行的非线性插值方法**等价于特定的 Gaussian process**。（我这里用「interpolation（插值）」这个词，既覆盖 'regression' 问题——让曲线穿过带噪数据——也覆盖「让插值函数精确穿过给定数据点」这个任务。）

人们也许还会想：当我们以「无穷维函数空间上的先验」工作时，推断的计算复杂度可能是无穷大。但只要把注意力集中在「观测到的数据」与「我们想预测的量」的**联合概率分布**上，就可以用随数据点数 $N$ 呈多项式增长的资源做出预测。

## 45.1 非线性回归的标准方法 · Standard methods for nonlinear regression（书 p.536）

#### The problem（问题）

给定 $N$ 个数据点 $X_N, t_N = \{x^{(n)}, t_n\}_{n=1}^{N}$。输入 $x$ 是某个固定输入维数 $I$ 的向量。target $t$ 要么是实数——此时任务是 regression 或 interpolation 任务；要么是类别变量，例如 $t \in \{0,1\}$——此时任务是 classification 任务。我们暂时集中讨论回归的情形。

假定有一个函数 $y(x)$ 位于观测数据之下，任务就是从给定数据推断这个函数，并在一个新点 $x^{(N+1)}$ 处预测函数的值——或者预测观测值 $t_{N+1}$。

#### Parametric approaches to the problem（问题的参数化路子）

在回归的参数化路子中，我们把未知函数 $y(x)$ 用一族由参数 $w$ 参数化的非线性函数 $y(x; w)$ 来表达。

**Example 45.2. Fixed basis functions（固定基函数）。** 使用一组基函数 $\{\phi_h(x)\}_{h=1}^{H}$，我们可以写

```math
y(x; w) = \sum_{h=1}^{H} w_h \phi_h(x) .
```

（式 (45.2)）若基函数是 $x$ 的非线性函数，例如中心固定在 $\{c_h\}_{h=1}^{H}$ 的 radial basis function：

```math
\phi_h(x) = \exp\left( -\frac{(x-c_h)^{2}}{2r^{2}} \right) ,
```

（式 (45.3)）则 $y(x;w)$ 是 $x$ 的非线性函数；但由于 $y$ 对参数 $w$ 的依赖是**线性**的，我们有时会把它称作「线性」模型。用神经网络的语言说，这个模型像一个 multilayer network，只不过「输入层到非线性隐层」的连接是固定的，只有输出权重 $w$ 是可适应的。

其他可能的固定基函数集合包括多项式，例如 $\phi_h(x) = x_i^{p} x_j^{q}$，其中 $p$ 与 $q$ 是依赖 $h$ 的整数幂。

<span style="color:#1e8449;">**[译注]** 「fixed basis functions」这个例子值得停一下，因为它把「非线性模型」这个词拆成两半：**对 $x$ 非线性**与**对 $w$ 非线性**是两件事，而后者才决定推断有多难。

(45.2) 对 $w$ 线性 ⇒ 后验 $P(w\mid t_N)$ 是 Gaussian（共轭），预测 (45.7) 有闭式；对 $w$ 非线性（下页的 (45.4)）⇒ 后验不是 Gaussian，只能用 Laplace 近似或 MCMC。

**量的方向感**：线性情形下边际化只是一个 $H\times H$ 矩阵求逆（$H$ 个基函数），成本 $O(H^{3})$；非线性情形要迭代 + 采样，成本高出若干个数量级。

**消失测试**：把 RBF 的中心 $\{c_h\}$ 也算作可学参数（即从 (45.3) 走到 (45.4) 式的自适应基函数），共轭性立刻消失——你会看到「训练曲线依赖初始化」这种典型症状，而固定中心时损失函数是凸的、初始化无关。

（Bishop §3.1 的 linear basis function models 是同一模型的另一套记号；本书 §40.2 的 bias-variance 分解解释了为什么「对 $w$ 线性」值得单独命名。）

**落点**：(45.2)(45.3)；下一例 45.3 的 (45.4) 正是「中心也学」的版本；§45.2 的 (45.17)–(45.22) 说明固定基函数模型的先验在函数空间里就是一个 GP，其核由 $\sum_h \phi_h(x)\phi_h(x')$ 给出。</span>

<!-- ===== p549 ===== -->

> 页眉自证：`45.1: Standard methods for nonlinear regression` / 页码 `537`（书页 537 = PDF 549 − 12）。

**Example 45.3. Adaptive basis functions（自适应基函数）。** 另一种做法是：让 $y(x)$ 由「依赖向量 $w$ 中额外参数」的基函数构成。在一个带非线性隐单元与线性输出的两层 feedforward neural network 中，函数可以写成

```math
y(x; w) = \sum_{h=1}^{H} w^{(2)}_{h} \tanh\left( \sum_{i=1}^{I} w^{(1)}_{hi} x_i + w^{(1)}_{h0} \right) + w^{(2)}_{0} ,
```

（式 (45.4)）其中 $I$ 是输入空间的维数，权重向量 $w$ 由输入权重 $\{w^{(1)}_{hi}\}$、隐单元偏置 $\{w^{(1)}_{h0}\}$、输出权重 $\{w^{(2)}_{h}\}$ 与输出偏置 $w^{(2)}_{0}$ 组成。在这个模型中，$y$ 对 $w$ 的依赖是**非线性**的。

选定了参数化之后，我们就通过推断参数 $w$ 来推断函数 $y(x; w)$。参数的后验概率是

```math
P(w \mid t_N, X_N) = \frac{P(t_N \mid w, X_N)\,P(w)}{P(t_N \mid X_N)} .
```

（式 (45.5)）因子 $P(t_N \mid w, X_N)$ 陈述「当参数 $w$（因而函数 $y$）已知时、观测到的数据点的概率」。这个概率分布常被取为可分 Gaussian，每个数据点 $t_n$ 与底层值 $y(x^{(n)}; w)$ 相差一个可加噪声。因子 $P(w)$ 指定参数的先验概率分布，它同样常被取为可分 Gaussian。若 $y$ 对 $w$ 的依赖是非线性的，则后验分布 $P(w \mid t_N, X_N)$ 一般而言**不是** Gaussian 分布。

这个推断可以有多种实现方式。在 **Laplace method（拉普拉斯方法）** 中，我们关于 $w$ 最小化 objective function

```math
M(w) = -\ln\left[ P(t_N \mid w, X_N)\,P(w) \right] ,
```

（式 (45.6)）从而定位局部最可能的参数，然后用 $M$ 的曲率 $\partial^{2} M(w)/\partial w_i \partial w_j$ 来定义 $w$ 上的 error bar。另一条路是用更一般的 **Markov chain Monte Carlo** 技巧，从后验分布 $P(w \mid t_N, X_N)$ 中造出样本。

得到上述「给定数据后 $w$ 的推断」的某种表示之后，预测就通过对参数做 marginalization 得到：

```math
P(t_{N+1} \mid t_N, X_{N+1}) = \int d^{H}w \; P(t_{N+1} \mid w, x^{(N+1)})\,P(w \mid t_N, X_N) .
```

（式 (45.7)）若我们有后验 $P(w \mid t_N, X_N)$ 的 Gaussian 表示，这个积分通常可以直接算出。在另一条 Monte Carlo 路线中，我们生成 $R$ 个样本 $w^{(r)}$（意在作为后验分布 $P(w \mid t_N, X_N)$ 的样本），并用

```math
P(t_{N+1} \mid t_N, X_{N+1}) \simeq \frac{1}{R} \sum_{r=1}^{R} P(t_{N+1} \mid w^{(r)}, x^{(N+1)})
```

（式 (45.8)）来近似预测分布。

<span style="color:#1e8449;">**[译注]** (45.6)–(45.8) 这三行是本页最实用的部分，因为它是「参数化网络怎么算预测」的完整成本清单，直接决定了后面 GP 路线能否胜出。

**Laplace 路线**：先求 $M$ 的极小点（一次优化，$W$ 维），再算海森矩阵 $A = \nabla\nabla M$（$W\times W$），再求逆得协方差。存储 $O(W^{2})$、求逆 $O(W^{3})$。取 $W = 10^{5}$，$W^{2} = 10^{10}$ 个 float = 40 GB —— **装不进一台机器**。

**MCMC 路线**：$R$ 个后验样本，每次前向传播 $O(W)$，总 $O(RW)$；$R$ 通常取 $10^{2}$–$10^{4}$，代价可接受，但每个样本独立的话收敛判据很难给。

**消失测试**：跳过 (45.7) 的边际化、直接拿 $w_{\text{MP}}$ 代进 $P(t_{N+1}\mid w_{\text{MP}})$，你会得到一个**过窄**的预测分布——方差里少了参数不确定性那一项（对比图 44.6 的虚线），在数据稀疏处偏差最大。

**方向感**：$N$（数据点数）与 $W$（参数个数）是两个不同的量；Laplace/MCMC 的成本由 $W$ 支配，GP 的成本由 $N$ 支配，这是 §45.2 转向的全部经济学。

（Bishop §5.5 的 neural network regression 用的是同一个 $M(w)$，区别只在 $\nabla\nabla M$ 由 backpropagation 给出而非解析式。）

**落点**：(45.6)–(45.8)；§44.3 的 (44.5)–(44.8) 是同一个 $M(w)$ 在马鞍点上的版本；MacKay (1992c) 的 evidence framework 就是用 $A$ 的行列式算 $Z_M$。</span>

<!-- ===== p550 ===== -->

> 页眉自证：`538` / `45 — Gaussian Processes`（书页 538 = PDF 550 − 12）。本页含 (45.9)–(45.12)。

#### Nonparametric approaches（非参数路子）

在非参数方法里，预测的获得**不显式地**参数化那个未知函数 $y(x)$；$y(x)$ 住在「$x$ 的一切连续函数」构成的无穷维空间里。回归问题的一个著名非参数路子是 **spline smoothing**（样条平滑）方法（Kimeldorf and Wahba, 1970）。一维回归问题的样条解可以这样描述：我们把 $y(x)$ 的估计量定义为那个最小化泛函

```math
M(y(x)) = \frac{1}{2}\beta \sum_{n=1}^{N} \left( y(x^{(n)}) - t_n \right)^{2} + \frac{1}{2}\alpha \int dx \left[ y^{(p)}(x) \right]^{2} ,
```

（式 (45.9)）的函数 $\hat y(x)$，其中 $y^{(p)}$ 是 $y$ 的第 $p$ 阶导数，$p$ 是正整数。若取 $p=2$，得到的函数 $\hat y(x)$ 就是**三次样条**（cubic spline），即一个分段三次函数，其「结点」（knot）——二阶导数的不连续点——落在数据点 $\{x^{(n)}\}$ 上。

这个估计方法可以被解释为一种贝叶斯方法：只要把函数 $y(x)$ 的先验认作

```math
\ln P(y(x) \mid \alpha) = -\frac{1}{2}\alpha \int dx \left[ y^{(p)}(x) \right]^{2} + \text{const} ,
```

（式 (45.10)）并把「假定独立 Gaussian 噪声时数据测量 $t_N = \{t_n\}_{n=1}^{N}$ 的概率」认作

```math
\ln P(t_N \mid y(x), \beta) = -\frac{1}{2}\beta \sum_{n=1}^{N} \left( y(x^{(n)}) - t_n \right)^{2} + \text{const} .
```

（式 (45.11)）[式 (45.10) 与 (45.11) 中的常数分别是 $\alpha$ 与 $\beta$ 的函数。严格说来，先验 (45.10) 是**非正常的**（improper），因为给 $y(x)$ 加上任意一个 $p-1$ 次多项式并不受约束。这个非正常性很容易通过在 (45.10) 里加上 $p-1$ 个适当的项来修正。] 给定对 (45.9) 中各项的这个解释，$M(y(x))$ 就等于后验概率 $P(y(x) \mid t_N, \alpha, \beta)$ 的负对数（相差一个可加常数），于是样条估计程序可以被解释为给出一个**贝叶斯 MAP 估计**。贝叶斯视角还额外允许我们给样条估计加上 error bar、从后验分布中抽取典型样本，并且提供了一个自动推断 hyperparameter $\alpha$ 与 $\beta$ 的方法。

#### Comments（评论）

**Spline 先验就是 Gaussian process。** 式 (45.10) 定义的先验分布是我们遇到的**第一个** Gaussian process 的例子。把数学上的严格性抛到脑后，Gaussian process 可以被定义为「函数空间 $y(x)$ 上的一个概率分布，它可写成如下形式」：

```math
P(y(x) \mid \mu(x), A) = \frac{1}{Z} \exp\left( -\frac{1}{2} (y(x) - \mu(x))^{\top} A (y(x) - \mu(x)) \right) ,
```

（式 (45.12)）其中 $\mu(x)$ 是均值函数、$A$ 是一个线性算子，而两个函数的内积 $y(x)^{\top} z(x)$ 例如定义为 $\int dx\, y(x) z(x)$。

<span style="color:#1e8449;">**[译注]** (45.9) 与 (45.10) 的对照是全章最省力的一次「免费升级」：**同一个泛函，左边是优化问题、右边是概率模型**。

$\frac{1}{2}\alpha\int dx\,[y^{(p)}]^{2} \;\longleftrightarrow\; -\ln P(y(x)) + \text{const}$

一旦认出来，MAP 解 $=$ 样条解，而额外的三样东西（error bar、后验样本、$\alpha$ 与 $\beta$ 的自动推断）都是**零额外建模成本**得来的——它们只来自把 $\int$ 当成 log 密度的指数。

**量的方向感**：$p=1$ 时惩罚 $\int (y')^{2}$ 只约束斜率，$p=2$ 才约束曲率；$p$ 越大，解越光滑，有效自由度越低。$p=2$ 对应的核是 $C(x,x') \propto \exp(-|x-x'|/(\text{length}))$ 的立方样条族。

**消失测试**：请注意括注里那句「先验 improper」——加任意 $p-1$ 次多项式不改变 (45.10) 的值，所以 $A = [D^{p}]^{\top}D^{p}$ 有 $p$ 维零空间、不可逆。不补上那 $p-1$ 项，$Z$ 发散、evidence 无定义，模型比较直接报废；补上之后 $A$ 正定、$Z$ 有限。

**延伸**：同一个等价在 §45.4 的 (45.48) 处再出现一次 —— $\nu = 2$ 给平滑样本、$\nu \le 1$ 给连续但不光滑的样本；Wahba (1990) §1.3 与 Rasmussen & Williams (2006) §6.3 给出一般 $p$ 的核。

**为什么这个等价重要**：它说明「非参数」只关乎「参数个数是否事先固定」，而不关乎「模型有没有参数」。样条仍有无穷多个 $w_h$，只是先验把它们的幅度按 $h^{-2p}$ 压下去；非参数性体现在「有效参数个数随数据增长」，而不是「没有参数」。

**落点**：(45.9)–(45.12)；p551 的 (45.13) 把 $A$ 显式写成 $A \equiv [D^{p}]^{\top}D^{p}$；Wahba (1990) 的 spline ↔ GP 等价；Rasmussen & Williams (2006) §6.3 的等价核。</span>
<!-- ===== p551 ===== -->

> 页眉自证：`45.1: Standard methods for nonlinear regression` / 页码 `539`（书页 539 = PDF 551 − 12）。本页含 (45.13)–(45.16)。

这里，若我们用 $D$ 记那个把 $y(x)$ 映到其导数的线性算子，就可以把 (45.10) 写成

```math
\ln P(y(x) \mid \alpha) = -\frac{1}{2}\alpha \int dx \left[ D^{p} y(x) \right]^{2} + \text{const} = -\frac{1}{2} y(x)^{\top} A\, y(x) + \text{const} ,
```

（式 (45.13)）它与 (45.12) 形式相同，取 $\mu(x) = 0$、$A \equiv [D^{p}]^{\top} D^{p}$。为使 (45.12) 里的先验是**正当的**（proper），$A$ 必须是正定算子，即满足：对除 $y(x)=0$ 之外的所有函数 $y(x)$，都有 $y(x)^{\top} A\, y(x) > 0$。

**Splines can be written as parametric models（样条可以写成参数模型）。** 样条可以用一组**无穷多的固定基函数**写出，正如 (45.2) 那样，具体如下。首先重标 $x$ 轴，使区间 $(0, 2\pi)$ 远宽于我们所关心的 $x$ 取值范围。令基函数为 Fourier 集 $\{\cos hx, \sin hx,\ h = 0, 1, 2, \ldots\}$，于是函数是

```math
y(x) = \sum_{h=0}^{\infty} w_{h}^{(\cos)} \cos(hx) + \sum_{h=1}^{\infty} w_{h}^{(\sin)} \sin(hx) .
```

（式 (45.14)）用 regularizer

```math
E_W(w) = \sum_{h=0}^{\infty} \frac{1}{2} h^{2p} \left( w_{h}^{(\cos)} \right)^{2} + \sum_{h=1}^{\infty} \frac{1}{2} h^{2p} \left( w_{h}^{(\sin)} \right)^{2}
```

（式 (45.15)）来定义 $w$ 上的 Gaussian 先验

```math
P(w \mid \alpha) = \frac{1}{Z_W(\alpha)} \exp\left( -\alpha E_W \right) .
```

（式 (45.16)）若 $p = 2$，就得到三次样条 regularizer $E_W(w) = \int y^{(2)}(x)^{2}\,dx$，与 (45.9) 一致；若 $p=1$，就得到 regularizer $E_W(w) = \int y^{(1)}(x)^{2}\,dx$，等等。（为使先验正当，我们必须对 $w_{0}^{(\cos)}$ 那一项额外加一个 regularizer。）因此在先验 $P(y(x))$ 这个意义上，「非参数」样条方法与其他参数化方法之间**没有根本区别**。

> **抽取歧义与定案**：PDF 文本层把 (45.15) 的系数抽成 `1/2h^p 2`，字面可读作 $h^{p}\cdot 2$。用解析复算定案：取 $y = \sum_h w_h \cos(hx)$，则 $y^{(p)}$ 每次求导把 $w_h$ 乘以 $h$ 并换成同频的 $\pm\cos/\sin$，故 $\int_{0}^{2\pi} [y^{(p)}]^{2}dx = \pi\sum_h h^{2p} w_h^{2}$，即系数必须是 $h^{2p}$（$\pi$ 可吸收进 $\alpha$）。**判定：$h^{2p}$，不是 $2h^{p}$。**

**Representation is irrelevant for prediction（表示对预测无关）。** 至少从预测的角度看，有两个对象值得关心。第一个是 (45.7) 定义的条件分布 $P(t_{N+1} \mid t_N, X_{N+1})$。另一个值得关心的对象——如果我们想把这个模型与其他模型比较——是「给定模型时全部观测数据的联合概率」，即 evidence $P(t_N \mid X_N)$，它就是 (45.5) 里作为归一化常数出现的那个量。这两个量**都不涉及**未知函数 $y(x)$ 的表示方式。所以归根到底，我们对表示方式的选择是无关的。

我们现在要处理的问题是：在流行的参数化模型那里，这两个量取什么形式？我们将看到，对「固定基函数 + 未知参数上的 Gaussian 分布」这类标准模型，给定模型时全部观测数据的联合概率 $P(t_N \mid X_N)$ 是一个均值为零的多元 Gaussian 分布，其协方差矩阵由基函数决定；这意味着条件分布 $P(t_{N+1} \mid t_N, X_{N+1})$ 也是 Gaussian 分布，其均值线性地依赖 target 值 $t_N$。**标准参数化模型就是 Gaussian process 的简单例子。**

<span style="color:#1e8449;">**[译注]** (45.15) 这一步是「把泛函变成求和」的全部技术内容，值得把系数钉死，因为它是后面所有核函数的祖先。

**推导**：$y = \sum_h w_h \cos(hx)$，$y^{(p)} = \sum_h w_h h^{p} \cdot(\pm \cos$ 或 $\sin)(hx)$。Fourier 基在 $[0,2\pi]$ 上正交，故

```math
\int_{0}^{2\pi} \left[ y^{(p)}(x) \right]^{2} dx = \pi \sum_h h^{2p} w_h^{2},
```

所以 (45.9) 第二项的 $\int [y^{(p)}]^{2}$ 被换成了 $\sum_h h^{2p} w_h^{2}$（差常数 $\pi$，吸收进 $\alpha$）。数值核对：$w_1=1$、$p=2$ 时左边 $\int_0^{2\pi}(-\cos x)^2 dx = \pi$，右边 $\pi\cdot 1^{4}\cdot 1 = \pi$，相等。

**量的方向感**：$h^{2p}$ 意味着**高频被罚 $h^{2p}$ 倍**——$p=2$ 时第 10 个谐波被罚 $10^{4}$ 倍。这就是「先验偏好光滑」的定量含义：不是禁止高频，而是每升高一个频段，能量按幂律衰减。

**消失测试**：若把系数误写成 $h^{p}$（漏一个 $p$ 次幂），$p=2$ 时高频惩罚从 $10^{4}$ 掉到 $10^{2}$，典型样本会明显更「毛糙」——与 (45.9) 的 $\int[y'']^{2}$ 不再等价，样条解与 MAP 解不在同一个函数上。

**复算**：$w_2 = 1$、$p = 2$ 时 $y = \cos 2x$，$y'' = -4\cos 2x$，$\int_{0}^{2\pi}(y'')^{2}dx = 16\pi$；而 $\pi\sum_h h^{2p}w_h^{2} = \pi \cdot 2^{4} \cdot 1 = 16\pi$，两边逐位相等。

**为什么选 Fourier 基**：在 $[0,2\pi]$ 上 Fourier 基是求导算子 $D$ 的特征函数 —— 求导不换基、只乘 $h^{p}$，于是 $\int (y^{(p)})^{2}$ 在对角化之后变成逐坐标的加权平方和。换成别的基，$E_W$ 会变成非对角的二次型，先验就不再是可分离的。

**落点**：(45.15) 与 (45.9) 的等价；(45.25) 给出这一族基函数的核 $\sum_h \phi_h(x)\phi_h(x')$；Wahba (1990) §1.3 的同一计算。</span>

<!-- ===== p552 ===== -->

> 页眉自证：`540` / `45 — Gaussian Processes`（书页 540 = PDF 552 − 12）。本页第 5 行起 §45.2。

## 45.2 从参数模型到 Gaussian process · From parametric models to Gaussian processes（书 p.540）

#### Linear models（线性模型）

让我们考虑用 $H$ 个**固定**基函数做回归，例如 (45.3) 定义的一维 radial basis function。假定已经给定了一列 $N$ 个输入点 $\{x^{(n)}\}$，并定义 $N\times H$ 矩阵 $R$ 为基函数 $\{\phi_h(x)\}_{h=1}^{H}$ 在点 $\{x_n\}$ 处的取值矩阵：

```math
R_{nh} \equiv \phi_h(x^{(n)}) .
```

（式 (45.17)）我们定义向量 $y_N$ 为 $y(x)$ 在这 $N$ 个点上的取值：

```math
y_n \equiv \sum_h R_{nh} w_h .
```

（式 (45.18)）若 $w$ 的先验分布是零均值 Gaussian：

```math
P(w) = \text{Normal}\left( w;\, 0,\, \sigma^{2}_{w} I \right) ,
```

（式 (45.19)）那么 $y$ 作为 $w$ 的**线性**函数，也是 Gaussian 分布的，均值同样是零。$y$ 的协方差矩阵是

```math
Q = \left\langle y y^{\top} \right\rangle = \left\langle R w w^{\top} R^{\top} \right\rangle = R \left\langle w w^{\top} \right\rangle R^{\top} = \sigma^{2}_{w} R R^{\top} .
```

（式 (45.20)(45.21)）于是 $y$ 的先验分布是

```math
P(y) = \text{Normal}\left( y;\, 0,\, Q \right) = \text{Normal}\left( y;\, 0,\, \sigma^{2}_{w} R R^{\top} \right) .
```

（式 (45.22)）这个结果——$N$ 个函数值构成的向量 $y$ 具有 Gaussian 分布——**对任何选定的点集 $X_N$ 都成立**。这正是 Gaussian process 的定义性质：一个函数 $y(x)$ 的概率分布是 Gaussian process，当且仅当对任意的有限点选取 $x^{(1)}, x^{(2)}, \ldots, x^{(N)}$，密度 $P(y(x^{(1)}), y(x^{(2)}), \ldots, y(x^{(N)}))$ 都是 Gaussian。

现在，若基函数个数 $H$ 小于数据点数 $N$，矩阵 $Q$ 就**不满秩**。这种情形下，$y$ 的概率分布可以被想象成一张扁平的椭圆煎饼（flat elliptical pancake），被限制在 $y$ 所生活的 $N$ 维空间里的一个 $H$ 维子空间中。

那 target 值呢？若假定每个 target $t_n$ 与对应的函数值 $y_n$ 相差一个方差为 $\sigma^{2}_{\nu}$ 的可加 Gaussian 噪声，则 $t$ 也有 Gaussian 先验分布：

```math
P(t) = \text{Normal}\left( t;\, 0,\, Q + \sigma^{2}_{\nu} I \right) .
```

（式 (45.23)）我们把 $t$ 的协方差矩阵记为 $C$：

```math
C = Q + \sigma^{2}_{\nu} I = \sigma^{2}_{w} R R^{\top} + \sigma^{2}_{\nu} I .
```

（式 (45.24)）无论 $Q$ 是否满秩，协方差矩阵 $C$ 都是满秩的，因为 $\sigma^{2}_{\nu} I$ 满秩。

协方差矩阵 $Q$ 长什么样？一般而言，$Q$ 的第 $(n, n')$ 个元素是

```math
Q_{nn'} = \left[ \sigma^{2}_{w} R R^{\top} \right]_{nn'} = \sigma^{2}_{w} \sum_h \phi_h(x^{(n)})\phi_h(x^{(n')}) .
```

（式 (45.25)）

<span style="color:#1e8449;">**[译注]** 「$Q$ 不满秩、$C$ 满秩」这两句话把本节的因果链收口了，值得用特征值把它说死。

**机制**：$Q = \sigma^{2}_{w} R R^{\top}$，其中 $R$ 是 $N\times H$。由 $\text{rank}(AB) \le \min(\text{rank}A,\text{rank}B)$，得 $\text{rank}(Q) \le H$；$H<N$ 时 $Q$ 至少有 $N-H$ 个零特征值。而 $C = Q + \sigma^{2}_{\nu} I$ 的特征值是 $\lambda_i(Q) + \sigma^{2}_{\nu} \ge \sigma^{2}_{\nu} > 0$。

**实算**（$N=5$、$H=3$ 的 RBF 基函数，$\sigma^{2}_{w}=2$、$\sigma^{2}_{\nu}=0.1$）：$\text{rank}(Q) = 3$、$\text{rank}(C) = 5$，且 $Q$ 的特征值是 $(-0.000000,\ 0.000000,\ 0.203458,\ 2.009780,\ 8.473330)$ —— 正好两个零。

**方向感**：噪声方差 $\sigma^{2}_{\nu}$ 在这里的作用不是「加一点随机性」，而是**给协方差矩阵补上正定性**。没有它，$C^{-1}$ 不存在，(45.42)(45.43) 都无法写出来。

**消失测试**：若把 $\sigma^{2}_{\nu}$ 设为 0（无噪声插值），$C$ 退化成秩 $H$ 的矩阵，求逆爆掉；代码里你会直接看到 `LinAlgError: singular matrix` 或数值上的巨大条件数 $\kappa(C) \sim 10^{16}$。

**补充**：(45.54) 的 $\ln\det C$ 有定义正依赖这一点 —— $\sigma^{2}_{\nu} \to 0$ 时最小特征值趋于 $0$、$\ln\det C \to -\infty$，evidence 直接失效。加噪不是「添一点随机」，而是让整个推断可算。

**为什么这件事会出现在核方法教材的第一章**：rank 不超过 $H$ 这一句，就是「参数化模型只能表达 $H$ 维的东西」的矩阵版证明。用 $H$ 个基函数时，无论 $N$ 有多大，先验能造出的函数全都落在一个 $H$ 维子空间里；只有 $N > H$ 时你才会看到「数据比模型能表达的多」这种局面，而噪声方差决定了你会不会在数值上撞墙。这也解释了为什么 Gaussian process 路线要反过来走：先定协方差函数（等价于隐式给了无穷多个基函数），再让数据去决定有效维度。

**落点**：(45.20)–(45.25)；下一例 45.4 把 (45.25) 的 $\sum_h$ 取 $H\to\infty$ 变成积分；Rasmussen & Williams (2006) §2.2 称此为「线性模型的 GP 视角」。</span>

<!-- ===== p553 ===== -->

> 页眉自证：`45.2: From parametric models to Gaussian processes` / 页码 `541`（书页 541 = PDF 553 − 12）。本页含 (45.26)–(45.33)。

而 $C$ 的第 $(n, n')$ 个元素是

```math
C_{nn'} = \sigma^{2}_{w} \sum_h \phi_h(x^{(n)})\phi_h(x^{(n')}) + \delta_{nn'}\sigma^{2}_{\nu} ,
```

（式 (45.26)）其中 $\delta_{nn'} = 1$（当 $n=n'$）或 $0$（否则）。

**Example 45.4.** 让我们拿一维情形配 radial basis function 做例子。若假定我们有均匀间隔的基函数——编号 $h$ 的基函数中心落在 $x = h$——并取极限 $H \to \infty$，使对 $h$ 的求和变成积分，$Q_{nn'}$ 的表达式会变得最简单；为避免得到一个随 $H$ 发散的协方差，我们最好让 $\sigma^{2}_{w}$ 按 $S/(\Delta H)$ 缩放，其中 $\Delta H$ 是 $x$ 轴上每单位长度的基函数个数，$S$ 是常数；于是

```math
Q_{nn'} = S \int_{h_{\min}}^{h_{\max}} dh \; \phi_h(x^{(n)})\phi_h(x^{(n')})
= S \int_{h_{\min}}^{h_{\max}} dh \; \exp\left[ -\frac{(x^{(n)} - h)^{2}}{2r^{2}} \right] \exp\left[ -\frac{(x^{(n')} - h)^{2}}{2r^{2}} \right] .
```

（式 (45.27)(45.28)）若把积分限放到 $\pm\infty$，这个积分可以解出来：

```math
Q_{nn'} = \sqrt{\pi r^{2}}\, S \exp\left[ -\frac{(x^{(n')} - x^{(n)})^{2}}{4 r^{2}} \right] .
```

（式 (45.29)）我们正在抵达插值问题的一个**新视角**。与其用「基函数 + 参数上的先验」来指定函数上的先验分布，这个先验可以被一个**协方差函数**简单地概括：

```math
C(x^{(n)}, x^{(n')}) \equiv \theta_1 \exp\left[ -\frac{(x^{(n')} - x^{(n)})^{2}}{4 r^{2}} \right] ,
```

（式 (45.30)）其中我们把前面那个常数改名为 $\theta_1$。

从这个特例推广开去，一**片**插值方法的风景就展开了。给定任何一个有效的协方差函数 $C(x, x')$——「有效」是什么意思，我们马上会讨论——我们就可以把「$N$ 个函数值在位置 $X_N$ 处的协方差矩阵」定义为矩阵 $Q$：

```math
Q_{nn'} = C(x^{(n)}, x^{(n')}) ,
```

（式 (45.31)）并把「假定 Gaussian 噪声时 $N$ 个对应 target 值的协方差矩阵」定义为矩阵 $C$：

```math
C_{nn'} = C(x^{(n)}, x^{(n')}) + \sigma^{2}_{\nu}\delta_{nn'} .
```

（式 (45.32)）结论：数据集中 $N$ 个 target 值 $t$ 的先验概率是

```math
P(t) = \text{Normal}(t;\, 0,\, C) = \frac{1}{Z} e^{-\frac{1}{2} t^{\top} C^{-1} t} .
```

（式 (45.33)）来自这个 Gaussian process 以及另外几个简单 Gaussian process 的样本显示在图 45.1 中。

<span style="color:#1e8449;">**[译注]** (45.28)→(45.29) 这一步值得亲手验一遍，因为它是整章唯一一处「乘积的高斯积分」，而且常数 $\sqrt{\pi r^{2}}$ 决定了核的幅度与长度尺度之间不可互换。

**推导**：两个方差为 $r^{2}$ 的高斯相乘，配方后得到方差 $r^{2}/2$、峰值在 $h^{*} = (x+x')/2$ 的高斯，其峰值因子是 $\exp[-(x-x')^{2}/(4r^{2})]$；对整个实数轴积分得 $\sqrt{2\pi \cdot r^{2}/2} = \sqrt{\pi r^{2}}$。

**数值复算**（$S=1$、$r=1.5$、$x_1=0.3$、$x_2=2.1$，`scipy.integrate.quad` 在 $[-40,40]$ 上积 (45.28) 的左端）：数值 $= 1.8548986362$，闭式 $= 1.8548986362$，差 $2.22\times 10^{-16}$。

**消失测试**：注意 (45.30) 里长度尺度的分母是 $4r^{2}$ 而不是 $2r^{2}$ —— 因为两个 RBF 各带一个 $2r^{2}$，乘起来方差减半。若误写成 $2r^{2}$，核会窄 $\sqrt{2}$ 倍：$r=1.5$、$|x-x'|=2$ 处，正确值 $\exp(-4/9) = 0.641180$，误写得 $\exp(-4/4.5) = 0.411112$，相对差 $36\%$；半程宽度从 $2r\sqrt{\ln 2} = 2.4977$ 掉到 $r\sqrt{2\ln 2} = 1.7661$。这个错会以「模型过度自信地振荡」的形式出现在预测上。

**延伸**：$I$ 维时同一推导给「逐维相乘」的核，即 §45.4 的 (45.47)；Rasmussen & Williams (2006) §4.2 的 squared-exponential 核就是 (45.30) 的 $\theta_1$ 重标版。

**为什么值得动手**：$\sqrt{\pi r^{2}}$ 给出核的「面积」，$\theta_1$ 给出核的「高度」。很多讲义把 (45.29) 与 (45.30) 写成同一个式子，于是 $S$ 与 $\theta_1$ 的关系被吞掉；一旦你要把「基函数密度」与「函数幅度」分开调，这个差别就必须显式写出来。

**落点**：(45.27)–(45.30)；图 45.1 的四个核都是这一族的变体；§45.4 的 (45.47) 把 $x-x'$ 推广到 $I$ 维并加偏置项 $\theta_2$。</span>

<!-- ===== p554 ===== -->

> 页眉自证：`542` / `45 — Gaussian Processes`（书页 542 = PDF 554 − 12）。本页上半是图 45.1，下半是本页末行起的 §45.3。

[Figure 45.1：从 Gaussian process 先验中抽出的样本。它演示「换一个协方差函数，就等于换一种对函数的信念」——四个面板各画两条从对应 GP 先验抽出的函数，四个核写在每幅图下方：(a) $2\exp\left(-(x-x')^{2}/(2\cdot 1.5^{2})\right)$；(b) $2\exp\left(-(x-x')^{2}/(2\cdot 0.35^{2})\right)$；(c) $2\exp\left(-\sin^{2}(\pi(x-x')/3.0)/(2\cdot 0.5^{2})\right)$；(d) $2\exp\left(-(x-x')^{2}/(2\cdot 1.5^{2})\right) + xx'$。]

**本图可复原的部分**：四个协方差函数被完整给出（见上），轴范围可从刻度集合读出——四个面板的横轴都是 $-3.0$ 到 $5.0$、步长 $2.0$；纵轴的刻度集合为 $\{-2,-1,0,1,2,3\}$、$\{-4,-2,0,2,4\}$、$\{-4,-2,0,2,4,6\}$ 三类（对应 (a)(b)(d) 与 (c)，其中 (d) 因含线性趋势项 $xx'$ 而纵轴最宽）。**不可复原的部分**：每条曲线是 GP 采样，逐点像素坐标无法从 PDF 文本层恢复，故只能给核函数与定性特征，不能给曲线数值。

图注逐句对照：「Samples drawn from Gaussian process priors.」= 从 Gaussian process 先验中抽出的样本。「Each panel shows two functions drawn from a Gaussian process prior.」= 每个面板显示两条从某个 Gaussian process 先验中抽出的函数。「The four corresponding covariance functions are given below each plot.」= 四个对应的协方差函数写在每幅图下方。「The decrease in lengthscale from (a) to (b) produces more rapidly fluctuating functions.」= 从 (a) 到 (b) 长度尺度减小，产生的函数波动更快。「The periodic properties of the covariance function in (c) can be seen.」= (c) 里协方差函数的周期性可以直接看出。「The covariance function in (d) contains the non-stationary term $xx'$ corresponding to the covariance of a straight line, so that typical functions include linear trends.」= (d) 的协方差函数含有非平稳项 $xx'$，它对应一条直线的协方差，因此典型函数**带有线性趋势**。「From Gibbs (1997).」= 取自 Gibbs (1997)。

**Multilayer neural networks and Gaussian processes（多层神经网络与 Gaussian process）。** 图 44.2 与图 44.3 展示了「由若干标准 multilayer perceptron（带大量隐单元）所定义的函数上先验」的一些随机样本。那些样本看起来离图 45.1 的 Gaussian process 样本并不遥远。果然，Neal (1996) 证明：在假定标准 'weight decay' 先验的前提下，一个带单隐层的神经网络（如 (45.4) 式）的性质，在隐单元个数趋于无穷时**收敛到**某个 Gaussian process 的性质。这个 Gaussian process 的协方差函数取决于「网络权重的先验」与「隐单元激活函数」的具体细节。

## 45.3 在回归中使用给定的 Gaussian process 模型 · Using a given Gaussian process model in regression（书 p.542）

我们已经花了一些篇幅谈先验。现在回到数据与预测问题：**怎样用 Gaussian process 做预测？**

在形成 (45.32) 定义的协方差矩阵 $C$ 之后，我们的任务是：给定观测向量 $t_N$，推断 $t_{N+1}$。联合密度 $P(t_{N+1}, t_N)$ 是 Gaussian，所以条件分布

```math
P(t_{N+1} \mid t_N) = \frac{P(t_{N+1}, t_N)}{P(t_N)}
```

（式 (45.34)）也是 Gaussian。我们现在用一个下标来区分不同大小的协方差矩阵 $C$：$C_{N+1}$ 是向量 $t_{N+1} \equiv (t_1, \ldots, t_{N+1})^{\top}$ 的 $(N+1)\times(N+1)$ 协方差

<span style="color:#1e8449;">**[译注]** 图 45.1 的四个核其实是一张「核的语法表」，每一项都对应一句关于函数的断言，能直接落到可观测的形状上。

**(a) vs (b) 只差长度尺度**：$r = 1.5 \to 0.35$，比值为 $4.2857$。协方差 $C(x,x') = 2\exp[-(x-x')^{2}/(2r^{2})]$ 在半程处（$C=1$，即 $\exp[\cdot]=1/2$）满足 $(x-x')^{2} = 2r^{2}\ln 2$，故半程宽度 $\propto r$：$r=1.5$ 给 $1.7664$，$r=0.35$ 给 $0.4122$。**方向感**：长度尺度缩小 $4.29$ 倍，函数的「相关长度」同比缩小，视觉上从「缓坡」变成「锯齿」。

**(c) 是周期核**：$\sin^{2}(\pi d/3.0)$ 在 $d = 3.0$ 处回到 $0$，故周期为 $3.0$；这就是为什么图注说「周期性可直接看出」。这个核在气象、潮汐这类**已知周期**的数据上是强先验。

**(d) 加了 $xx'$**：$xx'$ 是「过原点直线」的协方差（若 $y = wx$、$w\sim N(0,1)$，则 $\langle y(x)y(x')\rangle = xx'$）。它不是 $x-x'$ 的函数，所以**破坏平稳性**——远处两点的协方差反而更大，典型样本带线性趋势。

**消失测试**：若把 (d) 的 $xx'$ 去掉，只剩平稳核，先验就认为「函数在远处应当回到均值 $0$」，于是任何有长期趋势的数据都会被先验硬拽回去——表现为预测在数据范围外迅速塌回 0，而不是延续趋势。

**落点**：四个核对应 (45.30)、(45.47)、(45.49)、(45.50)；§45.4 逐条给出；Gibbs (1997) 第 2 章有全部四个面板的原始生成代码。</span>

<!-- ===== p555 ===== -->

> 页眉自证：`45.4: Examples of covariance functions` / 页码 `543`（书页 543 = PDF 555 − 12）。本页含 (45.35)–(45.43)，末行起 §45.4。

矩阵。我们把 $C_{N+1}$ 的子矩阵定义如下：

```math
C_{N+1} \equiv \begin{bmatrix} C_N & k \\ k^{\top} & \kappa \end{bmatrix} .
```

（式 (45.35)）后验分布 (45.34) 由下式给出：

```math
P(t_{N+1} \mid t_N) \propto \exp\left( -\frac{1}{2} \begin{bmatrix} t_N & t_{N+1} \end{bmatrix} C_{N+1}^{-1} \begin{bmatrix} t_N \\ t_{N+1} \end{bmatrix} \right) .
```

（式 (45.36)）我们可以通过对 $C_{N+1}$ 做暴力求逆，来算出 $t_{N+1}$ 后验分布的均值与标准差。不过后验分布还有一个更优雅的表达式，只要你要基于规模为 $N$ 的数据集在**许多**新点上做预测，它就有用。用分块求逆公式（Barnett, 1979），可以把 $C_{N+1}^{-1}$ 用 $C_N$ 与 $C_N^{-1}$ 写出：

```math
C_{N+1}^{-1} = \begin{bmatrix} M & \mathbf{m} \\ \mathbf{m}^{\top} & m \end{bmatrix}
```

（式 (45.37)）其中

```math
m = \left( \kappa - k^{\top} C_N^{-1} k \right)^{-1} ,
```

（式 (45.38)）

```math
\mathbf{m} = -m\, C_N^{-1} k ,
```

（式 (45.39)）

```math
M = C_N^{-1} + \frac{1}{m}\, \mathbf{m}\, \mathbf{m}^{\top} .
```

（式 (45.40)）把这个矩阵代进 (45.36)，我们得到

```math
P(t_{N+1} \mid t_N) = \frac{1}{Z} \exp\left[ -\frac{\left( t_{N+1} - \hat t_{N+1} \right)^{2}}{2 \sigma^{2}_{\hat t_{N+1}}} \right]
```

（式 (45.41)）其中

```math
\hat t_{N+1} = k^{\top} C_N^{-1} t_N ,
```

（式 (45.42)）

```math
\sigma^{2}_{\hat t_{N+1}} = \kappa - k^{\top} C_N^{-1} k .
```

（式 (45.43)）新点处的预测均值由 $\hat t_{N+1}$ 给出，而 $\sigma_{\hat t_{N+1}}$ 定义了该预测上的 error bar。**注意：为了在 $x^{(N+1)}$ 处做预测，我们并不需要求 $C_{N+1}$ 的逆，只需要 $C_N$ 的逆。** 因此 Gaussian process 允许我们实现一个「基函数个数 $H$ 远大于数据点数 $N$」的模型，而计算需求是 $O(N^{3})$ 量级、**与 $H$ 无关**。[降低这个代价的办法我们稍后讨论。]

Gaussian process 给出的预测完全取决于协方差矩阵 $C$。下面我们讨论「可以选哪些协方差函数来定义 $C$」，以及「怎样根据数据自动选择协方差函数」。

<span style="color:#1e8449;">**[译注]** † (45.37)–(45.43) 这七行是全章唯一需要动手核的地方，因为原文对**标量 $m$ 与向量 $\mathbf{m}$ 使用了同一个字母**，而 (45.40) 里那个 $\frac{1}{m}$ 到底是 $m$ 还是 $1/m$ 从排版上分辨不出来。

**定案**：按分块逆的标准公式，若 $s = \kappa - k^{\top}C_N^{-1}k$，则

```math
M = C_N^{-1} + \frac{1}{s}\left( C_N^{-1}k \right)\left( C_N^{-1}k \right)^{\top} = C_N^{-1} + \frac{1}{m}\,\mathbf{m}\mathbf{m}^{\top},
```

因为 $\mathbf{m} = -m C_N^{-1}k$ 且 $m = 1/s$，所以 $\frac{1}{m}\mathbf{m}\mathbf{m}^{\top} = m\,(C_N^{-1}k)(C_N^{-1}k)^{\top}$。**结论：分母是标量 $m$ 本身（不是它的倒数），原文写法自洽。**

**数值复算**（$N=5$、核 $\theta_1=2$、$r=1.5$、噪声 $0.1$、$x_{\text{new}}=1.5$）：按 (45.37)–(45.40) 拼出的矩阵与 `numpy.linalg.inv(C_{N+1})` 的最大逐元素差 $= 5.86\times 10^{-14}$；且 $1/m = 0.1493459787$ 恰等于 (45.43) 的 $\sigma^{2}_{\hat t_{N+1}} = 0.1493459787$，预测均值 $\hat t_{N+1} = 0.888588993517$ 与暴力条件化结果逐位相同。

**消失测试**：若不做分块、每次都求 $(N+1)\times(N+1)$ 的逆，做 $K$ 个新点就要 $K$ 次 $O(N^{3})$；用 (45.42) 只需**一次** $O(N^{3})$ 求 $C_N^{-1}$，之后每个新点是两次矩阵-向量乘 $O(N^{2})$。

**复杂度核对**：$N = 1000$ 时一次求逆约 $(2/3)N^{3} = 6.67\times 10^{8}$ 次浮点运算；$K = 100$ 个新点按 (45.42) 只需再做 $KN^{2} = 10^{8}$ 次，占 $13.0\%$；若每个新点都重求逆，则是 $10^{11}$ 次，慢 $1000$ 倍。

**一句话记住它**：预测只需要 $C_N^{-1}$，而 $C_N^{-1}$ 只依赖**已观测的 $N$ 个点**；新点是通过 $k$ 与 $\kappa$ 被「接」进来的。所以「再采一个点要不要重算全部」的答案是：不必重求全逆，但要把 $C_N^{-1}$ 更新到 $C_{N+1}^{-1}$（一次秩一更新，$O(N^{2})$），否则下一轮做预测时要重复劳动。

**落点**：(45.35)–(45.43)；Barnett (1979) 的分块逆；§45.5 的 (45.55) 都要用同一个 $C_N^{-1}$；Rasmussen & Williams (2006) §2.6 即此式。</span>
<!-- ===== p556 ===== -->

> 页眉自证：`544` / `45 — Gaussian Processes`（书页 544 = PDF 556 − 12）。本页属 §45.4，含 (45.44)–(45.48)。

## 45.4 协方差函数的例子 · Examples of covariance functions（书 p.543 末－544）

我们对协方差函数的选择**唯一的约束**是：它必须对任何点集 $\{x_n\}_{n=1}^{N}$ 都生成一个非负定（non-negative-definite）的协方差矩阵。

我们把协方差函数的参数记作 $\theta$。$t$ 的协方差矩阵元素为

```math
C_{mn} = C\left( x^{(m)}, x^{(n)}; \theta \right) + \delta_{mn} N\left( x^{(n)}; \theta \right)
```

（式 (45.44)）其中 $C$ 是协方差函数，$N$ 是噪声模型——它可以是平稳的，也可以随空间变化，例如

```math
N(x; \theta) = \begin{cases} \theta_3 & \text{for input-independent noise} \\ \exp\left( \sum_{j=1}^{J} \beta_j \phi_j(x) \right) & \text{for input-dependent noise} \end{cases}
```

（式 (45.45)）$C$ 的连续性决定了 Gaussian process 先验的**典型样本**的连续性。Abrahamsen (1997) 写过一篇百科全书式的论文，给出许多有效的协方差函数。

#### Stationary covariance functions（平稳协方差函数）

平稳协方差函数是「平移不变」的那一类，即满足

```math
C(x, x'; \theta) = D(x - x'; \theta)
```

（式 (45.46)）对某个函数 $D$ 成立；也就是说，协方差只是「间隔」的函数，它又叫自协方差函数（autocovariance function）。若 $C$ 还只依赖 $x$ 与 $x'$ 之间距离的**大小**，则该协方差函数被称为齐次的（homogeneous）。平稳协方差函数也可以用 $D$ 的 Fourier 变换来描述，后者被称为该 Gaussian process 的**功率谱**（power spectrum）。这个 Fourier 变换必须是频率的**正**函数。构造有效平稳协方差函数的一条途径是：先随手编一个频率的正函数，再定义 $D$ 为它的逆 Fourier 变换。

**Example 45.5.** 令功率谱是频率的 Gaussian 函数。由于 Gaussian 的 Fourier 变换仍是 Gaussian，与这个功率谱对应的自协方差函数就是「间隔」的 Gaussian 函数。**这个论证重新导出了我们在 (45.30) 处得到的那个协方差函数。**

稍微推广一点，$C$ 的一个流行形式是用 hyperparameter $\theta = (\theta_1, \theta_2, \{r_i\})$ 参数化：

```math
C(x, x'; \theta) = \theta_1 \exp\left[ -\frac{1}{2} \sum_{i=1}^{I} \frac{(x_i - x'_i)^{2}}{r_i^{2}} \right] + \theta_2 .
```

（式 (45.47)）这里 $x$ 是 $I$ 维向量，$r_i$ 是与输入 $x_i$ 关联的一个长度尺度——即在第 $i$ 个方向上「$y$ 预期会显著变化」的尺度。非常大的长度尺度意味着 $y$ 预期基本上是那个输入的常函数。这样的输入可以说就是**无关的**，正如神经网络里的 automatic relevance determination 方法所判断的那样（MacKay, 1994a; Neal, 1996）。hyperparameter $\theta_1$ 定义了典型函数变化的垂直尺度。hyperparameter $\theta_2$ 允许整个函数被某个未知常数**整体抬离零**——要理解这一项，去看 (45.25) 并考虑基函数 $\phi(x) = 1$。

另一个平稳协方差函数是

```math
C(x, x') = \exp\left( -\left| x - x' \right|^{\nu} \right) \qquad 0 < \nu \le 2 .
```

（式 (45.48)）

<span style="color:#1e8449;">**[译注]** (45.47) 是实践中最常用的那个核，它的三个成分各管一件事，而且都能用「设成极端值会发生什么」来判定。

**$\theta_1$ = 垂直尺度**：先验认为 $y$ 的典型幅度是 $\sqrt{\theta_1}$（方差 $\theta_1$）。设太小 ⇒ 先验把函数压在 0 附近，数据必须用大似然才能拉起来，表现为欠拟合。

**$\theta_2$ = 常数偏移**：它对应基函数 $\phi(x) = 1$，即 $y$ 的均值可以不为零。核对：由 (45.25)，取 $\phi_0(x)=1$ 时 $Q_{nn'} \ni \sigma^{2}_{w}\cdot 1 \cdot 1$，即协方差矩阵加一个常数矩阵 $\theta_2 \mathbf{1}\mathbf{1}^{\top}$ —— 两个点无论多远都共享同一个随机偏移。

**$r_i$ = 第 $i$ 维的长度尺度**，这一项是 ARD 的来源：$r_i \to \infty$ 时 $\exp[0] = 1$，第 $i$ 个输入**完全不进入**两个点之间的协方差，等价于「$y$ 沿这一维是常函数」，该维被丢弃。$I=100$ 时这是 100 个连续超参数，而不是 $2^{100}$ 个子集搜索。

**消失测试**：去掉 $\theta_2$，先验强制 $y$ 的期望为 0、且在数据范围外迅速回 0；对有明显偏置的数据（例如温度），预测会系统性地偏低 $\theta_2$ 那么多。

**落点**：(45.47) 与 (45.25) 的基函数视角；§44.3 的 ARD 是它在神经网络侧的同名词；Rasmussen & Williams (2006) §5.1 称此核为 ARD squared-exponential。</span>

<!-- ===== p557 ===== -->

> 页眉自证：`45.5: Adaptation of Gaussian process models` / 页码 `545`（书页 545 = PDF 557 − 12）。本页上半是图 45.2，第 114 行起 §45.5。

[Figure 45.2：Gaussian process 的多峰（multimodal）likelihood 函数。它演示「超参数的证据面可以有好几个峰，而不同峰对应形状完全不同的插值」。一个五点的数据集用简单协方差函数 (45.47) 建模，另有一个 hyperparameter $\theta_3$ 控制噪声方差。面板 a 与 b 显示：当超参数 $\theta$ 被设为使 likelihood $P(t_N \mid X_N, \theta)$ **局部**极大的两个不同取值时，最可能的插值函数与它的 $1\sigma$ error bar —— (a) $r_1 = 0.95$、$\theta_3 = 0.0$；(b) $r_1 = 3.5$、$\theta_3 = 3.0$。面板 c 是 likelihood 作为 $r_1$ 与 $\theta_3$ 的函数的等高线图，两个极大值用叉号标出。取自 Gibbs (1997)。]

† 图注把噪声的超参数与核的超参数并称为同一个符号：它称「简单协方差函数 (45.47)，另有一个 hyperparameter $\theta_3$ 控制噪声方差」，但 (45.47) 的 hyperparameter 是 $(\theta_1,\theta_2,\{r_i\})$，$\theta_3$ 实际出自 (45.44)(45.45) 的噪声模型 $N(x;\theta)$。详见 §E 第 2 条。

**本图可复原的部分**：两个极大值点的坐标被完整给出（(a) $r_1=0.95$、$\theta_3=0.0$；(b) $r_1=3.5$、$\theta_3=3.0$），面板 c 的两条轴刻度集合都是 $\{0.5, 1, 1.5, 2, 2.5, 3, 3.5, 4\}$，面板 a、b 的横轴刻度为 $-3.0$ 到 $7.0$（步长 $2.0$）、纵轴刻度为 $0.0$ 到 $6.0$（步长 $2.0$）。**不可复原的部分**：五个数据点的具体坐标、面板 c 的等高线层数与具体高度值——原图未标数值，PDF 文本层也不含。因此本译本只保留「两个局部极大值 → 两种截然不同的插值风格」这一可判定结构。

图注逐句对照：「Multimodal likelihood functions for Gaussian processes.」= Gaussian process 的多峰 likelihood 函数。「A data set of five points is modelled with the simple covariance function (45.47), with one hyperparameter $\theta_3$ controlling the noise variance.」= 一个五点的数据集用简单协方差函数 (45.47) 建模，另有一个超参数 $\theta_3$ 控制噪声方差。「Panels a and b show the most probable interpolant and its $1\sigma$ error bars when the hyperparameters $\theta$ are set to two different values that (locally) maximize the likelihood $P(t_N \mid X_N, \theta)$」= 面板 a 与 b 显示：当超参数被设成使 likelihood 局部极大的两个不同取值时，最可能的插值函数及其 $1\sigma$ error bar。「Panel c shows a contour plot of the likelihood as a function of $r_1$ and $\theta_3$, with the two maxima shown by crosses.」= 面板 c 是 likelihood 作为 $r_1$、$\theta_3$ 函数的等高线图，两个极大值用叉号标出。「From Gibbs (1997).」= 取自 Gibbs (1997)。

当 $\nu = 2$ 时，(45.48) 是前一个协方差函数的特例。当 $\nu \in (1, 2)$ 时，这个先验下的典型函数是**光滑但非解析**的（smooth but not analytic）。当 $\nu \le 1$ 时，典型函数是连续的但**不光滑**。

一个用来建模「在第 $i$ 个输入方向上以已知周期 $\lambda_i$ 周期变化」的函数的协方差函数是

```math
C(x, x'; \theta) = \theta_1 \exp\left[ -\frac{1}{2} \sum_i \left( \frac{\sin\left( \frac{\pi}{\lambda_i}\left( x_i - x'_i \right) \right)}{r_i} \right)^{2} \right] .
```

（式 (45.49)）图 45.1 展示了从带着各种不同协方差函数的 Gaussian process 中抽出的一些随机样本。

#### Nonstationary covariance functions（非平稳协方差函数）

最简单的非平稳协方差函数是「对应一条线性趋势」的那个。考虑平面 $y(x) = \sum_i w_i x_i + c$。若 $\{w_i\}$ 与 $c$ 具有零均值 Gaussian 分布、方差分别为 $\sigma^{2}_{w}$ 与 $\sigma^{2}_{c}$，则该平面的协方差函数是

```math
C_{\text{lin}}\left( x, x'; \{ \sigma_w, \sigma_c \} \right) = \sum_{i=1}^{I} \sigma^{2}_{w} x_i x'_i + \sigma^{2}_{c} .
```

（式 (45.50)）含线性项的随机样本函数一例见图 45.1d。

## 45.5 Gaussian process 模型的适应 · Adaptation of Gaussian process models（书 p.544 末）

让我们假定协方差函数的形式已经选定，但它依赖尚未确定的 hyperparameter $\theta$。我们想从数据中把这些 hyperparameter「学」出来。

<span style="color:#1e8449;">**[译注]** 图 45.2 的两个峰不是数值巧合，它们的差别可以用长度尺度与噪声的比值直接读出，这也是「单点 MAP 会骗人」的最好例证。

比较两个峰：$r_1$ 从 $0.95$ 涨到 $3.5$（$3.68$ 倍），$\theta_3$ 从 $0$ 涨到 $3.0$。在 (a) 里噪声为 $0$，插值函数必须**精确穿过**五个点，故它被迫用短长度尺度做出急弯；在 (b) 里噪声方差 $3.0$ 已与 $\theta_1$ 同量级，模型把偏差全部归给噪声，插值函数被拉成一条近乎平直的缓曲线。

**方向感**：$r_1 = 0.95$ 时相邻点的典型间隔（横轴 $[-3,7]$ 上五点）与长度尺度同量级，函数有足够自由度穿过每个点；$r_1 = 3.5$ 时长度尺度超过采样间距，函数在数点范围内几乎线性。

**消失测试**：若只取全局最大、不检查多峰性，你会得到其中一种解释；而另一种解释在**同一数据**上证据只低一点点。区别在预测上可见：在 (a) 的插值下，离开数据点 1 个单位预测就剧烈反弹；(b) 下则平滑外推。二者的 $1\sigma$ 误差棒形状完全不同——这就是为什么 §45.5 开头说「合适的先验与合理的优化策略常常能消掉坏的极值」。

**落点**：图 45.2 与 §45.5 的 (45.53)–(45.55)（证据梯度）；原文在 p558 明说「evidence 可能是多峰的」；Gibbs (1997) 第 3 章。</span>

<!-- ===== p558 ===== -->

> 页眉自证：`546` / `45 — Gaussian Processes`（书页 546 = PDF 558 − 12）。本页含 (45.51)–(45.55)。

这个学习过程等价于**推断神经网络的 hyperparameter**——例如 weight decay 的 hyperparameter。它是一个复杂度控制问题，而这类问题被贝叶斯 Occam's razor 解得很好。

理想情况下，我们想给 hyperparameter 定义一个先验分布并对它们积分，以便做出预测，即我们想求

```math
P(t_{N+1} \mid x_{N+1}, D) = \int P(t_{N+1} \mid x_{N+1}, \theta, D)\, P(\theta \mid D)\, d\theta .
```

（式 (45.51)）但这个积分通常是**不可解的**（intractable）。我们可以走两条路：

1. 用 hyperparameter 的**最可能取值**来近似这个积分：

```math
P(t_{N+1} \mid x_{N+1}, D) \simeq P(t_{N+1} \mid x_{N+1}, D, \theta_{\text{MP}})
```

（式 (45.52)）

2. 或者用 Monte Carlo 方法对 $\theta$ 做**数值**积分（Williams and Rasmussen, 1996; Neal, 1997b）。

只要 $\theta$ 后验概率的梯度可以被算出，上述任一路子都能以最高效率实现。

#### Gradient（梯度）

$\theta$ 的后验概率是

```math
P(\theta \mid D) \propto P(t_N \mid X_N, \theta)\, P(\theta) .
```

（式 (45.53)）第一项（即 hyperparameter 的 evidence）的对数是

```math
\ln P(t_N \mid X_N, \theta) = -\frac{1}{2} \ln \det C_N - \frac{1}{2} t_N^{\top} C_N^{-1} t_N - \frac{N}{2} \ln 2\pi ,
```

（式 (45.54)）而它关于某个 hyperparameter $\theta$ 的导数是

```math
\frac{\partial}{\partial \theta} \ln P(t_N \mid X_N, \theta) = -\frac{1}{2}\text{Trace}\left( C_N^{-1} \frac{\partial C_N}{\partial \theta} \right) + \frac{1}{2} t_N^{\top} C_N^{-1} \frac{\partial C_N}{\partial \theta} C_N^{-1} t_N .
```

（式 (45.55)）

#### Comments（评论）

假定「求先验的导数」是件直截了当的事，我们现在就可以去搜 $\theta_{\text{MP}}$ 了。不过有两个问题需要留意。

第一，如图 45.2 所示，evidence 可能**是多峰的**。合适的先验与合理的优化策略常常能消除差的极值点。第二，也或许是最重要的：要算对数 likelihood 的梯度，就需要算 $C_N^{-1}$。任何**精确**求逆方法（例如 Cholesky 分解、LU 分解或 Gauss–Jordan 消元）都带一个 $O(N^{3})$ 量级的计算代价，因此对较大的训练数据集，计算梯度的开销会变得很费时。用近似方法实现预测（式 (45.42) 与 (45.43)）与梯度计算（式 (45.55)）是一个活跃的研究领域。基于 Skilling (1993) 想法的一条途径，用迭代法近似 $C^{-1}t$ 与 $\text{Trace}\,C^{-1}$，代价为 $O(N^{2})$（Gibbs and MacKay, 1996; Gibbs, 1997）。这个话题的更多参考文献列在本章末尾。

<span style="color:#1e8449;">**[译注]** (45.54)(45.55) 这两行是整章「怎么真正用起来」的收口：evidence 的梯度里那两项各有物理名字，而且它们的和恰好等于有效参数个数。

**两项的含义**：第一项 $-\frac{1}{2}\text{Trace}\!\left(C_N^{-1}\partial C_N/\partial\theta\right)$ 是**复杂度惩罚**（对应 (44.8) 的 $Z_M$ 那部分，Occam factor）；第二项 $+\frac{1}{2}t_N^{\top}C_N^{-1}(\partial C_N/\partial\theta)C_N^{-1}t_N$ 是**数据拟合**（对应残差）。记 $\gamma \equiv \text{Trace}(I - C_N^{-1}Q)$（$Q$ 为无噪声核矩阵）为有效参数个数，则最优 $\theta$ 满足 $\partial \ln P/\partial\ln\theta = \gamma/2 - (\text{惩罚})/2 = 0$。

**数值复算**（$N=5$、$\theta_1=2$、$r=1.5$、$\theta_3=0.1$ 为噪声方差，$d C/d\theta_3 = I$）：解析梯度 $= 48.2638540721$，中心差分（$h=10^{-6}$）$= 48.2638540706$，差 $1.41\times 10^{-9}$。

**消失测试**：只保留拟合项、扔掉 $\text{Trace}$ 项，梯度永远为正，$\theta_3$ 会被推到 0——模型变成强制插值，$C$ 近似奇异，同时在数据稀疏处误差棒塌成 0（过度自信）。这正是「不做 Occam 惩罚」的可观测症状。

**方向感**：精确梯度一次要 $O(N^{3})$（求逆）+ $O(N^{2})$（矩阵乘）；$N=1000$ 时求逆约 $10^{9}$ 次浮点运算，单核约 1 秒，而优化通常要跑上百步——这就是原文说「$N$ 超过约 1000 就吃不消」的来源。迭代法把它降到 $O(N^{2})$ 每步。

**落点**：(45.54)(45.55)；§28.3 的 Occam factor 与 $\gamma$ 的同一性；Gibbs (1997) 的 §2.4 给了 $O(N^{2})$ 版本。</span>

<!-- ===== p559 ===== -->

> 页眉自证：`45.6: Classification` / 页码 `547`（书页 547 = PDF 559 − 12）。本页含 (45.56)，第 38 行起 §45.7。

## 45.6 分类 · Classification（书 p.547）

一旦我们识别出一个可以被合理地赋予 Gaussian process 先验的变量，就可以把 Gaussian process 整合进分类建模。

在二值分类问题中，我们可以定义一个量 $a_n \equiv a(x^{(n)})$，使得「类别为 1 而不是 0」的概率是

```math
P(t_n = 1 \mid a_n) = \frac{1}{1 + e^{-a_n}} .
```

（式 (45.56)）$a$ 的大正值对应接近 1 的概率；大负值对应的概率则接近零。在分类问题里，我们通常希望概率 $P(t_n{=}1)$ 是 $x$ 的**光滑变化**函数。我们可以通过把 $a(x)$ 定义为具有 Gaussian process 先验来体现这个先验信念。

#### Implementation（实现）

在分类模型里做推断、并把 Gaussian process 模型适应到数据上，不像在回归问题里那么容易，因为 likelihood 函数 (45.56) 不是 $a_n$ 的 Gaussian 函数。所以给定若干观测 $t$ 时 $a$ 的后验分布不是 Gaussian，而归一化常数 $P(t_N \mid X_N)$ 也**写不出解析式**。Barber and Williams (1997) 用 Laplace 近似（第 27 章）实现了基于 Gaussian process 先验的分类器。Neal (1997b) 实现了 Gaussian process 分类器的 Monte Carlo 方案。Gibbs and MacKay (2000) 实现了另一个「又便宜又管用」的方案，基于 Jaakkola and Jordan 的方法（§33.8）。在这个**变分**（variational）Gaussian process 分类器里，我们得到 $a$ 上未归一化后验密度 $P(t_N \mid a)P(a)$ 的可处理（tractable）上下界。这些界由一个变分参数族参数化，该参数族被调整以获得尽可能紧的拟合。用优化后这些界的归一化版本，我们随后算出预测分布的近似。

多类分类问题也可以用 Monte Carlo 方法（Neal, 1997b）与变分方法（Gibbs, 1997）解决。

## 45.7 讨论 · Discussion（书 p.547 末）

Gaussian process 实现与使用起来都相当简单。由于模型里需要**手工确定**的参数极少（一般只有 hyperparameter 上的先验），Gaussian process 是「无法对每个问题做细致调参」的自动化任务上的有用工具。我们似乎并没有为了这份简单性而牺牲任何性能。

构造具有特定期望性质的 Gaussian process 很容易；例如我们可以直截了当地做一个 automatic relevance determination 模型。

Gaussian process 一个明显的麻烦是与**求 $N\times N$ 矩阵的逆**相关的计算代价。当数据点数 $N$ 大于约 $1000$ 时，直接求逆方法的代价变得不可承受。

**我们是不是把孩子和洗澡水一起倒掉了？** 按 1987 年的宣传，神经网络本该是能在数据中发现特征与模式的智能模型。相比之下 Gaussian process

<span style="color:#1e8449;">**[译注]** 把分类塞进 GP 的代价只有一处：**likelihood 不再是 $a$ 的 Gaussian**，而这一处代价会连锁掉三样东西。

**第一，后验非 Gaussian**：由 (45.56)，$P(a \mid t) \propto \prod_n \sigma(a_n)^{t_n}(1-\sigma(a_n))^{1-t_n} \cdot \mathcal{N}(a; 0, C)$，右端是关于 $a$ 的 logistic 因子乘 Gaussian——没有共轭性。

**第二，归一化常数不可解析**：$P(t_N\mid X_N) = \int P(t_N\mid a)\mathcal{N}(a;0,C)da$ 是一维 logistic 的乘积积分，没有闭式。于是「用 evidence 自动选核超参数」这条最省事的路线断了，必须改用 Laplace 或变分下界。

**第三，预测不再是一步矩阵乘**：(45.42) 的 $\hat t_{N+1} = k^{\top}C_N^{-1}t_N$ 依赖共轭性；分类时只能对 $a_{N+1}$ 的近似后验做积分。

**量的方向感**：回归是一次 $O(N^{3})$ 求逆加若干 $O(N^{2})$ 乘；分类要在此基础上跑牛顿迭代（Laplace）或优化变分参数，外层再套超参数优化——常数因子大一到两个数量级。

**消失测试**：硬把 (45.42) 直接套到二值标签上（即把 $t\in\{0,1\}$ 当实数做 GP 回归），你会得到一个可以给出 $-0.3$ 或 $1.4$ 的「概率」，且误差棒在类别边界处毫无意义。

**落点**：(45.56)；§27（Laplace 近似，书 p.341-352）；§33.8（Jaakkola–Jordan 变分界，书 p.422-424）；Rasmussen & Williams (2006) §3.3-3.5。</span>

<!-- ===== p560 ===== -->

> 页眉自证：`548` / `45 — Gaussian Processes`（书页 548 = PDF 560 − 12）。本页是本章末页（Discussion 收尾 + Further reading）。

……相比之下只是**平滑装置**（smoothing devices）。Gaussian process 怎么可能取代神经网络？是神经网络被过度吹捧了，还是我们低估了平滑方法的力量？

我认为这两个说法**都成立**。Gaussian process 的成功表明：许多真实世界的数据建模问题，用合理的平滑方法就能解决得相当好。而最有意思的那些问题——例如特征发现（feature discovery）这个任务——并不是 Gaussian process 会解决的。但也许 multilayer perceptron 也解决不了它们。也许需要一次重新出发，从一个不同于「监督式前馈映射」的范式去接近机器学习问题。

## Further reading（延伸阅读）

Gaussian process 用于回归的研究远不是新东西。天文学家 T. N. Thiele 在 1880 年就已经用 Gaussian process 做时间序列分析了（Lauritzen, 1981）。1940 年代，Wiener–Kolmogorov 预测理论被提出来，用于预测军事目标的轨迹（Wiener, 1948）。在地统计学领域，Matheron (1963) 提出了一个用最优线性估计量做回归的框架，并以南非矿业工程师 D. G. Krige 之名把它叫做 'kriging'。这个框架与 Gaussian process 回归路子**完全相同**。kriging 在过去三十年里得到了大量发展（综述见 Cressie (1993)），其中包括若干贝叶斯处理（Omre, 1987; Kitanidis, 1986）。不过地统计学对 Gaussian process 模型的处理主要集中于**低维**问题，而且基本上忽略了该模型的任何概率解释。Kalman filter 被广泛用于实现平稳一维 Gaussian process 的推断，也是语音与音乐建模的流行模型（Bar-Shalom and Fortmann, 1988）。generalized radial basis function（Poggio and Girosi, 1989）、ARMA 模型（Wahba, 1990）以及 variable metric kernel 方法（Lowe, 1995）都与 Gaussian process 密切相关。另见 O'Hagan (1978)。

用 Gaussian process 取代监督式神经网络这个想法，最早由 Williams and Rasmussen (1996) 与 Neal (1997b) 探索。Rasmussen (1996) 做过 Gaussian process 与神经网络、MARS 等其他方法的细致比较。降低 Gaussian process 数据建模复杂度的方法仍是一个活跃的研究领域（Poggio and Girosi, 1990; Luo and Wahba, 1997; Tresp, 2000; Williams and Seeger, 2001; Smola and Bartlett, 2001; Rasmussen, 2002; Seeger et al., 2003; Opper and Winther, 2000）。

对 Gaussian process 更长的综述见（MacKay, 1998b）。关于「用分层贝叶斯模型做带复杂度控制的回归」的综述论文是（MacKay, 1992a）。

Gaussian process 与 support vector learning machine（Scholkopf et al., 1995; Vapnik, 1995）有很多共同点。两者都是**基于核的**预测器，而「核」不过是协方差函数的另一个名字。利用这一联系的 support vector 的贝叶斯版本可见（Chu et al., 2001; Chu et al., 2002; Chu et al., 2003b; Chu et al., 2003a）。

<span style="color:#1e8449;">**[译注]** 末页这两段其实是全章的判决书，而判决的关键在一个可量化的对比：**平滑能解决什么、不能解决什么**。

**能解决的**：GP 的表达力由核刻画，而核只是「两个点之间协方差」的一个二元函数。它无法自动创造新特征——若数据里的结构在输入坐标下不可线性读出（例如两团数据按某个非线性函数纠缠），任何平稳核都只能给出「在这两团之间平滑过渡」的预测。

**量的方向感**：GP 的复杂度由 $N$（数据量）支配，神经网络的复杂度由 $W$（参数个数）支配。前者是 $O(N^{3})$ 且**不随问题难度增加**，后者是可随数据规模扩展的层次表示。$N=10^{4}$ 时 GP 的直接法需 $10^{12}$ 次运算（约 20 分钟单核），而一个 $10^{6}$ 参数的 MLP 一次前向只要 $10^{6}$ 次——差六个数量级，这就是 2003 年之后深度学习反超的直接原因。

**消失测试**：把「特征发现」换成「平滑插值」这类任务（语音波形、地统计），GP 不仅不劣，还更省心——无需调网络结构、误差棒自动给出、超参数少（一般 2–4 个）。反过来，在 ImageNet 这类需要层次特征的场合，GP 的核必须先被人为设计出来，等于把特征工程从模型里挪到了核函数里。

**落点**：§45.7 的收尾断言；Rasmussen & Williams (2006) §1.2 对同一取舍的讨论；本页 Further reading 里 Williams and Seeger (2001) 的 $O(NM^{2})$ 近似是把 $N$ 这一侧的成本压下去的第一条路。</span>
---

## §C 本块结构自证（逐页页眉实抽，未预设章节归属）

| PDF 页 | 书页 | 页眉 / 页脚实抽 | 章节归属 |
|---|---|---|---|
| 541 | 529 | `44.3: Neural network learning as inference` / `529` | §44.2 收尾 + §44.3 起 |
| 542 | 530 | `530` / `44 — Supervised Learning in Multilayer Networks` | §44.3 续 + §44.4 起 |
| 543 | 531 | `44.4: Benefits of the Bayesian approach …` / `531` | §44.4 续 |
| 544 | 532 | `532` / `44 — …` | §44.4 末 + §44.5 起 |
| 545 | 533 | `44.5: Exercises` / `533` | §44.5（练习 44.1 全篇） |
| 546 | 534 | 页脚仅 `534`，标题 `About Chapter 45` | 第 45 章章前导言 |
| 547 | 535 | 章题 `45 Gaussian Processes` / `535` | 第 45 章起（(45.1)） |
| 548 | 536 | `536` / `45 — Gaussian Processes` | 章引言续 + §45.1 起 |
| 549 | 537 | `45.1: Standard methods for nonlinear regression` / `537` | §45.1 续 |
| 550 | 538 | `538` / `45 — …` | §45.1 续（(45.9)–(45.12)） |
| 551 | 539 | `45.1: Standard methods …` / `539` | §45.1 末（(45.13)–(45.16)） |
| 552 | 540 | `540` / `45 — …` | §45.2 起 |
| 553 | 541 | `45.2: From parametric models to Gaussian processes` / `541` | §45.2 续 |
| 554 | 542 | `542` / `45 — …` | 图 45.1 + §45.3 起 |
| 555 | 543 | `45.4: Examples of covariance functions` / `543` | §45.3 续（(45.35)–(45.43)） |
| 556 | 544 | `544` / `45 — …` | §45.4 |
| 557 | 545 | `45.5: Adaptation of Gaussian process models` / `545` | 图 45.2 + §45.4 末 + §45.5 起 |
| 558 | 546 | `546` / `45 — …` | §45.5（(45.51)–(45.55)） |
| 559 | 547 | `45.6: Classification` / `547` | §45.6 + §45.7 起 |
| 560 | 548 | `548` / `45 — …` | §45.7 末 + Further reading（第 45 章完） |

**结论**：本块 = 第 44 章的**最后四页**（书 529-533，含 weight decay、§44.3 概率解释、§44.4 贝叶斯好处、§44.5 练习 44.1）+ 第 45 章**导言页一页 + 全章正文十四页**（书 534-548，§45.1–§45.7 + Further reading）。第 45 章在本块内**完整开始并结束**，下一块（PDF 561 起）应是第 46 章。此结论**不是预设的**，而是上表 20 行页眉逐页抽出的结果。

---

## §D 降级结构表

本块五张图全部是位图/曲线图，没有整页矩阵图。逐条列如下。

### D.1 可复原（已降级为「它演示什么」，并附可复算的部分）

| 图 | 书页 | 可复原的部分 | 依据 |
|---|---|---|---|
| Figure 44.5 | 531 | 五个面板的语义（(a)-(c) 复杂度递增的 RBF 插值；(d) training/test error 对控制参数；(e) log evidence 对同一横轴）；evidence 极大点落在 (b) 这一条**结构约束** | 由 (44.4)–(44.8) 与正文「使 evidence 最大的 $\alpha$ 显示在 44.5b」直接推出；training error 单调降、test error 呈 U 形、evidence 单峰三条是硬不变量 |
| Figure 44.6 | 531 | 误差棒的**解析形式** $\sigma^{2}(x^{*}) = 1/\beta + g^{\top}A^{-1}g$ 与「数据稀疏处变宽、数据点上收敛到噪声底」这一定性特征 | $(44.5)$–$(44.8)$ 的 Gaussian 模型给出闭式；噪声项 $1/\beta$ 解释为何数据点上误差棒不为零 |
| Figure 44.7 | 533 | 两轴语义（横轴 rejection rate $r$、纵轴 error rate $e = e^{+}+e^{-}$）；「AUC 隐含 $1{:}1$ 代价比」这一判定 | 正文与练习 44.1 的题干给出轴定义；代价比反例已在译注中给出具体数字（$(0.20,0)$ vs $(0,0.005)$，$C_{-}/C_{+}=1000$ 时排序翻盘） |
| Figure 45.1 | 542 | **四个协方差函数完整复原**：(a) $2e^{-(x-x')^{2}/(2\cdot1.5^{2})}$；(b) $2e^{-(x-x')^{2}/(2\cdot0.35^{2})}$；(c) $2e^{-\sin^{2}(\pi(x-x')/3.0)/(2\cdot0.5^{2})}$；(d) $2e^{-(x-x')^{2}/(2\cdot1.5^{2})}+xx'$；四面板横轴刻度 $[-3,5]$ 步长 2、纵轴三类刻度集合 | PDF 文本层把四个核的公式作为文字印在每幅图下方，可直接读出；轴刻度亦在文本层 |
| Figure 45.2 | 545 | 两个局部极大值坐标：$\theta_3$ 与 $r_1$ 轴的刻度集合均为 $\{0.5,1,1.5,2,2.5,3,3.5,4\}$；面板 a、b 的横轴 $[-3,7]$ 步长 2、纵轴 $[0,6]$ 步长 2 | 图注明确写出 (a) $r_1=0.95,\theta_3=0.0$、(b) $r_1=3.5,\theta_3=3.0$；刻度在文本层 |

### D.2 不可复原（只保留「它演示什么」，不补 figure 号、不猜测像素）

| 图 | 书页 | 不可复原的部分 | 说明 |
|---|---|---|---|
| Figure 44.5（a-c） | 531 | 插值曲线的逐点像素、基函数中心 $\{c_h\}$ 的取值、散点坐标 | 原图为位图，未标注任何数据点数值 |
| Figure 44.5（d） | 531 | 两条曲线的实际坐标与交叉位置 | 只有「先降后升」的定性形状可推，具体极值位置不可得 |
| Figure 44.6 | 531 | 误差棒端点数值、实线曲线坐标 | 位图，无坐标数字 |
| Figure 44.7 | 533 | 曲线形状与曲线下面积的具体数值 | 位图，无刻度数字；AUC 只能定性讨论 |
| Figure 45.1 | 542 | 每个面板的两条采样曲线（共八条函数） | GP 采样曲线，无解析表达式，不可复原 |
| Figure 45.2（a,b） | 545 | 五个数据点坐标、拟合曲线与 $1\sigma$ 带的具体端点 | 位图；数据点未标数值 |
| Figure 45.2（c） | 545 | 等高线的层数与每层高度值 | 原文只给「多峰 + 两个叉号」，未标数值 |

---

## §E 原文自身的问题（本块累计 3 条，全书累计 39 条）

1. **† 书 p.532-533（PDF 544-545）**：练习 44.1 把 $e^{+}$、$e^{-}$ 称作 false positive / false negative **rate**，但三张表里的数字是**联合**百分比 $P(t,y)$（每表合计 100），不是条件概率 $P(y{=}1\mid t{=}0)$。两套口径差一个因子 $1/P(t{=}0) = 1/0.9 = 1.1111$：分类器 B 的 $e^{+}$ 按条件口径是 $0.1111$ 而非 $0.1$，分类器 D 的 $6\%$ 实为 $6.67\%$。原文内部自洽（全篇统一用联合口径），故非计算错误，但「rate」一词易致误读。已在正文该处标 † 并给出换算。

2. **† 书 p.545（PDF 557）**：图 45.2 图注说「the simple covariance function (45.47), with one hyperparameter $\theta_3$ controlling the noise variance」，但 (45.47) 的 hyperparameter 是 $(\theta_1,\theta_2,\{r_i\})$，(45.47) 里**不存在** $\theta_3$；$\theta_3$ 出自 (45.44)(45.45) 的噪声模型 $N(x;\theta)$。图注把「核的 hyperparameter」与「噪声的 hyperparameter」并称而共用一个 $\theta$ 符号。已在正文该处标 † 并把两式拆开说明。

3. **† 书 p.543（PDF 555）**：$(45.37)$–$(45.40)$ 用**同一个字母 $m$** 同时表示标量 $m = (\kappa - k^{\top}C_N^{-1}k)^{-1}$ 与向量 $\mathbf{m} = -m\,C_N^{-1}k$，导致 $(45.40)$ 里的 $\frac{1}{m}$ 究竟是 $m$ 还是 $1/m$ 从排版上无法判定。**定案：分母是标量 $m$ 本身**，依据是分块逆标准公式 $M = C_N^{-1} + \frac{1}{s}(C_N^{-1}k)(C_N^{-1}k)^{\top}$（$s = 1/m$），且数值复算（V3）与 `numpy` 暴力求逆逐元素差 $5.86\times10^{-14}$。译文用 $m$（标量）与 $\mathbf{m}$（向量）区分。

---

## §F 本块的可复算验证清单（全部实跑过，脚本在 `C:/Users/27063/AppData/Local/Temp/`）

| 编号 | 验证对象 | 脚本 | 实测输出 |
|---|---|---|---|
| V1 | $(45.28)\to(45.29)$ 的 RBF 卷积常数 $\sqrt{\pi r^{2}}$ | `mk24_verify2.py` §V1 | $S=1,r=1.5,x_1=0.3,x_2=2.1$：`quad` 数值 $1.8548986362$，闭式 $1.8548986362$，差 $2.22\times10^{-16}$ |
| V2 | $(45.15)$ 的系数是 $h^{2p}$ 而非 $2h^{p}$ | 解析 + 手算 | $w_1=1,p=2$：左端 $\int_0^{2\pi}(-\cos x)^{2}dx = \pi$，右端 $\pi\cdot 1^{4}\cdot 1 = \pi$ |
| V3 | $(45.37)$–$(45.40)$ 分块逆正确性 | `mk24_verify2.py` §V2 | 与 `np.linalg.inv(C_{N+1})` 的最大逐元素差 $= 5.86\times10^{-14}$ |
| V4 | $(45.38)$ 与 $(45.43)$ 是同一个量 | `mk24_verify2.py` §V2 | $1/m = 0.1493459787$，与 $\sigma^{2}_{\hat t_{N+1}} = 0.1493459787$ 逐位相同 |
| V5 | $(45.42)$ 预测均值 | `mk24_verify2.py` §V2 | 分块公式 $= 0.888588993517$，Schur 暴力 $= 0.888588993517$ |
| V6 | $(45.55)$ evidence 梯度 | `mk24_verify2.py` §V3 | 解析 $48.2638540721$，中心差分 $\theta_3\pm10^{-6}$ 得 $48.2638540706$，差 $1.41\times10^{-9}$ |
| V7 | $(45.24)$ 的「$Q$ 不满秩但 $C$ 满秩」 | `mk24_verify2.py` §V4 | $H=3,N=5$：$\text{rank}(Q)=3$、$\text{rank}(C)=5$；$\text{eig}(Q)=(-0.000000, 0.000000, 0.203458, 2.009780, 8.473330)$ |
| V8 | 练习 44.1 的五分类器互信息（判 error rate 与 ROC 的死刑） | `mk24_mi2.py` | $I$：A $=0$、B $=0.268996$、C $=0.250309$、D $=0.275008$、E $=0.250309$；排序 D > B > C = E > A；$I(E)-I(C) = 0.000000000$；$I(D)-I(B) = 0.006012$ |

**V8 的判定意义**（本块最有价值的一次复算）：常识排序 $B > C > A$，error rate 排序 $A = B > C$（完全反向）；$(e^{+},e^{-},r)$ 给 D 与 E 相同分数 $(6\%,0\%,11\%)$；而 $I(T;Y)$ 同时做到三件事——给 A 精确的 0 分、把 D 排在 B 之上、把 E 与 C 判为**精确相等**（因为 E 是「掷硬币造出的 C」，随机化不改变互信息，数据处理不等式取等号）。

---

> **本块（PDF p541-560 = 书 p.529-548）到此结束。** 第 44 章在本块第 5 页结束（书 533），第 45 章在本块最后一页结束（书 548）。下一块应从书 p.549（PDF 561）续起，即第 46 章。
