---
title: SHA-512 的 37 和 38 轮迭代可实现碰撞攻击
url: https://www.solidot.org/story?sid=86270
source: 奇客Solidot–传递最新科技情报
date: 2026-12-27
fetch_date: 2026-12-28T09:02:02.510894
---

# SHA-512 的 37 和 38 轮迭代可实现碰撞攻击

* 至顶科技：
* [至顶网](https://www.zhiding.cn/ "至顶网")
* [科技行者](https://www.techwalker.com/ "科技行者")
* [Solidot](https://www.solidot.org/ "Solidot")

[登录](/login) [注册](/register)

* 文章

  [往日文章](/?issue=20261227)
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

**本文已被查看 4329 次**

## SHA-512 的 37 和 38 轮迭代可实现碰撞攻击

[![加密技术](https://icon.solidot.org/images/topics/topicencryption.png?123)](/search?tid=70 "加密技术")

[Edwards](/~Edwards) (42866)发表于 2026年12月27日 21时06分 星期日 [新浪微博分享](//service.weibo.com/share/share.php?url=//www.solidot.org/story?sid=86270&appkey=1370085986&title=SHA-512%20%E7%9A%84%2037%20%E5%92%8C%2038%20%E8%BD%AE%E8%BF%AD%E4%BB%A3%E5%8F%AF%E5%AE%9E%E7%8E%B0%E7%A2%B0%E6%92%9E%E6%94%BB%E5%87%BB "新浪微博分享")
![](https://icon.solidot.org/images/a7c7.png)

**来自神间失格**

SHA-512 属于 SHA-2 哈希算法家族，标准方法是是进行 80 轮迭代。清华大学的两位研究人员发表论文，评估了减少迭代轮次的情况下碰撞攻击的可行性。所谓碰撞攻击是指两个不同的信息产生了相同的哈希值。此前的碰撞攻击研究已达到 36 轮迭代，最新研究评估了 37、38 和 39 轮迭代的碰撞攻击。结果显示，37 和 38 轮迭代都能实现实际的碰撞攻击，而 39 轮还不可行，研究降低了其理论攻击复杂度。研究人员利用了消息差分结构、布尔可满足性特征搜索、提前终止筛选等技术降低了攻击复杂度。
https://eprint.iacr.org/2026/3595

[回复](/comments?sid=86270&op=reply&type=story)

﻿

我讨厌星期一。--加菲猫

* [首页](/)
* [至顶网](http://www.zhiding.cn)
* [往日文章](/?issume=20261227)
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