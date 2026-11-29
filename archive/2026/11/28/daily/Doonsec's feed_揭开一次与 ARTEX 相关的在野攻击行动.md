---
title: 揭开一次与 ARTEX 相关的在野攻击行动
url: https://mp.weixin.qq.com/s/5_VentMulFxbOcdpesQuYA
source: Doonsec's feed
date: 2026-11-28
fetch_date: 2026-11-29T09:38:09.923034
---

# 揭开一次与 ARTEX 相关的在野攻击行动

# 揭开一次与 ARTEX 相关的在野攻击行动

原创

Ryan Dewhurst
Ryan Dewhurst

网络与信息安全参考

![]()

在小说阅读器读本章

去阅读

![]()

在公众号小说中沉浸阅读

![](https://mmbiz.qpic.cn/mmbiz_jpg/Oy7lbA08GzZrqGPosibnNV1ClGdExVBSyFc197wdGoyKaO4Vcx6Ec6IMKOibNKw8gwOkMZ4MQS555QgkNCkqibCWSY3o9Sk4rn8ZE4FB3Amu7I/640?wx_fmt=jpeg&from=appmsg)

— 题图：Adrien Olichon / Unsplash

THREAT INTELLIGENCE / 2026.11.27

### 揭开一次与 ARTEX 相关的在野攻击行动

454 次请求、四小时、从路径穿越到 root：MONAI Label 漏洞的在野利用全记录

OBSERVED IN THE WILD

它不是无差别扫站，而是读日志、改载荷、再打一次——四小时后，蜜罐里多了一个 root。

—— Previdian 威胁情报 · Ryan Dewhurst

PREVIDIAN THREAT INTELLIGENCE

2026 年 11 月 27 日

观察期

2026 年 11 月 26–27 日

威胁类型

智能体化攻击框架（AOFs）

框架

疑似 ARTEX

主要漏洞

CVE-2026-133968

归因置信度

中等

利用置信度

已确认

观测影响

蜜罐容器内 root 级代码执行

本文看点

01

一次确认成功的 root 级利用

02

暂存服务器裸奔，40 个文件全被看光

03

ARTEX 关联：中等置信度

01

EXECUTIVE SUMMARY

### 执行摘要

2026 年 11 月 26 日，Previdian 观测到一次与 ARTEX 相关联的攻击行动，成功利用了开源医学影像标注平台 MONAI Label 中的一个严重漏洞。

在近四个小时里，我们部署在德国的蜜罐从单一源 IP 地址捕获了 **454 次 HTTP 请求**，其中包含 **57 条**与 CVE-2026-133968 相关的已编目利用观测。

攻击者针对应用报错与环境限制反复调整手法，最终在蜜罐容器内实现了root 级 Python 代码执行。

在对捕获载荷所引用的攻击者基础设施进行自动化分析的过程中，Previdian 发现了一个公开暴露的目录，其中包含暂存服务器 root 用户主目录下约 **31 MB** 的文件。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/Oy7lbA08GzaZ6bHLJZFAmgicU2fNHWcf8RtyAYd55S7NicQXU8BEpI1c2YLcC5XjkZnDvWY6vqCJd5eqSb1H9bgFwgl4RkiaPGyyuroZkgAMiaM/640?wx_fmt=png&from=appmsg)

— 暂存服务器根用户主目录的公开目录列表：利用脚本、回连日志、密钥与工具一览无余

恢复的文件中包含自研利用脚本、回连日志、一把疑似与某高校服务器相关的未加密 SSH 私钥，以及用于网络侦察与横向移动的工具。

进一步分析还揭示出另一起独立行动，目标是七台互联网暴露的 FreeSWITCH 服务器。

本次调查从两个视角还原了这次攻击活动：Previdian 蜜罐网络捕获的攻击流量，以及从关联攻击者基础设施中恢复的行动痕迹。

02

KEY FINDINGS

### 关键情报发现

| 发现 | 评估 |
| --- | --- |
| 捕获的 HTTP 请求数 | 454 |
| 已编目的利用观测 | 57 |
| 包含 ARTEX 的请求体 | 47 |
| 攻击源 IP 地址 | 1 |
| 主要漏洞 | CVE-2026-133968 |
| 成功利用 | 已确认 |
| 执行权限 | 容器内 root |
| 反弹 shell | 已尝试，未确认 |
| 容器逃逸 | 未观察到 |
| 恢复的基础设施文件 | 40 |
| 恢复的数据量 | 约 31 MB |
| 其他攻击目标 | 七台 FreeSWITCH 服务器 |
| ARTEX 参与情况 | 中等置信度 |
| 威胁行为体身份 | 未知 |

