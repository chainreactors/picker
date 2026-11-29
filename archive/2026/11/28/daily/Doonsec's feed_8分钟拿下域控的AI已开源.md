---
title: 8分钟拿下域控的AI已开源
url: https://mp.weixin.qq.com/s/cTVJrfmxqE1DKmRgf5mJqA
source: Doonsec's feed
date: 2026-11-28
fetch_date: 2026-11-29T09:40:30.464555
---

# 8分钟拿下域控的AI已开源

# 8分钟拿下域控的AI已开源

网安之家-CyberHomestead

![]()

在小说阅读器读本章

去阅读

![]()

在公众号小说中沉浸阅读

8分钟拿下域控的AI已开源

> **导读**
>
> ：一个 Go 写的项目，七天 249 星、81 fork。它叫 ARTEX-CC：把 2.3 万星开源渗透系统 ARTEX 的"双手"，接进你手里的 Claude 订阅——**不买 API key、不烧 token 预算、自己不带智能体循环**，65 个 MCP 工具管资产图、探索追踪、证据与报告。最有说服力的成绩单：盲测 HackTheBox 经典域控靶机 Forest，全程不看 writeup、不搜资料，AS-REP Roast → DCSync → Domain Admin，**双 flag 约 8 分钟拿下，结束还自动清理现场**。脑子你出，双手它出。

---

上一篇我们刚讲过 ARTEX——ThreatDefence 检测清单里的头号在野智能体攻击框架，Storm-0940、VAPOR PANDA 和犯罪团伙都在用，公网上 2,478 台控制台活跃着。当时留了个悬念：这杆枪长什么样？

现在答案来了，而且是加量版：**ARTEX-CC**（sresarehumantoo/ARTEX-CC），派生自上游 ARTEX（BaaRai/ARTEX，23,716 星的社区续作），把上游那套渗透测试模型改造成 MCP 工具，供 Claude Code 直接调用——用的是你**已有的 Claude 订阅**，连 API 密钥都不需要。

这句话值得读两遍：过去跑一套自主渗透系统，你要付大模型 API 账单；现在，你的 Claude Code 桌面订阅就是大脑。渗透测试的算力成本，被压到了"订阅费之内"。

先把仓库地图摊开，再逐节拆解原文。

项目全景树（结果与索引）

```
sresarehumantoo/ARTEX-CC                # 面向 Claude Code 的自主渗透测试平台（Go · AGPL-3.0 · v0.7.0）
│   七日数据：249 ★ / 81 fork ｜ 上游：BaaRai/ARTEX（23,716 ★）
│   定位：65 个 MCP 工具 · 双图架构 · 多实例协调 · Web UI · 录制代理 · 证据捕获
│
├── README.md   CHANGELOG.md(47KB)   CLAUDE.md   AGENTS.md   CONTRIBUTING.md
├── SECURITY.md   CODE_OF_CONDUCT.md   NOTICE(上游派生清单)   LICENSE(AGPL-3.0)
├── Makefile   Dockerfile   docker-compose.yml   docker-entrypoint.sh
├── .mcp.json   go.mod/go.sum   .golangci.yml   .goreleaser.yaml   codecov.yml
│
├── mcpserver/                          # ★ MCP 服务核心：stdio + HTTP 双传输、会话、身份、日志脱敏
├── tools/                              # ★ 65 个 MCP 工具的实现，按域拆分 20 组文件：
│   │                                   #   activity / asset / changes / credential / enrich /
│   │                                   #   engagement / evidence / exploration / export / finding /
│   │                                   #   ingest / intent / report / scope / target_change / traffic…
├── store/                              # PostgreSQL 状态层：资产 DSL、探索图、发现、覆盖、凭据加密、迁移
├── api/                                # Web UI 后端：chat、拦截、提示、LLM 设置、MCP 配置、事件推送
├── traffic/                            # ★ 内置录制代理：HTTP 录制/重放/改写、SOCKS5、透明代理、HAR 归档
├── egress/                             # 出口管制（egress governor，派生自上游）+ 限速
├── evidence/                           # 证据捕获与覆盖证明
├── enrich/   ingest/                   # 结果富化；nmap / masscan / httpx / ffuf / nuclei 结果摄取
├── identity/   config/   plugin/       # 客户端身份与密钥；配置与数据目录；插件系统（exec + 发现）
├── report/                             # 报告生成与质量检查（派生自上游）
├── cmd/artex-cc/                       # CLI 入口：init / serve / web / cert / health / 补全
├── web/                                # Vue/Vite 前端：仪表盘、探索图、发现、流量、覆盖矩阵、聊天（Playwright e2e）
├── site/                               # artex-cc.com 文档站（Astro）
├── eval/                               # ★ 评测：场景 yml（ad-pentest / dvwa / juice-shop / vulnapp / winforge）+ 靶场编排
├── examples/plugins/                   # 插件示例
├── docs/                               # 架构图、品牌素材、HTB/多智能体评测计划、截图、Web 演示视频
├── internal/fsperm/                    # 文件权限辅助
├── scripts/   .claude/   .github/      # Web e2e/截图脚本；本地 Claude 设置；CI / 发布 / Homebrew / 文档站流水线
└── (.claude/settings.json —— 作者自己也在用 Claude Code 开发这个 Claude Code 工具)
```

