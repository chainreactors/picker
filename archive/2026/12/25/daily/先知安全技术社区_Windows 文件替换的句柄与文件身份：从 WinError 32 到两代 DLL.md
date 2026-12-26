---
title: Windows 文件替换的句柄与文件身份：从 WinError 32 到两代 DLL
url: https://xz.aliyun.com/news/93846
source: 先知安全技术社区
date: 2026-12-25
fetch_date: 2026-12-26T07:57:02.660732
---

# Windows 文件替换的句柄与文件身份：从 WinError 32 到两代 DLL

[先知社区](/)[文章](/news)[视频](/course)[众测](/vuln)[赛事](/agent)[技能](/skills)[墨白](/mobai)[活动](/events)[名人堂](/hof)[积分商城](/points-mall)

[写文章](/write)

点赞

收藏

打赏

复制链接

有用收藏打赏分享

# Windows 文件替换的句柄与文件身份：从 WinError 32 到两代 DLL

[![](/images/default-avatar.png)风瞬息](/users/153960)·2026-12-25 16:56·49 分钟·301·江苏·二进制安全

实验从一个文件替换问题开始：打开旧版 Probe.dll 并保留句柄，然后用新版 DLL 替换同一路径，再分别通过旧句柄和路径读取文件。这里需要确认，两次读取是否指向同一份内容。首次替换返回 WinError 32。检查发现句柄的读、写和删除共享位均已设置（0x7）。关闭句柄后调用成功，但目录里消失的是 Probe.dll，而 next.dll 仍然存在。备份文件 old.bak 也是本次调用产生

实验从一个文件替换问题开始：打开旧版 `Probe.dll` 并保留句柄，然后用新版 DLL 替换同一路径，再分别通过旧句柄和路径读取文件。这里需要确认，两次读取是否指向同一份内容。

首次替换返回 `WinError 32`。检查发现句柄的读、写和删除共享位均已设置（`0x7`）。关闭句柄后调用成功，但目录里消失的是 `Probe.dll`，而 `next.dll` 仍然存在。

备份文件 `old.bak` 也是本次调用产生的；它的内容与预期的旧版不同。下面先在不额外保留句柄的条件下对比两个 API 入口，再逐项检查共享模式、PE 字节和文件身份。

## **一、无保留句柄条件下的入口对比**

为区分文件占用与参数顺序的影响，我在两个新目录里各放一套相同的文件。`Probe.dll` 是旧版，`next.dll` 是新版。两份都是自己编译的托管 DLL，只有一个静态方法 `Revision()`，旧版返回十进制 17，新版返回 23。

第一轮不保留任何文件句柄。两个调用的前三个实参按完全相同的顺序给，区别只在入口：一个直接调用 `kernel32` 导出的 `ReplaceFileW`，另一个走 pywin32 312 的 `win32file.ReplaceFile`。

下面是完整的 `order.py`。在 Windows 的实验目录运行它，要求 Python 3 和 pywin32；输入是 `v1/Probe.dll`、`v2/Probe.dll`（生成方法见下一节）。每次调用都在独立临时目录复制两份文件，随后列出剩余文件及文件偏移 `0x250:0x254` 的原始字节。这个固定切片只适用于本次构建；它的位置和含义会在下一节从 PE 结构核对。

`import ctypes as C from ctypes import wintypes as W from pathlib import Path import shutil, tempfile import win32file as w native = C.WinDLL('kernel32', use_last_error=True).ReplaceFileW native.argtypes = [W.LPCWSTR] * 3 + [W.DWORD, W.LPVOID, W.LPVOID] native.restype = W.BOOL for api in ('ReplaceFileW', 'win32file.ReplaceFile'):    with tempfile.TemporaryDirectory(dir='.') as d:        a, b, bak = [str(Path(d) / n) for n in ('Probe.dll','next.dll','old.bak')]        shutil.copyfile('v1/Probe.dll', a)        shutil.copyfile('v2/Probe.dll', b)        if api == 'ReplaceFileW':            if not native(a, b, bak, 0, None, None):                raise C.WinError(C.get_last_error())        else:            w.ReplaceFile(a, b, bak, 0)        print(api)        for path in sorted(Path(d).iterdir()):            print(path.name, path.read_bytes()[0x250:0x254].hex(' '))`

两次调用都成功。脚本只列出仍存在的文件：第一组没有 `next.dll`，第二组没有 `Probe.dll`。再看两组 `old.bak` 的第三个字节。

*图 1：同样的三个路径，两个入口留下的文件和字节不同*

上半屏的备份是 `0e 1f 11 2a`，下半屏是 `0e 1f 17 2a`。连同消失的文件名一起看，这两个调用做的事情正好反过来。

`ReplaceFileW` 的第一个参数 `lpReplacedFileName` 指向被替换文件，第二个参数 `lpReplacementFileName` 指向替换源。[1] pywin32 的参数注释也采用这一顺序，但实验结果并不一致，因此需要检查封装层实际传入原生接口的参数。

