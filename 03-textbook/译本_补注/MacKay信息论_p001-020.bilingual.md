# MacKay《Information Theory, Inference, and Learning Algorithms》：封面、目录、Preface 与第 1 章上半

> <span style="color:#7f8c8d;">源书：David J.C. MacKay, *Information Theory, Inference, and Learning Algorithms* (Cambridge UP, 2003)，本块对应原书 p.i–p.viii（前置页）与 p.1–p.8（第 1 章 §1.1–§1.3 开头）｜源文件 `Cover信息论_p001-020.pdf`（20 页）｜行内双语，术语首现 `English（中文）`、后文只留 English</span>

> <span style="color:#7f8c8d;">**命名说明**：源文件所在目录名与文件名均为 `Cover信息论`，但经原文核对，本 PDF 的实际内容为 MacKay 的 *Information Theory, Inference, and Learning Algorithms*（Version 7.2, fourth printing, 2005），并非 Cover & Thomas 的 *Elements of Information Theory*。译文一律以实际原文为准；文件名沿用上游切块命名，未擅自更改。</span>

<!-- ===== p001 ===== -->

> <span style="color:#7f8c8d;">原书 p.i｜封面标题页</span>

# Information Theory, Inference, and Learning Algorithms（信息论、推断与学习算法）

David J.C. MacKay

<!-- ===== p002 ===== -->

> <span style="color:#7f8c8d;">原书 p.ii｜标题页与版本信息</span>

## Information Theory, Inference, and Learning Algorithms（信息论、推断与学习算法）

David J.C. MacKay

mackay@mrao.cam.ac.uk

$\copyright$ 1995, 1996, 1997, 1998, 1999, 2000, 2001, 2002, 2003, 2004, 2005

$\copyright$ Cambridge University Press 2003

Version 7.2 (fourth printing) March 28, 2005

请通过以下网址向本书反馈意见：

http://www.inference.phy.cam.ac.uk/mackay/itila/

本书的 Version 6.0 由 C.U.P.（剑桥大学出版社）于 2003 年 9 月出版。它将继续在上述网址上以 postscript、djvu 和 pdf 格式供在线阅读。

在第二次印刷（version 6.6）中，纠正了若干排印错误，书籍设计略有改动，以调整节编号的位置。

在第三次印刷（version 7.0）中，纠正了若干排印错误，并且第 8 章更名为 `Dependent random variables（相依随机变量）`（原来叫 `Correlated（相关）`）。

在第四次印刷（version 7.2）中，纠正了若干排印错误。

（本页由 C.U.P. 用他们自己的第 ii 页替换。）

<!-- ===== p003 ===== -->

> <span style="color:#7f8c8d;">原书 p.iii｜Contents（目录）第一部分：Preface 至第 27 章</span>

## Contents（目录）

Preface（前言）…… v

1 Introduction to Information Theory（信息论导论）…… 3

2 Probability, Entropy, and Inference（概率、熵与推断）…… 22

3 More about Inference（再谈推断）…… 48

**I Data Compression（第一部分：数据压缩）**…… 65

4 The Source Coding Theorem（信源编码定理）…… 67

5 Symbol Codes（符号码）…… 91

6 Stream Codes（流码）…… 110

7 Codes for Integers（整数编码）…… 132

**II Noisy-Channel Coding（第二部分：带噪信道编码）**…… 137

8 Dependent Random Variables（相依随机变量）…… 138

9 Communication over a Noisy Channel（带噪信道上的通信）…… 146

10 The Noisy-Channel Coding Theorem（带噪信道编码定理）…… 162

11 Error-Correcting Codes and Real Channels（纠错码与真实信道）…… 177

**III Further Topics in Information Theory（第三部分：信息论的进一步专题）**…… 191

12 Hash Codes: Codes for Efficient Information Retrieval（哈希码：用于高效信息检索的码）…… 193

13 Binary Codes（二进制码）…… 206

14 Very Good Linear Codes Exist（极好的线性码是存在的）…… 229

15 Further Exercises on Information Theory（信息论进阶习题）…… 233

16 Message Passing（消息传递）…… 241

17 Communication over Constrained Noiseless Channels（受约束无噪信道上的通信）…… 248

18 Crosswords and Codebreaking（填字游戏与密码破译）…… 260

19 Why have Sex? Information Acquisition and Evolution（为什么要性？信息的获取与演化）…… 269

**IV Probabilities and Inference（第四部分：概率与推断）**…… 281

20 An Example Inference Task: Clustering（一个推断任务实例：聚类）…… 284

21 Exact Inference by Complete Enumeration（用完全枚举做精确推断）…… 293

22 Maximum Likelihood and Clustering（最大似然与聚类）…… 300

23 Useful Probability Distributions（有用的概率分布）…… 311

24 Exact Marginalization（精确边缘化）…… 319

25 Exact Marginalization in Trellises（网格图上的精确边缘化）…… 324

26 Exact Marginalization in Graphs（图上的精确边缘化）…… 334

27 Laplace's Method（Laplace 方法）…… 341

<!-- ===== p004 ===== -->

> <span style="color:#7f8c8d;">原书 p.iv｜Contents（目录）第二部分：第 28 章至索引</span>

28 Model Comparison and Occam's Razor（模型比较与 Occam 剃刀）…… 343

29 Monte Carlo Methods（Monte Carlo 方法）…… 357

30 Efficient Monte Carlo Methods（高效的 Monte Carlo 方法）…… 387

31 Ising Models（Ising 模型）…… 400

32 Exact Monte Carlo Sampling（精确 Monte Carlo 采样）…… 413

33 Variational Methods（变分方法）…… 422

34 Independent Component Analysis and Latent Variable Modelling（独立成分分析与潜变量建模）…… 437

35 Random Inference Topics（随机推断专题）…… 445

36 Decision Theory（决策论）…… 451

37 Bayesian Inference and Sampling Theory（Bayesian 推断与抽样理论）…… 457

**V Neural networks（第五部分：神经网络）**…… 467

38 Introduction to Neural Networks（神经网络导论）…… 468

39 The Single Neuron as a Classifier（单个神经元作为分类器）…… 471

40 Capacity of a Single Neuron（单个神经元的容量）…… 483

41 Learning as Inference（把学习看作推断）…… 492

42 Hopfield Networks（Hopfield 网络）…… 505

43 Boltzmann Machines（Boltzmann 机）…… 522

44 Supervised Learning in Multilayer Networks（多层网络中的监督学习）…… 527