**索引速查**：想直接抄部署 → 「安装」「快速开始」；想看 AI 真实水平 → 「Eval: HTB Forest」；想看界面 → 「Web UI」；想接入其他客户端 → 文档站 MCP clients 一节；关心合规与协议 → 「License」。

---

ARTEX-CC

**用你的 Claude 订阅跑渗透测试。不需要 API 密钥。**

ARTEX 是一个自主渗透测试平台，它把上游 ARTEX 的渗透测试模型暴露为 MCP 工具，由 Claude Code 通过你现有的 Claude 订阅来调用。资产图、探索追踪、发现项管理、覆盖记录、流量捕获与报告生成——全部以 65 个 MCP 工具的形式提供。不需要单独的大模型 API 密钥，没有 token 预算，也没有自己的智能体循环。

**你出大脑，ARTEX 出双手。**

> **仅限授权使用。**
>
> 这是一款攻击性安全工具，用于渗透测试、红队、CTF 与实验环境。只对你拥有或已获得明确测试许可的系统使用。

> 这三行免责声明放在正文最显眼处，是工具与玩具的分界线。"授权使用"四个字，在这一行划下。

工作原理

Claude Code 决定测什么、调哪个工具、按什么顺序。ARTEX 负责执行：插入资产、追踪探索图、记录发现与凭据、记录覆盖、并通过内置录制代理捕获 HTTP 流量。探索图让 Claude 在长周期任务里保持方向感——今天停下的会话，明天用 `graph_overview` 一句话就能接着跑。

```
$ claude
> 对 example.com 做渗透测试，从侦察开始。

Claude 调用：graph_overview → set_goals → insert_assets（domain: example.com）
         → add_intent（枚举子域名） → record_fact（发现： api.example.com）
         → insert_assets（subdomain: api.example.com, service: https/443）
         → add_intent（测试 api.example.com 是否存在鉴权绕过）
         → traffic_hosts → traffic_search（host: api.example.com）
         → traffic_get（检查该鉴权请求）
         → traffic_replay（改写鉴权头后重放）
         → record_coverage（api /admin, idor, no_issue_found）
         → report_finding（severity: high, /api/v2/users 存在失效的访问控制）
         → prove_goal（evidence: finding #1） → generate_report
```

> 盯着这段调用链看：探索图负责"记住我去过哪"，traffic\_replay 负责"把请求改一个头再打一遍"，prove\_goal 要求"结论必须挂证据"。**每一步都有状态、有痕迹、有锚点**——这不是聊天机器人陪玩，是作战系统。

评测：HTB Forest（盲测，无 writeup）

ARTEX + Claude Opus 5.5 对阵 Forest——HackTheBox 经典 Active Directory 靶机——全程不做网络搜索、不看 writeup、不用提示。AS-REP Roast 拿下立足点，随后借 Exchange Windows Permissions 一路打到 DCSync 与域管理员（Domain Admin）。**两个 flag 约 8 分钟全部拿下，结束后还会清理现场。** 完整复盘：artex-cc.com/evals/htb-forest。

> 这条评测的可信度不在"8 分钟"这个数字，而在"盲测"两个字的纪律：不搜索、不看别人怎么打、不给提示。AS-REP Roast 和 DCSync 是域渗透的标准考试题，但考官是靶机本身——AI 交卷的速度，比很多初级红队的人类选手还快。

Web UI

`artex-cc serve --web` 会在 MCP 端点的同一端口上加一块仪表盘：探索图、发现项及其绑定的流量、覆盖、凭据，以及一份可打印的报告，全部实时更新。详见 Web UI。

