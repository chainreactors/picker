---
title: 基于 Go 的终端应急响应分析平台设计与实现
url: https://xz.aliyun.com/news/93640
source: 先知安全技术社区
date: 2026-12-14
fetch_date: 2026-12-15T21:03:00.269854
---

# 基于 Go 的终端应急响应分析平台设计与实现

[先知社区](/)[文章](/news)[视频](/course)[众测](/vuln)[赛事](/agent)[技能](/skills)[墨白](/mobai)[活动](/events)[名人堂](/hof)[积分商城](/points-mall)

[写文章](/write)

点赞

收藏

打赏

复制链接

有用收藏打赏分享

# 基于 Go 的终端应急响应分析平台设计与实现

[![](/images/default-avatar.png)一个番号而已哇](/users/65214)·2026-12-14 10:25·18 分钟·134·北京·安全工具

本文介绍了一套基于 Go 开发的终端应急响应分析平台，用于离线采集主机快照并在控制台进行规则研判。平台采用快慢两阶段匹配流水线，结合 LogonId 时间窗关联横向移动行为，并通过证据约束的大模型辅助生成攻击链路叙事。该工具实现了采集、检测与调查流程的统一，适用于内网环境下的安全运营场景。

# 从采集到研判：终端应急响应分析平台

本人做安全运营，业余用 Go 写了这套平台。它不是常驻 EDR，而是现场采一份快照，带回控制台做规则研判，再用证据约束的大模型把链路说清楚。

这篇要说明的是三道门，不是菜单有多少项。会话门用 LogonId 把远程登录和随后的计划任务绑在 30 秒里，5 分钟的反例必须拆开。签名门把文件分成已签名、未签名、签名无效，目录名像随机串不够告警。模型门只把已经收敛的命中放进提示词，回答里的路径必须能回到表里。

## 一、为什么自己做

日志往往不能出内网，商业取证平台采购和私有化都要等，规则也改不进产品。采集脚本、杀软导出、表格也能看，但采集、上传、匹配、看进程、看外联、看持久化、再问一句有没有后门，散在好几套工具里。

平台收到一个控制台里。分析平台默认端口 8000，规则后台 8001。每份报告一份 SQLite（analysis.db）。平台库可以是 SQLite 或 MySQL，队列可以用 Redis。

采集：Windows 包放在 TOOLS/caiji，目录里有什么文件，下载页就显示什么。Linux 放到 TOOLS/linux。

检测：先快匹配，再全量匹配，加上 IOC、配置基线、登录后落任务的 LogonId 关联、质量降噪。

调查：主机台账、告警、进程、网络、启动项、计划任务、服务、日志、时间线、文件树。

智能：分析员自己的大模型 Key。对话前只放本机告警摘要，不把十几万条文件扫描直接扔给模型。

数据路径：采集 JSON 或 zip，到结果采集页上传，写入报告目录和 analysis.db，RunFast 再 RunFull，quality 聚合，研判页按模块读同一份结果，安全助手用摘要回答追问。

## 二、动手前定的五件事

数据留在自己机器上。采集包可以离线拷回来。
采集和检测分开。采集器只负责看见并落盘。规则在 rules 目录和 8001 后台改，改一条特征不用重新编译采集器。
先保证页面打得开。事件量和文件扫描量过大时单独标成容量提示。文件类、事件类匹配前再从 jsonl 补水，匹配完复位。
告警要对上同一份证据。进程页能看到路径、哈希、签名。启动项和计划任务能看到调用文件是否未签名、是否在用户目录。助手说出的路径，必须能回到这些表里复核。
轨道按系统裁剪。登录后要选 Windows、Linux 或全部平台。不选的话，后面所有页面都会停在门禁上。

## 三、总体结构

* server 端口 8000：登录、入库、匹配、研判 API，托管 /app/ 前端。
* rules\_admin 端口 8001：规则发布、名单、备份、依赖探活。

浏览器打开 `http://127.0.0.1:8000/app/`。直接访问 `/login` 会落到接口不存在。

下面三张是结构图，不是界面截图。从登录页开始的界面仍用图 1 到图 49，文件名和正文标题一致。

结构图 1 是进程和数据怎么分开。采集器只把 JSON 或 zip 交给 8000。8000 写每份报告自己的 analysis.db，读 rules 和情报库做匹配，页面在 /app/。安全助手不直接扫全库，只读已经收敛的摘要。规则发布在 8001，和匹配进程分开，改规则不用重编采集器。

结构图 1 平台分层

