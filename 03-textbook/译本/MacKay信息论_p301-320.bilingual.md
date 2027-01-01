# MacKay《Information Theory, Inference, and Learning Algorithms》行内双语 · PDF p301–320

> 源书：David J.C. MacKay, *Information Theory, Inference, and Learning Algorithms*, Cambridge University Press, 2003。
> **不是 Cover & Thomas**（那本是 *Elements of Information Theory*，两书章节结构完全不同，勿混）。
> 源 PDF：`C:/Users/27063/Documents/源料-教材/MacKay信息论/MacKay信息论_p301-320.pdf`（20 页）。
> **页码映射：书内页 = PDF 页 − 12**，即本块覆盖**书内 p289–p308**。
> 前一块 p281–300 的交接点：p296–300 已到书内 p284–288、第 20 章开头至 §20.1 K-means。

## 本块实际章节（self-check，用 fitz 抽页眉逐页确认）

| PDF 页 | 书内页 | 页眉 / 内容 |
|---|---|---|
| 301 | 289 | §20.2 Soft K-means clustering（承接 §20.1 末句） |
| 302 | 290 | 图 20.8 图注、§20.3 Conclusion、Further reading、§20.4 Exercises |
| 303 | 291 | §20.5 Solutions（解 20.1、解 20.3 前半） |
| 304 | 292 | 解 20.3 后半（20.18–20.22）、Exercise 20.5 + 解（20.23） |
| 305 | 293 | **第 21 章 Exact Inference by Complete Enumeration** 开章、§21.1 The burglar alarm、例 21.1 |
| 306 | 294 | noisy-or 真值表、后验 (21.4)(21.5) |
| 307 | 295 | 边缘化 (21.6)、explaining away、(21.7)、Eq. 21.2、§21.2 起 |
| 308 | 296 | §21.2 续、(21.8)、图 21.2 / 21.3、五参数 mixture |
| 309 | 297 | 图 21.4 / 21.5（line thickness / surface） |
| 310 | 298 | 五维参数空间、图 21.6、evidence (21.9)、$10^K$ |
| 311 | 299 | 图 21.7、Exercise 21.3 |
| 312 | 300 | **第 22 章 Maximum Likelihood and Clustering** 开章、§22.1、(22.1)–(22.6) |
| 313 | 301 | 图 22.1、例 22.2 / 22.3、(22.7)–(22.9) |
| 314 | 302 | (22.10)–(22.15)、§22.2、Exercise 22.5、(22.16)(22.17) |
| 315 | 303 | (22.18)–(22.21)、§22.3 Enhancements to soft K-means |
| 316 | 304 | (22.22)–(22.28)、Algorithm 22.2 / 22.4、图 22.3 |
| 317 | 305 | 图 22.5 / 22.6、§22.4 A fatal flaw of maximum likelihood、Exercise 22.6、图 22.7 |
| 318 | 306 | KABOOM!、(22.29)、MAP 批判、Further reading、Exercise 22.7 |
| 319 | 307 | Exercise 22.8–22.12、图 22.8 cocked hat |
| 320 | 308 | (22.32)(22.33)、Exercise 22.13（maxent） |

## 格式约定与本块的技术说明

