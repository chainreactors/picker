---
title: OpenBee：把 Claude Code、Codex 变成一支 7×24 的班子，在飞书里给 Bee 派活
url: https://blog.upx8.com/OpenBee-Claude-Code-Codex-7-24-Bee
source: 黑海洋 - AI工具与技术教程｜免费资源与开发实战
date: 2026-12-30
fetch_date: 2026-12-31T08:48:33.808991
---

# OpenBee：把 Claude Code、Codex 变成一支 7×24 的班子，在飞书里给 Bee 派活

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
OpenBee：把 Claude Code、Codex 变成一支 7×24 的班子，在…

# OpenBee：把 Claude Code、Codex 变成一支 7×24 的班子，在飞书里给 Bee 派活

[资源](https://blog.upx8.com/Free)
12-30
·
约 18 分钟
·
黑海洋
·

4,306

![OpenBee 官网封面图：左边写着 Build reliable AI teams 和 theopenbee.com，右边是桌面端界面，Bee 把一次发版拆给三个员工](https://i0.wp.com/cdn.skyimg.net/up/2026/12/30/0507efafa041282b9a1f80afdc9ad917.jpg)

## 先看数据

| 项目 | 值 |
| --- | --- |
| 主仓库 | [theopenbee/openbee](https://blog.upx8.com/go/aHR0cHM6Ly9naXRodWIuY29tL3RoZW9wZW5iZWUvb3BlbmJlZQ.303ba3cb22)，AGPL-3.0 |
| 官网 / 文档 | [theopenbee.com/zh](https://blog.upx8.com/go/aHR0cHM6Ly90aGVvcGVuYmVlLmNvbS96aC8.29ff37258c) / [theopenbee.com/zh/docs](https://blog.upx8.com/go/aHR0cHM6Ly90aGVvcGVuYmVlLmNvbS96aC9kb2NzLw.dac0800f8d) |
| 当前版本 | v1.0.26（2026-12-29 03:11 UTC 发布）；npm 包 `@theopenbee/cli` 同为 1.0.26 |
| Star / Fork | 56 / 4（2026-12-30 抓取） |
| npm 数据 | 79 个版本，首版 2026-03-19，近 30 天下载 3401 |
| 发布资产 | v1.0.26 有 45 个文件：服务端、内置服务端的桌面版、纯客户端桌面版，覆盖 macOS / Windows / Linux 的 amd64 与 arm64，Linux 另有 deb / rpm |
| 桌面壳 | MyGo（Go 加系统 WebView） |
| 前提条件 | 本机装好并登录 Claude Code、Codex、pi、OpenCode 之一；OpenBee 自带 0 个模型 |
| 数据位置 | `~/.openbee`（`config.yaml`、`data/openbee.db`），Web 控制台 `http://localhost:19876` |

56 星放在 GitHub 上不算显眼，但 npm 月下载 3401 次比星数高出一个量级，说明有一批人装了在用，只是没去点星。版本节奏也能佐证：3 月 19 日发第一版，到 12 月 29 日 v1.0.26，9 个月 79 个版本，平均一个月八个多。发布资产铺得比很多老项目全，两个 CPU 架构、三个系统、服务端和桌面端各来一套，还额外给了一份不带服务端的纯客户端包。作者在 README 和官网挂的社交账号是 [x.com/0xtyz](https://blog.upx8.com/go/aHR0cHM6Ly94LmNvbS8weHR5eg.f934247dd8)。

## 三个词：Bee、员工、任务

Bee 是协调者，你只跟它说话。员工是一个 Agent CLI 的实例，有自己的引擎、工作目录、模型和长期规则。任务是你交给某个员工的一件活。

界面里，桌面版和网页版给每个员工单独开对话。你在 Bee 的对话里发一句"周五发 v0.4，登录跳转的 bug 要修，安装指南也要更新，每晚给我发进度汇总"，Bee 回一句"收到，我把活分给了三名员工"，下面冒出三张交接卡片，点哪张进哪个员工的对话，看它干活和回话。在聊天软件里没有这套卡片，结果直接回到同一个对话，开头标上员工的名字。

![OpenBee 桌面版主界面：左侧是 Bee 和十几个员工的会话列表，每个员工有卡通头像、最近一句进度和时间，右侧 Bee 展示了三张交接卡片，分别派给修登录跳转、更新安装指南和每日进度汇总的三名员工](https://i0.wp.com/cdn.skyimg.net/up/2026/12/30/7aa7c8298cb5a534672ae6f513b067dd.jpg)

它跟那种"在浏览器里再养一个助手"的产品不一路。OpenBee 不连模型 API，也不发自己的模型调用，员工的活就是本机那个 CLI 在跑，消耗的是你自己的 Claude 订阅、Codex 额度或者 API key。Bee 本身负责理解你的话、按员工描述挑人、建任务、把结果递回来。代价是必须先有一个能用的 CLI，好处是权限、模型、账单都还是你熟悉的那套。

## 员工：一个 CLI，一个目录，一套规则

新建员工可以跟 Bee 说（"帮我建一个员工，叫 Maya，负责后端修复，工作目录是 ~/code/api"），也可以点对话列表里的加号，桌面版按 ⌘N 或 Ctrl+N。

一个员工有这些字段：名称（必填，不能重名）、AI 引擎（必填，默认选默认引擎）、模型（可不填，不填就用设置里的默认模型，再没有就用引擎自己的默认）、描述（Bee 靠它分派任务，建议写）、工作约束、引擎参数（比如 `--effort high`）、工作目录（默认 `~/.openbee/worker/<员工 ID>`，不存在自动建）、权限、环境变量。后四项收在"高级配置"里。

描述是给 Bee 看的岗位说明，写得越具体，派活越准。工作约束是这个岗位的长期规矩，每次新对话开始时灌给员工，写法和提示词差不多：【工作范围】允许在 ~/code/api 里修 bug、补测试，禁止删数据、推 main、未经确认对外发布；【交付规范】汇报完成前先跑测试，说明过没过。改约束从下一次对话开始生效，用"新对话"或 `/clear <员工名>` 触发，定时任务在下一次运行时生效。文档给了三个约束模板可以照抄。Bee 自己还记偏好，你说"记住，日报都用中文写"，它下次照办，想让它忘也直接说。

派活有两种方式。正常跟 Bee 说，它按描述挑人；或者在消息开头直接喊员工名字（"Maya 看看登录测试"），跳过 Bee，名字里不能有空格。员工头像上的圆点表示空闲、工作中或异常，异常表示上一次跑失败，比如引擎压根没装。`/list` 能看全部员工状态。

权限那块值得单独说。员工随时可以给你发消息，但它想读 OpenBee 自己的数据得你授权：查询员工、查询任务、查询消息、查询旁听消息，四个勾选框，新员工默认一个都没有。只有 Bee 能新建或修改员工和任务。环境变量分全局、Bee、员工三级，同名时员工级优先，每次运行都传给引擎。

模型按引擎分开存，换引擎不会把原来的模型带过去。OpenCode 和 pi 只列已经配好 key 的服务商，所以得先在环境变量里填 key。引擎参数里如果写了 `--model` 或 `-m`，以参数为准。没有单独设引擎的员工走默认引擎，发 `/engine <引擎>` 能换，换了之后从新对话开始。

## 任务怎么排，结果在哪看

任务分三种。立即执行，"修一下登录跳转的 bug"；定时一次，"30 分钟后检查部署完了没"；周期任务，"每个工作日 9:00 汇总昨天的提交"，走 cron 语法，按服务器时区算，跑到你取消为止。

结果的去向分两路。聊天软件里回到发起的那个对话，开头标上员工名；桌面版和网页版在员工自己的对话里，从 Bee 的交接卡片进去。失败和取消也在同一个地方通知。失败的任务不会自动重试，要重跑得自己再发一次。

桌面版和网页版能看到员工和 Bee 的每一步：思考、读写哪些文件、跑了什么命令、输出是什么、发了什么消息。正在跑的时候在对话底部"处理中"或"思考中"旁边点"查看过程"，每 2 秒刷新；跑完的鼠标悬到回复上，点时间旁边的"查看过程"。面板顶部还显示这次运行用了多少 token，悬上去看输入、输出、缓存明细。这两个功能要引擎插件 0.3.0 以上，token 数要 0.4.0 以上，Codex 插件要等运行结束才显示。升级 OpenBee 之前的老回复没有这个入口。

排队规则简单：一个员工同一时间只做一个任务，其余排队；不同员工各跑各的。员工单次运行最长 24 小时，Bee 最长 10 分钟，想改就在 `~/.openbee/config.yaml` 里动 `bee.engine.timeout.worker` 和 `bee.engine.timeout.bee`，再 `openbee restart`。立即执行的任务带着这个对话里员工之前的上下文，定时一次和周期任务每次从头开始。OpenBee 重启后，没跑完的任务会重新运行。

停止和取消靠命令：`/stop <员工名>` 停某个员工在这个对话里的任务并保留上下文；`/cancel` 列出这个对话里的定时和倒计时任务，`/cancel <任务 ID>` 取消，ID 写前 8 位就行；`/clear` 重置上下文，定时任务保留，有任务在跑时要 30 秒内再发一次确认，或者 `/clear cancel` 反悔。`/status` 看活跃的上下文和正在跑的任务，`/list [关键词]` 按描述列员工。桌面端、网页和飞书里，`/status`、`/engine`、`/cancel` 和 `/clear` 的确认都带按钮。群里 `@机器人 /status` 也有效。

## 聊天软件能接 8 个

渠道都是插件，可以同时开好几个。文档里列出来的官方渠道是八个。

| 平台 | 插件 ID | Bee 在哪回复 | 要准备 |
| --- | --- | --- | --- |
| 飞书 / Lark | `feishu` | 单聊、群里 @ 它 | 带机器人能力的自建应用 |
| 钉钉 | `dingtalk` | 单聊、群里 @ 它 | Stream 模式机器人的企业内部应用 |
| 企业微信 | `wecom` | 单聊、群里 @ 它 | API 模式的智能机器人 |
| 微信 | `weixin` | 仅单聊 | 一个用来扫码的微信号 |
| Telegram | `telegram` | 私聊和群聊 | @BotFather 发的 Bot Token |
| Discord | `discord` | 私信、服务器里 @ 它 | 开了 Message Content Intent 的机器人 |
| Linear | `linear` | 带指定标签的 issue 及评论 | 个人 API Key |
| GitHub | `github` | 白名单账号打了标签的 issue 和 PR | 个人访问令牌 |

README 里数渠道时写了七个，漏了 GitHub，官网 FAQ 和 docs/chat-apps 里是八个。`docs/plugins.md` 的官方插件表列了 12 个：4 个引擎、7 个渠道、1 个头像包（mfers，sartoshi 画的 300 个头像，CC0），把 GitHub 加上就是 13 个。插件市场里装，或者 `openbee plugin install <id>`。

几个接入细节很省事：不需要 Webhook，不需要公网地址，插件自己往外连。机器人显示名要填对，群里的 @ 才会被剥掉。群里每个成员和 Bee 是各自独立的对话。谁能找到机器人由平台自己决定，Telegram 多一层 `/auth <授权码>`，Discord 可以限定服务器，GitHub 只认白名单账号。平台拒了凭证，插件会一直停在失败状态，直到你把配置改好。

## 聊天组件和旁听群聊

桌面端、网页版和飞书里，员工和 Bee 可以不回纯文字，改用组件：图表（柱状、折线、饼图）、指标（一个关键数字和涨跌）、步骤（分页指引）、卡片（并排对比几个选项，可带图和链接）、色卡（点了复制色值）、清单（逐项勾选）、表单（输入框、下拉、滑块、开关）。你用自己的话说就行，"把上周注册数画成图表"或者"给我一个填行程的表单"，它们该用的时候也会主动用。

清单的勾选状态存在服务器上，刷新还在；表单只能提交一次，提交的内容会变成你的下一条消息发给员工。飞书里这些是原生卡片，清单能在卡片里直接勾，表单能直接交，而且只对卡片对应的那个人开放操作，需要 OpenBee 1.0.20 和飞书插件 0.3.0。Telegram 等平台收到的是纯文字：图表变数值列表，清单变方框列表，表单变问题列表，回一条消息写答案。

另一个功能叫"旁听群聊"。给某个渠道打开"旁听群消息"后，OpenBee 会记录群里没有 @ 机器人的消息，Bee 不回复这些。你让 Bee 建一个 watcher 员工，比如"每天早上 9 点帮我看看群聊，有要紧事再告诉我"，它按计划读一遍，只在需要你出面时（客户改截止时间、线上故障）才发消息，没事一条不发。你觉得它报得不对，点"有用"或"没用"，它会记住哪些以后别提；它学到的东西存在工作目录的 `watch/profile.md` 里，改那个文件就能调它的关注点。

三个平台的额外门槛：Telegram 要在 BotFather 里 `/setprivacy` 选 Disable 再重新拉群，或者把机器人设成群管理员；Discord 要有 Message Content Intent；飞书要 `im:message.group_msg` 权限，得管理员审批，没有它飞书只推 @ 机器人的消息。这个功能需要 OpenBee 1.0.21 以上，以及 Telegram 或 Discord 插件 0.3.0、飞书插件 0.4.0。记录只存本机，留 30 天，附件只记文件名，飞书不给名字，watcher 看到的人和群都是 ID。文档特意提醒一句：打开之前先告诉群成员。

## 装法

桌面版给自己的电脑用，内置服务端，装这一个就够。macOS 用 `brew install --cask theopenbee/tap/openbee-desktop`；Windows 用 Scoop 加 `theopenbee` bucket 后装 `openbee-desktop`；Linux 或不想用包管理器的直接去 Releases 下。资产有两种桌面包：`openbee-desktop-…` 带服务端，`openbee-desktop-client-…` 是纯客户端，只连远端服务器，Homebrew 和 Scoop 装的都是带服务端的版本。打开应用，创建管理员账号，之后启动自动登录。菜单或设置里的"更换服务器"切到别的服务端。

发布包都没签名，首次启动会被系统拦。macOS 右键图标选"打开"，macOS 15 以后到系统设置 → 隐私与安全性点"仍要打开"，或者跑 `xattr -dr com.apple.quarantine /Applications/OpenBee.app`。Windows 在 SmartScreen 里点"更多信息"再点"仍要运行"。装完去 设置 → 插件 → 插件市场 装对应 CLI 的引擎；它默认用 PATH 上的 CLI，找不到就在插件配置里填路径：`openbee plugin configure claude --set path=/path/to/claude`。

服务端装在常开的机器上。最省事是 npm：

```
npm install -g @theopenbee/cli
openbee server -d
openbee plugin install claude
```

`openbee server -d` 后台启动，想让它在每次登录时自启，用 `openbee service install`，它会顺手把服务拉起来。浏览器开 `http://localhost:19876` 建管理员账号。其他安装方式还有 `install.sh` 一行脚本、Homebrew（`openbee`，不是 `openbee-desktop`）、Scoop、直接下压缩包放 PATH。日常命令：`openbee status` / `stop` / `restart`、`openbee backup` / `restore <file>`、`openbee upgrade`、`openbee reset-password`、`openbee plugin …`。

配置文件在 `~/.openbee/config.yaml`，首次启动自动生成，带随机密钥；数据库在 `~/.openbee/data/openbee.db`。改完配置执行 `openbee restart` 才生效，想换配置文件位置用 `-c /path/to/config.yaml`。数据会随着使用涨，主要是执行日志，设置 → 存储 里能看到谁占的空间，可以按保留期删掉执行日志、渠道媒体和网页聊天的上传文件。自动清理默认关，打开后默认保留 90 天，删了找不回，员工的工作目录不动。桌面版内置的服务端在应用启动时起、退出时停，macOS 和 Windows 关窗口后缩到菜单栏或托盘，Lin...