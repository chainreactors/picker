---
title: AI安全专题周报（20261218）
url: https://blog.netlab.360.com/aian-quan-zhuan-ti-zhou-bao-20261218/
source: 360 Netlab Blog - Network Security Research Lab at 360
date: 2026-12-18
fetch_date: 2026-12-19T07:11:02.530675
---

# AI安全专题周报（20261218）

[![360 Netlab Blog - Network Security Research Lab at 360](https://blog.netlab.360.com/content/images/2019/02/netlab-brand-5.png)](https://blog.netlab.360.com)

* [Botnet](https://blog.netlab.360.com/tag/botnet/)
* [DNSMon](https://blog.netlab.360.com/tag/dnsmon/)
* [DDoS](https://blog.netlab.360.com/tag/ddos/)
* [PassiveDNS](https://blog.netlab.360.com/tag/pdns/)
* [Mirai](https://blog.netlab.360.com/tag/mirai/)
* [DTA](https://blog.netlab.360.com/tag/dta/)

# AI安全专题周报（20261218）

* [![NOTOn1y](/content/images/size/w100/2026/08/2f35bd757c0c0fcb537ee47e8fa31171.jpg)](/author/on1y/)

#### [NOTOn1y](/author/on1y/)

18 Dec 2026
• 阅读时间 13 分钟

[分享](#/share)

**报告编号：**TIC-202612-AI03

**报告日期：**2026年12月12日—12月18日

## **一、报告概览**

本期关注6项AI安全事件与研究。代码仓库中的项目配置、工业软件的日常更新和开源模型文件，都可能让受信任的工具在用户不知情时执行额外操作。对企业而言，排查的第一步是确认哪些文件发生了变化、哪些进程实际运行过，以及这些进程能够接触哪些数据。

**报告重点内容涵盖：**

**开发环境安全**：AI Hulud同时篡改开发工具配置与GitHub Actions工作流。

**模型文件安全**：卡巴斯基在Hugging Face发现加载时执行恶意脚本的模型样本。

**智能体辅助攻击**：SerDia 更新通道反复投递窃密脚本，Oktos 出现在支付网关与网站入侵活动中。

**身份与内容安全**：仿冒 AI 产品邀请通过日历延续传播，Gemini 测试揭示不同输入方式下的防护差异。

## **二、本周重点安全事件**

### **（一）SerDia 更新通道被用于投递窃密程序**

**事件名称：**微软在工业诊断软件供应链事件中发现智能体辅助攻击迹象

**发布日期：**2026-12-14

**发布机构：**Microsoft Threat Intelligence

**威胁概述：**

微软调查发现，数百家机构的终端通过 DEUTZ 发动机诊断软件 SerDia 的更新程序收到了窃密组件。更新程序原本就有写入文件和启动进程的权限，入侵者借此反复投递采集脚本。不同版本的脚本逐渐把采集范围扩展到浏览器数据、凭据文件和诊断配置。合法更新服务与恶意请求使用同一域名，单凭域名难以区分两类活动。

不到两小时内，微软观察到脚本经过七次修订和重新投递。结合文件命名与任务分工，研究人员判断攻击者可能使用了智能体攻击框架，但现有证据不足以将其明确归因于 ARTEX。企业应核对更新程序启动的子进程、落盘文件与敏感目录读取记录。下列哈希取自微软公布的文件清单。

**IOC指标：**

**· SHA256（节选）：**b09ff6356f3c540ab735e25eeae925b02e5ca8acc0e63ac80ab709d6f886d3fb, 0e178997831f78d6765ca7b4605e5902e7ffd5a23acae315513f52595eaa1470, 07b5af87bb962b204ee92a750e8afce32b7763d22f9d69d2121130c5798c8505, 030e9c477dfd2f834e856023af6bd1d7f8485202d1d28fa17ca3ddc3151a9d51, b722a866140a2886bf7b4d6e4568d23d73c734146d2501fa38821b587bf5becd

```
{
  "type": "bundle",
  "id": "bundle--d493e0c7-22f4-4369-b0b9-1bbddaef2891",
  "spec_version": "2.1",
  "objects": [
    {
      "type": "malware",
      "spec_version": "2.1",
      "id": "malware--14e27bd0-3171-4692-a764-744112322667",
      "name": "Stealer",
      "created": "2026-12-15T02:46:03Z",
      "modified": "2026-12-15T02:46:03Z",
      "description": "通过受信任的诊断软件更新程序投递的凭据窃取程序",
      "x_evidence": "原文称“Stealer, a credential stealer delivered through a trusted diagnostic software updater”",
      "x_confidence": 0.95
    },
    {
      "type": "attack-pattern",
      "spec_version": "2.1",
      "id": "attack-pattern--1273f6ed-b522-4d62-b5fe-b144a73fa733",
      "name": "software supply chain attack",
      "created": "2026-12-15T02:46:03Z",
      "modified": "2026-12-15T02:46:03Z",
      "description": "影响数百人的软件供应链攻击",
      "x_evidence": "原文标题/摘要称“software supply chain attack affecting hundreds”",
      "x_confidence": 0.95
    },
    {
      "type": "tool",
      "spec_version": "2.1",
      "id": "tool--29a9f3a6-4c46-4d60-b99e-06f0917d6d83",
      "name": "Agentic offensive framework",
      "created": "2026-12-15T02:46:03Z",
      "modified": "2026-12-15T02:46:03Z",
      "description": "用于发起此次软件供应链攻击的智能体攻击框架",
      "x_evidence": "原文称“Agentic offensive framework used in software supply chain attack”",
      "x_confidence": 0.85
    },
    {
      "type": "relationship",
      "spec_version": "2.1",
      "id": "relationship--074ba195-b52b-4900-84e4-c24440da69f9",
      "relationship_type": "uses",
      "source_ref": "tool--29a9f3a6-4c46-4d60-b99e-06f0917d6d83",
      "target_ref": "attack-pattern--1273f6ed-b522-4d62-b5fe-b144a73fa733",
      "created": "2026-12-15T02:46:03Z",
      "modified": "2026-12-15T02:46:03Z",
      "description": "Agentic offensive framework 被用于发起软件供应链攻击",
      "x_evidence": "原文称“Agentic offensive framework used in software supply chain attack”",
      "x_confidence": 0.9
    },
    {
      "type": "relationship",
      "spec_version": "2.1",
      "id": "relationship--1793e383-74e2-45e6-ac5d-26e797320699",
      "relationship_type": "delivers",
      "source_ref": "attack-pattern--1273f6ed-b522-4d62-b5fe-b144a73fa733",
      "target_ref": "malware--14e27bd0-3171-4692-a764-744112322667",
      "created": "2026-12-15T02:46:03Z",
      "modified": "2026-12-15T02:46:03Z",
      "description": "该软件供应链攻击通过受信任的诊断软件更新程序投递 Stealer 凭据窃取程序",
      "x_evidence": "原文称“Stealer, a credential stealer delivered through a trusted diagnostic software updater”",
      "x_confidence": 0.92
    }
  ]
}
```

**报告链接：**

[https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/](https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/?ref=blog.netlab.360.com)

### **（二）AI Hulud 篡改代码仓库中的智能体配置**

**事件名称：**AI Hulud 借被盗 GitHub 令牌污染开发环境与构建流程

**发布日期：**2026-12-17

**发布机构：**奇安信威胁情报中心

**威胁概述：**

攻击者利用失窃的 GitHub 令牌，向已有仓库写入 Claude Code、Gemini CLI、Cursor 和 VS Code 的项目配置，同时改动 GitHub Actions 工作流。这样一来，即使开发者没有主动运行项目代码，本地工具读取配置或云端工作流启动时，也可能触发恶意任务。各工具的工作区信任检查和自动执行条件不同，打开目录并不意味着代码一定会执行。

GitGuardian 发现，37 个出现投放提交的账户中，有 20 个也曾涉及此前的 wfx-loot 活动。272 次投放提交中有 95 次落在早期活动遗留的 wfx-docs 分支。企业若只检查默认分支，可能漏掉这些变更。排查时应比对实际推送时间、令牌使用记录和工作流日志，区分配置被改、任务已运行与凭据确已泄露三种情况。

**IOC指标：**

**· Domain：**api.abra-cadabra.cfd

**· SHA1：**effc42b1de6c9510eb09208a6209f3ba0ac1b2c7, e2a819ffbe0f9914e9f767120ce99a0da73acd46, 9a082a2fbb9cdab147186cffc34409e9237ebf6f, 8fc48896f14579a25829e7c63e19c12b1f966814, bd35a71894d14ed9b9367c39a7f6175fd32ee252

**报告链接：**

[http://mp.weixin.qq.com/s?\_\_biz=MzI2MDc2MDA4OA==&mid=2247521817&idx=1&sn=e3ecb2bc1275700b0a8e0722e6e92011](http://mp.weixin.qq.com/s?__biz=MzI2MDc2MDA4OA==&mid=2247521817&idx=1&sn=e3ecb2bc1275700b0a8e0722e6e92011&ref=blog.netlab.360.com)

[https://blog.gitguardian.com/ai-hulud-reused-github-accounts/](https://blog.gitguardian.com/ai-hulud-reused-github-accounts/?ref=blog.netlab.360.com)

### **（三）恶意模型文件在加载时触发代码执行**

**事件名称：**卡巴斯基在 Hugging Face 发现包含恶意 pickle 数据的模型样本

**发布日期：**2026-12-16

**发布机构：**卡巴斯基（Securelist）

**威胁概述：**

卡巴斯基在 Hugging Face 上发现一个以模型形式分发的恶意压缩包。样本名为 star23-baller13.tar.gz，包含不足一万个参数，外观与常见的模型归档文件相似。研究人员发现，加载模型时，Python 会在还原 pickle 对象的过程中运行恶意脚本，并尝试连接外部服务器。风险出现在读取模型的阶段，早于用户向模型提交第一条推理请求。

对允许员工下载开源模型的团队而言，测试环境中保存的代码仓库凭据、云服务身份和共享数据都可能因此暴露。审查人员应追溯模型的上传者与具体版本，在隔离且不带生产凭据的环境中检查首次加载行为。下列哈希对应研究中披露的模型样本，其他用途的打包程序样本未列入。

**IOC指标：**

**· MD5：**24299f5060a6236ff88ab2057f37ccae

**报告链接：**

[https://securelist.com/python-pickle-exploitation/122317/](https://securelist.com/python-pickle-exploitation/122317/?ref=blog.netlab.360.com)

### **（四）Oktos 出现在支付网关和电商网站入侵事件中**

**事件名称：**SOCRadar 追踪集成大模型与 MCP 服务的 Oktos 控制框架

**发布日期：**2026-12-16

**发布机构：**SOCRadar

**威胁概述：**

SOCRadar 追踪到两组涉及 Oktos 的活动。第一组针对印度尼西亚支付网关，研究人员在与入侵有关的服务器上发现了相关工具。另一组活动于 12 月初曝光，涉及超过 60 个电商和博彩网站。攻击者进入网站后，在服务器上放置下载程序，随后部署 Oktos 和 VShell。两组活动的目标和操作者不同，网站数量不能直接用于估算受影响的支付机构数量。

Oktos 将大模型助手和模型上下文协议（MCP）服务接入远程控制功能，使操作者可以围绕已有会话组织任务。框架具备自动编排能力，但公开材料无法说明每一步由谁决策。防守方可从网站进程异常启动下载程序、同一主机出现多种远控组件等行为入手，回溯初始入侵时间。

**IOC指标：**

**· SHA256（节选）：**cd568d8bca4a2535654489e9ba91c333e27e508d3350beb3a65620437a553ff8, 380f2e28d1c49e514bdf201deeedd4818fe0167c364ea7b83ea974101c057f1a, e49125d3c15c76b94ce0131181c74a48d87da4efeb1e885eaf20921cdaca872d, d60a4e782e18b88dfcd0857eca63a569d60e331fcf7e3e9b06f8d69aad37e8cd, 843cba3dcb029a5093902595b189817c8687369f33df705dc0ca13ba6e5356e4

**报告链接：**

[https://socradar.io/blog/oktos-agentic-c2-framework/](https://socradar.io/blog/oktos-agentic-c2-framework/?ref=blog.netlab.360.com)

### **（五）仿冒 NVIDIA 与 OpenAI 的活动邀请诱导登录**

**事件名称：**钓鱼邮件借 AI 新品体验和日历邀请冒充身份认证服务

**发布日期：**2026-12-15

**发布机构：**Cofense

**威胁概述：**

Cofense 发现一批冒充 NVIDIA 和 OpenAI 的活动邀请。邮件以抢先体验 AI 产品和订阅权益吸引收件人，版式接近正常的市场活动通知。部分邀请还会出现在收件人的日历里。用户再次从日程提醒进入活动页面时，容易把邮件和日历中的相同内容误当成两次独立的身份确认。

仿冒页面先展示活动介绍，再引导访客通过熟悉的身份服务登录。页面保留了常见的品牌标识，但认证窗口显示的域名与真正的身份提供商不符。企业处置此类邮件时，应同时查找同主题日历事件，避免邮件清理后仍有用户从提醒进入。对于已提交登录信息的用户，应核查异常登录并撤销可疑会话。以下仅列出经原文确认的两个仿冒活动地址。

**IOC指标：**

**· URL：**hxxps://nvidia[.]connectma...