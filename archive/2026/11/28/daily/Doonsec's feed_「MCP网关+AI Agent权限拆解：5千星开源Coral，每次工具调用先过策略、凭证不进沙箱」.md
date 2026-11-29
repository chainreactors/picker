---
title: 「MCP网关+AI Agent权限拆解：5千星开源Coral，每次工具调用先过策略、凭证不进沙箱」
url: https://mp.weixin.qq.com/s/Y3vmdOlM-zeapHX3Ce097A
source: Doonsec's feed
date: 2026-11-28
fetch_date: 2026-11-29T09:40:38.296352
---

# 「MCP网关+AI Agent权限拆解：5千星开源Coral，每次工具调用先过策略、凭证不进沙箱」

# 「MCP网关+AI Agent权限拆解：5千星开源Coral，每次工具调用先过策略、凭证不进沙箱」

原创

句芒安全实验室
句芒安全实验室

句芒安全实验室

![]()

在小说阅读器读本章

去阅读

![]()

在公众号小说中沉浸阅读

先看一个每天都会发生的场景。

Agent 要往 Slack 发一条消息。MCP 网关告诉它：你能看见 `slack.postMessage` 这个工具。于是它就能发到任何频道、发任何内容。网关管的是「看得见哪些工具」，管不了「这一次调用该不该发、发给谁」。

Coral 想补的就是这一层。它不满足于告诉 Agent 有哪些工具，而是在每次调用真正发出去之前，拿这次调用的参数去过一遍工作区策略，过了才补上凭证、转发出去。

仓库是 `withcoral/coral`，Rust 写的，Apache-2.0（`ee/` 目录单独许可），最新版 v1.11.0（2026-11-26）。截至 2026 年 11 月 28 日，GitHub 上 5029 星、231 个 fork、166 个未关 issue，当天还有推送。官方口径是 450 多家公司在用，这个数字我没有独立核实。

