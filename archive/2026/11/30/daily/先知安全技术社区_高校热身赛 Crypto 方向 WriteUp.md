---
title: 高校热身赛 Crypto 方向 WriteUp
url: https://xz.aliyun.com/news/93531
source: 先知安全技术社区
date: 2026-11-30
fetch_date: 2026-12-01T18:15:32.471497
---

# 高校热身赛 Crypto 方向 WriteUp

[先知社区](/)[文章](/news)[视频](/course)[众测](/vuln)[赛事](/ctf)[技能](/skills)[墨白](/mobai)[活动](/events)[名人堂](/hof)[积分商城](/points-mall)

[写文章](/write)

点赞

收藏

打赏

复制链接

有用收藏打赏分享

# 高校热身赛 Crypto 方向 WriteUp

[![](/images/default-avatar.png)CryyC0de](/users/177033)·2026-11-30 10:39·28 分钟·86·山东·CTF

本文给出了 SDPC 高校热身赛密码学方向的完整题解，涵盖 Base 编码、凯撒密码、词频分析等古典密码题目。现代密码部分详细讲解了 RSA 费马分解、小指数攻击、Wiener 攻击、e 与 phi 不互素处理以及 AES-128 加解密原理与弱密钥爆破方法。文章适合 CTF 密码学初学者参考学习。

这是我作为出题人出的第一套CTF题目，主要是面向初学者的，这些题目涵盖了密码学方向的基础，包括对编码和古典密码的熟悉，AES等对称加密方式的了解，RSA的认识以及相关的数学知识，还是比较全面的，大家可以对照这个进行初级的学习和入门。下面的内容有知识点和多种解题思路，如有问题，请各位师傅及时指正。

## **一、编码与古典密码**

### **1. base？**

打开附件看到和base64差不多

```
RzRaVE1OQlhHQTNER05aVEdZMlRNTVpYSUkzVElOUllHTVlUT01aVklZM0RFTlJSR01aVE1OSlZJWTNES05TRkdZWlRHTUJXR1EzREtOMkU=
```

先按 Base64 解，发现结果还是一串“Base32 风格”的字符（只有 `A-Z2-7`）；再按 Base32 解，得到十六进制串，之后解base16即可。这个还是随波逐流一把梭了，基本上古典密码用随波逐流这个软件很好解

