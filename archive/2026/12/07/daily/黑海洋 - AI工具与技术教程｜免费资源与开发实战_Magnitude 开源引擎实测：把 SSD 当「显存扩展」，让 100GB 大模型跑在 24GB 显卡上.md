---
title: Magnitude 开源引擎实测：把 SSD 当「显存扩展」，让 100GB 大模型跑在 24GB 显卡上
url: https://blog.upx8.com/Magnitude-SSD-100GB-24GB
source: 黑海洋 - AI工具与技术教程｜免费资源与开发实战
date: 2026-12-07
fetch_date: 2026-12-08T12:31:34.187786
---

# Magnitude 开源引擎实测：把 SSD 当「显存扩展」，让 100GB 大模型跑在 24GB 显卡上

[![黑海洋](https://blog.upx8.com/logo.webp)
黑海洋
WIKI](https://blog.upx8.com/)

[首页](https://blog.upx8.com/)
[资源](https://blog.upx8.com/Free)
[安全](https://blog.upx8.com/os_security)
[开发](https://blog.upx8.com/code)
[资讯](https://blog.upx8.com/news)
[关于](/about.html)

在线工具

[极

**极简文本**
*txt.upx8.com*](https://txt.upx8.com/)
[I

**IP查询**
*ip.upx8.com*](https://ip.upx8.com/)
[哈

**哈希计算**
*blog.upx8.com*](https://blog.upx8.com/app/bs64/#hash)
[U

**USTD交易查询**
*18u.in*](https://18u.in)
[三

**三角洲辅助站**
*sjz.upx8.com*](https://sjz.upx8.com/)
[开

**开发者工具箱**
*tools.upx8.com*](https://tools.upx8.com/)
[晴

**晴空图床**
*tp.776161.xyz*](https://tp.776161.xyz/)

[首页](https://blog.upx8.com)
/
[资源](https://blog.upx8.com/Free)
/
Magnitude 开源引擎实测：把 SSD 当「显存扩展」，让 100GB…

# Magnitude 开源引擎实测：把 SSD 当「显存扩展」，让 100GB 大模型跑在 24GB 显卡上

[资源](https://blog.upx8.com/Free)
12-07
·
约 21 分钟
·
黑海洋
·

5,638

![Magnitude 官方基准界面：按硬件与量化档位列出预填充和解码速度](https://i0.wp.com/cdn.skyimg.net/up/2026/12/7/b567e223bbe53712eb8506362b25dda5.webp)

本地跑大模型最大的门槛从来不是「会不会装」，而是显存装不下。180B 参数级的 MoE 模型，即便只激活 6B，权重本身也要几十 GB——传统做法要么堆多张显卡，要么大幅量化牺牲质量。

Magnitude 给出第三条路：**把模型摊开放在 GPU 显存、系统内存和 NVMe SSD 三层里，用多少取多少**。它是开源引擎（Apache-2.0），支持 Apple Silicon、NVIDIA、AMD、Intel，甚至只有 CPU 也能跑；一键就能接到 OpenCode、Claude Code、Codex、Hermes、Cline 等智能体。

**结论先说**：SSD 流式加载对超大模型确实有效，官方基准给了 12GB 显卡跑 35B、48GB Mac 跑 180B 的实测数字；但「SSD 秒变显存」是标题党——SSD 只存不常用专家，速度和 SSD 性能直接挂钩，不能等同于显存。

## 一、Magnitude 怎么把 SSD 用起来

核心机制叫 **SSD Expert Streaming（SSD 专家流式加载）**，针对的是 MoE（混合专家）架构：

| 层级 | 放什么 | 作用 |
| --- | --- | --- |
| GPU 显存 | 共享层 + 最常用的专家 | GPU 直接计算的热数据 |
| 系统内存 | 次常用专家 | 显存放不下的第二梯队 |
| NVMe SSD | 其余专家 | 冷数据，需要时才读 |

每生成一个 Token，模型只激活少量专家（官方说法约 5%）。Magnitude 会**提前预测**接下来要用哪些专家，在 GPU 需要之前把它们从 SSD 逐层预取到内存、再进显存。配合按芯片自动调优内核、为每个模型匹配投机解码草稿模型，减少等待时间。

几个常被误解的点，官方 FAQ 写得很清楚：

* **不会磨损 SSD**：流式加载权重是**只读**操作，零闪存写入；用的是 direct uncached reads，不依赖 OS swap
* **机器不会卡**：会话空闲时自动收缩 KV 缓存
* **显存仍需覆盖激活专家**：VRAM 至少要装得下活跃专家；能缓存的专家越多越快，PCIe 5.0 SSD 对 spill 到磁盘的场景提速明显
* **模型格式**：Hugging Face 上受支持家族的 GGUF，含他人微调/量化版；安装时会探测硬件并推荐合适模型
* **隐私**：模型下载后完全本地运行，无 token 费用、无需 API key

![Magnitude 官方性能对比：v0.3.15 在 RTX 3060/3090/5090 上的 SSD 流式加载提速](https://i0.wp.com/cdn.skyimg.net/up/2026/12/7/7ecdc1368a50b38acdc09f136ee735b2.webp)

## 二、官方基准：哪些机器跑哪些模型

基准页标注版本 v0.3.16、日期 2026-12-03，统一条件：**64K 上下文、开启投机解码**，数字为实测取整。这里按原文标题提到的两个场景拆开。

### 场景 1：35B 模型，12GB 显卡 46 tok/s

Qwen4-35B-A3B（35B 总参 / 3B 激活 / 256 专家、每 Token 用 8 个），NVFP4 量化，磁盘占用 44 GB：

| 硬件 | 预填充 | 解码 |
| --- | --- | --- |
| RTX 5090 32GB + 64GB RAM + PCIe 5.0 SSD | 14,338 tok/s | 241 tok/s |
| RTX 3090 24GB + 64GB RAM + PCIe 4.0 SSD | 3,578 tok/s | 88 tok/s |
| Mac mini M5 Pro 48GB 统一内存 | 1,938 tok/s | 75 tok/s |
| DGX Spark 128GB 统一内存 | 2,677 tok/s | 74 tok/s |
| Mac mini M4 Pro 48GB 统一内存 | 986 tok/s | 62 tok/s |
| **RTX 3060 12GB + 32GB RAM + PCIe 3.0 SSD** | 1,405 tok/s | **46 tok/s** |
| Mac mini M2 Pro 32GB 统一内存 | 531 tok/s | 36 tok/s |

**原文标题里的「46 Token/s」指的是 RTX 3060 12GB 跑 Qwen4-35B-A3B**，不是 Apple 平台。

### 场景 2：180B 模型，Apple 平台 56 tok/s

Qwen3.8-Flash-Next（180B 总参 / 6B 激活 / 512 专家、每 Token 用 10 个），Q2\_0 量化，磁盘占用 66 GB：

| 硬件 | 预填充 | 解码 |
| --- | --- | --- |
| DGX Spark 128GB 统一内存 | 1,298 tok/s | 92 tok/s |
| RTX 5090 32GB + 64GB RAM + PCIe 5.0 SSD | 5,026 tok/s | 92 tok/s |
| Mac mini M5 Pro 48GB 统一内存 | 850 tok/s | **56 tok/s** |
| Mac mini M4 Pro 48GB 统一内存 | 510 tok/s | 61 tok/s |
| RTX 3090 24GB + 64GB RAM + PCIe 4.0 SSD | 1,244 tok/s | 54 tok/s |
| RTX 3060 12GB + 32GB RAM + PCIe 3.0 SSD | 440 tok/s | 29 tok/s |
| Mac mini M2 Pro 32GB 统一内存 | 241 tok/s | 13 tok/s |

**原文正文把「56 tok/s」说成「64GB 统一内存的 M4 Max MacBook」——官方基准里没有这台机器**。真实的 56 tok/s 是 **Mac mini M5 Pro、48GB 统一内存**跑 Qwen3.8-Flash-Next。M4 Pro 48GB 的数字是 61 tok/s，比 M5 Pro 那次还快，但那是不同版本（v0.3.15 vs v0.3.7）的独立测试，不能横比。

### 原文还有一处数字对不上

原文写「我选择了 84.5G 左右的 Qwen3.8 Flash Next 模型」，而官方基准页给的 Q2\_0 版本磁盘占用是 **66 GB**。84.5GB 可能是 LocModel 里另一个量化档位或含草稿模型的大小，原文没给具体档位名，别当成官方数据。

## 三、本地部署两条路

### 路线 A：直接装 Magnitude

官方安装包：

* macOS：Apple silicon / Intel
* Windows：x64
* Linux x64：`.deb` / `.rpm` / `.pkg.tar.zst`
* Linux ARM64：`.deb` / `.rpm`
* CLI 方式：

```
# macOS / Linux
curl -fsSL https://magnitude.dev/install.sh | sh

# Windows PowerShell
irm https://magnitude.dev/install.ps1 | iex
```

装完按提示在线安装推荐模型，按硬件选量化档位。官方示意界面会列出内存容量（24 / 64 / 128 GB）和推荐模型，并标注"适合你的机器"。

![Magnitude 模型选择界面：按 24/64/128GB 内存推荐量化模型](https://i0.wp.com/cdn.skyimg.net/up/2026/12/7/fa75a4b67e9c171c1230aea8d4ee0c3d.webp)

原文作者的实操是选了约 84.5GB 的 Qwen3.8 Flash Next，让它生成一段「雨中鹈鹕骑自行车」的 SVG 动态素材。提示词约束很细——800×600 viewBox、纯 SVG + CSS 动画 + requestAnimationFrame、前后景分层视差滚动、鹈鹕双脚精确贴合踏板、暂停/继续与骑行速度切换：

![在 LocModel 中输入长提示词生成 SVG 动画](https://i0.wp.com/cdn.skyimg.net/up/2026/12/7/906ad4b55ccb148702d5eb14a18f451b.webp)

```
请作为一名资深前端与 SVG 矢量动画工程师，编写一个完整、独立可直接在浏览器运行的单文件 HTML 代码，绘制并驱动一幅"雨中鹈鹕骑自行车"的动态现代扁平矢量插画。

【基础约束】
1. 画布尺寸：SVG 使用 viewBox="0 0 800 600"，外层居中自适应显示，深色背景（#0B1220），带圆角与阴影，并使用 <clipPath> 严格裁剪超出画布的滚动元素。
2. 纯代码实现：禁止引用外部图片、字体或第三方库，仅使用 SVG 基础图形、<path> 贝塞尔曲线、线性/径向渐变、CSS @keyframes 与原生 JavaScript（requestAnimationFrame）。
3. 完整性要求：必须输出完整代码，严禁使用"// 此处省略"等占位符；确保自行车结构闭合、鹈鹕与车辆贴合不悬空。

【视觉风格与严格分层（按从后到前顺序）】
1. <defs> 渐变与复用块：
   - 定义天空雨夜渐变（#1E293B 到 #334155）、路灯暖黄径向光晕（#FDE047 到透明）、湿润路面反光渐变、水洼渐变、鹈鹕灰白羽毛渐变、明黄雨衣与渔夫帽渐变（#FDE047 到 #EAB308）、橙黄大嘴与喉囊渐变、藤编车篮渐变、银色小鱼渐变。
   - 将"远景树林"、"近处灌木带"、"路面水洼与反光条"分别定义为宽 800px、首尾高度一致的可复用 <g> 模块，以便双份拼接实现无缝循环滚动。
   - 定义快、慢两层 800×600 的斜向雨丝（向左下方倾斜约 15°）复用块。

2. 背景层 (id="bg")：
   - 雨夜天空矩形（y=0 到 462）。
   - 远景树林剪影（双份 800px 拼接，慢速向左视差滚动）。
   - 近处波浪灌木带（双份 800px 拼接，中速向左视差滚动）。
   - 复古路灯（基准位置 x=650, y=150，带暖黄光晕与微弱呼吸闪烁，随中近景从右向左循环驶过）。

3. 湿润地面层 (id="ground"，y=460 到 600)：
   - 深灰蓝湿润路面与湿面高光条。
   - 地面路灯光池（与背景层路灯保持完全相同的移动速度和周期）。
   - 路面水洼、横向反光条与 4 个白色椭圆雨滴涟漪（双份 800px 拼接，快速向左滚动；涟漪自带错峰放大渐隐动画）。
   - 车轮接地阴影与淡淡的黄色雨衣倒影（位于前后轮下方）。

4. 骑行主体容器 (id="riderAssembly"，包裹自行车与鹈鹕)：
   - 远侧（左）腿与远侧曲柄踏板：置于车架后方，营造立体层次。
   - 自行车层（复古墨绿色 #166534）：
     * 后轮圆心 (280, 440)，前轮圆心 (500, 440)，半径均为 65，包含深灰轮胎、胎纹虚线、银色轮圈、8 根辐条与轮毂。
     * 中轴牙盘圆心 (370, 440)，连接链条到后轮轴。
     * 车架严格连接后轮轴 (280,440)、中轴 (370,440)、座管顶 (340,340)、车头立管 (475,330) 及前叉到前轮轴 (500,440)。
     * 棕色车座位于 (335, 330)；车把位于 (465, 310) 附近带棕色把套；前车篮挂在 (500, 320) 附近，篮内露出银色小鱼尾和 2 朵小花（粉、白各一朵）。
     * 近侧（右）曲柄与踏板置于车架前侧。
   - 鹈鹕层（视觉焦点）：
     * 尾羽、浅灰白丰满水滴形身体（重心在 345, 290，紧贴车座）、明黄色连帽雨衣（带衣领、纽扣与下摆）、头部 (380, 196)、带眨眼动画的愉悦眼神、向右伸出的长橙黄大嘴与喉囊（x 从 395 到 495）、明黄渔夫帽（378, 172 附近）。
     * 前伸的浅灰翅膀，翼尖稳稳搭在车把 (465, 310) 上。
     * 近侧（右）腿与脚蹼位于车架前侧。

5. 前景水花与双层雨幕：
   - 前后轮接地处 (280, 505) 和 (500, 505) 绘制动态跳动飞溅的白色水花。
   - 最顶层放置快、慢双层雨幕，通过 2×2 平铺（水平与斜上方偏移）配合 CSS translate(-160px, 600px) 实现无缝斜向持续下落。

【动效与物理联动规范（关键）】
1. CSS 动画：负责背景三层视差滚动、路面滚动、双层雨幕下落、水洼涟漪扩散、车轮水花飞溅、路灯微闪及鹈鹕定时眨眼。
2. JS 驱动（requestAnimationFrame）：
   - 驱动前后轮（绕 280,440 和 500,440）与牙盘（绕 370,440）按速度平滑旋转。
   - 驱动近侧与远侧曲柄（半径约 22px，相位差 180°）做圆周运动，踏板保持水平跟随。
   - 实时计算鹈鹕左右腿的二次贝塞尔曲线路径（从髋部连到脚踝，根据距离动态计算膝盖向前弯曲的控制点），并将双脚蹼精准贴合在对应踏板上方，实现自然流畅的双脚交替蹬车效果。
   - 随踩踏周期叠加柔和的次级动态：整车轻微上下颠簸与小幅俯仰、地面阴影微缩放、鹈鹕头部轻微点头、尾羽摆动、车篮内花与鱼轻微摇曳。

【底部交互控制栏】
在画布下方提供简洁的控制栏，包含 3 个按钮：
1. "暂停 / 继续"：同步暂停或恢复所有 CSS 动画（通过切换 svg 的 .paused 类控制 animation-play-state）与 JS 渲染循环。
2. "悠闲骑行"（默认激活）与"雨中疾驰"：一键切换骑行速度倍率（同时调整 JS 蹬车/轮速与 CSS 视差滚动、雨丝下落周期）。

请直接输出完整的 HTML 代码。
```

![生成结果：雨夜鹈鹕骑自行车的 SVG 动态插画](https://i0.wp.com/cdn.skyimg.net/up/2026/12/7/7efaf5a5184cedff923ae451f37a8820.webp)

### 路线 B：LocModel v3.7.5 一键内置

原文给新手的推荐是 LocModel。核对官方更新日志：**v3.7.5 于 2026 年 12 月 7 日发布，新增可选的 Magnitude 推理引擎**，官方原话是「模型比显存大很多时（例如 100 GB 的模型配 24 GB 显卡），速度往往比默认引擎快」。

![LocModel v3.7.5 推理引擎设置界面](https://i0.wp.com/cdn.skyimg.net/up/2026/12/7/a03f29606823f0871ec40bc755adbac3.webp)

官方日志里几个关键细节：

* Magnitude 是**第二个推理引擎、实验性**，不是默认替换；其他模型继续用 llama.cpp
* 在「运行」页一键安装、一键运行当前模型，**模型文件原地使用，不用重新下载**
* 国内从魔搭下载，海外走 GitHub，下载后自动核对文件
* 支持 Qwen 3.5～4、Gemma 4、DeepSeek V4.1、GLM-5.3 Flash 等模型家族
* 同版本还修了 Qwen4 长上下文显存估算（只有四分之一层需要 KV 缓存）、MTP 预测头自动配对、附件按上下文长度放进整本书

**这里要修正原文一句**：原文说首次启动要 1~2 分钟下载引擎、「不在海外需要做好全局科学上网」。LocModel v3.7.5 官方明确写了引擎**国内从魔搭下载**，正常网络即可；需要代理的是 Magnitude 官网安装包本身，两台渠道别混为一谈。

![LocModel 运行页：Magnitude 引擎安装与启动](https://i0.wp.com/cdn.skyimg.net/up/2026/12/7/92e55302feeb1da21664acc6dc1893ac.webp)

用 v3.7.5 跑的...