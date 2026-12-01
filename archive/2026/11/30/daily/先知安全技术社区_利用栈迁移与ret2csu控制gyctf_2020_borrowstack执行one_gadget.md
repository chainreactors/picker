---
title: 利用栈迁移与ret2csu控制gyctf_2020_borrowstack执行one_gadget
url: https://xz.aliyun.com/news/93533
source: 先知安全技术社区
date: 2026-11-30
fetch_date: 2026-12-01T18:15:30.988977
---

# 利用栈迁移与ret2csu控制gyctf_2020_borrowstack执行one_gadget

[先知社区](/)[文章](/news)[视频](/course)[众测](/vuln)[赛事](/ctf)[技能](/skills)[墨白](/mobai)[活动](/events)[名人堂](/hof)[积分商城](/points-mall)

[写文章](/write)

点赞

收藏

打赏

复制链接

有用收藏打赏分享

# 利用栈迁移与ret2csu控制gyctf\_2020\_borrowstack执行one\_gadget

[![](/images/default-avatar.png)用户G6W5zmhUyW](/users/173397)·2026-11-30 14:04·20 分钟·88·安徽·CTF

本文通过gyctf\_2020\_borrowstack例题，演示利用leave;ret栈迁移至BSS段、ret2csu控制寄存器及one\_gadget执行execve获取Shell的攻击流程。

## 前言

