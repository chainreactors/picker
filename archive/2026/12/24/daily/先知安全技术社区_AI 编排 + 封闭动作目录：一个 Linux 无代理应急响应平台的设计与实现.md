---
title: AI 编排 + 封闭动作目录：一个 Linux 无代理应急响应平台的设计与实现
url: https://xz.aliyun.com/news/93844
source: 先知安全技术社区
date: 2026-12-24
fetch_date: 2026-12-25T08:17:26.127944
---

# AI 编排 + 封闭动作目录：一个 Linux 无代理应急响应平台的设计与实现

[先知社区](/)[文章](/news)[视频](/course)[众测](/vuln)[赛事](/agent)[技能](/skills)[墨白](/mobai)[活动](/events)[名人堂](/hof)[积分商城](/points-mall)

[写文章](/write)

点赞

收藏

打赏

复制链接

有用收藏打赏分享

# AI 编排 + 封闭动作目录：一个 Linux 无代理应急响应平台的设计与实现

[![](/images/default-avatar.png)一个番号而已哇](/users/65214)·2026-12-24 10:39·33 分钟·153·北京·安全工具

AutoSentry是基于Go的Linux无代理应急响应平台，通过SSH直连主机，利用LLM从封闭命令目录编排动作，结合正则拦截与人审队列保障安全。

Linux 主机出事时，值班员通常自己 SSH 上去，翻进程、计划任务、登录日志，再把结论抄进文档。命令散落在个人笔记里，杀进程、封地址这类动作有没有人看过，事后也说不清。

我把这套动作收进一个网页，名字叫 LinuxSentry。程序名是 AutoSentry，浏览器打开本机 `8088` 端口。主机不装 Agent，平台用 SSH 连上去。只读检查可以自动跑，会改主机的动作先停在人工审批。数据在服务端 SQLite，主机上不留常驻采集进程。

下面按值班顺序写：先把四个分区和每个页面说清楚，再用一台 Ubuntu 26.04 虚拟机把这些页面串起来。这台机器的地址是 `192.168.144.131`，SSH 身份是 root。12 月 22 日对它问过「帮我全面排查下该主机」。查完之后，发现页上堆了 27 条，严重 7、高 16。真正要跟的线索很少。要把告警拆开，得先知道每个模块当时给出了什么，再对照脚本和原文。

当前侧栏比图1多了两项：安全作业里的「采集归档」，平台管理里的「平台日志」。图1仍能看出四个分区怎么分工。

