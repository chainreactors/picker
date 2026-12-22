---
title: 因假求职面试导致 Linux 开发机器遭到入侵 1Password 宣布将移除内部 Linux 设备
url: https://www.solidot.org/story?sid=86221
source: 奇客Solidot–传递最新科技情报
date: 2026-12-21
fetch_date: 2026-12-22T08:08:56.040086
---

# 因假求职面试导致 Linux 开发机器遭到入侵 1Password 宣布将移除内部 Linux 设备

* 至顶科技：
* [至顶网](https://www.zhiding.cn/ "至顶网")
* [科技行者](https://www.techwalker.com/ "科技行者")
* [Solidot](https://www.solidot.org/ "Solidot")

[登录](/login) [注册](/register)

* 文章

  [往日文章](/?issue=20261221)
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

**本文已被查看 4039 次**

## 因假求职面试导致 Linux 开发机器遭到入侵 1Password 宣布将移除内部 Linux 设备

[![Linux](https://icon.solidot.org/images/topics/topiclinux.png?123)](/search?tid=7 "Linux")
[![安全](https://icon.solidot.org/images/topics/topicsecurity.png?123)](/search?tid=100 "安全")

[Edwards](/~Edwards) (42866)发表于 2026年12月21日 20时40分 星期一 [新浪微博分享](//service.weibo.com/share/share.php?url=//www.solidot.org/story?sid=86221&appkey=1370085986&title=%E5%9B%A0%E5%81%87%E6%B1%82%E8%81%8C%E9%9D%A2%E8%AF%95%E5%AF%BC%E8%87%B4%20Linux%20%E5%BC%80%E5%8F%91%E6%9C%BA%E5%99%A8%E9%81%AD%E5%88%B0%E5%85%A5%E4%BE%B5%201Password%20%E5%AE%A3%E5%B8%83%E5%B0%86%E7%A7%BB%E9%99%A4%E5%86%85%E9%83%A8%20Linux%20%E8%AE%BE%E5%A4%87 "新浪微博分享")
![](https://icon.solidot.org/images/a7c7.png)

**来自人猿泰山之夺命山谷**

密码管理器 1Password 的一名开发者遭遇了假求职面试。对方自称在为一家欧洲大型金融科技公司招聘后端工程师，这名开发者于 11 月 14 日在个人 PC 上运行了含有恶意代码的编程测试。攻击者随后利用 SSH 连接从其个人 PC 渗透到办公用的 Linux 机器。而这台 Linux PC 缺乏安全防护工具。在窃取了这名开发者的 GitHub 身份令牌之后，攻击者于 11 月 17 日下载私有库代码。两天后成功将恶意代码部署到生产环境。恶意代码在生产环境中运行了 24 分钟，随后 1Password 回滚了受影响的后端服务。在此时间内入侵者窃取了客户姓名、电子邮件地址、账户元数据，以及部分用于账户恢复和邀请邮件中的令牌。1Password 表示未发现密码库被访问或下载的证据，而被窃取的数据无法单独用于访问客户账户。作为对这次安全事件的回应，1Password 宣布将移除公司内部使用的所有 Linux 设备。
https://www.theregister.com/security/2026/12/18/1password-to-ditch-corporate-linux-devices-after-bogus-job-interview-led-to-breach/5317662

[回复](/comments?sid=86221&op=reply&type=story)

﻿

我注意过，即便是那些声称一切都是命中注定的而且我们无力改变的人，在过马路之前都会左右看。--史提芬·霍金

* [首页](/)
* [至顶网](http://www.zhiding.cn)
* [往日文章](/?issume=20261221)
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