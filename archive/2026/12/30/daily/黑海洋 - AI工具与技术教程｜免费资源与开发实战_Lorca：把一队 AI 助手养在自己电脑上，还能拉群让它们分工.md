---
title: Lorca：把一队 AI 助手养在自己电脑上，还能拉群让它们分工
url: https://blog.upx8.com/Lorca-AI
source: 黑海洋 - AI工具与技术教程｜免费资源与开发实战
date: 2026-12-30
fetch_date: 2026-12-31T08:48:35.401757
---

# Lorca：把一队 AI 助手养在自己电脑上，还能拉群让它们分工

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
Lorca：把一队 AI 助手养在自己电脑上，还能拉群让它们分工

# Lorca：把一队 AI 助手养在自己电脑上，还能拉群让它们分工

[资源](https://blog.upx8.com/Free)
12-30
·
约 12 分钟
·
黑海洋
·

3,378

![Lorca 的群聊界面：左侧一列聊天和 bot，中间是 Launch room 群里三四个 bot 互相回话，右侧显示参与 bot 的模型与在线 Runner](https://i0.wp.com/cdn.skyimg.net/up/2026/12/30/c537cc7ce25d841a79d3384f7d0da4c5.jpg)

先交代一下我看到了什么。官网 lorca.app 的首页第一句是 "AI teammates for real work"，下面配了界面图和一张"你的电脑 → 加密 → 中继 → 你的手机"的流程示意。GitHub 仓库叫 egoist/lorca，GPL-3.0，写稿这会儿 401 star、42 fork，桌面端版本号 0.1.22，Android 1.0.12，iOS 还在 TestFlight 公测。项目很新，先按新项目的心态看它。

我没有装它，下面的内容都是从官网、官方文档（站点有 llms.txt 和一份 160 KB 的 llms-full.txt，这个做法很方便）和仓库 README 里抠出来的。数字和命令都照原文抄，没做加工。

## 它的基本单位是"一个岗位的人"

Lorca 里最小的东西叫 bot。建一个 bot 要填五样：名字、description（干什么活、什么标准、什么语气、别做什么）、Runner（它跑在哪台电脑上）、provider 和模型、thinking 档位（从 off 到 max）。

description 不只是写给你看的。文档里说，别的 bot 也会读这段描述来判断"这件事该交给谁"。所以它的写法有点像写招聘 JD，写得太虚，team 里没人知道该找它。

每个 bot 只属于一台 Runner。它的文件、shell 命令、插件、记忆全在那台电脑上；那台机器睡了或者断网，你发的消息先挂在 relay 上，等它回来再回。bot 也可以挂在你的另一台电脑上，那台机器跑着 `lorca` 命令行就够了，不用装桌面端。

账号里一开始有一个默认 bot，叫 Chef，中文界面里叫"幕僚长"。你告诉它你平时干什么，它会推荐几个一人一岗的 bot，你点头，它就把它们建出来，各自有一条和你的直属聊天。Chef 本身没有任何特权，可以改名，也可以删掉。

## 群聊才是这个项目的主菜

最多 6 个 bot 进一个群。你发一条消息，Lorca 按这个顺序分发言权：

你 @ 到的先讲，剩下的按进群顺序排；轮到谁，谁可以发言，也可以 pass。pass 是完全静默的，聊天里不会出现"我没什么要补充的"这种废话。有人讲了话，就再开一轮，但只问那些听到了新内容的 bot；如果一轮下来没人开口，或者已经聊到第四轮，这一次就结束了。

@everyone 是"都给我说"的意思。不点名的话，由 bot 自己判断谁接。群里的 Runner 掉线了，那个 bot 直接跳过，不影响整场。

群还有个 owner 字段，默认是第一个被你拉进群的 bot，所有成员都知道它是谁。改 owner 的命令长这样：

```
lorca chats set-owner "Launch room" Developer
```

我挺喜欢群里的 Project 板块。它给整组 bot 共享一份"项目资料"：brief、goal、constraint、decision、fact、link、file。每个 bot 每轮看到的是目录，需要哪条再去读，这比把所有东西一次性塞进 context 省得多。bot 也可以往里加条目，但状态是"Suggested by 某某"，你点了 Accept 才生效。link 类条目默认一天复查一次，打开失败会标成橙色。

## 电脑才是干活的地方，手机只是看台

设备分两种。跑 macOS、Windows、Linux 的算 Runner，bot 可以指派给它；手机和平板只是 Device，能和你聊天、建 bot、配对设备，但不跑 bot、不跑插件和 routine。这个划分挺干脆，避免你把手机当服务器用。

配对靠扫码或者粘贴一串配对码，码 10 分钟内有效。身份这块的设计：第一次打开时会生成一个 32 字节的密钥，界面上给你 13 组 4 个字符的"备份短语"，这就是账号本身。没有邮箱，没有密码，也没有找回入口，丢了就是丢了。想换电脑就点 Restore 把那串字填进去。

加密用的 XChaCha20-Poly1305，密钥对是 X25519 加 Ed25519。同步走官方的中继 relay.lorca.app，中继只拿得到公钥、密文大小、时间戳和分组 ID，看不到 bot 名字、消息内容、附件、provider 的 key，也看不到哪台设备是 Runner。文档甚至把"中继能看到什么/看不到什么"列成了一张表，这点比很多同类产品坦诚。手机推送的内容也是加密的。

relay 可以自己跑，就是文档里那个 `lorca-relay` 二进制，SQLite 内置，也可以接 Postgres：

```
lorca-relay --bind 0.0.0.0:8787 --db lorca-relay.db
```

限制值记一下：单附件 100 MiB，单条消息 4 MiB；一年没有任何设备连接的账号会从中继里清掉。

## 它拿什么干活

文件读写和编辑、grep/find/ls（会遵守 .gitignore）、shell、网页搜索、记忆、技能、任务、routines、插件、coding agent、聊天频道、浏览器。每一项在文档里都有独立一页，翻起来不费劲。

几个我觉得不太常见的点：

记忆是 Markdown 文件，躺在 Runner 上，能直接打开看、改、删。bot 写记忆之前会把看起来像凭据的东西抹掉，文档是这么说的。

每条 shell 命令在跑之前会先过一遍 Auto-review：Lorca 解析命令的每一段，安全的直接跑，有风险的弹卡片问你（Allow once / Always allow / Deny）。插件动作也一样。

Access 权限能细到单个 checkbox。每个插件有 Read and write、Read and draft、Read only、No access 四档，下面还能勾单个 tool。文件读写、shell 各有开关。Messages 默认 Draft first，也就是说 bot 要发邮件或者 Slack 消息，先写成草稿等你点发送。

浏览器这块给得比较足。没配 profile 时跑 headless Chromium，要登录的站点就建 profile：在 Runner 上开一个浏览器窗口，你登进去，登录态只留在那台机器。遇到验证码或者二次验证，点 Take Over，窗口就交给你，处理完点 Return to Bot，它从同一个页面接着干。还有一个 Record：你手动做一遍网页操作，它把这点事录成 skill，回放时哪一步对不上就停下来截图，不会瞎猜。

它还能把活丢给 coding agent 收尾。bot 可以把你的编程需求传给 Runner 上的 Claude Code、Codex、OpenCode、pi 或 fx，等对面交回 PR，再转述给你。

Telegram 和 Slack 也能接。让 bot 用频道监听你允许的群，用 @ 或 hashtag 触发，bot 以自己的身份回帖，不用你开公网端口。

Routines 相当于内置的定时任务。最短 5 分钟一次，也能设成"每个工作日 9 点"、"每月 1 号 8:30"，还有一次性提醒、盯着某个 PR、被 webhook 调起来、跟着日历事件提前 15 分钟出场。文档里写了几个很实用的细节：错过的那几天不会补跑一长串，回来只补跑一次；时区跟着创建时的 Runner 走，夏令时跳过的时段不跑，重复的时段只跑一次；如果你连续 7 天没在任何聊天里说过话，系统会把所有 routine 自己暂停，并留条说明，免得它半夜还在花钱。

需要密码或者 key 的时候，bot 会在卡片上问你，值加密存在 Runner 上，不进聊天记录，到模型那边之前会被替换成名字。

## 它用谁的大脑，花谁的钱

官方列了 7 个内置接入：DeepSeek、Anthropic、Gemini、OpenCode Zen、OpenCode Go 走 API key，ChatGPT 和 Grok 直接登录你的订阅账号（Grok 要 SuperGrok 或 X Premium+）。DeepSeek、Anthropic、Gemini、ChatGPT、Grok 这几家的网页搜索在 provider 侧跑，不用另配；Grok 还能搜 X。

想接别的，可以加自定义 provider，只要是 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 三种接口之一就行。文档里举了 OpenRouter、Groq、Together AI、Ollama、LM Studio、vLLM 的例子。Ollama 和 LM Studio 填个 `http://localhost:11434/v1` 之类的地址就能用，key 可以空着。

费用这块它分得清：API key 计费的，inspector 里会显示这个聊天花了多少钱；用 ChatGPT 或 Grok 订阅的，显示的是按 API 价折算的参考值，不单独扣费。还有一个 Limits 面板，可以给 bot 的轮次、任务、routine 设上限。

## 想试的话，装起来是这样的

Mac 下 dmg 拖进 Applications（目前只写 Apple silicon）；Windows 下安装包，**另外要装 Git for Windows**，因为 bot 的 shell 命令走的是 Git 自带那个 bash，不是 WSL 的；Linux 一行脚本装到家目录，不要 root，或者下 deb 包：

```
curl -fsSL https://github.com/egoist/lorca/releases/download/desktop-v0.1.22/install.sh | sh
```

不想装桌面端，只想把一台机器变成跑 bot 的 Runner：

```
# macOS / Linux
curl -fsSL https://lorca.app/install-cli.sh | sh

# Windows PowerShell
irm https://lorca.app/install-cli.ps1 | iex
```

装完第一次启动，Create 生成身份，记下那 13 组字符的备份短语，然后挑一个 provider 把 key 贴进去或者登录，然后就可以和 Chef 聊了。手机和别的电脑通过 Pair a Device 接进来，配对码也可以从命令行出：`lorca pair`。

## 几个我觉得得先说清楚的坑

先说最要紧的一条：Access 权限和操作系统沙箱是两码事。文档写得很直白，shell 命令用的是你的用户身份，不受工作目录限制，能碰文件、进程、凭据、网络。Auto-review 只在你没点头时拦一下，一条被 Allow 的命令就是你自己的完整权限。想让某个 bot 和其他东西隔开，官方的答案是给它单独一台 Runner。

备份短语是唯一凭证。没有邮箱找回，也没有客服重置。13 组字符抄在纸上放好，别只存在这台电脑的备忘录里。

版本号还是 0.1.x。桌面端 0.1.22、Android 1.0.12，iOS 靠 TestFlight。文档很全，但版本号摆在那里，别一上来就把生产环境的密钥交给它。

Windows 用户多一道手续：不装 Git for Windows，bot 的所有命令都会直接报错。后台命令和喂输入还要求 Windows 10 1809 及以上。

许可证是 GPL-3.0。想二开、想拿去打包卖，先看清楚许可证。仓库里 `crates/cli` 是 Rust，桌面端是 Go 加 MyGo 的原生 UI，手机端是 Expo（React Native），relay 也是 Rust（axum），这些 README 里都写了。

## 值不值得试

如果你想找的东西具备这些特征：多 agent 协作、记忆和技能都落在本地文件里、聊天端到端加密、能接自己的 API key 或者本地 Ollama、还能把结果转给 Claude Code 或者 Codex 去落地，那 Lorca 现在这个形态值得装一台机器玩两天。它的文档质量比版本号成熟得多，llms.txt 这种给模型读的文档都准备了，作者显然想清楚了这工具是给谁用的。

如果你想要一个开箱即用、不用配 key、什么都不用管的助手，这个不是。

放几个链接：

* 官网：[https://lorca.app/](https://blog.upx8.com/go/aHR0cHM6Ly9sb3JjYS5hcHAv.1b24979bed)
* 文档：[https://lorca.app/docs](https://blog.upx8.com/go/aHR0cHM6Ly9sb3JjYS5hcHAvZG9jcw.4a24458671)
* 下载：[https://lorca.app/download](https://blog.upx8.com/go/aHR0cHM6Ly9sb3JjYS5hcHAvZG93bmxvYWQ.cc7b9e3fe3)
* 仓库：[https://github.com/egoist/lorca](https://blog.upx8.com/go/aHR0cHM6Ly9naXRodWIuY29tL2Vnb2lzdC9sb3JjYQ.ec797554c1)

收藏

分享

报告错误

分享这篇文章

微信扫一扫

在手机上继续阅读

复制

扫码后直接打开这一页

[文件](https://blog.upx8.com/tag/%E6%96%87%E4%BB%B6/)
[AI](https://blog.upx8.com/tag/AI/)
[Lorca](https://blog.upx8.com/tag/Lorca/)

[上一篇
给中文输入法一点选择：水杉输入法（MSIME）上手记](https://blog.upx8.com/MSIME)
[下一篇
dsh-trading：把 AI Agent 焊进交易终端，六个市场一个窗口，实盘下单得你签字](https://blog.upx8.com/dsh-trading-AI-Agent)

## 相关文档

* [C盘清理神器 (Skills)
  10-23](https://blog.upx8.com/C-Skills)
* [Work破甲包使用教程：用四个md文件改掉 AI 的人格
  10-27](https://blog.upx8.com/Work-md-AI)
* [读取GHO文件密码算法
  2014-04-26](https://blog.upx8.com/%E8%AF%BB%E5%8F%96gho%E6%96%87%E4%BB%B6%E5%AF%86%E7%A0%81%E7%AE%97%E6%B3%95)
* [用代码来修改WordPress代码来增强编辑器
  2014-06-11](https://blog.upx8.com/%E7%94%A8%E4%BB%A3%E7%A0%81%E6%9D%A5%E4%BF%AE%E6%94%B9wordpress%E4%BB%A3%E7%A0%81%E6%9D%A5%E5%A2%9E%E5%BC%BA%E7%BC%96%E8%BE%91%E5%99%A8)

## 评论与补充0

有问题或想补充的，写在下面 · 选中正文文字再点「报告错误」会自动引用

还没有评论。有疑问、补充，或者发现错字，都可以写在下面。

回复
取消

请勿填写此栏

就事论事，别发广告 · 正常评论
发表评论

本文目录

* [它的基本单位是"一个岗位的人"](#%E5%AE%83%E7%9A%84%E5%9F%BA%E6%9C%AC%E5%8D%95%E4%BD%8D%E6%98%AF%22%E4%B8%80%E4%B8%AA%E5%B2%97%E4%BD%8D%E7%9A%84%E4%BA%BA%22)
* [群聊才是这个项目的主菜](#%E7%BE%A4%E8%81%8A%E6%89%8D%E6%98%AF%E8%BF%99%E4%B8%AA%E9%A1%B9%E7%9B%AE%E7%9A%84%E4%B8%BB%E8%8F%9C)
* [电脑才是干活的地方，手机只是看台](#%E7%94%B5%E8%84%91%E6%89%8D%E6%98%AF%E5%B9%B2%E6%B4%BB%E7%9A%84%E5%9C%B0%E6%96%B9%EF%BC%8C%E6%89%8B%E6%9C%BA%E5%8F%A...