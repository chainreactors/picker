---
title: 采用泛杂凑函数的消息鉴别码机制Poly1305
url: https://mp.weixin.qq.com/s/QwgTrjtMdjlkmGN9QdQmtA
source: Doonsec's feed
date: 2026-11-28
fetch_date: 2026-11-29T09:37:48.311116
---

# 采用泛杂凑函数的消息鉴别码机制Poly1305

# 采用泛杂凑函数的消息鉴别码机制Poly1305

原创

利刃信安
利刃信安

利刃信安

![]()

在小说阅读器读本章

去阅读

![]()

在公众号小说中沉浸阅读

采用泛杂凑函数的消息鉴别码机制Poly1305

一、什么是Poly1305？

Poly1305是一种基于多项式杂凑的MAC算法：使用一个256比特主密钥K（其中22个比特按规范置零）和一个128比特临时值N，可处理任意字节长度的消息，生成128比特的MAC。杂凑密钥KH用于多项式运算，加密密钥KE用于以SM4处理临时值N。

Poly1305是一个MAC算法,它使用一个256比特的密钥K(其中有22比特设为零)和一个128比特的临时值N。

该算法可以处理任意字节长度l的消息,生成128比特的MAC。

输入的消息应包含整数倍个字节,也就是说消息的比特长度应该是8的整数倍。

二、要求

使用Poly1305无须协商任何额外参数。

三、密钥预处理

长度为32的字节主密钥K具有特殊的格式,个别的比特位应为零。

这些比特位包括:

———K[3],K[7],K[11],K[15]的最高4个比特位。

———K[4],K[8],K[12]的最低2个比特位。

主密钥（长度为32字节的比特串）之后直接分割成一个杂凑密钥（长度为16字节的比特串）和一个加密密钥（长度为16字节的比特串）。

主密钥K直接分割为16字节杂凑密钥KH与16字节加密密钥KE。KH满足22个零比特约束（K[3]、K[7]、K[11]、K[15]的最高4位，K[4]、K[8]、K[12]的最低2位为零）。

四、消息预处理

