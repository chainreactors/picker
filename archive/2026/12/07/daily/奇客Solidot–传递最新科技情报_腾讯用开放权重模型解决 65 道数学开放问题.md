---
title: 腾讯用开放权重模型解决 65 道数学开放问题
url: https://www.solidot.org/story?sid=86095
source: 奇客Solidot–传递最新科技情报
date: 2026-12-07
fetch_date: 2026-12-08T12:31:27.593036
---

# 腾讯用开放权重模型解决 65 道数学开放问题

* 至顶科技：
* [至顶网](https://www.zhiding.cn/ "至顶网")
* [科技行者](https://www.techwalker.com/ "科技行者")
* [Solidot](https://www.solidot.org/ "Solidot")

[登录](/login) [注册](/register)

* 文章

  [往日文章](/?issue=20261207)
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

**本文已被查看 4672 次**

## 腾讯用开放权重模型解决 65 道数学开放问题

[![人工智能](https://icon.solidot.org/images/topics/topicAI.png?123)](/search?tid=151 "人工智能")

[Edwards](/~Edwards) (42866)发表于 2026年12月07日 15时05分 星期一 [新浪微博分享](//service.weibo.com/share/share.php?url=//www.solidot.org/story?sid=86095&appkey=1370085986&title=%E8%85%BE%E8%AE%AF%E7%94%A8%E5%BC%80%E6%94%BE%E6%9D%83%E9%87%8D%E6%A8%A1%E5%9E%8B%E8%A7%A3%E5%86%B3%2065%20%E9%81%93%E6%95%B0%E5%AD%A6%E5%BC%80%E6%94%BE%E9%97%AE%E9%A2%98 "新浪微博分享")
![](https://icon.solidot.org/images/a7c7.png)

**来自平格尔的奇遇**

腾讯使用其开放权重模型混元 Hy4 解决了 65 道数学开放问题，并公布了相关原始思维链轨迹。腾讯称：“大模型已经开始给出颠覆性的数学成果。截至目前，前沿闭源模型已经攻克了两个千禧年大奖难题，包括 Navier–Stokes 方程与黎曼猜想。然而，这些成果都依赖前沿厂商的内部模型，外界无从得知模型的思维过程，以及借助了怎样的智能体集群。公众能够使用的 GPT 与 Claude 前沿模型同样具备解决一些数学难题的能力，但它们的权重并不公开，数学家无法通过思维链（CoT）看出模型是如何思考的，更无从探究其中的机理。我们希望开源模型也能成为数学家的好助手。

我们认为，数学开放问题是衡量模型数学研究能力以及智力的理想试金石。因为答案尚不存在，也就不存在评测泄漏。为此，我们从论文中筛选，并结合专家意见，整理出了 140 道被明确提出但尚未解决的开放问题，涵盖几何、分析、代数、数论、组合、图论与理论计算机等方向。这些问题覆盖了从小众开放问题到专门领域中的知名难题各个难度梯级，能有效评估模型解决开放数学问题的能力。

我们评测了闭源前沿模型 GPT-6.1 Sol 及其上一代 GPT-5.6 Sol，开源模型 Hy4、Kimi K3.1 Pro、DeepSeek V4.1 Flash、以及国产模型 Qwen4-Max 与 GLM-5.4。结果显示，GPT-6.1 Sol 优势明显：单次通过率遥遥领先，每轮成本却只有 1.55 美元，在价格与性能上同时优于所有国产模型；GPT-5.6 Sol、Kimi K3.1 Pro、Hy4、DeepSeek V4.1 Flash 四个模型则大致落在同一条成本—性能曲线上，成本越高，通过率也越高。

值得一提的是，Hy4 在几何断层学中一个有 65 年历史的重要问题上取得了重大突破。1961 年，Hammer 问需要多少张 X 射线，才能唯一确定一个凸体。1983 年 Falconer 与 Gardner 各自独立证明，只要两个点源的连线穿过平面凸体，两个定向 X 射线就足以确定它。剩下的情形，即两个点源的连线完全落在平面凸体之外的情形，一直悬而未决。Hy4 在 8 次尝试中的 7 次都诚实地承认没有做出来，但剩下的 1 次完整解决了该问题。

在此基础上，Hy4 加上我们研发的用于数学证明的多智能体系统 HyProver 彻底解决了该问题一般维数和更广的 阶弦函数版本。除此之外，Hy4 也在移流扩散方程正则性、反应扩散方程动力学与量子哈密顿量复杂性等领域取得了重要进展。

我们相信，开放是数学研究的本质要求。因此，我们希望通过这篇博客完整展示前沿模型实验室探索数学开放问题的全过程。为此，我们公开了 Hy4 在 52 道做出来题目上的全部原始思维链轨迹，既包括成功的尝试，也包括失败的尝试；我们也开源了 HyProver，它接入 Hy4 额外解决了 13 道问题。我们希望以更开放、更真诚的方式，与数学界一同探索未知领域。”
https://hy.tencent.com/research/hymath

[回复](/comments?sid=86095&op=reply&type=story)

﻿

就算它工作不正常也别担心。如果一切正常，你早该失业了--Mosher的软件工程定律

* [首页](/)
* [至顶网](http://www.zhiding.cn)
* [往日文章](/?issume=20261207)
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