45 Gaussian Processes（Gaussian 过程）…… 535

46 Deconvolution（反卷积）…… 549

**VI Sparse Graph Codes（第六部分：稀疏图码）**…… 555

47 Low-Density Parity-Check Codes（低密度奇偶校验码）…… 557

48 Convolutional Codes and Turbo Codes（卷积码与 Turbo 码）…… 574

49 Repeat-Accumulate Codes（重复累积码）…… 582

50 Digital Fountain Codes（数字喷泉码）…… 589

**VII Appendices（第七部分：附录）**…… 597

A Notation（记号）…… 598

B Some Physics（若干物理）…… 601

C Some Mathematics（若干数学）…… 605

Bibliography（参考文献）…… 613

Index（索引）…… 620

<!-- ===== p005 ===== -->

> <span style="color:#7f8c8d;">原书 p.v｜Preface（前言）</span>

## Preface（前言）

本书面向工程、科学、数学与计算学科的高年级本科生与研究生。它要求读者熟悉微积分、概率论与线性代数，程度相当于理科与工科学生在一、二年级所学的数学课。

常规的信息论课程不仅讲 Shannon 那些优美的理论思想，也讲通信问题的实用解法。本书走得更远，把 Bayesian data modelling（Bayesian 数据建模）、Monte Carlo methods（Monte Carlo 方法）、variational methods（变分方法）、clustering algorithms（聚类算法）和 neural networks（神经网络）都引进来。

为什么要统一 information theory（信息论）与 machine learning（机器学习）？因为它们是一枚硬币的两面。在 1960 年代，信息论学家、计算机科学家与神经科学家同处一个领域——cybernetics（控制论）——研究的是共同的问题。信息论与机器学习至今仍然属于同一体。大脑是终极的压缩与通信系统。而且，数据压缩与纠错码这两方面最先进的算法，用的工具与机器学习是同一批。

### How to use this book（如何使用本书）

各章之间的基本依赖关系画在下一页的图中。从一个章节指向另一章节的箭头，表示后一章需要前一章的某些内容。

在本书第 I、II、IV、V 部分之内，关于进阶或选学主题的章节放在靠后的位置。第 III 部分的所有章节在第一遍阅读时都可以跳过，或许只有第 16 章（Message Passing，消息传递）例外。

同一套办法有时也用在章内：各章最后的若干节往往处理进阶主题，第一遍阅读时可以略过。例如在关键的两章——第 4 章（The Source Coding Theorem，信源编码定理）与第 10 章（The Noisy-Channel Coding Theorem，带噪信道编码定理）——首次阅读的读者应当分别在 §4.5 与 §10.4 处绕行。

p.vii–x 页给出了使用本书的几种方式。首先我给出在剑桥所教课程 `Information theory, pattern recognition, and neural networks`（信息论、模式识别与神经网络）的路线图。本书也打算作为传统信息论课程的教科书。第二个路线图给出信息论入门课程所需章节，第三个针对一门以理解最先进纠错码为目标的课程，第四个路线图说明如何在传统的机器学习课程中使用本书正文。

<span style="color:#7f8c8d;">v</span>

<!-- ===== p006 ===== -->

> <span style="color:#7f8c8d;">原书 p.vi｜章节依赖图（Dependencies）</span>

### Dependencies（依赖关系）

[Figure：全书章节依赖图。图把 7 个 Part（I Data Compression、II Noisy-Channel Coding、III Further Topics in Information Theory、IV Probabilities and Inference、V Neural networks、VI Sparse Graph Codes，以及未列入本图的 VII Appendices）与第 1–50 章各画成一个带编号的方框，用竖直线与缩进排出层级：一个从某章引出的箭头指向另一章，表示后者需要前者的内容。它演示的是「读某章之前必须先读哪些章」——例如第 9、10 章依赖第 2、8 章，第 40、41 章依赖第 2、3 章。本页是这张图的基准版本，没有加粗标出任何课程路线；随后四页（p.vii–x）是同一张图，用加粗方框分别标出四门课程各自包含的章节。]

> <span style="color:#7f8c8d;">**降级说明**：上段对图意的描述取自正文（「An arrow from one chapter to another indicates that the second chapter requires some of the first」）与图的文本层结构；图中**具体箭头的连线走向**在 PDF 文本层不可抽取，本译稿未逐一罗列章间依赖边，以免编造。方框加粗与否属图形属性，同样不在文本层。</span>

<!-- ===== p007 ===== -->

> <span style="color:#7f8c8d;">原书 p.vii｜路线图一：作者在剑桥所教课程</span>

#### My Cambridge Course on, Information Theory, Pattern Recognition, and Neural Networks（我在剑桥的课程：信息论、模式识别与神经网络）

[Figure：与 p.vi 同一张章节依赖图，本页在图的左下角加了一个注释框「My Cambridge Course on, Information Theory, Pattern Recognition, and Neural Networks」，并用加粗方框标出这门课覆盖的章节。它演示的是：一门同时讲信息论与机器学习的课，可以只沿依赖图上的某一条子路径选章——正文 p.v 已说明这类路线图共有四个。]

> <span style="color:#7f8c8d;">**降级说明**：本页用加粗标出的章节集合属图形属性，文本层不可抽取，故未逐一列出。</span>

<!-- ===== p008 ===== -->

> <span style="color:#7f8c8d;">原书 p.viii｜路线图二：信息论短期课程</span>

#### Short Course on Information Theory（信息论短期课程）

[Figure：与 p.vi 同一张章节依赖图，本页的注释框标为「Short Course on Information Theory」，并用加粗方框标出这门短期课程包含的章节。它演示的是同一张依赖图的第二种用法——把课程压缩成一学期的入门信息论课。]

> <span style="color:#7f8c8d;">**降级说明**：本页加粗标出的章节集合属图形属性，文本层不可抽取，故未逐一列出。</span>

<!-- ===== p009 ===== -->

> <span style="color:#7f8c8d;">原书 p.ix｜路线图三：信息论与编码进阶课程</span>

#### Advanced Course on Information Theory and Coding（信息论与编码进阶课程）

[Figure：与 p.vi 同一张章节依赖图，本页的注释框标为「Advanced Course on Information Theory and Coding」，并用加粗方框标出这门进阶课程包含的章节。它演示的是第三种用法——正文 p.v 说这门课的目标是理解最先进的纠错码（state-of-the-art error-correcting codes）。]