![](https://mmbiz.qpic.cn/mmbiz_png/ZaibroIiatwe19V0ehumkErmgicU7ZSy67icpg7BVlWIHiblAkncF6c4rFSXiaKkHJibImvZWNylMMDQ9pcrVg1kyk6FZicRgYCM2TzkngW3jTcb5uo/640?wx_fmt=png)

消息按16字节分组；每个整块在最高位之上追加一个1比特（即加2128），末块不足16字节则加28r（r为末块字节数），从而构成17字节以内的整数ci。

五、消息杂凑

![](https://mmbiz.qpic.cn/mmbiz_png/ZaibroIiatwe1okt3WbAKpzxkYhJKNt5icAc3mQdtalVicRMp4QyrNvb67sj36bpp4ib3ZH1xjZ0M6icibIzmOmtFBMjABQDib82TY2ibTbp9a5wCluQ/640?wx_fmt=png)

以Horner递推Ai = (Ai−1 + ci)·r mod p 等价计算多项式，最后取低128比特作为杂凑值H。本计算器同时给出展开式与逐块累加。

六、终止化操作

利用分组密码算法对消息进行加密。

S=Enc(KE,N）

s=octetstr2uint(S)

mac=(H + s) mod 2128

MAC=uint2octetstr(mac,16)

用SM4以KE为密钥加密临时值N得S，把S解释为整数s，与H相加后取低128比特，再按小端转回16字节即得MAC。

七、数据计算

主密钥K（64个十六进制字符 = 32字节 = KH‖KE）

a0f3080000f46400d0c7e9076c8344030123456789ABCDEFFEDCBA9876543210

临时值N（16字节 = 32个十六进制字符）

00000000000000000000000000000000

消息M（十六进制/UTF-8，可空）

利刃信安

（一）第一步·输入解析与长度统计

识别K、M、N的输入类型与长度——分组数s、末块长度与ci的追加位均由长度决定。

第一步·输入解析·K/M/N的输入与长度统计

1．PARSE·1

主密钥K =

A0F30800 00F46400 D0C7E907 6C834403 01234567 89ABCDEF FEDCBA98 76543210

（32字节 = 256 bit，K = KH‖KE）

2．PARSE·2

消息M（UTF-8）:

"利刃信安" → E5 88 A9 E5 88 83 E4 BF A1 E5 AE 89

（12字节）

3．PARSE·3

消息M长度 = 12字节（96 bit）

4．PARSE·4

临时值N =

00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00

（16字节 = 128 bit）

（二）第二步·密钥预处理

主密钥K分割为KH=K[0…15]、KE=K[16…31]；由KH得多项式参数r=octetstr2uint(KH)（小端），并校验K的22个零比特格式。

第二步·密钥预处理·KH = K[0…15]，KE = K[16…31]

1．KEY·1

主密钥K =

A0F3080000F46400D0C7E9076C8344030123456789ABCDEFFEDCBA9876543210

2．KEY·2

杂凑密钥KH = K[0…15] =

A0F3080000F46400D0C7E9076C834403

3．KEY·3

加密密钥 KE = K[16…31] =

0123456789ABCDEFFEDCBA9876543210

4．KEY·4

K的22个零比特格式校验：符合（可生成规范MAC）

5．KEY·5

r = octetstr2uint(KH)

（小端解释，字节序与KH显示相反属正常）=

0344836C07E9C7D00064F4000008F3A0

（三）第三步·消息预处理

M按16字节分组，每个整块加2128，末块加28r，得到整数c1…cs。

第三步·消息预处理·ci = octetstr2uint(Mi) + 2k

1．PREP·1

消息按16字节分组：

字节长度l0 = 12

分组数s = ceil(12/16) = 1

整块数t = floor(12/16) = 0

2．PREP·2

c1 原始 E588A9E58883E4BFA1E5AE89（12字节）

3．PREP·3

c1 = octetstr2uint(小端) + 296 =

189AEE5A1BFE48388E5A988E5

（四）第四步·消息杂凑

多项式H′=Σci·rs−i+1 mod (2130−5)，以Horner递推等价计算；最后H=H′ mod 2128。

第四步·消息杂凑·H′ = Σci·rs−i+1 mod (2130−5)，H = H′ mod 2128

1．HASH·1

素数p = 2130 − 5 = 3FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFB

2．HASH·2

r = 0344836C07E9C7D00064F4000008F3A0

3．HASH·3

展开式：H′ = c1·r1 (mod p)

4．HASH·4

r的幂（mod p）：r1=344836C07E9C7D00064F4000008F3A0

5．HASH·5

Horner递归：A0 = 0；Ai = (Ai−1 + ci)·r mod p

6．HASH·6

A1 = (A0 + c1)·r mod p =

1184CC7B0B20C7F21AAFA561FD81D6C68

7．HASH·7

H = H′ mod 2128 = 184CC7B0B20C7F21AAFA561FD81D6C68

（五）第五步·终止化操作

S=Enc(KE,N)，mac=(H+S) mod 2128，MAC=uint2octetstr(mac,16)。

1．TAG·1

S = Enc(KE, N) = SM4\_KE(N) =

2677F46B09C122CC975533105BD4A22A

2．TAG·2

s = octetstr2uint(S)（小端）=

2AA2D45B10335597CC22C1096BF47726

3．TAG·3

mac = (H + s) mod 2128 =

42EF9C0BC23FD4B9771D17294411E38E

4．TAG·4

MAC = uint2octetstr(mac, 16)（小端）=

8EE3114429171D77B9D43FC20B9CEF42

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

![作者头像](http://mmbiz.qpic.cn/mmbiz_png/ZaibroIiatwe1Ijz7jib5Bwjy65Kzg7q6JU6BGvgr2NLDZOvGs639QJHWib6ibMWNN4nGGlAgbfBtiaRWccAfh4KGpoibDzDwLQW9Nbb5QtE0yibdww/0?wx_fmt=png)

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