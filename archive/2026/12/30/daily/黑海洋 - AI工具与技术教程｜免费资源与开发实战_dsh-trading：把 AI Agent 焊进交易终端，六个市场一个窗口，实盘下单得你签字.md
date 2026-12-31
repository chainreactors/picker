---
title: dsh-trading：把 AI Agent 焊进交易终端，六个市场一个窗口，实盘下单得你签字
url: https://blog.upx8.com/dsh-trading-AI-Agent
source: 黑海洋 - AI工具与技术教程｜免费资源与开发实战
date: 2026-12-30
fetch_date: 2026-12-31T08:48:34.593274
---

# dsh-trading：把 AI Agent 焊进交易终端，六个市场一个窗口，实盘下单得你签字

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
dsh-trading：把 AI Agent 焊进交易终端，六个市场一个窗口…

# dsh-trading：把 AI Agent 焊进交易终端，六个市场一个窗口，实盘下单得你签字

[资源](https://blog.upx8.com/Free)
12-30
·
约 20 分钟
·
黑海洋
·

5,596

![dsh-trading 宣传图：三栏工作流配一个蓝发角色立绘，底部标着 19+ 连接器、DSH Baseline 0.1.2-alpha.1 和 PolyForm NC 1.0.0](https://i0.wp.com/cdn.skyimg.net/up/2026/12/30/53bd67a8bdbc3747c64958a95bec708f.jpg)

## 1. 先看数据

| 项目 | 值 |
| --- | --- |
| 主仓库 | [zhu1090093659/dsh-trading](https://blog.upx8.com/go/aHR0cHM6Ly9naXRodWIuY29tL3podTEwOTAwOTM2NTkvZHNoLXRyYWRpbmc.944db50e99)，TypeScript，仓库约 27 MB |
| 官网 | [dsh-trading.win](https://blog.upx8.com/go/aHR0cHM6Ly9kc2gtdHJhZGluZy53aW4.efd4ce8f25) |
| 当前版本 | v0.14.0（2026-12-30 09:49 UTC 发布）；npm 上 `@dshtrading/base` 也是 0.14.0，该包累计 42 个版本，首版 2026-09-03 |
| Star / Fork | 414 / 66，未关 issue 2 个（2026-12-30 抓取） |
| 建库 / 最近推送 | 2026-08-30 / 2026-12-30 |
| 许可 | PolyForm Noncommercial 1.0.0，非商业免费，商用要书面授权 |
| 底座 | DeepSeek Harness（npm `@deepseek-ai/dsh`，当前 0.4.0-rc.2）+ Cordis 微内核 |
| 源码构建环境 | Node `^24.22.3` 或 `>=26.13.1`，pnpm 11 |
| 桌面端 | macOS 13.0+（arm64 / amd64 的 dmg），Windows x64 的 NSIS 安装器 |

四个月攒到 414 星，不算爆发，但版本推得很凶：12 月 29 日凌晨 03:27 发 v0.13.1，到 30 日上午 09:49 发 v0.14.0，中间隔了 v0.13.3、v0.13.4、v0.13.5，一天多里五个版本。v0.14.0 的 Windows 安装包下载 11 次，两个 macOS dmg 分别 1 次和 2 次，属于还热乎的冷启动项目。项目名里的 DSH 指 DeepSeek Harness，是 DeepSeek 开源的 Agent 宿主，dsh-trading 就是跑在 DSH 上的一整套插件（profile 叫 `trading-web` 等），外加一个把 DSH 打包进去的桌面壳。

## 2. 终端里有什么

界面分三栏。左栏是跨市场自选，加密货币永续、美股、A 股、港股能并排放在一个列表里，截图里排着 HYPE/USDT、BTC、AAPL、贵州茅台和一只港股；永续合约带 `-SWAP` 后缀，OKX 的张币折算（`ctVal`）也做了。

中栏有三个视图来回切。行情视图用 TradingView Lightweight Charts v5 画图，周期从 5 分钟到周线，A 股和港股另有 5 日跨源分时；均线、EMA、BOLL、MACD、RSI、KDJ、超级趋势都能叠，软件里的 `indicator_get_values` 还能让 Agent 读到当前指标数值。它有个叫 KDAS 的"关键日"功能，在 K 线上点右键就能锚一条成本线，官方把它当卖点之一，我在文档里没找到完整的算法说明。策略视图放回测和选股器，知识库视图是 Obsidian 风格的关系图谱和 Markdown 卡片。

![dsh-trading 终端界面：左侧自选列着 HYPE/USDT、BTC、AAPL、贵州茅台与港股，中间是 K 线与盘口，右侧是 Agent 会话面板，底部一条显示持仓量、资金费率和多空人数比的永续合约数据](https://i0.wp.com/cdn.skyimg.net/up/2026/12/30/cdb5ffb88c867402acde565d0521e5a2.jpg)

右栏叫 SessionRail，常驻六个面板：定时任务、统一持仓台账、金十快讯（能按热度过滤）、宏观日历与 30 个国家的央行利率、工作区文件、Polymarket 的 FOMC 利率决议概率。持仓台账分待确认和已确认两区，带汇率换算。快讯、日历、利率、预测概率不只给 Agent 用，人眼也看同一块面板。

这套布局有个直接的好处：图表、盘口、持仓、新闻和 Agent 的对话在同一屏上，你在图表上点什么、想问什么，Agent 读的是同一份数据。至于用起来顺不顺手，我没装，说不了。

## 3. "大师"和三个子代理怎么分工

默认入口是一个叫 `master` 的"大师"角色，它下面挂着三个子代理预设：`instrument-researcher` 标的分析研究员、`trader` 交易员、`risk-reviewer` 风控审查员。README 写的流程是：先读统一资产台账（`holdings_list` / `holdings_stage`）和各市场余额，再优先检索用户知识库（`knowledge_search` / `knowledge_graph`），然后用 `trading_batch` 和 `trading_tools_index` 做批处理和工具索引，往三个方向派活。

研究员负责翻公告、基本面、估值，以及"反方情景"，它的工具是渐进加载的，先收窄工具面省上下文，需要时再激活剩下的。交易员草拟交易计划。风控看敞口、压力情景和否决条件。三个子代理只出分析和建议文本，下单和撤单始终由大师走一遍闸门再执行；研究员和风控拿到的是只读行情与 K 线，连接器列表里压根不挂下单/撤单口。

有一点官方在 README 里写得很老实：子代理继承会话工具面，公共的宿主工具仍然可见，角色分工靠 persona 约束，不是独立的安全沙箱。我理解这话的意思是，别指望给风控设个角色就能挡住它调用别的工具。真想隔离，用单独的系统用户或者干脆别给实盘 key。

纪律这块做成了随包分发的 Skill，不靠模型现场发挥：六个市场各有一份盘前风控清单（加密、美股、A 股、港股、期货、全球），一份五步法加密标的分析框架，一份公司估值手册，一份策略范式参考，一份内容提炼和知识沉淀（`content-insight`，能从 B 站、微信文章里抽东西），还有一份交易日志的规矩，分两轨记录"Agent 做了什么"和"你做了什么"，只追加、可审计。另有"中文 · 大师金句"语言包，属于界面装饰。

base 安装器会按你实际启用的市场生成角色，可以只装部分市场。默认新会话进"大师"，设置里能改。升级时旧的市场预设会挪到同级的 `.legacy-backup`，改过的或者带额外文件的目录原样保留，不删用户数据。

## 4. 六个市场、23 个连接器，哪些真能下单

README 第一段容易让人高估加密那边的交易能力，所以单独把"能下单"这一列按 `connectors-guide.md` 的口径列出来，不按 README 顶段的笼统写法。

| 市场 | 连接器 | 能下单的 |
| --- | --- | --- |
| 加密货币 | Binance、OKX、Bybit、CCXT（九所现货直连） | 只有 OKX，现货和永续都行，支持官方模拟盘和实盘；Binance、Bybit 现在只有行情；CCXT 只做现货行情 |
| 美股 | Alpaca、盈透 IBKR、Yahoo Finance、FMP、Finnhub、Polygon.io、Stooq | Alpaca（模拟与实盘 API）、IBKR（本机 Client Portal Gateway，默认 `localhost:5000`）；其余纯行情 |
| A 股 | 腾讯财经、东方财富、HiThink 同花顺/富遥、Tushare Pro、AkShare、MiniQMT、银河星耀数智 xysz | MiniQMT（本机券商网关，默认 `http://127.0.0.1:5800`）；其余是数据源，xysz 是纯行情 |
| 港股 | 腾讯港股、长桥、富途、老虎 | 长桥 OpenAPI、富途 OpenD（需本机 OpenD，桥在 11112）、老虎 Tiger OpenAPI；腾讯港股纯行情 |
| 国内期货 | HiThink（同花顺/富遥期货） | 没有，纯数据平面 |
| 全球与预测 | 金十数据 MCP、Polymarket | 都没有交易面，Polymarket 严格只读 |

23 这个数怎么来的：逐市场数下来是 25 行，HiThink 横跨 A 股和期货、腾讯行情横跨 A 股和港股，去重后正好 23 个唯一连接器。官方徽章和 FAQ 都写 23。

加密这边的实情值得单独讲。`connectors-guide.md` 写 Binance 签名下单未实现，live 档调用 `crypto_place_order` 直接抛 `TRADING_NOT_IMPLEMENTED`，连接器甚至不读任何凭据；Binance 路由下的永续下单显式报 `TRADING_UNSUPPORTED_SYMBOL`，不会偷偷回落到现货端点。Bybit 的账户面和交易面也没实现，凭据字段从设置页撤了。OKX 是唯一走通下单的：永续 `-SWAP` 的 `quantity` 按基础币算，连接器按 `ctVal` 折算成张、按 `lotSz` 向下取整，杠杆和保证金模式走 `crypto_set_leverage`，和下单共用同一套三态闸门。README 顶段把"OKX 含合约交易"和 Binance、Bybit 并排列出来，读快了会以为三家都能下，不是这么回事。

行情侧的能力都挺全。加密永续能看盘口、逐笔、持仓量、资金费率、结算倒计时、多空人数比；A 股有 L1/五档、集合竞价、日线与分钟线，xysz 号称有 2013 年至今的 1 分钟到月线全历史；港股有 Level 2 和窝轮牛熊证数据；国内期货覆盖上期所、大商所、郑商所、中金所、广期所的主力连续。全球这块靠金十的 MCP，97 个品种（贵金属、原油、铜、外汇、全球指数和 A 股指数），分钟 K 线只到 1 小时，日线以上显式报错。金十 MCP 免费注册，每个用户每个工具每天 1500 次，快讯只下发标题、时间和链接。

![dsh-trading 的设置 → 交易面板：顶部可选红涨绿跌或绿涨红跌的涨跌配色，下方加密货币选项卡列出 Binance、OKX、Bybit，OKX 被选中，每行带官方指引链接、环境变量名和未配置 / 配置 API 凭证按钮](https://i0.wp.com/cdn.skyimg.net/up/2026/12/30/513d060817227692cd3065433b762f33.jpg)

数据源可以热插拔。"设置 → 交易"里按市场选提供方，保存后行情面板立刻生效，Agent 下一轮会话自动跟上，不用重启也不用改配置文件。免费源不少：腾讯财经、东方财富、Yahoo、AkShare、Stooq、Polymarket 都不要 key，开箱能看。要真下单或者接云端模型就得自己填 key。凭证存本机，走环境变量，或者走设置中心写进当前 profile 的 `cordis.patch.yml`，都落在 `~/.dsh-trading` 里。

## 5. 回测、选股和知识图谱

回测内置六个范式：唐奇安突破、RSI 极值回归、EMA 双均线、布林带回归、200 日均线、12 月动量。工具是 `strategy_backtest` 和 `strategy_author`，选股器有五类，入口是 `screener_run` / `screener_author`。想写自己的指标有 `indicator_author`，写完还能用 `indicator_get_values` 验值。知识图谱支持聚类过滤，`content-insight` 把 B 站视频和微信文章拆成知识卡片存进去，还有每周交易计划生成。

这些东西的价值不在代码多复杂，而在把"事前定规矩、事后记账"做成了软件功能。回测和选股器决定你开盘前看什么，盘前清单决定你开仓前必须过哪几问，双轨日志决定你事后能不能复盘。用不用得起来全看人。回测结果我没有跑过，也不评价这几个经典范式能不能赚钱，六条都是公开教科书上的策略，不是作者发明的。

## 6. 实盘的闸门在哪

官方把"默认 dry-run"放在最显眼的位置，拆开看是四道闸。

最外面一道是 dry-run：所有下单、撤单工具默认只做本地仿真，跟交易所的模拟盘不是一回事，是软件自己拦下来不算真发单。想开实盘要显式设 `liveTrading: true`，而且这个开关没法被环境变量悄悄打开，`docs/current-state.md` 里列的不变量写着 dry-run 是默认且不可被环境变量绕过。

往里一道是人工审批：每笔实盘订单过 DSH 的审批层，弹卡片让人点 Allow once / Always allow / Deny，无头会话直接 fail-closed。

再往里是 Ed25519 授权平面，代码在 `packages/authority`。实盘开关不在 Agent 能写的路径上，只有人工签出来的密码学授权能打开实盘路由，Agent 侧读不到签材料；签署 CLI 拒绝用当前 uid 当 agent uid，`--force-dev` 能放行但会在 payload 里打 `dev=true`，读取端不带同样的 opt-in 会拒收。几个 fail-closed 默认值：缺 `DSH_TRADING_AUTHORITY_DIR` 一律拒；额度没有显式声明就拒，`Infinity` 不会当成无限；凭据出现 seam 就 fail-closed，模拟盘和实盘的 key 不通用；没见过的枚举值按最高档处理。

还剩一道界线在仓库边界上。README 写得很明白，带额度、风控核心、守护进程、网页驾驶舱和 iOS 观测端的"自动交易平面"2026 年 10 月就迁去了私有卫星仓 `dsh-trading-bot`，公开仓只留 `packages/authority` 和 `packages/bot-api` 两个接缝。交接页 `docs/current-state.md` 说 P5 路线走完了第 1 档 shadow 和第 2 档 paper（OKX 模拟盘），第 3 档小额实盘和带外退出演练还没做，要人签、要人在环。也就是说，想在这仓里找无人值守的自动炒币机器人，找不到，实现不在公开仓。

## 7. 装它要什么

两条路。桌面端省事，去 Releases 下安装包：macOS 两个 dmg（arm64 181.9 MB，amd64 192.1 MB），Windows 一个 exe（164.8 MB）。包里钉死了 Node、pnpm、DSH 宿主和裁剪过的 `trading-web` profile，首次启动自动在 `~/.dsh-trading` 播种配置，不碰你原来的 `~/.dsh`。壳是 mygo（Go 加系统 WebView，macOS 用 WKWebView，Windows 用 Edge WebView2，版本 v1.0.0-beta.18），Windows 装到 `%LOCALAPPDATA%\Programs\dsh-trading`，自带 VC++ 运行库和 WebView2 引导程序，支持单实例、崩溃后 10 分钟内最多自动恢复 3 次、关窗按进程组清理。发布包目前没签名，macOS 首次打开要 `xattr -cr "/Applications/dsh-trading.app" && open "/Applications/dsh-trading.app"`，Windows 遇 SmartScreen 得点"仍要运行"。桌面端还有内置更新器，v0.14.0 的更新包只有 3.5 MB，跟 180 MB 的完整安装包是两条通道。

命令行安装适合已经用过 DSH 的人。关键点是给交易单独一个 DSH home：

```
export DSH_HOME=~/.dsh-trading
dsh plugin --profile trading-web add @dshtrading/base @dshtrading/gui @dshtrading/bot-api @dshtrading/crypto @dshtrading/us
```

要哪个市场就在 `add` 后面补对应的包名：`@dshtrading/cn`、`@dshtrading/hk`、`@dshtrading/f...