> <span style="color:#7f8c8d;">**降级说明**：本页加粗标出的章节集合属图形属性，文本层不可抽取，故未逐一列出。</span>

<!-- ===== p010 ===== -->

> <span style="color:#7f8c8d;">原书 p.x｜路线图四：Bayesian 推断与机器学习课程</span>

#### A Course on Bayesian Inference and Machine Learning（Bayesian 推断与机器学习课程）

[Figure：与 p.vi 同一张章节依赖图，本页的注释框标为「A Course on Bayesian Inference and Machine Learning」，并用加粗方框标出这门课程包含的章节。它演示的是第四种用法——把本书当作传统机器学习课程的教科书。]

> <span style="color:#7f8c8d;">**降级说明**：本页加粗标出的章节集合属图形属性，文本层不可抽取，故未逐一列出。</span>

<!-- ===== p011 ===== -->

> <span style="color:#7f8c8d;">原书 p.xi｜关于习题、网络资源、本版说明</span>

### About the exercises（关于习题）

你只有靠自己去创造一门学科，才能真正理解它。习题在本书中扮演着本质性的角色。作为指引，每道习题都带一个 1 到 5 的等级（rating），用来标示其难度，这类似于 Knuth（1968）所用的评级。

此外，特别推荐做的习题旁边标有一只鼓励的注边小老鼠（marginal encouraging rat）。有些需要使用计算机的习题标有一个 C。

许多习题都给出了解答。请明智地使用它们。凡是给出了解答的地方，难度等级旁边会附上解答所在的页码。

其他许多习题的解答将提供给采用本书教学的教师；请发邮件到 solutions@cambridge.org。

#### Summary of codes for exercises（习题标记代码汇总）

| 标记 | 含义 |
|---|---|
| 注边小老鼠 | Especially recommended（特别推荐） |
| C | Recommended（推荐） |
| [p. 42] | Parts require a computer（部分内容需要计算机） |
| [1 ] | Solution provided on page 42（解答见第 42 页） |
| [2 ] | Simple (one minute)（简单，一分钟） |
| [3 ] | Medium (quarter hour)（中等，一刻钟） |
| [4 ] | Moderately hard（较难） |
| [5 ] | Hard（难） |
| — | Research project（研究课题） |

### Internet resources（网络资源）

网站

http://www.inference.phy.cam.ac.uk/mackay/itila

提供若干资源：

1. **Software（软件）**。我在课堂上使用的教学软件、交互式软件和研究软件，用 perl、octave、tcl、C 和 gnuplot 写成，还有一些动画。

2. **Corrections to the book（本书勘误）**。提前感谢你把这些错误发给我！

3. **This book（本书本身）**。本书以 postscript、pdf 和 djvu 格式提供，供在线阅读。适用的版权限制与纸质书相同。

### About this edition（关于本版）

这是第一版的第四次印刷。在第二次印刷中，书籍设计略有改动。页码基本保持不变，只有第 1、6、28 章有些段落、图和公式挪了位置，所有公式、节与习题的编号都没有变。在第三次印刷中，第 8 章更名为 `Dependent Random Variables（相依随机变量）`，原来叫 `Correlated（相关）`，那个名字不够严谨。

<!-- ===== p012 ===== -->

> <span style="color:#7f8c8d;">原书 p.xii｜Acknowledgments 与 Dedication</span>

### Acknowledgments（致谢）

我非常感激在本书孕育期间支持过我的各个机构：Royal Society（皇家学会）与 Darwin College（达尔文学院）在最初几年给了我一笔极好的 research fellowship（研究奖学金）；University of Cambridge（剑桥大学）；University of California in San Francisco（加州大学旧金山分校）的 Keck Centre，我在那里度过了一个高产的 sabbatical（学术休假）；以及 Gatsby Charitable Foundation，它的支持给了我自由，让我从写书变成的那座 Escher 阶梯里跳出来。

我的工作依赖于自由软件作者的慷慨。本书是我用 $\mathrm{\LaTeX}\,2_{\varepsilon}$ 写的。为 Donald Knuth 和 Leslie Lamport 欢呼三声！我们的计算机运行 GNU/Linux 操作系统。我每天使用 emacs、perl 和 gnuplot。谢谢你 Richard Stallman，谢谢你 Linus Torvalds，谢谢大家。

许多读者对本书给出了反馈，人数多得无法在此一一列举，我向他们全体致以诚挚的谢意。我要特别感谢剑桥大学过去九年间听我讲信息论与机器学习课程的全体学生和同事。

Inference research group（推断研究组）的成员给予了我巨大的支持，感谢他们过去十年间的慷慨与耐心：Mark Gibbs、Michelle Povinelli、Simon Wilson、Coryn Bailer-Jones、Matthew Davey、Katriona Macphee、James Miskin、David Ward、Edward Ratzer、Seb Wills、John Barry、John Winn、Phil Cowans、Hanna Wallach、Matthew Garrett，尤其是 Sanjoy Mahajan。还要感谢 Graeme Mitchison、Mike Cates 和 Davin Yap。

最后，我要向我的个人英雄、那些教我如此之多的导师表达我的亏欠：Yaser Abu-Mostafa、Andrew Blake、John Bridle、Peter Cheeseman、Steve Gull、Geoff Hinton、John Hopfield、Steve Luttrell、Robert MacKay、Bob McEliece、Radford Neal、Roger Sewell 和 John Skilling。

### Dedication（献词）

本书献给反对军火贸易的运动。

www.caat.org.uk

> Peace cannot be kept by force.
> It can only be achieved through understanding.
> （和平无法靠武力维持，只能靠理解来实现。）

—— Albert Einstein

<!-- ===== p013 ===== -->

> <span style="color:#7f8c8d;">原书 p.1｜About Chapter 1（第 1 章预备知识：二项分布与 Stirling 近似）</span>

## About Chapter 1（第 1 章的预备知识）

在第 1 章中，你需要熟悉 binomial distribution（二项分布）。而要解正文中的习题——我强烈建议你去解——你还需要知道阶乘函数的 Stirling's approximation（Stirling 近似），即 $x! \simeq x^{x}e^{-x}\sqrt{2\pi x}$，并且要能把它用到 $\binom{N}{r}=\frac{N!}{(N-r)!\,r!}$ 上。这些主题在下面复习。

> <span style="color:#7f8c8d;">边注：Unfamiliar notation? See Appendix A, p.598.（记号不熟？见附录 A，p.598。）</span>

### The binomial distribution（二项分布）

