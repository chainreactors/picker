---
title: Should auld lld be forgot?
url: https://maskray.me/blog/should-auld-lld-be-forgot
source: MaskRay
date: 2026-12-31
fetch_date: 2027-01-01T09:05:38.333798
---

# Should auld lld be forgot?

[Skip to content](#main-content)

[MaskRay](https://maskray.me/blog/)

* [Archives](https://maskray.me/blog/archives)
* [tags](https://maskray.me/blog/tags)
* [Feeds](https://maskray.me/feeds/)
* [TIL](https://maskray.me/til/)
* [Presentations](https://maskray.me/presentations/)

# Should auld lld be forgot?

[MaskRay](https://maskray.me/blog "MaskRay")
* 31st Dec 2026
* â¢22 min read
* â¢Tags:
* [linker](https://maskray.me/blog/tags/linker/),
* [llvm](https://maskray.me/blog/tags/llvm/)

### Table of Contents

* [Same bytes, less time](#same-bytes-less-time)
* [Where the time went](#where-the-time-went)
  + [Symbol resolution](#symbol-resolution)
  + [Relocations are read twice, not stored](#relocations-are-read-twice-not-stored)
  + [sizeof(InputSection)=64](#sizeof-inputsection-64)
  + [One ELF layout](#one-elf-layout)
  + [Output and exit](#output-and-exit)
* [Benchmarks](#benchmarks)
* [yauld: the same bytes from another design](#yauld-the-same-bytes-from-another-design)
* [lld in 2026](#lld-in-2026)
* [How it was written](#how-it-was-written)
  + [Without an oracle](#without-an-oracle)
  + [Why not import auld?](#why-not-import-auld)
* [Thanks to mold and wild](#thanks-to-mold-and-wild)
* [Auld Lang Syne](#auld-lang-syne)
* [Notes](#notes)

Should auld lld be forgot,
And never brought to mind?
I match its output byte for byte,
For auld lang syne.

[auld](https://github.com/MaskRay/auld) is an ELF linker that takes lld's command line and writes the same output, byte for byte.
It is a rewrite of lld/ELF by coding agents under my close direction: linking a release build of clang with 8 threads takes lld 119 ms and auld 50 ms.

I have worked on lld/ELF since 2018 and maintained it for years, much of that in my spare time.
I knew many of the optimization ideas but never had the energy to implement them, and coding agents let me find out which ones work.
I consider this a responsible way to use AI: I know the code being rewritten, and every output can be checked against lld's.
The code has not ballooned either: about 36K lines, against 33K for the same scope in lld, plus 8.2K that replace LLVM libraries.
This doesn't count vendored code, such as LLVM's demanglers and BLAKE3.

"Auld" is Scots for "old", and its last two letters are `ld`.
lld is the auld acquaintance, not forgotten: auld stays close to lld's structure, and I hope the ideas that mature in it will make their way back to lld.
A second linker, [yauld](#yauld-the-same-bytes-from-another-design), gives up that structure to see how much more time it can save.

In 2021 I wrote [Why isn't ld.lld faster?](/blog/why-isnt-ld.lld-faster), after the [mold](https://github.com/rui314/mold) linker reached 1.0 and showed how much parallelism lld was leaving unused.
In April 2026, [Recent lld/ELF performance improvements](/blog/2026-04-12-recent-lld-elf-performance-improvements) ended with a list of places where lld still lost time to mold and [wild](https://github.com/davidlattimore/wild), a linker written in Rust.

The mold and wild linkers resolve archives, garbage-collect sections, and lay out the output by their own rules, so a comparison with lld mixes speed with semantics.
auld follows lld's rules and has the same output, so any time it saves comes from how it represents data and schedules work, and lld could in principle do the same.

This post goes through the gaps the earlier posts named: for each one, what it cost in lld, what auld does, and what lld does now.
It also covers lld's other performance work in 2026.

## Same bytes, less time

Writing a linker that is almost compatible is easy to get wrong slowly: a section ends up in a different order, a symbol gets a different binding, and it's difficult to tell whether the difference matters.
Requiring identical bytes settles the question.
Every difference is a bug until shown otherwise. It also keeps the benchmark honest, because auld can't get faster by leaving something out of the output.

Identical includes `.comment`, where auld signs its output as lld:

```
ld.lld a.o -o a.lld; auld a.o -o a.auld
cmp a.lld a.auld                # no output
readelf -p .comment a.auld      # Linker: LLD 24.0.0
```

The reference is lld at commit [e834e03d4118](https://github.com/llvm/llvm-project/commit/e834e03d4118) (2026-12-23).
auld passes 1809 of its `lld/test/ELF` tests.
A passing test only shows that the `FileCheck` patterns match, so the suite also runs with a wrapper that invokes both linkers on every link and compares the exit status, diagnostics, and output files.
A clang link with various options must match as well, with 1 and 8 threads.

auld supports x86, AArch64, ARM, RISC-V, and PowerPC, including the 32-bit and big-endian variants, and LTO through a plugin.
It lacks lld's other targets, `--bp-*` section ordering, and `SHT_LLVM_DYNDBG_ELF`.
A few niche options, such as `--branch-to-branch` and split stacks, pass lld's tests but may differ in corner cases.
Where lld crashes or its output depends on thread timing, there is nothing to match; auld's output doesn't depend on `--threads`.

## Where the time went

`--time-trace` on the clang link, `--threads=8`, median of 25 runs, in ms:

|  | lld | auld |
| --- | --- | --- |
| Load and parse inputs, resolve symbols, initialize sections | 23.5 | 11.0 |
| Assign output sections, merge strings, parse `.eh_frame` | 23.8 | 8.5 |
| Scan relocations | 13.9 | 4.3 |
| Build symbol tables, finalize synthetic sections, assign addresses | 15.4 | 3.6 |
| Write the output | 34.7 | 23.0 |
| Total | 112.0 | 51.0 |

The rows group several trace events each, because the two linkers overlap their phases differently.
No single phase explains the gap; every one of them reads sections, symbols, and relocations, so the layout of those three matters everywhere.

### Symbol resolution

The 2021 post listed what could be parallelized here, and why it is hard: whether an archive member is extracted depends on the order of the inputs.

auld splits the work.
Worker threads hash each global name and insert it into a lock-free hash table.
One serial pass then goes through the files in lld's order and applies lld's rules to symbols that already exist.
The semantics are still serial, but most of the cache misses are not.
COMDAT signatures share the same table, and while the serial pass runs, the workers initialize the sections of the files it has finished.

lld now does the first part: [9baf701723ec](https://github.com/llvm/llvm-project/commit/9baf701723ec) interns names in a sharded map ahead of the serial loop, which took the clang link from 181 to 151 ms and Chromium from 1767 to 1412 ms.
[e834e03d4118](https://github.com/llvm/llvm-project/commit/e834e03d4118) ([#254809](https://github.com/llvm/llvm-project/pull/254809)) does the same for COMDAT signatures (Chromium: 1138 to 958 ms).
With it, the algorithm is:

```
workers, any order                      main thread, command-line order
------------------                      -------------------------------
internSymbols(file):                    for each file:
  for each global symbol:                 wait until the file is interned
    symbols[i] = intern(name)               (meanwhile, intern later files)
  for each COMDAT group:                  if lazy: parseLazy(file)
    record {section, signature}           else:    parse(file)

parse(file):
  for each COMDAT group g:
    g.kept = !g.signature->comdatKept     # the first file in order wins
    g.signature->comdatKept = true
  resolve all definitions, then all references

resolve(reference to a lazy symbol):
  parse(the archive member)               # immediately, may recurse

after the loop, on workers:
  create sections, discarding members of groups that were not kept
```

`intern` only finds or creates a `Symbol`; the main thread makes every decision.

Would it be faster to resolve symbols in parallel as well?
I have tried it in lld since April, with one model after another: Opus 4.6, 4.7, 4.8 and 5, then Fable 5 an...