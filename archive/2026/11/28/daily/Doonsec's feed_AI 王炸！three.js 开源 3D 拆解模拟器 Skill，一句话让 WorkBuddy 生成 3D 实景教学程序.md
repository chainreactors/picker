---
title: AI 王炸！three.js 开源 3D 拆解模拟器 Skill，一句话让 WorkBuddy 生成 3D 实景教学程序
url: https://mp.weixin.qq.com/s/FTfFbttSq3JuN-pWVGeyzQ
source: Doonsec's feed
date: 2026-11-28
fetch_date: 2026-11-29T09:38:15.577081
---

# AI 王炸！three.js 开源 3D 拆解模拟器 Skill，一句话让 WorkBuddy 生成 3D 实景教学程序

# AI 王炸！three.js 开源 3D 拆解模拟器 Skill，一句话让 WorkBuddy 生成 3D 实景教学程序

原创

.
.

IoT物联网技术

![]()

在小说阅读器读本章

去阅读

![]()

在公众号小说中沉浸阅读

![](https://mmbiz.qpic.cn/mmbiz_gif/0VE9kDxicLUhb57kqmMDicIdDDZgTxDCAcs56yxNg51CVQfBkMfwXh8X69ZQlib2f8B6QoVROGVFJvKbDPyNg7piaVpKzgURrnfEtqXj4ebBXbU/640?wx_fmt=gif&from=appmsg)

> 3D机械蝎子，可视化每条腿的舵机负载，能把那条钳子单独隔离、拆走

teardown 是 elvarofficial 开源的一套 3D 机械拆解模拟 Skill，底层基于 three.js 做 3D 渲染，音效用 Python 程序化生成，一个离线单 HTML 文件程序，浏览器打开就能用，不依赖第三方服务。 3D 机械设备实时运转，四周面板展示模拟数值，点按钮就能拆开正在工作的零件，默认进入自动导览巡游模式，还能用 FFmpeg 录成 60fps 带音效的 MP4 视频。

* 3D 模型，通过代码构建机械外观、零件结构和运动部件。
* 运动模拟，让关节、齿轮、活塞等部件按照预设的机械逻辑运行。
* 实时仪表，根据模拟状态更新转速、压力、角度等数据。
* 拆解交互，可以通过按钮隐藏、展开或者分离机械结构。
* 多角度观察，支持旋转视角、剖面观察以及透明结构展示。
* 自动导览，当没有用户操作时，模拟器还可以自动展示重点机械结构。

当你为 WorkBuddy 安装 teardown 技能后，就可以用一句话生成任何机器构建可运行的3D模型，带有实时仪表，并且每个部件都有一个按钮。

![](https://mmbiz.qpic.cn/sz_mmbiz_gif/0VE9kDxicLUgSCSd2dwqb5PyZNDKQtrY7PE1VuyHIeibCKPsbqbSa4XibpNPhvqw3jY3XicjEN0ssKFvbORom5ibbiaU4VNt6vlbjEdf5vlUUXicrc/640?wx_fmt=gif&from=appmsg)

> 机器蜜蜂，翅膀在扇，腹部的壳是打开着的，里面那串传动结构露在外面。

快速安装

![](https://mmbiz.qpic.cn/mmbiz_png/0VE9kDxicLUjhE4USj2ts07ibCr0VEvWbwMmKQtCs145ibT9Uea752BPhKahzpFaibYE7Q2Oxe2iapKUBm7mWxRI8a4LSOewGy2cZxRu42PbjPOw/640?wx_fmt=png&from=appmsg)

运行 teardown 需要你的电脑 Node.js 20 + 环境，如果要出视频则需要安装 ffmpeg组件，Python 3开发环境生成音效。

1. 给电脑安装 teardown 技能

```
npx skills add elvarofficial/teardown
```

2. 打开技能目录，安装依赖组件

```
npm install && npx playwright install chromium
```

3. 运行内置的一台 V8 四冲程发动机模拟器案例，验证开发环境是否安装正常

```
node sims/build.mjs v8-live
```

产物在 teardown-out/dist/ 下面，打开 v8-live.html 就是那台 V8引擎。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/0VE9kDxicLUjsowgEmZ7YWHcrNicYArpMicQ3F126ouwOXJb83yABLjP7kgsnITeia3KctXxRVxTibJ4MH4Mbyqg4FhsXF3GhrPNibP5xfkIx5Hias/640?wx_fmt=png&from=appmsg)

你可以调整发动机转速，比如提升至 2400 RPM，观察活塞、曲轴等部件的运动，将指定气缸切换为透明状态，查看气缸压力变化与实时曲线，切换观察角度，甚至慢速播放机械运动。

更多案例

![](https://mmbiz.qpic.cn/mmbiz_gif/0VE9kDxicLUhN5dzw7AVw5mrAjkfMPssiaDU79bnWWaeu38GQKU8bkYwBDNtWKS8MFqicFeib2Mb01035ibF3yRAPwbia7Fibbibceq7aSo3vkddU3E/640?wx_fmt=gif&from=appmsg)

![](https://mmbiz.qpic.cn/mmbiz_jpg/0VE9kDxicLUgX09gI7vib09VwTmvHJCpEdboYBAxFTPIhU3VicBhsjRRj73MY0arX78SyxTj1iaekjd8ghPUX7QN99rlmj9msYbmAmvd8z9zLicE/640?wx_fmt=jpeg)

自行车拆解：脚踏、牙盘、链条、飞轮、后轮五个部件，一键切换爬坡、平路、冲刺，拖动滑块调踩踏快慢，看车速和用力实时变化，盯住后轮上的红球，数一数踩 1 圈它转几圈。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/0VE9kDxicLUgfLh5icFNmhB9AlwkhXNcPaDLzctQJJhXTpF2sI4ibia9kp6Bicia4wXLr3G63znrD077k2dCfGJFzAys22QkkZWkqTzsvZv5GZ90c/640?wx_fmt=png&from=appmsg)

汽车的心脏四冲程发动机：吸气、压缩、做功、排气，活塞上下两趟，曲轴转两圈，只有一次真正在「出力」。

![](https://mmbiz.qpic.cn/mmbiz_png/0VE9kDxicLUia3OcmGwSzTsbNiaCewCQLkhMfvUdXibbqISC9dibVunxlLg6ibQ8QGBb3zgWDeiamzkAQkgEiaYTlMDS0AcPcGbpia4d11ECE4nFCcyA/640?wx_fmt=png&from=appmsg)

滑轮组受力分析：重物被绳子匀速吊起，三段绳子的张力箭头一样长，绳端拉出的距离是重物上升的三倍，面板上两个数字摆在一起，定滑轮动滑轮绕几圈能省多少力，一目了然。

写在最后

![](https://mmbiz.qpic.cn/mmbiz_png/0VE9kDxicLUgfILhVTHzx7KLCvYgWlWuRLlS5gYwibyqeUNzQ117D3MZCZ5zK1kMXE5XpQSIqqna4LXmnd4WtzRnYUdpnwpUZS4vsQIKYqvyg/640?wx_fmt=png&from=appmsg)

teardown 不是 CAD 建模软件，零件尺寸、关节、运动关系写在代码里，运行时算出来的。3D 机械模型没有尺寸公差，没有受力分析，也不能导出加工文件，如果需要工程图或精确计算时，请使用专业工具。如果要生成独有的新机器，需要先准备照片、剖面图或真实视频，对照着搭，还要检查零件有没有穿插、动作是否合理。

teardown 采用MIT协议在 GitHub 开源，包含三个部分：

* SKILL.md：一份写给 AI 看的说明书，告诉WorkBuddy怎么用代码建模、怎么定真实尺寸、怎么拆、怎么做视觉审查；
* 运行时工具包：把机器 + three.js + 字体打包成单个离线 HTML，用 Playwright 逐帧截图录成 60 fps 视频，用 Python 标准库合成音效；
* 3 台官方示例：V8 发动机、塞斯纳 337 起落架、Theo Jansen 的海滩怪兽（20 条腿的机械装置），每台都有"可交互 / 自动导览 / 录制"三个版本。

如果你正在 3D 教学演示项目，请移步GitHub 地址：  elvarofficial/teardown

---

点个关注 **🌟，精彩不迷路 ❤️**

**往期推荐**

☞[小赚3万元！全靠这套开源AIoT 企业物联网平台](https://mp.weixin.qq.com/s?__biz=MjM5OTA4MzA0MA==&mid=2454946282&idx=1&sn=ad676c8d5c0785c5915e5c96ba318d82&scene=21#wechat_redirect)

☞[开箱即用！国产开源30+AI视觉算法IoT智能物联网云平台](https://mp.weixin.qq.com/s?__biz=MjM5OTA4MzA0MA==&mid=2454941969&idx=1&sn=bd91e2bdae181e82774c394c0e709f4b&scene=21#wechat_redirect)

☞[国产开源Web 工业IoT组态软件，支持Modbus、OPC，支持拖拉拽](https://mp.weixin.qq.com/s?__biz=MjM5OTA4MzA0MA==&mid=2454941531&idx=1&sn=dce5163565601e80d153821745715745&scene=21#wechat_redirect)

☞[源码交付，7天完成国产信创部署智慧工地方案](https://mp.weixin.qq.com/s?__biz=MjM5OTA4MzA0MA==&mid=2454940216&idx=1&sn=316b42125f746e16289fe04031496b10&scene=21#wechat_redirect)

☞[5万元斩杀线！ 一网统飞无人机AI巡检平台](https://mp.weixin.qq.com/s?__biz=MjM5OTA4MzA0MA==&mid=2454945550&idx=1&sn=403e8d5bad8c53ff1b7514a5e1146255&scene=21#wechat_redirect)

☞[上班摸鱼， 树莓派DIY智能 AI 视频算法监控老板行踪](https://mp.weixin.qq.com/s?__biz=MjM5OTA4MzA0MA==&mid=2454932745&idx=1&sn=532fc401409718148a07b35002c40b98&scene=21#wechat_redirect)

☞[免费开源，千知AI知识图谱平台，支持DeepSeek、Qwen](https://mp.weixin.qq.com/s?__biz=MjM5OTA4MzA0MA==&mid=2454944463&idx=1&sn=879157ebcc69d371ad87aa3816db7bc7&scene=21#wechat_redirect)

☞[信创部署，源码交付！县域低空经济无人机 AI 巡检平台](https://mp.weixin.qq.com/s?__biz=MjM5OTA4MzA0MA==&mid=2454944340&idx=1&sn=0bd578639500191483b4c76cc9083052&scene=21#wechat_redirect)

☞[智慧农业大爆发：AI+物联网+区块链重构“天空地”一体化监测](https://mp.weixin.qq.com/s?__biz=MjM5OTA4MzA0MA==&mid=2454944207&idx=1&sn=27aba015734707013b311674825c37cc&scene=21#wechat_redirect)

☞[一站式AIoT视频聚合平台，适配国标28181和国密35114协议](https://mp.weixin.qq.com/s?__biz=MjM5OTA4MzA0MA==&mid=2454946211&idx=1&sn=0072cf454ac83d98adb64c5767e58901&scene=21#wechat_redirect)

☞[“空中奇兵”无人机多光谱罂粟巡查平台，识别出苗期、花期、果期](https://mp.weixin.qq.com/s?__biz=MjM5OTA4MzA0MA==&mid=2454946024&idx=1&sn=6b7d30937351bcce27a0d930c5727726&scene=21#wechat_redirect)

**免责声明：**本公众号所发布的内容来源于互联网，我们会尊重并维护原作者的权益。由于信息来源众多，若文章内容出现版权问题，或文中使用的图片、资料、下载链接等，如涉及侵权，请及时告知，我们将尽快处理。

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

![作者头像](http://mmbiz.qpic.cn/mmbiz_png/tnMEWNbfO5dAnL0wnu7VicnmWCziaZr42icK2RbNCTV6KezOBgYPIZc7hiaZiaTaUnPZzwShBn7FXicr96iamdc0kKPYw/0?wx_fmt=png)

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