<span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">**Example 1.1（例 1.1）**</span> 一枚弯曲的硬币（bent coin）出现正面的概率为 $f$。把这枚硬币抛 $N$ 次。正面次数 $r$ 的概率分布是什么？$r$ 的均值与方差是什么？

**Solution（解）** 正面次数服从 binomial distribution（二项分布）：

```math
P(r \mid f, N) = \binom{N}{r} f^{r}(1-f)^{N-r}. \qquad (1.1)
```

该分布的均值 $E[r]$ 与方差 $\mathrm{var}[r]$ 分别定义为

```math
E[r] \equiv \sum_{r=0}^{N} P(r \mid f, N)\, r \qquad (1.2)
```

```math
\mathrm{var}[r] \equiv E\left[(r - E[r])^{2}\right] \qquad (1.3)
```

```math
= E[r^{2}] - (E[r])^{2} = \sum_{r=0}^{N} P(r \mid f, N)\,r^{2} - (E[r])^{2}. \qquad (1.4)
```

与其直接计算 (1.2) 与 (1.4) 中对 $r$ 的求和，最容易的做法是注意到：$r$ 是 $N$ 个独立随机变量之和，这 $N$ 个变量分别是第一次抛掷中正面的个数（取值 0 或 1）、第二次抛掷中正面的个数，依此类推。一般而言，

```math
E[x+y] = E[x] + E[y] \quad \text{for any random variables } x \text{ and } y; \qquad (1.5)
```

```math
\mathrm{var}[x+y] = \mathrm{var}[x] + \mathrm{var}[y] \quad \text{if } x \text{ and } y \text{ are independent.}
```

所以 $r$ 的均值是这些随机变量各自均值之和，$r$ 的方差是它们各自方差之和。单次抛掷中正面个数的均值为 $f \cdot 1 + (1-f) \cdot 0 = f$，而单次抛掷中正面个数的方差为

```math
f \cdot 1^{2} + (1-f) \cdot 0^{2} - f^{2} = f - f^{2} = f(1-f), \qquad (1.6)
```

于是 $r$ 的均值与方差为

```math
E[r] = Nf \quad \text{and} \quad \mathrm{var}[r] = Nf(1-f). \qquad (1.7)
```

<span style="color:#7f8c8d;">1</span>

[Figure 1.1：binomial distribution（二项分布）$P(r \mid f=0.3, N=10)$ 的柱状图，横轴为 $r = 0,1,\ldots,10$，纵轴为概率（0 至 0.3）。它演示的是：$N=10$、单次成功概率 $f=0.3$ 时，概率质量集中在 $r=3$ 附近，即 $Nf$ 附近，且分布左右大致对称、随 $r$ 远离 $Nf$ 迅速衰减。]

<!-- ===== p014 ===== -->

> <span style="color:#7f8c8d;">原书 p.2｜用 Poisson 分布推出 Stirling 近似，并引入 binary entropy function</span>

### Approximating $x!$ and $\binom{N}{r}$（逼近 $x!$ 与 $\binom{N}{r}$）

让我们走一条非常规的路线来推导 Stirling 近似。我们从均值为 $\lambda$ 的 Poisson distribution（Poisson 分布）出发：

```math
P(r \mid \lambda) = \frac{e^{-\lambda}\lambda^{r}}{r!} \qquad r \in \{0, 1, 2, \ldots\}. \qquad (1.8)
```

当 $\lambda$ 很大时，这个分布在 $r \simeq \lambda$ 附近——至少在该邻域内——可以被一个均值为 $\lambda$、方差为 $\lambda$ 的 Gaussian distribution（Gaussian 分布）很好地近似：

```math
\frac{e^{-\lambda}\lambda^{r}}{r!} \simeq \frac{1}{\sqrt{2\pi\lambda}} e^{-\frac{(r-\lambda)^{2}}{2\lambda}}. \qquad (1.9)
```

让我们把 $r = \lambda$ 代入这个式子，然后重排它。

```math
\frac{e^{-\lambda}\lambda^{\lambda}}{\lambda!} \simeq \frac{1}{\sqrt{2\pi\lambda}} \qquad (1.10)
```

```math
\lambda! \simeq \lambda^{\lambda} e^{-\lambda}\sqrt{2\pi\lambda}. \qquad (1.11)
```

这就是阶乘函数的 Stirling 近似。

<span style="color:#1e8449;">**[译注]**</span> **Stirling 近似的真正用途不是算阶乘，而是把 $\log\binom{N}{r}$ 的误差压到 $O(\log N)$——这是第 4 章全部论证的算术底座**

$$\ln x! \simeq x\ln x - x + \tfrac12\ln 2\pi x,\qquad \ln\binom{N}{r}\simeq N H_2(\delta),\ \ \delta = r/N.$$

关键在**误差的量级**：主导项是 $\Theta(N)$，修正项是 $O(\log N)$。于是 $\frac{1}{N}\log\binom{N}{r}\to H_2(\delta)$，也就是「每个符号平均多少个 bit」这个量在 $N\to\infty$ 时收敛。抽掉这个 $O(\log N)$ 界的合法来源（比如误用 $\ln x!\approx x\ln x - x$ 就去估计指数率），你会发现误差项仍是 $\Theta(\log N)$ 而非零，但由于它比 $N$ 低一阶，「指数率」这个说法依然成立——这正是 asymptotic equipartition 里「典型集大小 $2^{NH}$」能说成"精确到次指数因子"的全部依据。反过来说：如果 Stirling 的误差是 $\Theta(N)$ 而不是 $O(\log N)$，第 4 章就无法把「典型集几乎包含全部概率」与「典型集只占 $2^{NH}/2^{NH_0}$ 的比例」两条同时成立地讲出来。

数字感：$N=1000$、$p_1=0.1$ 时 $H_2(0.1)=0.469$ bit，$NH=469$ 而 $H_0=1$ 故 $|\mathcal{A}^N|=2^{1000}$——典型集只占 $2^{-531}$，但承载几乎全部概率（译文在 §4.4 后立刻给出这个对比）。

挂载：6.042J 的组合计数与 $\log$ 恒等式（$\log\binom Nr=\log N!-\log r!-\log(N-r)!$）；工程上对应**一切 log-domain 计算**——把概率相乘变成 log 相加、把下溢变成可加量级，与 CSAPP 第 2 章「float 在 $10^{-38}$ 以下下溢成 0」是同一个动机，只是这里的量级是 $2^{-1000}$，double 根本存不下。

