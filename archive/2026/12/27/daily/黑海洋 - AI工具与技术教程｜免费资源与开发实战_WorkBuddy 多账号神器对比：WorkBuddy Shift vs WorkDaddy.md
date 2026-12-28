---
title: WorkBuddy 多账号神器对比：WorkBuddy Shift vs WorkDaddy
url: https://blog.upx8.com/WorkBuddy-WorkBuddy-Shift-vs-WorkDaddy
source: 黑海洋 - AI工具与技术教程｜免费资源与开发实战
date: 2026-12-27
fetch_date: 2026-12-28T09:02:11.276038
---

# WorkBuddy 多账号神器对比：WorkBuddy Shift vs WorkDaddy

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
WorkBuddy 多账号神器对比：WorkBuddy Shift vs WorkDaddy

# WorkBuddy 多账号神器对比：WorkBuddy Shift vs WorkDaddy

[资源](https://blog.upx8.com/Free)
12-27
·
约 19 分钟
·
黑海洋
·

5,612

如果你同时在用几个 WorkBuddy / CodeBuddy 账号，多半遇到过这三个痛点：

1. 积分快到期了不知道，月底白浪费；
2. 长任务跑到一半提示积分耗尽（`14001` / `14012` 等），得手动切号、找会话、重新发「继续执行」；
3. 想看每个号到底烧了多少 Token，官方客户端没有顺手统计面板。

社区里目前最热门的两个第三方工具正好对应这两条路线：**WorkBuddy Shift** 走「多账号管理 + 统计 + 自动化」的独立桌面应用路线，**WorkDaddy** 走「注入客户端 + 耗尽自动换号续跑」的桌面增强路线。

本文把两者的定位、功能差异、适用场景讲清楚，并附上我在 Windows 10/11（UAC 关闭 + `Program Files` 版本化安装环境）下实跑 WorkDaddy 5.2.10 踩过的三个坑和完整修复命令。

> 两个项目均为社区第三方开源项目，与腾讯官方无关。版本号与功能以本文撰写时实测为准：WorkBuddy Shift `v0.10.8`、WorkDaddy `v5.2.10`、客户端 WorkBuddy `5.13.2`。

---

## 一、项目基本信息

| 维度 | WorkBuddy Shift | WorkDaddy |
| --- | --- | --- |
| 仓库 | [magicapple123/workbuddy-shift](https://blog.upx8.com/go/aHR0cHM6Ly9naXRodWIuY29tL21hZ2ljYXBwbGUxMjMvd29ya2J1ZGR5LXNoaWZ0.4d698d75fc) | [Ray9426/workdaddy-cn](https://blog.upx8.com/go/aHR0cHM6Ly9naXRodWIuY29tL1JheTk0MjYvd29ya2RhZGR5LWNu.716fd68029) |
| 定位 | 多账号管理 + 用量统计 + 自动化的独立工具 | 客户端桌面增强 + 积分耗尽无人值守续跑 |
| 实测版本 | v0.10.8 | v5.2.10 |
| 技术栈 | Tauri + Rust + TypeScript | Node.js + 本机回环 CDP（Chrome DevTools Protocol）注入 |
| 工作方式 | 读写各产品本地账号凭据与数据，不修改客户端页面 | 给客户端加 `--remote-debugging-port=9222` 启动，向渲染进程注入面板 |
| 支持平台 | Windows / macOS / Linux，另有 npm WebUI、Docker、在线只读演示 | 官方发布 Windows 便携包（也有 macOS / Linux 构建脚本） |
| 覆盖客户端 | WorkBuddy 国内/国际、CodeBuddy IDE、CLI、VS Code 与 JetBrains 插件 | 以 WorkBuddy / CodeBuddy 桌面客户端为主 |
| 许可证 | MIT | AGPL-3.0-or-later |
| 发布与更新 | CI、签名校验自动更新、release 冒烟测试 | 内置更新检查，便携包替换升级 |

---

## 二、核心能力对比

| 能力 | WorkBuddy Shift | WorkDaddy |
| --- | --- | --- |
| 多账号切换 | 支持（切号需重启目标客户端） | 支持（点切即用，含「假退出 / 无感登录」） |
| 账号池来源 | 自行登录、多客户端账号管理 | 本客户端登录 + **账号互通**（一键扫描导入 CodeBuddy / CLI / 插件已登录账号） |
| 积分到期倒计时 | 有（强项） | 有积分汇总与分段到期视图 |
| Token / 用量统计 | 趋势图、热力图、Top10、CSV / Excel 导出 | 内置「用量统计」弹窗 |
| 自动签到 / 保活 | 自动签到、派猫猫旅行、Token 保活续期 | 自动化页支持签到任务与内置自动化 |
| **积分耗尽自动换号续跑** | 无（CLI 自动轮换只作用于后续启动的 CLI 账号） | **核心招牌：耗尽重续** |
| 会话跨账号迁移 / 共享 | 关联会话同步与分歧对比 | 会话迁移、跨账号复制、**共享会话池**、Fork、分支到新会话、全局搜索 |
| 长任务免打扰 | 无 | **权限免打扰、确认弹窗自动允许、异常中断自动续接**，可一键全开 |
| 会话悬浮窗 | 有（含 Codex / DSH） | 面板内集成，另有暂存与快捷短语 |
| 主题 / 壁纸 | 无（管理工具界面） | 主题外观、头像、壁纸轮换、视频壁纸、低负载模式 |
| 模型配置 | 不涉及 | 模型管理、从其他客户端或 CC Switch 导入、模型限频提示 |

---

## 三、各自的看家本领

### WorkBuddy Shift：适合「号多、平台多、想看账」

* **全生态覆盖**：同一套面板管 WorkBuddy 国内版、国际版、CodeBuddy IDE、CLI 和 IDE 插件，对混用多个客户端的人最省心。
* **统计做得细**：积分到期时间、官方请求用量、Token 消耗趋势 / 热力图 / 排行，支持导出报表。
* **不碰客户端 DOM**：因为不依赖页面注入，官方客户端改版或升级后相对不容易失效；带签名的自动更新也更像成熟桌面软件。
* **短板**：切号要关闭并重启客户端；没有「长任务跑到一半积分耗尽 → 自动换号 → 接着刚才那句话继续跑」的闭环。

### WorkDaddy：适合「挂机跑长任务，积分烧完自动接力」

![WorkBuddy 多账号神器对比：WorkBuddy Shift vs WorkDaddy](https://i0.wp.com/cdn.skyimg.net/up/2026/12/27/b4d7271c587560414b7a9858872e7297.webp)

它最有价值的是**耗尽重续（smart-rotation）**​。官方在开关提示里写得很直白：

> 积分不足时自动切换到积分余额最多的账号；会话因积分耗尽停止时同步该会话并自动发送「继续执行」。

触发信号覆盖了积分错误码（`14001 / 14012 / 14013 / 14014 / 14018 / 14019 / 14022 / 14023 / 11145`）和模型限额错误码（`6003 / 6004 / 6007 / 6008 / 14024`），纯频率限流（`6000` / `429`）不会误判成没积分。待续跑任务会原子落盘领取，避免客户端重启后重复发送同一句「继续执行」。

配合「增强」页的**免打扰**（自动允许确认弹窗、自动放行权限、异常中断续接）和「会话」页的**共享会话池**（所有号共用一套会话文件，切号只改归属不复制数据），它把「一个号烧完换下一个接着干」做成了闭环。

代价也很明确：

* **强依赖 CDP 注入和客户端 DOM / 错误码**。官方客户端改 UI 结构或接口行为，工具就得跟着发版适配（作者更新频率很高，发版快）。
* **会改登录态和会话文件**，和别的切号/保活工具混用有互相作废凭据的风险。
* 许可证是 **AGPL-3.0-or-later**，如果你基于它二次开发并对外提供网络服务，注意开源义务。

---

## 四、怎么选（一句话结论）

* **只装一个，Windows + 国内版 WorkBuddy + 经常跑长任务** → 选 **WorkDaddy**。
* **只装一个，多端多号、看重积分到期提醒和用量报表、追求稳定** → 选 **WorkBuddy Shift**。
* **两个都想用**：让 Shift 管统计、到期监控、签到；让 WorkDaddy 管客户端内的耗尽重续。**​务必关掉 Shift 的自动轮换和后台 Token 保活续期**，避免两边同时刷新/搬运同一份凭据，把 refresh token 家族作废。

---

## 五、安装方式

### WorkBuddy Shift

Windows 10/11 x64 直接下安装包，双击安装：

```
https://github.com/magicapple123/workbuddy-shift/releases/latest
文件名形如：workbuddy-shift_0.10.8_x64-setup.exe
```

不想装桌面端也可以用 npm 跑浏览器版：

```
npm i -g workbuddy-shift
workbuddy-shift
```

### WorkDaddy

从 Releases 下载 `WorkDaddy-Portable-x.x.xx-win.zip` 之类的便携包，解压后双击：

```
Start-WorkDaddy.cmd   # 启动（会配置 CDP 端口并拉起 WorkBuddy）
Stop-WorkDaddy.cmd    # 停止后台服务
```

要求本机有 Node.js（实测内置 Node 运行时路径在 `scripts\runtime\node\node.exe`，系统 Node `v22` 可用）。

---

## 六、WorkDaddy Windows 实战踩坑实录（重点干货）

下面三个问题都是我在一台「UAC 关闭 + 客户端装在 `C:\Program Files\WorkBuddy`」的机器上真实踩出来的，网上搜不到现成答案，按顺序排查基本能覆盖大多数「WorkDaddy 打不开 / 找不到机器人按钮」的情况。

### 坑 1：双击弹窗「无法自动切换到普通用户权限」，退出码 5

**现象**：直接弹风险提示框，点确定就退出，连窗口都不出。

**根因**：这台机器关了 UAC，注册表 `EnableLUA = 0`，桌面 Explorer 进程本身就是高完整性管理员令牌。WorkDaddy 启动器想复用 Explorer 令牌降权运行（`relaunchWithDesktopToken`），拿不到非提权令牌，返回 `errDesktopTokenElevated`。没有写入兼容授权时，它宁可拒绝启动也不以管理员身份裸跑。

日志特征（`%APPDATA%\WorkDaddy\native-launcher.log`）：

```
desktop relaunch: desktop Explorer token is elevated elevatedConsent=false
```

**修复**：用启动器自带的兼容安装授权参数，明确同意在当前提权会话下运行：

```
$app = "D:\360安全浏览器下载\WorkDaddy-Portable-5.2.10"
& "$app\WorkDaddyLauncher.exe" --accept-elevated-session --profile workbuddy-cn --app-dir $app

# 验证：退出码 0 即授权生效
& "$app\WorkDaddyLauncher.exe" --check-elevated-session --profile workbuddy-cn --app-dir $app
```

成功后会在 `%APPDATA%\WorkDaddy\windows-elevated-consent.json` 生成绑定当前用户 SID、`profile` 和 `appDir` 的授权文件（换目录解压需重新执行一次）。

---

### 坑 2：不弹报错也不弹面板，Web 后台提示「未发现 CDP 端口」

**现象**：`http://127.0.0.1:47832` 能打开（HTTP 200），但状态页显示 `needsDebugRelaunch: true`，`daemon.log` 反复出现：

```
[cdp] 检测到 WorkBuddy 正在运行但调试端口不可达（疑似官方自动更新后重启），请在状态页一键恢复
```

**根因**：启动器通过 `--remote-debugging-port=9222` 派发启动请求时，WorkBuddy 的 Electron 单实例锁会把启动参数转发给**早就在运行的旧实例**，然后新进程直接退出。旧实例没有调试端口，WorkDaddy 自然注入不进去。官方客户端自动更新后自行重启，也会悄悄丢掉调试参数。

**修复**：彻底结束 WorkBuddy 所有进程，再用启动脚本冷启动（面板页上「一键恢复调试端口」按钮走的也是这条路）：

```
Get-Process WorkBuddy-app -ErrorAction SilentlyContinue | Stop-Process -Force
Start-Sleep -Seconds 3
& "D:\360安全浏览器下载\WorkDaddy-Portable-5.2.10\Start-WorkDaddy.cmd"
```

冷启动后用这条命令确认主进程带上了调试参数：

```
(Get-CimInstance Win32_Process -Filter "Name='WorkBuddy-app.exe'" |
  Where-Object { $_.CommandLine -notmatch '--type=' }).CommandLine
# 期望输出包含 --remote-debugging-port=9222
```

---

### 坑 3：状态显示「CDP 已连接」，但右下角死活没有机器人按钮

这是最深的一个坑。我当时的界面明明显示：

```
守护进程运行中 · CDP 已连接 · 当前账号：君莫笑
```

但客户端右下角干干净净，连 DOM 里都找不到按钮。

**第一步：确认是真的没注入**

通过 CDP 列出页面 target 并查 `.wbs-fab` 节点：

```
curl -s http://127.0.0.1:9222/json/list
```

或者直接在 `%APPDATA%\WorkDaddy\daemon.log` 里搜「注入」，看到了真正的拒绝原因：

```
[cdp] 注入目标校验失败(connect): 当前页面不属于可信 WorkBuddy 注入目标，拒绝注入
```

**第二步：搞清为什么拒绝**

WorkDaddy 有个安全设计：注入前读取当前页面 `location.href`，必须落在 `dirname(profile.appPath)` 目录下（代码在 `daemon.js` 的 `isTrustedInjectionUrl()`）。而 `profiles.js` 里 `workbuddy-cn` 的默认 `appPath` 写死的是**用户级安装路径**：

```
// profiles.js 默认逻辑（Windows）：
// path.join(LOCALAPPDATA, 'Programs', 'WorkBuddy', 'WorkBuddy.exe')
```

如果你的 WorkBuddy 是用全机安装包（或者新版默认安装器）装到了 `C:\Program Files\WorkBuddy`，实际页面路径是：

```
file:///C:/Program%20Files/WorkBuddy/versions/5.13.2/resources/app.asar/renderer/index.html
```

而白名单根目录却是 `C:\Users\<你>\AppData\Local\Programs\WorkBuddy`——前缀对不上，直接判死刑拒绝注入。哪怕 CDP 连接状态是绿的，按钮也永远出不来。

**第三步：用官方配置文件修正目标路径**

不需要改源码。WorkDaddy 支持读取 `%APPDATA%\WorkDaddy\workbuddy-target.json` 覆盖 `profile.appPath`（源码 `workbuddy-target.js` / `profiles.js` 的 `readWorkBuddyTarget()`）。

把路径指向**安装根目录的启动桩 `WorkBuddy.exe`**（而不是某个具体版本号子目录里的 `WorkBuddy-app.exe`），这样以后客户端升级到 `5.14` 时白名单根目录依然匹配。用 Node 一行生成合法 JSON：

```
# 在便携包 scripts 目录下执行（用内置 node 最稳）
./runtime/node/node.exe -e '
const path = require("path");
const wt = require("...