![官方 demo 截图：Claude Code 里通过 coral-exec 让 Agent 先搜工具、再写 TypeScript 程序](https://mmbiz.qpic.cn/sz_mmbiz_png/J2hBCjr4LfvJ3NwP9eK5N79icevoFKu6eQ4sB358lrWpuax50BicS1K52iaeqIya0e5vG0FvUPQb5y5lKzyyRvNCTnabBibHjicrzW3WJmRD2tEY/640?wx_fmt=png "官方 demo 截图：Claude Code 里通过 coral-exec 让 Agent 先搜工具、再写 TypeScript 程序")

## 一、它卡在哪一层

MCP 网关的权限模型是工具级：Allow 就全放，Block 就全不放。问题在于工具的参数空间往往比工具名大得多。允许 `update_record`，就等于允许改任何一条记录的任何字段。

Coral 把粒度换成了「程序 + 调用」两层。

Agent 不再一个个调工具，而是写一段 TypeScript 程序，通过 `exec` 交给 Coral。程序里可以连续调多个工具、过滤结果、只把需要的字段返回。程序跑在全新的 V8 isolate 里。

这个 isolate 关掉了什么，仓库写得很具体。`forbidden_ambient_globals.js` 列了一份清单：`process`、`require`、`Buffer`、`Deno`、`Bun`、`fetch`、`XMLHttpRequest`、`WebSocket`、`crypto`、`localStorage`、`sessionStorage`、`indexedDB`、`File`、`FileReader`、`setTimeout`、`setInterval`、`Worker`、`MessageChannel`、`BroadcastChannel`，还有全部 TypedArray、`ArrayBuffer`、`SharedArrayBuffer`、`WebAssembly`、`Atomics`。字符串动态生成代码也在启动时关掉（`set_allow_generation_from_strings(false)`）。

换句话说，程序本身没有网络、没有文件、没有凭证、没有定时器，也没有办法自己造一个缓冲区绕过去。它只能做一件事：调 Coral 允许它调的工具。

这也是它和「给 Agent 一个容器」的思路的区别。容器隔离的是环境，Coral 隔离的是「这次调用能碰什么」。

## 二、三个关键设计

### 1. 策略在调用前判，不在提示词里劝

每个工具在工作区里有一档策略：Allow、Ask、Block。默认值不是拍脑袋定的：代码里判断这个工具是不是声明只读、或者 HTTP 方法是不是安全方法，是就直接放行，否则要求审批。

翻译一下：读操作默认放行，写操作默认要人批。

审批也不是「点一下同意这个工具」。一条审批绑定一次精确的 Invocation：哪个 provider、哪个工具、哪组参数、哪个账号、哪条凭证路由，都记在审批请求里。决定一旦做出就不再变，第一个决定胜出，过期的审批自动作废。

权限同样清楚：只有 User 能批，Agent 不能自己批自己；Agent 发起的调用，只有工作区 Owner 能批。代码里 `addProvider`、`updateProvider`、`updatePolicy` 三个内置工具都写着同一句话：Only a User reaches，Agent 调会被 `AuthorityLost` 拒掉。也就是说，Agent 改不了自己的工作区配置，也改不了自己的策略。

这一层比「提示词里写不要做危险操作」硬得多。提示词是建议，策略是事实。

### 2. 凭证不进程序，出网按地址判

Coral 的凭证是加密存的，用的是 ring 的 AEAD，密钥来自环境变量 `key_env` 或者云 secret manager。代码注释写得很直白：密钥不进持久化、不进诊断输出、不进程序；密钥丢了就 fail closed，已有的无效密钥不会被悄悄替换。

不设 `key_env` 的时候，Coral 会自己生成一个密钥文件 `credentials.key`，放在配置目录里，权限 0600，如果发现组或其他用户可读就拒绝启动。这一点比很多工具认真，但也要看清：默认情况下锁和钥匙放在同一个目录，备份和快照会把它们一起带走。生产环境应该用 `key_env` 或云 secret manager。

凭证在什么时候进请求？在策略判完之后。Agent 的程序里永远拿不到真凭证，Coral 在网关注入。程序里就算把请求打出来，也只有占位符。

出网策略是另一个独立开关。ADR 0008 写得很清楚：公网只允许 HTTPS；loopback 和私网各有一档 deny / https / http-and-https，默认 deny；私网的定义只有 RFC 1918 和 IPv6 ULA，云元数据、link-local、CGNAT 永远拒绝。DNS 在连接时校验，重定向也校验，所以一个先解析到公网、后来解析到内网的域名仍然会被拦。

有一个细节值得单独说：没有 `[auth]` 的开发模式，loopback 和私网默认是 http-and-https，方便你连本机服务；一旦配上 `[auth]`，两者默认变 deny。这个默认值的变化是对的，但它也意味着「本机开发能跑通」不代表「生产配置安全」，上生产前要自己确认这两个键。

### 3. 跑在独立进程，但隔离的是资源不是访问

v1.11 的架构里，编译和执行程序的 V8 不在 Coral 主进程里，而在 Run Executor 里。本地子进程默认开，跑的时候用 Coral 的 OS 用户，环境变量只有时区、locale 和 OpenTelemetry 三项。

ADR 0027 自己把边界写出来了：本地子进程「隔离资源使用和失败，不隔离访问」（isolates resource use and failures, not access）。这句话很重要。它意味着：如果 V8 本身被逃逸，落地进程拥有的是 Coral 这个 OS 用户的文件权限，不是沙箱权限。要隔离访问，得把 Run Executor 放进独立容器：没有 ingress、没有 volume、没有除自己凭证和 collector header 之外的 secret、出网只到 Coral、DNS 和 collector。

所以它的定位要放准：它是「调用层的策略闸门」，不是「进程级沙箱」。这两件事不能互相替代。

## 三、上手

桌面版直接下载，macOS 只支持 Apple 芯片，Windows x64，Linux x86\_64。团队用 Docker Compose 或 Kubernetes 自托管，需要 OIDC 身份提供方、一个做 TLS 的反向代理、SQLite 或 Postgres。

加一个 provider：从 catalog 选，或者自带 OpenAPI 文档、MCP 服务器。默认读工具直接跑，其它要审批。

接 Agent 就一行：

```
claude mcp add --scope user --transport http coral <your-mcp-url>
codex mcp add coral --url <your-mcp-url>
```

配了 auth 的 MCP 端点走 OAuth bearer，不是把 URL 发给谁谁就能用。

然后让 Agent 干一件真事。官方 demo 里是「把没有 reviewer 的 PR 发到 #engineering」：程序先搜 GitHub 和 Slack 的工具，再写一段程序列 PR、过滤、发 Slack，只把 PR 号返回给 Agent。

![官方 demo 截图：一次运行的记录页，能看到每次工具调用、耗时，以及「存为自定义工具」](https://mmbiz.qpic.cn/mmbiz_png/J2hBCjr4LfsOjtibrLaPyJXNb5toNBEyLJOFRiaORg3FobVLK5J7icpeqRSh2YNHiaLRGtrZ4hQfdKgbd54FQanM4GyEQkNShdmiaA13VmrosgLo/640?wx_fmt=png "官方 demo 截图：一次运行的记录页，能看到每次工具调用、耗时，以及「存为自定义工具」")

跑成功之后，这段程序可以存成私有工具，下次一步调用；Owner 审核源码后可以发布成共享工具，工作区里所有人可调，版本不可变。

![官方 demo 截图：自定义工具详情页，输入声明是 TypeScript interface，发布前可读源码](https://mmbiz.qpic.cn/sz_mmbiz_png/J2hBCjr4LfswXx7B7BhTUDC79D8ASJsHNGHOQjjkibEa9MrCm1EpR94ia3sORsL3GibkPuwzByhiatGZJtSO244qPF1xPUVdxGOYBQ9icOhSjJ2o/640?wx_fmt=png "官方 demo 截图：自定义工具详情页，输入声明是 TypeScript interface，发布前可读源码")

## 四、避坑

第一，它管调用，不管意图。仓库里没有提示注入检测，也没有把 provider 的工具描述统一包成不可信内容——我 grep 过 untrusted，只在测试里出现。也就是说，工具描述里的隐藏指令、issue 里的一段「顺便执行」，仍然可能让 Agent 去调一个被 Allow 的读工具。策略能保证「这次调用被允许」，保证不了「这次调用该不该发生」。真正的护栏是：读工具也用 Ask，或者只给它最小数据集。

第二，撤销有时序。代码注释写得很清楚：先 commit 的撤销能看到，dispatch 已经开始之后 commit 的撤销，不会停掉那一次调用。所以「一键断供」不等于「正在跑的调用立刻停」。

第三，本地子进程和 Coral 同用户。上面说过，这里只提醒一句：如果你的威胁模型里有「V8 逃逸」，就必须把 Run Executor 放独立容器。

第四，类型检查是建议，不是门。ADR 0020 明确写：保存一个有类型错误的工具仍然成功。共享工具的声明对所有 Principal 可见，官方接受这个取舍，理由是源码本来也人人可读。这意味着审批人看到的「声明」可能和实际行为不一致，审批时最好扫一眼源码，而不是只看声明。

第五，审批疲劳是真实风险。审批看的是参数，但如果参数里是一大段 base64、压缩包、或者几百行 JSON，人很难判断。默认读工具还直接放行。最实际的做法是把写工具收窄到具体频道、具体仓库、具体字段，而不是给人一堆「同意 / 拒绝」。

第六，默认值分环境。没有 `[auth]` 时 loopback 和私网默认放行；有 `[auth]` 时默认拒绝。别拿开发机的配置当生产配置。

第七，默认密钥文件。不设 `key_env` 时 `credentials.key` 和数据库在同一个配置目录，权限 0600，但备份会一起带走。生产用 `key_env` 或云 secret manager，并且单独备份密钥。

第八，基准数字是厂商自测。34 个任务，12.2M → 7.7M tokens，9.86 → 6.79 美元，47 → 33 分钟，34/34 正确（原来 33/34）。官方文档自己也列了变差的任务：+25% tokens、+133% 时间。这些数字能说明方向，不能当保证。5,000 多个数据库和 SaaS 是「能接」，不是「接得好」；OpenAPI 文档不准，类型和「成功」的判定就会错（ADR 0019 只把声明的 2xx 当成功）。

## 五、适合谁

适合：团队要把 Agent 接进内部系统（GitHub、Linear、Slack、数据库），又要能回答「谁在什么时候调了什么、谁批的」；安全团队要给 Agent 做最小权限、审批、凭证隔离，而不是只买一个 MCP 网关；需要「成功的操作可复用」的团队，把一次跑通的程序沉淀成工具。

不适合：需要强隔离的，用独立容器或 microVM 跑 Run Executor；需要拦「意图」的，Coral 不判断意图，只判调用；单人本地玩票的，桌面版够用，但别指望它替你写策略。

## 最后

2026 年 Agent 安全的焦点，正在从「模型会不会被越狱」转向「Agent 拿什么权限、调了什么、谁批的」。Coral 代表的是后一条路线：把权限从提示词搬进运行时，把凭证从 Agent 手里拿走，把每一次调用留下记录。

它不完美：管不了意图，管不了 V8 逃逸，撤销还有时序。但至少，「允许」这件事从一句提示词，变成了一个可以审计的事实。

预览时标签不可点

作者提示: 内容由AI生成

不喜欢

![]()

微信扫一扫
关注该公众号

知道了

![]()
微信扫一扫
使用小程序

取消
允许

取消
允许

取消
允许

×
分析

![跳转二维码]()

![作者头像](http://mmbiz.qpic.cn/mmbiz_png/hHXiayYmia1LqLl6UmtMH3DtucaIaicr9HY5ffO5ckGVia3LvuCPCDNRNAX9fEmhicdmtRshennOyOqtPic6GTeASRNg/0?wx_fmt=png)

微信扫一扫可打开此内容，
使用完整服务

：
，
，
，
，
，
，
，
，
，
，
，
，
。

视频
小程序
赞
，轻点两下取消赞
推荐
，轻点两下取消推荐
分享
留言
收藏
听过