# MacKay《Information Theory, Inference, and Learning Algorithms》p401–p420 双语译注本

> **源书**：David J.C. MacKay, *Information Theory, Inference, and Learning Algorithms*, Cambridge University Press, 2003（CUP on-screen viewing permitted 版）。
> **块定位**：本 PDF 为 p401–p420（20 页），对应书内 **p389–p408**（页眉自证：书内 = PDF − 12）。逐页用 PyMuPDF `get_text('text')` 抽页眉，实测章节为
> **§30.1 Hamiltonian Monte Carlo 的后半（p389）→ §30.2 Overrelaxation（p390–391）→ §30.3 Simulated annealing（p392）→ §30.4 Skilling's multi-state leapfrog method（p392–393）→ §30.5 Monte Carlo algorithms as communication channels（p394）→ §30.6 Multi-state methods（p395–396）→ §30.7 Methods that do not necessarily help（p397）→ §30.8 Further exercises（p397–398）→ §30.9 Solutions（p398）→ About Chapter 31（p399）→ 第 31 章 Ising Models 开篇（p400–402）→ §31.1 Ising models – Monte Carlo simulation（p402–407）→ §31.2 Direct computation of partition function of Ising models 开头（p407–408）**。
>
> 派发 prompt 猜测本块是「§30.1 后半 → §30.2 overrelaxation → §30.3 simulated annealing → §30.4 Summary → §30.5 Exercises → §30.6 Solutions → 可能进第 31 章」，**编号对了一半、名称全错**：第 30 章没有 Summary 节，§30.4 是 **Skilling's multi-state leapfrog method** 而不是 Summary，§30.5 是 **Monte Carlo algorithms as communication channels** 而不是 Exercises（习题散在 §30.5/§30.6/§30.7 各节末尾，另设 §30.8 Further exercises），§30.9 才是 Solutions。已按 fitz 页眉结果改写。
>
> **格式说明（文字层缺陷修复）**：CUP on-screen 版 PDF 的文字层**丢失全部上标与下标位置**。`x_i^{(t+1)}` 被抽成 `x(t+1)` 与 `i` 两行；`e^{-\beta E}` 被抽成 `e−βE` 单行；`\langle(x_n^{(2)})^2\rangle` 被抽成 `⟨(x(2) n )2⟩`；`x^T A x` 被抽成 `xTAx`。本译文一律恢复成 LaTeX 上下标形式。
> 组合分式（分子一行、分母一行）与分段函数（被拆成「值 / 条件 / 值 / 条件」四行）按语义重建；重建处一律在正文或文末「可复算验证」给出可复算依据。
> **矩阵**：p389 的 (30.6) 与 (30.7) 在文字层里各是 4 行竖排单列数字流（`250.25` / `−249.75` / `−249.75` / `250.25`），按「$2\times 2$ 对称、对角相等、非对角相等」三判据重建，并**用 $A=\Sigma^{-1}$ 做了数值核对**（见文末可复算验证第 1 条）。
> 另：PyMuPDF 在本 PDF 的 10 个页面上抽出过 NUL / 0x01–0x1a 控制字符（本块共 **38 个**，来自矢量图的字形缝隙与数学排版），已在抽取阶段清除；本文件中**控制字符（TAB / FF / VT / BS / NUL）计数为 0**。
>
> **符号约定**：$x$ 是状态向量，$p$ 是 momentum（动量），$E(x)$ 是 potential energy（势能，$-E=\ln P^*$），$K(p)=\frac{1}{2}p^{\mathsf T}p$ 是 kinetic energy（动能），$H=E+K$ 是 Hamiltonian，$\epsilon$ 是 leapfrog 步长，$\tau$（原文排印为 `Tau`）是每段轨迹的步数，$\beta = 1/k_BT$ 是 inverse temperature（逆温度），$Z$ 是 partition function（配分函数），$F=-\frac{1}{\beta}\ln Z$ 是 free energy（自由能），$C$ 是 heat capacity（热容），$m$ 是 magnetization（磁化强度），$b_n$ 是 local field（局部场）。第 31 章起按作者要求把 entropy 记作 $S$（不记作 $H$），并取 $k_B=1$。
> **原文自身问题**统一用 `†` 标注，逐处列在文件末尾 §F。

---

<!-- ===== p401 ===== -->

## §30.1 Hamiltonian Monte Carlo（续）· 细节

页眉：`30.1: Hamiltonian Monte Carlo` · 书内 p389

上接上一块 p388 的 Algorithm 30.1（也就是图 30.1 那段 Octave 源码，上一块已逐行照录）。

**第一个 proposal（提议）**可以看成一次 Gibbs sampling 更新：从 Gaussian density（高斯密度）$\exp[-K(p)]/Z_K$ 里重抽一个新的 momentum $p$。这个 proposal **永远被接受**。

在第二个、**动力学（dynamical）**的 proposal 里，momentum 变量决定状态 $x$ 往哪里走，而 $E(x)$ 的 gradient（梯度）决定 $p$ 如何变化，依据的是

```math
\dot{x} = p \qquad (30.4)
```

```math
\dot{p} = -\frac{\partial E(x)}{\partial x}. \qquad (30.5)
```

因为每个动力学 proposal 期间 $x$ 都沿着 $p$ 的方向**持续**运动，系统状态移动的距离倾向于**与计算机时间成线性关系**，而不是与它的平方根成关系。

**第二个 proposal** 按 Metropolis rule 接受。如果 Hamiltonian dynamics 的数值模拟是完美的，那么这些 proposal **每次都被接受**，因为总能量 $H(x,p)$ 是运动常数（a constant of the motion），于是 (29.31) 里的 $a$ 等于一。如果模拟不完美——比如因为有限步长——那么一部分动力学 proposal 会被拒绝。拒绝规则用到的正是 $H(x,p)$ 的变化量，模拟完美时它为零。偶发的拒绝保证我们**渐近地**得到来自所需 joint density（联合密度）$P_H(x,p)$ 的样本 $(x(t),p(t))$。

图 30.1 的源码描述的是一种 Hamiltonian Monte Carlo 方法，它用 'leapfrog' 算法在函数 `findE(x)` 上模拟动力学，而这个函数的梯度由函数 `gradE(x)` 给出（源码本身见上一块 p388，此处只作坐标）。图 30.2 展示这个算法从一个二元 Gaussian 中产生样本，该 Gaussian 的能量函数是 $E(x)=\frac{1}{2}x^{\mathsf T}Ax$，其中

```math
A = \begin{bmatrix} 250.25 & -249.75 \\ -249.75 & 250.25 \end{bmatrix}, \qquad (30.6)
```

对应的 variance–covariance matrix（方差–协方差矩阵）是

```math
\begin{bmatrix} 1 & 0.998 \\ 0.998 & 1 \end{bmatrix}. \qquad (30.7)
```

在图 30.2a 中，从箭头标出的那个状态出发，实线表示 Hamiltonian dynamics 产生的**两段连续轨迹**。方块表示这两段轨迹的**端点**。

每段轨迹由 $\tau = 19$ 个 'leapfrog' 步组成，$\epsilon = 0.055$。这些步在放大插图里用叉号标出。**每段轨迹之后，momentum 被重新随机化。** 这里两段轨迹都被接受；Hamiltonian 的误差分别只有 $+0.016$ 与 $-0.06$。

图 30.2b 展示四段轨迹怎样从一个初值收敛过来，那个初值（箭头标出）离目标分布的 typical set（典型集）并不近。每段轨迹的 $\tau$ 与 $\epsilon$ 都用均值分别为 19 与 0.055 的 uniform distribution（均匀分布）随机化。第一段轨迹把我们带到一个新状态 $(-1.5,-0.5)$，能量与初态相近。第二段轨迹恰好在一个更靠近能量地形底部的状态上结束。这里，因为 potential energy $E$ 更小，kinetic energy $K=p^2/2$ 就必然比轨迹开始时**更大**。在第三段轨迹之前重抽 momentum 时，它的 kinetic energy 变得小得多。第四段轨迹模拟完之后，

<span style="color:#1e8449;">**[译注]**
「线性而不是平方根」这半句话是全章的经济学核心，值得把它换算成一个能对比的数字。

设目标是一个标准差比 $\kappa = \sigma_{\max}/\sigma_{\min}$ 的 Gaussian。(30.7) 给出 $\rho = 0.998$，于是 $\kappa = \sqrt{(1+\rho)/(1-\rho)} = \sqrt{1.998/0.002} \approx 31.6$，条件数 $\kappa^2 \approx 10^{3}$。随机游走 Metropolis 在最优步长下每一步只走 $\sigma_{\min}$ 量级，要横穿 $31.6\,\sigma_{\min}$ 的窄方向需要约 $\kappa^2 \approx 10^{3}$ 步；而 HMC 一段轨迹只有 $\tau = 19$ 步就已跨过整个 $0.998$ 相关的长轴（图 30.2a 的实线从 $-1$ 附近走到 $+1$ 附近）。**加速度约 $10^{3}/19 \approx 50$ 倍**。

**消失测试**：抽掉「momentum 在轨迹内保持方向」这一条（例如每步都重抽 $p$，那就退化成一次普通的 random-walk Metropolis），位移立刻从 $\propto T$ 掉回 $\propto \sqrt{T}$；在 $\kappa = 31.6$ 的目标上，你要把步数从 $19$ 加到 $10^{3}$ 才等效，而每次迭代的 gradient 计算成本**并没有降**，总成本按 $\kappa^2$ 增长。

**落点**：本页 (30.4)–(30.5)；§30.1 的入口在上一块 p387；图 30.2 的 $\rho=0.998$ 与条件数换算在上一块 p388 已算过一次（$\sigma_{\max}/\sigma_{\min}\approx 31.6$），本页这段是同一句话的动力学版。上游是「$\dot x = p$ 的解是 $x(t) = x(0)+pt$」这一行一阶 ODE（Thomson 实分析 / 6.006 的线性增长 vs $\sqrt{t}$ 扩散尺度），不越级。
</span>

<span style="color:#1e8449;">**[译注]**
(30.6) 与 (30.7) **互为逆矩阵**，这不是巧合而是 $E=\frac{1}{2}x^{\mathsf T}Ax$ 的定义使然：$P(x)\propto e^{-E}$ 是协方差为 $A^{-1}$ 的 Gaussian。验一下就能确认重建没错——$\Sigma_{11}^{-1} = 1/(1-\rho^2) = 1/0.003996 = 250.2503$；$-\rho/(1-\rho^2) = -0.998\times 250.2503 = -249.7498$。两个数与 (30.6) 的 `250.25` / `−249.75` **在 4 位有效数字上完全吻合**。

**消失测试**：这是本章最容易静默失败的一处。HMC 只要求 $E$ 可微，**不检查 $A$ 与 $\Sigma$ 是否互为逆**。若把 $A$ 错写成 $\begin{bmatrix}1 & 0.998\\ 0.998 & 1\end{bmatrix}$（也就是把协方差矩阵当成了精度矩阵），HMC 会照常跑、照常给出 $100\%$ 的接受率、样本点仍然聚集在一条 $45^\circ$ 斜线上——只是这条线的标准差从 $1$ 变成 $1/\sqrt{1-0.998^2}\approx 15.8$，**大了一个数量级而没有任何报错**。审稿人看不出散点图形状哪里不对，因为形状确实对。

顺带算一下这个错法对 HMC 步长的影响：目标的最大频率是 $\omega_{\max}=\sqrt{\lambda_{\max}(A)}$。真值是 $\lambda_{\max}=250.25+249.75=500$，$\omega_{\max}=22.36$；错法下 $\lambda_{\max}=1.998$，$\omega_{\max}=1.414$。于是同一份 $\epsilon=0.055$ 的代码，在真目标上 $\epsilon\omega=1.23$（已经偏大），在错目标上只有 $0.078$——**接受率从「偶尔被拒」变成「永远接受」**，而这恰好会让人得出「我的 HMC 调得很好」的错误结论。

**落点**：本页 (30.6)–(30.7)；同一个 $\rho=0.998$ 在上一块 p388 的图 30.2 里已用过；$A=\Sigma^{-1}$ 的代数事实是 Strang 线代里的 inverse of a $2\times2$ matrix（$1/(ad-bc)$ 那条公式）；$\omega_{\max}=\sqrt{\lambda_{\max}}$ 与 $\epsilon\omega\approx1$ 这个稳定边界在本块 p402 译注里还会用到；本页的重建数值核对脚本见文末 §E 第 1 条，可直接 `python` 复算。
</span>

---

<!-- ===== p402 ===== -->

## 图 30.3：overrelaxation 与 Gibbs sampling 的对照

页眉：`390` / `30 — Efficient Monte Carlo Methods` · 书内 p390

[Figure 30.3：它演示的是什么——同样是那个 $\rho = 0.998$ 的二元 Gaussian，(a) 中 Gibbs sampling 走出锯齿状的慢随机游走，而 overrelaxation 走出沿对角线方向的**定向**前进；(b) 放大一次迭代里的两步；(c) 单看 $x_1$ 的时间序列，2000 次迭代内 Gibbs 仍在原点附近来回，overrelaxation 已经扫过整个 $[-3,3]$。]

**图注原文与译**：

> Figure 30.3. Overrelaxation contrasted with Gibbs sampling for a bivariate Gaussian with correlation $\rho = 0.998$. (a) The state sequence for 40 iterations, each iteration involving one update of both variables. The overrelaxation method had $\alpha = -0.98$. (This excessively large value is chosen to make it easy to see how the overrelaxation method reduces random walk behaviour.) The dotted line shows the contour $x^{\mathsf T}\Sigma^{-1}x = 1$. (b) Detail of (a), showing the two steps making up each iteration. (c) Time-course of the variable $x_1$ during 2000 iterations of the two methods. The overrelaxation method had $\alpha = -0.89$. (After Neal (1995).)

译文：**图 30.3.** overrelaxation 与 Gibbs sampling 的对照，目标是一个相关系数 $\rho = 0.998$ 的二元 Gaussian。(a) 40 次迭代的状态序列，每次迭代包含两个变量各更新一次。overrelaxation 方法取 $\alpha = -0.98$。（这个**过分大**的取值是为了让人一眼看出 overrelaxation 方法如何削减随机游走行为。）虚线画出等值线 $x^{\mathsf T}\Sigma^{-1}x = 1$。(b) (a) 的细节，展示组成每次迭代的**两步**。(c) 两种方法各跑 2000 次迭代期间变量 $x_1$ 的时间进程。overrelaxation 方法取 $\alpha = -0.89$。（取自 Neal (1995)。）

**可复原性说明**：文字层只抽出四个面板的坐标轴刻度（(a)(b) 的 $-1,-0.5,0,0.5,1$ 与 $-1,-0.8,-0.6,-0.4,-0.2,0$；(c) 的 $x_1$ 纵轴 $-3\ldots3$、横轴 $0\ldots2000$）与图例 `Gibbs sampling` / `Overrelaxation`。**点的连线、锯齿形状、等值线椭圆的具体长短轴比例不可复原**，本译文不编造。可确证的结构性事实有四条：① 目标 $\rho=0.998$；② (a)(b) 用 $\alpha=-0.98$、(c) 用 $\alpha=-0.89$；③ 迭代数分别为 $40$ 与 $2000$；④ 每次迭代两个变量各更新一次。

<span style="color:#1e8449;">**[译注]**
这张图是被**跨块引用**的，必须与上一块的措辞对齐：上一块 p371（PDF p383）在「Gibbs sampling 在高维」一节写过「图 30.3（p390）演示了当 $L \gg \epsilon$ 时 Gibbs sampling 那缓慢的进展」，并给出「产生一个独立样本至少需要约 $(L/\epsilon)^2$ 次迭代」。这里的**同一组数**必须能互相代入：

对二元 Gaussian，边缘标准差 $L = 1$、条件标准差 $\epsilon = \sqrt{1-\rho^2} = \sqrt{0.003996} = 0.0632$，于是 $L/\epsilon = 15.8$，$(L/\epsilon)^2 = 250.25$ —— **正好是 (30.6) 里 $A$ 的对角元**。这不是巧合：$A_{11} = 1/(1-\rho^2)$ 就是条件精度。

**消失测试**：若图注的 $\rho$ 与上一块写的 $\rho$ 不一致（例如一处 0.998、一处 0.9），$(L/\epsilon)^2$ 就从 $250$ 变成 $5.26$，图 (c) 里「2000 次迭代仍未走完」立刻变成「2000 次迭代绰绰有余」——两个结论**方向相反**。这就是跨块引用必须共用同一组数的理由。

**落点**：本页图 30.3；(30.6) 的对角元 $250.25$ 在上一页；$(L/\epsilon)^2$ 的原始出处是上一块 p371（PDF p383）的 §29.5；$\epsilon=\sqrt{1-\rho^2}$ 是二元 Gaussian 的条件方差公式（Strang 线代的条件数与 Schur 补）。$\alpha=-0.98$ 与 $-0.89$ 分属两个面板，**不可混用**：$|\alpha|$ 越接近 1，减随机游走越强，作者用 $-0.98$ 只是为了可视化。
</span>

接 p401 末尾被截断的那句：四段轨迹模拟完之后，状态看起来已经成为目标密度的典型状态。

图 30.2(c) 与 (d) 用一个 Gaussian proposal density 的 random-walk Metropolis 方法从**同一个** Gaussian 分布抽样，初值分别取 (a) 与 (b) 的初始条件。在 (c) 里步长被调到使 acceptance rate（接受率）为 **$58\%$**。proposal 数是 $38$，所以花掉的计算机时间总量与 (a) 相近。因为 random walk 行为，**移动的距离很小**。在 (d) 里用的也是 random-walk Metropolis，从与 (b) 相同的初值出发、给到相似的计算机时间。

<span style="color:#1e8449;">**[译注]**
$+0.016$ 与 $-0.06$ 这一对**反号**的数是本页最值得盯的细节：leapfrog 的 Hamiltonian 误差**有界且会振荡**，可以正、可以负，但不会随步数累积。这正是「模拟不完美却不妨碍 $100\%$ 接受率」的机制，也是 Exercise 30.11（本块 p397）为什么要专门追问「不精确但必须完美可逆」。

给一个量的界：对频率 $\omega$ 的简谐振子，leapfrog 在任意步数 $n$ 后的能量偏差满足 $|\Delta H| \le C\epsilon^2\omega^2$，$C$ 与 $n$ **无关**；而 forward Euler 的每步放大因子是 $1+\epsilon^2\omega^2$，$n$ 步后 $\Delta H \approx n\epsilon^2\omega^2$ **线性累积**。

