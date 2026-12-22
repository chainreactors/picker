---
title: AI 指挥 AI：让 WorkBuddy 给 DSH 派单干活
url: https://blog.upx8.com/AI-AI-MCP-WorkBuddy-DSH
source: 黑海洋 - AI工具与技术教程｜免费资源与开发实战
date: 2026-12-21
fetch_date: 2026-12-22T08:09:02.653174
---

# AI 指挥 AI：让 WorkBuddy 给 DSH 派单干活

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
AI 指挥 AI：让 WorkBuddy 给 DSH 派单干活

# AI 指挥 AI：让 WorkBuddy 给 DSH 派单干活

[资源](https://blog.upx8.com/Free)
12-21
·
约 15 分钟
·
黑海洋
·

4,417

> 项目地址：https://github.com/hadis898/wb-dsh-orchestrator （MIT，零 npm 依赖，CI Windows + Ubuntu 全绿） 一句话：主控用 WorkBuddy 拆任务、写验收、审结果，执行交给 DeepSeek Harness（DSH）的 headless worker，中间用 MCP 接起来。

## 为什么让两个 AI 一起干活

平时写代码，一个 Agent 要同时干三件事：听懂需求、写代码、检查对不对。问题是这三件事的“合适模型”和“合适上下文”并不一样：

* 拆需求、写验收标准、看结果，需要的是全局视角和较长对话；
* 写几百行代码、跑测试、改到全绿，需要的是能长时间动手的执行环境和尽量干净的上下文。

于是就有了“大脑 + 工人”的分工：**WorkBuddy 当主控，DSH 当工人**。我希望的体验是：我一句话提目标，主控自动写任务单、派给 DSH、盯状态、亲自动手跑验收、不合格打回，最后拿真实 diff 和测试结果来找我确认。

现成的桥要么是反方向（把外部模型塞进某个宿主里当 provider），要么需要手动复制粘贴。所以我干脆自己写了一个编排器：**wb-dsh-orchestrator**，一个零 npm 依赖的 MCP stdio 服务，7 个工具，把“派单 → 验收 → 打回 → 合并”做成带状态机的流水线。

## 架构：一条 MCP 流水线

```
你（一句目标）
  │
  ▼
WorkBuddy（主控：写任务单、盯状态、验收、汇报）
  │  MCP stdio（JSON-RPC 2.0）
  ▼
wb-dsh-orch（编排器：契约校验 / git worktree / worker 驱动 / 验收门禁 / 状态落盘）
  │  spawn：dsh --profile headless --patch <overlay> --json -
  ▼
DSH headless worker（DeepSeek 模型 + 读写文件 / Shell 工具）
  │  只允许改 allowed_paths
  ▼
独立 git worktree（分支 dsh/<task_id>）
```

WorkBuddy 能看到的 7 个工具：

| 工具 | 作用 |
| --- | --- |
| `dispatch_task` | 校验契约 → 建 worktree 和任务分支 → 启动 DSH worker，返回 `task_id` |
| `get_task` | 查状态、轮次、耗时、最近错误、最近验收结论 |
| `get_result` | 取最后一轮的汇报、改动文件、diff 统计、验收历史 |
| `verify_task` | 在 worktree 里重跑验收命令、检查改动是否越界，出 `pass/fail` |
| `rework_task` | 带着失败原因续跑同一个 DSH 会话（轮次 +1，受 `max_rounds` 限制） |
| `finish_task` | `merge` / `discard` / `keep` |
| `list_tasks` | 列任务 |

### 四个关键设计

**1. 任务单是契约，不是散文。**

`dispatch_task` 的入参就是一份可校验的契约，缺必填字段直接拒绝：

```
repo: C:/path/to/project          # 要求是 git 仓库且工作区干净
goal: 在 ipquery/ 下实现纯标准库 IP 查询包
allowed_paths: [ipquery/**]        # 允许改动的路径/glob，越界即验收失败
acceptance:                        # 机器可执行的验收命令
  - python -m unittest discover -s tests -t . -v
context_refs: [README.md, tests/]  # 只传路径引用，不贴正文
constraints:
  - 仅使用 Python 标准库
  - tests/ 只读，不得修改
max_rounds: 4
timeout_min: 30
verify_timeout_s: 120
```

**2. 每个任务一个 git worktree，工人不直接碰主工作区。**

任务分支 `dsh/<task_id>` 从 `base` 切出，worker 在 `~/.wb-dsh-orchestrator/worktrees/<task_id>` 里改文件。只有 `finish_task(merge)` 才会进入主分支，而且要求验收通过、主仓库干净且仍在基线分支。

**3. 验收是硬门禁，不信 worker 的文字汇报。**

`verify_task` 做两件事：

* 在 worktree 里逐条重跑 `acceptance`，记录退出码、耗时、输出尾部；
* 取 `git diff --name-only <base_sha>` 加上未跟踪文件，逐个对照 `allowed_paths`，越界文件直接列出来。

全部命令退出码为 0 且没有越界文件，才判 `pass`。DSH 在 `final` 里写的“已完成、测试全过”只当参考，不当证据。

**4. worker 用的模型跟随 DSH 设置。**

DSH 的 `headless` profile 有自己的一套默认模型，不会自动跟随界面里选的模型。我的做法是：每次派新任务时，读取 DSH 桌面端/网页端 profile 的 `cordis.patch.yml`，取出：

* `agent-default-model` 的 `provider` / `model`；
* 如果是自定义中转商，连同 `llm-pi-ai.providers.<provider>` 的 `baseURL` / `apiKeyEnv` 定义一起取出；

拼成一个 overlay，用 `dsh --profile headless --patch <overlay>` 启动 worker。这样你在 DSH 界面里换了模型，新派的任务立即跟着换；已经派出的任务保持派单时的模型，不会中途漂移。

## 把它装起来

前置：Node.js ≥ 22，机上有 `dsh` CLI，DSH 已配置可用模型；不需要开着 DSH 桌面应用。

```
git clone https://github.com/hadis898/wb-dsh-orchestrator.git
cd wb-dsh-orchestrator

# 自检：dsh / git / 目录 / profile
node bin/wb-dsh-orch.mjs doctor

# 端到端测试（用 fake worker，不调模型，14 项检查）
npm test
```

给 WorkBuddy 接入，编辑 `~/.workbuddy/mcp.json`（把路径换成本项目 `bin/wb-dsh-orch.mjs` 的绝对路径）：

```
{
  "mcpServers": {
    "wb-dsh-orch": {
      "command": "node",
      "args": ["C:/path/to/wb-dsh-orchestrator/bin/wb-dsh-orch.mjs", "serve"]
    }
  }
}
```

保存后在 WorkBuddy 连接器管理页信任这个服务，再把 `skill/SKILL.md` 复制到 `~/.workbuddy/skills/wb-dsh-orch/SKILL.md`，重开会话。

技能默认**只在点名时触发**：

* “做一个 IP 查询工具，让 DSH 干。” → 加载技能，派给 DSH；
* “这个活交给 DSH / 用 wb-dsh-orch 做” → 同上；
* 不提 DSH → WorkBuddy 全部自己完成，不碰编排器。

> 一个注意点：DSH 的 `headless` profile 默认把凭据服务关掉了，worker 会报 `MISSING_CREDENTIAL`。在 `~/.dsh/profiles/headless/cordis.patch.yml` 里加上 `- id: credentials` / `disabled: false`，让它能读 `~/.dsh/.credentials.yaml` 就行。

## 实战：让它写一个 IP 查询工具

我实际发的只有一句：

> 做一个 IP 查询工具，让 DSH 干。

接下来发生的事：

1. **22:17:48** WorkBuddy 先当“甲方”：写 `README.md` 规格、`tests/` 三个测试文件共 41 个用例、`.gitignore`，`git init` 提交作为验收基线；
2. **22:17:55** 调 `dispatch_task`，任务 `task-20261221-221755-0b185f` 建好 worktree 和分支，模型自动跟随 DSH 设置（`wbzai/deepseek-v4.1-flash`）；
3. **22:18** 第 1 轮 3 秒即失败：`MISSING_CREDENTIAL`——`headless` profile 默认禁用了 `credentials` 服务；
4. **22:18–22:21** WorkBuddy 自己查 DSH 源码定位原因，改 `~/.dsh/profiles/headless/cordis.patch.yml` 启用 credentials，再用 `dsh --profile headless` 探针验证通过；
5. **22:21:26** 调 `rework_task` 打回，反馈写明“上一轮因缺凭据没改动，请从头按 README 实现”；
6. **22:21–22:22** DSH 在 worktree 里写出 `ipquery/` 5 个文件 510 行：`normalize_ip`、`special_category`、`IpInfo`、`TTLCache`、`query_ip`、`IpApiProvider`、`get_public_ip` 和 CLI，41 个用例全绿；
7. **22:22:34** `verify_task` 判 `pass`，越界文件为空；
8. **22:26** 我在会话里说了句“合并”，`finish_task(merge)` 自动 commit worktree 改动、合并进 `main`（merge commit `a0c5009`），worktree 和任务分支自动清理。

整套编排器本身的验证：`node test/e2e.mjs` 14 项端到端检查全过（契约拒绝、脏仓库拒绝、首轮验收失败、未过验收禁止 merge、打回、二轮通过、合并后清理、worker 事件报错识别、模型路由解析、MCP 协议握手），GitHub Actions 在 Windows 和 Ubuntu 两个 runner 上也是全绿。

## 踩过的五个坑

**坑 1：退出码是 0，但其实失败了。** `dsh --json` 在缺少凭据时输出了一条 `turn_end` 事件，`reason.kind = "error"`，但进程退出码是 0。所以编排器不能只看退出码，必须解析事件流：`{"type":"session"}` 拿 `sessionId`，`{"type":"status","phase":"turn_end","reason":...}` 判错误，`{"type":"final"}` 拿汇报文本。任务单通过 stdin（`-`）喂进去，也顺便绕开了 Windows 命令行引号和中文转义的问题。

**坑 2：headless profile 默认不读凭据。** 你以为 DSH 桌面端能聊天，CLI 就能跑；结果 `dsh --profile headless` 第一轮直接 `MISSING_CREDENTIAL`。原因是 `dsh-headless` 默认禁用了文件凭据服务，得在 headless 的 `cordis.patch.yml` 里显式打开。

**坑 3：`.workbuddy/` 把主仓库弄“脏”了。** WorkBuddy 会在工作区写自己的 `.workbuddy/memory/`，它的 git 状态是未跟踪。`finish_task(merge)` 要求主仓库干净，结果被这个目录挡住，报“主仓库工作区不干净”。修法是主仓库检查忽略 `.workbuddy/`，合并和派单都能正常过。

**坑 4：worker 只改工作区，不 commit。** DSH 改完文件、跑完测试，工作区是脏的，但任务分支的 tip 还停在 base。直接 `git merge` 会显示 Already up to date，然后清理 worktree 时把改动丢掉。修法：合并前若 worktree 有未提交改动，先 `git add -A && git commit` 到任务分支，再 `git merge --no-ff`。

**坑 5：worker 刚退出、还没落盘的竞态。** 子进程 exit 后 pid 马上失效，但 `.then()` 里写最终状态还要几毫秒。这期间 `get_task` 去做 pid 存活检查，会把任务误判成 `failed`，随后又被落盘覆盖回 `completed`。修法是在进程内维护一个 inFlight 集合，已被当前进程接管的 pid 不做失联判定；服务重启后集合为空，失联任务才会正确收敛为 `failed`。

顺手还修了一个体验问题：技能最初叫 `wb-dsh-orchestrator`，用户说“用 wb-dsh-orch”时技能名对不上，模型只能先调 `Skill("wb-dsh-orch")` 失败再自己搜 MCP 工具。现在技能名直接改成 `wb-dsh-orch`，和工具前缀一致，一次命中。

## 账本：为什么“大脑”的 token 反而比工人多

跑完上面那个任务，我拿真实日志算了两边的 token：

| 指标 | WorkBuddy（主控） | DSH worker | 倍数 |
| --- | --- | --- | --- |
| 模型调用步数 | 45 | 6 | 7.5× |
| 输入 token 总计 | 4,361,862 | 156,124 | 27.9× |
| ├ 缓存命中 | 4,183,808 | 138,240 | 30.3× |
| └ 非缓存输入 | 178,054 | 17,884 | 10.0× |
| 输出 token | 30,678 | 9,120 | 3.4× |
| 总 token | 4,391,540 | 165,244 | 26.6× |
| 单步上下文 | 5.9 万 → 12.2 万 | 1.4 万 → 3.2 万 | — |

看起来反直觉，其实合理：

* **主控每步重发全部上下文**：系统提示、技能目录、工具定义、完整对话历史，单步 6–12 万 token，45 步就是 439 万；DSH worker 上下文小、只调 6 步，总共 16.5 万。
* **主控的步数里大部分是管理和排障**：按阶段拆，写规格/测试夹具 + 派单 8 步；等首轮 + 排查凭据 + rework 21 步（输入 196 万，输出只有 7,486——几乎没产代码）；等二轮 + 验收 + 读文件 + 汇报 9 步；合并 7 步。
* **轮询很贵**：每次 `sleep 45` 后调一次 `get_task`，都是一次带着 10 万上下文的新模型调用。
* **原始 token ≠ 真实花费**：主控输入 96% 是缓存命中，DSH 也有 88.5%，计费时缓存价远低于原价。

一句话：项目经理开会 45 轮，每轮把项目背景重讲一遍；工程师 6 轮把代码写完。**token 多花在“复述背景”上，真正产代码的是 DSH。**

## 什么时候值得让 AI 指挥 AI

值得用：

* 多文件实现/改动、能写出机器可执行的验收命令（测试、typecheck、构建）；
* 想让主控保持轻量或换模型，执行交给 DSH；
* 需要隔离环境（worktree / 分支）和可回溯的执行证据。

不建议用：

* 单文件小改、改文案、问答——主控自己做完更快；
* 需求还模糊、探索性调研——任务单写不出来，验收也没法定；
* 高频轮询的小任务——主控步数一多，token 反而比直接干更贵。

接下来想做的优化：给编排器加一个 `wait_task` 长轮询工具（一次 MCP 调用阻塞到完成，省掉多轮轮询）；把验收证据精简成 `diff --stat` + 关键输出（别...