+++
title = "【GE】游戏引擎渲染器 | FrameGraph"
date = "2026-12-08"
draft = false
tags = ["Game Engine"]
categories = ["软件架构"]
+++

> 本文适合有实时渲染器开发基础的人阅读。如果你对实时渲染器架构不太了解可以阅读 [【GE】游戏引擎渲染器 | 基础架构](https://blog.cglab.top/posts/new/2026-12/1-GERendererArchitecture.html) 这篇文章。除此之外如果你熟悉现代图形 API 的话那就更好了。


在实时渲染器中，渲染一副画面通常需要让待渲染数据经过由多道 工序/步骤 组成的“流水线”才能将最终图像呈现出来。例如简单的 Deferred Rendering 渲染架构有这些步骤： Shadow Pass -> G-Buffer Pass -> Lighting Pass -> Post-Processing Pass 。通常这些“流水线”叫做 `Pipeline` （注意区分硬件层面的 Rendering Pipeline）或者 `Render Path` ，这些步骤叫做 `Render Pass`。

根据上面这个简单的例子来说可能会误让你认为一个 `Render Path` 其 `Render Pass` 是线性关系的，但对于一个极其成熟、功能非常完善、支持各种渲染效果的渲染器来说其 `Render Pass` 通常是非线性的，如 图 1。

<p align="center">
<img src="/images/new/2026-12/02-GEFrameGraph/1.png" width="45%">
</br>
<text>图 1. 2017 年 EA Frostbite 引擎渲染器中的 Render Path</text>
</p>

不难发现 `Render Pass` 之间构成偏序关系（原谅我学离散数学学魔怔了，对于初学的你来说只需要知道存在先后依赖就行了），而想要在计算机代码中不使用数据结构的情况下管理好这种偏序关系是一件非常困难的，写各种 if-else 交织在一起，程序员维护起来非常困难。

所以处理这难以维护的结构在 GDC 2017 上 EA 的 Frostbite 引擎团队的 Yuriy O'Donnell 发表了演讲《FrameGraph: Extensible Rendering Architecture in Frostbite》，首次在 AAA 级游戏引擎中系统中使用了 **Frame Graph**（又叫 Render Graph） 这一**数据结构**为核心的组织架构。Frame Graph 通过有向无环图 (DAG) 来描述 Pass 与资源之间的读写依赖关系，不仅能自动梳理执行顺序和复用中间缓冲，还能在构建阶段剔除对最终画面没有贡献的无用 Pass。

在 Frostbite 在 2017 年提出 Frame Graph 这一结构后，各大引擎和渲染框架纷纷引入该结构。

- 在 Unreal Engine 中叫做 Render Dependency Graph
- 在 Unity 中叫做 Render Graph
- 在 Filament 中叫做 Frame Graph
- 在 [Vulcal Enegine](https://github.com/Virtual-Graphics/VulcalEngine) 中叫做 Frame Graph

由此可见该结构是多么的受界内人士欢迎。

这篇文章将会聚焦 Frame Graph 的结构进行介绍，而不是某个引擎的具体实现。这篇文章的大致结构长这样：

1. Frame Graph 
    1. 为什么需要 Frame Graph 
    2. 什么是 Frame Graph
2. 实现一个简单的 "Frame Graph"

我们将在 Section 1 中介绍 Frame Graph，具体的我们会在 Section 1.1 中解释为什么需要 Frame Graph，没有 Frame Graph 的世界是什么样子的，Frame Graph 解决了什么。在 Section 1.2 中我们将详细的介绍 Frame Graph 的中具体的结构。最后我们会给出一个 Frame Graph 结构的简单实现，需要提前说明的是，这个实现并不能代表工业界的具体实现，并且这个实现也没有使用真实的 Graphic API 。