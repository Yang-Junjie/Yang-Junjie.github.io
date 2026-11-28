+++
title = "【CG】Bidirectional Path Tracing"
date = "2026-11-25"
draft = false
tags = ["Graphics"]
categories = ["图形学"]
+++

朴素单向 Path Tracing 通常难以处理**小面积**或**方向性强**的光源，并且也难以采样到 LS+DE 路径（也就是 Caustics 路径）。由 [Eric P Lafortune and Yves D Willems. 1993][^2] 首次提出的 Bidirectional Path Tracing (BDPT) 改善了这一问题，并由 [Eric Veach and Leonidas J. Guibas.  1994][^1] 完善。和 Path Tracing 一样，Bidirectional Path Tracing 也是基于 Monte Carlo 方法的，这一技术通过从 Camera, Light 同时出发，使用不同的策略在场景中生成子路径，最后将不同的策略生成得到的子路径的端点连接起来形成同一条完整的光路。再结合 [Eric Veach and Leonidas J. Guibas 1995][^3] 首次提出的 Multiple Importance Sampling (MIS) 将不同策略生成得到的同一完整路径计算出的结果组合到一起。[Eric Veach. 1997][^4] 在其博士论文中总结性的给出了更完整的阐述。

在这篇文章中我们将会在 Section 1 中介绍朴素单向 Path Tracing 的局限性；在 Section 2 中介绍 Bidirectional Path Tracing 的具体做法；在 Section 3 中我们将结合 MIS 进行推导并给出 Bidirectional Path Tracing 的 Monte Carlo 估计量；最后我们在 Section 4 中介绍 Bidirectional Path Tracing 的局限性。