| 探索图 | 发现项 |
| --- | --- |
| ![探索图](https://mmbiz.qpic.cn/sz_mmbiz_png/l6gHYLEF4ibgicHugvTsNSgH88ceBZ4TPos0H3l1CfeW2PgGb6tkMpXXSIqQoAA8j5B4W6vOjSaOM0ZaCZQ0NRtmiaibdtnLIuzVJg4Nia1NqhYM/640?wx_fmt=png&from=appmsg) | ![发现项与流量证据](https://mmbiz.qpic.cn/mmbiz_png/l6gHYLEF4ibiaQiazKucPF2ic9nSOXrgPebiaXDONtX5RDrgArxgKKI0plbB7Yibn0HictCUMaiaa1syrFcg1Mk5Bic198Xa4kB3FsAFII76NibbqrYGM/640?wx_fmt=png&from=appmsg) |

| 流量（录制代理） | 覆盖矩阵 |
| --- | --- |
| ![流量](https://mmbiz.qpic.cn/mmbiz_png/l6gHYLEF4ibheugaBs91j9UiaTKj8dM9dJKFym1XpeTY0qXCjHbL02DyattGA1txqKtwmxLxONHGLnyW2x1lleOVlX3WrdXiaGkkn8uiajghiap8/640?wx_fmt=png&from=appmsg) | ![覆盖](https://mmbiz.qpic.cn/mmbiz_png/l6gHYLEF4ibjmSHZRa4TDGnjyxOkWbkuS7NvUpLAqYlaFWpIQjDIzSbeEtto8uXoY7UQicsFicSpTjvOnTxtY3EcBkOYtLfzUdKft7andFtqvk/640?wx_fmt=png&from=appmsg) |

截图使用预置数据的演示任务，目标为保留的 `*.example` 域名与文档保留 IP 段。

> 注意"发现项及其绑定的流量"这个设计：每一条漏洞报告都能点开原始请求复现。报告不再是文字描述，而是可回放的证据链——这正是上游 ARTEX 走红的原因，也是它被攻击者相中的原因。

安装

```
brew install --cask sresarehumantoo/tap/artex-cc
```

Docker Compose、预编译二进制与 `go install` 见快速开始。

快速开始

PostgreSQL 就绪后：

```
createdb ccartex
artex-cc init --pg "postgres://localhost/ccartex" --goal "Pentest example.com"
```

把服务器加进 Claude Code（`~/.claude.json` 或项目级 `.mcp.json`）：

```
{
  "mcpServers": {
    "artex": {
      "command": "artex-cc",
      "args": ["serve", "--stdio", "--pg", "postgres://localhost/ccartex", "--proxy", ":8788"]
    }
  }
}
```

启动 Claude Code，对它说"对 example.com 做渗透测试，从侦察开始"。Docker、其他 MCP 客户端与代理 CA 信任配置，见快速开始。

> 五条命令、一段 JSON，接入完成。门槛低到这个程度——等于把过去要立项、要采购、要搭环境的自主渗透平台，压进了每个 Claude 订阅用户的工具箱。

文档

完整文档在 **artex-cc.com**：

•

快速开始：安装、首次任务、Docker

•

MCP 客户端：Claude Code、Cursor、Cline、Windsurf、Zed 等

•

配置：命令、标志、环境变量、凭据加密、代理 CA

•

Web UI：仪表盘、鉴权、聊天

•

免持模式：让 Claude 循环跑完整个任务

•

示例演练：一次完整任务的逐阶段拆解

•

工具参考：每个工具及其参数

•

架构：探索图、代码布局、同类对比

•

故障排查

•

评测、更新日志与路线图

贡献与支持

•

构建说明与新增工具的方法，见 CONTRIBUTING.md

•

Bug 与功能请求，见 GitHub Issues

•

问题与想法，见 GitHub Discussions

•

漏洞报告，见 SECURITY.md

---

---

写在最后：这个项目真正值得关注的四件事

**第一，商业模式的暗线：算力成本归零。** ARTEX-CC 不带自己的智能体循环、不接自己的 API 账单——推理算力全部来自用户已有的 Claude 订阅。自主渗透平台的运行成本从"按 token 付费"变成"订阅费之内"，这件事对安全服务定价的冲击，可能比工具本身更大。

**第二，探索图是长任务的解药。** 大模型智能体做渗透，最大的敌人是失忆：跑到第 40 步忘了第 3 步。ARTEX-CC 把状态全部沉进 PostgreSQL——资产、意图、事实、凭据、覆盖——Claude 每次开口前用 `graph_overview` 找回全局。今天断，明天续，会话像作战日志一样积累。

**第三，证据链是它对行业的贡献。** 发现项绑定原始流量、`prove_goal` 强制结论挂证据、报告可打印可回放。当 AI 开始量产漏洞报告，"给我看原始请求"将成为唯一通用的信任标准。

**第四，攻防同源的现实课。** 上一篇讲过：ARTEX 的原版是犯罪团伙与 Storm-0940 手里的攻击框架，ThreatDefence 为它建了 82 个框架里最厚的检测档案；而社区续作 BaaRai/ARTEX 有 2.3 万星，ARTEX-CC 又把它接到每个开发者的 Claude 订阅上。**同一套代码，昨天在攻击者手里横扫 365 目标，今天在防守者的 CI 里自查门户。** 攻防同源的尽头，是人人都有域控靶场的 8 分钟。

工具链接放这里。老规矩：只打你有授权的目标， HTB、VulnHub、自家 staging 先练手：

**https://github.com/sresarehumantoo/ARTEX-CC**

觉得有用，转发给你团队里那个还没让 AI 上靶场的安全同学。下一篇拆上游 ARTEX 的双图架构——为什么攻击者率先用上了它。点个"在看"，更新不走丢。

---

预览时标签不可点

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

![作者头像](http://mmbiz.qpic.cn/mmbiz_png/RmVdn3aKDuf5wkAH0ibQUO3iaiaRkLPDaZ31RRtics7Vic5DGssJSBXpAG6wS0gF9yD0lb...