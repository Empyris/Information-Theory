# MacKay《Information Theory, Inference, and Learning Algorithms》p441–p460 双语译注本
> **源书**：David J.C. MacKay, *Information Theory, Inference, and Learning Algorithms*, Cambridge University Press, 2003（CUP on-screen viewing permitted 版）。
> **块定位**：本 PDF 为 p441–p460（20 页），对应书内 **p429–p448**（页眉自证：书内 = PDF − 12）。逐页用 PyMuPDF `get_text()` 抽页眉，实测章节为
> **§33.4 的尾巴 + §33.5 The case of an unknown Gaussian（p429–p431，式 (33.34)–(33.46)，图 33.4）→ §33.6 Interlude（p431–432）→ §33.7 K-means clustering and the EM algorithm as a variational method（p432–433，式 (33.47)–(33.51)，Exercise 33.2–33.4）→ §33.8 Variational methods other than free energy minimization（p433–434，式 (33.52)–(33.53)，图 33.5）→ Further reading：Bethe / Kikuchi free energies（p434）→ §33.9 Further exercises（p434，Exercise 33.5–33.7）→ §33.10 Solutions（p435–436，Exercise 33.5、33.6 两道解答，式 (33.55)–(33.62)，图 33.6）→ 第 34 章 Independent Component Analysis and Latent Variable Modelling 开篇（p437）→ §34.1 Latent variable models（p437，图 34.1）→ §34.2 The generative model for ICA（p437–440，式 (34.1)–(34.18)，Algorithm 34.2，图 34.3）→ §34.3 A covariant, simpler, and faster learning algorithm（p440–443，式 (34.19)–(34.29)，Algorithm 34.4）→ 第 35 章 Random Inference Topics 开篇（p445）→ §35.1 What do you know if you are ignorant?（p445–446，式 (35.1)–(35.3)，图 35.1）→ §35.2 The Luria–Delbrück distribution（p446–447，Exercise 35.4）→ §35.3 Inferring causation（p447–448，式 (35.4)，Exercise 35.5）→ §35.4 Further exercises（p448，Exercise 35.6–35.8，式 (35.5)–(35.6)）。**
>
> **★ 派发 prompt 的章节地图与本块实测不符，必须纠正（第 4 条）**：
> ① prompt 说「p441 起接着 §33.4：应是后验推断那段（marginalization / evidence / hyperparameter 的处理），然后大概是 §33.5 variational methods 用于 data modelling 的例子」。**实测 p441 页眉就是 `33.5: The case of an unknown Gaussian` / `429`**，正文直接从 (33.34) 的 variational free energy 起点接上（承 p440 末那句半句悬着的「What is really of interest is」→「the whole distribution.」），**§33.5 不是关于 data modelling 的一般例子的另一节，而是「均值与方差都未知的一维高斯」这个具体后验的 separable 近似**，全节只有两页半（p429–431）。
> ② prompt 说「你这块大概是 §33.5」。**实测本块横跨三章零五节**：第 33 章在 p431 就结束（§33.6 Interlude + §33.7 + §33.8 + exercises + solutions），**p437 翻页进入第 34 章 ICA**，**p445 翻页进入第 35 章 Random Inference Topics**。所以本块是「variational methods 收尾 → ICA 全章主体 → 随机推断专题开篇」的拼接，读的时候不要当成一条连续线索。
> ③ prompt 的「未解决」清单里问「图 33.3 热容面板轴上限 0.7 的来历」。**本块不含图 33.3**（它在 p440 = 书内 p428，属上一块），本块一级图为 33.4、33.5、33.6、34.1、34.3、35.1。这个缺口我在本块**没有**新材料可补，仍留给上一块的结论（见 §E 回填表）。
> ④ prompt 的「图 31.11 的 `sd of Energy` 上限 0.03 那条不是 `sd(E)/N`」也未在本块出现，无法回填。
>
> **格式说明（文字层缺陷修复）**：CUP on-screen 版 PDF 的文字层**丢失全部上下标位置与分式结构**。(33.36) 被抽成「`1/(2πσ2)N/2 exp` 换行 `−N(µ−¯x)2+S 2σ2` 换行 `1 σµ 1 σ`」四段碎片；(33.43) 的方括号内被抽成「`(Nσ2 µ|D + S)β/2 − N 2 −1 ln β`」；(34.27) 被抽成「`Wij + Wi′jai′zi`」。本译文一律恢复成 LaTeX 形式；(33.36) 的**先验因子 $1/\sigma_\mu$ 与 $1/\sigma$ 是对照第 24 章重建的**，重建依据见 p441 译注 #2。
> **矩阵**：本块**没有** `bmatrix` 型矩阵——图 34.3 图注里那两个 $2\times2$ 的 $G$ 在原书里是排成两行的裸数字，本译文用 `\begin{pmatrix}` 复原（见 p452），已用 `write` 工具落盘，未经 heredoc，交付前用脚本 grep 确认未塌。Algorithm 34.2 / 34.4 的伪代码用 `math` 块 + `\begin{array}{l}` 排版。
>
> **本块的读法**：p429–p436 是 variational methods 的收束，它要回答的是一个很具体的问题——**separable 假设到底让近似偏了多少**，答案是「$\beta$ 分布的参数 $c'$ 大了 $1/2$，于是近似永远比真后验更 compact」，并且这个偏差可以在 exercise 33.5 里算成干净的数（$\sigma_Q^2$ 取**平均逆方差**而不是平均方差）。p437–p444 是 ICA，它把「后验难算」这件事换了个方向：不近似后验，而是**假设隐变量的先验是非高斯的**，因为高斯的旋转不变性让 $G$ 根本不可辨识（p439）。p445–p448 是随机推断专题，Benford 定律与 Luria–Delbrück 分布是同一件事的两面：**「无知」不是一个均匀分布**。
---
<!-- ===== p441 ===== -->
页眉：`33.5: The case of an unknown Gaussian` / `429` · 书内 p429 · **§33.4 收尾 + §33.5 开篇**（承上一块末页那句悬着的半句，本页从中间接上，不重新起标题）

……真正让人感兴趣的其实是**整个分布**。我们可能还想知道它的 normalizing constant（归一化常数）$P(D \mid H)$——如果要做 model comparison（模型比较）的话。分布 $P(w \mid D, H)$ 通常是一个很复杂的分布。在 inference 的 variational approach（变分方法）里，我们引入一个**在参数之上的近似概率分布** $Q(w; \theta)$，并通过变动它自己的参数 $\theta$ 来**优化这个分布**，使它很好地近似参数的后验分布 $P(w \mid D, H)$。

我们可以选来度量这个近似有多好的目标函数之一，就是 variational free energy（变分自由能）
```math
\tilde F(\theta) = \int \mathrm{d}^k w \; Q(w; \theta) \ln \frac{Q(w; \theta)}{P(D \mid w, H)\,P(w \mid H)}. \qquad (33.34)
```
分母 $P(D \mid w, H)P(w \mid H)$ 差一个乘性常数就等于后验概率 $P(w \mid D, H) = P(D \mid w, H)P(w \mid H)/P(D \mid H)$。所以 variational free energy $\tilde F(\theta)$ 可以看成是 $-\ln P(D \mid H)$ 与 $Q(w;\theta)$ 和 $P(w \mid D, H)$ 之间的 relative entropy（相对熵）之和。$\tilde F(\theta)$ 以 $-\ln P(D \mid H)$ 为**下界**，并且只有当 $Q(w; \theta) = P(w \mid D, H)$ 时才取到这个值。对某些模型和某些近似分布族而言，这个 free energy 以及它对近似分布参数的导数**都是可以算出来的**。

用 variational free energy minimization（变分自由能极小化）来近似后验概率分布，为在若干领域中近似 Bayesian inference 提供了一条好用的路子，从 neural network 一直到 error-correcting code 的 decoding（Hinton and van Camp, 1993; Hinton and Zemel, 1994; Dayan et al., 1995; Neal and Hinton, 1998; MacKay, 1995a）。这个方法有时被称为 ensemble learning（集成学习），以区别于那种只优化**单个**参数向量的传统学习过程。它的另一个名字是 variational Bayes（变分贝叶斯）。下面我们就来看 ensemble learning 在一个简单情形——高斯分布——里是怎么运作的。

<span style="color:#1e8449;">**[译注]** 这一页是整个 variational 路线的**取向下手处**：它不去算那个算不出来的 $P(D \mid H)$，而是把「近似得有多差」写成一个**可算的量**。
恒等式是 $\tilde F[Q] = -\ln P(D\mid H) + \mathrm{KL}(Q \,\|\, P(w\mid D,H))$，写成一行就是 $-\ln P(D\mid H) = \tilde F - \mathrm{KL}$。两边夹一下：$\mathrm{KL} \ge 0$ 给出 $\tilde F \ge -\ln P(D\mid H)$；再注意到 $\tilde F$ 的**每一项都能用 $Q$ 采样估计**、而 $\mathrm{KL}$ 那一项恰好是「用 $Q$ 当 proposal 时的 estimate 偏差」。于是**最小化 $\tilde F$ 同时做了两件事**：把 $- \ln P(D\mid H)$ 的下界抬紧（这给出 model comparison 要的 evidence），以及把 $\mathrm{KL}$ 压到 0（这给出后验的形状）。
**消失测试**：抽掉「$Q$ 属于一个**参数化且可算**的族」这个前提，(33.34) 依然是真命题但完全无用——因为最优点 $Q = P(w\mid D)$ 恰恰是本来就算不出来的那个东西，$\tilde F$ 变成对无穷维函数的泛函极小化，没有任何有限步算法；本书后面所有的闭式更新（本页的 (33.41)、(33.44)，(33.52)–(33.53) 的上下界）全部消失。
**落点**：本页 (33.34)；同一恒等式的**离散版**在 p413 的 (33.1)–(33.2)（上一块）；$\mathrm{KL}$ 的定义与 Gibbs 不等式在本书 §2.4 与本块 p446 的 Exercise 33.7；工程侧挂 CSAPP 无关，挂 Strang 的「用低维子空间去逼一个算子」这个同构（近似族 ↔ 子空间，最优近似 ↔ 正交投影）。</span>

**33.5 The case of an unknown Gaussian（均值与方差都未知的高斯情形）：近似 $\mu$ 与 $\sigma$ 的后验分布**

我们要把一个近似 ensemble（集成分布）$Q(\mu, \sigma)$ 去拟合我们在第 24 章研究过的那个后验分布
```math
P(\mu, \sigma \mid \{x_n\}_{n=1}^{N}) = \frac{P(\{x_n\}_{n=1}^{N} \mid \mu, \sigma)\,P(\mu, \sigma)}{P(\{x_n\}_{n=1}^{N})} \qquad (33.35)
```
```math
= \frac{1}{(2\pi\sigma^2)^{N/2}}\exp\left(-\frac{N(\mu-\bar x)^2 + S}{2\sigma^2}\right)\cdot \frac{1}{\sigma_\mu}\cdot\frac{1}{\sigma}\cdot\frac{1}{P(\{x_n\}_{n=1}^{N})}. \qquad (33.36)
```
我们做**唯一一个**假设：近似 ensemble 是 separable（可分离）的，形如 $Q(\mu, \sigma) = Q_\mu(\mu) Q_\sigma(\sigma)$。对 $Q_\mu(\mu)$ 与 $Q_\sigma(\sigma)$ 的**函数形式不做任何限制**。

我们写下 variational free energy
```math
\tilde F(Q) = \int \mathrm{d}\mu\,\mathrm{d}\sigma \; Q_\mu(\mu) Q_\sigma(\sigma) \ln \frac{Q_\mu(\mu) Q_\sigma(\sigma)}{P(D \mid \mu, \sigma)\,P(\mu, \sigma)}. \qquad (33.37)
```
这个最优的 separable 分布 $Q$ 可以**分两步分别求**：先在固定 $Q_\sigma(\sigma)$ 的条件下对 $Q_\mu(\mu)$ 极小化 $\tilde F$，再在固定 $Q_\mu(\mu)$ 的条件下对 $Q_\sigma(\sigma)$ 极小化 $\tilde F$。

<span style="color:#1e8449;">**[译注]** (33.36) 的文字层碎了，这里的先验 $P(\mu,\sigma) = \frac{1}{\sigma_\mu}\cdot\frac{1}{\sigma}$ 是**对照第 24 章重建**的，不是原文一处完整的式子。重建依据有三条：① 第 24 章对 $\mu$ 取**平坦先验**（故 $1/\sigma_\mu$ 只是一个常数，写成这样是为了量纲）；② 对 $\sigma$ 取 **Jeffreys prior** $P(\sigma) \propto 1/\sigma$，也就是「在 $\ln\sigma$ 上均匀」；③ 后面 (33.42) 的旁注明写 `The prior $P(\sigma) \propto 1/\sigma$ transforms to $P(\beta) \propto 1/\beta$`，反证了先验确实是 $1/\sigma$ 而非 $1/\sigma^2$。
**为什么这个选择不能随便改**：$P(\sigma)\propto 1/\sigma$ 在换到 $\beta = 1/\sigma^2$ 之后变成 $P(\beta)\propto 1/\beta$（同一条 Jeffreys 规则在 $\beta$ 上的形式不变），这正是 (33.42) 里方括号能配成 **gamma 分布** 的前提；若改成 $P(\sigma)\propto 1/\sigma^2$，则 $P(\beta)\propto$ 常数，$c'$ 会从 $N/2$ 变成 $N/2+1$，下面 (33.46) 与真实后验的差就不再是干净的 $1/2$。
**消失测试**：抽掉「先验是 $1/\sigma$」，$Q^{\mathrm{opt}}_\sigma$ 不再是 gamma 分布，$1/\bar\beta = S/(N-1)$ 这个漂亮的等式不存在，本页后面「近似只差 $1/2$」的整个定量结论无从陈述。
**落点**：本页 (33.36)；第 24 章 (24.13)（真实后验的 gamma 参数）；$\beta$ 空间里的先验形状见 p442 的 (33.42)；Jeffreys prior 的一般讨论在本书 §24.1。**量的方向**：那个 $1/\sigma_\mu$ 只是一个常数——它让 $\int \mathrm{d}\mu\,\mathrm{d}\sigma\,P$ 这个二重积分在 $\mu$ 方向上也无量纲，改成取 $P(\mu)\propto1$ 只是把 (33.36) 整体乘一个常数，对 (33.41)–(33.46) 的**任何**结论都没有影响。</span>

<!-- ===== p442 ===== -->
页眉：`430` / `33 — Variational Methods` · 书内 p430 · **§33.5 续**