1. **PDF 文字层上标丢失**：本题源 PDF 的所有上标在文字层里被压平成基线上字符（`10−7` 显示成 `10−7`、`e−8` 显示成 `e−8`、`10K` 显示成 `10K`、`σ2` 显示成 `σ2`）。正文一律**恢复成 $10^{-7}$、$e^{-8}$、$10^{K}$、$\sigma^2$** 的正确形式；凡我在还原时无法百分之百确定指数的，就地标注。
2. 行内公式 `$...$`，块级 ` ```math ` 围栏；不用双美元符号，不用反斜杠加方括号的 display 定界符，不用 Unicode 上下标，不用 tag 命令。
3. 自写内容一律用绿色加粗的方括号「译注」标记（写作方括号 + 译注二字），**严禁**使用 remark 字样；原书自带的 Example / Exercise / Algorithm 用彩色标签区分：<span style="color:#b9770e;">**Example**</span>（例题）、<span style="color:#7d3c98;">**Exercise**</span>（习题）、<span style="color:#1a5276;">**Algorithm**</span>（算法框）。**原文自身的问题**用 `†` 就地标记。
4. 习题：**英文题干原样保留** + 一行中文话题摘要（`[exercise]`）。
5. 插图一律保留占位与图注译文；**矢量曲线 / 散点 / 真值表的像素级形状不可从文字层复原，凡不可复原即明说，不编造坐标**。
6. 书内页 p289 起是第 20 章末尾与第 21、22 章开头：本块是全书第一次系统介绍「用枚举做精确推断」和「用最大似然做聚类」，术语密度高，故所有术语首现都给 `English（中文）`。

---

<!-- ===== p301 ===== -->

## 书内 p289 · §20.2 Soft K-means clustering（软 K-means 聚类）

<span style="color:#555;">（承接书内 p288 的末句，讲 K-means 里每个点的投票权：）</span>

它（每个数据点）在所属的那个簇里，与簇内其余所有点享有**同等的一票**；而在任何别的簇里，**一票都没有**。

### 20.2 Soft K-means clustering（软 K-means 聚类）

K-means 的这些毛病，正是 **soft K-means algorithm（软 K-means 算法）** 的动因，见 Algorithm 20.7。这个算法只有**一个**参数 $\beta$，我们可以把它叫作 **stiffness（刚性参数）**。

**Assignment step（分配步）** 每个数据点 $x^{(n)}$ 对每一个 mean（均值点）都得到一个「软」的 **degree of assignment（分配度）**。我们把 $x^{(n)}$ 被分配到簇 $k$ 的程度，称为簇 $k$ 对点 $n$ 的 **responsibility（责任度）** $r_k^{(n)}$：

```math
r_k^{(n)} = \frac{\exp\left(-\beta\, d(m^{(k)}, x^{(n)})\right)}{\sum_{k'} \exp\left(-\beta\, d(m^{(k')}, x^{(n)})\right)} .
```

（20.7）

第 $n$ 个点的 $K$ 个 responsibilities 之和为 $1$。

**Update step（更新步）** 模型参数——也就是那些 means——被调整到「它所负责的那些数据点的样本均值」上去：

```math
m^{(k)} = \frac{\sum_n r_k^{(n)} x^{(n)}}{R^{(k)}} ,
```

（20.8）

其中 $R^{(k)}$ 是 mean $k$ 的**总 responsibility**：

```math
R^{(k)} = \sum_n r_k^{(n)} .
```

（20.9）

<span style="color:#1a5276;">**Algorithm 20.7 · Soft K-means algorithm, version 1（软 K-means 算法第一版）**</span>

（原书此框的逐步伪码与硬 K-means 一一对应：初始化 means → 反复做 assignment step 与 update step，直到 responsibilities 与 means 不再变化。）

请注意这个 soft K-means 算法与硬 K-means（Algorithm 20.2）的相似之处。**update step 完全相同**；唯一的差别是 responsibilities $r_k^{(n)}$ 可以取 $0$ 到 $1$ 之间的值。而在 K-means 里，分配 $\hat{k}^{(n)}$ 是在距离上取一个 `min`；这里给 responsibilities 定值的规则，是一个 **soft-min（软最小）**，即 (20.7)。

<span style="color:#7d3c98;">**Exercise 20.2**</span> [exercise] *Show that as the stiffness $\beta$ goes to $\infty$, the soft K-means algorithm becomes identical to the original hard K-means algorithm, except for the way in which means with no assigned points behave. Describe what those means do instead of sitting still.*

> [exercise 摘要] 证明 $\beta \to \infty$ 时 soft-min 退化为硬 min，两算法完全相同；**唯一残留差别**是「没有任何点归它管」的那个 mean：硬版让它原地不动，软版让它往哪里跑？（答案方向：$R^{(k)} \to 0$ 时 (20.8) 是 $0/0$，实际数值上会被其余点的极小 responsibilities 拽向全体数据的重心。）

从量纲上看，stiffness $\beta$ 是 **inverse-length-squared（长度的负二次方）**，所以可以给它配一个 **lengthscale（长度尺度）**：

```math
\sigma \equiv 1/\sqrt{\beta} .
```

soft K-means 算法在图 20.8 中演示。lengthscale 由环绕四个 means 的圆的**半径**表示。每一幅子图给出的是：对**不同的** lengthscale $\sigma$，算法最终收敛到的那个 fixed point（不动点）。

### 20.3 Conclusion（小结）

到此为止，我们也许已经通过引入一个额外的**复杂度控制参数** $\beta$，修好了原始 K-means 算法的一部分毛病。可是 $\beta$ 该怎么设？还有 elongated clusters（细长簇）的问题——

[Figure 20.8：soft K-means version 1 在 40 点数据上，随 lengthscale 由大到小逐级分裂的五个收敛态]

---

<!-- ===== p302 ===== -->

## 书内 p290 · 图 20.8 图注 · 小结续 · 习题

**Figure 20.8（图注译文）** Soft K-means algorithm, version 1，施用于一个**40 个点**的数据集，$K = 4$。隐含的 lengthscale 参数 $\sigma = 1/\beta^{1/2}$ 由大变小地变化。每幅图显示四个 means 的状态，隐含 lengthscale 由四个圆的半径表示；这是跑了几十次迭代之后的结果。**在最大的 lengthscale 上，四个 means 精确地全部收敛到数据的均值（同一个点）**。接着四个 means 分成**两组、每组两个**。在更短的 lengthscale 上，这两对各自又 **bifurcate（分岔）** 成子群。

接着上一页的话说完：以及**权重不等、宽度不等**的簇，这些问题怎么办？只加一个 stiffness 参数 $\beta$，是不可能让这些麻烦统统消失的。

我们会在后面某一章回到这些问题，那时我们会发展出聚类的 **mixture-density-modelling（混合密度建模）** 视角。

### Further reading（延伸阅读）

聚类的 **vector quantization（矢量量化）** 进路，见 (Luttrell, 1989; Luttrell, 1990)。

### 20.4 Exercises（习题）

<span style="color:#7d3c98;">**Exercise 20.3**</span> [exercise] *Explore the properties of the soft K-means algorithm, version 1, assuming that the datapoints $\{x\}$ come from a single separable two-dimensional Gaussian distribution with mean zero and variances $(\mathrm{var}(x_1), \mathrm{var}(x_2)) = (\sigma_1^2, \sigma_2^2)$, with $\sigma_1^2 \gt \sigma_2^2$. Set $K = 2$, assume $N$ is large, and investigate the fixed points of the algorithm as $\beta$ is varied. [Hint: assume that $m^{(1)} = (m, 0)$ and $m^{(2)} = (-m, 0)$.]*

> [exercise 摘要] 数据本来只有一个簇（各向异性高斯），却强迫 $K=2$；扫 $\beta$ 找出软算法在什么条件下会**凭空劈成两半**。这是把「过拟合」翻译成一个可算的临界条件，答案就是下一节解出的 $\sigma_1^2 \beta = 1$。

<span style="color:#7d3c98;">**Exercise 20.4**</span> [exercise] *Consider the soft K-means algorithm applied to a large amount of one-dimensional data that comes from a mixture of two equal-weight Gaussians with true means $\mu = \pm 1$ and standard deviation $\sigma_P$, for example $\sigma_P = 1$. Show that the hard K-means algorithm with $K = 2$ leads to a solution in which the two means are further apart than the two true means. Discuss what happens for other values of $\beta$, and find the value of $\beta$ such that the soft algorithm puts the two means in the correct places.*

> [exercise 摘要] 硬 K-means 在「真均值 $\pm 1$ 的两个对称高斯」上会**把两个均值估得比真值更开**——这是系统性偏差，不是随机噪声；再问：取多大的 $\beta$ 才能把这个偏差刚好抵消回 $\pm 1$？（数值答案在书内 p481 的习题解里，本块不覆盖。）

---

<!-- ===== p303 ===== -->

## 书内 p291 · §20.5 Solutions（习题解答）

### 20.5 Solutions

**Solution to exercise 20.1（书内 p287 那道题）** 我们可以给 K-means 算法的状态配一个 **energy（能量）**：在每一个点 $x^{(n)}$ 与「对它负责的那个 mean」之间连一根弹簧。一根弹簧的能量正比于它长度的**平方**，即 $\beta\, d(x^{(n)}, m^{(k)})$，其中 $\beta$ 是弹簧的 stiffness。

所有弹簧的总能量，就是这个算法的一个 **Lyapunov function（李雅普诺夫函数）**，因为：

（a）**assignment step 只会让能量下降**——一个点只有在「它那根弹簧的长度会变短」的时候才会改换门庭；

（b）**update step 只会让能量下降**——把 $m^{(k)}$ 移到均值处，正是最小化它那些弹簧能量的做法；

（c）**能量有下界**——这是 Lyapunov function 的第二个条件。

既然算法有 Lyapunov function，它就收敛。

**Solution to exercise 20.3（书内 p290 那道题）** 若两个 means 初始化为 $m^{(1)} = (m, 0)$ 与 $m^{(1)} = (-m, 0)$†，则对位于 $x_1, x_2$ 的一个点，assignment step 给出

```math
r_1(x) = \frac{\exp\left(-\beta(x_1 - m)^2/2\right)}{\exp\left(-\beta(x_1 - m)^2/2\right) + \exp\left(-\beta(x_1 + m)^2/2\right)}
```

（20.10）

```math
= \frac{1}{1 + \exp\left(-2\beta m x_1\right)} ,
```

（20.11）

而更新后的 $m$ 是

```math
m' = \frac{\int \mathrm{d}x_1\, P(x_1)\, x_1\, r_1(x)}{\int \mathrm{d}x_1\, P(x_1)\, r_1(x)}
```

（20.12）

```math
= 2 \int \mathrm{d}x_1\, P(x_1)\, x_1\, \frac{1}{1 + \exp\left(-2\beta m x_1\right)} .
```

（20.13）

† **原文自身的问题**：这里第二个初始化写成了 $m^{(1)} = (-m, 0)$，按上下文（$K=2$、两个 means 对称）应当是 $m^{(2)}$。这是原书排版错误，不是记号约定。

现在，$m = 0$ 是一个 fixed point（不动点），但问题在于：它是**稳定**的还是**不稳定**的？对于很小的 $m$（即 $\beta \sigma_1 m \ll 1$），可以 Taylor 展开

```math
\frac{1}{1 + \exp\left(-2\beta m x_1\right)} \simeq \frac{1}{2}\left(1 + \beta m x_1\right) + \cdots
```

（20.14）

于是

```math
m' \simeq \int \mathrm{d}x_1\, P(x_1)\, x_1\, (1 + \beta m x_1)
```

（20.15）

```math
= \sigma_1^2 \beta m .
```

（20.16）

对小的 $m$，在这套映射下 $m$ 要么指数增长、要么指数衰减，取决于 $\sigma_1^2 \beta$ 是**大于**还是**小于** $1$。不动点 $m = 0$ **当**

```math
\sigma_1^2 \le 1/\beta
```

（20.17）

时稳定，否则不稳定。［顺带一提：这个推导说明该结论是**一般**的，对任何方差为 $\sigma_1^2$ 的真实分布 $P(x_1)$ 都成立，并不限于高斯。］

若 $\sigma_1^2 \gt 1/\beta$，就发生 **bifurcation（分岔）**：原先在 $m = 0$ 的不稳定不动点两侧，各出现一个稳定不动点。为了展示这个分岔，图 20.10 给出了在**固定** $\beta = 1$、一维数据标准差为 $\sigma_1$ 时，对各个 $\sigma_1$ 跑 soft K-means 的结果。图 20.11 从另一个视角展示这个 **pitchfork bifurcation（叉形分岔）**：数据的标准差 $\sigma_1$ 固定，而算法的 lengthscale $\sigma = 1/\beta^{1/2}$ 沿横轴变化。

[Figure 20.10：$\beta$ 固定时，稳定 mean 位置随数据标准差 $\sigma_1$ 的变化——粗线是数值结果，细线是 (20.22) 的解析近似]

**图 20.10 的坐标读数（原书轴标注）**：横轴 $\sigma_1$ 从 $-4$ 到 $4$（原书把纵轴刻度 0…4 与横轴 $-4$…4 一并排印，说明这是「均值位置 vs $\sigma_1$」的对称展开画法）；**曲线本身的精确形状无法从 PDF 文字层复原，此处只保留轴范围与图注，不臆造拐点坐标。**

[Figure 20.11：$\sigma_1$ 固定时，稳定 mean 位置随算法 lengthscale $1/\beta^{1/2}$ 的变化]

**图 20.11 的坐标读数**：纵轴 $-0.8$ 到 $0.8$，横轴 $0$ 到 $2$；另附 $x$ 轴 $-2$…$2$ 的两个小插图画数据密度与最终 mean 位置（原书以 `Data density` / `Mean locns.` 标注）。**叉臂的精确形状同样不可复原。**

---

<!-- ===== p304 ===== -->

## 书内 p292 · 解 20.3 续 · 习题 20.5 及其解答

这里有一个**廉价的**理论，用来建模超过分岔点之后被拟合出来的参数 $\pm m$ 会怎样变化，办法是把级数展开继续往下推。这种「把级数续到分岔之外」的做法相当可疑，因为本来就不能指望该级数在分岔点之外收敛，**但这个理论居然拟合得很好**。

我们把解析近似再多取一项：

```math
\frac{1}{1 + \exp\left(-2\beta m x_1\right)} \simeq \frac{1}{2}\left(1 + \beta m x_1 - \frac{1}{3}(\beta m x_1)^3\right) + \cdots
```

（20.18）

于是可以解出分岔的**领头阶形状**，它依赖于该分布的**四阶矩**：

```math
m' \simeq \int \mathrm{d}x_1\, P(x_1)\, x_1 \left(1 + \beta m x_1 - \frac{1}{3}(\beta m x_1)^3\right)
```

（20.19）

```math
= \sigma_1^2 \beta m - \frac{1}{3}(\beta m)^3\, 3\sigma_1^4 .
```

（20.20）

［在 (20.20) 处我们用了「$P(x_1)$ 是高斯」这一事实来求四阶矩：高斯的三阶矩为 $0$、四阶矩为 $3\sigma_1^4$，所以 $\int P x_1^3 = 0$、$\int P x_1^4 = 3\sigma_1^4$。］

这个映射在满足下式的 $m$ 处有不动点：

```math
\sigma_1^2 \beta \left(1 - (\beta m)^2 \sigma_1^2\right) = 1 ,
```

（20.21）

也就是

```math
m = \pm\, \beta^{-1/2}\, \frac{\left(\sigma_1^2 \beta - 1\right)^{1/2}}{\sigma_1^2 \beta} .
```

（20.22）

图 20.10 中的**细线**就是这条理论近似。图 20.10 展示的是**固定 $\beta$ 时**分岔随 $\sigma_1$ 的变化；图 20.11 展示的是**固定 $\sigma_1$ 时**分岔随 $1/\beta^{1/2}$ 的变化。

<span style="color:#7d3c98;">**Exercise 20.5**</span> [exercise] *Why does the pitchfork in figure 20.11 tend to the values $\sim \pm 0.8$ as $1/\beta^{1/2} \to 0$? Give an analytic expression for this asymptote.*

> [exercise 摘要] 当算法的 lengthscale 趋于 $0$（即 $\beta \to \infty$、分配趋于完全硬）时，两个稳定 mean 并不趋于 $\pm 1$（真均值），而是趋于 $\pm 0.798$。问：这个数从哪来？

**Solution to exercise 20.5（解答）** 这个渐近值就是 **rectified Gaussian（整流高斯）** 的均值：

```math
\left(\int_0^{\infty} \mathrm{Normal}(x, 1)\, x\, \mathrm{d}x\right) \Big/ 1/2 \;=\; \sqrt{2/\pi} \;\simeq\; 0.798 .
```

（20.23）

<span style="color:#1e8449;">**[译注]** $\sqrt{2/\pi}\approx 0.798$ 是硬 K-means 系统性偏差的闭式证据，不是拟合噪声。(20.23) 的来历：$\beta\to\infty$ 时 responsibilities 退化成半轴指示函数，(20.13) 于是只对 $x_1 \gt 0$ 求加权均值，得 $1/\sqrt{2\pi}\approx 0.3989$，再除以这段区间的质量 $1/2$，即 $0.7979$。三步都可手算，没有任何数值拟合。它给的方向感是：真均值 $\pm 1$、间距只有 $2\sigma_P$，硬 K-means 给出 $\pm 0.798$，偏差 $0.202$，约 20%，符号向内；而 Exercise 20.4 在 $\sigma_P$ 更小时给出向外撑的结果——**偏差的符号取决于簇间重叠度**，重叠越大越向内塌。**消失测试**：抽掉 (20.11) 这个 logistic 封闭形式，就只能对每个 $\beta$ 数值积分一次 (20.12)，(20.23) 的解析渐近与图 20.10 的细线全部写不出，只剩网格扫描。**落点**：§20.5 (20.23)、Exercise 20.4 / 20.5；对照 Bishop *PRML* §9.2（同款 $\sqrt{2/\pi}$）。定量地说：若数据真的只来自一个高斯，而硬把 $K$ 设成 $2$，$0.798$ 这个数就是**模型错配的价钱**——两个本该重合的均值被撑开到间距 $1.596$，而制造这一切所需的临界条件只是 $\sigma_1^2\beta \gt 1$。</span>

---

<!-- ===== p305 ===== -->

## 书内 p293 · 第 21 章 Exact Inference by Complete Enumeration（用完全枚举做精确推断）

# 21 Exact Inference by Complete Enumeration

我们打开工具箱，来讨论处理概率的一种**暴力**推断方法：把所有 hypotheses（假设）**完全枚举**出来，并逐一评估它们的概率。这是一个**精确**方法；而把它真正做下去的困难程度，正好motivate 后面几章要引入的那些更聪明的精确方法与近似方法。

## 21.1 The burglar alarm（防盗警报）

Bayesian probability theory（贝叶斯概率论）有时被称为「被放大的常识」（common sense, amplified）。在思考下面这些问题时，请先问问你的常识觉得答案是多少；然后我们来看贝叶斯方法如何**证实**你的日常直觉。

[Figure 21.1：防盗警报问题的 belief network（信念网络）——四个节点 Earthquake / Burglar / Alarm / Radio / Phonecall 的有向连接]

**Figure 21.1（图注）** 防盗警报问题的 belief network。原书用有向弧画出五个随机变量之间的依赖：Burglar 与 Earthquake 指向 Alarm，Alarm 指向 Phonecall，Earthquake 指向 Radio。**弧的具体落点与节点排布在文字层里只剩标签，此处按 (21.1) 的因子分解复原连接关系，图形位置不复原。**

<span style="color:#b9770e;">**Example 21.1（例）**</span> Fred 住在洛杉矶，每天开 60 英里车去上班。某天他在上班时接到邻居电话，说 Fred 家的防盗警报在响。**今天他家有窃贼的概率是多少？**

在开车回家查看的路上，Fred 从收音机里听到：当天在他家附近发生了一次**小地震**。「哦，」他松了一口气说，「那大概是地震触发了警报吧。」**那么他家有窃贼的概率又是多少？**（据 Pearl, 1988）

我们引入变量：$b$（今天 Fred 家有窃贼）、$a$（警报在响）、$p$（Fred 接到邻居报告警报的电话）、$e$（今天 Fred 家附近发生了小地震）、$r$（Fred 听到了地震的广播报道）。这些变量的联合概率可以这样因子分解：

```math
P(b, e, a, p, r) = P(b)\,P(e)\,P(a \mid b, e)\,P(p \mid a)\,P(r \mid e) ,
```

（21.1）

而各概率的合理取值如下：

**1. 有窃贼的概率：**

```math
P(b = 1) = \beta, \qquad P(b = 0) = 1 - \beta ,
```

（21.2）

例如取 $\beta = 0.001$，意味着**平均三年发生一次**入室盗窃。

**2. 发生地震的概率：**

```math
P(e = 1) = \epsilon, \qquad P(e = 0) = 1 - \epsilon ,
```

（21.3）

例如取 $\epsilon = 0.001$；我们断言地震与窃贼**相互独立**，即先验 $P(b, e) = P(b)P(e)$。这看起来是合理的——除非我们把那种「地震一过就趁乱下手」的机会主义窃贼考虑进来。

<!-- ===== p306 ===== -->

## 书内 p294 · noisy-or 真值表 · 第一次后验计算

**3. 警报响的概率** 我们假设：只要下列三件事之一发生，警报就会响：

（a）窃贼进屋，触发了警报（设警报的可靠度为 $\alpha_b = 0.99$，即 99% 的窃贼会触发警报）；

（b）发生地震，触发了警报（设 $\alpha_e = 0.01$，即 1% 的警报由地震触发？）；

（c）其他事件造成误报；设误报率 $f = 0.001$，于是 Fred 家平均三年碰到一次非地震原因的误报。

［$a$ 对 $b$ 与 $e$ 的这种依赖方式，称为 **noisy-or（噪声或）**。］

给定 $b$ 与 $e$ 时 $a$ 的条件概率于是是：

| 条件 | $P(a = 0 \mid b, e)$ | $P(a = 1 \mid b, e)$ |
|---|---|---|
| $b=0,\ e=0$ | $(1-f)$ | $f$ |
| $b=1,\ e=0$ | $(1-f)(1-\alpha_b)$ | $1-(1-f)(1-\alpha_b)$ |
| $b=0,\ e=1$ | $(1-f)(1-\alpha_e)$ | $1-(1-f)(1-\alpha_e)$ |
| $b=1,\ e=1$ | $(1-f)(1-\alpha_b)(1-\alpha_e)$ | $1-(1-f)(1-\alpha_b)(1-\alpha_e)$ |

换成数字就是：

| 条件 | $P(a = 0 \mid b, e)$ | $P(a = 1 \mid b, e)$ |
|---|---|---|
| $b=0,\ e=0$ | 0.999 | 0.001 |
| $b=1,\ e=0$ | 0.009 99 | 0.990 01 |
| $b=0,\ e=1$ | 0.989 01 | 0.010 99 |
| $b=1,\ e=1$ | 0.009 890 1 | 0.990 109 9 |

我们假设：**警报不响时邻居绝不会打电话**，即 $P(p = 1 \mid a = 0) = 0$；同理广播电台也是可信的报道者，$P(r = 1 \mid e = 0) = 0$。要回答上面那两个问题，我们**并不需要**指定 $P(p = 1 \mid a = 1)$ 或 $P(r = 1 \mid e = 1)$，因为观测到 $p = 1$ 与 $r = 1$ 分别给了我们「$a = 1$」与「$e = 1$」的**确定性**。

关于窃贼的那两个问题，可以这样回答：在给定现有信息的条件下，算出**所有** hypotheses 的后验概率。先提醒自己：在观测到 $p$ 或 $r$ 之前，有窃贼的概率是 $P(b = 1) = \beta = 0.001$，发生地震的概率是 $P(e = 1) = \epsilon = 0.001$，而且这两个命题**相互独立**。

首先，当 $p = 1$ 时，我们知道警报在响，即 $a = 1$。$b$ 与 $e$ 的后验概率变成：

```math
P(b, e \mid a = 1) = \frac{P(a = 1 \mid b, e)\,P(b)\,P(e)}{P(a = 1)} .
```

（21.4）

分子的四个可能取值是

| 项 | 计算 | 数值 |
|---|---|---|
| $P(a=1\mid b=0,e=0)\times P(b=0)\times P(e=0)$ | $0.001 \times 0.999 \times 0.999$ | 0.000 998 |
| $P(a=1\mid b=1,e=0)\times P(b=1)\times P(e=0)$ | $0.990\,01 \times 0.001 \times 0.999$ | 0.000 989 |
| $P(a=1\mid b=0,e=1)\times P(b=0)\times P(e=1)$ | $0.010\,99 \times 0.999 \times 0.001$ | 0.000 010 979 |
| $P(a=1\mid b=1,e=1)\times P(b=1)\times P(e=1)$ | $0.990\,109\,9 \times 0.001 \times 0.001$ | $9.9 \times 10^{-7}$ |

归一化常数就是这四数之和，$P(a = 1) = 0.002$；后验概率是

```math
\begin{aligned}
P(b=0, e=0 \mid a=1) &= 0.4993 \\
P(b=1, e=0 \mid a=1) &= 0.4947 \\
P(b=0, e=1 \mid a=1) &= 0.0055 \\
P(b=1, e=1 \mid a=1) &= 0.0005 .
\end{aligned}
```

（21.5）

---

<!-- ===== p307 ===== -->

## 书内 p295 · 边缘化 · explaining away · §21.2 起

为了回答「曾有窃贼的概率是多少」这个问题，我们对地震变量 $e$ 做 **marginalize（边缘化）**：

```math
\begin{aligned}
P(b=0 \mid a=1) &= P(b=0, e=0 \mid a=1) + P(b=0, e=1 \mid a=1) = 0.505 ,\\
P(b=1 \mid a=1) &= P(b=1, e=0 \mid a=1) + P(b=1, e=1 \mid a=1) = 0.495 .
\end{aligned}
```

（21.6）

所以「当时有窃贼」的机会**接近 50%**。有一点很重要：$b$ 与 $e$ 这两个变量**先验独立，后验却不再独立**。后验分布 (21.5) 不是 $b$ 与 $e$ 的可分离函数。要说明这一点，最简单的办法是看「得知 $e = 1$ 」会造成什么影响。

当我们得知 $e = 1$ 时，$b$ 的后验概率由下式给出：$P(b \mid e=1, a=1) = P(b, e=1 \mid a=1) / P(e=1 \mid a=1)$，也就是把 (21.5) 的**下面两行**除以它们的和 $P(e = 1 \mid a = 1) = 0.0060$。于是 $b$ 的后验概率是：

```math
\begin{aligned}
P(b = 0 \mid e=1, a=1) &= 0.92 \\
P(b = 1 \mid e=1, a=1) &= 0.08 .
\end{aligned}
```

（21.7）

于是现在「Fred 家有窃贼」的机会只剩 **8%**。这与日常直觉一致：当 Fred 得知发生了地震——那是警报的**另一种解释**——$b = 1$（警报的一个可能原因）的概率就下降了。

### Explaining away（解释消除）

这个现象——某个数据（本例中数据是 $a = 1$）的诸可能原因之一（$b = 1$），在**另一个**原因（$e = 1$）变得更可能时，自身反而变得更不可能，尽管这两个原因在先验上是相互独立的变量——就叫做 **explaining away**。

**Explaining away 是正确的推断的一个本质特征**，也是任何人工智能都应当复现的特征。

如果我们认为邻居和广播电台不可靠或反复无常，以至于我们并不确定警报真的在响、也不确定地震真的发生过，那么计算会更复杂，但 explaining-away 效应依然存在：地震报道 $r$ 的到来，同时让「警报真的在响」更可能、让「当时有窃贼」更不可能。

总结一下：我们通过**枚举** $(b, e)$ 的全部四个 hypotheses、求出它们的后验概率、再做边缘化，解出了关于窃贼的那些推断问题。

<span style="color:#7d3c98;">**Exercise 21.2**</span> [exercise] *After Fred receives the phone-call about the burglar alarm, but before he hears the radio report, what, from his point of view, is the probability that there was a small earthquake today?*

> [exercise 摘要] 只要「警报在响」这一个证据，地震的后验是多少？（答案可由 (21.5) 直接读出：$P(e=1\mid a=1) = 0.0060$，是**先验 0.001 的六倍**——这正是 explaining away 的另一半：`原因` 互为证据。）

### 21.2 Exact inference for continuous hypothesis spaces（连续假设空间上的精确推断）

我们今后会遇到许多 hypothesis spaces（假设空间），它们**天然**被视为连续的。例如 §3.1（书内 p48）里那个未知的衰变长度 $\lambda$ 生活在一维连续空间里；而高斯分布的未知均值与标准差 $\mu, \sigma$ 生活在二维连续空间里。

不过，在任何实际计算机实现中，这样的连续空间都必然会被**离散化**，因此原则上就可以被枚举——比如取一个参数值的网格。在图 3.2 中，我们曾经把「衰变长度的似然作为 $\lambda$ 的函数」画出来，办法是在一系列**细密间隔**的点上对 likelihood 求值。

---

<!-- ===== p308 ===== -->

## 书内 p296 · 两参数模型 · 五参数混合模型

### A two-parameter model（一个双参数模型）

我们拿高斯分布作为「二维假设空间」模型的一个例子。一维高斯的参数是均值 $\mu$ 与标准差 $\sigma$：

```math
P(x \mid \mu, \sigma) = \frac{1}{\sqrt{2\pi}\,\sigma} \exp\left(-\frac{(x - \mu)^2}{2\sigma^2}\right) \equiv \mathrm{Normal}(x;\, \mu, \sigma^2) .
```

（21.8）

图 21.2 展示了关于一维高斯的均值与标准差的**一百个** hypotheses 的枚举。这些 hypotheses 均匀地排布在一个 $10 \times 10$ 的方格网上，覆盖 $\mu$ 的十个取值与 $\sigma$ 的十个取值。每个 hypothesis 用一幅小图表示：它给 $x$ 安置的概率密度长什么样。

[Figure 21.2：一维高斯的 100 个假设的枚举——横轴 $\mu$、纵轴 $\sigma$ 构成 $10\times10$ 网格，每格画一条该参数下的高斯密度曲线]

**Figure 21.2（图注）** 对整个（离散化后的）假设空间做枚举，对象是一个参数为 $\mu$（横轴）与 $\sigma$（纵轴）的高斯。**十个 $\mu$ × 十个 $\sigma$ 的具体取值、以及每格曲线的峰高，文字层里没有留下，只有图注文字；此处不臆造。**

现在我们来考察：给定数据点 $x_n$（$n = 1, \ldots, N$，假定是从该密度中独立抽取的），如何推断 $\mu$ 与 $\sigma$。

设想我们采到了数据，例如图 21.3 里的**五个**点。我们现在可以为这一百个 subhypotheses（子假设）逐个求出后验概率，办法是对**每个**子假设求 likelihood，即 $P(\{x_n\}_{n=1}^{5} \mid \mu, \sigma)$ 的值。这些 likelihood 值在图 21.4 中用**线的粗细**示意编码。**likelihood 小于最大 likelihood 的 $e^{-8}$ 倍**的子假设，已被删去不画。

[Figure 21.3：五个数据点 $\{x_n\}_{n=1}^{5}$，横轴是数据取值 $x_n$，纵轴无意义]

**图 21.3 的坐标读数**：原书横轴刻度为 $-0.5,\ 0,\ 0.5,\ 1,\ 1.5,\ 2,\ 2.5$；**五个点的具体横坐标文字层未保留（纵轴本身按图注「无意义」），故不臆造。**

换一个更细的网格，同样的信息可以画成 $\mu$ 与 $\sigma$ 的**曲面图或等高线图**（图 21.5）。

### A five-parameter mixture model（一个五参数混合模型）

用肉眼看数据（图 21.3），你大概会同意：它们看起来更像是来自**两个**高斯的 **mixture（混合）**，而不是单一高斯。两个高斯要用两个均值、两个标准差、两个混合系数 $\pi_1$ 与 $\pi_2$ 来定义，满足 $\pi_1 + \pi_2 = 1$、$\pi_i \ge 0$：

```math
P(x \mid \mu_1, \sigma_1, \pi_1, \mu_2, \sigma_2, \pi_2) = \frac{\pi_1}{\sqrt{2\pi}\,\sigma_1}\exp\left(\frac{-(x-\mu_1)^2}{2\sigma_1^2}\right) + \frac{\pi_2}{\sqrt{2\pi}\,\sigma_2}\exp\left(\frac{-(x-\mu_2)^2}{2\sigma_2^2}\right) .
```

我们来枚举这个替代模型的 subhypotheses。参数空间是**五维**的，想在一页纸上表示出来就变得有挑战性了。

---

<!-- ===== p309 ===== -->

## 书内 p297 · 图 21.4 与图 21.5

[Figure 21.4：用线的粗细编码 likelihood 的整张假设空间图——$10\times10$ 网格，每个子假设画一条高斯曲线，细到一定程度即视为被数据否决]

**Figure 21.4（图注）** 给定图 21.3 的数据，likelihood 函数用线的粗细表示。**likelihood 小于最大 likelihood 的 $e^{-8}$ 倍的子假设不画**。

[Figure 21.5：同一 likelihood 的曲面图与等高线图，横轴 $\mu$、纵轴 $\sigma$；右侧另有固定 $\sigma$ 切片上的后验]

**Figure 21.5（图注）** 一个高斯分布各参数的 likelihood 函数。左：$\log$ likelihood 关于 $\mu$ 与 $\sigma$ 的**曲面图**；右：同一函数的**等高线图**。该 $N = 5$ 点的数据集有均值 $\bar{x} = 1.0$、以及 $S = \sum (x - \bar{x})^2 = 1.0$。

**图 21.5 的坐标读数（原书轴标注）**：曲面图的横轴 $\mu$ 为 $0$ 到 $2$、纵轴 $\sigma$ 为 $0.2$ 到 $1$，竖轴为 $0$ 到 $0.06$；等高线图的横轴 $\mu$ 为 $0$ 到 $2$、纵轴 $\sigma$ 为 $0.1$ 到 $1$，等高线取 $0.1, 0.2, \ldots, 1$ 若干层。**曲面的真实峰位与脊线走向无法从文字层复原，此处只报轴范围。**

<span style="color:#1e8449;">**[译注]** $\bar{x}$ 与 $S$ 是这个 likelihood 的 sufficient statistics：$N=5$ 的五个自由度被压成两个数，压缩比 $5\to 2$；图 21.5 网格上每格的高度只是 $(\bar{x}, S, \mu, \sigma)$ 的函数（见书内 p300 的 (22.2)–(22.4)）。这话的分量在于它**把推断的输入规模与数据量解耦**：无论采 $5$ 个点还是 $5\times 10^{6}$ 个点，进入后验计算的状态始终是 $2$ 个数。**消失测试**：若 likelihood 依赖三阶矩或逐点残差，$\mu$-$\sigma$ 平面上的后验就不能用一张二维表表达，书内 p298–299 的 $10^K$ 枚举复杂度论证随之失效，只能改成逐点循环，网格法立刻从 $O(10^K)$ 退化为 $O(N\cdot 10^K)$。**落点**：§22.1 (22.2)–(22.4)、本页图 21.5；对照 Casella & Berger §6.2.2 的因子分解定理。顺带一个反例作对照：柯西分布连期望都不存在，因此不存在有限维充分统计量，对它连「两个数概括数据」这第一步都做不到，网格枚举也就无从谈起。</span>

---

<!-- ===== p310 ===== -->

## 书内 p298 · 五维枚举 · evidence 与 $10^K$

图 21.6 枚举了 **800 个** subhypotheses，它们在五个参数 $\mu_1, \mu_2, \sigma_1, \sigma_2, \pi_1$ 上取不同值。两个 means 沿**水平方向**各取**五个**值；两个标准差沿**竖直方向**各取**四个**值；而 $\pi_1$ 沿竖直方向取**两个**值。这五个参数结合起来，就是 $5 \times 5 \times 4 \times 4 \times 2 = 800$ 个 hypotheses。

[Figure 21.6：两个高斯混合的整个（离散化）假设空间的枚举——上半部分 $\pi_1,\pi_2 = 0.6,0.4$，下半部分 $0.8,0.2$；$\mu_1,\mu_2$ 横向变化，$\sigma_1,\sigma_2$ 纵向变化]

**Figure 21.6（图注）** 两个高斯之混合的整个（离散化）假设空间的枚举。混合分量的权重在上半部分是 $\pi_1, \pi_2 = 0.6, 0.4$，下半部分是 $0.8, 0.2$。均值 $\mu_1$ 与 $\mu_2$ 沿水平方向变化，标准差 $\sigma_1$ 与 $\sigma_2$ 沿竖直方向变化。

鉴于这五个数据点，我们可以把这五个参数上的推断表示成图 21.7 那样。

[Figure 21.7：同一 800 格假设空间上的 likelihood（线粗细编码），小于最大值的 $e^{-8}$ 倍者不画，因此留下大片空白]

**Figure 21.7（图注）** 推断「两个高斯的混合」。给定图 21.3 的数据，likelihood 用线的粗细表示，假设空间与图 21.6 完全相同。likelihood 小于最大 likelihood 的 $e^{-8}$ 倍的 subhypotheses 不画，于是出现空白区域——那些空白对应的是**已被数据排除**的假设。

如果我们想比较「单高斯模型」与「两高斯混合模型」，可以求出各模型的**后验概率**，办法是对每个模型 $H$ 求 **marginal likelihood（边缘似然）**，也叫 **evidence（证据）**：$P(\{x\} \mid H)$。这个 evidence 由对参数 $\theta$ 积分给出；积分可以通过对被枚举的各个 $\theta$ 取值**求和**来数值实现：

```math
P(\{x\} \mid H) = \sum_{\theta} P(\theta)\, P(\{x\} \mid \theta, H) ,
```

（21.9）

其中 $P(\theta)$ 是参数值网格上的先验分布，这里取为均匀分布。

对「两个高斯的混合」而言，这个积分是一个**五维**积分；要做得足够准，网格就必须比图中所示**细得多**。如果观测数据把 $K$ 个参数中每一个的不确定性都缩小了——比如说——十倍，那么暴力积分至少需要 $10^{K}$ 个格点。

<!-- ===== p311 ===== -->

## 书内 p299 · 图 21.7（续）· Exercise 21.3

<span style="color:#555;">（p298 末尾引用的图 21.7，其图注排在书内 p299 页首，故在此补全。）</span>

**Figure 21.7（图注）** 推断两个高斯的混合。给定图 21.3 的数据，likelihood 用线的粗细表示；假设空间与图 21.6 所示完全相同。likelihood 小于最大 likelihood 的 $e^{-8}$ 倍的 subhypotheses 不画，因而留下空白区域——这些空白对应的正是**被数据排除掉**的那些假设。

这种「计算量随模型规模**指数增长**」的现象，就是 complete enumeration（完全枚举）极少成为一种可行的计算策略的原因。

<span style="color:#7d3c98;">**Exercise 21.3**</span> [exercise] *Imagine fitting a mixture of ten Gaussians to data in a twenty-dimensional space. Estimate the computational cost of implementing inferences for this model by enumeration of a grid of parameter values.*

> [exercise 摘要] 把「$10^K$ 格点」这条经验法则算成一个具体数字：二十维、十个高斯，参数总共两千多个，于是枚举的代价是 $10^{2000}$ 量级——这不是「慢」，是物理上不可执行。

<span style="color:#1e8449;">**[译注]** 把 Exercise 21.3 算到底，才看得出 (21.9) 为何被判死刑。二十维高斯每簇有 $20$ 个均值、$210$ 个协方差元素（$20\times 21/2$）、$1$ 个权重，共 $231$ 个参数；十个簇 $2310$ 个，减去 $\sum_k \pi_k = 1$ 的约束约 $2309$ 个自由度。按本节「每参数十格」的规矩，格点数是 $10^{2309}$。即便放宽到球状高斯（每簇只有一个方差），也有 $10\times 22 = 220$ 个参数，$10^{220}$ 依旧荒谬。对比物理上限：宇宙年龄 $4.4\times 10^{17}\,\mathrm{s}$ 乘每秒 $10^{18}$ 次求值，总共 $4.4\times 10^{35}$ 次，差 $2273$ 个数量级。**消失测试**：没有这个数量级判断，「完全枚举不可行」只是口号；有了它，第 22 章之后的梯度上升与 EM 才被证明是**必需的**，而不是更优雅的。**落点**：§21.2 (21.9)、Exercise 21.3；对照 6.006 的 asymptotics 语言。若强行把协方差换成样本协方差、只对均值建网格，参数降到 $200$ 个，$10^{200}$ 依然天文；可见**指数爆炸的罪不在维数，而在「逐格求值」这个算法本身**。</span>

---

<!-- ===== p312 ===== -->

## 书内 p300 · 第 22 章 Maximum Likelihood and Clustering（最大似然与聚类）

# 22 Maximum Likelihood and Clustering

与其去枚举所有 hypotheses——其数目可能是指数级的——我们可以**直奔**一个拟合数据拟合得很好的 hypothesis，这样能省下大量时间。这就是 **maximum likelihood method（最大似然方法）** 背后的哲学：它找出使 likelihood $P(\mathrm{Data} \mid \theta, H)$ 最大的那组参数向量 $\theta$ 的取值。

对某些模型而言，最大似然参数可以从数据中**一眼看出**；对更复杂的模型，找最大似然参数可能得靠**迭代算法**。

对任何模型，通常都**用 likelihood 的对数**而不是 likelihood 本身来算更方便，因为 likelihood 是许多数据点概率的连乘，往往变得非常小。**Likelihood 相乘，log likelihood 相加。**

## 22.1 Maximum likelihood for one Gaussian（单个高斯的最大似然）

我们回到高斯来做第一批例子。设有数据 $\{x_n\}_{n=1}^{N}$。log likelihood 是：

```math
\ln P(\{x_n\}_{n=1}^{N} \mid \mu, \sigma) = -N \ln(\sqrt{2\pi}\,\sigma) - \sum_n \frac{(x_n - \mu)^2}{2\sigma^2} .
```

（22.1）

这个 likelihood 可以用数据的**两个**函数来表达：**样本均值（sample mean）**

```math
\bar{x} \equiv \sum_{n=1}^{N} x_n / N ,
```

（22.2）

以及**平方偏差和**

```math
S \equiv \sum_n (x_n - \bar{x})^2 :
```

（22.3）

```math
\ln P(\{x_n\}_{n=1}^{N} \mid \mu, \sigma) = -N \ln(\sqrt{2\pi}\,\sigma) - \left[N(\mu - \bar{x})^2 + S\right] / (2\sigma^2) .
```

（22.4）

因为 likelihood 只通过 $\bar{x}$ 与 $S$ 依赖数据，所以这两个量被称为 **sufficient statistics（充分统计量）**。

<span style="color:#b9770e;">**Example 22.1（例）**</span> 把 log likelihood 对 $\mu$ 求导，并证明：若标准差已知为 $\sigma$，则高斯的**最大似然均值** $\hat{\mu}$ 等于样本均值 $\bar{x}$，对任何 $\sigma$ 值都成立。

**解答**

```math
\frac{\partial}{\partial \mu} \ln P = -\frac{N(\mu - \bar{x})}{\sigma^2}
```

（22.5）

```math
= 0 \quad \text{当 } \mu = \bar{x} .
```

（22.6）◊

† **提取伪影说明**：原书在每个 Example / Solution 结尾排一个 `◊`（菱形）作结束符，本题源 PDF 的文字层把它提取成了数字 `2`（见 (22.6) 之后的孤立 `2`）。正文中一律还原为 `◊`。

---

<!-- ===== p313 ===== -->

## 书内 p301 · 误差棒 · 例 22.2 / 例 22.3

[Figure 22.1：高斯参数 likelihood 的三组视图——(a1)(a2) 曲面图与等高线图；(b) 不同 $\sigma$ 下 $\mu$ 的后验；(c) 不同固定 $\mu$ 下 $\sigma$ 的后验（画成 $\ln\sigma$ 上的密度）]

**Figure 22.1（图注）** 高斯分布各参数的 likelihood 函数。(a1, a2) 分别是 $\log$ likelihood 关于 $\mu$ 与 $\sigma$ 的曲面图与等高线图；该 $N = 5$ 点数据集有均值 $\bar{x} = 1.0$、$S = \sum(x-\bar{x})^2 = 1.0$。(b) 在若干 $\sigma$ 取值下 $\mu$ 的后验概率。(c) 在若干固定 $\mu$ 下 $\sigma$ 的后验概率（画成关于 $\ln \sigma$ 的密度）。

**图 22.1 的坐标读数（原书轴标注）**：(a1) 横轴 $\mu$ 为 $0$ 到 $2$、纵轴 $\sigma$ 为 $0.2$ 到 $1$、竖轴 $0$ 到 $0.06$；(a2) 横轴 $\mu$ 为 $0$ 到 $2$、纵轴 $\sigma$ 为 $0.1$ 到 $1$；(b) 横轴 $\mu$ 为 $0$ 到 $4.5$、纵轴（Posterior）为 $0$ 到 $2$，三条曲线标注 `sigma=0.2` / `sigma=0.4` / `sigma=0.6`；(c) 横轴为 $\sigma$ 的 $0.2$ 到 $2$、纵轴为密度 $0$ 到 $0.09$，三条曲线标注 `mu=1` / `mu=1.25` / `mu=1.5`。**曲线的具体形状（峰位、峰高）不可从文字层复原，此处不臆造。**

如果我们在最大值附近对 log likelihood 做 Taylor 展开，就能给最大似然参数定义**近似的误差棒（error bars）**：我们用一个二次近似，来估计「从最大似然参数点出发可以走多远，likelihood 才会掉到某个标准倍数——例如 $e^{1/2}$ 或 $e^{4/2}$」。在一种特殊情形下——likelihood 恰好是参数的**高斯函数**——这个二次近似是**精确的**。

<span style="color:#b9770e;">**Example 22.2（例）**</span> 求 log likelihood 对 $\mu$ 的二阶导数，并在给定数据与 $\sigma$ 的情况下求出 $\mu$ 的误差棒。

**解答**

```math
\frac{\partial^2}{\partial \mu^2} \ln P = -\frac{N}{\sigma^2} .
```

（22.7）◊

把这个曲率与「一个标准差为 $\sigma_\mu$ 的高斯分布在 $\mu$ 上的对数曲率」——即 $\exp(-\mu^2/(2\sigma_\mu^2))$ 的曲率 $-1/\sigma_\mu^2$——相比较，可以推出 $\mu$ 的误差棒（由 likelihood 函数导出）是

```math
\sigma_\mu = \frac{\sigma}{\sqrt{N}} .
```

（22.8）

这些误差棒有这样的性质：在两个点 $\mu = \bar{x} \pm \sigma_\mu$ 处，likelihood 比它的最大值小了 $e^{1/2}$ 倍。

<span style="color:#b9770e;">**Example 22.3（例）**</span> 已知均值 $\mu$、给定数据 $\{x_n\}_{n=1}^{N}$，求高斯的**最大似然标准差** $\sigma$；再求 log likelihood 对 $\ln\sigma$ 的二阶导数，以及 $\ln\sigma$ 的误差棒。

**解答** likelihood 对 $\sigma$ 的依赖是

```math
\ln P(\{x_n\}_{n=1}^{N} \mid \mu, \sigma) = -N \ln(\sqrt{2\pi}\,\sigma) - \frac{S_{\text{tot}}}{2\sigma^2} ,
```

（22.9）

其中 $S_{\text{tot}} = \sum_n (x_n - \mu)^2$。要找 likelihood 的极大值，我们可以对 $\ln\sigma$ 求导。［当 $u$ 是一个**尺度型**变量时，通常对 $\ln u$ 求导比直接对 $u$ 求导更干净；这里用到 $\mathrm{d}u^n/\mathrm{d}(\ln u) = n u^n$。］

---

<!-- ===== p314 ===== -->

## 书内 p302 · 例 22.3 续 · §22.2 高斯混合的最大似然

```math
\frac{\partial \ln P(\{x_n\}_{n=1}^{N} \mid \mu, \sigma)}{\partial \ln \sigma} = -N + \frac{S_{\text{tot}}}{\sigma^2}
```

（22.10）

这个导数等于零当

```math
\sigma^2 = \frac{S_{\text{tot}}}{N} ,
```

（22.11）

也就是

```math
\sigma = \sqrt{\frac{\sum_{n=1}^{N}(x_n - \mu)^2}{N}} .
```

（22.12）

二阶导数是

```math
\frac{\partial^2 \ln P(\{x_n\}_{n=1}^{N} \mid \mu, \sigma)}{\partial (\ln \sigma)^2} = -\frac{2 S_{\text{tot}}}{\sigma^2} ,
```

（22.13）

而在 $\sigma^2$ 取最大似然值时，它等于 $-2N$。所以 $\ln\sigma$ 的误差棒是

```math
\sigma_{\ln \sigma} = \frac{1}{\sqrt{2N}} .
```

（22.14）◊

<span style="color:#7d3c98;">**Exercise 22.4**</span> [exercise] *Show that the values of $\mu$ and $\ln \sigma$ that jointly maximize the likelihood are: $\{\mu, \sigma\}_{\mathrm{ML}} = \{\bar{x},\ \sigma_N = \sqrt{S/N}\}$, where*

```math
\sigma_N \equiv \sqrt{\frac{\sum_{n=1}^{N}(x_n - \bar{x})^2}{N}} .
```

（22.15）

> [exercise 摘要] 联合最大化时要证两件事：均值仍取 $\bar{x}$（不因 $\sigma$ 变化），而 $\sigma$ 的分母是 $N$ 不是 $N-1$——**最大似然是有偏的**，这正是书内 p306 那句「$\sigma_N$ is a biased estimator」的来源。

## 22.2 Maximum likelihood for a mixture of Gaussians（高斯混合的最大似然）

现在我们来推导一个把高斯混合拟合到一维数据的算法。事实上，这个算法**重要到你应该亲手推一遍**——亲爱的读者，这个算法由你来推。请做完下面这道题。

<span style="color:#7d3c98;">**Exercise 22.5**</span> [exercise] *A random variable $x$ is assumed to have a probability distribution that is a mixture of two Gaussians,*

```math
P(x \mid \mu_1, \mu_2, \sigma) = \left[\sum_{k=1}^{2} p_k \frac{1}{\sqrt{2\pi\sigma^2}}\exp\left(\frac{-(x-\mu_k)^2}{2\sigma^2}\right)\right] ,
```

（22.16）

*where the two Gaussians are given the labels $k = 1$ and $k = 2$; the prior probability of the class label $k$ is $\{p_1 = 1/2,\ p_2 = 1/2\}$; $\{\mu_k\}$ are the means of the two Gaussians; and both have standard deviation $\sigma$. For brevity, we denote these parameters by $\theta \equiv \{\{\mu_k\}, \sigma\}$.*

*A data set consists of $N$ points $\{x_n\}_{n=1}^{N}$ which are assumed to be independent samples from this distribution. Let $k_n$ denote the unknown class label of the $n$th point.*

*Assuming that $\{\mu_k\}$ and $\sigma$ are known, show that the posterior probability of the class label $k_n$ of the $n$th point can be written as*

```math
\begin{aligned}
P(k_n = 1 \mid x_n, \theta) &= \frac{1}{1 + \exp\left[-(w_1 x_n + w_0)\right]} \\
P(k_n = 2 \mid x_n, \theta) &= \frac{1}{1 + \exp\left[+(w_1 x_n + w_0)\right]} ,
\end{aligned}
```

（22.17）

> [exercise 摘要] 等权两高斯下，类标签的后验恰好是 $x_n$ 的 **logistic 函数**，斜率 $w_1 = (\mu_1 - \mu_2)/\sigma^2$、截距 $w_0 = (\mu_2^2 - \mu_1^2)/(2\sigma^2)$。这一步是全书后面「soft K-means 的 responsibilities 就是后验」的**代数源头**——第 20 章凭空写下的 soft-min，在这里被证成 logistic 后验。

---

<!-- ===== p315 ===== -->

## 书内 p303 · 练习 22.5 续 · §22.3 对 soft K-means 的增强

*（承上页，Exercise 22.5 续）* 并给出 $w_1$ 与 $w_0$ 的表达式。

现在假设 means $\{\mu_k\}$ **未知**，我们想从数据 $\{x_n\}_{n=1}^{N}$ 中把它们推断出来（标准差 $\sigma$ 已知）。本题余下部分，我们要推导一个迭代算法，用来找出使 likelihood 最大的 $\{\mu_k\}$：

```math
P(\{x_n\}_{n=1}^{N} \mid \{\mu_k\}, \sigma) = \prod_n P(x_n \mid \{\mu_k\}, \sigma) .
```

（22.18）

设 $L$ 表示 likelihood 的自然对数。证明 log likelihood 对 $\mu_k$ 的导数为

```math
\frac{\partial}{\partial \mu_k} L = \sum_n p_{k \mid n} \frac{(x_n - \mu_k)}{\sigma^2} ,
```

（22.19）

其中 $p_{k\mid n} \equiv P(k_n = k \mid x_n, \theta)$，就是上面 (22.17) 里出现过的那个量。

再证明：**忽略** $\frac{\partial}{\partial \mu_k} P(k_n = k \mid x_n, \theta)$ 这些项之后，二阶导数近似为

```math
\frac{\partial^2}{\partial \mu_k^2} L = -\sum_n p_{k \mid n} \frac{1}{\sigma^2} .
```

（22.20）

由此证明：从初始状态 $\mu_1, \mu_2$ 出发，一步近似的 **Newton–Raphson（牛顿–拉夫森）** 更新会把这些参数更新到 $\mu_1', \mu_2'$，其中

```math
\mu_k' = \frac{\sum_n p_{k \mid n} x_n}{\sum_n p_{k \mid n}} .
```

（22.21）

［最大化 $L(\mu)$ 的 Newton–Raphson 方法把 $\mu$ 更新为 $\mu' = \mu - \left[\frac{\partial L}{\partial \mu} \big/ \frac{\partial^2 L}{\partial \mu^2}\right]$。］

[Figure 22.2 位置：原书在此排一个 32 点的一维数据集（横轴 0 到 6，纵轴无意义），供下面这一小问使用]

**图的数据读数**：原书只在横轴标了 `0 1 2 3 4 5 6`，纵轴无标注；**32 个点的具体坐标在 PDF 文字层中不可复原，故不编造。**

*（Exercise 22.5 续）* 假设 $\sigma = 1$，针对上面所示的数据集，画出 likelihood 作为 $\mu_1$ 与 $\mu_2$ 的函数的等高线草图。该数据集由 **32 个点**构成。描述你草图中的那些峰，并标出它们的宽度。

请注意：你刚刚推导出的这个「最大化 likelihood」的算法，**与 §20.4 的 soft K-means 算法完全相同**。既然现在清楚了「聚类可以看成 mixture-density-modelling（混合密度建模）」，我们就有能力为 K-means 算法推导出一系列**增强版**，用来修掉我们早先指出的那些毛病。

## 22.3 Enhancements to soft K-means（对 soft K-means 的增强）

Algorithm 22.2 展示的 soft K-means 版本，对应的建模假设是：**每个簇是一个球状高斯（spherical Gaussian），各自有自己的宽度**（每簇有自己的 $\beta^{(k)} = 1/\sigma_k^2$）。这个算法会**自行更新**各簇的 lengthscale $\sigma_k$。算法里还引入了簇权重参数 $\pi_1, \pi_2, \ldots, \pi_K$，它们同样自我更新，从而能准确建模那些**权重不等**的簇。该算法在图 22.3 中对两个我们见过的数据集作了演示。第二个例子表明——

<!-- ===== p316 ===== -->

## 书内 p304 · soft K-means version 2 与 version 3

**Assignment step（分配步）** responsibilities 是

```math
r_k^{(n)} = \frac{\pi_k \dfrac{1}{\left(\sqrt{2\pi}\,\sigma_k\right)^{I}} \exp\left(-\dfrac{1}{\sigma_k^2}\, d(m^{(k)}, x^{(n)})\right)}{\sum_{k'} \pi_{k'} \dfrac{1}{\left(\sqrt{2\pi}\,\sigma_{k'}\right)^{I}} \exp\left(-\dfrac{1}{\sigma_{k'}^2}\, d(m^{(k')}, x^{(n)})\right)} ,
```

（22.22）

其中 $I$ 是 $x$ 的**维数**。

† **原文自身的问题**：(22.22) 的分母在原书里也印成了 $\pi_k$，按定义（对 $k'$ 求和、与分子同形）应为 $\pi_{k'}$；本书其他几处求和号下的下标混乱同理。

**Update step（更新步）** 每个簇的参数 $m^{(k)}$、$\pi_k$ 与 $\sigma_k^2$，都被调整到「它所负责的那些数据点」上去。

```math
m^{(k)} = \frac{\sum_n r_k^{(n)} x^{(n)}}{R^{(k)}}
```

（22.23）

```math
\sigma_k^2 = \frac{\sum_n r_k^{(n)} \left(x^{(n)} - m^{(k)}\right)^2}{I\, R^{(k)}}
```

（22.24）

```math
\pi_k = \frac{R^{(k)}}{\sum_k R^{(k)}}
```

（22.25）

其中 $R^{(k)}$ 是 mean $k$ 的总 responsibility：

```math
R^{(k)} = \sum_n r_k^{(n)} .
```

（22.26）

<span style="color:#1a5276;">**Algorithm 22.2 · The soft K-means algorithm, version 2**</span>

[Figure 22.3：soft K-means 版本 2（$K=2$）在两个老数据集上的迭代过程：(a) 图 20.3 的 40 点数据集，快照 $t = 0, 1, 2, 3, 9$；(b) 图 20.5 的「小 n、大 n」数据集，快照 $t = 0, 1, 10, 20, 30, 35$]

**Figure 22.3（图注）** Soft K-means algorithm（$K = 2$），分别施用于 (a) 图 20.3 的 40 点数据集；(b) 图 20.5 的「小 n、大 n」数据集。**各快照里 means 的具体坐标不可从文字层复原，只保留快照时刻。**

若允许簇是**轴对齐**（axis-aligned）的高斯、方差可以各不相同，则把分配规则 (22.22) 与方差更新规则 (22.24) 换成 Algorithm 22.4 中列出的 (22.27) 与 (22.28)：

```math
r_k^{(n)} = \frac{\pi_k \dfrac{1}{\prod_{i=1}^{I}\sqrt{2\pi}\,\sigma_i^{(k)}} \exp\left(-\sum_{i=1}^{I}\frac{\left(m_i^{(k)} - x_i^{(n)}\right)^2}{2\left(\sigma_i^{(k)}\right)^2}\right)}{\sum_{k'}\left(\text{numerator, with } k' \text{ in place of } k\right)} ,
```

（22.27）

```math
\left(\sigma_i^{(k)}\right)^2 = \frac{\sum_n r_k^{(n)} \left(x_i^{(n)} - m_i^{(k)}\right)^2}{R^{(k)}} .
```

（22.28）

<span style="color:#1a5276;">**Algorithm 22.4 · The soft K-means algorithm, version 3**</span>（对应「轴对齐高斯」这一模型）

<span style="color:#1e8449;">**[译注]** 从 (20.7) 走到 (22.22) 这四行，让 soft K-means **不再是启发式**，而是球状高斯混合的 EM 特例，判别标志是分子多出的 $\pi_k$ 与 $(\sqrt{2\pi}\sigma_k)^{-I}$。**消失测试**：删掉 $\pi_k$（强制等权）后 (22.25) 失去意义，图 22.6 的「小 n 大 n」数据上小簇会被大簇整块吞掉——$\pi_k$ 是唯一能表达「这簇本就只占 20% 的点」的量；删掉归一化因子（强制同宽）后 (22.24) 与分配规则脱钩，图 22.5 的两支雪茄必然拟合失败，退化为全局共享 $\beta$ 的第 20 章旧版。**代价方向的对比**：硬分配要枚举的是 $K^{N}$ 种标号，$K=2$、$N=40$ 即 $2^{40}\approx 10^{12}$ 种；EM 每步只算 $N K = 80$ 个 responsibilities，从 $10^{12}$ 降到几十次——这就是「用连续松弛换掉组合爆炸」的具体价钱。**方向感**：归一化因子是 $\sigma_k^{-I}$，$I=10$ 时宽度差两倍即带来 $2^{10}\approx 10^{3}$ 的密度差。**落点**：§22.3、Algorithm 22.2 / 22.4；对照 *PRML* §9.2.2。还有一个方向的价钱要说清：EM 只保证收敛到**局部**极大，$K=4$ 时图 22.7 那种极小簇正是局部极优解之一，所以「便宜」换来的是多峰与初值敏感。</span>

---

<!-- ===== p317 ===== -->

## 书内 p305 · 图 22.5 / 22.6 · §22.4 Maximum likelihood 的致命缺陷

[Figure 22.5：soft K-means version 3 用于「两支雪茄形簇」的数据，$K=2$（对照图 20.6），快照 $t = 0, 10, 20, 30$]

**Figure 22.5（图注）** Soft K-means algorithm（version 3）施用于由两支**雪茄形**簇构成的数据，$K = 2$（可与图 20.6 对照）。

[Figure 22.6：同一算法用于「小 n、大 n」数据集，$K=2$，快照 $t = 0, 10, 20, 26, 32$]

**Figure 22.6（图注）** Soft K-means algorithm（version 3）施用于「小 n、大 n」数据集，$K = 2$。

接着上一页那句：收敛可能要用**很长时间**，但最终算法还是把小簇与大簇都识别出来了。

Soft K-means version 2 是一个**最大似然算法**：它拟合的是「球状高斯」的混合——所谓「球状（spherical）」，意思是高斯在**所有方向上的方差相同**。

> **旁注（原书页边注）** A proof that the algorithm does indeed maximize the likelihood is deferred to section 33.7.（「该算法确实最大化了 likelihood」的证明，推迟到 §33.7。）—— 这是原书的一条边注，正文在此并未给出证明。

这个算法对于图 20.6 里那种雪茄形簇**仍然不行**。如果我们想用**轴对齐、方差可以不等**的高斯来建模这些簇，就把分配规则 (22.22) 与方差更新规则 (22.24) 换成 Algorithm 22.4 里列出的 (22.27) 与 (22.28)。

soft K-means 的这第三个版本，在图 22.5 中对图 20.6 的「两支雪茄」数据集作了演示：跑 **30 次**迭代之后，算法**正确地**定位了两个簇。图 22.6 把同一个算法用于「小 n、大 n」数据集；同样找对了簇的位置。

## 22.4 A fatal flaw of maximum likelihood（最大似然的一个致命缺陷）

最后，图 22.7 敲了一记**警钟**：当我们给第一个玩具数据集拟合 $K = 4$ 个 means 时，有时会发现形成**非常小的簇**，只覆盖一两个数据点。这是 soft K-means 聚类 version 2 与 version 3 的**病态性质**。

[Figure 22.7：soft K-means 用于 40 点数据集，$K=4$，快照 $t = 0, 5, 10, 20$]

**Figure 22.7（图注）** Soft K-means algorithm 施用于一个 40 点的数据集，$K = 4$。注意：**收敛时，在两个数据点之间形成了一个极小的簇。**

<span style="color:#7d3c98;">**Exercise 22.6**</span> [exercise] *Investigate what happens if one mean $m^{(k)}$ sits exactly on top of one data point; show that if the variance $\sigma_k^2$ is sufficiently small, then no return is possible: $\sigma_k^2$ becomes ever smaller.*

> [exercise 摘要] 把「一个 mean 正好压在某个数据点上」当成初始条件，证明 $\sigma_k^2$ 会**单调地趋向 0** 而永不回头——这是下一节「KABOOM」在数学上的最小反例。

---

<!-- ===== p318 ===== -->

## 书内 p306 · KABOOM · MAP · typicality

### KABOOM!（砰！）

Soft K-means **会炸**。把一个簇精确地放在一个数据点上，再让它的方差趋于零——你就能得到**任意大**的 likelihood！最大似然方法可以这样崩掉：它找到一个高度调校的模型，把数据的一部分拟合得完美无缺。这个现象叫做 **overfitting（过拟合）**。

我们对这些「似然巨大」的解不感兴趣，理由是这样：**没错**，这些参数设置后验概率密度确实可以极大，**但这个密度只在一个极小的参数空间体积上大**。所以，与这些 likelihood 尖峰相关联的**probability mass（概率质量）通常极微小**。

结论：最大似然方法**不是**数据建模问题的一个令人满意的通用解——在某些参数设置上，likelihood 可以是**无穷大**。而且即便 likelihood 没有无穷大的尖峰，在**高维**问题里 likelihood 的极大点往往也**不具代表性**。

即便在低维问题里，最大似然解也可能不具代表性。你大概从基础统计里知道：高斯的**最大似然估计量** (22.15)，即 $\sigma_N$，是一个**有偏估计量（biased estimator）**——这个话题我们会在第 24 章展开。

<span style="color:#1e8449;">**[译注]** 「尖峰高但 mass 小」这句话可以算。一维、单点簇：似然贡献 $\sigma_k^{-1}$，$\sigma_k\to 0$ 时发散；但参数空间体积按 $\sigma_k^{+1}$ 收缩，密度的「底面积」只有一个 $\sigma_k$ 宽。两者相乘，$\sigma_k^{-1}\cdot\sigma_k = O(1)$，与 $\sigma_k$ 无关。$I$ 维同理：高度 $\propto \sigma_k^{-I}$、体积 $\propto \sigma_k^{I}$，乘积仍是 $O(1)$。所以 $\sigma_k$ 从 $1$ 压到 $10^{-6}$，likelihood 涨 $10^{6}$ 倍而 posterior mass 一点没涨——**likelihood 与 posterior mass 在这里是两把不同的尺子**。**消失测试**：抽掉「密度要乘体积」这一步，就会把「likelihood 大」误当「解可信」，面对 (22.24) 分母 $R^{(k)}\to 0$ 时只能靠 `min_variance` 这类魔法常数兜住；有了这一步，正确做法就变成书内后面的路：做后验积分而不取极大，或显式加先验。**落点**：§22.4、Exercise 22.6、第 24 / 28 章；对照 *PRML* §9.2.1 的 singularities。更刺眼的一点：$\sigma_k$ 越小，该簇对**其余点**的似然贡献按 $\exp(-d^2/2\sigma_k^2)$ 指数归零，于是它「解释数据」的净贡献几乎为零而 likelihood 仍在涨——这正是 §20.5 那套弹簧能量论证在此失效的地方：能量下界由数据点个数给出，不由参数是否合理给出。</span>

### The maximum a posteriori (MAP) method（最大后验方法）

一个流行的替代方案是不最大化 likelihood，而是最大化参数的**贝叶斯后验概率密度**。然而，把 likelihood 乘上一个先验、再最大化后验，**并不能**让上述问题消失；后验密度往往**同样**有无穷大的尖峰，而后验概率密度的极大点往往也不代表整个后验分布。回想一下我们在第 4 章遇到的 **typicality（典型性）** 概念：在高维情形下，**大部分概率质量落在一个 typical set（典型集）里**，而这个集合的性质与那些「概率密度最大」的点**大不相同**。**极大点是不典型的（maxima are atypical）。**

还有一条不喜欢 maximum a posteriori 的理由：它**依赖于基（basis-dependent）**。如果我们对参数 $\theta$ 做一个非线性换基，换成 $u = f(\theta)$，那么 $\theta$ 的概率密度就变换为

```math
P(u) = P(\theta) \left| \frac{\partial \theta}{\partial u} \right| .
```

（22.29）

密度 $P(u)$ 的极大点**通常不会**与密度 $P(\theta)$ 的极大点重合。（关于这种非线性换基的图示，见下一章。）用一个「换个表示法答案就变」的方法，看来是不可取的。

### Further reading（延伸阅读）

Soft K-means 算法正是自动分类软件包 **AutoClass** 的核心（Hanson et al., 1991b; Hanson et al., 1991a）。

## 22.5 Further exercises（补充习题）

**Exercises where maximum likelihood may be useful（最大似然可能有用的一些习题）**

<span style="color:#7d3c98;">**Exercise 22.7**</span> [exercise] *Make a version of the K-means algorithm that models the data as a mixture of $K$ arbitrary Gaussians, i.e., Gaussians that are not constrained to be axis-aligned.*

> [exercise 摘要] 去掉「轴对齐」约束：协方差变成完整的 $I\times I$ 对称正定矩阵，每簇 $I(I+1)/2$ 个参数，于是更新式里要出现协方差的逆与行列式——这是从 version 3 到「完全 EM」的最后一步。

<span style="color:#1e8449;">**[译注]** (22.29) 的雅可比因子用一个算例就够。取 $P(\theta)=\mathcal{N}(\theta;0,1)$，换基 $u=e^{\theta}$，则 $|\partial\theta/\partial u| = 1/u$，$P(u)\propto u^{-1}e^{-(\ln u)^2/2}$；令对数导数等于零得 $\ln u = -1$，即 $u^{\ast}=e^{-1}\approx 0.368$，而 $\theta^{\ast}=0$ 的像是 $u=1$。**同一分布，MAP 位移 $0.632$**，不是数值误差。更贴本页的例子：高斯的 $\sigma$ 上做 MAP 给 $\sigma^2 = S/N$，改在 $\ln\sigma$ 上做（等价先验 $\propto 1/\sigma$）给 $\sigma^2 = S/(N-1)$——雅可比正好把 $N$ 换成 $N-1$，顺手修掉了 (22.15) 的偏差。**消失测试**：抽掉这条批评，就会把 MAP 当「比 ML 安全」的默认选择，在 $\sigma$、速率、浓度这类尺度参数上直接取 MAP，系统性报出偏小的宽度。**落点**：§22.4 (22.29)、§22.5、第 24 章；对照 Gelman *BDA3* §2.8。这也说明「先验取均匀」在连续参数上是一句**不完整**的话：均匀于 $\sigma$ 与均匀于 $\ln\sigma$ 是两个不同先验，相差一个 $1/\sigma$ 因子，而后者才对应「每个数量级等可能」。定量地：$N = 5$ 时 $S/N$ 与 $S/(N-1)$ 相差 $25\%$，不是小数目。</span>

---

<!-- ===== p319 ===== -->

## 书内 p307 · §22.5 补充习题（Exercise 22.8–22.12）

<span style="color:#7d3c98;">**Exercise 22.8**</span> [exercise] *(a) A photon counter is pointed at a remote star for one minute, in order to infer the brightness, i.e., the rate of photons arriving at the counter per minute, $\lambda$. Assuming the number of photons collected $r$ has a Poisson distribution with mean $\lambda$,*

```math
P(r \mid \lambda) = \frac{\exp(-\lambda)\,\lambda^r}{r!} ,
```

（22.30）

*what is the maximum likelihood estimate for $\lambda$, given $r = 9$? Find error bars on $\ln \lambda$.*

> [exercise 摘要] 泊松计数：$\hat{\lambda}_{\mathrm{ML}} = r = 9$；$\ln\lambda$ 的误差棒由二阶导 $-\lambda$ 给出，即 $\sigma_{\ln\lambda} = 1/\sqrt{9} = 1/3$——**注意它只依赖计数值本身**，这是泊松噪声的内在尺度。

*(b) Same situation, but now we assume that the counter detects not only photons from the star but also 'background' photons. The background rate of photons is known to be $b = 13$ photons per minute. We assume the number of photons collected, $r$, has a Poisson distribution with mean $\lambda + b$. Now, given $r = 9$ detected photons, what is the maximum likelihood estimate for $\lambda$? Comment on this answer, discussing also the Bayesian posterior distribution, and the 'unbiased estimator' of sampling theory, $\hat{\lambda} \equiv r - b$.*

> [exercise 摘要] 本问是全书最锋利的一处「ML 会给出荒谬答案」的例子：$r = 9 \lt b = 13$，ML 给出 $\hat{\lambda}_{\mathrm{ML}} = \max(0,\, r - b)$ 的定义域边界解，而**采样理论的「无偏估计量」直接给出 $\hat\lambda = -4$**，即负的星光强度；贝叶斯后验则把 $\lambda$ 约束在 $\lambda \ge 0$ 上，给出一个集中在 0 附近的分布——三者对比，正是下一节「致命缺陷」的实证。

<span style="color:#7d3c98;">**Exercise 22.9**</span> [exercise] *A bent coin is tossed $N$ times, giving $N_a$ heads and $N_b$ tails. Assume a beta distribution prior for the probability of heads, $p$, for example the uniform distribution. Find the maximum likelihood and maximum a posteriori values of $p$, then find the maximum likelihood and maximum a posteriori values of the logit $a \equiv \ln[p/(1-p)]$. Compare with the predictive distribution, i.e., the probability that the next toss will come up heads.*

> [exercise 摘要] 同一个实验、同一个均匀先验，**换一个参数化就换一个点估计**：在 $p$ 上 MAP 与 ML 都等于 $N_a/N$；但在 logit $a = \ln[p/(1-p)]$ 上，密度多出雅可比因子 $\mathrm{d}p/\mathrm{d}a = p(1-p)$，于是后验变成 $\propto p^{N_a+1}(1-p)^{N_b+1}$，MAP 落在 $p = (N_a+1)/(N+2)$——**这就是 (22.29) 基依赖在离散情形的最短演示**：$p$ 上的 MAP 与 $a$ 上的 MAP 不是同一个分布的两个坐标，而是两个不同的问题。附带一个漂亮的巧合：预测分布（下一次抛掷出正面的概率）$\mathbb{E}[p] = (N_a+1)/(N+2)$ 恰好等于 $a$ 上 MAP 所对应的 $p$，这是 Beta 共轭性加均匀先验的直接后果。

<span style="color:#7d3c98;">**Exercise 22.10**</span> [exercise] *Two men looked through prison bars; one saw stars, the other tried to infer where the window frame was. From the other side of a room, you look through a window and see stars at locations $\{(x_n, y_n)\}$. You can't see the window edges because it is totally dark apart from the stars. Assuming the window is rectangular and that the visible stars' locations are independently randomly distributed, what are the inferred values of $(x_{\min}, y_{\min}, x_{\max}, y_{\max})$, according to maximum likelihood? Sketch the likelihood as a function of $x_{\max}$, for fixed $x_{\min}$, $y_{\min}$, and $y_{\max}$.*

> [exercise 摘要] 矩形窗、均匀分布的星点：ML 给出的窗框**恰好贴住最外侧的星**，即 $x_{\min}^{\mathrm{ML}} = \min_n x_n$ 等四个极值。这个答案没有不确定性可言，而 likelihood 作为 $x_{\max}$ 的函数在 $x_{\max} = \max_n x_n$ 处**是一个平台 + 一个阶跃**（只要再往右扩，likelihood 按 $1/(\text{面积})$ 单调下降；一旦缩到最外星点的左边，likelihood 立刻掉到 0）——「ML 解落在可行域的边界上」的教科书例子，与 (22.12) 的 $\sigma$ 估计、Exercise 22.8(b) 的 $\lambda$ 估计同型。

[Figure 22.2 号位之外的第二处小图：原书在本题旁排一个矩形窗口与六个星点的示意图，标注 $(x_{\min}, y_{\min})$ 与 $(x_{\max}, y_{\max})$]

**图说明**：原书用一个方框代表窗、六个 `⋆` 代表星点，只标出窗框的两个对角坐标。**星点的具体坐标文字层未保留，不可复原。**

<span style="color:#7d3c98;">**Exercise 22.11**</span> [exercise] *A sailor infers his location $(x, y)$ by measuring the bearings $\tilde{\theta}_n$ of three buoys whose locations $(x_n, y_n)$ are given on his chart. Let the true bearings of the buoys be $\theta_n$. Assuming that his measurement $\tilde{\theta}_n$ of each bearing is subject to Gaussian noise of small standard deviation $\sigma$, what is his inferred location, by maximum likelihood? The sailor's rule of thumb says that the boat's position can be taken to be the centre of the cocked hat, the triangle produced by the intersection of the three measured bearings (figure 22.8). Can you persuade him that the maximum likelihood answer is better?*

> [exercise 摘要] 三条方位线的「三角交会」（cocked hat）中心是一个**几何平均式**的启发式，而 ML 解是让三条线的**垂距平方和**最小、并按各方位线到船的距离**加权**（近处的线权重更大）。两者的差在小 $\sigma$ 下是 $O(\sigma^2)$ 量级的高阶项，但在**三线接近共点**的退化情形下，cocked hat 的面积趋零而位置变得极不稳定，此时 ML 的加权最小二乘仍然稳定——这是「用对模型」而非「用更聪明的几何作图」的胜利。

[Figure 22.8：在航图上画三条略微不自洽的方位线，交出一个三角形——即所谓 cocked hat（三角交会）]

**Figure 22.8（图注）** 在航图上画三条略微不自洽的方位线，这种标准画法产生的三角形称为 cocked hat。**三条线的具体角度与三角形顶点坐标文字层未保留，不可复原。**

<span style="color:#7d3c98;">**Exercise 22.12**</span> [exercise] *Maximum likelihood fitting of an exponential-family model. Assume that a variable $x$ comes from a probability distribution of the form*

```math
P(x \mid w) = \frac{1}{Z(w)} \exp\left(\sum_k w_k f_k(x)\right) ,
```

（22.31）

> [exercise 摘要] 指数族（exponential family）的规范形式：$Z(w)$ 是配分函数，$\{f_k\}$ 是给定的充分统计特征。下一问要证的核心结论是「拟合模型的函数均值 = 数据的函数均值」——这一步把「最大似然」翻译成**矩匹配（moment matching）**，也让后面的 maxent 与 ML 的等价性成立。

---

<!-- ===== p320 ===== -->

## 书内 p308 · $10^{K}$ 之后：矩匹配、maxent 与 MacKay 的立场

*（承上页，Exercise 22.12 续）* 其中函数 $f_k(x)$ 是给定的，参数 $w = \{w_k\}$ 未知。现给出一个由 $N$ 个点组成的数据集 $\{x^{(n)}\}$。

证明：对 log likelihood 求导可得，最大似然参数 $w_{\mathrm{ML}}$ 满足

```math
\sum_{x} P(x \mid w_{\mathrm{ML}})\, f_k(x) = \frac{1}{N} \sum_n f_k(x^{(n)}) ,
```

（22.32）

其中左边的求和遍及所有 $x$，右边的求和遍及数据点。这个结果的简记形式是：**在拟合出的模型下，每个函数的平均值必须等于数据中该函数的平均值**：

```math
\langle f_k \rangle_{P(x \mid w_{\mathrm{ML}})} = \langle f_k \rangle_{\mathrm{Data}} .
```

（22.33）◊

<span style="color:#7d3c98;">**Exercise 22.13**</span> [exercise] *'Maximum entropy' fitting of models to constraints. When confronted by a probability distribution $P(x)$ about which only a few facts are known, the maximum entropy principle (maxent) offers a rule for choosing a distribution that satisfies those constraints. According to maxent, you should select the $P(x)$ that maximizes the entropy*

```math
H = \sum_x P(x) \log \frac{1}{P(x)} ,
```

（22.34）

*subject to the constraints. Assuming the constraints assert that the averages of certain functions $f_k(x)$ are known, i.e.,*

```math
\langle f_k \rangle_{P(x)} = F_k ,
```

（22.35）

*show, by introducing Lagrange multipliers (one for each constraint, including normalization), that the maximum-entropy distribution has the form*

```math
P(x)_{\text{Maxent}} = \frac{1}{Z} \exp\left(\sum_k w_k f_k(x)\right) ,
```

（22.36）

*where the parameters $Z$ and $\{w_k\}$ are set such that the constraints (22.35) are satisfied.*

> [exercise 摘要] 拉格朗日乘子把「约束 + 熵最大化」化成 (22.36) 的指数族；于是 **maxent 与上一题的最大似然拟合给出完全相同的结果**——同一个分布，两条完全不同的推导路线（一条从「不偏」出发，一条从「拟合数据」出发）。

*And hence the maximum entropy method gives identical results to maximum likelihood fitting of an exponential-family model (previous exercise).*

最大熵方法有时被推荐为在贝叶斯建模中**指定先验分布**的一种方法。尽管 maxent 的产物有时有趣、发人思考，**我并不主张**把 maxent 当作指定先验的进路。

最大熵有时也被提议用来**求解推断问题**——例如「已知这颗不均匀六面骰子的平均点数是 2.5，它的概率分布 $(p_1, p_2, p_3, p_4, p_5, p_6)$ 是什么？」我认为这样用最大熵是个坏主意：**它会给出愚蠢的答案**。求解推断问题的正确方式，是使用 Bayes' theorem。

<span style="color:#1e8449;">**[译注]** 反对 maxent 凭一个反例就站得住，反例正是本页那颗骰子。设已知均值 $m$，maxent 解是 $p_i \propto e^{wi}$，由 $\sum i\,p_i = m$ 定 $w$。取 $m = 3.5$ 得 $w = 0$（公平骰，正常）；取 $m = 1.0001$ 时它仍给出 $p_6 \gt 0$，而任何见过这颗骰子的人都知道 $p_6 = 0$——**指数族的支撑集被撑满，是形式带来的，不是数据带来的**。症结在于约束只有「一阶矩 $= m$」，而 $p=(0.5,0.5,0,0,0,0)$（均值 $1.5$）这类分布根本不在约束集里，maxent 因此无法表达「根本不存在 3 到 6 面」这层知识。**消失测试**：抽掉「约束集由人选定」这一层，就会把 maxent 当成客观的先验生成器，藏起「我选了哪些 $f_k$」这个真正的建模决定——换一组 $f_k$ 就换一个答案，而 maxent 的表述把它伪装成「不偏」。**落点**：§22.5、Exercise 22.13、本页 (22.33) 的矩匹配；对照 Jaynes 1957、Cover & Thomas 第 12 章。真正的解法是 Bayes：把「可能根本不存在 3 到 6 面」写进先验，让后验自己给出 $p_6 = 0$，而不是靠挑约束去猜一个点估计。</span>

---

## 附：本块术语表（完整版，按书内页序）

| English term | 中文（首现处给出的短注） | 首现书内页 |
|---|---|---|
| stiffness $\beta$ | 刚性参数 | p289 |
| responsibility $r_k^{(n)}$ | 责任度 | p289 |
| soft-min | 软最小（对距离取 min 的光滑替代） | p289 |
| lengthscale $\sigma = 1/\sqrt{\beta}$ | 长度尺度 | p289 |
| mixture-density modelling | 混合密度建模 | p290 |
| vector quantization | 矢量量化 | p290 |
| Lyapunov function | 李雅普诺夫函数（单调下降 + 有下界 ⇒ 收敛） | p291 |
| bifurcation / pitchfork bifurcation | 分岔 / 叉式分岔 | p291 |
| rectified Gaussian | 整流高斯（半高斯归一化） | p292 |
| complete enumeration | 完全枚举 | p293 |
| noisy-or | 噪声或（任一原因触发即为 1） | p294 |
| explaining away | 解释消除 | p295 |
| marginalize | 边缘化 | p295 |
| sufficient statistics $\bar{x}, S$ | 充分统计量 | p300 |
| error bars（quadratic approximation） | 误差棒（二次近似） | p301 |
| Newton–Raphson | 牛顿–拉夫森迭代 | p303 |
| spherical / axis-aligned Gaussian | 球状 / 轴对齐高斯 | p305 / p304 |
| marginal likelihood ≡ evidence | 边缘似然 ≡ 证据 | p298 |
| overfitting | 过拟合 | p306 |
| maximum a posteriori (MAP) | 最大后验 | p306 |
| typicality / typical set | 典型性 / 典型集 | p306 |
| exponential family | 指数族 | p307 |
| maxent（maximum entropy） | 最大熵 | p308 |
| cocked hat | 三角交会（三条方位线围出的小三角形） | p307 |

## 附：可复算验证（凡属重建或换算的数字，逐条给复算方式）

1. **(21.4)(21.5) 的后验与归一化**：四数 $0.001{\times}0.999{\times}0.999 = 0.000998$、$0.99001{\times}0.001{\times}0.999 = 0.000989$、$0.01099{\times}0.999{\times}0.001 = 1.0979\times10^{-5}$、$0.9901099\times0.001\times0.001 = 9.9\times10^{-7}$，和 $= 0.0019980\approx 0.002$；逐项除以该和得 $0.4993/0.4947/0.0055/0.0005$，与 $b$ 边缘化后 $0.505/0.495$ 自洽。
2. **$P(e=1\mid a=1)=0.0060$**：$0.0055+0.0005 = 0.0060$；$0.0055/0.0060 = 0.917$、$0.0005/0.0060 = 0.083$，与 (21.7) 的 $0.92/0.08$ 一致（差异在四位有效数字的舍入）。
3. **$\sqrt{2/\pi}$**：$2/\sqrt{2\pi} = \sqrt{2/\pi} = 0.79788\ldots$，即 (20.23) 的 $0.798$；亦可由 $\int_0^\infty x\,e^{-x^2/2}\mathrm{d}x = 1$ 与前因子 $1/\sqrt{2\pi}$ 复算。
4. **分岔阈值与 (20.22) 的数值**：取 $\beta = 1$、$\sigma_1 = 2$ 代入 (20.22)，$\sigma_1^2\beta = 4$，$m = \pm\sqrt{4-1}/4 = \pm 0.4330$；取 $\sigma_1 = 1$ 得 $m = 0$（恰在阈值 (20.17) 上）；取 $\sigma_1 = 1.1$ 得 $m = \pm\sqrt{0.21}/1.21 = \pm 0.379$——**注意 $m$ 在阈值附近按 $\sqrt{\sigma_1^2\beta - 1}$ 开方增长，这正是 pitchfork 的标志性指数 $1/2$。**
5. **Exercise 22.5 的 logistic 参数**：把 (22.16) 的两项相除，$r_1/r_2 = \exp\left(-(x-\mu_1)^2/2\sigma^2 + (x-\mu_2)^2/2\sigma^2\right)$，展开得 $w_1 = (\mu_1-\mu_2)/\sigma^2$、$w_0 = (\mu_2^2-\mu_1^2)/(2\sigma^2)$；验证：令 $\mu_1 = 1, \mu_2 = -1, \sigma = 1$，则 $w_1 = 2$、$w_0 = 0$，$P(k_n=1\mid x_n) = 1/(1+e^{-2x_n})$，在 $x_n = 0$ 处恰为 $1/2$。
6. **Exercise 21.3 的 $10^{K}$**：$10\times(1+20+210) - 1 = 2309$ 个自由参数，每个 10 个格点 ⇒ $10^{2309}$；与「宇宙年龄 $4.4\times10^{17}\,\mathrm{s}$ × $10^{18}$ 次/秒 $= 4.4\times10^{35}$ 次」比较，差 $2309-35.6 \approx 2273$ 个数量级。
7. **MAP 的基依赖算例**：$P(\theta)=\mathcal{N}(\theta;0,1)$、$u=e^{\theta}$，则 $P(u)\propto u^{-1}e^{-(\ln u)^2/2}$，众数 $u^\ast = e^{-1} = 0.3679$，而 $\theta^\ast = 0$ 的像是 $1$；位移 $0.632$。
8. **$\sigma_N$ 的有偏性**：$E[\sigma_N^2] = \frac{N-1}{N}\sigma^2$，故 $E[\sigma_N]\approx\sigma\left(1 - \frac{1}{4N}\right)$；$N = 5$ 时低估约 $5\%$，与 (22.15) 分母取 $N$ 而非 $N-1$ 一一对应。

## 附：原文自身的问题（本块共 5 处）

1. **p291**：Exercise 20.3 解答里第二个初始化印成 $m^{(1)} = (-m, 0)$，应为 $m^{(2)}$（已标 `†`）。
2. **p304**：(22.22) 分母求和号下印成 $\pi_k$，按定义应为 $\pi_{k'}$（已标 `†`）。
3. **p291–292 的因子 $2$ 不一致**：(20.7) 的指数是 $-\beta\, d(m^{(k)}, x^{(n)})$（$d$ 为平方欧氏距离），而 (20.10) 的指数是 $-\beta(x_1-m)^2/2$，两者差一个 $1/2$。这不是笔误而是**两处定义并存**：§20.2 走的是「能量 = $\beta d$」，§20.5 走的是「高斯密度 $\sigma = 1/\sqrt{\beta}$」。求临界值时务必认准自己在用哪一套——用 (20.10) 那套得 $\sigma_1^2\beta = 1$，用 (20.7) 那套会得 $\sigma_1^2\beta = 2$。
4. **全书的 `◊` 被文字层提取成 `2`**：本块内 (22.6)(22.7)(22.14)(22.33) 之后都残留一个孤立 `2`，正文已还原为 `◊`。
5. **图 22.2 编号缺失**：书内 p303 那道 Exercise 22.5 用到的「32 点数据集」小图在原书里没有编号（图 22.2 这一编号在正文中从未被引用），本块按 `[Figure 22.2 位置]` 标注，并注明其点的坐标不可复原。

## 附：不可复原内容的明示清单（避免读者以为漏译）

- 图 20.10 / 20.11 的**曲线形状与拐点**（只保留原书轴标注范围）。
- 图 21.2 / 21.4 / 21.6 / 21.7 的**每格曲线与线宽**（只保留网格维数与 $e^{-8}$ 截断规则）。
- 图 21.3、22.2 位置的**散点坐标**（纵轴按原书「无意义」）。
- 图 21.1 的**节点排布与弧线落点**（已按 (21.1) 的因子分解复原依赖关系）。
- 图 22.1、22.3、22.5、22.6、22.7、22.8 的**曲线与快照坐标**（只保留快照时刻与轴范围）。
- Exercise 22.10 窗框示意图的**星点坐标**。
