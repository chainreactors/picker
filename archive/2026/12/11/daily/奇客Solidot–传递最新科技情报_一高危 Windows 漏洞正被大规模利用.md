---
title: 一高危 Windows 漏洞正被大规模利用
url: https://www.solidot.org/story?sid=86144
source: 奇客Solidot–传递最新科技情报
date: 2026-12-11
fetch_date: 2026-12-12T16:12:09.535474
---

# 一高危 Windows 漏洞正被大规模利用

* 至顶科技：
* [至顶网](https://www.zhiding.cn/ "至顶网")
* [科技行者](https://www.techwalker.com/ "科技行者")
* [Solidot](https://www.solidot.org/ "Solidot")

[登录](/login) [注册](/register)

* 文章

  [往日文章](/?issue=20261212)
  [往日投票](/polllist)
* 皮肤

  [蓝色](/?theme=blue)
  [橙色](/?theme=yellow)
  [绿色](/?theme=green)
  [浅绿色](/?theme=clightgreen)

* 分类:
* [首页](//www.solidot.org/)
* [Linux](//linux.solidot.org/)
* [科学](//science.solidot.org/)
* [科技](//technology.solidot.org/)
* [移动](//mobile.solidot.org/)
* [苹果](//apple.solidot.org/)
* [硬件](//hardware.solidot.org/)
* [软件](//software.solidot.org/)
* [安全](//security.solidot.org/)
* [游戏](//games.solidot.org/)
* [书籍](//books.solidot.org/)
* [idle](//idle.solidot.org/)
* [云计算](//cloud.solidot.org/)
* [高飞的电子替身](//story.solidot.org/)

## 关注我们：

solidot新版网站常见问题，请点击[这里](/QA)查看。

## 消息

**本文已被查看 4557 次**

## 一高危 Windows 漏洞正被大规模利用

[![安全](https://icon.solidot.org/images/topics/topicsecurity.png?123)](/search?tid=100 "安全")

[Edwards](/~Edwards) (42866)发表于 2026年12月11日 17时40分 星期五 [新浪微博分享](//service.weibo.com/share/share.php?url=//www.solidot.org/story?sid=86144&appkey=1370085986&title=%E4%B8%80%E9%AB%98%E5%8D%B1%20Windows%20%E6%BC%8F%E6%B4%9E%E6%AD%A3%E8%A2%AB%E5%A4%A7%E8%A7%84%E6%A8%A1%E5%88%A9%E7%94%A8 "新浪微博分享")
![](https://icon.solidot.org/images/a7c7.png)

**来自好兆头**

微软本周二释出的例行安全更新修复了一个高危漏洞 CVE-2026-142748 aka NemesIIS。该漏洞影响基于 .NET Framework 的 Web 框架 Microsoft IIS ASP.NET——被用于构建自定义应用。作为 .NET Framework 的一部分，ASP.NET 包含在几乎所有版本的 Windows 中。攻击者可利用漏洞将恶意 Visual Basic 代码注入到 ASP.NET 生成的源代码中。该漏洞的风险评分为 9.8/10 分，安全公司 Searchlight Security 利用 OpenAI 的 Daybreak 模型发现了该漏洞。在微软释出补丁数小时内，数十个黑客组织就开始利用该漏洞发动攻击。分析师称，每一个未打补丁的 ASP.NET Web 服务器都可能被利用。已有数千个存在漏洞的机构被入侵。
https://arstechnica.com/security/2026/12/critical-windows-vulnerability-is-under-mass-exploitation-by-dozens-of-adversaries/

[回复](/comments?sid=86144&op=reply&type=story)

﻿

手段的不纯洁，必然导致目的的不纯洁。--甘地

* [首页](/)
* [至顶网](http://www.zhiding.cn)
* [往日文章](/?issume=20261212)
* [过去的投票](/polllist)
* [编辑介绍](/authors)
* [隐私政策](/privacy)
* [使用条款](/terms)
* [网站介绍](/introd)
* [RSS](/index.rss)

本站提到的所有注册商标属于他们各自的所有人所有，评论属于其发表者所有，其余内容版权属于 solidot.org(2009-) 所有 。

[![php](https://icon.solidot.org/images/btn/php.gif)](//php.net/ "PHP 服务器")
[![apache](https://icon.solidot.org/images/btn/apache.gif)](//apache.org/ "Apache 服务器")
[![mysql](https://icon.solidot.org/images/btn/mysql.gif)](//www.mysql.com/ "MySQL")

[![](https://icon.solidot.org/images/btn/solidot-s.gif)](//www.solidot.org "solidot.org")

京ICP证161336号    [京ICP备15039648号-15](http://beian.miit.gov.cn) 北京市公安局海淀分局备案号：11010802021500 [![](//icon.zhiding.cn/beian/icon.png)](//icp.valu.cn/search/domain/solidot.org?verifyCode=pu7c4)

举报电话：010-62641205　涉未成年人举报专线：010-62641208 举报邮箱：jubao@zhiding.cn　网上有害信息举报专区：<https://www.12377.cn>