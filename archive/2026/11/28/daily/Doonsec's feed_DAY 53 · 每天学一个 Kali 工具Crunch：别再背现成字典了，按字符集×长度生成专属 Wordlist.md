---
title: DAY 53 · 每天学一个 Kali 工具Crunch：别再背现成字典了，按字符集×长度生成专属 Wordlist
url: https://mp.weixin.qq.com/s/Jj2NnJI7rUzdQSTcc6BwTA
source: Doonsec's feed
date: 2026-11-28
fetch_date: 2026-11-29T09:40:22.979732
---

# DAY 53 · 每天学一个 Kali 工具Crunch：别再背现成字典了，按字符集×长度生成专属 Wordlist

# DAY 53 · 每天学一个 Kali 工具Crunch：别再背现成字典了，按字符集×长度生成专属 Wordlist

原创

0day收割机
0day收割机

0day收割机

![]()

在小说阅读器读本章

去阅读

![]()

在公众号小说中沉浸阅读

DAY 53 · 每天学一个 Kali 工具

# Crunch：别再背现成字典了，按字符集×长度生成专属 Wordlist

**🧩 一句话认识 Crunch：**一个**字典生成器**——给定字符集和最小/最大长度，它把字符做**组合与排列**，批量产出候选字符串。支持大小写、数字、符号分别控制，甚至 Unicode；既能生成"所有可能"，也能用模式锁定"固定前缀 + 可变后缀"。**通用字典治广，Crunch 治准。**
Kali 版本 3.6 ｜ arch: any ｜ 仅 84 KB ｜ 依赖 libc6 ｜ 分类 Password Profiling & Wordlists / Credential Access ｜ default 元包自带

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/ZrTsB3aQgWBvo9cotAKLdic5icibFDyfXjddkDjnv9OVjnO5JnPibPLJtc6f9EZoROL6HygB0gR75sfzA1FTVb5jJQc3AXqOIdcGWUseTAVCdo8/640?wx_fmt=jpeg)

## 写在前面：先建模，再生成

目录爆破猜的是路径，口令审计猜的是口令，两者都离不开字典。但现成字典（rockyou、SecLists）追求"广"，面对一个有规律的目标，海量候选里可能只有极小一部分有意义。Crunch 的思路反过来：**先分析目标可能遵循的模式，再按模式造字典**——公司名 + 年份 + 四位数字、固定前缀 + 手机号尾号，这类候选用通用字典反而容易漏。

## 一、Crunch 是什么

*"Crunch is a wordlist generator where you can specify a standard character set or any set of characters to be used in generating the wordlists. The wordlists are created through combination and permutation of a set of characters."*
译：指定标准或自定义字符集来生成 Wordlist；候选字符串由字符集的组合与排列产生。

|  |  |
| --- | --- |
| 基本语法 | `crunch <min-len> <max-len> [charset] [options]` |
| 安装 | `sudo apt install crunch` （84 KB，依赖 libc6） |
| 字符集顺序 | 命令行字符集必须按**小写 → 大写 → 数字 → 符号**排列；未使用的类型用 `+` 占位 |
| 输出方式 | 直接打印到屏幕、`-o` 写文件、或管道直送另一个程序 |
| 上游 | SourceForge：crunch-wordlist；Debian 源码：salsa.debian.org/debian/crunch |

## 二、核心原理：N 个字符，长度 L，就是 Nᴸ 种可能

Kali 官方示例：用 16 个十六进制字符生成长度 6 的字典。

```
crunch 6 6 0123456789abcdef -o 6chars.txt
```

官方输出：**117,440,512 bytes、16,777,216 行**。数学也对得上：16⁶ = 16,777,216；每行 6 字符 + 换行 = 7 字节，乘起来正好 117,440,512 字节。注意默认是**组合**（字符可重复，aaaa 也合法）；`-p` 才是**无重复排列**（abc 只有 6 种）。把 N 或 L 调大一点，体积就指数级膨胀：

| 字符集（N） | 长度 L | 候选数 / 体积估算 |
| --- | --- | --- |
| 小写字母（26） | 4 | 456,976 行 ≈ 2.3 MB |
| 十六进制 0-9a-f（16） | 6 | 16,777,216 行 ≈ 117.4 MB |
| 小写+数字（36） | 5 | 60,466,176 行 ≈ 362.8 MB |
| 小写+数字（36） | 6 | **2,176,782,336 行 ≈ 15.2 GB** |

