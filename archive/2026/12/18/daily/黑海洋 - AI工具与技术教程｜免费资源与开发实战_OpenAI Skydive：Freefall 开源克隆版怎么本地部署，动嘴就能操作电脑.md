---
title: OpenAI Skydive：Freefall 开源克隆版怎么本地部署，动嘴就能操作电脑
url: https://blog.upx8.com/OpenAI-Skydive-Freefall
source: 黑海洋 - AI工具与技术教程｜免费资源与开发实战
date: 2026-12-18
fetch_date: 2026-12-19T07:11:00.964018
---

# OpenAI Skydive：Freefall 开源克隆版怎么本地部署，动嘴就能操作电脑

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
OpenAI Skydive：Freefall 开源克隆版怎么本地部署，动嘴就…

# OpenAI Skydive：Freefall 开源克隆版怎么本地部署，动嘴就能操作电脑

[资源](https://blog.upx8.com/Free)
12-18
·
约 14 分钟
·
黑海洋
·

4,946

![OpenAI Skydive 概念图：笔记本上通过对话让 AI 自动操作界面](https://cdn.skyimg.net/up/2026/12/18/888a3d7ad199e05bc1ef718b3c2ce135.webp)

OpenAI 刚推出 Skydive——一种"动动嘴就能操作电脑"的全新交互方式。你只需用语音或文字说出想做什么，它实时观察屏幕、自动规划并执行点击、输入、滚动等操作。你负责发号施令，AI 负责动手。

更快的反应来自开源社区：Skydive 发布不到 24 小时，两个开源平替就出现在 GitHub。其中一个叫 **Freefall**，短时间内收获数万星标，支持 macOS / Windows / Android，能接入 OpenAI、Claude、Gemini 等主流模型，也能通过 Ollama、LM Studio 或 LocModel 在本地跑。

**先把结论说清楚**：这条赛道现在有三个同名却完全不同的仓库——官方 macOS 主项目、第三方 Windows 桌面版、第三方 Android 实验移植。原文把它们混着讲了，星数、模式数量、"不消耗 Token"的说法都有水分。下面按仓库逐一拆开，给你一份能真正照着装、也知道数据会去哪的教程。

## 一、三个 Freefall 项目，先别搞混

原文说"一款名为 Freefall 的开源项目两天狂揽 2.5 万星，支持 Win/mac/安卓"。严格讲，这是**三个不同作者、不同代码库**的项目，不能当成一个来看。以下为核对时的实查数据（GitHub API，2026-12-18）：

| 项目 | 仓库 | 作者 | 定位 | Star | Fork | 许可 | 语言 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Freefall 主项目 | `walidboulanouar/freefall` | walidboulanouar | macOS 菜单栏应用，Windows/Linux 为 preview | 28,796 | 5,024 | MIT | Python |
| Windows 桌面版 | `lingdujieshuo/freefall-windows` | lingdujieshuo | 第三方做的 Windows 托盘应用，本文部署重点 | 11 | 3 | MIT | Python / Rust / Tauri 2 |
| Joyride（安卓） | `fundotinc/joyride` | fun.inc | 第三方 Android 实验性移植 | 298 | 45 | MIT | Kotlin |

几点要说透：

* **2.5 万星指的是第一个（macOS 主项目）**，而且这是发布早期数字；核对时它已约 2.88 万星。Windows 桌面版这个仓库只有 11 星，是刚起步的第三方封装，别以为下的是官方客户端。
* 三者的关系：Windows 版和安卓版都是**在主项目代码或思路之上另做的移植**，不是官方发布。出问题要找对应仓库，别去主项目提 Issue。
* 主项目创建于 2026-12-15，Windows 版创建于 2026-12-17，安卓版创建于 2026-12-16——从时间线看，确实是 Skydive 发布后几天内密集涌现的产物。

## 二、Windows 桌面版能做什么

![Freefall Windows 桌面版界面：任务面板、模型设置与语音设置](https://cdn.skyimg.net/up/2026/12/18/3652c3d8bb6e2da21d8c69a78e9bd7ee.webp)

原文重点演示的 Windows 版，实际是 `lingdujieshuo/freefall-windows` 这个仓库。它在上游 Rust 共享核心之上做了一层完整的托盘应用，主打"中文可用 + 本地免费模型 + 随时能停"。功能清单如下：

* **托盘应用 + 三语面板**：简体中文、繁體中文、英文界面。输入任务或按住说话下指令，实时看到它的思考过程、每一步命令和执行结果。
* **按住说话**：默认快捷键 `Ctrl+Alt+Space`，松开即发送，中文语音识别（`zh`）。
* **四种操作模式**（原文写"三种"，实际是四种，见下表）。
* **屏幕浮层**：一个小水滴飞到它要点击的位置，画出圈、箭头和高亮；默认向 Windows 请求从屏幕捕获中隐藏浮层和主面板，可分别开启录制。
* **本次任务授权**：接管和后台模式启动时可选"允许本次任务"或"逐步确认"，60 秒不选自动取消。
* **随时停止**：连按两次 `Esc` 停止一切；你一动鼠标或键盘，接管模式立即暂停。
* **LocModel 本机模型（默认）**：配合 LocModel 在自己电脑上跑模型，截图和对话不出本机；设置里一键"检测 LocModel"自动填地址和模型。
* **任意模型**：OpenRouter、OpenAI、Anthropic、Gemini、DeepSeek，本机 Ollama / LM Studio，以及任意 OpenAI 兼容接口（硅基流动、阿里百炼、vLLM 等）。
* **Key 只存 Windows 凭据管理器**：只在启动"大脑"时交给它，不写入任何文件。

### 四种模式怎么选

| 模式 | 做什么 | 鼠标键盘 | 你介入时 |
| --- | --- | --- | --- |
| 演练（默认） | 只标出要点在哪里，不真的发送操作 | 不动 | 当前命令停止 |
| 指引 | 讲解并飞到对应位置，只说不做 | 不动 | 无影响，本就是给你看 |
| 后台 | 只在选定的一个应用里用 UI 自动化操作 | 不动你的指针 | 你继续用其他应用，互不干扰 |
| 接管 | 真实控制鼠标键盘，需先在设置里同意 | 会移动 | 你一动键鼠立即暂停并释放 |

官方主项目（macOS 版）里这四种叫 Dry-run / Guide / Background / Drive，含义对应；Windows 版换成了中文叫法，把 Drive 译成了"接管"。**新手从演练模式起步**，看它怎么理解你的指令，确认无误再切后台或接管。

## 三、工作原理：一个"大脑"加一个"手"

理解这条链路，才知道数据往哪走、断在哪：

```
麦克风 / 输入框 ──► 大脑（Python，127.0.0.1，随应用启动）──► 模型服务商
      ▲                     │  一行一条命令：click / type / press / scroll ...
      │                     ▼
  面板 + 浮层  ◄──  Windows 客户端（Rust）：截屏、UI 自动化、鼠标键盘、安全闸
```

* **大脑**：就是上游的 Python 规划器（`freefall serve`），只监听本机回环地址 `127.0.0.1`，用一次性的"主人令牌"（HMAC 证明）只服务这个应用，其他本地程序连不上。
* **Windows 客户端**：上游 Rust 共享核心（协议、会话、安全与隐私规则）加 Windows 后端——`Windows.Graphics.Capture` 截屏、UI Automation 读取控件（**从不读取密码框**）、SendInput / 窗口消息输入、低级键鼠钩子（两次 Esc、接管暂停）。
* **托盘应用**（`clients/windows-app`，Tauri 2）：负责界面、设置、语音、确认弹窗和浮层。

模型每输出一行命令（click / type / press / drag / scroll …），客户端立刻执行一行。所以你能看到它"边想边动手"，而不是憋半天一次性执行。

## 四、本地部署：下载安装 Windows 版

![GitHub 上的 Freefall for Windows 仓库 README 首页](https://cdn.skyimg.net/up/2026/12/18/0508e5217439a757dca2bc43463a0089.webp)

### 1. 下载

去 `lingdujieshuo/freefall-windows` 的 Releases 页，当前版本 **v0.2.8**（2026-12-18 发布，更新为新增繁體中文）：

| 版本 | 文件 | 用法 |
| --- | --- | --- |
| 安装版 | `Freefall_0.2.8_x64-setup.exe`（约 63.7 MB） | 按当前用户安装，无需管理员权限 |
| 免安装版 | `Freefall_0.2.8_x64-portable.zip`（约 96.7 MB） | 完整解压到较短路径（如 `D:\Freefall`），双击 `freefall-desktop.exe`，保留同目录的 `brain` 文件夹 |

**环境要求**：Windows 10 2004 或更高（推荐 Windows 11），需 WebView2 运行时（Win10/11 已自带）。两个版本都内置 Python 运行环境，但视觉模型和离线语音模型要另行准备。

### 2. 校验文件（重要）

程序**尚未签名**，Windows 可能拦截。下载后先用 PowerShell 校验哈希：

```
Get-FileHash .\Freefall_0.2.8_x64-setup.exe -Algorithm SHA256
```

把结果与 Releases 页里的 `SHA256SUMS.txt` 对照，一致再运行。切换版本前，先从系统托盘退出正在运行的 Freefall。

### 3. 快速上手四步

1. 打开 Freefall，右上角 ⚙ 进设置。
2. 选**规划模型（必须能看图）**：
   * **本机免费（默认）：LocModel**。在 LocModel 的"运行"页启动一个带"看图"标签的模型（如 Qwen3.6、Gemma 4），回 Freefall 设置点"检测 LocModel"，不用填 Key。
   * 想省事：OpenRouter，一个 Key 用几百个模型，默认 `google/gemini-3.1-flash-lite`。
   * 用 DeepSeek：填 `DEEPSEEK_API_KEY`（注意 `deepseek-v4-pro` 不能看图）；DeepSeek Key 也能做语音识别。
   * 也支持 Ollama（`ollama pull qwen3-vl:8b`）和 LM Studio。
   * 只想先看能不能跑：服务商选"演示"，不需要 Key。
3. 配**语音**：设置 → 语音 → 离线语音模型，下 Whisper Small（250 MB）或 Whisper Turbo（1.1 GB，更准）。下完就能离线识别中文，声音不出电脑；没翻墙就勾"用国内镜像下载"。语音转文字保持"自动"。
4. 点"保存并重启大脑"，右上角变绿色"就绪"，就能下任务了。

### 4. macOS 版与安卓版

* **macOS 版**：官方主项目，v0.3.0（2026-12-17）支持 **macOS 14+ 且限 Apple 芯片**，不支持 Intel Mac；也提供未签名 MSI（Windows）和 AppImage（Linux）作为 preview。
* **安卓版 Joyride**：![安卓手机上运行的 Joyride 演示](https://cdn.skyimg.net/up/2026/12/18/3d32579501de560bf1f31c8d40162331.webp) 这是 `fundotinc/joyride` 做的实验性移植，ARM64 + Android 13 以上才能装。用法和上桌面版不同：解包后**用 ChatGPT 账号登录**，开启无障碍里的 Joyride Controls，点 Start 才开始。会话中它会把屏幕和麦克风音频发给 OpenAI，**10 分钟自动结束**。原文说"安卓版操作很流畅，自己下载用"，但没告诉你它必须登录 ChatGPT、数据发 OpenAI——这是选它之前必须知道的。

原文还给了几个第三方备用网盘（`git.cloudeop.com`）链接。这类镜像不在官方仓库里，本稿未逐一验证可用性；能连 GitHub 就优先走官方 Releases。

## 五、把原文的几处说法说准

这一节是核对上游仓库后必须修正的地方，照抄原文容易踩坑：

| 原文说法 | 实际情况 |
| --- | --- |
| "Freefall 两天 2.5 万星，支持 Win/mac/安卓" | 2.5 万星指 macOS 主项目早期数字（核对时约 2.88 万），且 Windows / 安卓版是**另外两个第三方仓库**，星数分别只有 11 和 298 |
| "无限 API、不消耗 Token" | 只有接 LocModel / Ollama / LM Studio 等**本地模型**时才不花 API 钱；接 OpenAI、Claude、Gemini、DeepSeek、OpenRouter 等云端模型照样按量计费。零成本成立的前提是本地跑 |
| "三种操作模式" | 实际是**四种**：演练 / 指引 / 后台 / 接管；官方 macOS 版对应 Dry-run / Guide / Background / Drive |
| "动嘴就能操作电脑，免费替代 Skydive" | Skydive 是 OpenAI 的商业产品（ChatGPT Pro，$100/月起）；Freefall 是开源替代，免费指的是软件本身，模型费用另算 |
| "安卓版流畅，自己下载用" | 安卓版 Joyride 必须登录 ChatGPT，屏幕与麦克风音频发给 OpenAI，会话 10 分钟自动结束 |
| "上游 Windows 部分只能演练、没有界面" | 这是 Windows **第三方桌面版**仓库的说法；官方主项目 v0.3.0 已提供未签名 MSI（preview），两边口径不同 |

## 六、上手前必须知道的几件事

1. **屏幕内容会发给模型**。无论 Windows 版还是 macOS 版，运行时都把屏幕画面流式传给所选模型；选云端模型就意味着把屏幕上看到的东西发给了第三方。要完全留在本地，就配 LocModel / Ollama / LM Studio 这类本地模型。
2. **危险操作有确认闸**。发送、删除、提交、付款、输入密码这类动作会要求确认；别为了"流畅"去关掉这些确认。
3. **接管模式会真的动你的鼠标键盘**。不过从演练模式起步，熟悉它的命令粒度，再逐步放开权限。
4. **两次 Esc 是紧急刹车**，任何模式下都生效；接管模式下你一动键鼠它也会暂停。
5. **可执行文件未签名**。Windows 版、macOS 版都还没做开发者签名，首次运行会被系统拦。校验哈希后，按系统提示手动放行。
6. **视觉模型是硬要求**。规划模型必须能看图，纯文本模型（例如原文提到的 `deepseek-v4-pro`）跑不了这套流程。
7. **内存与显存**：本地跑视觉模型对配置有要求，具体看所选模型的体积；先用"演示"服务商验证链路，再决定下多大的模型。

## 七、常见问题

**Q：一定要科学上网吗？** A：不一定。全程用 LocModel / Ollama / LM Studio 本地模型 + 离线语音模型，可以完全走本机。只有接海外云端模型才需要相应网络条件；国内模型（DeepSeek、硅基流动、阿里百炼）走国内接口即可。

**Q：Key 会存到哪？** A：Windows 版存在凭据管理器，只在启动"大脑"时交给它，不写文件。服务器侧数据去向取决于你选的模型服务商。

**Q：能读密码框吗？** A：不能。UI Automation 明确不读取密码框的值；但屏幕上其他区域仍可能被捕获，所以涉及敏感操作时用演练模式或干脆退出。

**Q：和 Computer Use 类工具有什么区别？** A：Freefall 走的是"连续屏幕流 + 规划器逐行输出命令"的路子，且模型可换、可不联网；Skydive 绑定 OpenAI 生态、按 ChatGPT Pro 订阅收费。

**Q：三个版本该装哪个？** A：Mac（Apple 芯片）装官方主项目；Windows 装第三方桌面版 v0.2.8；安卓装 Joyride（但要接受登录 ChatGPT 与数据外发）。它们不是同一份代码，选前先看清楚。

---

**项目地址**

* Freefall 主项目（macOS）：`https://githu...