03

METHODOLOGY

### 情报采集与方法

本次调查综合了两类主要证据来源：

.

Previdian 位于德国的 MONAI Label 蜜罐捕获的完整 HTTP 请求与响应遥测数据。

.

从观测到的攻击载荷所引用的、公开暴露的基础设施上采集的文件。

恢复的文件均通过静态分析进行检查。11 月 27 日采集的两份独立研究快照，包含完全相同的文件、大小、修改时间戳与 SHA-256 哈希值。

恢复的工具均未被执行，恢复的凭据也未被用于访问任何第三方系统。

在整份报告中，我们对四类信息加以区分：观察到的利用尝试、已确认的执行、恢复的痕迹，以及分析推断。

文中所有时间均为**UTC**。

04

OBSERVED ACTIVITY

### 观察到的利用活动

攻击者基础设施

**源 IP：** 193[.]32[.]148[.]31

**反向 DNS：** s6774[.]vps[.]hosting

**托管位置：** 日本东京

**托管服务商：** xTom Japan

**ASN：** AS3258

在已审阅的遥测数据中，该源 IP 仅出现在 2026 年 11 月 26 日，且只针对我们在德国的 MONAI Label 蜜罐。

相关活动集中在两个明显的爆发时段。

| 时段（UTC） | HTTP 请求数 |
| --- | --- |
| 16:00 | 2 |
| 17:00 | 392 |
| 18:00 | 0 |
| 19:00 | 0 |
| 20:00 | 60 |
| **合计** | **454** |

这些请求在 HTTP User-Agent、请求体、文件名以及 multipart 表单数据分隔符中，反复出现 ARTEX 标识。

其中一个被捕获的 User-Agent 明确指向被利用的漏洞：

...user-agent

ARTEX-CVE2026-133968

其他请求则使用了常规的 curl 与 Linux 浏览器 User-Agent。

这些请求的规模、持续性与应用特定性，使其区别于传统的无差别漏洞扫描。

目标漏洞

CVE-2026-133968 是一个严重的路径穿越漏洞，影响 0.8.6 之前版本的 MONAI Label。

