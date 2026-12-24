+++
title = "【GE】游戏引擎渲染器 | 基础架构"
date = "2026-12-01"
draft = false
tags = ["Game Engine"]
categories = ["软件架构"]
+++

身为一个游戏引擎开发者，我想我应该分享一些游戏引擎相关的知识，于是我就又开了一个系列，这个系列就是 Game Engine series !!!!! 

她终于来了，我的 Felina。在这个系列中我会介绍游戏引擎中的一些模块的架构设计。当然不同游戏引擎中的模块的架构是不一样的，我们的文章会以 [Vulcal Engine](https://github.com/Virtual-Graphics/VulcalEngine) 的架构为蓝本进行编写。

第一篇文章我打算以渲染器开始。 

这篇文章以**初识**为标题这意味着，你不需要对渲染器有任何了解，但要求你拥有一些 C++ 和图形学基础，我们主要是介绍渲染器的流程不会介绍其设计细节。



## 渲染器
**渲染**是一种操作，一句话概括就是：将虚拟场景生成为图片/图像的操作。

那么什么是虚拟场景呢？虚拟场景就是以数学抽象模型为基础在计算机内存中搭建的数据模型。
- 比如利用三维空间中的球面方程在计算机中表示虚拟场景中的球。
- 使用基本的三角形作为基础在计算机中用三角形的顶点关系拼接出场景中所有的网格模型。

进行渲染操作的软件就叫 **渲染器** 或者 **渲染引擎** ，通常分为两类：

- 离线渲染器：高度真实的照片级图像生成器（就像你在现实世界中拍照的照片）优先考虑生成的图片质量，其次是生成图片所需要的时间。

- 实时渲染器：快速生成图片的生成器，能够快速的渲染图片。优先考虑生成的图片速度，其次是图片的质量。通常实时渲染器需要在 $33.33ms$、$16.67ms$、$8.33ms$ （分别对应 30 FPS、60 FPS、120 FPS） 内生成一张图片才能称其为实时渲染器。

### 渲染器架构
进行渲染操作的软件就叫渲染器，那么渲染器就需要将虚拟场景生成为图片。也就是输入一个虚拟场景输出一张图片。

<p align="center">
<img src="/images/new/2026-12/01-GERendererArchitecture/1.png" width="50%">
</p>

最简单的我们可以设计这么一个接口：
```cpp
const Image& Renderer::render(const Scene& scene);
```

实时渲染器和离线渲染器的区别就在于 `render` 的实现。这篇文章我们不探讨具体的实现，实现这部分内容我们放到后面的文章再介绍。

我们都知道在现实世界中拍一张照片需要一个相机，相机的空间姿态决定了我们拍出来的照片。在渲染器中也是一样的，我们需要在虚拟场景中定义相机，然后渲染器通过这一相机的视角渲染出来一张图片。

通常来说场景中可以存在多个相机，那么我们需要选择出一个决定“拍照”也就是作为渲染视角的相机。

通常我们可以这么做：
```cpp
Camera Scene::get_prime_camera() const;

const Image& Renderer::render(const Scene& scene, const Camera& camera);
```

或者我们可以保持单一 `Scene` 参数，在 `render` 内部获取 `prime camera` 也可以。

在 `Scene` 中我们需要保存虚拟场景中所有的对象。我们可以这么设计：
```cpp
class Scene {
public:
    void create_object(const ObjectCreateInfo& info);
    void destroy_object(const ObjectID& id);
    const std::vector<Object>& get_objects() const;

    Camera get_prime_camera() const;
private:
    std::vector<Object> objects_;
}

```

无论怎么设计，你只需要知道渲染器就是将虚拟场景转换为图片的就够了。

严格意义上来说场景不算渲染器中的一部分，所以为了解耦合，我们通常不会直接将场景传递给渲染器，而是在渲染器内部定义好渲染器能够看懂的渲染对象数据，然后场景使用渲染器定义的数据进行构建，或者通过一个转接层将场景自己定义的数据转化为渲染器能够看懂的数据，但大致结构就是这样了。一般在大型软件中才有必要这么做，小型渲染器保持高耦合通常是更好的做法。下面我们会深入游戏引擎渲染器，看看游戏引擎渲染或者说实时渲染器的具体架构。

## 游戏引擎渲染器


### RHI
游戏引擎渲染器大多是实时渲染器，而实时渲染主要依靠 GPU 来完成海量像素和顶点的并行计算。但我们在编写渲染器的时候，通常是在 CPU 上编程，并不能直接靠一段普通 CPU 代码去操控 GPU 硬件。为了在 CPU 侧指挥 GPU 工作，我们需要借助 图形 API（如 Vulkan、DirectX 12、Metal、OpenGL等）。我们在 CPU 上调用图形 API 来提交数据和绘制指令，再由显卡驱动将这些调用翻译成 GPU 能够执行的底层指令，最终交给 GPU 渲染出画面。（至于真正跑在 GPU 上的逻辑，通常会写成 Shader 程序。）

所以游戏引擎的渲染器是构建在图形 API 之上的。不同操作系统所支持的图形 API 通常不同：Windows 支持 DirectX 12、Vulkan 和 OpenGL；Linux 支持 Vulkan 和 OpenGL；macOS 支持 OpenGL 和 Metal。游戏引擎希望自身或游戏能够在所有目标操作系统上运行，因此在编写渲染器时，需要支持所有目标平台对应的图形 API。我们通常不会为每种图形 API 分别编写一份代码，而是通过一种统一接口对这些图形 API 进行封装，这一层封装称为 RHI。

### Render Path
通过 RHI 屏蔽底层图形 API 的差异后，渲染器内部还需要决定“具体怎么把这一帧画出来”——这就是 渲染路径 (Render Path) 的职责，在有些引擎中也叫 Render Pipeline ，不过为了与硬件层面的渲染管线概念区分开，这里统一叫 Render Path。你可以把它理解成渲染器如何画一张图的工作流：同样输入一个场景和相机，不同的渲染路径会采用不同的组织方式来计算光照、处理材质和输出画面，最终的视觉效果和性能表现也会有所差异。

常见的渲染路径包括：
- Forward Rendering（前向渲染）：逐个物体计算光照，对半透明物体友好，但大量光源时开销会上升。
- Deferred Rendering（延迟渲染）：先把几何与材质信息写进缓冲再统一算光照，适合多光源场景，但对半透明和硬件抗锯齿不够友好。
- Ray Tracing（光线追踪）：通过追踪光线计算反射、阴影和全局光照，画质上限高，但对算力要求也更高。

在不同的渲染路径中都有多个步骤，也就是画一张图我们会有多个不同的步骤，这其中的步骤我们称为 pass，每个 pass 往往对应一组绘制或计算任务，把前一阶段的结果传给下一阶段。比如先通过 Shadow Pass 把结果写入 Shadow Map，再在 Light Pass 中结合 Depth Map 计算光照，最后把渲染结果交给 Post-processing Pass 做后处理，输出最终图像。

### Frame Graph 
在渲染路径中，我们通过一个个 Pass 来编排渲染步骤。但当 Pass 越来越多、条件分支越来越复杂时，靠手写 if-else 去维护各个 Pass 之间的输入输出与执行顺序会变得非常困难，也容易出错。

<p align="center">
<img src="/images/new/2026-12/01-GERendererArchitecture/2.png" width="70%">
</p>

所以在 GDC 2017 上 EA Frostbite 引擎团队的 Yuriy O'Donnell 发表了演讲《FrameGraph: Extensible Rendering Architecture in Frostbite》，首次在 AAA 级游戏引擎中系统阐述了 **Frame Graph**（又叫 Render Graph） 架构。Frame Graph通过有向无环图（DAG）来描述 Pass 与资源之间的读写依赖关系，不仅能自动梳理执行顺序和复用中间缓冲，还能在构建阶段剔除对最终画面没有贡献的无用 Pass。

通过 Frame Graph 只要声明每个 Pass 读什么资源、写什么资源，Frame Graph 就能在构建期自动推断出执行顺序，不用手动写大量分支判断。并且对于渲染一张图时需要使用的 GPU 短生命周期资源（通常只保留一帧，这一帧结束后资源通常就被销毁了）是由 Frame Graph 管理的，这么做的好处是能做到资源复用，可以节省显存和传输带宽。

### Renderer
前面我们聊到了 RHI 负责抹平不同图形 API 的差异，渲染路径决定了怎么把一帧画出来，Frame Graph 负责管理 Pass 依赖与短生命周期资源。那么我们还需要一个调度中心来组织调控 Pass 的启停、管理多帧生命周期、与外界交互、管理渲染资源、执行命令提交等等，这些任务就是 Renderer 的职责了。当然，其中的一些内容可以再交给其他子模块，比如用 Frame Manager 专门管理 Frame 相关的事务，用 Resource Manager 管理渲染资源，再由 Renderer 统筹这些对象。

前面我们提到了大型渲染器不会直接依赖具体的场景，而是会将场景与渲染器解耦。我们希望渲染器是一个独立的、低耦合的模块，为此可以定义一个数据包：渲染器接收这个数据包，处理包内的数据进行渲染。外部程序只需要将待渲染的数据转换成我们约定好的数据包，再交给渲染器即可。比如在游戏引擎中，场景里可渲染对象绑定的 Mesh、Material 等数据通常来自外部文件（如 OBJ 等），引擎会通过 Asset Pipeline 将外部资源加载为 Asset System 定义的数据格式；如果我们想渲染这些数据，就需要通过一个中间层把 Asset System 的格式转换成渲染器约定好的数据包格式。这个数据包有点像编译流程里的 IR，而负责转换的组件在 Vulcal Engine 中叫做 Extractor。

通常实时渲染器不会渲染场景中的所有物体，所以我们通常在真正交给各 Pass 录制绘制命令前，渲染器通常还会结合当前相机进行 Frustum Culling（视锥体剔除）与 Occlusion Culling（遮挡剔除）剔除掉我们不可见的物体，并对可见物体按材质或深度做排序，以此减少无效绘制和状态切换（我们后续详细介绍）。

串起来看，这一帧的流转大致是这样的：外部资产经由 Asset Pipeline 进入 Asset System，场景中的对象引用 Asset System 中的资源，如果我们要渲染一个场景，再由 Extractor 打包成约定数据包交给 Renderer；Renderer 协调 Frame Manager、Resource Manager、渲染路径与 Frame Graph 安排各个 Pass 的执行，最终通过 RHI 录制并提交命令，完成画面输出。

### Resource Manager
当 Extractor 把数据包传递给 Renderer 后，如果我们不对数据包中的一些 GPU 数据进行缓存，每帧都重新往 GPU 上传、重新创建一遍，实时渲染器就会变得一卡一卡的。因此，我们需要通过 Resource Manager 来统一管理和缓存这些资源。

在 Extractor 把数据包送进来后，许多 Mesh、Texture、Shader 变体和管线状态在多帧之间是高度复用的，不可能每一帧都重新上传或重新创建。通过缓存机制（通常由 Resource Manager 或对应子系统维护），渲染器可以在提交前快速命中已有的 GPU 资源，减少重复上传和创建开销，只对新增或发生变化的资源做更新。前面我们在 [Frame Graph](#frame-graph) 中提到，Frame Graph 负责管理当前帧的短生命周期资源；与之不同，Resource Manager 主要管理跨帧持久性资源，让高频复用的 GPU 数据在多帧间平稳流转。

### Frame Manager
在 [Renderer](#renderer) 中我们提到了 Frame Manager ，这里我们简单介绍一下。实时渲染需要快速地持续输出画面，在 OpenGL 时代显卡驱动帮你做了大量的同步和资源版本管理；但在 Vulkan 和 DX12 时代，这些控制权全部交还给了开发者控制。我们都知道 CPU 和 GPU 是可以并发的，我们可以让 GPU 在渲染上一帧的时候，CPU 准备下一帧所需的内容，如果不这么做我们让 CPU 每次都等 GPU 完成后再让 CPU 准备下一帧就会浪费时间。所以在现代图形渲染器中通常我们会设计一个多帧并行（Frames in Flight）的结构，而 Frame Manager 就是为了把这些琐碎且极易出错的并发、同步与每帧临时分配而生的。


## 总结
到这里，我们就算一起把游戏引擎渲染器的简单架构过了一遍。


<p align="center">
<img src="/images/new/2026-12/01-GERendererArchitecture/3.png" width="100%">
</p>

在接下来的 Game Engine 系列文章中，我会继续以 Vulcal Engine 为蓝本，逐个拆解这些模块的具体设计与实现——比如 RHI 是如何做跨平台抽象的、Frame Graph 又是怎么构建依赖图并做资源复用的。我们下篇见！