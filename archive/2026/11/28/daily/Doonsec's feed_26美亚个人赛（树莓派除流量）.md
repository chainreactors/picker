---
title: 26美亚个人赛（树莓派除流量）
url: https://mp.weixin.qq.com/s/V07exA_mIdWg9G67Rvf_xQ
source: Doonsec's feed
date: 2026-11-28
fetch_date: 2026-11-29T09:38:12.483201
---

# 26美亚个人赛（树莓派除流量）

# 26美亚个人赛（树莓派除流量）

原创

T1mM9
T1mM9

t1mM9的笔记

![]()

在小说阅读器读本章

去阅读

![]()

在公众号小说中沉浸阅读

# 26美亚个人赛（树莓派除流量）

# 【第 72 题】 类型:4 分值:1请根据镜像文件 WKH-02 回答以下问题:该操作系统系统配置的主机名是什么？（答案格式:仅填写小写英文、数字和连字符，例如:my-device1）

后面的题目都是基于两台树莓派，其实就是两台电脑。

![image](https://mmbiz.qpic.cn/sz_mmbiz_png/qiaeUjFPNA8yTaXQQZoqvpI8EQib47vBkQ5ucAWqH7QFsJRKFrEiaBfvqPO0cibjJqTFOusE4QVMaKhy2miatcOD88LrGZp8ibTc1QBGZXBCfGDx8/640?wx_fmt=png&from=appmsg)

kali-raspberrypi

# 【第 73 题】 类型:4 分值:1请根据镜像文件 WKH-02 回答以下问题:该设备所安装的 Kali Linux 操作系统发行版本号是什么？（答案格式:请填写版本号，例如:2025.2）

2026.1

# 【第 74 题】 类型:4 分值:2请根据镜像文件 WKH-02 回答以下问题:根据该系统的本地用户账号配置，用户 kali 所属的主用户组标识符（Primary GID）是什么？（答案格式:仅填写阿拉伯数字）

![image](https://mmbiz.qpic.cn/mmbiz_png/qiaeUjFPNA8zYZOwG65fS19oGyzllkySJwzMRdWOicnyEuRZjQ4442UibpBp2KDuEm0Yficib3ajFIxRzT2nFh6tl8vDBCJ8pcvgiaqIjfJ1ZiaPG4/640?wx_fmt=png&from=appmsg)

1003

# 【第 75 题】 类型:4 分值:2请根据镜像文件 WKH-02 回答以下问题:该系统所设置时区的 UTC 偏移量是多少？（答案格式:请使用大写英文并按“UTC±数字”格式作答；零时区须使用“UTC+0”，例如:UTC+8 或 UTC-5）

这里不知道为什么，超级取证大师没有直接解析出来，我们可以到`/etc/localtime`中查找，这是linux时区信息默认存储的位置。这里通常会存放两种形式的内容，第一种是链接，这种情况我们只用去链接指向的位置查看就行了。第二种是二进制时区数据，可以和`/usr/share/zoneinfo`或者`/etc/timezone`（可能不存在）存放的数据对比一下。

![image](https://mmbiz.qpic.cn/sz_mmbiz_png/qiaeUjFPNA8xias7waYIdSLJZzUorF5KtXIIkNNY8vpSXW2Mzo9ZBY23Yq8drQmEIm76uTEPeklPfECxVjvNc8fZH2PZuanibcAwwJeVRjftuw/640?wx_fmt=png&from=appmsg)

![image](https://mmbiz.qpic.cn/sz_mmbiz_png/qiaeUjFPNA8zI5TCcw4ZCL8gF6duyjkcicYcLqOsQNsXt51P0ESUuiakrOAJCPqEibtrMgGkZF89BLE9OKJfyRr4vS3MOTfDiaUp8Iz2JkEa8btU/640?wx_fmt=png&from=appmsg)

UTC0

# 【第 76 题】 类型:4 分值:1请根据镜像文件 WKH-02 回答以下问题:根据即时保存的记录(/home/kali/live preservation/)，无线网络接口 wlan0 获取的 IPv4 地址是什么？（答案格式:请按标准 IPv4 地址格式作答，例如:192.168.1.1）

题目里提供了提示，要我们去这个目录底下找。再这个目录中很明显发现`ip_config.txt`这个文件，应该是把命令行的结果存储在了这里。![image](https://mmbiz.qpic.cn/mmbiz_png/qiaeUjFPNA8w6JwNgADia990JK8bUNjJoQpf5wD3tSBwXiaCDNhNgA0OCwHLibv7688Lw81pGLubwKFJNxkU0c4jpGSlvztr3JL5pHr80SAqCzo/640?wx_fmt=png&from=appmsg)

![image](https://mmbiz.qpic.cn/sz_mmbiz_png/qiaeUjFPNA8xoalLdFsQhpoNuicxkC5gRe0hYZiaTNJqtPMDS81N1ibQYpT42ibxx36sq9qJbUXu2EZZvM1fGLYOfK1icEGUkljKXrWnwqib0ghSxg/640?wx_fmt=png&from=appmsg)

192.168.68.75

# 【第 77 题】 类型:4 分值:2请根据镜像文件 WKH-02 回答以下问题:根据用户目录中保存的温度监控记录，该系统记录的最高 CPU 温度是多少？（答案格式:仅填写摄氏温度数值，无需添加单位，例如:42.5）

在`/home/kali`也就是用户目录底下，很明显发现了`temp_log.txt`这个文件，打开查看一下就发现了答案。

![image](https://mmbiz.qpic.cn/mmbiz_png/qiaeUjFPNA8yeBwTsbIG9eSlDF8HlGwiaRbKpX8vpEHYhNfFy7oGVAbynnPGLicSdzIIbAs2lCgK5MW3M2C3xyJ2gBN8BFG3sq5sNJ8LWt2Rtk/640?wx_fmt=png&from=appmsg)

46.6

# 【第 78 题】 类型:0 分值:2请根据镜像文件 WKH-02 回答以下问题:Johnny 使用哪个树莓派专用核心状态诊断命令（Command）记录 CPU 温度？A. sensorsB. rpi-eeprom-updateC. vcgencmdD. hardinfoE. lshw

我直接去`bash_history`中找命令，直接搜索，发现就命中了c选项。

![image](https://mmbiz.qpic.cn/sz_mmbiz_png/qiaeUjFPNA8ym12X6SXKEKP7S8ntB2Ciaic1faa4Ib8ZarY2Biaz08Iam8JnhgIoich6LVH3ESBAkhd69hjxOjmUX0XJicqfm0IR9loODhkwdboUo/640?wx_fmt=png&from=appmsg)

![image](https://mmbiz.qpic.cn/sz_mmbiz_png/qiaeUjFPNA8x8XI0MBblMmK2iczbEXZQV2uYEzT4TNSWJ8zJm5jPVlS1JAcF5nQnycSa3onFhEfTbC0WicNLYuy36lWEKLPmxgqeicmtb2OYvFA/640?wx_fmt=png&from=appmsg)

C

# 【第 79 题】 类型:4 分值:2请根据镜像文件 WKH-02 回答以下问题:根据系统内核检测记录，该树莓派主板的硬件修订版本号（Hardware Revision）是什么？（答案格式:请按日志中的原始格式作答，例如:Rev 1.0）

这里题目也有提示：内核检测记录。于是我们就要去这个内核检测记录中找。内核检测记录存放在`/var/log/kern.log`或者`/var/log/sylog的kernel:`中。它通常记录了电脑启动之后，识别到了什么内核，什么主板，什么硬件设备。运行之后，插拔硬件设备，挂载错误也会记录。

在这道题目中，找到这两个log之后，我们可以直接搜索machine model或者rev应该也可以，就能看到树莓派的版本信息了。

![image](https://mmbiz.qpic.cn/sz_mmbiz_png/qiaeUjFPNA8wicNBsOH8upMWTKjvhMGicBahlvyXVNscQEqO1WnP9TgbHJsdEH8Rzh8zcYLYmS1Zj8PW4J8Y9KWtR5GDbWibUGlicWuaY0SKB7d0/640?wx_fmt=png&from=appmsg)

![image](https://mmbiz.qpic.cn/mmbiz_png/qiaeUjFPNA8ys3w8TehXpXKIOgIU0pWkxHKftJArc0cNB3qicENwvNGrs6VPGmjQyVQDNKPWPOTJpRaXOoRMFovGYEr4QdTjTKIybNARQ4UG4/640?wx_fmt=png&from=appmsg)

Rev 1.1

# 【第 80 题】 类型:4 分值:3请根据镜像文件 WKH-02 回答以下问题:本地用户账号 kali 的登录密码哈希使用哪种算法生成？（答案格式:仅填写小写英文字母和阿拉伯数字，不使用连字符、空格或其他符号，例如:sha512 或 md5。）

`/etc/shadow`中存放了和密码相关的信息，它的存储结构是：`用户名:$密码的加密方式对应的数字或者字母$salt$password:修改事件（从1970-01-01开始计算，单位是天）:修改密码后多少天可以再次修改:密码有效期:密码到期前多少天提醒:密码过期后的停用等待期:账户到期时间:保留`

![image](https://mmbiz.qpic.cn/mmbiz_png/qiaeUjFPNA8zXwMDv6dDtwrvR6lNrbsEG2AknVF6gKJRGmzibCxOEkhH6sKUjNztnSEehWbeHdKCkvtAibADh7P3crhsTgJiczxfyKyNNy5ibicvU/640?wx_fmt=png&from=appmsg)

5对应sha-256-crypt

SHA-256-crypt

# 【第 81 题】 类型:4 分值:4调查显示，WONG KaHo 曾在 另一涉案人员Johnny 的指导下实施网络攻击。请根据镜像文件 WKH-02 回答以下问题:根据即时保存的记录(/home/kali/live preservation/)及相关日志记录， WONG KaHo 于 2026年8月6日上午 11 时 12 分(UTC+8)锁定并准备实施攻击的目标无线网络基本服务集标识符（BSSID）是什么？（答案格式:请使用大写英文字母、阿拉伯数字和冒号组成的格式作答，例如:AA:BB:CC:11:22:33）

一种非常不严谨的做法：在命令行记录中发现`sudo aireplay-ng --deauth 0 -a xxxxxxxx --ignore-negative-one wlan1mon`，看到出现了多次就直接说被攻击的BSSID就是它了。

虽然这样确实很不严谨，但是通过这一行命令，我们还是能知道很多信息：

我们简单把aireplay当成应该攻击的工具就行，`--deauth 0`的意思是尝试持续发送 **Deauthentication（解除认证）帧**，目的是让已连上 Wi‑Fi 的客户端断开。`--ignore-negative-one`简单来说是防止报错用的，`wlan1mon`是用来发送伪造的物理接口。

`wlan1mon`又是哪个接口呢？我们可以通过前面的命令可以知道：这个人用`airmon-ng start wlan1`让无线网卡 `wlan1` 进入 **Monitor（监听）模式**。

题目做到这里，再结合案情，我们就能理解嫌疑人载干什么了，嫌疑人是想通过让连上某个特定网络的人断开连接，再让他们重新连接到伪造的网络中，通过修改dns返回报文让受害者访问一个钓鱼网站之类的网站。

回到题目上，既然知道了攻击流程，再结合题目给的具体时间，我们可以去`/root/terminal-logs`目录底下，相当于存放某个时间命令行出现的命令和结果。

![image](https://mmbiz.qpic.cn/sz_mmbiz_png/qiaeUjFPNA8xvkdReJBKYoVsbSOMo7zhFu33xgRkxIMibfibjK0pxRSMAmSTJtb5V6F8iaCc5eMGibpYIYMjUQCc2leL5ZJ8iaxeEyzfsGtGZMhqE/640?wx_fmt=png&from=appmsg)

![image](https://mmbiz.qpic.cn/sz_mmbiz_png/qiaeUjFPNA8x411lKrvf3vDib5QRuq9bLicIPDHtaZwukBfmvWsfrrxMSlv9KY1HWRToufch00k3mEKlqyUsauGYsf1pq5lDZkibCrVCpc7vC88/640?wx_fmt=png&from=appmsg)

打开这个日志，查看命令不难找到答案。

![image](https://mmbiz.qpic.cn/mmbiz_png/qiaeUjFPNA8zNCRAIianOm7Pq7m6aK8VCVpgHibXWd9HOicNPqfo4uU1CAvRvQsUFsMm2SEjY1g3icqp4CObckgcp6vOkuKnCHT8TicEzRKS3XaIE/640?wx_fmt=png&from=appmsg)

7c:f1:7e:51:69:82

# 【第 82 题】 类型:0 分值:3请根据镜像文件 WKH-02 回答以下问题:取证人员分析 WONG KaHo 在 另一涉案人员Johnny 指导下保存的外接无线网卡环境扫描日志。根据即时保存的记录(/home/kali/live preservation/)及相关日志记录，当时设备周边所捕获到的无线接入点（AP），包含以下哪些认证方式（Authentication Types）？i. PSK（Pre-Shared Key）ii. SAE（Simultaneous Authentication of Equals）iii. MGT（WPA Enterprise／802.1X Management）iv. OPN（Open／无加密认证）A. 仅有 i、ivB. 仅有 i、iiC. 仅有 i、ii、iiiD. 仅有 ii、iii、ivE. i、ii、iii、iv 全部包含

先查看输入的命令，注意`airodump-ng wlan1mon`能显示探测到的ap。

![image](https://mmbiz.qpic.cn/mmbiz_png/qiaeUjFPNA8xCrCqS6ALCcB5qAuGsenBiaCguPLSLjk0RZUUAYhBDQJKzia6gu4pZicSxDOhsXKO4MIugY6nWIeqnpQ34rXmEqh2ibOmllfy2EDc/640?wx_fmt=png&from=appmsg)

这里在用户的目录中发现了wlan1mom，根据这个名字可以推测应该是某条输入命令的结果。

![image](https://mmbiz.qpic.cn/mmbiz_png/qiaeUjFPNA8w43viaGK4aLkPkeqxd3s352qibsqbJkjbI7paRtrAhIASjF0LRyVq9NL4qREAtoOQw1CMjKkUfUdt5VbFb5n4DE5icibehIGYoLicI/640?wx_fmt=png&from=appmsg)

根据这个文件，把几个选项搜索一下，就能找到答案。

C

# 【第 83 题】 类型:4 分值:2承接前述无线网络攻击调查，WONG KaHo 锁定的主要目标无线接入点（AP）的无线网络基本服务集标识符（BSSID）为 7C:F1:7E:51:69:82。请根据镜像文件 WKH-02 回答以下问题:根据其用户主目录中保存的无线扫描记录，该目标无线网络采用的加密协议（Encryption Protocol／ENC）是什么？（答案格式:请填写大写英文字母和数字，例如:WPA）

还是在上一题的同一个文件中。

![image](https://mmbiz.qpic.cn/sz_mmbiz_png/qiaeUjFPNA8w3LqEZOYI5G2kmibtLXibMmLwKAkFrVv5wibAxCAicXTMHWH24GCz55nmK9Xia34p4EjiaymtWfFHNkDVGExVHvEz3VYicA55kQOq8SY/640?wx_fmt=png&from=appmsg)

WPA2

# 【第 84 题】 类型:4 分值:2请根据镜像文件 WKH-02 回答以下问题:根据保存的日志，目标无线网络（SSID 为“tronic”）实际工作所使用的无线信道（Channel / CH）是多少？（答案格式:仅填写阿拉伯数字，例如:6）

![image](https://mmbiz.qpic.cn/sz_mmbiz_png/qiaeUjFPNA8xt2pE12icBtxVib8tthvuRDL7JveQwBNv3aMRpxLWxDz4INdACTEahprSRUaVb6yXYxokU2ZyCCExBEKUW7Zq8Tj1b0l3cMtyL0/640?wx_fmt=png&from=appmsg)

![image](https://mmbiz.qpic.cn/mmbiz_png/qiaeUjFPNA8zzu79L16lHHPGYzOxia15PYUQ23GBNhXM8atcicVQWZicibukQkjPsiam3IfBvuvDwO6DPHouRSXOBYtggQGicj1vEicHriaBewVHdMfs/640?wx_fmt=png&from=appmsg)

10

# 【第 85 题】 类型:4 分值:4请根据镜像文件 WKH-02 回答以下问题:取证人员发现 WONG KaHo 曾在用户主目录中下载 Wi-Fi 攻击工具。根据相关记录，该攻击工具项目首次从远程仓库克隆到本地的日期是什么？（答案格式:请以 YYYY-MM-DD 格式作答，例如:2026-01-15）

先找到这个攻击工具，这个攻击工具不难找，比较整个目录中就这一个，我一开始是根据目录创建时间判断，但是不太严谨。

![image](https://mmbiz.qpic.cn/sz_mmbiz_png/qiaeUjFPNA8ycLCdqwSE3Hn6VsSZghRv1SLCUsjCebgfDvU5RpBqxgtXQgnoeMnzpCvI8EcQadhDIO3bq1UmaIzib1VleG2g3GVEyxZ9GRXt8/640?wx_fmt=png&from=appmsg)

2026-08-03

之后看到这个目录中有git，于是根据`/.git/HEAD`可以找到时间戳。

![image](https://mmbiz.qpic.cn/sz_mmbiz_png...