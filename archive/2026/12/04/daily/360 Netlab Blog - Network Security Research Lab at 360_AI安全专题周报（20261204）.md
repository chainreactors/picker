---
title: AI安全专题周报（20261204）
url: https://blog.netlab.360.com/aian-quan-zhuan-ti-zhou-bao-20261204/
source: 360 Netlab Blog - Network Security Research Lab at 360
date: 2026-12-04
fetch_date: 2026-12-05T10:01:51.157226
---

# AI安全专题周报（20261204）

[![360 Netlab Blog - Network Security Research Lab at 360](https://blog.netlab.360.com/content/images/2019/02/netlab-brand-5.png)](https://blog.netlab.360.com)

* [Botnet](https://blog.netlab.360.com/tag/botnet/)
* [DNSMon](https://blog.netlab.360.com/tag/dnsmon/)
* [DDoS](https://blog.netlab.360.com/tag/ddos/)
* [PassiveDNS](https://blog.netlab.360.com/tag/pdns/)
* [Mirai](https://blog.netlab.360.com/tag/mirai/)
* [DTA](https://blog.netlab.360.com/tag/dta/)

# AI安全专题周报（20261204）

* [![NOTOn1y](/content/images/size/w100/2026/08/2f35bd757c0c0fcb537ee47e8fa31171.jpg)](/author/on1y/)

#### [NOTOn1y](/author/on1y/)

04 Dec 2026
• 阅读时间 59 分钟

[分享](#/share)

**报告编号：**TIC-202612-AI01

**报告日期：**2026年11月28日—12月4日

## **一、报告概览**

本期关注8项AI安全事件与研究。攻击者将AI编码代理和大模型接口用于漏洞利用、凭据筛选及勒索操作，也借助模型托管平台的可信外观传播窃密软件。相关证据同时显示，攻击速度加快并不代表所有步骤均由AI自主完成，代码中声明的能力也不等于已在真实目标上奏效。企业应将AI服务密钥、开发工具权限、云身份与终端行为纳入关联监测，并保留人工核验和及时隔离机制。

**报告重点内容涵盖：**

**AI辅助入侵与勒索**：CyberStrikeAI、UAT-10147及Rhysida相关研究展示了自动化工具参与侦察、凭据获取和攻击任务接续的方式。

**AI与云凭据窃取**：React2Keys将Web漏洞利用与密钥验证相结合，被盗凭据可继续支撑扫描及模型调用。

**平台与身份信任滥用**：Hugging Face Spaces诱饵借GitHub外链投递窃密软件，BEC工具包将身份窃取和邮箱欺诈集中到单一控制台。

**恶意软件与分析对抗**：Neural Override接入大模型规划动作，BLA则通过诱饵和解析器资源耗尽干扰AI辅助逆向分析。

## **二、本周重点安全事件**

### **（一）CyberStrikeAI辅助入侵Linux与ISP系统**

**事件名称：**微软披露CyberStrikeAI关联ISP入侵及类似攻击活动

**发布日期：**2026-12-01

**发布机构：**Microsoft Security Research

**威胁概述：**

微软调查发现，攻击者通过某互联网服务提供商的自定义PHP应用进入Linux环境，读取应用配置及数据库访问材料，随后查询用户记录、上传PHP Web shell并向其他服务器扩展。在已恢复的命令时间线上，约7分钟后出现订户数据查询，13分钟内向3台对等服务器上传了Web shell；直接外联失败后，攻击者又配置了内部中继。微软将该事件所用基础设施关联到CyberStrikeAI实例，但现有遥测不能证明全流程自主执行或持续的端到端控制会话。另7起事件虽呈现相似的任务命名和高速试错模式，也不能据此合并归因为同一组织。防守方应及时隔离应用进程发起的异常Shell活动，并同时检查数据库、下游身份和已暴露的凭据。

**IOC指标：**

**· IP：**2.26.80.51, 78.47.123.137

**· Domain：**internet-money.xyz

**· SHA256：**9c70b61a4c0da2dd6d8c998a52c7b60c9d4005e2e36e658e94af9f18fb4f13f1

```
{
  "type": "bundle",
  "id": "bundle--35123a76-bb1c-4814-b49d-f934563c3208",
  "spec_version": "2.1",
  "objects": [
    {
      "type": "tool",
      "spec_version": "2.1",
      "id": "tool--5cd0e6ee-36fa-4bb3-9549-f838033853d2",
      "name": "CyberStrikeAI",
      "created": "2026-12-02T04:30:03Z",
      "modified": "2026-12-02T04:30:03Z",
      "description": "被攻击者用于辅助入侵的AI原生渗透测试平台",
      "x_evidence": "CyberStrikeAI is an AI-native platform built for authorized penetration testing; It can be self-hosted; its public documentation describes agent planning and tool execution, multi-agent workflows, web-shell management, and command-and-control functions.",
      "x_confidence": 0.95
    },
    {
      "type": "tool",
      "spec_version": "2.1",
      "id": "tool--521b6211-680f-441c-a9b6-58e2f02a8343",
      "name": "ARTEX",
      "created": "2026-12-02T04:30:03Z",
      "modified": "2026-12-02T04:30:03Z",
      "description": "被多个攻击者滥用的AI驱动渗透测试框架",
      "x_evidence": "Because ARTEX has been used by multiple unrelated actors...",
      "x_confidence": 0.9
    },
    {
      "type": "tool",
      "spec_version": "2.1",
      "id": "tool--66e06c3c-1e01-4895-a581-40767ebdb463",
      "name": "Hounded",
      "created": "2026-12-02T04:30:03Z",
      "modified": "2026-12-02T04:30:03Z",
      "description": "由ARTEX修改并重新命名的工具版本",
      "x_evidence": "the operator replaced the CyberStrikeAI console on the same infrastructure with a modified version of ARTEX, rebranded as “Hounded.”",
      "x_confidence": 0.9
    },
    {
      "type": "malware",
      "spec_version": "2.1",
      "id": "malware--bfe4cfc2-ea22-4b1f-875a-98f56512ac88",
      "name": "9c70b61a4c0da2dd6d8c998a52c7b60c9d4005e2e36e658e94af9f18fb4f13f1",
      "created": "2026-12-02T04:30:03Z",
      "modified": "2026-12-02T04:30:03Z",
      "description": "PHP web shell 样本",
      "x_evidence": "uploaded PHP shells to several peer servers ... PHP web shell; SHA-256: 9c70b61a4c0da2dd6d8c998a52c7b60c9d4005e2e36e658e94af9f18fb4f13f1",
      "x_confidence": 0.98
    },
    {
      "type": "ipv4-addr",
      "spec_version": "2.1",
      "id": "ipv4-addr--910ed6c9-1884-445f-9111-1b9b98e15d9e",
      "name": "2.26.80.51",
      "created": "2026-12-02T04:30:03Z",
      "modified": "2026-12-02T04:30:03Z",
      "description": "原文标注为事件控制台通信IP",
      "x_evidence": "compromised hosts communicated with 2[.]26[.]80[.]51; 2[.]26[.]80[.]51 | IP address | Incident console contact",
      "x_confidence": 0.98
    },
    {
      "type": "domain-name",
      "spec_version": "2.1",
      "id": "domain-name--12ca06d2-53a4-4595-abbb-ba66b667e4c1",
      "name": "internet-money.xyz",
      "created": "2026-12-02T04:30:03Z",
      "modified": "2026-12-02T04:30:03Z",
      "description": "与控制台IP关联的恶意域名",
      "x_evidence": "its associated domain, internet-money[.]xyz, was a CyberStrikeAI console",
      "x_confidence": 0.98
    },
    {
      "type": "ipv4-addr",
      "spec_version": "2.1",
      "id": "ipv4-addr--a96808fe-d17d-4d62-8884-3d67ea8734a7",
      "name": "78.47.123.137",
      "created": "2026-12-02T04:30:03Z",
      "modified": "2026-12-02T04:30:03Z",
      "description": "下载测试和中继目的地",
      "x_evidence": "78[.]47[.]123[.]137 | IP address | Executable-download requests, connectivity tests, and configured relay destination.",
      "x_confidence": 0.95
    },
    {
      "type": "intrusion-set",
      "spec_version": "2.1",
      "id": "intrusion-set--beda577e-9405-4c38-b02b-2951ae0a6485",
      "name": "UnknownThreatActor",
      "created": "2026-12-02T04:30:03Z",
      "modified": "2026-12-02T04:30:03Z",
      "description": "操作自托管 CyberStrikeAI 实例的未知威胁行为者",
      "aliases": [
        "未知威胁行为者"
      ],
      "x_evidence": "Microsoft also linked infrastructure used in the operation to an instance of CyberStrikeAI; operator interacts with it through a web console",
      "x_confidence": 0.85
    },
    {
      "type": "relationship",
      "spec_version": "2.1",
      "id": "relationship--d1634d08-df81-4976-bd14-af60c064eb9a",
      "relationship_type": "uses",
      "source_ref": "intrusion-set--beda577e-9405-4c38-b02b-2951ae0a6485",
      "target_ref": "tool--5cd0e6ee-36fa-4bb3-9549-f838033853d2",
      "created": "2026-12-02T04:30:03Z",
      "modified": "2026-12-02T04:30:03Z",
      "description": "未知威胁行为者操作自托管 CyberStrikeAI 实例",
      "x_evidence": "Microsoft also linked infrastructure used in the operation to an instance of CyberStrikeAI.",
      "x_confidence": 0.9
    },
    {
      "type": "relationship",
      "spec_version": "2.1",
      "id": "relationship--3968971a-2d4c-4b76-ab91-2490ba0bcd50",
      "relationship_type": "uses",
      "source_ref": "intrusion-set--beda577e-9405-4c38-b02b-2951ae0a6485",
      "target_ref": "tool--66e06c3c-1e01-4895-a581-40767ebdb463",
      "created": "2026-12-02T04:30:03Z",
      "modified": "2026-12-02T04:30:03Z",
      "description": "同一基础设施上的控制台后续被替换为Hounded",
      "x_evidence": "the operator replaced the CyberStrikeAI console on the same infrastructure with a modified version of ARTEX, rebranded as “Hounded.”",
      "x_confidence": 0.85
    },
    {
      "type": "relationship",
      "spec_version": "2.1",
      "id": "relationship--cbe11d8a-b712-446a-8f26-14a4f3b91eee",
      "relationship_type": "drops",
      "source_ref": "intrusion-set--beda577e-9405-4c38-b02b-2951ae0a6485",
      "target_ref": "malware--bfe4cfc2-ea22-4b1f-875a-98f56512ac88",
      "created": "2026-12-02T04:30:03Z",
      "modified": "2026-12-02T04:30:03Z",
      "description": "横向扩展阶段向对等服务器上传 PHP Web Shell",
      "x_evidence": "it uploaded PHP shells to three peer servers",
      "x_confidence": 0.95
    },
    {
      "type": "relationship",
      "spec_version": "2.1",
      "id": "relationship--6c3e947d-b475-42f5-9c5b-3ab57d714508",
      "relationship_type": "hosts",
      "source_ref": "ipv4-addr--910ed6c9-1884-445f-9111-1b9b98e15d9e",
      "target_ref": "tool--5cd0e6ee-36fa-4bb3-9549-f838033853d2",
      "created": "2026-12-02T04:30:03Z",
      "modified": "2026-12-02T04:30:03Z",
      "description": "自托管 CyberStrikeAI 实例运行在 IP 2.26.80.51",
      "x_eviden...