---
title: Should auld LLVM be forgot?
url: https://maskray.me/blog/should-auld-llvm-be-forgot
source: MaskRay
date: 2027-01-01
fetch_date: 2027-01-02T08:40:51.873054
---

# Should auld LLVM be forgot?

[Skip to content](#main-content)

[MaskRay](https://maskray.me/blog/)

* [Archives](https://maskray.me/blog/archives)
* [tags](https://maskray.me/blog/tags)
* [Feeds](https://maskray.me/feeds/)
* [TIL](https://maskray.me/til/)
* [Presentations](https://maskray.me/presentations/)

# Should auld LLVM be forgot?

[MaskRay](https://maskray.me/blog "MaskRay")
* 1st Jan 2027
* â¢18 min read
* â¢Tags:
* [llvm](https://maskray.me/blog/tags/llvm/)

### Table of Contents

* [What lamvil is made of](#what-lamvil-is-made-of)
* [Compile speed](#compile-speed)
  + [Building clang and lld](#building-clang-and-lld)
* [What turned out to be cheap](#what-turned-out-to-be-cheap)
* [The next decade](#the-next-decade)
* [For whoever takes this up](#for-whoever-takes-this-up)
* [Auld Lang Syne](#auld-lang-syne)

Should auld LLVM be forgot,
And never brought to mind?
Its passes rin in a' I build,
For auld lang syne.

The past two weeks have been hard on many people who have spent years on compilers.
People who appear to have no compiler background have used LLMs to produce compilers that are faster than Clang and GCC.
I have contributed to LLVM since 2017 and maintain several of its components.
For the past few months I have been thinking about how LLVM has to change to survive the LLM wave, keep thriving, and win the next decade.

[lamvil](https://github.com/MaskRay/lamvil-preview) has every letter of llvm, in a different order.
That is how much I love LLVM: the passes were picked from LLVM, the options are Clang's, and the behavior tries to match Clang's.

It builds a Linux kernel that boots in QEMU: of the 2893 compilations of an x86-64 defconfig of 6.18, 44 go to clang.
PostgreSQL, git, OpenSSL, and Perl build with no fallback and pass the same tests as when clang builds them; CPython, Ruby, and Redis need clang for two to four files each.

In [Should auld lld be forgot?](/blog/should-auld-lld-be-forgot) I asked whether auld lld should be forgot, and could answer by construction: auld matches lld byte for byte.
A lot has happened since, and I feel I have to publish this post today.
It may change over the next few days; please bear with me.

## What lamvil is made of

I put lamvil together in a hurry from several unfinished components I had built, the way cartoon robots combine into one.

* The C++ parser is built from scratch, but the attribute table comes from Clang, generated from `Attr.td`.
* The IR representation is new, but the semantics match LLVM IR. A function has a few arrays for operands/use lists/predecessors (where LLVM has pointers). It may be the SSA IR that many long-time LLVM contributors have wished for. `-emit-llvm` prints it as LLVM IR.
* The optimizer is a handful of LLVM's passes, simplified.
* The code generator is separate from LLVM's but it borrows LLVM's knowledge of X86.
  + -O0 and -O1 use my [`-O0` code generator, which started as an LLVM patch](/blog/llvm-direct-o0-code-generator)
  + -O2 has its own instruction selector, scheduler, and SSA register allocator. Is table of x86 opcodes is mostly generated from LLVM's `X86.td`. A script reads the `llvm-tblgen` output and writes the operand constraints, implicit registers, and encodings as a C++ table, which is then checked in.
* The object file emitter drops LLVM's AsmPrinter and MC. It emits machine code on a path optimized for `-c`, and `-S` decodes that machine code back into assembly. This makes `-S` slower, but the speed of `-S` doesn't matter.

## Compile speed

[FTLC](https://github.com/rysana-os/ftlc) is one of the new compilers, and like lamvil it does not use LLVM.
I measured both against Clang on 8 programs of CTMark, the compile-time benchmarks of llvm-test-suite.

* Clang is a development version of Clang 24, a Release build without PGO or LTO. lamvil is the main branch of 2026-12-31, with `-fno-clang` so that no file goes to Clang. FTLC is 0.6.1.
* Times are user+sys CPU time on one P-core of an i7-14700K, so this leaves out an advantage of FTLC, which compiles on all cores by default.
* FTLC compiles all the files of a command together: it reads each header once and compiles only what `main` reaches. That is the "whole program" column. FTLC\_TU is not a mode of FTLC but my local patch, which compiles one file per process, as a CMake build does. At `-O2` it loses the bodies of 24 of 3001 functions, so its time may be slightly low.
* "Whole program" includes linking. The other columns don't; linking adds 0.07 s to Clang's and lamvil's totals.
* Bullet, kimwitu++ and beman-execution are left out because FTLC fails to compile them.

| Build CPU s, -O0 | Clang | lamvil | FTLC\_TU | FTLC whole program |
| --- | --- | --- | --- | --- |
| 7zip | 15.28 | 1.90 | 0.73 | 0.22 |
| ClamAV | 1.32 | 0.29 | 0.21 | 0.09 |
| SPASS | 1.14 | 0.26 | 0.20 | 0.10 |
| consumer-typeset | 0.87 | 0.19 | 0.17 | 0.11 |
| lencod | 0.96 | 0.21 | 0.17 | 0.09 |
| mafft | 0.52 | 0.11 | 0.10 | 0.04 |
| sqlite3 | 0.24 | 0.05 | 0.05 | 0.05 |
| tramp3d-v4 | 1.35 | 0.27 | 0.21 | 0.20 |
| **Total** | **21.68** | **3.28** | **1.85** | **0.90** |
| **Geomean (Clang = 1)** | **1.000** | **0.200** | **0.155** | **0.085** |

| Build CPU s, -O2 | Clang | lamvil | FTLC\_TU | FTLC whole program |
| --- | --- | --- | --- | --- |
| 7zip | 25.28 | 3.04 | 1.58 | 0.87 |
| ClamAV | 5.10 | 0.81 | 0.54 | 0.51 |
| SPASS | 4.30 | 0.78 | 0.57 | 0.41 |
| consumer-typeset | 3.04 | 0.65 | 0.42 | 0.39 |
| lencod | 4.78 | 0.75 | 0.48 | 0.45 |
| mafft | 3.19 | 0.52 | 0.35 | 0.18 |
| sqlite3 | 3.23 | 0.42 | 0.30 | 0.33 |
| tramp3d-v4 | 10.86 | 0.89 | 0.67 | 0.68 |
| **Total** | **59.77** | **7.86** | **4.92** | **3.82** |
| **Geomean (Clang = 1)** | **1.000** | **0.146** | **0.097** | **0.078** |

By total, FTLC\_TU takes 0.57 of lamvil's time at `-O0` and 0.63 at `-O2`.
Most of that gap is headers.
FTLC keeps its library headers preprocessed in an image inside the compiler: for a C++ file that includes `<string>` it opens no header file, and lamvil opens 154.
To take the image away, I gave both compilers the output of `clang -E -P`.
The tables cover the 472 files that FTLC accepts this way, which leaves out sqlite3 and tramp3d-v4:

| Preprocessed, CPU s, -O0 | lamvil | FTLC\_TU, no header image |
| --- | --- | --- |
| 7zip | 3.90 | 4.58 |
| ClamAV | 0.23 | 0.26 |
| SPASS | 0.24 | 0.26 |
| consumer-typeset | 0.14 | 0.16 |
| lencod | 0.17 | 0.19 |
| mafft | 0.08 | 0.11 |
| **Total** | **4.75** | **5.57** |
| **Geomean (lamvil = 1)** | **1.00** | **1.18** |

| Preprocessed, CPU s, -O2 | lamvil | FTLC\_TU, no header image |
| --- | --- | --- |
| 7zip | 5.03 | 5.80 |
| ClamAV | 0.73 | 0.58 |
| SPASS | 0.76 | 0.60 |
| consumer-typeset | 0.54 | 0.36 |
| lencod | 0.66 | 0.46 |
| mafft | 0.37 | 0.30 |
| **Total** | **8.10** | **8.09** |
| **Geomean (lamvil = 1)** | **1.00** | **0.80** |

On the same text, lamvil is faster at `-O0` on all 6 programs.
At `-O2` the totals are equal, but only because of 7zip: FTLC\_TU is faster on the other 5 programs.
This compares the compilers, not normal builds. Preprocessed text no longer says what came from headers, so both do more work: on these files the `-O0` total rises from 2.90 s to 4.75 s for lamvil, and from 1.50 s to 5.57 s for FTLC\_TU.

The programs built at `-O2`, for the 5 that run long enough to time:

| Run CPU s, -O2 | Clang | lamvil | FTLC |
| --- | --- | --- | --- |
| 7zip | 3.77 | 3.73 | 3.92 |
| SPASS | 2.71 | 2.77 | 2.17 |
| lencod | 1.39 | 1.41 | 1.49 |
| mafft | 6.64 | 6.88 | 8.50 |
| sqlite3 | 0.76 | 0.79 | 0.84 |
| **Total** | **15.27** | **15.57** | **16.92** |
| **Geomean (Clang = 1)** | **1.000** | **1.020** | **1.048** |

Clang's programs are still the fastest.

Where the `-O2` build time goes, from `perf` samples assigned to stages (the stages of the three compilers do not correspond exactly):

| Stage, CPU s, -O2 | Clang | lamvil | FTLC\_TU | FTLC whole program |
| --- | --- | --- | --- | --- |
| Preprocess, lex | 4.35 | 1.36 | 0.33 | 0.10 |
| Parse, sema | 11.26 | 0.88 | 0.71 | 0.3...