坐标：About Chapter 1（原书 p.1–2，PDF p.13–14），式 (1.12)(1.14)；Stirling 的 Poisson 推导在同页；被 §4.4–§4.5（原书 p.79–83，PDF p.91–95）直接调用。


```math
x! \simeq x^{x}e^{-x}\sqrt{2\pi x} \qquad \ln x! \simeq x\ln x - x + \tfrac{1}{2}\ln 2\pi x. \qquad (1.12)
```

我们不仅推出了主导阶的行为 $x! \simeq x^{x}e^{-x}$，而且还免费得到了下一阶的修正项 $\sqrt{2\pi x}$。现在把 Stirling 近似用到 $\ln\binom{N}{r}$ 上：

```math
\ln\binom{N}{r} = \ln\frac{N!}{(N-r)!\,r!} \simeq (N-r)\ln\frac{N}{N-r} + r\ln\frac{N}{r}. \qquad (1.13)
```

由于这个方程中所有项都是对数，结果可以换到任意底数重写。我们将用 `ln` 表示自然对数（$\log_e$），用 `log` 表示以 2 为底的对数（$\log_2$）。

> <span style="color:#7f8c8d;">边注：Recall that $\log_2 x = \log_e x \cdot \log_e 2$。（回忆 $\log_2 x = \log_e x \cdot \log_e 2$。）Note that $\frac{\partial}{\partial x}\log_2 x = \frac{1}{x}\frac{1}{\log_e 2}$。（注意 $\frac{\partial}{\partial x}\log_2 x = \frac{1}{x}\frac{1}{\log_e 2}$。）</span>

如果我们引入 binary entropy function（二元熵函数）

```math
H_2(x) \equiv x\log\frac{1}{x} + (1-x)\log\frac{1}{1-x}, \qquad (1.14)
```

那么我们就可以把近似 (1.13) 重写为

```math
\log\binom{N}{r} \simeq N H_2(r/N), \qquad (1.15)
```

或者等价地

```math
\binom{N}{r} \simeq 2^{N H_2(r/N)}. \qquad (1.16)
```

如果我们需要更精确的近似，可以保留 Stirling 近似 (1.12) 中下一阶的项：

```math
\log\binom{N}{r} \simeq N H_2(r/N) - \tfrac{1}{2}\log\left(2\pi N \frac{r}{N}\frac{N-r}{N}\right). \qquad (1.17)
```

[Figure 1.2：Poisson 分布 $P(r \mid \lambda = 15)$ 的柱状图，横轴为 $r$（0 到 25 左右），纵轴为概率（0 到 0.12）。它演示的是：$\lambda = 15$ 时 Poisson 分布的形状与 Gaussian 形状几乎重合，这正是 (1.9) 得以成立的原因——以便在 $r = \lambda$ 处取值从而得到 Stirling 近似。]

[Figure 1.3：binary entropy function（二元熵函数）$H_2(x)$ 的曲线，横轴为 $x \in [0,1]$，纵轴为 $H_2$（0 到 1）。它演示的是：$H_2$ 在 $x = 0$ 与 $x = 1$ 处取 0，在 $x = 1/2$ 处取最大值 1，且关于 $x = 1/2$ 对称——这是 (1.15)(1.16) 中 $\binom{N}{r}$ 在 $r = N/2$ 处取最大值的来源。]

<!-- ===== p015 ===== -->

> <span style="color:#7f8c8d;">原书 p.3｜第 1 章 Introduction to Information Theory 开篇与 §1.1</span>

# 1 Introduction to Information Theory（信息论导论）

> <span style="color:#7f8c8d;">The fundamental problem of communication is that of reproducing at one point either exactly or approximately a message selected at another point.（通信的根本问题，是在一点上精确地或近似地复现另一点上所选出的消息。）—— (Claude Shannon, 1948)</span>

在本书的前半部分，我们研究如何度量 information content（信息含量）；我们学习如何压缩数据；我们学习如何在并不完善的 communication channels（通信信道）上完美地通信。

我们先对最后这个问题建立一点感觉。

## 1.1 How can we achieve perfect communication over an imperfect, noisy communication channel?（我们如何在一个不完善、带噪的通信信道上实现完美通信？）

带噪通信信道的一些例子是：

- 一条 analog telephone line（模拟电话线），两个 modem（调制解调器）在它上面传输数字信息；
- 从环绕 Jupiter（木星）的航天器 Galileo（伽利略号）到地球的 radio communication link（无线电通信链路）；
- 复制中的细胞，其中子代细胞的 DNA 携带来自亲代细胞的信息；
- 一块 disk drive（磁盘驱动器）。

最后一个例子说明，通信未必是信息从一个地方传到另一个地方。当我们在磁盘驱动器上写一个文件时，我们会在同一位置把它读回来——但是在更晚的时刻。

这些信道都是带噪的。电话线会与其他线路发生 cross-talk（串扰）；线路中的硬件会扭曲传输信号并给它加上噪声。用来接收 Galileo 那台微弱发射机的 deep space network（深空网络）会收到来自地球与宇宙源的 background radiation（背景辐射）。DNA 会遭受突变与损伤。磁盘驱动器通过把一小块磁性材料按两种取向之一排列来写入一个二进制数字（一个 0 或 1，也称 bit（比特）），而它后来可能读不出所存储的那个二进制数字：那块材料可能自发地翻转磁化方向，或者背景噪声的一次扰动可能使读取电路报出错误的二进制数字值，或者由于相邻比特的干扰，写入头一开始就没有诱发出磁化。

在所有这些情形中，如果我们把数据——例如一串比特——通过信道传输，那么收到的消息与发送的消息不完全相同的概率就非零。

<span style="color:#7f8c8d;">3</span>

[Figure：四个带噪信道实例的并排小示意图，从左到右依次把 source（信源）与 destination（信宿）用竖线隔开：(a) `modem → telephone line → modem`；(b) `Galileo → radio waves → Earth`；(c) `parent cell → daughter cell` 与 `cell → daughter cell`（细胞分裂）；(d) `computer memory → disk drive → computer memory`。它演示的是 §1.1 开头所列的四类信道，并特别点出最后一种（存储）中「信道」连接的是同一地点的两个不同时刻，而非两个不同地点。]

<!-- ===== p016 ===== -->