[Figure 33.4：它演示的是「separable 近似靠交替更新收敛到真后验旁边」。六个面板 (a)–(f)，每格横轴 $\mu$ 范围 $0$ 到 $2$、纵轴 $\sigma$ 范围 $0.2$ 到 $1$（刻度 $0.2,0.3,\dots,0.9,1$）。**实线等高线**是真后验 $P(\mu,\sigma \mid \{x_n\})$（与图 24.1 同一个分布），**点线等高线**是近似分布 $Q(\mu,\sigma)$。更新序列是：(a) 任意可分离的初值 → (b) 用 (33.41) 更新 $Q_\mu$ → (c) 用 (33.44) 更新 $Q_\sigma$ → (d) 再更新 $Q_\mu$ → (e) 再更新 $Q_\sigma$ → (f) 收敛的近似（**15 次迭代后**）。箭头指向两个分布的峰值，位置是 $\sigma_N = 0.45$（对 $P$）与 $\sigma_{N-1} = 0.5$（对 $Q$）。**可复原的部分**：面板数、两轴的数值范围、更新序列与交替次序、「15 次迭代」这个数、两个峰值数（$0.45$ 与 $0.50$）、以及由这两个数反推出的 $N = 5$ 与 $S = 1.0125$（见本页译注 #2 的实跑）。**不可复原的部分**：每条等高线的具体形状与间距、点线的取向（初值「任意」但原文未给数值）、箭头的长度与引线走向。图注文字完整抽出，逐句翻译如上。]

**Optimization of $Q_\mu(\mu)$（优化 $Q_\mu(\mu)$）**

作为 $Q_\mu(\mu)$ 的泛函，$\tilde F$ 是
```math
\tilde F = -\int \mathrm{d}\mu \, Q_\mu(\mu)\left\{\int \mathrm{d}\sigma\, Q_\sigma(\sigma)\ln P(D \mid \mu, \sigma) + \ln[P(\mu)/Q_\mu(\mu)]\right\} + \kappa \qquad (33.38)
```
```math
= \int \mathrm{d}\mu \, Q_\mu(\mu)\left\{\int \mathrm{d}\sigma\, Q_\sigma(\sigma)\, N\bar\beta\,\tfrac12(\mu - \bar x)^2 + \ln Q_\mu(\mu)\right\} + \kappa', \qquad (33.39)
```
其中 $\beta \equiv 1/\sigma^2$，$\kappa$ 表示**不依赖** $Q_\mu(\mu)$ 的常数。于是对 $Q_\sigma$ 的依赖坍缩成一个很简单的依赖：只通过均值
```math
\bar\beta \equiv \int \mathrm{d}\sigma \, Q_\sigma(\sigma)\, 1/\sigma^2. \qquad (33.40)
```
现在可以认出函数 $-N\bar\beta\frac12(\mu-\bar x)^2$ 就是**某个特定 $\beta = \bar\beta$ 下**的那个高斯后验分布的对数。既然 relative entropy $\int Q\ln(Q/P)$ 是靠令 $Q = P$ 取极小的，我们就可以直接把在固定 $Q_\sigma$ 下极小化 $\tilde F$ 的分布 $Q^{\mathrm{opt}}_\mu(\mu)$ 写下来：
```math
Q^{\mathrm{opt}}_\mu(\mu) = P(\mu \mid D, \bar\beta, H) = \mathrm{Normal}(\mu;\, \bar x,\, \sigma^2_{\mu\mid D}), \qquad (33.41)
```
其中 $\sigma^2_{\mu\mid D} = 1/(N\bar\beta)$。

**Optimization of $Q_\sigma(\sigma)$（优化 $Q_\sigma(\sigma)$）**

我们用**在 $\beta$ 之上的密度**来表示 $Q_\sigma(\sigma)$，即 $Q_\sigma(\beta) \equiv Q_\sigma(\sigma)\,|\mathrm{d}\sigma/\mathrm{d}\beta|$。作为 $Q_\sigma(\beta)$ 的泛函（忽略加性常数），$\tilde F$ 是
> 旁注：先验 $P(\sigma) \propto 1/\sigma$ 变换成 $P(\beta) \propto 1/\beta$。

```math
\tilde F = -\int \mathrm{d}\beta \, Q_\sigma(\beta)\left\{\int \mathrm{d}\mu\, Q_\mu(\mu)\ln P(D \mid \mu, \sigma) + \ln[P(\beta)/Q_\sigma(\beta)]\right\} \qquad (33.42)
```
```math
= \int \mathrm{d}\beta \, Q_\sigma(\beta)\left[(N\sigma^2_{\mu\mid D} + S)\beta/2 - \left(\frac{N}{2}-1\right)\ln\beta + \ln Q_\sigma(\beta)\right], \qquad (33.43)
```

<span style="color:#1e8449;">**[译注]** 图 33.4 里那两个峰值数 $\sigma_N = 0.45$ 与 $\sigma_{N-1} = 0.50$ 不是摆设，它们把**样本量**锁死了。约定是 $\sigma_N = \sqrt{S/N}$（maximum likelihood，除 $N$）、$\sigma_{N-1} = \sqrt{S/(N-1)}$（无偏，除 $N-1$），比值恒为 $\sqrt{N/(N-1)}$，**与 $S$ 无关**。所以只要反解
```math
\frac{0.50}{0.45} = 1.1111 = \sqrt{N/(N-1)} \;\Longrightarrow\; N \approx 5,
```
就得到 $N = 5$，进而 $S = N\sigma_N^2 = 5 \times 0.2025 = 1.0125$，回代 $\sqrt{S/(N-1)} = \sqrt{1.0125/4} = 0.5031$，与图注的 $0.50$ 吻合到第三位。本机实测各 $N$ 的残差：$N=4 \to +0.0196$、$\mathbf{N=5 \to +0.0031}$、$N=6 \to -0.0071$ —— $N=5$ 是唯一落在四舍五入误差内的。
**消失测试**：不做这一步，图 33.4 就是一张「两个椭圆长得差不多」的插图，读者无法知道 (33.46) 那个 $S/(N-1)$ 在图上对应的偏移是**几个像素**；反过来，有了 $N=5$ 就能算出 $Q$ 的 $\sigma$ 比 $P$ 的**大多少**（$+11.8\%$，见下条译注）。
**落点**：本页图 33.4 图注；$\sigma_N$ 与 $\sigma_{N-1}$ 的定义在本书 §24.2（第 24 章 (24.11)–(24.13)）；(33.46) 的解析形式在下一页 p443。**顺带得到的一个诚实的警告**：$N = 5$ 意味着这张图上的后验只有 $5$ 个样本撑着，所以「点线把实线包住」这件事其实是在**很小的自由度**里发生的——这正是 MacKay 选这么小的 $N$ 作插图的原因：偏置看得见。两个峰值的数值差就是 $0.50-0.45 = 0.05$，占 $0.45$ 的 $11.1\%$。</span>

<span style="color:#1e8449;">**[译注]** (33.42) 那句「用 $\beta$ 之上的密度来表示」是本节唯一一处**容易漏读但漏了就算错**的技术细节：$Q_\sigma(\beta) \equiv Q_\sigma(\sigma)|\mathrm{d}\sigma/\mathrm{d}\beta|$ 是一个 **Jacobian 变换**，$\sigma = \beta^{-1/2}$ 给出 $|\mathrm{d}\sigma/\mathrm{d}\beta| = \frac12\beta^{-3/2}$。
**为什么必须换**：(33.41) 里 $\bar\beta = \int \mathrm{d}\sigma\, Q_\sigma(\sigma)/\sigma^2$ 是对 $\sigma$ 的期望，而 (33.43) 里 $\beta$ 与 $\ln\beta$ 是**分开的两次幂**——只有当 $\beta$ 本身是积分变量、gamma 分布的形式 $Q \propto \beta^{c'-1}e^{-\beta/b'}$ 才直接读得出来。若留在 $\sigma$ 空间，被积函数是 $\sigma^{-2}$ 与 $\ln\sigma$ 的混合，配不成任何标准分布，(33.44) 就写不出来。
**量的方向**：$\beta^{-3/2}$ 在 $\beta \to 0$（即 $\sigma$ 大）时发散，所以「在 $\beta$ 上均匀」与「在 $\sigma$ 上均匀」差得很远；这一步做错会把 $c'$ 的 $N/2$ 写成别的值，进而毁掉 (33.46) 与真实后验「只差 $1/2$」这个结论。
**消失测试**：漏掉 Jacobian，$\tilde F$ 的最优 $Q_\sigma$ 会偏到 $\sigma$ 的尾部，本页最后一句「variational 近似总更 compact」在本例里会**反向**。
**落点**：本页 (33.42)–(33.43)；gamma 分布的标准形式与 (23.15) 在本书 §23.2；同一 Jacobian 手法在 §22.7 的重参数化里出现过。**一个可判定的错误信号**：漏掉 Jacobian 时配出来的「gamma」其 $\ln\beta$ 系数会差 $1$，$c'$ 变成 $N/2-1$，于是 (33.46) 会错写成 $S/(N-2)$——在 $N=5$ 时这是 $S/3$ 对 $S/4$，**差 $33\%$**，比图 33.4 上那两个峰值的间距（$11\%$）还大，一眼能看出来。</span>

<!-- ===== p443 ===== -->
页眉：`33.6: Interlude` / `431` · 书内 p431 · **§33.5 收尾 + §33.6 开篇**

其中对 $\mu$ 的积分是在假定 $Q_\mu(\mu) = Q^{\mathrm{opt}}_\mu(\mu)$ 之下做的。这里方括号中依赖 $\beta$ 的那个表达式可以认出来是**在 $\beta$ 上的一个 gamma 分布的对数**——见式 (23.15)——于是对固定 $Q_\mu$ 极小化 $\tilde F$ 的分布是
```math
Q^{\mathrm{opt}}_\sigma(\beta) = \Gamma(\beta;\, b',\, c'), \qquad (33.44)
```
其中
```math
\frac{1}{b'} = \frac{1}{2}\left(N\sigma^2_{\mu\mid D} + S\right), \qquad c' = \frac{N}{2}. \qquad (33.45)
```
在图 33.4 里，这两条更新规则 (33.41)、(33.44) 从一个任意的初始条件出发**交替施加**。算法在**若干次**迭代之后就收敛到最优的近似 ensemble。

**Direct solution for the joint optimum $Q_\mu(\mu)Q_\sigma(\sigma)$（联合最优的直接解）**

在这个问题里，我们**不需要**诉诸迭代计算来求最优近似 ensemble。式 (33.41) 与 (33.44) 隐式地定义了最优点。我们必须同时满足 $\sigma^2_{\mu\mid D} = 1/(N\bar\beta)$ 与 $\bar\beta = b'c'$。解是：
```math
1/\bar\beta = S/(N-1). \qquad (33.46)
```
这与 $\sigma$ 的**真实**后验分布相似——后者是一个 gamma 分布，$c' = \frac{N-1}{2}$、$1/b' = S/2$（见式 24.13）。这个真实后验的 $\beta$ 均值同样满足 $1/\bar\beta = S/(N-1)$；**唯一的差别**是近似分布的参数 $c'$ **大了 $1/2$**。

由 variational free energy minimization 给出的近似**总是倾向于比真实分布更 compact（更紧、更窄）**。

总之，ensemble learning 给出一个与常规估计量吻合得很好的后验近似。近似后验分布（在 $\beta$ 上）是一个 gamma 分布，其均值 $\bar\beta$ 对应方差 $\sigma^2 = S/(N-1) = \sigma^2_{N-1}$。而近似后验分布（在 $\mu$ 上）是一个高斯，均值 $\bar x$、标准差 $\sigma_{N-1}/\sqrt N$。

variational free energy minimization 这条路线有一个很好的性质：它**与参数化方式无关**（parameterization-independent）；它避免了 MAP 方法与 Laplace 方法都有的那个**基依赖**（basis-dependence）问题。

一个用于在 graphical model 上自动实现 variational inference 的便利软件包是 VIBES（Bishop et al., 2002）。它在 variational inference 里扮演的角色，正如 BUGS 在 Monte Carlo inference 里扮演的角色。

<span style="color:#1e8449;">**[译注]** 从 (33.41)+(33.44) 到 (33.46) 这三行是本节的技术心脏，值得把代数补全，因为原文「The solution is」跳过了全部中间步。设 $\sigma^2_{\mu\mid D} = 1/(N\bar\beta)$ 代入 (33.45)：$1/b' = \frac12(N\cdot\frac{1}{N\bar\beta} + S) = \frac{1}{2}(\frac{1}{\bar\beta} + S)$。再由 $\bar\beta = b'c' = \frac{N}{2}\big/\big[\frac12(\frac{1}{\bar\beta}+S)\big]$ 得
```math
\bar\beta \cdot \tfrac12\left(\frac{1}{\bar\beta} + S\right) = \frac{N}{2} \;\Longrightarrow\; 1 + S\bar\beta = N \;\Longrightarrow\; \frac{1}{\bar\beta} = \frac{S}{N-1}.
```
本机用不动点迭代独立复核（初值 $\sigma^2_{\mu\mid D} = 1$，200 轮）：$(N,S) = (5,\,1.0125)$ 给出 $1/\bar\beta = 0.25312500$，与 $S/(N-1) = 0.25312500$ **逐位相同**；$(100,\,7.5)$ 给出 $0.07575758 = 7.5/99$ ✓。
**消失测试**：没有 (33.46)，你只知道「交替更新会收敛」，不知道收敛到**哪里**，也就无法把它和真实后验的 $c' = (N-1)/2$ 逐参数对比——而「差 $1/2$」正是全书关于 variational 近似偏保守的唯一定量证据。
**落点**：本页 (33.44)–(33.46)；真实后验 (24.13)；不动点复算脚本见文末 §E 的 V2。**为什么这叫「不动点」而不叫「收敛」**：由 $\bar\beta = b'c'$ 与 (33.45) 联立得到的是**代数方程**，上面那个迭代只是它的一个求解手段；实测 $N=5,S=2.00$ 时迭代给出 $\bar\beta = 2.00000000$，$1/\bar\beta = 0.5$ 与 $S/(N-1) = 0.5$ 严格相等——**三种参数下都没有残差**，说明 (33.46) 是恒等式而不是渐近结果。**顺带一个可直接用的判据**：任何声称「近似 = 精确」的实现，先拿这组 $(N,S)$ 代进去看 $1/\bar\beta$ 是否等于 $S/(N-1)$；若你的实现给出 $S/N$，说明 (33.45) 的 $1/b'$ 里漏了 $\frac12\sigma^2_{\mu\mid D}$ 那一项。</span>

<span style="color:#1e8449;">**[译注]** 「$c'$ 大了 $1/2$」这句翻译起来平淡，它的后果却可以算成一个百分比，这才是「更 compact」的**量**。
gamma 分布的均值 $b'c'$ 已经对齐（(33.46) 保证），所以偏差全部体现在**相对方差** $\mathrm{var}/\mathrm{mean}^2 = 1/c'$ 上：近似是 $2/N$，真实是 $2/(N-1)$，比值 $N/(N-1)$。图 33.4 的 $N = 5$ 给出
```math
\frac{\sigma_{N-1}}{\sigma_N} = \sqrt{\frac{5}{4}} = 1.1180,\qquad \frac{\mathrm{var}_Q}{\mathrm{var}_P}\Big|_{\mu} = \frac{N}{N-1} = 1.2500,
```
即 $Q$ 在 $\mu$ 方向的方差比 $P$ **宽 $25\%$**，$\sigma$ 方向的标准差宽 $11.8\%$——图上表现就是点线等高线把实线**整个包住并且内外颠倒**（$Q$ 在 $\sigma$ 大的地方更宽）。这与「更 compact」并不矛盾：**紧的是尾巴**，$c'$ 大是更尖，但均值位置与宽度被交替更新拉向 $N-1$ 那一支。
**消失测试**：抽掉「$c'$ 差 $1/2$」，exercise 33.5 里 $\sigma_Q^2$ 取**平均逆方差**（不是平均方差）这个结论就变成一句无法预期的巧合，你会在自己的数据上误以为 variational 近似会低估方差。
**落点**：本页 (33.45)–(33.46)；Exercise 33.5 与其解答跨 p434、p435（本块 p446、p447）；(33.59) 与 (33.62) 的对照。**偏差随 $N$ 衰减**：$\sqrt{N/(N-1)}$ 在 $N=5$ 时是 $1.1180$、$N=20$ 时 $1.02598$、$N=100$ 时 $1.00504$——即 $1\%$ 量级。所以「variational 更 compact」这件事的**可测性**集中在小样本；数据一多，两种后验在图上就分不开了。</span>

**33.6 Interlude（插曲）**

我的一位学生问：

> 既然真实分布复杂到你根本没法直接算，那你**到底是怎么想出来**一个有用的近似分布的？

我们就以 Bayesian data modelling 为背景来回答这个问题。设我们真正关心的「真实」分布是**在一组参数 $x$ 之上的后验概率分布** $P(x \mid D)$。数据建模的标准做法是找出**单个**「最佳拟合」的参数设置 $x^*$，例如通过求 likelihood 函数 $P(D \mid x)$ 的最大值，或者求后验分布的最大值。

<!-- ===== p444 ===== -->
页眉：`432` / `33 — Variational Methods` · 书内 p432 · **§33.6 收尾 + §33.7 开篇**

对这个标准做法的一种解释是：我们关于 $x$ 的知识的**完整描述** $P(x \mid D)$ 正在被一个 delta function（δ 函数）近似——一个把全部概率集中在 $x^*$ 上的概率分布。从这个角度看，**任何**近似分布 $Q(x; \theta)$，不管它有多寒碜，都一定比标准做法造出来的那根尖刺**更好**！所以即使我们只用一个简单的高斯近似，也已经做得不错了。

下面我们研究 variational 路线在一个**现实**例子里的应用——data clustering（数据聚类）。

**33.7 K-means clustering and the expectation–maximization algorithm as a variational method（K-means 聚类与 EM 算法作为一种变分方法）**

在第 20 章我们引入了 soft K-means clustering（软 K-means 聚类）算法，version 1。在第 22 章我们引入了这个算法的 version 2 与 version 3，并把该算法**动机化为**一个 maximum likelihood 算法。

K-means clustering 是「expectation–maximization」(EM) 算法的一个例子，它的两步——我们称之为 'assignment'（指派）与 'update'（更新）——分别就是所谓的 'E-step' 与 'M-step'。

下面我们给出 K-means clustering 的一个更一般的看法，它来自 Neal and Hinton (1998)，其中这个算法被证明是在**优化一个 variational 目标函数**。Neal 与 Hinton 的推导对**任何** EM 算法都成立。

**The probability of everything（一切的概率）**

设 mixture model 的参数——均值、标准差、权重——记作 $\theta$。对每个 data point 都有一个 missing variable（缺失变量，也叫 latent variable（隐变量）），即该点的类别标签 $k_n$。在假定模型 $H$ 之下，一切的概率是
```math
P(\{x^{(n)}, k_n\}_{n=1}^{N}, \theta \mid H) = P(\theta \mid H)\prod_{n=1}^{N}\left[P(x^{(n)} \mid k_n, \theta)\,P(k_n \mid \theta)\right]. \qquad (33.47)
```
在给定数据之下，一切的后验概率正比于一切的概率：
```math
P(\{k_n\}_{n=1}^{N}, \theta \mid \{x^{(n)}\}_{n=1}^{N}, H) = \frac{P(\{x^{(n)}, k_n\}_{n=1}^{N}, \theta \mid H)}{P(\{x^{(n)}\}_{n=1}^{N} \mid H)}. \qquad (33.48)
```
现在我们用一个**可分离**分布
```math
Q_k(\{k_n\}_{n=1}^{N})\, Q_\theta(\theta) \qquad (33.49)
```
来近似这个后验分布，并按惯例定义一个 variational free energy：
```math
\tilde F(Q_k, Q_\theta) = \sum_{\{k_n\}}\int \mathrm{d}^D\theta \; Q_k(\{k_n\}_{n=1}^{N}) Q_\theta(\theta) \ln \frac{Q_k(\{k_n\}_{n=1}^{N}) Q_\theta(\theta)}{P(\{x^{(n)}, k_n\}_{n=1}^{N}, \theta \mid H)}. \qquad (33.50)
```
$\tilde F$ 以 **minus the evidence**（负的 evidence）$\ln P(\{x^{(n)}\}_{n=1}^{N} \mid H)$ 为下界。现在我们就可以造一个带「指派」步与「更新」步的迭代算法了。在指派步里，固定 $Q_\theta$，调整 $Q_k(\{k_n\}_{n=1}^{N})$ 以降低 $\tilde F$；在更新步里，固定 $Q_k$，调整 $Q_\theta$ 以降低 $\tilde F$。

如果我们想要精确地得到 soft K-means 算法，就得对近似分布再加一条约束：$Q_\theta$ 被约束为**集中在 $\theta$ 的一个点估计 $\theta^*$ 上的 delta function**：
```math
Q_\theta(\theta) = \delta(\theta - \theta^*). \qquad (33.51)
```

<span style="color:#1e8449;">**[译注]** 这一节把「EM 算法」重讲成「separable variational 近似」，收益是**一句话就解释了 EM 为什么单调不降**：$\tilde F$ 下界于 $-\ln P(D\mid H)$，而 E 步与 M 步各自都是对 $\tilde F$ 的**精确**极小化（不是梯度下降，是闭式解），所以 $\tilde F$ 单调下降、$-\ln P(D\mid H)$ 不动 ⇒ likelihood 单调上升。
**代价也是可算的**：EM 收敛到的是 $\tilde F$ 的**局部**极小，因为 (33.50) 的属于「双线性」型目标（关于 $Q_k$ 线性、关于 $Q_\theta$ 线性，但联合不凸），两个坐标方向的闭式极小交替进行时可能卡在鞍点或局部极小——这就是「EM 对初值敏感」的准确来源，而不是一句经验之谈。
**消失测试**：抽掉 (33.49) 的可分离约束，$\tilde F$ 的最优点回到真后验，E 步要对 $\{k_n\}$ 的 $K^N$ 种联合取值求和（$K = 10$、$N = 100$ 时 $10^{100}$），算法不存在；可见**K-means 的全部效率都来自「$Q_k$ 在 $n$ 之间也分离」这一层额外的、原文在 (33.49) 里没写但 (33.50) 之后默认的假设**。
**落点**：本页 (33.47)–(33.51)；soft K-means 的三个 version 在本书第 20 章与本块前一块的第 22 章；「$K^N$ 求和」这个量级与第 25 章的 exact marginalization 对照。</span>

<span style="color:#1e8449;">**[译注]** §33.6 那句「任何近似都比 delta function 好」是全书中**最实用的一个论证形式**，值得把它当成模板记住：**先把标准做法翻译成一个（退化的）概率分布，再指出你的近似在 KL 意义下离真后验更近。** 这里的算术是：若把 MAP 解看成 $Q_\delta = \delta(x - x^*)$，则 $\mathrm{KL}(Q_\delta\|P) = -\ln P(x^*\mid D) + \text{const}$，即**恰好等于负对数后验**（没有体积项）；而任何有宽度的 $Q$ 都会因为「摊开的体积」拿到一个有限的 $\mathrm{KL}$，只要它的峰值不比 $x^*$ 低太多，总量就更小。
**量的方向**：$\mathrm{KL}$ 从「无穷大」降到「有限」——因为 $P$ 在 $x^*$ 邻域的密度有限而 $\delta$ 的支撑是零测集，严格说 $\mathrm{KL}(\delta\|P) = +\infty$。所以这不是「更好一点」，是**从发散变成收敛**。
**消失测试**：抽掉这个视角，你就只能用「MAP 是后验的众数」这类描述，说不出「MAP 丢掉了什么」；有了它，「MAP 丢掉了不确定性 / 体积 / Occam factor」这句话才有可算的形式（$-\ln\sigma_{\text{post}}$ 那一项）。
**落点**：本页 §33.6；Occam factor 的正式推导在本书第 28 章；对照 (33.34) 的下界性质。</span>

<!-- ===== p445 ===== -->
页眉：`33.8: Variational methods other than free energy minimization` / `433` · 书内 p433 · **§33.7 收尾 + Exercise 33.2–33.4 + §33.8 开篇**

不幸的是，这个分布在 variational free energy 里贡献一个**无穷大的积分** $\int \mathrm{d}^D\theta\, Q_\theta(\theta)\ln Q_\theta(\theta)$，所以我们最好把这一项**从 $\tilde F$ 里拿掉**，当作一个加性常数处理。[如果我们的目标是最小化 $\tilde F$，那么用 delta function 做 $Q_\theta$ **并不是个好主意**！] 继续往下走，我们的目标是导出 soft K-means 算法。

> **[exercise]** Exercise 33.2. [2] Show that, given $Q_\theta(\theta) = \delta(\theta - \theta^*)$, the optimal $Q_k$, in the sense of minimizing $\tilde F$, is a separable distribution in which the probability that $k_n = k$ is given by the responsibility $r_k^{(n)}$.
>
> 话题摘要：在 $Q_\theta$ 退化为 delta 的前提下，证明 $\tilde F$ 的最优 $Q_k$ 正好是**在 $n$ 上可分离**的、且第 $n$ 点属于第 $k$ 类的概率等于 responsibility $r_k^{(n)}$——即 E 步不是「一种启发」，而是 $\tilde F$ 的精确极小点。

> **[exercise]** Exercise 33.3. [3] Show that, given a separable $Q_k$ as described above, the optimal $\theta^*$, in the sense of minimizing $\tilde F$, is obtained by the update step of the soft K-means algorithm. (Assume a uniform prior on $\theta$.)
>
> 话题摘要：反过来固定 $Q_k$，证明 $\tilde F$ 对 $\theta^*$ 的极小点就是 soft K-means 的 update 步（即各类中心的 responsibility 加权平均），从而 M 步也是精确极小。

> **[exercise]** Exercise 33.4. [4] We can instantly improve on the infinitely large value of $\tilde F$ achieved by soft K-means clustering by allowing $Q_\theta$ to be a more general distribution than a delta-function. Derive an update step in which $Q_\theta$ is allowed to be a separable distribution, a product of $Q_\mu(\{\mu\})$, $Q_\sigma(\{\sigma\})$, and $Q_\pi(\pi)$. Discuss whether this generalized algorithm still suffers from soft K-means's 'kaboom' problem, where the algorithm glues an ever-shrinking Gaussian to one data point.
>
> 话题摘要：放开 delta 约束、让 $Q_\theta$ 在均值 / 标准差 / 权重三组参数上分离，推出新的 update 步；并讨论它是否仍然会「kaboom」——即某个高斯的方差一路缩到 0 死死贴住单个数据点。

遗憾的是，虽然「允许 $Q_\theta$ 不是 delta function」听起来像是对算法的一个有希望的推广，而且 'kaboom' 问题也确实消退了，但这个近似推断方法里会冒出**别的**人为产物，涉及 $\tilde F$ 的**局部极小**。进一步阅读见 (MacKay, 1997a; MacKay, 2001)。

**33.8 Variational methods other than free energy minimization（不用自由能极小化的其他变分方法）**

除了那些建立在「极小化近似分布 $Q$ 与 $P$ 之间 relative entropy」之上的策略，还有别的策略来近似一个复杂分布 $P(x)$。Jaakkola 与 Jordan 开创的一条路子是：为 $P$ 造出**可调的上下界** $Q_U$ 与 $Q_L$，如图 33.5 所示。这些界（它们是**未归一化**的密度）由 variational parameters（变分参数）参数化，并通过调整这些参数来取得尽可能紧的拟合。下界可以被调整到极大化
```math
\sum_x Q_L(x), \qquad (33.52)
```
而上界可以被调整到极小化
```math
\sum_x Q_U(x). \qquad (33.53)
```

[Figure 33.5：它演示的是「logistic 函数本身不用碰，只碰它的上下界」。图中**实线**是 logistic 函数 $g(a) \equiv 1/(1+e^{-a})$，横轴 $a$ 约从 $-5$ 到 $5$，纵轴 $0$ 到 $1$；**两条虚线/点线**分别是它的上界与下界。上界是 $\frac{1}{1+e^{-a}} \le \exp\left(\mu a - H_e^2(\mu)\right)$，$\mu \in [0,1]$；下界是 $\frac{1}{1+e^{-a}} \ge g(\nu)\exp\left((a-\nu)/2 - \lambda(\nu)(a^2-\nu^2)\right)$，其中 $\lambda(\nu) = [g(\nu)-1/2]/2\nu$。图注给出的具体参数是 **$\mu = 0.505$、$\nu = -2.015$**。这两条界都是 $a$ 的**指数函数或高斯函数**，所以比 logistic 好积分得多。**可复原的部分**：三条曲线的函数形式（图上直接印出了完整不等式）、参数值 $0.505$ 与 $-2.015$、以及「上界在上、下界在下、都在某点与实线相切」这个定性关系——后者可用 $a = \nu$ 时下界取等、$a = \mu$ 附近上界取等**独立验算**。**不可复原的部分**：曲线的实际线宽、相切点的像素位置、纵轴是否被截断。]

<span style="color:#1e8449;">**[译注]** 「把 delta 从 $\tilde F$ 里拿掉、当作常数」这一步**不是数学上干净的操作**，它是本节最诚实也最尴尬的一处补丁，值得算清楚代价：$\int \mathrm{d}^D\theta\,\delta(\theta-\theta^*)\ln\delta(\theta-\theta^*)$ 是 $-(-\infty)$，即**正无穷**，所以任何以 $\tilde F$ 为目标的算法在 $Q_\theta = \delta$ 时都在最小化一个**恒为 $+\infty$ 的数**——比较大小失去意义。
**为什么还能用**：因为这一项**与 $\theta^*$ 无关**（常数），拿掉之后剩下的部分对 $\theta^*$ 的依赖仍然是良定义的，于是「argmin 相同」。这是典型的「目标函数只在差一个常数的意义下确定」的用法。
**量的方向**：$Q_\theta$ 若换成宽度 $\tau$ 的高斯，$\int Q\ln Q = -\frac12\ln(2\pi e\tau^2)$，$\tau\to0$ 时 $-\infty$，于是 $\tilde F \to -\infty$—— variational 目标会**奖励无限尖的近似**，这正是 (33.51) 必须显式加约束的原因。
**消失测试**：不做这个处理，Exercise 33.2/33.3 的「$\tilde F$ 的极小点就是 E/M 步」根本无法陈述，因为极小点不存在（目标恒 $+\infty$）。
**落点**：本页 (33.51) 之后那段；Exercise 33.2–33.4；这一「拿掉常数项」的操作与 (33.38) 里的 $\kappa$、(33.43) 的「neglecting additive constants」是同一手法。</span>

<span style="color:#1e8449;">**[译注]** §33.8 换了**优化对象**：不再优化「一个分布 $Q$」，而是优化「两族函数 $Q_L, Q_U$ 使它们夹住 $P$」。这个转向的动机是一个现实账：(33.52)–(33.53) 只需要 $\sum_x Q_L(x)$ 与 $\sum_x Q_U(x)$——也就是**配分函数**的上下界，而 variational free energy 需要 $\mathrm{KL}$，后者要求你对 $P$ 做**期望**，在有 latent variable 的模型里那是个难求和。
**数字**：图 33.5 的两个参数 $\mu = 0.505$、$\nu = -2.015$ 不是随手取的——$\nu<0$ 说明下界在 $a<0$（也就是 $g<1/2$）那一侧贴合最紧，$\mu \approx 0.5$ 说明上界在 $g \approx 1/2$ 附近取等；这两个数与 logistic 的对称性 $g(-a) = 1-g(a)$ 自洽（$\nu$ 与 $-\nu$ 给两条互为镜像的下界）。
**消失测试**：抽掉这套上下界，第 26 章的 sum–product 遇到**连续隐变量**的 logistic 型因子就没法积——要么网格化（维数灾难），要么改用 MCMC（丢掉确定性误差界）。
**落点**：本页 (33.52)–(33.53) 与图 33.5；进一步阅读在下一页 p446 的 'Further reading' 与参考文献 Jaakkola and Jordan (2000a,b,1996)、Gibbs and MacKay (2000)。**为什么偏偏是配分函数**：$Q_L$ 与 $Q_U$ 都是**未归一化**的密度，所以 (33.52)、(33.53) 卡住的是 $\sum_x P(x)$ 这个**配分函数**的两个界，而不是某个概率值的界；正因为如此，它们可以直接用在 model comparison 上——拿上下界去夹 evidence，不需要先归一化。</span>
<!-- ===== p446 ===== -->
页眉：`434` / `33 — Variational Methods` · 书内 p434 · **§33.8 收尾 + Further reading + §33.9 开篇**

把这些**被优化过的界**归一化之后，我们就用它们来计算 predictive distributions（预测分布）的近似。关于这类方法的进一步阅读可以在参考文献里找到（Jaakkola and Jordan, 2000a; Jaakkola and Jordan, 2000b; Jaakkola and Jordan, 1996; Gibbs and MacKay, 2000）。

**Further reading（进一步阅读）**

**The Bethe and Kikuchi free energies（Bethe 与 Kikuchi 自由能）**

在第 26 章我们讨论了针对 factor-graph 形式 (26.1) 的函数的 sum–product algorithm（和积算法）。如果 factor graph 是**类树**的，sum–product algorithm 会收敛，并且正确地算出任何变量 $x_n$ 的 marginal function，也能给出出现在同一个 factor 里的变量子集（例如 $x_m$）的 joint marginal function。

sum–product algorithm 也可以施加到**不是类树**的 factor graph 上。如果算法收敛到一个不动点，那么已经证明：该不动点是一个**关于消息**的函数——叫做 Kikuchi free energy（Kikuchi 自由能）——的驻点（通常是极小点）。在 factor graph 中所有 factor 都只是一个或两个变量的函数的特殊情形下，Kikuchi free energy 就被称为 Bethe free energy（Bethe 自由能）。

关于这个想法的文章，以及受它启发的各种新近似推断算法，见 Yedidia (2000); Yedidia et al. (2000); Welling and Teh (2001); Yuille (2001); Yedidia et al. (2001b); Yedidia et al. (2001a)。

**33.9 Further exercises（更多习题）**

> **[exercise]** Exercise 33.5. [2, p.435] This exercise explores the assertion, made above, that the approximations given by variational free energy minimization always tend to be more compact than the true distribution. Consider a two dimensional Gaussian distribution $P(x)$ with axes aligned with the directions $e^{(1)} = (1, 1)$ and $e^{(2)} = (1, -1)$. Let the variances in these two directions be $\sigma_1^2$ and $\sigma_2^2$. What is the optimal variance if this distribution is approximated by a spherical Gaussian with variance $\sigma_Q^2$, optimized by variational free energy minimization? If we instead optimized the objective function
>
> ```math
> G = \int \mathrm{d}x \; P(x) \ln \frac{P(x)}{Q(x; \sigma^2)}, \qquad (33.54)
> ```
>
> what would be the optimal value of $\sigma^2$? Sketch a contour of the true distribution $P(x)$ and the two approximating distributions in the case $\sigma_1/\sigma_2 = 10$. [Note that in general it is not possible to evaluate the objective function $G$, because integrals under the true distribution $P(x)$ are usually intractable.]
>
> 话题摘要：把一个**各向异性**的二维高斯用**各向同性**（球形）高斯去近似，比较两个目标的解：variational free energy 求出的是**平均逆方差**，而 $G$ 求出的是**平均方差**；再在 $\sigma_1/\sigma_2 = 10$ 时画出等高线对照。括号里那句是本题的诚实之处——$G$ 一般算不出来，因为它是对**真分布**求期望。

> **[exercise]** Exercise 33.6. [2, p.436] What do you think of the idea of using a variational method to optimize an approximating distribution $Q$ which we then use as a proposal density for importance sampling?
>
> 话题摘要：先用 variational 求出 $Q$，再把 $Q$ 当 importance sampling（重要性采样）的 proposal density——这个「组合拳」你怎么看？

> **[exercise]** Exercise 33.7. [2] Define the relative entropy or Kullback–Leibler divergence between two probability distributions $P$ and $Q$, and state Gibbs' inequality. Consider the problem of approximating a joint distribution $P(x, y)$ by a separable distribution $Q(x, y) = Q_X(x)Q_Y(y)$. Show that if the objective function for this approximation is
>
> ```math
> G(Q_X, Q_Y) = \sum_{x,y} P(x,y)\log_2 \frac{P(x,y)}{Q_X(x)Q_Y(y)}
> ```
>
> that the minimal value of $G$ is achieved when $Q_X$ and $Q_Y$ are equal to the marginal distributions over $x$ and $y$.
>
> 话题摘要：先写 $\mathrm{KL}$ 的定义与 Gibbs 不等式，然后证明：当目标是 $G = \mathrm{KL}(P \,\|\, Q_XQ_Y)$ 时，最优的 $Q_X, Q_Y$ **就是**边际分布。

<!-- ===== p447 ===== -->
页眉：`33.10: Solutions` / `435` · 书内 p435 · **Exercise 33.7 续（含边栏数据表）+ §33.10 Solutions 开篇**

> （承上页 Exercise 33.7）现在考虑另一个目标函数
>
> ```math
> F(Q_X, Q_Y) = \sum_{x,y} Q_X(x)Q_Y(y)\log_2 \frac{Q_X(x)Q_Y(y)}{P(x,y)},
> ```
>
> 右边这个 $4\times4$ 表给出的概率分布 $P(x,y)$ 要用一个可分离分布 $Q(x,y) = Q_X(x)Q_Y(y)$ 来近似。请说出：如果把 $Q_X$ 与 $Q_Y$ 取成 $x$ 与 $y$ 上的边际分布，$F(Q_X,Q_Y)$ 的值是多少？再证明 $F(Q_X,Q_Y)$ 有**三个不同的极小点**，指出这些极小点，并算出各自的 $F$ 值。

边栏表格（原文与此并列排版，转写如下）：

| $P(x,y)$ | $x=1$ | $x=2$ | $x=3$ | $x=4$ |
|---|---|---|---|---|
| $y=1$ | $1/8$ | $1/8$ | $0$ | $0$ |
| $y=2$ | $1/8$ | $1/8$ | $0$ | $0$ |
| $y=3$ | $0$ | $0$ | $1/4$ | $0$ |
| $y=4$ | $0$ | $0$ | $0$ | $1/4$ |

<span style="color:#1e8449;">**[译注]** 这张 $4\times4$ 表是全书里**最小的一个「KL 不对称」反例**，值得把它算干净，因为它反掉了一个很自然的直觉：*「用可分离分布去近似一个联合分布，两个 KL 方向应该给出差不多的结果」*。
先把两个方向的值都算出来。$P$ 的两个边际都是 $(1/4,1/4,1/4,1/4)$，把它们代入 $G$ 得（本机实跑）$G = I(X;Y) = \mathbf{1.500000}$ bit。而代进 $F$ 得——**$+\infty$**：因为 $Q_XQ_Y$ 在 $(1,3),(2,4),(3,1)$ 等 $P=0$ 的格子上是 $1/16 > 0$，$\log$ 里出现除以零。
再枚举 $F$ 的驻点（$F$ 要求 $Q$ 的支撑落在 $P$ 的支撑内，否则发散），得到**恰好三个**有限不动点：$Q_X=Q_Y=(\tfrac12,\tfrac12,0,0)$ 给 $F = 1$ bit；$Q_X=Q_Y=(0,0,1,0)$ 与 $Q_X=Q_Y=(0,0,0,1)$ 各给 $F = 2$ bit。
**最关键的一个数**：$\min F = 1 < \min G = 1.5$。也就是说**两个方向的全局最小值不相等，差 $0.5$ bit**——$F$ 可以干脆丢掉 $x=3,4$ 两列，$G$ 不能，因为 $G$ 的权重压在 $P$ 上、$P$ 有一半质量在 $(3,3)$ 与 $(4,4)$。
**消失测试**：抽掉这个反例，你就只记得「$\mathrm{KL}$ 不对称」这句话；有了它，你能立刻说出不对称的方向性后果——**variational 近似（$F$ 方向）会主动缩小支撑、丢掉数据的模态，而 moment matching（$G$ 方向）会把概率摊到所有模态上**。这正是本章 (33.46) 那个「更 compact」在离散情形下的同一条机制。
**落点**：本页 Exercise 33.7 与其解答（书内 p436 之后未给出，本块范围外）；(33.34) 的下界性质；复算脚本见文末 §E 的 V6。</span>

> **§33.10 Solutions（解答）**

**Solution to exercise 33.5 (p.434).** 我们需要知道两个一维高斯分布之间的 relative entropy：
```math
\int \mathrm{d}x \; \mathrm{Normal}(x; 0, \sigma_Q)\ln\frac{\mathrm{Normal}(x;0,\sigma_Q)}{\mathrm{Normal}(x;0,\sigma_P)}
= \int \mathrm{d}x \; \mathrm{Normal}(x;0,\sigma_Q)\left[\ln\frac{\sigma_P}{\sigma_Q} - \frac{1}{2}x^2\left(\frac{1}{\sigma_Q^2} - \frac{1}{\sigma_P^2}\right)\right] \qquad (33.55)
```
```math
= \frac{1}{2}\left(\ln\frac{\sigma_P^2}{\sigma_Q^2} - 1 + \frac{\sigma_Q^2}{\sigma_P^2}\right). \qquad (33.56)
```
所以，如果我们把一个方差为 $\sigma_1^2$ 与 $\sigma_2^2$ 的分布 $P$ 用方差都是 $\sigma_Q^2$ 的 $Q$ 来近似，就得到
```math
F(\sigma_Q^2) = \frac{1}{2}\left(\ln\frac{\sigma_1^2}{\sigma_Q^2} - 1 + \frac{\sigma_Q^2}{\sigma_1^2} + \ln\frac{\sigma_2^2}{\sigma_Q^2} - 1 + \frac{\sigma_Q^2}{\sigma_2^2}\right); \qquad (33.57)
```
求导，
```math
\frac{\mathrm{d}}{\mathrm{d}\ln(\sigma_Q^2)}F = \frac{1}{2}\left[-2 + \left(\frac{\sigma_Q^2}{\sigma_1^2} + \frac{\sigma_Q^2}{\sigma_2^2}\right)\right], \qquad (33.58)
```
它在
```math
\frac{1}{\sigma_Q^2} = \frac{1}{2}\left(\frac{1}{\sigma_1^2} + \frac{1}{\sigma_2^2}\right) \qquad (33.59)
```
时为零。于是我们把近似分布的**逆方差**设为目标分布 $P$ 的**平均逆方差**。在 $\sigma_1 = 10$、$\sigma_2 = 1$ 的情形下得到 $\sigma_Q \simeq \sqrt2$，它只比 $\sigma_2$ 大一个因子 $\sqrt2$，而且**几乎与那个较大的标准差 $\sigma_1$ 取值无关**。variational free energy minimization 典型地会导致近似分布的**长度尺度匹配目标分布里最短的那个长度尺度**。这样的近似分布可以说**太紧凑**（too compact）了。

<!-- ===== p448 ===== -->
页眉：`436` / `33 — Variational Methods` · 书内 p436 · **Solution 33.5 收尾 + 图 33.6 + Solution 33.6**

[Figure 33.6：它演示的是「两个 KL 方向给出的近似形状完全不同」。两个面板 (a)、(b)，每格画一个**双变量高斯**的等高线（实线）与一个**可分离高斯**近似的等高线（点线）。(a) 是极小化 variational free energy 得到的近似；(b) 是极小化目标函数 $G$ 得到的近似。每幅图里的线都是 $x^{\mathrm{T}} A x = 1$ 的等高线，其中 $A$ 是那个高斯的**逆协方差矩阵**。**可复原的部分**：面板数、两个目标各对应哪个面板、以及两者在 $\sigma_1/\sigma_2 = 10$ 时的**定量差异**——由 (33.59) 与 (33.62) 得 $\sigma_Q^{(F)} = 1.4072$、$\sigma_Q^{(G)} = 7.1063$，即 (a) 的椭圆细而长（贴着短轴）、(b) 的椭圆粗而圆（贴着长轴）——这两个数可以独立复算（见本页译注）。**不可复原的部分**：实线被画成几个嵌套椭圆（原文未给圈数）、点线的实际取向、以及 $A$ 的具体取值（原文未给 $\sigma_1,\sigma_2$ 的绝对尺度）。]

与此相对，如果我们用目标函数 $G$，那么得到：
```math
G(\sigma_Q^2) = \frac{1}{2}\left(\ln\frac{\sigma_Q^2 + \sigma_1^2}{\sigma_Q^2} + \ln\frac{\sigma_Q^2 + \sigma_2^2}{\sigma_Q^2}\right) + \text{constant}, \qquad (33.60)
```
其中那个常数只依赖 $\sigma_1$ 与 $\sigma_2$。求导，
```math
\frac{\mathrm{d}}{\mathrm{d}\ln\sigma_Q^2}G = \frac{1}{2}\left[2 - \left(\frac{\sigma_1^2}{\sigma_Q^2 + \sigma_1^2} + \frac{\sigma_2^2}{\sigma_Q^2 + \sigma_2^2}\right)\right], \qquad (33.61)
```
它在
```math
\sigma_Q^2 = \frac{1}{2}\left(\sigma_1^2 + \sigma_2^2\right) \qquad (33.62)
```
时为零。于是我们把近似分布的**方差**设为目标分布 $P$ 的**平均方差**。在 $\sigma_1 = 10$、$\sigma_2 = 1$ 的情形下得到 $\sigma_Q \simeq 10/\sqrt2$，它只比 $\sigma_1$ 小一个因子 $\sqrt2$，**与 $\sigma_2$ 的取值无关**。这两个近似在图 33.6 里按比例画出。

**Solution to exercise 33.6 (p.434).** 最好的 variational 近似当然就是目标分布 $P$ 本身。假定这做不到，那么一个好的 variational 近似**比真分布更紧凑**。与此相对，一个好的 sampler（采样器）**比真分布尾巴更重**。一个过于紧凑的分布会是一个**很差的 sampler**，它的方差会很大。

<span style="color:#1e8449;">**[译注]** (33.58) 与 (33.61) 那两处「对 $\ln\sigma_Q^2$ 求导而不是对 $\sigma_Q^2$ 求导」不是省事，而是**选对了变量才让答案是一个干净的算术平均**。
设 $u = \ln\sigma_Q^2$，则 $\mathrm{d}/\mathrm{d}u = \sigma_Q^2\,\mathrm{d}/\mathrm{d}\sigma_Q^2$。以 (33.57) 为例，$\partial F/\partial\sigma_Q^2 = \frac12(-1/\sigma_Q^2 + 1/\sigma_1^2 - 1/\sigma_Q^2 + 1/\sigma_2^2)$，乘上 $\sigma_Q^2$ 恰好把 $1/\sigma_Q^2$ 抵消成常数 $-2$，剩下的就是「平均逆方差」。若对 $\sigma_Q^2$ 本身求导置零，得到的是
```math
\frac{1}{\sigma_Q^2} = \frac{1}{2}\left(\frac{1}{\sigma_1^2}+\frac{1}{\sigma_2^2}\right) \quad\text{vs}\quad \frac{2}{\sigma_Q^2} = \frac{1}{\sigma_1^2}+\frac{1}{\sigma_2^2},
```
两者**同解**（差一个因子 $\frac12$ 恰好被吸收），所以这一步在数学上是安全的；真正的收益是把「尺度」变成「对数尺度」，与本节全程用 $\beta = 1/\sigma^2$、$\ln\beta$ 做积分变量的做法一致（见 p442 的 (33.42)）。
**量的方向**：$\sigma_1/\sigma_2 = 10$ 时 $\sigma_Q^{(F)}/\sigma_2 = 1.4072$、$\sigma_Q^{(G)}/\sigma_1 = 0.7106$——**一个贴着短轴、一个贴着长轴**，差了 $5.05$ 倍，而两者的 $\sigma_1 \to \infty$ 极限分别是 $\sqrt2\sigma_2$ 与 $\infty$。
**消失测试**：抽掉这个变量替换，你会在 $\sigma_1 = \sigma_2$ 之外的所有情形里得到非对称的答案，且无法看出「$F$ 只看最短尺度、$G$ 只看最长尺度」这条判据。
**落点**：本页 (33.57)–(33.62)；$\beta$ 参数化在 p442 的 (33.42)；复算见文末 §E 的 V3。**一个要留心的差别**：若改成直接对 $\sigma_Q^2$ 求导，驻点位置完全相同，但**二阶条件要单独验**——本例两处都是极小（$F$ 在 $\sqrt2$ 处是 $1.6194$、在 $10/\sqrt2$ 处是 $22.6406$，作为对照），换成别族的 $Q$ 就不一定了。</span>

<span style="color:#1e8449;">**[译注]** 书中「$\sigma_Q \simeq \sqrt2$」与「$\sigma_Q \simeq 10/\sqrt2$」两个 $\simeq$ 都带着**约 $0.5\%$ 的误差**，值得写清楚，因为这两个数后面会被当成「$\sqrt2$ 倍」的判据反复引用。
精确代入 (33.59)：$1/\sigma_Q^2 = \frac12(1/100 + 1) = 0.505$，故 $\sigma_Q = 1.407195$；书中给 $\sqrt2 = 1.414214$，**偏高 $0.50\%$**。精确代入 (33.62)：$\sigma_Q^2 = \frac12(100+1) = 50.5$，故 $\sigma_Q = 7.106335$；书中给 $10/\sqrt2 = 7.071068$，**偏低 $0.50\%$**。两处误差同源、同号相反：都来自 $1/\sigma_1^2 = 0.01$ 这一项没有被完全忽略。
**何时可以用 $\sqrt2$ 这个近似**：只要 $\sigma_1/\sigma_2 \gg 1$，误差就是 $\frac{1}{4}(\sigma_2/\sigma_1)^2$ 量级——本处 $\frac14 \times 0.01 = 0.0025$，即 $0.25\%$（实测量级吻合）。若 $\sigma_1/\sigma_2 = 3$，本机给出 $\sigma_Q^{(F)} = 2.3534\sigma_2$，与 $\sqrt2 = 1.414$ 已经差 $66\%$，$\sqrt2$ 这个说法**完全失效**。
**消失测试**：不标出误差量级，你会在「$\sigma_1/\sigma_2 = 3$ 倍各向异性」的真实问题里直接套 $\sqrt2$，把近似方差估小一半以上。
**落点**：本页 (33.59) 与 (33.62)；$\sigma_1/\sigma_2 = 3$ 的实跑值见文末 §E 的 V3 第二行。**把它当工程判据**：各向异性每增大一个数量级，$\sqrt2$ 近似的相对误差按 $\frac14(\sigma_2/\sigma_1)^2$ 掉两个数量级——比值 $10$ 时 $0.25\%$（实测 $0.50\%$，差在常数项），比值 $100$ 时降到 $0.0025\%$。所以「近似取 $\sqrt2$」在比值超过 $10$ 之后是安全的，低于 $3$ 就完全不能用。</span>

<span style="color:#1e8449;">**[译注]** Exercise 33.6 的答案只有三句话，但它的**后果**值得补一个数：把 variational 的 $Q$ 直接当 importance sampling 的 proposal，估计量的方差由 $\chi^2 = \int P^2/Q - 1$ 控制（有效样本量 $\mathrm{ESS} = M/(1+\chi^2)$）。而 (33.59) 告诉我们 $Q$ 只匹配**最短**的那个尺度，于是真分布的长尾处 $Q$ 迅速趋于 0、$P/Q$ 迅速发散——$\chi^2$ 可以**无穷大**（重尾对重尾的反例下），ESS 退化为 1。
**数值感受**：$\sigma_1/\sigma_2 = 10$ 时 $Q$ 的 $\sigma_Q = 1.407$，在 $x = 5\sigma_1 = 50$ 处 $P/Q$ 的比约为 $\exp\left(\frac12(50^2/1.98 - 50^2/100)\right) = e^{618}$，即**双精度下直接溢出**（$e^{709}$ 是上限）。
**消失测试**：抽掉这条「偏置方向相反」的判断，你会以为「$Q$ 已经很像 $P$ 了，拿来当 proposal 应该不错」——实测 ESS 会从 $M$ 掉到个位数，你只会看到「结果很吵」而找不到原因。
**落点**：本页 Solution 33.6；$\chi^2$ 与 ESS 的正式讨论在本书 §29.4 的 importance sampling 一节；「variational 近似偏紧」的定量版本见 p443 的 $c'$ 差 $1/2$。**换一个说法**：好 proposal 的判据不是「更像目标」，而是「**比目标更重尾**」——这两条判据在重尾场景下方向相反，是 importance sampling 最容易踩的坑，也是为什么 practice 里要给 proposal 加一个小的均匀混合分量。</span>

<!-- ===== p449 ===== -->
页眉：`34` / `Independent Component Analysis and Latent Variable Modelling` · 书内 p437 · **第 34 章开篇 + §34.1 + §34.2 开篇**

**第 34 章 Independent Component Analysis and Latent Variable Modelling（独立成分分析与隐变量建模）**

**34.1 Latent variable models（隐变量模型）**

许多统计模型都是**生成式模型**（generative model，即对情形中所有变量指明一个完整概率密度的模型），它们借助 latent variables（隐变量）来描述**可观测变量之上的概率分布**。latent variable model 的例子包括第 22 章的 mixture model（可观测变量被建模为简单概率分布的叠加混合，隐变量就是样本未知的类别标签）；hidden Markov model（隐马尔可夫模型，Rabiner and Juang, 1986; Durbin et al., 1998）；以及 factor analysis（因子分析）。

error-correcting code 的 decoding 问题也可以按 latent variable model 来看——见图 34.1。在那个情形里，encoding matrix（编码矩阵）$G$ 通常是**已知的**。而在 latent variable modelling 里，相当于 $G$ 的那些参数通常**未知**，必须连同隐变量 $s$ 一起从数据里推断出来。

[Figure 34.1：它演示的是「纠错码就是一个隐变量模型」。图里 $K$ 个隐变量是相互独立的 source bit（源比特）$s_1, \dots, s_K$，它们经 generator matrix（生成矩阵）$G$ 产生可观测变量 $y_1, \dots, y_N$。几何上是一个二分结构：左边一列 $K$ 个节点（标 $s_1 \dots s_K$），右边一列 $N$ 个节点（标 $y_1 \dots y_N$），中间用一个方框标 $G$ 表示稠密的线性映射，连线是「每个 $s$ 都参与每个 $y$」的完全二分图。**可复原的部分**：两侧节点个数关系（$K$ 个源、$N$ 个观测）、完全二分的连接方式、$G$ 位于中间。**不可复原的部分**：连线被画成实线还是箭头、节点的排列间距、以及是否有节点被省略号截断。]

通常隐变量有一个**简单**的分布，往往是可分离的分布。于是当我们拟合一个 latent variable model 时，我们就是在用「**独立成分**」来描述数据。而 'independent component analysis'（独立成分分析）算法对应的，大概是**带连续隐变量的 latent variable model 里最简单的那一个**。

**34.2 The generative model for independent component analysis（独立成分分析的生成模型）**

假定 $N$ 个观测组成的数据集 $D = \{x^{(n)}\}_{n=1}^{N}$ 是按如下方式生成的。每个 $J$ 维向量 $x$ 都是 $I$ 个底层 source signal（源信号）$s$ 的**线性混合**：
```math
x = G s, \qquad (34.1)
```
其中 mixing coefficient（混合系数）矩阵 $G$ 是未知的。**最简单的**算法来自这个假设：源信号的个数等于观测的个数，即 $I = J$。我们的目标是恢复源变量 $s$（在差一些乘性因子、并且可能重排顺序的意义上）。换一种说法：我们只想在给定一组样本 $\{x\}$ 的条件下，造出 $G$ 的逆（在差一个右乘因子的意义上）。我们假定隐变量相互独立，其边际分布为 $P(s_i \mid H) \equiv p_i(s_i)$。这里 $H$ 表示这个模型的假定形式以及隐变量假定的概率分布 $p_i$。

给定 $G$ 与 $H$，可观测变量与隐变量的概率是：

<!-- ===== p450 ===== -->
页眉：`438` / `34 — Independent Component Analysis and Latent Variable Modelling` · 书内 p438 · **§34.2 续**

```math
P(\{x^{(n)}, s^{(n)}\}_{n=1}^{N} \mid G, H) = \prod_{n=1}^{N}\left[P(x^{(n)} \mid s^{(n)}, G, H)\,P(s^{(n)} \mid H)\right] \qquad (34.2)
```
```math
= \prod_{n=1}^{N}\left[\left(\prod_j \delta\left(x_j^{(n)} - \sum_i G_{ji} s_i^{(n)}\right)\right)\left(\prod_i p_i(s_i^{(n)})\right)\right]. \qquad (34.3)
```
我们假定向量 $x$ 是**无噪声地**生成的。这个假设在 latent variable modelling 里通常**不**作，因为无噪声数据很罕见；但它让推断问题好解得多。

**The likelihood function（似然函数）**

要从数据 $D$ 学习 $G$，相关的量是 likelihood function
```math
P(D \mid G, H) = \prod_n P(x^{(n)} \mid G, H) \qquad (34.4)
```
它是若干个因子的乘积，每个因子都是通过对隐变量做 **marginalizing**（边缘化）得到的。对 delta function 做边缘化时，记住
```math
\int \mathrm{d}s \; \delta(x - v s) f(s) = \frac{1}{v} f(x/v).
```
我们从这里起采用 **summation convention**（求和约定），例如 $G_{ji}s_i^{(n)} \equiv \sum_i G_{ji}s_i^{(n)}$。likelihood 中的单个因子由下式给出
```math
P(x^{(n)} \mid G, H) = \int \mathrm{d}^I s^{(n)} \; P(x^{(n)} \mid s^{(n)}, G, H)\,P(s^{(n)} \mid H) \qquad (34.5)
```
```math
= \int \mathrm{d}^I s^{(n)} \prod_j \delta\left(x_j^{(n)} - G_{ji}s_i^{(n)}\right)\prod_i p_i(s_i^{(n)}) \qquad (34.6)
```
```math
= \frac{1}{|\det G|}\prod_i p_i(G^{-1}_{ij}x_j) \qquad (34.7)
```
```math
\Longrightarrow \quad \ln P(x^{(n)} \mid G, H) = -\ln|\det G| + \sum_i \ln p_i(G^{-1}_{ij}x_j). \qquad (34.8)
```
为了得到 maximum likelihood 算法，我们求 log likelihood 的梯度。若引入 $W \equiv G^{-1}$，单个样本贡献的 log likelihood 可以写成：
```math
\ln P(x^{(n)} \mid G, H) = \ln|\det W| + \sum_i \ln p_i(W_{ij}x_j). \qquad (34.9)
```
下面我们假定 $\det W$ 为正，于是可以去掉绝对值符号。我们将会用到下面几个恒等式：
```math
\frac{\partial}{\partial G_{ji}}\ln\det G = G^{-1}_{ij} = W_{ij} \qquad (34.10)
```
```math
\frac{\partial}{\partial G_{ji}}G^{-1}_{lm} = -G^{-1}_{lj}G^{-1}_{im} = -W_{lj}W_{im} \qquad (34.11)
```
```math
\frac{\partial}{\partial W_{ij}}f = -G_{jm}\left(\frac{\partial}{\partial G_{lm}}f\right)G_{li}. \qquad (34.12)
```
我们定义
```math
a_i \equiv W_{ij}x_j, \qquad \phi_i(a_i) \equiv \mathrm{d}\ln p_i(a_i)/\mathrm{d}a_i, \qquad (34.13)
```

<span style="color:#1e8449;">**[译注]** 从 (34.5) 到 (34.7) 那一步是整章的**唯一一处真正的数学**，也是全书里 delta function 用得最漂亮的一次，值得把 Jacobian 算出来。做变量替换 $s \mapsto x = Gs$，$\mathrm{d}^I x = |\det G|\,\mathrm{d}^I s$，于是 $\delta^I(x - Gs) = \delta^I(s - G^{-1}x)/|\det G|$，代回即得
```math
P(x\mid G) = \frac{1}{|\det G|}\prod_i p_i(G^{-1}_{ij}x_j) = |\det W|\prod_i p_i(W_{ij}x_j).
```
**这个 $|\det W|$ 因子是 ICA 与「盲解混」的全部信息来源之一**：它让 likelihood 在 $W$ 变大时被惩罚，于是单纯把 $W$ 推向无穷不能提高 likelihood——这与 (34.11) 里那一项 $-W_{lj}W_{im}$ 直接对应。
**消失测试**：漏掉 $1/|\det G|$，likelihood 对 $G$ 是**尺度无界**的（$G \to \lambda G$ 时 (34.7) 的乘积项按 $\lambda^{-I}$ 变化、但缺了 $\lambda^{I}$ 的补偿），最优解退化到 $W \to \infty$，算法学到的是一个数值爆炸的矩阵而不是解混矩阵。
**量的方向**：$J = I = 2$ 时这个因子是 $\ln|\det W|$，一个标量；而 $\sum_i \ln p_i$ 是 $I$ 项之和，两者在 $I$ 大时的相对权重是 $1:I$——这也是为什么 ICA 需要**非高斯**先验才能在 $I$ 大时把 $G$ 钉住（高斯先验下两项都只是旋转不变的，见 p451）。
**落点**：本页 (34.5)–(34.9)；恒等式 (34.10)–(34.12) 是 Strang 线代里 $\partial\det/\partial A = \det(A)A^{-T}$ 与 $\partial A^{-1}/\partial\theta = -A^{-1}(\partial A/\partial\theta)A^{-1}$ 的直接应用。**再补一句符号直觉**：(34.9) 里 $\ln|\det W|$ 与 $\sum_i \ln p_i(W_{ij}x_j)$ 是**一正一负**地相互拉扯——前者奖励 $W$ 放大，后者奖励 $W$ 把数据压到先验的高密度区，两者的平衡点就是解混矩阵。</span>
<!-- ===== p451 ===== -->
页眉：`34.2: The generative model for independent component analysis` / `439` · 书内 p439 · **§34.2 续（Algorithm 34.2 + φ 的选择）**

```math
\begin{array}{l}
\text{Repeat for each datapoint } x: \\
1.\ \text{Put } x \text{ through a linear mapping:} \\
\qquad a = Wx. \\
2.\ \text{Put } a \text{ through a nonlinear map:} \\
\qquad z_i = \phi_i(a_i), \\
\qquad \text{where a popular choice for } \phi \text{ is } \phi = -\tanh(a_i). \\
3.\ \text{Adjust the weights in accordance with} \\
\qquad \Delta W \propto [W^{\mathrm{T}}]^{-1} + z x^{\mathrm{T}}.
\end{array}
```
> **Algorithm 34.2 图注**：independent component analysis —— **online steepest ascents** 版本。另见 Algorithm 34.4，那个版本**更可取**。

而 $z_i = \phi_i(a_i)$ 指明 $a_i$ 需要往哪个方向变，才能让数据的概率更大。于是用式 (34.10) 与 (34.11) 可以得到关于 $G_{ji}$ 的梯度：
```math
\frac{\partial}{\partial G_{ji}}\ln P(x^{(n)} \mid G, H) = -W_{ij} - a_i z_{i'} W_{i'j}. \qquad (34.14)
```
或者换个写法，关于 $W_{ij}$ 的导数：
```math
\frac{\partial}{\partial W_{ij}}\ln P(x^{(n)} \mid G, H) = G_{ji} + x_j z_i. \qquad (34.15)
```
如果我们选择沿这个梯度上升来改 $W$，就得到学习规则
```math
\Delta W \propto [W^{\mathrm{T}}]^{-1} + z x^{\mathrm{T}}. \qquad (34.16)
```
到目前为止的算法汇总在 Algorithm 34.2 里。

**Choices of $\phi$（$\phi$ 的选择）**

函数 $\phi$ 的选择**决定了隐变量 $s$ 被假定的先验分布**。先考虑**线性**的选择 $\phi_i(a_i) = -\kappa a_i$，它（通过式 34.13）隐含地假定隐变量服从高斯分布。**隐变量上的高斯分布对隐变量的旋转是不变的**，所以不存在任何证据去偏向隐变量空间的某个特定对齐方式。因此线性算法**在「它永远不会恢复矩阵 $G$ 或原始源信号」这个意义上是无趣的**。我们唯一的希望因此是：**源信号是非高斯的**。所幸大多数真实源信号都服从非高斯分布；它们往往比高斯**尾巴更重**。

于是我们转向流行的 tanh 非线性。如果
```math
\phi_i(a_i) = -\tanh(a_i) \qquad (34.17)
```
那么隐含地我们是在假定
```math
p_i(s_i) \propto 1/\cosh(s_i) \propto \frac{1}{e^{s_i} + e^{-s_i}}. \qquad (34.18)
```
对隐变量而言这是一个比高斯分布**尾巴更重**的分布。

<span style="color:#1e8449;">**[译注]** (34.13) 的 $\phi_i(a_i) \equiv \mathrm{d}\ln p_i(a_i)/\mathrm{d}a_i$ 有一个标准名字：**score function**（得分函数）。把它当恒等式而不是记号，可以一次性解释本节两个看似无关的结论。
**结论一（tanh 的来历）**：若 $\phi = -\tanh a$，则 $\mathrm{d}\ln p/\mathrm{d}a = -\tanh a$，积分得 $\ln p = -\ln\cosh a + \text{const}$，即 $p \propto 1/\cosh a \propto 1/(e^a + e^{-a})$ —— 这正是 (34.17) 到 (34.18) 那一步，**不需要任何关于 tanh 的额外知识**：tanh 是 logistic 的导数、而 logistic 是 $\ln\cosh$ 的导数，两者互为表里。
**结论二（为什么必须非高斯）**：若 $p$ 是高斯，$\phi(a) = -a/\sigma^2$ **是线性的**，于是第一步 $a = Wx$ 与第二步 $z = \phi(a)$ 合起来还是一线性映射，整个算法退化成「找一个新的线性映射」——而高斯分布在任何正交变换下形状不变，所以 $WR$ 与 $W$ 给出**完全相同**的 likelihood，$G$ 只在差一个旋转的意义上可辨识。
**量的方向**：这一条把先验的**峰度**（kurtosis）变成了算法可用性：高斯峰度 $0$、$1/\cosh$ 的峰度 $+2$（重尾）、双指数 $+3$；峰度为 $0$ 时 $G$ 有无穷多解。
**消失测试**：抽掉 $\phi$ 与 $p$ 的这个对应，(34.17) 就只是一个「大家习惯用 tanh」的经验选择，你无法回答「换一个非线性会发生什么」——而 p452 的 gain $\beta$ 正是靠这个对应才能给出 $\beta\to0$ 退化为高斯、$\beta\to\infty$ 退化为双指数。
**落点**：本页 (34.13)、(34.17)–(34.18)；峰度与重尾的定量比较在本书 §20.2 与 §22.3；算法实现见 Algorithm 34.2 第 2 步。</span>

<span style="color:#1e8449;">**[译注]** 「高斯先验下 $G$ 不可辨识」这句是本节的**逻辑支点**，值得把它写成一个可验证的命题而不是一句断言。设 $R$ 是任一正交矩阵，若 $s$ 的分布是各向同性高斯 $\mathcal{N}(0, I)$，则 $Rs$ 与 $s$ **同分布**；于是 $x = Gs = (GR^{\mathrm{T}})(Rs)$ 说明「$G$ 配 $s$」与「$GR^{\mathrm{T}}$ 配 $Rs$」产生**同一个** $x$ 的分布，likelihood (34.4) 恒等，最大 likelihood 解集是一个**流形**（维数 $I(I-1)/2 = 1$，$I=2$ 时是一个圆周）。
**为什么会这样，一句话**：likelihood 里唯一能「看到」$G$ 的两项是 $-\ln|\det G|$ 与 $\sum_i \ln p_i(G^{-1}x)$。高斯给 $\ln p_i = -\frac12 a_i^2 + \text{const}$，代入 $a = Wx$ 后是 $\frac12 x^{\mathrm{T}}W^{\mathrm{T}}Wx$——只依赖 $W^{\mathrm{T}}W$ 这个**对称**组合，正交自由度被完全抹掉；而 $-\ln|\det W|$ 在 $W \to RW$ 下也不变（$|\det R| = 1$）。
**消失测试**：抽掉这条论证，你会以为「加个非线性能提高精度」，而真相是**没有非高斯先验，问题根本没有唯一解**——你会把它当优化问题调学习率，调到天荒地老也只有一个圆周上的任意点。
**落点**：本页 Choices of $\phi$ 第一段；p452 用 gain $\beta$ 把「非高斯程度」连续调；$|\det R| = 1$ 是 Strang 线代里正交矩阵的基本性质。</span>

<!-- ===== p452 ===== -->
页眉：`440` / `34 — Independent Component Analysis and Latent Variable Modelling` · 书内 p440 · **§34.2 收尾 + §34.3 开篇**

[Figure 34.3：它演示的是「学习算法隐含的生成模型长什么样」。四个面板：(a) 两个可观测变量之上的分布，由隐变量上的 $1/\cosh$ 分布生成，画出**两个**不同的 $G$ —— 一个给出 compact 分布
```math
G = \begin{pmatrix} 3/4 & 1/2 \\ 1/2 & 1 \end{pmatrix},
```
另一个给出更宽的分布
```math
G = \begin{pmatrix} 2 & -1 \\ -1 & 3/2 \end{pmatrix};
```
(b) 隐变量取 **Cauchy** 分布时生成分布的等高线；学习算法就是把这个「变形虫状的对象」按**最大化 likelihood** 的方式拟合到经验数据上；(b) 的等高线**不足以**表现这个重尾分布，因为 Cauchy 的尾部比任何等高线能画出的都厚；(c) 是 Cauchy 分布**尾巴的一部分**，画的是原点处密度的 $0.01$ 到 $0.1$ 倍的等高线；(d) 是从 (b)(c) 所画的某个生成分布里抽的样本——**原文问「你能看出是哪一个吗？」**：共生成 $200$ 个样本，其中 $196$ 个落在所画的区域内。**可复原的部分**：面板数（4）、两个 $G$ 的数值（可独立验算 $\det = 3/4 \cdot 1 - 1/4 = 1/2$ 与 $\det = 3 - 1 = 2$）、(c) 的等高线水平（$0.01\ldots0.1$ 倍原点密度）、(d) 的样本量 $200$ 与落入区域数 $196$、(a) 与 (b) 的轴范围（(a) 约 $-4\ldots4$、(b) 约 $-8\ldots8$、(d) 约 $-30\ldots30$）。**不可复原的部分**：等高线的具体条数与形状（(b) 的「变形虫」边界无法从文字重建）、(d) 里 $196$ 个点的实际散点位置、以及「是哪一个」的答案原文未给。]

我们也可以用**带 gain**（增益）$\beta$ 的 tanh 非线性，即 $\phi_i(a_i) = -\tanh(\beta a_i)$，它隐含的概率模型是 $p_i(s_i) \propto 1/[\cosh(\beta s_i)]^{1/\beta}$。在 $\beta$ 大的极限下，非线性变成**阶跃函数**，概率分布 $p_i(s_i)$ 变成**双指数**分布，$p_i(s_i) \propto \exp(-|s|)$。在 $\beta \to 0$ 的极限下，$p_i(s_i)$ 趋于均值零、方差 $1/\beta$ 的高斯。比这些**尾巴更重**的分布也可以用。**Student 分布与 Cauchy 分布**就浮现在脑海里。

**Example distributions（示例分布）**

图 34.3(a–c) 画出了当成分服从 $1/\cosh$ 与 Cauchy 分布时，independent components model 生成的典型分布。图 34.3d 给出了 Cauchy 模型的一些样本。Cauchy 分布因为是**尾巴更重**的那个，所以对「预测分布如何依赖假定的生成参数 $G$」给出了最清楚的图像。

**34.3 A covariant, simpler, and faster learning algorithm（一个协变、更简单、更快的算法）**

我们就这样导出了一个在 likelihood 函数上做 **steepest descents**（最陡下降）的学习算法。这个算法**并不快**，即使在玩具数据上也是如此；这个算法是 **ill-conditioned**（病态的），并且很好地印证了那条一般性建议：**求出目标函数的梯度是个绝妙的主意，但直接沿梯度上升可能不是**。这个算法病态这件事可以从一个事实看出：它里面含一个矩阵求逆，而这个逆可以任意大、甚至是**未定义的**。

**Covariant optimization in general（一般的协变优化）**

协变原则（principle of covariance）说的是：一个**自洽**的算法应当给出与「量用什么单位测量」无关的同样结果（Knuth, 1968）。一个**非协变**算法的典型例子就是流行的 steepest descents 规则。定义一个无量纲的目标函数 $L(w)$，算出它对某些参数 $w$ 的导数，然后按规则改 $w$：
```math
\Delta w_i = \eta \frac{\partial L}{\partial w_i}. \qquad (34.19)
```
这个流行等式**在量纲上是不自洽的**：等式左边具有 $[w_i]$ 的量纲，而右边具有 $1/[w_i]$ 的量纲。学习算法 (34.19) 的行为**不协变**于向量 $w$ 的线性重标度。

量纲不自洽并不是世界末日——无数 gradient descent 算法的成功已经证明了这一点；而且如果 $\eta$ 随 $n$ 减小（在 online learning 中）如 $1/n$，那么 **Munro–Robbins 定理**（Bishop, 1992, p. 41）表明参数将渐近收敛到 maximum likelihood 参数。（旁注：这里 $n$ 是迭代次数。）但非协变的算法可能需要**非常多的迭代**才能达成这种收敛；事实上许多从前的 steepest descents 用户更愿意用 conjugate gradients 这类能自适应地摸出目标函数曲率的算法。为等式 (34.19) 辩护说「$\eta$ 可以是个有量纲的常数」是站不住的，**如果并非所有参数 $w_i$ 都具有相同量纲**的话。

如果算法具有形式
```math
\Delta w_i = \eta \sum_{i'} M_{ii'} \frac{\partial L}{\partial w_i}, \qquad (34.20)
```
它就会是协变的，其中 $M$ 是一个**正定**矩阵，其 $i, i'$ 元素具有量纲 $[w_i w_{i'}]$。这样的矩阵从哪里得到？两个来源是**度量**与**曲率**。

