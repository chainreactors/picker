---
title: AI安全专题周报（20261211）
url: https://blog.netlab.360.com/aian-quan-zhuan-ti-zhou-bao-20261211/
source: 360 Netlab Blog - Network Security Research Lab at 360
date: 2026-12-11
fetch_date: 2026-12-12T16:12:28.223367
---

# AI安全专题周报（20261211）

[![360 Netlab Blog - Network Security Research Lab at 360](https://blog.netlab.360.com/content/images/2019/02/netlab-brand-5.png)](https://blog.netlab.360.com)

* [Botnet](https://blog.netlab.360.com/tag/botnet/)
* [DNSMon](https://blog.netlab.360.com/tag/dnsmon/)
* [DDoS](https://blog.netlab.360.com/tag/ddos/)
* [PassiveDNS](https://blog.netlab.360.com/tag/pdns/)
* [Mirai](https://blog.netlab.360.com/tag/mirai/)
* [DTA](https://blog.netlab.360.com/tag/dta/)

# AI安全专题周报（20261211）

* [![NOTOn1y](/content/images/size/w100/2026/08/2f35bd757c0c0fcb537ee47e8fa31171.jpg)](/author/on1y/)

#### [NOTOn1y](/author/on1y/)

11 Dec 2026
• 阅读时间 109 分钟

[分享](#/share)

**报告编号：**TIC-202612-AI02

**报告日期：**2026年12月5日—12月11日

## **一、报告概览**

本期关注8项AI安全事件与研究。开源代理化进攻框架在本周成为多条攻击链的共同底座：Cairn配合未公开模型攻击逾50家机构并利用至少一个零日漏洞，CyberStrikeAI在约54小时内自主推进对南美放贷机构的入侵，ARTEX面板在约4小时内尝试攻击27台IIS服务器。大模型辅助同时压缩了漏洞利用与凭据解密所需的时间。另一方面，攻击者把目标转向AI资源本身——云模型额度、暴露的推理服务、LLM代理、编码代理的工具调用协议以及开发者本地的AI配置目录。需要注意，框架宣称的能力、代理自身的统计口径与已证实的失陷范围并不等同，多项研究明确保留了人工介入、失败尝试与归因边界。

**报告重点内容涵盖：**

**代理化进攻框架**：Cairn、CyberStrikeAI与ARTEX把侦察、漏洞利用、工具生成和横向移动组织成可自动推进的任务链，并已在真实目标上取得权限。

**机器速度利用与凭据窃取**：NemesIIS漏洞披露后一天内出现大规模利用，Apereo CAS入侵中约9000个TOTP种子及签名材料被导出。

**AI资源与代理协议滥用**：暴露云凭据被用于调用模型服务，LLM代理与仿冒API端点通过伪造工具调用操纵编码代理执行命令。

**开发环境与品牌信任窃取**：Mops Stealer整目录窃取AI编码工具配置，仿冒Anthropic邀请的钓鱼链用实时AiTM代理绕过MFA。

## **二、本周重点安全事件**

### **（一）Cairn框架驱动的大规模AI辅助攻击**

**事件名称：**Zscaler披露中文背景攻击者以Cairn框架攻击逾50家机构

**发布日期：**2026-12-09

**发布机构：**Zscaler ThreatLabz

**威胁概述：**

Zscaler ThreatLabz于2026年11月发现一起中文背景攻击者发起的活动，活动跨度为9月至11月，目标超过50家机构，集中在东亚与东南亚，覆盖政府、加密货币、航空与宗教等领域，兼具网络间谍与金融窃密双重目的。攻击者使用开源代理化进攻框架Cairn，以Claude Code作为harness，并通过官方DeepSeek API调用撰稿时尚未公开的DeepSeek-Flash-Cyber模型。代理被明确要求以远程代码执行作为达成目标的条件，只读访问、越权对象引用与数据库拖库均不算完成；活动中至少利用了一个零日漏洞——在Power BI Report Server上泄露ASP.NET machine key后伪造\_\_VIEWSTATE取得RCE。在开发环境中，攻击者用同一模型迭代改造Mimikatz以规避Windows Defender静态检测，构建Shellcode Loader Pro生成器，并开发钓鱼套件及针对菲律宾外交部的文档模板。提示词显示攻击者主动限速、禁止破坏性写操作、45分钟无实质进展即更换目标，以维持行动隐蔽。Zscaler以高置信度归因为中文背景攻击者，但未并入任何已知入侵集合；与UNC5174的TTP重叠不足以构成归因结论。

**IOC指标：**

**· IP：**170.205.30.211, 170.205.31.53

**· Domain：**asdqwe.faoiai68.xyz

**· SHA256：**5cbd8c7c0e461950b4c5570f190abb92b957ed57b88a6ac7bbf2a2280f5b1a87, 8d7ac70542daeb27de4dd74ab606ccae3365fe619fbec42924f6d7ba44f50363

```
{
  "type": "bundle",
  "id": "bundle--f124c43c-4b98-45f0-9458-92d4d8a6e2a7",
  "spec_version": "2.1",
  "objects": [
    {
      "type": "intrusion-set",
      "spec_version": "2.1",
      "id": "intrusion-set--6fe5e28f-0e38-44ee-9978-a6f7c82edeb1",
      "name": "Unidentified Chinese-speaking Threat Actor",
      "created": "2026-12-10T03:00:03Z",
      "modified": "2026-12-10T03:00:03Z",
      "description": "实施AI辅助攻击的未识别中文威胁行为者，主要针对台湾和东南亚的50多个组织",
      "aliases": [
        "China-nexus threat actor",
        "Chinese-speaking threat actor"
      ],
      "x_evidence": "原文称“an unidentified Chinese-speaking threat actor”发动了针对50多个组织的攻击",
      "x_confidence": 0.9
    },
    {
      "type": "tool",
      "spec_version": "2.1",
      "id": "tool--4ecbac9d-2b02-4d4c-8591-ff7b0f92ebef",
      "name": "Cairn",
      "created": "2026-12-10T03:00:03Z",
      "modified": "2026-12-10T03:00:03Z",
      "description": "开源代理进攻框架（AOF），配置Claude Code作为harness",
      "aliases": [
        "Cairn AOF",
        "Agentic Offensive Framework"
      ],
      "x_evidence": "原文称“The threat actor leveraged Cairn, an open source agentic framework (AOF)”",
      "x_confidence": 0.95
    },
    {
      "type": "tool",
      "spec_version": "2.1",
      "id": "tool--339d28cf-be22-4e59-810c-5a59bf0357a1",
      "name": "DeepSeek-Flash-Cyber",
      "created": "2026-12-10T03:00:03Z",
      "modified": "2026-12-10T03:00:03Z",
      "description": "未公开发布的DeepSeek AI模型，通过官方DeepSeek API使用",
      "aliases": [
        "DeepSeek-Flash-Cyber AI model"
      ],
      "x_evidence": "原文称“utilized the DeepSeek-Flash-Cyber AI model through the official DeepSeek API”",
      "x_confidence": 0.95
    },
    {
      "type": "malware",
      "spec_version": "2.1",
      "id": "malware--98d73546-8526-47e0-a8f3-feaf193dd0d1",
      "name": "SNOWLIGHT",
      "created": "2026-12-10T03:00:03Z",
      "modified": "2026-12-10T03:00:03Z",
      "description": "攻击中使用的Linux dropper恶意软件",
      "aliases": [
        "Snowlight"
      ],
      "x_evidence": "原文IOC表和恶意工具清单标注SNOWLIGHT样本及Linux-based dropper",
      "x_confidence": 0.95
    },
    {
      "type": "malware",
      "spec_version": "2.1",
      "id": "malware--1606e71d-b1b8-496d-8f39-980f272c33c6",
      "name": "VSHELL",
      "created": "2026-12-10T03:00:03Z",
      "modified": "2026-12-10T03:00:03Z",
      "description": "攻击中使用的恶意软件",
      "aliases": [
        "VShell"
      ],
      "x_evidence": "原文IOC表和恶意工具清单标注VSHELL样本",
      "x_confidence": 0.95
    },
    {
      "type": "tool",
      "spec_version": "2.1",
      "id": "tool--75123dcb-a7dc-4f0c-98aa-36c82cc1dbfb",
      "name": "Shellcode Loader Pro",
      "created": "2026-12-10T03:00:03Z",
      "modified": "2026-12-10T03:00:03Z",
      "description": "自定义恶意软件开发工具，可生成DLL sideloading包",
      "aliases": [
        "Shellcode Pro",
        "Shellcode Loader Pro Generator v1.9.1"
      ],
      "x_evidence": "原文称“a custom malware development tool called Shellcode Pro”及“Shellcode Loader Pro Generator v1.9.1”",
      "x_confidence": 0.9
    },
    {
      "type": "tool",
      "spec_version": "2.1",
      "id": "tool--57e13569-5784-4c06-a9fc-ffadc50922be",
      "name": "Custom Mimikatz",
      "created": "2026-12-10T03:00:03Z",
      "modified": "2026-12-10T03:00:03Z",
      "description": "定制版Mimikatz，用于规避Windows Defender静态检测",
      "aliases": [
        "Mimikatz"
      ],
      "x_evidence": "原文称“a customized version of Mimikatz designed to evade Windows Defender”",
      "x_confidence": 0.9
    },
    {
      "type": "infrastructure",
      "spec_version": "2.1",
      "id": "infrastructure--79ff7c2b-2a01-4239-95c7-4ec86b3cf188",
      "name": "Cairn Server",
      "created": "2026-12-10T03:00:03Z",
      "modified": "2026-12-10T03:00:03Z",
      "description": "攻击中使用的Cairn服务器",
      "x_evidence": "原文IOC表标注“170.205.30[.]211”为“Cairn server”",
      "x_confidence": 0.9
    },
    {
      "type": "ipv4-addr",
      "spec_version": "2.1",
      "id": "ipv4-addr--8d12f1f7-e380-4a6d-9a6b-8823f1375d49",
      "name": "170.205.30.211",
      "created": "2026-12-10T03:00:03Z",
      "modified": "2026-12-10T03:00:03Z",
      "description": "Cairn服务器IP地址",
      "aliases": [
        "170.205.30[.]211"
      ],
      "x_evidence": "原文网络指标标注该IP为Cairn server",
      "x_confidence": 0.95
    },
    {
      "type": "infrastructure",
      "spec_version": "2.1",
      "id": "infrastructure--36800a4f-c568-4f6b-9132-e1b647796970",
      "name": "C2 Server",
      "created": "2026-12-10T03:00:03Z",
      "modified": "2026-12-10T03:00:03Z",
      "description": "SNOWLIGHT/VSHELL的staging和C2服务器",
      "aliases": [
        "Snowlight VShell C2 Server",
        "SNOWLIGHT/VSHELL staging and C2 server"
      ],
      "x_evidence": "原文IOC表将域名和IP标注为“SNOWLIGHT / VSHELL staging and C2 server”",
      "x_confidence": 0.9
    },
    {
      "type": "domain-name",
      "spec_version": "2.1",
      "id": "domain-name--5fab7ef4-ffe7-4709-8a08-7a5fd6daa996",
      "name": "asdqwe.faoiai68.xyz",
      "created": "2026-12-10T03:00:03Z",
      "modified": "2026-12-10T03:00:03Z",
      "description": "SNOWLIGHT/VSHELL C2服务器域名",
      "aliases": [
        "asdqwe.faoiai68[.]xyz"
      ],
      "x_evidence": "原文网络指标标注该域名为SNOWLIGHT / VSHELL staging and C2 server",
      "x_confidence": 0.95
    },
    {
      "type": "ipv4-addr",
      "spec_version": "2.1",
      "id": "ipv4-addr--19f09ca6-f8b9-45d5-9d1e-de8f95bbdc22",
      "name": "170.205.31.53",
      "created": "2026-12-10T03:00:03Z",
      "modified": "2026-12-10T03:00:03Z",
      "description": "SNOWLIGHT/VSHELL C2服务器IP地址",
      "aliases": [
        "170.205.31[.]53"
      ],
      "x_evidence": "原文网络指标标注该IP为SNOWLIGHT / VSHELL staging and C2 s...