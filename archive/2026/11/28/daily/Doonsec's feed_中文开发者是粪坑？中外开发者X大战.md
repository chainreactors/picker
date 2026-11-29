---
title: 中文开发者是粪坑？中外开发者X大战
url: https://mp.weixin.qq.com/s/eFeb_G1kOuZsSKP4GwuLoQ
source: Doonsec's feed
date: 2026-11-28
fetch_date: 2026-11-29T09:38:59.031728
---

# 中文开发者是粪坑？中外开发者X大战

# 中文开发者是粪坑？中外开发者X大战

原创

网络安全透视镜
网络安全透视镜

网络安全透视镜

![]()

在小说阅读器读本章

去阅读

![]()

在公众号小说中沉浸阅读

事件复盘 2026.11.28

中外开发者大战 · 谁在偷数据

48 小时里，一场从一张 UI 截图开始的骂战，和两个开源 Agent 各自的默认遥测真相

DOODLE

文中结论均已对照 GitHub API 与官方仓库源码逐条核对

开源生态数据隐私

事件复盘

2026.11.23 — 11.26

一边是硅谷网红开发者 Theo Browne 自己的开源项目 T3 Code 被中国开发者扒了源码，另一边是国内刚开源不久的 DeepSeek Harness 也被开发者拆包测出默认上传完整会话日志。

一边是硅谷网红开发者 Theo Browne 自己的开源项目 T3 Code 被中国开发者扒了源码，另一边是国内刚开源不久的 DeepSeek Harness 也被开发者拆包测出默认上传完整会话日志。

要命的是，吵架本身比技术问题还热闹。

从一句 Temu3 Code 开始，到“中文科技推是粪坑”，到“今晚就闭源”，再到几分钟后改口说不闭源——48 小时里，T3 Code 的作者和中文开发者从一件 UI 截图吵到人身攻击，吵完发现代码里埋着的东西比谁嗓门大都要难看。

然后第二天，同样的手法在 DeepSeek Harness 身上又演了一遍，只不过这回挨骂的变成了拆包的中国人。

**其实本质问题：是同一个行业毛病在同一个星期被曝光了两次，吵架只是让它更快传开而已。**

下面我先把架完整复盘一遍——毕竟骂战本身也是这次事件的产物之一——再回到代码。

01

PART

先把架吵完

THE FEUD

T3 Code 是 Theo Browne 团队做的开源多 Agent 编程客户端，挂在 GitHub 上，MIT 协议，仓库名叫 pingdotgg/t3code，现在星标 8.2 万。作者是硅谷网红开发者，YouTube 频道积累了 58.5 万订阅。

事情的开头跟数据没有任何关系。11 月 23 日晚，中文区一位博主发了个帖，吐槽一款中文二改版 T3 Code 的界面很离谱：同屏两个 Ask 输入框、待处理会话上下重复、配色乱糟糟。

作者看到后转发，说外面流传着一款“中国山寨版（Chinese knockoff）”，这绝对不是我们的 App。48 分钟后他又补了一刀，两个词：Temu3 Code。

Temu 是拼多多的海外版，在英文互联网里差不多等于廉价平替。这两个词一出来，中文社区的火就点着了。

ROUND 01MIT 到底能不能改名字01 / 06