![](https://xzfile.aliyuncs.com/2026/12/24/1028/f233f18e-5765-48a2-a580-6c39f945bf2e.png)

图1 LinuxSentry 功能架构。

上面是工作台、安全作业、能力中心、平台管理。下面写了只读排查、写操作人审，以及 SSH 和 `/tmp/autosentry-kit` 的落地位置。图上对话区还画着旧开关；当前对话页用的是「只读步骤自动执行」，技能和工具包由问法触发。

## 四个分区分别管什么

应急排查时不要从菜单从上到下点一遍。先看仪表盘有没有待核发现和待审动作，再连主机、开对话。查完之后，发现、归档、审计、报告各看各的：发现页给标题，归档和审计给原文，报告给路径图。

| 分区 | 页面 | 值班时用来干什么 |
| --- | --- | --- |
| 工作台 | 仪表盘 | 看在线主机、待审、未核发现、工具成功率和最近动作 |
| 工作台 | AI 对话 | 对已连接主机提问；说「排查」才会挂技能和工具包 |
| 安全作业 | 主机管理 | 登记 SSH 主机，点连接后单独打开会话页 |
| 安全作业 | 事件管理 | 一次应急一条时间线，把对话、命令、审批记在一起 |
| 安全作业 | 发现问题 | 规则从回传里抽出来的条目，按严重级别排队 |
| 安全作业 | 人工审批 | 结束进程、临时封 IP、停用服务，批准后才上机 |
| 安全作业 | 采集归档 | 每条命令的完整回传，发现页截断时来这里翻原文 |
| 安全作业 | 审计日志 | 谁在什么时候对哪台机器跑了哪条动作 |
| 能力中心 | 动作目录 | 内置 72 条封闭命令，外置 4 条也会登记进来，网页只能按 ID 执行 |
| 能力中心 | 技能管理 | 排查剧本：触发词、动作清单、给模型的说明 |
| 能力中心 | 技能成效 | 对话实际挂接过的技能，成功 / 部分完成 / 未成功 |
| 能力中心 | 外置工具 | 4 个大脚本，SSH 部署到 `/tmp/autosentry-kit` |
| 能力中心 | 工具监控 | 各动作成功率；超时截断和真正失败分开计 |
| 能力中心 | 排查报告 | 把会话证据画成资产 → 动作 → 发现 → 影响 |
| 平台管理 | 平台日志 | 接口报错、登录失败、SSH 握手失败，只存在内存 |
| 平台管理 | 系统设置 | 模型、SSH 超时、人审开关、账号、拒绝规则、存储 |

## 工作台：先看数字，再开口问。

### 仪表盘

进平台先看仪表盘。上面六个数字是运行中对话、在线主机、发现问题、AI 参与、工具执行成功率、Token 用量。下面是审批队列、各工具成功率、最近活动。数字本身不结案，它告诉你下一步去哪一页。

这次截图时：运行中对话 0，在线主机 0，发现问题 27（待核实，共 27 条），AI 参与 2182，工具执行成功率 92.0%，累计请求 1796、失败 144。审批队列待审批 0、需复核 0、已结束 1。最近活动里能看到 12 月 22 日对虚拟机测试机器跑过「指定目录列表」「读取文件内容」。主机此刻不在线，所以不能接着跑新命令；已经落下的 27 条发现还在，核对应去发现页和归档页。

![](https://xzfile.aliyuncs.com/2026/12/24/1029/485e6db8-9529-42ca-bb91-9c119d0a9ad6.png)

图2 仪表盘。

发现问题 27 条全部待核实，在线主机 0。工具成功率 92.0%，失败 144 次。审批队列已结束 1。最近活动是虚拟机测试机器上的目录和文件读取。

### AI 对话

对话页是排查入口。左侧选主机，勾选「只读步骤自动执行」。输入框下面有暂停、继续、停止：暂停会停在当前步，继续从停下的地方接着查，停止结束这次排查。右下角模式可以选自动判断、仅聊天、主机问答、正式排查。

普通闲聊不上机。问「什么是排查」也不会上机。代码里先看这句话是不是在下排查指令：

```
func InvestigateTrigger(text string) bool {
	q := strings.ToLower(questionOf(text))
	if q == "" {
		return false
	}
	if bundleAsk(q, "排查结果", "排查记录", "排查报告", "上次排查", "刚才排查", "之前排查",
		"检查结果", "检查记录", "检查报告", "上次检查", "刚才检查", "之前检查") &&
		!bundleAsk(q, "重新排查", "再次排查", "再排查", "重新检查", "再次检查", "再检查") {
		return false
	}
	if ToolkitAsk(q) {
		return true
	}
	if strings.HasPrefix(q, "什么是") || strings.HasSuffix(q, "是什么") ||
		bundleAsk(q, "怎么排查", "如何排查", "排查方法", "排查的方法", "排查方式", "排查步骤", "排查思路", "排查流程",
			"怎么检查", "如何检查", "检查方法", "检查的方法", "检查方式", "检查步骤", "检查思路", "检查流程",
			"怎么体检", "如何巡检", "巡检流程", "是什么意思", "什么意思", "怎么理解") {
		return false
	}
	negations := []string{
		"不要排查", "不用排查", "别排查", "先别排查", "不需要排查", "无需排查", "不排查",
		"不要上机", "不用上机", "别上机", "不要调用工具", "不要调用技能", "不用技能", "不要技能",
		"不要检查", "不用检查", "别检查", "先别检查", "不需要检查", "无需检查", "不检查",
		"不要体检", "不用体检", "别体检", "不需要体检", "不要巡检", "不用巡检", "不需要巡检",
		"仅分析", "只分析材料", "只根据材料", "仅根据材料", "只解释", "只回答", "先回答",
	}
	rest := stripWithTail(q, negations, 4)
	return strings.Contains(rest, "排查") || checkInstruction(rest)
}
```

「全面排查」「排查主机」「主机有哪些异常」这种整机问法走 `ForcePackAsk`。它把已启用技能的动作并起来，再并上外置工具，技能 ID 落到 `handbook-check`：

```
func ForcePackAsk(text string) bool {
	if !InvestigateTrigger(text) {
		return false
	}
	q := strings.ToLower(questionOf(text))
	if ToolkitAsk(q) {
		return true
	}
	if bundleAsk(q, "全面", "深入", "深度", "完整", "全量", "整机", "全盘",
		"排查主机", "排查当前主机", "排查这台主机", "排查这台机器", "主机排查",
		"检查主机", "检查当前主机", "检查这台主机", "检查这台机器", "主机检查",
		"做个检查", "做个体检", "巡检",
		"主机存在哪些异常", "主机有哪些异常", "主机有什么问题", "主机存在哪些问题") {
		return true
	}
	topics := []string{"服务", "进程", "端口", "定时任务", "计划任务", "cron", "用户", "登录",
		"内核", "动态库", "文件", "目录", "网络", "连接", "外连", "webshell", "rootkit",
		"容器", "docker", "数据库", "nginx", "apache", "mysql", "redis", "日志", "启动项",
		"持久化", "后门", "挖矿", "木马", "公钥", "ssh", "内存", "磁盘", "cpu"}
	if bundleAsk(q, topics...) {
		return false
	}
	return true
}
```

只说「排查进程」「查一下端口」，`ForcePackAsk` 返回假，模型按主题挑技能。12 月 22 日那次问的是「帮我全面排查下该主机」，所以手册基线和工具包都会跑。

图3 是后来补问的会话：左侧主机是虚拟机测试机器 `192.168.144.131`，当时未连接。会话时间 2026/12/22 16:24:12，用户先问「帮我全面排查下该主机」。应急分析小助手的回复写明：这次要按手册基线对主机做一次全量巡检，覆盖进程、网络、文件及日志等关键区域。

![](https://xzfile.aliyuncs.com/2026/12/24/1029/62b0d3de-3fc1-4347-851a-3c6631dea523.png)

图3 AI 对话。

主机是虚拟机测试机器，截图时未连接。会话里保留了「帮我全面排查下该主机」，以及小助手对全量巡检范围的说明。底部有暂停、继续、停止，模式是自动判断。

## 安全作业：主机、事件、发现、审批、归档、审计

### 主机管理

主机必须先登记。设置里勾了「只允许已登记主机」，未登记地址一律拒绝执行。登记时填名称、地址、端口、SSH 用户。点「连接」只打开 SSH，不会马上跑排查命令。连接成功后，这台机器会单独打开会话页，可以在上面点单条动作。

当前库里有两台：腾讯云 `root@124.221.84.46:22`，虚拟机测试机器 `root@192.168.144.131:22`。截图时两台都是未连接。后面的排查证据来自虚拟机测试机器。主机页见图4。

![](https://xzfile.aliyuncs.com/2026/12/24/1030/2198c5e2-17e7-46eb-a7ad-c169629d8ea9.png)

图4 主机管理。

虚拟机测试机器登记为 `root@192.168.144.131:22`，状态未连接。上面还有一台腾讯云主机，同样未连接。点连接之后才能在对话或动作目录里下发命令。

### 事件管理

一次应急登记一条事件。先选主机，再写名称。之后这台主机上的对话、命令和审批记进同一条时间线，可以看详情、导出报告或办结。页面上的授权账号、逗号分隔，用来限制谁能看这条事件。

当前库里有 1 条处理中事件，名称「应急响应」，主机绑的是腾讯云，负责人 admin。发现问题和处置时间线都是空的，说明后来那次虚拟机排查没有挂到这条事件上。应急排查后如果要事后复盘，登记事件要在开查之前做，并且把对话绑到这条事件。事件页见图5。

![](https://xzfile.aliyuncs.com/2026/12/24/1030/ce8b1052-cac3-4452-9d37-bd3ee4dc8aee.png)

图5 事件管理。

左侧「应急响应」处理中，关联主机是腾讯云。右侧发现问题和处置时间线都还没有记录。登记事件时要先选对主机，再开始对话。

### 发现问题

采集结束后，规则按行扫回传，命中关键字就写成一条发现。入口在 `CollectFindings`，单次最多收 15 条，失败、超时、权限不足的动作不抽行：

```
func CollectFindings(notes []Note) []Found {
	var out []Found
	seen := map[string]bool{}
	add := func(title, sev, source, evidence, analysis string) {
		evidence = strings.TrimSpace(evidence)
		if evidence == "" || title == "" || len(out) >= 15 {
			return
		}
		if NoiseEvidence(evidence) {
			return
		}
		key := title + "\n" + normalizeEvidence(evidence)
		if seen[key] {
			return
		}
		seen[key] = true
		out = append(out, Found{
			Title: title, Severity: sev, Source: source,
			Evidence: trimRunes(evidence, 500), Analysis: analysis,
		})
	}
	for _, n := range notes {
		switch n.Status {
		case "失败", "未执行", "权限不足", "超时":
			continue
		}
		for _, line := range strings.Split(n.Stdout, "\n") {
			title, sev, analysis, ok := classifyFinding(line)
			if !ok {
				continue
			}
			add(title, sev, n.CommandID, line, analysis)
		}
	}
	return out
}
```

真正决定标题和级别的是 `classifyFinding`。它看的是这一行里有没有某个子串，不看这条输出是哪条命令打出来的：

```
func classifyFinding(line string) (string, string, string, bool) {
	line = strings.TrimSpace(line)
	if line == "" || strings.HasPrefix(line, "[!!!]") || strings.HasPrefix(line, "#") {
		return "", "", "", false
	}
	if NoiseEvidence(line) {
		return "", "", "", false
	}
	if strings.Contains(line, "DELETED_EXE_STILL_THERE") || strings.Contains(line, "PKG_OK") {
		return "", "", "", false
	}
	low := strings.ToLower(line)
	if strings.Contains(low, "/proc/") || strings.Contains(low, "ashro") ||
		strings.Contains(low, "autosentry-kit") ||
		strings.Contains(low, "malware-samples") || strings.Contains(low, "/webshell/") {
		return "", "", "", false
	}
	bits := evidenceBits(line)
	switch {
	case strings.Contains(line, "DELETED_EXE"):
		return "进程可执行文件已删除", "严重",
			"进程仍在跑，但对应二进制已从磁盘删除。常见于木马自删或临时投放。" + bits + "请核对 /proc/<pid>/exe 与 cmdline，确认不是正在升级的系统包。", true
	case strings.Contains(line, "UNPACKAGED_EXE"):
		return "未入库可执行文件", "严重",
			"可执行文件不在软件包数据库中。优先看是否在 /tmp、/dev/shm、家目录；结合进程与外连判断是否为投放物。" + bits, true
	case kallHidden.MatchString(line):
		mod := "?"
		if fields := strings.Fields(strings.TrimPrefix(line, "KALL_HIDDEN")); len(fields) > 0 {
			mod = fields[0]
		}
		return "内核模块疑似隐藏", "严重",
			"kallsyms 中有模块「" + mod + "」，但 lsmod 与 sysfs...