![](https://mmbiz.qpic.cn/mmbiz_jpg/ZrTsB3aQgWAvicftf3jgeicyfQmPbvR4Ts7USobEtlhoOVZA1CKN6eicGTfHW14DEF6cSoA1dHMaktp12qBcibU0FzLNArc4VzGbtH3iaBdR8mJM/640?wx_fmt=jpeg)

体积按"每行长度 + 1 字节换行"十进制估算。**生成之前先算 Nᴸ**，否则磁盘先崩，工具还没跑完。

## 三、模式：固定部分写死，可变部分用占位符

![](https://mmbiz.qpic.cn/mmbiz_jpg/ZrTsB3aQgWD3uKpV3bKB8kA6N1chgWKEI1f3iae1ziber3vZbpHVpPTCzTmxrtzNJvQfiauHHUL1oC4oFH5khzdTDZicZwZU4dtZbVCCxOmAbKE/640?wx_fmt=jpeg)

@ 小写, 大写% 数字^ 符号

用 `-t` 定义模式：占位符位置变化，其他字符原样保留。例如固定前缀 Lab + 4 位数字，只有 10⁴ = 10,000 个候选，而不是把 8 位全字符集跑一遍：

```
# 固定 Lab + 4 位数字：10,000 行
crunch 8 8 -t Lab%%%% -o lab-pin.txt

# 固定 Pass + 4 位小写：456,976 行
crunch 8 8 -t Pass@@@@ -o pass8.txt
```

如果口令本身含 `@` 等占位符字符，用 `-l` 指定哪些位置按字面处理（长度须与模式一致）。这就是"精准造字典"的核心：**把已知信息变成约束，把未知部分留给组合**。

## 四、实战流程：生成 → 分卷/压缩 → 喂给工具

```
# 1) 生成 6–8 位小写字母候选
crunch 6 8 abcdefghijklmnopqrstuvwxyz -o lower6-8.txt

# 2) 36 字符集、固定 4 位（约 8.4 MB），按 5 MB 分卷并 gzip
crunch 4 4 abcdefghijklmnopqrstuvwxyz0123456789 -b 5mb -o START -z gzip

# 3) 不落盘，管道直送（官方语法，目标换成实验环境）
crunch 2 4 abcdefghijklmnopqrstuvwxyz | aircrack-ng lab.cap -e LabSSID -w-
```

三个工程细节：`-b` 按文件大小分卷、`-c` 按行数分卷（须配合 `-o START`）；`-z` 支持 gzip/bzip2/lzma/7z；大任务中断后用原命令加 `-r` 续跑（若原来有 `-s`，续跑前去掉）。生成前它会显示体积与行数，并**等待 3 秒**让你有机会 Ctrl-C 刹车。

## 五、进阶参数：把"所有可能"再缩小

|  |  |
| --- | --- |
| -p / -q | 无重复字符的排列；-q 从文件读入再排列。官方例子：abc 默认 3⁴=81，-p 只有 3!=6 个 |
| -f charset.lst | 按名字调用预定义字符集，如 mixalpha-numeric-all-space |
| -d 2@ | 限制同类字符最多连续重复 2 次，例如排除 aaa；还有 -d 3% 限制数字 |
| -s / -e / -r | 指定起点 / 提前停止 / 断点续跑，适合长任务分段执行 |
| -i | 反转变化顺序，让第一个字符变化最快，方便并行切片 |
| Unicode | 支持 Unicode 字符集（man page 示例含日文假名），不局限于 ASCII |

## 六、冷静视角：候选多 ≠ 命中率高

Crunch 只负责"生成"，不负责"判断"。没有目标模型时，盲目跑 36⁶ 往往不如一份高质量通用字典；有明确规律时，它才能把搜索空间压到刀尖上。真正决定效率的是**情报质量**：你知道目标是"姓名拼音 + 生日"，还是完全随机？前者用 Crunch，后者先做口令策略审计。磁盘、内存、后续爆破速率也要一起算，别让造字典本身变成事故。

**⚖️ 合规提醒：**Crunch 本身是中立生成器，但用它构造候选去猜测他人口令可能触犯《网络安全法》与《刑法》第 285、286 条。仅限**自有系统、书面授权口令审计、CTF 或隔离实验环境**；控制速率、保留审计记录，不拿真实第三方服务做压力测试。本文命令目标均为实验占位。

## 七、写在最后

一句话记住 Crunch：**先建模，再生成；先算量，再动手**。三条建议：**一**，生成前手算 Nᴸ 和磁盘占用；**二**，能用固定前后缀、`-t` 模式、`-d` 约束缩小空间，就别全字符集硬跑；**三**，小规模先验证候选质量，再放大任务。

如果今天这篇帮到了你，欢迎**点赞、在看、转发**给同样在学安全的朋友。

🛡️ 关注我，每天学一个 Kali 工具

从入门到实战，一天一个工具，建立你的 Kali 工具箱
配套原理拆解 + 实战闭环 + 合规提醒，让你学得会、用得上、不踩线

**参考来源：**
· Kali 官方工具页：https://www.kali.org/tools/crunch/
· Debian man page：https://manpages.debian.org/bookworm/crunch/crunch.1.en.html
· 上游项目：https://sourceforge.net/projects/crunch-wordlist/
说明：官方页与 GitHub 镜像均无可用截图资产，本期配图为自制示意；组合数与体积按字符集基数、长度及换行字节实算；所有口令相关命令仅用于授权/实验环境。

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

![作者头像](http://mmbiz.qpic.cn/mmbiz_png/MtjOicQLUtFg3CRl5wFA4loxN8krcYMpuzNjcVibkricNCB4GC9k3ib6UQLsf2RIuOcJFHT568lSjAqz8ze0oMAgxw/0?wx_fmt=png)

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