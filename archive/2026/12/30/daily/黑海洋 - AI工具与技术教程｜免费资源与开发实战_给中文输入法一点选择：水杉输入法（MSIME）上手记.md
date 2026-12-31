---
title: 给中文输入法一点选择：水杉输入法（MSIME）上手记
url: https://blog.upx8.com/MSIME
source: 黑海洋 - AI工具与技术教程｜免费资源与开发实战
date: 2026-12-30
fetch_date: 2026-12-31T08:48:36.780915
---

# 给中文输入法一点选择：水杉输入法（MSIME）上手记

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
给中文输入法一点选择：水杉输入法（MSIME）上手记

# 给中文输入法一点选择：水杉输入法（MSIME）上手记

[资源](https://blog.upx8.com/Free)
12-30
·
约 7 分钟
·
黑海洋
·

3,746

![给中文输入法一点选择：水杉输入法（MSIME）上手记](https://i0.wp.com/cdn.skyimg.net/up/2026/12/30/ceb684d65679cc4c44ee9c76afc226a7.webp)

输入法是装机之后最容易被忽略、又最贴身的一层软件。你写的每一句话、每一个密码、每一次搜索，都要先经过它的候选窗。偏偏这个位置上，主流产品长期是闭源、带云、带广告、带内容推荐的。想找一个"只管打字"的输入法，选择一直少得可怜。

最近把水杉输入法（MSIME）装到主力机上跑了一段时间，觉得值得写一笔。

## 先澄清名字

MSIME 不是 Microsoft IME。它是 **Metasequoia IME** 的缩写，水杉，一个完全独立的开源项目，跟微软没有任何关系。容易混淆是因为双拼方案里有一套叫「微软双拼」，那只是键位布局的名字。

项目主页是 [msime.app](https://blog.upx8.com/go/aHR0cHM6Ly9tc2ltZS5hcHAv.a04976978e)，代码在 `github.com/metasequoiaime`，GPL-3.0-only。截至 2026 年 12 月 30 日，14 个仓库、6,636 个 Star（近 30 天涨了 529）、12 名核心贡献者，累计下载 240,841。提交跨度 1,156 天——不是那种发一版就停更的兴趣项目。

## 它最不一样的地方

**候选词旁边直接出译文。** 打 `yusuan`，候选「预算」旁边标着 `budget`；打 `zhoumo`，「周末」旁边是 `weekend`。释义优先查本机词典，不联网；电脑上按 `Ctrl+Enter`，直接把高亮候选的英文上屏。这个设计初看像学英语的小功能，用起来才发现它把"中英切换"这件事从一次模式切换压成了零成本——写技术文档、回英文消息、查一个词怎么译，手不用离开键盘。

**整句联想是本地模型在跑。** 4.5 MB 起的神经语言模型看着前文，在整句候选里挑更通顺的读法，词格、Google 解码器、神经效果档、神经速度档四个来源可以分别开关，模型和代码都开源。词库支持全拼、五笔 86/98、小鹤/自然码/首道/微软/智能 ABC 五套双拼加自定义，还有六套辅助码，可以按偏旁快速筛同音字。日语、韩文、粤拼、注音、越南文、藏文也在同一套引擎里。

**六平台共用一套 Rust 引擎。** Windows 10/11、Win7、macOS、Linux、Android、iOS、HarmonyOS，再加一个编译成 WebAssembly 的网页版，核心输入算法是同一份代码，词库和候选排序一致。引擎还单独以 MPL-2.0 发布：

```
cargo add msime-engine
```

就能嵌进别的输入法，闭源商用也允许；也提供 C FFI 预编译库。网页版 `@msime/web-engine` 则是 GPL-3.0-only，首次加载 16 MB 左右，之后全离线运行。

## Windows 上有个坑，先说清楚

官网下载页的 Windows 有两条线，名字容易看错：

* **正式版 v0.16.2**，来自独立的 `msime-windows` 仓库，纯 TSF 架构，进程内 TSF DLL + 进程外 Server 加 Watchdog 兜底，候选窗用 Direct2D 自绘。日常用选这个。
* **新版预览 v0.9.0**，Rust 重写的 Windows 版，目的是把 Windows 并进六平台共享引擎。它在把功能补齐，但属于测试性质：安装包没有受信任代码签名，软件内「立即安装」流程还没完整走过一次真实发布。

两者数据目录独立，可以同时装，互不覆盖词库和学习记录。要迁移得手动导出导入。我装的是正式版。

正式版这两个月的迭代密度很高：11 月 17 日 v0.14.1、12 月 3 日 v0.15.0、12 月 23 日 v0.16.0、12 月 26 日 v0.16.1、12 月 27 日 v0.16.2，连着五版主要在修丢字、串字、切文档崩溃和内存泄漏。v0.16.2 里一个很实在的优化是不打字时后台不再被定时叫醒，连着 5 个应用时后台每秒「其他 I/O」从约 300 次降到约 2 次。目前官方承认的残留问题只剩一个：按空格后马上点去别处再飞快打字，浏览器里偶尔丢首字母。

## 关于隐私，我更看重"能核对"

换掉搜狗的直接原因是它的《个人信息保护政策》写得清清楚楚：云输入及联想会上传"您输入的部分文本信息及当前应用名称"，语音与文本优化上传语音和文字，个性化推送会基于使用记录、点击记录、IP 以及文本信息做分析，用来推荐"可能感兴趣的服务（可能包括第三方服务以及促销、推广活动）"。政策里"处理完成后不会在服务器存储"是单方承诺，代码闭源，没法验证。

水杉的做法不是喊"绝对不联网"，而是把每条数据通道摊开写成清单：哪个功能发什么、默认开还是关、发给哪家、在哪关，都在隐私政策里逐条列明。Windows 正式版的云候选默认开启（把正在组的拼写发给 Google input-tools），安装向导里可以取消；其余平台默认关闭。匿名统计在 Windows 正式版不发送，其他平台默认开启且可关。AI 联想和在线翻译都要自己填凭据或主动选服务才工作。源码公开，这些说法是可以对着代码查的。

我自己的选择反而**把联网功能全开了**：云候选、Google 整句解码、智谱 AI 联想、哔哩哔哩的免费候选翻译，加本地神经模型一起跑。体验确实比纯本地档强一截，AI 候选放在首页末尾不抢首选，翻译不用自己配 Key。密钥在配置里是 DPAPI 加密存放的，跟当前 Windows 账户绑定。这个组合按我自己的使用习惯很顺手，也正好说明它的边界是"你自己决定"——想全开就全开，想彻底离线就把几个开关关掉再加一条出站防火墙规则，都是同一份配置里的事。

顺带一提，它带了个 `msime-mcp.exe`，能在设置页注册给 Claude Desktop、Cursor 这类客户端，命令行也能直接跑：

```
msime-mcp.exe expand nihao --json
```

对一个写工具的人来说，输入法本身能被 AI 助手调用，有点意思。

## 它还不够完美

别把它吹成无脑替换。第三方开源输入法横评给它 7/10，扣分点集中在低配机上卡顿导致丢字、丢焦点甚至崩溃，设置项繁杂、调频不够灵活、词库不支持无读音词条。这些和上面官方自己修了一整月的稳定性问题是同一件事：还在快速迭代，边缘场景难免有毛刺。

移动端也别急着当主力：Android 版 v0.11.0 仍是未上架商店的测试版，iOS 走 TestFlight，HarmonyOS 在 AppTest。词库生态比不上搜狗、百度积累了十几年的云端词库，专业领域词汇得自己导入或补。需要开箱即用的语音输入、完全不想折腾 API 配置的人，它会让你不耐烦。

## 值不值得装

我的判断很简单：如果你在意输入数据去了哪里，又不想退回小狼毫那种改配置文件才能过日子的门槛，水杉是目前平衡得最好的一个——开源可审计、GUI 设置完整、输入质量在线、跨平台引擎统一，代价是接受它仍在快速迭代、偶尔需要重开应用或手动导一次词库。

把它装成备用输入法跑一周，常驻的浏览器、IDE、即时通讯都试一遍，没碰到上屏异常再设为默认。对每天打字几千上万字的人来说，换输入法是件小事，但换个自己说了算的候选窗，挺值。

---

项目主页：https://msime.app/ · 源码：https://github.com/metasequoiaime

收藏

分享

报告错误

分享这篇文章

微信扫一扫

在手机上继续阅读

复制

扫码后直接打开这一页

[开源输入法](https://blog.upx8.com/tag/%E5%BC%80%E6%BA%90%E8%BE%93%E5%85%A5%E6%B3%95/)
[MSIME](https://blog.upx8.com/tag/MSIME/)
[水杉输入法](https://blog.upx8.com/tag/%E6%B0%B4%E6%9D%89%E8%BE%93%E5%85%A5%E6%B3%95/)
[双拼方案](https://blog.upx8.com/tag/%E5%8F%8C%E6%8B%BC%E6%96%B9%E6%A1%88/)
[神经语言模型](https://blog.upx8.com/tag/%E7%A5%9E%E7%BB%8F%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B/)

[上一篇
REA：把 Hopper、Ghidra、IDA 接给 AI 智能体的开源逆向工具](https://blog.upx8.com/REA-Hopper-Ghidra-IDA-AI)
[下一篇
Lorca：把一队 AI 助手养在自己电脑上，还能拉群让它们分工](https://blog.upx8.com/Lorca-AI)

## 相关文档

* [永久免费大模型 API 实测：智谱、魔搭、硅基流动的免费额度、限流机制与可用性评估
  12-31](https://blog.upx8.com/API)
* [TongStock：用确定性引擎复核 AI 投资规律的本地 A 股决策工具
  12-30](https://blog.upx8.com/TongStock-AI-A)
* [EasyLPAC：管理可插拔 eUICC 上 eSIM 的图形化 LPA
  12-30](https://blog.upx8.com/EasyLPAC-eUICC-eSIM-LPA)
* [OpenBee：把 Claude Code、Codex 变成一支 7×24 的班子，在飞书里给 Bee 派活
  12-30](https://blog.upx8.com/OpenBee-Claude-Code-Codex-7-24-Bee)

## 评论与补充0

有问题或想补充的，写在下面 · 选中正文文字再点「报告错误」会自动引用

还没有评论。有疑问、补充，或者发现错字，都可以写在下面。

回复
取消

请勿填写此栏

就事论事，别发广告 · 正常评论
发表评论

本文目录

* [先澄清名字](#%E5%85%88%E6%BE%84%E6%B8%85%E5%90%8D%E5%AD%97)
* [它最不一样的地方](#%E5%AE%83%E6%9C%80%E4%B8%8D%E4%B8%80%E6%A0%B7%E7%9A%84%E5%9C%B0%E6%96%B9)
* [Windows 上有个坑，先说清楚](#windows-%E4%B8%8A%E6%9C%89%E4%B8%AA%E5%9D%91%EF%BC%8C%E5%85%88%E8%AF%B4%E6%B8%85%E6%A5%9A)
* [关于隐私，我更看重"能核对"](#%E5%85%B3%E4%BA%8E%E9%9A%90%E7%A7%81%EF%BC%8C%E6%88%91%E6%9B%B4%E7%9C%8B%E9%87%8D%22%E8%83%BD%E6%A0%B8%E5%AF%B9%22)
* [它还不够完美](#%E5%AE%83%E8%BF%98%E4%B8%8D%E5%A4%9F%E5%AE%8C%E7%BE%8E)
* [值不值得装](#%E5%80%BC%E4%B8%8D%E5%80%BC%E5%BE%97%E8%A3%85)

[![黑海洋](https://blog.upx8.com/logo.webp)
**黑海洋**
WIKI](https://blog.upx8.com/)

黑海洋专注 AI 智能体、程序开发、开源工具与免费资源分享，提供保姆级部署教程、源码下载、云服务器运维与安全资讯。

分类

[资源](https://blog.upx8.com/Free)
[安全](https://blog.upx8.com/os_security)
[开发](https://blog.upx8.com/code)
[资讯](https://blog.upx8.com/news)

常用

[全部文档](https://blog.upx8.com/all.html)
[RSS 订阅](https://blog.upx8.com/feed/)
[RSS 评论](https://blog.upx8.com/feed/comments/)
[Sitemap](/sitemap.xml)

关于

[关于本站](/about.html)
[友情链接](https://blog.upx8.com/links.html)
[我的收藏](https://blog.upx8.com/library.html)

Copyright © 2026 黑海洋

[浙ICP备2021040518号-1](https://beian.miit.gov.cn)

站点正常

[首页](https://blog.upx8.com/)

分类

搜索
[收藏](https://blog.upx8.com/library.html)

**全部分类**

[资源
2039](https://blog.upx8.com/Free)
[安全
377](https://blog.upx8.com/os_security)
[开发
536](https://blog.upx8.com/code)
[资讯
1894](https://blog.upx8.com/news)
[全部文档](https://blog.upx8.com/all.html)