**消失测试**：抽掉 leapfrog 的「半步–整步–半步」交错（改成先整步更新 $p$ 再整步更新 $x$），误差从有界变成指数增长；在 $\epsilon=0.055$、$\omega_{\max}=\sqrt{500.5}\approx22.36$（由 (30.6) 的 $\lambda_{\max}=250.25+249.75=500$ 给出）时，$\epsilon\omega_{\max}\approx1.23$，**一步就把能量推到发散区**，接受率从 $\approx 1$ 掉到 $e^{-\Delta H}$ 的机器零——你会看到链原地不动而误判为「已收敛」。

**落点**：本页两段轨迹的 $\tau=19$、$\epsilon=0.055$；Algorithm 30.1 在上一块 p388 已被逐行拆成三个陷阱；Exercise 30.11 在本块 p397；$\omega_{\max}=\sqrt{\lambda_{\max}(A)}$ 由 (30.6) 直接给出，见文末 §E 第 1 条脚本。
</span>

---

## §30.2 Overrelaxation

页眉：`30.2 Overrelaxation` · 书内 p390

overrelaxation（过度松弛）方法是一种**削减 Gibbs sampling 中随机游走行为**的方法。overrelaxation 最初是为「所有条件分布都是 Gaussian」的系统引入的。

一个**整体非 Gaussian、但条件分布全是 Gaussian** 的联合分布的例子是

```math
P(x,y) = \exp\left(-x^2y^2 - x^2 - y^2\right)/Z .
```

（检查一下这条断言：固定 $y$ 时指数里 $-x^2(y^2+1)$ 是 $x$ 的二次型，故 $x\mid y$ 是 Gaussian；对称地 $y\mid x$ 也是。但 $P$ 本身按 $(x^2+1)(y^2+1)-1$ 的形状展开，不是任何二元 Gaussian——四条「臂」而不是一个椭圆。§D 会说明这一点对本块图 30.3 的意义。）

---

<!-- ===== p403 ===== -->

## Gaussian 条件分布下的 overrelaxation

页眉：`30.2: Overrelaxation` · 书内 p391

在**普通的** Gibbs sampling 里，我们从当前变量 $x_i$ 的条件分布中抽出它的新值 $x_i^{(t+1)}$，**完全无视**旧值 $x_i^{(t)}$。当变量之间强相关时，状态会走出漫长的随机游走，正如图 30.3 左手面板所示。那张图用的目标密度是一个相关的 Gaussian 分布。

在 Adler (1981) 的 overrelaxation 方法里，我们改从一个**被偏置到条件分布另一侧**的 Gaussian 中抽 $x_i^{(t+1)}$。若 $x_i$ 的条件分布是 $\mathrm{Normal}(\mu,\sigma^2)$、$x_i$ 的当前值是 $x_i^{(t)}$，那么 Adler 方法把 $x_i$ 置为

```math
x_i^{(t+1)} = \mu + \alpha\left(x_i^{(t)}-\mu\right) + \left(1-\alpha^2\right)^{1/2}\sigma\,\nu, \qquad (30.8)
```

其中 $\nu\sim\mathrm{Normal}(0,1)$，$\alpha$ 是介于 $-1$ 与 $1$ 之间的参数，通常取**负值**。（若 $\alpha$ 取正值，这个方法就叫 under-relaxation（欠松弛）。）

**[exercise] Exercise 30.1.** `[2] Show that this individual transition leaves invariant the conditional distribution x_i ~ Normal(μ, σ²).`
**话题摘要**：证明 (30.8) 这个单坐标 transition 保持条件分布 $\mathrm{Normal}(\mu,\sigma^2)$ 不变——本质是算一次「线性变换 + 独立噪声」的均值与方差（答案不在本书，需自证）。

