+++
title = "【CG|GE】游戏引擎渲染器 | FrameGraph"
date = "2026-12-08"
draft = true
tags = ["Game Engine"]
categories = ["软件架构"]
+++

> 本文适合有实时渲染器开发基础的人阅读。如果你对实时渲染器架构不太了解可以阅读 [【GE】游戏引擎渲染器 | 基础架构](https://blog.cglab.top/posts/new/2026-12/1-GERendererArchitecture.html) 这篇文章。除此之外如果你熟悉现代图形 API 的话那就更好了。


在实时渲染器中，渲染一副画面通常需要让待渲染数据经过由多道 工序/步骤 组成的“流水线”才能将最终图像呈现出来。例如简单的 Deferred Rendering 渲染架构有这些步骤： Shadow Pass -> G-Buffer Pass -> Lighting Pass -> Post-Processing Pass 。通常这些“流水线”叫做 `Pipeline` （注意区分硬件层面的 Rendering Pipeline）或者 `Render Path` ，这些步骤叫做 `Render Pass`。

根据上面这个简单的例子来说可能会误让你认为一个 `Render Path` 其 `Render Pass` 是线性关系的，但对于一个极其成熟、功能非常完善、支持各种渲染效果的渲染器来说其 `Render Pass` 通常是非线性的，如 图 1。

<p align="center">
<img src="/images/new/2026-12/02-GEFrameGraph/1.png" width="45%">
<br>
<text>图 1. 2017 年 EA Frostbite 引擎渲染器中的 Render Path</text>
</p>

不难发现 `Render Pass` 之间构成偏序关系（原谅我学离散数学学魔怔了，对于初学的你来说只需要知道存在先后依赖就行了），而想要在计算机代码中不使用数据结构的情况下管理好这种偏序关系是一件非常困难的，写各种 if-else 交织在一起，程序员维护起来非常困难。

所以为了处理这难以维护的结构在 GDC 2017 上 EA 的 Frostbite 引擎团队的 Yuriy O'Donnell 发表了演讲《FrameGraph: Extensible Rendering Architecture in Frostbite》，首次在 AAA 级游戏引擎中系统中使用了 **Frame Graph**（又叫 Render Graph） 这一**数据结构**为核心的组织架构。Frame Graph 通过有向无环图 (DAG) 来描述 Pass 与资源之间的读写依赖关系，不仅能自动梳理执行顺序和复用中间缓冲，还能在构建阶段剔除对最终画面没有贡献的无用 Pass。

在 Frostbite 在 2017 年提出 Frame Graph 这一结构后，各大引擎和渲染框架纷纷引入该结构。

- 在 Unreal Engine 中叫做 Render Dependency Graph
- 在 Unity 中叫做 Render Graph
- 在 Filament 中叫做 Frame Graph
- 在 [Vulcal Enegine](https://github.com/Virtual-Graphics/VulcalEngine) 中叫做 Frame Graph

由此可见该结构是多么的受界内人士欢迎。

这篇文章将会聚焦 Frame Graph 的结构进行介绍，而不是某个引擎的具体实现。这篇文章的大致结构长这样：

1. [Frame Graph](#frame-graph) 
2. [实现一个简单的 "Frame Graph"](#实现一个简单的-frame-graph)


## Frame Graph
Frame Graph 是一种渲染调度架构。它将每一帧中的各个 `Render Pass` 与中间纹理/缓冲区资源组织为有向无环图（DAG），由 Frame Graph Compiler 自动完成依赖分析、无用通道裁剪、资源复用、自动插入 Barrier。

我们使用 图 2. 中的例子来介绍一下 Frame Graph。这个例子中 Depth Pass 先渲染不透明物体的深度信息保存在 Depth Buffer 中; G-Buffer Pass 读取该 Depth Buffer 利用硬件 Early-Z 剔除被遮挡的像素，随后输出多张 Render Target（G-Buffer），其中存放 Lighting Pass 需要使用的信息；Lighting Pass 读取 G-Buffer 根据其保存的信息进行着色，将着色结果保存到 Ligthing Buffer 随后将其交给 Post-Processing Pass 处理后保存到 Backbuffer 随提交给 Swapchain 进行呈现。 

<p align="center">
<img src="/images/new/2026-12/02-GEFrameGraph/2.png" width="45%">
<br>
<text>图 2. Deferred Rendering Example</text>
</p>

首先我们看看不使用 Frame Graph 的时候 图 2. 中这个 Render Path 的会有哪些问题。

**长期持有 GPU 资源，浪费显存**。我们需要在初始化或分辨率变化时统一创建/更新 Depth Buffer、Gbuffer 1/2/3、Lighting buffer 对应的纹理 GPU 资源。例如 Gbuffer 1/2/3 在 Lighting 结束后不再被读取，理论上可进行内存复用。而在非 Frame Graph 架构中这种资源生命周期管理通常由程序员管理，如果管理的不恰当很容易出现问题。

**硬编码执行顺序与控制流开关**。渲染主循环会按固定顺序调用各个 Pass 函数（如 RenderDepth()、RenderGBuffer()、RenderLighting()、RenderPost()、Present()）。如果某个 Pass 可选，通常靠 if 判断。只要 Pass 一多，代码变成复杂的条件分支，且很难跳过不需要的 Pass。

**手动编写 Barrier 状态、布局转换**。由于 GPU 是高度并行的，在现代显示图形 API 中，为了保证任务的顺序，需要在对应的位置插入 Barrier 同步原语。Depth pass 写完 Depth Buffer 后，在 Gbuffer pass 前确保深度写入完成并切换到对应读取状态；Gbuffer pass 写入 Gbuffer 1/2/3 后，在 Lighting 读取前需要插入内存屏障与图像布局转换（如从 Color Attachment 转为 Shader Read-Only）；



## 实现一个简单的 "Frame Graph"
在这一节中我们会给出一个 Frame Graph 结构的简单实现，需要提前说明的是，这个实现并不能代表工业界的具体实现，并且这个实现也没有使用真实的 Graphic API 。