---
title: Ring3 反挂钩检测实战：从 x86 重定位误报到 ScyllaHide +1 Hook 实抓
url: https://xz.aliyun.com/news/95804
source: 先知安全技术社区
date: 2026-12-24
fetch_date: 2026-12-25T08:17:24.017375
---

# Ring3 反挂钩检测实战：从 x86 重定位误报到 ScyllaHide +1 Hook 实抓

[先知社区](/)[文章](/news)[视频](/course)[众测](/vuln)[赛事](/agent)[技能](/skills)[墨白](/mobai)[活动](/events)[名人堂](/hof)[积分商城](/points-mall)

[写文章](/write)

1

点赞

收藏

打赏

复制链接

有用 1收藏打赏分享

# Ring3 反挂钩检测实战：从 x86 重定位误报到 ScyllaHide +1 Hook 实抓

[![](/images/default-avatar.png)fakerxiao](/users/176686)·2026-12-24 16:02·31 分钟·274·北京·二进制安全

本文通过间接系统调用和KnownDlls纯净映射检测ntdll.dll Inline Hook与IAT Hook，发现x86 WoW64 ASLR重定位会导致误报，并捕获ScyllaHide偏移+1处的跳转Hook。

> 开源项目地址：[mrxiaofaker/EDR\_protect\_Ring3Sentinel](https://github.com/mrxiaofaker/EDR_protect_Ring3Sentinel)（本地工程目录与编译产物名为 `anti_unhooking`）

前段时间写完 [《从零写一个 Windows x64 反调试系统》](https://xz.aliyun.com/news/93604) 之后，顺手把之前拆 [《SSN 只是开始：一次 Hell's Gate 源码与动态调试拆解》](https://xz.aliyun.com/news/93223) 时攒的代码又往前推了一步。做反调试的时候，我一直在想一个很实际的问题：**如果程序运行在一个已经被人动过手脚的用户态环境里，连** `ntdll.dll` **的函数头都被写了** `jmp`**，那你调用** `VirtualQuery`**、**`NtQueryInformationProcess` **或者** `GetModuleHandleW` **得到的结论，自己凭什么信？**

带着这个问题，我把之前的 PE 解析、Hell's/Tartarus' Gate、间接系统调用、调用栈回溯、实时监控和 SSDT 驱动参考实现揉成了一个纯 C + MASM 的实验工程 `EDR_protect_Ring3Sentinel`。它不是用来替代商业 EDR 的，更像是一套拿来拆解 Windows 用户态挂钩与反挂钩机理的实验台：

* 工程没有第三方运行时依赖，只链接 Windows 自带库（`psapi.lib`、`dbghelp.lib`、`ntdll.lib`、`wintrust.lib`），支持 `Release|x64`、`Debug|x64`、`Release|Win32` 三种配置；
* 仓库里附带了一套完全无害的本地靶场 `samples/hook_demo/`，只往自己拉起的 `anti_unhooking.exe` 子进程里打几种常见 Hook 特征，方便复现验证；
* 写这篇文章的时候，我又把 `kernel32.dll`、`KernelBase.dll`、`ntdll_x64.dll`、`ntdll_x86.dll`、`anti_unhooking.exe`、`edr_sim_hook.dll` 全拉进 IDA Pro 9.4 和 x64dbg 做了一轮交叉核对，实测里还意外撞上了调试插件 `ScyllaHide` 留下的 8 处偏移 `+1` 挂钩。

### **本文的三个增量结论**

先划清边界：PEB/EAT 手工解析、Hell's/Halo's/Tartarus' Gate、SysWhispers2 的 `Zw*` 导出表排序法、`\KnownDlls\` 纯净映射以及 Indirect Syscall 都属于社区公开多年的底座方案（下文各节均已标注原始出处），本文不把这些成熟思路包装成新发明，而是把重点放在跨架构工程落地与实测取证上，补充**三个可复现的增量结论**：

1. **x86/WoW64 存根 ASLR 误报的精确重定位根因与对照实证**：对照归档 `ntdll_x86.dll` 与 `ntdll_x64.dll` 的存根及 fixup 表，确认 x86 `NtOpenProcess`（VA `0x4B2F85B0`，步长 `0x10`）在偏移 `+6`（`0x4B2F85B6`）存在一条 `FIXUP_OFF32` 重定位记录，修补 `_Wow64SystemServiceCall@0`（归档 DLL 中为 `0x4B33A220`，本机 `SysWOW64\ntdll.dll` 构建版本为 `0x4B33A310`）；在 `Release|Win32` 磁盘 PE 回退路径上关闭重定位修正后实测触发 **57/60 项误报**（差异全部落在 `+6–9` 字节字段内的高位 `+8/+9` 字节），开启修正后直接归零；而 x64 存根引用固定共享页 `KUSER_SHARED_DATA`（`0x7FFE0308`），不含这类镜像重定位（详见 1.4、2.4 节）。
2. **真实插件 ScyllaHide 偏移** `+1`**（**`90 FF 25`**）Hook 的实抓与同屏对照**：在 x64dbg 实测中捕获到 `HookLibraryx64.dll`（未背书 `MEM_PRIVATE` + `RWX` 页 `0x00000278AC460000`）注入的 8 处偏移 `+1` 挂钩（含 `NtMapViewOfSection`、`NtDuplicateObject`、`NtClose`），开头垫 `90`（`nop`）再接 `FF 25`，从现场字节上证实了仅检查偏移 `+0` 的检测器为何漏报；并在同一调试视图里把被 Hook 活体（`0x00007FF9E05768E0`）与经间接系统调用映射的 `\KnownDlls\ntdll.dll` 纯净副本（`0x00000278AE2C68E0`）并排核验（详见 1.5、2.4、5.2 节）。
3. **纯用户态自证检测链路与工程边界复盘**：自建无害本地靶场 `samples/hook_demo/` 端到端实测 5 类挂钩/特征与 8 个检测模块，补充记录了间接系统调用 `NtGetContextThread` 返回 `DR7=0x401`（bit 10 硬件保留位）的细节，以及 `PAGE_GUARD + VEH` 拦截 `vcruntime140d!memcpy` 指针直写的现场证据，同时把当前代码的 5 处工程缺陷与 Ring 3 检测天花板摊开复盘（详见 3.3、5.1–5.3、6.2 节）。

下面按“**看清底层调用链 → 搭不信任系统 API 的底座 → 拆解检测与防御逻辑 → 靶场 + 调试器实测 → 向 Ring 0 延伸与踩坑复盘**”的顺序把整套东西讲透。所有地址、字节码、SSN 和运行输出均来自本次实测，可以直接拿去对照复现。

---

## **一、先把地基看清：Win32 API 到内核入口的真实路径**

做 Hook 检测前，得先知道 API 到底是怎么一路走进内核的，不然很容易只盯着 `kernel32.dll` 查半天，结果别人挂在 `ntdll.dll` 甚至 `KernelBase.dll` 上。以最常见的 `OpenProcess` 为例，在本次分析的这组 x64 系统 DLL（`ImageBase` 均为 `0x180000000`）里，完整链路如下：

```
用户代码
  └─> kernel32!OpenProcessStub (RVA 0x33120)
        └─> jmp cs:__imp_OpenProcess [api-ms-win-core-processthreads-l1-1-1]
              └─> KernelBase!OpenProcess (RVA 0x1BEE0)
                    └─> call cs:__imp_NtOpenProcess (RVA 0x1BF2F)
                          └─> ntdll!NtOpenProcess / ZwOpenProcess (RVA 0x166890)
                                └─> syscall (0F 05) -> 内核 KiSystemCall64 -> KeServiceDescriptorTable
```

### **1.1** `kernel32.dll` **只是薄薄一层转发壳**

在 IDA 9.4 里把 `kernel32.dll` 切到扁平视图并打开 8 字节机器码前缀，看 `OpenProcess`（导出序号 `1094`，IDA 符号为 `OpenProcessStub`）：

* VA：`0x180033120`（RVA：`0x33120`）
* 机器码：`48 FF 25 D1 89 05 00 CC CC CC CC CC CC CC CC CC`
* 汇编：`jmp cs:__imp_OpenProcess`，对应导入槽 `0x18008BAF8`，导入模块不是直接写的 `KernelBase.dll`，而是 API Set 契约名 `api-ms-win-core-processthreads-l1-1-1`。

![](https://xzfile.aliyuncs.com/2026/12/24/1552/d6c86400-351f-425a-b791-6c1765d68058.png)

这也是为什么很多时候光检 `kernel32.dll` 不够：它里面大量导出函数本身就是 6 字节 `FF 25` 跳转桩，真正的参数打包和错误码转换全在 `KernelBase.dll`。顺带一提，做 Inline Hook 模式匹配时，千万别一看到 `FF 25` 就直接判恶意——`kernel32.dll` 的正常转发桩开头就是 `48 FF 25`，必须和干净基准（`\KnownDlls\` 或磁盘重定位后的字节）做对比。

### **1.2** `KernelBase.dll` **负责打包 Native 结构体**

顺着 API Set 来到 `KernelBase.dll` 的 `OpenProcess`（VA `0x18001BEE0`，RVA `0x1BEE0`）：它先在栈上把 `OBJECT_ATTRIBUTES`（长度填 `0x30`）、`CLIENT_ID` 等结构体填好，然后在 `0x18001BF2F` 发出一条 `48 FF 15 4A 38 28 00`（`call cs:__imp_NtOpenProcess`），IAT 槽位在 `0x18029F780`；返回后检查 `NTSTATUS` 符号位（`test eax, eax; js ...`），失败就调用 `BaseSetLastNTError` 把 NT 状态码转成 Win32 错误码。

![](https://xzfile.aliyuncs.com/2026/12/24/1553/cc58cba9-6433-4723-bfe8-24f102c706c0.png)

### **1.3** `ntdll.dll` **x64 系统调用存根与** `Zw*` **排列规律**

真正踏进内核的门在 `ntdll.dll` 里。在 IDA Pro 9.4 里核对了本次归档的 `ntdll_x64.dll` 中 6 个本项目高频关心的函数，结果如下：

| **函数名** | **VA** | **RVA** | **SSN** | `syscall; ret` **VA** |
| --- | --- | --- | --- | --- |
| `NtAllocateVirtualMemory` | `0x1801666D0` | `0x1666D0` | `0x18` | `0x1801666E2` |
| `NtOpenProcess` | `0x180166890` | `0x166890` | `0x26` | `0x1801668A2` |
| `NtMapViewOfSection` | `0x1801668D0` | `0x1668D0` | `0x28` | `0x1801668E2` |
| `NtOpenSection` | `0x180166AB0` | `0x166AB0` | `0x37` | `0x180166AC2` |
| `NtCreateThreadEx` | `0x180167CE0` | `0x167CE0` | `0xC9` | `0x180167CF2` |
| `NtGetContextThread` | `0x180168320` | `0x168320` | `0xFB` | `0x180168332` |

这 6 个函数的前 24 字节骨架完全一致，只是第 4–7 字节的 SSN 不同。以 `NtOpenProcess` 为例：

```
.text:0000000180166890  4C 8B D1                 mov     r10, rcx
.text:0000000180166893  B8 26 00 00 00           mov     eax, 26h
.text:0000000180166898  F6 04 25 08 03 FE 7F 01  test    byte ptr ds:7FFE0308h, 1
.text:00000001801668A0  75 03                    jnz     short loc_1801668A5
.text:00000001801668A2  0F 05                    syscall
.text:00000001801668A4  C3                       retn
.text:00000001801668A5  CD 2E                    int     2Eh
.text:00000001801668A7  C3                       retn
```

![](https://xzfile.aliyuncs.com/2026/12/24/1553/1999e31c-62a8-4f58-b64c-804cd397b3a3.png)

这里有两个细节经常被初学者跳过，但后面写检测和汇编桥接全要用到：

1. **为什么第一句一定是** `mov r10, rcx`：Windows x64 调用约定前 4 个参数在 `rcx, rdx, r8, r9`，但 CPU 执行 `syscall` 指令时，硬件会自动把返回地址（下一条指令 `RIP`）写进 `rcx`，直接把第 1 个参数冲掉，所以必须提前备份到 `r10`。
2. `0x7FFE0308` **是什么**：`0x7FFE0000` 是每个 Windows 进程固定映射的只读内核共享页 `KUSER_SHARED_DATA`，偏移 `0x308` 是 `SystemCall` 字段。正常情况下最低位为 `0`，走 `syscall`；为 `1` 时回退老式 `int 2Eh`。也正因为这个页在用户态固定映射且不受兼容模式 Manifest 欺骗，读 `0x7FFE0260`（`NtBuildNumber`）、`0x7FFE026C`（`NtMajorVersion`）拿系统版本比调 API 靠谱得多。

再往后看相邻存根的排布。把 `ZwOpenProcess` 附近连续 6 个 `Zw*` 函数按 VA 排序，步长全都是死板的 `0x20` 字节，SSN 严格 `+1` 递增：

| **符号** | **VA** | **RVA** | **SSN** | **与上一项地址差** |
| --- | --- | --- | --- | --- |
| `ZwOpenProcess` | `0x180166890` | `0x166890` | `0x26` | — |
| `ZwSetInformationFile` | `0x1801668B0` | `0x1668B0` | `0x27` | `+0x20` |
| `ZwMapViewOfSection` | `0x1801668D0` | `0x1668D0` | `0x28` | `+0x20` |
| `ZwAccessCheckAndAuditAlarm` | `0x1801668F0` | `0x1668F0` | `0x29` | `+0x20` |
| `ZwUnmapViewOfSection` | `0x180166910` | `0x166910` | `0x2A` | `+0x20` |
| `ZwReplyWaitReceivePortEx` | `0x180166930` | `0x166930` | `0x2B` | `+0x20` |

![](https://xzfile.aliyuncs.com/2026/12/24/1553/543a9c13-d828-4862-8d18-b6b4580a692f.png)

正是这个编译期布局规律，撑起了后面的 Halo's Gate、Tartarus' Gate 和 `Zw*` 导出表排序法。

### **1.4 对比 x86 / WoW64 存根：为什么只有 x86 会在 ASLR 下“自己变字节”**

如果同时支持 32 位和 64 位，`ntdll_x86.dll`（本次 `ImageBase = 0x4B280000`）里看到的存根长这样：

```
.text:4B2F85B0  B8 26 00 00 00     mov     eax, 26h
.text:4B2F85B5  BA 20 A2 33 4B     mov     edx, offset _Wow64SystemServiceCall@0
.text:4B2F85BA  FF D2              call    edx
.text:4B2F85BC  C2 10 00           retn    10h
.text:4B2F85BF  90                 align   10h
```

![](https://xzfile.aliyuncs.com/2026/12/24/1554/e0c992d7-5c54-48c6-8da5-5b75a37315e3.png)

和 x64 对比一下差异：

1. **步长变了**：相邻 3...