---
title: 永久免费大模型 API 实测：智谱、魔搭、硅基流动的免费额度、限流机制与可用性评估
url: https://blog.upx8.com/API
source: 黑海洋 - AI工具与技术教程｜免费资源与开发实战
date: 2026-12-31
fetch_date: 2027-01-01T09:06:01.087328
---

# 永久免费大模型 API 实测：智谱、魔搭、硅基流动的免费额度、限流机制与可用性评估

[![黑海洋](https://blog.upx8.com/logo.webp)
黑海洋
WIKI](https://blog.upx8.com/)

[首页](https://blog.upx8.com/)
[资源](https://blog.upx8.com/Free)
[安全](https://blog.upx8.com/os_security)
[开发](https://blog.upx8.com/code)
[资讯](https://blog.upx8.com/news)
[关于](/about.html)

在线工具

[极

**极简文本**
*txt.upx8.com*](https://txt.upx8.com/)
[I

**IP查询**
*ip.upx8.com*](https://ip.upx8.com/)
[哈

**哈希计算**
*blog.upx8.com*](https://blog.upx8.com/app/bs64/#hash)
[U

**USTD交易查询**
*18u.in*](https://18u.in)
[三

**三角洲辅助站**
*sjz.upx8.com*](https://sjz.upx8.com/)
[开

**开发者工具箱**
*tools.upx8.com*](https://tools.upx8.com/)
[晴

**晴空图床**
*tp.776161.xyz*](https://tp.776161.xyz/)

[首页](https://blog.upx8.com)
/
[资源](https://blog.upx8.com/Free)
/
永久免费大模型 API 实测：智谱、魔搭、硅基流动的免费额度…

# 永久免费大模型 API 实测：智谱、魔搭、硅基流动的免费额度、限流机制与可用性评估

[资源](https://blog.upx8.com/Free)
2026-12-31
·
约 11 分钟
·
黑海洋
·

7,633

## ![永久免费大模型 API 实测：智谱、魔搭、硅基流动的免费额度、限流机制与可用性评估](https://i0.wp.com/cdn.skyimg.net/up/2026/12/31/bbe96a26916cfe1ea88fa959d8520bf4.webp)

## 起因很简单：我被 1305 打了

前两天想给一个脚本接个便宜的模型，看到智谱的 `glm-4.7-flash` 标着免费，就照文档配上了。客户端一直报"API Key 无效或没有权限访问该模型"，换 key、换模型名、删了重建，折腾半天。

最后用 curl 直接打接口，拿到的是：

```
{"error":{"code":"1305","message":"该模型当前访问量过大，请您稍后再试"}}
```

跟 key 没关系，跟权限也没关系。这是平台级过载，HTTP 429。那天下午 13:26 连打 5 次，间隔 2 秒，5 次全是 1305。

顺手把几家的免费池都摸了一遍，写成这篇。能用的、不能用的、看着像免费其实收费的，下面都有。

## "永久免费"四个字的口径

先把话说清楚，不然后面白看。

国内大模型平台管"免费"叫法五花八门，但机制其实就三种：

| 类型 | 代表 | 特点 |
| --- | --- | --- |
| 单价 0 元 | 智谱 Flash 系列 | 真免费，不按 token 扣钱，余额 0 也能调，没有每日 token 上限 |
| 每日刷新配额 | 魔搭 ModelScope | 每天 2000 次免费调用，用完等次日 |
| 新用户赠额 | 百炼、火山、星火 | 一次性或限时，到期清零，**不是永久** |

真正能在代码里长期调、不用惦记续费的，只有前两类。

还有个坑：智谱定价页上到处写着"限时免费"，仔细看它标的是**缓存存储**那一栏。模型本身标"免费 免费"的才算 0 元。

## 智谱：4.7-Flash 名头最响，现在最好别指望

价格表里当前写着免费的有两个：

| 模型 | 编码 | 模态 | 上下文 |
| --- | --- | --- | --- |
| GLM-4.7-Flash | `glm-4.7-flash` | 文本，30B-A3B MoE | 200K / 输出 128K |
| GLM-4.6V-Flash | `glm-4.6v-flash` | 视觉（图/视频/文件） | 128K / 输出 32K |

设计上挺好：0 元，无 token 总量上限，按账户给并发，超了返回 `1302 您的账户已达到速率限制`。余额 0 也能用。

问题出在公共池。12-31 当天实测：

```
glm-4.7-flash   -> 5 次请求，5 次 1305，间隔 2s 也没用
glm-4.6v-flash  -> 1305
```

`glm-4.5-flash` 已于 2026-01-30 下线，老的请求自动路由到 4.7；`glm-z1-flash` 文档页头写着 Z1 系列已下线，但接口还通。

真正还稳的是一批老型号：

| 模型 | 状态 | 实测 |
| --- | --- | --- |
| `glm-4-flash` | 通 | 连发 20 并发，20/20 成功 |
| `glm-4-flash-250414` | 通 | 正常 |
| `glm-4v-flash` | 通 | 正常 |
| `glm-4.1v-thinking-flash` | 通 | 正常，会吐 `<|begin_of_box|>` |
| `glm-z1-flash` | 通（官方已列入下线） | 正常，思考内容混在 content 里 |

顺手给它出了道注水题（甲 6 小时注满、乙 8 小时、丙 12 小时排空，三管齐开，几小时注满）：

* `glm-4-flash`：答 4 小时，算式 `1/6+1/8-1/12=1/4`，**错**
* `glm-4-flash-250414`：算到 5/24、4.8 小时对了，结尾自己加一句"通常取整数即 4 小时"，白给
* `glm-4.1v-thinking-flash`：24/5 小时，对，但输出漏了 `<|begin_of_box|>`
* `glm-z1-flash`：24/5 小时，过程干净，7.7 秒返回

所以真要在智谱这条线上跑稳：文本走 `glm-z1-flash`，视觉走 `glm-4.1v-thinking-flash`，4.7-Flash 当"状态好的时候用"的选项，代码里必须带降级。

## 魔搭 ModelScope：每天 2000 次，比智谱自营的还稳

这个是我这次最意外的。

魔搭的 API-Inference 对所有注册用户免费，**每天 2000 次**（所有模型加总），单模型每日上限 500 次，热门大模型 200 次左右。每日刷新。要绑阿里云账号做实名，令牌 `ms-` 开头。

接口地址：

```
https://api-inference.modelscope.cn/v1
```

我拉了它的模型列表接口 `https://api-inference.modelscope.cn/v1/models`，返回 112 条（56 个模型 + 各自的 `:auto` 变体）。挑几个：

```
ZhipuAI/GLM-4.7-Flash
deepseek-ai/DeepSeek-V4.1-Flash-1214
Qwen/Qwen3.8-27B
Qwen/Qwen3.5-397B-A17B
MiniMax/MiniMax-M3
moonshotai/Kimi-K3.1-Pro
stepfun-ai/Step-5-Preview
Shanghai_AI_Laboratory/Intern-S2-Preview
```

有意思的是 `ZhipuAI/GLM-4.7-Flash` 也在这份列表里——智谱自家接口打不通，魔搭这里走的是魔搭的额度，两个池子互不相干。

模型 ID 必须带命名空间前缀，直接写 `GLM-4.7-Flash` 会因为模型不存在报错：

```
curl -s https://api-inference.modelscope.cn/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ms-你的令牌" \
  -d '{"model":"ZhipuAI/GLM-4.7-Flash","messages":[{"role":"user","content":"hi"}],"max_tokens":32}'
```

（这个我只验了模型列表接口，生成接口没 key 没测。）

## 硅基流动：15 个免费模型，但基本都是小模型

硅基流动的定价页默认只渲染 33 行，"展开更多"里还藏着 50 多个。直接抓它的价格接口更省事：

```
https://www.siliconflow.cn/api/pricing
```

返回 86 个模型，随手写个 Python 筛 `realTimePriceCnyUnit` 全为 0 的，剩下 15 个：

**对话类**

| 模型ID | 上下文 | 能力 | RPM / TPM |
| --- | --- | --- | --- |
| `Qwen/Qwen3.5-4B` | 256K | 视觉、工具调用、JSON | 1000 / 80K |
| `Qwen/Qwen3-8B` | 128K | 工具调用、JSON | 1000 / 50K |
| `Qwen/Qwen2.5-7B-Instruct` | 32K | 工具调用、JSON | 1000 / 50K |
| `THUDM/GLM-Z1-9B-0414` | 128K | 推理、工具调用 | 1000 / 50K |
| `THUDM/GLM-4-9B-0414` | 32K | 工具调用、JSON | 1000 / 50K |
| `deepseek-ai/DeepSeek-R1-0528-Qwen3-8B` | 128K | 推理 | 1000 / 50K |
| `tencent/Hunyuan-MT-7B` | 32K | 翻译专用 | 1000 / 80K |
| `PaddlePaddle/PaddleOCR-VL-1.5` | — | OCR / 文档解析 | 1000 / 80K |
| `deepseek-ai/DeepSeek-OCR` | 8K | OCR | 1000 / 80K |

**向量 / 重排**

| 模型ID | 上下文 | 用途 | RPM / TPM |
| --- | --- | --- | --- |
| `BAAI/bge-m3` | 8K | 多语言 embedding | 2000 / 500K |
| `BAAI/bge-reranker-v2-m3` | 8K | 重排 | 2000 / 500K |
| `BAAI/bge-large-zh-v1.5` | 512 | 中文 embedding | 2000 / 500K |
| `BAAI/bge-large-en-v1.5` | 512 | 英文 embedding | 2000 / 500K |

**生图 / 语音**

| 模型ID | 用途 | 计费 |
| --- | --- | --- |
| `Kwai-Kolors/Kolors` | 文生图 | 每张免费 |
| `FunAudioLLM/SenseVoiceSmall` | 语音转写 | 每千字符免费 |

两个要注意的地方：

1. 价格页 FAQ 举例的 `Xing4.0-29B` 已经不在在售列表里了，现在只剩付费的 `Xing4.1-Preview`。
2. 接口的 `pricing` 字段有坑：`zai-org/GLM-5.3-Flash`、`Xing4.1-Preview`、`tencent/Hy4.1-flash`、`MiniMaxAI/MiniMax-H3`、`MOSS-Image`、`SenseNova-U1.6-8B-MoT` 这几个 `pricing` 写的是 0，但 `realTimePriceCnyUnit` 有值（GLM-5.3-Flash 实际 ¥0.80/¥2.80）。拿 `price` 字段判断免费会踩坑，得看 `realTimePriceCnyUnit`。

免费档限速是 1000 RPM / 50~80K TPM（embedding 2000 RPM / 500K），按每分钟计，比智谱那种按并发卡的更适合批量清洗、打标、翻译。

## 海外几家（需要代理）

| 平台 | 免费机制 | 备注 |
| --- | --- | --- |
| Google AI Studio | 永久免费层，按模型限流 | 大陆不在支持地区；免费层数据会用于改进产品 |
| Groq | 30 RPM，约 1000 请求/天 | 速度快，限制死 |
| Cloudflare Workers AI | 每天 10,000 Neurons | 超额 429 不扣费，要 Account ID |
| OpenRouter | `:free` 模型每天 50 次 | 充 10 credits 提到 1000，模型名单周周变 |
| Cohere Trial | 每月 1000 次 | 条款写着不得商用 |
| NVIDIA NIM | 约 40 RPM | 只允许原型/评估 |

## 接入方式：别写死，做成回退链

免费池子一个季度换一茬，模型名写死等于给自己埋雷。我现在的做法是配置化的回退链，遇到 `1211`（模型不存在）、`1221`（已下线）、`1305`（过载）就切下一个：

```
CHAINS = {
    "text": [
        ("zhipu",  "https://open.bigmodel.cn/api/paas/v4",        "glm-4.7-flash"),
        ("modelscope", "https://api-inference.modelscope.cn/v1",  "ZhipuAI/GLM-4.7-Flash"),
        ("zhipu",  "https://open.bigmodel.cn/api/paas/v4",        "glm-z1-flash"),
        ("siliconflow", "https://api.siliconflow.cn/v1",          "THUDM/GLM-Z1-9B-0414"),
    ],
    "vision": [
        ("zhipu", "https://open.bigmodel.cn/api/paas/v4", "glm-4.1v-thinking-flash"),
    ],
}
```

切的时候注意两件事：

* `glm-z1-flash` 和 `glm-4.1v-thinking-flash` 的思考过程是直接混在 `content` 里的 `...`，拿到要剥掉，不然会污染输出。
* 智谱的 1305 重试要退避，不要固定间隔猛打，官方文档都写了"固定间隔的高频重试会加重限流"。

## 一句话结论

* 要稳、要免费、不想折腾：**魔搭 ModelScope，每天 2000 次**，模型也全。
* 想要 4.7-Flash 的智力：**走魔搭的 `ZhipuAI/GLM-4.7-Flash`**，别走智谱自家。
* 批量文本处理，要吞吐：**硅基流动**，1000 RPM 管够，但只有 9B 以下的小模型。
* 智谱自家：免费池现在还在 1305 里，`glm-z1-flash` 可用，编辑器里配好降级再上线。

最后提一句，这些"永久免费"的意思是**计费永久 0 元**，不是承诺这个模型永远在。`glm-4.5-flash` 下线、`glm-z1-flash` 被列进下线名单，都发生在几个月里。配置里留个回退链，比记住任何一个模型名都实在。

收藏

分享

报告错误

分享这篇文章

微信扫一扫

在手机上继续阅读

复制

扫码后直接打开这一页

[AI](https://blog.upx8.com/tag/AI/)
[模型](https://blog.upx8.com/tag/%E6%A8%A1%E5%9E%8B/)
[智谱](https://blog.upx8.com/tag/%E6%99%BA%E8%B0%B1/)
[魔搭](https://blog.upx8.com/tag/%E9%AD%94%E6%90%AD/)
[硅基流动](https://blog.upx8.com/tag/%E7%A1%85%E5%9F%BA%E6%B5%81%E5%8A%A8/)

[上一篇
TongStock：用确定性引擎复核 AI 投资规律的本地 A 股决策工具](https://blog.upx8.com/TongStock-AI-A)
[下一篇
拿 freecode 白嫖 DeepSeek 4.1 Flash，再塞进 Claude Code](https://blog.upx8.com/freecode-DeepSeek-4-1-Flash-Claude-Code)

## 相关文档

* [Toonflow：把剧本、分镜、角色和视频片段放进同一张无限画布
  2026-02-10](https://blog.upx8.com/Toonflow-AI)
* [OpenAI发布GPT-6 Cyber安全模型：漏洞挖掘和攻防边界管控能力跃升
  2026-11-06](https://blog.upx8.com/OpenAI%E5%8F%91%E5%B8%83GPT-6-Cyber-%E7%BD%91%E7%BB%9C%E5%AE%89%E5%85%A8AI%E8%83%BD%E5%8A%9B%E8%B7%83%E5%8D%87)
* [谷歌开放Gemini 4 Carbon 12月起价格翻倍
  2026-11-11](https://blog.upx8.com/%E8%B0%B7%E6%AD%8C%E5%BC%80%E6%94%BEGemini-4-Carbon-12%E6%9C%88%E8%B5%B7%E4%BB%B7%E6%A0%BC%E7%BF%BB%E5%80%8D)
* [22 万部 AI 漫剧，1.3% 回本：一集 470 元，313 万播放才不亏
  2026-11-11](https://blog.upx8.com/22-AI-1-3-470-313)

## 评论与补充0

有问题或想补充的，写在下面 · 选中正文文字再...