![](https://xzfile.aliyuncs.com/2026/12/09/1644/2df275dc-ba85-424c-bd7b-7e461e05cde6.png)

结构图 2 是这次演示数据走的路。结果采集接受 JSON 或 zip。zip 拆进报告目录的 pack（事件、文件、进程、持久化等模块），再排进分析任务。这份 DESKTOP-73RM46D 被标成重任务，跑完进度 100%，任务说明是「匹配完成，告警 107」。这句出现在图 7，不在结构图里编。

结构图 2 压缩包到告警

![](https://xzfile.aliyuncs.com/2026/12/09/1644/e7aab043-bee2-4f78-ac00-1fe54e18e2da.png)

结构图 3 把一次 Analyze 拆开。顺序是入库、补水、快匹配、全量匹配，然后 quality.Apply，最后 aggregateFindings。质量门禁在聚合前面。图上第 4 步之后分出第 5 步和第 6 步，阅读时先 5 后 6。

结构图 3 一次分析里面的顺序

![](https://xzfile.aliyuncs.com/2026/12/09/1644/d90be12f-3594-4126-9965-2cddaf8796d9.png)

图 1 登录页。账号在 configs/config.yaml 的 auth 段。

![](https://xzfile.aliyuncs.com/2026/12/09/1644/a0216086-9388-416a-9771-2ce62fff4e50.png)

首次登录若还没选轨道，会停在「选择处置平台」。选 Windows 会写到本地 caijipingtai\_os\_track。

结构图 2 是这次演示数据走的路。结果采集接受 JSON 或 zip。zip 拆进报告目录的 pack（事件、文件、进程、持久化等模块），再排进分析任务。这份 DESKTOP-73RM46D 被标成重任务，跑完进度 100%，任务说明是「匹配完成，告警 107」。这句来自图 7，不在结构图里编。

![](https://xzfile.aliyuncs.com/2026/12/14/0959/48173a21-13fc-4a08-8c6d-9c147935abfa.png)

结构图2 压缩包到告警

结构图 3 把一次 Analyze 拆开。顺序是入库、补水、快匹配、全量匹配，然后 quality.Apply，最后 aggregateFindings。质量门禁在聚合前面。图上第 4 步之后分出第 5 步和第 6 步，阅读时先 5 后 6。
结构图3 一次分析里面的顺序

![](https://xzfile.aliyuncs.com/2026/12/14/1002/bdb87559-6156-46b4-a8ed-0d893b47acf0.png)

登录页

![](https://xzfile.aliyuncs.com/2026/12/14/1003/cba56e77-5bb8-4c3e-8c0e-7ef5a1671624.png)

登录页。账号在 configs/config.yaml 的 auth 段。首次登录若还没选轨道，会停在「选择处置平台」。选 Windows 会写到本地 caijipingtai\_os\_track。

进入平台

![](https://xzfile.aliyuncs.com/2026/12/14/1003/7e741436-5823-4109-9182-46e20a02f97b.png)

进入平台。顶栏可以再切轨道。

![](https://xzfile.aliyuncs.com/2026/12/14/1004/48424fe8-595f-4db6-9ae5-4e194dece8ef.png)

一份报告从上传到能点开：建 analysis.db；事件、Web、文件 jsonl 入库；match.RunFast；match.RunFull；quality.Apply 写出高中低统计。

## 四、规则匹配

匹配器登记在 internal/match/pipeline.go。每个匹配器声明自己吃哪份规则文件、跑在快阶段还是重阶段、是否只在 Windows 或 Linux 上跑。快阶段覆盖进程、持久化、网络、横向、凭据、外联、Sigma、基线；重阶段才扫文件、浏览器、释放物、勒索。YARA 两边都挂，避免只跑一边漏掉。

```
func allMatchers() []matcherSpec {
    return []matcherSpec{
        {name: "files", fn: RunFiles, ruleFiles: []string{"rules-files.json"}, heavy: true},
        {name: "ioc", fn: RunIOC, ruleFiles: []string{"rules-ioc.json"}, fast: true},
        {name: "network", fn: RunNetwork, fast: true},
        {name: "persistence", fn: RunPersistence, ruleFiles: []string{
            "rules-windows-system.json", "rules-windows-system-v3.json",
            "rules-high-risk.json", "rules-windows-apt-persist.json",
        }, fast: true, winOnly: true},
        {name: "lateral", fn: RunLateral, fast: true, winOnly: true},
        {name: "sigma", fn: RunSigma, fast: true, winOnly: true},
        {name: "baseline", fn: RunBaseline, fast: true, winOnly: true},
        {name: "yara", fn: RunYara, fast: true, heavy: true},
        {name: "browsers", fn: RunBrowsers, ruleFiles: []string{"rules-browsers.json"}, heavy: true, winOnly: true},
        {name: "ransom", fn: RunRansom, heavy: true, winOnly: true},
    }
}
```

选哪些匹配器进本阶段，不看写死开关，看规则文件是否启用，再按系统族裁掉另一边。IOC 没有 JSON 规则时，只要情报库路径还在就仍然跑。持久化、Windows 进程在规则包换成 v3 时，只要 Windows 规则表非空也仍然跑。网络、横向、凭据、信标、防御削弱、外传这些匹配器不依赖外部 JSON，规则文件没配也要跑，否则关联逻辑会整段消失。

```
func matchersForStage(stage string, store *rules.Store, report map[string]any) []matcherSpec {
    fam := detectOSFamily(report)
    out := []matcherSpec{}
    for _, m := range allMatchers() {
        if stage == "fast" && !m.fast {
            continue
        }
        if stage == "heavy" && !m.heavy {
            continue
        }
        if fam == "linux" && m.winOnly {
            continue
        }
        if fam != "linux" && m.linuxOnly {
            continue
        }
        if len(m.ruleFiles) > 0 && !ruleFileActive(m, store) {
            continue
        }
        out = append(out, m)
    }
    return out
}
```

真正执行是逐个匹配器计时。一个匹配器 panic 或返回错误，只记在本条的 ok=false，后面的匹配器继续。命中先过 supersede，再过黑白名单：名单按 matcher、rule\_id、title 抑制，被抑制的不进入后续聚合。流水线元数据留下每个匹配器的毫秒数和用过的规则文件，分析任务页能看到卡在哪一步。

```
func runStage(stage string, report map[string]any, store *rules.Store) StageResult {
    seen := map[string]struct{}{}
    all := make([]Finding, 0, 64)
    ran := make([]map[string]any, 0)
    for _, spec := range matchersForStage(stage, store, report) {
        t0 := time.Now()
        findings, bucket, err := safeRun(spec, report, store, seen)
        entry := map[string]any{"matcher": spec.name, "ms": time.Since(t0).Milliseconds()}
        if err != nil {
            entry["ok"] = false
            entry["error"] = err.Error()
        } else {
            entry["ok"] = true
            entry["findings"] = len(findings)
            all = append(all, findings...)
        }
        ran = append(ran, entry)
    }
    all = supersedeFindings(all)
    if globalLists != nil {
        kept := all[:0]
        for _, f := range all {
            if globalLists.Suppress(f.Matcher, f.RuleID, f.Title) {
                continue
            }
            kept = append(kept, f)
        }
        all = kept
    }
    return StageResult{Findings: all, Pipeline: map[string]any{"stage": stage, "matchers": ran}}
}

func RunFast(report map[string]any, store *rules.Store) StageResult {
    return runStage("fast", report, store)
}

func RunFull(report map[string]any, store *rules.Store) StageResult {
    return mergeStageResults(runStage("fast", report, store), runStage("heavy", report, store))
}
```

横向匹配不是标题关键词。4624 类型 3 按 TargetLogonId 记下登录来源，30 秒内同一 LogonId 出现 4698、4702 或 4697，才写成「远程登录后创建计划任务或服务」。超过 30 秒的计划任务不和这次登录绑在一起。Kerberoasting 要求短时间 RC4 TGS 至少 3 个 SPN；显式凭据对 3 台以上主机才抬到中危，8 台以上抬到高危。

```
for _, te := range taskEvts {
    nl, ok := netLogons[te.acct]
    if !ok || te.t.Sub(nl.t) > 30*time.Second || te.t.Before(nl.t) {
        continue
    }
    kind := "计划任务"
    if te.why == "4697" {
        kind = "服务"
    }
    lx.add("lateral.remote_"+kind+"."+nl.ip, "high",
        "远程登录后创建"+kind+"（同一登录会话 ≤30s）",
        fmt.Sprintf("来源 %s · 账号 %s · %s %s", nl.ip, nl.acct, kind, te.detail),
        "4624(类型3)→4698/4702/4697 LogonId 关联", te.t, nil)
}
```

### 分析任务：入队、执行、写回

页面上的「重新分析」走 analyzeJob。POST 只做入队，不在 HTTP 里跑匹配。GET 才查这份报告现在有多少 findings、任务是排队还是在跑。

```
func (s *Server) analyzeJob(c *gin.Context) {
    if c.Request....