> <span style="color:#7f8c8d;">原书 p.4｜binary symmetric channel、physical solution 与 `system' solution</span>

我们更希望有一个通信信道，使这个概率为零——或者接近于零，以至于在实际意义上无法与零区分。

<span style="color:#1e8449;">**[译注]**</span> **「错误概率任意小」是定理的全部内容——要求严格为零，capacity 立刻坍缩成 0**

这句「接近于零，以至于在实际意义上无法与零区分」不是修辞让步，而是定理的量化形式：$\forall \epsilon>0\ \exists N,\ \text{code}$ 使 $P_e<\epsilon$，且码率 $R<C$ 固定。抽掉「任意小」这个 $\epsilon$ 语言、改成要求 $P_e=0$，结论就崩：$f>0$ 的 BSC 上，零错误只能靠 $R\to0$（例如 $R_9$ 重复码把 $P_e$ 压到 $10^{-3}$ 量级，但要继续压只能加长重复、码率趋于 0）。也就是说「perfect communication over an imperfect channel」这句话里的 "perfect" 必须读成 "arbitrarily reliable"，否则定理是假的。

这也解释了为什么第 1 章的 Hamming 码只是引子：（7,4）码率 $4/7\approx0.571$、只能纠一个错，而 §1.3 会给出 $f=0.1$ 时 $C\approx0.5$ 且要求 $\epsilon$ 任意小——同一个信道，一个具体码（有限 $N$、有限纠错能力）与一个极限陈述（$N\to\infty$）之间的距离，就是整个第 10 章要填的。

挂载：Thomson 实分析里 $\epsilon$-$N$ 定义与「极限不是达到」这条纪律：$\sup$ 与 $\max$ 的区别正是这里 $\epsilon$ 与 $0$ 的区别；若把这句读成「存在一个码使 $P_e=0$」，就等于把 $\sup$ 当 $\max$ 用，是同一类错误。

坐标：§1.1（原书 p.3–4，PDF p.15–16）；定理的精确形式与 $\epsilon$ 在 §1.3（原书 p.24–25，PDF p.36–37）与 §10.1（原书 p.149，PDF p.161）。


让我们考虑一块带噪磁盘驱动器，它正确地传输每个比特的概率为 $(1-f)$，错误地传输每个比特的概率为 $f$。这个通信信道模型被称为 binary symmetric channel（二元对称信道，图 1.4）。

```math
\begin{aligned}
P(y=0 \mid x=0) &= 1-f, &\quad P(y=0 \mid x=1) &= f, \\
P(y=1 \mid x=0) &= f, &\quad P(y=1 \mid x=1) &= 1-f.
\end{aligned}
```

[Figure 1.4：binary symmetric channel（二元对称信道）的示意图。两个节点分别标注 $x = 0$ 与 $x = 1$（发送符号），另两个节点标注 $y = 0$ 与 $y = 1$（接收符号）；从 $x=0$ 到 $y=0$ 与从 $x=1$ 到 $y=1$ 的边标 $(1-f)$，交叉的两条边标 $f$。它演示的是：发送符号 $x$ 与接收符号 $y$ 之间，比特被翻转的概率就是噪声水平 $f$，且 $0$、$1$ 两个符号被正确传输的概率相同——这就是「对称」的含义。]

[Figure 1.5：一段长度为 10 000 的二进制数据序列通过噪声水平 $f = 0.1$ 的 binary symmetric channel（二元对称信道）的结果，以 Dilbert 漫画的形式呈现（漫画中有若干比特显示为错乱；原书图注注明 Dilbert image Copyright © 1997 United Feature Syndicate, Inc., used with permission）。它演示的是：当 $f = 0.1$ 时，每十个比特就大约有一个被翻转，信道输出看上去已经面目全非。]

作为例子，让我们设想 $f = 0.1$，也就是百分之十的比特被翻转（图 1.5）。一块有用的磁盘驱动器在它整个寿命中一个比特都不会翻转。如果我们预期十年间每天读写 1 gigabyte（吉字节），那么我们需要的 bit error probability（误比特概率）量级为 $10^{-15}$，或者更小。达到这个目标有两条路。

### The physical solution（物理解法）

物理解法是改善通信信道的物理特性以降低其错误概率。我们可以通过以下方式改进我们的磁盘驱动器：

1. 在其电路中采用更可靠的元件；

2. 把空气从磁盘外壳中抽走，从而消除扰动读取头偏离磁道的湍流；

3. 用更大块的磁性材料来表示每个比特；或者

4. 采用更高功率的信号，或者对电路制冷，以降低热噪声。

这些物理改造通常会提高通信信道的成本。

### The `system' solution（「系统」解法）

信息论与编码理论提供了另一条（也令人兴奋得多的）途径：我们接受给定的带噪信道，把它当成既成事实，然后给它加上通信系统，使我们能够检测并纠正信道引入的错误。如图 1.6 所示，我们在信道之前加一个 encoder（编码器），在信道之后加一个 decoder（解码器）。编码器把 source message（源消息）$s$ 编码成 transmitted message（发送消息）$t$，用某种方式给原消息加上 redundancy（冗余）。信道给发送消息加上 noise（噪声），得到 received message（接收消息）$r$。解码器利用编码系统所引入的、已知的冗余，同时推断出原始信号 $s$ 与被加入的噪声。

<!-- ===== p017 ===== -->

> <span style="color:#7f8c8d;">原书 p.5｜图 1.6 与 §1.2 开头：repetition codes</span>

[Figure 1.6：实现带噪信道上可靠通信的「系统」解法框图。源消息 $s$ 进入 encoder（编码器），编码器输出发送消息 $t$；$t$ 通过 noisy channel（带噪信道）得到接收消息 $r$；$r$ 进入 decoder（解码器），解码器输出估计的源消息 $\hat{s}$。它演示的是：编码系统把系统性的冗余注入发送向量 $t$，而解码系统利用这份已知的冗余，从接收向量 $r$ 中同时推断出原始源向量与信道引入的噪声——代价从「改造物理信道」转移到「编码器与解码器的计算」。]

与物理解法只能以不断增高的成本换取信道的一点一点改善不同，系统解法可以把带噪信道变成可靠的通信信道，而唯一的成本是编码器与解码器上的计算需求。

信息论关心的是这类系统的理论局限与理论潜力。「我们所能达到的最好的纠错性能是什么？」

编码理论关心的是构造出实用的编码与解码系统。

## 1.2 Error-correcting codes for the binary symmetric channel（二元对称信道上的纠错码）

