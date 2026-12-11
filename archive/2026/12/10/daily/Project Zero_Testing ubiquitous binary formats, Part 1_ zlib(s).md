---
title: Testing ubiquitous binary formats, Part 1: zlib(s)
url: https://projectzero.google/2026/12/ubiquitous-binary-zlib.html
source: Project Zero
date: 2026-12-10
fetch_date: 2026-12-11T17:19:51.952358
---

# Testing ubiquitous binary formats, Part 1: zlib(s)

[Project Zero](/)

---

[ ]

* [blog archive](/archive.html)
* [bug reports](https://project-zero.issues.chromium.org/savedsearches/7162405)
* [about](/about-pz.html)
* [Working at PZ](/working-at-project-zero.html)
* [0day: spreadsheet](/0day.html)
* [0day: Root Cause Analyses](https://googleprojectzero.github.io/0days-in-the-wild/rca.html)
* [vulnerability disclosure policy](/vulnerability-disclosure-policy.html)
* [reporting transparency](/reporting-transparency.html)
* search

# Testing ubiquitous binary formats, Part 1: zlib(s)

[2026-Dec-10](/2026/12/ubiquitous-binary-zlib.html "Permalink to this post")
Brendon Tiska

Some of the most ubiquitous attack surfaces are in complex low-level binary parsers - like compression libraries and media decoders - that are tedious to manually audit and test. Over the past few years, I have spent a lot of time manually auditing and using LLMs to audit these codebases. With both of these methods, I noticed that verifying assumptions I had about the codebase (by writing tests or proofs of concept) took an unreasonable amount of time and oftentimes in deep code paths LLMs have trouble verifying vulnerability hypotheses.

These codebases are often dense, and constructing an input that reaches a target branch can take hours and thousands of lines of code. To improve testability, we experimented with using [agents](https://antigravity.google/docs/swarm/) to build two sets of tools for these types of binary targets:

* Synthesizers for these complex binary formats that can output syntactically valid but semantically invalid bitstreams, and package the synthesizer libraries behind simple APIs.
* Fuzzers that can decode and lift bitstreams to an intermediate language, that can then be mutated and lowered back into the bitstream, creating output that is syntactically valid and that can be both semantically valid and invalid.

I chose zlib as the first target to showcase this idea, both due to my familiarity with it (I have audited zlib on and off for roughly a decade) and its size and simplicity relative to other targets I also planned on targeting like HEVC and AV1, which we will cover in future blog posts.

**In this post, I introduce ZForge, our first implementation of this synthesizer and IL fuzzing approach, built for zlib. Using ZForge to construct DEFLATE streams Iâll walk through zlibâs decompression internals, examine one of the last security bugs in zlib decompression code (CVE-2005-1849), and detail [CVE-2026-28920](https://project-zero.issues.chromium.org/issues/488250572): an uninitialized memory disclosure we discovered using ZForge in apple-zlibâs inflate implementation that works on Apple devices, including those with Memory Integrity Enforcement (MIE).**

## **Zlib(s) introduction**

Zlib is a high value target for vulnerability research. The core of zlib decompression, `inflate()`, is roughly two thousand lines of C code. `inflate` is reachable through almost every attack vector imaginable: unsandboxed browser processes, messengers, image libraries, kernels, video codecs, server-side decompression, et cetera. A vulnerability in `inflate` would likely affect almost every internet connected device. Mark Adlerâs upstream madler/zlib is still the most widely deployed implementation, but several major platforms maintain heavily modified forks or drop-in replacements. apple-zlib ([apple-oss-distributions/zlib](https://github.com/apple-oss-distributions/zlib)) ships across Appleâs platforms, chromium-zlib ships on both Chromium and Android, and cloudflare-zlib, zlib-ng, and zlib-rs each introduce their own optimizations.

## **ZForge: simply generating DEFLATE bitstreams**

Inspired by [H26Forge](https://github.com/h26forge/h26forge) (Vasquez et al.), we used long-running LLM swarms to generate ZForge, a synthesizer that could output syntactically valid but semantically invalid DEFLATE bitstreams. The agentic harness to build these tools was simple:

1. Generate a validator-free encoder and wire it to instrumented harnesses for the target decoders. Instrumentation includes sanitizers like ASAN, UBSAN, and MSAN along with `gcov` and `rr` to verify specific program states.
2. Generate test cases for obvious invariants and historical bugs mined from git history, checking each one dynamically in the instrumented decoders.
3. Have graders audit the tests for âcheatingâ (raw byte patches, direct bitwriter writes, or hardcoded blobs) and implement any missing features properly in the core library.
4. Repeat until there are no more gaps.

The resulting ZForge library exposes a simple Python API for constructing DEFLATE bitstreams block by block:

```
from zforge import BackRef, Literal, ZBuilder
# "hello AAAA!"
stream = (
  ZBuilder(fmt="zlib")
  .add_stored_block(b"hello ", final=False)
  .add_fixed_block([Literal(ord("A")), BackRef(3, 1)], final=False)
  .add_dynamic_block(
     [Literal(ord("!"))],
     final=True
   )
  .build()
)
```

Unlike standard zlib encoders, ZForge does not validate decoder semantics: if a value physically fits in a fieldâs bit width, ZForge will emit it even when the spec forbids it. For example, zlibâs `CINFO` header field is 4 bits wide, even though RFC 1950 only allows `0..7`, but ZForge will emit `0..15`.

This idea transitions naturally to fuzzing. Inspired by [Fuzzilli](https://github.com/googleprojectzero/fuzzilli), we implemented a lifter that could lift arbitrary bitstreams into an intermediate language, mutate them, and lower them back into syntactically valid bitstreams. The agent loop to build these was also quite simple:

1. Create an IL for the format based on the encoder and write a corresponding lowerer and lifter (bitstream â IL and back), then add targeted IL mutators and a generator that can generate syntactically valid/semantically invalid bitstreams inside a coverage-guided fuzz loop.
2. Score round-trip `(lower(lift(x)) == x)` across the bitstreams generated by the synthesizerâs test cases. If the re-encoded bytes differ because the IL intentionally omits low-level encoding details (like padding bits), verify that `lower(lift(x))` still triggers the same behavior as `x` in the instrumented decoder (e.g. triggering the same sanitizer crash or targeted program state under `rr`).
3. Have agentic graders audit the IL for âcheatingâ (dumping hard sub-structures into opaque raw byte blobs instead of parsing them) and implement any missing constructs in both the lifter and lowerer.
4. Repeat until there are no more gaps.

The resulting IL for zlib:

```
pub struct DeflateIL {
  pub blocks: Vec<BlockIL>,
  ...
}

pub struct BlockIL {
  pub bfinal: bool,
  pub content: BlockContent,
}

pub enum BlockContent {
  Stored {
    data: Vec<u8>,
    len_override: Option<u16>,
    nlen_override: Option<u16>,
    // ...align_pad
  },
  FixedHuffman {
    tokens: Vec<TokenIL>,
    has_eob: bool,
  },
  DynamicHuffman {
    lit_len_lengths: Vec<u8>,
    dist_lengths: Vec<u8>,
    cl_lengths: Option<[u8; 19]>,
    hclen: Option<u8>,
    cl_ops: Option<Vec<CodeLengthOp>>,
    tokens: Vec<TokenIL>,
    has_eob: bool,
  }
}

pub enum TokenIL {
  Literal(u8),
  Reference { length: u16, distance: u16 },
  RawReference { /* ...explicit symbol & extra-bit overrides */ },
}
```

While combining these two approaches - using LLMs to audit `apple-zlib,` writing test cases with ZForge, and sharing a corpus of test cases between the auditors and fuzzers - we discovered CVE-2026-28920 in apple-zlib.

## **Learning compression engineering with zlib bugs**

Upstream zlib hasnât had a single memory-safety bug in its default `inflate()` path since 2005. zlibâs forks have not seen many bugs in their default `inflate` paths either. The core algorithm behind zlib, DEFLATE ([RFC 1951](https://datatracker.ietf.org/doc/html/rfc1951)), decodes compressed blocks in two steps: a Huffman decoder converts variable-length bit sequences (Huffman codes) into symbols (literals, end-of-bl...