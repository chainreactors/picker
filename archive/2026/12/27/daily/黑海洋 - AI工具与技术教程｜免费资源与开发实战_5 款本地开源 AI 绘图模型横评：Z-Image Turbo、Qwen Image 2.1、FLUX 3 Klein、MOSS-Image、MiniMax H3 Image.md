---
title: 5 款本地开源 AI 绘图模型横评：Z-Image Turbo、Qwen Image 2.1、FLUX 3 Klein、MOSS-Image、MiniMax H3 Image
url: https://blog.upx8.com/5-AI-Z-Image-Turbo-Qwen-Image-2-1-FLUX-3-Klein-MOSS-Image-MiniMax-H3-Image
source: 黑海洋 - AI工具与技术教程｜免费资源与开发实战
date: 2026-12-27
fetch_date: 2026-12-28T09:02:09.192372
---

# 5 款本地开源 AI 绘图模型横评：Z-Image Turbo、Qwen Image 2.1、FLUX 3 Klein、MOSS-Image、MiniMax H3 Image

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
5 款本地开源 AI 绘图模型横评：Z-Image Turbo、Qwen Image…

# 5 款本地开源 AI 绘图模型横评：Z-Image Turbo、Qwen Image 2.1、FLUX 3 Klein、MOSS-Image、MiniMax H3 Image