我们现在来考察编码与解码系统的例子。给一次传输加上有用的冗余，最简单的办法是什么？[为了让游戏规则清楚：我们想要能够检测并纠正错误；而且重传不是一个选项。我们只有一次机会去编码、传输和解码。]

### Repetition codes（重复码）

一个直截了当的想法是：把消息的每个比特重复预先约定的次数——例如重复三次，如表 1.7 所示。我们把这种 repetition code（重复码）称为 `R3`。

设想我们用这个重复码，在一个噪声水平 $f = 0.1$ 的 binary symmetric channel（二元对称信道）上传输源消息

```math
s = 0\,0\,1\,0\,1\,1\,0 .
```

我们可以把该信道描述为给发送向量「加上」一个稀疏的噪声向量 $n$——这里的加法是在 modulo 2 arithmetic（模 2 算术）下做的，也就是 $1+1=0$ 的二进制代数。图 1.8 给出了一个可能的噪声向量 $n$ 与接收向量 $r = t + n$。

```math
\begin{aligned}
s \;&\; 0\ 0\ 1\ 0\ 1\ 1\ 0 \\
t \;&\; 000\ 000\ 111\ 000\ 111\ 111\ 000 \\
n \;&\; 000\ 001\ 000\ 000\ 101\ 000\ 000 \\
r \;&\; 000\ 001\ 111\ 000\ 010\ 111\ 000
\end{aligned}
```

[Table 1.7：repetition code（重复码）`R3` 的对照表——源序列 $s$ 中比特 `0` 映射为发送序列 $t$ 中的 `000`，比特 `1` 映射为 `111`。它演示的是这个码的全部编码规则：一个比特变成三个相同的比特。]

[Figure 1.8：用 `R3` 的一次传输实例，即上面那四行 $s, t, n, r$。它演示的是：噪声向量 $n$ 在模 2 算术下「加」到发送向量 $t$ 上得到接收向量 $r$——第一个代码块的 `000` 完好，第二个代码块的 `000` 被翻成 `001`，第五个代码块的 `111` 被翻成 `010`（两个比特被翻转）。]

我们应该如何解码这个接收向量？最优算法是每次看三个接收比特，取 majority vote（多数票），见算法 1.9。

<!-- ===== p018 ===== -->

> <span style="color:#7f8c8d;">原书 p.6｜算法 1.9（majority-vote decoding）与它的 Bayes 推导</span>

[Algorithm 1.9：`R3` 的 majority-vote（多数票）解码算法，以及假定信道为 binary symmetric channel、$\lambda \equiv (1-f)/f$ 时各接收序列的 likelihood ratio（似然比）$P(r \mid s=1)/P(r \mid s=0)$：`000` 比值为 $\lambda^{-3}$ → 解码为 0；`001`、`010`、`100` 比值为 $\lambda^{-1}$ → 0；`101`、`110`、`011` 比值为 $\lambda^{1}$ → 1；`111` 比值为 $\lambda^{3}$ → 1。它演示的是：三个比特里多数是什么，就解码成什么；而这一规则恰好与似然比的符号一致。]

冒着把显然之事讲一遍的风险，让我们来证明这个结果。最优的解码判决（「最优」指判错的概率最小）是：给定 $r$，找出最可能的 $s$ 取值。考虑单个比特 $s$ 的解码，它被编码为 $t(s)$，并产生了三个接收比特 $r = r_1r_2r_3$。由 Bayes' theorem（Bayes 定理），$s$ 的 posterior probability（后验概率）为

```math
P(s \mid r_1r_2r_3) = \frac{P(r_1r_2r_3 \mid s)P(s)}{P(r_1r_2r_3)}. \qquad (1.18)
```

我们可以把两个备选项的后验概率分别写成：

```math
P(s=1 \mid r_1r_2r_3) = \frac{P(r_1r_2r_3 \mid s=1)P(s=1)}{P(r_1r_2r_3)}; \qquad (1.19)
```

```math
P(s=0 \mid r_1r_2r_3) = \frac{P(r_1r_2r_3 \mid s=0)P(s=0)}{P(r_1r_2r_3)}. \qquad (1.20)
```

这个后验概率由两个因素决定：prior probability（先验概率）$P(s)$，以及与数据有关的项 $P(r_1r_2r_3 \mid s)$，后者称为 $s$ 的 likelihood（似然）。在寻找最优解码判决时，归一化常数 $P(r_1r_2r_3)$ 不必计算；该判决是：若 $P(s=0 \mid r) > P(s=1 \mid r)$ 就猜 $\hat{s} = 0$，

否则 $\hat{s} = 1$。

为了求出 $P(s=0 \mid r)$ 与 $P(s=1 \mid r)$，我们必须对两个假设 $s=0$ 与 $s=1$ 的先验概率作假设，还必须对给定 $s$ 时 $r$ 的概率作假设。我们假设先验概率相等：$P(s=0) = P(s=1) = 0.5$；于是最大化后验概率 $P(s \mid r)$ 就等价于最大化似然 $P(r \mid s)$。并且我们假设信道是噪声水平 $f < 0.5$ 的 binary symmetric channel（二元对称信道），于是似然为

```math
P(r \mid s) = P(r \mid t(s)) = \prod_{n=1}^{N} P(r_n \mid t_n(s)), \qquad (1.21)
```

其中 $N = 3$ 是我们所考虑的块中发送比特的个数，并且

```math
P(r_n \mid t_n) =
\begin{cases}
(1-f) & \text{if } r_n = t_n \\
f & \text{if } r_n \neq t_n.
\end{cases} \qquad (1.22)
```

于是两个假设的 likelihood ratio（似然比）为

```math
\frac{P(r \mid s=1)}{P(r \mid s=0)} = \prod_{n=1}^{N}\frac{P(r_n \mid t_n(1))}{P(r_n \mid t_n(0))}; \qquad (1.23)
```

每个因子 $\frac{P(r_n \mid t_n(0))}{P(r_n \mid t_n(1))}$ 在 $r_n = 1$ 时等于 $f/(1-f)$，在 $r_n = 0$ 时等于 $(1-f)/f$。比值 $\frac{(1-f)}{f}$ 大于 1，因为 $f < 0.5$，所以胜出的假设就是「票数」最多的那个，每一票在似然比中贡献一个因子 $\lambda$。

<!-- ===== p019 ===== -->

> <span style="color:#7f8c8d;">原书 p.7｜多数票解码的应用、习题 1.2、图 1.10 与图 1.11</span>

