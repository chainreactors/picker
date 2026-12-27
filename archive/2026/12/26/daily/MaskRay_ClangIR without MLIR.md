---
title: ClangIR without MLIR
url: https://maskray.me/blog/clangir-without-mlir
source: MaskRay
date: 2026-12-26
fetch_date: 2026-12-27T07:56:58.333639
---

# ClangIR without MLIR

[Skip to content](#main-content)

[MaskRay](https://maskray.me/blog/)

* [Archives](https://maskray.me/blog/archives)
* [tags](https://maskray.me/blog/tags)
* [Feeds](https://maskray.me/feeds/)
* [TIL](https://maskray.me/til/)
* [Presentations](https://maskray.me/presentations/)

# ClangIR without MLIR

[MaskRay](https://maskray.me/blog "MaskRay")
* 26th Dec 2026
* â¢10 min read
* â¢Tags:
* [llvm](https://maskray.me/blog/tags/llvm/),
* [clang](https://maskray.me/blog/tags/clang/)

### Table of Contents

* [What changes](#what-changes)
* [Results](#results)
* [The IR](#the-ir)
  + [A closed set of operations](#a-closed-set-of-operations)
  + [Data model](#data-model)
* [Lowering](#lowering)
  + [Freeing memory](#freeing-memory)
* [OpenMP](#openmp)
* [Definite initialization](#definite-initialization)
* [What is lost](#what-is-lost)
* [What made the difference](#what-made-the-difference)

[ClangIR](/blog/clangir-and-the-cost-of-mlir) (CIR) is an IR between Clang's AST and LLVM IR, built as an MLIR dialect.
It is expensive: at `-O0`, `clang -fclangir` does almost three times the work of classic CodeGen, and building CIR and the parts of MLIR it needs takes ten minutes of CPU time.
How much of that comes from having another IR, and how much from MLIR?

To find out, I replaced MLIR in CIR with a small native IR.
The [branch](https://github.com/MaskRay/llvm-project/commit/4e4f347de42d) does 5% more work than classic CodeGen, uses about as much memory, and takes two minutes of CPU time to build.
It passes the `clang/test/CIR` tests, except those of removed features, and thousands of random C and C++ programs behave the same as with classic CodeGen.

The branch is an experiment.
I don't maintain it or propose it for upstream.
An LLM agent (Claude Code) wrote it under my direction, computed the numbers, and drafted this post, which I then edited.

## What changes

```
classic   AST -> LLVM IR
CIR       AST -> CIR -> CIR passes -> flat CIR -> MLIR llvm dialect -> LLVM IR
branch    AST -> CIR -> CIR passes -> LLVM IR
```

CIRGen, which lowers the AST, is mostly a mechanical port, because it uses little of MLIR beyond `Value`, `Type`, `Location`, and `OpBuilder`.
The CIR passes stay.
The IR itself and its lowering to LLVM IR are new.

## Results

The table compares classic CodeGen, CIR as it is in the LLVM tree ("MLIR version"), and the branch at commit [4e4f347de42d](https://github.com/MaskRay/llvm-project/commit/4e4f347de42d).

|  | Classic | MLIR version | Branch |
| --- | --- | --- | --- |
| **Instructions to compile, relative to classic** |  |  |  |
| sqlite3 `-O0` | 1 | 5.7 | 1.10 |
| kimwitu++ `-O0` | 1 | 2.5 | 1.05 |
| tramp3d-v4 `-O0` | 1 | 2.4 | 1.01 |
| Bullet `-O0` | 1 | 1.3 | 1.01 |
| Eight CTMark programs `-O0`, geomean | 1 | 2.8 | 1.05 |
| c-t-t `-O0`, geomean | 1 | 2.3 | 1.05 |
| c-t-t `-O3`, geomean | 1 | 1.4 | 1.03 |
| One function with 4,000 `int` variables, `-O2` | 1 | 200 | 0.9 |
| One function with 6,000 `int` variables, `-O2` | 1 | crash | 0.8 |
| **Peak memory in MB** |  |  |  |
| sqlite3.c `-O0` | 38 | 96 | 30 |
| sqlite3.c `-O2` | 55 | 113 | 50 |
| Clang's `Expr.cpp` `-O0` | 348 | 413 | 343 |
| tramp3d-v4 `-O3` | 220 | 366 | 188 |
| **Building the CIR part of clang** |  |  |  |
| CPU time |  | 619 s | 131 s |
| C++ files |  | 489 | 129 |
| TableGen runs |  | 444 | 6 |
| MLIR libraries linked |  | 77 | 0 |

* The MLIR version is slowest on C programs such as sqlite3, where parsing is cheap.
  Part of its cost is a verifier that also runs in release builds; without it, 2.8 becomes 2.4.
* The branch's worst program is kimwitu++ at `-O3`, with 9% more instructions than classic.
* c-t-t is llvm-compile-time-tracker.com, which [measured](https://llvm-compile-time-tracker.com/compare.php?from=a87e16e4d7be1cb4a9f1c2f713739d1099282ec9&to=232579047d9d0ba345172cdce1676684a892ef50&stat=instructions:u) without debug info.
  Its max-rss is 1.3 times that of classic for the MLIR version, and 1.02 times for the branch.
  It also builds clang itself: the MLIR version takes 42% more instructions than classic, and the branch 4%.
* The rows for one large function leave out LLVM's passes, and their numbers for the MLIR version are from a build with assertions.
* Memory is private memory, in builds with assertions.
  In release builds, the branch's max-rss is between 4 MB above classic (sqlite3.c) and 19 MB below (tramp3d-v4).
* The build numbers cover the MLIR and CIR files that `clang` depends on.
  Between 90 and 180 of the 619 seconds are OpenACC and OpenMP support.
  The branch supports OpenMP, for about 6 of its 131 seconds, but not OpenACC.

## The IR

The IR keeps MLIR's structure: operations, regions, blocks, and uniqued types and attributes.
The textual form is unchanged except for cleanups, OpenMP, and one attribute of `cir.atomic.fence`.

### A closed set of operations

The set of operations is fixed when clang is built.
Take the `i < n` of a loop:

```
%9 = cir.cmp lt %7, %8 : !s32i
```

In MLIR, any library can register a dialect at run time.
Here clang-tblgen reads the same `.td` files and lists every operation in one enum:

```
enum class OpKind : unsigned { ACosOp, ..., CmpOp, ... };
```

A pass or the lowering can `switch` on the kind, and a trait check is a bit test instead of a virtual call.

Simple fields are stored by value.
MLIR stores the comparison kind as a pointer to a uniqued attribute, so setting it is a hash table lookup:

```
// MLIR
void setKind(CmpOpKind v) { getProperties().kind = CmpOpKindAttr::get(ctx, v); }
// Branch
void setKind(CmpOpKind v) { setField({32, 8, false}, v); }
```

A field is a range of bits, here 8 bits from bit 32 on, and the last argument says whether it refers to a type or attribute.
A flag takes one bit, most enums a byte, and an attribute four bytes.
Each operation has a static table of its fields, so printing and parsing are mostly shared code driven by tables instead of code generated for each operation.
For the operations, mlir-tblgen generates 9.8 MB of C++ and clang-tblgen 1.1 MB.

The IR takes 18.5K lines, plus 4K for the TableGen backends.

### Data model

A context reserves 4 GiB of address space (512 MiB on a 32-bit host), aligned to its size, and uses pages as it grows.
Operations, values, and operands are in an array each:

| Size in bytes | MLIR | Branch | Contents in the branch |
| --- | --- | --- | --- |
| Operation | 64 | 44 | kind, block, neighbors, source range, references to operands, results, and fields |
| Result | 16 | 12 | type, definition, number of uses |
| Operand | 32 | 4 | the value |

Another part of the range has the fields, regions, and blocks, and a last one the types and attributes.
All in all, `cir.cmp` above takes 76 bytes, where MLIR takes 176.

A reference between two objects in the range needs only the lower half of the address:

```
template <typename T> class Ref {
  uint32_t offset;
  T *get() const {
    return offset ? (T *)((uintptr_t(this) & ~0xffffffffull) | offset) : nullptr;
  }
};
```

Code outside the IR library does not see any of this.
`Operation`, `Block`, and `Region` are handles, passed by value.
A `Value` is only a 4-byte position in the array of values, so whoever looks into it passes something that knows the array, usually the operation at hand:

```
cir::Value addr = load.getAddr();
cir::Type type = addr.getType(load);
cir::Operation def = addr.getDefiningOp(load);
```

The position also serves as a dense index, so an analysis can keep its facts about values in a vector instead of a hash table.

There are no use lists.
A value counts its uses, which is enough to tell whether it is dead or has a single use.
A pass that needs the users themselves creates a `Users` object, which collects the uses of a function at the first lookup.
If the IR changes behind its back, the number of uses it finds no longer matches the count, and it collects them again.

An operation stores its source range as Clang encodes it, two 4-byte `SourceLocation`s.
The MLI...