这篇文章算是对[栈迁移原理深入理解以及实操 · 先知社区](https://xz.aliyun.com/news/12184)

这篇文章的一个补充吧，其中栈迁移的部分可以参考这个篇文章

**gyctf\_2020\_borrowstack 这道题目，从网上下载只给了一个附件，没有libc等文件，后续环境会出问题**

**导致他这个程序运行的时候是跟据你电脑上的ubuntu 的libc来运行的，和远程环境不一样**

[libc-2.23.so](http://libc-2.23.so)

使用的是这个

## ret2csu

`ret2csu` 是 Linux Pwn 中非常经典的一种 ROP 利用技术，尤其是在 64 位程序中经常出现。

在 Linux x64 下，函数调用遵循 System V AMD64 调用约定：

| 参数 | 对应寄存器 |
| --- | --- |
| 第一个参数 | RDI |
| 第二个参数 | RSI |
| 第三个参数 | RDX |
| 第四个参数 | RCX |
| 第五个参数 | R8 |
| 第六个参数 | R9 |
| 返回值 | RAX |

例如：

```
write(1, puts_got, 8);
```

调用时需要：

```
RDI = 1
RSI = puts_got
RDX = 8
```

正常情况下，我们可以寻找这样的 Gadget：

```
pop rdi
ret
pop rsi
ret
pop rdx
ret
```

但是，如果程序中没有 `pop rdx; ret` 怎么办？

这就引出了 ret2csu。

**ret2csu 的核心思想：利用程序启动代码中** `__libc_csu_init` **函数内的两段 Gadget，控制多个寄存器，从而实现函数调用。**

它特别适合缺少常规寄存器控制 Gadget 的情况。

一个关键点是，**在 glibc 2.34（约2021年后）及更高版本编译的程序中，**`__libc_csu_init` **这个函数已经被移除**，因此经典的 `ret2csu` Gadget 也随之消失。

**如何确认？**
可以先用 `readelf` 或 `nm` 检查符号是否存在：

bash

```
readelf -Ws ./vuln | grep __libc_csu_init
```

### **什么是 \_\_libc\_csu\_init？**

先认识一下这个函数。

在 Linux x64 程序中，编译器和链接器生成的程序启动代码中，通常会存在 `__libc_csu_init`。

它主要负责**程序初始化过程中的相关工作，例如调用初始化函数**。

在这个函数中，通常可以找到两段非常重要的汇编代码。

下面是经典版本的 CSU 汇编结构，具体指令和偏移会因编译器、链接方式而有所不同。

#### **第一段 Gadget：控制寄存器**

```
pop rbx
pop rbp
pop r12
pop r13
pop r14
pop r15
ret
```

这段 Gadget 有什么用？

它允许我们通过栈上的数据控制 6 个寄存器。

| 指令 | 作用 |
| --- | --- |
| pop rbx | 控制 RBX |
| pop rbp | 控制 RBP |
| pop r12 | 控制 R12 |
| pop r13 | 控制 R13 |
| pop r14 | 控制 R14 |
| pop r15 | 控制 R15 |
| ret | 跳转到下一个地址 |

注意：`pop` 每执行一次，都会从栈顶取出 8 字节数据。

因此，我们可以通过提前布置栈上的数据，控制这些寄存器。

#### **第二段 Gadget：执行函数调用**

经典版本：

```
mov rdx, r15
mov rsi, r14
mov edi, r13d
call qword ptr [r12 + rbx*8]
add rbx, 1
cmp rbp, rbx
jnz ...
```

这是 ret2csu 最重要的一段。

我们逐条分析。

**第一步：设置函数参数**

```
mov rdx, r15
mov rsi, r14
mov edi, r13d
```

寄存器之间的对应关系：

| 目标寄存器 | 来源寄存器 |
| --- | --- |
| RDX | R15 |
| RSI | R14 |
| EDI | R13D |

这里需要注意：

`mov edi, r13d` 会将 R13 的低 32 位复制到 EDI，同时将 RDI 高 32 位清零。

因此，如果参数需要完整的 64 位地址，必须确保地址能够用低 32 位表示。

**第二步：调用函数**

```
call qword ptr [r12 + rbx*8]
```

这句非常重要。

它的意思是：

1. 计算 `r12 + rbx * 8`。
2. 读取该内存地址中存储的函数地址。
3. 调用这个函数。

注意，它不是直接调用 R12，而是把 `[r12 + rbx*8]` 中存储的值当成函数地址。

**第三步：循环控制**

```
add rbx, 1
cmp rbp, rbx
jnz ...
```

这里是为了遍历初始化函数数组。

正常使用 ret2csu 时，我们通常会让：

```
RBX = 0
RBP = 1
```

这样：

```
add rbx, 1
```

执行之后：

```
RBX = 1
```

然后：

```
cmp rbp, rbx
```

两者相等，跳过循环，继续执行后续指令。

我们也可以让RBP=3，多次调用那个函数

### **ret2csu 的完整利用过程**

假设我们想调用：

```
write(1, puts_got, 8);
```

但是程序中没有：

```
pop rdx
ret
```

我们就可以借助 CSU。

首先，假设我们已经找到了两个 Gadget：

```
csu_pop = 0x400800
csu_call = 0x4007E6
```

这里的地址仅作为示例。

**1. 利用第一段 Gadget 控制寄存器**

我们需要设置：

```
RBX = 0
RBP = 1
R12 = write_got
R13 = 1
R14 = puts_got
R15 = 8
```

r12,r13d,r14,r15

​ edi,rsi,rdx

这样记忆

为什么这样设置？

因为第二段 Gadget 会执行：

```
mov rdx, r15
mov rsi, r14
mov edi, r13d
call [r12 + rbx*8]
```

代入之后：

```
RDX = 8
RSI = puts_got
RDI = 1
```

函数调用目标：

```
[write_got + 0 * 8]
```

也就是 `write_got` 中保存的 write 函数地址。

最终实现：

```
write(1, puts_got, 8);
```

如何找到ret2csu 相关gadget 的位置呢

![](https://xzfile.aliyuncs.com/2026/11/30/1217/3ed96f9c-a8aa-44c4-8e1a-2acaae7d26ad.png)

使用ida 直接找到 \_\_libc\_csu\_init 这个函数，看里面的汇编

搜索ret2csu 的第一段gadget

```
ROPgadget --binary ./vuln --depth 20 | grep 'pop rbx ; pop rbp ; pop r12 ; pop r13 ; pop r14 ; pop r15 ; ret'
```

`-depth 20` 的意思是：**限制搜索的 Gadget 最大指令条数为 20 条。**

1. **默认值太小**：`ROPgadget` 默认的搜索深度通常是 **5** 或 **6**（取决于版本）。也就是说，它只会找类似 `pop rdi; ret`（2条指令）或者 `pop rsi; pop r15; ret`（3条指令）这种短小的 Gadget。

```
ROPgadget --binary ./gyctf_2.23 --depth 30 | grep 'call'
```

工具有时候找不到，更加推荐再ida里面看

## one\_gadget

在 Linux Pwn 中，**one\_gadget是一种利用 libc 中现有代码片段，直接获得 Shell（执行**`/bin/sh`**）的利用技巧。**

你可以先记住一句话：

> one\_gadget 就是 libc 中某个满足特定条件后，可以直接执行 `execve("/bin/sh", ...)` 的代码位置。我们只需要控制程序跳转到这个位置，就有机会直接拿到 Shell。

它经常出现在以下 Pwn 利用场景中：

* ret2libc
* 栈迁移（Stack Pivot）
* 泄露 libc 基址
* 利用 `read` 函数向指定内存写入数据
* ROP 链构造

**普通 ret2libc**

假设程序存在栈溢出漏洞，我们可以控制函数返回地址。

正常情况下，我们可能会构造这样的 ROP 链：

例如，在 64 位 Linux 下，我们通常需要构造：

```
payload = flat(
    b'A' * offset,
    pop_rdi_ret,
    bin_sh_addr,
    system_addr
)
```

这里需要解决几个问题：

1. 找到 `pop rdi; ret`，控制第一个参数。
2. 找到 `/bin/sh` 字符串的地址。
3. 找到 `system()` 函数的地址。
4. 将它们按照正确的顺序组织成 ROP 链。

那么问题来了：

**有没有一种方法，不需要自己寻找** `system()`**，不需要自己传入** `/bin/sh`**，只需要跳转到 libc 中的某个地址，就能直接获得 Shell？**

这就是 one\_gadget 的思路。

我们知道，libc 是 Linux 系统中的 C 标准库，里面包含了大量函数。

例如：

* `system()`
* `execve()`
* `read()`
* `write()`
* `puts()`
* `malloc()`
* `free()`

其中，`execve()` 是一个非常重要的系统调用接口。

它可以让当前进程执行一个新的程序。

例如：

```
execve("/bin/sh", NULL, NULL);
```

这段代码的作用就是启动一个 Shell。

在 `libc` 的正常函数（例如 `system()`、`posix_spawn()` 或某些错误处理/日志函数）内部，本来就存在启动子进程执行 `/bin/sh` 的逻辑。

one\_gadget 工具会在 libc 中寻找这样的代码位置。

例如，假设某个 libc 中存在如下伪代码：

```
execve("/bin/sh", NULL, NULL);
```

我们假设它对应的代码地址是：

```
libc_base + 0x4f322
```

那么：

```
one_gadget = libc_base + 0x4f322
```

我们只要让程序执行到这个位置，就可能直接执行 Shell。

注意：上面的地址和伪代码只是为了帮助理解，并不是某个固定 libc 版本的真实 gadget。

**one\_gadget 并不是一个独立的函数，而是 libc 内部一段==满足特定条件==后能够执行 Shell 的代码片段。**

如何查找one\_gadget呢

日常做题时，通常使用 Ruby 编写的同名工具 `one_gadget` 来扫描目标 `libc.so.6` 文件，自动提取偏移和约束条件：

```
sudo apt install ruby
```

**Ruby 版本 ≥ 2.4**

```
 ruby --version
```

```
sudo gem install one_gadget
```

**为什么 one\_gadget 会有约束条件？**

这是 one\_gadget 最重要的知识点

你使用下面的命令：

```
one_gadget libc.so.6
```

工具可能会输出：

```
0x4f322 execve("/bin/sh", rsp+0x40, environ)
constraints:
  [rsp+0x40] == NULL
```

这里我们逐个解释。

**① 0x4f322 是什么？**

这是 one\_gadget 在当前 libc 文件中的偏移（offset）。

注意，它不是程序运行时的绝对地址。

假设：

```
libc_base = 0x7ffff7a00000
one_gadget_offset = 0x4f322
```

那么运行时的真实地址就是：

```
one_gadget_addr = libc_base + 0x4f322
```

也就是：

```
0x7ffff7a00000
+         0x4f322
------------------
0x7ffff7a4f322
```

所以，使用 one\_gadget 的前提之一，就是知道目标 libc 的基址。

**② execve("/bin/sh", rsp+0x40, environ) 是什么？**

先看一下 Linux x86-64 函数调用约定。

函数的前三个参数分别通过以下寄存器传递：

| 参数 | 寄存器 |
| --- | --- |
| 第一个参数 | RDI |
| 第二个参数 | RSI |
| 第三个参数 | RDX |

`execve()` 的函数原型是：

```
int execve(
    const char *pathname,
    char *const argv[],
    char *const envp[]
);
```

对应关系：

| 参数 | 作用 |
| --- | --- |
| pathname | 要执行的程序路径 |
| argv | 命令行参数数组 |
| envp | 环境变量数组 |

因此：

```
execve("/bin/sh", rsp+0x40, environ)
```

表示这个 gadget 最终会尝试：

* 执行 `/bin/sh`
* 使用 `rsp+0x40` 作为 argv 参数
* 使用 `environ` 作为 envp 参数

这里的 `/bin/sh` 通常是 libc 内部已有的字符串。

**③ [rsp+0x40] == NULL 是什么？**

这是最重要的部分。

它表示：

**执行 one\_gadget 时，当前栈指针 RSP 往上偏移 0x40 字节的位置，必须存放 NULL（也就是 0）。**

我们画一个栈结构：

假设执行 one\_gadget 时：

```
RSP = 0x7fffffffd000
```

那么：

![](https://xzfile.aliyuncs.com/2026/11/30/1216/36129498-4f1f-41b5-9ef3-b2ddc7294d73.png)

如果 `[rsp+0x40]` 的内容是 0，就满足这个约束。

如果里面存放的是一个随机地址，例如：

```
[rsp+0x40] = 0x7fffffffe123
```

那么就不满足工具给出的约束。

此时 one\_gadget 可能无法成功执行 Shell。

**④ 为什么需要 NULL？**

因为 `execve()` 需要正确的参数。

例如：

```
execve("/bin/sh", NULL, NULL);
```

这里的 argv 和 envp 都是 NULL。

而某些 one\_gadget 使用栈上的内容构造 argv 或 envp，因此要求特定位置为 NULL，保证参数结构符合它的执行要求。

注意：工具列出的约束是它为该 gadget 推导出的充分条件，**不代表违反其中任意条件就绝对不可能成功**；但实战中应该**优先满足全部约束**。

查看 libc 中有哪些 one\_gadget：

```
one_gadget ./libc.so.6
```

假设输出：

```
0x4f322 execve("/bin/sh", rsp+0x40, environ)
constraints:
  [rsp+0x40] == NULL

0x4f365 execve("/bin/sh", rsp+0x40, environ)
constraints:
  rax == NULL
  [rsp+0x40] == NULL

0x10a38c execve("/bin/sh", r12, r13)
constraints:
  [r12] == NULL || r12 == NULL
  [r13] == NULL || r13 == NULL
```

这意味着当前 libc 中找到了多个候选位置。

我们分析一下：

| Gadget | 需要满足的条件 |
| --- | --- |
| 0x4f322 | `[rsp+0x40] == NULL` |
| 0x4f365 | `rax == NULL` 且 `[rsp+0x40] == NULL` |
| 0x10a38c | `[r12] == NULL 或 r12 == ...