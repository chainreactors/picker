---
title: 椭圆曲线加密标准 ECC P-256 确认存在弱点
url: https://www.solidot.org/story?sid=86085
source: 奇客Solidot–传递最新科技情报
date: 2026-12-05
fetch_date: 2026-12-06T09:36:41.957647
---

# 椭圆曲线加密标准 ECC P-256 确认存在弱点

* 至顶科技：
* [至顶网](https://www.zhiding.cn/ "至顶网")
* [科技行者](https://www.techwalker.com/ "科技行者")
* [Solidot](https://www.solidot.org/ "Solidot")

[登录](/login) [注册](/register)

* 文章

  [往日文章](/?issue=20261205)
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

**本文已被查看 4103 次**

## 椭圆曲线加密标准 ECC P-256 确认存在弱点

[![加密技术](https://icon.solidot.org/images/topics/topicencryption.png?123)](/search?tid=70 "加密技术")

[Edwards](/~Edwards) (42866)发表于 2026年12月05日 20时52分 星期六 [新浪微博分享](//service.weibo.com/share/share.php?url=//www.solidot.org/story?sid=86085&appkey=1370085986&title=%E6%A4%AD%E5%9C%86%E6%9B%B2%E7%BA%BF%E5%8A%A0%E5%AF%86%E6%A0%87%E5%87%86%20ECC%20P-256%20%E7%A1%AE%E8%AE%A4%E5%AD%98%E5%9C%A8%E5%BC%B1%E7%82%B9 "新浪微博分享")
![](https://icon.solidot.org/images/a7c7.png)

**来自华龙之宫**

知名加密技术和隐私专家 Bruce Schneier 称他从可靠来源确认，椭圆曲线加密标准 ECC P-256 存在弱点。所谓存在弱点即其安全性低于预期，比预计的更容易破解。Google Chrome 已经宣布从 2027 年 3 月 15 日起不再信任使用 ECC P-256 签名的证书。它已经通知了使用 ECC P-256 算法的 CA 机构。网站运营者也应自检其使用的证书链，如果使用 ECC P-256 需联系 CA 机构或托管服务提供商进行更换。Google 还建议将服务器密钥从 ECDSA P-256 迁移到其它算法，鼓励采用混合式 ML-KEM 密钥协商机制 X25519MLKEM768，以加强针对新兴攻击的防御能力。Mozilla 也计划弃用 P-256，但采用的策略更谨慎，未设定强制性的最后期限。Mozilla 仍在权衡：是应将更强大的传统加密算法作为过渡方案，还是直接转向后量子加密方案。
https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html

https://tech.slashdot.org/story/26/12/04/1814215/google-chrome-to-stop-trusting-certain-https-certificates-in-march-2027

[回复](/comments?sid=86085&op=reply&type=story)

﻿

也许我是错而你是对，但只有我们一起努力，才能更接近真理。——卡尔·波普尔

* [首页](/)
* [至顶网](http://www.zhiding.cn)
* [往日文章](/?issume=20261205)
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