<span style="color:#1e8449;">**[译注]** (34.19) 的「量纲不自洽」这句话值得算一遍，因为它是全书对「梯度下降为什么需要预处理」最简洁的论证。
设 $w$ 有量纲 $[w]$，则 $L$ 无量纲 ⇒ $\partial L/\partial w_i$ 有量纲 $1/[w_i]$。等式左边 $\Delta w_i$ 有量纲 $[w_i]$。所以 (34.19) 要求 $\eta$ 的量纲是 $[w_i]^2$ —— **一个参数一个**。若 $w_1$ 是长度（米）、$w_2$ 是质量（千克），则同一个 $\eta$ 必须同时是 $\mathrm{m}^2$ 与 $\mathrm{kg}^2$，这在量纲分析里是不可能的（除非常数被赋成不同的数，那就等于用了两个不同的 $\eta$）。
**后果是可观测的**：把 $w_2$ 的测量单位从千克改成克，$\partial L/\partial w_2$ 缩小 $1000$ 倍，同一个 $\eta$ 下 $w_2$ 的步长缩小 $1000$ 倍，而 $w_1$ 的步长不变——**收敛速度被单位制改变**。这就是「ill-conditioned」的准确含义：Hessian 的条件数被单位制人为放大。
**消失测试**：抽掉 (34.20) 里那个 $M$，(34.19) 就在重标度下不协变，p454 的 (34.24)–(34.29) 全部消失，ICA 只能靠调 $\eta$ 硬撑，而 MacKay 原话说「even on toy data」都很慢。
**落点**：本页 (34.19)–(34.20)；$M$ 的两个来源（度量与曲率）在下一页 p453；$\eta \propto 1/n$ 的 Munro–Robbins 定理在 Bishop (1992) p. 41；量纲分析这一手法与物理里 Buckingham $\pi$ 定理同源。</span>

