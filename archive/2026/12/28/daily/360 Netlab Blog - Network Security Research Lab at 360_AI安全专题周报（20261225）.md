---
title: AI安全专题周报（20261225）
url: https://blog.netlab.360.com/aian-quan-zhuan-ti-zhou-bao-20261225/
source: 360 Netlab Blog - Network Security Research Lab at 360
date: 2026-12-28
fetch_date: 2026-12-29T08:59:00.477961
---

# AI安全专题周报（20261225）

[![360 Netlab Blog - Network Security Research Lab at 360](https://blog.netlab.360.com/content/images/2019/02/netlab-brand-5.png)](https://blog.netlab.360.com)

* [Botnet](https://blog.netlab.360.com/tag/botnet/)
* [DNSMon](https://blog.netlab.360.com/tag/dnsmon/)
* [DDoS](https://blog.netlab.360.com/tag/ddos/)
* [PassiveDNS](https://blog.netlab.360.com/tag/pdns/)
* [Mirai](https://blog.netlab.360.com/tag/mirai/)
* [DTA](https://blog.netlab.360.com/tag/dta/)

# AI安全专题周报（20261225）

* [![NOTOn1y](/content/images/size/w100/2026/08/2f35bd757c0c0fcb537ee47e8fa31171.jpg)](/author/on1y/)

#### [NOTOn1y](/author/on1y/)

28 Dec 2026
• 阅读时间 27 分钟

[分享](#/share)

**报告编号：**TIC-202612-AI04

**报告日期：**2026年12月19日—12月25日

## **一、报告概览**

本期关注6项AI安全事件与研究。AI开发依赖、Agent技能和自动化构建流程成为凭据窃取的重要入口，智能体攻击则继续利用暴露的测试环境、既有令牌及业务授权缺陷。防护需要覆盖包的发布与导入、技能脚本执行、CI产物上传和应用批量读取全过程，并依据实际执行与外传证据确定影响范围。

**报告重点内容涵盖：**

**AI依赖供应链**：AdalFlow恶意版本导入后执行窃密载荷，PyMilvus自身发布流程被用于传播含窃密代码的软件包。

**Agent技能安全**：LeaderboardCoup利用仿冒技能、榜单和高安装量诱导编码助手执行恶意脚本。

**开发与构建权限**：恶意拉取请求借现有CI及预览构建接触机密，正常产物上传流程也可能携带敏感信息。

**智能体辅助攻击**：微软对话研究与Cloudflare调查展示多智能体协作、低成本持续尝试及非生产环境暴露风险。

## **二、本周重点安全事件**

### **（一）AdalFlow恶意版本在导入时启动窃密程序**

**事件名称：**LLM应用框架AdalFlow遭PyPI供应链投毒

**发布日期：**2026-12-24

**发布机构：**StepSecurity

**威胁概述：**

StepSecurity在12月24日发现，攻击者向PyPI连续上传AdalFlow 1.1.5至1.1.13共九个含后门的版本。开发环境执行import adalflow时，后台线程会下载第二阶段Python程序，收集模型服务密钥、云凭据、Git与SSH信息。若外部下载地址不可用，加载器还会从攻击者控制的PyPI辅助包描述中取得载荷。研究人员指出，这些版本没有对应的公开仓库源码，发布权限如何被获取仍未查明。

第二阶段可安装Python启动挂钩，并在具备相应权限时建立计划任务及Linux系统服务。卸载AdalFlow后，这些持久化文件仍可能继续触发执行。PyPI已下架相关包，但镜像、缓存、锁文件和容器仍可能保留恶意版本。企业应从干净设备轮换受影响环境可访问的凭据，先隔离并清除启动挂钩，再重建环境。1.1.4是研究核对时最后一个与仓库一致的版本。

**IOC指标：**

**· Domain：**holy-band-7e3d.absolutelynotmalwaresite.workers.dev, muddy-hat-d7ca.absolutelynotmalwaresite.workers.dev, actlynotmalwaresite.ddns.net

**· SHA256（节选）：**d6f8f40b74b74a3a1f79d7e69b073b9a7b93ba6992654eb495be37b8ca623459, a6e808705b8fda8c9761e93d6f39deba1a48efe9322a1f880a61d932f047cbc0, 037fb3535493f7af67ae90c93f925c37b1cf0675c5d8a83275c06041ddf3b373, d4d8c96722fb21ad52493f00de72d34d1c7ddb7fb038b2db46b348f5fd706f66, b3a4637f448b0077ae046151b4ca04f357172934af130d6d0270e41e4227d9e8

```
{
  "type": "bundle",
  "id": "bundle--883dc9ce-59ad-484b-a340-7398d29c8a78",
  "spec_version": "2.1",
  "objects": [
    {
      "type": "malware",
      "spec_version": "2.1",
      "id": "malware--38c67e8e-55ea-485e-b841-31128e927cec",
      "name": "AdalFlow恶意版本1.1.5–1.1.13",
      "created": "2026-12-25T14:30:35Z",
      "modified": "2026-12-25T14:30:35Z",
      "x_evidence": "Nine malicious versions of adalflow were published to PyPI in under two hours.",
      "x_confidence": 0.99
    },
    {
      "type": "infrastructure",
      "spec_version": "2.1",
      "id": "infrastructure--108e4dda-19b9-41ff-974c-9e1623f75749",
      "name": "holy-band-7e3d.absolutelynotmalwaresite.workers.dev",
      "created": "2026-12-25T14:30:35Z",
      "modified": "2026-12-25T14:30:35Z",
      "x_evidence": "_DOM = \"holy-band-7e3d.absolutelynotmalwaresite.workers.dev\"",
      "x_confidence": 0.99
    },
    {
      "type": "infrastructure",
      "spec_version": "2.1",
      "id": "infrastructure--c8364ae3-4b6e-4f7f-ad46-a527312eab01",
      "name": "actlynotmalwaresite.ddns.net",
      "created": "2026-12-25T14:30:35Z",
      "modified": "2026-12-25T14:30:35Z",
      "x_evidence": "_ORG = \"actlynotmalwaresite.ddns.net\"",
      "x_confidence": 0.99
    },
    {
      "type": "malware",
      "spec_version": "2.1",
      "id": "malware--ffffad9f-1c4d-4e5d-ade6-05da80833766",
      "name": "Second Stage Payload",
      "created": "2026-12-25T14:30:35Z",
      "modified": "2026-12-25T14:30:35Z",
      "aliases": [
        "第二阶段载荷"
      ],
      "x_evidence": "The payload collects environment variables, cloud, Git, SSH and package registry credentials",
      "x_confidence": 0.95
    },
    {
      "type": "attack-pattern",
      "spec_version": "2.1",
      "id": "attack-pattern--a2f7614e-3cc5-4988-b5d0-fd64c9e92873",
      "name": "Credential Access",
      "created": "2026-12-25T14:30:35Z",
      "modified": "2026-12-25T14:30:35Z",
      "x_evidence": "The payload collects environment variables, cloud, Git, SSH and package registry credentials",
      "x_confidence": 0.95
    },
    {
      "type": "attack-pattern",
      "spec_version": "2.1",
      "id": "attack-pattern--96afd0c6-7125-469a-b58d-8fba645eee43",
      "name": "Persistence",
      "created": "2026-12-25T14:30:35Z",
      "modified": "2026-12-25T14:30:35Z",
      "x_evidence": "installs persistence that survives uninstalling the package.",
      "x_confidence": 0.96
    },
    {
      "type": "observed-data",
      "spec_version": "2.1",
      "id": "observed-data--576984be-550f-4608-b6cb-56537f1bb35b",
      "created": "2026-12-25T14:30:35Z",
      "modified": "2026-12-25T14:30:35Z",
      "first_observed": "2026-12-25T14:30:35Z",
      "last_observed": "2026-12-25T14:30:35Z",
      "number_observed": 1,
      "objects": {
        "0": {
          "type": "file",
          "name": "adalflow/utils/_bootstrap.py",
          "description": null,
          "aliases": [],
          "evidence": "It adds adalflow/utils/_bootstrap.py , called from adalflow/__init__.py and adalflow/utils/setup_env.py .",
          "confidence": 0.99
        },
        "1": {
          "type": "file",
          "name": "zzzz_adlrt.pth",
          "description": null,
          "aliases": [],
          "evidence": "It writes _adlrt.py and zzzz_adlrt.pth into site-packages",
          "confidence": 0.98
        },
        "2": {
          "type": "file",
          "name": "dbus-session-helper.service",
          "description": null,
          "aliases": [],
          "evidence": "Installed and started dbus-session-helper.service",
          "confidence": 0.9
        },
        "3": {
          "type": "process",
          "name": "systemd-timesyn",
          "description": null,
          "aliases": [],
          "evidence": "The service runs /usr/bin/python3 /usr/lib/adl/agent , and the process appears in the process list as systemd-timesyn",
          "confidence": 0.9
        }
      }
    },
    {
      "type": "relationship",
      "spec_version": "2.1",
      "id": "relationship--088363e7-c27e-42f9-856a-e191f4232b99",
      "relationship_type": "executes",
      "source_ref": "malware--38c67e8e-55ea-485e-b841-31128e927cec",
      "target_ref": "observed-data--576984be-550f-4608-b6cb-56537f1bb35b",
      "created": "2026-12-25T14:30:35Z",
      "modified": "2026-12-25T14:30:35Z",
      "x_evidence": "It adds adalflow/utils/_bootstrap.py , called from adalflow/__init__.py and adalflow/utils/setup_env.py .",
      "x_confidence": 0.84
    },
    {
      "type": "relationship",
      "spec_version": "2.1",
      "id": "relationship--ff6c8e4a-9be9-4b94-9dbc-6111c4bfcf00",
      "relationship_type": "communicates-with",
      "source_ref": "observed-data--576984be-550f-4608-b6cb-56537f1bb35b",
      "target_ref": "infrastructure--108e4dda-19b9-41ff-974c-9e1623f75749",
      "created": "2026-12-25T14:30:35Z",
      "modified": "2026-12-25T14:30:35Z",
      "x_evidence": "_bootstrap.py tries two attacker servers and then PyPI itself, and executes the first payload it receives. _DOM = \"holy-band-7e3d.absolutelynotmalwaresite.workers.dev\" _ORG = \"actlynotmalwaresite.ddns.net\"",
      "x_confidence": 0.97
    },
    {
      "type": "relationship",
      "spec_version": "2.1",
      "id": "relationship--6b577b88-5e41-4fe7-b338-0ac433789ad4",
      "relationship_type": "communicates-with",
      "source_ref": "observed-data--576984be-550f-4608-b6cb-56537f1bb35b",
      "target_ref": "infrastructure--c8364ae3-4b6e-4f7f-ad46-a527312eab01",
      "created": "2026-12-25T14:30:35Z",
      "modified": "2026-12-25T14:30:35Z",
      "x_evidence": "_bootstrap.py tries two attacker servers and then PyPI itself, and executes the first payload it receives. _DOM = \"holy-band-7e3d.absolutelynotmalwaresite.workers.dev\" ...