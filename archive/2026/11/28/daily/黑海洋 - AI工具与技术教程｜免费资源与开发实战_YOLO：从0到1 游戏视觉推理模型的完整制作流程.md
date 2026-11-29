---
title: YOLO：从0到1 游戏视觉推理模型的完整制作流程
url: https://blog.upx8.com/YOLO-0-1
source: 黑海洋 - AI工具与技术教程｜免费资源与开发实战
date: 2026-11-28
fetch_date: 2026-11-29T09:40:55.405954
---

# YOLO：从0到1 游戏视觉推理模型的完整制作流程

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
YOLO：从0到1 游戏视觉推理模型的完整制作流程

# YOLO：从0到1 游戏视觉推理模型的完整制作流程

[资源](https://blog.upx8.com/Free)
11-28
·
约 43 分钟
·
黑海洋
·

5,288

![YOLO：从0到1 游戏视觉推理模型的完整制作流程](https://i0.wp.com/cdn.skyimg.net/up/2026/11/28/7a3facf16729702ec0961216d3cc5075.webp)

本文记录一套完整的边缘端视觉推理模型制作流程：从画面采集、标注体系设计、半自动标注提效、训练、量化导出，到最终部署到基于 RK3588 的硬件推理盒（YU AI）。目标场景是 FPS 游戏的实时目标检测与瞄准辅助和监控场景高精准识别人脸，输入是 HDMI 采集的 1080p 画面，输出是检测框坐标。

## 1. 先想清楚终局形态

绝大多数人做这类项目失败，不是因为模型训不好，而是因为**做到一半才发现输入尺寸不对、类别顺序不对、预处理不一致**，全部推倒重来。

所以在写第一行代码之前，先把终局定死。本文的目标终局是：

```
游戏 PC ──HDMI──▶ 采集卡 ──▶ RK3588 板卡
                                │
                    ┌───────────┼───────────┐
                    ▼           ▼           ▼
                 板载 NPU    Hailo-8    外接 RTX
                 (RKNN)      (HEF)      (TensorRT)
                    └───────────┼───────────┘
                                ▼
                        检测框 + 目标跟踪
                                ▼
                      PID 控制 + 拟人化平滑
                                ▼
                        USB HID 鼠标输出
```

这条链路决定了四个硬约束，必须先钉住：

| 约束 | 值 | 为什么不能改 |
| --- | --- | --- |
| 模型家族 | YOLOv5 / v5u / v8 / v11 / v26 | 设备端固件只认这几族的输出格式 |
| 输入尺寸 | 320×320、416×416、640×640 | 固件按固定 shape 建推理上下文，非标尺寸直接报错 |
| 预处理 | RGB，/255 归一化，letterbox 或中心裁剪 | 与设备端不一致会导致坐标整体偏移 |
| 输出 | 原始检测头张量（未解码） | 解码与 NMS 在设备端做，你交解码后的反而对不上 |

把这四条写在纸上贴显示器边上。后面每一次导出前都对照一遍。

---

## 2. 环境清单

### 训练机（必须有 NVIDIA 显卡）

```
OS      Ubuntu 22.04 或 Windows 11 + WSL2
GPU     RTX 3060 12G 起步，显存越大 batch 越大
CUDA    12.1+
Python  3.10
```

```
conda create -n aim python=3.10 -y
conda activate aim
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu121
pip install ultralytics onnx onnxsim onnxruntime-gpu opencv-python numpy tqdm
```

国内网络慢就加清华源：

```
pip install -i https://pypi.tuna.tsinghua.edu.cn/simple ultralytics onnx onnxsim opencv-python
```

### 转换机（必须 x86 Linux）

RKNN 工具链只能在 x86\_64 的 Ubuntu 上跑，**不能在这块 ARM 板子上跑，也不能在 Windows 上跑**。这是新手第一个大坑，很多人买完板子才发现转不了模型。

```
# 推荐用 Docker，避免依赖地狱
docker pull rockchip/rknn-toolkit2:2.0.0
docker run -it --rm -v $(pwd):/work rockchip/rknn-toolkit2:2.0.0 bash
```

或者 WSL2 Ubuntu 22.04 里装：

```
pip install rknn-toolkit2==2.0.0
```

Hailo 侧另外装：

```
pip install hailo_model_zoo
# 以及 Hailo Dataflow Compiler（需从 Hailo 开发者中心下载 whl）
```

### 标注工具

推荐 **X-AnyLabeling**，它内置了 SAM 辅助分割，画一个框周围自动吸附轮廓，标人头这种小目标比 labelImg 快三倍。

```
pip install anylabeling
anylabeling
```

---

## 3. 阶段一：画面采集

### 3.1 素材从哪来

按价值从高到低排：

1. **观战视角录屏**。视角稳定、无手部遮挡、有干净的第三人称构图，标注成本最低。缺点是构图与实战第一人称不同。
2. **训练场固定靶**。目标姿态可控，适合冷启动阶段标一批高质量样本。缺点是分布太窄，光照和遮挡几乎为零。
3. **实战录屏**。分布最真实，但画面抖动、枪口火焰、烟雾遮挡严重，标注成本最高。占总量 30% 左右即可。

三者混合配比建议 **4 : 2 : 4**。只用实战数据训不出干净模型，只用训练场数据换图就崩。

### 3.2 录制参数

训练数据**不需要** 240fps。模型看的是单帧，帧率只影响你采到多少独立场景。

| 参数 | 建议值 | 原因 |
| --- | --- | --- |
| 分辨率 | 1920×1080 | 与部署采集一致，避免分辨率域偏移 |
| 帧率 | 120fps | 运动模糊少，抽帧后样本更清晰；60fps 在快速转身时会糊 |
| 编码 | NVENC HEVC，CQP 20 | 码率控制在 40Mbps 内，画质与体积平衡 |
| 色彩 | 不要开 HDR | HDR 转 SDR 会改变色调，模型学到错误的颜色分布 |

OBS 设置：输出模式选"高级"，编码器 NVENC HEVC，CQP 20，关键帧间隔 2 秒。

### 3.3 抽帧：必须做帧差去重

直接按固定间隔抽帧，会抽到大量几乎相同的静止画面，浪费标注工时。用帧差过滤：

```
# extract.py —— 帧差去重抽帧
import cv2, os, argparse
import numpy as np

def extract(video, out_dir, step_ms=400, diff_thr=6.0, max_side=1920):
    os.makedirs(out_dir, exist_ok=True)
    cap = cv2.VideoCapture(video)
    fps = cap.get(cv2.CAP_PROP_FPS) or 60
    step = max(1, int(fps * step_ms / 1000))
    print(f"fps={fps} step={step}")
    prev, idx, saved = None, 0, 0
    while True:
        ok, frame = cap.read()
        if not ok:
            break
        if idx % step == 0:
            h, w = frame.shape[:2]
            if max(h, w) > max_side:
                s = max_side / max(h, w)
                frame = cv2.resize(frame, (int(w*s), int(h*s)), interpolation=cv2.INTER_AREA)
            g = cv2.cvtColor(cv2.resize(frame, (320, 180)), cv2.COLOR_BGR2GRAY).astype(np.int16)
            if prev is None or np.abs(g - prev).mean() > diff_thr:
                cv2.imwrite(f"{out_dir}/{saved:06d}.jpg", frame,
                            [cv2.IMWRITE_JPEG_QUALITY, 95])
                saved += 1
                prev = g
        idx += 1
    cap.release()
    print(f"total frames={idx}, saved={saved}")

if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    ap.add_argument("--video", required=True)
    ap.add_argument("--out", required=True)
    ap.add_argument("--step_ms", type=int, default=400)
    ap.add_argument("--diff", type=float, default=6.0)
    a = ap.parse_args()
    extract(a.video, a.out, a.step_ms, a.diff)
```

`diff_thr` 调到 6.0 大约能过滤掉 40%–60% 的重复帧。抽完先肉眼翻一遍，删掉纯界面、纯天空、加载画面的垃圾帧——这些混进训练集会教模型把 HUD 当成目标。

---

## 4. 阶段二：标注体系设计

### 4.1 类别：少即是多

新手最常见错误是搞十几个类别：不同干员、不同部位、载具、箱子、无人机……结果每类样本都不够，模型全面平庸。

**四类足够，且必须按这个顺序**：

```
0: head      头部
1: body      躯干
2: downed    倒地 / 救援中
3: decoy     诱饵 / 假人 / 无人机 / 载具
```

为什么 3 类必须有 decoy：

* 游戏里有大量轮廓接近人形的非目标物体：战术假人、诱饵弹生成的幻影、悬停无人机、远处载具轮廓
* 不单独设类，模型只能把它们硬塞进 body 类，置信度通常 0.4–0.6，正好落在你设的阈值区间里，导致误锁
* 设成独立类后，在控制端把 decoy 的权重设 0，等于硬件层直接忽略

这是体验提升最大的一个设计，成本只有一个类别。

### 4.2 框怎么画

| 类别 | 框法 | 常见错误 |
| --- | --- | --- |
| head | 紧贴头部轮廓，含头盔但不含肩膀 | 标松了，瞄点会落到脖子上 |
| body | 从肩线到胯线，不含腿 | 标成"人形全身框"，导致瞄点下坠 |
| downed | 倒地姿态的整体轮廓 | 和 body 混标 |
| decoy | 整体轮廓 | 漏标远处的小无人机 |

**body 不含腿**很重要。控制端按"框内相对高度比例"算瞄点，全身框的 0.45 位置在大腿，胸线框的 0.45 位置在胸口。差这 30cm 在 50m 外就是打空。

### 4.3 标注格式

YOLO txt 格式，每张图一个同名 txt：

```
<class_id> <cx> <cy> <w> <h>
```

全部归一化到 0–1。`cx cy` 是框中心，`w h` 是框宽高。

X-AnyLabeling 导出时选 "YOLO" 格式，它自动生成 labels 目录。

### 4.4 冷启动：先标 500 张

500 张是能训出可用粗模型的最低量。按分布分配：

| 场景 | 张数 | 说明 |
| --- | --- | --- |
| 室外白天 | 150 | 光照充足，主要分布 |
| 室内 / 暗处 | 150 | 三角洲室内场景多，必须覆盖 |
| 烟雾 / 火光 / 爆炸 | 80 | 遮挡样本，防漏检 |
| 远距离小目标 | 80 | 目标高度 < 30px，最难的部分 |
| 载具 / 无人机 | 40 | decoy 类样本 |

每张图要包含多个目标，平均每张 3–5 个框。单目标图对检测任务的贡献很低。

---

## 5. 阶段三：半自动标注

这一步决定整个项目的工期。手标 5000 张要两周，半自动只要两天。

### 5.1 流程

```
手标 500 张 ──▶ 训粗模型 ──▶ 批量伪标签 ──▶ 人工只修错 ──▶ 再训
    (1天)        (2小时)      (20分钟)      (1.5天)
```

### 5.2 训粗模型

```
yolo detect train model=yolov8n.pt data=delta_coarse.yaml \
  imgsz=640 epochs=60 batch=16 device=0 patience=15
```

60 轮就够。粗模型的目标不是准，是**召回率够高**——宁可多框错，也别漏框。漏的框人工补成本高，多出来的框删掉只要一次点击。

### 5.3 批量伪标签

```
yolo predict model=runs/detect/train/weights/best.pt \
  source=frames_all/ \
  save=True save_txt=True save_conf=True \
  conf=0.25 iou=0.5 \
  project=pseudo runs_name=v1
```

`conf=0.25` 故意压低。粗模型置信度分布不准，0.25 能捞到更多真目标。批量跑完，把 `labels/` 复制到待修目录。

### 5.4 人工修

用 X-AnyLabeling 打开，加载已有 YOLO 标注，只做三件事：

1. 删掉明显错误的框
2. 补上漏掉的目标
3. 修正 head/body 混淆

不要重新画所有框。这一步的工时大约是纯手标的 25%。

### 5.5 迭代两轮

第一轮伪标签 2000 张，修完再训一版，confidence 提到 0.35 再生成第二轮 3000 张。两轮之后总样本 5000+，模型基本可用。

**关键纪律：伪标签的错必须修。** 不修的伪标签会形成误差累积，第二版模型比第一版还差，这是很多人卡住的原因。

---

## 6. 阶段四：数据集组织

### 6.1 目录结构

```
delta_yu/
├── images/
│   ├── train/     # 8000 张
│   └── val/       # 1000 张
├── labels/
│   ├── train/
│   └── val/
└── delta_yu.yaml
```

划分脚本，注意**必须按场景分层**，不能纯随机：

```
# split.py —— 分层划分，避免 val 集全是一种地图
import os, random, shutil
from pathlib import Path

SRC_IMG = Path("frames_labeled")
SRC_LBL = Path("labels_labeled")
DST = Path("delta_yu")
VAL_RATIO = 0.11
random.seed(42)

pairs = []
for img in sorted(SRC_IMG.glob("*.jpg")):
    lbl = SRC_LBL / (img.stem + ".txt")
    if lbl.exists():
        pairs.append((img, lbl))

# 按文件名前缀分组（录屏文件名带地图/场景前缀时有效）
groups = {}
for img, lbl in...