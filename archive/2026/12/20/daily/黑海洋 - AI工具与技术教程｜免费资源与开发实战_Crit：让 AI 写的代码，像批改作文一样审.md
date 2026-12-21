---
title: Crit：让 AI 写的代码，像批改作文一样审
url: https://blog.upx8.com/Crit-AI
source: 黑海洋 - AI工具与技术教程｜免费资源与开发实战
date: 2026-12-20
fetch_date: 2026-12-21T08:02:05.224811
---

# Crit：让 AI 写的代码，像批改作文一样审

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
Crit：让 AI 写的代码，像批改作文一样审

# Crit：让 AI 写的代码，像批改作文一样审

[资源](https://blog.upx8.com/Free)
12-20
·
约 16 分钟
·
黑海洋
·

4,024

> 项目：`tomasz-tomczyk/crit`（MIT 开源） 一句话：给 AI 编程助手做一个人性化的审阅界面——改哪儿一眼看见，哪儿不对点一下说，AI 马上照办。

---

## 一、先说说痛点

##

现在用 AI 写代码，流程差不多是这样：

1. 你对 AI 说："帮我改一下登录页面。"
2. AI 一顿操作，回你一句："好了，我改了三个文件。"
3. 你打开终端/编辑器一看——**看不懂它到底改了什么**。

想看明白，得自己比较新旧代码；想说"这里不对"，得用文字描述半天——"就是那个判断那里，少了一个空值检查"——AI 听完还可能改错地方。

**问题不在 AI 会不会写，而在"人怎么审"。**

代码改动是文本，计划文档是文本，网页也是文本（HTML），但人读这三种东西的方式完全不一样。把它们一股脑塞进终端输出里，人就会很累。

Crit 就是来解决"审"这一步的。

---

## 二、Crit 到底是什么

**Crit 是一个本地运行的小工具：它把你的 AI 生成的东西变成可以点着写批注的页面。**

* 它是一个单文件程序（Go 写的），下载下来就能用
* **所有数据都在你自己电脑上**，默认只监听本机 `127.0.0.1`，不上传、不统计、无遥测
* 它不管你用的是哪个 AI 编程工具——Claude Code、Cursor、Copilot、Codex、Cline、Windsurf……只要是能读文件、能执行命令的 agent 都能接
* MIT 开源协议，免费

它最核心的那句话是：

> 对 AI 来说，计划和代码都只是文本；对人来说，审一份计划、审一个网页完全是两码事。Crit 给每种输出配了专门的审阅界面。

---

## 三、它有哪些功能

### 3.1 四种审阅界面，自动切换

你给它什么，它就给你什么看法：

| 命令 | 你审的是什么 | 界面长什么样 |
| --- | --- | --- |
| `crit plan.md` | 一份 Markdown 计划/文档 | 排好版的文档，可以点行评论 |
| `crit` | 当前仓库的代码改动 | 新旧对照的代码 diff，语法高亮 |
| `crit http://localhost:3000` | 正在运行的网站 | 代理你的网站，直接在页面上点选批注 |
| `crit landing.html` | 一个静态 HTML 页面 | 渲染后点击批注 |
| `crit arch.excalidraw` | 一张 Excalidraw 架构图 | 画布上批注，评论钉在图形元素上 |

### 3.2 像 GitHub PR 一样写评论

* **点行号**：在某一行写一条评论
* **拖选范围**：选中一段多行代码写评论
* **行内显示**：评论就显示在被评论的那几行下面，像看 GitHub Pull Request 一样
* **AI 也能写评论**：AI 可以直接用命令行 `crit comment` 往页面上留批注，不用打开浏览器手工拼数据

### 3.3 和 AI 形成闭环

这才是 Crit 的关键：

1. AI 干完活，运行 `/crit` 命令
2. Crit 自动打开审阅页面
3. 你看，你点，你写批注
4. 你说"改吧"——**批注自动送给 AI**
5. AI 照着批注改，改完页面自动刷新
6. 再来一轮……直到你满意

整个过程不需要你复制粘贴、不需要你组织语言描述"哪里不对"。

### 3.4 一键分享给别人看

`crit share plan.md` 会把你的审阅上传，生成一个**公开链接**，别人不用装任何东西，浏览器打开就能看、就能评论。

还可以用 `crit share --wait` 让程序等着——等别人给完意见再继续。适合"我写完了，找同事看一眼"的场景。

### 3.5 和 GitHub PR / GitLab MR 打通

* `crit pull`：把 GitHub PR 或 GitLab MR 的内容拉到 Crit 里审
* `crit push`：把你在 Crit 里写的评论、审阅结论推回 PR/MR
* 支持批准（approve）、请求修改（request-changes），还能同步"已读文件"标记

需要本机装了并登录了 `gh`（GitHub CLI）或 `glab`（GitLab CLI）。

### 3.6 更多顺手的小功能

* **Story Mode**：面对一个几十个文件的大 PR，先让 AI 生成一份"分章节导读"，帮你快速理解整体改了什么（注意：这是解释器，不是审阅器，需要显式请求才运行）
* **Live Mode**：审阅需要登录的页面时，可以转发 cookie（支持浏览器导出的 cookie 文件，也支持连接 Chrome 调试端口复用登录态）
* **Vim 键位**：`j` / `k` 上下移动、`c` 评论、`Shift+F` 完成、`?` 看全部快捷键
* **按分支隔离**：不同分支的审阅记录各自独立
* **草稿自动保存**：写到一半不怕丢
* **实时文件监听**：AI 改了文件，页面原地刷新，还不丢你刚才的位置
* **主题**：浅色/深色代码主题成对切换，偏好记在 cookie 里
* **默认不碰剪贴板**：点"完成审阅"不会偷偷复制东西给你
* **图表支持**：Markdown 里可以渲染 Mermaid 流程图；Excalidraw 手绘图也能审
* **语法高亮**：Shiki 引擎，代码块还能按行拆开单独评论

---

## 四、安装

挑一种就行。

### 方式 1：Homebrew（macOS / Linux）

```
brew install crit
```

### 方式 2：Go 安装

```
go install github.com/tomasz-tomczyk/crit/cmd/crit@latest
```

### 方式 3：直接下载（Windows 推荐）

在 PowerShell 里执行：

```
iwr https://github.com/tomasz-tomczyk/crit/releases/latest/download/crit-windows-amd64.exe -OutFile crit.exe
```

然后把 `crit.exe` 挪到你的 `PATH` 里的某个目录（比如 `C:\Windows\System32` 或者自己配一个目录），这样在任何位置都能直接敲 `crit`。

> ARM 架构的电脑把 `amd64` 换成 `arm64`；用 WSL 的建议直接装 Linux 版。

### 方式 4：Nix

```
nix profile install github:tomasz-tomczyk/crit
```

### 方式 5：从源码编译

需要 Go 1.26 以上：

```
git clone https://github.com/tomasz-tomczyk/crit.git
cd crit
go build -o crit ./cmd/crit
```

---

## 五、上手教程

### 第一步：验证安装

打开终端，输入：

```
crit --version
```

能打印出版本号就说明装好了。

### 第二步：最简单的用法——审一份文档

假设你让 AI 写了一份方案，名叫 `plan.md`。在终端里：

```
crit plan.md
```

浏览器会自动打开一个页面，里面是你这份文档排版好的样子。

**怎么评论：**

1. 鼠标移到某一行旁边，会出现行号
2. 点一下行号，弹出一个输入框
3. 写你的意见，比如"这块顺序反了，应该先登录再查数据"
4. 回车保存，评论就以内联形式挂在那行下面

想一次评论多行？**按住鼠标拖动选中几行**，再写评论。

写完了，点页面上的 **Finish Review**，或者按 `Shift+F`。

### 第三步：审代码改动

在 Git 仓库里，AI 改完代码后，直接运行：

```
crit
```

Crit 会自动检测当前仓库有哪些改动，用**新旧对照**的方式显示：

* 左边是改之前的，右边是改之后的
* 新增的行绿色高亮，删除的行红色高亮
* 页面顶部可以切换"拆分视图 / 统一视图"

同样点行号写评论，可以评论整段。

如果改动太多，看不过来，可以让它只对比某个基准分支：

```
crit --base-branch main
```

### 第四步：审一个运行中的网站

先在另一个终端把你项目跑起来（比如 `npm run dev`，地址 `http://localhost:3000`），然后：

```
crit http://localhost:3000
```

Crit 会把这个网站**代理**过来，并在页面上叠一层审阅层。你可以在真实页面上：

* 点击某个按钮/标题/输入框，直接写评论
* 用命令行按 CSS 选择器写评论：

```
crit comment --selector 'h1' '标题太笼统，换成"用户登录"'
crit comment --selector '#save' --route /settings '保存按钮一直是灰的'
```

> 如果页面需要登录，Crit 打开后看到的是登录页，就需要转发 cookie。具体见后面"进阶"部分。

### 第五步：让 AI 自动跑起来

以上都是手动操作。更省事的是接入 AI 助手：

#### 用 Claude Code

```
claude plugin marketplace add tomasz-tomczyk/crit
claude plugin install crit@crit
```

装好之后，在任何一次 AI 干完活之后，你在 Claude Code 里输入：

```
/crit
```

AI 就会自动启动 Crit、打开审阅页面、**等你审完**，然后把你留下的评论拿去修改，改完再给你看。来回几轮，直到你说 OK。

#### 用其他 AI 工具

Cursor、GitHub Copilot、Codex、Gemini、Qwen、Cline、Windsurf、Aider 等等都能用。思路是一样的，就是在提示里让 AI 调用 `crit` 命令、然后读取审阅结果。

官方说法是：**任何能读文件、能执行命令的 agent 都能接**。

### 第六步：AI 自己写评论

AI 也能直接往审阅里加评论，不用你动手：

```
crit comment src/auth.go:42 '这里缺少空值判断'
crit comment src/handler.go:15-28 '错误处理有问题'
echo '[{"body":"整体方向可以"}]' | crit comment --session abc123 --json
```

格式很直观：`文件:行号` 或者 `文件:起始行-结束行`，后面跟评论内容。

---

## 六、进阶玩法

### 6.1 分享给别人审（异步审阅）

自己拿不准，想让同事看一下：

```
crit share plan.md
```

终端会打印一个链接，别人浏览器打开就能看、能评论。

想让它**等别人回复**：

```
# 分享并等待
crit share --wait plan.md

# 等待已经分享过的审阅
crit fetch --wait

# 等到指定状态或超时为止
crit fetch --wait --until approved,changes_requested --timeout 2h
```

想取消分享：

```
crit unpublish
```

分享默认走 crit.md 服务，支持匿名或 GitHub OAuth 账号；也可以用 `--org` 归到某个组织下。

### 6.2 与 GitHub PR / GitLab MR 同步

```
# 拉取当前分支关联的 PR / MR
crit pull

# 指定 PR 编号
crit pull 42

# 明确指定是 GitLab 的 MR
crit pull --forge gitlab 42

# 把审阅推回 PR/MR
crit push

# 先预览会推什么，不真的发
crit push --dry-run

# 批准 / 请求修改
crit push --event approve 42
crit push --event request-changes --forge gitlab 42
```

如果 PR 太大，先看导读：

```
crit story
```

（story mode 需要调用 LLM，会产生额外费用；只在你想用时才显式运行。）

### 6.3 审阅需要登录的页面（Live Mode）

```
# 方式 A：直接传一个 cookie 值
crit live http://localhost:4000/dashboard --cookie "_crit_key=abc123"

# 方式 B：从文件读取 cookie
crit live http://localhost:4000/dashboard --cookie-file .crit/live-cookies.txt

# 方式 C：连接你已经登录的 Chrome（需先开远程调试端口 9222）
crit live http://localhost:4000/dashboard --cdp-url http://127.0.0.1:9222
```

也可以把这些写进配置文件，省得每次敲。

### 6.4 常用管理命令

```
# 查看当前审阅状态（审阅文件在哪、后台进程在不在）
crit status

# 从历史审阅里挑一个重新打开
crit resume

# 查看累计审阅统计
crit stats

# 清理过期的审阅文件
crit cleanup

# 停掉所有后台进程
crit stop --all
```

### 6.5 让 AI 可以"实时回复"你的评论（实验性）

在评论里点 **Send now**，Crit 会把评论内容通过 stdin 交给 AI，把 AI 的输出作为回复贴在评论区。AI 要是改了文件，页面还会自动刷新。

AI 的启动命令**只能写在全局配置 `~/.crit.config.json` 里**，项目级配置不能设置——这是为了防止恶意仓库偷偷执行命令。

常见的 `agent_cmd` 写法：

| AI 工具 | 命令 |
| --- | --- |
| Claude Code | `claude -p` |
| OpenCode | `opencode run` |
| Cline | `cline --pipe` |
| Aider | `aider --message-file -` |
| Cursor（实验性） | `cursor --pipe` |

Claude Code 有多种权限模式可选：`claude --dangerously-skip-permissions -p`（全权限，适合可信仓库）、`claude --allowedTools Edit,Read,Bash,Write,Glob,Grep -p`（选择性授权）、`claude -p`（只读，不能改文件）。

---

## 七、配置与常用参数

### 配置文件放哪

* **全局配置**：`~/.config/crit/config.json`
* **项目配置**：仓库根目录的 `.crit.config.json`

优先级：**命令行参数 > 项目配置 > 全局配置**。

生成一份配置模板：

```
crit config --generate > ~/.config/crit/config.json
```

查看当前生效的配置：

```
crit config
```

### 常用命令行参数

| 参数 | 作用 |
| --- | --- |
| `--port 47800` | 指定端口（支持端口范围，如 `47800-47819`） |
| `--host 127.0.0.1` | 监听地址（默认只本机） |
| `--no-open` | 启动后不自动打开浏览器 |
| `--output 目录` | 审阅数据存放位置 |
| `--base-branch main` | diff 的基准分支 |
| `--title 标题` | 浏览器标签页标题 |
| `--quiet` | 少打印提示信息 |
| `--vcs git` | 指定版本控制后端（支持 `git`、`sl`、`jj`） |
| `--no-ignore` | 临时忽略所有忽略规则 |

### 环境变量

| 变...