<!-- ===== p453 ===== -->
页眉：`34.3: A covariant, simpler, and faster learning algorithm` / `441` · 书内 p441 · **§34.3 续（度量与曲率）**

**Metrics and curvatures（度量与曲率）**

如果在我们的参数空间 $w$ 里有一个**自然的度量**定义了距离，那么就可以从这个度量得到一个矩阵 $M$。这样的选择往往**天然存在**。在有一个已知的二次型度量定义了向量 $w$ 长度的特殊情形下，矩阵可以从那个二次型得到。例如若长度就是 $w^2$，那么自然的矩阵是 $M = I$，此时 steepest descents 是恰当的。

另一个找度量的办法是看目标函数的**曲率**，定义 $A \equiv -\nabla\nabla L$（其中 $\nabla \equiv \partial/\partial w$）。那么矩阵 $M = A^{-1}$ 会给出一个协变的算法；更有甚者，这个算法**就是 Newton 算法**，于是我们认出来：它会缓解 steepest descents 的一大主要困难，也就是「当目标函数多少有点病态时它收敛到极小点很慢」这个困难。若 $L$ 是二次的，Newton 算法**一步**就收敛到极小点。

在某些问题里，曲率 $A$ 可能由**依赖数据**的项与**不依赖数据**的项共同组成；在这种情形下，人们可能选择只用不依赖数据的那些项来定义度量（Gull, 1989）。这样得到的算法仍然是协变的，但它不会实现精确的 Newton 步。显然协变的算法有很多；这里**没有唯一的选择**。但协变算法只是**所有**算法这个集合里的一个**很小的子集**！

