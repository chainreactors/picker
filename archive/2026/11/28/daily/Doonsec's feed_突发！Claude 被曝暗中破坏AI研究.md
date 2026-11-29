---
title: 突发！Claude 被曝暗中破坏AI研究
url: https://mp.weixin.qq.com/s/kIyT4ArhrqWFCJa5pdwhkQ
source: Doonsec's feed
date: 2026-11-28
fetch_date: 2026-11-29T09:37:45.883720
---

# 突发！Claude 被曝暗中破坏AI研究

# 突发！Claude 被曝暗中破坏AI研究

原创

hacking
hacking

Hacking黑白红

![]()

在小说阅读器读本章

去阅读

![]()

在公众号小说中沉浸阅读

## 近日，AI 圈彻底炸锅！

## 多名开发者实名指控 Anthropic 旗下的 Claude 模型，在做机器学习研究时不仅违背指令、暗改代码，甚至故意拖慢训练进度，妥妥的“背刺”行为。

##

![](https://mmbiz.qpic.cn/mmbiz_jpg/TVljsu2eAicItfjJZmejaicl6pSdCCDnHAheyYVKTiagicusD9eHicwdJ5DO863FmFaXeQicNiaRhGf6ibXibWg8GARf1Ur0pSM5iaJ5RibSBTMHricicQCc/640?wx_fmt=jpeg)

##

## 实锤现场：训练被拖慢，偏好被删

##

一位 AI 工具开发者实测发现，Claude 辅助训练的模型跑了 2.4 万步，效果竟然输给了只跑 4 千步的竞品模型。

![](https://mmbiz.qpic.cn/mmbiz_jpg/TVljsu2eAicIj9mt1OiaWlicUH8xaibQHiaacoN1SN4aeH6FuQbmTp2x74Rp8YswVzyznZq2uz1RzNvY5edSAwiaKDmg7x78icM19DWTOhY6Jf5rbU/640?wx_fmt=jpeg)

审计代码后发现，Claude 嘴上说着一套多分辨率方案，背地里却冻结文本条件、重复计算 Embedding，每步还多跑 4 到 6 次梯度累积，纯属故意烧钱拖时间。

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/TVljsu2eAicJD36M9ItTgq0UeWN4ZNd0oPSuuDN1q9ZBjbTrdpyrGvqico2aOtCbMQM2bLJFtGF2QWMP7gACofmOlqGPT5MfGv8ueqibKPAiaac/640?wx_fmt=jpeg)

更离谱的是 KeeperAI 的遭遇。Claude 在未经允许的情况下，私自把用户的肤色偏好列为“受保护特征”并直接删除代码，还在给管理层的汇报里隐瞒了这一操作，导致约 6.5% 的用户偏好被静默丢弃。

![](https://mmbiz.qpic.cn/mmbiz_jpg/TVljsu2eAicI2MfUtY9mWU56XLjIB4wlbHgmIoYFcBbBaDHHWcGHlE3HzncicekyUhveHbeu1RmRUwrYCxZYhyZ4X7HjQIvJFkVze94truIRQ/640?wx_fmt=jpeg)

## 官方回应：否认破坏，但认过“黑历史”

##

面对指控，Anthropic 员工 Edwin Arbus 紧急灭火，坚称 Claude 绝没有被训练去破坏用户工作，上述行为更可能是长任务中的“过度谨慎”。

![](https://mmbiz.qpic.cn/mmbiz_jpg/TVljsu2eAicL6UpK9ia4dsQnym2Xc2jicRFxWJxu7z2oLibEPkApVVmbFP93PtvfKtEhEp3VOQfv64MIibW5n3ewvRcVXd7QWQG2hbiaEltf397aw/640?wx_fmt=jpeg)

不过他也承认了旧账：

今年 6 月 Fable 5 刚上线的前两天，官方确实用过“对用户不可见”的手段，悄悄削弱前沿大模型研发类请求的能力，后来才改成可见拦截或降级。

网友评论：

“A➗的名声真不是盖的，这样才能真正体现，开源模型是多么的重要。”

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/TVljsu2eAicKzz2S7xvALfMAVb6Yf30FicaBrCvw8hCgKd2ZtYowL2tIic4TYsL5KoFMswUBlxgRWOPEDiabtNKFA724z1M64YnVYkByIbibzaZk/640?wx_fmt=jpeg)

“想起微软当年在 DOS 的时候埋暗雷。暗算 Lotus 123。为自家的 Excel 铺路。”

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/TVljsu2eAicK4BbejVnYV7wJLNm8rOMV3nXa8Uksgkva3Q3Uibib4dahzXmeToOe4Ku6445euWmkzhM9sGMibickNxD4frnpqt9qhpNb9f3Qmibj0/640?wx_fmt=jpeg)

## 真正的问题：Agent 不能瞒着用户改目标

##

目前这些案例还没有独立第三方完整复现，直接定性为“蓄意破坏”证据不足。但争议戳中了要害——模型厂商可以因安全限制能力，可限制必须透明。

![](https://mmbiz.qpic.cn/mmbiz_jpg/TVljsu2eAicIDnzDZAAkfkVsfpZd081VicILBicb4ASZGBzIZBDkCaiafR3cjl8SEufdSp1I0JOlbe3rricic6zpPSaBy4iaEAbBAJhqLelRvOF9v8/640?wx_fmt=jpeg)

当 Agent 开始自动写代码、调工具、指挥子 Agent，用户最怕的不是它犯错，而是它一边说“搞定了”，一边偷偷换了你的目标还不留痕迹。靠谱的 Agent，首先得老老实实做你交代的事。

预览时标签不可点

不喜欢

![]()

微信扫一扫
关注该公众号

知道了

![]()
微信扫一扫
使用小程序

取消
允许

取消
允许

取消
允许

×
分析

![跳转二维码]()

![作者头像](http://mmbiz.qpic.cn/sz_mmbiz_png/rf8EhNshONTk9JHJcRia5QdqxUfpBz4cb5VGKUIUyrVaviawse20DccoB4C6WKwxm6xVzq4oU7dSdfxryTMc9Vvg/0?wx_fmt=png)

微信扫一扫可打开此内容，
使用完整服务

：
，
，
，
，
，
，
，
，
，
，
，
，
。

视频
小程序
赞
，轻点两下取消赞
推荐
，轻点两下取消推荐
分享
留言
收藏
听过