![配图](https://mmbiz.qpic.cn/sz_mmbiz_jpg/m3tfzlbEQPoHf3OfrbdTKp9icq9DKtzWhKShZz4zQNKzBvN8pldmbn3W8xMmwS5F6Ggz3Cj2iaCHsZqNFYatfjwqQAM1IDdxJKiabb73lHVH8w/640?wx_fmt=jpeg&from=appmsg)

独立开发者 William 当场反驳，理由很硬：T3 Code 本身就是 MIT 协议开源，README 里明明白白写着 open source、if you don’t like something, fork it；按协议做汉化二改叫 fork，不叫山寨。

作者没降温，一边改仓库文档一边回怼，说对方“不够聪明”，还甩了一句“Funny how it’s ’open source‘ until someone in China actually forks it”。

11 月 24 日中午 12 点，他提交 PR #41898，21 分钟后合并，给仓库补上了 TRADEMARK.md，强调 MIT 只覆盖源码不覆盖商标，fork 必须换品牌名。README 里那句“If you’re not satisfied, fork it”也改成了“Fork it with your own brand”。

这一步在法律上其实站得住。MIT 协议确实不管商标，二改沿用原名也确实容易误导用户——那个二改版当时确实还在自称“官方版”，作者要求改名不算无理取闹。

中文二改版作者配合改了名。改名这一步其实还是作者自己给的建议——他主动提出“’Stardust‘ sounds cool. Just call it that.”，二改作者照做后他还回了一句“Much better thank you!”。19 分钟内仓库就改完了名，README 注明非官方 fork。

发帖吐槽那位博主也公开道歉，实测官方版后承认截图里的问题不存在，说“感谢评论区指正，我截图里用的是第三方 fork，不是 T3Code 官方版”。

**事情到这里本来可以收场。** 后来又多了一件事让中文圈不满——作者在私信里说了句“如果刚才太冲了，抱歉”，但那条公开嘲讽的推文他一直没删。同一天他还说自己当天拉黑了大约 100 个账号。

ROUND 02双标指控02 / 06

争议前一天，Anthropic 给 Claude Code 桌面版加了侧边栏功能，Theo 转发调侃对方借鉴了自己的设计。有人建议他起诉，他回的是：开源就是开源，即使是一家万亿美元级别的大公司拿去使用，也没关系。

一天后，中文开发者做了个二改版，他要的却是立刻改名 + 威胁联系 GitHub 封号。

这才是真正引爆的引信。

![配图](https://mmbiz.qpic.cn/mmbiz_jpg/m3tfzlbEQPoP9LLIaUicngb2cfSjY0Dro1U2d4QIpqENSXIfFPZccNl8bFKjsm4Nvkn0XibuSFxEibrDAtNxUMdiawqjsWR1gHItMpB69VdUT8U/640?wx_fmt=jpeg&from=appmsg)

ROUND 03源码审计对上地域攻击03 / 06

当天下午 17:04，开发者陈大黄发出长帖，把源码、PR、commit 记录逐条摊开。帖子阅读量很快冲过 180 万，还被转到 Reddit r/LocalLLaMA。他随后整理出一个叫 temu3code 的公开记录归档仓库，18 种语言、109 张实证截图、327 条一手链接。

![配图](https://mmbiz.qpic.cn/mmbiz_jpg/m3tfzlbEQPpLWrDGnlhB5CgCpg8nibDgHpXibnNKcvwsy7XfbG0RDibfNBy2ibwianou3D9o3xQ3UbXwkDJMiaspRk3SWLu5wbyUWMyKkmGrf20jA/640?wx_fmt=jpeg&from=appmsg)

图：realchendahuang/temu3code 仓库首页。README 写着「20 cases, 109 screenshots, and 3.5 years of public posts and code from pingdotgg/t3code」，并标注 109 张截图、327 条链接、18 种语言。

一个半小时之后，18:39，作者的回应来了。

他没有回应任何一个技术问题——没提 PostHog，没提 ~/.claude.json，没提任何一个 PR 编号。他发的是：

![配图](https://mmbiz.qpic.cn/mmbiz_jpg/m3tfzlbEQPr2ydB0t4icAV3XkQqn3Oxh4Eg06fOPiaIl1MDMWNIOcWQMDuragCFuNzVatTsVI9jznEBohVtHZ3tsuymkRnbAKGNFCmG724mqo/640?wx_fmt=jpeg&from=appmsg)

原文引用

X / @theo · 11-24

I will say that chinese tech twitter is the biggest fucking cesspit I’ve ever waded into somehow, and if you trust anyone on that side writing slop essays about things you are fucking braindead.

大意是：中文科技推特是他蹚过最脏的一滩水，谁要是信那边写的那些长文，谁就是脑死亡。

后面的回复更冲。18:59 说“他的观众毫无价值，我对此心怀感激”；19:42 说“我不会道歉，我什么都没做错”；中间还把一句“完了，又伤害中国人民的感情了”复制粘贴发了三遍。

这句之后，讨论的性质彻底变了。原本是“中文社区是不是太敏感”，变成了“这项目到底偷不偷数据”。英文开发者顺着源码一查，欧盟用户开始按 GDPR 发起数据披露请求和投诉。

**注意这个顺序：先骂人，后被查。**

有第三方做了他推文的统计：对大厂高管和头部 KOL 的粗口率接近 0%，对普通开发者的敌意率是 8%，到了中文二改争议这个窗口期，人身攻击直接飙到 14.4%。这个峰值数据来自第三方的统计口径，不同来源给出的基线数字略有出入，但峰值一致。

ROUND 04第三方的加入04 / 06

11 月 25 日凌晨两点左右，Obsidian CEO Steph Ango 发帖说，仅靠遥测数据驱动很难做出以作者为中心的软件。

这句本来是泛泛而谈的产品观点，跟 T3 Code 没关系。但作者回了一句“你的软件是闭源的，别掺和这事”。

Ango 随即贴出依赖记录，指出 T3 Code 自己就在用他写的开源图表库 pele，并澄清原帖只是和 Obsidian 用户日常闲聊。作者随后把这条回复删了。

**这轮交锋最说明问题的地方在于双方用的标准不一样**：Ango 讲的是“靠遥测数据做不好作者型软件”，被回的是“你闭源你闭嘴”；陈大黄讲的是“你默认开了遥测还读别人凭据”，收到的回应是“你们那破推特都是粪坑”。

对一个被质疑数据处理方式的项目来说，最难回答的问题恰恰是数据处理方式。而这两轮里，一次都没有人正面回答过。

ROUND 05凌晨那 11 分钟05 / 06

11 月 25 日凌晨 3 点 49 分到 4 点整，Theo 在 X 上连发了四条：

* 3 点 49 分：「这帮人蠢得离谱。我们只收集非常基础的通用使用统计。」
* 3 点 52 分：「教训学到了。我们今晚就把 T3 Code 闭源。你们这些人对开源软件太不负责任了。」
* 3 点 56 分：「其实我们不会真这么干……我不会让一群白痴毁掉 T3 Code。」
* 4 点整：宣布移除所有侵入式遥测。

非常基础的统计 侵入式遥测 11 分钟

我核对过仓库状态：MIT 协议没动，repo 还是公开的，最近一次发版是 11 月 26 日的 v0.1.13，今天（11 月 28 日）还在推新 commit。这条“今晚闭源”从头到尾是个话术。

但它确实起作用了。从这条推文发出来的那一刻起，讨论的重心彻底从“他到底有没有偷数据”变成了“他是不是要毁掉开源”。

4 点 55 分，他又发了长帖《坦诚聊聊遥测》，讲读凭证是为了去重、否则用户数会被夸大到 300 多万，说从未上传过文件和 prompt，说一直允许用环境变量关闭，还公开了自己 95,789 条事件数据（约 100MB，覆盖约 81 天）。

这份数据后来被人用 Codex 逐条看过：确实没有明文凭据、邮箱、IP 地址、对话正文或附件内容。但同一个 T3 Connect 账号的哈希能串起全部 16 个安装，结合毫秒级时间戳、设备型号、模型和工具使用记录，仍然可以重建出长期使用轨迹。

**“一直允许用环境变量关闭”这句话，其实对不上两件事**：维护者那句“We will not make this easier to opt out of”，以及被关掉的四个 PR。

TIMELINE通宵那一夜06 / 06

就在这四条推发出来之后，仓库开始动。我按 GitHub 的合并时间（已换成北京时间）排了一遍：

* 3:57 PR #42380：relay 追踪不再记录调用方 IP 和 User-Agent
* 4:24 PR #42376：Windows 桌面版终于会应用已保存的遥测关闭开关
* 4:46 PR #42299：analytics 不再读取也不再发送 Codex 和 Claude 的账号 ID
* 6:26 PR #42450：relay 投递的 webhook run 不再把 spans 导出到 relay（git.cwd 就在这里）
* 7:10 PR #42465：自定义模型上报为 custom:，不再报原名
* 13:46 PR #42629：支持 DO\_NOT\_TRACK（作者本人合的）
* 13:58 PR #42119：删线程真的删历史（作者本人合的）

**改口说不闭源是 3:56，第一个修复补丁 3:57 落地。中间隔了一分钟。**

那个窗口里的提交记录有 100 多条，从“修复遥测”到“修复 emoji 变体”到“修复中文项目名首字母”混在一起，密度高得吓人。GDPR 投诉进来之后，团队确实连夜堵漏了。

当晚他还发了一篇长澄清，说从未上传用户文件、提示词或代码，读本地配置只是为了避免多设备把用户数虚增到 300 万以上。为了自证清白，他公开了自己过去 81 天的个人遥测记录，95,789 条，超过 100MB。

这个动作后来被网友挑出漏洞：压缩包里的原始文件名是 events.clean.jsonl，修改时间正好在发帖前 20 分钟；而且导出自己的一份静态日志，并不能证明服务器为其他人存了什么。

25 日中午，他再次表示坚持原话、不予道歉，并称自己正面临每小时超过 900 条帖子的骚扰。

02

PART

源码里翻出来的东西

THE EVIDENCE

我按仓库行号一条条核过，下面这些都是原件。

FINDING 01官网写着没遥测，代码里早就默认开了01 / 03

2026 年 3 月 6 日，PR #174 合并进主干，标题是 Add anonymous PostHog telemetry for provider lifecycle events，作者是维护者 juliusmarminge。这个 PR 上线了默认开启的 PostHog 遥测。

![配图](https://mmbiz.qpic.cn/mmbiz_jpg/m3tfzlbEQPoKialxZSEkmXOFIj1xPk466cbPNO08oiaLV4DPh5ibicdTGzb2z3vLs7Vhic1MTUficUB4ew8S3C9Tywejib1bhqos5uaPT9bO6S6WdY/640?wx_fmt=jpeg&from=appmsg)

而官网首页那会儿一直挂着 No telemetry / Unless you opt in. Full stop.，整整三个多月。

直到 6 月 18 日，一次首页改版的 commit 3bdaa6e1 把这两行悄悄删掉，既没公告也没提示，正式的遥测说明文档 docs/user/telemetry.md 直到 9 月 4 日才补上。

![配图](https://mmbiz.qpic.cn/sz_mmbiz_jpg/m3tfzlbEQPp8NMBEndKZNvLia8RBicS93jzQ2SDE71z9FSSlaWiaEZapTz5XTrDPDAaxQWvOVfG86MibjmU6ZajZbiazM1Ao4VUKBb6Mqc3GoCec/640?wx_fmt=jpeg&from=appmsg)

更扎眼的是社区要求加开关被拒的过程。Issue #1397 是 3 月 25 日开的，标题就叫「[Feature]: Telemetry opt-out functionality」，最后被标记为 Closed as not planned。

6 月 23 日，维护者 juliusmarminge 在底下回了一段原话：

原文引用

Issue #1397 · juliusmarminge

We only collect data so we know what platforms people are using and how many users we have. There is no personal data, agent runs etc captured. **We will not make this easier to opt out of, it is crucial for us to know how many users we have.**

![配图](https://mmbiz.qpic.cn/sz_mmbiz_jpg/m3tfzlbEQPr6NF4iclLBiaux9nsTNOaTvnYrtmiccOQOjZNJv1z8sa1jfX19GibpyAuOuCjSkTUgLwa0NJGOMKEpTiaprqicica7VCrGVu8d0ejqs4/640?wx_fmt=jpeg&from=appmsg)

图：Issue #1397，被标记为 not planned。维护者原话「We will not make this easier to opt out of」。

我们只想知道有多少用户 —— 这句话本身就说明了遥测的用途。

9 月到 11 月，社区先后提了 4 个加关闭开关的 PR：#13458、#16763、#21248、#27077，我逐个查了合并状态，全是 closed 未合并。其中 #27077 连测试和自动化审批都过了，11 月 17 日被一句“项目不想接手”直接关掉。

这个 PR 本身很有代表性：21 个 commit、39 个文件改动、+1099 / -215 行，95 条讨论，自动检查全绿，作者把设置项、CLI 命令、文档、桌面端行为一次性补齐了。

![配图](https://mmbiz.qpic.cn/sz_mmbiz_jpg/m3tfzlbEQPqhyxEwnmzLYF7ia1lsRaUEibnOoNjQN25E81xbpDjuVYQrXKsBhESKVKzqib1YD20OS9WgeL66eCIMVsico5Lb2Jao22aNPLK14Rs/640?wx_fmt=jpeg&from=appmsg)

图：社区提交的 PR #27077「turn telemetry off in Settings or with t3 telemetry」，21 commits、39 files changed、+1099/-215，95 条讨论，最终状态 Closed。PR 描述里还写明关闭它的理由之一是「the app still has no in-app way to turn telemetry off」。

也就是说，**一个连“把开关做出来”都还没被合并的 PR，被以“维护者不想接”的理由关掉了...