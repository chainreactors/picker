---
title: 用 DeepSeek 指挥 ChatGPT 干活：DeepSeek Harness（DSH）新手保姆级教程
url: https://blog.upx8.com/DeepSeek-ChatGPT-DeepSeek-Harness
source: 黑海洋 - AI工具与技术教程｜免费资源与开发实战
date: 2026-12-20
fetch_date: 2026-12-21T08:02:03.729430
---

# 用 DeepSeek 指挥 ChatGPT 干活：DeepSeek Harness（DSH）新手保姆级教程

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
用 DeepSeek 指挥 ChatGPT 干活：DeepSeek Harness（DSH）…

# 用 DeepSeek 指挥 ChatGPT 干活：DeepSeek Harness（DSH）新手保姆级教程

[资源](https://blog.upx8.com/Free)
12-20
·
约 11 分钟
·
黑海洋
·

5,275
·
[1 条评论](#comments)

![用 DeepSeek 指挥 ChatGPT 干活：DeepSeek Harness（DSH）新手保姆级教程](https://i0.wp.com/cdn.skyimg.net/up/2026/12/20/c5ded5022e176fae42118562c9863960.webp)

> 适合零基础：照着复制命令就能搭起来。 本文基于 2026-12-20 的版本：DSH `0.3.0-rc.4`、插件 `dsh-plugin-subscriptions` `0.11.1`。DSH 还在开发者预览阶段，界面和命令会变，以你实际看到的为准。

---

## 一、这套方案到底在干什么

一句话：**在主对话里用 DeepSeek 当"项目经理"，负责听懂需求、拆任务、检查结果；具体干活时，把子任务派给"子代理"，子代理的模型换成 ChatGPT。**

打个比方：

* **DeepSeek = 项目经理**：便宜、脑子活，负责拆活、定标准、验收。
* **ChatGPT = 外包工程师**：干活能力强，用你已有的 ChatGPT Plus / Pro 订阅额度，不额外花 API 钱。
* **DeepSeek Harness（简称 DSH）= 办公室**：它们俩在同一间办公室里协作，能读写你电脑上的项目文件、跑命令。

需要准备的东西：

| 要准备什么 | 说明 |
| --- | --- |
| 一台电脑 | Windows / macOS / Linux 都行 |
| Node.js | 版本必须满足 `^24.22.3` 或 `>=26.13.1`（DSH 官方要求），用 `node -v` 自查 |
| DeepSeek API Key | 用官方Key或者中专都行，给主模型用，按量计费很便宜 |
| ChatGPT 账号 | 用官方Key或者中专都行（走 Codex 通道，用订阅额度，不用 OpenAI API Key） |

首次搭建大概 15–30 分钟，搭完以后每次直接开聊。

---

## 二、先看懂原理（30 秒）

```
你
 │  提需求
 ▼
DSH 主会话（模型：DeepSeek）
 │  ① 拆任务   ② 验收结果   ③ 跟你对话
 │  调用 subagent 工具，显式指定：provider=codex，model=ChatGPT 模型
 ▼
子代理（模型：ChatGPT，走你的订阅）
 │  读文件 / 写代码 / 跑命令 / 查资料
 ▼
结果交回 DeepSeek → DeepSeek 检查合格后汇总给你
```

整套方案只靠两个零件：

1. **`dsh-plugin-subscriptions` 插件**：把 ChatGPT（Codex 通道）等订阅接进 DSH，登录一次就能当模型供应商用。
2. **DSH 自带的"子代理模型选择"设置**（配置项 `subagent-model-selection-settings`）：规定子代理允许用哪些模型。不打开它，子代理会默认跟着主会话用 DeepSeek，就指挥不动 ChatGPT 了。

---

## 三、第一步：安装并启动 DSH

打开终端（Windows 用 PowerShell 或 Git Bash 都行），依次执行：

```
# 1. 检查 Node 版本，必须是 v24.22.3 以上（或 26.13.1+）
node -v

# 2. 全局安装 DSH
npm install -g @deepseek-ai/dsh

# 3. 启动 Web 界面
dsh web
```

启动后浏览器打开 `http://127.0.0.1:3080`。

> 不想全局安装也行：把后面所有 `dsh` 换成 `npx @deepseek-ai/dsh`，例如 `npx @deepseek-ai/dsh web`。

打开网页后先点 **选择工作区**，把你自己的项目文件夹加进来并选中。不选工作区，输入框是灰色的，发不了消息。

---

## 四、第二步：接上 DeepSeek（主模型）

1. 打开 **设置 → 模型**。
2. 在 **DeepSeek API** 卡片里填入你的 DeepSeek API Key，保存。
3. 回到会话界面，在模型选择器里选一个 DeepSeek 模型（选完后它会成为新会话的默认模型）。

至此，主会话的"大脑"就是 DeepSeek 了。

---

## 五、第三步：装桥接插件，把 ChatGPT 订阅接进来

在终端执行（先不用关掉正在运行的 `dsh web`，装完再重启）：

```
dsh plugin --profile web add dsh-plugin-subscriptions
```

装完后，回到终端按 `Ctrl + C` 停掉 DSH，再重新执行：

```
dsh web
```

然后：

1. 打开 **设置 → 订阅**（英文界面是 Settings → Subscriptions）。
2. 找到 **Codex**（就是 ChatGPT Plus / Pro 这一路），点登录，浏览器会弹出 ChatGPT 授权页面，用你的 ChatGPT 账号登录。
3. 登录成功后，ChatGPT 的模型会自动出现在模型选择器里。在 **设置 → 订阅** 里能看到账号、额度和用量。

> 认准路由名：**ChatGPT 在这套插件里的 provider 名字叫 `codex`**，不是 `chatgpt`。后面所有配置都写 `codex`。

---

## 六、第四步：打开"子代理换模型"开关（关键一步）

到这里，ChatGPT 已经是一个可选模型了，但子代理默认还是跟主会话一样用 DeepSeek。要允许子代理改用 ChatGPT，得把它加进"子代理允许列表"。两种方法二选一。

### 方法 A：点界面（推荐新手）

1. 打开 **插件** 页，找到 **子代理** 的设置。
2. 启用 **模型选择**。
3. 在允许列表里，把 `codex` 路由下的模型（你在模型列表里看到的真实模型 ID）逐个加进去，保存。

### 方法 B：改配置文件（更稳，适合批量加）

打开这个文件（Windows 是 `C:\Users\你的用户名\.dsh\profiles\web\cordis.patch.yml`，macOS / Linux 是 `~/.dsh/profiles/web/cordis.patch.yml`）。

* 如果文件里只有一行 `[]`，整个替换成下面内容；
* 如果里面已经有别的配置，就在列表末尾追加 `- id: subagent-model-selection-settings` 这一整条。

```
- id: subagent-model-selection-settings
  config:
    enabled: true
    allowedModels:
      - provider: codex
        model: 换成你在模型列表里看到的ChatGPT模型ID
```

> `model` 必须写成真实 ID，从 **设置 → 模型** 里展开 Codex 分组复制。写错或留空会报错 `INVALID_MODEL_SELECTION_SETTINGS`。 改完保存，重启一次 `dsh web`。

---

## 七、第五步：第一次派活

1. 新建一个会话，确认模型选择器里选的是 **DeepSeek**（不是 ChatGPT）。
2. 把下面这段提示词复制进输入框，最后一行换成你真正想干的活：

```
你是总负责人。先自己把需求拆成 2 到 4 个可验收的小任务，然后对每个任务调用 subagent 工具，
显式指定 provider=codex、model=这里填你放行的ChatGPT模型ID，派给子代理执行。
子代理返回结果后你来检查，不合格就打回重做或自己修正，最后汇总给我。

需求：帮我把这个项目里所有的 TODO 注释整理成一份清单，并为其中最容易的一项补上实现。
```

3. 发送。DeepSeek 会先思考拆解，然后调用 `subagent` 工具把活派给 ChatGPT，子代理干完把结果交回来，DeepSeek 验收后给你最终答复。

想确认配置成功，可以先发一句：

```
调用 list_subagent_models 工具，把允许子代理使用的模型列出来给我。
```

能看到 `codex` 路由下的模型就对了；看不到说明第四步没配好。

---

## 八、怎么分工效果最好

**派给 ChatGPT 的活（适合外包）：**

* 需求明确、能写清验收标准的大块任务：写一个模块、补一批测试、批量重构、按模板写文档初稿、查资料写调研。

**DeepSeek 自己干的活（适合项目经理）：**

* 拆解需求、做技术取舍、小修小改、审 ChatGPT 交回来的代码、给你汇报。

**派工单模板**（发给 DeepSeek 时把这些写清楚，它转述给子代理更不容易跑偏）：

```
任务：（要做什么）
产出物：（文件路径 / 格式 / 在哪里）
验收标准：（能执行的检查，例如 npm test 全部通过、新增测试至少 3 条）
不能碰：（不要改哪些文件或目录）
完成后回报：（改了哪些文件、跑了什么命令、输出是什么）
```

---

## 九、常见问题排查

| 现象 | 原因 | 解决 |
| --- | --- | --- |
| 终端说 `dsh` 不是内部或外部命令 | 没全局安装，或 npm 全局目录不在 PATH | 重新运行 `npm install -g @deepseek-ai/dsh`，重开终端；或改用 `npx @deepseek-ai/dsh ...` |
| 启动报 Node 版本不满足 | Node 太旧 | 升级到 24.22.3 以上（或 26.13.1+） |
| 设置里找不到"订阅" | 插件没装上，或装完没重启 | 运行 `dsh plugin --profile web list` 查看是否在列表里，然后重启 `dsh web` |
| 模型选择器里没有 ChatGPT 模型 | 没登录，或列表没刷新 | 到 设置 → 订阅 登录 Codex；在"编辑模型列表"里点刷新 |
| 子代理派活报 `MODEL_ROUTE_NOT_ALLOWED` | 子代理模型选择没开启，或该模型没进允许列表 | 回到第四步，启用并把模型加进 `allowedModels` |
| 报 `INVALID_MODEL_SELECTION_SETTINGS` | 开了模型选择但允许列表为空或写了几条无效/重复的 | 至少放一条合法路由，provider/model 都写对 |
| 子代理还是拿 DeepSeek 在干活 | 主模型派活时没显式指定模型 | 提示词里写死 `provider=codex、model=...`；或装下面的导演插件设默认值 |
| ChatGPT 子代理干到一半停了 | ChatGPT 订阅触发了 5 小时 / 每周限额 | 到 设置 → 订阅 看用量，等额度恢复或换模型 |

---

## 十、选装增强（用顺手了再加）

| 插件 | 星数 | 作用 | 安装 |
| --- | --- | --- | --- |
| `SeverusZh/dsh-plugin-subagent-director` | 27★ | 给子代理设**默认**供应商和模型，还能做"角色卡"（固定提示词 + 固定模型），主模型不用每次口述 | `dsh plugin --profile web add dsh-plugin-subagent-director` |
| `angel291592/dsh-submodel` | 88★ | 按特长/限额自动给子任务挑模型、失败自动换下一个渠道 | `dsh plugin --profile web add dsh-submodel` |
| `piecuzwhynot/dsh-external-workers` | 新项目 | 让本机 Codex CLI 带着自己的工具链整段跑仓库级长任务，作业重启不丢 | 见其 GitHub README 的 release 安装命令 |

装了导演插件后，可以在它的设置页把子代理默认模型直接设为 `codex` 下的模型，以后不用在提示词里反复写 `provider=codex`。

---

## 十一、命令速查

```
# 查看 Node 版本
node -v

# 安装 / 启动 DSH
npm install -g @deepseek-ai/dsh
dsh web

# 安装桥接插件（ChatGPT 订阅 → DSH）
dsh plugin --profile web add dsh-plugin-subscriptions

# 查看已装插件
dsh plugin --profile web list

# 卸载回退
dsh plugin --profile web remove dsh-plugin-subscriptions
```

记住一句话：**主模型用 DeepSeek，子代理模型用 `codex`（ChatGPT 订阅），打开 `subagent-model-selection-settings`，派活时显式指定 `provider=codex`。**

收藏

分享

报告错误

分享这篇文章

微信扫一扫

在手机上继续阅读

复制

扫码后直接打开这一页

[插件](https://blog.upx8.com/tag/%E6%8F%92%E4%BB%B6/)
[ChatGPT](https://blog.upx8.com/tag/ChatGPT/)
[AI](https://blog.upx8.com/tag/AI/)
[模型](https://blog.upx8.com/tag/%E6%A8%A1%E5%9E%8B/)
[DeepSeek](https://blog.upx8.com/tag/DeepSeek/)

[上一篇
Crit：让 AI 写的代码，像批改作文一样审](https://blog.upx8.com/Crit-AI)
[下一篇
Meta Muse Glimmer 1.5 30B 开源：本地跑的 Agent 模型，附完整基准核对与 LocModel 部署](https://blog.upx8.com/Meta-Muse-Glimmer-1-5-30B-Agent-LocModel)

## 相关文档

* [ChatGPT 玩梗生成器：让对话截图更有趣
  2025-01-06](https://blog.upx8.com/4642)
* [Toonflow：把剧本、分镜、角色和视频片段放进同一张无限画布
  02-10](https://blog.upx8.com/Toonflow-AI)
* [DeepSeek Harness 破甲 网络安全红队工具（dsh-purge）
  10-25](https://blog.upx8.com/DeepSeek-Harness-dsh-purge)
* [给编码 Agent 装一张嘴：DSH 语音 AI 女友完整搭建教程
  11-02](https://blog.upx8.com/Agent-DSH-AI)

## 评论与补充1

有问题或想补充的，写在下面 · 选中正文文字再点「报告错误」会自动引用

* L![](/usr/uploads/avatar/a64c828c45226270c6637f2d87206088aa0559f0.webp?v=1797773576)

  **liujing**#1昨天 21:32Chrome 148 · Windows 10/11回复

  大神牛逼

回复
取消

请勿填写此栏

就事论事，别发广告 · 正常评论
发表评论

本文目录

* [一、这套方案到底在干什么](#%E4%B8%80%E3%80%81%E8%BF%99%E5%A5%97%E6%96%B9%E6%A1%88%E5%88%B0%E5%BA%95%E5%9C%A8%E5%B9%B2%E4%BB%80%E4%B9%88)
* [二、先看懂原理（30 秒）](#%E4%BA%8C%E3%80%81%E5%85%88%E7%9C%8B%E6%87%82%E5%8E%9F%E7%90%86%EF%BC%8830-%E7%A7%92%EF%BC%89)
* [三、第一步：安装并启动 DSH](#%E4%B8%89%E3%80%81%E7%AC%AC%E4%B8%80%E6%AD%A5%EF%BC%9A%E5%AE%89%E8%A3%85%E5%...