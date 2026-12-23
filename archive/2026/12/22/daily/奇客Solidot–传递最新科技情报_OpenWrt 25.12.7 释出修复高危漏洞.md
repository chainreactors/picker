---
title: OpenWrt 25.12.7 释出修复高危漏洞
url: https://www.solidot.org/story?sid=86228
source: 奇客Solidot–传递最新科技情报
date: 2026-12-22
fetch_date: 2026-12-23T08:01:58.244856
---

# OpenWrt 25.12.7 释出修复高危漏洞

* 至顶科技：
* [至顶网](https://www.zhiding.cn/ "至顶网")
* [科技行者](https://www.techwalker.com/ "科技行者")
* [Solidot](https://www.solidot.org/ "Solidot")

[登录](/login) [注册](/register)

* 文章

  [往日文章](/?issue=20261222)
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

**本文已被查看 3904 次**

## OpenWrt 25.12.7 释出修复高危漏洞

[![安全](https://icon.solidot.org/images/topics/topicsecurity.png?123)](/search?tid=100 "安全")

[Edwards](/~Edwards) (42866)发表于 2026年12月22日 14时24分 星期二 [新浪微博分享](//service.weibo.com/share/share.php?url=//www.solidot.org/story?sid=86228&appkey=1370085986&title=OpenWrt%2025.12.7%20%E9%87%8A%E5%87%BA%E4%BF%AE%E5%A4%8D%E9%AB%98%E5%8D%B1%E6%BC%8F%E6%B4%9E "新浪微博分享")
![](https://icon.solidot.org/images/a7c7.png)

**来自海底两万里**

面向路由器的发行版项目 OpenWrt  释出了 v25.12.7，该版本修复了多个安全问题，其中包括一个高危漏洞。该漏洞位于 uHTTPd web server 中，允许任何能访问 Web 界面的人无需身份验证以 root 权限执行命令。OpenWrt 的默认防火墙设置会阻止从 WAN 访问 uHTTPd，但任何能访问 LAN 或其它可连接至该 Web 界面的网络用户以 root 权限执行命令。开发者建议用户尽快更新。
https://lists.openwrt.org/pipermail/openwrt-announce/2026-December/000092.html

[回复](/comments?sid=86228&op=reply&type=story)

﻿

实现明天理想的唯一障碍是今天的疑虑。

* [首页](/)
* [至顶网](http://www.zhiding.cn)
* [往日文章](/?issume=20261222)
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