---
title: 循环神经网络又要回来了
url: https://www.solidot.org/story?sid=86241
source: 奇客Solidot–传递最新科技情报
date: 2026-12-23
fetch_date: 2026-12-24T08:04:05.350777
---

# 循环神经网络又要回来了

* 至顶科技：
* [至顶网](https://www.zhiding.cn/ "至顶网")
* [科技行者](https://www.techwalker.com/ "科技行者")
* [Solidot](https://www.solidot.org/ "Solidot")

[登录](/login) [注册](/register)

* 文章

  [往日文章](/?issue=20261223)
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

**本文已被查看 3691 次**

## 循环神经网络又要回来了

[![人工智能](https://icon.solidot.org/images/topics/topicAI.png?123)](/search?tid=151 "人工智能")

[Edwards](/~Edwards) (42866)发表于 2026年12月23日 23时16分 星期三 [新浪微博分享](//service.weibo.com/share/share.php?url=//www.solidot.org/story?sid=86241&appkey=1370085986&title=%E5%BE%AA%E7%8E%AF%E7%A5%9E%E7%BB%8F%E7%BD%91%E7%BB%9C%E5%8F%88%E8%A6%81%E5%9B%9E%E6%9D%A5%E4%BA%86 "新浪微博分享")
![](https://icon.solidot.org/images/a7c7.png)

**来自星火**

2017 年一篇关于 Transformer 架构的论文彻底改变了 AI 行业。Transformer 是语言模型的核心，ChatGPT 中的 T 指的就是 Transformer。在 Transformer 前处理文本等数据序列的标准方法是循环机制。Transformer 论文认为可以完全摒弃循环。但最近令人惊讶的事情是循环又要回来了。在循环神经网络中，系统会逐个处理数据。每处理一个都会更新自身内部状态，利用该状态指导后续响应；在生成答案的过程中，它会持续更新这一状态。这种循序渐进的处理方式，实际上是在不断修正其记忆。Transformer 的工作方式则截然不同：它能并行处理问题中的每一个词，从而大幅提升计算速度。它采用了被称为注意力的机制，在生成输出时，更侧重于特定词。这正是 Transformer 论文起名为《Attention Is All You Need》的原因。但注意力机制是有代价的。在处理长上下文时，Transformer 的计算成本非常昂贵，这是因为注意力机制需要计算上下文中每一对 token 之间的关系，尽管它会为某些关系赋予比其它关系更高的权重。新一代循环神经网络模型 State-Space Models(SSMs)的支持者表示，新模型在速度和效率上有显著提升。AI 公司正尝试结合 Transformer 与 SSMs 去构建混合架构。卡内基梅隆大学的计算机科学家 Albert Gu 预测未来会有越来越多的前沿模型或接近前沿水平的模型将会采用这种混合架构。他打比方说， Transformer 就像缓存了所有数据的数据库，能随时回顾之前见过的任何内容；线性模型如 SSMs 则更像大脑，基本上是将所有信息汇集并浓缩成一种状态。当你阅读一本书时，你不会逐字逐句背诵全文，而是形成对书中事件或核心要点的整体印象。SSMs 的运作方式与之类似。这种机制使其在进行通用推理时非常高效，但在引用具体原文时相对较弱。Moonshot 的 Kimi 和阿里巴巴的 Qwen 都使用了混合架构。研究人员推测，顶尖的闭源模型如 Anthropic 的 Claude 和 OpenAI 的 GPT 系列都含有线性层。
https://spectrum.ieee.org/recurrent-neural-network

[回复](/comments?sid=86241&op=reply&type=story)

﻿

所谓爱国心，是指你既生为这个国家的国民，对于这个国家，当比对其他一切的国家信仰得高贵优越。--萧伯纳

* [首页](/)
* [至顶网](http://www.zhiding.cn)
* [往日文章](/?issume=20261223)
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