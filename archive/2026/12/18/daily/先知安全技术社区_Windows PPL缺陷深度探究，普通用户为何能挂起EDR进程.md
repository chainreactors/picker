---
title: Windows PPL缺陷深度探究，普通用户为何能挂起EDR进程
url: https://xz.aliyun.com/news/93711
source: 先知安全技术社区
date: 2026-12-18
fetch_date: 2026-12-19T07:10:38.890915
---

# Windows PPL缺陷深度探究，普通用户为何能挂起EDR进程

[先知社区](/)[文章](/news)[视频](/course)[众测](/vuln)[赛事](/agent)[技能](/skills)[墨白](/mobai)[活动](/events)[名人堂](/hof)[积分商城](/points-mall)

[写文章](/write)

点赞

收藏

打赏

复制链接

有用收藏打赏分享

# Windows PPL缺陷深度探究，普通用户为何能挂起EDR进程

[![](https://xzfile.aliyuncs.com/media/upload/avatars/23425_119ba20e274cf2e6ab.png)ybdt](/users/84628)·2026-12-18 15:22·12 分钟·104·中国香港·二进制安全

逆向分析发现Windows PPL机制缺陷：申请PROCESS\_SUSPEND\_RESUME权限时，GrantedAccess与黑名单按位与为0触发短路求值绕过检查，允许非PPL进程挂起EDR。

# 0x1 前言

故事起源于，非PPL进程的System Informer竟然可以挂起PPL进程，可以看到，DefenderSessionHelper.exe是PPL进程被挂起

![image](https://xzfile.aliyuncs.com/media/upload/picture/20261218153352-5fe0fe4d-fab5-1.png)

System Informer进程是非PPL进程，且未开启UAC

![image](https://xzfile.aliyuncs.com/media/upload/picture/20261218153353-6060caec-fab5-1.png)

这就很有意思了，普通进程竟然可以挂起PPL进程，我盲猜，要么借助System Informer中的内核能力，要么这里存在某种漏洞

下面开始我们的探索旅程，本文观看顺序，直接看第4节的逆向调试，碰到不懂的原理和代码，再看背景知识1和背景知识2

# 0x2 背景知识1 - 原理层面

PPL，全称Protected Process Light，轻量级保护进程

PP，全称Protected Process，保护进程

微软首次引入PP这个概念是在Windows Vista中，随后在Windows 8.1中又引入了 PPL 的概念。

在 PP 概念出现之前，也就是 Windows Vista 之前，那时的Windows安全体系判断一个进程能否访问某个资源主要由三部分组成（这个资源可以是进程、线程、文件、注册表，等等）：

1. 这个进程属于哪个用户（SYSTEM、Service Account、Administrator、Standard User、Anonymous User），是否拥有某些特权，比如SeDebugPrivilege
2. 这个进程属于哪个组，为方便分配权限，将一类用户的权限分配给一个组
3. 被访问资源的 ACL，ACL 中的每一项 ACE 写明了谁可以访问它的哪部分资源，谁不可以访问它的哪部分资源，注意一旦碰到 deny 的 ACE，则直接拒绝访问，不再看后续 ACE，但碰到 allow 的 ACE，则会继续遍历，最终拥有的权限是所有 allow ACE 的相加

这里就存在一个bug，SeDebugPrivilege 权限可以绕过任何资源的 ACL，也就是可以访问任何资源

管理员权限的用户默认有这个权限，但没启用这个权限，可以通过OpenProcessToken + AdjustTokenPrivileges来启用

也就是说，管理员权限的用户其实可以访问任何资源，这是很危险的，所以微软在 Windows Vista 中引入 PP，以及在后面的 Windows 8.1 中引入了 PPL

PP（保护进程）和 PPL（轻量级保护进程）相比上面提到的用户、组、ACL是另外一个维度，用于识别进程身份，确保即使攻击者拥有管理员权限，也不能访问特定资源，主要由 2 部分组成：保护类型和签名者

保护类型分为 3 种，从低到高依次是：

1. None：进程没有被保护
2. PPL(Protected Process Light)：进程运行在有限保护下，允许更低级别进程有限的访问（也就是允许 None 类型进程有限的访问）
3. PP(Protected Process)：进程运行在完整保护下，不允许更低级别进程的访问（也就是不允许 None 类型和 PPL 类型进程的访问）

PP和PPL均包括9种不同的签名者，也可以理解为9种不同的子级别，分别是：

```
0. None
1. Authenticode
2. CodeGen
3. LSA
4. Antimalware
5. Windows
6. WinTCB
7. WinSystem
8. App
```

他们之间的基本访问规则是，高级别可以访问低级别，但具体实现不是那么简单，会更复杂，见下一节代码层面

# 0x3 背景知识2 - 代码层面

上面提到了，Windows Vista之前，拥有SeDebugPrivilege权限可以无视任何资源的ACL，直接访问，那落到代码层面，是如何实现的呢？

在Windows内核中，一个资源（进程、线程等）访问另一个资源（进程、线程等），进行权限校验时，会用到一个叫ACCESS\_STATE的结构体，它是一个用于描述访问状态的结构体，其中RemainingDesiredAccess是ACCESS\_STATE的成员，用于表示尚未分配给调用方的权限，PreviouslyGrantedAccess也是ACCESS\_STATE的成员，用于表示已经分配给调用方的权限，当启用SeDebugPrivilege时，PreviouslyGrantedAccess会被授予PROCESS\_ALL\_ACCESS权限，这是最高访问权限，然后RemainingDesiredAccess会被置0，表示没有尚未分配给调用方的权限，后续函数检查时发现没有尚未分配给调用的权限需要检查，从而跳过DACL等检查

Windows Vista开始逐步引入PP和PPL，内核在进行权限校验时，除了ACL检查，还要增加一步PPL检查，这里会用到RtlProtectedAccess，它本质是一个\_RTL\_PROTECTED\_ACCESS类型的结构体数组，包含9个成员，对应Singer的9个级别，原型如下

```
// 结构体共12字节，每个成员4字节，偏移分别从0，4，8开始
typedef struct _RTL_PROTECTED_ACCESS {
    ULONG DominateMask;        // 这个成员表示，目标进程signer能压制哪些请求进程的signer
    ULONG DeniedProcessAccess; // 这个成员表示，不允许请求进程使用的权限
    ULONG DeniedThreadAccess;  // 这个成员表示，不允许请求线程使用的权限
} RTL_PROTECTED_ACCESS, *PRTL_PROTECTED_ACCESS;

// 内核中的静态只读表声明，有时会有RtlProtectedAccess2，它只是
// RtlProtectedAccess的拷贝
static const RTL_PROTECTED_ACCESS RtlProtectedAccess[9];
static const RTL_PROTECTED_ACCESS RtlProtectedAccess2[9];
```

内核查表时，使用\_EPROCESS.Protection中的高4位Signer作为RtlProtectedAccess[Signer]的数组下标，\_EPROCESS大家都了解，我就不多说，其中成员Protection的类型是\_PS\_PROTECTION，原型如下

```
typedef union _PS_PROTECTION {
    UCHAR Level;
    struct {
        UCHAR Type   : 3; // 0=None, 1=ProtectedLight(PPL), 2=Protected(PP)
        UCHAR Audit  : 1;
        UCHAR Signer : 4; // 0~8，直接用作 RtlProtectedAccess[] 的索引
    };
} PS_PROTECTION, *PPS_PROTECTION;
```

这是大小为1字节的联合体，要么是1字节的UCHAR，要么是1字节的匿名结构体，当作为匿名结构体时被拆成3部分，3个二进制位的Type，1个二进制位的Audit，4个
二进制位的Singer，4个二进制位正好涵盖数字0-8，对应9种signer，有的人可能会有疑问，Type中的3种类型用2个二级制位就够用了，为什么是3个，答案是微软为了对齐考虑以及未来可能扩展其他保护类型，看到这里，应该有一个想法，微软未来可能继续扩展PP、PPL，当作为1字节UCHAR时，最低的3位是Type，然后1位是Audit，高4位是Singer，所以常称为“\_EPROCESS.Protection中的高4位Signer”

在Windows里，一个进程权限值（ACCESS\_MASK）是一个32位无符号整数，可以把它想象成一排32个独立的开关，每一个二进制位（Bit 0 ~ Bit 31）专门代表一种权限，举个例子：0x000FC7FF

高 16 位

```
高 16 位：0x000F（对应 Bit 16 ~ Bit 31，通常表示内核对象通用权限）
位号 : 23 22 21 20 | 19 18 17 16
十六 :      0      |      F
二进 :  0  0  0  0 |  1  1  1  1

Bit 20 (0x00100000) = 0 → 放行 SYNCHRONIZE（允许等待进程退出，例如 WaitForSingleObject）
Bit 19 (0x00080000) = 1 → 禁止 WRITE_OWNER（修改所有者）
Bit 18 (0x00040000) = 1 → 禁止 WRITE_DAC（修改 ACL 权限列表）
Bit 17 (0x00020000) = 1 → 禁止 READ_CONTROL（读取安全描述符）
Bit 16 (0x00010000) = 1 → 禁止 DELETE（删除对象）

高16位中，Bit 21到Bit 31是保留权限
```

低 16 位

```
低 16 位：0xC7FF（对应 Bit 0 ~ Bit 15，进程特定权限）
十六进制:       C               7               F               F
二进制值:  1  1  0  0  |   0  1  1  1  |   1  1  1  1  |   1  1  1  1
位号 Bit: 15 14 13 12  |  11 10  9  8  |   7  6  5  4  |   3  2  1  0

Bit 15 (0x8000) = 1（未使用位，禁止）
Bit 14 (0x4000) = 1（未使用位，禁止）
Bit 13 (0x2000) = 0 → 放行 PROCESS_SET_LIMITED_INFORMATION
Bit 12 (0x1000) = 0 → 放行 PROCESS_QUERY_LIMITED_INFORMATION
Bit 11 (0x0800) = 0 → 放行 PROCESS_SUSPEND_RESUME
Bit 10 (0x0400) = 1 → 禁止 PROCESS_QUERY_INFORMATION
Bit 9  (0x0200) = 1 → 禁止 PROCESS_SET_INFORMATION
Bit 8  (0x0100) = 1 → 禁止 PROCESS_SET_QUOTA
Bit 7  (0x0080) = 1 → 禁止 PROCESS_CREATE_PROCESS
Bit 6  (0x0040) = 1 → 禁止 PROCESS_DUP_HANDLE
Bit 5  (0x0020) = 1 → 禁止 PROCESS_VM_WRITE
Bit 4  (0x0010) = 1 → 禁止 PROCESS_VM_READ
Bit 3  (0x0008) = 1 → 禁止 PROCESS_VM_OPERATION
Bit 2  (0x0004) = 1 → 禁止 PROCESS_SET_SESSIONID
Bit 1  (0x0002) = 1 → 禁止 PROCESS_CREATE_THREAD
Bit 0  (0x0001) = 1 → 禁止 PROCESS_TERMINATE
```

可以看到，每一个位的值，就是那个二进制位为1时，对应的16进制值，表示禁止对应的权限

下面是我总结的，每个signer的DominateMask、DeniedProcessAccess、DeniedThreadAccess

上面那个例子 0x000FC7FF 就对应下面 【4】Lsa 中的 DeniedProcessAccess：0x000FC7FF

对照上面权限位后，发现正好放行 4 项权限：SYNCHRONIZE、PROCESS\_SUSPEND\_RESUME (0x0800)、PROCESS\_QUERY\_LIMITED\_INFORMATION (0x1000)、PROCESS\_SET\_LIMITED\_INFORMATION (0x2000)。这正是能够挂起EDR的根源

```
【0】None
DominateMask：0x00000000                         // 不能支配任何受保护进程
DeniedProcessAccess：0x00000000
DeniedThreadAccess：0x00000000

【1】Authenticode（第三方 DRM / Authenticode 签名）
DominateMask：0x00000002 -> 0 0000 0010          // 仅能支配同级 Authenticode(1) 进程，无法支配 App、安全进程或任何系统组件
DeniedProcessAccess：0x000FC7FE                  // 对照上面权限位，可以发现放行了 5 项：SYNCHRONIZE、PROCESS_TERMINATE (0x0001)、PROCESS_SUSPEND_RESUME (0x0800)、PROCESS_QUERY_LIMITED_INFORMATION (0x1000)、PROCESS_SET_LIMITED_INFORMATION (0x2000)
DeniedThreadAccess：0x000FE3FD                   // 放行 5 项：SYNCHRONIZE、THREAD_SUSPEND_RESUME (0x0002)、THREAD_SET_LIMITED_INFORMATION (0x0400)、THREAD_QUERY_LIMITED_INFORMATION (0x0800)、THREAD_RESUME (0x1000)。

【2】CodeGen（代码生成 / .NET JIT 编译服务）
DominateMask：0x00000004 -> 0 0000 0100          // 仅能支配同级 CodeGen(2)，与 Authenticode(1) 彼此隔离
DeniedProcessAccess：0x000FC7FE                  // 与 Authenticode 完全一致
DeniedThreadAccess：0x000FE3FD                   // 与 Authenticode 完全一致

【3】Antimalware（反恶意软件 / EDR / AV）
DominateMask：0x00000108 -> 1 0000 1000          // 可支配：Antimalware(3)（同级杀软组件协作）与 App(8)（扫描受保护的商店应用），不能支配 Lsa(4)，也不能支配 Authenticode(1)、CodeGen(2) 或更高系统组件
DeniedProcessAccess：0x000FC7FF                  // 放行 4 项：SYNCHRONIZE、PROCESS_SUSPEND_RESUME (0x0800)、PROCESS_QUERY_LIMITED_INFORMATION (0x1000)、PROCESS_SET_LIMITED_INFORMATION (0x2000)。这正是 PPLDetention 能够挂起和拖慢 EDR 的根源。
DeniedThreadAccess：0x000FE3FF                   // 放行 4 项：SYNCHRONIZE、THREAD_SET_LIMITED_INFORMATION (0x0400)、THREAD_QUERY_LIMITED_INFORMATION (0x0800)、THREAD_RESUME (0x1000)

【4】Lsa（本地安全机构子系统）
DominateMask：0x00000110 -> 1 0001 0000          // 可支配：Lsa(4) 与 App(8)，不能支配antimalware和低级别signer
DeniedProcessAccess：0x000FC7FF                  // 与 Antimalware 完全一致
DeniedThreadAccess：0x000FE3FF                   // 与 Antimalware 完全一致

【5】Windows（微软 Windows 组件）
DominateMask：0x0000013E -> 1 0011 1110          // 向下通吃所有非核心级 Signer：可支配 Windows(5)、Lsa(4)、Antimalware(3)、CodeGen(2)、Authenticode(1)、App(8)
DeniedProcessAccess：0x000FC7FE                  // 注意这里反而比 Antimalware/Lsa 多放行了 PROCESS_TERMINATE (0x0001)，但是目标进程可能会设置其他策略或父进程检查，内核还会有额外限制）
DeniedThreadAccess：0x000FE3FD

【6】WinTcb（W...