因此，如果假设信道是 binary symmetric channel（二元对称信道）、并且两个可能的源消息 0 与 1 先验概率相等，那么算法 1.9 所示的 majority-vote decoder（多数票解码器）就是最优解码器。

现在我们把这个多数票解码器用到图 1.8 的接收向量上。前三个接收比特全是 0，所以我们把这个三元组解码为 0。在图 1.8 的第二个三元组中，有两个 0 和一个 1，所以我们把这个三元组解码为 0——在这个情形中错误被纠正了。然而并不是所有错误都能被纠正。如果我们不走运，两个错误落在同一个块里，就像图 1.8 的第五个三元组那样，那么解码规则就会给出错误答案，如图 1.10 所示。

```math
\begin{aligned}
s \;&\; 0\ 0\ 1\ 0\ 1\ 1\ 0 \\
t \;&\; 000\ 000\ 111\ 000\ 111\ 111\ 000 \\
n \;&\; 000\ 001\ 000\ 000\ 101\ 000\ 000 \\
r \;&\; 000\ 001\ 111\ 000\ 010\ 111\ 000 \\
\hat{s} \;&\; 0\ 0\ 1\ 0\ 0\ 1\ 0
\end{aligned}
```

`s` 与 `ŝ` 的最后两行下方分别标注 `corrected errors`（已纠正的错误，第 2 个代码块）与 `undetected errors`（未被发现的错误，第 5 个代码块）。

[Figure 1.10：用多数票解码器解码图 1.8 的接收向量的结果，即上面那五行 $s, t, n, r, \hat{s}$。它演示的是：第二个代码块中的单个错误被纠正（$\hat{s}$ 该位恢复为 1），而第五个代码块中的两个错误反而使解码结果偏离正确值（$\hat{s}$ 该位被判为 0），于是总共留下三个未纠正的比特错误。]

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 1.2.[2, p.16]**</span> Show that the error probability is reduced by the use of `R3` by computing the error probability of this code for a binary symmetric channel with noise level $f$.

> <span style="color:#7f8c8d;">边注：The exercise's rating, e.g. `[2 ]', indicates its difficulty: `1' exercises are the easiest. Exercises that are accompanied by a marginal rat are especially recommended. If a solution or partial solution is provided, the page is indicated after the difficulty rating; for example, this exercise's solution is on page 16.（习题的等级，例如 `[2 ]`，标示其难度：`1` 级习题最容易。旁边带注边小老鼠的习题是特别推荐的。若给出解答或部分解答，页码标在难度等级之后；例如这道习题的解答在第 16 页。）</span>

误码概率由三个比特的块中有两个比特被翻转的概率主导，它按 $f^{2}$ 的规模变化。在 $f = 0.1$ 的 binary symmetric channel（二元对称信道）情形下，`R3` 码在解码之后每个比特的误码概率为 $p_b \simeq 0.03$。图 1.11 展示了用重复码通过 binary symmetric channel 传输一幅二值图像的结果。

[Figure 1.11：用重复码与多数票解码算法，把 10 000 个源比特通过 $f = 10\%$ 的 binary symmetric channel 传输的完整链路示意，按 `s → encoder → t → channel (f=10%) → r → decoder → ŝ` 从左到右排列，并配有对应的图像。它演示的是：解码后的比特错误概率降到了约 3%，但 rate（码率）也降到了 1/3——这就是 §1.2 之后反复要权衡的那笔账。]

<!-- ===== p020 ===== -->

> <span style="color:#7f8c8d;">原书 p.8｜图 1.12（误差-码率权衡）、习题 1.3、block codes 的引入</span>

[Figure 1.12：repetition codes（重复码）在 $f = 0.1$ 的 binary symmetric channel 上的 error probability（误码概率）$p_b$ 对 rate（码率）的关系图，左右两幅分别是线性纵轴与对数纵轴。左图纵轴 $p_b \in [0, 0.1]$，标出 $R1$、$R3$、$R5$、$R61$ 四点；右图纵轴为对数刻度（$1$ 到 $10^{-15}$），标出 $R1$、$R5$、$R61$ 与 BCH 码的位置。两图都标了一句 `more useful codes`（更有用的码）指向右下方。它演示的是：重复次数越多，$p_b$ 越小，但码率 $R = 1/N$ 也越小；「更有用的码」应当同时落在码率大、$p_b$ 小的区域——重复码永远到不了那里。]

因此 `R3` 重复码确实如我们所愿地降低了错误概率。然而我们失去了某些东西：我们的信息传输率降到了三分之一。所以，如果用重复码在电话线上传输数据，它会降低出错频次，但它同时也会降低我们的通信速率。每次通话我们将不得不付出三倍的价钱。同样地，要造出一块 $p_b = 0.03$ 的 1 gigabyte（吉字节）磁盘驱动器，我们需要三块原有的带噪 1 吉字节磁盘驱动器。

我们能不能把错误概率压得更低，压到一块能卖得出去的磁盘驱动器所要求的数值——$10^{-15}$？我们可以用重复次数更多的重复码来达到更低的错误概率。

<span style="color:#2471a3;">**[exercise]**</span> <span style="color:#c0392b">**Exercise 1.3.[3, p.16]**</span> (a) Show that the probability of error of $R_N$, the repetition code with $N$ repetitions, is

```math
p_b = \sum_{n=(N+1)/2}^{N} \binom{N}{n} f^{n}(1-f)^{N-n}, \qquad (1.24)
```

for odd $N$.

(b) Assuming $f = 0.1$, which of the terms in this sum is the biggest? How much bigger is it than the second-biggest term?

(c) Use Stirling's approximation (p.2) to approximate the $\binom{N}{n}$ in the largest term, and find, approximately, the probability of error of the repetition code with $N$ repetitions.

(d) Assuming $f = 0.1$, find how many repetitions are required to get the probability of error down to $10^{-15}$. [Answer: about 60.]

所以，要用 $f = 0.1$ 的带噪 1 吉字节驱动器造出一块所需可靠度的 1 吉字节磁盘驱动器，我们需要六十块带噪磁盘驱动器。重复码在错误概率与码率之间的权衡如图 1.12 所示。

### Block codes — the (7, 4) Hamming code（分组码——(7, 4) Hamming 码）

我们希望以极小的错误概率、并且以可观的码率来通信。我们能在重复码之外做得更好吗？如果我们给一块一块的数据加冗余，而不是一次只编码一个比特，会怎样？我们现在来研究一个简单的 block code（分组码）。
