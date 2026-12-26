---
title: anacron 自 2025 年 12 月以来的版本被植入了后门
url: https://www.solidot.org/story?sid=86252
source: 奇客Solidot–传递最新科技情报
date: 2026-12-25
fetch_date: 2026-12-26T07:57:30.795491
---

# anacron 自 2025 年 12 月以来的版本被植入了后门

* 至顶科技：
* [至顶网](https://www.zhiding.cn/ "至顶网")
* [科技行者](https://www.techwalker.com/ "科技行者")
* [Solidot](https://www.solidot.org/ "Solidot")

[登录](/login) [注册](/register)

* 文章

  [往日文章](/?issue=20261225)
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

**本文已被查看 4284 次**

## anacron 自 2025 年 12 月以来的版本被植入了后门

[![开源](https://icon.solidot.org/images/topics/topicopensource.png?123)](/search?tid=3 "开源")
[![安全](https://icon.solidot.org/images/topics/topicsecurity.png?123)](/search?tid=100 "安全")

[Edwards](/~Edwards) (42866)发表于 2026年12月25日 14时49分 星期五 [新浪微博分享](//service.weibo.com/share/share.php?url=//www.solidot.org/story?sid=86252&appkey=1370085986&title=anacron%20%E8%87%AA%202025%20%E5%B9%B4%2012%20%E6%9C%88%E4%BB%A5%E6%9D%A5%E7%9A%84%E7%89%88%E6%9C%AC%E8%A2%AB%E6%A4%8D%E5%85%A5%E4%BA%86%E5%90%8E%E9%97%A8 "新浪微博分享")
![](https://icon.solidot.org/images/a7c7.png)

**来自黄泉归来**

还记得 xz 后门事件吗？一位筋疲力尽的开源项目维护者遇到了一位热心者，没想到这位热心者别有用心。现在 anacron 项目发生了同样的情况，而且这位别有用心的人还成功了。anacron 是一个广泛使用的任务调度器，2025 年 11 月 18 日有人向维护者递交了一个补丁“anacron: Add support for checking scripts”，该补丁之后被合并到了正式版本。递交者悄悄植入了一个后门，后门允许攻击者以 root 权限运行一个大小为 4KB 且符合特定 SHA256 哈希值的载荷——推测为加载后续代码的引导程序。受影响的是 2025 年 12 月之后的版本，从 v2.3-46 到 2.3-53，Debian 稳定版没有包含后门版本，但 Debian 测试版本，以及 Ubuntu 26.10 等新发行版都包含有后门版本。
https://www.openwall.com/lists/oss-security/2026/12/24/12
https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1120956

[回复](/comments?sid=86252&op=reply&type=story)

﻿

宗教上最深的误解——认为坏人没有宗教。——尼采

* [首页](/)
* [至顶网](http://www.zhiding.cn)
* [往日文章](/?issume=20261225)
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