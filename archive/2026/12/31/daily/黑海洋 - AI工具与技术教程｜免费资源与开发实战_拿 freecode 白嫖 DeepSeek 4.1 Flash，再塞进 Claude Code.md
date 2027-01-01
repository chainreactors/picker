---
title: 拿 freecode 白嫖 DeepSeek 4.1 Flash，再塞进 Claude Code
url: https://blog.upx8.com/freecode-DeepSeek-4-1-Flash-Claude-Code
source: 黑海洋 - AI工具与技术教程｜免费资源与开发实战
date: 2026-12-31
fetch_date: 2027-01-01T09:05:59.075028
---

# 拿 freecode 白嫖 DeepSeek 4.1 Flash，再塞进 Claude Code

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
拿 freecode 白嫖 DeepSeek 4.1 Flash，再塞进 Claude Code

# 拿 freecode 白嫖 DeepSeek 4.1 Flash，再塞进 Claude Code

[资源](https://blog.upx8.com/Free)
2026-12-31
·
约 22 分钟
·
黑海洋
·

6,580

freecode.sh 最近在圈子里传得挺快：GitHub 或 Google 账号登进去，网页和桌面端直接免费用 DeepSeek 4.1 Flash 和 Muse Ember 1.1，不要 API key，不要信用卡。首页原话写的是 "no api key, subscription, or credit card. Sponsors fund your inference."，账单那一栏明晃晃一个 `YOU PAY $0.00`。

注册地址（带我的邀请码，注册后 Account → Rewards 里能看到邀请奖励）：https://freecode.sh/?ref=eH83ss8cLYUD

麻烦在于它只给了 Web 和 Desktop 两个壳。npm 上那个官方终端包 `freecode-sh` 现在已经是 deprecated 状态，描述里直接写了 "The freecode terminal is paused. Use freecode Desktop or the web."。想把模型接进 Claude Code、Cline、Cursor 里当普通接口造，只能靠社区把桌面端的私有协议翻出来。`ldxm666/Freecode-2api` 干的就是这件事：本地起一个网关，把 freecode 账号池翻译成 OpenAI 和 Anthropic 两套协议。

下面按顺序讲：这东西的钱从哪来、额度怎么算、2api 做了什么、Windows 上怎么跑通、接 Claude Code 要改哪几个环境变量，以及我这几天踩到的坑。

## 先算账：免费靠什么撑着

官网的 how-its-free 页面把三块收入来源摊开写了：

1. 赞助商卡片。界面里那些 Neon、Resend、Vercel 的广告位，标着 sponsored，不写进你的代码文件。
2. 便宜模型。官方原话说会挑"capable and inexpensive to run"的模型，也会上 contributor models——模型提供方保留 prompt、回复和上下文，用来评估、开发或训练模型，换取更低成本。
3. 数据许可。官方原话："We may prepare and license eligible coding sessions to approved commercial and research partners for evaluating, developing and training AI models and related tools." 里面包括消息、工具调用、选中的项目文件和代码；还会给广告伙伴处理部分会话上下文做推荐匹配（做了 best-effort 脱敏）。

第三块才是重点。免费不是没有代价，代价是代码会话本身，只是这笔账不体现在账单上。官方说数据许可能通过 Account settings 随时 opt out，一些地区默认开、一些地区默认关。真拿它干活之前，至少去设置页看一眼开关状态。

我的建议很具体：公开仓库、练手项目、临时脚本、查文档、写周报这类随便贴；公司私有仓库、客户代码、带真实密钥的 `.env`、内网地址，别往里放。不是替谁操心，这东西的商业模式就是把会话拿去训练，你贴进去的每一行都可能进别人的训练集。

## 额度规则：官方口径和社区实测分开看

官方口径（docs/usage-limits）：

* 每个账号有个人 daily allowance，没有公开的 token 数字，只给百分比。
* 24 小时滚动窗口：从你当天第一次请求开始计时，过了 24 小时才重置，不是自然日零点。
* 网页侧栏头像周围那圈就是剩余额度，`/usage` 命令或者 Settings → Usage 能看明细。
* Account → Rewards → Usage resets 里可以用 reset 把当天余额拉满，不改变原定重置时间，没花完的不结转。
* 云项目每天全账号共享 8 小时运行时长，UTC 零点重置；本地项目不耗云时长。

2api README 里贴了一张作者实测的出口 IP 档位表，同一账号不改任何东西、只换出口 IP，上游给的槽位和预算就会变：

| 出口 IP | 并发槽位 | 每日预算 | 相对倍率 |
| --- | --- | --- | --- |
| 美国纯净住宅 IP | 0 / 10 | $1.00 / 天 | 4.0× |
| 欧洲纯净直连 IP | 0 / 6 | $0.50 / 天 | 2.0× |
| 日本 / 新加坡常规代理节点 | 0 / 4 | $0.25 / 天 | 1.0× |
| 数据中心 / 共享机场 / 被标记 VPN | 0 / 2 | 更低，易限流 | ≤ 0.5× |

这张表是 README 作者的实测数据，我没复测，但方向跟"出口地区影响免费档位"的直觉一致。用常规机场节点大概率落在 1× 那档，别把它当无限量用。

另外 README 还给了一个数字：冷启动时 1M token 约扣掉日预算的 3.45%，多轮续聊把前缀缓存吃满后能压到 0.10% 左右。这个差距是后面讲 KV 缓存保护的动机。

## Freecode-2api 这层翻译器做了什么

项目是纯 Rust 写的（Tokio + Axum 0.8 + Reqwest + P-256），Cargo 构建出单文件 `fc2api.exe`，作者说常驻内存 13 MB 左右，默认监听 `0.0.0.0:7865`。架构上分几块：

* **双协议**：同时开 `/v1/chat/completions`（OpenAI 兼容，含流式、`reasoning_content`、usage）和 `/v1/messages`（Anthropic 原生，含 `/v1/messages/count_tokens`）。Claude Code、OpenCode、Cline 走 Anthropic；Cursor、Cherry Studio、各种 OpenAI SDK 走 OpenAI。
* **多账号池**：每个账号独立生成一把 P-256 DPoP 密钥和设备指纹，不碰本机 Freecode Desktop 的登录态。目标端点是 `auth.freecode.sh` 和 `api.freecode.sh`，登录走设备码（OAuth device flow）或浏览器 OAuth，还能把整个池子打包成 `fcv3:` 字符串导进导出。
* **调度**：优先用高槽位、高额度的号；连续对话锁在同一个"暖号"上保住上游 KV 缓存；遇到 429 / 409 / 529 自动换号重试，单模型独立冷却，连续失败会触发熔断不连坐。
* **KV 缓存保护**：这是 README 里篇幅最大的一块。Claude Code 每轮往 `system[0]` 第 0 字节塞一个动态哈希 `cch=<5位hex>`，上游前缀缓存直接 100% 失效，整段按冷启动计费；网关转发前把这个易变行剥掉，再把 `tools[]` 按名字排序，然后用 SHA-256 段哈希追踪前缀命中，把 Anthropic 的 `cache_read_input_tokens` 和 OpenAI 的 `cached_tokens` 折算回传。
* **工具调用与思维链**：多轮 `tool_use` / `tool_result` 的中继租约、超长工具 ID 的双向压缩映射、`<fc_thought>` 流式拆链。
* **代理与自愈**：`socks5://`、`socks5h://`、`http://` 三种上游代理，本机代理断线自动退回直连，每 30 秒探测恢复；日志里的代理密码打码。
* **内嵌面板**：账号池、额度、槽位、用量折线图、请求归档、在线对话测试都在单文件里；`panel_local_only` 默认 true，局域网访问 `/panel/` 直接 403，但带 api\_key 调 `/v1/*` 可以局域网共享。

模型 ID 以 README 为准：

| 模型 ID | 实际模型 | 备注 |
| --- | --- | --- |
| `free` | DeepSeek 4.1 Flash | 主力，别名 `deepseek-4.1-flash`、`deepseek-reasoner`、`free-think` |
| `muse-ember` | Muse Ember 1.1 | 别名 `muse-ember-1.1`、`ember-think` |
| `gemini-neon` | Gemini Helium | 上游限时活动槽位，看地区和负载，会消失 |
| `gpt-astra` | GPT Astra | 视账号/活动槽位动态开放 |

上下文长度默认声明 1,048,576（1M），最大输出 131,072（128K），`config.json` 里可改。这两个数字是网关对上声明的上限，不代表上游每次都给满，长上下文照样吃额度。

**仓库当前状态得说清楚。** 截至 2026-12-31 查 GitHub API：仓库 12 月 28 日创建，只有 1 个 commit（`9389814`，initial open-source release v0.2.0），4 star、1 fork，`archived: true`，Releases 页面是空的。README 和 `setup.ps1` 里都写着"去 GitHub Releases 直接下载编译好的 `fc2api.exe`"，现在这个入口没有东西可下。所以想用这一版，得自己装 Rust 编译；不想编就看后面"其他同类项目"里那几个还在更新的。

## Windows 上从零跑通

前提：能访问 freecode.sh 的网络环境（国内直连打不开，后面会讲代理）；Rust 工具链；VS Build Tools 的 C++ 组件（Windows 上 `cargo build` 要 `link.exe`，只装 rustup 不勾 MSVC 会在链接阶段报错）。

**第一步，注册并把网页版跑通。** 打开 https://freecode.sh/?ref=eH83ss8cLYUD ，GitHub 或 Google 登录，进 `/app` 随便发一句，确认页面在出字、头像旁边的额度圈在掉。这一步是为了排除账号本身没额度或被风控，别等网关搭好了再回头查。

**第二步，装 Rust。**

```
# 已有 rustup 的跳过；没有的话装完之后重开终端
winget install Rustlang.Rustup
# 缺链接器就装 VS Build Tools，勾"使用 C++ 的桌面开发"
winget install Microsoft.VisualStudio.2022.BuildTools
```

**第三步，把仓库拉下来编译启动。**

```
git clone https://github.com/ldxm666/Freecode-2api.git
cd Freecode-2api
powershell -NoProfile -ExecutionPolicy Bypass -File .\setup.ps1
```

`setup.ps1` 干的事（读源码确认过）：`cargo build --release --locked` 编出 `target\release\fc2api.exe` 并拷到根目录；首次运行生成 `config.json`，随机 `sk-fc-` 开头的 api\_key 写进去；建 `auths/`、`data/`、`logs/`；调用 `start-freecode2api.ps1` 后台启动；轮询 `http://127.0.0.1:7865/healthz`；最后打印 API Key 并打开浏览器到面板。也可以直接双击根目录的 `一键部署.cmd`。

没有 Windows 环境就走 Docker，仓库自带 `Dockerfile` 和 `docker-compose.yml`，端口映射 `7865:7865`，挂载 `config.json`、`auths`、`data`：

```
git clone https://github.com/ldxm666/Freecode-2api.git
cd Freecode-2api
cp config.example.json config.json
# 改掉 config.json 里的 api_key，需要的话填 upstream.proxy_url
mkdir -p auths data
docker compose up -d --build
docker compose logs -f
```

**第四步，登录面板、把 freecode 账号塞进池子。** 浏览器开 `http://127.0.0.1:7865/panel/`，输 `config.json` 里的 `api_key`（`copy-api-key.ps1` / `复制密钥.cmd` 能直接拷到剪贴板）。点「添加账号」→「设备码登录」，页面会生成一条授权链接和一次性验证码，点「复制链接」在任意浏览器打开，用第二步那个 GitHub 账号登录确认。没注册过 freecode 的新号，网关会自动跑一遍新手激活。面板里能看到账号的槽位、额度百分比、冷却状态。

**第五步，配代理。** 国内网络直连 `freecode.sh` 和 `api.freecode.sh` 不通，网关必须显式配上游代理，浏览器能开不等于网关能开。面板「系统设置 → 上游代理」或者直接改 `config.json`：

```
{
  "upstream": {
    "proxy_url": "socks5h://127.0.0.1:10808"
  }
}
```

写 `socks5h://`，DNS 交给代理端解析；`socks5://` 是本地解析，遇到被污染的域名会解析出假 IP。这跟 v2rayN 的 socks 口 10808 对得上，Clash 用 `http://127.0.0.1:7890`。保存后热重载，不用重启。出口节点决定你的额度档位，常规日本/新加坡节点对应上面表的 1× 档；想试更高档得自己有干净的住宅出口，别拿机房 IP 硬刷，反而掉到 0.5× 以下。

**第六步，验一下。**

```
curl -s http://127.0.0.1:7865/healthz
curl -s http://127.0.0.1:7865/v1/models -H "Authorization: Bearer sk-fc-你的key"
curl -s http://127.0.0.1:7865/v1/messages \
  -H "x-api-key: sk-fc-你的key" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{"model":"free","max_tokens":64,"messages":[{"role":"user","content":"只回复 OK"}]}'
```

`/v1/messages` 能回出 Anthropic 格式的 JSON，说明整条链路已经通了，后面只是把 Claude Code 指过来。

## 接 Claude Code

Claude Code 认 `ANTHROPIC_BASE_URL` 和 `ANTHROPIC_AUTH_TOKEN`，网关的 Anthropic 端点就在根路径，不用带 `/v1`。

Git Bash 临时用：

```
export ANTHROPIC_BASE_URL="http://127.0.0.1:7865"
export ANTHROPIC_AUTH_TOKEN="sk-fc-你的key"
export ANTHROPIC_MODEL="free"
export ANTHROPIC_SMALL_FAST_MODEL="free"
claude
```

PowerShell 临时用：

```
$env:ANTHROPIC_BASE_URL = "http://127.0.0.1:7865"
$env:ANTHROPIC_AUTH_TOKEN = "sk-fc-你的key"
$env:ANTHROPIC_MODEL = "free"
$env:ANTHROPIC_SMALL_FAST_MODEL = "free"
claude
```

要长期生效就 `setx`，然后**重开一个终端**：

```
setx ANTHROPIC_BASE_URL "http://127.0.0.1:7865"
setx ANT...