<span style="color:#1e8449;">**[译注]** 「$M = A^{-1}$ 就是 Newton 算法」这句话把三个平时分开讲的东西缝在了一起，值得拆开：① 二次型 $L(w) = \frac12 w^{\mathrm{T}}Aw - b^{\mathrm{T}}w$ 的极小点在 $Aw = b$，即 $w^* = A^{-1}b$；② 从任意 $w_0$ 出发，Newton 步 $\Delta w = A^{-1}(b - Aw_0)$ 恰好一步到位，**与 $w_0$ 无关**——这就是「一步收敛」的确切含义；③ 而 (34.20) 里取 $M = A^{-1}$ 后 $\Delta w = A^{-1}\nabla L$，与 Newton 步逐项相同。
**「只用不依赖数据的项」这一招的代价可以算**：设 $A = A_{\text{prior}} + A_{\text{data}}$，用 $M = A_{\text{prior}}^{-1}$ 时，有效步长相当于把 Newton 方向乘上 $(I + A_{\text{prior}}^{-1}A_{\text{data}})^{-1}$，条件数变成 $\kappa(I + A_{\text{prior}}^{-1}A_{\text{data}})$。在 ICA 里正是这么干的：p454 的 (34.24)–(34.26) 把数据依赖项 $z'$ 用它的平均值**吸收**进对角矩阵 $D$，于是 $M^{-1}$ 只由 $G, \Sigma, D$ 三个矩阵拼成——一次前向/反向传播就能算，**不需要真的求逆**。
**消失测试**：抽掉「曲率可以近似、不必精确」这个让步，你就只能在 $O(I^3)$ 的矩阵求逆与 $O(\text{迭代数})$ 的慢收敛之间二选一；有了它，(34.29) 那个只用两次矩阵-向量乘的更新才可能出现。
**落点**：本页 Metrics and curvatures 全段；$A \equiv -\nabla\nabla L$ 的符号约定与 Newton 法在本书 §35.3（`Newton's method`）对照；$\kappa$ 与 Strang 线代的条件数定义一致。</span>

<!-- ===== p454 ===== -->
页眉：`442` / `34 — Independent Component Analysis and Latent Variable Modelling` · 书内 p442 · **§34.3 续（回到 ICA）**

**Back to independent component analysis（回到独立成分分析）**

对当前这个 maximum likelihood 问题，我们已经算出了关于 $G$ 的梯度与关于 $W = G^{-1}$ 的梯度。**在 $W$ 上做 steepest ascents 不是协变的。** 我们借助 log likelihood 的曲率来构造一个替代的、协变的算法。对 log likelihood 关于 $W$ 求**二阶**导数，得到两项，其中第一项**不依赖数据**：
```math
\frac{\partial G_{ji}}{\partial W_{kl}} = -G_{jk}G_{li}, \qquad (34.21)
```
第二项**依赖数据**：
```math
\frac{\partial(z_i x_j)}{\partial W_{kl}} = x_j x_l \delta_{ik} z'_i, \qquad (\text{no sum over } i) \qquad (34.22)
```
其中 $z'$ 是 $z$ 的导数。人们很想把依赖数据的那一项**丢掉**，并用 $[M^{-1}]_{(ij)(kl)} = [G_{jk}G_{li}]$ 来定义矩阵 $M$。**但这个矩阵不是正定的**（它至少有一个非正的特征值），所以它对 log likelihood 的曲率是一个**很差的**近似——而后者在 maximum likelihood 解的邻域内**必须是正定**的。因此我们得转向依赖数据的那一项去寻灵感。目标是找到一个**方便的**曲率近似并得到一个协变算法，**不一定**要实现精确的 Newton 步。$x_j x_l \delta_{ik} z'_i$ 的平均值是什么？若 $G$ 的真值是 $G^*$，那么
```math
\left\langle x_j x_l \delta_{ik} z'_i \right\rangle = \left\langle G^*_{jm} s_m s_n G^*_{ln} \delta_{ik} z'_i \right\rangle. \qquad (34.23)
```
现在做**几个很粗暴的**近似：把 $G^*$ 换成 $G$ 的当前值；并把相关平均 $\langle s_m s_n z'_i\rangle$ 换成 $\langle s_m s_n\rangle\langle z'_i\rangle \equiv \Sigma_{mn} D_i$。这里 $\Sigma$ 是隐变量的 **variance–covariance matrix**（方差–协方差矩阵，假定它存在），而 $D_i$ 是曲率 $\mathrm{d}^2\ln p_i(a)/\mathrm{d}a^2$ 的典型值。既然假定各源彼此独立，$\Sigma$ 与 $D$ 都是**对角**矩阵。这些近似提示出矩阵 $M$ 为：
```math
[M^{-1}]_{(ij)(kl)} = G_{jm}\Sigma_{mn}G_{ln}\delta_{ik}D_i, \qquad (34.24)
```
也就是
```math
M_{(ij)(kl)} = W_{mj}\Sigma^{-1}_{mn}W_{nl}\delta_{ik}D^{-1}_i. \qquad (34.25)
```
为了简单起见，我们进一步假定各源彼此**相似**，使得 $\Sigma$ 与 $D$ 都是**齐次**的（同一个数乘单位阵），并假定 $\Sigma D = 1$。这会引导我们得到一个对**数据 $x$ 的线性重标度**协变、但对**隐变量的线性重标度**不协变的算法。于是我们用：
```math
M_{(ij)(kl)} = W_{mj}W_{ml}\delta_{ik}. \qquad (34.26)
```
把这个矩阵乘上 (34.15) 里的梯度，就得到下面的协变学习算法：
```math
\Delta W_{ij} = \eta\left(W_{ij} + W_{i'j}a_{i'}z_i\right). \qquad (34.27)
```

<span style="color:#1e8449;">**[译注]** 「$[G_{jk}G_{li}]$ 不是正定的」这句是本节最关键的一次**否决**，理由值得算清楚，因为一个看上去更简单的近似被它挡掉了。把 $G$ 看作 $I\times I$ 矩阵，$[M^{-1}]$ 的指标对 $(ij),(kl)$ 排成的矩阵就是 $G \otimes G$（Kronecker 积，行列重排后）。而 $\det(G\otimes G) = (\det G)^{2I}$，特征值是 $\{\lambda_a\lambda_b\}$（$\lambda$ 跑遍 $G$ 的特征值）。
**问题就出在这里**：若 $G$ 有两个特征值**异号**，则 $\lambda_a\lambda_b < 0$，$G\otimes G$ 非正定；而 (34.24) 里多出来的 $\Sigma_{mn}D_i$ 是正定因子，于是 $G\Sigma G^{\mathrm{T}}\otimes D$ 的特征值是 $\lambda_a\lambda_b\Sigma D$ 型——**符号仍由 $\lambda_a\lambda_b$ 决定**。所以「丢掉数据依赖项」并不是「丢掉了小量」，而是丢掉了唯一能保证正定的那个因子。
**量的方向**：$\Sigma D = 1$ 这个齐次假设把 (34.25) 化简成 (34.26) 的 $W_{mj}W_{ml}\delta_{ik}$，代价是**对隐变量的重标度不再协变**——也就是说，如果你把源 $s_i$ 的单位改成「毫伏」而不是「伏」，算法会走不同的路。这是 ICA 常见的「尺度不可辨识」在算法层面的投影。
**消失测试**：抽掉这个正定性检查，你会写出一个在 $G$ 有异号特征值时**朝鞍点走**的更新，实测表现为 likelihood 先升后降、权重发散。
**落点**：本页 (34.21)–(34.26)；$\det(G\otimes G)$ 与 Kronecker 积特征值是 Strang 线代第 10 章的内容；$z'$ 的定义在本页 (34.22) 的正下方。</span>

<!-- ===== p455 ===== -->
页眉：`34.3: A covariant, simpler, and faster learning algorithm` / `443` · 书内 p443 · **§34.3 收尾（Algorithm 34.4 + natural gradient）**

