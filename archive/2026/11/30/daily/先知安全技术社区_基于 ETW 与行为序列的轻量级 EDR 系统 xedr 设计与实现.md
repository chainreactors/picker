---
title: 基于 ETW 与行为序列的轻量级 EDR 系统 xedr 设计与实现
url: https://xz.aliyun.com/news/93454
source: 先知安全技术社区
date: 2026-11-30
fetch_date: 2026-12-01T18:15:33.903209
---

# 基于 ETW 与行为序列的轻量级 EDR 系统 xedr 设计与实现

[先知社区](/)[文章](/news)[视频](/course)[众测](/vuln)[赛事](/ctf)[技能](/skills)[墨白](/mobai)[活动](/events)[名人堂](/hof)[积分商城](/points-mall)

[写文章](/write)

点赞

收藏

打赏

复制链接

有用收藏打赏分享

# 基于 ETW 与行为序列的轻量级 EDR 系统 xedr 设计与实现

[![](/images/default-avatar.png)一个番号而已哇](/users/65214)·2026-11-30 13:16·43 分钟·217·北京·安全工具

本文介绍了自研轻量级终端检测与响应系统 xedr 的设计架构与落地实践。该系统通过 Windows ETW 采集与多步行为序列规则实现威胁检测，并在同一控制台闭环完成装机诊断、告警调查、情报匹配与权限分工。该方案适用于内网私有化部署及二次开发场景。

> 开源地址：<https://github.com/k872351/xedr>

本人从事安全运营工作，业余时间借助 AI 写了一套轻量 EDR，叫 **xedr**。现在这版是 demo，功能不多，后面可能会重构。欢迎指点。

**仓库：** <https://github.com/k872351/xedr>
**关键词：** EDR、ETW、进程血缘、规则匹配、行为序列、ATT&CK

---

## 一、为什么自己做

单位里常碰到的情况是：日志不能出内网，商业 EDR 的采购和私有化都要等，规则和审批又改不到产品里面。用杀软告警、Sysmon、ELK 和脚本也能看，但装机、告警、狩猎、改规则分散在几套系统里。

xedr 把这些收进一个控制台。默认端口 8100，数据放在 SQLite，也可以换 MySQL。

* **采集**：Windows / Linux Agent，服务名 ForensicAgent / forensic-agent
* **检测**：规则、行为序列、恶意文件、异常进程、外联、文件
* **调查**：威胁事件、主机时间线、狩猎、DNS 狩猎、ATT&CK
* **运营**：安装包、凭据、灰度升级、审计、账号

从终端到处置，数据走这条路：

```
Agent（ETW / 快照差分 / 可选 Sysmon）
  → /api/agent/v2/events/batch
  → 时间线、进程实体
  → 规则、行为序列、血缘、外联基线
  → 威胁事件
  → 审批后的处置命令回到终端
```

---

## 二、总体结构

动手前先定了五件事。

1. **数据留在自己机器上。** 终端只连控制台。
2. **采集和检测分开。** Agent 负责看见并送上来。规则在控制台改，改一条特征不用重新编译 Agent。
3. **终端先保证能干活。** ETW 回调里不跑 PowerShell 验签。软件、补丁这类重清单错开时间采。断网先写入本地队列。
4. **告警对上同一个进程。** 要能看到父进程、命令行，以及后面的外联是不是同一个 PID。
5. **处置经过人。** 分析员提交，管理员批准后才下发。同一条杀进程、断网的指令如果执行到一半中断，不会自动再执行一次。

终端采集、控制台判定、审批后回推，这三块是分开的。调查页按问题拆开，读的是同一份时间线和威胁事件：这条告警怎么来的，看威胁视图；进程树上的分数，看异常进程；目的地是不是新的、有没有扫内网，看异常外联。时间线、日志、狩猎用来翻还没写成告警的记录。

