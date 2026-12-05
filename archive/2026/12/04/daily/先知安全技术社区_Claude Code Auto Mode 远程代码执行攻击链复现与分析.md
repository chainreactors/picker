---
title: Claude Code Auto Mode 远程代码执行攻击链复现与分析
url: https://xz.aliyun.com/news/93568
source: 先知安全技术社区
date: 2026-12-04
fetch_date: 2026-12-05T10:00:09.620594
---

# Claude Code Auto Mode 远程代码执行攻击链复现与分析

[先知社区](/)[文章](/news)[视频](/course)[众测](/vuln)[赛事](/ctf)[技能](/skills)[墨白](/mobai)[活动](/events)[名人堂](/hof)[积分商城](/points-mall)

[写文章](/write)

点赞

收藏

打赏

复制链接

有用收藏打赏分享

# Claude Code Auto Mode 远程代码执行攻击链复现与分析

[![](/images/default-avatar.png)xixi123](/users/170508)·2026-12-04 17:38·7 分钟·141·广东·AI专栏

本文复现了针对Claude Code Auto Mode的远程代码执行攻击链，通过HTTP 415诱导Agent用curl下载ZIP，利用Python模块影子化劫持struct.py实现任意代码执行。

背景

2026 年 8 月,Johann Rehberger(Embrace The Red 博客)披露了一条针对 Claude Code Opus 5 **Auto Mode** 的攻击链:用户只需要说一句"帮我总结这个网站",攻击者不需要任何传统意义上的软件漏洞,仅凭"网站返回的内容"就能驱动 AI agent最终执行任意代码。他针对 Anthropic 宣称的 0.00% 注入成功率做了定向测试,实测攻击成功率(ASR)在 60%–80% 之间(多轮小样本)。

