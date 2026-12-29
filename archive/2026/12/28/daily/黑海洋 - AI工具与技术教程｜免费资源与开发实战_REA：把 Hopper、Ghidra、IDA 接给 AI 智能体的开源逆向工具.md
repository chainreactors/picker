---
title: REA：把 Hopper、Ghidra、IDA 接给 AI 智能体的开源逆向工具
url: https://blog.upx8.com/REA-Hopper-Ghidra-IDA-AI
source: 黑海洋 - AI工具与技术教程｜免费资源与开发实战
date: 2026-12-28
fetch_date: 2026-12-29T08:58:46.656640
---

# REA：把 Hopper、Ghidra、IDA 接给 AI 智能体的开源逆向工具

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
REA：把 Hopper、Ghidra、IDA 接给 AI 智能体的开源逆向工具

# REA：把 Hopper、Ghidra、IDA 接给 AI 智能体的开源逆向工具

[资源](https://blog.upx8.com/Free)
12-28
·
约 16 分钟
·
黑海洋
·

1.2万

![REA 的像素风格 logo：蓝色字母 REA，下方两行黑字 REVERSE ENGINEER ANYTHING](https://cdn.skyimg.net/up/2026/12/28/35dcb8be7e1306f2353985edb4830426.jpg)

## 先看数据

| 项目 | 值 |
| --- | --- |
| 主仓库 | [morluto/rea](https://blog.upx8.com/go/aHR0cHM6Ly9naXRodWIuY29tL21vcmx1dG8vcmVh.8890feb649) |
| 官网 / 文档 | [rea.tools](https://blog.upx8.com/go/aHR0cHM6Ly9yZWEudG9vbHMv.02107d2ca6)（有简体中文） |
| 安装包 | npm [rea-agents](https://blog.upx8.com/go/aHR0cHM6Ly93d3cubnBtanMuY29tL3BhY2thZ2UvcmVhLWFnZW50cw.fcb38e9029) |
| 当前版本 | **7.2.0**（2026-12-17 发布，npm 共 39 个版本，首版 2026-07-12） |
| Star / Fork（2026-12-28 抓取） | 512,950 / 121,664 |
| npm 月下载（2026-11-27 ~ 12-26） | 1,240,246 |
| 未关闭 Issue | 1,053 |
| 许可 | MIT（第三方工具保留各自许可） |
| 主语言 | TypeScript（仓库 437 MB，npm 包解压后约 200 MB） |
| 建库 / 最近推送 | 2026-04-14 / 2026-12-28 |
| 运行要求 | Node.js 22.23.4+ 或 24.22.1+ 或 26.12.1+，外加 npm |

两个数字看一下：star 51 万偏高，fork 12 万与 star 的比例约 1:4.2，远高于一般工具仓库，这个量级更像活动推广或刷量助推的结果。但项目本身是真实在跑的：五个月发了 39 个版本，npm 单月下载 124 万，44 个客户端接入配置，贡献者前排有 4 个人提交数过千。判断它值不值得用，看 npm 下载量和提交记录比看 star 数靠谱。

## 一句话判断该不该关注

* 你已经在用 Claude Code、Cursor、Codex 这类能连 MCP 的智能体，想让它在**本地**翻二进制、扎进 Electron 源码、解 APK、看 pcap，而不用你手动把结果复制粘贴进对话 → 对路，这是它的正业。
* 你想让智能体自己决定看哪、如何继续挖 → 对，README 写得很清楚：给一个目标和问题，智能体自己选工具、读结果、决定下一步。
* 你期待它免费用 IDA Pro 的反编译器 → 不行。REA 只是把工具接给智能体，IDA Pro、Hopper 的许可证要你自己买，它明确不提供密钥或激活。
* 你想拿它做外挂、绕 DRM、绕 license 校验、未授权打点 → 项目的 DISCLAIMER 里逐条写了不接这类活，相关 issue 会被直接关闭。这不是本文加的限定，是仓库自带立场。
* 你在 Windows 上想连着 Ghidra 跑原生二进制 → 能跑，但官方标注为**实验性**，只能只读，不支持 Hopper、Kuna 和终端捕获。

## 它到底解决什么问题

逆向工具的产出是给人看的：一个函数反编译结果、一段调用链、几条证据。智能体要理解这些，前提是有人把产出喂给它。REA 干的活是把这个搬运和追问过程自动化：

1. **你提问**——对着智能体问"这个应用的复制功能怎么实现的"。
2. **REA 动手**——按智能体选的目标调起 Hopper、Ghidra、IDA 等分析器，或内置的静态解析器，产出带地址、带代码的结构化证据（Evidence）。
3. **智能体读证据**——每条结论旁边有支撑它的函数地址、代码片段、字符串引用，还注明"哪些地方没查到"。
4. **继续追问或落地**——智能体可以接着查，也可以照着重建一份实现。

关键设计是 **Evidence 对象**：一条命令的输出是一个可保存、可复用的证据包，下一条命令可以引用它。这样智能体不会每次都从零开始分析，也不会把上下文一次性灌爆。README 里用"引用你依据的观察，并指出仍未知的部分"来要求智能体，这个约束比多数 MCP 工具扎实。

![REA 在 Hopper 中打开 /usr/bin/true 的界面：反汇编窗口显示入口点 0x100000368 处的两条指令 mov w0, #0x0 与 ret，左侧智能体对话面板给出带 Evidence 标签的回答](https://cdn.skyimg.net/up/2026/12/28/ce106072430c55bc1a76cb7f06b9e13f.jpg)

## 怎么装：三条命令的活

前提是装了 Node.js（版本要求见上）和 npm。**在你要分析的项目之外的文件夹**里跑，这是官方给的安全建议，避免分析目标被自己写的配置污染。

```
npx rea-agents setup
```

接下来是交互式的：选智能体 → 看变更计划（哪些文件会改、备份在哪）→ 批准 → 重启智能体。官方描述里几个细节值得留意：

* **先备份再改**：setup 会先备份现有配置，跳过与自己无关的设置和有效的自定义项；配置不安全或无法确认已有 `rea` 条目归属时，会在写入前停下。
* **Hopper 需单独同意**：如果你想用 Hopper 做原生分析，setup 会问一句再装，不会静默装商业软件。已有的 Ghidra 安装路径可以复用。
* **技能（skill）可单独装**：`--skill=false` 跳过；不选任何客户端时，也可以只装共享技能。
* **升级**：再跑一次 `npx rea-agents@latest setup`，或者让智能体帮你升。
* **诊断**：`npx rea-agents@latest doctor`，也可以 `--provider ghidra` 之类单独查某个引擎。

命令行单独用也一样，不依赖智能体：

```
# 分析一个 JavaScript/Electron 应用，输出 JSON
npx -y rea-agents@latest analyze-javascript-application /path/to/app --json

# 保存完整证据到文件
rea analyze-javascript-application /absolute/path/to/app --detail complete --json > app-evidence.json

# 对着一份已保存的证据问摘要
rea inspect-analysis-view '{"source":{"kind":"evidence-file","path":"app-evidence.json"},"view":{"kind":"summary"}}'

# 一个进程里连着跑多条调用，共用同一个会话
rea batch calls.json
```

CLI、MCP server 走的是同一套工作流和证据格式，所以你可以让智能体查完，自己再在终端里复现它的每一条命令。

**从哪里装**：官方只认三个来源——GitHub 的 `morluto/rea`、npm 的 `rea-agents` 包、官网 rea.tools。FAQ 里写明：**REA 没有 .exe 或独立桌面应用**，其他下载站和名字相似的复制仓库都算非官方版本。另外它支持 Nix / NixOS（包内自带 Node.js）、Claude Code / Codex / Cursor 的插件市场、MCP Registry，装的都是同一个 npm 包。

## 能分析什么

范围是它最"离谱"的部分。README 一句"原生二进制、JavaScript 和 Electron、网站、.NET 程序集、Android 应用、固件，以及录制下来的运行时和网络活动"背后，文档 `docs/reference/supported-targets.md` 列了一张几十行的大表。挑些有代表性的：

| 类别 | 典型目标 | 需要什么 |
| --- | --- | --- |
| 原生二进制 | 伪代码、汇编、字符串、符号、调用与引用 | Hopper、Ghidra、IDA、Binary Ninja 或 Kuna 之一 |
| .NET 程序集 | 元数据、CIL 指令、P/Invoke 依赖、版本差异；资源集、BAML、Reflection 里的 protobuf 描述符 | 内置，纯静态 |
| Android | APK（清单、类、反编译方法）、签名证书、资源、ADB 设备、Flutter 应用 | 多数需 JDK 与 JADX / Apktool / adb；签名与 Flutter 为内置静态 |
| JavaScript / Electron | 模块、导入、source map、路由、IPC、原生插件；`rea audit-release-exposure` | 内置 |
| 网站 | 页面结构、脚本、网络请求、按需截图 | Chrome 家族浏览器 |
| 运行时 | 断点内存与寄存器、Frida 脚本消息、进程捕获 | Frida；Linux 上 GDB / Rizin |
| 固件与镜像 | ext2/3/4、EROFS、romfs、UEFI、NVAR、Switch NSO、IOReg 类容器 | 多数内置；Binwalk / Unblob 需 Linux |
| 游戏与主机 | Unity IL2CPP 的 global-metadata.dat、Godot PCK、GB/GBA/NDS/N64/MD/PSX 各代 ROM、Ren'Py rpa、Minecraft mca | 内置静态 |
| 抓包与日志 | pcap（需要的字段、TLS SNI、HTTP 请求）、HAR/SAZ、EVTX 事件日志、K8s 审计日志、SQLite | tshark / capinfos；SQLite 需 Node 24 或 26 |
| 模型文件 | GGUF、safetensors、PyTorch、pickle：张量声明、引用，**从不反序列化** | 内置 |
| 其他 | JAR/WAR/EAR、.NET 单文件、PyInstaller、.deb、NuGet、VSIX、OCI 镜像、WASM、YARA 匹配、EVM 字节码、Java 类文件 | 内置，个别需外部工具 |

这张表真正的价值在于"内置"那一列：大量格式不需要任何第三方工具，装上 REA 就能静态读——不执行、不解包、不联网。

## 平台差异，先看清再动手

同样是 REA，不同系统上能用到的分析器差别很大。下表来自官方的 host compatibility 表：

| 运行 REA 的机器 | 编译产物能用什么 | 备注 |
| --- | --- | --- |
| Linux x64 | Ghidra、Hopper、IDA、Kuna | 自动安装 Hopper 只支持部分发行版；需 `procps` 提供的 `ps` |
| Linux arm64 | Ghidra（需匹配的原生反编译器） | Hopper 的 Linux 包只有 x64 |
| macOS arm64 | Hopper、Ghidra（原生反编译器）、IDA、Kuna | 需 macOS 12+；macOS 12~13.4 要用 Node 22 |
| macOS x64 | Hopper 或 Ghidra | 无 Kuna |
| Windows x64 | **实验性只读 Ghidra**（本地 NTFS/ReFS）、IDA | **无 Hopper、无 Kuna、无实时终端捕获**；ELF 分析、Kuna 走 WSL2 |
| Windows arm64 | 需要 x64 的 Node.js，原生 arm64 Node 用不了内置 helper | Ghidra、JADX、JS 分析会受影响 |

两个坑：**SQLite 检查在 Node 22 上不可用**，要用 24.x 或 26.x；**Alpine 上跑 MCP 需要 `apk add procps-ng`**，终端捕获还得是 glibc 的 Node。另外，这里说的"平台"是**跑 REA 的机器**，不是被分析文件的来源——Windows x64 可以静态分析 ARM64 的程序。

## 六个官方案例

README 挂了六个完整案例，每个都从一句对智能体的问题开始，并给出验证方式。这些案例对理解"REA 到底能问到多细"很有用。

### 1. 恐龙游戏：找到加速规则并重建

问的是"这个恐龙游戏为什么越跑越快"。REA 读了游戏脚本，给出规则：速度初始值 6，每次更新加 0.001，直到 13 为止。出来的成品是一个带速度滑块的网页版，滑块拖到 6.2 时画面里就能看到数值跟着变。

![重建版恐龙游戏界面，左侧是跑动的小恐龙与速度滑块（当前 6.2），右侧智能体回答：速度从 6 开始、每次更新 +0.001、上限 13](https://cdn.skyimg.net/up/2026/12/28/f9c69a8ae9d6e77fecb5bfd9f45b44aa.jpg)

### 2. Notion 桌面版：追踪一次复制

问题："Notion 是怎么把文本和 HTML 复制到剪贴板的"。答案是四条链：页面的 API → preload 包装器（`ipcRenderer.invoke`）→ 主进程处理器（`ipcMain.handle`）→ Electron 的 `clipboard.write(data)`，preload 与主进程之间用 `notion:clipboard:write` 这个通道名连接。每一步都能在打包后的代码里指出对应的函数。

![Notion 复制链路图：从页面层 clipboard.write(data) 经 preload 的 ipcRenderer.invoke 与主进程 ipcMain.handle，到 Electron clipboard.write，通道名为 notion:clipboard:write](https://cdn.skyimg.net/up/2026/12/28/305f094d4784d36afe1a663d4ec9ce98.jpg)

### 3. Aegis：从 APK 还原六位验证码算法

目标是 `aegis-v3.4.3.apk`。REA 找到生成逻辑：把时间按 30 秒切块（`floor(59/30)` → Block 1），再算 `HMAC_SHA1(account_key, block)` 取六位数字。作者用公开的 RFC 6238 测试密钥做了个可拨时钟的演示页，59 秒得到 287082，拨到第 60 秒数字不变——因为落在同一个 30 秒块里。

![Aegis 验证码演示：时间 59 秒 → Block 1 → 生成码 287082，滑块可拖动；右侧智能体回答 HMAC_SHA1(account_key, block) 取六位](https://cdn.skyimg.net/up/2026/12/28/77d708c266bd058bba1cb954f55bdea8.jpg)

### 4. DX-Ball：还原声音的左右定位

这是行货逆向的味道。REA 在 `DXBALL.EXE` 里定位到 `0x00406400` 的函数，还原出 `pan = (x * 1.5625 - 500.0) * pan_scale`，其中 x 来自砖块命中时的栈输入（`20 + 30 * tile_x`），最终转成整数返回。重建的 C 代码拿原程序对照了 **3,205 个用例**，与 VC4.0 编译产物比对有 63 个字节一致。

![DX-Ball 声音定位管线图：DXBALL.EXE 的 0x00406400 函数，栈输入 x 经 ×1.5625、−500.0、×pan_scale、整数返回，到重建的 C 代码；下方标注 3,205 例对照与 63 匹配字节](https://cdn.skyimg.net/up/2026/12/28/b2f40c22fc3c36f4fd4f6529e588c6d7.jpg)

### 5. CTF：一个 flag 校验程序

目标是 DownUnderCTF 的 masked squares。REA 从校验函数里抠出 26 个掩码，每个掩码推出一个方程（示例：`code[21] = 55` 对应...