检查 b312 的 `win32/src/win32file.i` 第 3917 行附近，可以将 `py_ReplaceFile` 的前两个参数追踪到调用点。省略与路径无关的分支后，关键语句如下：[2]

`// PyArg_ParseTuple 的前两个输出参数 &obdst,   // ReplacedFileName &obsrc,   // ReplacementFileName // 转成宽字符串 PyWinObject_AsWCHAR(obsrc, &dst, FALSE) PyWinObject_AsWCHAR(obdst, &src, FALSE) // 调用 Win32 bsuccess = ReplaceFile(dst, src, backup, flags, Exclude, Reserved);`

将两个实参代入转换和调用过程，可以得到以下对应关系：

`Python 参数 1 Probe.dll -> obdst -> src -> Win32 参数 2 Python 参数 2 next.dll   -> obsrc -> dst -> Win32 参数 1`

这样就能在运行前预测结果了。调用 `w.ReplaceFile(a, b, bak, 0)`，原生层收到的是 `ReplaceFileW(b, a, bak, ...)`。它备份的是 b，留下的文件名也是 b。上图下半屏的三行输出一一对应。

第一轮未保留句柄，是为了区分共享冲突与参数顺序的影响。错误码 32 只能表明打开请求不兼容；关闭句柄后，比较目录中保留的文件名和备份内容，才能验证调用方向。上述结论对应实测的 pywin32 b312；换用其他实现时，应在临时目录中重新进行对照。

## **二、17 个字节不同，为什么只看 0x252**

先交代上图的四个字节从哪来。实验机是 Windows 11，本地 NTFS 卷。编译器用 .NET Framework 自带的 `csc.exe`，版本 14.8.10001.0；读文件用 Python 3.14.9、dnfile 0.18.0 和 pywin32 312。DLL 只拿来读，不加载执行。

`public static class VersionProbe {    public static int Revision() { #if SECOND        return 23; #else        return 17; #endif   } }`

在新目录里把这段保存为 `Version.cs`。两次输出都叫 `Probe.dll`，编译到不同子目录，避免连程序集名也跟着变。下面是 PowerShell 命令：

`$csc = "$env:WINDIR\Microsoft.NET\Framework64\v4.0.30319\csc.exe" New-Item -ItemType Directory -Path v1,v2 & $csc /nologo /optimize+ /target:library /out:v1\Probe.dll Version.cs & $csc /nologo /optimize+ /target:library /define:SECOND /out:v2\Probe.dll Version.cs`

两份文件都是 3072 字节。逐字节比较共有 17 处差异，其中最集中的一段是从 `0x438` 开始的连续 16 字节。要判断哪些差异对应方法行为，还需要结合元数据和方法体。

先查 `Module` 表的 `Mvid`：它指向 GUID 堆中的模块版本标识。取出各自的 16 个原始字节并在文件中查找，两边均只有一次命中，起点都是 `0x438`。因此这 16 处差异对应两次编译各自的 MVID。对照十六进制数据时应使用原始字节；格式化 GUID 文本的前几个字段与文件中的字节序不同。

再查 `MethodDef` 表，按方法名找到唯一的 `Revision`，读出 RVA `0x2050`。这个值不能直接作为文件偏移：文件长度为 3072 字节，直接 `seek(0x2050)` 已经越过文件末尾。先确定该 RVA 所在的节，再换算为文件偏移。[3]

`.text.VirtualAddress   = 0x2000 .text.PointerToRawData = 0x0200 节内偏移                 = 0x2050 - 0x2000 = 0x50 方法头的文件偏移         = 0x0200 + 0x50   = 0x250`

图：上方为 v2，下方为 v1；0x252 分别是 17 和 11（十六进制），两侧字节仍是 0E 1F 和 2A。

在 `0x250` 处，`0e` 是 CLI 的 Tiny 方法头。低两位 `0e & 3` 等于 2，表明 Tiny 格式；高位 `0e >> 2` 等于 3，表示 CodeSize 为 3。方法头占一个字节，随后是三字节 IL。[4]

`偏移       v1   v2     含义 0x250     0e   0e     Tiny header，CodeSize = 3 0x251     1f   1f     ldc.i4.s 0x252     11   17     有符号的单字节操作数 0x253     2a   2a     ret`

`ldc.i4.s` 将带符号的单字节操作数扩展为 `int32` 并压入计算栈，`ret` 返回该值给调用者。[5] 十进制 17 对应 `0x11`，23 对应 `0x17`。选择这两个数，是为了让两次编译使用相同形式和长度的指令，仅改变操作数。

这组样本的 17 处差异由两部分构成：`0x438` 起的 16 字节是两次构建的 MVID，`0x252` 的一个字节则是方法返回值的操作数。换用其他编译器时，时间戳、方法布局和 MVID 都可能不同。下面的 `method()` 从输入字节串重新定位方法；如果生成了 Fat 方法头或其他常量指令，还需重新分析，不能直接沿用本例的判断。