![](https://mmbiz.qpic.cn/mmbiz_png/Oy7lbA08GzYXJ5V2ibXI919OiblVRtyENiatESzrgklY6qveT8JyqoQDMd2pKzT94P3nMo53vBicIWRbnAvJnmP0kficPcFiaC3tibcT4sLh9M04jU/640?wx_fmt=png&from=appmsg)

— MONAI Label：开源医学影像标注平台，0.8.6 之前的版本受该漏洞影响

该漏洞允许通过应用的数据存储（datastore）镜像上传功能实现任意文件写入，并可能导致远程代码执行。

| 属性 | 详情 |
| --- | --- |
| 产品 | MONAI Label |
| CVE | CVE-2026-133968 |
| CVSS | 9.8 严重 |
| 是否需要认证 | 否 |
| 漏洞类型 | 路径穿越 |
| 潜在影响 | 远程代码执行 |
| 修复版本 | 0.8.6 |
| 加入 CISA KEV | 2026 年 11 月 23 日 |

Previdian 观测到的活动，发生在该漏洞被加入 CISA KEV 目录**三天之后**。

而早在 CISA KEV 之前两周，Previdian KEV 就已依据可信第三方来源——日本漏洞通报（Japan Vulnerability Notes，JVN）——将该漏洞列为已遭利用。

应用侦察与利用

攻击者反复与 MONAI Label 的 API 交互，获取应用信息、API 文档、数据存储内容与应用日志。

| 应用接口 | 请求数 |
| --- | --- |
| 应用日志 | 163 |
| 训练 API | 108 |
| 镜像上传 | 59 |
| 应用信息 | 28 |
| OpenAPI 文档 | 8 |
| 数据存储 | 8 |

攻击者还访问了本地系统文件与应用源代码。

其利用尝试的核心，是通过存在漏洞的数据存储功能，把恶意 Python 文件引入应用环境。

59 次上传请求中有 51 次返回 HTTP 200。然而这些响应只能证明应用接受了上传，并不能证明上传的代码随后被执行。

要确认这一点，我们必须查看应用日志。

确认的 root 级代码执行

约 17:45（UTC），一条应用日志响应中出现了如下执行标记：

...log

RuntimeError: ARTEX207NF uid=0 gid=0 euid=0 host=[REDACTED]

日志中还包含一条从 /etc/shadow 读取的 root 账户条目，我们未将其公开。

Python 解释器的 traceback 证明，攻击者提供的代码确实在应用环境内被处理执行。

这证实了对 CVE-2026-133968 的成功利用，攻击者在蜜罐内以 root 身份执行了 Python 代码。

与我们上一份 ARTEX 威胁情报报告中讨论的模拟命令回显不同，这里的证据反映的是**真实代码执行**。

一次迭代式利用会话

并非每一次利用尝试都成功。

应用日志记录了反复出现的 worker 失败与进程资源错误。尝试执行外部命令、建立反弹 shell的操作，也未能得到确认结果。

尽管障碍重重，攻击者仍持续与应用交互、修改载荷，并反复拉取应用日志。

454 次 HTTP 请求中有 163 次是在拉取日志，约占观测流量的**36%**。

日志似乎为这次攻击行动提供了反馈回路，使先前尝试的结果能够影响后续动作。

后续请求中出现了检查执行环境、评估资源限制，以及删除先前上传文件的尝试。

我们无法确定这些决策是由 AI 智能体自主做出、由人类操作者做出，还是两者结合的结果。但这种行为，与迭代式、反馈驱动的利用过程相吻合。

HTTP 响应分析

| HTTP 状态 | 数量 |
| --- | --- |
| 200 OK | 321 |
| 429 请求过多（Too Many Requests） | 78 |
| 404 未找到（Not Found） | 44 |
| 500 服务器内部错误（Internal Server Error） | 7 |
| 405 方法不允许（Method Not Allowed） | 2 |
| 422 无法处理的实体（Unprocessable Entity） | 2 |
| **合计** | **454** |

05

FOLLOWING THE ATTACKER

### 追踪攻击者

攻击者多个被捕获的载荷都引用了同一个外部 IP 地址（因相关设施在本文撰写时仍在线，已做混淆处理）：

...ipv4

107[.]xxx[.]xxx[.]xxx

该地址被用作预定的回连与反弹 shell 目标。但它并非针对我们蜜罐发起 HTTP 请求的源地址。

Previdian 在关联基础设施上发现了一个公开暴露的目录。

该服务暴露的并非一个仅存放攻击载荷的隔离目录，而是**服务器 root 用户的主目录**。

11 月 27 日进行的进一步采集与静态分析，共恢复**40 个文件**，合计约 31 MB。

恢复的材料包括：

.

自研利用脚本与测试结果。

.

回连监听器与相关日志。

.

一个包含 ARTEX 标识的 Python 命令 shell。

.

SSH 私钥。

.

网络扫描与隧道工具。

.

系统配置与运维文件。

.

软件开发与发布产物。

攻击工具与普通软件开发文件的并存，说明这套基础设施的用途不止于攻击暂存。

这些恢复的文件，使我们得以审视 MONAI Label 蜜罐并未直接观测到的其他攻击活动。

语言与基础设施痕迹

对恢复文件的分析，揭示出简体中文与俄语两种语言痕迹、以及两套基础设施痕迹的有趣组合。

服务器的 Bash 历史记录和多个 Python 利用脚本中出现了**简体中文注释**。暂存环境中还包含在中国攻击性安全社区中流行的工具，例如 **fscan** 与 **gogo**。

![](https://mmbiz.qpic.cn/mmbiz_png/Oy7lbA08GzYvWcLQUCP7iaA1RNkoXXrSg0OEDIFRXfPPQgK685ibOqWVoTeof2ylFmOc7FhkS0LEiaI1ZX4ibS04OJPc1LgILZaP6dicMSgP2pOo/640?wx_fmt=png&from=appmsg)

— 恢复的 bash\_history 片段：可见简体中文注释与 komari 探针的清理命令（敏感字段已打码）

但服务器上同时存在俄语界面的软件、配置预设，以及引用俄罗斯主机服务商 **RUVDS** 相关基础设施的 SSH 密钥注释。两个关联域名的注册，注册人国家为哈萨克斯坦。

| 指标 | 观察结果 |
| --- | --- |
| Bash 历史记录 | 简体中文注释 |
| 利用脚本 | 简体中文注释 |
| 攻击工具 | fscan 与 gogo |
| 软件界面 | 俄语 |
| SSH 密钥注释 | 指向 RUVDS 基础设施 |
| 域名注册 | 注册人国家为哈萨克斯坦 |
| 观测到的攻击来源 | 位于东京的 VPS |

中文攻击痕迹与俄语软件、基础设施引用的组合值得注意，但这并**不能**确定操作者的国籍或地理位置。

在智能体化攻击框架的语境下，语言归因尤为困难。生成脚本中的注释，反映的可能是 AI 智能体或其指令所使用的语言，而不是人类操作者的语言。

因此，我们不基于现有证据做出任何地理或国家层面的归因。

06

ADDITIONAL OPERATIONS

### 其他攻击行动

FreeSWITCH 利用行动

对恢复文件的分析显示，11 月 26 日还有一组独立实验，针对七台互联网暴露的 FreeSWITCH 服务器。

这些脚本尝试通过 SIP 消息实现命令执行，同时包含认证测试与**带外执行校验**。

其针对的漏洞应为 CVE-2026-116779——一个涉及入站 SIP 消息处理的 FreeSWITCH 严重漏洞。

CVE-2026-116779 于 2026 年 11 月 9 日被加入 CISA KEV 目录。

然而，对恢复脚本的分析表明，所尝试的利用技术并未正确实现对已公开漏洞的利用。

疑似的高校访问权限

在恢复的文件中，有一把未加密的 SSH 私钥，疑似与某高校服务器上一个和 MONAI Label 相关的账户对应。

这把密钥出现在暂存目录的同一天，Previdian 正观测到自家 MONAI Label 蜜罐被成功利用。

我们**未尝试**使用该密钥进行认证。

在完成负责任披露之前，该高校的身份、账户信息与密钥材料均不予公开。

后利用工具

恢复的基础设施中还包含多个网络侦察与隧道工具。

| 工具 | 能力 |
| --- | --- |
| Chisel | 网络隧道 |
| fscan | 内网发现与安全扫描 |
| gogo | 网络扫描与漏洞评估 |
| 自研 Python shell | 远程命令执行 |

这个 Python shell 名为 artex\_shell.py，其中含有标识符 ARTEXSHELL\_OK。

这些文件证明暂存环境中具备相应能力，但它们的存在并不能证明已被成功部署到其他系统上。

07

RECONSTRUCTION

### 复盘攻击活动

将 Previdian 的蜜罐遥测与恢复的基础设施痕迹结合，可以还原出如下时间线。

| 大致时间（UTC） | 活动 |
| --- | --- |
| 17:00 | Previdian 首次观测到 MONAI Label 活动 |
| 17:10–17:20 | FreeSWITCH 利用实验 |
| 17:25–17:30 | 引用回连基础设施的 MONAI Label 载荷 |
| 17:40 | 与高校相关的 SSH 私钥出现在暂存服务器 |
| 17:45–17:50 | 蜜罐内确认 root 级 Python 执行 |
| 17:45–17:50 | 以 ARTEX 命名的 Python shell 就位 |
| 20:40 | 更多 MONAI Label 利用活动 |
| 20:40 | Previdian 发现暴露的暂存基础设施 |
| 20:50 | 更多网络侦察与隧道工具就位 |
| 11 月 27 日 | 采集并分析独立证据快照 |

08

ARTEX CONNECTION

### 评估与 ARTEX 的关联

Previdian 一直在其全球蜜罐网络中，监控与 ARTEX 及其他智能体化攻击框架（Agentic Offensive Frameworks，AOFs）相关的活动。

我们 11 月的 ARTEX 威胁情报报告记录了与 ARTEX 相关的侦察与利用尝试，目标应用包括 Oracle WebLogic、Langflow 和 Flowise。

本次调查以**已确认的代码执行**与关联基础设施痕迹，对这一研究做了延伸。

在观测到的 MONAI Label 活动与恢复的暂存文件中，ARTEX 标识贯穿始终。

| 证据来源 | 指标 |
| --- | --- |
| HTTP User-Agent | ARTEX-CVE2026-133968 |
| 请求体 | 47 个包含 ARTEX |
| multipart 分隔符 | artex 前缀 |
| 回连标识符 | ARTEX\_OOB\_207\_CB |
| 应用执行日志 | ARTEX207NF |
| 恢复的 Python shell | artex\_shell.py |
| 恢复的 shell 标识符 | ARTEXSHELL\_OK |

这些标识在直接观测到的攻击流量、应用执行日志以及恢复的基础设施中保持一致，增强了我们对 ARTEX 参与其中的判断。

但这些标识始终由攻击者控制，我们也尚未恢复该框架的运行历史、智能体提示词或内部决策记录。

我们以**中等置信度**判断 ARTEX 参与了此次行动。

09

RELATED RESEARCH

### 相关研究...