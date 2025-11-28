---
date: 2026-11-15
authors:
  - AkiKurisu
categories:
  - Unity
---

# Unity URP实时光线追踪实践

<!-- more -->

2026 年的今天，实时光追技术已经不只是光追反射、光追阴影这些传统光追香饽饽。

例如今年的 GDC 和 GTC 上，相信很多人都刷到过卡普空《生化危机：安魂曲》中使用 DLSS 的效果对比图（参见 [英伟达](https://developer.nvidia.com/blog/nvidia-rtx-innovations-are-powering-the-next-era-of-game-development/)和[微软](https://devblogs.microsoft.com/directx/directx-gdc-2026/)的分享）。

基于 DLSS RR（Ray Reconstruction）的实时路径追踪和基于 DLSS NR（Neural Rendering）的神经渲染革新了游戏行业对于传统光追和传统光栅的认知（无论是质量还是门槛上）。

![《生化危机：安魂曲》DLSS 5 Off / On 效果对比](../../../assets/images/2026-11-15/dlssnr-compare.jpg)


笔者去年年底开发了一个 URP 下的高质量渲染插件，详见文章 [《IllusionRP：Unity URP高质量渲染开发实践》](https://zhuanlan.zhihu.com/p/1978425877839761874)。在今年升级到了 Unity 6 和 RenderGraph，详见 [《将IllusionRP升级到Unity6》](update-illusionrp-to-rendergraph.md)。

因此笔者想到，我们是否可以在 IllusionRP 中集成实时全局光照（RTGI）和实时路径追踪呢？这给我带来不少动力与好奇，本篇文章就针对笔者在 Unity URP 中实现实时光线追踪、实时路径追踪过程中遇到的坑点、决策以及沉淀进行分享。

![示例](../../../assets/images/2026-11-15/banner.jpg)

## 一步步试错

上一期 IllusionRP 的文章末尾我们提到了如今 AI 大大提高了我们的生产力。早期 IllusionRP 的大量 Features 都是我一个个手搓、迁移过来的，现在完全可以让 AI 按同样的工作流和方法论来做，甚至做得更好。

但笔者认为，AI 虽然能够加速我们的实现，外包我们的思考，却无法减少我们的理解。

下面的故事将阐释这一点。

### RTXPT —— 渲染插件方案

在经过一些 Research 后，笔者发现 B 站大佬 Kuan-Mi 宽米的 [UnityPathTracing](https://github.com/Kuan-Mi/UnityPathTracing) 项目已经几乎实现了我们目标的全部效果，包括 ReSTIR GI 和实时路径追踪。

![UnityPathTracing 项目实时路径追踪效果](../../../assets/images/2026-11-15/kuanmi-pt.png)

如图可见效果非常好，它使用了 [NVIDIA RTXPT](https://github.com/NVIDIA-RTX/RTXPT) 的路径追踪实现，配合 Native Rendering Plugin、自带新版 DXC 和 D3D12 Agility SDK，接入 Unity 原生接口尚未直接暴露的底层能力。

> 这里的 Native Rendering Plugin 起到了桥梁作用：Unity 提供场景数据，C++ 插件通过 D3D12 绑定资源、提交命令，由 GPU 执行 RTXPT 的 Shader，将结果写入 Unity 后续使用的纹理。这样便能将 RTXPT 的渲染逻辑接入 Unity。

但 IllusionRP 准备按此法接入时，问题来了：参考项目会将 Unity 材质转成一份路径追踪侧的材质数据，再交给 GPU，并不依赖 Unity 的 Shader 来计算表面函数。

如果只是标准 PBR 参数，这种转换很方便。可 IllusionRP 除了 Lit，还有 Skin（皮肤）、Hair（头发）和 Fabric（布料），项目里更有不少通过 ASE 模板生成的 Shader。照这个方式扩展下去，岂不是要在光追侧再维护一套材质系统？

于是笔者看向了 Unity 原生的实现方案：HDRP 的 Path Tracing。

### RayTracingShader —— Unity 原生方案

既然材质是问题，那还是看看熟悉的 HDRP。IllusionRP 的很多功能本来就从 HDRP 迁移而来，材质模型和入口也比较接近，继续照葫芦画瓢似乎顺理成章。

不过经过调研发现 HDRP 除了没有实时路径追踪的 Stable Planes 链路（只有一个 Reference 的逐帧累积链路）外，更关键的是它使用传统的 RayTracingShader 调度。

这块稍微解释下 SBT（Shader Binding Table）的问题。它可以理解为一张索引表，告诉 GPU：射线命中某个物体后，该调用哪组 Hit Shader，以及使用哪些材质资源。下面是其中一条记录的结构：

![SBT 中一条 Shader Record 的结构](../../../assets/images/2026-11-15/shader-binding-table.png)

*图片来源：[NVIDIA：Introduction to NVIDIA RTX and DirectX Ray Tracing](https://developer.nvidia.com/blog/introduction-nvidia-rtx-directx-ray-tracing/#shader_tables)。*

而在 Unity 的原生调度路径中，每次 dispatch 前还需要为加速结构中的实例准备对应的 Hit Groups 和资源绑定。也就是说，光追不只是 GPU 上追踪射线，CPU 还要先把这些实例的着色关系组织起来。

以下是使用 RTXPT 示例场景 Bistro Exterior 的测试数据，RTX 4070、1280×720 下计时如下（60 FPS 垂直同步下整帧 CPU 下限为 16.67 ms）：

| 模式 | CPU Frame（ms） | GPU Frame（ms） | 光追阶段 CPU（ms） |
| --- | ---: | ---: | ---: |
| RTGI Performance | 16.67 | 6.08 | 2.88 |
| RTGI Quality | 16.67 | 14.29 | 3.34 |
| Realtime PT | 32.25 | 32.21 | 2.06 |

总之，CPU 渲染线程开销会随参与光追的实例数量增加，实例和 dispatch 一多，CPU 甚至可能先于 GPU 成为瓶颈。光线还没开始追，CPU 就先忙不过来了，显然也不是我们想要的结果。

### UnifiedRayTracing —— Unity 6 的新方案

Unity 6 为了解决 Unity 没有 Lumen 的痛点（笑），在最新版本中推出了 Surface Cache GI 以及依赖的技术 UnifiedRayTracing 来支持软光追。

原以为它的硬件后端会走 Inline RayQuery，让 Shader 自己处理射线遍历与命中，不再依赖传统的 Hit Shader 调度。经过拆解和调研后，发现仍然走 TraceRay，甚至角色渲染所需的 Skinned Mesh 也没有支持（拉完了啊）。

当然，Unity 之所以没有用 Inline RayQuery 还和 Unity 不支持 Bindless 有很大关系。

传统管线中，CPU 除了提交绘制或光追任务，还要为不同材质绑定纹理和 Buffer。物体、材质一多，这部分成本也就水涨船高。于是越来越多的现代光栅与光追管线开始采用 Bindless：资源统一登记，GPU 按索引取用，减少逐材质切换绑定的限制。

而到了 Surface Cache GI，Unity 显然还是遇到了这个绑定带来的性能问题，于是走了另一条路——材质烘焙：先把材质预求值，放进统一纹理池，命中后直接读取。

但我们想直接复用项目 Shader 的计算。要保留 Skin、Hair 和 ASE 自定义效果，还得扩展它的材质表示、处理缓存刷新——绕了一圈，又回到了维护第二套材质系统的问题。


## 回到需求

经过这一轮探索不难发现，现有方案和 IllusionRP 的实际需求并不匹配。我们既不能把材质计算完全“外包”给插件，也不能只盯着 Unity 自身的实现原地打转。

所以从第一性原理出发，回到 IllusionRP 的核心设计需求，我们预期的光追管线需要满足三点：

1. 复用项目现有的 Shader（包括手写 Shader 和 ASE Shader）。
2. 可控（不随场景复杂度而变化）的 SBT 开销，如果为 0 更好。
3. Bindless + Inline，资源统一按索引取用，射线在着色器内联遍历，彻底摆脱逐材质绑定。


## 整体架构

既然前面几条路都走不通，最后笔者干脆把各自最顺手的部分拆出来重新拼了一套。

分工其实很直白：Unity 继续做它最擅长的加速结构构建和常规绑定，UnityRHI 原生插件负责把 Bindless、原生 RayGen 和 OMM 这些底层能力补齐，IllusionRP 自己则专注材质生成与上层光追算法。

![IllusionRP 实时光线追踪分层架构总览](../../../assets/images/2026-11-15/arch-overview.png)

下面顺着「材质 → 调度 → 透明加速 → 上层落地」的顺序，聊聊这套架构里最关键的几个取舍。


## 材质系统：不维护第二套材质

先解决需求 1：怎样把项目里现成的手写 Shader 和 ASE Shader 直接带进光追？

### 从单一来源到模块化编译

把一个 ASE 生成的材质拆开看，其实就两层：一层是上层使用者连出来的表面计算（UV 动画、纹理混合、法线细节），另一层才是管线统一的 Lit、Skin、Hair、Fabric 着色模型。只靠脚本读几个材质球参数远远不够，我们要搬进光追的是前面那段真正的计算逻辑。

好在 IllusionRP 的模板早就留了 `PathTracing` Pass 入口。一开始笔者用简单文本解析跑通了原型，后面换成 [pema99 的 UnityShaderParser](https://github.com/pema99/UnityShaderParser) 做 AST 分析，直接把入口里的表面计算提取出来，重写成支持 Bindless 访问的求值代码。

这里很快踩了第一个坑。早期图省事，笔者把所有材质的求值代码塞进同一个大程序里，靠一个巨型 `switch` 分发。结果 Shader 一多，改一行就得全项目一起重编，本来是为了方便写 Shader，最后搞得自己都不敢动 Shader 了，属实有点本末倒置。

于是干脆按变体和阶段拆开，走模块化编译：

![材质单一来源：从 Shader 到模块化光追管线](../../../assets/images/2026-11-15/material-compilation-pipeline.png)

拆完之后清爽多了：

- **按变体独立缓存**：每个 Shader 变体编成独立模块，改一个 Shader 只重编它自己，其余直接复用缓存。
- **Standard Coverage 减负**：绝大多数 Alpha Test 和半透明材质的裁切逻辑其实一模一样，声明走标准模式后共用一段极简代码，新增材质只加数据、不加遍历代码。只有像 Hair 这种特殊逻辑才进共享覆盖率库。
- **可见性阶段极简**：只需要测遮挡的阶段完全不链接材质模块，平时改材质着色完全不会连累它们重建。

上层使用侧几乎无感，该怎么在 ASE 里连线还怎么连，后台自动用随包 DXC 编好。实际生成的产物目录就像下面这样，各阶段追踪程序、共享 Coverage 库以及按变体哈希拆开的 `Material_*` 模块一目了然。要是打算一口气改一堆 Shader，也能在设置里先关掉自动生成，改完再手动一键同步。

![生成目录中按阶段与材质变体独立拆分的编译产物](../../../assets/images/2026-11-15/inline-modules-generated.jpg)

![Skin、Fabric 与综合材质的光栅和路径追踪对比](../../../assets/images/2026-11-15/materials-raster-vs-pt.png)

### Bindless：让代码和数据分家

有了求值代码，还得让 GPU 命中时拿到对应的贴图和网格数据，同时不能让 Unity 在 CPU 侧逐材质绑定。我们在 UnityRHI 里扩展了全局资源表，把纹理、静态网格以及当帧变形后的 Skinned / Cloth 缓冲统统登记进去，GPU 直接按索引取用：

![Bindless Scene Resource Table 与命中求值数据流](../../../assets/images/2026-11-15/bindless-resource-table.png)

这样一来，成百上千个材质实例只要用同一个 Shader 变体，就共用同一份求值代码，各自的颜色、贴图索引和参数覆写单独存在轻量记录里。网格也不需要开 Read/Write，命中时照常跑原来的材质计算，省去了把表面效果压成图集的麻烦。


## 执行模型：既要省 CPU，也要吃 SER

材质搞定了，接下来是最折腾的性能权衡。

### 按下葫芦浮起瓢

单靠在 Unity 的 `RayTracingShader` 里把 `TraceRay` 换成 `RayQuery` 救不了 CPU，只要把加速结构绑上去，Unity 还是会老老实实逐实例准备 Hit Group。

于是笔者顺手把追踪搬进了 Compute Shader，用 Inline `RayQuery` 自己遍历。CPU 瞬间解放了，但很快撞上了另一堵墙——**SER（Shader Execution Reordering）**。

光线弹射几次后，原本整齐的线程队伍很快各奔东西，相邻像素打到墙面、皮肤、头发上各自忙活，GPU 效率直线往下掉。SER 干的就是在着色前把命中相似材质的线程重新组队：

![SER 将发散的着色工作重新分组](../../../assets/images/2026-11-15/ser-work-reordering.png)

*图片来源：[NVIDIA：Optimize GPU Workloads with Nsight Graphics](https://developer.nvidia.com/blog/optimize-gpu-workloads-for-graphics-applications-with-nvidia-nsight-graphics/)。*

偏偏 [NVAPI SER 接口](https://developer.nvidia.com/sites/default/files/akamai/gameworks/ser-whitepaper.pdf) 只能在 RayGen 里调，塞不进 Compute Shader。那阵子实现一度劈成两半：Performance RTGI 走 Compute 保 CPU，PT 和 Quality RTGI 只能退回 Unity RayTracingShader 吃 SER，颇有点按下葫芦浮起瓢的感觉。

### 偷梁换柱：Native RayGen + Inline

后来想通了：坑我们的不是 RayGen，而是 Unity 调度前的逐实例准备。只要换掉派发入口，Inline 遍历和 SER 根本不用二选一。

![三种光追调度路径对比](../../../assets/images/2026-11-15/dispatch-comparison.png)

最终方案很简单：Unity 侧照常按普通 Compute Pass 绑定资源，根本不碰 `RayTracingShader`。UnityRHI 原生后端在同一条命令队列上“偷梁换柱”，把这次 Dispatch 替换成原生 RayGen 调度。SBT 交给原生端按**材质模块**建表并缓存，增删场景实例纹丝不动。RayGen 内部照常用 `RayQuery` 原地遍历，命中后再通过 SER 按材质重排着色。

拿上半篇同样的 **Bistro Exterior**（RTX 4070、1280×720）跑了一轮对照（三次实测中位数，60 FPS 垂直同步下整帧 CPU 下限为 16.67 ms）：

| 模式 | 原生方案 CPU / GPU（ms） | 改造后 CPU / GPU（ms） | 光追阶段 CPU 变化（ms） |
| --- | ---: | ---: | ---: |
| RTGI Performance | 16.67 / 6.08 | 16.67 / 5.18 | 2.88 → 0.57 |
| RTGI Quality | 16.67 / 14.29 | 16.67 / 8.81 | 3.34 → 0.58 |
| Realtime PT | 32.25 / 32.21 | 16.67 / 16.62 | 2.06 → 0.90 |

Realtime PT 直接从 30 帧拉回了 60 帧，RTGI Quality 的 GPU 耗时也砍掉近四成，CPU 侧各个追踪阶段的派发开销基本降到了零头（单次路径追踪 Dispatch 的 CPU 耗时甚至从 0.61 ms 降到了 0.02 ms）。


## 透明与植被加速：顺手接上 OMM

室外场景里，树叶这类 Alpha Test 物体很吃性能。贴图明明大片都是全透或者全实，光线每次穿过还是得停下来采样判断。

**OMM（Opacity Micromaps）** 会提前把三角形内部细分标记为「全实」、「全透」和「不确定」三类，硬件遍历时直接跳过前两种，只把边缘拿不准的地方交给着色器继续测。

![OMM 在基底三角形内部记录透明度分类](../../../assets/images/2026-11-15/opacity-micromap-triangle.jpg)

*小三角形记录的是透明度分类，不是给模型增加真实几何。图片来源：[Microsoft：D3D12 Opacity Micromaps](https://devblogs.microsoft.com/directx/d3d12-opacity-micromaps/)。*

它和前面放弃的材质烘焙完全不同，只管遮挡分类，绝不篡改表面着色。而且正好和前面的 **Standard Coverage** 严丝合缝：符合标准覆盖率的静态 Alpha Test 物体，可以在 Play Mode 和打包后的程序里直接用 GPU 运行时生成 OMM（动态加载的资产也能享受），再由原生后端在 Unity 构建 BLAS 时顺手挂上。至于蒙皮网格或自定义透明逻辑，照常回退到常规路径即可。


## 一鱼两吃：一套底座跑通 PT 与 RTGI

底层打通之后，上层就能愉快地“一鱼两吃”了。Ray Tracing Scene 改成了事件驱动的增量更新，每帧只建一次，同时喂给 Path Tracing 和 RTGI 两条管线。

![RTGI 与 Realtime Path Tracing 双消费者渲染管线](../../../assets/images/2026-11-15/dual-consumer-pipeline.png)

### Realtime / Reference Path Tracing

路径追踪侧复用 RTXPT 的传输框架与 Stable Planes，接上 **DLSS Ray Reconstruction** 后直接进原有的曝光和后处理。除了实时模式，我们也留了无偏的 **Reference** 逐帧累积模式，方便随时拿真值去校验实时效果和材质还原度。

![IllusionRP Path Tracing 效果对比](../../../assets/images/2026-11-15/path_tracing.png)


### RTGI：SHaRC + ReSTIR GI 混合方案

想保留光栅直接光和逐物体阴影的场景，走 RTGI 会轻量得多。从 Opaque Prepass 发射 GI 射线，经过 **RTXDI（ReSTIR GI）** 时空重采样和 **NRD** 降噪后，漫反射直接走原 SSGI 通道（角色皮肤的 5S 次表面散射直接白嫖），高光融入原 SSR 通道补全屏幕外反射，不用改动现有光栅材质。

![IllusionRP RTGI 效果对比](../../../assets/images/2026-11-15/rtgi.png)

这里还有一个很值得聊的亮点，就是我们在 Quality 模式里做的 **SHaRC + ReSTIR GI 混合尝试**。

纯 ReSTIR GI（Performance 模式）在次级表面只算一跳直接光。室外还能应付，一进室内或背光角落，少掉多跳弹射后暗部立刻发暗。可要是每个像素都老老实实多跳追踪，GPU 开销直接奔着 Path Tracing 去了。

于是我们把 **SHaRC（世界空间哈希辐照度缓存）** 和 **ReSTIR GI** 拼到了一起：每帧只抽极少数像素去稀疏更新世界空间缓存，大多数 GI 射线打到次级表面后，只要满足体素尺寸条件就直接查缓存拿多跳结果并提前结束路径，剩下的交给 ReSTIR GI 做时空复用。

拿没有太阳光、全靠零散串灯和自发光路灯照明的 **Bistro Exterior 夜景**（RTX 4070、1280×720）来对比，差距一眼就能看出来：

![Bistro Exterior 夜景下单跳 RTGI、SHaRC + ReSTIR GI 与实时路径追踪对比](../../../assets/images/2026-11-15/sharc-restirgi-compare.jpg)

在单跳模式下，绿色门面、招牌和门口几乎黑成一团。接上 SHaRC 后，只多花约 1.6 ms（5.9 ms → 7.5 ms），整条街的暖色多跳漫反射就被彻底盘活了。而对比右侧耗时接近翻倍的实时路径追踪（14.3 ms），也能直观看到缓存的代价——体素平均带来的轻微色块和细节软化，算是很实在的画质与性能折中。

## 总结

回头看，这次最花功夫的并不是从零写一个 Path Tracer，而是怎样把 RTXPT、RTXDI、NRD、SHaRC、SER、OMM 这些现成的硬核轮子，顺顺当当地揉进 Unity URP 现有的材质工作流里。

这也算呼应了文章开头的那句话：AI 确实能帮我们飞快写出 AST 解析、Shader 模板和底层 Hook，但看清 CPU 与 GPU 各自的真瓶颈、在引擎限制下做出对的架构取舍，终究还是得靠我们自己的理解。

目前这套方案强依赖 Windows / D3D12 和对应的 NVIDIA 扩展，暂时还搬不到移动端。完整代码已经开源在 [IllusionRP 仓库](https://github.com/AkiKurisu/IllusionRP)，欢迎 Star、Fork 和 Contribute~


## 引用

- [Nvidia: How Capcom Brought Path Tracing to RE ENGINE Across PRAGMATA and Resident Evil Requiem](https://developer.nvidia.com/blog/qa-how-capcom-brought-path-tracing-to-re-engine-across-pragmata-and-resident-evil-requiem/)
- [Nvidia: NVIDIA DLSS 5 Delivers AI-Powered Breakthrough In Visual Fidelity For Games](https://www.nvidia.com/en-us/geforce/news/dlss5-breakthrough-in-visual-fidelity-for-games/)