在下文中我们将使用 `BDPT` 表示 Bidirectional Path Tracing 、`MIS` 表示 Multiple Importance Sampling，并且我们会使用 [路径表达式](https://tds-graphics.github.io/TDS-Graphics-Website/blog/2026/11/21/cg/LightPathRegularExpressions) 如 LSDE 来表示一类路径。

## 1. 朴素单向 Path Tracing 的局限性
朴素单向 Path Tracing 主要分两类技术：**从相机出发** 与 **从光源出发**。

### 1.1 从相机出发
对于从相机出发我们都熟悉，这就是我们通常意义上讲的 Path Tracing ，光线从相机出发经过场景的弹射最后打到光源才有效，如果最后光线没有打到光源那么这次追踪的结果对图像像素的贡献为 $0$ 。

**对于一个面积非常小的光源**。如果一个光源的面积非常的小，那么光线经过场景的弹射最终光线将很难打在光源上，即使我们对一个像素采样多次，最后也可能没有多少有效样本。

如 Fig.1. 所示，场景中只包含了三个物体：一个相机、一个物体、一个面光源。相机对某个像素采样 6 次，即 spp 为 6，向场景中发射 Primary Ray ，Primary Ray 击中物体根据物体的表面信息递归生成 Secondary Ray , Secondary Ray 只有一个击中光源，对图片像素进行贡献。

<p align="center">
<img src="/images/new/2026-11/25-bdpt/1.png" width="50%">
<br>
 Fig.1. 相机对某个像素采样 6 次，但只有一次恰好击中光源。真实情况可能更差。
</p>


**对于被遮挡的光源**。如果一个光源被一个物体遮住，光源无法直接照射场景中的大部分有效物体，只能通过间接光照射场景中的大部分信息，那么通常从相机出发将很难采样到有效路径。

如 Fig.2. 所示，场景中主要的物体信息：球体和台灯的灯架，它们都不在光源的直接光范围内（黄色区域），单面发光光源面向墙面被自身几何信息遮挡。我们从相机出发递归生成光线，由于黄色区域过于狭窄，我们很难生成最后能击中光源的样本。

<p align="center">
<img src="/images/new/2026-11/25-bdpt/2.png" width="50%">
<br>
 Fig.2. 光源面向非有效信息，并被自身几何遮挡，普通 PT 难以追踪此类光照分布。
</p>

**对于 LS+DE 路径**。LS+DE 路径会产生 Caustics 现象，而通常朴素单向 Path Tracing 难以采样到 LS+DE 路径。从相机发出光线，击中场景中的 Diffuse 材质物体根据其 BSDF 采样生成下一条光线 (Secondary Ray)，这条由 Diffuse 材质 BSDF 分布生成的 Secondary Ray 需要击中理想 Specular 材质物体，并通过理想 Specular 材质物体的反射或折射击中光源才能产生 Caustics 。这其中，在 Diffuse 物体上通过 BSDF 采样得到的光线恰好击中理想 Specular 物体并且经过其反射或折射击中光源其概率是非常低的。

如 Fig.3. 所展示的场景：一个光源、一个理想折射球体、Diffuse 房间与相机。先不看具体的算法，在现实世界中光源的发出的黄色区域的光线会被球体折射到地面产生 Caustics 也就是红色区域，好我们反过来想只有光线在黄色区域中运动才能产生 Caustics （不一定是如图所示发生一次弹射，可以在其中发生多次弹射只需要保证有一个顶点连接着光源）。所以从相机发出的光线需要在蓝色区域中（因为所有的红色区域的光线都有机会产生 Caustics），击中红色区域的 Diffuse 材质，经过 BSDF 采样与理想折射所生成的光线需要保持在黄色区域内才能产生 Caustics。

<p align="center">
<img src="/images/new/2026-11/25-bdpt/3.png" width="50%">
<br>
 Fig.3. 黄色蓝色区域的路径构成 LSDE 路径，在红色区域上产生 Caustics.
</p>

> 对于存在 Caustics 的场景，使用朴素 PT 通常会产生 **萤火虫 (Fireflies)** 现象，即在画面上产生严重的亮点。这是因为 LS+DE 路径被采样到的概率极低，对于绝大多数的路径是无法采样到 LS+DE 路径的，极少数侥幸命中的路径，由于除以了极小的概率密度 $p$，会携带巨大的权重，导致出现严重的亮点，像素值很大。

### 1.2 从光源出发
从光源出发的算法思想和 Path Tracing 类似，不过严格意义上它并不是 Path Tracing ，它的名字叫做 **Light Tracing** 。它的方向与从相机出发的 Path Tracing 相反，它从光源出发，经过场景的弹射，最后到达相机，其在场景中弹射的方式以及其他的各种技术都和我们的 Path Tracing 一样仅仅是出发点不同。我们从相机出发击中光源很困难，那么从光源出发击中相机也同样困难。

Light Tracing 非常适合生成 Caustics 效果， [Henrik Wann Jensen, 1996][^7] 就是利用了这一性质从光源发射大量光子进行计算 Caustics ，这一方法叫做 Photon Mapping 对此感兴趣的可以阅读 [Akiyama Artichoke 2026][^8] 对 Photon Mapping 的简单介绍。不过相比直接从相机出发能直接计算最后像素值得 Path Tracing 来说不同，Light Tracing在常规场景下的渲染效率往往很差，因为几乎没有多少光线能够击中相机导致有效样本少、噪点多；而 Path Tracing 则是从观测目标（相机/像素）出发，无论路径经过多少次弹射，都能直接服务于对应像素的估计。

### 1.3 Path Tracing + MIS + NEE
在 [Kajiya 1986][^5] 提出 The Rendering Equation 时就指出了将直接光与间接光分开计算的思路，在 Path Tracing 中对应的技术就是对光源进行采样，在场景中将除光源顶点外的所有顶点都直接连接到光源上计算直接光，这一技术还有另一个名字叫做 NEE . 不过在 [Eric Veach and Leonidas J. Guibas. 1995][^3] 提出 MIS 之前还没有一种很好的方法能够组合 BSDF 采样与 Light 采样。

在 [Eric Veach and Leonidas J. Guibas. 1995][^3] 提出 MIS 之后，形成了标准的单向路径追踪组合框架 Path Tracing + MIS + NEE 。这种方法在小光源场景得到了不错的改善，对着色点每个点向光源连接一条线计算直接光不至于让大部分光线的贡献为 0。虽然这种方法改善了小光源的问题，但它仍然无法处理其他两种情况的问题。

单向算法有很多特殊路径都难以被采样，所以我们在接下来 Section 2 中我们开始介绍 Bidirectional Path Tracing 它在很大程度上改善了上述的问题，并且在更多场景下表现良好，是现代渲染器中的常驻算法。

## 2. Bidirectional Path Tracing
[Eric P Lafortune and Yves D Willems. 1993][^2] 首次提出了 BDPT 的概念，随后由 [Eric Veach and Leonidas J. Guibas. 1994][^1] 发展完善。我们接下来有关 BDPT 的介绍都来自 [Eric Veach. 1997][^4] 的博士论文，这基于 Veach 提出的 Path Integral 概念，所以如果你对 Path Integral 还不熟悉可以看看 Veach 的原文，或者看看 [Akiyama Artichoke, 2026][^6] 的简单介绍（至少你需要熟悉路径的概念），不过不熟悉也没关系接着往下看，我相信你能看懂。

双向路径追踪 (Bidirectional Path Tracing BDPT) 也是一种基于 Monte Carlo 的光传输算法，它的思想非常简单，它同时从光源和相机双向生成子路径，再把它们连接起来成为一条完整的路径以估计像素值。我们可以通过改变两条子路径的顶点数，以获得一系列路径；或者在保持顶点总数不变的情况下改变两条子路径的顶点数，以获得一系列用于采样相同路径的策略，每种采样策略在路径空间上都有不同的概率分布 $p$，最后使用 MIS 将来自所有这些策略的样本组合成无偏的 Monte Carlo 估计量。

### 2.1 生成路径
BDPT 与 Path Tracing 不同，它不是递归方法，而是将我们之前熟悉的递归采样得到的一条光路作为整条路径。简单起见我们再看 Fig.1. 路径通常是选光源作为起点 $\mathbf{x}_0$ , 则物体上的点记作 $\mathbf{x}_1$ ，相机上的点记作 $\mathbf{x}_2$ ，则这条简单的路径可以记作 $\bar{x} = \mathbf{x}_0 \mathbf{x}_1 \mathbf{x}_2$ ，这是一条长度为 $k = 2$ 的路径。

具体的，我们可以看下面的一个 BDPT 生成路径的例子。如 Fig.4. 所示，通过从光源采样一个顶点 $\mathbf{x}_0$，然后沿随机方向发射光线得到 $\mathbf{x}_1$ 构建光源子路径；通过在相机上随机选择一点 $\mathbf{x}_4$，然后沿随机方向发射光线得到 $\mathbf{x}_3$ （对于相机，工程实现上可以选择具体的点和方向，依然是无偏的，因为对于随机都可以，那么对于具体也可以），随后在 $\mathbf{x}_3$ 根据表面信息采样方向并发射光线得到 $\mathbf{x}_2$ ，最后我们将 $\mathbf{x}_2$ 与 $\mathbf{x}_1$ 连接起来即可得到一条完整的长度 $k = 4$ 路径。

<p align="center">
<img src="/images/new/2026-11/25-bdpt/4.png" width="80%">
<br>
 Fig.4. BDPT 生成一条长度为 4 的路径。
</p>

对于任意一条路径 $k$ ，可以由光源子路径和相机子路径组成，设光源子路径由 $s$ 个顶点组成，相机子路径由 $t$ 个顶点组成，则组合而成的路径长度 $k = s + t - 1$ 。这很好理解，就像你将线段分成 $n$ 段，需要切 $n - 1$ 刀一个道理。

### 2.2 改变子路径的顶点数
我们只需要修改光源子路径或相机子路径的顶点数就可以得到各种长度的路径，这很显然，我们不解释了，我们看下面这种情况。

保持路径长度 $k$ 不变通过改变光源子路径或相机子路径的顶点数，我们能得到多种策略。更形式化的，给定路径长度 $k$, 对任意的光源路径顶点 $s$，相机路径顶点 $t$ , 满足 $s + t - 1 = k$，则对于任意的 $s$ 有 $t = k - s +1$ ,组合成路径生成策略 $(s,t)$。也就是对于不同长度的路径，都存在不止一种采样策略，对于给定长度 $k$ ，存在 $k + 2$ 种路径生成策略，每种路径生成策略对应一种采样策略。

为什么是 $k+2$ 种？我们观察一下 $s + t - 1 = k$ 这个等式，我们变形为 $s + t = k + 1$ 这从组合数学的角度来看，就是将 $k + 1$ 个顶点分成左右两部分 ，你在高中时学过，将 $k + 1$ 个完全一样的球分别放入两个桶里面有多少种分法允许桶中球的个数为 $0$ ，使用隔板法我们可以知道为 $C_{k+2}^1$ 种分法，即 $k+2$。

如 Fig.5. 所示，对于一条长度为 $2$ 的路径，拥有 4 种采样策略。


<p align="center">
<img src="/images/new/2026-11/25-bdpt/5.png" width="75%">
<br>
 Fig.5. 一条长度为 2 的路径拥有 4 种采样策略，分别是 (a)(0,3)、(b)(1,2)、(c)(2,1)、(d)(3,0)。
</p>

我们在一开始说了，对于不同的采样策略 $(s,t)$ 在路径空间上都有不同的概率分布。对于策略 $(s, t)$，路径的生成由光源端采样、相机端采样、各散射顶点的 BSDF 方向采样以及子路径末端连接共同决定；在路径空间上，这些采样步骤的概率密度共同构成了策略 $(s, t)$ 对应的概率密度函数 $p_{s,t}$，从而给出具体路径 $\bar{x}$ 的概率密度 $p_{s,t}(\bar{x})$。对于所有不同的策略 $(s,t)$ 它们的概率密度函数都是 Importance Sampling 的良好候选因子，所以后续我们将会使用 MIS 将所有不同 $(s,t)$ 的概率密度函数 $p_{s,t}$ 组合起来。

**对于 (0,t)** 就是朴素 Path Tracing，**对于 (1,1)** 就是直接光，**对于 (s,1)** 就是 Light Tracing。



接下来我们将在 Section 3 中简单复习路径积分与 Monte Carlo 方法，并深入数学推导了解如何通过 MIS 组合这些不同策略的概率密度，最终给出无偏的 MIS Path Integral Monte Carlo Estimator.

## 3. BDPT Monte Carlo Estimator

我们这篇文章基于 [Eric Veach. 1997][^4] 的路径积分框架，对路径积分还不熟悉的朋友可以看看 [Akiyama Artichoke 2026][^6] 有关路径积分的简单介绍，当然你也可以选择去看原文。

### 3.1 BDPT MIS Monte Carlo Estimator
在路径积分框架下每个相机的测量值 $I_j$ 都可以表述成如下形式：

$$
\begin{equation}
I_j = \int_{\Omega} f_j(\bar{x})d\mu(\bar{x})
\end{equation}
$$

其中 $\bar{x} = \bar{\mathbf{x}}_0 \dots \bar{\mathbf{x}}_k$ 是一条路径， $\Omega$ 是所有长度的传输路径的集合，$\mu$ 为路径空间的测度，$d\mu$ 表示为面积乘积测度 $d\mu(\bar{x}) = dA(\mathbf{x}_0) \dots dA(\mathbf{x}_k)$ ，$f_j$ 为测量贡献函数：


$$
\begin{equation}
\begin{aligned}
f_j(\bar{x}) &= L_e(\mathbf{x}_0 \to \mathbf{x}_1) G(\mathbf{x}_0 \leftrightarrow \mathbf{x}_1) W_e^{(j)}(\mathbf{x}_{k-1} \to \mathbf{x}_k)\\
&\quad \cdot ( \prod_{i=1}^{k-1} f_s(\mathbf{x}_{i-1}\to \mathbf{x}_i \to \mathbf{x}_{i+1}) G(\mathbf{x}_i \leftrightarrow \mathbf{x}_{i+1}) ) 
\end{aligned}
\end{equation}
$$

其在某一策略 $(s,t)$ 的概率密度 $p_{s,t}$ 下采样 $N_{s,t}$ 条路径/样本的 Importance Sampling Monte Carlo Estimator 表述为:

$$
\begin{equation}
\hat{I}_{j,s,t} = \frac{1}{N_{s,t}} \sum_{i}^{N_{s,t}} \frac{f_j(\bar{x}_{s,t,i})}{p_{s,t}(\bar{x}_{s,t,i})}
\end{equation}
$$

其中 $\bar{x}_{s,t,i}$ 是在概率密度函数 $p_{s,t}$ 中采样得到的一条路径/样本。

我们遍历所有的路径长度 $k$ 同时考虑所有可行的 $(s, t)$ 策略（共 $k+2$ 种，其中 $s \ge 0, t \ge 0, s+t = k+1$）并使用 MIS 将所有的策略组合到一起，就可以得到 BDPT MIS Monte Carlo Estimator：

$$
\begin{equation} 
\hat{I}_j^{\text{BDPT}} = \sum_{k=1}^{\infty} \sum_{s+t=k+1} \frac{1}{N_{s,t}} \sum_{i=1}^{N_{s,t}} w_{s,t}(\bar{x}_{s,t,i}) \frac{f_j(\bar{x}_{s,t,i})}{p_{s,t}(\bar{x}_{s,t,i})} 
\end{equation}
$$

若我们对任意一个采样策略 $p_{s,t}$ 从中都只采样一条路径，则我们的公式变成这样：

$$
\begin{equation}
\hat{I}_j^{\text{BDPT}} = \sum_{k=1}^{\infty} \sum_{s+t=k+1} w_{s,t}(\bar{x}_{s,t}) \frac{f_j(\bar{x}_{s,t})}{p_{s,t}(\bar{x}_{s,t})} 
\end{equation}
$$

在 [Eric Veach. 1997][^4] 中被表示成：

$$
\begin{equation}
\hat{I}_j^{\text{BDPT}} = \sum_{s \ge 0} \sum_{t \ge 0} w_{s,t}(\bar{x}_{s,t}) \frac{f_j(\bar{x}_{s,t})}{p_{s,t}(\bar{x}_{s,t})}
\end{equation}
$$

公式 (5) 和 公式 (6) 这两种表达都是可以的只是方式不同，让我们解释一下。对于 公式 (5) 我们遍历所有长度 $k \ge 1$ 的路径，并且对于某个长度 $k$ 对于任意的 $(s,t)$ 需要满足 $s,t \ge 0 ,\quad s + t = k + 1$ 并使用 $(s,t)$ 对应的概率密度 $p_{s,t}$ 采样一个路径 $\bar{x}_{s,t}$ 将其带入公式计算， 并将它们全部加起来；对于 公式 (6) 只需要满足 $s,t \ge 0$ 即可，但这存在一些问题，对于 $(0,0)$ 即 $s = 0$, $t = 0$ 此时 $k = - 1$ 同理 $(1,0)$、$(0,1)$ 此时顶点数不足 2 个，构不成有效传输路径，Veach 在文中约定这些退化情况的贡献为 $0$

### 3.2 生成一条路径
为了计算 公式 (4) 我们需要从 $p_{s,t}$ 采样一条路径或者根据路径给出满足一个具体的概率，所以接下来我们在这一节中讲一下如何获取一个路径。

生成路径通常是在实践中特别关心的问题，在实际上我们不可能每次都从光源追踪 $s$ 步，从相机追踪 $t$ 步，这不仅仅对于开销来说非常的大，为了减少这种开销，我们会使用类似 Path Tracing 的方式分别从相机和光源出发预先生成一系列顶点并将它们存起来。然后我们根据不同长度路径的不同的 $(s,t)$ 分别从预存储的光源顶点和相机顶点中从头开始按顺序选择前 $s$ 和 $t$ 个顶点，最后将它们连接起来。这是一种为了性能折中的做法，实际在理论上对于两个不同长度路径的不同策略 $(s,t)$ 其路径具体的顶点坐标是可以不同的。

具体的我们可以这么做：

先生成一条具有 $n_L$ 个顶点的光源子路径：

$$
\mathbf{y}_0 \dots \mathbf{y}_{n_L-1}
$$

再生成一条具有 $n_E$ 个顶点的相机子路径:

$$
\mathbf{z}_0 \dots \mathbf{z}_{n_E-1}
$$

将这两组顶点分别缓存起来。其中 $\mathbf{y}_0$ 位于光源上，$\mathbf{z}_0$ 位于相机上，$n_E$ 与 $n_L$ 的大小由 Russian Roulette (俄罗斯轮盘赌) 决定（ RR 决定了我们递归采样顶点何时停止，也就决定了 $n_E$ 和 $n_L$） 的大小，通过 RR 我们能保证 在有限的路径长度（$n_E$ 与 $n_L$ 是有限的）下我们的 BDPT MIS 估计量依然无偏。

然后我们为了从 $p_{s,t}$ 中获取样本 $\bar{x}_{s,t}$，我们只需要按照下面的方式将两个路径连接起来：

$$
\bar{x}_{s,t} = \mathbf{y}_0 \dots \mathbf{y}_{s-1}\mathbf{z}_{t - 1} \dots \mathbf{z}_{0}
$$

这是一条具有 $s+t$ 个顶点的路径，它的长度为 $k = s+t-1$ 其中 $0 \le s \le n_L,\quad 0 \le t \le n_E，k \ge 1$ ，顶点 $\mathbf{y}_{s-1}$ 与 $\mathbf{z}_{t-1}$ 被称为连接顶点，它们之间的边称为连接边，在对连接顶点进行连接的时候我们判断这条边的可见性，判断这条边是否被遮挡 $s = 0 $ 或者 $t = 0 $ 时不需要判断，如果连接边被遮挡则该路径的贡献为 0；在我们有了具体的路径 $\bar{x}_{s,t}$ 后我们就可以将其带入我们的估计量进行计算了，不过对于现在我们掌握的知识还计算不了，因为我们只能计算其中的 $f_{j}(\bar{x}_{s,t})$ 项，对于 $p_{s,t}(\bar{x}_{s,t})$ 和 $w_{s,t}(\bar{x}_{s,t}) $ 我们完全不知道怎么计算。

所以我们假设我们已经知道了任意一条路径 $\bar{x}$ (不一定是用我们上述方法获得的)，为了计算估计量接下来我们将推导出 $p_{s,t}(\bar{x}_{s,t})$ 和 $w_{s,t}(\bar{x}_{s,t}) $ 的公式（如果你看累了可以休息一下呀！）。

### 3.3 推导概率密度与 MIS 权重
为了减少不必要的复杂度我们只看采样一次路径计算一次估计量的情况，即我们聚焦于 公式 (5)，只要我们弄清楚如何计算一次，那么采样多条路径只需要重复多次并算数平均一下就好了。

对于 公式 (5) 我们记：

$$
C_{s,t} = w_{s,t}(\bar{x}_{s,t}) C_{s,t}^*
$$

其中
$$
\begin{equation}
C_{s,t}^* = \frac{f_j(\bar{x}_{s,t})}{p_{s,t}(\bar{x}_{s,t})} 
\end{equation}
$$

那么公式 (5) 可以重写为:
$$
\hat{I}_j^{\text{BDPT}} = \sum_{k=1}^{\infty} \sum_{s+t=k+1} C_{s,t}
$$
其中 $s,t \ge 0$。

**推导 $p_{s,t}$**。我们上面提过，生成一条路径的路径其过程和 Path Tracing 是差不多的，我们生成的下一个顶点取决于采样 BSDF（或其他方法） 发射的射线。 [Eric Veach. 1997][^4] 在其 8.2 节提到，路径积分框架下 Importance Sampling Monte Carlo 的因子的倒数是生成各个顶点的在面积测度下的概率密度的乘积。

举一个例子吧，对于一条 LDE 简单路径，对于具体策略 $(3,0)$ 我们会从光源采样一个顶点 $\mathbf{y}_0$ 其概率密度 $p_1^L = P_A(\mathbf{y}_0)$ （$P_A(\mathbf{y}_0)$ 可以是我们熟悉的在面积测度下的均匀采样，或是其他的）为了决定第二个顶点的位置我们需要我们在刚刚在光源上采样得到的顶点 $y_0$ 上采样一个方向，假设采样方向的概率密度函数为 $P_{\sigma}$ 我们将其转化为关于投影立体角测量 $P_{\sigma^{\perp}}(\mathbf{y}_0 \to \mathbf{y}_1)$ 那么得到 Diffuse 材质上 点 $\mathbf{y}_1$ 的概率密度为 $P_{\sigma^{\perp}}(\mathbf{y}_0 \to \mathbf{y}_1) G(\mathbf{y}_0 \leftrightarrow  \mathbf{y}_1)$ ，现在我们得到了两个顶点了，类似的第三个顶点 $\mathbf{y}_2$ 也就是相机上的顶点的概率密度为 $P_{\sigma^{\perp}}(\mathbf{y}_1 \to \mathbf{y}_2) G(\mathbf{y}_1 \leftrightarrow  \mathbf{y}_2)$，其中 $P_{\sigma^{\perp}}(\mathbf{y}_1 \to \mathbf{y}_2)$ 可以是采样 BSDF (如 余弦加权采样 或其他的) 综合得到则策略 $(3,0)$ 的概率密度为 $p_{3,0}$ 为:
$$
p_{3,0} = P_A(\mathbf{y}_0) \cdot P_{\sigma^{\perp}}(\mathbf{y}_0 \to \mathbf{y}_1) G(\mathbf{y}_0 \leftrightarrow  \mathbf{y}_1) \cdot P_{\sigma^{\perp}}(\mathbf{y}_1 \to \mathbf{y}_2) G(\mathbf{y}_1 \leftrightarrow  \mathbf{y}_2)
$$

接下来我们解释一下公式，并总结给出通用 $p_{s,t}$ 公式。

其实上面这个过程还是很直观的。在 [Akiyama Artichoke. 2026][^6] 与 [Eric Veach. 1997][^4] 都给出了从 $P_{\sigma}$ 转换到 $P_{\sigma^{\perp}}$ 需要乘以一个 $\cos \theta_{i}^{'}$ ，从立体角测度转到面积测度的转换因子是 $\cos \theta_o / r^2$。 $\cos\theta_{i}^{'}$ 其实就是 The Rendering Equation 中的 $(\omega_i,\mathbf{n})$ ，将其与测度转换因子组合起来并考虑 V 项就得到了 $G$ 项:
$$
G(\mathbf{x},\mathbf{x}') = V(\mathbf{x},\mathbf{x}') \frac{\cos (\theta_o) \cos (\theta^{'}_i)}{\|\mathbf{x}' - \mathbf{x}\|^2}
$$
所以对于某个点的在面积测度下的概率密度为:
$$
P_A(\mathbf{y}_i) = P_{\sigma^{\perp}}(\mathbf{y}_{i-1} \to \mathbf{y}_i) G(\mathbf{y}_{i-1} \leftrightarrow  \mathbf{y}_i) 
$$
其中 $P_{\sigma^{\perp}}$ 为从 $\mathbf{y}_{i-1}$ 到 $\mathbf{y}_i$ （上一点到这一点）的概率密度函数。可以是随机采样，也可以是采样 BSDF 等方法。

那么类似的，对于任意策略 $(s,t)$ 我们可能从光源子路径和相机子路径同时生成顶点，那么我们用 $p_i^L$ 和 $p_i^E$ 分别表示生成光源子路径和相机子路径前 $i$ 个顶点的概率：
$$
p_i^L = \left\{\begin{matrix}
 1 & i = 0\\
 P_A(\mathbf{y_0}) & i = 1\\
 P_{\sigma^{\perp}}(\mathbf{y}_{i-2} \to \mathbf{y}_{i-1}) G(\mathbf{y}_{i-2} \leftrightarrow  \mathbf{y}_{i-1}) p_{i-1}^L& i \ge 2
\end{matrix}\right.
$$
类似的对于相机子路径：
$$
p_i^E = \left\{\begin{matrix}
 1 & i = 0\\
 P_A(\mathbf{z_0}) & i = 1\\
 P_{\sigma^{\perp}}(\mathbf{z}_{i-2} \to \mathbf{z}_{i-1}) G(\mathbf{z}_{i-2} \leftrightarrow  \mathbf{z}_{i-1}) p_{i-1}^E& i \ge 2
\end{matrix}\right.
$$
那么对于任意一个路径 $\bar{x} = \mathbf{y}_0 \dots \mathbf{y}_{s-1} \mathbf{z}_{t-1} \dots \mathbf{z}_0$，其概率为：
$$
\begin{equation}
p_{s,t}(\bar{x}_{s,t}) = p_s^L p_t^E
\end{equation}
$$
由于乘法具有交换律，所以我们不用考虑顺序。

**推导 $w_{s,t}$**。好了我们现在已经知道了对于某条路径其 $p_{s,t}$ 怎么计算了，就差 $w_{s,t}$ 了，让我们继续吧。

实际上在我们知道如何计算 $p_{s,t}$ 后我们就有能力计算同一条路径 $\bar{x}$ 在不同策略 $(s,t)$ 下的概率 $p_{s,t}$ 了，然后我们将其带入 MIS 的公式就能算出 $w_{s,t}$ 了。对于长度为 $k$ 的路径、每个策略 $(s,t)$ 只抽取一个样本，则我们使用 平方 power heuristic $w_{s,t}$ 为:

$$
w_{s,t}(\bar x)=
\frac{p_{s,t}(\bar x)^2}
{\displaystyle\sum_{\substack{s',t'\ge 0\\s'+t'=k+1}}
p_{s',t'}(\bar x)^2}.
$$

若我们对长度固定为 $k$ 的路径，对策略 $(s,t)$ 采样 $N_{s,t}$ 个样本，有：

$$
w_{s,t}(\bar x) =
\frac{\bigl[N_{s,t}\,p_{s,t}(\bar x)\bigr]^2}
{\displaystyle
 \sum_{\substack{a,b\ge 0\\a+b=k+1}}
 \bigl[N_{a,b}\,p_{a,b}(\bar x)\bigr]^2}.
$$

比如对于 $k = 4$ 的路径，我们要计算策略 $(2,3)$ 的估计量，使用策略 $(2,3)$ 采样了 $4$ 条，使用策略 $(3,2)$ 采样了 $2$ 条 等等，那么分母是 $(4p_{2,3}(\bar{x}))^2$ 加 $(2p_{3,2}(\bar{x}))^2$ 再加上其它策略的条数和其概率密度，分子则是 $(4p_{2,3}(\bar{x}))^2$。

### 3.4 考虑 Russian Roulette

在 [生成一条路径](#32-生成一条路径) 中，我们用 Russian Roulette (RR) 决定是否继续延伸子路径。每一轮实际生成的子路径都有自己的长度。若我们统一在某个深度强制停止，且更长的路径仍有贡献，就会截掉那部分积分，导致有偏。引入 RR 能让其保证无偏。

**把存活概率计入路径 PDF。** 记上一节推导的、不含 RR 的密度为 $p^{(0)}_{s,t}(\bar{x})$。对于一条给定的路径，令 $R_{s,t}(\bar{x})$ 为按策略 $(s,t)$ 生成两个子路径前缀时，所有必须通过的 RR 检查的条件存活概率之积。没有执行 RR 的步骤相当于存活概率为 $1$。于是

$$
p^{\mathrm{RR}}_{s,t}(\bar{x}) =
p_{s,t}(\bar{x}) R_{s,t}(\bar{x}).
$$

**用包含 RR 的 PDF 计算 MIS 权重。** 沿用上一节的平方 power heuristic，令 $N_{s,t}$ 为策略 $(s,t)$ 的尝试次数。对长度为 $k$ 的同一条路径 $\bar{x}$，有

$$
w^{\mathrm{RR}}_{s,t}(\bar{x}) =
\frac{\bigl[N_{s,t}\,p^{\mathrm{RR}}_{s,t}(\bar{x})\bigr]^2}
{\displaystyle\sum_{\substack{a,b\ge 0\\a+b=k+1}}
\bigl[N_{a,b}\,p^{\mathrm{RR}}_{a,b}(\bar{x})\bigr]^2}.
$$

分母中每个策略都按照自己的子路径生成顺序计算存活概率。比如换成 $(3,2)$ 时，$\mathbf{x}_2$ 由光源端从 $\mathbf{x}_1$ 生成，所以要看光源侧的这一步是否执行 RR，以及它的存活概率是多少。

**把提前终止的贡献计为零。** 第 $m$ 次尝试得到的两条子路径分别有 $n_L$ 和 $n_E$ 个顶点。若 $n_L<s$ 或 $n_E<t$，这次就无法构造策略 $(s,t)$ 所需的前缀。令

$$
C^{\mathrm{RR}}_{s,t,m} =
\begin{cases}
\displaystyle
w^{\mathrm{RR}}_{s,t}(\bar{x}_{s,t,m})
\frac{f_j(\bar{x}_{s,t,m})}
{p^{\mathrm{RR}}_{s,t}(\bar{x}_{s,t,m})},
& n_L\ge s\ \text{且}\ n_E\ge t,\\[8pt]
0, & \text{否则}.
\end{cases}
$$

固定长度 $k$，先在每个策略内取平均，再把各策略相加：

$$
\widehat I^{\mathrm{RR}}_{j,k} =
\sum_{\substack{s,t\ge 0\\s+t=k+1\\N_{s,t}>0}}
\frac{1}{N_{s,t}}\sum_{m=1}^{N_{s,t}}C^{\mathrm{RR}}_{s,t,m}.
$$

平均的分母是总尝试次数 $N_{s,t}$，因为 RR 终止的尝试也贡献了一个 $0$。只要每条有贡献的路径仍能被至少一个参与策略以正密度生成，MIS 权重在这条路径上加起来仍然是 $1$。因此每个长度的估计量在期望上还原该长度的路径积分，再对 $k$ 求和就得到完整的 BDPT 估计量。

到这里恭喜你，你如果顺利的话你已经学完了 BDPT 的理论知识。现在我们解决实际实现问题，在 [生成一条路径](#32-生成一条路径) 我们提到了现实的计算复杂度问题，并且给出了预存储采样顶点的做法，所以基于这种方法我们可以优化一下我们的 $p_{s,t}$ 与 $w_{s,t}$ 。因为 $p_{s,t}$ 依赖于具体的路径生成方式，$w_{s,t}$ 依赖于 $p_{s,t}$ 并且 [Eric Veach. 1997][^4] 还给出了一种计算 $w_{s,t}$ 的便利方法。

### 3.5 减少计算量
在 [生成一条路径](#32-生成一条路径) 我们指出顶点我们是预计算好的，所以其生成 公式 (8) 用到的具体的那些乘起来的项也是固定的，以及我们观察一下 公式 (2) 它是我们估计量的分子并且对于每个顶点都有一个 $f_s$ 和 $G$ （$G$ 后续还能被分母的 $G$ 约掉）对于 $\mathbf{y}_0$ 和 $\mathbf{z}_0$ 对应一个 $L_e$ 和 $W_e$ ，所以不妨我们可以也把这些预计算存储起来。

我们把 公式 (7) 写成:

$$
C_{s,t}^{*} = \alpha_s^L \cdot c_{s,t} \cdot \alpha_t^E
$$

其中 $\alpha_s^L$ 取决于光源子路径，$\alpha_t^E$ 取决于相机子路径，$c_{s,t}$ 取决于连接边。

$\alpha_s^L$ 和 $\alpha_t^E$ 就是我们要预计算的，还记得我们推导 公式 (8) 的过程吗，根据 公式 (2) 我们把每个顶点的概率密度放到分母，$f_s$ 和 $G$ 放分子，我们就能得到:

$$
\alpha_i^L =
\begin{cases}
1 & i = 0\\[4pt]
\dfrac{L_e^{(0)}(\mathbf{y}_0)}{P_A(\mathbf{y}_0)} & i = 1\\[8pt]
\dfrac{f_s(\mathbf{y}_{i-3} \to \mathbf{y}_{i-2} \to \mathbf{y}_{i-1})\,\cancel{G(\mathbf{y}_{i-1}\leftrightarrow \mathbf{y}_i)}}{P_{\sigma^{\perp}}(\mathbf{y}_{i-2}\to \mathbf{y}_{i-1})\,\cancel{G(\mathbf{y}_{i-1}\leftrightarrow \mathbf{y}_i)}}\,\alpha_{i-1}^E & i \ge 2
\end{cases}
$$
同理对于:
$$
\alpha_i^E =
\begin{cases}
1 & i = 0\\[4pt]
\dfrac{W_e^{(0)}(\mathbf{z}_0)}{P_A(\mathbf{z}_0)} & i = 1\\[8pt]
\dfrac{f_s(\mathbf{z}_{i-3} \to \mathbf{z}_{i-2} \to \mathbf{z}_{i-1})\,\cancel{G(\mathbf{z}_{i-1}\leftrightarrow \mathbf{z}_i)}}{P_{\sigma^{\perp}}(\mathbf{z}_{i-2}\to \mathbf{z}_{i-1})\,\cancel{G(\mathbf{z}_{i-1}\leftrightarrow \mathbf{z}_i)}}\,\alpha_{i-1}^E & i \ge 2
\end{cases}
$$
对于:
$$
 c_{s,t} = 
\begin{cases}
 L_e(\mathbf{z}_{t-1} \to \mathbf{z}_{t-2}) & s=0\\ 
 W_e(\mathbf{y}_{s-2} \to \mathbf{y}_{s-1}) & t=0\\ 
 f_s(\mathbf{y}_{s-2}\to\mathbf{y}_{s-1}\to\mathbf{z}_{t-1}) G(\mathbf{y}_{s-1} \leftrightarrow \mathbf{z}_{t-1}) f_s(\mathbf{y}_{s-1}\to\mathbf{z}_{t-1}\to\mathbf{z}_{t-2})  & s > 0,t > 0  
\end{cases}
$$

其中 $c_{s,t}$ 不能预计算，取决于具体策略 $(s,t)$ 的连接点。

我们回顾 公式 (8) 并观察一下，对于 “相邻” 的策略 $(s+1,t-1)$、$(s,t)$、$(s-1,t+1)$ 其概率密度函数 $p_{s+1,t-1}$、$p_{s,t}$、$p_{s-1,t+1}$ 之中存在着很多相同的计算。这些重复的计算是非常没必要的，在我们计算具体的 $p_{s,t}(\bar{x})$ 值的时候，尤其是计算 $w_{s,t}$ 的时候我们需要多次计算 $p_{s,t}$。所以 [Eric Veach. 1997][^4] 给出了一种计算 $w_{s,t}$ 的便利方法，叫做相邻比值法，这是一种数学上的技巧，接下来我们介绍一下。

假设我们用策略 $(s,t)$ 生成了一条路径 $\bar{x} = \mathbf{y}_0 \dots \mathbf{y}_{s-1} \mathbf{z}_{t-1} \dots \mathbf{z}_0$ 我们想知道 策略 $(s+1,t-1)$ 生成相同的路径概率密度是多少，由于这两种策略的路径长度都一样，或者换句话说用的顶点都是一模一样的只是中间的连接边向相机方向移动了一格，所以顶点是属于相机子路径还是光源子路径对于我们研究的问题不重要，甚至考虑这个问题还会加大我们解释的难度，所以我们忽略这个问题，把顶点表示为 $\bar{x} = \mathbf{x}_0 \dots \mathbf{x}_k$。

为了方便我们解释，我们回顾一下 公式 (8)，我们引入 $q_{a \to b}$ 表示 $p_i^L$ 中的具体某一项，$q_{b \gets a}$ 表示 $p_i^E$ 中的具体某一项 $a < b$。我们的 $p_i^L$ 可以表示为：

$$
p_s^L = P_A(\mathbf{y}_0) q_{0 \to 1} \dots q_{s-2 \to s-1}
$$

其中:

$$
q_{i-1 \to i} = P_{\sigma^{\perp}}(\mathbf{y}_{i-1} \to \mathbf{y}_{i}) G(\mathbf{y}_{i-1} \leftrightarrow  \mathbf{y}_{i})
$$

同理
$$
p_s^L =  q_{t-1 \gets t-2} \dots q_{1 \gets 0} P_A(\mathbf{z}_0)
$$
其中:
$$
q_{i \gets i-1} = P_{\sigma^{\perp}}(\mathbf{z}_{i-1} \to \mathbf{z}_{i}) G(\mathbf{z}_{i-1} \leftrightarrow  \mathbf{z}_{i})
$$

则 公式 (8) 可以写成:
$$
p_{s,t}(\bar{x}_{s,t}) = P_A(\mathbf{y}_0) q_{0 \to 1} \dots q_{s-2 \to s-1}q_{t-1 \gets t-2} \dots q_{1 \gets 0} P_A(\mathbf{z}_0)
$$

所以对于某个策略 $(s,t)$ 生成了一条路径 $\bar{x_{s,t}} = \mathbf{x}_0 \dots \mathbf{x}_k$ ，其连接点位于 $s-1$ 和 $s$ 其概率密度为:
$$
p_{s,t}(\bar{x}_{s,t}) = P_A(\mathbf{x}_0) q_{0 \to 1} \dots q_{s-2 \to s-1} q_{s \gets s+1}q_{s+1 \gets s+2} \dots q_{k-1 \gets k} P_A(\mathbf{x}_k)
$$
我们再对策略 $(s+1,t-1)$ 使用同一路径不过把连接边向相机那边移动一格，其连接点位于 $s$ 和 $s+1$，其概率密度为:
$$
p_{s+1,t-1}(\bar{x}_{s+1,t-1}) = P_A(\mathbf{x}_0) q_{0 \to 1} \dots q_{s-2 \to s-1} q_{s-1 \to s} q_{s+1 \gets s+2} \dots q_{k-1 \gets k} P_A(\mathbf{x}_k)
$$

把这两个式子相除，其他相同的部分全部约掉就剩下：
$$
\frac{p_{s+1,t-1}(\bar{x}_{s+1,t-1})}{p_{s,t}(\bar{x}_{s,t})} = \frac{q_{s-1 \to s}}{q_{s \gets s+1}}
$$

类似的对于其他策略 $(s+2,t-2)$ 我们可以类似这么做：
$$
\frac{p_{s+2,t-2}(\bar{x}_{s+2,t-2})}{p_{s,t}(\bar{x}_{s,t})} = \frac{p_{s+2,t-2}(\bar{x}_{s+2,t-2})}{p_{s+1,t-1}(\bar{x}_{s+1,t-1})} \frac{p_{s+1,t-1}(\bar{x}_{s+1,t-1})}{p_{s,t}(\bar{x}_{s,t})}
$$
即我们只需要在 $(s+1,t-1)$ 的基础上再向相机方向移动一格，对 $(s+1,t-1)$ 做一次同样的操作。这种方法减少了计算量加速了 $w_{s,t}$ 的计算。

**考虑 RR 后的 MIS 权重**。上面我们算的是暂未计入 RR 的路径密度比。还记得 [3.4](#34-考虑-russian-roulette) 中的 $p^{\mathrm{RR}}_{s,t}(\bar{x})=p^{(0)}_{s,t}(\bar{x})R_{s,t}(\bar{x})$ 吗？当我们把切分从 $(s,t)$ 移到 $(s+1,t-1)$ 时，光源前缀多生成一个顶点，相机前缀少生成一个顶点。两种策略需要通过的 RR 检查也可能不同，所以相邻比值变成

$$
\frac{p^{\mathrm{RR}}_{s+1,t-1}(\bar{x}_{s+1,t-1})}{p^{\mathrm{RR}}_{s,t}(\bar{x}_{s,t})}=\frac{p_{s+1}^L p_{t-1}^E}{p_s^L p_t^E}\frac{R_{s+1,t-1}(\bar{x})}{R_{s,t}(\bar{x})}
$$

这里的 $p_i^L$ 和 $p_i^E$ 沿用 [3.3](#33-推导概率密度与-mis-权重) 的前缀密度，RR 的存活概率单独放在 $R$ 里。比如 Fig.4 中，从 $(2,3)$ 移到 $(3,2)$ 时，$\mathbf{x}_2$ 改由光源侧生成。如果原来从 $\mathbf{x}_3$ 生成 $\mathbf{x}_2$ 前要通过 RR，而光源侧的这一步不做 RR，那么计算比值时就要除以原来那一步的存活概率。两边共有的前缀所用的存活概率也会约掉。

最后回到 [3.4](#34-考虑-russian-roulette) 的平方 power heuristic。把分子和分母同时除以 $\bigl[N_{s,t}p^{\mathrm{RR}}_{s,t}(\bar{x})\bigr]^2$，我们就得到

$$
w^{\mathrm{RR}}_{s,t}(\bar{x})=
\frac{1}{
\displaystyle\sum_{\substack{a,b\ge 0\\a+b=k+1\\N_{a,b}>0}}
\left(
\frac{N_{a,b}}{N_{s,t}}\,
\frac{p^{\mathrm{RR}}_{a,b}(\bar{x})}{p^{\mathrm{RR}}_{s,t}(\bar{x})}
\right)^2
}
$$

每种策略的尝试次数相同时，$N_{a,b}/N_{s,t}$ 就是 $1$。这样我们沿着同一条 $\bar{x}$ 算出相对密度，就能得到包含 RR 的 MIS 权重，最后用它乘上这条样本的未加权贡献 $f_j(\bar{x})/p^{\mathrm{RR}}_{s,t}(\bar{x})$。

## BDPT 的局限性
BDPT 对于多种室内场景（无论是否具有强间接光照）都是一种有效的渲染算法。该算法是无偏的，并且支持与标准路径追踪相同范围的几何形状和材质。Fig.6. 展示了相同时间下 BDPT 以更少的采样率获得了更好的图形质量。
<p align="center">
<img src="/images/new/2026-11/25-bdpt/6.png" width="75%">
<br>
 Fig.6. 
</p>

另一方面 BDPT 的是有局限性的，对于一格大场景，如果光源距离房间很远，那么大多数光源子路径会从距离正在渲染的场景部分很远的一个房间里的光源开始，因此不会产生贡献。BDPT 对 Caustics 有帮助，但面对 LS+DS+E 这类路径依然很吃力，这是双向采样局限，通常需要引入顶点合并如 VCM 等其他技术来辅助解决。除此之外，BDPT 的计算时间与内存开销比 PT 大很多，并且 BDPT 的实现复杂度也是比 PT 大很多。


[^1]:[Eric Veach and Leonidas J. Guibas.  1994 Bidirectional Estimators for Light Transport](https://www.cs.jhu.edu/~misha/ReadingSeminar/Papers/Veach94.pdf)
[^2]:[Eric P Lafortune and Yves D Willems. 1993 BIDIRECTIONAL PATH TRACING](https://graphics.cs.kuleuven.be/publications/BDPT/BDPT_paper.pdf)
[^3]:[Eric Veach. Leonidas J. Guibas. 1995 Optimally Combining Sampling Techniques for Monte Carlo Rendering](https://dl.acm.org/doi/10.1145/218380.218498)
[^4]:[Eric Veach. 1997 ROBUST MONTE CARLO METHODS FOR LIGHT TRANSPORT SIMULATION](https://graphics.stanford.edu/papers/veach_thesis/thesis.pdf)
[^5]:[James T. Kajiya. 1986 The Rendering Equation](https://dl.acm.org/doi/epdf/10.1145/15886.15902)
[^6]:[Akiyama Artichoke. 2026 TDSG 路径积分推导](https://tds-graphics.github.io/TDS-Graphics-Website/blog/2026/11/16/cg/PathIntegral/)
[^7]:[Henrik Wann Jensen. 1996 Global Illumination using Photon Maps](https://graphics.stanford.edu/~henrik/papers/ewr7/egwr96.pdf)
[^8]:[Akiyama Artichoke. 2026 TDSG Reading Global Illumination using Photon Maps](https://tds-graphics.github.io/TDS-Graphics-Website/blog/2026/09/29/cg/PhotonMapping)