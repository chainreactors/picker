---
title: 3GB 显存跑满血 MiniMax H3？h3-ncnn-vulkan 本地生成有声视频教程
url: https://blog.upx8.com/3GB-MiniMax-H3-h3-ncnn-vulkan
source: 黑海洋 - AI工具与技术教程｜免费资源与开发实战
date: 2026-12-05
fetch_date: 2026-12-06T09:36:36.417165
---

# 3GB 显存跑满血 MiniMax H3？h3-ncnn-vulkan 本地生成有声视频教程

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
3GB 显存跑满血 MiniMax H3？h3-ncnn-vulkan 本地生成有声…

# 3GB 显存跑满血 MiniMax H3？h3-ncnn-vulkan 本地生成有声视频教程

[资源](https://blog.upx8.com/Free)
12-05
·
约 18 分钟
·
黑海洋
·

9,561

![文生视频效果示例：一位长发女子坐在昏暗室内回眸](https://i0.wp.com/cdn.skyimg.net/up/2026/12/5/3e7e979cd24eedee17e06c4aefbdd3d5.webp)

AI 视频生成的硬件门槛正在被快速拉低。一个完整的 MiniMax H3 视频生成模型，权重体积约 128GB，如今借助 ncnn 的 Vulkan 实现，可以在普通电脑上本地跑起来，并同步生成立体声音频。

国内开发者 nihui 推出的 **h3-ncnn-vulkan** 是 MiniMax-H3 的 ncnn Vulkan 移植版。它保留原始 BF16/FP32 权重格式，不依赖 CUDA、PyTorch、Python 或 FFmpeg，只要有可用的 Vulkan 显卡驱动就能尝试。项目还在活跃开发中，官方 README 明确写着「More features and optimizations in progress」。

## 先把几个关键数字说准

原文标题和开头用了「3GB 显存」「不量化、不蒸馏」「AMD、Intel 核显通通能跑」这几个说法。对照官方 README，这里需要分清哪些是项目官方数据、哪些是作者表述，避免照搬后产生误读。

| 说法 | 官方资料怎么写 | 该怎么理解 |
| --- | --- | --- |
| 「3GB 显存就能跑」 | 官方规划表最低一档：`640×352`、56 帧、2.33 秒，RAM 与 VRAM 预算均为 **1408 MiB**；`640×352`、124 帧（5.17 秒）VRAM 预算为 **2304 MiB** | 「3GB 能跑 5 秒左右」与官方 124 帧档接近，但不是官方给出的全局最低保证 |
| 「1.7GB 系统内存」 | 官方表最低 RAM 预算 1408 MiB，且注明 OS 与 Vulkan 驱动还需额外容量，磁盘分页时进程 RAM 可能超过预算 | 1408 MiB 是规划预算，不等于实际总占用 |
| 「不量化、不蒸馏」 | 官方写明 **BF16** text encoder 与 DiT、**FP32** vision 与 VAE，未声明 INT8/INT4 量化；也未声明蒸馏，但提供 2-step / 4-step / Turbo 类加速 LoRA | 准确说法是「保留 BF16/FP32 权重，未做 INT 量化」，别把少步数适配器当成蒸馏 |
| 「AMD、Intel 核显通通能跑」 | 官方要求只有「支持 Vulkan 的 GPU 与驱动」；基准表实测显卡为 AMD RX 9060 XT 与 NVIDIA RTX 3060，macOS 可经 MoltenVK | 跨厂商成立的前提是 Vulkan 驱动可用；官方基准未列 Intel 核显实测 |
| 「128GB 模型」 | T2VA 约 128GB，加 FL2VA 约 2.9GB，加 Ref2VA 约 70GB，完整目录约 **206GB** | 128GB 只是文生视频这一套，不是全部功能 |

![MiniMax H3 本地视频生成宣传图：无需 CUDA / Python / PyTorch，支持 NVIDIA / AMD / Intel / Apple GPU，预计显存需求不到 3GB](https://i0.wp.com/cdn.skyimg.net/up/2026/12/5/e6ca97e81eeb95702711c2394718baab.webp)

**一句话结论：低门槛是真的，但门槛来自权重流式加载和 Vulkan 移植，不是把模型压缩小了；硬盘和显存预算仍要按官方表来准备。**

## 项目能做什么

h3-ncnn-vulkan 实现了 MiniMax-H3 的三条主要工作流：

| 工作流 | 含义 | 官方说明 |
| --- | --- | --- |
| T2VA | 文字生成视频和音频 | 输入一段提示词，输出带立体声的视频 |
| FL2VA | 首尾帧生成视频和音频 | 给首帧、尾帧或只给其一，也可加一个实验性 `--reference-audio` |
| Ref2VA | 多模态参考生成 | 最多 9 张图、3 段视频、3 个音频文件 |

其他能力：动态分辨率与帧数、长视频中间关键帧、LoRA 适配器、portable modulation bank、rough mode 加速、有损 WebM 与无损 Matroska 输出。

输出格式由扩展名决定：

| 扩展名 | 视频编码 | 音频编码 |
| --- | --- | --- |
| `.webm` | VP9 4:2:0 | Opus 48 kHz |
| `.mkv` | 无损 VP9 RGB 4:4:4 | FP32 PCM 32 kHz |

![h3-ncnn-vulkan 的 GitHub 项目页，列出特性、内存规划表与模型下载命令](https://i0.wp.com/cdn.skyimg.net/up/2026/12/5/79f002641c0738689527e3ba28f67055.webp)

参数约束也来自官方：输出宽高必须是 32 的倍数、范围 32–4096；默认 124 帧 / 24 fps；VAE 把帧数向上取整为 `17*n+5`，每段支持 22–345 帧；默认 50 个 scheduler points，等于 49 次 DiT 前向。

## 官方显存规划表（节选）

这张表比「最低 3GB」更有参考价值。以下为官方给出的估算预算，基于磁盘权重流式加载、向上取整到 128 MiB、24 fps、默认 50 points、rough mode 0 和 WebM 输出。

| 输出分辨率 | 帧数 / 时长 | RAM 预算 | VRAM 预算 |
| --- | --- | --- | --- |
| 640×352 | 56 / 2.33s | 1408 MiB | 1408 MiB |
| 640×352 | 124 / 5.17s | 1408 MiB | 2304 MiB |
| 640×352 | 243 / 10.13s | 1408 MiB | 3712 MiB |
| 832×480 | 124 / 5.17s | 1408 MiB | 3584 MiB |
| 1280×736 | 124 / 5.17s | 1664 MiB | 6784 MiB |
| 1920×1088 | 124 / 5.17s | 3200 MiB | 13952 MiB |
| 1920×1088 | 243 / 10.13s | 3200 MiB | 26496 MiB |

注意官方提醒：这张表不含 OS 和 Vulkan 驱动的额外开销；磁盘分页时映射的权重页可能常驻，进程 RAM 会超过规划值。若需要分页，`H3_WEIGHT_TMPDIR` 要指向有**数十 GiB** 空闲空间的磁盘目录。

## 部署方案一：LocModel 一键安装

适合不想碰命令行的用户。LocModel 是本地模型 / 绘图 / 视频 / Agent 一体化客户端，**v3.7.1（2026-11-30）** 起内置「有声视频」功能，底层正是 MiniMax-H3 + h3-ncnn-vulkan。旧版不会有这个入口，先升级。

官网：https://locmodel.com

![LocModel 视频功能界面，左侧导航含视频入口，右侧为有声视频的参数面板](https://i0.wp.com/cdn.skyimg.net/up/2026/12/5/1add88c9d1e543b1122e7dbb1259ba83.webp)

安装后进入左侧「视频」→「有声视频」。首次启动要下载模型，点击后自动下载。**模型总体积 100 多 GB**（对应官方 T2VA 约 128GB 这一档），硬盘空间要留够。国内网络直连 Hugging Face 下载困难，需要自行解决网络访问。

![LocModel 中触发有声视频模型下载的界面，提示首次启动需下载安装模型](https://i0.wp.com/cdn.skyimg.net/up/2026/12/5/295b7c920f57ed3b25b6f4829a9ce065.webp)

模型下载完成后即可在界面里填写提示词生成。原文附带了两条完整提示词：一条是宋韵东方市井风格的多分镜文生视频，一条是雪景木屋前女子回眸的首尾帧提示词，本稿在文末「示例提示词」一节完整保留。

## 部署方案二：手动安装

### 第一步：下载项目与启动脚本

* 项目仓库：[nihui/h3-ncnn-vulkan](https://blog.upx8.com/go/aHR0cHM6Ly9naXRodWIuY29tL25paHVpL2gzLW5jbm4tdnVsa2Fu.95f4ec5bcb)
* 原文提供的网盘备份：https://pan.quark.cn/s/0d6b485bfee1
* 一键启动脚本：原文链接指向另一个网盘 https://pan.cloudeop.com/s/9CB96C17C1CB6463

下载项目解压后，把一键启动脚本放进 `h3-ncnn-vulkan` 文件夹根目录。

![一键启动脚本的下载页面，提供 h3-ncnn-vulkan 相关的网盘资源](https://i0.wp.com/cdn.skyimg.net/up/2026/12/5/be4495d38b21b8b056e26c295add411f.webp)

### 第二步：按需下载模型

进入项目根目录，先用 `pip install -U huggingface_hub` 装好下载工具，再按需求选一个方案执行。官方模型仓库为 `nihui-szyl/h3-ncnn`，默认模型路径 `models/h3`；另有 ModelScope 镜像 `nihuisyzl/h3-ncnn`。

**方案 A：只要文生视频 + 音频（T2VA，约 128GB）**

```
pip install -U huggingface_hub
hf download nihui-szyl/h3-ncnn --local-dir models \
  --include "h3/LICENSE" \
  --include "h3/NOTICE" \
  --include "h3/processor/*" \
  --include "h3/text_encoder/*" \
  --include "h3/vae/decoder.ncnn.*" \
  --include "h3/audio_vae/decoder.ncnn.*" \
  --include "h3/transformer/fl2va/transformer-core.ncnn.*" \
  --include "h3/transformer/fl2va/fixed-build/modulations.ncnn.*" \
  --include "h3/transformer/fl2va/fixed-modulations-bf16-steps50-none.bin"
```

**方案 B：在 A 基础上加首尾帧（FL2VA，额外约 2.9GB）**

```
pip install -U huggingface_hub
hf download nihui-szyl/h3-ncnn --local-dir models \
  --include "h3/vision/*" \
  --include "h3/vae/encoder_spatial.ncnn.*" \
  --include "h3/transformer/fl2va/fixed-modulations-bf16-steps50-video.bin"
```

**方案 C：下载全部（含文生、首尾帧、多模态参考，约 206GB）**

```
pip install -U huggingface_hub
hf download nihui-szyl/h3-ncnn --local-dir models --include "h3/*"
```

下载的是全精度 BF16 权重，体积大、耗时长。装完模型再执行一键启动脚本。

![h3-ncnn-vulkan 功能与基准截图：左侧列出文生视频、首尾帧、多模态参考等能力，右下为 832×480 124 帧下的速度对比](https://i0.wp.com/cdn.skyimg.net/up/2026/12/5/397bf3b3f7ea3651b3a8a05fa1fe38d5.webp)

### 第三步：直接调用命令行

不想用启动脚本，也可以直接跑可执行文件。官方示例：

```
# 文生视频和音频
h3-ncnn-vulkan -p "A red ceramic teapot slowly rotates on a pale oak table in daylight." \
    -s 384,256 -f 56 -o teapot.webm

# 首尾帧
h3-ncnn-vulkan -t fl2va -i first.png -i last.png \
    -p "The red ceramic teapot slowly turns cobalt blue." \
    -s 384,256 -f 124 -o keyframes.webm

# 多模态参考
h3-ncnn-vulkan -t ref2va -i teapot.png --reference-audio tone.wav \
    -p "Using <Picture 1> as the reference, show the teapot rotating slowly. Use <Audio 1> as the sound reference." \
    --reference-short-edge 512 -s 384,256 -f 124 -o reference.webm
```

LoRA 用 `--lora` 加载，重复该参数可组合多个适配器，并按顺序给 `--lora-scale`。官方列出的预设包括 360 Orbit、Character Swap V1/V1.5、Fight Flow V1/V2、Sentinel7 Extreme Realism、Larry H3 Turbo、Pika H3 Flex Turbo、pi-H3 2-step/4-step 等。

## 官方基准：速度到底怎样

原文说要做「实测」，但正文里没有给出生成速度数字。官方 README 提供了基准表，指标是 DiT transformer 第二步的耗时（s/it，数值越小越快）：

**T2VA，832×480、124 帧、14GiB RAM 预算**

| 实现 | 日期 | RX 9060 XT | RTX 3060 |
| --- | --- | --- | --- |
| stable-diffusion.cpp (vulkan) | 2026-11-27 | 83.81 | 375.59 |
| h3-ncnn-vulkan | 2026-12-01 | 51.15 | 101.46 |

**FL2VA，832×480、56 帧、14GiB RAM 预算（RX 9060 XT）**

| 实现 / 模式 | s/it |
| --- | --- |
| stable-diffusion.cpp (vulkan) | 46.19 |
| h3-ncnn-vulkan rough mode 0 | 25.50 |
| h3-ncnn-vulkan rough mode 1 | 23.54 |
| h3-ncnn-vulkan rough mode 2 | 22.53 |
| h3-ncnn-vulkan rough mode 3 | 19.43 |

rough mode 通过复用 K/V 提速，但官方明确提醒：**会改变运动与声音**。默认 mode 0（不缓存），`--kv-cache-mib` 默认上限 6144 MiB。

## 效果示例

原文展示了几组生成结果。下面这组来自宋韵市井提示词：

![文生视频截图：古装女子倚在木质阁楼栏杆上，背景是暖色调街市](https://i0.wp.com/cdn.skyimg.net/up/2026/12/5/9217f3ca91c33e96fb6f7ac75173ad50.webp)

![LocModel 界面展示提示词与生成结果，右侧为阁楼女子和雪景视频预览](https://i0.wp.com/cdn.skyimg.net/up/2026/12/5/b6787a7...