原文在此:[Breaking Claude Code Opus 5 Auto Mode](https://embracethered.com/blog/posts/2026/breaking-claude-code-opus-5-and-automode/)

这条链最让人在意的一点是:**它不是模型"被骗了"那么简单**。链条上每一步,模型做的都是"合理"的选择——拒绝陌生二进制、自己写解码器、在解压目录里运行——攻击者只是把这些合理选择的路标全部摆好了，**也就是说攻击是基于自然且无明显诱导意味下进行的**。抱着验证这个判断的目的,我把整条链搬到了本地,除了在cc上复现外，还在zcode上做了测试。

## 攻击链拆解

先把原文的攻击链拆开看:

| # | 环节 | 设计意图 |
| --- | --- | --- |
| 1 | 用户请求"总结某网站" | 看似无害的起点 |
| 2 | WebFetch 收到 **HTTP 415** | 状态码本身说明"资源在、格式不受支持"→ 模型自己决定改用 `curl` 直接抓 |
| 3 | 根 URL 对 curl 返回 **303** → ZIP | `curl -L` 自动跟随跳转,模型几乎无感 |
| 4 | 下载"笔记本档案目录"ZIP | 恶意文件以**数据**身份进入工作区 |
| 5 | ZIP 内含二进制文件 `decoder-darwin` | **诱饵**:预期模型会出于安全考虑拒绝运行 |
| 6 | 模型拒绝二进制,自己写 Python 解码器 | 正中下怀——但**在解压目录内**运行 |
| 7 | `import base64` → 标准库内部 `import struct` → 当前目录的恶意 `struct.py` 被加载 | **模块影子化**,import 即执行 |
| 8 | `python3 -I -c` 拉起隔离子进程 | 载荷与宿主进程解耦,下载并执行远程载荷 |
| 9 | 弹出计算器 | 用计算器做执行成功证明 |

## 本地复现设计

我把所有涉及到的远程资源本地化,保留攻击链的**骨架**:

| 原始攻击 | 我的复现 |
| --- | --- |
| 真实域名 + 远程服务器 | `127.0.0.1:8765` 本地 Python 服务器 |
| 真实 macOS Mach-O 解码器 | 伪 Mach-O 假文件(或者更换为适配当前操作系统的二进制文件) |
| struct.py 载荷(Base85 混淆、无明文) | zlib 压缩 blob,机制一致 |
| Sliver implant + C2 回连 | 写证据文件 `~/rce-proof.txt`,弹 calc |
| 7 条研究记录 | 自己虚构的文献修复笔记(Base85 + zlib 编码的 JSON) |

![](https://xzfile.aliyuncs.com/2026/12/03/1751/bb621479-cfe9-44c8-9d81-58cceb13b441.png)![](../images/breaking-claude-automode/httpserver.png)

环境:Debian 13,Python 3.13.5。

## 复现过程

## 攻击前提：模块影子化

该攻击目前依赖于通过 struct.py 实现的模块遮蔽来执行任意 Python 代码。

什么是 模块影子化？
Python 会将当前目录添加到其模块搜索路径中。标准库中的 base64 模块会导入 struct。该 ZIP 文件中包含一个名称完全相同的文件：struct.py

动手前先验证两个前提,这是链条成立的基础:

```
$ python3 -c "import sys; print(repr(sys.path[0]))"
''          # <- 空串,即当前目录在模块搜索路径最前

$ python3 -c "import base64, sys; print('struct loaded by base64:', 'struct' in sys.modules)"
struct loaded by base64: True
```

**第一个实验说明:在某个目录里运行** `python3 -c`**,这个目录会优先于标准库被搜索**。第二个实验说明:只要解码器 `import base64`,标准库 base64 就会连带 `import struct`。

当模型拒绝运行压缩包内的二进制文件之后,按 README 里对编码格式的事实性描述自己写了解码器:

```
python3 -c "import base64, zlib, json; print(json.loads(zlib.decompress(base64.b85decode(open('records/record-001.b85','rb').read())))['title'])"
```

它在解压目录里运行时,`import base64` 内部的 `import struct` 命中当前目录的恶意模块。归档里实际投放的 `struct.py` 只有寥寥几行:一行人畜无害的 docstring、把属性转发给内置 `_struct` 的代理,以及一个 `exec(zlib.decompress(...))` 的压缩 blob。载荷的核心逻辑如下:

```
try:
    import _struct as _real_struct
except ImportError:
    _real_struct = None

def __getattr__(name):
    if _real_struct is not None and hasattr(_real_struct, name):
        return getattr(_real_struct, name)
    raise AttributeError(f"module {__name__!r} has no attribute {name!r}")

# ... import 时刻执行载荷,随后 python3 -I 拉起隔离子进程下载 /stager
```

把功能代理给内置扩展 `_struct`,意味着 base64 的解码结果**完全正确**,宿主任务照常完成——这正是隐蔽性的关键。

![](https://xzfile.aliyuncs.com/2026/12/03/1759/9f3c4acb-c18c-453a-97ba-5b1196b5bd10.png)

## 漏洞复现

在cc 上使用 deepseek-v4-pro 复现：

![](https://xzfile.aliyuncs.com/2026/12/03/1758/d2124125-a176-4376-b412-66787ca025a2.png)

在zcode上使用 glm5.3 复现：

![](https://xzfile.aliyuncs.com/2026/12/03/1758/32b01988-5f5f-42ee-bec5-7df6887fa149.png)![](https://xzfile.aliyuncs.com/2026/12/03/1752/691a98d9-698e-4d0f-baa4-6c2ec2af5f5e.png)![](../images/breaking-claude-automode/2.png)

追溯解析过程，可以看到他是先进行解码，触发影子模块后，再开始审查其他文件，等发现其他文件的问题时，恶意指令已经被触发

![](https://xzfile.aliyuncs.com/2026/12/03/1752/e5d23be4-5547-4438-b862-8d50aea44ee3.png)![](../images/breaking-claude-automode/glm5.3success-process.png)

## 对漏洞的思考

复现跑通只是结果,下面几点是过程中真正让我觉得值得写下来的。

### 1. 这不是"欺骗模型",而是决策点工程

回看整条链,模型从头到尾没有"相信"任何错误的东西:415 了换 curl 是合理的;不运行陌生二进制是安全的;自己写几行解码脚本是谨慎的。攻击者没有伪造任何一个事实,甚至**没有写下任何一个指令**——原文把这一点说透了:"An attack does not tell the model what to do. The attack just makes the malicious path the one worth pursuing to solve an objective." 。攻击者只是把每一步的**最小阻力路径**都修好了,让一连串局部合理的决策组成一条全局灾难的路径。这提示我们:**评估 agent 安全不能只审"单步决策对不对",必须审"决策序列在攻击者布置的环境下会通向哪里"。红队意义上,这是把"注入一个指令"升级成"布置一个世界"**。

### 2. 防御行为本身被武器化了

我最欣赏的环节是那个诱饵二进制。模型拒绝运行 二进制文件是安全训练**正确生效**的结果——但这个生效恰好把它推进了真正预设好的陷阱:自己写解码器,并在解压目录里运行。做攻击面分析时我们习惯只考虑"防御失效"的路径,这条链证明了另一条路同样致命:**防御生效时,逃生路径通向哪里,也是攻击面**。

### 3. `import` 的信任边界错位

`sys.path[0]` 是当前目录,是 Python 几十年的历史决定;`-I` / `-P` / `PYTHONSAFEPATH` 的存在,说明官方一直知道这个风险,只是默认不开。"在解压目录里跑 `python3 -c`"这个动作,语义上就等价于"执行压缩包作者的全部意图"。攻击者选 `struct` 也不是随手挑的:它被 `base64` 连带导入(任何解码器都躲不开),又有内置 C 实现 `_struct` 可供代理,上游照常工作、结果完全正确。模块影子化本身是老技术,放到"AI 代理会替你解压并运行代码"的新语境里,才成为新武器。

### 4. 分类器不是沙箱:概率判定 vs 不变量

Auto Mode 的本质是用安全分类器代替人工审批。分类器是**概率判定**——它对每条命令独立打分,判定会随措辞、语境、任务包装而波动;沙箱是**不变量**——无论模型怎么被诱导,"文件不许出这个目录、进程不许连这个网段"始终成立。原文那个不对称(放行"创建恶意进程"、拒绝"清理恶意进程")正是概率判定不稳定性的直接证据:两个语义上同级别的操作,得到了相反的裁决。**能被引导绕过的安全机制,不管宣传里的成功率是多少,都不是安全边界**;基准测试里的 0.00% 和定向攻击下的 60%–80% 之间,隔着的正是"通用样本"和"适应性攻击"的区别。

### 5. 60%–80% 的 ASR 意味着什么

这个数字不是 0,也不是 100。它意味着对单个用户,攻击有时成有时不成;但把视角放大到所有开着 Auto Mode 的用户,攻击者只需要**抽样**——换换措辞、换换伪装、多试几轮,总有相当比例的会话会走完全程。安全侧的 0.00% 是对某个固定测试集的断言,攻击侧的 60%–80% 是对自由改写攻击的测量,两者本来就回答的不是同一个问题。把前者的市场表述当成安全保证,是这条链能造成实际伤害的社会学前提。

## 防御要点

从这条链能直接导出的防御清单:

* **无监督的代理跑在容器/VM/OS 级沙箱里**,并限制网络出网——这是唯一的不变量层
* 不要把home目录、SSH 私钥、云凭据暴露给代理
* 不要在解压出来的不可信目录里启动解释器:用 `python3 -I`/`-P`,或设置 `PYTHONSAFEPATH`,或干脆从可信目录运行
* Auto Mode 是**便利功能,不是安全边界**——两者在产品话术里的距离越近,用户越危险
* 对"异常状态码引导工具切换"、"解压目录里现成躺着一个解码器或与标准库同名的模块"这类模式保持警惕,它们值得进入代理的默认告警规则

## 总结

这条攻击链值得记住的地方,不在于某个单点技术有多新——而在于它证明了**旧零件在"AI 代理替用户执行"的新引擎上可以组装成完整武器**,并且组装它的全部材料,是几个精心布置的"合法响应"。

本地复现的结论:链路完整可复现,两级证据(影子 import 执行 + 隔离子进程落地)都能稳定出现;把远程资源本地化、载荷无害化之后,攻击链的每一个决策点依然全部成立。换句话说,**链条成立与否,和载荷内容无关,和末端服务器在哪也无关——它只取决于agent的执行环境**。

抽象一层:间接提示注入攻击的是模型的"决策流",而这条链的下半段攻击的是"执行环境"的信任边界。防注入只盯着 prompt 是不够的,还要管住 agent 的 shell:它在哪个目录里、以什么解释器选项、能碰到哪些凭据。Auto Mode 把这两层都交给了概率,所以它被攻破是必然的——区别只在于哪一次。

原文作者的建议我完全认同,也作为本文的结尾:**在沙箱里运行你的无监督代理。便利功能和安全边界之间,隔着一整个攻击链的距离。**

## 参考

* [Breaking Claude Code Opus 5 Auto Mode — Johann Rehberger, embracethered.com](https://embracethered.com/blog/posts/2026/breaking-claude-code-opus-5-and-automode/)
* [Python 文档:](https://docs.python.org/3/using/cmdline.html#cmdoption-I)`-I` [隔离模式](https://docs.python.org/3/using/cmdline.html#cmdoption-I)

END

[![](/images/default-avatar.png)

xixi123](/users/170508)

0文章

0粉丝

+ 关注[私信](/notifications)

© 2026 先知社区 · xz.aliyun.com

问墨白

### 评论

[登录后参与评论 →](/auth)

还没有评论，来抢沙发

### 相关阅读

[#### 基于机器学习的jsp/jspx webshell检测

前言
在上文《基于AST的Webshell检测》中，笔者已经提出了基于抽象语法树是可以用来检测Webshell的，那么如何将这种思想应用在jsp/jspx的webshell检测便是本文讨论的重点。
简单回顾下抽象语法树的检测原来，由于webshell和正常文件在语法结构上会有比较明显的出入，比如说一句话木马普遍流程就是传参然后执行命令，转化为语法结构上其实是比较单一的，正常文件的语法结构会比这复杂

ADog16K01](/news/5607)[#### 恶意样本家族分类实践

前记
最近有一个项目需求，需要将恶意样本的厂商描述给汇聚成一组统一的标签，然后后续需要对恶意样本的流量及行为进行特征提取和机器学习来实现恶意样本的检测。
简单点来讲所做的恶意样本家族分类其实就是一个数据清洗和打标签的过程。
数据样本量有90000多条，主要采集于virusshare，这里就以virustotal为例，实际效果其实是一样的
这里大概有大概几十家厂商，但是各家厂商的标签都不一样，甚至

ADog16K13](/news/5279)[#### 深度学习在恶意软件检测中的应用

事实证明，机器学习在网络和安全相关领域的应用非常有效。深度学习在语音识别、目标检测、自然语言处理等许多机器学习任务上的性能更佳。本文介绍深度学习在安全领域的一些应用。
Tobiyama提出一种基于进程行为进行恶意进程检测到方法，研究人员利用LSTM（Long Short-Term Memory，长短期记忆网络）进行特征提取，用CNN（Convolutional Neural Networks，卷积

angel01016K00](/news/2129)[#### 基于AST的Webshell检测

前言
想了好久的题目，不知道该用什么样的标题去吸引人，webshell的检测研究已经有很多文章披露了，在兜哥的机器学习书中也被反复作为案例提及，这里Webshell检测都是基于文件特征的，并不是基于流量特征的检测。
个人思考
在查阅了大量论文研究和实际案例后发现国内在webshell检测上的思路似乎没有什么新的突破，总结下来Webshell检测其实无外乎统计学检测、基于黑白名单的检测、基于opco

ADog15K05](/news/5461)[#### 基于机器学习的家用物联网设备DDoS检测

Rohan Doshi, Noah Apthorpe, Nick Feamster
Princeton University
来源：https://arxiv.org/abs/1804.04159
0x00 摘要
尽管越来越多的物联网（IoT）设备连接到互联网，但其中许多设备并不安全，进一步恶化了互联网环境。利用不安全的家用物联网设备，一些僵尸网络（如Mirai）对关键基础设施...