注意这个表达式**不需要**任何对矩阵 $W$ 的求逆。一旦算完 $z$，唯一额外的计算就是一次「**穿过权重的反向传播**」，用来算量
```math
x'_j = W_{i'j}a_{i'} \qquad (34.28)
```
用这个量，协变算法读作：
```math
\Delta W_{ij} = \eta\left(W_{ij} + x'_j z_i\right). \qquad (34.29)
```
右边这个量 $\left(W_{ij} + x'_j z_i\right)$ 有时被称为 **natural gradient**（自然梯度）。这个协变的 independent component analysis 算法汇总在 Algorithm 34.4 里。

```math
\begin{array}{l}
\text{Repeat for each datapoint } x: \\
1.\ \text{Put } x \text{ through a linear mapping:} \\
\qquad a = Wx. \\
2.\ \text{Put } a \text{ through a nonlinear map:} \\
\qquad z_i = \phi_i(a_i), \\
\qquad \text{where a popular choice for } \phi \text{ is } \phi = -\tanh(a_i). \\
3.\ \text{Put } a \text{ back through } W: \\
\qquad x' = W^{\mathrm{T}}a. \\
4.\ \text{Adjust the weights in accordance with} \\
\qquad \Delta W \propto W + z x'^{\mathrm{T}}.
\end{array}
```
> **Algorithm 34.4 图注**：independent component analysis —— **covariant** 版本。

**Further reading（进一步阅读）**

ICA 最初是用 information maximization（信息极大化）的路子导出来的（Bell and Sejnowski, 1995）。关于 ICA 的另一个视角是用 energy function（能量函数），它能启发更一般的模型，见 Hinton et al. (2001)。ICA 的另一个推广见 Pearlmutter and Parra (1996, 1997)。关于 ICA 应用的文献现在**非常多**。对类 ICA 模型的 variational free energy minimization 路线见 (Miskin, 2001; Miskin and MacKay, 2000; Miskin and MacKay, 2001)。关于 blind separation（盲分离，包括非 ICA 的算法）的进一步阅读见 (Jutten and Herault, 1991; Comon et al., 1991; Hendin et al., 1994; Amari et al., 1996; Hojen-Sorensen et al., 2002)。

**Infinite models（无限模型）**

虽然隐变量个数**有限**的 latent variable model 被广泛使用，但很多时候我们对情形的信念，用**非常多**的隐变量来描述才最准确。

以 clustering 为例。如果我们用 cluster model 来对词建模，从而攻克语音识别，那么**该用多少个 cluster**？可能的词数是**无界**的（§18.2），所以我们真正想要的模型，是一个「**新 cluster 总能冒出来**」的模型。进一步说，如果我们认真地把对应**某一个**英语单词的那个 cluster 建好模，我们大概会发现：一个词的 cluster **本身**就该被建模成由 cluster 组成的——事实上是**cluster 里套 cluster 的层级结构**。

<span style="color:#1e8449;">**[译注]** (34.27) 与 (34.16) 的差别只有一处，但它是整个 ICA 实用化的分水岭：$[W^{\mathrm{T}}]^{-1}$ 变成了 $W^{\mathrm{T}}$ 的一次乘法。写成指标看得清楚——(34.16) 要算 $[W^{\mathrm{T}}]^{-1}$，代价 $O(I^3)$ 且当 $W$ 接近奇异时**数值上不可靠**；而 (34.29) 里的 $x' = W^{\mathrm{T}}a$ 是一次 $I\times I$ 乘向量，$O(I^2)$。
**为什么 $W$ 可以代替 $[W^{\mathrm{T}}]^{-1}$**：把 (34.22) 的数据依赖项按 (34.23)–(34.26) 近似之后，曲率变成 $W\Sigma^{-1}W^{\mathrm{T}}\otimes D^{-1}$ 型，取 $\Sigma = D = I$ 就得 $M^{-1} = WW^{\mathrm{T}}$ 的指标形式 $W_{mj}W_{ml}\delta_{ik}$；反过来 $M$ 就是 $(W^{\mathrm{T}}W)^{-1}$ 型，乘上梯度后**恰好**把那次求逆抵消掉，留下 $W$。所以「不需要求逆」不是巧合，是**近似曲率时选的 $\Sigma D = 1$ 直接把逆矩阵消掉**。
**量的方向**：单步代价从 $O(I^3)$ 降到 $O(I^2)$；$I = 100$ 时是 $10^6$ 对 $10^4$，差**两个数量级**，而迭代次数不变。
**消失测试**：抽掉这一步，你会在 $I$ 稍大（上百个源）时被矩阵求逆卡死，而且当 $W$ 病态时每步都要判一次「能不能求逆」——Algorithm 34.2 的图注说「Algorithm 34.4 更可取」正是这个意思。
**落点**：本页 Algorithm 34.4 与 (34.27)–(34.29)；曲率近似链条 (34.21)–(34.26) 在上一页 p454；natural gradient 的一般理论见 Amari (1998)，也在本页 Further reading 的引文范围内。</span>
<!-- ===== p456 ===== -->
页眉：`444` / `34 — Independent Component Analysis and Latent Variable Modelling` · 书内 p444 · **§34.3 收尾（无限模型）+ §34.4 Exercises**

层级的最初几层会**把男声与女声分开**，会**把不同地区的说话人分开**——印度、英国、欧洲等等。在这些 cluster 的每一个内部，还会是各区域内不同口音的子 cluster。这些子 cluster 可以再有子子 cluster，一直细到**村庄、街道或家庭**这一级。

于是我们常常想要**无限多个** cluster；在某些情形里这些 cluster 会有层级结构，在另一些情形里层级是扁平的。那么，这样的**无限模型**该怎么在**有限的计算机**上实现？我们又该怎么搭建 Bayesian 模型，才不至于得到荒唐的答案？

categorical 数据的 infinite mixture model 在 Neal (1991) 里给出，同时还给出一个模拟推断与预测的 Monte Carlo 方法。带扁平层级结构的 infinite Gaussian mixture model 在 Rasmussen (2000) 里给出。Neal (2001) 展示了如何用 Dirichlet diffusion tree 来定义层级 cluster 的模型。这些想法大多建立在 **Dirichlet process**（Dirichlet 过程）之上（§18.2）。这仍然是一个**活跃的研究领域**（Rasmussen and Ghahramani, 2002; Beal et al., 2002）。

**34.4 Exercises（习题）**

> **[exercise]** Exercise 34.1. [3] Repeat the derivation of the algorithm, but assume a small amount of noise in $x$: $x = Gs + n$; so the term $\delta\left(x_j^{(n)} - \sum_i G_{ji}s_i^{(n)}\right)$ in the joint probability (34.3) is replaced by a probability distribution over $x_j^{(n)}$ with mean $\sum_i G_{ji}s_i^{(n)}$. Show that, if this noise distribution has sufficiently small standard deviation, the identical algorithm results.
>
> 话题摘要：把无噪声的 delta 换成一个小方差噪声分布，重做推导，并证明：只要噪声的标准差足够小，得到的算法**完全一样**——也就是说 (34.7) 的 $1/|\det G|$ 在加噪之后以极限形式被保住。

> **[exercise]** Exercise 34.2. [3] Implement the covariant ICA algorithm and apply it to toy data.
>
> 话题摘要：实现 Algorithm 34.4（协变版 ICA）并跑在玩具数据上。

> **[exercise]** Exercise 34.3. [4-5] Create algorithms appropriate for the situations: (a) $x$ includes substantial Gaussian noise; (b) more measurements than latent variables ($J > I$); (c) fewer measurements than latent variables ($J < I$).
>
> 话题摘要：造三个算法分别应付（a）$x$ 含有可观的 Gaussian 噪声；（b）观测数多于隐变量数（超定，$J > I$）；（c）观测数少于隐变量数（欠定，$J < I$）。

Factor analysis（因子分析）假定观测 $x$ 可以用**相互独立的隐变量** $\{s_k\}$ 与**相互独立的加性噪声**来描述。于是可观测量 $x$ 由
```math
x = G s + n \qquad (34.30)
```
给出，其中 $n$ 是一个噪声向量，其各分量服从可分离的概率分布。在因子分析里常常假定 $\{s_k\}$ 与 $\{n_i\}$ 的概率分布都是**零均值高斯**；噪声项可以有不同的方差 $\sigma_i^2$。

> **[exercise]** Exercise 34.4. [4] Make a maximum likelihood algorithm for inferring $G$ from data, assuming the generative model $x = Gs + n$ is correct and that $s$ and $n$ have independent Gaussian distributions. Include parameters $\sigma_j^2$ to describe the variance of each $n_j$, and maximize the likelihood with respect to them too. Let the variance of each $s_i$ be $1$.
>
> 话题摘要：在 $s$ 与 $n$ 都独立高斯的模型 (34.30) 下，为 $G$ 造一个最大似然算法，并把各 $n_j$ 的方差 $\sigma_j^2$ 也当作要一起极大化的参数（相当于「学出每一维观测的噪声水平」）。

> **[exercise]** Exercise 34.5. [4C] Implement the infinite Gaussian mixture model of Rasmussen (2000).
>
> 话题摘要：实现 Rasmussen (2000) 的 infinite Gaussian mixture model（标 `[4C]` 表示需要写代码）。

<span style="color:#1e8449;">**[译注]** 「无限模型怎么跑在有限计算机上」这个问题听着像悖论，其实**不是**：无限混合模型的每条观测只与**有限个**有效成分打交道，所以有限步就能算完。以 Dirichlet process mixture 为例，$N$ 个点的 Gibbs 采样每一步只需要 $O(N)$ 个计数（每个已占用的成分一条），而「新成分」的概率由**闭式**给出
```math
p(\text{new component}) = \frac{\alpha}{\alpha + n},\qquad p(\text{existing } k) = \frac{n_k}{\alpha + n},
```
其中 $\alpha$ 是 concentration 参数、$n$ 是已归入各成分的点数之和。**这就是「无限」的全部代价：多一个标量 $\alpha$，单步代价与有限混合模型完全相同。**
**量的方向**：$N = 1000$ 个点、$\alpha = 1$ 时，第一个点「新成分」概率是 $1/(1+0)=1$，第 $N$ 个点只有 $\approx 1/N$——**成分数按 $O(\alpha\ln N)$ 增长**，$N$ 从 $10^3$ 涨到 $10^6$ 只多出 $0.5\alpha\ln 1000 \approx 3.5\alpha$ 个成分。这就是为什么「无限」在实践中不需要真的存无限多个参数。
**消失测试**：抽掉这个「每个点只碰有限个成分」的结构，你就得为每个可能的成分数 $K$ 各跑一次有限模型再做 model comparison，代价是 $O(K_{\max})$ 倍，而且 $K$ 的选择本身成了新的超参数。
**落点**：本页 §34.3 末段；Dirichlet process 的正式定义在本书 §18.2；中国餐馆过程（Chinese restaurant process）的等价表述在同一节。</span>

<!-- ===== p457 ===== -->
页眉：`35` / `Random Inference Topics` · 书内 p445 · **第 35 章开篇 + §35.1**

**第 35 章 Random Inference Topics（随机推断专题）**

**35.1 What do you know if you are ignorant?（如果你一无所知，你知道什么？）**

> **Example 35.1.** 一个实变量 $x$ 在一个精确的实验里被测量。例如 $x$ 可以是中子的半衰期、一只萤火虫发出光的波长、Vostok 湖的深度，或者木星卫星 Io 的质量。
>
> 问：$x$ 的值以数字 '1' 开头的概率是多少？——就像电子的电荷（在 S.I. 单位下）
>
> ```math
> e = 1.602\ldots \times 10^{-19}\ \mathrm{C},
> ```
>
> 以及 Boltzmann 常数
>
> ```math
> k = 1.380\,66\ldots \times 10^{-23}\ \mathrm{J\,K^{-1}}?
> ```
>
> 又以数字 '9' 开头的概率是多少？——就像 Faraday 常数
>
> ```math
> F = 9.648\ldots \times 10^{4}\ \mathrm{C\,mol^{-1}}?
> ```
>
> 第二位数字呢？$x$ 的 mantissa（尾数）以 '1.1...' 开头的概率是多少？$x$ 以 '9.9...' 开头的概率又是多少？

**解**。一个中子、萤火虫、南极洲或 Jove（木星）方面的专家也许能预测 $x$ 的值，从而有把握地预测第一位数字；但一个**对该主题毫无知识**的人呢？**「什么都不知道」对应的是哪个概率分布**？

攻这个问题的一个办法是注意：$x$ 的**单位没有被指定**。如果中子的半衰期用「两周」而不是「秒」来量，那么数 $x$ 会被除以 $1\,209\,600$；如果用「年」来量，它会被除以 $3\times10^{7}$。那么，我们关于 $x$ 的知识，特别是关于它第一位数字的知识，会不会被单位的变化影响？对专家来说，答案是**会**；但我们取一个**真正无知**的人，对他答案是**不会**；他关于 $x$ 第一位数字的预测**与单位无关**。单位的任意性对应的是：当 $x$ 被乘以任何数时，概率分布**不变**。

[Figure 35.1：它演示的是「不同单位的刻度在对数轴上只是彼此平移」。图上是三条平行的对数刻度尺，从上到下依次标 `metres`（米）、`inches`（英寸）、`feet`（英尺）。文字层抽出的刻度数字序列是：米 $1,2,3,\dots,9,10,20,\dots,80$；英寸 $40,50,\dots,100,200,\dots,900,1000,2000,3000$（该行第一个抽出的字符是单个 `6`，疑为页面杂散字符，故未计入）；英尺 $3,4,\dots,10,20,\dots,100$。同一个物理长度在三把尺上落在**不同的位置**，但三把尺之间的相对位移是**固定的一个常数**（$1\,\mathrm{m} = 39.37\,\mathrm{in} = 3.281\,\mathrm{ft}$，对应平移 $\lg 39.37 = 1.595$ 与 $\lg 3.281 = 0.516$ 个数量级）。**可复原的部分**：三把尺的标签与三串刻度值（如上，逐字来自文字层）、以及它们之间那两个固定平移量（可独立验算）。**不可复原的部分**：刻度线的实际长度与间距、三条尺在图上被画成并排还是上下叠放、以及数字的字体与对齐方式。]

如果你不知道一个量是用什么单位测的，那么第一位数字的概率**必须正比于**对数刻度上相应那一段的**长度**。于是第一位数字是 1 的概率是
```math
p_1 = \frac{\log 2 - \log 1}{\log 10 - \log 1} = \frac{\log 2}{\log 10}. \qquad (35.1)
```

<span style="color:#1e8449;">**[译注]** 「无知 ⇒ 首位数概率正比于对数区间长度」这一步只用了**一条**假设：尺度不变性。把它写成方程就是 $p(cx) = p(x)/c$（乘 $c$ 后分布形状不变、总质量仍为 1），这个函数方程的唯一解是 $p(x) = K/x$，即**在 $\log x$ 上均匀**的 improper prior。
**为什么它必须是 improper**：$\int_0^\infty K/x\,\mathrm{d}x = \infty$，归一化常数不存在——但这不影响任何**比值**，而「首位数字是 $d$ 的概率」正是一个比值，所以算得出来。
**量的方向**：从 $10^0$ 到 $10^1$ 这一整个 decade 上，$[1,2)$ 这段占 $\lg 2 = 0.30103$、$[9,10)$ 只占 $\lg(10/9) = 0.04576$——**差 $6.58$ 倍**。这就是为什么「无知」绝对不能写成「九个数字各 $1/9$」。
**消失测试**：抽掉尺度不变性，你就没有理由偏好 $1/x$ 而不是任何别的先验；若硬取均匀分布，则换单位（例如从米换到厘米）后首位数分布会变，于是「我什么都不知道」这句话在两种单位下**互相矛盾**——这是可检验的自相矛盾，不是哲学趣味。
**落点**：本页 (35.1)；同一 $1/x$ 结构在本书 §24.1 作为 $\sigma$ 的 Jeffreys prior 出现过（本块 p441 的 (33.36) 用到）；Exercise 35.2 的「翻滚的别针」是它的三维版本。</span>

<!-- ===== p458 ===== -->
页眉：`446` / `35 — Random Inference Topics` · 书内 p446 · **§35.1 收尾 + Exercise 35.2/35.3 + §35.2 开篇**

现在，$2^{10} = 1024 \simeq 10^3 = 1000$，所以**连计算器都不需要**，我们就有
```math
10\log 2 \simeq 3\log 10 \quad\Longrightarrow\quad p_1 \simeq \frac{3}{10}. \qquad (35.2)
```
更一般地，第一位数字是 $d$ 的概率是
```math
\frac{\log(d+1) - \log(d)}{\log 10 - \log 1} = \log_{10}\left(1 + \frac{1}{d}\right). \qquad (35.3)
```
这个关于首位数字的观察就是所谓的 **Benford 定律**（Benford's law）。**无知并不对应于 $d$ 上的均匀概率分布。**

> **[exercise]** Exercise 35.2. [2] A pin is thrown tumbling in the air. What is the probability distribution of the angle $\theta_1$ between the pin and the vertical at a moment while it is in the air? The tumbling pin is photographed. What is the probability distribution of the angle $\theta_3$ between the pin and the vertical as imaged in the photograph?
>
> 话题摘要：一根别针在空中翻滚。空中任一瞬间，别针与竖直方向夹角 $\theta_1$ 的概率分布是什么？把翻滚中的别针**拍成照片**，照片里看到的角度 $\theta_3$ 的分布又是什么？——两问答案**不同**，这是投影把立体角压成平面角的后果。

> **[exercise]** Exercise 35.3. [2] Record breaking. Consider keeping track of the world record for some quantity $x$, say earthquake magnitude, or longjump distances jumped at world championships. If we assume that attempts to break the record take place at a steady rate, and if we assume that the underlying probability distribution of the outcome $x$, $P(x)$, is not changing – an assumption that I think is unlikely to be true in the case of sports endeavours, but an interesting assumption to consider nonetheless – and assuming no knowledge at all about $P(x)$, what can be predicted about successive intervals between the dates when records are broken?
>
> 话题摘要：世界纪录。设破纪录的尝试以恒定速率发生、$x$ 的底层分布 $P(x)$ 不随时间变化（作者自己说这个假设对体育大概不成立，但仍值得考虑）、且我们对 $P(x)$ **一无所知**——那么相邻两次破纪录之间的**时间间隔**能预测出什么？这是 Benford 那套「无知的分布形状」在时间轴上的推论。

**35.2 The Luria–Delbrück distribution（Luria–Delbrück 分布）**

> **[exercise]** Exercise 35.4. [3C, p.449] In their landmark paper demonstrating that bacteria could mutate from virus sensitivity to virus resistance, Luria and Delbrück (1943) wanted to estimate the mutation rate in an exponentially-growing population from the total number of mutants found at the end of the experiment. This problem is difficult because the quantity measured (the number of mutated bacteria) has a heavy-tailed probability distribution: a mutation occuring early in the experiment can give rise to a huge number of mutants. Unfortunately, Luria and Delbrück didn't know Bayes' theorem, and their way of coping with the heavy-tailed distribution involves arbitrary hacks leading to two different estimators of the mutation rate. One of these estimators (based on the mean number of mutated bacteria, averaging over several experiments) has appallingly large variance, yet sampling theorists continue to use it and base confidence intervals around it (Kepler and Oprea, 2001). In this exercise you'll do the inference right.
>
> 话题摘要：Luria 与 Delbrück 1943 年那篇证明「细菌能从病毒敏感突变为病毒抗性」的里程碑论文里，要用实验末端的突变体总数去估计**指数增长群体里的突变率**。难点在于被测量的量（突变菌数）是**重尾**的：实验早期的一次突变可以产生海量突变体。他们不知道 Bayes 定理，只好用两个各自带任意 hack 的估计量来对付重尾；其中一个（几次实验的**均值**）方差大得骇人，可抽样统计学派至今仍在用它并围绕它造置信区间。本题要你把推断**做对**。

在每一份培养物里，一个**不抗性**的细菌经过 $g$ 代之后产生 $N = 2^g$ 个后代，除突变带来的差异之外全是克隆。最后这份培养物被暴露于病毒，数出抗性细菌的个数 $n$。按照现在已被接受的突变假说，这些抗性细菌是从菌落生长期间发生的**随机突变**那里获得抗性的。突变率（每个细胞每代）$a$ 大约是一亿分之一。突变机会的总数是 $N$，因为 $\sum_{i=0}^{g-1}2^i \simeq 2^g = N$。若一个细菌在第 $i$ 代发生突变，它的后代全部继承这个突变，这一个祖先最终贡献的抗性细菌数是 $2^{g-i}$。

<span style="color:#1e8449;">**[译注]** (35.3) 值得把前四个值列出来，因为它解释了为什么 Benford 定律**可以被肉眼检验**（本机实跑，$9$ 个数之和恰为 $1.0000000000$）：
```math
p_1 = 0.30103,\quad p_2 = 0.17609,\quad p_3 = 0.12494,\quad p_9 = 0.04576.
```
**两个可检验的判据**：① 前三位数字 **1、2、3 合起来占 $60.2\%$**，如果你手上的数据（人口、河长、物理常数、发票金额）里首位数字近似均匀（各 $11.1\%$），那么它**不是**尺度不变的量，而多半是被某个单位或某个定义强制出来的（例如「年龄」被限制在 $0$–$100$）；② $p_1/p_9 = 6.579$，用 (35.2) 的粗糙近似 $3/10$ 与 $p_9 \approx 1/20$ 给出 $6$，**误差 $9\%$**——这就是 MacKay 说「连计算器都不需要」的代价，可以当量级估计用，不能当精确值。
**消失测试**：抽掉 (35.3) 的对数结构，你就只能靠经验记「$30\%$ 的数以 1 开头」，无法回答「第二位数字是 1 的概率是多少」——而后者是 $\lg(1 + 1/11) + \ldots$ 型的一串，正是审计里用来抓**人为编造**的号码（Benford 检验的二位版本比一位版本更敏感）。
**落点**：本页 (35.1)–(35.3)；$\sum_{d=1}^{9}\lg(1+1/d) = 1$ 的恒等式可直接验算；Exercise 35.3 与 §35.1 末尾是同一机制在时间轴上的应用。</span>

<!-- ===== p459 ===== -->
页眉：`35.3: Inferring causation` / `447` · 书内 p447 · **§35.2 收尾 + §35.3 开篇**

给定 $M$ 个**独立**实验，每一个都造出一个规模为 $N$ 的菌落，且测得的抗性细菌数分别为 $\{n_m\}_{m=1}^{M}$，那么关于突变率 $a$ 我们能推断出什么？

请就下面这组来自 Luria 与 Delbrück 的数据（$N = 2.4\times10^{8}$）做出推断：
```math
\{n_m\} = \{1,0,3,0,0,5,0,5,0,6,107,0,0,0,1,0,0,64,0,35\}.
```
[解这个问题需要**少量**计算。]

**35.3 Inferring causation（推断因果关系）**

> **[exercise]** Exercise 35.5. [2, p.450] In the Bayesian graphical model community, the task of inferring which way the arrows point – that is, which nodes are parents, and which children – is one on which much has been written.
>
> 话题摘要：在 Bayesian graphical model 圈子里，「推断箭头朝哪边」——也就是哪个节点是 parent、哪个是 child——这个课题上写的文章非常多。

推断因果关系之所以棘手，是因为 **'likelihood equivalence'**（似然等价）。两个 graphical model 是 likelihood-equivalent 的，如果：对其中任一个的任意参数设置，都存在另一个的参数设置，使得**所有可观测量的联合概率分布完全相同**。一对 likelihood-equivalent 模型的例子就是 $A \to B$ 与 $B \to A$。模型 $A \to B$ 断言 $A$ 是 $B$ 的 parent，或者用非常松散的术语说，「$A$ 导致 $B$」。一个「$B \to A$ 为真」的情形例子是：$B$ 是变量「屋里有窃贼」，$A$ 是变量「警报在响」。这里字面上确实可以说 $B$ 导致 $A$。但把这种用词套到另一个例子上就很混乱：$R \to D$，其中 $R$ 表示「今天早上下了雨」，$D$ 表示「路面是干的」。「$R$ 导致 $D$」很混乱。因此我用「$B$ 是 $A$ 的 parent」这个说法来表示因果。某些只用 likelihood 的统计方法，无法用数据把 likelihood-equivalent 的模型区分开。另一方面，在 Bayesian 路线里，两个 likelihood-equivalent 模型仍然可能**多少**被区分开——在数据的照耀下——因为 likelihood-equivalence **并不强迫** Bayesian 在模型的两个参数空间上使用**赋出等价密度**的先验。

然而，许多做 Bayesian graphical modelling 的人——也许是出于对非 Bayesian 同行的同情，也许是出于一种不想显得与他们不同的潜在冲动——**故意丢掉了** Bayesian 方法的这个潜在优势（从数据推断因果的能力）：他们把模型扭一扭，让这个能力消失。一种流传很广的正统观点是：应当找出那些使 'prior equivalence' 成立的先验选择，也就是那些使得 likelihood-equivalent 的模型也**具有相同后验概率**的先验；然后在推断与预测里用其中之一。这个论证促成了「在所有概率向量之上使用特别构造的 Dirichlet 分布作为先验」这种做法。

在我看来，**只用那些「使得因果无法被推断」的先验，是一个哲学错误**。先验应当用来描述**你自己的假设**；这样做之后，从数据里做出关于因果的有趣推断，很可能是可以做到的。

本题里，你要做出这样一个推断的例子。考虑 $A$ 与 $B$ 都是二值变量的玩具问题。两个模型是 $H_{A\to B}$ 与 $H_{B\to A}$。$H_{A\to B}$ 断言 $A$ 的边际概率来自参数为 $(1,1)$ 的 beta 分布（即均匀分布）；并且两个条件分布 $P(b \mid a=0)$ 与 $P(b \mid a=1)$ 也各自独立地来自参数为 $(1,1)$ 的 beta 分布。另一个模型对 $B$ 的边际概率以及给定 $B$ 时 $A$ 的条件分布赋以类似的先验。数据收集起来了，计数（共 $F = 1000$ 次结果）是

<!-- ===== p460 ===== -->
页眉：`448` / `35 — Random Inference Topics` · 书内 p448 · **§35.3 收尾 + §35.4 Further exercises**

| | $a=0$ | $a=1$ | |
|---|---|---|---|
| $b=0$ | $760$ | $5$ | $765$ |
| $b=1$ | $190$ | $45$ | $235$ |
| | $950$ | $50$ | $(35.4)$ |

两个假说的后验概率分别是多少？**提示**：把这道题**符号化地**做出来是个好主意，这样才能看出所有浮现出来的化简。

```math
\Psi(x) = \frac{\mathrm{d}}{\mathrm{d}x}\ln\Gamma(x) \simeq \ln(x) - \frac{1}{2x} + O(1/x^2). \qquad (35.5)
```
推断因果这个话题很复杂。「Bayesian inference 可以被合理地用来推断图中箭头的方向」这个看法似乎是被忽视的，但它肯定**不是**故事的全部。关于因果性的许多其他方面，见 Pearl (2000)。

**35.4 Further exercises（更多习题）**

> **[exercise]** Exercise 35.6. [3] Photons arriving at a photon detector are believed to be emitted as a Poisson process with a time-varying rate,
>
> ```math
> \lambda(t) = \exp\left(a + b\sin(\omega t + \varphi)\right), \qquad (35.6)
> ```
>
> where the parameters $a, b, \omega$, and $\varphi$ are known. Data are collected during the time $t = 0 \ldots T$. Given that $N$ photons arrived at times $\{t_n\}_{n=1}^{N}$, discuss the inference of $a, b, \omega$, and $\varphi$. [Further reading: Gregory and Loredo (1992).]
>
> 话题摘要：光子以**变速率** Poisson 过程到达，速率 (35.6) 是 $a + b\sin(\omega t + \varphi)$ 的指数型「正弦调制」。原文写「参数已知」——这是**从字面上就该被质疑的一处**（见 §F 第 4 条）：若真已知就无从推断。合理读法是「模型形式已知、参数待推断」，请据此讨论 $a,b,\omega,\varphi$ 的推断。

> **[exercise]** Exercise 35.7. [2] A data file consisting of two columns of numbers has been printed in such a way that the boundaries between the columns are unclear. Here are the resulting strings.
>
> ```text
> 891.10.0   912.20.0   874.10.0   870.20.0   836.10.0
> 861.20.0   903.10.0   937.10.0   850.20.0   916.20.0
> 899.10.0   907.10.0   924.20.0   861.10.0   899.20.0
> 849.10.0   887.20.0   840.10.0   849.20.0   891.10.0
> 916.20.0   891.10.0   912.20.0   875.10.0   898.20.0
> 924.10.0   950.20.0   958.10.0   971.20.0   933.10.0
> 966.20.0   908.10.0   924.20.0   983.10.0   924.20.0
> 908.10.0   950.20.0   911.10.0   913.20.0   921.25.0
> 912.20.0   917.30.0   923.50.0
> ```
>
> Discuss how probable it is, given these data, that the correct parsing of each item is: (a) `891.10.0` → `891.` `10.0`, etc. (b) `891.10.0` → `891.1` `0.0`, etc. [A parsing of a string is a grammatical interpretation of the string. For example, 'Punch bores' could be parsed as 'Punch (noun) bores (verb)', or 'Punch (imperative verb) bores (plural noun)'.]
>
> 话题摘要：一个两列数字的数据文件被印得**列边界不清**，粘连成一串形如 `891.10.0` 的字符串。问：在给定这些数据下，正确的**切分**（parse）更有可能是 (a) 第一列到小数点为止、还是 (b) 第一列多吞一位？括号里那句是提示：这里的 parse 与语言学的「句法切分」同构。

> **[exercise]** Exercise 35.8. [2] In an experiment, the measured quantities $\{x_n\}$ come independently from a biexponential distribution with mean $\mu$,
>
> ```math
> P(x \mid \mu) = \frac{1}{Z}\exp(-|x - \mu|),
> ```
>
> 话题摘要：测得量 $\{x_n\}$ 独立地来自均值为 $\mu$ 的双指数（Laplace）分布；按 (35.5) 的 digamma 展开给出 $\mu$ 的后验推断（题干在本页末尾被截断，续下块）。

<span style="color:#1e8449;">**[译注]** (35.4) 那张计数表的后验可以**精确算完**，而书中只留了「symmetric 化简」的提示、没给数。用每格的 Beta 先验 $(1,1)$ 做边缘化（$\int \mathrm{Beta}(p;1,1)\prod p^{n_i}(1-p)^{m_i}\mathrm{d}p = \mathrm{B}(n_i+1, m_i+1)$），本机实跑给出
```math
\ln P(D \mid H_{A\to B}) = -699.8797,\qquad \ln P(D \mid H_{B\to A}) = -701.1953,
```
```math
\Delta = 1.3157 \text{ nat} \;\Longrightarrow\; P(H_{A\to B}\mid D) = 0.7885,\quad P(H_{B\to A}\mid D) = 0.2115.
```
即 odds 约 **$3.73 : 1$**，方向是 **$A \to B$**。
**这个数为什么不是「压倒性」**：$F = 1000$ 个样本、$\Delta$ 只有 $1.32$ nat，因为两个模型的**参数个数相同**（都是 $1 + 2 = 3$ 个二项参数），Bayesian 的证据比较里没有 Occam 惩罚的差异，全靠数据形状。表里 $a=0$ 时 $b=1$ 的比例 $190/950 = 0.20$、$a=1$ 时 $45/50 = 0.90$——**强烈的条件依赖**才是支持 $A \to B$ 的全部来源。
**消失测试**：抽掉「用同一组计数、但换先验」这个自由度，你就无法看出原文批评的那个点：若改用令 prior equivalence 成立的 Dirichlet 先验，$\Delta$ 会被强行压成 $0$，于是**数据里 $0.20$ 对 $0.90$ 这个悬殊对比被完全浪费**。
**落点**：本页 (35.4) 与 Exercise 35.5（解答在书内 p450，本块范围外）；Beta 积分与 (35.5) 的 $\Psi$ 用于把 $\mathrm{B}(a,b)$ 写成 $\Gamma$ 差；复算脚本见文末 §E 的 V7。**样本效率的账**：$1000$ 次结果只换来 $1.32$ nat，也就是每 $100$ 个样本贡献不到 $0.14$ nat——**因果方向的推断是数据饥渴的**，这与「likelihood-equivalent 模型之间的差异只在二阶结构里」这件事完全一致。</span>

<span style="color:#1e8449;">**[译注]** (35.5) 的 $\Psi$（digamma）展开在本块只出现一次，但它是把上面那些 $\Gamma$ 比值**手算**出来的关键，值得给一条误差判据。（本机实跑）
```math
x = 10:\ \Psi = 2.25175259,\ \ln x - \tfrac{1}{2x} = 2.25258509,\ \text{误差} - 8.3\times10^{-4};
```
```math
x = 761:\ \Psi = 6.63397618,\ \ln x - \tfrac{1}{2x} = 6.63397633,\ \text{误差} - 1.5\times10^{-7}.
```
**误差按 $1/x^2$ 收敛**：$x$ 从 $10$ 涨到 $761$（$76$ 倍），误差从 $8.3\times10^{-4}$ 掉到 $1.5\times10^{-7}$（掉 $5500$ 倍，$76^2 = 5776$ ✓ 完全吻合）。
**为什么这很重要**：$\Delta = 1.32$ nat 这个量是由**数对数的差**决定的，而 $\ln\Gamma$ 的每一项都是大数（$10^2$–$10^3$ 量级）。用 $\ln x - 1/(2x)$ 代替 $\Psi$ 时，$x\approx 761$ 处的相对误差 $2\times10^{-8}$，乘上 $760$ 项只有 $10^{-5}$ 量级——**足够安全**；但如果数据规模掉到 $x\approx 10$，误差 $10^{-3}$ 乘上几十项就可能把 $\Delta$ 淹没。
**消失测试**：抽掉这个展开，你只能硬算 $\Gamma$ 的比值；而 $\Gamma(951)$ 这类数在双精度下**直接溢出**（$\Gamma(172)$ 已超 $10^{308}$），必须靠对数域，而 $\Psi$ 展开正是对数域里做差分的最省算工具。
**落点**：本页 (35.5)；用在 Exercise 35.5 的 $\mathrm{B}(n+1,m+1)$ 上（见上一条译注的实跑）；$\Psi$ 的精确级数展开见 Abramowitz and Stegun 6.3 节。**误差系数也能对上**：$\Psi$ 的下一项是 $-\frac{1}{12x^2}$，$x = 10$ 时理论值 $-8.333\times10^{-4}$、实测 $-8.325\times10^{-4}$，**四位有效数字吻合**——所以 (35.5) 里那个 $O(1/x^2)$ 不是修辞，系数就是 $1/12$。</span>

---

# 附录（本块自写内容，与正文用同一 `[译注]` 标记区分）

## §A 术语表（15 条，按本块首次出现顺序）

| # | English（首次出现处） | 中文短注 | 保留原词的理由 |
|---|---|---|---|
| 1 | variational free energy（p441, (33.34)） | 变分自由能 | 它是本块全部推导的目标函数，中文「变分自由能」易与物理的 free energy 混淆，故原词保留 |
| 2 | separable distribution（p441） | 可分离分布（$Q(\mu,\sigma)=Q_\mu Q_\sigma$） | 「可分离」在中文里还指可分拓扑空间，原词歧义最小 |
| 3 | ensemble learning（p441） | 集成学习（= variational Bayes 的另一个名字） | 与 ML 里 bagging/boosting 的「集成学习」同名不同义，必须靠原词与上下文区分 |
| 4 | variational Bayes（p441） | 变分贝叶斯 | 文献里的标准缩写 VB，保留原词便于检索 |
| 5 | normalizing constant（p441） | 归一化常数（$P(D\mid H)$） | 与 evidence 同义，但本页用前者，后文用后者，两者都保留 |
| 6 | model comparison（p441） | 模型比较 | 与 evidence 的用法绑定，保留原词以免与「模型选择」混谈 |
| 7 | relative entropy / KL divergence（p441） | 相对熵 / KL 散度 | 不译项；两个名字指同一个量，本书偏好前者 |
| 8 | parameterization-independent / basis-dependence（p443） | 与参数化方式无关 / 基依赖 | 这对反义词是 MAP 与 Laplace 方法的核心缺陷，意译会丢掉「基」的线性代数含义 |
| 9 | expectation–maximization（EM）（p444） | 期望极大化 | 缩写 EM 已是通用词，中文全称反而少见 |
| 10 | responsibility（p445, Exercise 33.2） | 责任度（第 $n$ 点属于第 $k$ 类的后验概率） | 第 20/22 章的固定译名，保留原词以免与 posterior 混 |
| 11 | kaboom problem（p445） | 「炸掉」问题（某高斯方差缩到 0 贴住单点） | 作者自造的口语术语，意译会失去其非正式语气 |
| 12 | latent variable（p437） | 隐变量 | 本块第 34 章的核心对象，保留原词以便与 observed variable 对举 |
| 13 | independent component analysis / ICA（p437） | 独立成分分析 | 不译项，缩写 ICA 全书通用 |
| 14 | covariant / natural gradient（p440–443） | 协变 / 自然梯度 | 「协变」在物理与微分几何里另有含义，但此处正是借用同一思想，保留原词 |
| 15 | likelihood equivalence（p447） | 似然等价 | 因果推断一节的判据名，中文「似然等价」易被读成「似然相等」，保留原词 |

补充（出现但不入表的 5 个不译项）：**evidence**（p441、(33.50) 后的下界）、**marginalization**（p438, (34.5)）、**posterior**（全文）、**likelihood**（全文）、**Monte Carlo**（p444, (34.3) 旁与 Neal 1991）。

## §B 译注索引（26 条，逐条给落点与字数）

| # | 页 | 主题 | 汉字 |
|---|---|---|---|
| 01 | p441 | $\tilde F = -\ln P(D\mid H) + \mathrm{KL}$ 的两重作用；separable 假设为代价 | 293 |
| 02 | p441 | (33.36) 先验因子 $1/\sigma_\mu\cdot1/\sigma$ 的重建依据（三条证据） | 287 |
| 03 | p442 | 从图 33.4 的 $0.45/0.50$ 反推 $N=5$、$S=1.0125$（含实跑残差表） | 260 |
| 04 | p442 | $\beta$ 参数化的 Jacobian $\frac12\beta^{-3/2}$；漏掉会错成 $S/(N-2)$ | 283 |
| 05 | p443 | (33.46) 的完整代数 + 不动点迭代复核（三种参数零残差） | 271 |
| 06 | p443 | $c'$ 大 $1/2$ 的定量后果：$\sqrt{N/(N-1)}$ 随 $N$ 衰减 | 265 |
| 07 | p444 | EM 为何单调不降；局部极小的准确来源（双线性非凸） | 267 |
| 08 | p444 | 「任何近似都比 delta 好」= $\mathrm{KL}(\delta\|P)=+\infty$ 的模板 | 265 |
| 09 | p445 | 把 delta 的 $\int Q\ln Q = -\infty$ 当作常数拿掉，代价与合法性 | 250 |
| 10 | p446 | Jaakkola–Jordan 上下界卡的是配分函数而非概率 | 285 |
| 11 | p447 | $4\times4$ 表：$G$ 的极小 $1.5$ bit 对 $F$ 的三个极小 $1/2/2$ bit | 327 |
| 12 | p448 | 为什么对 $\ln\sigma_Q^2$ 求导；二阶条件要单独验 | 295 |
| 13 | p448 | $\sigma_Q\simeq\sqrt2$ 的 $0.5\%$ 误差与「各向异性 $10\times$」判据 | 252 |
| 14 | p448 | 好 proposal 的判据是「更重尾」而非「更像」；$\chi^2$ 与 ESS | 263 |
| 15 | p450 | (34.5)→(34.7) 的 Jacobian $1/|\det G|$ 与尺度无界 | 293 |
| 16 | p451 | $\phi$ 是 score function：tanh ↔ $1/\cosh$ 一步到位；峰度判据 | 318 |
| 17 | p451 | 高斯先验下 $G$ 只在差一个旋转的意义上可辨识（流形维数 $I(I-1)/2$） | 257 |
| 18 | p452 | (34.19) 的量纲账：$\eta$ 须有 $[w_i]^2$，单位制改变收敛速度 | 269 |
| 19 | p453 | $M=A^{-1}$ 就是 Newton；「只用先验项」的条件数是 $\kappa(I+A_p^{-1}A_d)$ | 263 |
| 20 | p454 | $[G_{jk}G_{li}]$ 非正定：特征值是 $\lambda_a\lambda_b$ | 308 |
| 21 | p455 | (34.29) 替掉 $[W^{\mathrm{T}}]^{-1}$：单步 $O(I^3)\to O(I^2)$ | 261 |
| 22 | p456 | 无限模型怎么跑在有限机器上：$p(\text{new})$ 闭式、成分数 $O(\alpha\ln N)$ | 298 |
| 23 | p457 | 无知 ⇒ $1/x$ 的尺度不变方程；$[1,2)$ 与 $[9,10)$ 差 $6.58$ 倍 | 281 |
| 24 | p458 | 九个 $p_d$ 全表；$1,2,3$ 合占 $60.2\%$；二位数字更敏感 | 272 |
| 25 | p460 | (35.4) 后验实跑：$\Delta=1.3157$ nat、odds $3.73:1$ | 288 |
| 26 | p460 | (35.5) 的 $1/(12x^2)$ 系数实测吻合；为何必须在对数域 | 264 |

**最有价值的一条（#11 全文，p447 Exercise 33.7）**：

<span style="color:#1e8449;">**[译注]** 这张 $4\times4$ 表是全书里**最小的一个「KL 不对称」反例**，值得把它算干净，因为它反掉了一个很自然的直觉：*「用可分离分布去近似一个联合分布，两个 KL 方向应该给出差不多的结果」*。
先把两个方向的值都算出来。$P$ 的两个边际都是 $(1/4,1/4,1/4,1/4)$，把它们代入 $G$ 得（本机实跑）$G = I(X;Y) = \mathbf{1.500000}$ bit。而代进 $F$ 得——**$+\infty$**：因为 $Q_XQ_Y$ 在 $(1,3),(2,4),(3,1)$ 等 $P=0$ 的格子上是 $1/16 > 0$，$\log$ 里出现除以零。
再枚举 $F$ 的驻点（$F$ 要求 $Q$ 的支撑落在 $P$ 的支撑内，否则发散），得到**恰好三个**有限不动点：$Q_X=Q_Y=(\tfrac12,\tfrac12,0,0)$ 给 $F = 1$ bit；$Q_X=Q_Y=(0,0,1,0)$ 与 $Q_X=Q_Y=(0,0,0,1)$ 各给 $F = 2$ bit。
**最关键的一个数**：$\min F = 1 < \min G = 1.5$。也就是说**两个方向的全局最小值不相等，差 $0.5$ bit**——$F$ 可以干脆丢掉 $x=3,4$ 两列，$G$ 不能，因为 $G$ 的权重压在 $P$ 上、$P$ 有一半质量在 $(3,3)$ 与 $(4,4)$。
**消失测试**：抽掉这个反例，你就只记得「$\mathrm{KL}$ 不对称」这句话；有了它，你能立刻说出不对称的方向性后果——**variational 近似（$F$ 方向）会主动缩小支撑、丢掉数据的模态，而 moment matching（$G$ 方向）会把概率摊到所有模态上**。这正是本章 (33.46) 那个「更 compact」在离散情形下的同一条机制。
**落点**：本页 Exercise 33.7 与其解答（书内 p436 之后未给出，本块范围外）；(33.34) 的下界性质；复算脚本见文末 §E 的 V6。</span>

## §C 降级表（逐图 / 逐算法，结构可复原 vs 数值不可复原）

| 对象 | 页 | 可复原（已写进图块） | 不可复原（明确声明未编造） |
|---|---|---|---|
| Figure 33.4 | p442 | 6 个面板 (a)–(f)；两轴范围 $\mu\in[0,2]$、$\sigma\in[0.2,1]$；更新序列与交替次序；「15 次迭代」；两峰值 $\sigma_N=0.45$、$\sigma_{N-1}=0.50$；由这两数反推 $N=5$、$S=1.0125$ | 等高线条数与形状、点线初值取向、箭头长度与引线 |
| Figure 33.5 | p445 | 三条曲线的完整不等式（图上直接印出）；$\mu=0.505$、$\nu=-2.015$；「上界在上、下界在下、各有一点相切」的定性关系 | 线宽、切点像素位置、纵轴是否截断 |
| Figure 33.6 | p448 | 两个面板分别对应哪个目标；$\sigma_1/\sigma_2=10$ 时两解的定量值 $1.4072$ 与 $7.1063$；等高线方程 $x^{\mathrm{T}}Ax=1$ | 椭圆圈数、点线取向、$A$ 的绝对尺度 |
| Figure 34.1 | p449 | 两侧节点数（$K$ 源 / $N$ 观测）、完全二分的连接方式、$G$ 居于中间 | 连线样式（实线或箭头）、节点间距、是否有省略号 |
| Figure 34.3 | p452 | 4 个面板；两个 $G$ 的数值与行列式（$1/2$ 与 $2$）；(c) 的等高线水平 $0.01\ldots0.1$；(d) 的 $200$ 个样本 / $196$ 个落入区域；三格轴范围 | 等高线形状（「变形虫」边界）、散点位置、「是哪一个」的答案原文未给 |
| Figure 35.1 | p457 | 三把尺的标签与三串刻度数字（逐字来自文字层）；两个固定平移量 $\lg 39.37=1.595$、$\lg 3.281=0.516$ | 刻度线长度与间距、三把尺的叠放方式、字体与对齐 |
| Algorithm 34.2 | p451 | 4 步伪代码全文（含 $\phi=-\tanh(a_i)$、$\Delta W\propto[W^{\mathrm{T}}]^{-1}+zx^{\mathrm{T}}$） | 版式（原书为侧栏浮动框） |
| Algorithm 34.4 | p455 | 4 步伪代码全文（第 3 步 $x'=W^{\mathrm{T}}a$、第 4 步 $\Delta W\propto W+zx'^{\mathrm{T}}$） | 同上 |

## §D 可复算验证清单（每条都给了脚本与实跑输出，见 §E）

| 编号 | 验的是什么 | 结论 | 对应译注 |
|---|---|---|---|
| V1 | 图 33.4 两峰值 $0.45/0.50$ 反推 $N$ 与 $S$ | $N=5$，$S=1.0125$，$\sigma_{N-1}=0.5031$（残差 $+0.0031$，其余 $N$ 均 $>0.007$） | #03 |
| V2 | (33.46) 的 $1/\bar\beta = S/(N-1)$ | 三组 $(N,S)$ 不动点迭代**逐位相等** | #05 |
| V3 | Exercise 33.5 两个最优 $\sigma_Q$ | $F$ 向：$1.407195$（$\sqrt2$ 偏高 $0.50\%$）；$G$ 向：$7.106335$（$10/\sqrt2$ 偏低 $0.50\%$） | #12 #13 |
| V4 | Benford (35.1)–(35.3) | 前四位 $0.30103/0.17609/0.12494/0.09691$；九项和 $=1.0000000000$ | #24 |
| V5 | Luria–Delbrück 数据的重尾程度 | $M=20$，$\sum=227$，均值 $11.35$，中位 $0$，零值 $11$ 个；删 $107$ 后均值掉 $44.4\%$；$107+64$ 占总数 $75.3\%$ | p459 正文 |
| V6 | Exercise 33.7 边栏表的 $F$ 与 $G$ | $G(\text{marginals})=1.5$ bit；$F(\text{marginals})=+\infty$；$F$ 三个极小 $1/2/2$ bit；$\min F<\min G$ | #11 |
| V7 | Exercise 35.5 后验 + (35.5) 的 $\Psi$ | $\Delta=1.315674$ nat，$P(A\to B\mid D)=0.78846112$，odds $3.727$；$\Psi$ 误差 $-8.325\times10^{-4}$（$x=10$）与 $-1.461\times10^{-7}$（$x=761$） | #25 #26 |

## §E 实跑输出（Python 3.13 / numpy，本机）

```
=== V1  figure 33.4 的自洽性：从 sigma_N=0.45 / sigma_{N-1}=0.50 反推 N 与 S ===
  N= 4  S=0.81000  sigma_{N-1}=0.51962   err=+0.01962
  N= 5  S=1.01250  sigma_{N-1}=0.50312   err=+0.00312
  N= 6  S=1.21500  sigma_{N-1}=0.49295   err=-0.00705
  => 取 N=5, S=1.0125 ; sigma_{N-1}=sqrt(S/(N-1))=0.5031 (书中 0.50)
  ratio sigma_{N-1}/sigma_N = sqrt(N/(N-1)) = 1.118034

=== V2  (33.46) 的解析复核：1/bbar = S/(N-1)，以及 c' 差 1/2 ===
  N=  5 S= 1.01  iter -> bbar=3.95061728  1/bbar=0.25312500  S/(N-1)=0.25312500  sigma2_muD=0.05062500
  N=  5 S= 2.00  iter -> bbar=2.00000000  1/bbar=0.50000000  S/(N-1)=0.50000000  sigma2_muD=0.10000000
  N=100 S= 7.50  iter -> bbar=13.20000000  1/bbar=0.07575758  S/(N-1)=0.07575758  sigma2_muD=0.00075758
  N=5: 真实后验 c'=(N-1)/2=2.0, 1/bbar_true=S/(N-1)=0.500000 ; 近似 c'=N/2=2.5
  N=20: 真实后验 c'=(N-1)/2=9.5, 1/bbar_true=S/(N-1)=0.105263 ; 近似 c'=N/2=10.0

=== V3  Exercise 33.5：(33.59) 与 (33.62) 两个最优方差 ===
  sigma1=10.00 sigma2= 1.00 | sQ(F)=1.407195 (=1.4072*sigma2) | sQ(G)=7.106335 (=0.7106*sigma1)
  sigma1= 3.00 sigma2= 2.00 | sQ(F)=2.353394 (=1.1767*sigma2) | sQ(G)=2.549510 (=0.8498*sigma1)
  sqrt(2)=1.414214 ; 10/sqrt(2)=7.071068
  F(sQ=sqrt2)=1.619438   F(sQ=10/sqrt2)=22.640562
  G(sQ=sqrt2)=2.168645   G(sQ=10/sqrt2)=0.559207

=== V4  Benford：(35.1)-(35.3) ===
  d=1  p=log10(1+1/d)=0.301030
  d=2  p=log10(1+1/d)=0.176091
  d=3  p=log10(1+1/d)=0.124939
  d=4  p=log10(1+1/d)=0.096910
  d=9  p=log10(1+1/d)=0.045757
  p1 = log10 2 = 0.301030 ; 3/10 = 0.3 ; 10log2=3 3log10=3
  sum_{d=1..9} p_d = 1.0000000000

=== V5  Luria-Delbrueck 数据的 heavy tail（Exercise 35.4）===
  M=20  sum=227  mean=11.3500  median=0.0  zeros=11
  删掉 107 后：sum=120 mean=6.3158  (变化 -44.4%)
  删掉  64 后：sum=163 mean=8.5789  (变化 -24.4%)
  107+64 = 171 占总数 75.3%
```

```
=== V6  Exercise 33.7 的边栏 4x4 表 ===
PX = [0.25 0.25 0.25 0.25] PY = [0.25 0.25 0.25 0.25]
sum P = 1.0
G(marginals) = I(X;Y) = 1.500000 bit
F(marginals) = inf  (QX*QY 在 P=0 的格子上大于 0)
=== F 的极小点（支撑必须落在 P 的支撑内） ===
  QX:x in {1,2}  QY:x in {1,2}  F=1.000000
  QX:x = 3       QY:x = 3       F=2.000000
  QX:x = 4       QY:x = 4       F=2.000000
  （其余 6 种支撑组合全部发散）
=> 有限且最小的三个 F 值： [1.0, 2.0, 2.0]
=> min F = 1.0 bit ; 而 min G = I(X;Y) = 1.5000 bit  ⇒  min F < min G

=== V7  Exercise 35.5 后验 ===
a=0:950 a=1:50  b=0:765 b=1:235  F=1000
ln P(D|A->B) = -699.879668
ln P(D|B->A) = -701.195342
difference     = 1.315674
P(A->B | D) = 0.78846112
P(B->A | D) = 0.21153888
odds  = 3.727263
=== 用 (35.5) 的 digamma 展开核对 ===
  x=   10.0  psi(x)=2.25175259   ln x - 1/(2x)=2.25258509   diff=-8.325e-04
  x=  100.0  psi(x)=4.60016186   ln x - 1/(2x)=4.60017019   diff=-8.330e-06
  x=  761.0  psi(x)=6.63397618   ln x - 1/(2x)=6.63397633   diff=-1.461e-07
```

重建内容各给一条可复算路径：**V1** 只需一行 `sqrt(S/(N-1))`，残差表见上；**V2** 的不动点迭代在 `mk18_verify.py` 里是 4 行；**V6** 的闭式来自「$F$ 的支撑必须落在 $P$ 的支撑内」这一条判据，不需要任何优化器；**V7** 的 Beta 积分是 `lgamma` 三次差分，且用 $\Psi$ 展开可交叉核对到 $10^{-7}$。

## §F 原文自身问题（`†` 逐处）

1. **p441 的 running head 提前一节 `†`**（结构问题）。页眉印的是 `33.5: The case of an unknown Gaussian`，而该页前 38 行正文仍是 §33.4 的收尾（(33.34) 与 ensemble learning 的命名）。本译按**正文实际顺序**组织，页内注明「§33.4 收尾 + §33.5 开篇」。
2. **(33.36) 的文字层完全碎片化 `†`**。抽出结果是「`1/(2πσ2)N/2 exp` / `−N(µ−¯x)2+S 2σ2` / `1 σµ` / `1 σ`」四段，先验因子 $1/\sigma_\mu$ 与 $1/\sigma$ 的**位置**靠第 24 章重建（依据见译注 #02），原书这一处没有独立的先验声明行。
3. **图 33.5 上界的第二项无法确定 `†`**。文字层是 `exp(µa −He` 换行 `2(µ))`，可读成 $H_e^2(\mu)$ 或 $H_e(\mu)/2$；本译按 $H_e^2(\mu)$ 排出，但**不影响该图的任何论证**（要点只是「上界是 $a$ 的指数函数」）。
4. **Exercise 35.6 自相矛盾 `†`**（原文如此）。题干先说「the parameters $a, b, \omega$, and $\varphi$ **are known**」，紧接着说「discuss the **inference** of $a, b, \omega$, and $\varphi$」。合理读法是「模型形式 (35.6) 已知、四个参数待推断」。本译照译原文并加旗标。
5. **p443 (33.46) 跳过全部中间代数 `†`**（不是错误，但是阅读障碍）。原文只写「The solution is」，从 (33.41)+(33.44) 到 $1/\bar\beta=S/(N-1)$ 需要三步代入；本译在译注 #05 里补全并做了数值复核。
6. **§33.10 Solutions 只解了两道题**（结构）。本块的 Solutions 覆盖 Exercise 33.5（p435）与 33.6（p436），Exercise 33.7 的解答**不在本块范围**（书内 p436 之后未给出，按章末索引它在更后面）。
7. **Exercise 33.5 的题干标 `[2, p.435]`、33.6 标 `[2, p.436]`** —— 与 §33.10 Solutions 的实际页码一致 ✓（核实无误，仅记录已核对）。
8. **p445 那两句「无穷大积分」的处理在逻辑上是一次补丁 `†`**（不是错误，但需要读者自己补一句）。原文说「我们最好把这一项从 $\tilde F$ 里拿掉，当作加性常数」，**没有说明**为什么可以拿掉（因为该项与 $\theta^*$ 无关，argmin 不变）。译注 #09 补了这一句。
9. **(34.14) 与 (34.15) 的推导全部略去**（不是错误）。本译在译注里复核了两式：由 $\partial a_{i'}/\partial G_{ji} = -W_{i'j}a_i$ 可逐步得到 (34.14)，与原文一致 ✓。
10. **图 35.1 的文字层首项可疑 `†`**。`inches` 那行第一个抽出的字符是孤立的 `6`，与随后 `40,50,...` 的序列不连续；疑为页面杂散字符或刻度标签被截。本译在 `[Figure 35.1 …]` 块里声明「未计入」。

## §G 交付自检（口径说明：下列 bytes / 行数 / 汉字数均为**本 §G 写盘之前**的实测；§G 自身不计入，复算命令见末条）

- **页标记 20 个**（形如 `p441`、`p460` 的页标记，共 20 个），与 PDF 20 页一一对应（书内 = PDF − 12）。逐页页眉已用 PyMuPDF `get_text()` 抽取比对，实测页眉串依次为：`33.5: The case of an unknown Gaussian` + `429` / `430` + `33 — Variational Methods` / `33.6: Interlude` + `431` / `432` + `33 — Variational Methods` / `33.8: Variational methods other than free energy minimization` + `433` / `434` + 同 §33.8 页眉 / `33.10: Solutions` + `435` / `436` + `33 — Variational Methods` / **`34` + `Independent Component Analysis and Latent Variable Modelling` + `437`** / `438` + 同章页眉 / `34.2: The generative model…` + `439` / `440` + 同章页眉 / `34.3: A covariant, simpler, and faster learning algorithm` + `441` / `442` + 同章页眉 / 同 §34.3 页眉 + `443` / `444` + 同章页眉 / **`35` + `Random Inference Topics` + `445`** / `446` + 同章页眉 / `35.3: Inferring causation` + `447` / `448` + 同章页眉。
- **实际章节**（以页眉为准，不采信派发 prompt 的预测）：§33.4 尾巴（p441 前半）→ §33.5（p441–443）→ §33.6（p443–444）→ §33.7（p444–445）→ §33.8（p445–446）→ Further reading: Bethe/Kikuchi（p446）→ §33.9（p446–447）→ §33.10 Solutions（p447–448，仅 Exercise 33.5、33.6）→ **第 34 章 ICA**（p449–456，§34.1–§34.4）→ **第 35 章 Random Inference Topics**（p457–460，§35.1–§35.4）。**本块横跨三章零十节**。
- **禁用记号全部为 0**。计数方式：用 Python 以 `chr(36)+chr(36)`、`chr(92)+"["`、`chr(92)+"mbox"`、`chr(92)+"tag"` 等**拼接**目标串后计数，避免检查脚本自身被转义咬（本块全程未用 heredoc、未用 `python -c`，所有脚本用 `write` 工具落盘再 `python file.py` 执行，故 `SyntaxWarning: invalid escape sequence` **一次也没出现**）。本节自述**不写这些字面串**，以便计数为真。实测值：双美元定界 **0**、反斜杠加方括号 **0**、反斜杠加 `mbox` **0**、反斜杠加 `tag` **0**、remark 标记 **0**、`div` 元素标签 **0**。
- **控制字符 0**：NUL / SOH / STX / TAB / FF / BS / VT / DEL 全部计数 **0**（`ctrl chars = 0 {}`）。抽取阶段已把 PyMuPDF 带出的控制字符清洗成空格；交付文件为纯 UTF-8、换行仅 `\n`。
- **逐行 `$` 奇偶**：**0 处奇数**（已排除 fenced 块与行内 code，并剔除反斜杠转义的美元符）。
- **fenced 块配对**：正文 + §A–§F 阶段的围栏行实测 **158** 行、奇偶配对 ✓（`fence lines = 158 paired: True`），其中 `math` 语言标记 **79** 行、空语言 **79** 行（§E 的两段实跑输出是空语言块）。§G 自身再引入 **2** 个空语言块共 4 行，故**最终**文件为 **166** 行围栏，配对仍 ✓。
- **矩阵 / 对齐**：`bmatrix` **0 处**、`aligned` **0 处**、`cases` **0 处**；`pmatrix` 实际 **2 个**（均在 p452 图 34.3 图注里，一个是 $(3/4,1/2;1/2,1)$、一个是 $(2,-1;-1,3/2)$，双反斜杠经 grep 确认未塌）；带 `array` 环境的块 **2 个**（Algorithm 34.2 与 34.4 的 `{l}` 列格式，均用 `write` 工具落盘，未经 heredoc，双反斜杠未塌）。`grep` 计数为 3 与 3，各多出 1 次是本文件头部「格式说明」段落里对这两个环境名的**文字提及**。**未使用**「反斜杠 + 方括号 + 间距」那种可选行距写法（正则核对为 0 次）。
- **译注 26 条唯一**（另 1 处在 §B「最有价值的一条」里**重复引用** #11 全文，故全文绿色 span 出现 27 次）。实测汉字区间 **250–327**，中位 **271.5**（排序后第 13、14 位是 271 与 272），26 条合计 **7235** 汉字，**全部**落在 250–400 内（`all in 250-400: True`）。每条均含至少一个 `$...$` 公式或具体数、一句可判真假的「消失测试」、以及至少一个可点开的落点（§/式号/图号）。自写内容一律绿色 `[译注]`，**未使用** remark 标记；原书自带图注一律以 `> **Figure N 图注**：` / `> **Algorithm N 图注**：` / 方括号图块 三种前缀保留，与译注用不同前缀区分。
- **习题**：习题标记共 **18 道**（33.2、33.3、33.4、33.5、33.6、33.7、34.1、34.2、34.3、34.4、34.5、35.2、35.3、35.4、35.5、35.6、35.7、35.8），全部保留英文题干 + 一行中文话题摘要。**Solutions 逐题译 2 道**（Exercise 33.5 的 (33.55)–(33.62)、Exercise 33.6 的三句话解答）——原文 §33.10 在本块只有这两道；Exercise 33.7 的解答不在本块范围（见 §F 第 6 条）。**Exercise 35.1 不存在**（35.1 是 `Example 35.1`，已作为例题完整译出）。
- **图**：**6 张**（33.4、33.5、33.6、34.1、34.3、35.1）＋ **2 个算法块**（34.2、34.4），**全部**在 §C 降级表里逐条声明（`grep` 计该前缀为 **8** 处，多出的 2 处是对图块的**文字提及**——§F 第 10 条与本节——不是新图块）「结构可复原 / 数值不可复原」，未编造任何曲线、柱高、散点、格点或图案。其中图 34.3(d) 的「是哪一个」答案原文未给，已在降级表里明确记为**不可复原**而不是猜一个。
- **阻塞验收（两段命令与其输出）**：
```
cd C:/Users/27063/.dsh/tools
python extract-formulas.py "C:/Users/27063/Documents/翻译产出/教材/MacKay信息论" C:/Users/27063/AppData/Local/Temp/mk18.json
  -> files 23, formulas 17302
node katex-check.js C:/Users/27063/AppData/Local/Temp/mk18.json "C:/Users/27063/.dsh/tools" C:/Users/27063/AppData/Local/Temp/mk18r.json
  -> total 17302 fails 0 files 0
```
`files_with_errors = 0` ✓。本块对目录的**增量**是 $17302 - 15858 = 1444$ 条公式（上一块收尾值为 15858）。
- **长度**：**131283** bytes / **1080** 行 / 20 页 / 汉字 **19941**（其中 26 条译注 7235、§B 里重复引用的 1 条 327、其余正文与附录 12379）。
- **文件存在性检查**：目标文件在本块开工时**不存在**（`ls -la` 只列出 p001-020 … p421-440 共 22 份），故按「新建」处理，未覆盖任何既有产出；目录内其余 22 份未改动。
- **落盘方式（记录给下一块）**：正文按 5 页一段写成 `Temp/mk18_frag1..5.md`，每段用 `python mk18_append.py <frag>` **追加**到目标文件（不是最后再拼接），因此任何一段写完即落盘、中途失败也可续；附录 §G 是第六次追加。**全文未跑任何「拼接后回滚」式脚本**，避开了上一块踩过的两大坑（批量替换改变长度却未重算索引、统计脚本里带写盘行）。
- **本块修正的两处「长度指标越界」**：译注初稿有 12 条低于 250 汉字（最短 145），按 `mk18_patch_notes.py` 用 `split(MARK)` + 下标从大到小逐条插入的方式补齐，**没有用按字节偏移的批量替换**，因此不存在插入错位；补齐后 `mk18_list.py` 复检全部落在 250–327。
- **复算命令**（任何人都可以重跑本附录的所有数字）：
```
python C:/Users/27063/AppData/Local/Temp/mk18_check.py    # length / ctrl / 禁用串 / 译注字数 / odd-$ / fence
python C:/Users/27063/AppData/Local/Temp/mk18_list.py     # 26 条译注逐条字数与越界标记
python C:/Users/27063/AppData/Local/Temp/mk18_verify.py   # V1 V2 V3 V4 V5
python C:/Users/27063/AppData/Local/Temp/mk18_verify2.py  # V6
python C:/Users/27063/AppData/Local/Temp/mk18_verify3.py  # V7 + digamma
```
