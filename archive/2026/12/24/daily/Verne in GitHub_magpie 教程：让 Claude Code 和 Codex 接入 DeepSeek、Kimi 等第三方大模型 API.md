---
title: magpie 教程：让 Claude Code 和 Codex 接入 DeepSeek、Kimi 等第三方大模型 API
url: https://blog.einverne.info/post/2026/12/magpie-third-party-llm-api.html
source: Verne in GitHub
date: 2026-12-24
fetch_date: 2026-12-25T08:17:54.205805
---

# magpie 教程：让 Claude Code 和 Codex 接入 DeepSeek、Kimi 等第三方大模型 API

[Verne in GitHub](/)

* [Archive](/archive.html)
* [Categories](/categories.html)
* [Friends](/friends.html)
* [Tags](/tags.html)
* Other
  + [About](/about.html)
  + [投资笔记](https://invest.einverne.info/)
  + [券商推荐](https://broker.einverne.info/)
  + [图书分享](https://book.einverne.info/)
  + [相册](https://photo.einverne.info/)
  + [Kindle 笔记](https://kindle.einverne.info/)
  + [IPFS 镜像](https://ipfs.einverne.info/)
  + [服务状态](https://status.einverne.info/)
  + [在线嘟嘟](https://m.einverne.info/%40einverne)

# magpie 教程：让 Claude Code 和 Codex 接入 DeepSeek、Kimi 等第三方大模型 API API Key 只配一次，所有 Agent 都能用

Posted on 12/24/2026
, Last modified on 12/25/2026
by [Ein Verne](https://x.com/einverne)
| [View revision history](https://github.com/einverne/einverne.github.io/commits/master/_posts/2026-12-24-magpie-third-party-llm-api.md)

今年年中的时候，我想体验一下新发布的 MiniMax M3，为了把模型接进 [[Claude Code]]，我使用了最原始的手动修改配置的方式，编辑 `~/.claude/settings.json`，填上接口地址、API Key，再把 Opus、Sonnet、Haiku 几个档位的模型名挨个改一遍。接一个模型还好，等手上同时有 [[Claude Code]] 和 [[Codex]]，又想在 [[DeepSeek]]、[[Kimi]]、智谱 GLM 之间换着用，这件事就变得很烦，工具不同，配置文件格式不同，接口协议也不同，同一个 API Key 要在好几个地方各贴一遍。中间尝试过一小段时间 [[cc-switch]]，但界面和使用体验都不如 magpie，所以今天就来介绍一下利用 magpie 来管理大语言模型，并在本地代理出不同格式的接口来使用。之前写 [PowerContext](https://blog.einverne.info/post/2026/10/powercontext-cross-session-agent-context.html) 的时候提过要单独写一篇 magpie，这篇就把它补上。

![magpie 把多个编程 Agent 和多家模型厂商连到一起](https://pic.einverne.info/images/2026-12-24-13-56-41-magpie-third-party-llm-api.png?v=1)

## magpie 是什么

[magpie](https://usemagpie.ai) 是 [[yetone]] 开源的一款 AI Agent 模型管理工具，他也是多款开源项目的作者，包括了 OpenAI Translator 和 avante.nvim。magpie 项目用 Go 编写，MIT 协议，2026 年 9 月 23 日创建，到我写这篇文章时 [GitHub](https://github.com/yetone/magpie) 上已经有 5.1 万个 Star，支持 macOS、Windows、Linux、Docker 和 Termux。magpie 同时提供窗口、终端界面、网页和命令行几种操作方式。

magpie 做的事情可以拆成两半。前一半是配置管理：magpie 会找出你电脑上装了哪些 Agent，在一张表里列出每个 Agent 当前用的模型，你选好新模型，它就去改写那个 Agent 自己的配置文件。后一半是本地网关：magpie 在 `127.0.0.1:3425` 起一个只对本机开放的服务，Agent 的请求先发到这里，再由它转给真正提供模型的厂商。

开始之前需要准备两样东西：装好的 Claude Code 或 Codex，以及一个第三方模型的 API Key。整个过程分三步：在 magpie 里添加供应商，测试能不能用，再给 Agent 选模型。第一次用，装好 magpie 之后先看「添加第三方 API」和「接入 Claude Code」两节就够，用 Codex 的看「接入 Codex」，其他内容遇到再查。

使用之前先认识几个词，后面的配置都围绕它们展开。

| 名称 | 含义 |
| --- | --- |
| 供应商（Provider） | 模型的来源，可以是一个 API Key、一个自定义接口地址，也可以是登录过的订阅账号 |
| Agent | 使用模型的工具，例如 Claude Code、Codex、Gemini CLI、[[OpenCode]] |
| 网关（Gateway） | 本机的 `127.0.0.1:3425`，负责转发请求和转换协议 |
| 路由组（Routing groups） | 把几个模型或 Key 合成一个名字，一个用不了时自动换下一个 |

magpie 里所有模型都写成 `供应商/模型` 的形式，比如 `deepseek/deepseek-v4-pro`，看到这种写法就知道请求会发给谁。

## 为什么要用 magpie

第一个原因就是 magpie 可以非常方便地转换接口协议。Claude Code 有专属的 Anthropic Messages 格式 API，Codex 有 OpenAI Responses，而很多第三方接口只提供 OpenAI Chat Completions。DeepSeek 这种几种协议都提供的厂商，手动改配置还能接上；换成一个只有 Chat Completions 的中转站，直接把地址填进 Claude Code 或 Codex 是用不了的。magpie 的网关同时支持 Chat Completions、Responses、Anthropic Messages 和 Gemini，并在它们之间双向转换，流式输出和工具调用也包括在内。

第二个原因就是开篇提到的配置管理，有了 magpie 就可以集中管理所有的 API Key，并且由 magpie 去管理各类 Agent 工具的配置，再也不用手动修改分散在各处的配置了。第三方的 API Key 保存在 `~/.config/magpie/providers.json`，文件权限是 0600，只有你自己能读。写进 Agent 配置文件的只有本地网关的地址和一个占位的 Token，真正的 Key 不会出现在 `settings.json` 或者 `config.toml` 里。换 Key 的时候改一处就行，把 dotfiles 提交到 Git 时也少一个泄露的机会。

第三个原因是能干净地还原。不管手动改还是用其他工具，通常只管往里加，很少管怎么退回去。magpie 只改几个字段，权限设置、环境变量都原样留着。如果不想用了，运行一条 `magpie claude default`，它就会撤掉自己写的内容，把接入之前的值放回去。

我之前写过 [CC Switch](https://blog.einverne.info/post/2026/05/cc-switch.html)，它们解决的问题有重叠。CC Switch 主要是帮你切换各个工具配置里的供应商，也有可选的本地路由模式，内置的供应商预设更多；magpie 则默认让所有 Agent 都走同一个会转换协议的网关，更适合「Claude Code 用一个模型、Codex 用另一个模型」这种场景。如果你想要的是给一群人分发 API、做计费和额度管理，那应该看 [New API](https://blog.einverne.info/post/2025/10/new-api.html) 这类服务端网关；只是几个人的小团队，也可以直接用后面会讲到的 APINebula 团队功能。反过来，如果你只用一个 Agent，用的也是它自家的订阅，而且额度够用，就不需要装 magpie 了。

## 安装 magpie

最简单的方式是到 [usemagpie.ai](https://usemagpie.ai) 下载安装包，Mac 版已经签名和公证，双击安装即可。macOS 上也可以用 [[Homebrew]] 安装，官方 cask 仓库里就有，不需要额外添加 tap：

```
brew install --cask magpie
```

magpie 会自动更新，所以 brew 记录的版本经常落后于实际版本，不带参数的 `brew upgrade` 默认也会跳过它。想用 brew 升级时带上名字，运行 `brew upgrade --cask magpie` 就可以。

除此之外，macOS 和 Linux 还可以用官方脚本：

```
curl -fsSL https://usemagpie.ai/install.sh | sh
```

如果下载比较慢，可以给脚本指定代理：

```
curl -fsSL https://usemagpie.ai/install.sh | sh -s -- --proxy http://127.0.0.1:7890
```

装好后打开 magpie，菜单栏会出现一只喜鹊图标。在终端里运行 `magpie --version` 和 `magpie ls`，前者确认命令行可用，后者会列出它在本机找到的 Agent。如果提示找不到 `magpie` 命令，到「设置 › 命令行」里添加一下，Homebrew 只安装应用本身，不会自动添加这个命令。magpie 更新非常频繁，几乎每天都有好几个版本。

如果要装在服务器或者 NAS 上，可以用 Docker 运行，步骤在后面的「在服务器或 NAS 上用 Docker 运行」一节。

## 添加第三方 API

打开 magpie 的「供应商」页，点「＋ 添加供应商」。面板分成订阅、供应商、中转和本机几组，接第三方 API 主要用到中间两组，以及最后那个「自定义」。

![magpie 的添加供应商面板，来自官方文档](https://pic.einverne.info/images/2026-12-24-14-05-00-magpie-add-provider.png?v=1)

### 使用内置预设

DeepSeek、Kimi、智谱 GLM、MiniMax、通义千问、[[OpenRouter]]、硅基流动这些常见厂商都有预设，接口地址已经配好，选中卡片、粘贴 API Key、保存就可以了。magpie 会拿这个 Key 去问厂商有哪些模型，自动填好列表。用命令行更快，一行就够：

```
magpie provider add deepseek sk-你的key
magpie models
```

直接把 Key 写在命令里会留在 shell 历史中，介意的话可以先复制 Key，再从标准输入传进去：

```
pbpaste | magpie provider add deepseek -
```

在设置内置预设时，有两个地方需要注意，第一是国内站和国际站的 Key 不通用，第二是编程套餐和按量付费的接口地址可能不同。所有预设可以用 `magpie presets` 查看。

### 使用自定义地址：以 APINebula 为例

预设里没有的中转站，或者自己搭的 New API，可以选择「自定义」。这里用 APINebula 走一遍，其他中转站的步骤基本一样。[APINebula](https://apinebula.com/) 是一家大模型 API 中转站，它有这几个优点：

* 模型比较全，一个账号可以调用 Claude、GPT、Gemini、Grok、Kimi 和 GLM，还有图片和视频模型
* Claude 系列提供 Anthropic Messages 接口，GPT 系列提供 Responses 接口，正好对应 Claude Code 和 Codex 的原生格式
* 用人民币计价，模型广场里不用登录就能看到折算后的价格
* 有团队管理功能，一个人付款，给每个成员分配每月预算，下一节单独介绍

还没有账号的话，可以通过 [我的推广链接](https://api.yhlxj.ai/yoXS4f) 注册。这是返利链接，我可能会因此获得佣金，它的域名和官网不同，但打开的是同一个平台，不想走推广链接也可以直接从官网注册。注册前建议先看一下 [用户协议](https://docs.apinebula.com/docs/user-agreement/)，里面写明服务不面向中国大陆地区，充值后原则上不退款，所以第一次少充一点，跑通了再加。

充值之后，到「令牌管理」点「添加令牌」创建 API Key。这里最容易选错的是令牌分组，它决定了这个 Key 能调用哪些模型、能在哪些工具里使用。每个分组都写明了用途和限制，按照自己的需求选择：

* 只在 Claude Code 里用，可以选「Claude Code全球高防」，这个分组的 Key 不能接入其他的 Agent，比如 OpenClaw、Pi、OpenCode、Hermes、Cursor 等
* 想接到 OpenCode、Cursor 这类工具，要选说明里写着支持标准 API 调用的分组，比如「ClaudeCode外接」
* 在 Codex 里用，选「CODEX」

下图右边的倍率只影响价格，不代表模型能力，模型广场里显示的价格已经算好了倍率。

![APINebula 的令牌分组](https://pic.einverne.info/images/XAHn-Sb6vt.png)

拿到 Key 之后回到 magpie，需要填的字段是名称（Name）、接口地址（Base URL）和 API 密钥（API key）：

![magpie 的自定义供应商表单](https://pic.einverne.info/images/6zWe2w5IWo.png)

其中接口地址最常用的有两种，搞清楚区别就不会填错：

* 「OpenAI 兼容」（OpenAI compatible）填到 `/v1` 为止，不要把 `/chat/completions` 也写进去
* 「Anthropic 兼容」（Anthropic compatible）填根地址，也就是平时 `ANTHROPIC_BASE_URL` 的值，不带 `/v1`

接口地址和官网不是同一个域名，相应的 URL 可以到后台查看。如果以后有变动，以「令牌管理」页里「API 信息」显示的为准。

对方支持哪种就填哪种，两种都支持就都填上。这样 Claude Code 会直接走 Anthropic 接口，不需要经过转换，其他工具走 OpenAI 接口。也可以通过命令行添加：

```
# APINebula，两种接口都有
magpie provider add APINebula url=https://api.xxx.com/v1 anthropic=https://api.xxx.com key=sk-你的key

# 只有 OpenAI 兼容接口的中转站
magpie provider add "My Relay" url=https://relay.example.com/v1 key=sk-你的key
```

magpie 会用名称生成一个 ID，`APINebula` 对应 `apinebula`，`My Relay` 对应 `my-relay`，后面选模型时写 `apinebula/claude-sonnet-5-5` 这样的完整名字。有些中转站不提供模型列表接口，这时 magpie 会提示 `no model list`，在命令后面加上 `models=模型A,模型B` 手动指定就可以。

### 用 APINebula 的团队功能分配额度

几个人一起用中转站时，费用很难管。各自开账户，没法统计团队总共花了多少；共用一个账号，又很难限制每个人的用量。APINebula 的 [团队管理](https://docs.apinebula.com/docs/team-management/) 解决的就是这个问题，费用统一从管理员的钱包里扣，成员用自己的账号登录，在团队里创建自己的 Key，不需要自己充值。

额度可以分三层控制，任何一层用完都会停止调用：

| 控制项 | 限制的范围 | 说明 |
| --- | --- | --- |
| 团队总预算 | 整个团队每月的消耗 | 留空表示不设上限 |
| 成员每月预算 | 单个成员每月的消耗 | 用完后暂停这个成员的新调用，每月 1 日重新计算 |
| Key 额度和有效期 | 单个 Key | 适合给 CI 或者临时项目单独建一个 Key |

日常管理也比较省心。管理员可以在「使用日志」里按成员或 Key 查询调用明细，开放了成员统计权限的团队，还能在「数据看板」看到成员的消耗排行和趋势。成员创建的 Key，管理员看得到名称、创建人和额度，也可以禁用，但看不到完整密钥。有人离开时移除这个成员，对方的团队 Key 就会永久失效，其他人不用换 Key。

和 magpie 搭配使用的步骤是这样：

1. 管理员在控制台右上角切换到自己的团队，进入「团队管理」，点「邀请成员」，填写对方的邮箱和每月预算
2. 成员用受邀的邮箱登录并接受邀请，在右上角切换到这个团队，再到「令牌管理」创建自己的 Key
3. 成员在自己电脑上的 magpie 里添加 APINebula，填入刚创建的团队 Key

如果成员之前已经在 magpie 里添加过个人 Key，要记得换成团队 Key。费用算在谁头上只看请求用了哪个 Key，在控制台切换团队，不会改变 magpie 里已经保存的那个。复制团队 Key 之后运行下面这条命令就能替换：

```
pbpaste | magpie provider key apinebula -
```

这个功能目前也有一些限制。一个团队最多 10 个名额，管理员和还没接受的邀请都算在内，邀请的有效期是 7 天；除了自己创建的团队，每个人只能再加入一个。成员自己看不到本月还剩多少预算，需要找管理员查。所以它更适合小团队。

### 测试供应商和指定模型

「获取模型」能列出一长串模型，手上的 K...