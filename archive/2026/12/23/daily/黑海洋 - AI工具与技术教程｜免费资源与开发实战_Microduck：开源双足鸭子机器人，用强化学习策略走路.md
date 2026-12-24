---
title: Microduck：开源双足鸭子机器人，用强化学习策略走路
url: https://blog.upx8.com/Microduck
source: 黑海洋 - AI工具与技术教程｜免费资源与开发实战
date: 2026-12-23
fetch_date: 2026-12-24T08:04:13.623399
---

# Microduck：开源双足鸭子机器人，用强化学习策略走路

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
Microduck：开源双足鸭子机器人，用强化学习策略走路

# Microduck：开源双足鸭子机器人，用强化学习策略走路

[资源](https://blog.upx8.com/Free)
12-23
·
约 16 分钟
·
黑海洋
·

5,565
·
[1 条评论](#comments)

![四种配色的 Microduck 并排展示：Cream、Graphite、Lavender、Sky，可见头部、喙、双腿与脚掌的配色差异](https://cdn.skyimg.net/up/2026/12/23/0cbc5a408fc69afd97125db470a7ebe5.webp)

## 先看数据

| 项目 | 值 |
| --- | --- |
| 主仓库 | [pollen-robotics/microduck](https://blog.upx8.com/go/aHR0cHM6Ly9naXRodWIuY29tL3BvbGxlbi1yb2JvdGljcy9taWNyb2R1Y2s.089012a485) |
| 策略训练仓库 | [pollen-robotics/microduck\_rl](https://blog.upx8.com/go/aHR0cHM6Ly9naXRodWIuY29tL3BvbGxlbi1yb2JvdGljcy9taWNyb2R1Y2tfcmw.1f486fa2c2) |
| 官网 | [pollen-robotics.com/microduck](https://blog.upx8.com/go/aHR0cHM6Ly9wb2xsZW4tcm9ib3RpY3MuY29tL21pY3JvZHVjaw.35edc31248) |
| Star / Fork | **14,613 / 1,896**（训练仓库 3,094 / 771） |
| 许可 | **Apache-2.0**（仅软件栈；机械与电子设计文件未公开） |
| 主语言 | Rust（训练仓库 Python） |
| 建库 / 最后推送 | 2026-07-29 / 2026-12-21 |
| 未关闭 Issue | 121 |
| 定位 | 可用强化学习策略驱动、可自行训练并替换行为的小型双足机器人 |

14.6k Star、半年内持续高密度提交，且软硬件分仓库维护：本体由 Pollen Robotics 在法国设计、Seeed Studio 在中国生产，软件栈全公开，策略训练链路（`microduck_rl`）也全公开。按官网当前状态，主机为 **$399 预购**（四种配色，税前与运费前），另售充电包、开发包、配件包。

## 一句话判断该不该关注

* 想玩一台**开箱能走、能改策略、能自己训练新动作**的桌面机器人 → 对路，出厂自带 7 个已训练动作，策略以 ONNX 文件形式热加载，不用刷固件。
* 想照着图纸**自己攒一台** → 这条路走不通。官网硬件页明确写着"机械与电子设计文件未发布"，开源的是软件与仿真，不是结构件与电路图。
* 没有实体机器，只想先试策略开发和 daemon 接口 → 有 `scripts/duck-sim`，用 MuJoCo 跑真实守护进程；不买硬件也能参与 Arena 在线联赛。
* 期待通用人形机器人或大模型语音对话 → 不是这个品类。它是 15 自由度、50 Hz 策略控制的玩具级研究平台，没有机械臂，也没有本地大模型对话能力。

## 硬件规格

官网 [hardware 页](https://blog.upx8.com/go/aHR0cHM6Ly9wb2xsZW4tcm9ib3RpY3MuY29tL21pY3JvZHVjay9oYXJkd2FyZS8.41fade22c7) 给出的完整参数，比 README 里"25 cm and 800 g"的一句概括更精确：

![Microduck 室内特写：暖光下站在木地板上的机身，可见颈部、头部与双腿机械结构](https://cdn.skyimg.net/up/2026/12/23/d3f84fd951498a304b4794eee8a07647.webp)

| 分类 | 规格 |
| --- | --- |
| 尺寸 / 重量 | 25 cm 高 × 14 cm 宽，**825 g** |
| 自由度 | **15**：每条腿 5（髋偏航/横滚/俯仰、膝、踝），颈与头 4，喙 1 |
| 舵机 | 15 × Robotis Dynamixel **XL330-M288-T**，单条菊花链总线；髋俯仰、膝、颈俯仰 5 个高负载关节配金属齿轮 |
| 单舵机参数 | 5 V、堵转转矩 0.52 N·m、空载 103 rpm、减速比 288.35:1、4096 步接触式绝对编码器、18 g |
| 主控 | Rockchip **RK3566**（四核 Cortex-A55 + NPU），**1 GB LPDDR4X**、**64 GB eMMC**，头部带散热片与风扇 |
| 控制环 | **50 Hz**，训练好的策略在机器人本机运行 |
| 视觉 / 深度 | 前置摄像头（带红色 REC 灯，画面离开本体时点亮）；ST **VL53L8CX** ToF，8×8 分区，装在面部 |
| 惯性 / NFC | 2 × ST LSM6DSV16X IMU（头、身各一）；ST25R100 读卡器 + 双天线（头顶读标签、喙部读配件） |
| 声音 / 灯光 | 面部麦克风、头部 2 W 单声道扬声器、面部 RGB 手电；SYSTEM / RADIO 状态灯、3 格电量灯、PWR / CHG |
| 电池 | 可拆 **NP-F550** 相机电池（7.2 V 锂电，3200 mAh），机身下方快拆；**最长约 3 小时**，视使用强度 |
| 充电 / 无线 | 背部 USB-C 5 V ⎓ 2 A 机内充电，或双充座；Wi-Fi + 蓝牙；蓝牙手柄随盒附送 |
| 配色 | Cream、Graphite、Lavender、Sky 四种，硬件与软件完全相同 |

舵机坏了能单独换：新舵机拆盒直接装上，机器人会把它自动配置成所替换的关节（见官网 FAQ），开发包里备有 3 个备用舵机。

## 它能做什么

README 里用四段视频演示了四个核心动作，并列出更多内置能力：

| 能力 | 触发方式 / 说明 |
| --- | --- |
| 行走 | 拿起蓝牙手柄直接摇杆驱动，速度跟踪步态 |
| 轮滑 | 装上配件包的滚轮，切到 roller 模式，加载另一套"大脑" |
| 喙部捡物 | 喙贴地、按手柄 **B** 键，铲起并回正 |
| 摔倒自起 | 推倒后自己站起来 |
| 坐下 / 踢球 / 前滚 | 内置动作，其中踢球是一次性出脚后立刻回到步行 |
| 嘎嘎叫与合唱 | 自带音色，`robotd` 内有 13 组情绪动作与音频（angry / curious / laugh / sad / yes 等），另有 chorale 合奏 |
| 特雷门 / 激光跟随 | 用 ToF 深度矩阵当"特雷门"演奏；跟随激光点 |
| 视觉跟随 / 足球 | 检测鸭子或人并跟随；内置 soccer 模式 |
| 自主大脑 | `autod` 打开后自主行为，不依赖手柄持续输入 |
| NFC 标签 | 头部碰标签即可配对手柄，或切换 walk / roller / laser / soccer；标签可自己写 |

![发布海报：四人围坐绿色场地玩两只 Microduck，配 "PLAY!" 漫画字](https://cdn.skyimg.net/up/2026/12/23/ec54a8234c8ee24662d4b124b588a1af.webp)

**关于 README 里的四段演示视频**： walking（356a6011-…）和 rolling（abfbf250-…）两段原链接实测返回 `HTTP 206 video/mp4` 可访问；拾取（7e70c1da-…）与自起（3eef63a5-…）两段原 GitHub 附件链接当前返回 `HTTP 404`，稿件仅保留文字说明，未嵌入失效链接。

## 软件架构：8 个守护进程，一条 JSON-RPC 契约

README 把它概括成"几个守护进程"，而 [架构文档](https://blog.upx8.com/go/aHR0cHM6Ly9naXRodWIuY29tL3BvbGxlbi1yb2JvdGljcy9taWNyb2R1Y2svYmxvYi9tYWluL2RvY3MvZGVzaWduL2FyY2hpdGVjdHVyZS5tZA.a5028af136) 给出的是完整设计：**一块板子上 8 个 daemon，通过 Unix socket 通信，JSON-RPC 2.0 每行一个对象**。

| 守护进程 | 职责 |
| --- | --- |
| `robotd` | **唯一碰电机的进程**。独占 15 舵机 + IMU 的串口总线，跑 50 Hz 控制环与安全限幅 |
| `configd` | Wi-Fi、机器人身份、手柄配对、电源与状态指示 |
| `updaterd` | 安装签名发布包，启动后健康门控，异常则回滚 |
| `btd` | 手机 App 走蓝牙的路径 |
| `padd` | 读取蓝牙手柄 |
| `autod` | 打开后由机器人自己决定行为 |
| `mediad` | 通过 WebRTC 推摄像头画面 |
| `tofd` | 发布面部 8×8 深度矩阵，只发布不响应请求 |

关键设计有三点，直接决定了这套系统怎么调、怎么救：

1. **客户端发"意图"，`robotd` 决定能不能执行。** 速度、看向哪、站起来都是 intent，安全层在 `robotd` 内部做夹取与跌倒判定。其他进程无法直接下电机命令。
2. **`configd`、`updaterd`、`btd` 不依赖 `robotd` 存活。** 控制环起不来的时候恰恰需要重配 Wi-Fi、更新或回滚，所以这三者是恢复路径，没有 systemd 依赖、不带 ML 运行时、不挂媒体栈。
3. **所有客户端说同一种 API。** 手机 App、Web 控制台、手柄、你写的脚本，都发同一套 JSON-RPC 调用，只是暴露的方法子集不同。

更新链路也按这个思路做：签名校验 → 原子切换 → 启动后 `robot.health` 健康门控 → 失败自动回滚，支持安装、回滚、钉住版本。

## 上手：机内命令与笔记本工具

官方文档 [cheatsheet.md](https://blog.upx8.com/go/aHR0cHM6Ly9naXRodWIuY29tL3BvbGxlbi1yb2JvdGljcy9taWNyb2R1Y2svYmxvYi9tYWluL2RvY3Mvcm9ib3QvY2hlYXRzaGVldC5tZA.3effff895c) 有 1800 行，全部命令取自发货分支的 `--help`。**只读命令不需要权限，任何会改变机器人状态的命令需要 `sudo`**（或把用户加入 `configd` 的 `--allow-user` / `updaterd.toml` 的 `allow_uids`）。

### 机内 `robotctl`

```
# 先跑这两条：版本对齐状态 + 软硬件整体健康
robotctl version
robotctl health

# 实时看控制环：期望值 vs 实际执行、关节角、IMU 投影重力、跌倒判定、实际环频率、电池与最热舵机
robotctl monitor

# 查看 / 更新 / 回滚守护进程
robotctl update status
robotctl update check daemon
sudo robotctl update apply daemon
sudo robotctl update rollback daemon
robotctl update log
```

`robotctl monitor` 是排查"我推了摇杆但它不动"的第一入口：它会把安全限幅原因直接写出来，例如 `deadman — no intent arrived recently, velocity zeroed`。终端宽度够时右侧还会用与训练一致的可视模型按实测关节角画出机器人姿态，并叠加 ToF 点云与足迹里程轨迹；`d` 开关姿态视图，`[` / `]` 旋转，`p` 看手柄原始输入流。

注意里程轨迹**没有磁力计**，是相对运动、会漂移，回答的是"有没有走成圈"，不是"绝对坐标在哪"。

### 笔记本 `duckctl`：不联网、不 ssh

[duckctl.md](https://blog.upx8.com/go/aHR0cHM6Ly9naXRodWIuY29tL3BvbGxlbi1yb2JvdGljcy9taWNyb2R1Y2svYmxvYi9tYWluL2RvY3Mvcm9ib3QvZHVja2N0bC5tZA.d035e0db0d) 对应的是手机 App 的命令行替身，通过 BLE 直连，适合从未配过 Wi-Fi 的新机：

```
# Linux / macOS / Windows，装了 uv 即可
uvx duckctl --name <robot-name> info

# macOS / Linux 用 Homebrew
brew install pierre-rouanet/tools/duckctl

# 取 main 分支最近一次构建
curl -fsSL https://raw.githubusercontent.com/pollen-robotics/microduck/main/scripts/install-duckctl.sh | sh
```

Windows PowerShell 可直接拉 `daemon-dev-main` 预发布里的 `duckctl-windows-x86_64.zip` 解压使用；有 Rust 工具链也能 `cargo install --path duckctl`。

## 策略：slot、skill 与社区仓库

这套机器人把行为拆成两类文件，都是 ONNX 网络，换策略不用发版、不用重启：

* **slot（7 个）**：默认持续运行的策略，如步行步态、站立网络。
* **skill**：被点名才触发的动作，如踢球、鞠躬；`ground_pick` 与 `sit_toggle` 由机器人自身驱动，不改槽位。

```
# 看当前 7 个 slot 和所有 skill
robotctl policy list

# 检查 / 更新官方策略集（--version v1 可退回旧版）
robotctl policy check
sudo robotctl policy update

# 热加载自己的 ONNX 文件，或恢复默认
sudo robotctl policy load walk /home/microduck/my_walking.onnx
sudo robotctl policy reset walk

# 搜社区策略
robotctl policy search microduck
```

默认只从 `pollen-robotics` 拉策略。要加载社区策略，先在 `sudo robotctl configure` 里把 `policy.allow_community` 设为 `true`，然后：

```
sudo robotctl policy load walk RemiFabre/microduck-flamingo-cycle
```

仓库名就够，`@v2` 指定修订版，`:policy.onnx` 指定多文件仓库里的文件名。官方文档把边界写得很直白：**陌生人发布的策略没有经过任何审核**，真正兜底的是关节限位、跌倒反射和形状门控；第一次试社区策略时把机器人架在支架上。 manifest 声明不兼容（观测宽度不对、daemon 版本过高、机型不符）会在下载前拒绝，没有 manifest 的则在加载时按常规检查。

## 没有实体机器：模拟器和 Arena

`scripts/duck-sim` 用 MuJoCo 里的 `duck-body` 驱动**真实守护进程**：控制环、策略、安全、IPC、`robotctl`、控制台、更新器全部与真机一致，只有机身被替换。开发 `microduck_rl` 时还要准备它的 venv，因为 `duck-body`、场景与 `libonnxruntime` 都在那边。

模拟器能验 daemon 与客户端层面的任何东西，**不能验驱动层**：Dynamixel 总线、BLE 射频、摄像头 ISP、NPU 与硬件编码器都没有建模，这些 bug 只能在真机上暴露。

官网还有免费的 **Microduck Arena**：在仿真里训练策略，发到 Hugging Face，和别人的策略同场竞速，服务端计时，每个指令速度跑 5 次扰动起点，摔倒按超时计。项目包括 2 m 冲刺、1.5 m 8° 上坡、2 m 轮滑冲刺、6 m 潜行"偷袜子"、每周拔河杯、才艺投票。...