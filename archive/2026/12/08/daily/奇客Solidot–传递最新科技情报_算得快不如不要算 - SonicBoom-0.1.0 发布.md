---
title: 算得快不如不要算 - SonicBoom-0.1.0 发布
url: https://www.solidot.org/story?sid=86106
source: 奇客Solidot–传递最新科技情报
date: 2026-12-08
fetch_date: 2026-12-09T13:50:13.280822
---

# 算得快不如不要算 - SonicBoom-0.1.0 发布

* 至顶科技：
* [至顶网](https://www.zhiding.cn/ "至顶网")
* [科技行者](https://www.techwalker.com/ "科技行者")
* [Solidot](https://www.solidot.org/ "Solidot")

[登录](/login) [注册](/register)

* 文章

  [往日文章](/?issue=20261208)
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

**本文已被查看 4450 次**

## 算得快不如不要算 - SonicBoom-0.1.0 发布

[![开源](https://icon.solidot.org/images/topics/topicopensource.png?123)](/search?tid=3 "开源")
[![人工智能](https://icon.solidot.org/images/topics/topicAI.png?123)](/search?tid=151 "人工智能")

[Edwards](/~Edwards) (42866)发表于 2026年12月08日 12时57分 星期二 [新浪微博分享](//service.weibo.com/share/share.php?url=//www.solidot.org/story?sid=86106&appkey=1370085986&title=%E7%AE%97%E5%BE%97%E5%BF%AB%E4%B8%8D%E5%A6%82%E4%B8%8D%E8%A6%81%E7%AE%97%20-%20SonicBoom-0.1.0%20%E5%8F%91%E5%B8%83 "新浪微博分享")
![](https://icon.solidot.org/images/a7c7.png)

**来自黑暗平原**

Nala Ginrut  写道：SonicBoom 是 HardenedLinux 社区开源的基于 AI 编译器的 Pytorch 平替，目标是完全去除 Pytorch 以减轻部署的痛苦以及冗长的SBOM攻击链，同时提供更好的 AI 训练和推理性能。更重要的是，它同时还提供可复现的输出，也就是在相同release版本，相同系统，相同prompt，相同的随机种子，结果永远不变。这种可复现性使得它能够有更高效率的抽卡，并且容易做安全审计。0.1.0 带来的性能变化是，在 RTX3050 8G 下，gemma4 Q5 和 Qwen 7B的模型在最常见的code edit场景下跑出 600 tok/s 和 512 tok/s 的效果。各项性能上多项超越 llama.cpp。

SonicBoom 不仅采用了当下AI圈流行的运行时动态融合算子技术（JIT fusion，代表如 DeepJIT），同时采用了编译器圈早已成熟的运行时需求分析为基础的多层间综合优化CLO，利用MLIR在运行时进行双流分析从而实现计算图的动态剪枝（JIT tailor)。算子融合的目标是让能算的可以算得更快，而CLO的目标是，能不算的就别算了。二者综合起来能极大增加综合吞吐率。而目前SonicBoom的CLO才刚刚开了个头。
0.1.0 有多种打包可供选用 https://github.com/hardenedlinux/SonicBoom/releases/tag/v0.1.0
喜欢微信风格接地气的介绍可以看公众号：https://mp.weixin.qq.com/s/Krqhl0GGp-1LeDADI6Yg0g
有闲置GPU想要参与公开测试的请移步这里：https://github.com/hardenedlinux/SonicBoom/issues/6

想要学习如何用Scheme替代Python进行AI研究和把玩的请直接看文档：
https://hardenedvault.com/sonicboom/

[回复](/comments?sid=86106&op=reply&type=story)

﻿

手段的不纯洁，必然导致目的的不纯洁。--甘地

* [首页](/)
* [至顶网](http://www.zhiding.cn)
* [往日文章](/?issume=20261208)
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