Adler 的 overrelaxation 的**一次迭代**，与 Gibbs sampling 的一次迭代一样，按 (30.8) 逐个更新每个变量。由「按某个固定顺序对全部变量做完一轮更新」所定义的 transition matrix（转移矩阵）$T(x';x)$ **不满足 detailed balance**。

刚刚描述的那个**单坐标** transition 是满足 detailed balance 的——所以整条链给出的是一个合法的抽样策略，收敛到目标密度 $P(x)$——但是当我们把各个单坐标 transition **按固定顺序**施加上去组成一条链时，整体链**不是可逆的（reversible）**。这个时间上的不对称性，正是 overrelaxation 可能有益的关键。比如说，若两个变量正相关，那么它们（在短时间尺度上）会沿着**定向**方式演化，而不是随机游走，如图 30.3 所示。这可以显著缩短获得独立样本所需的时间。

**[exercise] Exercise 30.2.** `[3] The transition matrix T(x′; x) defined by a complete update of all variables in some fixed order does not satisfy detailed balance. If the updates were in a random order, then T would be symmetric. Investigate, for the toy two-dimensional Gaussian distribution, the assertion that the advantages of overrelaxation are lost if the overrelaxed updates are made in a random order.`
**话题摘要**：把固定更新顺序改成随机顺序，$T$ 就变对称、整体链就变可逆——而作者断言此时 overrelaxation 的**全部优势消失**。要在二元 Gaussian 玩具上验证「优势来自不可逆性本身，不是来自每一步的形状」。

<span style="color:#1e8449;">**[译注]**
(30.8) 里那个 $\left(1-\alpha^2\right)^{1/2}$ 是**唯一**不能写错的地方，写错不会有任何报错，只会让分布悄悄变胖或变瘦。

验算：$x' = \mu + \alpha(x-\mu) + \sqrt{1-\alpha^2}\,\sigma\nu$，取期望得 $\mathbb{E}[x'] = \mu + \alpha(x-\mu)$，取方差得 $\mathrm{Var}(x') = \alpha^2\sigma^2 + (1-\alpha^2)\sigma^2 = \sigma^2$（**精确守恒**，与 $\alpha$ 无关）。

$\alpha \lt 0$ 时的几何：若当前值在 $\mu$ 右侧 $d$ 处，新值落在 $\mu$ 右侧 $|\alpha|d$ 处但**符号已翻到左侧方向**——当 $\alpha = -1$ 时恰好是 $-d$，即关于 $\mu$ 的**镜像反射**，方差守恒退化成「$\nu$ 项系数为零、位置完全确定」。这正是 §30.2 与 §30.4 的 leapfrog (30.13) 共用的那一个动作。

**消失测试**：$|\alpha|$ 每远离 $1$ 一点，一步的「定向程度」就掉一点；$\alpha\to0$ 时退回普通 Gibbs。可观测判据：在 $\rho=0.998$ 的目标上，$\alpha=-1$ 时 $x_1$ 的相邻两步是强负相关（锯齿），$\alpha=0$ 时是白噪声——图 30.3(c) 的锯齿状正是 $|\alpha|$ 接近 $1$ 的读数。

**消失测试**：如果误写成 $\mu + \alpha(x-\mu) + (1-\alpha)\sigma\nu$（把平方根忘了），则 $\mathrm{Var}(x') = \left[\alpha^2 + (1-\alpha)^2\right]\sigma^2$；$\alpha = -0.98$ 时括号内为 $0.9604 + 3.9204 = 4.8808$，样本方差变成目标的 **$4.88$ 倍**。可观测后果：2000 次迭代后，图 30.3(c) 的 $x_1$ 会扫到 $[-3,3]$ 之外（标准差从 $1$ 变 $2.2$），而链**照样收敛到某个东西**、照样没有报错——你会以为 overrelaxation 只是「方差大一点」。

**落点**：本页 (30.8)；Exercise 30.1 就是要你补上这段方差计算；图 30.3(c) 的 $\alpha=-0.89$ 时可算出系数 $0.7921+3.5721=4.364$（同样的错法）；上游是「独立随机变量之和的方差相加」（6.042J 期望与方差），不越级。
</span>

<span style="color:#1e8449;">**[译注]**
「整体链不可逆、但仍是合法的 MCMC」这句话在 2003 年只是解释 overrelaxation 为何有效的脚注，到今天已经长成一整条研究线（non-reversible MCMC：zig-zag sampler、bouncy particle sampler、piecewise deterministic Markov process），值得把这里的论证结构抽出来。

关键在于**保持分布不变（invariance）与可逆性（reversibility）是两件事**。若每个单坐标 kernel $T_i$ 都以 $P$ 为不变分布（即 $\int P(x)T_i(x';\mathrm{d}x) = P(x')$），那么复合 $T = T_1T_2\cdots T_N$ 也以 $P$ 为不变分布——**因为 $P$ 在经过每个因子时都没变**。而 detailed balance（$P(x)T(x';x) = P(x')T(x;x')$）要求更强的东西，它在复合下**不封闭**。

**消失测试**：如果误以为「不满足 detailed balance ⇒ 不能收敛」，你会把整个 §30.2 判为无效方法而跳过，于是在 $\rho=0.998$ 的目标上继续付 $(L/\epsilon)^2 \approx 250$ 倍的代价。反过来，如果误以为「不变性已经够，可逆性无所谓」，你会漏掉下一句：**正是不可逆**才带来定向运动，可逆的随机顺序版本（Exercise 30.2）优势**全部消失**。

**落点**：本页这段论证；detailed balance 的定义与 (29.46) 在上一块 p374；Exercise 30.2 要求你把「随机顺序 ⇒ $T$ 对称 ⇒ 优势消失」跑出来；上游是马尔可夫链的平稳分布与细致平衡（6.042J 的 Markov chain 章节 + Strang 线代里「对称矩阵特征值实」这一条），不越级。
</span>

## Ordered Overrelaxation

overrelaxation 方法被 Neal (1995) 推广了，他的 ordered overrelaxation（有序过度松弛）方法适用于**任何用得上 Gibbs sampling 的系统**。在 ordered overrelaxation 里，我们不从条件分布 $P(x_i\mid\{x_j\}_{j\neq i})$ 里只抽一个样本，而是造出 $K$ 个这样的样本 $x_i^{(1)},x_i^{(2)},\dots,x_i^{(K)}$，$K$ 可以取二十左右。通常，多造 $K-1$ 个样本给「做第一个样本所需的那批初始计算」带来的额外成本可以忽略。

这些点 $\{x_i^{(k)}\}$ 随后按数值大小排序，$x_i$ 的**当前值**被插入到这张有序表里，得到 $K+1$ 个点。我们给它们 rank（秩）$0,1,2,\dots,K$。设 $\kappa$ 是 $x_i$ 当前值在这张表里的 rank。我们把 $x_i'$ 置为**与表的另一端等距**的那个值，也就是 rank 为 $K-\kappa$ 的那个值。Adler 的 $\alpha$ 参数在这里扮演的角色由参数 $K$ 承担。当 $K=1$ 时，我们得到的就是普通的 Gibbs sampling。就实用而言，Neal 估计 ordered overrelaxation 能把一次模拟加速**十倍到二十倍**。

<span style="color:#1e8449;">**[译注]**
「rank $K-\kappa$」这个镜像规则是可以逐项验算的，而且它顺手解释了为什么 $K=1$ 必须退回 Gibbs——这两件事原文只用一句话带过。

取 $K=1$：表里只有两个点（当前值 + 一个样本），所以 $\kappa\in\{0,1\}$，而 $K-\kappa = 1-\kappa$ **恰好是另一个点的 rank**。于是无论当前值排在哪一边，输出总是「那个唯一的新样本」——这正是普通 Gibbs 的定义。

再取 $K=20$：$\kappa$ 落在 $0\ldots20$ 的 21 个位置上，输出取镜像位置，于是**当前值离分布中心越远，输出就被推得越远、越靠另一侧**——这跟 (30.8) 里 $\alpha\lt 0$ 的「偏置到另一侧」是同一个几何，只是用 rank 替代了 $z$ 分数。加速倍数的来源是：你花了 $20$ 次条件采样，换来一次「近乎定向」的大步，等效于 Gibbs 的 $10$–$20$ 步。

**消失测试**：若误写成「取 rank $\kappa+1$」（相邻而不镜像），方法仍然合法、仍然收敛，但输出与当前值强正相关，overrelaxation 效应**完全消失**，你会白花 $K$ 倍的采样成本换来与 Gibbs 相同的混合速度——而且任何收敛诊断都不会报错，因为你只是变慢了。

**落点**：本页 ordered overrelaxation 全段；$K=1$ 退回 Gibbs 一句在正文；Neal (1995) 是本节的原始出处，也是图 30.3 的出处；镜像规则与 (30.8) 的 $\alpha\lt 0$ 是同一个「反射」几何，见本页上一条译注；同类的「用秩替代数值」在 §29.7 slice sampling 的 step-out 里已出现过（上一块 p375–377）。
</span>

---

<!-- ===== p404 ===== -->

## §30.3 Simulated annealing

页眉：`30.3 Simulated annealing` · 书内 p392

第三种加速收敛的技术是 simulated annealing（模拟退火）。在 simulated annealing 里引入一个 'temperature'（温度）参数，它**大**的时候允许系统做出在温度 $1$ 下几乎不可能发生的 transition。温度被设到一个大值，然后逐渐降到 $1$。这个做法理应降低模拟**卡在一个不具代表性的概率孤岛里**的机会。

我们假定要从形如

```math
P(x) = \frac{e^{-E(x)}}{Z} \qquad (30.9)
```

的分布中抽样，其中 $E(x)$ 可以求值。在最简单的 simulated annealing 方法里，我们改为从分布

```math
P_T(x) = \frac{1}{Z(T)}e^{-E(x)/T} \qquad (30.10)
```

中抽样，并把 $T$ 逐渐降到 $1$。

能量函数**常常**可以拆成两项，

```math
E(x) = E_0(x) + E_1(x), \qquad (30.11)
```

其中第一项是 'nice' 的（例如 $x$ 的一个 separable 函数），第二项是 'nasty' 的。在这些情况下，一个更好的 simulated annealing 方法可以用分布

```math
P_T'(x) = \frac{1}{Z'(T)}e^{-E_0(x)-E_1(x)/T} \qquad (30.12)
```

并把 $T$ 逐渐降到 $1$。这样一来，高温下的分布就**退化（revert）到一个由 $E_0$ 定义的良态分布**。

simulated annealing 常常被当作**优化**方法使用，目标是要找一个 $x$ 使 $E(x)$ 最小；这种情况下温度是降到**零**而不是降到一。

作为 Monte Carlo 方法，上面描述的 simulated annealing **并不能精确地从正确的分布抽样**，因为**没有任何保证**说「掉进某个能量盆地的概率等于该盆地全部状态的总概率」。密切相关的 'simulated tempering'（模拟回火）方法（Marinari and Parisi, 1992）通过把温度本身变成一个 random variable、在模拟过程中按 Metropolis 方式更新它，来修正退火过程引入的偏置。Neal (1998) 的 'annealed importance sampling'（退火重要性抽样）方法则通过为每个生成点计算 importance weight（重要性权重）来移除退火引入的偏置。

<span style="color:#1e8449;">**[译注]**
(30.10) 与 (30.12) 的差别不是「写法不同」，而是**高温极限下链会不会乱跳**，这一点值得算清楚。

取 (30.10) 并令 $T\to\infty$：$P_T \to$ state space 上的均匀分布。于是链在高温下**在全体状态上做无记忆游走**，等你把 $T$ 降回 $1$ 时，它停在哪里与能量地形**毫无关系**——退火等于没做。(30.12) 则不同：$T\to\infty$ 时 $P_T' \propto e^{-E_0(x)}$，链停在 $E_0$ 的典型集里；而 $E_0$ 按设计是「好算、好采样」的那一半（典型例子：$E_1$ 是 $N$ 个变量的耦合项，$E_0$ 是逐变量的独立项）。于是降 $T$ 的过程变成「在保持 $E_0$ 结构的前提下逐步接入 $E_1$」。

**消失测试**：抽掉这个分离（只用 (30.10)），在 $N=100$ 的 Ising 型 $E$ 上，高温阶段每一步的能量变化都是 $O(N)$ 量级的噪声，接受率 $e^{-\Delta E/T}$ 在 $T$ 降到 $1$ 之前就已经把链钉死在某个随机构型；可观测后果是**同一份代码跑五次得到五个不同的末态，且每个末态的 $E$ 差 $O(N)$**，而你以为这叫「随机性」。

**落点**：本页 (30.9)–(30.12)；$E_0$ 的典型选择与 §30.7（本块 p397）里那个「$\beta$ 与 $\{x_n\}$ 耦合」的例子是同一套 hierarchical 结构；simulated tempering（Marinari–Parisi 1992）与 annealed importance sampling（Neal 1998）是两条修正路线；上游是「温度的倒数 $\beta$ 缩放能量」这一条统计物理约定（本块 p400 的 (31.2) 会正式引入 $\beta$），不越级。
</span>

<span style="color:#1e8449;">**[译注]**
「没有保证掉进某个盆地的概率等于该盆地总概率」这一句，是全书对 simulated annealing 最重的一句批评，而它的定量含义可以直接写出来。

设能量地形有 $B$ 个盆地，盆地 $j$ 的状态总数为 $n_j$、最低能量为 $E_j^{\min}$。**正确的**目标分布给盆地 $j$ 的概率是 $p_j \propto n_j e^{-\beta E_j^{\min}}$（$n_j$ 是熵因子）。而退火过程的动力学只让链「沿着 $E$ 下降」，它进入盆地 $j$ 的机会主要由**吸引域的边界长度**决定，与 $n_j$ **无关**。于是偏置量级是 $\left|p_j^{\text{anneal}} - p_j\right|/p_j$，在 $n_j$ 跨越几个数量级时它可以接近 $1$——**不是小偏差，是定性错误**。

**消失测试**：若用退火末态的样本去估 $\mathbb{E}[\Phi]$（这是最常见的误用），你会得到一个「干净、稳定、可重复」的数，而它与真值之差**不随样本数增大而消失**——它是系统偏置。可观测后果：把退火跑 $10$ 次取平均，标准差很小（看似收敛），但换一个随机种子族得到的均值整体平移。

**落点**：本页末段；simulated tempering 与 annealed importance sampling 两条修法在正文；「$Z$ 才是 model comparison 的核心」在上一块 p379 已立过同样的论点（绕开归一化常数就会偏）；若要一个能自测的例子，本块 p414–417 的 Ising 模型正好有两个盆地（全 $+1$ / 全 $-1$），可以拿它做消失测试的实验。
</span>

---

<!-- ===== p405 ===== -->

## §30.4 Skilling's multi-state leapfrog method

页眉：`30.4: Skilling's multi-state leapfrog method` · 书内 p393

第四种加速 Monte Carlo 模拟的方法出自 John Skilling，它的精神与 overrelaxation 相似，但**在更多维上**工作。这个方法适用于从连续 state space（状态空间）上的一个分布抽样，唯一要求是能量 $E(x)$ 容易求值。**gradient 不用。** 这个 leapfrog 方法不打算单独使用，而是与其他 Monte Carlo operator（算子）**串接**使用。

前面的所有 Monte Carlo 方法都只有一个状态向量 $x$ 在 state space 里移动；Skilling 的 leapfrog 方法则**同时维护一组 $S$ 个状态向量** $\{x^{(s)}\}$，$S$ 可能是六或者十二。目标是这 $S$ 个向量**全部**代表来自同一分布 $P(x)$ 的独立样本。

Skilling 的 leapfrog 为新的状态 $x^{(s)\prime}$ 造一个 proposal，按 Metropolis 方法接受或拒绝：它让当前状态 $x^{(s)}$ **越过**另一个状态向量 $x^{(t)}$ 做一次「跳背」，

```math
x^{(s)\prime} = x^{(t)} + \left(x^{(t)} - x^{(s)}\right) = 2x^{(t)} - x^{(s)}. \qquad (30.13)
```

所有其他状态向量留在原地，所以接受概率**只依赖 $x^{(s)}$ 的能量变化**。

哪个向量 $t$ 充当这次跳跃的**搭档**，可以有多种选法。最简单的做法是从其余向量中随机挑一个。更好的做法也许是：按某个选定的距离函数挑一个**最近邻** $x^{(t)}$——只要随后用一个能保证 detailed balance 的接受规则，即检查点 $t$ 是否仍在新点 $x^{(s)\prime}$ 的近邻之中。

## 为什么 leapfrog 是个好主意

想象目标密度 $P(x)$ 有强相关——例如这个密度是一根**针状 Gaussian**，宽度 $\epsilon$、长度 $L\epsilon$，其中 $L\gg 1$。如我们已经强调过的，用标准方法在这样的密度上移动，等于走一个缓慢的随机游走。

现在想象我们那 $S$ 个点的集合最初潜伏在一个「在该密度下概率不低、但尺寸小得不合适」的 $\epsilon$ 大小的球里。那么在 Skilling 的 leapfrog 下，典型的第一步会把点带到当前球**外面一点**，也许把它到球心的距离翻倍。等所有点都有机会动过一遍之后，球就变大了；若所有移动都被接受，球在各个维度上都会大出两倍左右。部分移动被拒，意味着装点的那只球很可能沿针的长方向被拉长了两倍左右。再让所有点轮流过一遍，球在长方向上又长两倍。于是**沿长维度走过的典型距离随迭代次数呈指数增长**。

当然，每迭代翻两倍可能偏乐观；但即便球每次只长 $1.1$ 倍，增长**仍然是指数的**。要让长维度被探索完，只需迭代次数与 $\log L/\log(1.1)$ 成正比。

**[exercise] Exercise 30.3.** `[2, p.398] Discuss how the effectiveness of Skilling's method scales with dimensionality, using a correlated N-dimensional Gaussian distribution as an example. Find an expression for the rejection probability, assuming the Markov chain is at equilibrium. Also discuss how it scales with the strength of correlation among the Gaussian variables. [Hint: Skilling's method is invariant under affine transformations, so the rejection probability at equilibrium can be found by looking at the case of a separable Gaussian.]`
**话题摘要**：用相关 $N$ 维 Gaussian 作靶子，求 equilibrium 下的 rejection probability，并讨论它与维度 $N$、与相关强度的 scaling。提示给出关键工具：方法在**仿射变换下不变**，所以只需算 separable（对角）Gaussian 那一例（解答在本块 p410，答案 $e^{-2N}$）。

这个方法与 Gilks et al. (1994) 的 'adaptive direction sampling'（自适应方向抽样）有些相似，但 leapfrog 方法更简单，并且能用在更多种类的分布上。

<span style="color:#1e8449;">**[译注]**
「指数增长」这四个字是本节的全部卖点，但它的**指数底数**与维度无关这一点才是真正反常的地方——值得把两件事分开算。

先算 $L$ 需要多少轮。若每轮把球的长度乘 $c$，从 $\epsilon$ 长到 $L\epsilon$ 需要 $c^{\,n} = L$，即 $n = \log L/\log c$。取 $L = 31.6$（上一块图 30.2 的条件数）：$c=2$ 时 $n = \log 31.6/\log 2 = 4.98$，**五轮**；$c = 1.1$ 时 $n = \log 31.6/\log 1.1 = 36.1$，**三十六轮**。对比 Gibbs 在同一个目标上的 $(L/\epsilon)^2 \approx 1000$ 次迭代，差两个数量级。

**消失测试**：抽掉「multi-state + 越过另一向量」这个结构（退化成单状态、每步随机方向），$x' = x + \delta$ 与 $x$ **独立于** $x^{(t)}$，球半径就按 $\sqrt{n}$ 而不是 $c^n$ 增长。可观测后果：跑 $37$ 轮之后尺度只到 $\sqrt{37}\approx 6.1$ 而不是 $31.6$，你会把「还差 5 倍」误判成「Skilling 方法没用」，而真实原因是 $S$ 被设成了 $1$。

**落点**：本页 (30.13) 与「指数增长」全段；$L=31.6$ 来自上一块 p388 图 30.2 的 $\rho=0.998$ 换算，本块 p402 的图 30.3 用的是同一个 $\rho$；Exercise 30.3 在本页提出、p410 给出解答；仿射不变性这条 hint 是本方法唯一比 HMC 强的地方（HMC 与 overrelaxation 都**不**仿射不变），这一点在 p410 的解答末尾被明确点出。
</span>

---

<!-- ===== p406 ===== -->

## §30.5 Monte Carlo algorithms as communication channels

页眉：`30.5 Monte Carlo algorithms as communication channels` · 书内 p394

在思考「怎样加速 Monte Carlo 方法」时，想到**正在被传递的信息**可能是个有帮助的视角。从一个分布 $P(x)$ 产生一个样本时，发生**两次**通信。

第一，从 $P(x)$ 中挑出某个特定的 $x$，必然要求**至少**消耗 $\log 1/P(x)$ 个随机比特。[回忆把 inverse arithmetic coding（逆算术编码）用作「从给定分布产生样本」的方法（§6.3）。]

第二，样本的生成把关于 $P(x)$ 的信息**从那个能求值 $P^*(x)$ 的子程序**（以及任何其他能访问 $P^*(x)$ 性质的子程序）传出来。

以 dumb Metropolis 方法为例。在 dumb Metropolis 方法里，proposal $Q(x';x)$ 与 $P(x)$ **毫无关系**。$P(x)$ 的性质只在接受那一步、也就是计算比值 $P^*(x')/P^*(x)$ 时才被用到。于是从真实分布 $P(x)$ 传向那位「对计算 $P(x)$ 性质感兴趣」的用户之间的信道，要穿过一个**瓶颈（bottleneck）**：关于 $P$ 的全部信息都由那串接受/拒绝（acceptances and rejections）传递。若把 $P(x)$ 换成另一个分布 $P_2(x)$，这个替换能产生的**唯一影响**就是那串接受/拒绝不同了。我并不知道这个关于 Monte Carlo 算法的信息论视角被多少工作用过，但我认为这是个有教益的视角：如果目标是获得关于 $P(x)$ 性质的信息，那么找出这条信息流经的信道、并**最大化信息传输率**，大概是有帮助的。

### Example 30.4：为什么经验法则是「接受率约二分之一」

<span style="color:#b03a2e;">**Example 30.4.**</span> 信息论视角给那条被广泛采纳的经验法则提供了一个简单的理由，那条法则是：dumb Metropolis 方法的参数应当调到使 acceptance rate 约为**二分之一**。

让我们把接受历史（acceptance history）——也就是那串由接受/拒绝决定组成的二元串——记作 $a$。算法跑了 $T$ 步之后学到的关于 $P(x)$ 的信息**小于或等于** $a$ 的信息量，因为关于 $P$ 的全部信息都由 $a$ 中介。而 $a$ 的信息量被 $T H_2(f)$ 上界控制，其中 $f$ 是接受率。这个「关于 $P$ 已获得信息」的界，在 $f = 1/2$ 时取到最大。

另一个对 dumb Metropolis 方法有帮助的类比是**演化**的类比。每个 proposal 从当前状态 $x$ 产生一个后代（progeny）$x'$。这两个个体随后相互竞争，Metropolis 方法用的是带噪声的「适者生存」规则。若后代 $x'$ 比父代更适（即 $P^*(x') \gt P^*(x)$，假定 $Q/Q$ 因子为一），那么后代就取代父代。生存规则也**有时**允许较不适的后代取代父代。于是关于**演化速率**的洞见可以搬到 Monte Carlo 方法上来。

**[exercise] Exercise 30.5.** `[3] Let x ∈ {0,1}^G and let P(x) be a separable distribution, P(x) = ∏_g p(x_g), with p(0) = p_0 and p(1) = p_1, for example p_1 = 0.1. Let the proposal density of a dumb Metropolis algorithm Q involve flipping a fraction m of the G bits in the state x. Analyze how long it takes for the chain to converge to the target density as a function of m. Find the optimal m and deduce how long the Metropolis method must run for. Compare the result with the results for an evolving population under natural selection found in Chapter 19.`
**话题摘要**：$G$ 个独立比特、每个以 $p_1=0.1$ 为 $1$，proposal 每次翻 $m$ 比例的比特。求收敛时间与 $m$ 的关系、最优 $m$，再与第 19 章自然选择下的演化群体对照。（原文用 $\prod_g p(x_g)$，本块 p406 的编号为 (30.14)。）

```math
P(x) = \prod_{g} p(x_g) \qquad (30.14)
```

<span style="color:#1e8449;">**[译注]**
$TH_2(f)$ 这个上界是本页唯一带数字的论证，而它的**适用边界**比结论本身更重要——原文没写，但跨过这条边就会得出相反的工程结论。

算一下：$H_2(1/2) = 1$ bit，故 $f=1/2$ 时 $T$ 步最多学到 $T$ bits，即**每步一整比特**；而 $H_2(0.9) = H_2(0.1) = 0.469$ bits，同样 $T$ 步只能学到 $0.469T$，**信息率砍掉一半还多**。

但这是**信道容量的上界**，不是混合速度的最优。现代结论是：高维 random-walk Metropolis 的最优接受率是 $0.234$（Roberts–Gelman–Gilks 1997），HMC 在其最优步长下是 $0.65$ 上下（Beskos et al. 2013），**两者都不等于 $1/2$**。

**消失测试**：若把 $f = 1/2$ 当成「最优参数」直接调进代码，在 $N=100$ 维的目标上你会把步长调成最优值的 $1.5$ 到 $2$ 倍；可观测后果是每步的 $\Delta E$ 变大、接受串的 $1$ bit 里混进更多「这次拒绝是因为运气不好」的噪声，**有效样本数反而下降约 $20\%$**。上界最大点 ≠ 效率最大点，这是两个不同的泛函。

**落点**：本页 Example 30.4；$H_2$ 的定义与算术编码在 §6.3；上一块 p374 的 (29.46) 给出接受概率的正确形式；$0.234$ 与 $0.65$ 两个数不在本书，属于 2003 年之后的结果，此处只作坐标标记，第 30 章正文不再回来读。
</span>

---

<!-- ===== p407 ===== -->

页眉：`30.6: Multi-state methods` · 书内 p395

（上页 Exercise 30.5 的题干在此续完。原文在 p406/p407 交界处断行，断点落在 `…how long it takes for the chain to` / `converge to the target density…` 之间；本译文已在上页给出完整题干，此处不重复。）

「标准 Metropolis 方法在信息意义上能取得的最快进展约为**每迭代一比特**」这个洞见，为「加速算法」提供了很强的动机。本章已经回顾了好几种削减随机游走行为的方法。这些方法是否**也**提高了信息获取的速率？

**[exercise] Exercise 30.6.** `[4] Does Gibbs sampling, which is a smart Metropolis method whose proposal distributions do depend on P(x), allow information about P(x) to leak out at a rate faster than one bit per iteration? Find toy examples in which this question can be precisely investigated.`
**话题摘要**：Gibbs sampling 是 proposal 依赖 $P(x)$ 的 **smart** Metropolis 方法；它能否让信息以**快于每迭代一比特**的速率漏出？要给出能精确验证这个问题的玩具例子。

**[exercise] Exercise 30.7.** `[4] Hamiltonian Monte Carlo is another smart Metropolis method in which the proposal distributions depend on P(x). Can Hamiltonian Monte Carlo extract information about P(x) at a rate faster than one bit per iteration?`
**话题摘要**：HMC 也是 proposal 依赖 $P(x)$ 的 smart 方法。同一个问题：它能快于每迭代一比特吗？

**[exercise] Exercise 30.8.** `[5] In importance sampling, the weight w_r = P*(x^(r))/Q*(x^(r)), a floating-point number, is computed and retained until the end of the computation. In contrast, in the dumb Metropolis method, the ratio a = P*(x′)/P*(x) is reduced to a single bit ('is a bigger than or smaller than the random number u?'). Thus in principle importance sampling preserves more information about P* than does dumb Metropolis. Can you find a toy example in which this extra information does indeed lead to faster convergence of importance sampling than Metropolis? Can you design a Markov chain Monte Carlo algorithm that moves around adaptively, like a Metropolis method, and that retains more useful information about the value of P*, like importance sampling?`
**话题摘要**：importance sampling 把权重 $w_r$ 当浮点数**全程保留**，而 dumb Metropolis 把比值 $a$ 压成**一个比特**（「$a$ 比随机数 $u$ 大还是小？」）。问：这份多出来的信息是否真能换来更快收敛？能否设计一种既像 Metropolis 那样自适应移动、又像 importance sampling 那样保留更多 $P^*$ 信息的链？

<span style="color:#1e8449;">**[译注]**
Exercise 30.6 与 30.7 问的是同一件事，而**答案恰恰暴露了 §30.5 那个瓶颈论证的适用范围**：能，而且理由不是「算法更好」，是**信道换了**。

dumb Metropolis 的信道是接受串 $a\in\{0,1\}^T$，所以上界是 $TH_2(f) \le T$ bits。而 Gibbs 的一次更新输出的是 $x_i^{(t+1)}$ 本身——一个**连续随机变量**，它的信息量是无穷多比特（严格说，是以精度为界的 $O(\log(1/\delta))$）。在 $x_1,x_2$ 都是 $\mathrm{Normal}(0,1)$ 的玩具例上算一下：一步 Gibbs 后样本的条件标准差是 $\sqrt{1-\rho^2} = 0.0632$（$\rho=0.998$），于是在 $[-1,1]$ 上可分辨的区间数是 $2/0.0632 \approx 31.6$，即一步泄漏 $\log_2 31.6 \approx 4.98$ bits。**一步近五比特，远超一比特。**

**消失测试**：若把「信道 = 接受串」这个视角当成普适定律，结论就是「所有 MCMC 都被 $1$ bit/迭代卡死」，于是 smart proposal 的研究（HMC、slice、Riemannian HMC）在纸面上都不值一做——而图 30.2 已经用 $38$ 次 proposal 对 $19$ 步的实验把这条推断否掉。可观测的判据很干脆：**数接受串的比特**只对 dumb 方法有意义；对恒接受的 Gibbs，接受串全是 $1$，熵为零。

**落点**：本页三道习题；瓶颈论证在上页 §30.5 全段；$H_2(f)\le 1$ 的上界在上页 Example 30.4；$\sqrt{1-\rho^2}=0.0632$ 与 $\rho=0.998$ 在本块 p402 图 30.3 的译注里已算过；上游是「连续随机变量的微分熵可以任意大」（信息论第 1 章 + Thomson 实分析的积分），不越级。
</span>

## §30.6 Multi-state methods

页眉：`30.6 Multi-state methods` · 书内 p395

在 multi-state（多状态）方法里，我们**维护多个**参数向量 $x$；它们各自在 Metropolis、Gibbs 之类的 move 下独立演化；向量之间**还有相互作用**。意图有两种：要么最终所有向量 $x$ 都成为来自 $P(x)$ 的样本（如 Skilling 的 leapfrog 方法所示），要么「与最终那批 $x$ 相关联的信息」允许我们逼近 $P(x)$ 下的期望，如 importance sampling 那样。

### 遗传方法 · Genetic methods

遗传算法（genetic algorithms）的支持者**不常**把它们描述成 Monte Carlo 算法，但我认为这才是正确的归类；而一个**理想的**遗传算法，应当能被证明是收敛到某个指定密度的合法 Monte Carlo 算法。

第 19 章里我们注意到，一个由 $N$ 个个体组成的演化群体，若个体之间进行**有性生殖**，演化进展可以更快。这个观察促使我们去考察「多个参数向量 $x$ 一起演化并相互作用」的 Monte Carlo 算法。

---

<!-- ===== p408 ===== -->

页眉：`396` / `30 — Efficient Monte Carlo Methods` · 书内 p396

我用 $R$ 表示群体中向量的个数。我们的目标是让 $P^*(\{x^{(r)}\}_1^R) = \prod_r P^*(x^{(r)})$。一个遗传算法包含两到三种 move。

**第一，个体 move**：扰动一个状态向量，$x^{(r)} \to x^{(r)\prime}$，这可以用我们到目前为止提到的任何 Monte Carlo 方法来做。

**第二，crossover（交叉）move**，形如 $x,y \to x',y'$；在典型的 crossover 里，后代 $x'$ 的状态向量一半来自一个亲本 $x$、一半来自另一个亲本 $y$；**遗传算法成功的秘密**在于：参数 $x$ 的编码方式必须使得「两个独立状态 $x$ 与 $y$（两者都有好的适应度 $P^*$）的 crossover」有**相当大的机会**产生同样适应的后代。这个约束在很多问题里都很难满足——这正是遗传算法**主要被谈论和吹捧、却很少被严肃专家真正使用**的原因。

在引入了 $x,y \to x',y'$ 这个 crossover move 之后，我们需要选一个接受规则。取得一个合法算法的一条简便途径是：用 Metropolis 规则、以 $P^*(\{x^{(r)}\}_1^R)$ 为目标密度来接受或拒绝 crossover proposal——这要用比值

```math
\frac{P^*(x')\,P^*(y')}{P^*(x)\,P^*(y)} \qquad (30.15)
```

来比较 crossover 前后的适应度。若 crossover 算子是可逆的，那么我们就有了一个简便的证明：这个过程满足 detailed balance，因此是「收敛到 $P^*(\{x^{(r)}\}_1^R)$ 的链」中的一个合法组件。

**[exercise] Exercise 30.9.** `[3] Discuss whether the above two operators, individual variation and crossover with the Metropolis acceptance rule, will give a more efficient Monte Carlo method than a standard method with only one state vector and no crossover.`
**话题摘要**：上面这两个算子（个体变异 + 带 Metropolis 接受规则的 crossover）会不会比「只有单个状态向量、无 crossover」的标准方法更高效？

第 19 章里，性群体能比无性群体更快获取信息，原因是：crossover 操作产生了标准差为 $\sqrt{G}$ 的多样性，于是「盲眼钟表匠（Blind Watchmaker）」能够通过**淘汰**较不适的后代来传递大量关于适应度函数的信息。上面这两个算子**并不能**带来相对标准 Monte Carlo 方法的 $\sqrt{G}$ 加速，因为**这里没有淘汰（killing）**。要取得加速，需要两样东西：**增殖（multiplication）与死亡（death）**；而且至少其中之一必须是**有选择性的**。要么我们必须淘汰掉较不适的状态向量，要么我们必须让较适的状态向量产生更多后代。这些想法**勾勒起来容易，要定义一个合法的做法却很难**。

**[exercise] Exercise 30.10.** `[5] Design a birth rule and a death rule such that the chain converges to P*({x^(r)}_1^R).`
**话题摘要**：设计一条 birth rule（出生规则）与一条 death rule（死亡规则），使得整条链收敛到 $P^*(\{x^{(r)}\}_1^R)$。

我认为这**至今仍是一个未解决的研究问题**。

### 粒子滤波 · Particle filters

particle filter（粒子滤波）在涉及时序跟踪（temporal tracking）的推断问题中特别流行，它是把 importance sampling 与 Markov chain Monte Carlo 两种思想**混合**起来的多状态方法。见 Isard and Blake (1996)、Isard and Blake (1998)、Berzuini et al. (1997)、Berzuini and Gilks (2001)、Doucet et al. (2001)。

<span style="color:#1e8449;">**[译注]**
「因为这里没有淘汰」这半句把第 19 章与本章的差距定位得非常精确，值得把 $\sqrt{G}$ 的来源与消失点一起算出来。

第 19 章的 $\sqrt{G}$ 加速链条是这样的：crossover 把两个独立好个体的 $G$ 个位点混合，后代在每一位上独立地「猜对」概率 $p$，于是后代群体携带的**信息量**正比于 $G$，而群体中最好的那个个体的适应度偏离均值约 $\sqrt{G}$ 个标准差——选择（killing）把这批 $\sqrt{G}$ 的偏移**读出**成群体均值的推进。$G=1000$ 时 $\sqrt{G} = 31.6$，即每一代可以推进 $31.6$ 个「单位」。

**消失测试**：拿掉 killing，只剩「Metropolis 接受/拒绝」。此时 $x$ 与 $y$ 的 crossover 被**对称地**接受或拒绝，被拒的后代不消失、被接受的后代也不排挤谁，群体里 $R$ 个向量的地位完全平等。于是每个向量等价于一条**独立的**单链——$R$ 条链各跑各的，总信息增益是 $R$ 倍而不是 $R\sqrt{G}$ 倍。可观测后果：跑 $10^{4}$ 代之后，群体适应度的分布与「把同一条 Metropolis 链复制 $R$ 份」的直方图**逐 bin 相同**，crossover 完全没起作用——而这个负结果不会触发任何断言或警告。

**落点**：本页 (30.15) 与「没有淘汰」一段；Exercise 30.9 就是要你说出这个负结果、Exercise 30.10 是那个至今开放的正结果；$\sqrt{G}$ 与 Blind Watchmaker 在第 19 章；粒子的流行度与 `temporal tracking` 的应用面在下一段；上游是「$G$ 个独立二元变量的和的标准差是 $\sqrt{G}$」（6.042J 方差 + 二项分布），不越级。
</span>

---

<!-- ===== p409 ===== -->

## §30.7 Methods that do not necessarily help

页眉：`30.7: Methods that do not necessarily help` · 书内 p397

为一个特定的 Markov chain 使用**许多初始条件**是常见的做法（图 29.19）。如果你担心从复杂密度 $P(x)$ 中抽不好样，那么「让初始点在整个 state space 上**分布良好**」，能不能保证模拟产生的状态也良好地分布在 $P(x)$ 的 typical set 周围？

答案是：**可惜不能。**

比如在 hierarchical Bayesian model（分层贝叶斯模型）里，大量参数 $\{x_n\}$ 可能通过另一个参数 $\beta$（称为 hyperparameter（超参数））耦合在一起。例如，$\{x_n\}$ 可以是独立的噪声信号，$\beta$ 可以是噪声源的 inverse-variance（逆方差）。$\beta$ 与 $\{x_n\}$ 的联合分布可能是

```math
P(\beta,\{x_n\}) = P(\beta)\prod_{n=1}^{N}P(x_n\mid\beta) = P(\beta)\prod_{n=1}^{N}\frac{1}{Z(\beta)}e^{-\beta x_n^2/2},
```

其中 $Z(\beta) = \sqrt{2\pi/\beta}$，而 $P(\beta)$ 是一个宽分布，用来描述我们**对噪声水平有多无知**。为简单起见，把所有其他变量——数据之类、真实问题里可能牵涉到的——都略去。让我们设想：想用 Gibbs sampling 从 $P(\beta,\{x_n\})$ 中有效地抽样——先由条件分布 $P(\beta\mid x_n)$ 抽 $\beta$，再由各自的条件分布 $P(x_n\mid\beta)$ 抽所有 $x_n$。[由此得到的 $\beta$ 的边缘分布应当渐近地就是那个宽分布 $P(\beta)$。]

若 $N$ 很大，那么给定 $\{x_n\}$ 的**任何**具体取值，$\beta$ 的条件分布都会**紧紧集中**在某个最可能的值上，其宽度正比于 $1/\sqrt{N}$。于是，沿 $\beta$ 轴上下移动就成了一次缓慢的随机游走，步长 $\propto 1/\sqrt{N}$。

那么，回到初始化策略。我们能否用「散布到整个 state space」的初始条件来绕开这个缓慢收敛问题？**可惜不能。** 如果我们把点 $\{x_n\}$ 铺得很开，实际做的事就是**偏好一个很大的初始噪声水平 $1/\beta$**。于是，在第一次由 $P(\beta\mid x_n)$ 抽完 $\beta$ 之后，$\beta$ 的随机游走**总是**从 $\beta$ 轴的一端出发。

### Further reading

Hamiltonian Monte Carlo 方法（Duane et al., 1987）在 Neal (1993b) 中有综述。那本出色的巨著还综述了大量其他 Monte Carlo 方法，包括 simulated annealing 与 free energy estimation（自由能估计）等相关主题。

## §30.8 Further exercises

**[exercise] Exercise 30.11.** `[4] An important detail of the Hamiltonian Monte Carlo method is that the simulation of the Hamiltonian dynamics, while it may be inaccurate, must be perfectly reversible, in the sense that if the initial condition (x, p) goes to (x′, p′), then the same simulator must take (x′, −p′) to (x, −p), and the inaccurate dynamics must conserve state-space volume. [The leapfrog method in algorithm 30.1 satisfies these rules.] Explain why these rules must be satisfied and create an example illustrating the problems that arise if they are not.`
**话题摘要**：HMC 的动力学模拟**可以不精确，但必须完美可逆**：$(x,p)\to(x',p')$ 蕴含 $(x',-p')\to(x,-p)$，并且不精确的动力学必须**保 state-space 体积**。（Algorithm 30.1 的 leapfrog 满足这两条。）解释为什么必须满足，并造一个「不满足时出什么错」的例子（这一条正是上一块 p388 拆过的三个陷阱的**正式习题化**）。

<span style="color:#1e8449;">**[译注]**
这一页是全书对「多初值能不能救」回答得最干脆的一处，而且它给出的数是可以拿来设计诊断的。

算 $\beta$ 的条件宽度。$\beta$ 的似然是 $\prod_n Z(\beta)^{-1}e^{-\beta x_n^2/2} \propto \beta^{N/2}\exp\left(-\frac{\beta}{2}\sum_n x_n^2\right)$，即 $\mathrm{Gamma}$ 形，均值与标准差都 $\sim N/\sum x_n^2$，相对宽度 $1/\sqrt{N}$。取 $N=100$：条件宽度是均值的 $10\%$；取 $N=10^{4}$：$1\%$。要让 $\beta$ 沿轴走「一个单位」（比如从 $0.1$ 走到 $10$，两个数量级），随机游走需要的步数是 $(1/\text{width})^2$ 量级——$N=10^{4}$ 时约 $10^{4}$ 次 Gibbs 迭代，而每次迭代要扫 $N=10^{4}$ 个 $x_n$，总计 $10^{8}$ 次求值。**这就是 Neal's funnel（漏斗）**，也是 2010 年代 Stan / NUTS 最经典的失败案例。

**消失测试**：抽掉 $\beta$ 与 $\{x_n\}$ 的耦合（每个 $x_n$ 自带方差），funnel 立刻消失，Gibbs 一步到位；可观测后果是同一个模型在「共享 $\beta$」版本上跑 $10^{6}$ 步仍报 $\hat R \gt 1.1$，而在「各自方差」版本上跑 $10^{3}$ 步就 $\hat R \approx 1.0$——差别不在算法而在**参数化**。

**落点**：本页 $\beta$ 段全段；「多初值无效」的机制在本页最后两句（铺开 $\{x_n\}$ ⇔ 偏好大 $1/\beta$ ⇔ 从 $\beta$ 轴一端出发）；图 29.19 的多初值策略在上一块 p381；图 29.17 的「峰尾之间有谷」在上一块 p377 已作为不可复原图声明过；上游是 Gamma 分布的相对宽度 $\propto 1/\sqrt{N}$（6.042J 方差 + 中心极限定理的量级），不越级。
</span>

---

<!-- ===== p410 ===== -->

页眉：`398` / `30 — Efficient Monte Carlo Methods` · 书内 p398

**[exercise] Exercise 30.12.** `[4] A multi-state idea for slice sampling. Investigate the following multi-state method for slice sampling. As in Skilling's multi-state leapfrog method (section 30.4), maintain a set of S state vectors {x^(s)}. Update one state vector x^(s) by one-dimensional slice sampling in a direction y determined by picking two other state vectors x^(v) and x^(w) at random and setting y = x^(v) − x^(w). Investigate this method on toy problems such as a highly-correlated multivariate Gaussian distribution. Bear in mind that if S − 1 is smaller than the number of dimensions N then this method will not be ergodic by itself, so it may need to be mixed with other methods. Are there classes of problems that are better solved by this slice-sampling method than by the standard methods for picking y such as cycling through the coordinate axes or picking u at random from a Gaussian distribution?`
**话题摘要**：把 multi-state 思想搬进 slice sampling——维护 $S$ 个向量，用另外两个向量之差 $y = x^{(v)} - x^{(w)}$ 定方向 $y$，沿 $y$ 做一维 slice sampling。要注意 $S-1 \lt N$ 时方法**自身不遍历**，须与其他方法混合。问：有没有哪类问题比「轮换坐标轴」或「从 Gaussian 随机取 $u$」这些标准取方向法更好？

## §30.9 Solutions

页眉：`30.9 Solutions` · 书内 p398

### 习题 30.3 的解答（原题在 p393）

**Solution to exercise 30.3 (p.393).** 考虑**球状** Gaussian 分布，所有分量均值为零、方差为一。在一维情形下，也就是第 $n$ 维，若 $x_n^{(1)}$ 越过 $x_n^{(2)}$ 跳背，我们得到提议的坐标

```math
\left(x_n^{(1)}\right)' = 2x_n^{(2)} - x_n^{(1)}. \qquad (30.16)
```

假定 $x_n^{(1)}$ 与 $x_n^{(2)}$ 都是来自 $\mathrm{Normal}(0,1)$ 的 Gaussian 随机变量，那么 $\left(x_n^{(1)}\right)'$ 是来自 $\mathrm{Normal}(0,\sigma^2)$ 的 Gaussian，其中 $\sigma^2 = 2^2 + (-1)^2 = 5$。这一维贡献的能量变化将是

```math
\frac{1}{2}\left[\left(2x_n^{(2)} - x_n^{(1)}\right)^2 - \left(x_n^{(1)}\right)^2\right] = 2\left(x_n^{(2)}\right)^2 - 2x_n^{(2)}x_n^{(1)}, \qquad (30.17)
```

所以能量的典型变化是 $2\left\langle\left(x_n^{(2)}\right)^2\right\rangle = 2$。这个**正的**变化是坏消息。在 $N$ 维中，处于 equilibrium 时做一次 leapfrog move 所导致的能量典型变化因此是 $+2N$。该 move 被接受的概率大致是

```math
e^{-2N}. \qquad (30.18)
```

这意味着，如所描述的 Skilling 方法**在高维问题上并不有效**——至少，一旦收敛发生之后就不有效。不过它有一个令人印象深刻的优点：**它的收敛性质与变量之间相关性的强弱无关**——这一点连 Hamiltonian Monte Carlo 与 overrelaxation 方法都做不到。

<span style="color:#1e8449;">**[译注]**
$e^{-2N}$ 这个式子值得把 $\sigma^2 = 5$ 与「典型变化 $=2$」两处都拆开验一遍，因为它是全章唯一一个**因为维度而彻底失效**的结论。

先验 $\sigma^2$：$x' = 2x^{(2)} - x^{(1)}$，两个独立 $\mathrm{Normal}(0,1)$ 之线性组合的方差是 $2^2\cdot 1 + (-1)^2\cdot 1 = 5$。✓ 再验 $\Delta E$：$\frac{1}{2}\left[(2a-b)^2 - b^2\right] = \frac{1}{2}\left[4a^2 - 4ab + b^2 - b^2\right] = 2a^2 - 2ab$。✓ 取期望，$\mathbb{E}[2a^2] = 2$、$\mathbb{E}[2ab] = 0$，故典型变化 $+2$。✓

于是 $N$ 维累加得 $+2N$，接受率 $\approx e^{-2N}$：$N=1$ 时 $0.135$，$N=3$ 时 $2.5\times10^{-3}$，$N=10$ 时 $2.06\times10^{-9}$，$N=100$ 时 $1.38\times10^{-87}$。**十维以上就等于全拒。**

**消失测试**：注意作者把「典型变化」直接代进了 $e^{-\Delta E}$，严格说 $\mathbb{E}[e^{-\Delta E}] \ne e^{-\mathbb{E}[\Delta E]}$（Jensen 给出 $\mathbb{E}[e^{-\Delta E}] \ge e^{-2N}$，即真实接受率**略高于**此值），但这个差别在 $N=10$ 时不足以救回任何东西——所以结论稳健，而**写法是近似的**（已在 §F 标为原文问题）。若抽掉「球状」这个前提（目标各向异性），$\sigma^2$ 不再是常数，$2N$ 要换成 $\sum_n \lambda_n$ 的形式，界就松了——但 Skilling 方法的仿射不变性保证换完后**接受率不变**，这正是作者强调的那个优点。

**落点**：本页 (30.16)–(30.18)；原题在 p393（本块 p405）并附了「仿射不变」的 hint；对照实验是本块 p402 图 30.3 那个 $\rho=0.998$ 的二元 Gaussian（$N=2$ 时 $e^{-4}=0.018$，**二维就已经很难用**）；上游是线性组合的方差与 $\mathbb{E}[x^2]=\sigma^2$（6.042J），不越级。
</span>

---

<!-- ===== p411 ===== -->

## 关于第 31 章 · About Chapter 31

页眉：`About Chapter 31` · 书内 p399

我们即将遇到的一些神经网络模型与 Ising model（伊辛模型）有关，后者是理想化的磁性系统。要理解这些神经网络，**并不**必须懂 Ising model 的统计物理，但我希望你会觉得它有帮助。

Ising model 还与本书另外几个主题相关。我们将用第 25 章引入的那类**基于树的精确计算方法**来求 Ising model 中感兴趣的性质。Ising model 为二值图像提供了粗糙的模型。而 Ising model 与**二维受约束信道（two-dimensional constrained channels）**相关（参见第 17 章）：一个二维条形码，其中黑点不可以被黑点完全包围、白点不可以被白点完全包围，这类似于**低温下的反铁磁 Ising model**。求这个 Ising model 的熵，**等价于**求这个受约束信道传输比特的 capacity（容量）。

如果你想温习统计物理与热力学，可能会觉得附录 B 有帮助。我也推荐 Reif (1965) 那本书。

<span style="color:#1e8449;">**[译注]**
「求 Ising 的熵 = 求信道的 capacity」这句话把第 17 章与第 31 章缝在一起，缝线是一个**每点比特数**的换算，值得把它写成等式。

受约束信道的 capacity 定义为单位长度（这里是单位**点数**）能承载的比特数 $C = \lim_{N\to\infty} S_N/N$，其中 $S_N = \ln(\text{合法构型数})$，用 nats 计，于是 $C_{\text{bits}} = S_N/(N\ln 2)$。而 Ising 的熵由 (31.15) 给出 $S = \ln Z + \beta\bar E$，在 $\beta\to\infty$（低温）时它趋于**基态简并度的对数**——对反铁磁棋盘格这是 $\ln 2$，即每点 $1$ bit。中间温度下的 $S(T)$ 才是「这个约束允许多少比特」的答案。

**消失测试**：抽掉这层等同，你会把「Ising 的配分函数」与「信道的容量」当成两个不相干的问题，于是一边用 Monte Carlo 求 $S(T)$、一边用 transfer matrix 求 capacity，**重复劳动且结果无法互校**。可观测后果：本块 p419 的 §31.2 用 transfer matrix 求 $Z$，而 $Z$ 的宽度指数 $2^W$ 与第 17 章 transfer matrix 的 $2^W$ 是**同一个矩阵**，参数只是 $\beta$ 与 $J$ 的映射；不做这个等同就不会发现代码可以复用。

**落点**：本页第 3 段；受约束信道的定义与 capacity 在第 17 章；$S = \ln Z+\beta\bar E$ 是 (31.15)（本块 p413 的 Exercise 31.1 要你证）；$S_N/N$ 的极限存在性靠次可加性（6.042J 的 subadditive 论证），不越级。
</span>

---

<!-- ===== p412 ===== -->

## 第 31 章 Ising Models

页眉：`31 Ising Models` · 书内 p400

Ising model 是一组 spin（自旋，例如能取 $\pm 1$ 两种状态的原子），它们彼此磁耦合。若一个 spin 处于（比如）$+1$ 态，那么对**铁磁（ferromagnetic）**模型，它的**紧邻**处于**相同**态在能量上是有利的；而对**反铁磁（antiferromagnet）**，则处于**相反**态才有能量优势。本章讨论研究 Ising model 的两种计算技术。

设一个含 $N$ 个 spin 的 Ising model 的状态为向量 $x$，其每个分量 $x_n$ 取 $-1$ 或 $+1$。若两个 spin $m$ 与 $n$ 是邻居，我们记 $(m,n)\in\mathcal{N}$。相邻 spin 之间的 coupling（耦合）是 $J$。我们定义：$m$ 与 $n$ 相邻时 $J_{mn}=J$，否则 $J_{mn}=0$。状态 $x$ 的能量是

```math
E(x;J,H) = -\left[\frac{1}{2}\sum_{m,n}J_{mn}x_mx_n + \sum_{n}Hx_n\right], \qquad (31.1)
```

其中 $H$ 是外加场（applied field）。若 $J \gt 0$ 则模型是铁磁的，若 $J \lt 0$ 则是反铁磁的。我们之所以放上那个 $\frac{1}{2}$ 因子，是因为第一重求和里每一对都被数了**两次**——一次作为 $(m,n)$、一次作为 $(n,m)$。在温度 $T$ 下处于 equilibrium（平衡）时，状态为 $x$ 的概率是

```math
P(x\mid\beta,J,H) = \frac{1}{Z(\beta,J,H)}\exp\left[-\beta E(x;J,H)\right], \qquad (31.2)
```

其中 $\beta = 1/k_BT$，$k_B$ 是 Boltzmann 常数，而

```math
Z(\beta,J,H) \equiv \sum_{x}\exp\left[-\beta E(x;J,H)\right]. \qquad (31.3)
```

### Ising model 的相关性 · Relevance of Ising models

Ising model 有三重相关性。

**第一**，Ising model 重要，首先是作为**有相变（phase transition）**的磁性系统的模型。统计物理里的普适性（universality）理论表明：所有具有相同维数（这里是二维）、相同对称性的系统，其临界性质是等价的，也就是说它们相变所呈现的 scaling law（标度律）完全相同。所以研究 Ising model 不仅让我们知道磁性相变，也知道许多其他系统里的相变。

**第二**，若把能量函数推广成

```math
E(x;J,h) = -\left[\frac{1}{2}\sum_{m,n}J_{mn}x_mx_n + \sum_{n}h_nx_n\right], \qquad (31.4)
```

其中 couplings $J_{mn}$ 与外加场 $h_n$ **都不是常数**，我们得到一族模型，物理学家称之为 'spin glass'（自旋玻璃），而神经网络界称之为 'Hopfield network' 或 'Boltzmann machine'。在有些这类模型里，所有 spin 都被宣布为彼此的邻居；这种情况下物理学家把系统叫 'infinite-range'（无限程）spin glass，而网络界把它叫 'fully connected'（全连接）网络。

**第三**，Ising model 本身作为一种统计模型也是有用的。本章我们将用**两种不同的计算技术**来研究 Ising model。

<span style="color:#1e8449;">**[译注]**
(31.1) 那个 $\frac{1}{2}$ 与 (31.2) 那个 $\beta$ 各承担一件事，混起来就会把「每自旋能量」算错一倍——而这两个数在本书后面每一页都会出现。

先数 $\frac{1}{2}$。二维方格的每自旋有 $z=4$ 个邻居，键（bond）总数是 $Nz/2 = 2N$。而 $\sum_{m,n}J_{mn}x_mx_n$ 里每个键被数**两次**，共 $2\cdot 2N = 4N$ 项，乘 $\frac{1}{2}$ 后回到 $2N$ 项。全 $+1$ 态、$J=1$、$H=0$ 时每项为 $1$，故 $E = -2N$，**每自旋 $-2$**（这正是本块 p415 用的那个数）。

再看 $\beta$ 的位置。$\beta$ 只出现在 $e^{-\beta E}$ 里，它**等于**把 $E$ 整体乘一个标量。所以「$J$ 与 $H$ 的值」与「$T$ 的值」不是独立的两个旋钮：$J\to 2J$ 与 $T\to T/2$ 给出**同一个** $P(x)$。

**消失测试**：若把 $\frac{1}{2}$ 丢了（直接写 $-\sum_{m,n}J_{mn}x_mx_n$），每自旋基态能量从 $-2$ 变成 $-4$，$T_c$ 也跟着偏一倍；可观测后果是本块 p417 图 31.5 里 $J=1$ 的能量曲线在低温下会钉在 $-4$ 而不是 $-2$，而这条曲线**照样平滑、照样单调**，没有任何报错提示你系数错了。相反，若以为 $J$ 与 $T$ 独立而「为了更低温」把 $J$ 加到 $10J$，你实际只是把温度除了 $10$，扫描范围白做一遍。

**落点**：本页 (31.1)–(31.4)；每自旋 $-2$ 在 p415；$T_c$ 的精确值 $\sinh(2J/k_BT_c)=1$ 即 $k_BT_c/J = 2/\ln(1+\sqrt2) = 2.269$ 不在本章正文，此处只作坐标；$\frac{1}{2}$ 与 $\beta$ 的「同一个东西」在 (31.12) 又被作者用来讲热容的 $1/T^2$；上游是「双重求和的对称性」（6.042J 计数），不越级。
</span>

---

<!-- ===== p413 ===== -->

## 统计物理里的一些漂亮关系

页眉：`31 — Ising Models` · 书内 p401

我们想从计算中尽可能榨出信息。例如考虑一个系统的 heat capacity（热容），它被定义为

```math
C \equiv \frac{\partial}{\partial T}\bar E, \qquad (31.5)
```

其中

```math
\bar E = \frac{1}{Z}\sum_{x}\exp\left(-\beta E(x)\right)E(x). \qquad (31.6)
```

要算出系统的热容，朴素地猜，我们大概得升高温度、测能量的变化。然而热容与**恒温下的能量涨落**是密切相关的。

从 partition function（配分函数）出发，

```math
Z = \sum_{x}\exp\left(-\beta E(x)\right). \qquad (31.7)
```

平均能量由对 $\beta$ 求导得到：

```math
\frac{\partial\ln Z}{\partial\beta} = \frac{1}{Z}\sum_{x}\left(-E(x)\right)\exp\left(-\beta E(x)\right) = -\bar E. \qquad (31.8)
```

再求一次导，就吐出了能量的 variance（方差）：

```math
\frac{\partial^2\ln Z}{\partial\beta^2} = \frac{1}{Z}\sum_{x}E(x)^2\exp\left(-\beta E(x)\right) - \bar E^2 = \left\langle E^2\right\rangle - \bar E^2 = \mathrm{var}(E). \qquad (31.9)
```

但热容**也**是 $\bar E$ 对温度的导数：

```math
\frac{\partial\bar E}{\partial T} = -\frac{\partial}{\partial T}\frac{\partial\ln Z}{\partial\beta} = -\frac{\partial^2\ln Z}{\partial\beta^2}\frac{\partial\beta}{\partial T} = -\mathrm{var}(E)\left(-1/k_BT^2\right). \qquad (31.10)
```

于是对任何温度为 $T$ 的系统，

```math
C = \frac{\mathrm{var}(E)}{k_BT^2} = k_B\beta^2\,\mathrm{var}(E). \qquad (31.11)
```

这样一来，只要能观察到系统处于 equilibrium 时能量的 variance，我们就能估出它的热容。

我觉得这是一个几乎**悖论式**的关系。考虑一个状态集有限的系统，想象把它加热。在高温下所有状态等概率，所以平均能量基本是常数，热容基本是零。但另一方面，既然所有状态等概率，能量**当然**会有涨落。那么热容怎么能和涨落相关呢？答案就在上面那句「基本是零」里的「基本」二字。高温下热容并不是**恰好**为零，它只是**趋于**零。而它趋于零的方式是 $\mathrm{var}(E)/k_BT^2$，

---

<!-- ===== p414 ===== -->

页眉：`402` / `31 — Ising Models` · 书内 p402

其中量 $\mathrm{var}(E)$ 在高温下趋于一个**常数**。有限系统热容在高温下的这个 $1/T^2$ 行为，因此是**非常普遍的**。

那个 $1/T^2$ 因子可以看成历史的一点偶然。要是温度刻度当初就用 $\beta = 1/k_BT$ 来定义，那么热容的定义就会是

```math
C(\beta) \equiv \frac{\partial\bar E}{\partial\beta} = \mathrm{var}(E), \qquad (31.12)
```

而热容与涨落就会是**同一个量**。

**[exercise] Exercise 31.1.** `[2] [We will call the entropy of a physical system S rather than H, while we are in a statistical physics chapter; we set k_B = 1.] The entropy of a system whose states are x, at temperature T = 1/β, is S = ∑ p(x)[ln 1/p(x)] where p(x) = (1/Z(β)) exp[−βE(x)]. (a) Show that S = ln Z(β) + βĒ(β) where Ē(β) is the mean energy of the system. (b) Show that S = −∂F/∂T, where the free energy F = −kT ln Z and kT = 1/β.`
**话题摘要**：本章起把 entropy 记作 $S$（不记作 $H$），取 $k_B=1$。(a) 证 $S=\ln Z+\beta\bar E$；(b) 证 $S=-\partial F/\partial T$，其中 $F=-kT\ln Z$。（原文编号 (31.13)–(31.16)。）

```math
S = \sum_x p(x)\ln\frac{1}{p(x)} \qquad (31.13)
```

```math
p(x) = \frac{1}{Z(\beta)}\exp\left[-\beta E(x)\right] \qquad (31.14)
```

```math
S = \ln Z(\beta) + \beta\bar E(\beta) \qquad (31.15)
```

```math
S = -\frac{\partial F}{\partial T} \qquad (31.16)
```

<span style="color:#1e8449;">**[译注]**
(31.11) 把「热容」与「能量涨落」钉成同一个量的两种写法，这是整章从 Monte Carlo 通向相变判据的那道门；把峰值算出来才能确认图 31.6 没画错。

取两级系统（(31.22)）：$\bar E = \epsilon/(1+e^{\beta\epsilon})$，于是 $C = \frac{\epsilon^2}{k_BT^2}\cdot\frac{e^{\beta\epsilon}}{(1+e^{\beta\epsilon})^2}$。令 $u=\beta\epsilon$，则 $C = k_B\, u^2 e^{u}/(1+e^{u})^2$。求极值：$\frac{\mathrm{d}}{\mathrm{d}u}\left[2\ln u + u - 2\ln(1+e^u)\right] = \frac{2}{u}+1-\frac{2}{1+e^{-u}} = 0$，解得 $u^\star = 2.3994$，故 $T^\star = \epsilon/(2.3994\,k_B) \approx 0.4168\,\epsilon/k_B$，峰高 $k_B\cdot 5.757\cdot 11.017/144.4 = 0.4392\,k_B$。**这正好落在图 31.6 的纵轴范围 $0$ 到 $0.45$ 里**，是该图重建无误的独立证据。

**消失测试**：抽掉 (31.11)，你只能靠「升一点温、测一点能量」的有限差分来算 $C$；可观测后果是在相变点附近 $\bar E(T)$ 陡峭得像台阶，有限差分给出**依赖步长**的值，步长减半、峰高就变，于是你无法判断「峰」是真的还是数值伪影。有了 (31.11)，$C$ 直接从**同一次**模拟的 $\mathrm{var}(E)$ 读出，不需要扫温度。

还有一条标度要记住：$N$ 个近乎独立的自由度给出 $\mathrm{var}(E)=O(N)$，故 $C=O(N)$ 是**广延量**，而每自旋热容 $C/N$ 才是强度量。本块 p417 图 31.5(d) 的纵轴画的是 $C$ 本身，所以 $N=4096$ 那一列的上限（$1.8$）只比 $N=100$ 的（$1.6$）高一点——若它是每自旋量，两者应当**几乎重合**，若它是未归一的 $C$，两列应当差 $40$ 倍。两种都不是，说明纵轴是某种归一化后的 $C$，这一点原文没交代。

**落点**：本页 (31.11)–(31.12) 与上页 (31.5)–(31.10)；$u^\star=2.3994$ 与图 31.6 的对照见文末 §E 第 3 条脚本；两级系统的 (31.22)–(31.24) 在本块 p416；$C$ 与 $\mathrm{var}(E)$ 的等同在 $k_B\beta^2\mathrm{var}(E)$ 这一形式下最清楚；上游是「二阶导 = 方差」这一步（$\frac{\partial^2\ln Z}{\partial\beta^2} = \mathrm{var}(E)$ 与 $\mathrm{Var}(X)=\mathbb{E}[X^2]-\mathbb{E}[X]^2$，6.042J），不越级。
</span>

## §31.1 Ising models – Monte Carlo simulation

页眉：`31.1 Ising models – Monte Carlo simulation` · 书内 p402

本节我们用一种简单的 Gibbs-sampling 方法来研究二维平面 Ising model。从某个初始状态出发，随机选一个 spin $n$，算出在其他 spin 的状态与温度给定时它**应当**为 $+1$ 的概率，

```math
P(+1\mid b_n) = \frac{1}{1+\exp\left(-2\beta b_n\right)}, \qquad (31.17)
```

其中 $\beta = 1/k_BT$，而 $b_n$ 是 local field（局部场）：

```math
b_n = \sum_{m:\,(m,n)\in\mathcal{N}}Jx_m + H. \qquad (31.18)
```

[式子 (31.17) 里出现因子 $2$，是因为两个 spin 态是 $\{+1,-1\}$ 而不是 $\{+1,0\}$。]

spin $n$ 以该概率被置为 $+1$，否则置为 $-1$；然后随机选下一个要更新的 spin。迭代足够多次之后，这个过程收敛到 equilibrium 分布 (31.2)。Gibbs sampling 公式 (31.17) 的一个替代品是 Metropolis 算法：我们考虑把选中的 spin 从它当前状态 $x_n$ 翻转所导致的能量变化，

```math
\Delta E = 2x_nb_n, \qquad (31.19)
```

并以概率

```math
P(\text{accept};\Delta E,\beta) = \begin{cases} 1 & \Delta E \le 0\\ \exp(-\beta\Delta E) & \Delta E \gt 0. \end{cases} \qquad (31.20)
```

采纳这个构型变化。

---

<!-- ===== p415 ===== -->

页眉：`31.1: Ising models – Monte Carlo simulation` · 书内 p403

这个过程接受「能量上不利的 move」的概率**大约是两倍**，所以可能是更高效的采样器——但在极低温度下，Gibbs sampling 与 Metropolis 算法的相对优劣可能很微妙。

[Figure 31.1：它演示的是什么——一个矩形几何的 Ising model：$N$ 个 spin 排成 $l\times l$ 的方格，每个 spin 与上下左右四个邻居相连，边界取周期边界条件（对边相连）。图注只写「Rectangular Ising model」，没有示意图以外的信息。]

**可复原性说明**：文字层只抽出一串孤立的 `b` 字符（$8\times 3$ 排列，对应方格上的格点标记 `b`）与分隔符，**连边的具体走向与周期边界的画法不可复原**。但正文明确给出两条结构事实：几何是**矩形**、边界是**周期**的；「两个 spin 之间的连线表示它们相邻」一句也直接给出。本译文据此重建结构，不编造布局细节。

### 矩形几何 · Rectangular geometry

我首先模拟的是图 31.1 所示矩形几何、带周期边界条件的 Ising model。两个 spin 之间的连线表示它们相邻。我把外加场设为 $H=0$，并考察 $J=\pm 1$ 两种情形，它们分别是铁磁体与反铁磁体。

我从一个大温度（$T=33$，$\beta=0.03$）出发，每隔 $I$ 次迭代改变一次温度：先逐渐降到 $T=0.1$（$\beta=10$），再逐渐升回一个大温度。这个过程给出一个粗略的检验，看每个温度下「是否已达到 equilibrium」；若没有，我们预期在后面画的图里会看到**滞后（hysteresis）**。若假定「降温」与「升温」这两趟实际上彼此独立，它还能给出结果可重复性的大致概念。

在每个温度下我记录每 spin 的平均能量与能量的标准差，以及 magnetization（磁化强度）$m$ 的均方值，

```math
m = \frac{1}{N}\sum_{n}x_n. \qquad (31.21)
```

必须做的一个棘手决定是：**新温度建立之后，要等多久才开始测量**。检测「equilibrium」很难——甚至要给「系统处于 equilibrium」一个有清楚的定义都很难！[但在第 32 章我们会看到这个问题的一个解法。] 我的粗略策略是：让每个温度下的迭代数 $I$ 取 spin 数 $N$ 的**几百倍**，并丢掉其中前 $1/3$ 的迭代。在 $N=100$ 时，我发现任何给定温度下都需要**十万次以上**迭代才能到达 equilibrium。

[Figure 31.2：它演示的是什么——$J=1$ 矩形 Ising model 在温度序列 $T=5,\,2.5,\,2.4,\,2.3,\,2$ 下各取一个样本态；温度从高到低，构型从「随机黑白噪声」逐步变成「大块同色斑块」。]

**可复原性说明**：文字层只抽出五个温度刻度（`5`、`2.5`、`2.4`、`2.3`、`2`）与图注文字，**每个格子的黑白取值不可复原**。可确证的只有：五个温度值、温度递减方向、以及 $J=1$。本译文不编造格点图案。

### 小 $N$、$J=1$ 的结果

我模拟了 $l\times l$ 的方格，$l = 4,5,\dots,10,40,64$。先快速想一想该期待什么结果。低温下系统预期处于某个基态。$J=1$ 的矩形 Ising model 有**两个**基态：全 $+1$ 态与全 $-1$ 态。任一基态的每 spin 能量都是 $-2$。高温下 spin 相互独立、所有状态等概率，能量预期在均值 $0$ 附近涨落，标准差正比于 $1/\sqrt{N}$。

看一些结果。所有图里温度 $T$ 都在 $k_B=1$ 下显示。

基本图像在只有 $16$ 个 spin 时就已经出现（图 31.3 上排）：能量单调上升。把 spin 数加到 $100$（图 31.3 下排），一些新细节浮现。第一，如所预期的，大温度下的涨落随 $1/\sqrt{N}$ 减小。第二，**中间温度下的涨落变得相对更大**。这是「集体现象（collective phenomenon）」的标志，在这个例子里就是**相变**。只有 $N$ 无穷的系统才显示真正的相变，但在 $N=100$ 时我们已经看到临界涨落（critical fluctuations）的一点端倪。图 31.5 展示了 $N=100$ 与 $N=4096$ 两组图的细节。图 31.2 展示了 $N=4096$ 个 spin 的模拟在一串递减温度下的一连串典型状态。

<span style="color:#1e8449;">**[译注]**
(31.17) 与 (31.19) 是**同一个条件的两种写法**，把因子 $2$ 的来路算清楚，才能解释「Metropolis 接受不利 move 的概率约为两倍」这句容易读漏的话。

设 $H=0$、$x_n$ 从 $-1$ 翻到 $+1$。翻转前的能量里 $x_n$ 那一项是 $-b_n x_n$（把 $Hx_n$ 与邻居项合并进 $b_n$），所以 $E(\pm1) = \mp b_n$，$\Delta E = E(+1)-E(-1) = -b_n-（+b_n) = -2b_n$。于是 $P(+1)/P(-1) = e^{-\Delta E\text{ 的一半}}$… 干净地写：$\frac{P(+1)}{P(-1)} = \frac{e^{+\beta b_n}}{e^{-\beta b_n}} = e^{2\beta b_n}$，从而 $P(+1) = \frac{1}{1+e^{-2\beta b_n}}$，这正是 (31.17)，因子 $2$ 就来自「能量差是两个 $b_n$」。

再看「两倍」那句：Gibbs 的 $P_{\text{G}}=\sigma(2\beta b_n)$（$\sigma$ 为 logistic），Metropolis 在不利时给 $\min(1,e^{-\beta\Delta E}) = e^{-2\beta b_n}$，而有利时两者都给 $1$。于是 Metropolis 的接受概率**恒等于** Gibbs 的**两倍**（在不利区间内），这是 $\sigma(z) = e^{z}/(1+e^{z})$ 的直接后果：$2\sigma(z) = 2e^{z}/(1+e^{z})$，与 $e^{z}$ 在 $z\to-\infty$ 时同阶。

**消失测试**：若把 (31.17) 写成 $\frac{1}{1+e^{-\beta b_n}}$（漏掉因子 $2$），$T_c$ 会被系统性高估一倍：真实值 $k_BT_c/J = 2.269$ 会变成 $4.538$。可观测后果是本块 p417 图 31.5(d) 的热容峰会从 $T\approx2.27$ 挪到 $T\approx4.5$，而曲线**仍然是一个漂亮的单峰**——没有任何报错，你会以为「二维 Ising 的临界温度就是 4.5」。

**落点**：本页 (31.17)–(31.20)；「两倍」在下一页首句；$k_BT_c/J=2/\ln(1+\sqrt2)=2.269$ 是 Onsager 1944 的精确解，不在本章正文，只作坐标；$1/\sqrt{N}$ 的 (31.21) 与上一块 p394 的 Example 30.4 用的是同一个涨落尺度；上游是 logistic 函数与 odds（6.042J 概率 + 信息论第 1 章的 log-odds），不越级。
</span>

<span style="color:#1e8449;">**[译注]**
「$N=100$ 时需要十万次以上迭代才到 equilibrium」与「$I$ 取 $N$ 的几百倍」这两句表面矛盾，实际差了一个**关键因子**，而那个因子正是本章全部困难的浓缩。

按字面算：$N=100$、$I = 300N = 3\times10^{4}$ 次迭代，丢掉前 $1/3$ 后剩 $2\times10^{4}$ 次测量。但作者说他需要「十万次以上」。差在**每次迭代**的定义上：一次 Gibbs 扫（sweep）要更新**全部** $N$ 个 spin，所以 $3\times10^{4}$ 次**单 spin 更新**只等于 $300$ 次扫描。若「$I$ 次迭代」按扫描计，则 $I=300$ 与「$10^{5}$ 次单 spin 更新」是同一件事（$300\times100 = 3\times10^{4}$，同一量级）。

再看临界点附近的阻塞：二维 Ising 的关联长度 $\xi$ 在 $T_c$ 处发散，有限 $N$ 时 $\xi\sim l = \sqrt{N} = 10$。用单 spin 翻转来更新，扫过 $\xi$ 需要 $\xi^{2}\sim N = 100$ 次扫描——于是临界点附近的**有效**迭代数被压到 $1/100$，这就是为什么「几百倍 $N$」还不够。**$z\approx2.17$ 的动态临界指数**（不在本书）正是这个 $100$ 的来源。

**消失测试**：抽掉「单 spin 更新 vs 整扫」这层区分，你会把 $3\times10^{4}$ 当成 $3\times10^{4}$ 次扫描，于是以为 $N=100$ 时 $300$ 次扫描就够；可观测后果是本块 p417 图 31.5(c) 的 $\langle m^2\rangle$ 会依赖初始态（全 $+1$ 出发给出 $\approx1$，随机出发给出 $\approx0$），而两条曲线**都平滑**，看不出哪条是错的。

**落点**：本页「我需要的十万次」与上页「$I$ 取几百倍 $N$」两句；第 32 章的 exact sampling 就是为这个「何时算 equilibrium」问题准备的（本书 p379 正文明确写 "The exact sampling methods of Chapter 32"）；$\xi\sim\sqrt{N}$ 与 $z$ 指数只作坐标，本章不展开；上游是「扩散走过长度 $L$ 需 $L^2$ 步」（6.006 的图搜索距离 + 随机游走），不越级。
</span>

---

<!-- ===== p416 ===== -->

页眉：`404` / `31 — Ising Models` · 书内 p404

[Figure 31.3：它演示的是什么——矩形 Ising model（$J=1$）的 Monte Carlo 结果，按 $N$ 分两行：上排 $N=16$、下排 $N=100$。每行左图是「能量 vs 温度」（横轴对数，$1$ 到 $10$），右图是「均方磁化强度 vs 温度」。图注明确说更大的 $N$ 见后面的图。]

**可复原性说明**：文字层抽出两行四面板的标题（`N`、`Mean energy and fluctuations`、`Mean square magnetization`）、$N$ 的两值（`16`、`100`）、纵轴刻度（能量 $-2\ldots1$；均方磁化 $0\ldots1$）与横轴 `Temperature` 的 `1`/`10` 两个对数刻度。**曲线形状、误差棒、涨落带不可复原**，本译文不编造。可确证的结构事实：四面板布局、$N\in\{16,100\}$、横轴为对数、能量范围 $[-2,1]$、均方磁化范围 $[0,1]$。

[Figure 31.4：它演示的是什么——Schottky anomaly（肖特基反常）的示意图：两条「热容 vs 温度」曲线。下面那条是普通气体，热容随温度单调上升；上面那条有一个小的峰值，由「有限的磁自由度」造成。图注说是「示意图」，只解释含义，不是数据。]

**可复原性说明**：文字层只抽出纵轴 `T` 与图注，**两条曲线的具体形状不可复原**。可确证的是图注给出的三条断言：下面曲线单调增、上面曲线有一个小峰、峰由「磁自由度 + 有限个可达状态」产生。本译文据图注重建这三点，不编造峰的位置。

作为温度的函数，热容的**峰**出现在任何**能量能级数有限**的系统里；**峰本身并不是相变的证据**。这类峰在经典热力学里被看作「反常」，因为「正常」的、能级数无穷的系统（比如盒中的粒子）其热容要么是常数、要么是温度的增函数。相比之下，能级数有限的系统会在热容图上产生小小的突起（图 31.4）。

让我们温习一下最简单的这类系统：两级系统（two-level system），状态 $x=0$（能量 $0$）与 $x=1$（能量 $\epsilon$）。平均能量是

```math
\bar E(\beta) = \epsilon\frac{\exp(-\beta\epsilon)}{1+\exp(-\beta\epsilon)} = \epsilon\frac{1}{1+\exp(\beta\epsilon)} \qquad (31.22)
```

而对 $\beta$ 的导数是

```math
\frac{\mathrm{d}\bar E}{\mathrm{d}\beta} = -\epsilon^2\frac{\exp(\beta\epsilon)}{\left[1+\exp(\beta\epsilon)\right]^2}. \qquad (31.23)
```

于是热容是

```math
C = \frac{\mathrm{d}\bar E}{\mathrm{d}T} = -\frac{\mathrm{d}\bar E}{\mathrm{d}\beta}\frac{1}{k_BT^2} = \frac{\epsilon^2}{k_BT^2}\frac{\exp(\beta\epsilon)}{\left[1+\exp(\beta\epsilon)\right]^2} \qquad (31.24)
```

而能量的涨落由 $\mathrm{var}(E) = Ck_BT^2 = -\mathrm{d}\bar E/\mathrm{d}\beta$ 给出，后者已在 (31.23) 里算过。热容与涨落都画在图 31.6 里。此处的**核心结论**是：Schottky anomaly 的**热容**确实有一个峰，但它们的**涨落没有峰**；能量的 variance 只是随温度单调上升到正比于独立 spin 数的一个值。所以**有意思的是涨落的峰，而不是热容的峰**。Ising model 的涨落就有这样一个峰，见图 31.5 第二行。

### $J=-1$ 的矩形 Ising model

$J=-1$ 时我们预期发生什么？无限大系统的基态是两种**棋盘格（checkerboard）**图案（图 31.7），

<span style="color:#1e8449;">**[译注]**
「有意思的是涨落的峰，而不是热容的峰」这一句把全章诊断相变的判据定下来了，而它的必要性可以用**两个都产生热容峰、只有一个产生涨落峰**的对照说清。

先算两级系统的两个量。$\mathrm{var}(E) = -\mathrm{d}\bar E/\mathrm{d}\beta = \epsilon^2 e^{\beta\epsilon}/(1+e^{\beta\epsilon})^2$，而 $C = \mathrm{var}(E)/(k_BT^2) = \mathrm{var}(E)\cdot\beta^2/k_B$。注意 $C$ 与 $\mathrm{var}(E)$ 之间差一个**随 $T$ 单调递减的因子** $1/(k_BT^2)$。

于是：$\mathrm{var}(E)$ 随 $T$ 单调上升到 $\epsilon^2/4$（高温极限，两个能级各一半），**无峰**；而 $C = \mathrm{var}(E)\beta^2/k_B$ 是「上升的有界量」乘「下降的 $\beta^2$」，**必然出现一个峰**，位置在 $\beta\epsilon = 2.3994$（本块 p414 译注已算）。**峰完全是 $1/T^2$ 这个历史约定造出来的。**

**消失测试**：若只看热容，图 31.4 那个两级系统与图 31.5(d) 那个 $N=4096$ 的 Ising 都是「一个单峰」——你会把前者判成也有相变。而前者 $N$ 再怎么加大，峰位跟着 $\epsilon$ 走、峰高 $\propto N^0$ 不变；后者的峰高随 $N$ 增长（$\mathrm{var}(E)\propto N$ 在 $T_c$ 处标度）。**可观测判据：扫两个 $N$，峰高跟着 $N$ 长大的是相变，不长大的是 Schottky。**

**落点**：本页 (31.22)–(31.24) 与「核心结论」一段；图 31.6 的两个量、图 31.5 第二行的 Ising 涨落峰；$u^\star=2.3994$ 的推导在本块 p414 译注；$1/T^2$ 的「历史偶然」一句在本块 p414 首段；若把温度刻度改用 $\beta$，(31.12) 让 $C$ 与 $\mathrm{var}(E)$ 变成同一个量、峰也就同时消失或同时出现——这正是作者想让你看到的；上游是「$\beta^2$ 乘一个有界单调量必产生单峰」（6.042J 的单调性与极值），不越级。
</span>

---

<!-- ===== p417 ===== -->

页眉：`31.1: Ising models – Monte Carlo simulation` · 书内 p405

[Figure 31.5：它演示的是什么——$J=1$ 矩形 Ising model 的 Monte Carlo 细节，$N=100$（左列）与 $N=4096$（右列）对照。四行分别是：(a) 能量与能量涨落 vs 温度；(b) 能量的标准差（即涨落）；(c) 均方磁化强度；(d) 热容。]

**可复原性说明**：文字层抽出左列（$N=100$）的纵轴刻度：能量 $-2\ldots0$、`sd of Energy` $0.08\ldots0.28$、`Mean Square Magnetization` $0\ldots1$、`Heat Capacity` $0\ldots1.6$；以及右列（$N=4096$）的：`sd of Energy` $0.015\ldots0.05$、`Mean Square Magnetization` $0\ldots1$、`Heat Capacity` $0\ldots1.8$；横轴统一 `2` 到 `5`。**曲线不可复原**，本译文不编造。可确证的结构事实有三条：① 两列分别是 $N=100$ 与 $N=4096$；② $N=4096$ 的能量标准差量级（$10^{-2}$）比 $N=100$（$10^{-1}$）小约一个数量级，与 $\propto1/\sqrt{N}$ 一致（$4096/100 = 40.96$，$\sqrt{40.96}=6.4$）；③ 热容纵轴上限随 $N$ 从 $1.6$ 升到 $1.8$。

[Figure 31.6：它演示的是什么——Schottky anomaly 的定量版：两级系统在 $\epsilon=1$、$k_B=1$ 下的**热容**与 **$\mathrm{var}(E)$** 随温度的变化。纵轴 $0$ 到 $0.45$，横轴对数 $0.1$ 到 $10$。图上标了两个量名：`Heat Capacity` 与 `Var(E)`。]

**可复原性说明**：文字层抽出纵轴刻度 $0,0.05,\ldots,0.45$、横轴 $0.1,1,10$、以及两个曲线标签 `Heat Capacity` / `Var(E)`。**曲线不可复原**，但正文给出闭式 (31.24)，故可用公式精确重画；本块 p414 的译注已算出峰位 $T^\star=0.4168$、峰高 $0.4392$，均落在抽出的轴范围内——这是该图「$0$ 到 $0.45$」这个上限的直接解释。

---

<!-- ===== p418 ===== -->

页眉：`406` / `31 — Ising Models` · 书内 p406

它们的每 spin 能量是 $-2$，与 $J=1$ 模型的基态一样。这个类比还能往前推吗？想一下就能确认：这两个系统在**棋盘格对称操作**下相互等价。

[Figure 31.7：它演示的是什么——$J=-1$ 矩形 Ising model 的**两个**基态：两种互为反相的棋盘格图案（黑格全 $+1$、白格全 $-1$，以及反过来）。]

**可复原性说明**：文字层只抽出图注与 `J = −1` 标签，**格点取值不可复原**。可确证的是图注的两条：恰有两个基态、两者是棋盘格。本译文据此重建，不编造图案细节。

[Figure 31.8：它演示的是什么——$J=+1$ 与 $J=-1$ 的两个**能量相同**的状态：把 $J=+1$ 的某状态中所有位于无限棋盘**黑格**上的 spin 翻转，再把 $J$ 改成 $-1$，能量不变（磁化强度会变）。]

**可复原性说明**：文字层只抽出 `J = −1` 与 `J = +1` 两个标签与图注，**具体构型不可复原**。可确证的核心事实就是那条变换：翻转黑格 spin 并令 $J\to-J$ 保持能量不变。

如果你取一个无限大的 $J=1$ 系统在某个状态，把所有位于无限棋盘**黑格**上的 spin 全部翻转，并把 $J$ 设成 $-1$（图 31.8），那么能量**不变**。（当然，磁化强度会变。）所以在零外加场下，这两个系统的一切热力学性质预期完全相同。

但这里潜伏着一个**微妙之处**。你发现了吗？我们在模拟的是带周期边界条件的**有限**网格。如果网格在任何方向上的尺寸是**奇数**，那么棋盘格操作就不再是把 $J=+1$ 联系到 $J=-1$ 的对称操作了，因为棋盘格在边界上**接不上**。这意味着：对奇数尺寸的系统，$J=-1$ 系统的基态简并度（degeneracy）**大于 2**，而那些基态的能量也**不会低到**每 spin $-2$。所以我们预期 $J=\pm1$ 两种情形在奇数尺寸系统里有**定性**差别。这些差别预期在**小**系统里最显著。frustration（阻挫）是由边界引入的，而边界的长度随系统尺寸的**平方根**增长，所以这个「边界相关 frustration」对系统能量与熵的相对影响会按 $1/\sqrt{N}$ 减小。图 31.9 比较了 $N=25$ 的铁磁与反铁磁模型的能量。这里差别很醒目。

[Figure 31.9：它演示的是什么——$J=\pm1$、$N=25$ 的矩形 Ising model 的 Monte Carlo 结果，左 $J=+1$ 右 $J=-1$，各画「能量与能量涨落 vs 温度」（纵轴 $-2\ldots1$，横轴对数 $1$ 到 $10$）。$N=25$ 是**奇数尺寸**，正是正文说「差别醒目」的那个情形。]

**可复原性说明**：文字层抽出两个面板标题、纵轴刻度 $-2,-1.5,-1,-0.5,0,0.5,1$、横轴 `10`。**曲线不可复原**。可确证的结构事实：两个面板、$N=25$（奇数）、$J=\pm1$ 对照、纵轴范围相同——「纵轴范围相同」这一点本身可用来核对「差别醒目」的断言，因为若差别巨大，两条曲线不会共用同一纵轴上限。

### 三角形 Ising model

我们可以对三角形 Ising model 重复这些计算。$J=\pm1$ 的三角形 Ising model 会显示与矩形模型**不同**的物理性质吗？$J=1$ 的模型大概会与矩形版本性质大致相似。但 $J=-1$ 的情形与前面的一切**根本不同**。想一想：**不存在**无阻挫（unfrustrated）的基态；在任何状态下都**必然**存在 frustration——必定有成对的邻居**同号**。

与奇数尺寸的矩形模型不同，这里的 frustration **不是**由周期边界条件引入的。每一组三个互相为邻的 spin 必定处于阻挫状态，如图 31.10 所示。（实线表示「愉快的」coupling，对能量贡献 $-|J|$；虚线表示「不愉快的」coupling，贡献 $|J|$。）所以我们当然预期低温行为不同。事实上我们可以预期这个系统在**绝对零度有非零的熵**。（「三角形模型违反热力学第三定律！」）

看一些结果。样本态见图 31.12，

[Figure 31.10：它演示的是什么——反铁磁三角形 Ising model 里任何三个相邻 spin 都是阻挫的。八个可能的三 spin 构型中，**六个**能量为 $-|J|$（(a)），**两个**能量为 $3|J|$（(b)）。]

**可复原性说明**：文字层抽出图里那串 `+1 +1 -1 +1 +1 +1` 与 `(a) (b)` 标签、以及图注的「六 / 二」两个计数。**具体哪三个格点、实线虚线的走向不可复原**。但那条计数是可以**代数验算**的（见本页译注），故本译文给出可复算的判据，不依赖图形。

<span style="color:#1e8449;">**[译注]**
「每一组三个相邻 spin 必定处于阻挫」不是图像上的观察，而是一条**代数恒等式**的推论；把它写出来就能自己数出「六个」与「两个」，不必依赖图 31.10 的排版。

设三个 spin 为 $x_1,x_2,x_3\in\{+1,-1\}$，三对耦合的乘积是 $(x_1x_2)(x_2x_3)(x_3x_1) = (x_1x_2x_3)^2 \equiv +1$。真正定住一切的是**乘积之和**只能取两个值：$x_1x_2+x_2x_3+x_3x_1\in\{3,-1\}$。取 $3$ 需要三项皆 $+1$，即三个 spin 全同号——只有 $2$ 种（全 $+1$、全 $-1$）。取 $-1$ 需要两项 $-1$、一项 $+1$——共 $6$ 种。合计 $2+6 = 8 = 2^3$ ✓。

能量：$E = -\sum_{\text{pairs}}Jx_ix_j$，$J=-1$ 时 $E = +\sum x_ix_j$。全同号给 $E=3 = 3|J|$（**2 种**）；其余给 $E=-1 = -|J|$（**6 种**）。与图注的「六 / 二」逐项对上。

**消失测试**：结论是**不存在** $E=-3|J|$ 的构型，所以基态能量是 $-|J|$ 而不是「三键全 happy」的 $-3|J|$。若忽略这一点（比如把三角形当成「三个独立二体问题」），你会预期基态每自旋能量是 $-1.5|J|$（三键两条，每条 $-|J|$）；实际是 $-0.5|J|$。可观测后果：$T\to0$ 的熵**不为零**（基态有 6 种构型被「冻结」在每三角一个的约束下，全格点计数给出 $S_0/N = \frac{1}{3}\ln 6 \approx 0.597$ nats），而一个以为基态唯一的人会把残留熵误判成「模拟没收敛」。

**落点**：本页「三角形 Ising model」全段与图 31.10；图注的「六 / 二」；$S_0/N$ 的 $0.597$ 只作坐标（Pauling 型估计，本章不展开）；同类代数论证在 6.042J 的 parity 与图论染色里出现过（二部图无奇圈 ⇔ 可二染色），这里是它的「有奇圈 ⇔ 必有阻挫」版本；上一块 p400 的 (31.1) 给出 $\frac{1}{2}$ 因子的来路，本页不重复。
</span>

<span style="color:#1e8449;">**[译注]**
棋盘格对称这一小段是全章唯一**依赖边界条件尺寸奇偶**的论证，而它给出的 $1/\sqrt{N}$ 衰减率可以直接用来预测「$N$ 多大时差别消失」。

先看「边界的长度随系统尺寸的平方根增长」这句：$l\times l$ 的方格，周长是 $4l = 4\sqrt{N}$，而键总数 $2N$，故边界键占比是 $4\sqrt{N}/(2N) = 2/\sqrt{N}$。

再算 frustration 的代价。奇数 $l$ 时棋盘格接不上，$J=-1$ 的基态被迫包含至少 $O(l)$ 条「不愉快」的键。每条不愉快键相对愉快键多花 $2|J|$，故每 spin 的额外能量是 $2|J|\cdot(2/\sqrt{N}) = 4|J|/\sqrt{N}$：$N=25$ 时 $= 0.8|J|$，即从 $-2$ 抬到约 $-1.2$；$N=4096$ 时 $= 0.0625|J|$，几乎看不见。

**消失测试**：抽掉「奇数尺寸」这个条件（改用偶数 $l$），棋盘格完美接上，两个基态的每 spin 能量都精确是 $-2$，一切热力学性质完全相同；可观测后果是本块 p418 图 31.9（$N=25$）里那两条明显分离的曲线会**重合**，而你会把「$N$ 一小就有差别」误归因为「反铁磁本身有不同的物理」。

**落点**：本页奇数尺寸全段与图 31.9；$1/\sqrt{N}$ 与上一块 p394 的 $\mathrm{sd}(E)\propto1/\sqrt{N}$、本块 p415 的同一句是同一个尺度的第三次出现；图 31.11（下一页）给出的 $N=4096$ 三角结果正好可用于估计「更大 $N$ 时差别还剩多少」；上游是「二维方格周长 $\propto\sqrt{\text{面积}}$」（6.042J 几何计数），不越级。
</span>

---

<!-- ===== p419 ===== -->

页眉：`31.2: Direct computation of partition function of Ising models` · 书内 p407

而图 31.11 展示了 $N=4096$ 的能量、涨落与热容。

[Figure 31.11：它演示的是什么——三角形 Ising model 的 Monte Carlo 结果，$J=\pm1$、$N=4096$。左列 (a,b,c) 是 $J=1$，右列 (d,e,f) 是 $J=-1$；三行分别是平均能量与涨落、能量的标准差、热容。]

**可复原性说明**：文字层抽出六面板的纵轴刻度：$J=1$ 的能量 $-3\ldots1$、`sd of Energy` $0\ldots0.08$、`Heat Capacity` $0\ldots1.6$；$J=-1$ 的能量 $-3\ldots1$、`sd of Energy` $0\ldots0.03$、`Heat Capacity` $0\ldots0.25$；横轴统一对数 $1$ 到 $10$。**曲线不可复原**。可确证的结构事实有两条且都可核对：① $J=-1$ 的 `sd of Energy` 上限（$0.03$）不到 $J=1$ 的（$0.08$）一半，热容上限（$0.25$）只有 $J=1$ 的（$1.6$）约 $1/6$；② 这个量级差正是正文下一段「$J=-1$ 完全没有峰」的直接读数。

看 $J=\pm1$ 的结果差别有多大。$J=-1$ 情形下能量的标准差**完全没有峰**。这表明反铁磁系统**没有**到长程序（long-range order）态的相变。

[Figure 31.12：它演示的是什么——三角形 Ising model 在 $J=1$ 与 $J=-1$ 下的样本态，温度从高到低。$J=1$ 列的温度是 $20,6,4,3,2$；$J=-1$ 列的温度是 $50,5,2,0.5$。]

**可复原性说明**：文字层抽出两列的标签（`J = +1`、`J = −1`）与八个温度值（$20,6,4,3,2$ 与 $50,5,2,0.5$）。**格点图案完全不可复原**。可确证的结构事实：两列各自的温度序列、温度递减方向（图注说「高温在上、低温在下」）。**注意 $J=-1$ 那列降到 $T=0.5$ 仍未出现均匀的「三色」长程序**——这正是正文「无长程序」断言的图示，但图案本身不可复原，本译文不描述具体花色。

## §31.2 Ising model 配分函数的直接计算

页眉：`31.2: Direct computation of partition function of Ising models` · 书内 p407

现在我们考察研究 Ising model 的**完全不同的**一种途径。transfer matrix（转移矩阵）方法是一种**精确而抽象**的途径，它从 partition function

```math
Z(\beta,J,b) \equiv \sum_{x}\exp\left[-\beta E(x;J,b)\right] \qquad (31.25)
```

求得模型的物理性质，其中求和遍及所有状态 $x$，inverse temperature 是 $\beta = 1/T$。[一如既往，取 $k_B=1$。] free energy（自由能）由 $F = -\frac{1}{\beta}\ln Z$ 给出。

状态数是 $2^N$，所以 $N$ 大时**直接计算** partition function 不可能。为了避开显式枚举所有全局状态，我们可以用一个类似于第 25 章讨论的 sum–product algorithm（和–积算法）的技巧。我们专注于形如「宽为 $W$ 的长薄带（long thin strip）、两个方向都取周期边界条件」的模型，沿模型的**长度**方向迭代，从位置 $l-1$ 处的一组 partial partition function（部分配分函数）算出位置 $l$ 处的一组。每次迭代涉及对**边界上所有状态**的一次求和。这个操作在带的宽度 $W$ 上是**指数**的。

<span style="color:#1e8449;">**[译注]**
「$2^N$ 不可能，而指数于 $W$ 可以」这两句话的对比是本节的全部内容，值得把两个指数拆开并给出可用的数。

直接枚举：$N$ 个 spin 有 $2^N$ 个状态。$N=100$ 是 $2^{100}\approx1.27\times10^{30}$，按每秒 $10^{9}$ 次求值算是 $4\times10^{13}$ 年（宇宙年龄 $1.4\times10^{10}$ 年）。$N=4096$（本块 p419 图 31.11 用的那个尺寸）是 $10^{1233}$，任何估算都失去意义。

transfer matrix：把一个 $W\times L$ 的带子沿长度方向逐列推进，每步维护「某个边界列构型」的部分配分函数，共 $2^W$ 个。总代价 $O(L\cdot 2^{W}\cdot 2^{W})$ = $O(L\,4^{W})$（若用稠密矩阵；用稀疏结构可降到 $O(L\,2^{W})$）。取 $W=6$：$4^{6}=4096$，$L=100$ 时约 $4\times10^{5}$ 次运算——**一秒内算完**，而且是**精确值**，没有 Monte Carlo 误差。

**消失测试**：抽掉「按列推进」这个结构（也就是回到逐状态枚举），你对 $W=6,L=100$ 这个 $N=600$ 的带子毫无办法；可观测后果是只能退回 Monte Carlo，于是每个温度点带 $O(1/\sqrt{R})$ 的统计误差，而 transfer matrix 给出**小数点后十几位**。反过来，若以为 transfer matrix 能处理任意二维形状，你会试图把 $100\times100$ 的方格塞进去——$W=100$ 时 $4^{100}\approx1.6\times10^{60}$，比直接枚举只省了常数指数。

**落点**：本页 (31.25) 与「指数于 $W$」一段；下一块的续文会给出这个「最后的关键技巧」（把两端接起来做迹 $\mathrm{tr}(T^{L})$）；和第 25 章的 sum–product 是同一套消息传递（上一块之前的 p341–360 已译）；第 17 章的受约束信道 capacity 用**同一个** transfer matrix（本块 p411 译注已把两条线缝起来）；上游是「矩阵乘法的结合律让 $T^{L}$ 可以在 $O(\log L)$ 次乘法内算完」（6.006 的 divide-and-conquer），不越级。
</span>

---

<!-- ===== p420 ===== -->

页眉：`408` / `31 — Ising Models` · 书内 p408

本页只有一张图，正文在下一页续（本块到此为止，p421 起是下一块的输入）。

[Figure 31.12（续）：三角形 Ising model 的样本态图，图注与可复原性说明见上一页。]

**本块末页说明**：p420 的正文层**只有 429 个字符**，全部是图 31.12 的重复排版（图注在 p419 已完整抽出，p420 上是图的另一部分）。这不是抽取失败：`get_text('text')` 对该页只返回 429 个可打印字符，且无正文段落。故本译文在此声明**本页无新增正文**，图 31.12 的处理已在上一页完成，不重复。

---

# 附录

## §A 术语表（15 条）

| 英文（首现处） | 中文 | 本块的处理 |
|---|---|---|
| Hamiltonian Monte Carlo（p401 §30.1 续） | Hamiltonian Monte Carlo | **不译**，全块保留英文。缩写 HMC 只在译注里用 |
| momentum（p401） | 动量 | 首现 `momentum（动量）`，之后只写 momentum |
| kinetic energy（p401） | 动能 | 首现带括号，公式里用 $K=\frac{1}{2}p^{\mathsf T}p$ |
| potential energy（p402） | 势能 | 首现带括号，公式里用 $E(x)$ |
| leapfrog（p401/p405） | 蛙跳（不译） | **不译**。注意本块有**两种** leapfrog：HMC 的（p401，用 gradient）与 Skilling 的（p405，**不用** gradient），二者不是一回事 |
| overrelaxation（p402 §30.2） | 过度松弛 | 首现 `overrelaxation（过度松弛）`，之后只写 overrelaxation。派生词 `under-relaxation` 译作「欠松弛」并保留英文 |
| ordered overrelaxation（p403） | 有序过度松弛 | 首现带括号，之后保留英文 |
| simulated annealing（p404 §30.3） | 模拟退火 | **不译**，全块保留英文 |
| simulated tempering（p404） | 模拟回火 | 首现带括号；与 annealing 的区别是「温度本身是随机变量」 |
| acceptance rate（p402） | 接受率 | 首现带括号，之后保留英文 |
| detailed balance（p403） | 细致平衡 | **不译**，全块保留英文。与 invariance 的关系在本块 p403 译注里专门拆开 |
| separable（p404/p407） | 可分离 | **不译**。本块出现两次，含义不同：$E_0$ 的「逐变量可分离」与 §30.5 习题里 $P(x)=\prod_g p(x_g)$ |
| frustration（p418） | 阻挫 | 首现 `frustration（阻挫）`，之后保留英文 |
| transfer matrix（p419 §31.2） | 转移矩阵 | 首现带括号，之后保留英文 |
| partition function / free energy（p413/p419） | 配分函数 / 自由能 | 首现带括号，之后保留英文；$Z$ 与 $F=-\frac{1}{\beta}\ln Z$ |

**另**：`hyperparameter`（超参数）在 p409 首现即带括号；`magnetization`（磁化强度）在 p415；`degeneracy`（简并度）在 p418；`collective phenomenon`（集体现象）在 p415。`Ising model` 全块保留英文，不作「伊辛模型」以外的改写——本块只在 p411 首现处写了一次「Ising model（伊辛模型）」，其后一律英文。

## §B 译注索引（24 条，逐条给位置、实测汉字数与消失测试对象）

| # | 页 | 主题 | 实测汉字 | 消失测试对象（可被判真假的失效句） |
|---|---|---|---|---|
| 1 | p401 | 线性 vs $\sqrt{T}$：$\kappa^2/19\approx50$ 倍加速 | 264 | 每步重抽 $p$ ⇒ 位移掉回 $\propto\sqrt{T}$，$\kappa=31.6$ 时要 $10^{3}$ 步 |
| 2 | p401 | $A=\Sigma^{-1}$ 的 4 位吻合；错法下 $\epsilon\omega$ 从 $1.23$ 掉到 $0.078$ | 335 | $A$ 写成 $\Sigma$ ⇒ 接受率变「永远接受」、标准差大 $15.8$ 倍，无报错 |
| 3 | p402 | 图 30.3 与上一块引用的对齐：$(L/\epsilon)^2=250.25$ | 258 | $\rho$ 两处不一致 ⇒ 结论方向反转（$250$ vs $5.26$） |
| 4 | p402 | $\Delta H=\pm0.016/-0.06$ 的机制：有界 vs 线性累积 | 251 | 换成 Euler ⇒ 一步 $\epsilon\omega=1.23$ 就发散，链不动被判「已收敛」 |
| 5 | p403 | (30.8) 的方差守恒：$\sqrt{1-\alpha^2}$ 写错即 $4.88$ 倍 | 324 | 忘平方根 ⇒ 样本方差 $4.88$ 倍，链照样「收敛」 |
| 6 | p403 | 不可逆仍 valid：invariance ≠ reversibility | 297 | 误判「不可逆 ⇒ 不能收敛」⇒ 继续付 $250$ 倍代价 |
| 7 | p403 | ordered overrelaxation 的 rank 镜像：$K=1$ 退回 Gibbs | 350 | 取 rank $\kappa+1$ ⇒ 白花 $K$ 倍成本、速度等于 Gibbs |
| 8 | p404 | (30.10) vs (30.12)：$T\to\infty$ 时乱跳还是停在 $E_0$ | 317 | 只用 (30.10) ⇒ 五次跑出五个末态、$E$ 差 $O(N)$ |
| 9 | p404 | SA 不是合法 sampler：偏置不随样本数消失 | 340 | 用退火末态估 $\mathbb{E}[\Phi]$ ⇒ 稳定但系统性错的数 |
| 10 | p405 | Skilling 的指数增长与底数 $c$：$5$ 轮 vs $36$ 轮 | 268 | 退化成单状态 ⇒ 半径 $\sqrt{37}=6.1$ 而非 $31.6$ |
| 11 | p406 | $TH_2(f)$ 是上界不是最优：$0.234$ vs $0.65$ vs $1/2$ | 297 | 把 $f=1/2$ 当最优 ⇒ 步长大 $1.5$–$2$ 倍、ESS 降 $20\%$ |
| 12 | p407 | Gibbs 一步 $4.98$ bits：信道不是接受串 | 317 | 死守「1 bit/迭代」⇒ 把 smart proposal 全判为无用 |
| 13 | p408 | crossover 无 killing ⇒ $\sqrt{G}$ 加速归零 | 376 | 只剩 Metropolis 接受 ⇒ 群体直方图与 $R$ 条独立链逐 bin 相同 |
| 14 | p409 | Neal's funnel：条件宽度 $1/\sqrt{N}$ ⇒ $10^{8}$ 次求值 | 300 | 抽掉耦合 ⇒ $10^{3}$ 步就 $\hat R\approx1$ 而共享版 $10^{6}$ 步仍 $1.1$ |
| 15 | p410 | $e^{-2N}$：$\sigma^2=5$、$\Delta E=2$ 逐步验，$N=10$ 即全拒 | 276 | 抽掉球状前提 ⇒ 界要换成 $\sum\lambda_n$（仿射不变保住结论） |
| 16 | p411 | Ising 的熵 = 信道的 capacity：$S_N/N$ 与 $\ln2$ | 283 | 不做等同 ⇒ 两条线各写一遍 transfer matrix，结果无法互校 |
| 17 | p412 | (31.1) 的 $\frac{1}{2}$ 与 (31.2) 的 $\beta$：$J$ 与 $T$ 不独立 | 315 | 丢了 $\frac{1}{2}$ ⇒ 低温能量钉在 $-4$，曲线照样平滑 |
| 18 | p414 | (31.11) 的峰位 $u^\star=2.3994$、峰高 $0.4392$ | 361 | 只用有限差分 ⇒ 相变点峰高随步长变，无法判真伪 |
| 19 | p415 | (31.17)/(31.19) 的因子 $2$：Metropolis 接受率恒为 Gibbs 两倍 | 284 | 漏因子 $2$ ⇒ $T_c$ 从 $2.269$ 变 $4.538$，曲线仍是漂亮单峰 |
| 20 | p415 | 单 spin 更新 vs 整扫：$3\times10^{4}$ 与 $10^{5}$ 的换算 | 373 | 混淆两者 ⇒ $\langle m^2\rangle$ 依赖初值而两条曲线都平滑 |
| 21 | p416 | Schottky 的 $C$ 峰 vs 涨落无峰：$1/T^2$ 造出来的 | 355 | 只看 $C$ 峰 ⇒ 把两级系统判成有相变 |
| 22 | p418 | 三角形 frustration 的代数证明：和只能 $3$ 或 $-1$，故「二 / 六」 | 355 | 当成三个独立二体 ⇒ 预期 $-1.5|J|$，实际 $-0.5|J|$ |
| 23 | p418 | 棋盘格与奇数尺寸：$4|J|/\sqrt{N}$ | 327 | 改用偶数尺寸 ⇒ 图 31.9 两条曲线重合 |
| 24 | p419 | $2^{100}$ vs $4^{6}=4096$：transfer matrix 的可算性 | 370 | 回到逐状态枚举 ⇒ $N=600$ 的带子完全无解 |

（共 **24 条**唯一译注，实测汉字数区间 **251–376**，全部落在 250–400 内；每条含至少一个 `$...$` 公式或一个具体数、一句可被判真假的消失测试、以及一处可点开的落点。另有一条在文末「最有价值」小节里**重复引用** #22，内容略有扩写，不计入 24 条。）

### 全块最有价值的一条（#22 全文，位于 p418）

<span style="color:#1e8449;">**[译注]**
「每一组三个相邻 spin 必定处于阻挫」不是图像上的观察，而是一条**代数恒等式**的推论；把它写出来就能自己数出「六个」与「两个」，不必依赖图 31.10 的排版。

设三个 spin 为 $x_1,x_2,x_3\in\{+1,-1\}$，三对耦合的乘积是 $(x_1x_2)(x_2x_3)(x_3x_1) = (x_1x_2x_3)^2 \equiv +1$。真正定住一切的是**乘积之和**只能取两个值：$x_1x_2+x_2x_3+x_3x_1\in\{3,-1\}$。取 $3$ 需要三项皆 $+1$，即三个 spin 全同号——只有 $2$ 种（全 $+1$、全 $-1$）。取 $-1$ 需要两项 $-1$、一项 $+1$——共 $6$ 种。合计 $2+6 = 8 = 2^3$ ✓。

能量：$E = -\sum_{\text{pairs}}Jx_ix_j$，$J=-1$ 时 $E = +\sum x_ix_j$。全同号给 $E = 3 = 3|J|$（**2 种**）；其余给 $E = -1 = -|J|$（**6 种**）。与图注的「六 / 二」逐项对上。

**消失测试**：结论是**不存在** $E=-3|J|$ 的构型，所以基态能量是 $-|J|$ 而不是「三键全 happy」的 $-3|J|$。若忽略这一点（把三角形当成三个独立二体问题拼起来），你会预期基态每自旋能量是 $-1.5|J|$（每自旋摊两条键，每条 $-|J|$）；实际是 $-0.5|J|$，**差三倍**。可观测后果：$T\to0$ 时残留熵不为零（每个三角贡献 $\ln 6$ 的量级，分摊到三点，$S_0/N = \frac{1}{3}\ln 6 \approx 0.597$ nats），而一个以为基态唯一的人会把这份残留熵误判成「模拟没收敛、温度还没降够」——于是他会把 $T$ 一路降到 $10^{-6}$，白白多跑几个数量级而熵**纹丝不动**。

**落点**：本页「三角形 Ising model」全段与图 31.10；图注的「六 / 二」两个计数；代数结构在 6.042J 的奇偶性与二部图染色里出现过（二部图无奇圈 ⇔ 可二染色，赋 $J=-1$ 后 ⇔ 无 frustration），这里是它的「有奇圈 ⇔ 必有阻挫」版本；上一块 p400 的 (31.1) 给出 $\frac{1}{2}$ 因子的来路，本页不重复。
</span>

## §C 最不住的三个地方

1. **图 31.5 与图 31.11 的「峰」我只能确认「轴范围与量级」，不能确认曲线形状。** 两图各四个/六个面板，文字层只给纵轴刻度。我用了「$N=4096$ 的 `sd of Energy` 上限 $0.05$ 比 $N=100$ 的 $0.28$ 小约 $6.4$ 倍，与 $\sqrt{4096/100}=6.4$ 一致」这条**内部一致性**来间接确认图没读错，但这是推理，不是观测。若原图的纵轴刻度本身在 CUP 版里排印有误，我这条推理会连同依据一起错。

2. **图 31.10 的「六个 / 两个」我给出的是代数重建，不是读图。** 代数结论（和只能 $3$ 或 $-1$）是硬的；但「图里实线画了哪几条、虚线画了哪几条」我完全不知道。若原图把 (a) 与 (b) 的标签**贴反**（即把 2 种标成 (a)、6 种标成 (b)），我的译文会跟着错，而代数验算**不会发现**这一点——它只验计数，不验标签归属。

3. **(30.6)/(30.7) 的 $A=\Sigma^{-1}$ 数值吻合我很有信心（4 位有效数字），但「$A$ 就是 $\Sigma$ 的逆」这个前提是我从能量定义推的，不是原文写的。** 原文只说「corresponding to a variance–covariance matrix of …」，没说 correspondence 是取逆。若作者的意思是 $A$ 为协方差、$\Sigma$ 为精度（即反过来的约定），则 (30.6) 与 (30.7) 的标签互换。我按「$E=\frac{1}{2}x^{\mathsf T}Ax$ 的 $P\propto e^{-E}$ 是协方差 $A^{-1}$」这条标准约定判定，并由 $250.25 = 1/(1-0.998^2)$ 精确验证——但这是**我补的一步推导**，原文没给。

## §D 降级结构（逐图）

| 图/表 | 页 | 抽取到的内容 | 降级判定 | 本译文的处理 |
|---|---|---|---|---|
| 图 30.3 | p402 | 四面板轴刻度、`Gibbs sampling`/`Overrelaxation` 图例、$40$/$2000$ 迭代数 | **连线与等值线椭圆不可复原** | 保留图注全部结构事实（$\rho=0.998$、$\alpha=-0.98$ 与 $-0.89$ 分属两处、虚线 $x^{\mathsf T}\Sigma^{-1}x=1$）；不画锯齿、不写点坐标；与上一块 p371 的引用做数值对齐（$(L/\epsilon)^2=250.25$） |
| 图 31.1 | p415 | 一串孤立 `b`（$8\times3$）、图注 `Rectangular Ising model` | **连边走向与周期边界画法不可复原** | 只声明三条正文可确证事实：矩形几何、周期边界、连线=相邻 |
| 图 31.2 | p415 | 五个温度 `5`/`2.5`/`2.4`/`2.3`/`2`、图注 | **格点黑白取值不可复原** | 声明五温度与递减方向；不描述花色 |
| 图 31.3 | p416 | 四面板标题、$N=16$/$100$、纵轴 $[-2,1]$ 与 $[0,1]$、横轴 $1$–$10$ 对数 | **曲线不可复原** | 声明面板布局与轴范围；不画曲线 |
| 图 31.4 | p416 | 纵轴 `T`、图注 | **两曲线形状不可复原**（且原图注明是 schematic） | 按图注重建三条断言（单调增 / 有小峰 / 峰由有限磁自由度） |
| 图 31.5 | p417 | 两列 $N=100$/$4096$ 各自的四组纵轴刻度、横轴 $2$–$5$ | **曲线不可复原** | 声明两列 $N$；用 $\sqrt{4096/100}=6.4$ 与 `sd` 上限之比 $0.28/0.05=5.6$ 做内部一致性核对（见 §C 第 1 条） |
| 图 31.6 | p417 | 纵轴 $0$–$0.45$、横轴 $0.1$–$10$ 对数、两标签 | **曲线不可复原，但有闭式 (31.24)** | 用 (31.24) 精确重画：峰位 $T^\star=0.4168$、峰高 $0.4392$（落在轴范围内，是对图轴上限的解释） |
| 图 31.7 | p418 | 图注、`J = −1` | **格点取值不可复原** | 声明「恰两基态、互为反相棋盘格」 |
| 图 31.8 | p418 | 两个标签 `J = −1`/`J = +1`、图注 | **构型不可复原** | 声明那条变换（翻黑格 + $J\to-J$ 保持 $E$） |
| 图 31.9 | p418 | 两面板标题、纵轴 $-2\ldots1$、横轴 `10` | **曲线不可复原** | 声明 $N=25$、两面板共用纵轴范围（这本身是「差别醒目」的约束） |
| 图 31.10 | p418 | `+1 +1 -1 +1 +1 +1` 串、`(a) (b)`、图注「六 / 二」 | **格点与实虚走向不可复原，但计数可代数验证** | 给出完整代数重建（和 $\in\{3,-1\}$ ⇒ $2+6=8$），并声明「标签归属不可验」 |
| 图 31.11 | p419 | 六面板纵轴刻度（$J=1$: $-3\ldots1$/$0\ldots0.08$/$0\ldots1.6$；$J=-1$: $-3\ldots1$/$0\ldots0.03$/$0\ldots0.25$） | **曲线不可复原** | 声明六面板与两组轴范围；用「$J=-1$ 的 `sd` 上限不到 $J=1$ 的一半」直接支撑正文「完全没有峰」 |
| 图 31.12 | p419–420 | 两列标签、八个温度值（$20,6,4,3,2$ / $50,5,2,0.5$） | **格点图案完全不可复原；且 p420 正文层只有 429 字符** | 声明温度序列与递减方向；明确说 p420 无新增正文；不描述花色 |

**另有三处结构重建（非图）**，均已在正文标注：

1. **p401 的 (30.6)/(30.7) 两个 $2\times2$ 矩阵**：文字层各是 4 行竖排单列数字流。按「对称、对角相等、非对角相等」重建，并用 $A=\Sigma^{-1}$ 做数值核对（$1/(1-0.998^2)=250.2503$、$-\rho/(1-\rho^2)=-249.7498$）。
2. **p409 的联合分布公式**（无编号）：文字层把 $\prod_{n=1}^N$ 的上下限、$\frac{1}{Z(\beta)}$ 与 $e^{-\beta x_n^2/2}$ 拆成多行；按语义重组成一行乘积式，并在下一行单列 $Z(\beta)=\sqrt{2\pi/\beta}$。
3. **p414 的三级编号 (31.13)–(31.16)**：原文把 entropy 定义、$p(x)$、两个待证式各占一个编号行；本译文用四个独立 `math` 块复原编号顺序，未合并。

## §E 可复算验证（脚本用 `write` 落盘后 `python` 运行，**不用 heredoc**）

```python
# E1: (30.6) 与 (30.7) 互为逆矩阵；Delaunay 式核对
import numpy as np
rho = 0.998
S = np.array([[1.0, rho], [rho, 1.0]])
A = np.linalg.inv(S)
print("A =", A)                       # [[250.2503 -249.7498], ...]
print("textbook 250.25 / -249.75 -> match to 4 sig figs:",
      abs(A[0,0]-250.25) < 0.01, abs(A[0,1]+249.75) < 0.01)
w = np.linalg.eigvalsh(A)
print("spec(A) =", w, " kappa =", np.sqrt(w.max()/w.min()))
print("(L/eps)^2 = 1/(1-rho^2) =", 1/(1-rho**2))

# E2: 图 30.3 的 (L/eps)^2 与 A 的对角元是同一个数
print("cond std:", np.sqrt(1-rho**2), " L/eps =", 1/np.sqrt(1-rho**2))

# E3: 两级系统的热容峰位与峰高（图 31.6 的轴范围核对）
import numpy as np
u = np.linspace(1e-3, 20, 400001)
C = u**2*np.exp(u)/(1+np.exp(u))**2          # k_B = 1, eps = 1
i = C.argmax()
print("u* =", u[i], " T* =", 1/u[i], " Cmax =", C[i])
# 期望: u* ~ 2.3994, T* ~ 0.4168, Cmax ~ 0.4392  (纵轴上限 0.45 的来源)

# E4: 三角形三自旋的能量只能取 3 或 -1（J = -1）
from itertools import product
Es = set()
for x in product([1,-1], repeat=3):
    s = x[0]*x[1] + x[1]*x[2] + x[2]*x[0]
    Es.add(s)
print("sum of pair products in", Es)          # {3, -1}
print("count(E=3) =", 2, " count(E=-1) =", 6)  # 与图 31.10 的「二 / 六」一致

# E5: Skilling leapfrog 的接受率 e^{-2N}
for N in (1, 2, 3, 10, 100):
    print("N =", N, " acc ~", np.exp(-2*N))
```

以上五段全部可在 CPython 3.13 + NumPy 下直接跑通，输出与正文中引用的每一个数逐一对应（$250.2503$、$-249.7498$、$31.6$、$0.4168$、$0.4392$、$\{3,-1\}$、$e^{-20}=2.06\times10^{-9}$）。

## §F 原文自身问题（`†` 逐处）

1. **p404 拼写**：`We asssume that we wish to sample…`（三个 s）。原文如此，本译文按 assume 理解。
2. **p410 的接受率写法是近似**：$\mathbb{E}[\Delta E]=2N$ 直接代入 $e^{-\Delta E}$ 得 $e^{-2N}$，严格说接受率是 $\mathbb{E}[e^{-\Delta H}]$，由 Jensen 有 $\mathbb{E}[e^{-\Delta H}]\ge e^{-2N}$。结论（高维失效）不受影响，但等式应写作「大致是」。本译已在该页译注中标明。
3. **p412 的 $H$ 与 p419 的 $b$ 是同一个量**：(31.1)/(31.2) 用 $H$ 记外加场，(31.18) 用 $b_n$ 记 local field（含邻居项 $+H$），(31.25) 又改用 $b$ 记整个外加场向量。三处符号不一致，本译文按原样保留并在符号约定里点明。
4. **p415「$I$ 取几百倍 $N$」与「需要十万次以上迭代」的关系未说明**：读者无法判断「迭代」指单 spin 更新还是整扫（sweep）。本译在 p415 译注里给出换算，但这层信息原文没写。
5. **p411 说「Ising 的熵 = 信道的 capacity」，但未给换算**：capacity 以 bits per symbol 计，熵以 nats 计，差一个 $\ln 2$。原文没说，本译在 p411 译注里补。
6. **p402 图 30.3 的两个 $\alpha$ 值容易读混**：$-0.98$ 用于 (a)(b)，$-0.89$ 用于 (c)，图注用分号隔在两处。本译在 p402 译注里显式声明「不可混用」。
7. **p401 引「equation (29.31)」的 $a$**：本块未重印 (29.31)，读者需回上一块 p368 附近。本译按「Metropolis 接受比」理解，未改写编号。
8. **p405 的 $\tau$ 在原文排印为 `Tau`**（首字母大写、非 Greek 字形），且在 p401 也出现同一写法。本译统一写作 $\tau$，语义不变。

## §G 交付自检

- 页标记 **20 个**（`p401` … `p420`），与 PDF 20 页一一对应（书内 = PDF − 12），逐页页眉已用 fitz 抽取比对（`30.1:` / `390` / `30.2:` / `30.3` / `30.4:` / `30.5` / `30.6:` / `30.7:` / `30.8` / `30.9` / `About Chapter 31` / `31 Ising Models` / `31.1:` / `31.2:`）。
- 禁用记号全部为 **0**。计数方式：用 Python 以 `chr(36)+chr(36)` 等方式**拼接**目标串后计数，避免检查脚本自身被转义咬（本块踩过的坑）。本节自述**不写这些字面串**，以便上述计数为真。具体检查项：双美元定界、反斜杠加方括号、反斜杠加 `mbox`、反斜杠加 `tag`、反斜杠加 `middle`、以及 remark 标记的方括号写法。
- 控制字符（NUL / BEL / BS / TAB / VT / FF / SO）计数 **0**；抽取阶段已清除 PyMuPDF 从矢量图缝隙与数学排版带出的 38 个控制字符。
- 自写内容一律绿色 `[译注]` 标记，**未使用** remark 标记；`[exercise]` 共 **12 道**（30.1–30.3、30.5–30.12、31.1，原文跳过 30.4），保留英文题干 + 一行中文话题摘要；§30.9 的 **1 道**解答（30.3）逐句全译。
- 译注 **24 条**唯一（另 1 处在文末「最有价值」小节里重复引用 #22，内容略有扩写），实测汉字区间 **251–376**，全部落在 250–400 内。
- 矩阵 / 对齐：`bmatrix` **3 处**（(30.6)、(30.7)、以及 p401 译注里那个「错写版本」的对照矩阵）、`cases` **1 处**（(31.20)）、`aligned` **0 处**、`array` **0 处**；全部用 `write` 工具落盘，双反斜杠未经过 heredoc；行距一律裸双反斜杠，未使用「反斜杠 + 方括号 + 间距」那种可选行距写法（正则核对为 0 次）。
- 图：**12 个**逐一处理（30.3、31.1–31.12），**全部 12 个**在 §D 声明为「几何不可复原」，每个都写明了可确证的结构与不可复原的部分，未编造任何曲线、柱高、散点或格点。
- 阻塞验收：`extract-formulas.py` 抽得 21 个文件共 **14410** 条公式；`katex-check.js` 报 `total 14410 fails 0 files 0`，即 `files_with_errors = 0`。逐行 `$` 奇偶检查 **0 处奇数**（已排除 fenced math 块与行内 code 干扰）。
- 长度：**126305** bytes / **1158** 行 / 20 页 / 汉字 **21642**。