![](https://xzfile.aliyuncs.com/2026/11/30/1302/d8d88af0-ec52-4043-afd5-22647148d381.png)

*图 1 总体结构。调查按问题拆开；下面一排是概览、资产、规则和部署*

近实时只订进程、外联、热目录文件和 DNS。软件、补丁、驱动按模块、按间隔采。两条线进同一个本地队列，控制台暂时连不上，已经采到的事件还在。

![](https://xzfile.aliyuncs.com/2026/11/30/1303/cab7e082-d7e1-4c19-829c-46d84e1fc01f.png)

*图 2 近实时和周期清单分开，先入本地队列再上报*

时间线入库时按事件类型逐条对规则。行为序列另外要求步骤顺序，进程和外联还要同一个 PID。异常进程页上的分数，是打开页面时按进程树把已有信号加出来的。

![](https://xzfile.aliyuncs.com/2026/11/30/1303/8d9c42fd-4cef-4d35-93aa-6fb70a5cba52.png)

*图 3 一条时间线事件从入库到写成威胁事件*

---

## 三、Agent 采集、队列与上线

Agent 用 Go 写，代码在 `agent/`。采集分两条线：

| 线 | 触发 | 采什么 | 代码 |
| --- | --- | --- | --- |
| **近实时** | ETW / 可选 Sysmon / 安全日志 | 进程创建退出、命令行、DLL/驱动加载、TCP 外联、热目录文件、DNS、登录、服务/任务 | `etw_native_windows.go`、`winevent_parse_windows.go` |
| **周期清单** | 心跳策略里的间隔 | 主机信息、进程/网络/监听快照、服务、计划任务、启动项、用户、软件、补丁、驱动、网卡、组、防火墙、共享、证书、USB | `config.go` 的 `defaultModules` + `agent_loop.go` 调度 |

默认清单模块（`agent/config.go`）：

```
func defaultModules() []string {
    return []string{
        "sysinfo", "service", "task", "startup", "network", "process", "file", "user",
        "software", "hotfix", "listen", "driver", "netif", "groups",
        "firewall", "shares", "certs", "usb",
    }
}
```

旧 `agent.json` 里写死了模块列表时，新版本会自动补上 `driver/netif/groups/firewall/shares/certs/usb`，并剔除已下线的浏览器模块。调度在 `agent/agent_loop.go`：轻模块启动约 45 秒后开始采，软件/补丁/驱动等重模块错开到 90 秒以后，避免一上线就把 CPU 打满；Linux 则几秒内把进程、网络、服务送上来，新入网主机不用等半小时。

```
heavyFirst := map[string]bool{
    "software": true, "hotfix": true, "driver": true, "netif": true, "groups": true,
    "firewall": true, "shares": true, "certs": true, "usb": true,
}
// Windows：轻模块 boot+45s 起，重模块 boot+90s 起，模块之间再错开 20~25s
// Linux：sysinfo 1s、process 3s、network 5s、service 8s ...
runDue := func(force bool) {
    for _, mod := range cfg.Modules {
        if last, ok := lastRun[mod]; ok && !force && time.Since(last) < ivOf(mod) {
            continue
        }
        reportModule(box, inv, aidNow(), mod, deltaCap.Load() && box.useV2.Load())
        lastRun[mod] = time.Now()
    }
}
```

周期间隔由控制台策略经心跳下发（`intervals_sec`），改间隔不用重新编译 Agent。快照差分另有一条 6 秒 ticker，ETW 不可用时用它补进程创建和退出。

### 3.1 近实时采哪些字段

ETW 只订这些 ID（`agent/etw_native_windows.go`）：

```
var etwWantIDs = map[string]map[uint16]bool{
    "process": {1: true, 2: true, 5: true}, // Start / Stop / ImageLoad
    "network": {12: true, 28: true},        // TCP v4 / v6 connect
    "file":    {30: true},                  // CreateNewFile
    "dns":     {3008: true, 3020: true},    // 查询完成 + dnscache 应答（带 ClientPID）
}
var hotFileExt = map[string]bool{
    ".exe": true, ".dll": true, ".sys": true, ".scr": true, ".ps1": true, ".bat": true,
    ".cmd": true, ".vbs": true, ".js": true, ".jse": true, ".hta": true, ".lnk": true, ".msi": true,
}
```

**进程创建**不只报名字。父进程解析不到就留空（短命进程宁缺勿错），命令行用原生 API 重试几次——脚本宿主多等一会儿，因为 LOLBin 检测靠命令行：

```
sev, sum := "info", "ETW进程创建: "+base
if pathLooksHot(img) {
    sev, sum = "medium", "可疑路径进程(ETW): "+base
}
detail := map[string]any{
    "source": "etw", "pid": pid, "name": base, "path": img, "create_time": ts,
}
if ppid != 0 {
    detail["ppid"] = ppid
    parent := st.proc(ppid)
    if parent.name != "" {
        detail["parent_name"] = parent.name
    }
}
elev, integ := queryTokenMeta(pid)          // 是否提权、完整性级别
tries, delay := 3, 40*time.Millisecond
switch strings.ToLower(base) {
case "wscript.exe", "cscript.exe":
    tries, delay = 6, 50*time.Millisecond
case "cmd.exe", "powershell.exe", "pwsh.exe", "mshta.exe":
    tries, delay = 5, 45*time.Millisecond
}
if cmd, user := queryProcCmdUserRetry(pid, tries, delay); cmd != "" || user != "" {
    detail["command_line"], detail["user"] = cmd, user
}
enrichLOLBinFields(detail)
attachFileMetaCached(detail, img)           // 签名/哈希走缓存，不在回调里同步验签
return map[string]any{
    "etype": "process_create_etw", "summary": sum, "severity": sev, "ts": ts, "detail": detail,
}
```

进程退出补 `exit_code` 和存活时长；Agent 启动前就在、且从未产生过事件的进程不补退出，避免一开机刷出几千条。

**外联**丢掉回环地址，同一「进程 + 目的 IP + 端口」10 分钟合并一次；能从 DNS 缓存反查域名就写进 `domain`，后面异常外联和狩猎直接用：

```
func (st *etwNativeState) convertNetwork(e *etw.Event, ts string) map[string]any {
    daddr, dport := propStr(e, "daddr"), propStr(e, "dport")
    if daddr == "" || strings.HasPrefix(daddr, "127.") || daddr == "::1" || daddr == "0.0.0.0" {
        return nil
    }
    pid := propU32(e, "PID")
    key := fmt.Sprintf("%d|%s|%s", pid, daddr, dport)
    if t, ok := st.netSeen[key]; ok && time.Since(t) < 10*time.Minute {
        return nil
    }
    st.netSeen[key] = time.Now()
    remote := daddr + ":" + dport
    sev := "info"
    if looksExternal(remote) {
        sev = "medium"
    }
    detail := map[string]any{
        "source": "etw", "pid": pid, "process_name": st.proc(pid).name, "remote": remote,
        "remote_ip": daddr, "remote_port": dport,
        "local": propStr(e, "saddr") + ":" + propStr(e, "sport"),
    }
    if dom := dnsCache.domainForIP(daddr); dom != "" {
        detail["domain"] = dom
    }
    beaconWatch.observeNet(detail, e.System.TimeCreated.SystemTime)
    return map[string]any{
        "etype": "network_connect_etw",
        "summary": fmt.Sprintf("ETW外联: %s → %s", nameOr2(st.proc(pid).name, pid), remote),
        "severity": sev, "ts": ts, "detail": detail,
    }
}
```

**文件**只留可执行/脚本扩展名，并且路径要落在 Temp、Downloads、Public 等投放区；同时记下「谁创建了这个文件」，给后面 FIM 归属进程（FIM 本身不带 PID）：

```
func (st *etwNativeState) convertFile(e *etw.Event, ts string) map[string]any {
    fp := st.dosPath(propStr(e, "FileName"))
    if fp == "" || isAgentSelfNoisePath(fp) {
        return nil
    }
    ext := strings.ToLower(filepath.Ext(fp))
    if !hotFileExt[ext] {
        return nil
    }
    pid := e.System.Execution.ProcessID
    fileActors.note(fp, pid, st.proc(pid).name, entID) // 创建者，供 FIM 回填
    if !pathLooksHot(fp) {
        return nil
    }
    etype, sev, sum := "file_create", "info", "ETW文件创建: "+base
    switch e.System.EventID {
    case 26:
        etype, sev, sum = "file_delete", "medium", "ETW文件删除: "+base
    case 27:
        etype, sev, sum = "file_rename", "medium", "ETW文件重命名: "+base
    default:
        if pathInDropZone(fp) {
            sev, sum = "medium", "ETW可疑目录文件创建: "+base
            switch ext {
            case ".ps1", ".vbs", ".js", ".hta", ".bat", ".cmd", ".scr":
                sev = "high"
            }
        }
    }
    return map[string]any{"etype": etype, "summary": sum, "severity": sev, "ts": ts, "detail": detail}
}
```

装了 Sysmon 时，`agent/winevent_parse_windows.go` 再补一层 ETW 覆盖不到或更细的事件，类型包括：`process_cre...