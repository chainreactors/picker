---
title: LG 电视固件包含针对评测网站的特别优化
url: https://www.solidot.org/story?sid=86192
source: 奇客Solidot–传递最新科技情报
date: 2026-12-17
fetch_date: 2026-12-18T07:27:27.077471
---

# LG 电视固件包含针对评测网站的特别优化

* 至顶科技：
* [至顶网](https://www.zhiding.cn/ "至顶网")
* [科技行者](https://www.techwalker.com/ "科技行者")
* [Solidot](https://www.solidot.org/ "Solidot")

[登录](/login) [注册](/register)

* 文章

  [往日文章](/?issue=20261217)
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

**本文已被查看 3491 次**

## LG 电视固件包含针对评测网站的特别优化

[![商业](https://icon.solidot.org/images/topics/topicbiz.png?123)](/search?tid=54 "商业")

[Edwards](/~Edwards) (42866)发表于 2026年12月17日 15时30分 星期四 [新浪微博分享](//service.weibo.com/share/share.php?url=//www.solidot.org/story?sid=86192&appkey=1370085986&title=LG%20%E7%94%B5%E8%A7%86%E5%9B%BA%E4%BB%B6%E5%8C%85%E5%90%AB%E9%92%88%E5%AF%B9%E8%AF%84%E6%B5%8B%E7%BD%91%E7%AB%99%E7%9A%84%E7%89%B9%E5%88%AB%E4%BC%98%E5%8C%96 "新浪微博分享")
![](https://icon.solidot.org/images/a7c7.png)

**来自影舞**

电视评测网站 RTINGS 发现 LG、海信和 TCL 的固件中包含 RTINGS 相关内容，引发了电视机制造商修改代码以在 RTINGS 的基准测试中表现更好，但并没有改进真实使用场景下性能的疑问。特定优化被认为与抖动相关：电视视频的 fps 通常是 25，而电视机的刷新率通常是 60 Hz 的倍数，无法被 25 整除，播放此类内容时会出现帧显示时长不一致，导致画面抖动产生不流畅感觉。LG 电视固件被发现包含了一段代码 RTINGS pattern(%u) 25to60(%u) 5554(%u)，当 RTINGS 使用标准的抖动测试程序测试 LG G6 时，电视会调整视频帧节奏减少在 60 Hz 下播放 25 fps 内容时产生的抖动。LG 的改动只针对测试并没有改善实际的抖动性能，也就是它是为了应付测试。在被 RTINGS 发现之后，LG 已经更新了电视固件，移除了 RTINGS 相关代码，改进了真实的抖动性能。对于海信电视固件中的 RTINGS 相关代码，海信回应称是工程注释，并非是某种针对性优化的激活开关。TCL 尚未做出回应。
https://arstechnica.com/gadgets/2026/12/lg-tv-firmware-suggests-performance-tuned-for-reviews-site-not-real-life-content/

[回复](/comments?sid=86192&op=reply&type=story)

﻿

所谓科学的论辩，从总体上来说则是没有多大效果的，更不用说论辩几乎总是各持己见的这个事实。——弗洛伊德

* [首页](/)
* [至顶网](http://www.zhiding.cn)
* [往日文章](/?issume=20261217)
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