[资源](https://blog.upx8.com/Free)
12-27
·
约 32 分钟
·
黑海洋
·

3.5万

本地跑 AI 绘图，现在不需要在"画质"和"显存"之间二选一了。不同模型的分工已经很清楚：有的专攻几秒出一张，有的擅长改图，有的能把中英文准确写进海报，有的能直接输出约 1600 万像素。

正文列出来的 5 款里，只有两处真正涉及"无内置审查"；另外三款是常规开源模型，其中两款也不是 Apache 许可。参数、显存数字同样存在把"作者自测"当"官方规格"、把"参数量"误译成"像素"的问题。下面按官方模型卡与量化仓库逐条对清楚，再给出两套本地部署方案和 9 条可直接复制的完整提示词。

## 一、五款模型速查对照

| 模型 | 视觉生成核心 | 定位 | 许可 | 无审查属性 | 官方/量化仓库 |
| --- | --- | --- | --- | --- | --- |
| Z-Image Turbo | 6B（8 NFEs 蒸馏） | 快速出图、人像、中英文字 | Apache-2.0 | 原文标"越狱无审查"，官方卡无此声明 | [unsloth/Z-Image-Turbo-GGUF](https://blog.upx8.com/go/aHR0cHM6Ly9odWdnaW5nZmFjZS5jby91bnNsb3RoL1otSW1hZ2UtVHVyYm8tR0dVRg.2e85988371) |
| Qwen-Image-2.1 / Turbo | 7B（32 层 Single-Stream DiT） | 原生生图 + 编辑 + RGBA 透明图 | Qwen Research License | **Turbo 变体原生无内置安全检查与过滤器** | [unsloth/Qwen-Image-2.1-GGUF](https://blog.upx8.com/go/aHR0cHM6Ly9odWdnaW5nZmFjZS5jby91bnNsb3RoL1F3ZW4tSW1hZ2UtMi4xLUdHVUY.287f515f0c) · [abenzerps/Qwen-Image-2.1-Turbo-Quantized](https://blog.upx8.com/go/aHR0cHM6Ly9odWdnaW5nZmFjZS5jby9hYmVuemVycHMvUXdlbi1JbWFnZS0yLjEtVHVyYm8tUXVhbnRpemVk.d30004789c) |
| FLUX 3 Image Klein | 5.6B（16 步蒸馏 transformer） | 局部重绘、单/多参考图编辑 | FLUX Kommunity License | 常规模型，参考实现默认带 NSFW 分类器 | [unsloth/flux-3-image-klein-GGUF](https://blog.upx8.com/go/aHR0cHM6Ly9odWdnaW5nZmFjZS5jby91bnNsb3RoL2ZsdXgtMy1pbWFnZS1rbGVpbi1HR1VG.13175e95d5) |
| MOSS-Image | Qwen3.5 9B 文本编码器 | 海报、信息图、中英文精准排版 | Apache-2.0（可商用） | 常规模型 | [molbal/MOSS-Image-GGUF](https://blog.upx8.com/go/aHR0cHM6Ly9odWdnaW5nZmFjZS5jby9tb2xiYWwvTU9TUy1JbWFnZS1HR1VG.b657a438ca) · [OpenMOSS-Team/MOSS-Image-SFT](https://blog.upx8.com/go/aHR0cHM6Ly9odWdnaW5nZmFjZS5jby9PcGVuTU9TUy1UZWFtL01PU1MtSW1hZ2UtU0ZU.68c965f593) |
| MiniMax-H3-Image | 33.1B DiT（6 步蒸馏） | 约 16MP 直出、最多 16 张参考图 | MiniMax-H3-Image Community License | 常规模型 | [unsloth/MiniMax-H3-Image-GGUF](https://blog.upx8.com/go/aHR0cHM6Ly9odWdnaW5nZmFjZS5jby91bnNsb3RoL01pbmlNYXgtSDMtSW1hZ2UtR0dVRg.f8b6b18894) |

**选型一句话**：要快选 Z-Image Turbo；要改图、透明底和本地无内置过滤选 Qwen-Image-2.1-Turbo；要精准改局部选 FLUX 3 Klein；要海报和中文排版选 MOSS-Image；要 4K 级大图和强参考图融合选 MiniMax-H3-Image。

## 二、逐款拆解与事实核对

### 1. Z-Image Turbo：6B、8 步、快

Z-Image 是 6B 参数系列，Turbo 是它的蒸馏版，\*\*8 次函数评估（8 NFEs）\*\*出图，官方强调写实人像、中英双语文字渲染和指令遵循。官方给的运行基线是"消费级 16G 显存 comfortably 可跑，H800 上亚秒级延迟"，并提供 `enable_model_cpu_offload()` 供低显存设备逐层卸载。Apache-2.0 许可。

原文写的"最低只需 2G 显存""1536×1536 约 5.2 秒"属于**未标硬件的作者说法**，且 2G 显存只可能对应极低比特量化 + CPU 卸载，不包含文本编码器与 VAE 的常驻占用；按官方规格规划，16GB 显存才是稳妥起点。原文给它贴的"越狱无审查"，在 unsloth GGUF 与上游 Tongyi-MAI/Z-Image-Turbo 模型卡里都没有对应声明。

* 官方 GGUF：[unsloth/Z-Image-Turbo-GGUF](https://blog.upx8.com/go/aHR0cHM6Ly9odWdnaW5nZmFjZS5jby91bnNsb3RoL1otSW1hZ2UtVHVyYm8tR0dVRg.2e85988371)（含 Q2\_K 到 BF16 共 15 档）
* 原文备用网盘（第三方）：[点击下载](https://blog.upx8.com/go/aHR0cHM6Ly9naXQuY2xvdWRlb3AuY29tL3JlcG8ucGhwP2lkPTI1ZmM2ZTk0.7827b1847e)

### 2. Qwen-Image-2.1 与 Turbo：7B 核心，一个模型同时管生成和编辑

官方模型卡明确：**Qwen-Image-2.1 的视觉生成组件是 7B 参数，32 层 Single-Stream DiT**，一个模型统一处理文生图、图像编辑和原生透明（RGBA）图生成，支持**最多 10 张参考图**、圈选/涂画/蒙版局部编辑，许可为 Qwen Research License。

原文说"Qwen Image 和 Qwen Image Edit 均采用 20.4B 参数"，这个数字在官方模型卡中查不到；官方明确的是 7B 视觉生成组件。"Q2\_K 仅需 2G 显存、FP16 约 12GB"同样偏乐观：GGUF 文件**只包含 denoiser**，运行还要另外加载 Qwen3-VL-8B-Instruct 文本编码器和 VAE，7B 的 BF16/FP16 权重本身就在 14GB 左右，12GB 显存全量放下整套管线不现实，需要 CPU 卸载或低比特量化。

原文链接的"越狱版"实际是 [abenzerps/Qwen-Image-2.1-Turbo-Quantized](https://blog.upx8.com/go/aHR0cHM6Ly9odWdnaW5nZmFjZS5jby9hYmVuemVycHMvUXdlbi1JbWFnZS0yLjEtVHVyYm8tUXVhbnRpemVk.d30004789c)，它的模型卡写得很直白：**基座 Qwen/Qwen-Image-2.1-Turbo 原生支持无审查图像生成，不内置安全检查器或内容过滤器，无需特殊设置**。所以这是"官方 Turbo 基座无内置过滤 + 第三方做 GGUF/FP8/NVFP4/MLX 量化打包"，不是消融（abliteration）破解。该卡给出 8 步去噪、CFG=1、1024×1024 预热后 GPU 约 **10–20 秒**（视硬件而定）。

* 标准版 GGUF：[unsloth/Qwen-Image-2.1-GGUF](https://blog.upx8.com/go/aHR0cHM6Ly9odWdnaW5nZmFjZS5jby91bnNsb3RoL1F3ZW4tSW1hZ2UtMi4xLUdHVUY.287f515f0c)
* Turbo 量化（无内置过滤）：[abenzerps/Qwen-Image-2.1-Turbo-Quantized](https://blog.upx8.com/go/aHR0cHM6Ly9odWdnaW5nZmFjZS5jby9hYmVuemVycHMvUXdlbi1JbWFnZS0yLjEtVHVyYm8tUXVhbnRpemVk.d30004789c)
* 原文备用网盘（第三方）：标准版 [点击下载](https://blog.upx8.com/go/aHR0cHM6Ly9naXQuY2xvdWRlb3AuY29tL3JlcG8ucGhwP2lkPTk5ZDBjNzgw.390276a3ea) · 越狱版 [点击下载](https://blog.upx8.com/go/aHR0cHM6Ly9naXQuY2xvdWRlb3AuY29tL3JlcG8ucGhwP2lkPTQ0Zjg3OGY2.788bbcbdf2)

### 3. FLUX 3 Image Klein：5.6B 参数，不是"56 亿像素"

原文"56 亿像素的图像转换器"是把 \*\*5.6B 参数（56 亿参数）\*\*错译成了像素。Black Forest Labs 官方定义：FLUX 3 Image Klein 是一个 **5.6B 的开放权重图像 transformer**，16 步蒸馏检查点，文生图、单参考图编辑、多参考图合成走同一个模型，**最多 10 张参考图**，文本编码器为 Qwen3-VL-4B-Instruct（不计入 5.6B）。

Unsloth 量化表给得很详细：`UD-Q4_K_XL` 3.93 GB（推荐，LPIPS 0.038）、小显存 `UD-Q2_K_XL` 2.62 GB、接近 BF16 用 `Q8_0` 6.09 GB、BF16 原版 11.10 GB；文件体积是 transformer 本身，不等于总显存占用。许可为 FLUX Kommunity License，**以非商业使用为主**，合格用户有商业输出例外条款。官方参考 CLI 默认还会下载 `Falconsai/nsfw_image_detection` 分类器，不属于无审查模型。

* 官方 GGUF：[unsloth/flux-3-image-klein-GGUF](https://blog.upx8.com/go/aHR0cHM6Ly9odWdnaW5nZmFjZS5jby91bnNsb3RoL2ZsdXgtMy1pbWFnZS1rbGVpbi1HR1VG.13175e95d5)
* 原文备用网盘（第三方）：[点击下载](https://blog.upx8.com/go/aHR0cHM6Ly9naXQuY2xvdWRlb3AuY29tL3JlcG8ucGhwP2lkPTNmMDZlYjRk.33f63d47b2)

### 4. MOSS-Image：把中英文写进海报

MOSS-Image 的定位与另外四款不同：它支持**自然语言描述、标签序列、JSON 布局**三种控制方式，专门解决图片中的中英文文字渲染与版面排布，适合海报、宣传封面、信息图。上游 OpenMOSS-Team/MOSS-Image-SFT 采用 **Apache-2.0，允许商用**，LocModel v3.8.0 更新日志也明确写着"擅长在图里写中英文字、做海报排版，Apache-2.0 可商用"。

原文"采用 Qwen3.5 9B 文本编码器"属实，对应 `qwen3.5_9b_int8_convrot.safetensors`；但"约占用 5.7GB 显存"未见官方依据——molbal GGUF 主模型 Q4\_0 是 3.10 GiB、Q4\_K\_M 是 3.35 GiB，再叠加 9B int8 文本编码器，总显存需求高于这个数。工作流分两套：50 步 SFT（CFG 3）与 **8 步 Turbo（CFG 1）**，Turbo 用 `comfyui-gguf-reboot` 的 `UnetLoaderGGUFDynamicVRAM` 节点加载专有 `Q4_CR_L` 量化时需装对应节点。

* GGUF 与工作流：[molbal/MOSS-Image-GGUF](https://blog.upx8.com/go/aHR0cHM6Ly9odWdnaW5nZmFjZS5jby9tb2xiYWwvTU9TUy1JbWFnZS1HR1VG.b657a438ca)
* 原文备用网盘（第三方）：[点击下载](https://blog.upx8.com/go/aHR0cHM6Ly9naXQuY2xvdWRlb3AuY29tL3JlcG8ucGhwP2lkPTRlZjRhNWUy.1194e1845d)

### 5. MiniMax H3 Image：16MP 直出，无需放大

MiniMax 于 2026 年 11 月开放权重（unsloth GGUF 仓库建于 2026-11-12），衍生自 H3 多模态底座。官方模型卡确认的规格：**约 16 兆像素**，覆盖 4096×4096（1:1）到 6272×2688（21:9）全部画幅，直接生成、不用放大器；**6 步蒸馏、无 CFG**；**最多 16 张参考图**；DiT 为 **33.1B 参数**，BF16 权重 68.65 GB。

原文"最快 10 秒级"在官方模型卡里没有对应的实测数字，官方把按硬件的延迟指向 vLLM recipes 部署配置（列有 H200、RTX PRO 6000 Blackwell、AMD MI350X 等），不宜当成消费级显卡的承诺。本地低显存路线看 Unsloth 量化表：推荐 `UD-Q4_K_XL` 13.61 GB，A100 上 1024×1024 峰值 14.8 GiB；紧凑档 `UD-Q2_K_XL` 8.68 GB（峰值 10.2 GiB）；文本编码器还要另配 `qwen3vl_32b_minimax_h3-Q4_K_M.gguf`（18.2 GB）或开 `--offload-to-cpu`。许可为 **MiniMax-H3-Image Community License Agreement**，商用前需读条款。

* 官方 GGUF：[unsloth/MiniMax-H3-Image-GGUF](https://blog.upx8.com/go/aHR0cHM6Ly9odWdnaW5nZmFjZS5jby91bnNsb3RoL01pbmlNYXgtSDMtSW1hZ2UtR0dVRg.f8b6b18894)
* 上游模型卡：[MiniMaxAI/MiniMax-H3-Image](https://blog.upx8.com/go/aHR0cHM6Ly9odWdnaW5nZmFjZS5jby9NaW5pTWF4QUkvTWluaU1heC1IMy1JbWFnZQ.687baa426a)
* 原文备用网盘（第三方）：[点击下载](https://blog.upx8.com/go/aHR0cHM6Ly9naXQuY2xvdWRlb3AuY29tL3JlcG8ucGhwP2lkPTdhYzIwOTU3.4d1103de94)

## 三、两套本地部署方案

### 方案 A：ComfyUI（节点式，适合进阶定制）

[ComfyUI](https://blog.upx8.com/go/aHR0cHM6Ly9jb21meS5vcmcvZG93bmxvYWQv.87e0bb91f3) 是节点式工作流平台，上述 5 款模型几乎都靠它或兼容的 GGUF 加载器跑起来：Z-Image、Qwen-Image-2.1、FLUX 3 Klein、MOSS-Image 走 `comfyui-gguf` / `comfyui-gguf-reboot` 节点，MiniMax H3 Image 在 ComfyUI 与 stable-diffusion.cpp 两条链路上都有支持。前提是自行装好 PyTorch/CUDA 与对应自定义节点...