![](https://xzfile.aliyuncs.com/2026/11/30/1032/cb8719e9-a2a.png)

**Flag**

```
sdpcsec{th1s_ba3e_enc0de}
```

#### **知识点：Base16 / Base32 / Base64 的区别**

| **编码** | **字母表** | **每字符位数** | **膨胀率** | **识别特征** |
| --- | --- | --- | --- | --- |
| Base16（Hex） | `0-9A-F` | 4 bit | 2 倍 | 只有 0-9A-F，长度偶数 |
| Base32 | `A-Z2-7` | 5 bit | 8/5 倍 | 只有大写字母和 2-7，末尾常补 `=` |
| Base64 | `A-Za-z0-9+/` | 6 bit | 4/3 倍 | 大小写都有，末尾常补 `=` |

做题时先看字符集判断是哪一层，再逐层解。直接丢给随波逐流更好看，但是还是建议各种base的特征了解一下。

### **2. Ceaser**

看到了一个符合flag格式的加密后的密文

```
vgsfvhf{Fhdvdu_lv_Hc_1ozqji43mkxkm}
```

这是凯撒密码，放到随波逐流里。`vgsfvhf` 往前移 3 位正好是 `sdpcsec`。

**Flag**

```
sdpcsec{Ceasar_is_Ez_1lwngf43jhuhj}
```

小技巧：如果可以知道flag头的前提下，可以看看是怎么个偏移法，如果不是正常的凯撒的话，找出规律，手算就很快

#### **知识点：凯撒密码**

* 加密：`C = (P + k) mod 26`。
* 解密：`P = (C - k) mod 26`。
* 说简单点就是字母的偏移，加密往后偏，偏到最后之后回头开始再偏
* 只对字母移位，标点、数字、大小写要保持原样。

### **3. 这是Ceaser？？？**

看到题目名字是这是Ceaser？？？，说明他不是正常的凯撒加密

```
uixngvw{eauatm_ws_cy_dihcnh}
```

先尝试这个凯撒位移的规律。观察 `uixngvw` → `sdpcsec`，每个字母的位移在变化：`-2, -5, -8, -11, ...`，每次多移 3 位。也就是第 `k` 个字母（从 0 开始数，只数字母）的位移是 `2 + 3k`。提供三种解法

可以写脚本求解，如下

```
s = "uixngvw{eauatm_ws_cy_dihcnh}"
​
def progressive_decrypt(text):
    out, k = [], 0
    for ch in text:
        if 'a' <= ch <= 'z':
            out.append(chr((ord(ch) - ord('a') - (2 + 3 * k)) % 26 + ord('a')))
            k += 1
        elif 'A' <= ch <= 'Z':
            out.append(chr((ord(ch) - ord('A') - (2 + 3 * k)) % 26 + ord('A')))
            k += 1
        else:
            out.append(ch)
    return ''.join(out)
​
print(progressive_decrypt(s))
```

也可以在纸上纯手搓，这种比较简单

还可以用随波逐流各行看，比较费眼力

![](https://xzfile.aliyuncs.com/2026/11/30/1033/e8b01fcd-30d.png)

**Flag**

```
sdpcsec{haruka_ha_ha_ceasar}
```

### **4. 变异base**

先看题目代码

```
import base64
STANDARD_TABLE = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/"
CUSTOM_TABLE = "QWERTYUIOPASDFGHJKLZXCVBNMqwertyuiopasdfghjklzxcvbnm0123465789+/"
def encode(data):
    encoded = base64.b64encode(data.encode()).decode()
    result = ""
    for char in encoded:
        if char in STANDARD_TABLE:
            idx = STANDARD_TABLE.index(char)
            result += CUSTOM_TABLE[idx]
        else:
            result += char
    return result
flag=“  ”
c = encode(text)
print(c)
#e2KvN3FsN3zENBFsFpKyCpKnDZKxrY9LMBMsefDmyJ==
```

这个就需要理解base64的加密过程，后面知识点里有写，就是这个代码执行了一个换表的操作，把原来表对应的部分替换成自定义的表了，映射的时候进行替换，就是加密时是“标准字符 → 自定义字符”；解密时反过来，把密文里的自定义字符查回标准字符，再正常 Base64 解码。

exp

```
import base64
​
std = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/"
cus = "QWERTYUIOPASDFGHJKLZXCVBNMqwertyuiopasdfghjklzxcvbnm0123465789+/"
​
ct = "e2KvN3FsN3zENBFsFpKyCpKnDZKxrY9LMBMsefDmyJ=="
mapped = ''.join(std[cus.index(ch)] if ch in cus else ch for ch in ct)
print(mapped)
print(base64.b64decode(mapped).decode())
```

**Flag**

```
sdpcsec{Base64_V4r14nt_Revers3}
```

#### **知识点：自定义字母表的 Base64**

* Base64 的核心思想是：把每 3 个字节（24 位）的数据重新切成 4 组，每组 6 位，再把每个 6 位值映射成一个可打印字符。
* Base64 的本质是“6 bit 查表”，字母表可以任意替换，只要编码和解码用同一张表。
* 解码时构造反向映射：自定义字符 -> 标准字符，替换后再调用标准 b64decode。

### **5. Word Frequency Analysis**

题目翻译过来是词频分析，打开附件看和乱码一样，但是细看，可以辨别出和英文单词差不多，但是和不认识一样，这是要运用词频分析的一个重要特征，这个题用到在线的网站或者随波逐流

网站：<https://quipqiup.com/>

明文：the quick brown fox jumpt over the lazydog. cryptography is the study oftechniques for secure communication inthe presence of third parties. it is aboutconstructing and anayzing protocols thatprevent third parties or the public fromreading private messages. your flagl issdpcsec{fr3qu3ncy\_4n4lys1s\_is\_p0w3rful}. this method of encryption has beenused for centuries to protect secretinformation. it is one of the oldest andmost well known encryption methods inhist

**Flag**

```
sdpcsec{fr3qu3ncy_4n4lys1s_is_p0w3rful}
```

### **6. 古典大杂烩**

根据题目可以推测这是一道古典密码题，还是一道“多层套娃”题。按 base16 → 盲文 → 熊曰 → 佛曰 → 核心价值观 的顺序逐层解码，最后一层得到 Flag。这个得凭借放到随波逐流里解出来的每一步看，看解出来的是什么加密后的，看解出来是最终的结果还是过程加密值，不断的回推。

在这不展示了，就是和上面一样放到随波逐流一步一步来的，大家可以动手试一下

**Flag**

```
sdpcsec{qasxscvbhjio456tyu8ujn323e4edx}
```

## **二、现代密码**

### **7. EZ\_xor**

题目给出了加密脚本和密文列表：

```
key = "W0W_is_key"
c = [36, 84, 39, 60, 26, 22, 60, 16, 28, 22, 34, 111, 60, 49, 89, 4, 0, 19, 85, 11, 8, 94, 103, 40, 20]
```

加密是 c[i] = flag[i] ^ key[i % len(key)]。异或的逆运算还是异或，所以用同一个 key 再异或一次即可。

exp

```
ct = [36, 84, 39, 60, 26, 22, 60, 16, 28, 22, 34, 111, 60, 49, 89, 4, 0, 19, 85, 11, 8, 94, 103, 40, 20]
key = "W0W_is_key"
​
pt = ''.join(chr(c ^ ord(key[i % len(key)])) for i, c in enumerate(ct))
print(pt)
```

**Flag**

```
sdpcsec{you_kn0w_x0r_n0w}
```

其实这个想考大家写代码的能力和基本的计算机知识，异或是很多密码算法的基础，也希望大家了解一下其他的逻辑运算

#### **知识点：异或（XOR）**

* 规则：相同为 0，不同为 1；`a ^ a = 0`，`a ^ 0 = a`。
* 异或满足交换律、结合律，而且是自逆运算：`(P ^ K) ^ K = P`。所以加密和解密可以是同一段代码。

### **8. hashhack**

**题目**：`hashhack.py`：

```
import hashlib
flag = "Hrauka??"
md5 = hashlib.md5(flag.encode()).hexdigest()
print(md5)
# ef4710894331c154b02ee9362a32008c
```

这个是md5爆破，直接去cmd5网站查询就行

**Flag**

```
sdpcsec{Hr6uk2}
```

#### **知识点：哈希**

* 哈希函数把任意长度输入压成固定长度输出（MD5 是 128 bit / 32 个十六进制字符）
* 哈希不是加密，没有密钥，不能“解密”；只能对候选口令做同样的哈希，比较结果。
* 防御：加盐（salt）、用 bcrypt/Argon2 等慢哈希，避免明文口令直接 MD5。

### **9.认识一下RSA吧**

这个题目就是最简单的RSA题目，主要是让大家认识一下RSA这种加密算法，已知pq了，直接解密即可

exp

```
from Crypto.Util.number import *
p = 9636734783155900443258195496108238454226100512916875963485592658990648851492324489745993358939887858699902599575836380712886503547459292860142504196735547
q = 12372273800670285956162171741895177425859279741358595015842215367651011157544742376724152762058290597135422889928682394118527690494152100741878244437491007
e = 65537
c = 101226599989837943577876760958049876838857136980912787205377322713112344603936853221080602801857227294331814276888656600538239157349760339369481999803408547455398443336612264311888729235571455967031984027078414624061118871603108850338622741320548583558140305249901803261031884549825292537091958390922260825604
​
n = p * q
phi = (p - 1) * (q - 1)
d = pow(e, -1, phi)
m = pow(c, d, n)
​
print(long_to_bytes(m))
```

#### **知识点：RSA 基础**

RSA 的四个步骤：

1. 生成密钥：选两个大素数 `p、q`，计算 `n = p*q`，`φ(n) = (p-1)(q-1)`；选 `e` 与 `φ(n)` 互素（常用 65537）；计算 `d = e^{-1} mod φ(n)`。公钥是 `(n, e)`，私钥是 `(n, d)`。
2. 加密：`c = m^e mod n`。
3. 解密：`m = c^d mod n`。

### **10. factor**

```
n = 1079124436033182041605566024496851473
e = 65537
c = 220417555624656813365740928048497592
```

题目写出来了是分解，同时n只有 120 bit，可以直接分解。分解得到p、q后，按 RSA 解密流程算私钥d，再解密。

exp

```
import math
​
n = 1079124436033182041605566024496851473
e = 65537
c = 220417555624656813365740928048497592
​
p = 1029736249532112301
q = 1047961977179603573
assert p * q == n
​
phi = (p - 1) * (q - 1)
d = pow(e, -1, phi)
m = pow(c, d, n)
print(m.to_bytes((m.bit_length() + 7) // 8, "big"))
```

**Flag**

```
flag{have_fun}
```

#### **知识点：n的分解**

常用的分解工具：`factordb.com`、`yafu`、SageMath 的 `factor()`。

### **11. 太近了**

题目中用q = nextprime(p)生成两个非常接近的素数：

```
p = getPrime(1024)
q = nextprime(p)
n = p * q
```

第一种思路直接开方n取整，因为pq很接近，得到的那个中间值将他加减一定的范围，当n能整除这个中间值则找到pq

exp

```
import math
from Crypto.Util.number import *
n=17529791792289699233676393267003650589840518804469288899595996968939768681411913805397362275208452122095644928969211067307009362648892213509680842801404422937082029529329173...