`from pathlib import Path import mmap, msvcrt, os, shutil, sys, tempfile import dnfile, pywintypes, win32file as w def method(buf):    pe = dnfile.dnPE(data=buf)    try:        rows = pe.net.mdtables.MethodDef.rows        m, = [x for x in rows if str(x.Name) == 'Revision']        s = pe.get_section_by_rva(m.Rva)        delta = m.Rva - s.VirtualAddress        if delta < 0 or delta + 4 > s.SizeOfRawData:            raise ValueError('outside raw section')        pos = s.PointerToRawData + delta        if pos + 4 > len(buf) or pos != pe.get_offset_from_rva(m.Rva):            raise ValueError('bad file offset')        b = buf[pos:pos+4]        if b[:2] != b'\x0e\x1f' or b[3] != 0x2a:            raise ValueError('unexpected demo method')        return m.Rva, s.VirtualAddress, s.PointerToRawData, pos, b    finally:        pe.close()`

## **三、同一个错误码，两种相反的冲突**

这一轮重新保留旧版文件的读句柄，打开时只请求 `GENERIC_READ`。`dwDesiredAccess` 表示本次打开请求的访问权，`dwShareMode` 表示允许其他打开请求使用的访问权。新请求的访问必须得到已有句柄的共享许可；已有句柄的访问也必须得到新请求的共享许可。[6]

下面的 `share.py` 在与前一节相同的目录运行，输入仍是 `v1/Probe.dll` 和 `v2/Probe.dll`，依赖 pywin32。三组分别测试原始顺序加 0x7、调整顺序加 0x3、调整顺序加 0x7；每组在新临时目录复制文件，始终通过只读句柄打开旧版，不建立映射。成功时查询该句柄的最终路径，失败时只打印错误码与系统消息。

`from pathlib import Path import shutil, tempfile import win32file as w, pywintypes for reverse, share in [(True, 7), (False, 3), (False, 7)]:    with tempfile.TemporaryDirectory(dir='.') as d:        a, b, bak = [str(Path(d) / n) for n in ('Probe.dll','next.dll','old.bak')]        shutil.copyfile('v1/Probe.dll', a)        shutil.copyfile('v2/Probe.dll', b)        h = w.CreateFile(a, w.GENERIC_READ, share, None, w.OPEN_EXISTING, 0, None)        try:            x, y = (a, b) if reverse else (b, a)            print(Path(x).name, Path(y).name, hex(share), end=' : ')            try:                w.ReplaceFile(x, y, bak, 0)            except pywintypes.error as e:                if e.winerror != 32: raise                print(e.winerror, e.strerror)            else:                print('OK', Path(w.GetFinalPathNameByHandle(h, 0)).name)        finally:            h.Close()`

运行 `python share.py`，前两组都返回 32；第三组只改变共享标志，调用成功。先看前两组为什么以相反方向发生冲突。

**第一组：共享标志为 0x7，参数顺序与原生接口相反**

`0x7` 包含 `FILE_SHARE_READ`、`FILE_SHARE_WRITE` 和 `FILE_SHARE_DELETE`。可按刚才推出来的顺序，原生层把仍然打开的 `Probe.dll` 当成了替换来源。`ReplaceFileW` 对这个角色的打开不提供共享。已有句柄持有读访问，而后来的请求不愿共享读，两个请求冲突。[1]

此时增加旧句柄的共享位不能消除冲突：**后续请求未共享已有的读访问**。

**第二组：参数顺序正确，但旧句柄未共享删除访问**

这次给封装层的是 `(next.dll, Probe.dll, old.bak, 0)`，原生层把 `Probe.dll` 当作待替换目标。对这个角色，`ReplaceFileW` 要请求 `DELETE`。原有句柄的共享模式是 `0x3`，只有读和写，没有 `FILE_SHARE_DELETE`。改名也涉及删除访问，哪怕最后准备把旧文件好好留在备份里。[1]

这次冲突方向相反：**已有句柄未共享后续请求的删除访问**。两次调用均报告 32，且目录中都未生成备份；错误码本身不足以确定冲突发生在哪一侧，还需结合文件角色与访问、共享模式判断。

第三组保持第二组的参数顺序和只读句柄，只把共享模式从 `0x3` 改为 `0x7`，没有建立映射。调用成功，仍然打开着的旧句柄报告的最终路径名是 `old.bak`。因此第一次关闭句柄能消除冲突，却不能据此断言替换一定要求关闭读句柄。下一步再保留映射，分别读取旧句柄和当前路径，检查它们是否仍指向同一份内容。

## **四、按旧句柄读是 17，按原路径读是 23**

接下来仍用正确顺序和共享模式 `0x7`，在新临时目录把旧版复制为 `Probe.dll`、新版复制为 `next.dll`。这次保留旧只读句...